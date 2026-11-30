# Finscope

A local-first Flutter workspace for financial research, chart analysis, portfolio tracking and historical trading simulation.

[Product website](https://finscope-6jv.pages.dev/) · [Preview releases](https://github.com/xuanz3/Finscope/releases) · [Architecture](docs/ARCHITECTURE.md) · [Release guide](docs/LAUNCH.md)

Current preview: **v1.0.0-rc.7**. Maintainer: Xuanze Chen.

## Features

- Markets: searchable instruments, watchlist, breadth, screener, heatmap and instrument details.
- Charts: candlesticks, reference-rate lines, SMA, EMA, Bollinger bands, zoom, pan, crosshair and trend lines.
- Replay: next-observation execution, OHLC market/limit/stop orders, spreads, commissions, slippage, margin, protective stops and saved sessions.
- Portfolio: independent AUD transaction ledger, manually marked holdings and allocation.
- Research: return rankings, correlations and a historical event archive.
- Strategy Lab: configurable SMA long/flat backtests using the replay execution engine.
- Local profiles, analytics, journal, dataset management, SQLite persistence and JSON backup/restore.

Finscope does not connect to a brokerage or execute real trades. Google and phone account flows are local simulations, not remote authentication; local workspace data are shared between profiles and are not encrypted.

## Download

[RC7 preview packages](https://github.com/xuanz3/Finscope/releases/tag/v1.0.0-rc.7) include a macOS DMG, Windows installer, Android APK and SHA-256 checksums. These are preview builds, not production-signed distributions. iOS/iPadOS is a build target; no public installable iOS package is provided.

## Build from source (macOS)

Install Flutter, Xcode and CocoaPods, then run:

```sh
git clone https://github.com/xuanz3/Finscope.git
cd Finscope
bash SETUP_AND_RUN.command
```

The script generates missing platform runners, resolves dependencies, runs analysis and tests, builds the macOS application, packages `dist/Finscope-macOS.dmg` and opens the application. See [release operations](docs/LAUNCH.md) for the other platform targets.

## Architecture

| Directory | Responsibility |
| --- | --- |
| `lib/core/` | Financial models, data ingestion, replay, trading, portfolio and persistence |
| `lib/features/` | Application state and responsive workspaces |
| `lib/design_system/` | Theme and motion tokens |
| `lib/widgets/` | Charts and reusable interface components |
| `test/` | Unit and widget tests |
| `scripts/` | Platform setup and packaging |
| `site/` | Independent static product website |

## Market data and simulation

Bundled sample datasets are synthetic and labelled. Data Manager supports ECB daily reference exchange rates and authorised OHLC CSV imports. ECB observations are non-executable reference points rather than intraday OHLC quotes; only market-order simulation is available for those datasets. Fills use the next observation and configured execution friction.

OHLC CSV header: `date,open,high,low,close,aud_per_quote`.

Source: [ECB Data Portal](https://data.ecb.europa.eu/help/api/data-examples). Historical event imagery is thematic; see [asset credits](docs/EDITORIAL_ASSETS.md). No live market feed or real order execution is included. Simulation results are not investment advice.

## Verification

```sh
flutter pub get
flutter analyze --no-fatal-infos
flutter test --coverage
```

The [CI run on 30 November 2026](https://github.com/xuanz3/Finscope/actions/runs/46368002190) completed successfully. RC7 packages were published after successful platform CI. Physical-device acceptance, production signing, ECB runtime download validation and measured 60/120 FPS performance remain separate verification tasks. See [validation](docs/VALIDATION.md) and the [release checklist](docs/RELEASE_CHECKLIST.md).

## Website deployment

Cloudflare Pages serves `site/` from `main`. Installer downloads link to the public GitHub Releases API. See [release and deployment configuration](docs/LAUNCH.md).
