---
title: Xamarin - MAUI
excerpt: ''
deprecated: false
hidden: false
icon: fa-brands fa-microsoft
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
### MAUI

#### V. 1.1.6 (October 16, 2026)

* Updated Android SDK to 3.11.3 and iOS SDK to 3.11.1
* New: `EnableImprovedWebViewCapture` option on `UXCamConfiguration` (Android and iOS)

#### V. 1.1.5 (September 18, 2026)

* Updated Android SDK to 3.11.0 and iOS SDK to 3.11.0
* New (iOS): `OptIntoVideoRecordings()`, `OptOutOfVideoRecordings()` and the `OptInVideoRecordingStatus` property
* Changed (Android): `OptIntoVideoRecording()` and `OptOutOfVideoRecording()` are renamed `OptIntoVideoRecordings()` and `OptOutOfVideoRecordings()`, so the same call works on both platforms

#### V. 1.1.4 (July 14, 2026)

* Updated Android SDK to 3.10.6 and iOS SDK to 3.8.4

#### V. 1.1.3 (March 19, 2026)

* Updated Android SDK to 3.8.14 and iOS SDK to 3.7.11

#### V. 1.1.2 (January 28, 2026)

* Updated Android SDK to 3.8.11 and iOS SDK to 3.7.8
* New (Android): `ReportExceptionEvent(Exception)` and `ReportExceptionEvent(Exception, Dictionary<string, object>)` take a .NET exception directly
* New (Android): `ReportBugEvent`, `PendingUploads()`, `GetSdkVersionInfo()` and `SetUserProperty(string, float)`
* Removed (Android): `SetMultiSessionRecord` and `SetSessionProperty` (both remain on iOS). For multi-session recording, set `EnableMultiSessionRecord` on `UXCamConfiguration`

#### V. 1.1.1 (December 30, 2025)

* Updated iOS to 3.7.5 and Android to 3.8.7

#### V. 1.1.0 (September 26, 2025)

* Update Android dependencies to 3.7.4
* Update iOS dependencies to 3.7.1

#### V. 1.0.1 (May 14, 2025)

* First stable version for MAUI users
* Update iOS version to 3.6.24 and Android version to 3.6.41
* Support dotnet versions from 8

### Xamarin

#### V. 3.5.1 (December 12, 2023)

* Android SDK updated to v 3.6.18
* iOS SDK updated to v 3.6.7

#### V. 3.5.0 (June 1, 2023)

* Android SDK updated to v 3.6.6
* iOS SDK updated to v 3.6.2

#### V. 3.4.2 (September 12, 2022)

* Android SDK updated to v 3.4.4
* Fix: Null pointer issue on occlusion application 🪲 [IMPORTANT]
* New: Screen level control for OccludeAllTextFields

#### V. 3.4.1 (August 11, 2022)

* iOS SDK updated to v 3.4.2
* Android SDK updated to v 3.4.3

#### V. 3.3.0 (June 17, 2022)

* iOS SDK updated to v 3.4.1 and Android SDK updated to v 3.4.1 to include configuration and occlusion changes
* Update iOS SDK to latest version that includes fixes for 4XX error and other minor bug fixes

#### V. 3.0.5 (February 6, 2019)

* SDK was released to use Android v3.0.6 and iOS v3.0.6 and published on Xamarin Nuget library.

#### V. 3.0.4 (January 9, 2019)

* SDK released to use iOS v3.0.6 Beta 9 and published on Xamarin Nuget library.
* Added "occludeSensitiveViewWithoutGesture" API method which hides gestures in occluded view and screen.

#### V. 3.0.3 (December 12, 2018)

* SDK released to use Android v3.0.5 and published on Xamarin Nuget library.

#### V. 3.0.2 (December 6, 2018)

* SDK released to use Android v3.0.4 and iOS v3.0.5 and published on Xamarin Nuget library.

#### V. 3.0.0 (November 2, 2018)

* SDK released to use Android v3.0.1 and iOS v3.0.3.
