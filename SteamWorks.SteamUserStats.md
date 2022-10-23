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

• **AttachLeaderboardUGC**: (`hSteamLeaderboard`: `number`, `hUGC`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hSteamLeaderboard`: `number`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `hUGC`): `Promise`<{ `m_eResult`: `EResult` ; `m_hSteamLeaderboard`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |
| `hUGC` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hSteamLeaderboard`: `number`  }\>

#### Defined in

[index.d.ts:2388](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2388)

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

[index.d.ts:2365](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2365)

___

### DownloadLeaderboardEntries

• **DownloadLeaderboardEntries**: (`hSteamLeaderboard`: `number`, `eLeaderboardDataRequest`: `ELeaderboardDataRequest`, `nRangeStart`: `number`, `nRangeEnd`: `number`) => `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_hSteamLeaderboardEntries`: `number`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `eLeaderboardDataRequest`, `nRangeStart`, `nRangeEnd`): `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_hSteamLeaderboardEntries`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |
| `eLeaderboardDataRequest` | `ELeaderboardDataRequest` |
| `nRangeStart` | `number` |
| `nRangeEnd` | `number` |

##### Returns

`Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_hSteamLeaderboardEntries`: `number`  }\>

#### Defined in

[index.d.ts:2384](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2384)

___

### DownloadLeaderboardEntriesForUsers

• **DownloadLeaderboardEntriesForUsers**: (`hSteamLeaderboard`: `number`, `prgUsers`: `unknown`, `cUsers`: `number`) => `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_hSteamLeaderboardEntries`: `number`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `prgUsers`, `cUsers`): `Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_hSteamLeaderboardEntries`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |
| `prgUsers` | `unknown` |
| `cUsers` | `number` |

##### Returns

`Promise`<{ `m_cEntryCount`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_hSteamLeaderboardEntries`: `number`  }\>

#### Defined in

[index.d.ts:2385](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2385)

___

### FindLeaderboard

• **FindLeaderboard**: (`pchLeaderboardName`: `string`) => `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `number`  }\>

#### Type declaration

▸ (`pchLeaderboardName`): `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchLeaderboardName` | `string` |

##### Returns

`Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `number`  }\>

#### Defined in

[index.d.ts:2379](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2379)

___

### FindOrCreateLeaderboard

• **FindOrCreateLeaderboard**: (`pchLeaderboardName`: `string`, `eLeaderboardSortMethod`: `ELeaderboardSortMethod`, `eLeaderboardDisplayType`: `ELeaderboardDisplayType`) => `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `number`  }\>

#### Type declaration

▸ (`pchLeaderboardName`, `eLeaderboardSortMethod`, `eLeaderboardDisplayType`): `Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchLeaderboardName` | `string` |
| `eLeaderboardSortMethod` | `ELeaderboardSortMethod` |
| `eLeaderboardDisplayType` | `ELeaderboardDisplayType` |

##### Returns

`Promise`<{ `m_bLeaderboardFound`: `number` ; `m_hSteamLeaderboard`: `number`  }\>

#### Defined in

[index.d.ts:2378](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2378)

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

[index.d.ts:2363](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2363)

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

[index.d.ts:2393](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2393)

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

[index.d.ts:2366](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2366)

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

[index.d.ts:2369](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2369)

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

[index.d.ts:2368](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2368)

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

[index.d.ts:2372](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2372)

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

[index.d.ts:2397](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2397)

___

### GetDownloadedLeaderboardEntry

• **GetDownloadedLeaderboardEntry**: (`hSteamLeaderboardEntries`: `number`, `index`: `number`, `pLeaderboardEntry`: `LeaderboardEntry_t`, `pDetails`: `number`, `cDetailsMax`: `number`) => `boolean`

#### Type declaration

▸ (`hSteamLeaderboardEntries`, `index`, `pLeaderboardEntry`, `pDetails`, `cDetailsMax`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboardEntries` | `number` |
| `index` | `number` |
| `pLeaderboardEntry` | `LeaderboardEntry_t` |
| `pDetails` | `number` |
| `cDetailsMax` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2386](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2386)

___

### GetGlobalStat

• **GetGlobalStat**: (`pchStatName`: `string`, `pData`: `number`) => `boolean`

#### Type declaration

▸ (`pchStatName`, `pData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchStatName` | `string` |
| `pData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2395](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2395)

___

### GetGlobalStatHistory

• **GetGlobalStatHistory**: (`pchStatName`: `string`, `pData`: `number`, `cubData`: `number`) => `number`

#### Type declaration

