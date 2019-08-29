# Zion Key Management Service

Integration guide for creating a wallet using Zion Key Management Service

# 1. Introduction

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ZKMS (Zion Key Management Service) is a service which provides a way for developers to manage seed security built into HTC EXODUS devices, which integrate Zion protection. All secure operations (input pin, display seed, sign transaction…) will be performed by the trusted OS and no secure data exposed to the rest of Android.
 
 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/1.png" align="middle" width="700"></p>
    
<p align="center"> <b>Figure 1. ZKMS API call flow</b></p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The caller can access ZKMA(*1) which exported by the HTC Zion Vault app by binding ZKMS.

*1) ZKMA(Zion Key Management API) is a secure API set

|   | ZKMA  | ZKMS  |
|:-:|:-:|:-:|
Library name|  ZKMA.aar |  ZKMS.aar |   |
File Size| 7 MB~  | 20 KB~  |   |
Architecture| Direct call API via ZKMA library  | Call API via ZKMS service  |   |
HTC Zion Vault App| Unnecessary  |  Mandatory |   |

**Table 1. A comparison between ZKMA and ZKMS library**

# 2. Environment setup

ZKMS packaged as an AAR file that can be imported into any android app project.

## 2.1 Setup build.gradle
Step 1. Add the JitPack repository to your .\build.gradle.
```java
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```
Step 2. Add the dependency to .\app\build.gradle , ex: version is 3.3.0b  
```java
dependencies {
        implementation 'com.github.htczion:ZKMS:<version>'
}
```
The current AAR veraion: [![](https://jitpack.io/v/htczion/ZKMS.svg)](https://jitpack.io/#htczion/ZKMS)  


## 2.2 Build your wallet app

Press the “Make project” button or run the command below to build your app:
```java
    ./gradlew assembleRelease
```

## 2.3 Access ZKMS APIs
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;There are two ways for sdk users to access ZKMS APIs: (1) invoking app permissions and (2) APK signing.
### WAY 1: Invoking Zion Access permission from user
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The wallet app should declare the ACCESS_ZION permission in AndroiManifest.xml and implement the code for granting this permission. If the user grants Zion permission, your wallet app can then access ZKMS APIs.
```java
    <uses-permission android:name="com.htc.wallet.permission.ACCESS_ZION" />
```
 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/allow_Zion_Access_dialog.jpg" align="middle" width="280"></p>

This permission can also be found under app permissions in Android Settings.
<p align="center"><img 
src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/allow_Zion_Access_settings.png" align="middle" width="280"></p>

### WAY 2: Sign APK with HTC Zion signature
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The other way for a wallet app to access ZKMS APIs is checking APK's signature, which does not require a permission prompt. HTC Zion Vault APK will check ZKMS users to see if the APK with ZKMS is trusted by checking the  provider's signature in the form of a SHA-256 hash. For this to work, you should give us the SHA-256 hash of your provider signature. To get a SHA-256 hash, you can use the following terminal command:
```java
     $ keytool -list -v -keystore <keystore path> -alias <key alias> -storepass <store password> -keypass <key password>
```

For example:

```java
    $ keytool -list -v -keystore testkey.jks -alias testkey -storepass 123456 -keypass 123456
    ……
    MD5: 43:35:0D:09:CB:9B:8B:DA:72:0B:E2:00:BE:0B:59:F2
    SHA1: 28:A4:EC:BE:E6:DB:8B:F0:8B:21:96:6C:0A:29:45:83:94:C3:95:EA
    SHA256: 67:29:26:4A:CD:35:1A:15:D4:2F:3D:00:9B:31:BB:40:0E:5E:82:41:76:BD:73:15:D0:DE:4E:4C:DA:BE:48:1C
```
> Any ZKMS user should send their SHA-256 hash to the HTC RD contact window for verification.

## 2.4 API execution result
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Most functions in ZKMS return a value. Definitions are listed in the RESULT class. If a function doesn't seem to work, please check the return value in the RESULT class.
Return value definitions can be found at [https://github.com/htczion/ZKMA/blob/master/HtcWalletSDK/src/main/java/com/htc/htcwalletsdk/Export/RESULT.java](https://github.com/htczion/ZKMA/blob/master/HtcWalletSDK/src/main/java/com/htc/htcwalletsdk/Export/RESULT.java)


# 3. Build your wallet step by step
## 3.1 Bind ZKMS
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ZKMS is an Android service which provided by the HTC Zion Vault app, which requires an HTC EXODUS device.

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/3.png" align="middle" width="50"></p>
    
<p align="center"> <b>Figure 3. HTC Zion Vault App Icon</b></p>

To bind ZKMS, a wallet APP must implement the code snippet as below.
```java
ZKMSConnection mZKMSConnection = new ZKMSConnection();
private class ZKMSConnection implements ServiceConnection
{
    public void onServiceConnected(ComponentName name, IBinder binder)
    {
        try
        {
            mZKMS = IZKMS.Stub.asInterface(binder);
        }
        catch (Exception e)
        {
            e.printStackTrace();
        }
    }

    @Override
    public void onServiceDisconnected(ComponentName componentName)
    {
        // TODO: Error handling
    }
}
```
Once you have the mZKMS object, you can call ZKMS APIs.

```java
boolean bBind = bindService(intent, mZKMSConnection, Service.BIND_AUTO_CREATE);
if(bBind == true)
    Log.d(TAG, "bind ZKMS success!");
else
    Util.showUpdateDialog(sActivity, "ROM not support ZKMS.");
```
## 3.2 Initialize ZKMS

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Initialization prepares all resources and verifies that API function calls work correctly. For example, RESULT.E_SDK_SERVICE_TOO_OLD during initialization means the system service is too old to run, and to prompt the user to do a ROM update. Otherwise all APIs will return a failure or RuntimeException. The API requires two parameters to be provided by ZKMS: the API caller should provide the process ID (PID) and the ZKMS.aar version for validation by ZKMS.
```java
    int mPID = android.os.Process.myPid();
    String mZKMS_version = com.htc.wallet.server.BuildConfig.VERSION_NAME;
    int result = mZKMS.init(mPID, mZKMS_version);
    switch (result) {
        case RESULT.E_ZKMA_TOO_OLD:
            // App should prompt the user to update APK or ROM
            showUpdateDialog(mActivity, " PLEASE UPDATE Zion Vault APP or SYSTEM");
            break;
        case RESULT.E_SDK_ROM_SERVICE_TOO_OLD:
        case RESULT.E_SDK_ROM_TZAPI_TOO_OLD:
            // App should prompt the user to update ROM
            showUpdateDialog(mActivity, "PLEASE UPDATE YOUR SYSTEM");
            break;
        case RESULT.E_TEEKM_TAMPERED:
            // App should prompt the user it’s rooted device
            showUpdateDialog(mActivity, "SDK can't support Rooted device");
            break;

        default:
            Log.d(TAG, "init("+mPID+","+ mZKMS_version+") result=" + intValue);
    }
```
To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

### Compatibility:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Compatibility between ZKMA versions and ROM ApiVersion is described in README.md in the following format.:

    

    1.1.0 (0.0003.01010001)
    
    1.1.1
    
    1.1.2
    
    1.1.3
    
    1.2.0 (0.0004.01010005)
    
    1.2.1 (0.0004.01000006)
    
    2.0.0 , ZKMS_ver= 2.0.0

For example, 1.1.0 (0.0003.01010001) can be broken down like this:

&nbsp;&nbsp;&nbsp;&nbsp;`1.1.0` indicates ZKMA version based on the ZKMA.AAR version.

&nbsp;&nbsp;&nbsp;&nbsp;`0.0003.01010001` indicates the combined API version based on the ROM version.

&nbsp;&nbsp;&nbsp;&nbsp;The combined API version number can be further divided into three numbers and read as follows:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0: The HW wallet.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0003: A hexadecimal number referring to the ROM currentServiceVer.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;01010001: A hexadecimal number referring to the ROM currentTzapiVer.

`ZKMS_ver= 2.0.0` indicates the supported ZKMS version.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the combined API version field is empty, such as the listing for ZKMA 1.1.2, it means the ZKMA is compatible with the previous version, and no ROM update is necessary.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ZKMS is a service based on ZKMA. As such, the ZKMS version shouldn't be lower than the ZKMA version otherwise ZKMS will return the E_ZKMA_TOO_OLD error.

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/4.png" align="middle" width="700"></p>
    
<p align="center"> <b>Figure 4. Init API check sequence</b></p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To check Trust Zone compatibility of the ROM, the init API sequence will check minServiceVer and minTzApiVer. If the ROM is too old, ZKMS will return either E_SDK_ROM_SERVICE_TOO_OLD or E_SDK_ROM_TZAPI_TOO_OLD to the caller.

## 3.3 Getting the ZKMA version and API version
The current ZKMA version of HTC Zion Vault app can be gotten with the getModuleVersion function.
 ```java
 String SdkVersion= mZKMS.getModuleVersion();
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;API version information is distinct, and refers to the API level supported by your current EXODUS device hardware. If the API version is lower than the minimum defined by ZKMA, the app should show a dialog to prompt the user to update ROM.

  ```java
 String apiVersion= mZKMS.getApiVersion();
```

## 3.4 Check your device
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For security, ZKMS does not support rooted S-ON devices. If ZKMS detects this situation, it will return the error RESULT.E_TEEKM_TAMPERED to the developers. The isRooted function allows the developer to check if the device rooted at any point.

   ```java
int isRooted(); // 0: not root yet(RESULT.NOT_ROOTED), others: rooted or other errors
```
To prevent the Trust Zone blocked UI thread, the developer must call this API in a background thread.
## 3.5 Registering your wallet

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The ZKMS uses unique IDs to distinguish between callers of seed operations. These IDs are generated by register(). If there is any change in the parameters wallet_name or value, a new UID will be generated. This allows apps requiring multiple seeds to adjust the value parameter to get multiple IDs allowing access to different seeds.

```java
long unique_id = mZKMS.register(wallet_name, sha256);
```
If unique_id returns 0, registration has failed. Additionally, a wallet_name cannot be more than 32 characters.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To prevent the Trust Zone blocked UI thread, the developer must call this API in a background thread.

## 3.6 Creating a new seed for your wallet
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the user has not used cryptocurrency before, they will need to create a new wallet and generate new seeds. The createSeed function has been provided for this purpose. After invoking this function, the user will be prompted to set a passcode. Any seed-related function will prompt the user for this passcode.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Once the passcode setup is complete, the user will be asked to write down 12 words that represent their cryptographic seed (we call this the “12-word recovery phrase”). To ensure the user has accurately recorded the 12-word recovery phrase, they will be prompted to re-enter for confirmation before continuing.

```java
 int result = mZKMS.createSeed(unique_id);
```

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/5.png" align="middle" width="600"></p>
    
<p align="center"> <b>Figure 5-2. Seed creation process from the perspective of the user</b></p>

To prevent the Trust Zone blocked UI thread, the developer must call this API in a background thread.


## 3.7 Restoring an existing seed for your wallet

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the user has used cryptocurrency before, they may wish to restore an existing wallet instead of creating a new one. This capability is provided by restoreSeed(). The user need only enter their 12-word recovery phrase to restore their wallet. Users will also be prompted to set a passcode.

```java
  int result = mZKMS.restoreSeed(unique_id);
```

Prompt the user to enter their 12-word recovery phrase

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/6.png" align="middle" width="700"></p>
    
<p align="center"> <b>Figure 6. A guide to show the security UI for user to restore their seed</b></p>

To prevent Trust Zone blocked UI thread, the developer must call this API in background thread.
## 3.8 Checking for an existing seed 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;An app needs to be able to distinguish between use cases where the user needs to create a new wallet, restore an existing wallet, or let the user check current wallet details. This function can be used to check if the device has an existing seed and wallet. If there is no preexisting seed, the user has not completed wallet setup. Users should be prompted to create a wallet or restore an existing one.

```java
 int result = mZKMS.isSeedExists(unique_id);
```

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

## 3.9 Displaying the wallet seed

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When creating a new wallet, the user will be prompted to write down their 12-word recovery phrase. If the user has lost their recovery phrase, the wallet app can use this function to display the recovery phrase again so that the user can record it in a safe place.

```java
 int result = mZKMS.showSeed(unique_id);
```

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/7.png" align="middle" width="700"></p>
    
<p align="center"> <b>Figure 7. Trusted UI for the user to check their seed</b></p>

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

## 3.10 Retrieving the public key from a wallet seed to generate an account address.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Because different types of crypto currency have different algorithms to generate the wallet address, ZKMS does not provide a way to retrieve an account address. Instead, it provides a way to retrieve the public key. Once the key is obtained, apps can generate their own account addresses.

```java
// A holder for store your key
PublicKeyHolderParcel sendPublicKeyHolder, receivePublicKeyHolder;

// You can get a public key for send or receive purpose, index can be increased by SDK or parameter.
// coin_type: 0=BitCoin, 2=LiteCoin, 60=Ethereum
sendPublicKeyHolder = mZKMS.getSendPublicKey(unique_id, coin_type);
sendPublicKeyHolder = mZKMS.getSendPublicKeyWithIdx(unique_id, coin_type, keyIdx);
receivePublicKeyHolder = mZKMS.getReceivePublicKey(unique_id, coin_type);
receivePublicKeyHolder = mZKMS.getReceivePublicKeyWithIdx(unique_id, coin_type, keyIdx);
```
To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

### 3.10.1 Getting the extended public key
 
ZKMS can output xPub keys by [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki#path-levels) format.

```java
PublicKeyHolder accountxPubKey = mZKMS.getAccountExtPublicKey(long unique_id, int purpose, int coinType, int account);  // BIP44: m/purpose'/coin'/account'

PublicKeyHolder bipxPubKey = mZKMS.getBipExtPublicKey(long unique_id, int purpose, int coinType, int account, int change, int index);  // BIP44: m/purpose'/coin'/account/change/index'
```

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

### 3.10.1 Getting the extended public key
 
ZKMS can output the account xPub key in BIP44 format.

```java
PublicKeyHolder xPubKeyHolder = mZKMS.getAccountExtPublicKey(long unique_id, int purpose, int coinType, int account);  // BIP44: m/purpose'/coin'/account'
```

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.


## 3.11 Signing your transaction

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Wallet apps can use this function to transfer crytocurrency to other account addresses. Users are prompted for their passcode before executing the sign operation. Note: Signing operation will not upload the transaction on chains. Your app must upload it on its own.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;With the seed and public key, you can sign transactions as appropriate for your coin type. To sign a transaction, you will need to pass data in the JSON format - including all raw transaction data for the signTransaction function. Signed raw transaction data bytes will be returned by the byteArrayHolderParcel parameter.

```java
    int result = mZKMS.signTransaction(unique_id, coin_type, rates, strJson, byteArrayHolderParcel);
    // a byte array holder to receive the transaction data
    public class ByteArrayHolder {
        private static final int DEFAULT_ARRAY_SIZE = 2*1024; // 2KB
        public byte[] byteArray;
        public long receivedLength;
        public ByteArrayHolder() {
            byteArray = new byte[DEFAULT_ARRAY_SIZE];
            receivedLength = 0;
        }
    }
```

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

Json Examples:  
```js
    // A bitcoin JSON sample
    
    {
    
           "tx_version": "01",
    
           "tx_inputs_count": "01",
    
           "tx_inputs": [
    
            {
    
               "path": "m/44'/0'/0'/0/0",
    
               "tx_id": "9c6700b994e811bc6c4ca6c83a3776fafa4f720f06a2240d3efb451791aa7b8b",
    
               "tx_index": "00",
    
               "scriptSig": "4104e0bf225f8998c7e3dc99899ce2f08d87969ee1bdc0f0759941134f375fd1e8eecba4db44e3f76dce7fd16262c2ca9e93628eafde3d5a6ffa99ae13e74bbc54f6ac",
    
               "sequence": "ffffffff",
    
               "amount": "e86f7932"
    
              }
    
             ],
    
             "tx_outputs_count": "01",
    
             "tx_outputs": [
    
              {
    
               "amount": "48bc4631",
    
               "address": "3P14159f73E4gFr7JterCCQh9QjiTjiZrG"
    
              }
             ],

             "tx_changes_count": "01",
    
             "tx_changes": [
    
                 {
    
                     "path": "m/44'/0'/0'/0/0",
    
                     "amount": "002d3101"
    
                 }
    
              ],
    
              "lock_time": "1234"
    
    }
   ```
   ```js
    // A litecoin JSON sample
    
    {
    
          "tx_version": "01",
    
          "tx_inputs_count": "01",
    
          "tx_inputs": [
    
            {
    
             "path": "m/44'/02'/0'/0/0",
    
             "tx_id": "9c6700b994e811bc6c4ca6c83a3776fafa4f720f06a2240d3efb451791aa7b8b",
    
             "tx_index": "00",
    
             "scriptSig": "76a914feb5f43851477b22f68db0523351c4debbc67a7588ac",
    
             "sequence": "ffffffff",
    
             "amount": "e86f7932"
    
            }
    
          ],
    
    "tx_outputs_count": "01",
    
         "tx_outputs": [
    
          {
    
               "amount": "48bc4631",
    
               "address": "n4jjuARyw1nnHhta1fR5khPFS5i1BDakX6"
    
          }
    
         ],
    
    "tx_changes_count": "01",
    
      "tx_changes": [
    
       {
    
         "path": "m/44'/02'/0'/0/0",
    
         "amount": "002d3101"
    
       }
    
      ],
    
    "lock_time": "00"
    
    }
    
   ```
   ```js
    // A ethereum JSON sample
    
    {
    
      "path": "m/44'/60'/0'/0/0",
    
         "tx": {
    
           "nonce": "01",
    
           "gas_price": "09184e72a000",
    
           "gas_limit": "493e0",
    
           "to": "d8A7297522A2e30bE59f66e8CB2B06c89a50490c",
    
           "value": "38d7ea4c68000",
    
           "erc_flag": "0",
    
          "data": "",
    
           "chain_id": "04"
    
         }
    
    }
    
   ```
   ```js
    // A Ethereum ERC20 JSON sample
    
    {
    
       "path": "m/44'/60'/0'/0/0",
    
         "tx": {
    
             "nonce": "04",
    
             "gas_price": "0165a0bc00",
    
             "gas_limit": "928a",
    
             "to": "B8c77482e45F1F44dE1745F52C74426C631bDD52",
    
             "value": "",
    
             "erc_flag": "20",
    
             "data": "a9059cbb00000000000000000000000058a61a7144c8c7545794447a9a3e9a3d56066c200000000000000000000000000000000000000000000000001bc16d674ec80000",
    
             "chain_id": "04"
    
          }
    
    }
```
```js
// A Bitcoin Cash(BCH) JSON sample
{
  "tx_version": "02",
  "tx_inputs_count": "01",
  "tx_inputs": [
    {
      "path": "m/44'/145'/0'/0/0",
      "tx_id": "42a9afa7d0be8aa574ba9e5fd27f07c31610469eb86395de6f69386a259d43aa",
      "tx_index": "00",
      "scriptSig": "76a914c6ab328b8bd42e6986948b3e0206e2a33c5ff0ee88ac",
      "sequence": "FEFFFFFF",
      "amount": "80841e"
    }
  ],
  "tx_outputs_count": "01",
  "tx_outputs": [
    {
      "amount": "40420f",
      "address": "bitcoincash:qppfx64ss3k5smqj8v8yua28amsysdhdhv5ymjlr64"
    }
  ],
  "tx_changes_count": "01",
  "tx_changes": [
    {
      "path": "m/44'/145'/0'/0/0",
      "amount": "d63d0f"
    }
  ],
  "lock_time": "0"
}
```
```js
// A Ethereum Cash(ETH) JSON sample for ERC20
{

   "path":"m\/44'\/60'\/0'\/0\/0",

     "tx":{

        "nonce":"5",

        "gas_price":"12a05f200",

        "gas_limit":"5d82",

        "to":"0d8775f648430679a709e98d2b0cb6250d2887ef",

        "value":"",

        "erc_flag":"20",

        "data":"a9059cbb000000000000000000000000c24c375a77baf82750c46f1c76c809d5ad4c6769000000000000000000000000000000000000000000000003db72f26a08530000",

        "chain_id":"1"

     },

"currency":"USD",


   "extra": {

        "erc20_icon": "**<144*144 png image file raw data converted as HEX string>**",

        "erc20_symbol": "HAK",

        "erc20_displayname": "HAWK_TOKEN",

        "erc20_decimal": "18"

   }

}
```
```js
// A Ethereum Cash(ETH) JSON sample for ERC721
{

   "path": "m/44'/60'/0'/0/0",

     "tx" : {

        "nonce": "04",

        "gas_price": "0165a0bc00",

        "gas_limit": "493e0",

        "to": "B8c77482e45F1F44dE1745F52C74426C631bDD52",

        "value": "",

        "erc_flag": "721",

        "data": "a9059cbb00000000000000000000000058a61a7144c8c7545794447a9a3e9a3d56066c200000000000000000000000000000000000000000000000001bc16d674ec80000",

        "chain_id": "03"

     },

   "extra": {

        "erc20_icon": "**<144*144 png image file raw data converted as HEX string>**",

        "erc20_symbol": "ERC-721",

        "erc20_displayname": "Crypto Kitties"

   }

}
```

```js
// BNB send
{
  "path": "m/44'/714'/0'/0/0",
  "type": "send",
  "fee": "37500",
  "bnb": {
    "account_number":"147862",
    "chain_id":"Binance-Chain-Tigris",
    "data":null,
    "memo":"0to1",
    "msgs":[
      {
        "inputs":[
          {
            "address":"bnb1l5vpsz20c7h8kt6xk6rsdsa3z7c7swrqq6ze04",
            "coins":[
              {
                "amount":10000000,
                "denom":"BNB"
              }
            ]
          }
        ],
        "outputs":[
          {
            "address":"bnb1rd6sm3msuskvac59du4ms7z2777smvk4rknzdf",
            "coins":[
              {
                "amount":10000000,
                "denom":"BNB"
              }
            ]
          }
        ]
      }
    ],
    "sequence":"1",
    "source":"2"
  }
}
```

```js
// BNB buy order
{
	"path": "m/44'/714'/0'/0/0",
	"type": "order",
	"fee": "0",
    "bnb": {
		"account_number":"147862",
		"chain_id":"Binance-Chain-Tigris",
		"data":null,
		"memo":"",
		"msgs":[
			{
				"id":"FD1818094FC7AE7B2F46B68706C3B117B1E83860-3",
				"ordertype":2,
				"price":341124,
				"quantity":200000000,
				"sender":"bnb1l5vpsz20c7h8kt6xk6rsdsa3z7c7swrqq6ze04",
				"side":1,
				"symbol":"LTO-BDF_BNB",
				"timeinforce":3
			}
		],
		"sequence":"2",
		"source":"0"
	},
	"extra": {
		"displayname": "HAWK TOKEN",
		"dst_icon": "**<144*144 png image file raw data converted as HEX string>**"
	}
}

```

```js
// BNB sell order
{
	"path": "m/44'/714'/0'/0/0",
	"type": "order",
	"fee": "0",
    "bnb": {
		"account_number":"147862",
		"chain_id":"Binance-Chain-Tigris",
		"data":null,
		"memo":"",
		"msgs":[
			{
				"id":"FD1818094FC7AE7B2F46B68706C3B117B1E83860-4",
				"ordertype":2,
				"price":309825,
				"quantity":100000000,
				"sender":"bnb1l5vpsz20c7h8kt6xk6rsdsa3z7c7swrqq6ze04",
				"side":2,
				"symbol":"LTO-BDF_BNB",
				"timeinforce":3
			}
		],
		"sequence":"3",
		"source":"2"
	},
	"extra": {
		"displayname": "HAWK TOKEN",
		"dst_icon": "**<144*144 png image file raw data converted as HEX string>**"
	}
}

```



### 3.11.1 JSON format
JSON field definitions are set by each coin type.
In case of Bitcoin, JSON format is as follows:
```java
   {
     "tx_version": "01", // Bitcoin=1
     "tx_inputs_count": "01", 
     "tx_inputs": [
       {
         "path": "m/44'/0'/0'/0/0", // key path
         "tx_id": "9c6700b994e811bc6c4ca6c83a3776fafa4f720f06a2240d3efb451791aa7b8b", // Last transaction Hash
         "tx_index": "00",
         "scriptSig": "4104e0bf225f8998c7e3dc99899ce2f08d87969ee1bdc0f0759941134f375fd1e8eecba4db44e3f76dce7fd16262c2ca9e93628eafde3d5a6ffa99ae13e74bbc54f6ac",
         "sequence": "FEFFFFFF",
         "amount": "80841e" // ex:Little-Endian(0.02*100000000)=80841e
       }
     ],
     "tx_outputs_count": "01",
     "tx_outputs": [
       {
         "amount": "40420f", // ex:Little-Endian(0.01*100000000)=40420f 
         "address": "3P14159f73E4gFr7JterCCQh9QjiTjiZrG"
       }
     ],
     "tx_changes_count": "01",
     "tx_changes": [
       {
         "path": "m/44'/0'/0'/0/0",
         "amount": "d63d0f" // ex:Little-Endian(0.00099887*100000000)=d63d0f 
       }
     ],
     "lock_time": "0"
   }
```

The Transaction Fee will be calculated automatically by the formula as follows:
```
Fee = tx_inputs.amount - tx_outputs.amount - tx_changes.amount
```


### 3.11.2 JSON format examples:
A. BitCoin:  
```java

    // A bitcoin JSON sample
    {
        "tx_version": "01",
        "tx_inputs_count": "01",
        "tx_inputs": [
            {
                "path": "m/44'/0'/0'/0/0",
                "tx_id": "9c6700b994e811bc6c4ca6c83a3776fafa4f720f06a2240d3efb451791aa7b8b",
                "tx_index": "00",
                "scriptSig": "4104e0bf225f8998c7e3dc99899ce2f08d87969ee1bdc0f0759941134f375fd1e8eecba4db44e3f76dce7fd16262c2ca9e93628eafde3d5a6ffa99ae13e74bbc54f6ac",
                "sequence": "ffffffff",
                "amount": "e86f7932"
            }
        ],
        "tx_outputs_count": "01",
        "tx_outputs": [
            {
                "amount": "48bc4631",
                "address": "3P14159f73E4gFr7JterCCQh9QjiTjiZrG"
            }
        ],
        "tx_changes_count": "01",
        "tx_changes": [
            {
                "path": "m/44'/0'/0'/0/0",
                "amount": "002d3101"
            }
        ],
        "lock_time": "1234"
    }
```
B. Litecoin:  
```java
    // A litecoin JSON sample
    {
        "tx_version": "01",
        "tx_inputs_count": "01",
        "tx_inputs": [
            {
                "path": "m/44'/02'/0'/0/0",
                "tx_id": "9c6700b994e811bc6c4ca6c83a3776fafa4f720f06a2240d3efb451791aa7b8b",
                "tx_index": "00",
                "scriptSig": "76a914feb5f43851477b22f68db0523351c4debbc67a7588ac",
                "sequence": "ffffffff",
                "amount": "e86f7932"
            }
        ],
        "tx_outputs_count": "01",
        "tx_outputs": [
            {
                "amount": "48bc4631",
                "address": "n4jjuARyw1nnHhta1fR5khPFS5i1BDakX6"
            }
        ],
        "tx_changes_count": "01",
        "tx_changes": [
            {
                "path": "m/44'/02'/0'/0/0",
                "amount": "002d3101"
            }
        ],
        "lock_time": "00"
    }
```
C. Ethereum:  
```java
    // A ethereum JSON sample
    {
        "path": "m/44'/60'/0'/0/0",
        "tx": {
            "nonce": "01",
            "gas_price": "09184e72a000",
            "gas_limit": "493e0",
            "to": "d8A7297522A2e30bE59f66e8CB2B06c89a50490c",
            "value": "38d7ea4c68000",
            "erc_flag": "0",
            "data": "",
            "chain_id": "04"
        }
    }
```

```java
    // A Ethereum ERC20 JSON sample
    {
        "path": "m/44'/60'/0'/0/0",
        "tx": {
            "nonce": "04",
            "gas_price": "0165a0bc00",
            "gas_limit": "928a",
            "to": "B8c77482e45F1F44dE1745F52C74426C631bDD52",
            "value": "",
            "erc_flag": "20",
            "data": "a9059cbb00000000000000000000000058a61a7144c8c7545794447a9a3e9a3d56066c200000000000000000000000000000000000000000000000001bc16d674ec80000",
            "chain_id": "04"
        }
    }
```

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/all_signTransaction_noBCH.png" align="middle" width="700"></p>
    
<p align="center"> <b>Figure 8. Trusted UI for signing BTC/LTC/ETH transaction</b></p>

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

**Signing transaction for Ethereum ERC20:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For Ethereum ERC20 Trusted UI, the parameters of extra tag can be used for customizing the icons, background color, token name, full display name of token, and decimal amount for the Trusted UI. For example, if I assign my parameters in the extra tag as following JSON data format, and then the secure UI will show UI as these parameters.
```java
    {
        "path":"m\/44'\/60'\/0'\/0\/0",
        "tx":{
            "nonce":"5",
            "gas_price":"12a05f200",
            "gas_limit":"5d82",
            "to":"0d8775f648430679a709e98d2b0cb6250d2887ef",
            "value":"",
            "erc_flag":"20",
            "data":"a9059cbb000000000000000000000000c24c375a77baf82750c46f1c76c809d5ad4c6769000000000000000000000000000000000000000000000003db72f26a08530000",
            "chain_id":"1"
        },
        "currency":"USD",
        "extra": {
            "erc20_icon": "**<144*144 png image file raw data converted as HEX string>**",
            "erc20_symbol": "HAK",
            "erc20_displayname": "HAWK_TOKEN",
            "erc20_decimal": "18"
        }
    }
```
The parameters of extra tag are defined as follows:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;erc20_icon: ERC20 Token icon binary data, the icon is png file format and don’t exceed 144 X 144 pixels, please convert to HEX String before put on json field.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;erc20_symbol: ERC20 token name

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;erc20_displayname: full display name of ERC20 token

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;erc20_decimal: A decimal length for display (each token specifies a decimal length, the correct decimal length of the target token is required)

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/9.png" align="middle" width="280"></p>
    
<p align="center"> <b>Figure 9. Signing a transaction in the Trusted UI with an ERC20 extra tag </b></p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For Ethereum [ERC20 smart contract methods](https://theethereum.wiki/w/index.php/ERC20_Token_Standard), ZKMS supports the ERC20 transfer function with data parsing. For other functions, the trusted UI will show an unknown function with raw HEX data for user confirmation.

```java
    contract ERC20Interface {
        function totalSupply() public view returns (uint);
        function balanceOf(address tokenOwner) public view returns (uint balance);
        function allowance(address tokenOwner, address spender) public view returns (uint remaining);
        function transfer(address to, uint tokens) public returns (bool success); **// ZKMS support it now.**
        function approve(address spender, uint tokens) public returns (bool success);
        function transferFrom(address from, address to, uint tokens) public returns (bool success);

        event Transfer(address indexed from, address indexed to, uint tokens);
        event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
    }
```

**Signing transaction for Ethereum ERC721:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For Ethereum ERC721, the parameters of extra tag can be used to customize the icon and the full name of ERC721 token for secure UI. Unlike ERC20, the erc_flag and erc20_symbol for the ERC721 tag can’t be used for customizing the Trusted UI. For the Trusted UI display, erc_flag must be “721” and erc20_symbol must be "ERC-721". Assigning the parameters in the extra tag like following example JSON data format will cause the Trusted UI to be shown with the specified parameters.
```java
    {
        "path": "m/44'/60'/0'/0/0",
        "tx" : {
            "nonce": "04",
            "gas_price": "0165a0bc00",
            "gas_limit": "493e0",
            "to": "B8c77482e45F1F44dE1745F52C74426C631bDD52",
            "value": "",
            "erc_flag": "721",
            "data": "a9059cbb00000000000000000000000058a61a7144c8c7545794447a9a3e9a3d56066c200000000000000000000000000000000000000000000000001bc16d674ec80000",
            "chain_id": "03"
        }
    }
```

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/10.png" align="middle" width="280"></p>
    
<p align="center"> <b>Figure 10. Trusted UI for signing a ERC721 transaction</b></p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For Ethereum [ERC721 smart contract methods](http://erc721.org/), ZKMS only supports the ERC20 transfer method now. For data formats not supported by ZKMS, the Trusted UI signature screen shows an unknown method with raw HEX data for the user to confirm.

## 3.12  Clearing the current seed from your wallet


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If the user wants to create a new wallet, a wallet app needs to clear current wallet first. Clearing the current wallet completely is necessary for its continued security. To that end, the clearSeed function will clear all secure data related to the current wallet.

```java
int result = mZKMS.clearSeed(unique_id);
```
 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/11.png" align="middle" width="280"></p>
    
<p align="center"> <b>Figure 11. ‽Trusted UI for clearing an existing seed.‽</b></p>

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

## 3.13 Changing the passcode

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When you create a new wallet or restore an existing wallet, you will be asked to create the passcode to protect seed access. If it is decided that a passcode is inadequate or otherwise needs to be changed, the following function can be used:

```java
int result = mZKMS.changePIN(unique_id);
```
 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/12.png" align="middle" width="700"></p>
    
<p align="center"> <b>Figure 12. Trusted UI prompting the user to change their passcode</b></p>

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.
‽
## 3.14 Passcode confirmation
confirmPIN() can be used to prompt for passcode confirmation at any time through the Trusted UI.
‽
```java
int result = mZKMS.confirmPIN(unique_id, resId = 3);
```
 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/13.png" align="middle" width="280"></p>
    
<p align="center"> <b>Figure 13. Trusted UI prompting the user for passcode confirmation</b></p>

To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

## 3.15 Unregistering your wallet
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;unregister() releases the unique id, and it will also release seed data stored by ZKMS. If this function is called, the seed data will also be cleared.
```java
int result = mZKMS.unregister(wallet_name, sha256, unique_id);
```
To prevent the blocked Trust Zone UI thread, the developer must call this API in a background thread.

## 3.16 De-Initializing

This function releases all resources which allocated by ZKMS, and no future ZKMS functions will be executed.

```java
nt result = mZKMS.deinit(mPID);
```

## 3.17 Error Handling
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Error codes are delivered by return values, and are handled by ZKMS in three different types. Type1 refers to a normal behavior, like E_TEEKM_UI_BACK, E_TEEKM_UI_CANCEL and so on, and can be safely ignored. Type2 is a silent error, and will not show any UI prompt by ZKMS, and apps are required to handle this without a ZKMS error prompt, such as E_TEEKM_SEED_NOT_FOUND, E_TEEKM_TIME_TIMEOUT, E_SDK_ROM_SERVICE_TOO_OLD, E_SDK_ROM_TZAPI_TOO_OLD and so on. If the error code is neither type1 nor type2, ZKMS will handle it by through the default error dialog on the screen.

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/14.png" align="middle" width="700"></p>
    
<p align="center"> <b>‽Figure 14. Default error dialogs shown if an error is detected by ZKMS‽</b></p>

All error codes are defined in RESULT.java and are named accordingly.

## 3.18 Signing a Message
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ZKMS supports message signing. If message contains a non-ASCII character, the Trusted UI will show hex data instead of a readable string.

```java
int result = mZKMS.signMessage(unique_id, coin_type, strJson, ByteArrayHolderParcel);
```
### A. Ethereum coin
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Below is a sample Ethereum JSON message format for signing. The data fields in JSON only support ASCII strings. In the sample JSON data field, “48656c6c6f” is HEX string data of “Hello”. In other words, you must convert your ASCII string to HEX string data first, then put it into the data field for composing the input strJson parameter. The version field is implemented by [EIP191](https://eips.ethereum.org/EIPS/eip-191) and must be set to 0x45.
```java
    {
        "path": "m/44'/60'/0'/0/0",
        "message" : {
            "version": "45",
            "data": "48656c6c6f"
        }
    }
```
Message data in JSON should contain version and data tags.

 <p align="center"><img src="https://raw.githubusercontent.com/wiki/htczion/ZKMS/image/15.png" align="middle" width="280"></p>
    
<p align="center"> <b>Figure 15. Trusted UI message signing confirmation</b></p>

# 4. Demo  
This is a simple demo for API usage.  
```java
public class MainActivity extends AppCompatActivity {
    public static final String TAG = "MainActivity";
    private static Activity sActivity;
    private IZKMS mZKMS;
    public int mPID;
    int intValue = RESULT.UNKNOWN;
    String mZKMS_version;
    String mStrApiVersion;
    long uid;
    String wallet_name = "com.xxx.MyWallet";
    String sha256;
    Handler mHandler;
    HandlerThread mHandlerThread;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        sActivity = this;
        setContentView(R.layout.activity_main);
    }

    public void getPermissions(View v){ // 1. get ACCESS_ZION permission
        Intent intent = new Intent();
        intent.setClass(sActivity, TargetActivity.class);
        intent.setFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);
        startActivity(intent);
    }

    ZKMSConnection mZKMSConnection = new ZKMSConnection();
    private class ZKMSConnection implements ServiceConnection
    {
        public void onServiceConnected(ComponentName name, IBinder binder)
        {
            Log.i(TAG,"onServiceConnected");
            try
            {
                mZKMS = IZKMS.Stub.asInterface(binder);
            }
            catch (Exception e)
            {
                e.printStackTrace();
            }
        }

        @Override
        public void onServiceDisconnected(ComponentName componentName)
        {
            Log.i(TAG,"onServiceDisconnected");
        }
    }
    
    public void bindService(View v){ // 2. bind ZKMS Service
        Intent intent = new Intent();
        intent.setAction("com.htc.wallet.server.ZKMS");
        intent.setPackage("com.htc.wallet");
        boolean bBind = MainActivity.this.bindService(intent, mZKMSConnection, Service.BIND_AUTO_CREATE);
        if(bBind == true)
            Log.d(TAG, "bind ZKMS success!");
        else
            Log.d(TAG, "ROM not support ZKMS.");
    }

    public void demoAPIs(View v){ // 3. call ZKMS APIs in background thread
        if( mHandlerThread == null ) {
            mHandlerThread = new HandlerThread("ZKMS_BackgroundThread");
        }
        mHandlerThread.start();
        mHandler = new Handler(mHandlerThread.getLooper());
        mHandler.post(apiRunnable);
    }

    final Runnable apiRunnable = new Runnable() {
        @Override
        public void run() {
            try {
                if ((ActivityCompat.checkSelfPermission(sActivity, "com.htc.wallet.permission.ACCESS_ZION") != PackageManager.PERMISSION_GRANTED) ||
                   (mZKMS == null)) {
                    Toast.makeText(sActivity,"No ACCESS_ZION permission or bind ZKMS", Toast.LENGTH_LONG).show();
                    return;
                }
                // 3-1. init
                mPID = android.os.Process.myPid();
                mZKMS_version = com.htc.wallet.server.BuildConfig.VERSION_NAME;
                intValue = mZKMS.init(mPID, com.htc.wallet.server.BuildConfig.VERSION_NAME);
                // 3-2. getApiVersion
                mStrApiVersion = mZKMS.getApiVersion();
                // 3-3. register
                sha256 = Settings.Secure.getString(getContentResolver(), Settings.Secure.ANDROID_ID);
                uid = mZKMS.register(wallet_name, sha256);
                // 3-4. call ZKMS APIs..., ex: create Seed
                intValue = mZKMS.createSeed(uid);
            } catch (RemoteException e) {
                e.printStackTrace();
            }
        }
    };
}
```

![Simple Test App](https://github.com/hawkwei0921/TestZKMS/blob/master/document/demo_app.gif)  
