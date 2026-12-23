---
title: Android Provider
deprecated: false
hidden: false
metadata:
  robots: index
---
## Get Started

An OpenFeature Provider is a pluggable integration layer that connects the OpenFeature SDK to a specific feature flag management system (for example Wingify, or a custom in-house solution). OpenFeature is an open-source standard for feature flagging. It gives you a vendor-agnostic API so you can switch flag providers without rewriting application code.

This Wingify OpenFeature Provider for Android connects Feature Management (FM) to Android apps. You evaluate flags with the OpenFeature client (`getBooleanValue`, `getStringValue`, and the other typed methods) instead of FM-specific APIs.

This library is intended for Android applications (mobile, tablet, and Android TV).

## Requirements

<Callout icon="📘" theme="info">
  ### Android API Level

  Android API level 21 onwards
</Callout>

The provider also requires:

- Kotlin 2.2+
- Java 11+

Wingify FM Android SDK `1.81.0` and OpenFeature Kotlin SDK `0.8.0` are pulled in transitively. You do not need to declare them separately.

## Device Support

This SDK supports the following devices:

- Mobile
- Tablet
- Android TV

## SDK Installation

To integrate the Wingify OpenFeature Provider into your Android application, install it through Maven:

```kotlin Kotlin
implementation 'com.wingify.sdk:wingify-fme-android-openfeature-sdk:<latestVersion>'
```
```java Java
implementation 'com.wingify.sdk:wingify-fme-android-openfeature-sdk:<latestVersion>'
```

Make sure `mavenCentral()` is listed in your repositories.

## Usage

```kotlin Kotlin
import com.wingify.sdk.fme.openfeature.WingifyProvider
import dev.openfeature.kotlin.sdk.ImmutableContext
import dev.openfeature.kotlin.sdk.OpenFeatureAPI
import dev.openfeature.kotlin.sdk.OpenFeatureStatus
import dev.openfeature.kotlin.sdk.Value

val wingifyProvider = WingifyProvider(
    mapOf(
        "sdkKey" to SDK_KEY,
        "accountId" to ACCOUNT_ID,
        "context" to applicationContext
    )
)

lifecycleScope.launch {
    OpenFeatureAPI.setProviderAndWait(wingifyProvider)
    check(OpenFeatureAPI.getStatus() == OpenFeatureStatus.Ready) { "Wingify init failed" }

    OpenFeatureAPI.setEvaluationContextAndWait(
        ImmutableContext(
            targetingKey = "unique_user_id",
            attributes = mapOf(
                "key" to Value.String("variable_key"),
                "customVariables" to Value.Structure(
                    mapOf("plan" to Value.String("premium"))
                )
            )
        )
    )

    val client = OpenFeatureAPI.getClient()
    val isEnabled = client.getBooleanValue("feature_key", false)
    val variable = client.getStringValue("feature_key", "default-value")
}
```
```java Java
import com.wingify.sdk.fme.openfeature.WingifyProvider;
import dev.openfeature.kotlin.sdk.ImmutableContext;
import dev.openfeature.kotlin.sdk.OpenFeatureAPI;
import dev.openfeature.kotlin.sdk.Value;

import java.util.HashMap;
import java.util.Map;

Map<String, Object> options = new HashMap<>();
options.put("sdkKey", SDK_KEY);
options.put("accountId", ACCOUNT_ID);
options.put("context", getApplicationContext());

WingifyProvider wingifyProvider = new WingifyProvider(options);
OpenFeatureAPI.INSTANCE.setProvider(wingifyProvider);
// Wait until OpenFeatureAPI.INSTANCE.getStatus() is Ready before evaluating flags.

Map<String, Value> attributes = new HashMap<>();
attributes.put("key", new Value.String("variable_key"));
OpenFeatureAPI.INSTANCE.setEvaluationContext(new ImmutableContext("unique_user_id", attributes));

var client = OpenFeatureAPI.INSTANCE.getClient();
boolean isEnabled = client.getBooleanValue("feature_key", false);
String variable = client.getStringValue("feature_key", "default-value");
```

