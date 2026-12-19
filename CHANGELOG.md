# Changelog

All notable changes to PanicMiner, the open firmware in this repository, are
documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Full hardware
verification records for each release are in its GitHub release notes and
under `docs/`.

## [Unreleased]

No code changes since 4.0.0; documentation only (milestone archive, charger
cold-boot verification and release-download records).

## [4.0.0] - 2026-11-26

First stable release. Same firmware as 4.0.0-rc.2, verified again after a
charger cold boot with the SD card inserted. The `v4.0` tag points at the same
commit.

## [4.0.0-rc.2] - 2026-11-26

### Added
- Setup-portal pool failover: an optional fallback pool that takes over after
  repeated primary connection failures, using the same payout address.
- Deliberate RGB status colors (authorized, waiting, offline) and a cyan
  share flash.
- Native outbound network-header audit and status diagnostics.

## [4.0.0-rc.1] - 2026-11-26

### Added
- Open application firmware for the ESP32-2432S028R (CYD) with Mine, Hash,
  Chain, Clock, Stats, Boot and Setup screens.
- SD card logging, recovery tools, host tests and NMMiner reverse-engineering
  notes in one repository.

[Unreleased]: https://github.com/kleinpanic/NMMiner-ESP32-Series/compare/v4.0.0...HEAD
[4.0.0]: https://github.com/kleinpanic/NMMiner-ESP32-Series/compare/v4.0.0-rc.2...v4.0.0
[4.0.0-rc.2]: https://github.com/kleinpanic/NMMiner-ESP32-Series/compare/v4.0.0-rc.1...v4.0.0-rc.2
[4.0.0-rc.1]: https://github.com/kleinpanic/NMMiner-ESP32-Series/releases/tag/v4.0.0-rc.1
