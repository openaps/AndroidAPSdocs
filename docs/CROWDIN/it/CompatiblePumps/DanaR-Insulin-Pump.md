# DanaR

*Queste istruzioni servono per configurare l'app e il tuo micro se hai un DanaR. Se invece hai un DanaRS lanciato nel 2017, vai su [DanaRS Insulin Pump](./DanaRS-Insulin-Pump.md).*

## Funzioni del micro con AAPS

* Comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza un dispositivo di comunicazione aggiuntivo.
* I cambi di fuso orario e di ora legale non richiedono azioni speciali, perché il micro non usa il proprio storico.

## Configurazione

* Sul micro vai su Main Menu > Setting > User Option
* Attiva "8. Extended Bolus"

![Micro DanaR](../images/danar1.png)

* Sul micro vai su Main Menu > Setting > Discovery
* Nelle impostazioni del telefono vai su Bluetooth, cerca i dispositivi vicini, seleziona il numero di serie del tuo DanaR e inserisci la password (la password di associazione è 0000). Se DanaR non compare nella scansione, riavvia il telefono, togli la batteria del DanaR, rimettila e ripeti questi due passaggi.

* In **AAPS** apri il **menu** (☰) in alto a sinistra, vai su **Configurazione** > **Micro** e seleziona il tipo di DanaR che hai (**DanaR**, **DanaR Korean** o **DanaRv2**).
  
  ![Configurazione > Micro con i plugin DanaR](../images/v4/Configuration/configuration_pump_list_1.png)

* Apri la schermata del micro: tocca **Apri plugin** sulla scheda DanaR (oppure vai su **Gestisci** > **Micro**).

* Tocca **Accoppiamento**. Nella schermata di accoppiamento: 
  * Inserisci la password del micro in **Password micro** (la password predefinita è 1234).
  * In **Seleziona dispositivo associato** tocca il numero di serie del tuo DanaR. Se l'elenco è vuoto, tocca **Apri le impostazioni Bluetooth** e accoppia prima il micro con il telefono (vedi il passaggio sopra). Quando torni in **AAPS**, il micro compare nell'elenco. Se non compare, tocca l'icona di aggiornamento.
  * Tocca **Accoppiamento**. **AAPS** si connette al micro e controlla la password.
* Per cambiare le impostazioni del driver, tocca **Impostazioni** sulla scheda DanaR in **Configurazione** > **Micro**: 
  * **Velocità bolo** (DanaR e DanaRv2): cambia la velocità predefinita del bolo (12 s/U, 30 s/U o 60 s/U).
  * **Usa boli estesi per >200%** (DanaR e DanaR Korean): attivala se vuoi che **AAPS** consenta una basale superiore al 200%. Nota: questo significa che non puoi fare loop con TBR alte mentre usi i boli estesi per il cibo.
* Imposta il passo della basale sul micro a 0,01 U/h
* Imposta il passo del bolo sul micro a 0,1 U. **AAPS** legge il passo del bolo dal micro e lo usa per ogni bolo.
* Abilita bolo esteso sul micro

## Viaggi attraverso fusi orari con il micro Dana R

Per informazioni sui viaggi attraverso fusi orari vedi la sezione [Viaggi attraverso fusi orari con i micro](#timezone-traveling-danarv2-danars).

## Dove trovare aiuto

Il driver DanaR è sviluppato dalla comunità su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione pertinente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** nel canale *#AAPS* su [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra le [segnalazioni esistenti](https://github.com/nightscout/AndroidAPS/issues); se la tua non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS** e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).