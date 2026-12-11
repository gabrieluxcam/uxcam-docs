---
title: Mask Sensitive Data in Flutter Apps
excerpt: Hide sensitive data and PII from session recordings in your Flutter app
deprecated: false
hidden: false
metadata:
  title: 'Sensitive Data Occlusion - UXCam Flutter SDK'
  description: >-
    How to mask sensitive data in Flutter apps with UXCam: hide single widgets
    with OccludeWrapper, cover or blur whole screens from code or from the
    dashboard, and what each option supports on iOS and Android.
  robots: index
next:
  description: 'Hide sensitive data and PII from session recordings in your Flutter app'
---
UXCam draws masks (occlusions) on the device, before a session is uploaded, so masked content is never sent to UXCam servers. Don't rely on automatic masking in a Flutter app: wrap each sensitive widget or set a screen rule, then check the result in a replay.

> 📘 Code and support table checked against flutter_uxcam 2.10.4 (Android SDK 3.13.0, iOS SDK 3.12.0) on 10 Dec 2026.

<OcclusionDemo />

## What you can mask

Not every option behaves the same on iOS and Android. This table is the reference; the sections below show the code.

| Option | iOS | Android | Notes |
|--------|:---:|:-------:|-------|
| Hide one widget with `OccludeWrapper` | ✅ | ✅ | Always a solid red box. Blur or a custom colour per widget is not available. |
| Cover a screen with `FlutterUXOverlay` | ✅ | ✅ | |
| Overlay `color` | ✅ | ❌ | On Android the overlay is always red (flutter_uxcam 2.10.4 and earlier). |
| Blur a screen with `FlutterUXBlur` | ✅ | ✅ | `blurRadius` defaults to 10. |
| Limit a mask to `screens` | ✅ | ✅ | |
| `excludeMentionedScreens`, set at start | ✅ | ✅ | Masks every screen except the listed ones. |
| `excludeMentionedScreens`, set with `applyOcclusion` | ❌ | ✅ | iOS ignores it and masks only the listed screens (2.10.4 and earlier). |
| `await` on `applyOcclusion` / `removeOcclusion` | ❌ | ✅ | On iOS the call works but its `Future` never completes (2.10.4 and earlier). |
| `hideGestures` | ✅ | ✅ | Defaults to `true`: gestures on the masked screen are not recorded. |
| Record screens protected with `FLAG_SECURE` | n/a | ✅ | `enableSecureWindowCapture`, experimental, from 2.10.4. |

For Flutter Web, see [Flutter Web](#flutter-web) below.

## Hide a single widget

Wrap the widget in `OccludeWrapper`. It is covered with a solid red box in the recording, and the rest of the screen stays visible.

```dart
import 'package:flutter_uxcam/flutter_uxcam.dart';

const OccludeWrapper(
  child: Text('4111 1111 1111 1111'),
)
```

## Hide or blur whole screens

### Set the rules at start (recommended)

Pass the masks in the start configuration. This is the only way that behaves the same on iOS and Android.

```dart
import 'package:flutter_uxcam/flutter_uxcam.dart';

final overlay = FlutterUXOverlay(
  screens: ['PaymentScreen'],
);

final blurEverythingElse = FlutterUXBlur(
  blurRadius: 10,
  screens: ['HomeScreen', 'SettingsScreen'],
  excludeMentionedScreens: true, // blur every screen except these two
);

final config = FlutterUxConfig(
  userAppKey: 'YOUR_APP_KEY',
  occlusions: [overlay, blurEverythingElse],
);
FlutterUxcam.startWithConfiguration(config);
```

| Option | Applies to | Default | What it does |
|--------|------------|---------|--------------|
| `screens` | Overlay, blur | all screens | Screen names the mask applies to. |
| `excludeMentionedScreens` | Overlay, blur | `false` | When `true`, the mask applies to every screen except `screens`. |
| `hideGestures` | Overlay, blur | `true` | When `true`, gestures on the masked screen are not recorded. |
| `color` | Overlay | red | iOS only. See the table above. |
| `blurRadius` | Blur | 10 | Higher values blur more. |

<Image align="center" alt="Blur radius customisation examples" border={false} caption="Blur radius customisation examples" src="https://files.readme.io/72a8f8d-Blur_Results_Comparison_-_Product_Development_-_Confluence.png" />

### Change a mask while the app is running

```dart
final overlay = FlutterUXOverlay(screens: ['PaymentScreen']);

FlutterUxcam.applyOcclusion(overlay);   // start masking
FlutterUxcam.removeOcclusion(overlay);  // stop masking
```

> 🚧 On iOS, with flutter_uxcam 2.10.4 and earlier
>
> * Do not `await` these two calls. The mask is applied, but the `Future` never completes, so code after the `await` does not run.
> * `excludeMentionedScreens` is ignored here. To mask every screen except some, set the rule at start.
> * `removeOcclusion` removes every mask of that type that was added with `applyOcclusion` (all overlays, or all blurs), not only the one you pass. Masks set at start are not affected.

### Turn hiding on and off from your code

When you can't name the screen in a rule, turn hiding on when the user enters the sensitive screen and off when they leave it. While it is on, the recording is hidden on every screen, so remember to turn it off.

```dart
FlutterUxcam.occludeSensitiveScreen(true);   // hide until turned off
FlutterUxcam.occludeSensitiveScreen(false);  // show again
```

## Rules from the dashboard, without code

Screen-level rules can also be set in your app's settings in the UXCam dashboard, under **Video Recording Privacy**: record, cover or blur all screens, or specific ones.

<Image align="center" alt="Blur option will also enable you to select the blur radius (strength) once selected." border={false} caption="Blur option will also enable you to select the blur radius (strength) once selected." src="https://files.readme.io/751b737-image.png" />

![](https://files.readme.io/6b8810f-small-Staging_-_UXCam_Dashboard.png)

* Dashboard rules take priority over rules set in code. Among code rules, one set with `applyOcclusion` takes priority over one set at start.
* Hiding a single widget always needs `OccludeWrapper`.

## Screens protected with FLAG_SECURE (Android)

Secure screens (for example those protected by Promon Shield) record as black. If you turn on `enableSecureWindowCapture` (experimental, from flutter_uxcam 2.10.4), they record normally, so mask their sensitive content with the options above. See [Recording secure screens](/docs/advanced-configuration-and-apis#recording-secure-screens-android-experimental).

## Flutter Web

`OccludeWrapper` works on Flutter Web. Screen masks do not:

* `occlusions` in the start configuration is ignored.
* `applyOcclusion`, `removeOcclusion` and `occludeSensitiveScreen` throw a `PlatformException` with the code `UNSUPPORTED`, so skip them on web (for example with `kIsWeb`).

See [Flutter Web platform support](/docs/flutter-web-platform-support) for everything that differs on web.

## Sensitive data inside WebViews

WebViews need their own setup. See [Sensitive Data Occlusion in WebViews](/docs/sensitive-views-inside-webviews).

## Check your masks

Record a test session on each platform and watch the replay before you release. Confirm that every masked field is unreadable on the screens where it appears.
