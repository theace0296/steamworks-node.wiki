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

[index.d.ts:2752](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2752)

___

### BSendRemotePlayTogetherInvite

• **BSendRemotePlayTogetherInvite**: (`steamIDFriend`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDFriend`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDFriend` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2753](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2753)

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

[index.d.ts:2751](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2751)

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

[index.d.ts:2750](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2750)

___

### GetSessionCount

• **GetSessionCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2747](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2747)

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

[index.d.ts:2748](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2748)

___

### GetSessionSteamID

• **GetSessionSteamID**: (`unSessionID`: `number`) => `unknown`

#### Type declaration

▸ (`unSessionID`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unSessionID` | `number` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2749](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2749)
