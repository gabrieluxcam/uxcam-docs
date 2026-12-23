---
title: React Native SDK Changelog
excerpt: Release history and version notes for the UXCam React Native SDK
deprecated: false
hidden: false
icon: fab fa-react
metadata:
  title: React Native SDK Changelog
  description: >-
    The UXCam React Native Changelog documents version updates including native
    SDK dependency updates, new architecture support, and bug fixes.
  robots: index
---
# UXCam React Native Changelog

<br />

### V. 6.1.1 - December 23, 2026

* iOS: fixed screen names, and masks set by screen name, staying on the previous screen after navigation.
* iOS: fixed `startNewSession` after a session closes in the background, opt-out handling, and a cleared user identity returning on the next session.
* iOS: fixed the build on React Native 0.65 to 0.68 with the old architecture.
* Updated iOS SDK to 3.13.2.

### V. 6.1.0 - December 17, 2026

* Added automatic screen tagging for React Navigation, Expo Router, and Wix Navigation — screen names are captured immediately and manual tags are attributed to the currently focused route.
* Improved tracking of nested and remounted navigation trees, including correct attribution for popups and container swaps.
* iOS installs through CocoaPods or Swift Package Manager. With CocoaPods, `pod install` downloads the UXCam iOS SDK from the [uxcam-ios](https://github.com/uxcam/uxcam-ios/releases) GitHub release and checks its checksum. React Native 0.89+ apps in SwiftPM mode use the Swift package. See [iOS setup](/docs/react-native#ios-setup).
* **iOS 15.0 or later is required** (15.1 with Swift Package Manager). If your app must support iOS versions below 15, stay on 6.0.27. When upgrading from 6.0.x, remove any `pod 'UXCam'` line from your Podfile.
* iOS: fixed `optOutOfVideoRecording()`.
* Fixed an issue where calling `resumeShortBreakForAnotherApp` threw an error.
* Updated iOS SDK to 3.13.1 and Android SDK to 3.14.0
### V. 6.0.27 - November 19, 2026

* Updated iOS SDK to 3.12.0 and Android SDK to 3.12.1
### V. 6.0.26 - November 4, 2026

* Updated iOS SDK to 3.11.2 and Android SDK to 3.12.0
### V. 6.0.25 - October 7, 2026

* Updated iOS SDK to 3.11.1 and Android SDK to 3.11.2
### V. 6.0.24 - September 15, 2026

* Updated Android SDK to 3.11.0
### V. 6.0.23 - September 10, 2026

* Updated iOS SDK to 3.11.0 and Android SDK to 3.10.10
* Occluded views are now bound to the native view lifecycle for more reliable view masking behaviour
### V. 6.0.22 - August 25, 2026

* Updated iOS SDK to 3.10.2 and Android SDK to 3.10.9
### V. 6.0.21 - August 13, 2026

* Updated iOS SDK to 3.10.1 and Android SDK to 3.10.8
* Fixed an issue where sensitive views were not resolved correctly when using the React Native new architecture (Fabric renderer)
### V. 6.0.20 - July 31, 2026

* Updated iOS SDK to 3.10.0 and Android SDK to 3.10.7

### V. 6.0.19 - July 10, 2026

* Updated iOS SDK to 3.8.4 and Android SDK to 3.10.6


### V. 6.0.18 - June 19, 2026

* Updated iOS SDK to 3.8.3 and Android SDK to 3.10.4


### V. 6.0.17 - May 26, 2026

* Updated iOS SDK to 3.8.2 and Android SDK to 3.10.2


### V. 6.0.16 - May 6, 2026

* Updated iOS SDK to 3.8.1 and Android SDK to 3.10.0


### V. 6.0.15 - April 3, 2026

* Updated iOS SDK to 3.7.12 and Android SDK to 3.9.0

### V. 6.0.14 - March 18, 2026

* Interim release — see [live changelog](https://developer.uxcam.com/docs/react-native-sdk-change-log-react-native).

### V. 6.0.13 - March 3, 2026

* Interim release — see [live changelog](https://developer.uxcam.com/docs/react-native-sdk-change-log-react-native).

### V. 6.0.12 - February 11, 2026

* Update iOS SDK 3.7.9 and android SDK 3.8.12

### V. 6.0.11 - January 30, 2026

* Native SDK dependency update (between 6.0.10 and 6.0.12).

### V. 6.0.10 - January 22, 2026

* Native SDK dependency update (between 6.0.9 and 6.0.11).

### V. 6.0.9 - December 26, 2025

* Updated iOS SDK to 3.7.5 and Android SDK to 3.8.6

### V. 6.0.8 - November 19, 2025

* Updated iOS SDK to 3.7.1 and Android SDK to 3.8.2

### V. 6.0.7 - June 19, 2025

* Published to npm (no detailed changelog available).

### V. 6.0.6 - April 30, 2025

* Updated iOS SDK version to 3.6.24 and Android SDK version to 3.6.41

### V. 6.0.4 - February 24, 2025

* Updated iOS SDK version to 3.6.22 and Android SDK version to 3.6.38

### V. 6.0.3 - February 7, 2025

* Updated iOS SDK version to 3.6.21 and Android SDK version to 3.6.37

### V. 6.0.2 - December 18, 2024

* Updated iOS SDK version to 3.6.20 and Android SDK version to 3.6.36

### V. 6.0.1 - October 30, 2024

* Updated iOS SDK version to 3.6.17 and Android SDK version to 3.6.33

### V. 6.0.0 - August 1, 2024

* Added support for React Native new architecture
* Updated iOS SDK version to 3.6.15 and Android SDK version to 3.6.26

### V. 5.4.16 - May 21, 2024

* Updated iOS version to 3.6.13 and Android version to 3.6.26

### V. 5.4.15 - March 21, 2024

* Updated Android and iOS dependency to 3.6.23 and 3.6.11
* Updated compile version to 33

### V. 5.4.14 - February 15, 2024

* Updated Android and iOS dependency to 3.6.21 and 3.6.9
* Fixed fatal exception on logging event with nested map as a parameter on Android

### V. 5.4.13 - November 24, 2023

* Updated Android and iOS dependency
* Updated minSdkVersion to 21 for Android

### V. 5.4.12 - October 11, 2023

* Updated Android and iOS dependency to 3.6.16 and 3.6.6

### V. 5.4.11 - September 4, 2023

* Updated Android and iOS dependency to 3.6.14 and 3.6.5

### V. 5.4.10 - August 8, 2023

* Updated Android and iOS dependency

### V. 5.4.8 - June 29, 2023

* Updated Android and iOS dependency
* Updated build gradle

### V. 5.4.7 - June 15, 2023

* Updated iOS SDK version to 3.6.3 and Android SDK version to 3.6.7

### V. 5.4.6 - May 5, 2023

* Updated iOS SDK version to 3.6.2 and Android SDK version to 3.6.4

### V. 5.4.5 - February 9, 2023

* Increased version for release

### V. 5.4.4 - December 14, 2022

* Increased version for release
* Updated minSdkVersion to 19
* Updated Android SDK dependency to 3.5.2
* Fixed compatibility issue with React Native 0.7

### V. 5.4.3 - November 14, 2022

* Updated native Android SDK dependency to 3.5.1
* Updated iOS version to 3.4.5

### V. 5.4.2 - September 7, 2022

* Updated native Android SDK dependency to 3.4.4
* Updated iOS version to 3.4.3

### V. 5.4.1 - August 9, 2022

* Updated native Android SDK dependency to 3.4.3
* Updated iOS version to 3.4.2
* Fixed webviews not being captured

### V. 5.4.0 - June 27, 2022

* Updated iOS and Android SDK to include configuration and occlusion changes
* Supports app logs feature
* Updated iOS SDK to the latest version that includes fixes for 4XX error and other minor bug fixes
* Fixed crash issue while integrating video library

### V. 5.3.4 - November 12, 2021

* Examples updated to the latest React Native versions
* Added TypeScript example
* Updated iOS SDK to 3.3.9 and Android SDK to 3.3.7

### V. 5.3.3 - July 5, 2021

* Updated iOS SDK to v3.3.5
* Updated Android SDK to v3.3.6
* Added interface to the missing method `disableCrashHandling`

### V. 5.3.2 - February 23, 2021

* Added API to handle React Native gesture issues

### V. 5.0.1 - February 8, 2019

* SDK released to use Android v3.0.6 and iOS v3.0.6

### V. 5.0.0 - November 2, 2018

* SDK released to use Android v3.0.4 and iOS v3.0.5
