---
title: SDK State
deprecated: false
hidden: true
metadata:
  robots: index
---
Use `sdkStateListener` and `getState` to observe initialization and later panic changes. A splash screen or app-start gate can wait on `SDKState` without keeping its own flags.

The listener is optional. Existing integrations that only use the init success and failure callbacks behave as they do today.

Available in Wingify FM Android SDK **2.0.0** and later.

## Usage

Set `sdkStateListener` on the init options, then call `Wingify.init`. The listener receives each state change for that account. The init success callback still delivers the client.

Compare states by name. Treat the names as part of the public contract.

Hop to the main thread before you touch UI. Events emitted before initialization work is scheduled run on the thread that called `init`. Later events run on the SDK background dispatcher.

The listener lives on the init options, which the client holds. Keep `Activity` and `View` references out of it.

```kotlin Kotlin
import com.wingify.Wingify
import com.wingify.SDKState
import com.wingify.interfaces.IWingifyInitCallback
import com.wingify.interfaces.IWingifySdkStateListener
import com.wingify.models.user.WingifyInitOptions

val initOptions = WingifyInitOptions()
initOptions.sdkKey = SDK_KEY
initOptions.accountId = ACCOUNT_ID
initOptions.sdkStateListener = IWingifySdkStateListener { state ->
    when (state) {
        SDKState.SDK_INITIALIZING -> showSplash()
        SDKState.SDK_INITIALIZED -> showApp()
        SDKState.SDK_TURNED_OFF -> showApp()
        SDKState.SDK_INIT_FAILED, SDKState.SDK_NOT_INITIALIZED -> showOfflineMode()
    }
}

Wingify.init(initOptions, object : IWingifyInitCallback {
    override fun wingifyInitSuccess(wingify: Wingify, message: String) {
        this@MyActivity.wingifyClient = wingify
        // Client is usable. When the first settings carry panic, getState() is SDK_TURNED_OFF
        // and public APIs stay blocked until panic clears.
    }

    override fun wingifyInitFailed(message: String) {
        // First init failed. getState() is SDK_INIT_FAILED. A later init may retry.
    }
})
```

```java Java
import com.wingify.Wingify;
import com.wingify.SDKState;
import com.wingify.interfaces.IWingifyInitCallback;
import com.wingify.interfaces.IWingifySdkStateListener;
import com.wingify.models.user.WingifyInitOptions;

WingifyInitOptions initOptions = new WingifyInitOptions();
initOptions.setSdkKey(SDK_KEY);
initOptions.setAccountId(ACCOUNT_ID);
initOptions.setSdkStateListener(state -> {
    if (state == SDKState.SDK_INITIALIZING) {
        showSplash();
    } else if (state == SDKState.SDK_INITIALIZED || state == SDKState.SDK_TURNED_OFF) {
        showApp();
    } else {
        showOfflineMode();
    }
});

Wingify.init(initOptions, new IWingifyInitCallback() {
    @Override
    public void wingifyInitSuccess(@NonNull Wingify wingify, @NonNull String message) {
        MyActivity.this.wingifyClient = wingify;
        // Client is usable. When the first settings carry panic, getState() is SDK_TURNED_OFF
        // and public APIs stay blocked until panic clears.
    }

    @Override
    public void wingifyInitFailed(@NonNull String message) {
        // First init failed. getState() is SDK_INIT_FAILED. A later init may retry.
    }
});
```

Call `getState` when you need the current value without waiting for a callback. The static form works before a client exists, including while init is in flight. The instance form reports the account that client was created for. Both are safe from any thread and never block.

```kotlin Kotlin
val state = Wingify.getState(ACCOUNT_ID, SDK_KEY)
val ownState = wingifyClient.getState()
```

```java Java
SDKState state = Wingify.getState(ACCOUNT_ID, SDK_KEY);
SDKState ownState = wingifyClient.getState();
```

## What the SDK does

A successful init produces `SDK_INITIALIZING`, then `SDK_INITIALIZED`. The listener receives `SDK_INITIALIZED` before `wingifyInitSuccess`. A failed first init produces `SDK_INITIALIZING`, then `SDK_INIT_FAILED`. The listener receives `SDK_INIT_FAILED` before `wingifyInitFailed`.

If the first settings already carry panic, the success path is `SDK_INITIALIZING`, then `SDK_TURNED_OFF`. Init still succeeds and the client is returned. Public APIs stay blocked until panic clears. A later panic latch emits `SDK_TURNED_OFF`. A panic clear emits `SDK_INITIALIZED` again.

`SDK_INIT_FAILED` means the first init failed: missing `sdkKey` or `accountId`, settings that could not be loaded, an invalid schema, or an exception. A failed first init leaves polling stopped. A later `init` for the same account may retry. A settings fetch or schema failure during polling leaves the current state unchanged.

`SDK_NOT_INITIALIZED` means the account was never started, or was reset with `clearInstance` / `clearAllInstances`. Those clear calls reset the state without notifying the listener. Read `getState` after a clear.

When a settings fetch fails and a stored snapshot exists, init still succeeds from that snapshot, including when `cachedSettingsExpiryTime` is `0`. With no snapshot and no network, init fails with `SDK_INIT_FAILED`.

A second `init` for an account that is already initializing receives `SDK_INITIALIZING` on the listener and a failure on that call's init callback. The in-flight init continues. Poll `getState` to observe completion, or reuse the client from the first call's success callback. A second `init` for an account that already initialized receives the current ready state (`SDK_INITIALIZED`, or `SDK_TURNED_OFF` while panic is latched) and the success callback fires immediately with the cached client.

A listener that throws is logged and ignored. Init still completes.

`getState` returns `SDK_NOT_INITIALIZED` for an account that was never initialized or was cleared. After a failed first init it returns `SDK_INIT_FAILED`. While panic is latched it returns `SDK_TURNED_OFF`. The instance form is bound to the account the client was created for. Changing `accountId` or `sdkKey` on a reused options object later leaves `wingifyClient.getState()` on the original account.

## SDKState values

| Value                 | When                                                                                                       |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| `SDK_NOT_INITIALIZED` | The account was never initialized, or was cleared via `clearInstance` / `clearAllInstances`.               |
| `SDK_INITIALIZING`    | `init()` was accepted and setup is running.                                                                |
| `SDK_INITIALIZED`     | Setup finished and the client is usable. Fires again if panic clears later.                                |
| `SDK_INIT_FAILED`     | First init failed. A later `init` for the same account may retry.                                          |
| `SDK_TURNED_OFF`      | Setup succeeded and panic mode is latched. The client exists. Public APIs stay blocked until panic clears. |

## Init option and APIs

| Parameter                           | Type                     | Description                                                                                                   |
| ----------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| sdkStateListener Optional           | IWingifySdkStateListener | Receives `SDKState` updates during initialization and later panic latch changes. Java: `setSdkStateListener`. |
| Wingify.getState(accountId, sdkKey) | SDKState                 | Current state for that account. Works before a client exists, including while init is in flight.              |
| wingifyClient.getState()            | SDKState                 | Current state for the account this client was created for.                                                    |

[See Initialization.](https://developers.wingify.com/v3/docs/fme-android-initialization)