OpenFeature Kotlin 0.8.0 does not pass a context argument to `getBooleanValue` / `getStringValue`. Set the user with `setEvaluationContext` (or `setEvaluationContextAndWait` in Kotlin) before you evaluate.

## Initialization

To create a Wingify-backed OpenFeature client, construct `WingifyProvider` and register it with `OpenFeatureAPI`. The provider starts the Wingify FM SDK when OpenFeature calls `initialize()`.

### Let the provider initialize Wingify

```kotlin Kotlin
val wingifyProvider = WingifyProvider(
    mapOf(
        "sdkKey" to SDK_KEY,
        "accountId" to ACCOUNT_ID,
        "context" to applicationContext
    )
)

lifecycleScope.launch { OpenFeatureAPI.setProviderAndWait(wingifyProvider) }
```
```java Java
Map<String, Object> options = new HashMap<>();
options.put("sdkKey", SDK_KEY);
options.put("accountId", ACCOUNT_ID);
options.put("context", getApplicationContext());

WingifyProvider wingifyProvider = new WingifyProvider(options);
OpenFeatureAPI.INSTANCE.setProvider(wingifyProvider);
```

The constructor stores the options only. The SDK is not started until you register the provider.

- `setProvider(...)` returns immediately. Wait for `OpenFeatureStatus.Ready` through `getStatus()` or `statusFlow` before evaluating flags.
- `setProviderAndWait(...)` (Kotlin) suspends until `initialize()` finishes. A failed init does not rethrow: OpenFeature records it in the status, and you should check `getStatus()`.

<Callout icon="📘" theme="info">
  ### Application context

  Pass an Android `Application` context as `"context"`. When provided, the SDK uses internal storage for persisting user decisions and can derive a device ID. Leaving it out still starts the SDK, logs a warning, and disables device-ID-based bucketing.
</Callout>

### Pass a pre-initialized Wingify instance

If you already initialize the FM SDK yourself, wrap that client:

```kotlin Kotlin
import com.wingify.Wingify
import com.wingify.interfaces.IWingifyInitCallback
import com.wingify.models.user.WingifyInitOptions

val options = WingifyInitOptions().apply {
    sdkKey = SDK_KEY
    accountId = ACCOUNT_ID
    context = applicationContext
}

Wingify.init(options, object : IWingifyInitCallback {
    override fun wingifyInitSuccess(wingifyClient: Wingify, message: String) {
        OpenFeatureAPI.setProvider(WingifyProvider(wingifyClient))
    }

    override fun wingifyInitFailed(message: String) {
        // Initialization failed
    }
})
```
```java Java
import com.wingify.Wingify;
import com.wingify.interfaces.IWingifyInitCallback;
import com.wingify.models.user.WingifyInitOptions;
import com.wingify.sdk.fme.openfeature.WingifyProvider;
import dev.openfeature.kotlin.sdk.OpenFeatureAPI;

WingifyInitOptions options = new WingifyInitOptions();
options.setSdkKey(SDK_KEY);
options.setAccountId(ACCOUNT_ID);
options.setContext(getApplicationContext());

Wingify.init(options, new IWingifyInitCallback() {
    @Override
    public void wingifyInitSuccess(Wingify wingifyClient, String message) {
        OpenFeatureAPI.INSTANCE.setProvider(new WingifyProvider(wingifyClient));
    }

    @Override
    public void wingifyInitFailed(String message) {
        // Initialization failed
    }
});
```

`shutdown()` leaves a caller-owned Wingify instance running.

### Parameter Definitions

