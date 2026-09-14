<a id="top"></a>

# **Auth**

**Epic Online Services Interface:** [Auth Interface](https://dev.epicgames.com/docs/epic-account-services/auth-interface)

The Auth Interface lets players log into their Epic Account (EAS) from your game, unlocking Friends, Presence, UserInfo, and Ecom. Most games also call [eos_connect_login](connect#eos_connect_login) (see [Connect](connect)) right after a successful Auth login to obtain a Product User ID usable with the rest of this extension's gameplay-facing services (Lobby, Sessions, Stats, ...).

## Guides

The following guides are available:

* [Logging In](logging_in)

## Functions

These functions are provided for handling Epic Account authentication:

* [eos_auth_login](auth#eos_auth_login)
* [eos_auth_logout](auth#eos_auth_logout)
* [eos_auth_link_account](auth#eos_auth_link_account)
* [eos_auth_delete_persistent_auth](auth#eos_auth_delete_persistent_auth)
* [eos_auth_get_logged_in_accounts_count](auth#eos_auth_get_logged_in_accounts_count)
* [eos_auth_get_logged_in_account_by_index](auth#eos_auth_get_logged_in_account_by_index)
* [eos_auth_get_login_status](auth#eos_auth_get_login_status)
* [eos_auth_copy_id_token](auth#eos_auth_copy_id_token)
* [eos_auth_copy_user_auth_token](auth#eos_auth_copy_user_auth_token)
* [eos_auth_query_id_token](auth#eos_auth_query_id_token)
* [eos_auth_verify_id_token](auth#eos_auth_verify_id_token)
* [eos_auth_verify_user_auth](auth#eos_auth_verify_user_auth)
* [eos_auth_add_notify_login_status_changed](auth#eos_auth_add_notify_login_status_changed)
* [eos_auth_remove_notify_login_status_changed](auth#eos_auth_remove_notify_login_status_changed)

## Constants

These are the constants used by this module:

* [EpicLoginCredentialType](auth#epiclogincredentialtype)
* [EpicAuthTokenType](auth#epicauthtokentype)
* [EpicAuthScopeFlags](auth#epicauthscopeflags)
* [EpicAuthLoginFlags](auth#epicauthloginflags)
* [EpicLinkAccountFlags](auth#epiclinkaccountflags)
* [EpicLoginStatus](auth#epicloginstatus)

## Structs

These are the structs used by this module:

* [EpicAuthPinGrantInfo](auth#epicauthpingrantinfo)
* [EpicAuthLoginCallbackInfo](auth#epicauthlogincallbackinfo)
* [EpicAuthLogoutCallbackInfo](auth#epicauthlogoutcallbackinfo)
* [EpicAuthLinkAccountCallbackInfo](auth#epicauthlinkaccountcallbackinfo)
* [EpicAuthDeletePersistentAuthCallbackInfo](auth#epicauthdeletepersistentauthcallbackinfo)
* [EpicAuthIdToken](auth#epicauthidtoken)
* [EpicAuthUserAuthToken](auth#epicauthuserauthtoken)
* [EpicAuthQueryIdTokenCallbackInfo](auth#epicauthqueryidtokencallbackinfo)
* [EpicAuthVerifyIdTokenCallbackInfo](auth#epicauthverifyidtokencallbackinfo)
* [EpicAuthVerifyUserAuthCallbackInfo](auth#epicauthverifyuserauthcallbackinfo)
* [EpicAuthLoginStatusChangedCallbackInfo](auth#epicauthloginstatuschangedcallbackinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_login

**Epic Online Services Function:** [EOS_Auth_Login](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-login)

Logs in / authenticates a local user against Epic Account Services (EAS) using the given credentials. The callback fires once with a [EpicAuthLoginCallbackInfo](auth#epicauthlogincallbackinfo).

> [!NOTE]
>
>  The scope flags you pass must correspond exactly to the ones configured for your product on the [Developer Portal](https://dev.epicgames.com/docs/dev-portal). See [Permissions](https://dev.epicgames.com/docs/epic-account-services/getting-started#permissions).

> [!NOTE]
>
>  If the credentials match an external account with no Epic Account linked yet, the callback's `result_code` is `EpicResult.InvalidUser` and `has_continuance_token` is `true` - pass `continuance_token_id` into [eos_auth_link_account](auth#eos_auth_link_account) to complete the link. See the External Login Flow Guide on the [Logging In](logging_in) page.

> [!WARNING]
>
>  The callback can wait on the user. Whenever Epic's backend needs the user to do something before it issues a token - consent to the requested permissions, a corrective action on the account, or access to an Epic Account Services application that has not been released - the SDK opens the Epic Account Portal (inside the game window when the EOS overlay is installed, otherwise in the system browser) and the callback does not fire until that page is completed or closed (`EpicResult.Canceled` when closed). This applies to every `credentials_type`, including `EpicLoginCredentialType.Developer`. If the game shows no Account Portal page and the callback never arrives, pass `EpicAuthLoginFlags.NoUserInterface`: the SDK then fails immediately with `EpicResult.Auth_UserInterfaceRequired` instead of waiting, and the SDK log ([eos_logging_set_callback](logging#eos_logging_set_callback)) names the reason.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_login(credentials_id, credentials_token, credentials_type, external_credential_type, scope_flags, login_flags, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|credentials_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID for the credentials, meaning depends on `credentials_type` (often empty for exchange-code/portal logins).|
|credentials_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Credentials or token for the login, meaning depends on `credentials_type`.|
|credentials_type|[EpicLoginCredentialType](auth#epiclogincredentialtype)|The login method to use.|
|external_credential_type|[EpicExternalCredentialType](connect#epicexternalcredentialtype)|Identity provider to use when `credentials_type` is `EpicLoginCredentialType.ExternalAuth`. Ignored otherwise, but a value must still be passed - see [Connect](connect) for the full list.|
|scope_flags|[EpicAuthScopeFlags](auth#epicauthscopeflags)|Bitwise-OR (`|`) of the permissions to request from the user during login.|
|login_flags|[EpicAuthLoginFlags](auth#epicauthloginflags)|Bitwise-OR (`|`) of login behaviour flags.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once with the login result.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the outcome of the login attempt.

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthLoginCallbackInfo](auth#epicauthlogincallbackinfo)||

<br>

**Example:**

```gml
eos_auth_login(
    "", code,
    EpicLoginCredentialType.ExchangeCode,
    EpicExternalCredentialType.Epic,
    EpicAuthScopeFlags.BasicProfile | EpicAuthScopeFlags.FriendsList | EpicAuthScopeFlags.Presence,
    EpicAuthLoginFlags.NoFlags,
    function(_result)
    {
        if (_result.result_code == EpicResult.Success)
        {
            global.local_user_id = _result.selected_account_id;
        }
        else if (_result.result_code == EpicResult.InvalidUser && _result.has_continuance_token)
        {
            eos_auth_link_account(_result.continuance_token_id, "", EpicLinkAccountFlags.NoFlags, link_callback);
        }
    }
);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_logout

**Epic Online Services Function:** [EOS_Auth_Logout](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-logout)

Signs a locally logged-in user out of Epic Account Services.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_logout(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID of the local user to log out.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once logout completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the outcome of the logout attempt.

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthLogoutCallbackInfo](auth#epicauthlogoutcallbackinfo)||

<br>

**Example:**

```gml
eos_auth_logout(global.local_user_id, function(_result)
{
    if (_result.result_code == EpicResult.Success) show_debug_message("Logged out");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_link_account

**Epic Online Services Function:** [EOS_Auth_LinkAccount](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-link-account)

Continues a pending [eos_auth_login](auth#eos_auth_login) attempt by linking the external account behind `continuance_token_id` to an Epic Account. On success the user ends up logged in. This commits the external account to the Epic Account and cannot be undone through the SDK.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_link_account(continuance_token_id, local_user_id, link_account_flags, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|continuance_token_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Continuance token handle obtained from a prior [eos_auth_login](auth#eos_auth_login) callback (`has_continuance_token` was `true`).|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID of an already-logged-in local user to link this external account to. Pass an empty string to let the user pick/create an Epic Account instead.|
|link_account_flags|[EpicLinkAccountFlags](auth#epiclinkaccountflags)|Bitwise-OR (`|`) of link behaviour flags.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once linking completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the outcome of the link attempt.

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthLinkAccountCallbackInfo](auth#epicauthlinkaccountcallbackinfo)||

<br>

**Example:**

```gml
eos_auth_link_account(continuance_token_id, "", EpicLinkAccountFlags.NoFlags, function(_result)
{
    if (_result.result_code == EpicResult.Success) global.local_user_id = _result.selected_account_id;
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_delete_persistent_auth

**Epic Online Services Function:** [EOS_Auth_DeletePersistentAuth](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-delete-persistent-auth)

Deletes any locally stored persistent-auth token, so a future launch will no longer be able to silently log the user back in with `EpicLoginCredentialType.PersistentAuth`. Also asks the backend to revoke the token.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_delete_persistent_auth(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the deletion completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the outcome of the deletion.

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthDeletePersistentAuthCallbackInfo](auth#epicauthdeletepersistentauthcallbackinfo)||

<br>

**Example:**

```gml
eos_auth_delete_persistent_auth(function(_result)
{
    show_debug_message("Persistent auth deleted: " + string(_result.result_code == EpicResult.Success));
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_get_logged_in_accounts_count

**Epic Online Services Function:** [EOS_Auth_GetLoggedInAccountsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-get-logged-in-accounts-count)

Returns how many local Epic Accounts are currently logged in.

<br>

**Syntax:**

> ```gml
> eos_auth_get_logged_in_accounts_count()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_auth_get_logged_in_accounts_count();
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_get_logged_in_account_by_index

**Epic Online Services Function:** [EOS_Auth_GetLoggedInAccountByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-get-logged-in-account-by-index)

Returns the Epic Account ID of the logged-in local user at `index`. Use with [eos_auth_get_logged_in_accounts_count](auth#eos_auth_get_logged_in_accounts_count) to enumerate every logged-in local user.

<br>

**Syntax:**

> ```gml
> eos_auth_get_logged_in_account_by_index(index)
> ```

|Argument|Type|Description|
|----|----|----|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the list of logged-in local users, `0` to `[eos_auth_get_logged_in_accounts_count](auth#eos_auth_get_logged_in_accounts_count)() - 1`.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
for (var i = 0; i < eos_auth_get_logged_in_accounts_count(); i++)
{
    show_debug_message(eos_auth_get_logged_in_account_by_index(i));
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_get_login_status

**Epic Online Services Function:** [EOS_Auth_GetLoginStatus](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-get-login-status)

Returns the current EAS login status for the given local user.

<br>

**Syntax:**

> ```gml
> eos_auth_get_login_status(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID of the local user being queried.|

<br>

**Returns:**

> [EpicLoginStatus](auth#epicloginstatus)

<br>

**Example:**

```gml
if (eos_auth_get_login_status(global.local_user_id) == EpicLoginStatus.LoggedIn)
{
    // ...
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_copy_id_token

**Epic Online Services Function:** [EOS_Auth_CopyIdToken](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-copy-id-token)

Fetches a locally-cached ID token for an Epic Account ID. ID tokens are the recommended way to securely prove a user's identity to your own backend or other online services - prefer this over [eos_auth_copy_user_auth_token](auth#eos_auth_copy_user_auth_token).

<br>

**Syntax:**

> ```gml
> eos_auth_copy_id_token(local_user_id, target_account_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID of the local, logged-in user.|
|target_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID the token should describe - usually `local_user_id`'s own `selected_account_id`, or another account ID merged with it.|

<br>

**Returns:**

> [EpicAuthIdToken](auth#epicauthidtoken)

Returns `undefined` if no ID token is cached for `target_account_id` - call [eos_auth_query_id_token](auth#eos_auth_query_id_token) first for any account other than the local user's own selected account ID.

<br>

**Example:**

```gml
var _token = eos_auth_copy_id_token(global.local_user_id, global.local_user_id);
if (!is_undefined(_token)) global.jwt = _token.json_web_token;
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_copy_user_auth_token

**Epic Online Services Function:** [EOS_Auth_CopyUserAuthToken](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-copy-user-auth-token)

Fetches the locally-cached user auth token for a logged-in local user. Whoever holds this token can act on the user's behalf, so prefer [eos_auth_copy_id_token](auth#eos_auth_copy_id_token) unless you specifically need this token (e.g. to hand it to a launcher/backend, or as the persistent-auth token to store yourself on Console).

<br>

**Syntax:**

> ```gml
> eos_auth_copy_user_auth_token(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID of the local, logged-in user.|

<br>

**Returns:**

> [EpicAuthUserAuthToken](auth#epicauthuserauthtoken)

Returns `undefined` if `local_user_id` is not currently logged in.

<br>

**Example:**

```gml
var _token = eos_auth_copy_user_auth_token(global.local_user_id);
if (!is_undefined(_token)) global.access_token = _token.access_token;
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_query_id_token

**Epic Online Services Function:** [EOS_Auth_QueryIdToken](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-query-id-token)

Queries the backend for an ID token describing `target_account_id`, one of the accounts merged with the local user's Epic Account. Once this completes, fetch the token with [eos_auth_copy_id_token](auth#eos_auth_copy_id_token). Not needed for the local user's own selected account ID - that token is always already cached.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_query_id_token(local_user_id, target_account_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID of the local, logged-in user.|
|target_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID to query an ID token for.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the outcome of the query. Fetch the token itself afterwards with [eos_auth_copy_id_token](auth#eos_auth_copy_id_token).

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthQueryIdTokenCallbackInfo](auth#epicauthqueryidtokencallbackinfo)||

<br>

**Example:**

```gml
eos_auth_query_id_token(global.local_user_id, target_account_id, function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _token = eos_auth_copy_id_token(_result.local_user_id, _result.target_account_id);
    }
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_verify_id_token

**Epic Online Services Function:** [EOS_Auth_VerifyIdToken](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-verify-id-token)

Verifies an ID token (yours or another player's, e.g. received over your own backend/matchmaking) for authenticity and validity.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_verify_id_token(json_web_token, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|json_web_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID token to verify, as returned in [EpicAuthIdToken](auth#epicauthidtoken)'s `json_web_token`.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once verification completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the verification result.

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthVerifyIdTokenCallbackInfo](auth#epicauthverifyidtokencallbackinfo)||

<br>

**Example:**

```gml
eos_auth_verify_id_token(json_web_token, function(_result)
{
    if (_result.result_code == EpicResult.Success) show_debug_message(_result.display_name + " verified");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_verify_user_auth

**Epic Online Services Function:** [EOS_Auth_VerifyUserAuth](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-verify-user-auth)

Verifies a user auth access token (as returned by [eos_auth_copy_user_auth_token](auth#eos_auth_copy_user_auth_token)) for authenticity and validity.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_verify_user_auth(access_token, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|access_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The access token to verify, as returned in [EpicAuthUserAuthToken](auth#epicauthuserauthtoken)'s `access_token`.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once verification completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the verification result.

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthVerifyUserAuthCallbackInfo](auth#epicauthverifyuserauthcallbackinfo)||

<br>

**Example:**

```gml
eos_auth_verify_user_auth(access_token, function(_result)
{
    show_debug_message("Valid: " + string(_result.result_code == EpicResult.Success));
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_add_notify_login_status_changed

**Epic Online Services Function:** [EOS_Auth_AddNotifyLoginStatusChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-add-notify-login-status-changed)

Registers to be notified whenever any local user's EAS login status changes. Call [eos_auth_remove_notify_login_status_changed](auth#eos_auth_remove_notify_login_status_changed) with the returned handle once you no longer need the notification.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_auth_add_notify_login_status_changed(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called every time a login status change is reported.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

A notification handle, or `0` if registration failed.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires every time a local user's login status changes, until removed.

|Key|Type|Description|
|----|----|----|
|result|[EpicAuthLoginStatusChangedCallbackInfo](auth#epicauthloginstatuschangedcallbackinfo)||

<br>

**Example:**

```gml
global.auth_status_notify = eos_auth_add_notify_login_status_changed(function(_result)
{
    show_debug_message(_result.local_user_id + " status: " + string(_result.current_status));
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_auth_remove_notify_login_status_changed

**Epic Online Services Function:** [EOS_Auth_RemoveNotifyLoginStatusChanged](https://dev.epicgames.com/docs/api-ref/functions/eos-auth-remove-notify-login-status-changed)

Unregisters a notification handle previously returned by [eos_auth_add_notify_login_status_changed](auth#eos_auth_add_notify_login_status_changed).

<br>

**Syntax:**

> ```gml
> eos_auth_remove_notify_login_status_changed(notification_id)
> ```

|Argument|Type|Description|
|----|----|----|
|notification_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Handle returned by [eos_auth_add_notify_login_status_changed](auth#eos_auth_add_notify_login_status_changed).|

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
eos_auth_remove_notify_login_status_changed(global.auth_status_notify);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLoginCredentialType

**Epic Online Services Enum:** [EOS_ELoginCredentialType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-login-credential-type)

The login method to use with [eos_auth_login](auth#eos_auth_login). Availability depends on platform and the permissions granted to your client.

These constants are referenced by the following functions:

* [eos_auth_login](auth#eos_auth_login)

<br>

|Member|Description|
|----|----|
|`Password`|Direct username/password login. Restricted to internal Epic testing.|
|`ExchangeCode`|A short-lived, one-time exchange code (e.g. handed to your game by the Epic Games Launcher). Must be consumed promptly, before it expires.|
|`PersistentAuth`|Desktop/Mobile only - logs in using a long-lived access token previously stored on the device by a prior login. Returns `EpicResult.InvalidAuth` if no valid stored token exists.|
|`DeviceCode`|Deprecated, no longer used.|
|`Developer`|Login using named credentials hosted by the EOS SDK Developer Authentication Tool (local development only).|
|`RefreshToken`|A refresh token obtained from a previous [eos_auth_login](auth#eos_auth_login) in another local process - used by launcher-to-game-client handoff flows.|
|`AccountPortal`|Desktop/Mobile only - opens the Epic Account Portal for the user to log in interactively.|
|`ExternalAuth`|Login using an external platform's credentials (Steam, PlayStation Network, Xbox Live, Nintendo, etc. - see `external_credential_type`). The primary login method on Console.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthTokenType

**Epic Online Services Enum:** [EOS_EAuthTokenType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-auth-token-type)

Whether an [EpicAuthUserAuthToken](auth#epicauthuserauthtoken) was issued to a client or a user.

These constants are referenced by the following structs:

* [EpicAuthUserAuthToken](auth#epicauthuserauthtoken)

<br>

|Member|Description|
|----|----|
|`Client`|Token issued to the client itself.|
|`User`|Token issued to a logged-in user.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthScopeFlags

**Epic Online Services Enum:** [EOS_EAuthScopeFlags](https://dev.epicgames.com/docs/api-ref/enums/eos-e-auth-scope-flags)

Permissions to request from the user during [eos_auth_login](auth#eos_auth_login). Combine with bitwise-OR (`|`). Must match the scopes configured for your product on the [Developer Portal](https://dev.epicgames.com/docs/dev-portal).

These constants are referenced by the following functions:

* [eos_auth_login](auth#eos_auth_login)

<br>

|Member|Description|
|----|----|
|`NoFlags`|No permissions requested.|
|`BasicProfile`|See the user's account ID, display name, language, and country.|
|`FriendsList`|See the list of the user's friends who also use this application.|
|`Presence`|Set the user's online presence and see the presence of their friends.|
|`FriendsManagement`|Manage the user's Epic friends list. Restricted to Epic first-party products; requesting it elsewhere fails authentication.|
|`Email`|See the user's email address. Restricted to Epic first-party products; requesting it elsewhere fails authentication.|
|`Country`|See the user's country.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthLoginFlags

**Epic Online Services Enum:** [EOS_ELoginFlags](https://dev.epicgames.com/docs/api-ref/enums/eos-e-login-flags)

Login behaviour flags for [eos_auth_login](auth#eos_auth_login). Combine with bitwise-OR (`|`).

These constants are referenced by the following functions:

* [eos_auth_login](auth#eos_auth_login)

<br>

|Member|Description|
|----|----|
|`NoFlags`|Default login behaviour.|
|`NoUserInterface`|Suppress any UI the login flow would otherwise show. If the login would need the user to act on the Epic Account Portal (consent, a corrective action, restricted application access), the callback fires immediately with `EpicResult.Auth_UserInterfaceRequired` instead of waiting for that page.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLinkAccountFlags

**Epic Online Services Enum:** [EOS_ELinkAccountFlags](https://dev.epicgames.com/docs/api-ref/enums/eos-e-link-account-flags)

Link behaviour flags for [eos_auth_link_account](auth#eos_auth_link_account). Combine with bitwise-OR (`|`).

These constants are referenced by the following functions:

* [eos_auth_link_account](auth#eos_auth_link_account)

<br>

|Member|Description|
|----|----|
|`NoFlags`|Default link behaviour.|
|`NintendoNsaId`|The continuance token identifies a Nintendo Service Account ID being linked.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLoginStatus

**Epic Online Services Enum:** [EOS_ELoginStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-login-status)

The EAS login status of a local user, returned by [eos_auth_get_login_status](auth#eos_auth_get_login_status) and reported by [eos_auth_add_notify_login_status_changed](auth#eos_auth_add_notify_login_status_changed).

These constants are referenced by the following functions:

* [eos_auth_get_login_status](auth#eos_auth_get_login_status)
* [eos_connect_get_login_status](connect#eos_connect_get_login_status)

These constants are referenced by the following structs:

* [EpicAuthLoginStatusChangedCallbackInfo](auth#epicauthloginstatuschangedcallbackinfo)
* [EpicConnectLoginStatusChangedCallbackInfo](connect#epicconnectloginstatuschangedcallbackinfo)

<br>

|Member|Description|
|----|----|
|`NotLoggedIn`|Not logged in, no local profile selected.|
|`UsingLocalProfile`|Using a local profile, but not logged in to EAS.|
|`LoggedIn`|Fully authenticated with EAS.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthPinGrantInfo

Out-of-band ("pin grant") login details, present on [EpicAuthLoginCallbackInfo](auth#epicauthlogincallbackinfo)/[EpicAuthLinkAccountCallbackInfo](auth#epicauthlinkaccountcallbackinfo) while a Console-style device-code login is in progress. Fields are empty when no pin-grant flow is active.

This struct is referenced by the following structs:

* [EpicAuthLoginCallbackInfo](auth#epicauthlogincallbackinfo)
* [EpicAuthLinkAccountCallbackInfo](auth#epicauthlinkaccountcallbackinfo)

<br>

|Member|Type|Description|
|----|----|----|
|user_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Code the user should enter at `verification_uri`.|
|verification_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL the user should browse to and enter `user_code`.|
|verification_uri_complete|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|URL that both identifies the device and submits the code, letting compatible platforms skip manual entry.|
|expires_in|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Seconds until `user_code` expires.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthLoginCallbackInfo

Result of [eos_auth_login](auth#eos_auth_login).

This struct is referenced by the following functions:

* [eos_auth_login](auth#eos_auth_login)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Result of the login attempt. `EpicResult.InvalidUser` with `has_continuance_token` set means the external credentials aren't linked to an Epic Account yet - see `continuance_token_id`.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID that logged in. Empty on failure.|
|selected_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Account ID selected for this application - use this to key game-scoped data. Only meaningful when `result_code` is `EpicResult.Success`.|
|has_continuance_token|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if `continuance_token_id` can be used to complete an account link via [eos_auth_link_account](auth#eos_auth_link_account).|
|continuance_token_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Continuance token handle, valid only when `has_continuance_token` is `true`.|
|pin_grant_info|[EpicAuthPinGrantInfo](auth#epicauthpingrantinfo)|Out-of-band login details; fields are empty unless a pin-grant flow is in progress.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthLogoutCallbackInfo

Result of [eos_auth_logout](auth#eos_auth_logout).

This struct is referenced by the following functions:

* [eos_auth_logout](auth#eos_auth_logout)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Result of the logout attempt.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID that was logged out.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthLinkAccountCallbackInfo

Result of [eos_auth_link_account](auth#eos_auth_link_account).

This struct is referenced by the following functions:

* [eos_auth_link_account](auth#eos_auth_link_account)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Result of the link attempt.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID now logged in.|
|selected_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Account ID selected for this application.|
|pin_grant_info|[EpicAuthPinGrantInfo](auth#epicauthpingrantinfo)|Out-of-band login details; fields are empty unless a further pin-grant step is required.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthDeletePersistentAuthCallbackInfo

Result of [eos_auth_delete_persistent_auth](auth#eos_auth_delete_persistent_auth).

This struct is referenced by the following functions:

* [eos_auth_delete_persistent_auth](auth#eos_auth_delete_persistent_auth)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Result of the deletion.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthIdToken

An ID token for an Epic Account, returned by [eos_auth_copy_id_token](auth#eos_auth_copy_id_token).

This struct is referenced by the following functions:

* [eos_auth_copy_id_token](auth#eos_auth_copy_id_token)

<br>

|Member|Type|Description|
|----|----|----|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID the token describes.|
|json_web_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID token as a JSON Web Token (JWT) string.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthUserAuthToken

A user auth token for an Epic Account, returned by [eos_auth_copy_user_auth_token](auth#eos_auth_copy_user_auth_token).

This struct is referenced by the following functions:

* [eos_auth_copy_user_auth_token](auth#eos_auth_copy_user_auth_token)

<br>

|Member|Type|Description|
|----|----|----|
|app|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the app the requesting client ID belongs to.|
|client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Client ID that requested this token.|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID the token belongs to.|
|access_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The access token string. Whoever holds this can act on the user's behalf - treat it like a secret.|
|expires_in|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Seconds until `access_token` expires, relative to the call that returned this struct.|
|expires_at|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Absolute UTC expiry time for `access_token`, in ISO 8601 format.|
|auth_type|[EpicAuthTokenType](auth#epicauthtokentype)|Whether this token was issued to the client or the user.|
|refresh_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Refresh token; empty if none was issued.|
|refresh_expires_in|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Seconds until `refresh_token` expires.|
|refresh_expires_at|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Absolute UTC expiry time for `refresh_token`, in ISO 8601 format.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthQueryIdTokenCallbackInfo

Result of [eos_auth_query_id_token](auth#eos_auth_query_id_token).

This struct is referenced by the following functions:

* [eos_auth_query_id_token](auth#eos_auth_query_id_token)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Result of the query.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID of the local user that made the request.|
|target_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID the token was queried for.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthVerifyIdTokenCallbackInfo

Result of [eos_auth_verify_id_token](auth#eos_auth_verify_id_token).

This struct is referenced by the following functions:

* [eos_auth_verify_id_token](auth#eos_auth_verify_id_token)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Result of the verification.|
|application_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the application the token was issued for.|
|client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Client ID the token was issued to.|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product ID the token was issued for.|
|sandbox_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Sandbox ID the token was issued in.|
|deployment_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Deployment ID the token was issued in.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Display name of the token's owner.|
|is_external_account_info_present|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` if `external_account_id_type`/`external_account_id`/`external_account_display_name`/`platform` below are populated.|
|external_account_id_type|[EpicExternalAccountType](connect#epicexternalaccounttype)|Only valid when `is_external_account_info_present` is `true`.|
|external_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only valid when `is_external_account_info_present` is `true`.|
|external_account_display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only valid when `is_external_account_info_present` is `true`.|
|platform|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only valid when `is_external_account_info_present` is `true`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthVerifyUserAuthCallbackInfo

Result of [eos_auth_verify_user_auth](auth#eos_auth_verify_user_auth).

This struct is referenced by the following functions:

* [eos_auth_verify_user_auth](auth#eos_auth_verify_user_auth)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|Result of the verification.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicAuthLoginStatusChangedCallbackInfo

Reported by [eos_auth_add_notify_login_status_changed](auth#eos_auth_add_notify_login_status_changed) every time a local user's login status changes.

This struct is referenced by the following functions:

* [eos_auth_add_notify_login_status_changed](auth#eos_auth_add_notify_login_status_changed)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Epic Account ID whose status changed.|
|previous_status|[EpicLoginStatus](auth#epicloginstatus)|Status before the change.|
|current_status|[EpicLoginStatus](auth#epicloginstatus)|Status after the change.|

<br>


---
