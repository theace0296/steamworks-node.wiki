# Interface: SteamInventory

[SteamWorksNamespace](../wiki/SteamWorks).SteamInventory

## Table of contents

### Properties

- [AddPromoItem](../wiki/SteamWorks.SteamInventory#addpromoitem)
- [AddPromoItems](../wiki/SteamWorks.SteamInventory#addpromoitems)
- [CheckResultSteamID](../wiki/SteamWorks.SteamInventory#checkresultsteamid)
- [ConsumeItem](../wiki/SteamWorks.SteamInventory#consumeitem)
- [DeserializeResult](../wiki/SteamWorks.SteamInventory#deserializeresult)
- [DestroyResult](../wiki/SteamWorks.SteamInventory#destroyresult)
- [ExchangeItems](../wiki/SteamWorks.SteamInventory#exchangeitems)
- [GenerateItems](../wiki/SteamWorks.SteamInventory#generateitems)
- [GetAllItems](../wiki/SteamWorks.SteamInventory#getallitems)
- [GetEligiblePromoItemDefinitionIDs](../wiki/SteamWorks.SteamInventory#geteligiblepromoitemdefinitionids)
- [GetItemDefinitionIDs](../wiki/SteamWorks.SteamInventory#getitemdefinitionids)
- [GetItemDefinitionProperty](../wiki/SteamWorks.SteamInventory#getitemdefinitionproperty)
- [GetItemPrice](../wiki/SteamWorks.SteamInventory#getitemprice)
- [GetItemsByID](../wiki/SteamWorks.SteamInventory#getitemsbyid)
- [GetItemsWithPrices](../wiki/SteamWorks.SteamInventory#getitemswithprices)
- [GetNumItemsWithPrices](../wiki/SteamWorks.SteamInventory#getnumitemswithprices)
- [GetResultItemProperty](../wiki/SteamWorks.SteamInventory#getresultitemproperty)
- [GetResultItems](../wiki/SteamWorks.SteamInventory#getresultitems)
- [GetResultStatus](../wiki/SteamWorks.SteamInventory#getresultstatus)
- [GetResultTimestamp](../wiki/SteamWorks.SteamInventory#getresulttimestamp)
- [GrantPromoItems](../wiki/SteamWorks.SteamInventory#grantpromoitems)
- [InspectItem](../wiki/SteamWorks.SteamInventory#inspectitem)
- [LoadItemDefinitions](../wiki/SteamWorks.SteamInventory#loaditemdefinitions)
- [RemoveProperty](../wiki/SteamWorks.SteamInventory#removeproperty)
- [RequestEligiblePromoItemDefinitionsIDs](../wiki/SteamWorks.SteamInventory#requesteligiblepromoitemdefinitionsids)
- [RequestPrices](../wiki/SteamWorks.SteamInventory#requestprices)
- [SendItemDropHeartbeat](../wiki/SteamWorks.SteamInventory#senditemdropheartbeat)
- [SerializeResult](../wiki/SteamWorks.SteamInventory#serializeresult)
- [SetProperty](../wiki/SteamWorks.SteamInventory#setproperty)
- [StartPurchase](../wiki/SteamWorks.SteamInventory#startpurchase)
- [StartUpdateProperties](../wiki/SteamWorks.SteamInventory#startupdateproperties)
- [SubmitUpdateProperties](../wiki/SteamWorks.SteamInventory#submitupdateproperties)
- [TradeItems](../wiki/SteamWorks.SteamInventory#tradeitems)
- [TransferItemQuantity](../wiki/SteamWorks.SteamInventory#transferitemquantity)
- [TriggerItemDrop](../wiki/SteamWorks.SteamInventory#triggeritemdrop)

## Properties

### AddPromoItem

• **AddPromoItem**: (`pResultHandle`: `unknown`, `itemDef`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `itemDef`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `itemDef` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2804](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2804)

___

### AddPromoItems

• **AddPromoItems**: (`pResultHandle`: `unknown`, `pArrayItemDefs`: `unknown`, `unArrayLength`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `pArrayItemDefs`, `unArrayLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `pArrayItemDefs` | `unknown` |
| `unArrayLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2805](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2805)

___

### CheckResultSteamID

• **CheckResultSteamID**: (`resultHandle`: `number`, `steamIDExpected`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `boolean`

#### Type declaration

▸ (`resultHandle`, `steamIDExpected`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |
| `steamIDExpected` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2796](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2796)

___

### ConsumeItem

• **ConsumeItem**: (`pResultHandle`: `unknown`, `itemConsume`: `bigint`, `unQuantity`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `itemConsume`, `unQuantity`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `itemConsume` | `bigint` |
| `unQuantity` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2806](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2806)

___

### DeserializeResult

• **DeserializeResult**: (`pOutResultHandle`: `unknown`, `pBuffer`: `unknown`, `unBufferSize`: `number`, `bRESERVED_MUST_BE_FALSE`: `boolean`) => `boolean`

#### Type declaration

▸ (`pOutResultHandle`, `pBuffer`, `unBufferSize`, `bRESERVED_MUST_BE_FALSE`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pOutResultHandle` | `unknown` |
| `pBuffer` | `unknown` |
| `unBufferSize` | `number` |
| `bRESERVED_MUST_BE_FALSE` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2801](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2801)

___

### DestroyResult

• **DestroyResult**: (`resultHandle`: `number`) => `undefined`

#### Type declaration

▸ (`resultHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2797](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2797)

___

### ExchangeItems

• **ExchangeItems**: (`pResultHandle`: `unknown`, `pArrayGenerate`: `unknown`, `punArrayGenerateQuantity`: `number`, `unArrayGenerateLength`: `number`, `pArrayDestroy`: `unknown`, `punArrayDestroyQuantity`: `number`, `unArrayDestroyLength`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `pArrayGenerate`, `punArrayGenerateQuantity`, `unArrayGenerateLength`, `pArrayDestroy`, `punArrayDestroyQuantity`, `unArrayDestroyLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `pArrayGenerate` | `unknown` |
| `punArrayGenerateQuantity` | `number` |
| `unArrayGenerateLength` | `number` |
| `pArrayDestroy` | `unknown` |
| `punArrayDestroyQuantity` | `number` |
| `unArrayDestroyLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2807](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2807)

___

### GenerateItems

• **GenerateItems**: (`pResultHandle`: `unknown`, `pArrayItemDefs`: `unknown`, `punArrayQuantity`: `number`, `unArrayLength`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `pArrayItemDefs`, `punArrayQuantity`, `unArrayLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `pArrayItemDefs` | `unknown` |
| `punArrayQuantity` | `number` |
| `unArrayLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2802](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2802)

___

### GetAllItems

• **GetAllItems**: (`pResultHandle`: `unknown`) => `boolean`

#### Type declaration

▸ (`pResultHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2798](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2798)

___

### GetEligiblePromoItemDefinitionIDs

• **GetEligiblePromoItemDefinitionIDs**: (`steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pItemDefIDs`: `unknown`, `punItemDefIDsArraySize`: `number`) => `boolean`

#### Type declaration

▸ (`steamID`, `pItemDefIDs`, `punItemDefIDsArraySize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pItemDefIDs` | `unknown` |
| `punItemDefIDsArraySize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2816](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2816)

___

### GetItemDefinitionIDs

• **GetItemDefinitionIDs**: (`pItemDefIDs`: `unknown`, `punItemDefIDsArraySize`: `number`) => `boolean`

#### Type declaration

▸ (`pItemDefIDs`, `punItemDefIDsArraySize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pItemDefIDs` | `unknown` |
| `punItemDefIDsArraySize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2813](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2813)

___

### GetItemDefinitionProperty

• **GetItemDefinitionProperty**: (`iDefinition`: `number`, `pchPropertyName`: `string`, `pchValueBuffer`: `string`, `punValueBufferSizeOut`: `number`) => `boolean`

#### Type declaration

▸ (`iDefinition`, `pchPropertyName`, `pchValueBuffer`, `punValueBufferSizeOut`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iDefinition` | `number` |
| `pchPropertyName` | `string` |
| `pchValueBuffer` | `string` |
| `punValueBufferSizeOut` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2814](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2814)

___

### GetItemPrice

• **GetItemPrice**: (`iDefinition`: `number`, `pCurrentPrice`: `bigint`, `pBasePrice`: `bigint`) => `boolean`

#### Type declaration

▸ (`iDefinition`, `pCurrentPrice`, `pBasePrice`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iDefinition` | `number` |
| `pCurrentPrice` | `bigint` |
| `pBasePrice` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2821](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2821)

___

### GetItemsByID

• **GetItemsByID**: (`pResultHandle`: `unknown`, `pInstanceIDs`: `unknown`, `unCountInstanceIDs`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `pInstanceIDs`, `unCountInstanceIDs`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `pInstanceIDs` | `unknown` |
| `unCountInstanceIDs` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2799](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2799)

___

### GetItemsWithPrices

• **GetItemsWithPrices**: (`pArrayItemDefs`: `unknown`, `pCurrentPrices`: `bigint`, `pBasePrices`: `bigint`, `unArrayLength`: `number`) => `boolean`

#### Type declaration

▸ (`pArrayItemDefs`, `pCurrentPrices`, `pBasePrices`, `unArrayLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pArrayItemDefs` | `unknown` |
| `pCurrentPrices` | `bigint` |
| `pBasePrices` | `bigint` |
| `unArrayLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2820](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2820)

___

### GetNumItemsWithPrices

• **GetNumItemsWithPrices**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2819](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2819)

___

### GetResultItemProperty

• **GetResultItemProperty**: (`resultHandle`: `number`, `unItemIndex`: `number`, `pchPropertyName`: `string`, `pchValueBuffer`: `string`, `punValueBufferSizeOut`: `number`) => `boolean`

#### Type declaration

▸ (`resultHandle`, `unItemIndex`, `pchPropertyName`, `pchValueBuffer`, `punValueBufferSizeOut`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |
| `unItemIndex` | `number` |
| `pchPropertyName` | `string` |
| `pchValueBuffer` | `string` |
| `punValueBufferSizeOut` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2794](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2794)

___

### GetResultItems

• **GetResultItems**: (`resultHandle`: `number`, `pOutItemsArray`: `SteamItemDetails_t`, `punOutItemsArraySize`: `number`) => `boolean`

#### Type declaration

▸ (`resultHandle`, `pOutItemsArray`, `punOutItemsArraySize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |
| `pOutItemsArray` | `SteamItemDetails_t` |
| `punOutItemsArraySize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2793](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2793)

___

### GetResultStatus

• **GetResultStatus**: (`resultHandle`: `number`) => `EResult`

#### Type declaration

▸ (`resultHandle`): `EResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |

##### Returns

`EResult`

#### Defined in

[index.d.ts:2792](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2792)

___

### GetResultTimestamp

• **GetResultTimestamp**: (`resultHandle`: `number`) => `number`

#### Type declaration

▸ (`resultHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2795](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2795)

___

### GrantPromoItems

• **GrantPromoItems**: (`pResultHandle`: `unknown`) => `boolean`

#### Type declaration

▸ (`pResultHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2803](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2803)

___

### InspectItem

• **InspectItem**: (`pResultHandle`: `unknown`, `pchItemToken`: `string`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `pchItemToken`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `pchItemToken` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2826](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2826)

___

### LoadItemDefinitions

• **LoadItemDefinitions**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2812](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2812)

___

### RemoveProperty

• **RemoveProperty**: (`handle`: `bigint`, `nItemID`: `bigint`, `pchPropertyName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `nItemID`, `pchPropertyName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `nItemID` | `bigint` |
| `pchPropertyName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2823](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2823)

___

### RequestEligiblePromoItemDefinitionsIDs

• **RequestEligiblePromoItemDefinitionsIDs**: (`steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `Promise`<{ `m_bCachedData`: `boolean` ; `m_numEligiblePromoItemDefs`: `number` ; `m_result`: `EResult` ; `m_steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID)  }\>

#### Type declaration

▸ (`steamID`): `Promise`<{ `m_bCachedData`: `boolean` ; `m_numEligiblePromoItemDefs`: `number` ; `m_result`: `EResult` ; `m_steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID)  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`Promise`<{ `m_bCachedData`: `boolean` ; `m_numEligiblePromoItemDefs`: `number` ; `m_result`: `EResult` ; `m_steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID)  }\>

#### Defined in

[index.d.ts:2815](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2815)

___

### RequestPrices

• **RequestPrices**: () => `Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

##### Returns

`Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

#### Defined in

[index.d.ts:2818](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2818)

___

### SendItemDropHeartbeat

• **SendItemDropHeartbeat**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2809](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2809)

___

### SerializeResult

• **SerializeResult**: (`resultHandle`: `number`, `pOutBuffer`: `unknown`, `punOutBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`resultHandle`, `pOutBuffer`, `punOutBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |
| `pOutBuffer` | `unknown` |
| `punOutBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2800](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2800)

___

### SetProperty

• **SetProperty**: (`handle`: `bigint`, `nItemID`: `bigint`, `pchPropertyName`: `string`, `pchPropertyValue`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `nItemID`, `pchPropertyName`, `pchPropertyValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `nItemID` | `bigint` |
| `pchPropertyName` | `string` |
| `pchPropertyValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2824](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2824)

___

### StartPurchase

• **StartPurchase**: (`pArrayItemDefs`: `unknown`, `punArrayQuantity`: `number`, `unArrayLength`: `number`) => `Promise`<{ `m_result`: `EResult` ; `m_ulOrderID`: `bigint` ; `m_ulTransID`: `bigint`  }\>

#### Type declaration

▸ (`pArrayItemDefs`, `punArrayQuantity`, `unArrayLength`): `Promise`<{ `m_result`: `EResult` ; `m_ulOrderID`: `bigint` ; `m_ulTransID`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pArrayItemDefs` | `unknown` |
| `punArrayQuantity` | `number` |
| `unArrayLength` | `number` |

##### Returns

`Promise`<{ `m_result`: `EResult` ; `m_ulOrderID`: `bigint` ; `m_ulTransID`: `bigint`  }\>

#### Defined in

[index.d.ts:2817](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2817)

___

### StartUpdateProperties

• **StartUpdateProperties**: () => `bigint`

#### Type declaration

▸ (): `bigint`

##### Returns

`bigint`

#### Defined in

[index.d.ts:2822](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2822)

___

### SubmitUpdateProperties

• **SubmitUpdateProperties**: (`handle`: `bigint`, `pResultHandle`: `unknown`) => `boolean`

#### Type declaration

▸ (`handle`, `pResultHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pResultHandle` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2825](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2825)

___

### TradeItems

• **TradeItems**: (`pResultHandle`: `unknown`, `steamIDTradePartner`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pArrayGive`: `unknown`, `pArrayGiveQuantity`: `number`, `nArrayGiveLength`: `number`, `pArrayGet`: `unknown`, `pArrayGetQuantity`: `number`, `nArrayGetLength`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `steamIDTradePartner`, `pArrayGive`, `pArrayGiveQuantity`, `nArrayGiveLength`, `pArrayGet`, `pArrayGetQuantity`, `nArrayGetLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `steamIDTradePartner` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pArrayGive` | `unknown` |
| `pArrayGiveQuantity` | `number` |
| `nArrayGiveLength` | `number` |
| `pArrayGet` | `unknown` |
| `pArrayGetQuantity` | `number` |
| `nArrayGetLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2811](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2811)

___

### TransferItemQuantity

• **TransferItemQuantity**: (`pResultHandle`: `unknown`, `itemIdSource`: `bigint`, `unQuantity`: `number`, `itemIdDest`: `bigint`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `itemIdSource`, `unQuantity`, `itemIdDest`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `itemIdSource` | `bigint` |
| `unQuantity` | `number` |
| `itemIdDest` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2808](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2808)

___

### TriggerItemDrop

• **TriggerItemDrop**: (`pResultHandle`: `unknown`, `dropListDefinition`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `dropListDefinition`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `dropListDefinition` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2810](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2810)
