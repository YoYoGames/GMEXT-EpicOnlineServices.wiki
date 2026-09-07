<a id="top"></a>

# **Custom Invites**

**Epic Online Services Interface:** [Custom Invites Interface](https://dev.epicgames.com/docs/api-ref/interfaces/custom-invites)

The [Custom Invites Interface](https://dev.epicgames.com/docs/api-ref/interfaces/custom-invites) lets players invite each other using a payload defined entirely by your game (a lobby id, a session join string, or anything else you need), instead of relying on a specific EOS lobby/session. It also covers "request to join" - a player asking to join someone without having received an invite first - and surfaces platform-native invite/share UI actions so you can respond to them with your own custom invite.

> [!NOTE]
>
>  Only one callback can be registered at a time per notification type in this module - registering a new one replaces the previous registration rather than adding a second listener.

## Functions

Provided functions:

* [eos_custominvites_set_custom_invite](custom_invites#eos_custominvites_set_custom_invite)
* [eos_custominvites_send_custom_invite](custom_invites#eos_custominvites_send_custom_invite)
* [eos_custominvites_finalize_invite](custom_invites#eos_custominvites_finalize_invite)
* [eos_custominvites_send_request_to_join](custom_invites#eos_custominvites_send_request_to_join)
* [eos_custominvites_accept_request_to_join](custom_invites#eos_custominvites_accept_request_to_join)
* [eos_custominvites_reject_request_to_join](custom_invites#eos_custominvites_reject_request_to_join)
* [eos_custominvites_add_notify_custom_invite_received](custom_invites#eos_custominvites_add_notify_custom_invite_received)
* [eos_custominvites_remove_notify_custom_invite_received](custom_invites#eos_custominvites_remove_notify_custom_invite_received)
* [eos_custominvites_add_notify_custom_invite_accepted](custom_invites#eos_custominvites_add_notify_custom_invite_accepted)
* [eos_custominvites_remove_notify_custom_invite_accepted](custom_invites#eos_custominvites_remove_notify_custom_invite_accepted)
* [eos_custominvites_add_notify_custom_invite_rejected](custom_invites#eos_custominvites_add_notify_custom_invite_rejected)
* [eos_custominvites_remove_notify_custom_invite_rejected](custom_invites#eos_custominvites_remove_notify_custom_invite_rejected)
* [eos_custominvites_add_notify_request_to_join_response_received](custom_invites#eos_custominvites_add_notify_request_to_join_response_received)
* [eos_custominvites_remove_notify_request_to_join_response_received](custom_invites#eos_custominvites_remove_notify_request_to_join_response_received)
* [eos_custominvites_add_notify_request_to_join_received](custom_invites#eos_custominvites_add_notify_request_to_join_received)
* [eos_custominvites_remove_notify_request_to_join_received](custom_invites#eos_custominvites_remove_notify_request_to_join_received)
* [eos_custominvites_add_notify_send_custom_native_invite_requested](custom_invites#eos_custominvites_add_notify_send_custom_native_invite_requested)
* [eos_custominvites_remove_notify_send_custom_native_invite_requested](custom_invites#eos_custominvites_remove_notify_send_custom_native_invite_requested)
* [eos_custominvites_add_notify_request_to_join_accepted](custom_invites#eos_custominvites_add_notify_request_to_join_accepted)
* [eos_custominvites_remove_notify_request_to_join_accepted](custom_invites#eos_custominvites_remove_notify_request_to_join_accepted)
* [eos_custominvites_add_notify_request_to_join_rejected](custom_invites#eos_custominvites_add_notify_request_to_join_rejected)
* [eos_custominvites_remove_notify_request_to_join_rejected](custom_invites#eos_custominvites_remove_notify_request_to_join_rejected)

## Structs

These are the structs used by this API:

* [EpicCustomInvitesSendCustomInviteCallbackInfo](custom_invites#epiccustominvitessendcustominvitecallbackinfo)
* [EpicCustomInvitesCustomInviteReceivedCallbackInfo](custom_invites#epiccustominvitescustominvitereceivedcallbackinfo)
* [EpicCustomInvitesCustomInviteAcceptedCallbackInfo](custom_invites#epiccustominvitescustominviteacceptedcallbackinfo)
* [EpicCustomInvitesCustomInviteRejectedCallbackInfo](custom_invites#epiccustominvitescustominviterejectedcallbackinfo)
* [EpicCustomInvitesSendRequestToJoinCallbackInfo](custom_invites#epiccustominvitessendrequesttojoincallbackinfo)
* [EpicCustomInvitesRequestToJoinResponseReceivedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinresponsereceivedcallbackinfo)
* [EpicCustomInvitesRequestToJoinReceivedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinreceivedcallbackinfo)
* [EpicCustomInvitesAcceptRequestToJoinCallbackInfo](custom_invites#epiccustominvitesacceptrequesttojoincallbackinfo)
* [EpicCustomInvitesRejectRequestToJoinCallbackInfo](custom_invites#epiccustominvitesrejectrequesttojoincallbackinfo)
* [EpicCustomInvitesSendCustomNativeInviteRequestedCallbackInfo](custom_invites#epiccustominvitessendcustomnativeinviterequestedcallbackinfo)
* [EpicCustomInvitesRequestToJoinAcceptedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinacceptedcallbackinfo)
* [EpicCustomInvitesRequestToJoinRejectedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinrejectedcallbackinfo)

## Constants

These are the constants used by this API:

* [EpicRequestToJoinResponse](custom_invites#epicrequesttojoinresponse)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_set_custom_invite

**Epic Online Services Function:** [EOS_CustomInvites_SetCustomInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-set-custom-invite)

This function sets the payload that will be attached to any custom invite this local user sends afterwards, whether sent through [eos_custominvites_send_custom_invite](custom_invites#eos_custominvites_send_custom_invite) or through a platform-native invite flow (see [eos_custominvites_add_notify_send_custom_native_invite_requested](custom_invites#eos_custominvites_add_notify_send_custom_native_invite_requested)). Call this before sending an invite; the payload set here is what shows up as `payload` on the recipient's [EpicCustomInvitesCustomInviteReceivedCallbackInfo](custom_invites#epiccustominvitescustominvitereceivedcallbackinfo).

<br>

**Syntax:**

> ```gml
> eos_custominvites_set_custom_invite(local_user_id, payload)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user setting the invite.|
|payload|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Application-defined data to attach to this user's outgoing custom invites (e.g. a lobby or session join string). The format is entirely up to your game.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` on success. On `false`, call [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>

**Example:**

```gml
eos_custominvites_set_custom_invite(my_product_user_id, "lobby:" + lobby_id);
```
The above code shows an example of how the function should be used.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_send_custom_invite

**Epic Online Services Function:** [EOS_CustomInvites_SendCustomInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-send-custom-invite)

This function sends a custom invite (carrying whatever payload was last set with [eos_custominvites_set_custom_invite](custom_invites#eos_custominvites_set_custom_invite)) to one or more target users.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_send_custom_invite(local_user_id, target_user_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user sending the invite.|
|target_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User IDs of the users to invite.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this async request completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when the send request completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesSendCustomInviteCallbackInfo](custom_invites#epiccustominvitessendcustominvitecallbackinfo)||

<br>

**Example:**

```gml
eos_custominvites_send_custom_invite(my_product_user_id, [friend_product_user_id], function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message("Custom invite sent to: " + string(_result.target_user_ids));
    }
});
```
The above code shows an example of how the function should be used.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_finalize_invite

**Epic Online Services Function:** [EOS_CustomInvites_FinalizeInvite](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-finalize-invite)

This function tells the EOS SDK that the local user has finished processing a custom invite they received (i.e. it was shown to the user, or handled and discarded). Call this once you're done handling the invite reported through [eos_custominvites_add_notify_custom_invite_received](custom_invites#eos_custominvites_add_notify_custom_invite_received), using the same `custom_invite_id` from that callback.

<br>

**Syntax:**

> ```gml
> eos_custominvites_finalize_invite(target_user_id, local_user_id, custom_invite_id, processing_result)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who sent the invite.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who received the invite.|
|custom_invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite id from the matching [EpicCustomInvitesCustomInviteReceivedCallbackInfo](custom_invites#epiccustominvitescustominvitereceivedcallbackinfo).|
|processing_result|[EpicResult](general#epicresult)|The result of processing the invite locally. Use `EpicResult.Success` if it was successfully shown/handled.|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` on success. On `false`, call [eos_api_last_error](general#eos_api_last_error) for the reason.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_send_request_to_join

**Epic Online Services Function:** [EOS_CustomInvites_SendRequestToJoin](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-send-request-to-join)

This function sends a request to join to a target user, without that user having sent an invite first. Use this for "ask to join" flows (e.g. a player asking to join a friend who doesn't currently have an open invite out).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_send_request_to_join(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user sending the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user being asked.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the send request completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when the send request completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesSendRequestToJoinCallbackInfo](custom_invites#epiccustominvitessendrequesttojoincallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_accept_request_to_join

**Epic Online Services Function:** [EOS_CustomInvites_AcceptRequestToJoin](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-accept-request-to-join)

This function accepts a request to join that was received through [eos_custominvites_add_notify_request_to_join_received](custom_invites#eos_custominvites_add_notify_request_to_join_received).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_accept_request_to_join(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user accepting the request (the one who was asked).|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose request is being accepted (the one who asked).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the accept request completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when the accept request completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesAcceptRequestToJoinCallbackInfo](custom_invites#epiccustominvitesacceptrequesttojoincallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_reject_request_to_join

**Epic Online Services Function:** [EOS_CustomInvites_RejectRequestToJoin](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-reject-request-to-join)

This function rejects a request to join that was received through [eos_custominvites_add_notify_request_to_join_received](custom_invites#eos_custominvites_add_notify_request_to_join_received).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_reject_request_to_join(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user rejecting the request (the one who was asked).|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose request is being rejected (the one who asked).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the reject request completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when the reject request completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesRejectRequestToJoinCallbackInfo](custom_invites#epiccustominvitesrejectrequesttojoincallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_custom_invite_received

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifyCustomInviteReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-custom-invite-received)

This function registers to receive a notification when a custom invite is received. Once you're done handling a received invite, call [eos_custominvites_finalize_invite](custom_invites#eos_custominvites_finalize_invite).

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_custom_invite_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a custom invite is received.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesCustomInviteReceivedCallbackInfo](custom_invites#epiccustominvitescustominvitereceivedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_custom_invite_received

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifyCustomInviteReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-custom-invite-received)

This function unregisters from receiving notifications when a custom invite is received.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_custom_invite_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_custom_invite_received](custom_invites#eos_custominvites_add_notify_custom_invite_received).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_custom_invite_accepted

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifyCustomInviteAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-custom-invite-accepted)

This function registers to receive a notification when a custom invite this local user sent is accepted by its recipient.

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_custom_invite_accepted(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a sent custom invite is accepted.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesCustomInviteAcceptedCallbackInfo](custom_invites#epiccustominvitescustominviteacceptedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_custom_invite_accepted

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifyCustomInviteAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-custom-invite-accepted)

This function unregisters from receiving notifications when a sent custom invite is accepted.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_custom_invite_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_custom_invite_accepted](custom_invites#eos_custominvites_add_notify_custom_invite_accepted).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_custom_invite_rejected

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifyCustomInviteRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-custom-invite-rejected)

This function registers to receive a notification when a custom invite this local user sent is rejected by its recipient.

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_custom_invite_rejected(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a sent custom invite is rejected.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesCustomInviteRejectedCallbackInfo](custom_invites#epiccustominvitescustominviterejectedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_custom_invite_rejected

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifyCustomInviteRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-custom-invite-rejected)

This function unregisters from receiving notifications when a sent custom invite is rejected.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_custom_invite_rejected(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_custom_invite_rejected](custom_invites#eos_custominvites_add_notify_custom_invite_rejected).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_request_to_join_response_received

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifyRequestToJoinResponseReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-request-to-join-response-received)

This function registers to receive a notification when a request to join this local user sent (via [eos_custominvites_send_request_to_join](custom_invites#eos_custominvites_send_request_to_join)) has been responded to, carrying the actual accept/reject result. This fires regardless of whether the response came through [eos_custominvites_accept_request_to_join](custom_invites#eos_custominvites_accept_request_to_join)/[eos_custominvites_reject_request_to_join](custom_invites#eos_custominvites_reject_request_to_join) or through a platform-native response flow.

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_request_to_join_response_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a sent request to join receives a response.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesRequestToJoinResponseReceivedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinresponsereceivedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_request_to_join_response_received

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifyRequestToJoinResponseReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-request-to-join-response-received)

This function unregisters from receiving notifications about responses to a sent request to join.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_request_to_join_response_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_request_to_join_response_received](custom_invites#eos_custominvites_add_notify_request_to_join_response_received).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_request_to_join_received

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifyRequestToJoinReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-request-to-join-received)

This function registers to receive a notification when this local user receives a request to join from another user. Respond to it with [eos_custominvites_accept_request_to_join](custom_invites#eos_custominvites_accept_request_to_join) or [eos_custominvites_reject_request_to_join](custom_invites#eos_custominvites_reject_request_to_join).

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_request_to_join_received(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a request to join is received.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesRequestToJoinReceivedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinreceivedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_request_to_join_received

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifyRequestToJoinReceived](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-request-to-join-received)

This function unregisters from receiving notifications about incoming requests to join.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_request_to_join_received(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_request_to_join_received](custom_invites#eos_custominvites_add_notify_request_to_join_received).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_send_custom_native_invite_requested

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifySendCustomNativeInviteRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-send-custom-native-invite-requested)

This function registers to receive a notification when the user has requested (via the platform-native share/invite UI, e.g. the console or mobile system invite sheet) that a custom invite be sent. Use this to send your own custom invite (through [eos_custominvites_send_custom_invite](custom_invites#eos_custominvites_send_custom_invite) or another method carrying your own payload) in response to a native platform invite action.

> [!WARNING]
>
>  You **must** call [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) with the callback's `ui_event_id` after handling this notification. Failing to acknowledge the event leaves the platform's native UI hung.

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_send_custom_native_invite_requested(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a native invite send is requested.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesSendCustomNativeInviteRequestedCallbackInfo](custom_invites#epiccustominvitessendcustomnativeinviterequestedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_send_custom_native_invite_requested

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifySendCustomNativeInviteRequested](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-send-custom-native-invite-requested)

This function unregisters from receiving notifications about native invite send requests.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_send_custom_native_invite_requested(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_send_custom_native_invite_requested](custom_invites#eos_custominvites_add_notify_send_custom_native_invite_requested).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_request_to_join_accepted

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifyRequestToJoinAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-request-to-join-accepted)

This function registers to receive a notification when a request to join this local user sent is accepted. This is a convenience notification carrying just the accepted outcome; [eos_custominvites_add_notify_request_to_join_response_received](custom_invites#eos_custominvites_add_notify_request_to_join_response_received) reports both outcomes through a single event with a response code instead.

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_request_to_join_accepted(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a sent request to join is accepted.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesRequestToJoinAcceptedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinacceptedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_request_to_join_accepted

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifyRequestToJoinAccepted](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-request-to-join-accepted)

This function unregisters from receiving notifications when a sent request to join is accepted.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_request_to_join_accepted(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_request_to_join_accepted](custom_invites#eos_custominvites_add_notify_request_to_join_accepted).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_add_notify_request_to_join_rejected

**Epic Online Services Function:** [EOS_CustomInvites_AddNotifyRequestToJoinRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-add-notify-request-to-join-rejected)

This function registers to receive a notification when a request to join this local user sent is rejected. This is a convenience notification carrying just the rejected outcome; [eos_custominvites_add_notify_request_to_join_response_received](custom_invites#eos_custominvites_add_notify_request_to_join_response_received) reports both outcomes through a single event with a response code instead.

> [!NOTE]
>
>  Only one callback can be registered at a time for this notification. Calling this function again replaces the previously registered callback rather than adding a second one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_custominvites_add_notify_request_to_join_rejected(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A callback function to be triggered when this event happens.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A valid notification ID if successfully subscribed, or `0` otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This event triggers when a sent request to join is rejected.

|Key|Type|Description|
|----|----|----|
|result|[EpicCustomInvitesRequestToJoinRejectedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinrejectedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_custominvites_remove_notify_request_to_join_rejected

**Epic Online Services Function:** [EOS_CustomInvites_RemoveNotifyRequestToJoinRejected](https://dev.epicgames.com/docs/api-ref/functions/eos-custominvites-remove-notify-request-to-join-rejected)

This function unregisters from receiving notifications when a sent request to join is rejected.

<br>

**Syntax:**

> ```gml
> eos_custominvites_remove_notify_request_to_join_rejected(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The notification ID returned by [eos_custominvites_add_notify_request_to_join_rejected](custom_invites#eos_custominvites_add_notify_request_to_join_rejected).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicRequestToJoinResponse

**Epic Online Services Enum:** [EOS_ERequestToJoinResponse](https://dev.epicgames.com/docs/api-ref/enums/eos-e-request-to-join-response)

The outcome of a request to join, reported through [eos_custominvites_add_notify_request_to_join_response_received](custom_invites#eos_custominvites_add_notify_request_to_join_response_received).

These constants are referenced by the following structs:

* [EpicCustomInvitesRequestToJoinResponseReceivedCallbackInfo](custom_invites#epiccustominvitesrequesttojoinresponsereceivedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`Accepted`|The request was accepted.|
|`Rejected`|The request was rejected.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesSendCustomInviteCallbackInfo

Result data for [eos_custominvites_send_custom_invite](custom_invites#eos_custominvites_send_custom_invite).

This struct is referenced by the following functions:

* [eos_custominvites_send_custom_invite](custom_invites#eos_custominvites_send_custom_invite)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the send operation. `EpicResult.Success` indicates the invite was sent to all target users.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who sent the invite.|
|target_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User IDs the invite was sent to.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesCustomInviteReceivedCallbackInfo

Notification data for [eos_custominvites_add_notify_custom_invite_received](custom_invites#eos_custominvites_add_notify_custom_invite_received).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_custom_invite_received](custom_invites#eos_custominvites_add_notify_custom_invite_received)

<br>

|Member|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user this invite was sent to.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who sent the invite.|
|custom_invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The id of this invite, used with [eos_custominvites_finalize_invite](custom_invites#eos_custominvites_finalize_invite).|
|payload|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The application-defined payload set by the sender via [eos_custominvites_set_custom_invite](custom_invites#eos_custominvites_set_custom_invite).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesCustomInviteAcceptedCallbackInfo

Notification data for [eos_custominvites_add_notify_custom_invite_accepted](custom_invites#eos_custominvites_add_notify_custom_invite_accepted).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_custom_invite_accepted](custom_invites#eos_custominvites_add_notify_custom_invite_accepted)

<br>

|Member|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who accepted the invite.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who sent the invite.|
|custom_invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The id of the accepted invite.|
|payload|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite's payload.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesCustomInviteRejectedCallbackInfo

Notification data for [eos_custominvites_add_notify_custom_invite_rejected](custom_invites#eos_custominvites_add_notify_custom_invite_rejected).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_custom_invite_rejected](custom_invites#eos_custominvites_add_notify_custom_invite_rejected)

<br>

|Member|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who rejected the invite.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who sent the invite.|
|custom_invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The id of the rejected invite.|
|payload|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The invite's payload.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesSendRequestToJoinCallbackInfo

Result data for [eos_custominvites_send_request_to_join](custom_invites#eos_custominvites_send_request_to_join).

This struct is referenced by the following functions:

* [eos_custominvites_send_request_to_join](custom_invites#eos_custominvites_send_request_to_join)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the send operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who sent the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who was asked.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesRequestToJoinResponseReceivedCallbackInfo

Notification data for [eos_custominvites_add_notify_request_to_join_response_received](custom_invites#eos_custominvites_add_notify_request_to_join_response_received).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_request_to_join_response_received](custom_invites#eos_custominvites_add_notify_request_to_join_response_received)

<br>

|Member|Type|Description|
|----|----|----|
|from_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who responded (the one who was asked).|
|to_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who sent the original request (the one who asked).|
|response|[EpicRequestToJoinResponse](custom_invites#epicrequesttojoinresponse)|Whether the request was accepted or rejected.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesRequestToJoinReceivedCallbackInfo

Notification data for [eos_custominvites_add_notify_request_to_join_received](custom_invites#eos_custominvites_add_notify_request_to_join_received).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_request_to_join_received](custom_invites#eos_custominvites_add_notify_request_to_join_received)

<br>

|Member|Type|Description|
|----|----|----|
|from_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who sent the request.|
|to_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who received the request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesAcceptRequestToJoinCallbackInfo

Result data for [eos_custominvites_accept_request_to_join](custom_invites#eos_custominvites_accept_request_to_join).

This struct is referenced by the following functions:

* [eos_custominvites_accept_request_to_join](custom_invites#eos_custominvites_accept_request_to_join)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the accept operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who accepted the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose request was accepted.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesRejectRequestToJoinCallbackInfo

Result data for [eos_custominvites_reject_request_to_join](custom_invites#eos_custominvites_reject_request_to_join).

This struct is referenced by the following functions:

* [eos_custominvites_reject_request_to_join](custom_invites#eos_custominvites_reject_request_to_join)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the reject operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who rejected the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose request was rejected.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesSendCustomNativeInviteRequestedCallbackInfo

Notification data for [eos_custominvites_add_notify_send_custom_native_invite_requested](custom_invites#eos_custominvites_add_notify_send_custom_native_invite_requested).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_send_custom_native_invite_requested](custom_invites#eos_custominvites_add_notify_send_custom_native_invite_requested)

<br>

|Member|Type|Description|
|----|----|----|
|ui_event_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Pass this to [eos_ui_acknowledge_event_id](user_interface#eos_ui_acknowledge_event_id) once you've handled this event.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who triggered the native invite UI.|
|target_native_account_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The platform-native account type of the target (e.g. the console/store's own platform identifier scheme).|
|target_user_native_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The platform-native account id of the target user.|
|invite_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An id for this native invite request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesRequestToJoinAcceptedCallbackInfo

Notification data for [eos_custominvites_add_notify_request_to_join_accepted](custom_invites#eos_custominvites_add_notify_request_to_join_accepted).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_request_to_join_accepted](custom_invites#eos_custominvites_add_notify_request_to_join_accepted)

<br>

|Member|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who accepted the request.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who sent the request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCustomInvitesRequestToJoinRejectedCallbackInfo

Notification data for [eos_custominvites_add_notify_request_to_join_rejected](custom_invites#eos_custominvites_add_notify_request_to_join_rejected).

This struct is referenced by the following functions:

* [eos_custominvites_add_notify_request_to_join_rejected](custom_invites#eos_custominvites_add_notify_request_to_join_rejected)

<br>

|Member|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who rejected the request.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who sent the request.|

<br>


---
