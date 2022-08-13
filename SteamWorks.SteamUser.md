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

• **AdvertiseGame**: (`steamIDGameServer`: `unknown`, `unIPServer`: `number`, `usPortServer`: `number`) => `undefined`

#### Type declaration

▸ (`steamIDGameServer`, `unIPServer`, `usPortServer`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamIDGameServer` | `unknown` |
| `unIPServer` | `number` |
| `usPortServer` | `number` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2044](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2044)

___

### BIsBehindNAT

• **BIsBehindNAT**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2043](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2043)

___

### BIsPhoneIdentifying

• **BIsPhoneIdentifying**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2052](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2052)

___

### BIsPhoneRequiringVerification

• **BIsPhoneRequiringVerification**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2053](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2053)

___

### BIsPhoneVerified

• **BIsPhoneVerified**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2050](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2050)

___

### BIsTwoFactorEnabled

• **BIsTwoFactorEnabled**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2051](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2051)

___

### BLoggedOn

• **BLoggedOn**: () => `boolean`

#### Type declaration

▸ (): `boolean`

##### Returns

`boolean`

#### Defined in

[index.d.ts:2026](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2026)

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

[index.d.ts:2056](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2056)

___

### BeginAuthSession

• **BeginAuthSession**: (`pAuthTicket`: `unknown`, `cbAuthTicket`: `number`, `steamID`: `unknown`) => `EBeginAuthSessionResult`

#### Type declaration

▸ (`pAuthTicket`, `cbAuthTicket`, `steamID`): `EBeginAuthSessionResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pAuthTicket` | `unknown` |
| `cbAuthTicket` | `number` |
| `steamID` | `unknown` |

##### Returns

`EBeginAuthSessionResult`

#### Defined in

[index.d.ts:2039](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2039)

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

[index.d.ts:2041](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2041)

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

[index.d.ts:2036](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2036)

___

### EndAuthSession

• **EndAuthSession**: (`steamID`: `unknown`) => `undefined`

#### Type declaration

▸ (`steamID`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | `unknown` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2040](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2040)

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

[index.d.ts:2038](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2038)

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

[index.d.ts:2034](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2034)

___

### GetDurationControl

• **GetDurationControl**: () => `Promise`<{ `m_appid`: `number` ; `m_bApplicable`: `boolean` ; `m_csecsLast5h`: `number` ; `m_csecsRemaining`: `number` ; `m_csecsToday`: `number` ; `m_eResult`: `EResult` ; `m_notification`: `EDurationControlNotification` ; `m_progress`: `EDurationControlProgress`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_appid`: `number` ; `m_bApplicable`: `boolean` ; `m_csecsLast5h`: `number` ; `m_csecsRemaining`: `number` ; `m_csecsToday`: `number` ; `m_eResult`: `EResult` ; `m_notification`: `EDurationControlNotification` ; `m_progress`: `EDurationControlProgress`  }\>

##### Returns

`Promise`<{ `m_appid`: `number` ; `m_bApplicable`: `boolean` ; `m_csecsLast5h`: `number` ; `m_csecsRemaining`: `number` ; `m_csecsToday`: `number` ; `m_eResult`: `EResult` ; `m_notification`: `EDurationControlNotification` ; `m_progress`: `EDurationControlProgress`  }\>

#### Defined in

[index.d.ts:2055](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2055)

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

[index.d.ts:2046](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2046)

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

[index.d.ts:2047](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2047)

___

### GetHSteamUser

• **GetHSteamUser**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2025](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2025)

___

### GetMarketEligibility

• **GetMarketEligibility**: () => `Promise`<{ `m_bAllowed`: `boolean` ; `m_cdayNewDeviceCooldown`: `number` ; `m_cdaySteamGuardRequiredDays`: `number` ; `m_eNotAllowedReason`: `EMarketNotAllowedReasonFlags` ; `m_rtAllowedAtTime`: `number`  }\>

