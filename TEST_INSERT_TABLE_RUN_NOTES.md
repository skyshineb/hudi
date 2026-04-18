# TestInsertTable ScalaTest Run Notes

## Context

- Project: Apache Hudi 0.15.0 checkout at `/home/ss/Projects/hudi-0.15`
- Test file: `hudi-spark-datasource/hudi-spark/src/test/scala/org/apache/spark/sql/hudi/dml/TestInsertTable.scala`
- Test suite: `org.apache.spark.sql.hudi.dml.TestInsertTable`
- Selected test: `Test Insert Into with values`
- Java used for the run: `/home/ss/.sdkman/candidates/java/8.0.472-amzn`
- Global/default Java was not changed; it remained Corretto 21 after the run.

## Successful Result

The selected test passed:

- Expected test count: `1`
- Tests run: `1`
- Succeeded: `1`
- Failed: `0`
- Errors: `0`
- Runtime: about `38s`

Generated reports:

- `hudi-spark-datasource/hudi-spark/target/surefire-reports/TEST-org.apache.spark.sql.hudi.dml.TestInsertTable.xml`
- `hudi-spark-datasource/hudi-spark/target/surefire-reports/TestSuite.txt`

Successful run log:

- `/tmp/hudi-0.15-testinsert-direct-jackson.log`

## Final Working Command

The final run used ScalaTest directly, with local Hudi build outputs placed before dependency jars, and Jackson 2.10 jars explicitly placed before Avatica because Avatica embeds older Jackson classes.

```bash
JACKSON_CP=/home/ss/.m2/repository/com/fasterxml/jackson/core/jackson-annotations/2.10.0/jackson-annotations-2.10.0.jar:/home/ss/.m2/repository/com/fasterxml/jackson/core/jackson-core/2.10.0/jackson-core-2.10.0.jar:/home/ss/.m2/repository/com/fasterxml/jackson/core/jackson-databind/2.10.0/jackson-databind-2.10.0.jar:/home/ss/.m2/repository/com/fasterxml/jackson/module/jackson-module-scala_2.12/2.10.0/jackson-module-scala_2.12-2.10.0.jar
LOCAL_CP=$(find /home/ss/Projects/hudi-0.15 -type d \( -path '*/target/classes' -o -path '*/target/test-classes' \) | paste -sd: -)
DEPS_CP=$(cat /tmp/hudi-0.15-hudi-spark-deps.cp)

JAVA_HOME=/home/ss/.sdkman/candidates/java/8.0.472-amzn \
PATH=/home/ss/.sdkman/candidates/java/8.0.472-amzn/bin:$PATH \
java -Xms128m -Xmx2g \
  -Dlog4j.configurationFile=log4j2-surefire-quiet.properties \
  -cp "$JACKSON_CP:$LOCAL_CP:$DEPS_CP" \
  org.scalatest.tools.Runner \
  -s org.apache.spark.sql.hudi.dml.TestInsertTable \
  -z 'Test Insert Into with values' \
  -oD \
  -u /home/ss/Projects/hudi-0.15/hudi-spark-datasource/hudi-spark/target/surefire-reports \
  > /tmp/hudi-0.15-testinsert-direct-jackson.log 2>&1
```

## Classpath Preparation

Before the direct ScalaTest command, the hudi-spark test dependency classpath was generated with Maven:

```bash
JAVA_HOME=/home/ss/.sdkman/candidates/java/8.0.472-amzn \
PATH=/home/ss/.sdkman/candidates/java/8.0.472-amzn/bin:$PATH \
mvn -B \
  -pl hudi-spark-datasource/hudi-spark \
  dependency:build-classpath \
  -Dmdep.outputFile=/tmp/hudi-0.15-hudi-spark-deps.cp \
  -DincludeScope=test \
  > /tmp/hudi-0.15-build-classpath.log 2>&1
```

## Problems Encountered

### 1. Plain ScalaTest Maven Plugin Run Used Released Hudi Jars

Initial command:

