<a id="top"></a>

# **Achievements**

**Epic Online Services Interface:** [Achievements Interface](https://dev.epicgames.com/docs/game-services/achievements)

The **[Achievements Interface](https://dev.epicgames.com/docs/game-services/achievements)** provides a way for developers to retrieve data about a player's Epic Online Services achievements, unlock achievements for that player, and retrieve data about all of the Epic Online Services achievements belonging to an application.

## Functions

These functions are provided for handling achievements:

* [EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](achievements#epicgames_achievements_addnotifyachievementsunlockedv2)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId](achievements#epicgames_achievements_copyachievementdefinitionv2byachievementid)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](achievements#epicgames_achievements_copyachievementdefinitionv2byindex)
* [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](achievements#epicgames_achievements_copyplayerachievementbyachievementid)
* [EpicGames_Achievements_CopyPlayerAchievementByIndex](achievements#epicgames_achievements_copyplayerachievementbyindex)
* [EpicGames_Achievements_GetAchievementDefinitionCount](achievements#epicgames_achievements_getachievementdefinitioncount)
* [EpicGames_Achievements_GetPlayerAchievementCount](achievements#epicgames_achievements_getplayerachievementcount)
* [EpicGames_Achievements_QueryDefinitions](achievements#epicgames_achievements_querydefinitions)
* [EpicGames_Achievements_QueryPlayerAchievements](achievements#epicgames_achievements_queryplayerachievements)
* [EpicGames_Achievements_RemoveNotifyAchievementsUnlocked](achievements#epicgames_achievements_removenotifyachievementsunlocked)
* [EpicGames_Achievements_UnlockAchievement](achievements#epicgames_achievements_unlockachievement)

## Structs

These are the structures used by this API:

* [AchievementDefinition](achievements#achievementdefinition)
* [PlayerAchievement](achievements#playerachievement)
* [PlayerStatInfo](achievements#playerstatinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_AddNotifyAchievementsUnlockedV2

**Epic Online Services Function:** [EOS_Achievements_AddNotifyAchievementsUnlockedV2](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_AddNotifyAchievementsUnlockedV2/index.html)

This function registers to receive achievement unlocked notifications.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_AddNotifyAchievementsUnlockedV2()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Achievements_AddNotifyAchievementsUnlockedV2"`|
|UnlockTime|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|POSIX timestamp when the achievement was unlocked|
|AchievementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Achievement ID for the achievement that was unlocked. Pass this to [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](achievements#epicgames_achievements_copyplayerachievementbyachievementid) to get the full achievement information.|
|UserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who received the unlocked achievements notification|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_AddNotifyAchievementsUnlockedV2();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Achievements_AddNotifyAchievementsUnlockedV2")
if(async_load[? "identifier"] == identifier)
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

# EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyAchievementDefinitionV2ByAchi/index.html)

This function fetches an [AchievementDefinition](achievements#achievementdefinition) from a given achievement ID.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Achievements_QueryDefinitions](achievements#epicgames_achievements_querydefinitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId(AchievementId)
> ```

|Argument|Type|Description|
|----|----|----|
|AchievementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID to look for when copying the definition from the cache|

<br>

 <br>

<br>

**Returns:**

> [AchievementDefinition](achievements#achievementdefinition)

<br>

**Example:**

```gml
var _struct = EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId("MyAchievement1");
if(_struct.status == EpicGames_Success)
{
    var _achievement_id = _struct.AchievementId;
}
```
The above code will show an example of how the function should be used. The achievement definition data is returned providing an achievement ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionV2ByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyAchievementDefinitionV2ByIndex/index.html)

This function fetches an [AchievementDefinition](achievements#achievementdefinition) from a given index.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Achievements_QueryDefinitions](achievements#epicgames_achievements_querydefinitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex(index)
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
for(var i = 0 ; i < EpicGames_Achievements_GetAchievementDefinitionCount() ; i ++)
{
    var _struct = EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex(i);
    if(_struct.status == EpicGames_Success)
    {
         var _achievement_id = _struct.AchievementId;
    }
}
```
The above code shows an example of how the function should be used. The achievement definition data is returned providing an achievement index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_CopyPlayerAchievementByAchievementId

**Epic Online Services Function:** [EOS_Achievements_CopyPlayerAchievementByAchievementId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyPlayerAchievementByAchievemen/index.html)

This function fetches a player achievement from a given achievement ID.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Achievements_QueryPlayerAchievements](achievements#epicgames_achievements_queryplayerachievements) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_CopyPlayerAchievementByAchievementId(userID, userID_target, achievementID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who is querying for a player achievement. For a Dedicated Server this should be null.|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievement is to be retrieved.|
|achievementID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID to search for when retrieving player achievement data from the cache.|

<br>

 <br>

<br>

**Returns:**

> [PlayerAchievement](achievements#playerachievement)

<br>

**Example:**

```gml
var _struct = EpicGames_Achievements_CopyPlayerAchievementByAchievementId(userID, userID_target, achievementID);
if(struct.status == EpicGames_Success)
{
    var _achievementd = _struct.AchievementId;
}
```
The above code will show an example of how the function should be used. The player achievement data is returned providing an achievement ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_CopyPlayerAchievementByIndex

**Epic Online Services Function:** [EOS_Achievements_CopyPlayerAchievementByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_CopyPlayerAchievementByAchievemen/index.html)

This function fetches a player achievement from a given index.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Achievements_QueryPlayerAchievements](achievements#epicgames_achievements_queryplayerachievements) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_CopyPlayerAchievementByIndex(userID, userID_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who is querying for a player achievement. For a Dedicated Server this should be null.|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievement is to be retrieved.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the player achievement data to retrieve from the cache.|

<br>

 <br>

<br>

**Returns:**

> [PlayerAchievement](achievements#playerachievement)

<br>

**Example:**

```gml
for(var i = 0 ; i < EpicGames_Achievements_GetPlayerAchievementCount(userID) ; i ++)
{
    var _struct = EpicGames_Achievements_CopyPlayerAchievementByIndex(i);
    if(_struct.status == EpicGames_Success)
    {
         var _achievement_id = _struct.AchievementId;
    }
}
```
The above code will show an example of how the function should be used. The player achievement data is returned providing an achievement index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_GetAchievementDefinitionCount

**Epic Online Services Function:** [EOS_Achievements_GetAchievementDefinitionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_GetAchievementDefinitionCount/index.html)

This function fetches the number of achievement definitions that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Achievements_QueryDefinitions](achievements#epicgames_achievements_querydefinitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_GetAchievementDefinitionCount()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < EpicGames_Achievements_GetAchievementDefinitionCount() ; i ++)
{
    var _struct = EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex(i);
    if(_struct.status == EpicGames_Success)
    {
         var _achievement_id = _struct.AchievementId;
    }
}
```
The above code will show an example of how the function should be used. After a successful call to [EpicGames_Achievements_QueryDefinitions](achievements#epicgames_achievements_querydefinitions), the function [EpicGames_Achievements_GetAchievementDefinitionCount](achievements#epicgames_achievements_getachievementdefinitioncount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](achievements#epicgames_achievements_copyachievementdefinitionv2byindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_GetPlayerAchievementCount

**Epic Online Services Function:** [EOS_Achievements_GetPlayerAchievementCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_GetPlayerAchievementCount/index.html)

This function fetches the number of player achievements that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Achievements_QueryPlayerAchievements](achievements#epicgames_achievements_queryplayerachievements) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_GetPlayerAchievementCount(userID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievement count is being retrieved.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for(var i = 0 ; i < EpicGames_Achievements_GetPlayerAchievementCount(userID) ; i ++)
{
    var _struct = EpicGames_Achievements_CopyPlayerAchievementByIndex(i);
    if(_struct.status == EpicGames_Success)
    {
         var _achievement_id = _struct.AchievementId;
    }
}
```
The above code will show an example of how the function should be used. After a successful call to [EpicGames_Achievements_QueryPlayerAchievements](achievements#epicgames_achievements_queryplayerachievements), the function [EpicGames_Achievements_GetPlayerAchievementCount](achievements#epicgames_achievements_getplayerachievementcount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Achievements_CopyPlayerAchievementByIndex](achievements#epicgames_achievements_copyplayerachievementbyindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_QueryDefinitions

**Epic Online Services Function:** [EOS_Achievements_QueryDefinitions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_QueryDefinitions/index.html)

This function queries for a list of definitions for all existing achievements, including localized text, icon IDs and whether an achievement is hidden.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId](achievements#epicgames_achievements_copyachievementdefinitionv2byachievementid)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](achievements#epicgames_achievements_copyachievementdefinitionv2byindex)
* [EpicGames_Achievements_GetAchievementDefinitionCount](achievements#epicgames_achievements_getachievementdefinitioncount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_QueryDefinitions(userId)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID for user who is querying definitions.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Achievements_QueryDefinitions"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_QueryDefinitions(userId);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Achievements_QueryDefinitions")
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

# EpicGames_Achievements_QueryPlayerAchievements

**Epic Online Services Function:** [EOS_Achievements_QueryPlayerAchievements](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_QueryPlayerAchievements/index.html)

This function queries for a list of achievements for a specific player, including progress towards completion for each achievement.

Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](achievements#epicgames_achievements_copyplayerachievementbyachievementid)
* [EpicGames_Achievements_CopyPlayerAchievementByIndex](achievements#epicgames_achievements_copyplayerachievementbyindex)
* [EpicGames_Achievements_GetPlayerAchievementCount](achievements#epicgames_achievements_getplayerachievementcount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_QueryPlayerAchievements(userID, userID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user who is querying for player achievements. For a Dedicated Server this should be null.|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievements are to be retrieved.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Achievements_QueryPlayerAchievements"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_QueryPlayerAchievements(userID, userID);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Achievements_QueryPlayerAchievements")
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

# EpicGames_Achievements_RemoveNotifyAchievementsUnlocked

**Epic Online Services Function:** [EOS_Achievements_RemoveNotifyAchievementsUnlocked](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_RemoveNotifyAchievementsUnlocked/index.html)

This function unregisters from receiving achievement unlocked notifications, should be passed the identifier returned from the function:

* [EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](achievements#epicgames_achievements_addnotifyachievementsunlockedv2)

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_RemoveNotifyAchievementsUnlocked(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification registration handle (returned by [EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](achievements#epicgames_achievements_addnotifyachievementsunlockedv2))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
handle = EpicGames_Achievements_AddNotifyAchievementsUnlockedV2();
//...
//later...
//...
EpicGames_Achievements_RemoveNotifyAchievementsUnlocked(handle);
```
The code sample above enables the achievement unlock notifications ([EpicGames_Achievements_AddNotifyAchievementsUnlockedV2](achievements#epicgames_achievements_addnotifyachievementsunlockedv2)) and later disables them by referring to the previous generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Achievements_UnlockAchievement

**Epic Online Services Function:** [EOS_Achievements_UnlockAchievements](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Achievements/EOS_Achievements_UnlockAchievements/index.html)

This function unlocks an achievement for a specific player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Achievements_UnlockAchievement(userID, AchievementID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose achievements we want to unlock.|
|AchievementID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID to unlock.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Achievements_UnlockAchievement"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Achievements_UnlockAchievement();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Achievements_UnlockAchievement")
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

# PlayerAchievement

A player achievement is represented by a struct and contains information about a single player achievement.

The status member present in the struct can be represented by one of the following values:

* `EpicGames_Success` if the information is available and was correctly returned;
* `EpicGames_InvalidParameters` (extension internal error, should never be returned);
* `EpicGames_NotFound` if the achievement definition is not found;
* `EpicGames_Invalid_ProductUserID` if you pass an invalid user ID;

This struct is referenced by the following functions:

* [EpicGames_Achievements_CopyPlayerAchievementByAchievementId](achievements#epicgames_achievements_copyplayerachievementbyachievementid)
* [EpicGames_Achievements_CopyPlayerAchievementByIndex](achievements#epicgames_achievements_copyplayerachievementbyindex)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The result value of the task|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|AchievementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This achievement's unique identifier|
|Progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Progress towards completing this achievement (as a percentage)|
|UnlockTime|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The POSIX timestamp when the achievement was unlocked. If the achievement has not been unlocked, this value will be `EpicGames_ACHIEVEMENTS_ACHIEVEMENT_UNLOCKTIME_UNDEFINED`.|
|StatInfoCount|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The number of player stat info entries associated with this achievement.|
|StatInfo|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayerStatInfo](achievements#playerstatinfo)|Array of [PlayerStatInfo](achievements#playerstatinfo) structures containing information about stat thresholds used to unlock the achievement and the player's current values for those stats|
|DisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized display name for the achievement based on this specific player's current progress on the achievement|
|Description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized description for the achievement based on this specific player's current progress on the achievement|
|IconURL|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of an icon to display for the achievement based on this specific player's current progress on the achievement. This may be null if there is no data configured in the developer portal|
|FlavorText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized flavor text that can be used by the game in an arbitrary manner. This may be null if there is no data configured in the developer portal|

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
|Name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat.|
|ApiVersion|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The API version.|
|CurrentValue|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current value of the stat.|
|ThresholdValue|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value that the stat must surpass to satisfy the requirement for unlocking an achievement.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AchievementDefinition

An achievement definition is represented by a struct and contains information about a single achievement definition with localised text.

  The status member present in the struct can be represented by one of the following values:

* `EpicGames_Success` if the information is available and was correctly returned;
* `EpicGames_InvalidParameters` (extension internal error, should never be returned);
* `EpicGames_NotFound` if the achievement definition is not found;
* `EpicGames_Invalid_ProductUserID` if any of the userid options are incorrect;

This struct is referenced by the following functions:

* [EpicGames_Achievements_CopyAchievementDefinitionV2ByAchievementId](achievements#epicgames_achievements_copyachievementdefinitionv2byachievementid)
* [EpicGames_Achievements_CopyAchievementDefinitionV2ByIndex](achievements#epicgames_achievements_copyachievementdefinitionv2byindex)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The result value of the task|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|AchievementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Achievement ID that can be used to uniquely identify the achievement|
|UnlockedDisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized display name for the achievement when it has been unlocked|
|UnlockedDescription|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized description for the achievement when it has been unlocked|
|LockedDisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized display name for the achievement when it is locked or hidden|
|LockedDescription|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized description for the achievement when it is locked or hidden|
|FlavorText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized flavor text that can be used by the game in an arbitrary manner. This may be null if there is no data configured in the development portal|
|UnlockedIconURL|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of an icon to display for the achievement when it is unlocked. This may be null if there is no data configured in the development portal|
|LockedIconURL|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of an icon to display for the achievement when it is locked or hidden. This may be null if there is no data configured in the development portal|
|bIsHidden|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the achievement is hidden; `false` otherwise|

<br>