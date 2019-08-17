RECENT CHANGES:

* (17 Aug 2019) Update for v1.0.4
* (26 Jul 2019) Creation for cocoa_grinwallet v1.0.x

These APIs support IOS ObjectC / Swift, and React-Native.

# Grin Wallet Cocoa API Guide
- [Wallet Initialization](#wallet-initialization)
  - [Wallet Init](#1-wallet-init)
  - [Get Wallet Mnemonic Phrases](#2-get-wallet-mnemonic-phrases)
  - [Wallet Recovery from Mnemonic Phrases](#3-wallet-recovery-from-mnemonic-phrases)
  - [Wallet Coins Restore from Chain](#4-wallet-coins-restore-from-chain-normally-after-a-recovery)
- [Wallet Status Query](#wallet-status-query)
  - [Query Wallet Balance](#1-query-wallet-balance)
  - [Query Wallet Transactions](#2-query-wallet-transactions)
  - [Query Single Transaction](#3-query-single-transaction)
  - [Query Wallet Outputs](#4-query-wallet-coins-ie-utxounspent-outputs)
- [Wallet Send and Receive](#wallet-send-and-receive)
  - [Send by Http / Https](#1-send-by-http--https)
  - [Send by Grin Relay](#2-send-by-grin-relay)
  - [Cancel a Transaction](#3-cancel-a-transaction)
  - [Listen to Receive the Transaction](#4-listen-to-receive-the-transaction)
- [File Transaction](#file-transaction)
  - [Create a File Transaction](#1-create-a-file-transaction)
  - [Receive a File Transaction](#2-receive-a-file-transaction)
  - [Finalize a File Transaction](#3-finalize-a-file-transaction)
  - [Post a File Transaction](#4-post-a-file-transaction)
- [Wallet Management](#wallet-management)
  - [Check Password](#1-check-password)
  - [Query Wallet Grin Relay Address](#2-query-wallet-address-grin-relay-bech32-address)
  - [Query Wallet Mnemonic Phrases](#3-query-wallet-mnemonic-phrases)
  - [Wallet Repair/Check](#4-wallet-repair-ie-a-wallet-check)
  - [Query Current Block Height](#5-query-current-block-height)
  - [Change Password](#6-change-password)
  - [Query 6-Code Relay Address](#7-relay-6-code-address-query)

## General Info

### Swift

You can find the APIs reference code [GrinBridge.swift](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/ios/GrinCode/GrinBridge.swift#L46-L160)

For a pure Swift caller, it need a little bit adaption in function signature to remove all the `@objc` and `resolve/reject` parts, and change the return type from `Void` to `String`.

<details>
 <summary>For example</summary>

this `listen` API need to changed from:
```Swift
    @objc func listen(_ state: String, resolve: RCTPromiseResolveBlock, reject: RCTPromiseRejectBlock) -> Void {
      var error: UInt8 = 0
      let cResult = grin_listen(state, &error)
      handleCResult(error:error, cResult:cResult!, resolve: resolve, reject: reject)
    }
```
to:
```Swift
    func listen(state: String) -> String {
      var error: UInt8 = 0
      let cResult = grin_listen(state, &error)
      return handleCResult(error:error, cResult:cResult!)
    }
```
A simple global replacement should work.
</details>

<details>
 <summary>btw, a reference of the `handleResult` function here.</summary>

```Swift
func handleCResult(error: UInt8, cResult: UnsafePointer<Int8>) -> Result<String, GrinWalletError> {
    let result = String(cString: cResult)
    cstr_free(cResult)
    switch error {
    case 0:
        return .success(result)
    case 2:
        print("not validated!")
        return .success(result)
    default:
        return .failure(GrinWalletError(code: Int(error), message: result))
    }
}
```

</details>


### Objective-C

If need Objective-C APIs, you can refer to [`GrinBridge.m`](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/ios/GrinCode/GrinBridge.m).

For a pure Objective-C caller, it need a little bit adaption in function signature to remove all the `RCT_EXTERN_METHOD` and `resolve/reject` parts, and add the return type as `NSString`.

<details>
 <summary>For example</summary>

this `listen` API need to changed from:
```Objective-C
RCT_EXTERN_METHOD(listen: (NSString*)state resolve:(RCTPromiseResolveBlock)resolve reject:(RCTPromiseRejectBlock)reject)
```
to:
```Objective-C
    (NSString*)listen: (NSString*)state
```
A simple global replacement should work.
</details>

### React-Native

And to provide the React-Native APIs, both [`GrinBridge.m`] and [`GrinCode-Bridging-Header.h`](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/ios/GrinCode-Bridging-Header.h) are needed, to open it for React-Native as NativeModules.

## Grin Wallet Cocoa APIs

### Wallet Initialization

#### 1. Wallet Init

- Swift
```Swift
func walletInit(state: String, password: String, is_12_phrases: Bool) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)walletInit:(NSString*)state password:(NSString*)password is_12_phrases:(BOOL)is_12_phrases 
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L79)
```Rust
NativeModules.GrinBridge.walletInit(JSON.stringify(walletState), walletState.password, false)
```

#### 2. Get Wallet Mnemonic Phrases
- Swift
```Swift
func walletPhrase(state: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)walletPhrase:(NSString*)state
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L82)
```Rust
const wallet1Mnemonic = await NativeModules.GrinBridge.walletPhrase(JSON.stringify(walletState))
```

#### 3. Wallet Recovery from Mnemonic Phrases
- Swift
```Swift
func walletRecovery(state: String, phrase: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)walletRecovery:(NSString*)state phrase:(NSString*)phrase
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L157)
```Rust
NativeModules.GrinBridge.walletRecovery(JSON.stringify(walletState), mnemonic)
```

#### 4. Wallet Coins Restore from Chain (normally after a `recovery`)
- Swift
```Swift
func walletRestore(state: String, startIndex: UInt64, batchSize: UInt64) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)walletRestore:(NSString*)state startIndex:(uint64_t)startIndex batchSize:(uint64_t)batchSize
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L166-L184)
```Rust
NativeModules.GrinBridge.walletRestore(JSON.stringify(walletState), startIndex, batchSize)
```

### Wallet Status Query

#### 1. Query Wallet Balance
- Swift
```Swift
func balance(state: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)balance:(NSString*)state
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L187-L198)
```Rust
NativeModules.GrinBridge.balance(JSON.stringify(walletState))
```

#### 2. Query Wallet Transactions
- Swift
```Swift
func txsGet(state: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txsGet:(NSString*)state
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L218-L229)
```Rust
const data = await NativeModules.GrinBridge.txsGet(JSON.stringify(walletState))
```

#### 3. Query Single Transaction
- Swift
```Swift
func txGet(_ state: String, txSlateId: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txGet:(NSString*)state txSlateId:(NSString*)txSlateId
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L236-L247)
```Rust
const data = await NativeModules.GrinBridge.txGet(JSON.stringify(walletState), slateId)
```

#### 4. Query Wallet Coins (i.e. UTXO(Unspent Outputs))
- Swift
```Swift
func outputsGet(state: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)outputsGet:(NSString*)state
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L269-L279)
```Rust
const data = await NativeModules.GrinBridge.outputsGet(JSON.stringify(walletState))
```

### Wallet Send and Receive

#### 1. Send by Http / Https

- Swift
```Swift
func txSend(_ state: String, amount: UInt64, selectionStrategy: String, message: String, targetSlateVersion: Int64, dest:String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txSend:(NSString*)state amount:(uint64_t)amount selectionStrategy:(NSString*)selectionStrategy message:(NSString*)message targetSlateVersion:(int64_t)targetSlateVersion dest:(NSString*)dest
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L286-L296)
```Rust
const slate = await NativeModules.GrinBridge.txSend(JSON.stringify(walletState),
                    10000000, 'smallest', 'a user message', -1, 'http://sga.grin.icu:13415')
```

#### 2. Send by [Grin Relay](https://github.com/gigglewallet/grinrelay)
Same API as [above](1-send-by-http--https) except the `dest` parameter is a grin relay address string.
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L312-L322)
```Rust
const slate2 = await NativeModules.GrinBridge.txSend(JSON.stringify(walletState),
                  10000000, 'smallest', 'a user message', -1, 'tn1-qgfaqdqy-vm8ryd2k6zfp6cm-359cs4gnudxhljm-d0v38yut4u9r7rg-93d4jp')
```

#### 3. Cancel a Transaction
- Swift
```Swift
func txCancel(state: String, txSlateId: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txCancel:(NSString*)state txSlateId:(NSString*)txSlateId
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L257-L263)
```Rust
await NativeModules.GrinBridge.txCancel(JSON.stringify(walletState), slateId)
```

#### 4. Listen to Receive the Transaction

Because it's too difficult or even impractical for a common mobile phone to listen on a socket for receiving the Grin transactions, in this grin wallet cocoa APIs, we get rid of the socket listening and use the open source [Grin Relay](https://github.com/gigglewallet/grinrelay) service for Grin transaction receiving.

So, we only listen on the wallet's Grin Relay address. To query the Grin Relay address of current wallet, please refer the [`address`](2-query-wallet-address-grin-relay-bech32-address) API.

- Swift
```Swift
func listen(_ state: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)listen:(NSString*)state
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L85-L87)
```Rust
NativeModules.GrinBridge.listen(JSON.stringify(walletState))
```

### File Transaction

#### 1. Create a File Transaction
**Note**: a very complex and insecure procedure for file transaction, strongly not proposed to use! unless you can encapsulate it with a secure transmission between transaction parties.

Use in the payer side, the payer use this API to create a file transaction, and the returned slate file need to be sent back to the payee.

- Swift
```Swift
func txCreate(state: String, amount: UInt64, selectionStrategy: String, message: String, targetSlateVersion: Int64) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txCreate:(NSString*)state amount:(uint64_t)amount selectionStrategy:(NSString*)selectionStrategy message:(NSString*)message targetSlateVersion:(int64_t)targetSlateVersion
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L204-L212)
```Rust
await NativeModules.GrinBridge.txCreate(JSON.stringify(walletState), 10000000, 'smallest', 'a user message', -1)
```

#### 2. Receive a File Transaction
**Note**: a very complex and insecure procedure for file transaction, strongly not proposed to use! unless you can encapsulate it with a secure transmission between transaction parties.

Use in the payee side, when the payee receive the payer's created file transaction, this `txReceive` need to be called and the returned slate file need to be sent back to the payer.

- Swift
```Swift
func txReceive(state: String, slateFilePath: String, message: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txReceive:(NSString*)state slateFilePath:(NSString*)slateFilePath message:(NSString*)message
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L367-L383)
```Rust
await NativeModules.GrinBridge.txReceive(JSON.stringify(wallet3State), fileName, 'a receive message')
```

#### 3. Finalize a File Transaction
**Note**: a very complex and insecure procedure for file transaction, strongly not proposed to use! unless you can encapsulate it with a secure transmission between transaction parties.

Use in the payer side, when the payer receive the payee's signed file transaction, this `txFinalize` need to be called and the returned slate file need to be post to the chain.

- Swift
```Swift
func txFinalize(state: String, slateFilePath: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txFinalize:(NSString*)state slateFilePath:(NSString*)slateFilePath
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L389-L405)
```Rust
await NativeModules.GrinBridge.txFinalize(JSON.stringify(walletState), fileName)
```

#### 4. Post a File Transaction
**Note**: a very complex and insecure procedure for file transaction, strongly not proposed to use! unless you can encapsulate it with a secure transmission between transaction parties.

As the last step of a file transaction, this `txPost` is used to post the finalized slate to the chain, which will be mined by the miner (i.e. packaged into a block).

- Swift
```Swift
func txPost(state: String, txSlateId: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)txPost:(NSString*)state txSlateId:(NSString*)txSlateId
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L409-L415)
```Rust
await NativeModules.GrinBridge.txPost(JSON.stringify(walletState), slateId)
```

### Wallet Management

#### 1. Check Password
- Swift
```Swift
func checkPassword(state:String, password: String) -> Result<String, GrinWalletError> 
```
- ObjectC
```objective-c
(NSString*)checkPassword:(NSString*)state password:(NSString*)password
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L119-L138)
```Rust
NativeModules.GrinBridge.checkPassword(JSON.stringify(walletState), 'my-wallet-password')
```

#### 2. Query Wallet Address (Grin Relay [Bech32 Address](https://github.com/gigglewallet/grinrelay/wiki/Bech32-Grin-Relay-Address))
- Swift
```Swift
func myRelayAddress(_ state: String) -> Result<String, GrinWalletError> 
```
- ObjectC
```objective-c
(NSString*)myRelayAddress:(NSString*)state
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L89-L92)
```Rust
const address_string = await NativeModules.GrinBridge.myRelayAddress(JSON.stringify(walletState))
```

#### 3. Query Wallet Mnemonic Phrases
Listed [above](2-get-wallet-mnemonic-phrases) in the wallet initialization.

#### 4. Wallet Repair (i.e. a wallet check)
- Swift
```Swift
func walletRepair(state: String, startIndex: UInt64, batchSize: UInt64, updateOutputs: Bool) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)walletRepair:(NSString*)state startIndex:(uint64_t)startIndex batchSize:(uint64_t)batchSize updateOutputs:(BOOL)updateOutputs
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L421-L444)
```Rust
NativeModules.GrinBridge.walletRepair(JSON.stringify(result), startIndex, batchSize, updateOutputs)
```

#### 5. Query Current Block Height
- Swift
```Swift
func height(state: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)height:(NSString*)state
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L95-L104)
```Rust
NativeModules.GrinBridge.height(JSON.stringify(walletState))
```

#### 6. Change Password
- Swift
```Swift
func changePassword(state:String, oldPassword: String, newPassword: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)changePassword:(NSString*)state oldPassword:(NSString*)oldPassword  newPassword:(NSString*)newPassword
```
- React-Native call example:
```Rust
NativeModules.GrinBridge.changePassword(JSON.stringify(walletState), oldPassword, newPassword)
```

#### 7. Relay 6-Code Address Query
- Swift
```Swift
func relayAddressQuery(state: String, sixCode: String) -> Result<String, GrinWalletError>
```
- ObjectC
```objective-c
(NSString*)relayAddressQuery:(NSString*)state sixCode:(NSString*)sixCode
```
- React-Native call [example](https://github.com/gigglewallet/giggle/blob/grinwallet-api-demo/react-native-wallet/App.js#L107-L116)
```Rust
NativeModules.GrinBridge.relayAddressQuery(JSON.stringify(walletState), '5rq8yz')
```
