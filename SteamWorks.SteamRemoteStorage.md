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

[index.d.ts:2392](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2392)

___

### CommitPublishedFileUpdate

• **CommitPublishedFileUpdate**: (`updateHandle`: `number`) => `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`updateHandle`): `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |

##### Returns

`Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2373](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2373)

___

### CreatePublishedFileUpdateRequest

• **CreatePublishedFileUpdateRequest**: (`unPublishedFileId`: `number`) => `number`

#### Type declaration

▸ (`unPublishedFileId`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2366](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2366)

___

### DeletePublishedFile

• **DeletePublishedFile**: (`unPublishedFileId`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2375](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2375)

___

### EndFileWriteBatch

• **EndFileWriteBatch**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2393](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2393)

___

### EnumeratePublishedFilesByUserAction

• **EnumeratePublishedFilesByUserAction**: (`eAction`: `EWorkshopFileAction`, `unStartIndex`: `number`) => `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgRTimeUpdated`: `number`  }\>

#### Type declaration

▸ (`eAction`, `unStartIndex`): `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgRTimeUpdated`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `eAction` | `EWorkshopFileAction` |
| `unStartIndex` | `number` |

##### Returns

`Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgRTimeUpdated`: `number`  }\>

#### Defined in

[index.d.ts:2387](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2387)

___

### EnumeratePublishedWorkshopFiles

• **EnumeratePublishedWorkshopFiles**: (`eEnumerationType`: `EWorkshopEnumerationType`, `unStartIndex`: `number`, `unCount`: `number`, `unDays`: `number`, `pTags`: `SteamParamStringArray_t`, `pUserTags`: `SteamParamStringArray_t`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgScore`: `number` ; `m_unStartIndex`: `number`  }\>

#### Type declaration

▸ (`eEnumerationType`, `unStartIndex`, `unCount`, `unDays`, `pTags`, `pUserTags`): `Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgScore`: `number` ; `m_unStartIndex`: `number`  }\>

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

`Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgScore`: `number` ; `m_unStartIndex`: `number`  }\>

#### Defined in

[index.d.ts:2388](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2388)

___

### EnumerateUserPublishedFiles

