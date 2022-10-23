# Interface: BigInt

[SteamWorksNamespace](../wiki/SteamWorks).BigInt

## Table of contents

### Properties

- [[toStringTag]](../wiki/SteamWorks.BigInt#%5Btostringtag%5D)

### Methods

- [toLocaleString](../wiki/SteamWorks.BigInt#tolocalestring)
- [toString](../wiki/SteamWorks.BigInt#tostring)
- [valueOf](../wiki/SteamWorks.BigInt#valueof)

## Properties

### [toStringTag]

• `Readonly` **[toStringTag]**: ``"BigInt"``

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:120

## Methods

### toLocaleString

▸ **toLocaleString**(`locales?`, `options?`): `string`

Returns a string representation appropriate to the host environment's current locale.

#### Parameters

| Name | Type |
| :------ | :------ |
| `locales?` | `string` |
| `options?` | [`BigIntToLocaleStringOptions`](../wiki/SteamWorks.BigIntToLocaleStringOptions) |

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:115

___

### toString

▸ **toString**(`radix?`): `string`

Returns a string representation of an object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `radix?` | `number` | Specifies a radix for converting numeric values to strings. |

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:112

___

### valueOf

▸ **valueOf**(): `bigint`

Returns the primitive value of the specified object.

#### Returns

`bigint`

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:118
