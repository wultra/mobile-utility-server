# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Upgraded Docker base image to `ibm-semeru-runtimes:open-jdk-25.0.3.0-jre-noble` (OpenJDK 25) [(#504)](https://github.com/wultra/mobile-utility-server/issues/504)
- Migrated to Spring Boot 4 and Jackson 3 [(#503)](https://github.com/wultra/mobile-utility-server/issues/503)
- Removed ENV variable override for `spring.jpa.hibernate.ddl-auto` in `application.properties` [(#512)](https://github.com/wultra/mobile-utility-server/issues/512)
- Changed Docker images to be based on the Wultra base image [(#538)](https://github.com/wultra/mobile-utility-server/issues/538)
- Database migrations are no longer part of the application Docker image; they are now performed by a separate init Docker image [(#538)](https://github.com/wultra/mobile-utility-server/issues/538)
- Updated the Docker base images to `jre-semeru-25-liquibase-4_10` and `jre-semeru-25_9` with glibc security fixes and the JVM DNS cache TTL set to 30 seconds
- Updated the JDBC drivers bundled in the Docker images: PostgreSQL 42.7.15, Microsoft SQL Server 13.6.3 and Oracle 23.26.4; the PostgreSQL `ssl` property now accepts only `true`, `false` or an empty value, see the migration guide
- Removed explicit `httpclient5` version, the version is now managed by Spring Boot [(#576)](https://github.com/wultra/mobile-utility-server/issues/576)

### Fixed

- Fixed default logging silently dropping `kv()` structured log data [(#545)](https://github.com/wultra/mobile-utility-server/issues/545)

[unreleased]: https://github.com/wultra/mobile-utility-server/compare/2.0.0...HEAD
