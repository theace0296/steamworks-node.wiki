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

• **AddAppDependency**: (`nPublishedFileID`: `bigint`, `nAppID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `nAppID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |
| `nAppID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2738](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2738)

___

### AddDependency

• **AddDependency**: (`nParentPublishedFileID`: `bigint`, `nChildPublishedFileID`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `bigint` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nParentPublishedFileID`, `nChildPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `bigint` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nParentPublishedFileID` | `bigint` |
| `nChildPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `bigint` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2736](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2736)

___

### AddExcludedTag

• **AddExcludedTag**: (`handle`: `bigint`, `pTagName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pTagName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pTagName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2679](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2679)

___

### AddItemKeyValueTag

• **AddItemKeyValueTag**: (`handle`: `bigint`, `pchKey`: `string`, `pchValue`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchKey`, `pchValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchKey` | `string` |
| `pchValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2711](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2711)

___

### AddItemPreviewFile

• **AddItemPreviewFile**: (`handle`: `bigint`, `pszPreviewFile`: `string`, `type`: `EItemPreviewType`) => `boolean`

#### Type declaration

▸ (`handle`, `pszPreviewFile`, `type`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pszPreviewFile` | `string` |
| `type` | `EItemPreviewType` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2712](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2712)

___

### AddItemPreviewVideo

• **AddItemPreviewVideo**: (`handle`: `bigint`, `pszVideoID`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pszVideoID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pszVideoID` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2713](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2713)

___

### AddItemToFavorites

• **AddItemToFavorites**: (`nAppId`: `number`, `nPublishedFileID`: `bigint`) => `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nAppId`, `nPublishedFileID`): `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppId` | `number` |
| `nPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2721](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2721)

___

### AddRequiredKeyValueTag

• **AddRequiredKeyValueTag**: (`handle`: `bigint`, `pKey`: `string`, `pValue`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pKey`, `pValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pKey` | `string` |
| `pValue` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2696](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2696)

___

### AddRequiredTag

• **AddRequiredTag**: (`handle`: `bigint`, `pTagName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pTagName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pTagName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2677](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2677)

___

### AddRequiredTagGroup

• **AddRequiredTagGroup**: (`handle`: `bigint`, `pTagGroups`: `unknown`) => `boolean`

#### Type declaration

▸ (`handle`, `pTagGroups`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pTagGroups` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2678](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2678)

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

[index.d.ts:2731](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2731)

___

### CreateItem

• **CreateItem**: (`nConsumerAppId`: `number`, `eFileType`: `EWorkshopFileType`) => `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nConsumerAppId`, `eFileType`): `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nConsumerAppId` | `number` |
| `eFileType` | `EWorkshopFileType` |

##### Returns

`Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2698](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2698)

___

### CreateQueryAllUGCRequest

• **CreateQueryAllUGCRequest**: (`eQueryType`: `EUGCQuery`, `eMatchingeMatchingUGCTypeFileType`: `EUGCMatchingUGCType`, `nCreatorAppID`: `number`, `nConsumerAppID`: `number`, `unPage`: `number`) => `bigint`

#### Type declaration

▸ (`eQueryType`, `eMatchingeMatchingUGCTypeFileType`, `nCreatorAppID`, `nConsumerAppID`, `unPage`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eQueryType` | `EUGCQuery` |
| `eMatchingeMatchingUGCTypeFileType` | `EUGCMatchingUGCType` |
| `nCreatorAppID` | `number` |
| `nConsumerAppID` | `number` |
| `unPage` | `number` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2661](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2661)

___

### CreateQueryUGCDetailsRequest

• **CreateQueryUGCDetailsRequest**: (`unNumPublishedFileIDs`: `number`) => `bigint`

#### Type declaration

