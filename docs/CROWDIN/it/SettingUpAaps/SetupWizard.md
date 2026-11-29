# Configurazione guidata di AAPS

```{contents} In this page
:backlinks: entry
:depth: 2
```

Quando avvii **AAPS** per la prima volta, la "**Configurazione guidata**" ti accompagna per impostare in un colpo solo tutte le configurazioni di base dell'app. La **Configurazione guidata** ti guida passo dopo passo, per non dimenticare nulla di importante. Per esempio, le **impostazioni dei permessi** sono fondamentali per configurare correttamente **AAPS**.

Però non è obbligatorio configurare tutto al primo avvio della **Configurazione guidata**: puoi uscire in qualsiasi momento e tornarci più tardi. Dopo la **Configurazione guidata** hai tre strade per ottimizzare o cambiare ancora la configurazione. Saranno spiegati nella sezione successiva. Quindi non è un problema se salti alcuni punti della Configurazione guidata: puoi configurarli facilmente più tardi.

Durante e subito dopo la **Configurazione guidata** potresti non notare cambiamenti evidenti in **AAPS**. Per attivare il loop di **AAPS**, devi completare gli **Obiettivi**, che abilitano una funzione dopo l'altra. Inizierai l'**Obiettivo 1** alla fine della Configurazione guidata. Sei tu il padrone di **AAPS**, non il contrario.

```{admonition} Preview Objectives
:class: note
Se vuoi conoscere la struttura degli obiettivi, leggi [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md), ma poi torna qui ed esegui prima la Configurazione guidata.

```

Per esperienza, sappiamo che chi inizia spesso si mette sotto pressione per configurare **AAPS** il più in fretta possibile. Questo può portare a frustrazione, perché c'è molto da imparare.

Quindi prenditi il tuo tempo per configurare il loop: i vantaggi di un loop **AAPS** che funziona bene sono enormi.

```{admonition} Ask for Help
:class: note
Se trovi un errore nella documentazione o hai un'idea migliore per spiegare qualcosa, puoi chiedere aiuto alla comunità come spiegato in [Dove posso trovare aiuto?](../GettingHelp/WhereCanIGetHelp.md).
```
## Messaggio di benvenuto

Quando si apre la Configurazione guidata, ti accoglie con un breve messaggio di benvenuto e mostra subito, in basso, un pannello "**Permessi richiesti**" (vedi la sezione successiva).

Dopo aver concesso i permessi, il pannello si chiude e la schermata di benvenuto mostra un pulsante "**Avanti**". Premi "**AVANTI**" per continuare:

![Benvenuto](../images/setup-wizard/Wizard-Welcome.png)

## Permessi richiesti

**AAPS** ha bisogno di alcuni permessi per funzionare correttamente. La Configurazione guidata li raggruppa in un unico pannello "**Permessi richiesti**", ciascuno con il proprio pulsante "**Concedi**". Concedili uno per uno: l'icona accanto a ogni voce diventa una spunta quando hai finito.

![Permessi](../images/setup-wizard/Wizard-Permissions.png)

### Ottimizzazione della batteria

Il consumo di batteria degli smartphone è un aspetto importante, perché le prestazioni delle batterie sono ancora piuttosto limitate. Per questo il sistema operativo Android del tuo smartphone limita le app che possono girare e usare tempo della CPU, e quindi energia della batteria.

Però **AAPS** deve girare con regolarità, _ad es._ per ricevere i valori di glicemia ogni pochi minuti e poi applicare l'algoritmo, che decide come gestire la tua glicemia in base alle tue impostazioni. Quindi deve essere esclusa dall'ottimizzazione della batteria.

Premi "**Concedi**" accanto a "**Ottimizzazione della Batteria**", poi seleziona "**Consenti**" nella finestra "Consentire all'app di essere sempre in esecuzione in background?":

![Consenti in background](../images/setup-wizard/Wizard-Permissions-Battery.png)

(SetupWizard-StoragePermission)=

### Directory AAPS

**AAPS** deve salvare le sue impostazioni e le informazioni di log nella memoria permanente del tuo smartphone. Memoria permanente significa che i dati restano disponibili anche dopo il riavvio dello smartphone. Le altre informazioni vanno semplicemente perse, perché non sono salvate nella memoria permanente.

Premi "**Concedi**" accanto a "**Directory AAPS**". Si apre il file system del telefono e puoi scegliere dove **AAPS** salva le sue informazioni.

