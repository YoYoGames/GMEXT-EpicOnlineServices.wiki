<a id="top"></a>

# **Stats**

**Epic Online Services Interface:** [Stats Interface](https://dev.epicgames.com/docs/game-services/eos-stats-interface)

The [Stats Interface](https://dev.epicgames.com/docs/game-services/eos-stats-interface) provides the ability for developers to manage users' **stats** for an application, which can include any statistical data that a developer wishes to track, such as the number of items collected, the player's fastest completion time for a level, the total number of victories or losses, or the number of times that a user has performed a certain action. You can use stats to determine when to unlock [Achievements](achievements) and how to use rank users in [Leaderboards](leaderboards).

## Functions

These functions are provided for handling stats:

* [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index)
* [eos_stats_copy_stat_by_name](stats#eos_stats_copy_stat_by_name)
* [eos_stats_get_stats_count](stats#eos_stats_get_stats_count)
* [eos_stats_ingest_stat](stats#eos_stats_ingest_stat)
* [eos_stats_query_stats](stats#eos_stats_query_stats)

## Structs

These are the structures used by this API:

* [StatData](stats#statdata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_copy_stat_by_index

**Epic Online Services Function:** [EOS_Stats_CopyStatByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByIndex/index.html)

This function fetches a stat from a given index.

> [!NOTE]
>
>  Requires a previous call to [eos_stats_query_stats](stats#eos_stats_query_stats) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_stats_copy_stat_by_index(user_id_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the stat|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the stat to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [StatData](stats#statdata)

<br>

**Example:**

```gml
var _count = eos_stats_get_stats_count(user_id_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = eos_stats_copy_stat_by_index(user_id_target, i);
    var _name = _struct.name;
}
```
The above code shows an example of how the function should be used. The stats data is returned for the provided stat index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_copy_stat_by_name

**Epic Online Services Function:** [EOS_Stats_CopyStatByName](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByName/index.html)

This function fetches a stat from cached stats by name.

> [!NOTE]
>
>  Requires a previous call to [eos_stats_query_stats](stats#eos_stats_query_stats) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_stats_copy_stat_by_name(user_id_target, name)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the stat|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the stat to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [StatData](stats#statdata)

<br>

**Example:**

```gml
var _struct = eos_stats_copy_stat_by_name(user_id_target, "MyStatName");
var _name = _struct.name;
```
The above code shows an example of how the function should be used. The stats data is returned for the provided stat name.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_get_stats_count

**Epic Online Services Function:** [EOS_Stats_GetStatsCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_GetStatsCount/index.html)

This function fetches the number of stats that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [eos_stats_query_stats](stats#eos_stats_query_stats) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_stats_get_stats_count(user_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stats are being counted|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_stats_get_stats_count(user_id_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = eos_stats_copy_stat_by_index(user_id_target, i);
    var _name = _struct.name;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_stats_query_stats](stats#eos_stats_query_stats), the function [eos_stats_get_stats_count](stats#eos_stats_get_stats_count) will return the number of entries in the query array which can then be accessed using the [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_ingest_stat

**Epic Online Services Function:** [EOS_Stats_IngestStat](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_IngestStat/index.html)

This function ingests a stat by the amount specified in Options.

When the operation is complete and the delegate is triggered the stat will be uploaded to the backend to be processed. The stat may not be updated immediately and an achievement using the stat may take a while to be unlocked once the stat has been uploaded.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_stats_ingest_stat(user_id, user_id_target, stat_name, amount)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting the ingest. Set to `undefined` for dedicated server.|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stat is being ingested|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the Stat to ingest|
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_stats_ingest_stat"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_stats_ingest_stat(user_id, user_id, "Leaderboard_Stat", 183);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_stats_ingest_stat")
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

# eos_stats_query_stats

**Epic Online Services Function:**  [EOS_Stats_QueryStats](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_QueryStats/index.html)

This function queries a list of stats for a specific player.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index)
* [eos_stats_copy_stat_by_name](stats#eos_stats_copy_stat_by_name)
* [eos_stats_get_stats_count](stats#eos_stats_get_stats_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_stats_query_stats(user_id, user_id_target, start_time=undefined, end_time=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting the stats. Set to `undefined` for dedicated server.|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stats are being retrieved|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for start time|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for end time|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_stats_query_stats"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_stats_query_stats();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_stats_query_stats")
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

# StatData

The stat data is represented by a struct and contains information for a specific stat.

> [!NOTE]
>
>  The stat info members are only present in the struct if the request was successful.

This struct is referenced by the following functions:

* [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index)
* [eos_stats_copy_stat_by_name](stats#eos_stats_copy_stat_by_name)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code of the request|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not `EOS_STATS_TIME_UNDEFINED` then this is the POSIX timestamp for start time.|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not `EOS_STATS_TIME_UNDEFINED` then this is the POSIX timestamp for end time.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current value for the stat.|

<br>