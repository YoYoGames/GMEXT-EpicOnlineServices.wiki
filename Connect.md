<a id="top"></a>

# **Connect**

**Epic Online Services Interface:** [Connect Interface](https://dev.epicgames.com/docs/game-services/eos-connect-interface)

The [Connect Interface](https://dev.epicgames.com/docs/game-services/eos-connect-interface) enables an external identity provider to integrate with and use the **Epic Online Services** (EOS) ecosystem.

## Functions

These functions are provided for handling connectivity:

* [eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration)
* [eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed)
* [eos_connect_copy_id_token](connect#eos_connect_copy_id_token)
* [eos_connect_copy_product_user_info](connect#eos_connect_copy_product_user_info)
* [eos_connect_create_user](connect#eos_connect_create_user)
* [eos_connect_get_login_status](connect#eos_connect_get_login_status)
* [eos_connect_login](connect#eos_connect_login)
* [eos_connect_remove_notify_auth_expiration](connect#eos_connect_remove_notify_auth_expiration)
* [eos_connect_remove_notify_login_status_changed](connect#eos_connect_remove_notify_login_status_changed)

## Structs

These are the structures used by this API:

* [ExternalAccountInfo](connect#externalaccountinfo)
* [IdToken](connect#idtoken)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_add_notify_auth_expiration

**Epic Online Services Function:** [EOS_Connect_AddNotifyAuthExpiration](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_AddNotifyAuthExpiration/index.html)

This function registers to receive upcoming authentication expiration notifications. Notification is approximately 10 minutes prior to expiration. Call [eos_connect_login](connect#eos_connect_login) again with valid third-party credentials to refresh access.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_add_notify_auth_expiration()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_connect_add_notify_auth_expiration"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_connect_add_notify_auth_expiration();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_connect_add_notify_auth_expiration")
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

# eos_connect_add_notify_login_status_changed

**Epic Online Services Function:** [EOS_Connect_AddNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_AddNotifyLoginStatusChanged/index.html)

This function registers to receive user login status updates.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_add_notify_login_status_changed()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_connect_add_notify_login_status_changed"`|
|current_status|[EOS_LOGIN_STATUS](auth#eos_login_status)|The status at the time of the notification|
|previous_status|[EOS_LOGIN_STATUS](auth#eos_login_status)|The status prior to the change|

<br>

**Example:**

```gml
identifier = eos_connect_add_notify_login_status_changed();
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_connect_add_notify_login_status_changed")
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

# eos_connect_copy_id_token

**Epic Online Services Function:** [EOS_Connect_CopyIdToken](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CopyIdToken/index.html)

This function fetches an ID token for a Product User ID.

<br>

**Syntax:**

> ```gml
> eos_connect_copy_id_token(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local Product User ID whose ID token should be copied|

<br>

 <br>

<br>

**Returns:**

> [IdToken](connect#idtoken)

<br>

**Example:**

```gml
var _struct = eos_connect_copy_id_token(user);
if(_struct.status = EOS_RESULT.SUCCESS)
{
    json_web_token = _struct.json_web_token;
}
```
The above code shows an example of how the function should be used. The JWT associated with the provided product user ID is returned inside the struct, alongside other useful information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_copy_product_user_info

**Epic Online Services Function:** [EOS_Connect_CopyProductUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CopyProductUserInfo/index.html)

This function fetches information about a Product User, using the external account that they most recently logged in with as the reference.

<br>

**Syntax:**

> ```gml
> eos_connect_copy_product_user_info(user_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product user ID to look for when copying external account info from the cache.|

<br>

 <br>

<br>

**Returns:**

> [ExternalAccountInfo](connect#externalaccountinfo)

<br>

**Example:**

```gml
var _struct = eos_connect_copy_product_user_info(user_id_target);
if(_struct.status == EOS_RESULT.SUCCESS)
{
    // access the data here
}
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_create_user

**Epic Online Services Function:** [EOS_Connect_CreateUser](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CreateUser/index.html)

This function creates an account association with the Epic Online Services as a product user given their external auth credentials.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_create_user()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_connect_create_user"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If the operation succeeded, this is the Product User ID of the local user who was created|

<br>

**Example:**

```gml
identifier = eos_connect_create_user();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_connect_create_user")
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

# eos_connect_get_login_status

**Epic Online Services Function:** [EOS_Connect_GetLoginStatus](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_GetLoginStatus/index.html)

This function fetches the login status for a Product User ID. This Product User ID is considered logged in as long as the underlying access token has not expired.

<br>

**Syntax:**

> ```gml
> eos_connect_get_login_status(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user being queried|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(eos_connect_get_login_status(user) == EOS_LOGIN_STATUS.LOGGED_IN)
    show_debug_message(user + ": is logged in");
else
    show_debug_message(user + ": not logged in");
```
The above code shows an example of how the function should be used. A login status constant is returned and checked against the provided built-in constants.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_login

**Epic Online Services Function:** [EOS_Connect_Login](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_Login/index.html)

This function logs in / authenticates given a valid set of external auth credentials.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_connect_login(type, access_token, display_name)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[EOS_EXTERNAL_CREDENTIAL_TYPE](auth#eos_external_credential_type)|Type of external login; identifies the authentication method to use.|
|access_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|External token associated with the user logging in|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's display name on the identity provider systems|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_connect_login"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If the operation succeeded, this is the Product User ID of the local user who logged in.|

<br>

**Example:**

```gml
identifier = eos_connect_login();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_connect_login")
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

# eos_connect_remove_notify_auth_expiration

**Epic Online Services Function:** [EOS_Connect_RemoveNotifyAuthExpiration](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_RemoveNotifyAuthExpiration/index.html)

This function unregisters from receiving expiration notifications.

<br>

**Syntax:**

> ```gml
> eos_connect_remove_notify_auth_expiration(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (returned by [eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
add_notify_auth_expiration_id = eos_connect_add_notify_auth_expiration();
//...
//...Later
//...
eos_connect_remove_notify_auth_expiration(add_notify_auth_expiration_id);
```
The code sample above enables the auth expiration notifications ([eos_connect_add_notify_auth_expiration](connect#eos_connect_add_notify_auth_expiration)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_connect_remove_notify_login_status_changed

**Epic Online Services Function:** [EOS_Connect_RemoveNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_RemoveNotifyLoginStatusChanged/index.html)

This function unregisters from receiving user login status updates.

<br>

**Syntax:**

> ```gml
> eos_connect_remove_notify_login_status_changed(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (returned by [eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
notify_login_status_changed_id = eos_connect_add_notify_login_status_changed();
//...
//...Later
//...
eos_connect_remove_notify_login_status_changed(notify_login_status_changed_id);
```
The code sample above enables the login status changed notifications ([eos_connect_add_notify_login_status_changed](connect#eos_connect_add_notify_login_status_changed)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ExternalAccountInfo

An external account information is represented by a struct and contains data about a single account.

The status member present in the struct can be represented by one of the following values:

* `EOS_RESULT.SUCCESS` if the information is available and was correctly returned;
* `EOS_RESULT.INVALID_PARAMETERS` (extension internal error, should never be returned);
* `EOS_RESULT.NOT_FOUND` if the achievement definition is not found;
* `EOS_RESULT.INVALID_PRODUCT_USER_ID` if any of the user ID options are incorrect;

This struct is referenced by the following functions:

* [eos_connect_copy_product_user_info](connect#eos_connect_copy_product_user_info)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The result value of the task|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Display name, can not be present in the struct if not set|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the target user|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|External account ID. May be set to an empty string if the `account_id_type` of another user belongs to different account system than the local user's authenticated account. The availability of this field is dependent on account system specifics.|
|account_id_type|[EOS_EXTERNAL_ACCOUNT_TYPE](user_info#eos_external_account_type)|The identity provider that owns the external account|
|last_login_time|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the time the user last logged in|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# IdToken

A struct containing information about an ID token.

This struct is referenced by the following functions:

* [eos_connect_copy_id_token](connect#eos_connect_copy_id_token)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|json_web_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID token as a JSON Web Token (JWT) string|
|product_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID described by the ID token|

<br>