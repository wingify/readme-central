---
title: Python Provider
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
## Get Started

An OpenFeature Provider is a pluggable integration layer that connects the OpenFeature SDK to a specific feature flag management system (for example, Wingify / VWO FME or custom in-house solutions). [OpenFeature](https://openfeature.dev/) is an open standard for feature flagging. It gives you a vendor-neutral API so you can change backends without rewriting application code.

The Wingify OpenFeature Provider for Python bridges your Python server application to [VWO Feature Management and Experimentation (FME)](https://vwo.com/) through the OpenFeature SDK.

| Resource              | Link                                                                                          |
| --------------------- | --------------------------------------------------------------------------------------------- |
| GitHub Repo           | [vwo-openfeature-provider-python](https://github.com/wingify/vwo-openfeature-provider-python) |
| Published on PyPI     | [vwo-openfeature-provider-python](https://pypi.org/project/vwo-openfeature-provider-python/)  |
| OpenFeature Ecosystem | [OpenFeature](https://openfeature.dev/)                                                       |
| OpenFeature Docs      | [OpenFeature specification & SDK docs](https://openfeature.dev/docs)                          |

<Callout icon="🚧" theme="warn">
  ### Note

  This library is intended for server-side Python applications. It has not been evaluated for mobile or client-only runtimes.
</Callout>

## Requirements

To run OpenFeature with the Wingify provider, you need the following.

| Component              | Requirement                                                                  |
| ---------------------- | ---------------------------------------------------------------------------- |
| Python                 | 3.10 or newer (see python_requires in the package)                           |
| OpenFeature SDK        | openfeature-sdk==0.10.0 (installed automatically with this package)          |
| Wingify FME Python SDK | Install separately; client from wingify.init() or vwo.init() with get_flag() |
| Credentials            | Valid VWO SDK key and account ID from the VWO dashboard                      |

### Install dependencies

Use a virtual environment (venv, virtualenv, or similar):

```bash
pip install vwo-openfeature-provider-python
```

Install the Wingify / VWO FME Python SDK per [VWO developer documentation](https://developers.vwo.com/) before running the examples below.

### Development and tests (optional)

For contributors running unit tests locally:

```bash
pip install -r requirements-dev.txt
pip install -e .
pytest
```

requirements-dev.txt pins pytest>=7.0.0 and includes runtime requirements from requirements.txt.

## SDK Installation

```bash
pip install vwo-openfeature-provider-python
```

Package version 1.1.0 ships with the wingify_provider module as the recommended integration surface. The legacy vwo_provider.VWOProvider alias remains for backward compatibility.

## Usage

### Recommended: WingifyProvider

```python
from openfeature import api
from openfeature.evaluation_context import EvaluationContext
from wingify import init
from wingify_provider import WingifyProvider
 
options = {
    "sdk_key": "32-alpha-numeric-sdk-key",  # SDK key from the VWO dashboard
    "account_id": "123456",                  # VWO account ID
}
 
wingify_client = init(options)
api.set_provider(WingifyProvider(wingify_client))
 
client = api.get_client()
 
ctx = EvaluationContext(
    targeting_key="user_id",
    attributes={"key": "string_variable"},
)
 
def start():
    print("BOOL", client.get_boolean_value("unique_feature_key", False, ctx))
    print(
        "STRING",
        client.get_string_value("unique_feature_key", "", ctx),
    )
    print(
        "INTEGER",
        client.get_integer_value(
            "unique_feature_key",
            10,
            EvaluationContext(
                targeting_key="user_id",
                attributes={"key": "number_variable"},
            ),
        ),
    )
    print(
        "FLOAT",
        client.get_float_value(
            "unique_feature_key",
            10.0,
            EvaluationContext(
                targeting_key="user_id",
                attributes={"key": "float_variable"},
            ),
        ),
    )
    print(
        "OBJECT",
        client.get_object_value(
            "unique_feature_key",
            {},
            EvaluationContext(
                targeting_key="user_id",
                attributes={"key": "json-variable"},
            ),
        ),
    )
 
    # Full resolution details (reason, error, flag_metadata)
    details = client.get_string_details("unique_feature_key", "", ctx)
    print("REASON", details.reason, "METADATA", details.flag_metadata)
 
start()
```

### Legacy: VWOProvider (deprecated)

Existing integrations may still use:

```python
from vwo import init
from vwo_provider import VWOProvider
from openfeature import api
 
vwo_client = init({"sdk_key": "...", "account_id": "..."})
api.set_provider(VWOProvider(vwo_client))
```

VWOProvider subclasses WingifyProvider and emits a DeprecationWarning. New projects should import WingifyProvider from wingify_provider.

## Evaluation context

OpenFeature EvaluationContext is mapped to the Wingify Python SDK context for get_flag and track_event.

| Field              | Purpose                                                                                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| targeting_key      | Required for all get\* evaluations. Non-empty string user id used for bucketing and impressions.                                                                             |
| attributes\["key"] | Feature variable name. When omitted for booleans, the provider returns the feature on/off state. When omitted for objects, all variables on the flag are returned as a list. |
| Other attributes   | Passed through as custom context (for example bucketingSeed, user_agent, segmentation variables). See provider constants for supported Wingify fields.                       |

### User identification

Flag evaluation (get_boolean_value, get_string_details, and other get\* APIs) requires EvaluationContext.targeting_key to be a non-empty string. If it is missing, the provider returns the default value with reason ERROR and error code TARGETING_KEY_MISSING.

The SDK context id is derived from targeting_key first, then id, then nested user.id in attributes when building the Wingify context (tracking uses the same rules once a valid string id is available).

## Flag metadata

On successful flag resolution, get\*Details responses may include OpenFeature flag_metadata sourced from the Wingify flag object:

| Key       | Type | Description                                                  |
| --------- | ---- | ------------------------------------------------------------ |
| sessionId | int  | From flag.get_session_id() when exposed by the SDK           |
| uuid      | str  | Assignment UUID from flag.get_uuid() when exposed by the SDK |

If evaluation fails or the user id is invalid, flag_metadata is omitted.

## Event tracking

Register the provider, then use the OpenFeature client track API. The provider forwards to Wingify track_event (or trackEvent) when the client supports it:

```python
from openfeature.track import TrackingEventDetails
 
client.track(
    "purchase",
    EvaluationContext(targeting_key="user-1", attributes={"plan": "gold"}),
    TrackingEventDetails(attributes={"currency": "INR"}),
)
```

Tracking is skipped (with logging) when:

- The Wingify client has no track_event / trackEvent method
- Context does not resolve to a non-empty string user id

Event property values must be scalar (bool, int, float, str) per the Wingify Python SDK.

## API Details

| API                                | Arguments                                                                         | Description                                                                                               |
| ---------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| WingifyProvider(wingify_client)    | wingify_client: initialized client with get_flag()                                | Creates the OpenFeature provider. Raises ValueError if the client is missing or has no callable get_flag. |
| WingifyProvider.get_metadata()     | —                                                                                 | Returns provider metadata (name: wingify-openfeature-provider-python).                                    |
| WingifyProvider.get_client()       | —                                                                                 | Returns the underlying Wingify / VWO client instance.                                                     |
| WingifyProvider.track(...)         | tracking_event_name, optional evaluation_context, optional tracking_event_details | Forwards to Wingify event tracking.                                                                       |
| api.set_provider(wingify_provider) | Provider instance                                                                 | Registers the global OpenFeature provider.                                                                |
| api.get_client()                   | —                                                                                 | Returns a client bound to the registered provider.                                                        |
| client.get_boolean_value           | feature_key, default_value, context                                               | Feature on/off when context.attributes has no key; otherwise reads a boolean variable.                    |
| client.get_string_value            | feature_key, default_value, context                                               | Reads a string variable; requires key in context attributes.                                              |
| client.get_integer_value           | feature_key, default_value, context                                               | Reads an integer variable; requires key in context attributes.                                            |
| client.get_float_value             | feature_key, default_value, context                                               | Reads a float/double variable; requires key in context attributes.                                        |
| client.get_object_value            | feature_key, default_value, context                                               | Reads a JSON variable when key is set; otherwise returns all variables on the flag.                       |
| client.get\_\*\_details            | Same as corresponding get\_\*\_value                                              | Same resolution with reason, optional error_code / error_message, and flag_metadata.                      |

get\*Value methods return the default on error; get\*Details expose the full FlagResolutionDetails.

## Support

- Issues: [GitHub Issues](https://github.com/wingify/vwo-openfeature-provider-python/issues)
- Email: [dev@wingify.com](mailto:dev@wingify.com)

## License

Apache License 2.0 — Copyright © 2024 Wingify Software Pvt. Ltd.