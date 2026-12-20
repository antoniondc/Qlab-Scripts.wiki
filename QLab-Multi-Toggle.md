---
title: "QLab Multi Toggle"
type: "script"
category: "Cue"
description: "Toggles armed, flagged or auto-load states for multiple cues."
version: "2024.10"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["4", "5"]
dependencies: ["Applescript Utilities.scpt 1.9.0+"]
permissions: ["Automation (QLab)"]
separate_process: false
tags: ["qlab", "script", "cue"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🎬 QLab Multi Toggle

Toggles armed, flagged or auto-load states for multiple cues.

`QLab 4` `QLab 5` · `v2024.10` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Selected or matching cues |
| ▶️ Entry | [3 presets](Recalls) |
| ⚙️ Separate Process | false |
| 📦 Requires | [Utilities](Utilities) 1.9.0+ |

## 🚀 Quick start

1. Select two test cues. Choose Toggle Arm, Toggle Flag or Toggle Autoload.
2. Compare both states in the Inspector. Check the search scope before applying a change to a full list.

> ⚠️ Set `MULTITOGGLE_SCOPE_SELECTED_ONLY` to restrict the match. Review mixed states before changing armed status.


<details>
<summary><strong>🔗 Recall settings · 3</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Toggle Arm](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Toggle%20Arm.applescript) | Inherited | `CUE_PROPERTY="armed", RELATIVE_MODE=false` |
| [Toggle Autoload](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Toggle%20Autoload.applescript) | Inherited | `CUE_PROPERTY="autoload", RELATIVE_MODE=false` |
| [Toggle Flag](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Toggle%20Flag.applescript) | Inherited | `CUE_PROPERTY="flagged", RELATIVE_MODE=false` |

</details>

<details>
<summary><strong>⚙️ Configuration</strong></summary>

[Library defaults](Configuration) for shared keys. A script or Recall can override them. Check the preset above before editing.

| Key | Library value | Purpose |
|---|---|---|
| `RELATIVE_MODE` | `false` | Apply a change relative to existing values |
| `CUE_PROPERTY` | `"armed"` | Select armed, flagged or autoload |
| `MULTITOGGLE_POPUP` | `false` | Ask for a search string |
| `MULTITOGGLE_EXACT_MATCH` | `false` | Require a full match instead of a substring |
| `MULTITOGGLE_SCOPE_SELECTED_ONLY` | `true` | Restrict changes to selected cues |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Cue/Inspector/Basics/QLab%20Multi%20Toggle.applescript) | 2024.10 | false | Automation (QLab) | Applescript Utilities.scpt 1.9.0+ |
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/Cue/Inspector/Basics/QLab%20Multi%20Toggle.applescript) | 2024.10 | false | Automation (QLab) | Applescript Utilities.scpt 1.9.0+ |

Author credits · Antonio Nunes

Installed file · `Cue/Inspector/Basics/QLab Multi Toggle.scpt`

Initializers · `initLevelConfig()`, `initToggleConfig()`

</details>

## 🔗 Related

[Re-Target Files](Re-Target-Files) · [Reveal target audio file in finder](Reveal-target-audio-file-in-finder) · [Set Color](Set-Color) · [Skip Disarmed Cues](Skip-Disarmed-Cues)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
