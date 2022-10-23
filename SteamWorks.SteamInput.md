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

• **ActivateActionSet**: (`inputHandle`: `bigint`, `actionSetHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `actionSetHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `actionSetHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2853](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2853)

___

### ActivateActionSetLayer

• **ActivateActionSetLayer**: (`inputHandle`: `bigint`, `actionSetLayerHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `actionSetLayerHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2855](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2855)

___

### BNewDataAvailable

• **BNewDataAvailable**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2848](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2848)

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

[index.d.ts:2847](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2847)

___

### DeactivateActionSetLayer

• **DeactivateActionSetLayer**: (`inputHandle`: `bigint`, `actionSetLayerHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `actionSetLayerHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `actionSetLayerHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2856](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2856)

___

### DeactivateAllActionSetLayers

• **DeactivateAllActionSetLayers**: (`inputHandle`: `bigint`) => `undefined`

#### Type declaration

▸ (`inputHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2857](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2857)

___

### EnableActionEventCallbacks

• **EnableActionEventCallbacks**: (`pCallback`: `unknown`) => `undefined`

#### Type declaration

▸ (`pCallback`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pCallback` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2851](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2851)

___

### EnableDeviceCallbacks

• **EnableDeviceCallbacks**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2850](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2850)

___

### GetActionOriginFromXboxOrigin

• **GetActionOriginFromXboxOrigin**: (`inputHandle`: `bigint`, `eOrigin`: `EXboxOrigin`) => `EInputActionOrigin`

#### Type declaration

▸ (`inputHandle`, `eOrigin`): `EInputActionOrigin`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `eOrigin` | `EXboxOrigin` |

##### Returns

`EInputActionOrigin`

#### Defined in

[index.d.ts:2885](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2885)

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

[index.d.ts:2852](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2852)

___

### GetActiveActionSetLayers

• **GetActiveActionSetLayers**: (`inputHandle`: `bigint`, `handlesOut`: `unknown`) => `number`

#### Type declaration

▸ (`inputHandle`, `handlesOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `handlesOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2858](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2858)

___

### GetAnalogActionData

• **GetAnalogActionData**: (`inputHandle`: `bigint`, `analogActionHandle`: `bigint`) => `InputAnalogActionData_t`

#### Type declaration

▸ (`inputHandle`, `analogActionHandle`): `InputAnalogActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `analogActionHandle` | `bigint` |

##### Returns

`InputAnalogActionData_t`

#### Defined in

[index.d.ts:2864](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2864)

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

[index.d.ts:2863](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2863)

___

### GetAnalogActionOrigins

• **GetAnalogActionOrigins**: (`inputHandle`: `bigint`, `actionSetHandle`: `bigint`, `analogActionHandle`: `bigint`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`inputHandle`, `actionSetHandle`, `analogActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `actionSetHandle` | `bigint` |
| `analogActionHandle` | `bigint` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2865](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2865)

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

[index.d.ts:2849](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2849)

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

[index.d.ts:2881](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2881)

___

### GetCurrentActionSet

• **GetCurrentActionSet**: (`inputHandle`: `bigint`) => `bigint`

#### Type declaration

▸ (`inputHandle`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2854](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2854)

___

### GetDeviceBindingRevision

• **GetDeviceBindingRevision**: (`inputHandle`: `bigint`, `pMajor`: `number`, `pMinor`: `number`) => `boolean`

#### Type declaration

▸ (`inputHandle`, `pMajor`, `pMinor`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `pMajor` | `number` |
| `pMinor` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2887](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2887)

___

### GetDigitalActionData

• **GetDigitalActionData**: (`inputHandle`: `bigint`, `digitalActionHandle`: `bigint`) => `InputDigitalActionData_t`

#### Type declaration

▸ (`inputHandle`, `digitalActionHandle`): `InputDigitalActionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `digitalActionHandle` | `bigint` |

##### Returns

`InputDigitalActionData_t`

#### Defined in

[index.d.ts:2860](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2860)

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

[index.d.ts:2859](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2859)

___

### GetDigitalActionOrigins

• **GetDigitalActionOrigins**: (`inputHandle`: `bigint`, `actionSetHandle`: `bigint`, `digitalActionHandle`: `bigint`, `originsOut`: `unknown`) => `number`

#### Type declaration

▸ (`inputHandle`, `actionSetHandle`, `digitalActionHandle`, `originsOut`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `actionSetHandle` | `bigint` |
| `digitalActionHandle` | `bigint` |
| `originsOut` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2861](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2861)

___

### GetGamepadIndexForController

• **GetGamepadIndexForController**: (`ulinputHandle`: `bigint`) => `number`

#### Type declaration

▸ (`ulinputHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ulinputHandle` | `bigint` |

##### Returns

`number`

#### Defined in

[index.d.ts:2882](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2882)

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

[index.d.ts:2868](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2868)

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

[index.d.ts:2884](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2884)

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

[index.d.ts:2866](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2866)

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

[index.d.ts:2867](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2867)

___

### GetInputTypeForHandle

• **GetInputTypeForHandle**: (`inputHandle`: `bigint`) => `ESteamInputType`

#### Type declaration

▸ (`inputHandle`): `ESteamInputType`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |

##### Returns

`ESteamInputType`

#### Defined in

[index.d.ts:2880](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2880)

___

### GetMotionData

• **GetMotionData**: (`inputHandle`: `bigint`) => `InputMotionData_t`

#### Type declaration

▸ (`inputHandle`): `InputMotionData_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |

