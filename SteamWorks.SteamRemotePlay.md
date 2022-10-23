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

[index.d.ts:2874](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2874)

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

[index.d.ts:2875](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2875)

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

[index.d.ts:2873](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2873)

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

[index.d.ts:2872](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2872)

___

### GetSessionCount

• **GetSessionCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2869](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2869)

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

[index.d.ts:2870](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2870)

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

[index.d.ts:2871](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2871)
