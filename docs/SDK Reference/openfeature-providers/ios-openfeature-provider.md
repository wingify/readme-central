---
title: iOS Provider
deprecated: false
hidden: true
metadata:
  robots: index
---
## Get Started

An OpenFeature Provider is a pluggable integration layer that connects the OpenFeature SDK to a specific feature flag management system (for example Wingify, or a custom in-house solution). OpenFeature is an open-source standard for feature flagging. It gives you a vendor-agnostic API so you can switch flag providers without rewriting application code.

This Wingify OpenFeature Provider for iOS connects Feature Management (FM) to Apple apps. You evaluate flags with the OpenFeature client (`getBooleanValue`, `getStringValue`, and the other typed methods) instead of FM-specific APIs.

This library is intended for Apple applications (iPhone, iPad, Mac, Apple TV, and Apple Watch).

## Requirements

<Callout icon="📘" theme="info">
  ### Apple platforms

  iOS 14+, macOS 11+, tvOS 14+, and watchOS 7+
</Callout>

The provider also requires:

- Swift 5.9+

OpenFeature Swift SDK `0.3.x` and Wingify FM iOS SDK `1.65.0` or later are pulled in transitively. You do not need to declare them separately.

## Device Support

This SDK supports the following devices:

- iPhone
- iPad
- Mac
- Apple TV
- Apple Watch

## SDK Installation

### Swift Package Manager

Add the package in your app `Package.swift`:

```swift Swift
.package(url: "https://github.com/wingify/wingify-openfeature-provider-ios.git", from: "1.0.0")
```

Then add the product to your target:

```swift Swift
.product(name: "WingifyOpenFeatureProvider", package: "wingify-openfeature-provider-ios")
```

In Xcode: File → Add Package Dependencies…, then enter `https://github.com/wingify/wingify-openfeature-provider-ios.git`.

### CocoaPods

```ruby Ruby
pod 'WingifyOpenFeatureProvider', '~> 1.0.0'
```

## Usage

```swift Swift
import OpenFeature
import WingifyOpenFeatureProvider

let config = WingifyFMEProviderConfig(
    sdkKey: SDK_KEY,
    accountId: ACCOUNT_ID,
    logLevel: .debug,
    logPrefix: "Wingify-OF"
)
let provider = WingifyFMEProvider(config: config)

Task {
    await OpenFeatureAPI.shared.setProviderAndWait(provider: provider)
    guard OpenFeatureAPI.shared.getProviderStatus() == .ready else {
        return
    }

    let context = MutableContext(
        targetingKey: "unique_user_id",
        structure: MutableStructure(attributes: [
            "featureKey": .string("feature_key"),
            "customVariables": .structure([
                "plan": .string("premium")
            ])
        ])
    )
    await OpenFeatureAPI.shared.setEvaluationContextAndWait(evaluationContext: context)

    let client = OpenFeatureAPI.shared.getClient()
    let isEnabled = client.getBooleanValue(key: "feature_key", defaultValue: false)
    let variable = client.getStringValue(key: "feature_key.variable_key", defaultValue: "default-value")
    let allVariables = client.getObjectValue()
}
```

OpenFeature Swift 0.3 does not pass a context argument to `getBooleanValue` / `getStringValue`. Set the user with `setEvaluationContext` or `setEvaluationContextAndWait` before you evaluate.

Flag reads block the calling thread until Wingify FM responds, or until `flagResolutionTimeout` (2 seconds by default). Call the getters from a background thread.

## Initialization

To create a Wingify-backed OpenFeature client, construct `WingifyFMEProvider` and register it with `OpenFeatureAPI`. The provider starts the Wingify FM SDK when OpenFeature calls `initialize()`.

### Let the provider initialize Wingify

```swift Swift
let config = WingifyFMEProviderConfig(
    sdkKey: SDK_KEY,
    accountId: ACCOUNT_ID
)
let provider = WingifyFMEProvider(
    config: config,
    providerOptions: WingifyFMEProviderOptions(flagResolutionTimeout: 2)
)

Task {
    await OpenFeatureAPI.shared.setProviderAndWait(provider: provider)
}
```