• **EnumerateUserPublishedFiles**: (`unStartIndex`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

#### Type declaration

▸ (`unStartIndex`): `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unStartIndex` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

#### Defined in

[index.d.ts:2376](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2376)

___

### EnumerateUserSharedWorkshopFiles

• **EnumerateUserSharedWorkshopFiles**: (`steamId`: `unknown`, `unStartIndex`: `number`, `pRequiredTags`: `SteamParamStringArray_t`, `pExcludedTags`: `SteamParamStringArray_t`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

#### Type declaration

▸ (`steamId`, `unStartIndex`, `pRequiredTags`, `pExcludedTags`): `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamId` | `unknown` |
| `unStartIndex` | `number` |
| `pRequiredTags` | `SteamParamStringArray_t` |
| `pExcludedTags` | `SteamParamStringArray_t` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

#### Defined in

[index.d.ts:2384](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2384)

___

### EnumerateUserSubscribedFiles

• **EnumerateUserSubscribedFiles**: (`unStartIndex`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgRTimeSubscribed`: `number`  }\>

#### Type declaration

▸ (`unStartIndex`): `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgRTimeSubscribed`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unStartIndex` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgRTimeSubscribed`: `number`  }\>

#### Defined in

[index.d.ts:2378](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2378)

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

[index.d.ts:2341](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2341)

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

[index.d.ts:2348](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2348)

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

[index.d.ts:2340](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2340)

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

[index.d.ts:2349](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2349)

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

[index.d.ts:2336](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2336)

___

### FileReadAsync

• **FileReadAsync**: (`pchFile`: `string`, `nOffset`: `number`, `cubToRead`: `number`) => `Promise`<{ `m_cubRead`: `number` ; `m_eResult`: `EResult` ; `m_hFileReadAsync`: `number` ; `m_nOffset`: `number`  }\>

#### Type declaration

▸ (`pchFile`, `nOffset`, `cubToRead`): `Promise`<{ `m_cubRead`: `number` ; `m_eResult`: `EResult` ; `m_hFileReadAsync`: `number` ; `m_nOffset`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |
| `nOffset` | `number` |
| `cubToRead` | `number` |

##### Returns

`Promise`<{ `m_cubRead`: `number` ; `m_eResult`: `EResult` ; `m_hFileReadAsync`: `number` ; `m_nOffset`: `number`  }\>

#### Defined in

[index.d.ts:2338](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2338)

___

### FileReadAsyncComplete

• **FileReadAsyncComplete**: (`hReadCall`: `number`, `pvBuffer`: `unknown`, `cubToRead`: `number`) => `boolean`

#### Type declaration

▸ (`hReadCall`, `pvBuffer`, `cubToRead`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hReadCall` | `number` |
| `pvBuffer` | `unknown` |
| `cubToRead` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2339](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2339)

___

### FileShare

• **FileShare**: (`pchFile`: `string`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_rgchFilename`: `string`  }\>

#### Type declaration

▸ (`pchFile`): `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_rgchFilename`: `string`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_rgchFilename`: `string`  }\>

#### Defined in

[index.d.ts:2342](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2342)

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

[index.d.ts:2335](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2335)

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

[index.d.ts:2337](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2337)

___

### FileWriteStreamCancel

• **FileWriteStreamCancel**: (`writeHandle`: `number`) => `boolean`

#### Type declaration

▸ (`writeHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `writeHandle` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2347](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2347)

___

### FileWriteStreamClose

• **FileWriteStreamClose**: (`writeHandle`: `number`) => `boolean`

#### Type declaration

▸ (`writeHandle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `writeHandle` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2346](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2346)

___

### FileWriteStreamOpen

• **FileWriteStreamOpen**: (`pchFile`: `string`) => `number`

#### Type declaration

▸ (`pchFile`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchFile` | `string` |

##### Returns

`number`

#### Defined in

[index.d.ts:2344](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2344)

___

### FileWriteStreamWriteChunk

• **FileWriteStreamWriteChunk**: (`writeHandle`: `number`, `pvData`: `unknown`, `cubData`: `number`) => `boolean`

#### Type declaration

▸ (`writeHandle`, `pvData`, `cubData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `writeHandle` | `number` |
| `pvData` | `unknown` |
| `cubData` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2345](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2345)

___

### GetCachedUGCCount

• **GetCachedUGCCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2363](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2363)

___

### GetCachedUGCHandle

• **GetCachedUGCHandle**: (`iCachedContent`: `number`) => `number`

#### Type declaration

▸ (`iCachedContent`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `iCachedContent` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2364](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2364)

___

### GetFileCount

• **GetFileCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2353](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2353)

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

[index.d.ts:2354](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2354)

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

[index.d.ts:2350](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2350)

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

[index.d.ts:2351](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2351)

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

[index.d.ts:2391](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2391)

___

### GetLocalFileChangeCount

• **GetLocalFileChangeCount**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2390](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2390)

___

### GetPublishedFileDetails

