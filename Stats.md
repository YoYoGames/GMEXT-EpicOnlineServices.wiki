<a id="top"></a>

# **Stats**

**Epic Online Services Interface:** [Stats Interface](https://dev.epicgames.com/docs/game-services/eos-stats-interface)

The [Stats Interface](https://dev.epicgames.com/docs/game-services/eos-stats-interface) provides the ability for developers to manage users' **stats** for an application, which can include any statistical data that a developer wishes to track, such as the number of items collected, the player's fastest completion time for a level, the total number of victories or losses, or the number of times that a user has performed a certain action. You can use stats to determine when to unlock [Achievements](achievements) and how to use rank users in [Leaderboards](leaderboards).

## Functions

These functions are provided for handling stats:

* [EpicGames_Stats_CopyStatByIndex](stats#epicgames_stats_copystatbyindex)
* [EpicGames_Stats_CopyStatByName](stats#epicgames_stats_copystatbyname)
* [EpicGames_Stats_GetStatsCount](stats#epicgames_stats_getstatscount)
* [EpicGames_Stats_IngestStat](stats#epicgames_stats_ingeststat)
* [EpicGames_Stats_QueryStats](stats#epicgames_stats_querystats)

## Structs

These are the structures used by this API:

* [StatData](stats#statdata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Stats_CopyStatByIndex

**Epic Online Services Function:** [EOS_Stats_CopyStatByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByIndex/index.html)

This function fetches a stat from a given index.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Stats_QueryStats](stats#epicgames_stats_querystats) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Stats_CopyStatByIndex(userID_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the stat|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the stat to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [StatData](stats#statdata)

<br>

**Example:**

```gml
var _count = EpicGames_Stats_GetStatsCount(userID_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = EpicGames_Stats_CopyStatByIndex(userID_target, i);
    var Name = _struct.Name;
}
```
The above code shows an example of how the function should be used. The stats data is returned for the provided stat index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Stats_CopyStatByName

**Epic Online Services Function:** [EOS_Stats_CopyStatByName](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByName/index.html)

This function fetches a stat from cached stats by name.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Stats_QueryStats](stats#epicgames_stats_querystats) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Stats_CopyStatByName(user_target, name)
> ```

|Argument|Type|Description|
|----|----|----|
|user_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the stat|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the stat to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [StatData](stats#statdata)

<br>

**Example:**

```gml
var _struct = EpicGames_Stats_CopyStatByName(userID_target, "MyStatName");
var _name = _struct.Name;
```
The above code shows an example of how the function should be used. The stats data is returned for the provided stat name.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Stats_GetStatsCount

**Epic Online Services Function:** [EOS_Stats_GetStatsCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_GetStatsCount/index.html)

This function fetches the number of stats that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Stats_QueryStats](stats#epicgames_stats_querystats) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Stats_GetStatsCount(userID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stats are being counted|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_Stats_GetStatsCount(userID_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = EpicGames_Stats_CopyStatByIndex(userID_target, i);
    var _name = _struct.Name;
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_Stats_QueryStats](stats#epicgames_stats_querystats), the function [EpicGames_Stats_GetStatsCount](stats#epicgames_stats_getstatscount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Stats_CopyStatByIndex](stats#epicgames_stats_copystatbyindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Stats_IngestStat

**Epic Online Services Function:** [EOS_Stats_IngestStat](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_IngestStat/index.html)

This function ingests a stat by the amount specified in Options.

When the operation is complete and the delegate is triggered the stat will be uploaded to the backend to be processed. The stat may not be updated immediately and an achievement using the stat may take a while to be unlocked once the stat has been uploaded.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Stats_IngestStat(userID, userID_target, statName, amount)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting the ingest. Set to `undefined` for dedicated server.|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stat is being ingested|
|statName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the Stat to ingest|
|amount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Amount of the Stat to ingest|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Stats_IngestStat"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Stats_IngestStat(userID, userID, "Leaderboard_Stat", 183);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Stats_IngestStat")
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

# EpicGames_Stats_QueryStats

**Epic Online Services Function:**  [EOS_Stats_QueryStats](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_QueryStats/index.html)

This function queries a list of stats for a specific player.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Stats_CopyStatByIndex](stats#epicgames_stats_copystatbyindex)
* [EpicGames_Stats_CopyStatByName](stats#epicgames_stats_copystatbyname)
* [EpicGames_Stats_GetStatsCount](stats#epicgames_stats_getstatscount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Stats_QueryStats(userID, userID_target, startTime=undefined, endTime=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting the stats. Set to `undefined` for dedicated server.|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stats are being retrieved|
|startTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for start time|
|endTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for end time|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Stats_QueryStats"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Stats_QueryStats();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Stats_QueryStats")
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

# StatData

The stat data is represented by a struct and contains information for a specific stat.

This struct is referenced by the following functions:

* [EpicGames_Stats_CopyStatByIndex](stats#epicgames_stats_copystatbyindex)
* [EpicGames_Stats_CopyStatByName](stats#epicgames_stats_copystatbyname)

<br>

|Member|Type|Description|
|----|----|----|
|Name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat.|
|StartTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not `EpicGames_STATS_TIME_UNDEFINED` then this is the POSIX timestamp for start time.|
|EndTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not `EpicGames_STATS_TIME_UNDEFINED` then this is the POSIX timestamp for end time.|
|Value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current value for the stat.|

<br>