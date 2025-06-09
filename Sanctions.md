<a id="top"></a>

# **Sanctions**

**Epic Online Services Interface:** [Sanctions Interface](https://dev.epicgames.com/docs/game-services/sanctions-interface)

The [Sanctions Interface](https://dev.epicgames.com/docs/game-services/sanctions-interface) manages punitive actions taken against your users. Actions may include temporary or permanent bans from gameplay or communication bans that limit the social aspects of your product for a particular user. You define the disciplinary actions for your product to handle negative behaviour based on your use cases.

## Functions

These functions are provided for handling sanctions:

* [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index)
* [eos_sanctions_get_player_sanction_count](sanctions#eos_sanctions_get_player_sanction_count)
* [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions)

## Structs

These are the structs used by the Sanctions module:

* [PlayerSanctionData](sanctions#playersanctiondata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sanctions_copy_player_sanction_by_index

**Epic Online Services Function:** [EOS_Sanctions_CopyPlayerSanctionByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_CopyPlayerSanctionByIndex/index.html)

This function copies an active player sanction.

> [!NOTE]
>
>  Requires a previous call to [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_sanctions_copy_player_sanction_by_index(user_id_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the user whose active sanctions are to be copied|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the sanction to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [PlayerSanctionData](sanctions#playersanctiondata)

<br>

**Example:**

```gml
var _count = eos_sanctions_get_player_sanction_count(user_id_target);
for(var i = 0 ; i < _count ; i++)
{
    eos_sanctions_copy_player_sanction_by_index(user_id_target, i);
    var _action = _struct.action;
}
```
The above code shows an example of how the function should be used. The player sanction data is returned for the provided index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sanctions_get_player_sanction_count

**Epic Online Services Function:** [EOS_Sanctions_GetPlayerSanctionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_GetPlayerSanctionCount/index.html)

This function fetches the number of player sanctions that have been retrieved for a given player.

> [!NOTE]
>
>  Requires a previous call to [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_sanctions_get_player_sanction_count(user_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the user whose sanction count should be returned|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_sanctions_get_player_sanction_count(user_id_target);
for(var i = 0 ; i < _count ; i++)
{
    var _struct = eos_sanctions_copy_player_sanction_by_index(user_id_target, i);
    var _action = _struct.action;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions), the function [eos_sanctions_get_player_sanction_count](sanctions#eos_sanctions_get_player_sanction_count) will return the number of entries in the query array which can then be accessed using the [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sanctions_query_active_player_sanctions

**Epic Online Services Function:** [EOS_Sanctions_QueryActivePlayerSanctions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_QueryActivePlayerSanctions/index.html)

This function starts an asynchronous query to retrieve any active sanctions for a specified user.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index)
* [eos_sanctions_get_player_sanction_count](sanctions#eos_sanctions_get_player_sanction_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_sanctions_query_active_player_sanctions(user_id, user_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who initiated this request. Dedicated servers should set this to an empty string.|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the user whose active sanctions are to be retrieved.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_sanctions_query_active_player_sanctions"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_sanctions_query_active_player_sanctions();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_sanctions_query_active_player_sanctions")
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

# PlayerSanctionData

A struct holding the sanction data for a player

This struct is referenced by the following functions:

* [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|action|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The action associated with this sanction|
|reference_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for this specific sanction|
|time_expires|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the sanction will expire. If the sanction is permanent, this will be 0|
|time_placed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the sanction was placed|

<br>