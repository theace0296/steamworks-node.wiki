# Interface: SteamNetworkingIdentity

[steamApiStructs](../wiki/steamApiStructs).[steamApiStructs](../wiki/steamApiStructs.steamApiStructs).SteamNetworkingIdentity

## Table of contents

### Properties

- [Clear](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#clear)
- [GetFakeIPType](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getfakeiptype)
- [GetGenericBytes](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getgenericbytes)
- [GetGenericString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getgenericstring)
- [GetIPAddr](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getipaddr)
- [GetIPv4](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getipv4)
- [GetPSNID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getpsnid)
- [GetStadiaID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getstadiaid)
- [GetSteamID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getsteamid)
- [GetSteamID64](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getsteamid64)
- [GetXboxPairwiseID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#getxboxpairwiseid)
- [IsFakeIP](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#isfakeip)
- [IsInvalid](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#isinvalid)
- [IsLocalHost](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#islocalhost)
- [ParseString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#parsestring)
- [SetGenericBytes](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setgenericbytes)
- [SetGenericString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setgenericstring)
- [SetIPAddr](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setipaddr)
- [SetIPv4Addr](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setipv4addr)
- [SetLocalHost](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setlocalhost)
- [SetPSNID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setpsnid)
- [SetStadiaID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setstadiaid)
- [SetSteamID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setsteamid)
- [SetSteamID64](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setsteamid64)
- [SetXboxPairwiseID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#setxboxpairwiseid)
- [ToString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#tostring)
- [k\_cbMaxGenericBytes](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#k_cbmaxgenericbytes)
- [k\_cchMaxGenericString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#k_cchmaxgenericstring)
- [k\_cchMaxString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#k_cchmaxstring)
- [k\_cchMaxXboxPairwiseID](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#k_cchmaxxboxpairwiseid)
- [m\_cbSize](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#m_cbsize)
- [m\_eType](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#m_etype)
- [m\_szUnknownRawString](../wiki/steamApiStructs.steamApiStructs.SteamNetworkingIdentity#m_szunknownrawstring)

## Properties

### Clear

• **Clear**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:187](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L187)

___

### GetFakeIPType

• **GetFakeIPType**: () => `ESteamNetworkingFakeIPType`

#### Type declaration

▸ (): `ESteamNetworkingFakeIPType`

##### Returns

`ESteamNetworkingFakeIPType`

#### Defined in

[steamApiStructs.d.ts:203](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L203)

___

### GetGenericBytes

• **GetGenericBytes**: (`cbLen`: `unknown`) => `unknown`

#### Type declaration

▸ (`cbLen`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `cbLen` | `unknown` |

##### Returns

`unknown`

#### Defined in

[steamApiStructs.d.ts:210](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L210)

___

### GetGenericString

• **GetGenericString**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[steamApiStructs.d.ts:208](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L208)

___

### GetIPAddr

• **GetIPAddr**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[steamApiStructs.d.ts:200](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L200)

___

### GetIPv4

• **GetIPv4**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[steamApiStructs.d.ts:202](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L202)

___

### GetPSNID

• **GetPSNID**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[steamApiStructs.d.ts:196](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L196)

___

### GetStadiaID

• **GetStadiaID**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[steamApiStructs.d.ts:198](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L198)

___

### GetSteamID

• **GetSteamID**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[steamApiStructs.d.ts:190](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L190)

___

### GetSteamID64

• **GetSteamID64**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[steamApiStructs.d.ts:192](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L192)

___

### GetXboxPairwiseID

• **GetXboxPairwiseID**: () => `string`

#### Type declaration

▸ (): `string`

##### Returns

`string`

#### Defined in

[steamApiStructs.d.ts:194](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L194)

___

### IsFakeIP

• **IsFakeIP**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:204](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L204)

___

### IsInvalid

• **IsInvalid**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:188](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L188)

___

### IsLocalHost

• **IsLocalHost**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:206](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L206)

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

[steamApiStructs.d.ts:212](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L212)

___

### SetGenericBytes

• **SetGenericBytes**: (`data`: `unknown`, `cbLen`: `number`) => `boolean`

#### Type declaration

▸ (`data`, `cbLen`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `unknown` |
| `cbLen` | `number` |

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:209](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L209)

___

### SetGenericString

• **SetGenericString**: (`pszString`: `unknown`) => `boolean`

#### Type declaration

▸ (`pszString`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszString` | `unknown` |

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:207](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L207)

___

### SetIPAddr

• **SetIPAddr**: (`addr`: `unknown`) => `undefined`

#### Type declaration

▸ (`addr`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `addr` | `unknown` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:199](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L199)

___

### SetIPv4Addr

• **SetIPv4Addr**: (`nIPv4`: `number`, `nPort`: `number`) => `undefined`

#### Type declaration

▸ (`nIPv4`, `nPort`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nIPv4` | `number` |
| `nPort` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:201](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L201)

___

### SetLocalHost

• **SetLocalHost**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:205](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L205)

___

### SetPSNID

• **SetPSNID**: (`id`: `number`) => `undefined`

#### Type declaration

▸ (`id`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:195](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L195)

___

### SetStadiaID

• **SetStadiaID**: (`id`: `number`) => `undefined`

#### Type declaration

▸ (`id`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:197](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L197)

___

### SetSteamID

• **SetSteamID**: (`steamID`: `unknown`) => `undefined`

#### Type declaration

▸ (`steamID`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | `unknown` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:189](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L189)

___

### SetSteamID64

• **SetSteamID64**: (`steamID`: `number`) => `undefined`

#### Type declaration

▸ (`steamID`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:191](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L191)

___

### SetXboxPairwiseID

• **SetXboxPairwiseID**: (`pszString`: `unknown`) => `boolean`

#### Type declaration

▸ (`pszString`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszString` | `unknown` |

##### Returns

`boolean`

#### Defined in

[steamApiStructs.d.ts:193](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L193)

___

### ToString

• **ToString**: (`buf`: `string`, `cbBuf`: `number`) => `undefined`

#### Type declaration

▸ (`buf`, `cbBuf`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `buf` | `string` |
| `cbBuf` | `number` |

##### Returns

`undefined`

#### Defined in

[steamApiStructs.d.ts:211](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L211)

___

### k\_cbMaxGenericBytes

• **k\_cbMaxGenericBytes**: `number`

#### Defined in

[steamApiStructs.d.ts:183](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L183)

___

### k\_cchMaxGenericString

• **k\_cchMaxGenericString**: `number`

#### Defined in

[steamApiStructs.d.ts:181](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L181)

___

### k\_cchMaxString

• **k\_cchMaxString**: `number`

#### Defined in

[steamApiStructs.d.ts:180](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L180)

___

### k\_cchMaxXboxPairwiseID

• **k\_cchMaxXboxPairwiseID**: `number`

#### Defined in

[steamApiStructs.d.ts:182](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L182)

___

### m\_cbSize

• **m\_cbSize**: `number`

#### Defined in

[steamApiStructs.d.ts:185](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L185)

___

### m\_eType

• **m\_eType**: `ESteamNetworkingIdentityType`

#### Defined in

[steamApiStructs.d.ts:184](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L184)

___

### m\_szUnknownRawString

• **m\_szUnknownRawString**: `string`

#### Defined in

[steamApiStructs.d.ts:186](https://github.com/theace0296/steamworks-node/blob/1cb8b90/steamApiStructs.d.ts#L186)