▸ (`unNumPublishedFileIDs`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unNumPublishedFileIDs` | `number` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2662](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2662)

___

### CreateQueryUserUGCRequest

• **CreateQueryUserUGCRequest**: (`unAccountID`: `number`, `eListType`: `EUserUGCList`, `eMatchingUGCType`: `EUGCMatchingUGCType`, `eSortOrder`: `EUserUGCListSortOrder`, `nCreatorAppID`: `number`, `nConsumerAppID`: `number`, `unPage`: `number`) => `bigint`

#### Type declaration

▸ (`unAccountID`, `eListType`, `eMatchingUGCType`, `eSortOrder`, `nCreatorAppID`, `nConsumerAppID`, `unPage`): `bigint`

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

`bigint`

#### Defined in

[index.d.ts:2660](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2660)

___

### DeleteItem

• **DeleteItem**: (`nPublishedFileID`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2741](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2741)

___

### DownloadItem

• **DownloadItem**: (`nPublishedFileID`: `bigint`, `bHighPriority`: `boolean`) => `boolean`

#### Type declaration

▸ (`nPublishedFileID`, `bHighPriority`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |
| `bHighPriority` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2730](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2730)

___

### GetAppDependencies

• **GetAppDependencies**: (`nPublishedFileID`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nNumAppDependencies`: `number` ; `m_nPublishedFileId`: `bigint` ; `m_nTotalNumAppDependencies`: `number` ; `m_rgAppIDs`: `unknown`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nNumAppDependencies`: `number` ; `m_nPublishedFileId`: `bigint` ; `m_nTotalNumAppDependencies`: `number` ; `m_rgAppIDs`: `unknown`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nNumAppDependencies`: `number` ; `m_nPublishedFileId`: `bigint` ; `m_nTotalNumAppDependencies`: `number` ; `m_rgAppIDs`: `unknown`  }\>

#### Defined in

[index.d.ts:2740](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2740)

___

### GetItemDownloadInfo

• **GetItemDownloadInfo**: (`nPublishedFileID`: `bigint`, `punBytesDownloaded`: `bigint`, `punBytesTotal`: `bigint`) => `boolean`

#### Type declaration

▸ (`nPublishedFileID`, `punBytesDownloaded`, `punBytesTotal`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |
| `punBytesDownloaded` | `bigint` |
| `punBytesTotal` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2729](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2729)

___

### GetItemInstallInfo

• **GetItemInstallInfo**: (`nPublishedFileID`: `bigint`, `punSizeOnDisk`: `bigint`, `pchFolder`: `string`, `cchFolderSize`: `number`, `punTimeStamp`: `number`) => `boolean`

#### Type declaration

▸ (`nPublishedFileID`, `punSizeOnDisk`, `pchFolder`, `cchFolderSize`, `punTimeStamp`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |
| `punSizeOnDisk` | `bigint` |
| `pchFolder` | `string` |
| `cchFolderSize` | `number` |
| `punTimeStamp` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2728](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2728)

___

### GetItemState

• **GetItemState**: (`nPublishedFileID`: `bigint`) => `number`

#### Type declaration

▸ (`nPublishedFileID`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |

##### Returns

`number`

#### Defined in

[index.d.ts:2727](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2727)

___

### GetItemUpdateProgress

• **GetItemUpdateProgress**: (`handle`: `bigint`, `punBytesProcessed`: `bigint`, `punBytesTotal`: `bigint`) => `EItemUpdateStatus`

#### Type declaration

▸ (`handle`, `punBytesProcessed`, `punBytesTotal`): `EItemUpdateStatus`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `punBytesProcessed` | `bigint` |
| `punBytesTotal` | `bigint` |

##### Returns

`EItemUpdateStatus`

#### Defined in

[index.d.ts:2718](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2718)

___

### GetNumSubscribedItems

• **GetNumSubscribedItems**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2725](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2725)

___

### GetQueryUGCAdditionalPreview

