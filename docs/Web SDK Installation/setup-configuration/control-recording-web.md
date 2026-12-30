---
title: Control Recording
excerpt: Start, pause, resume and opt out of recording, and check the session status
deprecated: false
hidden: false
metadata:
  robots: index
---
| Call | What it does |
| :--- | :--- |
| `uxc.startNewSession()` | Starts a new session |
| `uxc.stopSession()` | Ends the session and uploads it. See [Ending or Aborting a Session](/docs/abort-session) |
| `uxc.pauseScreenRecording()` | Hides the screen, keeps the session running |
| `uxc.resumeScreenRecording()` | Records the screen again |
| `uxc.optOutOverall()` | Stops recording this visitor, also on later visits |
| `uxc.optInOverall()` | Allows recording again |
| `uxc.optInOverallStatus()` | `false` if the visitor opted out, otherwise `true` |
| `uxc.sessionStatus()` | Tells you what the SDK is doing now |

## Update your snippet

Replace the UXCam snippet on your site with this one. It adds the recording controls, so you can call them at any time, even while the SDK is still loading.

Keep your own app key and settings in the last line.

```html
<script type="text/javascript" defer="">
(function(appKey, opts) {
    window.uxc = {
        __t: [],
        __ak: appKey,
        __o: opts,
        event: function(n, p) {
            this.__t.push(['event', n, p]);
        },
        setUserIdentity: function(i) {
            this.__t.push(['setUserIdentity', i]);
        },
        setUserProperty: function(k, v) {
            this.__t.push(['setUserProperty', k, v]);
        },
        setUserProperties: function(p) {
            this.__t.push(['setUserProperties', p]);
        },

        // Recording controls
        startNewSession: function() { this.__t.push(['startNewSession']); },
        stopSession: function() { this.__t.push(['stopSession']); },
        pauseScreenRecording: function() { this.__t.push(['pauseScreenRecording']); },
        resumeScreenRecording: function() { this.__t.push(['resumeScreenRecording']); },
        optOutOverall: function() { this.__t.push(['optOutOverall']); },
        optInOverall: function() { this.__t.push(['optInOverall']); },
        sessionStatus: function() { return 'not_recording'; },
    };
    var head = document.getElementsByTagName('head')[0];
    var script = document.createElement('script');
    script.type = 'text/javascript';
    script.src = '//websdk-recording.uxcam.com/index.js';
    script.async = true;
    script.defer = true;
    script.id = 'uxcam-web-sdk';
    script.crossOrigin = 'anonymous';
    head.appendChild(script);
})('Your_App_Key', {});
</script>
```

## Start a new session

```javascript
uxc.startNewSession();
```

* If a session is recording, it is ended and uploaded first.
* It also works after `uxc.stopSession()` or `uxc.abort()`, with no page reload.
* The user identity and user properties carry over.

If a different person uses the device next, clear the old values between the two sessions:

```javascript
uxc.stopSession();
uxc.setUserIdentity('');            // clear the identity
uxc.setUserProperty('plan', null);  // remove a property
uxc.startNewSession();
```

## Pause and resume

```javascript
uxc.pauseScreenRecording();   // sensitive content opens
uxc.resumeScreenRecording();  // sensitive content closes
```

* While paused, the screen, clicks, scrolls and typing are not recorded.
* Custom events, user properties, URL changes, JavaScript errors and network calls are still recorded.
* A pause lasts until you resume or the session ends, including across page reloads.

## Opt out and opt in

```javascript
// Connect these to your consent banner
function onReject() { uxc.optOutOverall(); }
function onAccept() { uxc.optInOverall(); }
```

* Visitors are opted in by default.
* `uxc.optInOverallStatus()` tells you the current choice. Call it after the SDK has loaded.
* Opting out stops recording at once. Data uploaded before the call may still appear in your dashboard.
* Opting in starts a new session right away if the visitor had opted out.
* The choice is saved in the browser for the current origin. `www.example.com` and `shop.example.com` each need their own call.

To record nothing until the visitor agrees, opt out right after the snippet:

```javascript
// hasConsent() is your own function
if (!hasConsent()) uxc.optOutOverall();
```

## Session status

`uxc.sessionStatus()` tells you what the SDK is doing right now. It returns one of five values:

| Status | Meaning | To record again |
| :--- | :--- | :--- |
| `recording` | A session is running and the screen is recorded | - |
| `paused` | The session is running, but the screen is not recorded | `uxc.resumeScreenRecording()` |
| `not_recording` | No session is recording: it is still starting, ended after inactivity, was aborted, or could not start or upload | Starts by itself after loading, or on the next interaction after inactivity. After `uxc.abort()`, call `uxc.startNewSession()` |
| `stopped` | `uxc.stopSession()` was called on this page | `uxc.startNewSession()` or reload the page |
| `opted_out` | The visitor opted out, also on later visits | `uxc.optInOverall()` |

If more than one applies, you get the first match: `opted_out`, `stopped`, `not_recording`, `paused`, `recording`.

### Check it once

```javascript
if (uxc.sessionStatus() === 'recording') {
  // a session is being recorded
}
```

### Listen for changes

```javascript
window.addEventListener('uxc:sessionstatus', function(e) {
  console.log(e.detail.previous, '→', e.detail.status);
  // not_recording → recording
});
```

* The event also fires for changes your code didn't make, such as a session ending after inactivity or an opt-out in another tab.
* Add the listener before the snippet so you don't miss the first change.
