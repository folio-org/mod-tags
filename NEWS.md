## v3.0.2 2026-12-11

### Tech Debt
* Use `folio-spring-parent` to pin Liquibase to `4.33.0` to resolve the Liquibase 5 licensing issue ([MODTAG-151](https://folio-org.atlassian.net/browse/MODTAG-151))

### Dependencies
* Replace `spring-boot-starter-parent` `4.1.1` with `folio-spring-parent` `10.0.4`
* Bump `folio-spring-base` from `10.0.1` to `10.0.4`
* Pin `liquibase-core` to `4.33.0`

## v3.0.1 2026-10-20

### Breaking changes
* Upgrade module to Spring Boot v4.1 ([MODTAG-149](https://folio-org.atlassian.net/browse/MODTAG-149))

### Dependencies
* Bump `spring-boot-starter-parent` from `4.0.5` to `4.1.1`
* Bump `folio-spring-base` from `10.0.0` to `10.0.1`

## v3.0.0 2026-04-16

### Breaking changes
* Upgrade module to Spring Boot v4.0 ([MODTAG-142](https://folio-org.atlassian.net/browse/MODTAG-142))

### Features
* Ignore incoming tag id during creation ([MODTAG-133](https://folio-org.atlassian.net/browse/MODTAG-133))
* Removing sensitive info from logs ([MODTAG-129](https://folio-org.atlassian.net/browse/MODTAG-129))

### Tech Dept
* Use GitHub Workflows for Maven ([MODTAG-143](https://folio-org.atlassian.net/browse/MODTAG-143))
* Add config file for dependabot and template for pull request ([MODTAG-137](https://folio-org.atlassian.net/browse/MODTAG-137))

### Dependencies
* Bump `spring-boot-starter-parent` from `3.4.2` to `4.0.5`
* Bump `folio-spring-base` from `9.0.0` to `10.0.0`
* Bump `testcontainers` from `1.20.6` to `1.21.4`
* Bump `openapi-generator` from `7.12.0` to `7.21.0`
* Bump `maven-resources-plugin` from `3.3.1` to `3.5.0`
* Bump `maven-surefire-plugin` from `3.5.2` to `3.5.5`
* Bump `maven-release-plugin` from `3.1.1` to `3.3.1`
* Bump `checkstyle` from `8.38` to `13.4.0`

## v2.4.0 2025-03-13
* Update to mod-tags Java 21 (Java, spring upgrades) ([FOLIO-4221](https://folio-org.atlassian.net/browse/FOLIO-4221))

## v2.3.0 2024-10-30
* Upgrade folio spring support version ([MODTAG-126](https://issues.folio.org/browse/MODTAG-126))
* Upgrade versions for Ramsons release ([MODTAG-127](https://issues.folio.org/browse/MODTAG-127))


## v2.2.0 2024-03-19
* Upgrade Folio spring dependency version ([MODTAG-121](https://issues.folio.org/browse/MODTAG-121))

## v2.1.0
### Tech Dept
* Upgrade Folio spring dependency version ([MODTAG-120](https://issues.folio.org/browse/MODTAG-120))
* Upgrade Folio spring base dependency version ([MODTAG-119](https://issues.folio.org/browse/MODTAG-119))
* Explain missing referential integrity for PUT and DELETE ([MODTAG-117](https://issues.folio.org/browse/MODTAG-117))
* Update copyright year ([FOLIO-1021](https://issues.folio.org/browse/FOLIO-1021))
* Use GitHub Workflows api-lint, api-schema-lint and api-doc ([FOLIO-3678](https://issues.folio.org/browse/FOLIO-3678))
* Migrate to folio-spring-support ([MODTAG-113](https://issues.folio.org/browse/MODTAG-113))
* Can't find tag with special character using GET endpoint "/tags" ([MODTAG-105](https://issues.folio.org/browse/MODTAG-105))

### Dependencies
* Bump `folio-spring-base` to `7.2.0`
* Bump `spring-boot-starter-parent` to `3.1.4`
* Add `folio-spring-cql` `7.2.0`

## v2.0.1 2023-03-09
### Tech Dept
* OpenSSL 3.0.8 fixing 8 vulnerabilities ([MODTAG-106](https://issues.folio.org/browse/MODTAG-106))

### Dependencies
* Bump `folio-spring-base` from `6.0.1` to `6.0.2`

## v2.0.0 2023-02-15
### Breaking changes
* Migration to Spring Boot v3.0.0 and Java 17 ([MODTAG-101](https://issues.folio.org/browse/MODTAG-101))

### Tech Dept
* Align logging configuration with common Folio solution ([MODTAG-100](https://issues.folio.org/browse/MODTAG-100))
* Improve logging according common Folio solution ([MODTAG-73](https://issues.folio.org/browse/MODTAG-73))

### Dependencies
* Bump `java` from `11` to `17`
* Bump `spring-boot-starter-parent` from `2.7.4` to `3.0.2`
* Bump `folio-spring-base` from `5.0.1` to `6.0.1`
* Bump `mapstruct` from `1.5.2.Final` to `1.5.3.Final`
* Bump `testcontainers` from `1.17.4` to `1.17.6`

## 1.3.0 2022-10-19
* FOLIO-3527 Update PR template
* MODTAG-94 Add checkstyle maven plugin
* MODTAG-95 Update folio-spring-base to v5.0.0

## 1.2.0 2022-06-27
* MODTAG-85 Update folio-spring-base to v4.1.0
* MODTAG-79 Support tenant deletion
* MODTAG-76 Fix migration scripts

## 1.1.0 2022-02-23
* MODTAG-66 Update folio-spring-base to v3.0
* MODTAG-70 Improve pom.xml

## 1.0.1 2021-11-08
* MODTAG-59 Issues observed upgrading from Juniper to Kiwi release

## 1.0.0 2021-10-01
* MODTAG-52 Migrate module to Spring
* MODTAG-55 Handle exception and change API documentation
* MODTAG-57 Upgrade folio-spring-base to v 2.0.0
* MODTAG-58 Fix liquibase error

## 0.9.0 2021-06-09
* MODTAG-48 Add personal data disclosure form
* MODTAG-53 Upgrade to RMB 33 and Vert.x 4.1.0.CR1

## 0.8.0 2021-03-01
* MODTAG-49 Upgrade mod-tags to RMB 32.x and Vert.x 4
* Use api-lint FOLIO-2893

## 0.7.2 2020-11-03
* Update copyright year FOLIO-1021
* Update RMB to v31.1.5 and Vertx to 3.9.4

## 0.7.1 2020-10-23
 * Fix logging issue
 * Update RMB to v31.1.2 and Vertx to 3.9.3

## 0.7.0 2020-10-06
* MODTAG-39 Migrate to JDK 11 and RMB v31.x

## 0.6.0 2020-06-07
* MODTAG-38 Update to RMB v30.0.2

## 0.5.0 2019-11-28
 * MODTAG-34 Upgrade to RMB v29.0.1
 * FOLIO-2358 Use new base docker image and new JAVA_OPTIONS MaxRAMPercentage
 * FOLIO-2321 Remove old MD metadata
 * FOLIO-2234 Add LaunchDescriptor settings

## 0.4.0 2019-07-23

 * MODTAG-17 Upgrade to RMB 26
 * MODTAG-18 Better error messaging to UI

## 0.3.0 2019-03-15
 * MODTAG-15 Use loadSample to load sample data
 * MODTAG-16 Update RMB dependency to v23.11.0

## 0.2.0 2018-11-30
 * Update to Vert.x 3.5.4
 * Update to RMB 23.2.1
 * MODTAG.11 Use description fields in RAML JSON schemas
 * MODTAG-10 Bad pageable

## 0.1.2 2018-09-07
 * MODTAG-9 Update to RAML 1.0

## 0.1.1 2018-06-07
 * MODTAG-6 Query validation finally works.

## 0.1.0 2018-05-02 Initial release
 * Simple CRUD operations on tags

## 0.0.1 unreleased
 * Starting the project

