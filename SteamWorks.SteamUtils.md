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

[index.d.ts:2157](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2157)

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

[index.d.ts:2158](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2158)

___

### DismissFloatingGamepadTextInput

• **DismissFloatingGamepadTextInput**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2176](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2176)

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

[index.d.ts:2171](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2171)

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

[index.d.ts:2152](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2152)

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

[index.d.ts:2153](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2153)

___

### GetAppID

• **GetAppID**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2149](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2149)

___

### GetConnectedUniverse

• **GetConnectedUniverse**: () => `EUniverse`

#### Type declaration

▸ (): `EUniverse`

##### Returns

`EUniverse`

#### Defined in

[index.d.ts:2143](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2143)

___

### GetCurrentBatteryPower

• **GetCurrentBatteryPower**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2148](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2148)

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

[index.d.ts:2161](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2161)

___

### GetEnteredGamepadTextLength

• **GetEnteredGamepadTextLength**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2160](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2160)

___

### GetIPCCallCount

• **GetIPCCallCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2154](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2154)

___

### GetIPCountry

• **GetIPCountry**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2145](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2145)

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

[index.d.ts:2172](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2172)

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

[index.d.ts:2147](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2147)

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

[index.d.ts:2146](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2146)

___

### GetSecondsSinceAppActive

• **GetSecondsSinceAppActive**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2141](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2141)

___

### GetSecondsSinceComputerActive

• **GetSecondsSinceComputerActive**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2142](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2142)

___

### GetServerRealTime

• **GetServerRealTime**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2144](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2144)

___

### GetSteamUILanguage

• **GetSteamUILanguage**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2162](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2162)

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

[index.d.ts:2170](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2170)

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

[index.d.ts:2151](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2151)

___

### IsOverlayEnabled

• **IsOverlayEnabled**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2156](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2156)

___

### IsSteamChinaLauncher

• **IsSteamChinaLauncher**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2169](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2169)

___

### IsSteamInBigPictureMode

• **IsSteamInBigPictureMode**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2165](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2165)

___

### IsSteamRunningInVR

• **IsSteamRunningInVR**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2163](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2163)

___

### IsSteamRunningOnSteamDeck

• **IsSteamRunningOnSteamDeck**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2173](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2173)

___

### IsVRHeadsetStreamingEnabled

• **IsVRHeadsetStreamingEnabled**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2167](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2167)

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

[index.d.ts:2175](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2175)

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

[index.d.ts:2164](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2164)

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

[index.d.ts:2150](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2150)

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

[index.d.ts:2168](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2168)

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

[index.d.ts:2155](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2155)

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

[index.d.ts:2174](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2174)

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

[index.d.ts:2159](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2159)

___

### StartVRDashboard

• **StartVRDashboard**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2166](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2166)
