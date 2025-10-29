---
description: Select or Prompt for Next/Previous Cue with Shared Cue Target (Optimized Version)
author: Antonio Nunes
version: "3.6"
source: 
testedqlab: "4.7"
testedmacos: 10.15.7
separateprocess: "true"
---
# Change Log

| Version | Date       | Author   | Description     |
| ------- | ---------- | -------- | --------------- |
| 1.1     |            |          |                 |
| 1.0     | yyyy-mm-dd | YourName | Initial version |

# Overview

navega 

---
## Usage

### How to Run

1. **Script Library:**  
   Add this script to `~/Library/Script Libraries/QLab` and call it from QLab as:

```applescript
set theScript to load script "/QLab/path/to/Script Name.scpt"
run theScript
```
*Sempre use o path completo! paths repativos (~) não são aceitos dentro do qlab*

2. **Script Cue:**  
    Paste the script contents into a Script Cue in your QLab project.

---
### Parameters / User Variables

| Variable                    | Type    | Default | Description                                            |
| --------------------------- | ------- | ------- | ------------------------------------------------------ |
| APPEND_TARGET_TO_NAME       | buleano | false   | Renomeia o cue com o nome do target                    |
| USE_DIRECT_SELECTION_TARGET | buleano | false   | usa o target do cue selecionado, não o cue como target |
| TARGET_LIST_NAME            | string  | ""      | Define a lista onde o cue deve ser criado              |
| AUTO_CUE_TYPE               | string  | "fade"  | Define o tipo de cue padrão ao executar o script.      |

- Where and how to set these (via Memo Cues, global variable, etc).
    AUTO_CUE_TYPE
	    group, audio, mic, video, camera, text, light, fade, network, midi, midi file, timecode, start, stop, pause, load, reset, devamp, goto, target, arm, disarm, wait, memo, script

---
## Example

Show a short code example (or screenshot if relevant) demonstrating how to use the script, including any required variables.

---
## What It Does

- List out the **steps** the script takes or the operations performed.
    
- Point out any QLab features used (e.g., "Modifies all selected cues", "Creates a fade cue with specified parameters", etc).
    
- Mention any **limitations** or known issues.
    

---
## Required QLab / macOS Version

- QLab: `4.0+` (or specify version)
    
- Requer Applescript Utilities library script
    

---
## Related Scripts

- [[Add Fade.applescript]]
    
- [[Applescript Utilities.applescript]]

---
## Credits

If adapted, credit the source/original author here.


