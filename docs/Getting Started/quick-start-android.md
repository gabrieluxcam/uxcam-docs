---
title: Quick Start - Android
excerpt: Get UXCam running in your Android app in 5 minutes
deprecated: false
hidden: false
icon: fa-brands fa-android
metadata:
  title: 'Android Quick Start - UXCam'
  description: 'Fastest way to add UXCam session recording to your Android app'
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: android
      title: Full Android Guide
---

# Android Quick Start

Get session recording working in your Android app in under 5 minutes.

## Prerequisites

- Android Studio
- minSdkVersion 21+
- Android Gradle Plugin 8.0+ if you use the UXCam Gradle plugin
- A [UXCam account](https://app.uxcam.com/signup) with an app key

---

## Step 1: Add the SDK

<GitHubCallout type="tip">**New: add UXCam with the Gradle plugin.** From SDK 3.13.0 the recommended setup is the `com.uxcam.android` plugin, which also records your app's network requests without code changes. Projects that use the Maven dependency keep working. [See how to switch](/docs/android#moving-from-the-maven-dependency-to-the-gradle-plugin).</GitHubCallout>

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

---

## Step 2: Initialize UXCam

In your Application class:

```kotlin
import com.uxcam.UXCam
import com.uxcam.datamodel.UXConfig

class MyApp : Application() {
  override fun onCreate() {
    super.onCreate()
    val config = UXConfig.Builder("YOUR_APP_KEY").build()
    UXCam.startWithConfiguration(config)
  }
}
```

<Accordion title="Java version">
```java
import com.uxcam.UXCam;
import com.uxcam.datamodel.UXConfig;

public class MyApp extends Application {
  @Override
  public void onCreate() {
    super.onCreate();
    UXConfig config = new UXConfig.Builder("YOUR_APP_KEY").build();
    UXCam.startWithConfiguration(config);
  }
}
```
</Accordion>

---

## Step 3: Verify It Works

1. Run your app on a device or emulator
2. Navigate through a few screens
3. Send the app to background
4. Check your [UXCam Dashboard](https://app.uxcam.com) - your session should appear within a few minutes

<GitHubCallout type="tip">Enable debug logs with `.enableIntegrationLogging(true)` on your config to see UXCam messages in Logcat.</GitHubCallout>

---

## Next Steps

You're recording sessions! Now customize your integration:

<Cards columns={2}>
  <Card title="Full Android Guide" href="/docs/android" icon="fa-brands fa-android">
    Complete setup with all configuration options
  </Card>

  <Card title="Tag Screens" href="/docs/screen-tagging" icon="fa-solid fa-mobile">
    Enable heatmaps and screen analytics
  </Card>

  <Card title="Mask Sensitive Data" href="/docs/sensitive-data-occlusion" icon="fa-solid fa-eye-slash">
    Protect passwords and PII
  </Card>

  <Card title="Track Events" href="/docs/events" icon="fa-solid fa-bolt">
    Capture custom user actions
  </Card>
</Cards>
