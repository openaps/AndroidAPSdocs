(aaps-builder)=

# Compilação no navegador com o AAPS Builder

```{note}
Esta é a forma recomendada de compilar o AAPS a partir de um **telefone Android**. Também funciona no navegador de qualquer computador. Para as outras formas de compilar a partir de um computador ou de um iPhone, veja a visão geral da [Compilação no navegador](BrowserBuild.md).
```

```{contents} In this page
:backlinks: entry
:depth: 2
```

O **AAPS Builder** compila o app AAPS para você no GitHub, o site gratuito de hospedagem de código. Não há nada para instalar no seu telefone, nem arquivo de preparação para abrir.

Uma página de configuração guia você em cada passo. Na primeira vez, leva cerca de 10 minutos:

1. Crie a sua própria **cópia privada** do AAPS Builder na sua conta GitHub: a página de configuração abre o GitHub com tudo preenchido, você só confirma. O workflow de compilação, o arquivo que diz ao GitHub como compilar o AAPS, já está nela.
2. Crie ou envie a sua **chave de assinatura** (a keystore).
3. Entregue a chave ao seu repositório como um **secret** do GitHub.
4. **Compile** o app. Uma compilação leva de 15 a 30 minutos.
5. **Baixe e instale** o app no seu telefone.

Você **não** precisa fazer um fork do AndroidAPS: o código-fonte do AAPS é baixado do repositório oficial do AndroidAPS a cada compilação. Você também **não** precisa do Google Drive: você baixa o app diretamente do GitHub.

```{admonition} Where the code comes from
:class: note

O workflow de compilação é mantido pelos desenvolvedores do AAPS no repositório [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), e o seu repositório é uma cópia dele. O [workflow](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml) na sua cópia é curto: ele executa os [passos de compilação](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/aaps-builder.yml) guardados nesse repositório, então as melhorias chegam até você sem nenhuma mudança no seu repositório. Você pode ler os dois arquivos. Durante a compilação, o workflow baixa apenas o código-fonte oficial do AAPS e as ferramentas de compilação do próprio GitHub. A sua keystore nunca sai do seu navegador e do seu repositório privado.
```

(aaps-builder-before-you-start)=

## Antes de começar

Você vai precisar de:

