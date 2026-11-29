(aaps-ci-troubleshooting)=

# Build da browser: risoluzione problemi

```{note}
Questa pagina raccoglie consigli per risolvere i problemi della [Build da browser](../SettingUpAaps/BrowserBuild.md).
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### Passo 1: il repository

(aaps-builder-ts-repo-exists)=

#### "my-aaps already exists in this account" (my-aaps esiste già in questo account)

![Il repository esiste già](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

Hai già questo repository, per esempio da un tentativo precedente. Chiudi la scheda di GitHub, tieni quel nome nel passo 1 della pagina di configurazione e vai avanti. Se per quel repository hai già fatto i passi 2 e 3, la tua chiave è ancora lì: continua con il [passo 4](#aaps-builder-step4). Se è stato creato con una versione precedente della pagina di configurazione, aggiorna una volta il suo workflow come spiegato in [Aggiornare AAPS](#aaps-builder-updates). Preferisci ricominciare da zero? Scrivi un altro nome, per esempio `my-aaps-2`, e usa lo stesso keystore nel passo 2.

(aaps-builder-ts-user-not-found)=

#### "Nessun utente GitHub con questo nome"

![Nessun utente GitHub](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- **"Nessun utente GitHub con questo nome"** nel passo 1: scrivi il tuo nome utente GitHub, come appare nel tuo profilo GitHub, non la tua e-mail.
- **Manca il pulsante "Build AAPS" o "Run workflow", oppure il repository è vuoto**: il repository non è stato creato dal template. Cancellalo (**Settings** → in fondo alla pagina → **Delete this repository**) e rifai il [passo 1](#aaps-builder-step1) con il pulsante **Crea il mio repository privato**.

### Passo 3: il secret

(aaps-builder-ts-404)=

#### "Page not found" (404)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **"Page not found" (404) quando la pagina di configurazione apre GitHub**: accedi a github.com nello stesso browser (GitHub mostra 404 per i repository privati quando non hai fatto l'accesso). Se hai fatto l'accesso, il nome utente o il nome del repository nel passo 1 della pagina di configurazione non corrisponde al tuo repository. Scrivi i nomi esatti.

### Passo 4: la build

(aaps-builder-ts-workflow-not-found)=

#### "This workflow does not exist" (questo workflow non esiste)

![This workflow does not exist (questo workflow non esiste)](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

Subito dopo la creazione del repository, GitHub potrebbe non aver ancora letto il suo file workflow: **Build AAPS** manca nella scheda **Actions** e non c'è il pulsante **Run workflow**. Basta una piccola modifica al file perché GitHub lo legga:

1. Nel tuo repository apri **Code**, poi la cartella `.github`, poi `workflows`, poi il file `build.yml`.
2. Tocca il menu **⋯** in alto a destra del file, poi **Edit file… In place** (su un computer, clicca sulla matita).

   ![Menu del file](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. Tocca alla fine del testo e aggiungi una riga vuota (Invio). Tocca **Commit changes…** in alto.

   ![Editor](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. Tocca di nuovo **Commit changes**.

   ![Commit changes](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. Apri di nuovo la scheda **Actions**: ora **Build AAPS** è nell'elenco dei workflow (su un telefono, l'elenco si apre con l'icona a sinistra di **All workflows**). Toccalo, poi tocca **Run workflow**.

   ![Elenco dei workflow](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### La build non è riuscita (croce rossa)

1. Nella pagina di configurazione tocca **Apri le mie build** e poi la build con la croce rossa.

   ![Build non riuscita](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. La pagina della build mostra **Failure** e quale parte non è riuscita: **AAPS / Check** (il repository, il secret, la versione o la variante: non è stato creato niente) oppure **AAPS / Build AAPS**.

   ![Pagina della build: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. Scorri verso il basso fino ad **Annotations**, con il dito sul testo, non sul diagramma. Le righe rosse spiegano il problema: tocca **Show more** per leggere tutto il messaggio, poi cercalo qui sotto.

   ![Annotations](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **"Secret KEYSTORE_SET is missing"**: fai il passo 3 della pagina di configurazione.
- **La build si ferma con "This repository is PUBLIC"**: nel tuo repository apri **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private**, poi rifai la build.
- **"Version … does not exist"**: si possono creare solo le versioni rilasciate di **AAPS**, quelle nella [pagina dei tag](https://github.com/nightscout/AndroidAPS/tags) di nightscout/AndroidAPS, come `3.3.2.0`. Il nome di un branch come `dev` non funziona. Usa `latest`, oppure scrivi un tag esattamente come è nell'elenco.
- **"Variant … is not supported"**: il tuo file workflow è una versione vecchia. Sostituiscilo come spiegato in [Aggiornare AAPS](#aaps-builder-updates).
- **"Il secret è troppo corto"**, **"Il secret non è un codice valido"** o **"Il secret non contiene un keystore"**: nel secret è stato incollato il testo sbagliato, spesso la parola `KEYSTORE_SET` stessa, oppure solo una parte del codice. Nel tuo repository apri **Settings** → **Secrets and variables** → **Actions**, modifica `KEYSTORE_SET` e incolla di nuovo il lungo codice di **Copia secret** (prima rifai il passo 2 della pagina di configurazione, se l'hai chiusa).
- **"Keystore, password or alias is wrong"**: controlla la password e l'alias del tuo keystore, poi rifai i passi 2 e 3 della pagina di configurazione.
- **"Google Drive access has expired or was revoked"**: rifai il [passo 6](#aaps-builder-google-drive) e aggiorna il secret `GDRIVE_OAUTH2`.
- **"Process completed with exit code 1" e una riga rossa con solo un link a `services.gradle.org`**, dopo meno di un minuto: la build non è riuscita a scaricare Gradle, uno strumento che le serve per compilare l'app. Il sito di Gradle non rispondeva. Il tuo repository e le tue impostazioni sono a posto. Aspetta mezz'ora, poi [avvia di nuovo la build](#aaps-ci-rerun).
- **Un altro errore**: [leggi il log della build](#aaps-ci-read-the-logs), poi [avvia di nuovo la build](#aaps-ci-rerun). Se non riesce di nuovo nello stesso modo, chiedi aiuto indicando il nome del passaggio non riuscito e le righe di errore. Non condividere mai il contenuto dei tuoi secret.

### Passo 5: l'app

- **Nessun link Download, oppure si è aperta l'app GitHub**: l'app GitHub non può scaricare le build. Apri la build in Chrome come spiegato nel [passo 5](#aaps-builder-step5). Per non far aprire i link di GitHub nell'app: **Impostazioni** di Android → **App** → **GitHub** → **Apri per impostazione predefinita** → disattiva **Apri link supportati**.

## Risoluzione problemi di AAPS-CI

(aaps-ci-read-the-logs)=
### Prima di tutto: capire cosa è andato storto

Quando una build fallisce, GitHub conserva un log di ogni passo. Il log ti dice quale passo è fallito e perché. Leggilo prima di fare altro: il messaggio di errore è ciò che cerchi in questa pagina e ciò che ti chiederanno le persone che ti aiutano.

1. Nella tua copia di AndroidAPS su GitHub apri **Actions**. Una build fallita ha una croce rossa. Tocca il suo nome.

   ![Esecuzione fallita nell'elenco di Actions](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. Il riepilogo dell'esecuzione mostra **Failure** e, sotto, il job fallito (**Build AAPS**, con una croce rossa).

   ![Riepilogo dell'esecuzione](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. Scorri fino a **Annotations** e tocca la riga rossa **Build AAPS**.

   ![Annotations](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. Si apre il job. I passi con la spunta grigia sono riusciti. Il passo con la croce rossa è quello fallito: GitHub lo apre per te. I passi dopo di lui sono stati saltati (cerchio grigio).

   ![Passi del job](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. Leggi le righe subito sopra `Error: Process completed with exit code 1.`: spiegano il problema. In questo esempio il passo **Retrieving Google Drive access token** è fallito con `invalid_grant` e `Token has been expired or revoked.`, vedi [Il refresh token di Google è scaduto](#aaps-ci-google-token-expired).

   ![Errore nel log](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
Chiedi aiuto? Condividi il nome del passo fallito e le righe di errore (va bene anche uno screenshot come quello sopra). Non condividere mai il contenuto dei tuoi secret.
```

