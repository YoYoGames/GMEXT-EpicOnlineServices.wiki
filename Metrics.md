<a id="top"></a>

# **Metrics**

**Epic Online Services Interface:** [Metrics Interface](https://dev.epicgames.com/docs/game-services/eos-metrics-interface)

The [Metrics Interface](https://dev.epicgames.com/docs/game-services/eos-metrics-interface) tracks your game's usage and populates the **Game Analytics dashboard** in the **Developer Portal**. This data includes active, online instances of the game's client and server, and past sessions played by local players.

## Functions

These functions are provided for handling metrics:

* [EpicGames_Metrics_BeginPlayerSession](metrics#epicgames_metrics_beginplayersession)
* [EpicGames_Metrics_EndPlayerSession](metrics#epicgames_metrics_endplayersession)

## Constants

These are the constants used by this API:

* [EpicGames_Metrics_Account_Id_Type](metrics#epicgames_metrics_account_id_type)
* [EpicGames_User_Controller_Type](metrics#epicgames_user_controller_type)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Metrics_BeginPlayerSession

**Epic Online Services Function:** [EOS_Metrics_BeginPlayerSession](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Metrics/EOS_Metrics_BeginPlayerSession/index.html)

This function logs the start of a new game session for a local player. The game client should call this function whenever it joins into a new multiplayer, peer-to-peer or single player game session. Each call to [EpicGames_Metrics_BeginPlayerSession](metrics#epicgames_metrics_beginplayersession) must be matched with a corresponding call to [EpicGames_Metrics_EndPlayerSession](metrics#epicgames_metrics_endplayersession).

<br>

**Syntax:**

> ```gml
> EpicGames_Metrics_BeginPlayerSession(accountID, DisplayName, AccountIdType, ControllerType, ServerIp, GameSessionId)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An Epic Account ID. Set this field when `AccountIdType` is set to `EpicGames_MAIT_Epic`.|
|DisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The in-game display name for the user.|
|AccountIdType|[EpicGames_Metrics_Account_Id_Type](metrics#epicgames_metrics_account_id_type)|Account ID type that is set in the union.|
|ControllerType|[EpicGames_Metrics_Account_Id_Type](metrics#epicgames_metrics_account_id_type)|The user's game controller type.|
|ServerIp|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|IP address of the game server hosting the game session. For a localhost session, set to `undefined`. If both IPv4 and IPv6 addresses are available, use the **IPv6** address.|
|GameSessionId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Optional, application-defined custom match session identifier. If the identifier is not used, set to `undefined` which will be shown in the Played Sessions listing at the user profile dashboard.|

<br>

 <br>

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
var _struct = EpicGames_Metrics_BeginPlayerSession(
        AccountID,
        "YYEpicGames",
        EpicGames_MAIT_Epic,
        EpicGames_UCT_MouseKeyboard,
        "No Server",
        "AnyRandomIDString");

if(struct.status != EpicGames_Success)
{
    show_debug_message("EpicGames_Metrics_BeginPlayerSession Failed");
}
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Metrics_EndPlayerSession

**Epic Online Services Function:** [EOS_Metrics_EndPlayerSession](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Metrics/EOS_Metrics_EndPlayerSession/index.html)

This function logs the end of a game session for a local player. Call once when the game client leaves the active game session. Each call to [EpicGames_Metrics_BeginPlayerSession](metrics#epicgames_metrics_beginplayersession) must be matched with a corresponding call to [EpicGames_Metrics_EndPlayerSession](metrics#epicgames_metrics_endplayersession).

<br>

**Syntax:**

> ```gml
> EpicGames_Metrics_EndPlayerSession(accountID, AccountIdType)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Set this field when `AccountIdType` is set to `EpicGames_MAIT_Epic`|
|AccountIdType|[EpicGames_Metrics_Account_Id_Type](metrics#epicgames_metrics_account_id_type)|The Account ID type that is set in the union|

<br>

 <br>

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
var _struct = EpicGames_Metrics_EndPlayerSession(AccountID, EpicGames_MAIT_Epic);
show_debug_message("EpicGames_Metrics_EndPlayerSession: " + string(_struct.status_message));
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Metrics_Account_Id_Type

**Epic Online Services Enum:** [EOS_EMetricsAccountIdType](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-metrics-account-id-type)

These constants are used to describe the AccountId type.

These constants are referenced by the following functions:

* [EpicGames_Metrics_BeginPlayerSession](metrics#epicgames_metrics_beginplayersession)
* [EpicGames_Metrics_EndPlayerSession](metrics#epicgames_metrics_endplayersession)

<br>

|Member|Description|
|----|----|
|`EpicGames_MAIT_Epic`|An Epic Account ID|
|`EpicGames_MAIT_External`|An external service Account ID|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_User_Controller_Type

**Epic Online Services Enum:** [EOS_EUserControllerType](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-user-controller-type)

These constants are used to describe the type of controller being used during the current player session.

<br>

|Member|Description|
|----|----|
|`EpicGames_UCT_Unknown`|The game controller type is unknown|
|`EpicGames_UCT_MouseKeyboard`|Mouse and keyboard controller|
|`EpicGames_UCT_GamepadControl`|Gamepad controller|
|`EpicGames_UCT_UCT_TouchControl`|Touch controller|

<br>