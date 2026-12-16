---
title: PHP Provider
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# Get Started

An OpenFeature Provider is a pluggable integration layer that connects the [OpenFeature SDK](https://openfeature.dev/) to a specific feature flag management system. [OpenFeature](https://openfeature.dev/) is an open standard for feature flagging. It gives you a vendor-neutral API so you can adopt Wingify Feature Management without locking your application code to a single vendor.

The Wingify OpenFeature Provider for PHP bridges the [OpenFeature PHP SDK](https://github.com/open-feature/php-sdk) and the [Wingify FME PHP SDK](https://github.com/wingify/wingify-fme-php-sdk). Your application calls familiar OpenFeature client methods (getBooleanValue, getStringValue, and so on); this provider evaluates flags and variables in Wingify on your behalf.

| Resource                  | Link                                                                                                                |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| GitHub repository         | [wingify/wingify-openfeature-provider-php](https://github.com/wingify/wingify-openfeature-provider-php)             |
| Packagist                 | [wingify/wingify-openfeature-provider-php](https://packagist.org/packages/wingify/wingify-openfeature-provider-php) |
| Wingify FME PHP SDK       | [wingify/wingify-fme-php-sdk](https://packagist.org/packages/wingify/wingify-fme-php-sdk)                           |
| OpenFeature PHP SDK       | [open-feature/sdk](https://packagist.org/packages/open-feature/sdk)                                                 |
| OpenFeature specification | [openfeature.dev](https://openfeature.dev/)                                                                         |

<Callout icon="🚧" theme="warn">
  ### Note

  This library is intended for server-side PHP applications. It has not been evaluated for mobile or embedded PHP runtimes.
</Callout>

## Requirements

| Component                                                                                 | Version |
| ----------------------------------------------------------------------------------------- | ------- |
| PHP                                                                                       | ^8.0    |
| [open-feature/sdk](https://packagist.org/packages/open-feature/sdk)                       | ^2.4    |
| [wingify/wingify-fme-php-sdk](https://packagist.org/packages/wingify/wingify-fme-php-sdk) | ^2.0    |

You need a Wingify FME account ID and SDK key for the environment where your flags are defined. See the [Wingify Feature Management documentation](https://developers.wingify.com/v3/docs/quick-start-guide) for account and project setup.

## SDK Installation

Install the provider with Composer. It pulls in the OpenFeature PHP SDK and Wingify FME PHP SDK automatically.

```bash
composer require wingify/wingify-openfeature-provider-php
```

## Usage

### 1. Initialize Wingify

Initialize the Wingify client before creating the provider. If initialization fails, handle it explicitly—OpenFeature cannot evaluate flags without a live client.

```php
use wingify\Wingify;

$wingifyClient = Wingify::init([
    'sdkKey' => 'your-sdk-key-here', // From your FME environment
    'accountId' => '123456', // Your Wingify account ID
]);

if ($wingifyClient === null) {
    throw new RuntimeException('Failed to initialize Wingify client');
}
```

For gateway, proxy, storage, logger, and integration options, see the [Wingify FME PHP SDK README](https://github.com/wingify/wingify-fme-php-sdk).

### 2. Register the Wingify provider with OpenFeature

```php
use OpenFeature\OpenFeatureAPI;
use WingifyOpenFeatureProvider\WingifyProvider;

$api = OpenFeatureAPI::getInstance();
$api->setProvider(new WingifyProvider($wingifyClient));

$client = $api->getClient();
```

You can also use a named client for logging or multi-tenant setups ($api->getClient('CheckoutService')), as described in the [OpenFeature PHP SDK](https://github.com/open-feature/php-sdk).

### 3. Build an evaluation context

Every evaluation must include a non-empty targeting key (user id). Wingify uses it for consistent bucketing and targeting.

```php
use OpenFeature\implementation\flags\Attributes;
use OpenFeature\implementation\flags\EvaluationContext;

$context = new EvaluationContext('user-123', new Attributes([
    'customVariables' => [
        'plan' => 'pro',
        'country' => 'US',
    ],
    'userAgent' => $_SERVER['HTTP_USER_AGENT'] ?? '',
    'ipAddress' => $_SERVER['REMOTE_ADDR'] ?? '',
]));
```

To read a specific feature variable, set the attribute key to the variable name configured in Wingify:

```php
$stringContext = new EvaluationContext('user-123', new Attributes([
    'key' => 'headline_text',
]));
```

### 4. Evaluate flags

```php
// Feature enabled / disabled (omit attribute `key`)
$showNewCheckout = $client->getBooleanValue('checkout_redesign', false, $context);

// String variable
$headline = $client->getStringValue('homepage_banner', 'Welcome', $stringContext);

// Numeric variables
$countContext = new EvaluationContext('user-123', new Attributes(['key' => 'module_count']));
$moduleCount = $client->getIntegerValue('content_modules', 4, $countContext);

$ratioContext = new EvaluationContext('user-123', new Attributes(['key' => 'discount_ratio']));
$ratio = $client->getFloatValue('pricing_experiment', 0.0, $ratioContext);

// JSON / all variables as object
$configContext = new EvaluationContext('user-123', new Attributes(['key' => 'ui_config']));
$uiConfig = $client->getObjectValue('feature_config', [], $configContext);

// Or return every variable on the flag (omit `key`)
$allVariables = $client->getObjectValue('feature_config', [], $context);
```

### 5. Inspect evaluation details (optional)

Use get\*Details() when you need the resolution reason, errors, or Wingify metadata:

```php
$details = $client->getBooleanDetails('checkout_redesign', false, $context);

$value = $details->getValue();
$reason = $details->getReason();
$metadata = $details->getMetadata(); // e.g. ['sessionId' => 1700000000, 'uuid' => '...']
```

## Complete example

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use OpenFeature\OpenFeatureAPI;
use OpenFeature\implementation\flags\Attributes;
use OpenFeature\implementation\flags\EvaluationContext;
use WingifyOpenFeatureProvider\WingifyProvider;
use wingify\Wingify;

$wingifyClient = Wingify::init([
    'sdkKey' => getenv('WINGIFY_SDK_KEY') ?: 'your-sdk-key-here',
    'accountId' => getenv('WINGIFY_ACCOUNT_ID') ?: '123456',
]);

if ($wingifyClient === null) {
    fwrite(STDERR, "Failed to initialize Wingify client\n");
    exit(1);
}

$api = OpenFeatureAPI::getInstance();
$api->setProvider(new WingifyProvider($wingifyClient));

$client = $api->getClient();

$context = new EvaluationContext('userId1', new Attributes([
    'customVariables' => ['name' => 'Ashley'],
]));

echo 'BOOL (on/off): ', $client->getBooleanValue('unique_feature_key', false, $context) ? 'true' : 'false', "\n";

$withKey = static fn (string $key) => new EvaluationContext('userId1', new Attributes(['key' => $key]));

echo 'STRING: ', $client->getStringValue('unique_feature_key', '', $withKey('string_variable')), "\n";
echo 'INTEGER: ', $client->getIntegerValue('unique_feature_key', 10, $withKey('number_variable')), "\n";
echo 'FLOAT: ', $client->getFloatValue('unique_feature_key', 10.0, $withKey('float_variable')), "\n";
echo 'OBJECT: ', json_encode($client->getObjectValue('unique_feature_key', [], $withKey('json_variable'))), "\n";
```

## Evaluation context reference

| OpenFeature                | Wingify                                                     |
| -------------------------- | ----------------------------------------------------------- |
| targetingKey (required)    | id — stable user id for bucketing                           |
| Attribute key              | Wingify variable name (omit for feature on/off on booleans) |
| customVariables            | Targeting / segmentation attributes                         |
| userAgent, ipAddress, etc. | Copied to the Wingify context when set                      |

Use a non-empty targetingKey on every evaluation. If it is missing, the provider returns your default and an error in evaluation details.

## Resolution behavior by type

| OpenFeature method | Without attribute key          | With attribute key                                |
| ------------------ | ------------------------------ | ------------------------------------------------- |
| getBooleanValue    | Feature enabled (isEnabled())  | Boolean variable; wrong type → default            |
| getStringValue     | Default value                  | String variable; missing key → default            |
| getIntegerValue    | Default value                  | Integer variable; wrong type → default            |
| getFloatValue      | Default value                  | Float variable; integer variable coerced to float |
| getObjectValue     | All flag variables as an array | Single variable value; missing key → default      |

On SDK or network errors, the provider returns your default value and attaches a resolution error—your application keeps running with safe fallbacks.

## Flag metadata

When Wingify returns a successful flag result, evaluation details may include:

| Metadata key | Type   | Description                                      |
| ------------ | ------ | ------------------------------------------------ |
| sessionId    | int    | Wingify session identifier from the flag result. |
| uuid         | string | Wingify visitor UUID from the flag result.       |

Metadata appears on getBooleanDetails(), getStringDetails(), and other get\*Details() methods. It is empty when evaluation fails validation or the underlying getFlag() call does not succeed.

## Related documentation

- [Wingify Quick Start Guide](https://developers.wingify.com/v3/docs/quick-start-guide)
- [Wingify FME PHP SDK](https://github.com/wingify/wingify-fme-php-sdk)
- [OpenFeature PHP SDK](https://github.com/open-feature/php-sdk)
- [OpenFeature concepts](https://openfeature.dev/docs/reference/intro)

## License

Copyright 2024–2026 Wingify Software Pvt. Ltd. Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).
