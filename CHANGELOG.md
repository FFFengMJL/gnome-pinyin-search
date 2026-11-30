# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-11-30

### Changed

- `metadata.json` now lists GNOME Shell 51 (Fedora 45), which is required for
  the extension to load there. The patch surface was re-checked against the
  GNOME Shell 51.1 source, exercised in an isolated headless Shell 51.1
  instance, and confirmed in a desktop Shell 51.1 session on Fedora 45
  (Wayland, GJS 1.90.1): the extension loads, patches
  `AppSearchProvider.getInitialResultSet()`, and returns pinyin matches.

## [0.1.0] - 2026-10-26

### Added

- Pinyin matching for application search in the GNOME Shell overview.
- Full pinyin, initials, partial syllables, and mixed input.
- Polyphonic character support by matching every reading.
- Generated 26,714-character pinyin table from pinyin-data v0.15.0.
- Automatic index rebuild when applications are installed or removed.
- `install.sh`, `uninstall.sh`, Makefile targets, and matcher tests.
- Portable Python zip packaging that does not require `gnome-extensions`.
- Initial public repository documentation and CI.
