# Changelog

All notable changes to touchmedia are listed here, newest first.

## Unreleased

## 1.2.0 - 2026-12-07

### Changed

- File listing works with BusyBox `find` and `stat`, and with GNU `stat` without GNU `find`, so `touchmedia` runs on Alpine with nothing but bash.

### Fixed

- Without a supported `find` or `stat`, `touchmedia` stops with `No supported find or stat found`. It used to try BSD `stat` anyway, and fail with its errors.

## 1.1.0 - 2026-12-07

### Added

- `make install` installs the tool and its man page, and `make uninstall` removes them. Set `PREFIX` to install somewhere other than `/usr/local`.
- A `touchmedia.1` man page.

## 1.0.0 - 2026-11-14

### Added

- First versioned release, with usage text, `-h`, and checks that each `SRC` exists.
- Linux support, using GNU `find`.

### Fixed

- Directories with a dated name are no longer changed.
- File names with spaces at the start or end are handled.
