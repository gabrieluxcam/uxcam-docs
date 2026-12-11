---
title: Mask PII & Sensitive Content
excerpt: Hide sensitive data and PII from session recordings in your iOS app
deprecated: false
hidden: false
metadata:
  title: 'Sensitive Data Occlusion - UXCam iOS SDK'
  description: >-
    The document outlines how to handle sensitive data in iOS applications using
    UXCam's features to ensure privacy compliance, emphasizing the occlusion of
    Personally Identifiable Information (PII) like passwords and credit card
    numbers through various methods such as text, screen views, and entire
    screens, either via SDK code or directly from the UXCam dashboard. It also
    provides guidance on configuring occlusion settings, including overlay and
    blur options, to protect user data while maintaining the ability to record
    gestures if needed.
  robots: index
next:
  description: >-
    Excellent! You can record some test sessions and once you're finalised with
    occlusion, we can move onto custom events and user properties!
---
Good privacy practices are **non‑negotiable**—especially under GDPR, CCPA and Apple’s App Store policies. UXCam lets you decide **what never gets recorded** at three levels: text fields, views, or entire screens.

<OcclusionDemo />

> 📘 **UIKit vs SwiftUI** The APIs below come in  *both*  flavours: `UXCam` for UIKit and `UXCamSwiftUI` helpers built on `UXCamCore`.

***

# What’s hidden by default?

| Platform    | Occluded out of the box                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------ |
| **UIKit**   | `UITextField` and `UITextView` with `isSecureTextEntry`, or content type `password`, `creditCardNumber`, `newPassword`, `oneTimeCode` |
| **SwiftUI** | Any `TextField` or `SecureField` wrapped in `.uxcamOcclude()`                                          |

No code required—these never reach UXCam servers.

***

# Dashboard‑first rules (zero‑code)

1. **Settings → Video Recording Privacy** in your UXCam dashboard.
2. Choose **Record • Occlude • Blur** globally *or* per screen.
3. (Optional) **Blur radius** selector and **Record gestures** toggle.
4. Save → record a test session to verify.

<Image align="center" border={false} caption="Selecting the Blur option will also enable you to select the blur radius once applied." src="https://files.readme.io/0ab7d3d80f51c44741d7eeaa809c94228d1783c5f4e58a79583c430466674cc7-screenDash.png" />

> 🛠️ **Priority ladder**\
> Screen‑specific Dashboard rule → Global Dashboard rule → SDK overlay/blur → SDK text‑field occlusion.

<Image align="center" border={false} caption="You can add screen specific rules with different occlusion types" src="https://files.readme.io/18aa14ac96aa32728172235b5acb170702461517bbaca44a50e76eefc9075a6a-ruleDash.png" />

<Image align="center" border={false} caption="You can also choose to occlude all **text input** fields on one or multiple screens." src="https://files.readme.io/3a9d7654b24bb774443f0dd6f44b297f90c668016bc954e25f9d488e389baba3-textDash.png" />

***

<br />

# One‑liner occlusion APIs

### Overlay an entire screen

```swift
let yellow = UXCamOverlaySetting(color: .systemYellow)
UXCam.applyOcclusion(yellow) // UIKit
// SwiftUI: UXCamCore.applyOcclusion(yellow)
```

<Image align="center" border={false} caption="You'll see the desired screen completely hidden while your users navigate trough it." src="https://files.readme.io/a96f4d9bacac9f2662cea981b3f7f3e3c04ebfc58f76759a9b17772643b302cb-image.png" />

### Blur with custom radius

```swift
let blur = UXCamBlurSetting(radius: 6)
blur.hideGestures = false
UXCam.applyOcclusion(blur)
```

<Image align="center" border={false} caption="You'll see the chosen screens with a blur applied on top" src="https://files.readme.io/18a9a5d2c25698585101efd6c5e495151a3ad7649c8686872b62e0a84868b43b-UXCam_Dashboard_May_24_2022.gif" />

<Image align="center" border={false} caption="Blur radios strength examples" src="https://files.readme.io/7e030fe3e85402cffea6959bbfa70cf985b6cfd53ddb7ce61f0bd23cbef6d6bc-Blur_Results_Comparison_-_Sensitive_Data_Occlusion.png" />

