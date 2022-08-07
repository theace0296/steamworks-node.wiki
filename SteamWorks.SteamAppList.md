# Interface: SteamAppList

[SteamWorksNamespace](../wiki/SteamWorks).SteamAppList

## Table of contents

### Properties

- [GetAppBuildId](../wiki/SteamWorks.SteamAppList#getappbuildid)
- [GetAppInstallDir](../wiki/SteamWorks.SteamAppList#getappinstalldir)
- [GetAppName](../wiki/SteamWorks.SteamAppList#getappname)
- [GetInstalledApps](../wiki/SteamWorks.SteamAppList#getinstalledapps)
- [GetNumInstalledApps](../wiki/SteamWorks.SteamAppList#getnuminstalledapps)

## Properties

### GetAppBuildId

• **GetAppBuildId**: (`nAppID`: `number`) => `number`

#### Type declaration

▸ (`nAppID`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2605](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2605)

___

### GetAppInstallDir

• **GetAppInstallDir**: (`nAppID`: `number`, `pchDirectory`: `string`, `cchNameMax`: `number`) => `number`

#### Type declaration

▸ (`nAppID`, `pchDirectory`, `cchNameMax`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |
| `pchDirectory` | `string` |
| `cchNameMax` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2604](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2604)

___

### GetAppName

• **GetAppName**: (`nAppID`: `number`, `pchName`: `string`, `cchNameMax`: `number`) => `number`

#### Type declaration

▸ (`nAppID`, `pchName`, `cchNameMax`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppID` | `number` |
| `pchName` | `string` |
| `cchNameMax` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2603](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2603)

___

### GetInstalledApps

• **GetInstalledApps**: (`unMaxAppIDs`: `number`) => `number`

#### Type declaration

▸ (`unMaxAppIDs`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unMaxAppIDs` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2602](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2602)

___

### GetNumInstalledApps

• **GetNumInstalledApps**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2601](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2601)
