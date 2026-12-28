# ar_flutter_reloaded

> **Maintenance restart — not production-ready.** Current device and toolchain compatibility is unverified. Do not use the historical install/version instructions.

A Flutter plugin adapted from [ar_flutter_plugin](https://github.com/CariusLars/ar_flutter_plugin), targeting ARCore on Android and ARKit on iOS through a common Flutter API. The repository contains session management, model placement, anchors and transformation gestures. Shared Cloud Anchors are an experimental, currently blocked path; **do not bundle service-account private keys in mobile apps**.

## Where contributors can help

Our goal is a small, documented, tested cross-platform AR foundation, not a feature race. A reproducible local scene, safe capability/permission handling, lifecycle reliability and platform parity would save developers repeated native troubleshooting.

- [Current roadmap](ROADMAP.md)
- [Contribution instructions](CONTRIBUTING.md)
- [Issues and pull requests](https://github.com/TheJenilDGohel/ar_flutter_reloaded/issues)
- [Existing toolchain/example PR #1](https://github.com/TheJenilDGohel/ar_flutter_reloaded/pull/1): review first, do not duplicate.

## Development installation (repository only)

At this snapshot, pubspec declares version 0.0.1, but the public pub.dev package API returned HTTP 404. Use a local clone to develop, not an assumed version from pub.dev.

```sh
git clone https://github.com/TheJenilDGohel/ar_flutter_reloaded.git
cd ar_flutter_reloaded
flutter pub get
flutter analyze
flutter test
```

These are intended development commands, not a claimed successful current build. A runnable example is not yet present on master. Check the roadmap for integration testing and compatibility evidence. Native AR requires a supported physical device and camera permission. See [Android device/installation guidance](https://developers.google.com/ar/develop/java/enable-arcore) and [Apple capability and permission guidance](https://developer.apple.com/documentation/arkit/verifying-device-support-and-user-permission).

## Architecture

![Plugin architecture](AR_Plugin_Architecture_highlevel.svg)

Dart API: `lib/widgets/ar_view.dart`, `lib/managers/`, `lib/models/`. Native implementations: `android/src/main/kotlin/`, `ios/Classes/`.

## Credit and license

Adapted from Lars Carius's [ar_flutter_plugin](https://github.com/CariusLars/ar_flutter_plugin). The original project acknowledges [arkit_flutter_plugin](https://github.com/olexale/arkit_flutter_plugin) by Oleksandr Leuschenko and [arcore_flutter_plugin](https://github.com/giandifra/arcore_flutter_plugin) by Gian Marco Di Francesco. Preserve applicable original license notices when redistributing code; see [LICENSE](LICENSE).
