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

[index.d.ts:2342](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2342)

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

[index.d.ts:2350](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2350)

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

[index.d.ts:2345](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2345)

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

[index.d.ts:2341](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2341)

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

[index.d.ts:2344](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2344)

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

[index.d.ts:2347](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2347)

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

[index.d.ts:2348](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2348)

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

[index.d.ts:2343](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2343)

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

[index.d.ts:2346](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2346)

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

[index.d.ts:2340](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2340)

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

[index.d.ts:2337](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2337)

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

[index.d.ts:2336](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2336)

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

[index.d.ts:2338](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2338)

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

[index.d.ts:2334](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2334)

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

[index.d.ts:2335](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2335)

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

[index.d.ts:2339](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2339)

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

[index.d.ts:2349](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2349)
