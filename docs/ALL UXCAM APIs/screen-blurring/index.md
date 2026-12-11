---
title: Sensitive Data Occlusion and Screen Blurring
excerpt: 'What each mobile SDK supports for hiding sensitive data in session recordings'
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
UXCam ensures you can fulfil GDPR obligations. If you collect **PII data** (email, phone, credit card), use our APIs to hide it before it reaches UXCam servers.

This page compares what each mobile SDK supports. The code lives in each platform's guide, linked below, so there is one place to keep it correct.

> 📘 Support table checked against Android SDK 3.13.0, iOS SDK 3.12.0, flutter_uxcam 2.10.4 and react-native-ux-cam 6.0.27 on 10 Dec 2026; the Android overlay colour against Android SDK 3.14.0 on 11 Dec 2026. For other SDKs, see their guides.

## What Each SDK Supports

| Option | Android | iOS | Flutter | React Native |
|--------|---------|-----|---------|--------------|
| Cover a screen with an overlay | ✅ | ✅ | ✅ | ✅ |
| Choose the overlay colour | ✅ From 3.14.0. Always red before | ✅ | iOS only | Android: ❌. iOS: limited, see the guide |
| Blur a screen, with a radius | ✅ | ✅ | ✅ | ✅ |
| Hide all text fields | ✅ | ✅ | Android: ❌. iOS: not checked. Use `OccludeWrapper` | ✅ |
| Hide one view | ✅ | ✅ | ✅ `OccludeWrapper` | ✅ |
| Blur or recolour one hidden view | ✅ Blur from 3.11.2, custom radius or colour from 3.12.1 | ✅ From 3.12.0 | ❌ Always a solid red box | ❌ Always a solid red box |
| Limit a rule to some screens, or to all screens except some, at start | ✅ | ✅ | ✅ | ✅ |
| The same, while the app is running | ✅ | Some screens: ✅. All except some: ❌ | Android: ✅. iOS: some screens only | Android: ✅. iOS: ❌, the rule covers every screen |
| Stop recording gestures on a masked screen | ✅ Default | ✅ Default | ✅ Default | ✅ Default |

## Platform Guides

| Platform | Guide |
|----------|-------|
| Android | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion), [Blurred View Occlusion](/docs/blurred-view-occlusion-android), [Jetpack Compose](/docs/jetpack-compose-occlussion-android) |
| iOS (UIKit and SwiftUI) | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-ios) |
| Flutter | [Mask Sensitive Data in Flutter Apps](/docs/sensitive-data-occlusion-flutter) |
| React Native | [Mask PII & Sensitive Content](/docs/sensitive-data-occlusion-react-native) |
| Kotlin Multiplatform | [Sensitive Data Occlusion](/docs/kotlin-multiplatform#sensitive-data-occlusion) |
| Unity | [Sensitive Data Occlusion](/docs/unity#sensitive-data-occlusion) |
| Cordova | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-cordova) |
| Xamarin / .NET MAUI | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-in-xamarin-maui-apps) |
| NativeScript | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-nativescript) |
| WebViews | [Sensitive Views Inside WebViews](/docs/sensitive-views-inside-webviews) |

---

## Default Occlusions (No Code Required)

| Platform | Auto-Occluded Elements |
|----------|----------------------|
| **iOS** | Text fields with `password`, `creditCardNumber`, `newPassword`, `oneTimeCode` content types |
| **Android** | Password fields with `textPassword` input type |
| **React Native / SwiftUI / Ionic** | Elements with `uxcam-occlude` class or `type="password"` |
| **Flutter** | None by default (requires wrapper) |
| **Jetpack Compose** | None (requires manual setup) |

## Dashboard Configuration (Recommended)

Configure occlusion rules without code changes via **App Settings > Video Recording Privacy**:

- **Global rules**: Record, occlude, or blur all screens
- **Screen-specific rules**: Different rules per screen
- **Text field occlusion**: Hide all inputs on selected screens

Requires: iOS 3.6.0+, Android 3.6.0+, Flutter 2.3.1+, React Native 5.4.6+

---

## Occlusion Priority Order

When multiple rules apply, priority is (highest to lowest):

1. Dashboard: Screen-specific overlay
2. Dashboard: Screen-specific blur
3. Dashboard: Global blur/overlay
4. SDK: Screen-specific overlay
5. SDK: Screen-specific blur
6. SDK: Global blur/overlay

Among SDK rules, one applied while the app is running (`applyOcclusion`) takes priority over one set in the start configuration.
