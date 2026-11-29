# Tidepool

Tidepool è uno strumento di terze parti che raccoglie i dati di glicemia, insulina e carboidrati (e le note che aggiungi ai tuoi trattamenti) e si può usare per analizzarli e condividerli con il tuo team di cura. Dalla versione 3.2 di AAPS si può usare al posto di Nightscout per soddisfare una parte dell'Obiettivo 1. Può anche essere usato insieme a Nightscout come piattaforma di report alternativa, che si integra bene con l'ambiente clinico. Può essere l'opzione giusta per i bambini che usano AAPS e vogliono le funzioni di monitoraggio e controllo remoto di Nightscout, ma con una piattaforma di report che il loro team medico conosce meglio.

È importante capire che Tidepool serve solo per i report. NON è un'app per seguire i dati in tempo reale. Se hai bisogno di follower oltre al telefono principale con AAPS, devi configurare anche Nightscout.

Nota: l'organizzazione Tidepool ha portato sul mercato, con l'approvazione FDA, il prodotto iOS Loop. Questo lavoro non ha nulla a che fare con la loro piattaforma di report o con AAPS.


## Passaggio 1 - Crea un account Tidepool

- Vai su [tidepool.org](https://www.tidepool.org/)

- Seleziona “Personal Sign Up” o “Sign Up”

- Crea email e password e annotale

- Seleziona “Personal Account” e clicca su “Continue”

- Compila la sezione con i dati del paziente e accetta i termini di utilizzo

- Verifica il tuo indirizzo email seguendo le istruzioni che ricevi via email


## Passaggio 2 - Collega AAPS a Tidepool

- Apri il **menu** (☰) in alto a sinistra nella schermata principale e seleziona "**Configurazione**"

- Apri la categoria "**Comunicazione**" e attiva "**Tidepool**":

![Attiva Tidepool](../images/v4/Tidepool/tidepool_enable.png)

- Tocca "**Apri plugin**" sotto Tidepool, poi tocca l'icona **Login** (una freccia che entra in una porta) in alto a destra

- Si apre una finestra del browser sulla pagina di accesso di Tidepool. Accedi con l'email e la password che hai creato nel Passaggio 1 qui sopra:

![Pagina di accesso di Tidepool](../images/v4/Tidepool/tidepool_login.png)

- Dopo un accesso riuscito il browser si chiude e la schermata di Tidepool mostra lo stato "**Connesso**"; il registro sotto documenta i caricamenti dei dati. Se l'accesso non riesce, controlla che le credenziali siano corrette e di aver verificato il tuo indirizzo email con Tidepool.

![Tidepool connesso](../images/v4/Tidepool/tidepool_status.png)

- Nelle "**Impostazioni**" del plugin Tidepool apri "**Impostazioni connessione**". Per impostazione predefinita "**Usa le impostazioni di connessione Nightscout**" è attivo, quindi Tidepool carica i dati alle stesse condizioni che hai impostato per Nightscout. Disattivalo se vuoi condizioni separate per Tidepool, per esempio per caricare su Tidepool solo con il Wi-Fi e durante la ricarica, mentre Nightscout usa anche i dati mobili.

![Impostazioni connessione con Usa le impostazioni di connessione Nightscout attivo](../images/v4/Tidepool/tidepool_connection_settings.png) ![Impostazioni connessione separate per Tidepool](../images/v4/Tidepool/tidepool_connection_settings_separate.png)

Per altri aiuti su come usare i tuoi dati dopo averli caricati su Tidepool, visita: [https://www.tidepool.org/viewing-your-data](https://www.tidepool.org/viewing-your-data)

(tidepool-menu)=
## I pulsanti di Tidepool

In alto a destra nella schermata di Tidepool:

- L'icona **Login** o **Esci**: serve a connettersi o a disconnettersi dal tuo account Tidepool. Se ne vede solo una: **Login** quando hai fatto il logout, **Esci** quando hai fatto l'accesso. **AAPS** ti chiede conferma prima di farti uscire.
- L'icona a forma di ingranaggio: le impostazioni di Tidepool.

I pulsanti in basso nella schermata di Tidepool:

- "**Carica adesso**": carica subito i nuovi dati, senza aspettare il prossimo caricamento automatico.
- "**Sincronizzazione completa**": carica di nuovo tutti i dati salvati in **AAPS**.
- "**Elimina tutti i dati**": elimina **tutti** i dati che **AAPS** ha caricato nel tuo account Tidepool. Non si può annullare. Usalo solo per rimuovere dati sbagliati o duplicati, poi esegui "**Sincronizzazione completa**" per caricare di nuovo i tuoi dati.
- "**Cancella log**": svuota il registro mostrato nella schermata di Tidepool.

![La schermata di Tidepool e i suoi pulsanti](../images/v4/Tidepool/tidepool_menu.png)

In Tidepool, i dati caricati da **AAPS** 4 compaiono con il nome del dispositivo **AAPS**. Se usavi Tidepool con una versione precedente, vedi [Cosa è cambiato in AAPS v4](#v4changes-tidepool). 
