---
title: Quick Start - React Native
excerpt: Get UXCam running in your React Native app in 5 minutes
deprecated: false
hidden: false
icon: fa-brands fa-react
metadata:
  title: React Native Quick Start - UXCam
  description: Fastest way to add UXCam session recording to your React Native app
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: react-native
      title: Full React Native Guide
---

# React Native Quick Start

Get session recording working in your React Native app in under 5 minutes.

## Prerequisites

- React Native 0.68+ or Expo SDK 47+
- iOS deployment target **15.0+** with CocoaPods, **15.1+** with Swift Package Manager / Android minSdkVersion 21+
- A [UXCam account](https://app.uxcam.com/signup) with an app key

<GitHubCallout type="note">**Using Expo?** Managed workflow requires EAS Build. Expo SDK 53 and later already build for iOS 15.1 or later, so there is nothing to change. If you set the iOS deployment target yourself, keep it at 15.1 or later: on Expo SDK 56 and later, use Expo's built-in `ios.deploymentTarget` in `app.json`. See our [Expo installation guide](/docs/expo-installation-react-native) for details and for older Expo SDKs.</GitHubCallout>

---

## Step 1: Install the Package

<Terminal>
  {`
  # npm
  $ npm install react-native-ux-cam

  # yarn
  $ yarn add react-native-ux-cam
  `}
</Terminal>

On iOS, `react-native-ux-cam` installs the UXCam iOS SDK for you, through CocoaPods or Swift Package Manager (SPM). Don't add UXCam to your app yourself. Use the tab that matches your project:

- **CocoaPods:** your project has an `ios/Podfile`. This is every app on React Native 0.88 or older, and 0.89+ apps created with `--skip-spm` or upgraded from an older version.
- **Swift Package Manager:** your app is on React Native 0.89+ in SwiftPM mode, the default for new apps. This path needs the New Architecture and iOS 15.1 or later.

<Tabs>
  <Tab title="CocoaPods">
    1. In `ios/Podfile`, make sure the iOS version is 15.0 or later. React Native 0.75 and older default to a lower version.

    ```ruby
    platform :ios, '15.0'
    ```

    2. Install pods:

    ```bash
    cd ios && pod install
    ```

    The first `pod install` downloads the UXCam iOS SDK (about 36 MB) from GitHub and prints `[RNUxcam] Downloading the UXCam iOS SDK …`. Later installs use a local cache. That download covers every device type. The SDK adds about 1.3 MB to your iOS app.
  </Tab>

  <Tab title="Swift Package Manager">
    Swift Package Manager needs React Native's New Architecture and iOS 15.1 or later. Make sure the app's **iOS Deployment Target** in Xcode is 15.1 or later.

    There is no `pod install` step. Sync Swift packages, or build the app:

    ```bash
    npx react-native spm
    ```

    Xcode resolves the [uxcam-ios](https://github.com/uxcam/uxcam-ios) Swift package on the first build. In Xcode, **Package Dependencies** now lists `uxcam-ios`. Don't add the `uxcam-ios-sdk` package yourself: the app would link two copies of UXCam.
  </Tab>
</Tabs>

<GitHubCallout type="warning">**Upgrading from 6.0.x?** Remove any `pod 'UXCam'` line from `ios/Podfile`, set `platform :ios, '15.0'` (and the app's iOS Deployment Target to 15.0 in Xcode), then run `cd ios && pod install`. If your app must support iOS versions below 15, stay on `react-native-ux-cam` 6.0.27.</GitHubCallout>

<Accordion title="Troubleshooting iOS installation">

| `pod install` says | Fix |
|---|---|
| `adds the UXCam pod` … `remove that line and run pod install again` | Delete the `pod 'UXCam'` line from `ios/Podfile`. |
| `react-native-ux-cam needs iOS 15.0 or later` | Set `platform :ios, '15.0'` in `ios/Podfile` and iOS Deployment Target 15.0 in Xcode. |
| `could not download` | Your build can't reach GitHub. Use the variables below. |

For CI, offline builds or builds behind a proxy, set one of these when you run `pod install`:

| Variable | Use |
|---|---|
| `UXCAM_IOS_SDK_ZIP` | Path to a downloaded `UXCam.xcframework.zip`, used instead of downloading. |
| `UXCAM_IOS_SDK_URL` | Download URL to use instead of GitHub, such as an internal mirror. |
| `UXCAM_IOS_SDK_CACHE_DIR` | Cache folder instead of `~/Library/Caches/react-native-ux-cam`. Cache it between CI builds. |

The zip for each release is at `https://github.com/uxcam/uxcam-ios/releases/download/<version>/UXCam.xcframework.zip`.

</Accordion>

---

## Step 2: Initialize UXCam

In your `App.js` or entry file:

```javascript
import RNUxcam from 'react-native-ux-cam';

// Enable video recording (required)
RNUxcam.optIntoVideoRecording();

// Start UXCam
RNUxcam.startWithConfiguration({
  userAppKey: 'YOUR_APP_KEY',
  enableAutomaticScreenNameTagging: false,
  enableImprovedScreenCapture: true,
});
```

<Accordion title="TypeScript version">
```typescript
import RNUxcam from 'react-native-ux-cam';

interface UXCamConfig {
  userAppKey: string;
  enableAutomaticScreenNameTagging?: boolean;
  enableImprovedScreenCapture?: boolean;
}

const config: UXCamConfig = {
  userAppKey: 'YOUR_APP_KEY',
  enableAutomaticScreenNameTagging: false,
  enableImprovedScreenCapture: true,
};

RNUxcam.optIntoVideoRecording();
RNUxcam.startWithConfiguration(config);
```
</Accordion>

---

## Step 3: Verify It Works

1. Run your app on a device or emulator
2. Navigate through a few screens
3. Send the app to background
4. Check your [UXCam Dashboard](https://app.uxcam.com) - your session should appear within 30 seconds

<GitHubCallout type="tip">Check Xcode console (iOS) or Android Studio logcat for UXCam initialization messages.</GitHubCallout>

---

## Next Steps

You're recording sessions! Now customize your integration:

<Cards columns={2}>
  <Card title="Full React Native Guide" href="/docs/react-native" icon="fa-brands fa-react">
    Complete setup with all configuration options
  </Card>

  <Card title="Tag Screens" href="/docs/screen-tagging-react-native" icon="fa-solid fa-mobile">
    Enable heatmaps and screen analytics
  </Card>

  <Card title="Mask Sensitive Data" href="/docs/sensitive-data-occlusion-react-native" icon="fa-solid fa-eye-slash">
    Protect passwords and PII
  </Card>

  <Card title="Track Events" href="/docs/events-react-native" icon="fa-solid fa-bolt">
    Capture custom user actions
  </Card>
</Cards>