# Omnipod DASH

Queste istruzioni servono a configurare il micro **Omnipod DASH** **(NON Omnipod Eros)**. Il driver DASH è un modo ormai consolidato per fare loop con Omnipod.

```{contents} Table of contents
:depth: 1
:local: true
```

## Specifiche di Omnipod DASH

Caratteristiche principali di **Omnipod DASH** ("DASH"):

- I pod DASH si riconoscono dal **cappuccio blu dell'ago** (il vecchio pod EROS ha il cappuccio dell'ago trasparente). Per il resto, i pod sono identici per dimensioni fisiche.
- DASH non richiede un dispositivo ponte/link BLE (NESSUN RileyLink, OrangeLink o EmaLink necessario).
- La connessione Bluetooth di DASH viene usata solo quando si invia un comando (per esempio un bolo) e si disconnette subito dopo averlo inviato.
- **AAPS** aspetterà che il pod sia raggiungibile per inviare i comandi.
- All'attivazione del pod, **AAPS** troverà e si collegherà a un nuovo pod DASH.
- Distanza prevista dal telefono: 5-10 metri (può variare).

(omnipod-dash-constraints)=

## Limiti e problemi noti di Omnipod DASH con AAPS
- In generale si consiglia di usare **AAPS** su Android 14 o 16. Android 15 ha molti [problemi](https://github.com/nightscout/AndroidAPS/issues/3471) segnalati dalla comunità. Però, se usi Android 15, probabilmente dovrai attivare il **Bonding Bluetooth** (nella sezione **Impostazioni avanzate** delle [impostazioni Dash](#omnipod-dash-advanced-settings)) per attivare e usare i pod con successo; vedi [Risoluzione problemi](../GettingHelp/GeneralTroubleshooting.md) per maggiori informazioni sulle impostazioni di bonding.
- Il passaggio all'ora legale e i cambi di fuso orario non vengono applicati in automatico. Dopo un cambio di orario devi aggiornare il pod a mano: premi **Aggiorna** sulla schermata del micro DASH, poi premi **Imposta ora** (compare quando i fusi orari di pod e telefono sono diversi) oppure fai un **Cambio profilo** (vedi [Cambio di fuso orario per Omnipod Dash](#timezone-traveling-with-pumps)).
- Dash supporta solo velocità basali con passi di 0,05 U/h. Se provi a impostare la basale con passi di 0,01 nel tuo **profilo AAPS**, AAPS non darà nessun avviso, anche se il pod arrotonderà per eccesso la velocità a passi di 0,05. Se apri **Storico pod** sulla schermata del micro DASH, vedrai che è stata impostata una basale di 0,05. Questo significa anche che la velocità basale più bassa permessa da DASH in **AAPS** è 0,05 U/h.
- Il file delle impostazioni contiene la sessione attiva del pod. Esporta le impostazioni dopo ogni attivazione del pod e, prima di importare le impostazioni, vedi [Esportare e importare le impostazioni](#omnipod-dash-export-import).
- Quando imposti un nuovo profilo basale, DASH sospende l'erogazione prima di impostare il nuovo **Profilo** basale. Se c'è un'interruzione o un errore di comunicazione, l'erogazione può restare sospesa finché **AAPS** non imposta di nuovo il profilo basale (ogni 15 minuti) o finché non la riprendi manualmente. Per i dettagli vedi la sezione [Riprendere l'erogazione dell'insulina](#omnipod-dash-resuming-insulin-delivery).
- Se gli avvisi sono configurati e il pod sta per scadere, il pod continuerà a suonare finché non silenzi gli avvisi: per i dettagli vedi [Silenziare gli avvisi del pod](#omnipod-dash-silencing-pod-alerts).
- Ci sono vari problemi noti con il Bluetooth che possono causare difficoltà nell'attivazione del pod. Vedi [Risoluzione problemi Bluetooth](../GettingHelp/BluetoothTroubleshooting.md) per i problemi noti e le loro soluzioni.

(hardware-software-requirements)=

(omnipod-dash-hardware-software-requirements)=
## Requisiti hardware e software

- Omnipod DASH si riconosce dal cappuccio blu dell'ago.

![Pod Omnipod](../images/DASH_images/Omnipod_Pod.png)

- **Un telefono Android compatibile** con Bluetooth Low Energy (BLE) (per maggiori informazioni vedi [Telefoni](../Getting-Started/Phones.md)). Inoltre le informazioni seguenti ti aiutano a valutare altri punti importanti per attivare e usare con successo DASH su un telefono compatibile:
    -  Il driver Omnipod Dash di **AAPS** si collega al pod DASH tramite Bluetooth.  
      **AAPS** stabilisce automaticamente una nuova connessione Bluetooth con il pod ogni volta che deve inviare un comando (per esempio un bolo); dopo aver inviato il comando, la connessione Bluetooth viene subito chiusa.
       - **NOTA:**
         - La connessione Bluetooth può essere interrotta o disturbata da altri dispositivi Bluetooth collegati al telefono su cui gira **AAPS**, come gli auricolari, ecc. Dispositivi di questo tipo possono causare errori di connessione o problemi di attivazione del pod su alcuni modelli di telefono. È una buona idea guardare l'elenco delle [configurazioni hardware testate](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true) per conoscere quelle che funzionano, quando scegli il telefono per usare Omnipod DASH.
         - Ci sono vari problemi noti con il Bluetooth che possono causare difficoltà nell'attivazione del pod (vedi [Risoluzione problemi](#omnipod-dash-troubleshooting) per consigli su altri problemi Bluetooth), in particolare la sezione [Problemi legati al Bluetooth](#omnipod-dash-bluetooth-related-issues).
    - Il telefono deve avere **Android 12 o più recente**, con **AAPS** compilato e installato seguendo le istruzioni per [**creare l'APK**](../SettingUpAaps/BuildingAaps.md). Usa sempre l'ultima versione rilasciata.
- Un [**monitor continuo del glucosio (CGM)**](../Getting-Started/CompatiblesCgms.md) supportato

Le istruzioni qui sotto spiegano come attivare una nuova sessione del pod usando **AAPS**. Aspetta che il Pod attuale sia vicino alla scadenza, perché dovrai attivare un nuovo Pod con **AAPS**. Quando un pod è disattivato non può essere riutilizzato né riattivato: la disattivazione è definitiva.

## Prima di iniziare

Assicurati di aver letto e capito tutta questa guida, la sezione **Prima di iniziare** e anche **[Limiti e problemi noti di Omnipod e AAPS](#omnipod-dash-constraints)**, per non incappare in un problema già noto.

### **LA SICUREZZA PRIMA DI TUTTO**: **NON** collegare **AAPS** a un pod per la prima volta se non hai a disposizione tutte queste cose:
1. Pod di scorta (3 o più)
2. Insulina di scorta e materiale per le iniezioni (MDI)
3. Un PDM Omnipod funzionante (nel caso **AAPS** non funzioni)
4. Servono per forza telefoni supportati! (Vedi [Requisiti hardware e software](#hardware-software-requirements))
5. La versione corretta di AAPS, compilata e installata

### Il tuo PDM Omnipod Dash diventerà inutile dopo che il driver Dash di AAPS avrà attivato il tuo pod.
- Prima di usare **AAPS**, tu o chi si prende cura di te gestivate il pod con il PDM Omnipod (o, in alcune regioni, con un'app per telefono) per inviare i comandi a DASH (per esempio un bolo).
- DASH può gestire una sola connessione Bluetooth alla volta (per esempio PDM o telefono) per gestirlo e inviargli comandi.
- Il dispositivo che attiva con successo il pod è l'unico a cui è permesso comunicare con quel pod da quel momento in poi. Questo significa che, una volta attivato un DASH con il tuo telefono Android usando **AAPS**, **non potrai più usare il tuo PDM con quel pod!** Finché quel pod è attivo, il driver Dash di **AAPS** sul tuo telefono Android è il nuovo PDM del tuo pod.
- **NON buttare il tuo PDM!** Ti consigliamo di tenerlo come riserva e per le emergenze, per esempio quando perdi il telefono o **AAPS** non funziona correttamente.

### Il tuo pod **NON** smetterà di erogare insulina quando non è collegato ad AAPS.
All'attivazione, le velocità basali predefinite vengono programmate sul pod come definite nel [**Profilo**](../SettingUpAaps/YourAapsProfile.md) attivo in quel momento.  
Finché **AAPS** è in funzione, invia comandi di modifica della velocità basale che durano al massimo 120 minuti.  
Se per qualche motivo il pod non riceve nuovi comandi (per esempio perché la comunicazione si è persa per la distanza tra pod e telefono), il pod torna automaticamente alle velocità basali predefinite definite nel tuo [**Profilo**](../SettingUpAaps/YourAapsProfile.md).

### I Profili di AAPS non supportano intervalli di velocità basale di 30 minuti
Se sei nuovo con **AAPS** e stai impostando per la prima volta il tuo [**Profilo**](../SettingUpAaps/YourAapsProfile.md) basale, tieni presente che le velocità basali che iniziano a metà ora non sono supportate. Per esempio, sul tuo PDM Omnipod, se hai una velocità basale di 1,1 unità che inizia alle 09:30 e dura 2 ore, fino alle 11:30, non è possibile replicare esattamente questo **Profilo** basale in **AAPS**.  
Dovrai cambiare questa velocità basale di 1,1 unità in un intervallo di tempo tra le 9:00 e le 11:00, oppure tra le 10:00 e le 12:00. Anche se l'hardware DASH supporta incrementi di 30 minuti nel **Profilo** basale, **AAPS** NON supporta questa funzione.

### Le velocità basali del Profilo a 0 U/h NON sono supportate in AAPS
Anche se DASH supporta una velocità basale pari a zero, **AAPS** usa multipli della velocità basale del **Profilo** dell'utente per decidere le azioni automatiche; non può funzionare con una velocità basale a zero.  
Una velocità basale temporanea a zero si può ottenere invece con la funzione "Disconnetti micro", oppure combinando Disabilita loop/TBR oppure Sospendi loop/TBR.  
**NOTA:** la velocità basale più bassa permessa da DASH in **AAPS** è 0,05 U/h.

## Selezionare Dash in AAPS

Ci sono **due** modi per selezionare il driver Omnipod DASH in **AAPS**:

### Opzione 1: nuove installazioni

Quando installi **AAPS** per la prima volta, la **Configurazione guidata** ti accompagna tra le funzioni principali e i requisiti di installazione di **AAPS**. Quando arrivi al passo **Micro**, seleziona **Omnipod Dash**.

![Il passo Micro della configurazione guidata con Omnipod Dash](../images/setup-wizard/Wizard-Pump-Omnipod.png)

Se non sei ancora sicuro, per ora puoi selezionare **Micro virtuale** e selezionare **Omnipod Dash** più tardi, dopo aver configurato **AAPS** (vedi Opzione 2).

(omnipod-dash-option-2-config-builder)=
### Opzione 2: la schermata Configurazione

Su un'installazione esistente puoi selezionare il micro **Omnipod Dash** dalla schermata **Configurazione**:

1. Apri il **menu** (☰) nell'angolo in alto a sinistra della schermata principale e seleziona **Configurazione**.
2. Tocca **Micro** e seleziona il pulsante di opzione di **Omnipod Dash** (*"Pump integration for Omnipod Dash (the new, Bluetooth-enabled model with a blue needle cap)"*).

3. Dopo la selezione, la scheda **Omnipod Dash** mostra due pulsanti:
   - **Impostazioni** apre le [impostazioni Dash](#omnipod-dash-settings).
   - **Apri plugin** apre la [schermata del micro DASH](#omnipod-dash-tab).

   ![Il plugin Omnipod Dash attivato in Configurazione > Micro](../images/v4/Pumps/dash_enabled.png)

### Verifica della selezione del driver Omnipod

Per controllare che **Omnipod Dash** sia selezionato, apri **Gestisci** (navigazione in basso nella schermata principale) e tocca **Micro**. Si apre la schermata del micro DASH, come mostrato nella sezione successiva.

(omnipod-dash-tab)=

## La schermata del micro DASH

La schermata del micro DASH è il posto dove gestisci i tuoi pod: attivarli e disattivarli, aggiornare lo stato del pod, silenziare gli avvisi e guardare lo storico del pod. Aprila con **Gestisci** > **Micro**, oppure con **Apri plugin** nella scheda **Omnipod Dash** in **Configurazione** > **Micro**.

Questa è la schermata senza un pod attivo:

![La schermata del micro DASH senza un pod attivo](../images/v4/Pumps/dash_pump_screen.png)

E questa è la schermata con un pod attivo:

![La schermata del micro DASH con un pod attivo](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

L'icona **Impostazioni** (ingranaggio) nell'angolo in alto a destra apre le [impostazioni Dash](#omnipod-dash-settings).

***NOTA:** se un campo della schermata del micro mostra (incerto), premi **Aggiorna** per aggiornare lo stato del pod.*

### Campi

- **Indirizzo Bluetooth:** l'indirizzo Bluetooth del pod.

- **Qualità connessione:** quanto in modo affidabile **AAPS** si collega al pod, mostrata come *connessioni riuscite / tutti i tentativi di connessione :: percentuale di successo*, per esempio `412/420 :: 98.10 %`. Dopo più di 50 connessioni riuscite, il valore diventa giallo sotto il 90 % e rosso sotto il 70 %. Un valore basso indica un problema Bluetooth (vedi [Problemi legati al Bluetooth](#omnipod-dash-bluetooth-related-issues)).

- **Stato erogazione:** lo stato di erogazione grezzo riportato dal pod. Questo campo compare solo nelle build in modalità engineering.

- **ID univoco:** l'ID univoco che **AAPS** ha dato al pod durante l'attivazione.

- **Numero LOT:** il numero di lotto di produzione del pod.

- **Numero sequenza:** il numero di sequenza del pod.

- **Versione firmware:** le versioni del firmware e del Bluetooth del pod.

- **Ora nel pod:** l'ora attuale nel pod, con il suo fuso orario. Il testo diventa rosso quando il fuso orario del pod è diverso da quello del telefono, e giallo quando l'ora del pod è sfasata di più di 10 minuti.

- **Scadenza pod:** la data e l'ora in cui il pod scade (72 ore dopo l'attivazione). Il testo diventa giallo nelle ultime 4 ore prima di questo momento. Non diventa mai rosso, perché il pod continua a erogare insulina anche dopo.

- **Fine definitiva pod:** la fine del periodo di tolleranza del pod (8 ore dopo **Scadenza pod**, per una durata massima del pod di 80 ore). Il testo diventa giallo quando inizia il periodo di tolleranza (a **Scadenza pod**) e rosso nelle ultime 4 ore prima della fine definitiva. Durante il periodo di tolleranza mostra anche il tempo rimasto, per esempio *(17m remaining)*. Alla fine definitiva il pod smette di erogare insulina e va cambiato.

  ![Scadenza pod in giallo e Fine definitiva pod in rosso, meno di un'ora prima della fine definitiva](../images/v4/Pumps/dash_pump_screen_grace_period.png)

- **Stato pod:** lo stato del pod: **Nessun pod attivo**, **Configurazione in corso**, **In esecuzione**, **Sospeso** oppure, dopo un guasto del pod, **ALARM**.

- **Ultima connessione:** quanto tempo fa **AAPS** ha comunicato per l'ultima volta con il pod.

  - *Pochi istanti fa*: meno di 10 secondi fa.

  - *Meno di un minuto fa*: tra 10 e 60 secondi fa.

  - *XX minuti fa*: più di 1 minuto fa (e *X ore e XX minuti fa* dopo un'ora).

- **Ultimo bolo:** la quantità dell'ultimo bolo inviato al pod e quanto tempo fa è stato erogato. Un bolo non confermato è segnato con (incerto).

- **Velocità basale originale:** la velocità basale programmata per l'ora attuale nel tuo **Profilo** basale.

- **Velocità basale temporanea:** la basale temporanea (TBR) in corso, con l'ora di inizio e la durata. Questo campo compare solo mentre è in corso una TBR.

- **Serbatoio:** mostra *Oltre 50 U rimaste* quando nel serbatoio restano più di 50 unità. Sotto le 50 unità viene mostrata la quantità esatta. Il valore diventa rosso sotto le 20 unità.

- **Totale erogato:** la quantità totale di insulina erogata dal serbatoio. Include l'insulina usata per il riempimento.

- **Avvisi pod attivi:** gli avvisi attualmente attivi sul pod, per esempio *Il pod scadrà presto* o *Livello serbatoio basso*.

- **Errori:** il guasto del pod, se il pod si è guastato, mostrato in rosso come *Guasto pod:* seguito dal codice e dal nome del guasto, per esempio *Pod Fault: 020 ALARM_OCCLUDED*. Controlla lo [Storico pod](#omnipod-dash-view-pod-history) e i file di log per gli errori passati e per informazioni più dettagliate. Vedi [Guasti del pod](#omnipod-dash-pod-failures).

- **Notifica PDM:** compare solo dopo un guasto del pod. Mostra il guasto nel modo in cui lo mostrerebbe il PDM Omnipod: un titolo (per esempio *Occlusione rilevata*, *Serbatoio vuoto* o *Pod Scaduto*), cosa è successo (per esempio *Insulin delivery stopped. Change Pod now.*) e un codice *Ref:*.

### Pulsanti

I pulsanti in fondo alla schermata del micro cambiano in base allo stato del pod. Vengono mostrati solo i pulsanti che hanno senso in quel momento.

- **Aggiorna:** chiede al pod il suo stato attuale.
  - *Usalo per aggiornare lo stato del pod e per eliminare i campi che mostrano (incerto).*
  - *Per maggiori informazioni vedi la sezione [Risoluzione problemi](#omnipod-dash-troubleshooting) più avanti.*

- **Silenzia avvisi:** ferma i bip di avviso del pod (per esempio per la scadenza del pod o il serbatoio quasi vuoto). Compare solo quando il pod ha un avviso attivo. Vedi [Silenziare gli avvisi del pod](#omnipod-dash-silencing-pod-alerts).

- **Riprendi erogazione:** riprende l'erogazione di insulina su un pod sospeso. Compare solo quando l'erogazione è sospesa. Vedi [Riprendere l'erogazione dell'insulina](#omnipod-dash-resuming-insulin-delivery).
  - *Non c'è un pulsante **Sospendi**. Per fermare l'erogazione di insulina per un po', usa **Disconnetti micro** dalla [modalità di esecuzione](#AapsScreens-loop-status) nella schermata principale (tocca il cerchio della glicemia): vedi [Disconnettere il micro](#pumps-cannulas-disconnecting).*

- **Imposta ora:** porta il pod al fuso orario del tuo telefono, inviando di nuovo il tuo **Profilo** basale. Compare solo quando il fuso orario del pod è diverso da quello del tuo telefono.

- [**Attiva pod**](#omnipod-dash-activate-pod): riempie e attiva un nuovo pod. Compare quando non c'è nessun pod attivo.

- [**Disattiva pod**](#omnipod-dash-deactivate-pod): disattiva il pod attivo. Compare appena un pod viene accoppiato con **AAPS**, anche quando un'attivazione si è interrotta a metà (per esempio perché il pod si è guastato durante l'attivazione). **AAPS** ti chiede di confermare prima di disattivare il pod.

- **Esegui BIP di prova:** fa suonare al pod un singolo bip di prova.

- [**Storico pod**](#omnipod-dash-view-pod-history): mostra lo storico delle attività del pod attivo.

- **Scarta pod:** rimuove da **AAPS** un pod non completato. Compare solo quando l'attivazione di un pod si è interrotta a metà. **AAPS** ti chiede di confermare. Dopo lo scarto, **AAPS** non può più comunicare con quel pod: toglilo dal corpo.

(omnipod-dash-activate-pod)=

## Attiva pod

1. Apri la schermata del micro DASH (**Gestisci** > **Micro**) e premi **Attiva pod**. Si apre la procedura guidata di attivazione.

   ![Activate_Pod_2](../images/DASH_images/Activate_Pod/Activate_Pod_2.png)

   Se non hai mai attivato un **Profilo** in **AAPS**, la procedura mostra prima il passo **Profilo richiesto**: seleziona il profilo da applicare all'attivazione e continua.

2. Viene mostrato il passo **Riempi pod**. Riempi un nuovo pod con insulina sufficiente per 3 giorni, **almeno 80 unità**. Ascolta due bip dal pod: significano che è stata inserita la quantità minima di 80 unità. Svuota completamente la siringa di riempimento, anche dopo aver sentito i due bip. Non togliere ancora il cappuccio dell'ago del pod.

   ***NOTA:** quando calcoli la quantità di insulina che ti serve per 3 giorni, ricorda che il riempimento del pod usa circa 3-10 unità.*

   ![Activate_Pod_3](../images/DASH_images/Activate_Pod/Activate_Pod_3.png)

   ![Activate_Pod_4](../images/DASH_images/Activate_Pod/Activate_Pod_4.jpg)

   Assicurati che il nuovo pod e il telefono con **AAPS** siano vicini tra loro e premi **Avanti**.

3. Se in **AAPS** usi più di un'insulina, viene mostrato il passo **Seleziona Insulina**. Mostra l'insulina **Attualmente attivo**. Se hai riempito il pod con un'insulina diversa, premi **Cambia** e selezionala. Quando l'attivazione è finita, **AAPS** applica un **Cambio profilo** con questa insulina. Premi **Avanti**.

   ![Il passo Seleziona Insulina](../images/v4/Pumps/dash_wizard_select_insulin.png)

4. Nel passo **Inizializza pod**, **AAPS** si accoppia con il nuovo pod e lo riempie. Senti un clic seguito da una serie di ticchettii mentre il pod fa il riempimento. Quando ha finito con successo, compare il pulsante **Avanti**. Premi **Avanti**.

   ![Activate_Pod_5](../images/DASH_images/Activate_Pod/Activate_Pod_5.jpg)    ![Activate_Pod_6](../images/DASH_images/Activate_Pod/Activate_Pod_6.jpg)

   ***NOTA**: se compare un messaggio di errore come _Scansione fallita_ o _'Could not find an available pod for activation'_ (può succedere), niente panico. Premi **Riprova**. Nella maggior parte dei casi l'attivazione poi continua con successo.*

   ![Activate_Pod_3](../images/DASH_images/Activate_pod_error.png)

   Se il pod si è guastato (per esempio perché il tempo di attivazione è stato superato), al posto di **Riprova** viene mostrato **Disattiva pod**. Usalo e ricomincia con un nuovo pod.

   Se premi **Annulla** prima che l'attivazione sia finita, **AAPS** ti chiede di confermare che vuoi uscire. Premi **OK** per uscire dalla procedura, oppure **Annulla** per restare.

   ![La conferma di uscita](../images/v4/Pumps/dash_wizard_exit_confirm.png)

5. Se gestisci la rotazione dei siti del micro in **AAPS** (**Gestisci la rotazione del sito del micro** nelle impostazioni di [Rotazione del Sito](#Aapsscreens-site-rotation)), viene mostrato il passo **Posizione del sito**. Seleziona sul disegno del corpo dove metterai il pod e premi **Avanti**, oppure premi **Salta**.

   ![Il passo Posizione del sito](../images/v4/Pumps/dash_wizard_site_location.png)

6. Poi prepara il sito di infusione per il nuovo pod. Lavati le mani per evitare ogni rischio di infezione. Pulisci il sito di infusione con acqua e sapone o con una salvietta imbevuta di alcol, e lascia asciugare completamente la pelle all'aria prima di continuare. Se l'adesivo ti irrita la pelle, valuta di usare una salvietta o uno spray barriera.

   Nel passo **Collega pod**, togli il cappuccio di plastica blu dell'ago del pod. Se la cannula o qualsiasi altra cosa esce dal pod, oppure il pod ha un aspetto insolito, **FERMATI**: premi **Annulla** e ricomincia con un nuovo pod. Se è tutto **OK**, togli la carta bianca dall'adesivo e attacca il pod al sito scelto sul tuo corpo.

   Quando hai finito, premi **Avanti**.

   ![Activate_Pod_8](../images/DASH_images/Activate_Pod/Activate_Pod_8.jpg)

7. Compare una finestra di conferma: *Quando premi OK, la cannula verrà inserita.* **Premi OK SOLO se sei pronto a inserire la cannula!**

   ![Activate_Pod_9](../images/DASH_images/Activate_Pod/Activate_Pod_9.jpg)

8. Nel passo **Inserisci cannula**, **AAPS** imposta la tua programmazione basale e il pod inserisce la cannula. Può richiedere un po' di tempo (1-2 minuti al massimo). **Sii paziente!**

   ***NOTA:** è buona pratica pizzicare la pelle vicino al punto di inserimento della cannula prima che la cannula venga inserita. Questo aiuta l'ago a entrare con dolcezza e riduce il rischio di occlusioni (blocchi).*

   ![Activate_Pod_10](../images/DASH_images/Activate_Pod/Activate_Pod_10.png)    ![Activate_Pod_11](../images/DASH_images/Activate_Pod/Activate_Pod_11.jpg)

9. Quando la cannula è stata inserita con successo, compare il pulsante **Avanti**. Premi **Avanti**.

   ![Activate_Pod_12](../images/DASH_images/Activate_Pod/Activate_Pod_12.jpg)

10. Viene mostrato il passo **Pod attivato**. Controlla che la cannula sia stata inserita correttamente e cambia il pod se pensi che non lo sia.

    Premi **Termina**.

    Congratulazioni! Hai ora avviato una nuova sessione del pod.

    ![Activate_Pod_13](../images/DASH_images/Activate_Pod/Activate_Pod_13.jpg)

11. Sei tornato alla schermata del micro DASH. Ora mostra le informazioni del tuo pod attivo, tra cui la velocità basale attuale, il livello del serbatoio, l'insulina erogata, gli errori e gli avvisi del pod. **Attiva pod** viene sostituito da **Disattiva pod**: non puoi attivare un altro pod senza prima disattivare il pod attivo.

    ***NOTA:** per maggiori dettagli sulle informazioni mostrate, vedi [La schermata del micro DASH](#omnipod-dash-tab).*

    ![Activate_Pod_15](../images/DASH_images/Activate_Pod/Activate_Pod_15.jpg)

    ***NOTA:** è buona pratica esportare le impostazioni DOPO aver attivato il pod. Esporta le impostazioni dopo ogni cambio di pod e una volta al mese. Copia il file di impostazioni esportato su un cloud (per esempio Google Drive) o in un altro posto fuori dal telefono, nel caso perdessi il telefono (vedi [**Esporta impostazioni**](../Maintenance/ExportImportSettings.md)).*

Se una precedente attivazione si è interrotta dopo il riempimento del pod, premendo **Attiva pod** si continua dal passo **Collega pod**.

(omnipod-dash-deactivate-pod)=

## Disattiva pod

In condizioni normali un pod dura tre giorni (72 ore), più un periodo di tolleranza di 8 ore dopo l'avviso di scadenza del pod: 80 ore in totale.

Per disattivare un pod (perché è scaduto o perché si è guastato):

1. Apri la schermata del micro DASH (**Gestisci** > **Micro**) e premi **Disattiva pod**.

   ![Il pulsante Disattiva pod sulla schermata del micro DASH](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

2. Nel passo **Disattiva pod**, premi **Avanti**. Una finestra chiede *Un pod disattivato non può essere riutilizzato. Disattivare questo pod adesso?* Premi **OK** per iniziare a disattivare il pod, oppure **Annulla** per tenerlo. La disattivazione sospende tutta l'erogazione di insulina e non si può annullare.

   ![Deactivate_Pod_3](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_3.jpg)

   ![La conferma prima di disattivare il pod](../images/v4/Pumps/dash_deactivate_confirm.png)

3. Il passo **Disattivazione pod** viene mostrato mentre **AAPS** disattiva il pod. Il pod suona per confermare che la disattivazione è riuscita.

   ![Deactivate_Pod_4](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_4.jpg)

   ```{admonition} Older screenshot
   :class: note
   La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 la procedura mostra i progressi con una fila di puntini in alto, invece di una barra di avanzamento.
   ```

   Quando la disattivazione è finita con successo, compare il pulsante **Avanti**. Premi **Avanti**.

   ![Deactivate_Pod_5](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_5.jpg)

   Se la disattivazione fallisce, vengono mostrati un messaggio di errore e un pulsante **Scarta pod**. Prima di usarlo, vedi [Scartare un pod](#omnipod-dash-discard-pod) più sotto. Puoi anche premere **Annulla** e riprovare **Disattiva pod** più tardi.

4. Viene mostrato il passo **Pod disattivato**. Togli il pod dal corpo e premi **Termina**.

   ![Deactivate_Pod_6](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_6.jpg)

5. Sei tornato alla schermata del micro DASH. Controlla che il campo **Stato pod** mostri **Nessun pod attivo** e che il pulsante **Attiva pod** sia di nuovo visibile.

   ![La schermata del micro DASH con Nessun pod attivo](../images/DASH_images/Enable_Dash/Enable_Dash_4.jpg)

(omnipod-dash-discard-pod)=

### Scartare un pod

Scarta un pod solo quando tutta la comunicazione con lui continua a fallire. Se **AAPS** riesce ancora a comunicare con il pod, usa invece **Disattiva pod**.

- **AAPS** ti chiede di confermare prima di scartare il pod.
- Dopo, **AAPS** non può più comunicare con quel pod.
- **L'erogazione di insulina NON è stata sospesa**, perché il pod non è stato disattivato correttamente. **Togli il pod dal corpo!**
- Il passo **Pod scartato** conferma che lo stato del pod è stato scartato. Premi **Termina**. Ora puoi attivare un nuovo pod.

(omnipod-dash-silencing-pod-alerts)=

## Silenziare gli avvisi del pod

Questa sezione spiega come fermare i bip del pod quando si avvicina alla fine della sua vita. Quando iniziano questi bip dipende dalle impostazioni di **Avvisi** (vedi [Impostazioni Dash](#omnipod-dash-settings)):

- **Promemoria orario prima della scadenza (72 ore):** quante ore prima della scadenza delle 72 ore il pod inizia a suonare.
- **Allarme orario prima dello spegnimento (80 ore):** quante ore prima dello spegnimento delle 80 ore il pod suona di nuovo.

La durata massima di un pod è 80 ore (3 giorni e 8 ore). Tuttavia, il produttore del pod consiglia di non superare le 72 ore (3 giorni).

***NOTA**: il pulsante **Silenzia avvisi** compare sulla schermata del micro DASH solo quando il pod ha un avviso attivo, per esempio scadenza del pod o serbatoio quasi vuoto. Se il pulsante **Silenzia avvisi** non compare ma senti il pod suonare, premi **Aggiorna**.*

1. Quando si raggiunge l'ora del promemoria, il pod suona per dirti che scadrà presto e che devi cambiarlo. Sulla schermata del micro DASH, il campo **Scadenza pod (1)** mostra l'ora esatta in cui il pod scade (72 ore dopo l'attivazione). Il testo diventa giallo 4 ore prima di quel momento. Dopo, **Fine definitiva pod** diventa giallo e mostra il tempo rimasto prima che il pod smetta di erogare insulina. Il campo **Avvisi pod attivi (2)** mostra **Il pod scadrà presto** e compare il pulsante **Silenzia avvisi (3)**.

   ![ACK_alerts_1](../images/DASH_images/ACK_Alerts/ACK_ALERTS_1.png)

2. Premi **Silenzia avvisi**. **AAPS** invia al pod il comando per fermare i bip di scadenza.

   ![ACK_alerts_2](../images/DASH_images/ACK_Alerts/ACK_ALERTS_2.png)

   ```{admonition} Older screenshot
   :class: note
   La schermata qui sopra è di una versione precedente di **AAPS**, in cui questa schermata era la scheda **DASH**. In **AAPS** 4 il pulsante **Silenzia avvisi** è sulla schermata del micro DASH (**Gestisci** > **Micro**).
   ```

3. Quando gli avvisi sono stati silenziati, l'avviso non compare più nel campo **Avvisi pod attivi**, il pulsante **Silenzia avvisi** sparisce e il pod smette di suonare per la scadenza.

   ![ACK_alerts_3](../images/DASH_images/ACK_Alerts/ACK_ALERTS_3.png)

   ```{admonition} Older screenshot
   :class: note
   La schermata qui sopra è di una versione precedente di **AAPS**, che mostrava una finestra di conferma. In **AAPS** 4 il risultato lo confermi sulla schermata del micro DASH: l'avviso non c'è più nel campo **Avvisi pod attivi**.
   ```

   Se il comando fallisce, **AAPS** mostra una finestra di avvertimento che inizia con *Impossibile silenziare gli avvisi*. Premi **Aggiorna** e riprova.

L'avviso di serbatoio quasi vuoto funziona allo stesso modo. Quando l'insulina rimasta nel pod scende al **Numero di unità** impostato nelle impostazioni di **Avvisi**, il pod suona. Il campo **Serbatoio** mostra la quantità rimasta, il campo **Avvisi pod attivi** mostra **Livello serbatoio basso** e compare il pulsante **Silenzia avvisi**. Premi **Silenzia avvisi** per fermare i bip e pianifica il prossimo cambio del pod.

![La schermata del micro DASH con un avviso di Livello serbatoio basso](../images/v4/Pumps/dash_low_reservoir_alert.png)

(omnipod-dash-view-pod-history)=

## Vedere lo storico del pod

Questa sezione spiega come guardare lo storico del pod attivo e filtrarlo per tipo di azione. Lo storico del pod mostra i comandi inviati al pod attivo e i loro risultati durante i suoi tre giorni (72 - 80 ore) di vita.

È utile per controllare i boli, le TBR e i comandi basali inviati al pod. Le altre categorie aiutano nella risoluzione dei problemi e mostrano l'ordine degli eventi che hanno portato a un guasto.

**NOTA:** **solo l'ultimo comando può essere incerto**. I nuovi comandi *non vengono inviati* finché l'**ultimo comando 'incerto' non diventa 'confermato' o 'negato'**. Per 'sistemare' un comando incerto, premi **Aggiorna** sulla schermata del micro DASH.

1. Apri la schermata del micro DASH e premi **Storico pod**.

   ![Pod_history_2](../images/DASH_images/Pod_History/Pod_history_2.jpg)

   ```{admonition} Older screenshot
   :class: note
   La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 **Storico pod** è un pulsante direttamente sulla schermata del micro DASH, invece che nel menu **Gestione pod**.
   ```

2. Si apre la schermata **Storico pod** con il filtro **Tutti** selezionato. Elenca ogni comando con l'ora e il risultato, dal più recente, raggruppati per giorno. Usa i pulsanti filtro in alto (per esempio **Boli** o **Basali**) per mostrare un solo tipo di comando. Premi la freccia indietro per tornare alla schermata del micro DASH.

   ![I pulsanti filtro di Storico pod](../images/DASH_images/Pod_History/Pod_history_3.jpg) ![L'elenco di Storico pod con TBR, un SMB e una correzione della basale](../images/v4/Pumps/dash_pod_history_list.png)

   Per i boli, la quantità è seguita dal tipo di bolo quando non è un bolo normale, per esempio *0.05 U (SMB)* o *0.05 U (Correzione basale)*. Una correzione basale è un bolo molto piccolo (un impulso del pod, 0,05 U) che il driver invia da solo; non l'hai richiesto tu.

   ```{admonition} Why basal corrections happen
   :class: note
   Il pod eroga l'insulina basale a impulsi di 0,05 U, scanditi da un orologio interno. Ogni volta che la velocità basale cambia (per esempio quando il loop imposta una nuova **TBR**), il pod fa ripartire questo orologio e l'impulso che stava contando va perso. Poiché il loop cambia spesso la velocità basale, soprattutto di notte, il pod può finire per erogare meno insulina basale del previsto.

   **AAPS** confronta l'insulina basale che il pod dichiara di aver erogato con quella che avrebbe dovuto erogare. Quando la differenza raggiunge mezzo impulso o più, il driver eroga un impulso in più come correzione basale, così ricevi comunque l'insulina basale richiesta dal tuo profilo e dal loop. Non viene inviata nessuna correzione mentre il pod è sospeso, o mentre è in corso una **TBR** a zero.
   ```

(omnipod-dash-settings)=

## Impostazioni Dash

Ci sono due modi per aprire le impostazioni del driver Dash:

- Premi l'icona **Impostazioni** (ingranaggio) nell'angolo in alto a destra della [schermata del micro DASH](#omnipod-dash-tab).
- Apri il **menu** (☰) nell'angolo in alto a sinistra della schermata principale e seleziona **Configurazione** > **Micro**. Nella scheda **Omnipod Dash**, premi **Impostazioni**.

Le impostazioni sono raggruppate in quattro sezioni espandibili: **BIP di conferma**, **Avvisi**, **Notifiche** e **Impostazioni avanzate**. Tocca una sezione per aprirla:

![Le impostazioni Dash](../images/v4/Pumps/dash_settings.png)

La maggior parte delle impostazioni sono interruttori on/off.

### BIP di conferma

![Dash_settings_4](../images/DASH_images/Dash_settings/Dash_settings_4.jpg)

Bip di conferma del pod per l'erogazione e le modifiche di bolo, basale, SMB e TBR.

**BIP bolo abilitato:**    il pod suona quando viene erogato un bolo. Attivo di default.

**BIP basale abilitato:**    il pod suona quando viene impostata una nuova velocità basale, oppure quando la basale attiva viene annullata o cambiata. Disattivo di default.

**BIP SMB abilitato:**  il pod suona quando viene erogato un SMB. Attivo di default.

**BIP TBR abilitato:**  il pod suona quando una TBR viene impostata o annullata. Disattivo di default.

### Avvisi

![Dash_settings_5](../images/DASH_images/Dash_settings/Dash_settings_5.jpg)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 queste impostazioni sono nella sezione espandibile **Avvisi**.
```

Avvisi del pod per scadenza del pod, spegnimento e serbatoio quasi vuoto. Quando cambi queste impostazioni mentre un pod è attivo, **AAPS** invia al pod le nuove impostazioni degli avvisi.

***NOTA:** una notifica di **AAPS** viene SEMPRE mostrata per ogni avviso, appena **AAPS** ha comunicato con il pod dopo che l'avviso è scattato. Chiudere la notifica NON ferma l'avviso del pod. Per fermare l'avviso, apri la schermata del micro DASH e premi **Silenzia avvisi**.*

**Promemoria scadenza abilitato:**    quando è attivo, il pod suona quando si raggiunge l'ora del promemoria. Attivo di default.

**Promemoria orario prima della scadenza (72 ore):** quante ore prima della scadenza del pod, alle 72 ore, inizia il promemoria (da 1 a 24 ore; predefinito 4).

**Allarme scadenza abilitato:**   quando è attivo, il pod suona quando si raggiunge l'ora dell'allarme, e di nuovo 1 ora prima dello spegnimento. Attivo di default.

**Allarme orario prima dello spegnimento (80 ore):**  quante ore prima dello spegnimento del pod, alle 80 ore, inizia l'allarme (da 1 a 8 ore; predefinito 8).

**Avviso livello serbatoio basso abilitato:**    il pod ti avvisa quando l'insulina rimasta nel serbatoio scende al valore indicato in **Numero di unità**. Attivo di default.

**Numero di unità:**    il numero di unità al quale scatta l'avviso di serbatoio quasi vuoto (da 5 a 50 unità; predefinito 20).

### Notifiche

![Dash_settings_6](../images/DASH_images/Dash_settings/Dash_settings_6.jpg)

Scegli se **AAPS** riproduce un suono con le sue notifiche quando non è sicuro se una TBR, un SMB o un bolo sia stato erogato, e quando l'erogazione è sospesa.

***NOTA:** sono solo notifiche del telefono; il pod stesso non suona.*

**Suono notifiche TBR incerto abilitato:**  riproduce un suono con la notifica quando **AAPS** non è sicuro che una TBR sia stata impostata.

**Suono notifiche SMB incerto abilitato:**  riproduce un suono con la notifica quando **AAPS** non è sicuro che un SMB sia stato erogato.

**Suono notifiche bolo incerto abilitato:**    riproduce un suono con la notifica quando **AAPS** non è sicuro che un bolo sia stato erogato.

**Suono notifica sospensione erogazione abilitato:**     riproduce un suono con la notifica quando l'erogazione di insulina è sospesa.

(omnipod-dash-advanced-settings)=

### Impostazioni avanzate

![La sezione Impostazioni avanzate](../images/v4/Pumps/dash_settings_advanced.png)

**Bonding Bluetooth:**  esegue il bonding del pod con il telefono tramite Bluetooth. Provalo solo se il pod non riesce a mantenere una connessione stabile, per esempio su Android 15 (vedi [Limiti e problemi noti di Omnipod DASH con AAPS](#omnipod-dash-constraints)). Quando è attivo, il telefono mostra richieste di accoppiamento che devi accettare. Lascialo disattivato se il pod si connette bene. Non ha effetto sotto Android 15. Disattivo di default.

## Età di insulina e cannula

La [riga di stato](#screens-sensor-level-battery) nella schermata principale mostra l'età della tua insulina e della tua cannula. Con Omnipod queste righe funzionano in modo un po' diverso rispetto ai micro con catetere: la riga della cannula si chiama **Micro a patch**.

**AAPS** registra automaticamente un cambio cannula e un cambio insulina ogni volta che attivi un pod. Questo azzera le età di **Micro a patch** e **Insulina** dopo ogni cambio del pod. Non devi registrarli tu con **Carica/Riempi**. Questo perché il pod inserisce la cannula direttamente nella pelle dove è attaccato: Omnipod non usa un catetere.

L'età della **Batteria micro** non viene riportata: la batteria e il serbatoio dell'insulina sono integrati in ogni pod e la batteria dura sempre più del pod stesso (massimo 80 ore).

![Pannello di stato esteso con Omnipod DASH: età di Micro a patch e Insulina, nessuna riga Batteria micro](../images/v4/Pumps/dash_status_panel.png)

### Livello

**Livello insulina**

Il livello di insulina mostrato è la quantità riportata dal pod. Però il pod riporta il livello reale del serbatoio solo quando è sotto le 50 unità. Fino ad allora viene mostrato *Oltre 50 U rimaste*. La quantità riportata non è esatta: quando il pod riporta "vuoto", nella maggior parte dei casi nel serbatoio restano ancora alcune unità di insulina.

La schermata del micro DASH mostra il livello così:

  * **Oltre 50 U rimaste**: il pod riporta più di 50 unità nel serbatoio.
  * **Sotto le 50 unità**: la quantità esatta di insulina rimasta nel serbatoio, come riportata dal pod.

Nota aggiuntiva:
  * **SMS**: restituisce il valore, oppure 50+U quando sono più di 50 unità, nelle risposte SMS.
  * **Nightscout** - Carica 50 unità con l'etichetta *50+ U* quando ci sono più di 50 unità: Nightscout mostra *50+ U*. Le app che leggono solo il numero mostrano 50.

(omnipod-dash-troubleshooting)=

## Risoluzione problemi

Questa sezione descrive i problemi più comuni e le relative soluzioni per l'uso di Omnipod DASH con AAPS. Nella documentazione c'è anche la sezione [Risoluzione problemi](../GettingHelp/GeneralTroubleshooting.md) da consultare, perché tratta argomenti utili anche per alcuni problemi dei pod.

---

(omnipod-dash-bluetooth-related-issues)=

## Problemi legati al Bluetooth

Per i problemi noti con le connessioni Bluetooth, le cadute di connessione di micro/pod, o i problemi di attivazione e connessione, vedi [Risoluzione problemi Bluetooth](../GettingHelp/BluetoothTroubleshooting.md)

---

(omnipod-dash-delivery-suspended)=

### Erogazione sospesa

  - La schermata del micro DASH non ha un pulsante **Sospendi**. Per fermare l'erogazione di insulina per un po', tocca il cerchio della glicemia nella schermata principale per aprire la [modalità di esecuzione](#AapsScreens-loop-status) e seleziona **Disconnetti micro** con la durata che ti serve. **AAPS** imposta una **TBR** a zero sul pod e mantiene corretta la tua **IOB**. Vedi [Disconnettere il micro](#pumps-cannulas-disconnecting).
  - Durante i **Cambi profilo**, DASH deve sospendere l'erogazione prima di impostare il nuovo **Profilo** basale. Se la comunicazione si interrompe tra i due comandi, l'erogazione può restare sospesa. Quando succede:
     - Non viene erogata insulina: né basale, né SMB, né boli manuali, ecc.
     - Può comparire una notifica che dice che uno dei comandi non è confermato: dipende da quando è avvenuto il guasto.
     - **AAPS** proverà a impostare il nuovo profilo basale ogni 15 minuti.
     - Se l'erogazione è ancora sospesa (ripresa dell'erogazione fallita), **AAPS** mostrerà ogni 15 minuti una notifica che informa che l'erogazione è sospesa.
     - Il pulsante [**Riprendi erogazione**](#omnipod-dash-resuming-insulin-delivery) è mostrato sulla schermata del micro DASH se vuoi riprendere l'erogazione manualmente.
     - Se **AAPS** non riesce a riprendere l'erogazione da solo (succede se il pod non è raggiungibile, l'audio è disattivato, ecc.), il pod inizierà a suonare 4 volte al minuto per 3 minuti, poi ripeterà ogni 15 minuti se l'erogazione resta sospesa per più di 20 minuti.
  - Per i comandi non confermati, premi **Aggiorna** sulla schermata del micro DASH per confermarli o negarli.

*****NOTA:** quando senti i bip del pod, non pensare che l'erogazione continui senza controllare il telefono: l'erogazione potrebbe restare sospesa, ***quindi devi controllare!******

(omnipod-dash-resuming-insulin-delivery)=

#### Riprendere l'erogazione dell'insulina

Quando l'erogazione di insulina è sospesa, devi dire al pod di riprendere l'erogazione. Quando il comando è stato elaborato con successo, il pod eroga di nuovo insulina usando la velocità basale per l'ora attuale dal tuo **Profilo** basale attivo. Il pod accetta di nuovo i comandi per bolo, **TBR** e **SMB**.

1. Apri la schermata del micro DASH e controlla che il campo **Stato pod** mostri **Sospeso**. Premi **Riprendi erogazione** per dire al pod di riprendere la normale erogazione di insulina.

   ![Resume_1](../images/DASH_images/Resume/Resume_1.jpg)

2. Quando il comando è riuscito, il campo **Stato pod** mostra **In esecuzione** e il pulsante **Riprendi erogazione** sparisce.

   Se il comando fallisce, **AAPS** mostra una finestra di avvertimento che inizia con *Impossibile riprendere l'erogazione*. Premi **Aggiorna** e riprova.

   ![L'avvertimento Impossibile riprendere l'erogazione](../images/v4/Pumps/dash_resume_failed.png)

---
(omnipod-dash-pod-failures)=

### Guasti del pod

- Ogni tanto i pod si guastano per vari motivi, compresi problemi hardware del pod stesso.
- La buona pratica è di non aprire richieste di assistenza o sostituzione a Insulet, perché AAPS non è un metodo approvato per usare i pod.
- Un elenco dei codici di errore si trova [**qui**](https://github.com/openaps/openomni/wiki/Fault-event-codes) e aiuta a capire la causa.

Quando un pod si guasta, smette di erogare insulina e suona in continuo. **AAPS** mostra nella schermata principale una notifica con il codice e il nome del guasto e il codice *Ref:*, per esempio *Pod Fault: 020 ALARM_OCCLUDED*. Premi **Ignora** per chiudere la notifica. Questo non ferma i bip del pod.

![Una notifica di guasto del pod](../images/v4/Pumps/dash_pod_fault_notification.png)

Sulla schermata del micro DASH, il campo **Stato pod** mostra **ALARM**, il campo **Errori** mostra il guasto del pod e il campo **Notifica PDM** lo spiega, per esempio *Occlusione rilevata. Insulin delivery stopped. Change Pod now. Check your BG*.

![La schermata del micro DASH dopo un guasto del pod](../images/v4/Pumps/dash_pump_screen_pod_fault.png)

Un pod guasto non può essere riutilizzato. Controlla la tua glicemia, poi [disattiva il pod](#omnipod-dash-deactivate-pod) e attivane uno nuovo.

---
### Prevenire i guasti 49 del pod

Questo guasto è legato a uno stato del pod non corretto per un comando, oppure a un errore durante un comando di erogazione dell'insulina. Succede quando il driver e il pod non sono d'accordo sullo stato reale. Il pod (come misura di sicurezza integrata) reagisce allora con il codice di errore irreversibile 49 (0x31) e finisce in quello che si chiama "screamer": il bip lungo e fastidioso che si può fermare solo facendo un buco nel punto giusto sul retro del pod. L'origine esatta di un "guasto 49 del pod" spesso è difficile da trovare. Può succedere, per esempio, dopo un crash dell'applicazione, quando usi una versione di sviluppo o dopo una reinstallazione.

---

### Avvisi di micro irraggiungibile

Quando non si riesce a comunicare con il pod per un tempo preimpostato, viene generato un avviso "Micro irraggiungibile". Gli avvisi di micro irraggiungibile si possono configurare premendo l'icona **Impostazioni** (ingranaggio) in alto a destra della schermata principale, poi selezionando **Local Alerts** ➜ **Soglia micro irraggiungibile**. Il valore consigliato è un avviso dopo **120** minuti.

---
(omnipod-dash-export-import)=
### Esportare e importare le impostazioni

Esportare le impostazioni di **AAPS** ti permette di ripristinare tutte le impostazioni e gli Obiettivi, per esempio dopo aver reinstallato **AAPS** o su un nuovo telefono. **Esporta le impostazioni subito dopo ogni attivazione del pod** e copia il file in un posto sicuro fuori dal telefono (per esempio Google Drive), così si può ripristinare anche il pod attivo. Vedi [Creare e ripristinare i backup](#ExportImportSettings-Settings-Export).

```{admonition} Importing settings can end your active Pod
:class: warning
Sul telefono che sta già usando il pod, lascia **Sostituisci anche le impostazioni del micro** senza spunta: la sessione del pod viene mantenuta e vengono importate solo le altre impostazioni. Spuntala solo su un nuovo telefono, con un file esportato durante il pod che stai indossando adesso. Vedi [Micro tubeless](#ExportImportSettings-tubeless-pumps).
```

Se le impostazioni importate contengono un pod non più attivo, vedi la sezione successiva.

---
### Importare impostazioni che contengono lo stato di un pod non più attivo

Quando importi impostazioni che contengono i dati di un pod non più attivo, AAPS proverà a collegarsi a quel pod e, ovviamente, non ci riuscirà. In questa situazione non puoi attivare un nuovo pod.

Per rimuovere la vecchia sessione del pod:
1. Sulla schermata del micro DASH, premi **Disattiva pod**. Quasi certamente la disattivazione fallirà.
2. Quando fallisce, premi **Scarta pod** e conferma (vedi [Scartare un pod](#omnipod-dash-discard-pod)).
3. Dopo aver rimosso il vecchio pod, puoi attivare un nuovo pod.

### Errore generico: java.lang.IllegalStateException: Trying to set a Bluetooth Address to ***, but it is already set to ***.

Se ricevi questo errore quando provi a inizializzare un nuovo pod, **AAPS** sta fallendo perché nella configurazione ci sono ancora le impostazioni di un vecchio pod.

![omnipod_address_in_use](../images/DASH_images/Errors/omnipod_address_in_use.png)

Può succedere se ripristini da un backup, oppure se la disattivazione di un pod non riesce.

Per risolvere, premi **Annulla** per uscire dall'attivazione. Sulla schermata del micro DASH, premi **Scarta pod** se è mostrato. Altrimenti premi **Disattiva pod** e, quando la disattivazione fallisce, premi **Scarta pod** (vedi [Scartare un pod](#omnipod-dash-discard-pod)).

Ora dovresti poter attivare un nuovo pod.

---
### Reinstallare AAPS

Quando disinstalli **AAPS** perdi tutte le impostazioni, gli Obiettivi e la sessione attuale del pod. **Per ripristinarli, assicurati di avere a disposizione un file di impostazioni esportato di recente!**

Se sei su un pod attivo, usa un export fatto durante la sessione attuale del pod (vedi [Esportare e importare le impostazioni](#omnipod-dash-export-import)).

1. Esporta le tue impostazioni e conserva una copia in un posto sicuro (per esempio Google Drive).
2. Disinstalla **AAPS** e riavvia il telefono.
3. Installa la nuova versione di **AAPS**.
4. Importa le tue impostazioni.
5. Controlla tutte le preferenze (se vuoi, importa di nuovo le impostazioni).
6. Attiva un nuovo pod.
7. Quando hai finito: esporta le impostazioni attuali.

---
### Aggiornare AAPS a una versione più recente

Nella maggior parte dei casi non serve disinstallare. Puoi fare un'installazione "sopra" quella esistente, avviando l'installazione della nuova versione. Si può fare anche con una sessione del pod attiva.

1. Esporta le tue impostazioni.
2. Installa la nuova versione di **AAPS**.
3. Verifica che l'installazione sia riuscita
4. Riprendi (RIPRENDI) il pod oppure attiva un nuovo pod.
5. Quando hai finito: esporta le impostazioni attuali.

---
### Avvisi del driver Omnipod

Il driver Omnipod Dash mostra vari avvisi particolari nella **schermata principale**: la maggior parte sono informativi e si possono chiudere, mentre alcuni chiedono all'utente un'azione per risolvere la causa dell'avviso scattato.

Qui sotto trovi un riepilogo dei principali avvisi che puoi incontrare:

- *Pod Fault: XXX NAME*, seguito da *Ref: ...*: il pod si è guastato e ha smesso di erogare insulina. Cambia il pod. Vedi [Guasti del pod](#omnipod-dash-pod-failures).
- *Nessun pod attivo*: non è stata trovata nessuna sessione del pod. Questa notifica continua a ripresentarsi finché non attivi un nuovo pod. Quando un pod è attivato, sparisce automaticamente.
- *Erogazione insulina sospesa*: il pod ha sospeso l'erogazione di insulina. Vedi [Riprendere l'erogazione dell'insulina](#omnipod-dash-resuming-insulin-delivery).
- *L'impostazione del profilo basale potrebbe essere fallita. L'erogazione potrebbe essere sospesa! Aggiorna manualmente lo stato del pod nella schermata del micro e riprendi l'erogazione se necessario.* L'impostazione del **Profilo** basale sul pod potrebbe non essere riuscita. Premi **Aggiorna** nella schermata del micro DASH e premi **Riprendi erogazione** se è mostrato.
- *Impossibile verificare se SMB (X U) ha avuto successo. Aggiorna lo stato pod per confermare o negare questo comando.* **AAPS** non è riuscito a confermare che l'**SMB** sia stato erogato. Premi **Aggiorna** sulla schermata del micro DASH e controlla il campo **Ultimo bolo**.
- *Stato erogazione bolo incerto. Aggiorna lo stato del pod per confermare o negare.* Lo stesso vale per un bolo normale: premi **Aggiorna** sulla schermata del micro DASH.
- *Il fuso orario sul pod è diverso dal fuso orario sul telefono. La velocità basale non è corretta. Cambia il profilo per correggere* Vedi la nota sull'ora legale e sul fuso orario in [Limiti e problemi noti di Omnipod DASH con AAPS](#omnipod-dash-constraints).

(omnipod-dash-where-to-get-help-for-dash)=

## Dove trovare aiuto

Tutto il lavoro di sviluppo per DASH è fatto dalla comunità su base **volontaria**: tienilo a mente e segui queste indicazioni prima di chiedere aiuto:

-  **Livello 0:** leggi la sezione pertinente di questa documentazione, per essere sicuro di aver capito come dovrebbe funzionare la funzione con cui hai difficoltà.
-  **Livello 1:** se hai ancora problemi che non riesci a risolvere con questo documento, vai al canale *#AAPS* su **Discord** usando [questo link di invito](https://discord.gg/4fQUWHZ4Mw). Ci sono anche molti gruppi su Facebook e altrove dove puoi chiedere (vedi [**Dove posso trovare aiuto?**](../GettingHelp/WhereCanIGetHelp.md))
-  **Livello 2:** cerca tra le issue esistenti se il tuo problema è già stato segnalato in [Issues](https://github.com/nightscout/AndroidAPS/issues). Se esiste, conferma/commenta/aggiungi informazioni sul tuo problema. Se non è così, crea una [nuova segnalazione (issue)](https://github.com/nightscout/AndroidAPS/issues) e allega [i tuoi file di log](../GettingHelp/AccessingLogFiles.md).
-  **Sii paziente: la maggior parte dei membri della nostra comunità sono volontari di buon cuore, e risolvere i problemi richiede spesso tempo e pazienza sia da parte degli utenti sia degli sviluppatori.**

Quando chiedi aiuto, porta con te queste informazioni, per aiutare chi della comunità ti risponde con le tue domande e i tuoi problemi specifici:
- Marca e modello del telefono Android
- Versione del sistema Android (per esempio 15 o 16)
  - Hai aggiornato di recente la versione di Android?
- La versione di **AAPS** che stai usando
- Descrizione semplice del problema, considerando alcune di queste cose
   - Prima funzionava?
   - Quando ha funzionato o non ha funzionato?
   - Hai cambiato la configurazione o le impostazioni del profilo?
   - Hai accoppiato un nuovo dispositivo Bluetooth?
   - Hai aggiornato o installato una nuova app?
   - Per quanto tempo ha funzionato prima di smettere?
