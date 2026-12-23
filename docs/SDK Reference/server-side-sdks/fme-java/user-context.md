---
title: User Context
deprecated: false
hidden: true
metadata:
  robots: index
---
The **user context** serves as a unique identifier for individual users and plays a critical role in ensuring **consistent feature rollouts** across sessions and devices. Typically represented as an **object**, the user context includes an _id_ key that uniquely identifies the user.

In addition to the user ID, the context can incorporate various **attributes** to support advanced targeting and segmentation strategies. These may include:

- **custom-variables**: User-specific data points for personalized experiences.
- **custom-attributes**: Context keys that can decide targeting and also appear as filters in reports.
- **user-agent**: Information about the user's device, browser, or operating system.
- **ip-address**: Location-based data to enable geo-targeting.

By leveraging these attributes, organizations can deliver **precisely targeted features**, maintain **personalization consistency**, and **conduct granular experimentation** for improved user engagement and performance analysis.

<Callout icon="📘" theme="info">
  ### Important Note

  The **user context attributes** differ from the attributes set using the **_setAttribute_** API.

  * **Custom variables (**`customVariables`**)**: Used for **targeting and pre-segmentation**. They are not sent as report filters unless you list the key in `postSegmentationVariables`, or send the same value with _setAttribute_.
  * **Custom attributes (**`customAttributes`**)**: Context keys used for **targeting**, and sent as **report filters** on variation-shown, holdout, and Impact Analysis events. Create each key in the Wingify application first. The name you pass must match that key exactly.
  * **_setAttribute_ API Attributes**: Designed for **post-segmentation analysis**. Use this when you need the attribute stored even if `getFlag` does not send a report event.
</Callout>

<Callout icon="🚧" theme="warn">
  ### Current Limitation

  Custom variables on the user context are **not** sent as post-segmentation filters by default. To use a custom variable as a report filter, list its key in `postSegmentationVariables`, or send it with the _setAttribute_ API.

  Custom attributes are sent on report events from `getFlag`. If you need the attribute stored even when no report event is sent, use _setAttribute_.
</Callout>

## Usage

```java
import com.wingify.models.user.GetFlag;
import com.wingify.models.user.WingifyUserContext;

import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

// Define the user context object to identify and provide user-specific details
WingifyUserContext userContext = new WingifyUserContext();

// Set User ID - mandatory
userContext.setId("user-id");

// Set IP Address
userContext.setIpAddress("1.1.1.1");

// Set User Agent
userContext.setUserAgent("visitor_user_agent");

// Set Custom Variables
Map<String, Object> customVariables = new HashMap<>();
customVariables.put("age", 25);
customVariables.put("location", "US");
userContext.setCustomVariables(customVariables);

// Set Custom Attributes (context keys)
// Keys must already exist as custom attributes in the Wingify application.
Map<String, Object> customAttributes = new HashMap<>();
customAttributes.put("plan", "premium");
customAttributes.put("subscription_status", "paid");
userContext.setCustomAttributes(customAttributes);

// Send selected custom variable keys as report filters
userContext.setPostSegmentationVariables(Arrays.asList("age"));

// Set Custom Bucketing Seed - optional
userContext.setBucketingSeed("your-bucketing-seed");

// The same user context can be used across different APIs. For example -

// Returns a flag object which can be used to get flag's status or variable(s)
GetFlag flag = wingifyClient.getFlag("feature_key", userContext);

// Track a metric conversion for the specified event-name
wingifyClient.trackEvent("event_name", userContext);

// Send a user attribute to Wingify
wingifyClient.setAttribute("attribute_key", "attribute_value", userContext);
```

## User Context keys

| Parameter                                     | Type   | Description                                                                                                                                                                                                                                                            |
| :-------------------------------------------- | :----- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **id**<br />_Required_                        | String | Unique user ID for the current user. `id` is the only required property in userContext. This ID should be a unique identifier for the current user which you need to pass to Wingify. [Read more here](https://developers.wingify.com/v3/docs/fme-user-id-management). |
| **userAgent**<br />_Optional_                 | String | The userAgent object for the current user, can be used for targeting & segmentation.                                                                                                                                                                                   |
| **ipAddress**<br />_Optional_                 | String | IP Address of the current user, can be used for targeting & segmentation.                                                                                                                                                                                              |
| **customVariables**<br />_Optional_           | Object | Any additional details of the current user that you want to push to Wingify can be added here as key-value pairs, can be used for targeting & pre-segmentation.                                                                                                        |
| **customAttributes**<br />_Optional_          | Object | Context keys for the current user. Each key must match a custom attribute created in the Wingify application. Used for targeting with the same operators as custom variables, and sent as report filters on variation-shown, holdout, and Impact Analysis events.      |
| **postSegmentationVariables**<br />_Optional_ | Array  | Custom variable keys to send as visitor properties on the report event. Values are read from custom variables first, then custom attributes.                                                                                                                           |
| **bucketingSeed**<br />_Optional_             | String | A custom seed value to be used for bucketing the user. If provided, this value will be used as the bucketing ID instead of the user ID.                                                                                                                                |

<Callout icon="📘" theme="info">
  ### Note

  You need to pass [Gateway Service](https://developers.wingify.com/v3/docs/gateway-service) configuration while initializing the SDK for targeting (pre-segmentation using user-agent or IP-address-related segments).

  Pass the same user context, including custom attributes, on every `getFlag` call for that user. The SDK does not store context key values.

  See [Attributes](https://developers.wingify.com/v3/docs/fme-java-attributes) for the _setAttribute_ API.
</Callout>
