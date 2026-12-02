---
title: Xamarin - MAUI
excerpt: Install and configure the UXCam Xamarin / MAUI SDK, from setup to your first recorded session
deprecated: false
hidden: false
icon: fa-brands fa-microsoft
metadata:
  title: 'Xamarin / MAUI SDK Integration Guide - UXCam'
  description: 'Install and configure the UXCam Xamarin / MAUI SDK, from setup to your first recorded session'
  robots: index
next:
  description: ''
---
# UXCam Xamarin / MAUI Integration Guide

Welcome! This guide will help you set up UXCam for your Xamarin project, enabling you to gather insights that are crucial for improving user experience. We'll guide you through the installation process, initial setup, and a few useful configurations to get the most out of UXCam.

## What Does a Successful Integration Look Like?

With a complete UXCam integration, you'll be able to track user journeys, analyze user behaviors, and watch session replays, gaining valuable insights into how your users are interacting with your application. Following this quick guide, you'll have your Xamarin app connected to UXCam in no time.

<br />

## Quick Start Guide

Please download the latest Xamarin UXCam component from here\
For reference on including a component into your project visit here.

<GitHubCallout type="important"> 📘 If you're implementing the SDK using .NET MAUI instead of regular Xamarin, install the [UXCamDotNet](https://www.nuget.org/packages/UXCamDotNet) package from NuGet (latest: 1.1.6) instead. All other implementation steps are identical as seen below.</GitHubCallout>

1. Import the UXCam agent header at the top of your MauiProgram.cs

```csharp
using Com.UXCam;
```

2. Add this call in your `CreateMauiApp` method in MauiProgram.cs

```csharp
UXCam.OptIntoVideoRecordings();
var configuration = new UXCamConfiguration("YOUR_APP_KEY");

UXCam.Start(configuration);
```

Use `UXCam.Start(configuration)` in shared code. `UXCam.StartWithConfiguration` also works, but on iOS it requires a callback: `UXCam.StartWithConfiguration(configuration, started => { })`.

3. Check the integration: run the app, open a few screens, then send the app to the background. The session appears on the dashboard shortly after. While testing, set `EnableIntegrationLogging = true` on the configuration to see what the SDK does in the device logs (see [Troubleshooting](/docs/troubleshooting-xamarin#turn-on-integration-logging)).

<GitHubCallout type="note">Done! Your MAUI app should now have the SDK installed and ready to record some sessions. Please check our following pages for information on screens, properties, and privacy.</GitHubCallout>

## SDK Installation — Xamarin (Deprecated)

[![NuGet version](https://badge.fury.io/nu/UXCam.svg)](https://www.nuget.org/packages/UXCam/3.5.1)

### iOS

1. Import the UXCam agent header at the top of your AppDelegate.cs
   ```objectivec
   using Com.UXCam;
   ```

2. Add this call as the first line of your AppDelegate FinishedLaunching method
   ```objectivec
   UXCam.optIntoVideoRecordings();

   UXCamConfiguration configuration = new UXCamConfiguration(
        userAppKey: 'userAppKey',
   );
   UXCam.startWithConfiguration(configuration);
   ```

### Android

1. Edit AndroidManifest.xml to make sure the following permissions are present
   ```swift
   <uses-permission android:name="android.permission.INTERNET" />
   <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
   ```

2. Edit AndroidManifest.xml to Add following services inside your application tag
   ```swift
   <service android:name="com.uxcam.service.HttpPostService"/>
   ```

3. In every activity that is an entry point to your app add
   ```swift
   using Com.UXCam;
   ```

4. Add UXCam.startApplicationWithConfiguration("App-key") inside onCreate method
   ```csharp
   using Com.UXCam;
   using Com.Uxcam.Datamodel;
   UXCam.OptIntoVideoRecording();
   UXConfig config = new UXConfig.Builder("your app Key")
   .Build();
   UXCam.StartWithConfiguration(config);
   ```
   <br />

## Next Steps ➞

Now that you have UXCam integrated, your sessions will start appearing on the dashboard within a few seconds after the app goes into the background. We encourage you to explore customization options such as identifying users, tagging sessions, or hiding sensitive views.\
Check out our additional documentation to learn how to further tailor UXCam to your needs!

<GitHubCallout type="success">**As Simple As That!** Your integration process is complete. Start reviewing sessions in the dashboard and explore UXCam's powerful features to get more insights into your app's user experience.</GitHubCallout>

<GitHubCallout type="note">**SDK Updates** — To stay up to date with the latest SDK improvements, visit [this link](https://developer.uxcam.com/docs/xamarin-changelog).</GitHubCallout>