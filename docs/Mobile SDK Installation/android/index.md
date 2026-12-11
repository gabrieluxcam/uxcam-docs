---
title: Android SDK Integration Guide
excerpt: How to Get Started with UXCam for Android
deprecated: false
hidden: false
icon: fa-brands fa-android
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: screen-tagging
      title: Screen Tagging
---
<GitHubCallout type="note">Need an account? \*\*[Start free](https://app.uxcam.com/signup)      \*\* – most teams complete this setup in **under 15 minutes**.</GitHubCallout>

<JumpCallout to="#android-sdk--quickstart">Jump to Quickstart</JumpCallout>

# Integration Journey at a Glance

1. **[Customize SDK Configuration](#android-sdk--quickstart)** — Capture your first live session.
2. **[Tag Screens](/docs/screen-tagging)** — Enable heat-maps & screen analytics.
3. **[Mask Sensitive Data](/docs/sensitive-data-occlusion)** — Hide passwords and other GDPR/CCPA data.
4. **[Identify Users & Set Properties](/docs/user-properties)** — Unify sessions, power funnels & cohorts.
5. **[Track Custom Events](/docs/events)** — Measure key actions & run final QA.

<GitHubCallout type="tip"> ★ **Optional but highly recommended.** Ship steps 1-3 to start getting session replays and heatmaps, then add steps 4-5 for deeper analytics.</GitHubCallout>

<Accordion title="Key Benefits After Setup" icon="fa-info-circle">
  * **Session Replay + Heatmaps** – Watch every user experience moment in full context.
  * **Advanced Product Analytics** – funnels, retention, feature adoption.
  * **Insight Alerts** – journey summaries, rage-tap & anomaly detection.
  * **Engineering Analytics** – Connect client-side performance to real sessions. Monitor crashes, ANRs, and handled exceptions with session replay and developer logs for faster debugging.
</Accordion>

<Accordion title="Tips Before You Begin" icon="fa-bolt">
  * Create **separate keys** for *debug* & *production* to keep data clean.
  * Use **feature flags** to toggle UXCam in staging builds.
  * With `enableIntegrationLogging(true)` set, check Logcat for **Application key is verified** to confirm the integration is working correctly.
</Accordion>

***

# Android SDK · Quickstart

<GitHubCallout type="tip">**New: add UXCam with the Gradle plugin.** From SDK 3.13.0 the recommended setup is the `com.uxcam.android` plugin, which also records your app's network requests without code changes. Projects that use the Maven dependency keep working. [See how to switch](#moving-from-the-maven-dependency-to-the-gradle-plugin).</GitHubCallout>

## Step 1: Get your app key

**Requirements:** Android 5.0 (API 21) or later. The Gradle plugin needs Android Gradle Plugin 8.0 or later.

1. Find your app key in **App Settings → App Key** on the <a href="https://app.uxcam.com" target="_blank" rel="noopener">UXCam Dashboard</a>. Use separate keys for debug and production builds.
2. Keep the key out of source control: put it in `local.properties` or inject it from CI, and read it at build time instead of hard-coding it. [Initialize SDK and Start Recording](/docs/initialise-sdk-and-start-recording-android) shows how to do this with `BuildConfig`.

<Image align="center" src="https://files.readme.io/5879b95c4dd8fb37220bdafe37a126498ca203c86da7fecbffb2dcd2fb241b47-image.png" />

***

## Step 2: Add the SDK

### Add the UXCam repository

In your project's settings file, add the UXCam repository to both blocks.

```kotlin settings.gradle.kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
        maven("https://sdk.uxcam.com/android/")
    }
}

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://sdk.uxcam.com/android/")
    }
}
```
```groovy settings.gradle
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
        maven { url = 'https://sdk.uxcam.com/android/' }
    }
}

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = 'https://sdk.uxcam.com/android/' }
    }
}
```

If your project lists its repositories under `allprojects` in the root build file, add the repository there instead of in `dependencyResolutionManagement`.

### Option 1: Gradle plugin (recommended)

The plugin adds the SDK and lets UXCam record your app's network requests (OkHttp and `HttpURLConnection`) without code changes. Apply it in your app module. It needs Android Gradle Plugin 8.0, Gradle 8.0 and JDK 17, or later.

```kotlin app/build.gradle.kts
plugins {
    id("com.android.application")
    id("com.uxcam.android") version "3.14.0"
}
```
```groovy app/build.gradle
plugins {
    id 'com.android.application'
    id 'com.uxcam.android' version '3.14.0'
}
```

You don't need a separate `implementation` line. If you added `com.uxcam:uxcam` before, remove it.

### Option 2: Maven dependency

If your project can't use the plugin, add the SDK as a dependency instead.

```kotlin app/build.gradle.kts
dependencies {
    implementation("com.uxcam:uxcam:3.14.0")
}
```
```groovy app/build.gradle
dependencies {
    implementation 'com.uxcam:uxcam:3.14.0'
}
```

With this option, network requests are not recorded automatically. To record OkHttp requests, add UXCam's interceptor to your client with `.addInterceptor(UXCam.getOkHttpInterceptor())`. `HttpURLConnection` requests are recorded only with the plugin.

Replace `3.14.0` with the latest version from the [Android changelog](/docs/android-changelog).

<Accordion title="Gradle plugin options" icon="fa-sliders">

Set these in a `uxcam` block in your app module. All of them are optional.

| Option | Default | What it does |
|--------|---------|--------------|
| `networkInstrumentation` | `true` | Set to `false` to stop the plugin from recording network requests. |
| `sdkVersion` | The plugin's own version | The `com.uxcam:uxcam` version the plugin adds. |
| `excludedBuildTypes`, `excludedFlavors`, `excludedVariants` | none | Build types, flavors or variants the plugin leaves alone: it adds neither the SDK nor network recording to them, so code that is compiled into them must not use UXCam classes. |

```kotlin app/build.gradle.kts
uxcam {
    networkInstrumentation.set(false)
    excludedBuildTypes.set(setOf("benchmark"))
}
```
```groovy app/build.gradle
uxcam {
    networkInstrumentation = false
    excludedBuildTypes = ['benchmark']
}
```

</Accordion>

***

## Step 3: Start recording

Start UXCam in your `Application` class.

```kotlin Kotlin
import android.app.Application
import com.uxcam.UXCam
import com.uxcam.datamodel.UXConfig

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        val config = UXConfig.Builder("YOUR_APP_KEY")
            .enableIntegrationLogging(true)
            .build()
        UXCam.startWithConfiguration(config)
    }
}
```
```java Java
import android.app.Application;
import com.uxcam.UXCam;
import com.uxcam.datamodel.UXConfig;

public class MyApp extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        UXConfig config = new UXConfig.Builder("YOUR_APP_KEY")
            .enableIntegrationLogging(true)
            .build();
        UXCam.startWithConfiguration(config);
    }
}
```

If the class is new, register it in `AndroidManifest.xml` with `<application android:name=".MyApp">`.

Run the app and check Logcat for **Application key is verified**. Then send the app to the background.

<GitHubCallout type="success">This completes the most basic integration process. Your first session appears on the dashboard within a few minutes. Remove `enableIntegrationLogging(true)` before you release.</GitHubCallout>

***

## Moving from the Maven dependency to the Gradle plugin

If your app already uses `implementation 'com.uxcam:uxcam:…'`, it keeps working and you don't have to change anything. To switch to the plugin:

1. Add the UXCam repository to `pluginManagement` in your settings file, as shown in [Step 2](#add-the-uxcam-repository).
2. Apply the `com.uxcam.android` plugin in your app module.
3. Remove the `implementation 'com.uxcam:uxcam:…'` line.

Your `UXCam.startWithConfiguration` code does not change. If you added `UXCam.getOkHttpInterceptor()` to your OkHttp client, you can remove it.

***

# Advanced SDK Configuration

You can control how the SDK is configured via the configuration object you create, the available parameters are below:

## Enable Debug Logs?

Set our configuration option `.enableIntegrationLogging(bool)` as `true` to see detailed UXCam logs in Logcat. This is useful for verifying your setup and troubleshooting any issues.

## Other Configuration Options

* `.enableAutomaticScreenNameTagging(bool)`  True by Default. Set to false if you want to disable automatic screen tagging.
* `.occlusions(Arrays.asList(occlusion))` For passing occlusion for screens from the SDK startup, we'll get to that [here](/docs/sensitive-data-occlusion).
* `.enableCrashHandling(bool)` True by Default. Set to false if you want to disable crash capture.
* `.enableMultiSessionRecord(bool)` True by Default. Set to false to stop any session after the first one from being recorded.

***

## Video Tutorial

<Embed typeOfEmbed="youtube" url="https://www.youtube.com/watch?v=BZxD0snh9mE" html="%3Ciframe%20class%3D%22embedly-embed%22%20src%3D%22%2F%2Fcdn.embedly.com%2Fwidgets%2Fmedia.html%3Fsrc%3Dhttps%253A%252F%252Fwww.youtube.com%252Fembed%252FBZxD0snh9mE%253Ffeature%253Doembed%26display_name%3DYouTube%26url%3Dhttps%253A%252F%252Fwww.youtube.com%252Fwatch%253Fv%253DBZxD0snh9mE%26image%3Dhttps%253A%252F%252Fi.ytimg.com%252Fvi%252FBZxD0snh9mE%252Fhqdefault.jpg%26type%3Dtext%252Fhtml%26schema%3Dyoutube%22%20width%3D%22854%22%20height%3D%22480%22%20scrolling%3D%22no%22%20title%3D%22YouTube%20embed%22%20frameborder%3D%220%22%20allow%3D%22autoplay%3B%20fullscreen%3B%20encrypted-media%3B%20picture-in-picture%3B%22%20allowfullscreen%3D%22true%22%3E%3C%2Fiframe%3E" href="https://www.youtube.com/watch?v=BZxD0snh9mE" providerUrl="https://www.youtube.com/" providerName="YouTube" />

# Next Steps

You've successfully integrated UXCam and sent some sessions, great job! But there's so much more you can do. Now, let's go further into setting things up.

<Cards columns={4}>
  <Card title="Tag Screens" href="https://developer.uxcam.com/docs/screen-tagging" icon="fa-mobile">
    Take full advantage of heatmaps and screen analytics.

    > Review Automatic or Manual Tagging
  </Card>

  <Card title="Mask PII Data" href="https://developer.uxcam.com/docs/sensitive-data-occlusion" icon="fa-credit-card">
    Protect your users’ privacy by masking sensitive data.

    > Mask or Blur Screens, Views and Fields
  </Card>

  <Card title="Assign User IDs" href="/docs/user-properties" icon="fa-user">
    Get the full picture with user-level analytics.

    > Assign Custom User IDs and Properties
  </Card>

  <Card title="Send Events" href="/docs/events" icon="fa-question">
    Gain deeper insights into your users' interactions.

    > Send Events and Add Properties
  </Card>
</Cards>