(aaps-ci-update-secret)=
#### Aggiornare un secret

Molte soluzioni consistono nel sostituire il valore di un secret. Nella tua copia di AndroidAPS su GitHub vai su **Settings** → **Secrets and variables** → **Actions** e tocca la matita accanto al secret.

![Elenco dei secret](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

Inserisci o incolla il nuovo valore e tocca **Update secret**. GitHub non mostra mai il vecchio valore: il campo è sempre vuoto.

![Update secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### Rilanciare la build dopo una correzione

Dopo aver risolto la causa non devi ricominciare da capo: apri l'esecuzione fallita, tocca **...** (in alto a destra), poi **Re-run failed jobs**.

![Menu Re-run](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

Tocca **Re-run jobs**. Puoi anche avviare una nuova build da **Run workflow**, come al solito.

![Finestra Re-run](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### Pagina web aaps-ci-preparation
  - La pagina di preparazione viene mostrata da un server locale temporaneo (per esempio Simple Web Server su un computer), che riceve anche il refresh token di Google.
  - Se vedi la schermata qui sotto, il server locale si è fermato o non è raggiungibile.
  - Chiudi la pagina di preparazione, controlla che il server locale sia in esecuzione, poi riapri aaps-ci-preparation.html come nel Passo 2 e completa i passi rimanenti. Serve soprattutto quando crei la prima connessione con Google durante la configurazione.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### Il refresh token di Google è scaduto
  - I refresh token OAuth2 di Google scadono se non vengono usati per 6 mesi. Possono diventare non validi anche in altri casi (per esempio se hai cambiato la password del tuo account Google o hai revocato l'accesso a mano). Per maggiori dettagli, consulta la [documentazione OAuth2 di Google](https://developers.google.com/identity/protocols/oauth2).
  - Nel [log della build](#aaps-ci-read-the-logs) il passo **Retrieving Google Drive access token** fallisce con `invalid_grant` e `Token has been expired or revoked.`:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - Se la build fallisce perché il refresh token di Google è scaduto o revocato, devi rifare i passi di [Google Drive Auth](#aaps-ci-google-drive-auth) per ottenere un nuovo token `GDRIVE_OAUTH2`, [aggiornare il secret](#aaps-ci-update-secret) nel tuo repository GitHub e poi [rilanciare la build](#aaps-ci-rerun).
  - Se l'autorizzazione fallisce di nuovo, o Google non ti chiede più il consenso, rimuovi prima l'accesso esistente di AAPS dal tuo account Google, vedi [qui sotto](#aaps-ci-google-remove-access).

(aaps-ci-google-remove-access)=
### Rimuovere l'accesso di AAPS dal tuo account Google e ripartire con l'autorizzazione
  - Se l'autorizzazione di Google Drive continua a fallire, o vuoi ripartire da zero, rimuovi prima l'accesso che avevi dato ad AAPS, poi rifai l'autorizzazione.
  - Sul telefono apri [https://myaccount.google.com](https://myaccount.google.com), tocca **Security**, scorri fino a **Your connections to third-party apps & services** e apri l'elenco delle app collegate. Puoi anche andare direttamente a [https://myaccount.google.com/connections](https://myaccount.google.com/connections).
  - Tocca **AAPS** nell'elenco.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - La pagina mostra l'accesso che hai dato ad AAPS (i file di Google Drive usati con l'app). Tocca **Delete all** per rimuovere la connessione, oppure **See details** per controllarla prima.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - Nella pagina dei dettagli tocca **Remove all access**.

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - Tocca **Confirm**.

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Google conferma che AAPS non ha più accesso. AAPS non compare più nell'elenco delle app collegate.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - Ora riparti con un'autorizzazione pulita: chiudi **sia** la pagina di preparazione sia l'app di gestione file, riapri aaps-ci-preparation.html dalla gestione file e rifai i passi di [Google Drive Auth](#aaps-ci-google-drive-auth). Google ti chiederà di nuovo l'accesso e la pagina ti darà un nuovo token `GDRIVE_OAUTH2`.
  - [Aggiorna il secret `GDRIVE_OAUTH2`](#aaps-ci-update-secret) nel tuo repository GitHub con il nuovo token, poi [rilancia la build](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### Disattivare i software che possono disturbare la verifica OAuth
  - Prima di provare a ottenere la chiave OAuth, disattiva sul telefono ogni VPN o app di sicurezza (firewall, antimalware, ...).

(aaps-ci-actions-permission)=
### Controllare i permessi di GitHub Actions
  - Controlla che le regole di GitHub Actions siano su “Allow all actions and reusable workflows” (Settings → Actions → General). Se lo cambi, premi **Save** sotto le opzioni.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### Controllare i permessi dei workflow di GitHub
  - Se la build fallisce subito con un errore "Invalid workflow file" simile a quello qui sotto, i permessi predefiniti dei workflow del tuo repository sono troppo restrittivi:

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - Controlla che i permessi dei workflow siano su “Read and write permissions” (Settings → Actions → General → Workflow permissions), poi salva e riavvia il workflow di build.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### La build fallisce al controllo della password del keystore
  - Nel [log della build](#aaps-ci-read-the-logs) il passo **Validating keystore, alias and password** fallisce con `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect`, seguito da `Keystore was tampered with, or password was incorrect`. La build si ferma lì: keystore e password vengono controllati prima di creare AAPS.

  ![Password del keystore errata nel log della build](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - Il workflow di build mantiene intatto ogni carattere delle tue password. Inserisci `KEYSTORE_PASSWORD` e `KEY_PASSWORD` esattamente come sono, senza aggiungere backslash o altri caratteri di escape. Se hai aggiunto dei backslash, [aggiorna i secret](#aaps-ci-update-secret) con la password esattamente com'è. L'esempio qui sotto è sbagliato: la password è `Example2026`, il backslash è stato aggiunto.

  ![Password inserita con un backslash aggiunto](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - Se la build fallisce ancora durante la firma dell'APK anche se la password è corretta, e la password contiene `$`, un apice inverso (backtick), `"` o `\`, il file workflow nel tuo fork è precedente a settembre 2026 e interpreta ancora questi caratteri. [Sincronizza il tuo fork](#Update-to-new-version-update-your-repo) con l'ultimo dev, poi rilancia il workflow di build.
  - La barra verticale `|` è un caso particolare. La pagina di preparazione dell'[Opzione 1](#aaps-ci-option1) unisce keystore, password e alias in un unico secret `KEYSTORE_SET`, separati da `|`, e il workflow lo divide in base a quel carattere. La password generata dalla pagina di preparazione contiene solo lettere e cifre, quindi con l'Opzione 1 questo non può succedere. Può succedere solo se hai creato tu un secret `KEYSTORE_SET` con una password che contiene `|`. In quel caso cancella `KEYSTORE_SET` e inserisci invece i secret separati dell'[Opzione 2](#aaps-ci-option2).
