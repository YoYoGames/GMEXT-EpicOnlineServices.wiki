<a id="top"></a>

# **Achievements**

**Epic Online Services Interface:** [Achievements Interface](https://dev.epicgames.com/docs/game-services/achievements)

The **[Achievements Interface](https://dev.epicgames.com/docs/game-services/achievements)** provides a way for developers to retrieve data about a player's Epic Online Services achievements, unlock achievements for that player, and retrieve data about all of the Epic Online Services achievements belonging to an application.

## Functions

These functions are provided for handling achievements:

* [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2)
* [eos_achievements_copy_achievement_definition_v2_by_achievement_id](achievements#eos_achievements_copy_achievement_definition_v2_by_achievement_id)
* [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index)
* [eos_achievements_copy_player_achievement_by_achievement_id](achievements#eos_achievements_copy_player_achievement_by_achievement_id)
* [eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index)
* [eos_achievements_get_achievement_definition_count](achievements#eos_achievements_get_achievement_definition_count)
* [eos_achievements_get_player_achievement_count](achievements#eos_achievements_get_player_achievement_count)
* [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions)
* [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements)
* [eos_achievements_remove_notify_achievements_unlocked](achievements#eos_achievements_remove_notify_achievements_unlocked)
* [eos_achievements_unlock_achievement](achievements#eos_achievements_unlock_achievement)

## Structs

These are the structures used by this API:

* [AchievementDefinition](achievements#achievementdefinition)
* [PlayerAchievement](achievements#playerachievement)
* [PlayerStatInfo](achievements#playerstatinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_add_notify_achievements_unlocked_v2

**Epic Online Services Function:** [EOS_Achievements_AddNotifyAchievementsUnlockedV2](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_AddNotifyAchievementsUnlockedV2/index.html)

This function registers to receive achievement unlocked notifications.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_add_notify_achievements_unlocked_v2()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_achievements_add_notify_achievements_unlocked_v2"`|
|unlock_time|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|POSIX timestamp when the achievement was unlocked|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement ID for the achievement that was unlocked. Pass this to [eos_achievements_copy_player_achievement_by_achievement_id](achievements#eos_achievements_copy_player_achievement_by_achievement_id) to get the full achievement information.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who received the unlocked achievements notification|

<br>

**Example:**

```gml
identifier = eos_achievements_add_notify_achievements_unlocked_v2();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_achievements_add_notify_achievements_unlocked_v2")
if(async_load[? "identifier"] == identifier)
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

# eos_achievements_copy_achievement_definition_v2_by_achievement_id

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyAchievementDefinitionV2ByAchi/index.html)

This function fetches an [AchievementDefinition](achievements#achievementdefinition) from a given achievement ID.

> [!NOTE]
>
>  Requires a previous call to [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_achievement_definition_v2_by_achievement_id(achievement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID to look for when copying the definition from the cache|

<br>

 <br>

<br>

**Returns:**

> [AchievementDefinition](achievements#achievementdefinition)

<br>

**Example:**

```gml
var _struct = eos_achievements_copy_achievement_definition_v2_by_achievement_id("MyAchievement1");
if(_struct.status == EOS_RESULT.SUCCESS)
{
    var _achievement_id = _struct.achievement_id;
}
```
The above code will show an example of how the function should be used. The achievement definition data is returned providing an achievement ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_achievement_definition_v2_by_index

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionV2ByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyAchievementDefinitionV2ByIndex/index.html)

This function fetches an [AchievementDefinition](achievements#achievementdefinition) from a given index.

> [!NOTE]
>
>  Requires a previous call to [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_achievement_definition_v2_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the achievement definition to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [AchievementDefinition](achievements#achievementdefinition)

<br>

**Example:**

```gml
for(var i = 0 ; i < eos_achievements_get_achievement_definition_count() ; i ++)
{
    var _struct = eos_achievements_copy_achievement_definition_v2_by_index(i);
    if(_struct.status == EOS_RESULT.SUCCESS)
    {
        var _achievement_id = _struct.achievement_id;
    }
}
```
The above code shows an example of how the function should be used. The achievement definition data is returned providing an achievement index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_player_achievement_by_achievement_id

**Epic Online Services Function:** [EOS_Achievements_CopyPlayerAchievementByAchievementId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyPlayerAchievementByAchievemen/index.html)

This function fetches a player achievement from a given achievement ID.

> [!NOTE]
>
>  Requires a previous call to [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_player_achievement_by_achievement_id(user_id, user_id_target, achievement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who is querying for a player achievement. For a Dedicated Server this value will not be present in the struct.|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievement is to be retrieved|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID to search for when retrieving player achievement data from the cache|

<br>

 <br>

<br>

**Returns:**

> [PlayerAchievement](achievements#playerachievement)

<br>

**Example:**

```gml
var _struct = eos_achievements_copy_player_achievement_by_achievement_id(user_id, user_id_target, achievement_id);
if(_struct.status == EOS_RESULT.SUCCESS)
{
    var _achievement_id = _struct.achievement_id;
}
```
The above code will show an example of how the function should be used. The player achievement data is returned providing an achievement ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_player_achievement_by_index

**Epic Online Services Function:** [EOS_Achievements_CopyPlayerAchievementByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyPlayerAchievementByAchievemen/index.html)

This function fetches a player achievement from a given index.

> [!NOTE]
>
>  Requires a previous call to [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_player_achievement_by_index(user_id, user_id_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who is querying for a player achievement. For a Dedicated Server this value will not be present in the struct.|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievement is to be retrieved|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the player achievement data to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [PlayerAchievement](achievements#playerachievement)

<br>

**Example:**

```gml
for(var i = 0 ; i < eos_achievements_get_player_achievement_count(userID) ; i ++)
{
    var _struct = eos_achievements_copy_player_achievement_by_index(i);
    if(_struct.status == EOS_RESULT.SUCCESS)
    {
        var _achievement_id = _struct.achievement_id;
    }
}
```
The above code will show an example of how the function should be used. The player achievement data is returned providing an achievement index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_get_achievement_definition_count

**Epic Online Services Function:** [EOS_Achievements_GetAchievementDefinitionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_GetAchievementDefinitionCount/index.html)

This function fetches the number of achievement definitions that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_achievements_get_achievement_definition_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < eos_achievements_get_achievement_definition_count() ; i ++)
{
    var _struct = eos_achievements_copy_achievement_definition_v2_by_index(i);
    if(_struct.status == EOS_RESULT.SUCCESS)
    {
        var _achievement_id = _struct.achievement_id;
    }
}
```
The above code will show an example of how the function should be used. After a successful call to [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions), the function [eos_achievements_get_achievement_definition_count](achievements#eos_achievements_get_achievement_definition_count) will return the number of entries in the query array which can then be accessed using the [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_get_player_achievement_count

**Epic Online Services Function:** [EOS_Achievements_GetPlayerAchievementCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_GetPlayerAchievementCount/index.html)

This function fetches the number of player achievements that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_achievements_get_player_achievement_count(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievement count is being retrieved|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < eos_achievements_get_player_achievement_count(userID) ; i ++)
{
    var _struct = eos_achievements_copy_player_achievement_by_index(i);
    if(_struct.status == EOS_RESULT.SUCCESS)
    {
        var _achievement_id = _struct.achievement_id;
    }
}
```
The above code will show an example of how the function should be used. After a successful call to [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements), the function [eos_achievements_get_player_achievement_count](achievements#eos_achievements_get_player_achievement_count) will return the number of entries in the query array which can then be accessed using the [eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_query_definitions

**Epic Online Services Function:** [EOS_Achievements_QueryDefinitions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_QueryDefinitions/index.html)

This function queries for a list of definitions for all existing achievements, including localized text, icon IDs and whether an achievement is hidden.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_achievements_copy_achievement_definition_v2_by_achievement_id](achievements#eos_achievements_copy_achievement_definition_v2_by_achievement_id)
* [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index)
* [eos_achievements_get_achievement_definition_count](achievements#eos_achievements_get_achievement_definition_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_query_definitions(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID for user who is querying definitions.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_achievements_query_definitions"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_achievements_query_definitions(user_id);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_achievements_query_definitions")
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

# eos_achievements_query_player_achievements

**Epic Online Services Function:** [EOS_Achievements_QueryPlayerAchievements](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_QueryPlayerAchievements/index.html)

This function queries for a list of achievements for a specific player, including progress towards completion for each achievement.

Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_achievements_copy_player_achievement_by_achievement_id](achievements#eos_achievements_copy_player_achievement_by_achievement_id)
* [eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index)
* [eos_achievements_get_player_achievement_count](achievements#eos_achievements_get_player_achievement_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_query_player_achievements(user_id, user_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who is querying for player achievements. For a Dedicated Server this value will not be present in the struct.|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievements are to be retrieved|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_achievements_query_player_achievements"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_achievements_query_player_achievements(user_id, user_id);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_achievements_query_player_achievements")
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

# eos_achievements_remove_notify_achievements_unlocked

**Epic Online Services Function:** [EOS_Achievements_RemoveNotifyAchievementsUnlocked](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_RemoveNotifyAchievementsUnlocked/index.html)

This function unregisters from receiving achievement unlocked notifications, should be passed the identifier returned from the function:

* [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2)

<br>

**Syntax:**

> ```gml
> eos_achievements_remove_notify_achievements_unlocked(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification registration handle (returned by [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
handle = eos_achievements_add_notify_achievements_unlocked_v2();
//...
//later...
//...
eos_achievements_remove_notify_achievements_unlocked(handle);
```
The code sample above enables the achievement unlock notifications ([eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_unlock_achievement

**Epic Online Services Function:** [EOS_Achievements_UnlockAchievements](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_UnlockAchievements/index.html)

This function unlocks an achievement for a specific player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_unlock_achievement(user_id, achievement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievements we want to unlock|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID to unlock|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_achievements_unlock_achievement"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_achievements_unlock_achievement();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_achievements_unlock_achievement")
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

# PlayerAchievement

A player achievement is represented by a struct and contains information about a single player achievement.

The status member present in the struct can be represented by one of the following values:

* `EOS_RESULT.SUCCESS` if the information is available and was correctly returned;
* `EOS_RESULT.INVALID_PARAMETERS` (extension internal error, should never be returned);
* `EOS_RESULT.NOT_FOUND` if the achievement definition is not found;
* `EOS_RESULT.INVALID_PRODUCT_USER_ID` if you pass an invalid user ID;

This struct is referenced by the following functions:

* [eos_achievements_copy_player_achievement_by_achievement_id](achievements#eos_achievements_copy_player_achievement_by_achievement_id)
* [eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The result value of the task|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This achievement's unique identifier|
|progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Progress towards completing this achievement (as a percentage)|
|unlock_time|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The POSIX timestamp when the achievement was unlocked. If the achievement has not been unlocked, this value will be `EOS_ACHIEVEMENTS_ACHIEVEMENT_UNLOCKTIME_UNDEFINED`.|
|stat_info_count|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The number of player stat info entries associated with this achievement.|
|stat_info|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayerStatInfo](achievements#playerstatinfo)|Array of [PlayerStatInfo](achievements#playerstatinfo) structures containing information about stat thresholds used to unlock the achievement and the player's current values for those stats|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized display name for the achievement based on this specific player's current progress on the achievement|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized description for the achievement based on this specific player's current progress on the achievement|
|icon_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of an icon to display for the achievement based on this specific player's current progress on the achievement. This value may not be present in the struct if there is no data configured in the developer portal|
|flavor_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized flavor text that can be used by the game in an arbitrary manner. This value may not be present in the struct if there is no data configured in the developer portal|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayerStatInfo

**Epic Online Services Struct:** (EOS_Achievements_StatThresholds)[https://dev.epicgames.com/docs/en-US/api-ref/structs/eos-achievements-stat-thresholds]

This struct contains information about a collection of stat threshold data.

This struct is referenced by the following structs:

* [PlayerAchievement](achievements#playerachievement)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat.|
|api_version|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The API version.|
|current_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current value of the stat.|
|threshold_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value that the stat must surpass to satisfy the requirement for unlocking an achievement.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AchievementDefinition

An achievement definition is represented by a struct and contains information about a single achievement definition with localised text.

  The status member present in the struct can be represented by one of the following values:

* `EOS_RESULT.SUCCESS` if the information is available and was correctly returned;
* `EOS_RESULT.INVALID_PARAMETERS` (extension internal error, should never be returned);
* `EOS_RESULT.NOT_FOUND` if the achievement definition is not found;
* `EOS_RESULT.INVALID_PRODUCT_USER_ID` if any of the user_id options are incorrect;

This struct is referenced by the following functions:

* [eos_achievements_copy_achievement_definition_v2_by_achievement_id](achievements#eos_achievements_copy_achievement_definition_v2_by_achievement_id)
* [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The result value of the task|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID that can be used to uniquely identify the achievement|
|unlocked_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized display name for the achievement when it has been unlocked|
|unlocked_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized description for the achievement when it has been unlocked|
|locked_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized display name for the achievement when it is locked or hidden|
|locked_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized description for the achievement when it is locked or hidden|
|flavor_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized flavor text that can be used by the game in an arbitrary manner. This value may not be present in the struct if there is no data configured in the development portal|
|unlocked_icon_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of an icon to display for the achievement when it is unlocked. This value may not be present in the struct if there is no data configured in the development portal|
|locked_icon_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of an icon to display for the achievement when it is locked or hidden. This value may not be present in the struct if there is no data configured in the development portal|
|is_hidden|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the achievement is hidden; `false` otherwise|

<br>