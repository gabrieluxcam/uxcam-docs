---
title: Unity
excerpt: Install and initialize UXCam in a Unity project.
deprecated: false
hidden: true
icon: fa-brands fa-unity
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
# UXCam Unity Integration Guide

Welcome! This guide will help you set up UXCam in your Unity game or app, enabling you to gather insights that are crucial for improving user experience. The UXCam Unity SDK gives you one C# API that records sessions on both iOS and Android.

<GitHubReleaseBadge owner="uxcam" repo="uxcam-unity-plugin" />

## What Does a Successful Integration Look Like?

With a complete UXCam integration, you'll be able to:

* **Watch session replays**, with each Unity scene shown as a screen
* **Analyze behavior** with heatmaps and user journeys
* **Track events, users and errors** from your C# code
* **Protect your users' privacy** by hiding sensitive content

### Minimum Requirements

| Requirement | Version                                                              |
| :---------- | :------------------------------------------------------------------- |
| Unity       | 2022.3 LTS+                                                          |
| iOS         | 15.0+                                                                |
| Android     | API 21+                                                              |
| UXCam       | An account with an app key ([sign up](https://app.uxcam.com/signup)) |

If your Unity version needs a newer iOS or Android version, that minimum applies instead.

***

## Quick Start Guide

### Step 1: Install the Package

1. In Unity, open **Window > Package Manager**.
2. Click **+** and choose **Install package from git URL** (**Add package from git URL** in Unity 2022).
3. Enter this URL:

```text
https://github.com/uxcam/uxcam-unity-plugin.git?path=com.uxcam.unity#v1.0.0
```

To update later, change the version after `#v`. You can find the latest one on the [releases page](https://github.com/uxcam/uxcam-unity-plugin/releases).

> 📘 Git is required
>
> Unity needs [Git](https://git-scm.com/downloads) on your computer to install a package from a URL.

<Accordion title="Install with manifest.json instead">
Add UXCam to the `dependencies` in `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.uxcam.unity": "https://github.com/uxcam/uxcam-unity-plugin.git?path=com.uxcam.unity#v1.0.0"
  }
}
```
</Accordion>

> 🚧 Using the earlier UXCam Unity plugin?
>
> This package replaces it. Delete the earlier plugin's files from `Assets/Plugins` before you install.

### Step 2: Set Up iOS and Android

The package installs Unity's External Dependency Manager, which adds the native UXCam SDKs to your builds. Check these settings for each platform you build for:

<Tabs>
<Tab title="iOS">

1. In **Player Settings > iOS > Other Settings**, set **Target minimum iOS Version** to 15.0 or later.
2. In **Project Settings > External Dependency Manager > iOS Resolver**, keep **Swift Package Manager Integration** on.

</Tab>
<Tab title="Android">

1. In **Player Settings > Android > Publishing Settings**, turn on **Custom Main Gradle Template** and **Custom Gradle Settings Template**.
2. In **Project Settings > External Dependency Manager > Android Resolver**, keep **Copy and Patch settingsTemplate.gradle** on.

</Tab>
</Tabs>

> 📘 Already using Google's EDM4U?
>
> Unity's External Dependency Manager replaces `com.google.external-dependency-manager` and offers to switch when both are installed. See [Unity's guide](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@2.1/manual/get-started-with-edm.html).

### Step 3: Start UXCam

Your app key is in your [UXCam dashboard](https://app.uxcam.com). Start UXCam in one of two ways:

<Tabs>
<Tab title="Project Settings">

1. Open **Edit > Project Settings > UXCam** and click **Create UXCam Settings**.
2. Paste your app key. If iOS and Android are separate apps in UXCam, fill in both overrides.

UXCam now starts by itself after your first scene loads.

</Tab>
<Tab title="Code">

Use this to decide when UXCam starts, for example after the user agrees. If you created UXCam settings, turn off **Start Automatically**.

```csharp
using UnityEngine;
using UXCamSDK;

public class UXCamStarter : MonoBehaviour
{
    void Start()
    {
        var configuration = new UXCamConfiguration("YOUR_APP_KEY");
        UXCam.StartWithConfiguration(configuration, verified => Debug.Log($"UXCam recording: {verified}"));
    }
}
```

</Tab>
</Tabs>

### Step 4: Choose Whether to Record Video

By default, UXCam records screen video on **Android but not on iOS**. To get the same result on both, set the user's choice before UXCam starts. If UXCam starts by itself, do it in `Awake` in your first scene:

```csharp
void Awake()
{
    if (userAgreedToVideo) UXCam.OptIntoVideoRecording();
    else UXCam.OptOutOfVideoRecording();
}
```

### Step 5: Check Your Integration

1. **Build and run** your app on an iOS or Android device. UXCam doesn't record in the Unity Editor.
2. **Open a few scenes** for at least 30 seconds.
3. **Send the app to the background.** This uploads the session.
4. **Open your [UXCam dashboard](https://app.uxcam.com).** The session appears within a few minutes.

> 👍 As Simple As That!
>
> Your integration is complete. Before you release, [hide sensitive content](#sensitive-data-occlusion) and [set up consent](#consent-and-opt-out).

***

## Screen Tagging

UXCam uses the name of the active Unity scene as the screen name. Tag screens within a scene, such as menus and dialogs, yourself:

```csharp
UXCam.TagScreenName("Shop");
```

To leave a screen out of the session timeline, ignore it. Its video and touches are still recorded.

```csharp
UXCam.AddScreenNameToIgnore("Cutscene");
```

If you'd rather tag every screen yourself, turn off **Tag Scenes as Screens** in **Project Settings > UXCam**.

## Events and Users

```csharp
UXCam.SetUserIdentity("user-42");
UXCam.SetUserProperty("plan", "premium");

UXCam.LogEvent("Purchase", new Dictionary<string, object>
{
    ["item"] = "gems",
    ["amount"] = 500,
    ["price"] = 4.99,
});
```

Event properties can be strings, numbers, booleans, or nested dictionaries and lists of those. User properties can be strings, numbers or booleans.

## Sensitive Data Occlusion

UXCam draws masks on the device, before a session is uploaded. Don't rely on automatic masking in a Unity app: choose what to hide, then check the result in a replay.

| To hide                        | Use                                                        |
| :----------------------------- | :--------------------------------------------------------- |
| A UI element or game object    | [`UXCam Occlude`](#a-ui-element-or-game-object) component  |
| All text fields                | [`UXCam.OccludeAllTextFields`](#all-text-fields)           |
| The whole screen, for a while  | [`UXCam.OccludeSensitiveScreen`](#a-whole-screen)          |
| Screens by name                | [`UXCamBlur` or `UXCamOverlay`](#screens-by-name)          |
| Any area of the screen         | [`UXCam.SetOcclusionRects`](#any-area-of-the-screen)       |

You can also hide screens without code, in the UXCam dashboard under **Settings > Video Recording Privacy**.

### A UI element or game object

Add the **UXCam > UXCam Occlude** component to a UI element, or to a 2D or 3D object with a `Renderer`. It's hidden while the component is enabled.

```csharp
accountNumber.gameObject.AddComponent<UXCamOcclude>();
```

In Play Mode, hidden areas are outlined in red in the Game view. Two settings are worth knowing:

* **Padding** adds a margin, which helps with objects that move fast.
* **Camera** is the camera that draws the object. Set it if that isn't the canvas camera (for UI) or `Camera.main` (for everything else).

If UXCam can't tell where the object is, for example when it's partly behind the camera, it hides the whole screen.

### All text fields

This hides every `InputField` and `TMP_InputField`, and the native input box above the keyboard:

```csharp
UXCam.OccludeAllTextFields(true);
```

> 🚧 Fields this doesn't cover
>
> For text fields made with UI Toolkit or `OnGUI`, use `SetOcclusionRects`. For a field whose component is disabled but still visible, use `UXCam Occlude`.

### A whole screen

```csharp
UXCam.OccludeSensitiveScreen(true);   // hide
UXCam.OccludeSensitiveScreen(false);  // show again
```

Touches aren't recorded while the screen is hidden. To keep recording them, pass `hideGestures: false`.

### Screens by name

Blur a screen, or cover it with a solid color using `UXCamOverlay`, whenever it's shown:

```csharp
var blur = new UXCamBlur { BlurRadius = 15 };
blur.Screens.Add("Payment");
configuration.Occlusions.Add(blur); // before UXCam starts
```

To change this during a session, call `UXCam.ApplyOcclusion(blur)` or `UXCam.RemoveOcclusion(blur)`.

### Any area of the screen

Pass rectangles in screen pixels, measured from the bottom left:

```csharp
UXCam.SetOcclusionRects("debug-panel", new[] { new Rect(0, 0, 400, 300) });
UXCam.ClearOcclusionRects("debug-panel");
```

## Consent and Opt-Out

| Call                             | What it does                                                         |
| :------------------------------- | :------------------------------------------------------------------- |
| `UXCam.OptIntoVideoRecording()`  | Records screen video                                                 |
| `UXCam.OptOutOfVideoRecording()` | Stops screen video. Events and analytics are still collected         |
| `UXCam.OptOutOverall()`          | Stops all data collection                                            |
| `UXCam.OptInOverall()`           | Starts data collection again                                         |

Choices are kept on the device until the app is reinstalled or its data is cleared. Changing the video choice during a session starts a new session.

## Errors and Crashes

Native crashes are captured automatically. Report a handled C# exception, with its stack trace, like this:

```csharp
UXCam.ReportExceptionEvent(exception);
```

To report unhandled C# exceptions too, turn on **Report Unhandled C# Exceptions**.

## Session Control

| Call                                                            | What it does                                      |
| :-------------------------------------------------------------- | :------------------------------------------------ |
| `UXCam.StartNewSession()`                                       | Ends the current session and starts a new one     |
| `UXCam.StopSessionAndUploadData()`                              | Ends the current session and uploads it           |
| `UXCam.CancelCurrentSession()`                                  | Ends the current session and discards it          |
| `UXCam.PauseScreenRecording()`, `UXCam.ResumeScreenRecording()` | Pauses and resumes screen recording               |
| `UXCam.IsRecording()`                                           | Tells you whether a session is being recorded     |
| `UXCam.UrlForCurrentSession()`                                  | The session's dashboard link, once it has started |

***

## Configuration Options

Set these in **Project Settings > UXCam**, or on `UXCamConfiguration` when you start from code:

| Setting                        | Property                           | Default | What it does                                                           |
| :----------------------------- | :--------------------------------- | :------ | :--------------------------------------------------------------------- |
| Tag Scenes as Screens          | `TagScenesAutomatically`           | On      | Uses the active scene's name as the screen name                        |
| Report Unhandled C# Exceptions | `CaptureUnhandledExceptions`       | Off     | Sends unhandled C# exceptions to UXCam                                 |
| Multi-Session Record           | `EnableMultiSessionRecord`         | On      | Starts a new session each time the app returns from the background     |
| Crash Handling                 | `EnableCrashHandling`              | On      | Captures native crashes                                                |
| Integration Logging            | `EnableIntegrationLogging`         | Off     | Prints SDK logs to Xcode or Logcat. Turn it off for release builds     |
| Improved Screen Capture        | `EnableImprovedScreenCapture`      | Off     | iOS only. Uses the improved screen capture pipeline                    |
| Advanced Gesture Recognition   | `EnableAdvancedGestureRecognition` | On      | iOS only. Records swipes, pinches and rotations as well as taps        |
| Network Logging                | `EnableNetworkLogging`             | Off     | iOS only. Records requests made through `NSURLSession`                 |

## Platform Notes

* **Sessions are recorded on iOS and Android only.** In the Editor and on other platforms every call does nothing, so you don't need `#if` around UXCam code.
* **Call UXCam from the Unity main thread.** Its callbacks arrive there too.
* **Blur type and overlay color are iOS only.** Android uses its default blur and color.
* **`ExcludeMentionedScreens` must be set before UXCam starts on iOS.** Add the rule to `UXCamConfiguration.Occlusions` instead of using `ApplyOcclusion`.

## Troubleshooting

**No sessions in the dashboard**\
Check that you're running on a device, that your app key is correct, and that you sent the app to the background. Turn on **Integration Logging** to see SDK logs in Xcode, or in Logcat with `adb logcat -s UXCam UXCamUnity`.

**Sessions have no video**\
Call `UXCam.OptIntoVideoRecording()` before UXCam starts ([Step 4](#step-4-choose-whether-to-record-video)).

**iOS build: `'UXCam/UXCam.h' file not found`, or undefined `UXCam` symbols**\
Turn on **Swift Package Manager Integration** ([Step 2](#step-2-set-up-ios-and-android)), then build the Xcode project again.

**Android build: `package com.uxcam does not exist`**\
Run **Assets > External Dependency Manager > Android Resolver > Resolve**, then check the Gradle templates ([Step 2](#step-2-set-up-ios-and-android)).

**Android build: `Could not find com.uxcam:uxcam`**\
Check that `settingsTemplate.gradle` lists `https://sdk.uxcam.com/android`. If it doesn't, see [Step 2](#step-2-set-up-ios-and-android).

***

## Next Steps

You're recording sessions! Now get the most out of them:

<Cards columns={3}>
  <Card title="Understanding Occlusion" href="/docs/understanding-occlusion" icon="fa-solid fa-eye-slash">
    Learn how to protect sensitive data in recordings.
  </Card>

  <Card title="Privacy and Compliance" href="/docs/privacy-and-compliance" icon="fa-solid fa-shield-halved">
    GDPR, CCPA, consent and data handling.
  </Card>

  <Card title="Unity SDK on GitHub" href="https://github.com/uxcam/uxcam-unity-plugin" icon="fa-brands fa-github">
    Source code, releases and a sample project.
  </Card>
</Cards>

***

**Need Help?** [Report an issue](https://github.com/uxcam/uxcam-unity-plugin/issues) or contact <team@uxcam.com>.
