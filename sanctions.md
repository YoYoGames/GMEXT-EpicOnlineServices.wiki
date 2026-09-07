<a id="top"></a>

# **Sanctions**

**Epic Online Services Interface:** [Sanctions Interface](https://dev.epicgames.com/docs/game-services/sanctions-interface)

The [Sanctions Interface](https://dev.epicgames.com/docs/game-services/sanctions-interface) manages punitive actions taken against your users, such as temporary or permanent bans from gameplay or communication. You define the disciplinary actions for your product and how to handle negative behaviour.

## Functions

These functions are provided for handling sanctions:

* [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions)
* [eos_sanctions_get_player_sanction_count](sanctions#eos_sanctions_get_player_sanction_count)
* [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index)
* [eos_sanctions_create_player_sanction_appeal](sanctions#eos_sanctions_create_player_sanction_appeal)

## Structs

These are the structs used by this module:

* [EpicSanctionsPlayerSanction](sanctions#epicsanctionsplayersanction)
* [EpicSanctionsQueryActivePlayerSanctionsCallbackInfo](sanctions#epicsanctionsqueryactiveplayersanctionscallbackinfo)
* [EpicSanctionsCreatePlayerSanctionAppealCallbackInfo](sanctions#epicsanctionscreateplayersanctionappealcallbackinfo)

## Constants

These are the constants used by this module:

* [EpicSanctionAppealReason](sanctions#epicsanctionappealreason)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sanctions_query_active_player_sanctions

**Epic Online Services Function:** [EOS_Sanctions_QueryActivePlayerSanctions](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_QueryActivePlayerSanctions/index.html)

This function starts an asynchronous query to retrieve any active sanctions for a specified user. Once the callback fires with `EpicResult.Success`, use [eos_sanctions_get_player_sanction_count](sanctions#eos_sanctions_get_player_sanction_count) and [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index) to read the cached results.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sanctions_query_active_player_sanctions(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who initiated this request. Dedicated servers should pass an empty string.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose active sanctions are being queried.|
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
|result|[EpicSanctionsQueryActivePlayerSanctionsCallbackInfo](sanctions#epicsanctionsqueryactiveplayersanctionscallbackinfo)||

<br>

**Example:**

```gml
eos_sanctions_query_active_player_sanctions(local_user_id, target_user_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _count = eos_sanctions_get_player_sanction_count(_result.target_user_id);
        for (var i = 0; i < _count; i++)
        {
            var _sanction = eos_sanctions_copy_player_sanction_by_index(_result.target_user_id, i);
            show_debug_message(_sanction.action);
        }
    }
});
```
The above code queries active sanctions for `target_user_id` and prints each sanction's action.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sanctions_get_player_sanction_count

**Epic Online Services Function:** [EOS_Sanctions_GetPlayerSanctionCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_GetPlayerSanctionCount/index.html)

This function fetches the number of active sanctions cached locally for a user. Requires a previous successful call to [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions).

<br>

**Syntax:**

> ```gml
> eos_sanctions_get_player_sanction_count(target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose cached sanction count is being read.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_sanctions_get_player_sanction_count(target_user_id);
```
The above code returns the number of active sanctions cached for `target_user_id`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sanctions_copy_player_sanction_by_index

**Epic Online Services Function:** [EOS_Sanctions_CopyPlayerSanctionByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_CopyPlayerSanctionByIndex/index.html)

This function copies a cached active sanction by index. Requires a previous successful call to [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions).

<br>

**Syntax:**

> ```gml
> eos_sanctions_copy_player_sanction_by_index(target_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID who owns the sanction.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the sanction to retrieve from the cache, between 0 and [eos_sanctions_get_player_sanction_count](sanctions#eos_sanctions_get_player_sanction_count) minus one.|

<br>

**Returns:**

> [EpicSanctionsPlayerSanction](sanctions#epicsanctionsplayersanction)

> [!NOTE]
>
>  Returns `undefined` if the index is out of range or the sanction could not be copied.

<br>

**Example:**

```gml
var _count = eos_sanctions_get_player_sanction_count(target_user_id);
for (var i = 0; i < _count; i++)
{
    var _sanction = eos_sanctions_copy_player_sanction_by_index(target_user_id, i);
    show_debug_message(_sanction.action);
}
```
The above code iterates and prints every active sanction for `target_user_id`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_sanctions_create_player_sanction_appeal

**Epic Online Services Function:** [EOS_Sanctions_CreatePlayerSanctionAppeal](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Sanctions/EOS_Sanctions_CreatePlayerSanctionAppeal/index.html)

This function submits an appeal for a previously placed sanction.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_sanctions_create_player_sanction_appeal(local_user_id, reference_id, reason, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user filing the appeal.|
|reference_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The sanction's `reference_id` (from [EpicSanctionsPlayerSanction](sanctions#epicsanctionsplayersanction)) being appealed.|
|reason|[EpicSanctionAppealReason](sanctions#epicsanctionappealreason)|The reason for the appeal.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the appeal has been submitted.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called with a single result struct once the appeal has been submitted.

|Key|Type|Description|
|----|----|----|
|result|[EpicSanctionsCreatePlayerSanctionAppealCallbackInfo](sanctions#epicsanctionscreateplayersanctionappealcallbackinfo)||

<br>

**Example:**

```gml
eos_sanctions_create_player_sanction_appeal(local_user_id, reference_id, EpicSanctionAppealReason.CompromisedAccount, function(_result)
{
    show_debug_message("Appeal result: " + string(_result.result_code));
});
```
The above code appeals a sanction, claiming the account was compromised.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSanctionAppealReason

**Epic Online Services Enum:** [EOS_ESanctionAppealReason](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-sanction-appeal-reason)

The reason given for an appeal submitted via [eos_sanctions_create_player_sanction_appeal](sanctions#eos_sanctions_create_player_sanction_appeal).

These constants are referenced by the following functions:

* [eos_sanctions_create_player_sanction_appeal](sanctions#eos_sanctions_create_player_sanction_appeal)

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid reason, do not use.|
|`IncorrectSanction`|The sanction was placed incorrectly.|
|`CompromisedAccount`|The account was compromised at the time of the offending action.|
|`UnfairPunishment`|The punishment is considered unfair for the offense.|
|`AppealForForgiveness`|A general request for forgiveness/leniency.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSanctionsPlayerSanction

A single active sanction, returned by [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index).

This struct is referenced by the following functions:

* [eos_sanctions_copy_player_sanction_by_index](sanctions#eos_sanctions_copy_player_sanction_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|time_placed|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the sanction was placed.|
|action|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The action associated with this sanction.|
|time_expires|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the sanction will expire. `0` if the sanction is permanent.|
|reference_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique identifier for this specific sanction, used with [eos_sanctions_create_player_sanction_appeal](sanctions#eos_sanctions_create_player_sanction_appeal).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSanctionsQueryActivePlayerSanctionsCallbackInfo

Result passed to the callback of [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions).

This struct is referenced by the following functions:

* [eos_sanctions_query_active_player_sanctions](sanctions#eos_sanctions_query_active_player_sanctions)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` on success; any other value is an error.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who initiated the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose sanctions were queried.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicSanctionsCreatePlayerSanctionAppealCallbackInfo

Result passed to the callback of [eos_sanctions_create_player_sanction_appeal](sanctions#eos_sanctions_create_player_sanction_appeal).

This struct is referenced by the following functions:

* [eos_sanctions_create_player_sanction_appeal](sanctions#eos_sanctions_create_player_sanction_appeal)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` on success; any other value is an error.|
|reference_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The sanction's reference ID that was appealed.|

<br>


---
