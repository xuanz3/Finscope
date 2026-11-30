# Finscope Experience RC4

- One level of primary navigation; context header and local account access.
- Original navigation glyphs, hover elevation, pressed feedback, crossfade/slide transitions, interpolated market values and chart arrival.
- Overview rotates available local symbols every eight seconds; selecting a symbol manually pauses rotation. Archive carousel rotates every seven seconds and supports manual navigation and pause. Reduced-motion preference disables automatic motion. Displayed observations remain labelled as local or sample data; the carousel does not simulate a live feed.
- Fifteen bundled editorial illustrations, optional curated photographic enhancement, and visual library.
- Local profile creation, avatar selection, simulated Google and phone options, simulated code flow, profile switching, sign-out, preferences, unlinking and deletion. Password verifier uses PBKDF2-HMAC-SHA256 with random salt and 120,000 iterations. No remote authentication, actual SMS, or secure multi-user isolation. Do not use real credentials. Market workspace remains shared on the device; local data are not encrypted.
- Data workspace now has dataset inventory, counts and functional import/download/backup/restore tiles.

## Validation
At RC4, source checks covered archive integrity, shell syntax and asset presence. Flutter analysis, widget tests, native compilation, motion performance and device acceptance were not verified at that milestone. Engine tests were retained and local account tests added. See [current validation](VALIDATION.md) for later CI and release results.
