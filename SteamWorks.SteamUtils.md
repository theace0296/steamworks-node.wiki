# Interface: SteamUtils

[SteamWorksNamespace](../wiki/SteamWorks).SteamUtils

## Table of contents

### Properties

- [BOverlayNeedsPresent](../wiki/SteamWorks.SteamUtils#boverlayneedspresent)
- [CheckFileSignature](../wiki/SteamWorks.SteamUtils#checkfilesignature)
- [DismissFloatingGamepadTextInput](../wiki/SteamWorks.SteamUtils#dismissfloatinggamepadtextinput)
- [FilterText](../wiki/SteamWorks.SteamUtils#filtertext)
- [GetAPICallFailureReason](../wiki/SteamWorks.SteamUtils#getapicallfailurereason)
- [GetAPICallResult](../wiki/SteamWorks.SteamUtils#getapicallresult)
- [GetAppID](../wiki/SteamWorks.SteamUtils#getappid)
- [GetConnectedUniverse](../wiki/SteamWorks.SteamUtils#getconnecteduniverse)
- [GetCurrentBatteryPower](../wiki/SteamWorks.SteamUtils#getcurrentbatterypower)
- [GetEnteredGamepadTextInput](../wiki/SteamWorks.SteamUtils#getenteredgamepadtextinput)
- [GetEnteredGamepadTextLength](../wiki/SteamWorks.SteamUtils#getenteredgamepadtextlength)
- [GetIPCCallCount](../wiki/SteamWorks.SteamUtils#getipccallcount)
- [GetIPCountry](../wiki/SteamWorks.SteamUtils#getipcountry)
- [GetIPv6ConnectivityState](../wiki/SteamWorks.SteamUtils#getipv6connectivitystate)
- [GetImageRGBA](../wiki/SteamWorks.SteamUtils#getimagergba)
- [GetImageSize](../wiki/SteamWorks.SteamUtils#getimagesize)
- [GetSecondsSinceAppActive](../wiki/SteamWorks.SteamUtils#getsecondssinceappactive)
- [GetSecondsSinceComputerActive](../wiki/SteamWorks.SteamUtils#getsecondssincecomputeractive)
- [GetServerRealTime](../wiki/SteamWorks.SteamUtils#getserverrealtime)
- [GetSteamUILanguage](../wiki/SteamWorks.SteamUtils#getsteamuilanguage)
- [InitFilterText](../wiki/SteamWorks.SteamUtils#initfiltertext)
- [IsAPICallCompleted](../wiki/SteamWorks.SteamUtils#isapicallcompleted)
- [IsOverlayEnabled](../wiki/SteamWorks.SteamUtils#isoverlayenabled)
- [IsSteamChinaLauncher](../wiki/SteamWorks.SteamUtils#issteamchinalauncher)
- [IsSteamInBigPictureMode](../wiki/SteamWorks.SteamUtils#issteaminbigpicturemode)
- [IsSteamRunningInVR](../wiki/SteamWorks.SteamUtils#issteamrunninginvr)
- [IsSteamRunningOnSteamDeck](../wiki/SteamWorks.SteamUtils#issteamrunningonsteamdeck)
- [IsVRHeadsetStreamingEnabled](../wiki/SteamWorks.SteamUtils#isvrheadsetstreamingenabled)
- [SetGameLauncherMode](../wiki/SteamWorks.SteamUtils#setgamelaunchermode)
- [SetOverlayNotificationInset](../wiki/SteamWorks.SteamUtils#setoverlaynotificationinset)
- [SetOverlayNotificationPosition](../wiki/SteamWorks.SteamUtils#setoverlaynotificationposition)
- [SetVRHeadsetStreamingEnabled](../wiki/SteamWorks.SteamUtils#setvrheadsetstreamingenabled)
- [SetWarningMessageHook](../wiki/SteamWorks.SteamUtils#setwarningmessagehook)
- [ShowFloatingGamepadTextInput](../wiki/SteamWorks.SteamUtils#showfloatinggamepadtextinput)
- [ShowGamepadTextInput](../wiki/SteamWorks.SteamUtils#showgamepadtextinput)
- [StartVRDashboard](../wiki/SteamWorks.SteamUtils#startvrdashboard)

## Properties

### BOverlayNeedsPresent

• **BOverlayNeedsPresent**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2248](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2248)

___

### CheckFileSignature

• **CheckFileSignature**: (`szFileName`: `string`) => `Promise`<{ `m_eCheckFileSignature`: `ECheckFileSignature`  }\>

#### Type declaration

▸ (`szFileName`): `Promise`<{ `m_eCheckFileSignature`: `ECheckFileSignature`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `szFileName` | `string` |

##### Returns

`Promise`<{ `m_eCheckFileSignature`: `ECheckFileSignature`  }\>

#### Defined in

[index.d.ts:2249](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2249)

___

### DismissFloatingGamepadTextInput

• **DismissFloatingGamepadTextInput**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2267](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2267)

___

### FilterText

• **FilterText**: (`eContext`: `ETextFilteringContext`, `sourceSteamID`: `unknown`, `pchInputMessage`: `string`, `pchOutFilteredText`: `string`, `nByteSizeOutFilteredText`: `number`) => `number`

#### Type declaration

▸ (`eContext`, `sourceSteamID`, `pchInputMessage`, `pchOutFilteredText`, `nByteSizeOutFilteredText`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eContext` | `ETextFilteringContext` |
| `sourceSteamID` | `unknown` |
| `pchInputMessage` | `string` |
| `pchOutFilteredText` | `string` |
| `nByteSizeOutFilteredText` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2262](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2262)

___

### GetAPICallFailureReason

• **GetAPICallFailureReason**: (`hSteamAPICall`: `number`) => `ESteamAPICallFailure`

#### Type declaration

▸ (`hSteamAPICall`): `ESteamAPICallFailure`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamAPICall` | `number` |

##### Returns

`ESteamAPICallFailure`

#### Defined in

[index.d.ts:2243](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2243)

___

### GetAPICallResult

• **GetAPICallResult**: (`hSteamAPICall`: `number`, `pCallback`: `unknown`, `cubCallback`: `number`, `iCallbackExpected`: `number`, `pbFailed`: `unknown`) => `boolean`

#### Type declaration

▸ (`hSteamAPICall`, `pCallback`, `cubCallback`, `iCallbackExpected`, `pbFailed`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamAPICall` | `number` |
| `pCallback` | `unknown` |
| `cubCallback` | `number` |
| `iCallbackExpected` | `number` |
| `pbFailed` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2244](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2244)

___

### GetAppID

• **GetAppID**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2240](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2240)

___

### GetConnectedUniverse

• **GetConnectedUniverse**: () => `EUniverse`

#### Type declaration

▸ (): `EUniverse`

##### Returns

`EUniverse`

#### Defined in

[index.d.ts:2234](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2234)

___

### GetCurrentBatteryPower

• **GetCurrentBatteryPower**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2239](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2239)

___

### GetEnteredGamepadTextInput

• **GetEnteredGamepadTextInput**: (`pchText`: `string`, `cchText`: `number`) => `boolean`

#### Type declaration

▸ (`pchText`, `cchText`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchText` | `string` |
| `cchText` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2252](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2252)

___

### GetEnteredGamepadTextLength

• **GetEnteredGamepadTextLength**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2251](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2251)

___

### GetIPCCallCount

• **GetIPCCallCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2245](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2245)

___

### GetIPCountry

• **GetIPCountry**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2236](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2236)

___

### GetIPv6ConnectivityState

• **GetIPv6ConnectivityState**: (`eProtocol`: `ESteamIPv6ConnectivityProtocol`) => `ESteamIPv6ConnectivityState`

#### Type declaration

▸ (`eProtocol`): `ESteamIPv6ConnectivityState`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eProtocol` | `ESteamIPv6ConnectivityProtocol` |

##### Returns

`ESteamIPv6ConnectivityState`

#### Defined in

[index.d.ts:2263](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2263)

___

### GetImageRGBA

• **GetImageRGBA**: (`iImage`: `number`, `pubDest`: `number`, `nDestBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`iImage`, `pubDest`, `nDestBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iImage` | `number` |
| `pubDest` | `number` |
| `nDestBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2238](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2238)

___

### GetImageSize

• **GetImageSize**: (`iImage`: `number`, `pnWidth`: `number`, `pnHeight`: `number`) => `boolean`

#### Type declaration

▸ (`iImage`, `pnWidth`, `pnHeight`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iImage` | `number` |
| `pnWidth` | `number` |
| `pnHeight` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2237](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2237)

___

### GetSecondsSinceAppActive

• **GetSecondsSinceAppActive**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2232](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2232)

___

### GetSecondsSinceComputerActive

• **GetSecondsSinceComputerActive**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2233](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2233)

___

### GetServerRealTime

• **GetServerRealTime**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2235](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2235)

___

### GetSteamUILanguage

• **GetSteamUILanguage**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2253](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2253)

___

### InitFilterText

• **InitFilterText**: (`unFilterOptions`: `number`) => `boolean`

#### Type declaration

▸ (`unFilterOptions`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unFilterOptions` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2261](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2261)

___

### IsAPICallCompleted

• **IsAPICallCompleted**: (`hSteamAPICall`: `number`, `pbFailed`: `unknown`) => `boolean`

#### Type declaration

▸ (`hSteamAPICall`, `pbFailed`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamAPICall` | `number` |
| `pbFailed` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2242](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2242)

___

### IsOverlayEnabled

• **IsOverlayEnabled**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2247](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2247)

___

### IsSteamChinaLauncher

• **IsSteamChinaLauncher**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2260](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2260)

___

### IsSteamInBigPictureMode

• **IsSteamInBigPictureMode**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2256](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2256)

___

### IsSteamRunningInVR

• **IsSteamRunningInVR**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2254](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2254)

___

### IsSteamRunningOnSteamDeck

• **IsSteamRunningOnSteamDeck**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2264](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2264)

___

### IsVRHeadsetStreamingEnabled

• **IsVRHeadsetStreamingEnabled**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2258](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2258)

___

### SetGameLauncherMode

• **SetGameLauncherMode**: (`bLauncherMode`: `boolean`) => `undefined`

#### Type declaration

▸ (`bLauncherMode`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bLauncherMode` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2266](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2266)

___

### SetOverlayNotificationInset

• **SetOverlayNotificationInset**: (`nHorizontalInset`: `number`, `nVerticalInset`: `number`) => `undefined`

#### Type declaration

▸ (`nHorizontalInset`, `nVerticalInset`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nHorizontalInset` | `number` |
| `nVerticalInset` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2255](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2255)

___

### SetOverlayNotificationPosition

• **SetOverlayNotificationPosition**: (`eNotificationPosition`: `ENotificationPosition`) => `undefined`

#### Type declaration

▸ (`eNotificationPosition`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eNotificationPosition` | `ENotificationPosition` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2241](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2241)

___

### SetVRHeadsetStreamingEnabled

• **SetVRHeadsetStreamingEnabled**: (`bEnabled`: `boolean`) => `undefined`

#### Type declaration

▸ (`bEnabled`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bEnabled` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2259](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2259)

___

### SetWarningMessageHook

• **SetWarningMessageHook**: (`pFunction`: `unknown`) => `undefined`

#### Type declaration

▸ (`pFunction`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pFunction` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2246](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2246)

___

### ShowFloatingGamepadTextInput

• **ShowFloatingGamepadTextInput**: (`eKeyboardMode`: `EFloatingGamepadTextInputMode`, `nTextFieldXPosition`: `number`, `nTextFieldYPosition`: `number`, `nTextFieldWidth`: `number`, `nTextFieldHeight`: `number`) => `boolean`

#### Type declaration

▸ (`eKeyboardMode`, `nTextFieldXPosition`, `nTextFieldYPosition`, `nTextFieldWidth`, `nTextFieldHeight`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eKeyboardMode` | `EFloatingGamepadTextInputMode` |
| `nTextFieldXPosition` | `number` |
| `nTextFieldYPosition` | `number` |
| `nTextFieldWidth` | `number` |
| `nTextFieldHeight` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2265](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2265)

___

### ShowGamepadTextInput

• **ShowGamepadTextInput**: (`eInputMode`: `EGamepadTextInputMode`, `eLineInputMode`: `EGamepadTextInputLineMode`, `pchDescription`: `string`, `unCharMax`: `number`, `pchExistingText`: `string`) => `boolean`

#### Type declaration

▸ (`eInputMode`, `eLineInputMode`, `pchDescription`, `unCharMax`, `pchExistingText`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eInputMode` | `EGamepadTextInputMode` |
| `eLineInputMode` | `EGamepadTextInputLineMode` |
| `pchDescription` | `string` |
| `unCharMax` | `number` |
| `pchExistingText` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2250](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2250)

___

### StartVRDashboard

• **StartVRDashboard**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2257](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2257)
