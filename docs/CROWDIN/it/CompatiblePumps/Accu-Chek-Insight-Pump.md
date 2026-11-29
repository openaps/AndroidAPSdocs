# Accu-Chek Insight

**Questo software è parte di una soluzione fai da te (DIY) di pancreas artificiale e non è un prodotto, ma richiede che TU legga, impari e capisca il sistema, incluso come usarlo. Non è qualcosa che gestisce il diabete al posto tuo, ma ti permette di migliorare il tuo diabete e la tua qualità di vita, se sei disposto a dedicarci il tempo necessario. Non avere fretta, concediti il tempo per imparare. Tu solo sei responsabile di quello che ne fai.**

```{admonition} Accu-Chek Insight sta per essere ritirato :class: note

Roche si ritira dal mercato dei micro per insulina per concentrare la sua offerta sul diabete sul CGM Accu-Chek SmartGuide. Ha comunicato la fine delle vendite dei micro Accu-Chek Combo e Accu-Chek Insight; anche la micropompa Accu-Chek Solo, l'ultima rimasta, viene dismessa (ultime consegne in Germania a fine 2025). Il cambiamento avviene per regioni, a partire dalla Germania, e ci si aspetta che seguano gli altri mercati europei. Il supporto per l'Insight è già indicato come terminato (vedi [Micro non più in vendita](./Future-possible-Pump-Drivers.md)). Se usi questo micro, pianifica per tempo il passaggio a un micro supportato.

    <br />```{note}
    Prima che **AAPS** avesse un driver nativo per l'Insight, l'Insight veniva controllato con l'app separata [SightRemote](https://github.com/TebbeUbben/SightRemote). SightRemote non serve più e non viene più mantenuta: se ce l'hai ancora installata da allora, disinstallala e usa una versione attuale di **AAPS**.
    

