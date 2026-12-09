---
title: User Consent
deprecated: false
hidden: true
metadata:
  robots: index
---
Use `hasConsented` on the user context when a user has not agreed to share data with Wingify. For that user, the Wingify FM Node.js SDK skips feature-flag decisions and does not send user events.

The value defaults to `true`, so existing integrations behave as they do today. Your app owns the consent choice (usually from your CMP) and passes it every time it builds a user context. The SDK does not store it.

Available in Wingify FM Node.js SDK 1.85.0 and later. On older releases the field is ignored.

## Usage

Initialize the SDK, then pass the current consent state on `userContext` for flag evaluation, metrics, and attributes. The same context object is reused across APIs.

```javascript
const { init } = require('wingify-fme-node-sdk');

const wingifyClient = await init({
  accountId: '123456',
  sdkKey: '32-alpha-numeric-sdk-key',
});

// Read this from your consent manager. true = the user has agreed.
const hasConsented = false;

const userContext = {
  id: 'unique_user_id',
  customVariables: { age: 25, location: 'US' },
  hasConsented,
};

// Returns a flag object which can be used to get the flag's status or variable(s).
const flag = await wingifyClient.getFlag('feature_key', userContext);

const isFlagEnabled = flag.isEnabled();
const variable = flag.getVariable('variable_key', 'default-value');

// When hasConsented is false, isFlagEnabled is false and variable is "default-value".
// Show your product default in that case.

// Evaluate specific flags. Pass null to evaluate every feature in settings.
const flags = await wingifyClient.getFlags(['feature_key'], userContext);

// Track a metric conversion for the specified event name.
wingifyClient.trackEvent('eventName', userContext);

// Send a user attribute to Wingify.
wingifyClient.setAttribute({ userType: 'paid' }, userContext);

// Associate an alias. Pass the context object so hasConsented is included.
wingifyClient.setAlias(userContext, 'alias-id');
```

You can also pass `hasConsented` on a single call when that evaluation needs its own context:

```javascript
const flag = await wingifyClient.getFlag('feature_key', {
  id: 'unique_user_id',
  hasConsented: false,
});
```

When the user changes their choice, build a new context and use it for later calls. The SDK reads consent from the context you pass. It does not keep the previous value.

```javascript
const updatedContext = {
  ...userContext,
  hasConsented: true,
};

const flagAfterConsent = await wingifyClient.getFlag('feature_key', updatedContext);
const isFlagEnabled = flagAfterConsent.isEnabled();
```

## What the SDK does

When `hasConsented` is `false` for the context you pass:

- `getFlag` returns the feature as disabled. `getVariable` returns the default value you pass. No flag decision is made, and no impression is sent.
- `getFlags` returns each requested feature as disabled. Pass `null` to receive every feature in settings as disabled. No flag decision is made, and no impression is sent.
- `trackEvent` does not send the event. The call resolves to `{ eventName: false }`.
- `setAttribute` does not send attributes. This applies to both `setAttribute(attributeMap, userContext)` and `setAttribute(attributeKey, attributeValue, userContext)`.
- `setAlias` does not set an alias when you pass a context object, and the call returns `false`. `setAlias(userId, aliasId)` has no context, so pass the context form when consent can be denied.

A denied call does more than skip the network request. The Node.js SDK has no built-in store. If you persist decisions with the `storage` option, implement `removeStoredDecisionData(featureKey, userId)` on that connector. When the context includes `id`, the SDK calls it with `featureKey` set to `null`, which means delete every stored flag decision for that user, on every initialized client in the process. A client you have shut down is left out. Settings stored with `getSettings` / `setSettings` are left in place. Granting consent later evaluates again; it does not restore the cached decision.

If the connector does not implement `removeStoredDecisionData`, the APIs still skip the user, and any decisions you stored stay until you delete them. With no `storage` connector, there is no decision cache to clear. See [Storage Service](https://developers.wingify.com/v3/docs/fme-node-storage).

SDK initialization is unchanged. Starting the SDK with `init` does not depend on a user's consent flag.

When `hasConsented` is `true`, these APIs behave as usual.

## User context key

| Parameter             | Type    | Description                                                                                                                                  |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| hasConsented Optional | Boolean | Whether this user has agreed to send data to Wingify. Pass `false` to skip flag decisions and user events for this user. Defaults to `true`. |

`id`, `customVariables`, and `bucketingSeed` are unchanged. See [User Context](https://developers.wingify.com/v3/docs/fme-node-context).
