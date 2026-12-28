---
title: How Session Recording Works
excerpt: Technical overview of UXCam's screen capture and session reconstruction
deprecated: false
hidden: false
metadata:
  title: How Session Recording Works - UXCam
  description: Understand the technical approach behind UXCam session recording
  robots: index
next:
  description: ''
---

# How Session Recording Works

UXCam captures user sessions by recording screen content, touch interactions, and navigation events. This guide explains the technical approach so you can make informed decisions about privacy, performance, and integration.

---

## Overview

UXCam captures the screen at a steady rate, about once per second on Android and up to twice per second on iOS at the default quality, along with touches and events. The video is encoded on the device.

```
Screen Snapshots + Touch Events + Metadata → Compressed Data → Upload → Session Reconstruction → Playback
```

This approach provides:
- **Smaller data sizes** than continuous video
- **Better privacy control** - specific elements can be excluded before capture
- **Lower performance impact** than screen recording

---

## What Gets Captured

### Screen Content

UXCam captures the visual state of screens through platform-specific mechanisms:

| Platform         | Capture Method                                                                                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Android**      | Screen capture, about 1 frame per second at the default quality, encoded into a video on the device                                                         |
| **iOS**          | Screen capture on the main thread, up to 2 frames per second at the default quality, processed on background threads and encoded into a video on the device |
| **React Native** | Native bridge to underlying platform                                                                                                                        |
| **Flutter**      | Platform channel to native layer                                                                                                                            |
| **Web**          | DOM mutations and styling                                                                                                                                   |

Captures happen at:
- Screen transitions
- User interactions
- Periodic intervals (configurable)

### Touch Interactions

All touch events are captured with:
- **Location** (x, y coordinates)
- **Type** (tap, swipe, scroll, long press)
- **Timestamp**
- **Target element** (when identifiable)

### Metadata

Each session includes:
- Device information (model, OS version, screen size)
- App version
- Session timing
- Custom events you log
- User properties you set

---

## Recording Modes

### Schematic Recording

Captures screen structure as wireframes without actual content.

```
┌─────────────────┐
│  ████████████   │  ← Title bar
├─────────────────┤
│  [Profile Image]│  ← Image placeholder
│  ██████████     │  ← Text placeholder
│  ████████       │
├─────────────────┤
│  [Button]       │  ← Button placeholder
└─────────────────┘
```

**Benefits:**
- Maximum privacy - no actual content captured
- Smaller data sizes
- Still shows layout, navigation, and interactions

**How it is enabled:**
Schematic recording is not switched on with an SDK call. It is a setting of your app on the UXCam side, not something the SDK enables in code. If you need it, contact UXCam support. `optIntoVideoRecordings()` does something different: it opts a device into video recording.

### Full Recording

Captures actual screen content. Requires careful attention to sensitive data occlusion.

**Use when:**
- You need to see exact UI content
- Design/UX review requires visual fidelity
- You have proper occlusion configured

---

## Data Flow

### 1. Capture (On Device)

```
User Interaction → Screen Snapshot → Touch Event → Local Buffer
```

- Snapshots are compressed immediately
- Occlusion is applied before data leaves the device
- Data accumulates in memory buffer

### 2. Transmission

**Mobile**

```
App Backgrounds → Buffer Serialized → HTTPS Upload → UXCam Servers
```

* Upload happens when app goes to background. Sessions still waiting can also upload when the app opens, comes back to the foreground, or gets its connection back
* Uses HTTPS with certificate pinning
* Retries failed uploads on next session
* Data is compressed before transmission
* Sessions recorded without a connection wait on the device. You can limit how many offline videos are kept per device. If iOS offloads the app, unsent sessions are kept. They’re lost only if the user deletes the app
* In App settings > Video recording, you can choose Wi-Fi only or Wi-Fi and mobile data, and set a monthly mobile-data limit per device (Android SDK 3.1.12 and iOS SDK 3.1.9 or later)

**Web**

```
Page Changes → Compressed in the Browser → HTTPS Upload in Chunks → UXCam Servers
```

* Data is gzip-compressed in the browser before it’s sent
* Chunks upload every 30 seconds or every 384 KB, whichever comes first
* Failed uploads are kept in memory and retried, with up to about 4 minutes between tries
* If the connection is down for more than about 7 minutes after the last successful upload, the session ends and the data recorded offline is dropped
* WebSocket is used only as a fallback. It streams data continuously and has no offline buffer, so the session ends when the connection drops

### 3. Processing

```
Raw Data → Session Assembly → Video Encoding → Dashboard Availability
```

- Sessions appear in dashboard within minutes
- Events and metadata are indexed for search

