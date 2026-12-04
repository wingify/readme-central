---
title: JavaScript Provider
deprecated: false
hidden: true
metadata:
  robots: index
---
## Get Started

OpenFeature is a common way to read feature flags in your app. A **provider** connects OpenFeature to your flag tool.

This Wingify OpenFeature Provider for JavaScript lets browser apps use Wingify Feature Management through the OpenFeature Web SDK.

You write OpenFeature code once. Wingify does the flag work behind the scenes.<br /><br />

<Cards columns="4">
  <Card title="GitHub Repo" icon="fa-code-commit">
    Check <a href="https://github.com/wingify/wingify-openfeature-provider-js" target="_blank">this</a> out
  </Card>

  <Card title="Published on NPM" icon="fa-download">
    Check <a href="https://www.npmjs.com/package/wingify-openfeature-provider-js" target="_blank">this</a> out
  </Card>

  <Card title="OpenFeature Ecosystem" icon="fa-globe-pointer">
    Check <a href="https://openfeature.dev/ecosystem?instant_search%5Bquery%5D=vwo%20js" target="_blank">this</a> out
  </Card>

  <Card title="OpenFeature Docs" icon="fa-book-open">
    Check <a href="https://openfeature.dev/docs/reference/sdks/client/web/" target="_blank">this</a> out
  </Card>
</Cards>

## GitHub Repo

