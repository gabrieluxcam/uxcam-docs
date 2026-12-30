---
title: Ending or Aborting a Session
deprecated: false
hidden: false
metadata:
  robots: index
---
Two calls control the current session:

* `uxc.stopSession()` **ends** the session and uploads it. Recording stays off until the next page load or [`uxc.startNewSession()`](/docs/control-recording-web).
* `uxc.abort()` **discards** the session: it is not uploaded and recording stays off until the next page load or `uxc.startNewSession()`.

### Ending the Current Session

**uxc.stopSession()**

Ends the current session and uploads it. Nothing more is recorded until the page reloads or you call `uxc.startNewSession()`. Use it when one browser tab serves many people one after another, such as a kiosk or a shared device: call it when one person finishes (for example after payment, when the screen returns to the start) and then reload the page, so each person gets their own session. The method takes no parameters.

```javascript
// Example: kiosk, one session per customer

// after the snippet: these stay the same for every customer
uxc.setUserProperties({ store: 'STORE_ID', kiosk: 'KIOSK_ID' });

function onOrderFinished() {
  uxc.stopSession();
  // user values carry over: clear this customer's before the next one starts
  uxc.setUserIdentity('');
  // leave a moment for the upload, then reload: the page load starts the next session
  setTimeout(function () {
    window.location.reload();
  }, 1500);
}
```

What to expect:

* The session is uploaded and appears in your dashboard like any other.
* Recording does not restart on its own. After `uxc.stopSession()`, further interactions and events within the same page load are not recorded.
* The next full page load starts a new session. Single-page apps navigate without a page load, so reload the page yourself, as in the example, or call `uxc.startNewSession()`.
* The user identity and user properties carry over to the new session. When the next person is someone else, clear the identity with `uxc.setUserIdentity('')` and remove personal properties with `uxc.setUserProperty('name', null)`. Do this after `uxc.stopSession()`, so the finished session keeps its values.
* All sessions in the same browser keep the same anonymous user unless you call `uxc.setUserIdentity` with a different ID.
* Without `uxc.stopSession()`, a page reload does **not** start a new session; the session continues across reloads. Call `uxc.stopSession()` before the reload when you need a clean break.
* If you might call it before the SDK has loaded, add `stopSession: function() { this.__t.push(['stopSession']); },` to the `window.uxc` object in the snippet. If the call is made before the SDK has loaded, no session starts until the page reloads.

To stop recording the current session and prevent it from being uploaded, call `uxc.abort()`. Use it when a user withdraws consent, for internal or test traffic, or on pages you never want recorded.

### Aborting the Current Session

**uxc.abort()**

Stops recording and closes the connection. The session is not uploaded, does not appear in your UXCam dashboard, and does not count towards your session quota. The method takes no parameters.

```javascript
uxc.abort();

//Example: don't record internal pages
// (wait for 'load' so the SDK is ready)
window.addEventListener('load', () => {
  if (window.location.pathname.startsWith('/admin')) {
    uxc.abort();
  }
});
```

### What to expect

* Recording does not restart on its own. After `uxc.abort()`, further clicks, scrolls or navigation within the same page load are not recorded.
* The next full page load (a refresh, or opening the site again) starts a new session as usual. If a user should stay unrecorded, call `uxc.abort()` again on each page load.
* Single-page apps navigate without a page load, so the abort lasts until the user reloads or you call `uxc.startNewSession()`.

<GitHubCallout type="tip">Call `uxc.abort()` as early as possible, ideally before the user interacts with the page, so that nothing has been sent yet.</GitHubCallout>
