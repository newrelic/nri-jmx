# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## Unreleased

## v3.20.0 - 2026-12-10

### 🛡️ Security notices
- Bumped golang.org/x/text to v0.41.0 to fix CVE-2026-56851
- Bumped github.com/klauspost/compress to v1.20.2 to fix GO-2026-6865

### ⛓️ Dependencies
- Updated golang patch version to v1.27.5

## v3.19.3 - 2026-11-19

### ⛓️ Dependencies
- Updated golang patch version to v1.27.4

## v3.19.2 - 2026-10-22

### ⛓️ Dependencies
- Updated golang patch version to v1.27.3

## v3.19.0 - 2026-10-07

### 🛡️ Security notices
- Bump apache/thrift to v0.25.0
- Bump golang.org/x/crypto to v0.57.0

## v3.18.0 - 2026-09-15

### 🛡️ Security notices
- update github.com/apache/thrift to v0.24.0 to address CVE-2026-43871

### ⛓️ Dependencies
- Updated github.com/newrelic/nrjmx/gojmx digest
- Updated golang version to v1.27.1

## v3.17.0 - 2026-09-02

### 🛡️ Security notices
- Updated go module directive to v1.26.6 to address CVEs in net/http, crypto/tls, encoding/asn1, encoding/xml, and golang.org/x/mod (#218)
- Upgraded `golang.org/x/crypto` from v0.52.0 to v0.55.0

## v3.16.0 - 2026-07-16

### 🛡️ Security notices
- Upgraded `golang.org/x/crypto` from v0.45.0 to v0.52.0 to fix [CVE-2026-39827](https://github.com/advisories/GHSA-qpw4-5x99-6vjp) (High severity)
- Upgraded `golang.org/x/sys` from v0.31.0 to v0.45.0 in the tools module to fix [GO-2026-5024](https://pkg.go.dev/vuln/GO-2026-5024) (Low severity)
- Upgraded `github.com/go-viper/mapstructure/v2` from v2.2.1 to v2.4.0 in the tools module to fix [GHSA-2464-8j7c-4cjm](https://github.com/advisories/GHSA-2464-8j7c-4cjm) (Medium severity)
- Upgraded `github.com/newrelic/nrjmx/gojmx` to fix [GHSA-x744-4wpc-v9h2](https://github.com/advisories/GHSA-x744-4wpc-v9h2) (High severity) and [GHSA-4vq8-7jfc-9cvp](https://github.com/advisories/GHSA-4vq8-7jfc-9cvp) (Low severity)

### ⛓️ Dependencies
- Updated golang patch version to v1.26.5

## v3.15.1 - 2026-06-11

### ⛓️ Dependencies
- Updated golang patch version to v1.26.4

## v3.15.0 - 2026-05-20

### 🛡️ Security notices
- Upgraded `go.opentelemetry.io/otel` from v1.40.0 to v1.41.0 to fix [GHSA-mh2q-q3fh-2475](https://github.com/advisories/GHSA-mh2q-q3fh-2475) (High severity)

## v3.14.0 - 2026-05-18

### 🛡️ Security notices
- update github.com/apache/thrift to v0.23.1-0.20260429145742-d2acd3c49e58

### ⛓️ Dependencies
- Updated golang patch version to v1.26.3

## v3.13.0 - 2026-04-28

### 🛡️ Security notices
- update go to v1.25.9

## v3.12.0 - 2026-03-30

### 🛡️ Security notices
- Updated golang to `v1.25.8` to fix transitive CVEs
- Upgraded `github.com/newrelic/nrjmx/gojmx` from `0.0.0-20240305121005` to `0.0.0-20260311192102` to fix transitive CVEs

## v3.11.4 - 2026-02-05

### ⛓️ Dependencies
- Updated golang patch version to v1.25.7

## v3.11.3 - 2026-01-22

### ⛓️ Dependencies
- Updated golang patch version to v1.25.6

## v3.11.2 - 2025-12-11

### ⛓️ Dependencies
- Updated golang patch version to v1.25.5

## v3.11.1 - 2025-11-13

### ⛓️ Dependencies
- Updated golang patch version to v1.25.4

## v3.11.0 - 2025-11-06

### 🚀 Enhancements
- Updated nrjmx-fips patch version to v2.10.2

### ⛓️ Dependencies
- Updated golang version to v1.25.3

## v3.10.0 - 2025-09-04

### ⛓️ Dependencies
- Updated golang patch version to v1.24.5

### 🛡️ Security notices
- Updated golang patch version to v1.24.6
- fix: internal tools module path

## v3.8.2 - 2025-06-26

### ⛓️ Dependencies
- Updated golang version to v1.24.4

## v3.8.1 - 2025-02-20

### ⛓️ Dependencies
- Updated golang patch version to v1.23.6

## v3.8.0 - 2025-02-07

### 🚀 Enhancements
- Add FIPS compliant packages
- Updated go to v1.23.5
- Updated module github.com/golangci/golangci-lint to v1.63.4

## v3.7.2 - 2024-12-19

### 🐞 Bug fixes
- Updated go to v1.22.9

## 2.5.0
### Added

- Moved default config.sample to [V4](https://docs.newrelic.com/docs/create-integrations/infrastructure-integrations-sdk/specifications/host-integrations-newer-configuration-format/), added a dependency for infra-agent version 1.20.0

Please notice that old [V3](https://docs.newrelic.com/docs/create-integrations/infrastructure-integrations-sdk/specifications/host-integrations-standard-configuration-format/) configuration format is deprecated, but still supported.

## 2.4.7 (2021-06-10)
### Changed
- ARM support

## 2.4.6 (2021-04-26)
### Changed
- Upgraded github.com/newrelic/infra-integrations-sdk to v3.6.7
- Switched to go modules
- Upgraded pipeline to go 1.16
- Replaced gometalinter with golangci-lint

## 2.4.5 (2021-01-13)
### Changed
- This fixes scenario where warnings received from nrjmx tool discarded data subsequent data. Now all warnings get logged and all data get processed.
- Bundles previous non jlinked nrjmx tool version, due to issue when querying.

## 2.4.4 (2020-01-22)
## Changed
- Username and password now default to empty to support no auth

## 2.4.3 (2020-01-22)
## Fixed
- Continue collection when a query returns an empty result

## 2.4.2 (2019-12-09)
## Added
- Supported new `metric_type` values:
    - `pdelta`: like `delta` but only reports positive values (returning `0` if the accounted value is negative)
    - `prate`: like `rate` but only reports positive values (returning `0` if the accounted value is negative) 

## 2.4.1 (2019-12-02)
### Changed
- Updated the nrjmx path in the definition file

## 2.4.0 (2019-11-18)
### Changed
- Renamed the integration executable from nr-jmx to nri-jmx in order to be consistent with the package naming. **Important Note:** if you have any security module rules (eg. SELinux), alerts or automation that depends on the name of this binary, these will have to be updated.

## 2.3.5 - 2019-11-19
### Added
- Error when a metric is set for the second time

## 2.3.4 - 2019-11-19
### Added
- Error when a metric is set for the second time

## 2.3.3 - 2019-11-18
### Added
- Add nrjmx version dependency to 1.5.2, so jmxterm can be bundled within
  package.

## 2.3.2 - 2019-11-14
### Added
- Remove windows definition from linux package

## 2.3.1 - 2019-11-14
### Added
- Nrjmx tool within the Windows installer
 
## 2.3.0 - 2019-11-13
### Changed
- Updated `nrjmx` version to the more stable latest one.

## 2.2.5 - 2019-10-16
### Fixed
- Windows installer GUIDs

## 2.2.4 - 2019-09-06
### Fixed
- Panic when JMX attributes have commas in them

## 2.2.3 - 2019-09-06
### Fixed
- Broken build

## 2.2.2 - 2019-08-28
### Added
- Custom uri path

## 2.2.1 - 2019-08-28
### Added
- Local entity support

## 2.2.0 - 2019-08-22
### Added
- Windows build support

## 2.1.0 - 2019-06-19
### Added
- Remote JBoss Standalone support
- Updated the SDK

## 2.0.0 - 2019-04-29
### Changed
- Added identity attributes for better uniqueness
- Updated the SDK

## 1.0.4 - 2019-03-19
### Changed
- Include jvm-metrics.yml.sample in package

## 1.0.3 - 2019-03-18
### Added
- Added remote option to use remote URL connections. Format: service:jmx:remoting-jmx://host:port

## 1.0.2 - 2019-02-13
### Added
- Added SSL option to Jmx.Open

## 1.0.1 - 2019-02-04
### Fixed
- Updated protocol version

## 1.0.0 - 2018-11-16
### Changed
- Updated to version 1.0.0

## 0.1.8 - 2018-11-09
### Fixed
- Fix error with incorrect metric type interface

## 0.1.7 - 2018-11-01
### Added
- Sample file for Hikaridb

## 0.1.6 - 2018-09-26
### Changed
- Updated sample configuration file with JMX-specific fields

## 0.1.5 - 2018-09-20
### Fixed
- Fixed bug with parsing JMX queries

## 0.1.4 - 2018-09-19
### Added
- Added tomcat-metrics.yml.sample back as an additional sample

## 0.1.3 - 2018-09-18
### Changed
- Removed extra yml files and renamed existing ones with .sample extension

## 0.1.2 - 2018-09-14
### Added
- Logic to enforce a soft limit on the number of metrics that can be collect. If the number of metrics per Entity exceeds this limit the Entity will not be reported to NR.

## 0.1.1 - 2018-09-13
### Changed
- Renamed nr-jmx-config.yml.template to jmx-config.yml.sample
- Renamed nr-jmx-definition.yml to jmx-definition.yml

## 0.1.0 - 2018-07-24
### Added
- Initial version: Includes Metrics and Inventory data