The constructor stores the configuration only. The SDK is not started until you register the provider.

- `setProvider(provider:)` returns immediately. Wait for `ProviderStatus.ready` through `getProviderStatus()` or `observe()` before evaluating flags.
- `setProviderAndWait(provider:)` waits until `initialize()` finishes. A failed init does not rethrow: OpenFeature records it in the status, and you should check `getProviderStatus()`.

<Callout icon="📘" theme="info">
  ### Device identifier

  iOS does not take an application context. When `targetingKey` and the context `id` are empty, the provider asks the FM SDK to use the device identifier. That fallback is on by default (`useDeviceIdWhenTargetingKeyEmpty: true`).
</Callout>

### Pass a pre-initialized Wingify instance

If you already initialize the FM SDK yourself, wrap that client. `initialize()` on the provider then returns immediately and does not start the SDK again.

```swift Swift
import Wingify_FME
import OpenFeature
import WingifyOpenFeatureProvider

let options = WingifyInitOptions(sdkKey: SDK_KEY, accountId: ACCOUNT_ID)
WingifyFme.initialize(options: options) { result in
    switch result {
    case .success:
        guard let wingify = WingifyFme.getInstance(accountId: ACCOUNT_ID, sdkKey: SDK_KEY) else {
            return
        }
        let provider = WingifyFMEProvider(wingify: wingify)
        Task {
            await OpenFeatureAPI.shared.setProviderAndWait(provider: provider)
        }
    case .failure:
        break
    }
}
```

Use this path when you need FM init options the provider does not forward, such as `gatewayService`, `storage`, `integrations`, or `logTransport`.

### Parameter Definitions

| Parameter                                   | Type           | Description                                                                                                                                                                 |
| ------------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountId` **Required**                    | `Int`          | Wingify Account ID for authentication.                                                                                                                                      |
| `sdkKey` **Required**                       | `String`       | A unique environment key from the Websites & Apps section in the Wingify application, under Default Project.                                                                |
| `logLevel` Optional                         | `LogLevelEnum` | Minimum severity written to the SDK log. Default `.error`.                                                                                                                  |
| `logPrefix` Optional                        | `String`       | Prefix prepended to SDK log messages. Default empty.                                                                                                                        |
| `pollInterval` Optional                     | `Int64`        | Time (in milliseconds) at which Wingify should check with the server for any updates to the feature flag or rules in the Wingify Dashboard. Pass `nil` for the SDK default. |
| `cachedSettingsExpiryTime` Optional         | `Int64`        | Controls the duration (in milliseconds) the SDK uses cached settings before fetching new ones. Pass `nil` for the SDK default.                                              |
| `cachedDecisionExpiryTime` Optional         | `Int64`        | Controls the duration (in milliseconds) a cached GetFlag decision is reused. Pass `nil` for the SDK default.                                                                |
| `batchMinSize` Optional                     | `Int`          | Uploads are triggered when the batch reaches this minimum size. Pass `nil` for the SDK default.                                                                             |
| `batchUploadTimeInterval` Optional          | `Int64`        | Time interval (in milliseconds) for periodic batch uploads. Pass `nil` for the SDK default.                                                                                 |
| `sdkName` Optional                          | `String`       | Name reported for the integrating SDK. Pass `nil` for the SDK default.                                                                                                      |
| `sdkVersion` Optional                       | `String`       | Version reported for the integrating SDK. Pass `nil` for the SDK default.                                                                                                   |
| `isUsageStatsDisabled` Optional             | `Bool`         | Pass `true` to disable usage statistics. Default `false`.                                                                                                                   |
| `isAliasingEnabled` Optional                | `Bool`         | Enables user aliasing. Default `false`. Requires a configured gateway when you initialize Wingify yourself.                                                                 |
| `flagResolutionTimeout` Optional            | `TimeInterval` | How long, in seconds, one flag evaluation waits before failing. Set on `WingifyFMEProviderOptions`. Default `2`.                                                            |
| `useDeviceIdWhenTargetingKeyEmpty` Optional | `Bool`         | Use the device identifier when `targetingKey` and context `id` are empty. Set on `WingifyFMEProviderOptions`. Default `true`.                                               |

Poll interval, logger, integrations, cached settings, storage, and event batching are documented with the FM iOS SDK. Gateway, storage, integrations, and a custom log transport are not fields on `WingifyFMEProviderConfig`. Initialize Wingify yourself and pass that instance to `WingifyFMEProvider(wingify:)`.

## User Context

The user context uniquely identifies the current user and is required for consistent feature rollouts. In OpenFeature this is an `EvaluationContext`: `targetingKey` is the unique user ID, and attributes hold targeting data such as custom variables.

OpenFeature Swift 0.3 reads this context from the global API, not from each evaluation call.

```swift Swift
let context = MutableContext(
    targetingKey: "unique_user_id",
    structure: MutableStructure(attributes: [
        "customVariables": .structure([
            "variable1": .string("value1"),
            "variable2": .integer(10)
        ])
    ])
)
await OpenFeatureAPI.shared.setEvaluationContextAndWait(evaluationContext: context)

