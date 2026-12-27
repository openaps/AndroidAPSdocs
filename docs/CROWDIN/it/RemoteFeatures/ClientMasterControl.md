(client-master-control)=

(master-client-control-signed-remote-control)=
# Controllo Master ↔ Client

Da **AAPS** versione 4, un telefono che segue, con **AAPSClient**, può fare molto più che *annunciare* i trattamenti tramite Nightscout: dopo essere stato **accoppiato** con il telefono principale, può inviare **comandi firmati** che il telefono principale (il **master**) controlla, conferma ed esegue, compresa l'erogazione di un **bolo di insulina** con il micro del master.

Questa pagina spiega come funziona, come configurarlo e come usarlo.

```{contents} Table of contents
:depth: 2
:local: true
```

```{admonition} Wording used on this page
:class: note
- **Master** = il telefono **AAPS** principale, che ha il micro e gestisce il loop (l'app `full`).
- **Client** = un telefono con **AAPSClient**, senza micro, che segue il master e ora lo *controlla* anche.
- Entrambi i telefoni devono essere collegati allo **stesso Nightscout**. Tutta la comunicazione passa ancora da Nightscout: non serve nessuna connessione diretta tra i telefoni.
```

---

## Come funziona

```{admonition} Coming from AAPS v3?
:class: note
In **AAPS** v3, **AAPSClient** poteva solo scrivere su Nightscout trattamenti del Careportal non firmati e non poteva erogare un bolo. Ora il controllo remoto richiede un [accoppiamento](#client_master_master_setup) da fare una sola volta. Vedi anche [Cosa è cambiato in AAPS v4](#v4changes-remote-control).
```

**AAPS** v4 usa un canale dedicato, il **Client-Control**. Passa ancora dal tuo sito Nightscout (nella raccolta `settings`), ma ogni messaggio è **firmato in modo crittografico** con un segreto che conoscono solo i due telefoni. Il segreto viene consegnato una sola volta, durante l'**accoppiamento**, e subito dopo viene sostituito da uno nuovo, così non viaggia mai in chiaro.

Il principio guida è **il master comanda**:

