# Interface: SteamClient

[SteamWorksNamespace](../wiki/SteamWorks).SteamClient

## Table of contents

### Properties

- [BReleaseSteamPipe](../wiki/SteamWorks.SteamClient#breleasesteampipe)
- [BShutdownIfAllPipesClosed](../wiki/SteamWorks.SteamClient#bshutdownifallpipesclosed)
- [ConnectToGlobalUser](../wiki/SteamWorks.SteamClient#connecttoglobaluser)
- [CreateLocalUser](../wiki/SteamWorks.SteamClient#createlocaluser)
- [CreateSteamPipe](../wiki/SteamWorks.SteamClient#createsteampipe)
- [GetIPCCallCount](../wiki/SteamWorks.SteamClient#getipccallcount)
- [GetISteamAppList](../wiki/SteamWorks.SteamClient#getisteamapplist)
- [GetISteamApps](../wiki/SteamWorks.SteamClient#getisteamapps)
- [GetISteamController](../wiki/SteamWorks.SteamClient#getisteamcontroller)
- [GetISteamFriends](../wiki/SteamWorks.SteamClient#getisteamfriends)
- [GetISteamGameSearch](../wiki/SteamWorks.SteamClient#getisteamgamesearch)
- [GetISteamGameServer](../wiki/SteamWorks.SteamClient#getisteamgameserver)
- [GetISteamGameServerStats](../wiki/SteamWorks.SteamClient#getisteamgameserverstats)
- [GetISteamGenericInterface](../wiki/SteamWorks.SteamClient#getisteamgenericinterface)
- [GetISteamHTMLSurface](../wiki/SteamWorks.SteamClient#getisteamhtmlsurface)
- [GetISteamHTTP](../wiki/SteamWorks.SteamClient#getisteamhttp)
- [GetISteamInput](../wiki/SteamWorks.SteamClient#getisteaminput)
- [GetISteamInventory](../wiki/SteamWorks.SteamClient#getisteaminventory)
- [GetISteamMatchmaking](../wiki/SteamWorks.SteamClient#getisteammatchmaking)
- [GetISteamMatchmakingServers](../wiki/SteamWorks.SteamClient#getisteammatchmakingservers)
- [GetISteamMusic](../wiki/SteamWorks.SteamClient#getisteammusic)
- [GetISteamMusicRemote](../wiki/SteamWorks.SteamClient#getisteammusicremote)
- [GetISteamNetworking](../wiki/SteamWorks.SteamClient#getisteamnetworking)
- [GetISteamParentalSettings](../wiki/SteamWorks.SteamClient#getisteamparentalsettings)
- [GetISteamParties](../wiki/SteamWorks.SteamClient#getisteamparties)
- [GetISteamRemotePlay](../wiki/SteamWorks.SteamClient#getisteamremoteplay)
- [GetISteamRemoteStorage](../wiki/SteamWorks.SteamClient#getisteamremotestorage)
- [GetISteamScreenshots](../wiki/SteamWorks.SteamClient#getisteamscreenshots)
- [GetISteamUGC](../wiki/SteamWorks.SteamClient#getisteamugc)
- [GetISteamUser](../wiki/SteamWorks.SteamClient#getisteamuser)
- [GetISteamUserStats](../wiki/SteamWorks.SteamClient#getisteamuserstats)
- [GetISteamUtils](../wiki/SteamWorks.SteamClient#getisteamutils)
- [GetISteamVideo](../wiki/SteamWorks.SteamClient#getisteamvideo)
- [ReleaseUser](../wiki/SteamWorks.SteamClient#releaseuser)
- [SetLocalIPBinding](../wiki/SteamWorks.SteamClient#setlocalipbinding)
- [SetWarningMessageHook](../wiki/SteamWorks.SteamClient#setwarningmessagehook)

## Properties

### BReleaseSteamPipe

• **BReleaseSteamPipe**: (`hSteamPipe`: `number`) => `boolean`

#### Type declaration

▸ (`hSteamPipe`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamPipe` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2103](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2103)

___

### BShutdownIfAllPipesClosed

• **BShutdownIfAllPipesClosed**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2124](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2124)

___

### ConnectToGlobalUser

• **ConnectToGlobalUser**: (`hSteamPipe`: `number`) => `number`

#### Type declaration

▸ (`hSteamPipe`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamPipe` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2104](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2104)

___

### CreateLocalUser

• **CreateLocalUser**: (`phSteamPipe`: `unknown`, `eAccountType`: `EAccountType`) => `number`

#### Type declaration

▸ (`phSteamPipe`, `eAccountType`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `phSteamPipe` | `unknown` |
| `eAccountType` | `EAccountType` |

##### Returns

`number`

#### Defined in

[index.d.ts:2105](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2105)

___

### CreateSteamPipe

• **CreateSteamPipe**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2102](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2102)

___

### GetIPCCallCount

• **GetIPCCallCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2122](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2122)

___

### GetISteamAppList

• **GetISteamAppList**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2128](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2128)

___

### GetISteamApps

• **GetISteamApps**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2117](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2117)

___

### GetISteamController

• **GetISteamController**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2126](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2126)

___

### GetISteamFriends

• **GetISteamFriends**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2110](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2110)

___

### GetISteamGameSearch

• **GetISteamGameSearch**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2121](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2121)

___

### GetISteamGameServer

• **GetISteamGameServer**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2108](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2108)

___

### GetISteamGameServerStats

• **GetISteamGameServerStats**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2116](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2116)

___

### GetISteamGenericInterface

• **GetISteamGenericInterface**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2114](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2114)

___

### GetISteamHTMLSurface

• **GetISteamHTMLSurface**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2131](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2131)

___

### GetISteamHTTP

• **GetISteamHTTP**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2125](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2125)

___

### GetISteamInput

• **GetISteamInput**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2135](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2135)

___

### GetISteamInventory

• **GetISteamInventory**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2132](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2132)

___

### GetISteamMatchmaking

• **GetISteamMatchmaking**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2112](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2112)

___

### GetISteamMatchmakingServers

• **GetISteamMatchmakingServers**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2113](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2113)

___

### GetISteamMusic

• **GetISteamMusic**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2129](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2129)

___

### GetISteamMusicRemote

• **GetISteamMusicRemote**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2130](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2130)

___

### GetISteamNetworking

• **GetISteamNetworking**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2118](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2118)

___

### GetISteamParentalSettings

• **GetISteamParentalSettings**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2134](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2134)

___

### GetISteamParties

• **GetISteamParties**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2136](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2136)

___

### GetISteamRemotePlay

• **GetISteamRemotePlay**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2137](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2137)

___

### GetISteamRemoteStorage

• **GetISteamRemoteStorage**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2119](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2119)

___

### GetISteamScreenshots

• **GetISteamScreenshots**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2120](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2120)

___

### GetISteamUGC

• **GetISteamUGC**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2127](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2127)

___

### GetISteamUser

• **GetISteamUser**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2107](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2107)

___

### GetISteamUserStats

• **GetISteamUserStats**: (`hSteamUser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamUser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamUser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2115](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2115)

___

### GetISteamUtils

• **GetISteamUtils**: (`hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2111](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2111)

___

### GetISteamVideo

• **GetISteamVideo**: (`hSteamuser`: `number`, `hSteamPipe`: `number`, `pchVersion`: `string`) => `unknown`

#### Type declaration

▸ (`hSteamuser`, `hSteamPipe`, `pchVersion`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamuser` | `number` |
| `hSteamPipe` | `number` |
| `pchVersion` | `string` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2133](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2133)

___

### ReleaseUser

• **ReleaseUser**: (`hSteamPipe`: `number`, `hUser`: `number`) => `undefined`

#### Type declaration

▸ (`hSteamPipe`, `hUser`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamPipe` | `number` |
| `hUser` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2106](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2106)

___

### SetLocalIPBinding

• **SetLocalIPBinding**: (`unIP`: `unknown`, `usPort`: `number`) => `undefined`

#### Type declaration

▸ (`unIP`, `usPort`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unIP` | `unknown` |
| `usPort` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2109](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2109)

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

[index.d.ts:2123](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2123)
