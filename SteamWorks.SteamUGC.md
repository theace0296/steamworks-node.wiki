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

[index.d.ts:2623](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2623)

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

[index.d.ts:2621](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2621)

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

[index.d.ts:2564](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2564)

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

[index.d.ts:2596](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2596)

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

[index.d.ts:2597](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2597)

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

[index.d.ts:2598](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2598)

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

[index.d.ts:2606](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2606)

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

[index.d.ts:2581](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2581)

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

[index.d.ts:2562](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2562)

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

[index.d.ts:2563](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2563)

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

[index.d.ts:2616](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2616)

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

[index.d.ts:2583](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2583)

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

[index.d.ts:2546](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2546)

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

[index.d.ts:2547](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2547)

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

[index.d.ts:2545](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2545)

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

[index.d.ts:2626](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2626)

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

[index.d.ts:2615](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2615)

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

[index.d.ts:2625](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2625)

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

[index.d.ts:2614](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2614)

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

[index.d.ts:2613](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2613)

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

[index.d.ts:2612](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2612)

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

[index.d.ts:2603](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2603)

___

### GetNumSubscribedItems

• **GetNumSubscribedItems**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2610](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2610)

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

[index.d.ts:2558](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2558)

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

[index.d.ts:2555](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2555)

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

[index.d.ts:2560](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2560)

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

[index.d.ts:2554](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2554)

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

[index.d.ts:2557](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2557)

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

[index.d.ts:2559](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2559)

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

[index.d.ts:2550](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2550)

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

[index.d.ts:2553](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2553)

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

[index.d.ts:2549](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2549)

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

[index.d.ts:2556](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2556)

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

[index.d.ts:2551](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2551)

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

[index.d.ts:2552](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2552)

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

[index.d.ts:2611](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2611)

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

[index.d.ts:2605](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2605)

___

### GetWorkshopEULAStatus

• **GetWorkshopEULAStatus**: () => `Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

##### Returns

`Promise`<{ `m_bAccepted`: `boolean` ; `m_bNeedsAction`: `boolean` ; `m_eResult`: `EResult` ; `m_nAppID`: `number` ; `m_rtAction`: `number` ; `m_unVersion`: `number`  }\>

#### Defined in

[index.d.ts:2628](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2628)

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

[index.d.ts:2561](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2561)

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

[index.d.ts:2594](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2594)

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

[index.d.ts:2624](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2624)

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

[index.d.ts:2622](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2622)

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

[index.d.ts:2607](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2607)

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

[index.d.ts:2595](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2595)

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

[index.d.ts:2601](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2601)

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

[index.d.ts:2582](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2582)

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

[index.d.ts:2548](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2548)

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

[index.d.ts:2574](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2574)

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

[index.d.ts:2593](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2593)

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

[index.d.ts:2575](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2575)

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

[index.d.ts:2591](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2591)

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

[index.d.ts:2586](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2586)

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

[index.d.ts:2588](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2588)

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

[index.d.ts:2592](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2592)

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

[index.d.ts:2590](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2590)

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

[index.d.ts:2585](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2585)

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

[index.d.ts:2587](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2587)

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

[index.d.ts:2589](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2589)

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

[index.d.ts:2573](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2573)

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

[index.d.ts:2576](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2576)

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

[index.d.ts:2578](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2578)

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

[index.d.ts:2570](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2570)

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

[index.d.ts:2569](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2569)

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

[index.d.ts:2566](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2566)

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

[index.d.ts:2567](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2567)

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

[index.d.ts:2568](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2568)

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

[index.d.ts:2565](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2565)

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

[index.d.ts:2572](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2572)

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

[index.d.ts:2571](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2571)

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

[index.d.ts:2577](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2577)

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

[index.d.ts:2579](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2579)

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

[index.d.ts:2580](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2580)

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

[index.d.ts:2604](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2604)

___

### ShowWorkshopEULA

• **ShowWorkshopEULA**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2627](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2627)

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

[index.d.ts:2584](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2584)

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

[index.d.ts:2618](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2618)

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

[index.d.ts:2619](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2619)

___

### StopPlaytimeTrackingForAllItems

• **StopPlaytimeTrackingForAllItems**: () => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2620](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2620)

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

[index.d.ts:2602](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2602)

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

[index.d.ts:2608](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2608)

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

[index.d.ts:2617](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2617)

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

[index.d.ts:2609](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2609)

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

[index.d.ts:2599](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2599)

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

[index.d.ts:2600](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2600)