```{tip}
Ti consigliamo di scegliere la directory AAPS predefinita.</br>
**Non** selezionare una sottodirectory di AAPS.
```

La directory predefinita è **AAPS**, ma puoi usare qualsiasi directory dedicata che preferisci. Crea la directory se serve, aprila e scegli "**USA QUESTA CARTELLA**":

![Seleziona cartella](../images/setup-wizard/Wizard-Permissions-Directory.png)

Conferma con "**CONSENTI**" che vuoi dare ad **AAPS** l'accesso alla directory selezionata:

![Consenti l'accesso alla cartella](../images/setup-wizard/Wizard-Permissions-Directory-Allow.png)

### Notifiche

Android chiede un permesso speciale per le app che vogliono inviarti notifiche.

È utile disattivare le notifiche, _ad es._ delle app dei social media, ma è essenziale che tu permetta ad **AAPS** di inviarti notifiche.

Premi "**Concedi**" accanto a "**Notifiche**" e seleziona "**Consenti**" nella richiesta di sistema:

![Consenti le notifiche](../images/setup-wizard/Wizard-Permissions-Notifications.png)

### Sveglie e promemoria

Su **Android 14 e successivi**, **AAPS** ha bisogno del permesso "**Sveglie e promemoria**". Serve perché gli allarmi possano accendere lo schermo quando **AAPS** è in background, e perché i promemoria (per esempio di una **Automazione**) suonino in orario.

Questa voce compare solo quando serve. Quando **AAPS** è esclusa dall'ottimizzazione della batteria (vedi sopra), Android concede automaticamente gli allarmi esatti e la voce scompare. Se è ancora presente, premi "**Concedi**" accanto a "**Sveglie e promemoria**". Si apre una schermata delle impostazioni di sistema per **AAPS**: attiva l'interruttore e torna in **AAPS**. Su Android 13 e precedenti questa voce non compare e non devi fare nulla.

Quando tutti i permessi mostrano una spunta (tre, oppure quattro su Android 14 e successivi), il pannello "**Permessi richiesti**" si chiude da solo e puoi premere "**AVANTI**" nella schermata di benvenuto per continuare.

(setup-wizard-bluetooth-battery-optimisation)=
### Ottimizzazione della batteria per il Bluetooth

```{admonition} Extra Android setting, not part of the Wizard
:class: note
Quanto segue è una configurazione aggiuntiva di Android, che si fa fuori dalla Configurazione guidata. Non è uno dei pulsanti "Concedi" qui sopra, ma è importante per una connessione affidabile con il micro.
```

Le versioni più recenti di Android hanno aggiunto l'ottimizzazione della batteria anche all'app Bluetooth di sistema.

Oltre a disattivare l'ottimizzazione della batteria per **AAPS**, probabilmente dovrai disattivarla anche per l'app Bluetooth di sistema. Se non lo fai, possono verificarsi cadute di connessione e problemi con il micro.

***NOTA: la documentazione di xDrip spiega come farlo qui: [documentazione di xDrip](https://navid200.github.io/xDrip/docs/BluetoothBatteryOpt.html)***

Segui questi passi su Android 16; le altre versioni sono leggermente diverse dagli screenshot mostrati:

1. Apri le impostazioni di Android, cerca **App** e apri le impostazioni delle app.

   ![settings_apps](../images/setup-wizard/settings_apps.png)

2. Vedrai le impostazioni delle app, ma per vedere tutte le app devi espandere l'elenco: tocca **Vedi tutte le app**.

   ![settings_apps](../images/setup-wizard/apps_not_expanded.png)

3. L'app Bluetooth è un'app di sistema ed è nascosta per impostazione predefinita, quindi dobbiamo mostrare le app di sistema. Tocca i **tre puntini** (⋮) in alto a destra (1). Poi tocca **Mostra app di sistema** (2).

   ![settings_apps](../images/setup-wizard/show_system.png)

4. Cerca l'app `Bluetooth` e tocca `Bluetooth` e/o `Legacy Bluetooth`. Se sono presenti entrambe, esegui la procedura per tutte e due.

   ***NOTA: puoi ignorare tranquillamente `Bluetooth MIDI Service`, perché AAPS non lo usa***

   ![settings_apps_1](../images/setup-wizard/apps_search_blue_13-14.png)    ![settings_apps_2](../images/setup-wizard/apps_search_blue_12.png)    ![settings_apps_3](../images/setup-wizard/apps_search_blue_15.png)

   1. Su Android 12 tocca `Batteria`, su Android 13+ tocca `Utilizzo batteria app`.

   ![settings_apps_16](../images/setup-wizard/app_bluetooth.png)   ![settings_apps_12](../images/setup-wizard/app_bluetooth_12.png)

5. Su Android 12+ seleziona l'opzione `Senza limitazioni`. Su Android 15+ devi espandere l'impostazione `Consenti uso in background`: tocca la sezione evidenziata in rosso, poi segui il passo 6 per completare.

   ![bluetooth_settings_apps_12](../images/setup-wizard/app_bluetooth_unrestricted_12-14.png)    ![bluetooth_settings_apps_15](../images/setup-wizard/app_bluetooth_allow_background.png)

6. Su Android 16 seleziona `Senza limitazioni`

   ![settings_apps](../images/setup-wizard/app_bluetooth_allow_background_unrestrict.png)

## Contratto di licenza

Il contratto di licenza per l'utente finale contiene informazioni importanti sugli aspetti legali dell'uso di **AAPS**. Leggilo con attenzione.

Se non capisci o non puoi accettare il contratto di licenza per l'utente finale, non usare **AAPS**!

Se hai capito e sei d'accordo, premi il pulsante "**COMPRENDO E ACCETTO**" e segui la Configurazione guidata:

![EULA](../images/setup-wizard/Wizard-EULA.png)

Dopo aver accettato compare un pulsante "**Avanti**". Premi "**AVANTI**".

La schermata successiva, "**Permessi**", elenca di nuovo i permessi. Dovrebbero avere tutti una spunta, perché li hai concessi all'inizio. Se ne manca uno, premi "**Concedi**" accanto a quel permesso. Premi "**AVANTI**" per continuare:

![Permessi concessi](../images/setup-wizard/Wizard-Permissions-Granted.png)

## Password Master

La configurazione di **AAPS** contiene dati sensibili (_ad es._ il token di accesso al tuo server Nightscout), quindi è cifrata con una password che imposti qui.

La Configurazione guidata mostra "**Password non impostata**". Premi "**Imposta**":

![Password master non impostata](../images/setup-wizard/Wizard-MasterPassword-NotSet.png)

Si apre la schermata "**Protezione**". Premi "**Password Master**" (mostrata come "Password non impostata"):

![Protezione](../images/setup-wizard/Wizard-Protection.png)

Inserisci la stessa password nei due campi e premi "**OK**":

![Password](../images/setup-wizard/Wizard-Password.png)

Torna indietro con la freccia in alto a sinistra. La Configurazione guidata ora mostra "**Password impostata!**":

![Password master impostata](../images/setup-wizard/Wizard-MasterPassword-Set.png)

```{admonition} Do not lose your Master Password
:class: danger
**NON PERDERE LA TUA PASSWORD MASTER.** Annotala, _ad es._ su Google Drive: è un buon posto, perché Google ne fa il backup per te. Il tuo smartphone o il tuo PC possono rompersi e potresti non avere una copia aggiornata. Se dimentichi la Password Master, più tardi potrebbe essere difficile recuperare la configurazione del profilo e i progressi negli **Obiettivi**. Vedi [Come reimpostare la password master?](#FAQ-reset-master-password)
```

Quando hai finito, premi "**AVANTI**" per passare alla schermata successiva.

(setup-wizard-import-settings)=
## Importa impostazioni

Questa schermata compare solo quando **AAPS** trova nella directory **AAPS** impostazioni esportate in precedenza ("Trovate impostazioni memorizzate"), per esempio quando reinstalli l'app o passi a un nuovo telefono.

- Per ripristinare la configurazione precedente, premi "**Importa impostazioni**" — vedi [Creare e ripristinare i backup](../Maintenance/ExportImportSettings.md). Dopo un'importazione riuscita, la Configurazione guidata si chiude: le impostazioni importate sostituiscono i passi rimanenti.
- Per iniziare con una nuova configurazione, premi "**AVANTI**" e continua con la Configurazione guidata.

![Importa impostazioni](../images/setup-wizard/Wizard-ImportSettings.png)

## Unità (mg/dL <-> mmol/L)

Seleziona se i tuoi valori di glicemia sono in mg/dL o in mmol/L, poi premi il pulsante "**AVANTI**":

![Unità](../images/setup-wizard/Wizard-Units.png)

## Impostazioni di visualizzazione

Qui imposti il "**Limite BASSO**" e il "**Limite ALTO**" per la visualizzazione della glicemia del sensore. I valori di glicemia tra questi due limiti sono mostrati come "nell'intervallo". Per ora puoi lasciare i valori predefiniti (72 e 180 mg/dL) e modificarli più tardi.

I valori che scegli cambiano solo la visualizzazione del grafico, e nient'altro.

Il tuo target di glicemia, _ad es._, si imposta a parte nel tuo profilo.

L'intervallo per analizzare il TIR (tempo nell'intervallo) si imposta a parte nel tuo server di report.

Se serve, regola i limiti con i pulsanti "−" / "+", poi premi il pulsante "**AVANTI**":

![Impostazioni di visualizzazione](../images/setup-wizard/Wizard-Display.png)

(SetupWizard-synchronization-with-the-reporting-server-and-more)=
## Comunicazione

La schermata "**Comunicazione**" elenca i plugin usati per caricare, sincronizzare e trasmettere i tuoi dati:

- **Comunicazioni SMS** – controllo remoto di **AAPS** con comandi SMS
- **NSClientV3** – sincronizza i tuoi dati con Nightscout usando l'API v3
- **Tidepool** – carica i dati su Tidepool
- **xDrip** – invia i dati a xDrip
- **Open Humans** – carica e dona i tuoi dati sul diabete a progetti scientifici
- **Smartwatch** – monitora e controlla **AAPS** da un orologio WearOS
- **App companion esterne** – trasmissione dei dati a varie app esterne
- **Garmin** – connessione a un dispositivo Garmin

![Comunicazione](../images/setup-wizard/Wizard-Communication.png)

Scorri in basso per vedere il resto dell'elenco:

![Altre opzioni di comunicazione](../images/setup-wizard/Wizard-Communication-More.png)

Potresti configurarne subito diversi, ma per la prima volta ci concentriamo solo sul server di report. Se al momento non riesci a configurarlo, salta questo passo: potrai farlo più tardi.

In questo esempio usiamo Nightscout come server di report. Spunta la casella a destra di "**NSClientV3**" per attivarlo. Per Tidepool è ancora più semplice, perché ti servono solo i tuoi dati di accesso personali.

Quando è attivo, premi "**Impostazioni**" sotto NSClientV3 per configurarlo:

![NSClientV3](../images/setup-wizard/Wizard-Communication-NSClient.png)

Qui configuri il server di report Nightscout. Le impostazioni di NSClientV3 sono mostrate in un'unica pagina scorrevole:

![Impostazioni di NSClientV3](../images/setup-wizard/Wizard-NSClientV3.png)

Premi "**URL di Nightscout**" e inserisci l'indirizzo del tuo server Nightscout personale (l'URL che hai creato tu o che ti ha dato il tuo fornitore di servizio). Conferma con "**OK**".

