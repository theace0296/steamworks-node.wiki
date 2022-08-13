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

[index.d.ts:2227](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2227)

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

[index.d.ts:2235](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2235)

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

[index.d.ts:2230](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2230)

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

[index.d.ts:2226](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2226)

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

[index.d.ts:2229](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2229)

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

[index.d.ts:2232](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2232)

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

[index.d.ts:2233](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2233)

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

[index.d.ts:2228](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2228)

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

[index.d.ts:2231](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2231)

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

[index.d.ts:2225](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2225)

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

[index.d.ts:2222](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2222)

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

[index.d.ts:2221](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2221)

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

[index.d.ts:2223](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2223)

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

[index.d.ts:2219](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2219)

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

[index.d.ts:2220](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2220)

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

[index.d.ts:2224](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2224)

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

[index.d.ts:2234](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2234)
