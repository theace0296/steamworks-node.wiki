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

[index.d.ts:2181](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2181)

___

### AddRequestLobbyListCompatibleMembersFilter

• **AddRequestLobbyListCompatibleMembersFilter**: (`steamIDLobby`: `unknown`) => `undefined`

#### Type declaration

▸ (`steamIDLobby`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2190](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2190)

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

[index.d.ts:2188](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2188)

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

[index.d.ts:2187](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2187)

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

[index.d.ts:2186](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2186)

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

[index.d.ts:2185](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2185)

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

[index.d.ts:2189](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2189)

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

[index.d.ts:2184](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2184)

___

### CreateLobby

• **CreateLobby**: (`eLobbyType`: `ELobbyType`, `cMaxMembers`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_ulSteamIDLobby`: `number`  }\>

#### Type declaration

▸ (`eLobbyType`, `cMaxMembers`): `Promise`<{ `m_eResult`: `EResult` ; `m_ulSteamIDLobby`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `eLobbyType` | `ELobbyType` |
| `cMaxMembers` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_ulSteamIDLobby`: `number`  }\>

#### Defined in

[index.d.ts:2192](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2192)

___

### DeleteLobbyData

• **DeleteLobbyData**: (`steamIDLobby`: `unknown`, `pchKey`: `string`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `pchKey` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2202](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2202)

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

[index.d.ts:2180](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2180)

___

### GetFavoriteGameCount

• **GetFavoriteGameCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2179](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2179)

___

### GetLobbyByIndex

• **GetLobbyByIndex**: (`iLobby`: `number`) => `unknown`

#### Type declaration

▸ (`iLobby`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iLobby` | `number` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2191](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2191)

___

### GetLobbyChatEntry

• **GetLobbyChatEntry**: (`steamIDLobby`: `unknown`, `iChatID`: `number`, `pSteamIDUser`: `unknown`, `pvData`: `unknown`, `cubData`: `number`, `peChatEntryType`: `unknown`) => `number`

#### Type declaration

▸ (`steamIDLobby`, `iChatID`, `pSteamIDUser`, `pvData`, `cubData`, `peChatEntryType`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `iChatID` | `number` |
| `pSteamIDUser` | `unknown` |
| `pvData` | `unknown` |
| `cubData` | `number` |
| `peChatEntryType` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2206](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2206)

___

### GetLobbyData

• **GetLobbyData**: (`steamIDLobby`: `unknown`, `pchKey`: `string`) => `string`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `pchKey` | `string` |

##### Returns

`string`

#### Defined in

[index.d.ts:2198](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2198)

___

### GetLobbyDataByIndex

• **GetLobbyDataByIndex**: (`steamIDLobby`: `unknown`, `iLobbyData`: `number`, `pchKey`: `string`, `cchKeyBufferSize`: `number`, `pchValue`: `string`, `cchValueBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `iLobbyData`, `pchKey`, `cchKeyBufferSize`, `pchValue`, `cchValueBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `iLobbyData` | `number` |
| `pchKey` | `string` |
| `cchKeyBufferSize` | `number` |
| `pchValue` | `string` |
| `cchValueBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2201](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2201)

___

### GetLobbyDataCount

• **GetLobbyDataCount**: (`steamIDLobby`: `unknown`) => `number`

#### Type declaration

▸ (`steamIDLobby`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2200](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2200)

___

### GetLobbyGameServer

• **GetLobbyGameServer**: (`steamIDLobby`: `unknown`, `punGameServerIP`: `number`, `punGameServerPort`: `number`, `psteamIDGameServer`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `punGameServerIP`, `punGameServerPort`, `psteamIDGameServer`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `punGameServerIP` | `number` |
| `punGameServerPort` | `number` |
| `psteamIDGameServer` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2209](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2209)

___

### GetLobbyMemberByIndex

• **GetLobbyMemberByIndex**: (`steamIDLobby`: `unknown`, `iMember`: `number`) => `unknown`

#### Type declaration

▸ (`steamIDLobby`, `iMember`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `iMember` | `number` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2197](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2197)

___

### GetLobbyMemberData

• **GetLobbyMemberData**: (`steamIDLobby`: `unknown`, `steamIDUser`: `unknown`, `pchKey`: `string`) => `string`

#### Type declaration

