---
title: "Building"
type: "guide"
---

[Home](Home)  ›  [Guide index](Contents)

# 🏗️ Build and test Manager

The 0.1.11 package includes a prebuilt app and a `Source` directory. Work in a disposable checkout. Building can replace packaged output. The interface requires the QLab 5 dictionary at `/Applications/QLab.app`.

From the repository root, inspect `Build.sh` and run the relevant commands.

```sh
cd "QLab Advanced Scripts Manager 0.1.11/Source"
bash Tests/settings-and-git.sh
bash Tests/source-and-templates.sh
bash Tests/partial-compilation.sh
bash Build.sh
```

| File | Responsibility |
|---|---|
| Main Manager AppleScript | AppKit interface, preferences, reviews and workspace edits |
| `ManagerBackend.sh` | Fetch, snapshot, stage, compare, apply, uninstall and rollback |
| `ImportNotes.applescript` | Read metadata through Utilities and return rows to Manager |
| `Build.sh` | Assemble the app and resources |

Use the test scripts for fixture validation. Check the actual app separately against a disposable workspace. Verify the packaged backend matches the reviewed source.
