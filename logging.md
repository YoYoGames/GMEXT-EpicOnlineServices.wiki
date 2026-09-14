<a id="top"></a>

# **Logging**

**Epic Online Services Interface:** [Logging Interface](https://dev.epicgames.com/docs/api-ref/enums/eos-e-log-category)

Routes the SDK's own diagnostic log output to a GML callback, and controls how verbose each category
is. This is independent of the extension's own **Log Level** build option (see
[Extension Options](extension_options)), which only affects the extension's own startup diagnostics.

## Functions

Provided functions:

* [eos_logging_set_callback](logging#eos_logging_set_callback)
* [eos_logging_clear_callback](logging#eos_logging_clear_callback)
* [eos_logging_set_log_level](logging#eos_logging_set_log_level)

## Structs

These are the structs used by this API:

* [EpicLoggingMessage](logging#epicloggingmessage)

## Constants

These are the constants used by this API:

* [EpicLogLevel](logging#epicloglevel)
* [EpicLogCategory](logging#epiclogcategory)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_logging_set_callback

**Epic Online Services Function:** [EOS_Logging_SetCallback](https://dev.epicgames.com/docs/api-ref/functions/eos-logging-set-callback)

Registers a callback to receive every log message the SDK produces, across all categories. Call
[eos_logging_set_log_level](logging#eos_logging_set_log_level) to control which categories/levels actually reach it.

> [!NOTE]
>
>  Call this **after** [eos_api_initialize](general#eos_api_initialize). The SDK rejects it before initialisation
> (and after [eos_api_shutdown](general#eos_api_shutdown)) with `EpicResult.NotConfigured`; because this function returns
> nothing, that rejection is only visible through [eos_api_last_error](general#eos_api_last_error) and the symptom is simply
> that no messages ever arrive.

> [!WARNING]
>
>  Unlike every other callback in this extension, this one is NOT guaranteed to fire on the
> main thread during [eos_platform_tick](platform#eos_platform_tick) - the SDK can invoke it from an internal worker
> thread. Do not touch instances, rooms, or any other main-thread-only GML state directly from this
> callback; buffer the message (e.g. into a ds_queue) and drain it from a Step event instead.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_logging_set_callback(callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for every log message.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called once per log message.

|Key|Type|Description|
|----|----|----|
|message|[EpicLoggingMessage](logging#epicloggingmessage)|The log message.|

<br>

**Example:**

```gml
eos_api_initialize("MyGame", "1.0");

eos_logging_set_callback(function(_message)
{
    show_debug_message($"[{_message.category}] {_message.message}");
});
eos_logging_set_log_level(EpicLogCategory.AllCategories, EpicLogLevel.Verbose);
```
The above registers the callback once the SDK is initialised and raises every category to `Verbose`, which
is the level that shows each backend request and its result - the first thing to capture when a call never
seems to complete.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_logging_clear_callback

**Epic Online Services Function:** [EOS_Logging_SetCallback](https://dev.epicgames.com/docs/api-ref/functions/eos-logging-set-callback)

Unregisters the callback set by [eos_logging_set_callback](logging#eos_logging_set_callback). Safe to call even if no callback
is currently registered.

<br>

**Syntax:**

> ```gml
> eos_logging_clear_callback()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_logging_set_log_level

**Epic Online Services Function:** [EOS_Logging_SetLogLevel](https://dev.epicgames.com/docs/api-ref/functions/eos-logging-set-log-level)

Sets the logging level for a specific logging category (or every category at once).

> [!NOTE]
>
>  By default all log categories are set to callback for Warning, Error, and Fatal.

> [!NOTE]
>
>  Call this **after** [eos_api_initialize](general#eos_api_initialize); before it (and after
> [eos_api_shutdown](general#eos_api_shutdown)) the SDK returns `EpicResult.NotConfigured` and the level is not changed.

<br>

**Syntax:**

> ```gml
> eos_logging_set_log_level(log_category, log_level)
> ```

|Argument|Type|Description|
|----|----|----|
|log_category|[EpicLogCategory](logging#epiclogcategory)|The category to configure. Use `EpicLogCategory.AllCategories` to configure every category at once.|
|log_level|[EpicLogLevel](logging#epicloglevel)|The verbosity level to use for that category.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
eos_logging_set_log_level(EpicLogCategory.AllCategories, EpicLogLevel.Off);
```
The above turns off logging for every category.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLogLevel

**Epic Online Services Enum:** [EOS_ELogLevel](https://dev.epicgames.com/docs/api-ref/enums/eos-e-log-level)

The verbosity levels usable with [eos_logging_set_log_level](logging#eos_logging_set_log_level). A log message is only sent to
the [eos_logging_set_callback](logging#eos_logging_set_callback) callback if its own level is less than or equal to the
configured level for its category.

These constants are referenced by the following functions:

* [eos_logging_set_log_level](logging#eos_logging_set_log_level)

These constants are referenced by the following structs:

* [EpicLoggingMessage](logging#epicloggingmessage)

<br>

|Member|Description|
|----|----|
|`Off`|No log messages.|
|`Fatal`|Fatal errors only.|
|`Error`|Errors and above.|
|`Warning`|Warnings and above.|
|`Info`|Informational messages and above.|
|`Verbose`|Verbose messages and above.|
|`VeryVerbose`|Every log message.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLogCategory

**Epic Online Services Enum:** [EOS_ELogCategory](https://dev.epicgames.com/docs/api-ref/enums/eos-e-log-category)

The logging categories usable with [eos_logging_set_log_level](logging#eos_logging_set_log_level).

These constants are referenced by the following functions:

* [eos_logging_set_log_level](logging#eos_logging_set_log_level)

<br>

|Member|Description|
|----|----|
|`Core`|Low-level logs unrelated to a specific service.|
|`Auth`|Logs related to the Auth service.|
|`Friends`|Logs related to the Friends service.|
|`Presence`|Logs related to the Presence service.|
|`UserInfo`|Logs related to the UserInfo service.|
|`HttpSerialization`|Logs related to HTTP serialization.|
|`Ecom`|Logs related to the Ecommerce service.|
|`P2P`|Logs related to the P2P service.|
|`Sessions`|Logs related to the Sessions service.|
|`RateLimiter`|Logs related to rate limiting.|
|`PlayerDataStorage`|Logs related to the PlayerDataStorage service.|
|`Analytics`|Logs related to SDK analytics.|
|`Messaging`|Logs related to the messaging service.|
|`Connect`|Logs related to the Connect service.|
|`Overlay`|Logs related to the overlay.|
|`Achievements`|Logs related to the Achievements service.|
|`Stats`|Logs related to the Stats service.|
|`UI`|Logs related to the UI service.|
|`Lobby`|Logs related to the Lobby service.|
|`Leaderboards`|Logs related to the Leaderboards service.|
|`Keychain`|Logs related to an internal Keychain feature the auth interfaces use.|
|`IntegratedPlatform`|Logs related to the Integrated Platform service.|
|`TitleStorage`|Logs related to the Title Storage service.|
|`Mods`|Logs related to the Mods service.|
|`AntiCheat`|Logs related to the Anti-Cheat service.|
|`Reports`|Logs related to the Reports client.|
|`Sanctions`|Logs related to the Sanctions service.|
|`ProgressionSnapshots`|Logs related to the Progression Snapshot service.|
|`KWS`|Logs related to the Kids Web Services integration.|
|`RTC`|Logs related to the RTC API.|
|`RTCAdmin`|Logs related to the RTC Admin API.|
|`CustomInvites`|Logs related to the Custom Invites API.|
|`AllCategories`|Not a real category - configures every category at once when passed to [eos_logging_set_log_level](logging#eos_logging_set_log_level).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicLoggingMessage

A single log message, passed to the [eos_logging_set_callback](logging#eos_logging_set_callback) callback.

This struct is referenced by the following functions:

* [eos_logging_set_callback](logging#eos_logging_set_callback)

<br>

|Member|Type|Description|
|----|----|----|
|category|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The category this message belongs to (matches a name in [EpicLogCategory](logging#epiclogcategory), as text).|
|level|[EpicLogLevel](logging#epicloglevel)|The severity level of this message.|
|message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The log message text.|

<br>


---
