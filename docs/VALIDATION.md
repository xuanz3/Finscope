# Validation status

## Current automated checks

- [Finscope CI, 30 November 2026](https://github.com/xuanz3/Finscope/actions/runs/46368002190): successful Flutter dependency resolution, analysis and automated tests with coverage.
- [RC7 platform workflow](https://github.com/xuanz3/Finscope/actions/runs/44866562259): successful macOS, Windows, Android and unsigned iOS build checks, followed by prerelease packaging.
- [Published RC7](https://github.com/xuanz3/Finscope/releases/tag/v1.0.0-rc.7): macOS DMG, Windows installer, Android APK and SHA-256 checksums.

## Remaining acceptance

Physical-device installation and application smoke tests, production code signing, macOS notarization, iOS distribution, ECB download behaviour and measured frame timing remain separate verification tasks. Successful CI does not establish production readiness or device-wide compatibility.

## Historical scope

Earlier source-only candidates were checked for shell syntax and archive integrity without a Flutter toolchain. Those checks did not include Dart execution, native package generation or FPS measurement. Current automated results are recorded above; historical design documents retain their original milestone scope.

See [release gates](RELEASE_CHECKLIST.md) and [GitHub Actions](https://github.com/xuanz3/Finscope/actions).
