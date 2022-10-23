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

[index.d.ts:2318](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2318)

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

[index.d.ts:2326](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2326)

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

[index.d.ts:2321](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2321)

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

[index.d.ts:2317](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2317)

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

[index.d.ts:2320](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2320)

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

[index.d.ts:2323](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2323)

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

[index.d.ts:2324](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2324)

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

[index.d.ts:2319](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2319)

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

[index.d.ts:2322](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2322)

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

[index.d.ts:2316](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2316)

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

[index.d.ts:2313](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2313)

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

[index.d.ts:2312](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2312)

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

[index.d.ts:2314](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2314)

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

[index.d.ts:2310](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2310)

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

[index.d.ts:2311](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2311)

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

[index.d.ts:2315](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2315)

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

[index.d.ts:2325](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2325)