Premi "**Token di accesso Nightscout**" e inserisci il token di accesso del tuo server Nightscout. Senza questo token l'accesso non funziona. Se non ce l'hai ancora, consulta la documentazione per configurare il server di report.

Lascia attivo "**Usa websockets**" per la comunicazione in tempo reale con Nightscout. I websocket sono **obbligatori** per il controllo remoto da **AAPSClient**, su entrambi i telefoni.

Per ora puoi lasciare le altre sezioni com'è. Le descriviamo qui così sai dove trovarle più tardi:

**Opzioni allarme** — allarmi di Nightscout, avvisi e soglie per dati non aggiornati. Per ora lascia gli interruttori disattivati; li apriamo solo perché tu conosca le opzioni.

**Impostazioni connessione** — scegli come vengono trasferiti i dati. Chi assiste un'altra persona (caregiver) deve attivare "**Usa dati mobili**". Altrimenti il telefono della persona assistita (_ad es._ un bambino) non può caricare i dati fuori dalla portata del Wi-Fi, _ad es._ mentre va a scuola. Gli altri utenti possono disattivare il trasferimento con i dati mobili per risparmiare dati o batteria. Nel dubbio, lascia tutto attivo.

![Impostazioni connessione](../images/setup-wizard/Wizard-NSClientV3-Connection.png)

