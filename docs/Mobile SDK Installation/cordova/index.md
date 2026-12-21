---
title: Cordova
excerpt: Install and initialize UXCam in a Cordova, Ionic, or Capacitor project.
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
# UXCam Cordova Integration Guide

Welcome! This guide will help you set up UXCam for your Cordova project, enabling you to gather insights that are crucial for improving user experience. We'll guide you through the installation process, initial setup, and a few useful configurations to get the most out of UXCam.

> 📘 Upgrading from 3.x?
>
> Version 4.0.0 installs the UXCam iOS SDK through Swift Package Manager instead of CocoaPods. It needs cordova-ios 8.0.1 or later, or a Capacitor iOS project that uses Swift Package Manager, and iOS 15.0. See [Upgrading to Cordova Plugin 4.0.0](/docs/cordova-upgrade-guide), which also explains how to stay on 3.8.6.

## What Does a Successful Integration Look Like?

With a complete UXCam integration, you’ll be able to track user journeys, analyze user behaviors, and watch session replays, gaining valuable insights into how your users are interacting with your application. Following this quick guide, you’ll have your Cordova app connected to UXCam in no time.

### Minimum Requirements

Before starting the integration, ensure your project meets the following requirements:

**Android**

* **AndroidX Enabled**: UXCam’s Cordova SDK requires AndroidX. Add the following to your `config.xml` file:

  ```xml
  <preference name="AndroidXEnabled" value="true" />
  ```

**iOS**

* **Cordova**: cordova-ios 8.0.1 or later. Run `cordova platform ls` to check.
* **Capacitor**: Capacitor 6, 7 or 8, with an iOS project that uses Swift Package Manager. Capacitor 9 is not supported yet.
* **Deployment target**: iOS 15.0 or later.
* **Xcode**: 15 or later.

For Cordova, set the deployment target in your `config.xml` file:

```xml
<platform name="ios">
    <preference name="deployment-target" value="15.0" />
</platform>
```

