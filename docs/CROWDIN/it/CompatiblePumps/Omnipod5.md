(omnipod5)=
# Omnipod 5

Queste istruzioni spiegano come usare i pod **Omnipod 5** con **AAPS**.

```{admonition} In development
:class: warning
Il driver Omnipod 5 è in fase di sviluppo. Non fa ancora parte di una versione rilasciata di **AAPS** e funziona solo nelle build di test. Le schermate e i passaggi di questa pagina possono ancora cambiare prima del rilascio.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Come AAPS usa Omnipod 5

Il driver Omnipod 5 funziona quasi come il [driver Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** si collega al pod tramite il Bluetooth del telefono. Non serve un RileyLink o un altro dispositivo ponte.
- **AAPS** si collega solo per inviare un comando (per esempio un bolo o una **TBR**) o per leggere lo stato del pod, e si disconnette subito dopo.
- **AAPS** controlla il pod come un normale micro: imposta le velocità basali, le **TBR**, i boli e gli **SMB**. La modalità automatica del pod non viene mai usata.
- Le dosi e i limiti sono gli stessi di DASH: boli con passi di 0,05 U, velocità basali con passi di 0,05 U/h (minimo 0,05 U/h), **TBR** fino a 30 U/h per un massimo di 12 ore.
- I boli estesi non sono supportati.

La differenza principale rispetto a DASH è il **certificato personale**. **AAPS** ne ha bisogno per l'accoppiamento con un pod Omnipod 5. Lo ottieni una sola volta, prima di attivare il tuo primo pod, accedendo con il tuo account GitHub (vedi [Ottenere il certificato Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Requisiti

- Pod Omnipod 5.
- Un telefono Android compatibile con Bluetooth Low Energy (vedi [Telefoni](../Getting-Started/Phones.md)).
- Una build di **AAPS** che contiene il driver Omnipod 5.
- Un [account GitHub](#omnipod5-github-account) con un indirizzo e-mail verificato, creato da almeno 7 giorni.
- Una connessione internet sul telefono la prima volta che attivi un pod.
- Un [monitor continuo del glucosio (CGM)](../Getting-Started/CompatiblesCgms.md) supportato, collegato ad **AAPS** come al solito.

### La sicurezza prima di tutto

Non collegare **AAPS** a un pod per la prima volta se non hai:

1. Pod di scorta (3 o più).
2. Insulina di scorta e materiale per le iniezioni.
3. Un controller o un'app Omnipod 5 funzionante, nel caso **AAPS** non funzioni.

### Il pod comunica solo con AAPS

Il dispositivo che attiva un pod è l'unico che può controllarlo. Dopo che **AAPS** ha attivato un pod, non puoi usare il tuo controller o la tua app Omnipod 5 con quel pod. Tieni comunque il controller o l'app, come riserva per il pod successivo.

### Il pod continua a erogare insulina anche senza AAPS

All'attivazione, **AAPS** programma sul pod le velocità basali del tuo [**Profilo**](../SettingUpAaps/YourAapsProfile.md) attivo. Le **TBR** impostate da **AAPS** durano per un tempo limitato. Se il telefono perde il contatto con il pod, alla fine della **TBR** il pod torna a queste velocità basali.

### Limiti del profilo

Valgono gli stessi limiti di DASH:

- I profili di **AAPS** supportano solo velocità basali che iniziano all'ora piena. Una velocità che inizia alle 09:30 deve essere spostata alle 09:00 o alle 10:00.
- Velocità basali di 0 U/h non sono supportate in un **Profilo**. Usa invece una **TBR** a zero, **Disconnetti micro** o **Sospendi loop**.

(omnipod5-select)=
## Selezionare Omnipod 5 in AAPS

1. Apri il **menu** (☰) nell'angolo in alto a sinistra della schermata principale e seleziona **Configurazione**.
2. Tocca **Micro** e seleziona **Omnipod 5** (*"Integrazione del micro Omnipod 5."*).
3. La scheda **Omnipod 5** ora mostra due pulsanti:
   - **Impostazioni** apre le [impostazioni di Omnipod 5](#omnipod5-settings).
   - **Apri plugin** apre la [schermata del micro Omnipod 5](#omnipod5-pump-screen).

![Il plugin Omnipod 5 selezionato in Configurazione > Micro](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## La schermata del micro Omnipod 5

Aprila con **Gestisci** > **Micro**, oppure con **Apri plugin** sulla scheda **Omnipod 5**. Qui attivi e disattivi i pod, aggiorni lo stato del pod e guardi lo storico del pod.

Senza un pod attivo, il campo **Stato pod** mostra **Nessun pod attivo** e compare il pulsante **Attiva pod**:

![La schermata del micro Omnipod 5 senza un pod attivo](../images/v4/Pumps/omnipod5_pump_screen.png)

Con un pod attivo, la schermata mostra le informazioni del pod e il pulsante **Disattiva pod**:

![La schermata del micro Omnipod 5 con un pod attivo](../images/v4/Pumps/omnipod5_pump_screen_active.png)

I campi e i pulsanti sono gli stessi della schermata del micro DASH: vedi [Campi](#omnipod-dash-tab) e l'elenco dei pulsanti subito sotto. Alcune note:

- **Stato erogazione** compare solo nelle build in modalità engineering.
- **Serbatoio** mostra *Oltre 50,00 U rimaste* finché nel pod non restano meno di 50 unità. Poi mostra la quantità esatta.
- Dopo un guasto del pod, il campo **Notifica PDM** mostra il guasto come l'avrebbe mostrato l'app Omnipod 5, per esempio *Occlusione rilevata*, *Insulina del pod esaurita*, *Pod scaduto*, *Pod spento* o *Errore pod*.
- Non c'è un pulsante per sospendere il pod. Per fermare l'erogazione di insulina per un po' di tempo, imposta una **TBR** a zero.

L'icona **Impostazioni** (ingranaggio) in alto a destra apre le [impostazioni di Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Ottenere il certificato Omnipod 5

**AAPS** ha bisogno di un certificato personale per l'accoppiamento con i pod Omnipod 5. Lo ottieni una sola volta, accedendo con GitHub. Dopo, puoi attivare nuovi pod anche senza connessione internet.

Non devi avviare tu questo passaggio: quando premi **Attiva pod** e non c'è ancora un certificato installato, **AAPS** apre prima la schermata **Importa certificato**.

(omnipod5-github-account)=
### Il tuo account GitHub

Usa l'account GitHub che usi per creare **AAPS**. L'account deve:

- avere un **indirizzo e-mail verificato**: devi aver cliccato il link di conferma che GitHub ti ha inviato,
- essere stato creato da almeno **7 giorni**.

Se non hai ancora un account GitHub, vedi [Creare AAPS](../SettingUpAaps/BuildingAaps.md). Crealo almeno una settimana prima di quando pensi di iniziare con Omnipod 5.

### Passi

1. Assicurati che il telefono sia connesso a internet. Apri la schermata del micro Omnipod 5 e premi **Attiva pod**.

   Se non c'è connessione internet, **AAPS** mostra *Impossibile connettersi. Serve una connessione internet per ottenere il tuo certificato Omnipod 5.* Connetti il telefono a internet e premi **Riprova**.

   ![La schermata Importa certificato senza connessione internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Si apre la schermata **Importa certificato** e carica la pagina **Connect O5 to AAPS**. Leggila e premi **Sign in with GitHub** (accedi con GitHub).

   I tuoi dati di accesso a GitHub servono solo per questo passaggio. **AAPS** non li salva.

   ![La pagina Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Si apre la pagina di accesso di GitHub: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager è il servizio che rilascia il tuo certificato. Inserisci il tuo nome utente GitHub o il tuo indirizzo e-mail e la password, e premi **Sign in** (accedi).

   ![La pagina di accesso di GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Se usi l'autenticazione a due fattori su GitHub, conferma l'accesso come fai di solito. Per esempio, apri l'app GitHub Mobile e inserisci le cifre mostrate sul telefono.

   ![La pagina di autenticazione a due fattori di GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Per un momento compare *You are being redirected to the authorized application* (stai per essere reindirizzato all'applicazione autorizzata). Aspetta: non devi toccare il link.

   ![La pagina di reindirizzamento](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** mostra *Certificato Omnipod 5 importato* e la procedura guidata di attivazione si apre al passaggio **Riempi pod**. Continua con [Attiva pod](#omnipod5-activate-pod), passaggio 2.

GitHub ti invia un'e-mail per dirti che un'applicazione di terze parti (*OSAID Keymanager*) con ambito *user:email* è stata autorizzata per il tuo account. È normale: il servizio legge solo il tuo indirizzo e-mail per controllare il tuo account.

![L'e-mail di GitHub dopo l'accesso](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Il certificato viene salvato criptato sul telefono. Non fa parte delle impostazioni esportate. Dopo una reinstallazione di **AAPS** o su un nuovo telefono, **AAPS** ti chiede di accedere di nuovo con GitHub la prossima volta che premi **Attiva pod**. In quel momento assicurati che il telefono abbia una connessione internet.
```

