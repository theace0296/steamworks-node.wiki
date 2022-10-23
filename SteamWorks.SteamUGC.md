# Interface: SteamUGC

[SteamWorksNamespace](../wiki/SteamWorks).SteamUGC

## Table of contents

### Properties

- [AddAppDependency](../wiki/SteamWorks.SteamUGC#addappdependency)
- [AddDependency](../wiki/SteamWorks.SteamUGC#adddependency)
- [AddExcludedTag](../wiki/SteamWorks.SteamUGC#addexcludedtag)
- [AddItemKeyValueTag](../wiki/SteamWorks.SteamUGC#additemkeyvaluetag)
- [AddItemPreviewFile](../wiki/SteamWorks.SteamUGC#additempreviewfile)
- [AddItemPreviewVideo](../wiki/SteamWorks.SteamUGC#additempreviewvideo)
- [AddItemToFavorites](../wiki/SteamWorks.SteamUGC#additemtofavorites)
- [AddRequiredKeyValueTag](../wiki/SteamWorks.SteamUGC#addrequiredkeyvaluetag)
- [AddRequiredTag](../wiki/SteamWorks.SteamUGC#addrequiredtag)
- [AddRequiredTagGroup](../wiki/SteamWorks.SteamUGC#addrequiredtaggroup)
- [BInitWorkshopForGameServer](../wiki/SteamWorks.SteamUGC#binitworkshopforgameserver)
- [CreateItem](../wiki/SteamWorks.SteamUGC#createitem)
- [CreateQueryAllUGCRequest](../wiki/SteamWorks.SteamUGC#createqueryallugcrequest)
- [CreateQueryUGCDetailsRequest](../wiki/SteamWorks.SteamUGC#createqueryugcdetailsrequest)
- [CreateQueryUserUGCRequest](../wiki/SteamWorks.SteamUGC#createqueryuserugcrequest)
- [DeleteItem](../wiki/SteamWorks.SteamUGC#deleteitem)
- [DownloadItem](../wiki/SteamWorks.SteamUGC#downloaditem)
- [GetAppDependencies](../wiki/SteamWorks.SteamUGC#getappdependencies)
- [GetItemDownloadInfo](../wiki/SteamWorks.SteamUGC#getitemdownloadinfo)
- [GetItemInstallInfo](../wiki/SteamWorks.SteamUGC#getiteminstallinfo)
- [GetItemState](../wiki/SteamWorks.SteamUGC#getitemstate)
- [GetItemUpdateProgress](../wiki/SteamWorks.SteamUGC#getitemupdateprogress)
- [GetNumSubscribedItems](../wiki/SteamWorks.SteamUGC#getnumsubscribeditems)
- [GetQueryUGCAdditionalPreview](../wiki/SteamWorks.SteamUGC#getqueryugcadditionalpreview)
- [GetQueryUGCChildren](../wiki/SteamWorks.SteamUGC#getqueryugcchildren)
- [GetQueryUGCKeyValueTag](../wiki/SteamWorks.SteamUGC#getqueryugckeyvaluetag)
- [GetQueryUGCMetadata](../wiki/SteamWorks.SteamUGC#getqueryugcmetadata)
- [GetQueryUGCNumAdditionalPreviews](../wiki/SteamWorks.SteamUGC#getqueryugcnumadditionalpreviews)
- [GetQueryUGCNumKeyValueTags](../wiki/SteamWorks.SteamUGC#getqueryugcnumkeyvaluetags)
- [GetQueryUGCNumTags](../wiki/SteamWorks.SteamUGC#getqueryugcnumtags)
- [GetQueryUGCPreviewURL](../wiki/SteamWorks.SteamUGC#getqueryugcpreviewurl)
- [GetQueryUGCResult](../wiki/SteamWorks.SteamUGC#getqueryugcresult)
- [GetQueryUGCStatistic](../wiki/SteamWorks.SteamUGC#getqueryugcstatistic)
- [GetQueryUGCTag](../wiki/SteamWorks.SteamUGC#getqueryugctag)
- [GetQueryUGCTagDisplayName](../wiki/SteamWorks.SteamUGC#getqueryugctagdisplayname)
- [GetSubscribedItems](../wiki/SteamWorks.SteamUGC#getsubscribeditems)
- [GetUserItemVote](../wiki/SteamWorks.SteamUGC#getuseritemvote)
- [GetWorkshopEULAStatus](../wiki/SteamWorks.SteamUGC#getworkshopeulastatus)
- [ReleaseQueryUGCRequest](../wiki/SteamWorks.SteamUGC#releasequeryugcrequest)
- [RemoveAllItemKeyValueTags](../wiki/SteamWorks.SteamUGC#removeallitemkeyvaluetags)
- [RemoveAppDependency](../wiki/SteamWorks.SteamUGC#removeappdependency)
- [RemoveDependency](../wiki/SteamWorks.SteamUGC#removedependency)
- [RemoveItemFromFavorites](../wiki/SteamWorks.SteamUGC#removeitemfromfavorites)
- [RemoveItemKeyValueTags](../wiki/SteamWorks.SteamUGC#removeitemkeyvaluetags)
- [RemoveItemPreview](../wiki/SteamWorks.SteamUGC#removeitempreview)
- [RequestUGCDetails](../wiki/SteamWorks.SteamUGC#requestugcdetails)
- [SendQueryUGCRequest](../wiki/SteamWorks.SteamUGC#sendqueryugcrequest)
- [SetAllowCachedResponse](../wiki/SteamWorks.SteamUGC#setallowcachedresponse)
- [SetAllowLegacyUpload](../wiki/SteamWorks.SteamUGC#setallowlegacyupload)
- [SetCloudFileNameFilter](../wiki/SteamWorks.SteamUGC#setcloudfilenamefilter)
- [SetItemContent](../wiki/SteamWorks.SteamUGC#setitemcontent)
- [SetItemDescription](../wiki/SteamWorks.SteamUGC#setitemdescription)
- [SetItemMetadata](../wiki/SteamWorks.SteamUGC#setitemmetadata)
- [SetItemPreview](../wiki/SteamWorks.SteamUGC#setitempreview)
- [SetItemTags](../wiki/SteamWorks.SteamUGC#setitemtags)
- [SetItemTitle](../wiki/SteamWorks.SteamUGC#setitemtitle)
- [SetItemUpdateLanguage](../wiki/SteamWorks.SteamUGC#setitemupdatelanguage)
- [SetItemVisibility](../wiki/SteamWorks.SteamUGC#setitemvisibility)
- [SetLanguage](../wiki/SteamWorks.SteamUGC#setlanguage)
- [SetMatchAnyTag](../wiki/SteamWorks.SteamUGC#setmatchanytag)
- [SetRankedByTrendDays](../wiki/SteamWorks.SteamUGC#setrankedbytrenddays)
- [SetReturnAdditionalPreviews](../wiki/SteamWorks.SteamUGC#setreturnadditionalpreviews)
- [SetReturnChildren](../wiki/SteamWorks.SteamUGC#setreturnchildren)
- [SetReturnKeyValueTags](../wiki/SteamWorks.SteamUGC#setreturnkeyvaluetags)
- [SetReturnLongDescription](../wiki/SteamWorks.SteamUGC#setreturnlongdescription)
- [SetReturnMetadata](../wiki/SteamWorks.SteamUGC#setreturnmetadata)
- [SetReturnOnlyIDs](../wiki/SteamWorks.SteamUGC#setreturnonlyids)
- [SetReturnPlaytimeStats](../wiki/SteamWorks.SteamUGC#setreturnplaytimestats)
- [SetReturnTotalOnly](../wiki/SteamWorks.SteamUGC#setreturntotalonly)
- [SetSearchText](../wiki/SteamWorks.SteamUGC#setsearchtext)
- [SetTimeCreatedDateRange](../wiki/SteamWorks.SteamUGC#settimecreateddaterange)
- [SetTimeUpdatedDateRange](../wiki/SteamWorks.SteamUGC#settimeupdateddaterange)
- [SetUserItemVote](../wiki/SteamWorks.SteamUGC#setuseritemvote)
- [ShowWorkshopEULA](../wiki/SteamWorks.SteamUGC#showworkshopeula)
- [StartItemUpdate](../wiki/SteamWorks.SteamUGC#startitemupdate)
- [StartPlaytimeTracking](../wiki/SteamWorks.SteamUGC#startplaytimetracking)
- [StopPlaytimeTracking](../wiki/SteamWorks.SteamUGC#stopplaytimetracking)
- [StopPlaytimeTrackingForAllItems](../wiki/SteamWorks.SteamUGC#stopplaytimetrackingforallitems)
- [SubmitItemUpdate](../wiki/SteamWorks.SteamUGC#submititemupdate)
- [SubscribeItem](../wiki/SteamWorks.SteamUGC#subscribeitem)
- [SuspendDownloads](../wiki/SteamWorks.SteamUGC#suspenddownloads)
- [UnsubscribeItem](../wiki/SteamWorks.SteamUGC#unsubscribeitem)
- [UpdateItemPreviewFile](../wiki/SteamWorks.SteamUGC#updateitempreviewfile)
- [UpdateItemPreviewVideo](../wiki/SteamWorks.SteamUGC#updateitempreviewvideo)

## Properties

### AddAppDependency

• **AddAppDependency**: (`nPublishedFileID`: `number`, `nAppID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `nAppID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |
| `nAppID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2714](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2714)

___

### AddDependency

• **AddDependency**: (`nParentPublishedFileID`: `number`, `nChildPublishedFileID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nParentPublishedFileID`, `nChildPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `number` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nParentPublishedFileID` | `number` |
| `nChildPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2712](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2712)

___

### AddExcludedTag

• **AddExcludedTag**: (`handle`: `number`, `pTagName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pTagName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pTagName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2655](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2655)

___

### AddItemKeyValueTag

• **AddItemKeyValueTag**: (`handle`: `number`, `pchKey`: `string`, `pchValue`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchKey`, `pchValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2687](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2687)

___

### AddItemPreviewFile

• **AddItemPreviewFile**: (`handle`: `number`, `pszPreviewFile`: `string`, `type`: `EItemPreviewType`) => `boolean`

#### Type declaration

▸ (`handle`, `pszPreviewFile`, `type`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pszPreviewFile` | `string` |
| `type` | `EItemPreviewType` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2688](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2688)

___

### AddItemPreviewVideo

• **AddItemPreviewVideo**: (`handle`: `number`, `pszVideoID`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pszVideoID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pszVideoID` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2689](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2689)

___

### AddItemToFavorites

• **AddItemToFavorites**: (`nAppId`: `number`, `nPublishedFileID`: `number`) => `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nAppId`, `nPublishedFileID`): `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppId` | `number` |
| `nPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2697](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2697)

___

### AddRequiredKeyValueTag

• **AddRequiredKeyValueTag**: (`handle`: `number`, `pKey`: `string`, `pValue`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pKey`, `pValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pKey` | `string` |
| `pValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2672](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2672)

___

### AddRequiredTag

• **AddRequiredTag**: (`handle`: `number`, `pTagName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pTagName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pTagName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2653](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2653)

___

### AddRequiredTagGroup

• **AddRequiredTagGroup**: (`handle`: `number`, `pTagGroups`: `unknown`) => `boolean`

#### Type declaration

▸ (`handle`, `pTagGroups`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pTagGroups` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2654](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2654)

___

### BInitWorkshopForGameServer

• **BInitWorkshopForGameServer**: (`unWorkshopDepotID`: `number`, `pszFolder`: `string`) => `boolean`

#### Type declaration

▸ (`unWorkshopDepotID`, `pszFolder`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unWorkshopDepotID` | `number` |
| `pszFolder` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2707](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2707)

___

### CreateItem

• **CreateItem**: (`nConsumerAppId`: `number`, `eFileType`: `EWorkshopFileType`) => `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nConsumerAppId`, `eFileType`): `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nConsumerAppId` | `number` |
| `eFileType` | `EWorkshopFileType` |

##### Returns

`Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2674](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2674)

___

### CreateQueryAllUGCRequest

• **CreateQueryAllUGCRequest**: (`eQueryType`: `EUGCQuery`, `eMatchingeMatchingUGCTypeFileType`: `EUGCMatchingUGCType`, `nCreatorAppID`: `number`, `nConsumerAppID`: `number`, `unPage`: `number`) => `number`

#### Type declaration

▸ (`eQueryType`, `eMatchingeMatchingUGCTypeFileType`, `nCreatorAppID`, `nConsumerAppID`, `unPage`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eQueryType` | `EUGCQuery` |
| `eMatchingeMatchingUGCTypeFileType` | `EUGCMatchingUGCType` |
| `nCreatorAppID` | `number` |
| `nConsumerAppID` | `number` |
| `unPage` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2637](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2637)

___

### CreateQueryUGCDetailsRequest

• **CreateQueryUGCDetailsRequest**: (`unNumPublishedFileIDs`: `number`) => `number`

#### Type declaration

▸ (`unNumPublishedFileIDs`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unNumPublishedFileIDs` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2638](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2638)

___

### CreateQueryUserUGCRequest

• **CreateQueryUserUGCRequest**: (`unAccountID`: `number`, `eListType`: `EUserUGCList`, `eMatchingUGCType`: `EUGCMatchingUGCType`, `eSortOrder`: `EUserUGCListSortOrder`, `nCreatorAppID`: `number`, `nConsumerAppID`: `number`, `unPage`: `number`) => `number`

#### Type declaration

▸ (`unAccountID`, `eListType`, `eMatchingUGCType`, `eSortOrder`, `nCreatorAppID`, `nConsumerAppID`, `unPage`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unAccountID` | `number` |
| `eListType` | `EUserUGCList` |
| `eMatchingUGCType` | `EUGCMatchingUGCType` |
| `eSortOrder` | `EUserUGCListSortOrder` |
| `nCreatorAppID` | `number` |
| `nConsumerAppID` | `number` |
| `unPage` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2636](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2636)

___

### DeleteItem

• **DeleteItem**: (`nPublishedFileID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2717](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2717)

___

### DownloadItem

• **DownloadItem**: (`nPublishedFileID`: `number`, `bHighPriority`: `boolean`) => `boolean`

#### Type declaration

▸ (`nPublishedFileID`, `bHighPriority`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |
| `bHighPriority` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2706](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2706)

___

### GetAppDependencies

• **GetAppDependencies**: (`nPublishedFileID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nNumAppDependencies`: `number` ; `m_nPublishedFileId`: `number` ; `m_nTotalNumAppDependencies`: `number` ; `m_rgAppIDs`: `unknown`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nNumAppDependencies`: `number` ; `m_nPublishedFileId`: `number` ; `m_nTotalNumAppDependencies`: `number` ; `m_rgAppIDs`: `unknown`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nNumAppDependencies`: `number` ; `m_nPublishedFileId`: `number` ; `m_nTotalNumAppDependencies`: `number` ; `m_rgAppIDs`: `unknown`  }\>

#### Defined in

[index.d.ts:2716](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2716)

___

### GetItemDownloadInfo

• **GetItemDownloadInfo**: (`nPublishedFileID`: `number`, `punBytesDownloaded`: `number`, `punBytesTotal`: `number`) => `boolean`

#### Type declaration

▸ (`nPublishedFileID`, `punBytesDownloaded`, `punBytesTotal`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |
| `punBytesDownloaded` | `number` |
| `punBytesTotal` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2705](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2705)

___

### GetItemInstallInfo

• **GetItemInstallInfo**: (`nPublishedFileID`: `number`, `punSizeOnDisk`: `number`, `pchFolder`: `string`, `cchFolderSize`: `number`, `punTimeStamp`: `number`) => `boolean`

#### Type declaration

▸ (`nPublishedFileID`, `punSizeOnDisk`, `pchFolder`, `cchFolderSize`, `punTimeStamp`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |
| `punSizeOnDisk` | `number` |
| `pchFolder` | `string` |
| `cchFolderSize` | `number` |
| `punTimeStamp` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2704](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2704)

___

### GetItemState

• **GetItemState**: (`nPublishedFileID`: `number`) => `number`

#### Type declaration

▸ (`nPublishedFileID`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2703](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2703)

___

### GetItemUpdateProgress

• **GetItemUpdateProgress**: (`handle`: `number`, `punBytesProcessed`: `number`, `punBytesTotal`: `number`) => `EItemUpdateStatus`

#### Type declaration

▸ (`handle`, `punBytesProcessed`, `punBytesTotal`): `EItemUpdateStatus`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `punBytesProcessed` | `number` |
| `punBytesTotal` | `number` |

##### Returns

`EItemUpdateStatus`

#### Defined in

[index.d.ts:2694](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2694)

___

### GetNumSubscribedItems

• **GetNumSubscribedItems**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2701](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2701)

___

### GetQueryUGCAdditionalPreview

• **GetQueryUGCAdditionalPreview**: (`handle`: `number`, `index`: `number`, `previewIndex`: `number`, `pchURLOrVideoID`: `string`, `cchURLSize`: `number`, `pchOriginalFileName`: `string`, `cchOriginalFileNameSize`: `number`, `pPreviewType`: `unknown`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `previewIndex`, `pchURLOrVideoID`, `cchURLSize`, `pchOriginalFileName`, `cchOriginalFileNameSize`, `pPreviewType`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `previewIndex` | `number` |
| `pchURLOrVideoID` | `string` |
| `cchURLSize` | `number` |
| `pchOriginalFileName` | `string` |
| `cchOriginalFileNameSize` | `number` |
| `pPreviewType` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2649](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2649)

___

### GetQueryUGCChildren

• **GetQueryUGCChildren**: (`handle`: `number`, `index`: `number`, `cMaxEntries`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `cMaxEntries`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `cMaxEntries` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2646](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2646)

___

### GetQueryUGCKeyValueTag

• **GetQueryUGCKeyValueTag**: (`handle`: `number`, `index`: `number`, `keyValueTagIndex`: `number`, `pchKey`: `string`, `cchKeySize`: `number`, `pchValue`: `string`, `cchValueSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `keyValueTagIndex`, `pchKey`, `cchKeySize`, `pchValue`, `cchValueSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `keyValueTagIndex` | `number` |
| `pchKey` | `string` |
| `cchKeySize` | `number` |
| `pchValue` | `string` |
| `cchValueSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2651](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2651)

___

### GetQueryUGCMetadata

• **GetQueryUGCMetadata**: (`handle`: `number`, `index`: `number`, `pchMetadata`: `string`, `cchMetadatasize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pchMetadata`, `cchMetadatasize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `pchMetadata` | `string` |
| `cchMetadatasize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2645](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2645)

___

### GetQueryUGCNumAdditionalPreviews

• **GetQueryUGCNumAdditionalPreviews**: (`handle`: `number`, `index`: `number`) => `number`

#### Type declaration

▸ (`handle`, `index`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2648](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2648)

___

### GetQueryUGCNumKeyValueTags

• **GetQueryUGCNumKeyValueTags**: (`handle`: `number`, `index`: `number`) => `number`

#### Type declaration

▸ (`handle`, `index`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2650](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2650)

___

### GetQueryUGCNumTags

• **GetQueryUGCNumTags**: (`handle`: `number`, `index`: `number`) => `number`

#### Type declaration

▸ (`handle`, `index`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2641](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2641)

___

### GetQueryUGCPreviewURL

• **GetQueryUGCPreviewURL**: (`handle`: `number`, `index`: `number`, `pchURL`: `string`, `cchURLSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pchURL`, `cchURLSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `pchURL` | `string` |
| `cchURLSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2644](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2644)

___

### GetQueryUGCResult

• **GetQueryUGCResult**: (`handle`: `number`, `index`: `number`, `pDetails`: `SteamUGCDetails_t`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pDetails`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `pDetails` | `SteamUGCDetails_t` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2640](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2640)

___

### GetQueryUGCStatistic

• **GetQueryUGCStatistic**: (`handle`: `number`, `index`: `number`, `eStatType`: `EItemStatistic`, `pStatValue`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `eStatType`, `pStatValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `eStatType` | `EItemStatistic` |
| `pStatValue` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2647](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2647)

___

### GetQueryUGCTag

• **GetQueryUGCTag**: (`handle`: `number`, `index`: `number`, `indexTag`: `number`, `pchValue`: `string`, `cchValueSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `indexTag`, `pchValue`, `cchValueSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `indexTag` | `number` |
| `pchValue` | `string` |
| `cchValueSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2642](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2642)

___

### GetQueryUGCTagDisplayName

• **GetQueryUGCTagDisplayName**: (`handle`: `number`, `index`: `number`, `indexTag`: `number`, `pchValue`: `string`, `cchValueSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `indexTag`, `pchValue`, `cchValueSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `indexTag` | `number` |
| `pchValue` | `string` |
| `cchValueSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2643](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2643)

___

### GetSubscribedItems

• **GetSubscribedItems**: (`cMaxEntries`: `number`) => `number`

#### Type declaration

▸ (`cMaxEntries`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `cMaxEntries` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2702](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2702)

___

### GetUserItemVote

• **GetUserItemVote**: (`nPublishedFileID`: `number`) => `Promise`<{ `m_bVoteSkipped`: `boolean` ; `m_bVotedDown`: `boolean` ; `m_bVotedUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_bVoteSkipped`: `boolean` ; `m_bVotedDown`: `boolean` ; `m_bVotedUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_bVoteSkipped`: `boolean` ; `m_bVotedDown`: `boolean` ; `m_bVotedUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2696](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2696)

___

### GetWorkshopEULAStatus

• **GetWorkshopEULAStatus**: () => `Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

##### Returns

`Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

#### Defined in

[index.d.ts:2719](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2719)

___

### ReleaseQueryUGCRequest

• **ReleaseQueryUGCRequest**: (`handle`: `number`) => `boolean`

#### Type declaration

▸ (`handle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2652](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2652)

___

### RemoveAllItemKeyValueTags

• **RemoveAllItemKeyValueTags**: (`handle`: `number`) => `boolean`

#### Type declaration

▸ (`handle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2685](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2685)

___

### RemoveAppDependency

• **RemoveAppDependency**: (`nPublishedFileID`: `number`, `nAppID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `nAppID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |
| `nAppID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2715](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2715)

___

### RemoveDependency

• **RemoveDependency**: (`nParentPublishedFileID`: `number`, `nChildPublishedFileID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nParentPublishedFileID`, `nChildPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `number` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nParentPublishedFileID` | `number` |
| `nChildPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `number` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2713](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2713)

___

### RemoveItemFromFavorites

• **RemoveItemFromFavorites**: (`nAppId`: `number`, `nPublishedFileID`: `number`) => `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nAppId`, `nPublishedFileID`): `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppId` | `number` |
| `nPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2698](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2698)

___

### RemoveItemKeyValueTags

• **RemoveItemKeyValueTags**: (`handle`: `number`, `pchKey`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchKey`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchKey` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2686](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2686)

___

### RemoveItemPreview

• **RemoveItemPreview**: (`handle`: `number`, `index`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2692](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2692)

___

### RequestUGCDetails

• **RequestUGCDetails**: (`nPublishedFileID`: `number`, `unMaxAgeSeconds`: `number`) => `Promise`<{ `m_bCachedData`: `boolean` ; `m_details`: `SteamUGCDetails_t`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `unMaxAgeSeconds`): `Promise`<{ `m_bCachedData`: `boolean` ; `m_details`: `SteamUGCDetails_t`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |
| `unMaxAgeSeconds` | `number` |

##### Returns

`Promise`<{ `m_bCachedData`: `boolean` ; `m_details`: `SteamUGCDetails_t`  }\>

#### Defined in

[index.d.ts:2673](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2673)

___

### SendQueryUGCRequest

• **SendQueryUGCRequest**: (`handle`: `number`) => `Promise`<{ `m_bCachedData`: `boolean` ; `m_eResult`: `EResult` ; `m_handle`: `number` ; `m_rgchNextCursor`: `string` ; `m_unNumResultsReturned`: `number` ; `m_unTotalMatchingResults`: `number`  }\>

#### Type declaration

▸ (`handle`): `Promise`<{ `m_bCachedData`: `boolean` ; `m_eResult`: `EResult` ; `m_handle`: `number` ; `m_rgchNextCursor`: `string` ; `m_unNumResultsReturned`: `number` ; `m_unTotalMatchingResults`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |

##### Returns

`Promise`<{ `m_bCachedData`: `boolean` ; `m_eResult`: `EResult` ; `m_handle`: `number` ; `m_rgchNextCursor`: `string` ; `m_unNumResultsReturned`: `number` ; `m_unTotalMatchingResults`: `number`  }\>

#### Defined in

[index.d.ts:2639](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2639)

___

### SetAllowCachedResponse

• **SetAllowCachedResponse**: (`handle`: `number`, `unMaxAgeSeconds`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `unMaxAgeSeconds`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `unMaxAgeSeconds` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2665](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2665)

___

### SetAllowLegacyUpload

• **SetAllowLegacyUpload**: (`handle`: `number`, `bAllowLegacyUpload`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bAllowLegacyUpload`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bAllowLegacyUpload` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2684](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2684)

___

### SetCloudFileNameFilter

• **SetCloudFileNameFilter**: (`handle`: `number`, `pMatchCloudFileName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pMatchCloudFileName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pMatchCloudFileName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2666](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2666)

___

### SetItemContent

• **SetItemContent**: (`handle`: `number`, `pszContentFolder`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pszContentFolder`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pszContentFolder` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2682](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2682)

___

### SetItemDescription

• **SetItemDescription**: (`handle`: `number`, `pchDescription`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchDescription` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2677](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2677)

___

### SetItemMetadata

• **SetItemMetadata**: (`handle`: `number`, `pchMetaData`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchMetaData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchMetaData` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2679](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2679)

___

### SetItemPreview

• **SetItemPreview**: (`handle`: `number`, `pszPreviewFile`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pszPreviewFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pszPreviewFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2683](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2683)

___

### SetItemTags

• **SetItemTags**: (`updateHandle`: `number`, `pTags`: `unknown`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pTags`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `number` |
| `pTags` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2681](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2681)

___

### SetItemTitle

• **SetItemTitle**: (`handle`: `number`, `pchTitle`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchTitle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchTitle` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2676](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2676)

___

### SetItemUpdateLanguage

• **SetItemUpdateLanguage**: (`handle`: `number`, `pchLanguage`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchLanguage`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchLanguage` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2678](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2678)

___

### SetItemVisibility

• **SetItemVisibility**: (`handle`: `number`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`) => `boolean`

#### Type declaration

▸ (`handle`, `eVisibility`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `eVisibility` | `ERemoteStoragePublishedFileVisibility` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2680](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2680)

___

### SetLanguage

• **SetLanguage**: (`handle`: `number`, `pchLanguage`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchLanguage`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchLanguage` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2664](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2664)

___

### SetMatchAnyTag

• **SetMatchAnyTag**: (`handle`: `number`, `bMatchAnyTag`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bMatchAnyTag`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bMatchAnyTag` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2667](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2667)

___

### SetRankedByTrendDays

• **SetRankedByTrendDays**: (`handle`: `number`, `unDays`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `unDays`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `unDays` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2669](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2669)

___

### SetReturnAdditionalPreviews

• **SetReturnAdditionalPreviews**: (`handle`: `number`, `bReturnAdditionalPreviews`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnAdditionalPreviews`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bReturnAdditionalPreviews` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2661](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2661)

___

### SetReturnChildren

• **SetReturnChildren**: (`handle`: `number`, `bReturnChildren`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnChildren`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bReturnChildren` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2660](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2660)

___

### SetReturnKeyValueTags

• **SetReturnKeyValueTags**: (`handle`: `number`, `bReturnKeyValueTags`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnKeyValueTags`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bReturnKeyValueTags` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2657](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2657)

___

### SetReturnLongDescription

• **SetReturnLongDescription**: (`handle`: `number`, `bReturnLongDescription`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnLongDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bReturnLongDescription` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2658](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2658)

___

### SetReturnMetadata

• **SetReturnMetadata**: (`handle`: `number`, `bReturnMetadata`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnMetadata`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bReturnMetadata` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2659](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2659)

___

### SetReturnOnlyIDs

• **SetReturnOnlyIDs**: (`handle`: `number`, `bReturnOnlyIDs`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnOnlyIDs`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bReturnOnlyIDs` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2656](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2656)

___

### SetReturnPlaytimeStats

• **SetReturnPlaytimeStats**: (`handle`: `number`, `unDays`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `unDays`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `unDays` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2663](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2663)

___

### SetReturnTotalOnly

• **SetReturnTotalOnly**: (`handle`: `number`, `bReturnTotalOnly`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnTotalOnly`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `bReturnTotalOnly` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2662](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2662)

___

### SetSearchText

• **SetSearchText**: (`handle`: `number`, `pSearchText`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pSearchText`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pSearchText` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2668](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2668)

___

### SetTimeCreatedDateRange

• **SetTimeCreatedDateRange**: (`handle`: `number`, `rtStart`: `number`, `rtEnd`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `rtStart`, `rtEnd`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `rtStart` | `number` |
| `rtEnd` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2670](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2670)

___

### SetTimeUpdatedDateRange

• **SetTimeUpdatedDateRange**: (`handle`: `number`, `rtStart`: `number`, `rtEnd`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `rtStart`, `rtEnd`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `rtStart` | `number` |
| `rtEnd` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2671](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2671)

___

### SetUserItemVote

• **SetUserItemVote**: (`nPublishedFileID`: `number`, `bVoteUp`: `boolean`) => `Promise`<{ `m_bVoteUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `bVoteUp`): `Promise`<{ `m_bVoteUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |
| `bVoteUp` | `boolean` |

##### Returns

`Promise`<{ `m_bVoteUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2695](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2695)

___

### ShowWorkshopEULA

• **ShowWorkshopEULA**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2718](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2718)

___

### StartItemUpdate

• **StartItemUpdate**: (`nConsumerAppId`: `number`, `nPublishedFileID`: `number`) => `number`

#### Type declaration

▸ (`nConsumerAppId`, `nPublishedFileID`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nConsumerAppId` | `number` |
| `nPublishedFileID` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2675](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2675)

___

### StartPlaytimeTracking

• **StartPlaytimeTracking**: (`unNumPublishedFileIDs`: `number`) => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (`unNumPublishedFileIDs`): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unNumPublishedFileIDs` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2709](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2709)

___

### StopPlaytimeTracking

• **StopPlaytimeTracking**: (`unNumPublishedFileIDs`: `number`) => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (`unNumPublishedFileIDs`): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `unNumPublishedFileIDs` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2710](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2710)

___

### StopPlaytimeTrackingForAllItems

• **StopPlaytimeTrackingForAllItems**: () => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2711](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2711)

___

### SubmitItemUpdate

• **SubmitItemUpdate**: (`handle`: `number`, `pchChangeNote`: `string`) => `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`handle`, `pchChangeNote`): `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `pchChangeNote` | `string` |

##### Returns

`Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2693](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2693)

___

### SubscribeItem

• **SubscribeItem**: (`nPublishedFileID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2699](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2699)

___

### SuspendDownloads

• **SuspendDownloads**: (`bSuspend`: `boolean`) => `undefined`

#### Type declaration

▸ (`bSuspend`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bSuspend` | `boolean` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2708](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2708)

___

### UnsubscribeItem

• **UnsubscribeItem**: (`nPublishedFileID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `number`  }\>

#### Defined in

[index.d.ts:2700](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2700)

___

### UpdateItemPreviewFile

• **UpdateItemPreviewFile**: (`handle`: `number`, `index`: `number`, `pszPreviewFile`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pszPreviewFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `pszPreviewFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2690](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2690)

___

### UpdateItemPreviewVideo

• **UpdateItemPreviewVideo**: (`handle`: `number`, `index`: `number`, `pszVideoID`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pszVideoID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `number` |
| `index` | `number` |
| `pszVideoID` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2691](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2691)