▸ (`pchStatName`, `pData`, `cubData`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchStatName` | `string` |
| `pData` | `number` |
| `cubData` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2396](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2396)

___

### GetLeaderboardDisplayType

• **GetLeaderboardDisplayType**: (`hSteamLeaderboard`: `number`) => `ELeaderboardDisplayType`

#### Type declaration

▸ (`hSteamLeaderboard`): `ELeaderboardDisplayType`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |

##### Returns

`ELeaderboardDisplayType`

#### Defined in

[index.d.ts:2383](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2383)

___

### GetLeaderboardEntryCount

• **GetLeaderboardEntryCount**: (`hSteamLeaderboard`: `number`) => `number`

#### Type declaration

▸ (`hSteamLeaderboard`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2381](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2381)

___

### GetLeaderboardName

• **GetLeaderboardName**: (`hSteamLeaderboard`: `number`) => `string`

#### Type declaration

▸ (`hSteamLeaderboard`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2380](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2380)

___

### GetLeaderboardSortMethod

• **GetLeaderboardSortMethod**: (`hSteamLeaderboard`: `number`) => `ELeaderboardSortMethod`

#### Type declaration

▸ (`hSteamLeaderboard`): `ELeaderboardSortMethod`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |

##### Returns

`ELeaderboardSortMethod`

#### Defined in

[index.d.ts:2382](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2382)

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

[index.d.ts:2391](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2391)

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

[index.d.ts:2392](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2392)

___

### GetNumAchievements

• **GetNumAchievements**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2371](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2371)

___

### GetNumberOfCurrentPlayers

• **GetNumberOfCurrentPlayers**: () => `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

##### Returns

`Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Defined in

[index.d.ts:2389](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2389)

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

[index.d.ts:2360](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2360)

___

### GetUserAchievement

• **GetUserAchievement**: (`steamIDUser`: `unknown`, `pchName`: `string`, `pbAchieved`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDUser`, `pchName`, `pbAchieved`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | `unknown` |
| `pchName` | `string` |
| `pbAchieved` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2375](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2375)

___

### GetUserAchievementAndUnlockTime

• **GetUserAchievementAndUnlockTime**: (`steamIDUser`: `unknown`, `pchName`: `string`, `pbAchieved`: `unknown`, `punUnlockTime`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDUser`, `pchName`, `pbAchieved`, `punUnlockTime`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | `unknown` |
| `pchName` | `string` |
| `pbAchieved` | `unknown` |
| `punUnlockTime` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2376](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2376)

___

### GetUserStat

• **GetUserStat**: (`steamIDUser`: `unknown`, `pchName`: `string`, `pData`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDUser`, `pchName`, `pData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | `unknown` |
| `pchName` | `string` |
| `pData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2374](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2374)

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

[index.d.ts:2370](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2370)

___

### RequestCurrentStats

• **RequestCurrentStats**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2359](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2359)

___

### RequestGlobalAchievementPercentages

• **RequestGlobalAchievementPercentages**: () => `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Defined in

[index.d.ts:2390](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2390)

___

### RequestGlobalStats

• **RequestGlobalStats**: (`nHistoryDays`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Type declaration

▸ (`nHistoryDays`): `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nHistoryDays` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Defined in

[index.d.ts:2394](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2394)

___

### RequestUserStats

• **RequestUserStats**: (`steamIDUser`: `unknown`) => `Promise`<{ `m_eResult`: `EResult` ; `m_steamIDUser`: `unknown`  }\>

#### Type declaration

▸ (`steamIDUser`): `Promise`<{ `m_eResult`: `EResult` ; `m_steamIDUser`: `unknown`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDUser` | `unknown` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_steamIDUser`: `unknown`  }\>

#### Defined in

[index.d.ts:2373](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2373)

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

[index.d.ts:2377](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2377)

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

[index.d.ts:2364](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2364)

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

[index.d.ts:2361](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2361)

___

### StoreStats

• **StoreStats**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2367](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2367)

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

[index.d.ts:2362](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2362)

___

### UploadLeaderboardScore

• **UploadLeaderboardScore**: (`hSteamLeaderboard`: `number`, `eLeaderboardUploadScoreMethod`: `ELeaderboardUploadScoreMethod`, `nScore`: `number`, `pScoreDetails`: `number`, `cScoreDetailsCount`: `number`) => `Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `eLeaderboardUploadScoreMethod`, `nScore`, `pScoreDetails`, `cScoreDetailsCount`): `Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |
| `eLeaderboardUploadScoreMethod` | `ELeaderboardUploadScoreMethod` |
| `nScore` | `number` |
| `pScoreDetails` | `number` |
| `cScoreDetailsCount` | `number` |

##### Returns

`Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

#### Defined in

[index.d.ts:2387](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2387)
