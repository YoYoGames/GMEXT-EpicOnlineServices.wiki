<a id="top"></a>

# **Achievements**

**Epic Online Services Interface:** [Achievements Interface](https://dev.epicgames.com/docs/game-services/eos-achievements-interface)

The Achievements Interface lets you query achievement definitions and player progress, unlock achievements
directly, and listen for unlocks that happen automatically as stats cross their thresholds.

> [!NOTE]
>
>  Query the achievement definitions with [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions) and a player's
> progress with [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements) before reading either - the accessor
> functions below read from the most recently cached query result.

## Functions

Provided functions:

* [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions)
* [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements)
* [eos_achievements_get_achievement_definition_count](achievements#eos_achievements_get_achievement_definition_count)
* [eos_achievements_get_player_achievement_count](achievements#eos_achievements_get_player_achievement_count)
* [eos_achievements_copy_achievement_definition_by_index](achievements#eos_achievements_copy_achievement_definition_by_index)
* [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index)
* [eos_achievements_copy_achievement_definition_by_id](achievements#eos_achievements_copy_achievement_definition_by_id)
* [eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index)
* [eos_achievements_copy_player_achievement_by_id](achievements#eos_achievements_copy_player_achievement_by_id)
* [eos_achievements_copy_stat_threshold_by_index](achievements#eos_achievements_copy_stat_threshold_by_index)
* [eos_achievements_copy_player_stat_info_by_index](achievements#eos_achievements_copy_player_stat_info_by_index)
* [eos_achievements_unlock_achievements](achievements#eos_achievements_unlock_achievements)
* [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2)
* [eos_achievements_remove_notify_achievements_unlocked](achievements#eos_achievements_remove_notify_achievements_unlocked)

## Structs

These are the structs used by this module:

* [EpicAchievementsQueryDefinitionsCallbackInfo](achievements#epicachievementsquerydefinitionscallbackinfo)
* [EpicAchievementsQueryPlayerAchievementsCallbackInfo](achievements#epicachievementsqueryplayerachievementscallbackinfo)
* [EpicStatThreshold](achievements#epicstatthreshold)
* [EpicPlayerStatInfo](achievements#epicplayerstatinfo)
* [EpicAchievementsStatThresholds](achievements#epicachievementsstatthresholds)
* [EpicAchievementsUnlockAchievementsCallbackInfo](achievements#epicachievementsunlockachievementscallbackinfo)
* [EpicAchievementsDefinition](achievements#epicachievementsdefinition)
* [EpicAchievementsDefinitionV2](achievements#epicachievementsdefinitionv2)
* [EpicPlayerAchievement](achievements#epicplayerachievement)
* [EpicAchievementsUnlockedV2CallbackInfo](achievements#epicachievementsunlockedv2callbackinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_query_definitions

**Epic Online Services Function:** [EOS_Achievements_QueryDefinitions](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-query-definitions)

Queries the list of achievement definitions for the running application, optionally including localized text
for the locale configured for `local_user_id`. Call this once at startup (or whenever you need fresh
definitions) before using [eos_achievements_get_achievement_definition_count](achievements#eos_achievements_get_achievement_definition_count),
[eos_achievements_copy_achievement_definition_by_index](achievements#eos_achievements_copy_achievement_definition_by_index), [eos_achievements_copy_achievement_definition_by_id](achievements#eos_achievements_copy_achievement_definition_by_id)
or [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index) - those accessors read from the
results of the most recent successful query.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_query_definitions(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user querying the definitions.|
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
|result|[EpicAchievementsQueryDefinitionsCallbackInfo](achievements#epicachievementsquerydefinitionscallbackinfo)|The result of the query.|

<br>

**Example:**

```gml
eos_achievements_query_definitions(local_user_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _count = eos_achievements_get_achievement_definition_count();
        show_debug_message($"Loaded {_count} achievement definitions");
    }
});
```
The above code queries the achievement definitions and reports how many were loaded once the query succeeds.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_query_player_achievements

**Epic Online Services Function:** [EOS_Achievements_QueryPlayerAchievements](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-query-player-achievements)

Queries a player's achievement progress. `target_user_id` doesn't need to be the same as `local_user_id` -
you can query another player's progress as long as `local_user_id` has permission to see it. Call this
before using [eos_achievements_get_player_achievement_count](achievements#eos_achievements_get_player_achievement_count), [eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index)
or [eos_achievements_copy_player_achievement_by_id](achievements#eos_achievements_copy_player_achievement_by_id) for that `target_user_id`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_query_player_achievements(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user performing the query.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player whose achievements to query.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Function invoked when the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once when the query completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicAchievementsQueryPlayerAchievementsCallbackInfo](achievements#epicachievementsqueryplayerachievementscallbackinfo)|The result of the query.|

<br>

**Example:**

```gml
eos_achievements_query_player_achievements(local_user_id, local_user_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message($"Loaded {eos_achievements_get_player_achievement_count(_result.user_id, _result.target_user_id)} achievements for {_result.target_user_id}");
    }
});
```
The above code queries the local player's own achievement progress.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_get_achievement_definition_count

**Epic Online Services Function:** [EOS_Achievements_GetAchievementDefinitionCount](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-get-achievement-definition-count)

Returns the number of achievement definitions available, from the last successful call to
[eos_achievements_query_definitions](achievements#eos_achievements_query_definitions).

<br>

**Syntax:**

> ```gml
> eos_achievements_get_achievement_definition_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_get_player_achievement_count

**Epic Online Services Function:** [EOS_Achievements_GetPlayerAchievementCount](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-get-player-achievement-count)

Returns the number of achievements associated with `target_user_id`, from the last successful call to
[eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements) for that user.

<br>

**Syntax:**

> ```gml
> eos_achievements_get_player_achievement_count(local_user_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player whose achievement count to fetch.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_achievement_definition_by_index

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-copy-achievement-definition-by-index)

Fetches an achievement definition by index from the cached data populated by [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions).

> [!NOTE]
>
>  This is the deprecated (V1) definition shape - prefer [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index) for new code, which reports separate unlocked/locked display text instead of a single ambiguous pair.

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_achievement_definition_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the definition, between 0 and [eos_achievements_get_achievement_definition_count](achievements#eos_achievements_get_achievement_definition_count) - 1.|

<br>

**Returns:**

> [EpicAchievementsDefinition](achievements#epicachievementsdefinition)

> [!WARNING]
>
>  Returns `undefined` if `index` is out of range or no definitions have been queried yet - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_achievement_definition_v2_by_index

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionV2ByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-copy-achievement-definition-v2-by-index)

Fetches an achievement definition (V2 shape, with separate unlocked/locked display text) by index from the
cached data populated by [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions).

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_achievement_definition_v2_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the definition, between 0 and [eos_achievements_get_achievement_definition_count](achievements#eos_achievements_get_achievement_definition_count) - 1.|

<br>

**Returns:**

> [EpicAchievementsDefinitionV2](achievements#epicachievementsdefinitionv2)

> [!WARNING]
>
>  Returns `undefined` if `index` is out of range or no definitions have been queried yet - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_achievement_definition_by_id

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionByAchievementId](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-copy-achievement-definition-by-achievement-id)

Fetches an achievement definition (V1 shape) by its achievement ID, from the cached data populated by
[eos_achievements_query_definitions](achievements#eos_achievements_query_definitions).

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_achievement_definition_by_id(achievement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the achievement definition to fetch.|

<br>

**Returns:**

> [EpicAchievementsDefinition](achievements#epicachievementsdefinition)

> [!WARNING]
>
>  Returns `undefined` if `achievement_id` doesn't match any queried definition - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_player_achievement_by_index

**Epic Online Services Function:** [EOS_Achievements_CopyPlayerAchievementByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-copy-player-achievement-by-index)

Fetches a player's achievement progress by index, from the cached data populated by
[eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements).

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_player_achievement_by_index(local_user_id, target_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player whose achievement to fetch.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the achievement, between 0 and [eos_achievements_get_player_achievement_count](achievements#eos_achievements_get_player_achievement_count) - 1.|

<br>

**Returns:**

> [EpicPlayerAchievement](achievements#epicplayerachievement)

> [!WARNING]
>
>  Returns `undefined` if `index` is out of range or the ids are invalid - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_player_achievement_by_id

**Epic Online Services Function:** [EOS_Achievements_CopyPlayerAchievementByAchievementId](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-copy-player-achievement-by-achievement-id)

Fetches a player's achievement progress by achievement ID, from the cached data populated by
[eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements).

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_player_achievement_by_id(local_user_id, target_user_id, achievement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player whose achievement to fetch.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the achievement to fetch.|

<br>

**Returns:**

> [EpicPlayerAchievement](achievements#epicplayerachievement)

> [!WARNING]
>
>  Returns `undefined` if `achievement_id` doesn't match a queried achievement or the ids are invalid - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_stat_threshold_by_index

**Epic Online Services Function:** [EOS_Achievements_CopyAchievementDefinitionV2ByAchievementId](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-copy-achievement-definition-v2-by-achievement-id)

Fetches one stat threshold entry (a stat name and the value it must reach) from the given achievement's
definition, by index. Internally this fetches the achievement's V2 definition and indexes into its embedded
threshold list - it does not require you to have called [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions)
again beforehand, but the achievement itself must exist on the backend.

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_stat_threshold_by_index(achievement_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the achievement whose thresholds to read.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the threshold entry, between 0 and the achievement's `stat_thresholds_count`.|

<br>

**Returns:**

> [EpicStatThreshold](achievements#epicstatthreshold)

> [!WARNING]
>
>  Returns `undefined` if `achievement_id` is invalid or `index` is out of range - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_copy_player_stat_info_by_index

**Epic Online Services Function:** [EOS_Achievements_CopyPlayerAchievementByAchievementId](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-copy-player-achievement-by-achievement-id)

Fetches one stat progress entry (current value vs. threshold) from a player's achievement progress, by
index. Requires [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements) to have completed for `target_user_id`.

<br>

**Syntax:**

> ```gml
> eos_achievements_copy_player_stat_info_by_index(local_user_id, target_user_id, achievement_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player whose stat info to read.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the achievement whose stat info to read.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the stat info entry, between 0 and the achievement's `stat_info_count`.|

<br>

**Returns:**

> [EpicPlayerStatInfo](achievements#epicplayerstatinfo)

> [!WARNING]
>
>  Returns `undefined` if the ids are invalid or `index` is out of range - check [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_unlock_achievements

**Epic Online Services Function:** [EOS_Achievements_UnlockAchievements](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-unlock-achievements)

Directly unlocks one or more achievements for a player. Most games instead unlock achievements
automatically on the backend once the underlying stats reach their thresholds - use this for achievements
that aren't stat-driven.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_unlock_achievements(user_id, achievement_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player to unlock achievements for.|
|achievement_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The IDs of the achievements to unlock.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Function invoked when the request completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once when the unlock request completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicAchievementsUnlockAchievementsCallbackInfo](achievements#epicachievementsunlockachievementscallbackinfo)|The result of the request.|

<br>

**Example:**

```gml
eos_achievements_unlock_achievements(user_id, ["ach_first_win", "ach_no_deaths"], function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message($"Unlocked {_result.achievements_count} achievement(s)");
    }
});
```
The above code unlocks two achievements directly for the given player.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_add_notify_achievements_unlocked_v2

**Epic Online Services Function:** [EOS_Achievements_AddNotifyAchievementsUnlockedV2](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-add-notify-achievements-unlocked-v2)

Registers to be notified whenever an achievement is unlocked for any locally logged-in user, however it
was unlocked (through [eos_achievements_unlock_achievements](achievements#eos_achievements_unlock_achievements) or automatically via stats). If the
returned notification ID is valid, call [eos_achievements_remove_notify_achievements_unlocked](achievements#eos_achievements_remove_notify_achievements_unlocked)
when you no longer need it (e.g. on room/game end).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_achievements_add_notify_achievements_unlocked_v2(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Function invoked every time an achievement unlocks.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once per achievement unlock.

|Key|Type|Description|
|----|----|----|
|result|[EpicAchievementsUnlockedV2CallbackInfo](achievements#epicachievementsunlockedv2callbackinfo)|Details of the unlocked achievement.|

<br>

**Example:**

```gml
global.achievement_notify_id = eos_achievements_add_notify_achievements_unlocked_v2(function(_result)
{
    show_debug_message($"Achievement unlocked: {_result.achievement_id}");
});
```
The above code registers a persistent listener for achievement unlocks.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_achievements_remove_notify_achievements_unlocked

**Epic Online Services Function:** [EOS_Achievements_RemoveNotifyAchievementsUnlocked](https://dev.epicgames.com/docs/api-ref/functions/eos-achievements-remove-notify-achievements-unlocked)

Unregisters a notification previously registered with [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2).

<br>

**Syntax:**

> ```gml
> eos_achievements_remove_notify_achievements_unlocked(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAchievementsQueryDefinitionsCallbackInfo

The result of [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions).

This struct is referenced by the following functions:

* [eos_achievements_query_definitions](achievements#eos_achievements_query_definitions)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the definitions were queried successfully.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAchievementsQueryPlayerAchievementsCallbackInfo

The result of [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements).

This struct is referenced by the following functions:

* [eos_achievements_query_player_achievements](achievements#eos_achievements_query_player_achievements)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the player's achievements were queried successfully.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that made the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose achievements were queried.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicStatThreshold

One stat name/threshold pair required for an achievement to unlock, as returned by
[eos_achievements_copy_stat_threshold_by_index](achievements#eos_achievements_copy_stat_threshold_by_index).

This struct is referenced by the following functions:

* [eos_achievements_copy_stat_threshold_by_index](achievements#eos_achievements_copy_stat_threshold_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat.|
|threshold|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value the stat must reach to satisfy this part of the achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerStatInfo

A player's current progress towards one of an achievement's stat thresholds, as returned by
[eos_achievements_copy_player_stat_info_by_index](achievements#eos_achievements_copy_player_stat_info_by_index).

This struct is referenced by the following functions:

* [eos_achievements_copy_player_stat_info_by_index](achievements#eos_achievements_copy_player_stat_info_by_index)

This struct is referenced by the following structs:

* [EpicPlayerAchievement](achievements#epicplayerachievement)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat.|
|current_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The player's current value for this stat.|
|threshold_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value the stat must reach for this part of the achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAchievementsStatThresholds

One stat threshold entry embedded in a [EpicAchievementsDefinition](achievements#epicachievementsdefinition)'s `stat_thresholds` array.

This struct is referenced by the following structs:

* [EpicAchievementsDefinition](achievements#epicachievementsdefinition)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the stat.|
|threshold|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value the stat must reach to satisfy this part of the achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAchievementsUnlockAchievementsCallbackInfo

The result of [eos_achievements_unlock_achievements](achievements#eos_achievements_unlock_achievements).

This struct is referenced by the following functions:

* [eos_achievements_unlock_achievements](achievements#eos_achievements_unlock_achievements)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the achievements were unlocked successfully.|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID the achievements were unlocked for.|
|achievements_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of achievements that were unlocked by this call.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAchievementsDefinition

The deprecated (V1) achievement definition shape, as returned by
[eos_achievements_copy_achievement_definition_by_index](achievements#eos_achievements_copy_achievement_definition_by_index)/[eos_achievements_copy_achievement_definition_by_id](achievements#eos_achievements_copy_achievement_definition_by_id).
Prefer [EpicAchievementsDefinitionV2](achievements#epicachievementsdefinitionv2) for new code.

This struct is referenced by the following functions:

* [eos_achievements_copy_achievement_definition_by_index](achievements#eos_achievements_copy_achievement_definition_by_index)
* [eos_achievements_copy_achievement_definition_by_id](achievements#eos_achievements_copy_achievement_definition_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the achievement.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unlocked display name.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unlocked description.|
|locked_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The locked display name.|
|locked_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The locked description.|
|hidden_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description shown for a hidden achievement before it's unlocked.|
|completion_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Flavor text shown once the achievement completes.|
|unlocked_icon_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the icon shown when unlocked.|
|locked_icon_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the icon shown when locked.|
|is_hidden|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the achievement is hidden until unlocked.|
|stat_thresholds_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of entries in `stat_thresholds`.|
|stat_thresholds|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicAchievementsStatThresholds](achievements#epicachievementsstatthresholds)|The stat name/threshold pairs required to unlock this achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAchievementsDefinitionV2

The current achievement definition shape, as returned by
[eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index). Unlike [EpicAchievementsDefinition](achievements#epicachievementsdefinition)
this reports separate display text for the unlocked and locked states rather than one ambiguous pair.

This struct is referenced by the following functions:

* [eos_achievements_copy_achievement_definition_v2_by_index](achievements#eos_achievements_copy_achievement_definition_v2_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the achievement.|
|unlocked_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name shown once unlocked.|
|unlocked_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description shown once unlocked.|
|locked_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name shown while locked.|
|locked_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description shown while locked.|
|flavor_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Flavor text for the achievement.|
|unlocked_icon_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of the icon shown when unlocked.|
|locked_icon_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of the icon shown when locked.|
|is_hidden|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the achievement is hidden until unlocked.|
|stat_thresholds_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of stat thresholds behind this achievement (fetch them individually with [eos_achievements_copy_stat_threshold_by_index](achievements#eos_achievements_copy_stat_threshold_by_index)).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerAchievement

A player's progress towards a single achievement, as returned by
[eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index)/[eos_achievements_copy_player_achievement_by_id](achievements#eos_achievements_copy_player_achievement_by_id).

This struct is referenced by the following functions:

* [eos_achievements_copy_player_achievement_by_index](achievements#eos_achievements_copy_player_achievement_by_index)
* [eos_achievements_copy_player_achievement_by_id](achievements#eos_achievements_copy_player_achievement_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the achievement.|
|progress|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Progress towards completion, from `0` to `1`.|
|unlock_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp the achievement was unlocked at, or `-1` if not yet unlocked.|
|stat_info_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of entries in `stat_info`.|
|stat_info|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicPlayerStatInfo](achievements#epicplayerstatinfo)|Per-stat progress towards this achievement's thresholds.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name for the achievement's current state (locked/unlocked).|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description for the achievement's current state (locked/unlocked).|
|icon_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL of the icon for the achievement's current state (locked/unlocked).|
|flavor_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Flavor text for the achievement.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAchievementsUnlockedV2CallbackInfo

Reported to a listener registered with [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2)
whenever an achievement unlocks.

This struct is referenced by the following functions:

* [eos_achievements_add_notify_achievements_unlocked_v2](achievements#eos_achievements_add_notify_achievements_unlocked_v2)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID the achievement was unlocked for.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the achievement that was unlocked.|
|unlock_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp the achievement was unlocked at.|

<br>


---
