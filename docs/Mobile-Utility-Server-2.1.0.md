# Migration from 2.0.x to 2.1.0

This guide provides instructions for migrating from PowerAuth Mobile Utility Server version `2.0.x` to version `2.1.0`.

## Database Changes

For convenience, you can use liquibase for your database migration.

For manual changes, use SQL scripts:
- [PostgreSQL script](sql/postgresql/2.1.0-migration.sql)
- [Oracle script](sql/oracle/2.1.0-migration.sql)

### Table mus_certificate

The type of the `expires` column has been changed from `integer` to `bigint` (Postgres) / `NUMBER(38,0)` (Oracle).


## Dependency Updates


### Docker Base Image Upgrade

The Docker base image has been upgraded from `ibm-semeru-runtimes:open-21.0.9_10-jre-noble` (OpenJDK 21) to `ibm-semeru-runtimes:open-jdk-25.0.3.0-jre-noble` (OpenJDK 25).


### Docker Base Image

The Docker images are based on the updated Wultra base images `jre-semeru-25-liquibase-4_10` and `jre-semeru-25_9` with glibc security fixes. The new base image sets the JVM DNS cache TTL (`networkaddress.cache.ttl`) to 30 seconds, so DNS changes are picked up within 30 seconds. No action is required.


### Spring Boot 4 and Jackson 3

Mobile Utility Server has been migrated to Spring Boot 4 and Jackson 3.


### JDBC Drivers

The Docker images bundle updated JDBC drivers:

| Database             | Driver                               | Version |
|----------------------|--------------------------------------|---------|
| PostgreSQL           | `org.postgresql:postgresql`          | 42.7.15 |
| Microsoft SQL Server | `com.microsoft.sqlserver:mssql-jdbc` | 13.6.3  |
| Oracle               | `com.oracle.database.jdbc:ojdbc11`   | 23.26.4 |


#### PostgreSQL: `ssl` Connection Property

<!-- begin box warning -->
**Breaking change:** when the JDBC URL does not set `sslmode`, the `ssl` property now accepts only `true`, `false` or an empty value (case-insensitive). Any other value, for example `ssl=1`, `ssl=on`, `ssl=require` or `ssl=verify-full`, makes the connection fail with `Invalid ssl value` (SQLState `08001`). Previously, such values were silently treated as `sslmode=prefer`.
<!-- end -->

If your datasource URL sets `ssl` to any other value, replace it with `sslmode`:

```
jdbc:postgresql://host:5432/db?sslmode=require
```

URLs that already use `sslmode` are not affected.


#### Microsoft SQL Server: Direct Batch Execution

This applies if your JDBC URL sets `prepareMethod=none` or `scopeTempTablesToConnection` (when it selects direct execution); the default `prepexec` is not affected. With direct execution, `executeBatch()` now returns the real update counts instead of `1` for every successful entry, failures are reported as `BatchUpdateException` and batch entries returning a result set are rejected. Verify your batch operations if you use this setting.


#### Microsoft SQL Server: `setObject` Parameter Length

When the `setObject` method is called with an explicit parameter length and the value is longer than that length, the driver now throws an exception instead of silently truncating the data. If you have custom code or extensions that rely on the implicit truncation, specify a length that is large enough for the actual value.