```bash
mvn -B \
  -pl hudi-spark-datasource/hudi-spark \
  org.scalatest:scalatest-maven-plugin:2.2.0:test \
  -DskipUTs=false \
  -DskipTests=false \
  -Dsuites=org.apache.spark.sql.hudi.dml.TestInsertTable \
  -Dtests='Test Insert Into with values' \
  -DfailIfNoTests=false
```

Failure:

```text
java.lang.AbstractMethodError:
Method org/apache/spark/sql/hudi/command/CreateHoodieTableCommand...
```

Cause:

- Running only `-pl hudi-spark-datasource/hudi-spark` made Maven resolve Hudi sibling modules from Maven Central as released `0.15.0` artifacts.
- The local checkout had already been built, but those local module outputs were not installed into `~/.m2`, so the test classpath mixed local test classes with released dependency jars.
- This produced a Spark/Hudi binary mismatch around `CreateHoodieTableCommand`.

### 2. Reactor-Aware ScalaTest Run Executed Plugin In Upstream Modules

Retry used `-am`:

```bash
mvn -B \
  -pl hudi-spark-datasource/hudi-spark \
  -am \
  org.scalatest:scalatest-maven-plugin:2.2.0:test \
  -DskipUTs=false \
  -DskipTests=false \
  -Dsuites=org.apache.spark.sql.hudi.dml.TestInsertTable \
  -Dtests='Test Insert Into with values' \
  -DfailIfNoTests=false \
  -DnoScalaTestIgnore=true
```

Failure:

```text
java.lang.ClassNotFoundException:
org.apache.spark.sql.hudi.dml.TestInsertTable
```

Cause:

- `-am` correctly included upstream reactor modules, but direct plugin invocation ran `scalatest:test` on each reactor module.
- Upstream modules like `hudi-tests-common` do not contain `TestInsertTable`, so the suite selector failed before Maven reached `hudi-spark`.

### 3. Installing Upstream Reactor Modules Was Blocked By DNS

Tried installing local upstream modules:

```bash
mvn -B \
  -pl hudi-spark-datasource/hudi-spark \
  -am install \
  -DskipTests \
  -DskipUTs=true \
  -DskipFTs=true \
  -DskipITs=true \
  -DskipDocker=true
```

Failure:

```text
Unknown host repo.maven.apache.org: Temporary failure in name resolution
```

Cause:

- Maven needed to resolve `maven-install-plugin:2.5.2` dependency `org.apache.maven.shared:maven-shared-utils:0.4`.
- DNS resolution for Maven Central failed repeatedly at that moment.
- This was an environment/network resolution problem, not a Hudi compilation or test failure.

### 4. Direct ScalaTest Run Initially Loaded Old Jackson From Avatica

Direct ScalaTest with local classes first selected exactly one test, but failed with:

```text
java.lang.NoSuchMethodError:
com.fasterxml.jackson.databind.JsonMappingException.<init>(Ljava/io/Closeable;Ljava/lang/String;)V
```

Trace showed:

```text
JsonMappingException loaded from org/apache/calcite/avatica/avatica/1.8.0
```

Cause:

- `org.apache.calcite.avatica:avatica:1.8.0` embeds old `com.fasterxml.jackson.databind` classes.
- Avatica appeared before the real `jackson-databind-2.10.0.jar` on the effective direct classpath.
- Spark's `jackson-module-scala_2.12:2.10.0` expected the real Jackson 2.10 `JsonMappingException` constructor.

Fix:

- Put the real Jackson 2.10 jars first in the classpath before local classes and dependency jars.

## Useful Verification Commands

Check final log summary:

```bash
tail -120 /tmp/hudi-0.15-testinsert-direct-jackson.log
```

Check JUnit XML result:

```bash
rg 'tests=|failures=|errors=|testcase' \
  hudi-spark-datasource/hudi-spark/target/surefire-reports/TEST-org.apache.spark.sql.hudi.dml.TestInsertTable.xml -n
```

Expected XML summary:

```text
errors="0" failures="0" name="org.apache.spark.sql.hudi.dml.TestInsertTable" tests="1"
```

Verify default Java after the run:

```bash
source /home/ss/.sdkman/bin/sdkman-init.sh
java -version
```

