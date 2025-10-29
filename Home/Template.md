
Para facilitar o uso de todos os scripts, foi criado um projeto "[[Default]]" 100% configurado e pronto para usar. Para instalar o template é utilizar o script [[Download and compile script.applescript]], durante o processo de instalação será perguntado se voce deseja instalar o template. Ele aparecerá dentros 'Templates' do Qlab.

![[Captura de Tela 2025-07-01 às 4.54.47 AM.png]]

Todos os shortcuts dentro do template foram pensados para ser uma extensão dos shortcuts nativos do Qlab. A filosofia por trás desse template é de segregação e organização. Para facilitar possíveis mudanças ao logo do desenvolvimento do projeto.


## O que ja vem configurado?

- When workspace opens, start cue number = false = "START"
- Require a key up before re-arming GO = true
- Auto number new cues with increment = false
- Enable auto load for new cues = false
- Lock playhead to selection = true
	tlz mude para false em um futuro proximo
- Cores pré definidas. O Verde foi escolhido para ser a cor padrão, por conta dos grupos verdes

### Configurações
- Cue Templates
	- Group Cue
		- MODE - Start First child and go to next cue
	- Fade
		- NAME - Q001 - FadeOut FadeIn FadeStop AÇÃO - *Deixa*
		- NOTE - true
		- COLOR - Verde
		- AUDIO LEVELS
			- Live Preview - TRUE
	- Start
		- NAME - Q001 - AÇÃO - *Deixa*
		- NOTE - True
		- COLOR - Verde
	- Stop
		- NAME - Q001 - Stop AÇÃO - *Deixa*
		- NOTE - true
	- Wait
		- NOTE - true
		- COLOR - Verde
	- Memo
		- NAME - MC000 - MIC --> MIC
		- NOTE - true
		- COLOR - Laranja
	- Script
		- Futuramente vai ter o modelo script base
		- COLOR - Roxo


### Cue List

- Cue List
Essa é a lista Principal, nela é a onde o show vai ser operado
- Audio Files
Aqui é uma lista de todos os audio files usados no projeto
- Midi Files
Uma lista de todos os Midi Files do projeto
- Script Files
Arquivos de configurações dos scripts
- Cut Cues
Uma lista dos cues removidos do projeto.

## Shortcuts avançados

| Shortcut | Function           | Script exc                                       |
| -------- | ------------------ | ------------------------------------------------ |
| 1        | Play Cue           | [[Add Cue.applescript]]                          |
| 2        | Stop Cue           | [[Add Cue.applescript]]                          |
| 3        | Pause Cue          | [[Add Cue.applescript]]                          |
| 4        | Reset              | [[Add Cue.applescript]]                          |
| 5        | Devamp             | [[Add Cue.applescript]]                          |
| 6        | Go-To              | [[Add Cue.applescript]]                          |
| 7        | Target             | [[Add Cue.applescript]]                          |
| 8        | Wait               | [[Add Cue.applescript]]                          |
| 9        | Memo Cue           | [[Add Cue.applescript]]                          |
| 0        | Script Cue         | [[Add Cue.applescript]]                          |
| ⇧⌥L      | Loudness cue set   | [[Level Normalize.applescript]]                  |
| ⇧⌥T      | Routing Templates  | [[Route cues to template.applescript]]           |
| X        | Move to cut list   | [[Move to Cut List.applescript]]                 |
| Space    | Skip disarmed cues | [[Skip Disarmed Cues.applescript]]               |
| ⇧⌥I      | Import scripts     | [[Import scripts as cues or linked.applescript]] |
shortcut: Op+[ --> DECREASE small
	Shft+Op+[ --> DECREASE large
	Op+] --> BUMP small 2,5db
	Shft+Op+] --> BUMP large 10db