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

[index.d.ts:2291](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2291)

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

[index.d.ts:2299](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2299)

___

### BIsCybercafe

• **BIsCybercafe**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2282](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2282)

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

[index.d.ts:2287](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2287)

___

### BIsLowViolence

• **BIsLowViolence**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2281](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2281)

___

### BIsSubscribed

• **BIsSubscribed**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2280](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2280)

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

[index.d.ts:2286](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2286)

___

### BIsSubscribedFromFamilySharing

• **BIsSubscribedFromFamilySharing**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2307](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2307)

___

### BIsSubscribedFromFreeWeekend

• **BIsSubscribedFromFreeWeekend**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2289](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2289)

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

[index.d.ts:2308](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2308)

___

### BIsVACBanned

• **BIsVACBanned**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2283](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2283)

___

### GetAppBuildId

• **GetAppBuildId**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2303](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2303)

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

[index.d.ts:2298](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2298)

___

### GetAppOwner

• **GetAppOwner**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:2300](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2300)

___

### GetAvailableGameLanguages

• **GetAvailableGameLanguages**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2285](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2285)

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

[index.d.ts:2295](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2295)

___

### GetCurrentGameLanguage

• **GetCurrentGameLanguage**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[index.d.ts:2284](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2284)

___

### GetDLCCount

• **GetDLCCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2290](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2290)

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

[index.d.ts:2302](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2302)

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

[index.d.ts:2288](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2288)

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

[index.d.ts:2305](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2305)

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

[index.d.ts:2297](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2297)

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

[index.d.ts:2306](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2306)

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

[index.d.ts:2301](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2301)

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

[index.d.ts:2292](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2292)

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

[index.d.ts:2296](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2296)

___

### RequestAllProofOfPurchaseKeys

• **RequestAllProofOfPurchaseKeys**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2304](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2304)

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

[index.d.ts:2294](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2294)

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

[index.d.ts:2293](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2293)
