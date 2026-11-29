(omnipod5)=
# Omnipod 5

Estas instruções são para usar pods **Omnipod 5** com o **AAPS**.

```{admonition} In development
:class: warning
O driver do Omnipod 5 está em desenvolvimento. Ele ainda não faz parte de uma versão lançada do **AAPS** e só funciona em builds de teste. As telas e as etapas desta página ainda podem mudar antes do lançamento.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Como o AAPS usa o Omnipod 5

O driver do Omnipod 5 funciona quase do mesmo jeito que o [driver do Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- O **AAPS** se conecta ao pod pelo Bluetooth do telefone. Não é necessário RileyLink nem outro dispositivo de ponte.
- O **AAPS** se conecta só para enviar um comando (por exemplo, um bólus ou uma **TBR**) ou para ler o status do pod, e se desconecta logo depois.
- O **AAPS** controla o pod como uma bomba normal: ele define as taxas basais, as **TBRs**, os bólus e os **SMBs**. O modo automatizado do próprio pod nunca é usado.
- As doses e os limites são os mesmos do DASH: bólus em passos de 0,05 U, taxas basais em passos de 0,05 U/h (mínimo de 0,05 U/h), **TBRs** de até 30 U/h por até 12 horas.
- Bólus estendidos não são suportados.

A principal diferença em relação ao DASH é o **certificado pessoal**. O **AAPS** precisa dele para parear com um pod Omnipod 5. Você obtém o certificado uma vez, antes de ativar o seu primeiro pod, entrando com a sua conta do GitHub (veja [Obter o seu certificado do Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Requisitos

- Pods Omnipod 5.
- Um telefone Android compatível com Bluetooth Low Energy (veja [Telefones](../Getting-Started/Phones.md)).
- Um build do **AAPS** que inclua o driver do Omnipod 5.
- Uma [conta do GitHub](#omnipod5-github-account) com um endereço de e-mail verificado, criada há pelo menos 7 dias.
- Uma conexão com a internet no telefone na primeira vez que você ativar um pod.
- Um [Monitor contínuo de glicose (CGM)](../Getting-Started/CompatiblesCgms.md) suportado, conectado ao **AAPS** como de costume.

### Segurança em primeiro lugar

Não conecte o **AAPS** a um pod pela primeira vez sem ter:

1. Pods de reserva (3 ou mais).
2. Insulina e material de reserva para injeções.
3. Um controlador ou app do Omnipod 5 funcionando, caso o **AAPS** falhe.

### O pod só se comunica com o AAPS

O dispositivo que ativa um pod é o único dispositivo que pode controlá-lo. Depois que o **AAPS** ativou um pod, você não pode usar o seu controlador ou app do Omnipod 5 com esse pod. Mesmo assim, guarde o seu controlador ou app como reserva para o próximo pod.

### O pod continua administrando insulina sem o AAPS

Na ativação, o **AAPS** programa no pod as taxas basais do seu [**Perfil**](../SettingUpAaps/YourAapsProfile.md) ativo. As **TBRs** definidas pelo **AAPS** duram um tempo limitado. Se o telefone perder o contato com o pod, o pod volta para essas taxas basais quando a **TBR** termina.

### Limites do perfil

Os mesmos limites do DASH se aplicam:

- Os perfis do **AAPS** só suportam taxas basais que começam na hora cheia. Uma taxa que começa às 09:30 precisa ser movida para 09:00 ou 10:00.
- Taxas basais de 0 U/h não são suportadas em um **Perfil**. Em vez disso, use uma **TBR** zero, **Desconectar bomba** ou **Suspender loop**.

(omnipod5-select)=
## Selecionar o Omnipod 5 no AAPS

1. Abra o **menu** (☰) no canto superior esquerdo da tela principal e selecione **Configuração**.
2. Toque em **Bomba** e selecione **Omnipod 5** (*"Integração da bomba para o Omnipod 5."*).
3. O cartão **Omnipod 5** agora mostra dois botões:
   - **Configurações** abre as [configurações do Omnipod 5](#omnipod5-settings).
   - **Abrir plugin** abre a [tela da bomba Omnipod 5](#omnipod5-pump-screen).

![O plugin Omnipod 5 selecionado em Configuração > Bomba](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## A tela da bomba Omnipod 5

Abra-a com **Gerenciar** > **Bomba**, ou com **Abrir plugin** no cartão **Omnipod 5**. É aqui que você ativa e desativa pods, atualiza o status do pod e vê o histórico do pod.

Sem um pod ativo, o campo **Status do Pod** mostra **Nenhum Pod Ativo** e o botão **Ativar Pod** é mostrado:

![A tela da bomba Omnipod 5 sem um pod ativo](../images/v4/Pumps/omnipod5_pump_screen.png)

Com um pod ativo, a tela mostra as informações do pod e o botão **Desativar Pod**:

![A tela da bomba Omnipod 5 com um pod ativo](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Os campos e os botões são os mesmos da tela da bomba DASH: veja [Campos](#omnipod-dash-tab) e a lista de botões abaixo dela. Algumas observações:

- **Status da entrega** só é mostrado em builds no modo de engenharia (engineering mode).
- **Reservatório** mostra *Restam mais de 50,00 U* até o pod ter menos de 50 unidades restantes. Depois, ele mostra a quantidade exata.
- Depois de uma falha do pod, o campo **Notificação do PDM** mostra a falha do jeito que o app do Omnipod 5 teria mostrado, por exemplo *Bloqueio detectado*, *Pod sem insulina*, *Pod expirado*, *Pod desligado* ou *Erro do Pod*.
- Não existe botão para suspender o pod. Para parar a administração de insulina por um tempo, defina uma **TBR** zero.

O ícone **Configurações** (engrenagem) no canto superior direito abre as [configurações do Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Obter o seu certificado do Omnipod 5

O **AAPS** precisa de um certificado pessoal para parear com pods Omnipod 5. Você obtém o certificado uma vez, entrando com o GitHub. Depois disso, você pode ativar novos pods sem conexão com a internet.

Você não precisa começar esta etapa sozinho: quando você pressiona **Ativar Pod** e ainda não há certificado instalado, o **AAPS** abre primeiro a tela **Importar certificado**.

(omnipod5-github-account)=
### A sua conta do GitHub

Use a conta do GitHub que você usa para compilar o **AAPS**. A conta precisa:

- ter um **endereço de e-mail verificado**: você precisa ter clicado no link de confirmação que o GitHub enviou para você,
- ter sido criada há pelo menos **7 dias**.

Se você ainda não tem uma conta do GitHub, veja [Compilar o AAPS](../SettingUpAaps/BuildingAaps.md). Crie a conta pelo menos uma semana antes de quando você planeja começar com o Omnipod 5.

### Passos

1. Verifique se o telefone está conectado à internet. Abra a tela da bomba Omnipod 5 e pressione **Ativar Pod**.

   Se não houver conexão com a internet, o **AAPS** mostra *Não foi possível conectar. É necessária uma conexão com a internet para obter o seu certificado do Omnipod 5.* Conecte o telefone à internet e pressione **Tentar novamente**.

   ![A tela Importar certificado sem conexão com a internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. A tela **Importar certificado** abre e carrega a página **Connect O5 to AAPS**. Leia a página e pressione **Sign in with GitHub** (entrar com o GitHub).

   O seu login do GitHub só é usado para esta etapa. Ele não é guardado pelo **AAPS**.

   ![A página Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. A página de login do GitHub abre: *Sign in to GitHub to continue to OSAID Keymanager*. O OSAID Keymanager é o serviço que emite o seu certificado. Digite o seu nome de usuário ou endereço de e-mail do GitHub e a sua senha, e pressione **Sign in**.

   ![A página de login do GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Se você usa autenticação de dois fatores no GitHub, confirme o login do jeito que você costuma fazer. Por exemplo, abra o app GitHub Mobile e digite os dígitos mostrados no telefone.

   ![A página de autenticação de dois fatores do GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Por um momento, é mostrado *You are being redirected to the authorized application*. Aguarde: você não precisa tocar no link.

   ![A página de redirecionamento](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. O **AAPS** mostra *Certificado do Omnipod 5 importado* e o assistente de ativação abre na etapa **Preencha o Pod**. Continue com [Ativar Pod](#omnipod5-activate-pod), passo 2.

O GitHub envia para você um e-mail dizendo que um aplicativo de terceiros (*OSAID Keymanager*) com o escopo *user:email* foi autorizado na sua conta. Isso é esperado: o serviço só lê o seu endereço de e-mail para verificar a sua conta.

![O e-mail do GitHub depois do login](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
O certificado é guardado criptografado no telefone. Ele não faz parte das configurações exportadas. Depois de reinstalar o **AAPS** ou em um telefone novo, o **AAPS** pede que você entre com o GitHub de novo na próxima vez que você pressionar **Ativar Pod**. Verifique se o telefone tem conexão com a internet nesse momento.
```

