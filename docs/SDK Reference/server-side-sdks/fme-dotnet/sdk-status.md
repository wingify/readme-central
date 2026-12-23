---
title: SDK Status
deprecated: false
hidden: true
metadata:
  robots: index
---
Use `OnStatus` and `GetStatus()` to observe initialization, panic changes, and shutdown. Your application can wait on `SdkStatus` without keeping its own flags.

`OnStatus` is optional. Existing integrations that only check the client returned by `Init` behave as they do today.

`VWOInitOptions` inherits `OnStatus` from `WingifyInitOptions`. `SdkStatus` and `SdkStatusCodeEnum` live in the Wingify namespaces. Import those types when you initialize through `VWO`.

Available in VWO FME .NET SDK 1.90.0 and later.

## Usage

Set `OnStatus` on the init options, then call `VWO.Init`. The callback receives each status change. `Init` is synchronous and returns the client.

Compare statuses by name. Treat the names as part of the public contract.

`Init` and `Shutdown` call `OnStatus` on the thread that called those methods. Later panic updates can arrive on the polling thread.

The callback lives on the init options, which the client holds.

```csharp
using System;
using VWOFmeSdk;
using VWOFmeSdk.Models.User;
using WingifyFmeSdk.Enums;
using WingifyFmeSdk.Models;

var vwoInitOptions = new VWOInitOptions
{
    SdkKey = "32-alpha-numeric-sdk-key",
    AccountId = 123456,
    OnStatus = status =>
    {
        switch (status.Status)
        {
            case SdkStatusCodeEnum.SDK_INITIALIZING:
                Console.WriteLine("SDK is starting");
                break;
            case SdkStatusCodeEnum.SDK_INITIALIZED:
                Console.WriteLine("SDK is ready");
                break;
            case SdkStatusCodeEnum.SDK_TURNED_OFF:
                Console.WriteLine("SDK is turned off");
                break;
            case SdkStatusCodeEnum.SDK_INIT_FAILED:
                Console.WriteLine("SDK init failed");
                break;
            case SdkStatusCodeEnum.SDK_SHUTTING_DOWN:
            case SdkStatusCodeEnum.SDK_SHUTDOWN:
            case SdkStatusCodeEnum.SDK_SHUTDOWN_FAILED:
                Console.WriteLine(status.Status);
                break;
        }
    }
};

var vwoClient = VWO.Init(vwoInitOptions);

if (vwoClient is null || vwoClient.GetStatus().Status == SdkStatusCodeEnum.SDK_INIT_FAILED)
{
    // Init failed. When a client is returned, GetStatus() is SDK_INIT_FAILED.
    return;
}

if (vwoClient.GetStatus().Status == SdkStatusCodeEnum.SDK_INITIALIZED)
{
    // Use GetFlag / TrackEvent / SetAttribute.
}

if (vwoClient.GetStatus().Status == SdkStatusCodeEnum.SDK_TURNED_OFF)
{
    // Client exists. Public APIs stay blocked until panic clears.
}

vwoClient.Shutdown();
```

Call `GetStatus()` when you need the current value without waiting for a callback. `GetStatus()` is an instance method on the client returned by `Init`. `Init` is synchronous, so the client already has its post-init status when `Init` returns.

```csharp
SdkStatus status = vwoClient.GetStatus();
SdkStatusCodeEnum current = status.Status;
```

## What the SDK does

A successful init produces `SDK_INITIALIZING`, then `SDK_INITIALIZED`. `OnStatus` receives `SDK_INITIALIZED` before `Init` returns. A failed init produces `SDK_INITIALIZING`, then `SDK_INIT_FAILED`. `OnStatus` receives `SDK_INIT_FAILED` before `Init` returns.

If the first settings already carry panic, the path is `SDK_INITIALIZING`, then `SDK_TURNED_OFF`. Init still returns the client. Public APIs stay blocked until panic clears. A later panic latch emits `SDK_TURNED_OFF`. A panic clear emits `SDK_INITIALIZED` again.

`SDK_INIT_FAILED` means init failed: missing `SdkKey` or `AccountId`, settings that could not be loaded, an invalid schema, or an exception during setup. Missing `SdkKey` or `AccountId` still fails init when `Settings` is passed in the init options. A failed init that still returns a client leaves polling stopped. `GetStatus()` on that client is `SDK_INIT_FAILED`. A settings fetch failure during polling leaves the current status unchanged.

If `Init` options are `null`, `Init` returns `null`. If `SdkKey` and `AccountId` are present, aliasing is enabled, and the gateway URL is missing, `Init` returns `null` and `OnStatus` receives `SDK_INIT_FAILED`.

When `SdkKey` and `AccountId` are present and `Settings` is omitted, the SDK fetches settings from the server. If that fetch fails, init ends with `SDK_INIT_FAILED`.

A later `Init` starts a new client and sends status updates to the `OnStatus` callback on that call. Keep the client returned by the `Init` you want to use.

Call `Shutdown()` on the returned client to stop the SDK. `OnStatus` receives `SDK_SHUTTING_DOWN`, then `SDK_SHUTDOWN` or `SDK_SHUTDOWN_FAILED`. `GetStatus()` during shutdown is `SDK_SHUTTING_DOWN`. `Shutdown()` does not throw on `SDK_SHUTDOWN_FAILED`. A later `Shutdown()` can retry after `SDK_SHUTDOWN_FAILED`. If shutdown already finished, a later `Shutdown()` sends `SDK_SHUTDOWN` again. If shutdown is already running on another thread, the later call waits. If `OnStatus` calls `Shutdown()` again on the same thread, that nested call returns and the shutdown already in progress continues.

A callback that throws is ignored. Init and shutdown still complete.

`GetStatus()` returns the current status of that client. After a failed init that returned a client, it returns `SDK_INIT_FAILED`. While panic is latched it returns `SDK_TURNED_OFF`. After a successful shutdown it returns `SDK_SHUTDOWN`.

## SdkStatus values

| Value                 | When                                                                                                       |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| `SDK_INITIALIZING`    | `Init` started.                                                                                            |
| `SDK_INITIALIZED`     | Setup finished and the client is usable. Fires again if panic clears later.                                |
| `SDK_INIT_FAILED`     | Init failed.                                                                                               |
| `SDK_TURNED_OFF`      | Setup succeeded and panic mode is latched. The client exists. Public APIs stay blocked until panic clears. |
| `SDK_SHUTTING_DOWN`   | `Shutdown` started.                                                                                        |
| `SDK_SHUTDOWN`        | `Shutdown` finished.                                                                                       |
| `SDK_SHUTDOWN_FAILED` | `Shutdown` failed. A later `Shutdown()` can retry.                                                         |

## Init option and APIs

| Parameter               | Type                | Description                                                                                  |
| ----------------------- | ------------------- | -------------------------------------------------------------------------------------------- |
| `OnStatus` Optional     | `Action<SdkStatus>` | Receives `SdkStatus` updates during initialization, later panic latch changes, and shutdown. |
| `vwoClient.GetStatus()` | `SdkStatus`         | Current status of this client. Read the name from `Status`.                                  |
| `vwoClient.Shutdown()`  | `void`              | Stops the client. Status updates go to the same `OnStatus` callback.                         |

See [Initialization](https://developers.wingify.com/v2/docs/fme-dotnet-initialization).
