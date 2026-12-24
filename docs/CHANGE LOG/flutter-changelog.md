---
title: Flutter
excerpt: ''
deprecated: false
hidden: false
icon: fa-solid fa-layer-group
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<br />

### V. 3.0.1 - December 24, 2026

* Updated iOS SDK to 3.13.2.
* Fixed an issue where occlusion masks appeared on screens covered by an opaque route.
* Improved screen name tracking for apps with multiple navigators.
* Fixed incorrect screen naming when navigating away from a screen.
* Custom screen names are now preserved correctly when navigating back.
### V. 3.0.0 - December 15, 2026

* Updated the bundled iOS and Android SDKs.
* Extended `enableSecureWindowCapture` support to iOS (previously Android-only).
* Fixed a crash in `reportBugEvent` and resolved incomplete occlusion calls.
* Flutter occlusion masks now stay in sync with captured frames.
* Empty custom event names are now silently ignored instead of causing an error.
* Now requires Flutter 3.41 or later; iOS integration requires iOS 15 or later and Swift Package Manager.
### V. 2.10.4 - December 2, 2026

* Updated iOS SDK to 3.12.0 and Android SDK to 3.13.0.
* Added experimental `enableSecureWindowCapture` config option to record `FLAG_SECURE` windows (Android only). Off by default.
### V. 2.10.3 - October 14, 2026

* Updated Android SDK to 3.11.3.
### V. 2.10.2 - October 6, 2026

* Updated iOS SDK to 3.11.1 and Android SDK to 3.11.1.
* Improved tap target detection accuracy.
### V. 2.10.1 - September 11, 2026

* Updated iOS SDK to 3.11.0 and Android SDK to 3.10.10.
* Raised the Android compile SDK version to 34.
### V. 2.10.0 - September 1, 2026

* Updated iOS SDK to 3.10.3 and Android SDK to 3.10.9.
### V. 2.9.1 - August 14, 2026

* Updated iOS SDK to 3.10.1 and Android SDK to 3.10.8

### V. 2.9.0 - August 3, 2026

* Updated iOS SDK to 3.10.0 and Android SDK to 3.10.7
* Added Swift Package Manager (SPM) support for iOS integration.
### V. 2.8.4 - July 13, 2026

* Updated iOS SDK to 3.8.4 and Android SDK to 3.10.6


### V. 2.8.3 - June 11, 2026

* Added scroll detection to automatically skip recording when scrolling is active, improving capture reliability.
### V. 2.8.2 - May 22, 2026

* Updated iOS SDK to 3.8.2 and Android SDK to 3.10.1


### V. 2.8.1 - May 18, 2026

* Updated iOS SDK to 3.8.2 and Android SDK to 3.10.1


### V. 2.8.0 - May 7, 2026

* Updated iOS SDK to 3.8.1 and Android SDK to 3.10.0


#### April 9, 2026 - V. 2.7.13

* Updated iOS to 3.8.0 and Android to 3.9.1

#### March 17, 2026 - V. 2.7.12

* No changelog published for this release.

#### March 17, 2026 - V. 2.7.11

