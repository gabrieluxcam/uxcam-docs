---
title: Tagging Screens
excerpt: Tag screens automatically or manually to unlock heatmaps and journey analytics in React Native
deprecated: false
hidden: false
metadata:
  title: 'Screen Tagging - UXCam React Native SDK'
  description: >-
    Configure screen tagging in React Native to unlock heat-maps, funnels
    and journey analytics.
  robots: index
next:
  description: 'Tag screens automatically or manually to unlock heatmaps and journey analytics in React Native'
---
Good screen names turn raw replays into **actionable heat-maps**, **screen analytics**, **conversion funnels** and **journey charts**. This guide walks you through choosing a tagging approach, implementing it, and verifying that every screen shows up with a meaningful duration.

## Automatic vs Manual Tagging

React Native renders every screen inside the same native container, so the native SDKs only see generic names such as `RNSScreen` or `MainActivity`. UXCam needs the screen names from your app.

| Tagging Method | React Native Support | Notes |
|----------------|----------------------|-------|
| **Native automatic tagging** (`enableAutomaticScreenNameTagging: true`) | ❌ Gives generic native names | Turn it off |
| **Automatic tagging from your navigation library** (`react-native-ux-cam` 6.1.0 and later) | ✅ React Navigation 7. 🟡 Beta: React Navigation 6, Expo Router, react-native-navigation (Wix) | Register your navigation once and each screen is tagged with its route name |
| **Manual Screen Tagging** (`RNUxcam.tagScreenName`) | ✅ Supported on every version | Works without a navigation library. A manual tag always wins over an automatic one |

```javascript
const configuration = {
  userAppKey: 'YOUR_API_KEY',
  enableAutomaticScreenNameTagging: false, // Native class-name tagging gives generic names in RN
  enableImprovedScreenCapture: true,
};
```

From `react-native-ux-cam` 6.1.0 you can register your navigation library once, and UXCam tags each screen with its route name. Screens that call `RNUxcam.tagScreenName(...)` keep their manual name. The setup is in the [package README](https://github.com/uxcam/react-native-ux-cam/blob/main/uxcam-react-wrapper/README.md#automatic-screen-tagging). The rest of this page covers manual tagging.

## Basic Screen Tagging

Tag screens using `RNUxcam.tagScreenName()`:

```javascript
import RNUxcam from 'react-native-ux-cam';

// ✅ Good screen names — descriptive and human-readable
RNUxcam.tagScreenName('Home Dashboard');
RNUxcam.tagScreenName('Product Details');
RNUxcam.tagScreenName('Checkout Payment');

// ❌ Avoid technical names
RNUxcam.tagScreenName('HomeComponent');
RNUxcam.tagScreenName('Screen1');
```

**Naming tips:**
- Use descriptive, human-readable names
- Keep names consistent across similar screens
- Consider how names appear in analytics dashboards

## Centralized Screen Tagging Hook

Create a reusable hook for consistent tagging across your app:

```javascript hooks/useScreenTracking.js
import { useFocusEffect } from '@react-navigation/native';
import RNUxcam from 'react-native-ux-cam';
import { useCallback } from 'react';

export const useScreenTracking = (screenName) => {
  useFocusEffect(
    useCallback(() => {
      if (screenName) {
        RNUxcam.tagScreenName(screenName);
      }
    }, [screenName])
  );
};

// Usage in any screen
function ProductScreen() {
  useScreenTracking('Product Details');
  return (/* Screen content */);
}
```

## Expo Router Integration

```javascript app/_layout.js
import { useSegments } from 'expo-router';
import { useEffect } from 'react';
import RNUxcam from 'react-native-ux-cam';

export default function RootLayout() {
  const segments = useSegments();

  useEffect(() => {
    if (segments.length > 0) {
      const screenName = segments
        .filter(s => !s.startsWith('('))
        .join(' - ') || 'Home';
      RNUxcam.tagScreenName(screenName);
    }
  }, [segments]);

  return (/* Layout content */);
}
```

## Verify Your Tags

1. In Debug, navigate through every tagged screen, then background the app.
2. Once the session uploads, confirm:
   - Each screen appears **exactly once** with duration **> 0 s**
   - No "Unknown" or class-name entries remain
   - Names match your analytics terminology
3. Fix any issues by removing duplicate calls or adding a missing tag handler.

A solid screen-naming strategy makes **PII masking** and **heat-map analysis** far easier later on.

***

## Troubleshooting Cheat-Sheet

| Issue | Quick Diagnosis | Solution |
|-------|----------------|----------|
| **0 s screens** | Duplicate tag same frame | Debounce manual call or check re-renders |
| **Screen missing** | Navigation path not handled | Add `useScreenTracking()` to the screen |
| **Generic names** (`RNSScreen`, `MainActivity`) | Native automatic tagging is on | Set `enableAutomaticScreenNameTagging: false` |
| **Rapid duplicates** | Tab switching < 300 ms | Add debounce to tag logic |

***

## Next Steps

<Cards columns={3}>
  <Card title="React Navigation & Wix" href="/docs/react-navigation-tagging-react-native" icon="fa-route">
    Full integration guides for React Navigation v6, tab navigators, and Wix/React Native Navigation.
  </Card>

  <Card title="WebView Tagging" href="/docs/tagging-webviews-react-native" icon="fa-globe">
    Tag screens inside WebViews using URL changes and JavaScript bridges.
  </Card>

  <Card title="Mask PII Data" href="/docs/sensitive-data-occlusion-react-native" icon="fa-eye-slash">
    Protect your users' privacy — mask or blur screens, views and fields.
  </Card>
</Cards>