(omnipod5-activate-pod)=
## Attiva pod

1. Apri la schermata del micro Omnipod 5 (**Gestisci** > **Micro**) e premi **Attiva pod**.

   La prima volta, **AAPS** ti chiede prima di [ottenere il certificato](#omnipod5-certificate).

   Se non hai mai attivato un **Profilo** in **AAPS**, la procedura mostra prima il passo **Profilo richiesto**: seleziona il profilo da applicare all'attivazione e continua.

2. Al passaggio **Riempi pod**, riempi un nuovo pod con insulina sufficiente per 3 giorni, **almeno 80 unità**. Ascolta i due bip del pod: significano che è stato riempito il minimo di 80 unità. Svuota completamente la siringa di riempimento, anche dopo i due bip. Non togliere ancora il cappuccio dell'ago del pod.

   ***NOTA:** il caricamento (priming) del pod usa circa 3-10 unità. Tienilo presente quando calcoli l'insulina che ti serve per 3 giorni.*

   Tieni il nuovo pod vicino al telefono e premi **Avanti**.

   ![Il passaggio Riempi pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Se in **AAPS** usi più di un'insulina, viene mostrato il passo **Seleziona Insulina**. **Sarà attivato** mostra l'insulina che **AAPS** userà. Se hai riempito il pod con un'insulina diversa, premi **Cambia** e selezionala. Quando l'attivazione è finita, **AAPS** applica un **Cambio profilo** con questa insulina. Premi **Avanti**.

   ![Il passo Seleziona Insulina](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. Nel passo **Inizializza pod**, **AAPS** si accoppia con il nuovo pod e lo riempie. Senti un clic e poi una serie di tic mentre il pod esegue il caricamento. Quando ha finito, compare il pulsante **Avanti**. Premi **Avanti**.

   ![Il passaggio Inizializza pod durante l'accoppiamento](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Il passaggio Inizializza pod quando è finito](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Se compare un errore come *Scansione fallita* o *Trovati troppi pod*, premi **Riprova**. Con *Trovati troppi pod*, allontanati prima dagli altri pod che aspettano di essere attivati.

5. Se gestisci la rotazione dei siti del micro in **AAPS** (**Gestisci la rotazione del sito del micro** nelle impostazioni di [Rotazione del Sito](#Aapsscreens-site-rotation)), viene mostrato il passo **Posizione del sito**. Tocca sul disegno del corpo il punto dove metterai il pod e premi **Avanti**, oppure premi **Salta**.

   ![Il passo Posizione del sito](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Prepara il sito di infusione: lavati le mani, pulisci la pelle con acqua e sapone o con una salvietta imbevuta di alcol, e lasciala asciugare completamente.

   Al passaggio **Collega pod**, togli il cappuccio dell'ago del pod. Se la cannula o qualcos'altro sporge dal pod, **FERMATI**: premi **Annulla** e ricomincia con un nuovo pod. Se tutto sembra normale, togli la pellicola dell'adesivo e attacca il pod nel sito scelto. Premi **Avanti**.

   ![Il passaggio Collega pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Una finestra ti chiede di confermare: *Quando premi OK, la cannula verrà inserita.* **Premi OK solo quando il pod è attaccato al tuo corpo.**

   ![La conferma prima dell'inserimento della cannula](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. Nel passo **Inserisci cannula**, **AAPS** imposta la tua programmazione basale e il pod inserisce la cannula. Può durare 1-2 minuti. Quando la cannula è stata inserita, compare il pulsante **Avanti**. Premi **Avanti**.

   ***NOTA:** pizzicare la pelle vicino al pod prima dell'inserimento della cannula aiuta la cannula a entrare bene.*

   ![Il passaggio Inserisci cannula in corso](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Il passaggio Inserisci cannula quando è finito](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Viene mostrato il passo **Pod attivato**. Controlla che la cannula sia stata inserita correttamente. Cambia il pod se pensi che non lo sia. Premi **Termina**.

   ![Il passaggio Pod attivato](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. La schermata del micro ora mostra il tuo pod attivo, con **Stato pod** *In esecuzione*. **Attiva pod** viene sostituito da **Disattiva pod**: devi disattivare il pod attivo prima di poterne attivare uno nuovo.

    ***NOTA:** esporta le impostazioni dopo ogni attivazione di un pod e copia il file in un posto sicuro fuori dal telefono (vedi [Esporta impostazioni](../Maintenance/ExportImportSettings.md)).*

Se un'attivazione si è fermata dopo il caricamento del pod, premendo **Attiva pod** si continua dal passaggio **Collega pod**.

(omnipod5-daily-use)=
## Disattivazione, avvisi e storico del pod

Funzionano come con DASH:

- [Disattiva pod](#omnipod-dash-deactivate-pod), e [Scartare un pod](#omnipod-dash-discard-pod) quando il pod non risponde più.
- [Riprendere l'erogazione dell'insulina](#omnipod-dash-resuming-insulin-delivery) quando l'erogazione è rimasta sospesa dopo un **Cambio profilo**.
- [Silenziare gli avvisi del pod](#omnipod-dash-silencing-pod-alerts) per gli avvisi di scadenza e di serbatoio basso.
- [Vedere lo storico del pod](#omnipod-dash-view-pod-history), compresi i piccoli boli di *Correzione basale* che il driver invia da solo.

Un pod scade 72 ore dopo l'attivazione (**Scadenza pod**). Continua a erogare insulina per altre 8 ore di tolleranza e si ferma alla **Fine definitiva pod**, 80 ore dopo l'attivazione.

(omnipod5-settings)=
## Impostazioni di Omnipod 5

Aprile con l'icona **Impostazioni** (ingranaggio) nella schermata del micro Omnipod 5, oppure con **Impostazioni** sulla scheda **Omnipod 5** in **Configurazione** > **Micro**.

Le impostazioni sono le stesse di DASH, in tre sezioni:

- [BIP di conferma](#omnipod-dash-settings): i bip del pod per bolo, basale, **SMB** e **TBR**.
- **Avvisi**: il promemoria di scadenza, l'avviso di scadenza e l'avviso di serbatoio basso. Se le cambi mentre un pod è attivo, **AAPS** invia al pod le nuove impostazioni degli avvisi.
- **Notifiche**: se **AAPS** emette un suono quando non è sicuro che una **TBR**, un **SMB** o un bolo sia stato erogato, e quando l'erogazione è sospesa.

Non c'è una sezione **Impostazioni avanzate**: il Bonding Bluetooth non è disponibile per Omnipod 5.

(omnipod5-troubleshooting)=
## Risoluzione problemi

La maggior parte dei problemi è la stessa di DASH: vedi [Risoluzione problemi](#omnipod-dash-troubleshooting) e [Risoluzione problemi Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). I problemi seguenti sono specifici di Omnipod 5.

### Problemi con il certificato

- *Impossibile connettersi. Serve una connessione internet per ottenere il tuo certificato Omnipod 5.*: connetti il telefono a internet e premi **Riprova**.
- L'accesso a GitHub viene rifiutato: controlla che l'indirizzo e-mail del tuo account GitHub sia verificato e che l'account sia stato creato da almeno 7 giorni.
- *Errore durante l'importazione del certificato* o *Impossibile importare il certificato. Per favore riprova.*: torna alla schermata del micro e premi di nuovo **Attiva pod**.
- *Il WebView di questo dispositivo non supporta il collegamento per il certificato.*: aggiorna **Android System WebView** dal Google Play Store e riprova.

### Comandi incerti

Se il telefono perde il contatto con il pod mentre invia un comando, **AAPS** può non essere sicuro che il comando sia stato eseguito. Allora mostra una notifica, per esempio *Impossibile verificare se il bolo SMB (0,55 U) ha avuto successo. Aggiorna lo stato pod per confermare o negare questo comando.*

Premi **Aggiorna** nella schermata del micro Omnipod 5 quando il pod è a portata. Finché il comando incerto non è confermato o negato, **AAPS** non invia nuovi boli o nuove **TBR** (*Una dose precedente non è stata confermata dal pod, quindi non ne è stata inviata una nuova.*).

### Guasti del pod

Quando un pod si guasta, smette di erogare insulina ed emette bip. **AAPS** mostra una notifica con il codice del guasto. Il campo **Notifica PDM** nella schermata del micro ti dice cosa è successo, come farebbe l'app Omnipod 5, per esempio *Occlusione rilevata. Insulin delivery stopped. Change Pod now. Controlla la glicemia.*

Controlla la tua glicemia, poi [disattiva il pod](#omnipod-dash-deactivate-pod) e attivane uno nuovo. Un pod guasto non può essere riutilizzato.

(omnipod5-help)=
## Dove trovare aiuto

Il driver Omnipod 5 è creato da volontari. Leggi prima questa pagina e la [pagina Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Poi chiedi nel canale *#AAPS* su **Discord** ([link di invito](https://discord.gg/4fQUWHZ4Mw)) oppure vedi [Dove posso trovare aiuto?](../GettingHelp/WhereCanIGetHelp.md). Segnala i bug su [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) con i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).
