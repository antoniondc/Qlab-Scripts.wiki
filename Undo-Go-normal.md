---
title: "Undo Go(normal)"
type: "script"
category: "View"
description: "Stops the previous GO sequence using the configured stop or panic action."
version: "4.0.2"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["4", "5"]
dependencies: ["Applescript Utilities.scpt 1.11.0+"]
permissions: ["Automation (QLab)"]
separate_process: false
tags: ["qlab", "script", "view"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 👁️ Undo Go(normal)

Stops the previous GO sequence using the configured stop or panic action.

`QLab 4` `QLab 5` · `v4.0.2` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Previous GO sequence |
| ▶️ Entry | [Undo Go Normal](Recalls) |
| ⚙️ Separate Process | false |
| 📦 Requires | See the implementation table below for each QLab version. |

## 🚀 Quick start

1. Run a harmless rehearsal sequence and note the playback position.
2. Trigger **Undo Go Normal** and check which cues stopped.

> ⚠️ This is a playback action. Check pending pre-waits separately.


<details>
<summary><strong>🔗 Recall settings · 1</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Undo Go Normal](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Undo%20Go%20Normal.applescript) | Inherited | Library or script defaults |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/View/Undo%20Go%28normal%29.applescript) | 4.0.2 | false | Automation (QLab) | Applescript Utilities.scpt 1.11.0+ |
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/View/Undo%20Go%28normal%29.applescript) | 4.0.2 | false | Automation (QLab) | Applescript Utilities.scpt 1.11.0+ |

Author credits · Antonio Nunes

Installed file · `View/Undo Go(normal).scpt`

</details>

## 🔗 Related

[Jump to End](Jump-to-End) · [Navigate Cues](Navigate-Cues) · [Show Mode](Show-Mode) · [Switch List Cue](Switch-List-Cue) · [Undo Go](Undo-Go)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
