---
title: User Context
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: fme-node-flags
      title: Feature Flags
---
The **user context** serves as a unique identifier for individual users and plays a critical role in ensuring **consistent feature rollouts** across sessions and devices. Typically represented as a **object**, the user context includes an _id_ key that uniquely identifies the user.

In addition to the user ID, the context can incorporate various **_attributes_** to support advanced targeting and segmentation strategies. These may include:

- **custom-variables**: User-specific data points for personalized experiences.
- **user-agent**: Information about the user's device, browser, or operating system.
- **ip-address**: Location-based data to enable geo-targeting.

By leveraging these attributes, organizations can deliver **precisely targeted features**, maintain **personalization consistency**, and **conduct granular experimentation** for improved user engagement and performance analysis.

> 📘 Important Note
>
> The **user context attributes** differ from the attributes set using the **_setAttribute_** API.
>
> - **User Context Attributes**: Primarily used for **targeting purposes** during feature rollouts and experimentation. These attributes help determine which users are eligible for specific features or variations.
> - **_setAttribute_ API Attributes**: Specifically designed for **post-segmentation analysis**, allowing you to segment and analyze experiment results based on defined user characteristics.

> 🚧 Current Limitation
>
> Wingify **does not support** using **user context attributes** directly as **post-segmentation filters** in the reporting section of Wingify applications. For post-segmentation, it is recommended to rely on attributes set via the _setAttribute_ API.

## Usage

```node
// Define the user context object to identify and provide user-specific details
const userContext = {
  id: 'unique_user_id',
  customVariables: { age: 25, location: 'US' },
  userAgent:
    'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Safari/537.36',
  ipAddress: '1.1.1.1',
  bucketingSeed: 'custom_seed_value',
  hasConsented: true
};

// The same user context can be used across different APIs. For example -

// Returns a flag object which can be used to get flag's status or variable(s)
const flag = await wingifyClient.getFlag('feature_key', userContext);

// Track a metric conversion for the specified event-name
wingifyClient.trackEvent('event-name', userContext);

// Send a user attribute to Wingify
wingifyClient.setAttribute('attribute-name', 'attribute-value', userContext);
```

## User Context keys

| Paramter                            | Type    | Description                                                                                                                                                                                                                                                          |
| :---------------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **id**<br />_Required_              | String  | Unique user ID for the current user. 'id' is the only required property in userContext. This ID should be a unique identifier for the current user which you need to pass to Wingify. [Read more here](https://developers.wingify.com/v3/docs/user-id-management)  . |
| **userAgent**<br />_Optional_       | String  | The userAgent object for the current user, can be used for targeting & segmentation.                                                                                                                                                                                 |
| **ipAddress**<br />_Optional_       | String  | IP Address of the current user, can be used for targeting & segmentation.                                                                                                                                                                                            |
| **customVariables**<br />_Optional_ | Object  | Any additional details of the current user that you want to push to Wingify can be added here as key-value pairs, can be used for targeting & pre-segmentation.                                                                                                      |
| **bucketingSeed**<br />_Optional_   | String  | A custom seed value to be used for bucketing the user. If provided, this value will be used as the bucketing ID instead of the user ID.                                                                                                                              |
| **hasConsented**<br />_Optional_    | Boolean | Whether this user has agreed to send data to Wingify. Pass false to skip flag decisions and user events for this user. Defaults to true.                                                                                                                             |

> 📘 Note
>
> You need to pass [Gateway Service]() configuration while initializing the SDK for targeting (pre-segmentation using user-agent or IP-address-related segments).