```{contents} Indice :depth: 1 :local: true

    <br />## Cosa può fare il micro con AAPS
    
    * Comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza un dispositivo di comunicazione aggiuntivo.
    * Gestione automatica di ora legale e fuso orario.
    
    ## Requisiti hardware e software
    
    * Un micro Roche Accu-Chek Insight (qualsiasi firmware, funzionano tutti)
    
    Nota: AAPS scrive i dati sempre nel **primo profilo basale del micro**.
    
    * Un telefono Android con Android 12 o più recente (vedi [Telefoni](../Getting-Started/Phones.md))
    * L'app AAPS installata sul telefono
    
    ## Configurazione
    
    * Il micro Insight deve essere connesso a un solo dispositivo alla volta. Se hai usato in precedenza il telecomando Insight (glucometro), devi rimuovere il glucometro dall'elenco dei dispositivi accoppiati del micro: **Menu** > **Settings** > **Communication** > **Remove device**.
    
       ![Schermata di rimozione del glucometro Insight](../images/Insight_RemoveMeter.png)
    
    * In [Configurazione > Micro](#Config-Builder-pump) seleziona la scheda **Accu-Chek Insight**. Può essere attivo un solo micro alla volta.
    
       ![Configurazione > Micro con il plugin Accu-Chek Insight](../images/v4/Configuration/configuration_pump_list_1.png)
    
       Dopo la selezione, la scheda **Accu-Chek Insight** mostra due pulsanti, **Impostazioni** e **Apri plugin**:
    
       ![Il plugin Accu-Chek Insight selezionato in Configurazione > Micro](../images/v4/Pumps/accu_chek_insight_enabled.png)
    
       **Impostazioni** apre le impostazioni del driver Accu-Chek Insight (vedi [Impostazioni in AAPS](#Accu-Chek-Insight-Pump-settings-in-aaps)).
    
       **Apri plugin** (oppure **Gestisci → Micro**) apre la schermata del micro Accu-Chek Insight. Prima dell'accoppiamento ha questo aspetto:
    
       ![Schermata del micro Accu-Chek Insight prima dell'accoppiamento](../images/v4/Pumps/accu_chek_insight_pump_screen.png)
    
    (accu-chek-insight-pairing)=
    ### Accoppiamento
    
    * Nella schermata del micro tocca **Accoppiamento Insight**. Si apre la procedura guidata di accoppiamento, che cerca i dispositivi Bluetooth vicini (in alto nell'immagine qui sotto).
    * Sul micro Insight vai su **Menu** > **Settings** > **Communication** > **Add Device**. Il micro mostra questa schermata (in basso nell'immagine qui sotto) con il numero di serie del micro.
    
       ![Schermata di accoppiamento Insight 1](../images/Insight_Pairing1.png)
    
    * Sul telefono tocca il numero di serie del micro nell'elenco dei dispositivi Bluetooth. Se Android ti chiede di confermare l'accoppiamento, tocca **Associa**.
    
       ![Schermata di accoppiamento Insight 2](../images/Insight_Pairing2.png)
    
    * Il micro e il telefono mostrano entrambi un codice. Controlla che i codici siano uguali sui due dispositivi. Conferma sul micro e tocca **Sì** sul telefono. (Tocca **No** se i codici non coincidono.)
    
       ![Schermata di accoppiamento Insight 3](../images/Insight_Pairing3.png)
    
    * Il telefono mostra **Accoppiamento completato**. Tocca **Esci** per tornare alla schermata del micro.
    
       ![Schermata di accoppiamento Insight 4](../images/Insight_Pairing4.png)
    
    * Per controllare che sia tutto a posto, guarda la schermata del micro (**Gestisci → Micro**). Dopo l'accoppiamento mostra le informazioni sul micro, come **Numero seriale**, **Data di produzione**, **Versione Release software** e **Indirizzo bluetooth**.
    
       ![Schermata delle informazioni di accoppiamento Insight](../images/Insight_PairingInformation.png)
    
       ```{admonition} Schermata meno recente
       :class: note
       Tranne la parte alta della prima immagine, le schermate di accoppiamento qui sopra vengono da una versione precedente di **AAPS** e in **AAPS** 4 possono avere un aspetto diverso.
       ```
    
    * Per rimuovere l'accoppiamento, tocca **Disaccoppia** nella schermata del micro e conferma **Resettare le informazioni di accoppiamento?**. Il pulsante **Accoppiamento Insight** compare di nuovo.
    
    Nota: tra il micro e il telefono non c'è una connessione permanente. **AAPS** si connette solo quando serve (per esempio per impostare una basale temporanea, fare un bolo o leggere lo storico del micro). Altrimenti le batterie del telefono e del micro si scaricherebbero troppo in fretta.
    
    (Accu-Chek-Insight-Pump-settings-in-aaps)=
    ## Impostazioni in AAPS
    
    Apri le impostazioni con **Impostazioni** sulla scheda **Accu-Chek Insight** in **Configurazione** > **Micro**, oppure con l'icona a forma di ingranaggio in alto a destra nella schermata del micro.
    
    ![Impostazioni del driver Accu-Chek Insight](../images/v4/Pumps/accu_chek_insight_settings.png)
    
    Nelle impostazioni Insight di **AAPS** puoi attivare queste opzioni:
    
    * **Registra cambi serbatoio**: registra automaticamente un cambio della cartuccia di insulina quando cambi la cartuccia nel micro.
    
    * **Registra cambi catetere**: aggiunge una nota al database di **AAPS** quando esegui sul micro il programma "riempimento del catetere".
    
    * **Registra cambi posizione**: aggiunge una nota al database di **AAPS** quando esegui sul micro il programma "riempimento della cannula". **Nota: un cambio di posizione azzera anche Autosens.**
    
    * **Registra cambi batteria**: registra un cambio batteria quando metti una batteria nuova nel micro.
    
    * **Registra cambi modalità operativa**: aggiunge una nota al database di **AAPS** ogni volta che avvii, fermi o metti in pausa il micro.
    
    * **Registra avvisi**: aggiunge una nota al database di **AAPS** ogni volta che il micro dà un avviso (tranne promemoria, annullamento del bolo e annullamento della TBR, che non vengono registrati).
    
    * **Abilita emulazione TBR**: il micro Insight può impostare basali temporanee (TBR) solo fino al 250%. Per aggirare questo limite, l'emulazione TBR dice al micro di erogare un bolo esteso per l'insulina in più, quando viene richiesta una TBR superiore al 250%.
    
      **Nota: usa un solo bolo esteso alla volta. Più boli estesi insieme possono causare errori.**
    
    * **Erogazione bolo manuale: disabilita vibrazioni**: impedisce al micro Insight di vibrare quando eroga un bolo manuale (o un bolo esteso). Disponibile solo con il firmware Insight 3.x.
    
    * **Erogazione bolo automatica: disabilita vibrazioni**: impedisce al micro Insight di vibrare quando eroga un bolo automatico (SMB o basale temporanea con emulazione TBR). Disponibile solo con il firmware Insight 3.x.
    
    * **Min. durata recupero [s]** e **Max. durata recupero [s]**: quanto tempo **AAPS** aspetta prima di riprovare dopo un tentativo di connessione fallito. Puoi scegliere da 0 a 20 secondi. Se hai problemi di connessione, scegli un tempo di attesa più lungo.
        <br><br>Esempio per min. durata recupero = 5 e max. durata recupero = 20
        <br><br>nessuna connessione -> attendi <b>5</b> sec.
          <br>  riprova -> nessuna connessione -> attendi <b>6</b> sec.
          <br>  riprova -> nessuna connessione -> attendi <b>7</b> sec.
          <br>  riprova -> nessuna connessione -> attendi <b>8</b> sec.
          <br>...
          <br>riprova -> nessuna connessione -> attendi <b>20</b> sec.
          <br>riprova -> nessuna connessione -> attendi <b>20</b> sec.
          <br>...
    
    * **Ritardo disconnessione [s]**: quanti secondi **AAPS** aspetta prima di disconnettersi dal micro dopo aver finito un'operazione. Puoi scegliere da 0 a 15 secondi. Il valore predefinito è 5 secondi.
    
    Per i periodi in cui il micro era fermo, **AAPS** registra una basale temporanea allo 0%.
    
    ### La schermata del micro
    
    La schermata del micro Accu-Chek Insight (**Gestisci → Micro**) mostra lo stato attuale del micro, per esempio **Stato**, **Ultima connessione**, **Modalità operativa**, **Batteria**, **Livello serbatoio**, le dosi giornaliere totali di oggi (**TDD da bolo**, **TDD da basale**), le basali e l'ultimo bolo. Dopo l'accoppiamento del micro ci sono questi pulsanti:
    
    * **Aggiorna**: aggiorna lo stato del micro.
    * **Abilita notifica di fine TBR (impostazione micro)** / **Disabilita notifica di fine TBR (impostazione micro)**: un micro Insight standard emette un allarme quando una TBR finisce. Questo pulsante attiva o disattiva quell'allarme senza bisogno del software di configurazione.
    * **Disaccoppia**: rimuove l'accoppiamento con il micro (vedi [Accoppiamento](#accu-chek-insight-pairing)).
    
    ![Schermata di stato Insight](../images/Insight_Status2.png)
    
    ```{admonition} Schermata meno recente
    :class: note
    La schermata qui sopra viene da una versione precedente di **AAPS**. In **AAPS** 4 la schermata del micro ha un aspetto diverso e ha anche un pulsante **Disaccoppia**.
    