**Impostazioni avanzate** — attiva "**Registra l'avvio dell'app**" se vuoi vedere su Nightscout quando l'app si riavvia (utile per i caregiver). Lascia attivi "**Crea avvisi da errori**" e "**Crea avvisi da CHO richiesti**". Lascia disattivato "**Usa sincronizzazione lenta**": serve solo se il server Nightscout è lento nell'elaborare una grande quantità di dati.

![Impostazioni avanzate](../images/setup-wizard/Wizard-NSClientV3-Advanced.png)

Torna all'elenco dei plugin e premi "**AVANTI**" per passare alla schermata successiva.

## Controllo client

Dalla versione 4 di **AAPS**, i dispositivi client con **AAPSClient** possono essere **accoppiati** con questo telefono (il **master**) e controllarlo con comandi firmati, inviati tramite Nightscout. Questo è il nuovo modo consigliato per controllare **AAPS** da remoto — vedi [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md) per la spiegazione completa e la configurazione.

Su questa schermata per ora non devi configurare nulla: puoi accoppiare i client in qualsiasi momento più tardi da **Gestisci → Client autorizzati**. Lì aggiungi un client con un **codice QR** (configura Nightscout anche sul client) o con un **PIN**, e gli dai un **ruolo**.

- "**Client autorizzati**" — gestisci i dispositivi client accoppiati che possono controllare questo master.
- "**Accettazione dati Nightscout**" — accettare trattamenti e dati inseriti direttamente in Nightscout (il vecchio modo, meno sicuro) ora è disattivato per impostazione predefinita. Apri queste impostazioni solo se ti serve ancora, _ad es._ per inserire dati tramite Nightscout o app di terze parti.

