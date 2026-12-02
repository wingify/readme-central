---
title: Delete Soon
deprecated: false
hidden: true
metadata:
  robots: index
---
Web Experimentation as Pre-Seg

```mermaid
flowchart TD
  subgraph Dashboard["VWO dashboard"]
    A["Configure a feature segmentation rule"]
    B["Target or exclude a Web Experimentation campaign"]
    A --> B
  end

  subgraph Application["Your application"]
    C["Read the visitor's campaign and variation assignment"]
    D["Add the assignment to platformVariables.webTestingCampaigns"]
    E["Call getFlag(featureKey, context)"]
    C --> D --> E
  end

  B --> C
  E --> F{"Does the assignment match the segmentation rule?"}
  F -- "Yes" --> G["Feature included"]
  F -- "No, missing, or unmatched" --> H["Feature excluded"]
```

<br />

<br />

## Part 1: Enable Panic Mode

```mermaid
flowchart TD
  A["1. Account owner turns ON Panic Mode\nin Wingify dashboard"]
  B["2. Wingify backend flags the account\nas in Panic Mode"]
  C["3. Connected SDK instances detect\nPanic Mode is active"]

  A --> B --> C
```

## Part 2: SDK behavior and recovery

```mermaid
flowchart TD
  D["4. Flag evaluations & tracking calls\nshort-circuit to safe defaults"]
  E["5. SDK checks in quietly with Wingify\nin the background"]
  F["6. SDK resumes normal evaluation\n(Force Refresh pulls the latest settings — see Part 2)"]

  D --> E
  E -- "Panic Mode still ON" --> D
  E -- "Panic Mode turned OFF" --> F
```

<br />

### Force Refresh

```mermaid
flowchart TD
A["Urgent change on Wingify dashboard"] --> B["Wingify sends refresh signal to connected SDK instances"]

B --> C["SDK fetches latest settings *immediately*, without waiting for next poll"]

C --> D["SDK's local configuration\nis now fully up to date"]

D --> E["getFlag() calls continue using the refreshed configuration"]

```

## **Rule Evaluation**

```mermaid
flowchart TD
  A["getFlag() called for a user"] --> C{"In an active<br/>holdout?"}

  C -- "Yes" --> H["Feature OFF<br/>(excluded from experimentation)"]
  C -- "No" --> D{"Rollout rule(s)<br/>configured and matched?"}

  D -- "No rollout rules" --> E{"Evaluate A/B testing<br/>and personalize rules"}
  D -- "Matched and in traffic %" --> E
  D -- "No match or out of traffic %" --> H2["Feature OFF"]

  E -- "Rule matched" --> F["Allocate traffic /<br/>assign variation"]
  E -- "No rule matched" --> H3["Feature OFF"]
  F --> Z2["Return final<br/>variation and feature state"]
```

<br />

# Force User To Rollout

```mermaid
flowchart TD
  subgraph Dashboard["Wingify dashboard"]
    A["Open Rollout or Personalize rule"]
    B["Enable Forced users"]
    C["Add userIds: force-in list (+ force-off list for Rollout)"]
    A --> B --> C
  end

  subgraph Application["Your application"]
    D["Build user context with id"]
    E["Call getFlag(featureKey, context)"]
    D --> E
  end

  C --> D
  E --> F{"Rollout only: is context.id on the force-off list?"}
  F -- "Yes" --> G["Rule skipped for this user"]
  F -- "No" --> H{"Is context.id on the force-in list?"}
  H -- "Yes" --> I["User receives the rule's variation, traffic allocation ignored"]
  H -- "No" --> J["Normal traffic-allocation evaluation applies"]

```

<br />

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
