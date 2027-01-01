# Changelog

All notable changes to this project are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.50.24-c1.0] - 2027-01-01

### Changed
- n8n updated to 2.50.24.

## [2.50.23-c1.0] - 2026-12-31

### Changed
- n8n updated to 2.50.23.

## [2.50.22-c1.0] - 2026-12-30

### Changed
- n8n updated to 2.50.22.

## [2.50.21-c1.0] - 2026-12-29

### Changed
- n8n updated to 2.50.21.

## [2.50.20-c1.0] - 2026-12-24

### Changed
- n8n updated to 2.50.20.

## [2.50.19-c1.0] - 2026-12-23

### Changed
- n8n updated to 2.50.19.

## [2.50.18-c1.0] - 2026-12-22

### Changed
- n8n updated to 2.50.18.

## [2.50.17-c1.0] - 2026-12-21

### Changed
- n8n updated to 2.50.17.

## [2.50.16-c1.0] - 2026-12-18

### Changed
- n8n updated to 2.50.16.

## [2.50.15-c1.0] - 2026-12-17

### Changed
- n8n updated to 2.50.15.

## [2.50.14-c1.0] - 2026-12-16

### Changed
- n8n updated to 2.50.14.

## [2.50.12-c1.0] - 2026-12-15

### Changed
- n8n updated to 2.50.12.

## [2.50.11-c1.0] - 2026-12-14

### Changed
- n8n updated to 2.50.11.

## [2.50.9-c1.0] - 2026-12-10

### Changed
- n8n updated to 2.50.9.

## [2.50.8-c1.0] - 2026-12-07

### Changed
- n8n updated to 2.50.8.

## [2.50.7-c1.0] - 2026-12-05

### Changed
- n8n updated to 2.50.7.

## [2.50.6-c1.0] - 2026-12-03

### Changed
- n8n updated to 2.50.6.

## [2.49.9-c1.0] - 2026-11-30

### Changed
- n8n updated to 2.49.9.

## [2.49.8-c1.0] - 2026-11-27

### Changed
- n8n updated to 2.49.8.

## [2.49.7-c1.0] - 2026-11-26

### Changed
- n8n updated to 2.49.7.

## [2.49.6-c1.0] - 2026-11-25

### Changed
- n8n updated to 2.49.6.

## [2.49.5-c1.0] - 2026-11-24

### Changed
- n8n updated to 2.49.5.

## [2.48.8-c1.0] - 2026-11-23

### Changed
- n8n updated to 2.48.8.

## [2.48.7-c1.0] - 2026-11-20

### Changed
- n8n updated to 2.48.7.

## [2.48.6-c1.0] - 2026-11-19

### Changed
- n8n updated to 2.48.6.

## [2.48.5-c1.0] - 2026-11-18

### Changed
- n8n updated to 2.48.5.

## [2.48.4-c1.0] - 2026-11-17

### Changed
- n8n updated to 2.48.4.

## [2.47.7-c1.0] - 2026-11-13

### Changed
- n8n updated to 2.47.7.

## [2.47.5-c1.0] - 2026-11-12

### Changed
- n8n updated to 2.47.5.

## [2.47.4-c1.0] - 2026-11-11

### Changed
- n8n updated to 2.47.4.

## [2.47.3-c1.0] - 2026-11-10

### Changed
- n8n updated to 2.47.3.

## [2.46.7-c1.0] - 2026-11-09

### Changed
- n8n updated to 2.46.7.

## [2.46.6-c1.0] - 2026-11-05

### Changed
- n8n updated to 2.46.6.

## [2.46.5-c1.0] - 2026-11-04

### Changed
- n8n updated to 2.46.5.

## [2.46.4-c1.0] - 2026-11-03

### Changed
- n8n updated to 2.46.4.

## [2.45.7-c1.0] - 2026-10-30

### Changed
- n8n updated to 2.45.7.

## [2.45.6-c1.0] - 2026-10-29

### Changed
- n8n updated to 2.45.6.

## [2.45.5-c1.0] - 2026-10-28

### Changed
- n8n updated to 2.45.5.

## [2.44.7-c1.0] - 2026-10-26

### Changed
- n8n updated to 2.44.7.

## [2.44.6-c1.0] - 2026-10-23

### Changed
- n8n updated to 2.44.6.

## [2.44.5-c1.0] - 2026-10-21

### Changed
- n8n updated to 2.44.5.

## [2.43.8-c1.0] - 2026-10-19

### Changed
- Схема версий: тег — версия n8n плюс наш минор и патч (`2.43.8-c1.0`).
  Апстрим-версия видна сразу, свои изменения — в `c1.1`, `c1.2` и далее.

## [1.0.3] - 2026-10-19

### Changed
- n8n updated to 2.43.8.

## [1.0.2] - 2026-10-19

### Changed
- Default `N8N_VERSION` raised to 2.41.6 so the published image matches the running
  instance; the previous default would have deployed an older n8n.

## [1.0.1] - 2026-10-19

### Changed
- Repository renamed to `n8n-media-toolkit`: the name now says what the image adds —
  the media toolchain for PDF and image workflows.

## [1.0.0] - 2026-10-19

First release.

### Added
- n8n image built from npm with the version pinned by the `N8N_VERSION` build argument.
- Media and document toolchain: Ghostscript, GraphicsMagick, Python 3 with build tools.
- `tini` as entrypoint and `su-exec` for init scripts; the container runs as `node`.
