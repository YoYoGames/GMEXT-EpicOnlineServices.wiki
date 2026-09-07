<a id="top"></a>

# **Metrics**

**Epic Online Services Interface:** [Metrics Interface](https://dev.epicgames.com/docs/game-services/eos-metrics-interface)

The [Metrics Interface](https://dev.epicgames.com/docs/game-services/eos-metrics-interface) reports your game's play-session activity to the **Game Analytics** dashboard in the Developer Portal, tracking active client/server instances and past local-player sessions.

## Functions

These functions are provided for handling metrics:

* [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session)
* [eos_metrics_end_player_session](metrics#eos_metrics_end_player_session)

## Constants

These are the constants used by this module:

* [EpicMetricsAccountIdType](metrics#epicmetricsaccountidtype)
* [EpicUserControllerType](metrics#epicusercontrollertype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_metrics_begin_player_session

**Epic Online Services Function:** [EOS_Metrics_BeginPlayerSession](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Metrics/EOS_Metrics_BeginPlayerSession/index.html)

This function logs the start of a new game session for a local player. Call it whenever the game client joins a new multiplayer, peer-to-peer, or single-player session. Each call must be matched with a corresponding call to [eos_metrics_end_player_session](metrics#eos_metrics_end_player_session).

<br>

**Syntax:**

> ```gml
> eos_metrics_begin_player_session(account_id, account_id_type, display_name, controller_type, server_ip, game_session_id)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An Epic Account ID or an external service account ID, depending on `account_id_type`.|
|account_id_type|[EpicMetricsAccountIdType](metrics#epicmetricsaccountidtype)|Whether `account_id` is an Epic Account ID or an external account ID.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The in-game display name for the user.|
|controller_type|[EpicUserControllerType](metrics#epicusercontrollertype)|The user's game controller type.|
|server_ip|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|IP address of the game server hosting the session. Pass an empty string for a local/host session.|
|game_session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Application-defined match/session identifier shown in the Played Sessions listing on the user's profile dashboard. Pass an empty string if unused.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
var _result = eos_metrics_begin_player_session(
    account_id,
    EpicMetricsAccountIdType.Epic,
    "PlayerOne",
    EpicUserControllerType.MouseKeyboard,
    "",
    "");

if (_result != EpicResult.Success)
{
    show_debug_message("eos_metrics_begin_player_session failed");
}
```
The above code begins a metrics session for the local Epic account, playing with mouse and keyboard on a local session.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_metrics_end_player_session

**Epic Online Services Function:** [EOS_Metrics_EndPlayerSession](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Metrics/EOS_Metrics_EndPlayerSession/index.html)

This function logs the end of a game session for a local player. Call once when the game client leaves the session started by [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session).

<br>

**Syntax:**

> ```gml
> eos_metrics_end_player_session(account_id, account_id_type, controller_type, server_ip, game_session_id)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The same account identifier passed to [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session) for this session.|
|account_id_type|[EpicMetricsAccountIdType](metrics#epicmetricsaccountidtype)|Whether `account_id` is an Epic Account ID or an external account ID. Must match what was passed to [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session).|
|controller_type|[EpicUserControllerType](metrics#epicusercontrollertype)|The user's game controller type.|
|server_ip|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|IP address of the game server hosting the session.|
|game_session_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Application-defined match/session identifier.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

> [!NOTE]
>
>  The SDK's End Player Session call only requires the account and its type; `controller_type`/`server_ip`/`game_session_id` are accepted by this function for symmetry with [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session) but are not sent as part of the end-session request.

<br>

**Example:**

```gml
var _result = eos_metrics_end_player_session(
    account_id,
    EpicMetricsAccountIdType.Epic,
    EpicUserControllerType.MouseKeyboard,
    "",
    "");

show_debug_message("eos_metrics_end_player_session: " + string(_result));
```
The above code ends the metrics session started earlier for the local Epic account.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUserControllerType

**Epic Online Services Enum:** [EOS_EUserControllerType](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-user-controller-type)

Describes the type of controller in use during the player session.

These constants are referenced by the following functions:

* [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session)
* [eos_metrics_end_player_session](metrics#eos_metrics_end_player_session)

<br>

|Member|Description|
|----|----|
|`Unknown`|The controller type is unknown.|
|`MouseKeyboard`|Mouse and keyboard.|
|`GamepadControl`|Gamepad.|
|`TouchControl`|Touch controls.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicMetricsAccountIdType

**Epic Online Services Enum:** [EOS_EMetricsAccountIdType](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-metrics-account-id-type)

Describes which kind of account identifier is being passed to [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session)/[eos_metrics_end_player_session](metrics#eos_metrics_end_player_session).

These constants are referenced by the following functions:

* [eos_metrics_begin_player_session](metrics#eos_metrics_begin_player_session)
* [eos_metrics_end_player_session](metrics#eos_metrics_end_player_session)

<br>

|Member|Description|
|----|----|
|`Epic`|An Epic Account ID.|
|`External`|An external service account ID.|

<br>


---
