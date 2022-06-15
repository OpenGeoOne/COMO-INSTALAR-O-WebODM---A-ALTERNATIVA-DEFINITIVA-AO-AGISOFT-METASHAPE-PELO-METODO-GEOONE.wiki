# INSTALAÇÃO MANUAL(GRÁTIS) DO WEBODM NO LINUX(UBUNTU/DEBIAN)

---

## INFORMAÇÕES GERAIS SOBRE ESTE TUTORIAL

---

- Escolhemos o Ubuntu 22.04 Desktop amd64 por uma questão de popularidade da distro.

- Escolhemos o tutorial pelo terminal, pela facilidade e simplicidade do processo. 

- Escolhemos o tutorial Oficial da [documentação do WebODM](https://docs.opendronemap.org/installation/#linux) por encontrarmos nela um caminho simples e extremamente prático de instalação.
  => Você poderá entender melhor este tutorial se se atentar para o passo-a-passo do tutorial oficial, sabendo que são apenas 3 passos. Tire um tempo para ver os seguintes passos: "Step 1. Install Requirements", "Step 2. Check Additional Requirements" e "Step 3. Download and Launch WebODM".

![Instalação do WebODM no Linux](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/tutDocWeb.jpg)

- Um sumário desta instalação, usadas nas aulas da GeoOne, encontra-se no [WHIMSICAL](https://whimsical.com/05-instalacao-manual-do-webodm-no-linux-ubuntu-3UbMf9oAHoJ5HTADtjAZih@2Ux7TurymNYb6iy8XAJz)

---

## REQUISITOS PARA A INSTALAÇÃO DO WEBODM

Nas palavras do tutorial oficial:
"Existem quatro programas que precisam ser instalados: 

 -> Docker

 -> Git

 -> Python (2 ou 3)

 -> Pip

Não podemos cobrir o processo de instalação para todas as distribuições Linux existentes, então limitaremos as instruções àquelas que são distribuições oficialmente suportadas pelo docker. Em todos os casos, é apenas uma questão de abrir um prompt de terminal e digitar alguns comandos."








---

## INICIANDO O TUTORIAL:

---

ENTRE NO TERMINAL DO SO COMO SUPER-USUÁRIO:


  => Procure por TERMINAL em aplicativos no seu Ubuntu/Debian OU abra digitando o atalho: ` CTRL + ALT + T  `

  => Entre no modo SUPER-USUÁRIO -> Com o Terminal aberto digite o comando ` sudo su  ` e tecle ` ENTER  `. Será solicitado a senha do seu sistema operacional - Entre com a senha. O símbolo ` # ` aparecerá no final da linha indicando que agora você é um SUPER-USUÁRIO.


---

## PASSO 01: INSTALANDO REQUISITOS

---

### ESCOLHA O FLAYVOR DA SUA DISTRO

=> No caso do nosso tutorial, UBUNTU/DEBIAN:

![Instalação do WebODM no Linux](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/UBUNTU%20e%20DEBIAN.jpg)

### EXECUTE ESTES COMANDOS NO TERMINAL

**IMPORTANTE:** EXECUTE NA SEQUÊNCIA EM QUE APARECEM, UM APÓS O OUTRO, SIMPLESMENTE COPIANDO, COLANDO, DANDO ` ENTER ` E ESPERANDO.



1° ` sudo apt update ` 

2° ` curl -fsSL https://get.docker.com -o get-docker.sh `

OBS: Caso ao executar o comando acima apareça o seguinte erro:

![Instalação do WebODM no Linux](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/erro%20curl.jpg)

- Resolva como indica o próprio sistema - instalando o Curl - digite no terminal ` sudo apt install curl ` e ENTER.

- Digite `y ` para confirmar que quer continuar a instalação e tecle ENTER.

![Instalação do WebODM no Linux](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/erro%20curl%2002.jpg)

- Agora volte a aplicar o comando acima, isto é, o 2° ` curl -fsSL https://get.docker.com -o get-docker.sh `.


3° ` sh get-docker.sh `

**OBSERVAÇÃO:** NO ÚLTIMO COMANDO, O COMANDO ABAIXO, ACRESCENTAREMOS A VERSÃO DO PYTHON QUE IREMOS USAR(NO CASO, A VERSÃO 3), PARA ISSO, VAMOS 
REMOVER A PALAVRA `python ` E ACRESCENTAREMOS UM "3" NO FINAL DO COMANDO ORIGINAL: (veja execute o comando abaixo)


4° ` apt install -y git python3-pip `


---

## PASSO 02: INSTALANDO UM REQUISITO ADICIONAL

---
VOCÊ PODE PRECISAR INSTALAR ESSE COMPLEMENTO "DOCKER COMPOSE":
Nas palavras do tutorial oficial "Além dos três programas acima, o script **dockercompose** também é necessário. Às vezes já está instalado com o docker, mas às vezes não é."

Instale-o com um único comando:

1° ` sudo pip install docker-compose `

Então o Docker-Compose foi instalado na sua versão mais atual.


---

## PASSO 03: BAIXAR E INICIAR O WebODM

---
Chegamos no último passo da instalação


![Instalação do WebODM no Linux](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/Baixar%20e%20iniciar%20o%20WebODM.jpg)


### CLONE O WEBODM

IMPORTANTE: ANTES DE CLONAR, SAIBA QUE A PASTA EM QUE VOCÊ ESTIVER NO TERMINAL PARA EXECUTAR O COMANDO, SERÁ O LOCAL ONDE FICARÁ INSTALADO O WEBODM. 
No caso deste tutorial instalaremos o WebODM no usuário GeoOne mesmo, isto é, onde já estávamos. Veja na imagem abaixo o local(em amarelo) e o comando executado(em magenta):

![Instalação do WebODM no Linux](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/Baixar%20e%20iniciar%20o%20WebODM%2002.jpg)

=> Segue o primeiro comando:

1° ` git clone https://github.com/OpenDroneMap/WebODM `

=> Entre na Pasta criada para o repositório, simplesmente digitando o próximo comando:

2° ` cd WebODM `

=> Instale o WebODM com o próximo comando:

3° ` ./webodm.sh start `


**### FECHE IMEDIATAMENTE O TERMINAL, SEM EXECUTAR OUTRO COMANDO, SEM COLAR NADA E REINICIE O COMPUTADOR.**

---


## TESTE O SEU WEBODM

**IMPORTANTE: COM ESSA INSTALAÇÃO, O DOCKER DEVE ESTAR RODANDO AUTOMATICAMENTE ASSIM QUE O SEU LINUX FOR INICIADO - O WEBODM SÓ FUNCIONARÁ COM O DOCKER ATIVO!**

#### 1. Abra o Navegador e entrar no WebODM cole o endereço `http://localhost:8000` na barra de url e tecle ENTER. (Para o meu caso, usarei o firefox - atualizado) 


![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox01.jpg)



#### 2. Caso seja a primeira vez que você abre o WebODM no seu navegador, crie um usuário.(Digite o nome de sua preferência e a senha)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox03.jpg)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox04.jpg)


#### 3. Caso seja a primeira vez que você abre o WebODM no seu navegador, sugerimos que você adicione a página em favoritos para não precisar digitar o endereço toda vez que tiver de entrar.

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox05.jpg)


#### 4. FAÇA UM PROCESSAMENTO TESTE:

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE-PELO-METODO-GEOONE/blob/main/Firefox07b.jpg)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox08.jpg)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox09.jpg)

---

PARABÉNS! VOCÊ INSTALOU O WEBODM COM SUCESSO!



