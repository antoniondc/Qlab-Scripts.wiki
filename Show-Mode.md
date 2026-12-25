---
title: "Show Mode"
type: "script"
category: "View"
description: "Toggles the active workspace between Show Mode and Edit Mode."
version: "1.1.0"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["5"]
dependencies: ["Applescript Utilities.scpt 1.11.0+"]
permissions: ["Automation (QLab), local OSC control"]
separate_process: false
tags: ["qlab", "script", "view"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 👁️ Show Mode

Toggles the active workspace between Show Mode and Edit Mode.

`QLab 5` · `v1.1.0` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Front workspace in QLab 5 |
| ▶️ Entry | [Show Mode](Recalls) |
| ⚙️ Separate Process | false |
| 📦 Requires | See the implementation table below for each QLab version. |

## 🚀 Quick start

1. Stop rehearsal playback and confirm the intended workspace is in front.
2. Run the Recall to switch modes. Run it again to return to editing.

> ⚠️ The mode switch bypasses the usual execution policy so that you can return to Edit Mode.


<details>
<summary><strong>🔗 Recall settings · 1</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Show Mode](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Show%20Mode.applescript) | Inherited | Library or script defaults |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/View/Show%20Mode.applescript) | 1.1.0 | false | Automation (QLab), local OSC control | Applescript Utilities.scpt 1.11.0+ |

Author credits · Antonio Nunes

Installed file · `View/Show Mode.scpt`

</details>

## 🔗 Related

[Jump to End](Jump-to-End) · [Navigate Cues](Navigate-Cues) · [Switch List Cue](Switch-List-Cue) · [Undo Go](Undo-Go) · [Undo Go(normal)](Undo-Go-normal)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
