<a id="top"></a>

# **Platform**

**Epic Online Services Interface:** [Platform Interface](https://dev.epicgames.com/docs/game-services/eos-platform-interface)

The [Platform Interface](https://dev.epicgames.com/docs/game-services/eos-platform-interface) sits at the heart of the **Epic Online Services** (EOS) SDK and holds the handles you need to access every other interface and keep them all running. When your application starts up, you can initialise the SDK and get a handle to the Platform Interface. This handle is usable for the lifetime of the SDK.

## Functions

These functions are provided for handling platform functionality:

* [EpicGames_Platform_CheckForLauncherAndRestart](platform#epicgames_platform_checkforlauncherandrestart)
* [EpicGames_Platform_GetActiveCountryCode](platform#epicgames_platform_getactivecountrycode)
* [EpicGames_Platform_GetActiveLocaleCode](platform#epicgames_platform_getactivelocalecode)
* [EpicGames_Platform_GetOverrideCountryCode](platform#epicgames_platform_getoverridecountrycode)
* [EpicGames_Platform_GetOverrideLocaleCode](platform#epicgames_platform_getoverridelocalecode)
* [EpicGames_Platform_Release](platform#epicgames_platform_release)
* [EpicGames_Platform_SetOverrideCountryCode](platform#epicgames_platform_setoverridecountrycode)
* [EpicGames_Platform_SetOverrideLocaleCode](platform#epicgames_platform_setoverridelocalecode)
* [EpicGames_Platform_Tick](platform#epicgames_platform_tick)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_CheckForLauncherAndRestart

**Epic Online Services Function:** [EOS_Platform_CheckForLauncherAndRestart](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_CheckForLauncherAndRestart/index.html)

This function checks if the app was launched through the Epic Launcher, and relaunches it through the Epic Launcher if it wasn't.
The function returns one of 3 possible results:

1. `EpicGames_Success` is returned if the app is being restarted. You should quit your process as soon as possible.
2. `EpicGames_NoChange` is returned if the app was already launched through the Epic Launcher, and no action needs to be taken.
3. `EpicGames_UnexpectedError` is returned if the **LauncherCheck** module failed to initialise, or the module tried and failed to restart the app.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_CheckForLauncherAndRestart()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (EpicGames_Platform_CheckForLauncherAndRestart() != EpicGames_NoChange) { game_end(); }
```
The above code shows an example of how the function should be used. If the output of the function is other than `EpicGames_NoChange` it will force close the project.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_GetActiveCountryCode

**Epic Online Services Function:** [EOS_Platform_GetActiveCountryCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetActiveCountryCode/index.html)

This function returns the active country code. This will only return the value set as the override, otherwise an empty string is returned.

> [!NOTE]
>
>  This is NOT currently used for anything internally.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_GetActiveCountryCode(accountID)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The account to get the active country code of|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("CountryCode: " + EpicGames_Platform_GetActiveCountryCode(accountID));
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_GetActiveLocaleCode

**Epic Online Services Function:** [EOS_Platform_GetActiveLocaleCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetActiveLocaleCode/index.html)

This function gets the active locale code that the SDK will send to services which require it. This returns the override value otherwise it will use the locale code of the given user. This is used for localization. This follows ISO 639.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_GetActiveLocaleCode(accountID)
> ```

|Argument|Type|Description|
|----|----|----|
|accountID|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The account to get the local code of|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("LocaleCode: " + EpicGames_Platform_GetActiveLocaleCode(accountID));
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_GetOverrideCountryCode

**Epic Online Services Function:** [EOS_Platform_GetOverrideCountryCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetOverrideCountryCode/index.html)

This function gets the override country code that the SDK will send to services which require it. This is not currently used for anything internally.

> [!NOTE]
>
>  This is NOT currently used for anything internally.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_GetOverrideCountryCode()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("CountryCode: " + EpicGames_Platform_GetOverrideCountryCode());
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_GetOverrideLocaleCode

**Epic Online Services Function:** [EOS_Platform_GetOverrideLocaleCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_GetOverrideLocaleCode/index.html)

This function gets the override locale code that the SDK will send to services which require it. This is used for localization. This follows ISO 639.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_GetOverrideLocaleCode()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
show_debug_message("LocaleCode: " + EpicGames_Platform_GetOverrideCountryCode());
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_Release

**Epic Online Services Function:** [EOS_Platform_Release](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_Release/index.html)

This function releases an Epic Online Services platform. This function should only be called when terminating your application right before calling [EpicGames_Shutdown](general#epicgames_shutdown).
Undefined behaviour will result in calling it more than once.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_Release()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
EpicGames_Platform_Release();
EpicGames_Shutdown();

game_end();
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_SetOverrideCountryCode

**Epic Online Services Function:** [EOS_Platform_SetOverrideCountryCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_SetOverrideCountryCode/index.html)

This function sets the override country code that the SDK will send to services which require it. This is not currently used for anything internally.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_SetOverrideCountryCode(countryCode)
> ```

|Argument|Type|Description|
|----|----|----|
|countryCode|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|New country code ISO 639|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
EpicGames_Platform_SetOverrideCountryCode("UK");
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_SetOverrideLocaleCode

**Epic Online Services Function:** [EOS_Platform_SetOverrideLocaleCode](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_SetOverrideLocaleCode/index.html)

This function sets the override locale code that the SDK will send to services which require it. This is used for localization. This follows ISO 639.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_SetOverrideLocaleCode(localCode)
> ```

|Argument|Type|Description|
|----|----|----|
|localCode|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|New local code|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
EpicGames_Platform_SetOverrideLocaleCode("en");
```
The above code shows an example of how the function should be used.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Platform_Tick

**Epic Online Services Function:** [EOS_Platform_Tick](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/NoInterface/EOS_Platform_Tick/index.html)

This function notifies the platform instance to do work. This function must be called frequently in order for the services provided by the SDK to work properly.

> [!NOTE]
>
>  For tick-based applications, it is usually desirable to call this once per-tick.

<br>

**Syntax:**

> ```gml
> EpicGames_Platform_Tick()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
/// Step Event
EpicGames_Platform_Tick();
```
The above code shows a code example.

<br>

<br>