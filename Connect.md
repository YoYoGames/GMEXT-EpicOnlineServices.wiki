<a id="top"></a>

# **Connect**

**Epic Online Services Interface:** [Connect Interface](https://dev.epicgames.com/docs/game-services/eos-connect-interface)

The [Connect Interface](https://dev.epicgames.com/docs/game-services/eos-connect-interface) links
external accounts (Steam, PSN, Xbox Live, a local device ID, ...) to an Epic Online Services Product
User ID, independently of the Epic Account Service. Most cross-platform games authenticate through
this module rather than [Auth](auth) directly.

> [!NOTE]
>
>  See [Logging In](logging_in) for a full walkthrough of the login flow, including how to handle the continuance-token case.

## Functions

Provided functions:

* [eos_connect_login](connect#eos_connect_login)
* [eos_connect_create_user](connect#eos_connect_create_user)
* [eos_connect_link_account](connect#eos_connect_link_account)
* [eos_connect_unlink_account](connect#eos_connect_unlink_account)
* [eos_connect_create_device_id](connect#eos_connect_create_device_id)
* [eos_connect_delete_device_id](connect#eos_connect_delete_device_id)
* [eos_connect_transfer_device_id_account](connect#eos_connect_transfer_device_id_account)
* [eos_connect_logout](connect#eos_connect_logout)
* [eos_connect_get_logged_in_users_count](connect#eos_connect_get_logged_in_users_count)
* [eos_connect_get_logged_in_user_by_index](connect#eos_connect_get_logged_in_user_by_index)
* [eos_connect_get_login_status](connect#eos_connect_get_login_status)
* [eos_connect_copy_id_token](connect#eos_connect_copy_id_token)
* [eos_connect_copy_product_user_info](connect#eos_connect_copy_product_user_info)
* [eos_connect_get_product_user_external_account_count](connect#eos_connect_get_product_user_external_account_count)
* [eos_connect_copy_product_user_external_account_by_index](connect#eos_connect_copy_product_user_external_account_by_index)
* [eos_connect_copy_product_user_external_account_by_account_type](connect#eos_connect_copy_product_user_external_account_by_account_type)
* [eos_connect_copy_product_user_external_account_by_account_id](connect#eos_connect_copy_product_user_external_account_by_account_id)
* [eos_connect_get_product_user_id_mapping](connect#eos_connect_get_product_user_id_mapping)
* [eos_connect_get_external_account_mapping](connect#eos_connect_get_external_account_mapping)
* [eos_connect_verify_id_token](connect#eos_connect_verify_id_token)
* [eos_connect_query_external_account_mappings](connect#eos_connect_query_external_account_mappings)
* [eos_connect_query_product_user_id_mappings](connect#eos_connect_query_product_user_id_mappings)
* [eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration)
* [eos_connect_remove_notify_auth_expiration](connect#eos_connect_remove_notify_auth_expiration)
* [eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed)
* [eos_connect_remove_notify_login_status_changed](connect#eos_connect_remove_notify_login_status_changed)

## Structs

Structs used by this module:

* [EpicConnectLoginCallbackInfo](connect#epicconnectlogincallbackinfo)
* [EpicConnectCreateUserCallbackInfo](connect#epicconnectcreateusercallbackinfo)
* [EpicConnectLinkAccountCallbackInfo](connect#epicconnectlinkaccountcallbackinfo)
* [EpicConnectUnlinkAccountCallbackInfo](connect#epicconnectunlinkaccountcallbackinfo)
* [EpicConnectCreateDeviceIdCallbackInfo](connect#epicconnectcreatedeviceidcallbackinfo)
* [EpicConnectDeleteDeviceIdCallbackInfo](connect#epicconnectdeletedeviceidcallbackinfo)
* [EpicConnectTransferDeviceIdAccountCallbackInfo](connect#epicconnecttransferdeviceidaccountcallbackinfo)
* [EpicConnectLogoutCallbackInfo](connect#epicconnectlogoutcallbackinfo)
* [EpicConnectIdToken](connect#epicconnectidtoken)
* [EpicConnectExternalAccountInfo](connect#epicconnectexternalaccountinfo)
* [EpicConnectVerifyIdTokenCallbackInfo](connect#epicconnectverifyidtokencallbackinfo)
* [EpicConnectQueryExternalAccountMappingsCallbackInfo](connect#epicconnectqueryexternalaccountmappingscallbackinfo)
* [EpicConnectQueryProductUserIdMappingsCallbackInfo](connect#epicconnectqueryproductuseridmappingscallbackinfo)
* [EpicConnectAuthExpirationCallbackInfo](connect#epicconnectauthexpirationcallbackinfo)
* [EpicConnectLoginStatusChangedCallbackInfo](connect#epicconnectloginstatuschangedcallbackinfo)

## Constants

Constants used by this module:

* [EpicExternalAccountType](connect#epicexternalaccounttype)
* [EpicExternalCredentialType](connect#epicexternalcredentialtype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_login

**Epic Online Services Function:** [EOS_Connect_Login](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-login)

Logs a local user into the Connect interface using an external account credential (Steam, PSN, a
device ID, ...) rather than an Epic account. This is the entry point for cross-platform players who
don't sign in with an Epic account directly. On success the callback's `local_user_id` is the Product
User ID you pass to every other module in this extension.

If the external account isn't yet linked to any Epic Product User ID, the callback fires with
`result_code` set to `EpicResult.InvalidUser` and `has_continuance_token` set to `true`. Pass
`continuance_token_id` to either [eos_connect_create_user](connect#eos_connect_create_user) (create a brand-new
headless/device account) or [eos_connect_link_account](connect#eos_connect_link_account) (link to an existing Epic account) to
complete the flow.

> [!NOTE]
>
>  The continuance token is single-use - it's consumed the moment [eos_connect_create_user](connect#eos_connect_create_user)/[eos_connect_link_account](connect#eos_connect_link_account) completes (whether that call succeeds or fails). Call [eos_connect_login](connect#eos_connect_login) again to get a fresh one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_login(token, external_credential_type, display_name, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external credential token (e.g. a Steam session ticket, or an arbitrary device identifier for `DeviceIdAccessToken`).|
|external_credential_type|[EpicExternalCredentialType](connect#epicexternalcredentialtype)|The type of the external credential in `token`. See [EpicExternalCredentialType](connect#epicexternalcredentialtype).|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name to associate with the user. Only used the first time a Product User ID is created for this external account; ignored on subsequent logins. Pass `""` if you don't need to set one.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the login result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectLoginCallbackInfo](connect#epicconnectlogincallbackinfo)||

<br>

**Example:**

```gml
eos_connect_login(_steam_session_ticket, EpicExternalCredentialType.SteamSessionTicket, "", function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        global.product_user_id = _result.local_user_id;
    }
    else if (_result.result_code == EpicResult.InvalidUser && _result.has_continuance_token)
    {
        eos_connect_create_user(_result.continuance_token_id, callback_create_user);
    }
});
```
The above code logs a user in with a Steam session ticket, and creates a brand-new account for them if none exists yet.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_create_user

**Epic Online Services Function:** [EOS_Connect_CreateUser](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-create-user)

Creates a brand-new Product User ID for the external account represented by a continuance token from a
failed [eos_connect_login](connect#eos_connect_login) call.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_create_user(continuance_token_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|continuance_token_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The `continuance_token_id` from an [eos_connect_login](connect#eos_connect_login) callback whose `result_code` was `EpicResult.InvalidUser`.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the creation result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectCreateUserCallbackInfo](connect#epicconnectcreateusercallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_link_account

**Epic Online Services Function:** [EOS_Connect_LinkAccount](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-link-account)

Links the external account represented by a continuance token from a failed [eos_connect_login](connect#eos_connect_login)
call to an existing, already-logged-in local user (obtained via a *different* external credential, or via
[eos_auth_login](auth#eos_auth_login)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_link_account(continuance_token_id, local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|continuance_token_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The `continuance_token_id` from an [eos_connect_login](connect#eos_connect_login) callback whose `result_code` was `EpicResult.InvalidUser`.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to link the external account to.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the link result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectLinkAccountCallbackInfo](connect#epicconnectlinkaccountcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_unlink_account

**Epic Online Services Function:** [EOS_Connect_UnlinkAccount](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-unlink-account)

Unlinks a previously-linked Epic account from the local device/headless Product User ID (the reverse of
a Device ID login that was later linked to a full Epic account).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_unlink_account(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to unlink.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the unlink result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectUnlinkAccountCallbackInfo](connect#epicconnectunlinkaccountcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_create_device_id

**Epic Online Services Function:** [EOS_Connect_CreateDeviceId](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-create-device-id)

Creates a new local Device ID for this device, letting a player start playing without linking any
external account. Combine with [EpicExternalCredentialType](connect#epicexternalcredentialtype)'s `DeviceIdAccessToken` and
[eos_connect_login](connect#eos_connect_login) to log in with it afterwards.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_create_device_id(device_model, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|device_model|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A short human-readable identifier for the local device (e.g. `"Windows"`, `"iPhone14,2"`). Not validated by the SDK; used for your own diagnostics.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the creation result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectCreateDeviceIdCallbackInfo](connect#epicconnectcreatedeviceidcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_delete_device_id

**Epic Online Services Function:** [EOS_Connect_DeleteDeviceId](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-delete-device-id)

Deletes the Device ID previously created on this device with [eos_connect_create_device_id](connect#eos_connect_create_device_id).
Any Product User ID that was only reachable through this Device ID becomes permanently unreachable once
deleted (unless it was also linked to another external account).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_delete_device_id(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the deletion result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectDeleteDeviceIdCallbackInfo](connect#epicconnectdeletedeviceidcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_transfer_device_id_account

**Epic Online Services Function:** [EOS_Connect_TransferDeviceIdAccount](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-transfer-device-id-account)

Transfers the Device-ID-based Product User ID of the local device to another, already-logged-in local
user on the same device. Useful for local multiplayer / shared-device scenarios where a Device ID
account was created before a second local player signed in properly.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_transfer_device_id_account(primary_local_user_id, local_device_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|primary_local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to transfer the Device ID association to.|
|local_device_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Device-ID-based Product User ID currently associated with this device.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the transfer result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectTransferDeviceIdAccountCallbackInfo](connect#epicconnecttransferdeviceidaccountcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_logout

**Epic Online Services Function:** [EOS_Connect_Logout](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-logout)

Logs out a local user previously logged in via [eos_connect_login](connect#eos_connect_login).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_logout(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to log out.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the logout result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectLogoutCallbackInfo](connect#epicconnectlogoutcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_get_logged_in_users_count

**Epic Online Services Function:** [EOS_Connect_GetLoggedInUsersCount](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-get-logged-in-users-count)

Returns the number of locally logged-in users tracked by the Connect interface.

<br>

**Syntax:**

> ```gml
> eos_connect_get_logged_in_users_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_get_logged_in_user_by_index

**Epic Online Services Function:** [EOS_Connect_GetLoggedInUserByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-get-logged-in-user-by-index)

Returns the Product User ID of the locally logged-in user at the given index.

<br>

**Syntax:**

> ```gml
> eos_connect_get_logged_in_user_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index between 0 and [eos_connect_get_logged_in_users_count](connect#eos_connect_get_logged_in_users_count) - 1.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The Product User ID, or an empty string if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_get_login_status

**Epic Online Services Function:** [EOS_Connect_GetLoginStatus](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-get-login-status)

Returns the Connect login status of the given Product User ID.

<br>

**Syntax:**

> ```gml
> eos_connect_get_login_status(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to query.|

<br>

**Returns:**

> [EpicLoginStatus](auth#epicloginstatus)

See [EpicLoginStatus](auth#epicloginstatus).

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_copy_id_token

**Epic Online Services Function:** [EOS_Connect_CopyIdToken](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-copy-id-token)

Fetches the locally-cached Connect ID token for a logged-in Product User ID. This token is what you
pass to your own game backend to have it verify the player's identity server-side (via a matching call
to [eos_connect_verify_id_token](connect#eos_connect_verify_id_token), or Epic's server-side SDK).

<br>

**Syntax:**

> ```gml
> eos_connect_copy_id_token(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to get the ID token of.|

<br>

**Returns:**

> [EpicConnectIdToken](connect#epicconnectidtoken)

`undefined` if `local_user_id` isn't logged in or the token isn't available.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_copy_product_user_info

**Epic Online Services Function:** [EOS_Connect_CopyProductUserInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-copy-product-user-info)

Fetches the locally-cached primary external account info for a Product User ID.

> [!NOTE]
>
>  This only returns data that has already been cached locally by a prior login or query. It does not make a network request.

<br>

**Syntax:**

> ```gml
> eos_connect_copy_product_user_info(target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to get the external account info of.|

<br>

**Returns:**

> [EpicConnectExternalAccountInfo](connect#epicconnectexternalaccountinfo)

`undefined` if no cached info is available for `target_user_id`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_get_product_user_external_account_count

**Epic Online Services Function:** [EOS_Connect_GetProductUserExternalAccountCount](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-get-product-user-external-account-count)

Returns the number of locally-cached external accounts linked to a Product User ID.

<br>

**Syntax:**

> ```gml
> eos_connect_get_product_user_external_account_count(target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to query.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_copy_product_user_external_account_by_index

**Epic Online Services Function:** [EOS_Connect_CopyProductUserExternalAccountByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-copy-product-user-external-account-by-index)

Fetches a locally-cached linked external account by index.

<br>

**Syntax:**

> ```gml
> eos_connect_copy_product_user_external_account_by_index(target_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to query.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index between 0 and [eos_connect_get_product_user_external_account_count](connect#eos_connect_get_product_user_external_account_count) - 1.|

<br>

**Returns:**

> [EpicConnectExternalAccountInfo](connect#epicconnectexternalaccountinfo)

`undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_copy_product_user_external_account_by_account_type

**Epic Online Services Function:** [EOS_Connect_CopyProductUserExternalAccountByAccountType](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-copy-product-user-external-account-by-account-type)

Fetches a locally-cached linked external account of a specific type.

<br>

**Syntax:**

> ```gml
> eos_connect_copy_product_user_external_account_by_account_type(target_user_id, account_id_type)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to query.|
|account_id_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|The external account type to look for. See [EpicExternalAccountType](connect#epicexternalaccounttype).|

<br>

**Returns:**

> [EpicConnectExternalAccountInfo](connect#epicconnectexternalaccountinfo)

`undefined` if no linked account of that type is cached.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_copy_product_user_external_account_by_account_id

**Epic Online Services Function:** [EOS_Connect_CopyProductUserExternalAccountByAccountId](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-copy-product-user-external-account-by-account-id)

Fetches a locally-cached linked external account by its raw account ID string.

<br>

**Syntax:**

> ```gml
> eos_connect_copy_product_user_external_account_by_account_id(target_user_id, account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to query.|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The raw external account ID to look for.|

<br>

**Returns:**

> [EpicConnectExternalAccountInfo](connect#epicconnectexternalaccountinfo)

`undefined` if no matching linked account is cached.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_get_product_user_id_mapping

**Epic Online Services Function:** [EOS_Connect_GetProductUserIdMapping](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-get-product-user-id-mapping)

Reads the locally-cached external account ID that a target Product User ID maps to, for a given
external account type. The mapping must already be cached by an earlier
[eos_connect_query_external_account_mappings](connect#eos_connect_query_external_account_mappings) call.

<br>

**Syntax:**

> ```gml
> eos_connect_get_product_user_id_mapping(local_user_id, account_id_type, target_product_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID performing the lookup.|
|account_id_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|The external account type to resolve to. See [EpicExternalAccountType](connect#epicexternalaccounttype).|
|target_product_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID to resolve.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The external account ID, or an empty string if there's no cached mapping.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_get_external_account_mapping

**Epic Online Services Function:** [EOS_Connect_GetExternalAccountMapping](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-get-external-account-mapping)

Reads the locally-cached Product User ID that a target external account ID maps to. The mapping must
already be cached by an earlier [eos_connect_query_product_user_id_mappings](connect#eos_connect_query_product_user_id_mappings) call.

<br>

**Syntax:**

> ```gml
> eos_connect_get_external_account_mapping(local_user_id, account_id_type, target_external_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID performing the lookup.|
|account_id_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|The external account type of `target_external_user_id`. See [EpicExternalAccountType](connect#epicexternalaccounttype).|
|target_external_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external account ID to resolve.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The Product User ID, or an empty string if there's no cached mapping or the external account isn't linked to any Product User ID.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_verify_id_token

**Epic Online Services Function:** [EOS_Connect_VerifyIdToken](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-verify-id-token)

Verifies a Connect ID token (from [eos_connect_copy_id_token](connect#eos_connect_copy_id_token)). Intended for a dedicated
game server verifying a connecting client's identity.

> [!NOTE]
>
>  `account_id_type`/`account_id`/`platform`/`device_type` on the result are only meaningful when `is_account_info_present` is `true` - this is `false` for tokens belonging to a Device-ID-only (headless) account.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_verify_id_token(json_web_token, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|json_web_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID token JSON Web Token string to verify.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the verification result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectVerifyIdTokenCallbackInfo](connect#epicconnectverifyidtokencallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_query_external_account_mappings

**Epic Online Services Function:** [EOS_Connect_QueryExternalAccountMappings](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-query-external-account-mappings)

Queries the backend to resolve a batch of external account IDs (of a single account type) to their
Product User IDs, caching the results locally for later lookup via
[eos_connect_get_product_user_id_mapping](connect#eos_connect_get_product_user_id_mapping).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_query_external_account_mappings(local_user_id, account_id_type, target_external_user_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID performing the query.|
|account_id_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|The external account type all IDs in `target_external_user_ids` belong to. See [EpicExternalAccountType](connect#epicexternalaccounttype).|
|target_external_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external account IDs to resolve.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectQueryExternalAccountMappingsCallbackInfo](connect#epicconnectqueryexternalaccountmappingscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_query_product_user_id_mappings

**Epic Online Services Function:** [EOS_Connect_QueryProductUserIdMappings](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-query-product-user-id-mappings)

Queries the backend to resolve a batch of Product User IDs to their external account IDs (across every
linked external account type), caching the results locally for later lookup via
[eos_connect_get_external_account_mapping](connect#eos_connect_get_external_account_mapping).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_query_product_user_id_mappings(local_user_id, target_product_user_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID performing the query.|
|target_product_user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User IDs to resolve.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectQueryProductUserIdMappingsCallbackInfo](connect#epicconnectqueryproductuseridmappingscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_add_notify_auth_expiration

**Epic Online Services Function:** [EOS_Connect_AddNotifyAuthExpiration](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-add-notify-auth-expiration)

Registers to be notified when a local user's Connect authentication is about to expire, so you can
refresh their external credential and call [eos_connect_login](connect#eos_connect_login) again before they're logged
out. Call [eos_connect_remove_notify_auth_expiration](connect#eos_connect_remove_notify_auth_expiration) with the returned ID when you no longer
need the notification.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_add_notify_auth_expiration(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a local user's Connect authentication is about to expire.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once per local user shortly before their Connect authentication expires.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectAuthExpirationCallbackInfo](connect#epicconnectauthexpirationcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_remove_notify_auth_expiration

**Epic Online Services Function:** [EOS_Connect_RemoveNotifyAuthExpiration](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-remove-notify-auth-expiration)

Unregisters a notification handler previously registered with [eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration).

<br>

**Syntax:**

> ```gml
> eos_connect_remove_notify_auth_expiration(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID returned by [eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_add_notify_login_status_changed

**Epic Online Services Function:** [EOS_Connect_AddNotifyLoginStatusChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-add-notify-login-status-changed)

Registers to be notified whenever a local user's Connect login status changes. Call
[eos_connect_remove_notify_login_status_changed](connect#eos_connect_remove_notify_login_status_changed) with the returned ID when you no longer need
the notification.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_add_notify_login_status_changed(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a local user's Connect login status changes.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification ID, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires whenever a local user's login status changes.

|Key|Type|Description|
|----|----|----|
|result|[EpicConnectLoginStatusChangedCallbackInfo](connect#epicconnectloginstatuschangedcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_remove_notify_login_status_changed

**Epic Online Services Function:** [EOS_Connect_RemoveNotifyLoginStatusChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-connect-remove-notify-login-status-changed)

Unregisters a notification handler previously registered with [eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed).

<br>

**Syntax:**

> ```gml
> eos_connect_remove_notify_login_status_changed(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID returned by [eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed).|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicExternalAccountType

**Epic Online Services Enum:** [EOS_EExternalAccountType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-external-account-type)

The external platform an external account ID belongs to.

These constants are referenced by the following functions:

* [eos_connect_copy_product_user_external_account_by_account_type](connect#eos_connect_copy_product_user_external_account_by_account_type)
* [eos_connect_get_product_user_id_mapping](connect#eos_connect_get_product_user_id_mapping)
* [eos_connect_get_external_account_mapping](connect#eos_connect_get_external_account_mapping)
* [eos_connect_query_external_account_mappings](connect#eos_connect_query_external_account_mappings)
* [eos_user_info_copy_external_user_info_by_account_type](user_info#eos_user_info_copy_external_user_info_by_account_type)

These constants are referenced by the following structs:

* [EpicAuthVerifyIdTokenCallbackInfo](auth#epicauthverifyidtokencallbackinfo)
* [EpicConnectExternalAccountInfo](connect#epicconnectexternalaccountinfo)
* [EpicConnectVerifyIdTokenCallbackInfo](connect#epicconnectverifyidtokencallbackinfo)
* [EpicUserInfoExternalUserInfo](user_info#epicuserinfoexternaluserinfo)

<br>

|Member|Description|
|----|----|
|`Epic`||
|`Steam`||
|`Psn`||
|`Xbl`||
|`Discord`||
|`Gog`||
|`Nintendo`||
|`Uplay`||
|`OpenId`||
|`Apple`||
|`Google`||
|`Oculus`||
|`ItchIo`||
|`Amazon`||
|`Viveport`||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicExternalCredentialType

**Epic Online Services Enum:** [EOS_EExternalCredentialType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-external-credential-type)

The type of external credential passed to [eos_connect_login](connect#eos_connect_login) (and to
[eos_auth_login](auth#eos_auth_login) for external-account Epic Account Service logins).

These constants are referenced by the following functions:

* [eos_auth_login](auth#eos_auth_login)
* [eos_connect_login](connect#eos_connect_login)

<br>

|Member|Description|
|----|----|
|`Epic`|Epic Account Services token. Using an ID token ([eos_auth_copy_id_token](auth#eos_auth_copy_id_token)) is<br>preferred; an auth token ([eos_auth_copy_user_auth_token](auth#eos_auth_copy_user_auth_token)) is supported for backwards<br>compatibility.|
|`SteamAppTicket`|Steam Encrypted App Ticket, generated with Steamworks SDK's<br>`RequestEncryptedAppTicket`.|
|`PsnIdToken`|PlayStation Network ID Token, retrieved from the PlayStation SDK.|
|`XblXstsToken`|Xbox Live XSTS Token, retrieved from the GDK/XDK.|
|`DiscordAccessToken`|Discord Access Token, retrieved with Discord SDK's `GetOAuth2Token`.|
|`GogSessionTicket`|GOG Galaxy Encrypted App Ticket, generated with GOG Galaxy SDK's<br>`RequestEncryptedAppTicket`.|
|`NintendoIdToken`|Nintendo Account ID Token, acquired through web-flow authentication with the<br>user's email/sign-in ID and password (the common cross-device Nintendo account).|
|`NintendoNsaIdToken`|Nintendo Service Account ID (NSA ID) Token, identifying the local Nintendo<br>Switch device without explicit user credentials. Not exposed to the user; link a Nintendo Account or<br>other external account to preserve progression across devices/platforms.|
|`UplayAccessToken`|Uplay Access Token.|
|`OpenIdAccessToken`|Generic OpenID Provider Access Token.|
|`DeviceIdAccessToken`|Local Device ID token from [eos_connect_create_device_id](connect#eos_connect_create_device_id),<br>identifying the current OS user profile on this device rather than any real external account - lets a<br>player start playing without logging into anything, with the option to link a real account later onto<br>the same Product User ID.|
|`AppleIdToken`|Apple ID Token.|
|`GoogleIdToken`|Google ID Token.|
|`OculusUseridNonce`|Oculus User ID + Nonce (from `ovr_User_GetUserProof`), passed as a<br>`"{UserID}{Nonce}"` formatted string. Requires the User ID feature enabled for your app in the Oculus<br>Developer Dashboard.|
|`ItchIoJwt`|itch.io JWT Access Token, obtained via the itch.io app manifest's<br>`ITCHIO_API_KEY` environment variable. Valid for 7 days; the game needs restarting after expiry to<br>refresh the EOS Connect session.|
|`ItchIoKey`|itch.io Key Access Token, retrieved through itch.io's OAuth 2.0 flow.|
|`EpicIdToken`|Epic Games ID Token, acquired with [eos_auth_copy_id_token](auth#eos_auth_copy_id_token).|
|`AmazonAccessToken`|Amazon Access Token.|
|`SteamSessionTicket`|Steam Auth Session Ticket, generated with Steamworks SDK's<br>`ISteamUser::GetAuthTicketForWebApi`.|
|`ViveportUserToken`|VIVEPORT User Session Token.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectLoginCallbackInfo

Result of [eos_connect_login](connect#eos_connect_login).

This struct is referenced by the following functions:

* [eos_connect_login](connect#eos_connect_login)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Empty unless `result_code` is `EpicResult.Success`.|
|has_continuance_token|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if `result_code` is `EpicResult.InvalidUser` and this login can be continued via [eos_connect_create_user](connect#eos_connect_create_user)/[eos_connect_link_account](connect#eos_connect_link_account).|
|continuance_token_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Only meaningful when `has_continuance_token` is `true`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectCreateUserCallbackInfo

Result of [eos_connect_create_user](connect#eos_connect_create_user).

This struct is referenced by the following functions:

* [eos_connect_create_user](connect#eos_connect_create_user)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The newly created Product User ID. Empty on failure.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectLinkAccountCallbackInfo

Result of [eos_connect_link_account](connect#eos_connect_link_account).

This struct is referenced by the following functions:

* [eos_connect_link_account](connect#eos_connect_link_account)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectUnlinkAccountCallbackInfo

Result of [eos_connect_unlink_account](connect#eos_connect_unlink_account).

This struct is referenced by the following functions:

* [eos_connect_unlink_account](connect#eos_connect_unlink_account)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectCreateDeviceIdCallbackInfo

Result of [eos_connect_create_device_id](connect#eos_connect_create_device_id).

This struct is referenced by the following functions:

* [eos_connect_create_device_id](connect#eos_connect_create_device_id)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|device_model|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Echoes the `device_model` you passed in.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectDeleteDeviceIdCallbackInfo

Result of [eos_connect_delete_device_id](connect#eos_connect_delete_device_id).

This struct is referenced by the following functions:

* [eos_connect_delete_device_id](connect#eos_connect_delete_device_id)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectTransferDeviceIdAccountCallbackInfo

Result of [eos_connect_transfer_device_id_account](connect#eos_connect_transfer_device_id_account).

This struct is referenced by the following functions:

* [eos_connect_transfer_device_id_account](connect#eos_connect_transfer_device_id_account)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectLogoutCallbackInfo

Result of [eos_connect_logout](connect#eos_connect_logout).

This struct is referenced by the following functions:

* [eos_connect_logout](connect#eos_connect_logout)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectIdToken

A Connect ID token, as returned by [eos_connect_copy_id_token](connect#eos_connect_copy_id_token).

This struct is referenced by the following functions:

* [eos_connect_copy_id_token](connect#eos_connect_copy_id_token)

<br>

|Member|Type|Description|
|----|----|----|
|product_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|json_web_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The signed JSON Web Token string. Pass this to your backend, or to [eos_connect_verify_id_token](connect#eos_connect_verify_id_token).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectExternalAccountInfo

Info about one external account linked to a Product User ID.

This struct is referenced by the following functions:

* [eos_connect_copy_product_user_info](connect#eos_connect_copy_product_user_info)
* [eos_connect_copy_product_user_external_account_by_index](connect#eos_connect_copy_product_user_external_account_by_index)
* [eos_connect_copy_product_user_external_account_by_account_type](connect#eos_connect_copy_product_user_external_account_by_account_type)
* [eos_connect_copy_product_user_external_account_by_account_id](connect#eos_connect_copy_product_user_external_account_by_account_id)

<br>

|Member|Type|Description|
|----|----|----|
|product_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name on the external platform. May be empty if the platform didn't provide one.|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The raw external account ID.|
|account_id_type|[EpicExternalAccountType](connect#epicexternalaccounttype)||
|last_login_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp of the last time this external account was used to log in, or `-1` if unknown.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectVerifyIdTokenCallbackInfo

Result of [eos_connect_verify_id_token](connect#eos_connect_verify_id_token).

This struct is referenced by the following functions:

* [eos_connect_verify_id_token](connect#eos_connect_verify_id_token)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|product_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|is_account_info_present|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|When `false`, this token belongs to a Device-ID-only account and `account_id_type`/`account_id`/`platform`/`device_type` below are empty - do not treat them as real values in that case.|
|account_id_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|Only valid when `is_account_info_present` is `true`.|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only valid when `is_account_info_present` is `true`.|
|platform|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only valid when `is_account_info_present` is `true`.|
|device_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only valid when `is_account_info_present` is `true`.|
|client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The client ID that requested this token.|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|sandbox_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|deployment_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectQueryExternalAccountMappingsCallbackInfo

Result of [eos_connect_query_external_account_mappings](connect#eos_connect_query_external_account_mappings).

This struct is referenced by the following functions:

* [eos_connect_query_external_account_mappings](connect#eos_connect_query_external_account_mappings)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectQueryProductUserIdMappingsCallbackInfo

Result of [eos_connect_query_product_user_id_mappings](connect#eos_connect_query_product_user_id_mappings).

This struct is referenced by the following functions:

* [eos_connect_query_product_user_id_mappings](connect#eos_connect_query_product_user_id_mappings)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)||
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectAuthExpirationCallbackInfo

Payload of the [eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration) notification.

This struct is referenced by the following functions:

* [eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose authentication is about to expire.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicConnectLoginStatusChangedCallbackInfo

Payload of the [eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed) notification.

This struct is referenced by the following functions:

* [eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|previous_status|[EpicLoginStatus](auth#epicloginstatus)||
|current_status|[EpicLoginStatus](auth#epicloginstatus)||

<br>


---