(omnipod5-activate-pod)=
## Ativar Pod

1. Abra a tela da bomba Omnipod 5 (**Gerenciar** > **Bomba**) e pressione **Ativar Pod**.

   Na primeira vez, o **AAPS** pede primeiro que você [obtenha o seu certificado](#omnipod5-certificate).

   Se você nunca ativou um **Perfil** no **AAPS** antes, o assistente mostra primeiro a etapa **Perfil necessário**: selecione o perfil a aplicar na ativação e continue.

2. Na etapa **Preencha o Pod**, preencha um novo pod com insulina suficiente para 3 dias, **pelo menos 80 unidades**. Escute dois bipes do pod: eles indicam que o mínimo de 80 unidades foi preenchido. Esvazie completamente a seringa de preenchimento, mesmo depois dos dois bipes. Ainda não remova a tampa da agulha do pod.

   ***OBSERVAÇÃO:** A purga do pod usa cerca de 3-10 unidades. Lembre-se disso quando calcular a insulina de que você precisa para 3 dias.*

   Mantenha o novo pod perto do telefone e pressione **Seguinte**.

   ![A etapa Preencha o Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Se você usa mais de uma insulina no **AAPS**, a etapa **Selecionar insulina** é mostrada. **Será ativada** mostra a insulina que o **AAPS** vai usar. Se você preencheu o pod com outra insulina, pressione **Alterar** e selecione-a. O **AAPS** aplica uma **Troca de Perfil** com essa insulina quando a ativação termina. Pressione **Seguinte**.

   ![A etapa Selecionar insulina](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. Na etapa **Inicializar o Pod**, o **AAPS** pareia com o novo pod e faz a purga. Você ouve um clique e depois uma série de tiques enquanto o pod faz a purga. Quando isso terminar, o botão **Seguinte** aparece. Pressione **Seguinte**.

   ![A etapa Inicializar o Pod durante o pareamento](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![A etapa Inicializar o Pod quando terminada](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Se aparecer um erro como *Falha na busca* ou *Muitos Pods encontrados*, pressione **Tentar novamente**. No caso de *Muitos Pods encontrados*, primeiro afaste-se de outros pods que estão esperando para ser ativados.

5. Se você gerencia o rodízio do local da bomba no **AAPS** (**Gerenciar rodízio do local da bomba** nas configurações de [Rotação do local](#Aapsscreens-site-rotation)), a etapa **Local** é mostrada. Toque no diagrama do corpo onde você vai colocar o pod e pressione **Seguinte**, ou pressione **Ignorar**.

   ![A etapa Local](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Prepare o local de infusão: lave as mãos, limpe a pele com água e sabão ou com um lenço com álcool, e deixe secar completamente.

   Na etapa **Anexe o Pod**, tire a tampa da agulha do pod. Se a cânula ou qualquer outra coisa estiver saindo do pod, **PARE**: pressione **Cancelar** e comece de novo com um novo pod. Se tudo parecer normal, tire o papel de proteção do adesivo e cole o pod no local escolhido. Pressione **Seguinte**.

   ![A etapa Anexe o Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Um diálogo pede que você confirme: *Quando você pressionar OK, a cânula será inserida.* **Pressione OK somente quando o pod estiver colado no seu corpo.**

   ![A confirmação antes de a cânula ser inserida](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. Na etapa **Inserir cânula**, o **AAPS** define o seu esquema basal e o pod insere a cânula. Isso pode levar 1-2 minutos. Quando a cânula tiver sido inserida, o botão **Seguinte** aparece. Pressione **Seguinte**.

   ***OBSERVAÇÃO:** Beliscar a pele perto do pod antes de a cânula ser inserida ajuda a cânula a entrar suavemente.*

   ![A etapa Inserir cânula em andamento](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![A etapa Inserir cânula quando terminada](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. A etapa **Pod ativado** é mostrada. Verifique se a cânula foi inserida corretamente. Troque o pod se você achar que não foi. Pressione **Finalizar**.

   ![A etapa Pod ativado](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. A tela da bomba agora mostra o seu pod ativo, com **Status do Pod** *Funcionando*. **Ativar Pod** é substituído por **Desativar Pod**: você precisa desativar o pod ativo antes de poder ativar um novo.

    ***OBSERVAÇÃO:** Exporte as suas configurações depois de cada ativação de pod, e copie o arquivo para um lugar seguro fora do seu telefone (veja [Exportar configurações](../Maintenance/ExportImportSettings.md)).*

Se uma ativação parou depois da purga do pod, pressionar **Ativar Pod** continua a partir da etapa **Anexe o Pod**.

(omnipod5-daily-use)=
## Desativação, alertas e histórico do pod

Isso funciona do mesmo jeito que com o DASH:

- [Desativar Pod](#omnipod-dash-deactivate-pod), e [Descartar um pod](#omnipod-dash-discard-pod) quando o pod não responde mais.
- [Retomar a administração de insulina](#omnipod-dash-resuming-insulin-delivery) quando a administração continuou suspensa depois de uma **Troca de Perfil**.
- [Silenciar alertas do Pod](#omnipod-dash-silencing-pod-alerts) para os alertas de expiração e de reservatório baixo.
- [Ver o histórico do Pod](#omnipod-dash-view-pod-history), incluindo os pequenos bólus de *Correção basal* que o driver envia sozinho.

Um pod expira 72 horas depois da ativação (**Pod expira**). Ele continua administrando insulina durante um período de tolerância de 8 horas e para em **Fim obrigatório do Pod**, 80 horas depois da ativação.

(omnipod5-settings)=
## Configurações do Omnipod 5

Abra-as com o ícone **Configurações** (engrenagem) na tela da bomba Omnipod 5, ou com **Configurações** no cartão **Omnipod 5** em **Configuração** > **Bomba**.

As configurações são as mesmas do DASH, em três seções:

- [Beeps de confirmação](#omnipod-dash-settings): bipes do pod para bólus, basal, **SMB** e **TBR**.
- **Alertas**: o lembrete de expiração, o alerta de expiração e o alerta de reservatório baixo. Quando você muda esses alertas com um pod ativo, o **AAPS** envia as novas configurações de alerta para o pod.
- **Notificações**: se o **AAPS** toca um som quando não tem certeza de que uma **TBR**, um **SMB** ou um bólus foi administrado, e quando a administração está suspensa.

Não existe a seção **Configurações Avançadas**: o Vínculo Bluetooth não está disponível para o Omnipod 5.

(omnipod5-troubleshooting)=
## Resolução de problemas

A maioria dos problemas é igual à do DASH: veja [Resolução de problemas](#omnipod-dash-troubleshooting) e [Problemas relacionados ao Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Os seguintes são específicos do Omnipod 5.

### Problemas com o certificado

- *Não foi possível conectar. É necessária uma conexão com a internet para obter o seu certificado do Omnipod 5.*: conecte o telefone à internet e pressione **Tentar novamente**.
- O login no GitHub é recusado: verifique se o endereço de e-mail da sua conta do GitHub está verificado e se a conta foi criada há pelo menos 7 dias.
- *Erro ao importar o certificado* ou *Não foi possível importar o certificado. Tente novamente.*: volte para a tela da bomba e pressione **Ativar Pod** de novo.
- *O WebView deste dispositivo não suporta a ponte do certificado.*: atualize o **Android System WebView** na Google Play Store e tente de novo.

### Comandos incertos

Se o telefone perder o contato com o pod enquanto envia um comando, o **AAPS** pode não ter certeza se o comando foi executado. Então ele mostra uma notificação, por exemplo *Não foi possível verificar se o bólus SMB (0,55 U) foi bem-sucedido. Atualize o status do pod para confirmar ou negar este comando.*

Pressione **Atualizar** na tela da bomba Omnipod 5 quando o pod estiver ao alcance. Até o comando incerto ser confirmado ou negado, o **AAPS** não envia novos bólus nem **TBRs** (*Uma dose anterior não pôde ser confirmada com o pod, por isso uma nova dose não foi enviada.*).

### Falhas do pod

Quando um pod falha, ele para de administrar insulina e bipa. O **AAPS** mostra uma notificação com o código da falha. O campo **Notificação do PDM** na tela da bomba diz o que aconteceu, como o app do Omnipod 5 diria, por exemplo *Bloqueio detectado. A administração de insulina foi interrompida. Troque o Pod agora. Verifique a sua glicose.*

Verifique a sua glicose e depois [desative o pod](#omnipod-dash-deactivate-pod) e ative um novo. Um pod com falha não pode ser usado de novo.

(omnipod5-help)=
## Onde obter ajuda

O driver do Omnipod 5 é feito por voluntários. Leia primeiro esta página e a [página do Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Depois, pergunte no canal *#AAPS* no **Discord** ([link de convite](https://discord.gg/4fQUWHZ4Mw)) ou veja [Onde posso obter ajuda?](../GettingHelp/WhereCanIGetHelp.md). Relate bugs em [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) com os seus [arquivos de log](../GettingHelp/AccessingLogFiles.md).
