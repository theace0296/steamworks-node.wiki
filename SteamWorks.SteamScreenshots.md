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

[index.d.ts:2518](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2518)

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

[index.d.ts:2525](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2525)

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

[index.d.ts:2520](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2520)

___

### IsScreenshotsHooked

• **IsScreenshotsHooked**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2524](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2524)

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

[index.d.ts:2521](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2521)

___

### TagPublishedFile

• **TagPublishedFile**: (`hScreenshot`: `number`, `unPublishedFileID`: `number`) => `boolean`

#### Type declaration

▸ (`hScreenshot`, `unPublishedFileID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hScreenshot` | `number` |
| `unPublishedFileID` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2523](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2523)

___

### TagUser

• **TagUser**: (`hScreenshot`: `number`, `steamID`: `unknown`) => `boolean`

#### Type declaration

▸ (`hScreenshot`, `steamID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hScreenshot` | `number` |
| `steamID` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2522](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2522)

___

### TriggerScreenshot

• **TriggerScreenshot**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2519](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2519)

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

[index.d.ts:2517](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2517)
