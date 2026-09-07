<a id="top"></a>

# **Reports**

**Epic Online Services Interface:** [Reports Interface](https://dev.epicgames.com/docs/game-services/reports-interface)

The [Reports Interface](https://dev.epicgames.com/docs/game-services/reports-interface) lets players report other players' bad behavior directly from your game, forwarding the report to Epic for review.

## Functions

These functions are provided for handling player behavior reports:

* [eos_reports_send_player_behavior_report](reports#eos_reports_send_player_behavior_report)

## Structs

These are the structs used by this module:

* [EpicReportsSendPlayerBehaviorReportCallbackInfo](reports#epicreportssendplayerbehaviorreportcallbackinfo)

## Constants

These are the constants used by this module:

* [EpicPlayerReportsCategory](reports#epicplayerreportscategory)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_reports_send_player_behavior_report

**Epic Online Services Function:** [EOS_Reports_SendPlayerBehaviorReport](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Reports/EOS_Reports_SendPlayerBehaviorReport/index.html)

This function sends a player behavior report about another player to the backend service for review.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_reports_send_player_behavior_report(reporter_user_id, reported_user_id, category, message, context, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|reporter_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user submitting the report.|
|reported_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the user being reported.|
|category|[EpicPlayerReportsCategory](reports#epicplayerreportscategory)|The category that best describes the reported behavior.|
|message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable description of what happened, to include with the report.|
|context|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Additional application-defined context for the report (e.g. a JSON blob of the match/session state).|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the report has been submitted.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Called with a single result struct once the report has been submitted.

|Key|Type|Description|
|----|----|----|
|result|[EpicReportsSendPlayerBehaviorReportCallbackInfo](reports#epicreportssendplayerbehaviorreportcallbackinfo)||

<br>

**Example:**

```gml
eos_reports_send_player_behavior_report(
    local_user_id,
    reported_user_id,
    EpicPlayerReportsCategory.Cheating,
    "Was using an aimbot in the last match.",
    "",
    function(_result)
    {
        if (_result.result_code == EpicResult.Success)
        {
            show_debug_message("Report submitted");
        }
    });
```
The above code reports `reported_user_id` for cheating.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicPlayerReportsCategory

**Epic Online Services Enum:** [EOS_EPlayerReportsCategory](https://dev.epicgames.com/docs/en-US/api-ref/enums/eos-e-player-reports-category)

The category of behavior being reported via [eos_reports_send_player_behavior_report](reports#eos_reports_send_player_behavior_report).

These constants are referenced by the following functions:

* [eos_reports_send_player_behavior_report](reports#eos_reports_send_player_behavior_report)

<br>

|Member|Description|
|----|----|
|`Invalid`|Invalid category, do not use.|
|`Cheating`|The reported user was cheating.|
|`Exploiting`|The reported user was exploiting a bug for unfair advantage.|
|`OffensiveProfile`|The reported user's profile (name/avatar/bio) is offensive.|
|`VerbalAbuse`|The reported user engaged in verbal abuse.|
|`Scamming`|The reported user attempted to scam another player.|
|`Spamming`|The reported user was spamming.|
|`Other`|Any other reason not covered above.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicReportsSendPlayerBehaviorReportCallbackInfo

Result passed to the callback of [eos_reports_send_player_behavior_report](reports#eos_reports_send_player_behavior_report).

This struct is referenced by the following functions:

* [eos_reports_send_player_behavior_report](reports#eos_reports_send_player_behavior_report)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|`EpicResult.Success` on success; any other value is an error.|

<br>


---