* Interim release — see [live changelog](https://developer.uxcam.com/docs/flutter-changelog).

#### February 27, 2026 - V. 2.7.10

* Interim release — see [live changelog](https://developer.uxcam.com/docs/flutter-changelog).

#### January 27, 2026 - V. 2.7.9

* Updated iOS to 3.7.8 and Android to 3.8.11
* Fixed null pointer exception in window insets listener with callback parameter and null checks

#### January 21, 2026 - V. 2.7.8

* Update iOS to 3.7.8 and Android to 3.8.10

#### January 14, 2026 - V. 2.7.7

* Fixed sensitive view not occluding due to multiple engine in Android
* Fixed occlusion rect not clearing when opening webview on iOS
* Added semantic information for smart events
* Updated Android to v3.8.9 and iOS to v3.7.7

#### January 6, 2026 - V. 2.7.6

* Update iOS to 3.7.6 and Android to 3.8.8

#### December 29, 2025 - V. 2.7.5

* Update iOS to 3.7.5 and Android to 3.8.7
* Fix issue with smart event freezing apps in release build

#### December 22, 2025 - V. 2.7.4

* Improved Occlusion Processing
* Improved Smart Events
* Bug fixes and improvements
* Code refactors

#### November 21, 2025 - V. 2.7.2

* Update Android dependency to 3.8.3
* Update iOS dependency to 3.7.2

#### September 17, 2025 - V. 2.7.1

* iOS : Smart Event (with this now we can proceed with monitoring Smart Event.)
* Includes android 'resolve of session upload issue'

#### June 16, 2025, - V. 2.6.1

* Update iOS to 3.6.25 and Android to 3.6.43

#### April 18, 2025, - V. 2.6.0

* Update iOS to 3.6.24 and Android to 3.6.40

#### March 6, 2025, - V. 2.5.9

* Update iOS to 3.6.22 and Android to 3.6.39
* Fix: Build issue due to V2 embedding

#### February 11, 2025 - V. 2.5.8

* Update iOS version to 3.6.21 and Android version to 3.6.37

#### December 20, 2024 - V. 2.5.7

* Update iOS version to 3.6.20 and Android version to 3.6.36

#### November 26, 2024 - V. 2.5.6

* Update iOS version to 3.6.19 and Android version to 3.6.34

#### August 13, 2024 - V. 2.5.5

* Update iOS version to 3.6.15

#### June 28, 2024 - V. 2.5.4

* Update iOS version to 3.6.14 and Android version to 3.6.28

#### May 22, 2024 - V. 2.5.3

* Update iOS version to 3.6.13 and Android version to 3.6.26

#### March 20, 2024 - V. 2.5.2

* Update Android and iOS dependencies

#### February 9, 2024 - V. 2.5.0

* Update Android and iOS dependencies
* Exception handling feature added

#### December 18, 2023 - V. 2.4.7

* Update Android and iOS dependencies

#### September 28, 2023 - V. 2.4.6

* Update Android and iOS dependencies to 3.6.15 and 3.6.6

#### August 30, 2023 - V. 2.4.4

* Update Android and iOS dependencies
* Updated ios_deployment_target to 11.0
* Updated polling time to 50ms

#### August 3, 2023 - V. 2.4.3

* Increase Android and iOS dependencies

#### June 19, 2023 - V. 2.4.2

* Increase Android dependency to 3.6.7
* Increase iOS dependency to 3.6.3

#### May 31, 2023 - V. 2.4.1

* Increase Android dependency to 3.6.6
* Solve linter issues
* Updated dart ceil version support to 4.0.0
* Removed deprecated references

#### May 5, 2023 - V. 2.4.0

* Increase iOS dependency to 3.6.2
* Increase Android dependency to 3.6.4
* Deprecate method `startWithKey` in favor of `startWithConfiguration`
* Fixes for hardcoded PluginType in bridge code in flutter-plugin
* Fix: Application is not building while creating a release build

#### April 11, 2023 - V. 2.3.1

* Increase iOS dependency to 3.6.0
* Increase Android dependency to 3.6.3
* Remove unnecessary log output

#### February 6, 2023 - V. 2.3.0

* Remove unwanted debugPrint
* JsonArray import added
* Import changes
* Addition of Occlusion from Flutter Side

#### December 9, 2022 - V. 2.2.2

* Automatic screen tagging using observer
* Updated native Android SDK dependency to 3.5.2

#### November 8, 2022 - V. 2.2.1

* Updated native Android SDK dependency to 3.5.0
* Updated native iOS SDK dependency to 3.4.4

#### October 21, 2022 - V. 2.2.0

* Updated native Android SDK dependency to 3.5.1
* Updated native iOS SDK dependency to 3.4.5

#### September 30, 2022 - V. 2.1.5

* Updated native Android SDK dependency to 3.4.5

#### September 5, 2022 - V. 2.1.4

* Updated native Android SDK dependency to 3.4.4

#### August 5, 2022 - V. 2.1.2

* Updated native Android SDK dependency to 3.4.3
* Update iOS version to 3.4.2
* Fix: webview not being captured

#### May 10, 2022 - V. 2.1.1

* Fixed NPE on startWithConfiguration and occlusion API Android
* User identity can be set to null in setUserIdentity method to remove previous set value

#### April 27, 2022 - V. 2.1.0

* iOS SDK updated to v 3.4.1 & Android SDK updated to v3.4.0
* Contains iOS Fix for 4XX error fallback to offline session recordings 🧙️ [IMPORTANT]
* Start with configuration support
* Blur/Occlusion support
* Supports app logs
* Fixed an issue where calling manually uploading session before optOutOverall would cancel current session 🧙

#### July 5, 2021 - V. 2.0.0

* Added support for null-safety

#### January 13, 2021 - V. 1.3.1

* iOS SDK updated to 3.3.1 and Android to 3.3.5
* Added setPushNotificationToken and reportBugEvent APIs

#### January 25, 2019 - V. 1.0.0

* flutter_uxcam v1.0.0 with Android SDK v3.0.6 and iOS SDK v3.0.6 has been published to Flutter package repository.
