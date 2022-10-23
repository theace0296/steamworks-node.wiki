# Interface: SteamHTTP

[SteamWorksNamespace](../wiki/SteamWorks).SteamHTTP

## Table of contents

### Properties

- [CreateCookieContainer](../wiki/SteamWorks.SteamHTTP#createcookiecontainer)
- [CreateHTTPRequest](../wiki/SteamWorks.SteamHTTP#createhttprequest)
- [DeferHTTPRequest](../wiki/SteamWorks.SteamHTTP#deferhttprequest)
- [GetHTTPDownloadProgressPct](../wiki/SteamWorks.SteamHTTP#gethttpdownloadprogresspct)
- [GetHTTPRequestWasTimedOut](../wiki/SteamWorks.SteamHTTP#gethttprequestwastimedout)
- [GetHTTPResponseBodyData](../wiki/SteamWorks.SteamHTTP#gethttpresponsebodydata)
- [GetHTTPResponseBodySize](../wiki/SteamWorks.SteamHTTP#gethttpresponsebodysize)
- [GetHTTPResponseHeaderSize](../wiki/SteamWorks.SteamHTTP#gethttpresponseheadersize)
- [GetHTTPResponseHeaderValue](../wiki/SteamWorks.SteamHTTP#gethttpresponseheadervalue)
- [GetHTTPStreamingResponseBodyData](../wiki/SteamWorks.SteamHTTP#gethttpstreamingresponsebodydata)
- [PrioritizeHTTPRequest](../wiki/SteamWorks.SteamHTTP#prioritizehttprequest)
- [ReleaseCookieContainer](../wiki/SteamWorks.SteamHTTP#releasecookiecontainer)
- [ReleaseHTTPRequest](../wiki/SteamWorks.SteamHTTP#releasehttprequest)
- [SendHTTPRequest](../wiki/SteamWorks.SteamHTTP#sendhttprequest)
- [SendHTTPRequestAndStreamResponse](../wiki/SteamWorks.SteamHTTP#sendhttprequestandstreamresponse)
- [SetCookie](../wiki/SteamWorks.SteamHTTP#setcookie)
- [SetHTTPRequestAbsoluteTimeoutMS](../wiki/SteamWorks.SteamHTTP#sethttprequestabsolutetimeoutms)
- [SetHTTPRequestContextValue](../wiki/SteamWorks.SteamHTTP#sethttprequestcontextvalue)
- [SetHTTPRequestCookieContainer](../wiki/SteamWorks.SteamHTTP#sethttprequestcookiecontainer)
- [SetHTTPRequestGetOrPostParameter](../wiki/SteamWorks.SteamHTTP#sethttprequestgetorpostparameter)
- [SetHTTPRequestHeaderValue](../wiki/SteamWorks.SteamHTTP#sethttprequestheadervalue)
- [SetHTTPRequestNetworkActivityTimeout](../wiki/SteamWorks.SteamHTTP#sethttprequestnetworkactivitytimeout)
- [SetHTTPRequestRawPostBody](../wiki/SteamWorks.SteamHTTP#sethttprequestrawpostbody)
- [SetHTTPRequestRequiresVerifiedCertificate](../wiki/SteamWorks.SteamHTTP#sethttprequestrequiresverifiedcertificate)
- [SetHTTPRequestUserAgentInfo](../wiki/SteamWorks.SteamHTTP#sethttprequestuseragentinfo)

## Properties

### CreateCookieContainer

• **CreateCookieContainer**: (`bAllowResponsesToModify`: `boolean`) => `number`

#### Type declaration

▸ (`bAllowResponsesToModify`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bAllowResponsesToModify` | `boolean` |

##### Returns

`number`

#### Defined in

[index.d.ts:2614](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2614)

___

### CreateHTTPRequest

• **CreateHTTPRequest**: (`eHTTPRequestMethod`: `EHTTPMethod`, `pchAbsoluteURL`: `string`) => `number`

#### Type declaration

▸ (`eHTTPRequestMethod`, `pchAbsoluteURL`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eHTTPRequestMethod` | `EHTTPMethod` |
| `pchAbsoluteURL` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2597](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2597)

___

### DeferHTTPRequest

• **DeferHTTPRequest**: (`hRequest`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2604](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2604)

___

### GetHTTPDownloadProgressPct

• **GetHTTPDownloadProgressPct**: (`hRequest`: `number`, `pflPercentOut`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pflPercentOut`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pflPercentOut` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2612](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2612)

___

### GetHTTPRequestWasTimedOut

• **GetHTTPRequestWasTimedOut**: (`hRequest`: `number`, `pbWasTimedOut`: `unknown`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pbWasTimedOut`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pbWasTimedOut` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2621](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2621)

___

### GetHTTPResponseBodyData

• **GetHTTPResponseBodyData**: (`hRequest`: `number`, `pBodyDataBuffer`: `number`, `unBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pBodyDataBuffer`, `unBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pBodyDataBuffer` | `number` |
| `unBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2609](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2609)

___

### GetHTTPResponseBodySize

• **GetHTTPResponseBodySize**: (`hRequest`: `number`, `unBodySize`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `unBodySize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `unBodySize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2608](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2608)

___

### GetHTTPResponseHeaderSize

• **GetHTTPResponseHeaderSize**: (`hRequest`: `number`, `pchHeaderName`: `string`, `unResponseHeaderSize`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pchHeaderName`, `unResponseHeaderSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pchHeaderName` | `string` |
| `unResponseHeaderSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2606](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2606)

___

### GetHTTPResponseHeaderValue

• **GetHTTPResponseHeaderValue**: (`hRequest`: `number`, `pchHeaderName`: `string`, `pHeaderValueBuffer`: `number`, `unBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pchHeaderName`, `pHeaderValueBuffer`, `unBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pchHeaderName` | `string` |
| `pHeaderValueBuffer` | `number` |
| `unBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2607](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2607)

___

### GetHTTPStreamingResponseBodyData

• **GetHTTPStreamingResponseBodyData**: (`hRequest`: `number`, `cOffset`: `number`, `pBodyDataBuffer`: `number`, `unBufferSize`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `cOffset`, `pBodyDataBuffer`, `unBufferSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `cOffset` | `number` |
| `pBodyDataBuffer` | `number` |
| `unBufferSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2610](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2610)

___

### PrioritizeHTTPRequest

• **PrioritizeHTTPRequest**: (`hRequest`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2605](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2605)

___

### ReleaseCookieContainer

• **ReleaseCookieContainer**: (`hCookieContainer`: `number`) => `boolean`

#### Type declaration

▸ (`hCookieContainer`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hCookieContainer` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2615](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2615)

___

### ReleaseHTTPRequest

• **ReleaseHTTPRequest**: (`hRequest`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2611](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2611)

___

### SendHTTPRequest

• **SendHTTPRequest**: (`hRequest`: `number`, `pCallHandle`: `unknown`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pCallHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pCallHandle` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2602](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2602)

___

### SendHTTPRequestAndStreamResponse

• **SendHTTPRequestAndStreamResponse**: (`hRequest`: `number`, `pCallHandle`: `unknown`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pCallHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pCallHandle` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2603](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2603)

___

### SetCookie

• **SetCookie**: (`hCookieContainer`: `number`, `pchHost`: `string`, `pchUrl`: `string`, `pchCookie`: `string`) => `boolean`

#### Type declaration

▸ (`hCookieContainer`, `pchHost`, `pchUrl`, `pchCookie`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hCookieContainer` | `number` |
| `pchHost` | `string` |
| `pchUrl` | `string` |
| `pchCookie` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2616](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2616)

___

### SetHTTPRequestAbsoluteTimeoutMS

• **SetHTTPRequestAbsoluteTimeoutMS**: (`hRequest`: `number`, `unMilliseconds`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `unMilliseconds`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `unMilliseconds` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2620](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2620)

___

### SetHTTPRequestContextValue

• **SetHTTPRequestContextValue**: (`hRequest`: `number`, `ulContextValue`: `bigint`) => `boolean`

#### Type declaration

▸ (`hRequest`, `ulContextValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `ulContextValue` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2598](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2598)

___

### SetHTTPRequestCookieContainer

• **SetHTTPRequestCookieContainer**: (`hRequest`: `number`, `hCookieContainer`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `hCookieContainer`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `hCookieContainer` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2617](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2617)

___

### SetHTTPRequestGetOrPostParameter

• **SetHTTPRequestGetOrPostParameter**: (`hRequest`: `number`, `pchParamName`: `string`, `pchParamValue`: `string`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pchParamName`, `pchParamValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pchParamName` | `string` |
| `pchParamValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2601](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2601)

___

### SetHTTPRequestHeaderValue

• **SetHTTPRequestHeaderValue**: (`hRequest`: `number`, `pchHeaderName`: `string`, `pchHeaderValue`: `string`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pchHeaderName`, `pchHeaderValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pchHeaderName` | `string` |
| `pchHeaderValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2600](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2600)

___

### SetHTTPRequestNetworkActivityTimeout

• **SetHTTPRequestNetworkActivityTimeout**: (`hRequest`: `number`, `unTimeoutSeconds`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `unTimeoutSeconds`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `unTimeoutSeconds` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2599](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2599)

___

### SetHTTPRequestRawPostBody

• **SetHTTPRequestRawPostBody**: (`hRequest`: `number`, `pchContentType`: `string`, `pubBody`: `number`, `unBodyLen`: `number`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pchContentType`, `pubBody`, `unBodyLen`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pchContentType` | `string` |
| `pubBody` | `number` |
| `unBodyLen` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2613](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2613)

___

### SetHTTPRequestRequiresVerifiedCertificate

• **SetHTTPRequestRequiresVerifiedCertificate**: (`hRequest`: `number`, `bRequireVerifiedCertificate`: `boolean`) => `boolean`

#### Type declaration

▸ (`hRequest`, `bRequireVerifiedCertificate`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `bRequireVerifiedCertificate` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2619](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2619)

___

### SetHTTPRequestUserAgentInfo

• **SetHTTPRequestUserAgentInfo**: (`hRequest`: `number`, `pchUserAgentInfo`: `string`) => `boolean`

#### Type declaration

▸ (`hRequest`, `pchUserAgentInfo`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hRequest` | `number` |
| `pchUserAgentInfo` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2618](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2618)
