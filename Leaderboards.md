<a id="top"></a>

# **Leaderboards**

**Epic Online Services Interface:** [Leaderboards Interface](https://dev.epicgames.com/docs/game-services/leaderboards)

The [Leaderboards Interface](https://dev.epicgames.com/docs/game-services/leaderboards) gives developers using **Epic Online Services** (EOS) the ability to rank scores from their entire player base, so that players can compete with their friends or other players worldwide for the top score. Each game can support multiple leaderboards, collecting scores from different sources, and ranking them with different scoring modes.

## Functions

These functions are provided for handling leaderboards:

* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](leaderboards#epicgames_leaderboards_copyleaderboarddefinitionbyindex)
* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](leaderboards#epicgames_leaderboards_copyleaderboarddefinitionbyleaderboardid)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](leaderboards#epicgames_leaderboards_copyleaderboardrecordbyindex)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByUserId](leaderboards#epicgames_leaderboards_copyleaderboardrecordbyuserid)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](leaderboards#epicgames_leaderboards_copyleaderboarduserscorebyindex)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId](leaderboards#epicgames_leaderboards_copyleaderboarduserscorebyuserid)
* [EpicGames_Leaderboards_GetLeaderboardDefinitionCount](leaderboards#epicgames_leaderboards_getleaderboarddefinitioncount)
* [EpicGames_Leaderboards_GetLeaderboardRecordCount](leaderboards#epicgames_leaderboards_getleaderboardrecordcount)
* [EpicGames_Leaderboards_GetLeaderboardUserScoreCount](leaderboards#epicgames_leaderboards_getleaderboarduserscorecount)
* [EpicGames_Leaderboards_QueryLeaderboardDefinitions](leaderboards#epicgames_leaderboards_queryleaderboarddefinitions)
* [EpicGames_Leaderboards_QueryLeaderboardRanks](leaderboards#epicgames_leaderboards_queryleaderboardranks)
* [EpicGames_Leaderboards_QueryLeaderboardUserScores](leaderboards#epicgames_leaderboards_queryleaderboarduserscores)

## Constants

These are the constants used for leaderboards:

* [EpicGames_LeaderboardAggregation](leaderboards#epicgames_leaderboardaggregation)

## Structs

These are the structures used by this API:

* [LeaderboardDefinition](leaderboards#leaderboarddefinition)
* [LeaderboardRecord](leaderboards#leaderboardrecord)
* [LeaderboardUserScore](leaderboards#leaderboarduserscore)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardDefinitionByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardDefinitionByIndex/index.html)

This function fetches a leaderboard definition from the cache using an index.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](leaderboards#epicgames_leaderboards_queryleaderboarddefinitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex(index)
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
var _count = EpicGames_Leaderboards_GetLeaderboardDefinitionCount();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex(i);
    var _LeaderboardId = _struct.LeaderboardId;
}
```
The above code shows an example of how the function should be used. The leaderboard definition data is returned providing an leaderboard index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId/index.html)

This function fetches a leaderboard definition from the cache using a leaderboard ID.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](leaderboards#epicgames_leaderboards_queryleaderboarddefinitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId(leaderboardID)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboardID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard whose definition you want to copy from the cache|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardDefinition](leaderboards#leaderboarddefinition)

<br>

**Example:**

```gml
var _struct = EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId("MyLeaderboard");
if(_struct.status == EpicGames_Success)
{
    var LeaderboardId = _struct.LeaderboardId;
}
```
The above code shows an example of how the function should be used. The leaderboard definition data is returned providing a leaderboard ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_CopyLeaderboardRecordByIndex

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardRecordByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardRecordByIndex/index.html)

This function fetches a leaderboard record from a given index.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardRanks](leaderboards#epicgames_leaderboards_queryleaderboardranks) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_CopyLeaderboardRecordByIndex(index)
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
var _count = EpicGames_Leaderboards_GetLeaderboardRecordCount();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = EpicGames_Leaderboards_CopyLeaderboardRecordByIndex(i);
    var _rank = struct.Rank;
}
```
The above code shows an example of how the function should be used. The leaderboard record data is returned providing a leaderboard index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_CopyLeaderboardRecordByUserId

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardRecordByUserId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardRecordByUserId/index.html)

This function fetches a leaderboard record from a given user ID.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardRanks](leaderboards#epicgames_leaderboards_queryleaderboardranks) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_CopyLeaderboardRecordByUserId(userId)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Leaderboard data will be copied from the cache if it relates to the user matching this Product User ID|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardRecord](leaderboards#leaderboardrecord)

<br>

**Example:**

```gml
var _struct = EpicGames_Leaderboards_CopyLeaderboardRecordByUserId("MyLeaderboard");
if(_struct.status == EpicGames_Success)
{
    var _rank = struct.Rank;
}
```
The above code shows an example of how the function should be used. The leaderboard record data is returned providing an user ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardUserScoreByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardUserScoreByIndex/index.html)

This function fetches a leaderboard user score from a given index.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](leaderboards#epicgames_leaderboards_queryleaderboarduserscores) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex(index, statName)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the sorted leaderboard user score to retrieve from the cache.|
|statName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat used to rank the leaderboard.|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardUserScore](leaderboards#leaderboarduserscore)

<br>

**Example:**

```gml
var _count = EpicGames_Leaderboards_GetLeaderboardUserScoreCount();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex(i);
    var _score = _struct.Score;
}
```
The above code shows an example of how the function should be used. The leaderboard user score is returned providing an index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId

**Epic Online Services Function:** [EOS_Leaderboards_CopyLeaderboardUserScoreByUserId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_CopyLeaderboardUserScoreByUserId/index.html)

This function fetches leaderboard user score from a given user ID.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](leaderboards#epicgames_leaderboards_queryleaderboarduserscores) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId(userId, statName)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to look for when copying leaderboard score data from the cache|
|statName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat that is used to rank this leaderboard|

<br>

 <br>

<br>

**Returns:**

> [LeaderboardUserScore](leaderboards#leaderboarduserscore)

<br>

**Example:**

```gml
var _struct = EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId("MyLeaderboard");
if(_struct.status == EpicGames_Success)
{
    var _score = struct.Score;
}
```
The above code shows an example of how the function should be used. The leaderboard user  score is returned providing an user ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_GetLeaderboardDefinitionCount

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardDefinitionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardDefinitionCount/index.html)

This function fetch thees number of leaderboards definitions that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](leaderboards#epicgames_leaderboards_queryleaderboarddefinitions) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_GetLeaderboardDefinitionCount()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_Leaderboards_GetLeaderboardDefinitionCount();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex(i);
    var _leaderboardId = _struct.LeaderboardId;
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_Leaderboards_QueryLeaderboardDefinitions](leaderboards#epicgames_leaderboards_queryleaderboarddefinitions), the function [EpicGames_Leaderboards_GetLeaderboardDefinitionCount](leaderboards#epicgames_leaderboards_getleaderboarddefinitioncount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](leaderboards#epicgames_leaderboards_copyleaderboarddefinitionbyindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_GetLeaderboardRecordCount

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardRecordCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardRecordCount/index.html)

This function fetches the number of leaderboard records that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardRanks](leaderboards#epicgames_leaderboards_queryleaderboardranks) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_GetLeaderboardRecordCount()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_Leaderboards_GetLeaderboardRecordCount();
for(var i = 0 ; i < _count ; i++)
{
    var _struct = EpicGames_Leaderboards_CopyLeaderboardRecordByIndex(i);
    var _rank = _struct.Rank;
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_Leaderboards_QueryLeaderboardRanks](leaderboards#epicgames_leaderboards_queryleaderboardranks), the function [EpicGames_Leaderboards_GetLeaderboardRecordCount](leaderboards#epicgames_leaderboards_getleaderboardrecordcount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](leaderboards#epicgames_leaderboards_copyleaderboardrecordbyindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_GetLeaderboardUserScoreCount

**Epic Online Services Function:** [EOS_Leaderboards_GetLeaderboardUserScoreCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_GetLeaderboardUserScoreCount/index.html)

This function fetches the number of leaderboard user scores that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](leaderboards#epicgames_leaderboards_queryleaderboarduserscores) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_GetLeaderboardUserScoreCount()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_Leaderboards_GetLeaderboardUserScoreCount();
for(var i = 0 ; i < _count; i++)
{
    var _struct = EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex(i);
    var _score = _struct.Score;
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_Leaderboards_QueryLeaderboardUserScores](leaderboards#epicgames_leaderboards_queryleaderboarduserscores), the function [EpicGames_Leaderboards_GetLeaderboardUserScoreCount](leaderboards#epicgames_leaderboards_getleaderboarduserscorecount) will return the number of entries in the query array which can then be accessed using the [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](leaderboards#epicgames_leaderboards_copyleaderboarduserscorebyindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Leaderboards_QueryLeaderboardDefinitions

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardDefinitions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardDefinitions/index.html)

This function queries for a list of existing leaderboards definitions including their attributes.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](leaderboards#epicgames_leaderboards_copyleaderboarddefinitionbyindex)
* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](leaderboards#epicgames_leaderboards_copyleaderboarddefinitionbyleaderboardid)
* [EpicGames_Leaderboards_GetLeaderboardDefinitionCount](leaderboards#epicgames_leaderboards_getleaderboarddefinitioncount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_QueryLeaderboardDefinitions(userID, startTime, endTime)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID for user who is querying definitions. Must be set when using a client policy that requires a valid logged in user. Not used for Dedicated Server where no user is available.|
|startTime|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp for the leaderboard's start time, or `undefined`.|
|endTime|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp for the leaderboard's end time, or `undefined`.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Leaderboards_QueryLeaderboardDefinitions"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Leaderboards_QueryLeaderboardDefinitions();
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Leaderboards_QueryLeaderboardDefinitions")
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

# EpicGames_Leaderboards_QueryLeaderboardRanks

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardRanks](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardRanks/index.html)

This function retrieves top leaderboard records by rank in the leaderboard matching the given leaderboard ID.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](leaderboards#epicgames_leaderboards_copyleaderboardrecordbyindex)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByUserId](leaderboards#epicgames_leaderboards_copyleaderboardrecordbyuserid)
* [EpicGames_Leaderboards_GetLeaderboardRecordCount](leaderboards#epicgames_leaderboards_getleaderboardrecordcount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_QueryLeaderboardRanks(userID, LeaderboardId)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the leaderboard whose information you want to retrieve|
|LeaderboardId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID for user who is querying ranks. Must be set when using a client policy that requires a valid logged in user. Not used for Dedicated Server where no user is available|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Leaderboards_QueryLeaderboardRanks"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Leaderboards_QueryLeaderboardRanks(userID, LeaderboardId);
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Leaderboards_QueryLeaderboardRanks")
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

# EpicGames_Leaderboards_QueryLeaderboardUserScores

**Epic Online Services Function:** [EOS_Leaderboards_QueryLeaderboardUserScores](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Leaderboards/EOS_Leaderboards_QueryLeaderboardUserScores/index.html)

This function queries for a list of scores for a given list of users.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](leaderboards#epicgames_leaderboards_copyleaderboarduserscorebyindex)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId](leaderboards#epicgames_leaderboards_copyleaderboarduserscorebyuserid)
* [EpicGames_Leaderboards_GetLeaderboardUserScoreCount](leaderboards#epicgames_leaderboards_getleaderboarduserscorecount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Leaderboards_QueryLeaderboardUserScores(userID, LeaderboardId, name, aggregation, startTime, endTime)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The argument to be passed in|
|LeaderboardId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID indicating the users whose scores you want to retrieve|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat to query.|
|aggregation|[EpicGames_LeaderboardAggregation](leaderboards#epicgames_leaderboardaggregation)|Aggregation used to sort the cached user scores.|
|startTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp, or `undefined`; results will only include scores made after this time|
|endTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|An optional POSIX timestamp, or `undefined`; results will only include scores made before this time|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Leaderboards_QueryLeaderboardUserScores"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_Leaderboards_QueryLeaderboardUserScores(userID, LeaderboardId, name, aggregation, startTime, endTime);
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Leaderboards_QueryLeaderboardUserScores")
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

# EpicGames_LeaderboardAggregation

**Epic Online Services Enum:** [EOS_ELeaderboardAggregation](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-leaderboard-aggregation)

These constants represent the different leaderboard aggregation types.

These constants are referenced by the following functions:

* [EpicGames_Leaderboards_QueryLeaderboardUserScores](leaderboards#epicgames_leaderboards_queryleaderboarduserscores)

These constants are referenced by the following structs:

* [LeaderboardDefinition](leaderboards#leaderboarddefinition)

<br>

|Member|Description|
|----|----|
|`EpicGames_LA_Min`|Scores are aggregated by minimum.|
|`EpicGames_LA_Max`|Scores are aggregated by maximum.|
|`EpicGames_LA_Sum`|Scores are aggregated by the sum of the values.|
|`EpicGames_LA_Latest`|Scores are aggregated by the last value.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardUserScore

A leaderboard definition is represented by a struct and contains information about a single leaderboard user score.

This struct is referenced by the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByIndex](leaderboards#epicgames_leaderboards_copyleaderboarduserscorebyindex)
* [EpicGames_Leaderboards_CopyLeaderboardUserScoreByUserId](leaderboards#epicgames_leaderboards_copyleaderboarduserscorebyuserid)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|UserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who got this score|
|Score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Leaderboard score|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardRecord

A leaderboard record is represented by a struct and contains information about a single leaderboard record.

This struct is referenced by the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardRecordByIndex](leaderboards#epicgames_leaderboards_copyleaderboardrecordbyindex)
* [EpicGames_Leaderboards_CopyLeaderboardRecordByUserId](leaderboards#epicgames_leaderboards_copyleaderboardrecordbyuserid)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|UserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID associated with this record|
|Rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Sorted position on leaderboard|
|Score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Leaderboard score|
|UserDisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The latest display name seen for the user since they last time logged in. This is empty if the user does not have a display name set|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# LeaderboardDefinition

An leaderboard definition is represented by a struct and contains information about a single leaderboard definition.

This struct is referenced by the following functions:

* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByIndex](leaderboards#epicgames_leaderboards_copyleaderboarddefinitionbyindex)
* [EpicGames_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId](leaderboards#epicgames_leaderboards_copyleaderboarddefinitionbyleaderboardid)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|LeaderboardId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Unique ID to identify leaderboard.|
|StatName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of stat used to rank leaderboard.|
|StartTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the start time, or `EpicGames_LEADERBOARDS_TIME_UNDEFINED`.|
|EndTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the end time, or `EpicGames_LEADERBOARDS_TIME_UNDEFINED`.|
|Aggregation|[EpicGames_LeaderboardAggregation](leaderboards#epicgames_leaderboardaggregation)|used to sort the leaderboard.|

<br>