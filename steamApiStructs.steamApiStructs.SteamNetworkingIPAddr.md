# Interface: SteamNetworkingIPAddr

[steamApiStructs](../wiki/steamApiStructs).[steamApiStructs](../wiki/steamApiStructs.steamApiStructs).SteamNetworkingIPAddr

## Table of contents

### Properties

- [Clear](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#clear-1)
- [GetFakeIPType](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#getfakeiptype-1)
- [GetIPv4](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#getipv4-1)
- [IsFakeIP](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#isfakeip-1)
- [IsIPv4](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#isipv4-1)
- [IsIPv6AllZeros](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#isipv6allzeros-1)
- [IsLocalHost](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#islocalhost-1)
- [ParseString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#parsestring-1)
- [SetIPv4](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#setipv4-1)
- [SetIPv6](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#setipv6-1)
- [SetIPv6LocalHost](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#setipv6localhost-1)
- [ToString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#tostring-1)
- [k\_cchMaxString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#k_cchmaxstring-1)
- [m\_ipv6](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#m_ipv6-1)
- [m\_port](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIPAddr#m_port-1)

## Properties

### Clear

• **Clear**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:165](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L165)

___

### GetFakeIPType

• **GetFakeIPType**: () => `ESteamNetworkingFakeIPType`

#### Type declaration

▸ (): `ESteamNetworkingFakeIPType`

##### Returns

`ESteamNetworkingFakeIPType`

#### Defined in

[steamApiStructs.d.ts:175](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L175)

___

### GetIPv4

• **GetIPv4**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[steamApiStructs.d.ts:170](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L170)

___

### IsFakeIP

• **IsFakeIP**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:176](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L176)

___

### IsIPv4

• **IsIPv4**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:169](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L169)

___

### IsIPv6AllZeros

• **IsIPv6AllZeros**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:166](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L166)

___

### IsLocalHost

• **IsLocalHost**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:172](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L172)

___

### ParseString

• **ParseString**: (`pszStr`: `unknown`) => `boolean`

#### Type declaration

▸ (`pszStr`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszStr` | `unknown` |

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:174](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L174)

___

### SetIPv4

• **SetIPv4**: (`nIP`: `number`, `nPort`: `number`) => `undefined`

#### Type declaration

▸ (`nIP`, `nPort`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nIP` | `number` |
| `nPort` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:168](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L168)

___

### SetIPv6

• **SetIPv6**: (`ipv6`: `number`, `nPort`: `number`) => `undefined`

#### Type declaration

▸ (`ipv6`, `nPort`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ipv6` | `number` |
| `nPort` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:167](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L167)

___

### SetIPv6LocalHost

• **SetIPv6LocalHost**: (`nPort`: `number`) => `undefined`

#### Type declaration

▸ (`nPort`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPort` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:171](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L171)

___

### ToString

• **ToString**: (`buf`: `string`, `cbBuf`: `number`, `bWithPort`: `boolean`) => `undefined`

#### Type declaration

▸ (`buf`, `cbBuf`, `bWithPort`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `buf` | `string` |
| `cbBuf` | `number` |
| `bWithPort` | `boolean` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:173](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L173)

___

### k\_cchMaxString

• **k\_cchMaxString**: `number`

#### Defined in

[steamApiStructs.d.ts:162](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L162)

___

### m\_ipv6

• **m\_ipv6**: `number`

#### Defined in

[steamApiStructs.d.ts:163](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L163)

___

### m\_port

• **m\_port**: `number`

#### Defined in

[steamApiStructs.d.ts:164](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L164)