▸ (`steamIDLobby`, `steamIDUser`, `pchKey`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `steamIDUser` | `unknown` |
| `pchKey` | `string` |

##### Returns

`string`

#### Defined in

[index.d.ts:2203](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2203)

___

### GetLobbyMemberLimit

• **GetLobbyMemberLimit**: (`steamIDLobby`: `unknown`) => `number`

#### Type declaration

▸ (`steamIDLobby`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2211](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2211)

___

### GetLobbyOwner

• **GetLobbyOwner**: (`steamIDLobby`: `unknown`) => `unknown`

#### Type declaration

▸ (`steamIDLobby`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2214](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2214)

___

### GetNumLobbyMembers

• **GetNumLobbyMembers**: (`steamIDLobby`: `unknown`) => `number`

#### Type declaration

▸ (`steamIDLobby`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2196](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2196)

___

### InviteUserToLobby

• **InviteUserToLobby**: (`steamIDLobby`: `unknown`, `steamIDInvitee`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `steamIDInvitee`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `steamIDInvitee` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2195](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2195)

___

### JoinLobby

• **JoinLobby**: (`steamIDLobby`: `unknown`) => `Promise`<{ `m_EChatRoomEnterResponse`: `number` ; `m_bLocked`: `boolean` ; `m_rgfChatPermissions`: `number` ; `m_ulSteamIDLobby`: `number`  }\>

#### Type declaration

▸ (`steamIDLobby`): `Promise`<{ `m_EChatRoomEnterResponse`: `number` ; `m_bLocked`: `boolean` ; `m_rgfChatPermissions`: `number` ; `m_ulSteamIDLobby`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`Promise`<{ `m_EChatRoomEnterResponse`: `number` ; `m_bLocked`: `boolean` ; `m_rgfChatPermissions`: `number` ; `m_ulSteamIDLobby`: `number`  }\>

#### Defined in

[index.d.ts:2193](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2193)

___

### LeaveLobby

• **LeaveLobby**: (`steamIDLobby`: `unknown`) => `undefined`

#### Type declaration

▸ (`steamIDLobby`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2194](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2194)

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

[index.d.ts:2182](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2182)

___

### RequestLobbyData

• **RequestLobbyData**: (`steamIDLobby`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2207](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2207)

___

### RequestLobbyList

• **RequestLobbyList**: () => `Promise`<{ `m_nLobbiesMatching`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_nLobbiesMatching`: `number`  }\>

##### Returns

`Promise`<{ `m_nLobbiesMatching`: `number`  }\>

#### Defined in

[index.d.ts:2183](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2183)

___

### SendLobbyChatMsg

• **SendLobbyChatMsg**: (`steamIDLobby`: `unknown`, `pvMsgBody`: `unknown`, `cubMsgBody`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `pvMsgBody`, `cubMsgBody`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `pvMsgBody` | `unknown` |
| `cubMsgBody` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2205](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2205)

___

### SetLinkedLobby

• **SetLinkedLobby**: (`steamIDLobby`: `unknown`, `steamIDLobbyDependent`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `steamIDLobbyDependent`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `steamIDLobbyDependent` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2216](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2216)

___

### SetLobbyData

• **SetLobbyData**: (`steamIDLobby`: `unknown`, `pchKey`: `string`, `pchValue`: `string`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`, `pchValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2199](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2199)

___

### SetLobbyGameServer

• **SetLobbyGameServer**: (`steamIDLobby`: `unknown`, `unGameServerIP`: `number`, `unGameServerPort`: `number`, `steamIDGameServer`: `unknown`) => `undefined`

#### Type declaration

▸ (`steamIDLobby`, `unGameServerIP`, `unGameServerPort`, `steamIDGameServer`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `unGameServerIP` | `number` |
| `unGameServerPort` | `number` |
| `steamIDGameServer` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2208](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2208)

___

### SetLobbyJoinable

• **SetLobbyJoinable**: (`steamIDLobby`: `unknown`, `bLobbyJoinable`: `boolean`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `bLobbyJoinable`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `bLobbyJoinable` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2213](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2213)

___

### SetLobbyMemberData

• **SetLobbyMemberData**: (`steamIDLobby`: `unknown`, `pchKey`: `string`, `pchValue`: `string`) => `undefined`

#### Type declaration

▸ (`steamIDLobby`, `pchKey`, `pchValue`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2204](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2204)

___

### SetLobbyMemberLimit

• **SetLobbyMemberLimit**: (`steamIDLobby`: `unknown`, `cMaxMembers`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `cMaxMembers`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `cMaxMembers` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2210](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2210)

___

### SetLobbyOwner

• **SetLobbyOwner**: (`steamIDLobby`: `unknown`, `steamIDNewOwner`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `steamIDNewOwner`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `steamIDNewOwner` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2215](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2215)

___

### SetLobbyType

• **SetLobbyType**: (`steamIDLobby`: `unknown`, `eLobbyType`: `ELobbyType`) => `boolean`

#### Type declaration

▸ (`steamIDLobby`, `eLobbyType`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `eLobbyType` | `ELobbyType` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2212](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2212)
