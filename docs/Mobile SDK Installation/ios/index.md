---
title: iOS SDK Integration Guide
excerpt: How to Get Started with UXCam for iOS
deprecated: false
hidden: false
icon: fa-brands fa-apple
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<GitHubCallout type="note">Need an account? **[Start free](https://app.uxcam.com/signup)** – most teams complete this setup in **under 15 minutes**.</GitHubCallout>

<JumpCallout to="#quick-start-only-a-couple-of-lines-of-code">Jump to Quickstart</JumpCallout>

<GitHubCallout type="warning">**CocoaPods support ended with 3.12.0.** From 3.13.0, the iOS SDK is available only through Swift Package Manager (SPM) and requires iOS 15.0 or later. If you use CocoaPods, you can stay on 3.12.0 or [move to SPM](#moving-from-cocoapods-to-swift-package-manager).</GitHubCallout>

# Integration Journey at a Glance

1. **[Customize SDK Configuration](#quick-start-only-a-couple-of-lines-of-code)** — Capture your first live session.
2. **[Tag Screens](/docs/screen-tagging-ios)** — Enable heat-maps & screen analytics.
3. **[Mask Sensitive Data](/docs/sensitive-data-occlusion-ios)** — Hide passwords and other GDPR/CCPA data.
4. **[Identify Users & Set Properties](/docs/user-properties-ios)** — Unify sessions, power funnels & cohorts.
5. **[Track Custom Events](/docs/events-ios)** — Measure key actions & run final QA.

<GitHubCallout type="tip"> ★ **Optional but highly recommended.** Ship steps 1-3 to start getting session replays and heatmaps, then add steps 4-5 for deeper analytics.</GitHubCallout>

<Accordion title="Key Benefits After Setup" icon="fa-info-circle">
  - **Session Replay + Heatmaps** – Watch every user experience moment in full context.
    - **Advanced Product Analytics** – funnels, retention, feature adoption.
    - **Insight Alerts** – journey summaries, rage-tap & anomaly detection.
    - **Engineering Analytics** – Connect client-side performance to real sessions. Monitor crashes, ANRs, and handled exceptions with session replay and developer logs for faster debugging.
</Accordion>

<Accordion title="Tips Before You Begin" icon="fa-bolt">
  - Create **separate keys** for _debug_ & _production_ to keep data clean.
    - Use **feature flags** to toggle UXCam in staging builds.
    - Check Logcat for **“Verification successful”** and **“Session/Video uploaded”** messages to confirm the integration is working correctly.
</Accordion>

<GitHubCallout type="warning">**Note for SwiftUI developers:** If you're working with SwiftUI, you may add the dedicated SwiftUI SDK instead of the regular iOS one, you can check the initial setup [here](https://developer.uxcam.com/docs/swiftui-ios).</GitHubCallout>

<br />

## Step 1: Get your App Key

### 1.1: Find your app key

If you don't already have it, find it in App Settings -> App Key on your <a href="https://app.uxcam.com" target="_blank" rel="noopener">UXCam Dashboard</a>.


<Image src="https://files.readme.io/5879b95c4dd8fb37220bdafe37a126498ca203c86da7fecbffb2dcd2fb241b47-image.png" align="center" />


<GitHubCallout type="important">**Create separate keys for debug/production.** Keep your data clean, no need to mix test actions with real user insights!</GitHubCallout>

### 1.2: Keep it out of source control:

Put the key in an ignored `.xcconfig` file or pass it in as an environment variable from your CI, then reference it via a build-setting placeholder (e.g. `$(UXCAM_APP_KEY)`) so the value is injected at compile-time and never hard-coded in source.

## Quick Start: Only a Couple of Lines of Code

<GitHubReleaseBadge owner="uxcam" repo="uxcam-ios" />

Let's get you started with the basics. With just a few lines of code, you'll be on your way to capturing user sessions in your test app.

### Adding the Dependencies

#### Swift Package Manager (recommended)

- In Xcode, go to **File > Add Package Dependencies...** and enter this URL:

`https://github.com/uxcam/uxcam-ios`

- Choose **Up to Next Major Version** from `3.12.0`, then add the **UXCam** product to your app target.

iOS SDK 3.13.0 and later need an iOS deployment target of 15.0 or later. If your app supports earlier iOS versions, choose **Exact Version** `3.12.0` instead.

If you manage dependencies in a `Package.swift` file instead:

```swift
dependencies: [
    .package(url: "https://github.com/uxcam/uxcam-ios", from: "3.12.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [.product(name: "UXCam", package: "uxcam-ios")]
    )
]
```

#### CocoaPods (legacy, up to 3.12.0)

<GitHubCallout type="warning">**3.12.0 is the last CocoaPods release.** From 3.13.0 the iOS SDK is published only through Swift Package Manager and requires iOS 15.0 or later. CocoaPods keeps installing 3.12.0 and earlier versions, but you will not get later fixes or features through CocoaPods.</GitHubCallout>

- Add UXCam to your `Podfile`:

`pod 'UXCam', '~> 3.12.0'`

- Run <code>pod install</code> in the project directory to download dependency.

<Terminal>
  {`
                                                                                      $ pod install
                                                                                    `}
</Terminal>

#### Moving from CocoaPods to Swift Package Manager

1. Remove the `pod 'UXCam'` line from your `Podfile`.
2. Run `pod install` to remove UXCam from your project. If UXCam was your only pod, you can run `pod deintegrate` instead.
3. Add the Swift Package Manager package `https://github.com/uxcam/uxcam-ios` (product **UXCam**) as shown above.
4. Build and run. Your code does not change: keep `import UXCam` and your existing configuration.

## Initializing UXCam

1. Imports:

```swift
import UXCam
```

2. Configuration

Add the following initialisation to `application:didFinishLaunchingWithOptions:` in your `AppDelegate`:

```swift
let configuration = UXCamConfiguration(appKey: "YOUR_APP_KEY")
```

> Replace "YourAppKey" with the app key available on your UXCam dashboard.

3. Then, start the SDK with your configuration object

```swift
import UXCam

func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    let config = UXCamConfiguration(appKey: "YOUR_APP_KEY")

    UXCam.optIntoVideoRecordings()

    #if DEBUG
    // 🔍 Enable verbose integration logs in Debug builds only
    config.enableIntegrationLogging = true
    #endif

    UXCam.start(with: config)
    return true
}
```

***

## Available Configuration Options:

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">enableAutomaticScreenNameTagging</code>

  <br />

  <em style={{ fontSize: "13px" }}>Used to disable automatic screen tagging if manual tagging of the screens will be done, default is true</em>
</p>

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">enableAdvancedGestureRecognition</code>

  <br />

  <em style={{ fontSize: "13px" }}>Control the gesture recognizers used by UXCam. Set TRUE to enable the full range of gesture recognizers (the default) or FALSE to limit it to basic gestures.</em>
</p>

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">enableCrashHandling</code>

  <br />

  <em style={{ fontSize: "13px" }}>Crash handling is enabled by default, to let you capture all the sessions with crashes and see the corresponding crash logs.</em>
</p>

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">enableMultiSessionRecord</code>

  <br />

  <em style={{ fontSize: "13px" }}>Enable or disable recording of multiple sessions per app launch. Default is true.</em>
</p>

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">enableIntegrationLogging</code>

  <br />

  <em style={{ fontSize: "13px" }}>Enable verbose SDK logs in the console for debugging. Default is false. Enable only in DEBUG builds.</em>
</p>

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">enableNetworkLogging</code>

  <br />

  <em style={{ fontSize: "13px" }}>Capture per-request network data (URL, method, status code, timing) for timeline correlation. Available since v3.7.9. Default is false.</em>
</p>

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">occlusion</code>

  <br />

  <em style={{ fontSize: "13px" }}>Set a <code>UXCamOcclusion</code> object to pre-configure sensitive data masking at SDK start. See <a href="https://developer.uxcam.com/docs/sensitive-data-occlusion-ios">Sensitive Data Occlusion</a>.</em>
</p>

<p style={{ fontSize: "18px" }}>
  <code className="language-swift">environment</code>

  <br />

  <em style={{ fontSize: "13px" }}>Set the app environment: <code>.alpha</code>, <code>.beta</code>, or <code>.release</code>. Useful for filtering sessions by build type on the dashboard.</em>
</p>

## Build & Test

Run the app on a simulator or device, navigate a few screens, then send it to the background. Your first session replay will appear on the UXCam dashboard within seconds.

<GitHubCallout type="success">**As Simple As That!** This will complete the integration process. Your session will be shown on the dashboard within a few seconds after the app goes in the background.</GitHubCallout>

> We recommend that after you've set this up and have reviewed some sessions from your tests, get to the customisation features UXCam offers, let's go to the next steps!

## Video Tutorial:

<Embed title="" typeOfEmbed="youtube" url="https://www.youtube.com/watch?v=i9ReMW6sL9k" href="https://www.youtube.com/watch?v=i9ReMW6sL9k" html="%3Ciframe%20class%3D%22embedly-embed%22%20src%3D%22%2F%2Fcdn.embedly.com%2Fwidgets%2Fmedia.html%3Fsrc%3Dhttps%253A%252F%252Fwww.youtube.com%252Fembed%252Fi9ReMW6sL9k%253Ffeature%253Doembed%26display_name%3DYouTube%26url%3Dhttps%253A%252F%252Fwww.youtube.com%252Fwatch%253Fv%253Di9ReMW6sL9k%26image%3Dhttps%253A%252F%252Fi.ytimg.com%252Fvi%252Fi9ReMW6sL9k%252Fhqdefault.jpg%26type%3Dtext%252Fhtml%26schema%3Dyoutube%22%20width%3D%22854%22%20height%3D%22480%22%20scrolling%3D%22no%22%20title%3D%22YouTube%20embed%22%20frameborder%3D%220%22%20allow%3D%22autoplay%3B%20fullscreen%3B%20encrypted-media%3B%20picture-in-picture%3B%22%20allowfullscreen%3D%22true%22%3E%3C%2Fiframe%3E" providerName="YouTube" providerUrl="https://www.youtube.com/" />

## Next Steps ➡️

You’ve successfully integrated UXCam and sent some sessions, great job! 🎉  But there's so much more you can do. Now, let’s go further into setting things up.

<Cards>
  <Card title="Tag Screens" href="https://developer.uxcam.com/docs/screen-tagging-ios" icon="fa-mobile">
    Take full advantage of heatmaps and screen analytics.

    > Review Automatic or Manual Tagging
  </Card>

  <Card title="Mask PII Data" href="https://developer.uxcam.com/docs/sensitive-data-occlusion-ios" icon="fa-credit-card">
    Protect your users’ privacy by masking sensitive data.

    > Mask or Blur Screens, Views and Fields
  </Card>

  <Card title="Assign User IDs" href="/docs/user-properties-ios" icon="fa-user">
    Get the full picture with user-level analytics.

    > Assign Custom User IDs and Properties
  </Card>

  <Card title="Send Events" href="/docs/events-ios" icon="fa-question">
    Gain deeper insights into your users' interactions.

    > Send Events and Add Properties
  </Card>
</Cards>