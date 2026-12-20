---
title: "Update Plan"
type: "guide"
---

[Home](Home)  ›  [Guide index](Contents)

# 📋 Read the update plan

| Status | Effect of Apply |
|---|---|
| NEW | Install the new item |
| UPDATE | Replace the unmodified managed copy |
| UNCHANGED | Reuse the existing item |
| ADOPT | Register an identical unmanaged copy |
| LEGACY | Preserve unless you explicitly choose **Adopt legacy…**, which permits replacement |
| CONFLICT | Keep the locally modified managed file |
| RETIRED | Keep a previously managed file absent from the source |
| EXCLUDED | Keep previously installed Recalls excluded this time |
| COMPILE_FAILED | Keep any previous copy. A new failed script remains absent |

Check **Compilation** and **Dependencies** before applying a partial result. A new caller may depend on a newer library than the retained copy. Fix missing tools, refresh the local snapshot and prepare again.

Choose **Keep staged** to review or **Discard plan** to start over. If the library changes after preparation, prepare again. See [Updates](Updates).
