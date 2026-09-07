<a id="top"></a>

# **User Info**

**Epic Online Services Interface:** [UserInfo Interface](https://dev.epicgames.com/docs/game-services/eos-user-info-interface)

The [UserInfo Interface](https://dev.epicgames.com/docs/game-services/eos-user-info-interface) retrieves public account information - display name, country, linked external accounts - for any Epic user, not just friends. See [Friends](friends) for the local user's own friends list, and [Connect](connect) for `EpicExternalAccountType`/linking a user's own external accounts.

> [!NOTE]
>
>  You must call [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info) for a given target user before the cached accessor functions below return anything for them.

## Functions

Provided functions:

* [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info)
* [eos_user_info_copy_user_info](user_info#eos_user_info_copy_user_info)
* [eos_user_info_get_local_platform_type](user_info#eos_user_info_get_local_platform_type)
* [eos_user_info_copy_best_display_name](user_info#eos_user_info_copy_best_display_name)
* [eos_user_info_copy_external_user_info_by_index](user_info#eos_user_info_copy_external_user_info_by_index)
* [eos_user_info_copy_external_user_info_by_account_type](user_info#eos_user_info_copy_external_user_info_by_account_type)
* [eos_user_info_copy_external_user_info_by_account_id](user_info#eos_user_info_copy_external_user_info_by_account_id)

## Structs

These are the structs used by this API:

* [EpicUserInfo](user_info#epicuserinfo)
* [EpicUserInfoQueryUserInfoCallbackInfo](user_info#epicuserinfoqueryuserinfocallbackinfo)
* [EpicUserInfoExternalUserInfo](user_info#epicuserinfoexternaluserinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_query_user_info

**Epic Online Services Function:** [EOS_UserInfo_QueryUserInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-user-info-query-user-info)

Starts an asynchronous task that fetches a target user's basic info (display name, country, preferred
language, nickname) from the backend and caches it locally. You must call this before
[eos_user_info_copy_user_info](user_info#eos_user_info_copy_user_info) returns anything for that pair of users.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_user_info_query_user_info(local_user_id, target_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user making the request.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user to query info for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the result. See the `callback` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, after the query completes (or fails).

|Key|Type|Description|
|----|----|----|
|result|[EpicUserInfoQueryUserInfoCallbackInfo](user_info#epicuserinfoqueryuserinfocallbackinfo)||

<br>

**Example:**

```gml
eos_user_info_query_user_info(local_user_id, target_user_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _info = eos_user_info_copy_user_info(_result.local_user_id, _result.target_user_id);
        show_debug_message($"Display name: {_info.display_name}");
    }
});
```
The above code queries a target user's info, then reads the cached display name once the query completes.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_user_info

**Epic Online Services Function:** [EOS_UserInfo_CopyUserInfo](https://dev.epicgames.com/docs/api-ref/functions/eos-user-info-copy-user-info)

Returns the cached info for a target user, from the last successful [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info).

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_user_info(local_user_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user whose cached info to copy.|

<br>

**Returns:**

> [EpicUserInfo](user_info#epicuserinfo)

> [!NOTE]
>
>  Returns `undefined` if no info is cached for this pair of users - call [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info) first.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_get_local_platform_type

**Epic Online Services Function:** [EOS_UserInfo_GetLocalPlatformType](https://dev.epicgames.com/docs/api-ref/functions/eos-user-info-get-local-platform-type)

Returns the online platform type of the current running instance of the game.

> [!NOTE]
>
>  The SDK exposes this as a set of loose integer constants rather than a real enum, so this function returns a plain real value. Known values: `0` Unknown, `100` Epic, `1000` PSN, `2000` Nintendo, `3000` Xbox Live.

<br>

**Syntax:**

> ```gml
> eos_user_info_get_local_platform_type()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_best_display_name

**Epic Online Services Function:** [EOS_UserInfo_CopyBestDisplayName](https://dev.epicgames.com/docs/api-ref/functions/eos-user-info-copy-best-display-name)

Returns the best available display name string for a target user - the SDK internally picks the most
appropriate display name source (Epic display name, platform display name, etc.) for the pair of users
involved, which can differ from the raw `display_name` field on [EpicUserInfo](user_info#epicuserinfo).

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_best_display_name(local_user_id, target_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user to get the best display name for.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

> [!NOTE]
>
>  Returns an empty string if a best display name could not be determined for this pair of users.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_external_user_info_by_index

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-user-info-copy-external-user-info-by-index)

Returns a target user's cached linked external account info (e.g. a linked Steam or PSN account) at the given index.

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_external_user_info_by_index(local_user_id, target_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user to look up external account info for.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the cached external account list.|

<br>

**Returns:**

> [EpicUserInfoExternalUserInfo](user_info#epicuserinfoexternaluserinfo)

> [!NOTE]
>
>  Returns `undefined` if the index is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_external_user_info_by_account_type

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByAccountType](https://dev.epicgames.com/docs/api-ref/functions/eos-user-info-copy-external-user-info-by-account-type)

Returns a target user's cached linked external account info for a specific platform, e.g. their linked Steam account.

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_external_user_info_by_account_type(local_user_id, target_user_id, account_type)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user to look up external account info for.|
|account_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|The external platform to look up.|

<br>

**Returns:**

> [EpicUserInfoExternalUserInfo](user_info#epicuserinfoexternaluserinfo)

> [!NOTE]
>
>  Returns `undefined` if the target user has no linked account of this type.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_user_info_copy_external_user_info_by_account_id

**Epic Online Services Function:** [EOS_UserInfo_CopyExternalUserInfoByAccountId](https://dev.epicgames.com/docs/api-ref/functions/eos-user-info-copy-external-user-info-by-account-id)

Returns a target user's cached linked external account info matching a specific external account ID.

<br>

**Syntax:**

> ```gml
> eos_user_info_copy_external_user_info_by_account_id(local_user_id, target_user_id, account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local, logged-in user.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user to look up external account info for.|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external platform's account ID to look up.|

<br>

**Returns:**

> [EpicUserInfoExternalUserInfo](user_info#epicuserinfoexternaluserinfo)

> [!NOTE]
>
>  Returns `undefined` if no cached linked account matches this ID.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUserInfo

A user's basic public info, as cached by [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info).

This struct is referenced by the following functions:

* [eos_user_info_copy_user_info](user_info#eos_user_info_copy_user_info)

<br>

|Member|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID this info is for.|
|country|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's country, as an ISO 3166 country code, if available.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's raw Epic display name.|
|preferred_language|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's preferred language, as an ISO 639 language code, if available.|
|nickname|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A per-relationship nickname (e.g. a friend nickname) the local user has set for this user, if any.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUserInfoQueryUserInfoCallbackInfo

The result of an [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info) call.

This struct is referenced by the following functions:

* [eos_user_info_query_user_info](user_info#eos_user_info_query_user_info)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the info was fetched; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user the query was made for.|
|target_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user the query was for.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicUserInfoExternalUserInfo

A single external (non-Epic) account linked to a user, as returned by the `copy_external_user_info_by_*` functions.

This struct is referenced by the following functions:

* [eos_user_info_copy_external_user_info_by_index](user_info#eos_user_info_copy_external_user_info_by_index)
* [eos_user_info_copy_external_user_info_by_account_type](user_info#eos_user_info_copy_external_user_info_by_account_type)
* [eos_user_info_copy_external_user_info_by_account_id](user_info#eos_user_info_copy_external_user_info_by_account_id)

<br>

|Member|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external account's ID on its own platform.|
|account_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|The external platform this account belongs to.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The external account's display name.|

<br>


---