Quando il controllo client è già attivo — sempre nella [Modalità semplice](#preferences-simple-mode) — questo telefono è in [modalità protetta](#client-master-control-hardened-mode): accetta modifiche solo dai client accoppiati. Perciò la schermata spiega la modalità protetta invece di offrire le impostazioni "**Accettazione dati Nightscout**".

![Controllo client](../images/setup-wizard/Wizard-ClientControl.png)

"**Accettazione dati Nightscout**" apre le impostazioni "**Sincronizzazione**", dove ogni tipo di dato ricevuto da Nightscout ha il proprio interruttore:

![Impostazioni di accettazione dati Nightscout](../images/setup-wizard/Wizard-ClientControl-Synchronization.png)

Premi "**AVANTI**" per passare alla schermata successiva.

(setup-wizard-instance-name)=
## Chi sta usando questo telefono?

Qui inserisci il nome della persona che usa questo telefono. Serve a distinguere questa istanza di **AAPS** dalle altre nei report e nella sincronizzazione, per esempio se due bambini della tua famiglia usano **AAPS**. Viene usato anche nei nomi dei file delle impostazioni esportate e mostrato sull'orologio.

Può essere qualsiasi cosa. Puoi cambiarlo più tardi in **Impostazioni → Generale → Nome istanza**.

Premi "**AVANTI**" per passare alla schermata successiva.

![Nome](../images/setup-wizard/Wizard-Name.png)

## Tipo paziente

Qui scegli il tuo "Tipo paziente". È importante, perché il software **AAPS** ha limiti diversi a seconda dell'età del paziente. È importante per motivi di sicurezza.

Qui imposti anche il **bolo massimo consentito** per un pasto. Cioè il bolo più grande che ti serve per coprire i tuoi pasti tipici. È una funzione di sicurezza che aiuta a evitare un sovradosaggio accidentale quando fai il bolo per un pasto.

Il secondo limite è simile, ma riguarda la quantità massima di carboidrati che pensi di mangiare.

Dopo aver impostato questi valori, premi "**AVANTI**" per passare alla schermata successiva:

![Paziente](../images/setup-wizard/Wizard-PatientType.png)

## Insulina

Qui configuri l'insulina usata nel tuo micro. I nuovi profili insulina richiedono una **DIA di almeno 5 h**.

Premi il pulsante "**Insulina**" per aprire l'editor dell'insulina:

![Insulina](../images/setup-wizard/Wizard-Insulin.png)

Nell'editor puoi dare all'insulina un **soprannome** e impostare il suo **Picco** (in minuti) e la sua **DIA** (in ore). Il modo più rapido è caricare un preset con "**Carica picco da**": scegli **NovoRapid**, **Fiasp** o **Lyumjev** e il picco viene compilato per te. Il grafico in basso mostra l'anteprima della curva di attività dell'insulina che ne risulta.

![Editor dell'insulina](../images/setup-wizard/Wizard-Insulin-Novorapid.png)

Scegli il preset che corrisponde alla tua insulina, per esempio **Fiasp**:

![Insulina Fiasp](../images/setup-wizard/Wizard-Insulin-Fiasp.png)

```{admonition} Use your insulin brand's preset peak
:class: danger
Non cambiare il picco, a meno che tu non sia un esperto: di solito i valori dei preset funzionano bene per ogni insulina di marca.
```

Se sei un nuovo utente di **AAPS**, imposta la **DIA** a 9 ore — vedi [Durata dell'azione dell'insulina (DIA) e picco](#Config-Builder-insulin-dia) per capire perché.

```{admonition} "Insulin configuration changed" dialog
:class: note
Se un client accoppiato (_ad es._ un altro telefono) ha cambiato la configurazione dell'insulina, compare una finestra di dialogo. Premi **OK** per caricare le sue modifiche, oppure **Annulla** per continuare a modificare (il tuo prossimo salvataggio sovrascriverà le sue).
```

![Insulina modificata](../images/setup-wizard/Wizard-Insulin-Changed.png)

Premi l'icona di salvataggio (in alto a destra), poi premi "**AVANTI**" per passare alla schermata successiva.

## Sorgente glicemia

Qui scegli da dove **AAPS** riceve i dati di glicemia. Leggi la documentazione della tua [sorgente glicemia](../Getting-Started/CompatiblesCgms.md).

Sono disponibili molte sorgenti: scorri l'elenco e seleziona quella che usi:

![Sorgente Glicemia](../images/setup-wizard/Wizard-BGSource.png)

Quando selezioni una sorgente, la sua scheda si espande e mostra due pulsanti: "**Impostazioni**" per regolare come vengono ricevuti i dati e "**Apri plugin**" per aprire la schermata della sorgente. Nell'esempio qui sotto è selezionato **BYODA**. Alcune sorgenti in questa fase non hanno nulla da configurare, quindi di solito puoi passare direttamente alla schermata successiva:

![Impostazioni della sorgente glicemia](../images/setup-wizard/Wizard-BGSource-Settings.png)

Dopo aver fatto la tua scelta, premi "**AVANTI**" per passare alla schermata successiva.

(setup-wizard-profile)=
## Profilo

Ora entriamo in una parte molto importante della Configurazione guidata.

Leggi la documentazione sui [profili](../SettingUpAaps/YourAapsProfile.md) prima di provare a inserire i dati del tuo profilo nella schermata seguente.

```{admonition} Working profile required - no exceptions here !
:class: danger
Un profilo accurato è necessario per un funzionamento sicuro di **AAPS**.

È necessario che tu abbia determinato il tuo profilo e ne abbia parlato con il tuo medico, e che sia stato verificato con successo con i test di basale, ISF e IC!

Se un robot riceve un dato sbagliato, sbaglia, sempre allo stesso modo. **AAPS** può lavorare solo con le informazioni che riceve. Se il tuo profilo è troppo forte, rischi un'ipoglicemia; se è troppo debole, rischi un'iperglicemia. 
```

Premi il pulsante "**Profilo**" per aprire l'editor del profilo:

![Profilo](../images/setup-wizard/Wizard-Profile.png)

L'editor si apre vuoto ("Nessun record disponibile"). Premi il pulsante "**+**" in basso per creare un nuovo profilo:

![Profilo vuoto](../images/setup-wizard/Wizard-Profile-Empty.png)

Col tempo, se serve, puoi avere più profili. Qui ne creiamo solo uno.

```{admonition} Profile only for tutorial - not for your usage
:class: note
Il profilo di esempio qui serve solo a mostrarti come inserire i dati.

Non vuole essere un profilo accurato o molto ottimizzato, perché le esigenze di ogni persona sono molto diverse.

Non usarlo per il loop vero e proprio!
```

Il nuovo profilo (per esempio "**LocalProfile1**") ha quattro schede: **IC**, **ISF**, **BAS** e **TARG**. Premi la matita accanto al nome del profilo per rinominarlo. Compila ogni scheda: una scheda resta rossa e mostra un messaggio di errore finché non contiene valori validi:

![Nuovo profilo con errori](../images/setup-wizard/Wizard-Profile-New-Error.png)

Premi "**IC**" e inserisci i tuoi valori di [IC](#your-aaps-profile-insulin-to-carbs-ratio). Usa il pulsante "**+**" per aggiungere altri blocchi orari:

![IC](../images/setup-wizard/Wizard-Profile-IC.png)

Premi "**ISF**" e inserisci i tuoi [valori di ISF](#your-aaps-profile-insulin-sensitivity-factor):

![ISF](../images/setup-wizard/Wizard-Profile-ISF.png)

Premi "**BAS**" e inserisci i tuoi [valori di basale](#your-aaps-profile-basal-rates):

![BAS](../images/setup-wizard/Wizard-Profile-BAS.png)

Premi "**TARG**" e inserisci i tuoi valori di target della glicemia.

Con il loop aperto questo target può essere un intervallo più ampio. Altrimenti **AAPS** ti avvisa di continuo di cambiare la basale temporanea o un'altra impostazione, e può diventare stancante.

Più avanti, con il loop chiuso, di solito avrai un solo valore per il limite superiore e inferiore. Così **AAPS** raggiunge più facilmente il target e ottieni un controllo del diabete migliore.

![TARG](../images/setup-wizard/Wizard-Profile-TARG.png)

Quando tutte e quattro le schede sono valide, l'**icona di salvataggio** (in alto a destra) diventa attiva. Premila per salvare il profilo:

![Icona di salvataggio](../images/setup-wizard/Wizard-Profile-SaveIcon.png)

Chiudi l'editor con la "**X**" in alto a sinistra. Il riepilogo del profilo mostra poi il suo nome, la basale giornaliera totale (∑), le unità e i valori di IC e ISF con i loro grafici:

![Salva](../images/setup-wizard/Wizard-Profile-Save.png)

```{admonition} Several defined but only one active profile
:class: note
Puoi definire più profili, ma in ogni momento è attivo un solo profilo.
```

Premi il pulsante "**▶**" (attiva) in basso a destra. Si apre la schermata "**Attiva**". Poiché non c'è ancora nessuna insulina in uso, prima ti chiede di selezionare l'insulina che usi, così il cambio profilo può registrarla. Il pulsante "**Attiva**" resta grigio finché non lo fai:

![Seleziona prima l'insulina](../images/setup-wizard/Wizard-Profile-Switch-NoInsulin.png)

Premi "**Seleziona Insulina**" e scegli l'insulina che hai configurato prima. Lascia la percentuale al 100 % e premi "**Attiva**":

![Attiva](../images/setup-wizard/Wizard-Profile-Activate.png)

Compare una finestra di cambio profilo. In questo caso lasciala com'è e conferma con "**OK**":

```{admonition} Profile switch dialog
:class: note
Più avanti imparerai a usare questa finestra generale per gestire situazioni come una malattia o lo sport, in cui devi cambiare il profilo in base alle circostanze.
```

![Cambia](../images/setup-wizard/Wizard-Profile-Switch.png)

Ora il tuo profilo è attivo. Premi "**AVANTI**" per passare alla schermata successiva.

## Micro

Ora selezioni il tuo micro. Leggi la documentazione del tuo [micro](../Getting-Started/CompatiblePumps.md).

Scorri l'elenco e seleziona il tuo micro. In questo esempio usiamo il "**Micro virtuale**", utile mentre stai ancora imparando e non hai ancora collegato un micro vero:

![Micro](../images/setup-wizard/Wizard-Pump.png)

Sono supportati molti micro: scorri in basso per trovare il tuo:

![Altri micro](../images/setup-wizard/Wizard-Pump-More.png)

Quando selezioni un micro vero, **AAPS** chiede una conferma, perché copierà le basali del tuo profilo sul micro e sovrascriverà le basali memorizzate lì. Premi "**OK**" solo se le basali del tuo profilo **AAPS** sono corrette; altrimenti premi "**Annulla**" e passa al micro più tardi:

![Conferma quando selezioni un micro hardware](../images/setup-wizard/Wizard-Pump-Confirmation.png)

Se il micro che selezioni comunica tramite Bluetooth, **AAPS** chiede il permesso di connettersi ai dispositivi vicini quando finisci la Configurazione guidata (vedi [Permesso Bluetooth](#setup-wizard-bluetooth-permission)).

Se hai già configurato il tuo profilo e sai come collegare il micro, puoi collegarlo subito. Altrimenti lascia per ora il **Micro virtuale**: puoi cambiarlo in qualsiasi momento, oppure uscire dalla Configurazione guidata con la freccia in alto a sinistra e lasciare che **AAPS** ti mostri prima qualche valore di glicemia.

Premi "**AVANTI**" per passare alla schermata successiva.

## Algoritmo APS

Usa l'algoritmo OpenAPS SMB come algoritmo APS. Nonostante il nome, la funzione SMB dell'algoritmo resta disattivata finché non conosci bene AAPS e non hai completato i primi obiettivi. In ogni caso OpenAPS SMB è più recente e in genere migliore di OpenAPS AMA.

L'SMB è disattivato all'inizio perché la funzione SMB reagisce più in fretta a un aumento della glicemia, usando un Super Micro Bolo invece di aumentare la percentuale di basale. Poiché all'inizio il tuo profilo di solito non è buono come dopo un po' di esperienza, la funzione è disattivata all'inizio.

```{admonition} Only use the older algorithm **OpenAPS AMA** if you know what you are doing
:class: note
OpenAPS AMA è l'algoritmo più semplice e non supporta i micro boli per correggere i valori alti. In alcuni casi può essere meglio usare questo algoritmo, ma non è la scelta consigliata.
```

Seleziona "**OpenAPS SMB**", poi premi "**Impostazioni**" per vedere i dettagli:

![APS](../images/setup-wizard/Wizard-APS.png)

L'unica opzione qui è "**Usa sensibilità dinamica**". Lasciala disattivata e per ora non cambiare nulla: leggi solo il testo.

A causa dei limiti imposti dagli **Obiettivi**, per ora comunque non puoi usare né il "loop chiuso" né le "funzioni SMB".

Torna indietro e premi "**AVANTI**" per passare alla schermata successiva:

![Impostazioni APS](../images/setup-wizard/Wizard-APS-Settings.png)

## Rilevamento sensibilità

Lascia selezionato "**Sensibilità Oref1**" come plugin di sensibilità standard:

![Sensibilità](../images/setup-wizard/Wizard-Sensitivity.png)

Se premi "**Impostazioni**" puoi controllare le impostazioni di assorbimento; per ora i valori predefiniti (_ad es._ un limite di assorbimento di 6 h) vanno bene.

![Impostazioni della sensibilità](../images/setup-wizard/Wizard-Sensitivity-Settings.png)

Premi "**AVANTI**" per passare alla schermata successiva.

## Avviare l'Obiettivo 1

Ora entri negli Obiettivi — la qualifica per accedere alle altre funzioni di **AAPS**.

Premi "**Obiettivi Aperti**":

![Obiettivi](../images/setup-wizard/Wizard-Objectives.png)

Qui avviamo l'Obiettivo 1, anche se per ora la nostra configurazione non è ancora pronta per completarlo. Ma questo è l'inizio.

Premi il pulsante "**Avvia**" dell'**Obiettivo 1**:

![Elenco degli obiettivi](../images/setup-wizard/Wizard-Objectives-List.png)

L'obiettivo si espande e mostra i singoli controlli. Vedi che hai già fatto qualche progresso, mentre altre voci sono ancora da fare:

![Obiettivo avviato](../images/setup-wizard/Wizard-Objectives-Started.png)

Torna indietro, poi premi "**FINE**" per completare la Configurazione guidata:

![Fine](../images/setup-wizard/Wizard-Objectives-Finish.png)

Dopo aver premuto "**FINE**" arrivi alla schermata principale di **AAPS**. Può aprirsi un pannello "**Notifica**" con messaggi informativi, per esempio sul cambio profilo che hai appena fatto: premi "**Ignora**" sotto ogni messaggio per toglierlo.

Se esci per sbaglio dalla Configurazione guidata, puoi riavviarla oppure cambiare a mano la [configurazione del loop di AAPS](../SettingUpAaps/ChangeAapsConfiguration.md).

(setup-wizard-bluetooth-permission)=
## Bluetooth permission

Se selezioni un micro che si connette via Bluetooth (per esempio **Omnipod Dash**), un banner ti ricorda che **AAPS** ha bisogno del permesso Bluetooth. Per ora puoi premere "**Ignora**": il permesso si concede dopo aver finito la Configurazione guidata:

![Bluetooth necessario](../images/setup-wizard/Wizard-Pump-Bluetooth.png)

Quando la Configurazione guidata è finita, la schermata principale di **AAPS** mostra un pannello "**Permessi richiesti**". Gli altri permessi sono già concessi; premi "**Concedi**" accanto a "**Bluetooth**":

![Concedi Bluetooth](../images/setup-wizard/Wizard-Bluetooth-Permission.png)

Seleziona "**Consenti**" così **AAPS** può trovare il tuo micro e connettersi:

![Consenti Bluetooth](../images/setup-wizard/Wizard-Bluetooth-Allow.png)

Se il loop di **AAPS** è ora configurato del tutto, vai alla sezione successiva, ["Obiettivi"](../SettingUpAaps/CompletingTheObjectives.md).
