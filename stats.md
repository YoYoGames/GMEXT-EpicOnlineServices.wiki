<a id="top"></a>

# **Stats**

**Epic Online Services Interface:** [Stats Interface](https://dev.epicgames.com/docs/game-services/eos-stats-interface)

The [Stats Interface](https://dev.epicgames.com/docs/game-services/eos-stats-interface) provides the ability to manage users' stats for an application - any statistical data you want to track, such as items collected, fastest completion time, or number of victories. Stats are commonly used to drive [Achievements](achievements) unlock conditions and [Leaderboards](leaderboards) rankings.

## Functions

These functions are provided for handling stats:

* [eos_stats_ingest_stat](stats#eos_stats_ingest_stat)
* [eos_stats_query_stats](stats#eos_stats_query_stats)
* [eos_stats_get_stats_count](stats#eos_stats_get_stats_count)
* [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index)
* [eos_stats_copy_stat_by_name](stats#eos_stats_copy_stat_by_name)

## Structs

These are the structs used by this module:

* [EpicStatsStat](stats#epicstatsstat)
* [EpicStatsIngestStatCallbackInfo](stats#epicstatsingeststatcallbackinfo)
* [EpicStatsQueryStatsCallbackInfo](stats#epicstatsquerystatscallbackinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_ingest_stat

**Epic Online Services Function:** [EOS_Stats_IngestStat](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_IngestStat/index.html)

This function ingests a stat by the amount specified in `ingest_amount`. When the operation completes and the callback fires, the stat will have been uploaded to the backend for processing. The stat may not be reflected immediately, and an achievement built on top of it may take a while to unlock once the stat has actually landed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_stats_ingest_stat(local_user_id, target_user_id, stat_name, ingest_amount, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting the ingest.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stat is being ingested.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the stat to ingest, as configured in the Developer Portal.|
|ingest_amount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Amount to ingest for the stat.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the ingest completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called with a single result struct once the ingest completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicStatsIngestStatCallbackInfo](stats#epicstatsingeststatcallbackinfo)||

<br>

**Example:**

```gml
eos_stats_ingest_stat(local_user_id, local_user_id, "Enemies_Killed", 1, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message("Stat ingested");
    }
});
```
The above code ingests one unit of the `Enemies_Killed` stat for the local user.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_query_stats

**Epic Online Services Function:** [EOS_Stats_QueryStats](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_QueryStats/index.html)

This function queries a list of stats for a specific player and caches the result. Once the callback fires with `EpicResult.Success`, use [eos_stats_get_stats_count](stats#eos_stats_get_stats_count), [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index), or [eos_stats_copy_stat_by_name](stats#eos_stats_copy_stat_by_name) to read the cached values.

> [!NOTE]
>
>  This function always queries every stat configured for the product; there is no way to narrow the query to specific stat names.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_stats_query_stats(local_user_id, target_user_id, start_time, end_time, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting the stats.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stats are being retrieved.|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp to start the query range at.|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp to end the query range at.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called with a single result struct once the query completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicStatsQueryStatsCallbackInfo](stats#epicstatsquerystatscallbackinfo)||

<br>

**Example:**

```gml
eos_stats_query_stats(local_user_id, local_user_id, 0, 0, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _count = eos_stats_get_stats_count(_result.target_user_id);
        for (var i = 0; i < _count; i++)
        {
            var _stat = eos_stats_copy_stat_by_index(_result.target_user_id, i);
            show_debug_message(_stat.name + " = " + string(_stat.value));
        }
    }
});
```
The above code queries all stats for the local user and prints their cached values.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_get_stats_count

**Epic Online Services Function:** [EOS_Stats_GetStatsCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_GetStatsCount/index.html)

This function fetches the number of stats cached locally for a user. Requires a previous successful call to [eos_stats_query_stats](stats#eos_stats_query_stats).

<br>

**Syntax:**

> ```gml
> eos_stats_get_stats_count(target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose cached stat count is being read.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_stats_get_stats_count(target_user_id);
```
The above code returns the number of cached stats for `target_user_id`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_copy_stat_by_index

**Epic Online Services Function:** [EOS_Stats_CopyStatByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByIndex/index.html)

This function copies a cached stat by index. Requires a previous successful call to [eos_stats_query_stats](stats#eos_stats_query_stats).

<br>

**Syntax:**

> ```gml
> eos_stats_copy_stat_by_index(target_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID who owns the stat.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the stat to retrieve from the cache, between 0 and [eos_stats_get_stats_count](stats#eos_stats_get_stats_count) minus one.|

<br>

**Returns:**

> [EpicStatsStat](stats#epicstatsstat)

> [!NOTE]
>
>  Returns `undefined` if the index is out of range or the stat could not be copied.

<br>

**Example:**

```gml
var _count = eos_stats_get_stats_count(target_user_id);
for (var i = 0; i < _count; i++)
{
    var _stat = eos_stats_copy_stat_by_index(target_user_id, i);
    show_debug_message(_stat.name + " = " + string(_stat.value));
}
```
The above code iterates and prints every cached stat for `target_user_id`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_stats_copy_stat_by_name

**Epic Online Services Function:** [EOS_Stats_CopyStatByName](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Stats/EOS_Stats_CopyStatByName/index.html)

This function copies a cached stat by name. Requires a previous successful call to [eos_stats_query_stats](stats#eos_stats_query_stats).

<br>

**Syntax:**

> ```gml
> eos_stats_copy_stat_by_name(target_user_id, name)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID who owns the stat.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the stat to retrieve from the cache.|

<br>

**Returns:**

> [EpicStatsStat](stats#epicstatsstat)

> [!NOTE]
>
>  Returns `undefined` if no cached stat matches `name`.

<br>

**Example:**

```gml
var _stat = eos_stats_copy_stat_by_name(target_user_id, "Enemies_Killed");
if (!is_undefined(_stat)) show_debug_message(string(_stat.value));
```
The above code reads the cached `Enemies_Killed` stat for `target_user_id`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicStatsStat

A single cached stat value, returned by [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index)/[eos_stats_copy_stat_by_name](stats#eos_stats_copy_stat_by_name).

This struct is referenced by the following functions:

* [eos_stats_copy_stat_by_index](stats#eos_stats_copy_stat_by_index)
* [eos_stats_copy_stat_by_name](stats#eos_stats_copy_stat_by_name)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat.|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the start of the query range this value was aggregated over.|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the end of the query range this value was aggregated over.|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The stat's current aggregated value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicStatsIngestStatCallbackInfo

Result passed to the callback of [eos_stats_ingest_stat](stats#eos_stats_ingest_stat).

This struct is referenced by the following functions:

* [eos_stats_ingest_stat](stats#eos_stats_ingest_stat)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` on success; any other value is an error.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who requested the ingest.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID for the user whose stat was ingested.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicStatsQueryStatsCallbackInfo

Result passed to the callback of [eos_stats_query_stats](stats#eos_stats_query_stats).

This struct is referenced by the following functions:

* [eos_stats_query_stats](stats#eos_stats_query_stats)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` on success; any other value is an error.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who requested the query.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose stats were queried.|

<br>


---
