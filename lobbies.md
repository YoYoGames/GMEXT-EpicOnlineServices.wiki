<a id="top"></a>

# **Lobbies**

**Epic Online Services Interface:** [Lobby Interface](https://dev.epicgames.com/docs/game-services/eos-lobby-interface)

A lobby is a small, mutable group of players (with attributes, per-member attributes, invites, and an
optional managed [RTC](rtc) voice room) that exists before or alongside actual gameplay - e.g. a
party/pre-game staging area. For matchmaking large numbers of dedicated-server-backed players, see
[Sessions](sessions) instead.

## Functions

Provided functions:

* [eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby)
* [eos_lobby_destroy_lobby](lobbies#eos_lobby_destroy_lobby)
* [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby)
* [eos_lobby_leave_lobby](lobbies#eos_lobby_leave_lobby)
* [eos_lobby_update_lobby_modification](lobbies#eos_lobby_update_lobby_modification)
* [eos_lobby_lobby_modification_release](lobbies#eos_lobby_lobby_modification_release)
* [eos_lobby_update_lobby](lobbies#eos_lobby_update_lobby)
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
* [eos_lobby_promote_member](lobbies#eos_lobby_promote_member)
* [eos_lobby_kick_member](lobbies#eos_lobby_kick_member)
* [eos_lobby_create_lobby_search](lobbies#eos_lobby_create_lobby_search)
* [eos_lobby_lobby_search_release](lobbies#eos_lobby_lobby_search_release)
* [eos_lobby_lobby_search_set_lobby_id](lobbies#eos_lobby_lobby_search_set_lobby_id)
* [eos_lobby_lobby_search_set_target_user_id](lobbies#eos_lobby_lobby_search_set_target_user_id)
* [eos_lobby_lobby_search_set_parameter_string](lobbies#eos_lobby_lobby_search_set_parameter_string)
* [eos_lobby_lobby_search_set_parameter_bool](lobbies#eos_lobby_lobby_search_set_parameter_bool)
* [eos_lobby_lobby_search_set_parameter_double](lobbies#eos_lobby_lobby_search_set_parameter_double)
* [eos_lobby_lobby_search_remove_parameter](lobbies#eos_lobby_lobby_search_remove_parameter)
* [eos_lobby_lobby_search_set_max_results](lobbies#eos_lobby_lobby_search_set_max_results)
* [eos_lobby_lobby_search_find](lobbies#eos_lobby_lobby_search_find)
* [eos_lobby_lobby_search_get_search_result_count](lobbies#eos_lobby_lobby_search_get_search_result_count)
* [eos_lobby_lobby_search_copy_search_result_by_index](lobbies#eos_lobby_lobby_search_copy_search_result_by_index)
* [eos_lobby_details_release](lobbies#eos_lobby_details_release)
* [eos_lobby_copy_lobby_details_handle](lobbies#eos_lobby_copy_lobby_details_handle)
* [eos_lobby_copy_lobby_details_handle_by_invite_id](lobbies#eos_lobby_copy_lobby_details_handle_by_invite_id)
* [eos_lobby_copy_lobby_details_handle_by_ui_event_id](lobbies#eos_lobby_copy_lobby_details_handle_by_ui_event_id)
* [eos_lobby_details_copy_info](lobbies#eos_lobby_details_copy_info)
* [eos_lobby_details_get_member_count](lobbies#eos_lobby_details_get_member_count)
* [eos_lobby_details_get_member_by_index](lobbies#eos_lobby_details_get_member_by_index)
* [eos_lobby_details_get_lobby_owner](lobbies#eos_lobby_details_get_lobby_owner)
* [eos_lobby_add_notify_lobby_update_received](lobbies#eos_lobby_add_notify_lobby_update_received)
* [eos_lobby_remove_notify_lobby_update_received](lobbies#eos_lobby_remove_notify_lobby_update_received)
* [eos_lobby_add_notify_lobby_member_update_received](lobbies#eos_lobby_add_notify_lobby_member_update_received)
* [eos_lobby_remove_notify_lobby_member_update_received](lobbies#eos_lobby_remove_notify_lobby_member_update_received)
* [eos_lobby_add_notify_lobby_member_status_received](lobbies#eos_lobby_add_notify_lobby_member_status_received)
* [eos_lobby_remove_notify_lobby_member_status_received](lobbies#eos_lobby_remove_notify_lobby_member_status_received)
* [eos_lobby_add_notify_join_lobby_accepted](lobbies#eos_lobby_add_notify_join_lobby_accepted)
* [eos_lobby_remove_notify_join_lobby_accepted](lobbies#eos_lobby_remove_notify_join_lobby_accepted)
* [eos_lobby_add_notify_leave_lobby_requested](lobbies#eos_lobby_add_notify_leave_lobby_requested)
* [eos_lobby_remove_notify_leave_lobby_requested](lobbies#eos_lobby_remove_notify_leave_lobby_requested)
* [eos_lobby_add_notify_send_lobby_native_invite_requested](lobbies#eos_lobby_add_notify_send_lobby_native_invite_requested)
* [eos_lobby_remove_notify_send_lobby_native_invite_requested](lobbies#eos_lobby_remove_notify_send_lobby_native_invite_requested)
* [eos_lobby_get_rtc_room_name](lobbies#eos_lobby_get_rtc_room_name)
* [eos_lobby_add_notify_rtc_room_connection_changed](lobbies#eos_lobby_add_notify_rtc_room_connection_changed)
* [eos_lobby_remove_notify_rtc_room_connection_changed](lobbies#eos_lobby_remove_notify_rtc_room_connection_changed)
* [eos_lobby_details_get_attribute_count](lobbies#eos_lobby_details_get_attribute_count)
* [eos_lobby_details_copy_attribute_by_index](lobbies#eos_lobby_details_copy_attribute_by_index)
* [eos_lobby_details_copy_attribute_by_key](lobbies#eos_lobby_details_copy_attribute_by_key)
* [eos_lobby_details_get_member_attribute_count](lobbies#eos_lobby_details_get_member_attribute_count)
* [eos_lobby_details_copy_member_attribute_by_index](lobbies#eos_lobby_details_copy_member_attribute_by_index)
* [eos_lobby_details_copy_member_attribute_by_key](lobbies#eos_lobby_details_copy_member_attribute_by_key)
* [eos_lobby_details_copy_member_info](lobbies#eos_lobby_details_copy_member_info)
* [eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id)
* [eos_lobby_hard_mute_member](lobbies#eos_lobby_hard_mute_member)
* [eos_lobby_send_invite](lobbies#eos_lobby_send_invite)
* [eos_lobby_reject_invite](lobbies#eos_lobby_reject_invite)
* [eos_lobby_query_invites](lobbies#eos_lobby_query_invites)
* [eos_lobby_get_invite_count](lobbies#eos_lobby_get_invite_count)
* [eos_lobby_get_invite_id_by_index](lobbies#eos_lobby_get_invite_id_by_index)
* [eos_lobby_add_notify_lobby_invite_received](lobbies#eos_lobby_add_notify_lobby_invite_received)
* [eos_lobby_remove_notify_lobby_invite_received](lobbies#eos_lobby_remove_notify_lobby_invite_received)
* [eos_lobby_add_notify_lobby_invite_accepted](lobbies#eos_lobby_add_notify_lobby_invite_accepted)
* [eos_lobby_remove_notify_lobby_invite_accepted](lobbies#eos_lobby_remove_notify_lobby_invite_accepted)
* [eos_lobby_add_notify_lobby_invite_rejected](lobbies#eos_lobby_add_notify_lobby_invite_rejected)
* [eos_lobby_remove_notify_lobby_invite_rejected](lobbies#eos_lobby_remove_notify_lobby_invite_rejected)

## Constants

These are the constants used by this API:

* [EpicLobbyPermissionLevel](lobbies#epiclobbypermissionlevel)
* [EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)
* [EpicLobbyMemberStatus](lobbies#epiclobbymemberstatus)
* [EpicLobbyRTCRoomJoinActionType](lobbies#epiclobbyrtcroomjoinactiontype)

## Structs

These are the structs used by this API:

* [EpicLobbyCreateLobbyOptions](lobbies#epiclobbycreatelobbyoptions)
* [EpicLobbyCreateLobbyCallbackInfo](lobbies#epiclobbycreatelobbycallbackinfo)
* [EpicLobbyDestroyLobbyCallbackInfo](lobbies#epiclobbydestroylobbycallbackinfo)
* [EpicLobbyJoinLobbyOptions](lobbies#epiclobbyjoinlobbyoptions)
* [EpicLobbyJoinLobbyCallbackInfo](lobbies#epiclobbyjoinlobbycallbackinfo)
* [EpicLobbyLeaveLobbyCallbackInfo](lobbies#epiclobbyleavelobbycallbackinfo)
* [EpicLobbyUpdateLobbyCallbackInfo](lobbies#epiclobbyupdatelobbycallbackinfo)
* [EpicLobbyPromoteMemberOptions](lobbies#epiclobbypromotememberoptions)
* [EpicLobbyPromoteMemberCallbackInfo](lobbies#epiclobbypromotemembercallbackinfo)
* [EpicLobbyKickMemberOptions](lobbies#epiclobbykickmemberoptions)
* [EpicLobbyKickMemberCallbackInfo](lobbies#epiclobbykickmembercallbackinfo)
* [EpicLobbyModificationAddAttributeOptions](lobbies#epiclobbymodificationaddattributeoptions)
* [EpicLobbyModificationAddMemberAttributeOptions](lobbies#epiclobbymodificationaddmemberattributeoptions)
* [EpicLobbySearchFindCallbackInfo](lobbies#epiclobbysearchfindcallbackinfo)
* [EpicLobbySearchSetParameterOptions](lobbies#epiclobbysearchsetparameteroptions)
* [EpicLobbySearchRemoveParameterOptions](lobbies#epiclobbysearchremoveparameteroptions)
* [EpicLobbyDetailsInfo](lobbies#epiclobbydetailsinfo)
* [EpicLobbyLobbyUpdateReceivedCallbackInfo](lobbies#epiclobbylobbyupdatereceivedcallbackinfo)
* [EpicLobbyLobbyMemberUpdateReceivedCallbackInfo](lobbies#epiclobbylobbymemberupdatereceivedcallbackinfo)
* [EpicLobbyLobbyMemberStatusReceivedCallbackInfo](lobbies#epiclobbylobbymemberstatusreceivedcallbackinfo)
* [EpicLobbyJoinLobbyAcceptedCallbackInfo](lobbies#epiclobbyjoinlobbyacceptedcallbackinfo)
* [EpicLobbyLeaveLobbyRequestedCallbackInfo](lobbies#epiclobbyleavelobbyrequestedcallbackinfo)
* [EpicLobbySendLobbyNativeInviteRequestedCallbackInfo](lobbies#epiclobbysendlobbynativeinviterequestedcallbackinfo)
* [EpicLobbyRTCRoomConnectionChangedCallbackInfo](lobbies#epiclobbyrtcroomconnectionchangedcallbackinfo)
* [EpicLobbyDetailsAttribute](lobbies#epiclobbydetailsattribute)
* [EpicLobbyDetailsMemberInfo](lobbies#epiclobbydetailsmemberinfo)
* [EpicLobbyJoinLobbyByIdOptions](lobbies#epiclobbyjoinlobbybyidoptions)
* [EpicLobbyJoinLobbyByIdCallbackInfo](lobbies#epiclobbyjoinlobbybyidcallbackinfo)
* [EpicLobbyHardMuteMemberOptions](lobbies#epiclobbyhardmutememberoptions)
* [EpicLobbyHardMuteMemberCallbackInfo](lobbies#epiclobbyhardmutemembercallbackinfo)
* [EpicLobbySendInviteOptions](lobbies#epiclobbysendinviteoptions)
* [EpicLobbySendInviteCallbackInfo](lobbies#epiclobbysendinvitecallbackinfo)
* [EpicLobbyRejectInviteCallbackInfo](lobbies#epiclobbyrejectinvitecallbackinfo)
* [EpicLobbyQueryInvitesCallbackInfo](lobbies#epiclobbyqueryinvitescallbackinfo)
* [EpicLobbyLobbyInviteReceivedCallbackInfo](lobbies#epiclobbylobbyinvitereceivedcallbackinfo)
* [EpicLobbyLobbyInviteAcceptedCallbackInfo](lobbies#epiclobbylobbyinviteacceptedcallbackinfo)
* [EpicLobbyLobbyInviteRejectedCallbackInfo](lobbies#epiclobbylobbyinviterejectedcallbackinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_create_lobby

**Epic Online Services Function:** [EOS_Lobby_CreateLobby](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-create-lobby)

Creates a new lobby owned by the calling local user, with settings taken from `options`. The lobby is created empty (only the local user is a member) - invite or have other players join it via [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby)/[eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id).

> [!NOTE]
>
>  `bucket_id` is required. It's an arbitrary string used to group/filter lobbies, e.g. `"<region>:<mode>"`.

> [!NOTE]
>
>  When `enable_rtc_room` is `true`, the SDK also creates a managed voice room for the lobby - see [eos_lobby_get_rtc_room_name](lobbies#eos_lobby_get_rtc_room_name) and [RTC](rtc).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_create_lobby(options, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[EpicLobbyCreateLobbyOptions](lobbies#epiclobbycreatelobbyoptions)|Settings for the new lobby.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the create attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyCreateLobbyCallbackInfo](lobbies#epiclobbycreatelobbycallbackinfo)||

<br>

**Example:**

```gml
var _options = {
    local_user_id: global.local_user_id,
    max_lobby_members: 4,
    permission_level: EpicLobbyPermissionLevel.PublicAdvertised,
    presence_enabled: true,
    allow_invites: true,
    bucket_id: "eu:deathmatch",
    disable_host_migration: false,
    enable_rtc_room: true,
    enable_join_by_id: true,
    rejoin_after_kick_requires_invite: false
};

eos_lobby_create_lobby(_options, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message($"Lobby created: {_result.lobby_id}");
    }
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_destroy_lobby

**Epic Online Services Function:** [EOS_Lobby_DestroyLobby](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-destroy-lobby)

Destroys a lobby given its ID. Only the lobby owner may destroy it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_destroy_lobby(lobby_id, local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The lobby to destroy.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the lobby owner requesting the destroy.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the destroy attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyDestroyLobbyCallbackInfo](lobbies#epiclobbydestroylobbycallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_join_lobby

**Epic Online Services Function:** [EOS_Lobby_JoinLobby](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-join-lobby)

Joins a lobby using a lobby details handle previously obtained via [eos_lobby_copy_lobby_details_handle](lobbies#eos_lobby_copy_lobby_details_handle), [eos_lobby_copy_lobby_details_handle_by_invite_id](lobbies#eos_lobby_copy_lobby_details_handle_by_invite_id), or [eos_lobby_copy_lobby_details_handle_by_ui_event_id](lobbies#eos_lobby_copy_lobby_details_handle_by_ui_event_id).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_join_lobby(options, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[EpicLobbyJoinLobbyOptions](lobbies#epiclobbyjoinlobbyoptions)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the join attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyJoinLobbyCallbackInfo](lobbies#epiclobbyjoinlobbycallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_leave_lobby

**Epic Online Services Function:** [EOS_Lobby_LeaveLobby](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-leave-lobby)

Leaves a lobby the local user is currently a member of. If the local user is the owner, ownership migrates to another member (unless `disable_host_migration` was set on creation).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_leave_lobby(lobby_id, local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the leave attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLeaveLobbyCallbackInfo](lobbies#epiclobbyleavelobbycallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_update_lobby_modification

**Epic Online Services Function:** [EOS_Lobby_UpdateLobbyModification](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-update-lobby-modification)

Creates a lobby modification handle, used to stage changes (permission level, max members, attributes, member attributes, ...) before applying them in one call to [eos_lobby_update_lobby](lobbies#eos_lobby_update_lobby). Release the handle with [eos_lobby_lobby_modification_release](lobbies#eos_lobby_lobby_modification_release) once you're done with it, whether or not you applied it.

<br>

**Syntax:**

> ```gml
> eos_lobby_update_lobby_modification(lobby_id, local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A modification handle ID, or `0` on failure.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_release

**Epic Online Services Function:** [EOS_LobbyModification_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-release)

Releases a lobby modification handle created by [eos_lobby_update_lobby_modification](lobbies#eos_lobby_update_lobby_modification).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_release(modification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_update_lobby

**Epic Online Services Function:** [EOS_Lobby_UpdateLobby](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-update-lobby)

Applies a staged modification (built with the `eos_lobby_lobby_modification_*` functions below) to the live lobby.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_update_lobby(lobby_id, modification_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_update_lobby_modification](lobbies#eos_lobby_update_lobby_modification).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the update attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyUpdateLobbyCallbackInfo](lobbies#epiclobbyupdatelobbycallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_set_permission_level

**Epic Online Services Function:** [EOS_LobbyModification_SetPermissionLevel](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-set-permission-level)

Stages a new [EpicLobbyPermissionLevel](lobbies#epiclobbypermissionlevel) on a modification handle.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_set_permission_level(modification_id, permission_level)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|permission_level|[EpicLobbyPermissionLevel](lobbies#epiclobbypermissionlevel)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_set_max_members

**Epic Online Services Function:** [EOS_LobbyModification_SetMaxMembers](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-set-max-members)

Stages a new member limit on a modification handle. Cannot be set below the current member count.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_set_max_members(modification_id, max_members)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|max_members|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_set_bucket_id

**Epic Online Services Function:** [EOS_LobbyModification_SetBucketId](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-set-bucket-id)

Stages a new bucket ID on a modification handle.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_set_bucket_id(modification_id, bucket_id)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_set_invites_allowed

**Epic Online Services Function:** [EOS_LobbyModification_SetInvitesAllowed](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-set-invites-allowed)

Stages whether invites can currently be sent to this lobby.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_set_invites_allowed(modification_id, invites_allowed)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|invites_allowed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_add_attribute_string

**Epic Online Services Function:** [EOS_LobbyModification_AddAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-add-attribute)

Stages a string lobby attribute (key/value pair visible to the whole lobby or just members, depending on `visibility`). Lobby attributes can be searched on via [eos_lobby_lobby_search_set_parameter_string](lobbies#eos_lobby_lobby_search_set_parameter_string).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_add_attribute_string(modification_id, key, value, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_add_attribute_bool

**Epic Online Services Function:** [EOS_LobbyModification_AddAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-add-attribute)

Bool-valued variant of [eos_lobby_lobby_modification_add_attribute_string](lobbies#eos_lobby_lobby_modification_add_attribute_string).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_add_attribute_bool(modification_id, key, value, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_add_attribute_double

**Epic Online Services Function:** [EOS_LobbyModification_AddAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-add-attribute)

Numeric-valued variant of [eos_lobby_lobby_modification_add_attribute_string](lobbies#eos_lobby_lobby_modification_add_attribute_string).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_add_attribute_double(modification_id, key, value, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_remove_attribute

**Epic Online Services Function:** [EOS_LobbyModification_RemoveAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-remove-attribute)

Stages removal of a lobby attribute added by one of the `add_attribute_*` functions above.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_remove_attribute(modification_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_add_member_attribute_string

**Epic Online Services Function:** [EOS_LobbyModification_AddMemberAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-add-member-attribute)

Stages a string attribute on the *local user's own membership record* within the lobby (e.g. team, ready state). Only members may set their own member attributes.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_add_member_attribute_string(modification_id, key, value, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_add_member_attribute_bool

**Epic Online Services Function:** [EOS_LobbyModification_AddMemberAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-add-member-attribute)

Bool-valued variant of [eos_lobby_lobby_modification_add_member_attribute_string](lobbies#eos_lobby_lobby_modification_add_member_attribute_string).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_add_member_attribute_bool(modification_id, key, value, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_add_member_attribute_double

**Epic Online Services Function:** [EOS_LobbyModification_AddMemberAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-add-member-attribute)

Numeric-valued variant of [eos_lobby_lobby_modification_add_member_attribute_string](lobbies#eos_lobby_lobby_modification_add_member_attribute_string).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_add_member_attribute_double(modification_id, key, value, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_modification_remove_member_attribute

**Epic Online Services Function:** [EOS_LobbyModification_RemoveMemberAttribute](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-modification-remove-member-attribute)

Stages removal of a member attribute added by one of the `add_member_attribute_*` functions above.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_modification_remove_member_attribute(modification_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_promote_member

**Epic Online Services Function:** [EOS_Lobby_PromoteMember](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-promote-member)

Promotes another lobby member to be the new lobby owner. Only the current owner may call this.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_promote_member(options, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[EpicLobbyPromoteMemberOptions](lobbies#epiclobbypromotememberoptions)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the promote attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyPromoteMemberCallbackInfo](lobbies#epiclobbypromotemembercallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_kick_member

**Epic Online Services Function:** [EOS_Lobby_KickMember](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-kick-member)

Removes another member from the lobby. Only the current owner may call this.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_kick_member(options, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[EpicLobbyKickMemberOptions](lobbies#epiclobbykickmemberoptions)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the kick attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyKickMemberCallbackInfo](lobbies#epiclobbykickmembercallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_create_lobby_search

**Epic Online Services Function:** [EOS_Lobby_CreateLobbySearch](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-create-lobby-search)

Creates a lobby search handle. Configure it with the `eos_lobby_lobby_search_*` functions below, then run it with [eos_lobby_lobby_search_find](lobbies#eos_lobby_lobby_search_find). Release it with [eos_lobby_lobby_search_release](lobbies#eos_lobby_lobby_search_release) once you're done.

<br>

**Syntax:**

> ```gml
> eos_lobby_create_lobby_search(max_results)
> ```

|Argument|Type|Description|
|----|----|----|
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Maximum number of results the search should return.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A search handle ID, or `0` on failure.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_release

**Epic Online Services Function:** [EOS_LobbySearch_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-release)

Releases a lobby search handle created by [eos_lobby_create_lobby_search](lobbies#eos_lobby_create_lobby_search).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_release(search_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_set_lobby_id

**Epic Online Services Function:** [EOS_LobbySearch_SetLobbyId](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-set-lobby-id)

Configures the search to look up one specific lobby by ID, instead of searching by attribute parameters.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_set_lobby_id(search_id, lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_set_target_user_id

**Epic Online Services Function:** [EOS_LobbySearch_SetTargetUserId](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-set-target-user-id)

Configures the search to look up the lobby a specific user is presence-sharing/currently in, instead of searching by attribute parameters.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_set_target_user_id(search_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_set_parameter_string

**Epic Online Services Function:** [EOS_LobbySearch_SetParameter](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-set-parameter)

Adds a string attribute search filter (`key` `comparison_op` `value`) to the search. Only matches lobby attributes added with visibility `EpicLobbyAttributeVisibility.Public`.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_set_parameter_string(search_id, key, value, comparison_op)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|comparison_op|[EpicComparisonOp](general#epiccomparisonop)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_set_parameter_bool

**Epic Online Services Function:** [EOS_LobbySearch_SetParameter](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-set-parameter)

Bool-valued variant of [eos_lobby_lobby_search_set_parameter_string](lobbies#eos_lobby_lobby_search_set_parameter_string).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_set_parameter_bool(search_id, key, value, comparison_op)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|comparison_op|[EpicComparisonOp](general#epiccomparisonop)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_set_parameter_double

**Epic Online Services Function:** [EOS_LobbySearch_SetParameter](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-set-parameter)

Numeric-valued variant of [eos_lobby_lobby_search_set_parameter_string](lobbies#eos_lobby_lobby_search_set_parameter_string).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_set_parameter_double(search_id, key, value, comparison_op)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|comparison_op|[EpicComparisonOp](general#epiccomparisonop)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_remove_parameter

**Epic Online Services Function:** [EOS_LobbySearch_RemoveParameter](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-remove-parameter)

Removes a previously added search parameter matching `options.key`/`options.comparison_op`.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_remove_parameter(search_id, options)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|options|[EpicLobbySearchRemoveParameterOptions](lobbies#epiclobbysearchremoveparameteroptions)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_set_max_results

**Epic Online Services Function:** [EOS_LobbySearch_SetMaxResults](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-set-max-results)

Overrides the max-results limit given to [eos_lobby_create_lobby_search](lobbies#eos_lobby_create_lobby_search).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_set_max_results(search_id, max_results)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_find

**Epic Online Services Function:** [EOS_LobbySearch_Find](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-find)

Executes the configured search. Read results afterward with [eos_lobby_lobby_search_get_search_result_count](lobbies#eos_lobby_lobby_search_get_search_result_count) and [eos_lobby_lobby_search_copy_search_result_by_index](lobbies#eos_lobby_lobby_search_copy_search_result_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_find(search_id, local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID performing the search.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the search finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbySearchFindCallbackInfo](lobbies#epiclobbysearchfindcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_get_search_result_count

**Epic Online Services Function:** [EOS_LobbySearch_GetSearchResultCount](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-get-search-result-count)

Returns the number of lobbies found by the last [eos_lobby_lobby_search_find](lobbies#eos_lobby_lobby_search_find) call.

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_get_search_result_count(search_id)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_lobby_search_copy_search_result_by_index

**Epic Online Services Function:** [EOS_LobbySearch_CopySearchResultByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-search-copy-search-result-by-index)

Gets a lobby details handle for a search result. Release it with [eos_lobby_details_release](lobbies#eos_lobby_details_release) once you're done reading it (e.g. after passing it to [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby)).

<br>

**Syntax:**

> ```gml
> eos_lobby_lobby_search_copy_search_result_by_index(search_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|search_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Zero-based, must be less than [eos_lobby_lobby_search_get_search_result_count](lobbies#eos_lobby_lobby_search_get_search_result_count)'s return value.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A lobby details handle ID.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_release

**Epic Online Services Function:** [EOS_LobbyDetails_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-release)

Releases a lobby details handle obtained from [eos_lobby_lobby_search_copy_search_result_by_index](lobbies#eos_lobby_lobby_search_copy_search_result_by_index), [eos_lobby_copy_lobby_details_handle](lobbies#eos_lobby_copy_lobby_details_handle), [eos_lobby_copy_lobby_details_handle_by_invite_id](lobbies#eos_lobby_copy_lobby_details_handle_by_invite_id), or [eos_lobby_copy_lobby_details_handle_by_ui_event_id](lobbies#eos_lobby_copy_lobby_details_handle_by_ui_event_id).

<br>

**Syntax:**

> ```gml
> eos_lobby_details_release(lobby_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_copy_lobby_details_handle

**Epic Online Services Function:** [EOS_Lobby_CopyLobbyDetailsHandle](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-copy-lobby-details-handle)

Gets a lobby details handle for a lobby the local user is already a member of.

<br>

**Syntax:**

> ```gml
> eos_lobby_copy_lobby_details_handle(lobby_id, local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A lobby details handle ID, or `0` on failure.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_copy_lobby_details_handle_by_invite_id

**Epic Online Services Function:** [EOS_Lobby_CopyLobbyDetailsHandleByInviteId](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-copy-lobby-details-handle-by-invite-id)

Gets a lobby details handle from an invite ID (e.g. one received via the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) of [eos_lobby_add_notify_lobby_invite_received](lobbies#eos_lobby_add_notify_lobby_invite_received)).

<br>

**Syntax:**

> ```gml
> eos_lobby_copy_lobby_details_handle_by_invite_id(invite_id)
> ```

|Argument|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A lobby details handle ID, or `0` on failure.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_copy_lobby_details_handle_by_ui_event_id

**Epic Online Services Function:** [EOS_Lobby_CopyLobbyDetailsHandleByUiEventId](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-copy-lobby-details-handle-by-ui-event-id)

Gets a lobby details handle from a `ui_event_id`, as received via the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) of [eos_lobby_add_notify_join_lobby_accepted](lobbies#eos_lobby_add_notify_join_lobby_accepted) (the user accepted a join request from the social overlay). Pass the resulting handle to [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby).

<br>

**Syntax:**

> ```gml
> eos_lobby_copy_lobby_details_handle_by_ui_event_id(ui_event_id)
> ```

|Argument|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A lobby details handle ID, or `0` on failure.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_copy_info

**Epic Online Services Function:** [EOS_LobbyDetails_CopyInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-copy-info)

Copies the general info of a lobby details handle.

<br>

**Syntax:**

> ```gml
> eos_lobby_details_copy_info(lobby_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [EpicLobbyDetailsInfo](lobbies#epiclobbydetailsinfo)

`undefined` if `lobby_details_id` is not a valid handle.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_get_member_count

**Epic Online Services Function:** [EOS_LobbyDetails_GetMemberCount](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-get-member-count)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_get_member_count(lobby_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_get_member_by_index

**Epic Online Services Function:** [EOS_LobbyDetails_GetMemberByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-get-member-by-index)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_get_member_by_index(lobby_details_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Zero-based, must be less than [eos_lobby_details_get_member_count](lobbies#eos_lobby_details_get_member_count)'s return value.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The member's Product User ID.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_get_lobby_owner

**Epic Online Services Function:** [EOS_LobbyDetails_GetLobbyOwner](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-get-lobby-owner)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_get_lobby_owner(lobby_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The owner's Product User ID.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_lobby_update_received

**Epic Online Services Function:** [EOS_Lobby_AddNotifyLobbyUpdateReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-lobby-update-received)

Registers to be notified whenever the top-level settings of a lobby the local user belongs to change (permission level, max members, attributes, ...). Call [eos_lobby_remove_notify_lobby_update_received](lobbies#eos_lobby_remove_notify_lobby_update_received) when you no longer want notifications.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_lobby_update_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, used to unregister later, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a subscribed lobby's settings change (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLobbyUpdateReceivedCallbackInfo](lobbies#epiclobbylobbyupdatereceivedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_lobby_update_received

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyLobbyUpdateReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-lobby-update-received)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_lobby_update_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_lobby_update_received](lobbies#eos_lobby_add_notify_lobby_update_received).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_lobby_member_update_received

**Epic Online Services Function:** [EOS_Lobby_AddNotifyLobbyMemberUpdateReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-lobby-member-update-received)

Registers to be notified whenever a member's attributes change in a lobby the local user belongs to.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_lobby_member_update_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a member's attributes change (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLobbyMemberUpdateReceivedCallbackInfo](lobbies#epiclobbylobbymemberupdatereceivedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_lobby_member_update_received

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyLobbyMemberUpdateReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-lobby-member-update-received)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_lobby_member_update_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_lobby_member_update_received](lobbies#eos_lobby_add_notify_lobby_member_update_received).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_lobby_member_status_received

**Epic Online Services Function:** [EOS_Lobby_AddNotifyLobbyMemberStatusReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-lobby-member-status-received)

Registers to be notified whenever a member's status changes (joined, left, disconnected, kicked, promoted, or the lobby closed) in a lobby the local user belongs to.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_lobby_member_status_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a member's status changes (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLobbyMemberStatusReceivedCallbackInfo](lobbies#epiclobbylobbymemberstatusreceivedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_lobby_member_status_received

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyLobbyMemberStatusReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-lobby-member-status-received)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_lobby_member_status_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_lobby_member_status_received](lobbies#eos_lobby_add_notify_lobby_member_status_received).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_join_lobby_accepted

**Epic Online Services Function:** [EOS_Lobby_AddNotifyJoinLobbyAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-join-lobby-accepted)

Registers to be notified when the local user accepts an invite to join a lobby from the Epic Games/social overlay (as opposed to accepting it in-game). Not tied to any single lobby, so it takes no `local_user_id` parameter.

> [!NOTE]
>
>  On receiving this, call [eos_lobby_copy_lobby_details_handle_by_ui_event_id](lobbies#eos_lobby_copy_lobby_details_handle_by_ui_event_id) with the callback's `ui_event_id`, then [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby) with the resulting handle to actually join.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_join_lobby_accepted(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time the user accepts an overlay join-lobby invite (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyJoinLobbyAcceptedCallbackInfo](lobbies#epiclobbyjoinlobbyacceptedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_join_lobby_accepted

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyJoinLobbyAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-join-lobby-accepted)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_join_lobby_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_join_lobby_accepted](lobbies#eos_lobby_add_notify_join_lobby_accepted).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_leave_lobby_requested

**Epic Online Services Function:** [EOS_Lobby_AddNotifyLeaveLobbyRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-leave-lobby-requested)

Registers to be notified when the platform's native UI (e.g. a console's system UI) requests that the local user leave a lobby.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_leave_lobby_requested(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a leave is requested (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLeaveLobbyRequestedCallbackInfo](lobbies#epiclobbyleavelobbyrequestedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_leave_lobby_requested

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyLeaveLobbyRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-leave-lobby-requested)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_leave_lobby_requested(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_leave_lobby_requested](lobbies#eos_lobby_add_notify_leave_lobby_requested).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_send_lobby_native_invite_requested

**Epic Online Services Function:** [EOS_Lobby_AddNotifySendLobbyNativeInviteRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-send-lobby-native-invite-requested)

Registers to be notified when the platform's native social UI requests that the local user invite someone to a lobby (e.g. inviting a console friend who isn't cross-platform-linked yet).

> [!WARNING]
>
>  After handling this callback you MUST call [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) with the callback's `ui_event_id`, or the native UI will hang.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_send_lobby_native_invite_requested(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a native invite is requested (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbySendLobbyNativeInviteRequestedCallbackInfo](lobbies#epiclobbysendlobbynativeinviterequestedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_send_lobby_native_invite_requested

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifySendLobbyNativeInviteRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-send-lobby-native-invite-requested)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_send_lobby_native_invite_requested(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_send_lobby_native_invite_requested](lobbies#eos_lobby_add_notify_send_lobby_native_invite_requested).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_get_rtc_room_name

**Epic Online Services Function:** [EOS_Lobby_GetRTCRoomName](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-get-rtc-room-name)

Gets the name of the managed [RTC](rtc) voice room tied to a lobby created with `enable_rtc_room` set. Use this name with the RTC-room notify functions below and with [RTC](rtc)'s own functions.

<br>

**Syntax:**

> ```gml
> eos_lobby_get_rtc_room_name(local_user_id, lobby_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

Empty string if the lobby has no RTC room.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_rtc_room_connection_changed

**Epic Online Services Function:** [EOS_Lobby_AddNotifyRTCRoomConnectionChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-rtc-room-connection-changed)

Registers to be notified when the local user's connection state to a lobby-managed RTC room changes. This is the correct way to track RTC connection status for a lobby room - [eos_rtc_add_notify_disconnected](rtc#eos_rtc_add_notify_disconnected) always reports `0` for lobby-managed rooms.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_rtc_room_connection_changed(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time the RTC room connection state changes (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyRTCRoomConnectionChangedCallbackInfo](lobbies#epiclobbyrtcroomconnectionchangedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_rtc_room_connection_changed

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyRTCRoomConnectionChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-rtc-room-connection-changed)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_rtc_room_connection_changed(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_rtc_room_connection_changed](lobbies#eos_lobby_add_notify_rtc_room_connection_changed).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_get_attribute_count

**Epic Online Services Function:** [EOS_LobbyDetails_GetAttributeCount](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-get-attribute-count)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_get_attribute_count(lobby_details_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_copy_attribute_by_index

**Epic Online Services Function:** [EOS_LobbyDetails_CopyAttributeByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-copy-attribute-by-index)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_copy_attribute_by_index(lobby_details_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Zero-based, must be less than [eos_lobby_details_get_attribute_count](lobbies#eos_lobby_details_get_attribute_count)'s return value.|

<br>

**Returns:**

> [EpicLobbyDetailsAttribute](lobbies#epiclobbydetailsattribute)

`undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_copy_attribute_by_key

**Epic Online Services Function:** [EOS_LobbyDetails_CopyAttributeByKey](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-copy-attribute-by-key)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_copy_attribute_by_key(lobby_details_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicLobbyDetailsAttribute](lobbies#epiclobbydetailsattribute)

`undefined` if no attribute with that key exists.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_get_member_attribute_count

**Epic Online Services Function:** [EOS_LobbyDetails_GetMemberAttributeCount](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-get-member-attribute-count)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_get_member_attribute_count(lobby_details_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_copy_member_attribute_by_index

**Epic Online Services Function:** [EOS_LobbyDetails_CopyMemberAttributeByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-copy-member-attribute-by-index)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_copy_member_attribute_by_index(lobby_details_id, target_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Zero-based, must be less than [eos_lobby_details_get_member_attribute_count](lobbies#eos_lobby_details_get_member_attribute_count)'s return value.|

<br>

**Returns:**

> [EpicLobbyDetailsAttribute](lobbies#epiclobbydetailsattribute)

`undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_copy_member_attribute_by_key

**Epic Online Services Function:** [EOS_LobbyDetails_CopyMemberAttributeByKey](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-copy-member-attribute-by-key)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_copy_member_attribute_by_key(lobby_details_id, target_user_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicLobbyDetailsAttribute](lobbies#epiclobbydetailsattribute)

`undefined` if no attribute with that key exists.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_details_copy_member_info

**Epic Online Services Function:** [EOS_LobbyDetails_CopyMemberInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-details-copy-member-info)

<br>

**Syntax:**

> ```gml
> eos_lobby_details_copy_member_info(lobby_details_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|lobby_details_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicLobbyDetailsMemberInfo](lobbies#epiclobbydetailsmemberinfo)

`undefined` if `target_user_id` is not a member.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_join_lobby_by_id

**Epic Online Services Function:** [EOS_Lobby_JoinLobbyById](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-join-lobby-by-id)

Joins a lobby directly by ID, without first obtaining a lobby details handle via search. Only works if the lobby was created with `enable_join_by_id` set.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_join_lobby_by_id(options, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[EpicLobbyJoinLobbyByIdOptions](lobbies#epiclobbyjoinlobbybyidoptions)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the join attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyJoinLobbyByIdCallbackInfo](lobbies#epiclobbyjoinlobbybyidcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_hard_mute_member

**Epic Online Services Function:** [EOS_Lobby_HardMuteMember](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-hard-mute-member)

Forcibly mutes/unmutes a member's voice in the lobby's RTC room server-side (as opposed to a purely local mute). Only the lobby owner may call this.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_hard_mute_member(options, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[EpicLobbyHardMuteMemberOptions](lobbies#epiclobbyhardmutememberoptions)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the mute attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyHardMuteMemberCallbackInfo](lobbies#epiclobbyhardmutemembercallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_send_invite

**Epic Online Services Function:** [EOS_Lobby_SendInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-send-invite)

Sends an Epic-account-to-Epic-account lobby invite to another user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_send_invite(options, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[EpicLobbySendInviteOptions](lobbies#epiclobbysendinviteoptions)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the send attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbySendInviteCallbackInfo](lobbies#epiclobbysendinvitecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_reject_invite

**Epic Online Services Function:** [EOS_Lobby_RejectInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-reject-invite)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_reject_invite(invite_id, local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the reject attempt finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyRejectInviteCallbackInfo](lobbies#epiclobbyrejectinvitecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_query_invites

**Epic Online Services Function:** [EOS_Lobby_QueryInvites](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-query-invites)

Refreshes the local cache of pending lobby invites for the local user, read afterward via [eos_lobby_get_invite_count](lobbies#eos_lobby_get_invite_count)/[eos_lobby_get_invite_id_by_index](lobbies#eos_lobby_get_invite_id_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_query_invites(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once when the query finishes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyQueryInvitesCallbackInfo](lobbies#epiclobbyqueryinvitescallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_get_invite_count

**Epic Online Services Function:** [EOS_Lobby_GetInviteCount](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-get-invite-count)

<br>

**Syntax:**

> ```gml
> eos_lobby_get_invite_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_get_invite_id_by_index

**Epic Online Services Function:** [EOS_Lobby_GetInviteIdByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-get-invite-id-by-index)

<br>

**Syntax:**

> ```gml
> eos_lobby_get_invite_id_by_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Zero-based, must be less than [eos_lobby_get_invite_count](lobbies#eos_lobby_get_invite_count)'s return value.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_lobby_invite_received

**Epic Online Services Function:** [EOS_Lobby_AddNotifyLobbyInviteReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-lobby-invite-received)

Registers to be notified whenever the local user receives a new lobby invite.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_lobby_invite_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time an invite is received (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLobbyInviteReceivedCallbackInfo](lobbies#epiclobbylobbyinvitereceivedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_lobby_invite_received

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyLobbyInviteReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-lobby-invite-received)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_lobby_invite_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_lobby_invite_received](lobbies#eos_lobby_add_notify_lobby_invite_received).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_lobby_invite_accepted

**Epic Online Services Function:** [EOS_Lobby_AddNotifyLobbyInviteAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-lobby-invite-accepted)

Registers to be notified when the local user accepts one of their own sent invites' recipient response - i.e. fires for the *inviter* when the invitee accepts via the overlay.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_lobby_invite_accepted(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a sent invite is accepted (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLobbyInviteAcceptedCallbackInfo](lobbies#epiclobbylobbyinviteacceptedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_lobby_invite_accepted

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyLobbyInviteAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-lobby-invite-accepted)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_lobby_invite_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_lobby_invite_accepted](lobbies#eos_lobby_add_notify_lobby_invite_accepted).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_add_notify_lobby_invite_rejected

**Epic Online Services Function:** [EOS_Lobby_AddNotifyLobbyInviteRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-add-notify-lobby-invite-rejected)

Registers to be notified when someone rejects an invite the local user sent.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_lobby_add_notify_lobby_invite_rejected(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)||

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a sent invite is rejected (not just once).

|Key|Type|Description|
|----|----|----|
|result|[EpicLobbyLobbyInviteRejectedCallbackInfo](lobbies#epiclobbylobbyinviterejectedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_lobby_remove_notify_lobby_invite_rejected

**Epic Online Services Function:** [EOS_Lobby_RemoveNotifyLobbyInviteRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-lobby-remove-notify-lobby-invite-rejected)

<br>

**Syntax:**

> ```gml
> eos_lobby_remove_notify_lobby_invite_rejected(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_add_notify_lobby_invite_rejected](lobbies#eos_lobby_add_notify_lobby_invite_rejected).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyPermissionLevel

**Epic Online Services Enum:** [EOS_ELobbyPermissionLevel](https://dev.epicgames.com/docs/api-ref/enums/eos-e-lobby-permission-level)

Controls who can see and join a lobby.

These constants are referenced by the following functions:

* [eos_lobby_lobby_modification_set_permission_level](lobbies#eos_lobby_lobby_modification_set_permission_level)

These constants are referenced by the following structs:

* [EpicLobbyCreateLobbyOptions](lobbies#epiclobbycreatelobbyoptions)
* [EpicLobbyDetailsInfo](lobbies#epiclobbydetailsinfo)

<br>

|Member|Description|
|----|----|
|`PublicAdvertised`|The lobby is visible to everyone and shows up in searches.|
|`JoinViaPresence`|The lobby is only joinable by users who can see the owner's presence (e.g. friends).|
|`InviteOnly`|The lobby is only joinable via a direct invite.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyAttributeVisibility

**Epic Online Services Enum:** [EOS_ELobbyAttributeVisibility](https://dev.epicgames.com/docs/api-ref/enums/eos-e-lobby-attribute-visibility)

These constants are referenced by the following functions:

* [eos_lobby_lobby_modification_add_attribute_string](lobbies#eos_lobby_lobby_modification_add_attribute_string)
* [eos_lobby_lobby_modification_add_attribute_bool](lobbies#eos_lobby_lobby_modification_add_attribute_bool)
* [eos_lobby_lobby_modification_add_attribute_double](lobbies#eos_lobby_lobby_modification_add_attribute_double)
* [eos_lobby_lobby_modification_add_member_attribute_string](lobbies#eos_lobby_lobby_modification_add_member_attribute_string)
* [eos_lobby_lobby_modification_add_member_attribute_bool](lobbies#eos_lobby_lobby_modification_add_member_attribute_bool)
* [eos_lobby_lobby_modification_add_member_attribute_double](lobbies#eos_lobby_lobby_modification_add_member_attribute_double)

These constants are referenced by the following structs:

* [EpicLobbyModificationAddAttributeOptions](lobbies#epiclobbymodificationaddattributeoptions)
* [EpicLobbyModificationAddMemberAttributeOptions](lobbies#epiclobbymodificationaddmemberattributeoptions)
* [EpicLobbyDetailsAttribute](lobbies#epiclobbydetailsattribute)

<br>

|Member|Description|
|----|----|
|`Public`|The attribute is visible to anyone who can see the lobby (e.g. in search results).|
|`Private`|The attribute is only visible to lobby members.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyMemberStatus

**Epic Online Services Enum:** [EOS_ELobbyMemberStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-lobby-member-status)

These constants are referenced by the following structs:

* [EpicLobbyLobbyMemberStatusReceivedCallbackInfo](lobbies#epiclobbylobbymemberstatusreceivedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`Joined`|The member joined the lobby.|
|`Left`|The member left the lobby voluntarily.|
|`Disconnected`|The member's connection to the lobby was lost.|
|`Kicked`|The member was kicked from the lobby.|
|`Promoted`|The member was promoted to lobby owner.|
|`Closed`|The lobby was closed.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyRTCRoomJoinActionType

**Epic Online Services Enum:** [EOS_ELobbyRTCRoomJoinActionType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-lobby-rtc-room-join-action-type)

> [!NOTE]
>
>  Currently fixed to `AutomaticJoin` by this extension's native implementation - the SDK's manual-join mode isn't exposed via `spec.gmidl` yet.

<br>

|Member|Description|
|----|----|
|`AutomaticJoin`|The RTC room is joined automatically as soon as the lobby's RTC room is created/joined.|
|`ManualJoin`|The RTC room must be joined manually by the application.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyCreateLobbyCallbackInfo

Callback payload for [eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby).

This struct is referenced by the following functions:

* [eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyDestroyLobbyCallbackInfo

Callback payload for [eos_lobby_destroy_lobby](lobbies#eos_lobby_destroy_lobby).

This struct is referenced by the following functions:

* [eos_lobby_destroy_lobby](lobbies#eos_lobby_destroy_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyJoinLobbyCallbackInfo

Callback payload for [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby).

This struct is referenced by the following functions:

* [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLeaveLobbyCallbackInfo

Callback payload for [eos_lobby_leave_lobby](lobbies#eos_lobby_leave_lobby).

This struct is referenced by the following functions:

* [eos_lobby_leave_lobby](lobbies#eos_lobby_leave_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyCreateLobbyOptions

Input for [eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby).

This struct is referenced by the following functions:

* [eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the lobby owner.|
|max_lobby_members|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Maximum number of members allowed to join.|
|permission_level|[EpicLobbyPermissionLevel](lobbies#epiclobbypermissionlevel)||
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this is the user's single "presence lobby" (shown in their rich presence).|
|allow_invites|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether members are allowed to send invites to this lobby.|
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Arbitrary grouping/filter string, required.|
|disable_host_migration|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, the lobby is destroyed instead of migrating ownership when the owner leaves.|
|enable_rtc_room|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, a managed voice room is created for this lobby - see [eos_lobby_get_rtc_room_name](lobbies#eos_lobby_get_rtc_room_name).|
|enable_join_by_id|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, the lobby can be joined directly via [eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id).|
|rejoin_after_kick_requires_invite|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, a kicked member needs a fresh invite to rejoin.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyJoinLobbyOptions

Input for [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby).

This struct is referenced by the following functions:

* [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_details_handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A handle from [eos_lobby_copy_lobby_details_handle](lobbies#eos_lobby_copy_lobby_details_handle)/[eos_lobby_copy_lobby_details_handle_by_invite_id](lobbies#eos_lobby_copy_lobby_details_handle_by_invite_id)/[eos_lobby_copy_lobby_details_handle_by_ui_event_id](lobbies#eos_lobby_copy_lobby_details_handle_by_ui_event_id)/[eos_lobby_lobby_search_copy_search_result_by_index](lobbies#eos_lobby_lobby_search_copy_search_result_by_index).|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyUpdateLobbyCallbackInfo

Callback payload for [eos_lobby_update_lobby](lobbies#eos_lobby_update_lobby).

This struct is referenced by the following functions:

* [eos_lobby_update_lobby](lobbies#eos_lobby_update_lobby)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyPromoteMemberCallbackInfo

Callback payload for [eos_lobby_promote_member](lobbies#eos_lobby_promote_member).

This struct is referenced by the following functions:

* [eos_lobby_promote_member](lobbies#eos_lobby_promote_member)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyKickMemberCallbackInfo

Callback payload for [eos_lobby_kick_member](lobbies#eos_lobby_kick_member).

This struct is referenced by the following functions:

* [eos_lobby_kick_member](lobbies#eos_lobby_kick_member)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyModificationAddAttributeOptions

Shape of a lobby attribute (key/value/visibility). Declared in `spec.gmidl` alongside [eos_lobby_lobby_modification_add_attribute_string](lobbies#eos_lobby_lobby_modification_add_attribute_string), but that function (and its `_bool`/`_double` siblings) currently takes `key`/`value`/`visibility` as flat parameters rather than this struct - it isn't reachable from any function today.

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyModificationAddMemberAttributeOptions

Shape of a lobby member attribute (key/value/visibility). Declared in `spec.gmidl` alongside [eos_lobby_lobby_modification_add_member_attribute_string](lobbies#eos_lobby_lobby_modification_add_member_attribute_string), but that function (and its `_bool`/`_double` siblings) currently takes `key`/`value`/`visibility` as flat parameters rather than this struct - it isn't reachable from any function today.

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyPromoteMemberOptions

Input for [eos_lobby_promote_member](lobbies#eos_lobby_promote_member).

This struct is referenced by the following functions:

* [eos_lobby_promote_member](lobbies#eos_lobby_promote_member)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The current owner making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The member to promote.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyKickMemberOptions

Input for [eos_lobby_kick_member](lobbies#eos_lobby_kick_member).

This struct is referenced by the following functions:

* [eos_lobby_kick_member](lobbies#eos_lobby_kick_member)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The current owner making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The member to kick.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbySearchFindCallbackInfo

Callback payload for [eos_lobby_lobby_search_find](lobbies#eos_lobby_lobby_search_find).

This struct is referenced by the following functions:

* [eos_lobby_lobby_search_find](lobbies#eos_lobby_lobby_search_find)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbySearchSetParameterOptions

Shape of a lobby search parameter (key/value/comparison). Declared in `spec.gmidl` alongside [eos_lobby_lobby_search_set_parameter_string](lobbies#eos_lobby_lobby_search_set_parameter_string), but that function (and its `_bool`/`_double` siblings) currently takes `key`/`value`/`comparison_op` as flat parameters rather than this struct - it isn't reachable from any function today.

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|comparison_op|[EpicComparisonOp](general#epiccomparisonop)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbySearchRemoveParameterOptions

Input for [eos_lobby_lobby_search_remove_parameter](lobbies#eos_lobby_lobby_search_remove_parameter).

This struct is referenced by the following functions:

* [eos_lobby_lobby_search_remove_parameter](lobbies#eos_lobby_lobby_search_remove_parameter)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|comparison_op|[EpicComparisonOp](general#epiccomparisonop)|Must match the operator the parameter was originally added with.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyDetailsInfo

Result of [eos_lobby_details_copy_info](lobbies#eos_lobby_details_copy_info).

This struct is referenced by the following functions:

* [eos_lobby_details_copy_info](lobbies#eos_lobby_details_copy_info)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|bucket_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|lobby_owner_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|available_slots|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|max_members|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|permission_level|[EpicLobbyPermissionLevel](lobbies#epiclobbypermissionlevel)||
|allow_invites|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|rtc_room_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|allow_host_migration|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|allow_join_by_id|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|rejoin_after_kick_requires_invite|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|allowed_platform_ids_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|allowed_platform_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Platform IDs allowed to join, when the lobby restricts crossplay.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLobbyUpdateReceivedCallbackInfo

Callback payload for [eos_lobby_add_notify_lobby_update_received](lobbies#eos_lobby_add_notify_lobby_update_received).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_lobby_update_received](lobbies#eos_lobby_add_notify_lobby_update_received)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLobbyMemberUpdateReceivedCallbackInfo

Callback payload for [eos_lobby_add_notify_lobby_member_update_received](lobbies#eos_lobby_add_notify_lobby_member_update_received).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_lobby_member_update_received](lobbies#eos_lobby_add_notify_lobby_member_update_received)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The member whose attributes changed.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLobbyMemberStatusReceivedCallbackInfo

Callback payload for [eos_lobby_add_notify_lobby_member_status_received](lobbies#eos_lobby_add_notify_lobby_member_status_received).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_lobby_member_status_received](lobbies#eos_lobby_add_notify_lobby_member_status_received)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The member whose status changed.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|current_status|[EpicLobbyMemberStatus](lobbies#epiclobbymemberstatus)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyJoinLobbyAcceptedCallbackInfo

Callback payload for [eos_lobby_add_notify_join_lobby_accepted](lobbies#eos_lobby_add_notify_join_lobby_accepted).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_join_lobby_accepted](lobbies#eos_lobby_add_notify_join_lobby_accepted)

<br>

|Member|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass to [eos_lobby_copy_lobby_details_handle_by_ui_event_id](lobbies#eos_lobby_copy_lobby_details_handle_by_ui_event_id).|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLeaveLobbyRequestedCallbackInfo

Callback payload for [eos_lobby_add_notify_leave_lobby_requested](lobbies#eos_lobby_add_notify_leave_lobby_requested).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_leave_lobby_requested](lobbies#eos_lobby_add_notify_leave_lobby_requested)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbySendLobbyNativeInviteRequestedCallbackInfo

Callback payload for [eos_lobby_add_notify_send_lobby_native_invite_requested](lobbies#eos_lobby_add_notify_send_lobby_native_invite_requested).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_send_lobby_native_invite_requested](lobbies#eos_lobby_add_notify_send_lobby_native_invite_requested)

<br>

|Member|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass to [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) once handled.|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_native_account_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The target's native platform account type.|
|target_user_native_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The target's native platform account ID.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyRTCRoomConnectionChangedCallbackInfo

Callback payload for [eos_lobby_add_notify_rtc_room_connection_changed](lobbies#eos_lobby_add_notify_rtc_room_connection_changed).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_rtc_room_connection_changed](lobbies#eos_lobby_add_notify_rtc_room_connection_changed)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|is_connected|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|disconnect_reason|[EpicResult](general#epicresult)|Only meaningful when `is_connected` is `false`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyDetailsAttribute

A single lobby or lobby-member attribute, returned by the `details_copy_attribute_*`/`details_copy_member_attribute_*` accessors.

This struct is referenced by the following functions:

* [eos_lobby_details_copy_attribute_by_index](lobbies#eos_lobby_details_copy_attribute_by_index)
* [eos_lobby_details_copy_attribute_by_key](lobbies#eos_lobby_details_copy_attribute_by_key)
* [eos_lobby_details_copy_member_attribute_by_index](lobbies#eos_lobby_details_copy_member_attribute_by_index)
* [eos_lobby_details_copy_member_attribute_by_key](lobbies#eos_lobby_details_copy_member_attribute_by_key)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Always returned as a string; use `value_type` to know how to interpret/reparse it.|
|value_type|[EpicAttributeType](general#epicattributetype)||
|visibility|[EpicLobbyAttributeVisibility](lobbies#epiclobbyattributevisibility)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyDetailsMemberInfo

Result of [eos_lobby_details_copy_member_info](lobbies#eos_lobby_details_copy_member_info).

This struct is referenced by the following functions:

* [eos_lobby_details_copy_member_info](lobbies#eos_lobby_details_copy_member_info)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|platform|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|allows_crossplay|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyJoinLobbyByIdCallbackInfo

Callback payload for [eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id).

This struct is referenced by the following functions:

* [eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyHardMuteMemberCallbackInfo

Callback payload for [eos_lobby_hard_mute_member](lobbies#eos_lobby_hard_mute_member).

This struct is referenced by the following functions:

* [eos_lobby_hard_mute_member](lobbies#eos_lobby_hard_mute_member)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbySendInviteCallbackInfo

Callback payload for [eos_lobby_send_invite](lobbies#eos_lobby_send_invite).

This struct is referenced by the following functions:

* [eos_lobby_send_invite](lobbies#eos_lobby_send_invite)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyRejectInviteCallbackInfo

Callback payload for [eos_lobby_reject_invite](lobbies#eos_lobby_reject_invite).

This struct is referenced by the following functions:

* [eos_lobby_reject_invite](lobbies#eos_lobby_reject_invite)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyQueryInvitesCallbackInfo

Callback payload for [eos_lobby_query_invites](lobbies#eos_lobby_query_invites).

This struct is referenced by the following functions:

* [eos_lobby_query_invites](lobbies#eos_lobby_query_invites)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLobbyInviteReceivedCallbackInfo

Callback payload for [eos_lobby_add_notify_lobby_invite_received](lobbies#eos_lobby_add_notify_lobby_invite_received).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_lobby_invite_received](lobbies#eos_lobby_add_notify_lobby_invite_received)

<br>

|Member|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user who sent the invite.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLobbyInviteAcceptedCallbackInfo

Callback payload for [eos_lobby_add_notify_lobby_invite_accepted](lobbies#eos_lobby_add_notify_lobby_invite_accepted).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_lobby_invite_accepted](lobbies#eos_lobby_add_notify_lobby_invite_accepted)

<br>

|Member|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user who accepted the invite.|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyLobbyInviteRejectedCallbackInfo

Callback payload for [eos_lobby_add_notify_lobby_invite_rejected](lobbies#eos_lobby_add_notify_lobby_invite_rejected).

This struct is referenced by the following functions:

* [eos_lobby_add_notify_lobby_invite_rejected](lobbies#eos_lobby_add_notify_lobby_invite_rejected)

<br>

|Member|Type|Description|
|----|----|----|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user who rejected the invite.|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyJoinLobbyByIdOptions

Input for [eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id).

This struct is referenced by the following functions:

* [eos_lobby_join_lobby_by_id](lobbies#eos_lobby_join_lobby_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|presence_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbyHardMuteMemberOptions

Input for [eos_lobby_hard_mute_member](lobbies#eos_lobby_hard_mute_member).

This struct is referenced by the following functions:

* [eos_lobby_hard_mute_member](lobbies#eos_lobby_hard_mute_member)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The lobby owner making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The member to mute/unmute.|
|hard_mute|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLobbySendInviteOptions

Input for [eos_lobby_send_invite](lobbies#eos_lobby_send_invite).

This struct is referenced by the following functions:

* [eos_lobby_send_invite](lobbies#eos_lobby_send_invite)

<br>

|Member|Type|Description|
|----|----|----|
|lobby_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---