• **GetPublishedFileDetails**: (`unPublishedFileId`: `number`, `unMaxSecondsOld`: `number`) => `Promise`<{ `m_bAcceptedForUse`: `boolean` ; `m_bBanned`: `boolean` ; `m_bTagsTruncated`: `boolean` ; `m_eFileType`: `EWorkshopFileType` ; `m_eResult`: `EResult` ; `m_eVisibility`: `ERemoteStoragePublishedFileVisibility` ; `m_hFile`: `number` ; `m_hPreviewFile`: `number` ; `m_nConsumerAppID`: `number` ; `m_nCreatorAppID`: `number` ; `m_nFileSize`: `number` ; `m_nPreviewFileSize`: `number` ; `m_nPublishedFileId`: `number` ; `m_pchFileName`: `string` ; `m_rgchDescription`: `string` ; `m_rgchTags`: `string` ; `m_rgchTitle`: `string` ; `m_rgchURL`: `string` ; `m_rtimeCreated`: `number` ; `m_rtimeUpdated`: `number` ; `m_ulSteamIDOwner`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`, `unMaxSecondsOld`): `Promise`<{ `m_bAcceptedForUse`: `boolean` ; `m_bBanned`: `boolean` ; `m_bTagsTruncated`: `boolean` ; `m_eFileType`: `EWorkshopFileType` ; `m_eResult`: `EResult` ; `m_eVisibility`: `ERemoteStoragePublishedFileVisibility` ; `m_hFile`: `number` ; `m_hPreviewFile`: `number` ; `m_nConsumerAppID`: `number` ; `m_nCreatorAppID`: `number` ; `m_nFileSize`: `number` ; `m_nPreviewFileSize`: `number` ; `m_nPublishedFileId`: `number` ; `m_pchFileName`: `string` ; `m_rgchDescription`: `string` ; `m_rgchTags`: `string` ; `m_rgchTitle`: `string` ; `m_rgchURL`: `string` ; `m_rtimeCreated`: `number` ; `m_rtimeUpdated`: `number` ; `m_ulSteamIDOwner`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |
| `unMaxSecondsOld` | `number` |

##### Returns

`Promise`<{ `m_bAcceptedForUse`: `boolean` ; `m_bBanned`: `boolean` ; `m_bTagsTruncated`: `boolean` ; `m_eFileType`: `EWorkshopFileType` ; `m_eResult`: `EResult` ; `m_eVisibility`: `ERemoteStoragePublishedFileVisibility` ; `m_hFile`: `number` ; `m_hPreviewFile`: `number` ; `m_nConsumerAppID`: `number` ; `m_nCreatorAppID`: `number` ; `m_nFileSize`: `number` ; `m_nPreviewFileSize`: `number` ; `m_nPublishedFileId`: `number` ; `m_pchFileName`: `string` ; `m_rgchDescription`: `string` ; `m_rgchTags`: `string` ; `m_rgchTitle`: `string` ; `m_rgchURL`: `string` ; `m_rtimeCreated`: `number` ; `m_rtimeUpdated`: `number` ; `m_ulSteamIDOwner`: `number`  }\>

#### Defined in

[index.d.ts:2374](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2374)

___

### GetPublishedItemVoteDetails

• **GetPublishedItemVoteDetails**: (`unPublishedFileId`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2381](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2381)

___

### GetQuota

• **GetQuota**: (`pnTotalBytes`: `number`, `puAvailableBytes`: `number`) => `boolean`

#### Type declaration

▸ (`pnTotalBytes`, `puAvailableBytes`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pnTotalBytes` | `number` |
| `puAvailableBytes` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2355](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2355)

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

[index.d.ts:2352](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2352)

___

### GetUGCDetails

• **GetUGCDetails**: (`hContent`: `number`, `pnAppID`: `unknown`, `ppchName`: `unknown`, `pnFileSizeInBytes`: `number`, `pSteamIDOwner`: `unknown`) => `boolean`

#### Type declaration

▸ (`hContent`, `pnAppID`, `ppchName`, `pnFileSizeInBytes`, `pSteamIDOwner`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `number` |
| `pnAppID` | `unknown` |
| `ppchName` | `unknown` |
| `pnFileSizeInBytes` | `number` |
| `pSteamIDOwner` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2361](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2361)

___

### GetUGCDownloadProgress

• **GetUGCDownloadProgress**: (`hContent`: `number`, `pnBytesDownloaded`: `number`, `pnBytesExpected`: `number`) => `boolean`

#### Type declaration

▸ (`hContent`, `pnBytesDownloaded`, `pnBytesExpected`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `number` |
| `pnBytesDownloaded` | `number` |
| `pnBytesExpected` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2360](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2360)

___

### GetUserPublishedItemVoteDetails

• **GetUserPublishedItemVoteDetails**: (`unPublishedFileId`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_fScore`: `number` ; `m_nReports`: `number` ; `m_nVotesAgainst`: `number` ; `m_nVotesFor`: `number` ; `m_unPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2383](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2383)

___

### IsCloudEnabledForAccount

• **IsCloudEnabledForAccount**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2356](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2356)

___

### IsCloudEnabledForApp

• **IsCloudEnabledForApp**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2357](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2357)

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

[index.d.ts:2385](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2385)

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

