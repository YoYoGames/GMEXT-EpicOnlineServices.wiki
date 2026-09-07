<a id="top"></a>

# **Friends**

**Epic Online Services Interface:** [Friends Interface](https://dev.epicgames.com/docs/game-services/eos-friends-interface)

The [Friends Interface](https://dev.epicgames.com/docs/game-services/eos-friends-interface) exposes the local user's Epic friends list - its own social graph, independent from any platform-native friends list. This only covers Epic Account friendships; for the platform-native friends UI overlay see [User Interface](user_interface).

> [!NOTE]
>
>  You must call [eos_friends_query_friends](friends#eos_friends_query_friends) at least once before the cached accessor functions below return anything useful.

## Functions

Provided functions:

* [eos_friends_query_friends](friends#eos_friends_query_friends)
* [eos_friends_get_friends_count](friends#eos_friends_get_friends_count)
* [eos_friends_get_friend_at_index](friends#eos_friends_get_friend_at_index)
* [eos_friends_get_status](friends#eos_friends_get_status)
* [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update)
* [eos_friends_remove_notify_friends_update](friends#eos_friends_remove_notify_friends_update)

## Structs

These are the structs used by this API:

* [EpicFriendsQueryFriendsCallbackInfo](friends#epicfriendsqueryfriendscallbackinfo)
* [EpicFriendsFriendsUpdateCallbackInfo](friends#epicfriendsfriendsupdatecallbackinfo)

## Constants

These are the constants used by this API:

* [EpicFriendsStatus](friends#epicfriendsstatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_query_friends

**Epic Online Services Function:** [EOS_Friends_QueryFriends](https://dev.epicgames.com/docs/api-ref/functions/eos-friends-query-friends)

Starts an asynchronous task that reads the local user's friends list from the backend and caches it
locally. You must call this at least once for a given `local_user_id` before [eos_friends_get_friends_count](friends#eos_friends_get_friends_count)/[eos_friends_get_friend_at_index](friends#eos_friends_get_friend_at_index)/[eos_friends_get_status](friends#eos_friends_get_status) return anything meaningful for that user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_friends_query_friends(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user whose friends list is being queried.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result. See the `callback` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, after the friends list has been retrieved (or the query has failed).

|Key|Type|Description|
|----|----|----|
|result|[EpicFriendsQueryFriendsCallbackInfo](friends#epicfriendsqueryfriendscallbackinfo)||

<br>

**Example:**

```gml
eos_friends_query_friends(local_user_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _count = eos_friends_get_friends_count(_result.local_user_id);
        show_debug_message($"Friend count: {_count}");
    }
});
```
The above code queries the local user's friends list, then reads the cached friend count once the query completes.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_get_friends_count

**Epic Online Services Function:** [EOS_Friends_GetFriendsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-friends-get-friends-count)

Returns the number of friends cached for the given local user, from the last successful [eos_friends_query_friends](friends#eos_friends_query_friends).

<br>

**Syntax:**

> ```gml
> eos_friends_get_friends_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_get_friend_at_index

**Epic Online Services Function:** [EOS_Friends_GetFriendAtIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-friends-get-friend-at-index)

Returns the Epic Account ID of the cached friend at the given index. Use [eos_friends_get_friends_count](friends#eos_friends_get_friends_count) to get the valid index range.

<br>

**Syntax:**

> ```gml
> eos_friends_get_friend_at_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the cached friends list, in the range `[0, [eos_friends_get_friends_count](friends#eos_friends_get_friends_count) - 1]`.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

> [!NOTE]
>
>  Returns an empty string if the index is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_get_status

**Epic Online Services Function:** [EOS_Friends_GetStatus](https://dev.epicgames.com/docs/api-ref/functions/eos-friends-get-status)

Returns the cached friendship status between a local user and a target user.

<br>

**Syntax:**

> ```gml
> eos_friends_get_status(local_user_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user to check the friendship status of.|

<br>

**Returns:**

> [EpicFriendsStatus](friends#epicfriendsstatus)

<br>

**Example:**

```gml
if (eos_friends_get_status(local_user_id, target_user_id) == EpicFriendsStatus.Friends)
{
    show_debug_message("Already friends!");
}
```
The above code checks whether the local user and a target user are already friends.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_add_notify_friends_update

**Epic Online Services Function:** [EOS_Friends_AddNotifyFriendsUpdate](https://dev.epicgames.com/docs/api-ref/functions/eos-friends-add-notify-friends-update)

Registers to be notified whenever a friend is added, removed, or has an invite sent/received/accepted between local users of this client and any other user. If the returned notification ID is valid, you must call [eos_friends_remove_notify_friends_update](friends#eos_friends_remove_notify_friends_update) with it once you no longer need the notification (e.g. on logout).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_friends_add_notify_friends_update(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a friend status change is received. See the `callback` event below.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a friendship status changes for any local user tracked by this client.

|Key|Type|Description|
|----|----|----|
|result|[EpicFriendsFriendsUpdateCallbackInfo](friends#epicfriendsfriendsupdatecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_remove_notify_friends_update

**Epic Online Services Function:** [EOS_Friends_RemoveNotifyFriendsUpdate](https://dev.epicgames.com/docs/api-ref/functions/eos-friends-remove-notify-friends-update)

Unregisters a notification previously registered with [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update).

<br>

**Syntax:**

> ```gml
> eos_friends_remove_notify_friends_update(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicFriendsStatus

**Epic Online Services Enum:** [EOS_EFriendsStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-friends-status)

The relationship between the local user and another user.

These constants are referenced by the following functions:

* [eos_friends_get_status](friends#eos_friends_get_status)

These constants are referenced by the following structs:

* [EpicFriendsFriendsUpdateCallbackInfo](friends#epicfriendsfriendsupdatecallbackinfo)

<br>

|Member|Description|
|----|----|
|`NotFriends`|The users are not friends and there is no pending invite.|
|`InviteSent`|The local user has sent an invite to the other user, awaiting response.|
|`InviteReceived`|The local user has received an invite from the other user, awaiting response.|
|`Friends`|The users are friends.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicFriendsQueryFriendsCallbackInfo

The result of an [eos_friends_query_friends](friends#eos_friends_query_friends) call.

This struct is referenced by the following functions:

* [eos_friends_query_friends](friends#eos_friends_query_friends)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the friends list was fetched; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user the query was for.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicFriendsFriendsUpdateCallbackInfo

Delivered by the [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update) callback whenever a friendship status changes.

This struct is referenced by the following functions:

* [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this change applies to.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the other user whose relationship with `local_user_id` changed.|
|previous_status|[EpicFriendsStatus](friends#epicfriendsstatus)|The friendship status before this change.|
|current_status|[EpicFriendsStatus](friends#epicfriendsstatus)|The friendship status after this change.|

<br>


---
