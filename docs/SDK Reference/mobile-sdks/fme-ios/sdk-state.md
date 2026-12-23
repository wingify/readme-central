---
title: SDK State
deprecated: false
hidden: true
metadata:
  robots: index
---
Use \`sdkStateListener\` and \`getState\` to observe initialization and later panic changes. A splash screen or app-start gate can wait on \`SDKState\` without keeping its own flags.<br />The listener is optional. Existing integrations that only use the initialize success and failure completion behave as they do today.<br />Available in VWO FME iOS SDK releases after **1.85.0**.

## Usage

Set \`sdkStateListener\` on the init options, then call \`VWOFme.initialize\`. The listener receives each state change for that account. The initialize completion still reports success or failure. Retrieve the client with \`VWOFme.getInstance(accountId:sdkKey:)\`.<br />Compare states by case. \`SDKState.name\` is the cross-SDK lifecycle name (\`SDK_INITIALIZED\`, \`SDK_INIT_FAILED\`, and so on). Treat those names as part of the public contract.<br />Hop to the main queue before you touch UI. Events emitted before initialization work is scheduled run on the thread that called \`initialize\`. Later events run on the SDK background queue. The initialize completion handler runs on the main queue.<br />The listener lives on the init options, which the client holds. Keep view controller and view references out of it.

```swift
import VWO_FME

let options = VWOInitOptions(sdkKey: SDK_KEY, accountId: ACCOUNT_ID)
options.sdkStateListener = { state in
   DispatchQueue.main.async {
       switch state {
       case .initializing:
           showSplash()
       case .initialized, .turnedOff:
           showApp()
       case .initFailed, .notInitialized:
           showOfflineMode()
       @unknown default:
           break
       }
   }
}

VWOFme.initialize(options: options) { result in
   switch result {
   case .success:
       self.vwoClient = VWOFme.getInstance(accountId: ACCOUNT_ID, sdkKey: SDK_KEY)
       // Client is usable. When the first settings carry panic, getState() is .turnedOff
       // and public APIs stay blocked until panic clears.
   case .failure:
       // First init failed. getState() is .initFailed. A later initialize may retry.
       break
   }
}
```

Call \`getState\` when you need the current value without waiting for a callback. The static form works before a client exists, including while init is in flight. The instance form reports the account that client was created for. Both are safe from any thread and never block.

```swift
let state = VWOFme.getState(accountId: ACCOUNT_ID, sdkKey: SDK_KEY)
let ownState = vwoClient?.getState()
```

## What the SDK does

A successful init produces \`.initializing\`, then \`.initialized\`. The listener receives \`.initialized\` before the success completion. A failed first init produces \`.initializing\`, then \`.initFailed\`. The listener receives \`.initFailed\` before the failure completion.<br />If the first settings already carry panic, the success path is \`.initializing\`, then \`.turnedOff\`. Init still succeeds and the client is returned. Public APIs stay blocked until panic clears. A later panic latch emits \`.turnedOff\`. A panic clear emits \`.initialized\` again.<br />\`.initFailed\` means the first init failed: missing \`sdkKey\` or \`accountId\`, settings that could not be loaded, an invalid schema, or an exception. A failed first init leaves polling stopped. A later \`initialize\` for the same account may retry. A settings fetch or schema failure during polling leaves the current state unchanged.<br />\`.notInitialized\` means the account was never started, or was reset with \`clearInstance\` / \`clearAllInstances\`. Those clear calls reset the state without notifying the listener. Read \`getState\` after a clear.<br />When a settings fetch fails and a stored snapshot exists, init still succeeds from that snapshot, including when \`cachedSettingsExpiryTime\` is \`0\`. With no snapshot and no network, init fails with \`.initFailed\`.<br />A second \`initialize\` for an account that is already initializing receives \`.initializing\` on the listener and a failure on that call's completion. The in-flight init continues. Poll \`getState\` to observe completion, or reuse the client from the first call's success completion. A second \`initialize\` for an account that already initialized receives the current ready state (\`.initialized\`, or \`.turnedOff\` while panic is latched) and the success completion fires immediately with the already-initialized message.<br />A listener that throws is logged and ignored. Init still completes.<br />\`getState\` returns \`.notInitialized\` for an account that was never initialized or was cleared. After a failed first init it returns \`.initFailed\`. While panic is latched it returns \`.turnedOff\`. The instance form is bound to the account the client was created for. Changing \`accountId\` or \`sdkKey\` on a reused options object later leaves \`vwoClient.getState()\` on the original account.

## SDKState values

| Value               | Name                    | When                                                                                                       |
| :------------------ | :---------------------- | :--------------------------------------------------------------------------------------------------------- |
| \`.notInitialized\` | \`SDK_NOT_INITIALIZED\` | The account was never initialized, or was cleared via \`clearInstance\` / \`clearAllInstances\`.           |
| \`.initializing\`   | \`SDK_INITIALIZING\`    | \`initialize\` was accepted and setup is running.                                                          |
| \`.initialized\`    | \`SDK_INITIALIZED\`     | Setup finished and the client is usable. Fires again if panic clears later.                                |
| \`.initFailed\`     | \`SDK_INIT_FAILED\`     | First init failed. A later \`initialize\` for the same account may retry.                                  |
| \`.turnedOff\`      | \`SDK_TURNED_OFF\`      | Setup succeeded and panic mode is latched. The client exists. Public APIs stay blocked until panic clears. |

## Init option and APIs

| Parameter                          | Type                      | Description                                                                                      |
| :--------------------------------- | :------------------------ | :----------------------------------------------------------------------------------------------- |
| sdkStateListener Optional          | (SDKState) throws -> Void | Receives \`SDKState\` updates during initialization and later panic latch changes.               |
| VWOFme.getState(accountId:sdkKey:) | SDKState                  | Current state for that account. Works before a client exists, including while init is in flight. |
| vwoClient.getState()               | SDKState                  | Current state for the account this client was created for.                                       |

[See Initialization.](https://developers.wingify.com/v2/docs/fme-ios-initialization)