##### Returns

`InputMotionData_t`

#### Defined in

[index.d.ts:2872](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2872)

___

### GetRemotePlaySessionID

• **GetRemotePlaySessionID**: (`inputHandle`: `bigint`) => `number`

#### Type declaration

▸ (`inputHandle`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |

##### Returns

`number`

#### Defined in

[index.d.ts:2888](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2888)

___

### GetSessionInputConfigurationSettings

• **GetSessionInputConfigurationSettings**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2889](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2889)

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

[index.d.ts:2869](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2869)

___

### GetStringForAnalogActionName

• **GetStringForAnalogActionName**: (`eActionHandle`: `bigint`) => `string`

#### Type declaration

▸ (`eActionHandle`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eActionHandle` | `bigint` |

##### Returns

`string`

#### Defined in

[index.d.ts:2870](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2870)

___

### GetStringForDigitalActionName

• **GetStringForDigitalActionName**: (`eActionHandle`: `bigint`) => `string`

#### Type declaration

▸ (`eActionHandle`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eActionHandle` | `bigint` |

##### Returns

`string`

#### Defined in

[index.d.ts:2862](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2862)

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

[index.d.ts:2883](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2883)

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

[index.d.ts:2843](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2843)

___

### Legacy\_TriggerHapticPulse

• **Legacy\_TriggerHapticPulse**: (`inputHandle`: `bigint`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eTargetPad`, `usDurationMicroSec`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2877](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2877)

___

### Legacy\_TriggerRepeatedHapticPulse

• **Legacy\_TriggerRepeatedHapticPulse**: (`inputHandle`: `bigint`, `eTargetPad`: `ESteamControllerPad`, `usDurationMicroSec`: `number`, `usOffMicroSec`: `number`, `unRepeat`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eTargetPad`, `usDurationMicroSec`, `usOffMicroSec`, `unRepeat`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `eTargetPad` | `ESteamControllerPad` |
| `usDurationMicroSec` | `number` |
| `usOffMicroSec` | `number` |
| `unRepeat` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2878](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2878)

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

[index.d.ts:2846](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2846)

___

### SetDualSenseTriggerEffect

• **SetDualSenseTriggerEffect**: (`inputHandle`: `bigint`, `pParam`: `unknown`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `pParam`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `pParam` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2890](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2890)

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

[index.d.ts:2845](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2845)

___

### SetLEDColor

• **SetLEDColor**: (`inputHandle`: `bigint`, `nColorR`: `number`, `nColorG`: `number`, `nColorB`: `number`, `nFlags`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `nColorR`, `nColorG`, `nColorB`, `nFlags`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `nColorR` | `number` |
| `nColorG` | `number` |
| `nColorB` | `number` |
| `nFlags` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2876](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2876)

___

### ShowBindingPanel

• **ShowBindingPanel**: (`inputHandle`: `bigint`) => `boolean`

#### Type declaration

▸ (`inputHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2879](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2879)

___

### Shutdown

• **Shutdown**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2844](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2844)

___

### StopAnalogActionMomentum

• **StopAnalogActionMomentum**: (`inputHandle`: `bigint`, `eAction`: `bigint`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eAction`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `eAction` | `bigint` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2871](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2871)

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

[index.d.ts:2886](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2886)

___

### TriggerSimpleHapticEvent

• **TriggerSimpleHapticEvent**: (`inputHandle`: `bigint`, `eHapticLocation`: `EControllerHapticLocation`, `nIntensity`: `number`, `nGainDB`: `string`, `nOtherIntensity`: `number`, `nOtherGainDB`: `string`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `eHapticLocation`, `nIntensity`, `nGainDB`, `nOtherIntensity`, `nOtherGainDB`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `eHapticLocation` | `EControllerHapticLocation` |
| `nIntensity` | `number` |
| `nGainDB` | `string` |
| `nOtherIntensity` | `number` |
| `nOtherGainDB` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2875](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2875)

___

### TriggerVibration

• **TriggerVibration**: (`inputHandle`: `bigint`, `usLeftSpeed`: `number`, `usRightSpeed`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `usLeftSpeed`, `usRightSpeed`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `usLeftSpeed` | `number` |
| `usRightSpeed` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2873](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2873)

___

### TriggerVibrationExtended

• **TriggerVibrationExtended**: (`inputHandle`: `bigint`, `usLeftSpeed`: `number`, `usRightSpeed`: `number`, `usLeftTriggerSpeed`: `number`, `usRightTriggerSpeed`: `number`) => `undefined`

#### Type declaration

▸ (`inputHandle`, `usLeftSpeed`, `usRightSpeed`, `usLeftTriggerSpeed`, `usRightTriggerSpeed`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `inputHandle` | `bigint` |
| `usLeftSpeed` | `number` |
| `usRightSpeed` | `number` |
| `usLeftTriggerSpeed` | `number` |
| `usRightTriggerSpeed` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2874](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2874)
