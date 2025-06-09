<a id="top"></a>

# **General**

This module provides miscellaneous/debug functions.

## Functions

Provided functions:

* [eos_get_version](general#eos_get_version)
* [eos_logging_set_log_level](general#eos_logging_set_log_level)
* [eos_result_to_string](general#eos_result_to_string)
* [eos_shutdown](general#eos_shutdown)

## Constants

These are the constants used by this API:

* [EOS_RESULT](general#eos_result)
* [EOS_LOG_CATEGORY](general#eos_log_category)
* [EOS_LOG_LEVEL](general#eos_log_level)
* [EOS_INVALID_NOTIFICATIONID](general#eos_invalid_notificationid)
* [EOS_COMPARISON_OP](general#eos_comparison_op)

## Structs

These are the structs used this API:

* [EpicResult](general#epicresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_get_version

**Epic Online Services Function:** [EOS_Friends_AcceptInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AcceptInvite/index.html)

This function gets the version of the EOSSDK binary.

<br>

**Syntax:**

> ```gml
> eos_get_version()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message($"EpicOnlineServices Version: {eos_get_version()}");
```
The above code shows an example of how the function should be used. The function [eos_get_version](general#eos_get_version) will return the current version of the SDK.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_logging_set_log_level

**Epic Online Services Function:** [EOS_Logging_SetLogLevel](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Logging_SetLogLevel/index.html)

This function sets the logging level for the specified logging category.

> [!NOTE]
>
>  By default all log categories will callback for Warnings, Errors, and Fatals.

<br>

**Syntax:**

> ```gml
> eos_logging_set_log_level(category, log_level)
> ```

|Argument|Type|Description|
|----|----|----|
|category|[EOS_LOG_CATEGORY](general#eos_log_category)|The specific log category to configure. Use `EOS_LOG_CATEGORY.ALL_CATEGORIES` to configure all categories simultaneously to the same log level. Check the constants under [EOS_LOG_CATEGORY](general#eos_log_category).|
|log_level|[EOS_LOG_LEVEL](general#eos_log_level)|the log level to use for the log category. Check the constants under [EOS_LOG_LEVEL](general#eos_log_level).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
eos_logging_set_log_level(EOS_LC_ALL_CATEGORIES, EOS_LOG_OFF);
```
The above code shows an example of how the function should be used. This will turn off logging for all categories.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_result_to_string

This function returns a text representation of the status code passed to it.

<br>

**Syntax:**

> ```gml
> eos_result_to_string(result)
> ```

|Argument|Type|Description|
|----|----|----|
|result|[EOS_RESULT](general#eos_result)|The result code for which to get the text representation|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_shutdown

**Epic Online Services Function:** [EOS_Shutdown](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Shutdown/index.html)

This function shuts down the Epic Online Services SDK. Once this function has been called, no more SDK calls are permitted.
Calling anything after [eos_shutdown](general#eos_shutdown) will result in undefined behaviour.

1. `EOS_RESULT.SUCCESS` is the returned status if the SDK is successfully torn down.
2. `EOS_RESULT.NOT_CONFIGURED` is returned status if the extension didn't initialise correctly.
3. `EOS_RESULT.UNEXPECTED_ERROR` is returned status if [eos_shutdown](general#eos_shutdown) has already been called.


> [!WARNING]
>
>  This should be called at the end of your game.

<br>

**Syntax:**

> ```gml
> eos_shutdown()
> ```

<br>

 <br>

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
var _struct = eos_shutdown();
if(_struct.status == EOS_RESULT.SUCCESS)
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

# EOS_RESULT

**Epic Online Services Enum:** [EOS_EResult](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-result)

This enum holds the available constants used as task results, for the entire API.

These constants are referenced by the following functions:

* [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions)
* [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements)
* [eos_achievements_unlock_achievement](achievements#eos_achievements_unlock_achievement)
* [eos_auth_link_account](auth#eos_auth_link_account)
* [eos_auth_login](auth#eos_auth_login)
* [eos_auth_logout](auth#eos_auth_logout)
* [eos_auth_query_id_token](auth#eos_auth_query_id_token)
* [eos_auth_verify_id_token](auth#eos_auth_verify_id_token)
* [eos_connect_create_user](connect#eos_connect_create_user)
* [eos_connect_login](connect#eos_connect_login)
* [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership)
* [eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids)
* [eos_ecom_query_ownership_token](ecom#eos_ecom_query_ownership_token)
* [eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements)
* [eos_ecom_query_entitlement_token](ecom#eos_ecom_query_entitlement_token)
* [eos_ecom_query_offers](ecom#eos_ecom_query_offers)
* [eos_ecom_checkout](ecom#eos_ecom_checkout)
* [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements)
* [eos_friends_accept_invite](friends#eos_friends_accept_invite)
* [eos_friends_query_friends](friends#eos_friends_query_friends)
* [eos_friends_reject_invite](friends#eos_friends_reject_invite)
* [eos_friends_send_invite](friends#eos_friends_send_invite)
* [eos_result_to_string](general#eos_result_to_string)
* [eos_leaderboards_query_leaderboard_definitions](leaderboards#eos_leaderboards_query_leaderboard_definitions)
* [eos_leaderboards_query_leaderboard_ranks](leaderboards#eos_leaderboards_query_leaderboard_ranks)
* [eos_leaderboards_query_leaderboard_user_scores](leaderboards#eos_leaderboards_query_leaderboard_user_scores)
* [eos_lobby_add_notify_rtc_room_connection_changed](lobbies#eos_lobby_add_notify_rtc_room_connection_changed)
* [eos_lobby_copy_lobby_details_handle](lobbies#eos_lobby_copy_lobby_details_handle)
* [eos_lobby_copy_lobby_details_handle_by_invite_id](lobbies#eos_lobby_copy_lobby_details_handle_by_invite_id)
* [eos_lobby_copy_lobby_details_handle_by_ui_event_id](lobbies#eos_lobby_copy_lobby_details_handle_by_ui_event_id)
* [eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby)
* [eos_lobby_create_lobby_search](lobbies#eos_lobby_create_lobby_search)
* [eos_lobby_destroy_lobby](lobbies#eos_lobby_destroy_lobby)
* [eos_lobby_hard_mute_member](lobbies#eos_lobby_hard_mute_member)
* [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby)
* [eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id)
* [eos_lobby_kick_member](lobbies#eos_lobby_kick_member)
* [eos_lobby_leave_lobby](lobbies#eos_lobby_leave_lobby)
* [eos_lobby_promote_member](lobbies#eos_lobby_promote_member)
* [eos_lobby_query_invites](lobbies#eos_lobby_query_invites)
* [eos_lobby_reject_invite](lobbies#eos_lobby_reject_invite)
* [eos_lobby_send_invite](lobbies#eos_lobby_send_invite)
* [eos_lobby_update_lobby](lobbies#eos_lobby_update_lobby)
* [eos_lobby_update_lobby_modification](lobbies#eos_lobby_update_lobby_modification)
* [eos_lobby_modification_add_attribute](lobbies#eos_lobby_modification_add_attribute)
* [eos_lobby_modification_add_member_attribute](lobbies#eos_lobby_modification_add_member_attribute)
* [eos_lobby_modification_remove_attribute](lobbies#eos_lobby_modification_remove_attribute)
* [eos_lobby_modification_remove_member_attribute](lobbies#eos_lobby_modification_remove_member_attribute)
* [eos_lobby_modification_set_allowed_platform_ids](lobbies#eos_lobby_modification_set_allowed_platform_ids)
* [eos_lobby_modification_set_bucket_id](lobbies#eos_lobby_modification_set_bucket_id)
* [eos_lobby_modification_set_invites_allowed](lobbies#eos_lobby_modification_set_invites_allowed)
* [eos_lobby_modification_set_max_members](lobbies#eos_lobby_modification_set_max_members)
* [eos_lobby_modification_set_permission_level](lobbies#eos_lobby_modification_set_permission_level)
* [eos_lobby_search_copy_search_result_by_index](lobbies#eos_lobby_search_copy_search_result_by_index)
* [eos_lobby_search_find](lobbies#eos_lobby_search_find)
* [eos_lobby_search_set_lobby_id](lobbies#eos_lobby_search_set_lobby_id)
* [eos_lobby_search_set_max_results](lobbies#eos_lobby_search_set_max_results)
* [eos_lobby_search_set_parameter](lobbies#eos_lobby_search_set_parameter)
* [eos_lobby_search_set_target_user_id](lobbies#eos_lobby_search_set_target_user_id)
* [eos_p2p_accept_connection](p2p#eos_p2p_accept_connection)
* [eos_p2p_clear_packet_queue](p2p#eos_p2p_clear_packet_queue)
* [eos_p2p_close_connection](p2p#eos_p2p_close_connection)
* [eos_p2p_close_connections](p2p#eos_p2p_close_connections)
* [eos_p2p_query_nat_type](p2p#eos_p2p_query_nat_type)
* [eos_p2p_send_packet](p2p#eos_p2p_send_packet)
* [eos_p2p_set_packet_queue_size](p2p#eos_p2p_set_packet_queue_size)
* [eos_p2p_set_port_range](p2p#eos_p2p_set_port_range)
* [eos_p2p_set_relay_control](p2p#eos_p2p_set_relay_control)
* [eos_player_data_storage_delete_cache](player_data_storage#eos_player_data_storage_delete_cache)
* [eos_player_data_storage_delete_file](player_data_storage#eos_player_data_storage_delete_file)
* [eos_player_data_storage_duplicate_file](player_data_storage#eos_player_data_storage_duplicate_file)
* [eos_player_data_storage_query_file](player_data_storage#eos_player_data_storage_query_file)
* [eos_player_data_storage_query_file_list](player_data_storage#eos_player_data_storage_query_file_list)
* [eos_player_data_storage_read_file](player_data_storage#eos_player_data_storage_read_file)
* [eos_player_data_storage_write_file](player_data_storage#eos_player_data_storage_write_file)
* [eos_player_data_storage_file_transfer_request_cancel_request](player_data_storage#eos_player_data_storage_file_transfer_request_cancel_request)
* [eos_presence_modification_set_join_info](presence#eos_presence_modification_set_join_info)
* [eos_progression_snapshot_delete_snapshot](progression_snapshot#eos_progression_snapshot_delete_snapshot)
* [eos_progression_snapshot_submit_snapshot](progression_snapshot#eos_progression_snapshot_submit_snapshot)
* [eos_rtc_add_notify_disconnected](rtc#eos_rtc_add_notify_disconnected)
* [eos_rtc_set_room_setting](rtc#eos_rtc_set_room_setting)
* [eos_rtc_set_setting](rtc#eos_rtc_set_setting)
* [eos_rtc_admin_copy_user_token_by_index](rtc#eos_rtc_admin_copy_user_token_by_index)
* [eos_rtc_admin_query_join_room_token](rtc#eos_rtc_admin_query_join_room_token)
* [eos_rtc_admin_set_participant_hard_mute](rtc#eos_rtc_admin_set_participant_hard_mute)
* [eos_rtc_audio_query_input_devices_information](rtc#eos_rtc_audio_query_input_devices_information)
* [eos_rtc_audio_query_output_devices_information](rtc#eos_rtc_audio_query_output_devices_information)
* [eos_rtc_audio_register_platform_user](rtc#eos_rtc_audio_register_platform_user)
* [eos_rtc_audio_set_input_device_settings](rtc#eos_rtc_audio_set_input_device_settings)
* [eos_rtc_audio_set_output_device_settings](rtc#eos_rtc_audio_set_output_device_settings)
* [eos_rtc_audio_unregister_platform_user](rtc#eos_rtc_audio_unregister_platform_user)
* [eos_rtc_audio_update_participant_volume](rtc#eos_rtc_audio_update_participant_volume)
* [eos_rtc_audio_update_receiving](rtc#eos_rtc_audio_update_receiving)
* [eos_rtc_audio_update_receiving_volume](rtc#eos_rtc_audio_update_receiving_volume)
* [eos_rtc_audio_update_sending](rtc#eos_rtc_audio_update_sending)
* [eos_rtc_audio_update_sending_volume](rtc#eos_rtc_audio_update_sending_volume)
* [eos_rtc_data_send_data](rtc#eos_rtc_data_send_data)
* [eos_rtc_data_update_receiving](rtc#eos_rtc_data_update_receiving)
* [eos_rtc_data_update_sending](rtc#eos_rtc_data_update_sending)
* [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions)
* [eos_session_modification_add_attribute](sessions#eos_session_modification_add_attribute)
* [eos_session_modification_remove_attribute](sessions#eos_session_modification_remove_attribute)
* [eos_session_modification_set_allowed_platform_ids](sessions#eos_session_modification_set_allowed_platform_ids)
* [eos_session_modification_set_bucket_id](sessions#eos_session_modification_set_bucket_id)
* [eos_session_modification_set_host_address](sessions#eos_session_modification_set_host_address)
* [eos_session_modification_set_invites_allowed](sessions#eos_session_modification_set_invites_allowed)
* [eos_session_modification_set_join_in_progress_allowed](sessions#eos_session_modification_set_join_in_progress_allowed)
* [eos_session_modification_set_max_players](sessions#eos_session_modification_set_max_players)
* [eos_session_modification_set_permission_level](sessions#eos_session_modification_set_permission_level)
* [eos_sessions_copy_session_handle_by_invite_id](sessions#eos_sessions_copy_session_handle_by_invite_id)
* [eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id)
* [eos_sessions_copy_session_handle_for_presence](sessions#eos_sessions_copy_session_handle_for_presence)
* [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification)
* [eos_sessions_create_session_search](sessions#eos_sessions_create_session_search)
* [eos_sessions_destroy_session](sessions#eos_sessions_destroy_session)
* [eos_sessions_dump_session_state](sessions#eos_sessions_dump_session_state)
* [eos_sessions_end_session](sessions#eos_sessions_end_session)
* [eos_sessions_is_user_in_session](sessions#eos_sessions_is_user_in_session)
* [eos_sessions_join_session](sessions#eos_sessions_join_session)
* [eos_sessions_query_invites](sessions#eos_sessions_query_invites)
* [eos_sessions_register_players](sessions#eos_sessions_register_players)
* [eos_sessions_reject_invite](sessions#eos_sessions_reject_invite)
* [eos_sessions_send_invite](sessions#eos_sessions_send_invite)
* [eos_sessions_start_session](sessions#eos_sessions_start_session)
* [eos_sessions_unregister_players](sessions#eos_sessions_unregister_players)
* [eos_sessions_update_session](sessions#eos_sessions_update_session)
* [eos_sessions_update_session_modification](sessions#eos_sessions_update_session_modification)
* [eos_session_search_copy_search_result_by_index](sessions#eos_session_search_copy_search_result_by_index)
* [eos_session_search_find](sessions#eos_session_search_find)
* [eos_session_search_remove_parameter](sessions#eos_session_search_remove_parameter)
* [eos_session_search_set_max_results](sessions#eos_session_search_set_max_results)
* [eos_session_search_set_parameter](sessions#eos_session_search_set_parameter)
* [eos_session_search_set_session_id](sessions#eos_session_search_set_session_id)
* [eos_session_search_set_target_user_id](sessions#eos_session_search_set_target_user_id)
* [eos_stats_ingest_stat](stats#eos_stats_ingest_stat)
* [eos_stats_query_stats](stats#eos_stats_query_stats)
* [eos_title_storage_delete_cache](title_storage#eos_title_storage_delete_cache)
* [eos_title_storage_query_file](title_storage#eos_title_storage_query_file)
* [eos_title_storage_query_file_list](title_storage#eos_title_storage_query_file_list)
* [eos_title_storage_read_file](title_storage#eos_title_storage_read_file)
* [eos_title_storage_file_transfer_request_cancel_request](title_storage#eos_title_storage_file_transfer_request_cancel_request)
* [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info)
* [eos_user_info_query_user_info_by_display_name](user_info#eos_user_info_query_user_info_by_display_name)
* [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account)
* [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id)
* [eos_ui_hide_friends](user_interface#eos_ui_hide_friends)
* [eos_ui_show_friends](user_interface#eos_ui_show_friends)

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
* [PlayerFileMetadata](player_data_storage#playerfilemetadata)
* [StatData](stats#statdata)
* [TitleFileMetadata](title_storage#titlefilemetadata)
* [ExternalUserInfo](user_info#externaluserinfo)
* [UserInfo](user_info#userinfo)

<br>

|Member|Description|
|----|----|
|`SUCCESS`|Successful result. no further error processing needed|
|`NO_CONNECTION`|Failed due to no connection|
|`INVALID_CREDENTIALS`|Failed login due to invalid credentials|
|`INVALID_USER`|Failed due to invalid or missing user|
|`INVALID_AUTH`|Failed due to invalid or missing authentication token for user (e.g. not logged in)|
|`ACCESS_DENIED`|Failed due to invalid access|
|`MISSING_PERMISSIONS`|If the client does not possess the permission required|
|`TOKEN_NOT_ACCOUNT`|If the token provided does not represent an account|
|`TOO_MANY_REQUESTS`|Throttled due to too many requests|
|`ALREADY_PENDING`|Async request was already pending|
|`INVALID_PARAMETERS`|Invalid parameters specified for request|
|`INVALID_REQUEST`|Invalid request|
|`UNRECOGNIZED_RESPONSE`|Failed due to unable to parse or recognize a backend response|
|`INCOMPATIBLE_VERSION`|Incompatible client for backend version|
|`NOT_CONFIGURED`|Not configured correctly for use|
|`ALREADY_CONFIGURED`|Already configured for use.|
|`NOT_IMPLEMENTED`|Feature not available on this implementation|
|`CANCELED`|Operation was canceled (likely by user)|
|`NOT_FOUND`|The requested information was not found|
|`OPERATION_WILL_RETRY`|An error occurred during an asynchronous operation, and it will be retried. Callbacks receiving this result will be called again in the future.|
|`NO_CHANGE`|The request had no effect|
|`VERSION_MISMATCH`|The request attempted to use multiple or inconsistent API versions|
|`LIMIT_EXCEEDED`|A maximum limit was exceeded on the client, different from `TOO_MANY_REQUESTS`|
|`DISABLED`|Feature or client ID performing the operation has been disabled.|
|`DUPLICATE_NOT_ALLOWED`|Duplicate entry not allowed|
|`INVALID_SANDBOX_ID`|Sandbox ID is invalid|
|`TIMED_OUT`|Request timed out|
|`PARTIAL_RESULT`|A query returned some but not all of the requested results.|
|`MISSING_ROLE`|Client is missing the white-listed role|
|`MISSING_FEATURE`|Client is missing the white-listed feature|
|`INVALID_SANDBOX`|The sandbox given to the backend is invalid|
|`INVALID_DEPLOYMENT`|The deployment given to the backend is invalid|
|`INVALID_PRODUCT`|The product ID specified to the backend is invalid|
|`INVALID_PRODUCT_USER_ID`|The product user ID specified to the backend is invalid|
|`SERVICE_FAILURE`|There was a failure with the backend service|
|`CACHE_DIRECTORY_MISSING`|Cache directory is not set in platform options.|
|`CACHE_DIRECTORY_INVALID`|Cache directory is not accessible.|
|`INVALID_STATE`|The request failed because resource was in an invalid state|
|`REQUEST_IN_PROGRESS`|Request is in progress|
|`APPLICATION_SUSPENDED`|Application is suspended|
|`NETWORK_DISCONNECTED`|Network is disconnected|
|`AUTH_ACCOUNT_LOCKED`|Account locked due to login failures|
|`AUTH_ACCOUNT_LOCKED_FOR_UPDATE`|Account locked by update operation.|
|`AUTH_INVALID_REFRESH_TOKEN`|Refresh token used was invalid|
|`AUTH_INVALID_TOKEN`|Invalid access token, typically when switching between backend environments|
|`AUTH_AUTHENTICATION_FAILURE`|Invalid bearer token|
|`AUTH_INVALID_PLATFORM_TOKEN`|Invalid platform token|
|`AUTH_WRONG_ACCOUNT`|Auth parameters are not associated with this account|
|`AUTH_WRONG_CLIENT`|Auth parameters are not associated with this client|
|`AUTH_FULL_ACCOUNT_REQUIRED`|Full account is required|
|`AUTH_HEADLESS_ACCOUNT_REQUIRED`|Headless account is required|
|`AUTH_PASSWORD_RESET_REQUIRED`|Password reset is required|
|`AUTH_PASSWORD_CANNOT_BE_REUSED`|Password was previously used and cannot be reused|
|`AUTH_EXPIRED`|Authorization code/exchange code has expired|
|`AUTH_SCOPE_CONSENT_REQUIRED`|Consent has not been given by the user|
|`AUTH_APPLICATION_NOT_FOUND`|The application has no profile on the backend|
|`AUTH_SCOPE_NOT_FOUND`|The requested consent wasn't found on the backend|
|`AUTH_ACCOUNT_FEATURE_RESTRICTED`|This account has been denied access to login|
|`AUTH_PIN_GRANT_CODE`|Pin grant code initiated|
|`AUTH_PIN_GRANT_EXPIRED`|Pin grant code attempt expired|
|`AUTH_PIN_GRANT_PENDING`|Pin grant code attempt pending|
|`AUTH_EXTERNALAUTHNOTLINKED`|External auth source did not yield an account|
|`AUTH_EXTERNAL_AUTH_REVOKED`|External auth access revoked|
|`AUTH_EXTERNAL_AUTH_INVALID`|External auth token cannot be interpreted|
|`AUTH_EXTERNAL_AUTH_RESTRICTED`|External auth cannot be linked to his account due to restrictions|
|`AUTH_EXTERNAL_AUTH_CANNOT_LOGIN`|External auth cannot be used for login|
|`AUTH_EXTERNAL_AUTH_EXPIRED`|External auth is expired|
|`AUTH_EXTERNAL_AUTH_IS_LAST_LOGIN_TYPE`|External auth cannot be removed since it's the last possible way to login|
|`AUTH_EXCHANGE_CODE_NOT_FOUND`|Exchange code not found|
|`AUTH_ORIGINATING_EXCHANGE_CODE_SESSION_EXPIRED`|Originating exchange code session has expired|
|`AUTH_ACCOUNT_NOT_ACTIVE`|The account has been disabled and cannot be used for authentication|
|`AUTH_MFA_REQUIRED`|MFA challenge required|
|`AUTH_PARENTAL_CONTROLS`|Parental locks are in place|
|`AUTH_NO_REAL_ID`|Korea real ID association required but missing|
|`FRIENDS_INVITE_AWAITING_ACCEPTANCE`|An outgoing friend invitation is waiting acceptance; sending another invite to the same user is erroneous|
|`FRIENDS_NO_INVITATION`|There is no friend invitation to accept/reject|
|`FRIENDS_ALREADY_FRIENDS`|Users are already friends, so sending another invite is erroneous|
|`FRIENDS_NOT_FRIENDS`|Users are not friends, so deleting the friend is erroneous|
|`FRIENDS_TARGET_USER_TOO_MANY_INVITES`|Remote user has too many invites to receive new invites|
|`FRIENDS_LOCAL_USER_TOO_MANY_INVITES`|Local user has too many invites to send new invites|
|`FRIENDS_TARGET_USER_FRIEND_LIMIT_EXCEEDED`|Remote user has too many friends to make a new friendship|
|`FRIENDS_LOCAL_USER_FRIEND_LIMIT_EXCEEDED`|Local user has too many friends to make a new friendship|
|`PRESENCE_DATA_INVALID`|Request data was null or invalid|
|`PRESENCE_DATALENGTHINVALID`|Request contained too many or too few unique data items, or the request would overflow the maximum amount of data allowed|
|`PRESENCE_DATA_KEY_INVALID`|Request contained data with an invalid key|
|`PRESENCE_DATA_KEY_LENGTH_INVALID`|Request contained data with a key too long or too short|
|`PRESENCE_DATA_VALUE_INVALID`|Request contained data with an invalid value|
|`PRESENCE_DATA_VALUE_LENGTH_INVALID`|Request contained data with a value too long|
|`PRESENCE_RICH_TEXT_INVALID`|Request contained an invalid rich text string|
|`PRESENCE_RICH_TEXT_LENGTH_INVALID`|Request contained a rich text string that was too long|
|`PRESENCE_STATUS_INVALID`|Request contained an invalid status state|
|`ECOM_ENTITLEMENT_STALE`|The entitlement retrieved is stale, re-query for updated information|
|`ECOM_CATALOG_OFFER_STALE`|The offer retrieved is stale, re-query for updated information|
|`ECOM_CATALOG_ITEM_STALE`|The item or associated structure retrieved is stale, re-query for updated information|
|`ECOM_CATALOG_OFFER_PRICE_INVALID`|The one or more offers has an invalid price. This may be caused by the price setup.|
|`ECOM_CHECKOUT_LOAD_ERROR`|The checkout page failed to load|
|`ECOM_PURCHASE_PROCESSING`|The player closed the purchase flow overlay after clicking the purchase button. The purchase may still go through = and the game needs to query unredeemed entitlements for a short time.|
|`SESSIONS_SESSION_IN_PROGRESS`|Session is already in progress|
|`SESSIONS_TOO_MANY_PLAYERS`|Too many players to register with this session|
|`SESSIONS_NO_PERMISSION`|Client has no permissions to access this session|
|`SESSIONS_SESSION_ALREADY_EXISTS`|Session already exists in the system|
|`SESSIONS_INVALID_LOCK`|Session lock required for operation|
|`SESSIONS_INVALID_SESSION`|Invalid session reference|
|`SESSIONS_SANDBOX_NOT_ALLOWED`|Sandbox ID associated with auth didn't match|
|`SESSIONS_INVITE_FAILED`|Invite failed to send|
|`SESSIONS_INVITE_NOT_FOUND`|Invite was not found with the service|
|`SESSIONS_UPSERT_NOT_ALLOWED`|This client may not modify the session|
|`SESSIONS_AGGREGATION_FAILED`|Backend nodes unavailable to process request|
|`SESSIONS_HOST_AT_CAPACITY`|Individual backend node is as capacity|
|`SESSIONS_SANDBOX_AT_CAPACITY`|Sandbox on node is at capacity|
|`SESSIONS_SESSION_NOT_ANONYMOUS`|An anonymous operation was attempted on a non anonymous session|
|`SESSIONS_OUT_OF_SYNC`|Session is currently out of sync with the backend, data is saved locally but needs to sync with backend|
|`SESSIONS_TOO_MANY_INVITES`|User has received too many invites|
|`SESSIONS_PRESENCE_SESSION_EXISTS`|Presence session already exists for the client|
|`SESSIONS_DEPLOYMENT_AT_CAPACITY`|Deployment on node is at capacity|
|`SESSIONS_NOT_ALLOWED`|Session operation not allowed|
|`SESSIONS_PLAYER_SANCTIONED`|Session operation not allowed|
|`PLAYER_DATA_STORAGE_FILENAME_INVALID`|Request filename was invalid|
|`PLAYER_DATA_STORAGE_FILENAME_LENGTH_INVALID`|Request filename was too long|
|`PLAYER_DATA_STORAGE_FILENAME_INVALID_CHARS`|Request filename contained invalid characters|
|`PLAYER_DATA_STORAGE_FILESIZE_TOO_LARGE`|Request operation would grow file too large|
|`PLAYER_DATA_STORAGE_FILE_SIZE_INVALID`|Request file length is not valid|
|`PLAYER_DATA_STORAGE_FILE_HANDLE_INVALID`|Request file handle is not valid|
|`PLAYER_DATA_STORAGE_DATA_INVALID`|Request data is invalid|
|`PLAYER_DATA_STORAGE_DATA_LENGTH_INVALID`|Request data length was invalid|
|`PLAYER_DATA_STORAGE_START_INDEX_INVALID`|Request start index was invalid|
|`PLAYER_DATA_STORAGE_REQUEST_IN_PROGRESS`|Request is in progress|
|`PLAYER_DATA_STORAGE_USER_THROTTLED`|User is marked as throttled which means he can't perform some operations because limits are exceeded.|
|`PLAYER_DATA_STORAGE_ENCRYPTION_KEY_NOT_SET`|Encryption key is not set during SDK init.|
|`PLAYER_DATA_STORAGE_USER_ERROR_FROM_DATA_CALLBACK`|User data callback returned error|
|`PLAYER_DATA_STORAGE_FILE_HEADER_HAS_NEWER_VERSION`|User is trying to read file that has header from newer version of SDK. Game/SDK needs to be updated.|
|`PLAYER_DATA_STORAGE_FILE_CORRUPTED`|The file is corrupted. In some cases retry can fix the issue.|
|`CONNECT_EXTERNAL_TOKEN_VALIDATION_FAILED`|EOS Auth service deemed the external token invalid|
|`CONNECT_USER_ALREADY_EXISTS`|EOS Auth user already exists|
|`CONNECT_AUTH_EXPIRED`|EOS Auth expired|
|`CONNECT_INVALID_TOKEN`|EOS Auth invalid token|
|`CONNECT_UNSUPPORTED_TOKEN_TYPE`|EOS Auth doesn't support this token type|
|`CONNECT_LINK_ACCOUNT_FAILED`|EOS Auth Account link failure|
|`CONNECT_EXTERNAL_SERVICE_UNAVAILABLE`|EOS Auth External service for validation was unavailable|
|`CONNECT_EXTERNAL_SERVICE_CONFIGURATION_FAILURE`|EOS Auth External Service configuration failure with Dev Portal|
|`UI_SOCIAL_OVERLAY_LOAD_ERROR`|The social overlay page failed to load|
|`UI_INCONSISTENT_VIRTUAL_MEMORY_FUNCTIONS`|Virtual Memory Functions are an inconsistent mix of functions and nullptrs|
|`LOBBY_NOT_OWNER`|Client has no permissions to modify this lobby|
|`LOBBY_INVALID_LOCK`|Lobby lock required for operation|
|`LOBBY_LOBBY_ALREADY_EXISTS`|Lobby already exists in the system|
|`LOBBY_SESSION_IN_PROGRESS`|Lobby is already in progress|
|`LOBBY_TOO_MANY_PLAYERS`|Too many players to register with this lobby|
|`LOBBY_NO_PERMISSION`|Client has no permissions to access this lobby|
|`LOBBY_INVALID_SESSION`|Invalid lobby session reference|
|`LOBBY_SANDBOX_NOT_ALLOWED`|Sandbox ID associated with auth didn't match|
|`LOBBY_INVITE_FAILED`|Invite failed to send|
|`LOBBY_INVITE_NOT_FOUND`|Invite was not found with the service|
|`LOBBY_UPSERT_NOT_ALLOWED`|This client may not modify the lobby|
|`LOBBY_AGGREGATION_FAILED`|Backend nodes unavailable to process request|
|`LOBBY_HOST_AT_CAPACITY`|Individual backend node is at capacity|
|`LOBBY_SANDBOX_AT_CAPACITY`|Sandbox on node is at capacity|
|`LOBBY_TOO_MANY_INVITES`|User has received too many invites|
|`LOBBY_DEPLOYMENT_AT_CAPACITY`|Deployment on node is at capacity|
|`LOBBY_NOT_ALLOWED`|Lobby operation not allowed|
|`LOBBY_MEMBER_UPDATE_ONLY`|While restoring a lost connection lobby ownership changed and only local member data was updated|
|`LOBBY_PRESENCE_LOBBY_EXISTS`|Presence lobby already exists for the client|
|`LOBBY_VOICE_NOT_ENABLED`|Operation requires lobby with voice enabled|
|`LOBBY_PLATFORM_NOT_ALLOWED`|The client platform does not match the allowed platform list for the lobby.|
|`TITLE_STORAGE_USER_ERROR_FROM_DATA_CALLBACK`|User callback that receives data from storage returned error.|
|`TITLE_STORAGE_ENCRYPTION_KEY_NOT_SET`|User forgot to set Encryption key during platform init. Title Storage can't work without it.|
|`TITLE_STORAGE_FILE_CORRUPTED`|Downloaded file is corrupted.|
|`TITLE_STORAGE_FILE_HEADER_HAS_NEWER_VERSION`|Downloaded file's format is newer than client SDK version.|
|`MODS_MOD_SDK_PROCESS_IS_ALREADY_RUNNING`|ModSdk process is already running. This error comes from the EOSSDK.|
|`MODS_MOD_SDK_COMMAND_IS_EMPTY`|ModSdk command is empty. Either the ModSdk configuration file is missing or the manifest location is empty.|
|`MODS_MOD_SDK_PROCESS_CREATION_FAILED`|Creation of the ModSdk process failed. This error comes from the SDK.|
|`MODS_CRITICAL_ERROR`|A critical error occurred in the external ModSdk process that we were unable to resolve.|
|`MODS_TOOL_INTERNAL_ERROR`|A internal error occurred in the external ModSdk process that we were unable to resolve.|
|`MODS_IPC_FAILURE`|A IPC failure occurred in the external ModSdk process.|
|`MODS_INVALID_IPC_RESPONSE`|A invalid IPC response received in the external ModSdk process.|
|`MODS_URI_LAUNCH_FAILURE`|A URI Launch failure occurred in the external ModSdk process.|
|`MODS_MOD_IS_NOT_INSTALLED`|Attempting to perform an action with a mod that is not installed. This error comes from the external ModSdk process.|
|`MODS_USER_DOES_NOT_OWN_THEGAME`|Attempting to perform an action on a game that the user doesn't own. This error comes from the external ModSdk process.|
|`MODS_OFFER_REQUEST_BY_ID_INVALID_RESULT`|Invalid result of the request to get the offer for the mod. This error comes from the external ModSdk process.|
|`MODS_COULD_NOT_FIND_OFFER`|Could not find the offer for the mod. This error comes from the external ModSdk process.|
|`MODS_OFFER_REQUEST_BY_ID_FAILURE`|Request to get the offer for the mod failed. This error comes from the external ModSdk process.|
|`MODS_PURCHASE_FAILURE`|Request to purchase the mod failed. This error comes from the external ModSdk process.|
|`MODS_INVALID_GAME_INSTALL_INFO`|Attempting to perform an action on a game that is not installed or is partially installed. This error comes from the external ModSdk process.|
|`MODS_CANNOT_GET_MANIFEST_LOCATION`|Failed to get manifest location. Either the ModSdk configuration file is missing or the manifest location is empty|
|`MODS_UNSUPPORTED_OS`|Attempting to perform an action with a mod that does not support the current operating system.|
|`ANTICHEAT_CLIENT_PROTECTION_NOT_AVAILABLE`|The anti-cheat client protection is not available. Check that the game was started using the anti-cheat bootstrapper.|
|`ANTICHEAT_INVALID_MODE`|The current anti-cheat mode is incorrect for using this API|
|`ANTICHEAT_CLIENT_PRODUCTID_MISMATCH`|The ProductId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`ANTICHEAT_CLIENT_SANDBOX_ID_MISMATCH`|The SandboxId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`ANTICHEAT_PROTECT_MESSAGE_SESSION_KEY_REQUIRED`|(ProtectMessage/UnprotectMessage) No session key is available, but it is required to complete this operation|
|`ANTICHEAT_PROTECT_MESSAGE_VALIDATION_FAILED`|(ProtectMessage/UnprotectMessage) Message integrity is invalid|
|`ANTICHEAT_PROTECT_MESSAGE_INITIALIZATION_FAILED`|(ProtectMessage/UnprotectMessage) Initialization failed|
|`ANTICHEAT_PEER_ALREADY_REGISTERED`|(RegisterPeer) Peer is already registered|
|`ANTICHEAT_PEER_NOT_FOUND`|(UnregisterPeer) Peer does not exist|
|`ANTICHEAT_PEER_NOT_PROTECTED`|(ReceiveMessageFromPeer) Invalid call: Peer is not protected|
|`ANTICHEAT_CLIENT_DEPLOYMENT_ID_MISMATCH`|The DeploymentId provided to the anti-cheat client helper executable does not match what was used to initialize the EOS SDK|
|`ANTICHEAT_DEVICE_ID_AUTH_IS_NOT_SUPPORTED`|EOS Connect DeviceID auth method is not supported for anti-cheat|
|`RTC_TOO_MANY_PARTICIPANTS`|EOS RTC room cannot accept more participants|
|`RTC_ROOM_ALREADY_EXISTS`|EOS RTC room already exists|
|`RTC_USER_KICKED`|The user kicked out from the room|
|`RTC_USER_BANNED`|The user is banned|
|`RTC_ROOM_WAS_LEFT`|EOS RTC room was left successfully|
|`RTC_RECONNECTION_TIME_GATE_EXPIRED`|Connection dropped due to long timeout|
|`RTC_SHUTDOWN_INVOKED`|EOS RTC room was left due to platform release|
|`RTC_USERIS_IN_BLOCKLIST`|EOS RTC operation failed because the user is in the local user's block list|
|`PROGRESSION_SNAPSHOT_SNAPSHOT_ID_UNAVAILABLE`|The number of available Snapshot IDs have all been exhausted.|
|`KWS__PARENT_EMAIL_MISSING`|The KWS user does not have a parental email associated with the account. The parent account was unlinked or deleted|
|`KWS_USER_GRADUATED`|The KWS user is no longer a minor and trying to update the parent email|
|`ANDROID__JAVA_VM_NOT_STORED`|EOS Android VM not stored|
|`ANDROID_RESERVED_MUST_REFERENCE_LOCAL_VM`|EOS Android if Reserved is set it must reference stored VM|
|`ANDROID_RESERVED_MUST_BE_NULL`|EOS Android Reserved must not be provided|
|`PERMISSION_REQUIRED_PATCH_AVAILABLE`|Patch required before the user can use the privilege|
|`PERMISSION_REQUIRED_SYSTEM_UPDATE`|System update required before the user can use the privilege|
|`PERMISSION_AGE_RESTRICTION_FAILURE`|Parental control failure usually|
|`PERMISSION_ACCOUNT_TYPE_FAILURE`|Premium Account Subscription required but not available|
|`PERMISSION_CHAT_RESTRICTION`|User restricted from chat|
|`PERMISSION_UGC_RESTRICTION`|User restricted from User Generated Content|
|`PERMISSION_ONLINE_PLAY_RESTRICTED`|Online play is restricted|
|`DESKTOP_CROSSPLAY_APPLICATION_NOT_BOOTSTRAPPED`|The application was not launched through the Bootstrapper. Desktop crossplay functionality is unavailable.|
|`DESKTOP_CROSSPLAY_SERVICE_NOT_INSTALLED`|The redistributable service is not installed.|
|`DESKTOP_CROSSPLAY_SERVICE_START_FAILED`|The desktop crossplay service failed to start.|
|`DESKTOP_CROSSPLAY_SERVICE_NOT_RUNNING`|The desktop crossplay service is no longer running for an unknown reason.|
|`CUSTOM_INVITES_INVITE_FAILED`|When sending the custom invite failed.|
|`USER_INFO_BEST_DISPLAY_NAME_INDETERMINATE`|The best display name could not be safely determined.|
|`CONSOLE_INIT_CACHE_STORAGE_SIZE_KB_NOT_MULTIPLE_OF_16`|CacheStorageSizeKB must be a multiple of 16|
|`CONSOLE_INIT_CACHE_STORAGE_SIZE_KB_BELOW_MINIMUM_SIZE`|CacheStorageSizeKB is less than the minimum allowed|
|`CONSOLE_INIT_CACHE_STORAGE_SIZE_KB_EXCEEDS_MAXIMUM_SIZE`|CacheStorageSizeKB is greater than the maximum allowed (4000 MB)|
|`CONSOLE_INIT_CACHE_STORAGE_INDEX_OUT_OF_RANGE`|CacheStorageIndex is out of its allowed range|
|`UNEXPECTED_ERROR`|An unexpected error that we cannot identify has occurred|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_COMPARISON_OP

**Epic Online Services Enum:** [EOS_EComparisonOp](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-comparison-op)

These constants are referenced by the following functions:

* [eos_lobby_search_remove_parameter](lobbies#eos_lobby_search_remove_parameter)
* [eos_lobby_search_set_parameter](lobbies#eos_lobby_search_set_parameter)
* [eos_session_search_remove_parameter](sessions#eos_session_search_remove_parameter)
* [eos_session_search_set_parameter](sessions#eos_session_search_set_parameter)

<br>

|Member|Description|
|----|----|
|`EQUAL`|Value must equal the one stored on the lobby/session|
|`NOT_EQUAL`|Value must not equal the one stored on the lobby/session|
|`GREATER_THAN`|Value must be strictly greater than the one stored on the lobby/session|
|`GREATER_THAN_OR_EQUAL`|Value must be greater than or equal to the one stored on the lobby/session|
|`LESS_THAN`|Value must be strictly less than the one stored on the lobby/session|
|`LESS_THAN_OR_EQUAL`|Value must be less than or equal to the one stored on the lobby/session|
|`DISTANCE`|Prefer values nearest the one specified i.e. abs(SearchValue-SessionValue) closest to 0|
|`ANY_OF`|Value stored on the lobby/session may be any from a specified list|
|`NOT_ANY_OF`|Value stored on the lobby/session may NOT be any from a specified list|
|`ONE_OF`|This one value is a part of a collection|
|`NOT_ONE_OF`|This one value is NOT part of a collection|
|`CONTAINS`|This value is a CASE SENSITIVE substring of an attribute stored on the lobby/session|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_LOG_CATEGORY

**Epic Online Services Enum:** [EOS_ELogCategory](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-log-category)

These constants represent the available logging categories.

These constants are referenced by the following functions:

* [eos_logging_set_log_level](general#eos_logging_set_log_level)

<br>

|Member|Description|
|----|----|
|`CORE`|Low level logs unrelated to specific services|
|`AUTH`|Logs related to the Auth service|
|`FRIENDS`|Logs related to the Friends service|
|`PRESENCE`|Logs related to the Presence service|
|`USER_INFO`|Logs related to the UserInfo service|
|`HTTP_SERIALIZATION`|Logs related to HTTP serialization|
|`ECOM`|Logs related to the Ecommerce service|
|`P2P`|Logs related to the P2P service|
|`SESSIONS`|Logs related to the Sessions service|
|`RATE_LIMITER`|Logs related to rate limiting|
|`PLAYER_DATA_STORAGE`|Logs related to the PlayerDataStorage service|
|`ANALYTICS`|Logs related to sdk analytics|
|`MESSAGING`|Logs related to the messaging service|
|`CONNECT`|Logs related to the Connect service|
|`OVERLAY`|Logs related to the Overlay|
|`ACHIEVEMENTS`|Logs related to the Achievements service|
|`STATS`|Logs related to the Stats service|
|`UI`|Logs related to the UI service|
|`LOBBY`|Logs related to the lobby service|
|`LEADERBOARDS`|Logs related to the Leaderboards service|
|`KEYCHAIN`|Logs related to an internal Keychain feature that the authentication interfaces use|
|`IDENTITY_PROVIDER`|Logs related to external identity providers|
|`TITLE_STORAGE`|Logs related to Title Storage|
|`MODS`|Logs related to the Mods service|
|`ANTI_CHEAT`|Logs related to the Anti-Cheat service|
|`REPORTS`|Logs related to reports client|
|`SANCTIONS`|Logs related to the Sanctions service|
|`PROGRESSION_SNAPSHOTS`|Logs related to the Progression Snapshot service|
|`KWS`|Logs related to the Kids Web Services integration|
|`RTC`|Logs related to the RTC API|
|`RTC_ADMIN`|Logs related to the RTC Admin API|
|`INVENTORY`|Logs related to the Inventory service|
|`RECEIPT_VALIDATOR`|Logs related to the Receipt Validator API|
|`CUSTOM_INVITES`|Logs related to the Custom Invites API|
|`ALL_CATEGORIES`|Not a real log category. Used by [eos_logging_set_log_level](general#eos_logging_set_log_level) to set the log level for all categories at the same time|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_LOG_LEVEL

**Epic Online Services Enum:** [EOS_ELogLevel](https://dev.epicgames.com/docs/api-ref/enums/eos-e-log-level)

These constants represent the available logging levels. When a log message is output, it has an associated log level. Messages will only be sent to the callback function if the message is associated log level is less than or equal to the configured log level for that category.

These constants are referenced by the following functions:

* [eos_logging_set_log_level](general#eos_logging_set_log_level)

<br>

|Member|Description|
|----|----|
|`EOS_LOG_OFF`||
|`EOS_LOG_FATAL`||
|`EOS_LOG_ERROR`||
|`EOS_LOG_WARNING`||
|`EOS_LOG_INFO`||
|`EOS_LOG_VERBOSE`||
|`EOS_LOG_VERY_VERBOSE`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_INVALID_NOTIFICATIONID

This macro represents an invalid notification ID.

<br>

|Member|Description|
|----|----|
|`EOS_INVALID_NOTIFICATIONID`||

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicResult

A struct containing a result's status code and its representation in text.

This struct is referenced by the following functions:

* [eos_shutdown](general#eos_shutdown)
* [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session)
* [eos_metrics_end_player_session](metrics#eos_metrics_end_player_session)
* [eos_progression_snapshot_end_snapshot](progression_snapshot#eos_progression_snapshot_end_snapshot)
* [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code.|

<br>