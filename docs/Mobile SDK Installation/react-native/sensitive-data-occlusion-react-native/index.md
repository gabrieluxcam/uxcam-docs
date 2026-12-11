---
title: Mask PII & Sensitive Content
excerpt: Hide sensitive data and PII from session recordings in your React Native app
deprecated: false
hidden: false
metadata:
  title: 'Sensitive Data Occlusion - UXCam React Native SDK'
  description: >-
    How to mask sensitive data in React Native apps with UXCam: hide single
    views, hide all text inputs, cover or blur whole screens from code or from
    the dashboard, and what each option supports on iOS and Android.
  robots: index
next:
  description: 'Hide sensitive data and PII from session recordings in your React Native app'
---
UXCam draws masks (occlusions) on the device, before a session is uploaded, so masked content is never sent to UXCam servers. Password inputs (`secureTextEntry`) are masked by default. Mask everything else that is sensitive yourself, then check the result in a replay.

> 📘 Code and support table checked against react-native-ux-cam 6.0.27 (Android SDK 3.12.1, iOS SDK 3.12.0) on 10 Dec 2026.

<OcclusionDemo />

## What you can mask

Not every option behaves the same on iOS and Android. This table is the reference; the sections below show the code.

| Option | iOS | Android | Notes |
|--------|:---:|:-------:|-------|
| Hide one view with `UXCamOccludedView` | ✅ | ✅ | From 6.0.22. Always a solid red box: the React Native API has no blur or colour option per view. |
| Hide one view with `occludeSensitiveView` | ✅ | ✅ | |
| Hide all text inputs with `occludeAllTextFields` | ✅ | ✅ | |
| Hide all text inputs on some `screens` only | ✅ | ❌ | Android hides text inputs on every screen (6.0.27 and earlier). |
| Cover a screen with an overlay | ✅ | ✅ | |
| Overlay `color` | 🟡 | ❌ | Android is always red. On iOS a colour channel is applied only when it is `ff`; any other value counts as `00` (6.0.27 and earlier). |
| Blur a screen | ✅ | ✅ | `blurRadius` defaults to 10. |
| `screens` and `excludeMentionedScreens`, set at start | ✅ | ✅ | |
| `screens` and `excludeMentionedScreens`, set with `applyOcclusion` | ❌ | ✅ | iOS ignores both and masks every screen (6.0.27 and earlier). |
| `hideGestures` on an overlay or blur | ✅ | ✅ | Defaults to `true`: gestures on the masked screen are not recorded. |

## Hide a single view

Wrap the content in `UXCamOccludedView` (react-native-ux-cam 6.0.22 and later). It is covered with a solid red box in the recording, and the rest of the screen stays visible.

```jsx
import { UXCamOccludedView } from 'react-native-ux-cam';

<UXCamOccludedView>
  <Text>4111 1111 1111 1111</Text>
</UXCamOccludedView>
```

Add the `hideGestures` prop to also stop recording gestures that start on the view.

You can also mask an existing view through its ref:

```jsx
import RNUxcam from 'react-native-ux-cam';

<TextInput
  placeholder="Card number"
  ref={(view) => RNUxcam.occludeSensitiveView(view)}
/>
```

| Method | What it does |
|--------|--------------|
| `RNUxcam.occludeSensitiveView(view)` | Masks the view. Gestures on it are still recorded. |
| `RNUxcam.occludeSensitiveViewWithoutGesture(view)` | Masks the view and does not record gestures that start on it. |
| `RNUxcam.unOccludeSensitiveView(view)` | Removes the mask. |

For refs in function and class components, lists and modals, see [View Level Occlusion](/docs/view-level-occlusion-react-native).

## Hide all text inputs

```javascript
import RNUxcam from 'react-native-ux-cam';

RNUxcam.occludeAllTextFields(true);   // hide every text input
RNUxcam.occludeAllTextFields(false);  // stop hiding them
```

On Android, inputs that were already hidden can stay hidden after you turn it off (react-native-ux-cam 6.0.27 and earlier).

## Hide or blur whole screens

### Set the rules at start (recommended)

