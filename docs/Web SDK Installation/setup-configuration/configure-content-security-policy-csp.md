---
title: Configure Content Security Policy (CSP)
deprecated: false
hidden: false
metadata:
  robots: index
---
<Callout theme="info">
  **Update:&#x20;**&#x59;ou no longer need to add https\://\*.uxcam-storage.com to your CSP. If you already added it, you can keep it or remove it. Recording isn't affected either way.
</Callout>

If your website uses a Content Security Policy (CSP), you need to allow UXCam’s resources in your CSP configuration to ensure the Web SDK functions correctly. CSP blocks external resources unless explicitly allowed, which might prevent UXCam from recording sessions or loading its scripts.

## Why It’s Important

CSP ensures the security of your website by controlling which external resources are allowed. By adding UXCam to your CSP configuration, you enable the SDK to record user sessions without compromising your security settings.

## Required CSP Directives

To allow UXCam, add the following to your CSP configuration:

```javascript
content-security-policy: default-src https://*.uxcam.com wss://*.uxcam.com;
```

This directive allows:

* https\://\*.uxcam.com: To load UXCam's scripts and send session data to UXCam.
* wss\://\*.uxcam.com: To enable WebSocket connections used by the SDK.

**🚩Note:**<br />**I**f you’re using Flutter Web, you also need to add`  blob:  `to `worker-src.` If you have no worker-src, add it to `script-src`.

### If your CSP also uses script-src or connect-src

When these directives are set, browsers use them instead of default-src for scripts and connections. If UXCam isn't listed in them too, the SDK will be blocked. Add UXCam to each one you use:<br />

```javascript
script-src 'self' https://*.uxcam.com;
connect-src 'self' https://*.uxcam.com wss://*.uxcam.com;
```

**We recommend using wildcards.&#x20;**&#x55;XCam's subdomains can change, and wildcards keep recording working without you having to update your CSP.

***

<br />

## Can't use wildcards?

Add the hosts for your app's **region** to your existing directives. If you only use default-src, add all of them there.

**US**

```javascript
script-src  https://websdk-recording.uxcam.com;
connect-src https://websdk-recording.uxcam.com https://*.us.verifysession.uxcam.com wss://websdk.uxcam.com https://websdk.uxcam.com https://chunk-data-us-east-1.uxcam.com https://sp-api-alt.uxcam.com;
```

**EU**

```javascript
script-src  https://websdk-recording.uxcam.com;
connect-src https://websdk-recording.uxcam.com https://*.eu.verifysession.uxcam.com wss://websdk-eu.uxcam.com https://websdk-eu.uxcam.com https://chunk-data-eu-west-1.uxcam.com https://sp-api-alt-eu.uxcam.com;
```

`https://*.eu.verifysession.uxcam.com or/and https://*.us.verifysession.uxcam.com `is required even if you don't use wildcards elsewhere, because each app connects to its own verification host.

### Example CSP

If you already have a CSP, update it to include UXCam alongside your other allowed resources. Here’s an example:

```javascript
content-security-policy: default-src 'self' https://*.intercom.io https://*.uxcam.com wss://*.uxcam.com;
```

This example includes UXCam alongside other tools like Intercom.

<br />

***

<br />

# Firewalls, proxies and network allowlists

If your network filters traffic (Through a tool, corporate proxy, or a locked-down kiosk), allow UXCam there too, not only in your CSP.

Some of these tools read \*.uxcam.com as one level only, for example verify.uxcam.com, but not abc123.us.verifysession.uxcam.com. If yours works this way, either:

Allow uxcam.com subdomains at any depth, or add this entry based on your app's region:<br />

If US: `*.us.verifysession.uxcam.com`<br />If EU: \*`.eu.verifysession.uxcam.com`

Also allow the other hosts for your region listed here: [If you can't use wildcards. ](https://developer.uxcam.com/docs/configure-content-security-policy-csp#cant-use-wildcards)
