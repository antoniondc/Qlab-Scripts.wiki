---
title: "Level Normalize"
type: "script"
category: "Cue"
description: "Measures loudness and adjusts selected audio cues to a reference LUFS level."
version: "2024.3"
author: "Mic pool + Refatorado por Antonio"
status: "unclassified"
qlab: ["4.7+", "5"]
dependencies: ["Applescript Utilities.scpt 1.9.0+, Set Level.scpt, r128x-cli, Audio Convert.scpt (optional)"]
permissions: ["Automation (QLab)"]
separate_process: false
tags: ["qlab", "script", "cue"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🎬 Level Normalize

Measures loudness and adjusts selected audio cues to a reference LUFS level.

`QLab 4.7+` `QLab 5` · `v2024.3` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Audio cues with measurable media |
| ▶️ Entry | [Level normalization](Recalls) · Edit only |
| ⚙️ Separate Process | false |
| 📦 Requires | [Utilities](Utilities) 1.9.0+, [Set Level](Set-Level), r128x-cli, [Audio Convert](Audio-Convert) (optional) |

## 🚀 Quick start

1. Choose a reference in `REFERENCE_LEVEL` and select one cue with known loudness.
2. Inspect the LUFS and adjustment in Notes, then verify the master level before playback.

> ⚠️ The script calls `/usr/local/bin/r128x-cli`. Manager currently copies the tool inside the library. Check availability separately. Preserve existing Notes before measuring.


<details>
<summary><strong>🔗 Recall settings · 1</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Level normalization](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Level%20normalization.applescript) | Edit only | `LEVEL_MATRIX_LIST={{1, 0}, {2, 0}}` |

</details>

<details>
<summary><strong>⚙️ Configuration</strong></summary>

[Library defaults](Configuration) for shared keys. A script or Recall can override them. Check the preset above before editing.

| Key | Library value | Purpose |
|---|---|---|
| `REFERENCE_LEVEL` | `-24` | Loudness target in LUFS |
| `LEVEL_MATRIX_LIST` | `{{0, 0}}` | Matrix positions. {{0, 0}} addresses the master |
| `AUTO_CONVERT_AUDIO` | `true` | Permit conversion of unsupported media |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4.7+](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Cue/Inspector/Audio%20Level/Level%20Normalize/Level%20Normalize.applescript) | 2024.3 | false | Automation (QLab) | Applescript Utilities.scpt 1.9.0+, Set Level.scpt, r128x-cli, Audio Convert.scpt (optional) |
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/Cue/Inspector/Audio%20Level/Level%20Normalize/Level%20Normalize.applescript) | 2024.3 | false | Automation (QLab) | Applescript Utilities.scpt 1.9.0+, Set Level.scpt, r128x-cli, Audio Convert.scpt (optional) |

Author credits · Mic pool + Refatorado por Antonio

Installed file · `Cue/Inspector/Audio Level/Level Normalize/Level Normalize.scpt`

Initializers · `initAudioConfig()`, `initLevelConfig()`

</details>

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