Pass the masks in the start configuration. This is the only way that honours `screens` on both iOS and Android.

```javascript
import RNUxcam, { OcclusionType } from 'react-native-ux-cam';

const configuration = {
  userAppKey: 'YOUR_APP_KEY',
  occlusions: [
    {
      type: OcclusionType.Overlay,
      screens: ['Payment Details'],
    },
    {
      type: OcclusionType.Blur,
      blurRadius: 10,
      screens: ['Home', 'Settings'],
      excludeMentionedScreens: true, // blur every screen except these two
    },
    {
      type: OcclusionType.OccludeAllTextFields,
      screens: ['Customer Support Chat'], // iOS only; Android hides text inputs on every screen
    },
  ],
};

RNUxcam.startWithConfiguration(configuration);
```

| Option | Applies to | Default | What it does |
|--------|------------|---------|--------------|
| `screens` | Overlay, blur; all text inputs on iOS | all screens | Screen names the mask applies to. Use the names you tag your screens with. |
| `excludeMentionedScreens` | Overlay, blur; all text inputs on iOS | `false` | When `true`, the mask applies to every screen except `screens`. |
| `hideGestures` | Overlay, blur | `true` | When `true`, gestures on the masked screen are not recorded. |
| `color` | Overlay | red | A number such as `0x000000`. See the table above for the limits. |
| `blurRadius` | Blur | 10 | Higher values blur more. |

### Change a mask while the app is running

```javascript
import RNUxcam, { OcclusionType } from 'react-native-ux-cam';

const overlay = { type: OcclusionType.Overlay };

RNUxcam.applyOcclusion(overlay);   // start masking
RNUxcam.removeOcclusion(overlay);  // stop masking
```

> 🚧 On iOS, with react-native-ux-cam 6.0.27 and earlier
>
> * `screens` and `excludeMentionedScreens` are ignored here. The mask covers every screen until you remove it. To mask only some screens, set the rule at start.
> * `removeOcclusion` removes every mask of that type that was added with `applyOcclusion` (all overlays, or all blurs), not only the one you pass. Masks set at start are not affected.

### Turn hiding on and off from your code

When you can't name the screen in a rule, turn hiding on when the user enters the sensitive screen and off when they leave it. While it is on, the recording is hidden on every screen, so remember to turn it off.

```javascript
RNUxcam.occludeSensitiveScreen(true);   // hide until turned off
RNUxcam.occludeSensitiveScreen(false);  // show again
```

Gestures are not recorded while the screen is hidden. To keep recording them, pass `false` as the second argument: `RNUxcam.occludeSensitiveScreen(true, false)`.

## Rules from the dashboard, without code

Screen-level rules can also be set in your app's settings in the UXCam dashboard, under **Video Recording Privacy**: record, cover or blur all screens, or specific ones.

* Dashboard rules take priority over rules set in code. Among code rules, one set with `applyOcclusion` takes priority over one set at start.
* Hiding a single view always needs code.

## Sensitive data inside WebViews

WebViews need their own setup. See [Occlude PII Data within WebViews](/docs/occlude-pii-data-within-webviews-2-react-native).

## Check your masks

Record a test session on each platform and watch the replay before you release. Confirm that every masked field is unreadable on the screens where it appears. If a mask is missing:

* Check that the names in `screens` match your tagged screen names exactly.
* If a custom component wraps a `TextInput`, wrap it in `UXCamOccludedView`.
* Compare what you set with the support table above. Some options work on one platform only.

## Next Steps

<Cards columns={3}>
  <Card title="View-Level Occlusion" href="/docs/view-level-occlusion-react-native" icon="fa-eye-slash">
    Hide specific components — forms, inputs, and dynamically created views.
  </Card>

  <Card title="WebView Occlusion" href="/docs/occlude-pii-data-within-webviews-2-react-native" icon="fa-globe">
    Protect sensitive content inside WebViews using HTML classes, CSS injection, or full occlusion.
  </Card>

  <Card title="Send Events" href="/docs/events-react-native" icon="fa-bolt">
    Capture business-critical user actions while maintaining privacy compliance.
  </Card>
</Cards>
