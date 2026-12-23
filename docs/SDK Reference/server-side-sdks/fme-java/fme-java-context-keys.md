---
title: Context Keys
deprecated: false
hidden: true
metadata:
  robots: index
---
Target Feature Management rules based on account custom attributes, and use the same values as report filters.

The Wingify FM Java SDK can apply custom attribute audience rules during pre-segmentation on `getFlag()`. Configure those rules in the Wingify application. Pass the matching keys on the user context as `customAttributes`. You do not add a separate targeting call in application code.

In the dashboard, these keys are created as custom attributes. Custom attributes are passed on the user context. FM evaluates them during flag evaluation, and sends the values with the report impression so they can be used as report filters.

## Requirements

- Create each custom attribute in the Wingify application before using it in targeting
- Same key name in `WingifyUserContext` `customAttributes` as the custom attribute in the Wingify application
- FM initialized
- Pass `customAttributes` on the same user context used for `getFlag()`

## Enable Context Keys in FM

1. In the dashboard, create the custom attributes you want to use for targeting and reports.
2. Open the rule’s targeting and add a custom attribute condition.
3. Pick the attribute, the operator, and the value to match.
4. If the rule also uses a custom variable, the user must match every condition required by that rule. An `AND` rule needs both. An `OR` rule matches if either condition matches.

## Usage

### Passing context keys

Pass the keys when you create the user context. The key names must match the custom attributes in the Wingify application.

```java
import com.wingify.models.user.WingifyUserContext;

import java.util.HashMap;
import java.util.Map;

Map<String, Object> customVariables = new HashMap<>();
customVariables.put("cus_variable_name", "cus_variable_value");

Map<String, Object> customAttributes = new HashMap<>();
customAttributes.put("cus_attr_name", "cus_attribute_value");

WingifyUserContext userContext = new WingifyUserContext();
userContext.setId(USER_ID);
userContext.setCustomVariables(customVariables);
userContext.setCustomAttributes(customAttributes);
```

You can pass `customAttributes` together with `customVariables`. Custom variables stay on `customVariables`. Account custom attributes go on `customAttributes`.

```java
Map<String, Object> customVariables = new HashMap<>();
customVariables.put("age", 25);
customVariables.put("location", "US");

Map<String, Object> customAttributes = new HashMap<>();
customAttributes.put("plan", "premium");
customAttributes.put("subscription_status", "paid");

WingifyUserContext userContext = new WingifyUserContext();
userContext.setId(USER_ID);
userContext.setCustomVariables(customVariables);
userContext.setCustomAttributes(customAttributes);
```

### Evaluating flags

After the custom attributes are configured, evaluate flags with the same user context. Custom attribute audience rules from the Wingify application are applied during this call. The SDK sends the custom attributes with the report impression.

```java
import com.wingify.models.user.GetFlag;
import com.wingify.models.user.WingifyUserContext;

import java.util.HashMap;
import java.util.Map;

Map<String, Object> customAttributes = new HashMap<>();
customAttributes.put("cus_attr_name", "cus_attribute_value");

WingifyUserContext userContext = new WingifyUserContext();
userContext.setId(USER_ID);
userContext.setCustomAttributes(customAttributes);

GetFlag flag = wingifyClient.getFlag("feature_key", userContext);
Boolean isFlagEnabled = flag.isEnabled();
String variable = (String) flag.getVariable("variable_key", "default-value");
```

## Notes

The flag must already be defined in the Wingify application. Otherwise `isEnabled()` returns false. Call FM `trackEvent` only after `getFlag`.

- Create each key in the Wingify application first. The name you pass must match that key exactly.
- You can pass only the keys you have for that user. A missing key does not drop the others. A targeting rule that needs the missing key will not match that user.
- Unlike `customVariables`, custom attributes are sent automatically for post-segmentation. You do not need `postSegmentationVariables` for these keys.
- Custom attributes are sent on variation-shown events when the user qualifies or is forced to a variation. They are also sent on holdout events for both in holdout and not in holdout, and on Impact Analysis events for both Flag On and Flag Off.
- If the same key is present in both `customVariables` and `customAttributes`, the report event sends the custom variable value.
- The SDK does not store these values. Pass them every time you build the user context.
- If you need an attribute stored even when no report event is sent, use [`setAttribute`](https://developers.wingify.com/v3/docs/fme-java-attributes).
