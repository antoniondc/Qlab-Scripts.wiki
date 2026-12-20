---
title: "Route cues to template"
type: "script"
category: "Cue"
description: "Routes selected cues to match a template."
version: "3.7"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["4", "5"]
dependencies: ["Applescript Utilities.scpt 1.9.0+"]
permissions: ["Automation (QLab)"]
separate_process: false
tags: ["qlab", "script", "cue"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🎬 Route cues to template

Routes selected cues to match a template.

`QLab 4` `QLab 5` · `v3.7` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Selected cues and routing preset |
| ▶️ Entry | [Route cues to template](Recalls) · Edit only |
| ⚙️ Separate Process | false |
| 📦 Requires | [Utilities](Utilities) 1.9.0+ |

## 🚀 Quick start

1. Prepare `Script Files` → `Routing templates`. Check the numeric Notes on `Output channel count` and `Row count`.
2. Select the destination cues, choose a template and compare the matrix crosspoints with the original.

> ⚠️ Check output assignments with playback stopped. Template names and matrix dimensions must match the workspace.


<details>
<summary><strong>🔗 Recall settings · 1</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Route cues to template](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Route%20cues%20to%20template.applescript) | Edit only | Library or script defaults |

</details>

<details>
<summary><strong>⚙️ Configuration</strong></summary>

[Library defaults](Configuration) for shared keys. A script or Recall can override them. Check the preset above before editing.

| Key | Library value | Purpose |
|---|---|---|
| `TARGET_LIST_NAME` | `"Cue List"` | Destination list. In Add Cue an empty string keeps the current list |
| `TEMPLATE_GROUP_NAME` | `"Routing templates"` | Group containing routing presets |
| `TEMPLATE_NAME` | `""` | Named routing preset |
| `TEMPLATE_POPUP` | `true` | Ask which template to use |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Cue/Inspector/Audio%20Level/Route%20cues%20to%20template.applescript) | 3.7 | false | Automation (QLab) | Applescript Utilities.scpt 1.9.0+ |
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/Cue/Inspector/Audio%20Level/Route%20cues%20to%20template.applescript) | 3.7 | false | Automation (QLab) | Applescript Utilities.scpt 1.9.0+ |

Author credits · Antonio Nunes

Installed file · `Cue/Inspector/Audio Level/Route cues to template.scpt`

</details>

## 🔗 Related

[Audio Convert](Audio-Convert) · [Set Level](Set-Level)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
