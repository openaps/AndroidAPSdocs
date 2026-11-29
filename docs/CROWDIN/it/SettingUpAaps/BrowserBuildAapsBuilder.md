(aaps-builder)=

# Build da browser con AAPS Builder

```{note}
Questo è il modo consigliato per creare AAPS da un **telefono Android**. Funziona anche da qualsiasi browser su un computer. Per gli altri modi di creare l'app da un computer o da un iPhone, vedi la panoramica [Build da browser](BrowserBuild.md).
```

```{contents} In this page
:backlinks: entry
:depth: 2
```

**AAPS Builder** crea l'app AAPS per te in GitHub, il sito gratuito che ospita il codice. Non devi installare nulla sul telefono e non c'è nessun file di preparazione da aprire.

Una pagina di configurazione ti guida passo per passo. La prima volta servono circa 10 minuti:

1. Crea la tua **copia privata** di AAPS Builder nel tuo account GitHub: la pagina di configurazione apre GitHub con tutto già compilato, tu devi solo confermare. Il workflow di build, il file che dice a GitHub come creare AAPS, c'è già.
2. Crea o carica la tua **chiave di firma** (il keystore).
3. Consegna la chiave al tuo repository come **secret** di GitHub.
4. Fai la **build** dell'app. Una build richiede da 15 a 30 minuti.
5. **Scarica e installa** l'app sul telefono.

**Non** devi fare il fork di AndroidAPS: il codice sorgente di AAPS viene scaricato dal repository ufficiale di AndroidAPS a ogni build. **Non** serve nemmeno Google Drive: scarichi l'app direttamente da GitHub.

```{admonition} Where the code comes from
:class: note

Il workflow di build è mantenuto dagli sviluppatori di AAPS nel repository [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), e il tuo repository ne è una copia. Il [workflow](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml) della tua copia è breve: esegue i [passi di build](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/aaps-builder.yml) che si trovano in quel repository, così i miglioramenti ti arrivano senza cambiare nulla nel tuo repository. Puoi leggere entrambi i file. Durante la build, il workflow scarica solo il codice sorgente ufficiale di AAPS e gli strumenti di build di GitHub. Il tuo keystore non lascia mai il tuo browser e il tuo repository privato.
```

(aaps-builder-before-you-start)=

## Prima di iniziare

Ti serve:

