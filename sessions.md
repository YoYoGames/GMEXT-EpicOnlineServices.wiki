<a id="top"></a>

# **Sessions**

**Epic Online Services Interface:** [Sessions Interface](https://dev.epicgames.com/docs/game-services/eos-sessions-interface)

The [Sessions Interface](https://dev.epicgames.com/docs/game-services/eos-sessions-interface) lets
players create, search for, join, and leave online game sessions - the general-purpose matchmaking
building block for match-based games. If you need a persistent group of players who stick together
across matches, see [Lobbies](lobbies) instead.

> [!NOTE]
>
>  A session is built/modified through a "session modification" handle: create one with [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification), configure it with the `eos_sessions_session_modification_*` setters, then publish it with [eos_sessions_update_session](sessions#eos_sessions_update_session).

## Functions

Notifications:

* [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification)
* [eos_sessions_session_modification_release](sessions#eos_sessions_session_modification_release)
* [eos_sessions_update_session](sessions#eos_sessions_update_session)
* [eos_sessions_destroy_session](sessions#eos_sessions_destroy_session)
* [eos_sessions_start_session](sessions#eos_sessions_start_session)
* [eos_sessions_end_session](sessions#eos_sessions_end_session)
* [eos_sessions_join_session](sessions#eos_sessions_join_session)
* [eos_sessions_register_players](sessions#eos_sessions_register_players)
* [eos_sessions_unregister_players](sessions#eos_sessions_unregister_players)
* [eos_sessions_create_session_search](sessions#eos_sessions_create_session_search)
* [eos_sessions_session_search_release](sessions#eos_sessions_session_search_release)
* [eos_sessions_session_search_set_session_id](sessions#eos_sessions_session_search_set_session_id)
* [eos_sessions_session_search_set_target_user_id](sessions#eos_sessions_session_search_set_target_user_id)
* [eos_sessions_session_search_set_parameter](sessions#eos_sessions_session_search_set_parameter)
* [eos_sessions_session_search_remove_parameter](sessions#eos_sessions_session_search_remove_parameter)
* [eos_sessions_session_search_find](sessions#eos_sessions_session_search_find)
* [eos_sessions_session_search_get_search_result_count](sessions#eos_sessions_session_search_get_search_result_count)
* [eos_sessions_session_search_copy_search_result_by_index](sessions#eos_sessions_session_search_copy_search_result_by_index)
* [eos_sessions_session_details_release](sessions#eos_sessions_session_details_release)
* [eos_sessions_copy_active_session_handle](sessions#eos_sessions_copy_active_session_handle)
* [eos_sessions_active_session_release](sessions#eos_sessions_active_session_release)
* [eos_sessions_active_session_copy_info](sessions#eos_sessions_active_session_copy_info)
* [eos_sessions_copy_session_handle_by_invite_id](sessions#eos_sessions_copy_session_handle_by_invite_id)
* [eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id)
* [eos_sessions_session_details_copy_info](sessions#eos_sessions_session_details_copy_info)
* [eos_sessions_session_details_get_session_attribute_count](sessions#eos_sessions_session_details_get_session_attribute_count)
* [eos_sessions_session_details_copy_session_attribute_by_index](sessions#eos_sessions_session_details_copy_session_attribute_by_index)
* [eos_sessions_session_details_copy_session_attribute_by_key](sessions#eos_sessions_session_details_copy_session_attribute_by_key)
* [eos_sessions_active_session_get_registered_player_count](sessions#eos_sessions_active_session_get_registered_player_count)
* [eos_sessions_active_session_get_registered_player_by_index](sessions#eos_sessions_active_session_get_registered_player_by_index)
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
* [eos_sessions_send_invite](sessions#eos_sessions_send_invite)
* [eos_sessions_reject_invite](sessions#eos_sessions_reject_invite)
* [eos_sessions_query_invites](sessions#eos_sessions_query_invites)
* [eos_sessions_get_invite_count](sessions#eos_sessions_get_invite_count)
* [eos_sessions_get_invite_id_by_index](sessions#eos_sessions_get_invite_id_by_index)
* [eos_sessions_add_notify_session_invite_received](sessions#eos_sessions_add_notify_session_invite_received)
* [eos_sessions_remove_notify_session_invite_received](sessions#eos_sessions_remove_notify_session_invite_received)
* [eos_sessions_add_notify_session_invite_accepted](sessions#eos_sessions_add_notify_session_invite_accepted)
* [eos_sessions_remove_notify_session_invite_accepted](sessions#eos_sessions_remove_notify_session_invite_accepted)
* [eos_sessions_add_notify_join_session_accepted](sessions#eos_sessions_add_notify_join_session_accepted)
* [eos_sessions_remove_notify_join_session_accepted](sessions#eos_sessions_remove_notify_join_session_accepted)
* [eos_sessions_add_notify_session_invite_rejected](sessions#eos_sessions_add_notify_session_invite_rejected)
* [eos_sessions_remove_notify_session_invite_rejected](sessions#eos_sessions_remove_notify_session_invite_rejected)
* [eos_sessions_add_notify_leave_session_requested](sessions#eos_sessions_add_notify_leave_session_requested)
* [eos_sessions_remove_notify_leave_session_requested](sessions#eos_sessions_remove_notify_leave_session_requested)
* [eos_sessions_add_notify_send_session_native_invite_requested](sessions#eos_sessions_add_notify_send_session_native_invite_requested)
* [eos_sessions_remove_notify_send_session_native_invite_requested](sessions#eos_sessions_remove_notify_send_session_native_invite_requested)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [EpicSessionsUpdateSessionCallbackInfo](sessions#epicsessionsupdatesessioncallbackinfo)
* [EpicSessionsDestroySessionCallbackInfo](sessions#epicsessionsdestroysessioncallbackinfo)
* [EpicSessionsStartSessionCallbackInfo](sessions#epicsessionsstartsessioncallbackinfo)
* [EpicSessionsEndSessionCallbackInfo](sessions#epicsessionsendsessioncallbackinfo)
* [EpicSessionsJoinSessionCallbackInfo](sessions#epicsessionsjoinsessioncallbackinfo)
* [EpicSessionsRegisterPlayersCallbackInfo](sessions#epicsessionsregisterplayerscallbackinfo)
* [EpicSessionsUnregisterPlayersCallbackInfo](sessions#epicsessionsunregisterplayerscallbackinfo)
* [EpicSessionsFindCallbackInfo](sessions#epicsessionsfindcallbackinfo)
* [EpicSessionDetailsInfo](sessions#epicsessiondetailsinfo)
* [EpicActiveSessionInfo](sessions#epicactivesessioninfo)
* [EpicSessionsSessionInviteReceivedCallbackInfo](sessions#epicsessionssessioninvitereceivedcallbackinfo)
* [EpicSessionsSessionInviteAcceptedCallbackInfo](sessions#epicsessionssessioninviteacceptedcallbackinfo)
* [EpicSessionsJoinSessionAcceptedCallbackInfo](sessions#epicsessionsjoinsessionacceptedcallbackinfo)
* [EpicSessionDetailsAttribute](sessions#epicsessiondetailsattribute)
* [EpicSessionsSendInviteCallbackInfo](sessions#epicsessionssendinvitecallbackinfo)
* [EpicSessionsRejectInviteCallbackInfo](sessions#epicsessionsrejectinvitecallbackinfo)
* [EpicSessionsQueryInvitesCallbackInfo](sessions#epicsessionsqueryinvitescallbackinfo)
* [EpicSessionsSessionInviteRejectedCallbackInfo](sessions#epicsessionssessioninviterejectedcallbackinfo)
* [EpicSessionsLeaveSessionRequestedCallbackInfo](sessions#epicsessionsleavesessionrequestedcallbackinfo)
* [EpicSessionsSendSessionNativeInviteRequestedCallbackInfo](sessions#epicsessionssendsessionnativeinviterequestedcallbackinfo)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [EpicOnlineSessionState](sessions#epiconlinesessionstate)
* [EpicSessionAttributeAdvertisementType](sessions#epicsessionattributeadvertisementtype)
* [EpicOnlineSessionPermissionLevel](sessions#epiconlinesessionpermissionlevel)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_create_session_modification

**Epic Online Services Function:** [EOS_Sessions_CreateSessionModification](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-create-session-modification)

Creates a session modification handle. This handle is used to build up the settings for a brand new
session (an empty `session_id` lets the backend assign one) before calling [eos_sessions_update_session](sessions#eos_sessions_update_session)
to publish it. Configure the modification with the `eos_sessions_session_modification_*` functions below.

> [!NOTE]
>
>  `session_id`, when provided, must be 16-64 characters. An empty string is invalid; pass an empty string only when you want the backend to assign an id.

<br>

**Syntax:**

> ```gml
> eos_sessions_create_session_modification(session_name, session_id, bucket_id, max_players, local_user_id, presence_enabled, sanctions_enabled, allowed_platform_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A local, client-side label for this session. Must be unique among your currently active sessions.|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Backend session id, or an empty string to let the backend assign one.|
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A logical bucket for filtering search results (e.g. region/gamemode).|
|max_players|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Maximum number of players allowed in the session.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID creating the session.|
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is the user's presence session (only one presence session may exist per local user).|
|sanctions_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether joining players are checked against [Sanctions](sanctions).|
|allowed_platform_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Platform ids (`EOS_EOnlineExternalAccountType`-style) allowed to join, or an empty array to allow every platform.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A session modification handle (`0` on failure), consumed by [eos_sessions_update_session](sessions#eos_sessions_update_session) or released with [eos_sessions_session_modification_release](sessions#eos_sessions_session_modification_release).

<br>

**Example:**

```gml
var _mod = eos_sessions_create_session_modification("MySession", "", "region-eu", 4, local_user_id, true, false, []);
eos_sessions_session_modification_set_permission_level(_mod, EOS_ONLINE_SESSION_PERMISSION_LEVEL.PUBLIC_ADVERTISED);
eos_sessions_update_session(_mod, function(_result) {
    show_debug_message($"Session created: {_result.result_code}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_release

**Epic Online Services Function:** [EOS_SessionModificationHandle_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-handle-release)

Releases a session modification handle without publishing it. Call this if you decide not to commit
changes built up with [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification).

> [!NOTE]
>
>  You do NOT need to call this after [eos_sessions_update_session](sessions#eos_sessions_update_session) - that function releases the handle internally once it hands the modification off to the SDK.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_release(modification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
eos_sessions_session_modification_release(_mod);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_update_session

**Epic Online Services Function:** [EOS_Sessions_UpdateSession](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-update-session)

Publishes a session modification, creating the session on the first call or applying changes on later
calls. This function consumes and releases `modification_id` - don't call [eos_sessions_session_modification_release](sessions#eos_sessions_session_modification_release) on it afterward.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_update_session(modification_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle from [eos_sessions_create_session_modification](sessions#eos_sessions_create_session_modification).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the outcome of the update.

|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsUpdateSessionCallbackInfo](sessions#epicsessionsupdatesessioncallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_update_session(_mod, function(_result) {
    if (_result.result_code == EPIC_RESULT.SUCCESS)
    {
        show_debug_message($"Session '{_result.session_name}' is live ({_result.session_id}).");
    }
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_destroy_session

**Epic Online Services Function:** [EOS_Sessions_DestroySession](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-destroy-session)

Destroys a session that this client is currently in, unregistering every player from it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_destroy_session(session_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local session name.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsDestroySessionCallbackInfo](sessions#epicsessionsdestroysessioncallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_destroy_session("MySession", function(_result) {
    show_debug_message($"Destroy result: {_result.result_code}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_start_session

**Epic Online Services Function:** [EOS_Sessions_StartSession](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-start-session)

Marks a session as started (in progress), which prevents any further joins if `join_in_progress_allowed`
is false. Only the owning client should call this once gameplay begins.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_start_session(session_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local session name.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsStartSessionCallbackInfo](sessions#epicsessionsstartsessioncallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_start_session("MySession", function(_result) {
    show_debug_message($"Start result: {_result.result_code}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_end_session

**Epic Online Services Function:** [EOS_Sessions_EndSession](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-end-session)

Marks a session as no longer in progress (e.g. back to a lobby/waiting state), re-opening it to joins.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_end_session(session_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local session name.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsEndSessionCallbackInfo](sessions#epicsessionsendsessioncallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_end_session("MySession", function(_result) {
    show_debug_message($"End result: {_result.result_code}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_join_session

**Epic Online Services Function:** [EOS_Sessions_JoinSession](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-join-session)

Joins a session using a session details handle obtained from a search result ([eos_sessions_session_search_copy_search_result_by_index](sessions#eos_sessions_session_search_copy_search_result_by_index))
or an invite ([eos_sessions_copy_session_handle_by_invite_id](sessions#eos_sessions_copy_session_handle_by_invite_id)/[eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_join_session(session_name, session_details_id, local_user_id, presence_enabled, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A local label for the joined session, unique among your currently active sessions.|
|session_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session details handle describing the session to join.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID joining the session.|
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this becomes the user's presence session.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsJoinSessionCallbackInfo](sessions#epicsessionsjoinsessioncallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_join_session("MySession", _session_details_id, local_user_id, true, function(_result) {
    show_debug_message($"Join result: {_result.result_code}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_register_players

**Epic Online Services Function:** [EOS_Sessions_RegisterPlayers](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-register-players)

Registers additional players (e.g. local split-screen players, or players who joined outside of the
SDK's own join flow) as members of an existing session, so they count toward `max_players` and can be
enumerated via [eos_sessions_active_session_get_registered_player_by_index](sessions#eos_sessions_active_session_get_registered_player_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_register_players(session_name, target_user_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local session name.|
|target_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User IDs to register.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the registration outcome. If [Sanctions](sanctions) checking is enabled on the session, sanctioned players are reported separately and are NOT added to `registered_players`.

|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsRegisterPlayersCallbackInfo](sessions#epicsessionsregisterplayerscallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_register_players("MySession", [target_user_id], function(_result) {
    show_debug_message($"Registered: {_result.registered_players}, sanctioned: {_result.sanctioned_players}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_unregister_players

**Epic Online Services Function:** [EOS_Sessions_UnregisterPlayers](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-unregister-players)

Removes previously registered players from a session.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_unregister_players(session_name, target_user_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local session name.|
|target_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User IDs to unregister.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsUnregisterPlayersCallbackInfo](sessions#epicsessionsunregisterplayerscallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_unregister_players("MySession", [target_user_id], function(_result) {
    show_debug_message($"Unregistered: {_result.unregistered_players}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_create_session_search

**Epic Online Services Function:** [EOS_Sessions_CreateSessionSearch](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-create-session-search)

Creates a session search handle. Configure it with the `eos_sessions_session_search_set_*` functions
below, then call [eos_sessions_session_search_find](sessions#eos_sessions_session_search_find) to run the search.

<br>

**Syntax:**

> ```gml
> eos_sessions_create_session_search(max_search_results)
> ```

|Argument|Type|Description|
|----|----|----|
|max_search_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Maximum number of results the search should return.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A session search handle (`0` on failure), released with [eos_sessions_session_search_release](sessions#eos_sessions_session_search_release).

<br>

**Example:**

```gml
var _search = eos_sessions_create_session_search(10);
eos_sessions_session_search_set_parameter(_search, "region", "eu", EPIC_COMPARISON_OP.EQUAL);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_release

**Epic Online Services Function:** [EOS_SessionSearch_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-release)

Releases a session search handle and every search result it produced. Session details handles copied
out via [eos_sessions_session_search_copy_search_result_by_index](sessions#eos_sessions_session_search_copy_search_result_by_index) remain valid after this
call - release them separately with [eos_sessions_session_details_release](sessions#eos_sessions_session_details_release).

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_release(search_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
eos_sessions_session_search_release(_search);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_set_session_id

**Epic Online Services Function:** [EOS_SessionSearch_SetSessionId](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-set-session-id)

Restricts a session search to a single, known session id.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_set_session_id(search_id, session_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session id to search for.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_search_set_session_id(_search, _session_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_set_target_user_id

**Epic Online Services Function:** [EOS_SessionSearch_SetTargetUserId](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-set-target-user-id)

Restricts a session search to a single user's presence session.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_set_target_user_id(search_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose presence session to search for.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_search_set_target_user_id(_search, _target_user_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_find

**Epic Online Services Function:** [EOS_SessionSearch_Find](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-find)

Executes a configured session search.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_find(search_id, local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID performing the search.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsFindCallbackInfo](sessions#epicsessionsfindcallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_session_search_find(_search, local_user_id, function(_result) {
    if (_result.result_code == EPIC_RESULT.SUCCESS)
    {
        var _count = eos_sessions_session_search_get_search_result_count(_search);
        show_debug_message($"Found {_count} sessions.");
    }
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_copy_search_result_by_index

**Epic Online Services Function:** [EOS_SessionSearch_CopySearchResultByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-copy-search-result-by-index)

Copies a session details handle for one of the search results.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_copy_search_result_by_index(search_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index in `[0, [eos_sessions_session_search_get_search_result_count](sessions#eos_sessions_session_search_get_search_result_count)())`.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A session details handle (`0` on failure), released with [eos_sessions_session_details_release](sessions#eos_sessions_session_details_release).

<br>

**Example:**

```gml
var _details_id = eos_sessions_session_search_copy_search_result_by_index(_search, 0);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_details_release

**Epic Online Services Function:** [EOS_SessionDetails_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-session-details-release)

Releases a session details handle obtained from a search result or an invite.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_details_release(session_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|session_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session details handle.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
eos_sessions_session_details_release(_details_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_copy_active_session_handle

**Epic Online Services Function:** [EOS_Sessions_CopyActiveSessionHandle](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-copy-active-session-handle)

Copies a handle to a session this client is currently in, by its local session name.

<br>

**Syntax:**

> ```gml
> eos_sessions_copy_active_session_handle(session_name)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local session name.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

An active session handle (`0` on failure), released with [eos_sessions_active_session_release](sessions#eos_sessions_active_session_release).

<br>

**Example:**

```gml
var _active_id = eos_sessions_copy_active_session_handle("MySession");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_active_session_release

**Epic Online Services Function:** [EOS_ActiveSession_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-active-session-release)

Releases an active session handle.

<br>

**Syntax:**

> ```gml
> eos_sessions_active_session_release(active_session_id)
> ```

|Argument|Type|Description|
|----|----|----|
|active_session_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An active session handle.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
eos_sessions_active_session_release(_active_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_active_session_copy_info

**Epic Online Services Function:** [EOS_ActiveSession_CopyInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-active-session-copy-info)

Copies the current info for an active session.

<br>

**Syntax:**

> ```gml
> eos_sessions_active_session_copy_info(active_session_id)
> ```

|Argument|Type|Description|
|----|----|----|
|active_session_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An active session handle.|

<br>

**Returns:**

> [EpicActiveSessionInfo](sessions#epicactivesessioninfo)

`undefined` if the handle is invalid or the info couldn't be copied.

<br>

**Example:**

```gml
var _info = eos_sessions_active_session_copy_info(_active_id);
if (!is_undefined(_info)) { show_debug_message(_info.session_id); }
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_copy_session_handle_by_invite_id

**Epic Online Services Function:** [EOS_Sessions_CopySessionHandleByInviteId](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-copy-session-handle-by-invite-id)

Copies a session details handle for a pending invite, typically used from an
[eos_sessions_add_notify_session_invite_received](sessions#eos_sessions_add_notify_session_invite_received) callback.

<br>

**Syntax:**

> ```gml
> eos_sessions_copy_session_handle_by_invite_id(invite_id)
> ```

|Argument|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite id.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A session details handle (`0` on failure), released with [eos_sessions_session_details_release](sessions#eos_sessions_session_details_release).

<br>

**Example:**

```gml
var _details_id = eos_sessions_copy_session_handle_by_invite_id(_invite_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_copy_session_handle_by_ui_event_id

**Epic Online Services Function:** [EOS_Sessions_CopySessionHandleByUiEventId](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-copy-session-handle-by-ui-event-id)

Copies a session details handle for a join request that originated from the Epic overlay, typically
used from an [eos_sessions_add_notify_join_session_accepted](sessions#eos_sessions_add_notify_join_session_accepted) callback.

> [!WARNING]
>
>  After using `ui_event_id` to look up the session, you must still call [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) with the same id once your join attempt resolves, or the overlay is left waiting indefinitely.

<br>

**Syntax:**

> ```gml
> eos_sessions_copy_session_handle_by_ui_event_id(ui_event_id)
> ```

|Argument|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UI event id from [EpicSessionsJoinSessionAcceptedCallbackInfo](sessions#epicsessionsjoinsessionacceptedcallbackinfo).|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A session details handle (`0` on failure), released with [eos_sessions_session_details_release](sessions#eos_sessions_session_details_release).

<br>

**Example:**

```gml
var _details_id = eos_sessions_copy_session_handle_by_ui_event_id(_ui_event_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_details_copy_info

**Epic Online Services Function:** [EOS_SessionDetails_CopyInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-session-details-copy-info)

Copies the info for a session details handle.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_details_copy_info(session_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|session_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session details handle.|

<br>

**Returns:**

> [EpicSessionDetailsInfo](sessions#epicsessiondetailsinfo)

`undefined` if the handle is invalid or the info couldn't be copied.

<br>

**Example:**

```gml
var _info = eos_sessions_session_details_copy_info(_details_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_session_invite_received

**Epic Online Services Function:** [EOS_Sessions_AddNotifySessionInviteReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-session-invite-received)

Registers to be notified when a session invite is received. Call [eos_sessions_remove_notify_session_invite_received](sessions#eos_sessions_remove_notify_session_invite_received)
with the returned id when you no longer need it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_session_invite_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called each time an invite is received.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification id (`0` on failure).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsSessionInviteReceivedCallbackInfo](sessions#epicsessionssessioninvitereceivedcallbackinfo)||

<br>

**Example:**

```gml
global.notify_id = eos_sessions_add_notify_session_invite_received(function(_result) {
    var _details_id = eos_sessions_copy_session_handle_by_invite_id(_result.invite_id);
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_session_invite_received

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySessionInviteReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-remove-notify-session-invite-received)

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_session_invite_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A notification id from [eos_sessions_add_notify_session_invite_received](sessions#eos_sessions_add_notify_session_invite_received).|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
eos_sessions_remove_notify_session_invite_received(global.notify_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_session_invite_accepted

**Epic Online Services Function:** [EOS_Sessions_AddNotifySessionInviteAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-session-invite-accepted)

Registers to be notified when a session invite this client sent is accepted.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_session_invite_accepted(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called each time a sent invite is accepted.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification id (`0` on failure).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsSessionInviteAcceptedCallbackInfo](sessions#epicsessionssessioninviteacceptedcallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_add_notify_session_invite_accepted(function(_result) {
    show_debug_message($"{_result.target_user_id} accepted our invite");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_session_invite_accepted

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySessionInviteAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-remove-notify-session-invite-accepted)

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_session_invite_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A notification id from [eos_sessions_add_notify_session_invite_accepted](sessions#eos_sessions_add_notify_session_invite_accepted).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_join_session_accepted

**Epic Online Services Function:** [EOS_Sessions_AddNotifyJoinSessionAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-join-session-accepted)

Registers to be notified when the local user accepts a session join request from the Epic overlay.
Use [eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id) to look up the session, join it, then
call [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) with `ui_event_id` once the join resolves.

> [!WARNING]
>
>  Failing to acknowledge `ui_event_id` leaves the social overlay's join UI stuck waiting.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_join_session_accepted(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called each time a join is accepted from the overlay.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification id (`0` on failure).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsJoinSessionAcceptedCallbackInfo](sessions#epicsessionsjoinsessionacceptedcallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_add_notify_join_session_accepted(function(_result) {
    var _details_id = eos_sessions_copy_session_handle_by_ui_event_id(_result.ui_event_id);
    eos_sessions_join_session("MySession", _details_id, local_user_id, true, function(_join_result) {
        eos_ui_acknowledge_event_id(_result.ui_event_id, _join_result.result_code);
    });
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_join_session_accepted

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifyJoinSessionAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-remove-notify-join-session-accepted)

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_join_session_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A notification id from [eos_sessions_add_notify_join_session_accepted](sessions#eos_sessions_add_notify_join_session_accepted).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_set_bucket_id

**Epic Online Services Function:** [EOS_SessionModification_SetBucketId](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-set-bucket-id)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_set_bucket_id(modification_id, bucket_id)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A non-empty bucket id.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_set_bucket_id(_mod, "region-eu");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_set_host_address

**Epic Online Services Function:** [EOS_SessionModification_SetHostAddress](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-set-host-address)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_set_host_address(modification_id, host_address)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|host_address|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Free-form connect address for players to use after joining (your own format - EOS doesn't interpret it). Pass an empty string to clear it.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_set_host_address(_mod, "203.0.113.4:7777");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_set_permission_level

**Epic Online Services Function:** [EOS_SessionModification_SetPermissionLevel](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-set-permission-level)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_set_permission_level(modification_id, permission_level)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|permission_level|[EpicOnlineSessionPermissionLevel](sessions#epiconlinesessionpermissionlevel)|Who can find/join the session.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_set_permission_level(_mod, EPIC_ONLINE_SESSION_PERMISSION_LEVEL.PUBLIC_ADVERTISED);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_set_join_in_progress_allowed

**Epic Online Services Function:** [EOS_SessionModification_SetJoinInProgressAllowed](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-set-join-in-progress-allowed)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_set_join_in_progress_allowed(modification_id, allow_join_in_progress)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|allow_join_in_progress|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether players can join after [eos_sessions_start_session](sessions#eos_sessions_start_session) has been called.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_set_join_in_progress_allowed(_mod, true);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_set_max_players

**Epic Online Services Function:** [EOS_SessionModification_SetMaxPlayers](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-set-max-players)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_set_max_players(modification_id, max_players)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|max_players|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|New player cap.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_set_max_players(_mod, 8);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_set_invites_allowed

**Epic Online Services Function:** [EOS_SessionModification_SetInvitesAllowed](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-set-invites-allowed)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_set_invites_allowed(modification_id, invites_allowed)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|invites_allowed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether [eos_sessions_send_invite](sessions#eos_sessions_send_invite) can be used for this session.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_set_invites_allowed(_mod, true);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_add_attribute_string

**Epic Online Services Function:** [EOS_SessionModification_AddAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-add-attribute)

Sets a string-valued session attribute, searchable via [eos_sessions_session_search_set_parameter](sessions#eos_sessions_session_search_set_parameter)
when `advertisement_type` is `EPIC_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE.ADVERTISE`.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_add_attribute_string(modification_id, key, value, advertisement_type)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute key.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute value.|
|advertisement_type|[EpicSessionAttributeAdvertisementType](sessions#epicsessionattributeadvertisementtype)|Whether this attribute is visible to searches or private to the session.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_add_attribute_string(_mod, "gamemode", "deathmatch", EPIC_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE.ADVERTISE);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_add_attribute_bool

**Epic Online Services Function:** [EOS_SessionModification_AddAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-add-attribute)

Bool-valued equivalent of [eos_sessions_session_modification_add_attribute_string](sessions#eos_sessions_session_modification_add_attribute_string).

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_add_attribute_bool(modification_id, key, value, advertisement_type)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute key.|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Attribute value.|
|advertisement_type|[EpicSessionAttributeAdvertisementType](sessions#epicsessionattributeadvertisementtype)|Whether this attribute is visible to searches or private to the session.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_add_attribute_bool(_mod, "ranked", true, EPIC_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE.ADVERTISE);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_add_attribute_double

**Epic Online Services Function:** [EOS_SessionModification_AddAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-add-attribute)

Numeric-valued equivalent of [eos_sessions_session_modification_add_attribute_string](sessions#eos_sessions_session_modification_add_attribute_string).

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_add_attribute_double(modification_id, key, value, advertisement_type)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Attribute key.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Attribute value.|
|advertisement_type|[EpicSessionAttributeAdvertisementType](sessions#epicsessionattributeadvertisementtype)|Whether this attribute is visible to searches or private to the session.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_add_attribute_double(_mod, "skill_rating", 1500, EPIC_SESSION_ATTRIBUTE_ADVERTISEMENT_TYPE.ADVERTISE);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_modification_remove_attribute

**Epic Online Services Function:** [EOS_SessionModification_RemoveAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-session-modification-remove-attribute)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_modification_remove_attribute(modification_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session modification handle.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The attribute key to remove.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_modification_remove_attribute(_mod, "gamemode");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_details_get_session_attribute_count

**Epic Online Services Function:** [EOS_SessionDetails_GetSessionAttributeCount](https://dev.epicgames.com/docs/api-ref/functions/eos-session-details-get-session-attribute-count)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_details_get_session_attribute_count(session_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|session_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session details handle.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_sessions_session_details_get_session_attribute_count(_details_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_details_copy_session_attribute_by_index

**Epic Online Services Function:** [EOS_SessionDetails_CopySessionAttributeByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-session-details-copy-session-attribute-by-index)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_details_copy_session_attribute_by_index(session_details_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|session_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session details handle.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index in `[0, [eos_sessions_session_details_get_session_attribute_count](sessions#eos_sessions_session_details_get_session_attribute_count)())`.|

<br>

**Returns:**

> [EpicSessionDetailsAttribute](sessions#epicsessiondetailsattribute)

`undefined` on an out-of-range index or copy failure.

<br>

**Example:**

```gml
var _attr = eos_sessions_session_details_copy_session_attribute_by_index(_details_id, 0);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_details_copy_session_attribute_by_key

**Epic Online Services Function:** [EOS_SessionDetails_CopySessionAttributeByKey](https://dev.epicgames.com/docs/api-ref/functions/eos-session-details-copy-session-attribute-by-key)

<br>

**Syntax:**

> ```gml
> eos_sessions_session_details_copy_session_attribute_by_key(session_details_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|session_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session details handle.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The attribute key to look up.|

<br>

**Returns:**

> [EpicSessionDetailsAttribute](sessions#epicsessiondetailsattribute)

`undefined` if `key` doesn't exist on this session.

<br>

**Example:**

```gml
var _attr = eos_sessions_session_details_copy_session_attribute_by_key(_details_id, "gamemode");
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_active_session_get_registered_player_count

**Epic Online Services Function:** [EOS_ActiveSession_GetRegisteredPlayerCount](https://dev.epicgames.com/docs/api-ref/functions/eos-active-session-get-registered-player-count)

<br>

**Syntax:**

> ```gml
> eos_sessions_active_session_get_registered_player_count(active_session_id)
> ```

|Argument|Type|Description|
|----|----|----|
|active_session_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An active session handle.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_sessions_active_session_get_registered_player_count(_active_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_active_session_get_registered_player_by_index

**Epic Online Services Function:** [EOS_ActiveSession_GetRegisteredPlayerByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-active-session-get-registered-player-by-index)

<br>

**Syntax:**

> ```gml
> eos_sessions_active_session_get_registered_player_by_index(active_session_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|active_session_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An active session handle.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index in `[0, [eos_sessions_active_session_get_registered_player_count](sessions#eos_sessions_active_session_get_registered_player_count)())`.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

An empty string on an out-of-range index.

<br>

**Example:**

```gml
var _player_id = eos_sessions_active_session_get_registered_player_by_index(_active_id, 0);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_send_invite

**Epic Online Services Function:** [EOS_Sessions_SendInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-send-invite)

Sends a session invite. Requires `invites_allowed` to be set on the session (see
[eos_sessions_session_modification_set_invites_allowed](sessions#eos_sessions_session_modification_set_invites_allowed)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_send_invite(session_name, local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local session name.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The inviting Product User ID.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invited Product User ID.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsSendInviteCallbackInfo](sessions#epicsessionssendinvitecallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_send_invite("MySession", local_user_id, target_user_id, function(_result) {
    show_debug_message($"Invite result: {_result.result_code}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_reject_invite

**Epic Online Services Function:** [EOS_Sessions_RejectInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-reject-invite)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_reject_invite(local_user_id, invite_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID rejecting the invite.|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite id, typically from [EpicSessionsSessionInviteReceivedCallbackInfo](sessions#epicsessionssessioninvitereceivedcallbackinfo).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsRejectInviteCallbackInfo](sessions#epicsessionsrejectinvitecallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_reject_invite(local_user_id, _invite_id, function(_result) {
    show_debug_message($"Reject result: {_result.result_code}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_query_invites

**Epic Online Services Function:** [EOS_Sessions_QueryInvites](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-query-invites)

Refreshes the local cache of pending invites for a user, read afterward via
[eos_sessions_get_invite_count](sessions#eos_sessions_get_invite_count)/[eos_sessions_get_invite_id_by_index](sessions#eos_sessions_get_invite_id_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_query_invites(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to query invites for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsQueryInvitesCallbackInfo](sessions#epicsessionsqueryinvitescallbackinfo)||

<br>

**Example:**

```gml
eos_sessions_query_invites(local_user_id, function(_result) {
    var _n = eos_sessions_get_invite_count(_result.local_user_id);
    show_debug_message($"{_n} pending invites");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_get_invite_count

**Epic Online Services Function:** [EOS_Sessions_GetInviteCount](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-get-invite-count)

<br>

**Syntax:**

> ```gml
> eos_sessions_get_invite_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to check.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _n = eos_sessions_get_invite_count(local_user_id);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_get_invite_id_by_index

**Epic Online Services Function:** [EOS_Sessions_GetInviteIdByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-get-invite-id-by-index)

<br>

**Syntax:**

> ```gml
> eos_sessions_get_invite_id_by_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that owns the invite.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index in `[0, [eos_sessions_get_invite_count](sessions#eos_sessions_get_invite_count)())`.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

An empty string on an out-of-range index.

<br>

**Example:**

```gml
var _invite_id = eos_sessions_get_invite_id_by_index(local_user_id, 0);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_set_parameter

**Epic Online Services Function:** [EOS_SessionSearch_SetParameter](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-set-parameter)

Adds a string-valued attribute filter to a session search (compares against attributes set via
[eos_sessions_session_modification_add_attribute_string](sessions#eos_sessions_session_modification_add_attribute_string) on the target sessions).

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_set_parameter(search_id, key, value, comparison_op)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The attribute key to filter on.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to compare against.|
|comparison_op|[EpicComparisonOp](general#epiccomparisonop)|How `value` should be compared against each session's attribute.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_search_set_parameter(_search, "gamemode", "deathmatch", EPIC_COMPARISON_OP.EQUAL);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_remove_parameter

**Epic Online Services Function:** [EOS_SessionSearch_RemoveParameter](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-remove-parameter)

Removes a previously added attribute filter, matched by key and comparison operator.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_remove_parameter(search_id, key, comparison_op)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The attribute key to remove.|
|comparison_op|[EpicComparisonOp](general#epiccomparisonop)|The comparison operator the filter was added with.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_sessions_session_search_remove_parameter(_search, "gamemode", EPIC_COMPARISON_OP.EQUAL);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_session_search_get_search_result_count

**Epic Online Services Function:** [EOS_SessionSearch_GetSearchResultCount](https://dev.epicgames.com/docs/api-ref/functions/eos-session-search-get-search-result-count)

Gets the number of results from the last completed [eos_sessions_session_search_find](sessions#eos_sessions_session_search_find) call.

<br>

**Syntax:**

> ```gml
> eos_sessions_session_search_get_search_result_count(search_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A session search handle.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_sessions_session_search_get_search_result_count(_search);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_session_invite_rejected

**Epic Online Services Function:** [EOS_Sessions_AddNotifySessionInviteRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-session-invite-rejected)

Registers to be notified when a session invite this client sent is rejected.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_session_invite_rejected(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called each time a sent invite is rejected.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification id (`0` on failure).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsSessionInviteRejectedCallbackInfo](sessions#epicsessionssessioninviterejectedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_session_invite_rejected

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySessionInviteRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-remove-notify-session-invite-rejected)

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_session_invite_rejected(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A notification id from [eos_sessions_add_notify_session_invite_rejected](sessions#eos_sessions_add_notify_session_invite_rejected).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_leave_session_requested

**Epic Online Services Function:** [EOS_Sessions_AddNotifyLeaveSessionRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-leave-session-requested)

Registers to be notified when the platform (e.g. the Epic overlay, or a console's system UI) requests
that the local user leave a session. Respond by calling [eos_sessions_destroy_session](sessions#eos_sessions_destroy_session) (if
you own the session) or otherwise removing the user from it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_leave_session_requested(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called each time a leave is requested.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification id (`0` on failure).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsLeaveSessionRequestedCallbackInfo](sessions#epicsessionsleavesessionrequestedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_leave_session_requested

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifyLeaveSessionRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-remove-notify-leave-session-requested)

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_leave_session_requested(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A notification id from [eos_sessions_add_notify_leave_session_requested](sessions#eos_sessions_add_notify_leave_session_requested).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_add_notify_send_session_native_invite_requested

**Epic Online Services Function:** [EOS_Sessions_AddNotifySendSessionNativeInviteRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-add-notify-send-session-native-invite-requested)

Registers to be notified when the local platform's own native invite UI (e.g. a console's system
invite flow) is used to invite someone to a session, so you can mirror it into an EOS session invite.

> [!WARNING]
>
>  You must call [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) with `ui_event_id` once you've handled the request, or the native invite UI is left waiting.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sessions_add_notify_send_session_native_invite_requested(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called each time a native invite is requested.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification id (`0` on failure).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|result|[EpicSessionsSendSessionNativeInviteRequestedCallbackInfo](sessions#epicsessionssendsessionnativeinviterequestedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sessions_remove_notify_send_session_native_invite_requested

**Epic Online Services Function:** [EOS_Sessions_RemoveNotifySendSessionNativeInviteRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-sessions-remove-notify-send-session-native-invite-requested)

<br>

**Syntax:**

> ```gml
> eos_sessions_remove_notify_send_session_native_invite_requested(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A notification id from [eos_sessions_add_notify_send_session_native_invite_requested](sessions#eos_sessions_add_notify_send_session_native_invite_requested).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicOnlineSessionState

**Epic Online Services Enum:** [EOS_EOnlineSessionState](https://dev.epicgames.com/docs/api-ref/enums/eos-e-online-session-state)

The lifecycle state of a session.

These constants are referenced by the following structs:

* [EpicActiveSessionInfo](sessions#epicactivesessioninfo)

<br>

|Member|Description|
|----|----|
|`NoSession`||
|`Creating`||
|`Pending`||
|`Starting`||
|`InProgress`||
|`Ending`||
|`Ended`||
|`Destroying`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionAttributeAdvertisementType

**Epic Online Services Enum:** [EOS_ESessionAttributeAdvertisementType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-session-attribute-advertisement-type)

These constants are referenced by the following functions:

* [eos_sessions_session_modification_add_attribute_string](sessions#eos_sessions_session_modification_add_attribute_string)
* [eos_sessions_session_modification_add_attribute_bool](sessions#eos_sessions_session_modification_add_attribute_bool)
* [eos_sessions_session_modification_add_attribute_double](sessions#eos_sessions_session_modification_add_attribute_double)

These constants are referenced by the following structs:

* [EpicSessionDetailsAttribute](sessions#epicsessiondetailsattribute)

<br>

|Member|Description|
|----|----|
|`DontAdvertise`|The attribute is stored on the session but not searchable.|
|`Advertise`|The attribute is included in session search results and can be filtered on.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicOnlineSessionPermissionLevel

**Epic Online Services Enum:** [EOS_EOnlineSessionPermissionLevel](https://dev.epicgames.com/docs/api-ref/enums/eos-e-online-session-permission-level)

These constants are referenced by the following functions:

* [eos_sessions_session_modification_set_permission_level](sessions#eos_sessions_session_modification_set_permission_level)

These constants are referenced by the following structs:

* [EpicSessionDetailsInfo](sessions#epicsessiondetailsinfo)

<br>

|Member|Description|
|----|----|
|`PublicAdvertised`|Anyone can find and join the session.|
|`JoinViaPresence`|Only friends who can see the owner's presence can join.|
|`InviteOnly`|Only players who receive an explicit invite can join.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsUpdateSessionCallbackInfo

Result of [eos_sessions_update_session](sessions#eos_sessions_update_session).

This struct is referenced by the following functions:

* [eos_sessions_update_session](sessions#eos_sessions_update_session)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsDestroySessionCallbackInfo

Result of [eos_sessions_destroy_session](sessions#eos_sessions_destroy_session).

This struct is referenced by the following functions:

* [eos_sessions_destroy_session](sessions#eos_sessions_destroy_session)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsStartSessionCallbackInfo

Result of [eos_sessions_start_session](sessions#eos_sessions_start_session).

This struct is referenced by the following functions:

* [eos_sessions_start_session](sessions#eos_sessions_start_session)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsEndSessionCallbackInfo

Result of [eos_sessions_end_session](sessions#eos_sessions_end_session).

This struct is referenced by the following functions:

* [eos_sessions_end_session](sessions#eos_sessions_end_session)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsJoinSessionCallbackInfo

Result of [eos_sessions_join_session](sessions#eos_sessions_join_session).

This struct is referenced by the following functions:

* [eos_sessions_join_session](sessions#eos_sessions_join_session)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsRegisterPlayersCallbackInfo

Result of [eos_sessions_register_players](sessions#eos_sessions_register_players).

This struct is referenced by the following functions:

* [eos_sessions_register_players](sessions#eos_sessions_register_players)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|registered_players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Players successfully registered.|
|sanctioned_players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Players rejected due to an active [Sanctions](sanctions) sanction.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsUnregisterPlayersCallbackInfo

Result of [eos_sessions_unregister_players](sessions#eos_sessions_unregister_players).

This struct is referenced by the following functions:

* [eos_sessions_unregister_players](sessions#eos_sessions_unregister_players)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|unregistered_players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsFindCallbackInfo

Result of [eos_sessions_session_search_find](sessions#eos_sessions_session_search_find).

This struct is referenced by the following functions:

* [eos_sessions_session_search_find](sessions#eos_sessions_session_search_find)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionDetailsInfo

Returned by [eos_sessions_session_details_copy_info](sessions#eos_sessions_session_details_copy_info).

This struct is referenced by the following functions:

* [eos_sessions_session_details_copy_info](sessions#eos_sessions_session_details_copy_info)

<br>

|Member|Type|Description|
|----|----|----|
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|host_address|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|owner_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|num_open_public_connections|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|owner_server_client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The main indexed parameter for this session, e.g. `"Region:GameMode"`.|
|num_public_connections|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total number of players allowed in the session.|
|allow_join_in_progress|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether players may join while the session is in progress.|
|permission_level|[EpicOnlineSessionPermissionLevel](sessions#epiconlinesessionpermissionlevel)|Who is allowed to find and join the session.|
|invites_allowed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether players are allowed to send invites for the session.|
|sanctions_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether sanctioned players are rejected when they try to join.|
|allowed_platform_ids_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of entries in `allowed_platform_ids`.|
|allowed_platform_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Platform IDs allowed to register with the session. Empty means unrestricted.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicActiveSessionInfo

Returned by [eos_sessions_active_session_copy_info](sessions#eos_sessions_active_session_copy_info).

This struct is referenced by the following functions:

* [eos_sessions_active_session_copy_info](sessions#eos_sessions_active_session_copy_info)

<br>

|Member|Type|Description|
|----|----|----|
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|owner_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Empty if the session is owned by a dedicated server rather than a user.|
|host_address|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|state|[EpicOnlineSessionState](sessions#epiconlinesessionstate)|Current state of the session.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsSessionInviteReceivedCallbackInfo

Fired by [eos_sessions_add_notify_session_invite_received](sessions#eos_sessions_add_notify_session_invite_received).

This struct is referenced by the following functions:

* [eos_sessions_add_notify_session_invite_received](sessions#eos_sessions_add_notify_session_invite_received)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsSessionInviteAcceptedCallbackInfo

Fired by [eos_sessions_add_notify_session_invite_accepted](sessions#eos_sessions_add_notify_session_invite_accepted).

This struct is referenced by the following functions:

* [eos_sessions_add_notify_session_invite_accepted](sessions#eos_sessions_add_notify_session_invite_accepted)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsJoinSessionAcceptedCallbackInfo

Fired by [eos_sessions_add_notify_join_session_accepted](sessions#eos_sessions_add_notify_join_session_accepted).

This struct is referenced by the following functions:

* [eos_sessions_add_notify_join_session_accepted](sessions#eos_sessions_add_notify_join_session_accepted)

<br>

|Member|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass to [eos_sessions_copy_session_handle_by_ui_event_id](sessions#eos_sessions_copy_session_handle_by_ui_event_id) and, once the join resolves, to [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionDetailsAttribute

A single session attribute, returned by the `session_details_copy_session_attribute_*` functions.

This struct is referenced by the following functions:

* [eos_sessions_session_details_copy_session_attribute_by_index](sessions#eos_sessions_session_details_copy_session_attribute_by_index)
* [eos_sessions_session_details_copy_session_attribute_by_key](sessions#eos_sessions_session_details_copy_session_attribute_by_key)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|String form of the value regardless of `value_type` (numeric/bool values are formatted as strings).|
|value_type|[EpicAttributeType](general#epicattributetype)|The attribute's real data type.|
|advertisement_type|[EpicSessionAttributeAdvertisementType](sessions#epicsessionattributeadvertisementtype)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsSendInviteCallbackInfo

Result of [eos_sessions_send_invite](sessions#eos_sessions_send_invite).

This struct is referenced by the following functions:

* [eos_sessions_send_invite](sessions#eos_sessions_send_invite)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsRejectInviteCallbackInfo

Result of [eos_sessions_reject_invite](sessions#eos_sessions_reject_invite).

This struct is referenced by the following functions:

* [eos_sessions_reject_invite](sessions#eos_sessions_reject_invite)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsQueryInvitesCallbackInfo

Result of [eos_sessions_query_invites](sessions#eos_sessions_query_invites).

This struct is referenced by the following functions:

* [eos_sessions_query_invites](sessions#eos_sessions_query_invites)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsSessionInviteRejectedCallbackInfo

Fired by [eos_sessions_add_notify_session_invite_rejected](sessions#eos_sessions_add_notify_session_invite_rejected).

This struct is referenced by the following functions:

* [eos_sessions_add_notify_session_invite_rejected](sessions#eos_sessions_add_notify_session_invite_rejected)

<br>

|Member|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsLeaveSessionRequestedCallbackInfo

Fired by [eos_sessions_add_notify_leave_session_requested](sessions#eos_sessions_add_notify_leave_session_requested).

This struct is referenced by the following functions:

* [eos_sessions_add_notify_leave_session_requested](sessions#eos_sessions_add_notify_leave_session_requested)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|session_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSessionsSendSessionNativeInviteRequestedCallbackInfo

Fired by [eos_sessions_add_notify_send_session_native_invite_requested](sessions#eos_sessions_add_notify_send_session_native_invite_requested).

This struct is referenced by the following functions:

* [eos_sessions_add_notify_send_session_native_invite_requested](sessions#eos_sessions_add_notify_send_session_native_invite_requested)

<br>

|Member|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass to [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) once handled.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---
