---
title: Decision API
excerpt: Using the Gateway Service as a Decision API
deprecated: false
hidden: true
metadata:
  robots: index
---
### When might this be needed

* When the tech stack is not supported by any of our SDKs, calling an API to get the decision of a flag
* When an explicit API mechanism is required, like when requiring server side decisioning while being on a third party environment like SFCC, or when calling from a Lambda function with Gateway running on an EC2 instance

### Setup

[Setup the Gateway service](https://developers.wingify.com/v2/docs/gateway-service)

### API Endpoints

The Gateway Service exposes these main endpoints. These endpoints can be used when directly accessing the Gateway Service without using any of Wingify's SDKs:

### 1. GetFlag

* **Endpoint**: `POST /server-side/getFlag`
* **Purpose**: Retrieve feature flag status and variables
* **Usage**: Use this endpoint to check if a feature is enabled for a user and retrieve associated variables.

**Request Example:**

```curl
curl --location 'localhost:8000/server-side/getFlag' \
--header 'Content-Type: application/json' \
--data '{
    "featureKey": "your_feature_key",
    "id": "user_id",
    "ipAddress": "visitor_ip_address",
    "userAgent": "visitor_user_agent",
    "customVariables": {
        "key": "value"
    }
}'
```

**Response Example:**

```json
{
    "isEnabled": true,
    "variables": [
        {
            "value": "variable_value",
            "type": "variable_data_type",
            "key": "variable_key",
            "id": 1
        }
    ]
}
```

Note: `featureKey` and `userId` are required parameters.

### 2. TrackEvent

* **Endpoint**: `POST /server-side/trackEvent`
* **Purpose**: Track custom events
* **Usage**: Use this endpoint to record user actions or conversions.

**Request Example:**

```curl
curl --location 'localhost:8000/server-side/trackEvent' \
--header 'Content-Type: application/json' \
--data '{
    "eventName": "event_name",
    "id": "user_id",
    "eventProperties": {
        "event_property_key": "event_property_value"
    }
}'
```

**Response Example:**

```json
{
    "event_name": true
}
```

Note: `eventName` and `userId` are required parameters.

### 3. SetAttribute

* **Endpoint**: `POST /server-side/setAttribute`
* **Purpose**: Set custom user attributes
* **Usage**: Use this endpoint to update user properties that may affect feature flag evaluations.

**Request Example:**

```curl
curl --location 'localhost:8000/server-side/setAttribute' \
--header 'Content-Type: application/json' \
--data '{
    "id": "user_id",
    "attributeKey": "attribute_key",
    "attributeValue": "attribute_value"
}'
```

Note: All three parameters are required. The setAttribute API always returns a 200 status code and an empty response.
