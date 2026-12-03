---
title: Configure Content Security Policy (CSP)
deprecated: false
hidden: false
metadata:
  robots: index
---
If your website has a Content Security Policy (CSP), add UXCam to it. Otherwise the browser blocks the Web SDK.

## What to add

| Directive | Add |
|---|---|
| `script-src` | `https://*.uxcam.com` |
| `connect-src` | `https://*.uxcam.com wss://*.uxcam.com` |
| `default-src` | `https://*.uxcam.com wss://*.uxcam.com`, if your policy has no `script-src` or no `connect-src` |
| `worker-src` | `blob:` (Flutter web apps only). If you have no `worker-src`, add it to `script-src`. |

Example:

```
Content-Security-Policy: default-src 'self'; script-src 'self' https://*.uxcam.com; connect-src 'self' https://*.uxcam.com wss://*.uxcam.com;
```

## New: the verify endpoint

When a session starts, the SDK now calls `https://verify.uxcam.com` (regional apps use their own host, such as `https://verify-eu.uxcam.com`). This call:

* Checks your app key and whether to record the session.
* Sends the SDK your recording settings from the dashboard, such as JavaScript error capture.
* Tells the SDK where to upload session data.

It sends only your app key, the SDK version and a random device ID.

If your CSP lists only `wss://websdk.uxcam.com` and `https://websdk-recording.uxcam.com`, the browser blocks this call. Sessions still record, but your dashboard settings are not applied. Add `https://*.uxcam.com` to `connect-src` to fix this.

## If you can't use wildcards

List every host below. Use `https://*.uxcam.com` if you can, because hosts can change.

| Host | Directive |
|---|---|
| `https://websdk-recording.uxcam.com` | `script-src`, `connect-src` |
| `https://verify.uxcam.com` (US), `https://verify-eu.uxcam.com` (EU) | `connect-src` |
| `wss://websdk.uxcam.com` (US), `wss://websdk-eu.uxcam.com` (EU) | `connect-src` |
| `https://chunk-data-us-east-1.uxcam.com` (US), `https://chunk-data-eu-west-1.uxcam.com` (EU) | `connect-src` |

## Check your setup

Open your site and the browser's developer console. If the CSP blocks UXCam, you see an error such as:

```
Connecting to 'https://verify.uxcam.com/v4/verify' violates the following Content Security Policy directive: "connect-src ..."
```
