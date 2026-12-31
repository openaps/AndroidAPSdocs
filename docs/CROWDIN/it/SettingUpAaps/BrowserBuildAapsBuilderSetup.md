(aaps-builder-setup)=

# Pagina di configurazione di AAPS Builder

Crea la tua app **AAPS** in GitHub. Niente programmi da installare, niente terminale. La prima volta servono circa 10 minuti, poi avvii tu ogni build.

Ogni passo è spiegato più in dettaglio, con le schermate, in [Build da browser con AAPS Builder](#aaps-builder). Tieni aperta quella pagina in un'altra scheda.

I pulsanti qui sotto aprono GitHub in una nuova scheda di Chrome. Per tornare a questa pagina, tocca il pulsante delle schede accanto alla barra degli indirizzi di Chrome (il quadrato con un numero) e scegli questa pagina.

(aaps-builder-setup-step1)=

## Passo 1 – Crea il tuo repository di build privato

Questo crea la tua copia privata di AAPS Builder nel tuo account GitHub: un repository con il workflow di build già dentro. Solo tu puoi vederlo, insieme alle app che crea. **Non** devi fare il fork di AndroidAPS: il codice sorgente di AAPS viene scaricato dal repository ufficiale di AndroidAPS a ogni build.

<label class="aapsb-label" for="aapsb-user">Il tuo nome utente GitHub</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Prima accedi a github.com in questo browser (non hai un account? creane uno gratis). Poi torna qui. Usa il tuo nome utente (lo vedi nel tuo profilo GitHub), non la tua e-mail: la pagina chiede a GitHub se questo nome utente esiste.

<label class="aapsb-label" for="aapsb-repo">Nome del tuo repository</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Lascia il suggerimento. Hai già creato il repository con un altro nome? Scrivi qui esattamente quel nome.

```{note}
**Hai già un repository AAPS Builder** (creato con una versione precedente di questa pagina)? Non crearne uno nuovo: scrivi qui il suo nome esatto, salta il pulsante qui sotto e aggiorna una volta il suo workflow: vedi **Aggiornare la tua copia** alla fine di questo passo. I tuoi secret restano come sono.

Se vuoi comunque un nuovo repository, scegli un nome che non hai ancora, per esempio `my-aaps-2`, e usa lo stesso keystore nel passo 2.

Non scrivere il nome del tuo fork di AndroidAPS: un fork è pubblico e fa già la build con il suo workflow **AAPS CI**.
```

Il tuo repository:<code class="aapsb-repoUrl"></code>

Controlla questo nome prima di usare i pulsanti qui sotto: la pagina ricorda il nome dall'ultima visita.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Crea il mio repository privato</a>

Nella pagina GitHub che si apre, tutto è già compilato: il template `nightscout/aaps-builder`, il tuo account come proprietario, il nome del tuo repository e **Private**. Non cambiare nulla e lascia **Include all branches** senza spunta.

1. Clicca il pulsante verde **Create repository** (crea repository).
2. GitHub mostra il tuo nuovo repository con una cartella `.github` e un file `README.md`: il workflow di build è lì dentro. Torna a questa pagina per il passo 2.

```{admonition} Your new repository is empty (no files)?
:class: warning

Non è stato creato dal template. Cancellalo (**Settings** → in fondo alla pagina → **Delete this repository**), poi tocca di nuovo **Crea il mio repository privato**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Hai già il tuo repository: chiudi la scheda di GitHub e vai avanti con questa pagina. Se la tua chiave è già nel repository, continua con il [passo 4](#aaps-builder-setup-step4). Vedi [risoluzione problemi](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Aggiornare la tua copia (repository AAPS Builder esistente)</p>

I passaggi di compilazione si aggiornano da soli: a ogni compilazione il tuo repository usa la versione rilasciata dagli sviluppatori di AAPS in nightscout/aaps-builder, e nel tuo repository non cambia niente. Sostituisci il tuo file del workflow solo quando [Aggiornamenti e modifiche della documentazione](../Maintenance/DocumentationUpdate.md) lo annuncia (per esempio per una nuova variante di compilazione), oppure una volta sola se il tuo repository è stato creato con una versione precedente di questa pagina o dal vecchio template. Il tuo secret `KEYSTORE_SET` resta com'è.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">Apri il workflow più recente</a>

   Su un computer, clicca sull'**icona di copia** ("Copy raw file") in alto a destra del file. Su un telefono, apri invece la <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">versione in solo testo</a>, tieni premuto sul testo → **Select all** → **Copy**.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Apri il mio file workflow</a>

   Apre `.github/workflows/build.yml` in <code class="aapsb-repoUrl"></code>. Tocca il menu **⋯** in alto a destra del file, poi **Edit file… In place** (su un computer, clicca sulla matita).
3. Sostituisci tutto il testo con il workflow copiato (su un telefono: tieni premuto → **Select all** → **Paste**), poi clicca due volte **Commit changes…**. La prima riga del file mostra la sua versione.

</div>

(aaps-builder-setup-step2)=

## Passo 2 – La tua chiave di firma

L'app deve essere firmata con la tua chiave. Usa sempre la stessa chiave, altrimenti per aggiornare devi disinstallare AAPS (e perdere le sue impostazioni). Scegli una delle due schede.

`````{tab-set}

````{tab-item} Ho già un keystore
Per esempio da Android Studio (.jks).

<label class="aapsb-label" for="aapsb-ksFile">File keystore</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Password del keystore</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Alias della chiave</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> La password della chiave è uguale a quella del keystore</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Password della chiave</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Controlla e continua</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} Crea una nuova chiave
Stai creando AAPS per la prima volta? Una nuova chiave viene creata qui, nel tuo browser. Non viene inviato nulla da nessuna parte.

