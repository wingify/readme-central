---
title: User Consent
deprecated: false
hidden: true
metadata:
  robots: index
---
Use `hasConsented` on the user context when a user has not agreed to share data with Wingify. For that user, the Wingify FM iOS SDK skips feature-flag decisions and does not send user events.<br />The value defaults to `true`, so existing integrations behave as they do today. Your app owns the consent choice (usually from your CMP) and sets it every time it builds a user context. The SDK does not store the choice.<br />Available in VWO FME iOS SDK **1.75.0** and later.

## Usage

Initialize the SDK, then set the current consent state on `userContext`. Reuse that context for flag evaluation, metrics, and attributes.
When the user changes their choice, update `hasConsented` on the same context and pass that context on later calls. The SDK reads consent from the context you pass. It does not keep the previous value.

```swift
import VWO_FME
// Define the user context object to identify and provide user-specific details.
// customVariables is required by the initializer. Pass [:] when you have none.
let userContext = VWOUserContext(
    id: "unique_user_id",
    customVariables: [
        "age": 25,
        "location": "US"
    ],
    // Read this from your consent manager. true = the user has agreed.
    hasConsented: false
)
// The same user context can be used across different APIs. For example:
VWOFme.getFlag(featureKey: "feature_key", context: userContext) { flag in
    let isFlagEnabled = flag.isEnabled()
    let variable = flag.getVariable(key: "variable_key", defaultValue: "default-value")
    // When hasConsented is false, isFlagEnabled is false and variable is "default-value".
    // Show your product default in that case.
}
```

`VWOFme.getInstance(accountId:sdkKey:)` exposes the same instance methods. Use that instance in a multi-account app. The static methods above use the default instance.

## What the SDK does

When `hasConsented` is `false` for the context you pass:

- `getFlag` calls its completion with the feature disabled. `isEnabled()` is `false`. `getVariable(key:defaultValue:)` returns the default value you pass, and `getVariables()` is empty. No flag decision is made, and no impression is sent.
- `getFlags` returns each requested feature as disabled. Pass the feature keys you want in that collection. Passing `nil` or `[]` returns an empty collection; `FlagCollection.get(_:)` still returns a disabled flag for a key that is absent. No flag decision is made, and no impression is sent.
- `fetchFlags` returns disabled flags for the keys you pass, under the same rules as `getFlags`. No flag decision is made, and no impression is deferred or sent.
- `exposeResult` does not send an impression. `GetFlag.exposeResult()` and `VWOFme.exposeResult(featureKey:context:)` both return `false`.
- `trackEvent` returns without sending the event.
- `setAttribute` returns without sending attributes.
- `setAlias` returns without setting an alias and without sending a request.
  A denied call logs `USER_CONSENT_DENIED` and skips that user-facing API. Decisions already stored for the user stay in storage. Cached settings stay in place. There is no client method that deletes those decisions. A later call with `hasConsented` set to `true` evaluates again under the normal decision rules.
  SDK initialization is unchanged. Starting the SDK with `VWOFme.initialize` does not depend on a user's consent flag. Init, usageStats, and debug events are not gated.
  When `hasConsented` is `true`, these APIs behave as usual.

##

## User context key

| Parameter                                                                                                                                            | Type | Description                                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| hasConsented Optional                                                                                                                                | Bool | Whether this user has agreed to send data to VWO. Pass `false` to skip flag decisions and user events for this user. Defaults to `true`. Assigning this field updates the flag on that context. Pass the updated context on the next API call. |
| `id`, `customVariables`, `bucketingSeed`, `ipAddress`, `postSegmentationVariables`, and `shouldUseDeviceIdAsUserId` are unchanged. See User Context. |      |                                                                                                                                                                                                                                                |
