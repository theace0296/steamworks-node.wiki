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

[index.d.ts:2320](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2320)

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

[index.d.ts:2328](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2328)

___

### BIsCybercafe

• **BIsCybercafe**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2311](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2311)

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

[index.d.ts:2316](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2316)

___

### BIsLowViolence

• **BIsLowViolence**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2310](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2310)

___

### BIsSubscribed

• **BIsSubscribed**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2309](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2309)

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

[index.d.ts:2315](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2315)

___

### BIsSubscribedFromFamilySharing

• **BIsSubscribedFromFamilySharing**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2336](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2336)

___

### BIsSubscribedFromFreeWeekend

• **BIsSubscribedFromFreeWeekend**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2318](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2318)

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

[index.d.ts:2337](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2337)

___

### BIsVACBanned

• **BIsVACBanned**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2312](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2312)

___

### GetAppBuildId

• **GetAppBuildId**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2332](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2332)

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

[index.d.ts:2327](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2327)

___

### GetAppOwner

• **GetAppOwner**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:2329](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2329)

___

### GetAvailableGameLanguages

• **GetAvailableGameLanguages**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2314](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2314)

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

[index.d.ts:2324](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2324)

___

### GetCurrentGameLanguage

• **GetCurrentGameLanguage**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2313](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2313)

___

### GetDLCCount

• **GetDLCCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2319](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2319)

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

[index.d.ts:2331](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2331)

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

[index.d.ts:2317](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2317)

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

[index.d.ts:2334](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2334)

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

[index.d.ts:2326](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2326)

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

[index.d.ts:2335](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2335)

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

[index.d.ts:2330](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2330)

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

[index.d.ts:2321](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2321)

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

[index.d.ts:2325](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2325)

___

### RequestAllProofOfPurchaseKeys

• **RequestAllProofOfPurchaseKeys**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2333](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2333)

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

[index.d.ts:2323](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2323)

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

[index.d.ts:2338](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2338)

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

[index.d.ts:2322](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2322)
