<a id="top"></a>

# **User Info**

**Epic Online Services Interface:** [User Info Interface](https://dev.epicgames.com/docs/epic-account-services/eos-user-info-interface)

Each **Epic Online Services** (EOS) user account has a unique identifier that the service uses internally to refer to the account. The [User Info Interface](https://dev.epicgames.com/docs/epic-account-services/eos-user-info-interface) bridges the gap between the user's account IDentifier and information about the user, such as display name, country and preferred language, and so on. You can retrieve this information for both remote users and logged-in, local users.

## Functions

These functions are provided for handling user info:

* [eos_user_info_copy_external_user_info_by_account_id](user_info#eos_user_info_copy_external_user_info_by_account_id)
* [eos_user_info_copy_external_user_info_by_account_type](user_info#eos_user_info_copy_external_user_info_by_account_type)
* [eos_user_info_copy_external_user_info_by_index](user_info#eos_user_info_copy_external_user_info_by_index)
* [eos_user_info_copy_user_info](user_info#eos_user_info_copy_user_info)
* [eos_user_info_get_external_user_info_count](user_info#eos_user_info_get_external_user_info_count)
* [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info)
* [eos_user_info_query_user_info_by_display_name](user_info#eos_user_info_query_user_info_by_display_name)
* [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account)

## Structs

These are the structures used by this API:

* [ExternalUserInfo](user_info#externaluserinfo)
* [UserInfo](user_info#userinfo)

## Constants

These are the constants used by this API:

* [EOS_EXTERNAL_ACCOUNT_TYPE](user_info#eos_external_account_type)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_external_user_info_by_account_id

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByAccountId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByAccountId/index.html)

This function fetches an external user info for a given external account ID.

> [!NOTE]
>
>  Requires a previous call to [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_external_user_info_by_account_id(account_id, account_id_target, account_id_external)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|
|account_id_external|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external account ID associated with the (external) user info to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [ExternalUserInfo](user_info#externaluserinfo)

<br>

**Example:**

```gml
var _struct = eos_user_info_copy_external_user_info_by_account_id(account_id, account_id_target, account_id_external);

if (_struct.status == EOS_RESULT.SUCCESS)
{
     var _display_name = _struct.display_name;
}
```
The above code shows an example of how the function should be used. The external user info data is returned given the provided account_id.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_external_user_info_by_account_type

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByAccountType](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByAccountType/index.html)

This function fetches an external user info for a given external account type.

> [!NOTE]
>
>  Requires a previous call to [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_external_user_info_by_account_type(account_id, account_id_target, account_type)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|
|account_type|[EOS_EXTERNAL_ACCOUNT_TYPE](user_info#eos_external_account_type)|Account type of the external user info to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [ExternalUserInfo](user_info#externaluserinfo)

<br>

**Example:**

```gml
var _struct = eos_user_info_copy_external_user_info_by_account_type(account_id, account_id_target, accountType);

if (_struct.status == EOS_RESULT.SUCCESS)
{
     var _display_name = _struct.display_name;
}
```
The above code shows an example of how the function should be used. The external user info data is returned given the provided account type.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_external_user_info_by_index

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByIndex/index.html)

This function fetches an external user info from a given index.

> [!NOTE]
>
>  Requires a previous call to [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_external_user_info_by_index(account_id, account_id_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the external user info to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [ExternalUserInfo](user_info#externaluserinfo)

<br>

**Example:**

```gml
var _count = eos_user_info_get_external_user_info_count(account_id, account_id_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = eos_user_info_copy_external_user_info_by_index(i);
    var _display_name = _struct.display_name;
}
```
The above code shows an example of how the function should be used. The external user info data is returned given the provided index (from a cached array).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_user_info

**Epic Online Services Function:** [EOS_UserInfo_CopyUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyUserInfo/index.html)

This function is used to immediately retrieve a copy of user information based on an Epic Account ID, cached by a previous call to [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info).

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_user_info(account_id, account_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|

<br>

 <br>

<br>

**Returns:**

> [UserInfo](user_info#userinfo)

<br>

**Example:**

```gml
var _struct = eos_user_info_copy_user_info(account_id, account_id_target);
if (_struct.status == EOS_RESULT.SUCCESS)
{
     var _nickname = _struct.nickname;
}
```
The above code shows an example of how the function should be used. The user info data is returned given the provided account ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_get_external_user_info_count

**Epic Online Services Function:** [EOS_UserInfo_GetExternalUserInfoCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_GetExternalUserInfoCount/index.html)

This function fetches the number of external user information that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_user_info_get_external_user_info_count(account_id, account_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_user_info_get_external_user_info_count(account_id, account_id_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = eos_user_info_copy_external_user_info_by_index(i);
    var _display_name = _struct._display_name;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account), the function [eos_user_info_get_external_user_info_count](user_info#eos_user_info_get_external_user_info_count) will return the number of entries in the query array which can then be accessed using the [eos_user_info_copy_external_user_info_by_index](user_info#eos_user_info_copy_external_user_info_by_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_query_user_info

**Epic Online Services Function:** [EOS_UserInfo_QueryUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfo/index.html)

This function is used to start an asynchronous query to retrieve information, such as display name, about another account.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call the function:

[eos_user_info_copy_user_info](user_info#eos_user_info_copy_user_info)

to receive a [UserInfo](user_info#userinfo) containing the available information.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_user_info_query_user_info(account_id, account_id_target)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|account_id_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_user_info_query_user_info"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_user_info_query_user_info();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_user_info_query_user_info")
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

# eos_user_info_query_user_info_by_display_name

**Epic Online Services Function:** [EOS_UserInfo_QueryUserInfoByDisplayName](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfoByDisplayName/index.html)

This function is used to start an asynchronous query to retrieve user information by display name. This can be useful for getting the account_id for a display name.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call the function:

* [eos_user_info_copy_user_info](user_info#eos_user_info_copy_user_info)

to receive a [UserInfo](user_info#userinfo) containing the available information.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_user_info_query_user_info_by_display_name(account_id, display_name)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Display name of the player being queried|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_user_info_query_user_info_by_display_name"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_user_info_query_user_info_by_display_name();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_user_info_query_user_info_by_display_name")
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

# eos_user_info_query_user_info_by_external_account

**Epic Online Services Function:** [EOS_UserInfo_QueryUserInfoByExternalAccount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfoByExternalAccount/index.html)

This function is used to start an asynchronous query to retrieve user information by external accounts. This can be useful for getting the account_id for external accounts.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_user_info_copy_external_user_info_by_account_id](user_info#eos_user_info_copy_external_user_info_by_account_id)
* [eos_user_info_copy_external_user_info_by_account_type](user_info#eos_user_info_copy_external_user_info_by_account_type)
* [eos_user_info_copy_external_user_info_by_index](user_info#eos_user_info_copy_external_user_info_by_index)

to receive a [ExternalUserInfo](user_info#externaluserinfo) containing the available information.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_user_info_query_user_info_by_external_account(account_id, external_account_id, account_type)
> ```

|Argument|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|external_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|External account ID of the user whose information is being retrieved|
|account_type|[EOS_EXTERNAL_ACCOUNT_TYPE](user_info#eos_external_account_type)|Account type of the external user info to query|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_user_info_query_user_info_by_external_account"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_user_info_query_user_info_by_external_account();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_user_info_query_user_info_by_external_account")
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

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_EXTERNAL_ACCOUNT_TYPE

**Epic Online Services Enum:** [EOS_EExternalAccountType](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-external-account-type)

These constants are used to describe the type of an external account or connection.

These constants are also part of the [ExternalAccountInfo](connect#externalaccountinfo) struct.

These constants are referenced by the following functions:

* [eos_user_info_copy_external_user_info_by_account_type](user_info#eos_user_info_copy_external_user_info_by_account_type)
* [eos_user_info_query_user_info_by_external_account](user_info#eos_user_info_query_user_info_by_external_account)

These constants are referenced by the following structs:

* [ExternalAccountInfo](connect#externalaccountinfo)
* [ExternalUserInfo](user_info#externaluserinfo)

<br>

|Member|Description|
|----|----|
|`EPIC`|External account is associated with Epic Games|
|`STEAM`|External account is associated with Steam|
|`PSN`|External account is associated with PlayStation(TM)Network|
|`XBL`|External account is associated with Xbox Live|
|`DISCORD`|External account is associated with Discord|
|`GOG`|External account is associated with GOG|
|`NINTENDO`|External account is associated with Nintendo With both EOS Connect and EOS UserInfo APIs, the associated account type is Nintendo Service Account ID. Local user authentication is possible using Nintendo Account ID, while the account type does not get exposed to the SDK in queries related to linked accounts information.|
|`UPLAY`|External account is associated with Uplay|
|`OPENID`|External account is associated with an OpenID Provider|
|`APPLE`|External account is associated with Apple|
|`GOOGLE`|External account is associated with Google|
|`OCULUS`|External account is associated with Oculus|
|`ITCHIO`|External account is associated with itch.io|
|`AMAZON`|External account is associated with Amazon|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ExternalUserInfo

**Epic Online Services Struct:** [EOS_UserInfo_ExternalUserInfo](https://dev.epicgames.com/docs/api-ref/structs/eos-user-info-external-user-info)

The external user info is represented by a struct and contains information about a single external user info.

This struct is referenced by the following functions:

* [eos_user_info_copy_external_user_info_by_account_id](user_info#eos_user_info_copy_external_user_info_by_account_id)
* [eos_user_info_copy_external_user_info_by_account_type](user_info#eos_user_info_copy_external_user_info_by_account_type)
* [eos_user_info_copy_external_user_info_by_index](user_info#eos_user_info_copy_external_user_info_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name of the external account. May not be present in the struct if not set.|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the external account. May not be present in the struct if not set.|
|account_type|[EOS_EXTERNAL_ACCOUNT_TYPE](user_info#eos_external_account_type)|The type of the external account.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# UserInfo

**Epic Online Services Struct:** [EOS_UserInfo](https://dev.epicgames.com/docs/api-ref/structs/eos-user-info)

The user info is represented by a struct and contains information about a single user.

This struct is referenced by the following functions:

* [eos_user_info_copy_user_info](user_info#eos_user_info_copy_user_info)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name. This value may not be present in the struct if not set.|
|country|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the owner's country. This value may not be present in the struct if not set.|
|nickname|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A nickname/alias for the target user assigned by the local user. This value may not be present in the struct if not set.|
|preferred_language|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ISO 639 language code for the user's preferred language. This value may not be present in the struct if not set.|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user|

<br>