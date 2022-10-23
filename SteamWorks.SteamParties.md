# Interface: SteamParties

[SteamWorksNamespace](../wiki/SteamWorks).SteamParties

## Table of contents

### Properties

- [CancelReservation](../wiki/SteamWorks.SteamParties#cancelreservation)
- [ChangeNumOpenSlots](../wiki/SteamWorks.SteamParties#changenumopenslots)
- [CreateBeacon](../wiki/SteamWorks.SteamParties#createbeacon)
- [DestroyBeacon](../wiki/SteamWorks.SteamParties#destroybeacon)
- [GetAvailableBeaconLocations](../wiki/SteamWorks.SteamParties#getavailablebeaconlocations)
- [GetBeaconByIndex](../wiki/SteamWorks.SteamParties#getbeaconbyindex)
- [GetBeaconDetails](../wiki/SteamWorks.SteamParties#getbeacondetails)
- [GetBeaconLocationData](../wiki/SteamWorks.SteamParties#getbeaconlocationdata)
- [GetNumActiveBeacons](../wiki/SteamWorks.SteamParties#getnumactivebeacons)
- [GetNumAvailableBeaconLocations](../wiki/SteamWorks.SteamParties#getnumavailablebeaconlocations)
- [JoinParty](../wiki/SteamWorks.SteamParties#joinparty)
- [OnReservationCompleted](../wiki/SteamWorks.SteamParties#onreservationcompleted)

## Properties

### CancelReservation

• **CancelReservation**: (`ulBeacon`: `bigint`, `steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `undefined`

#### Type declaration

▸ (`ulBeacon`, `steamIDUser`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `bigint` |
| `steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2377](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2377)

___

### ChangeNumOpenSlots

• **ChangeNumOpenSlots**: (`ulBeacon`: `bigint`, `unOpenSlots`: `number`) => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (`ulBeacon`, `unOpenSlots`): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `bigint` |
| `unOpenSlots` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2378](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2378)

___

### CreateBeacon

• **CreateBeacon**: (`unOpenSlots`: `number`, `pBeaconLocation`: `SteamPartyBeaconLocation_t`, `pchConnectString`: `string`, `pchMetadata`: `string`) => `Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `bigint`  }\>

#### Type declaration

▸ (`unOpenSlots`, `pBeaconLocation`, `pchConnectString`, `pchMetadata`): `Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unOpenSlots` | `number` |
| `pBeaconLocation` | `SteamPartyBeaconLocation_t` |
| `pchConnectString` | `string` |
| `pchMetadata` | `string` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `bigint`  }\>

#### Defined in

[index.d.ts:2375](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2375)

___

### DestroyBeacon

• **DestroyBeacon**: (`ulBeacon`: `bigint`) => `boolean`

#### Type declaration

▸ (`ulBeacon`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2379](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2379)

___

### GetAvailableBeaconLocations

• **GetAvailableBeaconLocations**: (`pLocationList`: `SteamPartyBeaconLocation_t`, `uMaxNumLocations`: `number`) => `boolean`

#### Type declaration

▸ (`pLocationList`, `uMaxNumLocations`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pLocationList` | `SteamPartyBeaconLocation_t` |
| `uMaxNumLocations` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2374](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2374)

___

### GetBeaconByIndex

• **GetBeaconByIndex**: (`unIndex`: `number`) => `bigint`

#### Type declaration

▸ (`unIndex`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unIndex` | `number` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2370](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2370)

___

### GetBeaconDetails

• **GetBeaconDetails**: (`ulBeaconID`: `bigint`, `pSteamIDBeaconOwner`: `unknown`, `pLocation`: `SteamPartyBeaconLocation_t`, `pchMetadata`: `string`, `cchMetadata`: `number`) => `boolean`

#### Type declaration

▸ (`ulBeaconID`, `pSteamIDBeaconOwner`, `pLocation`, `pchMetadata`, `cchMetadata`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeaconID` | `bigint` |
| `pSteamIDBeaconOwner` | `unknown` |
| `pLocation` | `SteamPartyBeaconLocation_t` |
| `pchMetadata` | `string` |
| `cchMetadata` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2371](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2371)

___

### GetBeaconLocationData

• **GetBeaconLocationData**: (`BeaconLocation`: `SteamPartyBeaconLocation_t`, `eData`: `ESteamPartyBeaconLocationData`, `pchDataStringOut`: `string`, `cchDataStringOut`: `number`) => `boolean`

#### Type declaration

▸ (`BeaconLocation`, `eData`, `pchDataStringOut`, `cchDataStringOut`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `BeaconLocation` | `SteamPartyBeaconLocation_t` |
| `eData` | `ESteamPartyBeaconLocationData` |
| `pchDataStringOut` | `string` |
| `cchDataStringOut` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2380](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2380)

___

### GetNumActiveBeacons

• **GetNumActiveBeacons**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2369](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2369)

___

### GetNumAvailableBeaconLocations

• **GetNumAvailableBeaconLocations**: (`puNumLocations`: `number`) => `boolean`

#### Type declaration

▸ (`puNumLocations`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `puNumLocations` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2373](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2373)

___

### JoinParty

• **JoinParty**: (`ulBeaconID`: `bigint`) => `Promise`<{ `m_SteamIDBeaconOwner`: [`CSteamID`](../wiki/SteamWorks.CSteamID) ; `m_eResult`: `EResult` ; `m_rgchConnectString`: `string` ; `m_ulBeaconID`: `bigint`  }\>

#### Type declaration

▸ (`ulBeaconID`): `Promise`<{ `m_SteamIDBeaconOwner`: [`CSteamID`](../wiki/SteamWorks.CSteamID) ; `m_eResult`: `EResult` ; `m_rgchConnectString`: `string` ; `m_ulBeaconID`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeaconID` | `bigint` |

##### Returns

`Promise`<{ `m_SteamIDBeaconOwner`: [`CSteamID`](../wiki/SteamWorks.CSteamID) ; `m_eResult`: `EResult` ; `m_rgchConnectString`: `string` ; `m_ulBeaconID`: `bigint`  }\>

#### Defined in

[index.d.ts:2372](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2372)

___

### OnReservationCompleted

• **OnReservationCompleted**: (`ulBeacon`: `bigint`, `steamIDUser`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `undefined`

#### Type declaration

▸ (`ulBeacon`, `steamIDUser`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `bigint` |
| `steamIDUser` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2376](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2376)
