---
description: "Merged QLab Script Importer: choose between two import methods"
author: Ben Smith
version: "1.2"
source: 
testedqlab: "4.7"
testedmacos: 10.15.7
separateprocess: "true"
---
# Change Log

| Version | Date       | Author   | Description     |
| ------- | ---------- | -------- | --------------- |
| 1.2     |            |          |                 |
| 1.1     |            |          |                 |
| 1.0     | yyyy-mm-dd | YourName | Initial version |

# Overview

Script que cria um cue script (com os user global) chamando os scripts dentro da biblioteca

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

##### Metodo 1 - Recomendado

Via Templates

1. Abre o QLab
2. Vá em File -> New from template
3. Escolha o template: ""
4. Escolha os scripts e faça as modificações necessárias para depois criar um novo template File -> Save as template
#### Metodo 2 - Manual

Via `~/00 Import scripts to cues`

To install the scripts as script cues, use the script `~/00 Import scripts to cues`. Run the script from Script Editor with your QLab file open, and it will allow you to select the script or scripts you wish to import. If you import multiple scripts, it will create script cues and write the scripts (with less header information) into the cue. If you import a single script and currently have a script cue selected, it will write the script into that cue.

1. Open any QLab Project
2. Go to the install path: `~/Biblioteca/Script Libraries/Qlab`
3. Open and run the script `~/00 Import scripts to cues`
4. Escolha o script a ser instalado
   
> [!help]- 
> - Utilize o comando SHIFT + COMMAND + G para navegar direto para o path de instalação
> - Instale o proprio `~/00 Import scripts to cues` dentro do seu projeto para facilitar a adição de novos scripts
> - create new cue script and paste this code to add Import scripts to cues `set theScript to load script "/Users/SeuUsuario/Library/Script Libraries/QLab/Import scripts as cues or linked.scpt"
run theScript`


##### Metodo 3 - Script Cue

You can simply copy all the conteúdo de qualquer .appscript or .scpt e colar dentro de um Script Cue do QLab

> [!help]- Attention
> These scripts can either run within Qlab as script cues, though I recommend that instead, the be called from script cues and run externally. Performance issus 


---
### Parameters / User Variables

| Variable               | Type    | Default | Description                    |
| ---------------------- | ------- | ------- | ------------------------------ |
| defaultSeparateProcess | Boleano | true    |                                |
| versionWarnings        | Boleano | true    |                                |

- Where and how to set these (via Memo Cues, global variable, etc).
    

---
## Example

Within Qlab, call the script (usually from within a `tell application "Qlab" to tell front workspace` block) like so:

`tell script "Mixing Desk Programming/Choose Desk to program" to run`

---
## What It Does

- Cria um script cue dentro do projeto Qlab aberto podendo ser de duas maneiras, 1. o codigo inteiro dentro do projeto Qlab 2. executar externamente via chamada.
    
- Voce pode selecionar multiplos scripts de uma vez só
    
- Mention any **limitations** or known issues.
    

---
## Related Scripts

- [[Download and compile script.applescript]]
    

---
## Credits

If adapted, credit the source/original author here.


