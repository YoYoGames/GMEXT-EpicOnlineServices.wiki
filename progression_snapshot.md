<a id="top"></a>

# **Progression Snapshot**

**Epic Online Services:** [Progression Snapshot Interface](https://dev.epicgames.com/docs/epic-account-services/progression-snapshot)

The [Progression Snapshot Interface](https://dev.epicgames.com/docs/epic-account-services/progression-snapshot) stores player-specific progress data to support Epic account merging. When a user with two separate Epic accounts merges them, the Epic overlay can present a snapshot of their game progress on each account, letting them choose which progression to keep.

## Functions

These functions are provided for handling progression snapshots:

* [eos_progression_snapshot_begin_snapshot](progression_snapshot#eos_progression_snapshot_begin_snapshot)
* [eos_progression_snapshot_add_progression](progression_snapshot#eos_progression_snapshot_add_progression)
* [eos_progression_snapshot_end_snapshot](progression_snapshot#eos_progression_snapshot_end_snapshot)
* [eos_progression_snapshot_submit_snapshot](progression_snapshot#eos_progression_snapshot_submit_snapshot)
* [eos_progression_snapshot_delete_snapshot](progression_snapshot#eos_progression_snapshot_delete_snapshot)

## Structs

These are the structs used by this module:

* [EpicProgressionSnapshotSubmitSnapshotCallbackInfo](progression_snapshot#epicprogressionsnapshotsubmitsnapshotcallbackinfo)
* [EpicProgressionSnapshotDeleteSnapshotCallbackInfo](progression_snapshot#epicprogressionsnapshotdeletesnapshotcallbackinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_progression_snapshot_begin_snapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_BeginSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_BeginSnapshot/index.html)

This function creates a new progression-snapshot resource for a given user and returns a snapshot ID. Use that ID with [eos_progression_snapshot_add_progression](progression_snapshot#eos_progression_snapshot_add_progression), [eos_progression_snapshot_end_snapshot](progression_snapshot#eos_progression_snapshot_end_snapshot), [eos_progression_snapshot_submit_snapshot](progression_snapshot#eos_progression_snapshot_submit_snapshot), and [eos_progression_snapshot_delete_snapshot](progression_snapshot#eos_progression_snapshot_delete_snapshot).

<br>

**Syntax:**

> ```gml
> eos_progression_snapshot_begin_snapshot(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user the snapshot belongs to.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

> [!NOTE]
>
>  Returns `-1` if the snapshot could not be created (invalid `local_user_id`, or the interface is unavailable).

<br>

**Example:**

```gml
var _snapshot_id = eos_progression_snapshot_begin_snapshot(local_user_id);
eos_progression_snapshot_add_progression(_snapshot_id, "PlayerLevel", "12");
```
The above code begins a snapshot and adds one progression key/value pair to it.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_progression_snapshot_add_progression

**Epic Online Services Function:** [EOS_ProgressionSnapshot_AddProgression](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_AddProgression/index.html)

This function stores a key/value pair in memory for a given snapshot. If called multiple times with the same key, the last call wins. Typically you call this several times, then finish with a single call to [eos_progression_snapshot_submit_snapshot](progression_snapshot#eos_progression_snapshot_submit_snapshot).

<br>

**Syntax:**

> ```gml
> eos_progression_snapshot_add_progression(snapshot_id, key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|snapshot_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The snapshot ID received from [eos_progression_snapshot_begin_snapshot](progression_snapshot#eos_progression_snapshot_begin_snapshot).|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key of the progression entry.|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value of the progression entry.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
var _snapshot_id = eos_progression_snapshot_begin_snapshot(local_user_id);
eos_progression_snapshot_add_progression(_snapshot_id, "PlayerLevel", "12");
eos_progression_snapshot_add_progression(_snapshot_id, "PlayerClass", "Warrior");
```
The above code adds two progression key/value pairs to a snapshot.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_progression_snapshot_end_snapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_EndSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_EndSnapshot/index.html)

This function cleans up and releases resources associated with a progression snapshot ID.

> [!NOTE]
>
>  Call this after [eos_progression_snapshot_submit_snapshot](progression_snapshot#eos_progression_snapshot_submit_snapshot) has completed.

<br>

**Syntax:**

> ```gml
> eos_progression_snapshot_end_snapshot(snapshot_id)
> ```

|Argument|Type|Description|
|----|----|----|
|snapshot_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The snapshot ID received from [eos_progression_snapshot_begin_snapshot](progression_snapshot#eos_progression_snapshot_begin_snapshot).|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_progression_snapshot_end_snapshot(snapshot_id);
```
The above code releases the resources held by `snapshot_id`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_progression_snapshot_submit_snapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_SubmitSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_SubmitSnapshot/index.html)

This function saves the previously added key/value pairs for a snapshot to the backend service.

> [!NOTE]
>
>  This overwrites any prior progression data already stored for the user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_progression_snapshot_submit_snapshot(snapshot_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|snapshot_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The snapshot ID received from [eos_progression_snapshot_begin_snapshot](progression_snapshot#eos_progression_snapshot_begin_snapshot).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the submission completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called with a single result struct once the submission completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicProgressionSnapshotSubmitSnapshotCallbackInfo](progression_snapshot#epicprogressionsnapshotsubmitsnapshotcallbackinfo)||

<br>

**Example:**

```gml
eos_progression_snapshot_submit_snapshot(snapshot_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        eos_progression_snapshot_end_snapshot(snapshot_id);
    }
});
```
The above code submits the snapshot and, on success, releases it.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_progression_snapshot_delete_snapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_DeleteSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_DeleteSnapshot/index.html)

This function wipes all previously submitted progression data for a user from the backend service. Any progression data added locally but not yet submitted is unaffected.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_progression_snapshot_delete_snapshot(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user whose submitted progression data should be deleted.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the deletion completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called with a single result struct once the deletion completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicProgressionSnapshotDeleteSnapshotCallbackInfo](progression_snapshot#epicprogressionsnapshotdeletesnapshotcallbackinfo)||

<br>

**Example:**

```gml
eos_progression_snapshot_delete_snapshot(local_user_id, function(_result)
{
    show_debug_message("Delete result: " + string(_result.result_code));
});
```
The above code deletes all submitted progression data for the local user.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicProgressionSnapshotSubmitSnapshotCallbackInfo

Result passed to the callback of [eos_progression_snapshot_submit_snapshot](progression_snapshot#eos_progression_snapshot_submit_snapshot).

This struct is referenced by the following functions:

* [eos_progression_snapshot_submit_snapshot](progression_snapshot#eos_progression_snapshot_submit_snapshot)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` on success; any other value is an error.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicProgressionSnapshotDeleteSnapshotCallbackInfo

Result passed to the callback of [eos_progression_snapshot_delete_snapshot](progression_snapshot#eos_progression_snapshot_delete_snapshot).

This struct is referenced by the following functions:

* [eos_progression_snapshot_delete_snapshot](progression_snapshot#eos_progression_snapshot_delete_snapshot)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` on success; any other value is an error.|

<br>


---