<br />

### Hide *all* text inputs

```swift
UXCam.applyOcclusion(UXCamOccludeAllTextFields())
```

### Hide a single sensitive view

```swift
passwordField.uxcamOcclude()                 // SwiftUI
UXCam.occludeSensitiveView(cardNumberView)   // UIKit
```

### Blur or recolour an occluded view *(iOS SDK 3.12.0+)*

By default an occluded view is covered with a solid red box. From iOS SDK 3.12.0 you can pass a `UXViewOcclusionStyle` to blur the view's own pixels instead, or to change the box colour:

```swift
UXCam.occludeSensitiveView(cardPreview, style: .blur)                    // blur, radius 25 pt
UXCam.occludeSensitiveView(cardPreview, style: .blur(radius: 40))        // stronger blur
UXCam.occludeSensitiveView(avatarView, style: .overlay(color: .black))   // solid box in another colour
UXCam.occludeSensitiveViewWithoutGesture(pinField, style: .blur)         // blur and ignore gestures on it
```

To change the default look for the whole session, set it on the configuration before starting:

```swift
let config = UXCamConfiguration(appKey: key)
config.sensitiveViewOcclusionStyle = .blur
UXCam.start(with: config)
```

| Style | Rendering |
| --- | --- |
| `.overlay` | Solid red box. This is the default |
| `.overlay(color:)` | Solid box in the given colour. A translucent colour is drawn opaque, so the view stays hidden |
| `.blur` | The view's own pixels, blurred with a radius of 25 pt |
| `.blur(radius:)` | Blur with the given radius in points. A radius below 10 is raised to 10, so text stays unreadable |

`sensitiveViewOcclusionStyle` applies to views passed to `occludeSensitiveView` and `occludeSensitiveViewWithoutGesture` and to text fields UXCam occludes itself. A call that passes its own `style` uses that one. Full-screen `UXCamOverlaySetting` and `UXCamBlurSetting` are not affected.

### Remove occlusion

```swift
UXCam.removeOcclusion()            // every mask added with applyOcclusion
UXCam.removeOcclusion(of: .blur)   // every blur added with applyOcclusion
```

Both calls remove masks that were added with `applyOcclusion` while the app is running, on all screens. You can't remove one overlay or blur and keep another of the same type. Masks set in the start configuration are not affected.

***

# Apply at config time (recommended)

```swift
let blur = UXCamBlurSetting(radius: 5)
let occlusion = UXCamOcclusion()
occlusion.apply(blur, screens: ["CheckoutViewController"]) // or SwiftUI tag

let config = UXCamConfiguration(appKey: key)
config.occlusion = occlusion
UXCam.start(with: config)
```

This keeps all rules **in one place** and avoids race conditions.

***

# Sample SwiftUI snippet

```swift
init() {
  UXCamCore.optIntoVideoRecordings()
  let cfg = Configuration(appKey: key)
  cfg.enableAutomaticScreenNameTagging = true
  UXCamSwiftUI.start(with: cfg)
}

var body: some View {
  SecureField("Password", text: $pwd)
     .uxcamOcclude(blockGestures: true) // hide & block gestures
}
```

***

# Verification checklist

1. Record a debug session through sensitive flows.
2. Play it back, passwords & cards must be *red‑boxed or blurred*.
3. Use the “Record gestures” toggle if taps should *not* be shown.

***

# Troubleshooting

| Issue                                    | Cause                               | Fix                                    |
| ---------------------------------------- | ----------------------------------- | -------------------------------------- |
| Overlay shows but gestures still visible | `hideGestures` set to `false` (default is `true`) | Set `hideGestures = true` |
| Blur only on some devices                | `radius` too low on @3x screens     | Use ≥ 5 or switch to overlay           |
| Text inputs still visible                | Custom `UITextField` subclass       | Call `uxcamOcclude()` manually         |
| WebView leaks card numbers               | Bridge not injected                 | See *Sensitive Data in WebViews* guide |

***