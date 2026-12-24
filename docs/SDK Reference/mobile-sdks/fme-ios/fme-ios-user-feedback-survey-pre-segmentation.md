---
title: User Feedback Survey Pre-Segmentation
deprecated: false
hidden: false
metadata:
  robots: index
---
# User Feedback Survey Pre-Segmentation

Target Feature Management rules based on how visitors interacted with a survey

The Wingify FM iOS SDK can apply User Feedback Survey audience rules during on-device pre-segmentation on `getFlag()` and `getFlags()`. Configure those rules in the Wingify application. You do not add survey keys in application code.<br />In the dashboard, this condition type is labeled **User Feedback Survey**.<br />Surveys are shown and stored by Wingify Insights Mobile SDK. FM only evaluates the linked user against campaign segments.

## Requirements

- Complete Insights + FM session linking and Insights initialization before using User Feedback Survey pre-segmentation
- Same `USER_ID` in Insights and FM user context (`WingifyUserContext.id`)
- FM initialized
- Insights session recording started, and surveys launched as needed

## Enable User Feedback Survey pre-segmentation in FM

1. In the dashboard, open the rule’s targeting and add a User Feedback Survey condition.

   ![](https://files.readme.io/1b5d6cbc365a7512f542512d5cdad91f5f80c88b55ce9c06e4488c3aeeb72ee4-pulse_pre_seg.png)

2. Pick the survey, the question (if the event is question-scoped), and the event shown in the UI.

3. If the event includes a response (for example Answered / submitted), choose the answer to match, or choose any answer.

## Usage

### Launching a User Feedback Survey

Call Insights `trackEvent` after Insights initialization succeeds. The trigger name must match the survey in the Wingify application.

```swift
let surveySDK = Wingify.getSurveyManager()
surveySDK.trackEvent(eventName: "event_name")
```

Optional event properties:

```swift
let surveySDK = Wingify.getSurveyManager()
surveySDK.trackEvent(
    eventName: "purchase_completed",
    properties: [
        "product_id": "SKU123",
        "amount": 99.99
    ],
    viewController: self
)
```

### Evaluating flags

After Insights is linked and the user may have completed a survey, evaluate flags with the same `USER_ID`. User Feedback Survey audience rules from the Wingify application are applied during this call.

```swift
import Wingify_FME

let userContext = WingifyUserContext(id: USER_ID)

WingifyFme.getFlag(featureKey: "feature_key", context: userContext, completion: { flag in
    let isFlagEnabled = flag.isEnabled()
    let variable = flag.getVariable(key: "variable_key", defaultValue: "default-value")
})
```

> **Note**
>
> The flag must already be defined in the Wingify application. Otherwise `isEnabled()` returns `false`. Call FM `trackEvent` only after `getFlag`.

## Related

| Topic                         | Link                                                                                                      |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| Insights + FM session linking | [Wingify Insights Mobile](https://developers.wingify.com/v3/docs/fme-integrations-vwo-insights-mobile)    |
| Insights initialization       | [Insights initialization](https://developers.wingify.com/v3/reference/mobile-insights-ios-initialization) |
| FM install                    | [Installing the SDK](https://developers.wingify.com/v3/docs/fme-ios-install)                              |
| FM initialization             | [Initialization](https://developers.wingify.com/v3/docs/fme-ios-initialization)                           |
| User Feedback Survey triggers | [Surveys - iOS](https://developers.wingify.com/v3/reference/surveys-ios)                                  |
| getFlag                       | [Feature Flags & Variables](https://developers.wingify.com/v3/docs/fme-ios-flags)                         |
| FM trackEvent                 | [Metrics Tracking](https://developers.wingify.com/v3/docs/fme-ios-metrics)                                |