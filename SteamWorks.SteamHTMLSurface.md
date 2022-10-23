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

[index.d.ts:2763](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2763)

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

[index.d.ts:2787](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2787)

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

[index.d.ts:2777](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2777)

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

[index.d.ts:2755](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2755)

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

[index.d.ts:2764](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2764)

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

[index.d.ts:2789](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2789)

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

[index.d.ts:2779](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2779)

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

[index.d.ts:2781](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2781)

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

[index.d.ts:2761](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2761)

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

[index.d.ts:2762](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2762)

___

### Init

• **Init**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2753](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2753)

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

[index.d.ts:2788](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2788)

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

[index.d.ts:2772](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2772)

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

[index.d.ts:2770](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2770)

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

[index.d.ts:2771](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2771)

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

[index.d.ts:2757](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2757)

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

[index.d.ts:2767](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2767)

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

[index.d.ts:2766](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2766)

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

[index.d.ts:2768](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2768)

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

[index.d.ts:2765](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2765)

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

[index.d.ts:2769](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2769)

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

[index.d.ts:2786](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2786)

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

[index.d.ts:2778](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2778)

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

[index.d.ts:2760](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2760)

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

[index.d.ts:2756](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2756)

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

[index.d.ts:2784](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2784)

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

[index.d.ts:2782](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2782)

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

[index.d.ts:2785](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2785)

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

[index.d.ts:2773](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2773)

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

[index.d.ts:2775](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2775)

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

[index.d.ts:2783](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2783)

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

[index.d.ts:2758](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2758)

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

[index.d.ts:2774](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2774)

___

### Shutdown

• **Shutdown**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2754](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2754)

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

[index.d.ts:2780](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2780)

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

[index.d.ts:2759](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2759)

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

[index.d.ts:2776](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2776)
