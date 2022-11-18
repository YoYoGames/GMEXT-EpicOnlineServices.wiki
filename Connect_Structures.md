<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="ExternalAccountInfo">ExternalAccountInfo

  An external account information is represented by a struct and contains data about a single account. This struct is returned by the following function:

* [EpicGames_Connect_CopyProductUserInfo](Connect#EpicGames_Connect_CopyProductUserInfo)

  The status member present in the struct can be represented by one of the following values:

* `EpicGames_Success` if the information is available and was correctly returned;
* `EpicGames_InvalidParameters` (extension internal error, should never be returned);
* `EpicGames_NotFound` if the achievement definition is not found;
* `EpicGames_Invalid_ProductUserID` if any of the userid options are incorrect;

|Member|Type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result)|The result value of the task|
|status_message|string|Text representation of the status code|
|DisplayName|string|Display name, can be null if not set.|
|userID|string|The Product User ID of the target user.|
|AccountId|string|External account ID. May be set to an empty string if the AccountIdType of another user belongs to different account system than the local user's authenticated account. The availability of this field is dependent on account system specifics.|
|AccountIdType|[ExternalAccountType](UserInfo_Constants#ExternalAccountType)|The identity provider that owns the external account.|
|LastLoginTime|int64|The POSIX timestamp for the time the user last logged in.|


<br><br>

---