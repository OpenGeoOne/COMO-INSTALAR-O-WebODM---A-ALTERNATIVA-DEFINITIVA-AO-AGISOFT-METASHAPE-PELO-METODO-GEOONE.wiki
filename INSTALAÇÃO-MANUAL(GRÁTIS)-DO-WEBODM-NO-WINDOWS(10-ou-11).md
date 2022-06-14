

## INSTALAÇÃO DO WEBODM NO WINDOWS(10 ou 11)
    

### 1. REQUISITOS E PREPARAÇÃO PARA INSTALAÇÃO


**IMPORTANTE**: Estes requisitos podem mudar no decorrer da evolução do software, faz-se necessária, portanto, a verificação junto aos sites oficiais, tanto do [WebODM](https://www.opendronemap.org/webodm/download/), quanto dos listados abaixo. 

***

**BACK-END e SOFTWARES EXIGIDOS:**


- [WSL 2](https://docs.microsoft.com/pt-br/windows/wsl/install). Um subsistema Linux no Windows

- [DOCKER DESKTOP](https://docs.docker.com/desktop/windows/install)

- [GIT](https://git-scm.com/downloads)



***

**SISTEMA:**

Lembrando que será necessária a virtualização do sistema e a instalação do backend WSL2 e isso exigirá:

- Para o Windows 11 64-bit: Home ou Pro a versão 21H2 ou mais novo, ou Enterprise/Education com as versões 21H2 ou mais novo;
- Para o Windows 10 64-bit: pode ser Home ou Pro 21H1 com a build 19043 ou mais alta, ou Enterprise/Education 20H2 com build 19042 mais nova.

***

**HARDWARE:**

- PC ou Notebook com processador de 64bits com possibilidade de virtualização.

- 16GB de memória RAM(recomenda-se mais), pois parte da memória estará dedicada ao Docker Desktop(veja documentação des app).

- HD (preferivelmente um SSD) de 120GB acima(100GB é para processamentos pequenos).

    • Não é exigido um Graphic Card(Placa de Vídeo).
    • Não é possível instalar em sitemas de 32bits.


---
### 2. COMO VERIFICAR AS CONFIGURAÇÕES DO SEU COMPUTADOR

Tanto no Windows 10 quanto no 11, duas formas fáceis de verificar as configurações de seu computador são:


a) Clique com o botão direito do mouse sobre INICIAR(Bandeira do Windows) e escolhas `SISTEMA`.



b) Clique com o botão esquerdo do mouse sobre INICIAR(Bandeira do Windows) e digite `Informações do Sistema` e em `Resumo do Sistema`.


Faça a comparação com os itens requeridos (1).


### 3. PREPARE O COMPUTADOR



##### 3.1. Habilite a virtualização do seu sistema

a) Para saber se a BIOS está virtualizada 

- Clique com o botão direito do mouse sobre INICIAR(Bandeira do windows) e escolha `Gerenciador de Tarefas`. Clique na ába `Desempenho`, depois `CPU` e veja se a `Virtualização` está `Habilitada`. 

![Gerenciador de Tarefas](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/gerenciador%20de%20tarefas.jpg)

Caso não esteja Habilitada vá para o item (b). Se Habilitada, vá para o item (c) abaixo. 


b) Habilitação Pela UEFI (ou Bios): 

=> O procedimento mais adequado de virtualização do sistema pela Bios é pesquisando como fazê-lo no modelo de sua placa-mãe. Em regra geral, reinicie o computador e na inicialização da BIOS tecle `Delete` para entrar na configuração. Em configuração, vá a Avançado, em seguida CPU e procure por virtualização. Nas opções, escolha Enabled. Salve e saia para reiniciar o computador já virtualizado.

