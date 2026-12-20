---
title: "Utilities"
type: "guide"
---

[Home](Home)  ›  [Guide index](Contents)

# 📦 Applescript Utilities

Shared AppleScript library · **1.9.1** · Installed at `~/Library/Script Libraries/Qlab/Applescript Utilities.scpt`.

| Call | Use |
|---|---|
| `requireLibraryVersion(requiredVersion)` | Check the minimum before dispatch |
| `libraryFile(relativeSubPath)` | Resolve a colon-separated path, user domain first, local domain second |
| `getScriptFromLibrary(relativeSubPath)` | Load the compiled script |
| `validateDependencies(requiredPaths)` | Collect missing relative paths |
| `runRecall(relativeSubPath)` | Capture context, load the target and dispatch |
| `runLinked(targetScript, ctx)` | Pass context and shared library to a child script |
| `beginExecution(majorVersion, needsWorkspace, modeSwitch)` | Return context or stop when blocked by policy |
| `validateWorkspaceContext(ctx)` | Check that the workspace is still available |
| `workspaceDefault(fieldName, fallbackValue)` | Resolve a typed fallback |
| `getStandardScriptMetadataFromFile(aFile)` | Read the metadata used during import |

Context positions are application ID, workspace ID and workspace reference. A caller that knows the originating workspace can provide `ORIGIN_WORKSPACE_ID` before dispatch. Avoid hard-coded IDs in reusable files.

Prefer the relevant `init…Config()` handlers over the compatibility entry point `initGlobals()`. See [Default values](Defaults), [Architecture](Architecture) and [source](https://github.com/antoniondc/Qlab-Scripts/blob/master/Scripts/Applescript%20Utilities.applescript).
