<a id="top"></a>

# **Title Storage**

**Epic Online Services Interface:** [Title Storage Interface](https://dev.epicgames.com/docs/game-services/title-storage)

The [Title Storage Interface](https://dev.epicgames.com/docs/game-services/title-storage) enables developers using **Epic Online Services** (EOS) to retrieve encrypted data from cloud servers. Data that you store through this interface is accessible to any user on any device where they can log in. While similar to the [Player Data Storage](player_data_storage), this interface is specialised to handle game-specific data rather than user-specific data, and can provide different versions of files based on the user's platform, region, or other conditions.

## Functions

These functions are provided for handling title storage:

* [eos_title_storage_copy_file_metadata_at_index](title_storage#eos_title_storage_copy_file_metadata_at_index)
* [eos_title_storage_copy_file_metadata_by_filename](title_storage#eos_title_storage_copy_file_metadata_by_filename)
* [eos_title_storage_delete_cache](title_storage#eos_title_storage_delete_cache)
* [eos_title_storage_get_file_metadata_count](title_storage#eos_title_storage_get_file_metadata_count)
* [eos_title_storage_query_file](title_storage#eos_title_storage_query_file)
* [eos_title_storage_query_file_list](title_storage#eos_title_storage_query_file_list)
* [eos_title_storage_read_file](title_storage#eos_title_storage_read_file)
* [eos_title_storage_file_transfer_request_cancel_request](title_storage#eos_title_storage_file_transfer_request_cancel_request)

## Structs

These are the structures used by this API:

* [TitleFileMetadata](title_storage#titlefilemetadata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_title_storage_copy_file_metadata_at_index

**Epic Online Services Function:** [EOS_TitleStorage_CopyFileMetadataAtIndex](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_CopyFileMetadataAtIndex/index.html)

This function gets the cached copy of a file's metadata by index. The metadata will be for the last retrieved version.

> [!NOTE]
>
>  Requires a previous call to [eos_title_storage_query_file_list](title_storage#eos_title_storage_query_file_list) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_title_storage_copy_file_metadata_at_index(user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user who is requesting file metadata (optional)|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index to get data for|

<br>

 <br>

<br>

**Returns:**

> [TitleFileMetadata](title_storage#titlefilemetadata)

<br>

**Example:**

```gml
var _count = eos_title_storage_get_file_metadata_count(user_id);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = eos_title_storage_copy_file_metadata_at_index(user_id, i);
    var _filename = _struct.filename;
}
```
The above code shows an example of how the function should be used. The title file metadata is returned for the provided file index.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_title_storage_copy_file_metadata_by_filename

**Epic Online Services Function:** [EOS_TitleStorage_CopyFileMetadataByFilename](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_CopyFileMetadataByFilename/index.html)

This function creates a cached copy of a file's metadata by filename. The metadata will be for the last retrieved or successfully saved version, and will not include any changes that have not completed writing.

> [!NOTE]
>
>  Requires a previous call to [eos_title_storage_query_file_list](title_storage#eos_title_storage_query_file_list) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_title_storage_copy_file_metadata_by_filename(user_id, name)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user who is requesting file metadata (optional)|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file's name to get data for|

<br>

 <br>

<br>

**Returns:**

> [TitleFileMetadata](title_storage#titlefilemetadata)

<br>

**Example:**

```gml
var _struct = eos_title_storage_copy_file_metadata_by_filename(user_id, "TheFile");
if(_struct.status == EOS_RESULT.SUCCESS)
{
    var _filename = _struct.filename;
}
```
The above code shows an example of how the function should be used. The title file metadata is returned for the provided file name.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_title_storage_delete_cache

**Epic Online Services Function:** [EOS_TitleStorage_DeleteCache](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_DeleteCache/index.html)

This function clears previously cached file data. This operation will be done asynchronously. All cached files except those corresponding to the transfers in progress will be removed.

> [!WARNING]
>
>  Use this with care. The cache system generally tries to clear old and unused cached files from time to time. Unnecessarily clearing the cache can degrade performance as the SDK will have to re-download data.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_title_storage_delete_cache(user_id=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user who is deleting his cache (optional)|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_title_storage_delete_cache"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID.|

<br>

**Example:**

```gml
identifier = eos_title_storage_delete_cache(user_id);
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_title_storage_delete_cache")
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

# eos_title_storage_get_file_metadata_count

**Epic Online Services Function:** [EOS_TitleStorage_GetFileMetadataCount](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_GetFileMetadataCount/index.html)

This function gets the count of files we have previously queried information for and files we have previously read from / written to.

> [!NOTE]
>
>  Requires a previous call to [eos_title_storage_query_file_list](title_storage#eos_title_storage_query_file_list) to store values in cache.

<br>

**Syntax:**

> ```gml
> eos_title_storage_get_file_metadata_count(user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user who is requesting file metadata.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
var _count = eos_title_storage_get_file_metadata_count(user_id);
for(var i = 0 ; i < _count ; i ++)
{
    var _struct = eos_title_storage_copy_file_metadata_at_index(user_id, i);
    var _filename = _struct.filename;
}
```
The above code shows an example of how the function should be used. After a successful call to [eos_title_storage_query_file_list](title_storage#eos_title_storage_query_file_list), the function [eos_title_storage_get_file_metadata_count](title_storage#eos_title_storage_get_file_metadata_count) will return the number of entries in the query array which can then be accessed using the [eos_title_storage_copy_file_metadata_at_index](title_storage#eos_title_storage_copy_file_metadata_at_index) function.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_title_storage_query_file

**Epic Online Services Function:** [EOS_TitleStorage_QueryFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_QueryFile/index.html)

This function queries a specific file's metadata, such as file names, size, and a MD5 hash of the data. This is not required before a file may be opened.

Once a file has been queried, its metadata will be available by the [eos_title_storage_copy_file_metadata_at_index](title_storage#eos_title_storage_copy_file_metadata_at_index) and [eos_title_storage_copy_file_metadata_by_filename](title_storage#eos_title_storage_copy_file_metadata_by_filename) functions.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_title_storage_query_file(user_id, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user requesting file metadata|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The requested file's name|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_title_storage_query_file"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_title_storage_query_file(user_id, "myFile.dat");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_title_storage_query_file")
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

# eos_title_storage_query_file_list

**Epic Online Services Function:** [EOS_TitleStorage_QueryFileList](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_QueryFileList/index.html)

This function queries the file metadata, such as file names, size, and a MD5 hash of the data, for all files available for current user based on their settings (such as game role) and tags provided. This is not required before a file can be downloaded by name.

Once the callback has been fired with a successful [EOS_RESULT](general#eos_result), it is possible to call one of the following functions:

* [eos_title_storage_copy_file_metadata_at_index](title_storage#eos_title_storage_copy_file_metadata_at_index)
* [eos_title_storage_copy_file_metadata_by_filename](title_storage#eos_title_storage_copy_file_metadata_by_filename)
* [eos_title_storage_get_file_metadata_count](title_storage#eos_title_storage_get_file_metadata_count)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_title_storage_query_file_list(user_id, tag)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user who requested file metadata|
|tag|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|List of tags to use for lookup, either a [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) (single tag) or an [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of strings (multiple tags)|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_title_storage_query_file_list"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_title_storage_query_file_list(user_id, "Tag1");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_title_storage_query_file_list")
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

# eos_title_storage_read_file

**Epic Online Services Function:** [EOS_TitleStorage_ReadFile](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorage_ReadFile/index.html)

This function retrieves the contents of a specific file, potentially downloading the contents if we do not have a local copy, from the cloud. This request will occur asynchronously, potentially over multiple frames.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_title_storage_read_file(user_id, filename, path)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product User ID of the local user who is reading the requested file|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file name to read; this file must already exist|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Local path where save the file|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_title_storage_read_file"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_title_storage_read_file(user_id, "Preferences.json", "/path/to/save/Preferences.json");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_title_storage_read_file")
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

# eos_title_storage_file_transfer_request_cancel_request

**Epic Online Services Function:** [EOS_TitleStorageFileTransferRequest_CancelRequest](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/TitleStorage/EOS_TitleStorageFileTransferRequest_CancelRequest/index.html)

This function attempts to cancel this file request in progress. This is a best-effort command and is not guaranteed to be successful if the request has completed before this function is called.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_title_storage_file_transfer_request_cancel_request(filename)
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_title_storage_file_transfer_request_cancel_request"`|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|

<br>

**Example:**

```gml
identifier = eos_title_storage_file_transfer_request_cancel_request("myFile.txt");
```
The code sample above saves the identifier that can be used inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if (async_load[? "type"] == "eos_title_storage_file_transfer_request_cancel_request")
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

# TitleFileMetadata

The player file metadata is represented by a struct and contains metadata information for a specific title file.

This struct is referenced by the following functions:

* [eos_title_storage_copy_file_metadata_at_index](title_storage#eos_title_storage_copy_file_metadata_at_index)
* [eos_title_storage_copy_file_metadata_by_filename](title_storage#eos_title_storage_copy_file_metadata_by_filename)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code of the request|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The file's name|
|size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total size of the file in bytes (includes the file header in addition to the file contents)|
|md5_hash|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The MD5 Hash of the entire file (including additional file header), in hex digits|
|size_unencrypted|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The size of data (payload) in file in unencrypted (original) form.|

<br>