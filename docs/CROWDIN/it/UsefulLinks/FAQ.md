# Domande frequenti (FAQ)

Come aggiungere domande alle FAQ: segui queste [istruzioni](../SupportingAaps/HowToEditTheDocs.md)

## Generale

### Posso semplicemente scaricare il file di installazione di AAPS?

No. Non esiste un file apk di AAPS da scaricare. Devi [crearla](../SettingUpAaps/BuildingAaps.md) da solo. E per questo c'è un motivo:

AAPS serve a controllare il tuo micro ed erogare insulina. Secondo le norme attuali in Europa, tutti i sistemi di classe IIa o IIb sono dispositivi medici e richiedono un'approvazione normativa (marcatura CE), che prevede vari studi e autorizzazioni. Distribuire un dispositivo non regolamentato è illegale. Esistono norme analoghe in altre parti del mondo.

Questa norma non riguarda solo la vendita (cioè ottenere denaro in cambio di qualcosa), ma qualsiasi distribuzione, anche gratuita. Costruire un dispositivo medico per te stesso è l'unico modo per usare l'app nel rispetto di queste norme.

Ecco perché i file apk non sono disponibili.

(FAQ-how-to-begin)=

### Come iniziare?

Inizia da [Prepararsi a iniziare con AAPS](../Getting-Started/PreparingForAaps.md): ti guida in tutto quello che segue, con più dettagli.

Prima di tutto devi **procurarti i componenti hardware compatibili con il loop**:

