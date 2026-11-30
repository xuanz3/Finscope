# Architecture

- `lib/core`: candle validation and viewport, replay, deterministic simulation accounting, portfolio book and SQLite storage.
- `lib/design_system`: colors, motion tokens and reusable styles.
- `lib/widgets`: chart painters and interactive primitives.
- `lib/features`: adaptive workspace and persisted application model.
- `test`: unit and widget tests.
- `scripts`: native bootstrap, package generation and guarded Git publishing.

SQLite stores a versioned key/value snapshot of the workspace and a log of replay actions. Imported data does not change during a session. The app requires no cloud service; data stays local unless explicitly exported or published.

The replay view and execution engine do not expose future bars during a replay. The separate market browser can still show the full imported series, so the app is not intended for anti-cheat enforcement.
