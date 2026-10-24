# Changelog

All notable changes to `tiny_sheetmusic` are documented here.
The full history is in [`changelog.md`](changelog.md).

## [0.2.0] - 2026-10-24

### Added

- **Staff size per score** (issue #2). The sheet music dialogue has a *Staff size* choice: the
  site default, small, medium or large. Every score is now drawn at its staff size whatever its
  length, so scores on the same page match, and the preview shows the size readers will see.
- **Play button per score** (issue #1). A *Play button* choice shows or hides the play button on
  this score, overriding the site default. It is offered only when the site lets authors override
  the default (a `local_sheetmusic` setting).

### Fixed

- Editing a score no longer drops class tokens the editor does not recognise, so content written
  by a newer version of the suite survives being edited by this one.

### Changed

- Requires `local_sheetmusic` 0.3.0. Upgrade the three sheet music plugins together.

No database changes.
