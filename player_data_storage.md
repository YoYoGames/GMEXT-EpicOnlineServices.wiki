<a id="top"></a>

# **Player Data Storage**

**Epic Online Services Interface:** [Player Data Storage Interface](https://dev.epicgames.com/docs/game-services/player-data-storage)

The [Player Data Storage Interface](https://dev.epicgames.com/docs/game-services/player-data-storage) enables developers using **Epic Online Services** (EOS) to save encrypted, user-specific, game-specific data to cloud servers. Data that you store through this interface is accessible to the user on any device where they can log in.

The Player Data Storage Interface supports any file format; typical use cases would include saved games and replay data.

## Functions

These functions are provided for handling player data storage:

* [eos_player_data_storage_copy_file_metadata_at_index](player_data_storage#eos_player_data_storage_copy_file_metadata_at_index)
* [eos_player_data_storage_copy_file_metadata_by_filename](player_data_storage#eos_player_data_storage_copy_file_metadata_by_filename)
* [eos_player_data_storage_delete_cache](player_data_storage#eos_player_data_storage_delete_cache)
* [eos_player_data_storage_delete_file](player_data_storage#eos_player_data_storage_delete_file)
* [eos_player_data_storage_duplicate_file](player_data_storage#eos_player_data_storage_duplicate_file)
* [eos_player_data_storage_get_file_metadata_count](player_data_storage#eos_player_data_storage_get_file_metadata_count)
* [eos_player_data_storage_query_file](player_data_storage#eos_player_data_storage_query_file)
* [eos_player_data_storage_query_file_list](player_data_storage#eos_player_data_storage_query_file_list)
* [eos_player_data_storage_read_file](player_data_storage#eos_player_data_storage_read_file)
* [eos_player_data_storage_write_file](player_data_storage#eos_player_data_storage_write_file)
* [eos_player_data_storage_file_transfer_request_cancel_request](player_data_storage#eos_player_data_storage_file_transfer_request_cancel_request)

## Constants

These are the constants used with player data storage:

* [EOS_PLAYER_DATA_STORAGE_READ_RESULT](player_data_storage#eos_player_data_storage_read_result)
* [EOS_PLAYER_DATA_STORAGE_WRITE_RESULT](player_data_storage#eos_player_data_storage_write_result)

## Structs

These are the structures used by this API:

* [PlayerFileMetadata](player_data_storage#playerfilemetadata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_player_data_storage_copy_file_metadata_at_index

**Epic Online Services Function:** [EOS_PlayerDataStorage_CopyFileMetadataAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_CopyFileMetadataAtIndex/index.html)

This function gets the cached copy of a file's metadata by index. The metadata will be for the last retrieved or successfully saved version, and will not include any local changes that have not been committed by calling [eos_player_data_storage_write_file](player_data_storage#eos_player_data_storage_write_file).

> [!NOTE]
>
>  Requires a previous call to [eos_player_data_storage_query_file_list](player_data_storage#eos_player_data_storage_query_file_list) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_copy_file_metadata_at_index(user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is requesting file metadata|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index to get metadata for|

<br>

 <br>

<br>

**Returns:**

> [PlayerFileMetadata](player_data_storage#playerfilemetadata)

<br>

**Example:**

```gml
var _count = eos_player_data_storage_get_file_metadata_count(user_id);
for(var i = 0 ; i < _count; i++)
{
    var _struct = eos_player_data_storage_copy_file_metadata_at_index(user_id, i);
    var _filename = _struct.filename;
}
```
The above code shows an example of how the function should be used. The player file metadata is returned providing an index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_player_data_storage_copy_file_metadata_by_filename

**Epic Online Services Function:** [EOS_PlayerDataStorage_CopyFileMetadataByFilename](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_CopyFileMetadataByFilename/index.html)

This function creates the cached copy of a file's metadata by filename. The metadata will be for the last retrieved or successfully saved version, and will not include any changes that have not completed writing.

> [!NOTE]
>
>  Requires a previous call to [eos_player_data_storage_query_file_list](player_data_storage#eos_player_data_storage_query_file_list) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_copy_file_metadata_by_filename(user_id, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is requesting file metadata|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file's name to get metadata for|

<br>

 <br>

<br>

**Returns:**

> [PlayerFileMetadata](player_data_storage#playerfilemetadata)

<br>

**Example:**

```gml
var _struct = eos_player_data_storage_copy_file_metadata_by_filename(user_id, filename);
if(_struct.status == EOS_RESULT.SUCCESS)
{
    var _filename = _struct.filename;
}
```
The above code shows an example of how the function should be used. The player file metadata is returned for a provided filename.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_player_data_storage_delete_cache

**Epic Online Services Function:** [EOS_PlayerDataStorage_DeleteCache](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DeleteCache/index.html)

This function clears previously cached file data. This operation will be done asynchronously. All cached files except those corresponding to the transfers in progress will be removed.

> [!WARNING]
>
>  Use this with care. The cache system generally tries to clear old and unused cached files from time to time. Unnecessarily clearing the cache can degrade performance as the SDK will have to re-download data.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_delete_cache(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user who is deleting his cache|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_delete_cache"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_delete_cache(user_id);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_delete_cache")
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

# eos_player_data_storage_delete_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_DeleteFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DeleteFile/index.html)

This function deletes an existing file in the cloud. If successful, the file's data will be removed from our local cache.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_delete_file(user_id, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who authorizes deletion of the file; must be the file's owner|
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_delete_file"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_delete_file(user_id, "MyFilename.txt");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_delete_file")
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

# eos_player_data_storage_duplicate_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_DuplicateFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_DuplicateFile/index.html)

This function copies the data of an existing file to a new filename. This action happens entirely on the server and will not upload the contents of the source destination file from the host. This function paired with a subsequent [eos_player_data_storage_delete_file](player_data_storage#eos_player_data_storage_delete_file) can be used to rename a file. If successful, the destination file's metadata will be updated in our local cache.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_duplicate_file(user_id, source, destination)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who authorized the duplication of the requested file; must be the original file's owner|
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_duplicate_file"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_duplicate_file(user_id,"myNiceFile.dat", "myNiceFile2.dat");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_duplicate_file")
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

# eos_player_data_storage_get_file_metadata_count

**Epic Online Services Function:** [EOS_PlayerDataStorage_GetFileMetadataCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_GetFileMetadataCount/index.html)

This function gets the count of files we have previously queried information for and files we have previously read from / written to.

> [!NOTE]
>
>  Requires a previous call to [eos_player_data_storage_query_file_list](player_data_storage#eos_player_data_storage_query_file_list) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_get_file_metadata_count(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is requesting file metadata|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_player_data_storage_get_file_metadata_count(user_id);
for (var i = 0 ; i < _count; i ++)
{
    var _struct = eos_player_data_storage_copy_file_metadata_at_index(user_id, i);
    var _filename = _struct.filename;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_player_data_storage_query_file_list](player_data_storage#eos_player_data_storage_query_file_list), the function [eos_player_data_storage_get_file_metadata_count](player_data_storage#eos_player_data_storage_get_file_metadata_count) will return the number of entries in the query array which can then be accessed using the [eos_player_data_storage_copy_file_metadata_at_index](player_data_storage#eos_player_data_storage_copy_file_metadata_at_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_player_data_storage_query_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_QueryFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_QueryFile/index.html)

This function queries a specific file's metadata, such as file names, size, and a MD5 hash of the data. This is not required before a file may be opened, saved, copied, or deleted.

Once a file has been queried, its metadata will be available by the one of the following functions:

* [eos_player_data_storage_copy_file_metadata_at_index](player_data_storage#eos_player_data_storage_copy_file_metadata_at_index)
* [eos_player_data_storage_copy_file_metadata_by_filename](player_data_storage#eos_player_data_storage_copy_file_metadata_by_filename)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_query_file(user_id, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user requesting file metadata|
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_query_file"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_query_file(user_id, "myFile.txt");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_query_file")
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

# eos_player_data_storage_query_file_list

**Epic Online Services Function:** [EOS_PlayerDataStorage_QueryFileList](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_QueryFileList/index.html)

This function queries the file metadata, such as file names, size, and a MD5 hash of the data, for all files owned by this user for this application. This is not required before a file may be opened, saved, copied, or deleted.
Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_player_data_storage_copy_file_metadata_at_index](player_data_storage#eos_player_data_storage_copy_file_metadata_at_index)
* [eos_player_data_storage_copy_file_metadata_by_filename](player_data_storage#eos_player_data_storage_copy_file_metadata_by_filename)
* [eos_player_data_storage_get_file_metadata_count](player_data_storage#eos_player_data_storage_get_file_metadata_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_query_file_list(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who requested file metadata|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_query_file_list"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_query_file_list(user_id);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_query_file_list")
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

# eos_player_data_storage_read_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_ReadFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_ReadFile/index.html)

This function retrieves the contents of a specific file, potentially downloading the contents if we do not have a local copy, from the cloud. This request will occur asynchronously, potentially over multiple frames. All callbacks for this function will come from the same thread that the SDK is ticked from. If specified, the FileTransferProgressCallback will always be called at least once if the request is started successfully.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_read_file(user_id, filename, path)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is reading the requested file|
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_read_file"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_read_file(user_id, "MyFavPic.png", "path/to/save/MyFavPic.png");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_read_file")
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

# eos_player_data_storage_write_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_WriteFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorage_WriteFile/index.html)

This function writes new data to a specific file, potentially overwriting any existing file by the same name, to the cloud. This request will occur asynchronously, potentially over multiple frames. All callbacks for this function will come from the same thread that the SDK is ticked from. If specified, the FileTransferProgressCallback will always be called at least once if the request is started successfully.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_write_file(user_id, filename, path)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is writing the requested file to the cloud|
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_write_file"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_write_file(user_id, "myData.dat", "/path/to/file/myData.dat");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_write_file")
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

# eos_player_data_storage_file_transfer_request_cancel_request

**Epic Online Services Function:** [EOS_PlayerDataStorageFileTransferRequest_CancelRequest](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/PlayerDataStorage/EOS_PlayerDataStorageFileTransferRequest_CancelRequest/index.html)

This function attempts to cancel this file request in progress. This is a best-effort command and is not guaranteed to be successful if the request has completed before this function is called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_player_data_storage_file_transfer_request_cancel_request(filename)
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_player_data_storage_file_transfer_request_cancel_request"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_player_data_storage_file_transfer_request_cancel_request("myFile.txt");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_player_data_storage_file_transfer_request_cancel_request")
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

# EOS_PLAYER_DATA_STORAGE_READ_RESULT

This enum holds the return results for EOS_PlayerDataStorage_OnReadFileDataCallback callbacks to return.

<br>

|Member|Description|
|----|----|
|`CONTINUE_READING`|Signifies the data was read successfully, and we should continue to the next chunk if possible|
|`FAIL_REQUEST`|Signifies there was a failure reading the data, and the request should end|
|`CANCEL_REQUEST`|Signifies the request should be canceled, but not due to an error|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EOS_PLAYER_DATA_STORAGE_WRITE_RESULT

This enum holds the return results for EOS_PlayerDataStorage_OnWriteFileDataCallback callbacks to return.

<br>

|Member|Description|
|----|----|
|`CONTINUE_WRITING`|Signifies the data was written successfully, and we should write the data the file|
|`COMPLETE_REQUEST`|Signifies all data has now been written successfully, and we should upload the data to the cloud|
|`FAIL_REQUEST`|Signifies there was a failure writing the data, and the request should end|
|`CANCEL_REQUEST`|Signifies the request should be canceled, but not due to an error|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayerFileMetadata

The player file metadata is represented by a struct and contains metadata information for a specific player file.

This struct is referenced by the following functions:

* [eos_player_data_storage_copy_file_metadata_at_index](player_data_storage#eos_player_data_storage_copy_file_metadata_at_index)
* [eos_player_data_storage_copy_file_metadata_by_filename](player_data_storage#eos_player_data_storage_copy_file_metadata_by_filename)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status of the request|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status value|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file's name|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total size of the file in bytes (includes the file header in addition to the file contents)|
|md5_hash|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The MD5 Hash of the entire file (including additional file header), in hex digits|
|size_unencrypted|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of data (payload) in file in unencrypted (original) form.|
|last_modified_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The POSIX timestamp when the file was saved last time.|

<br>