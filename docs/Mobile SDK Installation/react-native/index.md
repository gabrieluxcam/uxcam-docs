---
title: React Native SDK Integration Guide
excerpt: Install and configure the UXCam React Native SDK, from setup to your first recorded session
deprecated: false
hidden: false
icon: fa-brands fa-react
metadata:
  title: 'React Native SDK Integration Guide - UXCam'
  description: >-
    Complete guide to integrating the UXCam React Native SDK for session
    recordings, screen analytics, heat maps, and user journey insights.
  robots: index
next:
  description: 'Install and configure the UXCam React Native SDK, from setup to your first recorded session'
---
# React Native UXCam Integration Guide

Add session recordings, heat maps, and user journey analytics to your React Native app. This guide takes you from installation to your first recorded session.

<GitHubReleaseBadge owner="uxcam" repo="react-native-ux-cam" />

## Prerequisites

- React Native 0.68+ or Expo SDK 47+
- Node.js 16+ with npm or yarn
- UXCam account with app key ([sign up](https://uxcam.com))
- iOS deployment target 15.0+ with CocoaPods, 15.1+ with Swift Package Manager / Android minSdkVersion 21+

> 📘 **Expo projects** require EAS Build for native modules. Expo SDK 53 and later already build for iOS 15.1 or later. If you set the iOS deployment target yourself, keep it at 15.1 or later: on Expo SDK 56 and later, use Expo's built-in `ios.deploymentTarget` in `app.json`. See our [Expo Installation Guide](/docs/expo-installation-react-native) for the complete setup and for older Expo SDKs.

***

## Step 1: Install the SDK

<Terminal>
  {`
          # Using npm
          npm install react-native-ux-cam

          # Using yarn
          yarn add react-native-ux-cam
          `}
</Terminal>

### iOS setup

From `react-native-ux-cam` 6.1.0, iOS 15.0 or later is required with CocoaPods, and iOS 15.1 or later with Swift Package Manager. If your app must support iOS versions below 15, stay on `react-native-ux-cam` 6.0.27.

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

The first `pod install` downloads the UXCam iOS SDK (about 36 MB) from GitHub and prints `[RNUxcam] Downloading the UXCam iOS SDK …`. Later installs use a local cache.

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

<GitHubCallout type="warning">**Upgrading from 6.0.x?** Remove any `pod 'UXCam'` line from `ios/Podfile`, set `platform :ios, '15.0'` (and the app's iOS Deployment Target to 15.0 in Xcode), then run `cd ios && pod install`.</GitHubCallout>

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

#### Switching between CocoaPods and Swift Package Manager

`react-native-ux-cam` itself needs no change either way.

- **CocoaPods to SPM** (React Native 0.89+): remove any `pod 'UXCam'` line from `ios/Podfile`, run `npx react-native spm add --deintegrate`, then build the app.
- **SPM back to CocoaPods:** run `npx react-native spm deinit`, then `cd ios && pod install`.

## Step 2: Initialize UXCam

```javascript App.js
import React, { useEffect } from 'react';
import RNUxcam from 'react-native-ux-cam';

const App = () => {
  useEffect(() => {
    // Enable video recording (required for both iOS and Android)
    RNUxcam.optIntoVideoRecording();

    const configuration = {
      userAppKey: 'YOUR_API_KEY',
      enableAutomaticScreenNameTagging: false, // Native class-name tagging gives generic names in RN
      enableImprovedScreenCapture: true,
    };

    RNUxcam.startWithConfiguration(configuration);
  }, []);

  return (/* Your app */);
};

export default App;
```

## Step 3: Tag Your Screens

React Native renders every screen inside the same native container, so UXCam needs screen names from your app. You can tag screens yourself, as below, or, from `react-native-ux-cam` 6.1.0, let UXCam take the names from your navigation library. See [Tagging Screens](/docs/screen-tagging-react-native) for both.

To tag a screen yourself, use `useFocusEffect` with React Navigation:

```javascript screens/HomeScreen.js
import { useFocusEffect } from '@react-navigation/native';
import RNUxcam from 'react-native-ux-cam';

function HomeScreen() {
  useFocusEffect(
    React.useCallback(() => {
      RNUxcam.tagScreenName('Home Dashboard');
    }, [])
  );

  return (/* Screen content */);
}
```

Or create a reusable hook:

```javascript hooks/useScreenTracking.js
import { useFocusEffect } from '@react-navigation/native';
import RNUxcam from 'react-native-ux-cam';
import { useCallback } from 'react';

export const useScreenTracking = (screenName) => {
  useFocusEffect(
    useCallback(() => {
      if (screenName) {
        RNUxcam.tagScreenName(screenName);
      }
    }, [screenName])
  );
};
```

## Step 4: Protect Sensitive Data

Configure privacy rules at initialization time:

```javascript
import { OcclusionType } from 'react-native-ux-cam';

const configuration = {
  userAppKey: 'YOUR_API_KEY',
  enableAutomaticScreenNameTagging: false,
  occlusions: [
    {
      type: OcclusionType.Overlay,
      color: 0x000000,
      hideGestures: true,
      screens: ['Login Form', 'Payment Details'],
    },
  ],
};
```

Or configure screen-level rules from the **UXCam Dashboard → Settings → Video Recording Privacy** (no code required).

## Step 5: Build & Test

1. **Run the app** on a device or simulator
2. **Navigate through 3-4 screens** for at least 30 seconds
3. **Background the app** — this triggers session upload
4. **Check the UXCam dashboard** — your session should appear within 60 seconds

> 👍 **Verification tip**: Enable `enableIntegrationLogging: true` in your config and check native IDE logs (Xcode for iOS, Android Studio for Android) to see `Verification successful` and `Session uploaded` messages.

***

## Configuration Options

```javascript
const configuration = {
  userAppKey: 'YOUR_API_KEY',

  // Screen tagging
  enableAutomaticScreenNameTagging: false,  // default: true (set false for RN)

  // Recording behavior
  enableImprovedScreenCapture: true,        // default: false
  enableMultiSessionRecord: true,           // default: true
  enableCrashHandling: true,                // default: true

  // Debugging (development only)
  enableIntegrationLogging: __DEV__,        // default: false

  // Privacy — applied at startup
  occlusions: [/* overlay, blur, or text field rules */],
};
```

***

## Development vs Production

```javascript
const getUXCamConfig = () => {
  const config = {
    userAppKey: __DEV__
      ? process.env.UXCAM_DEV_KEY
      : process.env.UXCAM_PROD_KEY,
    enableAutomaticScreenNameTagging: false,
  };

  if (__DEV__) {
    config.enableIntegrationLogging = true;
    config.enableMultiSessionRecord = true;
  }

  return config;
};
```

**Security best practices:**
- Never commit API keys to version control
- Use different keys for development and production
- Store production keys in CI/CD environment variables

***

## TypeScript Support

```typescript
import RNUxcam from 'react-native-ux-cam';

interface UXCamConfig {
  userAppKey: string;
  enableAutomaticScreenNameTagging?: boolean;
  enableImprovedScreenCapture?: boolean;
}

const config: UXCamConfig = {
  userAppKey: 'YOUR_API_KEY',
  enableAutomaticScreenNameTagging: false,
};

RNUxcam.optIntoVideoRecording();
RNUxcam.startWithConfiguration(config);
```

***

## Next Steps

<Cards columns={3}>
  <Card title="Expo Installation" href="/docs/expo-installation-react-native" icon="fa-mobile">
    Complete Expo-specific setup with EAS Build configuration.
  </Card>

  <Card title="Screen Tagging" href="/docs/screen-tagging-react-native" icon="fa-tags">
    Comprehensive screen tagging with React Navigation, Expo Router, and WebViews.
  </Card>

  <Card title="Mask PII Data" href="/docs/sensitive-data-occlusion-react-native" icon="fa-eye-slash">
    Protect your users' privacy — mask or blur screens, views and fields.
  </Card>

  <Card title="Send Events" href="/docs/events-react-native" icon="fa-bolt">
    Capture business-critical user actions with custom events.
  </Card>

  <Card title="User Properties" href="/docs/user-properties-react-native" icon="fa-user">
    Identify users and track properties across sessions.
  </Card>

  <Card title="Advanced Configuration" href="/docs/advanced-configuration-and-apis-2" icon="fa-cog">
    Recording control, crash handling, opt-in/opt-out, and more.
  </Card>
</Cards>

***

**Need Help?** Check our [Troubleshooting Guide](/docs/troubleshooting-react-native-uxcam-react-native) or contact [team@uxcam.com](mailto:team@uxcam.com).
