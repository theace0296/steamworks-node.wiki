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

[index.d.ts:2344](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2344)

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

[index.d.ts:2348](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2348)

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

[index.d.ts:2346](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2346)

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

[index.d.ts:2345](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2345)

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

[index.d.ts:2351](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2351)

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

[index.d.ts:2349](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2349)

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

[index.d.ts:2350](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2350)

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

[index.d.ts:2353](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2353)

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

[index.d.ts:2352](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2352)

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

[index.d.ts:2360](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2360)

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

[index.d.ts:2362](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2362)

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

[index.d.ts:2347](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2347)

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

[index.d.ts:2361](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2361)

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

[index.d.ts:2359](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2359)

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

[index.d.ts:2357](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2357)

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

[index.d.ts:2355](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2355)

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

[index.d.ts:2342](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2342)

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

[index.d.ts:2343](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2343)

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

[index.d.ts:2358](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2358)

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

[index.d.ts:2356](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2356)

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

[index.d.ts:2354](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2354)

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

[index.d.ts:2341](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2341)
