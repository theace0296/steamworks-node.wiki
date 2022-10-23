# Interface: SteamRemoteStorage

[SteamWorksNamespace](../wiki/SteamWorks).SteamRemoteStorage

## Table of contents

### Properties

- [BeginFileWriteBatch](../wiki/SteamWorks.SteamRemoteStorage#beginfilewritebatch)
- [CommitPublishedFileUpdate](../wiki/SteamWorks.SteamRemoteStorage#commitpublishedfileupdate)
- [CreatePublishedFileUpdateRequest](../wiki/SteamWorks.SteamRemoteStorage#createpublishedfileupdaterequest)
- [DeletePublishedFile](../wiki/SteamWorks.SteamRemoteStorage#deletepublishedfile)
- [EndFileWriteBatch](../wiki/SteamWorks.SteamRemoteStorage#endfilewritebatch)
- [EnumeratePublishedFilesByUserAction](../wiki/SteamWorks.SteamRemoteStorage#enumeratepublishedfilesbyuseraction)
- [EnumeratePublishedWorkshopFiles](../wiki/SteamWorks.SteamRemoteStorage#enumeratepublishedworkshopfiles)
- [EnumerateUserPublishedFiles](../wiki/SteamWorks.SteamRemoteStorage#enumerateuserpublishedfiles)
- [EnumerateUserSharedWorkshopFiles](../wiki/SteamWorks.SteamRemoteStorage#enumerateusersharedworkshopfiles)
- [EnumerateUserSubscribedFiles](../wiki/SteamWorks.SteamRemoteStorage#enumerateusersubscribedfiles)
- [FileDelete](../wiki/SteamWorks.SteamRemoteStorage#filedelete)
- [FileExists](../wiki/SteamWorks.SteamRemoteStorage#fileexists)
- [FileForget](../wiki/SteamWorks.SteamRemoteStorage#fileforget)
- [FilePersisted](../wiki/SteamWorks.SteamRemoteStorage#filepersisted)
- [FileRead](../wiki/SteamWorks.SteamRemoteStorage#fileread)
- [FileReadAsync](../wiki/SteamWorks.SteamRemoteStorage#filereadasync)
- [FileReadAsyncComplete](../wiki/SteamWorks.SteamRemoteStorage#filereadasynccomplete)
- [FileShare](../wiki/SteamWorks.SteamRemoteStorage#fileshare)
- [FileWrite](../wiki/SteamWorks.SteamRemoteStorage#filewrite)
- [FileWriteAsync](../wiki/SteamWorks.SteamRemoteStorage#filewriteasync)
- [FileWriteStreamCancel](../wiki/SteamWorks.SteamRemoteStorage#filewritestreamcancel)
- [FileWriteStreamClose](../wiki/SteamWorks.SteamRemoteStorage#filewritestreamclose)
- [FileWriteStreamOpen](../wiki/SteamWorks.SteamRemoteStorage#filewritestreamopen)
- [FileWriteStreamWriteChunk](../wiki/SteamWorks.SteamRemoteStorage#filewritestreamwritechunk)
- [GetCachedUGCCount](../wiki/SteamWorks.SteamRemoteStorage#getcachedugccount)
- [GetCachedUGCHandle](../wiki/SteamWorks.SteamRemoteStorage#getcachedugchandle)
- [GetFileCount](../wiki/SteamWorks.SteamRemoteStorage#getfilecount)
- [GetFileNameAndSize](../wiki/SteamWorks.SteamRemoteStorage#getfilenameandsize)
- [GetFileSize](../wiki/SteamWorks.SteamRemoteStorage#getfilesize)
- [GetFileTimestamp](../wiki/SteamWorks.SteamRemoteStorage#getfiletimestamp)
- [GetLocalFileChange](../wiki/SteamWorks.SteamRemoteStorage#getlocalfilechange)
- [GetLocalFileChangeCount](../wiki/SteamWorks.SteamRemoteStorage#getlocalfilechangecount)
- [GetPublishedFileDetails](../wiki/SteamWorks.SteamRemoteStorage#getpublishedfiledetails)
- [GetPublishedItemVoteDetails](../wiki/SteamWorks.SteamRemoteStorage#getpublisheditemvotedetails)
- [GetQuota](../wiki/SteamWorks.SteamRemoteStorage#getquota)
- [GetSyncPlatforms](../wiki/SteamWorks.SteamRemoteStorage#getsyncplatforms)
- [GetUGCDetails](../wiki/SteamWorks.SteamRemoteStorage#getugcdetails)
- [GetUGCDownloadProgress](../wiki/SteamWorks.SteamRemoteStorage#getugcdownloadprogress)
- [GetUserPublishedItemVoteDetails](../wiki/SteamWorks.SteamRemoteStorage#getuserpublisheditemvotedetails)
- [IsCloudEnabledForAccount](../wiki/SteamWorks.SteamRemoteStorage#iscloudenabledforaccount)
- [IsCloudEnabledForApp](../wiki/SteamWorks.SteamRemoteStorage#iscloudenabledforapp)
- [PublishVideo](../wiki/SteamWorks.SteamRemoteStorage#publishvideo)
- [PublishWorkshopFile](../wiki/SteamWorks.SteamRemoteStorage#publishworkshopfile)
- [SetCloudEnabledForApp](../wiki/SteamWorks.SteamRemoteStorage#setcloudenabledforapp)
- [SetSyncPlatforms](../wiki/SteamWorks.SteamRemoteStorage#setsyncplatforms)
- [SetUserPublishedFileAction](../wiki/SteamWorks.SteamRemoteStorage#setuserpublishedfileaction)
- [SubscribePublishedFile](../wiki/SteamWorks.SteamRemoteStorage#subscribepublishedfile)
- [UGCDownload](../wiki/SteamWorks.SteamRemoteStorage#ugcdownload)
- [UGCDownloadToLocation](../wiki/SteamWorks.SteamRemoteStorage#ugcdownloadtolocation)
- [UGCRead](../wiki/SteamWorks.SteamRemoteStorage#ugcread)
- [UnsubscribePublishedFile](../wiki/SteamWorks.SteamRemoteStorage#unsubscribepublishedfile)
- [UpdatePublishedFileDescription](../wiki/SteamWorks.SteamRemoteStorage#updatepublishedfiledescription)
- [UpdatePublishedFileFile](../wiki/SteamWorks.SteamRemoteStorage#updatepublishedfilefile)
- [UpdatePublishedFilePreviewFile](../wiki/SteamWorks.SteamRemoteStorage#updatepublishedfilepreviewfile)
- [UpdatePublishedFileSetChangeDescription](../wiki/SteamWorks.SteamRemoteStorage#updatepublishedfilesetchangedescription)
- [UpdatePublishedFileTags](../wiki/SteamWorks.SteamRemoteStorage#updatepublishedfiletags)
- [UpdatePublishedFileTitle](../wiki/SteamWorks.SteamRemoteStorage#updatepublishedfiletitle)
- [UpdatePublishedFileVisibility](../wiki/SteamWorks.SteamRemoteStorage#updatepublishedfilevisibility)
- [UpdateUserPublishedItemVote](../wiki/SteamWorks.SteamRemoteStorage#updateuserpublisheditemvote)

## Properties

### BeginFileWriteBatch

• **BeginFileWriteBatch**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2537](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2537)

___

### CommitPublishedFileUpdate

• **CommitPublishedFileUpdate**: (`updateHandle`: `bigint`) => `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`updateHandle`): `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |

##### Returns

`Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2518](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2518)

___

### CreatePublishedFileUpdateRequest

• **CreatePublishedFileUpdateRequest**: (`unPublishedFileId`: `bigint`) => `bigint`

#### Type declaration

▸ (`unPublishedFileId`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2511](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2511)

___

### DeletePublishedFile

• **DeletePublishedFile**: (`unPublishedFileId`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2520](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2520)

___

### EndFileWriteBatch

• **EndFileWriteBatch**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2538](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2538)

___

### EnumeratePublishedFilesByUserAction

• **EnumeratePublishedFilesByUserAction**: (`eAction`: `EWorkshopFileAction`, `unStartIndex`: `number`) => `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgRTimeUpdated`: `unknown`  }\>

#### Type declaration

▸ (`eAction`, `unStartIndex`): `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgRTimeUpdated`: `unknown`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `eAction` | `EWorkshopFileAction` |
| `unStartIndex` | `number` |

##### Returns

`Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgRTimeUpdated`: `unknown`  }\>

#### Defined in

[index.d.ts:2532](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2532)

___

### EnumeratePublishedWorkshopFiles

• **EnumeratePublishedWorkshopFiles**: (`eEnumerationType`: `EWorkshopEnumerationType`, `unStartIndex`: `number`, `unCount`: `number`, `unDays`: `number`, `pTags`: `SteamParamStringArray_t`, `pUserTags`: `SteamParamStringArray_t`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgScore`: `unknown` ; `m_unStartIndex`: `number`  }\>

#### Type declaration

▸ (`eEnumerationType`, `unStartIndex`, `unCount`, `unDays`, `pTags`, `pUserTags`): `Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgScore`: `unknown` ; `m_unStartIndex`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `eEnumerationType` | `EWorkshopEnumerationType` |
| `unStartIndex` | `number` |
| `unCount` | `number` |
| `unDays` | `number` |
| `pTags` | `SteamParamStringArray_t` |
| `pUserTags` | `SteamParamStringArray_t` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgScore`: `unknown` ; `m_unStartIndex`: `number`  }\>

#### Defined in

[index.d.ts:2533](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2533)

___

### EnumerateUserPublishedFiles

• **EnumerateUserPublishedFiles**: (`unStartIndex`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[]  }\>

#### Type declaration

▸ (`unStartIndex`): `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[]  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unStartIndex` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[]  }\>

#### Defined in

[index.d.ts:2521](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2521)

___

### EnumerateUserSharedWorkshopFiles

• **EnumerateUserSharedWorkshopFiles**: (`steamId`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `unStartIndex`: `number`, `pRequiredTags`: `SteamParamStringArray_t`, `pExcludedTags`: `SteamParamStringArray_t`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[]  }\>

#### Type declaration

▸ (`steamId`, `unStartIndex`, `pRequiredTags`, `pExcludedTags`): `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[]  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamId` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `unStartIndex` | `number` |
| `pRequiredTags` | `SteamParamStringArray_t` |
| `pExcludedTags` | `SteamParamStringArray_t` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[]  }\>

#### Defined in

[index.d.ts:2529](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2529)

___

### EnumerateUserSubscribedFiles

• **EnumerateUserSubscribedFiles**: (`unStartIndex`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgRTimeSubscribed`: `unknown`  }\>

#### Type declaration

▸ (`unStartIndex`): `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgRTimeSubscribed`: `unknown`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unStartIndex` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `bigint`[] ; `m_rgRTimeSubscribed`: `unknown`  }\>

#### Defined in

[index.d.ts:2523](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2523)

___

### FileDelete

• **FileDelete**: (`pchFile`: `string`) => `boolean`

#### Type declaration

▸ (`pchFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2486](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2486)

___

### FileExists

• **FileExists**: (`pchFile`: `string`) => `boolean`

#### Type declaration

▸ (`pchFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2493](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2493)

___

### FileForget

• **FileForget**: (`pchFile`: `string`) => `boolean`

#### Type declaration

▸ (`pchFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2485](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2485)

___

### FilePersisted

• **FilePersisted**: (`pchFile`: `string`) => `boolean`

#### Type declaration

▸ (`pchFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2494](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2494)

___

### FileRead

• **FileRead**: (`pchFile`: `string`, `pvData`: `unknown`, `cubDataToRead`: `number`) => `number`

#### Type declaration

▸ (`pchFile`, `pvData`, `cubDataToRead`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |
| `pvData` | `unknown` |
| `cubDataToRead` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2481](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2481)

___

### FileReadAsync

• **FileReadAsync**: (`pchFile`: `string`, `nOffset`: `number`, `cubToRead`: `number`) => `Promise`<{ `m_cubRead`: `number` ; `m_eResult`: `EResult` ; `m_hFileReadAsync`: `bigint` ; `m_nOffset`: `number`  }\>

#### Type declaration

▸ (`pchFile`, `nOffset`, `cubToRead`): `Promise`<{ `m_cubRead`: `number` ; `m_eResult`: `EResult` ; `m_hFileReadAsync`: `bigint` ; `m_nOffset`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |
| `nOffset` | `number` |
| `cubToRead` | `number` |

##### Returns

`Promise`<{ `m_cubRead`: `number` ; `m_eResult`: `EResult` ; `m_hFileReadAsync`: `bigint` ; `m_nOffset`: `number`  }\>

#### Defined in

[index.d.ts:2483](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2483)

___

### FileReadAsyncComplete

• **FileReadAsyncComplete**: (`hReadCall`: `bigint`, `pvBuffer`: `unknown`, `cubToRead`: `number`) => `boolean`

#### Type declaration

▸ (`hReadCall`, `pvBuffer`, `cubToRead`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hReadCall` | `bigint` |
| `pvBuffer` | `unknown` |
| `cubToRead` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2484](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2484)

___

### FileShare

• **FileShare**: (`pchFile`: `string`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_rgchFilename`: `string`  }\>

#### Type declaration

▸ (`pchFile`): `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_rgchFilename`: `string`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_rgchFilename`: `string`  }\>

#### Defined in

[index.d.ts:2487](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2487)

___

### FileWrite

• **FileWrite**: (`pchFile`: `string`, `pvData`: `unknown`, `cubData`: `number`) => `boolean`

#### Type declaration

▸ (`pchFile`, `pvData`, `cubData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |
| `pvData` | `unknown` |
| `cubData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2480](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2480)

___

### FileWriteAsync

• **FileWriteAsync**: (`pchFile`: `string`, `pvData`: `unknown`, `cubData`: `number`) => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (`pchFile`, `pvData`, `cubData`): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |
| `pvData` | `unknown` |
| `cubData` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2482](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2482)

___

### FileWriteStreamCancel

• **FileWriteStreamCancel**: (`writeHandle`: `bigint`) => `boolean`

#### Type declaration

▸ (`writeHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `writeHandle` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2492](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2492)

___

### FileWriteStreamClose

• **FileWriteStreamClose**: (`writeHandle`: `bigint`) => `boolean`

#### Type declaration

▸ (`writeHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `writeHandle` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2491](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2491)

___

### FileWriteStreamOpen

• **FileWriteStreamOpen**: (`pchFile`: `string`) => `bigint`

#### Type declaration

▸ (`pchFile`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2489](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2489)

___

### FileWriteStreamWriteChunk

• **FileWriteStreamWriteChunk**: (`writeHandle`: `bigint`, `pvData`: `unknown`, `cubData`: `number`) => `boolean`

#### Type declaration

▸ (`writeHandle`, `pvData`, `cubData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `writeHandle` | `bigint` |
| `pvData` | `unknown` |
| `cubData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2490](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2490)

___

### GetCachedUGCCount

• **GetCachedUGCCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2508](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2508)

___

### GetCachedUGCHandle

• **GetCachedUGCHandle**: (`iCachedContent`: `number`) => `bigint`

#### Type declaration

▸ (`iCachedContent`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iCachedContent` | `number` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2509](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2509)

___

### GetFileCount

• **GetFileCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2498](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2498)

___

### GetFileNameAndSize

• **GetFileNameAndSize**: (`iFile`: `number`, `pnFileSizeInBytes`: `number`) => `string`

#### Type declaration

▸ (`iFile`, `pnFileSizeInBytes`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iFile` | `number` |
| `pnFileSizeInBytes` | `number` |

##### Returns

`string`

#### Defined in

[index.d.ts:2499](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2499)

___

### GetFileSize

• **GetFileSize**: (`pchFile`: `string`) => `number`

#### Type declaration

▸ (`pchFile`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2495](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2495)

___

### GetFileTimestamp

• **GetFileTimestamp**: (`pchFile`: `string`) => `number`

#### Type declaration

▸ (`pchFile`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2496](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2496)

___

### GetLocalFileChange

• **GetLocalFileChange**: (`iFile`: `number`, `pEChangeType`: `unknown`, `pEFilePathType`: `unknown`) => `string`

#### Type declaration

▸ (`iFile`, `pEChangeType`, `pEFilePathType`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iFile` | `number` |
| `pEChangeType` | `unknown` |
| `pEFilePathType` | `unknown` |

##### Returns

`string`

#### Defined in

[index.d.ts:2536](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2536)

___

### GetLocalFileChangeCount

• **GetLocalFileChangeCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2535](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2535)

___

### GetPublishedFileDetails

• **GetPublishedFileDetails**: (`unPublishedFileId`: `bigint`, `unMaxSecondsOld`: `number`) => `Promise`<{ `m_bAcceptedForUse`: `boolean` ; `m_bBanned`: `boolean` ; `m_bTagsTruncated`: `boolean` ; `m_eFileType`: `EWorkshopFileType` ; `m_eResult`: `EResult` ; `m_eVisibility`: `ERemoteStoragePublishedFileVisibility` ; `m_hFile`: `bigint` ; `m_hPreviewFile`: `bigint` ; `m_nConsumerAppID`: `number` ; `m_nCreatorAppID`: `number` ; `m_nFileSize`: `number` ; `m_nPreviewFileSize`: `number` ; `m_nPublishedFileId`: `bigint` ; `m_pchFileName`: `string` ; `m_rgchDescription`: `string` ; `m_rgchTags`: `string` ; `m_rgchTitle`: `string` ; `m_rgchURL`: `string` ; `m_rtimeCreated`: `number` ; `m_rtimeUpdated`: `number` ; `m_ulSteamIDOwner`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`, `unMaxSecondsOld`): `Promise`<{ `m_bAcceptedForUse`: `boolean` ; `m_bBanned`: `boolean` ; `m_bTagsTruncated`: `boolean` ; `m_eFileType`: `EWorkshopFileType` ; `m_eResult`: `EResult` ; `m_eVisibility`: `ERemoteStoragePublishedFileVisibility` ; `m_hFile`: `bigint` ; `m_hPreviewFile`: `bigint` ; `m_nConsumerAppID`: `number` ; `m_nCreatorAppID`: `number` ; `m_nFileSize`: `number` ; `m_nPreviewFileSize`: `number` ; `m_nPublishedFileId`: `bigint` ; `m_pchFileName`: `string` ; `m_rgchDescription`: `string` ; `m_rgchTags`: `string` ; `m_rgchTitle`: `string` ; `m_rgchURL`: `string` ; `m_rtimeCreated`: `number` ; `m_rtimeUpdated`: `number` ; `m_ulSteamIDOwner`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |
| `unMaxSecondsOld` | `number` |

##### Returns

`Promise`<{ `m_bAcceptedForUse`: `boolean` ; `m_bBanned`: `boolean` ; `m_bTagsTruncated`: `boolean` ; `m_eFileType`: `EWorkshopFileType` ; `m_eResult`: `EResult` ; `m_eVisibility`: `ERemoteStoragePublishedFileVisibility` ; `m_hFile`: `bigint` ; `m_hPreviewFile`: `bigint` ; `m_nConsumerAppID`: `number` ; `m_nCreatorAppID`: `number` ; `m_nFileSize`: `number` ; `m_nPreviewFileSize`: `number` ; `m_nPublishedFileId`: `bigint` ; `m_pchFileName`: `string` ; `m_rgchDescription`: `string` ; `m_rgchTags`: `string` ; `m_rgchTitle`: `string` ; `m_rgchURL`: `string` ; `m_rtimeCreated`: `number` ; `m_rtimeUpdated`: `number` ; `m_ulSteamIDOwner`: `bigint`  }\>

#### Defined in

[index.d.ts:2519](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2519)

___

### GetPublishedItemVoteDetails

• **GetPublishedItemVoteDetails**: (`unPublishedFileId`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2526](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2526)

___

### GetQuota

• **GetQuota**: (`pnTotalBytes`: `bigint`, `puAvailableBytes`: `bigint`) => `boolean`

#### Type declaration

▸ (`pnTotalBytes`, `puAvailableBytes`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pnTotalBytes` | `bigint` |
| `puAvailableBytes` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2500](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2500)

___

### GetSyncPlatforms

• **GetSyncPlatforms**: (`pchFile`: `string`) => `ERemoteStoragePlatform`

#### Type declaration

▸ (`pchFile`): `ERemoteStoragePlatform`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`ERemoteStoragePlatform`

#### Defined in

[index.d.ts:2497](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2497)

___

### GetUGCDetails

• **GetUGCDetails**: (`hContent`: `bigint`, `pnAppID`: `unknown`, `ppchName`: `unknown`, `pnFileSizeInBytes`: `number`, `pSteamIDOwner`: `unknown`) => `boolean`

#### Type declaration

▸ (`hContent`, `pnAppID`, `ppchName`, `pnFileSizeInBytes`, `pSteamIDOwner`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `bigint` |
| `pnAppID` | `unknown` |
| `ppchName` | `unknown` |
| `pnFileSizeInBytes` | `number` |
| `pSteamIDOwner` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2506](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2506)

___

### GetUGCDownloadProgress

• **GetUGCDownloadProgress**: (`hContent`: `bigint`, `pnBytesDownloaded`: `number`, `pnBytesExpected`: `number`) => `boolean`

#### Type declaration

▸ (`hContent`, `pnBytesDownloaded`, `pnBytesExpected`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `bigint` |
| `pnBytesDownloaded` | `number` |
| `pnBytesExpected` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2505](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2505)

___

### GetUserPublishedItemVoteDetails

• **GetUserPublishedItemVoteDetails**: (`unPublishedFileId`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2528](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2528)

___

### IsCloudEnabledForAccount

• **IsCloudEnabledForAccount**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2501](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2501)

___

### IsCloudEnabledForApp

• **IsCloudEnabledForApp**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2502](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2502)

___

### PublishVideo

• **PublishVideo**: (`eVideoProvider`: `EWorkshopVideoProvider`, `pchVideoAccount`: `string`, `pchVideoIdentifier`: `string`, `pchPreviewFile`: `string`, `nConsumerAppId`: `number`, `pchTitle`: `string`, `pchDescription`: `string`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`, `pTags`: `SteamParamStringArray_t`) => `Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

#### Type declaration

▸ (`eVideoProvider`, `pchVideoAccount`, `pchVideoIdentifier`, `pchPreviewFile`, `nConsumerAppId`, `pchTitle`, `pchDescription`, `eVisibility`, `pTags`): `Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `eVideoProvider` | `EWorkshopVideoProvider` |
| `pchVideoAccount` | `string` |
| `pchVideoIdentifier` | `string` |
| `pchPreviewFile` | `string` |
| `nConsumerAppId` | `number` |
| `pchTitle` | `string` |
| `pchDescription` | `string` |
| `eVisibility` | `ERemoteStoragePublishedFileVisibility` |
| `pTags` | `SteamParamStringArray_t` |

##### Returns

`Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

#### Defined in

[index.d.ts:2530](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2530)

___

### PublishWorkshopFile

• **PublishWorkshopFile**: (`pchFile`: `string`, `pchPreviewFile`: `string`, `nConsumerAppId`: `number`, `pchTitle`: `string`, `pchDescription`: `string`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`, `pTags`: `SteamParamStringArray_t`, `eWorkshopFileType`: `EWorkshopFileType`) => `Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

#### Type declaration

▸ (`pchFile`, `pchPreviewFile`, `nConsumerAppId`, `pchTitle`, `pchDescription`, `eVisibility`, `pTags`, `eWorkshopFileType`): `Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |
| `pchPreviewFile` | `string` |
| `nConsumerAppId` | `number` |
| `pchTitle` | `string` |
| `pchDescription` | `string` |
| `eVisibility` | `ERemoteStoragePublishedFileVisibility` |
| `pTags` | `SteamParamStringArray_t` |
| `eWorkshopFileType` | `EWorkshopFileType` |

##### Returns

`Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

#### Defined in

[index.d.ts:2510](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2510)

___

### SetCloudEnabledForApp

• **SetCloudEnabledForApp**: (`bEnabled`: `boolean`) => `undefined`

#### Type declaration

▸ (`bEnabled`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bEnabled` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2503](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2503)

___

### SetSyncPlatforms

• **SetSyncPlatforms**: (`pchFile`: `string`, `eRemoteStoragePlatform`: `ERemoteStoragePlatform`) => `boolean`

#### Type declaration

▸ (`pchFile`, `eRemoteStoragePlatform`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |
| `eRemoteStoragePlatform` | `ERemoteStoragePlatform` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2488](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2488)

___

### SetUserPublishedFileAction

• **SetUserPublishedFileAction**: (`unPublishedFileId`: `bigint`, `eAction`: `EWorkshopFileAction`) => `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`, `eAction`): `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |
| `eAction` | `EWorkshopFileAction` |

##### Returns

`Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2531](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2531)

___

### SubscribePublishedFile

• **SubscribePublishedFile**: (`unPublishedFileId`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2522](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2522)

___

### UGCDownload

• **UGCDownload**: (`hContent`: `bigint`, `unPriority`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `bigint`  }\>

#### Type declaration

▸ (`hContent`, `unPriority`): `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `bigint` |
| `unPriority` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `bigint`  }\>

#### Defined in

[index.d.ts:2504](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2504)

___

### UGCDownloadToLocation

• **UGCDownloadToLocation**: (`hContent`: `bigint`, `pchLocation`: `string`, `unPriority`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `bigint`  }\>

#### Type declaration

▸ (`hContent`, `pchLocation`, `unPriority`): `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `bigint` |
| `pchLocation` | `string` |
| `unPriority` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `bigint` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `bigint`  }\>

#### Defined in

[index.d.ts:2534](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2534)

___

### UGCRead

• **UGCRead**: (`hContent`: `bigint`, `pvData`: `unknown`, `cubDataToRead`: `number`, `cOffset`: `number`, `eAction`: `EUGCReadAction`) => `number`

#### Type declaration

▸ (`hContent`, `pvData`, `cubDataToRead`, `cOffset`, `eAction`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `bigint` |
| `pvData` | `unknown` |
| `cubDataToRead` | `number` |
| `cOffset` | `number` |
| `eAction` | `EUGCReadAction` |

##### Returns

`number`

#### Defined in

[index.d.ts:2507](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2507)

___

### UnsubscribePublishedFile

• **UnsubscribePublishedFile**: (`unPublishedFileId`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2524](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2524)

___

### UpdatePublishedFileDescription

• **UpdatePublishedFileDescription**: (`updateHandle`: `bigint`, `pchDescription`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `pchDescription` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2515](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2515)

___

### UpdatePublishedFileFile

• **UpdatePublishedFileFile**: (`updateHandle`: `bigint`, `pchFile`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `pchFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2512](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2512)

___

### UpdatePublishedFilePreviewFile

• **UpdatePublishedFilePreviewFile**: (`updateHandle`: `bigint`, `pchPreviewFile`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchPreviewFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `pchPreviewFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2513](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2513)

___

### UpdatePublishedFileSetChangeDescription

• **UpdatePublishedFileSetChangeDescription**: (`updateHandle`: `bigint`, `pchChangeDescription`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchChangeDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `pchChangeDescription` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2525](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2525)

___

### UpdatePublishedFileTags

• **UpdatePublishedFileTags**: (`updateHandle`: `bigint`, `pTags`: `SteamParamStringArray_t`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pTags`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `pTags` | `SteamParamStringArray_t` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2517](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2517)

___

### UpdatePublishedFileTitle

• **UpdatePublishedFileTitle**: (`updateHandle`: `bigint`, `pchTitle`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchTitle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `pchTitle` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2514](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2514)

___

### UpdatePublishedFileVisibility

• **UpdatePublishedFileVisibility**: (`updateHandle`: `bigint`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `eVisibility`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `eVisibility` | `ERemoteStoragePublishedFileVisibility` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2516](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2516)

___

### UpdateUserPublishedItemVote

• **UpdateUserPublishedItemVote**: (`unPublishedFileId`: `bigint`, `bVoteUp`: `boolean`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`unPublishedFileId`, `bVoteUp`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `bigint` |
| `bVoteUp` | `boolean` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2527](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2527)
