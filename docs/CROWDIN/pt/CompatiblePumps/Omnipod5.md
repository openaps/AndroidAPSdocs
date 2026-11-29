(omnipod5)=
# Omnipod 5

Estas instruções são para usar Pods **Omnipod 5** com o **AAPS**.

```{admonition} In development
:class: warning
O controlador Omnipod 5 está em desenvolvimento. Ainda não faz parte de uma versão lançada do **AAPS** e só funciona em versões de teste. Os ecrãs e os passos desta página ainda podem mudar antes do lançamento.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Como o AAPS usa a Omnipod 5

O controlador Omnipod 5 funciona quase da mesma forma que o [controlador Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- O **AAPS** liga-se ao Pod através do Bluetooth do telefone. Não é preciso RileyLink nem outro dispositivo de ponte.
- O **AAPS** só se liga para enviar um comando (por exemplo, um bólus ou uma **basal temporária**) ou para ler o estado do Pod, e desliga-se logo a seguir.
- O **AAPS** controla o Pod como uma bomba normal: define as taxas basais, as **basais temporárias**, os bólus e os **SMB**. O modo automático do próprio Pod nunca é usado.
- As doses e os limites são os mesmos da DASH: bólus em passos de 0,05 U, taxas basais em passos de 0,05 U/h (mínimo 0,05 U/h), **basais temporárias** até 30 U/h durante até 12 horas.
- Os bólus prolongados não são suportados.

A principal diferença em relação à DASH é o **certificado pessoal**. O **AAPS** precisa dele para emparelhar com um Pod Omnipod 5. Obtém-no uma única vez, antes de ativar o primeiro Pod, ao iniciar sessão com a sua conta GitHub (ver [Obter o seu certificado Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Requisitos

- Pods Omnipod 5.
- Um telefone Android compatível com Bluetooth Low Energy (ver [Telefones](../Getting-Started/Phones.md)).
- Uma versão do **AAPS** que inclua o controlador Omnipod 5.
- Uma [conta GitHub](#omnipod5-github-account) com um endereço de e-mail verificado e com pelo menos 7 dias.
- Uma ligação à Internet no telefone na primeira vez que ativar um Pod.
- Um [monitor contínuo de glicose (CGM)](../Getting-Started/CompatiblesCgms.md) suportado, ligado ao **AAPS** como habitualmente.

### Segurança primeiro

Não ligue o **AAPS** a um Pod pela primeira vez sem ter:

1. Pods de reserva (3 ou mais).
2. Insulina e material de reserva para injeções.
3. Um PDM Omnipod 5 ou uma app Omnipod 5 a funcionar, para o caso de o **AAPS** falhar.

### O Pod só comunica com o AAPS

O dispositivo que ativa um Pod é o único dispositivo que o pode controlar. Depois de o **AAPS** ativar um Pod, não pode usar o seu PDM ou a app Omnipod 5 com esse Pod. Mesmo assim, guarde o PDM ou a app, como reserva para o próximo Pod.

### O Pod continua a administrar insulina sem o AAPS

Na ativação, o **AAPS** programa no Pod as taxas basais do seu [**Perfil**](../SettingUpAaps/YourAapsProfile.md) ativo. As **basais temporárias** definidas pelo **AAPS** duram um tempo limitado. Se o telefone perder o contacto com o Pod, o Pod volta a estas taxas basais quando a **basal temporária** terminar.

### Limites do perfil

Aplicam-se os mesmos limites da DASH:

- Os perfis do **AAPS** só suportam taxas basais que começam à hora certa. Uma taxa que começa às 09:30 tem de ser mudada para as 09:00 ou para as 10:00.
- Taxas basais de 0 U/h não são suportadas num **Perfil**. Em vez disso, use uma **basal temporária** de zero, **Desligar bomba** ou **Suspender loop**.

(omnipod5-select)=
## Selecionar a Omnipod 5 no AAPS

1. Abra o **menu** (☰) no canto superior esquerdo do ecrã principal e selecione **Configuração**.
2. Toque em **Bomba** e selecione **Omnipod 5** (*«Integração para a Omnipod 5.»*).
3. O cartão **Omnipod 5** mostra agora dois botões:
   - **Definições** abre as [definições da Omnipod 5](#omnipod5-settings).
   - **Abrir plugin** abre o [ecrã da bomba Omnipod 5](#omnipod5-pump-screen).

![O plugin Omnipod 5 selecionado em Configuração > Bomba](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## O ecrã da bomba Omnipod 5

Abra-o com **Gerir** > **Bomba**, ou com **Abrir plugin** no cartão **Omnipod 5**. É aqui que ativa e desativa os Pods, atualiza o estado do Pod e consulta o histórico do Pod.

Sem um Pod ativo, o campo **Estado do Pod** mostra **Nenhum Pod Ativo** e é mostrado o botão **Ativar Pod**:

![O ecrã da bomba Omnipod 5 sem um Pod ativo](../images/v4/Pumps/omnipod5_pump_screen.png)

Com um Pod ativo, o ecrã mostra as informações do Pod e o botão **Desativar Pod**:

![O ecrã da bomba Omnipod 5 com um Pod ativo](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Os campos e os botões são os mesmos do ecrã da bomba DASH: ver [Campos](#omnipod-dash-tab) e a lista de botões a seguir. Algumas notas:

- O **Estado da administração** só é mostrado nas versões com modo engenheiro.
- O **Reservatório** mostra *Mais de 50,00 U restantes* até o Pod ter menos de 50 unidades. Depois mostra a quantidade exata.
- Após uma falha do Pod, o campo **Notificação do PDM** mostra a falha da mesma forma que a app Omnipod 5 a mostraria, por exemplo *Bloqueio detetado*, *Pod sem insulina*, *Pod expirado*, *Pod desligado* ou *Erro do Pod*.
- Não há nenhum botão para suspender o Pod. Para parar a administração de insulina durante algum tempo, defina uma **basal temporária** de zero.

O ícone **Definições** (roda dentada) no canto superior direito abre as [definições da Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Obter o seu certificado Omnipod 5

O **AAPS** precisa de um certificado pessoal para emparelhar com Pods Omnipod 5. Obtém-no uma única vez, ao iniciar sessão com o GitHub. Depois disso, pode ativar novos Pods sem ligação à Internet.

Não tem de iniciar este passo sozinho: quando prime **Ativar Pod** e ainda não há nenhum certificado instalado, o **AAPS** abre primeiro o ecrã **Importar certificado**.

(omnipod5-github-account)=
### A sua conta GitHub

Use a conta GitHub que usa para compilar o **AAPS**. A conta tem de:

- ter um **endereço de e-mail verificado**: tem de ter clicado na ligação de confirmação que o GitHub lhe enviou,
- ter pelo menos **7 dias**.

Se ainda não tem uma conta GitHub, veja [Compilar o AAPS](../SettingUpAaps/BuildingAaps.md). Crie-a pelo menos uma semana antes de começar a usar a Omnipod 5.

### Passos

1. Verifique se o telefone está ligado à Internet. Abra o ecrã da bomba Omnipod 5 e prima **Ativar Pod**.

   Se não houver ligação à Internet, o **AAPS** mostra *Não foi possível ligar. É necessária uma ligação à Internet para obter o seu certificado Omnipod 5.* Ligue o telefone à Internet e prima **Tentar novamente**.

   ![O ecrã Importar certificado sem ligação à Internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. O ecrã **Importar certificado** abre e carrega a página **Connect O5 to AAPS**. Leia-a e prima **Sign in with GitHub** (iniciar sessão com o GitHub).

   O seu início de sessão no GitHub só é usado para este passo. Não é guardado pelo **AAPS**.

   ![A página Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Abre-se a página de início de sessão do GitHub: *Sign in to GitHub to continue to OSAID Keymanager*. O OSAID Keymanager é o serviço que emite o seu certificado. Introduza o seu nome de utilizador ou endereço de e-mail do GitHub e a sua senha, e prima **Sign in**.

   ![A página de início de sessão do GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Se usa a autenticação de dois fatores no GitHub, confirme o início de sessão da forma habitual. Por exemplo, abra a app GitHub Mobile e introduza os dígitos mostrados no telefone.

   ![A página de autenticação de dois fatores do GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Durante um momento, é mostrado *You are being redirected to the authorized application*. Aguarde: não precisa de tocar na ligação.

   ![A página de redirecionamento](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. O **AAPS** mostra *Certificado Omnipod 5 importado* e o assistente de ativação abre no passo **Encher Pod**. Continue com [Ativar Pod](#omnipod5-activate-pod), passo 2.

O GitHub envia-lhe um e-mail a dizer que uma aplicação de terceiros (*OSAID Keymanager*) com o âmbito *user:email* foi autorizada para a sua conta. Isto é normal: o serviço só lê o seu endereço de e-mail para verificar a sua conta.

![O e-mail do GitHub depois de iniciar sessão](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
O certificado é guardado encriptado no telefone. Não faz parte das definições exportadas. Depois de reinstalar o **AAPS** ou num telefone novo, o **AAPS** pede-lhe que inicie sessão com o GitHub outra vez da próxima vez que premir **Ativar Pod**. Verifique se o telefone tem ligação à Internet nesse momento.
```

