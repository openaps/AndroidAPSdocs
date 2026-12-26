# Impostazioni di xDrip

Se non l'hai già fatto, scarica e installa l'ultima versione di xDrip dalla [pagina delle release di xDrip](https://github.com/NightscoutFoundation/xDrip/releases).

Disattiva l'ottimizzazione della batteria e consenti l'attività in background per l'app xDrip.

## Impostazioni di base per tutti i sistemi CGM & FGM

### Disattiva il caricamento su Nightscout

Non devi permettere a nessun'altra app di caricare dati (glicemia e trattamenti) su Nightscout.

→ Menu hamburger (1) → Settings (2) → Cloud Upload (3) → Nightscout Sync (REST-API) (4) → Imposta su **OFF** `Enabled` (5)

![xDrip Basic Settings 1](../images/xDrip_Basic1.png)

#### Disattiva la calibrazione automatica e i trattamenti

Controlla che `Automatic Calibration` (7) sia disattivata. Se la casella `Automatic Calibration` è spuntata, attiva una volta `Download treatments` (6), poi togli la spunta da `Automatic Calibration` e disattiva di nuovo `Download treatments`.

![xDrip Basic Settings 2](../images/xDrip_Basic2.png)

Tocca `Extra Options`(8)

    {admonition} Avvertenza di sicurezza
    :class: warning
    Devi disattivare "Upload treatments" in xDrip, altrimenti i trattamenti possono risultare doppi in Nightscout e in AAPSClient, con COB e IOB sbagliati in queste app.

Disattiva `Upload treatments`(9) e assicurati di **NON** usare `Back-fill data` (11).

Anche l'opzione `Alert on failures` va disattivata (10). Altrimenti ricevi un allarme ogni 5 minuti se c'è un problema di Wi-Fi o di rete mobile, o se il server non è raggiungibile.

![xDrip Basic Settings 3](../images/xDrip_Basic3.png)

### **Inter-app Settings** (Broadcast)

Se usi AAPS, devi attivare la trasmissione (broadcast) nelle impostazioni Inter-App di xDrip, così i dati vengono inoltrati ad AAPS.

→ Hamburger Menu (1) → Settings (2) → Inter-app settings (3) → Broadcast locally **ON** (4)

Perché i valori in AAPS siano identici a quelli di xDrip, attiva `Send the displayed glucose value` (5).

Attiva Compatible Broadcast (6).

![xDrip Basic Settings 4](../images/xDrip_Basic4.png)

Se in xDrip hai attivato anche `Accept treatments` e nel plugin xDrip di AAPS hai attivato `Enable broadcasts to xDrip`, xDrip riceve da AAPS le informazioni su insulina, CHO e basale.

Se attivi `Accept Calibrations`, xDrip usa le calibrazioni di AAPS. Fai attenzione se usi questa funzione con i sensori Dexcom: leggi prima [questa pagina](https://navid200.github.io/xDrip/docs/Calibrate-G6.html).

Ricorda di disattivare Import Sounds, così xDrip non suona ogni volta che AAPS invia una modifica di basale o di profilo.

![xDrip Basic Settings 5](../images/xDrip_Basic5.png)

(xdrip-identify-receiver)=

#### Identify receiver

- Se hai problemi con il broadcast locale (AAPS non riceve i valori di glicemia da xDrip) vai su → Hamburger Menu (1) Settings (2) → Inter-app settings (3) → Identify receiver (7) e scrivi `info.nightscout.androidaps` per la build AAPS (se usi la build PumpControl, scrivi invece `info.nightscout.aapspumpcontrol`!!).
- Attenzione: la correzione automatica della tastiera a volte trasforma la i in maiuscola. Quando scrivi `info.nightscout.androidaps` (o `info.nightscout.aapspumpcontrol` per PumpControl) **devi usare solo lettere minuscole**. Una I maiuscola impedisce all'app di ricevere da xDrip i valori di glicemia.
    
    ![xDrip Basic Inter-app Settings Identify receiver (identifica il ricevitore)](../images/xDrip_InterApp_NS.png)

## Usa AAPS per calibrare in xDrip

- Se vuoi poter calibrare con AAPS, in xDrip vai su Settings → Interapp Compatibility → Accept Calibrations e seleziona ON. 
- Ti conviene controllare anche le opzioni in Settings → Less Common Settings → Advanced Calibration Settings.

## Sensori Dexcom

Tutto ciò che riguarda il sensore e il trasmettitore Dexcom (avvio, arresto, sostituzione, calibrazione, risoluzione dei problemi) è descritto e aggiornato nella [documentazione Dexcom di xDrip](https://navid200.github.io/xDrip/docs/Dexcom_page.html) (in inglese). Per il sensore segui quelle istruzioni. L'unica parte specifica per AAPS sono le impostazioni che collegano xDrip ad **AAPS** (descritte sopra in questa pagina).

### Dexcom G6 e ONE

- Configura xDrip seguendo le [impostazioni consigliate](https://navid200.github.io/xDrip/docs/G6-Recommended-Settings.html).
- I trasmettitori Dexcom G6 e ONE possono essere collegati nello stesso momento al ricevitore Dexcom (oppure al micro t:slim) e a un'app sul tuo telefono.
- Se usi xDrip come ricevitore, disinstalla prima l'app Dexcom. **Non puoi collegare allo stesso tempo xDrip e l'app Dexcom al trasmettitore!**
- Se ti serve Clarity e vuoi usare le funzioni di xDrip, usa la [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) con broadcast locale verso xDrip, oppure usa xDrip come app Companion che riceve le notifiche dell'app Dexcom ufficiale (con possibili ritardi nelle letture di glicemia).

#### Riavvio del sensore

- Con i trasmettitori attuali xDrip usa sempre l'[algoritmo nativo](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) del trasmettitore: non c'è motivo di disattivarlo.
- I [riavvii preventivi](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) funzionano solo sui vecchi trasmettitori (firmware 1.6.5.25 o precedente), dove servono a evitare che il sensore si fermi dopo 10 giorni. I trasmettitori recenti (Firefly) li ignorano.
- Per riavviare un sensore con un trasmettitore Firefly bisogna [rimuovere il trasmettitore](https://navid200.github.io/xDrip/docs/Remove-transmitter.html), e dopo il riavvio le letture possono essere molto sbagliate. Con il loop è pericoloso: leggi per intero [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) e [calibra con attenzione](https://navid200.github.io/xDrip/docs/Calibrate-after-G6Restart.html).

(xdrip-connect-g6-transmitter-for-the-first-time)=

#### Avviare, fermare e sostituire i sensori

Segui le istruzioni:

- [Avviare un trasmettitore G6 o ONE](https://navid200.github.io/xDrip/docs/Starting-G6.html)
- [Fermare e avviare un sensore G6 o ONE](https://navid200.github.io/xDrip/docs/Dexcom/StartG6Sensor.html)
- [Rimuovere il trasmettitore da un sensore](https://navid200.github.io/xDrip/docs/Remove-transmitter.html)
- La [durata del trasmettitore](https://navid200.github.io/xDrip/docs/Transmitter-lifetime.html) si può prolungare ([hard reset](https://navid200.github.io/xDrip/docs/Hard-Reset.html)) solo su trasmettitori con batteria sostituita o modificati, non sui Firefly.

(xdrip-replace-transmitter)=

#### Sostituire un trasmettitore

- Spegni il ricevitore Dexcom originale (se lo usi) e non riaccenderlo finché xDrip non mostra le letture.
- Rimuovi il dispositivo in xDrip (System Status → Forget Device) E nelle impostazioni Bluetooth dello smartphone (compare come DexcomXX, dove XX sono le ultime due cifre del numero di serie del trasmettitore).
- Tieni il vecchio trasmettitore fuori dalla portata del Bluetooth, per evitare che si riconnetta.
- Poi segui [Start a G6 or ONE transmitter](https://navid200.github.io/xDrip/docs/Starting-G6.html).

### Dexcom G7, ONE+ e Stelo

- Segui le [istruzioni per G7, ONE+ e Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html) (serve una versione recente di xDrip: vedi la pagina collegata).
- Vedi anche la [pagina su Dexcom G7, ONE+ e Stelo](../CompatibleCgms/DexcomG7.md) per le configurazioni possibili con **AAPS**.

(xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)=

### Risoluzione dei problemi con Dexcom e xDrip

- [Problemi di connessione con G6/ONE](https://navid200.github.io/xDrip/docs/Connectivity-troubleshoot.html)
- [Problemi con G7/ONE+/Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7_Troubleshooting.html)
- [Problema all'avvio di un nuovo sensore](https://navid200.github.io/xDrip/docs/Dexcom/SensorFailedStart.html)
- Elenco completo: vedi **Troubleshooting** nella [pagina Dexcom di xDrip](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

## Libre 1

- Configura in xDrip il tuo bridge da NFC a Bluetooth
    
    → Hamburger Menu (1) → Settings (2) → Less common settings (3) → Bluetooth Settings (4)

- In Bluetooth Settings imposta le caselle esattamente come negli screenshot qui sotto (5)
    
    - Disattiva i watchdog: resettano il Bluetooth del telefono e interrompono la connessione con il micro.
    
    ![xDrip Libre Bluetooth Settings 1](../images/xDrip_Libre_BTSettings1.png)

- Puoi provare ad attivare queste impostazioni (7)
    
    - Use scanning
    - Trust Auto-Connect
    - Use Background Scans

- Se perdi facilmente la connessione con il bridge o fai fatica a ripristinarla, **DISATTIVALE** (8).
    
    ![xDrip Libre Bluetooth Settings 2](../images/xDrip_Libre_BTSettings2.png)

- Lascia disattivate tutte le altre opzioni, a meno che tu non sappia perché vuoi attivarle.
    
    ![xDrip Libre Bluetooth Settings 3](../images/xDrip_Libre_BTSettings3.png)

### Livello di batteria del Libre smart reader

- Il livello della batteria dei ponti come MiaoMiao può essere mostrato in AAPS (non per Blucon).
- Trovi i dettagli nella [pagina degli screenshot](#screens-sensor-level-battery).

### Collega il Libre Transmitter & avvia il sensore

- Se il tuo sensore lo richiede (Libre 2 EU e Libre 1 US), installa l'ultimo algoritmo out of process.

- Il sensore deve essere già avviato con l'app del produttore o con il lettore (xDrip non può avviare né fermare i sensori Libre).

- Imposta come origine dati Libre Bluetooth.
    
    → Hamburger Menu (1) → Settings (2) → Select Libre Bluetooth in Hardware Data source (3)
    
    ![xDrip Start Libre Transmitter & Sensor 1](../images/xDrip_Libre_Transmitter01.png)

- Cerca i dispositivi Bluetooth e collega il bridge.
    
    → Hamburger Menu (1) → Scan Bluetooth (2) → Scan (3)
    
    - Se xDrip non trova il bridge, controlla che non sia collegato all'app del produttore. Mettilo in carica e resettalo.
    
    ![xDrip Start Libre Transmitter & Sensor 2](../images/xDrip_Libre_Transmitter02.png)

- Avvia il sensore in xDrip.
    
        {admonition} Avvertenza di sicurezza
        :class: warning
        Non usare i dati del sensore prima che sia finita l'ora di riscaldamento: i valori possono essere molto alti e portare AAPS a decisioni sbagliate.
    
    → Hamburger Menu (1) → Start sensor (2) → Start sensor (3) → Imposta l'ora esatta in cui hai avviato il sensore con il lettore o con l'app del produttore. Se non l'hai avviato oggi, rispondi "Not Today" (4).

![xDrip Start Libre Transmitter & Sensor 3](../images/xDrip_Libre_Transmitter03.png)

(xdrip-libre2-patched-app)=

## Libre 2 patched app

- Imposta come origine dati Libre patched app.
    
    → Hamburger Menu (1) → Settings (2) → Select Libre (patched App) in Hardware Data source (3)
    
    ![xDrip Libre Patched app 1](../images/xDrip_Libre_Patched01.png)

- Per la ricerca dei problemi puoi aggiungere `BgReading:d,xdrip libre_receiver:v` in Less Common Settings->Extra Logging Settings->Extra tags for logging. Così vengono registrati altri messaggi di errore, utili per trovare la causa dei problemi.

![Log di xDrip LibreLink](../images/Libre2_Tags.png)