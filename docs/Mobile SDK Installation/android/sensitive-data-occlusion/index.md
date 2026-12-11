---
title: Mask PII & Sensitive Content
excerpt: Protect your users’ privacy before the first session hits the dashboard.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: >-
    Excellent! You can record some test sessions and once you're finalised with
    occlusion, we can move onto custom events and user properties!
  pages:
    - type: basic
      slug: user-properties
      title: Users and Properties
---
## Why This Matters

Under GDPR / CCPA *you* are the data-controller.\
UXCam records screens so you can debug and improve UX—but **it should never receive raw Personally Identifiable Information (PII)** such as:

* passwords • access tokens
* credit-card or IBAN numbers
* government IDs • phone numbers • e-mail addresses
* faces or documents shown in an OCR/KYC flow

The SDK lets you **mask or blur** that content **on the device, before the video is encoded**, so nothing sensitive ever leaves the user’s phone.

<OcclusionDemo />

## Out of The Box Occlusions:

* Android `EditText` with `android:inputType="textPassword"` or\
  `InputType.TYPE_TEXT_VARIATION_PASSWORD` is auto-occluded.
* **Jetpack Compose** does **not** auto-occlude—use the KTX helper below.

***

## Identify What Needs To Be Hidden

Run the app once with full UXCam recording enabled, and go through all user flows in your app. Then answer:

| UI element                 | Typical examples                       | Best occlusion scope                      |
| -------------------------- | -------------------------------------- | ----------------------------------------- |
| Single *field* holding PII | password box, card number input        | **Sensitive`View`**                       |
| A *panel* with mixed info  | address block, invoice rows            | **Overlay / Blur** on specific *screens*  |
| A *full screen* of PII     | full checkout / ID-verification screen | **Global Overlay / Blur** for that screen |

> ℹ️ **Gesture capture**: Overlays and blurs can keep or hide touch dots. If the user might type a password, disable gesture capture too.

***

## Pick an SDK helper

| Helper class                       | Masks …                            | Keeps gestures? | When to choose                                                 |
| ---------------------------------- | ---------------------------------- | --------------- | -------------------------------------------------------------- |
| `UXCamAITextOcclusion`             | Any on-screen text                 | Optional        | You don’t know every field beforehand or the UI keeps changing |
| `UXCamOverlay`                     | Solid cover, red by default (custom colour from SDK v3.14.0) | Optional        | You must *fully* cover PII and don’t care about screen context |
| `UXCamBlur`                        | Adjustable Gaussian blur (1-25)    | Optional        | You need to see layout & movement, but not the actual data     |
| `UXCamOccludeAllTextFields`        | Every `EditText` on chosen screens | Always keeps    | Quick win if all PII sits in text fields                       |
| `UXCam.occludeSensitiveView(view)` | One specific `View`                | Inherits        | Granular—ideal for a single card-number box                    |

All helpers share two powerful parameters:

```java
screens(List<String> screenNames)     // limit to certain screens
excludeMentionedScreens(boolean)      // treat list as allow-list (false) or deny-list (true)
```

***

## Step-by-step examples

> Each snippet is self-contained—copy it into **`onCreate()`of your`Application`** or the target `Activity`.

<br />

### Apply AI Text Occlusion to all screens  *(SDK v3.7.2+)*

In order to use the AI Text Occlusion module, you need to add the dependency to your `build.gradle`:

```java
implementation "com.uxcam:uxcam-ai-text-occlusion:1.0.0"
```

Then use the new AI module:

```java
// In Application.onCreate()
UXCamAITextOcclusion aiOcclusion =
        new UXCamAITextOcclusion.Builder().build();

UXConfig cfg = new UXConfig.Builder(BuildConfig.UXCAM_KEY)
        .occlusions(Collections.singletonList(aiOcclusion))
        .build();

UXCam.startWithConfiguration(cfg);
```

> 🔍 **How it works**
>
> Detection happens **on-device** only; raw text never leaves the phone.

