# Lacework patches on OpenLineage 1.55.0

Release `1.55.0-lw.1`: tag `1.55.0` plus these unreleased upstream pull requests, applied unchanged.

- OpenLineage/OpenLineage#5165: keep Iceberg lineage reads out of the session cache (fixes OpenLineage/OpenLineage#5114).
- OpenLineage/OpenLineage#5190: read Iceberg input versions from the table the plan already holds.

Build: `cd integration/spark && ./gradlew -Pscala.binary.version=2.13 :shadowJar`, output `build/libs/openlineage-spark_2.13-1.55.0.jar`, published as `openlineage-spark_2.13-1.55.0-lw.1.jar`. The Gradle version stays `1.55.0` so the build resolves the released `openlineage-java` and `openlineage-sql-java`.
