---
title: User Consent
deprecated: false
hidden: true
metadata:
  robots: index
---
Use `hasConsented` on the user context when a user has not agreed to share data with Wingify. For that user, the Wingify FM Android SDK skips feature-flag decisions and does not send user events.

The value defaults to `true`, so existing integrations behave as they do today. Your app owns the consent choice (usually from your CMP) and sets it every time it builds a user context. The SDK does not store the choice.

Available in Wingify FM Android SDK **1.95.0** and later.

## Usage

Initialize the SDK, then set the current consent state on `userContext`. Reuse that context for flag evaluation, metrics, and attributes.

When the user changes their choice, update `hasConsented` on the same context and use it for later calls. The SDK reads consent from the context you pass. It does not keep the previous value.

Assigning `userContext.hasConsented` (Java: `userContext.setHasConsented(boolean)`) only updates the flag. Call `wingifyClient.setHasConsented(userContext, false)` when you also need stored decisions cleared on withdraw.

```kotlin Kotlin
import com.wingify.interfaces.IWingifyListener
import com.wingify.models.user.GetFlag
import com.wingify.models.user.WingifyUserContext

// Define the user context object to identify and provide user-specific details
val userContext = WingifyUserContext()
// Mandatory
userContext.id = "unique_user_id"

// Optional - if rules have pre-segmentation applied
userContext.customVariables = mutableMapOf(
    "age" to 25,
    "location" to "US"
)

// Read this from your consent manager. true = the user has agreed.
userContext.hasConsented = false

// The same user context can be used across different APIs. For example -
wingifyClient.getFlag("feature_key", userContext, object : IWingifyListener {
    override fun onSuccess(data: Any) {
        val flag = data as? GetFlag
        val isFlagEnabled = flag?.isEnabled()
        val variable = flag?.getVariable("variable_key", "default-value")

        // When hasConsented is false, isFlagEnabled is false and variable is "default-value".
        // Show your product default in that case.
    }

    override fun onFailure(message: String) {
        // Log the message
    }
})
```
```java Java
import com.wingify.interfaces.IWingifyListener;
import com.wingify.models.user.GetFlag;
import com.wingify.models.user.WingifyUserContext;

import java.util.HashMap;
import java.util.Map;

// Define the user context object to identify and provide user-specific details
WingifyUserContext userContext = new WingifyUserContext();
// Mandatory
userContext.setId("unique_user_id");

// Optional - if rules have pre-segmentation applied
Map<String, Object> customVariables = new HashMap<>();
customVariables.put("age", 25);
customVariables.put("location", "US");
userContext.setCustomVariables(customVariables);

// Read this from your consent manager. true = the user has agreed.
userContext.setHasConsented(false);

// The same user context can be used across different APIs. For example -
wingifyClient.getFlag("feature_key", userContext, new IWingifyListener() {
    public void onSuccess(Object data) {
        GetFlag flag = (GetFlag) data;
        boolean isFlagEnabled = flag != null && flag.isEnabled();
        Object variable = flag != null
            ? flag.getVariable("variable_key", "default-value")
            : "default-value";

        // When hasConsented is false, isFlagEnabled is false and variable is "default-value".
        // Show your product default in that case.
    }

    public void onFailure(@NonNull String message) {
        // Log the message
    }
});
```

## What the SDK does

When `hasConsented` is `false` for the context you pass:

- `getFlag` returns the feature as disabled (`onSuccess` still runs). `getVariable` returns the default value you pass. No flag decision is made, and no impression is sent. The synchronous `getFlag(featureKey, userContext)` overload behaves the same.
- `getFlags` returns each requested feature as disabled. Pass `null` to receive every feature in settings as disabled. No flag decision is made, and no impression is sent.
- `fetchFlag` / `fetchFlags` return disabled flags. No flag decision is made, and no impression is deferred or sent.
- `exposeResult` does not send an impression. `GetFlag.exposeResult()` and `wingifyClient.exposeResult(featureKey, userContext)` both return `false`.
- `trackEvent` does not send the event. The call returns `{ eventName: false }`.
- `setAttribute` does not send attributes.
- `setAlias` does not set an alias and does not send a request.

A denied call does more than skip the network request. The Android SDK caches flag decisions in built-in SharedPreferences when you pass an application `context` on init. Custom storage uses a `Connector`. Override `remove(featureKey, userId)` on that connector. When the context can be identified (`id` or `shouldUseDeviceIdAsUserId`), the SDK calls `remove` with `featureKey` set to `null`, which means delete every stored flag decision for that user, on every initialized client in the process. A client you have shut down is left out. Cached settings are left in place. Granting consent later evaluates again; it does not restore the cached decision.

Call `wingifyClient.setHasConsented(userContext, false)` to withdraw immediately and delete stored decisions. Assigning `hasConsented = false` only updates the flag; the next gated API also wipes storage once the user is identifiable. If `id` and `shouldUseDeviceIdAsUserId` are both unset, a warning is logged and the wipe waits until the user can be identified. Built-in storage matches the exact stored `userId`, so `1` does not delete `user_1`.

If the connector does not override `remove`, the APIs still skip the user, and any decisions you stored stay until you delete them. Built-in storage implements `remove`. With no application `context` and no custom connector, there is no decision cache to clear. See Storage Service.

SDK initialization is unchanged. Starting the SDK with `Wingify.init` does not depend on a user's consent flag. Init, usageStats, and debug events are not gated.

When `hasConsented` is `true`, these APIs behave as usual.

## User context key

| Parameter             | Type    | Description                                                                                                                                                                                                                                                                            |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| hasConsented Optional | Boolean | Whether this user has agreed to send data to Wingify. Pass `false` to skip flag decisions and user events for this user. Defaults to `true`. Assigning this field only updates the flag. Call `wingifyClient.setHasConsented(context, false)` to withdraw and delete stored decisions. |

`id`, `customVariables`, `bucketingSeed`, and `shouldUseDeviceIdAsUserId` are unchanged. [See User Context.](https://developers.wingify.com/v3/docs/fme-android-context)
