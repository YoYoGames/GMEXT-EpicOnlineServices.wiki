<a id="top"></a>

# **Presence**

**Epic Online Services Interface:** [Presence Interface](https://dev.epicgames.com/docs/game-services/eos-presence-interface)

With the Presence Interface, an application can advertise its local player's status, known as presence, and query the presence of other players online. An application may also advertise transient key/value data to share more detailed information about the local player's state, plus a "Join Game" string other players can use to join them. Users can only receive presence information about other users with whom they are friends.

> [!IMPORTANT]
>
>  To use the Presence Interface, your product must have **Epic Account Services** (EAS) active, and must obtain user consent to access **Online Presence** data. You can activate EAS on the [Developer Portal](https://dev.epicgames.com/docs/dev-portal). Without EAS and user consent, you can still initialize the EOS SDK and the Presence Interface, but every Presence Interface call to the back-end service fails.

## Functions

Provided functions:

* [eos_presence_query_presence](presence#eos_presence_query_presence)
* [eos_presence_has_presence](presence#eos_presence_has_presence)
* [eos_presence_copy_presence](presence#eos_presence_copy_presence)
* [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification)
* [eos_presence_modification_release](presence#eos_presence_modification_release)
* [eos_presence_modification_set_status](presence#eos_presence_modification_set_status)
* [eos_presence_modification_set_raw_rich_text](presence#eos_presence_modification_set_raw_rich_text)
* [eos_presence_modification_set_data](presence#eos_presence_modification_set_data)
* [eos_presence_modification_delete_data](presence#eos_presence_modification_delete_data)
* [eos_presence_set_presence](presence#eos_presence_set_presence)
* [eos_presence_add_notify_on_presence_changed](presence#eos_presence_add_notify_on_presence_changed)
* [eos_presence_remove_notify_on_presence_changed](presence#eos_presence_remove_notify_on_presence_changed)
* [eos_presence_add_notify_join_game_accepted](presence#eos_presence_add_notify_join_game_accepted)
* [eos_presence_remove_notify_join_game_accepted](presence#eos_presence_remove_notify_join_game_accepted)

## Structs

These are the structs used by this API:

* [EpicPresenceDataRecord](presence#epicpresencedatarecord)
* [EpicPresenceInfo](presence#epicpresenceinfo)
* [EpicPresenceQueryPresenceCallbackInfo](presence#epicpresencequerypresencecallbackinfo)
* [EpicPresenceSetPresenceCallbackInfo](presence#epicpresencesetpresencecallbackinfo)
* [EpicPresenceChangedCallbackInfo](presence#epicpresencechangedcallbackinfo)
* [EpicPresenceJoinGameAcceptedCallbackInfo](presence#epicpresencejoingameacceptedcallbackinfo)

## Constants

These are the constants used by this API:

* [EpicPresenceStatus](presence#epicpresencestatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_query_presence

**Epic Online Services Function:** [EOS_Presence_QueryPresence](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-query-presence)

Queries a user's presence and caches it locally. Once the callback reports success, read the result with [eos_presence_copy_presence](presence#eos_presence_copy_presence).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_presence_query_presence(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID whose presence should be queried.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicPresenceQueryPresenceCallbackInfo](presence#epicpresencequerypresencecallbackinfo)||

<br>

**Example:**

```gml
eos_presence_query_presence(my_account_id, friend_account_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _info = eos_presence_copy_presence(my_account_id, friend_account_id);
        show_debug_message($"Friend status: {_info.status}");
    }
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_has_presence

**Epic Online Services Function:** [EOS_Presence_HasPresence](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-has-presence)

Checks whether presence info for the target user is already cached locally, without making a network request. Use [eos_presence_query_presence](presence#eos_presence_query_presence) first if this returns `false`.

<br>

**Syntax:**

> ```gml
> eos_presence_has_presence(local_user_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID to check.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_copy_presence

**Epic Online Services Function:** [EOS_Presence_CopyPresence](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-copy-presence)

Reads the locally cached presence info for a user, previously fetched with [eos_presence_query_presence](presence#eos_presence_query_presence).

> [!NOTE]
>
>  Returns `undefined` if no presence info is cached yet for `target_user_id` - call [eos_presence_query_presence](presence#eos_presence_query_presence) first.

<br>

**Syntax:**

> ```gml
> eos_presence_copy_presence(local_user_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID whose cached presence should be read.|

<br>

**Returns:**

> [EpicPresenceInfo](presence#epicpresenceinfo)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_create_presence_modification

**Epic Online Services Function:** [EOS_Presence_CreatePresenceModification](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-create-presence-modification)

Creates a presence modification handle for the local user. Use the `eos_presence_modification_*` functions to build up the change, then apply it with [eos_presence_set_presence](presence#eos_presence_set_presence).

> [!NOTE]
>
>  Returns `0` on failure.

<br>

**Syntax:**

> ```gml
> eos_presence_create_presence_modification(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID to build a presence modification for.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_modification_release

**Epic Online Services Function:** [EOS_PresenceModification_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-modification-release)

Releases a presence modification handle created by [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification). Call this if you decide not to apply the modification.

> [!NOTE]
>
>  You do NOT need to call this after a successful [eos_presence_set_presence](presence#eos_presence_set_presence) - the handle is released automatically once the presence update has been submitted.

<br>

**Syntax:**

> ```gml
> eos_presence_modification_release(modification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle returned by [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_modification_set_status

**Epic Online Services Function:** [EOS_PresenceModification_SetStatus](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-modification-set-status)

Sets the online status on a presence modification handle.

<br>

**Syntax:**

> ```gml
> eos_presence_modification_set_status(modification_id, status)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle returned by [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification).|
|status|[EpicPresenceStatus](presence#epicpresencestatus)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_modification_set_raw_rich_text

**Epic Online Services Function:** [EOS_PresenceModification_SetRawRichText](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-modification-set-raw-rich-text)

Sets the rich-text presence string on a presence modification handle.

<br>

**Syntax:**

> ```gml
> eos_presence_modification_set_raw_rich_text(modification_id, rich_text)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle returned by [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification).|
|rich_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_modification_set_data

**Epic Online Services Function:** [EOS_PresenceModification_SetData](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-modification-set-data)

Sets a single free-form key/value data record on a presence modification handle. Call this once per key you want to set.

<br>

**Syntax:**

> ```gml
> eos_presence_modification_set_data(modification_id, key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle returned by [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification).|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_modification_delete_data

**Epic Online Services Function:** [EOS_PresenceModification_DeleteData](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-modification-delete-data)

Removes a single key previously set with [eos_presence_modification_set_data](presence#eos_presence_modification_set_data).

<br>

**Syntax:**

> ```gml
> eos_presence_modification_delete_data(modification_id, key)
> ```

|Argument|Type|Description|
|----|----|----|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle returned by [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification).|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_set_presence

**Epic Online Services Function:** [EOS_Presence_SetPresence](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-set-presence)

Submits a presence modification built with `eos_presence_modification_*` functions.

> [!WARNING]
>
>  `modification_id` is released internally as soon as this call is made, whether or not it eventually succeeds - don't call [eos_presence_modification_release](presence#eos_presence_modification_release) on it afterward, and don't reuse the handle.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_presence_set_presence(local_user_id, modification_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID whose presence is being updated.|
|modification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle returned by [eos_presence_create_presence_modification](presence#eos_presence_create_presence_modification), after being built up with `eos_presence_modification_*` calls.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired once with the result of the update.

|Key|Type|Description|
|----|----|----|
|result|[EpicPresenceSetPresenceCallbackInfo](presence#epicpresencesetpresencecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_add_notify_on_presence_changed

**Epic Online Services Function:** [EOS_Presence_AddNotifyOnPresenceChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-add-notify-on-presence-changed)

Registers to be notified whenever a followed user's presence changes. Call [eos_presence_remove_notify_on_presence_changed](presence#eos_presence_remove_notify_on_presence_changed) with the returned ID when you no longer need it.

> [!NOTE]
>
>  Returns `0` if registration failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_presence_add_notify_on_presence_changed(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a followed user's presence changes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired every time a followed user's presence changes, for as long as this notification stays registered.

|Key|Type|Description|
|----|----|----|
|result|[EpicPresenceChangedCallbackInfo](presence#epicpresencechangedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_remove_notify_on_presence_changed

**Epic Online Services Function:** [EOS_Presence_RemoveNotifyOnPresenceChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-remove-notify-on-presence-changed)

Unregisters a notification previously registered with [eos_presence_add_notify_on_presence_changed](presence#eos_presence_add_notify_on_presence_changed).

<br>

**Syntax:**

> ```gml
> eos_presence_remove_notify_on_presence_changed(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_add_notify_join_game_accepted

**Epic Online Services Function:** [EOS_Presence_AddNotifyJoinGameAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-add-notify-join-game-accepted)

Registers to be notified when the local user accepts a "Join Game" prompt from the social overlay (e.g. from a friend's rich presence). Call [eos_presence_remove_notify_join_game_accepted](presence#eos_presence_remove_notify_join_game_accepted) with the returned ID when you no longer need it.

> [!IMPORTANT]
>
>  Register this as soon as possible after login - a join accepted before this notification is registered is missed entirely.

> [!NOTE]
>
>  Returns `0` if registration failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_presence_add_notify_join_game_accepted(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a "Join Game" prompt is accepted.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fired every time the local user accepts a "Join Game" prompt, for as long as this notification stays registered. You MUST call [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) with the result's `ui_event_id` once you've handled it.

|Key|Type|Description|
|----|----|----|
|result|[EpicPresenceJoinGameAcceptedCallbackInfo](presence#epicpresencejoingameacceptedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_presence_remove_notify_join_game_accepted

**Epic Online Services Function:** [EOS_Presence_RemoveNotifyJoinGameAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-presence-remove-notify-join-game-accepted)

Unregisters a notification previously registered with [eos_presence_add_notify_join_game_accepted](presence#eos_presence_add_notify_join_game_accepted).

<br>

**Syntax:**

> ```gml
> eos_presence_remove_notify_join_game_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPresenceStatus

**Epic Online Services Enum:** [EOS_Presence_EStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-presence-status)

These constants are referenced by the following functions:

* [eos_presence_modification_set_status](presence#eos_presence_modification_set_status)

These constants are referenced by the following structs:

* [EpicPresenceInfo](presence#epicpresenceinfo)

<br>

|Member|Description|
|----|----|
|`Offline`||
|`Online`||
|`Away`||
|`ExtendedAway`||
|`DoNotDisturb`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPresenceDataRecord

A single free-form key/value pair attached to a user's presence.

This struct is referenced by the following structs:

* [EpicPresenceInfo](presence#epicpresenceinfo)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPresenceQueryPresenceCallbackInfo

Passed to the callback of [eos_presence_query_presence](presence#eos_presence_query_presence).

This struct is referenced by the following functions:

* [eos_presence_query_presence](presence#eos_presence_query_presence)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the query completed.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID that requested the query.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID whose presence was queried.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPresenceSetPresenceCallbackInfo

Passed to the callback of [eos_presence_set_presence](presence#eos_presence_set_presence).

This struct is referenced by the following functions:

* [eos_presence_set_presence](presence#eos_presence_set_presence)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the presence update was applied.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID whose presence was updated.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPresenceChangedCallbackInfo

Passed to the callback of [eos_presence_add_notify_on_presence_changed](presence#eos_presence_add_notify_on_presence_changed) whenever a followed user's presence changes.

This struct is referenced by the following functions:

* [eos_presence_add_notify_on_presence_changed](presence#eos_presence_add_notify_on_presence_changed)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local Epic Account ID that is following `presence_user_id`.|
|presence_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID whose presence changed. Call [eos_presence_copy_presence](presence#eos_presence_copy_presence) to read the new value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPresenceJoinGameAcceptedCallbackInfo

Passed to the callback of [eos_presence_add_notify_join_game_accepted](presence#eos_presence_add_notify_join_game_accepted), fired when the local user accepts a "Join Game" prompt from the social overlay.

This struct is referenced by the following functions:

* [eos_presence_add_notify_join_game_accepted](presence#eos_presence_add_notify_join_game_accepted)

<br>

|Member|Type|Description|
|----|----|----|
|join_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The join string previously set on the presence (game-defined format, e.g. a lobby/session ID).|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local Epic Account ID that accepted the join.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the friend being joined.|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Must be passed to [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) once the join has been handled, or the social overlay UI hangs.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPresenceInfo

A snapshot of another user's presence, as returned by [eos_presence_copy_presence](presence#eos_presence_copy_presence).

This struct is referenced by the following functions:

* [eos_presence_copy_presence](presence#eos_presence_copy_presence)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID this presence info belongs to.|
|status|[EpicPresenceStatus](presence#epicpresencestatus)||
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic product ID that owns this presence.|
|product_version|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|platform|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The platform the user is currently playing on.|
|product_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|integrated_platform|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The integrated platform (if any) the user is playing through.|
|rich_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The rich-text presence string, as set by [eos_presence_modification_set_raw_rich_text](presence#eos_presence_modification_set_raw_rich_text).|
|records_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entries in `records`.|
|records|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicPresenceDataRecord](presence#epicpresencedatarecord)|The free-form key/value data attached to this presence, as set by [eos_presence_modification_set_data](presence#eos_presence_modification_set_data).|

<br>


---
