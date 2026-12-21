---
title: Cordova
excerpt: ''
deprecated: false
hidden: false
icon: fa-solid fa-mobile-screen-button
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
### Cordova

### V. 4.0.0 - December 21, 2026

- **Breaking:** The iOS SDK is now installed through Swift Package Manager. CocoaPods is no longer supported. If your iOS project can't use Swift packages, stay on 3.8.6.
- **Breaking:** iOS requires cordova-ios 8.0.1 or later, or a Capacitor 6, 7 or 8 iOS project that uses Swift Package Manager, and a deployment target of iOS 15.0 or later. If your project's cordova-ios is earlier than 8.0.1, `cordova plugin add cordova-uxcam` installs 3.8.6.
- **Breaking:** The `@capacitor/core` peer dependency now starts at 6.0.0. Apps on Capacitor 2 to 5 stay on 3.8.6.
- Updated iOS SDK to 3.13.1 and Android SDK to 3.14.0.
- `UXCamOcclusionType.Blur` and `UXCamOcclusionType.OccludeAllTextFields` now apply the occlusion their names say. Before, each applied the other. Apps that pass the numbers, for example `type: 3` for blur, see no change. `AITextOcclusion` now works on iOS as well as Android.
- On iOS, `applyOcclusion` now covers only the screens listed in `screens`, as it already does on Android. An occlusion with `excludeMentionedScreens: true` still covers every screen on iOS when it is applied with `applyOcclusion`.
- Android now applies `enableNetworkLogging` from `startWithConfiguration`. Before, Android ignored it.
- `startWithConfiguration` and `startWithKey` called while a session is recording now return that session's URL and start nothing.
- `setUserProperty` now accepts a number as the value. Other value types are rejected with an error.
- Deprecated since 3.8.5, and to be removed in a future release: `optIntoSchematicRecordings`, `optOutOfSchematicRecordings` and `optInSchematicRecordingStatus`. Use `optIntoVideoRecordings`, `optOutOfVideoRecordings` and `optInVideoRecordingStatus`.
- See [Upgrading to Cordova Plugin 4.0.0](/docs/cordova-upgrade-guide).
### V. 3.8.6 - December 4, 2026

- Updated iOS SDK to 3.12.0 and Android SDK to 3.13.0.
- This is the last version that installs the iOS SDK through CocoaPods.
### V. 3.8.5 - October 13, 2026

- Updated iOS SDK to 3.11.1 and Android SDK to 3.11.2.
### V. 3.8.4 - August 26, 2026

- Updated iOS SDK to 3.10.2 and Android SDK to 3.10.9.

#### V. 3.8.2 (March 20th, 2025)

- Fixed issue with sdk not being integrated for some cordova apps
- Update iOS SDK to 3.7.11 and android SDK to 3.8.14

#### V. 3.7.0 (September 25, 2025)

- Update Android and iOS dependencies to 3.7.4 and 3.7.1
- AI Text Occlusion

#### V. 3.6.5 (April 7, 2025)

- Updated iOS dependency to 3.6.23
- Updated Android dependency to 3.6.39

#### V. 3.6.4 (November 28, 2024)

- Updated iOS dependency to 3.6.19
- Updated Android dependency to 3.6.34

#### V. 3.6.3 (June 28, 2024)

- Updated iOS dependency to 3.6.14
- Updated Android dependency to 3.6.24

#### V. 3.6.2 (October 18, 2023)

- Updated iOS dependency to 3.6.6
- Updated Android dependency to 3.6.16

#### V. 3.6.1 (July 6, 2023)

- Updated iOS dependency to 3.6.4

#### V. 3.6.0 (May 12, 2023)

- Updated iOS dependency to 3.6.2
- Updated Android dependency to 3.6.4

#### V. 3.5.2 (December 29, 2022)

- UXCam session URL is returned after successful start on Android platform (already available on iOS)
- Fixed issue related to occlusion flickering on custom webview (iOS)
- Fixed text fields not occluding properly (iOS)
- Fixed memory level crash issue while recording video (iOS)
- Updated Android SDK to 3.5.2 and iOS SDK to 3.5.1

#### V. 3.5.1 (September 15, 2022)

- iOS SDK updated to v3.4.3
- Android SDK updated to v3.4.4
- New: startup process using configuration
- New: option to enable hardware layer screen recording using PixelCopy
- New: User tag validation to 255 characters
- New: optimized screen video recording for emulators above Android 6.0
- Performance: decreased the use of main thread by the SDK on a cold start of the app
- Improved text field and password field auto-detection and occlusion
- New: screen level control for OccludeAllTextFields
- Fix: null pointer issue on occlusion application (Android) 🦀 \[IMPORTANT]
- Supports app logs
- Blur/occlusion support and blur performance improvements

#### V. 3.4.3 (November 2, 2021)

- iOS SDK updated to v3.3.9
- Android SDK updated to v3.3.7

#### V. 3.4.2 (February 24, 2021)

- iOS SDK updated to v3.3.3
- Capacitor project build issue in Android has been fixed 🦀

#### V. 3.4.1 (January 13, 2021)

- iOS SDK updated to 3.3.1 and Android to 3.3.5
- Added `setPushNotificationToken` and `reportBugEvent` APIs

#### V. 3.0.2 (February 5, 2019)

- Cordova v3.0.2 with Android SDK v3.0.6 and iOS SDK v3.0.6 has been published to npm repository

#### V. 3.0.1 (November 30, 2018)

- Cordova v3.0.1 with Android SDK v3.0.4 and iOS SDK v3.0.5 has been published to npm repository

#### V. 3.0.1 (November 2, 2018)

- SDK released to use Android v3.0.3 and iOS v3.0.5

### V. 3.8.2 - March 20, 2026

- Updated the bundled native SDKs to iOS 3.7.10 and Android 3.8.13.
- General stability and reliability improvements (improvement).

<br />

### V. 3.8.3 - July 27, 2026

* Updated iOS SDK to 3.9.0 and Android SDK to 3.10.6

