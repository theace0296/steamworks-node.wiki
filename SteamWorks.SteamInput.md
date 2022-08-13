# Interface: SteamInput

[SteamWorksNamespace](../wiki/SteamWorks).SteamInput

## Table of contents

### Properties

- [ActivateActionSet](../wiki/SteamWorks.SteamInput#activateactionset)
- [ActivateActionSetLayer](../wiki/SteamWorks.SteamInput#activateactionsetlayer)
- [BNewDataAvailable](../wiki/SteamWorks.SteamInput#bnewdataavailable)
- [BWaitForData](../wiki/SteamWorks.SteamInput#bwaitfordata)
- [DeactivateActionSetLayer](../wiki/SteamWorks.SteamInput#deactivateactionsetlayer)
- [DeactivateAllActionSetLayers](../wiki/SteamWorks.SteamInput#deactivateallactionsetlayers)
- [EnableActionEventCallbacks](../wiki/SteamWorks.SteamInput#enableactioneventcallbacks)
- [EnableDeviceCallbacks](../wiki/SteamWorks.SteamInput#enabledevicecallbacks)
- [GetActionOriginFromXboxOrigin](../wiki/SteamWorks.SteamInput#getactionoriginfromxboxorigin)
- [GetActionSetHandle](../wiki/SteamWorks.SteamInput#getactionsethandle)
- [GetActiveActionSetLayers](../wiki/SteamWorks.SteamInput#getactiveactionsetlayers)
- [GetAnalogActionData](../wiki/SteamWorks.SteamInput#getanalogactiondata)
- [GetAnalogActionHandle](../wiki/SteamWorks.SteamInput#getanalogactionhandle)
- [GetAnalogActionOrigins](../wiki/SteamWorks.SteamInput#getanalogactionorigins)
- [GetConnectedControllers](../wiki/SteamWorks.SteamInput#getconnectedcontrollers)
- [GetControllerForGamepadIndex](../wiki/SteamWorks.SteamInput#getcontrollerforgamepadindex)
- [GetCurrentActionSet](../wiki/SteamWorks.SteamInput#getcurrentactionset)
- [GetDeviceBindingRevision](../wiki/SteamWorks.SteamInput#getdevicebindingrevision)
- [GetDigitalActionData](../wiki/SteamWorks.SteamInput#getdigitalactiondata)
- [GetDigitalActionHandle](../wiki/SteamWorks.SteamInput#getdigitalactionhandle)
- [GetDigitalActionOrigins](../wiki/SteamWorks.SteamInput#getdigitalactionorigins)
- [GetGamepadIndexForController](../wiki/SteamWorks.SteamInput#getgamepadindexforcontroller)
- [GetGlyphForActionOrigin\_Legacy](../wiki/SteamWorks.SteamInput#getglyphforactionorigin_legacy)
- [GetGlyphForXboxOrigin](../wiki/SteamWorks.SteamInput#getglyphforxboxorigin)
- [GetGlyphPNGForActionOrigin](../wiki/SteamWorks.SteamInput#getglyphpngforactionorigin)
- [GetGlyphSVGForActionOrigin](../wiki/SteamWorks.SteamInput#getglyphsvgforactionorigin)
- [GetInputTypeForHandle](../wiki/SteamWorks.SteamInput#getinputtypeforhandle)
- [GetMotionData](../wiki/SteamWorks.SteamInput#getmotiondata)
- [GetRemotePlaySessionID](../wiki/SteamWorks.SteamInput#getremoteplaysessionid)
- [GetSessionInputConfigurationSettings](../wiki/SteamWorks.SteamInput#getsessioninputconfigurationsettings)
- [GetStringForActionOrigin](../wiki/SteamWorks.SteamInput#getstringforactionorigin)
- [GetStringForAnalogActionName](../wiki/SteamWorks.SteamInput#getstringforanalogactionname)
- [GetStringForDigitalActionName](../wiki/SteamWorks.SteamInput#getstringfordigitalactionname)
- [GetStringForXboxOrigin](../wiki/SteamWorks.SteamInput#getstringforxboxorigin)
- [Init](../wiki/SteamWorks.SteamInput#init)
- [Legacy\_TriggerHapticPulse](../wiki/SteamWorks.SteamInput#legacy_triggerhapticpulse)
- [Legacy\_TriggerRepeatedHapticPulse](../wiki/SteamWorks.SteamInput#legacy_triggerrepeatedhapticpulse)
- [RunFrame](../wiki/SteamWorks.SteamInput#runframe)
- [SetDualSenseTriggerEffect](../wiki/SteamWorks.SteamInput#setdualsensetriggereffect)
- [SetInputActionManifestFilePath](../wiki/SteamWorks.SteamInput#setinputactionmanifestfilepath)
- [SetLEDColor](../wiki/SteamWorks.SteamInput#setledcolor)
- [ShowBindingPanel](../wiki/SteamWorks.SteamInput#showbindingpanel)
- [Shutdown](../wiki/SteamWorks.SteamInput#shutdown)
- [StopAnalogActionMomentum](../wiki/SteamWorks.SteamInput#stopanalogactionmomentum)
- [TranslateActionOrigin](../wiki/SteamWorks.SteamInput#translateactionorigin)
- [TriggerSimpleHapticEvent](../wiki/SteamWorks.SteamInput#triggersimplehapticevent)
- [TriggerVibration](../wiki/SteamWorks.SteamInput#triggervibration)
- [TriggerVibrationExtended](../wiki/SteamWorks.SteamInput#triggervibrationextended)

## Properties

### ActivateActionSet

• **ActivateActionSet**: (`inputHandle`: `number`, `actionSetHandle`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `actionSetHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `actionSetHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2738](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2738)

___

### ActivateActionSetLayer

• **ActivateActionSetLayer**: (`inputHandle`: `number`, `actionSetLayerHandle`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `actionSetLayerHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2740](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2740)

___

### BNewDataAvailable

• **BNewDataAvailable**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2733](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2733)

___

### BWaitForData

• **BWaitForData**: (`bWaitForever`: `boolean`, `unTimeout`: `number`) => `boolean`

#### Type declaration

▸ (`bWaitForever`, `unTimeout`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bWaitForever` | `boolean` |
| `unTimeout` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2732](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2732)

___

### DeactivateActionSetLayer

• **DeactivateActionSetLayer**: (`inputHandle`: `number`, `actionSetLayerHandle`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `actionSetLayerHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2741](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2741)

___

### DeactivateAllActionSetLayers

• **DeactivateAllActionSetLayers**: (`inputHandle`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2742](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2742)

___

### EnableActionEventCallbacks

• **EnableActionEventCallbacks**: (`pCallback`: `number`) => `undefined`

#### Type declaration

▸ (`pCallback`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pCallback` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2736](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2736)

___

### EnableDeviceCallbacks

• **EnableDeviceCallbacks**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2735](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2735)

___

### GetActionOriginFromXboxOrigin

• **GetActionOriginFromXboxOrigin**: (`inputHandle`: `number`, `eOrigin`: `EXboxOrigin`) => `EInputActionOrigin`

#### Type declaration

▸ (`inputHandle`, `eOrigin`): `EInputActionOrigin`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `eOrigin` | `EXboxOrigin` |

##### Returns

`EInputActionOrigin`

#### Defined in

[index.d.ts:2770](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2770)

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

[index.d.ts:2737](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2737)

___

### GetActiveActionSetLayers

• **GetActiveActionSetLayers**: (`inputHandle`: `number`, `handlesOut`: `unknown`) => `number`

#### Type declaration

▸ (`inputHandle`, `handlesOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `handlesOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2743](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2743)

___

### GetAnalogActionData

• **GetAnalogActionData**: (`inputHandle`: `number`, `analogActionHandle`: `number`) => `InputAnalogActionData_t`

#### Type declaration

▸ (`inputHandle`, `analogActionHandle`): `InputAnalogActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `analogActionHandle` | `number` |

##### Returns

`InputAnalogActionData_t`

#### Defined in

[index.d.ts:2749](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2749)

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

[index.d.ts:2748](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2748)

___

### GetAnalogActionOrigins

• **GetAnalogActionOrigins**: (`inputHandle`: `number`, `actionSetHandle`: `number`, `analogActionHandle`: `number`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`inputHandle`, `actionSetHandle`, `analogActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `actionSetHandle` | `number` |
| `analogActionHandle` | `number` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2750](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2750)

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

[index.d.ts:2734](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2734)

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

[index.d.ts:2766](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2766)

___

### GetCurrentActionSet

• **GetCurrentActionSet**: (`inputHandle`: `number`) => `number`

#### Type declaration

▸ (`inputHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2739](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2739)

___

### GetDeviceBindingRevision

• **GetDeviceBindingRevision**: (`inputHandle`: `number`, `pMajor`: `number`, `pMinor`: `number`) => `boolean`

#### Type declaration

▸ (`inputHandle`, `pMajor`, `pMinor`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `pMajor` | `number` |
| `pMinor` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2772](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2772)

___

### GetDigitalActionData

• **GetDigitalActionData**: (`inputHandle`: `number`, `digitalActionHandle`: `number`) => `InputDigitalActionData_t`

#### Type declaration

▸ (`inputHandle`, `digitalActionHandle`): `InputDigitalActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `digitalActionHandle` | `number` |

##### Returns

`InputDigitalActionData_t`

#### Defined in

[index.d.ts:2745](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2745)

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

[index.d.ts:2744](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2744)

___

### GetDigitalActionOrigins

• **GetDigitalActionOrigins**: (`inputHandle`: `number`, `actionSetHandle`: `number`, `digitalActionHandle`: `number`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`inputHandle`, `actionSetHandle`, `digitalActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `actionSetHandle` | `number` |
| `digitalActionHandle` | `number` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2746](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2746)

___

### GetGamepadIndexForController

• **GetGamepadIndexForController**: (`ulinputHandle`: `number`) => `number`

#### Type declaration

▸ (`ulinputHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulinputHandle` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2767](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2767)

___

### GetGlyphForActionOrigin\_Legacy

• **GetGlyphForActionOrigin\_Legacy**: (`eOrigin`: `EInputActionOrigin`) => `string`

#### Type declaration

▸ (`eOrigin`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EInputActionOrigin` |

##### Returns

`string`

#### Defined in

[index.d.ts:2753](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2753)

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

[index.d.ts:2769](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2769)

___

### GetGlyphPNGForActionOrigin

• **GetGlyphPNGForActionOrigin**: (`eOrigin`: `EInputActionOrigin`, `eSize`: `ESteamInputGlyphSize`, `unFlags`: `number`) => `string`

#### Type declaration

▸ (`eOrigin`, `eSize`, `unFlags`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EInputActionOrigin` |
| `eSize` | `ESteamInputGlyphSize` |
| `unFlags` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2751](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2751)

___

### GetGlyphSVGForActionOrigin

• **GetGlyphSVGForActionOrigin**: (`eOrigin`: `EInputActionOrigin`, `unFlags`: `number`) => `string`

#### Type declaration

▸ (`eOrigin`, `unFlags`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EInputActionOrigin` |
| `unFlags` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2752](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2752)

___

### GetInputTypeForHandle

• **GetInputTypeForHandle**: (`inputHandle`: `number`) => `ESteamInputType`

#### Type declaration

▸ (`inputHandle`): `ESteamInputType`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |

##### Returns

`ESteamInputType`

#### Defined in

[index.d.ts:2765](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2765)

___

### GetMotionData

• **GetMotionData**: (`inputHandle`: `number`) => `InputMotionData_t`

#### Type declaration

▸ (`inputHandle`): `InputMotionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |

##### Returns

`InputMotionData_t`

#### Defined in

[index.d.ts:2757](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2757)

___

### GetRemotePlaySessionID

• **GetRemotePlaySessionID**: (`inputHandle`: `number`) => `number`

#### Type declaration

▸ (`inputHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2773](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2773)

___

### GetSessionInputConfigurationSettings

• **GetSessionInputConfigurationSettings**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2774](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2774)

___

### GetStringForActionOrigin

• **GetStringForActionOrigin**: (`eOrigin`: `EInputActionOrigin`) => `string`

#### Type declaration

▸ (`eOrigin`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eOrigin` | `EInputActionOrigin` |

##### Returns

`string`

#### Defined in

[index.d.ts:2754](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2754)

___

### GetStringForAnalogActionName

• **GetStringForAnalogActionName**: (`eActionHandle`: `number`) => `string`

#### Type declaration

▸ (`eActionHandle`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eActionHandle` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2755](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2755)

___

### GetStringForDigitalActionName

• **GetStringForDigitalActionName**: (`eActionHandle`: `number`) => `string`

#### Type declaration

▸ (`eActionHandle`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eActionHandle` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2747](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2747)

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

[index.d.ts:2768](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2768)

___

### Init

• **Init**: (`bExplicitlyCallRunFrame`: `boolean`) => `boolean`

#### Type declaration

▸ (`bExplicitlyCallRunFrame`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bExplicitlyCallRunFrame` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2728](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2728)

___

### Legacy\_TriggerHapticPulse

• **Legacy\_TriggerHapticPulse**: (`inputHandle`: `number`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eTargetPad`, `usDurationMicroSec`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2762](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2762)

___

### Legacy\_TriggerRepeatedHapticPulse

• **Legacy\_TriggerRepeatedHapticPulse**: (`inputHandle`: `number`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`, `usOffMicroSec`: `number`, `unRepeat`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eTargetPad`, `usDurationMicroSec`, `usOffMicroSec`, `unRepeat`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |
| `usOffMicroSec` | `number` |
| `unRepeat` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2763](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2763)

___

### RunFrame

• **RunFrame**: (`bReservedValue`: `boolean`) => `undefined`

#### Type declaration

▸ (`bReservedValue`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bReservedValue` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2731](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2731)

___

### SetDualSenseTriggerEffect

• **SetDualSenseTriggerEffect**: (`inputHandle`: `number`, `pParam`: `unknown`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `pParam`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `pParam` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2775](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2775)

___

### SetInputActionManifestFilePath

• **SetInputActionManifestFilePath**: (`pchInputActionManifestAbsolutePath`: `string`) => `boolean`

#### Type declaration

▸ (`pchInputActionManifestAbsolutePath`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchInputActionManifestAbsolutePath` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2730](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2730)

___

### SetLEDColor

• **SetLEDColor**: (`inputHandle`: `number`, `nColorR`: `number`, `nColorG`: `number`, `nColorB`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `nColorR`, `nColorG`, `nColorB`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `nColorR` | `number` |
| `nColorG` | `number` |
| `nColorB` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2761](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2761)

___

### ShowBindingPanel

• **ShowBindingPanel**: (`inputHandle`: `number`) => `boolean`

#### Type declaration

▸ (`inputHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2764](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2764)

___

### Shutdown

• **Shutdown**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2729](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2729)

___

### StopAnalogActionMomentum

• **StopAnalogActionMomentum**: (`inputHandle`: `number`, `eAction`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eAction`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `eAction` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2756](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2756)

___

### TranslateActionOrigin

• **TranslateActionOrigin**: (`eDestinationInputType`: `ESteamInputType`, `eSourceOrigin`: `EInputActionOrigin`) => `EInputActionOrigin`

#### Type declaration

▸ (`eDestinationInputType`, `eSourceOrigin`): `EInputActionOrigin`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eDestinationInputType` | `ESteamInputType` |
| `eSourceOrigin` | `EInputActionOrigin` |

##### Returns

`EInputActionOrigin`

#### Defined in

[index.d.ts:2771](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2771)

___

### TriggerSimpleHapticEvent

• **TriggerSimpleHapticEvent**: (`inputHandle`: `number`, `eHapticLocation`: `EControllerHapticLocation`, `nIntensity`: `number`, `nGainDB`: `string`, `nOtherIntensity`: `number`, `nOtherGainDB`: `string`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eHapticLocation`, `nIntensity`, `nGainDB`, `nOtherIntensity`, `nOtherGainDB`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `eHapticLocation` | `EControllerHapticLocation` |
| `nIntensity` | `number` |
| `nGainDB` | `string` |
| `nOtherIntensity` | `number` |
| `nOtherGainDB` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2760](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2760)

___

### TriggerVibration

• **TriggerVibration**: (`inputHandle`: `number`, `usLeftSpeed`: `number`, `usRightSpeed`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `usLeftSpeed`, `usRightSpeed`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `usLeftSpeed` | `number` |
| `usRightSpeed` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2758](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2758)

___

### TriggerVibrationExtended

• **TriggerVibrationExtended**: (`inputHandle`: `number`, `usLeftSpeed`: `number`, `usRightSpeed`: `number`, `usLeftTriggerSpeed`: `number`, `usRightTriggerSpeed`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `usLeftSpeed`, `usRightSpeed`, `usLeftTriggerSpeed`, `usRightTriggerSpeed`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `number` |
| `usLeftSpeed` | `number` |
| `usRightSpeed` | `number` |
| `usLeftTriggerSpeed` | `number` |
| `usRightTriggerSpeed` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2759](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2759)
