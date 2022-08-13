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

[index.d.ts:2716](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2716)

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

[index.d.ts:2717](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2717)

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

[index.d.ts:2714](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2714)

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

[index.d.ts:2715](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2715)
