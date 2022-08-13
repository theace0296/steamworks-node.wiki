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

[index.d.ts:2689](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2689)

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

[index.d.ts:2690](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2690)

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

[index.d.ts:2681](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2681)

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

[index.d.ts:2691](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2691)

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

[index.d.ts:2686](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2686)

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

[index.d.ts:2682](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2682)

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

[index.d.ts:2692](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2692)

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

[index.d.ts:2687](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2687)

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

[index.d.ts:2683](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2683)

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

[index.d.ts:2701](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2701)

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

[index.d.ts:2698](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2698)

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

[index.d.ts:2699](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2699)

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

[index.d.ts:2706](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2706)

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

[index.d.ts:2684](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2684)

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

[index.d.ts:2705](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2705)

___

### GetNumItemsWithPrices

• **GetNumItemsWithPrices**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2704](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2704)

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

[index.d.ts:2679](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2679)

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

[index.d.ts:2678](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2678)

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

[index.d.ts:2677](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2677)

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

[index.d.ts:2680](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2680)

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

[index.d.ts:2688](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2688)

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

[index.d.ts:2711](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2711)

___

### LoadItemDefinitions

• **LoadItemDefinitions**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2697](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2697)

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

[index.d.ts:2708](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2708)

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

[index.d.ts:2700](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2700)

___

### RequestPrices

• **RequestPrices**: () => `Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

##### Returns

`Promise`<{ `m_result`: `EResult` ; `m_rgchCurrency`: `string`  }\>

#### Defined in

[index.d.ts:2703](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2703)

___

### SendItemDropHeartbeat

• **SendItemDropHeartbeat**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2694](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2694)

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

[index.d.ts:2685](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2685)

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

[index.d.ts:2709](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2709)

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

[index.d.ts:2702](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2702)

___

### StartUpdateProperties

• **StartUpdateProperties**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2707](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2707)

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

[index.d.ts:2710](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2710)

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

[index.d.ts:2696](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2696)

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

[index.d.ts:2693](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2693)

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

[index.d.ts:2695](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2695)
