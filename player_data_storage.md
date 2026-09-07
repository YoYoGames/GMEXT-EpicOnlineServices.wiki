<a id="top"></a>

# **Player Data Storage**

**Epic Online Services Interface:** [Player Data Storage Interface](https://dev.epicgames.com/docs/game-services/eos-player-data-storage-interface)

The Player Data Storage Interface lets you store and retrieve per-player binary files in the cloud, so a player's save data and settings follow them between devices. Files are read from and written to a local path on disk - the extension streams the transfer itself, so you never handle the raw bytes directly in GML.

> [!NOTE]
>
>  Reading/writing files requires an **Encryption Key** to be configured in the extension's Extension Options. See [Extension Options](extension_options).

## Functions

Provided functions:

* [eos_playerdatastorage_query_file](player_data_storage#eos_playerdatastorage_query_file)
* [eos_playerdatastorage_query_file_list](player_data_storage#eos_playerdatastorage_query_file_list)
* [eos_playerdatastorage_get_file_metadata_count](player_data_storage#eos_playerdatastorage_get_file_metadata_count)
* [eos_playerdatastorage_copy_file_metadata_at_index](player_data_storage#eos_playerdatastorage_copy_file_metadata_at_index)
* [eos_playerdatastorage_copy_file_metadata_by_filename](player_data_storage#eos_playerdatastorage_copy_file_metadata_by_filename)
* [eos_playerdatastorage_duplicate_file](player_data_storage#eos_playerdatastorage_duplicate_file)
* [eos_playerdatastorage_delete_file](player_data_storage#eos_playerdatastorage_delete_file)
* [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file)
* [eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file)
* [eos_playerdatastorage_file_transfer_request_cancel_request](player_data_storage#eos_playerdatastorage_file_transfer_request_cancel_request)
* [eos_playerdatastorage_delete_cache](player_data_storage#eos_playerdatastorage_delete_cache)

## Structs

These are the structs used by this API:

* [EpicPlayerDataStorageFileMetadata](player_data_storage#epicplayerdatastoragefilemetadata)
* [EpicPlayerDataStorageQueryFileCallbackInfo](player_data_storage#epicplayerdatastoragequeryfilecallbackinfo)
* [EpicPlayerDataStorageQueryFileListCallbackInfo](player_data_storage#epicplayerdatastoragequeryfilelistcallbackinfo)
* [EpicPlayerDataStorageDuplicateFileCallbackInfo](player_data_storage#epicplayerdatastorageduplicatefilecallbackinfo)
* [EpicPlayerDataStorageDeleteFileCallbackInfo](player_data_storage#epicplayerdatastoragedeletefilecallbackinfo)
* [EpicPlayerDataStorageReadFileCallbackInfo](player_data_storage#epicplayerdatastoragereadfilecallbackinfo)
* [EpicPlayerDataStorageWriteFileCallbackInfo](player_data_storage#epicplayerdatastoragewritefilecallbackinfo)
* [EpicPlayerDataStorageReadFileProgressCallbackInfo](player_data_storage#epicplayerdatastoragereadfileprogresscallbackinfo)
* [EpicPlayerDataStorageWriteFileProgressCallbackInfo](player_data_storage#epicplayerdatastoragewritefileprogresscallbackinfo)
* [EpicPlayerDataStorageDeleteCacheCallbackInfo](player_data_storage#epicplayerdatastoragedeletecachecallbackinfo)

## Constants

These are the constants used by this API:

* [EpicPlayerDataStorageReadResult](player_data_storage#epicplayerdatastoragereadresult)
* [EpicPlayerDataStorageWriteResult](player_data_storage#epicplayerdatastoragewriteresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_query_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_QueryFile](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-query-file)

Requests the metadata for a specific file in the requesting user's player data storage, updating the local metadata cache with the results. This does not download the file's contents - call [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file) for that once you know the file exists via [eos_playerdatastorage_copy_file_metadata_by_filename](player_data_storage#eos_playerdatastorage_copy_file_metadata_by_filename).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_query_file(local_user_id, filename, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the file to query.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to query.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call once the request completes. See the `callback` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once, when the query completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageQueryFileCallbackInfo](player_data_storage#epicplayerdatastoragequeryfilecallbackinfo)||

<br>

**Example:**

```gml
eos_playerdatastorage_query_file(local_user_id, "save1.dat", function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        var _meta = eos_playerdatastorage_copy_file_metadata_by_filename(local_user_id, "save1.dat");
        show_debug_message($"save1.dat is {_meta.file_size_bytes} bytes");
    }
});
```
The above code queries a single file's metadata, then reads it back out of the local cache once the query succeeds.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_query_file_list

**Epic Online Services Function:** [EOS_PlayerDataStorage_QueryFileList](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-query-file-list)

Requests the metadata for every file the local user has stored in player data storage, updating the local metadata cache. Use [eos_playerdatastorage_get_file_metadata_count](player_data_storage#eos_playerdatastorage_get_file_metadata_count) and [eos_playerdatastorage_copy_file_metadata_at_index](player_data_storage#eos_playerdatastorage_copy_file_metadata_at_index) to read the results once the callback fires.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_query_file_list(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose file list to query.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call once the request completes. See the `callback` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once, when the query completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageQueryFileListCallbackInfo](player_data_storage#epicplayerdatastoragequeryfilelistcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_get_file_metadata_count

**Epic Online Services Function:** [EOS_PlayerDataStorage_GetFileMetadataCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-get-file-metadata-count)

Gets the number of files with cached metadata for the given user, following the most recent [eos_playerdatastorage_query_file](player_data_storage#eos_playerdatastorage_query_file)/[eos_playerdatastorage_query_file_list](player_data_storage#eos_playerdatastorage_query_file_list) call. Returns `0` if the user is invalid or nothing has been queried yet.

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_get_file_metadata_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose cached file count to check.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_copy_file_metadata_at_index

**Epic Online Services Function:** [EOS_PlayerDataStorage_CopyFileMetadataAtIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-copy-file-metadata-at-index)

Fetches a locally cached metadata struct for a file, by index. `index` must be less than the value returned by [eos_playerdatastorage_get_file_metadata_count](player_data_storage#eos_playerdatastorage_get_file_metadata_count).

> [!NOTE]
>
>  This reads from the local cache populated by the last query call - it does not talk to the backend.

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_copy_file_metadata_at_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the cached file list.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the cached file list, from `0` to [eos_playerdatastorage_get_file_metadata_count](player_data_storage#eos_playerdatastorage_get_file_metadata_count) - 1.|

<br>

**Returns:**

> [EpicPlayerDataStorageFileMetadata](player_data_storage#epicplayerdatastoragefilemetadata)

> [!NOTE]
>
>  Returns `undefined` if `index` is out of range or the underlying SDK call fails - check [eos_api_last_error](general#eos_api_last_error) for details.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_copy_file_metadata_by_filename

**Epic Online Services Function:** [EOS_PlayerDataStorage_CopyFileMetadataByFilename](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-copy-file-metadata-by-filename)

Fetches a locally cached metadata struct for a file, by filename.

> [!NOTE]
>
>  This reads from the local cache populated by the last query call - it does not talk to the backend.

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_copy_file_metadata_by_filename(local_user_id, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the cached file.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to look up.|

<br>

**Returns:**

> [EpicPlayerDataStorageFileMetadata](player_data_storage#epicplayerdatastoragefilemetadata)

> [!NOTE]
>
>  Returns `undefined` if this filename has no cached metadata (nothing has been queried for it yet) - check [eos_api_last_error](general#eos_api_last_error) for details.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_duplicate_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_DuplicateFile](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-duplicate-file)

Copies an existing file already stored in player data storage to a new file, without needing to download and re-upload its contents yourself.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_duplicate_file(local_user_id, source_filename, destination_filename, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns both files.|
|source_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the existing file to copy from.|
|destination_filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the new file to create.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call once the request completes. See the `callback` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once, when the duplicate operation completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageDuplicateFileCallbackInfo](player_data_storage#epicplayerdatastorageduplicatefilecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_delete_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_DeleteFile](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-delete-file)

Deletes an existing file from the requesting user's player data storage.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_delete_file(local_user_id, filename, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the file.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to delete.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call once the request completes. See the `callback` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once, when the delete operation completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageDeleteFileCallbackInfo](player_data_storage#epicplayerdatastoragedeletefilecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_read_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_ReadFile](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-read-file)

Downloads a file from player data storage straight to a local path on disk, streaming it in chunks rather than buffering the whole thing in memory.

> [!NOTE]
>
>  `output_path` is a real filesystem path, not a GML buffer - the extension writes the downloaded bytes to disk itself. Load the file back into your game with GML's own file functions once the `callback` fires with `EpicResult.Success`.

> [!WARNING]
>
>  If the transfer fails or is cancelled part-way through, the extension removes the partially-written file at `output_path` rather than leaving a corrupt fragment behind - it will never silently replace a previously-good file at that path with a broken one.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_read_file(local_user_id, filename, output_path, callback=undefined, progress_callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who owns the file.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to read.|
|output_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Local filesystem path the downloaded file is written to.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call once the download completes (success or failure). See the `callback` event below.|
|progress_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call repeatedly while the download is in progress. See the `Callback - progress` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once, when the download finishes or fails.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageReadFileCallbackInfo](player_data_storage#epicplayerdatastoragereadfilecallbackinfo)||

<br>

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) - progress

Called zero or more times while the download is in progress, before the `callback` event fires.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageReadFileProgressCallbackInfo](player_data_storage#epicplayerdatastoragereadfileprogresscallbackinfo)||

<br>

**Example:**

```gml
eos_playerdatastorage_read_file(local_user_id, "save1.dat", working_directory + "save1.dat",
function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message("save1.dat downloaded");
    }
},
function(_progress)
{
    show_debug_message($"{_progress.bytes_transferred} / {_progress.total_file_size_bytes} bytes");
});
```
The above code downloads `save1.dat` to the game's working directory, printing progress as it comes in.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_write_file

**Epic Online Services Function:** [EOS_PlayerDataStorage_WriteFile](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-write-file)

Uploads a local file on disk to player data storage, streaming it in chunks.

> [!NOTE]
>
>  `input_path` is a real filesystem path, not a GML buffer - the extension reads the file itself before uploading. An empty or unreadable `input_path` fails immediately ([eos_api_last_error](general#eos_api_last_error) is set) without starting a transfer or firing `callback`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_write_file(local_user_id, filename, input_path, callback=undefined, progress_callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who will own the file.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name to give the file in player data storage.|
|input_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Local filesystem path of the file to upload.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call once the upload completes (success or failure). See the `callback` event below.|
|progress_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call repeatedly while the upload is in progress. See the `Callback - progress` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once, when the upload finishes or fails.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageWriteFileCallbackInfo](player_data_storage#epicplayerdatastoragewritefilecallbackinfo)||

<br>

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) - progress

Called zero or more times while the upload is in progress, before the `callback` event fires.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageWriteFileProgressCallbackInfo](player_data_storage#epicplayerdatastoragewritefileprogresscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_file_transfer_request_cancel_request

**Epic Online Services Function:** [EOS_PlayerDataStorageFileTransferRequest_CancelRequest](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-file-transfer-request-cancel-request)

Cancels an in-progress [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file) or [eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file) transfer for the given filename. The transfer's `callback` will still fire, reporting a non-success result code.

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_file_transfer_request_cancel_request(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filename of the transfer to cancel, as passed to [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file)/[eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file).<br><br>> [!NOTE]<br>><br>>  Fails silently (sets [eos_api_last_error](general#eos_api_last_error)) if there is no active transfer for this filename.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_playerdatastorage_delete_cache

**Epic Online Services Function:** [EOS_PlayerDataStorage_DeleteCache](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-player-data-storage-delete-cache)

Removes previously cached data for a given user from the local filesystem cache used internally by the SDK. This does not touch the copies stored on Epic's backend.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_playerdatastorage_delete_cache(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose local cache to clear.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|A function to call once the request completes. See the `callback` event below.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once, when the cache-clear operation completes.

|Key|Type|Description|
|----|----|----|
|result|[EpicPlayerDataStorageDeleteCacheCallbackInfo](player_data_storage#epicplayerdatastoragedeletecachecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageReadResult

**Epic Online Services Enum:** [EOS_PlayerDataStorage_EReadResult](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-player-data-storage-e-read-result) - describes how a single chunk of a file read completed, at the SDK level.

> [!NOTE]
>
>  This extension handles read-chunk streaming to disk internally (see [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file)) - this constant isn't currently surfaced through any GML function or callback parameter, it's documented here for completeness against the generated API surface.

<br>

|Member|Description|
|----|----|
|`ContinueReading`|The read operation should continue.|
|`FailRequest`|The read operation should terminate in failure.|
|`CancelRequest`|The read operation should terminate as cancelled.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageWriteResult

**Epic Online Services Enum:** [EOS_PlayerDataStorage_EWriteResult](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-player-data-storage-e-write-result) - describes how a single chunk of a file write completed, at the SDK level.

> [!NOTE]
>
>  This extension handles write-chunk streaming from disk internally (see [eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file)) - this constant isn't currently surfaced through any GML function or callback parameter, it's documented here for completeness against the generated API surface.

<br>

|Member|Description|
|----|----|
|`ContinueWriting`|The write operation should continue.|
|`CompleteRequest`|The write operation should terminate, complete.|
|`FailRequest`|The write operation should terminate in failure.|
|`CancelRequest`|The write operation should terminate as cancelled.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageFileMetadata

Cached metadata for a single file in player data storage, as last reported by [eos_playerdatastorage_query_file](player_data_storage#eos_playerdatastorage_query_file)/[eos_playerdatastorage_query_file_list](player_data_storage#eos_playerdatastorage_query_file_list).

This struct is referenced by the following functions:

* [eos_playerdatastorage_copy_file_metadata_at_index](player_data_storage#eos_playerdatastorage_copy_file_metadata_at_index)
* [eos_playerdatastorage_copy_file_metadata_by_filename](player_data_storage#eos_playerdatastorage_copy_file_metadata_by_filename)

<br>

|Member|Type|Description|
|----|----|----|
|file_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Size, in bytes, of the file as stored (possibly encrypted) in the cloud.|
|md5_hash|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|MD5 hash of the file's contents.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the file.|
|last_modified_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Unix timestamp of the file's last modification.|
|unencrypted_data_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Size, in bytes, of the file's contents once decrypted.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageQueryFileCallbackInfo

Result of a call to [eos_playerdatastorage_query_file](player_data_storage#eos_playerdatastorage_query_file).

This struct is referenced by the following functions:

* [eos_playerdatastorage_query_file](player_data_storage#eos_playerdatastorage_query_file)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the query succeeded; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageQueryFileListCallbackInfo

Result of a call to [eos_playerdatastorage_query_file_list](player_data_storage#eos_playerdatastorage_query_file_list).

This struct is referenced by the following functions:

* [eos_playerdatastorage_query_file_list](player_data_storage#eos_playerdatastorage_query_file_list)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the query succeeded; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|
|file_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of files found, matching what [eos_playerdatastorage_get_file_metadata_count](player_data_storage#eos_playerdatastorage_get_file_metadata_count) will return.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageDuplicateFileCallbackInfo

Result of a call to [eos_playerdatastorage_duplicate_file](player_data_storage#eos_playerdatastorage_duplicate_file).

This struct is referenced by the following functions:

* [eos_playerdatastorage_duplicate_file](player_data_storage#eos_playerdatastorage_duplicate_file)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the duplicate succeeded; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageDeleteFileCallbackInfo

Result of a call to [eos_playerdatastorage_delete_file](player_data_storage#eos_playerdatastorage_delete_file).

This struct is referenced by the following functions:

* [eos_playerdatastorage_delete_file](player_data_storage#eos_playerdatastorage_delete_file)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the delete succeeded; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageReadFileCallbackInfo

Result of a call to [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file).

This struct is referenced by the following functions:

* [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the file downloaded and was written to disk successfully; an error code otherwise (including if the local write failed or the transfer was cancelled).|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file that was being downloaded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageWriteFileCallbackInfo

Result of a call to [eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file).

This struct is referenced by the following functions:

* [eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the file uploaded successfully; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file that was being uploaded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageReadFileProgressCallbackInfo

Progress update for an in-flight [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file) download.

This struct is referenced by the following functions:

* [eos_playerdatastorage_read_file](player_data_storage#eos_playerdatastorage_read_file)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file being downloaded.|
|bytes_transferred|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of bytes downloaded so far.|
|total_file_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total size of the file being downloaded, in bytes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageWriteFileProgressCallbackInfo

Progress update for an in-flight [eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file) upload.

This struct is referenced by the following functions:

* [eos_playerdatastorage_write_file](player_data_storage#eos_playerdatastorage_write_file)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user who made the request.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file being uploaded.|
|bytes_transferred|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of bytes uploaded so far.|
|total_file_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total size of the file being uploaded, in bytes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerDataStorageDeleteCacheCallbackInfo

Result of a call to [eos_playerdatastorage_delete_cache](player_data_storage#eos_playerdatastorage_delete_cache).

This struct is referenced by the following functions:

* [eos_playerdatastorage_delete_cache](player_data_storage#eos_playerdatastorage_delete_cache)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the cache was cleared successfully; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user whose cache was cleared.|

<br>


---
