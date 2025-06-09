<a id="top"></a>

# **Friends**

Playing games with your friends and meeting new players online are important parts of many online services. The **Epic Online Services** (EOS) SDK uses the [Friends Interface](https://dev.epicgames.com/docs/epic-account-services/eos-friends-interface) to retrieve the friends lists for a logged-in user.
Friends lists are stored by the online service's servers, and can change during a session as friends are added or removed or if friends grant or revoke consent for the game to use their information.

## Functions

These functions are provided for handling friend lists:

* [eos_friends_accept_invite](friends#eos_friends_accept_invite)
* [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update)
* [eos_friends_get_friend_at_index](friends#eos_friends_get_friend_at_index)
* [eos_friends_get_friends_count](friends#eos_friends_get_friends_count)
* [eos_friends_get_status](friends#eos_friends_get_status)
* [eos_friends_query_friends](friends#eos_friends_query_friends)
* [eos_friends_reject_invite](friends#eos_friends_reject_invite)
* [eos_friends_remove_notify_friends_update](friends#eos_friends_remove_notify_friends_update)
* [eos_friends_send_invite](friends#eos_friends_send_invite)

## Constants

These are the constants used by this API:

* [EOS_FRIENDS_STATUS](friends#eos_friends_status)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_accept_invite

**Epic Online Services Function:** [EOS_Friends_AcceptInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AcceptInvite/index.html)

This function starts an asynchronous task that accepts a friend invitation from another user. The completion delegate is executed after the backend response has been received.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_friends_accept_invite(account_id, account_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user who is accepting the friends list invitation|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who sent the friends list invitation|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_friends_accept_invite"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_friends_accept_invite(account_id, account_id_target);
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_friends_accept_invite")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EOS_RESULT.SUCCESS)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
         show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_add_notify_friends_update

**Epic Online Services Function:** [EOS_Friends_AddNotifyFriendsUpdate](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AddNotifyFriendsUpdate/index.html)

This function listens for changes to friends for a particular account.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_friends_add_notify_friends_update()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_friends_add_notify_friends_update"`|
|current_status|[EOS_FRIENDS_STATUS](friends#eos_friends_status)|The current status of the user.|
|previous_status|[EOS_FRIENDS_STATUS](friends#eos_friends_status)|The previous status of the user.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user whose status is being updated.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is receiving the update|

<br>

**Example:**

```gml
identifier = eos_friends_add_notify_friends_update();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_friends_add_notify_friends_update")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EOS_RESULT.SUCCESS)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
        show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_get_friend_at_index

**Epic Online Services Function:** [EOS_Friends_GetFriendAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetFriendAtIndex/index.html)

This function retrieves the Epic Account ID of an entry from the friends list that has already been cached. The Epic Account ID returned by this function may belong to an account that has been invited to be a friend or that has invited the local user to be a friend. To determine if the Epic Account ID returned by this function is a friend or a pending friend invitation, use the [eos_friends_get_status](friends#eos_friends_get_status) function.

> [!NOTE]
>
>  Requires a previous call to [eos_friends_query_friends](friends#eos_friends_query_friends) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_friends_get_friend_at_index(account_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user account identifier to get the friend data from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the friend list. This value must be between 0 and [eos_friends_get_friends_count](friends#eos_friends_get_friends_count) - 1 inclusively.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _count = eos_friends_get_friends_count(account_id);
for(var i = 0 ; i < _count; i++)
{
    var _friend_account = eos_friends_get_friend_at_index(account_id, i);
}
```
The above code shows an example of how the function should be used. The friend's data is returned providing an index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_get_friends_count

**Epic Online Services Function:** [EOS_Friends_GetFriendsCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetFriendsCount/index.html)

This function retrieves the number of friends on the friends list.

> [!NOTE]
>
>  Requires a previous call to [eos_friends_query_friends](friends#eos_friends_query_friends) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_friends_get_friends_count(account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user whose friends should be counted|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_friends_get_friends_count(account_id);
for(var i = 0 ; i < _count ; i++)
{
    var _friend_account = eos_friends_get_friend_at_index(account_id, i);
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_friends_query_friends](friends#eos_friends_query_friends), the function [eos_friends_get_friends_count](friends#eos_friends_get_friends_count) will return the number of entries in the query array which can then be accessed using the [eos_friends_get_friend_at_index](friends#eos_friends_get_friend_at_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_get_status

**Epic Online Services Function:** [EOS_Friends_GetStatus](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetStatus/index.html)

This function retrieves the friendship status between the local user and another user.

<br>

**Syntax:**

> ```gml
> eos_friends_get_status(account_id, account_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged in user|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user whose friendship status with the local user is being queried|

<br>

 <br>

<br>

**Returns:**

> [EOS_FRIENDS_STATUS](friends#eos_friends_status)

<br>

**Example:**

```gml
if(eos_friends_get_status(account_id,account_id_target) == EOS_FRIENDS_STATUS.FRIENDS)
{
     show_debug_message("It's my friend!!!");
}
else
{
     show_debug_message("Not my friend :(");
}
```
The above code shows an example of how the function should be used. The friendship status is returned from the function call.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_query_friends

**Epic Online Services Function:** [EOS_Friends_QueryFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_QueryFriends/index.html)

This function starts an asynchronous task that reads the user's friends list from the backend service, caching it for future use.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_friends_get_friend_at_index](friends#eos_friends_get_friend_at_index)
* [eos_friends_get_friends_count](friends#eos_friends_get_friends_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_friends_query_friends(account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user whose friends list you want to retrieve|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_friends_query_friends"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_friends_query_friends(account_id);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_friends_query_friends")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EOS_RESULT.SUCCESS)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
        show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_reject_invite

**Epic Online Services Function:** [EOS_Friends_RejectInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_RejectInvite/index.html)

This function starts an asynchronous task that rejects a friend invitation from another user. The completion delegate is executed after the backend response has been received.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_friends_reject_invite(account_id, account_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user who is rejecting a friends list invitation|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who sent the friends list invitation|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_friends_reject_invite"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_friends_reject_invite(account_id, account_id_target);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_friends_reject_invite")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EOS_RESULT.SUCCESS)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
        show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_remove_notify_friends_update

**Epic Online Services Function:** [EOS_Friends_RemoveNotifyFriendsUpdate](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_RemoveNotifyFriendsUpdate/index.html)

This function stop listening for friends changes on a previously bound handler.

<br>

**Syntax:**

> ```gml
> eos_friends_remove_notify_friends_update(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (return by [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
handle = eos_friends_add_notify_friends_update();
//...
//...later
//...
eos_friends_remove_notify_friends_update(handle);
```
The code sample above enables the friend update notifications ([eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_friends_send_invite

**Epic Online Services Function:** [EOS_Friends_SendInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_SendInvite/index.html)

This function starts an asynchronous task that sends a friend invitation to another user. The completion delegate is executed after the backend response has been received. It does not indicate that the target user has responded to the friend invitation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_friends_send_invite(account_id, account_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user who is sending the friends list invitation|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who is receiving the friends list invitation|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_friends_send_invite"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_friends_send_invite(account_id, account_id_target);
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_friends_send_invite")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EOS_RESULT.SUCCESS)
    {
        show_debug_message(async_load[? "type"] + " succeeded!");
    }
    else
    {
        show_debug_message(async_load[? "type"] + " failed: " + async_load[? "status_message"]);
    }
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_FRIENDS_STATUS

**Epic Online Services Enum:** [EOS_EFriendsStatus](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-friends-status)

These constants are used to describe the friendship status with a given account.

These constants are referenced by the following functions:

* [eos_friends_add_notify_friends_update](friends#eos_friends_add_notify_friends_update)
* [eos_friends_get_status](friends#eos_friends_get_status)

<br>

|Member|Description|
|----|----|
|`NOT_FRIENDS`|The two accounts have no friendship status|
|`INVITE_SENT`|The local account has sent a friend invite to the other account|
|`INVITE_RECEIVED`|The other account has sent a friend invite to the local account|
|`FRIENDS`|The accounts have accepted friendship|

<br>