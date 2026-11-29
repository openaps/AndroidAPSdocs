# Micro AP550

_Microinfusore uAP 550S_

_Queste istruzioni servono a configurare AAPS e il tuo micro se usi uAP 550S. Il driver comunica con il micro tramite Bluetooth LE._

Il micro funziona con normali **batterie AAA**.

(AP550-Insulin-Pump-pairing-pump)=
## Accoppiamento del micro

* Nella schermata principale di AAPS premi il menu (☰) in alto a sinistra e vai su **Configurazione**.
* Nella sezione Micro seleziona **AP550**. ![Configurazione AP550 in AAPS](../images/AP550/configureBuilder.jpg)
* Si apre la schermata panoramica di AP550. Tocca la scheda della connessione, che mostra **"Micro non associato"**. Puoi anche premere il pulsante in basso **"Associa"**

  ![Panoramica di AP550 in AAPS, non associato](../images/AP550/unbound.jpg)

* Si avvia la procedura guidata di associazione. Puoi trovare il micro in due modi:

  1. **Scansione**: la procedura cerca i micro vicini per 15 secondi e li mostra con nome e numero seriale (il numero seriale del micro è sull'etichetta sul retro). Tocca il tuo micro nell'elenco.
  2. **Codice QR**: tocca "Scansione codice QR" e inquadra con la fotocamera il codice QR sul **retro del micro**. Il codice QR contiene il modello e il numero seriale. Poi AAPS cerca finché trova il micro con questo numero seriale.

  ![Procedura di associazione AP550, scansione](../images/AP550/pair.jpg)

* AAPS si connette al micro ("Connessione Bluetooth in corso...").
* **Inserisci il codice di associazione di 6 cifre mostrato sul micro.** Devi anche confermare il codice sul micro. Funziona come una normale associazione Bluetooth, per esempio tra telefono e autoradio. ![AP550, inserisci il codice di associazione](../images/AP550/Enter_pairing_code.jpg)
* Se il codice è sbagliato, puoi riprovare una volta. Dopo un secondo codice sbagliato la connessione si interrompe e ricominci dal passo della scansione.
* Quando l'associazione riesce, vedi "Associazione micro riuscita". Premi OK per tornare alla panoramica.

## Uso del micro

La password predefinita per entrare nel menu del micro è **211**.


### Sbloccare il micro

1. **Tocca due volte il cerchio sullo schermo** per accendere lo schermo.
2. Tocca il **pulsante di sblocco**.
3. **Scorri verso l'alto** per sbloccare. ![AP550, sblocco del micro](../images/AP550/unlock_the_pump.jpg)

### Pulsanti del micro

La tabella qui sotto mostra i pulsanti più comuni del micro AP550 e la funzione di ognuno. Una schermata può mostrare più pulsanti insieme; in questo caso l'immagine occupa più righe e ogni pulsante ha una sua riga di descrizione.

<table>
  <tr>
    <th>Pulsante</th>
    <th>Descrizione</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="pulsanti"></td>
    <td>1: Stop pump Injection (ferma l'infusione del micro)</td>
  </tr>
  <tr><td>2: bolus (bolo)</td></tr>
  <tr><td>3: basal (basale)</td></tr>
  <tr><td>4: Change the infusion set (cambia il set di infusione)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="pulsanti"></td>
    <td>1: Settings (impostazioni)</td>
  </tr>
  <tr><td>2: History (storico)</td></tr>
  <tr><td>3: Device Info (informazioni sul dispositivo)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="menu basale"></td>
    <td>1: Normal Basal Rate (velocità basale normale)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (velocità basale temporanea)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="pulsanti"></td>
    <td>1: Imposta una basale temporanea in percentuale.</td>
  </tr>
  <tr><td>2: Imposta una basale temporanea come velocità</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="pulsanti"></td>
    <td>1: Manual Bolus (bolo manuale)</td>
  </tr>
  <tr><td>2: Preset Bolus (bolo preimpostato)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="pulsanti"></td>
    <td>1: Alarm (allarme)</td>
  </tr>
  <tr><td>2: Time (ora)</td></tr>
  <tr><td>3: Infusion (infusione)</td></tr>
  <tr><td>4: Wireless (connessione senza fili)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="pulsanti"></td>
    <td>1: Bolus Settings (impostazioni del bolo)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (soglia serbatoio basso)</td></tr>
  <tr><td>3: Max basal (basale massima)</td></tr>
  <tr><td>4: Max bolus (bolo massimo)</td></tr>

</table>

### Cambio del serbatoio e del set di infusione

Il pulsante **Change the infusion set** (cambia il set di infusione) nel menu principale si usa ogni volta che bisogna aprire la linea di infusione. Ci sono due casi:

* l'insulina nel serbatoio è finita e il serbatoio va sostituito con uno nuovo:

  ![AP550, cambio del serbatoio, passi da 1 a 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, cambio del serbatoio, passi da 4 a 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, cambio del serbatoio, passi da 7 a 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, cambio del serbatoio, passi da 10 a 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, cambio del serbatoio, passi 13 e 14](../images/AP550/rewind_change_reservoir_5.jpg)

* il set di infusione (catetere e cannula) va sostituito:

  ![AP550, solo caricamento, passi da 1 a 3](../images/AP550/prime_only_1.jpg)

  ![AP550, solo caricamento, passi da 4 a 6](../images/AP550/prime_only_2.jpg)

  ![AP550, solo caricamento, passi da 7 a 9](../images/AP550/prime_only_3.jpg)

  ![AP550, solo caricamento, passi da 10 a 12](../images/AP550/prime_only_4.jpg)


### Allarmi del micro

Il micro mostra una schermata di allarme quando qualcosa richiede la tua attenzione. L'immagine qui sotto mostra gli allarmi come appaiono sul micro, insieme ai pulsanti che puoi premere. Ogni allarme è spiegato nella tabella.


<table>
  <tr>
    <th>Allarme</th>
    <th>Significato / cosa fare</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="allarmi del micro"></td>
    <td><strong>H1 Pump battery empty</strong>: le batterie AAA sono scariche. Sostituiscile subito.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong>: il micro ha rilevato un guasto del motore. Smetti di usare il micro e contatta il tuo fornitore.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong>: insulina esaurita. Impossibile completare l'infusione.</td></tr>
  <tr><td><strong>H4 Occlusion</strong>: il catetere o la cannula sono ostruiti. Controlla il set di infusione e sostituiscilo se serve.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong>: nessun serbatoio rilevato.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong>: il catetere si è staccato. Ricollega o sostituisci il set di infusione.</td></tr>
  <tr><td><strong>L3 Low battery</strong>: le batterie sono quasi scariche. Sostituiscile presto.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong>: l'insulina rimasta è sotto la soglia di allarme.</td></tr>
</table>

### Messaggi del micro

Oltre agli allarmi, il micro mostra anche dei **messaggi**: brevi schermate che ti chiedono di confermare un'azione o che ti informano sullo stato del micro. La tabella qui sotto mostra ogni schermata di messaggio e spiega cosa significa.


<table>
  <tr>
    <th>Messaggio</th><th>Significato</th>
    <th>Messaggio</th><th>Significato</th>
    <th>Messaggio</th><th>Significato</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="messaggio 1"></td>
    <td>Il dispositivo è rimasto spento troppo a lungo. Imposta di nuovo l'ora.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="messaggio 2"></td>
    <td>Il valore supera il massimo. Inseriscilo di nuovo.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="messaggio 3"></td>
    <td>Infuse ** U ** minuti fa.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="messaggio 4"></td>
    <td>Per questo bolo si possono infondere al massimo ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="messaggio 5"></td>
    <td>È stato raggiunto il limite dei boli in 4 ore: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="messaggio 6"></td>
    <td>È stato raggiunto il limite giornaliero dei boli: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="messaggio 7"></td>
    <td>Bolo interrotto. Controlla lo storico.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="messaggio 8"></td>
    <td>Con l'allarme attuale non è possibile riprendere l'infusione.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="messaggio 9"></td>
    <td>Bolo in corso. Non è possibile cambiare il set di infusione.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="messaggio 10"></td>
    <td>Basale temporanea in corso. Non è possibile cambiare il set di infusione.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="messaggio 11"></td>
    <td>Bolo in corso. Non è possibile modificare.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="messaggio 12"></td>
    <td>Basale temporanea in corso. Non è possibile modificare.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="messaggio 13"></td>
    <td>La dose è 0. Impossibile impostare.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="messaggio 14"></td>
    <td>Infusione in pausa. Vai alla schermata principale per riprendere l'infusione.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="messaggio 15"></td>
    <td>Tutte le infusioni sono in pausa. Non è possibile modificare.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="messaggio 16"></td>
    <td>Non è una batteria nuova.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="messaggio 17"></td>
    <td>Sostituisci la batteria.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="messaggio 18"></td>
    <td>Imposta di nuovo l'ora.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="messaggio 19"></td>
    <td>Imposta di nuovo i parametri del micro.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="messaggio 20"></td>
    <td>C'è un'operazione non terminata.</td>
  </tr>
</table>

## Schermata panoramica

La schermata panoramica di AP550 mostra lo stato del micro:

* Scheda della connessione in alto: toccala per **connettere** o **disconnettere**.
* Righe di informazioni: numero seriale, batteria, ultima connessione, unità giornaliere, serbatoio, velocità basale originale, incremento basale, incremento bolo, firmware, bolo massimo, basale massima.
* **Storico micro**: boli, basali temporanee, allarmi, riempimenti e altro. Questo storico viene dal micro stesso e resta sul telefono.
* **Ferma infusione micro / Riprendi infusione micro**: sospende o riprende il micro. Prima AAPS ti chiede di confermare.
* **Stato connessione**: un elenco delle connessioni e disconnessioni passate.
* **Attiva/disattiva suono micro**: disattiva o riattiva il suono del micro. Prima AAPS ti chiede di confermare.

## Impostazioni

Apri le impostazioni del micro da Configurazione (icona a forma di ingranaggio accanto ad AP550):

* **Mostra basale in percentuale**: il micro usa basali temporanee in percentuale (10 % – 300 %). Quando questa opzione è attiva, AAPS invia e mostra le basali temporanee in percentuale invece che in U/h.
* **Avviso rischio ipoglicemia**: il micro avvisa quando è probabile una glicemia bassa nel prossimo futuro. AAPS controlla il rischio una volta al giorno e dopo ogni bolo.
* **Disaccoppia**: dimentica il micro.

## Limiti del bolo

Il micro e il driver limitano la quantità di insulina che si può erogare:

* Bolo singolo massimo: si imposta sul micro.
* **Limite totale dei boli in 4 ore**: 2 volte il bolo massimo del micro.
* **Limite totale giornaliero dei boli**: 4 volte il bolo massimo del micro.

AAPS blocca un bolo che supererebbe uno di questi limiti.

## Errori e allarmi

### Errori durante l'erogazione di insulina

Se la connessione si perde mentre è in corso un bolo (per esempio se ti allontani dal telefono), AAPS mostra un messaggio che ha perso la comunicazione con il micro e ti chiede di **controllare sul micro quanto bolo è stato davvero erogato**. La quantità reale viene letta dal micro alla connessione successiva.

### Codici di errore di erogazione

Quando un'erogazione non riesce, il micro riporta un codice. I più importanti:

| Codice | Significato                                                                       |
| ------ | --------------------------------------------------------------------------------- |
| 01     | Infusione messa in pausa a mano                                                   |
| 03     | Motore del micro anomalo                                                          |
| 04     | Batteria del micro scarica                                                        |
| 05     | Raggiunto il limite giornaliero di dose                                           |
| 06     | Occlusione (linea del micro ostruita)                                             |
| 07     | Serbatoio vuoto                                                                   |
| 08     | Distacco della linea                                                              |
| 09     | Bolo oltre il massimo del micro                                                   |
| 10     | Batteria scarica, oppure sul micro è già in corso un bolo o una basale temporanea |
| 12     | Errore di comunicazione, ricollega il micro                                       |

### Problemi di connessione

Mentre AAPS cerca di raggiungere il micro, te lo ricorda ogni pochi minuti:

1. Verifica che il micro sia nel raggio di ricerca.
2. Verifica che il Bluetooth del micro e del telefono sia attivo.

Se AAPS non riceve dati glicemici per più di 10 minuti, mostra una notifica ("Dati glicemici AAPS persi") così puoi controllare la connessione.

### Profilo basale non corrispondente

Se il profilo basale sul micro non corrisponde al profilo in AAPS, il micro riporta la sua velocità (per esempio "velocità basale micro: 0,80 U/h, reimposta il profilo"). Invia di nuovo il tuo profilo da AAPS.

## Disaccoppiare e cambiare telefono

* **Disaccoppia**: nelle impostazioni del micro premi "Disaccoppia" e conferma. Il driver dimentica l'indirizzo e il numero seriale del micro. Il micro resta associato nelle impostazioni Bluetooth di Android; se vuoi, puoi rimuoverlo anche da lì.
* **Associare un altro micro**: basta avviare di nuovo la procedura di associazione. L'associazione di un nuovo micro sostituisce la vecchia registrazione, e lo storico del vecchio micro non viene unito.
* **Cambiare telefono**: disaccoppia sul vecchio telefono (o semplicemente associa di nuovo), poi [esporta le impostazioni](../Maintenance/ExportImportSettings.md) sul vecchio telefono, installa AAPS sul nuovo telefono e [importa le impostazioni](../Maintenance/ExportImportSettings.md). Se la connessione non torna, associa di nuovo il micro come descritto [sopra](#AP550-Insulin-Pump-pairing-pump).

## Viaggi attraverso fusi orari con AP550

AP550 non supporta cambi di orario oltre le 24 ore. Se viaggi attraverso fusi orari, AAPS aggiorna l'ora del micro alla connessione successiva, dopo che l'ora del telefono è cambiata. Se la differenza è oltre le 24 ore, AAPS ti chiede prima di controllare l'ora sul telefono e sul micro.

Ricorda che i cambi di orario sul micro possono causare registrazioni sbagliate della basale nello storico del micro. Vedi anche [Viaggi attraverso fusi orari con i micro](#timezone-traveling-with-pumps).