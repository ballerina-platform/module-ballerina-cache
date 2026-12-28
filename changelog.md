# Change Log
This file contains all the notable changes done to the Ballerina Cache package through the releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [unreleased]

### Changed

- [[#9301] Regroup standard library packages under new Area categories](https://github.com/ballerina-platform/ballerina-library/issues/9301)

### Fixed

- [[#9405] Fix concurrent operations on different cache instances leaking entries into each other](https://github.com/ballerina-platform/ballerina-library/issues/9405)

## [3.10.1] - 2026-10-08

### Changed

- [[#9132] Updated Keywords and Reformat README for Connector Store Discoverability](https://github.com/ballerina-platform/ballerina-library/issues/9132)
- Upgrade Gradle to 9.5.1 and the Ballerina Gradle plugin to 4.0.0

### Fixed

- Make `drainedOrder` in `ConcurrentLinkedHashMap` volatile so reads outside the lock see the latest value

## [3.9.0] - 2025-02-07

### Fixed
- [Fix the compilation failure when constants and configurables are used in cache config as included params](https://github.com/ballerina-platform/ballerina-library/issues/6036)

## [3.7.1] - 2024-01-11

### Fixed
- [Fix the compilation failure when constants are used in cache config](https://github.com/ballerina-platform/ballerina-library/issues/5915)

## [2.1.0-beta.1] - 2021-06-02

### Added
- [Introduced the compiler plugin to validate cache configurations](https://github.com/ballerina-platform/ballerina-standard-library/issues/1435)

### Changed
- [API docs updated](https://github.com/ballerina-platform/ballerina-standard-library/issues/3463)

## [2.0.0-alpha5] - 2021-03-19

### Added
- [Introduced the new configuration as “EvictionPolicy“ to set the eviction policy](https://github.com/ballerina-platform/ballerina-standard-library/issues/1027)

### Removed
- [Remove the “AbstractEvictionPolicy” Object](https://github.com/ballerina-platform/ballerina-standard-library/issues/1027)

### Changed
- Update for Time API changes
- Update for Task API changes