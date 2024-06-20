<a id="top"></a>

# **User Interface**

**Epic Online Services Interface:** [UI Interface](https://dev.epicgames.com/docs/epic-account-services/eosui-interface)

**Epic Online Services** (EOS) supports product-independent overlay windows through its overlay system; these overlays give users product-independent access to various features. The [UI Interface](https://dev.epicgames.com/docs/epic-account-services/eosui-interface) manages interactions with the overlays by providing status updates, showing or hiding the overlays, and adjusting display and hotkey preferences.

## Functions

These functions are provided for handling user interface:

* [EpicGames_UI_AddNotifyDisplaySettingsUpdated](user_interface#epicgames_ui_addnotifydisplaysettingsupdated)
* [EpicGames_UI_GetFriendsVisible](user_interface#epicgames_ui_getfriendsvisible)
* [EpicGames_UI_GetNotificationLocationPreference](user_interface#epicgames_ui_getnotificationlocationpreference)
* [EpicGames_UI_HideFriends](user_interface#epicgames_ui_hidefriends)
* [EpicGames_UI_RemoveNotifyDisplaySettingsUpdated](user_interface#epicgames_ui_removenotifydisplaysettingsupdated)
* [EpicGames_UI_SetDisplayPreference](user_interface#epicgames_ui_setdisplaypreference)
* [EpicGames_UI_ShowFriends](user_interface#epicgames_ui_showfriends)

## Constants

These are the constants used by this API:

* [EpicGames_UINotificationLocation](user_interface#epicgames_uinotificationlocation)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UI_AddNotifyDisplaySettingsUpdated

**Epic Online Services Function:** [EOS_UI_AddNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_AddNotifyDisplaySettingsUpdated/index.html)

This function registers to receive notifications when the overlay display settings are updated. Newly registered handlers will always be called the next tick with the current state.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_UI_AddNotifyDisplaySettingsUpdated()
> ```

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_UI_AddNotifyDisplaySettingsUpdated"`|
|bIsExclusiveInput|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` when the overlay has switched to exclusive input mode. While in exclusive input mode, no keyboard or mouse input will be sent to the game.|
|bIsVisible|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` when any portion of the overlay is visible.|

<br>

**Example:**

```gml
identifier = EpicGames_UI_AddNotifyDisplaySettingsUpdated();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_UI_AddNotifyDisplaySettingsUpdated")
{
    var _is_exclusive_input = async_load[?"bIsExclusiveInput"];
    var _is_visible = async_load[?"bIsVisible"];
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UI_GetFriendsVisible

**Epic Online Services Function:** [EOS_UI_GetFriendsVisible](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_GetFriendsVisible/index.html)

This function gets the friends overlay visibility.

<br>

**Syntax:**

> ```gml
> EpicGames_UI_GetFriendsVisible(accountID)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Epic Account ID of the user whose overlay is being updated.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (EpicGames_UI_GetFriendsVisible(accountID))
{
    PauseGame(); // add logic to pause the game here
}
```
The above code shows an example of how the function should be used. If the Friends UI is being displayed, the developer must make sure the game is set to pause.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UI_GetNotificationLocationPreference

**Epic Online Services Function:** [EOS_UI_GetNotificationLocationPreference](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_GetNotificationLocationPreference/index.html)

This function returns the current notification location display preference.

<br>

**Syntax:**

> ```gml
> EpicGames_UI_GetNotificationLocationPreference()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("LocationPreference: " + EpicGames_UI_GetNotificationLocationPreference());
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UI_HideFriends

**Epic Online Services Function:** [EOS_UI_HideFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_HideFriends/index.html)

This function hides the active Social Overlay.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_UI_HideFriends(accountID)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Epic Account ID of the user whose friend list is being shown.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_UI_HideFriends"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UI_HideFriends();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_UI_HideFriends")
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

# EpicGames_UI_RemoveNotifyDisplaySettingsUpdated

**Epic Online Services Function:** [EOS_UI_RemoveNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_RemoveNotifyDisplaySettingsUpdated/index.html)

This function unregisters from receiving notifications when the overlay display settings are updated.

<br>

**Syntax:**

> ```gml
> EpicGames_UI_RemoveNotifyDisplaySettingsUpdated(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (return by [EpicGames_UI_AddNotifyDisplaySettingsUpdated](user_interface#epicgames_ui_addnotifydisplaysettingsupdated))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
handle = EpicGames_UI_AddNotifyDisplaySettingsUpdated();
//...
//...Later
//...
EpicGames_UI_RemoveNotifyDisplaySettingsUpdated(handle);
```
The code sample above enables the display settings update notifications ([EpicGames_UI_AddNotifyDisplaySettingsUpdated](user_interface#epicgames_ui_addnotifydisplaysettingsupdated)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UI_SetDisplayPreference

**Epic Online Services Function:** [EOS_UI_SetDisplayPreference](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_SetDisplayPreference/index.html)

This function defines any preferences for any display settings.

<br>

**Syntax:**

> ```gml
> EpicGames_UI_SetDisplayPreference(location)
> ```

|Argument|Type|Description|
|----|----|----|
|location|[EpicGames_UINotificationLocation](user_interface#epicgames_uinotificationlocation)|preference for notification pop-up locations.|

<br>

 <br>

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
EpicGames_UI_SetDisplayPreference(EpicGames_UNL_TopLeft);
```
The above code shows an example of how the function should be used. The position of the notifications will now be the top-left corner of the game screen.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UI_ShowFriends

**Epic Online Services Function:** [EOS_UI_ShowFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_ShowFriends/index.html)

This function opens the Social Overlay with a request to show the friends list.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_UI_ShowFriends(arg)
> ```

|Argument|Type|Description|
|----|----|----|
|arg|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The argument to be passed in|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_UI_ShowFriends"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UI_ShowFriends();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_UI_ShowFriends")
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

# EpicGames_UINotificationLocation

**Epic Online Services Enum:** [EOS_UI_ENotificationLocation](https://dev.epicgames.com/docs/api-ref/enums/eos-ui-e-notification-location)

The UI Notification Location allows to change the positioning of the EOS notifications.

These constants are referenced by the following functions:

* [EpicGames_UI_SetDisplayPreference](user_interface#epicgames_ui_setdisplaypreference)

<br>

|Member|Description|
|----|----|
|`EpicGames_UNL_TopLeft`|Positions the overlay notification on the top-left corner|
|`EpicGames_UNL_TopRight`|Positions the overlay notification on the top-right corner|
|`EpicGames_UNL_BottomLeft`|Positions the overlay notification on the bottom-left corner|
|`EpicGames_UNL_BottomRight`|Positions the overlay notification on the bottom-right corner|

<br>