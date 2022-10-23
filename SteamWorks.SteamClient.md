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

[index.d.ts:2079](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2079)

___

### BShutdownIfAllPipesClosed

• **BShutdownIfAllPipesClosed**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2100](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2100)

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

[index.d.ts:2080](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2080)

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

[index.d.ts:2081](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2081)

___

### CreateSteamPipe

• **CreateSteamPipe**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2078](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2078)

___

### GetIPCCallCount

• **GetIPCCallCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2098](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2098)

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

[index.d.ts:2104](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2104)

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

[index.d.ts:2093](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2093)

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

[index.d.ts:2102](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2102)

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

[index.d.ts:2086](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2086)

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

[index.d.ts:2097](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2097)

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

[index.d.ts:2084](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2084)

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

[index.d.ts:2092](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2092)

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

[index.d.ts:2090](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2090)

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

[index.d.ts:2107](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2107)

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

[index.d.ts:2101](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2101)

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

[index.d.ts:2111](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2111)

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

[index.d.ts:2108](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2108)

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

[index.d.ts:2088](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2088)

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

[index.d.ts:2089](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2089)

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

[index.d.ts:2105](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2105)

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

[index.d.ts:2106](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2106)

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

[index.d.ts:2094](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2094)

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

[index.d.ts:2110](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2110)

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

[index.d.ts:2112](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2112)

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

[index.d.ts:2113](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2113)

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

[index.d.ts:2095](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2095)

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

[index.d.ts:2096](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2096)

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

[index.d.ts:2103](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2103)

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

[index.d.ts:2083](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2083)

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

[index.d.ts:2091](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2091)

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

[index.d.ts:2087](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2087)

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

[index.d.ts:2109](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2109)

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

[index.d.ts:2082](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2082)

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

[index.d.ts:2085](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2085)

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

[index.d.ts:2099](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2099)
