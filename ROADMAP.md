# Maintenance restart roadmap (2026-12-28; draft)

## Verdict
GO for a tightly scoped maintenance recovery, HOLD promotion and releases. The aim is a common Flutter AR API with documented real-device evidence, optional privacy-conscious collaboration and simple migration. Competitors already support cross-platform AR; this is a proposed quality objective, not a feature advantage today.

## Evidence and market
Snapshot master c3e9ac744dd91e8ca7636e6243e08f7a2272210b. GitHub lists 0 stars, 2 forks, 1 open PR, no separate open issues; PR #1 (December 25, 2024) claims Flutter 3.27/Gradle 8.12 but has not merged. It modifies native identifiers, docs, licensing and example files, so review as a whole. No `example/` on master. README points to incorrect CariusLars repository and assumes ^0.7.3; pubspec 0.0.1, changelog 1.0.0, podspec 0.6.2 and file/name mismatch. Direct public pub.dev API returned HTTP 404 NoSuchKey on 2026-12-28; no public package at this exact name was found. Avoid pub.dev installation marketing.

Competitor snapshot from package pages (no independent device testing):
- [ar_flutter_plugin 0.7.3](https://pub.dev/packages/ar_flutter_plugin): original common iOS/Android API, model placement and shared Anchors. Mature predecessor but stale.
- [ar_flutter_plugin_2 0.0.3](https://pub.dev/packages/ar_flutter_plugin_2): migrated Android renderer to SceneView, supports animations and familiar API.
- [flutter_reality 0.1.0](https://pub.dev/packages/flutter_reality), [changelog](https://pub.dev/packages/flutter_reality/changelog): further fork describes Pigeon, AGP 9.0.1, compile/target 36 and native lifecycle fixes. Direct strongest competitor. Its claims are publisher reports, not our benchmarks.
- [arkit_plugin 1.5.0](https://pub.dev/packages/arkit_plugin): iOS-specific ARKit features and Swift Package Manager guidance; right fit for deeper Apple-only work.
- [arcore_flutter_plus](https://pub.dev/packages/arcore_flutter_plus): Android-specific modern Flutter ARCore wrapper.
- [ar_measure_flutter 0.1.1](https://pub.dev/packages/ar_measure_flutter): cross-platform measurement/reticle/camera matrices niche. Don't duplicate.
- [ar_flutter_plugin_plus](https://pub.dev/packages/ar_flutter_plugin_plus), [ar_flutter_plugin_flash](https://pub.dev/packages/ar_flutter_plugin_flash): more forks with overlapping API/features.
- Google archived [Sceneform](https://github.com/google-ar/sceneform-android-sdk) in 2020. Current source uses 1.17.1, ARCore 1.46.0, compileSdk 34, minSdk 24, AGP 4.1.3, Kotlin 2.0.21, Java17. Never infer compatibility from declarations alone. [Android 16 KB guidance](https://developer.android.com/guide/practices/page-sizes) requires checking transitive native binaries, not just Gradle.
- iOS pod snapshot: deployment 13.0, Swift5.0, GLTFSceneKit, SwiftJWT and ARCoreNanoPbUpdated/CloudAnchors ~1.46.0.2; no supported contemporary Xcode/Flutter integration evidence.
- License: [upstream MIT](https://github.com/CariusLars/ar_flutter_plugin/blob/main/LICENSE) has original 2021 Lars Carius notice; current LICENSE only 2024 Jenil D Gohel. Draft restores upstream notice. Verify additional inherited notices/assets before redistribution.

## Priorities (estimated scope, not promised delivery)
| Gate | Work | Contributor outcome |
|---|---|---|
| 0 / maintainer, immediate | Correct version/links/docs, licensing, remove unsafe cloud-key instructions; review #1 and full changes | Avoid misleading install and unsafe integration. |
| 1 / week 1 | Restore local scene example, analyze/test and Android/iOS build baselines for pinned stable Flutter, capabilities and error states | Newcomers can reproduce issues without backend secrets. |
| 2 / weeks 2–3 | Platform-view lifecycle and callbacks, Android renderer/toolchain/16KB proof, iOS integration, permission fallback | Fewer blank camera screens and hangs; measure using repeatable device scenarios. |
| 3 / weeks 4–6 | Secure optional cloud protocol and typed callback parity, real cross-device tests only after owner approves free/no billing path | Shared AR without unsafe keys or silent failures. |
| 4 / only after evidence | Compare migration/API vs flutter_reality; decide whether independent package or upstream collaboration; publication only if owner approves | No fragmented ecosystem merely for stars. |

## Release/test gate
Record exact Flutter/Dart, AGP, Kotlin, JDK, Android SDK, ARCore services, OS/API/device, Xcode, integration method, iOS deployment target, renderer dependency versions. CI: lint/analyze + deterministic channel/model tests; example Android debug APK, release AAB + 16KB alignment (native transitive libs); iOS simulator compilation and unsigned build on included CI if available. Real supported Android and iPhone: camera permission denied/granted/revoked; install/update/unavailable; plane detection, local licensed GLB placement and manipulation; snapshot; background/foreground, ten open-close cycles, camera unavailable without app termination, unsupported non-AR fallback. Track each platform separately (pass/fail/unverified). Cloud tests mocked until permission for a securely configured provider and free capacity; no production credentials.
 
## Sustainable rhythm
First week: max 3 bounded public beginner issues, only after baseline and owner approval. Weekly 30–45 min triage and PR review; fortnightly evidence-backed roadmap update; monthly maintainer decision about next release. No arbitrary deadlines, empty issues, automated comments, mass promotion or fake users. Promote one real reproducible demo after readiness; invite ARKit/ARCore users to test specific scenarios with explicit hardware list. Success = reproducible bug reports, time-to-first-successful-local-scene, native test coverage and accepted external improvements, not stars alone. If no meaningful maintained differentiation by six weeks, collaborate upstream rather than create another fork.
