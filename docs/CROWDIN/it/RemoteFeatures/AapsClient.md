(aapsclient-app)=
# L'app AAPSClient

**AAPSClient** è l'app accessoria di **AAPS**: un'app companion per un secondo telefono, di solito quello di chi si prende cura di qualcuno, che **segue** la persona che usa **AAPS**. Dalla versione 4 di **AAPS**, chi segue può anche **controllare** il loop da remoto con comandi firmati. I due telefoni comunicano attraverso il tuo sito **Nightscout**; non serve nessuna connessione diretta tra i telefoni.

```{admonition} Wording used on this page
:class: note
- **Client** = un telefono con **AAPSClient**.
- **Master** = il telefono principale con **AAPS**, quello che ha il micro e fa girare il loop.
```

```{admonition} Which devices can run AAPSClient?
:class: note
Da **AAPS** versione 4, **AAPSClient** funziona su telefoni e tablet Android, su orologi Wear OS e su computer (Windows, Mac e Linux). Per iPhone non c'è un file pronto da scaricare: l'app la crei tu. Vedi la [tabella dei download per dispositivo](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## Cos'è AAPSClient (e cosa non è)

**AAPSClient** è simile a **AAPS** nell'aspetto e nell'uso, ma **non ha un loop proprio**:

- Non contiene **nessun algoritmo APS**, nessun **Obiettivo** e **nessun driver per i micro**: non eroga mai insulina da solo.
- Non include nemmeno i plugin usati solo dall'app principale (**Comunicazioni SMS**, **Tidepool**, **Open Humans**).
- Cosa *contiene* invece: la sincronizzazione **NSClientV3**, i plugin per la sorgente glicemia, la trasmissione verso **xDrip+** e i connettori per **Wear OS** e **Garmin**: tutto quello che serve per seguire e per inoltrare i comandi. Un orologio **Garmin** collegato a un client può mostrare i dati, ma i carboidrati che invia non vengono inseriti e non può collegare né scollegare il micro: il client mostra un messaggio e tu li inserisci in **AAPS**.

Tutto quello che avvii da **AAPSClient** viene controllato, limitato, confermato ed **eseguito dal master** (il telefono con il micro). La pagina dedicata [Controllo Master ↔ Client](ClientMasterControl.md) spiega come funziona: come accoppiare i due telefoni, come il master scrive il testo di conferma che vedi, come viene erogato un bolo avviato dal client e cosa succede quando il master è offline.

## Versioni: AAPSClient, AAPSClient2 e AAPSClient3

Sullo stesso telefono di chi segue puoi installare fino a tre app client, una accanto all'altra, ognuna per seguire una **persona diversa**: **AAPSClient** (icona con gufo giallo), **AAPSClient2** (gufo blu) e, novità della versione 4 di **AAPS**, **AAPSClient3** (gufo verde). Funzionano allo stesso modo. Cambiano solo il nome e il colore (icona dell'app, sfondo del widget e sezione di stato nella schermata principale), così le distingui. Ogni app è accoppiata con il suo master. Per i dettagli vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions).

(aapsclient-platforms)=
## Come ottenere l'app

Tutti i file pronti sono nell'elenco *Assets* dell'ultima release su [GitHub](https://github.com/nightscout/AndroidAPS/releases/) (clicca su *Assets* in fondo alla release per aprire l'elenco). Nella tabella, *x.y.z* indica il numero di versione. Scegli il file adatto al tuo dispositivo:

| Dispositivo               | File da scaricare                   | Note                                                                                                                                                                                            |
| ------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Telefono o tablet Android | `app-aapsclient-release_x.y.z.apk`  | Installalo come l'app principale: vedi [Download e installazione di AAPSClient](#RemoteControl_aapsclient) e [Trasferire e installare AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Orologio Wear OS          | `wear-aapsclient-release_x.y.z.apk` | Si usa insieme all'app AAPSClient sul telefono. Vedi [Smartwatch Wear OS](../WearOS/WearOsSmartwatch.md).                                                                                       |
| Computer Windows          | `AAPSClient-x.y.z.msi`              | Apri il file per installarlo.                                                                                                                                                                   |
| Mac                       | `AAPSClient-x.y.z.dmg`              | Vedi la nota su macOS sotto la tabella.                                                                                                                                                         |
| Linux (Debian, Ubuntu)    | `aapsclient_x.y.z_amd64.deb`        | Installalo con il tuo gestore di pacchetti.                                                                                                                                                     |
| iPhone                    | nessuno                             | Non c'è una versione nell'App Store e non c'è un download. L'app la crei tu, vedi [AAPSClient su iPhone](#aapsclient-iphone).                                                                   |

**Segui due persone?** Ogni file qui sopra esiste anche come *aapsclient2* / *AAPSClient2*. È una seconda app client che si installa accanto alla prima, così un dispositivo può seguire due persone (vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions)). **AAPSClient3** non è tra gli assets della release: devi crearlo tu ([varianti di build](#browserbuild-variant)).

**File da ignorare:** i file *pumpcontrol* (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) non sono un client. Non usarli.

**Mac: il primo avvio.** L'app non è autenticata (notarized) da Apple, quindi macOS la blocca la prima volta che la apri. Clicca su *Done* (Fine), poi apri *System Settings → Privacy & Security* (Impostazioni di Sistema → Privacy e sicurezza), scorri verso il basso e clicca su *Open Anyway* (Apri comunque).

**Computer: come collegarsi.** Un computer non ha una fotocamera, quindi non può scansionare il codice QR. Configura **Nightscout** nel client, poi sul master aggiungi il client con un **PIN** e scrivi il PIN a 8 cifre nel client (**Accoppia con master**). Vedi [Accoppiamento con il master](#aapsclient-pairing-with-the-master).

**Stessa versione ovunque.** Il master e tutti i suoi client devono usare la stessa versione di **AAPS**. Quando aggiorni il master, aggiorna anche i client.

(aapsclient-iphone)=
### AAPSClient su iPhone

Non c'è **AAPSClient** nell'App Store e non c'è un file pronto da scaricare, quindi l'app la crei tu:

- Ti servono un Mac con **Xcode** e un account sviluppatore Apple.
- Il progetto è la cartella `ios` del [repository AndroidAPS su GitHub](https://github.com/nightscout/AndroidAPS/tree/master/ios).
- Una build per un iPhone vero è firmata con il tuo team di sviluppatori Apple. Una build per il simulatore di iPhone non ne ha bisogno.
- Non c'è ancora una guida passo passo. Questa pagina verrà aggiornata quando ci sarà.

La versione per iPhone si accoppia con il master come le altre. A differenza delle versioni per computer, l'iPhone può scansionare con la fotocamera il codice QR del master.

## Primo avvio: una configurazione guidata più breve

Al primo avvio **AAPSClient** mostra la stessa **Configurazione guidata** che conosci da **AAPS**, ma con molti meno passaggi: su un telefono che segue non servono profilo, insulina, micro, APS né obiettivi:

1. **Benvenuto**, **accordo di licenza**, **autorizzazioni** e **password master**: identici all'app principale, vedi [Configurazione guidata di AAPS](../SettingUpAaps/SetupWizard.md).
2. Il client **non** chiede le **unità di misura** né i **limiti bassi e alti**: li prende dal telefono principale appena è connesso a Nightscout. Puoi vederli più tardi in **Impostazioni**, dove una piccola **icona del telefono** indica che sono [sincronizzati con il telefono principale](#client-master-config-prefs). Puoi modificarli solo quando il master è raggiungibile.
3. **Configura dal master** — sul master, apri **Gestisci → Client autorizzati**, attiva **Consenti controllo client**, aggiungi questo telefono con un **codice QR** e qui tocca **Scansiona il codice QR**. Una sola scansione configura Nightscout con un token proprio di questo telefono e, se il codice prevede l'accoppiamento, accoppia anche il telefono. Il telefono prende anche come nome di istanza il nome con cui è stato aggiunto sul master (le lettere con gli accenti diventano lettere semplici, "Miloš" diventa "Milos"). **Dopo la scansione la configurazione è finita**: la procedura guidata si chiude, perché i passaggi successivi mostrerebbero soltanto quello che ha già fatto il codice. Se non hai un codice QR, salta questo passaggio. (Non su un computer: non ha una fotocamera, vedi [Come ottenere l'app](#aapsclient-platforms).)

   ![Il passaggio Configura dal master con il pulsante Scansiona il codice QR](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Comunicazione**: l'elenco dei plugin offre solo quello che serve a chi segue (NSClientV3, xDrip+, Smartwatch, App companion esterne, Garmin). Se non hai scansionato un codice QR, attiva **NSClientV3** e inserisci lo **stesso URL di Nightscout** del telefono principale e un token di accesso — esattamente come descritto in [Sincronizzazione](#RemoteControl_aapsclient). **AAPSClient** usa sempre un websocket, necessario per il controllo remoto.

   ![Passaggio Comunicazione sul client](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Accoppia con master**: questo passaggio esiste **solo** sul client. Collega questo dispositivo al master tramite il canale sicuro dei comandi, con il PIN, e prende il nome con cui il telefono è stato aggiunto sul master, come con il codice QR. **Dopo l'accoppiamento la configurazione è finita.** Puoi anche saltarlo e accoppiare in qualsiasi momento più tardi da **Gestisci → Accoppia con master**.

   ![Passaggio Accoppia con master nella procedura guidata del client](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Chi sta usando questo telefono?**: compare solo se non hai fatto l'accoppiamento nella procedura guidata. Serve il nome della persona che usa questo telefono. Serve a distinguere questa istanza nei report e nella sincronizzazione.

(aapsclient-pairing-with-the-master)=

## Accoppiamento con il master

Sul **master**, apri **Gestisci → Client autorizzati**, attiva **Consenti controllo client** (è disattivato per impostazione predefinita) e aggiungi un client. Ci sono due modi per accoppiare:

- **Con un codice QR** (il più veloce, se il telefono ha una fotocamera): scansiona il codice nel passaggio "**Configura dal master**" della procedura guidata oppure da **Gestisci → Accoppia con master → Scansiona il codice QR**, e conferma con "**Usa**". Configura anche Nightscout.
- **Con il PIN**: sul **client** apri il passaggio della procedura guidata indicato sopra (oppure **Gestisci → Accoppia con master**), digita il PIN monouso mostrato sul master e premi "**Accoppia**". Il client mostra poi di chi sta per fidarsi: conferma con "**Accoppia**":

![Conferma sul client prima di completare l'accoppiamento](../images/v4/AapsClient/aapsclient_pair_confirm.png)

Se parti dalla procedura guidata, un accoppiamento riuscito termina la configurazione e apre la schermata principale. Sul master il client compare come **Attivo** nell'elenco [Client autorizzati](#client_master_master_setup). Dopo, **Gestisci → Accoppia con master** mostra "*Già accoppiato*" e il ruolo del telefono:

![Gestisci → Accoppia con master su un client accoppiato: Già accoppiato, Ruolo: Caregiver](../images/v4/ClientMaster/pair_with_master_client.png) La procedura completa di accoppiamento, i dettagli sulla sicurezza e la risoluzione dei problemi sono in [Controllo Master ↔ Client](#client_master_client_setup).

Dopo l'accoppiamento il client riceve dal master un token Nightscout proprio (se il master ha un token amministratore), con i soli diritti che servono a un client, e smette di usare il token che potresti aver inserito. **AAPSClient** non scrive mai trattamenti o glicemia su Nightscout da solo: tutto quello che fa viene inviato al master, che lo scrive. Vedi [Il token Nightscout del client](#client-master-control-own-token).

Il master decide cosa può fare questo telefono tramite il suo **[ruolo](#client-master-control-roles)** (Sola lettura, Pasti, Caregiver o Amministratore). **Gestisci → Accoppia con master** mostra il ruolo del telefono.

## La schermata principale

La schermata principale del client rispecchia il loop che segui:

![Schermata principale di AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

- **Glicemia, grafici, IOB/CHO attivi e profilo** arrivano da Nightscout, così come li ha caricati il master.
- Lo **stato del loop** mostrato è quello del **master** (un client non ha un loop proprio). Finché il client non ha ricevuto da Nightscout la modalità di esecuzione del master, la pillola del profilo mostra un **punto interrogativo** (sconosciuta) al posto della modalità di esecuzione.
- La **scheda di stato** mostra il serbatoio e la batteria del **micro seguito** e la batteria dell'uploader, presi dallo stato del dispositivo su Nightscout: un client non ha un micro, quindi non c'è uno stato locale del micro e nell'app non c'è nessuna gestione del micro.
- La barra in basso offre **Trattamenti**, **Scene** e **Gestisci** quando il client è accoppiato (prima dell'accoppiamento c'è solo **Gestisci**): non ci sono schede per il micro o per gli obiettivi.

## Trattamenti e azioni

Tutto quello che c'è in **Gestisci** funziona come nell'app principale, con una differenza importante: su un client le azioni che cambierebbero la terapia (bolo, carboidrati, target temporanei, scene…) sono **nascoste finché il dispositivo non è accoppiato**; dopo l'accoppiamento vengono **inoltrate al master** per la conferma e l'esecuzione. Vedi [Usare il controllo remoto](#client-master-control).

La voce **Profilo** fa eccezione: si vede anche su un client **non accoppiato**, ma si apre in **sola visualizzazione**. Il client mostra i profili che riceve tramite Nightscout (gli servono per i suoi calcoli), senza pulsanti per modificare o attivare. Quando il client è **accoppiato**, l'elenco dei profili è sincronizzato con il master e puoi modificare e attivare i profili dal client come qualsiasi altra azione remota.

Su un client **non accoppiato**, **Gestisci** offre solo **Profilo** e **Accoppia con master**:

![La schermata Gestisci su un client non accoppiato: solo Profilo e Accoppia con master](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

Il banner rosso "*Master device unreachable. Editing is disabled until the connection is restored.*" compare anche su un client non accoppiato. È normale: non c'è ancora nessun master da raggiungere. Il banner sparisce quando il client è accoppiato e il master è online.

Quando il client è accoppiato, compaiono le azioni di terapia:

![La schermata Gestisci su un client accoppiato, con la voce Accoppia con master](../images/v4/AapsClient/aapsclient_manage.png)

**Non c'è la voce Micro**: un client non ha un micro.

Se il master non è raggiungibile, lo stesso banner compare su un client accoppiato: le azioni di terapia sono in grigio e tutto quello che provi a fare viene bloccato prima dell'invio. Il client si accorge che il master è offline quando provi a fare un'azione, e riattiva le azioni quando il master torna online.

![La schermata Gestisci su un client accoppiato mentre il master è offline: azioni in grigio sotto il banner](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Impostazioni sincronizzate con il master

La **configurazione** dei plugin attivi e molte **preferenze** vengono tenute sincronizzate tra il master e i suoi client accoppiati. Le voci sincronizzate hanno una piccola **icona del telefono** e sono disattivate (con un banner "*Master device unreachable*") quando il master non è raggiungibile. Se ne parla in [Cambiare configurazione e preferenze](#client-master-config-prefs).

## AAPSClient su uno smartwatch

Un orologio Wear OS può essere accoppiato con il telefono **client**: le sue azioni passano dal client al master. Vedi [Wear OS](../WearOS/WearOsSmartwatch.md) e le [opzioni per lo smartwatch nel controllo remoto](#RemoteControl_smartwatches).
