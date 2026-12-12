(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Risoluzione problemi di NSClient

NSClient ha bisogno di una comunicazione stabile con Nightscout. Una connessione instabile causa errori di sincronizzazione e un alto consumo di dati.

Se nessuno ti segue su Nightscout, puoi mettere in pausa NSClient per risparmiare batteria. Oppure puoi configurarlo in modo che si connetta solo con il Wi-Fi e/o durante la ricarica.

* Come riconoscere una connessione instabile?

Apri la schermata di NSClient (**Configurazione** > **Comunicazione** > **NSClientV3** > **Apri plugin**) e guarda lo **Stato** e il log. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Se vedi molte riconnessioni, c'è un problema.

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
    I websocket sono **obbligatori** per il controllo remoto da **AAPSClient**, su entrambi i telefoni. The main phone uses one only while **Allow client control** is on. Se la connessione websocket cade spesso, il controllo remoto non funziona. La sincronizzazione dei dati funziona ancora, ma più lentamente. Il tuo host di Nightscout deve supportare i websocket.

* Nessun valore di glicemia da Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Se ricevi ancora un errore...

Controlla le dimensioni del tuo database in MongoDB (o con il plugin per le dimensioni del database in Nightscout). Se usi il piano gratuito di MongoDB, 496 MB significa che è pieno e va ripulito. [Segui queste istruzioni di Nightscout per controllare la dimensione del database e cancellare i dati](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Prima di cancellare i dati dal database, se non l'hai già fatto, valuta di donare i tuoi dati AAPS al progetto Open Humans (per la ricerca). Le istruzioni sono nella [pagina di configurazione di OpenHumans](../SupportingAaps/OpenHumans.md).