---
title: Understanding Occlusion
excerpt: How to protect sensitive data in session recordings
deprecated: false
hidden: false
metadata:
  title: 'Understanding Occlusion - UXCam'
  description: 'Learn the different strategies for hiding sensitive data in UXCam recordings'
  robots: index
next:
  description: ''
---

# Understanding Occlusion

Occlusion is the process of hiding sensitive data in session recordings. UXCam provides multiple occlusion strategies to protect user privacy while maintaining analytical value.

<OcclusionDemo />

---

## Occlusion Strategies

### 1. View-Level Occlusion

Hide specific UI elements in recordings.

```
┌─────────────────────────┐      ┌─────────────────────────┐
│  Name: John Doe         │  →   │  Name: John Doe         │
│  Card: 4111-1111-1111   │      │  Card: █████████████    │
│  [Submit]               │      │  [Submit]               │
└─────────────────────────┘      └─────────────────────────┘
       Original                        Occluded
```

**Use for:**
- Credit card fields
- Personal ID numbers
- Medical information
- Any specific sensitive input

### 2. Screen-Level Occlusion

Hide everything on specific screens.

```
┌─────────────────────────┐      ┌─────────────────────────┐
│  Account Settings       │  →   │                         │
│  SSN: 123-45-6789      │      │   Screen Occluded       │
│  Bank: Chase ****4321   │      │                         │
│  [Save]                 │      │                         │
└─────────────────────────┘      └─────────────────────────┘
       Original                        Occluded
```

**Use for:**
- Payment screens
- Settings with sensitive data
- Profile pages with PII

### 3. Blur Occlusion

Blur rather than completely hide content. Preserves layout visibility.

```
┌─────────────────────────┐      ┌─────────────────────────┐
│  Name: John Doe         │  →   │  Name: ░░░░░░░░░        │
│  Email: john@email.com  │      │  Email: ░░░░░░░░░░░░░   │
│  [Edit Profile]         │      │  [Edit Profile]         │
└─────────────────────────┘      └─────────────────────────┘
       Original                        Blurred
```

**Use for:**
- Data that needs layout visibility
- Less sensitive but still private content
- A/B testing different occlusion approaches

### 4. Overlay Occlusion

Place a colored rectangle over sensitive areas.

```
┌─────────────────────────┐      ┌─────────────────────────┐
│  Chat with Support      │  →   │  Chat with Support      │
│  ┌───────────────────┐  │      │  ┌███████████████████┐  │
│  │ Here's my address │  │      │  │                   │  │
│  │ 123 Main St...    │  │      │  │                   │  │
│  └───────────────────┘  │      │  └███████████████████┘  │
└─────────────────────────┘      └─────────────────────────┘
       Original                      Overlay Applied
```

**Use for:**
- Chat/messaging content
- User-generated content areas
- Dynamic content regions

---

## Set It Up

The code for each platform lives on that platform's page, so there is one place to keep it correct. Each guide covers hiding single views, hiding or blurring screens, and setting rules when the SDK starts.

| Platform | Guide |
|----------|-------|
| Android (Views) | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion) |
| Android (Jetpack Compose) | [Jetpack Compose Occlusion](/docs/jetpack-compose-occlussion-android) |
| iOS (UIKit and SwiftUI) | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-ios) |
| React Native | [Mask PII & Sensitive Content](/docs/sensitive-data-occlusion-react-native) |
| Flutter | [Mask Sensitive Data in Flutter Apps](/docs/sensitive-data-occlusion-flutter) |
| Kotlin Multiplatform | [Sensitive Data Occlusion](/docs/kotlin-multiplatform#sensitive-data-occlusion) |
| Cordova | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-cordova) |
| Xamarin / .NET MAUI | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-in-xamarin-maui-apps) |
| NativeScript | [Sensitive Data Occlusion](/docs/sensitive-data-occlusion-nativescript) |
| Web | [Occlusion - Hide Sensitive Data](/docs/occlusion-hide-sensitive-data) |

To compare what each mobile SDK supports, see [Sensitive Data Occlusion and Screen Blurring](/docs/screen-blurring).

---

## Automatic Occlusion

UXCam automatically occludes common sensitive fields:

| Field Type | Auto-Occluded |
|------------|---------------|
| Password inputs | Yes |
| Credit card fields | Only when marked as card fields ([details](/docs/privacy-and-compliance)) |
| SSN/Tax ID fields | **No** - manual required |
| Generic text inputs | **No** - manual required |
| Labels/text views | **No** - manual required |

<GitHubCallout type="warning">Don't rely solely on automatic occlusion. Always test your app's recordings to verify sensitive data is properly hidden.</GitHubCallout>

---

## WebView Occlusion

WebViews render web content, so they need their own setup:

| Platform | Guide |
|----------|-------|
| Android | [Occlude PII Data within WebViews](/docs/occlude-pii-data-within-webviews-android) |
| iOS | [Occlude PII Data within WebViews](/docs/occlude-pii-data-within-webviews-1-ios) |
| React Native | [Occlude PII Data within WebViews](/docs/occlude-pii-data-within-webviews-2-react-native) |
| Other platforms | [Sensitive Views Inside WebViews](/docs/sensitive-views-inside-webviews) |

---

## Testing Occlusion

Always verify occlusion works before production:

1. **Enable integration logging** while you test
2. **Record a test session** with sample data
3. **Review in dashboard** - check recordings for any visible sensitive data
4. **Test edge cases:**
   - Dynamically added views
   - Views that appear after navigation
   - Content loaded from network

### Integration Logging

To see what the SDK does while you test, turn on integration logging: [Android](/docs/integration-logging-guide-for-developers-copy-android), [iOS](/docs/integration-logging-guide-for-developers-copy-1-ios), [React Native](/docs/integration-logging-react-native).

---

## Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Data still visible | Occlusion applied too late | Apply occlusion in `viewDidLoad`/`onCreate` |
| Wrong element occluded | Incorrect view reference | Verify view hierarchy |
| Occlusion not working in WebView | Web content not accessible | Use CSS injection or occlude entire WebView |
| Dynamic content not occluded | View added after occlusion call | Re-apply occlusion or use parent container |

---

## Further Reading

- [Privacy and Compliance](/docs/privacy-and-compliance) - GDPR/CCPA requirements
- [Sensitive Data Occlusion - Android](/docs/sensitive-data-occlusion) - Platform-specific guide
- [Sensitive Data Occlusion - iOS](/docs/sensitive-data-occlusion-ios) - Platform-specific guide
- [Mask PII & Sensitive Content - React Native](/docs/sensitive-data-occlusion-react-native) - Platform-specific guide
- [Mask Sensitive Data - Flutter](/docs/sensitive-data-occlusion-flutter) - Platform-specific guide
