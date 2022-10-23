# Interface: SteamApps

[SteamWorksNamespace](../wiki/SteamWorks).SteamApps

## Table of contents

### Properties

- [BGetDLCDataByIndex](../wiki/SteamWorks.SteamApps#bgetdlcdatabyindex)
- [BIsAppInstalled](../wiki/SteamWorks.SteamApps#bisappinstalled)
- [BIsCybercafe](../wiki/SteamWorks.SteamApps#biscybercafe)
- [BIsDlcInstalled](../wiki/SteamWorks.SteamApps#bisdlcinstalled)
- [BIsLowViolence](../wiki/SteamWorks.SteamApps#bislowviolence)
- [BIsSubscribed](../wiki/SteamWorks.SteamApps#bissubscribed)
- [BIsSubscribedApp](../wiki/SteamWorks.SteamApps#bissubscribedapp)
- [BIsSubscribedFromFamilySharing](../wiki/SteamWorks.SteamApps#bissubscribedfromfamilysharing)
- [BIsSubscribedFromFreeWeekend](../wiki/SteamWorks.SteamApps#bissubscribedfromfreeweekend)
- [BIsTimedTrial](../wiki/SteamWorks.SteamApps#bistimedtrial)
- [BIsVACBanned](../wiki/SteamWorks.SteamApps#bisvacbanned)
- [GetAppBuildId](../wiki/SteamWorks.SteamApps#getappbuildid)
- [GetAppInstallDir](../wiki/SteamWorks.SteamApps#getappinstalldir)
- [GetAppOwner](../wiki/SteamWorks.SteamApps#getappowner)
- [GetAvailableGameLanguages](../wiki/SteamWorks.SteamApps#getavailablegamelanguages)
- [GetCurrentBetaName](../wiki/SteamWorks.SteamApps#getcurrentbetaname)
- [GetCurrentGameLanguage](../wiki/SteamWorks.SteamApps#getcurrentgamelanguage)
- [GetDLCCount](../wiki/SteamWorks.SteamApps#getdlccount)
- [GetDlcDownloadProgress](../wiki/SteamWorks.SteamApps#getdlcdownloadprogress)
- [GetEarliestPurchaseUnixTime](../wiki/SteamWorks.SteamApps#getearliestpurchaseunixtime)
- [GetFileDetails](../wiki/SteamWorks.SteamApps#getfiledetails)
- [GetInstalledDepots](../wiki/SteamWorks.SteamApps#getinstalleddepots)
- [GetLaunchCommandLine](../wiki/SteamWorks.SteamApps#getlaunchcommandline)
- [GetLaunchQueryParam](../wiki/SteamWorks.SteamApps#getlaunchqueryparam)
- [InstallDLC](../wiki/SteamWorks.SteamApps#installdlc)
- [MarkContentCorrupt](../wiki/SteamWorks.SteamApps#markcontentcorrupt)
- [RequestAllProofOfPurchaseKeys](../wiki/SteamWorks.SteamApps#requestallproofofpurchasekeys)
- [RequestAppProofOfPurchaseKey](../wiki/SteamWorks.SteamApps#requestappproofofpurchasekey)
- [SetDlcContext](../wiki/SteamWorks.SteamApps#setdlccontext)
- [UninstallDLC](../wiki/SteamWorks.SteamApps#uninstalldlc)

## Properties

### BGetDLCDataByIndex

• **BGetDLCDataByIndex**: (`iDLC`: `number`, `pAppID`: `unknown`, `pbAvailable`: `unknown`, `pchName`: `string`, `cchNameBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`iDLC`, `pAppID`, `pbAvailable`, `pchName`, `cchNameBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iDLC` | `number` |
| `pAppID` | `unknown` |
| `pbAvailable` | `unknown` |
| `pchName` | `string` |
| `cchNameBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2435](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2435)

___

### BIsAppInstalled

• **BIsAppInstalled**: (`appID`: `number`) => `boolean`

#### Type declaration

▸ (`appID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `appID` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2443](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2443)

___

### BIsCybercafe

• **BIsCybercafe**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2426](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2426)

___

### BIsDlcInstalled

• **BIsDlcInstalled**: (`appID`: `number`) => `boolean`

#### Type declaration

▸ (`appID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `appID` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2431](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2431)

___

### BIsLowViolence

• **BIsLowViolence**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2425](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2425)

___

### BIsSubscribed

• **BIsSubscribed**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2424](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2424)

___

### BIsSubscribedApp

• **BIsSubscribedApp**: (`appID`: `number`) => `boolean`

#### Type declaration

▸ (`appID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `appID` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2430](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2430)

___

### BIsSubscribedFromFamilySharing

• **BIsSubscribedFromFamilySharing**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2451](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2451)

___

### BIsSubscribedFromFreeWeekend

• **BIsSubscribedFromFreeWeekend**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2433](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2433)

___

### BIsTimedTrial

• **BIsTimedTrial**: (`punSecondsAllowed`: `number`, `punSecondsPlayed`: `number`) => `boolean`

#### Type declaration

▸ (`punSecondsAllowed`, `punSecondsPlayed`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `punSecondsAllowed` | `number` |
| `punSecondsPlayed` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2452](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2452)

___

### BIsVACBanned

• **BIsVACBanned**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2427](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2427)

___

### GetAppBuildId

• **GetAppBuildId**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2447](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2447)

___

### GetAppInstallDir

• **GetAppInstallDir**: (`appID`: `number`, `pchFolder`: `string`, `cchFolderBufferSize`: `number`) => `number`

#### Type declaration

▸ (`appID`, `pchFolder`, `cchFolderBufferSize`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `appID` | `number` |
| `pchFolder` | `string` |
| `cchFolderBufferSize` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2442](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2442)

___

### GetAppOwner

• **GetAppOwner**: () => [`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Type declaration

▸ (): [`CSteamID`](../wiki/SteamWorks.CSteamID)

##### Returns

[`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Defined in

[index.d.ts:2444](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2444)

___

### GetAvailableGameLanguages

• **GetAvailableGameLanguages**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2429](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2429)

___

### GetCurrentBetaName

• **GetCurrentBetaName**: (`pchName`: `string`, `cchNameBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `cchNameBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `cchNameBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2439](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2439)

___

### GetCurrentGameLanguage

• **GetCurrentGameLanguage**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2428](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2428)

___

### GetDLCCount

• **GetDLCCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2434](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2434)

___

### GetDlcDownloadProgress

• **GetDlcDownloadProgress**: (`nAppID`: `number`, `punBytesDownloaded`: `bigint`, `punBytesTotal`: `bigint`) => `boolean`

#### Type declaration

▸ (`nAppID`, `punBytesDownloaded`, `punBytesTotal`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |
| `punBytesDownloaded` | `bigint` |
| `punBytesTotal` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2446](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2446)

___

### GetEarliestPurchaseUnixTime

• **GetEarliestPurchaseUnixTime**: (`nAppID`: `number`) => `number`

#### Type declaration

▸ (`nAppID`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2432](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2432)

___

### GetFileDetails

• **GetFileDetails**: (`pszFileName`: `string`) => `Promise`<{ `m_FileSHA`: `unknown` ; `m_eResult`: `EResult` ; `m_ulFileSize`: `bigint` ; `m_unFlags`: `number`  }\>

#### Type declaration

▸ (`pszFileName`): `Promise`<{ `m_FileSHA`: `unknown` ; `m_eResult`: `EResult` ; `m_ulFileSize`: `bigint` ; `m_unFlags`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszFileName` | `string` |

##### Returns

`Promise`<{ `m_FileSHA`: `unknown` ; `m_eResult`: `EResult` ; `m_ulFileSize`: `bigint` ; `m_unFlags`: `number`  }\>

#### Defined in

[index.d.ts:2449](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2449)

___

### GetInstalledDepots

• **GetInstalledDepots**: (`appID`: `number`, `cMaxDepots`: `number`) => `number`

#### Type declaration

▸ (`appID`, `cMaxDepots`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `appID` | `number` |
| `cMaxDepots` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2441](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2441)

___

### GetLaunchCommandLine

• **GetLaunchCommandLine**: (`pszCommandLine`: `string`, `cubCommandLine`: `number`) => `number`

#### Type declaration

▸ (`pszCommandLine`, `cubCommandLine`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszCommandLine` | `string` |
| `cubCommandLine` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2450](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2450)

___

### GetLaunchQueryParam

• **GetLaunchQueryParam**: (`pchKey`: `string`) => `string`

#### Type declaration

▸ (`pchKey`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchKey` | `string` |

##### Returns

`string`

#### Defined in

[index.d.ts:2445](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2445)

___

### InstallDLC

• **InstallDLC**: (`nAppID`: `number`) => `undefined`

#### Type declaration

▸ (`nAppID`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2436](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2436)

___

### MarkContentCorrupt

• **MarkContentCorrupt**: (`bMissingFilesOnly`: `boolean`) => `boolean`

#### Type declaration

▸ (`bMissingFilesOnly`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bMissingFilesOnly` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2440](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2440)

___

### RequestAllProofOfPurchaseKeys

• **RequestAllProofOfPurchaseKeys**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2448](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2448)

___

### RequestAppProofOfPurchaseKey

• **RequestAppProofOfPurchaseKey**: (`nAppID`: `number`) => `undefined`

#### Type declaration

▸ (`nAppID`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2438](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2438)

___

### SetDlcContext

• **SetDlcContext**: (`nAppID`: `number`) => `boolean`

#### Type declaration

▸ (`nAppID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2453](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2453)

___

### UninstallDLC

• **UninstallDLC**: (`nAppID`: `number`) => `undefined`

#### Type declaration

▸ (`nAppID`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2437](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2437)
