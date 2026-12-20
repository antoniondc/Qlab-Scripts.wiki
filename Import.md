---
title: "Import"
type: "guide"
---

[Home](Home)  ›  [Guide index](Contents)

# 📤 Import Script Cues

## QLab 5 · Manager

![Manager Workspace panel before scanning or importing](Imagens/Screenshots/workspace.svg)

*If the scan names a different workspace, stop and bring the intended QLab window forward before proceeding.*

Save a rehearsal workspace. Use Edit Mode, stop active and paused cues, select the destination list and insertion point, then keep that workspace in front.

1. Open **Workspace → Scan Workspace**. Review missing names, especially renamed Recalls.
2. Choose **Import Recalls** for missing installed sources. For individual files, enable **Settings → Show Import Files in Workspace** and choose **Import Files…**.
3. Review the destination and names. Import only trusted files. Check the new Script Cues for errors and confirm **Separate Process** in the Inspector. Save in QLab after review.

| File | What goes into the cue |
|---|---|
| Recall `.applescript` | Editable preset calling the installed library |
| Main `.applescript` | Complete local copy of the implementation |
| `.scpt` | Loader that reads the compiled file on execution |

Manager skips existing Script Cue names across the workspace. It backs up the last saved file when available. Unsaved edits are outside that backup. It sends no GO and leaves saving to you. If creation stops, inspect all created cues including the last one.

## QLab 4 · Manual Recall setup

Install the QLab 4 package. Open the desired `.applescript` from `Recall Script` in Script Editor. Copy the complete source into a new QLab Script Cue, compile it and check the Inspector against the [reference](Scripts). Use a distinct name and [shortcut](Shortcuts). Save and test in a duplicate. Repeat manually when adopting a newer preset.

Check [compatibility](Compatibility) before using shared Recalls. Presence in the folder alone does not guarantee a matching implementation.
