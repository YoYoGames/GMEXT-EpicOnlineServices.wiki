<a id="top"></a>

# **Sanctions**

**Epic Online Services Interface:** [Sanctions Interface](https://dev.epicgames.com/docs/game-services/sanctions-interface)

The [Sanctions Interface](https://dev.epicgames.com/docs/game-services/sanctions-interface) manages punitive actions taken against your users. Actions may include temporary or permanent bans from gameplay or communication bans that limit the social aspects of your product for a particular user. You define the disciplinary actions for your product to handle negative behaviour based on your use cases.

## Functions

These functions are provided for handling sanctions:

* [EpicGames_Sanctions_CopyPlayerSanctionByIndex](sanctions#epicgames_sanctions_copyplayersanctionbyindex)
* [EpicGames_Sanctions_GetPlayerSanctionCount](sanctions#epicgames_sanctions_getplayersanctioncount)
* [EpicGames_Sanctions_QueryActivePlayerSanctions](sanctions#epicgames_sanctions_queryactiveplayersanctions)

## Structs

These are the structs used by the Sanctions module:

* [PlayerSanctionData](sanctions#playersanctiondata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Sanctions_CopyPlayerSanctionByIndex

**Epic Online Services Function:** [EOS_Sanctions_CopyPlayerSanctionByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_CopyPlayerSanctionByIndex/index.html)

This function copies an active player sanction.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Sanctions_QueryActivePlayerSanctions](sanctions#epicgames_sanctions_queryactiveplayersanctions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Sanctions_CopyPlayerSanctionByIndex(UserID_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|UserID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the user whose active sanctions are to be copied|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the sanction to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [PlayerSanctionData](sanctions#playersanctiondata)

<br>

**Example:**

```gml
var _count = EpicGames_Sanctions_GetPlayerSanctionCount(UserID_target);
for(var i = 0 ; i < _count ; i++)
{
    EpicGames_Sanctions_CopyPlayerSanctionByIndex(UserID_target, i);
    var Action = struct.Action;
}
```
The above code shows an example of how the function should be used. The player sanction data is returned for the provided index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Sanctions_GetPlayerSanctionCount

**Epic Online Services Function:** [EOS_Sanctions_GetPlayerSanctionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_GetPlayerSanctionCount/index.html)

This function fetches the number of player sanctions that have been retrieved for a given player.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Sanctions_QueryActivePlayerSanctions](sanctions#epicgames_sanctions_queryactiveplayersanctions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Sanctions_GetPlayerSanctionCount(UserID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|UserID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the user whose sanction count should be returned|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_Sanctions_GetPlayerSanctionCount(UserID_target);
for(var i = 0 ; i < _count ; i++)
{
    var _struct = EpicGames_Sanctions_CopyPlayerSanctionByIndex(UserID_target, i);
    var _action = _struct.Action;
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_Sanctions_QueryActivePlayerSanctions](sanctions#epicgames_sanctions_queryactiveplayersanctions), the function [EpicGames_Sanctions_GetPlayerSanctionCount](sanctions#epicgames_sanctions_getplayersanctioncount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Sanctions_CopyPlayerSanctionByIndex](sanctions#epicgames_sanctions_copyplayersanctionbyindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Sanctions_QueryActivePlayerSanctions

**Epic Online Services Function:** [EOS_Sanctions_QueryActivePlayerSanctions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_QueryActivePlayerSanctions/index.html)

This function starts an asynchronous query to retrieve any active sanctions for a specified user.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Sanctions_CopyPlayerSanctionByIndex](sanctions#epicgames_sanctions_copyplayersanctionbyindex)
* [EpicGames_Sanctions_GetPlayerSanctionCount](sanctions#epicgames_sanctions_getplayersanctioncount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Sanctions_QueryActivePlayerSanctions(UserID, UserID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|UserID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who initiated this request. Dedicated servers should set this to null.|
|UserID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the user whose active sanctions are to be retrieved.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Sanctions_QueryActivePlayerSanctions"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Sanctions_QueryActivePlayerSanctions();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Sanctions_QueryActivePlayerSanctions")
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

# PlayerSanctionData

A struct holding the sanction data for a player

This struct is referenced by the following functions:

* [EpicGames_Sanctions_CopyPlayerSanctionByIndex](sanctions#epicgames_sanctions_copyplayersanctionbyindex)

<br>

|Member|Type|Description|
|----|----|----|
|Action|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The action associated with this sanction|
|ReferenceId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for this specific sanction|
|TimeExpires|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the sanction will expire. If the sanction is permanent, this will be 0|
|TimePlaced|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the sanction was placed|

<br>