![](https://files.readme.io/ba6679bb52f557f5cbb443bca898e3c8074996811fc53b9d9edd79cde2fd9ca5-image.png)

<br />

### Hide one payment screen completely

```java
// 1) Build an overlay that hides touches too
UXCamOverlay payOverlay = new UXCamOverlay.Builder()
        .screens(Collections.singletonList("PaymentActivity"))
        .withoutGesture(true)
        .build();

// 2) Apply it
UXCam.applyOcclusion(payOverlay);
```

*Effect:* Every frame captured inside `PaymentActivity` is replaced by a red plate.\
Touches are suppressed, guarding against key-logging.

From SDK v3.14.0 you can choose the colour by adding `.color(Color.BLACK)` to the builder. The overlay is always opaque. On earlier versions it is always red.

![](https://files.readme.io/dad47be9ae16a42e3a3e5d6089fd48025936bf137d6dac8e2edd81c98553898e-image.png)

<br />

### Blur everything **except** Settings

```java
UXCamBlur globalBlur = new UXCamBlur.Builder()
        .excludeMentionedScreens(true)           // treat list below as “allow video”
        .screens(Collections.singletonList("SettingsActivity"))
        .blurRadius(12)                          // medium blur
        .build();

UXCam.applyOcclusion(globalBlur);
```

*Effect:* All screens are blurred, but `SettingsActivity` remains crystal-clear—ideal when only one screen is non-sensitive.

<Image align="center" src="https://files.readme.io/a2d653198751969c8510da63b73dcfd8042eeae68257197078d00e88f0a0b7f5-UXCam_Dashboard_May_24_2022.gif" />

### Occlude **all text fields** on Checkout + Login

```java
UXCamOccludeAllTextFields hideText = new UXCamOccludeAllTextFields.Builder()
        .screens(Arrays.asList("CheckoutActivity", "LoginActivity"))
        .build();

UXCam.applyOcclusion(hideText);
```

*Effect:* Every `EditText` (even future ones) on the listed screens is boxed—no extra code per field.

### Mask a single `EditText`

```java
EditText cardInput = findViewById(R.id.cardNumberInput);
UXCam.occludeSensitiveView(cardInput);
```

*Effect:* Only the card box is hidden; the rest of the screen is visible, so you can still diagnose flow problems.

To blur that view instead of covering it with a solid box (SDK v3.11.2+), or to change the box colour (SDK v3.12.1+), see [Blurred View Occlusion](https://developer.uxcam.com/docs/blurred-view-occlusion-android).

> 📘 Register the view on every screen that shows it (SDK v3.13.0+)
>
> A view passed to `occludeSensitiveView` is masked in the Activity where you registered it. If that Activity recreates the view (same ID and class), it stays masked. Call `occludeSensitiveView` wherever the view is created: in each Activity, Fragment and dialog that shows it.
>
> Before v3.13.0 the mask also carried over to views with the same ID in other Activities. If you relied on that, add the call in those Activities when you upgrade.

***

## Apply occlusions automatically at startup

Put multiple rules in one list and pass them to the *initial* configuration:

```java
UXConfig config = new UXConfig.Builder(BuildConfig.UXCAM_KEY)
        .occlusions(Arrays.asList(globalBlur, hideText, aiOcclusion))  // from examples above
        .build();

UXCam.startWithConfiguration(config);
```

***

## Jetpack Compose Quick-Start

For a more in depth breakdown of occlusion in Jetpack Compose, see here.

1. Add the Kotlin extensions:

   ```kotlin Kotlin
   implementation("com.uxcam:uxcam-ktx:1.+")
   ```

2. Hide a Composable:

   ```kotlin
   @Composable
   fun SecureField(password: String) {
       val view = LocalView.current

       TextField(
           value = password,
           onValueChange = { /*…*/ },
           modifier = Modifier.onGloballyPositioned { pos ->
               UXCamKt.occludeSensitiveComposable(
                   identifier = "pwdBox",
                   view = view,
                   coordinates = pos          // position on screen
               )
           }
       )
   }
   ```

*The identifier must be unique per screen;`isInDialog=true` if that composable sits inside a `Dialog`.*

***

## Dashboard-only Rules (No Code)

Prefer a zero-code workflow?\
Open **App Settings → Video Recording Privacy** on the UXCam Dashboard:

* **Blur / occlude all screens** in one click.
* Add **screen-specific rules** (e.g., blur Checkout, hide Login).
* Toggle **“Record gestures on blurred screens”** if needed.

![](https://files.readme.io/6b8810f-small-Staging_-_UXCam_Dashboard.png)

Dashboard rules override SDK calls in this order:

1. Screen-specific *overlay* (dashboard)
2. Screen-specific *blur* (dashboard)
3. Global overlay / blur (dashboard)
4. Screen-specific overlay / blur (SDK)
5. Global overlay / blur (SDK)

***

**Verify:** replay a test session to confirm every PII element is masked or blurred before pushing to production.