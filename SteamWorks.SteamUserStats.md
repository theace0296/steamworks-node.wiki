# Interface: SteamUserStats

[SteamWorksNamespace](../wiki/SteamWorks).SteamUserStats

## Table of contents

### Properties

- [AttachLeaderboardUGC](../wiki/SteamWorks.SteamUserStats#attachleaderboardugc)
- [ClearAchievement](../wiki/SteamWorks.SteamUserStats#clearachievement)
- [DownloadLeaderboardEntries](../wiki/SteamWorks.SteamUserStats#downloadleaderboardentries)
- [DownloadLeaderboardEntriesForUsers](../wiki/SteamWorks.SteamUserStats#downloadleaderboardentriesforusers)
- [FindLeaderboard](../wiki/SteamWorks.SteamUserStats#findleaderboard)
- [FindOrCreateLeaderboard](../wiki/SteamWorks.SteamUserStats#findorcreateleaderboard)
- [GetAchievement](../wiki/SteamWorks.SteamUserStats#getachievement)
- [GetAchievementAchievedPercent](../wiki/SteamWorks.SteamUserStats#getachievementachievedpercent)
- [GetAchievementAndUnlockTime](../wiki/SteamWorks.SteamUserStats#getachievementandunlocktime)
- [GetAchievementDisplayAttribute](../wiki/SteamWorks.SteamUserStats#getachievementdisplayattribute)
- [GetAchievementIcon](../wiki/SteamWorks.SteamUserStats#getachievementicon)
- [GetAchievementName](../wiki/SteamWorks.SteamUserStats#getachievementname)
- [GetAchievementProgressLimits](../wiki/SteamWorks.SteamUserStats#getachievementprogresslimits)
- [GetDownloadedLeaderboardEntry](../wiki/SteamWorks.SteamUserStats#getdownloadedleaderboardentry)
- [GetGlobalStat](../wiki/SteamWorks.SteamUserStats#getglobalstat)
- [GetGlobalStatHistory](../wiki/SteamWorks.SteamUserStats#getglobalstathistory)
- [GetLeaderboardDisplayType](../wiki/SteamWorks.SteamUserStats#getleaderboarddisplaytype)
- [GetLeaderboardEntryCount](../wiki/SteamWorks.SteamUserStats#getleaderboardentrycount)
- [GetLeaderboardName](../wiki/SteamWorks.SteamUserStats#getleaderboardname)
- [GetLeaderboardSortMethod](../wiki/SteamWorks.SteamUserStats#getleaderboardsortmethod)
- [GetMostAchievedAchievementInfo](../wiki/SteamWorks.SteamUserStats#getmostachievedachievementinfo)
- [GetNextMostAchievedAchievementInfo](../wiki/SteamWorks.SteamUserStats#getnextmostachievedachievementinfo)
- [GetNumAchievements](../wiki/SteamWorks.SteamUserStats#getnumachievements)
- [GetNumberOfCurrentPlayers](../wiki/SteamWorks.SteamUserStats#getnumberofcurrentplayers)
- [GetStat](../wiki/SteamWorks.SteamUserStats#getstat)
- [GetUserAchievement](../wiki/SteamWorks.SteamUserStats#getuserachievement)
- [GetUserAchievementAndUnlockTime](../wiki/SteamWorks.SteamUserStats#getuserachievementandunlocktime)
- [GetUserStat](../wiki/SteamWorks.SteamUserStats#getuserstat)
- [IndicateAchievementProgress](../wiki/SteamWorks.SteamUserStats#indicateachievementprogress)
- [RequestCurrentStats](../wiki/SteamWorks.SteamUserStats#requestcurrentstats)
- [RequestGlobalAchievementPercentages](../wiki/SteamWorks.SteamUserStats#requestglobalachievementpercentages)
- [RequestGlobalStats](../wiki/SteamWorks.SteamUserStats#requestglobalstats)
- [RequestUserStats](../wiki/SteamWorks.SteamUserStats#requestuserstats)
- [ResetAllStats](../wiki/SteamWorks.SteamUserStats#resetallstats)
- [SetAchievement](../wiki/SteamWorks.SteamUserStats#setachievement)
- [SetStat](../wiki/SteamWorks.SteamUserStats#setstat)
- [StoreStats](../wiki/SteamWorks.SteamUserStats#storestats)
- [UpdateAvgRateStat](../wiki/SteamWorks.SteamUserStats#updateavgratestat)
- [UploadLeaderboardScore](../wiki/SteamWorks.SteamUserStats#uploadleaderboardscore)

## Properties

### AttachLeaderboardUGC

• **AttachLeaderboardUGC**: (`hSteamLeaderboard`: `bigint`, `hUGC`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hSteamLeaderboard`: `bigint`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `hUGC`): `Promise`<{ `m_eResult`: `EResult` ; `m_hSteamLeaderboard`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |
| `hUGC` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hSteamLeaderboard`: `bigint`  }\>

#### Defined in

[index.d.ts:2412](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2412)

___

### ClearAchievement

• **ClearAchievement**: (`pchName`: `string`) => `boolean`

#### Type declaration

▸ (`pchName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2389](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2389)

___

### DownloadLeaderboardEntries

• **DownloadLeaderboardEntries**: (`hSteamLeaderboard`: `bigint`, `eLeaderboardDataRequest`: `ELeaderboardDataRequest`, `nRangeStart`: `number`, `nRangeEnd`: `number`) => `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_hSteamLeaderboardEntries`: `bigint`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `eLeaderboardDataRequest`, `nRangeStart`, `nRangeEnd`): `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_hSteamLeaderboardEntries`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |
| `eLeaderboardDataRequest` | `ELeaderboardDataRequest` |
| `nRangeStart` | `number` |
| `nRangeEnd` | `number` |

##### Returns

`Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_hSteamLeaderboardEntries`: `bigint`  }\>

#### Defined in

[index.d.ts:2408](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2408)

___

### DownloadLeaderboardEntriesForUsers

• **DownloadLeaderboardEntriesForUsers**: (`hSteamLeaderboard`: `bigint`, `prgUsers`: `unknown`, `cUsers`: `number`) => `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_hSteamLeaderboardEntries`: `bigint`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `prgUsers`, `cUsers`): `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_hSteamLeaderboardEntries`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |
| `prgUsers` | `unknown` |
| `cUsers` | `number` |

##### Returns

`Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_hSteamLeaderboardEntries`: `bigint`  }\>

#### Defined in

[index.d.ts:2409](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2409)

___

### FindLeaderboard

• **FindLeaderboard**: (`pchLeaderboardName`: `string`) => `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `bigint`  }\>

#### Type declaration

▸ (`pchLeaderboardName`): `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchLeaderboardName` | `string` |

##### Returns

`Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `bigint`  }\>

#### Defined in

[index.d.ts:2403](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2403)

___

### FindOrCreateLeaderboard

• **FindOrCreateLeaderboard**: (`pchLeaderboardName`: `string`, `eLeaderboardSortMethod`: `ELeaderboardSortMethod`, `eLeaderboardDisplayType`: `ELeaderboardDisplayType`) => `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `bigint`  }\>

#### Type declaration

▸ (`pchLeaderboardName`, `eLeaderboardSortMethod`, `eLeaderboardDisplayType`): `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchLeaderboardName` | `string` |
| `eLeaderboardSortMethod` | `ELeaderboardSortMethod` |
| `eLeaderboardDisplayType` | `ELeaderboardDisplayType` |

##### Returns

`Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `bigint`  }\>

#### Defined in

[index.d.ts:2402](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2402)

___

### GetAchievement

• **GetAchievement**: (`pchName`: `string`, `pbAchieved`: `unknown`) => `boolean`

#### Type declaration

▸ (`pchName`, `pbAchieved`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `pbAchieved` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2387](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2387)

___

### GetAchievementAchievedPercent

• **GetAchievementAchievedPercent**: (`pchName`: `string`, `pflPercent`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `pflPercent`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `pflPercent` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2417](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2417)

___

### GetAchievementAndUnlockTime

• **GetAchievementAndUnlockTime**: (`pchName`: `string`, `pbAchieved`: `unknown`, `punUnlockTime`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `pbAchieved`, `punUnlockTime`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `pbAchieved` | `unknown` |
| `punUnlockTime` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2390](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2390)

___

### GetAchievementDisplayAttribute

• **GetAchievementDisplayAttribute**: (`pchName`: `string`, `pchKey`: `string`) => `string`

#### Type declaration

▸ (`pchName`, `pchKey`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `pchKey` | `string` |

##### Returns

`string`

#### Defined in

[index.d.ts:2393](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2393)

___

### GetAchievementIcon

• **GetAchievementIcon**: (`pchName`: `string`) => `number`

#### Type declaration

▸ (`pchName`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2392](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2392)

___

### GetAchievementName

• **GetAchievementName**: (`iAchievement`: `number`) => `string`

#### Type declaration

▸ (`iAchievement`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iAchievement` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2396](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2396)

___

### GetAchievementProgressLimits

• **GetAchievementProgressLimits**: (`pchName`: `string`, `pnMinProgress`: `number`, `pnMaxProgress`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `pnMinProgress`, `pnMaxProgress`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `pnMinProgress` | `number` |
| `pnMaxProgress` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2421](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2421)

___

### GetDownloadedLeaderboardEntry

• **GetDownloadedLeaderboardEntry**: (`hSteamLeaderboardEntries`: `bigint`, `index`: `number`, `pLeaderboardEntry`: `LeaderboardEntry_t`, `pDetails`: `number`, `cDetailsMax`: `number`) => `boolean`

#### Type declaration

▸ (`hSteamLeaderboardEntries`, `index`, `pLeaderboardEntry`, `pDetails`, `cDetailsMax`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboardEntries` | `bigint` |
| `index` | `number` |
| `pLeaderboardEntry` | `LeaderboardEntry_t` |
| `pDetails` | `number` |
| `cDetailsMax` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2410](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2410)

___

### GetGlobalStat

• **GetGlobalStat**: (`pchStatName`: `string`, `pData`: `bigint`) => `boolean`

#### Type declaration

▸ (`pchStatName`, `pData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchStatName` | `string` |
| `pData` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2419](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2419)

___

### GetGlobalStatHistory

• **GetGlobalStatHistory**: (`pchStatName`: `string`, `pData`: `bigint`, `cubData`: `number`) => `number`

#### Type declaration

▸ (`pchStatName`, `pData`, `cubData`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchStatName` | `string` |
| `pData` | `bigint` |
| `cubData` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2420](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2420)

___

### GetLeaderboardDisplayType

• **GetLeaderboardDisplayType**: (`hSteamLeaderboard`: `bigint`) => `ELeaderboardDisplayType`

#### Type declaration

▸ (`hSteamLeaderboard`): `ELeaderboardDisplayType`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |

##### Returns

`ELeaderboardDisplayType`

#### Defined in

[index.d.ts:2407](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2407)

___

### GetLeaderboardEntryCount

• **GetLeaderboardEntryCount**: (`hSteamLeaderboard`: `bigint`) => `number`

#### Type declaration

▸ (`hSteamLeaderboard`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |

##### Returns

`number`

#### Defined in

[index.d.ts:2405](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2405)

___

### GetLeaderboardName

• **GetLeaderboardName**: (`hSteamLeaderboard`: `bigint`) => `string`

#### Type declaration

▸ (`hSteamLeaderboard`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |

##### Returns

`string`

#### Defined in

[index.d.ts:2404](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2404)

___

### GetLeaderboardSortMethod

• **GetLeaderboardSortMethod**: (`hSteamLeaderboard`: `bigint`) => `ELeaderboardSortMethod`

#### Type declaration

▸ (`hSteamLeaderboard`): `ELeaderboardSortMethod`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |

##### Returns

`ELeaderboardSortMethod`

#### Defined in

[index.d.ts:2406](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2406)

___

### GetMostAchievedAchievementInfo

• **GetMostAchievedAchievementInfo**: (`pchName`: `string`, `unNameBufLen`: `number`, `pflPercent`: `number`, `pbAchieved`: `unknown`) => `number`

#### Type declaration

▸ (`pchName`, `unNameBufLen`, `pflPercent`, `pbAchieved`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `unNameBufLen` | `number` |
| `pflPercent` | `number` |
| `pbAchieved` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2415](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2415)

___

### GetNextMostAchievedAchievementInfo

• **GetNextMostAchievedAchievementInfo**: (`iIteratorPrevious`: `number`, `pchName`: `string`, `unNameBufLen`: `number`, `pflPercent`: `number`, `pbAchieved`: `unknown`) => `number`

#### Type declaration

▸ (`iIteratorPrevious`, `pchName`, `unNameBufLen`, `pflPercent`, `pbAchieved`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iIteratorPrevious` | `number` |
| `pchName` | `string` |
| `unNameBufLen` | `number` |
| `pflPercent` | `number` |
| `pbAchieved` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2416](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2416)

___

### GetNumAchievements

• **GetNumAchievements**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2395](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2395)

___

### GetNumberOfCurrentPlayers

• **GetNumberOfCurrentPlayers**: () => `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

##### Returns

`Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Defined in

[index.d.ts:2413](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2413)

___

### GetStat

• **GetStat**: (`pchName`: `string`, `pData`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `pData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `pData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2384](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2384)

___

### GetUserAchievement

• **GetUserAchievement**: (`steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchName`: `string`, `pbAchieved`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDUser`, `pchName`, `pbAchieved`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchName` | `string` |
| `pbAchieved` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2399](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2399)

___

### GetUserAchievementAndUnlockTime

• **GetUserAchievementAndUnlockTime**: (`steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchName`: `string`, `pbAchieved`: `unknown`, `punUnlockTime`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDUser`, `pchName`, `pbAchieved`, `punUnlockTime`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchName` | `string` |
| `pbAchieved` | `unknown` |
| `punUnlockTime` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2400](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2400)

___

### GetUserStat

• **GetUserStat**: (`steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchName`: `string`, `pData`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDUser`, `pchName`, `pData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchName` | `string` |
| `pData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2398](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2398)

___

### IndicateAchievementProgress

• **IndicateAchievementProgress**: (`pchName`: `string`, `nCurProgress`: `number`, `nMaxProgress`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `nCurProgress`, `nMaxProgress`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `nCurProgress` | `number` |
| `nMaxProgress` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2394](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2394)

___

### RequestCurrentStats

• **RequestCurrentStats**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2383](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2383)

___

### RequestGlobalAchievementPercentages

• **RequestGlobalAchievementPercentages**: () => `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `bigint`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `bigint`  }\>

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `bigint`  }\>

#### Defined in

[index.d.ts:2414](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2414)

___

### RequestGlobalStats

• **RequestGlobalStats**: (`nHistoryDays`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `bigint`  }\>

#### Type declaration

▸ (`nHistoryDays`): `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nHistoryDays` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `bigint`  }\>

#### Defined in

[index.d.ts:2418](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2418)

___

### RequestUserStats

• **RequestUserStats**: (`steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `Promise`<{ `m_eResult`: `EResult` ; `m_steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID)  }\>

#### Type declaration

▸ (`steamIDUser`): `Promise`<{ `m_eResult`: `EResult` ; `m_steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID)  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID)  }\>

#### Defined in

[index.d.ts:2397](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2397)

___

### ResetAllStats

• **ResetAllStats**: (`bAchievementsToo`: `boolean`) => `boolean`

#### Type declaration

▸ (`bAchievementsToo`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bAchievementsToo` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2401](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2401)

___

### SetAchievement

• **SetAchievement**: (`pchName`: `string`) => `boolean`

#### Type declaration

▸ (`pchName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2388](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2388)

___

### SetStat

• **SetStat**: (`pchName`: `string`, `nData`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `nData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `nData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2385](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2385)

___

### StoreStats

• **StoreStats**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2391](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2391)

___

### UpdateAvgRateStat

• **UpdateAvgRateStat**: (`pchName`: `string`, `flCountThisSession`: `number`, `dSessionLength`: `number`) => `boolean`

#### Type declaration

▸ (`pchName`, `flCountThisSession`, `dSessionLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchName` | `string` |
| `flCountThisSession` | `number` |
| `dSessionLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2386](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2386)

___

### UploadLeaderboardScore

• **UploadLeaderboardScore**: (`hSteamLeaderboard`: `bigint`, `eLeaderboardUploadScoreMethod`: `ELeaderboardUploadScoreMethod`, `nScore`: `number`, `pScoreDetails`: `unknown`, `cScoreDetailsCount`: `number`) => `Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `eLeaderboardUploadScoreMethod`, `nScore`, `pScoreDetails`, `cScoreDetailsCount`): `Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `bigint` |
| `eLeaderboardUploadScoreMethod` | `ELeaderboardUploadScoreMethod` |
| `nScore` | `number` |
| `pScoreDetails` | `unknown` |
| `cScoreDetailsCount` | `number` |

##### Returns

`Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `bigint` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

#### Defined in

[index.d.ts:2411](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2411)
