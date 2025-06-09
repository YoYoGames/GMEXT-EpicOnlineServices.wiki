<a id="top"></a>

# **Leaderboards**

**Epic Online Services Interface:** [Leaderboards Interface](https://dev.epicgames.com/docs/game-services/leaderboards)

The [Leaderboards Interface](https://dev.epicgames.com/docs/game-services/leaderboards) gives developers using **Epic Online Services** (EOS) the ability to rank scores from their entire player base, so that players can compete with their friends or other players worldwide for the top score. Each game can support multiple leaderboards, collecting scores from different sources, and ranking them with different scoring modes.

## Functions

These functions are provided for handling leaderboards:

* [eos_leaderboards_copy_leaderboard_definition_by_index](leaderboards#eos_leaderboards_copy_leaderboard_definition_by_index)
* [eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id](leaderboards#eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id)
* [eos_leaderboards_copy_leaderboard_record_by_index](leaderboards#eos_leaderboards_copy_leaderboard_record_by_index)
* [eos_leaderboards_copy_leaderboard_record_by_user_id](leaderboards#eos_leaderboards_copy_leaderboard_record_by_user_id)
* [eos_leaderboards_copy_leaderboard_user_score_by_index](leaderboards#eos_leaderboards_copy_leaderboard_user_score_by_index)
* [eos_leaderboards_copy_leaderboard_user_score_by_user_id](leaderboards#eos_leaderboards_copy_leaderboard_user_score_by_user_id)
* [eos_leaderboards_get_leaderboard_definition_count](leaderboards#eos_leaderboards_get_leaderboard_definition_count)
* [eos_leaderboards_get_leaderboard_record_count](leaderboards#eos_leaderboards_get_leaderboard_record_count)
* [eos_leaderboards_get_leaderboard_user_score_count](leaderboards#eos_leaderboards_get_leaderboard_user_score_count)
* [eos_leaderboards_query_leaderboard_definitions](leaderboards#eos_leaderboards_query_leaderboard_definitions)
* [eos_leaderboards_query_leaderboard_ranks](leaderboards#eos_leaderboards_query_leaderboard_ranks)
* [eos_leaderboards_query_leaderboard_user_scores](leaderboards#eos_leaderboards_query_leaderboard_user_scores)

## Constants

These are the constants used for leaderboards:

* [EOS_LEADERBOARD_AGGREGATION](leaderboards#eos_leaderboard_aggregation)
* [EOS_LEADERBOARDS_TIME_UNDEFINED](leaderboards#eos_leaderboards_time_undefined)

## Structs

These are the structures used by this API:

* [LeaderboardDefinition](leaderboards#leaderboarddefinition)
* [LeaderboardRecord](leaderboards#leaderboardrecord)
* [LeaderboardUserScore](leaderboards#leaderboarduserscore)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_leaderboard_definition_by_index

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardDefinitionByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardDefinitionByIndex/index.html)

This function fetches a leaderboard definition from the cache using an index.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_definitions](leaderboards#eos_leaderboards_query_leaderboard_definitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_leaderboard_definition_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the leaderboard definition to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardDefinition](leaderboards#leaderboarddefinition)

<br>

**Example:**

```gml
var _count = eos_leaderboards_get_leaderboard_definition_count();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = eos_leaderboards_copy_leaderboard_definition_by_index(i);
    var _leaderboard_id = _struct.leaderboard_id;
}
```
The above code shows an example of how the function should be used. The leaderboard definition data is returned providing an leaderboard index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId/index.html)

This function fetches a leaderboard definition from the cache using a leaderboard ID.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_definitions](leaderboards#eos_leaderboards_query_leaderboard_definitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id(leaderboard_id)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard whose definition you want to copy from the cache|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardDefinition](leaderboards#leaderboarddefinition)

<br>

**Example:**

```gml
var _struct = eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id("MyLeaderboard");
if(_struct.status == EOS_RESULT.SUCCESS)
{
    var _leaderboard_id = _struct.leaderboard_id;
}
```
The above code shows an example of how the function should be used. The leaderboard definition data is returned providing a leaderboard ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_leaderboard_record_by_index

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardRecordByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardRecordByIndex/index.html)

This function fetches a leaderboard record from a given index.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_ranks](leaderboards#eos_leaderboards_query_leaderboard_ranks) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_leaderboard_record_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the leaderboard record to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardRecord](leaderboards#leaderboardrecord)

<br>

**Example:**

```gml
var _count = eos_leaderboards_get_leaderboard_record_count();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = eos_leaderboards_copy_leaderboard_record_by_index(i);
    var _rank = _struct.rank;
}
```
The above code shows an example of how the function should be used. The leaderboard record data is returned providing a leaderboard index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_leaderboard_record_by_user_id

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardRecordByUserId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardRecordByUserId/index.html)

This function fetches a leaderboard record from a given user ID.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_ranks](leaderboards#eos_leaderboards_query_leaderboard_ranks) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_leaderboard_record_by_user_id(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Leaderboard data will be copied from the cache if it relates to the user matching this Product User ID|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardRecord](leaderboards#leaderboardrecord)

<br>

**Example:**

```gml
var _struct = eos_leaderboards_copy_leaderboard_record_by_user_id("MyLeaderboard");
if(_struct.status == EOS_RESULT.SUCCESS)
{
    var _rank = _struct.rank;
}
```
The above code shows an example of how the function should be used. The leaderboard record data is returned providing an user ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_leaderboard_user_score_by_index

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardUserScoreByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardUserScoreByIndex/index.html)

This function fetches a leaderboard user score from a given index.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_user_scores](leaderboards#eos_leaderboards_query_leaderboard_user_scores) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_leaderboard_user_score_by_index(index, stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the sorted leaderboard user score to retrieve from the cache.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat used to rank the leaderboard.|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardUserScore](leaderboards#leaderboarduserscore)

<br>

**Example:**

```gml
var _count = eos_leaderboards_get_leaderboard_user_score_count();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = eos_leaderboards_copy_leaderboard_user_score_by_index(i);
    var _score = _struct.score;
}
```
The above code shows an example of how the function should be used. The leaderboard user score is returned providing an index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_copy_leaderboard_user_score_by_user_id

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardUserScoreByUserId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardUserScoreByUserId/index.html)

This function fetches a leaderboard user score from a given user ID.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_user_scores](leaderboards#eos_leaderboards_query_leaderboard_user_scores) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_copy_leaderboard_user_score_by_user_id(user_id, stat_name)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to look for when copying leaderboard score data from the cache|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat that is used to rank this leaderboard|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardUserScore](leaderboards#leaderboarduserscore)

<br>

**Example:**

```gml
var _struct = eos_leaderboards_copy_leaderboard_user_score_by_user_id("MyLeaderboard");
if(_struct.status == EOS_RESULT.SUCCESS)
{
    var _score = _struct.score;
}
```
The above code shows an example of how the function should be used. The leaderboard user score is returned providing an user ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_get_leaderboard_definition_count

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardDefinitionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardDefinitionCount/index.html)

This function fetches the number of leaderboard definitions that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_definitions](leaderboards#eos_leaderboards_query_leaderboard_definitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_get_leaderboard_definition_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_leaderboards_get_leaderboard_definition_count();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = eos_leaderboards_copy_leaderboard_definition_by_index(i);
    var _leaderboard_id = _struct.leaderboard_id;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_leaderboards_query_leaderboard_definitions](leaderboards#eos_leaderboards_query_leaderboard_definitions), the function [eos_leaderboards_get_leaderboard_definition_count](leaderboards#eos_leaderboards_get_leaderboard_definition_count) will return the number of entries in the query array which can then be accessed using the [eos_leaderboards_copy_leaderboard_definition_by_index](leaderboards#eos_leaderboards_copy_leaderboard_definition_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_get_leaderboard_record_count

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardRecordCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardRecordCount/index.html)

This function fetches the number of leaderboard records that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_ranks](leaderboards#eos_leaderboards_query_leaderboard_ranks) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_get_leaderboard_record_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_leaderboards_get_leaderboard_record_count();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = eos_leaderboards_copy_leaderboard_record_by_index(i);
    var _rank = _struct.rank;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_leaderboards_query_leaderboard_ranks](leaderboards#eos_leaderboards_query_leaderboard_ranks), the function [eos_leaderboards_get_leaderboard_record_count](leaderboards#eos_leaderboards_get_leaderboard_record_count) will return the number of entries in the query array which can then be accessed using the [eos_leaderboards_copy_leaderboard_record_by_index](leaderboards#eos_leaderboards_copy_leaderboard_record_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_get_leaderboard_user_score_count

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardUserScoreCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardUserScoreCount/index.html)

This function fetches the number of leaderboard user scores that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [eos_leaderboards_query_leaderboard_user_scores](leaderboards#eos_leaderboards_query_leaderboard_user_scores) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_leaderboards_get_leaderboard_user_score_count()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_leaderboards_get_leaderboard_user_score_count();
for(var i = 0 ; i < _count; i++)
{
    var _struct = eos_leaderboards_copy_leaderboard_user_score_by_index(i);
    var _score = _struct.score;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_leaderboards_query_leaderboard_user_scores](leaderboards#eos_leaderboards_query_leaderboard_user_scores), the function [eos_leaderboards_get_leaderboard_user_score_count](leaderboards#eos_leaderboards_get_leaderboard_user_score_count) will return the number of entries in the query array which can then be accessed using the [eos_leaderboards_copy_leaderboard_user_score_by_index](leaderboards#eos_leaderboards_copy_leaderboard_user_score_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_leaderboards_query_leaderboard_definitions

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardDefinitions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardDefinitions/index.html)

This function queries for a list of existing leaderboards definitions including their attributes.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_leaderboards_copy_leaderboard_definition_by_index](leaderboards#eos_leaderboards_copy_leaderboard_definition_by_index)
* [eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id](leaderboards#eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id)
* [eos_leaderboards_get_leaderboard_definition_count](leaderboards#eos_leaderboards_get_leaderboard_definition_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_query_leaderboard_definitions(user_id, start_time, end_time)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID for user who is querying definitions. Must be set when using a client policy that requires a valid logged in user. Not used for Dedicated Server where no user is available.|
|start_time|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp for the leaderboard's start time, or `undefined`.|
|end_time|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp for the leaderboard's end time, or `undefined`.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_leaderboards_query_leaderboard_definitions"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_leaderboards_query_leaderboard_definitions();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_leaderboards_query_leaderboard_definitions")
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

# eos_leaderboards_query_leaderboard_ranks

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardRanks](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardRanks/index.html)

This function retrieves top leaderboard records by rank in the leaderboard matching the given leaderboard ID.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_leaderboards_copy_leaderboard_record_by_index](leaderboards#eos_leaderboards_copy_leaderboard_record_by_index)
* [eos_leaderboards_copy_leaderboard_record_by_user_id](leaderboards#eos_leaderboards_copy_leaderboard_record_by_user_id)
* [eos_leaderboards_get_leaderboard_record_count](leaderboards#eos_leaderboards_get_leaderboard_record_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_query_leaderboard_ranks(user_id, leaderboard_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard whose information you want to retrieve|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID for user who is querying ranks. Must be set when using a client policy that requires a valid logged in user. Not used for Dedicated Server where no user is available|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_leaderboards_query_leaderboard_ranks"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_leaderboards_query_leaderboard_ranks(user_id, leaderboard_id);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_leaderboards_query_leaderboard_ranks")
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

# eos_leaderboards_query_leaderboard_user_scores

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardUserScores](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardUserScores/index.html)

This function queries for a list of scores for a given list of users.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_leaderboards_copy_leaderboard_user_score_by_index](leaderboards#eos_leaderboards_copy_leaderboard_user_score_by_index)
* [eos_leaderboards_copy_leaderboard_user_score_by_user_id](leaderboards#eos_leaderboards_copy_leaderboard_user_score_by_user_id)
* [eos_leaderboards_get_leaderboard_user_score_count](leaderboards#eos_leaderboards_get_leaderboard_user_score_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_leaderboards_query_leaderboard_user_scores(user_id, leaderboard_id, name, aggregation, start_time, end_time)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The argument to be passed in|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID indicating the users whose scores you want to retrieve|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat to query.|
|aggregation|[EOS_LEADERBOARD_AGGREGATION](leaderboards#eos_leaderboard_aggregation)|Aggregation used to sort the cached user scores.|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp, or `undefined`; results will only include scores made after this time|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp, or `undefined`; results will only include scores made before this time|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_leaderboards_query_leaderboard_user_scores"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_leaderboards_query_leaderboard_user_scores(user_id, leaderboard_id, name, aggregation, start_time, end_time);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_leaderboards_query_leaderboard_user_scores")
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

# EOS_LEADERBOARD_AGGREGATION

**Epic Online Services Enum:** [EOS_ELeaderboardAggregation](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-leaderboard-aggregation)

These constants represent the different leaderboard aggregation types.

These constants are referenced by the following functions:

* [eos_leaderboards_query_leaderboard_user_scores](leaderboards#eos_leaderboards_query_leaderboard_user_scores)

These constants are referenced by the following structs:

* [LeaderboardDefinition](leaderboards#leaderboarddefinition)

<br>

|Member|Description|
|----|----|
|`MIN`|Scores are aggregated by minimum.|
|`MAX`|Scores are aggregated by maximum.|
|`SUM`|Scores are aggregated by the sum of the values.|
|`LATEST`|Scores are aggregated by the last value.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_LEADERBOARDS_TIME_UNDEFINED

This macro holds a timestamp value representing an undefined time for Epic Online Services leaderboards.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardUserScore

A leaderboard definition is represented by a struct and contains information about a single leaderboard user score.

This struct is referenced by the following functions:

* [eos_leaderboards_copy_leaderboard_user_score_by_index](leaderboards#eos_leaderboards_copy_leaderboard_user_score_by_index)
* [eos_leaderboards_copy_leaderboard_user_score_by_user_id](leaderboards#eos_leaderboards_copy_leaderboard_user_score_by_user_id)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who got this score|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Leaderboard score|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardRecord

A leaderboard record is represented by a struct and contains information about a single leaderboard record.

This struct is referenced by the following functions:

* [eos_leaderboards_copy_leaderboard_record_by_index](leaderboards#eos_leaderboards_copy_leaderboard_record_by_index)
* [eos_leaderboards_copy_leaderboard_record_by_user_id](leaderboards#eos_leaderboards_copy_leaderboard_record_by_user_id)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID associated with this record|
|rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sorted position on leaderboard|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Leaderboard score|
|user_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The latest display name seen for the user since they last time logged in. This is empty if the user does not have a display name set|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardDefinition

An leaderboard definition is represented by a struct and contains information about a single leaderboard definition.

This struct is referenced by the following functions:

* [eos_leaderboards_copy_leaderboard_definition_by_index](leaderboards#eos_leaderboards_copy_leaderboard_definition_by_index)
* [eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id](leaderboards#eos_leaderboards_copy_leaderboard_definition_by_leaderboard_id)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unique ID to identify leaderboard.|
|stat_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of stat used to rank leaderboard.|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the start time, or [EOS_LEADERBOARDS_TIME_UNDEFINED](leaderboards#eos_leaderboards_time_undefined).|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the end time, or or [EOS_LEADERBOARDS_TIME_UNDEFINED](leaderboards#eos_leaderboards_time_undefined).|
|aggregation|[EOS_LEADERBOARD_AGGREGATION](leaderboards#eos_leaderboard_aggregation)|Aggregation used to sort the leaderboard.|

<br>