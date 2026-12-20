---
title: "Audio Convert"
type: "script"
category: "Cue"
description: "Converts selected audio files or relinks cues to existing conversions."
version: "2.4"
author: "Antonio Nunes"
status: "unclassified"
qlab: ["4", "5"]
dependencies: ["Applescript Utilities.scpt 1.9.0+, afconvert, ffmpeg (format-dependent)"]
permissions: ["Automation (QLab), Automation (System Events), Read/write access to project files"]
separate_process: false
tags: ["qlab", "script", "cue"]
---

[Home](Home)  ›  [Scripts](Scripts)

# 🎬 Audio Convert

Converts selected audio files or relinks cues to existing conversions.

`QLab 4` `QLab 5` · `v2.4` · [Unclassified](Compatibility)

| Before you run | Setup |
|---|---|
| 🎯 Scope | Audio cues with readable files |
| ▶️ Entry | [Audio convertion](Recalls) · Edit only |
| ⚙️ Separate Process | false |
| 📦 Requires | [Utilities](Utilities) 1.9.0+, afconvert, ffmpeg (format-dependent) |

## 🚀 Quick start

1. Select one test cue. Choose the format, sample rate and bit depth in the Recall.
2. Convert and inspect the new file target. Listen for channel or speed changes before processing a batch.

> ⚠️ Check existing conversions before relinking. FLAC and MP3 need FFmpeg.


<details>
<summary><strong>🔗 Recall settings · 1</strong></summary>

| Source | Policy | Explicit values |
|---|---|---|
| [Audio convertion](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Recall%20Script/Audio%20convertion.applescript) | Edit only | `TARGET_FORMAT="wav", BIT_DEPTH=24, SAMPLE_RATE=48000, PREFERRED_TOOL="afconvert"` |

</details>

<details>
<summary><strong>⚙️ Configuration</strong></summary>

[Library defaults](Configuration) for shared keys. A script or Recall can override them. Check the preset above before editing.

| Key | Library value | Purpose |
|---|---|---|
| `TARGET_FORMAT` | `"wav"` | Output format such as wav, aif, flac or mp3 |
| `BIT_DEPTH` | `24` | Output sample precision in bits |
| `SAMPLE_RATE` | `48000` | Samples per second |
| `PREFERRED_TOOL` | `"afconvert"` | Requested conversion tool, subject to format support |

</details>

<details>
<summary><strong>🛠️ Implementation and requirements</strong></summary>

| Source | Version | Separate | Permissions | Dependencies |
|---|---|---|---|---|
| [QLab 4](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V4/Cue/Inspector/Audio%20Level/Audio%20Convert.applescript) | 2.4 | false | Automation (QLab), Automation (System Events), Read/write access to project files | Applescript Utilities.scpt 1.9.0+, afconvert, ffmpeg (format-dependent) |
| [QLab 5](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/V5/Cue/Inspector/Audio%20Level/Audio%20Convert.applescript) | 2.4 | false | Automation (QLab), Automation (System Events), Read/write access to project files | Applescript Utilities.scpt 1.9.0+, afconvert, ffmpeg (format-dependent) |

Author credits · Antonio Nunes

Installed file · `Cue/Inspector/Audio Level/Audio Convert.scpt`

Initializers · `initAudioConfig()`

</details>

## 🔗 Related

[Route cues to template](Route-cues-to-template) · [Set Level](Set-Level)

[Running scripts](Running-Scripts) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [Contribute](Contributing)
