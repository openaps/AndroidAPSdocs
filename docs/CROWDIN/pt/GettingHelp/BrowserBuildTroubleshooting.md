(aaps-ci-troubleshooting)=

# Compilação no navegador: resolução de problemas

```{note}
Esta página reúne dicas para resolver problemas da [Compilação no navegador](../SettingUpAaps/BrowserBuild.md).
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### Passo 1: o repositório

(aaps-builder-ts-repo-exists)=

#### "my-aaps already exists in this account"

![O repositório já existe](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

Já tem este repositório, por exemplo de uma tentativa anterior. Feche o separador do GitHub, mantenha esse nome no passo 1 da página de configuração e continue. Se já fez os passos 2 e 3 para ele, a sua chave continua lá: continue com o [passo 4](#aaps-builder-step4). Se foi criado com uma versão anterior da página de configuração, atualize o workflow uma vez, como explicado em [Atualizar o AAPS](#aaps-builder-updates). Prefere começar do zero? Escreva outro nome, por exemplo `my-aaps-2`, e use a mesma keystore no passo 2.

(aaps-builder-ts-user-not-found)=

#### «Não existe nenhum utilizador do GitHub com este nome»

![Utilizador do GitHub não encontrado](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- **«Não existe nenhum utilizador do GitHub com este nome»** no passo 1: escreva o seu nome de utilizador do GitHub, como aparece no seu perfil do GitHub, não o seu e-mail.
- **Não há o botão «Build AAPS» ou «Run workflow», ou o repositório está vazio**: o repositório não foi criado a partir do modelo. Apague-o (**Settings** → fim da página → **Delete this repository**) e repita o [passo 1](#aaps-builder-step1) com o botão **Create my private repository**.

### Passo 3: o secret

(aaps-builder-ts-404)=

#### «Page not found» (404)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **"Page not found" (404) quando a página de configuração abre o GitHub**: inicie sessão em github.com no mesmo navegador (o GitHub mostra 404 para repositórios privados quando não tem sessão iniciada). Se tiver sessão iniciada, o nome de utilizador ou o nome do repositório no passo 1 da página de configuração não corresponde ao seu repositório. Escreva os nomes exatos.

### Passo 4: a compilação

(aaps-builder-ts-workflow-not-found)=

#### «This workflow does not exist»

![This workflow does not exist](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

Logo após a criação do repositório, o GitHub pode ainda não ter lido o ficheiro de workflow: **Build AAPS** não aparece no separador **Actions** e não há o botão **Run workflow**. Qualquer pequena alteração ao ficheiro faz com que o GitHub o leia:

1. No seu repositório, abra **Code**, depois a pasta `.github`, depois `workflows` e depois o ficheiro `build.yml`.
2. Toque no menu **⋯** no canto superior direito do ficheiro e depois em **Edit file… In place** (num computador, clique no lápis).

   ![Menu do ficheiro](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. Toque mesmo no fim do texto e adicione uma linha vazia (Enter). Toque em **Commit changes…** no topo.

   ![Editor](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. Toque de novo em **Commit changes**.

   ![Commit changes](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. Abra de novo o separador **Actions**: **Build AAPS** aparece agora na lista de workflows (num telefone, a lista abre com o ícone à esquerda de **All workflows**). Toque nele e depois em **Run workflow**.

   ![Lista de workflows](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### A compilação falhou (cruz vermelha)

1. Na página de configuração, toque em **Open my builds** e toque na compilação com a cruz vermelha.

   ![Compilação falhada](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. A página da compilação mostra **Failure** e que parte falhou: **AAPS / Check** (o repositório, o secret, a versão ou a variante: nada foi compilado) ou **AAPS / Build AAPS**.

   ![Página da compilação: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. Desça até **Annotations**, com o dedo sobre o texto, não sobre o diagrama. As linhas vermelhas explicam o problema: toque em **Show more** para ler a mensagem completa e depois procure-a abaixo.

   ![Anotações](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **"Secret KEYSTORE_SET is missing"**: faça o passo 3 da página de configuração.
- **A compilação para com "This repository is PUBLIC"**: no seu repositório, abra **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private** e depois compile de novo.
- **"Version … does not exist"**: só podem ser compiladas versões publicadas do **AAPS**, as que estão na [página de tags](https://github.com/nightscout/AndroidAPS/tags) de nightscout/AndroidAPS, como `3.3.2.0`. Um nome de branch como `dev` não funciona. Use `latest` ou escreva uma tag exatamente como aparece na lista.
- **"Variant … is not supported"**: o seu ficheiro de workflow é uma versão antiga. Substitua-o como explicado em [Atualizar o AAPS](#aaps-builder-updates).
- **"The secret is too short"**, **"The secret is not a valid code"** ou **"The secret does not contain a keystore"**: foi colado o texto errado no secret, muitas vezes a própria palavra `KEYSTORE_SET`, ou só parte do código. No seu repositório, abra **Settings** → **Secrets and variables** → **Actions**, edite `KEYSTORE_SET` e cole de novo o código longo de **Copy secret** (repita primeiro o passo 2 da página de configuração, se a fechou).
- **"Keystore, password or alias is wrong"**: verifique a senha e o alias da sua keystore e depois repita os passos 2 e 3 da página de configuração.
- **"Google Drive access has expired or was revoked"**: repita o [passo 6](#aaps-builder-google-drive) e atualize o secret `GDRIVE_OAUTH2`.
- **"Process completed with exit code 1" e uma linha vermelha só com uma ligação para `services.gradle.org`**, ao fim de menos de um minuto: a compilação não conseguiu descarregar o Gradle, uma ferramenta de que precisa para compilar a app. O site do Gradle não estava a responder. O seu repositório e as suas definições estão bem. Espere meia hora e depois [execute de novo a compilação](#aaps-ci-rerun).
- **Outro erro**: [leia o registo da compilação](#aaps-ci-read-the-logs) e depois [execute de novo a compilação](#aaps-ci-rerun). Se voltar a falhar da mesma forma, peça ajuda com o nome do passo que falhou e as linhas do erro. Nunca partilhe o conteúdo dos seus secrets.

### Passo 5: a app

- **Não há link Download, ou abriu a app GitHub**: a app GitHub não consegue transferir compilações. Abra a compilação no Chrome, como explicado no [passo 5](#aaps-builder-step5). Para impedir que os links do GitHub abram na app: Android **Settings** (Definições) → **Apps** (Aplicações) → **GitHub** → **Open by default** (Abrir por predefinição) → desative **Open supported links** (Abrir links suportados).

## Resolução de problemas do AAPS-CI

(aaps-ci-read-the-logs)=
### Primeiro: descubra o que correu mal

Quando uma compilação falha, o GitHub guarda um registo de cada passo. O registo diz-lhe qual passo falhou e porquê. Leia-o antes de tentar qualquer outra coisa: a mensagem de erro é o que deve procurar nesta página, e é o que quem o ajudar vai pedir.

1. Na sua cópia do AndroidAPS no GitHub, abra **Actions**. Uma compilação que falhou tem uma cruz vermelha. Toque no nome dela.

   ![Execução falhada na lista Actions](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. O resumo da execução mostra **Failure** (falha) e, por baixo, o job que falhou (**Build AAPS**, com uma cruz vermelha).

   ![Resumo da execução](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. Desça até **Annotations** (anotações) e toque na linha vermelha **Build AAPS**.

   ![Anotações](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. O job abre-se. Os passos com um visto cinzento funcionaram. O passo com a cruz vermelha é o que falhou: o GitHub abre-o para si. Os passos seguintes foram ignorados (círculo cinzento).

   ![Passos do job](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. Leia as linhas logo acima de `Error: Process completed with exit code 1.`: elas explicam o problema. Neste exemplo, o passo **Retrieving Google Drive access token** falhou com `invalid_grant` e `Token has been expired or revoked.`, veja [O token de atualização do Google expirou](#aaps-ci-google-token-expired).

   ![Erro no registo](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
Vai pedir ajuda? Partilhe o nome do passo que falhou e as linhas de erro (uma captura de ecrã como a de cima serve). Nunca partilhe o conteúdo dos seus secrets.
```

