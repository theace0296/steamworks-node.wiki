# Interface: BigIntToLocaleStringOptions

[SteamWorksNamespace](../wiki/SteamWorks).BigIntToLocaleStringOptions

## Table of contents

### Properties

- [compactDisplay](../wiki/SteamWorks.BigIntToLocaleStringOptions#compactdisplay)
- [currency](../wiki/SteamWorks.BigIntToLocaleStringOptions#currency)
- [currencyDisplay](../wiki/SteamWorks.BigIntToLocaleStringOptions#currencydisplay)
- [localeMatcher](../wiki/SteamWorks.BigIntToLocaleStringOptions#localematcher)
- [maximumFractionDigits](../wiki/SteamWorks.BigIntToLocaleStringOptions#maximumfractiondigits)
- [maximumSignificantDigits](../wiki/SteamWorks.BigIntToLocaleStringOptions#maximumsignificantdigits)
- [minimumFractionDigits](../wiki/SteamWorks.BigIntToLocaleStringOptions#minimumfractiondigits)
- [minimumIntegerDigits](../wiki/SteamWorks.BigIntToLocaleStringOptions#minimumintegerdigits)
- [minimumSignificantDigits](../wiki/SteamWorks.BigIntToLocaleStringOptions#minimumsignificantdigits)
- [notation](../wiki/SteamWorks.BigIntToLocaleStringOptions#notation)
- [numberingSystem](../wiki/SteamWorks.BigIntToLocaleStringOptions#numberingsystem)
- [style](../wiki/SteamWorks.BigIntToLocaleStringOptions#style)
- [unit](../wiki/SteamWorks.BigIntToLocaleStringOptions#unit)
- [unitDisplay](../wiki/SteamWorks.BigIntToLocaleStringOptions#unitdisplay)
- [useGrouping](../wiki/SteamWorks.BigIntToLocaleStringOptions#usegrouping)

## Properties

### compactDisplay

• `Optional` **compactDisplay**: `string`

used only when notation is "compact"

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:104

___

### currency

• `Optional` **currency**: `string`

The currency to use in currency formatting. Possible values are the ISO 4217 currency codes, such as "USD" for the US dollar, "EUR" for the euro, or "CNY" for the Chinese RMB — see the Current currency & funds code list. There is no default value; if the style is "currency", the currency property must be provided. It is only used when [[Style]] has the value "currency".

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:45

___

### currencyDisplay

• `Optional` **currencyDisplay**: `string`

How to display the currency in currency formatting. It is only used when [[Style]] has the value "currency". The default is "symbol".

"symbol" to use a localized currency symbol such as €,

"code" to use the ISO currency code,

"name" to use a localized currency name such as "dollar"

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:56

___

### localeMatcher

• `Optional` **localeMatcher**: `string`

The locale matching algorithm to use.The default is "best fit". For information about this option, see the [Intl page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl#Locale_negotiation).

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:25

___

### maximumFractionDigits

• `Optional` **maximumFractionDigits**: ``0`` \| ``1`` \| ``2`` \| ``3`` \| ``5`` \| ``6`` \| ``7`` \| ``8`` \| ``9`` \| ``10`` \| ``11`` \| ``12`` \| ``13`` \| ``14`` \| ``15`` \| ``16`` \| ``17`` \| ``18`` \| ``19`` \| ``20`` \| ``4``

The maximum number of fraction digits to use. Possible values are from 0 to 20; the default for plain number formatting is the larger of minimumFractionDigits and 3; the default for currency formatting is the larger of minimumFractionDigits and the number of minor unit digits provided by the [ISO 4217 currency codes list](http://www.currency-iso.org/en/home/tables/table-a1.html) (2 if the list doesn't provide that information); the default for percent formatting is the larger of minimumFractionDigits and 0.

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:76

___

### maximumSignificantDigits

• `Optional` **maximumSignificantDigits**: ``1`` \| ``2`` \| ``3`` \| ``5`` \| ``6`` \| ``7`` \| ``8`` \| ``9`` \| ``10`` \| ``11`` \| ``12`` \| ``13`` \| ``14`` \| ``15`` \| ``16`` \| ``17`` \| ``18`` \| ``19`` \| ``20`` \| ``21`` \| ``4``

The maximum number of significant digits to use. Possible values are from 1 to 21; the default is 21.

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:86

___

### minimumFractionDigits

• `Optional` **minimumFractionDigits**: ``0`` \| ``1`` \| ``2`` \| ``3`` \| ``5`` \| ``6`` \| ``7`` \| ``8`` \| ``9`` \| ``10`` \| ``11`` \| ``12`` \| ``13`` \| ``14`` \| ``15`` \| ``16`` \| ``17`` \| ``18`` \| ``19`` \| ``20`` \| ``4``

The minimum number of fraction digits to use. Possible values are from 0 to 20; the default for plain number and percent formatting is 0; the default for currency formatting is the number of minor unit digits provided by the [ISO 4217 currency codes list](http://www.currency-iso.org/en/home/tables/table-a1.html) (2 if the list doesn't provide that information).

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:71

___

### minimumIntegerDigits

• `Optional` **minimumIntegerDigits**: ``1`` \| ``2`` \| ``3`` \| ``5`` \| ``6`` \| ``7`` \| ``8`` \| ``9`` \| ``10`` \| ``11`` \| ``12`` \| ``13`` \| ``14`` \| ``15`` \| ``16`` \| ``17`` \| ``18`` \| ``19`` \| ``20`` \| ``21`` \| ``4``

The minimum number of integer digits to use. Possible values are from 1 to 21; the default is 1.

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:66

___

### minimumSignificantDigits

• `Optional` **minimumSignificantDigits**: ``1`` \| ``2`` \| ``3`` \| ``5`` \| ``6`` \| ``7`` \| ``8`` \| ``9`` \| ``10`` \| ``11`` \| ``12`` \| ``13`` \| ``14`` \| ``15`` \| ``16`` \| ``17`` \| ``18`` \| ``19`` \| ``20`` \| ``21`` \| ``4``

The minimum number of significant digits to use. Possible values are from 1 to 21; the default is 1.

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:81

___

### notation

• `Optional` **notation**: `string`

The formatting that should be displayed for the number, the defaults is "standard"

    "standard" plain number formatting

    "scientific" return the order-of-magnitude for formatted number.

    "engineering" return the exponent of ten when divisible by three

    "compact" string representing exponent, defaults is using the "short" form

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:99

___

### numberingSystem

• `Optional` **numberingSystem**: `string`

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:31

___

### style

• `Optional` **style**: `string`

The formatting style to use , the default is "decimal".

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:29

___

### unit

• `Optional` **unit**: `string`

The unit to use in unit formatting, Possible values are core unit identifiers, defined in UTS #35, Part 2, Section 6. A subset of units from the full list was selected for use in ECMAScript. Pairs of simple units can be concatenated with "-per-" to make a compound unit. There is no default value; if the style is "unit", the unit property must be provided.

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:35

___

### unitDisplay

• `Optional` **unitDisplay**: `string`

The unit formatting style to use in unit formatting, the defaults is "short".

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:40

___

### useGrouping

• `Optional` **useGrouping**: `boolean`

Whether to use grouping separators, such as thousands separators or thousand/lakh/crore separators. The default is true.

#### Defined in

node_modules/typescript/lib/lib.es2020.bigint.d.ts:61
