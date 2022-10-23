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

• **CancelReservation**: (`ulBeacon`: `number`, `steamIDUser`: `unknown`) => `undefined`

#### Type declaration

▸ (`ulBeacon`, `steamIDUser`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `number` |
| `steamIDUser` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2353](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2353)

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

[index.d.ts:2354](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2354)

___

### CreateBeacon

• **CreateBeacon**: (`unOpenSlots`: `number`, `pBeaconLocation`: `SteamPartyBeaconLocation_t`, `pchConnectString`: `string`, `pchMetadata`: `string`) => `Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `number`  }\>

#### Type declaration

▸ (`unOpenSlots`, `pBeaconLocation`, `pchConnectString`, `pchMetadata`): `Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unOpenSlots` | `number` |
| `pBeaconLocation` | `SteamPartyBeaconLocation_t` |
| `pchConnectString` | `string` |
| `pchMetadata` | `string` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_ulBeaconID`: `number`  }\>

#### Defined in

[index.d.ts:2351](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2351)

___

### DestroyBeacon

• **DestroyBeacon**: (`ulBeacon`: `number`) => `boolean`

#### Type declaration

▸ (`ulBeacon`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2355](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2355)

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

[index.d.ts:2350](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2350)

___

### GetBeaconByIndex

• **GetBeaconByIndex**: (`unIndex`: `number`) => `number`

#### Type declaration

▸ (`unIndex`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unIndex` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2346](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2346)

___

### GetBeaconDetails

• **GetBeaconDetails**: (`ulBeaconID`: `number`, `pSteamIDBeaconOwner`: `unknown`, `pLocation`: `SteamPartyBeaconLocation_t`, `pchMetadata`: `string`, `cchMetadata`: `number`) => `boolean`

#### Type declaration

▸ (`ulBeaconID`, `pSteamIDBeaconOwner`, `pLocation`, `pchMetadata`, `cchMetadata`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeaconID` | `number` |
| `pSteamIDBeaconOwner` | `unknown` |
| `pLocation` | `SteamPartyBeaconLocation_t` |
| `pchMetadata` | `string` |
| `cchMetadata` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2347](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2347)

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

[index.d.ts:2356](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2356)

___

### GetNumActiveBeacons

• **GetNumActiveBeacons**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2345](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2345)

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

[index.d.ts:2349](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2349)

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

[index.d.ts:2348](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2348)

___

### OnReservationCompleted

• **OnReservationCompleted**: (`ulBeacon`: `number`, `steamIDUser`: `unknown`) => `undefined`

#### Type declaration

▸ (`ulBeacon`, `steamIDUser`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulBeacon` | `number` |
| `steamIDUser` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2352](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2352)
