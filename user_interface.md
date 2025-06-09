<a id="top"></a>

# **User Interface**

**Epic Online Services Interface:** [UI Interface](https://dev.epicgames.com/docs/epic-account-services/eosui-interface)

**Epic Online Services** (EOS) supports product-independent overlay windows through its overlay system; these overlays give users product-independent access to various features. The [UI Interface](https://dev.epicgames.com/docs/epic-account-services/eosui-interface) manages interactions with the overlays by providing status updates, showing or hiding the overlays, and adjusting display and hotkey preferences.

## Functions

These functions are provided for handling user interface:

* [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id)
* [eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated)
* [eos_ui_get_friends_visible](user_interface#eos_ui_get_friends_visible)
* [eos_ui_get_notification_location_preference](user_interface#eos_ui_get_notification_location_preference)
* [eos_ui_hide_friends](user_interface#eos_ui_hide_friends)
* [eos_ui_remove_notify_display_settings_updated](user_interface#eos_ui_remove_notify_display_settings_updated)
* [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)
* [eos_ui_show_friends](user_interface#eos_ui_show_friends)

## Constants

These are the constants used by this API:

* [EOS_UI_NOTIFICATION_LOCATION](user_interface#eos_ui_notification_location)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_acknowledge_event_id

**Epic Online Services Function:** [EOS_UI_AcknowledgeEventId](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-acknowledge-event-id)

This function lets the SDK know that the given UI event ID has been acknowledged and should be released. `EOS_RESULT.SUCCESS` is returned if the UI event ID has been acknowledged. `EOS_RESULT.NOT_FOUND` is returned if the UI event ID does not exist.

<br>

**Syntax:**

> ```gml
> eos_ui_acknowledge_event_id(ui_event_id)
> ```

|Argument|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The event ID being acknowledged|

<br>

 <br>

<br>

**Returns:**

> [EOS_RESULT](general#eos_result)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_add_notify_display_settings_updated

**Epic Online Services Function:** [EOS_UI_AddNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_AddNotifyDisplaySettingsUpdated/index.html)

This function registers to receive notifications when the overlay display settings are updated. Newly registered handlers will always be called the next tick with the current state.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_add_notify_display_settings_updated()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_ui_add_notify_display_settings_updated"`|
|is_exclusive_input|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` when the overlay has switched to exclusive input mode. While in exclusive input mode, no keyboard or mouse input will be sent to the game.|
|is_visible|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` when any portion of the overlay is visible.|

<br>

**Example:**

```gml
identifier = eos_ui_add_notify_display_settings_updated();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_ui_add_notify_display_settings_updated")
{
    var _is_exclusive_input = async_load[? "is_exclusive_input"];
    var _is_visible = async_load[? "is_visible"];
}
```
The code above matches the response against the correct event **type** and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_get_friends_visible

**Epic Online Services Function:** [EOS_UI_GetFriendsVisible](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_GetFriendsVisible/index.html)

This function gets the friends overlay visibility.

<br>

**Syntax:**

> ```gml
> eos_ui_get_friends_visible(account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Epic Account ID of the user whose overlay is being updated.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (eos_ui_get_friends_visible(account_id))
{
    pause_game(); // add logic to pause the game here
}
```
The above code shows an example of how the function should be used. If the Friends UI is being displayed, the developer must make sure the game is set to pause.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_get_notification_location_preference

**Epic Online Services Function:** [EOS_UI_GetNotificationLocationPreference](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_GetNotificationLocationPreference/index.html)

This function returns the current notification location display preference.

<br>

**Syntax:**

> ```gml
> eos_ui_get_notification_location_preference()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("LocationPreference: " + eos_ui_get_notification_location_preference());
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_hide_friends

**Epic Online Services Function:** [EOS_UI_HideFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_HideFriends/index.html)

This function hides the active Social Overlay.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_hide_friends(account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The Epic Account ID of the user whose friend list is being shown|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_ui_hide_friends"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_ui_hide_friends();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_ui_hide_friends")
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

# eos_ui_remove_notify_display_settings_updated

**Epic Online Services Function:** [EOS_UI_RemoveNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_RemoveNotifyDisplaySettingsUpdated/index.html)

This function unregisters from receiving notifications when the overlay display settings are updated.

<br>

**Syntax:**

> ```gml
> eos_ui_remove_notify_display_settings_updated(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (return by [eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
handle = eos_ui_add_notify_display_settings_updated();
//...
//...Later
//...
eos_ui_remove_notify_display_settings_updated(handle);
```
The code sample above enables the display settings update notifications ([eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_set_display_preference

**Epic Online Services Function:** [EOS_UI_SetDisplayPreference](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_SetDisplayPreference/index.html)

This function defines any preferences for any display settings.

<br>

**Syntax:**

> ```gml
> eos_ui_set_display_preference(location)
> ```

|Argument|Type|Description|
|----|----|----|
|location|[EOS_UI_NOTIFICATION_LOCATION](user_interface#eos_ui_notification_location)|The preference for notification pop-up locations|

<br>

 <br>

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_ui_set_display_preference(EOS_UI_NOTIFICATION_LOCATION.TOP_LEFT);
```
The above code shows an example of how the function should be used. The position of the notifications will now be the top-left corner of the game screen.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_show_friends

**Epic Online Services Function:** [EOS_UI_ShowFriends](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UI/EOS_UI_ShowFriends/index.html)

This function opens the Social Overlay with a request to show the friends list.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_show_friends(arg)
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_ui_show_friends"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_ui_show_friends();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_ui_show_friends")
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

# EOS_UI_NOTIFICATION_LOCATION

**Epic Online Services Enum:** [EOS_UI_ENotificationLocation](https://dev.epicgames.com/docs/api-ref/enums/eos-ui-e-notification-location)

The UI Notification Location allows to change the positioning of the EOS notifications.

These constants are referenced by the following functions:

* [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)

<br>

|Member|Description|
|----|----|
|`TOP_LEFT`|Positions the overlay notification on the top-left corner|
|`TOP_RIGHT`|Positions the overlay notification on the top-right corner|
|`BOTTOM_LEFT`|Positions the overlay notification on the bottom-left corner|
|`BOTTOM_RIGHT`|Positions the overlay notification on the bottom-right corner|

<br>