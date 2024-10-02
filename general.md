<a id="top"></a>

# **General**

This module provides miscellaneous/debug functions.

## Functions

Provided functions:

* [EpicGames_GetVersion](general#epicgames_getversion)
* [EpicGames_Logging_SetLogLevel](general#epicgames_logging_setloglevel)
* [EpicGames_Shutdown](general#epicgames_shutdown)

## Constants

These are the constants used by this API:

* [EpicGames_Result](general#epicgames_result)
* [EpicGames_Logging_Category](general#epicgames_logging_category)
* [EpicGames_Logging_Level](general#epicgames_logging_level)

## Structs

These are the structs used this API:

* [EpicResult](general#epicresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_GetVersion

**Epic Online Services Function:** [EOS_Friends_AcceptInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AcceptInvite/index.html)

This function gets the version of the EOSSDK binary.

<br>

**Syntax:**

> ```gml
> EpicGames_GetVersion()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message($"EpicOnlineServices Version: {EpicGames_GetVersion()}");
```
The above code shows an example of how the function should be used. The function [EpicGames_GetVersion](general#epicgames_getversion) will return the current version of the SDK.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Logging_SetLogLevel

**Epic Online Services Function:** [EOS_Logging_SetLogLevel](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Logging_SetLogLevel/index.html)

This function sets the logging level for the specified logging category.

> [!NOTE]
>
>  By default all log categories will callback for Warnings, Errors, and Fatals.

<br>

**Syntax:**

> ```gml
> EpicGames_Logging_SetLogLevel(category, logLevel)
> ```

|Argument|Type|Description|
|----|----|----|
|category|[EpicGames_Logging_Category](general#epicgames_logging_category)|The specific log category to configure. Use `EpicGames_LC_ALL_CATEGORIES` to configure all categories simultaneously to the same log level. Check the constants under [EpicGames_Logging_Category](general#epicgames_logging_category).|
|logLevel|[EpicGames_Logging_Level](general#epicgames_logging_level)|the log level to use for the log category. Check the constants under [EpicGames_Logging_Level](general#epicgames_logging_level).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
EpicGames_Logging_SetLogLevel(EpicGames_LC_ALL_CATEGORIES, EpicGames_LOG_Off);
```
The above code shows an example of how the function should be used. This will turn off logging for all categories.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Shutdown

**Epic Online Services Function:** [EOS_Shutdown](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Shutdown/index.html)

This function shuts down the Epic Online Services SDK. Once this function has been called, no more SDK calls are permitted.
Calling anything after [EpicGames_Shutdown](general#epicgames_shutdown) will result in undefined behaviour.

1. `EpicGames_Success` is the returned status if the SDK is successfully torn down.
2. `EpicGames_NotConfigured` is returned status if the extension didn't initialise correctly.
3. `EpicGames_UnexpectedError` is returned status if [EpicGames_Shutdown](general#epicgames_shutdown) has already been called.


> [!WARNING]
>
>  This should be called at the end of your game.

<br>

**Syntax:**

> ```gml
> EpicGames_Shutdown()
> ```

<br>

 <br>

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
var _struct = EpicGames_Shutdown();
if(_struct.status == EpicGames_Success)
{
     show_debug_message("Shutdown Success");
}
else
{
     show_debug_message("Shutdown Failed");
}
```
The above code shows an example of how the function should be used. This should be called at the end of your game.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Result

**Epic Online Services Enum:** [EOS_EResult](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-result)

These are all the available constants used as task results, for the entire API.

These constants are referenced by the following functions:

* [EpicGames_Achievements_QueryDefinitions](achievements#epicgames_achievements_querydefinitions)
* [EpicGames_Achievements_QueryPlayerAchievements](achievements#epicgames_achievements_queryplayerachievements)
* [EpicGames_Achievements_UnlockAchievement](achievements#epicgames_achievements_unlockachievement)
* [EpicGames_Auth_LinkAccount](auth#epicgames_auth_linkaccount)
* [EpicGames_Auth_Login](auth#epicgames_auth_login)
* [EpicGames_Auth_Logout](auth#epicgames_auth_logout)
* [EpicGames_Auth_QueryIdToken](auth#epicgames_auth_queryidtoken)
* [EpicGames_Auth_VerifyIdToken](auth#epicgames_auth_verifyidtoken)
* [EpicGames_Connect_CreateUser](connect#epicgames_connect_createuser)
* [EpicGames_Connect_Login](connect#epicgames_connect_login)
* [EpicGames_Ecom_QueryOwnership](ecom#epicgames_ecom_queryownership)
* [EpicGames_Ecom_QueryOwnershipBySandboxIds](ecom#epicgames_ecom_queryownershipbysandboxids)
* [EpicGames_Ecom_QueryOwnershipToken](ecom#epicgames_ecom_queryownershiptoken)
* [EpicGames_Ecom_QueryEntitlements](ecom#epicgames_ecom_queryentitlements)
* [EpicGames_Ecom_QueryEntitlementToken](ecom#epicgames_ecom_queryentitlementtoken)
* [EpicGames_Ecom_QueryOffers](ecom#epicgames_ecom_queryoffers)
* [EpicGames_Ecom_Checkout](ecom#epicgames_ecom_checkout)
* [EpicGames_Ecom_RedeemEntitlements](ecom#epicgames_ecom_redeementitlements)
* [EpicGames_Friends_AcceptInvite](friends#epicgames_friends_acceptinvite)
* [EpicGames_Friends_QueryFriends](friends#epicgames_friends_queryfriends)
* [EpicGames_Friends_RejectInvite](friends#epicgames_friends_rejectinvite)
* [EpicGames_Friends_SendInvite](friends#epicgames_friends_sendinvite)
* [EpicGames_Leaderboards_QueryLeaderboardDefinitions](leaderboards#epicgames_leaderboards_queryleaderboarddefinitions)
* [EpicGames_Leaderboards_QueryLeaderboardRanks](leaderboards#epicgames_leaderboards_queryleaderboardranks)
* [EpicGames_Leaderboards_QueryLeaderboardUserScores](leaderboards#epicgames_leaderboards_queryleaderboarduserscores)
* [EpicGames_PlayerDataStorage_DeleteCache](player_data_storage#epicgames_playerdatastorage_deletecache)
* [EpicGames_PlayerDataStorage_DeleteFile](player_data_storage#epicgames_playerdatastorage_deletefile)
* [EpicGames_PlayerDataStorage_DuplicateFile](player_data_storage#epicgames_playerdatastorage_duplicatefile)
* [EpicGames_PlayerDataStorage_QueryFile](player_data_storage#epicgames_playerdatastorage_queryfile)
* [EpicGames_PlayerDataStorage_QueryFileList](player_data_storage#epicgames_playerdatastorage_queryfilelist)
* [EpicGames_PlayerDataStorage_ReadFile](player_data_storage#epicgames_playerdatastorage_readfile)
* [EpicGames_PlayerDataStorage_WriteFile](player_data_storage#epicgames_playerdatastorage_writefile)
* [EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest](player_data_storage#epicgames_playerdatastoragefiletransferrequest_cancelrequest)
* [EpicGames_ProgressionSnapshot_DeleteSnapshot](progression_snapshot#epicgames_progressionsnapshot_deletesnapshot)
* [EpicGames_ProgressionSnapshot_SubmitSnapshot](progression_snapshot#epicgames_progressionsnapshot_submitsnapshot)
* [EpicGames_Sanctions_QueryActivePlayerSanctions](sanctions#epicgames_sanctions_queryactiveplayersanctions)
* [EpicGames_Stats_IngestStat](stats#epicgames_stats_ingeststat)
* [EpicGames_Stats_QueryStats](stats#epicgames_stats_querystats)
* [EpicGames_TitleStorage_DeleteCache](title_storage#epicgames_titlestorage_deletecache)
* [EpicGames_TitleStorage_QueryFile](title_storage#epicgames_titlestorage_queryfile)
* [EpicGames_TitleStorage_QueryFileList](title_storage#epicgames_titlestorage_queryfilelist)
* [EpicGames_TitleStorage_ReadFile](title_storage#epicgames_titlestorage_readfile)
* [EpicGames_TitleStorageFileTransferRequest_CancelRequest](title_storage#epicgames_titlestoragefiletransferrequest_cancelrequest)
* [EpicGames_UserInfo_QueryUserInfo](user_info#epicgames_userinfo_queryuserinfo)
* [EpicGames_UserInfo_QueryUserInfoByDisplayName](user_info#epicgames_userinfo_queryuserinfobydisplayname)
* [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount)
* [EpicGames_UI_HideFriends](user_interface#epicgames_ui_hidefriends)
* [EpicGames_UI_ShowFriends](user_interface#epicgames_ui_showfriends)

These constants are referenced by the following structs:

* [PlayerAchievement](achievements#playerachievement)
* [AchievementDefinition](achievements#achievementdefinition)
* [AuthTokenInfo](auth#authtokeninfo)
* [IdWebTokenInfo](auth#idwebtokeninfo)
* [ExternalAccountInfo](connect#externalaccountinfo)
* [IdToken](connect#idtoken)
* [Entitlement](ecom#entitlement)
* [CatalogOffer](ecom#catalogoffer)
* [EpicResult](general#epicresult)
* [LeaderboardUserScore](leaderboards#leaderboarduserscore)
* [LeaderboardRecord](leaderboards#leaderboardrecord)
* [LeaderboardDefinition](leaderboards#leaderboarddefinition)
* [ExternalUserInfo](user_info#externaluserinfo)
* [UserInfo](user_info#userinfo)

<br>

|Member|Description|
|----|----|
|`EpicGames_Success`|Successful result. no further error processing needed|
|`EpicGames_NoConnection`|Failed due to no connection|
|`EpicGames_InvalidCredentials`|Failed login due to invalid credentials|
|`EpicGames_InvalidUser`|Failed due to invalid or missing user|
|`EpicGames_InvalidAuth`|Failed due to invalid or missing authentication token for user (e.g. not logged in)|
|`EpicGames_AccessDenied`|Failed due to invalid access|
|`EpicGames_MissingPermissions`|If the client does not possess the permission required|
|`EpicGames_Token_Not_Account`|If the token provided does not represent an account|
|`EpicGames_TooManyRequests`|Throttled due to too many requests|
|`EpicGames_AlreadyPending`|Async request was already pending|
|`EpicGames_InvalidParameters`|Invalid parameters specified for request|
|`EpicGames_InvalidRequest`|Invalid request|
|`EpicGames_UnrecognizedResponse`|Failed due to unable to parse or recognize a backend response|
|`EpicGames_IncompatibleVersion`|Incompatible client for backend version|
|`EpicGames_NotConfigured`|Not configured correctly for use|
|`EpicGames_AlreadyConfigured`|Already configured for use.|
|`EpicGames_NotImplemented`|Feature not available on this implementation|
|`EpicGames_Canceled`|Operation was canceled (likely by user)|
|`EpicGames_NotFound`|The requested information was not found|
|`EpicGames_OperationWillRetry`|An error occurred during an asynchronous operation, and it will be retried. Callbacks receiving this result will be called again in the future.|
|`EpicGames_NoChange`|The request had no effect|
|`EpicGames_VersionMismatch`|The request attempted to use multiple or inconsistent API versions|
|`EpicGames_LimitExceeded`|A maximum limit was exceeded on the client, different from `EpicGames_TooManyRequests`|
|`EpicGames_Disabled`|Feature or client ID performing the operation has been disabled.|
|`EpicGames_DuplicateNotAllowed`|Duplicate entry not allowed|
|`EpicGames_InvalidSandboxId`|Sandbox ID is invalid|
|`EpicGames_TimedOut`|Request timed out|
|`EpicGames_PartialResult`|A query returned some but not all of the requested results.|
|`EpicGames_Missing_Role`|Client is missing the white-listed role|
|`EpicGames_Missing_Feature`|Client is missing the white-listed feature|
|`EpicGames_Invalid_Sandbox`|The sandbox given to the backend is invalid|
|`EpicGames_Invalid_Deployment`|The deployment given to the backend is invalid|
|`EpicGames_Invalid_Product`|The product ID specified to the backend is invalid|
|`EpicGames_Invalid_ProductUserID`|The product user ID specified to the backend is invalid|
|`EpicGames_ServiceFailure`|There was a failure with the backend service|
|`EpicGames_CacheDirectoryMissing`|Cache directory is not set in platform options.|
|`EpicGames_CacheDirectoryInvalid`|Cache directory is not accessible.|
|`EpicGames_InvalidState`|The request failed because resource was in an invalid state|
|`EpicGames_RequestInProgress`|Request is in progress|
|`EpicGames_Auth_AccountLocked`|Account locked due to login failures|
|`EpicGames_Auth_AccountLockedForUpdate`|Account locked by update operation.|
|`EpicGames_Auth_InvalidRefreshToken`|Refresh token used was invalid|
|`EpicGames_Auth_InvalidToken`|Invalid access token, typically when switching between backend environments|
|`EpicGames_Auth_AuthenticationFailure`|Invalid bearer token|
|`EpicGames_Auth_InvalidPlatformToken`|Invalid platform token|
|`EpicGames_Auth_WrongAccount`|Auth parameters are not associated with this account|
|`EpicGames_Auth_WrongClient`|Auth parameters are not associated with this client|
|`EpicGames_Auth_FullAccountRequired`|Full account is required|
|`EpicGames_Auth_HeadlessAccountRequired`|Headless account is required|
|`EpicGames_Auth_PasswordResetRequired`|Password reset is required|
|`EpicGames_Auth_PasswordCannotBeReused`|Password was previously used and cannot be reused|
|`EpicGames_Auth_Expired`|Authorization code/exchange code has expired|
|`EpicGames_Auth_ScopeConsentRequired`|Consent has not been given by the user|
|`EpicGames_Auth_ApplicationNotFound`|The application has no profile on the backend|
|`EpicGames_Auth_ScopeNotFound`|The requested consent wasn't found on the backend|
|`EpicGames_Auth_AccountFeatureRestricted`|This account has been denied access to login|
|`EpicGames_Auth_PinGrantCode`|Pin grant code initiated|
|`EpicGames_Auth_PinGrantExpired`|Pin grant code attempt expired|
|`EpicGames_Auth_PinGrantPending`|Pin grant code attempt pending|
|`EpicGames_Auth_ExternalAuthNotLinked`|External auth source did not yield an account|
|`EpicGames_Auth_ExternalAuthRevoked`|External auth access revoked|
|`EpicGames_Auth_ExternalAuthInvalid`|External auth token cannot be interpreted|
|`EpicGames_Auth_ExternalAuthRestricted`|External auth cannot be linked to his account due to restrictions|
|`EpicGames_Auth_ExternalAuthCannotLogin`|External auth cannot be used for login|
|`EpicGames_Auth_ExternalAuthExpired`|External auth is expired|
|`EpicGames_Auth_ExternalAuthIsLastLoginType`|External auth cannot be removed since it's the last possible way to login|
|`EpicGames_Auth_ExchangeCodeNotFound`|Exchange code not found|
|`EpicGames_Auth_OriginatingExchangeCodeSessionExpired`|Originating exchange code session has expired|
|`EpicGames_Auth_PersistentAuth_AccountNotActive`|The account has been disabled and cannot be used for authentication|
|`EpicGames_Auth_MFARequired`|MFA challenge required|
|`EpicGames_Auth_ParentalControls`|Parental locks are in place|
|`EpicGames_Auth_NoRealId`|Korea real ID association required but missing|
|`EpicGames_Friends_InviteAwaitingAcceptance`|An outgoing friend invitation is waiting acceptance; sending another invite to the same user is erroneous|
|`EpicGames_Friends_NoInvitation`|There is no friend invitation to accept/reject|
|`EpicGames_Friends_AlreadyFriends`|Users are already friends, so sending another invite is erroneous|
|`EpicGames_Friends_NotFriends`|Users are not friends, so deleting the friend is erroneous|
|`EpicGames_Friends_TargetUserTooManyInvites`|Remote user has too many invites to receive new invites|
|`EpicGames_Friends_LocalUserTooManyInvites`|Local user has too many invites to send new invites|
|`EpicGames_Friends_TargetUserFriendLimitExceeded`|Remote user has too many friends to make a new friendship|
|`EpicGames_Friends_LocalUserFriendLimitExceeded`|Local user has too many friends to make a new friendship|
|`EpicGames_Presence_DataInvalid`|Request data was null or invalid|
|`EpicGames_Presence_DataLengthInvalid`|Request contained too many or too few unique data items, or the request would overflow the maximum amount of data allowed|
|`EpicGames_Presence_DataKeyInvalid`|Request contained data with an invalid key|
|`EpicGames_Presence_DataKeyLengthInvalid`|Request contained data with a key too long or too short|
|`EpicGames_Presence_DataValueInvalid`|Request contained data with an invalid value|
|`EpicGames_Presence_DataValueLengthInvalid`|Request contained data with a value too long|
|`EpicGames_Presence_RichTextInvalid`|Request contained an invalid rich text string|
|`EpicGames_Presence_RichTextLengthInvalid`|Request contained a rich text string that was too long|
|`EpicGames_Presence_StatusInvalid`|Request contained an invalid status state|
|`EpicGames_Ecom_EntitlementStale`|The entitlement retrieved is stale, re-query for updated information|
|`EpicGames_Ecom_CatalogOfferStale`|The offer retrieved is stale, re-query for updated information|
|`EpicGames_Ecom_CatalogItemStale`|The item or associated structure retrieved is stale, re-query for updated information|
|`EpicGames_Ecom_CatalogOfferPriceInvalid`|The one or more offers has an invalid price. This may be caused by the price setup.|
|`EpicGames_Ecom_CheckoutLoadError`|The checkout page failed to load|
|`EpicGames_Sessions_SessionInProgress`|Session is already in progress|
|`EpicGames_Sessions_TooManyPlayers`|Too many players to register with this session|
|`EpicGames_Sessions_NoPermission`|Client has no permissions to access this session|
|`EpicGames_Sessions_SessionAlreadyExists`|Session already exists in the system|
|`EpicGames_Sessions_InvalidLock`|Session lock required for operation|
|`EpicGames_Sessions_InvalidSession`|Invalid session reference|
|`EpicGames_Sessions_SandboxNotAllowed`|Sandbox ID associated with auth didn't match|
|`EpicGames_Sessions_InviteFailed`|Invite failed to send|
|`EpicGames_Sessions_InviteNotFound`|Invite was not found with the service|
|`EpicGames_Sessions_UpsertNotAllowed`|This client may not modify the session|
|`EpicGames_Sessions_AggregationFailed`|Backend nodes unavailable to process request|
|`EpicGames_Sessions_HostAtCapacity`|Individual backend node is as capacity|
|`EpicGames_Sessions_SandboxAtCapacity`|Sandbox on node is at capacity|
|`EpicGames_Sessions_SessionNotAnonymous`|An anonymous operation was attempted on a non anonymous session|
|`EpicGames_Sessions_OutOfSync`|Session is currently out of sync with the backend, data is saved locally but needs to sync with backend|
|`EpicGames_Sessions_TooManyInvites`|User has received too many invites|
|`EpicGames_Sessions_PresenceSessionExists`|Presence session already exists for the client|
|`EpicGames_Sessions_DeploymentAtCapacity`|Deployment on node is at capacity|
|`EpicGames_Sessions_NotAllowed`|Session operation not allowed|
|`EpicGames_Sessions_PlayerSanctioned`|Session operation not allowed|
|`EpicGames_PlayerDataStorage_FilenameInvalid`|Request filename was invalid|
|`EpicGames_PlayerDataStorage_FilenameLengthInvalid`|Request filename was too long|
|`EpicGames_PlayerDataStorage_FilenameInvalidChars`|Request filename contained invalid characters|
|`EpicGames_PlayerDataStorage_FileSizeTooLarge`|Request operation would grow file too large|
|`EpicGames_PlayerDataStorage_FileSizeInvalid`|Request file length is not valid|
|`EpicGames_PlayerDataStorage_FileHandleInvalid`|Request file handle is not valid|
|`EpicGames_PlayerDataStorage_DataInvalid`|Request data is invalid|
|`EpicGames_PlayerDataStorage_DataLengthInvalid`|Request data length was invalid|
|`EpicGames_PlayerDataStorage_StartIndexInvalid`|Request start index was invalid|
|`EpicGames_PlayerDataStorage_RequestInProgress`|Request is in progress|
|`EpicGames_PlayerDataStorage_UserThrottled`|User is marked as throttled which means he can't perform some operations because limits are exceeded.|
|`EpicGames_PlayerDataStorage_EncryptionKeyNotSet`|Encryption key is not set during SDK init.|
|`EpicGames_PlayerDataStorage_UserErrorFromDataCallback`|User data callback returned error (EpicGames_PlayerDataStorage_EWriteResult::EpicGames_WR_FailRequest or EpicGames_PlayerDataStorage_EReadResult::EpicGames_RR_FailRequest)|
|`EpicGames_PlayerDataStorage_FileHeaderHasNewerVersion`|User is trying to read file that has header from newer version of SDK. Game/SDK needs to be updated.|
|`EpicGames_PlayerDataStorage_FileCorrupted`|The file is corrupted. In some cases retry can fix the issue.|
|`EpicGames_Connect_ExternalTokenValidationFailed`|EOS Auth service deemed the external token invalid|
|`EpicGames_Connect_UserAlreadyExists`|EOS Auth user already exists|
|`EpicGames_Connect_AuthExpired`|EOS Auth expired|
|`EpicGames_Connect_InvalidToken`|EOS Auth invalid token|
|`EpicGames_Connect_UnsupportedTokenType`|EOS Auth doesn't support this token type|
|`EpicGames_Connect_LinkAccountFailed`|EOS Auth Account link failure|
|`EpicGames_Connect_ExternalServiceUnavailable`|EOS Auth External service for validation was unavailable|
|`EpicGames_Connect_ExternalServiceConfigurationFailure`|EOS Auth External Service configuration failure with Dev Portal|
|`EpicGames_UI_SocialOverlayLoadError`|The social overlay page failed to load|
|`EpicGames_Lobby_NotOwner`|Client has no permissions to modify this lobby|
|`EpicGames_Lobby_InvalidLock`|Lobby lock required for operation|
|`EpicGames_Lobby_LobbyAlreadyExists`|Lobby already exists in the system|
|`EpicGames_Lobby_SessionInProgress`|Lobby is already in progress|
|`EpicGames_Lobby_TooManyPlayers`|Too many players to register with this lobby|
|`EpicGames_Lobby_NoPermission`|Client has no permissions to access this lobby|
|`EpicGames_Lobby_InvalidSession`|Invalid lobby session reference|
|`EpicGames_Lobby_SandboxNotAllowed`|Sandbox ID associated with auth didn't match|
|`EpicGames_Lobby_InviteFailed`|Invite failed to send|
|`EpicGames_Lobby_InviteNotFound`|Invite was not found with the service|
|`EpicGames_Lobby_UpsertNotAllowed`|This client may not modify the lobby|
|`EpicGames_Lobby_AggregationFailed`|Backend nodes unavailable to process request|
|`EpicGames_Lobby_HostAtCapacity`|Individual backend node is as capacity|
|`EpicGames_Lobby_SandboxAtCapacity`|Sandbox on node is at capacity|
|`EpicGames_Lobby_TooManyInvites`|User has received too many invites|
|`EpicGames_Lobby_DeploymentAtCapacity`|Deployment on node is at capacity|
|`EpicGames_Lobby_NotAllowed`|Lobby operation not allowed|
|`EpicGames_Lobby_MemberUpdateOnly`|While restoring a lost connection lobby ownership changed and only local member data was updated|
|`EpicGames_Lobby_PresenceLobbyExists`|Presence lobby already exists for the client|
|`EpicGames_TitleStorage_UserErrorFromDataCallback`|User callback that receives data from storage returned error.|
|`EpicGames_TitleStorage_EncryptionKeyNotSet`|User forgot to set Encryption key during platform init. Title Storage can't work without it.|
|`EpicGames_TitleStorage_FileCorrupted`|Downloaded file is corrupted.|
|`EpicGames_TitleStorage_FileHeaderHasNewerVersion`|Downloaded file's format is newer than client SDK version.|
|`EpicGames_Mods_ModSdkProcessIsAlreadyRunning`|ModSdk process is already running. This error comes from the EOSSDK.|
|`EpicGames_Mods_ModSdkCommandIsEmpty`|ModSdk command is empty. Either the ModSdk configuration file is missing or the manifest location is empty.|
|`EpicGames_Mods_ModSdkProcessCreationFailed`|Creation of the ModSdk process failed. This error comes from the SDK.|
|`EpicGames_Mods_CriticalError`|A critical error occurred in the external ModSdk process that we were unable to resolve.|
|`EpicGames_Mods_ToolInternalError`|A internal error occurred in the external ModSdk process that we were unable to resolve.|
|`EpicGames_Mods_IPCFailure`|A IPC failure occurred in the external ModSdk process.|
|`EpicGames_Mods_InvalidIPCResponse`|A invalid IPC response received in the external ModSdk process.|
|`EpicGames_Mods_URILaunchFailure`|A URI Launch failure occurred in the external ModSdk process.|
|`EpicGames_Mods_ModIsNotInstalled`|Attempting to perform an action with a mod that is not installed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_UserDoesNotOwnTheGame`|Attempting to perform an action on a game that the user doesn't own. This error comes from the external ModSdk process.|
|`EpicGames_Mods_OfferRequestByIdInvalidResult`|Invalid result of the request to get the offer for the mod. This error comes from the external ModSdk process.|
|`EpicGames_Mods_CouldNotFindOffer`|Could not find the offer for the mod. This error comes from the external ModSdk process.|
|`EpicGames_Mods_OfferRequestByIdFailure`|Request to get the offer for the mod failed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_PurchaseFailure`|Request to purchase the mod failed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_InvalidGameInstallInfo`|Attempting to perform an action on a game that is not installed or is partially installed. This error comes from the external ModSdk process.|
|`EpicGames_Mods_CannotGetManifestLocation`|Failed to get manifest location. Either the ModSdk configuration file is missing or the manifest location is empty|
|`EpicGames_Mods_UnsupportedOS`|Attempting to perform an action with a mod that does not support the current operating system.|
|`EpicGames_AntiCheat_ClientProtectionNotAvailable`|The anti-cheat client protection is not available. Check that the game was started using the anti-cheat bootstrapper.|
|`EpicGames_AntiCheat_InvalidMode`|The current anti-cheat mode is incorrect for using this API|
|`EpicGames_AntiCheat_ClientProductIdMismatch`|The ProductId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`EpicGames_AntiCheat_ClientSandboxIdMismatch`|The SandboxId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`EpicGames_AntiCheat_ProtectMessageSessionKeyRequired`|(ProtectMessage/UnprotectMessage) No session key is available, but it is required to complete this operation|
|`EpicGames_AntiCheat_ProtectMessageValidationFailed`|(ProtectMessage/UnprotectMessage) Message integrity is invalid|
|`EpicGames_AntiCheat_ProtectMessageInitializationFailed`|(ProtectMessage/UnprotectMessage) Initialization failed|
|`EpicGames_AntiCheat_PeerAlreadyRegistered`|(RegisterPeer) Peer is already registered|
|`EpicGames_AntiCheat_PeerNotFound`|(UnregisterPeer) Peer does not exist|
|`EpicGames_AntiCheat_PeerNotProtected`|(ReceiveMessageFromPeer) Invalid call: Peer is not protected|
|`EpicGames_AntiCheat_ClientDeploymentIdMismatch`|The DeploymentId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`EpicGames_AntiCheat_DeviceIdAuthIsNotSupported`|EOS Connect DeviceID auth method is not supported for anti-cheat|
|`EpicGames_RTC_TooManyParticipants`|EOS RTC room cannot accept more participants|
|`EpicGames_RTC_RoomAlreadyExists`|EOS RTC room already exists|
|`EpicGames_RTC_UserKicked`|The user kicked out from the room|
|`EpicGames_RTC_UserBanned`|The user is banned|
|`EpicGames_RTC_RoomWasLeft`|EOS RTC room was left successfully|
|`EpicGames_RTC_ReconnectionTimegateExpired`|Connection dropped due to long timeout|
|`EpicGames_ProgressionSnapshot_SnapshotIdUnavailable`|The number of available Snapshot IDs have all been exhausted.|
|`EpicGames_KWS_ParentEmailMissing`|The KWS user does not have a parental email associated with the account. The parent account was unlinked or deleted|
|`EpicGames_KWS_UserGraduated`|The KWS user is no longer a minor and trying to update the parent email|
|`EpicGames_Android_JavaVMNotStored`|EOS Android VM not stored|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Logging_Category

**Epic Online Services Enum:** [EOS_ELogCategory](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-log-category)

These constants represent the available logging categories.

These constants are referenced by the following functions:

* [EpicGames_Logging_SetLogLevel](general#epicgames_logging_setloglevel)

<br>

|Member|Description|
|----|----|
|`EpicGames_LC_Core`|Low level logs unrelated to specific services|
|`EpicGames_LC_Auth`|Logs related to the Auth service|
|`EpicGames_LC_Friends`|Logs related to the Friends service|
|`EpicGames_LC_Presence`|Logs related to the Presence service|
|`EpicGames_LC_UserInfo`|Logs related to the UserInfo service|
|`EpicGames_LC_HttpSerialization`|Logs related to HTTP serialization|
|`EpicGames_LC_Ecom`|Logs related to the Ecommerce service|
|`EpicGames_LC_P2P`|Logs related to the P2P service|
|`EpicGames_LC_Sessions`|Logs related to the Sessions service|
|`EpicGames_LC_RateLimiter`|Logs related to rate limiting|
|`EpicGames_LC_PlayerDataStorage`|Logs related to the PlayerDataStorage service|
|`EpicGames_LC_Analytics`|Logs related to sdk analytics|
|`EpicGames_LC_Messaging`|Logs related to the messaging service|
|`EpicGames_LC_Connect`|Logs related to the Connect service|
|`EpicGames_LC_Overlay`|Logs related to the Overlay|
|`EpicGames_LC_Achievements`|Logs related to the Achievements service|
|`EpicGames_LC_Stats`|Logs related to the Stats service|
|`EpicGames_LC_UI`|Logs related to the UI service|
|`EpicGames_LC_Lobby`|Logs related to the lobby service|
|`EpicGames_LC_Leaderboards`|Logs related to the Leaderboards service|
|`EpicGames_LC_Keychain`|Logs related to an internal Keychain feature that the authentication interfaces use|
|`EpicGames_LC_IdentityProvider`|Logs related to external identity providers|
|`EpicGames_LC_TitleStorage`|Logs related to Title Storage|
|`EpicGames_LC_Mods`|Logs related to the Mods service|
|`EpicGames_LC_AntiCheat`|Logs related to the Anti-Cheat service|
|`EpicGames_LC_Reports`|Logs related to reports client|
|`EpicGames_LC_Sanctions`|Logs related to the Sanctions service|
|`EpicGames_LC_ProgressionSnapshots`|Logs related to the Progression Snapshot service|
|`EpicGames_LC_KWS`|Logs related to the Kids Web Services integration|
|`EpicGames_LC_RTC`|Logs related to the RTC API|
|`EpicGames_LC_RTCAdmin`|Logs related to the RTC Admin API|
|`EpicGames_LC_Inventory`|Logs related to the Inventory service|
|`EpicGames_LC_ReceiptValidator`|Logs related to the Receipt Validator API|
|`EpicGames_LC_CustomInvites`|Logs related to the Custom Invites API|
|`EpicGames_LC_ALL_CATEGORIES`|Not a real log category. Used by [EpicGames_Logging_SetLogLevel](general#epicgames_logging_setloglevel) to set the log level for all categories at the same time|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Logging_Level

**Epic Online Services Enum:** [EOS_ELogLevel](https://dev.epicgames.com/docs/api-ref/enums/eos-e-log-level)

These constants represent the available logging levels. When a log message is output, it has an associated log level. Messages will only be sent to the callback function if the message is associated log level is less than or equal to the configured log level for that category.

These constants are referenced by the following functions:

* [EpicGames_Logging_SetLogLevel](general#epicgames_logging_setloglevel)

<br>

|Member|Description|
|----|----|
|`EpicGames_LOG_Off`||
|`EpicGames_LOG_Fatal`||
|`EpicGames_LOG_Error`||
|`EpicGames_LOG_Warning`||
|`EpicGames_LOG_Info`||
|`EpicGames_LOG_Verbose`||
|`EpicGames_LOG_VeryVerbose`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicResult

A struct containing a result's status code and its representation in text.

This struct is referenced by the following functions:

* [EpicGames_Shutdown](general#epicgames_shutdown)
* [EpicGames_Metrics_BeginPlayerSession](metrics#epicgames_metrics_beginplayersession)
* [EpicGames_Metrics_EndPlayerSession](metrics#epicgames_metrics_endplayersession)
* [EpicGames_ProgressionSnapshot_EndSnapshot](progression_snapshot#epicgames_progressionsnapshot_endsnapshot)
* [EpicGames_UI_SetDisplayPreference](user_interface#epicgames_ui_setdisplaypreference)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code.|

<br>