(omnipod5-activate-pod)=
## Ativar Pod

1. Abra o ecrã da bomba Omnipod 5 (**Gerir** > **Bomba**) e prima **Ativar Pod**.

   Na primeira vez, o **AAPS** pede-lhe primeiro que [obtenha o seu certificado](#omnipod5-certificate).

   Se nunca ativou um **Perfil** no **AAPS**, o assistente mostra primeiro o passo **Perfil necessário**: selecione o perfil a aplicar na ativação e continue.

2. No passo **Encher Pod**, encha um Pod novo com insulina suficiente para 3 dias, **pelo menos 80 unidades**. Espere ouvir dois beeps do Pod: significam que o mínimo de 80 unidades foi enchido. Esvazie completamente a seringa de enchimento, mesmo depois dos dois beeps. Ainda não retire a tampa da agulha do Pod.

   ***NOTA:** A purga do Pod usa cerca de 3–10 unidades. Tenha isto em conta quando calcular a insulina de que precisa para 3 dias.*

   Mantenha o Pod novo perto do telefone e prima **Seguinte**.

   ![O passo Encher Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Se usar mais do que uma insulina no **AAPS**, aparece o passo **Selecionar insulina**. **Será ativada** mostra a insulina que o **AAPS** vai usar. Se encheu o Pod com outra insulina, prima **Trocar** e selecione-a. O **AAPS** aplica uma **Troca de Perfil** com esta insulina quando a ativação terminar. Prima **Seguinte**.

   ![O passo Selecionar insulina](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. No passo **Inicializar Pod**, o **AAPS** emparelha-se com o novo Pod e purga-o. Ouve um clique e depois uma série de tiques enquanto o Pod faz a purga. Quando terminar, aparece o botão **Seguinte**. Prima **Seguinte**.

   ![O passo Inicializar Pod durante o emparelhamento](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![O passo Inicializar Pod quando terminou](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Se for mostrado um erro como *A pesquisa falhou* ou *Foram encontrados demasiados Pods*, prima **Tentar Novamente**. No caso de *Foram encontrados demasiados Pods*, afaste-se primeiro de outros Pods que estejam à espera de ser ativados.

5. Se gere a rotação dos locais da bomba no **AAPS** (**Gerir a rotação dos locais da bomba** nas definições de [Rotação dos locais](#Aapsscreens-site-rotation)), aparece o passo **Local de inserção**. Toque no diagrama do corpo onde vai colocar o Pod e prima **Seguinte**, ou prima **Saltar**.

   ![O passo Local de inserção](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Prepare o local de infusão: lave as mãos, limpe a pele com água e sabão ou com um toalhete com álcool, e deixe-a secar completamente.

   No passo **Colocar o Pod**, retire a tampa da agulha do Pod. Se a cânula ou outra coisa estiver a sair do Pod, **PARE**: prima **Cancelar** e comece de novo com um Pod novo. Se tudo parecer normal, retire o papel que protege o adesivo e cole o Pod no local escolhido. Prima **Seguinte**.

   ![O passo Colocar o Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Uma caixa de diálogo pede-lhe que confirme: *Quando premir OK, a cânula será inserida.* **Prima OK só quando o Pod estiver colado ao corpo.**

   ![A confirmação antes de a cânula ser inserida](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. No passo **Inserir Cânula**, o **AAPS** define o seu horário basal e o Pod insere a cânula. Isto pode demorar 1–2 minutos. Quando a cânula estiver inserida, aparece o botão **Seguinte**. Prima **Seguinte**.

   ***NOTA:** Apertar a pele perto do Pod antes de a cânula ser inserida ajuda a cânula a entrar suavemente.*

   ![O passo Inserir Cânula em curso](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![O passo Inserir Cânula quando terminou](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Aparece o passo **Pod Ativado**. Verifique se a cânula foi bem inserida. Mude o Pod se achar que não foi. Prima **Concluir**.

   ![O passo Pod Ativado](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. O ecrã da bomba mostra agora o seu Pod ativo, com o **Estado do Pod** *A correr*. **Ativar Pod** é substituído por **Desativar Pod**: tem de desativar o Pod ativo antes de poder ativar um novo.

    ***NOTA:** Exporte as suas definições depois de cada ativação de um Pod e copie o ficheiro para um local seguro fora do telefone (ver [Exportar definições](../Maintenance/ExportImportSettings.md)).*

Se uma ativação parou depois de o Pod ter feito a purga, premir **Ativar Pod** continua a partir do passo **Colocar o Pod**.

(omnipod5-daily-use)=
## Desativação, alertas e histórico do Pod

Funcionam da mesma forma que com a DASH:

- [Desativar Pod](#omnipod-dash-deactivate-pod), e [Descartar um Pod](#omnipod-dash-discard-pod) quando o Pod já não responde.
- [Retomar a administração de insulina](#omnipod-dash-resuming-insulin-delivery) quando a administração ficou suspensa depois de uma **Troca de Perfil**.
- [Silenciar os alertas do Pod](#omnipod-dash-silencing-pod-alerts) para os alertas de expiração e de reservatório baixo.
- [Ver o histórico do Pod](#omnipod-dash-view-pod-history), incluindo os pequenos bólus de *Correção basal* que o controlador envia sozinho.

Um Pod expira 72 horas após a ativação (**Pod Expira**). Continua a administrar insulina durante um período de tolerância de 8 horas e para no **Fim definitivo do Pod**, 80 horas após a ativação.

(omnipod5-settings)=
## Definições da Omnipod 5

Abra-as com o ícone **Definições** (roda dentada) no ecrã da bomba Omnipod 5, ou com **Definições** no cartão **Omnipod 5** em **Configuração** > **Bomba**.

As definições são as mesmas da DASH, em três secções:

- [Beeps de Confirmação](#omnipod-dash-settings): beeps do Pod para bólus, basal, **SMB** e **basal temporária**.
- **Alertas**: o lembrete de expiração, o alerta de expiração e o alerta de reservatório baixo. Quando os muda com um Pod ativo, o **AAPS** envia as novas definições de alertas para o Pod.
- **Notificações**: se o **AAPS** toca um som quando não tem a certeza se uma **basal temporária**, um **SMB** ou um bólus foi administrado, e quando a administração é suspensa.

Não há uma secção **Definições avançadas**: o emparelhamento Bluetooth (bonding) não está disponível para a Omnipod 5.

(omnipod5-troubleshooting)=
## Resolução de Problemas

A maioria dos problemas é igual à da DASH: ver [Resolução de Problemas](#omnipod-dash-troubleshooting) e [Problemas relacionados com o Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Os problemas seguintes são específicos da Omnipod 5.

### Problemas com o certificado

- *Não foi possível ligar. É necessária uma ligação à Internet para obter o seu certificado Omnipod 5.*: ligue o telefone à Internet e prima **Tentar novamente**.
- O início de sessão no GitHub é recusado: verifique se o endereço de e-mail da sua conta GitHub está verificado e se a conta tem pelo menos 7 dias.
- *Erro ao importar o certificado* ou *Não foi possível importar o certificado. Tente novamente.*: volte ao ecrã da bomba e prima outra vez **Ativar Pod**.
- *O WebView deste dispositivo não suporta a ponte de certificados.*: atualize o **Android System WebView** a partir da Google Play Store e tente novamente.

### Comandos incertos

Se o telefone perder o contacto com o Pod durante o envio de um comando, o **AAPS** pode não ter a certeza se o comando foi executado. Nesse caso, mostra uma notificação, por exemplo *Não foi possível verificar se o bólus SMB (0,55 U) teve sucesso. Atualize o estado do Pod para confirmar ou negar este comando.*

Prima **Atualizar** no ecrã da bomba Omnipod 5 quando o Pod estiver ao alcance. Enquanto o comando incerto não for confirmado ou negado, o **AAPS** não envia novos bólus nem **basais temporárias** (*Não foi possível confirmar uma dose anterior com o Pod, por isso não foi enviada uma nova.*).

### Falhas do Pod

Quando um Pod falha, para de administrar insulina e emite beeps. O **AAPS** mostra uma notificação com o código da falha. O campo **Notificação do PDM** no ecrã da bomba diz-lhe o que aconteceu, tal como a app Omnipod 5 faria, por exemplo *Bloqueio detetado. A administração de insulina parou. Mude o Pod agora. Verifique a sua glicose.*

Verifique a sua glicose, depois [desative o Pod](#omnipod-dash-deactivate-pod) e ative um novo. Um Pod que falhou não pode voltar a ser usado.

(omnipod5-help)=
## Onde obter ajuda

O controlador Omnipod 5 é feito por voluntários. Leia primeiro esta página e a [página Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Depois pergunte no canal *#AAPS* no **Discord** ([ligação de convite](https://discord.gg/4fQUWHZ4Mw)) ou veja [Onde posso obter ajuda?](../GettingHelp/WhereCanIGetHelp.md). Comunique erros nas [issues do GitHub](https://github.com/nightscout/AndroidAPS/issues) com os seus [ficheiros de registo](../GettingHelp/AccessingLogFiles.md).
