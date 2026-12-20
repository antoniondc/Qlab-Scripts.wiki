---
title: "Manager"
type: "guide"
---

[Home](Home)  ›  [Guide index](Contents)

# 🛠️ Scripts Manager

**0.1.11 · Development preview** · Workspace integration is experimental and targets QLab 5 in `/Applications/QLab.app`.

[View annotated Settings](Installation)

[View the Workspace controls](Import)

```mermaid
flowchart LR
 S["Settings · source and QLab major"] --> O["Overview · review plan"]
 O --> L["Apply to library"]
 L --> W["Workspace · scan"]
 W --> I["Import missing"]
 W --> U["Review changed"]
 I --> Q["Inspect and save in QLab"]
 U --> Q
```

| Area | What to check |
|---|---|
| Overview | Installed count, selected source, detected major, latest backup and [update plan](Update-Plan) |
| Workspace | [Import](Import), compare code, [protect or update](Updates) |
| Settings | Source, branch, package version, Recall inclusion, optional Import Files button, protected paths and [recovery](Recovery) |
| Log | Enable **Show Log tab** to trace downloads, compilation failures and installation results |

**Refresh status** reads local state. **Install / Update** prepares a fresh comparison. Switch the source to [your fork](Contributing) to test another branch.
