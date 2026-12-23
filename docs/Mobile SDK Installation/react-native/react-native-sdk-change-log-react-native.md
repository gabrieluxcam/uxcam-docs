---
title: React Native SDK Changelog
excerpt: ''
deprecated: false
hidden: false
icon: fa-brands fa-react
metadata:
  title: React Native SDK Changelog
  description: >-
    Release history and version notes for the UXCam React Native SDK.
  robots: index
next:
  description: ''
---

# React Native SDK Changelog

<Cards columns={1}>
  <Card title="View Full React Native Changelog" href="/docs/react-native-changelog" icon="fa-list-alt">
    Complete version history with all fixes, improvements, and new features.
  </Card>
</Cards>

### Recent Releases

#### V. 6.1.1 - December 23, 2026
* iOS: fixed screen names, and masks set by screen name, staying on the previous screen after navigation
* iOS: fixed `startNewSession` after a session closes in the background, opt-out handling, and a cleared user identity returning on the next session
* Updated iOS SDK to 3.13.2

#### V. 6.1.0 - December 17, 2026
* Added automatic screen tagging for React Navigation, Expo Router, and Wix Navigation
* iOS installs through CocoaPods or Swift Package Manager. See [iOS setup](/docs/react-native#ios-setup)
* **iOS 15.0 or later is required** (15.1 with Swift Package Manager). If your app must support iOS versions below 15, stay on 6.0.27. When upgrading from 6.0.x, remove any `pod 'UXCam'` line from your Podfile
* Updated iOS SDK to 3.13.1 and Android SDK to 3.14.0

#### V. 6.0.27 - November 19, 2026
* Updated iOS SDK to 3.12.0 and Android SDK to 3.12.1

#### V. 6.0.15 - April 3, 2026
* Updated iOS SDK to 3.7.12 and Android SDK to 3.9.0

#### V. 6.0.12 - February 11, 2026
* Updated iOS SDK to 3.7.9 and Android SDK to 3.8.12

#### V. 6.0.8 - November 19, 2025
* Updated iOS SDK to 3.7.1 and Android SDK to 3.8.2

#### V. 6.0.0 - August 1, 2024
* Added support for React Native new architecture
* Updated iOS SDK to 3.6.15 and Android SDK to 3.6.26

> For the complete changelog, see the [full version history](/docs/react-native-changelog).
