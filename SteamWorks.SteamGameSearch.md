# Interface: SteamGameSearch

[SteamWorksNamespace](../wiki/SteamWorks).SteamGameSearch

## Table of contents

### Properties

- [AcceptGame](../wiki/SteamWorks.SteamGameSearch#acceptgame)
- [AddGameSearchParams](../wiki/SteamWorks.SteamGameSearch#addgamesearchparams)
- [CancelRequestPlayersForGame](../wiki/SteamWorks.SteamGameSearch#cancelrequestplayersforgame)
- [DeclineGame](../wiki/SteamWorks.SteamGameSearch#declinegame)
- [EndGame](../wiki/SteamWorks.SteamGameSearch#endgame)
- [EndGameSearch](../wiki/SteamWorks.SteamGameSearch#endgamesearch)
- [HostConfirmGameStart](../wiki/SteamWorks.SteamGameSearch#hostconfirmgamestart)
- [RequestPlayersForGame](../wiki/SteamWorks.SteamGameSearch#requestplayersforgame)
- [RetrieveConnectionDetails](../wiki/SteamWorks.SteamGameSearch#retrieveconnectiondetails)
- [SearchForGameSolo](../wiki/SteamWorks.SteamGameSearch#searchforgamesolo)
- [SearchForGameWithLobby](../wiki/SteamWorks.SteamGameSearch#searchforgamewithlobby)
- [SetConnectionDetails](../wiki/SteamWorks.SteamGameSearch#setconnectiondetails)
- [SetGameHostParams](../wiki/SteamWorks.SteamGameSearch#setgamehostparams)
- [SubmitPlayerResult](../wiki/SteamWorks.SteamGameSearch#submitplayerresult)

## Properties

### AcceptGame

• **AcceptGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2356](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2356)

___

### AddGameSearchParams

• **AddGameSearchParams**: (`pchKeyToFind`: `string`, `pchValuesToFind`: `string`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`pchKeyToFind`, `pchValuesToFind`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchKeyToFind` | `string` |
| `pchValuesToFind` | `string` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2353](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2353)

___

### CancelRequestPlayersForGame

• **CancelRequestPlayersForGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2364](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2364)

___

### DeclineGame

• **DeclineGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2357](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2357)

___

### EndGame

• **EndGame**: (`ullUniqueGameID`: `bigint`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`ullUniqueGameID`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ullUniqueGameID` | `bigint` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2366](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2366)

___

### EndGameSearch

• **EndGameSearch**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2359](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2359)

___

### HostConfirmGameStart

• **HostConfirmGameStart**: (`ullUniqueGameID`: `bigint`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`ullUniqueGameID`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ullUniqueGameID` | `bigint` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2363](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2363)

___

### RequestPlayersForGame

• **RequestPlayersForGame**: (`nPlayerMin`: `number`, `nPlayerMax`: `number`, `nMaxTeamSize`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`nPlayerMin`, `nPlayerMax`, `nMaxTeamSize`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPlayerMin` | `number` |
| `nPlayerMax` | `number` |
| `nMaxTeamSize` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2362](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2362)

___

### RetrieveConnectionDetails

• **RetrieveConnectionDetails**: (`steamIDHost`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `pchConnectionDetails`: `string`, `cubConnectionDetails`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`steamIDHost`, `pchConnectionDetails`, `cubConnectionDetails`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDHost` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `pchConnectionDetails` | `string` |
| `cubConnectionDetails` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2358](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2358)

___

### SearchForGameSolo

• **SearchForGameSolo**: (`nPlayerMin`: `number`, `nPlayerMax`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`nPlayerMin`, `nPlayerMax`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPlayerMin` | `number` |
| `nPlayerMax` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2355](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2355)

___

### SearchForGameWithLobby

• **SearchForGameWithLobby**: (`steamIDLobby`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `nPlayerMin`: `number`, `nPlayerMax`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`steamIDLobby`, `nPlayerMin`, `nPlayerMax`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `nPlayerMin` | `number` |
| `nPlayerMax` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2354](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2354)

___

### SetConnectionDetails

• **SetConnectionDetails**: (`pchConnectionDetails`: `string`, `cubConnectionDetails`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`pchConnectionDetails`, `cubConnectionDetails`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchConnectionDetails` | `string` |
| `cubConnectionDetails` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2361](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2361)

___

### SetGameHostParams

• **SetGameHostParams**: (`pchKey`: `string`, `pchValue`: `string`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`pchKey`, `pchValue`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2360](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2360)

___

### SubmitPlayerResult

• **SubmitPlayerResult**: (`ullUniqueGameID`: `bigint`, `steamIDPlayer`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `EPlayerResult`: `EPlayerResult_t`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`ullUniqueGameID`, `steamIDPlayer`, `EPlayerResult`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ullUniqueGameID` | `bigint` |
| `steamIDPlayer` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `EPlayerResult` | `EPlayerResult_t` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2365](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2365)
