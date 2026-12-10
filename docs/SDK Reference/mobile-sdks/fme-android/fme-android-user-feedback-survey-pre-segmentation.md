---
title: User Feedback Survey Pre-Segmentation
excerpt: Target Feature Management rules based on how visitors interacted with a survey
deprecated: false
hidden: true
metadata:
  robots: index
---
The Wingify FM Android SDK can apply **User Feedback Survey** audience rules during on-device pre-segmentation on `getFlag()` and `getFlags()`. Configure those rules in the Wingify application. You do not add survey keys in application code.

In the dashboard, this condition type is labeled **User Feedback Survey**.

Surveys are shown and stored by **Wingify Insights Mobile SDK**. FM only evaluates the linked user against campaign segments.

## Requirements

- Complete Insights + FM session linking and Insights initialization before using User Feedback Survey pre-segmentation
- Same `USER_ID` in Insights and FM user context (`WingifyUserContext.id`)
- FM initialized with application `Context`
- Insights session recording started, and surveys launched as needed

## Enable User Feedback Survey pre-segmentation in FM

1. In the dashboard, open the rule’s targeting and add a **User Feedback Survey** condition.<br />
   <Image src="https://files.readme.io/5a86d83094fb15e7cb3215c7b35c01af1bafe2a11dc98823f46749b524e18beb-image1.png" width="700px" />


2. Pick the survey, the question (if the event is question-scoped), and the event shown in the UI.

3. If the event includes a response (for example Answered / submitted), choose the answer to match, or choose any answer.

## Usage

### Launching a User Feedback Survey

Call Insights `trackEvent` after Insights `vwoInitSuccess`. The trigger name must match the survey in the Wingify application.

```kotlin Kotlin
val sdkManager = VWOInsights.getSurveySdkManager(context)
sdkManager.trackEvent("event_name")
```
```java Java
SdkManager sdkManager = VWOInsights.getSurveySdkManager(context);
sdkManager.trackEvent("event_name");
```

Optional event properties:

```kotlin Kotlin
val sdkManager = VWOInsights.getSurveySdkManager(context)
val properties = mapOf(
    "product_id" to "SKU123",
    "amount" to 99.99
)
sdkManager.trackEvent("purchase_completed", properties)
```
```java Java
SdkManager sdkManager = VWOInsights.getSurveySdkManager(context);
Map<String, Object> properties = new HashMap<>();
properties.put("product_id", "SKU123");
properties.put("amount", 99.99);
sdkManager.trackEvent("purchase_completed", properties);
```

### Evaluating flags

After Insights is linked and the user may have completed a survey, evaluate flags with the same `USER_ID`. User Feedback Survey audience rules from the Wingify application are applied during this call.

```kotlin Kotlin
import com.wingify.interfaces.IWingifyListener
import com.wingify.models.user.GetFlag
import com.wingify.models.user.WingifyUserContext

val userContext = WingifyUserContext()
userContext.id = USER_ID

wingifyClient.getFlag("feature_key", userContext, object : IWingifyListener {
    override fun onSuccess(data: Any) {
        val flag = data as? GetFlag
        val isFlagEnabled = flag?.isEnabled()
        val variable = flag?.getVariable("variable_key", "default-value")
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

WingifyUserContext userContext = new WingifyUserContext();
userContext.setId(USER_ID);

wingifyClient.getFlag("feature_key", userContext, new IWingifyListener() {
    public void onSuccess(Object data) {
        GetFlag flag = (GetFlag) data;
        boolean isFlagEnabled = flag != null && flag.isEnabled();
        Object variable = flag != null
            ? flag.getVariable("variable_key", "default-value")
            : "default-value";
    }

    public void onFailure(@NonNull String message) {
        // Log the message
    }
});
```

<Callout icon="🚧" theme="warn">
  ### Note

  The flag must already be defined in the Wingify application. Otherwise `isEnabled()` returns false. Call FM `trackEvent` only after `getFlag`.
</Callout>

## Related

| Topic                         | Link                                                                                                       |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Insights + FM session linking | [Wingify Insights Mobile](https://developers.wingify.com/v3/docs/fme-integrations-vwo-insights-mobile)     |
| Insights initialization       | [Insights initialization](https://developers.wingify.com/reference/mobile-insights-android-initialization) |
| FM install                    | [Installing the SDK](https://developers.wingify.com/v3/docs/fme-android-install)                           |
| FM initialization             | [Initialization](https://developers.wingify.com/v3/docs/fme-android-initialization)                        |
| User Feedback Survey triggers | [Surveys - Android](https://developers.wingify.com/reference/surveys-android)                              |
| `getFlag`                     | [Feature Flags & Variables](https://developers.wingify.com/v3/docs/fme-android-flags)                      |
| FM `trackEvent`               | [Metrics Tracking](https://developers.wingify.com/v3/docs/fme-android-metrics)                             |
