---
title: Node Provider
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## Get Started

OpenFeature is a common way to read feature flags in your app. A provider connects OpenFeature to your flag tool.

This Wingify OpenFeature Provider for Node lets server apps use Wingify Feature Management through the OpenFeature Server SDK.

You write OpenFeature code once. Wingify does the flag work behind the scenes.

| Resource              | Link                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------- |
| GitHub Repo           | [wingify/vwo-openfeature-provider-node](https://github.com/wingify/vwo-openfeature-provider-node) |
| Published on NPM      | [vwo-openfeature-provider-node](https://www.npmjs.com/package/vwo-openfeature-provider-node)      |
| OpenFeature Ecosystem | [OpenFeature providers](https://openfeature.dev/ecosystem)                                        |
| OpenFeature Docs      | [OpenFeature Server SDK](https://openfeature.dev/docs/reference/sdks/server/javascript/)          |

<Callout icon="🚧" theme="warn">
  ### Note

  Use this package on Node.js servers with @openfeature/server-sdk. Flag reads are async (await). For browsers, use the [JavaScript OpenFeature provider](https://developers.wingify.com/v3/docs/javascript-openfeature-provider) with @openfeature/web-sdk.
</Callout>

## Requirements

- Node 14+
- @openfeature/server-sdk 1.13.5+
- wingify-fme-node-sdk (Wingify client from init())

## SDK Installation

```bash
# via npm
npm install vwo-openfeature-provider-node @openfeature/server-sdk wingify-fme-node-sdk --save

# via yarn
yarn add vwo-openfeature-provider-node @openfeature/server-sdk wingify-fme-node-sdk
```

## Import

You can import the provider in two ways:

```javascript
// 1. CommonJS
const { WingifyProvider } = require('vwo-openfeature-provider-node');

// 2. ESM / TypeScript
import { WingifyProvider, type WingifyClient } from 'vwo-openfeature-provider-node';
```

VWOProvider is still exported as a compatibility alias of WingifyProvider.

## Usage

```javascript
import { OpenFeature } from '@openfeature/server-sdk';
import { init } from 'wingify-fme-node-sdk';
import { WingifyProvider } from 'vwo-openfeature-provider-node';

async function start() {
  const wingifyClient = await init({
    sdkKey: '<enter-sdk-key-here>',
    accountId: '<account-id>',
  });

  const provider = new WingifyProvider(wingifyClient);
  await OpenFeature.setProviderAndWait(provider);

  // User id is required. Without it, getFlag is skipped and you get defaults.
  await OpenFeature.setContext({
    targetingKey: 'unique-user-id',
  });

  const client = OpenFeature.getClient();

  // Feature on/off (do not set `key`)
  console.log('BOOLEAN', await client.getBooleanValue('unique-feature-key', false));

  // Named variables — pass `key` as the Wingify variable API name on the evaluation context
  console.log(
    'BOOLEAN VARIABLE',
    await client.getBooleanValue('unique-feature-key', false, { key: 'boolean_variable' }),
  );

  console.log(
    'STRING',
    await client.getStringValue('unique-feature-key', '', { key: 'string-variable' }),
  );

  console.log(
    'NUMERIC',
    await client.getNumberValue('unique-feature-key', 10, { key: 'number-variable' }),
  );

  console.log(
    'FLOAT',
    await client.getNumberValue('unique-feature-key', 10.0, { key: 'float-variable' }),
  );

  console.log(
    'JSON',
    await client.getObjectValue('unique-feature-key', {}, { key: 'json-variable' }),
  );

  // All variables on the feature (no `key`)
  console.log('ALL VARIABLES', await client.getObjectValue('unique-feature-key', []));

  // Track an event (create this event first in Wingify Data Platform → Events)
  // OpenFeature: track(name, context?, trackingEventDetails?) — properties are the 3rd arg
  client.track('event-name', {}, { value: 1, currency: 'USD' });
}

start();
```

## Important points

- Call setProviderAndWait before you read flags.
- On the server, flag reads are async — always await them.
- User id is required. Set targetingKey, or id, or user.id. Without a user id, the provider skips getFlag and returns your defaults.
- Boolean without key → feature on/off.
- Boolean with key → that boolean variable (not on/off). If the variable is missing, you get the default.
- String / number need a context key (variable API name). Without it you get the default.
- Object with key → one JSON variable. Object without key → all variables on the feature.
- OpenFeature has no setAttribute. Put user attributes in context (customVariables / customAttributes).
- Unlike the browser provider, this Node provider does not keep a second flag cache. Each read calls Wingify getFlag with the current context (the FME SDK already holds settings in memory).

## What is key?

key is the Wingify variable API name. It tells the provider which variable to read from the feature.

- It is not a custom variable for rules.
- It is not sent to Wingify as customVariables.
- Use it only when you want a specific variable value.

```javascript
// on/off — no key
await client.getBooleanValue('unique-feature-key', false);

// string variable — key = variable API name from Wingify
await client.getStringValue('unique-feature-key', '', {
  key: 'string-variable',
});
```

## User id (required)

Give at least one of these. Priority if more than one is set: targetingKey → id → user.id.

```javascript
{ targetingKey: 'unique-user-id' } // OpenFeature standard (preferred)
{ id: 'unique-user-id' }           // Wingify SDK style
{ user: { id: 'unique-user-id' } } // nested style
```

## Per-request / multi-user servers

On Node you can pass context on each evaluation (useful when many users hit the same process):

```javascript
const client = OpenFeature.getClient();

await client.getBooleanValue('unique-feature-key', false, {
  targetingKey: 'user-a',
});

await client.getBooleanValue('unique-feature-key', false, {
  targetingKey: 'user-b',
  plan: 'gold',
});
```

## setContext shape

Pass a context object to OpenFeature.setContext(...) and/or as the evaluation-context argument on each flag read.

```typescript
{
  // User id — give at least one (required for flag reads / track)
  targetingKey?: string;     // preferred
  id?: string;               // alternate
  user?: { id?: string };    // alternate

  // Variable API name (optional). Only picks which variable to read; not a custom variable.
  key?: string;

  // Custom variables / attributes → merged into Wingify customVariables
  customVariables?: Record<string, string | number | boolean>;
  customAttributes?: Record<string, string | number | boolean>; // also merged

  // Any other leftover fields (for example plan, country) are also merged into customVariables

  // Optional known Wingify fields (copied as-is)
  userAgent?: string;
  ipAddress?: string;
  sessionId?: string | number;
  // ...plus other SDK context fields when needed
}
```

Examples:

```javascript
// Minimum
await OpenFeature.setContext({ targetingKey: 'unique-user-id' });

// Same user id via user.id
await OpenFeature.setContext({ user: { id: 'unique-user-id' } });

// User + custom variables / attributes
await OpenFeature.setContext({
  targetingKey: 'unique-user-id',
  customVariables: { plan: 'gold' },
  customAttributes: { country: 'IN' },
});

// Read a specific variable on one call
await client.getStringValue('unique-feature-key', '', {
  targetingKey: 'unique-user-id',
  key: 'string-variable',
});
```

What Wingify receives for the attributes example:

```javascript
{
  id: 'unique-user-id',
  customVariables: { plan: 'gold', country: 'IN' },
}
```

## Tracking events

client.track(...) sends a custom event to Wingify (trackEvent).

- Create the event (and its properties) first in Wingify Data Platform → Events.
- Set user context with setContext before track (or pass a context with a user id). User id is required.
- Signature: track(eventName, context?, trackingEventDetails?). Event properties are the 3rd argument.
- OpenFeature’s Client.track returns void. Tracking still runs; there is no return payload from OpenFeature.

```javascript
await OpenFeature.setContext({
  targetingKey: 'unique-user-id',
});

const client = OpenFeature.getClient();
// 2nd arg = evaluation context (often {}); 3rd arg = event properties
client.track('purchase', {}, {
  cartValue: 49.99,
  currency: 'USD',
});
```

| OpenFeature          | Wingify           |
| -------------------- | ----------------- |
| 1st arg (purchase)   | event name        |
| 2nd arg + setContext | user context (id) |
| 3rd arg object       | event properties  |

Event name and property keys must match the event in the Wingify dashboard.

## API Details

| API                                                        | Arguments                                                            | What it does                                                              |
| ---------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| new WingifyProvider(wingifyClient)                         | Wingify client from init(). Must expose getFlag.                     | Creates the provider. Throws if the client is invalid.                    |
| OpenFeature.setProviderAndWait(provider)                   | Your WingifyProvider                                                 | Sets the provider and waits until it is ready.                            |
| OpenFeature.setContext(context)                            | User id + optional customVariables / customAttributes / variable key | Sets default context for later reads and track.                           |
| OpenFeature.getClient()                                    | —                                                                    | Returns the client to read flags and track events.                        |
| client.getBooleanValue(featureKey, defaultValue, context?) | feature key, default, optional context                               | On/off if no key. With key, returns that boolean variable.                |
| client.getStringValue(featureKey, defaultValue, context?)  | feature key, default, optional context                               | Returns a string variable. Needs key.                                     |
| client.getNumberValue(featureKey, defaultValue, context?)  | feature key, default, optional context                               | Returns a number variable (integer / double / float / number). Needs key. |
| client.getObjectValue(featureKey, defaultValue, context?)  | feature key, default, optional context                               | One JSON variable with key, or all variables without key.                 |
| client.track(eventName, context?, trackingEventDetails?)   | event name, optional context, optional event properties (3rd arg)    | Sends the event to Wingify. Returns void. Skips if no user id.            |
| provider.getClient()                                       | —                                                                    | Returns the underlying Wingify client.                                    |

## License

Copyright 2024–2026 Wingify Software Pvt. Ltd. Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).
