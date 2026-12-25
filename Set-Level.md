---
title: "Set Level"
type: "script"
category: "Cue"
description: "Sets absolute or relative levels for selected cues and matrix channels."
version: "1.4.0"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["4", "5"]
dependencies: ["Applescript Utilities.scpt 1.16.0+"]
permissions: ["Automation (QLab)"]
separate_process: true
tags: ["qlab", "script", "cue"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🎬 Set Level

Sets absolute or relative levels for selected cues and matrix channels.

`QLab 4` `QLab 5` · `v1.4.0` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Audio matrix on selected cues |
| ▶️ Entry | [9 presets](Recalls) |
| ⚙️ Separate Process | true |
| 📦 Requires | See the implementation table below for each QLab version. |

[Locate master and input controls](Audio-Matrix)

## Direct targets and input

The prompt displays the current mode. Enter `!-10` to set −10 dB or `@-10` to subtract 10 dB. A plain number keeps the configured mode. A Start cue can control its direct Audio, Video, Mic or Fade target. A shared target is processed once. Groups and additional links are skipped.

## 🚀 Quick start

1. Select a cue with a known master level. Run **Set level -2.5**.
2. Check that a −10 dB master now reads −12.5 dB. Use **Set level delta** for a prompt.

> ⚠️ An absolute value replaces the selected crosspoint. Test with outputs muted before raising gain.

See [Audio matrix](Audio-Matrix) for coordinates and absolute vs relative changes.

<details>
<summary><strong>🔗 Recall settings · 9</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Set level +0 Absolute](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20%2B0%20Absolute.applescript) | Inherited | `LEVEL_DB=0, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=false` |
| [Set level +1](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20%2B1.applescript) | Inherited | `LEVEL_DB=1, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=true` |
| [Set level +10](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20%2B10.applescript) | Inherited | `LEVEL_DB=10, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=true` |
| [Set level +2.5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20%2B2.5.applescript) | Inherited | `LEVEL_DB=2.5, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=true` |
| [Set level -1](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20-1.applescript) | Inherited | `LEVEL_DB=-1, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=true` |
| [Set level -10](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20-10.applescript) | Inherited | `LEVEL_DB=-10, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=true` |
| [Set level -120](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20-120.applescript) | Inherited | `LEVEL_DB=-120, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=false` |
| [Set level -2.5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20-2.5.applescript) | Inherited | `LEVEL_DB=-2.5, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=true` |
| [Set level delta](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Set%20level%20delta.applescript) | Inherited | `LEVEL_DB=0, LEVEL_MATRIX_LIST={{0, 0}}, RELATIVE_MODE=true, LEVEL_POPUP=true` |

</details>

<details>
<summary><strong>⚙️ Configuration</strong></summary>

[Library defaults](Configuration) for shared keys. A script or Recall can override them. Check the preset above before editing.

| Key | Library value | Purpose |
|---|---|---|
| `LEVEL_MATRIX_LIST` | `{{0, 0}}` | Matrix positions. {{0, 0}} addresses the master |
| `LEVEL_DB` | `0` | Gain or delta in dB |
| `RELATIVE_MODE` | `false` | Apply a change relative to existing values |
| `LEVEL_POPUP` | `false` | Ask for a level when supported |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Cue/Inspector/Audio%20Level/Set%20Level.applescript) | 1.4.0 | true | Automation (QLab) | Applescript Utilities.scpt 1.16.0+ |
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/Cue/Inspector/Audio%20Level/Set%20Level.applescript) | 1.4.0 | true | Automation (QLab) | Applescript Utilities.scpt 1.16.0+ |

Author credits · Antonio Nunes

Installed file · `Cue/Inspector/Audio Level/Set Level.scpt`

Initializers · `initLevelConfig()`

</details>

## 🔗 Related

[Media Convert](Media-Convert) · [Route cues to template](Route-cues-to-template)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
