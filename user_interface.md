<a id="top"></a>

# **User Interface**

**Epic Online Services Interface:** [UI Interface](https://dev.epicgames.com/docs/game-services/eos-ui-interface)

The [UI Interface](https://dev.epicgames.com/docs/game-services/eos-ui-interface) controls Epic's built-in social overlay: the Friends list, native platform profile cards, block/report player dialogs, and controller-driven overlay navigation.

> [!IMPORTANT]
>
>  Any callback/notification elsewhere in this extension that hands you a `ui_event_id` must be acknowledged via [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) - see that function's description.

## Functions

These functions are provided for controlling the social overlay:

* [eos_ui_show_friends](user_interface#eos_ui_show_friends)
* [eos_ui_show_native_profile](user_interface#eos_ui_show_native_profile)
* [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id)
* [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)
* [eos_ui_report_input_state](user_interface#eos_ui_report_input_state)
* [eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated)
* [eos_ui_remove_notify_display_settings_updated](user_interface#eos_ui_remove_notify_display_settings_updated)
* [eos_ui_hide_friends](user_interface#eos_ui_hide_friends)
* [eos_ui_get_friends_visible](user_interface#eos_ui_get_friends_visible)
* [eos_ui_get_friends_exclusive_input](user_interface#eos_ui_get_friends_exclusive_input)
* [eos_ui_pause_social_overlay](user_interface#eos_ui_pause_social_overlay)
* [eos_ui_is_social_overlay_paused](user_interface#eos_ui_is_social_overlay_paused)
* [eos_ui_get_notification_location_preference](user_interface#eos_ui_get_notification_location_preference)
* [eos_ui_show_block_player](user_interface#eos_ui_show_block_player)
* [eos_ui_show_report_player](user_interface#eos_ui_show_report_player)

## Structs

These are the structs used by this API:

* [EpicUIShowFriendsCallbackInfo](user_interface#epicuishowfriendscallbackinfo)
* [EpicUIShowNativeProfileCallbackInfo](user_interface#epicuishownativeprofilecallbackinfo)
* [EpicUIDisplaySettingsUpdatedCallbackInfo](user_interface#epicuidisplaysettingsupdatedcallbackinfo)
* [EpicUIHideFriendsCallbackInfo](user_interface#epicuihidefriendscallbackinfo)
* [EpicUIShowBlockPlayerCallbackInfo](user_interface#epicuishowblockplayercallbackinfo)
* [EpicUIShowReportPlayerCallbackInfo](user_interface#epicuishowreportplayercallbackinfo)

## Constants

These are the constants used by this API:

* [EpicUINotificationLocation](user_interface#epicuinotificationlocation)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_show_friends

**Epic Online Services Function:** [EOS_UI_ShowFriends](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-show-friends)

Shows the Friends overlay for the given local user. On desktop platforms this is a fully featured
friends list; on mobile it's a slimmed-down view.

> [!NOTE]
>
>  On some platforms the user must be logged in to Epic Account Services (see [Auth](auth)) for this call to have an effect.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_show_friends(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player requesting the overlay.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the overlay has been shown (or the request has failed).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, with the result of the show-friends request.

|Key|Type|Description|
|----|----|----|
|result|[EpicUIShowFriendsCallbackInfo](user_interface#epicuishowfriendscallbackinfo)||

<br>

**Example:**

```gml
eos_ui_show_friends(local_user_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message("Friends overlay shown.");
    }
});
```
The above code shows the Friends overlay to the given local user and logs once it's up.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_show_native_profile

**Epic Online Services Function:** [EOS_UI_ShowNativeProfile](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-show-native-profile)

Shows the native platform's profile overlay for the given target user, if the current platform has one
(e.g. a console's own profile card). Does nothing on platforms without a native profile UI.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_show_native_profile(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player requesting the overlay.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player whose native profile should be shown.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the overlay has been shown (or the request has failed).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, with the result of the show-native-profile request.

|Key|Type|Description|
|----|----|----|
|result|[EpicUIShowNativeProfileCallbackInfo](user_interface#epicuishownativeprofilecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_acknowledge_event_id

**Epic Online Services Function:** [EOS_UI_AcknowledgeEventId](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-acknowledge-event-id)

Acknowledges a UI event raised by the social overlay (e.g. a join-game or native-invite request that
came in with a `ui_event_id`).

> [!IMPORTANT]
>
>  Whenever a callback/notification hands you a `ui_event_id` (join-game-accepted, native-invite-requested, and similar overlay-driven events across [Sessions](sessions)/[Lobbies](lobbies)/[Custom Invites](custom_invites)), you MUST call this function with that ID once you're done handling it, passing the real outcome as `result_code`. Skipping this - or acknowledging with a hardcoded [EpicResult](general#epicresult) instead of the actual outcome - leaves the social overlay UI hanging or reports a false result to Epic's backend.

<br>

**Syntax:**

> ```gml
> eos_ui_acknowledge_event_id(ui_event_id, result_code)
> ```

|Argument|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the UI event to acknowledge, taken from the triggering callback/notification struct.|
|result_code|[EpicResult](general#epicresult)|The real outcome of handling the event (e.g. `EpicResult.Success` once a join has actually completed, or an error code if it failed).|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_set_display_preference

**Epic Online Services Function:** [EOS_UI_SetDisplayPreference](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-set-display-preference)

Sets the corner of the screen the notification/toast style overlay elements (friend requests, invites,
etc.) should appear in.

<br>

**Syntax:**

> ```gml
> eos_ui_set_display_preference(notification_location)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_location|[EpicUINotificationLocation](user_interface#epicuinotificationlocation)|The screen corner to show notifications in.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_report_input_state

**Epic Online Services Function:** [EOS_UI_ReportInputState](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-report-input-state)

Reports the current state of a fixed set of gamepad-style buttons to the SDK so the social overlay can
be driven with a controller instead of a mouse/keyboard. Call this every frame the overlay is visible
(e.g. from the Step event) with the current button states.

> [!NOTE]
>
>  This only reports the 4 D-Pad directions plus an accept/cancel pair - it is not a full input passthrough. Mouse and analog-stick state are not exposed by this function.

<br>

**Syntax:**

> ```gml
> eos_ui_report_input_state(button_down, button_up, button_left, button_right, button_accept, button_cancel)
> ```

|Argument|Type|Description|
|----|----|----|
|button_down|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` while the D-Pad down button is held.|
|button_up|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` while the D-Pad up button is held.|
|button_left|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` while the D-Pad left button is held.|
|button_right|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` while the D-Pad right button is held.|
|button_accept|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` while the accept/confirm face button is held.|
|button_cancel|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` while the cancel/back face button is held.|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
/// Step Event
eos_ui_report_input_state(
    keyboard_check(vk_down), keyboard_check(vk_up),
    keyboard_check(vk_left), keyboard_check(vk_right),
    keyboard_check(vk_enter), keyboard_check(vk_escape)
);
```
The above code drives the overlay's D-Pad/accept/cancel input from the keyboard every step.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_add_notify_display_settings_updated

**Epic Online Services Function:** [EOS_UI_AddNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-add-notify-display-settings-updated)

Registers to receive a notification whenever the visibility or input-exclusivity of the overlay
changes (e.g. the player opens/closes the Friends overlay, or the overlay starts/stops capturing
exclusive input). If the returned notification ID is valid, call [eos_ui_remove_notify_display_settings_updated](user_interface#eos_ui_remove_notify_display_settings_updated) when you no longer need it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_add_notify_display_settings_updated(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time the overlay's display settings change.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time the overlay's visibility or input-exclusivity changes.

|Key|Type|Description|
|----|----|----|
|result|[EpicUIDisplaySettingsUpdatedCallbackInfo](user_interface#epicuidisplaysettingsupdatedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_remove_notify_display_settings_updated

**Epic Online Services Function:** [EOS_UI_RemoveNotifyDisplaySettingsUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-remove-notify-display-settings-updated)

Unregisters a notification previously registered with [eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated).

<br>

**Syntax:**

> ```gml
> eos_ui_remove_notify_display_settings_updated(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_hide_friends

**Epic Online Services Function:** [EOS_UI_HideFriends](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-hide-friends)

Hides the Friends overlay for the given local user, if it is currently visible.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_hide_friends(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the overlay has been hidden (or the request has failed).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, with the result of the hide-friends request.

|Key|Type|Description|
|----|----|----|
|result|[EpicUIHideFriendsCallbackInfo](user_interface#epicuihidefriendscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_get_friends_visible

**Epic Online Services Function:** [EOS_UI_GetFriendsVisible](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-get-friends-visible)

Checks whether the Friends overlay is currently visible for the given local user.

<br>

**Syntax:**

> ```gml
> eos_ui_get_friends_visible(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_get_friends_exclusive_input

**Epic Online Services Function:** [EOS_UI_GetFriendsExclusiveInput](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-get-friends-exclusive-input)

Checks whether the Friends overlay currently has exclusive input for the given local user (i.e. it is
consuming input that would otherwise go to your game).

<br>

**Syntax:**

> ```gml
> eos_ui_get_friends_exclusive_input(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_pause_social_overlay

**Epic Online Services Function:** [EOS_UI_PauseSocialOverlay](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-pause-social-overlay)

Pauses or resumes rendering/input-handling of the whole social overlay. Useful when you need to show
your own fullscreen UI (e.g. a cutscene or your own overlay) without the EOS overlay competing for input.

<br>

**Syntax:**

> ```gml
> eos_ui_pause_social_overlay(is_paused)
> ```

|Argument|Type|Description|
|----|----|----|
|is_paused|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to pause the overlay, `false` to resume it.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_is_social_overlay_paused

**Epic Online Services Function:** [EOS_UI_IsSocialOverlayPaused](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-is-social-overlay-paused)

Checks whether the social overlay is currently paused (see [eos_ui_pause_social_overlay](user_interface#eos_ui_pause_social_overlay)).

<br>

**Syntax:**

> ```gml
> eos_ui_is_social_overlay_paused()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_get_notification_location_preference

**Epic Online Services Function:** [EOS_UI_GetNotificationLocationPreference](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-get-notification-location-preference)

Gets the screen corner notifications are currently set to appear in (see [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)).

<br>

**Syntax:**

> ```gml
> eos_ui_get_notification_location_preference()
> ```

<br>

**Returns:**

> [EpicUINotificationLocation](user_interface#epicuinotificationlocation)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_show_block_player

**Epic Online Services Function:** [EOS_UI_ShowBlockPlayer](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-show-block-player)

Shows Epic's overlay UI for blocking the given target player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_show_block_player(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player requesting the overlay.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player to be blocked.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the overlay has been shown (or the request has failed).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, with the result of the show-block-player request.

|Key|Type|Description|
|----|----|----|
|result|[EpicUIShowBlockPlayerCallbackInfo](user_interface#epicuishowblockplayercallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ui_show_report_player

**Epic Online Services Function:** [EOS_UI_ShowReportPlayer](https://dev.epicgames.com/docs/api-ref/functions/eos-ui-show-report-player)

Shows Epic's overlay UI for reporting the given target player.

> [!NOTE]
>
>  This shows Epic's own report-player overlay. To submit a behavior report programmatically instead, see [Reports](reports).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ui_show_report_player(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player requesting the overlay.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player to be reported.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the overlay has been shown (or the request has failed).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, with the result of the show-report-player request.

|Key|Type|Description|
|----|----|----|
|result|[EpicUIShowReportPlayerCallbackInfo](user_interface#epicuishowreportplayercallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUINotificationLocation

**Epic Online Services Enum:** [EOS_UI_ENotificationLocation](https://dev.epicgames.com/docs/api-ref/enums/eos-ui-enotification-location)

The screen corner notification/toast style overlay elements should appear in. Used by [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)/[eos_ui_get_notification_location_preference](user_interface#eos_ui_get_notification_location_preference).

These constants are referenced by the following functions:

* [eos_ui_set_display_preference](user_interface#eos_ui_set_display_preference)
* [eos_ui_get_notification_location_preference](user_interface#eos_ui_get_notification_location_preference)

<br>

|Member|Description|
|----|----|
|`TopLeft`||
|`TopRight`||
|`BottomLeft`||
|`BottomRight`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUIShowFriendsCallbackInfo

The result of a [eos_ui_show_friends](user_interface#eos_ui_show_friends) request.

This struct is referenced by the following functions:

* [eos_ui_show_friends](user_interface#eos_ui_show_friends)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the request. `EpicResult.Success` indicates the overlay was shown.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player who requested the overlay.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUIShowNativeProfileCallbackInfo

The result of a [eos_ui_show_native_profile](user_interface#eos_ui_show_native_profile) request.

This struct is referenced by the following functions:

* [eos_ui_show_native_profile](user_interface#eos_ui_show_native_profile)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the request. `EpicResult.Success` indicates the overlay was shown.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player who requested the overlay.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player whose native profile was requested.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUIDisplaySettingsUpdatedCallbackInfo

The overlay's current display settings, delivered on every [eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated) notification.

This struct is referenced by the following functions:

* [eos_ui_add_notify_display_settings_updated](user_interface#eos_ui_add_notify_display_settings_updated)

<br>

|Member|Type|Description|
|----|----|----|
|is_visible|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the overlay is currently visible.|
|is_exclusive_input|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the overlay currently has exclusive input.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUIHideFriendsCallbackInfo

The result of a [eos_ui_hide_friends](user_interface#eos_ui_hide_friends) request.

This struct is referenced by the following functions:

* [eos_ui_hide_friends](user_interface#eos_ui_hide_friends)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the request. `EpicResult.Success` indicates the overlay was hidden.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player who requested the overlay be hidden.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUIShowBlockPlayerCallbackInfo

The result of a [eos_ui_show_block_player](user_interface#eos_ui_show_block_player) request.

This struct is referenced by the following functions:

* [eos_ui_show_block_player](user_interface#eos_ui_show_block_player)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the request. `EpicResult.Success` indicates the overlay was shown.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player who requested the overlay.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player to be blocked.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUIShowReportPlayerCallbackInfo

The result of a [eos_ui_show_report_player](user_interface#eos_ui_show_report_player) request.

This struct is referenced by the following functions:

* [eos_ui_show_report_player](user_interface#eos_ui_show_report_player)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the request. `EpicResult.Success` indicates the overlay was shown.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local player who requested the overlay.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the player to be reported.|

<br>


---
