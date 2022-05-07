# Interface: SteamVideo

[Steamworks-Node](../wiki/index).[SteamWorksNamespace](../wiki/index.SteamWorks).SteamVideo

## Table of contents

### Properties

- [GetOPFSettings](../wiki/index.SteamWorks.SteamVideo#getopfsettings)
- [GetOPFStringForApp](../wiki/index.SteamWorks.SteamVideo#getopfstringforapp)
- [GetVideoURL](../wiki/index.SteamWorks.SteamVideo#getvideourl)
- [IsBroadcasting](../wiki/index.SteamWorks.SteamVideo#isbroadcasting)

## Properties

### GetOPFSettings

• **GetOPFSettings**: (`unVideoAppID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_unVideoAppID`: `number`  }\>

#### Type declaration

▸ (`unVideoAppID`): `Promise`<{ `m_eResult`: `EResult` ; `m_unVideoAppID`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unVideoAppID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_unVideoAppID`: `number`  }\>

#### Defined in

[index.d.ts:1105](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L1105)

___

### GetOPFStringForApp

• **GetOPFStringForApp**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:1106](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L1106)

___

### GetVideoURL

• **GetVideoURL**: (`unVideoAppID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_rgchURL`: `string` ; `m_unVideoAppID`: `number`  }\>

#### Type declaration

▸ (`unVideoAppID`): `Promise`<{ `m_eResult`: `EResult` ; `m_rgchURL`: `string` ; `m_unVideoAppID`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unVideoAppID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_rgchURL`: `string` ; `m_unVideoAppID`: `number`  }\>

#### Defined in

[index.d.ts:1103](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L1103)

___

### IsBroadcasting

• **IsBroadcasting**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:1104](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L1104)
