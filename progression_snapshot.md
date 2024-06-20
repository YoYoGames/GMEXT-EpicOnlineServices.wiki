<a id="top"></a>

# **Progression Snapshot**

**Epic Online Services:** [Progression Snapshot Interface](https://dev.epicgames.com/docs/epic-account-services/progression-snapshot)

The [Progression Snapshot Interface](https://dev.epicgames.com/docs/epic-account-services/progression-snapshot) allows storing player-specific game data for the purposes of supporting an end-user experience for Epic account merging. As of today, the concept of merging two separate Epic accounts, owned by the same user, into a single Epic account does not exist. However, this type of account merging is a feature that will be made available to users of Epic Accounts in the future.
The progression snapshot feature becomes relevant for users in cases where they have two separate Epic accounts, and have played the same game on both of the accounts. In such a case, if the user chooses to merge their Epic accounts into a single account, the Epic overlay will be able to present a snapshot view of their game progress for both accounts. This allows users to choose their preferred game progression to preserve as a result of the account merge operation.

## Functions

These functions are provided for handling progression snapshot:

* [EpicGames_ProgressionSnapshot_AddProgression](progression_snapshot#epicgames_progressionsnapshot_addprogression)
* [EpicGames_ProgressionSnapshot_BeginSnapshot](progression_snapshot#epicgames_progressionsnapshot_beginsnapshot)
* [EpicGames_ProgressionSnapshot_DeleteSnapshot](progression_snapshot#epicgames_progressionsnapshot_deletesnapshot)
* [EpicGames_ProgressionSnapshot_EndSnapshot](progression_snapshot#epicgames_progressionsnapshot_endsnapshot)
* [EpicGames_ProgressionSnapshot_SubmitSnapshot](progression_snapshot#epicgames_progressionsnapshot_submitsnapshot)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_ProgressionSnapshot_AddProgression

**Epic Online Services Function:** [EOS_ProgressionSnapshot_AddProgression](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_AddProgression/index.html)

This function stores a Key/Value pair in memory for a given snapshot.

If multiple calls happen with the same key, the last invocation wins, overwriting the previous value for that given key. The order in which the Key/Value pairs are added is stored as is for later retrieval/display. Ideally, you would make multiple calls to [EpicGames_ProgressionSnapshot_AddProgression](progression_snapshot#epicgames_progressionsnapshot_addprogression) followed by a single call to [EpicGames_ProgressionSnapshot_SubmitSnapshot](progression_snapshot#epicgames_progressionsnapshot_submitsnapshot).

<br>

**Syntax:**

> ```gml
> EpicGames_ProgressionSnapshot_AddProgression(snapshotId, key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|snapshotId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Snapshot ID received via a [EpicGames_ProgressionSnapshot_BeginSnapshot](progression_snapshot#epicgames_progressionsnapshot_beginsnapshot) function.|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key in a key/value pair of progression entry|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value in a key/value pair of progression entry|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_BeginSnapshot(local_UserId);
EpicGames_ProgressionSnapshot_AddProgression(identifier, "PlayerName", "Hero");
```
The code sample above shows an example of how to create a snapshot ([EpicGames_ProgressionSnapshot_BeginSnapshot](progression_snapshot#epicgames_progressionsnapshot_beginsnapshot)) and add a progression value to it.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_ProgressionSnapshot_BeginSnapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_BeginSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_BeginSnapshot/index.html)

This function creates a new progression-snapshot resource for a given user.

The function will return a progression-snapshot identifier output parameter. Use that identifier to reference the snapshot in the other functions:

* [EpicGames_ProgressionSnapshot_AddProgression](progression_snapshot#epicgames_progressionsnapshot_addprogression)
* [EpicGames_ProgressionSnapshot_DeleteSnapshot](progression_snapshot#epicgames_progressionsnapshot_deletesnapshot)
* [EpicGames_ProgressionSnapshot_EndSnapshot](progression_snapshot#epicgames_progressionsnapshot_endsnapshot)
* [EpicGames_ProgressionSnapshot_SubmitSnapshot](progression_snapshot#epicgames_progressionsnapshot_submitsnapshot)

<br>

**Syntax:**

> ```gml
> EpicGames_ProgressionSnapshot_BeginSnapshot(local_UserId)
> ```

|Argument|Type|Description|
|----|----|----|
|local_UserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user to whom the key/value pair belongs|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_BeginSnapshot(local_UserId);
EpicGames_ProgressionSnapshot_AddProgression(identifier, "PlayerName", "Hero");
```
The code sample above shows how to create a snapshot and add a progression value to it ([EpicGames_ProgressionSnapshot_AddProgression](progression_snapshot#epicgames_progressionsnapshot_addprogression)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_ProgressionSnapshot_DeleteSnapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_DeleteSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_DeleteSnapshot/index.html)

This function wipes out all progression data for the given user from the service. However, any previous progression data that haven't been submitted yet are retained.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_ProgressionSnapshot_DeleteSnapshot(userId)
> ```

|Argument|Type|Description|
|----|----|----|
|userId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user to whom the key/value pair belong|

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
|type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`"EpicGames_ProgressionSnapshot_DeleteSnapshot"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_DeleteSnapshot(userId);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_ProgressionSnapshot_DeleteSnapshot")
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

# EpicGames_ProgressionSnapshot_EndSnapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_EndSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_EndSnapshot/index.html)

This function cleans up and releases resources associated with the given progression snapshot identifier.

> [!NOTE]
>
>  This function should be called after submission ([EpicGames_ProgressionSnapshot_SubmitSnapshot](progression_snapshot#epicgames_progressionsnapshot_submitsnapshot)).

<br>

**Syntax:**

> ```gml
> EpicGames_ProgressionSnapshot_EndSnapshot(snapshotId)
> ```

|Argument|Type|Description|
|----|----|----|
|snapshotId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Snapshot ID received via a call to the [EpicGames_ProgressionSnapshot_BeginSnapshot](progression_snapshot#epicgames_progressionsnapshot_beginsnapshot) function.|

<br>

 <br>

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
result = EpicGames_ProgressionSnapshot_EndSnapshot(snapshotId);
if (result.status == EpicGames_Success)
{
    show_debug_message("EpicGames_ProgressionSnapshot_EndSnapshot: success");
}
```
The code above matches the response status and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_ProgressionSnapshot_SubmitSnapshot

**Epic Online Services Function:** [EOS_ProgressionSnapshot_SubmitSnapshot](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/ProgressionSnapshot/EOS_ProgressionSnapshot_SubmitSnapshot/index.html)

This function saves the previously added Key/Value pairs of a given Snapshot to the service.

> [!NOTE]
>
>  This will overwrite any prior progression data stored with the service that's associated with the user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_ProgressionSnapshot_SubmitSnapshot(snapshotId)
> ```

|Argument|Type|Description|
|----|----|----|
|snapshotId|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Snapshot ID received via a call to the [EpicGames_ProgressionSnapshot_BeginSnapshot](progression_snapshot#epicgames_progressionsnapshot_beginsnapshot) function.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_ProgressionSnapshot_SubmitSnapshot"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_ProgressionSnapshot_SubmitSnapshot(snapshotId);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_ProgressionSnapshot_SubmitSnapshot")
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