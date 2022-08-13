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

[index.d.ts:2427](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2427)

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

[index.d.ts:2434](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2434)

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

[index.d.ts:2429](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2429)

___

### IsScreenshotsHooked

• **IsScreenshotsHooked**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2433](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2433)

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

[index.d.ts:2430](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2430)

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

[index.d.ts:2432](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2432)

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

[index.d.ts:2431](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2431)

___

### TriggerScreenshot

• **TriggerScreenshot**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2428](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2428)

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

[index.d.ts:2426](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2426)
