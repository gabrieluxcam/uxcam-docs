---
title: Setting User Properties
deprecated: false
hidden: false
metadata:
  robots: index
---
To personalise analytics and enable richer user insights, the SDK allows you to set a user’s identity and assign custom properties. These methods help track user behaviour more meaningfully by associating events with specific users and attributes.

### Setting User Identity

**uxc.setUserIdentity(userId)**

Sets the user identity.

* userId (string): The unique identifier for the user.

```javascript
uxc.setUserIdentity("user_12345");
```

### Setting a Single User Property

**uxc.setUserProperty(key, value)**

Sets a single user property.

* key (string): The property name.
* value (any JSON valid value): The property value.

```javascript
uxc.setUserProperty("age", 30);
```

### Setting Multiple User Properties

**uxc.setUserProperties(properties)**

Sets multiple user properties.

* properties (object): A JSON object where each key-value pair represents a user property.

```javascript
uxc.setUserProperties({ name: "John", age: 30 });
```

### How long values are kept

The user identity and user properties are saved in the browser and added to every later session, including after a page reload. They are kept per origin, so `www.example.com` and `shop.example.com` don't share them.

Clear them when a user logs out. End the session first, so it stays linked to that user:

```javascript
uxc.stopSession();
uxc.setUserIdentity('');            // clear the identity
uxc.setUserProperty('plan', null);  // remove a property
uxc.startNewSession();
```

* Use at most 20 user properties, including the identity.
* `uxc.optOutOverall()` deletes the saved values. See [Control Recording](/docs/control-recording-web).