| Parameter                                         | Type    | Description                                                                                                                                 |
| ------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountId` **Required**                          | Integer | Wingify Account ID for authentication.                                                                                                      |
| `sdkKey` **Required**                             | String  | A unique environment key from the Websites & Apps section in the Wingify application, under Default Project.                                |
| `context` **Required**                            | Context | Android application context. When provided, the SDK uses internal storage for persisting user decisions and campaign data.                  |
| `pollInterval` Optional                           | Integer | Time (in milliseconds) at which Wingify should check with the server for any updates to the feature flag or rules in the Wingify Dashboard. |
| `storage` Optional                                | Object  | Custom storage connector for persisting user decisions and campaign data.                                                                   |
| `logger` Optional                                 | Object  | An optional logger object that defines the logging behavior.                                                                                |
| `integrations` Optional                           | Object  | A callback that receives data which can be pushed to any external tool.                                                                     |
| `cachedSettingsExpiryTime` Optional               | Integer | Controls the duration (in milliseconds) the SDK uses cached settings before fetching new ones.                                              |
| `cachedDecisionExpiryTime` Optional               | Integer | Controls the duration (in milliseconds) a cached GetFlag decision is reused.                                                                |
| `batchMinSize` Optional                           | Integer | Uploads are triggered when the batch reaches this minimum size.                                                                             |
| `batchUploadTimeInterval` Optional                | Long    | Time interval (in milliseconds) for periodic batch uploads.                                                                                 |
| `isAliasingEnabled` Optional                      | Boolean | Enables user aliasing. Requires a configured gateway.                                                                                       |
| `gatewayService` Optional                         | Object  | Configuration for the Wingify Gateway Service.                                                                                              |
| `shouldTriggerIntegrationCallbackAlways` Optional | Boolean | When `true`, the integration callback is fired on every flag evaluation path.                                                               |
| `useDeviceIdWhenTargetingKeyEmpty` Optional       | Boolean | Allow the device-ID fallback when no user id is available. Default `true`.                                                                  |
| `initTimeoutMs` Optional                          | Long    | How long `initialize()` waits for settings before failing. Default `5000`.                                                                  |

These options match the FM Android SDK. Poll interval, logger, integrations, cached settings, and event batching are documented with the FM Android SDK.

## User Context

The user context uniquely identifies the current user and is required for consistent feature rollouts. In OpenFeature this is an `EvaluationContext`: `targetingKey` is the unique user ID, and attributes hold targeting data such as custom variables.

OpenFeature Kotlin 0.8.0 reads this context from the global API, not from each evaluation call.

```kotlin Kotlin
OpenFeatureAPI.setEvaluationContextAndWait(
    ImmutableContext(
        targetingKey = "unique_user_id",
        attributes = mapOf(
            "customVariables" to Value.Structure(
                mapOf(
                    "variable1" to Value.String("value1"),
                    "variable2" to Value.Integer(10)
                )
            )
        )
    )
)

val client = OpenFeatureAPI.getClient()
val isEnabled = client.getBooleanValue("feature_key", false)
client.track("event_name")
```
```java Java
Map<String, Value> attributes = new HashMap<>();
Map<String, Value> customVariables = new HashMap<>();
customVariables.put("variable1", new Value.String("value1"));
customVariables.put("variable2", new Value.Integer(10));
attributes.put("customVariables", new Value.Structure(customVariables));

OpenFeatureAPI.INSTANCE.setEvaluationContext(
    new ImmutableContext("unique_user_id", attributes)
);