(aaps-ci-update-secret)=
#### Atualizar um secret

Muitas correções significam substituir o valor de um secret. Na sua cópia do AndroidAPS no GitHub, vá a **Settings** → **Secrets and variables** → **Actions** e toque no lápis ao lado do secret.

![Lista de secrets](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

Introduza ou cole o novo valor e toque em **Update secret**. O GitHub nunca mostra o valor antigo: o campo está sempre vazio.

![Atualizar o secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### Executar de novo a compilação depois de uma correção

Depois de corrigir a causa, não precisa de começar do zero: abra a execução que falhou, toque em **...** (canto superior direito) e depois em **Re-run failed jobs**.

![Menu para executar de novo](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

Toque em **Re-run jobs**. Também pode iniciar uma nova compilação a partir de **Run workflow**, como habitualmente.

![Janela para executar de novo](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### Página web aaps-ci-preparation
  - A página de preparação é mostrada por um servidor local temporário (por exemplo o Simple Web Server num computador), que também recebe o token de atualização do Google.
  - Se vir o ecrã abaixo, o servidor local parou ou não está acessível.
  - Feche a página de preparação, verifique se o servidor local está a funcionar e depois abra de novo o aaps-ci-preparation.html da mesma forma que no Passo 2 e conclua os passos restantes. Isto é necessário sobretudo ao criar a primeira ligação ao Google durante a configuração.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### O token de atualização do Google expirou
  - Os tokens de atualização (refresh tokens) OAuth2 do Google expiram se não forem usados durante 6 meses e também podem deixar de ser válidos noutras situações (por exemplo, se alterou a senha da sua conta Google ou se retirou o acesso manualmente). Para mais informações, veja a [documentação OAuth2 do Google](https://developers.google.com/identity/protocols/oauth2).
  - No [registo da compilação](#aaps-ci-read-the-logs), o passo **Retrieving Google Drive access token** falha com `invalid_grant` e `Token has been expired or revoked.`:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - Se a sua compilação falhar por causa de um token de atualização do Google expirado ou retirado, tem de repetir os passos de [Autorização do Google Drive](#aaps-ci-google-drive-auth) para obter um novo token `GDRIVE_OAUTH2`, [atualizar o secret](#aaps-ci-update-secret) no seu repositório GitHub e depois [executar de novo a compilação](#aaps-ci-rerun).
  - Se a autorização falhar outra vez, ou se o Google já não pedir o seu consentimento, retire primeiro o acesso do AAPS à sua conta Google, veja [abaixo](#aaps-ci-google-remove-access).

(aaps-ci-google-remove-access)=
### Retirar o acesso do AAPS à sua conta Google e reiniciar a autorização
  - Se a autorização do Google Drive continuar a falhar, ou se quiser começar de novo do zero, retire primeiro o acesso que deu ao AAPS e depois faça a autorização outra vez.
  - No telefone, abra [https://myaccount.google.com](https://myaccount.google.com), toque em **Security** (Segurança), desça até **Your connections to third-party apps & services** (As suas ligações a apps e serviços de terceiros) e abra a lista de aplicações ligadas. Também pode ir diretamente para [https://myaccount.google.com/connections](https://myaccount.google.com/connections).
  - Toque em **AAPS** na lista.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - A página mostra o acesso que deu ao AAPS (os ficheiros do Google Drive usados com a aplicação). Toque em **Delete all** (Eliminar tudo) para retirar a ligação, ou toque em **See details** (Ver detalhes) para a ver primeiro.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - Na página de detalhes, toque em **Remove all access** (Remover todo o acesso).

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - Toque em **Confirm** (Confirmar).

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - O Google confirma que o AAPS já não tem acesso. O AAPS já não aparece na lista de aplicações ligadas.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - Agora reinicie a autorização do zero: feche **tanto** a página de preparação como a aplicação de gestão de ficheiros, abra de novo o aaps-ci-preparation.html a partir do gestor de ficheiros e repita os passos de [Autorização do Google Drive](#aaps-ci-google-drive-auth). O Google vai pedir-lhe de novo para conceder o acesso e a página vai dar-lhe um novo token `GDRIVE_OAUTH2`.
  - [Atualize o secret `GDRIVE_OAUTH2`](#aaps-ci-update-secret) no seu repositório GitHub com o novo token e depois [execute de novo a compilação](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### Desativar programas que possam interferir com a verificação OAuth
  - Desative qualquer VPN ou app de segurança (firewall, antimalware,...) no telefone antes de tentar obter a chave OAuth.

(aaps-ci-actions-permission)=
### Verificar as definições de permissões do GitHub Actions
  - Confirme que as políticas do GitHub Actions estão definidas como «Allow all actions and reusable workflows» (permitir todas as ações e workflows reutilizáveis) (Settings → Actions → General). Se o alterar, toque em **Save** por baixo das opções.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### Verificar as definições de permissões dos workflows do GitHub
  - Se a compilação falhar logo no início com um erro «Invalid workflow file» (ficheiro de workflow inválido) parecido com o de baixo, as permissões predefinidas dos workflows do seu repositório são demasiado restritas:

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - Confirme que as permissões dos workflows estão definidas como «Read and write permissions» (permissões de leitura e escrita) (Settings → Actions → General → Workflow permissions). Depois guarde e execute de novo o workflow de compilação.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### A compilação falha ao verificar a senha da keystore
  - No [registo da compilação](#aaps-ci-read-the-logs), o passo **Validating keystore, alias and password** falha com `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect`, seguido de `Keystore was tampered with, or password was incorrect`. A compilação para aí: a keystore e as senhas são verificadas antes de o AAPS ser compilado.

  ![Senha da keystore errada no registo da compilação](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - O workflow de compilação mantém todos os caracteres das suas senhas sem alterações. Introduza `KEYSTORE_PASSWORD` e `KEY_PASSWORD` exatamente como são, sem acrescentar uma barra invertida ou qualquer outro carácter de escape. Se acrescentou barras invertidas, [atualize os secrets](#aaps-ci-update-secret) com a senha exatamente como ela é. O exemplo abaixo está errado: a senha é `Example2026`, a barra invertida foi acrescentada.

  ![Senha introduzida com uma barra invertida a mais](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - Se a compilação continuar a falhar ao assinar o APK, embora a senha esteja correta, e a senha tiver `$`, um acento grave (backtick), `"` ou `\`, o ficheiro de workflow no seu fork é anterior a setembro de 2026 e ainda interpreta estes caracteres. [Sincronize o seu fork](#Update-to-new-version-update-your-repo) com a versão dev mais recente e depois execute de novo o workflow de compilação.
  - A barra vertical `|` é um caso especial. A página de preparação da [Opção 1](#aaps-ci-option1) junta a keystore, as senhas e o alias num único secret `KEYSTORE_SET`, separados por `|`, e o workflow divide-o por esse carácter. A senha gerada pela página de preparação tem apenas letras e números, por isso isto não pode acontecer com a Opção 1. Só pode acontecer se tiver criado um secret `KEYSTORE_SET` manualmente a partir de uma senha que contém `|`. Nesse caso, elimine o `KEYSTORE_SET` e introduza em vez dele os secrets separados da [Opção 2](#aaps-ci-option2).
