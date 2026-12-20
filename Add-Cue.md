---
title: "Add Cue"
type: "script"
category: "Cue"
description: "Creates a cue using the configured type, target and cue list."
version: "4.4.2"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["4.7+", "5"]
dependencies: ["Applescript Utilities.scpt 1.9.0+, Set Level.scpt"]
permissions: ["Automation (QLab)"]
separate_process: true
tags: ["qlab", "script", "cue"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🎬 Add Cue

Creates a cue using the configured type, target and cue list.

`QLab 4.7+` `QLab 5` · `v4.4.2` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | One or more cues |
| ▶️ Entry | [26 presets](Recalls) · Edit only |
| ⚙️ Separate Process | true |
| 📦 Requires | [Utilities](Utilities) 1.9.0+, [Set Level](Set-Level) |

## 🚀 Quick start

1. Select an Audio cue in Edit Mode.
2. Trigger **Add Cue - Fade Out**. Inspect the new Fade target, six-second duration, −120 dB master and Stop target when done.

> ⚠️ For groups, select siblings. QLab 5 checks for a common parent. An empty destination keeps the current list.

## 🎚 Fade Out

![QLab Basics showing Fade cue 1.6 targeting Rain cue 1.5 for six seconds](Imagens/Screenshots/fade.svg)

*Manual Inspector example. The red × beside Rain means the audio file is missing. Assign a valid file before playback.*

```mermaid
flowchart LR
 A["Audio · Opening music"] --> B["Add Cue - Fade Out"]
 B --> C["Fade · 6 seconds to −120 dB"]
 C -. "targets" .-> A
```

Most presets create one cue per selected cue. Group wraps the selection once. With direct targeting off, Add Cue tries the selected cue’s own target first, then the selected cue. Use `USE_DIRECT_SELECTION_TARGET` to force the selection itself.

<details>
<summary><strong>🧪 Make a ten-second Fade Out</strong></summary>

In a copy of **Add Cue - Fade Out**, change the existing duration line before the library call.

```applescript
set FADE_DURATION to 10
```

Keep the absolute level and stop setting. Verify duration in the resulting Fade Inspector. See [custom presets](Customizing-Recalls).

</details>

<details>
<summary><strong>🔗 Recall settings · 26</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Add Cue - Arm](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Arm.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="arm"` |
| [Add Cue - Audio](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Audio.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="audio"` |
| [Add Cue - Camera](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Camera.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="camera"` |
| [Add Cue - Devamp](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Devamp.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="devamp"` |
| [Add Cue - Disarm](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Disarm.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="disarm"` |
| [Add Cue - Fade In](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Fade%20In.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="fade", LEVEL_DB=0, LEVEL_MATRIX_LIST={{0,0}}, FADE_DURATION=6` |
| [Add Cue - Fade Out](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Fade%20Out.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="fade", LEVEL_DB=-120, LEVEL_MATRIX_LIST={{0,0}}, FADE_DURATION=6, FADE_STOP_TARGET=true` |
| [Add Cue - Fade](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Fade.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="fade"` |
| [Add Cue - GoTo](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20GoTo.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="goto"` |
| [Add Cue - Group](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Group.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="group", GROUP_POPUP=true` |
| [Add Cue - Light](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Light.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="light"` |
| [Add Cue - Load](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Load.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="load"` |
| [Add Cue - Memo](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Memo.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="memo"` |
| [Add Cue - Mic](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Mic.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="mic"` |
| [Add Cue - MIDI File](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20MIDI%20File.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="MIDI File"` |
| [Add Cue - MIDI](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20MIDI.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="MIDI"` |
| [Add Cue - Network](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Network.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="network"` |
| [Add Cue - Pause](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Pause.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="pause"` |
| [Add Cue - Reset](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Reset.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="reset"` |
| [Add Cue - Start](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Start.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="start"` |
| [Add Cue - Stop](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Stop.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="stop"` |
| [Add Cue - Target](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Target.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="target"` |
| [Add Cue - Text](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Text.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="text"` |
| [Add Cue - Timecode](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Timecode.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="timecode"` |
| [Add Cue - Video](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Video.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="video"` |
| [Add Cue - Wait](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Add%20Cue%20-%20Wait.applescript) | Edit only | `TARGET_LIST_NAME="", CUE_TYPE="wait"` |

</details>

<details>
<summary><strong>⚙️ Configuration</strong></summary>

[Library defaults](Configuration) for shared keys. A script or Recall can override them. Check the preset above before editing.

| Key | Library value | Purpose |
|---|---|---|
| `APPEND_TARGET_TO_NAME` | `false` | Include the resolved target’s display name |
| `USE_DIRECT_SELECTION_TARGET` | `false` | Target the selection even when it already points to another cue |
| `TARGET_LIST_NAME` | `"Cue List"` | Destination list. In Add Cue an empty string keeps the current list |
| `CUE_TYPE` | `"start"` | New cue type, for example audio, start, fade or group |
| `CREATE_LIST_IF_MISSING` | `true` | Create an absent destination |
| `ADD_CUE_POPUP` | `true` | Show cue creation notifications |
| `RESTORE_ORIGINAL_LIST` | `true` | Return to the starting list |
| `SET_CUE_ARMED` | `true` | Arm new cues |
| `SET_CUE_AUTOLOAD` | `false` | Enable automatic loading |
| `SET_CUE_FLAGGED` | `false` | Flag new cues |
| `SET_CUE_CONTINUE` | `"do_not_continue"` | Use do_not_continue, auto_continue or auto_follow |
| `SKIP_IF_LIST_EXISTS` | `true` | Skip existing list or cart creation |
| `FADE_DURATION` | `6` | Fade length in seconds |
| `FADE_MODE` | `"absolute"` | Absolute destination or relative change |
| `FADE_STOP_TARGET` | `false` | Enable stopping the target at the end |
| `FADE_POPUP` | `false` | Ask for the duration |
| `LEVEL_MATRIX_LIST` | `{{0, 0}}` | Matrix positions. {{0, 0}} addresses the master |
| `LEVEL_DB` | `0` | Gain or delta in dB |
| `RELATIVE_MODE` | `false` | Apply a change relative to existing values |
| `LEVEL_POPUP` | `false` | Ask for a level when supported |
| `GROUP_POPUP` | Off when omitted | Ask for a group name |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4.7+](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Cue/Add%20Cue.applescript) | 4.4.2 | true | Automation (QLab) | Applescript Utilities.scpt 1.9.0+, Set Level.scpt |
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/Cue/Add%20Cue.applescript) | 4.4.2 | true | Automation (QLab) | Applescript Utilities.scpt 1.9.0+, Set Level.scpt |

Author credits · Antonio Nunes

Installed file · `Cue/Add Cue.scpt`

Initializers · `initCueConfig()`, `initFadeConfig()`, `initLevelConfig()`

</details>

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
