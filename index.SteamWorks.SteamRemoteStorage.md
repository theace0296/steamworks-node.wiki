# Interface: SteamRemoteStorage

[index](../wiki/index).[SteamWorksNamespace](../wiki/index.SteamWorks).SteamRemoteStorage

## Table of contents

### Properties

- [BeginFileWriteBatch](../wiki/index.SteamWorks.SteamRemoteStorage#beginfilewritebatch-1)
- [CommitPublishedFileUpdate](../wiki/index.SteamWorks.SteamRemoteStorage#commitpublishedfileupdate-1)
- [CreatePublishedFileUpdateRequest](../wiki/index.SteamWorks.SteamRemoteStorage#createpublishedfileupdaterequest-1)
- [DeletePublishedFile](../wiki/index.SteamWorks.SteamRemoteStorage#deletepublishedfile-1)
- [EndFileWriteBatch](../wiki/index.SteamWorks.SteamRemoteStorage#endfilewritebatch-1)
- [EnumeratePublishedFilesByUserAction](../wiki/index.SteamWorks.SteamRemoteStorage#enumeratepublishedfilesbyuseraction-1)
- [EnumeratePublishedWorkshopFiles](../wiki/index.SteamWorks.SteamRemoteStorage#enumeratepublishedworkshopfiles-1)
- [EnumerateUserPublishedFiles](../wiki/index.SteamWorks.SteamRemoteStorage#enumerateuserpublishedfiles-1)
- [EnumerateUserSharedWorkshopFiles](../wiki/index.SteamWorks.SteamRemoteStorage#enumerateusersharedworkshopfiles-1)
- [EnumerateUserSubscribedFiles](../wiki/index.SteamWorks.SteamRemoteStorage#enumerateusersubscribedfiles-1)
- [FileDelete](../wiki/index.SteamWorks.SteamRemoteStorage#filedelete-1)
- [FileExists](../wiki/index.SteamWorks.SteamRemoteStorage#fileexists-1)
- [FileForget](../wiki/index.SteamWorks.SteamRemoteStorage#fileforget-1)
- [FilePersisted](../wiki/index.SteamWorks.SteamRemoteStorage#filepersisted-1)
- [FileRead](../wiki/index.SteamWorks.SteamRemoteStorage#fileread-1)
- [FileReadAsync](../wiki/index.SteamWorks.SteamRemoteStorage#filereadasync-1)
- [FileReadAsyncComplete](../wiki/index.SteamWorks.SteamRemoteStorage#filereadasynccomplete-1)
- [FileShare](../wiki/index.SteamWorks.SteamRemoteStorage#fileshare-1)
- [FileWrite](../wiki/index.SteamWorks.SteamRemoteStorage#filewrite-1)
- [FileWriteAsync](../wiki/index.SteamWorks.SteamRemoteStorage#filewriteasync-1)
- [FileWriteStreamCancel](../wiki/index.SteamWorks.SteamRemoteStorage#filewritestreamcancel-1)
- [FileWriteStreamClose](../wiki/index.SteamWorks.SteamRemoteStorage#filewritestreamclose-1)
- [FileWriteStreamOpen](../wiki/index.SteamWorks.SteamRemoteStorage#filewritestreamopen-1)
- [FileWriteStreamWriteChunk](../wiki/index.SteamWorks.SteamRemoteStorage#filewritestreamwritechunk-1)
- [GetCachedUGCCount](../wiki/index.SteamWorks.SteamRemoteStorage#getcachedugccount-1)
- [GetCachedUGCHandle](../wiki/index.SteamWorks.SteamRemoteStorage#getcachedugchandle-1)
- [GetFileCount](../wiki/index.SteamWorks.SteamRemoteStorage#getfilecount-1)
- [GetFileNameAndSize](../wiki/index.SteamWorks.SteamRemoteStorage#getfilenameandsize-1)
- [GetFileSize](../wiki/index.SteamWorks.SteamRemoteStorage#getfilesize-1)
- [GetFileTimestamp](../wiki/index.SteamWorks.SteamRemoteStorage#getfiletimestamp-1)
- [GetLocalFileChange](../wiki/index.SteamWorks.SteamRemoteStorage#getlocalfilechange-1)
- [GetLocalFileChangeCount](../wiki/index.SteamWorks.SteamRemoteStorage#getlocalfilechangecount-1)
- [GetPublishedFileDetails](../wiki/index.SteamWorks.SteamRemoteStorage#getpublishedfiledetails-1)
- [GetPublishedItemVoteDetails](../wiki/index.SteamWorks.SteamRemoteStorage#getpublisheditemvotedetails-1)
- [GetQuota](../wiki/index.SteamWorks.SteamRemoteStorage#getquota-1)
- [GetSyncPlatforms](../wiki/index.SteamWorks.SteamRemoteStorage#getsyncplatforms-1)
- [GetUGCDetails](../wiki/index.SteamWorks.SteamRemoteStorage#getugcdetails-1)
- [GetUGCDownloadProgress](../wiki/index.SteamWorks.SteamRemoteStorage#getugcdownloadprogress-1)
- [GetUserPublishedItemVoteDetails](../wiki/index.SteamWorks.SteamRemoteStorage#getuserpublisheditemvotedetails-1)
- [IsCloudEnabledForAccount](../wiki/index.SteamWorks.SteamRemoteStorage#iscloudenabledforaccount-1)
- [IsCloudEnabledForApp](../wiki/index.SteamWorks.SteamRemoteStorage#iscloudenabledforapp-1)
- [PublishVideo](../wiki/index.SteamWorks.SteamRemoteStorage#publishvideo-1)
- [PublishWorkshopFile](../wiki/index.SteamWorks.SteamRemoteStorage#publishworkshopfile-1)
- [SetCloudEnabledForApp](../wiki/index.SteamWorks.SteamRemoteStorage#setcloudenabledforapp-1)
- [SetSyncPlatforms](../wiki/index.SteamWorks.SteamRemoteStorage#setsyncplatforms-1)
- [SetUserPublishedFileAction](../wiki/index.SteamWorks.SteamRemoteStorage#setuserpublishedfileaction-1)
- [SubscribePublishedFile](../wiki/index.SteamWorks.SteamRemoteStorage#subscribepublishedfile-1)
- [UGCDownload](../wiki/index.SteamWorks.SteamRemoteStorage#ugcdownload-1)
- [UGCDownloadToLocation](../wiki/index.SteamWorks.SteamRemoteStorage#ugcdownloadtolocation-1)
- [UGCRead](../wiki/index.SteamWorks.SteamRemoteStorage#ugcread-1)
- [UnsubscribePublishedFile](../wiki/index.SteamWorks.SteamRemoteStorage#unsubscribepublishedfile-1)
- [UpdatePublishedFileDescription](../wiki/index.SteamWorks.SteamRemoteStorage#updatepublishedfiledescription-1)
- [UpdatePublishedFileFile](../wiki/index.SteamWorks.SteamRemoteStorage#updatepublishedfilefile-1)
- [UpdatePublishedFilePreviewFile](../wiki/index.SteamWorks.SteamRemoteStorage#updatepublishedfilepreviewfile-1)
- [UpdatePublishedFileSetChangeDescription](../wiki/index.SteamWorks.SteamRemoteStorage#updatepublishedfilesetchangedescription-1)
- [UpdatePublishedFileTags](../wiki/index.SteamWorks.SteamRemoteStorage#updatepublishedfiletags-1)
- [UpdatePublishedFileTitle](../wiki/index.SteamWorks.SteamRemoteStorage#updatepublishedfiletitle-1)
- [UpdatePublishedFileVisibility](../wiki/index.SteamWorks.SteamRemoteStorage#updatepublishedfilevisibility-1)
- [UpdateUserPublishedItemVote](../wiki/index.SteamWorks.SteamRemoteStorage#updateuserpublisheditemvote-1)

## Properties

### BeginFileWriteBatch

• **BeginFileWriteBatch**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:811](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L811)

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

[index.d.ts:792](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L792)

___

### CreatePublishedFileUpdateRequest

• **CreatePublishedFileUpdateRequest**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:785](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L785)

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

[index.d.ts:794](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L794)

___

### EndFileWriteBatch

• **EndFileWriteBatch**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:812](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L812)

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

[index.d.ts:806](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L806)

___

### EnumeratePublishedWorkshopFiles

• **EnumeratePublishedWorkshopFiles**: (`eEnumerationType`: `EWorkshopEnumerationType`, `unStartIndex`: `number`, `unCount`: `number`, `unDays`: `number`, `pTags`: `unknown`, `pUserTags`: `unknown`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgScore`: `number` ; `m_unStartIndex`: `number`  }\>

#### Type declaration

▸ (`eEnumerationType`, `unStartIndex`, `unCount`, `unDays`, `pTags`, `pUserTags`): `Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgScore`: `number` ; `m_unStartIndex`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `eEnumerationType` | `EWorkshopEnumerationType` |
| `unStartIndex` | `number` |
| `unCount` | `number` |
| `unDays` | `number` |
| `pTags` | `unknown` |
| `pUserTags` | `unknown` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nAppId`: `number` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[] ; `m_rgScore`: `number` ; `m_unStartIndex`: `number`  }\>

#### Defined in

[index.d.ts:807](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L807)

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

[index.d.ts:795](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L795)

___

### EnumerateUserSharedWorkshopFiles

• **EnumerateUserSharedWorkshopFiles**: (`steamId`: `unknown`, `unStartIndex`: `number`, `pRequiredTags`: `unknown`, `pExcludedTags`: `unknown`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

#### Type declaration

▸ (`steamId`, `unStartIndex`, `pRequiredTags`, `pExcludedTags`): `Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamId` | `unknown` |
| `unStartIndex` | `number` |
| `pRequiredTags` | `unknown` |
| `pExcludedTags` | `unknown` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nResultsReturned`: `number` ; `m_nTotalResultCount`: `number` ; `m_rgPublishedFileId`: `number`[]  }\>

#### Defined in

[index.d.ts:803](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L803)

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

[index.d.ts:797](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L797)

___

### FileDelete

• **FileDelete**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:760](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L760)

___

### FileExists

• **FileExists**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:767](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L767)

___

### FileForget

• **FileForget**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:759](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L759)

___

### FilePersisted

• **FilePersisted**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:768](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L768)

___

### FileRead

• **FileRead**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:755](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L755)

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

[index.d.ts:757](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L757)

___

### FileReadAsyncComplete

• **FileReadAsyncComplete**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:758](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L758)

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

[index.d.ts:761](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L761)

___

### FileWrite

• **FileWrite**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:754](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L754)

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

[index.d.ts:756](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L756)

___

### FileWriteStreamCancel

• **FileWriteStreamCancel**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:766](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L766)

___

### FileWriteStreamClose

• **FileWriteStreamClose**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:765](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L765)

___

### FileWriteStreamOpen

• **FileWriteStreamOpen**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:763](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L763)

___

### FileWriteStreamWriteChunk

• **FileWriteStreamWriteChunk**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:764](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L764)

___

### GetCachedUGCCount

• **GetCachedUGCCount**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:782](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L782)

___

### GetCachedUGCHandle

• **GetCachedUGCHandle**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:783](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L783)

___

### GetFileCount

• **GetFileCount**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:772](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L772)

___

### GetFileNameAndSize

• **GetFileNameAndSize**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:773](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L773)

___

### GetFileSize

• **GetFileSize**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:769](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L769)

___

### GetFileTimestamp

• **GetFileTimestamp**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:770](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L770)

___

### GetLocalFileChange

• **GetLocalFileChange**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:810](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L810)

___

### GetLocalFileChangeCount

• **GetLocalFileChangeCount**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:809](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L809)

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

[index.d.ts:793](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L793)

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

[index.d.ts:800](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L800)

___

### GetQuota

• **GetQuota**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:774](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L774)

___

### GetSyncPlatforms

• **GetSyncPlatforms**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:771](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L771)

___

### GetUGCDetails

• **GetUGCDetails**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:780](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L780)

___

### GetUGCDownloadProgress

• **GetUGCDownloadProgress**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:779](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L779)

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

[index.d.ts:802](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L802)

___

### IsCloudEnabledForAccount

• **IsCloudEnabledForAccount**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:775](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L775)

___

### IsCloudEnabledForApp

• **IsCloudEnabledForApp**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:776](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L776)

___

### PublishVideo

• **PublishVideo**: (`eVideoProvider`: `EWorkshopVideoProvider`, `pchVideoAccount`: `string`, `pchVideoIdentifier`: `string`, `pchPreviewFile`: `string`, `nConsumerAppId`: `number`, `pchTitle`: `string`, `pchDescription`: `string`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`, `pTags`: `unknown`) => `Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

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
| `pTags` | `unknown` |

##### Returns

`Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

#### Defined in

[index.d.ts:804](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L804)

___

### PublishWorkshopFile

• **PublishWorkshopFile**: (`pchFile`: `string`, `pchPreviewFile`: `string`, `nConsumerAppId`: `number`, `pchTitle`: `string`, `pchDescription`: `string`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`, `pTags`: `unknown`, `eWorkshopFileType`: `EWorkshopFileType`) => `Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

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
| `pTags` | `unknown` |
| `eWorkshopFileType` | `EWorkshopFileType` |

##### Returns

`Promise`<{ `m_bPreview`: `boolean` ; `m_dPercentFile`: `number`  }\>

#### Defined in

[index.d.ts:784](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L784)

___

### SetCloudEnabledForApp

• **SetCloudEnabledForApp**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:777](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L777)

___

### SetSyncPlatforms

• **SetSyncPlatforms**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:762](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L762)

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

[index.d.ts:805](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L805)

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

[index.d.ts:796](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L796)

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

[index.d.ts:778](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L778)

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

[index.d.ts:808](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L808)

___

### UGCRead

• **UGCRead**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:781](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L781)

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

[index.d.ts:798](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L798)

___

### UpdatePublishedFileDescription

• **UpdatePublishedFileDescription**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:789](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L789)

___

### UpdatePublishedFileFile

• **UpdatePublishedFileFile**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:786](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L786)

___

### UpdatePublishedFilePreviewFile

• **UpdatePublishedFilePreviewFile**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:787](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L787)

___

### UpdatePublishedFileSetChangeDescription

• **UpdatePublishedFileSetChangeDescription**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:799](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L799)

___

### UpdatePublishedFileTags

• **UpdatePublishedFileTags**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:791](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L791)

___

### UpdatePublishedFileTitle

• **UpdatePublishedFileTitle**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:788](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L788)

___

### UpdatePublishedFileVisibility

• **UpdatePublishedFileVisibility**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:790](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L790)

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

[index.d.ts:801](https://github.com/theace0296/steamworks-node/blob/1cb8b90/index.d.ts#L801)
