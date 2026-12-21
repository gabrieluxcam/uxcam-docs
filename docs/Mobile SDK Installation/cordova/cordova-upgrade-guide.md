---
title: Upgrading to Cordova Plugin 4.0.0
excerpt: Move your Cordova, Ionic or Capacitor app to cordova-uxcam 4.0.0, or stay on 3.8.6
deprecated: false
hidden: false
metadata:
  title: 'Upgrading to Cordova Plugin 4.0.0 - UXCam'
  description: >-
    cordova-uxcam 4.0.0 installs the UXCam iOS SDK through Swift Package
    Manager instead of CocoaPods. See what your project needs, how to upgrade,
    and how to stay on 3.8.6.
  robots: index
next:
  description: ''
---
Version 4.0.0 of `cordova-uxcam` installs the UXCam iOS SDK through Swift Package Manager instead of CocoaPods. This changes what your iOS project needs. Nothing changes in how you install the plugin on Android.

Use this page if your app already uses `cordova-uxcam` 3.x. For a new install, see the [Cordova guide](/docs/cordova).

## What 4.0.0 Needs

| Your project | What it needs for 4.0.0 |
| :--- | :--- |
| Cordova, including Ionic apps built with Cordova | cordova-ios 8.0.1 or later, and an iOS deployment target of 15.0 or later |
| Capacitor | Capacitor 6, 7 or 8, an iOS project that uses Swift Package Manager, and an iOS deployment target of 15.0 or later |

You also need Xcode 15 or later.

Capacitor 9 is not supported yet. If your project can't meet the requirements above, see [Staying on an older version](#staying-on-an-older-version).

Version 4.0.0 uses UXCam iOS SDK 3.13.1 and Android SDK 3.14.0.

## Upgrade a Cordova App

1. **Remove the 3.x plugin**

   ```bash
   cordova plugin remove cordova-uxcam
   ```

2. **Check your cordova-ios version**

   ```bash
   cordova platform ls
   ```

   If it is earlier than 8.0.1, update the iOS platform:

   ```bash
   cordova platform rm ios
   cordova platform add ios@latest
   ```

3. **Set the deployment target**

   In your `config.xml` file:

   ```xml
   <platform name="ios">
       <preference name="deployment-target" value="15.0" />
   </platform>
   ```

4. **Add version 4.0.0**

   ```bash
   cordova plugin add cordova-uxcam@4.0.0
   ```

5. **Build your iOS app**

   There is no CocoaPods or `pod install` step for UXCam. The first iOS build downloads the UXCam iOS SDK from [github.com/uxcam/uxcam-ios](https://github.com/uxcam/uxcam-ios), so your build machine needs access to GitHub.

## Upgrade a Capacitor App

1. **Check your Capacitor version**

   Version 4.0.0 needs Capacitor 6, 7 or 8.

2. **Check that your iOS project uses Swift Package Manager**

   If there is a `Podfile` in `ios/App`, the project uses CocoaPods. Move it to Swift Package Manager first, or [stay on 3.8.6](#staying-on-an-older-version).

   To move it, back up your project, then run Capacitor's migration tool in the root of your project:

   ```bash
   npx cap spm-migration-assistant
   ```

   The tool runs `pod deintegrate`, which removes CocoaPods from the Xcode project, and deletes the `Podfile`, `Podfile.lock` and `App.xcworkspace`. One manual step in Xcode remains. Follow [Capacitor's Swift Package Manager guide](https://capacitorjs.com/docs/ios/spm) to finish.

   The old CocoaPods setup must be gone before you build. If you move the project by hand, run `pod deintegrate` yourself in `ios/App`:

   ```bash
   cd ios/App
   pod deintegrate
   ```

3. **Update the plugin**

   ```bash
   npm install cordova-uxcam@4.0.0
   npx cap sync
   ```

4. **Set the deployment target**

   Open the iOS project with `npx cap open ios`, select the **App** target, and set **Minimum Deployments** to iOS 15.0 or later.

## Other Changes in 4.0.0

You call the plugin's JavaScript methods the same way as before. These behave differently in 4.0.0:

### Occlusion type names

The numbers behind `UXCamOcclusionType` now match what the plugin reads:

| Name | Number |
| :--- | :--- |
| `OccludeAllTextFields` | 1 |
| `Overlay` | 2 |
| `Blur` | 3 |
| `AITextOcclusion` | 4 |

Before 4.0.0, `Blur` and `OccludeAllTextFields` were swapped, so each name applied the other's occlusion. Now each name applies the occlusion it says.

- If your code uses the names `UXCamOcclusionType.Blur` or `UXCamOcclusionType.OccludeAllTextFields`, check your recordings after you upgrade. The occlusion you get changes.
- If your code passes the numbers, for example `type: 3` for blur, nothing changes.

`AITextOcclusion` now takes effect on iOS as well as Android.

### Occlusion screens on iOS

On iOS, `applyOcclusion` now covers only the screens listed in `screens`, as it already does on Android. Before, iOS ignored the list and covered every screen.

An occlusion with `excludeMentionedScreens: true` still covers every screen on iOS when you apply it with `applyOcclusion`.

### Network logging on Android

Android now applies `enableNetworkLogging` from the configuration you pass to `startWithConfiguration`, as iOS already does. Before, Android ignored it. If you leave the option out, the SDK default applies.

### Starting while a session is recording

`startWithConfiguration` and `startWithKey` called while a session is recording now return that session's URL and start nothing. Before, the call never returned on Android and failed with an error on iOS.

### User property values

`setUserProperty` now accepts a number as the value, as well as a string. Other value types are rejected with the error `User property value must be a string or a number`.

### Deprecated methods

These methods are deprecated since 3.8.5 and will be removed in a future release. They still work in 4.0.0 and log a warning.

| Deprecated | Use instead |
| :--- | :--- |
| `optIntoSchematicRecordings` | `optIntoVideoRecordings` |
| `optOutOfSchematicRecordings` | `optOutOfVideoRecordings` |
| `optInSchematicRecordingStatus` | `optInVideoRecordingStatus` |

## Staying on an older version

Version 3.8.6 is the last version that installs the iOS SDK through CocoaPods. Stay on it if your app uses:

- cordova-ios earlier than 8.0.1
- Capacitor 2 to 5
- Capacitor 6, 7 or 8 with an iOS project that uses CocoaPods

For Cordova:

```bash
cordova plugin add cordova-uxcam@3.8.6
```

For Capacitor:

```bash
npm install cordova-uxcam@3.8.6
```

Version 3.8.6 uses UXCam iOS SDK 3.12.0 and Android SDK 3.13.0. Newer iOS SDK versions are delivered through Swift Package Manager only, so you need 4.0.0 or later to get them.

## Something Not Working?

See the iOS section of the [Cordova Troubleshooting Guide](/docs/troubleshooting-cordova), or check the [Cordova changelog](/docs/cordova-changelog) for the full list of changes.
