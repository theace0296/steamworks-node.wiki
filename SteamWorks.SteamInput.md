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

[index.d.ts:2829](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2829)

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

[index.d.ts:2831](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2831)

___

### BNewDataAvailable

• **BNewDataAvailable**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2824](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2824)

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

[index.d.ts:2823](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2823)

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

[index.d.ts:2832](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2832)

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

[index.d.ts:2833](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2833)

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

[index.d.ts:2827](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2827)

___

### EnableDeviceCallbacks

• **EnableDeviceCallbacks**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2826](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2826)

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

[index.d.ts:2861](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2861)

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

[index.d.ts:2828](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2828)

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

[index.d.ts:2834](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2834)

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

[index.d.ts:2840](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2840)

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

[index.d.ts:2839](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2839)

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

[index.d.ts:2841](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2841)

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

[index.d.ts:2825](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2825)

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

[index.d.ts:2857](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2857)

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

[index.d.ts:2830](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2830)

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

[index.d.ts:2863](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2863)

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

[index.d.ts:2836](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2836)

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

[index.d.ts:2835](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2835)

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

[index.d.ts:2837](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2837)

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

[index.d.ts:2858](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2858)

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

[index.d.ts:2844](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2844)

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

[index.d.ts:2860](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2860)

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

[index.d.ts:2842](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2842)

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

[index.d.ts:2843](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2843)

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

[index.d.ts:2856](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2856)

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

[index.d.ts:2848](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2848)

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

[index.d.ts:2864](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2864)

___

### GetSessionInputConfigurationSettings

• **GetSessionInputConfigurationSettings**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2865](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2865)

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

[index.d.ts:2845](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2845)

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

[index.d.ts:2846](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2846)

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

[index.d.ts:2838](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2838)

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

[index.d.ts:2859](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2859)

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

[index.d.ts:2819](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2819)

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

[index.d.ts:2853](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2853)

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

[index.d.ts:2854](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2854)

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

[index.d.ts:2822](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2822)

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

[index.d.ts:2866](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2866)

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

[index.d.ts:2821](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2821)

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

[index.d.ts:2852](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2852)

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

[index.d.ts:2855](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2855)

___

### Shutdown

• **Shutdown**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2820](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2820)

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

[index.d.ts:2847](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2847)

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

[index.d.ts:2862](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2862)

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

[index.d.ts:2851](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2851)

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

[index.d.ts:2849](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2849)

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

[index.d.ts:2850](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2850)
