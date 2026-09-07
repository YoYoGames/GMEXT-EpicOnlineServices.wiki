<a id="top"></a>

# **General**

This module covers the extension's top-level, no-interface functions - initialization,
shutdown, version/ID helpers - plus the shared constants used across every other module
([EpicResult](general#epicresult), comparison/attribute types for session/lobby search, and a handful of enums
reserved for EOS interfaces this extension doesn't wrap yet).

## Functions

Provided functions:

* [eos_test](general#eos_test)
* [eos_api_last_error](general#eos_api_last_error)
* [eos_api_is_initialized](general#eos_api_is_initialized)
* [eos_api_initialize](general#eos_api_initialize)
* [eos_api_shutdown](general#eos_api_shutdown)
* [eos_api_get_version](general#eos_api_get_version)
* [eos_api_result_to_string](general#eos_api_result_to_string)
* [eos_api_result_is_operation_complete](general#eos_api_result_is_operation_complete)
* [eos_api_application_status_to_string](general#eos_api_application_status_to_string)
* [eos_api_network_status_to_string](general#eos_api_network_status_to_string)
* [eos_api_epic_account_id_is_valid](general#eos_api_epic_account_id_is_valid)
* [eos_api_product_user_id_is_valid](general#eos_api_product_user_id_is_valid)

## Constants

These are the constants used by this API:

* [EpicResult](general#epicresult)
* [EpicApplicationStatus](general#epicapplicationstatus)
* [EpicNetworkStatus](general#epicnetworkstatus)
* [EpicDesktopCrossplayStatus](general#epicdesktopcrossplaystatus)
* [EpicComparisonOp](general#epiccomparisonop)
* [EpicAttributeType](general#epicattributetype)
* [EpicAntiCheatClientMode](general#epicanticheatclientmode)
* [EpicAntiCheatClientViolationType](general#epicanticheatclientviolationtype)
* [EpicAntiCheatCommonClientType](general#epicanticheatcommonclienttype)
* [EpicAntiCheatCommonClientPlatform](general#epicanticheatcommonclientplatform)
* [EpicAntiCheatCommonClientAction](general#epicanticheatcommonclientaction)
* [EpicAntiCheatCommonClientActionReason](general#epicanticheatcommonclientactionreason)
* [EpicAntiCheatCommonClientAuthStatus](general#epicanticheatcommonclientauthstatus)
* [EpicAntiCheatCommonClientFlags](general#epicanticheatcommonclientflags)
* [EpicAntiCheatCommonClientInput](general#epicanticheatcommonclientinput)
* [EpicAntiCheatCommonEventType](general#epicanticheatcommoneventtype)
* [EpicAntiCheatCommonEventParamType](general#epicanticheatcommoneventparamtype)
* [EpicAntiCheatCommonGameRoundCompetitionType](general#epicanticheatcommongameroundcompetitiontype)
* [EpicAntiCheatCommonPlayerMovementState](general#epicanticheatcommonplayermovementstate)
* [EpicAntiCheatCommonPlayerTakeDamageSource](general#epicanticheatcommonplayertakedamagesource)
* [EpicAntiCheatCommonPlayerTakeDamageType](general#epicanticheatcommonplayertakedamagetype)
* [EpicAntiCheatCommonPlayerTakeDamageResult](general#epicanticheatcommonplayertakedamageresult)
* [EpicIntegratedPlatformManagementFlags](general#epicintegratedplatformmanagementflags)
* [EpicIntegratedPlatformPreLogoutAction](general#epicintegratedplatformprelogoutaction)
* [EpicKWSPermissionStatus](general#epickwspermissionstatus)
* [EpicModEnumerationType](general#epicmodenumerationtype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_test

Internal sanity-check function that confirms the extension's native library has loaded and is
callable. It always returns the constant `1993` and does not touch the EOS SDK in any way. Not part
of the Epic Online Services API itself.

<br>

**Syntax:**

> ```gml
> eos_test()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_last_error

Returns the error message set by the most recent failed call into this extension, across every
module. Most functions clear this at the start of the call and, on failure, set it to the SDK's own
result-code text (see [eos_api_result_to_string](general#eos_api_result_to_string)) or a short internal validation message
(e.g. a required parameter was empty).

> [!NOTE]
>
>  This is a single shared value, not per-function or per-thread. Read it immediately after a
> call fails, before making any other extension call.

<br>

**Syntax:**

> ```gml
> eos_api_last_error()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
if (eos_api_initialize("MyGame", "1.0") != EpicResult.Success)
{
    show_debug_message("Initialize failed: " + eos_api_last_error());
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_is_initialized

**Epic Online Services Function:** [EOS_Initialize](https://dev.epicgames.com/docs/api-ref/functions/eos-initialize)

Returns whether [eos_api_initialize](general#eos_api_initialize) has already succeeded. The SDK can only be initialized
once per process, so check this before calling [eos_api_initialize](general#eos_api_initialize) again.

<br>

**Syntax:**

> ```gml
> eos_api_is_initialized()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_initialize

**Epic Online Services Function:** [EOS_Initialize](https://dev.epicgames.com/docs/api-ref/functions/eos-initialize)

Initializes the Epic Online Services SDK. This must be the first call you make into this extension,
and must only be called once - call [eos_api_is_initialized](general#eos_api_is_initialized) first if you're not sure
whether it has already run. Once this succeeds, create the platform handle with
[eos_platform_create](platform#eos_platform_create).

<br>

**Syntax:**

> ```gml
> eos_api_initialize(product_name, product_version)
> ```

|Argument|Type|Description|
|----|----|----|
|product_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of your product. Must be non-empty, at most 64 characters, and use<br>only `A-Z a-z 0-9 . _ space ! ? & - ( ) + :`.|
|product_version|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Version string of your product, same character rules as `product_name`.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

> [!NOTE]
>
>  `EpicResult.Success` is also returned (as a no-op) if the SDK is already initialized.

<br>

**Example:**

```gml
if (eos_api_initialize("MyGame", "1.0.0") == EpicResult.Success)
{
    eos_platform_create(working_directory);
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_shutdown

**Epic Online Services Function:** [EOS_Shutdown](https://dev.epicgames.com/docs/api-ref/functions/eos-shutdown)

Shuts down the Epic Online Services SDK. Releases the platform handle first if one is still open, so
you don't need to call [eos_platform_release](platform#eos_platform_release) yourself beforehand. No further calls into
this extension are valid after this succeeds.

> [!WARNING]
>
>  Call this once, right before your game closes.

<br>

**Syntax:**

> ```gml
> eos_api_shutdown()
> ```

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
/// Game End Event
eos_api_shutdown();
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_get_version

**Epic Online Services Function:** [EOS_GetVersion](https://dev.epicgames.com/docs/api-ref/functions/eos-get-version)

Returns the version string of the vendored EOSSDK binary this extension was built against.

<br>

**Syntax:**

> ```gml
> eos_api_get_version()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message($"EpicOnlineServices Version: {eos_api_get_version()}");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_result_to_string

**Epic Online Services Function:** [EOS_EResult_ToString](https://dev.epicgames.com/docs/api-ref/functions/eos-eresult-to-string)

Returns the human-readable text for a [EpicResult](general#epicresult) value.

<br>

**Syntax:**

> ```gml
> eos_api_result_to_string(result)
> ```

|Argument|Type|Description|
|----|----|----|
|result|[EpicResult](general#epicresult)|The result code to convert.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_result_is_operation_complete

**Epic Online Services Function:** [EOS_EResult_IsOperationComplete](https://dev.epicgames.com/docs/api-ref/functions/eos-eresult-is-operation-complete)

Returns whether a [EpicResult](general#epicresult) value represents a finished operation. Most codes are
terminal (`true`); `EpicResult.OperationWillRetry` is the one common case that is not (`false`) - the
SDK will call your callback again later with a further result.

<br>

**Syntax:**

> ```gml
> eos_api_result_is_operation_complete(result)
> ```

|Argument|Type|Description|
|----|----|----|
|result|[EpicResult](general#epicresult)|The result code to check.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_application_status_to_string

**Epic Online Services Function:** [EOS_EApplicationStatus_ToString](https://dev.epicgames.com/docs/api-ref/functions/eos-eapplication-status-to-string)

Returns the human-readable text for a [EpicApplicationStatus](general#epicapplicationstatus) value.

<br>

**Syntax:**

> ```gml
> eos_api_application_status_to_string(status)
> ```

|Argument|Type|Description|
|----|----|----|
|status|[EpicApplicationStatus](general#epicapplicationstatus)|The status value to convert.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_network_status_to_string

**Epic Online Services Function:** [EOS_ENetworkStatus_ToString](https://dev.epicgames.com/docs/api-ref/functions/eos-enetwork-status-to-string)

Returns the human-readable text for a [EpicNetworkStatus](general#epicnetworkstatus) value.

<br>

**Syntax:**

> ```gml
> eos_api_network_status_to_string(status)
> ```

|Argument|Type|Description|
|----|----|----|
|status|[EpicNetworkStatus](general#epicnetworkstatus)|The status value to convert.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_epic_account_id_is_valid

**Epic Online Services Function:** [EOS_EpicAccountId_IsValid](https://dev.epicgames.com/docs/api-ref/functions/eos-epic-account-id-is-valid)

Returns whether a string is a well-formed Epic Account ID. This only checks the string's shape - it
does not confirm the account actually exists or is logged in.

<br>

**Syntax:**

> ```gml
> eos_api_epic_account_id_is_valid(account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID string to validate.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_api_product_user_id_is_valid

**Epic Online Services Function:** [EOS_ProductUserId_IsValid](https://dev.epicgames.com/docs/api-ref/functions/eos-product-user-id-is-valid)

Returns whether a string is a well-formed Product User ID. This only checks the string's shape - it
does not confirm the account actually exists or is logged in.

<br>

**Syntax:**

> ```gml
> eos_api_product_user_id_is_valid(product_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID string to validate.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicResult

**Epic Online Services Enum:** [EOS_EResult](https://dev.epicgames.com/docs/api-ref/enums/eos-e-result)

The status/result code returned by (or passed into a callback by) nearly every function in this
extension. `EpicResult.Success` means the call succeeded; every other value is an error or an
in-progress/retry state. Use [eos_api_result_to_string](general#eos_api_result_to_string) to get human-readable text for any
value.

> [!WARNING]
>
>  This enum does not list the `AntiCheat_*`, `Mods_*` and `KWS_*` result families. Those
> three EOS interfaces are not wrapped by this extension, so nothing here can return one of their
> codes. Every other family the SDK defines is declared. If you ever receive a value with no matching
> constant, pass it to [eos_api_result_to_string](general#eos_api_result_to_string), which round-trips through the SDK and
> names any code it knows.

These constants are referenced by the following functions:

* [eos_custominvites_finalize_invite](custom_invites#eos_custominvites_finalize_invite)
* [eos_api_initialize](general#eos_api_initialize)
* [eos_api_shutdown](general#eos_api_shutdown)
* [eos_api_result_to_string](general#eos_api_result_to_string)
* [eos_api_result_is_operation_complete](general#eos_api_result_is_operation_complete)
* [eos_platform_create](platform#eos_platform_create)
* [eos_platform_check_for_launcher_and_restart](platform#eos_platform_check_for_launcher_and_restart)
* [eos_platform_set_network_status](platform#eos_platform_set_network_status)
* [eos_logging_set_log_level](logging#eos_logging_set_log_level)
* [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id)
* [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)
* [eos_ui_pause_social_overlay](user_interface#eos_ui_pause_social_overlay)
* [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session)
* [eos_metrics_end_player_session](metrics#eos_metrics_end_player_session)
* [eos_progression_snapshot_add_progression](progression_snapshot#eos_progression_snapshot_add_progression)
* [eos_progression_snapshot_end_snapshot](progression_snapshot#eos_progression_snapshot_end_snapshot)
* [eos_presence_modification_set_status](presence#eos_presence_modification_set_status)
* [eos_presence_modification_set_raw_rich_text](presence#eos_presence_modification_set_raw_rich_text)
* [eos_presence_modification_set_data](presence#eos_presence_modification_set_data)
* [eos_presence_modification_delete_data](presence#eos_presence_modification_delete_data)
* [eos_sessions_session_search_set_session_id](sessions#eos_sessions_session_search_set_session_id)
* [eos_sessions_session_search_set_target_user_id](sessions#eos_sessions_session_search_set_target_user_id)
* [eos_sessions_session_modification_set_bucket_id](sessions#eos_sessions_session_modification_set_bucket_id)
* [eos_sessions_session_modification_set_host_address](sessions#eos_sessions_session_modification_set_host_address)
* [eos_sessions_session_modification_set_permission_level](sessions#eos_sessions_session_modification_set_permission_level)
* [eos_sessions_session_modification_set_join_in_progress_allowed](sessions#eos_sessions_session_modification_set_join_in_progress_allowed)
* [eos_sessions_session_modification_set_max_players](sessions#eos_sessions_session_modification_set_max_players)
* [eos_sessions_session_modification_set_invites_allowed](sessions#eos_sessions_session_modification_set_invites_allowed)
* [eos_sessions_session_modification_add_attribute_string](sessions#eos_sessions_session_modification_add_attribute_string)
* [eos_sessions_session_modification_add_attribute_bool](sessions#eos_sessions_session_modification_add_attribute_bool)
* [eos_sessions_session_modification_add_attribute_double](sessions#eos_sessions_session_modification_add_attribute_double)
* [eos_sessions_session_modification_remove_attribute](sessions#eos_sessions_session_modification_remove_attribute)
* [eos_sessions_session_search_set_parameter](sessions#eos_sessions_session_search_set_parameter)
* [eos_sessions_session_search_remove_parameter](sessions#eos_sessions_session_search_remove_parameter)
* [eos_lobby_lobby_modification_set_permission_level](lobbies#eos_lobby_lobby_modification_set_permission_level)
* [eos_lobby_lobby_modification_set_max_members](lobbies#eos_lobby_lobby_modification_set_max_members)
* [eos_lobby_lobby_modification_set_bucket_id](lobbies#eos_lobby_lobby_modification_set_bucket_id)
* [eos_lobby_lobby_modification_set_invites_allowed](lobbies#eos_lobby_lobby_modification_set_invites_allowed)
* [eos_lobby_lobby_modification_add_attribute_string](lobbies#eos_lobby_lobby_modification_add_attribute_string)
* [eos_lobby_lobby_modification_add_attribute_bool](lobbies#eos_lobby_lobby_modification_add_attribute_bool)
* [eos_lobby_lobby_modification_add_attribute_double](lobbies#eos_lobby_lobby_modification_add_attribute_double)
* [eos_lobby_lobby_modification_remove_attribute](lobbies#eos_lobby_lobby_modification_remove_attribute)
* [eos_lobby_lobby_modification_add_member_attribute_string](lobbies#eos_lobby_lobby_modification_add_member_attribute_string)
* [eos_lobby_lobby_modification_add_member_attribute_bool](lobbies#eos_lobby_lobby_modification_add_member_attribute_bool)
* [eos_lobby_lobby_modification_add_member_attribute_double](lobbies#eos_lobby_lobby_modification_add_member_attribute_double)
* [eos_lobby_lobby_modification_remove_member_attribute](lobbies#eos_lobby_lobby_modification_remove_member_attribute)
* [eos_lobby_lobby_search_set_lobby_id](lobbies#eos_lobby_lobby_search_set_lobby_id)
* [eos_lobby_lobby_search_set_target_user_id](lobbies#eos_lobby_lobby_search_set_target_user_id)
* [eos_lobby_lobby_search_set_parameter_string](lobbies#eos_lobby_lobby_search_set_parameter_string)
* [eos_lobby_lobby_search_set_parameter_bool](lobbies#eos_lobby_lobby_search_set_parameter_bool)
* [eos_lobby_lobby_search_set_parameter_double](lobbies#eos_lobby_lobby_search_set_parameter_double)
* [eos_lobby_lobby_search_remove_parameter](lobbies#eos_lobby_lobby_search_remove_parameter)
* [eos_lobby_lobby_search_set_max_results](lobbies#eos_lobby_lobby_search_set_max_results)
* [eos_p2p_send_packet](p2p#eos_p2p_send_packet)
* [eos_p2p_accept_connection](p2p#eos_p2p_accept_connection)
* [eos_p2p_close_connection](p2p#eos_p2p_close_connection)
* [eos_p2p_close_connections](p2p#eos_p2p_close_connections)
* [eos_p2p_set_relay_control](p2p#eos_p2p_set_relay_control)
* [eos_p2p_set_port_range](p2p#eos_p2p_set_port_range)
* [eos_p2p_set_packet_queue_size](p2p#eos_p2p_set_packet_queue_size)
* [eos_p2p_clear_packet_queue](p2p#eos_p2p_clear_packet_queue)
* [eos_rtc_join_room](rtc#eos_rtc_join_room)
* [eos_rtc_leave_room](rtc#eos_rtc_leave_room)
* [eos_rtc_block_participant](rtc#eos_rtc_block_participant)
* [eos_rtc_add_notify_disconnected](rtc#eos_rtc_add_notify_disconnected)
* [eos_rtc_audio_update_sending](rtc#eos_rtc_audio_update_sending)
* [eos_rtc_audio_update_receiving](rtc#eos_rtc_audio_update_receiving)
* [eos_rtc_audio_update_sending_volume](rtc#eos_rtc_audio_update_sending_volume)
* [eos_rtc_audio_update_receiving_volume](rtc#eos_rtc_audio_update_receiving_volume)
* [eos_rtc_audio_update_participant_volume](rtc#eos_rtc_audio_update_participant_volume)
* [eos_rtc_audio_query_input_devices](rtc#eos_rtc_audio_query_input_devices)
* [eos_rtc_audio_query_output_devices](rtc#eos_rtc_audio_query_output_devices)
* [eos_rtc_audio_set_input_device_settings](rtc#eos_rtc_audio_set_input_device_settings)
* [eos_rtc_audio_set_output_device_settings](rtc#eos_rtc_audio_set_output_device_settings)
* [eos_rtc_audio_register_platform_user](rtc#eos_rtc_audio_register_platform_user)
* [eos_rtc_audio_unregister_platform_user](rtc#eos_rtc_audio_unregister_platform_user)
* [eos_rtc_data_send_data](rtc#eos_rtc_data_send_data)
* [eos_rtc_data_update_sending](rtc#eos_rtc_data_update_sending)
* [eos_rtc_data_update_receiving](rtc#eos_rtc_data_update_receiving)

These constants are referenced by the following structs:

* [EpicAchievementsQueryDefinitionsCallbackInfo](achievements#epicachievementsquerydefinitionscallbackinfo)
* [EpicAchievementsQueryPlayerAchievementsCallbackInfo](achievements#epicachievementsqueryplayerachievementscallbackinfo)
* [EpicAchievementsUnlockAchievementsCallbackInfo](achievements#epicachievementsunlockachievementscallbackinfo)
* [EpicAuthLoginCallbackInfo](auth#epicauthlogincallbackinfo)
* [EpicAuthLogoutCallbackInfo](auth#epicauthlogoutcallbackinfo)
* [EpicAuthLinkAccountCallbackInfo](auth#epicauthlinkaccountcallbackinfo)
* [EpicAuthDeletePersistentAuthCallbackInfo](auth#epicauthdeletepersistentauthcallbackinfo)
* [EpicAuthQueryIdTokenCallbackInfo](auth#epicauthqueryidtokencallbackinfo)
* [EpicAuthVerifyIdTokenCallbackInfo](auth#epicauthverifyidtokencallbackinfo)
* [EpicAuthVerifyUserAuthCallbackInfo](auth#epicauthverifyuserauthcallbackinfo)
* [EpicConnectLoginCallbackInfo](connect#epicconnectlogincallbackinfo)
* [EpicConnectCreateUserCallbackInfo](connect#epicconnectcreateusercallbackinfo)
* [EpicConnectLinkAccountCallbackInfo](connect#epicconnectlinkaccountcallbackinfo)
* [EpicConnectUnlinkAccountCallbackInfo](connect#epicconnectunlinkaccountcallbackinfo)
* [EpicConnectCreateDeviceIdCallbackInfo](connect#epicconnectcreatedeviceidcallbackinfo)
* [EpicConnectDeleteDeviceIdCallbackInfo](connect#epicconnectdeletedeviceidcallbackinfo)
* [EpicConnectTransferDeviceIdAccountCallbackInfo](connect#epicconnecttransferdeviceidaccountcallbackinfo)
* [EpicConnectLogoutCallbackInfo](connect#epicconnectlogoutcallbackinfo)
* [EpicConnectVerifyIdTokenCallbackInfo](connect#epicconnectverifyidtokencallbackinfo)
* [EpicConnectQueryExternalAccountMappingsCallbackInfo](connect#epicconnectqueryexternalaccountmappingscallbackinfo)
* [EpicConnectQueryProductUserIdMappingsCallbackInfo](connect#epicconnectqueryproductuseridmappingscallbackinfo)
* [EpicCustomInvitesSendCustomInviteCallbackInfo](custom_invites#epiccustominvitessendcustominvitecallbackinfo)
* [EpicCustomInvitesSendRequestToJoinCallbackInfo](custom_invites#epiccustominvitessendrequesttojoincallbackinfo)
* [EpicCustomInvitesAcceptRequestToJoinCallbackInfo](custom_invites#epiccustominvitesacceptrequesttojoincallbackinfo)
* [EpicCustomInvitesRejectRequestToJoinCallbackInfo](custom_invites#epiccustominvitesrejectrequesttojoincallbackinfo)
* [EpicEcomCatalogOffer](ecom#epicecomcatalogoffer)
* [EpicEcomQueryOwnershipCallbackInfo](ecom#epicecomqueryownershipcallbackinfo)
* [EpicEcomQueryOwnershipBySandboxIdsCallbackInfo](ecom#epicecomqueryownershipbysandboxidscallbackinfo)
* [EpicEcomQueryOwnershipTokenCallbackInfo](ecom#epicecomqueryownershiptokencallbackinfo)
* [EpicEcomQueryEntitlementsCallbackInfo](ecom#epicecomqueryentitlementscallbackinfo)
* [EpicEcomQueryEntitlementTokenCallbackInfo](ecom#epicecomqueryentitlementtokencallbackinfo)
* [EpicEcomQueryOffersCallbackInfo](ecom#epicecomqueryofferscallbackinfo)
* [EpicEcomCheckoutCallbackInfo](ecom#epicecomcheckoutcallbackinfo)
* [EpicEcomRedeemEntitlementsCallbackInfo](ecom#epicecomredeementitlementscallbackinfo)
* [EpicFriendsQueryFriendsCallbackInfo](friends#epicfriendsqueryfriendscallbackinfo)
* [EpicUserInfoQueryUserInfoCallbackInfo](user_info#epicuserinfoqueryuserinfocallbackinfo)
* [EpicStatsIngestStatCallbackInfo](stats#epicstatsingeststatcallbackinfo)
* [EpicStatsQueryStatsCallbackInfo](stats#epicstatsquerystatscallbackinfo)
* [EpicUIShowFriendsCallbackInfo](user_interface#epicuishowfriendscallbackinfo)
* [EpicUIShowNativeProfileCallbackInfo](user_interface#epicuishownativeprofilecallbackinfo)
* [EpicUIHideFriendsCallbackInfo](user_interface#epicuihidefriendscallbackinfo)
* [EpicUIShowBlockPlayerCallbackInfo](user_interface#epicuishowblockplayercallbackinfo)
* [EpicUIShowReportPlayerCallbackInfo](user_interface#epicuishowreportplayercallbackinfo)
* [EpicProgressionSnapshotSubmitSnapshotCallbackInfo](progression_snapshot#epicprogressionsnapshotsubmitsnapshotcallbackinfo)
* [EpicProgressionSnapshotDeleteSnapshotCallbackInfo](progression_snapshot#epicprogressionsnapshotdeletesnapshotcallbackinfo)
* [EpicReportsSendPlayerBehaviorReportCallbackInfo](reports#epicreportssendplayerbehaviorreportcallbackinfo)
* [EpicSanctionsQueryActivePlayerSanctionsCallbackInfo](sanctions#epicsanctionsqueryactiveplayersanctionscallbackinfo)
* [EpicSanctionsCreatePlayerSanctionAppealCallbackInfo](sanctions#epicsanctionscreateplayersanctionappealcallbackinfo)
* [EpicLeaderboardsQueryDefinitionsCallbackInfo](leaderboards#epicleaderboardsquerydefinitionscallbackinfo)
* [EpicLeaderboardsQueryRanksCallbackInfo](leaderboards#epicleaderboardsqueryrankscallbackinfo)
* [EpicLeaderboardsQueryUserScoresCallbackInfo](leaderboards#epicleaderboardsqueryuserscorescallbackinfo)
* [EpicPresenceQueryPresenceCallbackInfo](presence#epicpresencequerypresencecallbackinfo)
* [EpicPresenceSetPresenceCallbackInfo](presence#epicpresencesetpresencecallbackinfo)
* [EpicSessionsUpdateSessionCallbackInfo](sessions#epicsessionsupdatesessioncallbackinfo)
* [EpicSessionsDestroySessionCallbackInfo](sessions#epicsessionsdestroysessioncallbackinfo)
* [EpicSessionsStartSessionCallbackInfo](sessions#epicsessionsstartsessioncallbackinfo)
* [EpicSessionsEndSessionCallbackInfo](sessions#epicsessionsendsessioncallbackinfo)
* [EpicSessionsJoinSessionCallbackInfo](sessions#epicsessionsjoinsessioncallbackinfo)
* [EpicSessionsRegisterPlayersCallbackInfo](sessions#epicsessionsregisterplayerscallbackinfo)
* [EpicSessionsUnregisterPlayersCallbackInfo](sessions#epicsessionsunregisterplayerscallbackinfo)
* [EpicSessionsFindCallbackInfo](sessions#epicsessionsfindcallbackinfo)
* [EpicSessionsSendInviteCallbackInfo](sessions#epicsessionssendinvitecallbackinfo)
* [EpicSessionsRejectInviteCallbackInfo](sessions#epicsessionsrejectinvitecallbackinfo)
* [EpicSessionsQueryInvitesCallbackInfo](sessions#epicsessionsqueryinvitescallbackinfo)
* [EpicLobbyCreateLobbyCallbackInfo](lobbies#epiclobbycreatelobbycallbackinfo)
* [EpicLobbyDestroyLobbyCallbackInfo](lobbies#epiclobbydestroylobbycallbackinfo)
* [EpicLobbyJoinLobbyCallbackInfo](lobbies#epiclobbyjoinlobbycallbackinfo)
* [EpicLobbyLeaveLobbyCallbackInfo](lobbies#epiclobbyleavelobbycallbackinfo)
* [EpicLobbyUpdateLobbyCallbackInfo](lobbies#epiclobbyupdatelobbycallbackinfo)
* [EpicLobbyPromoteMemberCallbackInfo](lobbies#epiclobbypromotemembercallbackinfo)
* [EpicLobbyKickMemberCallbackInfo](lobbies#epiclobbykickmembercallbackinfo)
* [EpicLobbySearchFindCallbackInfo](lobbies#epiclobbysearchfindcallbackinfo)
* [EpicLobbyRTCRoomConnectionChangedCallbackInfo](lobbies#epiclobbyrtcroomconnectionchangedcallbackinfo)
* [EpicLobbyJoinLobbyByIdCallbackInfo](lobbies#epiclobbyjoinlobbybyidcallbackinfo)
* [EpicLobbyHardMuteMemberCallbackInfo](lobbies#epiclobbyhardmutemembercallbackinfo)
* [EpicLobbySendInviteCallbackInfo](lobbies#epiclobbysendinvitecallbackinfo)
* [EpicLobbyRejectInviteCallbackInfo](lobbies#epiclobbyrejectinvitecallbackinfo)
* [EpicLobbyQueryInvitesCallbackInfo](lobbies#epiclobbyqueryinvitescallbackinfo)
* [EpicP2PQueryNATTypeCallbackInfo](p2p#epicp2pquerynattypecallbackinfo)
* [EpicPlayerDataStorageQueryFileCallbackInfo](player_data_storage#epicplayerdatastoragequeryfilecallbackinfo)
* [EpicPlayerDataStorageQueryFileListCallbackInfo](player_data_storage#epicplayerdatastoragequeryfilelistcallbackinfo)
* [EpicPlayerDataStorageDuplicateFileCallbackInfo](player_data_storage#epicplayerdatastorageduplicatefilecallbackinfo)
* [EpicPlayerDataStorageDeleteFileCallbackInfo](player_data_storage#epicplayerdatastoragedeletefilecallbackinfo)
* [EpicPlayerDataStorageReadFileCallbackInfo](player_data_storage#epicplayerdatastoragereadfilecallbackinfo)
* [EpicPlayerDataStorageWriteFileCallbackInfo](player_data_storage#epicplayerdatastoragewritefilecallbackinfo)
* [EpicPlayerDataStorageDeleteCacheCallbackInfo](player_data_storage#epicplayerdatastoragedeletecachecallbackinfo)
* [EpicTitleStorageQueryFileCallbackInfo](title_storage#epictitlestoragequeryfilecallbackinfo)
* [EpicTitleStorageQueryFileListCallbackInfo](title_storage#epictitlestoragequeryfilelistcallbackinfo)
* [EpicTitleStorageReadFileCallbackInfo](title_storage#epictitlestoragereadfilecallbackinfo)
* [EpicTitleStorageDeleteCacheCallbackInfo](title_storage#epictitlestoragedeletecachecallbackinfo)
* [EpicRTCLeaveRoomCallbackInfo](rtc#epicrtcleaveroomcallbackinfo)
* [EpicRTCBlockParticipantCallbackInfo](rtc#epicrtcblockparticipantcallbackinfo)
* [EpicRTCDisconnectedCallbackInfo](rtc#epicrtcdisconnectedcallbackinfo)
* [EpicRTCAudioUpdateSendingCallbackInfo](rtc#epicrtcaudioupdatesendingcallbackinfo)
* [EpicRTCAudioUpdateReceivingCallbackInfo](rtc#epicrtcaudioupdatereceivingcallbackinfo)
* [EpicRTCAudioUpdateSendingVolumeCallbackInfo](rtc#epicrtcaudioupdatesendingvolumecallbackinfo)
* [EpicRTCAudioUpdateReceivingVolumeCallbackInfo](rtc#epicrtcaudioupdatereceivingvolumecallbackinfo)
* [EpicRTCAudioUpdateParticipantVolumeCallbackInfo](rtc#epicrtcaudioupdateparticipantvolumecallbackinfo)
* [EpicRTCAudioSetInputDeviceSettingsCallbackInfo](rtc#epicrtcaudiosetinputdevicesettingscallbackinfo)
* [EpicRTCAudioSetOutputDeviceSettingsCallbackInfo](rtc#epicrtcaudiosetoutputdevicesettingscallbackinfo)
* [EpicRTCAudioQueryInputDevicesCallbackInfo](rtc#epicrtcaudioqueryinputdevicescallbackinfo)
* [EpicRTCAudioQueryOutputDevicesCallbackInfo](rtc#epicrtcaudioqueryoutputdevicescallbackinfo)
* [EpicRTCAudioRegisterPlatformUserCallbackInfo](rtc#epicrtcaudioregisterplatformusercallbackinfo)
* [EpicRTCAudioUnregisterPlatformUserCallbackInfo](rtc#epicrtcaudiounregisterplatformusercallbackinfo)
* [EpicRTCDataUpdateSendingCallbackInfo](rtc#epicrtcdataupdatesendingcallbackinfo)
* [EpicRTCDataUpdateReceivingCallbackInfo](rtc#epicrtcdataupdatereceivingcallbackinfo)
* [EpicRTCJoinRoomCallbackInfo](rtc#epicrtcjoinroomcallbackinfo)

<br>

|Member|Description|
|----|----|
|`Success`|Successful result. No further error processing needed.|
|`NoConnection`|Failed due to no connection.|
|`InvalidCredentials`|Failed login due to invalid credentials.|
|`InvalidUser`|Failed due to invalid or missing user.|
|`InvalidAuth`|Failed due to invalid or missing authentication token for user (e.g. not logged in).|
|`AccessDenied`|Failed due to invalid access.|
|`MissingPermissions`|If the client does not possess the permission required.|
|`Token_Not_Account`|If the token provided does not represent an account.|
|`TooManyRequests`|Throttled due to too many requests.|
|`AlreadyPending`|Async request was already pending.|
|`InvalidParameters`|Invalid parameters specified for request.|
|`InvalidRequest`|Invalid request.|
|`UnrecognizedResponse`|Failed due to unable to parse or recognize a backend response.|
|`IncompatibleVersion`|Incompatible client for backend version.|
|`NotConfigured`|Not configured correctly for use.|
|`AlreadyConfigured`|Already configured for use.|
|`NotImplemented`|Feature not available on this implementation.|
|`Canceled`|Operation was canceled (likely by user).|
|`NotFound`|The requested information was not found.|
|`OperationWillRetry`|An error occurred during an asynchronous operation, and it will be retried.|
|`NoChange`|The request had no effect.|
|`VersionMismatch`|The request attempted to use multiple or inconsistent API versions.|
|`LimitExceeded`|A maximum limit was exceeded on the client, different from `TooManyRequests`.|
|`Disabled`|Feature or client ID performing the operation has been disabled.|
|`DuplicateNotAllowed`|Duplicate entry not allowed.|
|`MissingParameters_DEPRECATED`|Deprecated - no longer returned by the SDK.|
|`InvalidSandboxId`|Sandbox ID is invalid.|
|`TimedOut`|Request timed out.|
|`PartialResult`|A query returned some but not all of the requested results.|
|`Missing_Role`|Client is missing the white-listed role.|
|`Missing_Feature`|Client is missing the white-listed feature.|
|`Invalid_Sandbox`|The sandbox given to the backend is invalid.|
|`Invalid_Deployment`|The deployment given to the backend is invalid.|
|`Invalid_Product`|The product ID specified to the backend is invalid.|
|`Invalid_ProductUserID`|The product user ID specified to the backend is invalid.|
|`ServiceFailure`|There was a failure with the backend service.|
|`CacheDirectoryMissing`|Cache directory is not set in platform options.|
|`CacheDirectoryInvalid`|Cache directory is not accessible.|
|`InvalidState`|The request failed because resource was in an invalid state.|
|`RequestInProgress`|Request is in progress.|
|`ApplicationSuspended`|Application is suspended.|
|`NetworkDisconnected`|Network is disconnected.|
|`InsufficientOutputBuffer`|Given output buffer is insufficient to complete the operation.|
|`ClientPolicyMissingAction`|The associated feature or action is not enabled in the client policy.|
|`Auth_AccountLocked`|Account locked due to login failures.|
|`Auth_AccountLockedForUpdate`|Account locked by update operation.|
|`Auth_InvalidRefreshToken`|Refresh token used was invalid.|
|`Auth_InvalidToken`|Invalid access token, typically when switching between backend environments.|
|`Auth_AuthenticationFailure`|Invalid bearer token.|
|`Auth_InvalidPlatformToken`|Invalid platform token.|
|`Auth_WrongAccount`|Auth parameters are not associated with this account.|
|`Auth_WrongClient`|Auth parameters are not associated with this client.|
|`Auth_FullAccountRequired`|Full account is required.|
|`Auth_HeadlessAccountRequired`|Headless account is required.|
|`Auth_PasswordResetRequired`|Password reset is required.|
|`Auth_PasswordCannotBeReused`|Password was previously used and cannot be reused.|
|`Auth_Expired`|Authorization code/exchange code has expired.|
|`Auth_ScopeConsentRequired`|Consent has not been given by the user.|
|`Auth_ApplicationNotFound`|The application has no profile on the backend.|
|`Auth_ScopeNotFound`|The requested consent wasn't found on the backend.|
|`Auth_AccountFeatureRestricted`|This account has been denied access to login.|
|`Auth_AccountPortalLoadError`|The account portal web page failed to load.|
|`Auth_CorrectiveActionRequired`|The account requires a corrective action before it can log in.|
|`Auth_PinGrantCode`|Pin grant code initiated.|
|`Auth_PinGrantExpired`|Pin grant code attempt expired.|
|`Auth_PinGrantPending`|Pin grant code attempt pending.|
|`Auth_ExternalAuthNotLinked`|External auth source did not yield an account.|
|`Auth_ExternalAuthRevoked`|External auth access revoked.|
|`Auth_ExternalAuthInvalid`|External auth token cannot be interpreted.|
|`Auth_ExternalAuthRestricted`|External auth cannot be linked to this account due to restrictions.|
|`Auth_ExternalAuthCannotLogin`|External auth cannot be used for login.|
|`Auth_ExternalAuthExpired`|External auth is expired.|
|`Auth_ExternalAuthIsLastLoginType`|External auth cannot be removed since it's the last possible way to log in.|
|`Auth_ExchangeCodeNotFound`|Exchange code not found.|
|`Auth_OriginatingExchangeCodeSessionExpired`|Originating exchange code session has expired.|
|`Auth_AccountNotActive`|The account has been disabled and cannot be used for authentication.|
|`Auth_MFARequired`|MFA challenge required.|
|`Auth_ParentalControls`|Parental locks are in place.|
|`Auth_NoRealId`|Korea real ID association required but missing.|
|`Auth_UserInterfaceRequired`|The auth flow requires the social overlay UI, which is unavailable.|
|`Friends_InviteAwaitingAcceptance`|An outgoing friend invitation is waiting acceptance; sending another invite to the same user is erroneous.|
|`Friends_NoInvitation`|There is no friend invitation to accept/reject.|
|`Friends_AlreadyFriends`|Users are already friends, so sending another invite is erroneous.|
|`Friends_NotFriends`|Users are not friends, so deleting the friend is erroneous.|
|`Friends_TargetUserTooManyInvites`|Remote user has too many invites to receive new invites.|
|`Friends_LocalUserTooManyInvites`|Local user has too many invites to send new invites.|
|`Friends_TargetUserFriendLimitExceeded`|Remote user has too many friends to make a new friendship.|
|`Friends_LocalUserFriendLimitExceeded`|Local user has too many friends to make a new friendship.|
|`Presence_DataInvalid`|Request data was null or invalid.|
|`Presence_DataLengthInvalid`|Request contained too many or too few unique data items, or the request would overflow the maximum amount of data allowed.|
|`Presence_DataKeyInvalid`|Request contained data with an invalid key.|
|`Presence_DataKeyLengthInvalid`|Request contained data with a key too long or too short.|
|`Presence_DataValueInvalid`|Request contained data with an invalid value.|
|`Presence_DataValueLengthInvalid`|Request contained data with a value too long.|
|`Presence_RichTextInvalid`|Request contained an invalid rich text string.|
|`Presence_RichTextLengthInvalid`|Request contained a rich text string that was too long.|
|`Presence_StatusInvalid`|Request contained an invalid status state.|
|`Presence_RichTextNotSupported`|Request created with a template - rich text is not supported.|
|`Presence_TemplateNotSupported`|Request not created with a template - rich text expected.|
|`Presence_TemplateIdInvalid`|Invalid Rich Presence Template ID.|
|`Presence_TemplateTypeInvalid`|Template type value is not supported.|
|`Presence_TemplateKeyInvalid`|Template key is null or not supplied.|
|`Presence_TemplateValueInvalid`|Template value, if type is a string, is null or not supplie.|
|`Presence_TemplateNotFound`|Template id was not found for the product or deployment.|
|`Presence_TemplateInvalidVariableInput`|Failed to format template with given vairable data.|
|`Presence_TemplateLocalizationServerError`|Localization server failed to format template.|
|`Presence_TemplateUnknownError`|Unknown error formatting template.|
|`Ecom_EntitlementStale`|The entitlement retrieved is stale, re-query for updated information.|
|`Ecom_CatalogOfferStale`|The offer retrieved is stale, re-query for updated information.|
|`Ecom_CatalogItemStale`|The item or associated structure retrieved is stale, re-query for updated information.|
|`Ecom_CatalogOfferPriceInvalid`|One or more offers has an invalid price. This may be caused by the price setup.|
|`Ecom_CheckoutLoadError`|The checkout page failed to load.|
|`Ecom_PurchaseProcessing`|The player closed the purchase flow overlay after clicking the purchase button. The purchase may still go through - the game needs to query unredeemed entitlements for a short time.|
|`Ecom_CatalogOfferInvalid`|The offer is not valid in the catalog for the current sandbox.|
|`Sessions_SessionInProgress`|Session is already in progress.|
|`Sessions_TooManyPlayers`|Too many players to register with this session.|
|`Sessions_NoPermission`|Client has no permissions to access this session.|
|`Sessions_SessionAlreadyExists`|Session already exists in the system.|
|`Sessions_InvalidLock`|Session lock required for operation.|
|`Sessions_InvalidSession`|Invalid session reference.|
|`Sessions_SandboxNotAllowed`|Sandbox ID associated with auth didn't match.|
|`Sessions_InviteFailed`|Invite failed to send.|
|`Sessions_InviteNotFound`|Invite was not found with the service.|
|`Sessions_UpsertNotAllowed`|This client may not modify the session.|
|`Sessions_AggregationFailed`|Backend nodes unavailable to process request.|
|`Sessions_HostAtCapacity`|Individual backend node is at capacity.|
|`Sessions_SandboxAtCapacity`|Sandbox on node is at capacity.|
|`Sessions_SessionNotAnonymous`|An anonymous operation was attempted on a non-anonymous session.|
|`Sessions_OutOfSync`|Session is currently out of sync with the backend, data is saved locally but needs to sync with backend.|
|`Sessions_TooManyInvites`|User has received too many invites.|
|`Sessions_PresenceSessionExists`|Presence session already exists for the client.|
|`Sessions_DeploymentAtCapacity`|Deployment on node is at capacity.|
|`Sessions_NotAllowed`|Session operation not allowed.|
|`Sessions_PlayerSanctioned`|Session operation not allowed for a sanctioned player.|
|`PlayerDataStorage_FilenameInvalid`|Request filename was invalid.|
|`PlayerDataStorage_FilenameLengthInvalid`|Request filename was too long.|
|`PlayerDataStorage_FilenameInvalidChars`|Request filename contained invalid characters.|
|`PlayerDataStorage_FileSizeTooLarge`|Request operation would grow file too large.|
|`PlayerDataStorage_FileSizeInvalid`|Request file length is not valid.|
|`PlayerDataStorage_FileHandleInvalid`|Request file handle is not valid.|
|`PlayerDataStorage_DataInvalid`|Request data is invalid.|
|`PlayerDataStorage_DataLengthInvalid`|Request data length was invalid.|
|`PlayerDataStorage_StartIndexInvalid`|Request start index was invalid.|
|`PlayerDataStorage_RequestInProgress`|Request is in progress.|
|`PlayerDataStorage_UserThrottled`|User is marked as throttled, so some operations can't be performed because limits are exceeded.|
|`PlayerDataStorage_EncryptionKeyNotSet`|Encryption key is not set during SDK init - see the **Encryption Key** extension option.|
|`PlayerDataStorage_UserErrorFromDataCallback`|User data callback returned an error.|
|`PlayerDataStorage_FileHeaderHasNewerVersion`|The file has a header from a newer SDK version than this client.|
|`PlayerDataStorage_FileCorrupted`|The file is corrupted. In some cases retrying can fix the issue.|
|`Connect_ExternalTokenValidationFailed`|EOS Auth service deemed the external token invalid.|
|`Connect_UserAlreadyExists`|EOS Auth user already exists.|
|`Connect_AuthExpired`|EOS Auth expired.|
|`Connect_InvalidToken`|EOS Auth invalid token.|
|`Connect_UnsupportedTokenType`|EOS Auth doesn't support this token type.|
|`Connect_LinkAccountFailed`|EOS Auth account link failure.|
|`Connect_ExternalServiceUnavailable`|EOS Auth external service for validation was unavailable.|
|`Connect_ExternalServiceConfigurationFailure`|EOS Auth external service configuration failure with Dev Portal.|
|`Connect_LinkAccountFailedMissingNintendoIdAccount_DEPRECATED`|Deprecated - no longer returned by the SDK.|
|`UI_SocialOverlayLoadError`|The social overlay page failed to load.|
|`UI_InconsistentVirtualMemoryFunctions`|Virtual memory functions are an inconsistent mix of functions and nullptrs.|
|`Lobby_NotOwner`|Client has no permissions to modify this lobby.|
|`Lobby_InvalidLock`|Lobby lock required for operation.|
|`Lobby_LobbyAlreadyExists`|Lobby already exists in the system.|
|`Lobby_SessionInProgress`|Lobby is already in progress.|
|`Lobby_TooManyPlayers`|Too many players to register with this lobby.|
|`Lobby_NoPermission`|Client has no permissions to access this lobby.|
|`Lobby_InvalidSession`|Invalid lobby session reference.|
|`Lobby_SandboxNotAllowed`|Sandbox ID associated with auth didn't match.|
|`Lobby_InviteFailed`|Invite failed to send.|
|`Lobby_InviteNotFound`|Invite was not found with the service.|
|`Lobby_UpsertNotAllowed`|This client may not modify the lobby.|
|`Lobby_AggregationFailed`|Backend nodes unavailable to process request.|
|`Lobby_HostAtCapacity`|Individual backend node is at capacity.|
|`Lobby_SandboxAtCapacity`|Sandbox on node is at capacity.|
|`Lobby_TooManyInvites`|User has received too many invites.|
|`Lobby_DeploymentAtCapacity`|Deployment on node is at capacity.|
|`Lobby_NotAllowed`|Lobby operation not allowed.|
|`Lobby_MemberUpdateOnly`|While restoring a lost connection, lobby ownership changed and only local member data was updated.|
|`Lobby_PresenceLobbyExists`|Presence lobby already exists for the client.|
|`Lobby_VoiceNotEnabled`|Operation requires a lobby with voice enabled.|
|`Lobby_PlatformNotAllowed`|The client platform does not match the allowed platform list for the lobby.|
|`TitleStorage_UserErrorFromDataCallback`|User callback that receives data from storage returned error.|
|`TitleStorage_EncryptionKeyNotSet`|User forgot to set Encryption key during platform init. Title Storage can't work without it.|
|`TitleStorage_FileCorrupted`|Downloaded file is corrupted.|
|`TitleStorage_FileHeaderHasNewerVersion`|Downloaded file's format is newer than client SDK version.|
|`RTC_TooManyParticipants`|EOS RTC room cannot accept more participants.|
|`RTC_RoomAlreadyExists`|EOS RTC room already exists.|
|`RTC_UserKicked`|The user kicked out from the room.|
|`RTC_UserBanned`|The user is banned.|
|`RTC_RoomWasLeft`|EOS RTC room was left successfully.|
|`RTC_ReconnectionTimegateExpired`|Connection dropped due to long timeout.|
|`RTC_ShutdownInvoked`|EOS RTC room was left due to platform release.|
|`RTC_UserIsInBlocklist`|EOS RTC operation failed because the user is in the local user's block list.|
|`RTC_AllocationFailed`|Failed to allocate resources.|
|`RTC_VoiceModerationModeMismatch`|Failed to join room due to voice moderation mode mismatch.|
|`RTC_EmptyRecord`|EOS RTC record buffer was empty.|
|`RTC_RoomOptionsMismatch`|Failed to join room due to room options mismatch.|
|`ProgressionSnapshot_SnapshotIdUnavailable`|The number of available Snapshot IDs have all been exhausted.|
|`Android_JavaVMNotStored`|EOS Android VM not stored.|
|`Android_ReservedMustReferenceLocalVM`|EOS Android if Reserved is set it must reference stored VM.|
|`Android_ReservedMustBeNull`|EOS Android Reserved must not be provided.|
|`Permission_RequiredPatchAvailable`|Patch required before the user can use the privilege.|
|`Permission_RequiredSystemUpdate`|System update required before the user can use the privilege.|
|`Permission_AgeRestrictionFailure`|Parental control failure usually.|
|`Permission_AccountTypeFailure`|Premium Account Subscription required but not available.|
|`Permission_ChatRestriction`|User restricted from chat.|
|`Permission_UGCRestriction`|User restricted from User Generated Content.|
|`Permission_OnlinePlayRestricted`|Online play is restricted.|
|`DesktopCrossplay_ApplicationNotBootstrapped`|The application was not launched through the Bootstrapper. Desktop crossplay functionality is unavailable.|
|`DesktopCrossplay_ServiceNotInstalled`|The redistributable service is not installed.|
|`DesktopCrossplay_ServiceStartFailed`|The desktop crossplay service failed to start.|
|`DesktopCrossplay_ServiceNotRunning`|The desktop crossplay service is no longer running for an unknown reason.|
|`CustomInvites_InviteFailed`|When sending the custom invite failed.|
|`UserInfo_BestDisplayNameIndeterminate`|The best display name could not be safely determined.|
|`ConsoleInit_OnNetworkRequestedDeprecatedCallbackNotSet`|OnNetworkRequested_DEPRECATED callback not set when initializing platform.|
|`ConsoleInit_CacheStorage_SizeKBNotMultipleOf16`|CacheStorageSizeKB must be a multiple of 16.|
|`ConsoleInit_CacheStorage_SizeKBBelowMinimumSize`|CacheStorageSizeKB is less than the minimum allowed.|
|`ConsoleInit_CacheStorage_SizeKBExceedsMaximumSize`|CacheStorageSizeKB is greater than the maximum allowed (4000 MB).|
|`ConsoleInit_CacheStorage_IndexOutOfRangeRange`|CacheStorageIndex is out of its allowed range.|
|`UnexpectedError`|An unexpected error that we cannot identify has occurred.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatClientMode

**Epic Online Services Enum:** [EOS_EAntiCheatClientMode](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-client-mode)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/uninitialized mode.|
|`ClientServer`|Client-server anti-cheat mode.|
|`PeerToPeer`|Peer-to-peer anti-cheat mode.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatClientViolationType

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientViolationType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-violation-type)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/unset violation type.|
|`IntegrityCatalogNotFound`|The integrity catalog could not be found.|
|`IntegrityCatalogError`|The integrity catalog failed to load/parse.|
|`IntegrityCatalogCertificateRevoked`|The integrity catalog's certificate was revoked.|
|`IntegrityCatalogMissingMainExecutable`|The integrity catalog is missing the main executable entry.|
|`GameFileMismatch`|A protected game file did not match its expected checksum.|
|`RequiredGameFileNotFound`|A required game file was not found.|
|`UnknownGameFileForbidden`|An unknown, forbidden game file was detected.|
|`SystemFileUntrusted`|An untrusted system file was detected.|
|`ForbiddenModuleLoaded`|A forbidden module was loaded into the process.|
|`CorruptedMemory`|Memory corruption was detected.|
|`ForbiddenToolDetected`|A forbidden tool was detected running alongside the client.|
|`InternalAntiCheatViolation`|An internal anti-cheat violation occurred.|
|`CorruptedNetworkMessageFlow`|Corrupted anti-cheat network message flow was detected.|
|`VirtualMachineNotAllowed`|The client is running inside a disallowed virtual machine.|
|`ForbiddenSystemConfiguration`|The system configuration is forbidden.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonClientType

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-type)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`ProtectedClient`|A client protected by anti-cheat.|
|`UnprotectedClient`|A client not protected by anti-cheat.|
|`AIBot`|An AI-controlled bot client.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonClientPlatform

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientPlatform](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-platform)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Unknown`|Unknown platform.|
|`Windows`|Windows.|
|`Mac`|macOS.|
|`Linux`|Linux.|
|`Xbox`|Xbox.|
|`PlayStation`|PlayStation.|
|`Nintendo`|Nintendo.|
|`IOS`|iOS.|
|`Android`|Android.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonClientAction

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientAction](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-action)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/unset action.|
|`RemovePlayer`|Remove the player from the session.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonClientActionReason

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientActionReason](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-action-reason)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/unset reason.|
|`InternalError`|An internal anti-cheat error occurred.|
|`InvalidMessage`|An invalid anti-cheat message was received.|
|`AuthenticationFailed`|Anti-cheat authentication failed.|
|`NullClient`|The client handle was null.|
|`HeartbeatTimeout`|The anti-cheat heartbeat timed out.|
|`ClientViolation`|A client-side violation was detected.|
|`BackendViolation`|A backend-side violation was detected.|
|`TemporaryCooldown`|The client is under a temporary cooldown.|
|`TemporaryBanned`|The client is temporarily banned.|
|`PermanentBanned`|The client is permanently banned.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonClientAuthStatus

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientAuthStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-auth-status)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/unset status.|
|`LocalAuthComplete`|Local anti-cheat authentication completed.|
|`RemoteAuthComplete`|Remote anti-cheat authentication completed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonClientFlags

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientFlags](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-flags)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`None`|No flags set.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonClientInput

**Epic Online Services Enum:** [EOS_EAntiCheatCommonClientInput](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-client-input)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Unknown`|Unknown input method.|
|`MouseKeyboard`|Mouse and keyboard.|
|`Gamepad`|Gamepad.|
|`TouchInput`|Touch input.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonEventType

**Epic Online Services Enum:** [EOS_EAntiCheatCommonEventType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-event-type)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/unset event type.|
|`GameEvent`|A game-level event.|
|`PlayerEvent`|A player-level event.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonEventParamType

**Epic Online Services Enum:** [EOS_EAntiCheatCommonEventParamType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-event-param-type)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid/unset param type.|
|`ClientHandle`|A client handle value.|
|`String`|A string value.|
|`UInt32`|An unsigned 32-bit integer value.|
|`Int32`|A signed 32-bit integer value.|
|`UInt64`|An unsigned 64-bit integer value.|
|`Int64`|A signed 64-bit integer value.|
|`Vector3f`|A 3D float vector value.|
|`Quat`|A quaternion value.|
|`Float`|A float value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonGameRoundCompetitionType

**Epic Online Services Enum:** [EOS_EAntiCheatCommonGameRoundCompetitionType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-game-round-competition-type)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`None`|No competition type set.|
|`Casual`|Casual game round.|
|`Ranked`|Ranked game round.|
|`Competitive`|Competitive game round.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonPlayerMovementState

**Epic Online Services Enum:** [EOS_EAntiCheatCommonPlayerMovementState](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-player-movement-state)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`None`|No movement state.|
|`Crouching`|Crouching.|
|`Prone`|Prone.|
|`Mounted`|Mounted (e.g. on a vehicle/mount).|
|`Swimming`|Swimming.|
|`Falling`|Falling.|
|`Flying`|Flying.|
|`OnLadder`|On a ladder.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonPlayerTakeDamageSource

**Epic Online Services Enum:** [EOS_EAntiCheatCommonPlayerTakeDamageSource](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-player-take-damage-source)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`None`|No damage source.|
|`Player`|Another player.|
|`NonPlayerCharacter`|A non-player character.|
|`World`|The world/environment.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonPlayerTakeDamageType

**Epic Online Services Enum:** [EOS_EAntiCheatCommonPlayerTakeDamageType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-player-take-damage-type)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`None`|No damage type.|
|`PointDamage`|Single point-of-impact damage.|
|`RadialDamage`|Radial/area damage.|
|`DamageOverTime`|Damage applied over time.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAntiCheatCommonPlayerTakeDamageResult

**Epic Online Services Enum:** [EOS_EAntiCheatCommonPlayerTakeDamageResult](https://dev.epicgames.com/docs/api-ref/enums/eos-e-anti-cheat-common-player-take-damage-result)

> [!NOTE]
>
>  Reserved for the EOS Anti-Cheat interface, which this extension does not currently wrap. No
> function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`None`|No result.|
|`DownedDeprecated`|Deprecated - player was downed.|
|`EliminatedDeprecated`|Deprecated - player was eliminated.|
|`NormalToDowned`|Player transitioned from normal to downed.|
|`NormalToEliminated`|Player transitioned from normal to eliminated.|
|`DownedToEliminated`|Player transitioned from downed to eliminated.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAttributeType

**Epic Online Services Enum:** [EOS_EAttributeType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-attribute-type)

The value type of a [Sessions](sessions)/[Lobbies](lobbies) attribute.

These constants are referenced by the following structs:

* [EpicSessionDetailsAttribute](sessions#epicsessiondetailsattribute)
* [EpicLobbyDetailsAttribute](lobbies#epiclobbydetailsattribute)

<br>

|Member|Description|
|----|----|
|`Boolean`|A boolean value.|
|`Int64`|A 64-bit integer value.|
|`Double`|A floating-point value.|
|`String`|A string value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicComparisonOp

**Epic Online Services Enum:** [EOS_EComparisonOp](https://dev.epicgames.com/docs/api-ref/enums/eos-e-comparison-op)

Shared comparison operator used when adding a search parameter to a [Sessions](sessions) or
[Lobbies](lobbies) search - how the search value should be compared against the value stored on the
session/lobby.

These constants are referenced by the following functions:

* [eos_sessions_session_search_set_parameter](sessions#eos_sessions_session_search_set_parameter)
* [eos_sessions_session_search_remove_parameter](sessions#eos_sessions_session_search_remove_parameter)
* [eos_lobby_lobby_search_set_parameter_string](lobbies#eos_lobby_lobby_search_set_parameter_string)
* [eos_lobby_lobby_search_set_parameter_bool](lobbies#eos_lobby_lobby_search_set_parameter_bool)
* [eos_lobby_lobby_search_set_parameter_double](lobbies#eos_lobby_lobby_search_set_parameter_double)

These constants are referenced by the following structs:

* [EpicLobbySearchSetParameterOptions](lobbies#epiclobbysearchsetparameteroptions)
* [EpicLobbySearchRemoveParameterOptions](lobbies#epiclobbysearchremoveparameteroptions)

<br>

|Member|Description|
|----|----|
|`Equal`|Value must equal the one stored on the lobby/session.|
|`NotEqual`|Value must not equal the one stored on the lobby/session.|
|`GreaterThan`|Value must be strictly greater than the one stored on the lobby/session.|
|`GreaterThanOrEqual`|Value must be greater than or equal to the one stored on the lobby/session.|
|`LessThan`|Value must be strictly less than the one stored on the lobby/session.|
|`LessThanOrEqual`|Value must be less than or equal to the one stored on the lobby/session.|
|`Distance`|Prefer values nearest the one specified, i.e. `abs(SearchValue - SessionValue)` closest to 0.|
|`AnyOf`|Value stored on the lobby/session may be any from a specified list.|
|`NotAnyOf`|Value stored on the lobby/session may NOT be any from a specified list.|
|`OneOf`|This one value is part of a collection.|
|`NotOneOf`|This one value is NOT part of a collection.|
|`Contains`|This value is a case-sensitive substring of an attribute stored on the lobby/session.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicIntegratedPlatformManagementFlags

**Epic Online Services Enum:** [EOS_EIntegratedPlatformManagementFlags](https://dev.epicgames.com/docs/api-ref/enums/eos-e-integrated-platform-management-flags)

> [!NOTE]
>
>  Reserved for the EOS Integrated Platform interface, which this extension does not currently
> wrap. No function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Disabled`|Integrated platform management is disabled.|
|`LibraryManagedByApplication`|The application manages the integrated platform library itself.|
|`LibraryManagedBySDK`|The EOS SDK manages the integrated platform library.|
|`DisablePresenceMirroring`|Don't mirror presence to the integrated platform.|
|`DisableSDKManagedSessions`|Don't let the SDK manage integrated platform sessions.|
|`PreferEOSIdentity`|Prefer the EOS identity over the integrated platform's.|
|`PreferIntegratedIdentity`|Prefer the integrated platform's identity over EOS's.|
|`ApplicationManagedIdentityLogin`|The application manages the integrated platform identity login.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicIntegratedPlatformPreLogoutAction

**Epic Online Services Enum:** [EOS_EIntegratedPlatformPreLogoutAction](https://dev.epicgames.com/docs/api-ref/enums/eos-e-integrated-platform-pre-logout-action)

> [!NOTE]
>
>  Reserved for the EOS Integrated Platform interface, which this extension does not currently
> wrap. No function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`ProcessLogoutImmediately`|Process the logout immediately.|
|`DeferLogout`|Defer the logout.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicKWSPermissionStatus

**Epic Online Services Enum:** [EOS_EKWSPermissionStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-kws-permission-status)

> [!NOTE]
>
>  Reserved for the EOS Kids Web Services (KWS) interface, which this extension does not
> currently wrap. No function in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Granted`|Permission granted.|
|`Rejected`|Permission rejected.|
|`Pending`|Permission decision pending.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicModEnumerationType

**Epic Online Services Enum:** [EOS_EModEnumerationType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-mod-enumeration-type)

> [!NOTE]
>
>  Reserved for the EOS Mods interface, which this extension does not currently wrap. No function
> in this extension consumes this type yet.

<br>

|Member|Description|
|----|----|
|`Installed`|Only enumerate installed mods.|
|`AllAvailable`|Enumerate every mod available, installed or not.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicApplicationStatus

**Epic Online Services Enum:** [EOS_EApplicationStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-application-status)

The application's current OS-level foreground/background state, used with
[eos_api_application_status_to_string](general#eos_api_application_status_to_string).

These constants are referenced by the following functions:

* [eos_api_application_status_to_string](general#eos_api_application_status_to_string)

<br>

|Member|Description|
|----|----|
|`BackgroundConstrained`|The application is backgrounded and constrained (e.g. suspended soon).|
|`BackgroundUnconstrained`|The application is backgrounded but not yet constrained.|
|`BackgroundSuspended`|The application is fully suspended in the background.|
|`Foreground`|The application is in the foreground.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicNetworkStatus

**Epic Online Services Enum:** [EOS_ENetworkStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-network-status)

The device's current network connectivity, used with [eos_platform_set_network_status](platform#eos_platform_set_network_status) and
[eos_api_network_status_to_string](general#eos_api_network_status_to_string).

These constants are referenced by the following functions:

* [eos_api_network_status_to_string](general#eos_api_network_status_to_string)
* [eos_platform_set_network_status](platform#eos_platform_set_network_status)

<br>

|Member|Description|
|----|----|
|`Disabled`|Networking is completely disabled.|
|`Offline`|The device has no network connection.|
|`Online`|The device has a network connection.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicDesktopCrossplayStatus

**Epic Online Services Enum:** [EOS_EDesktopCrossplayStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-desktop-crossplay-status)

Reports whether the desktop crossplay bootstrapper/service required for account-portal login on some
desktop platforms is available.

<br>

|Member|Description|
|----|----|
|`Ok`|Desktop crossplay is available and ready.|
|`ApplicationNotBootstrapped`|The application was not launched through the Bootstrapper.|
|`ServiceNotInstalled`|The redistributable crossplay service is not installed.|
|`ServiceStartFailed`|The crossplay service failed to start.|
|`ServiceNotRunning`|The crossplay service is no longer running for an unknown reason.|
|`OverlayDisabled`|The overlay was explicitly disabled.|
|`OverlayNotInstalled`|The overlay is not installed.|
|`OverlayTrustCheckFailed`|The overlay's trust check failed.|
|`OverlayLoadFailed`|The overlay failed to load.|

<br>


---
