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

[index.d.ts:2212](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2212)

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

[index.d.ts:2209](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2209)

___

### CancelRequestPlayersForGame

• **CancelRequestPlayersForGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2220](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2220)

___

### DeclineGame

• **DeclineGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2213](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2213)

___

### EndGame

• **EndGame**: (`ullUniqueGameID`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`ullUniqueGameID`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ullUniqueGameID` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2222](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2222)

___

### EndGameSearch

• **EndGameSearch**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2215](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2215)

___

### HostConfirmGameStart

• **HostConfirmGameStart**: (`ullUniqueGameID`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`ullUniqueGameID`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ullUniqueGameID` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2219](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2219)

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

[index.d.ts:2218](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2218)

___

### RetrieveConnectionDetails

• **RetrieveConnectionDetails**: (`steamIDHost`: `unknown`, `pchConnectionDetails`: `string`, `cubConnectionDetails`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`steamIDHost`, `pchConnectionDetails`, `cubConnectionDetails`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDHost` | `unknown` |
| `pchConnectionDetails` | `string` |
| `cubConnectionDetails` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2214](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2214)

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

[index.d.ts:2211](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2211)

___

### SearchForGameWithLobby

• **SearchForGameWithLobby**: (`steamIDLobby`: `unknown`, `nPlayerMin`: `number`, `nPlayerMax`: `number`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`steamIDLobby`, `nPlayerMin`, `nPlayerMax`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDLobby` | `unknown` |
| `nPlayerMin` | `number` |
| `nPlayerMax` | `number` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2210](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2210)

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

[index.d.ts:2217](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2217)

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

[index.d.ts:2216](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2216)

___

### SubmitPlayerResult

• **SubmitPlayerResult**: (`ullUniqueGameID`: `number`, `steamIDPlayer`: `unknown`, `EPlayerResult`: `EPlayerResult_t`) => `EGameSearchErrorCode_t`

#### Type declaration

▸ (`ullUniqueGameID`, `steamIDPlayer`, `EPlayerResult`): `EGameSearchErrorCode_t`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ullUniqueGameID` | `number` |
| `steamIDPlayer` | `unknown` |
| `EPlayerResult` | `EPlayerResult_t` |

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2221](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2221)