## Impostazioni sul micro

Configura gli allarmi sul micro così:

* Menu > Settings > Device settings > Mode settings > Quiet > Signal > Sound
* Menu > Settings > Device settings > Mode settings > Quiet > Volume > 0 (remove all bars)
* Menu > Modes > Signal mode > Quiet

Così tutti gli allarmi del micro vengono silenziati e AAPS decide se un allarme è importante per te. Se AAPS non conferma un allarme, il volume aumenta (prima un segnale acustico, poi la vibrazione).

(Accu-Chek-Insight-Pump-vibration)=

### Vibrazione

A seconda della versione del firmware del tuo micro, l'Insight vibra brevemente a ogni erogazione di bolo (per esempio quando AAPS eroga un SMB o quando l'emulazione TBR eroga un bolo esteso).

* Firmware 1.x: nessuna vibrazione, è così per progetto.
* Firmware 2.x: la vibrazione non può essere disattivata.
* Firmware 3.x: AAPS eroga il bolo in silenzio.

La versione del firmware si trova nel menu.

## Sostituzione della batteria

Con il loop la batteria dell'Insight dura da 10 a 14 giorni, al massimo 20 giorni. L'utente che lo ha segnalato usa batterie al litio Energizer.

Il micro Insight ha una piccola batteria interna che tiene attive le funzioni essenziali, come l'orologio, mentre cambi la batteria removibile. Se il cambio della batteria dura troppo, questa batteria interna può scaricarsi, l'orologio si azzera e dopo aver inserito la batteria nuova ti viene chiesto di inserire di nuovo ora e data. In questo caso tutte le voci in AAPS precedenti al cambio batteria non vengono più incluse nei calcoli, perché l'ora corretta non può essere identificata in modo affidabile.

(Accu-Chek-Insight-Pump-insight-specific-errors)=

## Errori specifici di Insight

### Bolo esteso

Usa un solo bolo esteso alla volta: più boli estesi insieme possono causare errori.

### Timeout

A volte il micro Insight non risponde mentre **AAPS** stabilisce la connessione. **AAPS** mostra allora la notifica "Timeout durante la connessione - riavvia il bluetooth".

![Insight Reset Bluetooth](../images/Insight_ResetBT.png)

In questo caso spegni il Bluetooth sul micro E sul telefono per circa 10 secondi, poi riaccendilo.

## Fuso orario con Insight

Per informazioni sui viaggi attraverso fusi orari vedi la sezione [Viaggi attraverso fusi orari con i micro](#timezone-traveling-insight).

## Dove trovare aiuto

Il driver Insight è sviluppato dalla comunità su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione pertinente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** nel canale *#AAPS* su [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra le [segnalazioni esistenti](https://github.com/nightscout/AndroidAPS/issues); se la tua non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS** e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).