var client = OpenFeatureAPI.INSTANCE.getClient();
boolean isEnabled = client.getBooleanValue("feature_key", false);
client.track("event_name", null);
```

<Callout icon="📘" theme="info">
  ### Important Note

  User context attributes differ from attributes set using the FM `setAttribute` API.

  - **User context attributes:** used for targeting during feature rollouts and experimentation.
  - `setAttribute`**&#x20;API attributes:** used for post-segmentation analysis. Call `setAttribute` on the Wingify client from `wingifyProvider.getProvider()`.
</Callout>

<Callout icon="🚧" theme="warn">
  ### Current Limitation

  Wingify does not support using user context attributes directly as post-segmentation filters in reporting. For post-segmentation, use attributes set via `setAttribute`.
</Callout>

### User Context keys

| Parameter                              | Type              | Description                                                                                                                                                                          |
| -------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `targetingKey`                         | String            | Unique user ID for the current user. Used as the Wingify user id. Takes precedence over the `id` attribute.                                                                          |
| `id` Optional                          | `Value.String`    | Unique user identifier, used when `targetingKey` is empty.                                                                                                                           |
| `key` Optional                         | `Value.String`    | Variable name within the flag. A `featureKey.variableKey` flag key wins over this.                                                                                                   |
| `customVariables` Optional             | `Value.Structure` | Additional details of the current user as key-value pairs, used for targeting and pre-segmentation. When omitted, every non-reserved context attribute is sent as a custom variable. |
| `bucketingSeed` Optional               | `Value.String`    | Seed used for bucketing instead of user ID, so users who share a seed land on the same variation.                                                                                    |
| `shouldUseDeviceIdAsUserId` Optional   | `Value.Boolean`   | Use the device ID as the user ID when `targetingKey` and `id` are empty. Defaults to `true` in that case. Requires `context` on init options.                                        |
| `postSegmentationVariables` Optional   | `Value.List`      | Variable names resolved after segmentation.                                                                                                                                          |
| `variationTargetingVariables` Optional | `Value.Structure` | Variables that force a specific variation, typically for QA.                                                                                                                         |

If neither a user ID nor a device ID is available, evaluations return the default value with `TARGETING_KEY_MISSING`.

## Feature Flags & Variables

Feature flags are the foundation for testing, personalization, and rollout rules in FM. Through OpenFeature you evaluate them with typed client methods.

### Flag key format

- **Boolean reads:** the feature key alone — `client.getBooleanValue("feature_key", false)`
- **String, integer, double, and object reads:** `featureKey.variableKey` — `client.getStringValue("feature_key.variable_key", "default-value")`
- **Alternative:** the feature key plus a `key` attribute on the evaluation context

The provider splits on the first dot, so a variable key may contain dots (`checkout.cta.text` reads feature `checkout`, variable `cta.text`). A dotted flag key wins over the context `key` attribute.

### Boolean

With no variable key, `getBooleanValue` returns whether the flag is enabled for the user. When the flag is off it returns `false`, even if you passed `true` as the default.

```kotlin Kotlin
val isFlagEnabled = client.getBooleanValue("feature_key", false)
```
```java Java
boolean isFlagEnabled = client.getBooleanValue("feature_key", false);
```

### Variables

If the flag is enabled, fetch a variable with a dotted key or a `key` attribute. If the variable is missing, the type does not match, or the flag is off, the method returns `defaultValue`.

```kotlin Kotlin
val welcome = client.getStringValue("feature_key.welcome", "Welcome!")
val maxRetries = client.getIntegerValue("feature_key.max_retries", 3)
val discount = client.getDoubleValue("feature_key.discount_rate", 0.0)
val theme = client.getObjectValue("feature_key.colors", Value.Null)
```
```java Java
String welcome = client.getStringValue("feature_key.welcome", "Welcome!");
int maxRetries = client.getIntegerValue("feature_key.max_retries", 3);
double discount = client.getDoubleValue("feature_key.discount_rate", 0.0);
Value theme = client.getObjectValue("feature_key.colors", Value.Null.INSTANCE);
```

The variable's declared type in Wingify must match the method you call. Reading an integer variable with `getDoubleValue` returns `TYPE_MISMATCH`.

With no variable key and the flag on, `getObjectValue` returns every variable as a `Value.List`. With the flag off, it returns the default value with reason `DISABLED`.

<Callout icon="🚧" theme="warn">
  ### Note

  The flag must already be defined in the Wingify application. Otherwise a boolean read without a variable key returns `false`.
</Callout>

### Evaluation details

The `*Details` variants return the value plus `reason`, `errorCode`, and `errorMessage`. Evaluation methods never throw.

```kotlin Kotlin
val details = client.getBooleanDetails("feature_key", false)
```
```java Java
var details = client.getBooleanDetails("feature_key", false);
```

| Scenario                                               | Value          | Reason            | errorCode               |
| ------------------------------------------------------ | -------------- | ----------------- | ----------------------- |
| Flag on, boolean read without a variable key           | `true`         | `TARGETING_MATCH` | —                       |
| Flag off, boolean read without a variable key          | `false`        | `DISABLED`        | —                       |
| Flag off, read with a variable key                     | `defaultValue` | `DISABLED`        | —                       |
| Variable not found on an enabled flag                  | `defaultValue` | `DEFAULT`         | —                       |
| Variable has a different declared type                 | `defaultValue` | `ERROR`           | `TYPE_MISMATCH`         |
| String, integer, or double read without a variable key | `defaultValue` | `ERROR`           | `PARSE_ERROR`           |
| Provider not ready                                     | `defaultValue` | `ERROR`           | `PROVIDER_NOT_READY`    |
| No user id and device-ID fallback unavailable          | `defaultValue` | `ERROR`           | `TARGETING_KEY_MISSING` |

## Tracking Events

`client.track(...)` maps to FM `trackEvent()`. The event uses the current global evaluation context.

```kotlin Kotlin
import dev.openfeature.kotlin.sdk.ImmutableStructure
import dev.openfeature.kotlin.sdk.TrackingEventDetails

