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

## Implementation by Platform

### Android

```kotlin
import com.uxcam.UXCam

// Single view
UXCam.occludeSensitiveView(sensitiveView)

// Remove occlusion
UXCam.unOccludeSensitiveView(sensitiveView)

// Entire screen
UXCam.occludeSensitiveScreen(true)

// With blur (SDK 3.11.2+)
UXCam.occludeSensitiveView(view, ViewOcclusionStyle.BLUR)

// Hide and ignore taps on it
UXCam.occludeSensitiveViewWithoutGesture(view)
```

**Jetpack Compose:**

Needs the `uxcam-ktx` artifact. See [Jetpack Compose Occlusion](/docs/jetpack-compose-occlussion-android).

```kotlin
import com.uxcam.UXCamKt

@Composable
fun PaymentScreen() {
    val view = LocalView.current
    CreditCardInput(
        modifier = Modifier.onGloballyPositioned { coords ->
            UXCamKt.occludeSensitiveComposable("card", view, coords)
        }
    )
}
```

### iOS

```swift
import UXCam

// Single view
UXCam.occludeSensitiveView(sensitiveView)

// With blur (SDK 3.12.0+)
UXCam.occludeSensitiveView(sensitiveView, style: UXViewOcclusionStyle.blur)

// Remove occlusion
UXCam.unOccludeSensitiveView(sensitiveView)

// All text fields
UXCam.occludeAllTextFields(true)
```

**SwiftUI:**

```swift
import UXCamSwiftUI

var body: some View {
    VStack {
        Text("Payment")
        CreditCardField()
            .uxcamOcclude()  // Modifier to occlude
    }
}
```

### React Native

```javascript
import RNUxcam from 'react-native-ux-cam';
import { UXCamOccludedView } from 'react-native-ux-cam';

// Using wrapper component
<UXCamOccludedView>
  <CreditCardInput />
</UXCamOccludedView>

// Screen-level
RNUxcam.occludeSensitiveScreen(true);

// View ref-based
const viewRef = useRef(null);
RNUxcam.occludeSensitiveView(viewRef);
```

### Flutter

```dart
import 'package:flutter_uxcam/flutter_uxcam.dart';

// Using wrapper widget
OccludeWrapper(
  child: CreditCardInput(),
)

// Screen-level
FlutterUxcam.occludeSensitiveScreen(true);
```

### Web

```html
<!-- By element -->
<div id="credit-card" data-uxc="mask">...</div>

<!-- Show part of a masked area again -->
<span data-uxc="unmask">...</span>
```

```javascript
// By CSS selector, in the snippet options
occlusion: { mask: ['.sensitive-data'], unmask: ['.menu'] }
```

See [Occlusion - Hide Sensitive Data](/docs/occlusion-hide-sensitive-data).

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

## Configuration at SDK Start

You can configure occlusion rules when starting the SDK:

### Android

```kotlin
val textFields = UXCamOccludeAllTextFields.Builder()
    .screens(listOf("Checkout", "Profile"))  // optional, all screens by default
    .build()

val config = UXConfig.Builder("YOUR_KEY")
    .occlusions(listOf(textFields))
    .build()

UXCam.startWithConfiguration(config)
```

### iOS

```swift
let config = UXCamConfiguration(appKey: "YOUR_KEY")
config.occlusion = UXCamOcclusion.occludeAllTextFields()
UXCam.start(with: config)
```

---

## WebView Occlusion

WebViews require special handling since they render web content:

### Android WebView

```kotlin
// Occlude entire WebView
UXCam.occludeSensitiveView(webView)

// Or inject CSS for selective hiding
webView.evaluateJavascript("""
    document.querySelectorAll('.sensitive').forEach(el => {
        el.style.filter = 'blur(10px)';
    });
""", null)
```

### iOS WKWebView

```swift
// Occlude entire WebView
UXCam.occludeSensitiveView(webView)

// CSS injection approach
let css = ".sensitive { filter: blur(10px); }"
let js = "var style = document.createElement('style'); style.innerHTML = '\(css)'; document.head.appendChild(style);"
webView.evaluateJavaScript(js)
```

---

## Testing Occlusion

Always verify occlusion works before production:

1. **Enable debug logging** to see occlusion events
2. **Record a test session** with sample data
3. **Review in dashboard** - check recordings for any visible sensitive data
4. **Test edge cases:**
   - Dynamically added views
   - Views that appear after navigation
   - Content loaded from network

### Debug Logging

```kotlin
// Android
val config = UXConfig.Builder("YOUR_KEY")
    .enableIntegrationLogging(true)
    .build()
```

```swift
// iOS
config.enableIntegrationLogging = true
```

Look for logs like:
```
UXCam: Occluded view: CreditCardInput
UXCam: Screen occlusion enabled for: PaymentScreen
```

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
