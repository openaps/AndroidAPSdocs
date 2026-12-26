(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Risoluzione problemi di NSClient

NSClient ha bisogno di una comunicazione stabile con Nightscout. Una connessione instabile causa errori di sincronizzazione e un alto consumo di dati.

Se nessuno ti segue su Nightscout, puoi mettere in pausa NSClient per risparmiare batteria. Oppure puoi configurarlo in modo che si connetta solo con il Wi-Fi e/o durante la ricarica.

* Come riconoscere una connessione instabile?

Apri la schermata di NSClient (**Configurazione** > **Comunicazione** > **NSClientV3** > **Apri plugin**) e guarda lo **Stato** e il log. Finché si usa un websocket (sempre su **AAPSClient**; sul telefono principale quando **Consenti controllo client** è attivo o Nightscout è la sorgente glicemia), lo stato dovrebbe restare "connesso", con quasi nessun messaggio di riconnessione nel log. Senza websocket il telefono principale controlla Nightscout ogni 5 minuti. Se vedi molte riconnessioni, c'è un problema.

* Riavvio

Come primo passo, riavvia Nightscout e poi il telefono, per vedere se il problema è permanente.

Se il tuo Nightscout è su Heroku, puoi riavviarlo così: accedi a Heroku, clicca sul nome della tua app Nightscout, clicca sul menu "More", poi su "Restart all dynos".

Per gli altri host, segui la documentazione del tuo host.

* Problemi del telefono

Android può mettere il telefono in modalità di sospensione. Controlla che nelle opzioni di alimentazione del telefono ci sia un'eccezione per AAPS, che le permetta di restare sempre in esecuzione in background.

Controlla di nuovo NSClient in un posto con un buon segnale di rete.

Prova con un altro telefono.

* Nightscout

Se il tuo sito è su Azure, molte persone hanno notato meno problemi di connessione dopo il passaggio a Heroku.

Per aggirare i problemi di connessione su Azure, nelle impostazioni dell'applicazione imposta il protocollo HTTP su 2.0 e attiva Websockets

    {admonition} Il controllo remoto ha bisogno dei websocket
    :class: important
    I websocket sono **obbligatori** per il controllo remoto da **AAPSClient**, su entrambi i telefoni. Il telefono principale ne usa uno solo quando **Consenti controllo client** è attivo. Se la connessione websocket cade spesso, il controllo remoto non funziona. La sincronizzazione dei dati funziona ancora, ma più lentamente. Il tuo host di Nightscout deve supportare i websocket.

* Nessun valore di glicemia da Nightscout

Se **AAPS** si connette correttamente a Nightscout ma la glicemia viene mostrata come N/A: controlla che in **Configurazione** → **Sorgente Glicemia** sia selezionato **BG NSClient**. Solo in questo caso **AAPS** prende la glicemia da Nightscout.

(troubleshooting-nsclient-full-sync-nothing)=

* La Sincronizzazione completa non carica nulla, o solo il cibo

La **Sincronizzazione completa** prende solo i dati che un master **AAPS** ha scritto su Nightscout (vedi [Cosa prende il master da Nightscout](#client-master-control-hardened-mode)). Se non trova dati di questo tipo, il log di NSClient dice "*No records of an AAPS master found, only food is taken*" (nessun record di un master AAPS trovato, viene preso solo il cibo). Succede quando i tuoi dati sono stati scritti da altre app, o tramite la vecchia API v1 di Nightscout. Per prendere tutto quello che c'è in Nightscout, metti un file vuoto chiamato `full_sync_all` (senza estensione) nella sottocartella `extra` della tua cartella AAPS (di solito `AAPS/extra`) e avvia di nuovo la **Sincronizzazione completa**. **AAPS** usa il file solo per questa Sincronizzazione completa e poi lo elimina.

* Se ricevi ancora un errore...

Controlla le dimensioni del tuo database in MongoDB (o con il plugin per le dimensioni del database in Nightscout). Se usi il piano gratuito di MongoDB, 496 MB significa che è pieno e va ripulito. [Segui queste istruzioni di Nightscout per controllare la dimensione del database e cancellare i dati](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Prima di cancellare i dati dal database, se non l'hai già fatto, valuta di donare i tuoi dati AAPS al progetto Open Humans (per la ricerca). Le istruzioni sono nella [pagina di configurazione di OpenHumans](../SupportingAaps/OpenHumans.md).