- Un **account GitHub** (gratuito). Se non ne hai uno, creane uno prima su [github.com](https://github.com/signup).
- Un **browser**: Chrome sul telefono, o qualsiasi browser su un computer. Accedi a github.com in quel browser prima di iniziare.
- **App GitHub sul telefono?** Puoi tenerla. Allora alcuni pulsanti della pagina di configurazione aprono l'app invece di Chrome. La build funziona nell'app, ma l'app **non può scaricare** l'AAPS finito: il [passo 5](#aaps-builder-step5) spiega come passare a Chrome per il download.
- Il tuo **keystore esistente** (file `.jks`), la sua password e il suo alias, se hai già creato AAPS in passato e vuoi aggiornarlo senza reinstallarlo.

```{warning}
**Il repository di build deve restare privato.** Tutto ciò che una build produce è visibile a chiunque possa vedere il repository. La pagina di configurazione crea per te un repository privato. Non renderlo mai pubblico e non fare invece il **fork** di AAPS Builder: un fork è sempre pubblico.

Un repository privato ha 2000 minuti gratuiti di GitHub Actions al mese, abbastanza per diverse build.
```

```{warning}
**Chiave nuova o chiave esistente: da questo dipende se potrai aggiornare AAPS.**

- **Hai già AAPS sul telefono, creato con un keystore che hai ancora**: scegli **Ho già un keystore** nella pagina di configurazione e caricalo. La prossima build aggiornerà AAPS senza reinstallarlo. Hai creato AAPS con la build da browser precedente (il tuo fork)? Il tuo keystore è nel tuo fork: [prima fanne una copia](#aaps-builder-from-fork).
- **Crei AAPS per la prima volta, oppure hai perso il keystore o la sua password**: scegli **Crea una nuova chiave**. Un'app firmata con una chiave nuova **non può aggiornare** un AAPS firmato con un'altra chiave. Devi esportare le impostazioni, copiare il file fuori dal telefono, disinstallare il vecchio AAPS, installare il nuovo e poi importare le impostazioni: vedi [Reinstallare AAPS con un nuovo keystore](#reinstall-aaps).

Da quel momento usa sempre la stessa chiave. Quando crei una nuova chiave, scarica il backup che la pagina offre e conservalo con la sua password e il suo alias (`key0`) in un posto sicuro, fuori dal telefono.
```

(aaps-builder-from-fork)=

## Se vieni dalla build da browser precedente (fork)

Salta questa sezione se non hai mai creato AAPS con il metodo precedente di build da browser (la tua copia, o fork, di AndroidAPS in GitHub, con il file di preparazione e Google Drive).

Il tuo keystore è salvato come secret nel tuo fork. GitHub non mostra mai più un secret, quindi non puoi copiarlo nel tuo nuovo repository. Prima fai una copia del tuo keystore, poi usala nel [passo 2](#aaps-builder-step2) con **Ho già un keystore**.

```{warning}
Non scegliere **Crea una nuova chiave**. Un AAPS creato con una chiave nuova non può aggiornare l'AAPS che hai sul telefono.
```

Qual è il tuo caso?

- **Hai usato l'Opzione 2** (hai caricato il tuo keystore da Android Studio) e hai ancora il file `.jks`, le sue password e il suo alias: qui non devi fare nulla. Usa quel file nel passo 2.
- **Hai usato l'Opzione 1** (il file di preparazione ha creato la tua chiave), oppure non hai più il file del keystore: esportalo dal tuo fork come descritto sotto.

Per esportare il keystore dal tuo fork:

1. Nel tuo fork apri **Settings** → **Secrets and variables** → **Actions** e aggiungi un secret chiamato `ZIP_PASSWORD`. Scegli una password con solo lettere inglesi e numeri. Protegge il file che stai per creare.
2. Apri la scheda **Actions** del tuo fork, tocca **CI Keystore Export**, poi **Run workflow**. Più dettagli: [Esportare il keystore](#ci-keystore-export).
3. Quando l'esecuzione ha il segno di spunta verde, apri il tuo Google Drive: il file `keystore.zip` è nella cartella **AAPS** → **KeyStore**. Se l'esecuzione fallisce al passo di Google Drive, l'accesso a Google Drive del tuo fork è scaduto: vedi [Google refresh token scaduto](#aaps-ci-google-token-expired).
4. Scarica `keystore.zip` e aprilo con la tua `ZIP_PASSWORD`: su un computer, oppure sul telefono con un'app di gestione file che sappia aprire i file ZIP protetti da password. Contiene:
   - `keystore.jks`: il tuo keystore,
   - `keyStoreInfo.txt`: la tua `KEYSTORE_PASSWORD`, `KEY_PASSWORD` e `ALIAS` (di solito `key0`).
5. Copia `keystore.jks` sul telefono (o su Google Drive, così puoi sceglierlo da lì).

Nel [passo 2](#aaps-builder-step2) della pagina di configurazione:

1. Tocca **Ho già un keystore**.
2. In **File keystore**, scegli `keystore.jks`.
3. In **Password del keystore**, scrivi la `KEYSTORE_PASSWORD` di `keyStoreInfo.txt`.
4. In **Alias della chiave**, scegli o scrivi l'`ALIAS` di `keyStoreInfo.txt`.
5. Se `KEY_PASSWORD` è diversa da `KEYSTORE_PASSWORD`, togli la spunta a **La password della chiave è uguale a quella del keystore** e scrivi la `KEY_PASSWORD`.

Conserva `keystore.zip` e la sua `ZIP_PASSWORD` in un posto sicuro, fuori dal telefono: è il backup della tua chiave.

Per salvare in Google Drive anche le build di AAPS Builder, fai il [passo 6](#aaps-builder-google-drive): la pagina di configurazione ti procura un nuovo `GDRIVE_OAUTH2`. Puoi tenere il tuo fork finché l'AAPS creato con AAPS Builder non è installato sul telefono.

## Apri la pagina di configurazione

**→ [Apri la pagina di configurazione di AAPS Builder](#aaps-builder-setup)**

La pagina di configurazione fa parte di questa documentazione, nella tua lingua. Tieni aperta anche questa pagina in un'altra scheda: le sezioni qui sotto spiegano ogni passo della pagina di configurazione più in dettaglio, con le schermate.

La pagina di configurazione apre ogni pagina di GitHub in una nuova scheda di Chrome. Per tornare alla pagina di configurazione, tocca il pulsante delle schede accanto alla barra degli indirizzi di Chrome (il quadrato con un numero) e scegli la pagina di configurazione di AAPS Builder.

![Selettore delle schede](../images/Building-the-App/CI/AapsBuilder36_TabSwitcher.png)

La pagina di configurazione funziona interamente nel tuo browser: la tua chiave e le tue password non vengono mai inviate da nessuna parte, tranne nel secret di GitHub in cui le incolli tu. A GitHub viene inviato solo il tuo nome utente GitHub, per controllare che esista. La pagina ricorda il tuo nome utente GitHub e il nome del repository, così puoi tornarci in qualsiasi momento per riaprire la pagina dei secret o le tue build.

![La pagina di configurazione di AAPS Builder](../images/Building-the-App/CI/AapsBuilder30_Step1.png)

(aaps-builder-step1)=

## Passo 1 – Crea il tuo repository di build privato

Questo passo crea la tua copia privata di AAPS Builder nel tuo account GitHub, con il workflow di build già dentro. Solo tu puoi vederlo, insieme alle app che crea.

1. Assicurati di aver fatto l'accesso a github.com in questo browser.

2. In **Il tuo nome utente GitHub**, scrivi il tuo nome utente GitHub, non la tua e-mail. La pagina lo controlla con GitHub: **✓ Utente GitHub trovato** significa che è giusto.

3. In **Nome del tuo repository**, lascia il suggerimento `my-aaps`. Se hai già creato il repository con un altro nome, scrivi esattamente quel nome.

   ```{note}
   **Hai già un repository AAPS Builder** (creato con una versione precedente della pagina di configurazione)? Non crearne uno nuovo: scrivi il suo nome esatto, salta **Crea il mio repository privato** e aggiorna il suo workflow una volta, come spiegato in [Aggiornare AAPS](#aaps-builder-updates). I tuoi secret restano come sono. Se vuoi comunque un nuovo repository, scegli un nome che non hai ancora, per esempio `my-aaps-2`, e usa lo stesso keystore nel passo 2.

   Non scrivere il nome del tuo fork di AndroidAPS: un fork è pubblico e fa già la build con il suo workflow **AAPS CI**.
   ```

   ![Pagina di configurazione, passo 1 compilato](../images/Building-the-App/CI/AapsBuilder31_Step1Filled.png)

4. Controlla la riga **Il tuo repository:**: mostra `github.com/<tuo nome utente>/my-aaps`. La pagina di configurazione ricorda il nome dall'ultima visita: controllalo ogni volta, prima di usare i suoi pulsanti.

5. Tocca **Crea il mio repository privato**.

   ![La riga del repository e il pulsante Crea il mio repository privato](../images/Building-the-App/CI/AapsBuilder33_Step1Button.png)

6. GitHub apre **Create a new repository** (crea un nuovo repository) in una nuova scheda. Tutto è già compilato: sotto **Start with a template** c'è il template `nightscout/aaps-builder` con **Include all branches** disattivato, e sotto **General** il tuo account come **Owner** e il nome che hai scelto.

   ![Pagina GitHub "Create a new repository" (crea un nuovo repository)](../images/Building-the-App/CI/AapsBuilder32_GitHubNewRepo.png)

   Non cambiare nulla.

7. Scorri in basso: sotto **Configuration**, **Choose visibility** è già su **Private**. Tocca il pulsante verde **Create repository**.

   ![Visibility Private e il pulsante Create repository](../images/Building-the-App/CI/AapsBuilder34_GitHubCreate.png)

   GitHub mostra il tuo nuovo repository: contiene una cartella `.github` (con il workflow di build) e un file `README.md`. **Torna alla scheda della pagina di configurazione** per il passo 2: tocca il pulsante delle schede accanto alla barra degli indirizzi di Chrome e scegli la pagina di configurazione.

   ![Nuovo repository](../images/Building-the-App/CI/AapsBuilder35_RepoCreated.png)

```{warning}
**Il tuo nuovo repository è vuoto**, senza file? Non è stato creato dal template e non può fare la build. Cancellalo (**Settings** → in fondo alla pagina → **Delete this repository**), poi tocca di nuovo **Crea il mio repository privato** nella pagina di configurazione.
```

```{tip}
GitHub dice **my-aaps already exists in this account** (my-aaps esiste già in questo account)? Hai già il tuo repository: chiudi la scheda di GitHub e vai avanti con la pagina di configurazione. Se la tua chiave è già nel repository, continua con il [passo 4](#aaps-builder-step4). Vedi [risoluzione problemi](#aaps-builder-ts-repo-exists).
```

(aaps-builder-step2)=

## Passo 2 – La tua chiave di firma

L'app deve essere firmata con la tua chiave. Scegli una delle due schede. Leggi prima l'[avviso su chiave nuova o chiave esistente](#aaps-builder-before-you-start).

![Passo 2 della pagina di configurazione: le due opzioni per la chiave](../images/Building-the-App/CI/AapsBuilder40_Step3.png)

### Ho già un keystore

1. Tocca **Ho già un keystore**.
2. In **File keystore**, scegli il tuo file `.jks` (oppure `.keystore`, `.p12`, `.pfx`). Su un telefono, copia prima il file sul telefono o su Google Drive.
3. In **Password del keystore**, scrivi la password del keystore.
4. In **Alias della chiave**, scegli il tuo alias dall'elenco, oppure scrivilo se non c'è un elenco. Per i keystore creati con Android Studio di solito è `key0`.
5. Se la password della chiave è diversa da quella del keystore, togli la spunta a **La password della chiave è uguale a quella del keystore** e scrivi la password della chiave.
6. Tocca **Controlla e continua**.

La pagina controlla la password e l'alias sul tuo dispositivo. **Keystore OK! Continua con il passo 3.** significa che tutto è a posto. Se dice che la password verrà controllata durante la build, continua comunque: la build ti avvisa se qualcosa non va.

### Crea una nuova chiave

1. Tocca **Crea una nuova chiave**.

2. Scegli una password e scrivila due volte. Regole: almeno 8 caratteri, solo le lettere a–z e A–Z, le cifre 0–9 e simboli come `! ? #`. Niente spazi, niente lettere accentate e non il carattere `|`.

3. Tocca **Crea chiave**. Servono alcuni secondi prima che compaia **Chiave creata**.

   ![Modulo della nuova chiave con la password scritta due volte](../images/Building-the-App/CI/AapsBuilder41_NewKey.png)

4. Tocca **Scarica il backup (aaps-keystore.jks)**. Se Chrome chiede **Scaricare di nuovo il file?**, sul telefono c'è già un backup più vecchio con lo stesso nome: tocca **Scarica di nuovo**. Chrome salva allora la nuova chiave come `aaps-keystore (1).jks`: è il file che va con questa chiave. Conservalo e non confonderlo con quello più vecchio.

   Tieni insieme queste tre cose, in un posto sicuro fuori dal telefono (per esempio nel tuo spazio cloud):

   - il file `aaps-keystore.jks`,
   - la tua password,
   - l'alias della chiave: **`key0`**.

   Ti servono tutti e tre se un giorno creerai AAPS in un altro modo, per esempio con Android Studio. Le chiavi create con una versione precedente della pagina di configurazione hanno l'alias `aaps`.

   ![Chiave creata e riquadro del backup](../images/Building-the-App/CI/AapsBuilder42_KeyCreated.png)

(aaps-builder-step3)=

## Passo 3 – Consegna la chiave al tuo repository

Il passo 3 si sblocca quando il passo 2 è fatto. La tua chiave, le sue password e il suo alias vengono riuniti in un unico valore, il secret `KEYSTORE_SET`.

1. Tocca **Apri la pagina dei secret**.

![Passo 3 della pagina di configurazione](../images/Building-the-App/CI/AapsBuilder43_Step4.png)

2. GitHub apre la pagina **New secret** (nuovo secret) del tuo repository. Su un telefono si trova sotto il menu delle impostazioni: scorri verso il basso.

![Modulo "New secret" di GitHub](../images/Building-the-App/CI/AapsBuilder11_NewSecret.png)

3. Passa alla scheda della pagina di configurazione e tocca **Copia nome**. Torna alla scheda di GitHub e incollalo nel piccolo campo **Name** (nome). Il nome è `KEYSTORE_SET`.

4. Passa alla scheda della pagina di configurazione e tocca **Copia secret**. Torna alla scheda di GitHub e incollalo nel grande riquadro **Secret** (su un telefono, con una pressione lunga). Il secret è un codice molto lungo, di migliaia di caratteri: la pagina di configurazione ne mostra i primi caratteri accanto al pulsante. Non incollarci la parola `KEYSTORE_SET`.

5. Tocca **Add secret** (aggiungi secret). `KEYSTORE_SET` ora compare sotto **Repository secrets** (secret del repository).

![Elenco dei secret del repository con KEYSTORE_SET](../images/Building-the-App/CI/AapsBuilder13_SecretList.png)

Questo passo si fa una volta sola.

```{tip}
GitHub mostra **Page not found** (404, pagina non trovata)? Prima controlla di aver fatto l'accesso a github.com in questo browser: GitHub mostra 404 per i repository privati quando non hai fatto l'accesso. Altrimenti il nome utente o il nome del repository del passo 1 non corrisponde al tuo repository. Controlla il nome su github.com, correggilo nel passo 1 e tocca di nuovo il pulsante.
```

(aaps-builder-step4)=

## Passo 4 – Fai la build dell'app

1. Nella pagina di configurazione, tocca **Apri la pagina di build**. GitHub apre la pagina **Build AAPS** del tuo repository.

   ![Pagina GitHub "Build AAPS" con il pulsante Run workflow](../images/Building-the-App/CI/AapsBuilder15_BuildPage.png)

   Se si apre invece l'**app GitHub**: tocca **RUN WORKFLOW**, controlla la versione e la variante, e tocca di nuovo **RUN WORKFLOW**. L'app può ancora mostrare **Nothing to see here** (niente da vedere): trascina l'elenco verso il basso per aggiornarlo e vedere la tua build. Poi continua con il passo 4 qui sotto.

2. Se GitHub lo chiede, tocca il pulsante verde per attivare i workflow.

   L'elenco dei workflow mostra due voci: usa **Build AAPS**. Ignora **AAPS Builder**: contiene i passi di build e non ha il pulsante **Run workflow**.

3. Tocca **Run workflow** (esegui workflow). Si apre un piccolo modulo:
   - **Version** (versione): lascia `latest` per creare l'ultima release di AAPS, oppure scrivi un numero di release come `4.0.0`.
   - **Variant** (variante): lascia `fullRelease` per il normale uso con un micro. Le altre varianti sono spiegate in [varianti di build](#browserbuild-variant). `aapsclient3Release` crea **AAPSClient3**, disponibile dalla versione 4.0 di **AAPS** (vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions)).
   - Tocca il pulsante verde **Run workflow**.

   ![Modulo "Run workflow" con latest e fullRelease](../images/Building-the-App/CI/AapsBuilder16_RunWorkflow.png)

4. La build parte e mostra **In progress** (in corso), con due parti: **AAPS / Check**, poi **AAPS / Build AAPS**.

   ![Build in corso](../images/Building-the-App/CI/AapsBuilder45_BuildRunning.png)

5. Aspetta da 15 a 30 minuti. Un segno di spunta verde significa che la build è finita. Una croce rossa significa che è fallita: apri la build per leggere il messaggio, poi vedi la [risoluzione dei problemi](#aaps-builder-troubleshooting).

   ![Build finita con il segno di spunta verde](../images/Building-the-App/CI/AapsBuilder22_BuildDone.png)

   ```{tip}
   **E-mail a build finita:** GitHub ti scrive solo quando una build fallisce. Per riceverla anche quando riesce: su github.com apri la tua immagine del profilo → **Settings** → **Notifications** → **System** → **Actions**, e togli la spunta a **Only notify for failed workflows**.
   ```

Se non c'è il pulsante **Build AAPS** o **Run workflow**:

- Apri il tuo repository e controlla che abbia una cartella `.github` con il file `workflows/build.yml`. Se il repository è vuoto, non è stato creato dal template: cancellalo (**Settings** → in fondo alla pagina → **Delete this repository**) e rifai il [passo 1](#aaps-builder-step1) con il pulsante.
- Il file c'è, ma GitHub mostra **This workflow does not exist** (questo workflow non esiste): vedi la [risoluzione dei problemi](#aaps-builder-ts-workflow-not-found).
- Apri la scheda **Actions**. Se dice che i workflow sono disattivati, tocca il pulsante verde per attivarli, poi tocca **Build AAPS** nell'elenco.

(aaps-builder-step5)=

## Passo 5 – Installa l'app sul telefono

```{warning}
**Prima di ogni aggiornamento**, [esporta le impostazioni](#ExportImportSettings-Automating-Settings-Export) in AAPS e copia il file **fuori dal telefono** (Google Drive, Dropbox…). Conserva lì anche diverse esportazioni precedenti e i file APK, così puoi sempre tornare indietro.
```

1. Sul telefono, apri la pagina di configurazione in **Chrome**. Accedi a github.com, se richiesto.
2. Tocca **Apri le mie build**, poi la build più recente con il segno di spunta verde.

   ```{admonition} The GitHub app opened instead of Chrome?
   :class: note

   L'app GitHub non può scaricare le build. Nell'app apri la build più recente, poi tocca **Artifacts ↗**, oppure tocca l'icona di condivisione in alto e scegli **Chrome** (oppure **Copy link**, poi incolla il link nella barra degli indirizzi di Chrome). La build si apre in Chrome: continua lì con il passo successivo.

   Per non far aprire i link di GitHub nell'app: **Impostazioni** di Android → **App** → **GitHub** → **Apri per impostazione predefinita** → disattiva **Apri link supportati**.
   ```

   ![Build finita: stato Success e 2 artifact](../images/Building-the-App/CI/AapsBuilder50_RunSummary.png)

3. Scorri fino al riepilogo della build e tocca il link **Download AAPS**.

   ![Riepilogo della build con il link Download AAPS](../images/Building-the-App/CI/AapsBuilder51_DownloadLink.png)

   ```{tip}
   Scorri con il dito sul testo, non sul diagramma dei passi della build: il diagramma si muove al posto della pagina.
   ```

   Puoi anche scorrere più in basso fino a **Artifacts** e toccare l'icona di download accanto a `aaps-….apk`.

   ![Artifacts con le app per il telefono e per l'orologio](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

4. Quando il download è finito, apri il menu di Chrome **⋮** → **Download**, tocca `aaps-….apk` e scegli **Installa**. Se richiesto, consenti l'installazione di app da questa fonte.

   ![Download di Chrome con l'APK di AAPS](../images/Building-the-App/CI/AapsBuilder29_Downloads.png)

`aaps-wear-….apk` è l'app per lo smartwatch. Saltalo se non ne usi uno.

L'app resta nella pagina della build per **14 giorni**. Non compare sotto **Code** nel tuo repository. Copiala in un posto sicuro, fuori dal telefono, insieme alle esportazioni delle impostazioni.

Per altri modi di installare l'app, vedi [Trasferire e installare AAPS sul telefono](TransferringAndInstallingAaps.md).

```{note}
Da settembre 2026, la [verifica degli sviluppatori Android](#android-developer-verification) di Google può impedire di installare l'APK toccando il file, a seconda del tuo Paese. Le soluzioni gratuite sono spiegate in quella pagina.
```

(aaps-builder-google-drive)=

## Passo 6 (facoltativo) – Salva l'app anche in Google Drive

Puoi anche far salvare ogni build sul tuo Google Drive, nella cartella `AAPS/<version>`. È facoltativo: l'app è sempre disponibile nella pagina della build.

Serve un altro secret, `GDRIVE_OAUTH2`. Il passo 6 della pagina di configurazione te lo procura da Google, su un telefono o su un computer. **AAPS** potrà così vedere e modificare solo i file che crea nel tuo Google Drive, nient'altro.

1. Nella pagina di configurazione, tocca **Collega Google Drive**. Google si apre in una nuova scheda.

2. Scegli il tuo account Google e consenti l'accesso. Se Google dice che l'app non è verificata, tocca **Advanced** (avanzate), poi **Go to …** (vai a…).

   ![Scegli un account](../images/Building-the-App/CI/AapsBuilder61_GoogleChoose.png)

   ![Continua](../images/Building-the-App/CI/AapsBuilder63_GoogleContinue.png)

3. La nuova scheda mostra allora un errore come **This site can't be reached** o **127.0.0.1 refused to connect**. **È normale:** la risposta di Google è nell'indirizzo di quella scheda. Tocca la barra degli indirizzi, poi l'icona di copia accanto all'indirizzo (su un computer: seleziona tutto l'indirizzo e copialo). Inizia con `http://127.0.0.1:47913/`.

   ![Impossibile raggiungere il sito](../images/Building-the-App/CI/AapsBuilder64_GoogleAnswer.png)

   ![Icona di copia](../images/Building-the-App/CI/AapsBuilder65_CopyAddress.png)

4. Torna alla scheda della pagina di configurazione entro pochi minuti: la risposta di Google vale solo per poco tempo e una sola volta. Incolla l'indirizzo in **Incolla qui l'indirizzo copiato** e tocca **Ottieni GDRIVE_OAUTH2**. La pagina mostra **GDRIVE_OAUTH2 è pronto**.

   ![Indirizzo incollato](../images/Building-the-App/CI/AapsBuilder67_Pasted.png)

   ![GDRIVE_OAUTH2 è pronto](../images/Building-the-App/CI/AapsBuilder68_Ready.png)

5. Tocca **Apri la pagina dei secret**. Tocca **Copia nome**, poi incollalo nel piccolo campo **Name** (il nome è `GDRIVE_OAUTH2`). Tocca **Copia secret**, incollalo nel grande riquadro **Secret** e tocca **Add secret**.

   ![Aggiungi il secret](../images/Building-the-App/CI/AapsBuilder69_AddSecret.png)

Dalla prossima build, gli APK vengono salvati anche su Google Drive.

Hai già un valore `GDRIVE_OAUTH2` dal file di preparazione degli altri metodi di build da browser? Funziona anche quello: aggiungilo come secret `GDRIVE_OAUTH2`.

Google blocca l'accesso se non fai build per 6 mesi o se cambi la password di Google. In quel caso la build te lo segnala: ripeti questi passi. Vedi [Google refresh token scaduto](#aaps-ci-google-token-expired).

(aaps-builder-updates)=

## Aggiornare AAPS

Il tuo repository non crea mai nulla da solo: sei tu a decidere quando fare la build, quale versione e quale variante. Quando esce una nuova versione di AAPS:

1. [Fai il backup delle impostazioni](#aaps-builder-step5) come spiegato nel passo 5.
2. Fai la build della nuova versione come nel [passo 4](#aaps-builder-step4). Lascia `latest`, oppure scrivi il numero della versione.
3. Scaricala e installala come nel [passo 5](#aaps-builder-step5).

**Gli aggiornamenti dei passi di build** ti arrivano da soli: a ogni build il tuo repository esegue i passi di build rilasciati dagli sviluppatori di AAPS in nightscout/aaps-builder. Nel tuo repository non cambia nulla e non c'è nessuna build automatica.

**Gli aggiornamenti del tuo file workflow** sono rari: servono solo quando cambia il modulo **Run workflow**, per esempio per una nuova variante di build, oppure una volta se il tuo repository è stato creato con una versione precedente della pagina di configurazione (un repository vuoto con un breve file workflow) o dal vecchio template. Lo dice la pagina [Aggiornamenti e modifiche della documentazione](../Maintenance/DocumentationUpdate.md). Il tuo segreto `KEYSTORE_SET` resta com'è. Nella pagina di configurazione apri **Aggiornare la tua copia**, alla fine del passo 1:

1. Tocca **Apri il workflow più recente**. Su un computer, clicca sull'**icona di copia** ("Copy raw file") in alto a destra del file. Su un telefono, apri invece la **versione in solo testo**, tieni premuto sul testo, poi tocca **Select all** e **Copy**.
2. Tocca **Apri il mio file workflow**, poi il menu **⋯** in alto a destra del file e **Edit file… In place** (su un computer, clicca sulla matita).
3. Sostituisci tutto il testo con il workflow copiato (su un telefono, pressione lunga: **Select all**, poi **Paste**).
4. Tocca **Commit changes…**, poi **Commit changes**.

La prima riga del file mostra la sua versione.

## Risoluzione problemi

Qualcosa è andato storto? Vedi la [risoluzione problemi di AAPS Builder](#aaps-builder-troubleshooting).

```{toctree}
:hidden:

Pagina di configurazione di AAPS Builder <BrowserBuildAapsBuilderSetup.md>
```