[ENCONTRE AQUI UM TUTORIAL NO SITE DA MICROSOF QUE PODE AJUDÁ-LO](https://support.microsoft.com/pt-br/windows/habilitar-a-virtualiza%C3%A7%C3%A3o-windows-11-pcs-c5578302-6e43-4b4b-a449-8ced115f58e1)
 


- Você também pode habilitar pelo PowerShell do Windows 10 ou do Terminal de Comandos do Windows 10. Lembre-se de acessá-los como Administrador - [CLIQUE AQUI](https://docs.microsoft.com/pt-br/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v).


##### 3.2.  CHECK OS RECURSOS ATIVOS DO SISTEMA

- Clique com o botão esquerdo do mouse sobre INICIAR(Bandeira do Windows) e digite `ativar ou desativar recursos do Windows`

![](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Captura%20de%20Tela%20(2).png)

- Marque os recurso de Hyper-V, Maquina virtual e Subsistema(Certamente você terá que reiniciar a máquina após confirmar estes recursos)

![](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/recursosAtivados.jpg)


##### 3.3. ATUALIZE O SISTEMA

- Clique com o botão esquerdo do mouse sobre INICIAR(Bandeira do Windows) e digite `Verificar se há atualização`, clique em `Abrir`.

- Clique em `Verificar se há atualizações`

![](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/atualiza%C3%A7%C3%A3o.jpg)

Se houver atualizações realize-as e reinicie o computador

---

### 4. INSTALE OS PROGRAMAS NECESSÁRIOS

Daqui em diante seguiremos o tutorial oficial que está [AQUI](https://github.com/OpenDroneMap/WebODM/#getting-started)


##### 1) INSTALE O DOCKER PRIMEIRO:

COM BASE NESTAS ORIENTAÇÕES DA PÁGINA OFICIAL, O DOCKER DESKTOP É SUFICIENTE PARA TODAS INSTANCIAS DO DOCKER.

=> Windows users should install [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows) and 1) make sure Linux containers are enabled (Switch to Linux Containers...), 2) give Docker enough CPUs (default 2) and RAM (>4Gb, 16Gb better but leave some for Windows) by going to Settings -- Advanced, and 3) select where on your hard drive you want virtual hard drives to reside (Settings -- Advanced -- Images & Volumes).
 
- Sendo assim, baixe o [DOCKER DESKTOP AQUI](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)

- Dê um clique duplo no arquivo de instalação do Docker Desktop e quando o Windows pedir permissão, conceda para iniciar o Assistente de instalação.

- Na página inicial, deixe as opções marcadas e clique em OK (Imagem abaixo)

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker01.jpg)

- O Docker será Instalado automaticamente(imagem abaixo)

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker02.jpg)

- Quando terminar, o Assistente mostrará uma tela de confirmação(imagem abaixo)

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker03.jpg)

- Em sua Área de Trabalho, dê um clique duplo no atalho do Docker Desktop para inicia-lo pela primeira vez(imagem abaixo)

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker04.jpg)

- Na próxima tela(ver imagem abaixo), marque `I Accept the Terms` e clique em `Accept`:

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker05.jpg)

- O Docker será iniciado e você pode ver o tutorial(clicando em Start...) ou pular o tutorial(clicando em Skip Tutorial):

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker06.jpg)

- Observe que no canto esquerdo inferior existe uma barra verde com o simbolo de uma baleia - isto significa que o Docker está Ativo e pronto pra uso. Já no canto superior direito há uma engrenagem - Clique nela para acessar as configurações do Docker:

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker07.jpg)

- OBSERVAÇÃO IMPORTANTE: Todas as configurações padrão do docker devem ser mantidas, mas houver em algum processamento do WebODM algum problema de memória ram, você pode corrigir acessando essas configurações em `Resources` -> `Advanced` e ver as orientações de como mudar a memória no arquivo `wslconfig`(link para o artigo oficial do Windows). 
DEIXO UM TUTORIAL EM VÍDEO PARA VOCÊ FAZER ESSA MUDANÇA [AQUI](https://www.youtube.com/watch?v=e_3Fbwb2R0E&t=13s)

![Instalar Docker Desktop para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker07.jpg)


- OBSERVAÇÃO IMPORTANTE: Deixe o Docker Desktop aberto para prosseguirmos na instalação. O WEBODM SÓ FUNCIONA COM O DOCKER DESKTOP ABERTO!


##### 2) INSTALE O GIT EM SEGUIDA:

- Baixe o GIT [AQUI](https://git-scm.com/download/win)

- Clique no instalador para dar início a instalação e dê as permissões para o instalador, este aparecerá com a tela conforme imagem abaixo, daí, clique em `Next` EM TODAS AS OPÇÕES:

![Instalação do GIT para o WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/git01.jpg)

- Por fim, clique em `Install` e o Instalador procederá a instalação:

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE)

![instalar Git para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/git03.jpg)


- Se tudo ocorreu tranquilo, desmarque as opções na tela final e clique em `Finish`. O GIT está instalado.


![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/git04.jpg)




---


### 5. INSTALANDO O WEBODM

#### 1) CLONE O WEBODM DO REPOSITÓRIO
Há duas formas de fazer isso: 

a) Pelo Bash do Git(esta é a forma do tutoria oficial) 

b) Pelo GIT GUI(Usando a Interface de usuário)

Ambas são a mesma coisa, mas por uma questão visual usaremos a segunda. Para tanto proceda os seguintes passos:

- Clique com o botão esquerdo do mouse no INICIAR(Bandeira do Windows) e digite `GIT GUI` e clique em abrir:

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2001.png)

