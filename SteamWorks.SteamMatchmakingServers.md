# Interface: SteamMatchmakingServers

[SteamWorksNamespace](../wiki/SteamWorks).SteamMatchmakingServers

## Table of contents

### Properties

- [CancelQuery](../wiki/SteamWorks.SteamMatchmakingServers#cancelquery)
- [CancelServerQuery](../wiki/SteamWorks.SteamMatchmakingServers#cancelserverquery)
- [GetServerCount](../wiki/SteamWorks.SteamMatchmakingServers#getservercount)
- [GetServerDetails](../wiki/SteamWorks.SteamMatchmakingServers#getserverdetails)
- [IsRefreshing](../wiki/SteamWorks.SteamMatchmakingServers#isrefreshing)
- [PingServer](../wiki/SteamWorks.SteamMatchmakingServers#pingserver)
- [PlayerDetails](../wiki/SteamWorks.SteamMatchmakingServers#playerdetails)
- [RefreshQuery](../wiki/SteamWorks.SteamMatchmakingServers#refreshquery)
- [RefreshServer](../wiki/SteamWorks.SteamMatchmakingServers#refreshserver)
- [ReleaseRequest](../wiki/SteamWorks.SteamMatchmakingServers#releaserequest)
- [RequestFavoritesServerList](../wiki/SteamWorks.SteamMatchmakingServers#requestfavoritesserverlist)
- [RequestFriendsServerList](../wiki/SteamWorks.SteamMatchmakingServers#requestfriendsserverlist)
- [RequestHistoryServerList](../wiki/SteamWorks.SteamMatchmakingServers#requesthistoryserverlist)
- [RequestInternetServerList](../wiki/SteamWorks.SteamMatchmakingServers#requestinternetserverlist)
- [RequestLANServerList](../wiki/SteamWorks.SteamMatchmakingServers#requestlanserverlist)
- [RequestSpectatorServerList](../wiki/SteamWorks.SteamMatchmakingServers#requestspectatorserverlist)
- [ServerRules](../wiki/SteamWorks.SteamMatchmakingServers#serverrules)

## Properties

### CancelQuery

• **CancelQuery**: (`hRequest`: `unknown`) => `undefined`

#### Type declaration

▸ (`hRequest`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2198](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2198)

___

### CancelServerQuery

• **CancelServerQuery**: (`hServerQuery`: `number`) => `undefined`

#### Type declaration

▸ (`hServerQuery`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hServerQuery` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2206](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2206)

___

### GetServerCount

• **GetServerCount**: (`hRequest`: `unknown`) => `number`

#### Type declaration

▸ (`hRequest`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2201](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2201)

___

### GetServerDetails

• **GetServerDetails**: (`hRequest`: `unknown`, `iServer`: `number`) => `gameserveritem_t`

#### Type declaration

▸ (`hRequest`, `iServer`): `gameserveritem_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `unknown` |
| `iServer` | `number` |

##### Returns

`gameserveritem_t`

#### Defined in

[index.d.ts:2197](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2197)

___

### IsRefreshing

• **IsRefreshing**: (`hRequest`: `unknown`) => `boolean`

#### Type declaration

▸ (`hRequest`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2200](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2200)

___

### PingServer

• **PingServer**: (`unIP`: `number`, `usPort`: `number`, `pRequestServersResponse`: `unknown`) => `number`

#### Type declaration

▸ (`unIP`, `usPort`, `pRequestServersResponse`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unIP` | `number` |
| `usPort` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2203](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2203)

___

### PlayerDetails

• **PlayerDetails**: (`unIP`: `number`, `usPort`: `number`, `pRequestServersResponse`: `unknown`) => `number`

#### Type declaration

▸ (`unIP`, `usPort`, `pRequestServersResponse`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unIP` | `number` |
| `usPort` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2204](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2204)

___

### RefreshQuery

• **RefreshQuery**: (`hRequest`: `unknown`) => `undefined`

#### Type declaration

▸ (`hRequest`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2199](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2199)

___

### RefreshServer

• **RefreshServer**: (`hRequest`: `unknown`, `iServer`: `number`) => `undefined`

#### Type declaration

▸ (`hRequest`, `iServer`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `unknown` |
| `iServer` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2202](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2202)

___

### ReleaseRequest

• **ReleaseRequest**: (`hServerListRequest`: `unknown`) => `undefined`

#### Type declaration

▸ (`hServerListRequest`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hServerListRequest` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2196](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2196)

___

### RequestFavoritesServerList

• **RequestFavoritesServerList**: (`iApp`: `number`, `ppchFilters`: `unknown`, `nFilters`: `number`, `pRequestServersResponse`: `unknown`) => `unknown`

#### Type declaration

▸ (`iApp`, `ppchFilters`, `nFilters`, `pRequestServersResponse`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iApp` | `number` |
| `ppchFilters` | `unknown` |
| `nFilters` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2193](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2193)

___

### RequestFriendsServerList

• **RequestFriendsServerList**: (`iApp`: `number`, `ppchFilters`: `unknown`, `nFilters`: `number`, `pRequestServersResponse`: `unknown`) => `unknown`

#### Type declaration

▸ (`iApp`, `ppchFilters`, `nFilters`, `pRequestServersResponse`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iApp` | `number` |
| `ppchFilters` | `unknown` |
| `nFilters` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2192](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2192)

___

### RequestHistoryServerList

• **RequestHistoryServerList**: (`iApp`: `number`, `ppchFilters`: `unknown`, `nFilters`: `number`, `pRequestServersResponse`: `unknown`) => `unknown`

#### Type declaration

▸ (`iApp`, `ppchFilters`, `nFilters`, `pRequestServersResponse`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iApp` | `number` |
| `ppchFilters` | `unknown` |
| `nFilters` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2194](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2194)

___

### RequestInternetServerList

• **RequestInternetServerList**: (`iApp`: `number`, `ppchFilters`: `unknown`, `nFilters`: `number`, `pRequestServersResponse`: `unknown`) => `unknown`

#### Type declaration

▸ (`iApp`, `ppchFilters`, `nFilters`, `pRequestServersResponse`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iApp` | `number` |
| `ppchFilters` | `unknown` |
| `nFilters` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2190](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2190)

___

### RequestLANServerList

• **RequestLANServerList**: (`iApp`: `number`, `pRequestServersResponse`: `unknown`) => `unknown`

#### Type declaration

▸ (`iApp`, `pRequestServersResponse`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iApp` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2191](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2191)

___

### RequestSpectatorServerList

• **RequestSpectatorServerList**: (`iApp`: `number`, `ppchFilters`: `unknown`, `nFilters`: `number`, `pRequestServersResponse`: `unknown`) => `unknown`

#### Type declaration

▸ (`iApp`, `ppchFilters`, `nFilters`, `pRequestServersResponse`): `unknown`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iApp` | `number` |
| `ppchFilters` | `unknown` |
| `nFilters` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`unknown`

#### Defined in

[index.d.ts:2195](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2195)

___

### ServerRules

• **ServerRules**: (`unIP`: `number`, `usPort`: `number`, `pRequestServersResponse`: `unknown`) => `number`

#### Type declaration

▸ (`unIP`, `usPort`, `pRequestServersResponse`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unIP` | `number` |
| `usPort` | `number` |
| `pRequestServersResponse` | `unknown` |

##### Returns

`number`

#### Defined in

[index.d.ts:2205](https://github.com/theace0296/steamworks-node/blob/89c5658/index.d.ts#L2205)
