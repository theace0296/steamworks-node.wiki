# Interface: SteamRemotePlay

[SteamWorksNamespace](../wiki/SteamWorks).SteamRemotePlay

## Table of contents

### Properties

- [BGetSessionClientResolution](../wiki/SteamWorks.SteamRemotePlay#bgetsessionclientresolution)
- [BSendRemotePlayTogetherInvite](../wiki/SteamWorks.SteamRemotePlay#bsendremoteplaytogetherinvite)
- [GetSessionClientFormFactor](../wiki/SteamWorks.SteamRemotePlay#getsessionclientformfactor)
- [GetSessionClientName](../wiki/SteamWorks.SteamRemotePlay#getsessionclientname)
- [GetSessionCount](../wiki/SteamWorks.SteamRemotePlay#getsessioncount)
- [GetSessionID](../wiki/SteamWorks.SteamRemotePlay#getsessionid)
- [GetSessionSteamID](../wiki/SteamWorks.SteamRemotePlay#getsessionsteamid)

## Properties

### BGetSessionClientResolution

• **BGetSessionClientResolution**: (`unSessionID`: `number`, `pnResolutionX`: `number`, `pnResolutionY`: `number`) => `boolean`

#### Type declaration

▸ (`unSessionID`, `pnResolutionX`, `pnResolutionY`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unSessionID` | `number` |
| `pnResolutionX` | `number` |
| `pnResolutionY` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2898](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2898)

___

### BSendRemotePlayTogetherInvite

• **BSendRemotePlayTogetherInvite**: (`steamIDFriend`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `boolean`

#### Type declaration

▸ (`steamIDFriend`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDFriend` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2899](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2899)

___

### GetSessionClientFormFactor

• **GetSessionClientFormFactor**: (`unSessionID`: `number`) => `ESteamDeviceFormFactor`

#### Type declaration

▸ (`unSessionID`): `ESteamDeviceFormFactor`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unSessionID` | `number` |

##### Returns

`ESteamDeviceFormFactor`

#### Defined in

[index.d.ts:2897](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2897)

___

### GetSessionClientName

• **GetSessionClientName**: (`unSessionID`: `number`) => `string`

#### Type declaration

▸ (`unSessionID`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unSessionID` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2896](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2896)

___

### GetSessionCount

• **GetSessionCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2893](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2893)

___

### GetSessionID

• **GetSessionID**: (`iSessionIndex`: `number`) => `number`

#### Type declaration

▸ (`iSessionIndex`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iSessionIndex` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2894](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2894)

___

### GetSessionSteamID

• **GetSessionSteamID**: (`unSessionID`: `number`) => [`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Type declaration

▸ (`unSessionID`): [`CSteamID`](../wiki/SteamWorks.CSteamID)

##### Parameters

| Name | Type |
| :------ | :------ |
| `unSessionID` | `number` |

##### Returns

[`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Defined in

[index.d.ts:2895](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2895)