Observed default:

```text
openjdk version "21.0.8" 2025-07-15 LTS
OpenJDK Runtime Environment Corretto-21.0.8.9.1
```

## Notes

- The test was run with Java 8 explicitly via `JAVA_HOME` and `PATH`.
- The successful command intentionally bypassed Maven's ScalaTest plugin because Maven plugin execution either used released Hudi jars or ran the selected suite against modules that did not contain it.
- Log warnings about multiple SLF4J bindings and missing log4j appenders were non-fatal.
- The JOL warning about Serviceability Agent attachment was also non-fatal.

## TEST0001 Added To TestInsertTable

Added a new ScalaTest case named `TEST0001` to:

- `hudi-spark-datasource/hudi-spark/src/test/scala/org/apache/spark/sql/hudi/dml/TestInsertTable.scala`

Purpose of the test:

- Enable schema evolution related flags:
  - `hoodie.schema.on.read.enable=true`
  - `hoodie.schema.evolution.enable=true`
- Set Spark assignment policy:
  - `spark.sql.storeAssignmentPolicy=LEGACY`
- Create a Parquet source table with typed fields:
  - `id int`
  - `comb bigint`
  - `c_float float`
  - `c_double double`
  - `c_decimal decimal(10,4)`
  - `c_string string`
  - `c_date date`
  - `c_timestamp timestamp`
  - `c_boolean boolean`
  - `c_binary binary`
  - `c_date2 date`
  - `par string`
- Insert one fully typed row into the Parquet table.
- Create a MOR Hudi table with the same schema, bucket index, primary key `id`, precombine field `comb`, and partition field `par`.
- Build a dataframe with `id`, `comb`, and 9 aliased null columns:
  - `null as c_float`
  - `null as c_double`
  - `null as c_decimal`
  - `null as c_string`
  - `null as c_date`
  - `null as c_timestamp`
  - `null as c_boolean`
  - `null as c_binary`
  - `null as c_date2`
- Write that dataframe to the Hudi table using datasource options for MOR upsert, bucket index, complex key generator, hive-style partitioning, schema-on-read, and schema evolution.
- Assert that the write throws `HoodieNullSchemaTypeException` and that the message contains `has type null`.

Import added:

```scala
import org.apache.hudi.exception.{HoodieDuplicateKeyException, HoodieException, HoodieNullSchemaTypeException}
```

Important implementation detail:

- The Hudi table DDL also needed:

```sql
'hoodie.table.keygenerator.class' = 'org.apache.hudi.keygen.ComplexKeyGenerator'
```

Without that table property, the SQL-created Hudi table stored `SimpleKeyGenerator`, while the datasource write used `ComplexKeyGenerator`. That caused an early config-conflict `HoodieException`:

```text
Config conflict(key current value existing value):
KeyGenerator: org.apache.hudi.keygen.ComplexKeyGenerator org.apache.hudi.keygen.SimpleKeyGenerator
```

Adding the table property allowed the test to reach the intended null-schema validation path.

## TEST0001 Verification

Compilation command:

```bash
JAVA_HOME=/home/ss/.sdkman/candidates/java/8.0.472-amzn \
PATH=/home/ss/.sdkman/candidates/java/8.0.472-amzn/bin:$PATH \
mvn -B -pl hudi-spark-datasource/hudi-spark test-compile -DskipTests \
  > /tmp/hudi-0.15-testinsert-testcompile-2.log 2>&1
```

Result:

- Test compilation succeeded.

Run command used the same direct ScalaTest/Jackson-first classpath workaround described above, with selector:

```bash
-z 'TEST0001'
```

Successful run log:

- `/tmp/hudi-0.15-testinsert-TEST0001-2.log`

Observed result:

```text
Run starting. Expected test count is: 1
TEST0001 (25 seconds, 662 milliseconds)
Total number of tests run: 1
Tests: succeeded 1, failed 0, canceled 0, ignored 0, pending 0
All tests passed.
```

## Near-Future Goal

Working with `TEST0001` is the next expected focus.

Current behavior:

