# Interface: SteamUserStats

[Steamworks-Node](../wiki/index).[SteamWorksNamespace](../wiki/index.SteamWorks).SteamUserStats

## Table of contents

### Properties

- [AttachLeaderboardUGC](../wiki/index.SteamWorks.SteamUserStats#attachleaderboardugc)
- [ClearAchievement](../wiki/index.SteamWorks.SteamUserStats#clearachievement)
- [DownloadLeaderboardEntries](../wiki/index.SteamWorks.SteamUserStats#downloadleaderboardentries)
- [DownloadLeaderboardEntriesForUsers](../wiki/index.SteamWorks.SteamUserStats#downloadleaderboardentriesforusers)
- [FindLeaderboard](../wiki/index.SteamWorks.SteamUserStats#findleaderboard)
- [FindOrCreateLeaderboard](../wiki/index.SteamWorks.SteamUserStats#findorcreateleaderboard)
- [GetAchievement](../wiki/index.SteamWorks.SteamUserStats#getachievement)
- [GetAchievementAchievedPercent](../wiki/index.SteamWorks.SteamUserStats#getachievementachievedpercent)
- [GetAchievementAndUnlockTime](../wiki/index.SteamWorks.SteamUserStats#getachievementandunlocktime)
- [GetAchievementDisplayAttribute](../wiki/index.SteamWorks.SteamUserStats#getachievementdisplayattribute)
- [GetAchievementIcon](../wiki/index.SteamWorks.SteamUserStats#getachievementicon)
- [GetAchievementName](../wiki/index.SteamWorks.SteamUserStats#getachievementname)
- [GetAchievementProgressLimits](../wiki/index.SteamWorks.SteamUserStats#getachievementprogresslimits)
- [GetDownloadedLeaderboardEntry](../wiki/index.SteamWorks.SteamUserStats#getdownloadedleaderboardentry)
- [GetGlobalStat](../wiki/index.SteamWorks.SteamUserStats#getglobalstat)
- [GetGlobalStatHistory](../wiki/index.SteamWorks.SteamUserStats#getglobalstathistory)
- [GetLeaderboardDisplayType](../wiki/index.SteamWorks.SteamUserStats#getleaderboarddisplaytype)
- [GetLeaderboardEntryCount](../wiki/index.SteamWorks.SteamUserStats#getleaderboardentrycount)
- [GetLeaderboardName](../wiki/index.SteamWorks.SteamUserStats#getleaderboardname)
- [GetLeaderboardSortMethod](../wiki/index.SteamWorks.SteamUserStats#getleaderboardsortmethod)
- [GetMostAchievedAchievementInfo](../wiki/index.SteamWorks.SteamUserStats#getmostachievedachievementinfo)
- [GetNextMostAchievedAchievementInfo](../wiki/index.SteamWorks.SteamUserStats#getnextmostachievedachievementinfo)
- [GetNumAchievements](../wiki/index.SteamWorks.SteamUserStats#getnumachievements)
- [GetNumberOfCurrentPlayers](../wiki/index.SteamWorks.SteamUserStats#getnumberofcurrentplayers)
- [GetStat](../wiki/index.SteamWorks.SteamUserStats#getstat)
- [GetUserAchievement](../wiki/index.SteamWorks.SteamUserStats#getuserachievement)
- [GetUserAchievementAndUnlockTime](../wiki/index.SteamWorks.SteamUserStats#getuserachievementandunlocktime)
- [GetUserStat](../wiki/index.SteamWorks.SteamUserStats#getuserstat)
- [IndicateAchievementProgress](../wiki/index.SteamWorks.SteamUserStats#indicateachievementprogress)
- [RequestCurrentStats](../wiki/index.SteamWorks.SteamUserStats#requestcurrentstats)
- [RequestGlobalAchievementPercentages](../wiki/index.SteamWorks.SteamUserStats#requestglobalachievementpercentages)
- [RequestGlobalStats](../wiki/index.SteamWorks.SteamUserStats#requestglobalstats)
- [RequestUserStats](../wiki/index.SteamWorks.SteamUserStats#requestuserstats)
- [ResetAllStats](../wiki/index.SteamWorks.SteamUserStats#resetallstats)
- [SetAchievement](../wiki/index.SteamWorks.SteamUserStats#setachievement)
- [SetStat](../wiki/index.SteamWorks.SteamUserStats#setstat)
- [StoreStats](../wiki/index.SteamWorks.SteamUserStats#storestats)
- [UpdateAvgRateStat](../wiki/index.SteamWorks.SteamUserStats#updateavgratestat)
- [UploadLeaderboardScore](../wiki/index.SteamWorks.SteamUserStats#uploadleaderboardscore)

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

[index.d.ts:687](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L687)

___

### ClearAchievement

• **ClearAchievement**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:664](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L664)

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

[index.d.ts:683](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L683)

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

[index.d.ts:684](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L684)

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

[index.d.ts:678](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L678)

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

[index.d.ts:677](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L677)

___

### GetAchievement

• **GetAchievement**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:662](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L662)

___

### GetAchievementAchievedPercent

• **GetAchievementAchievedPercent**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:692](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L692)

___

### GetAchievementAndUnlockTime

• **GetAchievementAndUnlockTime**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:665](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L665)

___

### GetAchievementDisplayAttribute

• **GetAchievementDisplayAttribute**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:668](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L668)

___

### GetAchievementIcon

• **GetAchievementIcon**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:667](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L667)

___

### GetAchievementName

• **GetAchievementName**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:671](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L671)

___

### GetAchievementProgressLimits

• **GetAchievementProgressLimits**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:696](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L696)

___

### GetDownloadedLeaderboardEntry

• **GetDownloadedLeaderboardEntry**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:685](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L685)

___

### GetGlobalStat

• **GetGlobalStat**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:694](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L694)

___

### GetGlobalStatHistory

• **GetGlobalStatHistory**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:695](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L695)

___

### GetLeaderboardDisplayType

• **GetLeaderboardDisplayType**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:682](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L682)

___

### GetLeaderboardEntryCount

• **GetLeaderboardEntryCount**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:680](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L680)

___

### GetLeaderboardName

• **GetLeaderboardName**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:679](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L679)

___

### GetLeaderboardSortMethod

• **GetLeaderboardSortMethod**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:681](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L681)

___

### GetMostAchievedAchievementInfo

• **GetMostAchievedAchievementInfo**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:690](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L690)

___

### GetNextMostAchievedAchievementInfo

• **GetNextMostAchievedAchievementInfo**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:691](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L691)

___

### GetNumAchievements

• **GetNumAchievements**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:670](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L670)

___

### GetNumberOfCurrentPlayers

• **GetNumberOfCurrentPlayers**: () => `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

##### Returns

`Promise`<{ `m_bSuccess`: `number` ; `m_cPlayers`: `number`  }\>

#### Defined in

[index.d.ts:688](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L688)

___

### GetStat

• **GetStat**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:659](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L659)

___

### GetUserAchievement

• **GetUserAchievement**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:674](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L674)

___

### GetUserAchievementAndUnlockTime

• **GetUserAchievementAndUnlockTime**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:675](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L675)

___

### GetUserStat

• **GetUserStat**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:673](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L673)

___

### IndicateAchievementProgress

• **IndicateAchievementProgress**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:669](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L669)

___

### RequestCurrentStats

• **RequestCurrentStats**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:658](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L658)

___

### RequestGlobalAchievementPercentages

• **RequestGlobalAchievementPercentages**: () => `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nGameID`: `number`  }\>

#### Defined in

[index.d.ts:689](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L689)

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

[index.d.ts:693](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L693)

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

[index.d.ts:672](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L672)

___

### ResetAllStats

• **ResetAllStats**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:676](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L676)

___

### SetAchievement

• **SetAchievement**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:663](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L663)

___

### SetStat

• **SetStat**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:660](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L660)

___

### StoreStats

• **StoreStats**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:666](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L666)

___

### UpdateAvgRateStat

• **UpdateAvgRateStat**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:661](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L661)

___

### UploadLeaderboardScore

• **UploadLeaderboardScore**: (`hSteamLeaderboard`: `number`, `eLeaderboardUploadScoreMethod`: `ELeaderboardUploadScoreMethod`, `nScore`: `number`, `pScoreDetails`: `unknown`, `cScoreDetailsCount`: `number`) => `Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

#### Type declaration

▸ (`hSteamLeaderboard`, `eLeaderboardUploadScoreMethod`, `nScore`, `pScoreDetails`, `cScoreDetailsCount`): `Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSteamLeaderboard` | `number` |
| `eLeaderboardUploadScoreMethod` | `ELeaderboardUploadScoreMethod` |
| `nScore` | `number` |
| `pScoreDetails` | `unknown` |
| `cScoreDetailsCount` | `number` |

##### Returns

`Promise`<{ `m_bScoreChanged`: `number` ; `m_bSuccess`: `number` ; `m_hSteamLeaderboard`: `number` ; `m_nGlobalRankNew`: `number` ; `m_nGlobalRankPrevious`: `number` ; `m_nScore`: `number`  }\>

#### Defined in

[index.d.ts:686](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L686)