- Na tela do GIT GUI, Clique em `CLONE EXISTING REPOSITORY`:

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2002.jpg)

- Copie o endereço do repositório, este ` https://github.com/OpenDroneMap/WebODM ` e cole na URL do Git Gui:

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2003.jpg)

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2004.jpg)

- Escolha a unidade de disco em que você vai instalar e coloque o endereço dando o nome da nova pasta onde será instalado:

-> LEMBRANDO QUE A UNIDADE DO SSD DEVE TER PELO MENOS 100GB LIVRES

-> VOCÊ DEVE INSTALAR NO DIRETÓRIO RAIZ, FICANDO ASSIM: `X:\` + `NOMEDAPASTAQUESERÁCRIADA`.

No meu caso, vou instalar na Unidade `C:/` e o nome da pasta eu quero que seja `WebODM` - daí ficará assim: `C:\WebODM` (veja a imagem abaixo)

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2005.jpg)

- Em seguida clique em `CLONE` e o GIT buscará o WebODM no repositório:

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2006.jpg)

- Quando terminar de clonar aparecerá esta tela:

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2007.jpg)

#### 2) ACESSE A PASTA ONDE FOI INSTALADO O WEBODM

- Clique em `Repository` e em seguida em `Git Bash` para o próximo passo:


![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/git%20gui%2008.png)

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2009.jpg)


- Com o Bash do Git aberto, digite o comando `cd`, dê um espaço e digite o endereço da pasta que você mandou criar. No meu caso ficará assim: `cd C:\WEBODM` . Digite o comando e dê um ENTER:


![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2010.jpg)
 

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2011.jpg)


#### 3) INSTALE O WEBODM


AGORA VAMOS INSTALAR O WEBODM:

- Ainda no Bash do Git, Digite o seguinte comando na linha de comando: `./webodm.sh start` (sem as aspas e sem espaço) e dê um ENTER.
OBSERVE COMO FICARÁ:

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2012.jpg)

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2013.jpg)

- OBS: Esta parte demora um pouco mais que as anteriores e nesse intervalo, o Docker Desktop pode fazer o pedido de acesso à rede. Clique em Permitir.

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2014.jpg)

- Ao final, tudo dando certo, serão exibidas as seguintes mensagens no fim do Bash:

Uma de cor verde:  "Congratulations!" - significa que tudo deu certo.

Outra de cor amarela avisando qual o endereço do WebODM no seu Navegador de internet: `http://localhost:8000`

![Instalar GIT para WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/GIT%20GUI%2015.jpg)

---

### 6. TESTE O WEBODM

Para realizar nosso teste, vamos reiniciar o computador e fazer como se estivéssemos num dia normal de trabalho. Siga também esses passos:

#### 1. Inicie o DOCKER DESKTOP: 

Quando o Docker Desktop ficar com a barra verde(canto esquerdo inferior) está pronto para uso.

Mas pode ocorrer de o Docker Desktop não estar rodando o WebODM e então não vai funcionar. Você pode conferir no Docker - na aba `Containers` - e expandir os processos para ver quais estão rodando(running) ou não:

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker%20run01.jpg)

Para colocar todos para rodar, expandir os processos e dar um Start(veja na imagem onde clicar):

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker%20run02.jpg)

Tornando todos os processos rodando(running), assim:

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/docker%20run03.jpg)


**IMPORTANTE: O DOCKER DESKTOP DEVE ESTAR RODANDO O CONTAINER ENQUANTO O WEBODM ESTIVER EM USO!**


#### 2. Abra o Navegador e entrar no WebODM cole o endereço `http://localhost:8000` na barra de url e tecle ENTER. (Para o meu caso, usarei o firefox - atualizado) 


![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox01.jpg)

#### 3. Caso seja a primeira vez que você abre o WebODM no seu navegador, crie um usuário.(Digite o nome de sua preferência e a senha)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox03.jpg)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox04.jpg)


#### 4. Caso seja a primeira vez que você abre o WebODM no seu navegador, sugerimos que você adicione a página em favoritos para não precisar digitar o endereço toda vez que tiver de entrar.

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox05.jpg)


## 7. FAÇA UM PROCESSAMENTO TESTE:

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox07.jpg)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox08.jpg)

![WebODM](https://github.com/IltonMarcos/COMO-INSTALAR-O-WebODM---A-ALTERNATIVA-DEFINITIVA-AO-AGISOFT-METASHAPE/blob/main/Firefox09.jpg)

PARABÉNS! VOCÊ INSTALOU O WEBODM COM SUCESSO!

