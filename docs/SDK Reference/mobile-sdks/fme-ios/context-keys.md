---
title: Context Keys
deprecated: false
hidden: true
metadata:
  robots: index
---
Target Feature Management rules based on account custom attributes, and use the same values as report filters<br />The Wingify FM iOS SDK can apply custom attribute audience rules during on-device pre-segmentation on \`getFlag()\` and \`getFlags()\`. Configure those rules in the Wingify application. Pass the matching keys on the user context as \`customAttributes\`. You do not add a separate targeting call in application code.<br />In the dashboard, these keys are created as custom attributes.<br />Custom attributes are passed on the user context. FM evaluates them during flag evaluation, and sends the validated values with the variation-shown impression so they can be used as report filters.

## Requirements

* Create each custom attribute in the Wingify application before using it in targeting
* Same key name in WingifyUserContext.customAttributes as the custom attribute in the Wingify application
* FM initialized
* Pass customAttributes on the same user context used for getFlag() and getFlags()

## Enable Context Keys in FM

1. In the dashboard, create the custom attributes you want to use for targeting and reports.
2. Open the rule’s targeting and add a custom attribute condition.
3. Pick the attribute, the operator, and the value to match.
4. If the rule also uses a custom variable, the user must match both conditions.

## Usage

Passing context keys<br />Pass the keys when you create the user context. The key names must match the custom attributes in the Wingify application.

```swift
let userContext = WingifyUserContext(
    id: USER_ID,
    customVariables: ["cus_variable_name": "cus_variable_value"],
    customAttributes: ["cus_attr_name": "cus_attribute_value"]
)
```

You can pass \`customAttributes\` together with \`customVariables\`. Custom variables stay on \`customVariables\`. Account custom attributes go on \`customAttributes\`.

```swift
let customVariables: [String: Any] = ["age": 25, "location": "US"]
let customAttributes: [String: Any] = [
    "plan": "premium",
    "subscription_status": "paid"
]

let userContext = WingifyUserContext(
    id: USER_ID,
    customVariables: customVariables,
    customAttributes: customAttributes
)
```

Evaluating flags<br />After the custom attributes are configured, evaluate flags with the same user context. Custom attribute audience rules from the Wingify application are applied during this call. When a variation is shown, the SDK sends the validated custom attributes with the impression.

```swift
import Wingify_FME

let userContext = WingifyUserContext(
    id: USER_ID,
    customVariables: [:],
    customAttributes: ["cus_attr_name": "cus_attribute_value"]
)

WingifyFme.getFlag(featureKey: "feature_key", context: userContext, completion: { flag in
    let isFlagEnabled = flag.isEnabled()
    let variable = flag.getVariable(key: "variable_key", defaultValue: "default-value")
})
```

Notes<br />The flag must already be defined in the Wingify application. Otherwise \`isEnabled()\` returns false. Call FM \`trackEvent\` only after \`getFlag\`.

* A key that is not created in the Wingify application is ignored. The SDK logs a warning and continues with the keys that match.
* You can pass only the keys you have for that user. A missing key does not drop the others. A targeting rule that needs the missing key will not match that user.
* Unlike customVariables, validated custom attributes are sent automatically for post-segmentation when a variation is shown. You do not need postSegmentationVariables for these keys.
* If you need an attribute stored even when no variation is shown, use setAttribute.

## Related

| Topic             | Link                                                                              |
| :---------------- | :-------------------------------------------------------------------------------- |
| User context      | [User Context](https://developers.wingify.com/v3/docs/fme-ios-context)            |
| FM install        | [Installing the SDK](https://developers.wingify.com/v3/docs/fme-ios-install)      |
| FM initialization | [Initialization](https://developers.wingify.com/v3/docs/fme-ios-initialization)   |
| getFlag           | [Feature Flags & Variables](https://developers.wingify.com/v3/docs/fme-ios-flags) |
| setAttribute      | [Attributes](https://developers.wingify.com/v3/docs/fme-ios-attributes)           |
| FM trackEvent     | [Metrics Tracking](https://developers.wingify.com/v3/docs/fme-ios-metrics)        |
