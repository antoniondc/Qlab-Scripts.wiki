---
title: "Speaker Polarity Check"
type: "script"
category: "Tools"
description: "Runs a speaker polarity check using test audio."
version: "1.0"
author: "Ben Smith"
status: "unclassified"
qlab: ["4"]
dependencies: ["Applescript Utilities.scpt 1.9.0+, Polarity test audio, Polarity Checker"]
permissions: ["Automation (QLab)"]
separate_process: true
tags: ["qlab", "script", "tools"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🛠️ Speaker Polarity Check

Runs a speaker polarity check using test audio.

`QLab 4` · `v1.0` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | QLab 4 test setup |
| ▶️ Entry | [Direct execution](Running-Scripts) |
| ⚙️ Separate Process | true |
| 📦 Requires | [Utilities](Utilities) 1.9.0+, Polarity test audio, Polarity Checker |

## 🚀 Quick start

1. Verify the test media, cue `SPC` and the intended speaker path with output muted.
2. Choose a sample and compare the inversion options at a controlled level.

> ⚠️ This can play test audio. Stop the sample before switching the output path.


<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Tools/Speaker%20Polarity%20Check.applescript) | 1.0 | true | Automation (QLab) | Applescript Utilities.scpt 1.9.0+, Polarity test audio, Polarity Checker |

Author credits · Ben Smith

Installed file · `Tools/Speaker Polarity Check.scpt`

</details>

## 🔗 Related

[Add Section Heading](Add-Section-Heading) · [Clean or Reset Cue Name](Clean-or-Reset-Cue-Name) · [Create Line Check Cues](Create-Line-Check-Cues) · [Move to Cut List](Move-to-Cut-List) · [Renumber select cues](Renumber-select-cues) · [SET COLOR BY TYPE](SET-COLOR-BY-TYPE) · [Sanitize Q Name](Sanitize-Q-Name) · [Show Selection](Show-Selection)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
