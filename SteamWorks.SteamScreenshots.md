# Interface: SteamScreenshots

[SteamWorksNamespace](../wiki/SteamWorks).SteamScreenshots

## Table of contents

### Properties

- [AddScreenshotToLibrary](../wiki/SteamWorks.SteamScreenshots#addscreenshottolibrary)
- [AddVRScreenshotToLibrary](../wiki/SteamWorks.SteamScreenshots#addvrscreenshottolibrary)
- [HookScreenshots](../wiki/SteamWorks.SteamScreenshots#hookscreenshots)
- [IsScreenshotsHooked](../wiki/SteamWorks.SteamScreenshots#isscreenshotshooked)
- [SetLocation](../wiki/SteamWorks.SteamScreenshots#setlocation)
- [TagPublishedFile](../wiki/SteamWorks.SteamScreenshots#tagpublishedfile)
- [TagUser](../wiki/SteamWorks.SteamScreenshots#taguser)
- [TriggerScreenshot](../wiki/SteamWorks.SteamScreenshots#triggerscreenshot)
- [WriteScreenshot](../wiki/SteamWorks.SteamScreenshots#writescreenshot)

## Properties

### AddScreenshotToLibrary

• **AddScreenshotToLibrary**: (`pchFilename`: `string`, `pchThumbnailFilename`: `string`, `nWidth`: `number`, `nHeight`: `number`) => `number`

#### Type declaration

▸ (`pchFilename`, `pchThumbnailFilename`, `nWidth`, `nHeight`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFilename` | `string` |
| `pchThumbnailFilename` | `string` |
| `nWidth` | `number` |
| `nHeight` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2542](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2542)

___

### AddVRScreenshotToLibrary

• **AddVRScreenshotToLibrary**: (`eType`: `EVRScreenshotType`, `pchFilename`: `string`, `pchVRFilename`: `string`) => `number`

#### Type declaration

▸ (`eType`, `pchFilename`, `pchVRFilename`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eType` | `EVRScreenshotType` |
| `pchFilename` | `string` |
| `pchVRFilename` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2549](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2549)

___

### HookScreenshots

• **HookScreenshots**: (`bHook`: `boolean`) => `undefined`

#### Type declaration

▸ (`bHook`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bHook` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2544](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2544)

___

### IsScreenshotsHooked

• **IsScreenshotsHooked**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2548](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2548)

___

### SetLocation

• **SetLocation**: (`hScreenshot`: `number`, `pchLocation`: `string`) => `boolean`

#### Type declaration

▸ (`hScreenshot`, `pchLocation`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hScreenshot` | `number` |
| `pchLocation` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2545](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2545)

___

### TagPublishedFile

• **TagPublishedFile**: (`hScreenshot`: `number`, `unPublishedFileID`: `bigint`) => `boolean`

#### Type declaration

▸ (`hScreenshot`, `unPublishedFileID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hScreenshot` | `number` |
| `unPublishedFileID` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2547](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2547)

___

### TagUser

• **TagUser**: (`hScreenshot`: `number`, `steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `boolean`

#### Type declaration

▸ (`hScreenshot`, `steamID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hScreenshot` | `number` |
| `steamID` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2546](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2546)

___

### TriggerScreenshot

• **TriggerScreenshot**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2543](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2543)

___

### WriteScreenshot

• **WriteScreenshot**: (`pubRGB`: `unknown`, `cubRGB`: `number`, `nWidth`: `number`, `nHeight`: `number`) => `number`

#### Type declaration

▸ (`pubRGB`, `cubRGB`, `nWidth`, `nHeight`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pubRGB` | `unknown` |
| `cubRGB` | `number` |
| `nWidth` | `number` |
| `nHeight` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2541](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2541)