- Uma **conta GitHub** (grátis). Se você não tem uma, primeiro crie-a em [github.com](https://github.com/signup).
- Um **navegador web**: o Chrome no seu telefone, ou qualquer navegador em um computador. Entre no github.com nesse navegador antes de começar.
- **Tem o app do GitHub no seu telefone?** Você pode mantê-lo. Alguns botões da página de configuração então abrem o app em vez do Chrome. A compilação funciona no app, mas o app **não consegue baixar** o AAPS pronto: o [passo 5](#aaps-builder-step5) mostra como mudar para o Chrome para fazer o download.
- A sua **keystore existente** (arquivo `.jks`), a senha e o alias dela, se você já compilou o AAPS antes e quer atualizá-lo sem reinstalar.

```{warning}
**O seu repositório de compilação deve continuar privado.** Tudo o que uma compilação produz fica visível para qualquer pessoa que possa ver o repositório. A página de configuração cria um repositório privado para você. Nunca o mude para público, e não faça um **fork** do AAPS Builder no lugar dele: um fork é sempre público.

Um repositório privado recebe 2000 minutos grátis de GitHub Actions por mês, o que é suficiente para várias compilações.
```

```{warning}
**Chave nova ou chave existente: isso decide se você pode atualizar o AAPS.**

- **Você já tem o AAPS no seu telefone, compilado com uma keystore que você ainda tem**: escolha **I already have a keystore** (Já tenho uma keystore) na página de configuração e envie-a. A sua próxima compilação vai atualizar o AAPS no lugar. Compilou o AAPS com a compilação no navegador anterior (o seu próprio fork)? A sua keystore está no seu fork: [primeiro pegue uma cópia dela](#aaps-builder-from-fork).
- **Você compila o AAPS pela primeira vez, ou perdeu a sua keystore ou a senha dela**: escolha **Create a new key** (Criar uma nova chave). Um app assinado com uma chave nova **não pode atualizar** um AAPS assinado com outra chave. Você precisa exportar as suas configurações, copiar o arquivo para fora do seu telefone, desinstalar o AAPS antigo, instalar o novo e depois importar as suas configurações: veja [Reinstalar o AAPS com uma nova keystore](#reinstall-aaps).

Depois disso, use sempre a mesma chave. Quando você criar uma chave nova, baixe o backup que a página oferece e guarde-o com a senha e o alias dele (`key0`) em um lugar seguro, fora do seu telefone.
```

(aaps-builder-from-fork)=

## Vindo da compilação no navegador anterior (fork)

Pule esta seção se você nunca compilou o AAPS com o método anterior de compilação no navegador (a sua própria cópia, ou fork, do AndroidAPS no GitHub, com o arquivo de preparação e o Google Drive).

A sua keystore está guardada como secrets no seu fork. O GitHub nunca mostra um secret de novo, então você não pode copiá-lo para o seu novo repositório. Primeiro pegue uma cópia da sua keystore e depois use-a no [passo 2](#aaps-builder-step2) com **I already have a keystore**.

```{warning}
Não escolha **Create a new key**. Um AAPS compilado com uma chave nova não pode atualizar o AAPS no seu telefone.
```

Qual é o seu caso?

- **Você usou a Opção 2** (você enviou a sua própria keystore do Android Studio) e ainda tem o arquivo `.jks`, as senhas e o alias dele: não há nada a fazer aqui. Use esse arquivo no passo 2.
- **Você usou a Opção 1** (o arquivo de preparação criou a sua chave), ou não tem mais o arquivo da sua keystore: exporte-a do seu fork como abaixo.

Para exportar a sua keystore do seu fork:

1. No seu fork, abra **Settings** → **Secrets and variables** → **Actions** e adicione um secret chamado `ZIP_PASSWORD`. Escolha uma senha só com letras do alfabeto inglês e números. Ela protege o arquivo que você vai criar.
2. Abra a aba **Actions** do seu fork, toque em **CI Keystore Export** e depois em **Run workflow**. Mais detalhes: [Exportar a sua keystore](#ci-keystore-export).
3. Quando a execução tiver um visto verde, abra o seu Google Drive: o arquivo `keystore.zip` está na pasta **AAPS** → **KeyStore**. Se a execução falhar no passo do Google Drive, o acesso do seu fork ao Google Drive expirou: veja [Refresh token do Google expirado](#aaps-ci-google-token-expired).
4. Baixe o `keystore.zip` e abra-o com a sua `ZIP_PASSWORD`: em um computador, ou no seu telefone com um app gerenciador de arquivos que consiga abrir arquivos ZIP protegidos por senha. Ele contém:
   - `keystore.jks`: a sua keystore,
   - `keyStoreInfo.txt`: a sua `KEYSTORE_PASSWORD`, a `KEY_PASSWORD` e o `ALIAS` (normalmente `key0`).
5. Copie o `keystore.jks` para o seu telefone (ou para o Google Drive, para poder escolhê-lo de lá).

No [passo 2](#aaps-builder-step2) da página de configuração:

1. Toque em **I already have a keystore**.
2. Em **Keystore file**, escolha `keystore.jks`.
3. Em **Keystore password**, digite a `KEYSTORE_PASSWORD` do `keyStoreInfo.txt`.
4. Em **Key alias**, escolha ou digite o `ALIAS` do `keyStoreInfo.txt`.
5. Se a `KEY_PASSWORD` for diferente da `KEYSTORE_PASSWORD`, desmarque **Key password is the same as the keystore password** e digite a `KEY_PASSWORD`.

Guarde o `keystore.zip` e a `ZIP_PASSWORD` dele em um lugar seguro, fora do seu telefone: ele é o backup da sua chave.

Para salvar também as compilações do AAPS Builder no Google Drive, faça o [passo 6](#aaps-builder-google-drive): a página de configuração obtém um novo `GDRIVE_OAUTH2` para você. Você pode manter o seu fork até que o AAPS compilado com o AAPS Builder esteja instalado no seu telefone.

## Abra a página de configuração

**→ [Abra a página de configuração do AAPS Builder](#aaps-builder-setup)**

A página de configuração faz parte desta documentação, no seu idioma. Deixe esta página aberta também em outra aba: as seções abaixo explicam cada passo da página de configuração com mais detalhes, com capturas de tela.

A página de configuração abre cada página do GitHub em uma nova aba do Chrome. Para voltar à página de configuração, toque no botão de abas ao lado da barra de endereço do Chrome (o quadrado com um número) e escolha a página de configuração do AAPS Builder.

![Seletor de abas](../images/Building-the-App/CI/AapsBuilder36_TabSwitcher.png)

A página de configuração funciona inteiramente no seu navegador: a sua chave e as suas senhas nunca são enviadas a lugar nenhum, exceto para o secret do GitHub em que você mesmo as cola. Só o seu nome de usuário do GitHub é enviado ao GitHub, para verificar se ele existe. Ela lembra o seu nome de usuário do GitHub e o nome do repositório, então você pode voltar a ela a qualquer momento para abrir de novo a página de secrets ou as suas compilações.

![A página de configuração do AAPS Builder](../images/Building-the-App/CI/AapsBuilder30_Step1.png)

(aaps-builder-step1)=

## Passo 1 – Crie o seu repositório de compilação privado

Este passo cria a sua própria cópia privada do AAPS Builder na sua conta GitHub, já com o workflow de compilação. Só você pode vê-lo, assim como os apps que ele compila.

1. Verifique se você está conectado ao github.com neste navegador.

2. Em **Your GitHub username**, digite o seu nome de usuário do GitHub, não o seu e-mail. A página o verifica no GitHub: **✓ GitHub user found** significa que está certo.

3. Em **Name of your repository**, mantenha a sugestão `my-aaps`. Se você já criou o seu repositório com outro nome, digite exatamente esse nome.

   ```{note}
   **Já tem um repositório do AAPS Builder** (feito com uma versão anterior da página de configuração)? Não crie um novo: digite o nome exato dele, pule **Create my private repository** e atualize o workflow dele uma vez, como explicado em [Atualizando o AAPS](#aaps-builder-updates). Os seus secrets continuam como estão. Se mesmo assim você quiser um repositório novo, escolha um nome que você ainda não tem, por exemplo `my-aaps-2`, e use a mesma keystore no passo 2.

   Não digite o nome do seu fork do AndroidAPS: um fork é público, e ele já compila com o seu próprio workflow **AAPS CI**.
   ```

   ![Passo 1 da página de configuração preenchido](../images/Building-the-App/CI/AapsBuilder31_Step1Filled.png)

4. Confira a linha **Your repository:** ela mostra `github.com/<your username>/my-aaps`. A página de configuração lembra o nome da sua última visita: confira-o todas as vezes antes de usar os botões dela.

5. Toque em **Create my private repository**.

   ![A linha do repositório e o botão Create my private repository](../images/Building-the-App/CI/AapsBuilder33_Step1Button.png)

6. O GitHub abre **Create a new repository** em uma nova aba. Tudo já está preenchido: em **Start with a template**, o template `nightscout/aaps-builder` com **Include all branches** desligado, e em **General**, a sua conta como **Owner** e o nome que você escolheu.

   ![Página Create a new repository do GitHub](../images/Building-the-App/CI/AapsBuilder32_GitHubNewRepo.png)

   Não mude nada.

7. Role para baixo: em **Configuration**, **Choose visibility** já está como **Private**. Toque no botão verde **Create repository**.

   ![Visibilidade Private e o botão Create repository](../images/Building-the-App/CI/AapsBuilder34_GitHubCreate.png)

   O GitHub mostra o seu novo repositório: ele contém uma pasta `.github` (com o workflow de compilação) e um arquivo `README.md`. **Volte para a aba da página de configuração** para o passo 2: toque no botão de abas ao lado da barra de endereço do Chrome e escolha a página de configuração.

   ![Novo repositório](../images/Building-the-App/CI/AapsBuilder35_RepoCreated.png)

```{warning}
**O seu novo repositório está vazio**, sem nenhum arquivo? Ele não foi criado a partir do template e não consegue compilar. Exclua-o (**Settings** → fim da página → **Delete this repository**) e depois toque de novo em **Create my private repository** na página de configuração.
```

```{tip}
O GitHub diz **my-aaps already exists in this account**? Você já tem o seu repositório: feche a aba do GitHub e continue com a página de configuração. Se a sua chave já estiver nele, continue com o [passo 4](#aaps-builder-step4). Veja a [resolução de problemas](#aaps-builder-ts-repo-exists).
```

(aaps-builder-step2)=

## Passo 2 – A sua chave de assinatura

O app precisa ser assinado com a sua própria chave. Escolha uma das duas abas. Primeiro leia o [aviso sobre chave nova ou chave existente](#aaps-builder-before-you-start).

![Passo 2 da página de configuração: as duas opções de chave](../images/Building-the-App/CI/AapsBuilder40_Step3.png)

### I already have a keystore

1. Toque em **I already have a keystore**.
2. Em **Keystore file**, escolha o seu arquivo `.jks` (ou `.keystore`, `.p12`, `.pfx`). Em um telefone, primeiro copie o arquivo para o seu telefone ou para o Google Drive.
3. Em **Keystore password**, digite a senha da keystore.
4. Em **Key alias**, escolha o seu alias na lista, ou digite-o se não houver lista. Para keystores criadas com o Android Studio, normalmente é `key0`.
5. Se a senha da sua chave for diferente da senha da keystore, desmarque **Key password is the same as the keystore password** e digite a senha da chave.
6. Toque em **Check and continue**.

A página verifica a senha e o alias no seu dispositivo. **Keystore OK! Continue with step 3.** significa que tudo está certo. Se ela disser que a senha será verificada durante a compilação, continue mesmo assim: a compilação avisa você se algo estiver errado.

### Create a new key

1. Toque em **Create a new key**.

2. Escolha uma senha e digite-a duas vezes. Regras: pelo menos 8 caracteres, apenas as letras a–z e A–Z, os dígitos 0–9 e símbolos como `! ? #`. Sem espaços, sem letras acentuadas e sem o caractere `|`.

3. Toque em **Create key**. Leva alguns segundos até aparecer **Key created**.

   ![Formulário de chave nova com a senha digitada duas vezes](../images/Building-the-App/CI/AapsBuilder41_NewKey.png)

4. Toque em **Download backup (aaps-keystore.jks)**. Se o Chrome perguntar **Download file again?** (Baixar o arquivo de novo?), um backup mais antigo com o mesmo nome já está no seu telefone: toque em **Download again** (Baixar de novo). O Chrome então salva a nova chave como `aaps-keystore (1).jks`: esse é o arquivo que pertence a esta chave; guarde-o e não o confunda com o mais antigo.

   Guarde estes três itens juntos, em um lugar seguro fora do seu telefone (por exemplo, no seu próprio armazenamento na nuvem):

   - o arquivo `aaps-keystore.jks`,
   - a sua senha,
   - o alias da chave: **`key0`**.

   Você precisa dos três se algum dia compilar o AAPS de outra forma, por exemplo com o Android Studio. Chaves criadas com uma versão anterior da página de configuração têm o alias `aaps`.

   ![Chave criada e a caixa de backup](../images/Building-the-App/CI/AapsBuilder42_KeyCreated.png)

(aaps-builder-step3)=

## Passo 3 – Entregue a chave ao seu repositório

O passo 3 é liberado quando o passo 2 estiver concluído. A sua chave, as senhas e o alias dela são reunidos em um único valor, o secret `KEYSTORE_SET`.

1. Toque em **Open the secrets page**.

![Passo 3 da página de configuração](../images/Building-the-App/CI/AapsBuilder43_Step4.png)

2. O GitHub abre a página **New secret** do seu repositório. Em um telefone, ela fica abaixo do menu de configurações: role para baixo.

![Formulário New secret do GitHub](../images/Building-the-App/CI/AapsBuilder11_NewSecret.png)

3. Mude para a aba da página de configuração e toque em **Copy name**. Volte para a aba do GitHub e cole-o no campo pequeno **Name**. O nome é `KEYSTORE_SET`.

4. Mude para a aba da página de configuração e toque em **Copy secret**. Volte para a aba do GitHub e cole-o na caixa grande **Secret** (em um telefone, toque e segure). O secret é um código muito longo, com milhares de caracteres: a página de configuração mostra os primeiros caracteres dele ao lado do botão. Não cole a palavra `KEYSTORE_SET` ali.

5. Toque em **Add secret**. `KEYSTORE_SET` agora aparece em **Repository secrets**.

![Lista Repository secrets com KEYSTORE_SET](../images/Building-the-App/CI/AapsBuilder13_SecretList.png)

Você só precisa fazer isso uma vez.

```{tip}
O GitHub mostra **Page not found** (404)? Primeiro verifique se você entrou no github.com neste navegador: o GitHub mostra 404 para repositórios privados quando você não está conectado. Caso contrário, o nome de usuário ou o nome do repositório no passo 1 não corresponde ao seu repositório. Confira o nome no github.com, corrija-o no passo 1 e toque no botão de novo.
```

(aaps-builder-step4)=

## Passo 4 – Compile o app

1. Na página de configuração, toque em **Open the build page**. O GitHub abre a página **Build AAPS** do seu repositório.

   ![Página Build AAPS do GitHub com o botão Run workflow](../images/Building-the-App/CI/AapsBuilder15_BuildPage.png)

   Se em vez disso abrir o **app do GitHub**: toque em **RUN WORKFLOW**, confira a versão e a variante e toque em **RUN WORKFLOW** de novo. O app ainda pode mostrar **Nothing to see here**: puxe a lista para baixo para atualizá-la e ver a sua compilação. Depois continue com o passo 4 abaixo.

2. Se o GitHub pedir, toque no botão verde para ativar os workflows.

   A lista de workflows mostra duas entradas: use **Build AAPS**. Ignore **AAPS Builder**: ele contém os passos de compilação e não tem o botão **Run workflow**.

3. Toque em **Run workflow**. Um pequeno formulário se abre:
   - **Version**: deixe `latest` para compilar a versão mais nova do AAPS, ou digite um número de versão como `4.0.0`.
   - **Variant**: deixe `fullRelease` para o uso normal com uma bomba. As outras variantes são explicadas em [variantes de compilação](#browserbuild-variant). `aapsclient3Release` compila o **AAPSClient3**, disponível a partir da versão 4.0 do **AAPS** (veja [Sobre o AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions)).
   - Toque no botão verde **Run workflow**.

   ![Formulário Run workflow com latest e fullRelease](../images/Building-the-App/CI/AapsBuilder16_RunWorkflow.png)

4. A compilação começa e mostra **In progress** (em andamento), com duas partes: **AAPS / Check** e depois **AAPS / Build AAPS**.

   ![Compilação em andamento](../images/Building-the-App/CI/AapsBuilder45_BuildRunning.png)

5. Aguarde de 15 a 30 minutos. Um visto verde significa que a compilação terminou. Um X vermelho significa que ela falhou: abra a compilação para ler a mensagem e depois veja [resolução de problemas](#aaps-builder-troubleshooting).

   ![Compilação concluída com um visto verde](../images/Building-the-App/CI/AapsBuilder22_BuildDone.png)

   ```{tip}
   **E-mail quando uma compilação terminar:** o GitHub só envia e-mail quando uma compilação falha. Para receber um e-mail também quando ela der certo: no github.com, abra a sua foto de perfil → **Settings** → **Notifications** → **System** → **Actions** e desmarque **Only notify for failed workflows**.
   ```

Se não houver o botão **Build AAPS** ou **Run workflow**:

- Abra o seu repositório e confira se ele tem uma pasta `.github` com o arquivo `workflows/build.yml`. Se o repositório estiver vazio, ele não foi criado a partir do template: exclua-o (**Settings** → fim da página → **Delete this repository**) e faça o [passo 1](#aaps-builder-step1) de novo com o botão.
- O arquivo está lá, mas o GitHub mostra **This workflow does not exist**: veja [resolução de problemas](#aaps-builder-ts-workflow-not-found).
- Abra a aba **Actions**. Se aparecer que os workflows estão desativados, toque no botão verde para ativá-los e depois toque em **Build AAPS** na lista.

(aaps-builder-step5)=

## Passo 5 – Instale o app no seu telefone

```{warning}
**Antes de cada atualização**, [exporte as suas configurações](#ExportImportSettings-Automating-Settings-Export) no AAPS e copie o arquivo **para fora do telefone** (Google Drive, Dropbox…). Guarde lá também várias exportações mais antigas e os arquivos APK, para que você sempre possa voltar atrás.
```

1. No seu telefone, abra a página de configuração no **Chrome**. Entre no github.com se for pedido.
2. Toque em **Open my builds** e depois na compilação mais recente com um visto verde.

   ```{admonition} The GitHub app opened instead of Chrome?
   :class: note

   O app do GitHub não consegue baixar compilações. No app, abra a compilação mais recente e toque em **Artifacts ↗**, ou toque no ícone de compartilhar no topo e escolha **Chrome** (ou **Copy link** e depois cole o link na barra de endereço do Chrome). A compilação abre no Chrome: continue lá com o próximo passo.

   Para que os links do GitHub não abram mais no app: no Android, **Settings** (Configurações) → **Apps** (Apps) → **GitHub** → **Open by default** (Abrir por padrão) → desative **Open supported links** (Abrir links compatíveis).
   ```

   ![Compilação concluída: status Success e 2 artifacts](../images/Building-the-App/CI/AapsBuilder50_RunSummary.png)

3. Role para baixo até o resumo da compilação e toque no link **Download AAPS**.

   ![Resumo da compilação com o link Download AAPS](../images/Building-the-App/CI/AapsBuilder51_DownloadLink.png)

   ```{tip}
   Role com o dedo sobre o texto, não sobre o diagrama dos passos da compilação: senão o diagrama se move em vez da página.
   ```

   Você também pode rolar mais para baixo até **Artifacts** e tocar no ícone de download ao lado de `aaps-….apk`.

   ![Artifacts com os apps do telefone e do relógio](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

4. Quando o download terminar, abra o menu do Chrome **⋮** → **Downloads**, toque em `aaps-….apk` e escolha **Install** (Instalar). Se for pedido, permita a instalação de apps desta fonte.

   ![Downloads do Chrome com o APK do AAPS](../images/Building-the-App/CI/AapsBuilder29_Downloads.png)

`aaps-wear-….apk` é o app para o smartwatch. Ignore-o se você não usa um.

O app fica guardado na página da compilação por **14 dias**. Ele não aparece em **Code** no seu repositório. Copie-o para um lugar seguro, fora do seu telefone, junto com as exportações das suas configurações.

Para mais formas de instalar o app, veja [Transferir e instalar o AAPS](TransferringAndInstallingAaps.md).

```{note}
A partir de setembro de 2026, a [Verificação de desenvolvedor do Android](#android-developer-verification) do Google pode bloquear a instalação do APK ao tocar no arquivo, dependendo do seu país. Soluções gratuitas são explicadas nessa página.
```

(aaps-builder-google-drive)=

## Passo 6 (opcional) – Salve o app também no Google Drive

Você também pode fazer com que cada compilação seja salva no seu Google Drive, na pasta `AAPS/<version>`. Isso é opcional: o app está sempre disponível na página da compilação.

Para isso é necessário mais um secret, o `GDRIVE_OAUTH2`. O passo 6 da página de configuração obtém isso do Google para você, em um telefone ou em um computador. O **AAPS** então só pode ver e alterar os arquivos que ele mesmo cria no seu Google Drive, nada mais.

1. Na página de configuração, toque em **Connect Google Drive**. O Google abre em uma nova aba.

2. Escolha a sua conta Google e permita o acesso. Se o Google disser que o app não foi verificado, toque em **Advanced** (Avançado) e depois em **Go to …** (Acessar …).

   ![Escolha uma conta](../images/Building-the-App/CI/AapsBuilder61_GoogleChoose.png)

   ![Continuar](../images/Building-the-App/CI/AapsBuilder63_GoogleContinue.png)

3. A nova aba então mostra um erro como **This site can't be reached** (Não é possível acessar esse site) ou **127.0.0.1 refused to connect** (127.0.0.1 recusou a conexão). **Isso é esperado:** a resposta do Google está no endereço dessa aba. Toque na barra de endereço e depois no ícone de copiar ao lado do endereço (em um computador: selecione o endereço inteiro e copie-o). Ele começa com `http://127.0.0.1:47913/`.

   ![Não é possível acessar esse site](../images/Building-the-App/CI/AapsBuilder64_GoogleAnswer.png)

   ![Ícone de copiar](../images/Building-the-App/CI/AapsBuilder65_CopyAddress.png)

4. Volte para a aba da página de configuração em poucos minutos: a resposta do Google só vale por pouco tempo, e só uma vez. Cole o endereço em **Cole aqui o endereço copiado** e toque em **Get GDRIVE_OAUTH2**. A página mostra **GDRIVE_OAUTH2 is ready**.

   ![Endereço colado](../images/Building-the-App/CI/AapsBuilder67_Pasted.png)

   ![GDRIVE_OAUTH2 is ready](../images/Building-the-App/CI/AapsBuilder68_Ready.png)

5. Toque em **Open the secrets page**. Toque em **Copy name** e depois cole-o no campo pequeno **Name** (o nome é `GDRIVE_OAUTH2`). Toque em **Copy secret**, cole-o na caixa grande **Secret** e toque em **Add secret**.

   ![Adicionar o secret](../images/Building-the-App/CI/AapsBuilder69_AddSecret.png)

A partir da próxima compilação, os APKs também são salvos no Google Drive.

Já tem um valor `GDRIVE_OAUTH2` do arquivo de preparação dos outros métodos de compilação no navegador? Ele também funciona: adicione-o como o secret `GDRIVE_OAUTH2`.

O Google encerra o acesso se você não compilar por 6 meses, ou se você mudar a sua senha do Google. Nesse caso, a compilação avisa você: refaça estes passos. Veja [Refresh token do Google expirado](#aaps-ci-google-token-expired).

(aaps-builder-updates)=

## Atualizando o AAPS

O seu repositório nunca compila nada sozinho: você decide quando compilar, qual versão e qual variante. Quando uma nova versão do AAPS for lançada:

1. [Faça backup das suas configurações](#aaps-builder-step5) como explicado no passo 5.
2. Compile a nova versão como no [passo 4](#aaps-builder-step4). Deixe `latest`, ou digite o número da versão.
3. Baixe e instale-a como no [passo 5](#aaps-builder-step5).

**As atualizações dos passos de compilação** chegam até você sozinhas: a cada compilação, o seu repositório executa os passos de compilação lançados pelos desenvolvedores do AAPS em nightscout/aaps-builder. Nada muda no seu repositório, e não há compilação automática.

**As atualizações do seu arquivo de workflow** são raras: só quando o formulário **Run workflow** muda, por exemplo para uma nova variante de compilação, ou uma vez se o seu repositório foi feito com uma versão anterior da página de configuração (um repositório vazio com um arquivo de workflow curto) ou a partir do template antigo. A página [Atualizações e mudanças na documentação](../Maintenance/DocumentationUpdate.md) avisa quando isso acontece. O seu secret `KEYSTORE_SET` continua como está. Na página de configuração, abra **Updating your copy** no fim do passo 1:

1. Toque em **Open the newest workflow**. Em um computador, clique no **ícone de copiar** ("Copy raw file") no canto superior direito do arquivo. Em um telefone, abra a **versão em texto simples**, toque e segure o texto e depois escolha **Select all** e **Copy**.
2. Toque em **Open my workflow file**, depois no menu **⋯** no canto superior direito do arquivo e em **Edit file… In place** (em um computador, clique no lápis).
3. Substitua todo o texto pelo workflow copiado (em um telefone, toque e segure: **Select all** e depois **Paste**).
4. Toque em **Commit changes…** e depois em **Commit changes**.

A primeira linha do arquivo mostra a versão dele.

## Resolução de problemas

Algo deu errado? Veja [Resolução de problemas do AAPS Builder](#aaps-builder-troubleshooting).

```{toctree}
:hidden:

Página de configuração do AAPS Builder <BrowserBuildAapsBuilderSetup.md>
```