let client = OpenFeatureAPI.shared.getClient()
let isEnabled = client.getBooleanValue(key: "feature_key", defaultValue: false)
```

<Callout icon="📘" theme="info">
  ### Important Note

  User context attributes differ from attributes set using the FM `setAttribute` API.

  - **User context attributes:** used for targeting during feature rollouts and experimentation.
  - `setAttribute`**&#x20;API attributes:** used for post-segmentation analysis. Call `WingifyFme.setAttribute` on the FM client. OpenFeature Swift 0.3 has no `setAttribute` method.
</Callout>

<Callout icon="🚧" theme="warn">
  ### Current Limitation

  Wingify does not support using user context attributes directly as post-segmentation filters in reporting. For post-segmentation, use attributes set via `setAttribute`.

  `variationTargetingVariables` is merged into `customVariables`. The FM iOS SDK does not expose `WingifyUserContext.variationTargetingVariables` outside the SDK module.
</Callout>

### User Context keys

| Parameter                              | Type              | Description                                                                                                                                                                          |
| -------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `targetingKey`                         | `String`          | Unique user ID for the current user. Used as the Wingify user id. Takes precedence over the `id` attribute.                                                                          |
| `id` Optional                          | `Value.string`    | Unique user identifier, used when `targetingKey` is empty.                                                                                                                           |
| `key` Optional                         | `Value.string`    | Variable name within the flag. A `featureKey.variableKey` flag key wins over this.                                                                                                   |
| `featureKey` Optional                  | `Value.string`    | Feature name used by `client.getObjectValue()` when you pass no arguments. Not sent as a custom variable.                                                                            |
| `customVariables` Optional             | `Value.structure` | Additional details of the current user as key-value pairs, used for targeting and pre-segmentation. When omitted, every non-reserved context attribute is sent as a custom variable. |
| `shouldUseDeviceIdAsUserId` Optional   | `Value.boolean`   | Use the device ID as the user ID when `targetingKey` and `id` are empty. Defaults to the provider option `useDeviceIdWhenTargetingKeyEmpty` (`true`) in that case.                   |
| `postSegmentationVariables` Optional   | `Value.list`      | Variable names resolved after segmentation. List of strings.                                                                                                                         |
| `variationTargetingVariables` Optional | `Value.structure` | Variables that force a specific variation, typically for QA. Merged into `customVariables`.                                                                                          |

Reserved attribute names that are not sent as custom variables: `id`, `key`, `featureKey`, `shouldUseDeviceIdAsUserId`, `customVariables`, `postSegmentationVariables`, and `variationTargetingVariables`.

If neither a user ID nor a device ID is available, evaluations return the default value with `targetingKeyMissing`.

## Feature Flags & Variables

Feature flags are the foundation for testing, personalization, and rollout rules in FM. Through OpenFeature you evaluate them with typed client methods.

### Flag key format

- **Boolean reads:** the feature key alone — `client.getBooleanValue(key: "feature_key", defaultValue: false)`. A dotted key is accepted, and the text after the first dot is ignored.
- **String, integer, and double reads:** `featureKey.variableKey` — `client.getStringValue(key: "feature_key.variable_key", defaultValue: "default-value")`
- **One JSON variable:** `featureKey.variableKey` — `client.getObjectValue(key: "feature_key.colors", defaultValue: .structure([:]))`
- **Every variable on the flag:** `client.getObjectValue()` after setting context attribute `featureKey`, or `client.getObjectValue(key: "feature_key")`
- **Alternative for one typed value:** the feature key plus a `key` attribute on the evaluation context

The provider splits on the first dot, so a variable key may contain dots (`checkout.cta.text` reads feature `checkout`, variable `cta.text`). A dotted flag key wins over the context `key` attribute.

### Boolean

With no variable key, `getBooleanValue` returns whether the flag is enabled for the user. A resolved flag returns `isEnabled()`. It does not fall back to `defaultValue` just because the flag is off. `defaultValue` is used when evaluation fails.

```swift Swift
let isFlagEnabled = client.getBooleanValue(key: "feature_key", defaultValue: false)
```

### Variables

Fetch a variable with a dotted key or a `key` attribute. If the variable key is missing for a string, integer, or double read, the method returns `defaultValue` with `parseError`. If the variable is missing, the FM SDK returns the default you passed and the provider reports that value with no error code, as long as the type converts. If the type does not match, the method returns `defaultValue` with `typeMismatch`.

```swift Swift
let welcome = client.getStringValue(key: "feature_key.welcome", defaultValue: "Welcome!")
let maxRetries = client.getIntegerValue(key: "feature_key.max_retries", defaultValue: 3)
let discount = client.getDoubleValue(key: "feature_key.discount_rate", defaultValue: 0.0)
let theme = client.getObjectValue(key: "feature_key.colors", defaultValue: .structure([:]))
let allVariables = client.getObjectValue()
```

`getIntegerValue` accepts `Int64`, `Int`, or `Double` from the SDK and returns `Int64`. `getDoubleValue` accepts `Double`, `Int64`, or `Int` and returns `Double`. A value that cannot be converted returns `typeMismatch`.

`getObjectValue()` and `getObjectValue(key:)` return every variable on the flag as a `Value` list. Each item has `key`, `value`, `type`, and `id`. This is the same list as `GetFlag.getVariables()`. It is not one merged JSON object. A context attribute named `key` still selects that one JSON variable instead of the full list.

`getObjectValue()` reads the feature name from the context attribute `featureKey`. If that attribute is missing, the call returns an empty list and does not evaluate a flag.

<Callout icon="🚧" theme="warn">
  ### Note

  The flag must already be defined in the Wingify application. A boolean read for an unknown feature returns `false` from the flag result, not your default, and does not set an error code.
</Callout>

### Evaluation details

The `*Details` variants return the value plus `errorCode` and `errorMessage`. Evaluation methods never throw. This provider does not set `reason`.

`getObjectValue()` and `getObjectValue(key:)` return only the `Value`. Use `getObjectDetails(key:defaultValue:)` when you need the error code. Pass the feature key alone to get the full variable list from details.

```swift Swift
let details = client.getBooleanDetails(key: "feature_key", defaultValue: false)
let variables = client.getObjectDetails(key: "feature_key", defaultValue: .list([]))
```

| Scenario                                                           | Value                                                 | errorCode                    |
| ------------------------------------------------------------------ | ----------------------------------------------------- | ---------------------------- |
| Flag resolves, boolean read                                        | `flag.isEnabled()`                                    | —                            |
| String, integer, or double read without a variable key             | `defaultValue`                                        | `parseError`                 |
| Variable not found, and the default converts to the requested type | `defaultValue`                                        | —                            |
| Variable has a type that cannot be converted                       | `defaultValue`                                        | `typeMismatch`               |
| Object read with no variable key                                   | List of every variable (`key`, `value`, `type`, `id`) | —                            |
| `getObjectValue()` and context `featureKey` is missing             | Empty list                                            | —                            |
| Provider not ready                                                 | `defaultValue`                                        | `providerNotReady`           |
| No user id and device-ID fallback unavailable                      | `defaultValue`                                        | `targetingKeyMissing`        |
| Flag resolution times out or the SDK returns no flag               | `defaultValue`                                        | `general`                    |
| SDK initialization failed                                          | `defaultValue`                                        | `providerFatal` or `general` |

## Tracking Events

OpenFeature Swift 0.3 has no `client.track`. Track a metric on the Wingify FM client. The provider's instance is `WingifyFme.getInstance(accountId:sdkKey:)` after the provider initializes, or the instance you passed to `WingifyFMEProvider(wingify:)`.

```swift Swift
import Wingify_FME

