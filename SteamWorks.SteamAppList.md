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

[index.d.ts:2635](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2635)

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

[index.d.ts:2634](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2634)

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

[index.d.ts:2633](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2633)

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

[index.d.ts:2632](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2632)

___

### GetNumInstalledApps

• **GetNumInstalledApps**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2631](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2631)
