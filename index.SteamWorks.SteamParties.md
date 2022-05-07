# Interface: SteamParties

[Steamworks-Node](../wiki/index).[SteamWorksNamespace](../wiki/index.SteamWorks).SteamParties

## Table of contents

### Properties

- [CancelReservation](../wiki/index.SteamWorks.SteamParties#cancelreservation)
- [ChangeNumOpenSlots](../wiki/index.SteamWorks.SteamParties#changenumopenslots)
- [CreateBeacon](../wiki/index.SteamWorks.SteamParties#createbeacon)
- [DestroyBeacon](../wiki/index.SteamWorks.SteamParties#destroybeacon)
- [GetAvailableBeaconLocations](../wiki/index.SteamWorks.SteamParties#getavailablebeaconlocations)
- [GetBeaconByIndex](../wiki/index.SteamWorks.SteamParties#getbeaconbyindex)
- [GetBeaconDetails](../wiki/index.SteamWorks.SteamParties#getbeacondetails)
- [GetBeaconLocationData](../wiki/index.SteamWorks.SteamParties#getbeaconlocationdata)
- [GetNumActiveBeacons](../wiki/index.SteamWorks.SteamParties#getnumactivebeacons)
- [GetNumAvailableBeaconLocations](../wiki/index.SteamWorks.SteamParties#getnumavailablebeaconlocations)
- [JoinParty](../wiki/index.SteamWorks.SteamParties#joinparty)
- [OnReservationCompleted](../wiki/index.SteamWorks.SteamParties#onreservationcompleted)

## Properties

### CancelReservation

• **CancelReservation**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:652](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L652)

___

### ChangeNumOpenSlots

• **ChangeNumOpenSlots**: (`ulBeacon`: `number`, `unOpenSlots`: `number`) => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (`ulBeacon`, `unOpenSlots`): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `number` |
| `unOpenSlots` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:653](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L653)

___

### CreateBeacon

• **CreateBeacon**: (`unOpenSlots`: `number`, `pBeaconLocation`: `unknown`, `pchConnectString`: `string`, `pchMetadata`: `string`) => `Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `number`  }\>

#### Type declaration

▸ (`unOpenSlots`, `pBeaconLocation`, `pchConnectString`, `pchMetadata`): `Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unOpenSlots` | `number` |
| `pBeaconLocation` | `unknown` |
| `pchConnectString` | `string` |
| `pchMetadata` | `string` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `number`  }\>

#### Defined in

[index.d.ts:650](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L650)

___

### DestroyBeacon

• **DestroyBeacon**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:654](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L654)

___

### GetAvailableBeaconLocations

• **GetAvailableBeaconLocations**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:649](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L649)

___

### GetBeaconByIndex

• **GetBeaconByIndex**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:645](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L645)

___

### GetBeaconDetails

• **GetBeaconDetails**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:646](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L646)

___

### GetBeaconLocationData

• **GetBeaconLocationData**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:655](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L655)

___

### GetNumActiveBeacons

• **GetNumActiveBeacons**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:644](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L644)

___

### GetNumAvailableBeaconLocations

• **GetNumAvailableBeaconLocations**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:648](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L648)

___

### JoinParty

• **JoinParty**: (`ulBeaconID`: `number`) => `Promise`<{ `m_SteamIDBeaconOwner`: `unknown` ; `m_eResult`: `EResult` ; `m_rgchConnectString`: `string` ; `m_ulBeaconID`: `number`  }\>

#### Type declaration

▸ (`ulBeaconID`): `Promise`<{ `m_SteamIDBeaconOwner`: `unknown` ; `m_eResult`: `EResult` ; `m_rgchConnectString`: `string` ; `m_ulBeaconID`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeaconID` | `number` |

##### Returns

`Promise`<{ `m_SteamIDBeaconOwner`: `unknown` ; `m_eResult`: `EResult` ; `m_rgchConnectString`: `string` ; `m_ulBeaconID`: `number`  }\>

#### Defined in

[index.d.ts:647](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L647)

___

### OnReservationCompleted

• **OnReservationCompleted**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:651](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L651)
