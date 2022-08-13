# Interface: SteamHTMLSurface

[SteamWorksNamespace](../wiki/SteamWorks).SteamHTMLSurface

## Table of contents

### Properties

- [AddHeader](../wiki/SteamWorks.SteamHTMLSurface#addheader)
- [AllowStartRequest](../wiki/SteamWorks.SteamHTMLSurface#allowstartrequest)
- [CopyToClipboard](../wiki/SteamWorks.SteamHTMLSurface#copytoclipboard)
- [CreateBrowser](../wiki/SteamWorks.SteamHTMLSurface#createbrowser)
- [ExecuteJavascript](../wiki/SteamWorks.SteamHTMLSurface#executejavascript)
- [FileLoadDialogResponse](../wiki/SteamWorks.SteamHTMLSurface#fileloaddialogresponse)
- [Find](../wiki/SteamWorks.SteamHTMLSurface#find)
- [GetLinkAtPosition](../wiki/SteamWorks.SteamHTMLSurface#getlinkatposition)
- [GoBack](../wiki/SteamWorks.SteamHTMLSurface#goback)
- [GoForward](../wiki/SteamWorks.SteamHTMLSurface#goforward)
- [Init](../wiki/SteamWorks.SteamHTMLSurface#init)
- [JSDialogResponse](../wiki/SteamWorks.SteamHTMLSurface#jsdialogresponse)
- [KeyChar](../wiki/SteamWorks.SteamHTMLSurface#keychar)
- [KeyDown](../wiki/SteamWorks.SteamHTMLSurface#keydown)
- [KeyUp](../wiki/SteamWorks.SteamHTMLSurface#keyup)
- [LoadURL](../wiki/SteamWorks.SteamHTMLSurface#loadurl)
- [MouseDoubleClick](../wiki/SteamWorks.SteamHTMLSurface#mousedoubleclick)
- [MouseDown](../wiki/SteamWorks.SteamHTMLSurface#mousedown)
- [MouseMove](../wiki/SteamWorks.SteamHTMLSurface#mousemove)
- [MouseUp](../wiki/SteamWorks.SteamHTMLSurface#mouseup)
- [MouseWheel](../wiki/SteamWorks.SteamHTMLSurface#mousewheel)
- [OpenDeveloperTools](../wiki/SteamWorks.SteamHTMLSurface#opendevelopertools)
- [PasteFromClipboard](../wiki/SteamWorks.SteamHTMLSurface#pastefromclipboard)
- [Reload](../wiki/SteamWorks.SteamHTMLSurface#reload)
- [RemoveBrowser](../wiki/SteamWorks.SteamHTMLSurface#removebrowser)
- [SetBackgroundMode](../wiki/SteamWorks.SteamHTMLSurface#setbackgroundmode)
- [SetCookie](../wiki/SteamWorks.SteamHTMLSurface#setcookie)
- [SetDPIScalingFactor](../wiki/SteamWorks.SteamHTMLSurface#setdpiscalingfactor)
- [SetHorizontalScroll](../wiki/SteamWorks.SteamHTMLSurface#sethorizontalscroll)
- [SetKeyFocus](../wiki/SteamWorks.SteamHTMLSurface#setkeyfocus)
- [SetPageScaleFactor](../wiki/SteamWorks.SteamHTMLSurface#setpagescalefactor)
- [SetSize](../wiki/SteamWorks.SteamHTMLSurface#setsize)
- [SetVerticalScroll](../wiki/SteamWorks.SteamHTMLSurface#setverticalscroll)
- [Shutdown](../wiki/SteamWorks.SteamHTMLSurface#shutdown)
- [StopFind](../wiki/SteamWorks.SteamHTMLSurface#stopfind)
- [StopLoad](../wiki/SteamWorks.SteamHTMLSurface#stopload)
- [ViewSource](../wiki/SteamWorks.SteamHTMLSurface#viewsource)

## Properties

### AddHeader

• **AddHeader**: (`unBrowserHandle`: `number`, `pchKey`: `string`, `pchValue`: `string`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `pchKey`, `pchValue`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2648](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2648)

___

### AllowStartRequest

• **AllowStartRequest**: (`unBrowserHandle`: `number`, `bAllowed`: `boolean`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `bAllowed`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `bAllowed` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2672](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2672)

___

### CopyToClipboard

• **CopyToClipboard**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2662](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2662)

___

### CreateBrowser

• **CreateBrowser**: (`pchUserAgent`: `string`, `pchUserCSS`: `string`) => `Promise`<{ `unBrowserHandle`: `number`  }\>

#### Type declaration

▸ (`pchUserAgent`, `pchUserCSS`): `Promise`<{ `unBrowserHandle`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchUserAgent` | `string` |
| `pchUserCSS` | `string` |

##### Returns

`Promise`<{ `unBrowserHandle`: `number`  }\>

#### Defined in

[index.d.ts:2640](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2640)

___

### ExecuteJavascript

• **ExecuteJavascript**: (`unBrowserHandle`: `number`, `pchScript`: `string`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `pchScript`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `pchScript` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2649](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2649)

___

### FileLoadDialogResponse

• **FileLoadDialogResponse**: (`unBrowserHandle`: `number`, `pchSelectedFiles`: `unknown`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `pchSelectedFiles`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `pchSelectedFiles` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2674](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2674)

___

### Find

• **Find**: (`unBrowserHandle`: `number`, `pchSearchStr`: `string`, `bCurrentlyInFind`: `boolean`, `bReverse`: `boolean`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `pchSearchStr`, `bCurrentlyInFind`, `bReverse`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `pchSearchStr` | `string` |
| `bCurrentlyInFind` | `boolean` |
| `bReverse` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2664](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2664)

___

### GetLinkAtPosition

• **GetLinkAtPosition**: (`unBrowserHandle`: `number`, `x`: `number`, `y`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `x`, `y`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `x` | `number` |
| `y` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2666](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2666)

___

### GoBack

• **GoBack**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2646](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2646)

___

### GoForward

• **GoForward**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2647](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2647)

___

### Init

• **Init**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2638](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2638)

___

### JSDialogResponse

• **JSDialogResponse**: (`unBrowserHandle`: `number`, `bResult`: `boolean`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `bResult`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `bResult` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2673](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2673)

___

### KeyChar

• **KeyChar**: (`unBrowserHandle`: `number`, `cUnicodeChar`: `number`, `eHTMLKeyModifiers`: `unknown`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `cUnicodeChar`, `eHTMLKeyModifiers`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `cUnicodeChar` | `number` |
| `eHTMLKeyModifiers` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2657](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2657)

___

### KeyDown

• **KeyDown**: (`unBrowserHandle`: `number`, `nNativeKeyCode`: `number`, `eHTMLKeyModifiers`: `unknown`, `bIsSystemKey`: `boolean`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `nNativeKeyCode`, `eHTMLKeyModifiers`, `bIsSystemKey`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `nNativeKeyCode` | `number` |
| `eHTMLKeyModifiers` | `unknown` |
| `bIsSystemKey` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2655](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2655)

___

### KeyUp

• **KeyUp**: (`unBrowserHandle`: `number`, `nNativeKeyCode`: `number`, `eHTMLKeyModifiers`: `unknown`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `nNativeKeyCode`, `eHTMLKeyModifiers`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `nNativeKeyCode` | `number` |
| `eHTMLKeyModifiers` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2656](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2656)

___

### LoadURL

• **LoadURL**: (`unBrowserHandle`: `number`, `pchURL`: `string`, `pchPostData`: `string`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `pchURL`, `pchPostData`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `pchURL` | `string` |
| `pchPostData` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2642](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2642)

___

### MouseDoubleClick

• **MouseDoubleClick**: (`unBrowserHandle`: `number`, `eMouseButton`: `unknown`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `eMouseButton`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `eMouseButton` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2652](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2652)

___

### MouseDown

• **MouseDown**: (`unBrowserHandle`: `number`, `eMouseButton`: `unknown`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `eMouseButton`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `eMouseButton` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2651](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2651)

___

### MouseMove

• **MouseMove**: (`unBrowserHandle`: `number`, `x`: `number`, `y`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `x`, `y`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `x` | `number` |
| `y` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2653](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2653)

___

### MouseUp

• **MouseUp**: (`unBrowserHandle`: `number`, `eMouseButton`: `unknown`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `eMouseButton`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `eMouseButton` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2650](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2650)

___

### MouseWheel

• **MouseWheel**: (`unBrowserHandle`: `number`, `nDelta`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `nDelta`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `nDelta` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2654](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2654)

___

### OpenDeveloperTools

• **OpenDeveloperTools**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2671](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2671)

___

### PasteFromClipboard

• **PasteFromClipboard**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2663](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2663)

___

### Reload

• **Reload**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2645](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2645)

___

### RemoveBrowser

• **RemoveBrowser**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2641](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2641)

___

### SetBackgroundMode

• **SetBackgroundMode**: (`unBrowserHandle`: `number`, `bBackgroundMode`: `boolean`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `bBackgroundMode`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `bBackgroundMode` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2669](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2669)

___

### SetCookie

• **SetCookie**: (`pchHostname`: `string`, `pchKey`: `string`, `pchValue`: `string`, `pchPath`: `string`, `nExpires`: `number`, `bSecure`: `boolean`, `bHTTPOnly`: `boolean`) => `undefined`

#### Type declaration

▸ (`pchHostname`, `pchKey`, `pchValue`, `pchPath`, `nExpires`, `bSecure`, `bHTTPOnly`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchHostname` | `string` |
| `pchKey` | `string` |
| `pchValue` | `string` |
| `pchPath` | `string` |
| `nExpires` | `number` |
| `bSecure` | `boolean` |
| `bHTTPOnly` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2667](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2667)

___

### SetDPIScalingFactor

• **SetDPIScalingFactor**: (`unBrowserHandle`: `number`, `flDPIScaling`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `flDPIScaling`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `flDPIScaling` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2670](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2670)

___

### SetHorizontalScroll

• **SetHorizontalScroll**: (`unBrowserHandle`: `number`, `nAbsolutePixelScroll`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `nAbsolutePixelScroll`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `nAbsolutePixelScroll` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2658](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2658)

___

### SetKeyFocus

• **SetKeyFocus**: (`unBrowserHandle`: `number`, `bHasKeyFocus`: `boolean`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `bHasKeyFocus`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `bHasKeyFocus` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2660](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2660)

___

### SetPageScaleFactor

• **SetPageScaleFactor**: (`unBrowserHandle`: `number`, `flZoom`: `number`, `nPointX`: `number`, `nPointY`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `flZoom`, `nPointX`, `nPointY`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `flZoom` | `number` |
| `nPointX` | `number` |
| `nPointY` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2668](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2668)

___

### SetSize

• **SetSize**: (`unBrowserHandle`: `number`, `unWidth`: `number`, `unHeight`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `unWidth`, `unHeight`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `unWidth` | `number` |
| `unHeight` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2643](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2643)

___

### SetVerticalScroll

• **SetVerticalScroll**: (`unBrowserHandle`: `number`, `nAbsolutePixelScroll`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`, `nAbsolutePixelScroll`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |
| `nAbsolutePixelScroll` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2659](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2659)

___

### Shutdown

• **Shutdown**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2639](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2639)

___

### StopFind

• **StopFind**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2665](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2665)

___

### StopLoad

• **StopLoad**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2644](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2644)

___

### ViewSource

• **ViewSource**: (`unBrowserHandle`: `number`) => `undefined`

#### Type declaration

▸ (`unBrowserHandle`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unBrowserHandle` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2661](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2661)