---

## Performance Considerations

The values below are for the mobile SDKs, from our tests of the native Android and iOS SDKs. React Native, Flutter and .NET MAUI apps use these SDKs underneath, but we haven't measured their plugins. For the test setup and full results, see [Does the UXCam mobile SDK slow down your app? We measured it (2026)](https://uxcam.com/blog/why-uxcam-best-sdks/). For websites, see the Web section at the end and [Web SDK Performance & Data Usage](https://developer.uxcam.com/docs/web-sdk-performance).

### App Size and Start-up

* About 1 MB added to an Android app and about 1.3 MB to an iOS app
* Starting the SDK takes 1 to 3 ms. In an earlier test with SDK 3.10.7 on a Galaxy M11, a low-end Android phone, cold start was about 90 ms longer

### Memory

* About 33 MB more while recording on a Pixel 11 and about 7 MB more on an iPhone 16 Pro (medians while scrolling). On iPhone it goes higher when frames are captured more often.

### CPU

* On iOS, the screen is captured on the main thread and processed on background threads
* At the default quality, the SDK captures about 1 frame per second on Android and up to 2 per second on iOS
* In our tests, recording made no clear difference to scrolling smoothness on an iPhone 15 Pro or a Pixel 11

### Network

* Upload when the app goes to the background. Sessions recorded offline stay on the device and are sent later.
* About 0.2 MB per minute on Android 12 or newer with SDK 3.13.0 and later, and about 0.4 MB per minute on iOS, at the default recording quality
* You can choose Wi-Fi only or Wi-Fi and mobile data in the recording settings

### Data per Session

Data uploaded per session at the default recording quality, compressed and encrypted:

| Session length | Android (SDK 3.13.0 or later, Android 12 or newer) | iOS      |
| :------------- | :------------------------------------------------- | :------- |
| 1 minute       | \~0.2 MB                                           | \~0.4 MB |
| 5 minutes      | \~1 MB                                             | \~2 MB   |
| 10 minutes     | \~2.1 MB                                           | \~4 MB   |
| 30 minutes     | \~6.2 MB                                           | \~12 MB  |

* Nearly all of it is the compressed replay video. Taps, screen names and custom events add about 12 KB per session on Android and about 16 KB on iOS.
* SDK 3.13.0 made Android recordings about 70% smaller on Android 12 and newer. On Android 11 and older the saving is about 20%, so sessions there use more than the table shows. Update to 3.13.0 or later to get these numbers.
* A mostly still screen uploads less, and constant scrolling uploads more.

### If Something Fails

* The SDK wraps its work in error handling. If something fails inside the SDK, it stops recording and your app keeps running. You lose that session’s recording, and your users don’t notice.
* If there’s no connection, the session waits on the device and is sent later.

### Battery

* No continuous background activity
* Upload uses efficient batch transmission

### Web

* Recording runs on the page’s main thread. On a typical page it used about 84 ms of CPU time per minute in our tests
* About 1 MB of extra memory
* About 12 KB uploaded per minute on a typical page
* The largest single piece of work is the first snapshot after the page loads. Its cost grows with the number of elements on the page

---

## What's NOT Captured

UXCam does NOT capture:

- **Audio** - No microphone access
- **Keyboard input** - Key presses aren't logged (only that typing occurred)
- **System UI** - Notification shade, control center, etc.
- **Other apps** - Only your app's content
- **Background activity** - Recording pauses when app is backgrounded

---

##

## Platform-Specific Details

### Android

- Captures the screen about once per second at the default quality
- Works with Activities, Fragments, and Jetpack Compose
- WebView content captured through special handling

### iOS

- Captures the screen on the main thread, up to twice per second at the default quality, and processes it on background threads
- Works with UIKit and SwiftUI
- WebView content captured with cross-origin considerations

### Web

* Uses DOM observation
* Captures CSS styling and layout
* Single Page App navigation tracked
* Flutter Web apps are recorded as pictures of the canvas, up to 3 per second, through the Flutter SDK

## Troubleshooting Data Issues

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| Sessions not appearing | App force-closed before upload | Send app to background normally |
| Missing screens | Automatic tagging not detecting | Use manual screen tagging |
| Blank areas in recording | Occlusion applied | Check occlusion configuration |
| Slow upload | Large session | Check for performance issues causing excessive captures |

---

## Further Reading

- [Understanding Occlusion](/docs/understanding-occlusion) - Privacy protection in recordings
- [Privacy and Compliance](/docs/privacy-and-compliance) - Data handling and regulations
- [Screen Tagging](/docs/screen-tagging) - Naming screens for analytics