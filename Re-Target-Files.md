---
title: "Re-Target Files"
type: "script"
category: "Cue"
description: "Updates audio and video cue targets to use a new file path."
version: "1.0"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["4"]
dependencies: ["Applescript Utilities.scpt 1.9.0+"]
permissions: ["Automation (QLab)"]
separate_process: false
tags: ["qlab", "script", "cue"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🎬 Re-Target Files

Updates audio and video cue targets to use a new file path.

`QLab 4` · `v1.0` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Audio or video file targets |
| ▶️ Entry | [Re-Target Files](Recalls) · Edit only |
| ⚙️ Separate Process | false |
| 📦 Requires | [Utilities](Utilities) 1.9.0+ |

## 🚀 Quick start

1. Work on a saved duplicate. Identify a replacement folder with distinct filenames.
2. Run the Recall, choose the replacement location and inspect each new path in the Inspector.

> ⚠️ Review duplicate filenames if `SEARCH_SUBFOLDERS` is enabled. Audition the results before saving.


<details>
<summary><strong>🔗 Recall settings · 1</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Re-Target Files](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Re-Target%20Files.applescript) | Edit only | Library or script defaults |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Cue/Inspector/Basics/Re-Target%20Files.applescript) | 1.0 | false | Automation (QLab) | Applescript Utilities.scpt 1.9.0+ |

Author credits · Antonio Nunes

Installed file · `Cue/Inspector/Basics/Re-Target Files.scpt`

</details>

## 🔗 Related

[QLab Multi Toggle](QLab-Multi-Toggle) · [Reveal target audio file in finder](Reveal-target-audio-file-in-finder) · [Set Color](Set-Color) · [Skip Disarmed Cues](Skip-Disarmed-Cues)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