- `TEST0001` passes because Hudi throws `HoodieNullSchemaTypeException` for aliased `null` columns in the incoming dataframe schema.

Near-future goal:

- Change the relevant Hudi behavior so this write path works and does not throw `HoodieNullSchemaTypeException`.
- Once that behavior is fixed, `TEST0001` should be updated from an exception-asserting regression test into a success-path test that writes the row and verifies the resulting Hudi table contents/schema.

## Hudi 0.11 Comparison

The same scenario was ported as a diagnostic `TEST0001` to the Hudi 0.11 checkout:

- `/home/ss/Projects/hudi-0.11/hudi-spark-datasource/hudi-spark/src/test/scala/org/apache/spark/sql/hudi/TestInsertTable.scala`

Important version difference:

- Hudi 0.11 does not have `org.apache.hudi.exception.HoodieNullSchemaTypeException`.
- The 0.11 test was therefore written to print whether the write succeeded or which exception class/message was thrown.

Compilation:

```bash
JAVA_HOME=/home/ss/.sdkman/candidates/java/8.0.472-amzn \
PATH=/home/ss/.sdkman/candidates/java/8.0.472-amzn/bin:$PATH \
mvn -B -pl hudi-spark-datasource/hudi-spark test-compile -DskipTests \
  > /tmp/hudi-0.11-testinsert-testcompile.log 2>&1
```

Result:

- Test compilation succeeded.

Runtime classpath issue:

- The first direct ScalaTest run failed before reaching Hudi with:

```text
java.lang.NoSuchFieldError: LZ4
```

- The failure came from Spark 2.4.4 Parquet write code seeing incompatible bundled Parquet jars on the generated test classpath.
- The successful rerun filtered `parquet-hadoop-bundle` jars out of `/tmp/hudi-0.11-hudi-spark-deps.cp`.

Successful diagnostic run:

- Log: `/tmp/hudi-0.11-testinsert-TEST0001-2.log`
- Selector: `-s org.apache.spark.sql.hudi.TestInsertTable -z 'TEST0001'`

Observed result:

```text
TEST0001_HUDI_011_WRITE_SUCCEEDED
Total number of tests run: 1
Tests: succeeded 1, failed 0, canceled 0, ignored 0, pending 0
All tests passed.
```

Conclusion:

- Hudi 0.11 accepts this write scenario.
- Hudi 0.15 rejects the same scenario with `HoodieNullSchemaTypeException`.
- This difference is important for the upcoming work: the goal is to make Hudi 0.15 behave like 0.11 for this scenario, then convert `TEST0001` into a success-path test.

## Root Cause Analysis: Why 0.15 Fails And 0.11 Accepts

### Diagnostic logs

Temporary diagnostics were added to the 0.15 `TEST0001` source, then removed after collecting evidence. The restored test was recompiled and rerun afterward.

Important logs:

- Full 0.15 diagnostic stack/schema run: `/tmp/hudi-0.15-testinsert-TEST0001-diagnostic.log`
- 0.15 `reconcile.schema=false` control: `/tmp/hudi-0.15-testinsert-TEST0001-reconcile-false.log`
- 0.15 schema-evolution-disabled control: `/tmp/hudi-0.15-testinsert-TEST0001-schema-evolution-false.log`
- 0.15 typed-null control: `/tmp/hudi-0.15-testinsert-TEST0001-typed-nulls.log`
- Restored 0.15 `TEST0001` verification: `/tmp/hudi-0.15-testinsert-TEST0001-restored.log`
- 0.11 baseline success: `/tmp/hudi-0.11-testinsert-TEST0001-2.log`

Restored 0.15 verification result:

```text
TEST0001 (25 seconds, 989 milliseconds)
Total number of tests run: 1
Tests: succeeded 1, failed 0, canceled 0, ignored 0, pending 0
```

### Runtime evidence from 0.15

The projected dataframe `df1` uses aliased SQL `null` expressions. Spark does not infer those aliases from the target table. It assigns them `void`, which is Spark's `NullType`:

