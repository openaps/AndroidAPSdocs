# Micro Medtronic

Il driver non funziona con i modelli più recenti, compresi tutti i modelli che finiscono con G (530G, serie 600 [630G, 640G, 670G], serie 700 [770G, 780G], ecc.).

Queste combinazioni di modello e firmware sono compatibili:

- 512/712 (qualsiasi versione del firmware)
- 515/715 (qualsiasi versione del firmware)
- 522/722 (qualsiasi versione del firmware)
- 523/723 (firmware 2.4A o precedente)
- 554/754 versione EU (firmware 2.6A o precedente)
- 554/754 versione Canada (firmware 2.7A o precedente)

Per sapere come controllare il firmware dei micro, consulta la [documentazione di OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Gear%20Up/pump.html#how-to-check-pump-firmware-check-for-absence-of-pc-connect) o [LoopDocs](https://loopkit.github.io/loopdocs/build/step3/#medtronic-pump-firmware).

    {contents} Indice
    :depth: 1
    :local: true

## Funzioni del micro con AAPS

* Richiede un dispositivo compatibile con RileyLink per comunicare con **AAPS**.
* Gestione automatica di ora legale e fuso orario.

## Requisiti hardware e software

- **Telefono:** il driver Medtronic dovrebbe funzionare con qualsiasi telefono Android che supporti le connessioni Bluetooth. **IMPORTANTE: le implementazioni del Bluetooth variano da un produttore di telefoni all'altro, quindi il comportamento può cambiare da modello a modello. Per esempio, alcuni telefoni gestiscono in modo diverso l'attivazione e la disattivazione del Bluetooth. Questo può peggiorare l'esperienza d'uso quando AAPS deve riconnettersi al tuo dispositivo di tipo Rileylink.**
- **Dispositivo compatibile con RileyLink:** i telefoni Android non possono comunicare con i micro Medtronic senza un dispositivo separato che gestisca la comunicazione. Questo dispositivo si collega al tuo telefono via Bluetooth e al tuo micro con una connessione radio compatibile. Il primo dispositivo di questo tipo si chiamava Rileylink, ma ora sono disponibili diverse altre opzioni, che possono offrire funzioni in più.
    
    - Rileylink disponibile su [getrileylink.org](https://getrileylink.org/product/rileylink916)
    - Orangelink disponibile su [getrileylink.org](https://getrileylink.org/product/orangelink)
    - Emalink (disponibile in più modelli) disponibile su [github.com](https://github.com/sks01/EmaLink)
    - Gnarl (richiede un po' di bricolage in più): i dettagli sono su [github.com](https://github.com/ecc1/gnarl)

Una tabella di confronto dei vari dispositivi compatibili con Rileylink è su [getrileylink.org](https://getrileylink.org/rileylink-compatible-hardware-comparison-chart)

(MedtronicPump-configuration-of-the-pump)=

## Configurazione del micro

Sul micro vanno fatte queste impostazioni, perché AAPS possa inviare i comandi da remoto. Per ogni impostazione, tra parentesi sono indicati i passaggi da fare su un Medtronic 715. I passaggi esatti possono cambiare in base al tipo di micro e/o alla versione del firmware.

- **Attiva la modalità remota sul micro** (sul micro premi Act e vai a Utilities -> Remote Options, seleziona On e, nella schermata successiva, scegli Add ID e aggiungi un ID qualsiasi, per esempio 111111). Nell'elenco dei Remote ID deve esserci almeno un ID, altrimenti il micro non accetta la comunicazione remota.
- **Imposta la basale massima** (sul micro premi Act e vai a Basal e poi seleziona Max Basal Rate). Per esempio, se imposti questo valore a quattro volte la tua velocità basale standard massima, è consentita una velocità basale temporanea del 400%. Il valore massimo consentito dal micro è 34,9 unità all'ora.
- **Imposta il bolo massimo** (sul micro premi Act e vai a Bolus e poi seleziona Max Bolus). È il bolo più grande che il micro accetta. Il valore massimo consentito dal micro è 25.
- **Imposta il profilo su Standard**. (Sul micro premi Act e vai a Basal e poi a Select Patterns) Il micro ha bisogno di un solo profilo, perché AAPS gestisce i diversi profili sul tuo telefono. Non servono altri schemi.
- **Imposta il tipo di velocità basale temporanea** (sul micro premi Act e vai a Basal e poi a Temp Basal Type). Seleziona Assoluto (non Percento).

## Configurazione Medtronic di telefono/AAPS

- **Non accoppiare il dispositivo compatibile con RileyLink dal menu Bluetooth del telefono.** Se lo accoppi dal menu Bluetooth del telefono, AAPS non vedrà più il tuo dispositivo compatibile con Rileylink quando segui le istruzioni qui sotto.
- Disattiva la rotazione automatica dello schermo sul telefono. Su alcuni dispositivi la rotazione automatica dello schermo fa ripartire le sessioni Bluetooth, e questo causerebbe problemi al tuo micro Medtronic. 
- Ci sono due modi per configurare il tuo micro Medtronic in AAPS:

1. Usare la configurazione guidata in un'installazione nuova
2. In **Configurazione** > **Micro**, selezionando **Medtronic**
    
    ![Configurazione > Micro con il plugin Medtronic](../images/v4/Configuration/configuration_pump_list_3.png)
    
    Dopo averlo selezionato, la scheda **Medtronic** mostra due pulsanti, **Impostazioni** e **Apri plugin**:
    
    ![Il plugin Medtronic selezionato in Configurazione > Micro](../images/v4/Pumps/medtronic_enabled.png)
    
    **Impostazioni** apre le impostazioni del driver Medtronic:
    
    ![Impostazioni del driver Medtronic](../images/v4/Pumps/medtronic_settings.png)
    
    **Apri plugin** (oppure **Gestisci** > **Micro**) apre la schermata del micro Medtronic. Prima dell'accoppiamento del micro, si presenta così:
    
    ![Schermata del micro Medtronic prima dell'accoppiamento](../images/v4/Pumps/medtronic_pump_screen.png)

Quando configuri il micro Medtronic con la configurazione guidata, può succedere che problemi di Bluetooth ti impediscano di completare la configurazione (per esempio non riesci a connetterti al micro). Se succede, scegli il micro virtuale per completare la configurazione e poter risolvere il problema con l'opzione 2.

Quando configuri AAPS per funzionare con il tuo micro Medtronic, devi impostare queste voci in **Impostazioni** (vedi l'immagine delle impostazioni sopra):

- **Numero seriale micro**: è indicato sul retro del micro e inizia con SN. Inserisci solo le 6 cifre mostrate, senza lettere (per esempio 123456).
- **Tipo micro**: il modello di micro che usi (per esempio 522). 
- **Frequenza micro**: ci sono due opzioni, in base al Paese in cui il micro è stato distribuito. Se non sai quale opzione scegliere, controlla le [FAQ](#MedtronicPump-faq): 
    - per US & Canada, la frequenza usata è 916 MHz
    - per il resto del mondo (Worldwide), la frequenza usata è 868 MHz
- **Max basale su micro (U/h)**: deve corrispondere all'impostazione fatta sul micro (vedi Configurazione del micro sopra). Anche questa impostazione va scelta con cura, perché stabilisce quanta insulina basale AAPS può erogare. In pratica questo imposta la velocità basale temporanea massima. Per esempio, se imposti questo valore a quattro volte la tua velocità basale standard massima, è consentita una velocità basale temporanea del 400%. Il valore massimo consentito dal micro è 34,9 unità all'ora.
- **Max bolo su micro (U)** (in un'ora): deve corrispondere all'impostazione fatta sul micro (vedi Configurazione del micro sopra). Questa impostazione va valutata con attenzione, perché stabilisce quanto grande può essere un bolo impostato da AAPS.
- **Ritardo prima che il bolo sia avviato (s)**: il numero di secondi che passano, dopo che un bolo è stato richiesto, prima che il comando sia davvero inviato al micro. Questo intervallo ti permette di annullare il bolo se il comando è stato inviato per errore. Un bolo avviato da AAPS non si può annullare. L'unico modo per annullare un bolo già iniziato è sospendere il micro a mano e poi riprenderlo.
- **Codifica Medtronic**: decide dove viene fatta la codifica Medtronic (hardware o software). È preferibile scegliere la codifica hardware (cioè eseguita dal dispositivo compatibile con Rileylink), perché così vengono inviati meno dati. Scegliere la codifica software (cioè eseguita da AAPS) può aiutare se vedi disconnessioni frequenti. Questa impostazione viene ignorata se sui dispositivi Rileylink hai la versione firmware 0.x.
- **Tipo batteria (Power view)**: per calcolare bene il livello residuo della batteria, devi selezionare il tipo di batteria AAA che usi. Se scegli un valore diverso da Simple view, AAPS mostra la percentuale di batteria residua calcolata e i volt. Sono disponibili queste opzioni:
    
    - Non selezionato (Simple view)
    - Alcalina (Extended view)
    - Litio (Extended view)
    - NiZn (Extended view)
    - NiMH (Extended view)
- **Usa scansione**: attiva la scansione Bluetooth prima di connettersi ai tuoi dispositivi compatibili con Rileylink. Questo dovrebbe rendere più affidabile la connessione al dispositivo.

- **Mostra livello batteria riportato da OrangeLink/EmaLink/DiaLink**: questa funzione è supportata solo dai dispositivi link più recenti, come EmaLink o OrangeLink. Il valore è mostrato come **Batteria RileyLink** nella schermata del micro Medtronic.
- **Imposta basali temporanee neutre**: di solito i micro Medtronic emettono un bip ogni ora quando è attiva una velocità basale temporanea. Attivare questa opzione può ridurre il numero di bip: interrompe una basale temporanea al cambio d'ora, così il bip viene soppresso.

(pairing-your-rileylink-compatible-device)=

### Accoppiare il tuo dispositivo compatibile con RileyLink

Il tuo dispositivo compatibile con RileyLink si accoppia dalla schermata del micro Medtronic, non dal menu Bluetooth del telefono:

- Apri la schermata del micro (**Gestisci** > **Micro**, oppure **Apri plugin** sulla scheda Medtronic in **Configurazione** > **Micro**).
- Tocca **Associa RileyLink**. **AAPS** cerca i dispositivi compatibili con RileyLink nelle vicinanze.
- Tocca il tuo dispositivo nell'elenco. Quando compare **RileyLink accoppiato con successo**, tocca **OK**.

## Schermata del micro Medtronic

Per aprire la schermata del micro Medtronic, vai a **Gestisci** > **Micro**. La schermata del micro mostra lo stato attuale del micro e alcune azioni specifiche di Medtronic (vedi l'immagine della schermata del micro sopra).

- **Stato RileyLink**: lo stato attuale della connessione tra il tuo telefono e il dispositivo compatibile con Rileylink. Dovrebbe essere sempre Connesso. Qualsiasi altro stato può richiedere un tuo intervento. 
- **Batteria RileyLink**: il livello attuale della batteria del tuo dispositivo EmaLink o OrangeLink. Viene mostrato solo se in Impostazioni Medtronic è attivo **Mostra livello batteria riportato da OrangeLink/EmaLink/DiaLink**.
- **Stato micro**: lo stato attuale della connessione con il micro. Poiché il micro non è connesso di continuo, di solito mostra l'icona di sospensione. Ci sono diversi altri stati possibili, per esempio "Waking Up" quando AAPS prova a inviare un comando, oppure altri comandi del micro come "Ottieni ora", "Imposta TBR", ecc.
- **Batteria**: mostra lo stato della batteria in base al valore scelto in **Tipo batteria (Power view)** nelle impostazioni Medtronic.
- **Ultima connessione**: quanto tempo fa è avvenuta l'ultima connessione riuscita con il micro.
- **Ultimo bolo**: quanto tempo fa è stato erogato l'ultimo bolo riuscito.
- **Velocità basale originale**: è la velocità basale di base che il micro eroga a quest'ora, secondo il Profilo attivo.
- **Basale temporanea**: la basale temporanea in corso di erogazione, che può essere anche 0 unità all'ora.
- **Serbatoio**: quanta insulina c'è nel serbatoio (aggiornato almeno ogni ora).
- **Errori**: la stringa di errore, se c'è un problema (di solito compare se c'è un errore di configurazione).

In fondo alla schermata ci sono questi pulsanti:

- **Aggiorna** serve ad aggiornare lo stato attuale del micro. Usalo solo se la connessione è stata persa per un periodo prolungato, perché richiede un aggiornamento completo dei dati (recupero dello storico, lettura/impostazione dell'ora, lettura del profilo, stato della batteria, ecc.).
- **Accoppia RileyLink**: trova e accoppia il tuo dispositivo compatibile con RileyLink (vedi [sopra](#pairing-your-rileylink-compatible-device)).
- **Storico micro**: mostra lo storico del micro (vedi [sotto](#MedtronicPump-pump-history)).
- **Statistiche RL**: mostra le statistiche RL (vedi [sotto](#MedtronicPump-rl-status-rileylink-status)).
- **Risveglio e Sintonizzazione** e **Reset RileyLink**: vedi [Azioni](#medtronic-actions) sotto.
- **Cancella blocco bolo**: compare solo per poco tempo dopo un bolo, mentre **AAPS** aspetta che il micro finisca di erogarlo. Toccandolo, questa attesa termina.

(MedtronicPump-pump-history)=

## Storico del micro

![Schermata dello storico del micro con i pulsanti dei filtri](../images/Medtronic03.png)

Lo storico del micro viene recuperato ogni 5 minuti e salvato sul telefono. Viene salvato solo lo storico delle ultime 24 ore. Così puoi vedere comodamente il comportamento del micro, se ti serve. Vengono salvate solo le voci rilevanti per AAPS, non le funzioni di configurazione che non servono.

Tocca **Storico micro** nella schermata del micro per aprirlo. Per impostazione predefinita è selezionato **All**. Tocca uno dei pulsanti filtro in alto (per esempio **Boli**, **Basali** o **Allarmi**) per vedere solo un tipo di voce.

(MedtronicPump-rl-status-rileylink-status)=

## Stato RL (Stato RileyLink)

![Stato RileyLink - Impostazioni](../images/Medtronic04.png) ![Stato RileyLink - Storico](../images/Medtronic05.png)

La finestra Stato RL ha due schede:

- **Impostazioni**: mostra le impostazioni del dispositivo compatibile con RileyLink: Configured Address, Connected Device, Connection Status, Connection Error e le versioni del firmware RileyLink. Device Type è sempre Medtronic Pump, Model è il tuo modello, Serial number è il numero seriale configurato, Pump Frequency indica la frequenza che usi, Last Frequency è l'ultima frequenza usata.
- **Storico**: mostra lo storico delle comunicazioni. Le voci con RileyLink mostrano i cambi di stato di RileyLink, quelle con Medtronic mostrano i comandi inviati al micro.

(medtronic-actions)=

## Azioni

Quando usi il driver Medtronic, nella schermata del micro (**Gestisci** > **Micro**) sono disponibili due azioni in più:

- **Risveglio e Sintonizzazione** - Se AAPS non si connette al tuo micro da molto tempo (dovrebbe connettersi ogni 5 minuti), puoi forzare una Sintonizzazione. Questo prova a contattare il tuo micro cercando in tutte le frequenze radio che il micro può usare. Se una connessione riesce, la frequenza che ha funzionato viene impostata come predefinita. Mentre la sintonizzazione è in corso, lo stato RileyLink nella schermata del micro lo indica. Se la sintonizzazione fallisce (per esempio perché il micro era fuori portata), **AAPS** riprova da solo circa ogni 10 minuti.
- **Reset RileyLink** - Se reimposti il tuo dispositivo compatibile con RileyLink, potresti dover usare questa azione per riconfigurarlo (frequenza, tipo di frequenza, codifica).

## Note importanti

### Serve particolare attenzione nella configurazione di NS

AAPS usa il numero seriale per la sincronizzazione, e il numero seriale viene esposto a NS. Chi conosce il numero seriale di un vecchio micro Medtronic può usarlo per controllare il micro a distanza. Perciò proteggi con cura il tuo sito NS, per evitare che il numero seriale del tuo micro venga divulgato. Vedi https://nightscout.github.io/nightscout/security/

### Utenti di OpenAPS

Chi usa OpenAPS deve sapere che AAPS con Medtronic funziona in modo completamente diverso da OpenAPS. Con AAPS il modo principale di interagire con il micro è tramite il telefono. Nell'uso normale, probabilmente userai il menu del micro solo per cambiare il serbatoio. È molto diverso da OpenAPS, dove di solito almeno una parte del bolo viene erogata con i pulsanti del bolo rapido. Se il micro viene usato per erogare un bolo a mano, possono esserci problemi nel caso in cui AAPS provi a erogarne uno nello stesso momento. Ci sono controlli che cercano di evitare problemi in questi casi, ma è meglio evitare la situazione quando possibile.

### Registrazione (log)

Per risolvere problemi di funzionamento del micro Medtronic, tocca l'icona del menu in alto a sinistra, poi seleziona Manutenzione e Impostazioni log. Per risolvere qualsiasi problema con Medtronic, controlla Pump, PumpComm e PumpBTComm.

### CGM Medtronic

Il CGM Medtronic al momento NON è supportato.

### Uso manuale del micro

Evita di fare boli o TBR a mano sul micro. Tutti questi comandi vanno inviati da AAPS. Se usi comandi manuali, tra un comando e l'altro devono passare almeno 3 minuti, per ridurre il rischio di problemi.

### Cambi di fuso orario e ora legale (DST) o viaggi con il micro Medtronic e AAPS

AAPS rileva da solo i cambi di fuso orario e aggiorna l'ora del micro quando il tuo telefono passa al nuovo orario.

Viaggiando verso est aggiungi ore all'ora attuale (per es. da GMT+0 a GMT+2); questo non causa problemi perché non c'è sovrapposizione (per es. non si può avere due volte la stessa ora). Viaggiando verso ovest, invece, possono esserci problemi, perché di fatto torni indietro nel tempo, e questo può causare dati IOB errati.

Gli sviluppatori conoscono i problemi che si verificano viaggiando verso ovest e stanno lavorando a una possibile soluzione. Vedi https://github.com/andyrozman/RileyLinkAAPS/issues/145 per maggiori dettagli. Per ora tieni presente che questo problema può verificarsi, e controlla con attenzione quando cambi fuso orario.

### GNARL è un dispositivo pienamente compatibile con Rileylink?

Il codice GNARL supporta completamente tutte le funzioni usate dal driver Medtronic in AAPS, quindi è pienamente compatibile. Ricorda che richiede un lavoro in più: devi procurarti l'hardware compatibile e poi caricare il codice GNARL sul dispositivo.

**Nota dell'autore:** il software GNARL è ancora sperimentale e poco testato, quindi non va considerato sicuro come un RileyLink.

(MedtronicPump-faq)=

## Domande frequenti (FAQ)

(MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)=

### Cosa fare se perdo la connessione con RileyLink e/o con il micro?

Ci sono diverse opzioni da provare per risolvere i problemi di connessione.

- Tocca **Risveglio e Sintonizzazione** nella schermata del micro (**Gestisci** > **Micro**) come descritto sopra.
- Disattiva il Bluetooth sul telefono, aspetta 10 secondi e poi riattivalo. Questo costringe il dispositivo Rileylink a riconnettersi al telefono.
- Reimposta il dispositivo Rileylink. Poi devi toccare **Reset RileyLink** nella schermata del micro (**Gestisci** > **Micro**).
- Altri utenti hanno scoperto che questi passaggi ripristinano la connessione quando gli altri metodi non funzionano: 
    1. Riavvia il telefono
    2. *Mentre* il telefono si riavvia, riavvia il dispositivo Rileylink
    3. Apri AAPS e lascia che la connessione si ripristini

### Come capire quale frequenza usa il mio micro

![Modello del micro](../images/Medtronic06.png)

Sul retro del micro trovi una riga con il numero del modello e un codice speciale di 3 lettere. Le prime due lettere indicano il tipo di frequenza, l'ultima indica il colore. Questi sono i valori possibili per la frequenza:

- NA - Nord America (nella selezione della frequenza devi scegliere "US & Canada (916 MHz)")
- CA - Canada (nella selezione della frequenza devi scegliere "US & Canada (916 MHz)")
- WW - Worldwide (nella selezione della frequenza devi scegliere "Worldwide (868 MHz)")

(MedtronicPump-pump-unreachable)=

### Come risolvere l'errore "pump unreachable"

Alcuni micro Medtronic segnalano l'errore "pump unreachable" dopo un aggiornamento di **AAPS**. Per risolverlo, cambia il tipo di codifica:

1. Vai a **Configurazione** > **Micro** e tocca **Impostazioni** sulla scheda **Medtronic**.
2. Imposta **Codifica Medtronic** su **Hardware 4b6b Encoding**.

## Dove trovare aiuto

Il driver Medtronic è sviluppato dalla comunità su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione pertinente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** nel canale *#AAPS* su [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra le [segnalazioni esistenti](https://github.com/nightscout/AndroidAPS/issues); se la tua non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS** e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).