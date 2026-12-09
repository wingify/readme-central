---
title: User Consent
deprecated: false
hidden: false
metadata:
  robots: index
---
Use `hasConsented` on the user context when a user has not agreed to share data with Wingify. For that user, the SDK skips feature-flag decisions and does not send user events.

The value defaults to `true`, so existing integrations behave as they do today. Your app owns the consent choice (usually from your CMP) and passes it every time it builds a user context. The SDK does not store it.

Available in React SDK 1.90.0 and later. On older releases the field is ignored.

## Usage

Pass the current consent state on `userContext` when you mount `WingifyProvider`  then use the same context for flag evaluation, metrics, and attributes via the React hooks.

```jsx
import {
  WingifyProvider,
  useGetFlag,
  useTrackEvent,
  useSetAttribute,
} from 'wingify-fme-react-sdk';

const wingifyConfig = {
  sdkKey: SDK_KEY,
  accountId: ACCOUNT_ID,
};

// Read this from your consent manager. true = the user has agreed.
const hasConsented = false;

const userContext = {
  id: 'unique_user_id',
  customVariables: { age: 25, location: 'US' },
  hasConsented,
};

function Feature() {
  const { flag, isReady } = useGetFlag('feature_key');
  const { trackEvent } = useTrackEvent();
  const { setAttribute } = useSetAttribute();

  if (!isReady) {
    return null;
  }

  const isFlagEnabled = flag.isEnabled();
  const variable = flag.getVariable('variable_key', 'default-value');

  // When hasConsented is false, isFlagEnabled is false and variable is "default-value".
  // Show your product default in that case.

  return (
    <div>
      <button type="button" onClick={() => trackEvent('eventName')}>
        Track event
      </button>
      <button type="button" onClick={() => setAttribute({ userType: 'paid' })}>
        Set attribute
      </button>
      <p>{isFlagEnabled ? variable : 'default-value'}</p>
    </div>
  );
}

function App() {
  return (
    <WingifyProvider config={wingifyConfig} userContext={userContext}>
      <Feature />
    </WingifyProvider>
  );
}
```

You can also pass context per call to `useGetFlag` if it was not set on the provider (or you need an updated context for that evaluation):

```jsx
const { flag, isReady } = useGetFlag('feature_key', {
  id: 'unique_user_id',
  hasConsented: false,
});
```

When the user changes their choice, update context with `setUserContext` (or remount the provider with a new `userContext`) and use that for later calls.

```jsx
import { useWingifyContext, useGetFlag } from 'wingify-fme-react-sdk';

function ConsentToggle() {
  const { userContext, setUserContext } = useWingifyContext();

  const grantConsent = () => {
    if (!userContext?.id || !setUserContext) return;
    setUserContext({
      ...userContext,
      hasConsented: true,
    });
  };

  // After grantConsent, re-evaluate with the updated context from the provider
  const { flag } = useGetFlag('feature_key');
  const isFlagEnabled = flag.isEnabled();

  return (
    <button type="button" onClick={grantConsent}>
      Grant consent
    </button>
  );
}
```

## What the SDK does

When `hasConsented` is `false` for the context you pass:

- `useGetFlag` / `getFlag` returns the feature as disabled. `getVariable` returns the default value you pass. No flag decision is made, and no impression is sent.
- Via the client (`useWingifyClient` / `useVWOClient`): `getFlags` returns each requested feature as disabled. No flag decision is made, and no impression is sent.
- `useTrackEvent` / `trackEvent` does not send the event.
- `useSetAttribute` / `setAttribute` does not send attributes.
- Via the client: `setAlias` does not set an alias.

A denied call does more than skip the network request. The SDK removes that user id's stored flag decisions on every initialized client. Granting consent later evaluates again; it does not restore the cached decision.

SDK initialization is unchanged. Starting the SDK (`WingifyProvider` / `init`) does not depend on a user's consent flag.

When `hasConsented` is `true`, these APIs behave as usual.

## User context key

| Parameter             | Type    | Description                                                                                                                                  |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| hasConsented Optional | Boolean | Whether this user has agreed to send data to Wingify. Pass `false` to skip flag decisions and user events for this user. Defaults to `true`. |

`id` and `customVariables` are unchanged. See [User Context](https://developers.wingify.com/v3/docs/fme-react-context).

<br />