• **GetQueryUGCAdditionalPreview**: (`handle`: `bigint`, `index`: `number`, `previewIndex`: `number`, `pchURLOrVideoID`: `string`, `cchURLSize`: `number`, `pchOriginalFileName`: `string`, `cchOriginalFileNameSize`: `number`, `pPreviewType`: `unknown`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `previewIndex`, `pchURLOrVideoID`, `cchURLSize`, `pchOriginalFileName`, `cchOriginalFileNameSize`, `pPreviewType`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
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

[index.d.ts:2673](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2673)

___

### GetQueryUGCChildren

• **GetQueryUGCChildren**: (`handle`: `bigint`, `index`: `number`, `cMaxEntries`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `cMaxEntries`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `cMaxEntries` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2670](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2670)

___

### GetQueryUGCKeyValueTag

• **GetQueryUGCKeyValueTag**: (`handle`: `bigint`, `index`: `number`, `keyValueTagIndex`: `number`, `pchKey`: `string`, `cchKeySize`: `number`, `pchValue`: `string`, `cchValueSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `keyValueTagIndex`, `pchKey`, `cchKeySize`, `pchValue`, `cchValueSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `keyValueTagIndex` | `number` |
| `pchKey` | `string` |
| `cchKeySize` | `number` |
| `pchValue` | `string` |
| `cchValueSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2675](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2675)

___

### GetQueryUGCMetadata

• **GetQueryUGCMetadata**: (`handle`: `bigint`, `index`: `number`, `pchMetadata`: `string`, `cchMetadatasize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pchMetadata`, `cchMetadatasize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `pchMetadata` | `string` |
| `cchMetadatasize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2669](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2669)

___

### GetQueryUGCNumAdditionalPreviews

• **GetQueryUGCNumAdditionalPreviews**: (`handle`: `bigint`, `index`: `number`) => `number`

#### Type declaration

▸ (`handle`, `index`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2672](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2672)

___

### GetQueryUGCNumKeyValueTags

• **GetQueryUGCNumKeyValueTags**: (`handle`: `bigint`, `index`: `number`) => `number`

#### Type declaration

▸ (`handle`, `index`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2674](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2674)

___

### GetQueryUGCNumTags

• **GetQueryUGCNumTags**: (`handle`: `bigint`, `index`: `number`) => `number`

#### Type declaration

▸ (`handle`, `index`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2665](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2665)

___

### GetQueryUGCPreviewURL

• **GetQueryUGCPreviewURL**: (`handle`: `bigint`, `index`: `number`, `pchURL`: `string`, `cchURLSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pchURL`, `cchURLSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `pchURL` | `string` |
| `cchURLSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2668](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2668)

___

### GetQueryUGCResult

• **GetQueryUGCResult**: (`handle`: `bigint`, `index`: `number`, `pDetails`: `SteamUGCDetails_t`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pDetails`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `pDetails` | `SteamUGCDetails_t` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2664](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2664)

___

### GetQueryUGCStatistic

• **GetQueryUGCStatistic**: (`handle`: `bigint`, `index`: `number`, `eStatType`: `EItemStatistic`, `pStatValue`: `bigint`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `eStatType`, `pStatValue`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `eStatType` | `EItemStatistic` |
| `pStatValue` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2671](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2671)

___

### GetQueryUGCTag

• **GetQueryUGCTag**: (`handle`: `bigint`, `index`: `number`, `indexTag`: `number`, `pchValue`: `string`, `cchValueSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `indexTag`, `pchValue`, `cchValueSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `indexTag` | `number` |
| `pchValue` | `string` |
| `cchValueSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2666](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2666)

___

### GetQueryUGCTagDisplayName

• **GetQueryUGCTagDisplayName**: (`handle`: `bigint`, `index`: `number`, `indexTag`: `number`, `pchValue`: `string`, `cchValueSize`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `indexTag`, `pchValue`, `cchValueSize`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `indexTag` | `number` |
| `pchValue` | `string` |
| `cchValueSize` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2667](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2667)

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

[index.d.ts:2726](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2726)

___

### GetUserItemVote

• **GetUserItemVote**: (`nPublishedFileID`: `bigint`) => `Promise`<{ `m_bVoteSkipped`: `boolean` ; `m_bVotedDown`: `boolean` ; `m_bVotedUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_bVoteSkipped`: `boolean` ; `m_bVotedDown`: `boolean` ; `m_bVotedUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_bVoteSkipped`: `boolean` ; `m_bVotedDown`: `boolean` ; `m_bVotedUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2720](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2720)

___

### GetWorkshopEULAStatus

• **GetWorkshopEULAStatus**: () => `Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

##### Returns

`Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

#### Defined in

[index.d.ts:2743](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2743)

___

### ReleaseQueryUGCRequest

• **ReleaseQueryUGCRequest**: (`handle`: `bigint`) => `boolean`

#### Type declaration

▸ (`handle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2676](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2676)

___

### RemoveAllItemKeyValueTags

• **RemoveAllItemKeyValueTags**: (`handle`: `bigint`) => `boolean`

#### Type declaration

▸ (`handle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2709](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2709)

___

### RemoveAppDependency

• **RemoveAppDependency**: (`nPublishedFileID`: `bigint`, `nAppID`: `number`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `nAppID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |
| `nAppID` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2739](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2739)

___

### RemoveDependency

• **RemoveDependency**: (`nParentPublishedFileID`: `bigint`, `nChildPublishedFileID`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `bigint` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nParentPublishedFileID`, `nChildPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `bigint` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nParentPublishedFileID` | `bigint` |
| `nChildPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nChildPublishedFileId`: `bigint` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2737](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2737)

___

### RemoveItemFromFavorites

• **RemoveItemFromFavorites**: (`nAppId`: `number`, `nPublishedFileID`: `bigint`) => `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nAppId`, `nPublishedFileID`): `Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nAppId` | `number` |
| `nPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_bWasAddRequest`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2722](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2722)

