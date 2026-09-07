<a id="top"></a>

# **Platform**

**Epic Online Services Interface:** [Platform Interface](https://dev.epicgames.com/docs/game-services/eos-platform-interface)

The [Platform Interface](https://dev.epicgames.com/docs/game-services/eos-platform-interface) sits at
the heart of the Epic Online Services SDK - creating it is what every other module needs before it can
do anything, and [eos_platform_tick](platform#eos_platform_tick) is what actually drives the SDK's network I/O and fires
every callback/notification this extension exposes.

## Functions

These functions are provided for handling platform functionality:

* [eos_platform_is_created](platform#eos_platform_is_created)
* [eos_platform_create](platform#eos_platform_create)
* [eos_platform_release](platform#eos_platform_release)
* [eos_platform_tick](platform#eos_platform_tick)
* [eos_platform_check_for_launcher_and_restart](platform#eos_platform_check_for_launcher_and_restart)
* [eos_platform_set_network_status](platform#eos_platform_set_network_status)
* [eos_platform_get_storage_directory](platform#eos_platform_get_storage_directory)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_platform_is_created

**Epic Online Services Function:** [EOS_Platform_Create](https://dev.epicgames.com/docs/api-ref/functions/eos-platform-create)

Returns whether [eos_platform_create](platform#eos_platform_create) has already succeeded.

<br>

**Syntax:**

> ```gml
> eos_platform_is_created()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_platform_create

**Epic Online Services Function:** [EOS_Platform_Create](https://dev.epicgames.com/docs/api-ref/functions/eos-platform-create)

Creates the Epic Online Services platform handle. Every other module in this extension needs this to
have succeeded first - call it once, right after [eos_api_initialize](general#eos_api_initialize).

The **Product ID**, **Sandbox ID**, **Deployment ID**, **Client Credentials ID**, and **Client
Credentials Secret** extension options are all required and read directly from the extension's own
options (not passed as parameters) - see [Extension Options](extension_options).

> [!NOTE]
>
>  On Android/iOS the extension resolves a writable per-app cache directory itself and ignores
> `cache_directory` - call [eos_platform_get_storage_directory](platform#eos_platform_get_storage_directory) afterwards if you need to know
> which directory ended up being used, on any platform.

<br>

**Syntax:**

> ```gml
> eos_platform_create(cache_directory)
> ```

|Argument|Type|Description|
|----|----|----|
|cache_directory|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Absolute, writable directory the SDK can use for its own cache files.<br>`working_directory` is a common choice on desktop.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
if (eos_api_initialize("MyGame", "1.0.0") == EpicResult.Success)
{
    eos_platform_create(working_directory);
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_platform_release

**Epic Online Services Function:** [EOS_Platform_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-platform-release)

Releases the platform handle created by [eos_platform_create](platform#eos_platform_create). Called automatically by
[eos_api_shutdown](general#eos_api_shutdown) if you haven't called it yourself, so most games don't need to call this
directly.

> [!WARNING]
>
>  Undefined behaviour results from calling this more than once, or from calling any other
> module's functions afterwards.

<br>

**Syntax:**

> ```gml
> eos_platform_release()
> ```

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_platform_tick

**Epic Online Services Function:** [EOS_Platform_Tick](https://dev.epicgames.com/docs/api-ref/functions/eos-platform-tick)

Gives the platform time to do its work - network I/O, and firing every pending completion callback and
notification across every module in this extension. Nothing else in this extension will report
progress or fire a callback unless this is called regularly.

> [!NOTE]
>
>  Call this once per step, for example in the Step event of a persistent controller object.

<br>

**Syntax:**

> ```gml
> eos_platform_tick()
> ```

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
/// Step Event
eos_platform_tick();
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_platform_check_for_launcher_and_restart

**Epic Online Services Function:** [EOS_Platform_CheckForLauncherAndRestart](https://dev.epicgames.com/docs/api-ref/functions/eos-platform-check-for-launcher-and-restart)

Checks whether the game was launched through the Epic Games Launcher, and if it wasn't, relaunches it
through the launcher instead.

1. `EpicResult.Success` - the app is being relaunched through the launcher. Quit your process as soon
as possible afterwards.
2. `EpicResult.NoChange` - the app was already launched through the launcher; no action needed.
3. `EpicResult.UnexpectedError` - the launcher-check module failed to initialize, or failed to restart
the app.

> [!NOTE]
>
>  This is skipped while the **Debug Mode** extension option forces debug mode on - see
> [Extension Options](extension_options).

<br>

**Syntax:**

> ```gml
> eos_platform_check_for_launcher_and_restart()
> ```

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>

**Example:**

```gml
if (eos_platform_check_for_launcher_and_restart() == EpicResult.Success)
{
    game_end();
}
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_platform_set_network_status

**Epic Online Services Function:** [EOS_Platform_SetNetworkStatus](https://dev.epicgames.com/docs/api-ref/functions/eos-platform-set-network-status)

Tells the SDK about a change in the device's network connectivity, so it can adjust its own online
behaviour accordingly.

<br>

**Syntax:**

> ```gml
> eos_platform_set_network_status(status)
> ```

|Argument|Type|Description|
|----|----|----|
|status|[EpicNetworkStatus](general#epicnetworkstatus)|The device's current network status.|

<br>

**Returns:**

> [EpicResult](general#epicresult)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_platform_get_storage_directory

Returns the absolute, writable directory (with a trailing separator) that
[eos_platform_create](platform#eos_platform_create) ended up using - the `cache_directory` you passed in on desktop, or the
extension's own resolved per-app cache directory on Android/iOS. Use this instead of tracking the
directory yourself if you need to build a path for `file_exists`/`sprite_add`/etc. against SDK-written
files (e.g. from [Player Data Storage](player_data_storage)).

<br>

**Syntax:**

> ```gml
> eos_platform_get_storage_directory()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

Empty string if the platform hasn't been created yet.

<br>


---
