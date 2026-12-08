# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of Deako (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-06

### Added

- Deako smart switches and dimmers through the local API of the Deako Connect
  (TCP port 23, ported from pydeako 0.6.0 and the Deako local-integrations
  documentation, both MIT, by Deako): power and brightness, the changes made at
  the wall or in the app shown at once, a full read every poll interval.
- Offs (power 0, brightness 0) protective: never held back by a command or a
  read in flight, the 800 ms gap, a failed connection or the configuration not
  read yet; kept in `/data` and sent again every 10 s (4 answered tries at most)
  until the device shows them; a light turned on again at the wall is left on.
- A scene on many lights sets every light (one message every 800 ms, those of
  one device merged while waiting).
- "Test the connection" button, Discover, connection status in English and
  French, user documentation.

[Unreleased]: https://github.com/LM1LC3N7/gladys-deako/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-deako/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-deako/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-deako/releases/tag/v0.1.1
