---
title: Advanced Configuration and APIs
deprecated: false
hidden: false
metadata:
  description: >-
    Advanced UXCam Android SDK configuration options, recording control, crash
    handling, and privacy APIs.
  robots: index
---

# Advanced Configuration & APIs

This section covers advanced UXCam Android SDK features beyond the basic integration.

<Cards columns={2}>
  <Card title="Control Recording" href="/docs/control-recording-android" icon="fa-video">
    Start, stop, and manage session recording programmatically.
  </Card>

  <Card title="Crashes & ANRs" href="/docs/crashes-anrs-android" icon="fa-bug">
    How UXCam captures crash reports and ANR events.
  </Card>

  <Card title="Opt In / Opt Out" href="/docs/opt-in-opt-out-android" icon="fa-user-shield">
    Give users control over session recording for privacy compliance.
  </Card>

  <Card title="Pause & Resume Recording" href="/docs/pause-and-resume-video-recording-android" icon="fa-pause-circle">
    Temporarily pause recording for sensitive flows without stopping the session.
  </Card>

  <Card title="Integration Logging" href="/docs/integration-logging-guide-for-developers-copy-android" icon="fa-terminal">
    Enable verbose SDK logs for debugging your integration.
  </Card>

  <Card title="Report Handled Exceptions" href="/docs/report-handled-exceptions-1-android" icon="fa-exclamation-triangle">
    Send caught exceptions to UXCam alongside session replays.
  </Card>

  <Card title="Troubleshooting FAQs" href="/docs/troubleshooting-android" icon="fa-question-circle">
    Common issues and solutions during Android integration.
  </Card>
</Cards>

---

## UXConfig Builder Reference

All configuration is set via `UXConfig.Builder` before calling `UXCam.startWithConfiguration()`:

```kotlin Kotlin
val config = UXConfig.Builder("YOUR_APP_KEY")
    // Screen tagging
    .enableAutomaticScreenNameTagging(true)            // default: true
    .enableReadableFragmentNames(true)                 // default: true (v3.10.0+)

    // Recording behavior
    .enableMultiSessionRecord(true)                    // default: true
    .enableCrashHandling(true)                         // default: true

    // Debugging
    .enableIntegrationLogging(false)                   // default: false
    .enableVerboseLogging(false)                       // default: false

    // Security
    .allowSecureWindowCapture(false)                   // default: false (SDK 3.13.0+)

    // Environment filtering
    .environment(Environment.RELEASE)                  // ALPHA | BETA | RELEASE

    // Privacy — set occlusion at init time
    .occlusions(listOf(/* UXCamOcclusion objects */))  // optional

    // Experimental
    // .enableExperimentalForceQuitVideoRecovery()     // opt-in: recovers video on force quit

    .build()

UXCam.startWithConfiguration(config)
```

```java Java
UXConfig config = new UXConfig.Builder("YOUR_APP_KEY")
    .enableAutomaticScreenNameTagging(true)
    .enableReadableFragmentNames(true)                 // v3.10.0+
    .enableMultiSessionRecord(true)
    .enableCrashHandling(true)
    .enableIntegrationLogging(false)
    .allowSecureWindowCapture(false)
    .environment(Environment.RELEASE)
    .build();

UXCam.startWithConfiguration(config);
```

### Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `enableAutomaticScreenNameTagging` | `true` | Auto-tag screens based on Activity/Fragment names |
| `enableReadableFragmentNames` | `true` | Show `Activity/Fragment` instead of hex hashes in timeline (v3.10.0+) |
| `enableMultiSessionRecord` | `true` | Record multiple sessions per app launch |
| `enableCrashHandling` | `true` | Capture crash reports and link them to session replays |
| `enableIntegrationLogging` | `false` | Print verbose SDK logs to Logcat for debugging |
| `enableVerboseLogging` | `false` | Extra-detailed logging (use only when requested by support) |
| `allowSecureWindowCapture` | `false` | Record windows that use Android's `FLAG_SECURE` (for example, screens protected by app-shielding tools). Off: those screens record as black frames. On: they record like any other screen and your occlusion rules still apply, so mask sensitive views first. Android SDK 3.13.0+. See [Recording secure screens](#recording-secure-screens-flag_secure). |
| `environment` | — | Filter sessions by build type: `ALPHA`, `BETA`, or `RELEASE` |
| `occlusions` | `[]` | Pre-configured occlusion rules applied at SDK start |
| `enableExperimentalForceQuitVideoRecovery` | `false` | **Experimental**: attempt to recover video data after force quit |

## Recording secure screens (FLAG_SECURE)

Apps (or app-shielding tools such as Promon Shield) can mark a window with `FLAG_SECURE` to block screenshots and screen recording. By default UXCam respects this: while a secure window is on screen, the replay shows a black frame. Session data (screens, events, gestures) is still recorded.

From Android SDK 3.13.0 you can opt in to recording secure windows:

```kotlin
val config = UXConfig.Builder("YOUR_APP_KEY")
    .allowSecureWindowCapture(true)
    .build()
UXCam.startWithConfiguration(config)
```

When enabled, secure screens are recorded like any other screen. **Nothing on them is hidden unless you mask it**, so add occlusion for sensitive views (card numbers, OTPs, balances) before you turn this on, with `occludeSensitiveView`, screen-level blur rules, or dashboard rules in **App Settings → Video Recording Privacy**.

`honorFlagSecure()` is deprecated and has no effect; use `allowSecureWindowCapture` instead.

> ⚠️ **Deprecated Methods**
>
> The following initialization methods are deprecated since v3.4.0. Use `UXConfig.Builder` + `startWithConfiguration()` instead:
> - `startWithKey(String)` and all its overloads
> - `setAutomaticScreenNameTagging(boolean)`
> - `setImprovedScreenCaptureEnabled(boolean)` — improved capture is now always on
> - `enableMultiSessionRecording(boolean)` on old `UXConfig` — use builder
