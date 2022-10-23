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

[index.d.ts:2332](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2332)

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

[index.d.ts:2329](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2329)

___

### CancelRequestPlayersForGame

• **CancelRequestPlayersForGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2340](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2340)

___

### DeclineGame

• **DeclineGame**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2333](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2333)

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

[index.d.ts:2342](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2342)

___

### EndGameSearch

• **EndGameSearch**: () => `EGameSearchErrorCode_t`

#### Type declaration

▸ (): `EGameSearchErrorCode_t`

##### Returns

`EGameSearchErrorCode_t`

#### Defined in

[index.d.ts:2335](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2335)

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

[index.d.ts:2339](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2339)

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

[index.d.ts:2338](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2338)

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

[index.d.ts:2334](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2334)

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

[index.d.ts:2331](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2331)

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

[index.d.ts:2330](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2330)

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

[index.d.ts:2337](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2337)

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

[index.d.ts:2336](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2336)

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

[index.d.ts:2341](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2341)