1. Il client invia un'*intenzione* (“bolo di 2 U”, “avvia la scena Esercizio”, “imposta questo Target Temporaneo”…).
2. Il **master** ricalcola l'azione e la **limita** in base ai **propri** dati in tempo reale (profilo, IOB, COB, Target Temporaneo attuale, micro) e **scrive lui stesso la conferma** che vedrà l'utente.
3. Il client (o l'orologio) mostra il testo di conferma **del master**: non ne crea mai uno suo.
4. Dopo la conferma il master **esegue una sola volta** e invia il risultato al client.

Cosa significa per te:

- **Comandi firmati**: solo i client che hai accoppiato possono inviare comandi (segreto di accoppiamento e firma per ogni client). I comandi vecchi o ripetuti vengono rifiutati.
- **Un ruolo per ogni client**: decidi tu cosa può fare ogni client, da *Sola lettura* ad *Amministratore*. Vedi [Ruoli dei client](#client-master-control-roles).
- **Bolo di insulina da un client**: il master lo eroga con il suo micro e il client mostra l'avanzamento dell'erogazione.
- **Decide il master**: limita ogni azione in base ai propri limiti e scrive la conferma mostrata sul client.
- **Solo i client accoppiati cambiano la terapia**: il master non prende trattamenti o modifiche scritti direttamente in Nightscout — vedi [Cosa prende il master da Nightscout](#client-master-control-hardened-mode).
- **Ogni client ha il suo token Nightscout**, con solo i diritti di cui un client ha bisogno. Vedi [Il token Nightscout del client](#client-master-control-own-token).
- **Master offline**: le azioni vengono bloccate con un messaggio chiaro.
- **Revocare un client** richiede un solo tocco (per ogni client), oppure usa l'interruttore del master per fermare tutti i client.

Azioni che si possono avviare da un client: **bolo**, **carboidrati / CHO estesi**, **Target Temporaneo** (imposta e annulla), **cambio profilo**, cambio di **loop / modalità di esecuzione**, **basale temporanea** (imposta e annulla), **bolo esteso** (imposta e annulla), **scelta dell'insulina** e **[scene](../DailyLifeWithAaps/Scenes.md)**. Anche una parte delle **preferenze** viene mantenuta sincronizzata in entrambe le direzioni tra master e client.

---

## Ruoli e requisiti

```{admonition} Before you start
:class: important
- Il **master** usa la normale versione `full` di **AAPS** ed è collegato al tuo micro.
- Il **master** usa **NSClientV3** con il tuo Nightscout e mostra *connesso*. Dagli un **token admin** del tuo Nightscout: così il master può creare un token proprio per ogni client e mostrarlo al client come codice QR.
- Il **client** usa **[AAPSClient](AapsClient.md)** (o **AAPSClient2** / **AAPSClient3** per altri pazienti, vedi [Informazioni su AAPSClient, AAPSClient2 e AAPSClient3](#remotecontrol-aapsclient-versions)). Deve usare lo **stesso** Nightscout. Se lo configuri con il codice QR del master, il client riceve dal master l'indirizzo di Nightscout e il token. Altrimenti configura prima tu **NSClientV3** sul client.
- I websocket sono **obbligatori** per il controllo remoto da **AAPSClient**, su entrambi i telefoni. Un comando è valido solo per pochi secondi: senza websocket non riesce invece di arrivare in ritardo. Un client usa sempre un websocket. Il master ne usa uno quando **Consenti controllo client** è attivo. Il tuo host di Nightscout deve supportare i websocket.
```

Accoppiamento e sincronizzazione sono due cose diverse:

- La **Sincronizzazione** (dati: glicemia, trattamenti, profilo) si configura come prima. Vedi [Sincronizzazione](#RemoteControl_aapsclient). Il codice QR del master può farlo al posto tuo sul client.
- L'**Accoppiamento** (controllo: il canale dei comandi firmati descritto qui) è il nuovo passaggio qui sotto.

---

## Configurazione

(client_master_master_setup)=
### 1. Sul master: attiva il controllo e aggiungi un client

Sul master apri la schermata **Gestisci** e scegli **Client autorizzati**.

Attiva **Consenti controllo client** (è **disattivato** per impostazione predefinita, anche in [modalità semplice](#preferences-simple-mode)). È l'interruttore generale del master: se è disattivato, nessun client può inviare comandi, ma i client accoppiati restano salvati, così puoi riattivarlo più tardi. Lo stesso interruttore si trova anche nelle impostazioni di NSClient, sotto **Controllo remoto**. Il pulsante **+** viene mostrato solo quando l'interruttore è attivo.

![La schermata Client autorizzati sul master](../images/v4/ClientMaster/authorized_clients_master.png)

Tocca il pulsante **+** (in basso a destra) per aggiungere un client. Nella finestra **Nuovo client**:

1. Inserisci un **nome del dispositivo**, per riconoscerlo nell'elenco.
2. Scegli **come viene configurato il telefono** (vedi la tabella qui sotto).
3. Scegli il suo **[ruolo](#client-master-control-roles)**. Non c'è nessuna scelta predefinita: il ruolo giusto dipende da chi usa il telefono.

![La finestra Nuovo client sul master: nome del dispositivo, come viene configurato il telefono e il suo ruolo](../images/v4/ClientMaster/new_client_master.png)

| Modalità                                 | Cosa riceve il nuovo telefono                                                                | Quando usarla                                                                                                |
| ---------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Codice QR: Nightscout e associazione** | l'indirizzo di Nightscout, il suo token Nightscout e l'accoppiamento, con una sola scansione | il nuovo telefono ha una fotocamera: è il modo più veloce, non serve scrivere nulla                          |
| **Codice QR: Solo Nightscout**           | l'indirizzo di Nightscout e il suo token Nightscout, senza accoppiamento                     | il telefono deve solo **mostrare** i dati e non inviare mai comandi                                          |
| **PIN**                                  | solo l'accoppiamento; mantiene le impostazioni di Nightscout che ha già                      | il telefono non ha una fotocamera (o il master non può creare token); deve essere già collegato a Nightscout |

Le due modalità con codice QR richiedono un **token admin** nelle impostazioni di **NSClientV3** del master, perché il master crea il token del client in Nightscout. Senza il token admin, le opzioni con codice QR sono visibili ma non si possono scegliere, e la finestra ne spiega il motivo. Il **PIN** funziona sempre.

#### Con un codice QR

Tocca **OK**: il master crea il token Nightscout del client e mostra un **codice QR**. Un codice che esegue anche l'accoppiamento funziona per circa **due minuti**. La schermata fa il conto alla rovescia e si chiude da sola quando il client si è accoppiato. Scansionalo con il nuovo telefono come descritto in [Sul client](#client_master_client_setup).

```{admonition} The QR code is a secret
:class: warning
Chiunque veda il codice QR può leggere il tuo Nightscout, e un codice che accoppia contiene anche l'accoppiamento. Mostralo solo al nuovo telefono. **AAPS** blocca gli screenshot mentre il codice è sullo schermo.
```

![La schermata del codice QR sul master con il conto alla rovescia (codice sfocato)](../images/v4/ClientMaster/qr_code_master.png)

#### Con un PIN

Tocca **OK**: il master mostra un **PIN di accoppiamento** a 8 cifre, in due gruppi di quattro (per esempio `1234 5678`). Questo PIN è **monouso** e **scade dopo circa due minuti**. Come per il codice QR, il master rifiuta un nome di client che è già nella sua lista: ogni client riceve il proprio token Nightscout con il suo nome.

![La schermata di accoppiamento del master con il PIN monouso (il PIN mostrato qui è scaduto)](../images/v4/ClientMaster/pairing_pin_master.png)

```{admonition} The pairing PIN is a secret
:class: warning
Il PIN protegge il segreto di accoppiamento che viene scambiato tramite Nightscout. Condividilo solo con il dispositivo che stai accoppiando, non pubblicarlo, e lascialo scadere se non lo usi. Puoi sempre generare un nuovo PIN toccando di nuovo **+**.
```

(client_master_client_setup)=
### 2. Sul client: accoppiati con il master

#### Scansionare il codice QR

Puoi scansionare il codice QR del master in due punti:

- nella **Configurazione guidata** del client, al passaggio "**Configura dal master**", che viene prima del passaggio di Nightscout. Una sola scansione configura Nightscout e, con un codice che accoppia, anche l'accoppiamento. Così la configurazione è finita: la procedura guidata si chiude e si apre la schermata principale;
- in qualsiasi momento dopo, da **Gestisci → Accoppia con master → Scansiona il codice QR**.

La prima volta, **AAPSClient** chiede il permesso per la **fotocamera**. Se lo rifiuti, la schermata dice che serve la fotocamera, e puoi consentirla con **Riprova** oppure accoppiarti con il PIN.

Inquadra il codice con la fotocamera. Il client mostra cosa fa il codice (l'indirizzo di Nightscout e, per un codice che accoppia, il master con cui si accoppia) e chiede "**Utilizzare questo codice?**". Tocca **Usa**: il client attiva **NSClientV3** e sostituisce il suo indirizzo Nightscout e il suo token con quelli del codice. Un codice che accoppia accoppia anche il telefono, che saluta il master appena si collega a Nightscout.

![Il passaggio Configura dal master nella procedura guidata del client](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

```{admonition} Scanning is available on Android
:class: note
Un computer senza fotocamera: lì usa il PIN.
```

#### Inserire il PIN

Sul client apri **Gestisci → Accoppia con master** (oppure il passaggio della procedura guidata **Accoppia con master**, dopo il passaggio di Nightscout), **inserisci il PIN a 8 cifre** mostrato sul master e tocca **Accoppia**. Il client usa il PIN per recuperare in modo sicuro l'offerta di accoppiamento tramite Nightscout, poi chiede "**Accoppiare con questo master?**" e mostra l'identificativo del master. Tocca **Accoppia** per confermare (vedi [Accoppiamento con il master](#aapsclient-pairing-with-the-master) per uno screenshot).

![La schermata Accoppia con master sul client prima dell'accoppiamento: inserisci qui il PIN](../images/v4/ClientMaster/pair_with_master_unpaired.png)

#### Dopo l'accoppiamento

Quando un client è accoppiato, invia un **Hello** (saluto) al master e compare nell'elenco **Client autorizzati** del master come **Attivo**, con l'ora dell'*“ultimo accesso”*. Il client conosce il proprio [ruolo](#client-master-control-roles) dall'accoppiamento, quindi mostra subito i pulsanti giusti. Un accoppiamento fatto nella Configurazione guidata conclude la procedura guidata. Nello stesso passaggio i due telefoni sostituiscono il segreto di accoppiamento con uno nuovo, che non è mai stato trasmesso (vedi [Note sulla sicurezza](#client-master-control-security)). Un client configurato con il PIN riceve il suo token Nightscout (vedi [Il token Nightscout del client](#client-master-control-own-token)). Un client può essere accoppiato con **un solo** master alla volta. Per accoppiarlo con un altro master, prima **Disaccoppia**.

![La schermata Accoppia con master sul client (già accoppiato)](../images/v4/ClientMaster/pair_with_master_client.png)

### 3. Gestire i client

Dalla schermata **Client autorizzati** del master puoi, in qualsiasi momento:

- **Cambiare il ruolo** di un client con la riga di quattro pulsanti sotto il suo nome. Il nuovo ruolo ha effetto subito, senza accoppiare di nuovo.
- **Vedere con quale token Nightscout** scrive un client: quello che vuoi vedere è "*Token Nightscout proprio*". Una riga rossa "*Usa il token Nightscout …, che ha più diritti di quelli che servono a un client*" significa che il client usa ancora un token con più diritti, di solito il tuo token admin. Vedi [Il token Nightscout del client](#client-master-control-own-token).
- **Revocare** un solo client: tocca l'icona del **cestino** accanto. Il client non può più inviare comandi finché non viene accoppiato di nuovo. Anche il suo token Nightscout viene eliminato, quindi non può più nemmeno leggere il tuo Nightscout.
- **Fermare ogni controllo** senza perdere gli accoppiamenti: disattiva **Consenti controllo client**.

I telefoni configurati con **Codice QR: Solo Nightscout** sono elencati sotto i client, alla voce "**Solo lettura di Nightscout**". Per ciascuno puoi mostrare di nuovo il codice QR (per configurare di nuovo lo stesso telefono) o eliminare il suo token, così non può più accedere al tuo Nightscout.

![Client autorizzati con un client accoppiato (pulsanti dei ruoli, token Nightscout proprio) e un telefono sotto Solo lettura di Nightscout](../images/v4/ClientMaster/authorized_clients_roles.png)

---

(client-master-control-roles)=
## Ruoli dei client

Ogni client accoppiato ha un **ruolo**. Il master lo controlla a ogni comando e il client mostra solo ciò che il suo ruolo permette. Un nuovo ruolo ha effetto subito, senza accoppiare di nuovo. I ruoli si sommano: ognuno può fare tutto quello che può fare il precedente.

| Ruolo              | Il client può                                                                                                                                                                                                                                                                           |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sola lettura**   | solo mostrare i dati. Resta accoppiato, quindi è pronto quando gli dai un ruolo più alto.                                                                                                                                                                                               |
| **Pasti**          | fare un bolo, usare il Calcolatore e l'Assistente Rapido, inserire carboidrati e fermare un bolo in corso. I carboidrati inseriti qui possono far erogare più insulina al loop.                                                                                                         |
| **Caregiver**      | fare tutto quello che fa un utente in **AAPS**: target temporanei, cambi di profilo e di insulina, modalità del loop, basale temporanea, bolo esteso, scene, eventi del careportale, calibrazioni, elenco dei cibi e rimozione di record. Non può cambiare le impostazioni né i preset. |
| **Amministratore** | fare tutto, comprese le impostazioni e i preset (Assistente Rapido, preset dei Target Temporanei, scene, profili, automazione, insulina).                                                                                                                                               |

La **(i)** in alto nella schermata **Client autorizzati** mostra la stessa spiegazione. Sul client, **Gestisci → Accoppia con master** mostra il ruolo del telefono.

---

(client-master-control-hardened-mode)=
## Cosa prende il master da Nightscout

Il master prende le modifiche solo dai client accoppiati. **Non** accetta trattamenti, Target Temporanei, cambi di profilo, cambi della modalità di esecuzione o cancellazioni fatti direttamente in Nightscout, per esempio sul sito di Nightscout o in altre app. Fino ad **AAPS** 4.0.1 questo si chiamava **modalità protetta** (hardened mode), ed era attivo solo quando era attivo **Consenti controllo client**. Da **AAPS** 4.0.2 è l'unico modo in cui il master funziona, quindi non ci sono impostazioni per questo.

- Il master **carica** sempre tutti i suoi dati su Nightscout, glicemia compresa.
- Se il master riceve la **glicemia da Nightscout** (sorgente glicemia **NSClient**), prende da lì la glicemia, ma non le calibrazioni.
- Prende l'elenco dei **cibi** da Nightscout e carica le proprie modifiche ai cibi. È l'unico telefono che scrive i cibi in Nightscout: un client associato modifica i cibi tramite il master. Un cibo eliminato direttamente in Nightscout può restare sul master, quindi rimuovi i cibi in **AAPS**. Vedi [I cibi sono condivisi tramite Nightscout](#v4changes-food-sync).
- Per caricare lo storico su un **nuovo** master, usa la **Sincronizzazione completa** in **NSClientV3**. Prende solo i dati che un master **AAPS** ha scritto: glicemia, trattamenti e profili. Nightscout sa quale token ha scritto ogni record, e il master cerca i token che hanno scritto dati del micro. I dati di altre app non vengono presi, e nemmeno i dati salvati tramite la vecchia API v1 di Nightscout (per esempio un profilo salvato nell'editor del profilo di Nightscout).
- Se ti serve tutto quello che c'è in Nightscout, metti un file vuoto chiamato `full_sync_all` (senza estensione) nella sottocartella `extra` della tua cartella AAPS (di solito `AAPS/extra`), poi avvia la **Sincronizzazione completa**. Quella sola Sincronizzazione completa prende tutto, e **AAPS** elimina il file. Non serve riavviare **AAPS**.
- Il master tiene aperto un **websocket** solo quando **Consenti controllo client** è attivo o quando riceve la glicemia da Nightscout. Altrimenti controlla Nightscout ogni 5 minuti, e gli allarmi e gli annunci di Nightscout non vengono mostrati in **AAPS**.
- I [comandi SMS](SMSCommands.md) non sono interessati.

Un client prende tutto da Nightscout, come prima. Un client non accoppiato mostra soltanto i dati. Un client accoppiato cambia qualcosa sul master solo con comandi firmati.

```{admonition} Why
:class: note
Tutto quello che invia un client accoppiato viene firmato, controllato e confermato dal master. Un trattamento scritto sul sito di Nightscout no: chiunque abbia accesso in scrittura al tuo Nightscout potrebbe aggiungerlo. In questo modo solo i comandi firmati possono cambiare quello che fa il master.
```

---

(client-master-control-own-token)=
## Il token Nightscout del client

Un client non ha bisogno di un token admin. Legge soltanto il tuo Nightscout e attraverso di esso invia i comandi al master; non carica nulla da solo. Per questo il master dà a ogni client un token Nightscout proprio, con solo questi diritti:

- leggere tutto,
- scrivere nella raccolta `settings`, il canale verso il master,
- mettere in pausa gli allarmi di Nightscout.

Il token appartiene a un ruolo di Nightscout chiamato **`aaps-client`**, che il master crea la prima volta che gli serve. Puoi vedere il ruolo e i token (chiamati `aaps-` più il nome del client) negli **Strumenti di amministrazione** (Admin tools) del tuo sito Nightscout. Se il ruolo viene modificato lì, il master lo ripristina la prossima volta che crea un token o che apri **Client autorizzati**.

Come un client ottiene il suo token:

- **Configurato con un codice QR**: il token è nel codice.
- **Accoppiato con il PIN** (o accoppiato prima che esistesse questa funzione): dopo l'accoppiamento, il master invia al client il suo token tramite il canale accoppiato, cifrato. Il client controlla prima che l'accesso con quel token funzioni, poi lo usa al posto del token che aveva. Serve un token admin sul master; senza, il client tiene il suo token e la sua scheda sul master mostra la riga rossa.

**Un client tiene il suo token.** Quando il master ha visto un client scrivere con il proprio token, accetta i comandi di quel client solo con quel token. Un comando scritto con un altro token (per esempio un token admin inserito più tardi nel client, o il token di un altro client) viene rifiutato, anche se il client è accoppiato, e il client dice "*Il master l'ha rifiutato: questo telefono scrive su Nightscout con un token diverso dal suo*". La sua scheda sul master lo segnala in rosso. Il client risulta comunque online, così puoi capire cosa non va. Per risolvere, rimuovi il client sul master e aggiungilo di nuovo.

Il master non elimina e non modifica mai un token Nightscout che non ha creato (uno con ruoli diversi da `aaps-client`): quelli sono tuoi. Elimina il token di un client quando rimuovi il client.

---

## Usare il controllo remoto

### Avviare un'azione dal client

Usa il client esattamente come useresti il telefono stesso: apri **CHO**, **Insulina**, **Target Temporaneo**, **Profilo**, **Scene**, il foglio **Gestisci**, ecc., e inserisci i valori.

Quando confermi, il client mostra per un attimo **“Contatto master…”**, il **master** calcola e limita l'azione, poi il client mostra la **conferma scritta dal master**: le stesse righe, valori e colori che il master mostrerebbe sul suo schermo. Controllali e tocca **OK** per andare avanti.

![La conferma di una scena scritta dal master e mostrata sul client](../images/v4/ClientMaster/confirmation_master_authored.png)

Lo stesso vale per un semplice inserimento di carboidrati: la quantità mostrata per la conferma è quella calcolata dal master:

![Conferma dei carboidrati scritta dal master](../images/v4/ClientMaster/carbs_confirmation_client.png)

Dopo la tua conferma, il master esegue l'azione una sola volta e il risultato viene mostrato anche sul client.

### Bolo di insulina da un client

È la principale novità della v4. Un bolo avviato su un client viene **erogato dal master con il suo micro**. Il master lo limita in base ai propri limiti e il client mostra l'**avanzamento dell'erogazione in tempo reale** mentre procede (e un allarme se il micro segnala un guasto).

```{admonition} Boluses are always confirmed and capped on the master
:class: note
Un client non decide mai da solo la quantità erogata. Il master la ricalcola e la limita, tu confermi la quantità scritta dal master e solo allora viene erogata.
```

(clientmastercontrol-when-the-master-is-offline)=
### Quando il master è offline

Se il master non è raggiungibile (il suo telefono è spento o in sospensione, non è collegato a Nightscout, o i websockets non funzionano), le azioni di controllo sul client vengono **bloccate prima che venga inviato qualsiasi cosa** e ricevi un messaggio chiaro. Nulla viene applicato a metà.

![Messaggio del client quando il master è offline](../images/v4/ClientMaster/master_offline_error.png)

Il client controlla da solo se il master è raggiungibile e riattiva il controllo appena il master torna online.

(clientmastercontrol-wear-os-on-a-client)=

### Wear OS (orologio) su un client

Un orologio accoppiato a un telefono **client** trasmette le sue azioni tramite il client al master (orologio → client → master). L'orologio mostra le righe di conferma **del master** e il risultato reale, proprio come il telefono. La configurazione dell'orologio non cambia: vedi [AAPS su smartwatch Wear OS](../WearOS/WearOsSmartwatch.md).


<!-- 📷 SCREENSHOT NEEDED (optional): watch confirmation screen relayed from the master,
     and/or the "Contacting master" state on the watch. Requires a paired Wear OS device. -->

---

(client-master-config-prefs)=
## Cambiare configurazione e preferenze

L'accoppiamento non serve solo a trasmettere azioni singole: mantiene anche allineate tra il master e i suoi client la **configurazione** e molte **preferenze**.

### Configurazione (quali plugin sono attivi)

I **plugin** attivi (algoritmo APS, sensibilità, smoothing, …) si scelgono sul **master** e vengono **replicati** su ogni client accoppiato. Su un client queste scelte sono segnate con una piccola **icona del telefono** nella schermata [Configurazione](#configuration_sync_icon): cambiale sul master e i client seguono in automatico, e viceversa.

Su un client l'icona del telefono compare su *Smoothing*, *Calibrazione*, *Rilevamento sensibilità* e *APS* (sincronizzati dal master), ma non su *Comunicazione*:

![L'elenco Configurazione su un client: l'icona del telefono segna le categorie sincronizzate con il master](../images/v4/ClientMaster/configuration_client.png)

I dati di connessione propri di ogni dispositivo, soprattutto l'**URL di Nightscout / token di accesso di NSClient**, *non* vengono sincronizzati. Ogni telefono ha i suoi; su un client arrivano dal codice QR del master, oppure li imposti tu.

### Profili

Anche l'**elenco dei profili** viene mantenuto sincronizzato tra il master e i suoi client accoppiati. Su un client accoppiato, **Gestisci → Profilo** mostra gli stessi profili del master; puoi **modificare** un profilo o **attivarne** uno e, come ogni altro comando, la modifica viene inviata al **master**, applicata lì e sincronizzata di nuovo.

La prima volta che attivi un profilo su un client appena installato, il client può mostrare "*Nessuna insulina è ancora in uso*" e chiederti di **selezionare l'insulina**. Scegli l'insulina attiva sul master (la vedi in **Gestisci → Impostazioni insulina** sul master).

Su un client **non accoppiato**, la schermata Profilo è disponibile ma in **sola visualizzazione**: il client mostra i profili che riceve tramite Nightscout (gli servono per i suoi calcoli), ma non ci sono pulsanti per modificare o attivare, perché non c'è un master a cui inviare la modifica.

### Preferenze

Una parte delle **preferenze** è **bidirezionale**: puoi cambiarla sul **master o su un client accoppiato** e la modifica viene sincronizzata sull'altro lato. Quando cambi una di queste preferenze su un client, viene inviata al master sul canale firmato, applicata lì e il valore ufficiale viene rimandato indietro. Così quello che vedi sul client è sempre quello salvato dal master. Se la stessa preferenza viene cambiata su due dispositivi quasi nello stesso momento, **vince la modifica più recente**. Per un'impostazione con cursore, il nuovo valore viene inviato quando sollevi il dito.

Dentro le impostazioni, la stessa piccola **icona del telefono** segna le singole preferenze sincronizzate. Nell'esempio qui sotto *Taglio di assorbimento* è sincronizzato (icona del telefono), mentre le impostazioni senza icona sono locali al dispositivo:

![Le impostazioni di un plugin: l'icona del telefono segna le preferenze sincronizzate](../images/v4/ClientMaster/preferences_synced_icon.png)

```{admonition} The master must be online to change synced settings from a client
:class: note
Poiché il master è l'autorità per il valore salvato, modificare da un client un elemento di configurazione controllato dal master o una preferenza bidirezionale richiede che il master sia **raggiungibile**. Quando il master è offline, questi controlli sono disattivati sul client (vedi [Quando il master è offline](#clientmastercontrol-when-the-master-is-offline)).
```

---

(client-master-control-security)=
## Note sulla sicurezza

```{admonition} How the channel is protected
:class: tip
- **Segreto di accoppiamento**: il master lo consegna al client una sola volta, protetto dal PIN in un documento Nightscout o dentro il codice QR, ed entrambi lo salvano cifrato.
- **Un nuovo segreto subito dopo l'accoppiamento**: il primo messaggio del client dopo l'accoppiamento avvia uno scambio di chiavi, e da quel momento i due telefoni usano un segreto che non è mai stato trasmesso. Un segreto che qualcuno può aver visto (un codice QR fotografato, un'offerta con PIN letta da Nightscout) dopo non serve più a nulla. I telefoni accoppiati prima che esistesse questa funzione la eseguono una volta dopo l'aggiornamento.
- **Ogni comando è firmato** (HMAC). Il master rifiuta tutto ciò che ha una firma che non corrisponde a un client accoppiato.
- **I comandi ripetuti vengono bloccati** da un contatore crescente per ogni client, e ogni comando **scade** dopo un breve tempo di validità.
- **Diritti minimi in Nightscout**: ogni client ha il suo [token Nightscout proprio](#client-master-control-own-token), che può solo leggere e scrivere nel canale del controllo client. Dopo che l'ha usato, il master accetta i suoi comandi solo con quel token. Rimuovere il client lo elimina.
- **Solo modifiche firmate**: il master ignora le modifiche alla terapia scritte direttamente in Nightscout (vedi [Cosa prende il master da Nightscout](#client-master-control-hardened-mode)).
- **Il master firma ciò che condivide**: le impostazioni, l'elenco dei client e il segnale "il master è attivo" che il master mette in Nightscout per i suoi client portano la firma del master. Un client li accetta solo se la firma è quella del master, quindi il token di un altro client non può modificarli. Il client impara la chiave del master quando si accoppia, oppure dal codice QR per un telefono che legge soltanto Nightscout. Un documento rifiutato compare nel log di NSClient come "*✕ SETTINGS … refused*".
- **Il controllo resta a te**: dai a ogni client il [ruolo](#client-master-control-roles) che gli serve, revoca un client con un tocco, oppure disattiva tutto con **Consenti controllo client**.
```

```{admonition} After restoring a backup
:class: warning
Se un client viene ripristinato da un backup che riporta indietro il suo contatore dei comandi, il master rifiuterà i suoi prossimi comandi perché li considera ripetuti. Per risolvere basta **disaccoppiare e accoppiare di nuovo**.
```

---

(client-master-control-troubleshooting)=

## Risoluzione problemi

Per problemi di Nightscout / sincronizzazione, vedi prima [Risoluzione problemi di NSClient](../GettingHelp/TroubleshootingNsClient.md).

### Associazione

**Le opzioni con codice QR non si possono scegliere nella finestra Nuovo client**

La finestra ne spiega il motivo:

- *Non è un token admin*: dai al master un token admin del tuo Nightscout, oppure aggiungi il client con il **PIN**.
- *Non connesso*: aspetta che il master mostri *connesso* in **NSClientV3**.

**"Nightscout ha un token con questo nome e altri diritti"**

Uno dei tuoi token Nightscout si chiama `aaps-` più questo nome. Scegli un altro nome per il client.

**"Esiste già un client con questo nome nell'elenco"**

Scegli un altro nome, oppure rimuovi prima quel client.

**Il client dice "Questo codice è di un'altra versione di AAPS"**

Master e client devono usare la **stessa** versione di **AAPS**. Aggiorna quello più vecchio.

**Il client dice "Questo codice è scaduto"**

Un codice che accoppia funziona per circa due minuti. Aggiungi di nuovo il client sul master per ottenere un nuovo codice.

**Il client dice "Questo telefono è già accoppiato"**

Prima disaccoppialo (**Gestisci → Accoppia con master → Disaccoppia**), poi scansiona di nuovo. Un codice **Solo Nightscout** funziona anche su un telefono accoppiato.

**L'accoppiamento viene annullato con "Impossibile salvare il segreto di accoppiamento"**

Non è stato cambiato nulla. Avvia di nuovo l'accoppiamento. Se continua a non riuscire, riavvia **AAPSClient** e prova ancora una volta.

**Il client dice che non è accoppiato**

Accoppia di nuovo da **Gestisci → Accoppia con master**. Controlla che il client sia **Attivo** nell'elenco **Client autorizzati** del master.

**Dopo l'accoppiamento non succede nulla**

Controlla che **Consenti controllo client** sia attivo sul master e che il master sia collegato a Nightscout.

### Comandi

**Il client dice che il master è offline, oppure i comandi non riescono**

Controlla che:

- il telefono master sia attivo (non in sospensione) e **AAPS** sia in esecuzione,
- entrambi i telefoni siano collegati in **NSClientV3** allo stesso sito Nightscout,
- **Consenti controllo client** è attivo sul master: solo in questo caso il master tiene aperto un websocket.

I websockets sono **obbligatori** per il controllo remoto da **AAPSClient**. Se la connessione websocket cade spesso, il controllo remoto non funziona. Vedi [Risoluzione problemi di NSClient](../GettingHelp/TroubleshootingNsClient.md).

**Il master rifiuta un comando**

Il master controlla di nuovo ogni comando in base al suo stato attuale: per esempio, il profilo scelto non esiste più, oppure il tipo di micro non corrisponde. Controlla sul master.

**I trattamenti inseriti sul sito di Nightscout non vengono applicati**

È normale: il master non prende le modifiche da Nightscout (vedi [Cosa prende il master da Nightscout](#client-master-control-hardened-mode)). Inseriscili invece su un client accoppiato.

### Token e impostazioni di Nightscout

**Il client dice "Il master l'ha rifiutato: questo telefono scrive su Nightscout con un token diverso dal suo"**

Il client prima usava il suo token Nightscout e ora scrive con un altro, per esempio dopo che un token è stato scritto nelle sue impostazioni di Nightscout. Rimuovi il client sul master e aggiungilo di nuovo (vedi [Il token Nightscout del client](#client-master-control-own-token)).

**La scheda del client mostra in rosso "Usa il token Nightscout …"**

Il client scrive ancora con un token che ha più diritti di quelli che gli servono. Dopo l'accoppiamento il master invia al client il suo token, ma solo se il master ha un token admin. Controlla il token del master, oppure configura di nuovo il client con un codice QR.

**Il log di NSClient sul client mostra "✕ SETTINGS … refused" e le sue impostazioni non seguono più il master**

Qualcun altro ha scritto il documento delle impostazioni del master, oppure il master ha una nuova chiave (per esempio dopo la cancellazione dei suoi dati). Un client accoppiato riceve da solo la nuova chiave la prossima volta che si collega a Nightscout. Un telefono che legge soltanto Nightscout ha bisogno di nuovo del codice QR del master (**Solo lettura di Nightscout → mostra il codice**).

**Un client non riesce più a leggere Nightscout**

Il suo token è stato eliminato, per esempio perché il client è stato rimosso sul master. Aggiungilo di nuovo.

---


<!-- =====================================================================
     SCREENSHOTS STILL TO ADD:
       1. (optional) Wear OS confirmation relayed from the master
     Already included:
       - authorized_clients_master.png       (master: Allow client control, client card, + button)
       - authorized_clients_roles.png        (master: client card with roles, Read Nightscout only section)
       - new_client_master.png               (master: New client dialog, three ways and role row)
       - qr_code_master.png                  (master: pairing QR code with countdown, code blurred; console screenshot)
       - aapsclient_wizard_from_master.png   (client: Set up from the master wizard step)
       - pair_with_master_unpaired.png       (client: pairing screen, unpaired PIN entry)
       - pairing_pin_master.png              (master: one-time pairing PIN — expired demo PIN)
       - pair_with_master_client.png         (client: pairing screen, paired state)
       - confirmation_master_authored.png    (client: master-authored scene confirmation)
       - carbs_confirmation_client.png       (client: master-authored carbs confirmation)
       - master_offline_error.png            (client: master-offline message)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
