# Equil

Queste istruzioni servono per configurare il micro Equil.

```{contents} Table of contents
:depth: 1
:local: true
```

## Funzioni del micro con AAPS

* Micro patch senza tubo che comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza bisogno di un dispositivo di comunicazione aggiuntivo.
* **AAPS** tratta l'Equil come un micro patch con un serbatoio da 200 U: la schermata principale mostra gli indicatori di stato del micro patch. Il caricamento del serbatoio, il riempimento e il cambio della batteria si fanno nelle procedure guidate del micro, quindi **Cambio batteria micro** non è disponibile.
* **Carica/Riempi** è disponibile nel foglio **Gestisci**, in QuickLaunch e nel pannello di stato espanso della schermata principale. Usalo solo quando il micro è **staccato dalla sua base**, così l'insulina va nell'aria: come ogni riempimento, non viene contato nell'IOB, quindi un riempimento con il micro collegato eroga insulina che il loop non conosce.
* Mentre il micro è sospeso o fermo, **AAPS** registra una basale temporanea di 0 U/h, così nessuna insulina basale viene contata nell'IOB.
* I cambi di ora legale e di fuso orario vanno gestiti a mano.

## Requisiti hardware e software
* **Hardware Equil compatibile**

  **AAPS** supporta i micro di questa tabella. Controlla il numero seriale e la versione del firmware quando accoppi il micro:

  | Il numero seriale inizia con | Firmware        |
  | ---------------------------- | --------------- |
  | A, D, 0, 1 o 3               | 5.3 o superiore |
  | A                            | 2.x             |
  | 6, 7, 8 o 9                  | 1.0 o superiore |

  Qualsiasi altro micro viene rifiutato all'accoppiamento con il messaggio "*AAPS non supporta questo micro o la sua versione firmware*". Se un micro di questo tipo è già accoppiato, continua a funzionare, ma **AAPS** mostra lo stesso messaggio quando avvii un cambio del serbatoio e non avvia il riempimento.

* **AAPS** creato e installato seguendo le istruzioni della pagina [Creare AAPS](../SettingUpAaps/BuildingAaps.md)

## Configurazione

### Seleziona il micro Equil