* un [micro compatibile](../Getting-Started/CompatiblePumps.md), 
* uno [smartphone Android](../Getting-Started/Phones.md) (Apple iOS non è supportato da AAPS: per iOS puoi guardare [iOS Loop](https://loopkit.github.io/loopdocs/)) e
* un [sistema di monitoraggio continuo del glucosio](../Getting-Started/CompatiblesCgms.md). 

In secondo luogo devi **configurare i componenti software**: [AAPS](../SettingUpAaps/BuildingAaps.md), la [sorgente CGM/FGM](../Getting-Started/CompatiblesCgms.md) e un [server di report](../SettingUpAaps/SettingUpTheReportingServer.md).

In terzo luogo devi imparare e **capire l'OpenAPS reference design per verificare i tuoi fattori di trattamento**. Il principio fondamentale del loop chiuso è che la tua [velocità basale e il rapporto insulina/carboidrati](../SettingUpAaps/YourAapsProfile.md) siano accurati. Tutti i consigli partono dal presupposto che il tuo fabbisogno basale sia corretto e che eventuali picchi o cali dipendano da altri fattori, che richiedono quindi aggiustamenti una tantum (esercizio fisico, stress ecc.). Gli aggiustamenti che il loop chiuso può fare per sicurezza sono limitati (vedi la velocità basale temporanea massima consentita in [OpenAPS Reference Design](https://openaps.org/reference-design/)). Quindi non conviene sprecare l'erogazione consentita per correggere una basale sbagliata. Se, per esempio, hai spesso basali temporanee basse prima di un pasto, è probabile che la tua basale vada corretta. Puoi usare [Autotune](#autotune-how-autotune-calculates-adjustments) per analizzare una grande quantità di dati e avere suggerimenti su se e come cambiare basali e/o ISF, e anche se cambiare il rapporto insulina/carboidrati. Oppure puoi testare e impostare la basale nel [modo tradizionale](https://integrateddiabetes.com/basal-testing/).

### Quali aspetti pratici ha il loop?

#### Protezione con password

Se non vuoi che le tue impostazioni siano modificate facilmente, puoi proteggerle con una password, un PIN o l'autenticazione biometrica del telefono (impronta digitale, volto). Apri **Impostazioni** > **Protezione** > **Protezione impostazioni** e scegli il tipo di protezione. Nello stesso punto puoi proteggere anche l'intera app o solo i boli. Vedi [Protezione impostazioni](#Preferences-settings-protection) per i dettagli.

#### Smartwatch Android Wear

Se usi l'app AAPS sull'orologio per fare un bolo o cambiare impostazioni, ogni richiesta deve essere confermata sull'orologio: dopo l'invio, l'orologio mostra un riepilogo con un pulsante **CONFERMA**. Vedi [Controllo remoto con Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

(FAQ-disconnect-pump)=

#### Disconnetti micro

Se togli il micro per la doccia, il bagno, il nuoto, lo sport o altre attività, devi far sapere ad AAPS che non viene erogata insulina, per mantenere corretto l'IOB.

Puoi disconnettere il micro con l'[icona del loop](#AapsScreens-loop-status) nella schermata principale di AAPS: premila e seleziona **Disconnetti micro** con la durata che ti serve. Se l'attività dura più del previsto, premi di nuovo l'icona e scegli una nuova durata: non serve riconnettere prima. Vedi [Disconnettere il micro per la doccia o per un'attività](#pumps-cannulas-disconnecting) per evitare una mancanza di insulina durante le disconnessioni lunghe.

#### Consigli non basati su una sola lettura del CGM

Per sicurezza, i consigli si basano non su una sola lettura del CGM, ma sul delta medio. Quindi, se perdi alcune letture, può passare un po' di tempo dopo il ritorno dei dati prima che AAPS riprenda a fare il loop.

#### Per approfondire

Ci sono diversi blog con buoni consigli per capire gli aspetti pratici del loop. Alcuni non sono più online: i link qui sotto contrassegnati con "copia archiviata" aprono una copia salvata su Internet Archive.

    * [Fine-tuning Settings](https://web.archive.org/web/20171029031305/http://seemycgm.com/2017/10/29/fine-tuning-settings/) See my CGM (copia archiviata)
    * [Why DIA matters](https://web.archive.org/web/20231130035027/http://seemycgm.com/2017/08/09/why-dia-matters/) See my CGM (copia archiviata)
    * [Limiting meal spikes](https://diyps.org/2016/07/11/picture-this-how-to-do-eating-soon-mode/) #DIYPS
    * [Hormones and autosens](https://web.archive.org/web/20170902081839/http://seemycgm.com/2017/06/06/hormones-2/) See my CGM (copia archiviata)
    

(what-emergency-equipment-is-recommended-to-take-with-me)= (FAQ-emergency-equipment)=

### Quale equipaggiamento di emergenza è consigliato portare con me?

Devi avere con te lo stesso equipaggiamento di emergenza di ogni altra persona con diabete di tipo 1 in terapia con micro. Quando usi il loop con AAPS, è fortemente consigliato avere con te o vicino a te questo equipaggiamento aggiuntivo:

* Power bank e cavi per caricare telefono, orologio e (se serve) lettore BT o dispositivo Link
* Batterie del micro
* Accesso ai tuoi backup, sia sul telefono sia nel cloud (ad esempio Google Drive, Dropbox), per poter configurare di nuovo AAPS su un altro telefono (vedi [Creare e ripristinare i backup](../Maintenance/ExportImportSettings.md)): 
  * l'[apk](../SettingUpAaps/BuildingAaps.md) attuale di AAPS e di tutte le altre app che usi (ad esempio xDrip, Juggluco, BYODA).
  * il tuo file keystore (creato con l'apk) e la sua password,
  * gli ultimi file di esportazione delle impostazioni di AAPS e delle tue altre app,
  * la password master di **AAPS**: senza di essa non puoi importare il file delle impostazioni. Se l'hai dimenticata, vedi [Come reimpostare la password master?](#FAQ-reset-master-password)

(FAQ-organize-backups)=

#### Come organizzare i miei backup?

Esporta le impostazioni molto spesso: dopo ogni cambio di pod o serbatoio, dopo ogni modifica del profilo, quando convalidi un obiettivo, se cambi micro… Anche se non cambia nulla, esporta una volta al mese. Conserva diversi vecchi file di esportazione.

**AAPS** può farlo per te: può esportare le impostazioni in automatico (ad esempio con un'[Automazione](#ExportImportSettings-Automating-Settings-Export) dopo ogni cambio di pod) e salvare l'esportazione direttamente in una cartella cloud (Google Drive). Vedi [Creare e ripristinare i backup](../Maintenance/ExportImportSettings.md).

### Come posso fissare il CGM/FGM in modo sicuro e stabile?

Puoi fissarlo con un cerotto. Per i sistemi CGM più comuni esistono diversi "overpatch" già forati (cerca su Google, eBay o Amazon). Alcuni loopers usano il più economico nastro kinesiologico standard o il rocktape.

Puoi fissarlo con una fascia. Puoi anche acquistare bracciali da braccio che fissano il CGM/FGM con una fascia (cerca su Google, eBay o Amazon).

## Algoritmo APS

### Perché OpenAPS AMA mostra "dia: 3" anche se nel mio profilo ho un DIA diverso?

Con **OpenAPS AMA** selezionato in **Configurazione** > **APS**, **Apri plugin** mostra i dati inviati all'algoritmo. Nella sezione **Profilo**, `dia` è sempre 3.0 o meno:

![Schermata del plugin OpenAPS AMA con dia 3.0 nei dati del profilo](../images/screens/openaps_ama_plugin.png)

In AMA, DIA non significa davvero "durata dell'azione dell'insulina". È un parametro che in passato era legato al DIA. Ora significa "entro quanto tempo deve finire la correzione". Non ha nulla a che fare con il calcolo dell'IOB. In OpenAPS SMB questo parametro non serve più.

## Altre impostazioni

### Impostazioni di Nightscout

(FAQ-nsclient-blocked)=

#### AAPSClient (o AAPS) non carica i dati: "Bloccato da…". Cosa posso fare?

Lo stato di NSClient mostra perché non vengono inviati dati:

* **Bloccato dalle opzioni di connettività**: le impostazioni di connessione non permettono la connessione attuale. Per esempio, sei con i dati mobili ma è consentito solo il Wi-Fi, oppure non sei in una delle reti Wi-Fi consentite (SSID).
* **Bloccato dalle opzioni di ricarica**: le impostazioni di connessione permettono di sincronizzare solo durante la ricarica del telefono (o solo a batteria), e in questo momento non è così.
* **Connettività assente**: il telefono non ha una connessione a internet.

Controlla le [impostazioni di connessione di NSClient](#Preferences-nsclient): **Usa dati mobili**, **Usa roaming**, **Usa WiFi**, **WiFi SSID**, **Sincronizza quando si è a batteria** e **Sincronizza durante la ricarica**.

### Impostazioni del CGM

(FAQ-advanced-filtering)=

#### Perché AAPS dice "SMB sempre e dopo i CHO disattivati perché la sorgente glicemia attiva non supporta il filtraggio avanzato"?

**Abilita SMB sempre** e **Abilita SMB dopo i CHO** si possono usare solo con una [sorgente di dati glicemia affidabile](#GettingStarted-TrustedBGSource): un sensore e un'app CGM in grado di dire ad **AAPS** da quale sensore arrivano le letture. Con qualsiasi altra sorgente glicemia, **AAPS** disattiva queste due opzioni e mostra questo messaggio. Controlla l'elenco delle sorgenti affidabili e, se il tuo sensore è in elenco, assicurati di usare una delle app CGM indicate per quel sensore. Vedi anche [Smoothing dei dati glicemici](../CompatibleCgms/SmoothingBloodGlucoseData.md).

### Micro

#### Batterie

Il loop può scaricare la batteria del micro più in fretta del normale, perché il sistema comunica via Bluetooth molto più di quanto faccia una persona che gestisce tutto a mano. È meglio cambiare la batteria al 25%, perché dopo la comunicazione diventa difficile. Puoi impostare avvisi per la batteria del micro usando la variabile PUMP_WARN_BATT_P nel tuo sito Nightscout. Alcuni trucchi per far durare di più la batteria:

* riduci il tempo in cui l'LCD resta acceso (nel menu delle impostazioni del micro)
* riduci il tempo in cui la retroilluminazione resta accesa (nel menu delle impostazioni del micro)
* imposta le notifiche su un segnale acustico invece della vibrazione (nel menu delle impostazioni del micro)
* usa i tasti del micro solo per il caricamento; usa AAPS per vedere tutta la cronologia, il livello della batteria e il volume del serbatoio.
* Su alcuni telefoni l'app AAPS può essere chiusa spesso per risparmiare energia o liberare RAM. Quando AAPS viene riavviata a ogni avvio, stabilisce una connessione Bluetooth con il micro e rilegge la velocità basale attuale e la cronologia dei boli. Questo consuma batteria. Per verificarlo, abilita **Registra l'avvio dell'app** nelle **Impostazioni avanzate** di NSClient: Nightscout riceverà un evento a ogni riavvio di AAPS, così è facile tenere traccia del problema. Per ridurre il problema, disattiva l'ottimizzazione della batteria per AAPS, così il telefono smette di chiuderla: vedi [risparmio energetico](#FAQ-battery-savings) più sotto.
* pulisci i contatti della batteria con una salvietta imbevuta di alcool, per essere sicuro che non restino residui di cera o grasso di fabbricazione.
* per i [micro Dana R/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md) la procedura di avvio fa passare una corrente elevata nella batteria per rompere di proposito la pellicola di passivazione (che evita la perdita di energia durante lo stoccaggio), ma non sempre riesce a romperla al 100%. Togli e reinserisci la batteria 2-3 volte finché sullo schermo non compare 100%, oppure usa una chiave per batterie per cortocircuitarla per un attimo prima di inserirla, toccando per una frazione di secondo entrambi i contatti.
* vedi anche altri consigli sui [tipi particolari di batteria](#Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)

#### Cambio del serbatoio e della cannula

Il serbatoio va cambiato direttamente sul micro, poi il cambio viene registrato in **AAPS**. Segui la [guida passo passo per cambiare serbatoio e cannula del micro](#pumps-cannulas-changing-reservoir-and-cannula).

### Sfondo

Trovi lo sfondo di AAPS per il tuo telefono nella [pagina dei telefoni](#Phones-phone-wallpaper).

### Uso quotidiano

Molte delle situazioni qui sotto si possono preparare una volta sola come [scena](#scenes): un preset che cambia profilo, Target Temporaneo e altre impostazioni con un solo tocco. **AAPS** offre modelli già pronti, per esempio *Esercizio fisico*, *Sonno*, *Alcool* o *Fare il bagno*.

#### Igiene

(what-to-do-when-taking-a-shower-or-bath)=

##### Cosa fare quando faccio la doccia o il bagno?

Puoi togliere il micro mentre fai la doccia o il bagno. Per questo breve periodo potresti non averne bisogno, ma devi dire ad AAPS che l'hai scollegato, così il calcolo dell'IOB resta corretto. Vedi la [descrizione sopra](#FAQ-disconnect-pump). Il modello di [scena](#scenes) *Fare il bagno* lo fa per te.

#### Lavoro

A seconda del tuo lavoro, puoi scegliere di usare fattori di trattamento diversi nei giorni lavorativi. Come looper dovresti valutare un [cambio profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) per la tua tipica giornata di lavoro. Per esempio, puoi passare a un profilo superiore al 100% se hai un lavoro meno impegnativo (ad esempio seduto a una scrivania), oppure inferiore al 100% se sei attivo e in piedi tutto il giorno. Puoi anche valutare un Target Temporaneo alto o basso, oppure uno [spostamento temporale del profilo](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile), quando lavori molto prima o molto dopo del solito o se fai turni diversi. Puoi anche creare un secondo profilo (ad esempio "casa" e "lavoro") e fare ogni giorno un cambio profilo verso quello che ti serve davvero, oppure salvare le impostazioni dei giorni lavorativi come [scena](#scenes).

### Tempo libero

(FAQ-sports)=

#### Sport

Devi rivedere le tue vecchie abitudini sportive di prima del loop. Se mangi semplicemente uno o più carboidrati per lo sport come prima, il sistema a loop chiuso li riconosce e li corregge di conseguenza.

Quindi avresti più CHO attivi, ma allo stesso tempo il loop reagirebbe ed erogherebbe insulina.

Quando usi il loop, prova questi passi:

* Fai un [cambio profilo](#ProfileSwitch-change-percentage) sotto il 100%: tocca il nome del profilo nella schermata principale, tocca il pulsante rotondo **▶**, poi imposta **Percentuale** e **Durata**.
* Imposta un [Target Temporaneo per l'attività](#TempTargets-activity-temp-target) sopra il tuo target standard. Con una percentuale inferiore al 100% e una durata, la stessa schermata **Attiva** offre un interruttore **Target temporaneo / Attività** che avvia entrambi insieme.
* Se usi SMB, controlla che ["Abilita SMB con target temporanei alti"](#Open-APS-features-enable-smb-with-high-temp-targets) e ["Abilita SMB sempre"](#Open-APS-features-enable-smb-always) siano disattivati.

Preparare e rifinire queste impostazioni è importante. Fai le modifiche in anticipo rispetto allo sport e tieni conto dell'effetto del riempimento muscolare.

I modelli di [scena](#scenes) *Esercizio fisico* e *Notte Post-Esercizio* raggruppano queste impostazioni, così puoi avviarli con un tocco. Se fai sport regolarmente alla stessa ora (ad esempio un corso in palestra), puoi usare un'[automazione](../DailyLifeWithAaps/Automations.md) per avviare il cambio profilo e il TT, oppure la scena. Anche un'automazione basata sulla posizione può essere un'idea, ma rende più difficile la preparazione.

La percentuale del cambio profilo, il valore del tuo Target Temporaneo per l'attività e il momento migliore per le modifiche sono individuali. Se cerchi il valore giusto per te, parti con prudenza (con una percentuale più bassa e un TT più alto).

#### Sesso

Puoi togliere il micro per sentirti "libero", ma devi dirlo ad AAPS, così il calcolo dell'IOB resta corretto. Vedi la [descrizione sopra](#FAQ-disconnect-pump).

#### Bere alcool

Bere alcool è rischioso con il loop chiuso, perché l'algoritmo non riesce a prevedere correttamente la glicemia influenzata dall'alcool. Devi trovare il tuo metodo per gestire questa situazione, usando le seguenti funzioni di AAPS:

* disattivare il loop chiuso e gestire il diabete manualmente, oppure
* impostare target temporanei alti e disattivare l'UAM, per evitare che il loop aumenti l'IOB a causa di un pasto non annunciato oppure
* fai un [cambio profilo](#ProfileSwitch-change-percentage) con una percentuale nettamente inferiore al 100% 

Il modello di [scena](#scenes) *Alcool* è un punto di partenza che puoi adattare al tuo metodo.

Quando bevi alcool devi sempre tenere d'occhio il CGM, per evitare a mano un'ipoglicemia mangiando carboidrati.

#### Dormire

##### Come posso usare il loop di notte senza radiazioni del telefono e del Wi-Fi?

Molti utenti mettono il telefono in modalità aereo di notte. Se vuoi che il loop ti assista mentre dormi, procedi così (funziona solo se la tua app CGM gira sullo stesso telefono di AAPS, come xDrip, Juggluco o BYODA; NON funziona se ricevi le glicemie tramite Nightscout):

1. Attiva la modalità aereo sul telefono.
2. Aspetta che la modalità aereo sia attiva.
3. Attiva il Bluetooth.

Così non ricevi chiamate e non sei connesso a internet. Ma il loop continua a funzionare.

Alcune persone hanno avuto problemi con il broadcast locale (AAPS non riceve i valori di glicemia da xDrip) quando il telefono è in modalità aereo. In xDrip, vai su Settings > Inter-app settings > Identify receiver e inserisci `info.nightscout.androidaps`.

![xDrip Basic Inter-app Settings Identify receiver (identifica il ricevitore)](../images/xDrip_InterApp_NS.png)

Se di notte vuoi impostazioni diverse (ad esempio un target più alto), il modello di [scena](#scenes) *Sonno* è un buon punto di partenza.

#### Viaggiare

##### Come gestire i cambi di fuso orario?

Con Dana R e Dana R Korean non devi fare nulla. Per gli altri micro vedi la pagina [Cambio di fuso orario e ora legale](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) per maggiori dettagli.

### Argomenti medici

#### Ricovero in ospedale

Se vuoi condividere con i tuoi clinici alcune informazioni su AAPS e sul loop fai-da-te, puoi stampare la [guida ad AAPS per i clinici](../UsefulLinks/ClinicianGuideToAaps.md).

#### Visita medica con il tuo endocrinologo

##### Report

Puoi usare i report di Nightscout (https://YOUR-NS-SITE.com/report) oppure [Nightscout Reporter](https://nightscout-reporter.zreptil.de/).

## Domande frequenti su Discord e relative risposte...

### Il mio problema non è in elenco.

Vedi [Dove posso trovare aiuto?](../GettingHelp/WhereCanIGetHelp.md). Se hai trovato la soluzione da solo, **ricordaci di aggiungerla a questo elenco!**

### Creare e installare

(FAQ-build-errors)=

#### Ho problemi o errori nel creare l'app.

Controlla la pagina di risoluzione problemi per il modo in cui crei **AAPS** (vedi [Creare AAPS](../SettingUpAaps/BuildingAaps.md)):

* creazione con un browser: [Build da browser: risoluzione problemi](#aaps-ci-troubleshooting),
* creazione con Android Studio: [Risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

(FAQ-build-error-file-name-too-long)=

#### Errore di build: nome file troppo lungo

Questo errore può comparire quando crei l'app con Android Studio: la build si ferma con un errore che dice che il nome del file è troppo lungo. Possibili soluzioni: Sposta i sorgenti in una cartella più vicina alla cartella radice del disco (ad esempio "C:\src\AndroidAPS").

Da Android Studio: Assicurati che "Gradle" abbia finito di sincronizzare e indicizzare dopo aver aperto il progetto e aver fatto il pull da GitHub. Esegui Build->Clean Project prima di Rebuild Project. Esegui File->Invalidate Caches e riavvia Android Studio.

(FAQ-running-dev-version)=

#### Avviso: versione dev in esecuzione. Il loop chiuso è disattivato

**AAPS** mostra questo messaggio quando usi una versione di sviluppo (dev) senza la modalità engineering: in una versione dev il loop chiuso funziona solo in modalità engineering.

La versione dev è pensata per i test, non per fare il loop davvero: leggi [Branch di sviluppo (dev)](../AdvancedOptions/DevBranch.md) prima di continuare.

Per attivare la modalità engineering:

1. Metti un file chiamato `engineering_mode` nella sottocartella `extra` della tua directory AAPS (la cartella scelta nella configurazione guidata, di solito `AAPS/extra`). Va bene qualsiasi file, purché abbia il nome giusto.
2. Riavvia **AAPS** in modo che trovi il file.

Suggerimento: fai una copia di un file di log esistente e rinominala "engineering_mode" (attenzione: senza estensione!).

### Obiettivi

#### Sono bloccato su un obiettivo e mi serve aiuto.

Leggi prima [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md). Se sei ancora bloccato, fai uno screenshot della domanda e delle risposte e pubblicalo nel canale Discord di AAPS. Non dimenticare di dire quali opzioni hai scelto (o non hai scelto) e perché. Riceverai suggerimenti e aiuto, ma le risposte dovrai trovarle tu.

### Impostazioni, password e backup

(FAQ-reset-master-password)=

#### Come reimpostare la password master?

Se hai dimenticato la password master, puoi reimpostarla sul numero di serie del tuo micro:

1. Crea un file vuoto chiamato `PasswordReset` (senza estensione) nella sottocartella `extra` della tua directory AAPS (di solito `AAPS/extra`).
2. Riavvia **AAPS**. Il micro deve essere connesso: **AAPS** mostra "In attesa del micro…" e deve leggere il numero di serie del micro entro 30 secondi.
  
  Per riavviare, chiudi **AAPS** con **menu** (☰) > **Esci**, poi aprilo di nuovo. **AAPS** cerca il file solo quando si avvia da zero. Spegnere lo schermo o chiudere l'app scorrendola via non basta, perché **AAPS** continua a funzionare in background. Se "In attesa del micro…" non compare, usa **Forza interruzione** in **Informazioni app** di **AAPS** su Android, oppure riavvia il telefono. Funziona anche installare di nuovo l'apk di **AAPS** che usi ora sopra l'app installata: le tue impostazioni restano.

3. **AAPS** mostra "Password impostata!": ora la tua password master è il **numero di serie del micro**. Il file `PasswordReset` viene eliminato automaticamente.

4. Apri **Impostazioni** > **Protezione** > **Password Master** e imposta una nuova password.

Se il micro non viene raggiunto in tempo, non cambia nulla: controlla la connessione al micro e riprova.

Questo reimposta solo la password master. La password o il PIN delle impostazioni, dell'applicazione o del bolo non viene reimpostata, ma puoi sempre usare la password master al loro posto.

    {admonition} Vecchi file delle impostazioni
    :class: warning
    I file delle impostazioni esportati con la vecchia password master si possono importare solo con quella vecchia password.

(FAQ-where-are-settings-files)=

#### Dove trovo i file delle impostazioni?

I file delle impostazioni sono salvati nella sottocartella `preferences` della directory AAPS scelta nella [configurazione guidata](#SetupWizard-StoragePermission) (ad esempio `/internal storage/AAPS/preferences`). Se hai configurato una cartella cloud (Google Drive), le esportazioni possono essere salvate anche lì. Vedi [Creare e ripristinare i backup](../Maintenance/ExportImportSettings.md).

ATTENZIONE: non perdere la password! Senza di essa non potrai importare un file di impostazioni crittografato.

(FAQ-import-settings-earlier-versions)=

#### Come importo le impostazioni delle versioni precedenti di AAPS in AAPS v3 o v4?

In AAPS v3 o v4 puoi importare solo impostazioni esportate con AAPS v2.8x o successivo. Se usavi una versione di AAPS precedente alla v2.8x, o devi usare esportazioni precedenti alla v2.8x, devi prima installare AAPS v2.8. Importa le vecchie impostazioni v2.x nella v2.8. Dopo aver controllato che sia tutto a posto, esporta le impostazioni dalla v2.8. Poi installa la versione attuale di AAPS e importa le impostazioni della v2.8.

Se usi la stessa chiave per creare la vecchia e la nuova versione, non dovrai nemmeno importare le impostazioni. Puoi installare la nuova versione sopra la vecchia.

Sono stati aggiunti alcuni nuovi obiettivi. Dovrai convalidarli.

(FAQ-delete-treatments)=

#### Dove posso eliminare i trattamenti?

Apri il **menu** (☰) e seleziona **Cronologia trattamenti**. Tieni premuta una voce per selezionarla, tocca altre voci se serve, poi tocca l'icona del **cestino** e conferma. Vedi [Cronologia trattamenti](#aaps-screens-treatments).

### Problemi con il telefono e la connessione

(FAQ-aaps-stops)=

#### AAPS si ferma ogni giorno più o meno alla stessa ora.

* Su alcuni telefoni Google Play Protect può chiudere **AAPS** ogni mattina. Se succede, vai nelle opzioni di Google Play e disattiva **Google Play Protect**.
* Cerca app di "pulizia" (come CCleaner ecc.) e disinstallale.
* Disattiva tutte le ottimizzazioni della batteria per **AAPS** (vedi [risparmio energetico](#FAQ-battery-savings) più sotto).

(FAQ-battery-savings)=

#### Come configurare il risparmio energetico?

Il telefono può sospendere **AAPS** e le app collegate (app CGM, Bluetooth) quando non le usi. **AAPS** allora non può lavorare, e le connessioni Bluetooth con il sensore e il micro (o RileyLink) possono essere interrotte, causando avvisi "micro irraggiungibile" ed errori di comunicazione.

Disattiva l'ottimizzazione della batteria per **AAPS**, per la tua app CGM (ad esempio xDrip) e per l'app di sistema Bluetooth. Il modo dipende da marca, modello e versione di Android del telefono:

* vedi [Ottimizzazione della batteria](#generaltroubleshooting-android-related-issues) per i telefoni Pixel, Samsung e Huawei,
* in **AAPS** apri il **menu** (☰) > **Informazioni su** e tocca **Non terminare l'app?**, oppure visita [Don't kill my app](https://dontkillmyapp.com/) per le altre marche.

Se non sei sicuro che la causa sia il risparmio energetico, puoi disattivare temporaneamente tutti i risparmi energetici del telefono: la batteria si scaricherà più in fretta, ma vedrai subito se il problema sparisce.

(FAQ-pump-unreachable-alerts)=

#### Avvisi di micro irraggiungibile più volte al giorno o di notte.

Il telefono potrebbe sospendere **AAPS** o addirittura il Bluetooth, facendo perdere la connessione al micro o a RileyLink (vedi [risparmio energetico](#FAQ-battery-savings) sopra).

Puoi anche cambiare quando viene generato l'avviso: premi l'icona **Impostazioni** (ingranaggio) in alto a destra nella schermata principale, poi seleziona **Avvisi locali** > **Soglia micro irraggiungibile** (da 30 a 300 minuti). Controlla la pagina del tuo micro: alcune consigliano un valore, ad esempio 120 minuti per [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md).

(FAQ-link-unresponsive)=

#### Il mio link/micro/pod non risponde (RL/OL/EmaLink…)

Con alcuni telefoni ci sono disconnessioni Bluetooth dai Link (RL/OL/EmaLink).

Alcuni hanno anche Link che non rispondono (AAPS dice che sono connessi, ma i Link non riescono a raggiungere o comandare il micro).

Prova prima il pulsante **Reset RileyLink** nella schermata del micro (vedi la pagina del tuo micro: [Medtronic](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump), [Omnipod Eros](#OmnipodEros-reset-rileylink-config-notes)). Se non basta, il modo più semplice per far funzionare di nuovo insieme tutte queste parti è:

1. Spegni il Link.
2. Chiudi **AAPS** (**menu** (☰) > **Esci**).
3. Tieni premuta l'icona di **AAPS**, apri le **Info app** di Android, tocca **Termina**, poi **Spazio di archiviazione** > **Svuota cache** (NON cancellare l'archivio/i dati!).
4. In rari casi alcuni telefoni possono richiedere un riavvio a questo punto. Puoi provare senza riavviare.
5. Accendi il Link.
6. Avvia **AAPS**.
7. Nella schermata del micro tocca **Accoppia RileyLink** e seleziona di nuovo il tuo Link.

### Controllo remoto

(FAQ-aapsclient)=

#### Configurare e usare l'app remota AAPSClient

**AAPSClient** è un'app separata che permette a chi si prende cura di te di seguire e controllare **AAPS** da remoto. Da **AAPS** v4, per controllare **AAPS** da AAPSClient serve un Accoppiamento una tantum tra le due app. Vedi:

* [L'app AAPSClient](#aapsclient-app): installazione, primo avvio e accoppiamento,
* [Controllo Master ↔ Client](#client-master-control): cosa si può controllare e come funziona l'accoppiamento,
* [AAPSClient su smartwatch](#remotecontrol-smartwatches).

(FAQ-hardened-mode)=

#### I trattamenti che inserisco sul sito Nightscout non vengono applicati

È la [modalità protetta](#client-master-control-hardened-mode). Quando il controllo client è attivo (sempre, in Modalità Semplice), **AAPS** accetta modifiche solo dai client accoppiati, non dal sito Nightscout né da altre app. Inseriscili invece su un **AAPSClient** accoppiato.

### Avvisi e segnalazioni

#### Ho un badge di avviso rosso (triangolo rosso) / AAPS non attiva il loop chiuso / Il loop resta in LGS / Ho avuto un triangolo giallo

Il badge di avviso rosso sul collegamento alla sorgente glicemia è una funzione di sicurezza di AAPS. Vedi [Segnale di avviso glicemia](#aaps-screens-bg-warning-sign) per la spiegazione completa.

Un badge di avviso rosso sul collegamento alla sorgente glicemia nella barra in basso (il triangolo rosso delle versioni precedenti) significa che hai glicemie duplicate e AAPS non può calcolare con precisione i delta. Un loop chiuso passa alla modalità **Sospensione a glicemia bassa (LGS)**: riduce o sospende comunque la basale per proteggerti dalle ipoglicemie, ma non eroga insulina di correzione. Devi eliminare una glicemia per ogni valore duplicato, per far sparire l'avviso. Tocca il collegamento per aprire la [schermata della sorgente glicemia](#aaps-screens-bg-source): il duplicato è evidenziato in rosso. Tieni premuta una riga da eliminare, seleziona una per ogni coppia di righe doppie e tocca l'icona del cestino. Se ci sono troppe glicemie doppie, potrebbe essere necessario reimpostare i database di AAPS. In questo caso perderai anche statistiche, IOB, CHO attivi e profilo selezionato.

Quando l'avviso sparisce, AAPS non torna da sola al **Loop chiuso**. Premi l'icona del loop nella schermata principale e seleziona di nuovo **Loop chiuso**.

Possibile origine del problema: xDrip e/o NS che riempiono a ritroso le glicemie.

Il triangolo giallo delle versioni precedenti indicava un ritardo instabile tra una lettura e l'altra (glicemie non ricevute regolarmente ogni 5 minuti, o glicemie mancanti), cosa frequente con Libre o dopo il cambio del trasmettitore G6. **AAPS** 4 non lo mostra più: ricalcola i valori in background e il loop funziona correttamente.

### Omnipod DASH

(FAQ-move-dash-pod)=

#### Posso spostare un Pod DASH attivo su un altro telefono?

Lo stato del Pod è incluso nelle impostazioni esportate, quindi un Pod attivo si può spostare su un altro telefono esportando le impostazioni subito prima dello spostamento e importandole sull'altro telefono. Questo non è supportato ufficialmente e c'è il rischio di perdere il Pod: se possibile, provaci quando il tuo Pod sta per scadere.

Leggi prima queste sezioni:

* [Esportare e importare le impostazioni](#omnipod-dash-export-import) nella pagina di Omnipod DASH e [Micro tubeless](#ExportImportSettings-tubeless-pumps): sul nuovo telefono spunta **Sostituisci anche le impostazioni del micro** e usa un file esportato mentre porti il Pod attuale,
* [Scartare un pod](#omnipod-dash-discard-pod), per rimuovere poi il Pod dal vecchio telefono. Tieni il vecchio telefono in modalità aereo finché il Pod non è stato scartato, così i due telefoni non parlano mai con il Pod nello stesso momento.