**# COMO EXECUTAR COMANDOS BÁSICOS PARA SOLUÇÃO DE PROBLEMAS DO WEBODM(INSTALAÇÃO MANUAL) NO WINDOWS**


**## APRESENTAÇÃO DO CASO:**

=> Na página de instalação Manual do WebODM([clique aqui para acessá-la](https://docs.opendronemap.org/installation/#windows)), você encontra uma lista de comandos básicos capaz de resolver os principais problemas do WebODM instalado com Docker:

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/Comandos%20B%C3%A1sicos%20para%20Solucionar%20Problemas%20do%20WebODM%203.jpg)



**## I - RESUMO DOS COMANDOS BÁSICOS PARA SOLUÇÃO DE PROBLEMAS:**


- a) COMANDO PARA INICIAR O WEBODM E CONFIGURAR UM NÓ DE PROCESSAMENTO PADRÃO (node-odm-1):
` ./webodm.sh start  `

- b) COMANDO PARA PARAR O WEBODM:
` ./webodm.sh stop  `

- c) COMANDO PARA REINICIAR O WEBODM: (útil se as coisas ficarem travadas)

` ./webodm.sh restart  `

- d) COMANDO PARA REDEFINIR A SENHA DE USUÁRIO ADMINISTRADO SE VOCÊ A ESQUECER:

` ./webodm.sh resetadminpassword newpass  `

- e) COMANDO PARA ATUALIZAR TODO O WEBODM:

` ./webodm.sh update  `

- f) COMANDDO PARA ARMAZENAR OS RESULTADOS DO PROCESSAMENTO NUMA PASTA ESPECIFICADA EM VEZ DA PASTA PADRÃO(que é dentro do Docker)

` ./webodm.sh restart --media-dir C:/caminho/daPastaDe/resultados_webodm  `


- g) Existem vários outros comandos que você pode usar, juntamente com diferentes sinalizadores. Os sinalizadores são parâmetros passados ​​para o comando ./webodm.sh e geralmente são prefixados com “–”. O sinalizador de porta , por exemplo, instrui o WebODM a usar uma porta de rede diferente:

` ./webodm.sh start --port 80  `

- h) COMANDO PARA VER TODAS AS OPÇÕES DE AJUDA:

` ./webodm.sh --help  `


**## II - ONDE EXECUTAR OS COMANDOS**


### 1. NO WINDOWS, ABRA O `DOCKER` E O MANTENHA RODANDO O WEBODM

NO WINDOWS:
![Atualizando o WebODM Manual](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/ATUALIZANDO%20WEBODM%20NO%20WINDOWS.jpg)


### 2. ABRA O TERMINAL PARA INSERIR OS COMANDOS. NO WINDOWS USE O ` GIT BASH `, NO LINUX E MACOS, USE O TERMINAL.

![Atualização do Webodm](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/ABRIR%20O%20GIT%20BASH.png)

### 3. NO TERMINAL (WINDOWS, ` GIT BASH `), ENTRE NA PASTA ONDE VOCÊ INSTALOU SEU WEBODM DENTRO DO SEU HD/SSD (No meu caso: C:\WebODM). Para isso use o comando `cd ` ficando assim para mim: 

`cd C:\WebODM `


![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/git%20bash%20aberto.jpg)

Digite o comando "cd X:\SEULOCALDEINSTALAÇÃODOWEBODM" e tecle "ENTER"

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/comando%20cd%20no%20git%20bash.jpg)

### 4. AINDA NO TERMINAL (NO WINDOWS, ` GIT BASH `), COPIE O COMANDO QUE VOCÊ QUER UTILIZAR(LISTA DOS COMANDOS NO TÓPICO I-) E COLE NO GIT BASH E TECLE "ENTER"(para meu exemplo, usarei o comando para atualização do WebODM): 

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/ATUALIZANDO%20WEBODM%20NO%20WINDOWS%202.jpg)

OBS: Para executar qualquer outro comando, basta fazer o mesmo: Copiar, colar no GIT BASH como feito acima, teclar "ENTER" e aguardar.

Ilton Freitas

Visite a www.geoone.com.br