<label class="aapsb-label" for="aapsb-newPass">Scegli una password (almeno 8 caratteri, niente lettere accentate)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Ripeti la password</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Crea chiave</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**Salva un backup della tua chiave!**

Scarica il file. Tieni insieme queste tre cose, in un posto sicuro fuori dal telefono (per esempio nel tuo spazio cloud):

- il file `aaps-keystore.jks`
- la tua password
- l'alias della chiave: **`key0`**

Ti servono tutte e tre se un giorno creerai AAPS in un altro modo, per esempio con Android Studio.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Scarica il backup (aaps-keystore.jks)</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## Passo 3 – Consegna la chiave al tuo repository
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? Prima controlla di aver fatto l'accesso a github.com in questo browser: GitHub mostra 404 per i repository privati quando non hai fatto l'accesso. Altrimenti il tuo nome utente o il nome del repository del passo 1 non corrisponde al tuo repository: controllali su github.com e scrivili nel passo 1.
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. Copia e incolla prima il nome, poi il lungo codice. 4. Tocca "Add secret". Fatto: non dovrai farlo mai più.
(aaps-builder-setup-step4)=
## Passo 4 – Fai la build dell'app

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">Apri la pagina di build</a>

   Si apre: <code class="aapsb-repoUrl"></code>

   Compare "Page not found" (404)? Prima controlla di aver fatto l'accesso a github.com in questo browser: GitHub mostra 404 per i repository privati quando non hai fatto l'accesso. Altrimenti il tuo nome utente o il nome del repository del passo 1 non corrisponde al tuo repository: controllali su github.com e scrivili nel passo 1. Si è aperta invece l'app GitHub? Tocca "RUN WORKFLOW", controlla la versione e la variante, e tocca di nuovo "RUN WORKFLOW". Se l'app mostra ancora "Nothing to see here", trascina l'elenco verso il basso per vedere la tua build.
