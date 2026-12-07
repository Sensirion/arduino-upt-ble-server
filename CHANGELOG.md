# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Add missing `#include <algorithm>` for `std::find_if`, which fails to compile
  with GCC 15 (arduino-esp32 4.0.0)

## 1.3.1 - 2026-03-26

### Changed

- Fix ad type from sample config not being used

## [1.3.0] - 2026-01-16

### Added

- A SEN66 example sketch.
- Device Information service.

### Changed

- Reorganized codebase.

## [1.2.0] - 2025-12-11

### Added

- Interface to check if devices are connected
- Interface to configure default connection timeout
- Documentation for BleServer and interfaces

### Changed

- Update to UPT Core 1.1.0

## [1.1.0] - 2025-10-01

### Changed

- Moved to stable UPT Core 1.0.0

## [1.0.0] - 2025-09-29

### Added

- Initial release of the library.