client.track(
    trackingEventName = "purchase_completed",
    details = TrackingEventDetails(
        value = 99,
        structure = ImmutableStructure(
            mapOf("cartvalue" to Value.Integer(10))
        )
    )
)
```
```java Java
import dev.openfeature.kotlin.sdk.ImmutableStructure;
import dev.openfeature.kotlin.sdk.TrackingEventDetails;

Map<String, Value> properties = new HashMap<>();
properties.put("cartvalue", new Value.Integer(10));
client.track(
    "purchase_completed",
    new TrackingEventDetails(99.0, new ImmutableStructure(properties))
);
```

## FM APIs outside OpenFeature

`getProvider()` returns the underlying `Wingify` instance for FM calls OpenFeature does not define, such as `setAttribute` and `setAlias`.

```kotlin Kotlin
val wingify = wingifyProvider.getProvider() ?: return

wingify.setAttribute(
    mapOf("userType" to "paid"),
    WingifyUserContext().apply { id = "unique_user_id" }
)
```
```java Java
Wingify wingify = wingifyProvider.getProvider();
if (wingify == null) return;

WingifyUserContext userContext = new WingifyUserContext();
userContext.setId("unique_user_id");

Map<String, Object> attributes = new HashMap<>();
attributes.put("userType", "paid");
wingify.setAttribute(attributes, userContext);
```

Aliasing requires `isAliasingEnabled` and `gatewayService` in the init options.

## API Details

| API                                                                                     | Arguments                                                     | Argument Description                                                                                                                         | API Description                                                                                                                                 |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `WingifyProvider(options)`                                                              | `options: Map<String, Any>`                                   | `sdkKey`: environment key. `accountId`: Wingify account ID. `context`: Android application context. Additional FM init options are optional. | Creates a provider that starts the Wingify SDK when OpenFeature calls `initialize()`.                                                           |
| `WingifyProvider(wingifyClient)`                                                        | `wingifyClient: Wingify`                                      | An already-initialized Wingify SDK client.                                                                                                   | Wraps an existing client. `shutdown()` does not stop that client.                                                                               |
| `OpenFeatureAPI.setProvider(provider)`                                                  | `provider: WingifyProvider`                                   | The provider that will handle flag evaluations.                                                                                              | Registers the provider. Returns immediately; wait for `Ready` before evaluating.                                                                |
| `OpenFeatureAPI.setProviderAndWait(provider)`                                           | `provider: WingifyProvider`                                   | The provider that will handle flag evaluations.                                                                                              | Kotlin suspend API. Waits until `initialize()` finishes. Check `getStatus()` after a failed init.                                               |
| `OpenFeatureAPI.setEvaluationContext(context)` / `setEvaluationContextAndWait(context)` | `context: EvaluationContext`                                  | User identity (`targetingKey`) and attributes (`key`, `customVariables`, and other keys above).                                              | Sets the user context used by every later evaluation and `track` call.                                                                          |
| `OpenFeatureAPI.getClient()`                                                            | None                                                          |                                                                                                                                              | Returns the OpenFeature client used to evaluate flags and track events.                                                                         |
| `client.getBooleanValue`                                                                | `featureKey: String`, `defaultValue: Boolean`                 | `featureKey`: flag key, optionally `featureKey.variableKey`. `defaultValue`: fallback if evaluation cannot produce a value.                  | Returns whether the flag is enabled, or a boolean variable when a variable key is present.                                                      |
| `client.getStringValue`                                                                 | `featureKey: String`, `defaultValue: String`                  | Requires a variable key (`featureKey.variableKey` or context `key`).                                                                         | Returns a string variable, or `defaultValue` if the flag is off, the variable is missing, or the type does not match.                           |
| `client.getIntegerValue`                                                                | `featureKey: String`, `defaultValue: Int`                     | Requires a variable key.                                                                                                                     | Returns an integer variable.                                                                                                                    |
| `client.getDoubleValue`                                                                 | `featureKey: String`, `defaultValue: Double`                  | Requires a variable key.                                                                                                                     | Returns a double variable. The declared variable type must be double.                                                                           |
| `client.getObjectValue`                                                                 | `featureKey: String`, `defaultValue: Value`                   | Optional variable key.                                                                                                                       | Returns a JSON variable, or every variable as a `Value.List` when no variable key is given and the flag is on.                                  |
| `client.track`                                                                          | `trackingEventName: String`, `details: TrackingEventDetails?` | `trackingEventName`: event name configured in FM. `details`: optional properties.                                                            | Tracks a metric conversion for the current evaluation context.                                                                                  |
| `wingifyProvider.getProvider()`                                                         | None                                                          |                                                                                                                                              | Returns the underlying `Wingify` client for FM APIs OpenFeature does not define (`setAttribute`, `setAlias`). Null until the provider is ready. |

The FM SDK code is available in various languages on GitHub. All the SDKs published under Wingify Organization on GitHub are licensed under Apache 2.0 License (c) Wingify Software Pvt. Ltd. 2026.

## Links

### GitHub Repo

[https://github.com/wingify/wingify-fme-android-openfeature-sdk](https://github.com/wingify/wingify-fme-android-openfeature-sdk)

### Published on Maven

[https://central.sonatype.com/artifact/com.wingify.sdk/wingify-fme-android-openfeature-sdk](https://central.sonatype.com/artifact/com.wingify.sdk/wingify-fme-android-openfeature-sdk)

### OpenFeature Ecosystem

[https://openfeature.dev/ecosystem](https://openfeature.dev/ecosystem)

### OpenFeature Docs

[https://openfeature.dev/docs/reference/technologies/client/kotlin/](https://openfeature.dev/docs/reference/technologies/client/kotlin/)

- [Polling](https://developers.wingify.com/v2/docs/fme-android-initialization)
- [Storage](https://developers.wingify.com/v2/docs/fme-android-storage)
- [Logger](https://developers.wingify.com/v2/docs/fme-android-initialization)
- [Integrations](https://developers.wingify.com/v2/docs/fme-android-initialization)
- [FM Android Initialization](https://developers.wingify.com/v2/docs/fme-android-initialization)
- [FM Android User Context](https://developers.wingify.com/v2/docs/fme-android-context)
- [FM Android Metrics Tracking](https://developers.vwo.com/v2/docs/fme-android-metrics)
- [FM Android Attributes](https://developers.vwo.com/v2/docs/fme-android-attributes)

### Source Code

| Language | Repository                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Android  | [https://github.com/wingify/wingify-openfeature-provider-android](https://github.com/wingify/wingify-openfeature-provider-android) |
