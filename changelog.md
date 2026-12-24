# Changelog

All notable changes to `tiny_sheetmusic` are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.1] - 2026-12-24

### Fixed

- `amd/src/ui.js`: the `alive` flag set by a `ModalEvents.destroyed` listener on the modal root
  never changed, because core's `destroy()` removes the root (unbinding its handlers) before it
  triggers the event, so a dialogue closed by the author was destroyed twice. The listener is
  gone; the dialogue is destroyed only while `modal.getRoot()[0].isConnected`.

### Changed

- README: minimum `local_sheetmusic` corrected to 0.3.0 (2026102400), matching `version.php`.
- `.gitattributes` export-ignores `package.json` and `package-lock.json` (test-only Node files).

## [0.2.0] - 2026-10-24

### Added

- Dialogue controls for staff size (issue #2) and play button (issue #1), both requested by
  mattgig (Matthias Giger) (template `editorbody`, regions `scale` and `play`). The choices are
  written as `sheetmusic-scale-{s,m,l}`, `sheetmusic-play` and `sheetmusic-noplay` after the
  format token (`markup.buildScoreHtml()`) and read back by `markup.optionsOf()`. The play control
  appears only when `display::playback_overridable()`.
- Plugin configuration `defaultscale`, `playbackdefault` and `playbackoverridable`.
- The preview follows the staff-size choice through `local_sheetmusic/editor`'s `EVENT_DISPLAY`.

### Fixed

- The edit path rebuilt the `<pre>` with only the marker and format tokens, dropping every other
  class. Unrecognised tokens are now carried over (RELATIONS.md §A3).

### Changed

- Dependency pin raised to `local_sheetmusic` 2026102400 (0.3.0).

## [0.1.2] - 2026-10-04

### Changed

- Maturity is now Beta (`MATURITY_BETA`); it was Alpha.
- composer.json requires `moodle/moodle` `^4.5 || ^5.0` instead of `>=4.5 <5.4`: the explicit
  upper cap is dropped so later Moodle 5.x releases are not excluded.
- CI tests `MOODLE_503_STABLE` (PHP 8.3–8.4, PostgreSQL 17, MariaDB 11.4) instead of Moodle
  `main`, now that Moodle 5.3 is released.
- README: playback is available in the editor's preview and on saved scores (it comes from
  local_sheetmusic); only MIDI-keyboard input and Braille output are still to come.

## [0.1.1] - 2026-10-04

### Added

- `composer.json` (package `adamjenkins/moodle-tiny_sheetmusic`, type `moodle-tiny`), requiring
  `moodle/moodle` `>=4.5 <5.4` and `adamjenkins/moodle-local_sheetmusic` `>=0.1 <1.0`, matching
  `$plugin->supported` and the `local_sheetmusic` dependency in `version.php`.

### Changed

- Declare Moodle 5.3 support (`$plugin->supported = [405, 503]`).
- The headings in the MIDI import help (`tiny_sheetmusic/midihelp`) are `<h3 class="h6">` instead
  of `<h6>`, so the dialogue's content headings start at level 3 below its `<h2>` title, as the
  Moodle 5.3 modal guidance asks. They render at the same size as before.

## [0.1.0] - 2026-08-22

### Added

- Initial release. A TinyMCE subplugin adding a sheet music button and **Insert** menu item to
  Moodle's editor, with the `tiny/sheetmusic:use` capability and a per-context `plugininfo`.
- The editing dialogue: a save/cancel modal hosting `local_sheetmusic/editor`, with the engine's
  import, export and MIDI adjust controls inside it. A score that does not engrave cannot be
  inserted — the save is vetoed and the reason is shown in the dialogue.
- The insert path writes the stored-content contract: entity-encoded plain text inside a `<pre>`,
  the `sheetmusic` class token first, then the format token, and minimal escaping only.
- The edit path: clicking a score in the field reopens it with its source parsed back, located by
  the `sheetmusic` marker class alone. A score stored in a format the editor cannot write is
  recognised and left alone, with a reason, rather than silently rewritten.
- The author is warned when `filter_sheetmusic` is not active in the current context, so a score
  is not silently stored as text that will never be engraved. The probe degrades to "assume
  active" and never blocks authoring.

Scores authored here can be played from `local_sheetmusic` 0.2.0 onwards, in the editor's preview
and wherever the filter renders them; this plugin needed no change for that.