[wingify/vwo-openfeature-provider-js](https://github.com/wingify/vwo-openfeature-provider-js)

## Published on NPM

[vwo-openfeature-provider-js](https://www.npmjs.com/package/vwo-openfeature-provider-js)

## OpenFeature Ecosystem

[OpenFeature providers](https://openfeature.dev/ecosystem)

## OpenFeature Docs

[OpenFeature Web SDK](https://openfeature.dev/docs/reference/sdks/client/web/)

<Callout icon="🚧" theme="warn">
  ### Note

  Use this package in the **browser** with `@openfeature/web-sdk`. Flag reads are sync after you set context. For Node.js servers, use the [Node OpenFeature provider](https://developers.wingify.com/v3/docs/node-openfeature-provider).
</Callout>

## Requirements

- A modern browser (or a bundler)
- `@openfeature/web-sdk` 1.10+
- `wingify-fme-node-sdk` 1.85.0+ (Wingify client from `init()`)

## SDK Installation

```sh
# via npm
npm install vwo-openfeature-provider-js @openfeature/web-sdk wingify-fme-node-sdk --save

# via yarn
yarn add vwo-openfeature-provider-js @openfeature/web-sdk wingify-fme-node-sdk
```

## Import

You can import the provider in two ways:

```js
// 1. CommonJS
const { WingifyProvider } = require('vwo-openfeature-provider-js');

// 2. ESM / TypeScript
import { WingifyProvider, type WingifyProviderOptions } from 'vwo-openfeature-provider-js';
```

## Usage

```js
import { OpenFeature } from '@openfeature/web-sdk';
import { init } from 'wingify-fme-node-sdk';
import { WingifyProvider } from 'vwo-openfeature-provider-js';

async function start() {
  const wingifyClient = await init({
    sdkKey: '<enter-sdk-key-here>',
    accountId: '<account-id>',
  });

  const provider = new WingifyProvider(wingifyClient);
  await OpenFeature.setProviderAndWait(provider);

  // User id is required. Without it, flags are not loaded and you get defaults.
  await OpenFeature.setContext({
    targetingKey: 'unique-user-id',
  });

  const client = OpenFeature.getClient();

  // Feature on/off — flag key is the feature key only
  console.log('BOOLEAN', client.getBooleanValue('unique-feature-key', false));

  // Details include reason + flagMetadata (sessionId, uuid)
  const details = client.getBooleanDetails('unique-feature-key', false);
  console.log('DETAILS', details.reason, details.flagMetadata);

  // Named variables — encode as feature.variable on the flag key (per-read; does not leak)
  console.log('BOOLEAN VARIABLE', client.getBooleanValue('unique-feature-key.boolean_variable', false));
  console.log('STRING', client.getStringValue('unique-feature-key.string-variable', ''));
  console.log('NUMERIC', client.getNumberValue('unique-feature-key.number-variable', 10));
  console.log('FLOAT', client.getNumberValue('unique-feature-key.float-variable', 10.0));
  console.log('JSON', client.getObjectValue('unique-feature-key.json-variable', {}));

  // All variables on the feature (no `.variable` part)
  console.log('ALL VARIABLES', client.getObjectValue('unique-feature-key', []));

  // Track an event (create this event first in Wingify Data Platform → Events)
  client.track('event-name', { value: 1, currency: 'USD' });
}

start();
```

### Important points

- Call `setProviderAndWait` and `setContext` **before** you read flags.
- In the browser, flag reads are **sync**.
- **User id is required.** Set `targetingKey`, or `id`, or `user.id`. Without a user id, the provider skips `fetchFlags` and returns your defaults (with a `TARGETING_KEY_MISSING` error on details).
- The Wingify client from `init()` must support `fetchFlags` (deferred visitor exposure). Flags are evaluated on load; impressions are sent when you read a flag.
- Boolean **without** `.variable` → feature on/off.
- Boolean `feature.variable` → that boolean **variable** (not on/off). If the variable is missing, you get the default.
- String / number need `feature.variable`. Without the variable part you get the default.
- Object `feature.variable` → that JSON variable. Object **without** `.variable` → all variables on the feature.
- OpenFeature has no `setAttribute`. Put targeting attrs in `customVariables` on `setContext`.

## Reading a variable (`feature.variable`)

The browser OpenFeature SDK has **no per-call context**. Put the Wingify variable API name in the flag key after the feature key, separated by `.`:

```js
await OpenFeature.setContext({ targetingKey: 'unique-user-id' });

// on/off
client.getBooleanValue('unique-feature-key', false);

// string variable — does not change later on/off reads
client.getStringValue('unique-feature-key.string-variable', '');
client.getBooleanValue('unique-feature-key', false); // still on/off
```

Do **not** put the variable name in `setContext`. A leftover context `key` is ignored for evaluation (and never sent to Wingify).

## setContext shape

Pass a context object to `OpenFeature.setContext(...)`. Useful fields:

```ts
{
  // User id — give at least one (required for flag loads / track)
  targetingKey?: string;     // preferred
  id?: string;               // alternate
  user?: { id?: string };    // alternate

  // Pass these yourself when you need them
  customVariables?: Record<string, string | number | boolean>;

  // Any other Wingify SDK context fields pass through as-is
  hasConsented?: boolean;
  userAgent?: string;
  ipAddress?: string;
  sessionId?: number;
  // ...
}
```

Examples:

```js
// Minimum
await OpenFeature.setContext({ targetingKey: 'unique-user-id' });

// Same user id via user.id
await OpenFeature.setContext({ user: { id: 'unique-user-id' } });

// User + custom variables
await OpenFeature.setContext({
  targetingKey: 'unique-user-id',
  customVariables: { plan: 'gold' },
});
```

What Wingify receives for the custom variables example:

```js
{
  id: 'unique-user-id',
  customVariables: { plan: 'gold' },
}
```

OpenFeature has no `setAttribute` API. Put targeting attrs in `customVariables` on `setContext` — leftover top-level fields are not moved into `customVariables` for you.

## Limit which features load

```js
import { WingifyProvider } from 'vwo-openfeature-provider-js';

new WingifyProvider(wingifyClient, {
  featureKeys: ['unique-feature-key'],
});
```

- No `featureKeys` → load all features from settings.
- `featureKeys: []` → load none (always defaults).
- A list → load only those features. Other keys are never fetched (including on a later cache miss).

## Tracking events

`client.track(...)` sends a custom event to Wingify (`trackEvent`).

1. Create the event (and its properties) first in Wingify **Data Platform → Events**.
2. Set user context with `setContext` before `track`.
3. The 2nd argument is **event properties** only (not the user).

```js
await OpenFeature.setContext({
  targetingKey: 'unique-user-id',
});

const client = OpenFeature.getClient();
client.track('purchase', {
  cartValue: 49.99,
  currency: 'USD',
});
```

| OpenFeature            | Wingify             |
| :--------------------- | :------------------ |
| 1st arg (`purchase`)   | event name          |
| user from `setContext` | user context (`id`) |
| 2nd arg object         | event properties    |

Event name and property keys must match the event in the Wingify dashboard.

## Flag metadata

When a Wingify flag is loaded, resolution details include `flagMetadata`:

| Key         | Type   | Source                |
| :---------- | :----- | :-------------------- |
| `sessionId` | number | `flag.getSessionId()` |
| `uuid`      | string | `flag.getUUID()`      |

Use the `get*Details` APIs (not only `get*Value`) to read it:

```js
const details = client.getBooleanDetails('unique-feature-key', false);
console.log(details.flagMetadata);
// { sessionId: 1700000000, uuid: '...' }
```

Cache miss / flag not loaded returns no flag metadata. Browser reads are synchronous — no `await` on `get*Details`.

## API Details

| API                                             | Arguments                                               | What it does                                                               |
| :---------------------------------------------- | :------------------------------------------------------ | :------------------------------------------------------------------------- |
| `new WingifyProvider(wingifyClient, options?)`  | Wingify client from `init()`. Optional `featureKeys`.   | Creates the provider.                                                      |
| `OpenFeature.setProviderAndWait(provider)`      | Your `WingifyProvider`                                  | Sets the provider and waits until it is ready.                             |
| `OpenFeature.setContext(context)`               | User id + optional `customVariables` / other SDK fields | Sets who the user is. Needed before flag reads and track.                  |
| `OpenFeature.getClient()`                       | —                                                       | Returns the client to read flags and track events.                         |
| `client.getBooleanValue(flagKey, defaultValue)` | feature key, or `feature.variable`, default             | On/off if no `.variable`. With `.variable`, returns that boolean variable. |
| `client.getStringValue(flagKey, defaultValue)`  | `feature.variable`, default                             | Returns a string variable. Needs `.variable`.                              |
| `client.getNumberValue(flagKey, defaultValue)`  | `feature.variable`, default                             | Returns a number variable. Needs `.variable`.                              |
| `client.getObjectValue(flagKey, defaultValue)`  | feature key, or `feature.variable`, default             | One JSON variable with `.variable`, or all variables without.              |
| `client.get*Details(...)`                       | same as `get*Value`                                     | Same values, plus `reason` and `flagMetadata`.                             |
| `client.track(eventName, eventProperties?)`     | event name, optional properties                         | Sends the event to Wingify.                                                |