```text
root
 |-- id: integer (nullable = true)
 |-- comb: long (nullable = true)
 |-- c_float: void (nullable = true)
 |-- c_double: void (nullable = true)
 |-- c_decimal: void (nullable = true)
 |-- c_string: void (nullable = true)
 |-- c_date: void (nullable = true)
 |-- c_timestamp: void (nullable = true)
 |-- c_boolean: void (nullable = true)
 |-- c_binary: void (nullable = true)
 |-- c_date2: void (nullable = true)
 |-- par: string (nullable = true)
```

Hudi's Spark-to-Avro conversion then maps those `NullType` columns to Avro fields whose type is exactly `"null"`:

```json
{
  "name" : "c_float",
  "type" : "null"
}
```

The existing target Hudi table schema has concrete nullable field types for the same columns:

```json
{
  "name" : "c_float",
  "type" : [ "float", "null" ]
}
```

So the data value itself is not the issue. The issue is that the incoming writer schema says the field's type is only `null`, before Hudi has reconciled it against the target table's concrete field type.

### 0.15 stack trace chain

The 0.15 failure is:

```text
org.apache.hudi.exception.HoodieNullSchemaTypeException: Field 'hoodie.h1.h1_record.c_float' has type null
```

Important stack frames:

```text
org.apache.hudi.internal.schema.convert.AvroInternalSchemaConverter.checkNullType(AvroInternalSchemaConverter.java:172)
org.apache.hudi.internal.schema.convert.AvroInternalSchemaConverter.visitAvroSchemaToBuildType(AvroInternalSchemaConverter.java:209)
org.apache.hudi.internal.schema.convert.AvroInternalSchemaConverter.buildTypeFromAvroSchema(AvroInternalSchemaConverter.java:158)
org.apache.hudi.internal.schema.convert.AvroInternalSchemaConverter.convert(AvroInternalSchemaConverter.java:125)
org.apache.hudi.internal.schema.utils.AvroSchemaEvolutionUtils.reconcileSchemaRequirements(AvroSchemaEvolutionUtils.java:148)
org.apache.hudi.HoodieSchemaUtils$.canonicalizeSchema(HoodieSchemaUtils.scala:216)
org.apache.hudi.HoodieSchemaUtils$.deduceWriterSchema(HoodieSchemaUtils.scala:97)
org.apache.hudi.HoodieSparkSqlWriterInternal.writeInternal(HoodieSparkSqlWriter.scala:420)
org.apache.hudi.HoodieSparkSqlWriter$.write(HoodieSparkSqlWriter.scala:125)
org.apache.hudi.DefaultSource.createRelation(DefaultSource.scala:168)
org.apache.spark.sql.DataFrameWriter.save(DataFrameWriter.scala:239)
```

The key point is the order:

1. `HoodieSparkSqlWriterInternal.writeInternal` builds `sourceSchema` from `df1.schema`.
2. `HoodieSchemaUtils.deduceWriterSchema` receives both `sourceSchema` and the latest table schema.
3. Before the reconcile branch matters, `deduceWriterSchema` canonicalizes the source schema against the latest table schema.
4. `canonicalizeSchema` calls `AvroSchemaEvolutionUtils.reconcileSchemaRequirements(sourceSchema, latestTableSchema)`.
5. `reconcileSchemaRequirements` immediately does `InternalSchema sourceInternalSchema = convert(sourceSchema)`.
6. That conversion sees `c_float` as Avro `"null"` and throws `HoodieNullSchemaTypeException`.

Important 0.15 source locations:

- `HoodieSparkSqlWriter.scala:332`: builds `sourceSchema` from Spark `df.schema`.
- `HoodieSparkSqlWriter.scala:420`: calls `HoodieSchemaUtils.deduceWriterSchema`.
- `HoodieSchemaUtils.scala:95-99`: canonicalizes the source schema before reconcile/no-reconcile behavior is selected.
- `HoodieSchemaUtils.scala:216`: `canonicalizeSchema` delegates to `reconcileSchemaRequirements`.
- `AvroSchemaEvolutionUtils.java:148`: converts the source Avro schema to internal schema.
- `AvroInternalSchemaConverter.java:161-172`: throws if a field's internal type is `null`.
- `SchemaConverters.scala:172`: Spark `NullType` becomes Avro `null`.

