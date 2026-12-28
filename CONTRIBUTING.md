# Contributing to ar_flutter_reloaded

Thank you for helping make Flutter AR more reliable. We welcome docs, tests, reproducible device reports and targeted native fixes, not just code changes.

## Before coding
1. Read [ROADMAP.md](ROADMAP.md) and existing [issues/PRs](https://github.com/TheJenilDGohel/ar_flutter_reloaded/issues). PR #1 already covers toolchain and example work.
2. Claim an issue with proposed scope and test approach; one owner per issue where practical. Wait for maintainer agreement before substantial implementation. Small doc typo fixes may proceed directly.
3. Fork, create a focused branch from master, keep commits small. Do not add third-party credentials, confidential images, precise locations, paid services or unrelated dependency updates.

## Setup
Use the Flutter stable SDK initially, record `flutter --version` and `flutter doctor -v`. Run `flutter pub get`, `flutter analyze`, `flutter test` from root. Known baseline may fail; attach logs rather than hiding failures. The example application is absent on master pending PR #1 review; do not claim a device build before restoring it. For Android use Android Studio/JDK/SDK aligned with the selected Flutter-supported Gradle toolchain; for iOS use macOS/Xcode and current Flutter-supported dependency integration. No paid account or Firebase is needed for local-scene contributions.

## What reviewers need
- Reproduction steps, expected vs observed, exact SDK/OS/device versions.
- Small patch with a regression test; if native-only, attach device evidence or explicitly mark untested.
- Analyze/test results; build logs separately for Android/iOS. Report which devices and renderer paths actually ran.
- For native UI: supported/unsupported states, denied/revoked permission, background/foreground, repeated mount/unmount, camera unavailable, no crash/leak.
- For cloud work: use mocks, no keys or billing; do not collect real scenes or location without consent.
- Preserve applicable upstream MIT attribution and asset licenses.
- Accessibility: AR fallback/helper UI must have readable labels, actionable errors, accessible controls and focus; AR camera output alone is not a screen-reader interaction.

## Review rhythm
Maintainer checks new issues weekly; contributors can ask for help without opening duplicate PRs. When review is delayed, add useful test evidence rather than nudging repeatedly. The maintainer may close unmaintained proposals after discussion. Release decisions require both platform evidence and explicit owner review.