> 🚧 Using an older cordova-ios, or Capacitor with CocoaPods?
>
> Use version 3.8.6, the last version that installs the iOS SDK through CocoaPods: `cordova plugin add cordova-uxcam@3.8.6` or `npm install cordova-uxcam@3.8.6`. See [Staying on an older version](/docs/cordova-upgrade-guide#staying-on-an-older-version).

## Quick Start Guide

Integrating UXCam into your Cordova project only requires a few steps. With just a few lines of code, you'll be ready to capture user sessions and start analysing user behavior.

### Step 1: Install the UXCam Plugin

Add UXCam to your Cordova project by running the following command:

```bash
cordova plugin add cordova-uxcam
```

On iOS, the plugin installs the UXCam iOS SDK through Swift Package Manager, so there is no CocoaPods or `pod install` step. The first iOS build downloads the SDK from [github.com/uxcam/uxcam-ios](https://github.com/uxcam/uxcam-ios), so your build machine needs access to GitHub. If your project's cordova-ios is earlier than 8.0.1, this command installs 3.8.6 instead.

### Step 2: Initialize UXCam

To initialize UXCam, you need to call its configuration method once the device is ready. You can typically do this in the `onDeviceReady()` function. Replace `'YOUR APP KEY'` with the actual key from your UXCam dashboard.

```javascript
UXCam.optIntoVideoRecordings(); // Enable video recording on iOS

const configuration = {
    userAppKey: 'YOUR APP KEY',
    enableAutomaticScreenNameTagging: false,
};

UXCam.startWithConfiguration(configuration);
```

## Integration for Different Frameworks in Cordova:

### Ionic Integration

If you're using Ionic, here are the steps to integrate UXCam:

1. **Install UXCam for Ionic**

   ```bash
   ionic cordova plugin add cordova-uxcam
   ```

2. **Add UXCam Declaration**

   In your `AppComponent.ts`, declare UXCam:

   ```typescript
   declare var UXCam: any;
   ```

3. **Initialize UXCam**

   Similar to Cordova, call the initialization method within the `platform.ready()` lifecycle hook:

   ```typescript
   import { Platform } from '@ionic/angular';
   ...
   constructor(private platform: Platform) {
       this.platform.ready().then(() => {
           UXCam.optIntoVideoRecordings(); // Enable video recording on iOS

           const configuration = {
               userAppKey: 'YOUR APP KEY',
               enableAutomaticScreenNameTagging: false,
           };

           UXCam.startWithConfiguration(configuration);
       });
   }
   ```

### Capacitor Integration

> 📘 Your Capacitor iOS project must use Swift Package Manager
>
> If it uses CocoaPods (there is a `Podfile` in `ios/App`), install `cordova-uxcam@3.8.6` instead, or move the project to Swift Package Manager first. See [Capacitor's Swift Package Manager guide](https://capacitorjs.com/docs/ios/spm).

To integrate UXCam with Capacitor:

1. **Install the UXCam Plugin**

   ```bash
   npm install cordova-uxcam
   npx cap sync
   ```

   Open the iOS project with `npx cap open ios`, select the **App** target, and set **Minimum Deployments** to iOS 15.0 or later.

2. **Add UXCam Declaration**

   In your `AppComponent.ts` file, add:

   ```typescript
   declare var UXCam: any;
   ```

3. **Initialize UXCam**

   Call the configuration method after the `platform.ready()` hook:

   ```typescript
   import { Platform } from '@ionic/angular';
   ...
   constructor(private platform: Platform) {
       this.platform.ready().then(() => {
           UXCam.optIntoVideoRecordings(); // Enable video recording on iOS

           const configuration = {
               userAppKey: 'YOUR APP KEY',
               enableAutomaticScreenNameTagging: false,
           };

           UXCam.startWithConfiguration(configuration);
       });
   }
   ```

## Troubleshooting Common Issues

### OkHttp Error

If you encounter the following error: *Failed resolution of: Lokhttp3/Callback;* follow these steps:

1. Navigate to `Platforms > Android > App > build.gradle`.
2. Add the following dependency:

   ```gradle
   implementation("com.squareup.okhttp3:okhttp:4.9.3") // or newer version
   ```

This should resolve the error, and your integration should complete successfully.

<Accordion title="iOS build fails after upgrading to 4.0.0">
Find what you see below, then apply the fix.

**Cordova warns `Plugin doesn't support this project's cordova-ios version` and skips the plugin on iOS**

Your project uses cordova-ios earlier than 8.0.1. Run `cordova platform rm ios`, then `cordova platform add ios@latest`. Or install `cordova-uxcam@3.8.6`.

**The build says UXCam needs a higher minimum iOS version**

Set the deployment target to 15.0: in `config.xml` for Cordova, or in Xcode for Capacitor.

**The build reports duplicate UXCam symbols, or still uses the UXCam pod**

Files from the 3.x CocoaPods install are still in the project. For Cordova, remove the iOS platform and add it again. For Capacitor, run `pod deintegrate` in `ios/App` to remove CocoaPods from the Xcode project, delete the `Podfile`, `Podfile.lock` and `App.xcworkspace` if they are still there, then run `npx cap sync`. Capacitor's `npx cap spm-migration-assistant` does the CocoaPods removal for you.

**Xcode can't fetch the uxcam-ios package**

Check that your machine or CI can reach github.com. Then in Xcode choose **File > Packages > Reset Package Caches** and build again.

**The app logs `"UXCam" plugin is not implemented on ios` (Capacitor)**

Your iOS project uses CocoaPods. Move it to Swift Package Manager, or install `cordova-uxcam@3.8.6`.

**Xcode can't resolve Swift packages on Capacitor 9**

Version 4.0.0 needs Capacitor 6, 7 or 8. Capacitor 9 is not supported yet.

See [Upgrading to Cordova Plugin 4.0.0](/docs/cordova-upgrade-guide) for the full steps.
</Accordion>

## Next Steps ➞

Now that you have UXCam integrated, your sessions will start appearing on the dashboard within a few seconds after the app goes into the background. We encourage you to explore customization options such as identifying users, tagging sessions, or hiding sensitive views.

Check out our additional documentation to learn how to further tailor UXCam to your needs!

> 👍 **As Simple As That!**
>
> Your integration process is complete. Start reviewing sessions in the dashboard and explore UXCam's powerful features to get more insights into your app's user experience.

> 📜 **SDK Updates**
>
> To stay up to date with the latest SDK improvements, visit [this page](https://developer.uxcam.com/docs/cordova-changelog).