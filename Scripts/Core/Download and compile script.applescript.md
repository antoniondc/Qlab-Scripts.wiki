---
description: Import all scripts to user library
author: Ben Smith
version: "2.3"
source: bensmithsound.uk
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

Download, Instalador e compilador de dos scripts dentro da repo [Qlab-Scripts](https://github.com/antoniondc/Qlab-Scripts.git)

---
## Usage

### How to Run

> [!help] Attention
> Caso voce execute o script de instalação duas vezes ele ira remover todos os arquivos instalados previamente e irá reinstalar todos novamente. Não modifique nem um arquivo instalado pelo script!
> 
> Recomendo que a partir do projeto modelo do instalado pelo script, copie e crie o seu próprio para não haver perda de dados.

1. Abra o arquivo em qualquer diretório do seu mac
2. Compile e execute o script
![[Captura de Tela 2025-07-11 às 2.12.20 AM.png]]

#### Metodo 1 - Recomendado
1. Compile e execute o script e escolha a opção `GitHub`
![Captura de Tela 2025-06-24 às 9 54 30 PM](https://github.com/user-attachments/assets/8a835135-03c4-46fa-a1ce-8f4124b8c2bb)
2. Escolha se deseja instalar o template
3. Escolha se deja re-instalar os scripts existentes
4. Ao final da instalação o script gera um popup com o relatório de execução

#### Metodo 2 - Recomendado
1. Compile e execute o script e escolha a opção `Local`
![Captura de Tela 2025-06-24 às 9 54 30 PM](https://github.com/user-attachments/assets/8a835135-03c4-46fa-a1ce-8f4124b8c2bb)
2. Escolha se deseja instalar o template
3. Escolha se deja re-instalar os scripts existentes
4. Ao final da instalação o script gera um popup com o relatório de execução 

---
### Parameters / User Variables

| Variable        | Type   | Default                                          | Description                     |
| --------------- | ------ | ------------------------------------------------ | ------------------------------- |
| githubRepoURL   | String | "https://github.com/antoniondc/Qlab-Scripts.git" | Github Repo                     |
| gitVersionToGet | String | "latest"                                         | "dev", "master" or specific tag |

---
## What It Does

- A partir da URL da propriedade `githubRepoURL` e da tag `gitVersionToGet` o script faz download e instala os scripts dentro da `~/Library/Script Libraries` e o [[Template|template]] dentro de `~/Library/Aplication Support/QLab/Templates` (Caso o usuario opte)
    
- Offline install, se o computador nao tiver com acesso a internet é possivel baixar o repositorio e instalar de maneira offline
    
- Mention any **limitations** or known issues.
     Dependendo do idioma configurado no sistema do seu mac a pasta
"Biblioteca" pode estar traduzida para o idioma escolhido. Se atente para o caminho de instalação

---
## Related Scripts

- [[Import scripts as cues or linked.applescript]]
    

---
## Credits

If adapted, credit the source/original author here.

Modified by Antonio (Qlab Advance Scripts Project)
