<a id="top"></a>

# **Connect**

**Epic Online Services Interface:** [Connect Interface](https://dev.epicgames.com/docs/game-services/eos-connect-interface)

The [Connect Interface](https://dev.epicgames.com/docs/game-services/eos-connect-interface) enables an external identity provider to integrate with and use the **Epic Online Services** (EOS) ecosystem.

## Functions

These functions are provided for handling connectivity:

* [EpicGames_Connect_AddNotifyAuthExpiration](connect#epicgames_connect_addnotifyauthexpiration)
* [EpicGames_Connect_AddNotifyLoginStatusChanged](connect#epicgames_connect_addnotifyloginstatuschanged)
* [EpicGames_Connect_CopyIdToken](connect#epicgames_connect_copyidtoken)
* [EpicGames_Connect_CopyProductUserInfo](connect#epicgames_connect_copyproductuserinfo)
* [EpicGames_Connect_CreateUser](connect#epicgames_connect_createuser)
* [EpicGames_Connect_GetLoginStatus](connect#epicgames_connect_getloginstatus)
* [EpicGames_Connect_Login](connect#epicgames_connect_login)
* [EpicGames_Connect_RemoveNotifyAuthExpiration](connect#epicgames_connect_removenotifyauthexpiration)
* [EpicGames_Connect_RemoveNotifyLoginStatusChanged](connect#epicgames_connect_removenotifyloginstatuschanged)

## Structs

These are the structures used by this API:

* [ExternalAccountInfo](connect#externalaccountinfo)
* [IdToken](connect#idtoken)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Connect_AddNotifyAuthExpiration

**Epic Online Services Function:** [EOS_Connect_AddNotifyAuthExpiration](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_AddNotifyAuthExpiration/index.html)

This function registers to receive upcoming authentication expiration notifications. Notification is approximately 10 minutes prior to expiration. Call [EpicGames_Connect_Login](connect#epicgames_connect_login) again with valid third-party credentials to refresh access.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_AddNotifyAuthExpiration()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Connect_AddNotifyAuthExpiration"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_AddNotifyAuthExpiration();
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Connect_AddNotifyAuthExpiration")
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

# EpicGames_Connect_AddNotifyLoginStatusChanged

**Epic Online Services Function:** [EOS_Connect_AddNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_AddNotifyLoginStatusChanged/index.html)

This function registers to receive user login status updates.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_AddNotifyLoginStatusChanged()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Connect_AddNotifyLoginStatusChanged"`|
|CurrentStatus|[EpicGames_Login_Status](auth#epicgames_login_status)|The status at the time of the notification|
|PrevStatus|[EpicGames_Login_Status](auth#epicgames_login_status)|The status prior to the change|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_AddNotifyLoginStatusChanged();
```
The code sample above save the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Connect_AddNotifyLoginStatusChanged")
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

# EpicGames_Connect_CopyIdToken

**Epic Online Services Function:** [EOS_Connect_CopyIdToken](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CopyIdToken/index.html)

This function fetches an ID token for a Product User ID.

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_CopyIdToken(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local Product User ID whose ID token should be copied.|

<br>

 <br>

<br>

**Returns:**

> [IdToken](connect#idtoken)

<br>

**Example:**

```gml
var _struct = EpicGames_Connect_CopyIdToken(user);
if(_struct.status = EpicGames_Success)
{
    JsonWebToken = _struct.JsonWebToken;
}
```
The above code shows an example of how the function should be used. The JWT associated with the provided product user ID is returned inside the struct, alongside other useful information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Connect_CopyProductUserInfo

**Epic Online Services Function:** [EOS_Connect_CopyProductUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CopyProductUserInfo/index.html)

This function fetches information about a Product User, using the external account that they most recently logged in with as the reference.

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_CopyProductUserInfo(userID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|userID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product user ID to look for when copying external account info from the cache.|

<br>

 <br>

<br>

**Returns:**

> [ExternalAccountInfo](connect#externalaccountinfo)

<br>

**Example:**

```gml
var _struct = EpicGames_Connect_CopyProductUserInfo(userID_target);
if(_struct.status == EpicGames_Success)
{
    // access the data here
}
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Connect_CreateUser

**Epic Online Services Function:** [EOS_Connect_CreateUser](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_CreateUser/index.html)

This function creates an account association with the Epic Online Services as a product user given their external auth credentials.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_CreateUser()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Connect_CreateUser"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|LocalUserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If the operation succeeded, this is the Product User ID of the local user who was created.|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_CreateUser();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Connect_CreateUser")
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

# EpicGames_Connect_GetLoginStatus

**Epic Online Services Function:** [EOS_Connect_GetLoginStatus](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_GetLoginStatus/index.html)

This function fetches the login status for a Product User ID. This Product User ID is considered logged in as long as the underlying access token has not expired.

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_GetLoginStatus(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user being queried.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(EpicGames_Connect_GetLoginStatus(user) == EpicGames_LS_LoggedIn)
    show_debug_message(user + ": is logged");
else
    show_debug_message(user + ": not logged");
```
The above code shows an example of how the function should be used. A login status constant is returned and checked against the provided built-in constants.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Connect_Login

**Epic Online Services Function:** [EOS_Connect_Login](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_Login/index.html)

This function logs in / authenticates given a valid set of external auth credentials.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_Login(type, access_token, display_name)
> ```

|Argument|Type|Description|
|----|----|----|
|type|[EpicGames_External_Credential_Type](auth#epicgames_external_credential_type)|Type of external login; identifies the authentication method to use.|
|access_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|External token associated with the user logging in.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's display name on the identity provider systems.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_Connect_Login"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|
|LocalUserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If the operation succeeded, this is the Product User ID of the local user who logged in.|

<br>

**Example:**

```gml
identifier = EpicGames_Connect_Login();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_Connect_Login")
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

# EpicGames_Connect_RemoveNotifyAuthExpiration

**Epic Online Services Function:** [EOS_Connect_RemoveNotifyAuthExpiration](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_RemoveNotifyAuthExpiration/index.html)

This function unregisters from receiving expiration notifications.

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_RemoveNotifyAuthExpiration(id)
> ```

|Argument|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (returned by [EpicGames_Connect_AddNotifyAuthExpiration](connect#epicgames_connect_addnotifyauthexpiration))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
AddNotifyAuthExpiration_id = EpicGames_Connect_AddNotifyAuthExpiration();
//...
//...Later
//...
EpicGames_Connect_RemoveNotifyAuthExpiration(AddNotifyAuthExpiration_id);
```
The code sample above enables the auth expiration notifications ([EpicGames_Connect_AddNotifyAuthExpiration](connect#epicgames_connect_addnotifyauthexpiration)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Connect_RemoveNotifyLoginStatusChanged

**Epic Online Services Function:** [EOS_Connect_RemoveNotifyLoginStatusChanged](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Connect/EOS_Connect_RemoveNotifyLoginStatusChanged/index.html)

This function unregisters from receiving user login status updates.

<br>

**Syntax:**

> ```gml
> EpicGames_Connect_RemoveNotifyLoginStatusChanged(Id)
> ```

|Argument|Type|Description|
|----|----|----|
|Id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The handle representing the registered callback (returned by [EpicGames_Connect_AddNotifyLoginStatusChanged](connect#epicgames_connect_addnotifyloginstatuschanged))|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
NotifyLoginStatusChanged_id = EpicGames_Connect_AddNotifyLoginStatusChanged();
//...
//...Later
//...
EpicGames_Connect_RemoveNotifyLoginStatusChanged(NotifyLoginStatusChanged_id);
```
The code sample above enables the login status changed notifications ([EpicGames_Connect_AddNotifyLoginStatusChanged](connect#epicgames_connect_addnotifyloginstatuschanged)) and later disables them by referring to the previously generated handle.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ExternalAccountInfo

An external account information is represented by a struct and contains data about a single account.

The status member present in the struct can be represented by one of the following values:

* `EpicGames_Success` if the information is available and was correctly returned;
* `EpicGames_InvalidParameters` (extension internal error, should never be returned);
* `EpicGames_NotFound` if the achievement definition is not found;
* `EpicGames_Invalid_ProductUserID` if any of the userid options are incorrect;

This struct is referenced by the following functions:

* [EpicGames_Connect_CopyProductUserInfo](connect#epicgames_connect_copyproductuserinfo)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The result value of the task|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|DisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Display name, can be null if not set.|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the target user.|
|AccountId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|External account ID. May be set to an empty string if the AccountIdType of another user belongs to different account system than the local user's authenticated account. The availability of this field is dependent on account system specifics.|
|AccountIdType|[EpicGames_ExternalAccountType](user_info#epicgames_externalaccounttype)|The identity provider that owns the external account.|
|LastLoginTime|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp for the time the user last logged in.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# IdToken

A struct containg information about an ID token.

This struct is referenced by the following functions:

* [EpicGames_Connect_CopyIdToken](connect#epicgames_connect_copyidtoken)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|JsonWebToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID token as a JSON Web Token (JWT) string.|
|ProductUserId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID described by the ID token.|

<br>