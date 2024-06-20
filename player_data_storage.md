<a id="top"></a>

# **Player Data Storage**

**Epic Online Services Interface:** [Player Data Storage Interface](https://dev.epicgames.com/docs/game-services/player-data-storage)

The [Player Data Storage Interface](https://dev.epicgames.com/docs/game-services/player-data-storage) enables developers using **Epic Online Services** (EOS) to save encrypted, user-specific, game-specific data to cloud servers. Data that you store through this interface is accessible to the user on any device where they can log in.

The Player Data Storage Interface supports any file format; typical use cases would include saved games and replay data.

## Functions

These functions are provided for handling player data storage:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](player_data_storage#epicgames_playerdatastorage_copyfilemetadataatindex)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](player_data_storage#epicgames_playerdatastorage_copyfilemetadatabyfilename)
* [EpicGames_PlayerDataStorage_DeleteCache](player_data_storage#epicgames_playerdatastorage_deletecache)
* [EpicGames_PlayerDataStorage_DeleteFile](player_data_storage#epicgames_playerdatastorage_deletefile)
* [EpicGames_PlayerDataStorage_DuplicateFile](player_data_storage#epicgames_playerdatastorage_duplicatefile)
* [EpicGames_PlayerDataStorage_GetFileMetadataCount](player_data_storage#epicgames_playerdatastorage_getfilemetadatacount)
* [EpicGames_PlayerDataStorage_QueryFile](player_data_storage#epicgames_playerdatastorage_queryfile)
* [EpicGames_PlayerDataStorage_QueryFileList](player_data_storage#epicgames_playerdatastorage_queryfilelist)
* [EpicGames_PlayerDataStorage_ReadFile](player_data_storage#epicgames_playerdatastorage_readfile)
* [EpicGames_PlayerDataStorage_WriteFile](player_data_storage#epicgames_playerdatastorage_writefile)
* [EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest](player_data_storage#epicgames_playerdatastoragefiletransferrequest_cancelrequest)

## Structs

These are the structures used by this API:

* [PlayerFileMetadata](player_data_storage#playerfilemetadata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex

**Epic Online Services Function:** [EOS_PlayerDataStorage_CopyFileMetadataAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_CopyFileMetadataAtIndex/index.html)

This function gets the cached copy of a file's metadata by index. The metadata will be for the last retrieved or successfully saved version, and will not include any local changes that have not been committed by calling [EpicGames_PlayerDataStorage_WriteFile](player_data_storage#epicgames_playerdatastorage_writefile).

> [!NOTE]
>
>  Requires a previous call to [EpicGames_PlayerDataStorage_QueryFileList](player_data_storage#epicgames_playerdatastorage_queryfilelist) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex(userID, index)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is requesting file metadata|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index to get metadata for|

<br>

 <br>

<br>

**Returns:**

> [PlayerFileMetadata](player_data_storage#playerfilemetadata)

<br>

**Example:**

```gml
var _count = EpicGames_PlayerDataStorage_GetFileMetadataCount(userID);
for(var i = 0 ; i < _count; i++)
{
    var _struct = EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex(userID, i);
    Filename = _struct.Filename;
}
```
The above code shows an example of how the function should be used. The player file metadata is returned providing an index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_PlayerDataStorage_CopyFileMetadataByFilename

**Epic Online Services Function:** [EOS_PlayerDataStorage_CopyFileMetadataByFilename](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_CopyFileMetadataByFilename/index.html)

This function creates the cached copy of a file's metadata by filename. The metadata will be for the last retrieved or successfully saved version, and will not include any changes that have not completed writing.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_PlayerDataStorage_QueryFileList](player_data_storage#epicgames_playerdatastorage_queryfilelist) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_CopyFileMetadataByFilename(userID, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is requesting file metadata|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file's name to get metadata for|

<br>

 <br>

<br>

**Returns:**

> [PlayerFileMetadata](player_data_storage#playerfilemetadata)

<br>

**Example:**

```gml
var _struct = EpicGames_PlayerDataStorage_CopyFileMetadataByFilename(userID, filename);
if(_struct.status == EpicGames_Success)
{
    var _filename = _struct.Filename;
}
```
The above code shows an example of how the function should be used. The player file metadata is returned for a provided filename.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_PlayerDataStorage_DeleteCache

**Epic Online Services Function:** [EOS_PlayerDataStorage_DeleteCache](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DeleteCache/index.html)

This function clears previously cached file data. This operation will be done asynchronously. All cached files except those corresponding to the transfers in progress will be removed.

> [!WARNING]
>
>  Use this with care. The cache system generally tries to clear old and unused cached files from time to time. Unnecessarily clearing the cache can degrade performance as the SDK will have to re-download data.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_DeleteCache(userID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user who is deleting his cache|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorage_DeleteCache"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_DeleteCache(userID);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_DeleteCache")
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

# EpicGames_PlayerDataStorage_DeleteFile

**Epic Online Services Function:** [EOS_PlayerDataStorage_DeleteFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DeleteFile/index.html)

This function deletes an existing file in the cloud. If successful, the file's data will be removed from our local cache.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_DeleteFile(userID, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who authorizes deletion of the file; must be the file's owner|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to delete|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorage_DeleteFile"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_DeleteFile(userID, "MyFilename.txt");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_DeleteFile")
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

# EpicGames_PlayerDataStorage_DuplicateFile

**Epic Online Services Function:** [EOS_PlayerDataStorage_DuplicateFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DuplicateFile/index.html)

This function copies the data of an existing file to a new filename. This action happens entirely on the server and will not upload the contents of the source destination file from the host. This function paired with a subsequent [EpicGames_PlayerDataStorage_DeleteFile](player_data_storage#epicgames_playerdatastorage_deletefile) can be used to rename a file. If successful, the destination file's metadata will be updated in our local cache.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_DuplicateFile(userID, source, destination)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who authorized the duplication of the requested file; must be the original file's owner|
|source|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the existing file to duplicate|
|destination|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the new file|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorage_DuplicateFile"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_DuplicateFile(userID,"myNiceFile.dat", "myNiceFile2.dat");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_DuplicateFile")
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

# EpicGames_PlayerDataStorage_GetFileMetadataCount

**Epic Online Services Function:** [EOS_PlayerDataStorage_GetFileMetadataCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_GetFileMetadataCount/index.html)

This function gets the count of files we have previously queried information for and files we have previously read from / written to.

> [!NOTE]
>
>  Requires a previous call to [EpicGames_PlayerDataStorage_QueryFileList](player_data_storage#epicgames_playerdatastorage_queryfilelist) to store values in cache.

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_GetFileMetadataCount(userID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is requesting file metadata|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = EpicGames_PlayerDataStorage_GetFileMetadataCount(userID);
for (var i = 0 ; i < _count; i ++)
{
    var _struct = EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex(userID, i);
    Filename = _struct.Filename;
}
```
The above code shows an example of how the function should be used. After a successful call to [EpicGames_PlayerDataStorage_QueryFileList](player_data_storage#epicgames_playerdatastorage_queryfilelist), the function [EpicGames_PlayerDataStorage_GetFileMetadataCount](player_data_storage#epicgames_playerdatastorage_getfilemetadatacount) will return the number of entries in the query array which can then be accessed using the [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](player_data_storage#epicgames_playerdatastorage_copyfilemetadataatindex) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_PlayerDataStorage_QueryFile

**Epic Online Services Function:** [EOS_PlayerDataStorage_QueryFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_QueryFile/index.html)

This function queries a specific file's metadata, such as file names, size, and a MD5 hash of the data. This is not required before a file may be opened, saved, copied, or deleted.

Once a file has been queried, its metadata will be available by the one of the following functions:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](player_data_storage#epicgames_playerdatastorage_copyfilemetadataatindex)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](player_data_storage#epicgames_playerdatastorage_copyfilemetadatabyfilename)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_QueryFile(userID, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting file metadata|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file being queried|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorage_QueryFile"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_QueryFile(userID, "myFile.txt");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_QueryFile")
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

# EpicGames_PlayerDataStorage_QueryFileList

**Epic Online Services Function:** [EOS_PlayerDataStorage_QueryFileList](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_QueryFileList/index.html)

This function queries the file metadata, such as file names, size, and a MD5 hash of the data, for all files owned by this user for this application. This is not required before a file may be opened, saved, copied, or deleted.
Once the callback has been fired with a successful [EpicGames_Result](general#epicgames_result), it is possible to call one of the following functions:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](player_data_storage#epicgames_playerdatastorage_copyfilemetadataatindex)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](player_data_storage#epicgames_playerdatastorage_copyfilemetadatabyfilename)
* [EpicGames_PlayerDataStorage_GetFileMetadataCount](player_data_storage#epicgames_playerdatastorage_getfilemetadatacount)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_QueryFileList(userID)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who requested file metadata|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorage_QueryFileList"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_QueryFileList(userID);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_QueryFileList")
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

# EpicGames_PlayerDataStorage_ReadFile

**Epic Online Services Function:** [EOS_PlayerDataStorage_ReadFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_ReadFile/index.html)

This function retrieves the contents of a specific file, potentially downloading the contents if we do not have a local copy, from the cloud. This request will occur asynchronously, potentially over multiple frames. All callbacks for this function will come from the same thread that the SDK is ticked from. If specified, the FileTransferProgressCallback will always be called at least once if the request is started successfully.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_ReadFile(userID, filename, path)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is reading the requested file|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file name to read; this file must already exist|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|local path where to save the file|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorage_ReadFile"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_ReadFile(userID, "MyFavPic.png", "path/to/save/MyFavPic.png");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_ReadFile")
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

# EpicGames_PlayerDataStorage_WriteFile

**Epic Online Services Function:** [EOS_PlayerDataStorage_WriteFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_WriteFile/index.html)

This function writes new data to a specific file, potentially overwriting any existing file by the same name, to the cloud. This request will occur asynchronously, potentially over multiple frames. All callbacks for this function will come from the same thread that the SDK is ticked from. If specified, the FileTransferProgressCallback will always be called at least once if the request is started successfully.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorage_WriteFile(userID, filename, path)
> ```

|Argument|Type|Description|
|----|----|----|
|userID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is writing the requested file to the cloud|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to write; if this file already exists, the contents will be replaced if the write request completes successfully.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Local path of the file to upload|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorage_WriteFile"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorage_WriteFile(userID, "myData.dat", "/path/to/file/myData.dat");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorage_WriteFile")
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

# EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest

**Epic Online Services Function:** [EOS_PlayerDataStorageFileTransferRequest_CancelRequest](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorageFileTransferRequest_CancelRequest/index.html)

This function attempts to cancel this file request in progress. This is a best-effort command and is not guaranteed to be successful if the request has completed before this function is called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Filename contained in the process to cancel|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest"`|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest("myFile.txt");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest")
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

# PlayerFileMetadata

The player file metadata is represented by a struct and contains metadata information for a specific player file.

This struct is referenced by the following functions:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](player_data_storage#epicgames_playerdatastorage_copyfilemetadataatindex)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](player_data_storage#epicgames_playerdatastorage_copyfilemetadatabyfilename)

<br>

|Member|Type|Description|
|----|----|----|
|FileSizeBytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total size of the file in bytes (includes the file header in addition to the file contents)|
|MD5Hash|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The MD5 Hash of the entire file (including additional file header), in hex digits|
|Filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file's name|
|LastModifiedTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the file was saved last time.|
|UnencryptedDataSizeBytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of data (payload) in file in unencrypted (original) form.|

<br>