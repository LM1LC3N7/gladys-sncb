# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-30

### Fixed

- Memory growth: the date formatters are now created once and reused. A new one at every call kept native memory that
  was freed too late for a container limited to 256 MB.

## [0.1.4] - 2026-12-09

### Changed

- French guide: the earlier owner sentence (not read on the official site) removed

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice completed (unofficial, not affiliated; no logo on the cover)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for Belgium only (`countries: ["BE"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

### Fixed

- Docs: the outputs of the scene actions come from the variable list
  (`{{<step>.<action>.<key>}}`), not `{{<key>}}`.

## [0.1.1] - 2026-10-13

### Added

- One device per watched station (typed in the configuration, with an
  optional destination filter and custom name, or suggested from the
  stations closest to the house): next departure countdown, delayed and
  canceled counts, and per departure the countdown, the delay and a text
  line (train, destination, platform, delay).
- An "SNCB network" device: disturbances and planned works counts, latest
  disturbance.
- Scene triggers "train approaching" (1 to 15 minutes), "train delayed,
  canceled or moved" and "disturbance published".
- Scene actions "next departures" and "disturbances".
- Dashboard widgets "SNCB departures" and "SNCB disturbances".
- "Test iRail" and "Search stations" buttons.

[Unreleased]: https://github.com/LM1LC3N7/gladys-sncb/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-sncb/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-sncb/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-sncb/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-sncb/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-sncb/releases/tag/v0.1.1
