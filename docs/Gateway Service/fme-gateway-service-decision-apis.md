---
title: Decision API
excerpt: Using the Gateway Service as a Decision API
deprecated: false
hidden: true
metadata:
  robots: index
---
### When might this be needed

* When the tech stack is not supported by any of our SDKs
* When an explicit API mechanism is required
  * server side decisioning is required while being on a third party environment like SFCC
  * calling from a Lambda function with Gateway service running on an EC2 instance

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

### Flow Diagram

```mermaid
sequenceDiagram
      autonumber
      participant C as Client
      participant E as Express app<br/>(index.js)
      participant R as Route handler<br/>(getFlag / trackEvent / setAttribute)
      participant ENR as MaxMind + UserAgentParser
      participant H as SDKHelper (singleton)
      participant SDK as vwo-fme-node-sdk<br/>(black box)

      C->>E: POST /server-side/{getFlag | trackEvent | setAttribute}<br/>?accountId&sdkKey + JSON body
      E->>R: express.json() → route to router

      R->>R: Read body fields (id + endpoint-specific)<br/>accountId/sdkKey from query, else env ACCOUNT_ID / SDK_KEY

      opt getFlag only (if ipAddress / userAgent present)
          R->>ENR: lookUpLocation(ipAddress), parseUserAgent(userAgent)
          ENR-->>R: location, UA info → context._vwo
      end

      R->>R: Build context { id, ... }

      R->>H: getOrCreateInstance(accountId, sdkKey)
      alt instanceMap has "accountId-sdkKey"
          H-->>R: cached VWO client
      else first request for this account/key
          H->>SDK: init({ accountId, sdkKey, logger })
          SDK-->>H: VWO client
          H->>H: instanceMap[key] = client
          H-->>R: VWO client
      end

      R->>SDK: getFlag(featureKey, ctx) | trackEvent(eventName, ctx, props?) | setAttribute(key, value, ctx)
      SDK-->>R: result

      alt success
          R-->>C: 200 · getFlag → { isEnabled, variables }<br/>trackEvent → SDK response · setAttribute → empty body
      else any exception
          R->>R: LoggerService.error(ERROR_IN_GATEWAY_ROUTE)
          R-->>C: 500 HttpResponse.ERROR
      end
```

<br />

```mermaid
sequenceDiagram
    autonumber
    participant App as Customer Application
    participant Gateway as Gateway Service
    participant Route as GetFlag API
    participant Helper as SDK Helper (singleton)
    participant SDK as Wingify FME SDK <br>(black-box)

    App->>Gateway: POST /server-side/getFlag
    Gateway->>Route: Process request

    Route->>Route: Validate request parameters
    Route->>Route: Extract accountId, sdkKey,<br/>featureKey and userId

    opt IP address / User Agent available
        Route->>Route: Enrich user context
    end

    Route->>Helper: Get SDK instance

    alt SDK instance exists
        Helper-->>Route: Return existing instance
    else SDK instance does not exist
        Helper->>SDK: Initialize SDK
        SDK-->>Helper: Initialized client
        Helper-->>Route: Return client
    end

    Route->>SDK: getFlag(featureKey, context)
    SDK->>SDK: Evaluate feature flag
    SDK-->>Route: Return flag decision and variables

    Route-->>Gateway: Decision result
    Gateway-->>App: HTTP 200 + JSON response
```