Apri il **menu** (☰) in alto a sinistra, scegli **[Configurazione](#Config-Builder-pump)** e sotto **Micro** seleziona **Equil**.

Dopo averlo selezionato, la scheda **Equil** mostra due pulsanti, **Impostazioni** e **Apri plugin**:

![Il plugin Equil selezionato in Configurazione > Micro](../images/v4/Pumps/equil_enabled.png)

**Apri plugin** (oppure **Gestisci** → **Micro**) apre la schermata del micro Equil. Prima dell'accoppiamento del micro, si presenta così:

![Schermata del micro Equil prima dell'accoppiamento](../images/v4/Pumps/equil_pump_screen.png)

### Impostazioni

Apri le impostazioni di Equil con **Impostazioni** sulla scheda **Equil**, oppure con l'icona a forma di ingranaggio in alto a destra nella schermata del micro.

![Impostazioni del driver Equil](../images/v4/Pumps/equil_settings.png)

* **Allarme batteria bassa**: ti avvisa quando la batteria del micro è bassa.
* **Allarme livello basso insulina**: ti avvisa quando l'insulina nel serbatoio è bassa.
* **Tono di allerta**: come ti avvisa il micro: **Muto**, **Solo vibrazione**, **Solo suoneria** o **Vibrazione e suoneria**.
* **Velocità del bolo**: quanto velocemente viene erogato un bolo: **1,5 U/min (standard)** o **3 U/min**. Un bolo più veloce può causare più allarmi di occlusione.

  Da **AAPS** 4.0.2 le velocità 6 U/min e 12 U/min non vengono più offerte. I test su un micro reale hanno mostrato che a queste velocità il micro eroga solo una parte del bolo. Se avevi scelto una di queste, **AAPS** imposta da solo la velocità su **3 U/min**.

![Le opzioni di Velocità bolo nelle impostazioni Equil](../images/v4/Pumps/equil_bolus_speed.png)

```{admonition} Max basal and max bolus on the patch
:class: note
Il micro patch rifiuta qualsiasi velocità basale superiore a un massimo che **AAPS** gli programma. **AAPS** prende il valore più alto tra la tua [impostazione](../SettingUpAaps/Preferences.md) **basale massima** e la velocità basale oraria più alta nel tuo **Profilo**, così il micro patch accetta sempre il tuo profilo e le basali temporanee richieste dal loop. **AAPS** invia al micro patch anche il bolo massimo consentito.

Quando cambi la **basale massima** o il **bolo massimo**, **AAPS** invia automaticamente i nuovi valori al micro patch. Vengono inviati anche a ogni cambio profilo. Non c'è nulla da impostare sul micro patch stesso.
```

### Accoppia il micro

Nella schermata del micro, premi **Accoppia**. Una procedura guidata ti accompagna in ogni passo. La riga di puntini in alto mostra a che punto sei.

Se Android chiede se **AAPS** può trovare e connettersi ai dispositivi nelle vicinanze, premi **Consenti**. **AAPS** ne ha bisogno per trovare il micro.

![Android che chiede il permesso di trovare i dispositivi nelle vicinanze](../images/Equil/activate1.png)

La procedura guidata ha questi passi. Premi **Avanti** per andare avanti, oppure **Annulla** per uscire dalla procedura.

1. **Profilo richiesto**: compare solo se non hai mai attivato un **Profilo** in **AAPS**. Seleziona il profilo da usare e premi **Attiva profilo**.
1. **Assembla micro**: assembla il micro, il serbatoio pieno e la batteria carica.

   ![Passo Assembla micro](../images/Equil/activate2.png)

1. **Trova Micro**: **AAPS** cerca i micro Equil nelle vicinanze. Seleziona il tuo micro dall'elenco.

   ![Passo Trova Micro con un micro Equil nell'elenco](../images/Equil/find_pump.png)
1. **Accoppia dispositivo**: puoi inserire una password di accoppiamento in **Imposta password di accoppiamento**. Deve essere lunga 4 caratteri, scelti tra `ABCDEF0123456789`. Premi **Associa**.

   ![Passo Accoppia dispositivo con la password di accoppiamento](../images/Equil/activate3.png)

1. **Seleziona Insulina**: compare solo se hai più di un'insulina configurata. Seleziona l'insulina nel serbatoio.
1. **Carica/Riempi**: il micro **non** deve essere sulla sua base. Premi **Carica/Riempi** e riempi il serbatoio finché non compare una goccia di insulina sulla punta dell'ago. Premi **Avanti**.

   ![Passo Carica/Riempi](../images/Equil/prime_fill.png)
1. **Rotazione del Sito**: compare solo se **Gestisci la rotazione del sito del micro** è attivo nelle impostazioni della rotazione del sito. Tocca il punto in cui applicherai il micro, oppure premi **Salta**.
1. **Collega micro**: collega il micro alla sua base.

   ![Passo Collega micro](../images/Equil/attach_pump.png)
1. **Riempi la cannula**: quando il micro è sulla base, premi **Spurga l'aria** per togliere l'aria dalla cannula. Premi **Avanti**.

   ![Passo Riempi la cannula con il pulsante Spurga l'aria](../images/Equil/prime_cannula.png)

1. **Conferma**: applica il micro sul corpo e premi **Termina**.

   ![Passo Conferma con il pulsante Termina](../images/Equil/confirm.png)

```{warning}
Se imposti una tua password di accoppiamento (consigliato per la tua sicurezza), conservala in un posto sicuro. La password viene salvata nel micro. Il micro la chiede a ogni nuovo accoppiamento, finché non lo disaccoppi correttamente in **AAPS**. Fino ad allora, il micro non può essere usato nemmeno con il controller palmare originale (PDA).
```

### Schermata del micro dopo l'accoppiamento

Dopo l'accoppiamento, la schermata del micro mostra questi pulsanti:

* **Aggiorna**: legge subito lo stato e lo storico del micro.
* **Sospendi** / **Riprendi erogazione**: ferma o riavvia l'erogazione di insulina.
* **Cambia Serbatoio**: ti guida a staccare il micro, montare un nuovo serbatoio (e, se serve, una nuova batteria), riempirlo e riattaccare il micro. Il primo passo chiede *Metterai anche un nuovo set di infusione (base e cannula)?*
  * **Sì, nuovo set di infusione**: scegli il sito, la cannula viene riempita e **AAPS** registra un cambio insulina e un cambio cannula.
  * **No, solo serbatoio o batteria**: la cannula non viene riempita e **AAPS** registra solo un cambio insulina. Da **AAPS** 4.0.2 la procedura guidata ha un passo **Spurga l'aria** prima che tu rimetta il micro sulla base: l'ago del micro è vuoto dopo il cambio. Il micro **non** deve essere sulla sua base. Premi **Spurga l'aria** finché non compare una goccia di insulina sulla punta dell'ago, poi premi **Avanti**. Se dopo il riempimento c'è già una goccia, premi direttamente **Avanti**.

  Dopo un cambio serbatoio il livello della batteria mostra **-** finché **AAPS** non lo rilegge dal micro.

  ![Il primo passo di Cambia Serbatoio chiede se c'è un nuovo set di infusione](../images/Equil/change_reservoir_question.png)

* **Storico**: mostra gli eventi registrati dal micro.
* **Disaccoppia dispositivo**: ti guida a staccare il micro e a disaccoppiarlo da **AAPS**. Questo ferma l'erogazione di insulina, riporta lo stantuffo del micro in fondo e cancella l'accoppiamento.

### Allarmi

* L'allarme di insulina bassa suona una volta a ogni livello (10 U, 5 U e 2 U) e quando il serbatoio è vuoto. L'allarme di batteria bassa suona una volta al 10% e una volta al 5%. Ogni livello suona solo una volta fino al successivo cambio serbatoio.
* Gli allarmi e gli arresti del micro vengono registrati anche come annunci nei trattamenti, all'ora in cui il micro li ha registrati, così puoi vedere in seguito quando e perché il micro si è fermato.
* Se il serbatoio si svuota durante un bolo, **AAPS** registra solo l'insulina erogata fino a quel momento e ti indica entrambe le quantità.

## Dove trovare aiuto

Il driver Equil è sviluppato dalla community su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione corrispondente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** sul canale *#AAPS* di [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra i [problemi già aperti](https://github.com/nightscout/AndroidAPS/issues); se il tuo non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS**, e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).
