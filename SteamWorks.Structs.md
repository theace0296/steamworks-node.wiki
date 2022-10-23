# Interface: Structs

[SteamWorksNamespace](../wiki/SteamWorks).Structs

## Table of contents

### Properties

- [FriendGameInfo\_t](../wiki/SteamWorks.Structs#friendgameinfo_t)
- [InputAnalogActionData\_t](../wiki/SteamWorks.Structs#inputanalogactiondata_t)
- [InputDigitalActionData\_t](../wiki/SteamWorks.Structs#inputdigitalactiondata_t)
- [InputMotionData\_t](../wiki/SteamWorks.Structs#inputmotiondata_t)
- [LeaderboardEntry\_t](../wiki/SteamWorks.Structs#leaderboardentry_t)
- [P2PSessionState\_t](../wiki/SteamWorks.Structs#p2psessionstate_t)
- [SteamIPAddress\_t](../wiki/SteamWorks.Structs#steamipaddress_t)
- [SteamInputActionEvent\_t](../wiki/SteamWorks.Structs#steaminputactionevent_t)
- [SteamItemDetails\_t](../wiki/SteamWorks.Structs#steamitemdetails_t)
- [SteamNetworkingIPAddrRender](../wiki/SteamWorks.Structs#steamnetworkingipaddrrender)
- [SteamNetworkingIdentityRender](../wiki/SteamWorks.Structs#steamnetworkingidentityrender)
- [SteamParamStringArray\_t](../wiki/SteamWorks.Structs#steamparamstringarray_t)
- [SteamPartyBeaconLocation\_t](../wiki/SteamWorks.Structs#steampartybeaconlocation_t)
- [SteamUGCDetails\_t](../wiki/SteamWorks.Structs#steamugcdetails_t)

## Properties

### FriendGameInfo\_t

• **FriendGameInfo\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_gameID` | [`CGameID`](../wiki/SteamWorks.CGameID) |
| `m_steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `m_unGameIP` | `number` |
| `m_usGamePort` | `number` |
| `m_usQueryPort` | `number` |

#### Defined in

[index.d.ts:333](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L333)

___

### InputAnalogActionData\_t

• **InputAnalogActionData\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `bActive` | `boolean` |
| `eMode` | `EInputSourceMode` |
| `x` | `number` |
| `y` | `number` |

#### Defined in

[index.d.ts:465](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L465)

___

### InputDigitalActionData\_t

• **InputDigitalActionData\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `bActive` | `boolean` |
| `bState` | `boolean` |

#### Defined in

[index.d.ts:477](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L477)

___

### InputMotionData\_t

• **InputMotionData\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `posAccelX` | `number` |
| `posAccelY` | `number` |
| `posAccelZ` | `number` |
| `rotQuatW` | `number` |
| `rotQuatX` | `number` |
| `rotQuatY` | `number` |
| `rotQuatZ` | `number` |
| `rotVelX` | `number` |
| `rotVelY` | `number` |
| `rotVelZ` | `number` |

#### Defined in

[index.d.ts:485](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L485)

___

### LeaderboardEntry\_t

• **LeaderboardEntry\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_cDetails` | `number` |
| `m_hUGC` | `bigint` |
| `m_nGlobalRank` | `number` |
| `m_nScore` | `number` |
| `m_steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

#### Defined in

[index.d.ts:355](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L355)

___

### P2PSessionState\_t

• **P2PSessionState\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_bConnecting` | `number` |
| `m_bConnectionActive` | `number` |
| `m_bUsingRelay` | `number` |
| `m_eP2PSessionError` | `number` |
| `m_nBytesQueuedForSend` | `number` |
| `m_nPacketsQueuedForSend` | `number` |
| `m_nRemoteIP` | `number` |
| `m_nRemotePort` | `number` |

#### Defined in

[index.d.ts:369](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L369)

___

### SteamIPAddress\_t

• **SteamIPAddress\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `IsSet` | () => `boolean` |
| `m_eType` | `ESteamIPType` |
| `m_rgubIPv6` | `number` |

#### Defined in

[index.d.ts:323](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L323)

___

### SteamInputActionEvent\_t

• **SteamInputActionEvent\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `analogAction` | `unknown` |
| `controllerHandle` | `bigint` |
| `eEventType` | `ESteamInputActionEventType` |

#### Defined in

[index.d.ts:509](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L509)

___

### SteamItemDetails\_t

• **SteamItemDetails\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_iDefinition` | `number` |
| `m_itemId` | `bigint` |
| `m_unFlags` | `number` |
| `m_unQuantity` | `number` |

#### Defined in

[index.d.ts:453](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L453)

___

### SteamNetworkingIPAddrRender

• **SteamNetworkingIPAddrRender**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:520](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L520)

___

### SteamNetworkingIdentityRender

• **SteamNetworkingIdentityRender**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:519](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L519)

___

### SteamParamStringArray\_t

• **SteamParamStringArray\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_nNumStrings` | `number` |
| `m_ppStrings` | `unknown` |

#### Defined in

[index.d.ts:389](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L389)

___

### SteamPartyBeaconLocation\_t

• **SteamPartyBeaconLocation\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_eType` | `ESteamPartyBeaconLocationType` |
| `m_ulLocationID` | `bigint` |

#### Defined in

[index.d.ts:347](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L347)

___

### SteamUGCDetails\_t

• **SteamUGCDetails\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_bAcceptedForUse` | `boolean` |
| `m_bBanned` | `boolean` |
| `m_bTagsTruncated` | `boolean` |
| `m_eFileType` | `EWorkshopFileType` |
| `m_eResult` | `EResult` |
| `m_eVisibility` | `ERemoteStoragePublishedFileVisibility` |
| `m_flScore` | `number` |
| `m_hFile` | `bigint` |
| `m_hPreviewFile` | `bigint` |
| `m_nConsumerAppID` | `number` |
| `m_nCreatorAppID` | `number` |
| `m_nFileSize` | `number` |
| `m_nPreviewFileSize` | `number` |
| `m_nPublishedFileId` | `bigint` |
| `m_pchFileName` | `string` |
| `m_rgchDescription` | `string` |
| `m_rgchTags` | `string` |
| `m_rgchTitle` | `string` |
| `m_rgchURL` | `string` |
| `m_rtimeAddedToUserList` | `number` |
| `m_rtimeCreated` | `number` |
| `m_rtimeUpdated` | `number` |
| `m_ulSteamIDOwner` | `bigint` |
| `m_unNumChildren` | `number` |
| `m_unVotesDown` | `number` |
| `m_unVotesUp` | `number` |

#### Defined in

[index.d.ts:397](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L397)