This is also already an intentional 0.15 invariant in unit tests:

```text
TestHoodieSchemaUtils.testSchemaWithNullField asserts HoodieNullSchemaTypeException for an Avro null field.
```

### Diagnostic matrix results

Current untyped null projection:

```sql
null as c_float
```

Result:

```text
HoodieNullSchemaTypeException: Field 'hoodie.h1.h1_record.c_float' has type null
```

`hoodie.datasource.write.reconcile.schema=false`:

```text
TEST0001_HUDI_015_MATRIX_RECONCILE_FALSE_EXCEPTION_CLASS=org.apache.hudi.exception.HoodieNullSchemaTypeException
TEST0001_HUDI_015_MATRIX_RECONCILE_FALSE_EXCEPTION_MESSAGE=Field 'hoodie.h1.h1_record.c_float' has type null
```

Schema evolution disabled:

```text
TEST0001_HUDI_015_MATRIX_SCHEMA_EVOLUTION_FALSE_EXCEPTION_CLASS=org.apache.hudi.exception.HoodieNullSchemaTypeException
TEST0001_HUDI_015_MATRIX_SCHEMA_EVOLUTION_FALSE_EXCEPTION_MESSAGE=Field 'hoodie.h1.h1_record.c_float' has type null
```

Typed null projection:

```sql
cast(null as float) as c_float
```

Result:

```text
TEST0001_HUDI_015_MATRIX_TYPED_NULLS_WRITE_SUCCEEDED
```

Interpretation:

- The failure is not caused by writing null values.
- The failure is caused by untyped Spark SQL null literals becoming Spark `NullType`, then Avro `"null"`.
- The failure happens before the reconcile flag can choose the reconcile/no-reconcile branch.
- Disabling schema evolution does not avoid the failure in this table-write path because canonicalization against the latest table schema still converts the raw source schema first.

### Why 0.11 accepts the same write

0.11 receives the same kind of Spark input: aliased SQL nulls produce `NullType`, and the Spark-to-Avro converter can produce Avro `null`.

The behavioral difference is in the writer path:

- In 0.11, `HoodieSparkSqlWriter.scala:241` builds `schema` from the incoming dataframe.
- In 0.11, `HoodieSparkSqlWriter.scala:242` gets `lastestSchema` from the existing table.
- In 0.11, `HoodieSparkSqlWriter.scala:244-246` does:

```scala
if (reconcileSchema) {
  schema = lastestSchema
}
```

Because `TEST0001` writes with `hoodie.datasource.write.reconcile.schema=true`, 0.11 replaces the incoming null-only writer schema with the latest table schema before records are converted and written. The latest table schema has concrete nullable types like `float`, `double`, `decimal`, `string`, `date`, etc.

In 0.15, the source schema is canonicalized through internal-schema conversion before it can be effectively replaced or reconciled with the target type. That stricter internal-schema conversion rejects Avro `"null"` fields.

### Root cause

Hudi 0.15 fails because the writer schema canonicalization path converts the incoming source Avro schema to Hudi internal schema before resolving source Avro `"null"` fields against the target table schema.

The incoming source Avro schema has `"type": "null"` for columns created by `null as fieldName`. `AvroInternalSchemaConverter` intentionally rejects such fields because Hudi internal schema requires a concrete field type. The exception is thrown while canonicalizing the source schema, before the table schema can supply the concrete type for matching columns.

Hudi 0.11 accepts the same write because its reconcile path uses the latest table schema as the writer schema when `hoodie.datasource.write.reconcile.schema=true`, avoiding the strict conversion of the raw incoming null-only fields.

## Possible 0.15 Solution Variants

### Variant 1: Resolve source Avro null fields from target schema before internal-schema conversion

Before `AvroSchemaEvolutionUtils.reconcileSchemaRequirements` converts `sourceSchema` to internal schema, replace fields whose source type is exactly Avro `null` with the matching field type from `targetSchema`, preserving source field order and source projection.

Pros:

