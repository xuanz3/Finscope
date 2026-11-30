# Release and deployment guide

## Local development

Run `bash SETUP_AND_RUN.command` on macOS to bootstrap platform runners, install icons, resolve dependencies, analyze, test, build the application and package a local DMG. To preview the independent product site, run:

```sh
python3 -m http.server 8080 --directory site
```

The interactive website preview uses sample data rather than native application screenshots.

## Release workflow

1. Review changes and run Flutter analysis, tests and platform smoke tests.
2. Open a pull request against `main` and review CI before merging. `PUBLISH_TO_GITHUB.command` is an optional guarded publishing helper; it copies source changes into a fresh feature branch and does not force push or merge automatically.
3. Select a new release-candidate tag that matches the application version. In GitHub Actions, dispatch the Platform Packages workflow on `main` with that tag. `RELEASE_AFTER_MERGE.command` targets RC7 and must be updated for a subsequent release.
4. The workflow builds macOS, Windows and Android packages and checks unsigned iOS compilation. Successful jobs produce a draft prerelease containing three packages and SHA-256 checksums.
5. Review the draft and test the packages before publication. The website discovers published release assets through the GitHub Releases API.

Current preview: [v1.0.0-rc.7](https://github.com/xuanz3/Finscope/releases/tag/v1.0.0-rc.7).

## Signing and platform limitations

Preview macOS and Windows installers are not notarized or production code-signed. Android distribution requires production signing. iOS/iPadOS requires Apple signing and a distribution channel such as TestFlight or the App Store; an unsigned compile check is not an installable IPA. Do not disable platform security protections to install a preview.

Local profile flows do not provide real OAuth or SMS authentication. Market data is historical, reference or sample data, and the application does not execute real trades. Editorial asset credits are documented in [EDITORIAL_ASSETS.md](EDITORIAL_ASSETS.md).

## Cloudflare Pages

Connect `xuanz3/Finscope` using Git integration.

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Root directory | Repository root |
| Build command | `exit 0` |
| Build output directory | `site` |
| Environment variables | None required |

Hosted website: https://finscope-6jv.pages.dev/.

The download dialog links to published `browser_download_url` values. Expected assets are `Finscope-macOS.dmg`, `Finscope-Windows-Setup.exe` and `Finscope-Android.apk`. Unavailable assets remain disabled. Installers are distributed through GitHub Releases, not Cloudflare Pages.
