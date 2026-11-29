# Diaconn G8

```{contents} Table of contents
:depth: 1
:local: true
```

## Funzioni del micro con AAPS

* Comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza bisogno di un dispositivo di comunicazione aggiuntivo.
* I cambi di ora legale e di fuso orario vanno gestiti a mano.

## Accoppiamento Bluetooth del micro

- Tocca il **menu** (☰) in alto a sinistra.

![Il menu con la voce Configurazione](../images/v4/Configuration/configuration_menu.png)

- Tocca **Configurazione** > **Micro** e seleziona **Diaconn G8**.

![Configurazione > Micro con il plugin Diaconn G8](../images/v4/Configuration/configuration_pump_list_3.png)

Dopo averlo selezionato, la scheda **Diaconn G8** mostra due pulsanti, **Impostazioni** e **Apri plugin**:

![Il plugin Diaconn G8 selezionato in Configurazione > Micro](../images/v4/Pumps/diaconn_g8_enabled.png)

**Impostazioni** apre le impostazioni del driver Diaconn G8 (vedi [Opzioni di impostazione del micro Diaconn G8](#diaconn-g8-insulin-pump-option-setting) più avanti).

**Apri plugin** (oppure **Gestisci** > **Micro**) apre la schermata del micro Diaconn G8. Prima dell'accoppiamento del micro, si presenta così:

![Schermata del micro Diaconn G8 prima dell'accoppiamento](../images/v4/Pumps/diaconn_g8_pump_screen.png)

![immagine](../images/DiaconnG8/DiaconnG8_04.jpg)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 l'accoppiamento parte dal pulsante **Accoppia** nella schermata del micro; non esiste l'impostazione **Micro selezionato**.
```

- Nella schermata del micro, tocca **Accoppia**. Si apre la schermata **Accoppiamento micro Diaconn** e **AAPS** cerca i micro nelle vicinanze.
- Quando compare nell'elenco, tocca il numero di modello del tuo micro (per esempio **DIACONN-65010**).

![La schermata Accoppiamento micro Diaconn mentre cerca i micro](../images/DiaconnG8/DiaconnG8_05.png)

- Ci sono due modi per controllare il numero di modello:

1. Le ultime 5 cifre del numero di serie (SN) sul retro del micro.
2. Premi il pulsante O > Information > BLE > ultime 5 cifre.

![immagine](../images/DiaconnG8/DiaconnG8_06.jpg)

- Dopo aver selezionato il micro, compare una finestra che chiede un codice PIN. Inserisci il PIN mostrato sul micro per completare la connessione.

 ![immagine](../images/DiaconnG8/DiaconnG8_07.jpg)

- Quando compare **Accoppiamento riuscito!**, tocca **OK** per tornare alla schermata del micro.

## Controllo dello stato del micro e sincronizzazione dei log

- Quando il micro è connesso, apri la schermata del micro (**Gestisci** > **Micro**). Mostra lo stato del micro (batteria, serbatoio, ultima connessione, ultimo bolo, velocità basale e altro).
- Tocca **Aggiorna** per connetterti al micro, aggiornare lo stato e sincronizzare i log.
- Tocca **Storico micro** per vedere lo storico letto dal micro.

![immagine](../images/DiaconnG8/DiaconnG8_08.jpg)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 lo stato del micro è mostrato nella schermata del micro (**Gestisci** > **Micro**) e si sincronizza con il pulsante **Aggiorna**.
```

(diaconn-g8-bluetooth-troubleshooting)=

## Risoluzione problemi Bluetooth

**Cosa fare se la connessione Bluetooth con il micro è instabile.**

### Metodo 1) Riavvia AAPS, poi controlla di nuovo il micro

- Tocca il **menu** (☰) in alto a sinistra.
- Tocca **Esci** in fondo al menu.

![Il menu con la voce Esci in fondo](../images/v4/Configuration/configuration_menu.png)

- Avvia di nuovo **AAPS** e controlla la connessione al micro.

### Metodo 2) Se il primo metodo non funziona, disconnetti il Bluetooth e poi riconnettilo.

- Tieni premuto il pulsante Bluetooth in alto per circa 3 secondi.

![immagine](../images/DiaconnG8/DiaconnG8_11.jpg)

- Premi il pulsante Impostazioni sul micro Diaconn G8 accoppiato.

![immagine](../images/DiaconnG8/DiaconnG8_12.jpg)

- Disaccoppia.

![immagine](../images/DiaconnG8/DiaconnG8_13.jpg)

- In **AAPS**, apri la schermata del micro (**Gestisci** > **Micro**), tocca **Disaccoppia** e conferma **Resettare le informazioni di accoppiamento?**.
- Ripeti la procedura di accoppiamento Bluetooth del micro (vedi sopra).

## Altre informazioni

(diaconn-g8-insulin-pump-option-setting)=

### Opzioni di impostazione del micro Diaconn G8

- **Configurazione** > **Micro** > **Diaconn G8** > **Impostazioni**
- Oppure, nella schermata del micro (**Gestisci** > **Micro**), tocca l'icona delle impostazioni (ingranaggio) in alto a destra.

![Impostazioni del driver Diaconn G8](../images/v4/Pumps/diaconn_g8_settings.png)

- **Velocità bolo** imposta la velocità con cui il micro eroga un bolo.
- Se l'opzione **Registra cambio serbatoio** è attiva, i dettagli relativi vengono caricati automaticamente sul Careportal quando avviene un evento "Cambio insulina".
- Se l'opzione **Registra cambio cannula** è attiva, i dettagli relativi vengono caricati automaticamente sul Careportal quando avviene un evento "Cambio sito".
- Se l'opzione **Registra cambio catetere** è attiva, i dettagli relativi vengono aggiunti automaticamente come nota quando avviene un evento "Cambio catetere".
- Se l'opzione **Registra cambio batteria** è attiva, i dettagli relativi vengono caricati automaticamente sul Careportal quando avviene un evento "Cambio batteria". Puoi anche registrare un cambio batteria tu stesso con **Gestisci** > **Cambio batteria micro**. (Nota: per cambiare la batteria, interrompi prima tutte le erogazioni di insulina in corso.)
- **Sincronizzazione Diaconn Cloud** invia i log del micro al Diaconn Cloud.

![Menu Azioni del Diaconn G8](../images/DiaconnG8/DiaconnG8_15.jpg)

```{admonition} Older screenshot
:class: note
La schermata qui sopra è di una versione precedente di **AAPS**. In **AAPS** 4 un cambio batteria si registra con **Gestisci** > **Cambio batteria micro**; non esiste la scheda **Azioni**.
```

### Funzione Bolo esteso

- Se usi il bolo esteso, il loop chiuso viene disattivato.
- Vedi [questa pagina](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment) per sapere perché il bolo esteso non funziona con il loop chiuso.

## Dove trovare aiuto

Il driver Diaconn G8 è sviluppato dalla community su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione corrispondente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** sul canale *#AAPS* di [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra i [problemi già aperti](https://github.com/nightscout/AndroidAPS/issues); se il tuo non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS**, e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).
