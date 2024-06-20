<a id="top"></a>

# **Friends**

Playing games with your friends and meeting new players online are important parts of many online services. The **Epic Online Services** (EOS) SDK uses the [Friends Interface](https://dev.epicgames.com/docs/epic-account-services/eos-friends-interface) to retrieve the friends lists for a logged-in user.
Friends lists are stored by the online service's servers, and can change during a session as friends are added or removed or if friends grant or revoke consent for the game to use their information.

## Functions

These functions are provided for handling friend lists:

* [EpicGames_Friends_AcceptInvite](friends#epicgames_friends_acceptinvite)
* [EpicGames_Friends_AddNotifyFriendsUpdate](friends#epicgames_friends_addnotifyfriendsupdate)
* [EpicGames_Friends_GetFriendAtIndex](friends#epicgames_friends_getfriendatindex)
* [EpicGames_Friends_GetFriendsCount](friends#epicgames_friends_getfriendscount)
* [EpicGames_Friends_GetStatus](friends#epicgames_friends_getstatus)
* [EpicGames_Friends_QueryFriends](friends#epicgames_friends_queryfriends)
* [EpicGames_Friends_RejectInvite](friends#epicgames_friends_rejectinvite)
* [EpicGames_Friends_RemoveNotifyFriendsUpdate](friends#epicgames_friends_removenotifyfriendsupdate)
* [EpicGames_Friends_SendInvite](friends#epicgames_friends_sendinvite)

## Constants

These are the constants used by this API:

* [EpicGames_Friendship_Status](friends#epicgames_friendship_status)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Friends_AcceptInvite

**Epic Online Services Function:** [EOS_Friends_AcceptInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AcceptInvite/index.html)

This function starts an asynchronous task that accepts a friend invitation from another user. The completion delegate is executed after the backend response has been received.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_AcceptInvite(accountID, accountID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user who is accepting the friends list invitation|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who sent the friends list invitation|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Friends_AcceptInvite"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_AcceptInvite(accountID, accountID_target);
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Friends_AcceptInvite")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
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

# EpicGames_Friends_AddNotifyFriendsUpdate

**Epic Online Services Function:** [EOS_Friends_AddNotifyFriendsUpdate](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_AddNotifyFriendsUpdate/index.html)

This function listens for changes to friends for a particular account.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_AddNotifyFriendsUpdate()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Friends_AddNotifyFriendsUpdate"`|
|CurrentStatus|[EpicGames_Friendship_Status](friends#epicgames_friendship_status)|The current status of the user.|
|PreviousStatus|[EpicGames_Friendship_Status](friends#epicgames_friendship_status)|The previous status of the user.|
|TargetUserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user whose status is being updated.|
|LocalUserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is receiving the update|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_AddNotifyFriendsUpdate();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Friends_AddNotifyFriendsUpdate")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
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

# EpicGames_Friends_GetFriendAtIndex

**Epic Online Services Function:** [EOS_Friends_GetFriendAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetFriendAtIndex/index.html)

This function retrieves the Epic Account ID of an entry from the friends list that has already been cached. The Epic Account ID returned by this function may belong to an account that has been invited to be a friend or that has invited the local user to be a friend. To determine if the Epic Account ID returned by this function is a friend or a pending friend invitation, use the [EpicGames_Friends_GetStatus](friends#epicgames_friends_getstatus) function.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Friends_QueryFriends](friends#epicgames_friends_queryfriends) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_GetFriendAtIndex(accountID, index)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user account Identifier to get the friend data from.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the friend list. This value must be between 0 and [EpicGames_Friends_GetFriendsCount](friends#epicgames_friends_getfriendscount) - 1 inclusively.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
var _count = EpicGames_Friends_GetFriendsCount(accountID);
for(var i = 0 ; i < _count; i++)
{
    var _friend_account = EpicGames_Friends_GetFriendAtIndex(accountID, i);
}
```
The above code shows an example of how the function should be used. The friend's data is returned providing an index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Friends_GetFriendsCount

**Epic Online Services Function:** [EOS_Friends_GetFriendsCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetFriendsCount/index.html)

This function retrieves the number of friends on the friends list.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Friends_QueryFriends](friends#epicgames_friends_queryfriends) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_GetFriendsCount(accountID)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user whose friends should be counted|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_Friends_GetFriendsCount(accountID);
for(var i = 0 ; i < _count ; i++)
{
    var _friend_account = EpicGames_Friends_GetFriendAtIndex(accountID, i);
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_Friends_QueryFriends](friends#epicgames_friends_queryfriends), the function [EpicGames_Friends_GetFriendsCount](friends#epicgames_friends_getfriendscount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Friends_GetFriendAtIndex](friends#epicgames_friends_getfriendatindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Friends_GetStatus

**Epic Online Services Function:** [EOS_Friends_GetStatus](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_GetStatus/index.html)

This function retrieves the friendship status between the local user and another user.

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_GetStatus(accountID, accountID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged in user|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user whose friendship status with the local user is being queried|

<br>

 <br>

<br>

**Returns:**

> [EpicGames_Friendship_Status](friends#epicgames_friendship_status)

<br>

**Example:**

```gml
if(EpicGames_Friends_GetStatus(accountID,accountID_target) == EpicGames_FS_Friends)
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

# EpicGames_Friends_QueryFriends

**Epic Online Services Function:** [EOS_Friends_QueryFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_QueryFriends/index.html)

This function starts an asynchronous task that reads the user's friends list from the backend service, caching it for future use.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Friends_GetFriendAtIndex](friends#epicgames_friends_getfriendatindex)
* [EpicGames_Friends_GetFriendsCount](friends#epicgames_friends_getfriendscount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_QueryFriends(accountID)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user whose friends list you want to retrieve|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Friends_QueryFriends"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_QueryFriends(accountID);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Friends_QueryFriends")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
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

# EpicGames_Friends_RejectInvite

**Epic Online Services Function:** [EOS_Friends_RejectInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_RejectInvite/index.html)

This function starts an asynchronous task that rejects a friend invitation from another user. The completion delegate is executed after the backend response has been received.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_RejectInvite(accountID, accountID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user who is rejecting a friends list invitation|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who sent the friends list invitation|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Friends_RejectInvite"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_RejectInvite(accountID, accountID_target);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Friends_RejectInvite")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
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

# EpicGames_Friends_RemoveNotifyFriendsUpdate

**Epic Online Services Function:** [EOS_Friends_RemoveNotifyFriendsUpdate](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_RemoveNotifyFriendsUpdate/index.html)

This function stop listening for friends changes on a previously bound handler.

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_RemoveNotifyFriendsUpdate(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (return by [EpicGames_Friends_AddNotifyFriendsUpdate](friends#epicgames_friends_addnotifyfriendsupdate))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
handle = EpicGames_Friends_AddNotifyFriendsUpdate();
//...
//...later
//...
EpicGames_Friends_RemoveNotifyFriendsUpdate(handle);
```
The code sample above enables the friend update notifications ([EpicGames_Friends_AddNotifyFriendsUpdate](friends#epicgames_friends_addnotifyfriendsupdate)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Friends_SendInvite

**Epic Online Services Function:** [EOS_Friends_SendInvite](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Friends/EOS_Friends_SendInvite/index.html)

This function starts an asynchronous task that sends a friend invitation to another user. The completion delegate is executed after the backend response has been received. It does not indicate that the target user has responded to the friend invitation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Friends_SendInvite(accountID, accountID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user who is sending the friends list invitation|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who is receiving the friends list invitation|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Friends_SendInvite"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Friends_SendInvite(accountID, accountID_target);
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Friends_SendInvite")
if (async_load[? "identifier"] == identifier)
{
    if (async_load[? "status"] == EpicGames_Success)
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

# EpicGames_Friendship_Status

**Epic Online Services Enum:** [EOS_EFriendsStatus](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-friends-status)

These constants are used to describe the friendship status with a given account.

These constants are referenced by the following functions:

* [EpicGames_Friends_AddNotifyFriendsUpdate](friends#epicgames_friends_addnotifyfriendsupdate)
* [EpicGames_Friends_GetStatus](friends#epicgames_friends_getstatus)

<br>

|Member|Description|
|----|----|
|`EpicGames_FS_NotFriends`|The two accounts have no friendship status|
|`EpicGames_FS_InviteSent`|The local account has sent a friend invite to the other account|
|`EpicGames_FS_InviteReceived`|The other account has sent a friend invite to the local account|
|`EpicGames_FS_Friends`|The accounts have accepted friendship|

<br>