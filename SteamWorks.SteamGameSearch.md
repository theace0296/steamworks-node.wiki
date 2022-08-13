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

[index.d.ts:2241](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2241)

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

[index.d.ts:2238](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2238)

___

### CancelRequestPlayersForGame

• **CancelRequestPlayersForGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2249](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2249)

___

### DeclineGame

• **DeclineGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2242](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2242)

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

[index.d.ts:2251](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2251)

___

### EndGameSearch

• **EndGameSearch**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2244](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2244)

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

[index.d.ts:2248](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2248)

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

[index.d.ts:2247](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2247)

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

[index.d.ts:2243](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2243)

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

[index.d.ts:2240](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2240)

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

[index.d.ts:2239](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2239)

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

[index.d.ts:2246](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2246)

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

[index.d.ts:2245](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2245)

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

[index.d.ts:2250](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2250)
