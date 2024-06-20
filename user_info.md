<a id="top"></a>

# **User Info**

**Epic Online Services Interface:** [User Info Interface](https://dev.epicgames.com/docs/epic-account-services/eos-user-info-interface)

Each **Epic Online Services** (EOS) user account has a unique identifier that the service uses internally to refer to the account. The [User Info Interface](https://dev.epicgames.com/docs/epic-account-services/eos-user-info-interface) bridges the gap between the user's account IDentifier and information about the user, such as display name, country and preferred language, and so on. You can retrieve this information for both remote users and logged-in, local users.

## Functions

These functions are provided for handling user info:

* [EpicGames_UserInfo_CopyExternalUserInfoByAccountId](user_info#epicgames_userinfo_copyexternaluserinfobyaccountid)
* [EpicGames_UserInfo_CopyExternalUserInfoByAccountType](user_info#epicgames_userinfo_copyexternaluserinfobyaccounttype)
* [EpicGames_UserInfo_CopyExternalUserInfoByIndex](user_info#epicgames_userinfo_copyexternaluserinfobyindex)
* [EpicGames_UserInfo_CopyUserInfo](user_info#epicgames_userinfo_copyuserinfo)
* [EpicGames_UserInfo_GetExternalUserInfoCount](user_info#epicgames_userinfo_getexternaluserinfocount)
* [EpicGames_UserInfo_QueryUserInfo](user_info#epicgames_userinfo_queryuserinfo)
* [EpicGames_UserInfo_QueryUserInfoByDisplayName](user_info#epicgames_userinfo_queryuserinfobydisplayname)
* [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount)

## Structs

These are the structures used by this API:

* [ExternalUserInfo](user_info#externaluserinfo)
* [UserInfo](user_info#userinfo)

## Constants

These are the constants used by this API:

* [EpicGames_ExternalAccountType](user_info#epicgames_externalaccounttype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UserInfo_CopyExternalUserInfoByAccountId

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByAccountId](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByAccountId/index.html)

This function fetches an external user info for a given external account ID.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_CopyExternalUserInfoByAccountId(accountID, accountID_target, accountID_external)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|
|accountID_external|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external account ID associated with the (external) user info to retrieve from the cache; cannot be null|

<br>

 <br>

<br>

**Returns:**

> [ExternalUserInfo](user_info#externaluserinfo)

<br>

**Example:**

```gml
var _struct = EpicGames_UserInfo_CopyExternalUserInfoByAccountId(accountID, accountID_target, accountID_external);

if (_struct.status == EpicGames_Success)
{
     DisplayName = _struct.DisplayName;
}
```
The above code shows an example of how the function should be used. The external user info data is returned given the provided accountID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UserInfo_CopyExternalUserInfoByAccountType

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByAccountType](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByAccountType/index.html)

This function fetches an external user info for a given external account type.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_CopyExternalUserInfoByAccountType(accountID, accountID_target, accountType)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|
|accountType|[EpicGames_ExternalAccountType](user_info#epicgames_externalaccounttype)|Account type of the external user info to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [ExternalUserInfo](user_info#externaluserinfo)

<br>

**Example:**

```gml
var _struct = EpicGames_UserInfo_CopyExternalUserInfoByAccountType(accountID, accountID_target, accountType);

if (_struct.status == EpicGames_Success)
{
     DisplayName = _struct.DisplayName;
}
```
The above code shows an example of how the function should be used. The external user info data is returned given the provided account type.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UserInfo_CopyExternalUserInfoByIndex

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyExternalUserInfoByIndex/index.html)

This function fetches an external user info from a given index.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_CopyExternalUserInfoByIndex(accountID, accountID_target, index)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the external user info to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [ExternalUserInfo](user_info#externaluserinfo)

<br>

**Example:**

```gml
var _count = EpicGames_UserInfo_GetExternalUserInfoCount(accountID, accountID_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = EpicGames_UserInfo_CopyExternalUserInfoByIndex(i);
    DisplayName = _struct.DisplayName;
}
```
The above code shows an example of how the function should be used. The external user info data is returned given the provided index (from a cached array).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UserInfo_CopyUserInfo

**Epic Online Services Function:** [EOS_UserInfo_CopyUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_CopyUserInfo/index.html)

This function is used to immediately retrieve a copy of user information based on an Epic Account ID, cached by a previous call to [EpicGames_UserInfo_QueryUserInfo](user_info#epicgames_userinfo_queryuserinfo).

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_CopyUserInfo(accountID, accountID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|

<br>

 <br>

<br>

**Returns:**

> [UserInfo](user_info#userinfo)

<br>

**Example:**

```gml
var _struct = EpicGames_UserInfo_CopyUserInfo(accountID, accountID_target);
if (_struct.status == EpicGames_Success)
{
     nickname = _struct.Nickname;
}
```
The above code shows an example of how the function should be used. The user info data is returned given the provided account ID.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UserInfo_GetExternalUserInfoCount

**Epic Online Services Function:** [EOS_UserInfo_GetExternalUserInfoCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_GetExternalUserInfoCount/index.html)

This function fetches the number of external user information that are cached locally.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_GetExternalUserInfoCount(accountID, accountID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_UserInfo_GetExternalUserInfoCount(accountID, accountID_target);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = EpicGames_UserInfo_CopyExternalUserInfoByIndex(i);
    DisplayName = _struct.DisplayName;
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount), the function [EpicGames_UserInfo_GetExternalUserInfoCount](user_info#epicgames_userinfo_getexternaluserinfocount) will return the number of entries in the query array which can then be accessed using the [EpicGames_UserInfo_CopyExternalUserInfoByIndex](user_info#epicgames_userinfo_copyexternaluserinfobyindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_UserInfo_QueryUserInfo

**Epic Online Services Function:** [EOS_UserInfo_QueryUserInfo](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfo/index.html)

This function is used to start an asynchronous query to retrieve information, such as display name, about another account.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call the function:

[EpicGames_UserInfo_CopyUserInfo](user_info#epicgames_userinfo_copyuserinfo)

to receive an [UserInfo](user_info#userinfo) containing the available information.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_QueryUserInfo(accountID, accountID_target)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|accountID_target|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the player whose information is being retrieved|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_UserInfo_QueryUserInfo"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UserInfo_QueryUserInfo();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_UserInfo_QueryUserInfo")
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

# EpicGames_UserInfo_QueryUserInfoByDisplayName

**Epic Online Services Function:** [EOS_UserInfo_QueryUserInfoByDisplayName](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfoByDisplayName/index.html)

This function is used to start an asynchronous query to retrieve user information by display name. This can be useful for getting the AccountId for a display name.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call the function:

* [EpicGames_UserInfo_CopyUserInfo](user_info#epicgames_userinfo_copyuserinfo)

to receive a [UserInfo](user_info#userinfo) containing the available information.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_QueryUserInfoByDisplayName(accountID, DisplayName)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|DisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Display name of the player being queried|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_UserInfo_QueryUserInfoByDisplayName"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UserInfo_QueryUserInfoByDisplayName();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_UserInfo_QueryUserInfoByDisplayName")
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

# EpicGames_UserInfo_QueryUserInfoByExternalAccount

**Epic Online Services Function:** [EOS_UserInfo_QueryUserInfoByExternalAccount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/UserInfo/EOS_UserInfo_QueryUserInfoByExternalAccount/index.html)

This function is used to start an asynchronous query to retrieve user information by external accounts. This can be useful for getting the AccountId for external accounts.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_UserInfo_CopyExternalUserInfoByAccountId](user_info#epicgames_userinfo_copyexternaluserinfobyaccountid)
* [EpicGames_UserInfo_CopyExternalUserInfoByAccountType](user_info#epicgames_userinfo_copyexternaluserinfobyaccounttype)
* [EpicGames_UserInfo_CopyExternalUserInfoByIndex](user_info#epicgames_userinfo_copyexternaluserinfobyindex)

to receive a [ExternalUserInfo](user_info#externaluserinfo) containing the available information.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_UserInfo_QueryUserInfoByExternalAccount(accountID, ExternalAccountId, accountType)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local player requesting the information|
|ExternalAccountId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|External account ID of the user whose information is being retrieved|
|accountType|[EpicGames_ExternalAccountType](user_info#epicgames_externalaccounttype)|Account type of the external user info to query|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"EpicGames_UserInfo_QueryUserInfoByExternalAccount"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_UserInfo_QueryUserInfoByExternalAccount();
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_UserInfo_QueryUserInfoByExternalAccount")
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

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_ExternalAccountType

**Epic Online Services Enum:** [EOS_EExternalAccountType](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-external-account-type)

These constants are used to describe the type of an external account or connection.

These constants are also part of the [ExternalAccountInfo](connect#externalaccountinfo) struct.

These constants are referenced by the following functions:

* [EpicGames_UserInfo_CopyExternalUserInfoByAccountType](user_info#epicgames_userinfo_copyexternaluserinfobyaccounttype)
* [EpicGames_UserInfo_QueryUserInfoByExternalAccount](user_info#epicgames_userinfo_queryuserinfobyexternalaccount)

These constants are referenced by the following structs:

* [ExternalAccountInfo](connect#externalaccountinfo)
* [ExternalUserInfo](user_info#externaluserinfo)

<br>

|Member|Description|
|----|----|
|`EpicGames_EAT_EPIC`|External account is associated with Epic Games|
|`EpicGames_EAT_STEAM`|External account is associated with Steam|
|`EpicGames_EAT_PSN`|External account is associated with PlayStation(TM)Network|
|`EpicGames_EAT_XBL`|External account is associated with Xbox Live|
|`EpicGames_EAT_DISCORD`|External account is associated with Discord|
|`EpicGames_EAT_GOG`|External account is associated with GOG|
|`EpicGames_EAT_NINTENDO`|External account is associated with Nintendo With both EOS Connect and EOS UserInfo APIs, the associated account type is Nintendo Service Account ID. Local user authentication is possible using Nintendo Account ID, while the account type does not get exposed to the SDK in queries related to linked accounts information.|
|`EpicGames_EAT_UPLAY`|External account is associated with Uplay|
|`EpicGames_EAT_OPENID`|External account is associated with an OpenID Provider|
|`EpicGames_EAT_APPLE`|External account is associated with Apple|
|`EpicGames_EAT_GOOGLE`|External account is associated with Google|
|`EpicGames_EAT_OCULUS`|External account is associated with Oculus|
|`EpicGames_EAT_ITCHIO`|External account is associated with itch.io|
|`EpicGames_EAT_AMAZON`|External account is associated with Amazon|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ExternalUserInfo

The external user info is represented by a struct and contains information about a single external user info.

This struct is referenced by the following functions:

* [EpicGames_UserInfo_CopyExternalUserInfoByAccountId](user_info#epicgames_userinfo_copyexternaluserinfobyaccountid)
* [EpicGames_UserInfo_CopyExternalUserInfoByAccountType](user_info#epicgames_userinfo_copyexternaluserinfobyaccounttype)
* [EpicGames_UserInfo_CopyExternalUserInfoByIndex](user_info#epicgames_userinfo_copyexternaluserinfobyindex)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|DisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name of the external account. Can be null.|
|AccountId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the external account. Can be null.|
|AccountType|[EpicGames_ExternalAccountType](user_info#epicgames_externalaccounttype)|The type of the external account.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# UserInfo

The user info is represented by a struct and contains information about a single user info.

This struct is referenced by the following functions:

* [EpicGames_UserInfo_CopyUserInfo](user_info#epicgames_userinfo_copyuserinfo)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code.|
|DisplayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name. This may be null.|
|Country|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the owner's country. This may be null.|
|Nickname|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A nickname/alias for the target user assigned by the local user. This may be null.|
|PreferredLanguage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ISO 639 language code for the user's preferred language. This may be null.|
|AccountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user|

<br>