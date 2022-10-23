# Interface: SteamUser

[SteamWorksNamespace](../wiki/SteamWorks).SteamUser

## Table of contents

### Properties

- [AdvertiseGame](../wiki/SteamWorks.SteamUser#advertisegame)
- [BIsBehindNAT](../wiki/SteamWorks.SteamUser#bisbehindnat)
- [BIsPhoneIdentifying](../wiki/SteamWorks.SteamUser#bisphoneidentifying)
- [BIsPhoneRequiringVerification](../wiki/SteamWorks.SteamUser#bisphonerequiringverification)
- [BIsPhoneVerified](../wiki/SteamWorks.SteamUser#bisphoneverified)
- [BIsTwoFactorEnabled](../wiki/SteamWorks.SteamUser#bistwofactorenabled)
- [BLoggedOn](../wiki/SteamWorks.SteamUser#bloggedon)
- [BSetDurationControlOnlineState](../wiki/SteamWorks.SteamUser#bsetdurationcontrolonlinestate)
- [BeginAuthSession](../wiki/SteamWorks.SteamUser#beginauthsession)
- [CancelAuthTicket](../wiki/SteamWorks.SteamUser#cancelauthticket)
- [DecompressVoice](../wiki/SteamWorks.SteamUser#decompressvoice)
- [EndAuthSession](../wiki/SteamWorks.SteamUser#endauthsession)
- [GetAuthSessionTicket](../wiki/SteamWorks.SteamUser#getauthsessionticket)
- [GetAvailableVoice](../wiki/SteamWorks.SteamUser#getavailablevoice)
- [GetDurationControl](../wiki/SteamWorks.SteamUser#getdurationcontrol)
- [GetEncryptedAppTicket](../wiki/SteamWorks.SteamUser#getencryptedappticket)
- [GetGameBadgeLevel](../wiki/SteamWorks.SteamUser#getgamebadgelevel)
- [GetHSteamUser](../wiki/SteamWorks.SteamUser#gethsteamuser)
- [GetMarketEligibility](../wiki/SteamWorks.SteamUser#getmarketeligibility)
- [GetPlayerSteamLevel](../wiki/SteamWorks.SteamUser#getplayersteamlevel)
- [GetSteamID](../wiki/SteamWorks.SteamUser#getsteamid)
- [GetUserDataFolder](../wiki/SteamWorks.SteamUser#getuserdatafolder)
- [GetVoice](../wiki/SteamWorks.SteamUser#getvoice)
- [GetVoiceOptimalSampleRate](../wiki/SteamWorks.SteamUser#getvoiceoptimalsamplerate)
- [InitiateGameConnection\_DEPRECATED](../wiki/SteamWorks.SteamUser#initiategameconnection_deprecated)
- [RequestEncryptedAppTicket](../wiki/SteamWorks.SteamUser#requestencryptedappticket)
- [RequestStoreAuthURL](../wiki/SteamWorks.SteamUser#requeststoreauthurl)
- [StartVoiceRecording](../wiki/SteamWorks.SteamUser#startvoicerecording)
- [StopVoiceRecording](../wiki/SteamWorks.SteamUser#stopvoicerecording)
- [TerminateGameConnection\_DEPRECATED](../wiki/SteamWorks.SteamUser#terminategameconnection_deprecated)
- [TrackAppUsageEvent](../wiki/SteamWorks.SteamUser#trackappusageevent)
- [UserHasLicenseForApp](../wiki/SteamWorks.SteamUser#userhaslicenseforapp)

## Properties

### AdvertiseGame

• **AdvertiseGame**: (`steamIDGameServer`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `unIPServer`: `number`, `usPortServer`: `number`) => `undefined`

#### Type declaration

▸ (`steamIDGameServer`, `unIPServer`, `usPortServer`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDGameServer` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `unIPServer` | `number` |
| `usPortServer` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2159](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2159)

___

### BIsBehindNAT

• **BIsBehindNAT**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2158](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2158)

___

### BIsPhoneIdentifying

• **BIsPhoneIdentifying**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2167](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2167)

___

### BIsPhoneRequiringVerification

• **BIsPhoneRequiringVerification**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2168](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2168)

___

### BIsPhoneVerified

• **BIsPhoneVerified**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2165](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2165)

___

### BIsTwoFactorEnabled

• **BIsTwoFactorEnabled**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2166](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2166)

___

### BLoggedOn

• **BLoggedOn**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2141](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2141)

___

### BSetDurationControlOnlineState

• **BSetDurationControlOnlineState**: (`eNewState`: `EDurationControlOnlineState`) => `boolean`

#### Type declaration

▸ (`eNewState`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `eNewState` | `EDurationControlOnlineState` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2171](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2171)

___

### BeginAuthSession

• **BeginAuthSession**: (`pAuthTicket`: `unknown`, `cbAuthTicket`: `number`, `steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `EBeginAuthSessionResult`

#### Type declaration

▸ (`pAuthTicket`, `cbAuthTicket`, `steamID`): `EBeginAuthSessionResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pAuthTicket` | `unknown` |
| `cbAuthTicket` | `number` |
| `steamID` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`EBeginAuthSessionResult`

#### Defined in

[index.d.ts:2154](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2154)

___

### CancelAuthTicket

• **CancelAuthTicket**: (`hAuthTicket`: `number`) => `undefined`

#### Type declaration

▸ (`hAuthTicket`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `hAuthTicket` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2156](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2156)

___

### DecompressVoice

• **DecompressVoice**: (`pCompressed`: `unknown`, `cbCompressed`: `number`, `pDestBuffer`: `unknown`, `cbDestBufferSize`: `number`, `nBytesWritten`: `number`, `nDesiredSampleRate`: `number`) => `EVoiceResult`

#### Type declaration

▸ (`pCompressed`, `cbCompressed`, `pDestBuffer`, `cbDestBufferSize`, `nBytesWritten`, `nDesiredSampleRate`): `EVoiceResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pCompressed` | `unknown` |
| `cbCompressed` | `number` |
| `pDestBuffer` | `unknown` |
| `cbDestBufferSize` | `number` |
| `nBytesWritten` | `number` |
| `nDesiredSampleRate` | `number` |

##### Returns

`EVoiceResult`

#### Defined in

[index.d.ts:2151](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2151)

___

### EndAuthSession

• **EndAuthSession**: (`steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID)) => `undefined`

#### Type declaration

▸ (`steamID`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2155](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2155)

___

### GetAuthSessionTicket

• **GetAuthSessionTicket**: (`pTicket`: `unknown`, `cbMaxTicket`: `number`, `pcbTicket`: `number`) => `number`

#### Type declaration

▸ (`pTicket`, `cbMaxTicket`, `pcbTicket`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pTicket` | `unknown` |
| `cbMaxTicket` | `number` |
| `pcbTicket` | `number` |

##### Returns

`number`

#### Defined in

[index.d.ts:2153](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2153)

___

### GetAvailableVoice

• **GetAvailableVoice**: (`pcbCompressed`: `number`, `pcbUncompressed_Deprecated`: `number`, `nUncompressedVoiceDesiredSampleRate_Deprecated`: `number`) => `EVoiceResult`

#### Type declaration

▸ (`pcbCompressed`, `pcbUncompressed_Deprecated`, `nUncompressedVoiceDesiredSampleRate_Deprecated`): `EVoiceResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pcbCompressed` | `number` |
| `pcbUncompressed_Deprecated` | `number` |
| `nUncompressedVoiceDesiredSampleRate_Deprecated` | `number` |

##### Returns

`EVoiceResult`

#### Defined in

[index.d.ts:2149](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2149)

___

### GetDurationControl

• **GetDurationControl**: () => `Promise`<{ `m_appid`: `number` ; `m_bApplicable`: `boolean` ; `m_csecsLast5h`: `number` ; `m_csecsRemaining`: `number` ; `m_csecsToday`: `number` ; `m_eResult`: `EResult` ; `m_notification`: `EDurationControlNotification` ; `m_progress`: `EDurationControlProgress`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_appid`: `number` ; `m_bApplicable`: `boolean` ; `m_csecsLast5h`: `number` ; `m_csecsRemaining`: `number` ; `m_csecsToday`: `number` ; `m_eResult`: `EResult` ; `m_notification`: `EDurationControlNotification` ; `m_progress`: `EDurationControlProgress`  }\>

##### Returns

`Promise`<{ `m_appid`: `number` ; `m_bApplicable`: `boolean` ; `m_csecsLast5h`: `number` ; `m_csecsRemaining`: `number` ; `m_csecsToday`: `number` ; `m_eResult`: `EResult` ; `m_notification`: `EDurationControlNotification` ; `m_progress`: `EDurationControlProgress`  }\>

#### Defined in

[index.d.ts:2170](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2170)

___

### GetEncryptedAppTicket

• **GetEncryptedAppTicket**: (`pTicket`: `unknown`, `cbMaxTicket`: `number`, `pcbTicket`: `number`) => `boolean`

#### Type declaration

▸ (`pTicket`, `cbMaxTicket`, `pcbTicket`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pTicket` | `unknown` |
| `cbMaxTicket` | `number` |
| `pcbTicket` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2161](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2161)

___

### GetGameBadgeLevel

• **GetGameBadgeLevel**: (`nSeries`: `number`, `bFoil`: `boolean`) => `number`

#### Type declaration

▸ (`nSeries`, `bFoil`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `nSeries` | `number` |
| `bFoil` | `boolean` |

##### Returns

`number`

#### Defined in

[index.d.ts:2162](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2162)

___

### GetHSteamUser

• **GetHSteamUser**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2140](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2140)

___

### GetMarketEligibility

• **GetMarketEligibility**: () => `Promise`<{ `m_bAllowed`: `boolean` ; `m_cdayNewDeviceCooldown`: `number` ; `m_cdaySteamGuardRequiredDays`: `number` ; `m_eNotAllowedReason`: `EMarketNotAllowedReasonFlags` ; `m_rtAllowedAtTime`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bAllowed`: `boolean` ; `m_cdayNewDeviceCooldown`: `number` ; `m_cdaySteamGuardRequiredDays`: `number` ; `m_eNotAllowedReason`: `EMarketNotAllowedReasonFlags` ; `m_rtAllowedAtTime`: `number`  }\>

##### Returns

`Promise`<{ `m_bAllowed`: `boolean` ; `m_cdayNewDeviceCooldown`: `number` ; `m_cdaySteamGuardRequiredDays`: `number` ; `m_eNotAllowedReason`: `EMarketNotAllowedReasonFlags` ; `m_rtAllowedAtTime`: `number`  }\>

#### Defined in

[index.d.ts:2169](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2169)

___

### GetPlayerSteamLevel

• **GetPlayerSteamLevel**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2163](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2163)

___

### GetSteamID

• **GetSteamID**: () => [`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Type declaration

▸ (): [`CSteamID`](../wiki/SteamWorks.CSteamID)

##### Returns

[`CSteamID`](../wiki/SteamWorks.CSteamID)

#### Defined in

[index.d.ts:2142](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2142)

___

### GetUserDataFolder

• **GetUserDataFolder**: (`pchBuffer`: `string`, `cubBuffer`: `number`) => `boolean`

#### Type declaration

▸ (`pchBuffer`, `cubBuffer`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchBuffer` | `string` |
| `cubBuffer` | `number` |

##### Returns

`boolean`

#### Defined in

[index.d.ts:2146](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2146)

___

### GetVoice

• **GetVoice**: (`bWantCompressed`: `boolean`, `pDestBuffer`: `unknown`, `cbDestBufferSize`: `number`, `nBytesWritten`: `number`, `bWantUncompressed_Deprecated`: `boolean`, `pUncompressedDestBuffer_Deprecated`: `unknown`, `cbUncompressedDestBufferSize_Deprecated`: `number`, `nUncompressBytesWritten_Deprecated`: `number`, `nUncompressedVoiceDesiredSampleRate_Deprecated`: `number`) => `EVoiceResult`

#### Type declaration

▸ (`bWantCompressed`, `pDestBuffer`, `cbDestBufferSize`, `nBytesWritten`, `bWantUncompressed_Deprecated`, `pUncompressedDestBuffer_Deprecated`, `cbUncompressedDestBufferSize_Deprecated`, `nUncompressBytesWritten_Deprecated`, `nUncompressedVoiceDesiredSampleRate_Deprecated`): `EVoiceResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `bWantCompressed` | `boolean` |
| `pDestBuffer` | `unknown` |
| `cbDestBufferSize` | `number` |
| `nBytesWritten` | `number` |
| `bWantUncompressed_Deprecated` | `boolean` |
| `pUncompressedDestBuffer_Deprecated` | `unknown` |
| `cbUncompressedDestBufferSize_Deprecated` | `number` |
| `nUncompressBytesWritten_Deprecated` | `number` |
| `nUncompressedVoiceDesiredSampleRate_Deprecated` | `number` |

##### Returns

`EVoiceResult`

#### Defined in

[index.d.ts:2150](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2150)

___

### GetVoiceOptimalSampleRate

• **GetVoiceOptimalSampleRate**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2152](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2152)

___

### InitiateGameConnection\_DEPRECATED

• **InitiateGameConnection\_DEPRECATED**: (`pAuthBlob`: `unknown`, `cbMaxAuthBlob`: `number`, `steamIDGameServer`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `unIPServer`: `number`, `usPortServer`: `number`, `bSecure`: `boolean`) => `number`

#### Type declaration

▸ (`pAuthBlob`, `cbMaxAuthBlob`, `steamIDGameServer`, `unIPServer`, `usPortServer`, `bSecure`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pAuthBlob` | `unknown` |
| `cbMaxAuthBlob` | `number` |
| `steamIDGameServer` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `unIPServer` | `number` |
| `usPortServer` | `number` |
| `bSecure` | `boolean` |

##### Returns

`number`

#### Defined in

[index.d.ts:2143](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2143)

___

### RequestEncryptedAppTicket

• **RequestEncryptedAppTicket**: (`pDataToInclude`: `unknown`, `cbDataToInclude`: `number`) => `Promise`<{ `m_eResult`: `EResult`  }\>

#### Type declaration

▸ (`pDataToInclude`, `cbDataToInclude`): `Promise`<{ `m_eResult`: `EResult`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pDataToInclude` | `unknown` |
| `cbDataToInclude` | `number` |

##### Returns

`Promise`<{ `m_eResult`: `EResult`  }\>

#### Defined in

[index.d.ts:2160](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2160)

___

### RequestStoreAuthURL

• **RequestStoreAuthURL**: (`pchRedirectURL`: `string`) => `Promise`<{ `m_szURL`: `string`  }\>

#### Type declaration

▸ (`pchRedirectURL`): `Promise`<{ `m_szURL`: `string`  }\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `pchRedirectURL` | `string` |

##### Returns

`Promise`<{ `m_szURL`: `string`  }\>

#### Defined in

[index.d.ts:2164](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2164)

___

### StartVoiceRecording

• **StartVoiceRecording**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2147](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2147)

___

### StopVoiceRecording

• **StopVoiceRecording**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2148](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2148)

___

### TerminateGameConnection\_DEPRECATED

• **TerminateGameConnection\_DEPRECATED**: (`unIPServer`: `number`, `usPortServer`: `number`) => `undefined`

#### Type declaration

▸ (`unIPServer`, `usPortServer`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `unIPServer` | `number` |
| `usPortServer` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2144](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2144)

___

### TrackAppUsageEvent

• **TrackAppUsageEvent**: (`gameID`: [`CGameID`](../wiki/SteamWorks.CGameID), `eAppUsageEvent`: `number`, `pchExtraInfo`: `string`) => `undefined`

#### Type declaration

▸ (`gameID`, `eAppUsageEvent`, `pchExtraInfo`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `gameID` | [`CGameID`](../wiki/SteamWorks.CGameID) |
| `eAppUsageEvent` | `number` |
| `pchExtraInfo` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2145](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2145)

___

### UserHasLicenseForApp

• **UserHasLicenseForApp**: (`steamID`: [`CSteamID`](../wiki/SteamWorks.CSteamID), `appID`: `number`) => `EUserHasLicenseForAppResult`

#### Type declaration

▸ (`steamID`, `appID`): `EUserHasLicenseForAppResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | [`CSteamID`](../wiki/SteamWorks.CSteamID) |
| `appID` | `number` |

##### Returns

`EUserHasLicenseForAppResult`

#### Defined in

[index.d.ts:2157](https://github.com/theace0296/steamworks-node/blob/56607f1/index.d.ts#L2157)
