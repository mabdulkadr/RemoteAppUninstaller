# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- README restructured to the unified documentation standard (English-only, fixed section order and icon map); `../../issues` link replaced with the absolute issues URL.

## [1.1] - 2026-08-16

Full reliability and UX overhaul.

### Fixed

- GUI crash "Format specifier was invalid": `[math]::Floor()` doubles break `{0:d2}` time formats; values now cast to `[int]` first.
- Apps reported Failed despite being removed: `Test-AppStillInstalled` used `return` inside `ForEach-Object`; rewritten with `foreach` + `break`.
- Remote uninstalls no longer hang or time out early: `Invoke-Command -AsJob` + 15 s polling up to 4 minutes; elevation requests, missing executables, and exit codes surfaced in the log.
- Process-stop phase no longer hangs: remote process stop wrapped in a job with a 45 s `Wait-Job` timeout; matching Windows services also force-stopped.

### Changed

- Live "working m:ss" elapsed indicator per job + indeterminate progress bar with 20 s heartbeats.
- Batch SUMMARY lists app names.
- Message Center readability: rule separators, bold violet app headers, indented `DETAIL` lines, SemiBold errors.
- Button overhaul: hover/pressed overlays fill the entire button on every style; uniform 5 px radius; visible secondary-button border.

## [1.0] - 2026-08-05

### Added

- Initial release.