2. Se richiesto, clicca il pulsante verde per attivare i workflow.
L'elenco dei workflow mostra due voci: usa "Build AAPS". Ignora "AAPS Builder": contiene i passi di build e non ha il pulsante "Run workflow".
3. Clicca "Run workflow", poi il pulsante verde "Run workflow". "latest" crea la versione più recente di AAPS. ***suggerimento:*** *puoi creare un'altra versione scrivendo il nome del suo [tag](https://github.com/nightscout/AndroidAPS/tags) al posto di "latest"*
4. Aspetta circa 15–30 minuti. Un segno di spunta verde significa che è finita.
Vuoi un'e-mail quando la build è finita? GitHub ti scrive solo quando una build fallisce. Per riceverla anche quando riesce: su github.com apri la tua immagine del profilo → Settings → Notifications → System → Actions, e togli la spunta a "Only notify for failed workflows".

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Apri il tuo repository e controlla che abbia una cartella `.github` con il file `workflows/build.yml`. Se il repository è vuoto, non è stato creato dal template: cancellalo (**Settings** → in fondo alla pagina → **Delete this repository**) e rifai il [passo 1](#aaps-builder-setup-step1) con il pulsante.
2. Il file c'è, ma GitHub mostra "This workflow does not exist" (questo workflow non esiste): vedi la [risoluzione dei problemi](#aaps-builder-ts-workflow-not-found).
3. Apri la scheda Actions. Se dice che i workflow sono disattivati, clicca il pulsante verde per attivarli. Poi clicca "Build AAPS" nell'elenco.
```

(aaps-builder-setup-step5)=

## Passo 5 – Installa sul telefono

```{admonition} Before every update: back up your settings!
:class: warning

1. In AAPS: Manutenzione → Esporta impostazioni. (Fallo comunque con regolarità, per esempio dopo una modifica al profilo o una volta al mese.)
2. Copia il file esportato FUORI dal telefono, per esempio su Google Drive o Dropbox. Un backup che esiste solo sul telefono si perde insieme al telefono.
3. Conserva lì anche i file APK e diverse esportazioni precedenti. Così puoi sempre tornare indietro.

[Come esportare le impostazioni](#ExportImportSettings-Settings-Export) · [FAQ di AAPS: come organizzare i backup](#FAQ-organize-backups)
```

1. Apri questa pagina sul telefono, nel browser web (Chrome). Accedi a github.com, se richiesto.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Apri le mie build</a>

   Si è aperta invece l'app GitHub? Non può scaricare le build. Nell'app apri la build più recente e tocca "Artifacts ↗", oppure tocca l'icona di condivisione e scegli Chrome (oppure "Copy link", poi incolla il link nella barra degli indirizzi di Chrome). Continua in Chrome.

   Compare "Page not found" (404)? Prima controlla di aver fatto l'accesso a github.com in questo browser: GitHub mostra 404 per i repository privati quando non hai fatto l'accesso. Altrimenti il tuo nome utente o il nome del repository del passo 1 non corrisponde al tuo repository: controllali su github.com e scrivili nel passo 1.

   Per non far aprire i link di GitHub nell'app: Impostazioni di Android → App → GitHub → Apri per impostazione predefinita → disattiva "Apri link supportati".
3. Tocca la build più recente con il segno di spunta verde ✅.
4. Scorri fino al riepilogo della build e tocca il grande link "📱 Download AAPS …" (oppure scorri ancora più in basso fino a "Artifacts" e tocca aaps-….apk). Scorri con il dito sul testo, non sul diagramma dei passi della build.
5. Quando il download è finito, tocca il file e scegli Installa. Se richiesto, consenti l'installazione di app da questa fonte.
6. aaps-wear-….apk è per uno smartwatch. Saltalo se non ne usi uno.

L'APK non compare sotto "Code" nel tuo repository, ma solo nella pagina della build. Viene conservato per 14 giorni.

Nuova versione di AAPS? Fai il backup delle impostazioni, poi fai la build con il [passo 4](#aaps-builder-setup-step4). Il tuo repository non crea mai nulla da solo.

(aaps-builder-setup-step6)=

## Passo 6 – Facoltativo: salva l'app in Google Drive

Vuoi che l'APK compaia nel tuo Google Drive (conservato per sempre)? Aggiungi un altro secret, GDRIVE_OAUTH2. Questa pagina te lo procura da Google. AAPS potrà così vedere e modificare solo i file che crea nel tuo Google Drive, nient'altro.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Collega Google Drive</a>

   Google si apre in una nuova scheda. Scegli il tuo account Google e consenti ad AAPS di vedere e modificare i propri file. Se Google dice che l'app non è verificata, tocca "Advanced" (avanzate), poi "Go to …" (vai a…).
2. La nuova scheda mostra allora un errore come **"This site can't be reached"** o **"127.0.0.1 refused to connect"**. **È normale.** La risposta di Google è nell'indirizzo di quella scheda.

   Tocca la barra degli indirizzi di quella scheda, poi l'icona di copia accanto all'indirizzo (su un computer: seleziona tutto l'indirizzo e copialo). Inizia con `http://127.0.0.1:47913/`. Torna a questa pagina entro pochi minuti: la risposta vale solo per poco tempo.
3. <label class="aapsb-label" for="aapsb-googleUrl">Incolla qui l'indirizzo copiato</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">Ottieni GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">Apri la pagina dei secret</a>

   Si apre: <code class="aapsb-repoUrl"></code>

   Compare "Page not found" (404)? Prima controlla di aver fatto l'accesso a github.com in questo browser: GitHub mostra 404 per i repository privati quando non hai fatto l'accesso. Altrimenti il tuo nome utente o il nome del repository del passo 1 non corrisponde al tuo repository: controllali su github.com e scrivili nel passo 1.
5. Tocca "Copia nome", poi incollalo nel piccolo campo "Name": `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Copia nome</button>
6. Tocca "Copia secret", poi incolla il codice nel grande riquadro "Secret": <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Copia secret</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Tocca "Add secret".

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

Funziona anche un valore della pagina di preparazione di AAPS dell'altro metodo di build da browser: apri la pagina dei secret, aggiungi il nome `GDRIVE_OAUTH2` e incolla il tuo valore. Vedi [Salvare le build in Google Drive](#aaps-builder-google-drive).
```

Dalla prossima build, gli APK vengono salvati anche in Google Drive, nella cartella AAPS/&lt;version&gt;.

Se non fai build per 6 mesi, o cambi la password di Google, Google blocca l'accesso. La build te lo segnala: ripeti questo passo.

----

Tutto quello che c'è in questa pagina funziona nel tuo browser. La tua chiave e le tue password non vengono mai inviate da nessuna parte, tranne dove le incolli tu. A GitHub viene inviato solo il tuo nome utente GitHub, per controllare che esista. Nel passo 6 la risposta di Google viene inviata solo a Google, per ottenere GDRIVE_OAUTH2. Il workflow di build è mantenuto dagli sviluppatori di AAPS in [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), sulla base di AAPS Builder (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Codice lungo copiato: incollalo nel grande riquadro "Secret", poi tocca "Add secret".</span>
- <span data-aapsb-msg="copiedName">Nome copiato: incollalo nel piccolo campo "Name".</span>
- <span data-aapsb-msg="userOk">✓ Utente GitHub trovato.</span>
- <span data-aapsb-msg="userBad">✗ Nessun utente GitHub con questo nome. Usa il tuo nome utente (lo vedi nel tuo profilo GitHub), non la tua e-mail.</span>
- <span data-aapsb-msg="copiedShort">Copiato ✓</span>
- <span data-aapsb-msg="needUser">Prima scrivi il tuo nome utente GitHub nel passo 1.</span>
- <span data-aapsb-msg="errPipe">Le password e l'alias non possono contenere il carattere |</span>
- <span data-aapsb-msg="errNoFile">Scegli il tuo file keystore.</span>
- <span data-aapsb-msg="errEmpty">Compila password e alias.</span>
- <span data-aapsb-msg="errPass">Password del keystore errata.</span>
- <span data-aapsb-msg="errKeyPass">Password della chiave errata.</span>
- <span data-aapsb-msg="errAlias">Alias non trovato nel keystore. Disponibili: {aliases}</span>
- <span data-aapsb-msg="errFormat">Questo non sembra un file keystore.</span>
- <span data-aapsb-msg="okHave">Keystore OK! Continua con il passo 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Keystore letto. La password verrà controllata durante la build. Continua con il passo 3.</span>
- <span data-aapsb-msg="errShort">La password deve avere almeno 8 caratteri.</span>
- <span data-aapsb-msg="errAscii">Usa solo a–z, A–Z, 0–9 e simboli come ! ? # – niente spazi, niente lettere accentate e non |</span>
- <span data-aapsb-msg="errMatch">Le password non corrispondono.</span>
- <span data-aapsb-msg="working">Creazione della chiave…</span>
- <span data-aapsb-msg="okNew">Chiave creata. Scarica qui sotto il backup, poi continua con il passo 3.</span>
- <span data-aapsb-msg="gNoUrl">Prima incolla l'indirizzo completo della scheda di Google.</span>
- <span data-aapsb-msg="gNoCode">Questo indirizzo non contiene nessuna risposta di Google. Copia l'indirizzo completo della scheda che mostra l'errore, che inizia con http://127.0.0.1:47913/</span>
- <span data-aapsb-msg="gDenied">L'accesso a Google non è stato consentito. Tocca di nuovo "Collega Google Drive" e consenti l'accesso.</span>
- <span data-aapsb-msg="gOldUrl">Questo indirizzo appartiene a un tentativo precedente. Tocca di nuovo "Collega Google Drive" e usa il nuovo indirizzo.</span>
- <span data-aapsb-msg="gWorking">Richiesta a Google in corso…</span>
- <span data-aapsb-msg="gFailed">Google non l'ha accettato ({error}). La risposta vale solo per pochi minuti e una sola volta: tocca di nuovo "Collega Google Drive".</span>
- <span data-aapsb-msg="gNoRefresh">Google non ha inviato un accesso a lungo termine. Tocca di nuovo "Collega Google Drive".</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 è pronto. Aggiungilo qui sotto come secret.</span>
- <span data-aapsb-msg="gCopied">Codice copiato: incollalo nel grande riquadro "Secret", poi tocca "Add secret".</span>

</div>

<style>
  .rst-content .aapsb-label { display: block; font-weight: 700; margin: 14px 0 4px; }
  .rst-content .aapsb-input { display: block; width: 100%; max-width: 480px; padding: 8px 10px; font: inherit; border: 1px solid #ccc; border-radius: 4px; }
  .rst-content .aapsb-check { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
  .rst-content .aapsb-btn, .rst-content a.aapsb-btn:visited {
    display: inline-block; margin: 4px 0; padding: 8px 16px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700; text-decoration: none;
  }
  .rst-content .aapsb-btn:hover { background: #1f6391; color: #fff; }
  .rst-content .aapsb-btn.aapsb-secondary, .rst-content a.aapsb-btn.aapsb-secondary:visited { background: transparent; color: #2980b9; }
  .rst-content .aapsb-btn.aapsb-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsb-btn:disabled { opacity: .45; cursor: not-allowed; }
  .rst-content .aapsb-msg { display: inline-block; margin-left: 6px; }
  .rst-content .aapsb-msg.ok { color: #1a7f37; } .rst-content .aapsb-msg.err { color: #cf222e; } .rst-content .aapsb-msg.warn { color: #9a6700; }
  .rst-content .aapsb-box { background: #e7f2fa; border-radius: 4px; padding: 12px 14px; margin: 12px 0; }
  .rst-content section.aapsb-done > h2::after { content: " ✓"; color: #1a7f37; }
  .rst-content [hidden] { display: none !important; }
</style>

<script src="../_static/aaps-builder/aaps-builder.forge.min.js"></script>
<script>
// AAPS Builder setup page logic. Walks the user through creating a private copy of the
// github.com/nightscout/aaps-builder template (the build workflow is in it) and creating the
// KEYSTORE_SET secret. The repository then builds AAPS from the official source,
// github.com/nightscout/AndroidAPS, with GitHub Actions.
//
// The keystore and passwords never leave this browser. The only requests are asking GitHub's
// public API whether the typed username exists (only the name is sent) and, in the optional
// Google Drive step, sending Google's one-time answer to Google's token endpoint. The page's
// Content-Security-Policy (set in docs/shared.conf.py) allows only the AAPS documentation site
// itself, https://api.github.com and https://oauth2.googleapis.com/token.
//
// Based on AAPS Builder by the AAPS Builder authors (github.com/dio99/aaps-builder), GNU Affero
// General Public License v3.0 (AGPL-3.0). Modified for the AAPS documentation: texts in the page
// so they can be translated, workflow maintained in github.com/nightscout/aaps-builder.
// Vendor library: _static/aaps-builder/aaps-builder.forge.min.js = node-forge 1.3.1
// (BSD-3-Clause or GPL-2.0), https://github.com/digitalbazaar/forge, the unmodified
// dist/forge.min.js of the npm package node-forge@1.3.1.
(() => {
  const TEMPLATE = { owner: 'nightscout', name: 'aaps-builder' };
  const REPO_NAME = 'my-aaps';
  const WORKFLOW_PATH = '.github/workflows/build.yml';       // where the template puts it

  const $ = id => document.getElementById('aapsb-' + id);
  // The texts are in the page (hidden list above), so they are translated with it.
  const M = {};
  document.querySelectorAll('[data-aapsb-msg]').forEach(el => { M[el.dataset.aapsbMsg] = el.textContent.trim(); });
  const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => k in vars ? vars[k] : all);
  const store = {
    get: k => { try { return localStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { localStorage.setItem(k, v); } catch {} }
  };
  const done = step => { const el = document.getElementById('aaps-builder-setup-step' + step); if (el) el.closest('section').classList.add('aapsb-done'); };

  // ---------- step 1: links ----------
  const userInput = $('user');
  userInput.value = store.get('ghUser') || '';
  const user = () => userInput.value.trim().replace(/^@/, '');
  const repoInput = $('repo');
  repoInput.value = store.get('ghRepo') || REPO_NAME;
  const repo = () => repoInput.value.trim() || REPO_NAME;

  const LINKS = [
    ['openWorkflowFile', '/blob/HEAD/' + WORKFLOW_PATH],
    ['openSecrets', '/settings/secrets/actions/new'],
    ['openSecrets2', '/settings/secrets/actions/new'],
    ['openActions', '/actions/workflows/build.yml'],
    ['openRuns', '/actions/workflows/build.yml']
  ];

  function updateLinks() {
    const u = user();
    store.set('ghUser', u);
    store.set('ghRepo', repo());
    // GitHub's own "Use this template" page, with its documented prefill parameters: the copy is
    // private and contains the build workflow. owner=@me is the signed-in user.
    const p = new URLSearchParams({ template_owner: TEMPLATE.owner, template_name: TEMPLATE.name,
                                    owner: '@me', name: repo(), visibility: 'private' });
    $('createRepo').href = 'https://github.com/new?' + p;
    document.querySelectorAll('.aapsb-repoUrl').forEach(el => { el.textContent = `github.com/${u || '…'}/${repo()}`; });
    const base = `https://github.com/${encodeURIComponent(u)}/${encodeURIComponent(repo())}`;
    for (const [id, path] of LINKS) $(id).href = u ? base + path : '#aaps-builder-setup-step1';
  }
  userInput.addEventListener('input', updateLinks);
  // Check that the username exists (GitHub's public API, sends only the name)
  let userTimer;
  async function checkUser() {
    const u = user();
    if (!u) { $('userMsg').textContent = ''; return; }
    try {
      const r = await fetch(`https://api.github.com/users/${encodeURIComponent(u)}`);
      if (u !== user()) return;
      if (r.status === 200) msg('userMsg', t('userOk'), 'ok');
      else if (r.status === 404) msg('userMsg', t('userBad'), 'err');
      else $('userMsg').textContent = '';
    } catch { $('userMsg').textContent = ''; }
  }
  userInput.addEventListener('input', () => { clearTimeout(userTimer); userTimer = setTimeout(checkUser, 600); });
  repoInput.addEventListener('input', updateLinks);
  for (const [id] of LINKS) {
    $(id).addEventListener('click', e => { if (!user()) { e.preventDefault(); userInput.focus(); alert(t('needUser')); } });
  }
  $('createRepo').addEventListener('click', () => done(1));

  // ---------- helpers ----------
  const utf8 = s => new TextEncoder().encode(s);
  function bytesToB64(bytes) {
    let s = '';
    for (let i = 0; i < bytes.length; i += 0x8000) s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
    return btoa(s);
  }
  const binStrToBytes = s => Uint8Array.from(s, c => c.charCodeAt(0));
  const sha1 = async (...parts) => {
    const all = new Uint8Array(parts.reduce((n, p) => n + p.length, 0));
    let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
    return new Uint8Array(await crypto.subtle.digest('SHA-1', all));
  };
  const eq = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
  // JKS uses the password as UTF-16BE bytes
  const utf16be = s => { const b = new Uint8Array(s.length * 2); for (let i = 0; i < s.length; i++) { b[2*i] = s.charCodeAt(i) >> 8; b[2*i+1] = s.charCodeAt(i) & 255; } return b; };

  async function copyText(text) {
    try { await navigator.clipboard.writeText(text); }
    catch {
      const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta);
      ta.select(); document.execCommand('copy'); ta.remove();
    }
  }
  function msg(id, text, cls) { const el = $(id); el.className = 'aapsb-msg ' + cls; el.textContent = text; }

  // Step 3 stays hidden until the key is ready. It is a plain list, not a <div>: Crowdin breaks a list
  // in a <div> that stands directly after a heading.
  const step3List = $('openSecrets').closest('ol');
  if (step3List) step3List.hidden = true;

  let secretValue = null;
  function setSecret(ksBytes, storePass, alias, keyPass) {
    const raw = [bytesToB64(ksBytes), storePass, alias, keyPass].join('|');
    secretValue = bytesToB64(utf8(raw));
    $('secretPreview').textContent = secretValue.slice(0, 16) + '…';
    done(2);
    $('s3wait').hidden = true;
    if (step3List) step3List.hidden = false;
  }

  // ---------- step 2a: existing keystore ----------
  function parseJks(bytes) {
    const v = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
    if (v.getUint32(0) !== 0xFEEDFEED) return null;
    let o = 12; const n = v.getUint32(8); const entries = [];
    const readUtf = () => { const len = v.getUint16(o); o += 2; const s = new TextDecoder().decode(bytes.subarray(o, o + len)); o += len; return s; };
    const skipCert = () => { if (v.getUint32(4) === 2) readUtf(); const len = v.getUint32(o); o += 4 + len; };
    for (let i = 0; i < n; i++) {
      const tag = v.getUint32(o); o += 4;
      const alias = readUtf(); o += 8;
      if (tag === 1) {
        const len = v.getUint32(o); o += 4;
        const key = bytes.subarray(o, o + len); o += len;
        const chain = v.getUint32(o); o += 4;
        for (let c = 0; c < chain; c++) skipCert();
        entries.push({ alias, key });
      } else { skipCert(); }
    }
    return { entries, body: bytes.subarray(0, o), digest: bytes.subarray(o, o + 20) };
  }

  // Sun JKS KeyProtector: verify key password without fully decrypting
  async function jksKeyPassOk(encKeyInfo, pass) {
    // EncryptedPrivateKeyInfo: SEQ { AlgId, OCTET STRING data }
    const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, encKeyInfo)));
    const data = binStrToBytes(asn.value[1].value);
    const salt = data.subarray(0, 20), enc = data.subarray(20, data.length - 20), check = data.subarray(data.length - 20);
    const pw = utf16be(pass);
    const plain = new Uint8Array(enc.length);
    let d = salt;
    for (let off = 0; off < enc.length; off += 20) {
      d = await sha1(pw, d);
      for (let j = 0; j < 20 && off + j < enc.length; j++) plain[off + j] = enc[off + j] ^ d[j];
    }
    return eq(await sha1(pw, plain), check);
  }

  let haveBytes = null, haveKind = null, haveJks = null;
  $('ksFile').addEventListener('change', async () => {
    const f = $('ksFile').files[0]; $('haveMsg').textContent = '';
    if (!f) return;
    haveBytes = new Uint8Array(await f.arrayBuffer());
    haveJks = null; haveKind = null;
    try { haveJks = parseJks(haveBytes); } catch { haveJks = null; }
    if (haveJks) {
      haveKind = 'jks';
      const sel = $('ksAliasSel');
      sel.innerHTML = '';
      haveJks.entries.forEach(e => sel.add(new Option(e.alias, e.alias)));
      if (haveJks.entries.length > 0) {
        sel.hidden = false; $('ksAlias').hidden = true; $('ksAlias').value = haveJks.entries[0].alias;
        sel.onchange = () => { $('ksAlias').value = sel.value; };
      }
    } else if (haveBytes[0] === 0x30) {
      haveKind = 'p12';
      $('ksAliasSel').hidden = true; $('ksAlias').hidden = false;
    } else {
      msg('haveMsg', t('errFormat'), 'err');
    }
  });
  $('samePass').addEventListener('change', () => { $('keyPassWrap').hidden = $('samePass').checked; });

  $('haveGo').addEventListener('click', async () => {
    const pass = $('ksPass').value, alias = $('ksAlias').value.trim();
    const keyPass = $('samePass').checked ? pass : $('keyPass').value;
    if (!haveBytes) return msg('haveMsg', t('errNoFile'), 'err');
    if (!haveKind) return msg('haveMsg', t('errFormat'), 'err');
    if (!pass || !alias || !keyPass) return msg('haveMsg', t('errEmpty'), 'err');
    if ([pass, alias, keyPass].some(s => s.includes('|'))) return msg('haveMsg', t('errPipe'), 'err');

    try {
      if (haveKind === 'jks') {
        const d = await sha1(utf16be(pass), utf8('Mighty Aphrodite'), haveJks.body);
        if (!eq(d, haveJks.digest)) return msg('haveMsg', t('errPass'), 'err');
        const entry = haveJks.entries.find(e => e.alias.toLowerCase() === alias.toLowerCase());
        if (!entry) return msg('haveMsg', t('errAlias', { aliases: haveJks.entries.map(e => e.alias).join(', ') }), 'err');
        if (!(await jksKeyPassOk(entry.key, keyPass))) return msg('haveMsg', t('errKeyPass'), 'err');
        setSecret(haveBytes, pass, entry.alias, keyPass);
        return msg('haveMsg', t('okHave'), 'ok');
      }
      // PKCS12
      let p12;
      try {
        const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, haveBytes)));
        p12 = forge.pkcs12.pkcs12FromAsn1(asn, pass);
      } catch (e) {
        if (/password|MAC/i.test(String(e && e.message))) return msg('haveMsg', t('errPass'), 'err');
        // Could not parse locally; let the build validate it
        setSecret(haveBytes, pass, alias, keyPass);
        return msg('haveMsg', t('okHaveUnchecked'), 'warn');
      }
      const names = [...new Set(p12.safeContents.flatMap(sc => sc.safeBags.flatMap(b => (b.attributes.friendlyName || []))))];
      if (names.length && !names.some(n => n.toLowerCase() === alias.toLowerCase())) {
        return msg('haveMsg', t('errAlias', { aliases: names.join(', ') }), 'err');
      }
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHave'), 'ok');
    } catch (e) {
      console.error(e);
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHaveUnchecked'), 'warn');
    }
  });

  // ---------- step 2b: new keystore ----------
  // Use the browser's cryptographic RNG for everything forge needs (salts, IVs, serial)
  forge.random.getBytesSync = n => String.fromCharCode.apply(null, crypto.getRandomValues(new Uint8Array(n)));
  forge.random.getBytes = (n, cb) => cb ? cb(null, forge.random.getBytesSync(n)) : forge.random.getBytesSync(n);
  let newKsBytes = null;
  $('newGo').addEventListener('click', async () => {
    const p1 = $('newPass').value, p2 = $('newPass2').value;
    if (p1.length < 8) return msg('newMsg', t('errShort'), 'err');
    if (p1 !== p2) return msg('newMsg', t('errMatch'), 'err');
    if (!/^[\x21-\x7e]+$/.test(p1) || p1.includes('|')) return msg('newMsg', t('errAscii'), 'err');
    $('newGo').disabled = true;
    msg('newMsg', t('working'), '');
    try {
      const kp = await crypto.subtle.generateKey(
        { name: 'RSASSA-PKCS1-v1_5', modulusLength: 2048, publicExponent: new Uint8Array([1, 0, 1]), hash: 'SHA-256' },
        true, ['sign', 'verify']);
      const pkcs8 = new Uint8Array(await crypto.subtle.exportKey('pkcs8', kp.privateKey));
      const key = forge.pki.privateKeyFromAsn1(forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, pkcs8))));
      const cert = forge.pki.createCertificate();
      cert.publicKey = forge.pki.setRsaPublicKey(key.n, key.e);
      cert.serialNumber = '01' + forge.util.bytesToHex(forge.random.getBytesSync(8));
      cert.validity.notBefore = new Date();
      cert.validity.notAfter = new Date(); cert.validity.notAfter.setFullYear(cert.validity.notBefore.getFullYear() + 50);
      const subject = [{ name: 'commonName', value: 'AAPS' }];
      cert.setSubject(subject); cert.setIssuer(subject);
      cert.sign(key, forge.md.sha256.create());
      const asn = forge.pkcs12.toPkcs12Asn1(key, [cert], p1, { algorithm: '3des', friendlyName: 'key0', generateLocalKeyId: true });
      newKsBytes = binStrToBytes(forge.asn1.toDer(asn).getBytes());
      setSecret(newKsBytes, p1, 'key0', p1);
      $('backupBox').hidden = false;
      msg('newMsg', t('okNew'), 'ok');
    } catch (e) {
      console.error(e);
      msg('newMsg', String(e), 'err');
      $('newGo').disabled = false;
    }
  });
  $('downloadKs').addEventListener('click', () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([newKsBytes], { type: 'application/octet-stream' }));
    a.download = 'aaps-keystore.jks';
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });

  // ---------- step 6: Google Drive access (GDRIVE_OAUTH2) ----------
  // The same Google OAuth client, scope and PKCE flow as the AAPS preparation page
  // (github.com/nightscout/aaps-ci-preparation), so the build workflow reads the value the same
  // way: base64(client_id|refresh_token). Google sends the browser to a loopback address where
  // nothing listens: the tab shows an error, but its address holds the answer. The user copies that
  // address here, and this page sends the code to Google's token endpoint, and nowhere else.
  // The PKCE verifier stays in this tab, so the code is useless to anything else that sees it.
  const GOOGLE_CLIENT_ID = '705061051276-5ssikkg2ag39l7hj9t63saq549n3s2n5.apps.googleusercontent.com';
  const GOOGLE_REDIRECT = 'http://127.0.0.1:47913/aaps-builder';
  const session = {
    get: k => { try { return sessionStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { sessionStorage.setItem(k, v); } catch {} }
  };
  const randomHex = n => [...crypto.getRandomValues(new Uint8Array(n))].map(b => b.toString(16).padStart(2, '0')).join('');
  const b64url = bytes => bytesToB64(bytes).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

  // The link is ready before the tap, so the browser opens it as a normal link and does not
  // block it as a pop-up.
  async function setGoogleLink(verifier, state) {
    const challenge = b64url(new Uint8Array(await crypto.subtle.digest('SHA-256', utf8(verifier))));
    const p = new URLSearchParams({
      client_id: GOOGLE_CLIENT_ID, redirect_uri: GOOGLE_REDIRECT, response_type: 'code',
      scope: 'https://www.googleapis.com/auth/drive.file', access_type: 'offline',
      // consent: Google sends a refresh token only when the user is asked, also after an earlier grant
      prompt: 'consent', code_challenge_method: 'S256', code_challenge: challenge, state
    });
    $('googleAuth').href = 'https://accounts.google.com/o/oauth2/v2/auth?' + p;
  }
  // A new attempt: new verifier and state
  function newGoogleAttempt() {
    const verifier = randomHex(32), state = randomHex(16);
    session.set('gVerifier', verifier);
    session.set('gState', state);
    return setGoogleLink(verifier, state);
  }
  // Keep the attempt of this tab if the page is reloaded while the user is in the Google tab
  if (session.get('gVerifier') && session.get('gState')) setGoogleLink(session.get('gVerifier'), session.get('gState'));
  else newGoogleAttempt();

  let gdriveValue = null;
  $('googleGo').addEventListener('click', async () => {
    const text = $('googleUrl').value.trim();
    if (!text) return msg('googleMsg', t('gNoUrl'), 'err');
    let params;
    try { params = new URL(text).searchParams; } catch { return msg('googleMsg', t('gNoCode'), 'err'); }
    if (params.get('error')) return msg('googleMsg', t('gDenied'), 'err');
    const code = params.get('code');
    if (!code) return msg('googleMsg', t('gNoCode'), 'err');
    if (params.get('state') !== session.get('gState')) return msg('googleMsg', t('gOldUrl'), 'err');
    $('googleGo').disabled = true;
    msg('googleMsg', t('gWorking'), '');
    try {
      const r = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams({
          client_id: GOOGLE_CLIENT_ID, code, code_verifier: session.get('gVerifier'),
          grant_type: 'authorization_code', redirect_uri: GOOGLE_REDIRECT
        })
      });
      const data = await r.json().catch(() => ({}));
      if (!r.ok) {
        msg('googleMsg', t('gFailed', { error: data.error || r.status }), 'err');
        await newGoogleAttempt();
        return;
      }
      if (!data.refresh_token) { msg('googleMsg', t('gNoRefresh'), 'err'); await newGoogleAttempt(); return; }
      gdriveValue = bytesToB64(utf8(GOOGLE_CLIENT_ID + '|' + data.refresh_token));
      $('gdrivePreview').textContent = gdriveValue.slice(0, 16) + '…';
      $('gdriveReady').hidden = false;
      $('googleUrl').value = '';
      msg('googleMsg', t('gOk'), 'ok');
      done(6);
      await newGoogleAttempt();      // the code is used up; a new tap starts a new attempt
    } catch (e) {
      console.error(e);
      msg('googleMsg', t('gFailed', { error: String(e) }), 'err');
    } finally {
      $('googleGo').disabled = false;
    }
  });

  // ---------- step 3 / 6: copy secret names and values ----------
  document.querySelectorAll('[data-aapsb-copy]').forEach(b => b.addEventListener('click', async () => {
    const kind = b.dataset.aapsbCopy;
    const values = { name: 'KEYSTORE_SET', gdrive: 'GDRIVE_OAUTH2', secret: secretValue, gdriveValue };
    await copyText(values[kind]);
    if (kind === 'secret') msg('copyMsg', t('copied'), 'ok');
    if (kind === 'name') msg('copyMsg', t('copiedName'), 'ok');
    if (kind === 'gdriveValue') msg('gdriveCopyMsg', t('gCopied'), 'ok');
    const label = b.textContent;
    b.textContent = t('copiedShort');
    setTimeout(() => { b.textContent = label; }, 2000);
  }));

  updateLinks();
  checkUser();
})();
</script>