___

### RemoveItemKeyValueTags

• **RemoveItemKeyValueTags**: (`handle`: `bigint`, `pchKey`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchKey`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchKey` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2710](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2710)

___

### RemoveItemPreview

• **RemoveItemPreview**: (`handle`: `bigint`, `index`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `index`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2716](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2716)

___

### RequestUGCDetails

• **RequestUGCDetails**: (`nPublishedFileID`: `bigint`, `unMaxAgeSeconds`: `number`) => `Promise`<{ `m_bCachedData`: `boolean` ; `m_details`: `SteamUGCDetails_t`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `unMaxAgeSeconds`): `Promise`<{ `m_bCachedData`: `boolean` ; `m_details`: `SteamUGCDetails_t`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |
| `unMaxAgeSeconds` | `number` |

##### Returns

`Promise`<{ `m_bCachedData`: `boolean` ; `m_details`: `SteamUGCDetails_t`  }\>

#### Defined in

[index.d.ts:2697](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2697)

___

### SendQueryUGCRequest

• **SendQueryUGCRequest**: (`handle`: `bigint`) => `Promise`<{ `m_bCachedData`: `boolean` ; `m_eResult`: `EResult` ; `m_handle`: `bigint` ; `m_rgchNextCursor`: `string` ; `m_unNumResultsReturned`: `number` ; `m_unTotalMatchingResults`: `number`  }\>

#### Type declaration

▸ (`handle`): `Promise`<{ `m_bCachedData`: `boolean` ; `m_eResult`: `EResult` ; `m_handle`: `bigint` ; `m_rgchNextCursor`: `string` ; `m_unNumResultsReturned`: `number` ; `m_unTotalMatchingResults`: `number`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |

##### Returns

`Promise`<{ `m_bCachedData`: `boolean` ; `m_eResult`: `EResult` ; `m_handle`: `bigint` ; `m_rgchNextCursor`: `string` ; `m_unNumResultsReturned`: `number` ; `m_unTotalMatchingResults`: `number`  }\>

#### Defined in

[index.d.ts:2663](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2663)

___

### SetAllowCachedResponse

• **SetAllowCachedResponse**: (`handle`: `bigint`, `unMaxAgeSeconds`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `unMaxAgeSeconds`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `unMaxAgeSeconds` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2689](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2689)

___

### SetAllowLegacyUpload

• **SetAllowLegacyUpload**: (`handle`: `bigint`, `bAllowLegacyUpload`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bAllowLegacyUpload`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bAllowLegacyUpload` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2708](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2708)

___

### SetCloudFileNameFilter

• **SetCloudFileNameFilter**: (`handle`: `bigint`, `pMatchCloudFileName`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pMatchCloudFileName`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pMatchCloudFileName` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2690](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2690)

___

### SetItemContent

• **SetItemContent**: (`handle`: `bigint`, `pszContentFolder`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pszContentFolder`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pszContentFolder` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2706](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2706)

___

### SetItemDescription

• **SetItemDescription**: (`handle`: `bigint`, `pchDescription`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchDescription` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2701](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2701)

___

### SetItemMetadata

• **SetItemMetadata**: (`handle`: `bigint`, `pchMetaData`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchMetaData`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchMetaData` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2703](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2703)

___

### SetItemPreview

• **SetItemPreview**: (`handle`: `bigint`, `pszPreviewFile`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pszPreviewFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pszPreviewFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2707](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2707)

___

### SetItemTags

• **SetItemTags**: (`updateHandle`: `bigint`, `pTags`: `unknown`) => `boolean`

#### Type declaration

▸ (`updateHandle`, `pTags`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `updateHandle` | `bigint` |
| `pTags` | `unknown` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2705](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2705)

___

### SetItemTitle

• **SetItemTitle**: (`handle`: `bigint`, `pchTitle`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchTitle`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchTitle` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2700](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2700)

___

### SetItemUpdateLanguage

• **SetItemUpdateLanguage**: (`handle`: `bigint`, `pchLanguage`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchLanguage`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchLanguage` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2702](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2702)

___

### SetItemVisibility

• **SetItemVisibility**: (`handle`: `bigint`, `eVisibility`: `ERemoteStoragePublishedFileVisibility`) => `boolean`

#### Type declaration

▸ (`handle`, `eVisibility`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `eVisibility` | `ERemoteStoragePublishedFileVisibility` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2704](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2704)

___

### SetLanguage

• **SetLanguage**: (`handle`: `bigint`, `pchLanguage`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pchLanguage`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchLanguage` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2688](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2688)

___

### SetMatchAnyTag

• **SetMatchAnyTag**: (`handle`: `bigint`, `bMatchAnyTag`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bMatchAnyTag`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bMatchAnyTag` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2691](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2691)

___

### SetRankedByTrendDays

• **SetRankedByTrendDays**: (`handle`: `bigint`, `unDays`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `unDays`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `unDays` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2693](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2693)

___

### SetReturnAdditionalPreviews

• **SetReturnAdditionalPreviews**: (`handle`: `bigint`, `bReturnAdditionalPreviews`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnAdditionalPreviews`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bReturnAdditionalPreviews` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2685](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2685)

___

### SetReturnChildren

• **SetReturnChildren**: (`handle`: `bigint`, `bReturnChildren`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnChildren`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bReturnChildren` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2684](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2684)

___

### SetReturnKeyValueTags

• **SetReturnKeyValueTags**: (`handle`: `bigint`, `bReturnKeyValueTags`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnKeyValueTags`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bReturnKeyValueTags` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2681](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2681)

___

### SetReturnLongDescription

• **SetReturnLongDescription**: (`handle`: `bigint`, `bReturnLongDescription`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnLongDescription`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bReturnLongDescription` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2682](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2682)

___

### SetReturnMetadata

• **SetReturnMetadata**: (`handle`: `bigint`, `bReturnMetadata`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnMetadata`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bReturnMetadata` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2683](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2683)

___

### SetReturnOnlyIDs

• **SetReturnOnlyIDs**: (`handle`: `bigint`, `bReturnOnlyIDs`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnOnlyIDs`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bReturnOnlyIDs` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2680](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2680)

___

### SetReturnPlaytimeStats

• **SetReturnPlaytimeStats**: (`handle`: `bigint`, `unDays`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `unDays`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `unDays` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2687](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2687)

___

### SetReturnTotalOnly

• **SetReturnTotalOnly**: (`handle`: `bigint`, `bReturnTotalOnly`: `boolean`) => `boolean`

#### Type declaration

▸ (`handle`, `bReturnTotalOnly`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `bReturnTotalOnly` | `boolean` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2686](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2686)

___

### SetSearchText

• **SetSearchText**: (`handle`: `bigint`, `pSearchText`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `pSearchText`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pSearchText` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2692](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2692)

___

### SetTimeCreatedDateRange

• **SetTimeCreatedDateRange**: (`handle`: `bigint`, `rtStart`: `number`, `rtEnd`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `rtStart`, `rtEnd`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `rtStart` | `number` |
| `rtEnd` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2694](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2694)

___

### SetTimeUpdatedDateRange

• **SetTimeUpdatedDateRange**: (`handle`: `bigint`, `rtStart`: `number`, `rtEnd`: `number`) => `boolean`

#### Type declaration

▸ (`handle`, `rtStart`, `rtEnd`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `rtStart` | `number` |
| `rtEnd` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2695](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2695)

___

### SetUserItemVote

• **SetUserItemVote**: (`nPublishedFileID`: `bigint`, `bVoteUp`: `boolean`) => `Promise`<{ `m_bVoteUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nPublishedFileID`, `bVoteUp`): `Promise`<{ `m_bVoteUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |
| `bVoteUp` | `boolean` |

##### Returns

`Promise`<{ `m_bVoteUp`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2719](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2719)

___

### ShowWorkshopEULA

• **ShowWorkshopEULA**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2742](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2742)

___

### StartItemUpdate

• **StartItemUpdate**: (`nConsumerAppId`: `number`, `nPublishedFileID`: `bigint`) => `bigint`

#### Type declaration

▸ (`nConsumerAppId`, `nPublishedFileID`): `bigint`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nConsumerAppId` | `number` |
| `nPublishedFileID` | `bigint` |

##### Returns

`bigint`

#### Defined in

[index.d.ts:2699](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2699)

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

[index.d.ts:2733](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2733)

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

[index.d.ts:2734](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2734)

___

### StopPlaytimeTrackingForAllItems

• **StopPlaytimeTrackingForAllItems**: () => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2735](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2735)

___

### SubmitItemUpdate

• **SubmitItemUpdate**: (`handle`: `bigint`, `pchChangeNote`: `string`) => `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`handle`, `pchChangeNote`): `Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `pchChangeNote` | `string` |

##### Returns

`Promise`<{ `m_bUserNeedsToAcceptWorkshopLegalAgreement`: `boolean` ; `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2717](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2717)

___

### SubscribeItem

• **SubscribeItem**: (`nPublishedFileID`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2723](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2723)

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

[index.d.ts:2732](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2732)

___

### UnsubscribeItem

• **UnsubscribeItem**: (`nPublishedFileID`: `bigint`) => `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Type declaration

▸ (`nPublishedFileID`): `Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `nPublishedFileID` | `bigint` |

##### Returns

`Promise`<{ `m_eResult`: `EResult` ; `m_nPublishedFileId`: `bigint`  }\>

#### Defined in

[index.d.ts:2724](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2724)

___

### UpdateItemPreviewFile

• **UpdateItemPreviewFile**: (`handle`: `bigint`, `index`: `number`, `pszPreviewFile`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pszPreviewFile`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `pszPreviewFile` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2714](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2714)

___

### UpdateItemPreviewVideo

• **UpdateItemPreviewVideo**: (`handle`: `bigint`, `index`: `number`, `pszVideoID`: `string`) => `boolean`

#### Type declaration

▸ (`handle`, `index`, `pszVideoID`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `handle` | `bigint` |
| `index` | `number` |
| `pszVideoID` | `string` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2715](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2715)
