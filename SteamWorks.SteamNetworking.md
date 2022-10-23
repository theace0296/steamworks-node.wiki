# Interface: SteamNetworking

[SteamWorksNamespace](../wiki/SteamWorks).SteamNetworking

## Table of contents

### Properties

- [AcceptP2PSessionWithUser](../wiki/SteamWorks.SteamNetworking#acceptp2psessionwithuser)
- [AllowP2PPacketRelay](../wiki/SteamWorks.SteamNetworking#allowp2ppacketrelay)
- [CloseP2PChannelWithUser](../wiki/SteamWorks.SteamNetworking#closep2pchannelwithuser)
- [CloseP2PSessionWithUser](../wiki/SteamWorks.SteamNetworking#closep2psessionwithuser)
- [CreateConnectionSocket](../wiki/SteamWorks.SteamNetworking#createconnectionsocket)
- [CreateListenSocket](../wiki/SteamWorks.SteamNetworking#createlistensocket)
- [CreateP2PConnectionSocket](../wiki/SteamWorks.SteamNetworking#createp2pconnectionsocket)
- [DestroyListenSocket](../wiki/SteamWorks.SteamNetworking#destroylistensocket)
- [DestroySocket](../wiki/SteamWorks.SteamNetworking#destroysocket)
- [GetListenSocketInfo](../wiki/SteamWorks.SteamNetworking#getlistensocketinfo)
- [GetMaxPacketSize](../wiki/SteamWorks.SteamNetworking#getmaxpacketsize)
- [GetP2PSessionState](../wiki/SteamWorks.SteamNetworking#getp2psessionstate)
- [GetSocketConnectionType](../wiki/SteamWorks.SteamNetworking#getsocketconnectiontype)
- [GetSocketInfo](../wiki/SteamWorks.SteamNetworking#getsocketinfo)
- [IsDataAvailable](../wiki/SteamWorks.SteamNetworking#isdataavailable)
- [IsDataAvailableOnSocket](../wiki/SteamWorks.SteamNetworking#isdataavailableonsocket)
- [IsP2PPacketAvailable](../wiki/SteamWorks.SteamNetworking#isp2ppacketavailable)
- [ReadP2PPacket](../wiki/SteamWorks.SteamNetworking#readp2ppacket)
- [RetrieveData](../wiki/SteamWorks.SteamNetworking#retrievedata)
- [RetrieveDataFromSocket](../wiki/SteamWorks.SteamNetworking#retrievedatafromsocket)
- [SendDataOnSocket](../wiki/SteamWorks.SteamNetworking#senddataonsocket)
- [SendP2PPacket](../wiki/SteamWorks.SteamNetworking#sendp2ppacket)

## Properties

### AcceptP2PSessionWithUser

• **AcceptP2PSessionWithUser**: (`steamIDRemote`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDRemote`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDRemote` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2435](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2435)

___

### AllowP2PPacketRelay

• **AllowP2PPacketRelay**: (`bAllow`: `boolean`) => `boolean`

#### Type declaration

▸ (`bAllow`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bAllow` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2439](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2439)

___

### CloseP2PChannelWithUser

• **CloseP2PChannelWithUser**: (`steamIDRemote`: `unknown`, `nChannel`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDRemote`, `nChannel`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDRemote` | `unknown` |
| `nChannel` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2437](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2437)

___

### CloseP2PSessionWithUser

• **CloseP2PSessionWithUser**: (`steamIDRemote`: `unknown`) => `boolean`

#### Type declaration

▸ (`steamIDRemote`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDRemote` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2436](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2436)

___

### CreateConnectionSocket

• **CreateConnectionSocket**: (`nIP`: `SteamIPAddress_t`, `nPort`: `number`, `nTimeoutSec`: `number`) => `number`

#### Type declaration

▸ (`nIP`, `nPort`, `nTimeoutSec`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nIP` | `SteamIPAddress_t` |
| `nPort` | `number` |
| `nTimeoutSec` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2442](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2442)

___

### CreateListenSocket

• **CreateListenSocket**: (`nVirtualP2PPort`: `number`, `nIP`: `SteamIPAddress_t`, `nPort`: `number`, `bAllowUseOfPacketRelay`: `boolean`) => `number`

#### Type declaration

▸ (`nVirtualP2PPort`, `nIP`, `nPort`, `bAllowUseOfPacketRelay`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nVirtualP2PPort` | `number` |
| `nIP` | `SteamIPAddress_t` |
| `nPort` | `number` |
| `bAllowUseOfPacketRelay` | `boolean` |

##### Returns

`number`

#### Defined in

[index.d.ts:2440](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2440)

___

### CreateP2PConnectionSocket

• **CreateP2PConnectionSocket**: (`steamIDTarget`: `unknown`, `nVirtualPort`: `number`, `nTimeoutSec`: `number`, `bAllowUseOfPacketRelay`: `boolean`) => `number`

#### Type declaration

▸ (`steamIDTarget`, `nVirtualPort`, `nTimeoutSec`, `bAllowUseOfPacketRelay`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDTarget` | `unknown` |
| `nVirtualPort` | `number` |
| `nTimeoutSec` | `number` |
| `bAllowUseOfPacketRelay` | `boolean` |

##### Returns

`number`

#### Defined in

[index.d.ts:2441](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2441)

___

### DestroyListenSocket

• **DestroyListenSocket**: (`hSocket`: `number`, `bNotifyRemoteEnd`: `boolean`) => `boolean`

#### Type declaration

▸ (`hSocket`, `bNotifyRemoteEnd`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |
| `bNotifyRemoteEnd` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2444](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2444)

___

### DestroySocket

• **DestroySocket**: (`hSocket`: `number`, `bNotifyRemoteEnd`: `boolean`) => `boolean`

#### Type declaration

▸ (`hSocket`, `bNotifyRemoteEnd`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |
| `bNotifyRemoteEnd` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2443](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2443)

___

### GetListenSocketInfo

• **GetListenSocketInfo**: (`hListenSocket`: `number`, `pnIP`: `SteamIPAddress_t`, `pnPort`: `number`) => `boolean`

#### Type declaration

▸ (`hListenSocket`, `pnIP`, `pnPort`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hListenSocket` | `number` |
| `pnIP` | `SteamIPAddress_t` |
| `pnPort` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2451](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2451)

___

### GetMaxPacketSize

• **GetMaxPacketSize**: (`hSocket`: `number`) => `number`

#### Type declaration

▸ (`hSocket`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2453](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2453)

___

### GetP2PSessionState

• **GetP2PSessionState**: (`steamIDRemote`: `unknown`, `pConnectionState`: `P2PSessionState_t`) => `boolean`

#### Type declaration

▸ (`steamIDRemote`, `pConnectionState`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDRemote` | `unknown` |
| `pConnectionState` | `P2PSessionState_t` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2438](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2438)

___

### GetSocketConnectionType

• **GetSocketConnectionType**: (`hSocket`: `number`) => `ESNetSocketConnectionType`

#### Type declaration

▸ (`hSocket`): `ESNetSocketConnectionType`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |

##### Returns

`ESNetSocketConnectionType`

#### Defined in

[index.d.ts:2452](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2452)

___

### GetSocketInfo

• **GetSocketInfo**: (`hSocket`: `number`, `pSteamIDRemote`: `unknown`, `peSocketStatus`: `number`, `punIPRemote`: `SteamIPAddress_t`, `punPortRemote`: `number`) => `boolean`

#### Type declaration

▸ (`hSocket`, `pSteamIDRemote`, `peSocketStatus`, `punIPRemote`, `punPortRemote`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |
| `pSteamIDRemote` | `unknown` |
| `peSocketStatus` | `number` |
| `punIPRemote` | `SteamIPAddress_t` |
| `punPortRemote` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2450](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2450)

___

### IsDataAvailable

• **IsDataAvailable**: (`hListenSocket`: `number`, `pcubMsgSize`: `number`, `phSocket`: `unknown`) => `boolean`

#### Type declaration

▸ (`hListenSocket`, `pcubMsgSize`, `phSocket`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hListenSocket` | `number` |
| `pcubMsgSize` | `number` |
| `phSocket` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2448](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2448)

___

### IsDataAvailableOnSocket

• **IsDataAvailableOnSocket**: (`hSocket`: `number`, `pcubMsgSize`: `number`) => `boolean`

#### Type declaration

▸ (`hSocket`, `pcubMsgSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |
| `pcubMsgSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2446](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2446)

___

### IsP2PPacketAvailable

• **IsP2PPacketAvailable**: (`pcubMsgSize`: `number`, `nChannel`: `number`) => `boolean`

#### Type declaration

▸ (`pcubMsgSize`, `nChannel`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pcubMsgSize` | `number` |
| `nChannel` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2433](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2433)

___

### ReadP2PPacket

• **ReadP2PPacket**: (`pubDest`: `unknown`, `cubDest`: `number`, `pcubMsgSize`: `number`, `psteamIDRemote`: `unknown`, `nChannel`: `number`) => `boolean`

#### Type declaration

▸ (`pubDest`, `cubDest`, `pcubMsgSize`, `psteamIDRemote`, `nChannel`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pubDest` | `unknown` |
| `cubDest` | `number` |
| `pcubMsgSize` | `number` |
| `psteamIDRemote` | `unknown` |
| `nChannel` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2434](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2434)

___

### RetrieveData

• **RetrieveData**: (`hListenSocket`: `number`, `pubDest`: `unknown`, `cubDest`: `number`, `pcubMsgSize`: `number`, `phSocket`: `unknown`) => `boolean`

#### Type declaration

▸ (`hListenSocket`, `pubDest`, `cubDest`, `pcubMsgSize`, `phSocket`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hListenSocket` | `number` |
| `pubDest` | `unknown` |
| `cubDest` | `number` |
| `pcubMsgSize` | `number` |
| `phSocket` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2449](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2449)

___

### RetrieveDataFromSocket

• **RetrieveDataFromSocket**: (`hSocket`: `number`, `pubDest`: `unknown`, `cubDest`: `number`, `pcubMsgSize`: `number`) => `boolean`

#### Type declaration

▸ (`hSocket`, `pubDest`, `cubDest`, `pcubMsgSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |
| `pubDest` | `unknown` |
| `cubDest` | `number` |
| `pcubMsgSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2447](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2447)

___

### SendDataOnSocket

• **SendDataOnSocket**: (`hSocket`: `number`, `pubData`: `unknown`, `cubData`: `number`, `bReliable`: `boolean`) => `boolean`

#### Type declaration

▸ (`hSocket`, `pubData`, `cubData`, `bReliable`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hSocket` | `number` |
| `pubData` | `unknown` |
| `cubData` | `number` |
| `bReliable` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2445](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2445)

___

### SendP2PPacket

• **SendP2PPacket**: (`steamIDRemote`: `unknown`, `pubData`: `unknown`, `cubData`: `number`, `eP2PSendType`: `EP2PSend`, `nChannel`: `number`) => `boolean`

#### Type declaration

▸ (`steamIDRemote`, `pubData`, `cubData`, `eP2PSendType`, `nChannel`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDRemote` | `unknown` |
| `pubData` | `unknown` |
| `cubData` | `number` |
| `eP2PSendType` | `EP2PSend` |
| `nChannel` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2432](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2432)