let wingify = WingifyFme.getInstance(accountId: ACCOUNT_ID, sdkKey: SDK_KEY)
let user = WingifyUserContext(id: "unique_user_id", customVariables: [:])
wingify?.trackEvent(
    eventName: "purchase_completed",
    context: user,
    eventProperties: ["cartvalue": 10]
)
```

## FM APIs outside OpenFeature

`setAttribute` and `setAlias` are also FM calls. OpenFeature Swift 0.3 does not define them.

```swift Swift
import Wingify_FME

guard let wingify = WingifyFme.getInstance(accountId: ACCOUNT_ID, sdkKey: SDK_KEY) else {
    return
}
let user = WingifyUserContext(id: "unique_user_id", customVariables: [:])
wingify.setAttribute(attributes: ["userType": "paid"], context: user)
wingify.setAlias(from: user, to: "alias_user_id")
```

Aliasing requires `isAliasingEnabled: true`. A gateway is configured on `WingifyInitOptions` when you initialize Wingify yourself. The provider config does not include `gatewayService`.

## API Details

| API                                                                                                                  | Arguments                                                                             | Argument Description                                                                                                                                                           | API Description                                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `WingifyFMEProvider(config:providerOptions:)`                                                                        | `config: WingifyFMEProviderConfig`, `providerOptions: WingifyFMEProviderOptions`      | `sdkKey`: environment key. `accountId`: Wingify account ID. Other config fields match the parameter table. `providerOptions` sets the flag timeout and the device-id fallback. | Creates a provider that starts the Wingify SDK when OpenFeature calls `initialize()`.                                                                      |
| `WingifyFMEProvider(wingify:providerOptions:)`                                                                       | `wingify: WingifyFme`                                                                 | An already-initialized Wingify SDK client.                                                                                                                                     | Wraps an existing client. `initialize()` does not start the SDK again.                                                                                     |
| `OpenFeatureAPI.shared.setProvider(provider:)`                                                                       | `provider: WingifyFMEProvider`                                                        | The provider that will handle flag evaluations.                                                                                                                                | Registers the provider. Returns immediately; wait for `.ready` before evaluating.                                                                          |
| `OpenFeatureAPI.shared.setProviderAndWait(provider:)`                                                                | `provider: WingifyFMEProvider`                                                        | The provider that will handle flag evaluations.                                                                                                                                | Waits until `initialize()` finishes. Check `getProviderStatus()` after a failed init.                                                                      |
| `OpenFeatureAPI.shared.setEvaluationContext(evaluationContext:)` / `setEvaluationContextAndWait(evaluationContext:)` | `evaluationContext: EvaluationContext`                                                | User identity (`targetingKey`) and attributes (`key`, `featureKey`, `customVariables`, and other keys above).                                                                  | Sets the user context used by every later evaluation.                                                                                                      |
| `OpenFeatureAPI.shared.getClient()`                                                                                  | None                                                                                  |                                                                                                                                                                                | Returns the OpenFeature client used to evaluate flags.                                                                                                     |
| `client.getBooleanValue`                                                                                             | `key: String`, `defaultValue: Bool`                                                   | `key`: feature key. A dotted key is accepted and the variable portion is ignored. `defaultValue`: fallback when evaluation fails.                                              | Returns whether the flag is enabled.                                                                                                                       |
| `client.getStringValue`                                                                                              | `key: String`, `defaultValue: String`                                                 | Requires a variable key (`featureKey.variableKey` or context `key`).                                                                                                           | Returns a string variable, or `defaultValue` when the variable is missing, the key is missing, or the type does not match.                                 |
| `client.getIntegerValue`                                                                                             | `key: String`, `defaultValue: Int64`                                                  | Requires a variable key.                                                                                                                                                       | Returns an integer variable. `Int` and `Double` from the SDK are converted to `Int64`.                                                                     |
| `client.getDoubleValue`                                                                                              | `key: String`, `defaultValue: Double`                                                 | Requires a variable key.                                                                                                                                                       | Returns a double variable. `Int` and `Int64` from the SDK are converted to `Double`.                                                                       |
| `client.getObjectValue()`                                                                                            | None                                                                                  | Context attribute `featureKey` names the feature.                                                                                                                              | Returns every variable on that feature as a list. Each item has `key`, `value`, `type`, and `id`. Returns an empty list when `featureKey` is missing.      |
| `client.getObjectValue(key:)`                                                                                        | `key: String`                                                                         | Feature key only. Do not append a variable key.                                                                                                                                | Returns every variable on that feature as a list.                                                                                                          |
| `client.getObjectValue(key:defaultValue:)`                                                                           | `key: String`, `defaultValue: Value`                                                  | `featureKey.variableKey`, or context `key`, reads one JSON variable. The feature key alone returns every variable.                                                             | Returns one JSON variable, or every variable when no variable key is given.                                                                                |
| `WingifyFme.trackEvent`                                                                                              | `eventName: String`, `context: WingifyUserContext`, `eventProperties: [String: Any]?` | `eventName`: event name configured in FM. `eventProperties`: optional properties.                                                                                              | Tracks a metric conversion. OpenFeature Swift 0.3 has no `client.track`.                                                                                   |
| `WingifyFme.getInstance(accountId:sdkKey:)`                                                                          | `accountId: Int?`, `sdkKey: String?`                                                  | The account and SDK key used to initialize.                                                                                                                                    | Returns the underlying `WingifyFme` client for FM APIs OpenFeature does not define (`trackEvent`, `setAttribute`, `setAlias`). Nil until the SDK is ready. |

The FM SDK code is available in various languages on GitHub. All the SDKs published under Wingify Organization on GitHub are licensed under Apache 2.0 License (c) Wingify Software Pvt. Ltd. 2026.

## Links

### GitHub Repo

[https://github.com/wingify/wingify-openfeature-provider-ios](https://github.com/wingify/wingify-openfeature-provider-ios)

### OpenFeature Ecosystem

[https://openfeature.dev/ecosystem](https://openfeature.dev/ecosystem)

### OpenFeature Docs

[https://openfeature.dev/docs/reference/technologies/client/swift/](https://openfeature.dev/docs/reference/technologies/client/swift/)

- [FM iOS Installation](https://developers.wingify.com/v3/docs/fme-ios-install)
- [FM iOS Initialization](https://developers.wingify.com/v3/docs/fme-ios-initialization)
- [FM iOS User Context](https://developers.wingify.com/v3/docs/fme-ios-context)
- [FM iOS Feature Flags](https://developers.wingify.com/v3/docs/fme-ios-flags)
- [FM iOS Metrics Tracking](https://developers.wingify.com/v3/docs/fme-ios-metrics)
- [FM iOS Attributes](https://developers.wingify.com/v3/docs/fme-ios-attributes)
- [Logging](https://developers.wingify.com/v3/docs/fme-ios-logging)
- [Storage](https://developers.wingify.com/v3/docs/fme-ios-storage)
- [Integrations](https://developers.wingify.com/v3/docs/fme-ios-integrations)
- [Event Batching](https://developers.wingify.com/v3/docs/fme-ios-event-batching)
- [Cache Settings](https://developers.wingify.com/v3/docs/fme-ios-cache-setting)

### Source Code

| Language | Repository                                                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------------------------------- |
| iOS      | [https://github.com/wingify/wingify-openfeature-provider-ios](https://github.com/wingify/wingify-openfeature-provider-ios) |