- Best match for the 0.11 behavior and user expectation.
- Keeps `AvroInternalSchemaConverter` strict for truly unresolved null-only schemas.
- Only applies when a target table schema exists and the field name can be matched.
- Handles the exact datasource write path where Spark SQL emits `NullType` for aliased nulls.

Cons:

- Needs careful implementation for nested fields, casing behavior, metadata fields, and logical types.
- Must avoid silently inventing types for new columns that do not exist in the target schema.

Recommendation:

- This is the preferred product fix.
- Limit it to source fields that are Avro `null` and have a matching target field with a concrete non-null type.
- Keep throwing `HoodieNullSchemaTypeException` if a null-only source field has no matching target field.

### Variant 2: Reorder 0.15 reconciliation to use latest table schema before canonicalizing source null fields

When `hoodie.datasource.write.reconcile.schema=true`, follow the 0.11-style behavior more closely and choose the latest table schema as the writer schema before converting the incoming null-only source schema to internal schema.

Pros:

- Directly matches 0.11 behavior for this scenario.
- Conceptually simple for full-table compatible projections.

Cons:

- 0.15 has more schema-evolution logic than 0.11, so a broad reorder may regress partial updates, schema promotion, dropped-column handling, or internal schema metadata.
- Could be too coarse if source schema contains real evolved fields that should be merged rather than ignored.

Recommendation:

- Consider this only if Variant 1 proves too invasive.
- Do not blindly replace source schema in all 0.15 reconcile paths without checking existing schema-evolution tests.

### Variant 3: Handle null-only fields inside `AvroSchemaEvolutionUtils.reconcileSchemaRequirements`

Teach `reconcileSchemaRequirements(sourceSchema, targetSchema)` to tolerate source fields with Avro `null` when a matching target field exists. It would resolve those fields before this line:

```java
InternalSchema sourceInternalSchema = convert(sourceSchema);
```

Pros:

- Fixes the exact failing code path.
- Keeps the behavior near the reconciliation logic that already compares source and target requirements.

Cons:

- This utility may be used by other code paths, so the new behavior must be clearly constrained.
- Needs tests proving unresolved null-only fields still fail.

Recommendation:

- This is likely the cleanest implementation location for Variant 1.

### Variant 4: Make `AvroInternalSchemaConverter` permissive for Avro null fields

Change `AvroInternalSchemaConverter` so it does not throw for field type `null`.

Pros:

- Very small change mechanically.

Cons:

- Risky. Hudi internal schema needs concrete types for fields.
- Existing 0.15 tests explicitly assert that null-only fields throw `HoodieNullSchemaTypeException`.
- It could hide bad schemas and push failures deeper into read/write paths.

Recommendation:

- Do not use this as the main fix.

### Variant 5: User workaround only

Require users to cast SQL nulls explicitly:

```sql
cast(null as float) as c_float
```

Pros:

- Works today. The typed-null diagnostic succeeded in 0.15.
- No Hudi code change.

Cons:

- Not compatible with 0.11 behavior.
- Pushes an internal schema limitation onto users.
- Easy for users and generated SQL to miss.

Recommendation:

- Useful as a documented workaround, not as the final compatibility fix.

### Variant 6: Improve the error message only

Keep 0.15 behavior but make the exception explain that Spark SQL `null as fieldName` produces `NullType` and should be explicitly cast.

Pros:

- Low risk.
- Helps users diagnose the issue.

Cons:

- Does not solve the compatibility problem.
- Does not meet the near-future goal of making `TEST0001` pass as a success-path write.

Recommendation:

- Can be done in addition to the real fix, but not instead of it if 0.15 should accept this scenario.

## Variant 1 Implementation (Applied)

### Files changed

- `hudi-common/src/main/java/org/apache/hudi/internal/schema/utils/AvroSchemaEvolutionUtils.java`
- `hudi-spark-datasource/hudi-spark-common/src/test/java/org/apache/hudi/TestHoodieSchemaUtils.java`
- `hudi-spark-datasource/hudi-spark/src/test/scala/org/apache/spark/sql/hudi/dml/TestInsertTable.scala`

### What was implemented

