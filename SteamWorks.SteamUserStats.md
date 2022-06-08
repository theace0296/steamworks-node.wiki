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

[index.d.ts:2268](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2268)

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

[index.d.ts:2245](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2245)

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

[index.d.ts:2264](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2264)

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

[index.d.ts:2265](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2265)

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

[index.d.ts:2259](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2259)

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

[index.d.ts:2258](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2258)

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

[index.d.ts:2243](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2243)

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

[index.d.ts:2273](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2273)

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

[index.d.ts:2246](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2246)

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

[index.d.ts:2249](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2249)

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

[index.d.ts:2248](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2248)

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

[index.d.ts:2252](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2252)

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

[index.d.ts:2277](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2277)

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

[index.d.ts:2266](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2266)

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

[index.d.ts:2275](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2275)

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

[index.d.ts:2276](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2276)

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

[index.d.ts:2263](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2263)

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

[index.d.ts:2261](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2261)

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

[index.d.ts:2260](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2260)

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

[index.d.ts:2262](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2262)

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

[index.d.ts:2271](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2271)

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

[index.d.ts:2272](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2272)

___

### GetNumAchievements

• **GetNumAchievements**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2251](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2251)

___

### GetNumberOfCurrentPlayers

• **GetNumberOfCurrentPlayers**: () => `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

##### Returns

`Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Defined in

[index.d.ts:2269](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2269)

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

[index.d.ts:2240](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2240)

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

[index.d.ts:2255](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2255)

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

[index.d.ts:2256](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2256)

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

[index.d.ts:2254](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2254)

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

[index.d.ts:2250](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2250)

___

### RequestCurrentStats

• **RequestCurrentStats**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2239](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2239)

___

### RequestGlobalAchievementPercentages

• **RequestGlobalAchievementPercentages**: () => `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Defined in

[index.d.ts:2270](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2270)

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

[index.d.ts:2274](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2274)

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

[index.d.ts:2253](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2253)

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

[index.d.ts:2257](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2257)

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

[index.d.ts:2244](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2244)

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

[index.d.ts:2241](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2241)

___

### StoreStats

• **StoreStats**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2247](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2247)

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

[index.d.ts:2242](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2242)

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

[index.d.ts:2267](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2267)
