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

[index.d.ts:2659](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2659)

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

[index.d.ts:2660](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2660)

___

### CheckResultSteamID

• **CheckResultSteamID**: (`resultHandle`: `number`, `steamIDExpected`: `unknown`) => `boolean`

#### Type declaration

▸ (`resultHandle`, `steamIDExpected`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `resultHandle` | `number` |
| `steamIDExpected` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2651](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2651)

___

### ConsumeItem

• **ConsumeItem**: (`pResultHandle`: `unknown`, `itemConsume`: `number`, `unQuantity`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `itemConsume`, `unQuantity`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `itemConsume` | `number` |
| `unQuantity` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2661](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2661)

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

[index.d.ts:2656](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2656)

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

[index.d.ts:2652](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2652)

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

[index.d.ts:2662](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2662)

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

[index.d.ts:2657](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2657)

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

[index.d.ts:2653](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2653)

___

### GetEligiblePromoItemDefinitionIDs

• **GetEligiblePromoItemDefinitionIDs**: (`steamID`: `unknown`, `pItemDefIDs`: `unknown`, `punItemDefIDsArraySize`: `number`) => `boolean`

#### Type declaration

▸ (`steamID`, `pItemDefIDs`, `punItemDefIDsArraySize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | `unknown` |
| `pItemDefIDs` | `unknown` |
| `punItemDefIDsArraySize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2671](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2671)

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

[index.d.ts:2668](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2668)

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

[index.d.ts:2669](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2669)

___

### GetItemPrice

• **GetItemPrice**: (`iDefinition`: `number`, `pCurrentPrice`: `number`, `pBasePrice`: `number`) => `boolean`

#### Type declaration

▸ (`iDefinition`, `pCurrentPrice`, `pBasePrice`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iDefinition` | `number` |
| `pCurrentPrice` | `number` |
| `pBasePrice` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2676](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2676)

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

[index.d.ts:2654](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2654)

___

### GetItemsWithPrices

• **GetItemsWithPrices**: (`pArrayItemDefs`: `unknown`, `pCurrentPrices`: `number`, `pBasePrices`: `number`, `unArrayLength`: `number`) => `boolean`

#### Type declaration

▸ (`pArrayItemDefs`, `pCurrentPrices`, `pBasePrices`, `unArrayLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pArrayItemDefs` | `unknown` |
| `pCurrentPrices` | `number` |
| `pBasePrices` | `number` |
| `unArrayLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2675](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2675)

___

### GetNumItemsWithPrices

• **GetNumItemsWithPrices**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2674](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2674)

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

[index.d.ts:2649](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2649)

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

[index.d.ts:2648](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2648)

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

[index.d.ts:2647](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2647)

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

[index.d.ts:2650](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2650)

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

[index.d.ts:2658](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2658)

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

[index.d.ts:2681](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2681)

___

### LoadItemDefinitions

• **LoadItemDefinitions**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2667](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2667)

___

### RemoveProperty

• **RemoveProperty**: (`handle`: `number`, `nItemID`: `number`, `pchPropertyName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `nItemID`, `pchPropertyName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `nItemID` | `number` |
| `pchPropertyName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2678](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2678)

___

### RequestEligiblePromoItemDefinitionsIDs

• **RequestEligiblePromoItemDefinitionsIDs**: (`steamID`: `unknown`) => `Promise`<{ `m_bCachedData`: `boolean` ; `m_numEligiblePromoItemDefs`: `number` ; `m_result`: `EResult` ; `m_steamID`: `unknown`  }\>

#### Type declaration

▸ (`steamID`): `Promise`<{ `m_bCachedData`: `boolean` ; `m_numEligiblePromoItemDefs`: `number` ; `m_result`: `EResult` ; `m_steamID`: `unknown`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | `unknown` |

##### Returns

`Promise`<{ `m_bCachedData`: `boolean` ; `m_numEligiblePromoItemDefs`: `number` ; `m_result`: `EResult` ; `m_steamID`: `unknown`  }\>

#### Defined in

[index.d.ts:2670](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2670)

___

### RequestPrices

• **RequestPrices**: () => `Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

##### Returns

`Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

#### Defined in

[index.d.ts:2673](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2673)

___

### SendItemDropHeartbeat

• **SendItemDropHeartbeat**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2664](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2664)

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

[index.d.ts:2655](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2655)

___

### SetProperty

• **SetProperty**: (`handle`: `number`, `nItemID`: `number`, `pchPropertyName`: `string`, `pchPropertyValue`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `nItemID`, `pchPropertyName`, `pchPropertyValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `nItemID` | `number` |
| `pchPropertyName` | `string` |
| `pchPropertyValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2679](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2679)

___

### StartPurchase

• **StartPurchase**: (`pArrayItemDefs`: `unknown`, `punArrayQuantity`: `number`, `unArrayLength`: `number`) => `Promise`<{ `m_result`: `EResult` ; `m_ulOrderID`: `number` ; `m_ulTransID`: `number`  }\>

#### Type declaration

▸ (`pArrayItemDefs`, `punArrayQuantity`, `unArrayLength`): `Promise`<{ `m_result`: `EResult` ; `m_ulOrderID`: `number` ; `m_ulTransID`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pArrayItemDefs` | `unknown` |
| `punArrayQuantity` | `number` |
| `unArrayLength` | `number` |

##### Returns

`Promise`<{ `m_result`: `EResult` ; `m_ulOrderID`: `number` ; `m_ulTransID`: `number`  }\>

#### Defined in

[index.d.ts:2672](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2672)

___

### StartUpdateProperties

• **StartUpdateProperties**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2677](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2677)

___

### SubmitUpdateProperties

• **SubmitUpdateProperties**: (`handle`: `number`, `pResultHandle`: `unknown`) => `boolean`

#### Type declaration

▸ (`handle`, `pResultHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pResultHandle` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2680](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2680)

___

### TradeItems

• **TradeItems**: (`pResultHandle`: `unknown`, `steamIDTradePartner`: `unknown`, `pArrayGive`: `unknown`, `pArrayGiveQuantity`: `number`, `nArrayGiveLength`: `number`, `pArrayGet`: `unknown`, `pArrayGetQuantity`: `number`, `nArrayGetLength`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `steamIDTradePartner`, `pArrayGive`, `pArrayGiveQuantity`, `nArrayGiveLength`, `pArrayGet`, `pArrayGetQuantity`, `nArrayGetLength`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `steamIDTradePartner` | `unknown` |
| `pArrayGive` | `unknown` |
| `pArrayGiveQuantity` | `number` |
| `nArrayGiveLength` | `number` |
| `pArrayGet` | `unknown` |
| `pArrayGetQuantity` | `number` |
| `nArrayGetLength` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2666](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2666)

___

### TransferItemQuantity

• **TransferItemQuantity**: (`pResultHandle`: `unknown`, `itemIdSource`: `number`, `unQuantity`: `number`, `itemIdDest`: `number`) => `boolean`

#### Type declaration

▸ (`pResultHandle`, `itemIdSource`, `unQuantity`, `itemIdDest`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pResultHandle` | `unknown` |
| `itemIdSource` | `number` |
| `unQuantity` | `number` |
| `itemIdDest` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2663](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2663)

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

[index.d.ts:2665](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2665)