Implemented Variant 1 in `reconcileSchemaRequirements`:

- Before `convert(sourceSchema)`, source schema is normalized via `normalizeSourceSchemaForNullOnlyFields(sourceSchema, targetSchema)`.
- Normalization replaces source fields whose schema is exactly `Schema.Type.NULL` using matching target field schema.
- Matching is by exact field name (`Schema.getField`), case-sensitive.
- Recursive handling is included for:
  - record fields (by field name),
  - array element schema,
  - map value schema.
- If no match exists in target, source null-only field is left unchanged, so the existing `HoodieNullSchemaTypeException` behavior is preserved.
- `AvroInternalSchemaConverter.checkNullType` was not changed.

### Test updates

`TestHoodieSchemaUtils`:

- Kept existing `testSchemaWithNullField` (still validates unresolved null-only schema throws).
- Added:
  - `testSchemaWithNullFieldResolvedFromTarget`
  - `testNestedNullFieldResolvedFromTarget`
  - `testArrayAndMapNullFieldResolvedFromTarget`

`TestInsertTable.scala` (`TEST0001`):

- Converted from exception-asserting behavior to success-path behavior.
- Keeps untyped SQL projection (`null as c_float`, etc.).
- Performs Hudi write with same MOR/bucket/schema-evolution/reconcile settings.
- Verifies:
  - one row written,
  - `id = 1`,
  - `comb = 1000L`,
  - `par = '2024-01-01'`,
  - all payload columns from null-projection are null.

### Commands run and results

Compile (`hudi-spark` test classes):

```bash
JAVA_HOME=/home/ss/.sdkman/candidates/java/8.0.472-amzn \
PATH=/home/ss/.sdkman/candidates/java/8.0.472-amzn/bin:$PATH \
mvn -B -pl hudi-spark-datasource/hudi-spark -DskipTests test-compile \
  > /tmp/hudi-0.15-variant1-testcompile.log 2>&1
```

Result:

- `BUILD SUCCESS`

Focused schema utility tests (with dependencies built so patched `hudi-common` is used):

```bash
JAVA_HOME=/home/ss/.sdkman/candidates/java/8.0.472-amzn \
PATH=/home/ss/.sdkman/candidates/java/8.0.472-amzn/bin:$PATH \
mvn -B -pl hudi-spark-datasource/hudi-spark-common -am \
  -Dtest=TestHoodieSchemaUtils -DfailIfNoTests=false test \
  > /tmp/hudi-0.15-variant1-hoodieschemautils-am.log 2>&1
```

Result:

```text
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Direct ScalaTest run for `TEST0001`:

```bash
JACKSON_CP=...2.10.0...
LOCAL_CP=$(find /home/ss/Projects/hudi-0.15 -type d \( -path '*/target/classes' -o -path '*/target/test-classes' \) | paste -sd: -)
DEPS_CP=$(cat /tmp/hudi-0.15-hudi-spark-deps.cp)
JAVA_HOME=/home/ss/.sdkman/candidates/java/8.0.472-amzn
PATH=/home/ss/.sdkman/candidates/java/8.0.472-amzn/bin:$PATH
java -Xms128m -Xmx2g \
  -Dlog4j.configurationFile=log4j2-surefire-quiet.properties \
  -cp "$JACKSON_CP:$LOCAL_CP:$DEPS_CP" \
  org.scalatest.tools.Runner \
  -s org.apache.spark.sql.hudi.dml.TestInsertTable \
  -z 'TEST0001' \
  -oD \
  -u /home/ss/Projects/hudi-0.15/hudi-spark-datasource/hudi-spark/target/surefire-reports \
  > /tmp/hudi-0.15-variant1-TEST0001.log 2>&1
```

Result:

```text
TEST0001 (... seconds)
Total number of tests run: 1
Tests: succeeded 1, failed 0, canceled 0, ignored 0, pending 0
All tests passed.
```

### Behavior after fix

- 0.15 now accepts the `TEST0001` untyped-null projection write when target schema provides matching concrete field types.
- Unresolved null-only fields still fail via existing strict internal-schema checks.
