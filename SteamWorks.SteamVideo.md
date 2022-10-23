# Interface: SteamVideo

[SteamWorksNamespace](../wiki/SteamWorks).SteamVideo

## Table of contents

### Properties

- [GetOPFSettings](../wiki/SteamWorks.SteamVideo#getopfsettings)
- [GetOPFStringForApp](../wiki/SteamWorks.SteamVideo#getopfstringforapp)
- [GetVideoURL](../wiki/SteamWorks.SteamVideo#getvideourl)
- [IsBroadcasting](../wiki/SteamWorks.SteamVideo#isbroadcasting)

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

[index.d.ts:2807](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2807)

___

### GetOPFStringForApp

• **GetOPFStringForApp**: (`unVideoAppID`: `number`, `pchBuffer`: `string`, `pnBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`unVideoAppID`, `pchBuffer`, `pnBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unVideoAppID` | `number` |
| `pchBuffer` | `string` |
| `pnBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2808](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2808)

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

[index.d.ts:2805](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2805)

___

### IsBroadcasting

• **IsBroadcasting**: (`pnNumViewers`: `number`) => `boolean`

#### Type declaration

▸ (`pnNumViewers`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pnNumViewers` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2806](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2806)
