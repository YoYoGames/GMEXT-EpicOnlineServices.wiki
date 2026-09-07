<a id="top"></a>

# **RTC**

**Epic Online Services Interface:** [RTC Interface](https://dev.epicgames.com/docs/api-ref/interfaces/rtc)

Real-time voice and peer-to-peer data messaging for a room of participants - typically the members of
a [Lobbies](lobbies)/[Sessions](sessions) room, though a room can also be joined directly. Covers three
related areas: joining/leaving rooms and tracking participants (RTC core), microphone/speaker control
(RTC Audio), and a binary data channel alongside the audio (RTC Data).

> [!NOTE]
>
>  The extension initialises the RTC interface automatically along with everything else - see
> [Platform](platform).

## Functions

RTC Data - binary data channel:

* [eos_rtc_join_room](rtc#eos_rtc_join_room)
* [eos_rtc_leave_room](rtc#eos_rtc_leave_room)
* [eos_rtc_block_participant](rtc#eos_rtc_block_participant)
* [eos_rtc_set_setting](rtc#eos_rtc_set_setting)
* [eos_rtc_set_room_setting](rtc#eos_rtc_set_room_setting)
* [eos_rtc_add_notify_disconnected](rtc#eos_rtc_add_notify_disconnected)
* [eos_rtc_remove_notify_disconnected](rtc#eos_rtc_remove_notify_disconnected)
* [eos_rtc_add_notify_participant_status_changed](rtc#eos_rtc_add_notify_participant_status_changed)
* [eos_rtc_remove_notify_participant_status_changed](rtc#eos_rtc_remove_notify_participant_status_changed)
* [eos_rtc_add_notify_room_statistics_updated](rtc#eos_rtc_add_notify_room_statistics_updated)
* [eos_rtc_remove_notify_room_statistics_updated](rtc#eos_rtc_remove_notify_room_statistics_updated)
* [eos_rtc_audio_update_sending](rtc#eos_rtc_audio_update_sending)
* [eos_rtc_audio_update_receiving](rtc#eos_rtc_audio_update_receiving)
* [eos_rtc_audio_update_sending_volume](rtc#eos_rtc_audio_update_sending_volume)
* [eos_rtc_audio_update_receiving_volume](rtc#eos_rtc_audio_update_receiving_volume)
* [eos_rtc_audio_update_participant_volume](rtc#eos_rtc_audio_update_participant_volume)
* [eos_rtc_audio_get_input_devices_count](rtc#eos_rtc_audio_get_input_devices_count)
* [eos_rtc_audio_copy_input_device_info_by_index](rtc#eos_rtc_audio_copy_input_device_info_by_index)
* [eos_rtc_audio_get_output_devices_count](rtc#eos_rtc_audio_get_output_devices_count)
* [eos_rtc_audio_copy_output_device_info_by_index](rtc#eos_rtc_audio_copy_output_device_info_by_index)
* [eos_rtc_audio_query_input_devices](rtc#eos_rtc_audio_query_input_devices)
* [eos_rtc_audio_query_output_devices](rtc#eos_rtc_audio_query_output_devices)
* [eos_rtc_audio_set_input_device_settings](rtc#eos_rtc_audio_set_input_device_settings)
* [eos_rtc_audio_set_output_device_settings](rtc#eos_rtc_audio_set_output_device_settings)
* [eos_rtc_audio_add_notify_participant_updated](rtc#eos_rtc_audio_add_notify_participant_updated)
* [eos_rtc_audio_remove_notify_participant_updated](rtc#eos_rtc_audio_remove_notify_participant_updated)
* [eos_rtc_audio_add_notify_audio_devices_changed](rtc#eos_rtc_audio_add_notify_audio_devices_changed)
* [eos_rtc_audio_remove_notify_audio_devices_changed](rtc#eos_rtc_audio_remove_notify_audio_devices_changed)
* [eos_rtc_audio_add_notify_audio_input_state](rtc#eos_rtc_audio_add_notify_audio_input_state)
* [eos_rtc_audio_remove_notify_audio_input_state](rtc#eos_rtc_audio_remove_notify_audio_input_state)
* [eos_rtc_audio_add_notify_audio_output_state](rtc#eos_rtc_audio_add_notify_audio_output_state)
* [eos_rtc_audio_remove_notify_audio_output_state](rtc#eos_rtc_audio_remove_notify_audio_output_state)
* [eos_rtc_audio_send_audio](rtc#eos_rtc_audio_send_audio)
* [eos_rtc_audio_add_notify_audio_before_send](rtc#eos_rtc_audio_add_notify_audio_before_send)
* [eos_rtc_audio_remove_notify_audio_before_send](rtc#eos_rtc_audio_remove_notify_audio_before_send)
* [eos_rtc_audio_before_send_data_fetch](rtc#eos_rtc_audio_before_send_data_fetch)
* [eos_rtc_audio_add_notify_audio_before_render](rtc#eos_rtc_audio_add_notify_audio_before_render)
* [eos_rtc_audio_remove_notify_audio_before_render](rtc#eos_rtc_audio_remove_notify_audio_before_render)
* [eos_rtc_audio_before_render_data_fetch](rtc#eos_rtc_audio_before_render_data_fetch)
* [eos_rtc_audio_register_platform_user](rtc#eos_rtc_audio_register_platform_user)
* [eos_rtc_audio_unregister_platform_user](rtc#eos_rtc_audio_unregister_platform_user)
* [eos_rtc_data_send_data](rtc#eos_rtc_data_send_data)
* [eos_rtc_data_update_sending](rtc#eos_rtc_data_update_sending)
* [eos_rtc_data_update_receiving](rtc#eos_rtc_data_update_receiving)
* [eos_rtc_data_add_notify_data_received](rtc#eos_rtc_data_add_notify_data_received)
* [eos_rtc_data_remove_notify_data_received](rtc#eos_rtc_data_remove_notify_data_received)
* [eos_rtc_data_received_data_fetch](rtc#eos_rtc_data_received_data_fetch)
* [eos_rtc_data_add_notify_participant_updated](rtc#eos_rtc_data_add_notify_participant_updated)
* [eos_rtc_data_remove_notify_participant_updated](rtc#eos_rtc_data_remove_notify_participant_updated)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [EpicRTCOption](rtc#epicrtcoption)
* [EpicRTCParticipantMetadata](rtc#epicrtcparticipantmetadata)
* [EpicRTCJoinRoomCallbackInfo](rtc#epicrtcjoinroomcallbackinfo)
* [EpicRTCLeaveRoomCallbackInfo](rtc#epicrtcleaveroomcallbackinfo)
* [EpicRTCBlockParticipantCallbackInfo](rtc#epicrtcblockparticipantcallbackinfo)
* [EpicRTCDisconnectedCallbackInfo](rtc#epicrtcdisconnectedcallbackinfo)
* [EpicRTCParticipantStatusChangedCallbackInfo](rtc#epicrtcparticipantstatuschangedcallbackinfo)
* [EpicRTCRoomStatisticsUpdatedInfo](rtc#epicrtcroomstatisticsupdatedinfo)
* [EpicRTCAudioParticipantUpdatedCallbackInfo](rtc#epicrtcaudioparticipantupdatedcallbackinfo)
* [EpicRTCAudioDevicesChangedCallbackInfo](rtc#epicrtcaudiodeviceschangedcallbackinfo)
* [EpicRTCAudioInputStateCallbackInfo](rtc#epicrtcaudioinputstatecallbackinfo)
* [EpicRTCAudioOutputStateCallbackInfo](rtc#epicrtcaudiooutputstatecallbackinfo)
* [EpicRTCAudioUpdateSendingCallbackInfo](rtc#epicrtcaudioupdatesendingcallbackinfo)
* [EpicRTCAudioUpdateReceivingCallbackInfo](rtc#epicrtcaudioupdatereceivingcallbackinfo)
* [EpicRTCAudioUpdateSendingVolumeCallbackInfo](rtc#epicrtcaudioupdatesendingvolumecallbackinfo)
* [EpicRTCAudioUpdateReceivingVolumeCallbackInfo](rtc#epicrtcaudioupdatereceivingvolumecallbackinfo)
* [EpicRTCAudioUpdateParticipantVolumeCallbackInfo](rtc#epicrtcaudioupdateparticipantvolumecallbackinfo)
* [EpicRTCAudioInputDeviceInfo](rtc#epicrtcaudioinputdeviceinfo)
* [EpicRTCAudioOutputDeviceInfo](rtc#epicrtcaudiooutputdeviceinfo)
* [EpicRTCAudioSetInputDeviceSettingsCallbackInfo](rtc#epicrtcaudiosetinputdevicesettingscallbackinfo)
* [EpicRTCAudioSetOutputDeviceSettingsCallbackInfo](rtc#epicrtcaudiosetoutputdevicesettingscallbackinfo)
* [EpicRTCAudioQueryInputDevicesCallbackInfo](rtc#epicrtcaudioqueryinputdevicescallbackinfo)
* [EpicRTCAudioQueryOutputDevicesCallbackInfo](rtc#epicrtcaudioqueryoutputdevicescallbackinfo)
* [EpicRTCAudioBeforeSendCallbackInfo](rtc#epicrtcaudiobeforesendcallbackinfo)
* [EpicRTCAudioBeforeRenderCallbackInfo](rtc#epicrtcaudiobeforerendercallbackinfo)
* [EpicRTCAudioRegisterPlatformUserCallbackInfo](rtc#epicrtcaudioregisterplatformusercallbackinfo)
* [EpicRTCAudioUnregisterPlatformUserCallbackInfo](rtc#epicrtcaudiounregisterplatformusercallbackinfo)
* [EpicRTCDataParticipantUpdatedCallbackInfo](rtc#epicrtcdataparticipantupdatedcallbackinfo)
* [EpicRTCDataReceivedCallbackInfo](rtc#epicrtcdatareceivedcallbackinfo)
* [EpicRTCDataUpdateSendingCallbackInfo](rtc#epicrtcdataupdatesendingcallbackinfo)
* [EpicRTCDataUpdateReceivingCallbackInfo](rtc#epicrtcdataupdatereceivingcallbackinfo)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [EpicRTCParticipantStatus](rtc#epicrtcparticipantstatus)
* [EpicRTCAudioStatus](rtc#epicrtcaudiostatus)
* [EpicRTCAudioInputStatus](rtc#epicrtcaudioinputstatus)
* [EpicRTCAudioOutputStatus](rtc#epicrtcaudiooutputstatus)
* [EpicRTCDataStatus](rtc#epicrtcdatastatus)
* [EpicRTCBackgroundMode](rtc#epicrtcbackgroundmode)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_join_room

**Epic Online Services Function:** [EOS_RTC_JoinRoom](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-join-room)

Joins (or creates, if it doesn't exist yet) an RTC room. A room is a voice/data space shared by
every participant who joins it with the same `room_name` - rooms are commonly created implicitly by
[eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby)/[eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby) (a Lobby-managed RTC room, see
[eos_lobby_get_rtc_room_name](lobbies#eos_lobby_get_rtc_room_name)) or [eos_sessions_join_session](sessions#eos_sessions_join_session), but can also be
joined directly for a standalone voice/data room.

`manual_audio_input`/`manual_audio_output` opt this local user out of the SDK's default
capture/playback device handling - set either to `true` if your game supplies its own microphone
capture (via [eos_rtc_audio_send_audio](rtc#eos_rtc_audio_send_audio)) or does its own audio rendering (via the
`[Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)` on [eos_rtc_audio_add_notify_audio_before_render](rtc#eos_rtc_audio_add_notify_audio_before_render)) instead of letting
the SDK open the platform's default input/output device.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_join_room(local_user_id, room_name, client_base_url, participant_token, manual_audio_input, manual_audio_output, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user joining the room.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to join. Rooms are created on first join.|
|client_base_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The RTC room's base URL, normally obtained from a Lobby/Session's<br>connection details rather than hardcoded.|
|participant_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The token authorizing this user to join the room, normally<br>obtained the same way as `client_base_url`.|
|manual_audio_input|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if this game supplies its own captured audio instead of the<br>SDK's default microphone capture.|
|manual_audio_output|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if this game renders received audio itself instead of the<br>SDK's default playback.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result of the join attempt.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the join attempt completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the room was joined.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the join.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was joined.|
|room_options|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicRTCOption](rtc#epicrtcoption)|Room-level options reported back by the RTC<br>backend for this room.|

<br>

**Example:**

```gml
eos_rtc_join_room(local_user_id, "my_room", client_base_url, participant_token, false, false,
    function(_info)
    {
        if (_info.result_code == EpicResult.Success)
        {
            show_debug_message($"Joined RTC room {_info.room_name}");
        }
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_leave_room

**Epic Online Services Function:** [EOS_RTC_LeaveRoom](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-leave-room)

Leaves an RTC room previously joined with [eos_rtc_join_room](rtc#eos_rtc_join_room).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_leave_room(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user leaving the room.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to leave.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the room has been left.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the leave completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the room was left cleanly.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the leave.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was left.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_block_participant

**Epic Online Services Function:** [EOS_RTC_BlockParticipant](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-block-participant)

Blocks or unblocks a specific participant's audio in a room, independent of the platform/Epic block
list. A blocked participant stops sending/receiving audio to/from the local user without being
removed from the room.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_block_participant(local_user_id, room_name, participant_id, blocked, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID performing the block.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the participant to block/unblock.|
|blocked|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to block, `false` to unblock.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the block/unblock completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the operation completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the operation succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the operation.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the target participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that was blocked/unblocked.|
|blocked|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resulting blocked state.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_set_setting

**Epic Online Services Function:** [EOS_RTC_SetSetting](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-set-setting)

Sets a global (not room-specific) RTC setting by name. See [eos_rtc_set_room_setting](rtc#eos_rtc_set_room_setting) for
the per-room equivalent. Refer to Epic's RTC Interface documentation for the current list of
recognized setting names/values - this is a free-form string key/value pair, not a fixed enum.

<br>

**Syntax:**

> ```gml
> eos_rtc_set_setting(setting_name, setting_value)
> ```

|Argument|Type|Description|
|----|----|----|
|setting_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The setting to change.|
|setting_value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new value for the setting.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the setting was applied.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_set_room_setting

**Epic Online Services Function:** [EOS_RTC_SetRoomSetting](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-set-room-setting)

Sets a per-room RTC setting by name. See [eos_rtc_set_setting](rtc#eos_rtc_set_setting) for the global equivalent.

<br>

**Syntax:**

> ```gml
> eos_rtc_set_room_setting(local_user_id, room_name, setting_name, setting_value)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID the room membership belongs to.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to change the setting on.|
|setting_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The setting to change.|
|setting_value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The new value for the setting.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the setting was applied.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_add_notify_disconnected

**Epic Online Services Function:** [EOS_RTC_AddNotifyDisconnected](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-add-notify-disconnected)

Registers to be notified when the local user is disconnected from a room. Call
[eos_rtc_remove_notify_disconnected](rtc#eos_rtc_remove_notify_disconnected) with the returned ID when you no longer need it.

> [!NOTE]
>
>  This always returns an invalid notification ID when used with a Lobby-managed RTC room - use
> [eos_lobby_add_notify_rtc_room_connection_changed](lobbies#eos_lobby_add_notify_rtc_room_connection_changed) instead for those.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_add_notify_disconnected(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for on this room.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to listen on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time the local user is disconnected from the room.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with [eos_rtc_remove_notify_disconnected](rtc#eos_rtc_remove_notify_disconnected).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time the local user is disconnected from the room.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Why the connection ended, e.g. `EpicResult.Success` (left<br>cleanly), `EpicResult.NoConnection`, `EpicResult.RTC_USER_KICKED`, `EpicResult.ServiceFailure`.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that was disconnected.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was disconnected from.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_remove_notify_disconnected

**Epic Online Services Function:** [EOS_RTC_RemoveNotifyDisconnected](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-remove-notify-disconnected)

Unregisters a notification previously registered with [eos_rtc_add_notify_disconnected](rtc#eos_rtc_add_notify_disconnected).

<br>

**Syntax:**

> ```gml
> eos_rtc_remove_notify_disconnected(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_add_notify_participant_status_changed

**Epic Online Services Function:** [EOS_RTC_AddNotifyParticipantStatusChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-add-notify-participant-status-changed)

Registers to be notified when a participant joins or leaves the room, or is added to/removed from an
applicable block list. If you register before joining the room, you'll get a notification for every
member already present when you join, so you know who's already there.

> [!NOTE]
>
>  For a Lobby-managed RTC room, register this during the [eos_lobby_create_lobby](lobbies#eos_lobby_create_lobby)/
> [eos_lobby_join_lobby](lobbies#eos_lobby_join_lobby) completion callback (once `result_code` is `EpicResult.Success`) -
> registering later can miss notifications for members who joined the room in between.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_add_notify_participant_status_changed(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for on this room.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to listen on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a participant's status changes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_remove_notify_participant_status_changed](rtc#eos_rtc_remove_notify_participant_status_changed).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time a participant's status changes.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the affected participant.|
|participant_status|[EpicRTCParticipantStatus](rtc#epicrtcparticipantstatus)|Whether the participant joined or left.|
|participant_in_blocklist|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` while the SDK is still resolving whether this<br>participant is on an applicable block list - a second notification with this set to `false` follows<br>once resolved, if they aren't blocked.|
|participant_metadata|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicRTCParticipantMetadata](rtc#epicrtcparticipantmetadata)|Metadata attached to the<br>participant by the RTC backend.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_remove_notify_participant_status_changed

**Epic Online Services Function:** [EOS_RTC_RemoveNotifyParticipantStatusChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-remove-notify-participant-status-changed)

Unregisters a notification previously registered with
[eos_rtc_add_notify_participant_status_changed](rtc#eos_rtc_add_notify_participant_status_changed).

<br>

**Syntax:**

> ```gml
> eos_rtc_remove_notify_participant_status_changed(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_add_notify_room_statistics_updated

**Epic Online Services Function:** [EOS_RTC_AddNotifyRoomStatisticsUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-add-notify-room-statistics-updated)

Registers to be notified with periodic connection-quality statistics for a room.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_add_notify_room_statistics_updated(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for on this room.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to listen on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time updated statistics are available.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_remove_notify_room_statistics_updated](rtc#eos_rtc_remove_notify_room_statistics_updated).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires periodically with updated statistics.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the statistics apply to.|
|statistic|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Raw statistics payload, in the format documented by the EOS SDK for this<br>callback.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_remove_notify_room_statistics_updated

**Epic Online Services Function:** [EOS_RTC_RemoveNotifyRoomStatisticsUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-remove-notify-room-statistics-updated)

Unregisters a notification previously registered with
[eos_rtc_add_notify_room_statistics_updated](rtc#eos_rtc_add_notify_room_statistics_updated).

<br>

**Syntax:**

> ```gml
> eos_rtc_remove_notify_room_statistics_updated(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_update_sending

**Epic Online Services Function:** [EOS_RTCAudio_UpdateSending](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-update-sending)

Enables, disables, or re-enables the local user's outgoing audio in a room.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_update_sending(local_user_id, room_name, audio_status, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID sending audio.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to update.|
|audio_status|[EpicRTCAudioStatus](rtc#epicrtcaudiostatus)|The new sending status to request - typically<br>`EpicRTCAudioStatus.Enabled` or `EpicRTCAudioStatus.Disabled`.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the update completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the update succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the update.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was updated.|
|audio_status|[EpicRTCAudioStatus](rtc#epicrtcaudiostatus)|The resulting sending status.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_update_receiving

**Epic Online Services Function:** [EOS_RTCAudio_UpdateReceiving](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-update-receiving)

Enables or disables receiving a specific participant's incoming audio.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_update_receiving(local_user_id, room_name, participant_id, audio_enabled, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID receiving audio.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose audio to enable/disable receiving.|
|audio_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to receive this participant's audio, `false` to mute them locally.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the update completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the update succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the update.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The participant whose receiving state was updated.|
|audio_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resulting receiving state.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_update_sending_volume

**Epic Online Services Function:** [EOS_RTCAudio_UpdateSendingVolume](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-update-sending-volume)

Sets the local user's outgoing microphone volume for a room.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_update_sending_volume(local_user_id, room_name, volume, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID sending audio.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to update.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new sending volume, `0` (muted) to `100` (default/max).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the update completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the update succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the update.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was updated.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resulting sending volume.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_update_receiving_volume

**Epic Online Services Function:** [EOS_RTCAudio_UpdateReceivingVolume](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-update-receiving-volume)

Sets the local user's overall incoming (playback) volume for a room, applied on top of any individual
[eos_rtc_audio_update_participant_volume](rtc#eos_rtc_audio_update_participant_volume) settings.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_update_receiving_volume(local_user_id, room_name, volume, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID receiving audio.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to update.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new receiving volume, `0` (muted) to `100` (default/max).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the update completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the update succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the update.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was updated.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resulting receiving volume.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_update_participant_volume

**Epic Online Services Function:** [EOS_RTCAudio_UpdateParticipantVolume](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-update-participant-volume)

Sets the local user's incoming volume for one specific participant, on top of the overall
[eos_rtc_audio_update_receiving_volume](rtc#eos_rtc_audio_update_receiving_volume) setting.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_update_participant_volume(local_user_id, room_name, participant_id, volume, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID receiving audio.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose incoming volume to change.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The new volume for this participant, `0` (muted) to `100` (default/max).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the update completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the update succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the update.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The participant whose volume was updated.|
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resulting volume for that participant.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_get_input_devices_count

**Epic Online Services Function:** [EOS_RTCAudio_GetInputDevicesCount](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-get-input-devices-count)

Returns how many audio input (microphone) devices are known. Call
[eos_rtc_audio_query_input_devices](rtc#eos_rtc_audio_query_input_devices) first to (re)populate this list.

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_get_input_devices_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_copy_input_device_info_by_index

**Epic Online Services Function:** [EOS_RTCAudio_CopyInputDeviceInformationByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-copy-input-device-information-by-index)

Copies information about one audio input device by index (`0` to
[eos_rtc_audio_get_input_devices_count](rtc#eos_rtc_audio_get_input_devices_count)` - 1`).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_copy_input_device_info_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the device to copy.|

<br>

**Returns:**

> [EpicRTCAudioInputDeviceInfo](rtc#epicrtcaudioinputdeviceinfo)

`undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_get_output_devices_count

**Epic Online Services Function:** [EOS_RTCAudio_GetOutputDevicesCount](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-get-output-devices-count)

Returns how many audio output (speaker/headphone) devices are known. Call
[eos_rtc_audio_query_output_devices](rtc#eos_rtc_audio_query_output_devices) first to (re)populate this list.

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_get_output_devices_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_copy_output_device_info_by_index

**Epic Online Services Function:** [EOS_RTCAudio_CopyOutputDeviceInformationByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-copy-output-device-information-by-index)

Copies information about one audio output device by index (`0` to
[eos_rtc_audio_get_output_devices_count](rtc#eos_rtc_audio_get_output_devices_count)` - 1`).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_copy_output_device_info_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the device to copy.|

<br>

**Returns:**

> [EpicRTCAudioOutputDeviceInfo](rtc#epicrtcaudiooutputdeviceinfo)

`undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_query_input_devices

**Epic Online Services Function:** [EOS_RTCAudio_QueryInputDevicesInformation](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-query-input-devices-information)

Refreshes the local audio input device list. Call this before reading
[eos_rtc_audio_get_input_devices_count](rtc#eos_rtc_audio_get_input_devices_count)/[eos_rtc_audio_copy_input_device_info_by_index](rtc#eos_rtc_audio_copy_input_device_info_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_query_input_devices(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the device list has been refreshed.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the query succeeded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_query_output_devices

**Epic Online Services Function:** [EOS_RTCAudio_QueryOutputDevicesInformation](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-query-output-devices-information)

Refreshes the local audio output device list. Call this before reading
[eos_rtc_audio_get_output_devices_count](rtc#eos_rtc_audio_get_output_devices_count)/[eos_rtc_audio_copy_output_device_info_by_index](rtc#eos_rtc_audio_copy_output_device_info_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_query_output_devices(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the device list has been refreshed.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the query succeeded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_set_input_device_settings

**Epic Online Services Function:** [EOS_RTCAudio_SetInputDeviceSettings](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-set-input-device-settings)

Selects the audio input device to use and configures platform-level acoustic echo cancellation for it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_set_input_device_settings(local_user_id, real_device_id, platform_aec, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to change the input device for.|
|real_device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The device ID to select (from [eos_rtc_audio_copy_input_device_info_by_index](rtc#eos_rtc_audio_copy_input_device_info_by_index)), or an empty string for the system default.|
|platform_aec|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to enable the platform's own acoustic echo cancellation.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the settings are applied.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the settings are applied.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the settings were applied.|
|real_device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The device ID that ended up selected.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_set_output_device_settings

**Epic Online Services Function:** [EOS_RTCAudio_SetOutputDeviceSettings](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-set-output-device-settings)

Selects the audio output device to use.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_set_output_device_settings(local_user_id, real_device_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to change the output device for.|
|real_device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The device ID to select (from [eos_rtc_audio_copy_output_device_info_by_index](rtc#eos_rtc_audio_copy_output_device_info_by_index)), or an empty string for the system default.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the settings are applied.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the settings are applied.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the settings were applied.|
|real_device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The device ID that ended up selected.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_add_notify_participant_updated

**Epic Online Services Function:** [EOS_RTCAudio_AddNotifyParticipantUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-add-notify-participant-updated)

Registers to be notified when a participant starts/stops speaking or their audio status changes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_add_notify_participant_updated(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for on this room.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to listen on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a participant's audio state changes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_audio_remove_notify_participant_updated](rtc#eos_rtc_audio_remove_notify_participant_updated).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time a participant's audio state changes.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The affected participant.|
|speaking|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if the participant is currently detected as speaking.|
|audio_status|[EpicRTCAudioStatus](rtc#epicrtcaudiostatus)|The participant's current audio status.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_remove_notify_participant_updated

**Epic Online Services Function:** [EOS_RTCAudio_RemoveNotifyParticipantUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-remove-notify-participant-updated)

Unregisters a notification previously registered with
[eos_rtc_audio_add_notify_participant_updated](rtc#eos_rtc_audio_add_notify_participant_updated).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_remove_notify_participant_updated(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_add_notify_audio_devices_changed

**Epic Online Services Function:** [EOS_RTCAudio_AddNotifyAudioDevicesChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-add-notify-audio-devices-changed)

Registers to be notified when the system's available audio devices change (e.g. headphones plugged
in/unplugged). Not tied to a specific room or user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_add_notify_audio_devices_changed(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time the available audio devices change.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_audio_remove_notify_audio_devices_changed](rtc#eos_rtc_audio_remove_notify_audio_devices_changed).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time the available audio devices change.

|Key|Type|Description|
|----|----|----|
|triggered|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Always `true` - this notification carries no further payload, treat its<br>firing as a signal to re-query devices via [eos_rtc_audio_query_input_devices](rtc#eos_rtc_audio_query_input_devices)/<br>[eos_rtc_audio_query_output_devices](rtc#eos_rtc_audio_query_output_devices).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_remove_notify_audio_devices_changed

**Epic Online Services Function:** [EOS_RTCAudio_RemoveNotifyAudioDevicesChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-remove-notify-audio-devices-changed)

Unregisters a notification previously registered with
[eos_rtc_audio_add_notify_audio_devices_changed](rtc#eos_rtc_audio_add_notify_audio_devices_changed).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_remove_notify_audio_devices_changed(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_add_notify_audio_input_state

**Epic Online Services Function:** [EOS_RTCAudio_AddNotifyAudioInputState](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-add-notify-audio-input-state)

Registers to be notified when the local user's microphone input state changes (e.g. starts/stops
recording, or fails).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_add_notify_audio_input_state(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room this is registered on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time the input state changes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_audio_remove_notify_audio_input_state](rtc#eos_rtc_audio_remove_notify_audio_input_state).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time the local user's audio input state changes.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the state applies to.|
|status|[EpicRTCAudioInputStatus](rtc#epicrtcaudioinputstatus)|The new input state.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_remove_notify_audio_input_state

**Epic Online Services Function:** [EOS_RTCAudio_RemoveNotifyAudioInputState](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-remove-notify-audio-input-state)

Unregisters a notification previously registered with
[eos_rtc_audio_add_notify_audio_input_state](rtc#eos_rtc_audio_add_notify_audio_input_state).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_remove_notify_audio_input_state(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_add_notify_audio_output_state

**Epic Online Services Function:** [EOS_RTCAudio_AddNotifyAudioOutputState](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-add-notify-audio-output-state)

Registers to be notified when the local user's audio output (playback) state changes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_add_notify_audio_output_state(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room this is registered on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time the output state changes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_audio_remove_notify_audio_output_state](rtc#eos_rtc_audio_remove_notify_audio_output_state).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time the local user's audio output state changes.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the state applies to.|
|status|[EpicRTCAudioOutputStatus](rtc#epicrtcaudiooutputstatus)|The new output state.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_remove_notify_audio_output_state

**Epic Online Services Function:** [EOS_RTCAudio_RemoveNotifyAudioOutputState](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-remove-notify-audio-output-state)

Unregisters a notification previously registered with
[eos_rtc_audio_add_notify_audio_output_state](rtc#eos_rtc_audio_add_notify_audio_output_state).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_remove_notify_audio_output_state(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_send_audio

**Epic Online Services Function:** [EOS_RTCAudio_SendAudio](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-send-audio)

Sends manually-captured PCM audio into the room. Only meaningful for a room joined with
`manual_audio_input` set to `true` on [eos_rtc_join_room](rtc#eos_rtc_join_room) - otherwise the SDK is already
capturing from the platform's default input device and this call has nothing to contribute.

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_send_audio(local_user_id, room_name, sample_rate, channels, frames_count, frames)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID sending audio.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to send audio into.|
|sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The sample rate of `frames`, in Hz (e.g. `48000`).|
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel count of `frames` (e.g. `1` for mono, `2` for stereo).|
|frames_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of frames (samples per channel) in `frames`.|
|frames|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Signed 16-bit PCM samples, interleaved by channel. Must hold at least<br>`frames_count * channels * 2` bytes.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the audio was accepted.

<br>

**Example:**

```gml
var _frame_count = 480;
var _channels = 1;
var _buffer = buffer_create(_frame_count * _channels * 2, buffer_fixed, 2);
// ... fill _buffer with captured int16 PCM samples ...
eos_rtc_audio_send_audio(local_user_id, room_name, 48000, _channels, _frame_count, _buffer);
buffer_delete(_buffer);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_add_notify_audio_before_send

**Epic Online Services Function:** [EOS_RTCAudio_AddNotifyAudioBeforeSend](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-add-notify-audio-before-send)

Registers to observe the local user's outgoing audio right before it's sent, e.g. for a mic-activity
meter or your own recording. The callback only carries metadata (sample rate/channels/frame count and
a `handle_id`) - call [eos_rtc_audio_before_send_data_fetch](rtc#eos_rtc_audio_before_send_data_fetch) with that `handle_id` to copy
out the actual PCM frames.

> [!WARNING]
>
>  Fetch the data synchronously inside your callback, on the same frame it fires.
> `handle_id` is only valid until fetched **or until this same registration fires again**, whichever
> happens first - deferring the fetch risks the frames already being gone.

> [!WARNING]
>
>  The underlying EOS SDK documents this hook as a **synchronous, in-place modification
> point** - natively, you could edit `EOS_RTCAudio_AudioBuffer` in place to apply a custom filter/effect
> before the SDK sends it. This extension's `GMFunction` callback model always runs your GML on the next
> frame, so that in-place modification is **not achievable through this binding** - you can only observe
> a copy of the frames after the fact, not alter what actually gets sent. If you need real-time audio
> processing, do it before calling [eos_rtc_audio_send_audio](rtc#eos_rtc_audio_send_audio) in manual-audio-input mode.

> [!NOTE]
>
>  This callback can fire from an internal SDK thread, not just the main thread during
> [eos_platform_tick](platform#eos_platform_tick) - the same caveat as [eos_logging_set_callback](logging#eos_logging_set_callback) (see
> [Logging](logging)). Firing the `GMFunction` itself is still safe from any thread; this only matters if
> your handler code assumes it's always running in step with your own game logic.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_add_notify_audio_before_send(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room this is registered on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time outgoing audio is about to be sent.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_audio_remove_notify_audio_before_send](rtc#eos_rtc_audio_remove_notify_audio_before_send).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time outgoing audio is about to be sent.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the audio is being sent to.|
|sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The sample rate of the pending frames, in Hz.|
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel count of the pending frames.|
|frames_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of frames available.|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass to [eos_rtc_audio_before_send_data_fetch](rtc#eos_rtc_audio_before_send_data_fetch) to copy out the<br>actual PCM bytes (`frames_count * channels * 2` bytes).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_remove_notify_audio_before_send

**Epic Online Services Function:** [EOS_RTCAudio_RemoveNotifyAudioBeforeSend](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-remove-notify-audio-before-send)

Unregisters a notification previously registered with
[eos_rtc_audio_add_notify_audio_before_send](rtc#eos_rtc_audio_add_notify_audio_before_send).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_remove_notify_audio_before_send(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_before_send_data_fetch

Copies the PCM frames referenced by a `handle_id` from
[Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) on [eos_rtc_audio_add_notify_audio_before_send](rtc#eos_rtc_audio_add_notify_audio_before_send) into `out_buffer`, and
releases the extension's copy of them. `out_buffer` must be at least `frames_count * channels * 2`
bytes (from the same callback firing).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_before_send_data_fetch(handle_id, out_buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle from the `EpicRTCAudioBeforeSendCallbackInfo` callback firing.|
|out_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Receives the raw signed 16-bit PCM samples.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`false` if `handle_id` is unknown, already fetched, or `out_buffer` is too small.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_add_notify_audio_before_render

**Epic Online Services Function:** [EOS_RTCAudio_AddNotifyAudioBeforeRender](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-before-render)

Registers to observe a participant's incoming audio right before it's rendered (played back), e.g.
for a per-participant activity meter or your own custom playback. As with
[eos_rtc_audio_add_notify_audio_before_send](rtc#eos_rtc_audio_add_notify_audio_before_send), the callback only carries metadata - call
[eos_rtc_audio_before_render_data_fetch](rtc#eos_rtc_audio_before_render_data_fetch) with the given `handle_id` to copy out the PCM
frames.

> [!WARNING]
>
>  Fetch the data synchronously inside your callback, on the same frame it fires.
> `handle_id` is only valid until fetched **or until this same registration fires again**, whichever
> happens first - this notification can deliver different participants back-to-back, so a deferred
> fetch risks reading a different participant's frames than the metadata you received.

> [!WARNING]
>
>  Like [eos_rtc_audio_add_notify_audio_before_send](rtc#eos_rtc_audio_add_notify_audio_before_send), the EOS SDK documents this as
> a synchronous in-place modification point (for custom mixing/effects), which this extension's
> next-frame `GMFunction` callback model cannot provide - you can only observe a copy of the frames
> after they've already been (or are about to be) rendered, not alter the actual playback.

> [!NOTE]
>
>  Like [eos_rtc_audio_add_notify_audio_before_send](rtc#eos_rtc_audio_add_notify_audio_before_send), this callback can fire from an
> internal SDK thread rather than the main thread - see [Logging](logging)'s
> [eos_logging_set_callback](logging#eos_logging_set_callback) note for the same caveat.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_add_notify_audio_before_render(local_user_id, room_name, unmixed_audio, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room this is registered on.|
|unmixed_audio|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to receive each remote participant's audio separately;<br>`false` to receive the already-mixed room audio.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time incoming audio is about to be rendered.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_audio_remove_notify_audio_before_render](rtc#eos_rtc_audio_remove_notify_audio_before_render).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time incoming audio is about to be rendered.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the audio belongs to.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The participant this audio came from (meaningful when<br>`unmixed_audio` was `true`; otherwise a placeholder for the mixed room output).|
|sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The sample rate of the pending frames, in Hz.|
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The channel count of the pending frames.|
|frames_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of frames available.|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass to [eos_rtc_audio_before_render_data_fetch](rtc#eos_rtc_audio_before_render_data_fetch) to copy out the<br>actual PCM bytes (`frames_count * channels * 2` bytes).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_remove_notify_audio_before_render

**Epic Online Services Function:** [EOS_RTCAudio_RemoveNotifyAudioBeforeRender](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-remove-notify-audio-before-render)

Unregisters a notification previously registered with
[eos_rtc_audio_add_notify_audio_before_render](rtc#eos_rtc_audio_add_notify_audio_before_render).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_remove_notify_audio_before_render(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_before_render_data_fetch

Copies the PCM frames referenced by a `handle_id` from
[Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) on [eos_rtc_audio_add_notify_audio_before_render](rtc#eos_rtc_audio_add_notify_audio_before_render) into `out_buffer`, and
releases the extension's copy of them. `out_buffer` must be at least `frames_count * channels * 2`
bytes (from the same callback firing).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_before_render_data_fetch(handle_id, out_buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle from the `EpicRTCAudioBeforeRenderCallbackInfo` callback firing.|
|out_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Receives the raw signed 16-bit PCM samples.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`false` if `handle_id` is unknown, already fetched, or `out_buffer` is too small.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_register_platform_user

**Epic Online Services Function:** [EOS_RTCAudio_RegisterPlatformUser](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-register-platform-user)

Registers a platform-specific user ID with the RTC audio system, required on some platforms before
that user's audio can be captured/rendered.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_register_platform_user(rtc_platform_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|rtc_platform_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The platform-specific user ID to register.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once registration completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after registration completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if registration succeeded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_audio_unregister_platform_user

**Epic Online Services Function:** [EOS_RTCAudio_UnregisterPlatformUser](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-audio-unregister-platform-user)

Unregisters a platform-specific user ID previously registered with
[eos_rtc_audio_register_platform_user](rtc#eos_rtc_audio_register_platform_user).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_audio_unregister_platform_user(rtc_platform_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|rtc_platform_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The platform-specific user ID to unregister.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once unregistration completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after unregistration completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if unregistration succeeded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_send_data

**Epic Online Services Function:** [EOS_RTCData_SendData](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-data-send-data)

Sends a data message to every other participant in the room over the RTC data channel. Sending must
first be enabled with [eos_rtc_data_update_sending](rtc#eos_rtc_data_update_sending).

> [!NOTE]
>
>  The RTC data channel restricts how much data a player can send - see the
> [RTC Data Interface](https://dev.epicgames.com/docs/game-services/real-time-communication-interface/rtc-data-interface#rtc-data-service-limits)
> documentation for the current limits.

<br>

**Syntax:**

> ```gml
> eos_rtc_data_send_data(local_user_id, room_name, data, bytes)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID sending the message.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to send to.|
|data|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The raw bytes to send.|
|bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of bytes from `data` to send.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

`EpicResult.Success` if the message was accepted for sending.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_update_sending

**Epic Online Services Function:** [EOS_RTCData_UpdateSending](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-data-update-sending)

Enables or disables the local user's ability to send data messages in a room.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_data_update_sending(local_user_id, room_name, data_enabled, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID sending data.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room to update.|
|data_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to allow sending data, `false` to disable it.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the update completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the update succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the update.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was updated.|
|data_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resulting sending state.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_update_receiving

**Epic Online Services Function:** [EOS_RTCData_UpdateReceiving](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-data-update-receiving)

Enables or disables receiving data messages from one participant, or from everyone in the room.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_data_update_receiving(local_user_id, room_name, participant_id, data_enabled, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID receiving data.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to change the receiving state for, or an empty<br>string to change it for every participant in the room at once.|
|data_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to receive data messages, `false` to ignore them.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the update completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once after the update completes.

|Key|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the update succeeded.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that requested the update.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room that was updated.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The participant this update applies to.|
|data_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The resulting receiving state.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_add_notify_data_received

**Epic Online Services Function:** [EOS_RTCData_AddNotifyDataReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-data-add-notify-data-received)

Registers to be notified when a data message is received from another participant. As with the audio
before-send/before-render hooks, the callback only carries metadata (`data_length_bytes` and a
`handle_id`) - call [eos_rtc_data_received_data_fetch](rtc#eos_rtc_data_received_data_fetch) with that `handle_id` to copy out the
actual bytes.

> [!WARNING]
>
>  Fetch the data synchronously inside your callback, on the same frame it fires. `handle_id`
> is only valid until fetched **or until this same registration fires again**, whichever happens first -
> this notification can deliver different participants back-to-back, so a deferred fetch risks reading a
> different participant's bytes than the metadata you received.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_data_add_notify_data_received(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room this is registered on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a data message is received.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_data_remove_notify_data_received](rtc#eos_rtc_data_remove_notify_data_received).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time a data message is received.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the message was sent in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The participant who sent the message.|
|data_length_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of the received message, in bytes.|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass to [eos_rtc_data_received_data_fetch](rtc#eos_rtc_data_received_data_fetch) to copy out the actual<br>bytes (`data_length_bytes` bytes).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_remove_notify_data_received

**Epic Online Services Function:** [EOS_RTCData_RemoveNotifyDataReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-data-remove-notify-data-received)

Unregisters a notification previously registered with
[eos_rtc_data_add_notify_data_received](rtc#eos_rtc_data_add_notify_data_received).

<br>

**Syntax:**

> ```gml
> eos_rtc_data_remove_notify_data_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_received_data_fetch

Copies the raw bytes referenced by a `handle_id` from [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) on
[eos_rtc_data_add_notify_data_received](rtc#eos_rtc_data_add_notify_data_received) into `out_buffer`, and releases the extension's copy
of them. `out_buffer` must be at least `data_length_bytes` (from the same callback firing).

<br>

**Syntax:**

> ```gml
> eos_rtc_data_received_data_fetch(handle_id, out_buffer)
> ```

|Argument|Type|Description|
|----|----|----|
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle from the `EpicRTCDataReceivedCallbackInfo` callback firing.|
|out_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|Receives the raw received bytes.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`false` if `handle_id` is unknown, already fetched, or `out_buffer` is too small.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_add_notify_participant_updated

**Epic Online Services Function:** [EOS_RTCData_AddNotifyParticipantUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-data-add-notify-participant-updated)

Registers to be notified when a participant's data-channel status changes (e.g. becomes able/unable
to exchange data messages).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_rtc_data_add_notify_participant_updated(local_user_id, room_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to listen for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room this is registered on.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a participant's data-channel status changes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID for use with
[eos_rtc_data_remove_notify_participant_updated](rtc#eos_rtc_data_remove_notify_participant_updated).

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires each time a participant's data-channel status changes.

|Key|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID this notification is registered for.|
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The room the participant is in.|
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The affected participant.|
|data_status|[EpicRTCDataStatus](rtc#epicrtcdatastatus)|The participant's new data-channel status.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_rtc_data_remove_notify_participant_updated

**Epic Online Services Function:** [EOS_RTCData_RemoveNotifyParticipantUpdated](https://dev.epicgames.com/docs/api-ref/functions/eos-rtc-data-remove-notify-participant-updated)

Unregisters a notification previously registered with
[eos_rtc_data_add_notify_participant_updated](rtc#eos_rtc_data_add_notify_participant_updated).

<br>

**Syntax:**

> ```gml
> eos_rtc_data_remove_notify_participant_updated(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID to remove.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioStatus

A participant's (or room's) audio sending/receiving status.

These constants are referenced by the following functions:

* [eos_rtc_audio_update_sending](rtc#eos_rtc_audio_update_sending)
* [eos_rtc_audio_add_notify_participant_updated](rtc#eos_rtc_audio_add_notify_participant_updated)

These constants are referenced by the following structs:

* [EpicRTCAudioParticipantUpdatedCallbackInfo](rtc#epicrtcaudioparticipantupdatedcallbackinfo)
* [EpicRTCAudioUpdateSendingCallbackInfo](rtc#epicrtcaudioupdatesendingcallbackinfo)

<br>

|Member|Description|
|----|----|
|`Unsupported`||
|`Enabled`||
|`Disabled`||
|`AdminDisabled`||
|`NotListeningDisabled`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioInputStatus

The local user's microphone input state. See
[eos_rtc_audio_add_notify_audio_input_state](rtc#eos_rtc_audio_add_notify_audio_input_state).

These constants are referenced by the following functions:

* [eos_rtc_audio_add_notify_audio_input_state](rtc#eos_rtc_audio_add_notify_audio_input_state)

These constants are referenced by the following structs:

* [EpicRTCAudioInputStateCallbackInfo](rtc#epicrtcaudioinputstatecallbackinfo)

<br>

|Member|Description|
|----|----|
|`Idle`||
|`Recording`||
|`RecordingSilent`||
|`RecordingDisconnected`||
|`Failed`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioOutputStatus

The local user's audio output (playback) state. See
[eos_rtc_audio_add_notify_audio_output_state](rtc#eos_rtc_audio_add_notify_audio_output_state).

These constants are referenced by the following functions:

* [eos_rtc_audio_add_notify_audio_output_state](rtc#eos_rtc_audio_add_notify_audio_output_state)

These constants are referenced by the following structs:

* [EpicRTCAudioOutputStateCallbackInfo](rtc#epicrtcaudiooutputstatecallbackinfo)

<br>

|Member|Description|
|----|----|
|`Idle`||
|`Playing`||
|`Failed`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCDataStatus

A participant's data-channel status. See
[eos_rtc_data_add_notify_participant_updated](rtc#eos_rtc_data_add_notify_participant_updated).

These constants are referenced by the following functions:

* [eos_rtc_data_add_notify_participant_updated](rtc#eos_rtc_data_add_notify_participant_updated)

These constants are referenced by the following structs:

* [EpicRTCDataParticipantUpdatedCallbackInfo](rtc#epicrtcdataparticipantupdatedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`Unsupported`||
|`Enabled`||
|`Disabled`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCParticipantStatus

Whether a room participant joined or left. See
[eos_rtc_add_notify_participant_status_changed](rtc#eos_rtc_add_notify_participant_status_changed).

These constants are referenced by the following functions:

* [eos_rtc_add_notify_participant_status_changed](rtc#eos_rtc_add_notify_participant_status_changed)

These constants are referenced by the following structs:

* [EpicRTCParticipantStatusChangedCallbackInfo](rtc#epicrtcparticipantstatuschangedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`Joined`||
|`Left`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCBackgroundMode

How the RTC system should behave when the application goes to the background. This is a
platform-level `EOS_Platform_RTCOptions` setting configured when the SDK platform handle is created -
this extension's [eos_platform_create](platform#eos_platform_create) binding does not currently expose it, so this enum's
values aren't reachable from any function in this module today. Documented here for completeness
since it's part of the generated API surface.

<br>

|Member|Description|
|----|----|
|`LeaveRooms`||
|`KeepRoomsAlive`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCOption

A single room-level key/value option, as reported by [eos_rtc_join_room](rtc#eos_rtc_join_room)'s callback.

This struct is referenced by the following functions:

* [eos_rtc_join_room](rtc#eos_rtc_join_room)

This struct is referenced by the following structs:

* [EpicRTCJoinRoomCallbackInfo](rtc#epicrtcjoinroomcallbackinfo)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCParticipantMetadata

A single key/value metadata entry attached to a room participant.

This struct is referenced by the following functions:

* [eos_rtc_add_notify_participant_status_changed](rtc#eos_rtc_add_notify_participant_status_changed)

This struct is referenced by the following structs:

* [EpicRTCParticipantStatusChangedCallbackInfo](rtc#epicrtcparticipantstatuschangedcallbackinfo)

<br>

|Member|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCLeaveRoomCallbackInfo

Result of [eos_rtc_leave_room](rtc#eos_rtc_leave_room).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCBlockParticipantCallbackInfo

Result of [eos_rtc_block_participant](rtc#eos_rtc_block_participant).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|blocked|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCDisconnectedCallbackInfo

Payload of [eos_rtc_add_notify_disconnected](rtc#eos_rtc_add_notify_disconnected)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCRoomStatisticsUpdatedInfo

Payload of [eos_rtc_add_notify_room_statistics_updated](rtc#eos_rtc_add_notify_room_statistics_updated)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|statistic|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioParticipantUpdatedCallbackInfo

Payload of [eos_rtc_audio_add_notify_participant_updated](rtc#eos_rtc_audio_add_notify_participant_updated)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|speaking|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|audio_status|[EpicRTCAudioStatus](rtc#epicrtcaudiostatus)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioDevicesChangedCallbackInfo

Payload of [eos_rtc_audio_add_notify_audio_devices_changed](rtc#eos_rtc_audio_add_notify_audio_devices_changed)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|triggered|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioInputStateCallbackInfo

Payload of [eos_rtc_audio_add_notify_audio_input_state](rtc#eos_rtc_audio_add_notify_audio_input_state)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|status|[EpicRTCAudioInputStatus](rtc#epicrtcaudioinputstatus)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioOutputStateCallbackInfo

Payload of [eos_rtc_audio_add_notify_audio_output_state](rtc#eos_rtc_audio_add_notify_audio_output_state)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|status|[EpicRTCAudioOutputStatus](rtc#epicrtcaudiooutputstatus)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioUpdateSendingCallbackInfo

Result of [eos_rtc_audio_update_sending](rtc#eos_rtc_audio_update_sending).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|audio_status|[EpicRTCAudioStatus](rtc#epicrtcaudiostatus)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioUpdateReceivingCallbackInfo

Result of [eos_rtc_audio_update_receiving](rtc#eos_rtc_audio_update_receiving).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|audio_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioUpdateSendingVolumeCallbackInfo

Result of [eos_rtc_audio_update_sending_volume](rtc#eos_rtc_audio_update_sending_volume).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioUpdateReceivingVolumeCallbackInfo

Result of [eos_rtc_audio_update_receiving_volume](rtc#eos_rtc_audio_update_receiving_volume).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioUpdateParticipantVolumeCallbackInfo

Result of [eos_rtc_audio_update_participant_volume](rtc#eos_rtc_audio_update_participant_volume).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|volume|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioInputDeviceInfo

An audio input device, from [eos_rtc_audio_copy_input_device_info_by_index](rtc#eos_rtc_audio_copy_input_device_info_by_index).

This struct is referenced by the following functions:

* [eos_rtc_audio_copy_input_device_info_by_index](rtc#eos_rtc_audio_copy_input_device_info_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|default_device|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|device_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioOutputDeviceInfo

An audio output device, from [eos_rtc_audio_copy_output_device_info_by_index](rtc#eos_rtc_audio_copy_output_device_info_by_index).

This struct is referenced by the following functions:

* [eos_rtc_audio_copy_output_device_info_by_index](rtc#eos_rtc_audio_copy_output_device_info_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|default_device|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|device_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioSetInputDeviceSettingsCallbackInfo

Result of [eos_rtc_audio_set_input_device_settings](rtc#eos_rtc_audio_set_input_device_settings).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|real_device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioSetOutputDeviceSettingsCallbackInfo

Result of [eos_rtc_audio_set_output_device_settings](rtc#eos_rtc_audio_set_output_device_settings).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|real_device_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioQueryInputDevicesCallbackInfo

Result of [eos_rtc_audio_query_input_devices](rtc#eos_rtc_audio_query_input_devices).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioQueryOutputDevicesCallbackInfo

Result of [eos_rtc_audio_query_output_devices](rtc#eos_rtc_audio_query_output_devices).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioBeforeSendCallbackInfo

Payload of [eos_rtc_audio_add_notify_audio_before_send](rtc#eos_rtc_audio_add_notify_audio_before_send)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm). Metadata
only - fetch the actual PCM bytes with [eos_rtc_audio_before_send_data_fetch](rtc#eos_rtc_audio_before_send_data_fetch).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|frames_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioBeforeRenderCallbackInfo

Payload of [eos_rtc_audio_add_notify_audio_before_render](rtc#eos_rtc_audio_add_notify_audio_before_render)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).
Metadata only - fetch the actual PCM bytes with [eos_rtc_audio_before_render_data_fetch](rtc#eos_rtc_audio_before_render_data_fetch).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|sample_rate|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|channels|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|frames_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioRegisterPlatformUserCallbackInfo

Result of [eos_rtc_audio_register_platform_user](rtc#eos_rtc_audio_register_platform_user).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCAudioUnregisterPlatformUserCallbackInfo

Result of [eos_rtc_audio_unregister_platform_user](rtc#eos_rtc_audio_unregister_platform_user).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCDataParticipantUpdatedCallbackInfo

Payload of [eos_rtc_data_add_notify_participant_updated](rtc#eos_rtc_data_add_notify_participant_updated)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|data_status|[EpicRTCDataStatus](rtc#epicrtcdatastatus)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCDataReceivedCallbackInfo

Payload of [eos_rtc_data_add_notify_data_received](rtc#eos_rtc_data_add_notify_data_received)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm). Metadata
only - fetch the actual bytes with [eos_rtc_data_received_data_fetch](rtc#eos_rtc_data_received_data_fetch).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|data_length_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCDataUpdateSendingCallbackInfo

Result of [eos_rtc_data_update_sending](rtc#eos_rtc_data_update_sending).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|data_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCDataUpdateReceivingCallbackInfo

Result of [eos_rtc_data_update_receiving](rtc#eos_rtc_data_update_receiving).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|data_enabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCJoinRoomCallbackInfo

Result of [eos_rtc_join_room](rtc#eos_rtc_join_room).

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_options|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicRTCOption](rtc#epicrtcoption)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRTCParticipantStatusChangedCallbackInfo

Payload of [eos_rtc_add_notify_participant_status_changed](rtc#eos_rtc_add_notify_participant_status_changed)'s [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|room_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|participant_status|[EpicRTCParticipantStatus](rtc#epicrtcparticipantstatus)||
|participant_in_blocklist|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|participant_metadata|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [EpicRTCParticipantMetadata](rtc#epicrtcparticipantmetadata)||

<br>


---
