# Interface: SteamController

[SteamWorksNamespace](../wiki/SteamWorks).SteamController

## Table of contents

### Properties

- [ActivateActionSet](../wiki/SteamWorks.SteamController#activateactionset)
- [ActivateActionSetLayer](../wiki/SteamWorks.SteamController#activateactionsetlayer)
- [DeactivateActionSetLayer](../wiki/SteamWorks.SteamController#deactivateactionsetlayer)
- [DeactivateAllActionSetLayers](../wiki/SteamWorks.SteamController#deactivateallactionsetlayers)
- [GetActionOriginFromXboxOrigin](../wiki/SteamWorks.SteamController#getactionoriginfromxboxorigin)
- [GetActionSetHandle](../wiki/SteamWorks.SteamController#getactionsethandle)
- [GetActiveActionSetLayers](../wiki/SteamWorks.SteamController#getactiveactionsetlayers)
- [GetAnalogActionData](../wiki/SteamWorks.SteamController#getanalogactiondata)
- [GetAnalogActionHandle](../wiki/SteamWorks.SteamController#getanalogactionhandle)
- [GetAnalogActionOrigins](../wiki/SteamWorks.SteamController#getanalogactionorigins)
- [GetConnectedControllers](../wiki/SteamWorks.SteamController#getconnectedcontrollers)
- [GetControllerBindingRevision](../wiki/SteamWorks.SteamController#getcontrollerbindingrevision)
- [GetControllerForGamepadIndex](../wiki/SteamWorks.SteamController#getcontrollerforgamepadindex)
- [GetCurrentActionSet](../wiki/SteamWorks.SteamController#getcurrentactionset)
- [GetDigitalActionData](../wiki/SteamWorks.SteamController#getdigitalactiondata)
- [GetDigitalActionHandle](../wiki/SteamWorks.SteamController#getdigitalactionhandle)
- [GetDigitalActionOrigins](../wiki/SteamWorks.SteamController#getdigitalactionorigins)
- [GetGamepadIndexForController](../wiki/SteamWorks.SteamController#getgamepadindexforcontroller)
- [GetGlyphForActionOrigin](../wiki/SteamWorks.SteamController#getglyphforactionorigin)
- [GetGlyphForXboxOrigin](../wiki/SteamWorks.SteamController#getglyphforxboxorigin)
- [GetInputTypeForHandle](../wiki/SteamWorks.SteamController#getinputtypeforhandle)
- [GetMotionData](../wiki/SteamWorks.SteamController#getmotiondata)
- [GetStringForActionOrigin](../wiki/SteamWorks.SteamController#getstringforactionorigin)
- [GetStringForXboxOrigin](../wiki/SteamWorks.SteamController#getstringforxboxorigin)
- [Init](../wiki/SteamWorks.SteamController#init)
- [RunFrame](../wiki/SteamWorks.SteamController#runframe)
- [SetLEDColor](../wiki/SteamWorks.SteamController#setledcolor)
- [ShowBindingPanel](../wiki/SteamWorks.SteamController#showbindingpanel)
- [Shutdown](../wiki/SteamWorks.SteamController#shutdown)
- [StopAnalogActionMomentum](../wiki/SteamWorks.SteamController#stopanalogactionmomentum)
- [TranslateActionOrigin](../wiki/SteamWorks.SteamController#translateactionorigin)
- [TriggerHapticPulse](../wiki/SteamWorks.SteamController#triggerhapticpulse)
- [TriggerRepeatedHapticPulse](../wiki/SteamWorks.SteamController#triggerrepeatedhapticpulse)
- [TriggerVibration](../wiki/SteamWorks.SteamController#triggervibration)

## Properties

### ActivateActionSet

• **ActivateActionSet**: (`controllerHandle`: `bigint`, `actionSetHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `actionSetHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `actionSetHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2629](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2629)

___

### ActivateActionSetLayer

• **ActivateActionSetLayer**: (`controllerHandle`: `bigint`, `actionSetLayerHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `actionSetLayerHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2631](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2631)

___

### DeactivateActionSetLayer

• **DeactivateActionSetLayer**: (`controllerHandle`: `bigint`, `actionSetLayerHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `actionSetLayerHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2632](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2632)

___

### DeactivateAllActionSetLayers

• **DeactivateAllActionSetLayers**: (`controllerHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`controllerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2633](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2633)

___

### GetActionOriginFromXboxOrigin

• **GetActionOriginFromXboxOrigin**: (`controllerHandle`: `bigint`, `eOrigin`: `EXboxOrigin`) => `EControllerActionOrigin`

#### Type declaration

▸ (`controllerHandle`, `eOrigin`): `EControllerActionOrigin`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `eOrigin` | `EXboxOrigin` |

##### Returns

`EControllerActionOrigin`

#### Defined in

[index.d.ts:2655](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2655)

___

### GetActionSetHandle

• **GetActionSetHandle**: (`pszActionSetName`: `string`) => `bigint`

#### Type declaration

▸ (`pszActionSetName`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszActionSetName` | `string` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2628](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2628)

___

### GetActiveActionSetLayers

• **GetActiveActionSetLayers**: (`controllerHandle`: `bigint`, `handlesOut`: `unknown`) => `number`

#### Type declaration

▸ (`controllerHandle`, `handlesOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `handlesOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2634](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2634)

___

### GetAnalogActionData

• **GetAnalogActionData**: (`controllerHandle`: `bigint`, `analogActionHandle`: `bigint`) => `InputAnalogActionData_t`

#### Type declaration

▸ (`controllerHandle`, `analogActionHandle`): `InputAnalogActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `analogActionHandle` | `bigint` |

##### Returns

`InputAnalogActionData_t`

#### Defined in

[index.d.ts:2639](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2639)

___

### GetAnalogActionHandle

• **GetAnalogActionHandle**: (`pszActionName`: `string`) => `bigint`

#### Type declaration

▸ (`pszActionName`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszActionName` | `string` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2638](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2638)

___

### GetAnalogActionOrigins

• **GetAnalogActionOrigins**: (`controllerHandle`: `bigint`, `actionSetHandle`: `bigint`, `analogActionHandle`: `bigint`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`controllerHandle`, `actionSetHandle`, `analogActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `actionSetHandle` | `bigint` |
| `analogActionHandle` | `bigint` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2640](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2640)

___

### GetConnectedControllers

• **GetConnectedControllers**: (`handlesOut`: `unknown`) => `number`

#### Type declaration

▸ (`handlesOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handlesOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2627](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2627)

___

### GetControllerBindingRevision

• **GetControllerBindingRevision**: (`controllerHandle`: `bigint`, `pMajor`: `number`, `pMinor`: `number`) => `boolean`

#### Type declaration

▸ (`controllerHandle`, `pMajor`, `pMinor`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `pMajor` | `number` |
| `pMinor` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2657](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2657)

___

### GetControllerForGamepadIndex

• **GetControllerForGamepadIndex**: (`nIndex`: `number`) => `bigint`

#### Type declaration

▸ (`nIndex`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nIndex` | `number` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2651](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2651)

___

### GetCurrentActionSet

• **GetCurrentActionSet**: (`controllerHandle`: `bigint`) => `bigint`

#### Type declaration

▸ (`controllerHandle`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2630](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2630)

___

### GetDigitalActionData

• **GetDigitalActionData**: (`controllerHandle`: `bigint`, `digitalActionHandle`: `bigint`) => `InputDigitalActionData_t`

#### Type declaration

▸ (`controllerHandle`, `digitalActionHandle`): `InputDigitalActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `digitalActionHandle` | `bigint` |

##### Returns

`InputDigitalActionData_t`

#### Defined in

[index.d.ts:2636](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2636)

___

### GetDigitalActionHandle

• **GetDigitalActionHandle**: (`pszActionName`: `string`) => `bigint`

#### Type declaration

▸ (`pszActionName`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszActionName` | `string` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2635](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2635)

___

### GetDigitalActionOrigins

• **GetDigitalActionOrigins**: (`controllerHandle`: `bigint`, `actionSetHandle`: `bigint`, `digitalActionHandle`: `bigint`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`controllerHandle`, `actionSetHandle`, `digitalActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `actionSetHandle` | `bigint` |
| `digitalActionHandle` | `bigint` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2637](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2637)

___

### GetGamepadIndexForController

• **GetGamepadIndexForController**: (`ulControllerHandle`: `bigint`) => `number`

#### Type declaration

▸ (`ulControllerHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulControllerHandle` | `bigint` |

##### Returns

`number`

#### Defined in

[index.d.ts:2652](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2652)

___

### GetGlyphForActionOrigin

• **GetGlyphForActionOrigin**: (`eOrigin`: `EControllerActionOrigin`) => `string`

#### Type declaration

▸ (`eOrigin`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EControllerActionOrigin` |

##### Returns

`string`

#### Defined in

[index.d.ts:2641](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2641)

___

### GetGlyphForXboxOrigin

• **GetGlyphForXboxOrigin**: (`eOrigin`: `EXboxOrigin`) => `string`

#### Type declaration

▸ (`eOrigin`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EXboxOrigin` |

##### Returns

`string`

#### Defined in

[index.d.ts:2654](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2654)

___

### GetInputTypeForHandle

• **GetInputTypeForHandle**: (`controllerHandle`: `bigint`) => `ESteamInputType`

#### Type declaration

▸ (`controllerHandle`): `ESteamInputType`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |

##### Returns

`ESteamInputType`

#### Defined in

[index.d.ts:2650](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2650)

___

### GetMotionData

• **GetMotionData**: (`controllerHandle`: `bigint`) => `InputMotionData_t`

#### Type declaration

▸ (`controllerHandle`): `InputMotionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |

##### Returns

`InputMotionData_t`

#### Defined in

[index.d.ts:2644](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2644)

___

### GetStringForActionOrigin

• **GetStringForActionOrigin**: (`eOrigin`: `EControllerActionOrigin`) => `string`

#### Type declaration

▸ (`eOrigin`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EControllerActionOrigin` |

##### Returns

`string`

#### Defined in

[index.d.ts:2642](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2642)

___

### GetStringForXboxOrigin

• **GetStringForXboxOrigin**: (`eOrigin`: `EXboxOrigin`) => `string`

#### Type declaration

▸ (`eOrigin`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EXboxOrigin` |

##### Returns

`string`

#### Defined in

[index.d.ts:2653](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2653)

___

### Init

• **Init**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2624](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2624)

___

### RunFrame

• **RunFrame**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2626](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2626)

___

### SetLEDColor

• **SetLEDColor**: (`controllerHandle`: `bigint`, `nColorR`: `number`, `nColorG`: `number`, `nColorB`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `nColorR`, `nColorG`, `nColorB`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `nColorR` | `number` |
| `nColorG` | `number` |
| `nColorB` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2648](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2648)

___

### ShowBindingPanel

• **ShowBindingPanel**: (`controllerHandle`: `bigint`) => `boolean`

#### Type declaration

▸ (`controllerHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2649](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2649)

___

### Shutdown

• **Shutdown**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2625](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2625)

___

### StopAnalogActionMomentum

• **StopAnalogActionMomentum**: (`controllerHandle`: `bigint`, `eAction`: `bigint`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `eAction`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `eAction` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2643](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2643)

___

### TranslateActionOrigin

• **TranslateActionOrigin**: (`eDestinationInputType`: `ESteamInputType`, `eSourceOrigin`: `EControllerActionOrigin`) => `EControllerActionOrigin`

#### Type declaration

▸ (`eDestinationInputType`, `eSourceOrigin`): `EControllerActionOrigin`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eDestinationInputType` | `ESteamInputType` |
| `eSourceOrigin` | `EControllerActionOrigin` |

##### Returns

`EControllerActionOrigin`

#### Defined in

[index.d.ts:2656](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2656)

___

### TriggerHapticPulse

• **TriggerHapticPulse**: (`controllerHandle`: `bigint`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `eTargetPad`, `usDurationMicroSec`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2645](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2645)

___

### TriggerRepeatedHapticPulse

• **TriggerRepeatedHapticPulse**: (`controllerHandle`: `bigint`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`, `usOffMicroSec`: `number`, `unRepeat`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `eTargetPad`, `usDurationMicroSec`, `usOffMicroSec`, `unRepeat`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |
| `usOffMicroSec` | `number` |
| `unRepeat` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2646](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2646)

___

### TriggerVibration

• **TriggerVibration**: (`controllerHandle`: `bigint`, `usLeftSpeed`: `number`, `usRightSpeed`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `usLeftSpeed`, `usRightSpeed`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `bigint` |
| `usLeftSpeed` | `number` |
| `usRightSpeed` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2647](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2647)
