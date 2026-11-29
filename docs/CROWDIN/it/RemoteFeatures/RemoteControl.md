# Controllo remoto di AAPS

```{contents} In this page
:backlinks: entry
:depth: 2
```

Ci sono quattro strumenti molto efficaci per gestire **AAPS** a distanza:

1) [Comandi SMS](#RemoteControl_SMS-Commands) (il telefono che segue può essere Android o iOS), 2) [AAPSClient](#RemoteControl_aapsclient) (il dispositivo che segue è un telefono o tablet Android, oppure un computer Windows, Mac o Linux; su un iPhone [l'app la crei tu](#aapsclient-iphone)) 3) [Nightscout](#RemoteControl_nightscout) (Android, iOS o un altro computer/dispositivo), soprattutto per seguire: vedi la nota sul [controllo dal client](#client-master-control) in quella sezione.  
4) [Smartwatch](#RemoteControl_smartwatches) (Android)

I primi tre sono adatti soprattutto a caregiver e genitori, ma gli smartwatch sono molto utili sia a caregiver e genitori **sia** agli adulti con diabete.

![immagine](../images/remote_control_and_following/AAPS_overview_remote_control_01.png)

(RemoteControl_SMS-Commands)=

## 1) Comandi SMS

Vedi la pagina dedicata ai [Comandi SMS](../RemoteFeatures/SMSCommands.md).

(RemoteControl_aapsclient)=
## 2) AAPSClient

**AAPSClient** è molto simile a **AAPS**: offre al caregiver le stesse schermate e gli stessi pulsanti per inviare comandi a **AAPS** a distanza:

![Schermata principale di AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

(remotecontrol-aapsclient-versions)=
### Informazioni su AAPSClient, AAPSClient2 e AAPSClient3

Ci sono 3 versioni dell'app client: **AAPSClient**, **AAPSClient2** e **AAPSClient3**. Funzionano allo stesso modo. L'unica differenza è che si possono installare insieme sullo stesso telefono che segue.

Un caregiver che segue una sola persona ha bisogno solo di **AAPSClient**. Per seguire e controllare a distanza una seconda persona (con il suo sito **Nightscout** e il suo telefono **AAPS**) installa anche **AAPSClient2**, e **AAPSClient3** per una terza persona. Ogni app si configura e si [accoppia](#aapsclient-pairing-with-the-master) da sola, con il sito **Nightscout** e il telefono **AAPS** della persona che segue.

Per distinguere le app, alcuni elementi hanno un colore diverso: giallo per **AAPSClient**, blu per **AAPSClient2** e verde per **AAPSClient3**. Questi elementi sono l'icona dell'app, lo sfondo del widget e la sezione di stato di **AAPS** nella schermata principale dell'app. <br/> Nota: la trasparenza dello sfondo del widget si imposta nella configurazione del widget. Con una trasparenza alta il colore si vede male.

![I colori del widget e della sezione di stato di AAPSClient, AAPSClient2 e AAPSClient3](../images/remote_control_and_following/AAPSClient_and_AAPSClient2.png)

### Download e installazione

**AAPSClient** si può installare su un solo telefono oppure su più telefoni che seguono (per esempio il telefono che segue del genitore 1 e quello del genitore 2), così entrambi i caregiver possono accedere e controllare a distanza il telefono **AAPS** del paziente.

Per scaricare **AAPSClient**, vai al [repository GitHub](https://github.com/nightscout/AndroidAPS/releases/) e clicca sul file (asset) **“app-AAPSClient-release_x.x.x.x”** (potrebbe essere una versione più recente di quella nello screenshot qui sotto):

![immagine](../images/remote_control_and_following/AAPSClient_download_02.png)

Poi vai su _download_ sul tuo computer. Su Windows, i _download_ compaiono nella barra a destra:

![immagine](../images/remote_control_and_following/AAPSClient_download_folder_03.png)

Quando il download è finito, clicca su _mostra nella cartella_ per trovare il file.

L'apk di **AAPSClient** può essere ora:

Trasferiscilo con un cavo USB sul telefono che segue; oppure trascinalo in una cartella di Google Drive e poi aggiungilo al telefono che segue cliccando sul file "app-AAPSClient-release".

Se ti serve **AAPS** per te stesso e **AAPSClient** per seguire un'altra persona, devi fare tu la build di **AAPSClient** invece di scaricarlo dal repository GitHub come descritto sopra. Il motivo è che non puoi installare sullo stesso telefono sia **AAPS** sia **AAPSClient** se sono firmati con chiavi diverse. <br/> Per fare tu la build di **AAPSClient**, segui la stessa procedura della [build normale di AAPS](../SettingUpAaps/BuildingAaps.md). Nella pagina **Generate signed App Bundle or APK** scegli **aapsclientRelease** invece di **fullRelease**.

La stessa regola vale quando installi più app client (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) su un solo telefono che segue: devono essere tutte firmate con la **stessa chiave**. Altrimenti Android rifiuta di installare la seconda (errore `INSTALL_FAILED_DUPLICATE_PERMISSION`).

### Sincronizzazione: configurare AAPSClient e AAPS

Dopo aver installato l'apk di __AAPSClient__ sul telefono che segue, controlla che **NSClientV3** sia configurato allo stesso modo su entrambi i telefoni per Nightscout 15 (vedi le [note di aggiornamento](../Maintenance/UpdateToNewVersion.md)). L'esempio qui sotto mostra la configurazione della sincronizzazione con NSClientV3 e Nightscout 15; in __AAPS__ sono disponibili anche altre sorgenti di dati (ad es. xDrip).

In **Configurazione** > **Comunicazione**, l'utente sincronizza i suoi dati con Nightscout tramite __NSClientV3__ (con l'API v3), configurato allo stesso modo sia su __AAPS__ sia sul telefono che segue.

![Configurazione > Comunicazione con NSClientV3 selezionato](../images/v4/Configuration/configuration_communication.png)

Devi assicurarti che __entrambi__ i telefoni, AAPS e AAPSClient, siano sincronizzati tra loro, configurando NSClientV3 su ciascuno. Sul telefono che segue puoi farlo anche scansionando un codice QR mostrato da **AAPS**, vedi [Accoppiare AAPSClient con AAPS](#remotecontrol-pairing) qui sotto:

- Inserisci l'**URL di Nightscout** nelle **Impostazioni** di NSClientV3

- Inserisci il tuo **token di accesso Nightscout** nelle stesse impostazioni. Segui le note [qui](https://nightscout.github.io/nightscout/security/#create-a-token). Sul telefono **AAPS** usa un **token admin**: con quello **AAPS** crea un token proprio per ogni telefono che segue.

- Attiva **Usa websockets** su **entrambi** i telefoni. I websocket sono **obbligatori** per il controllo remoto da **AAPSClient**, su entrambi i telefoni. Senza i websocket, **AAPSClient** può seguire **AAPS** ma non può controllarlo. Su entrambi i telefoni rendono anche più veloce la sincronizzazione, con un consumo di batteria un po' più alto.

  Il tuo host di Nightscout deve supportare i websocket. Se la connessione websocket cade spesso, il controllo remoto non funziona. Vedi [Risoluzione problemi di NSClient](../GettingHelp/TroubleshootingNsClient.md).

![Impostazioni > NSClientV3 con URL di Nightscout, token di accesso Nightscout e Usa websockets](../images/preferences/settings_nsclient.png)


Devi controllare che sia __AAPSClient__ sia __AAPS__ mostrino ‘connesso’ nella schermata **NSClientV3** di ciascun telefono. A questo punto **AAPSClient** segue **AAPS** (glicemia, trattamenti, profilo), ma non può ancora controllarlo: accoppia i due telefoni come descritto qui sotto.

(remotecontrol-pairing)=
### Accoppiare AAPSClient con AAPS (controllo remoto)

Da **AAPS** versione 4, **AAPSClient** controlla **AAPS** con una connessione sicura e **accoppiata**. La sincronizzazione da sola non basta: finché i telefoni non sono accoppiati, **AAPSClient** mostra solo **Gestisci** con un **Profilo** in sola visualizzazione e **Accoppia con master**.

1. Sul telefono **AAPS** apri **Gestisci → Client autorizzati** e attiva **Consenti controllo client** (di default è disattivato, e nella Modalità semplice è sempre attivo).
2. Tocca **+**, inserisci un nome per il telefono che segue, scegli come viene configurato e scegli il suo **ruolo**:
   - **Codice QR: Nightscout e associazione**: **AAPS** mostra un codice QR che configura Nightscout sul telefono che segue e lo accoppia, con una sola scansione. Serve un token admin nelle impostazioni di NSClientV3 del telefono **AAPS**.
   - **PIN**: per un telefono che segue senza fotocamera, già collegato a Nightscout. Annota il **PIN** monouso (valido per circa due minuti).
3. Sul telefono **AAPSClient** scansiona il codice (nella Configurazione guidata, oppure da **Gestisci → Accoppia con master → Scansiona il codice QR**), oppure apri **Gestisci → Accoppia con master** e inserisci il PIN. Conferma.

Il telefono che segue compare allora come **Attivo** nell'elenco **Client autorizzati**, e **AAPSClient** mostra **Trattamenti**, **Scene** e **Gestisci**. Il telefono che segue riceve un token Nightscout proprio, con solo i diritti che gli servono. La procedura completa, con screenshot e risoluzione dei problemi, è in [Controllo Master ↔ Client](#client_master_master_setup).

Controlla che la configurazione funzioni: inserisci dei carboidrati su **AAPSClient**, conferma la quantità mostrata e verifica che la voce compaia in **Trattamenti** su entrambi i telefoni.

(remotecontrol-nightscout-access-token)=

### Risoluzione dei problemi di configurazione del 'token di accesso Nightscout'

La configurazione precisa del 'token di accesso Nightscout' può essere diversa a seconda che il tuo provider Nightscout sia un sito a pagamento o no.

Se hai difficoltà a far accettare ad **AAPS** il 'token di accesso Nightscout' e usi un sito Nightscout a pagamento, ti conviene prima contattare il tuo provider Nightscout per risolvere il problema. Altrimenti rivolgiti al gruppo **AAPS**, ma prima controlla bene di aver seguito correttamente le note [qui](https://nightscout.github.io/nightscout/security/#create-a-token).

### Cosa offre AAPSClient

Una volta accoppiato, **AAPSClient** offre al caregiver quasi le stesse schermate di **AAPS**:

- **Trattamenti**: bolo di insulina, carboidrati e Calcolatore.
- **Scene**: avvia e ferma le [scene](../DailyLifeWithAaps/Scenes.md).
- **Gestisci**: profili, impostazioni insulina, Target Temporanei, Assistente Rapido, automazione, cibo, rotazione dei siti, accoppiamento e basale temporanea in corso.
- **Menu principale**: storico dei trattamenti, browser dello storico, statistiche, manutenzione, configurazione.

Su **AAPSClient** non ci sono micro né obiettivi. Vedi [L'app AAPSClient](AapsClient.md) per una descrizione dettagliata.

**AAPSClient** permette al caregiver di fare a distanza, con la rete mobile o internet, la maggior parte delle modifiche consentite direttamente in **AAPS**, **compresi i boli di insulina**. Ogni comando viene firmato e inviato tramite Nightscout al telefono **AAPS**, che lo controlla con i propri dati, lo limita, ti mostra la propria conferma e solo allora lo esegue. **AAPSClient** _può_ essere molto più veloce dei [Comandi SMS](../RemoteFeatures/SMSCommands.md), soprattutto per i comandi che richiederebbero l'autenticazione.

I trattamenti inseriti in Nightscout in altri modi (per esempio dal sito di Nightscout) non vengono applicati quando il controllo client è attivo: **AAPS** è allora in [modalità protetta](#client-master-control-hardened-mode) e accetta modifiche solo dai client accoppiati. Con il controllo client disattivato, vengono applicati solo se sono attive le opzioni **Ricevi** corrispondenti nella [sezione Sincronizzazione delle preferenze di NSClient](#Preferences-nsclient-synchronization).

Il controllo remoto con **AAPSClient** è consigliato solo se la sincronizzazione funziona bene (_cioè_ non vedi modifiche indesiderate ai dati, come la modifica da sola di TT, TBR ecc.).

### AAPSClient con le opzioni per lo smartwatch

Uno smartwatch può essere uno strumento molto utile per gestire **AAPS** con i bambini. Sono possibili diverse configurazioni. Se **AAPSClient** è installato sul telefono del caregiver, l'[app **AAPSClient WearOS**](https://github.com/nightscout/AndroidAPS/releases/) si può scaricare e installare su uno smartwatch compatibile collegato al telefono del genitore. Mostrerà la glicemia attuale e lo stato del loop. Quando **AAPSClient** è accoppiato con **AAPS**, le azioni dell'orologio (compresi boli, carboidrati, Target Temporanei e cambi di profilo) passano da **AAPSClient** ad **AAPS**, che le conferma e le esegue: vedi [Wear OS su un client](#clientmastercontrol-wear-os-on-a-client). Puoi leggere di più sugli smartwatch [qui](#remotecontrol-smartwatches).

(RemoteControl_nightscout)=
## 3) Nightscout

Oltre a Nightscout come server nel "Cloud", c'è anche un'app **Nightscout** dedicata, che si scarica direttamente dall'App Store sul tuo iPhone. Se il telefono che segue è Android, non c'è un'app Nightscout dedicata ed è meglio usare [**AAPSClient**](#RemoteControl_aapsclient). Se vuoi solo seguire, senza inviare trattamenti, puoi scaricare e installare l'app [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) dal Play Store.

Dopo aver installato l'app **Nightscout** sul tuo iPhone, aprila e segui le istruzioni di configurazione, inserendo l'indirizzo del tuo Nightscout (vedi sotto, a sinistra). La forma dell'indirizzo può variare in base a dove è ospitato il tuo Nightscout. (_ad es._ http://youraddresshere.herokuapp.com). Poi inserisci il tuo API secret di Nightscout (vedi sotto, a destra). Se l'app non ti chiede la password API, inseriscila toccando il lucchetto in alto nell'app:

![immagine](../images/remote_control_and_following/remote-control-24.png)

Altre informazioni sulla configurazione sono disponibili direttamente su [Nightscout](https://nightscout.github.io/nightscout/discover/)

Al primo accesso vedrai una schermata molto semplice. Personalizza le opzioni di visualizzazione toccando il “hamburger” (menu) in alto a destra e scorrendo verso il basso:

![immagine](../images/remote_control_and_following/remote-control-25.png)

Scorri fino a “Settings” (Impostazioni). Puoi cambiare la “scale” (scala) in “linear” (lineare), perché di default la glicemia è mostrata in scala logaritmica, e sotto “render basal” scegliere “default” per vedere la basale del micro.

![immagine](../images/remote_control_and_following/remote-control-25b.png)

Seleziona le opzioni che vuoi. Disattiva gli allarmi se usi un'altra app per gli allarmi.

![immagine](../images/remote_control_and_following/remote-control-26.png)

Continua a scorrere fino a “show plugins” (mostra plugin).

Devi assicurarti che “careportal” sia selezionato, e puoi scegliere anche altri valori (i più utili sono: IOB, care portal, pump, cannula age, insulin age, basal profile e OpenAPS).

Importante: ora devi toccare “save” (salva) in fondo, perché le modifiche abbiano effetto.

![immagine](../images/remote_control_and_following/remote-control-27.png)

Dopo aver premuto “save”, l'app torna alla schermata principale di Nightscout, che sarà più o meno così:

1. Valore attuale della glicemia
2. Informazioni sullo stato del sistema AAPS: tocca le singole schede sullo schermo per vedere più dettagli. Aggiungi o togli queste opzioni di visualizzazione dal menu hamburger.
3. Andamento recente della glicemia con i trattamenti (carboidrati, boli)
4. Andamento della glicemia su un periodo più lungo
5. Menu "hamburger" per le opzioni di visualizzazione, i report, la modifica dei profili e gli strumenti di amministrazione di Nightscout
6. Menu "**+**" per inserire i trattamenti (vedi [sotto](#RemoteControl_nightscout-treatments) per sapere quando **AAPS** li applica).
7. Scegli un altro periodo da mostrare
8. Profilo dell'insulina basale
9. Linea verde = glicemia passata Linee blu = glicemia prevista

![immagine](../images/remote_control_and_following/remote-control-28.png)

Vediamo meglio il menu in alto a sinistra dell'app Nightscout:

1. Modifica retrospettiva del Careportal
2. Attiva/disattiva gli allarmi
3. Hamburger: per impostare le preferenze
4. Careportal: registra un trattamento (vedi [sotto](#RemoteControl_nightscout-treatments) per sapere quando **AAPS** li applica)

![Barra superiore di Nightscout](../images/remote_control_and_following/remote-control-29.png)

Nelle schede grigie di questa schermata ci sono moltissime informazioni sullo stato del sistema **AAPS** (e se tocchi una scheda ne compaiono ancora di più):

1. Andamento della glicemia negli ultimi 5 minuti
2. Anteprima del Calcolatore
3. Tocca Basal per vedere il tuo profilo attuale e le informazioni sulla basale
4. Tempo trascorso dall'ultima lettura del CGM in AAPS
5. **Micro**: insulina, batteria % e quando AAPS si è collegato l'ultima volta
6. Ultimo aggiornamento di AAPS: se è passato più di 5 minuti, può indicare un problema di connessione tra il telefono AAPS e il micro/CGM
7. Tocca IOB per vedere la divisione tra insulina basale e insulina del bolo
8. Età dell'insulina nel serbatoio
9. Età della cannula
10. Stato della batteria del telefono AAPS
11. Dimensione del tuo database. Se si riempie troppo (solo per Nightscout fai-da-te: i servizi a pagamento possono ignorarlo) potresti avere problemi di connessione. Puoi eliminare dei dati per ridurre il numero, dal menu Admin tools (tramite hamburger).

![immagine](../images/remote_control_and_following/remote-control-30.png)

![immagine](../images/remote_control_and_following/remote-control-31.png)

Tocca "refresh" in fondo alla pagina per chiudere il popup.

(RemoteControl_nightscout-treatments)=
### Inviare trattamenti ad AAPS con l'app Nightscout

In **AAPS** 4 il modo supportato per controllare **AAPS** a distanza è un **AAPSClient accoppiato**, vedi [Controllo Master ↔ Client](#client-master-control): ogni client ha un [ruolo](#client-master-control-roles) che limita cosa può fare, e ogni comando viene firmato dal client, poi controllato e confermato dal telefono **AAPS**. Quando il controllo client è attivo, il telefono **AAPS** è in [modalità protetta](#client-master-control-hardened-mode): i trattamenti, i Target Temporanei e i cambi di profilo inseriti sul sito di Nightscout o nell'app Nightscout **non** vengono applicati. L'app Nightscout è allora uno strumento solo per seguire.

```{admonition} Only when client control is off
:class: warning
Se **Consenti controllo client** è disattivato in **Gestisci → Client autorizzati** (e la Modalità semplice è disattivata), **AAPS** applica le voci del Careportal da Nightscout solo per i tipi di dati che hai attivato sotto **Ricevi** nella [sezione Sincronizzazione delle impostazioni di NSClientV3](#Preferences-nsclient-synchronization): carboidrati, Target Temporanei, cambi di profilo e le altre voci del Careportal. In questo modo l'insulina non viene mai erogata: un "Bolo di correzione" inserito in Nightscout viene solo *annunciato*, e **AAPS** lo conta come insulina attiva (IOB) senza erogarlo. Questa configurazione non è consigliata per il controllo remoto; usa invece un **AAPSClient** accoppiato.
```

Altre informazioni sulle opzioni di **Nightscout** [qui](https://nightscout.github.io/)

### Consigli per usare al meglio l'app Nightscout

1). Se ti "blocchi" in una pagina e vuoi tornare alla schermata principale, tocca "refresh" (in basso al centro): tornerai alla home di **Nightscout** con il grafico della glicemia.

Per vedere il profilo in uso sul telefono, tocca le varie icone sopra il grafico. Per altre informazioni (rapporto CHO attuale, sensibilità, fuso orario ecc.) tocca “basal”; “OpenAPS” dà informazioni sul profilo, sul target attuale ecc. Puoi monitorare anche la batteria del telefono (%) e quella del micro (%). BWP indica cosa pensa l'algoritmo che succederà in futuro, in base a IOB e COB.

#### Altre icone del menu: cosa significa la matita (modifica)?

Con la matita di modifica puoi (tecnicamente) spostare o eliminare i boli o le correzioni delle ultime 48 ore.

Altre informazioni [qui](https://nightscout.github.io/nightscout/discover/#edit-mode-edit)

Potrebbe servire per eliminare carboidrati annunciati (ma senza bolo), ma in pratica oggi non funziona bene con **AAPS**, e consigliamo di fare queste modifiche direttamente nell'app **AAPS**.

(RemoteControl_smartwatches)= (remotecontrol-smartwatches)=

## 4) Smartwatch

### Opzione 1) Controllare AAPS da un orologio Wear OS

![Wear Remote 1](../images/remote_control_and_following/Wear_Remote1.png)

Dopo aver [configurato **AAPS** sul tuo orologio](../WearOS/BuildingAapsWearOS.md), trovi tutti i dettagli sui quadranti dello smartwatch e le loro funzioni in [AAPS su smartwatch Wear OS](../WearOS/WearOsSmartwatch.md).

In breve, dallo smartwatch si possono avviare queste funzioni:

* impostare un Target Temporaneo

* usare il calcolatore del bolo (le variabili di calcolo si possono definire nelle impostazioni sul telefono)

* erogare CHO estesi

* erogare un bolo (insulina + carboidrati)

* impostazioni dell'orologio

* stato

* controllare lo stato del micro

* controllare lo stato del loop

* controllare e cambiare il profilo, CPP (Circadian Percentage Profile = spostamento orario + percentuale)

* mostrare il TDD (Dose giornaliera totale = bolo + basale al giorno)

* Bolo a distanza quando il caregiver e il bambino con T1D sono in luoghi diversi (è possibile con l'orologio **AAPS** e il telefono **AAPS**, se entrambi i dispositivi sono collegati alla rete)

#### Comunicazione dai caregiver all'orologio con altre app (come WhatsApp)

Si possono aggiungere all'orologio altre app, come WhatsApp, per scambiare messaggi (per esempio) tra caregiver e bambini. È importante avere UN SOLO account Google associato al telefono, altrimenti l'orologio non riceverà questi dati. Per avere un account Samsung devi avere almeno 13 anni, e l'account deve usare lo stesso indirizzo email del telefono Android.

Un video che spiega come configurare WhatsApp per i messaggi sull'orologio Galaxy 4 (WhatsApp non è utilizzabile in modo completo) si trova [qui](https://gorilla-fitnesswatches.com/how-to-get-whatsapp-on-galaxy-watch-4/)

Con alcune regolazioni nell'app **Galaxy wearable** sul telefono **AAPS** e sull'orologio, i messaggi WhatsApp si annunciano con una leggera vibrazione e vengono mostrati sopra il quadrante in uso.

### Opzione 2) **AAPS** sull'orologio, per controllare a distanza **AAPS** su un telefono

Come per un telefono che segue con **AAPSClient** o per i comandi SMS (vedi le sezioni sopra), uno smartwatch si può usare per controllare **AAPS** a distanza e avere tutti i dati del profilo. Una differenza importante rispetto al telefono che segue è che il collegamento tra smartwatch e telefono **AAPS** è via Bluetooth e non richiede né Nightscout né un codice di autenticazione. Inoltre, se lo smartwatch e il telefono **AAPS**, collegati via Bluetooth, sono anche su una rete Wi-Fi/dati mobili, l'orologio interagirà con il telefono **AAPS** anche da più lontano. Questo comprende l'erogazione di un bolo a distanza, quando il caregiver con l'orologio **AAPS** e il bambino con T1D (con il telefono **AAPS**) sono in luoghi diversi, cosa che può servire quando il bambino con T1D è a scuola.

Uno smartwatch per il controllo remoto è quindi spesso utile in ogni situazione in cui:

a)  **AAPSClient** o i comandi **SMS** non possono funzionare; oppure

b)  L'utente vuole evitare di digitare un codice di autenticazione (come richiesto per i comandi SMS).

Uno smartwatch deve avere **Wear OS 3 o successivo** per poter controllare **AAPS**. Controlla le specifiche tecniche dell'orologio e vedi la [pagina Smartwatch e AAPS](../Getting-Started/Watches.md). Se non sei sicuro, cerca o chiedi nei gruppi Facebook/Discord di **AAPS**.

Qui sotto trovi guide specifiche per configurare **AAPS** sul popolare Samsung Galaxy Watch 4 (40 mm). Anche l'orologio [Garmin](https://apps.garmin.com/en-US/apps/a2eebcac-d18a-4227-a143-cd333cf89b55?fbclid=IwAR0k3w3oes-OHgFdPO-cGCuTSIpqFJejHG-klBTm_rmyEJo6gdArw8Nl4Zc#0) è una scelta molto diffusa. Se hai esperienza con un altro smartwatch che pensi possa essere utile ad altri, aggiungila a queste pagine ([modificare la documentazione](../SupportingAaps/HowToEditTheDocs.md)) per condividere quello che hai scoperto con la comunità **AAPS**.

### Opzione 3) AAPSClient su un orologio, per controllare a distanza **AAPS** su un telefono

![Wear Remote 2](../images/remote_control_and_following/Wear_Remote2.png)

Il software per l'orologio, l'apk Wear di **AAPSClient**, si può scaricare direttamente da [GitHub](https://github.com/nightscout/AndroidAPS/releases/).

Per scaricare il software, clicca sull'app per l'orologio che corrisponde all'app client sul telefono: **wear-aapsclient-release_**_versione_ va con **AAPSClient**, **wear-aapsclient2-release_**_versione_ va con **AAPSClient2** (vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions)):

![immagine](../images/remote_control_and_following/github_release_wear_aapsclient_apk.png)


Poi scegli "salva come" e salva il file in una posizione comoda sul tuo computer:


![immagine](../images/remote_control_and_following/save_as_wear_aapsclient_apk.png)






L'apk wear di **AAPSClient** si può trasferire sul tuo telefono e installare sull'orologio (sideload) nello stesso modo dell'app Wear di **AAPS**, come descritto in [Trasferire l'app Wear sul tuo telefono AAPS](#remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)  









