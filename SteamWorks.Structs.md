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
| `m_gameID` | `unknown` |
| `m_steamIDLobby` | `unknown` |
| `m_unGameIP` | `number` |
| `m_usGamePort` | `number` |
| `m_usQueryPort` | `number` |

#### Defined in

[index.d.ts:309](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L309)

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

[index.d.ts:441](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L441)

___

### InputDigitalActionData\_t

• **InputDigitalActionData\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `bActive` | `boolean` |
| `bState` | `boolean` |

#### Defined in

[index.d.ts:453](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L453)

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

[index.d.ts:461](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L461)

___

### LeaderboardEntry\_t

• **LeaderboardEntry\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_cDetails` | `number` |
| `m_hUGC` | `number` |
| `m_nGlobalRank` | `number` |
| `m_nScore` | `number` |
| `m_steamIDUser` | `unknown` |

#### Defined in

[index.d.ts:331](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L331)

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

[index.d.ts:345](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L345)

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

[index.d.ts:299](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L299)

___

### SteamInputActionEvent\_t

• **SteamInputActionEvent\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `analogAction` | `unknown` |
| `controllerHandle` | `number` |
| `eEventType` | `ESteamInputActionEventType` |

#### Defined in

[index.d.ts:485](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L485)

___

### SteamItemDetails\_t

• **SteamItemDetails\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_iDefinition` | `number` |
| `m_itemId` | `number` |
| `m_unFlags` | `number` |
| `m_unQuantity` | `number` |

#### Defined in

[index.d.ts:429](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L429)

___

### SteamNetworkingIPAddrRender

• **SteamNetworkingIPAddrRender**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:496](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L496)

___

### SteamNetworkingIdentityRender

• **SteamNetworkingIdentityRender**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:495](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L495)

___

### SteamParamStringArray\_t

• **SteamParamStringArray\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_nNumStrings` | `number` |
| `m_ppStrings` | `unknown` |

#### Defined in

[index.d.ts:365](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L365)

___

### SteamPartyBeaconLocation\_t

• **SteamPartyBeaconLocation\_t**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `m_eType` | `ESteamPartyBeaconLocationType` |
| `m_ulLocationID` | `number` |

#### Defined in

[index.d.ts:323](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L323)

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
| `m_hFile` | `number` |
| `m_hPreviewFile` | `number` |
| `m_nConsumerAppID` | `number` |
| `m_nCreatorAppID` | `number` |
| `m_nFileSize` | `number` |
| `m_nPreviewFileSize` | `number` |
| `m_nPublishedFileId` | `number` |
| `m_pchFileName` | `string` |
| `m_rgchDescription` | `string` |
| `m_rgchTags` | `string` |
| `m_rgchTitle` | `string` |
| `m_rgchURL` | `string` |
| `m_rtimeAddedToUserList` | `number` |
| `m_rtimeCreated` | `number` |
| `m_rtimeUpdated` | `number` |
| `m_ulSteamIDOwner` | `number` |
| `m_unNumChildren` | `number` |
| `m_unVotesDown` | `number` |
| `m_unVotesUp` | `number` |

#### Defined in

[index.d.ts:373](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L373)
