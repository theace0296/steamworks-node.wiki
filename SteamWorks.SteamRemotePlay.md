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

[index.d.ts:2783](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2783)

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

[index.d.ts:2784](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2784)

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

[index.d.ts:2782](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2782)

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

[index.d.ts:2781](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2781)

___

### GetSessionCount

• **GetSessionCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2778](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2778)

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

[index.d.ts:2779](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2779)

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

[index.d.ts:2780](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2780)
