<a id="top"></a>

# **Leaderboards**

**Epic Online Services Interface:** [Leaderboards Interface](https://dev.epicgames.com/docs/game-services/eos-leaderboards-interface)

The Leaderboards Interface lets you query leaderboard definitions, top ranks, and specific users' scores.
Leaderboards are driven by stats - see [Stats](stats) for ingesting the values leaderboards rank.

> [!NOTE]
>
>  Query before you read: [eos_leaderboards_query_definitions](leaderboards#eos_leaderboards_query_definitions) populates the definition
> accessors, [eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks) populates the record accessors, and
> [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores) populates the user-score accessors.

## Functions

Provided functions:

* [eos_leaderboards_query_definitions](leaderboards#eos_leaderboards_query_definitions)
* [eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks)
* [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores)
* [eos_leaderboards_get_definition_count](leaderboards#eos_leaderboards_get_definition_count)
* [eos_leaderboards_get_record_count](leaderboards#eos_leaderboards_get_record_count)
* [eos_leaderboards_get_user_score_count](leaderboards#eos_leaderboards_get_user_score_count)
* [eos_leaderboards_copy_definition_by_index](leaderboards#eos_leaderboards_copy_definition_by_index)
* [eos_leaderboards_copy_definition_by_id](leaderboards#eos_leaderboards_copy_definition_by_id)
* [eos_leaderboards_copy_record_by_index](leaderboards#eos_leaderboards_copy_record_by_index)
* [eos_leaderboards_copy_record_by_user_id](leaderboards#eos_leaderboards_copy_record_by_user_id)
* [eos_leaderboards_copy_user_score_by_index](leaderboards#eos_leaderboards_copy_user_score_by_index)

## Structs

These are the structs used by this module:

* [EpicLeaderboardStatQuery](leaderboards#epicleaderboardstatquery)
* [EpicLeaderboardsQueryDefinitionsCallbackInfo](leaderboards#epicleaderboardsquerydefinitionscallbackinfo)
* [EpicLeaderboardsQueryRanksCallbackInfo](leaderboards#epicleaderboardsqueryrankscallbackinfo)
* [EpicLeaderboardsQueryUserScoresCallbackInfo](leaderboards#epicleaderboardsqueryuserscorescallbackinfo)
* [EpicLeaderboardDefinition](leaderboards#epicleaderboarddefinition)
* [EpicLeaderboardRecord](leaderboards#epicleaderboardrecord)
* [EpicLeaderboardUserScore](leaderboards#epicleaderboarduserscore)

## Constants

These are the constants used by this module:

* [EpicLeaderboardAggregation](leaderboards#epicleaderboardaggregation)
* [macros](leaderboards#macros)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_query_definitions

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardDefinitions](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-query-leaderboard-definitions)

Queries the list of leaderboard definitions for the running application. Call this before using
[eos_leaderboards_get_definition_count](leaderboards#eos_leaderboards_get_definition_count), [eos_leaderboards_copy_definition_by_index](leaderboards#eos_leaderboards_copy_definition_by_index)
or [eos_leaderboards_copy_definition_by_id](leaderboards#eos_leaderboards_copy_definition_by_id).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_query_definitions(local_user_id, start_time, end_time, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user querying the definitions.|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp to restrict the query to, or [macros](leaderboards#macros)'s `EOS_LEADERBOARDS_TIME_UNDEFINED` for no lower bound.|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp to restrict the query to, or [macros](leaderboards#macros)'s `EOS_LEADERBOARDS_TIME_UNDEFINED` for no upper bound.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Function invoked when the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once when the definitions query completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLeaderboardsQueryDefinitionsCallbackInfo](leaderboards#epicleaderboardsquerydefinitionscallbackinfo)|The result of the query.|

<br>

**Example:**

```gml
eos_leaderboards_query_definitions(local_user_id, EOS_LEADERBOARDS_TIME_UNDEFINED, EOS_LEADERBOARDS_TIME_UNDEFINED, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message($"Loaded {eos_leaderboards_get_definition_count()} leaderboard definitions");
    }
});
```
The above code queries every leaderboard definition, with no time restriction.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_query_ranks

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardRanks](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-query-leaderboard-ranks)

Queries the top-ranked entries (records) for a single leaderboard. Call this before using
[eos_leaderboards_get_record_count](leaderboards#eos_leaderboards_get_record_count), [eos_leaderboards_copy_record_by_index](leaderboards#eos_leaderboards_copy_record_by_index) or
[eos_leaderboards_copy_record_by_user_id](leaderboards#eos_leaderboards_copy_record_by_user_id).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_query_ranks(local_user_id, leaderboard_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user querying the ranks.|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard to query, as returned by [EpicLeaderboardDefinition](leaderboards#epicleaderboarddefinition)'s `leaderboard_id`.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Function invoked when the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once when the ranks query completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLeaderboardsQueryRanksCallbackInfo](leaderboards#epicleaderboardsqueryrankscallbackinfo)|The result of the query.|

<br>

**Example:**

```gml
eos_leaderboards_query_ranks(local_user_id, "high_score", function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message($"Loaded {eos_leaderboards_get_record_count()} records for {_result.leaderboard_id}");
    }
});
```
The above code queries the top records for the `"high_score"` leaderboard.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_query_user_scores

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardUserScores](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-query-leaderboard-user-scores)

Queries scores for a specific set of users across one or more stats, regardless of where those users rank.
Use this instead of [eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks) when you want specific players' scores (e.g.
a friends list) rather than the overall top ranks. Call this before using
[eos_leaderboards_get_user_score_count](leaderboards#eos_leaderboards_get_user_score_count) and [eos_leaderboards_copy_user_score_by_index](leaderboards#eos_leaderboards_copy_user_score_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_query_user_scores(local_user_id, target_user_ids, stat_queries, start_time, end_time, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user querying the scores.|
|target_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User IDs to fetch scores for.|
|stat_queries|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicLeaderboardStatQuery](leaderboards#epicleaderboardstatquery)|The stats to query scores for, and how to aggregate them.|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp to restrict the query to, or [macros](leaderboards#macros)'s `EOS_LEADERBOARDS_TIME_UNDEFINED` for no lower bound.|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp to restrict the query to, or [macros](leaderboards#macros)'s `EOS_LEADERBOARDS_TIME_UNDEFINED` for no upper bound.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Function invoked when the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once when the user-scores query completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicLeaderboardsQueryUserScoresCallbackInfo](leaderboards#epicleaderboardsqueryuserscorescallbackinfo)|The result of the query.|

> [!NOTE]
>
>  Results for every queried stat are read back together with [eos_leaderboards_get_user_score_count](leaderboards#eos_leaderboards_get_user_score_count)/[eos_leaderboards_copy_user_score_by_index](leaderboards#eos_leaderboards_copy_user_score_by_index), keyed by `stat_name` - call the accessor once per stat you queried.

<br>

**Example:**

```gml
var _stat_queries = [{ stat_name: "high_score", aggregation: EpicLeaderboardAggregation.Max }];

eos_leaderboards_query_user_scores(local_user_id, [friend_a_id, friend_b_id], _stat_queries, EOS_LEADERBOARDS_TIME_UNDEFINED, EOS_LEADERBOARDS_TIME_UNDEFINED, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _count = eos_leaderboards_get_user_score_count("high_score");
        for (var i = 0; i < _count; i++)
        {
            var _score = eos_leaderboards_copy_user_score_by_index("high_score", i);
            show_debug_message($"{_score.user_id}: {_score.score}");
        }
    }
});
```
The above code queries two friends' high scores.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_get_definition_count

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardDefinitionCount](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-get-leaderboard-definition-count)

Returns the number of leaderboard definitions available, from the last successful call to
[eos_leaderboards_query_definitions](leaderboards#eos_leaderboards_query_definitions).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_get_definition_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_get_record_count

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardRecordCount](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-get-leaderboard-record-count)

Returns the number of records available, from the last successful call to [eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_get_record_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_get_user_score_count

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardUserScoreCount](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-get-leaderboard-user-score-count)

Returns the number of user scores available for `stat_name`, from the last successful call to
[eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_get_user_score_count(stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the stat to count scores for, matching one of the `stat_name`s passed to [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores).|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_definition_by_index

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardDefinitionByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-copy-leaderboard-definition-by-index)

Fetches a leaderboard definition by index, from the cached data populated by [eos_leaderboards_query_definitions](leaderboards#eos_leaderboards_query_definitions).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_definition_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the definition, between 0 and [eos_leaderboards_get_definition_count](leaderboards#eos_leaderboards_get_definition_count) - 1.|

<br>

**Returns:**

> [EpicLeaderboardDefinition](leaderboards#epicleaderboarddefinition)

> [!WARNING]
>
>  Returns `undefined` if `index` is out of range or no definitions have been queried yet - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_definition_by_id

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-copy-leaderboard-definition-by-leaderboard-id)

Fetches a leaderboard definition by its leaderboard ID, from the cached data populated by
[eos_leaderboards_query_definitions](leaderboards#eos_leaderboards_query_definitions).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_definition_by_id(leaderboard_id)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard definition to fetch.|

<br>

**Returns:**

> [EpicLeaderboardDefinition](leaderboards#epicleaderboarddefinition)

> [!WARNING]
>
>  Returns `undefined` if `leaderboard_id` doesn't match any queried definition - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_record_by_index

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardRecordByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-copy-leaderboard-record-by-index)

Fetches a leaderboard record (rank entry) by index, from the cached data populated by
[eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_record_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the record, between 0 and [eos_leaderboards_get_record_count](leaderboards#eos_leaderboards_get_record_count) - 1.|

<br>

**Returns:**

> [EpicLeaderboardRecord](leaderboards#epicleaderboardrecord)

> [!WARNING]
>
>  Returns `undefined` if `index` is out of range or no ranks have been queried yet - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_record_by_user_id

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardRecordByUserId](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-copy-leaderboard-record-by-user-id)

Fetches a specific user's leaderboard record (rank entry), from the cached data populated by
[eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_record_by_user_id(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose record to fetch.|

<br>

**Returns:**

> [EpicLeaderboardRecord](leaderboards#epicleaderboardrecord)

> [!WARNING]
>
>  Returns `undefined` if `user_id` isn't part of the queried ranks - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_user_score_by_index

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardUserScoreByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-leaderboards-copy-leaderboard-user-score-by-index)

Fetches one user score by index for `stat_name`, from the cached data populated by
[eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_user_score_by_index(stat_name, index)
> ```

|Argument|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the stat to read a score for, matching one of the `stat_name`s passed to [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores).|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the score, between 0 and [eos_leaderboards_get_user_score_count](leaderboards#eos_leaderboards_get_user_score_count) - 1.|

<br>

**Returns:**

> [EpicLeaderboardUserScore](leaderboards#epicleaderboarduserscore)

> [!WARNING]
>
>  Returns `undefined` if `stat_name` wasn't queried or `index` is out of range - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardAggregation

**Epic Online Services Enum:** [EOS_ELeaderboardAggregation](https://dev.epicgames.com/docs/api-ref/enums/eos-e-leaderboard-aggregation)

How a leaderboard or a user-scores query combines multiple stat ingests into a single score.

These constants are referenced by the following structs:

* [EpicLeaderboardStatQuery](leaderboards#epicleaderboardstatquery)

<br>

|Member|Description|
|----|----|
|`Min`|The lowest ingested value.|
|`Max`|The highest ingested value.|
|`Sum`|The sum of all ingested values.|
|`Latest`|The most recently ingested value.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# macros

Standalone constants used by this module.

<br>

|Member|Description|
|----|----|
|`EOS_LEADERBOARDS_TIME_UNDEFINED`|(value: '-1')|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardStatQuery

One stat to query in [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores), and how to aggregate multiple
entries for that stat into a single score.

This struct is referenced by the following functions:

* [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores)

<br>

|Member|Type|Description|
|----|----|----|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the stat to query.|
|aggregation|[EpicLeaderboardAggregation](leaderboards#epicleaderboardaggregation)|How to aggregate the stat's values into a score.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardsQueryDefinitionsCallbackInfo

The result of [eos_leaderboards_query_definitions](leaderboards#eos_leaderboards_query_definitions).

This struct is referenced by the following functions:

* [eos_leaderboards_query_definitions](leaderboards#eos_leaderboards_query_definitions)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the definitions were queried successfully.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardsQueryRanksCallbackInfo

The result of [eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks).

This struct is referenced by the following functions:

* [eos_leaderboards_query_ranks](leaderboards#eos_leaderboards_query_ranks)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the ranks were queried successfully.|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard that was queried.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardsQueryUserScoresCallbackInfo

The result of [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores).

This struct is referenced by the following functions:

* [eos_leaderboards_query_user_scores](leaderboards#eos_leaderboards_query_user_scores)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the user scores were queried successfully.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardDefinition

A leaderboard definition, as returned by [eos_leaderboards_copy_definition_by_index](leaderboards#eos_leaderboards_copy_definition_by_index)/
[eos_leaderboards_copy_definition_by_id](leaderboards#eos_leaderboards_copy_definition_by_id).

This struct is referenced by the following functions:

* [eos_leaderboards_copy_definition_by_index](leaderboards#eos_leaderboards_copy_definition_by_index)
* [eos_leaderboards_copy_definition_by_id](leaderboards#eos_leaderboards_copy_definition_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the leaderboard.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The stat this leaderboard ranks.|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp the leaderboard's tracked period starts at.|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp the leaderboard's tracked period ends at.|
|aggregation|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|How scores are aggregated for this leaderboard, as one of [EpicLeaderboardAggregation](leaderboards#epicleaderboardaggregation)'s member names (`"Min"`/`"Max"`/`"Sum"`/`"Latest"`).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardRecord

A single ranked entry on a leaderboard, as returned by [eos_leaderboards_copy_record_by_index](leaderboards#eos_leaderboards_copy_record_by_index)/
[eos_leaderboards_copy_record_by_user_id](leaderboards#eos_leaderboards_copy_record_by_user_id).

This struct is referenced by the following functions:

* [eos_leaderboards_copy_record_by_index](leaderboards#eos_leaderboards_copy_record_by_index)
* [eos_leaderboards_copy_record_by_user_id](leaderboards#eos_leaderboards_copy_record_by_user_id)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that holds this record.|
|rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The record's rank on the leaderboard (1-based).|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The record's score.|
|user_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Display name of the user, when available.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLeaderboardUserScore

A single user's score for a queried stat, as returned by [eos_leaderboards_copy_user_score_by_index](leaderboards#eos_leaderboards_copy_user_score_by_index).

This struct is referenced by the following functions:

* [eos_leaderboards_copy_user_score_by_index](leaderboards#eos_leaderboards_copy_user_score_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID the score belongs to.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The user's aggregated score.|

<br>


---
