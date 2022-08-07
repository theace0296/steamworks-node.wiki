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

• **ActivateActionSet**: (`controllerHandle`: `number`, `actionSetHandle`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `actionSetHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `actionSetHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2484](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2484)

___

### ActivateActionSetLayer

• **ActivateActionSetLayer**: (`controllerHandle`: `number`, `actionSetLayerHandle`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `actionSetLayerHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2486](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2486)

___

### DeactivateActionSetLayer

• **DeactivateActionSetLayer**: (`controllerHandle`: `number`, `actionSetLayerHandle`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `actionSetLayerHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2487](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2487)

___

### DeactivateAllActionSetLayers

• **DeactivateAllActionSetLayers**: (`controllerHandle`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2488](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2488)

___

### GetActionOriginFromXboxOrigin

• **GetActionOriginFromXboxOrigin**: (`controllerHandle`: `number`, `eOrigin`: `EXboxOrigin`) => `EControllerActionOrigin`

#### Type declaration

▸ (`controllerHandle`, `eOrigin`): `EControllerActionOrigin`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `eOrigin` | `EXboxOrigin` |

##### Returns

`EControllerActionOrigin`

#### Defined in

[index.d.ts:2510](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2510)

___

### GetActionSetHandle

• **GetActionSetHandle**: (`pszActionSetName`: `string`) => `number`

#### Type declaration

▸ (`pszActionSetName`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszActionSetName` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2483](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2483)

___

### GetActiveActionSetLayers

• **GetActiveActionSetLayers**: (`controllerHandle`: `number`, `handlesOut`: `unknown`) => `number`

#### Type declaration

▸ (`controllerHandle`, `handlesOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `handlesOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2489](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2489)

___

### GetAnalogActionData

• **GetAnalogActionData**: (`controllerHandle`: `number`, `analogActionHandle`: `number`) => `InputAnalogActionData_t`

#### Type declaration

▸ (`controllerHandle`, `analogActionHandle`): `InputAnalogActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `analogActionHandle` | `number` |

##### Returns

`InputAnalogActionData_t`

#### Defined in

[index.d.ts:2494](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2494)

___

### GetAnalogActionHandle

• **GetAnalogActionHandle**: (`pszActionName`: `string`) => `number`

#### Type declaration

▸ (`pszActionName`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszActionName` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2493](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2493)

___

### GetAnalogActionOrigins

• **GetAnalogActionOrigins**: (`controllerHandle`: `number`, `actionSetHandle`: `number`, `analogActionHandle`: `number`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`controllerHandle`, `actionSetHandle`, `analogActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `actionSetHandle` | `number` |
| `analogActionHandle` | `number` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2495](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2495)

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

[index.d.ts:2482](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2482)

___

### GetControllerBindingRevision

• **GetControllerBindingRevision**: (`controllerHandle`: `number`, `pMajor`: `number`, `pMinor`: `number`) => `boolean`

#### Type declaration

▸ (`controllerHandle`, `pMajor`, `pMinor`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `pMajor` | `number` |
| `pMinor` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2512](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2512)

___

### GetControllerForGamepadIndex

• **GetControllerForGamepadIndex**: (`nIndex`: `number`) => `number`

#### Type declaration

▸ (`nIndex`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nIndex` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2506](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2506)

___

### GetCurrentActionSet

• **GetCurrentActionSet**: (`controllerHandle`: `number`) => `number`

#### Type declaration

▸ (`controllerHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2485](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2485)

___

### GetDigitalActionData

• **GetDigitalActionData**: (`controllerHandle`: `number`, `digitalActionHandle`: `number`) => `InputDigitalActionData_t`

#### Type declaration

▸ (`controllerHandle`, `digitalActionHandle`): `InputDigitalActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `digitalActionHandle` | `number` |

##### Returns

`InputDigitalActionData_t`

#### Defined in

[index.d.ts:2491](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2491)

___

### GetDigitalActionHandle

• **GetDigitalActionHandle**: (`pszActionName`: `string`) => `number`

#### Type declaration

▸ (`pszActionName`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pszActionName` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2490](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2490)

___

### GetDigitalActionOrigins

• **GetDigitalActionOrigins**: (`controllerHandle`: `number`, `actionSetHandle`: `number`, `digitalActionHandle`: `number`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`controllerHandle`, `actionSetHandle`, `digitalActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `actionSetHandle` | `number` |
| `digitalActionHandle` | `number` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2492](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2492)

___

### GetGamepadIndexForController

• **GetGamepadIndexForController**: (`ulControllerHandle`: `number`) => `number`

#### Type declaration

▸ (`ulControllerHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulControllerHandle` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2507](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2507)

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

[index.d.ts:2496](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2496)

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

[index.d.ts:2509](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2509)

___

### GetInputTypeForHandle

• **GetInputTypeForHandle**: (`controllerHandle`: `number`) => `ESteamInputType`

#### Type declaration

▸ (`controllerHandle`): `ESteamInputType`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |

##### Returns

`ESteamInputType`

#### Defined in

[index.d.ts:2505](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2505)

___

### GetMotionData

• **GetMotionData**: (`controllerHandle`: `number`) => `InputMotionData_t`

#### Type declaration

▸ (`controllerHandle`): `InputMotionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |

##### Returns

`InputMotionData_t`

#### Defined in

[index.d.ts:2499](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2499)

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

[index.d.ts:2497](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2497)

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

[index.d.ts:2508](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2508)

___

### Init

• **Init**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2479](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2479)

___

### RunFrame

• **RunFrame**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2481](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2481)

___

### SetLEDColor

• **SetLEDColor**: (`controllerHandle`: `number`, `nColorR`: `number`, `nColorG`: `number`, `nColorB`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `nColorR`, `nColorG`, `nColorB`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `nColorR` | `number` |
| `nColorG` | `number` |
| `nColorB` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2503](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2503)

___

### ShowBindingPanel

• **ShowBindingPanel**: (`controllerHandle`: `number`) => `boolean`

#### Type declaration

▸ (`controllerHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2504](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2504)

___

### Shutdown

• **Shutdown**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2480](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2480)

___

### StopAnalogActionMomentum

• **StopAnalogActionMomentum**: (`controllerHandle`: `number`, `eAction`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `eAction`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `eAction` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2498](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2498)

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

[index.d.ts:2511](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2511)

___

### TriggerHapticPulse

• **TriggerHapticPulse**: (`controllerHandle`: `number`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `eTargetPad`, `usDurationMicroSec`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2500](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2500)

___

### TriggerRepeatedHapticPulse

• **TriggerRepeatedHapticPulse**: (`controllerHandle`: `number`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`, `usOffMicroSec`: `number`, `unRepeat`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `eTargetPad`, `usDurationMicroSec`, `usOffMicroSec`, `unRepeat`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |
| `usOffMicroSec` | `number` |
| `unRepeat` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2501](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2501)

___

### TriggerVibration

• **TriggerVibration**: (`controllerHandle`: `number`, `usLeftSpeed`: `number`, `usRightSpeed`: `number`) => `undefined`

#### Type declaration

▸ (`controllerHandle`, `usLeftSpeed`, `usRightSpeed`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controllerHandle` | `number` |
| `usLeftSpeed` | `number` |
| `usRightSpeed` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2502](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2502)
