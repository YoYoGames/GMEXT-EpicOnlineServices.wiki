<a id="top"></a>

# **Title Storage**

**Epic Online Services Interface:** [Title Storage Interface](https://dev.epicgames.com/docs/game-services/eos-title-storage-interface)

The Title Storage Interface lets you download developer-managed files (patch notes, remote config, DLC manifests, and similar title-wide content) that you upload through the Dev Portal. Unlike [Player Data Storage](player_data_storage), this storage is read-only from the game's side and isn't tied to a specific player. Files are downloaded straight to a local path on disk - the extension streams the transfer itself, so you never handle the raw bytes directly in GML.

> [!NOTE]
>
>  `local_user_id` may be passed as an empty string `""` on every function in this module - Title Storage content isn't per-player. Supplying a real Product User ID lets the SDK apply any per-user entitlement checks configured for tagged premium content; leave it empty otherwise.

> [!NOTE]
>
>  Reading files requires an **Encryption Key** to be configured in the extension's Extension Options. See [Extension Options](extension_options).

## Functions

Provided functions:

* [eos_titlestorage_query_file](title_storage#eos_titlestorage_query_file)
* [eos_titlestorage_query_file_list](title_storage#eos_titlestorage_query_file_list)
* [eos_titlestorage_get_file_metadata_count](title_storage#eos_titlestorage_get_file_metadata_count)
* [eos_titlestorage_copy_file_metadata_at_index](title_storage#eos_titlestorage_copy_file_metadata_at_index)
* [eos_titlestorage_copy_file_metadata_by_filename](title_storage#eos_titlestorage_copy_file_metadata_by_filename)
* [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file)
* [eos_titlestorage_file_transfer_request_cancel_request](title_storage#eos_titlestorage_file_transfer_request_cancel_request)
* [eos_titlestorage_delete_cache](title_storage#eos_titlestorage_delete_cache)

## Structs

These are the structs used by this API:

* [EpicTitleStorageFileMetadata](title_storage#epictitlestoragefilemetadata)
* [EpicTitleStorageQueryFileCallbackInfo](title_storage#epictitlestoragequeryfilecallbackinfo)
* [EpicTitleStorageQueryFileListCallbackInfo](title_storage#epictitlestoragequeryfilelistcallbackinfo)
* [EpicTitleStorageReadFileCallbackInfo](title_storage#epictitlestoragereadfilecallbackinfo)
* [EpicTitleStorageReadFileProgressCallbackInfo](title_storage#epictitlestoragereadfileprogresscallbackinfo)
* [EpicTitleStorageDeleteCacheCallbackInfo](title_storage#epictitlestoragedeletecachecallbackinfo)

## Constants

These are the constants used by this API:

* [EpicTitleStorageReadResult](title_storage#epictitlestoragereadresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_query_file

**Epic Online Services Function:** [EOS_TitleStorage_QueryFile](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-query-file)

Requests the metadata for a specific file in title storage, updating the local metadata cache with the results. This does not download the file's contents - call [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file) for that.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_titlestorage_query_file(local_user_id, filename, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request. May be `""` - see the `local_user_id` note on [Title Storage](title_storage).|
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
|result|[EpicTitleStorageQueryFileCallbackInfo](title_storage#epictitlestoragequeryfilecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_query_file_list

**Epic Online Services Function:** [EOS_TitleStorage_QueryFileList](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-query-file-list)

Requests the metadata for every file in title storage tagged with any of the given tags, updating the local metadata cache. Use [eos_titlestorage_get_file_metadata_count](title_storage#eos_titlestorage_get_file_metadata_count) and [eos_titlestorage_copy_file_metadata_at_index](title_storage#eos_titlestorage_copy_file_metadata_at_index) to read the results once the callback fires.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_titlestorage_query_file_list(local_user_id, tags, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request. May be `""` - see the `local_user_id` note on [Title Storage](title_storage).|
|tags|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Tags previously assigned to files in the Dev Portal, used to filter which files are returned. Pass an empty array to match every file.|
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
|result|[EpicTitleStorageQueryFileListCallbackInfo](title_storage#epictitlestoragequeryfilelistcallbackinfo)||

<br>

**Example:**

```gml
eos_titlestorage_query_file_list(local_user_id, ["patch-notes"], function(_result)
{
    if (_result.result_code == EpicResult.Success)
    {
        show_debug_message($"{_result.file_count} title storage file(s) found");
    }
});
```
The above code queries every title storage file tagged `"patch-notes"`.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_get_file_metadata_count

**Epic Online Services Function:** [EOS_TitleStorage_GetFileMetadataCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-get-file-metadata-count)

Gets the number of files with cached metadata, following the most recent [eos_titlestorage_query_file](title_storage#eos_titlestorage_query_file)/[eos_titlestorage_query_file_list](title_storage#eos_titlestorage_query_file_list) call. Returns `0` if nothing has been queried yet.

<br>

**Syntax:**

> ```gml
> eos_titlestorage_get_file_metadata_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request. May be `""` - see the `local_user_id` note on [Title Storage](title_storage).|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_copy_file_metadata_at_index

**Epic Online Services Function:** [EOS_TitleStorage_CopyFileMetadataAtIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-copy-file-metadata-at-index)

Fetches a locally cached metadata struct for a file, by index. `index` must be less than the value returned by [eos_titlestorage_get_file_metadata_count](title_storage#eos_titlestorage_get_file_metadata_count).

> [!NOTE]
>
>  This reads from the local cache populated by the last query call - it does not talk to the backend.

<br>

**Syntax:**

> ```gml
> eos_titlestorage_copy_file_metadata_at_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request. May be `""` - see the `local_user_id` note on [Title Storage](title_storage).|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the cached file list, from `0` to [eos_titlestorage_get_file_metadata_count](title_storage#eos_titlestorage_get_file_metadata_count) - 1.|

<br>

**Returns:**

> [EpicTitleStorageFileMetadata](title_storage#epictitlestoragefilemetadata)

> [!NOTE]
>
>  Returns `undefined` if `index` is out of range or the underlying SDK call fails - check [eos_api_last_error](general#eos_api_last_error) for details.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_copy_file_metadata_by_filename

**Epic Online Services Function:** [EOS_TitleStorage_CopyFileMetadataByFilename](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-copy-file-metadata-by-filename)

Fetches a locally cached metadata struct for a file, by filename.

> [!NOTE]
>
>  This reads from the local cache populated by the last query call - it does not talk to the backend.

<br>

**Syntax:**

> ```gml
> eos_titlestorage_copy_file_metadata_by_filename(local_user_id, filename)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request. May be `""` - see the `local_user_id` note on [Title Storage](title_storage).|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file to look up.|

<br>

**Returns:**

> [EpicTitleStorageFileMetadata](title_storage#epictitlestoragefilemetadata)

> [!NOTE]
>
>  Returns `undefined` if this filename has no cached metadata (nothing has been queried for it yet) - check [eos_api_last_error](general#eos_api_last_error) for details.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_read_file

**Epic Online Services Function:** [EOS_TitleStorage_ReadFile](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-read-file)

Downloads a file from title storage straight to a local path on disk, streaming it in chunks rather than buffering the whole thing in memory.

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
> eos_titlestorage_read_file(local_user_id, filename, output_path, callback=undefined, progress_callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request. May be `""` - see the `local_user_id` note on [Title Storage](title_storage).|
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
|result|[EpicTitleStorageReadFileCallbackInfo](title_storage#epictitlestoragereadfilecallbackinfo)||

<br>

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) - progress

Called zero or more times while the download is in progress, before the `callback` event fires.

|Key|Type|Description|
|----|----|----|
|result|[EpicTitleStorageReadFileProgressCallbackInfo](title_storage#epictitlestoragereadfileprogresscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_file_transfer_request_cancel_request

**Epic Online Services Function:** [EOS_TitleStorageFileTransferRequest_CancelRequest](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-file-transfer-request-cancel-request)

Cancels an in-progress [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file) transfer for the given filename. The transfer's `callback` will still fire, reporting a non-success result code.

<br>

**Syntax:**

> ```gml
> eos_titlestorage_file_transfer_request_cancel_request(filename)
> ```

|Argument|Type|Description|
|----|----|----|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The filename of the transfer to cancel, as passed to [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file).<br><br>> [!NOTE]<br>><br>>  Fails silently (sets [eos_api_last_error](general#eos_api_last_error)) if there is no active transfer for this filename.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_titlestorage_delete_cache

**Epic Online Services Function:** [EOS_TitleStorage_DeleteCache](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-title-storage-delete-cache)

Removes previously cached data for a given user from the local filesystem cache used internally by the SDK. This does not touch the copies stored on Epic's backend.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_titlestorage_delete_cache(local_user_id, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user making the request. May be `""` - see the `local_user_id` note on [Title Storage](title_storage).|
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
|result|[EpicTitleStorageDeleteCacheCallbackInfo](title_storage#epictitlestoragedeletecachecallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicTitleStorageReadResult

**Epic Online Services Enum:** [EOS_TitleStorage_EReadResult](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-title-storage-e-read-result) - describes how a single chunk of a file read completed, at the SDK level.

> [!NOTE]
>
>  This extension handles read-chunk streaming to disk internally (see [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file)) - this constant isn't currently surfaced through any GML function or callback parameter, it's documented here for completeness against the generated API surface.

<br>

|Member|Description|
|----|----|
|`ContinueReading`|The read operation should continue.|
|`FailRequest`|The read operation should terminate in failure.|
|`CancelRequest`|The read operation should terminate as cancelled.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicTitleStorageFileMetadata

Cached metadata for a single file in title storage, as last reported by [eos_titlestorage_query_file](title_storage#eos_titlestorage_query_file)/[eos_titlestorage_query_file_list](title_storage#eos_titlestorage_query_file_list).

This struct is referenced by the following functions:

* [eos_titlestorage_copy_file_metadata_at_index](title_storage#eos_titlestorage_copy_file_metadata_at_index)
* [eos_titlestorage_copy_file_metadata_by_filename](title_storage#eos_titlestorage_copy_file_metadata_by_filename)

<br>

|Member|Type|Description|
|----|----|----|
|file_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Size, in bytes, of the file as stored (possibly encrypted) in the cloud.|
|md5_hash|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|MD5 hash of the file's contents.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the file.|
|unencrypted_data_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Size, in bytes, of the file's contents once decrypted.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicTitleStorageQueryFileCallbackInfo

Result of a call to [eos_titlestorage_query_file](title_storage#eos_titlestorage_query_file).

This struct is referenced by the following functions:

* [eos_titlestorage_query_file](title_storage#eos_titlestorage_query_file)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the query succeeded; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that made the request.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicTitleStorageQueryFileListCallbackInfo

Result of a call to [eos_titlestorage_query_file_list](title_storage#eos_titlestorage_query_file_list).

This struct is referenced by the following functions:

* [eos_titlestorage_query_file_list](title_storage#eos_titlestorage_query_file_list)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the query succeeded; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that made the request.|
|file_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of files found, matching what [eos_titlestorage_get_file_metadata_count](title_storage#eos_titlestorage_get_file_metadata_count) will return.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicTitleStorageReadFileCallbackInfo

Result of a call to [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file).

This struct is referenced by the following functions:

* [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the file downloaded and was written to disk successfully; an error code otherwise (including if the local write failed or the transfer was cancelled).|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that made the request.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file that was being downloaded.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicTitleStorageReadFileProgressCallbackInfo

Progress update for an in-flight [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file) download.

This struct is referenced by the following functions:

* [eos_titlestorage_read_file](title_storage#eos_titlestorage_read_file)

<br>

|Member|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID that made the request.|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the file being downloaded.|
|bytes_transferred|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Number of bytes downloaded so far.|
|total_file_size_bytes|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Total size of the file being downloaded, in bytes.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicTitleStorageDeleteCacheCallbackInfo

Result of a call to [eos_titlestorage_delete_cache](title_storage#eos_titlestorage_delete_cache).

This struct is referenced by the following functions:

* [eos_titlestorage_delete_cache](title_storage#eos_titlestorage_delete_cache)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` if the cache was cleared successfully; an error code otherwise.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID whose cache was cleared.|

<br>


---
