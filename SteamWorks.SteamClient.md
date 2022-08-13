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

[index.d.ts:1988](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1988)

___

### BShutdownIfAllPipesClosed

• **BShutdownIfAllPipesClosed**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2009](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2009)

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

[index.d.ts:1989](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1989)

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

[index.d.ts:1990](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1990)

___

### CreateSteamPipe

• **CreateSteamPipe**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:1987](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1987)

___

### GetIPCCallCount

• **GetIPCCallCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2007](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2007)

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

[index.d.ts:2013](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2013)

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

[index.d.ts:2002](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2002)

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

[index.d.ts:2011](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2011)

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

[index.d.ts:1995](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1995)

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

[index.d.ts:2006](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2006)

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

[index.d.ts:1993](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1993)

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

[index.d.ts:2001](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2001)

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

[index.d.ts:1999](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1999)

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

[index.d.ts:2016](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2016)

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

[index.d.ts:2010](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2010)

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

[index.d.ts:2020](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2020)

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

[index.d.ts:2017](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2017)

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

[index.d.ts:1997](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1997)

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

[index.d.ts:1998](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1998)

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

[index.d.ts:2014](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2014)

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

[index.d.ts:2015](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2015)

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

[index.d.ts:2003](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2003)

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

[index.d.ts:2019](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2019)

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

[index.d.ts:2021](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2021)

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

[index.d.ts:2022](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2022)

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

[index.d.ts:2004](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2004)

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

[index.d.ts:2005](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2005)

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

[index.d.ts:2012](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2012)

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

[index.d.ts:1992](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1992)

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

[index.d.ts:2000](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2000)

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

[index.d.ts:1996](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1996)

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

[index.d.ts:2018](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2018)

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

[index.d.ts:1991](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1991)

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

[index.d.ts:1994](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L1994)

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

[index.d.ts:2008](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2008)
