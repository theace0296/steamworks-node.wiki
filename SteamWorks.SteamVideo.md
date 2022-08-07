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

[index.d.ts:2686](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2686)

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

[index.d.ts:2687](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2687)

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

[index.d.ts:2684](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2684)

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

[index.d.ts:2685](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2685)