[index.d.ts:2365](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2365)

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

[index.d.ts:2358](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2358)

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

[index.d.ts:2343](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2343)

___

### SetUserPublishedFileAction

• **SetUserPublishedFileAction**: (`unPublishedFileId`: `number`, `eAction`: `EWorkshopFileAction`) => `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`, `eAction`): `Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |
| `eAction` | `EWorkshopFileAction` |

##### Returns

`Promise`<{ `m_eAction`: `EWorkshopFileAction` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2386](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2386)

___

### SubscribePublishedFile

• **SubscribePublishedFile**: (`unPublishedFileId`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2377](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2377)

___

### UGCDownload

• **UGCDownload**: (`hContent`: `number`, `unPriority`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `number`  }\>

#### Type declaration

▸ (`hContent`, `unPriority`): `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `number` |
| `unPriority` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `number`  }\>

#### Defined in

[index.d.ts:2359](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2359)

___

### UGCDownloadToLocation

• **UGCDownloadToLocation**: (`hContent`: `number`, `pchLocation`: `string`, `unPriority`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `number`  }\>

#### Type declaration

▸ (`hContent`, `pchLocation`, `unPriority`): `Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `number` |
| `pchLocation` | `string` |
| `unPriority` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_hFile`: `number` ; `m_nAppID`: `number` ; `m_nSizeInBytes`: `number` ; `m_pchFileName`: `string` ; `m_ulSteamIDOwner`: `number`  }\>

#### Defined in

[index.d.ts:2389](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2389)

___

### UGCRead

• **UGCRead**: (`hContent`: `number`, `pvData`: `unknown`, `cubDataToRead`: `number`, `cOffset`: `number`, `eAction`: `EUGCReadAction`) => `number`

#### Type declaration

▸ (`hContent`, `pvData`, `cubDataToRead`, `cOffset`, `eAction`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hContent` | `number` |
| `pvData` | `unknown` |
| `cubDataToRead` | `number` |
| `cOffset` | `number` |
| `eAction` | `EUGCReadAction` |

##### Returns

`number`

#### Defined in

[index.d.ts:2362](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2362)

___

### UnsubscribePublishedFile

• **UnsubscribePublishedFile**: (`unPublishedFileId`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2379](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2379)

___

### UpdatePublishedFileDescription

• **UpdatePublishedFileDescription**: (`updateHandle`: `number`, `pchDescription`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `pchDescription` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2370](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2370)

___

### UpdatePublishedFileFile

• **UpdatePublishedFileFile**: (`updateHandle`: `number`, `pchFile`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `pchFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2367](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2367)

___

### UpdatePublishedFilePreviewFile

• **UpdatePublishedFilePreviewFile**: (`updateHandle`: `number`, `pchPreviewFile`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchPreviewFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `pchPreviewFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2368](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2368)

___

### UpdatePublishedFileSetChangeDescription

• **UpdatePublishedFileSetChangeDescription**: (`updateHandle`: `number`, `pchChangeDescription`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchChangeDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `pchChangeDescription` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2380](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2380)

___

### UpdatePublishedFileTags

• **UpdatePublishedFileTags**: (`updateHandle`: `number`, `pTags`: `SteamParamStringArray_t`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pTags`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `pTags` | `SteamParamStringArray_t` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2372](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2372)

___

### UpdatePublishedFileTitle

• **UpdatePublishedFileTitle**: (`updateHandle`: `number`, `pchTitle`: `string`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pchTitle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `pchTitle` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2369](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2369)

___

### UpdatePublishedFileVisibility

• **UpdatePublishedFileVisibility**: (`updateHandle`: `number`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `eVisibility`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `eVisibility` | `ERemoteStoragePublishedFileVisibility` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2371](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2371)

___

### UpdateUserPublishedItemVote

• **UpdateUserPublishedItemVote**: (`unPublishedFileId`: `number`, `bVoteUp`: `boolean`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`unPublishedFileId`, `bVoteUp`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unPublishedFileId` | `number` |
| `bVoteUp` | `boolean` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2382](https://github.com/theace0296/steamworks-node/blob/14ac6b4/index.d.ts#L2382)
