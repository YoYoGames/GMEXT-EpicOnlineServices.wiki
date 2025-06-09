<a id="top"></a>

# **Sessions**

**Epic Online Services Interface**: [Sessions Interface](https://dev.epicgames.com/docs/api-ref/interfaces/sessions)

Epic Online Services (EOS) gives players the ability to host, find, and interact with online gaming sessions through the Sessions Interface. A session can be short, like filling a certain number of player slots before starting a game, then disbanding after the game ends, or it could be longer, like keeping track of a game that cycles through matches on multiple maps or levels. The Sessions Interface also manages game-specific data that supports the back-end service searching and matchmaking functionality. For more information on the considerations you should take for matchmaking, see the documentation: [Security Considerations](https://dev.epicgames.com/docs/en-US/game-services/lobbies-and-sessions/security-considerations) section.

> [!NOTE]
>
>  See the [Sessions Introduction](https://dev.epicgames.com/docs/game-services/lobbies-and-sessions/sessions/sessions-intro) for a more detailed guide.

## Session Handles

Sessions in Epic Online Services make use of session handles. Before you can use certain functions you need to obtain a valid handle for that which you're trying to do. The handles themselves are kept by the extension. However, whenever you request a handle, you should still manually release it afterwards, once you are done using it.

The following is an overview of the different session handles and the functions you can use to obtain and release them and the functions that require them.

### OutSessionSearchHandle

* Obtain:
  * [eos_sessions_create_session_search](sessions#eos_sessions_create_session_search)
* Used by:
  * [eos_session_search_copy_search_result_by_index](sessions#eos_session_search_copy_search_result_by_index)
  * [eos_session_search_find](sessions#eos_session_search_find)
  * [eos_session_search_get_search_result_count](sessions#eos_session_search_get_search_result_count)
  * [eos_session_search_remove_parameter](sessions#eos_session_search_remove_parameter)
  * [eos_session_search_set_max_results](sessions#eos_session_search_set_max_results)
  * [eos_session_search_set_parameter](sessions#eos_session_search_set_parameter)
  * [eos_session_search_set_session_id](sessions#eos_session_search_set_session_id)
  * [eos_session_search_set_target_user_id](sessions#eos_session_search_set_target_user_id)
* Release:
  * [eos_session_search_release](sessions#eos_session_search_release)

### SessionDetails

* Obtain:
  * [eos_sessions_copy_session_handle_by_invite_id](sessions#eos_sessions_copy_session_handle_by_invite_id)
  * [eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id)
  * [eos_sessions_copy_session_handle_for_presence](sessions#eos_sessions_copy_session_handle_for_presence)
  * [eos_session_search_copy_search_result_by_index](sessions#eos_session_search_copy_search_result_by_index)
* Used by:
  * [eos_session_details_copy_info](sessions#eos_session_details_copy_info)
  * [eos_session_details_copy_session_attribute_by_index](sessions#eos_session_details_copy_session_attribute_by_index)
  * [eos_session_details_copy_session_attribute_by_key](sessions#eos_session_details_copy_session_attribute_by_key)
  * [eos_session_details_get_session_attribute_count](sessions#eos_session_details_get_session_attribute_count)
  * [eos_sessions_join_session](sessions#eos_sessions_join_session)
* Release:
  * [eos_session_details_release](sessions#eos_session_details_release)

### SessionModification

* Obtain:
  * [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification)
  * [eos_sessions_update_session_modification](sessions#eos_sessions_update_session_modification)
* Used by:
  * [eos_session_modification_add_attribute](sessions#eos_session_modification_add_attribute)
  * [eos_session_modification_remove_attribute](sessions#eos_session_modification_remove_attribute)
  * [eos_session_modification_set_allowed_platform_ids](sessions#eos_session_modification_set_allowed_platform_ids)
  * [eos_session_modification_set_bucket_id](sessions#eos_session_modification_set_bucket_id)
  * [eos_session_modification_set_host_address](sessions#eos_session_modification_set_host_address)
  * [eos_session_modification_set_invites_allowed](sessions#eos_session_modification_set_invites_allowed)
  * [eos_session_modification_set_join_in_progress_allowed](sessions#eos_session_modification_set_join_in_progress_allowed)
  * [eos_session_modification_set_max_players](sessions#eos_session_modification_set_max_players)
  * [eos_session_modification_set_permission_level](sessions#eos_session_modification_set_permission_level)
  * [eos_sessions_update_session](sessions#eos_sessions_update_session)
* Release:
  * [eos_session_modification_release](sessions#eos_session_modification_release)

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [eos_active_session_copy_info](sessions#eos_active_session_copy_info)
* [eos_active_session_get_registered_player_by_index](sessions#eos_active_session_get_registered_player_by_index)
* [eos_active_session_get_registered_player_count](sessions#eos_active_session_get_registered_player_count)
* [eos_session_details_copy_info](sessions#eos_session_details_copy_info)
* [eos_session_details_copy_session_attribute_by_index](sessions#eos_session_details_copy_session_attribute_by_index)
* [eos_session_details_copy_session_attribute_by_key](sessions#eos_session_details_copy_session_attribute_by_key)
* [eos_session_details_get_session_attribute_count](sessions#eos_session_details_get_session_attribute_count)
* [eos_session_details_release](sessions#eos_session_details_release)
* [eos_session_modification_add_attribute](sessions#eos_session_modification_add_attribute)
* [eos_session_modification_release](sessions#eos_session_modification_release)
* [eos_session_modification_remove_attribute](sessions#eos_session_modification_remove_attribute)
* [eos_session_modification_set_allowed_platform_ids](sessions#eos_session_modification_set_allowed_platform_ids)
* [eos_session_modification_set_bucket_id](sessions#eos_session_modification_set_bucket_id)
* [eos_session_modification_set_host_address](sessions#eos_session_modification_set_host_address)
* [eos_session_modification_set_invites_allowed](sessions#eos_session_modification_set_invites_allowed)
* [eos_session_modification_set_join_in_progress_allowed](sessions#eos_session_modification_set_join_in_progress_allowed)
* [eos_session_modification_set_max_players](sessions#eos_session_modification_set_max_players)
* [eos_session_modification_set_permission_level](sessions#eos_session_modification_set_permission_level)
* [eos_session_search_copy_search_result_by_index](sessions#eos_session_search_copy_search_result_by_index)
* [eos_session_search_find](sessions#eos_session_search_find)
* [eos_session_search_get_search_result_count](sessions#eos_session_search_get_search_result_count)
* [eos_session_search_release](sessions#eos_session_search_release)
* [eos_session_search_remove_parameter](sessions#eos_session_search_remove_parameter)
* [eos_session_search_set_max_results](sessions#eos_session_search_set_max_results)
* [eos_session_search_set_parameter](sessions#eos_session_search_set_parameter)
* [eos_session_search_set_session_id](sessions#eos_session_search_set_session_id)
* [eos_session_search_set_target_user_id](sessions#eos_session_search_set_target_user_id)
* [eos_sessions_add_notify_join_session_accepted](sessions#eos_sessions_add_notify_join_session_accepted)
* [eos_sessions_add_notify_leave_session_requested](sessions#eos_sessions_add_notify_leave_session_requested)
* [eos_sessions_add_notify_send_session_native_invite_requested](sessions#eos_sessions_add_notify_send_session_native_invite_requested)
* [eos_sessions_add_notify_session_invite_accepted](sessions#eos_sessions_add_notify_session_invite_accepted)
* [eos_sessions_add_notify_session_invite_rejected](sessions#eos_sessions_add_notify_session_invite_rejected)
* [eos_sessions_copy_session_handle_by_invite_id](sessions#eos_sessions_copy_session_handle_by_invite_id)
* [eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id)
* [eos_sessions_copy_session_handle_for_presence](sessions#eos_sessions_copy_session_handle_for_presence)
* [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification)
* [eos_sessions_create_session_search](sessions#eos_sessions_create_session_search)
* [eos_sessions_destroy_session](sessions#eos_sessions_destroy_session)
* [eos_sessions_dump_session_state](sessions#eos_sessions_dump_session_state)
* [eos_sessions_end_session](sessions#eos_sessions_end_session)
* [eos_sessions_get_invite_count](sessions#eos_sessions_get_invite_count)
* [eos_sessions_get_invite_id_by_index](sessions#eos_sessions_get_invite_id_by_index)
* [eos_sessions_is_user_in_session](sessions#eos_sessions_is_user_in_session)
* [eos_sessions_join_session](sessions#eos_sessions_join_session)
* [eos_sessions_query_invites](sessions#eos_sessions_query_invites)
* [eos_sessions_register_players](sessions#eos_sessions_register_players)
* [eos_sessions_reject_invite](sessions#eos_sessions_reject_invite)
* [eos_sessions_remove_notify_join_session_accepted](sessions#eos_sessions_remove_notify_join_session_accepted)
* [eos_sessions_remove_notify_leave_session_requested](sessions#eos_sessions_remove_notify_leave_session_requested)
* [eos_sessions_remove_notify_send_session_native_invite_requested](sessions#eos_sessions_remove_notify_send_session_native_invite_requested)
* [eos_sessions_remove_notify_session_invite_accepted](sessions#eos_sessions_remove_notify_session_invite_accepted)
* [eos_sessions_remove_notify_session_invite_received](sessions#eos_sessions_remove_notify_session_invite_received)
* [eos_sessions_remove_notify_session_invite_rejected](sessions#eos_sessions_remove_notify_session_invite_rejected)
* [eos_sessions_send_invite](sessions#eos_sessions_send_invite)
* [eos_sessions_start_session](sessions#eos_sessions_start_session)
* [eos_sessions_unregister_players](sessions#eos_sessions_unregister_players)
* [eos_sessions_update_session](sessions#eos_sessions_update_session)
* [eos_sessions_update_session_modification](sessions#eos_sessions_update_session_modification)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [ActiveSessionInfo](sessions#activesessioninfo)
* [SessionAttribute](sessions#sessionattribute)
* [SessionDetails_Info](sessions#sessiondetails_info)
* [SessionDetails_Settings](sessions#sessiondetails_settings)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [EOS_ATTRIBUTE_TYPE](sessions#eos_attribute_type)
* [EOS_ONLINE_SESSION_PERMISSION_LEVEL](sessions#eos_online_session_permission_level)
* [EOS_ONLINE_SESSION_STATE](sessions#eos_online_session_state)
* [EOS_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE](sessions#eos_session_attribute_advertisement_type)
* [EOS_SESSIONS_MAX_SEARCH_RESULTS](sessions#eos_sessions_max_search_results)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_active_session_copy_info

**Epic Online Services Function:** [EOS_ActiveSession_CopyInfo](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-active-session-copy-info)

This function is used to immediately retrieve a copy of active session information. The returned struct will be empty if the result is not `EOS_RESULT.SUCCESS`.

<br>

**Syntax:**

> ```gml
> eos_active_session_copy_info(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session|

<br>

 <br>

<br>

**Returns:**

> [ActiveSessionInfo](sessions#activesessioninfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_active_session_get_registered_player_by_index

**Epic Online Services Function:** [EOS_ActiveSession_GetRegisteredPlayerByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-active-session-get-registered-player-by-index)

This function is used to immediately retrieve individual players registered with the active session.

<br>

**Syntax:**

> ```gml
> eos_active_session_get_registered_player_by_index(session_name, player_index)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session|
|player_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the registered player to retrieve|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_active_session_get_registered_player_count

**Epic Online Services Function:** [EOS_ActiveSession_GetRegisteredPlayerCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-active-session-get-registered-player-count)

This function gets the number of registered players associated with this active session. It returns the number of registered players in the active session or 0 if there is an error.

<br>

**Syntax:**

> ```gml
> eos_active_session_get_registered_player_count(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_details_copy_info

**Epic Online Services Function:** [EOS_SessionDetails_CopyInfo](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-details-copy-info)

This function is used to immediately retrieve a copy of session information from a given source such as a active session or a search result.

<br>

**Syntax:**

> ```gml
> eos_session_details_copy_info()
> ```

<br>

 <br>

<br>

**Returns:**

> [SessionDetails_Info](sessions#sessiondetails_info)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_details_copy_session_attribute_by_index

**Epic Online Services Function:** [EOS_SessionDetails_CopySessionAttributeByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-details-copy-session-attribute-by-index)

This function is used to immediately retrieve a copy of session attribution from a given source such as a active session or a search result.

<br>

**Syntax:**

> ```gml
> eos_session_details_copy_session_attribute_by_index(attr_index)
> ```

|Argument|Type|Description|
|----|----|----|
|attr_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the attribute to retrieve|

<br>

 <br>

<br>

**Returns:**

> [SessionAttribute](sessions#sessionattribute)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_details_copy_session_attribute_by_key

**Epic Online Services Function:** [EOS_SessionDetails_CopySessionAttributeByKey](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-details-copy-session-attribute-by-key)

This function is used to immediately retrieve a copy of session attribution from a given source such as a active session or a search result.

<br>

**Syntax:**

> ```gml
> eos_session_details_copy_session_attribute_by_key(attr_key)
> ```

|Argument|Type|Description|
|----|----|----|
|attr_key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the key to get the session attribution for|

<br>

 <br>

<br>

**Returns:**

> [SessionAttribute](sessions#sessionattribute)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_details_get_session_attribute_count

**Epic Online Services Function:** [EOS_SessionDetails_GetSessionAttributeCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-details-get-session-attribute-count)

This function gets the number of attributes associated with this session. It returns the number of attributes on the session or 0 if there is an error.

<br>

**Syntax:**

> ```gml
> eos_session_details_get_session_attribute_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_details_release

**Epic Online Services Function:** [EOS_SessionDetails_Release](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-details-release)

This function releases the memory associated with a single session. This must be called on data retrieved from [eos_session_search_copy_search_result_by_index](sessions#eos_session_search_copy_search_result_by_index).

<br>

**Syntax:**

> ```gml
> eos_session_details_release()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_add_attribute

**Epic Online Services Function:** [EOS_SessionModification_AddAttribute](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-add-attribute)

This function associates an attribute with this session. An attribute is something that may or may not be advertised with the session. If advertised, it can be queried for in a search, otherwise the data remains local to the client.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the attribution is missing information or otherwise invalid
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_modification_add_attribute(type, attribute)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[EOS_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE](sessions#eos_session_attribute_advertisement_type)|Whether this attribute is advertised with the backend or simply stored locally|
|attribute|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|A struct with two variables `key` and `value`, representing the key/value pair that describes the attribute to add to the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_release

**Epic Online Services Function:** [EOS_SessionModification_Release](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-release)

This function releases the memory associated with session modification. This must be called on data retrieved from [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification) or [eos_sessions_update_session_modification](sessions#eos_sessions_update_session_modification).

<br>

**Syntax:**

> ```gml
> eos_session_modification_release()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_remove_attribute

**Epic Online Services Function:** [EOS_SessionModification_RemoveAttribute](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-remove-attribute)

This function removes an attribute from this session.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if removing this parameter was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the key is empty
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_modification_remove_attribute(key)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session attribute to remove from the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_set_allowed_platform_ids

**Epic Online Services Function:** [EOS_SessionModification_SetAllowedPlatformIds](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-set-allowed-platform-ids)

This function sets the Allowed Platform IDs for the session.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect
* `EOS_RESULT.INVALID_PARAMETERS` if the attribution is missing information or otherwise invalid

<br>

**Syntax:**

> ```gml
> eos_session_modification_set_allowed_platform_ids(array_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|array_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EOS_ONLINE_PLATFORM_TYPE](lobbies#eos_online_platform_type)|An array of platform IDs indicating the player platforms allowed to register with the session. The session will be unrestricted if you pass `undefined`.|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_set_bucket_id

**Epic Online Services Function:** [EOS_SessionModification_SetBucketId](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-set-bucket-id)

This function sets the bucket ID associated with this session. Values such as region, game mode, etc., can be combined here depending on game need. Setting this is strongly recommended to improve search performance.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the bucket ID is invalid
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_modification_set_bucket_id(bucket_id)
> ```

|Argument|Type|Description|
|----|----|----|
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new bucket ID associated with the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_set_host_address

**Epic Online Services Function:** [EOS_SessionModification_SetHostAddress](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-set-host-address)

This function sets the host address associated with this session. Setting this is optional, if the value is not set, the SDK will fill the value in from the service. It is useful to set if other addressing mechanisms are desired or if LAN addresses are preferred during development.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the host ID is an empty string
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

> [!NOTE]
>
>  No validation of this value occurs to allow for flexibility in addressing methods.

<br>

**Syntax:**

> ```gml
> eos_session_modification_set_host_address(host_address)
> ```

|Argument|Type|Description|
|----|----|----|
|host_address|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A string representing the host address for the session, its meaning is up to the application|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_set_invites_allowed

**Epic Online Services Function:** [EOS_SessionModification_SetInvitesAllowed](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-set-invites-allowed)

This function allows enabling or disabling invites for this session. The session will also need to have `presence_enabled` true.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_modification_set_invites_allowed(invites_allowed)
> ```

|Argument|Type|Description|
|----|----|----|
|invites_allowed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true` then invites can currently be sent for the associated session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_set_join_in_progress_allowed

**Epic Online Services Function:** [EOS_SessionModification_SetJoinInProgressAllowed](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-set-join-in-progress-allowed)

This function sets whether or not join in progress is allowed. Once a session is started, it will no longer be visible to search queries unless this flag is set or the session returns to the pending or ended state.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_modification_set_join_in_progress_allowed(allow_join_in_progress)
> ```

|Argument|Type|Description|
|----|----|----|
|allow_join_in_progress|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the session allows join in progress|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_set_max_players

**Epic Online Services Function:** [EOS_SessionModification_SetMaxPlayers](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-set-max-players)

This function sets the maximum number of players allowed in this session. When updating the session, it is not possible to reduce this number below the current number of existing players.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_modification_set_max_players(max_players)
> ```

|Argument|Type|Description|
|----|----|----|
|max_players|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The max number of players to allow in the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_modification_set_permission_level

**Epic Online Services Function:** [EOS_SessionModification_SetPermissionLevel](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-modification-set-permission-level)

This function sets the session permissions associated with this session. The permissions range from "public" to "invite only" and are described by [EOS_ONLINE_SESSION_PERMISSION_LEVEL](sessions#eos_online_session_permission_level).

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this parameter was successful
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_modification_set_permission_level(permission_level)
> ```

|Argument|Type|Description|
|----|----|----|
|permission_level|[EOS_ONLINE_SESSION_PERMISSION_LEVEL](sessions#eos_online_session_permission_level)|The permission level to set on the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_join_session_accepted

**Epic Online Services Function:** [EOS_Sessions_AddNotifyJoinSessionAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-join-session-accepted)

This function registers to receive notifications when a user accepts a session join game via the social overlay.

> [!NOTE]
>
>  If the returned notification ID is valid, you must call [eos_sessions_remove_notify_join_session_accepted](sessions#eos_sessions_remove_notify_join_session_accepted) when you no longer wish to have the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_join_session_accepted()
> ```

<br>

 <br>

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_add_notify_join_session_accepted"`|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who initialized the game|
|ui_event_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UI Event associated with this Join Game event. This should be used with [eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id) to get a handle to be used when calling [eos_sessions_join_session](sessions#eos_sessions_join_session).|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_leave_session_requested

**Epic Online Services Function:** [EOS_Sessions_AddNotifyLeaveSessionRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-leave-session-requested)

This function registers to receive notifications about leave session requests performed by local user via the overlay. When user requests to leave the session in the social overlay, the SDK does not automatically leave the session, it is up to the game to perform any necessary cleanup and call the [eos_sessions_destroy_session](sessions#eos_sessions_destroy_session) method using the `session_name` sent in the notification function.

> [!NOTE]
>
>  If the returned notification ID is valid, you must call [eos_sessions_remove_notify_join_session_accepted](sessions#eos_sessions_remove_notify_join_session_accepted) when you no longer wish to have the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_leave_session_requested()
> ```

<br>

 <br>

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_add_notify_leave_session_requested"`|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who received the leave session notification.|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session associated with the leave session request.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_send_session_native_invite_requested

**Epic Online Services Function:** [EOS_Sessions_AddNotifySendSessionNativeInviteRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-send-session-native-invite-requested)

This function registers to receive notifications about a session "INVITE" performed by a local user via the overlay. This is only needed when a configured integrated platform has EOS_IPMF_DisableSDKManagedSessions set. The EOS SDK will then use the state of EOS_IPMF_PreferEOSIdentity and EOS_IPMF_PreferIntegratedIdentity to determine when the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) is triggered.

> [!NOTE]
>
>  If the returned notification ID is valid, you must call [eos_sessions_remove_notify_join_session_accepted](sessions#eos_sessions_remove_notify_join_session_accepted) when you no longer wish to have the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_send_session_native_invite_requested()
> ```

<br>

 <br>

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_add_notify_send_session_native_invite_requested"`|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is inviting|
|target_native_account_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Native Platform Account Type. If only a single integrated platform is configured then this will always reference that platform.|
|target_user_native_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Native Platform Account ID of the target user being invited|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session ID that the user is being invited to|
|ui_event_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Identifies this event which will need to be acknowledged with [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id).|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_session_invite_accepted

**Epic Online Services Function:** [EOS_Sessions_AddNotifySessionInviteAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-session-invite-accepted)

This function registers to receive notifications when a user accepts a session invite via the social overlay.

> [!NOTE]
>
>  If the returned notification ID is valid, you must call [eos_sessions_remove_notify_join_session_accepted](sessions#eos_sessions_remove_notify_join_session_accepted) when you no longer wish to have the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_session_invite_accepted()
> ```

<br>

 <br>

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_add_notify_session_invite_accepted"`|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who accepted the invitation|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite ID that was accepted|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session ID that should be used for joining|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who sent the invitation|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_session_invite_rejected

**Epic Online Services Function:** [EOS_Sessions_AddNotifySessionInviteRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-session-invite-rejected)

This function registers to receive notifications when a user rejects a session invite.

> [!NOTE]
>
>  If the returned notification ID is valid, you must call [eos_sessions_remove_notify_join_session_accepted](sessions#eos_sessions_remove_notify_join_session_accepted) when you no longer wish to have the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_session_invite_rejected()
> ```

<br>

 <br>

<br>

**Returns:**

> [Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_add_notify_session_invite_rejected"`|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite ID|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who sent the invitation|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Session ID|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who rejected the invitation|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_copy_session_handle_by_invite_id

**Epic Online Services Function:** [EOS_Sessions_CopySessionHandleByInviteId](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-copy-session-handle-by-invite-id)

This function is used to immediately retrieve a handle to the session information from after notification of an invite. If the call returns an `EOS_RESULT.SUCCESS` result, a handle has been created and you need to manually free it afterwards by calling [eos_session_details_release](sessions#eos_session_details_release) to release the memory associated with it.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if the information is available
* `EOS_RESULT.INVALID_PARAMETERS` if you pass an invalid invite ID
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect
* `EOS_RESULT.NOT_FOUND` if the invite ID cannot be found

<br>

**Syntax:**

> ```gml
> eos_sessions_copy_session_handle_by_invite_id(invite_id)
> ```

|Argument|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite ID for which to retrieve a session handle|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_copy_session_handle_by_ui_event_id

**Epic Online Services Function:** [EOS_Sessions_CopySessionHandleByUiEventId](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-copy-session-handle-by-ui-event-id)

This function is used to immediately retrieve a handle to the session information from after notification of a join game event. If the call returns an `EOS_RESULT.SUCCESS` result, a handle has been created and you need to manually free it afterwards by calling [eos_session_details_release](sessions#eos_session_details_release) to release the memory associated with it.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if the information is available
* `EOS_RESULT.INVALID_PARAMETERS` if you pass an invalid invite ID
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect
* `EOS_RESULT.NOT_FOUND` if the invite ID cannot be found

<br>

**Syntax:**

> ```gml
> eos_sessions_copy_session_handle_by_ui_event_id(ui_event_id)
> ```

|Argument|Type|Description|
|----|----|----|
|ui_event_id|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UI Event associated with the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_copy_session_handle_for_presence

**Epic Online Services Function:** [EOS_Sessions_CopySessionHandleForPresence](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-copy-session-handle-for-presence)

This function is used to immediately retrieve a handle to the session information which was marked with `presence_enabled` on create or join. If the call returns an `EOS_RESULT.SUCCESS` result, a handle has been created and you need to manually free it afterwards by calling [eos_session_details_release](sessions#eos_session_details_release) to release the memory associated with it.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if the information is available
* `EOS_RESULT.INVALID_PARAMETERS` if you pass an invalid invite ID
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect
* `EOS_RESULT.NOT_FOUND` if there is no session with `presence_enabled`

<br>

**Syntax:**

> ```gml
> eos_sessions_copy_session_handle_for_presence(local)
> ```

|Argument|Type|Description|
|----|----|----|
|local|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user associated with the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_create_session_modification

**Epic Online Services Function:** [EOS_Sessions_CreateSessionModification](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-create-session-modification)

This function creates a session modification handle. The session modification handle is used to build a new session and can be applied with [eos_sessions_update_session](sessions#eos_sessions_update_session). The handle must be released by calling [eos_session_modification_release](sessions#eos_session_modification_release) once it is no longer needed.

The function returns `EOS_RESULT.SUCCESS` if we successfully created the session modification handle, or an error result if the input data was invalid.

<br>

**Syntax:**

> ```gml
> eos_sessions_create_session_modification(allowed_platform_ids, presence_enabled, sanctions_enabled, bucket_id, local_user_id, max_players, session_id, session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|allowed_platform_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EOS_ONLINE_PLATFORM_TYPE](lobbies#eos_online_platform_type)|An array of platform IDs indicating the player platforms allowed to register with the session. The session will be unrestricted if you pass `undefined`.|
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Determines whether or not this session should be the one associated with the local user's presence information. If `true`, this session will be associated with presence. Only one session at a time can have this flag set to `true`. This affects the ability of the Social Overlay to show game related actions to take in the user's social graph. * using the `presence_enabled` flags within the Sessions interface * using the `presence_enabled` flags within the Lobby interface * using [eos_presence_modification_set_join_info](presence#eos_presence_modification_set_join_info).|
|sanctions_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, sanctioned players can neither join nor register with this session and, in the case of join, will return [EOS_RESULT](general#eos_result) code `EOS_RESULT.SESSIONS_PLAYER_SANCTIONED`.|
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The bucket ID associated with the session|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user associated with the session|
|max_players|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of players allowed in the session|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An optional session ID - set to a globally unique value to override the backend assignment. If not specified, the backend service will assign one to the session. Do not mix and match. This value can be of size [EOS_SESSIONMODIFICATION_MIN_SESSIONIDOVERRIDE_LENGTH, EOS_SESSIONMODIFICATION_MAX_SESSIONIDOVERRIDE_LENGTH]|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session to create|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_create_session_search

**Epic Online Services Function:** [EOS_Sessions_CreateSessionSearch](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-create-session-search)

This function creates a session search handle. This handle may be modified to include various search parameters. Searching is possible in three methods, all mutually exclusive:

* set the session ID to find a specific session
* set the target user ID to find a specific user
* set session parameters to find an array of sessions that match the search criteria

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if the search creation completes successfully
* `EOS_RESULT.INVALID_PARAMETERS` if any of the options are incorrect

<br>

**Syntax:**

> ```gml
> eos_sessions_create_session_search()
> ```

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_destroy_session

**Epic Online Services Function:** [EOS_Sessions_DestroySession](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-destroy-session)

This function destroys a session given a session name.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_destroy_session(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session to destroy|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_destroy_session"`|
|status|[EOS_RESULT](general#eos_result)|The result of the function call|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned in the original call to the function|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_dump_session_state

**Epic Online Services Function:** [EOS_Sessions_DumpSessionState](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-dump-session-state)

This function dumps the contents of active sessions that exist locally to the log output, purely for debug purposes.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if the output operation completes successfully
* `EOS_RESULT.NOT_FOUND` if the session specified does not exist
* `EOS_RESULT.INVALID_PARAMETERS` if any of the options are incorrect

<br>

**Syntax:**

> ```gml
> eos_sessions_dump_session_state(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_end_session

**Epic Online Services Function:** [EOS_Sessions_EndSession](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-end-session)

This function marks a session as ended, making it available to find if "join in progress" was disabled. The session may be started again if desired.

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_end_session(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session to set as no longer in progress|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_end_session"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned in the original call to the function|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_get_invite_count

**Epic Online Services Function:** [EOS_Sessions_GetInviteCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-get-invite-count)

This function gets the number of known invites for a given user. It returns the number of known invites for a given user or 0 if there is an error.

<br>

**Syntax:**

> ```gml
> eos_sessions_get_invite_count(local)
> ```

|Argument|Type|Description|
|----|----|----|
|local|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who has one or more invitations in the cache|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_get_invite_id_by_index

**Epic Online Services Function:** [EOS_Sessions_GetInviteIdByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-get-invite-id-by-index)

This function retrieves an invite ID from a list of active invites for a given user.

<br>

**Syntax:**

> ```gml
> eos_sessions_get_invite_id_by_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who has an invitation in the cache|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the invite ID to retrieve|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_is_user_in_session

**Epic Online Services Function:** [EOS_Sessions_IsUserInSession](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-is-user-in-session)

This function returns whether or not a given user can be found in a specified session.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if the user is found in the specified session
* `EOS_RESULT.NOT_FOUND` if the user is not found in the specified session
* `EOS_RESULT.INVALID_PARAMETERS` if you pass an invalid invite ID
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect
* `EOS_RESULT.INVALID_PRODUCT_USER_ID` if an invalid target user is specified
* `EOS_RESULT.SESSIONS_INVALID_SESSION` if the session specified is invalid

<br>

**Syntax:**

> ```gml
> eos_sessions_is_user_in_session(session_name, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The active session name to search within|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product User ID to search for in the session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_join_session

**Epic Online Services Function:** [EOS_Sessions_JoinSession](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-join-session)

This function joins a session, creating a local session under a given session name. The backend will validate various conditions to make sure it is possible to join the session.

The function returns the async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_join_session(presence_enabled, local_user_id, session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Determines whether or not this session should be the one associated with the local user's presence information. If true, this session will be associated with presence. Only one session at a time can have this flag true. This affects the ability of the Social Overlay to show game related actions to take in the user's social graph. * using the `presence_enabled` flags within the Sessions interface * using the `presence_enabled` flags within the Lobby interface * using [eos_presence_modification_set_join_info](presence#eos_presence_modification_set_join_info)|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is joining the session|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the session to create after joining session|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_join_session"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_query_invites

**Epic Online Services Function:** [EOS_Sessions_QueryInvites](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-query-invites)

This function retrieves all existing invites for a single user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_query_invites(target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to query for invitations|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_query_invites"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User of the local user who made the request|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_register_players

**Epic Online Services Function:** [EOS_Sessions_RegisterPlayers](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-register-players)

This function registers a group of players with the session, allowing them to invite others or otherwise indicate they are part of the session for determining a full session.

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_register_players(session_name, array_product_user_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session for which to register players|
|array_product_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|Array of players to register with the session|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_register_players"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|
|registered_players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The players that were successfully registered|
|sanctioned_players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The players that failed to register because they are sanctioned|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_reject_invite

**Epic Online Services Function:** [EOS_Sessions_RejectInvite](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-reject-invite)

This function rejects an invite from another player.

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_reject_invite(local_user_id, invite_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user rejecting the invitation|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite ID to reject|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_reject_invite"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_join_session_accepted

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifyJoinSessionAccepted](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-remove-notify-join-session-accepted)

This function unregisters from receiving notifications when a user accepts a session join game via the social overlay.

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_join_session_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle representing the registered callback|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_leave_session_requested

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifyLeaveSessionRequested](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-remove-notify-leave-session-requested)

This function unregisters from receiving notifications when a user performs a leave lobby action via the overlay.

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_leave_session_requested(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle representing the registered callback|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_send_session_native_invite_requested

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySendSessionNativeInviteRequested](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-remove-notify-send-session-native-invite-requested)

This function unregisters from receiving notifications when a user requests a send invite via the overlay.

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_send_session_native_invite_requested(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle representing the registered callback|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_session_invite_accepted

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySessionInviteAccepted](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-remove-notify-session-invite-accepted)

This function unregisters from receiving notifications when a user accepts a session invite via the social overlay.

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_session_invite_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle representing the registered callback|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_session_invite_received

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySessionInviteReceived](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-remove-notify-session-invite-received)

This function unregisters from receiving session invites.

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_session_invite_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle representing the registered callback|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_session_invite_rejected

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySessionInviteReceived](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-remove-notify-session-invite-rejected)

This function unregisters from receiving notifications when a user rejects a session invite via the social overlay.

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_session_invite_rejected(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle representing the registered callback|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_send_invite

**Epic Online Services Function:** [EOS_Sessions_SendInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-send-invite)

This function sends an invite to another player. User must have created the session or be registered in the session or else the call will fail.

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_send_invite(local_user_id, session_name, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user sending the invitation|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session associated with the invite|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User of the remote user receiving the invitation|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_send_invite"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_start_session

**Epic Online Services Function:** [EOS_Sessions_StartSession](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-start-session)

This function marks a session as started, making it unable to find if session properties indicate "join in progress" is not available.

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_start_session(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session to set in progress|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_start_session"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_unregister_players

**Epic Online Services Function:** [EOS_Sessions_UnregisterPlayers](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-unregister-players)

This function unregisters a group of players with the session, freeing up space for others to join.

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_unregister_players(session_name, array_product_user_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session for which to unregister players|
|array_product_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|An array of players to unregister from the session|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_unregister_players"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|
|unregistered_players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The players that successfully unregistered|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_update_session

**Epic Online Services Function:** [EOS_Sessions_UpdateSession](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-update-session)

This function updates a session given a session modification handle created by [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification) or [eos_sessions_update_session_modification](sessions#eos_sessions_update_session_modification).

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_update_session()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_sessions_update_session"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the session that was created/modified|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the session that was created/modified|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_update_session_modification

**Epic Online Services Function:** [EOS_Sessions_UpdateSessionModification](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-sessions-update-session-modification)

This function creates a session modification handle. The session modification handle is used to modify an existing session and can be applied with [eos_sessions_update_session](sessions#eos_sessions_update_session). The handle must be released by calling [eos_session_modification_release](sessions#eos_session_modification_release) once it is no longer needed.

The function returns `EOS_RESULT.SUCCESS` if the session modification handle could be successfully created, or an error result if the input data was invalid.

<br>

**Syntax:**

> ```gml
> eos_sessions_update_session_modification(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session to update|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_copy_search_result_by_index

**Epic Online Services Function:** [EOS_SessionSearch_CopySearchResultByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-copy-search-result-by-index)

This function is used to immediately retrieve a handle to the session information from a given search result. If the call returns an `EOS_RESULT.SUCCESS` result, a handle has been created and you need to manually free it afterwards by calling [eos_session_details_release](sessions#eos_session_details_release) to release the memory associated with it.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if the information is available
* `EOS_RESULT.INVALID_PARAMETERS` if you pass an invalid index
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_search_copy_search_result_by_index(session_index)
> ```

|Argument|Type|Description|
|----|----|----|
|session_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the session to retrieve within the completed search query|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_find

**Epic Online Services Function:** [EOS_SessionSearch_Find](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-find)

This function finds sessions matching the search criteria set up via this session search handle. When the operation completes, this handle will have the search results that can be parsed.

The function returns an async identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_session_search_find(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is searching|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string `"eos_session_search_find"`|
|status|[EOS_RESULT](general#eos_result)|The result code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors.|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The identifier returned by the original call to the function|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_get_search_result_count

**Epic Online Services Function:** [EOS_SessionSearch_GetSearchResultCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-get-search-result-count)

This function gets the number of search results found by the search parameters in this search. It returns the number of search results found by the query or 0 if the search is not complete.

<br>

**Syntax:**

> ```gml
> eos_session_search_get_search_result_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_release

**Epic Online Services Function:** [EOS_SessionSearch_Release](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-release)

This function releases the memory associated with a session search. This must be called on data retrieved from [eos_sessions_create_session_search](sessions#eos_sessions_create_session_search).

<br>

**Syntax:**

> ```gml
> eos_session_search_release()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_remove_parameter

**Epic Online Services Function:** [EOS_SessionSearch_RemoveParameter](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-remove-parameter)

This function removes a parameter from the array of search criteria.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if removing this search parameter was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the search key is invalid
* `EOS_RESULT.NOT_FOUND` if the parameter was not a part of the search criteria
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_search_remove_parameter(key, comparison_op)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The search parameter key to remove from the search|
|comparison_op|[EOS_COMPARISON_OP](general#eos_comparison_op)|The search comparison operation associated with the key to remove|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_set_max_results

**Epic Online Services Function:** [EOS_SessionSearch_SetMaxResults](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-set-max-results)

This function sets the maximum number of search results to return in the query, can't be more than [EOS_SESSIONS_MAX_SEARCH_RESULTS](sessions#eos_sessions_max_search_results).

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting the max results was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the number of results requested is invalid
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_search_set_max_results(max_search_results)
> ```

|Argument|Type|Description|
|----|----|----|
|max_search_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of search results returned with this query, may not exceed [EOS_SESSIONS_MAX_SEARCH_RESULTS](sessions#eos_sessions_max_search_results)|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_set_parameter

**Epic Online Services Function:** [EOS_SessionSearch_SetParameter](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-set-parameter)

This function adds a parameter to an array of search criteria combined via an implicit AND operator. Setting SessionId or TargetUserId will result in [eos_session_search_find](sessions#eos_session_search_find) failing.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this search parameter was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the search criteria is invalid
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_search_set_parameter(comparison_op, attribute)
> ```

|Argument|Type|Description|
|----|----|----|
|comparison_op|[EOS_COMPARISON_OP](general#eos_comparison_op)|The type of comparison to make against the search parameter|
|attribute|[Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|A struct with two variables `key` and `value`, representing the key/value pair that describes the search parameter|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_set_session_id

**Epic Online Services Function:** [EOS_SessionSearch_SetSessionId](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-set-session-id)

This function sets a session ID to find and will return at most one search result. Setting TargetUserId or SearchParameters will result in [eos_session_search_find](sessions#eos_session_search_find) failing.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this session ID was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the session ID is invalid
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_search_set_session_id(session_id)
> ```

|Argument|Type|Description|
|----|----|----|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Search sessions for a specific session ID, returning at most one session|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_session_search_set_target_user_id

**Epic Online Services Function:** [EOS_SessionSearch_SetTargetUserId](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-session-search-set-target-user-id)

This function sets a target user ID to find and will return at most one search result. Setting SessionId or SearchParameters will result in [eos_session_search_find](sessions#eos_session_search_find) failing.

> [!NOTE]
>
>  A search result will only be found if this user is in a public session.

The function returns one of the following:

* `EOS_RESULT.SUCCESS` if setting this target user ID was successful
* `EOS_RESULT.INVALID_PARAMETERS` if the target user ID is invalid
* `EOS_RESULT.INCOMPATIBLE_VERSION` if the API version passed in is incorrect

<br>

**Syntax:**

> ```gml
> eos_session_search_set_target_user_id(target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to find; return any sessions where the user matching this ID is currently registered|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_ATTRIBUTE_TYPE

This enumeration holds the supported types of data that can be stored inside an attribute (used by sessions/lobbies/etc.).

<br>

|Member|Description|
|----|----|
|`BOOLEAN`|A boolean value (`true`/`false`)|
|`INT64`|A 64 bit integer|
|`DOUBLE`|A double precision floating point value|
|`STRING`|A UTF-8 string|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_ONLINE_SESSION_STATE

**Epic Online Services Enum:** [EOS_EOnlineSessionState](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-online-session-state)

This enum contains all possible states of an existing named session.

These constants are referenced by the following structs:

* [ActiveSessionInfo](sessions#activesessioninfo)

<br>

|Member|Description|
|----|----|
|`NO_SESSION`|An online session has not been created yet|
|`CREATING`|An online session is in the process of being created|
|`PENDING`|Session has been created but the session hasn't started (pre match lobby)|
|`STARTING`|Session has been asked to start (may take time due to communication with backend)|
|`IN_PROGRESS`|The current session has started. Sessions with join in progress disabled are no longer joinable|
|`ENDING`|The session is still valid, but the session is no longer being played (post match lobby)|
|`ENDED`|The session is closed and any stats committed|
|`DESTROYING`|The session is being destroyed|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE

**Epic Online Services Enum:** [EOS_ESessionAttributeAdvertisementType](https://dev.epicgames.com/docs/ja/api-ref/enums/eos-e-session-attribute-advertisement-type)

This enum holds the possible advertisement properties for a single attribute associated with a session.

These constants are referenced by the following functions:

* [eos_session_modification_add_attribute](sessions#eos_session_modification_add_attribute)

These constants are referenced by the following structs:

* [SessionAttribute](sessions#sessionattribute)

<br>

|Member|Description|
|----|----|
|`DONT_ADVERTISE`|Don't advertise via the online service|
|`ADVERTISE`|Advertise via the online service only|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_ONLINE_SESSION_PERMISSION_LEVEL

**Epic Online Services Enum:** [EOS_EOnlineSessionState](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-online-session-state)

This enum holds the possible permission levels for a session. The permission level gets more restrictive further down.

These constants are referenced by the following functions:

* [eos_session_modification_set_permission_level](sessions#eos_session_modification_set_permission_level)

These constants are referenced by the following structs:

* [SessionDetails_Settings](sessions#sessiondetails_settings)

<br>

|Member|Description|
|----|----|
|`PUBLIC_ADVERTISED`|Anyone can find this session as long as it isn't full|
|`JOIN_VIA_PRESENCE`|Players who have access to presence can see this session|
|`INVITE_ONLY`|Only players with invites registered can see this session|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_SESSIONS_MAX_SEARCH_RESULTS

This macro defines the maximum number of session search results.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ActiveSessionInfo

**Epic Online Services Struct:** [EOS_ActiveSession_Info](https://dev.epicgames.com/docs/api-ref/structs/eos-active-session-info)

This struct holds top level details about an active session.

This struct is referenced by the following functions:

* [eos_active_session_copy_info](sessions#eos_active_session_copy_info)

<br>

|Member|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session|
|state|[EOS_ONLINE_SESSION_STATE](sessions#eos_online_session_state)|The current state of the session|
|details|[SessionDetails_Info](sessions#sessiondetails_info)|Details about the session|
|settings|[SessionDetails_Settings](sessions#sessiondetails_settings)|The session's settings|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SessionDetails_Info

**Epic Online Services Struct:** [EOS_SessionDetails_Info](https://dev.epicgames.com/docs/en-US/api-ref/structs/eos-session-details-info)

This struct holds internal details about a session, found on both active sessions and within search results.

This struct is referenced by the following functions:

* [eos_session_details_copy_info](sessions#eos_session_details_copy_info)

This struct is referenced by the following structs:

* [ActiveSessionInfo](sessions#activesessioninfo)

<br>

|Member|Type|Description|
|----|----|----|
|host_address|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The IP address of this session as visible by the backend service|
|num_open_public_connections|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of remaining open spaces on the session (`num_public_connections` - `registered_players`)|
|owner_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the session owner. Pass an empty string `""` if the session is not owned by a user.|
|owner_server_client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The client ID of the session owner. Pass an empty string `""` if the session is not owned by a server. The session is owned by a server if EOS_Platform_Options::bIsServer is `true`.|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session ID assigned by the backend service|
|settings|[SessionDetails_Settings](sessions#sessiondetails_settings)|The additional settings associated with this session|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SessionDetails_Settings

**Epic Online Services Struct:** [EOS_SessionDetails_Settings](https://dev.epicgames.com/docs/en-US/api-ref/structs/eos-session-details-settings)

This struct holds common settings associated with a single session.

This struct is referenced by the following structs:

* [ActiveSessionInfo](sessions#activesessioninfo)
* [SessionDetails_Info](sessions#sessiondetails_info)

<br>

|Member|Type|Description|
|----|----|----|
|allowed_platform_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EOS_ONLINE_PLATFORM_TYPE](lobbies#eos_online_platform_type)|An array of platform IDs indicating the player platforms allowed to register with the session. The session will be unrestricted if you pass an empty array.|
|allow_join_in_progress|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether players are allowed to join the session while it is in the "in progress" state|
|invites_allowed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether players are allowed to send invites for the session|
|sanctions_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether sanctioned players are allowed to join or not - sanctioned players will be rejected if set to `true`|
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The main indexed parameter for this session, can be any string (i.e. `"Region:GameMode"`)|
|num_public_connections|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of total players allowed in the session|
|permission_level|[EOS_ONLINE_SESSION_PERMISSION_LEVEL](sessions#eos_online_session_permission_level)|The permission level describing allowed access to the session when joining or searching for the session|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# SessionAttribute

**Epic Online Services Struct:** [EOS_SessionDetails_Attribute](https://dev.epicgames.com/docs/api-ref/structs/eos-session-details-attribute)

This struct holds an attribution value and its advertisement setting stored with a session.

This struct is referenced by the following functions:

* [eos_session_details_copy_session_attribute_by_index](sessions#eos_session_details_copy_session_attribute_by_index)
* [eos_session_details_copy_session_attribute_by_key](sessions#eos_session_details_copy_session_attribute_by_key)

<br>

|Member|Type|Description|
|----|----|----|
|advertisement_type|[EOS_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE](sessions#eos_session_attribute_advertisement_type)|Whether this attribution is advertised with the backend or simply stored locally|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the session attribute|
|value|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value of the session attribute|

<br>