#### Type declaration

▸ (): `Promise`<{ `m_bAllowed`: `boolean` ; `m_cdayNewDeviceCooldown`: `number` ; `m_cdaySteamGuardRequiredDays`: `number` ; `m_eNotAllowedReason`: `EMarketNotAllowedReasonFlags` ; `m_rtAllowedAtTime`: `number`  }\>

##### Returns

`Promise`<{ `m_bAllowed`: `boolean` ; `m_cdayNewDeviceCooldown`: `number` ; `m_cdaySteamGuardRequiredDays`: `number` ; `m_eNotAllowedReason`: `EMarketNotAllowedReasonFlags` ; `m_rtAllowedAtTime`: `number`  }\>

#### Defined in

[index.d.ts:2054](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2054)

___

### GetPlayerSteamLevel

• **GetPlayerSteamLevel**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2048](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2048)

___

### GetSteamID

• **GetSteamID**: () => `unknown`

#### Type declaration

▸ (): `unknown`

##### Returns

`unknown`

#### Defined in

[index.d.ts:2027](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2027)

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

[index.d.ts:2031](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2031)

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

[index.d.ts:2035](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2035)

___

### GetVoiceOptimalSampleRate

• **GetVoiceOptimalSampleRate**: () => `number`

#### Type declaration

▸ (): `number`

##### Returns

`number`

#### Defined in

[index.d.ts:2037](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2037)

___

### InitiateGameConnection\_DEPRECATED

• **InitiateGameConnection\_DEPRECATED**: (`pAuthBlob`: `unknown`, `cbMaxAuthBlob`: `number`, `steamIDGameServer`: `unknown`, `unIPServer`: `number`, `usPortServer`: `number`, `bSecure`: `boolean`) => `number`

#### Type declaration

▸ (`pAuthBlob`, `cbMaxAuthBlob`, `steamIDGameServer`, `unIPServer`, `usPortServer`, `bSecure`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `pAuthBlob` | `unknown` |
| `cbMaxAuthBlob` | `number` |
| `steamIDGameServer` | `unknown` |
| `unIPServer` | `number` |
| `usPortServer` | `number` |
| `bSecure` | `boolean` |

##### Returns

`number`

#### Defined in

[index.d.ts:2028](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2028)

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

[index.d.ts:2045](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2045)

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

[index.d.ts:2049](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2049)

___

### StartVoiceRecording

• **StartVoiceRecording**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2032](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2032)

___

### StopVoiceRecording

• **StopVoiceRecording**: () => `undefined`

#### Type declaration

▸ (): `undefined`

##### Returns

`undefined`

#### Defined in

[index.d.ts:2033](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2033)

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

[index.d.ts:2029](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2029)

___

### TrackAppUsageEvent

• **TrackAppUsageEvent**: (`gameID`: `unknown`, `eAppUsageEvent`: `number`, `pchExtraInfo`: `string`) => `undefined`

#### Type declaration

▸ (`gameID`, `eAppUsageEvent`, `pchExtraInfo`): `undefined`

##### Parameters

| Name | Type |
| :------ | :------ |
| `gameID` | `unknown` |
| `eAppUsageEvent` | `number` |
| `pchExtraInfo` | `string` |

##### Returns

`undefined`

#### Defined in

[index.d.ts:2030](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2030)

___

### UserHasLicenseForApp

• **UserHasLicenseForApp**: (`steamID`: `unknown`, `appID`: `number`) => `EUserHasLicenseForAppResult`

#### Type declaration

▸ (`steamID`, `appID`): `EUserHasLicenseForAppResult`

##### Parameters

| Name | Type |
| :------ | :------ |
| `steamID` | `unknown` |
| `appID` | `number` |

##### Returns

`EUserHasLicenseForAppResult`

#### Defined in

[index.d.ts:2042](https://github.com/theace0296/steamworks-node/blob/d8e9325/index.d.ts#L2042)
