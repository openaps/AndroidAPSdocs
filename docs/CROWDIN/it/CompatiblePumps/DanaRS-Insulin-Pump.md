# DanaRS, Dana-i e Dana-i2

*Queste istruzioni servono per configurare l'app e il micro se hai un DanaRS dal 2017 in poi, un Dana-i o un Dana-i2. Se hai invece il DanaR originale, vai a [DanaR](./DanaR-Insulin-Pump.md).*

**Il Dana-i2 si può usare da AAPS versione 4.0 in poi.** Usa lo stesso driver **Dana-i/RS** del Dana-i.

* Nei micro DanaRS/i/i2 l'app usa "BASAL A". I dati esistenti vengono sovrascritti.

    {contents} Indice
    :depth: 1
    :local: true

## Funzioni del micro con AAPS

* Comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza un dispositivo di comunicazione aggiuntivo.
* I cambi di ora legale e di fuso orario vanno gestiti a mano (vedi [Viaggiare tra fusi orari](#timezone-traveling-danarv2-danars)).

(DanaRS-Insulin-Pump-pairing-pump)=

## Accoppiamento del micro

* Apri il **menu** (☰) in alto a sinistra nella schermata principale di **AAPS** e seleziona **Configurazione**.
* Tocca **Micro** e seleziona **Dana-i/RS**.
    
    ![Configurazione > Micro con il plugin Dana-i/RS](../images/v4/Configuration/configuration_pump_list_2.png)
    
    Dopo averlo selezionato, la scheda **Dana-i/RS** mostra due pulsanti, **Impostazioni** e **Apri plugin**:
    
    ![Il plugin Dana-i/RS selezionato in Configurazione > Micro](../images/v4/Pumps/dana_i_rs_enabled.png)
    
    **Impostazioni** apre le impostazioni del driver Dana-i/RS:
    
    ![Impostazioni del driver Dana-i/RS](../images/v4/Pumps/dana_i_rs_settings.png)
    
    **Apri plugin** (oppure **Gestisci** > **Micro**) apre la schermata del micro Dana-i/RS. Prima dell'accoppiamento del micro, si presenta così:
    
    ![Schermata del micro Dana-i/RS prima dell'accoppiamento](../images/v4/Pumps/dana_i_rs_pump_screen.png)

* Nella schermata del micro, tocca **Accoppiamento**. **AAPS** cerca i micro nelle vicinanze.

* Tocca la voce del tuo micro nell'elenco. Se il telefono ha ancora un vecchio accoppiamento Bluetooth con questo micro (per esempio dopo che il micro è stato disaccoppiato sul micro stesso, o accoppiato con un altro telefono), **AAPS** lo rimuove prima e avvia un nuovo accoppiamento. Non devi rimuovere il micro nelle impostazioni Bluetooth di Android.
    
    ![La schermata Accoppiamento con un micro Dana trovato dalla ricerca](../images/DanaRS_i_Pairing.png)

* **Devi confermare l'accoppiamento sul micro!** Funziona come gli altri accoppiamenti Bluetooth che forse conosci (per esempio telefono e autoradio).
    
    ![Conferma dell'accoppiamento del Dana RS](../images/DanaRS_Pairing.png)

* Segui la procedura di accoppiamento in base al tipo e al firmware del tuo micro:
    
    * Per il DanaRS v1, **AAPS** chiede la **Password micro (solo v1)**. Inserisci la password del micro (vedi [Password predefinita](#DanaRS-Insulin-Pump-default-password)).
    * Per il DanaRS v3, **AAPS** ti chiede di premere OK sul micro e di digitare le 2 sequenze di numeri e lettere mostrate sul micro. Tieni acceso il display del micro premendo il pulsante meno finché non hai finito. Poi tocca **Fatto**.
    * Per il Dana-i e il Dana-i2 compare la finestra standard di accoppiamento di Android. Inserisci il numero di 6 cifre mostrato sul micro.

* Quando compare **Accoppiamento riuscito!**, tocca **Fatto**.
    
    ![Accoppiamento riuscito!](../images/v4/Pumps/dana_i_rs_pairing_success.png)
    
    Sei di nuovo nella schermata del micro, che ora mostra lo stato del tuo micro.
    
    ![Schermata del micro Dana-i/RS dopo l'accoppiamento](../images/v4/Pumps/dana_i_rs_pump_screen_paired.png)

* In **Impostazioni**, seleziona **Velocità bolo** per cambiare la velocità predefinita del bolo (12 s/U, 30 s/U o 60 s/U).

* Imposta il passo basale del micro a 0,01 U/h usando il menu Doctors (vedi la guida utente del micro).
* Imposta il passo del bolo del micro a 0,05 U usando il menu Doctors (vedi la guida utente del micro). **AAPS** legge dal micro i passi basale e bolo e li usa per ogni bolo, così un bolo corrisponde sempre al passo impostato sul micro. La schermata del micro li mostra nella riga **Passo basale/bolo**.
* Abilita bolo esteso sul micro

### Opzioni mostrate solo per alcuni modelli

* **Blocco automatico**: su un Dana-i2, la schermata **Opzioni utente** (nella schermata del micro, **Gestisci** > **Micro**) ha un interruttore **Blocco automatico** per l'impostazione di blocco automatico del micro. Dopo averlo cambiato, premi **Salva opzioni nel micro**.
* **Modalità semplice**: sui modelli di micro che hanno una modalità menu semplice, la schermata del micro mostra una riga **Modalità semplice** con **On** oppure **Off**.
* Se un Dana-i2 rifiuta un bolo, **AAPS** mostra il motivo, per esempio *Il micro non è stato caricato*, *Insulina insufficiente nel serbatoio* o *Easy sleep mode is on in the pump*.

(DanaRS-Insulin-Pump-default-password)=

### Password predefinita

* Per i DanaRS con firmware v1 e v2 la password predefinita è 1234.
* Per i DanaRS con firmware v3 o per il Dana-i, la password predefinita deriva dalla data di produzione e si calcola come MMGG, dove MM è il mese e GG è il giorno in cui il micro è stato prodotto (per esempio '0124' indica mese 01 e giorno 24).
    
    * Dal MAIN MENU seleziona REVIEW, poi apri SHIPPING INFORMATION dal sottomenu
    * Il numero 3 è la data di produzione. 
    * Per v3/i questa password serve solo a bloccare il menu sul micro. Non viene usato per la comunicazione e non è necessario inserirlo in AAPS.

(DanaRS-Insulin-Pump-change-password-on-pump)=

## Cambiare la password sul micro

* Premi il pulsante OK sul micro
* Nel menu principale seleziona "OPTION" (spostati a destra premendo più volte il pulsante freccia)
    
    ![DanaRS menu principale](../images/DanaRSPW_01_MainMenu.png)

* Nel menu delle opzioni seleziona "USER OPTION"
    
    ![DanaRS menu opzioni](../images/DanaRSPW_02_OptionMenu.png)

* Usa il pulsante freccia per scorrere fino a "11. password"
    
    ![DanaRS 11. Password](../images/DanaRSPW_03_11PW.png)

* Premi OK per inserire la vecchia password.

* Inserisci la **vecchia password** (per la password predefinita vedi [sopra](#DanaRS-Insulin-Pump-default-password)) e premi OK
    
    ![DanaRS inserire la vecchia password](../images/DanaRSPW_04_11PWenter.png)

* Se qui inserisci una password sbagliata, non comparirà nessun messaggio di errore!

* Imposta la **nuova password** (cambia i numeri con i pulsanti + e - / spostati a destra con il pulsante freccia).
    
    ![DanaRS nuova password](../images/DanaRSPW_05_PWnew.png)

* Conferma con il pulsante OK.

* Premi OK per salvare l'impostazione.
    
    ![DanaRS salvare la nuova password](../images/DanaRSPW_06_PWnewSave.png)

* Scendi fino a "14. EXIT" e premi OK per uscire.
    
    ![DanaRS uscire](../images/DanaRSPW_07_Exit.png)

(DanaRS-Insulin-Pump-dana-rs-specific-errors)=

## Errori specifici del Dana RS

### Errore durante l'erogazione di insulina

Se la connessione tra AAPS e Dana RS si interrompe durante l'erogazione di un bolo (per esempio ti allontani dal telefono mentre il Dana RS sta erogando insulina), vedrai il messaggio seguente e sentirai un allarme.

![Allarme erogazione insulina](../images/DanaRS_Error_bolus.png)

* Nella maggior parte dei casi è solo un problema di comunicazione e viene erogata la quantità corretta di insulina.
* Controlla nello storico del micro che sia stato erogato il bolo corretto. Puoi farlo sul micro stesso, oppure in **AAPS** nella schermata del micro (**Gestisci** > **Micro**) > **Storico micro** > **Boli**.
* Se vuoi, cancella la voce di errore nei [trattamenti](#screens-bolus-carbs).
* La quantità reale viene letta e registrata alla connessione successiva. Per forzarlo, tocca **Aggiorna** nella schermata del micro, oppure aspetta la connessione successiva.

## Nota speciale per il cambio di telefono

Quando passi a un nuovo telefono, sono necessari i passi seguenti:

* [Esporta impostazioni](../Maintenance/ExportImportSettings.md) sul vecchio telefono
* Trasferire le impostazioni dal vecchio al nuovo telefono

### DanaRS v1

* **Accoppia manualmente** il Dana RS con il nuovo telefono
* Se durante l'importazione spunti **Sostituisci anche le impostazioni del micro**, vengono importate anche le impostazioni di connessione del micro e AAPS sul tuo nuovo telefono "conoscerà" già il micro e quindi non avvierà la ricerca Bluetooth. Per questo il nuovo telefono e il micro vanno accoppiati manualmente.
* Installa AAPS sul nuovo telefono.
* [Importa impostazioni](../Maintenance/ExportImportSettings.md) sul nuovo telefono

### DanaRS v3, Dana-i, Dana-i2

* Avvia la procedura di accoppiamento come descritto [sopra](#DanaRS-Insulin-Pump-pairing-pump).
* A volte può servire cancellare prima le informazioni di accoppiamento in **AAPS**. Nella schermata del micro (**Gestisci** > **Micro**), tocca **Disaccoppia** e conferma **Resettare le informazioni di accoppiamento?**. Poi tocca di nuovo **Accoppiamento**.

## Viaggiare tra fusi orari con i micro DanaRS, Dana-i e Dana-i2

Per informazioni sui viaggi attraverso fusi orari vedi la sezione [Viaggi attraverso fusi orari con i micro](#timezone-traveling-danarv2-danars).

## Dove trovare aiuto

Il driver DanaRS/Dana-i/Dana-i2 è sviluppato dalla community su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione pertinente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** nel canale *#AAPS* su [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra le [segnalazioni esistenti](https://github.com/nightscout/AndroidAPS/issues); se la tua non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS** e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).