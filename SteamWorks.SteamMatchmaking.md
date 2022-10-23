# Interface: SteamMatchmaking

[SteamWorksNamespace](../wiki/SteamWorks).SteamMatchmaking

## Table of contents

### Properties

- [AddFavoriteGame](../wiki/SteamWorks.SteamMatchmaking#addfavoritegame)
- [AddRequestLobbyListCompatibleMembersFilter](../wiki/SteamWorks.SteamMatchmaking#addrequestlobbylistcompatiblemembersfilter)
- [AddRequestLobbyListDistanceFilter](../wiki/SteamWorks.SteamMatchmaking#addrequestlobbylistdistancefilter)
- [AddRequestLobbyListFilterSlotsAvailable](../wiki/SteamWorks.SteamMatchmaking#addrequestlobbylistfilterslotsavailable)
- [AddRequestLobbyListNearValueFilter](../wiki/SteamWorks.SteamMatchmaking#addrequestlobbylistnearvaluefilter)
- [AddRequestLobbyListNumericalFilter](../wiki/SteamWorks.SteamMatchmaking#addrequestlobbylistnumericalfilter)
- [AddRequestLobbyListResultCountFilter](../wiki/SteamWorks.SteamMatchmaking#addrequestlobbylistresultcountfilter)
- [AddRequestLobbyListStringFilter](../wiki/SteamWorks.SteamMatchmaking#addrequestlobbyliststringfilter)
- [CreateLobby](../wiki/SteamWorks.SteamMatchmaking#createlobby)
- [DeleteLobbyData](../wiki/SteamWorks.SteamMatchmaking#deletelobbydata)
- [GetFavoriteGame](../wiki/SteamWorks.SteamMatchmaking#getfavoritegame)
- [GetFavoriteGameCount](../wiki/SteamWorks.SteamMatchmaking#getfavoritegamecount)
- [GetLobbyByIndex](../wiki/SteamWorks.SteamMatchmaking#getlobbybyindex)
- [GetLobbyChatEntry](../wiki/SteamWorks.SteamMatchmaking#getlobbychatentry)
- [GetLobbyData](../wiki/SteamWorks.SteamMatchmaking#getlobbydata)
- [GetLobbyDataByIndex](../wiki/SteamWorks.SteamMatchmaking#getlobbydatabyindex)
- [GetLobbyDataCount](../wiki/SteamWorks.SteamMatchmaking#getlobbydatacount)
- [GetLobbyGameServer](../wiki/SteamWorks.SteamMatchmaking#getlobbygameserver)
- [GetLobbyMemberByIndex](../wiki/SteamWorks.SteamMatchmaking#getlobbymemberbyindex)
- [GetLobbyMemberData](../wiki/SteamWorks.SteamMatchmaking#getlobbymemberdata)
- [GetLobbyMemberLimit](../wiki/SteamWorks.SteamMatchmaking#getlobbymemberlimit)
- [GetLobbyOwner](../wiki/SteamWorks.SteamMatchmaking#getlobbyowner)
- [GetNumLobbyMembers](../wiki/SteamWorks.SteamMatchmaking#getnumlobbymembers)
- [InviteUserToLobby](../wiki/SteamWorks.SteamMatchmaking#inviteusertolobby)
- [JoinLobby](../wiki/SteamWorks.SteamMatchmaking#joinlobby)
- [LeaveLobby](../wiki/SteamWorks.SteamMatchmaking#leavelobby)
- [RemoveFavoriteGame](../wiki/SteamWorks.SteamMatchmaking#removefavoritegame)
- [RequestLobbyData](../wiki/SteamWorks.SteamMatchmaking#requestlobbydata)
- [RequestLobbyList](../wiki/SteamWorks.SteamMatchmaking#requestlobbylist)
- [SendLobbyChatMsg](../wiki/SteamWorks.SteamMatchmaking#sendlobbychatmsg)
- [SetLinkedLobby](../wiki/SteamWorks.SteamMatchmaking#setlinkedlobby)
- [SetLobbyData](../wiki/SteamWorks.SteamMatchmaking#setlobbydata)
- [SetLobbyGameServer](../wiki/SteamWorks.SteamMatchmaking#setlobbygameserver)
- [SetLobbyJoinable](../wiki/SteamWorks.SteamMatchmaking#setlobbyjoinable)
- [SetLobbyMemberData](../wiki/SteamWorks.SteamMatchmaking#setlobbymemberdata)
- [SetLobbyMemberLimit](../wiki/SteamWorks.SteamMatchmaking#setlobbymemberlimit)
- [SetLobbyOwner](../wiki/SteamWorks.SteamMatchmaking#setlobbyowner)
- [SetLobbyType](../wiki/SteamWorks.SteamMatchmaking#setlobbytype)

## Properties

### AddFavoriteGame

• **AddFavoriteGame**: (`nAppID`: `number`, `nIP`: `number`, `nConnPort`: `number`, `nQueryPort`: `number`, `unFlags`: `number`, `rTime32LastPlayedOnServer`: `number`) => `number`

#### Type declaration

▸ (`nAppID`, `nIP`, `nConnPort`, `nQueryPort`, `unFlags`, `rTime32LastPlayedOnServer`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |
| `nIP` | `number` |
| `nConnPort` | `number` |
| `nQueryPort` | `number` |
| `unFlags` | `number` |
| `rTime32LastPlayedOnServer` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2296](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2296)

___

### AddRequestLobbyListCompatibleMembersFilter

• **AddRequestLobbyListCompatibleMembersFilter**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `undefined`

#### Type declaration

▸ (`steamIDLobby`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2305](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2305)

___

### AddRequestLobbyListDistanceFilter

• **AddRequestLobbyListDistanceFilter**: (`eLobbyDistanceFilter`: `ELobbyDistanceFilter`) => `undefined`

#### Type declaration

▸ (`eLobbyDistanceFilter`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eLobbyDistanceFilter` | `ELobbyDistanceFilter` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2303](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2303)

___

### AddRequestLobbyListFilterSlotsAvailable

• **AddRequestLobbyListFilterSlotsAvailable**: (`nSlotsAvailable`: `number`) => `undefined`

#### Type declaration

▸ (`nSlotsAvailable`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nSlotsAvailable` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2302](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2302)

___

### AddRequestLobbyListNearValueFilter

• **AddRequestLobbyListNearValueFilter**: (`pchKeyToMatch`: `string`, `nValueToBeCloseTo`: `number`) => `undefined`

#### Type declaration

▸ (`pchKeyToMatch`, `nValueToBeCloseTo`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchKeyToMatch` | `string` |
| `nValueToBeCloseTo` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2301](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2301)

___

### AddRequestLobbyListNumericalFilter

• **AddRequestLobbyListNumericalFilter**: (`pchKeyToMatch`: `string`, `nValueToMatch`: `number`, `eComparisonType`: `ELobbyComparison`) => `undefined`

#### Type declaration

▸ (`pchKeyToMatch`, `nValueToMatch`, `eComparisonType`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchKeyToMatch` | `string` |
| `nValueToMatch` | `number` |
| `eComparisonType` | `ELobbyComparison` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2300](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2300)

___

### AddRequestLobbyListResultCountFilter

• **AddRequestLobbyListResultCountFilter**: (`cMaxResults`: `number`) => `undefined`

#### Type declaration

▸ (`cMaxResults`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `cMaxResults` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2304](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2304)

___

### AddRequestLobbyListStringFilter

• **AddRequestLobbyListStringFilter**: (`pchKeyToMatch`: `string`, `pchValueToMatch`: `string`, `eComparisonType`: `ELobbyComparison`) => `undefined`

#### Type declaration

▸ (`pchKeyToMatch`, `pchValueToMatch`, `eComparisonType`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchKeyToMatch` | `string` |
| `pchValueToMatch` | `string` |
| `eComparisonType` | `ELobbyComparison` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2299](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2299)

___

### CreateLobby

• **CreateLobby**: (`eLobbyType`: `ELobbyType`, `cMaxMembers`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_ulSteamIDLobby`: `bigint`  }\>

#### Type declaration

▸ (`eLobbyType`, `cMaxMembers`): `Promise`<{ `m_eResult`: `EResult` ; `m_ulSteamIDLobby`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `eLobbyType` | `ELobbyType` |
| `cMaxMembers` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_ulSteamIDLobby`: `bigint`  }\>

#### Defined in

[index.d.ts:2307](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2307)

___

### DeleteLobbyData

• **DeleteLobbyData**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchKey`: `string`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchKey` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2317](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2317)

___

### GetFavoriteGame

• **GetFavoriteGame**: (`iGame`: `number`, `pnAppID`: `unknown`, `pnIP`: `number`, `pnConnPort`: `number`, `pnQueryPort`: `number`, `punFlags`: `number`, `pRTime32LastPlayedOnServer`: `number`) => `boolean`

#### Type declaration

▸ (`iGame`, `pnAppID`, `pnIP`, `pnConnPort`, `pnQueryPort`, `punFlags`, `pRTime32LastPlayedOnServer`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iGame` | `number` |
| `pnAppID` | `unknown` |
| `pnIP` | `number` |
| `pnConnPort` | `number` |
| `pnQueryPort` | `number` |
| `punFlags` | `number` |
| `pRTime32LastPlayedOnServer` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2295](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2295)

___

### GetFavoriteGameCount

• **GetFavoriteGameCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2294](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2294)

___

### GetLobbyByIndex

• **GetLobbyByIndex**: (`iLobby`: `number`) => [`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Type declaration

▸ (`iLobby`): [`CSteamID`](../wiki/SteamWorks.CSteamID)

##### Parameters

| Name | Type |
| :------ | :------ |
| `iLobby` | `number` |

##### Returns

[`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Defined in

[index.d.ts:2306](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2306)

___

### GetLobbyChatEntry

• **GetLobbyChatEntry**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `iChatID`: `number`, `pSteamIDUser`: `unknown`, `pvData`: `unknown`, `cubData`: `number`, `peChatEntryType`: `unknown`) => `number`

#### Type declaration

▸ (`steamIDLobby`, `iChatID`, `pSteamIDUser`, `pvData`, `cubData`, `peChatEntryType`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `iChatID` | `number` |
| `pSteamIDUser` | `unknown` |
| `pvData` | `unknown` |
| `cubData` | `number` |
| `peChatEntryType` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2321](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2321)

___

### GetLobbyData

• **GetLobbyData**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchKey`: `string`) => `string`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchKey` | `string` |

##### Returns

`string`

#### Defined in

[index.d.ts:2313](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2313)

___

### GetLobbyDataByIndex

• **GetLobbyDataByIndex**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `iLobbyData`: `number`, `pchKey`: `string`, `cchKeyBufferSize`: `number`, `pchValue`: `string`, `cchValueBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `iLobbyData`, `pchKey`, `cchKeyBufferSize`, `pchValue`, `cchValueBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `iLobbyData` | `number` |
| `pchKey` | `string` |
| `cchKeyBufferSize` | `number` |
| `pchValue` | `string` |
| `cchValueBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2316](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2316)

___

### GetLobbyDataCount

• **GetLobbyDataCount**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `number`

#### Type declaration

▸ (`steamIDLobby`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`number`

#### Defined in

[index.d.ts:2315](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2315)

___

### GetLobbyGameServer

• **GetLobbyGameServer**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `punGameServerIP`: `number`, `punGameServerPort`: `number`, `psteamIDGameServer`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `punGameServerIP`, `punGameServerPort`, `psteamIDGameServer`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `punGameServerIP` | `number` |
| `punGameServerPort` | `number` |
| `psteamIDGameServer` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2324](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2324)

___

### GetLobbyMemberByIndex

• **GetLobbyMemberByIndex**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `iMember`: `number`) => [`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Type declaration

▸ (`steamIDLobby`, `iMember`): [`CSteamID`](../wiki/SteamWorks.CSteamID)

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `iMember` | `number` |

##### Returns

[`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Defined in

[index.d.ts:2312](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2312)

___

### GetLobbyMemberData

• **GetLobbyMemberData**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchKey`: `string`) => `string`

#### Type declaration

▸ (`steamIDLobby`, `steamIDUser`, `pchKey`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchKey` | `string` |

##### Returns

`string`

#### Defined in

[index.d.ts:2318](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2318)

___

### GetLobbyMemberLimit

• **GetLobbyMemberLimit**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `number`

#### Type declaration

▸ (`steamIDLobby`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`number`

#### Defined in

[index.d.ts:2326](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2326)

___

### GetLobbyOwner

• **GetLobbyOwner**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => [`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Type declaration

▸ (`steamIDLobby`): [`CSteamID`](../wiki/SteamWorks.CSteamID)

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

[`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Defined in

[index.d.ts:2329](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2329)

___

### GetNumLobbyMembers

• **GetNumLobbyMembers**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `number`

#### Type declaration

▸ (`steamIDLobby`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`number`

#### Defined in

[index.d.ts:2311](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2311)

___

### InviteUserToLobby

• **InviteUserToLobby**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `steamIDInvitee`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `steamIDInvitee`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `steamIDInvitee` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2310](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2310)

___

### JoinLobby

• **JoinLobby**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `Promise`<{ `m_EChatRoomEnterResponse`: `number` ; `m_bLocked`: `boolean` ; `m_rgfChatPermissions`: `number` ; `m_ulSteamIDLobby`: `bigint`  }\>

#### Type declaration

▸ (`steamIDLobby`): `Promise`<{ `m_EChatRoomEnterResponse`: `number` ; `m_bLocked`: `boolean` ; `m_rgfChatPermissions`: `number` ; `m_ulSteamIDLobby`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`Promise`<{ `m_EChatRoomEnterResponse`: `number` ; `m_bLocked`: `boolean` ; `m_rgfChatPermissions`: `number` ; `m_ulSteamIDLobby`: `bigint`  }\>

#### Defined in

[index.d.ts:2308](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2308)

___

### LeaveLobby

• **LeaveLobby**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `undefined`

#### Type declaration

▸ (`steamIDLobby`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2309](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2309)

___

### RemoveFavoriteGame

• **RemoveFavoriteGame**: (`nAppID`: `number`, `nIP`: `number`, `nConnPort`: `number`, `nQueryPort`: `number`, `unFlags`: `number`) => `boolean`

#### Type declaration

▸ (`nAppID`, `nIP`, `nConnPort`, `nQueryPort`, `unFlags`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |
| `nIP` | `number` |
| `nConnPort` | `number` |
| `nQueryPort` | `number` |
| `unFlags` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2297](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2297)

___

### RequestLobbyData

• **RequestLobbyData**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `boolean`

#### Type declaration

▸ (`steamIDLobby`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2322](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2322)

___

### RequestLobbyList

• **RequestLobbyList**: () => `Promise`<{ `m_nLobbiesMatching`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_nLobbiesMatching`: `number`  }\>

##### Returns

`Promise`<{ `m_nLobbiesMatching`: `number`  }\>

#### Defined in

[index.d.ts:2298](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2298)

___

### SendLobbyChatMsg

• **SendLobbyChatMsg**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pvMsgBody`: `unknown`, `cubMsgBody`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `pvMsgBody`, `cubMsgBody`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pvMsgBody` | `unknown` |
| `cubMsgBody` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2320](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2320)

___

### SetLinkedLobby

• **SetLinkedLobby**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `steamIDLobbyDependent`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `steamIDLobbyDependent`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `steamIDLobbyDependent` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2331](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2331)

___

### SetLobbyData

• **SetLobbyData**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchKey`: `string`, `pchValue`: `string`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`, `pchValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2314](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2314)

___

### SetLobbyGameServer

• **SetLobbyGameServer**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `unGameServerIP`: `number`, `unGameServerPort`: `number`, `steamIDGameServer`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `undefined`

#### Type declaration

▸ (`steamIDLobby`, `unGameServerIP`, `unGameServerPort`, `steamIDGameServer`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `unGameServerIP` | `number` |
| `unGameServerPort` | `number` |
| `steamIDGameServer` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2323](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2323)

___

### SetLobbyJoinable

• **SetLobbyJoinable**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `bLobbyJoinable`: `boolean`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `bLobbyJoinable`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `bLobbyJoinable` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2328](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2328)

___

### SetLobbyMemberData

• **SetLobbyMemberData**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchKey`: `string`, `pchValue`: `string`) => `undefined`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`, `pchValue`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2319](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2319)

___

### SetLobbyMemberLimit

• **SetLobbyMemberLimit**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `cMaxMembers`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `cMaxMembers`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `cMaxMembers` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2325](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2325)

___

### SetLobbyOwner

• **SetLobbyOwner**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `steamIDNewOwner`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `steamIDNewOwner`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `steamIDNewOwner` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2330](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2330)

___

### SetLobbyType

• **SetLobbyType**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `eLobbyType`: `ELobbyType`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `eLobbyType`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `eLobbyType` | `ELobbyType` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2327](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2327)
