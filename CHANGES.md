# Changelog

All notable changes to `tiny_sheetmusic` are documented here.
The full history is in [`changelog.md`](changelog.md).

## [0.2.1] - 2026-12-24

### Fixed

- Closing the sheet music dialogue no longer tries to close it a second time. Nothing visible
  changes: the check meant to prevent this never worked, and it has been replaced by one that
  does.

### Changed

- The README now gives the right minimum version of `local_sheetmusic`: 0.3.0 (2026102400),
  as this plugin has required since 0.2.0.
- The release package leaves out `package.json` and `package-lock.json`, which are only used
  by the developer tests.

No database changes.

## [0.2.0] - 2026-10-24

### Added

- **Staff size per score** (issue #2, requested by mattgig (Matthias Giger)). The sheet music dialogue has a *Staff size* choice: the
  site default, small, medium or large. Every score is now drawn at its staff size whatever its
  length, so scores on the same page match, and the preview shows the size readers will see.
- **Play button per score** (issue #1, requested by mattgig (Matthias Giger)). A *Play button* choice shows or hides the play button on
  this score, overriding the site default. It is offered only when the site lets authors override
  the default (a `local_sheetmusic` setting).

### Fixed

- Editing a score no longer drops class tokens the editor does not recognise, so content written
  by a newer version of the suite survives being edited by this one.

### Changed

- Requires `local_sheetmusic` 0.3.0. Upgrade the three sheet music plugins together.

No database changes.
