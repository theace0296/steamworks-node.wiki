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

[index.d.ts:2411](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2411)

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

[index.d.ts:2419](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2419)

___

### BIsCybercafe

• **BIsCybercafe**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2402](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2402)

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

[index.d.ts:2407](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2407)

___

### BIsLowViolence

• **BIsLowViolence**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2401](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2401)

___

### BIsSubscribed

• **BIsSubscribed**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2400](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2400)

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

[index.d.ts:2406](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2406)

___

### BIsSubscribedFromFamilySharing

• **BIsSubscribedFromFamilySharing**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2427](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2427)

___

### BIsSubscribedFromFreeWeekend

• **BIsSubscribedFromFreeWeekend**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2409](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2409)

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

[index.d.ts:2428](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2428)

___

### BIsVACBanned

• **BIsVACBanned**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2403](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2403)

___

### GetAppBuildId

• **GetAppBuildId**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2423](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2423)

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

[index.d.ts:2418](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2418)

___

### GetAppOwner

• **GetAppOwner**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:2420](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2420)

___

### GetAvailableGameLanguages

• **GetAvailableGameLanguages**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2405](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2405)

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

[index.d.ts:2415](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2415)

___

### GetCurrentGameLanguage

• **GetCurrentGameLanguage**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2404](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2404)

___

### GetDLCCount

• **GetDLCCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2410](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2410)

___

### GetDlcDownloadProgress

• **GetDlcDownloadProgress**: (`nAppID`: `number`, `punBytesDownloaded`: `number`, `punBytesTotal`: `number`) => `boolean`

#### Type declaration

▸ (`nAppID`, `punBytesDownloaded`, `punBytesTotal`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |
| `punBytesDownloaded` | `number` |
| `punBytesTotal` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2422](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2422)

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

[index.d.ts:2408](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2408)

___

### GetFileDetails

• **GetFileDetails**: (`pszFileName`: `string`) => `Promise`<{ `m_FileSHA`: `number` ; `m_eResult`: `EResult` ; `m_ulFileSize`: `number` ; `m_unFlags`: `number`  }\>

#### Type declaration

▸ (`pszFileName`): `Promise`<{ `m_FileSHA`: `number` ; `m_eResult`: `EResult` ; `m_ulFileSize`: `number` ; `m_unFlags`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszFileName` | `string` |

##### Returns

`Promise`<{ `m_FileSHA`: `number` ; `m_eResult`: `EResult` ; `m_ulFileSize`: `number` ; `m_unFlags`: `number`  }\>

#### Defined in

[index.d.ts:2425](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2425)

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

[index.d.ts:2417](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2417)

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

[index.d.ts:2426](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2426)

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

[index.d.ts:2421](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2421)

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

[index.d.ts:2412](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2412)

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

[index.d.ts:2416](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2416)

___

### RequestAllProofOfPurchaseKeys

• **RequestAllProofOfPurchaseKeys**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2424](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2424)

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

[index.d.ts:2414](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2414)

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

[index.d.ts:2429](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2429)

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

[index.d.ts:2413](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2413)
