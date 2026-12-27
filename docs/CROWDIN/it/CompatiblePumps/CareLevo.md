# CareLevo

Il CareLevo è un micro patch senza tubo prodotto da CareMedi. Ogni patch contiene fino a 300 U di insulina e si indossa per un massimo di 7 giorni (168 ore). Comunica con **AAPS** tramite il Bluetooth del telefono, senza altri dispositivi.

```{admonition} New driver
:class: warning
Il driver CareLevo è nuovo in **AAPS**. Leggi tutta questa pagina prima di attivare la tua prima patch e tieni a portata di mano le istruzioni per l'uso del micro.
```

La dose più piccola che la patch può erogare è 0,05 U. Imposta le velocità basali nel **Profilo** con un minimo di 0,05 U/h e a passi di 0,05 U/h, altrimenti l'insulina prevista dal **Profilo** e quella erogata dalla patch differiscono leggermente. **AAPS** usa le velocità basali accettate dalla patch.

```{contents} Table of contents
:depth: 1
:local: true
```

## Funzioni del micro con AAPS

* Comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza bisogno di un dispositivo di comunicazione aggiuntivo.
* Boli a passi di 0,05 U.
* Velocità basali da 0,05 U/h a 15 U/h a passi di 0,05 U/h, con segmenti basali di 30 minuti.
* Basali temporanee impostate come velocità assoluta, fino a 12 ore.
* Bolo esteso fino a 8 ore.
* I cambi di ora legale e di fuso orario vanno gestiti a mano. La patch ti avvisa quando cambia il fuso orario.

## Configurazione del micro

1. Apri il **menu** (☰) in alto a sinistra nella schermata principale di **AAPS** e seleziona **Configurazione**.
1. Seleziona **Carelevo** nella sezione Micro.
1. Premi il tasto Indietro per tornare alla schermata principale.

![Il plugin Carelevo selezionato in Configurazione > Micro](../images/v4/Pumps/carelevo_enabled.png)

## Impostazioni

Apri la schermata del micro con **Gestisci → Micro** (oppure **Configurazione → Micro → Apri plugin**).

Apri le impostazioni di CareLevo premendo l'icona **Impostazioni** (ingranaggio) in alto a destra. Ci sono tre impostazioni:

![Impostazioni del driver Carelevo](../images/v4/Pumps/carelevo_settings.png)

### Impostazione notifica insulina bassa

La patch ti avvisa quando l'insulina rimasta nel serbatoio raggiunge la quantità scelta. Si può impostare da 20 U a 50 U a passi di 5 U. Il valore predefinito è 30 U. Indipendentemente da questa impostazione, quando restano meno di 10 U la patch lancia un allarme critico e smette di erogare insulina.

### Impostazioni Notifiche Uso Patch

La patch ti avvisa quando è stata indossata per il numero di ore scelto, così puoi pianificare il cambio. Si può impostare da 24 a 167 ore. Il valore predefinito è 116 ore.

### Allarme Info Patch

Quando è attivo, la patch emette un segnale acustico all'inizio e alla fine di un bolo, di un bolo esteso o di una basale temporanea. Il valore predefinito è disattivato.

## La schermata del micro

![Schermata del micro Carelevo senza una patch attiva](../images/v4/Pumps/carelevo_pump_screen.png)

La schermata del micro mostra lo **Stato bluetooth** (Nessuna Patch Attiva, Disconnesso o Connesso), il **Numero di serie** della patch, l'**Ora di attivazione** e la **Scadenza**, la **Velocità basale** e la **Velocità basale temporanea** attuali, l'**Insulina Rimanente** (rimanente / riempita), il **Tempo rimanente patch** e l'**Insulina totale erogata**.

I pulsanti dipendono dallo stato della patch:

* **Attiva patch**: avvia l'attivazione di una nuova patch, vedi sotto.
* **Guida All'Insulina**: mostra i dodici passi per riempire una patch di insulina.
* **Sospendi erogazione** / **Riprendi l'erogazione**: mette in pausa e riavvia l'erogazione di insulina, vedi sotto.
* **Scarta patch**: ferma la patch in uso così se ne può attivare una nuova.

## Attivare una patch

Prima di iniziare, controlla che in **AAPS** sia attivo un **Profilo** e che il Bluetooth sia acceso. Dopo l'accensione, la patch va attivata entro un tempo limitato; se il tempo scade, la patch lancia un allarme **Timeout Applicazione Patch** e non si può usare.

Premi **Attiva patch** nella schermata del micro e segui i passi. Puoi annullare in qualsiasi momento prima dell'inserimento dell'ago; quello che hai inserito viene scartato.

### Seleziona l'insulina

Conferma l'insulina che usi. La patch richiede insulina ad azione rapida U-100.

### Riempi la patch di insulina

Riempi la patch con 50-300 U, in base a quanto tempo la indosserai. Premi **Guida All'Insulina** se ti servono le istruzioni per il riempimento. Poi tocca **Avanti** e imposta la quantità di insulina che hai caricato; **AAPS** la usa per mostrare l'insulina rimanente. La **Guida All'Insulina** usa circa 1 mL di aria e 1 mL di insulina per preparare la siringa, come nell'app ufficiale.

### Collega la patch

1. Estrai la patch dal blister e togli il cappuccio dell'ago.
1. Premi il pulsante di accensione della patch per più di un secondo. Dopo il segnale acustico, tocca **Cerca patch**.
1. Quando la patch trovata è quella giusta, tocca **Conferma**. Se non lo è, tocca **Riscansiona**.

### Controllo di sicurezza

Quando la patch è connessa, premi **Controllo di sicurezza**. La patch esegue un autotest e si riempie. Controlla che si sia formata una goccia di insulina sulla punta dell'ago. Se non vedi nessuna goccia, premi **Riprova**. Quando il controllo è completo, premi **Avanti**.

### Sito e applicazione della patch

1. Seleziona il sito in cui indosserai la patch.
1. Pulisci bene il sito con un tampone imbevuto di alcol.
1. Togli la pellicola adesiva e applica la patch sulla pelle, con il puntino segnato rivolto verso l'alto.
1. Premi **Avanti** quando la patch è applicata.

### Inserisci l'ago

1. Ruota il cappuccio di sicurezza nella direzione della freccia e toglilo.
1. Premi fino in fondo il pulsante dell'applicatore e tienilo premuto per 10 secondi. Quando l'ago è inserito, senti un segnale acustico.
1. Rimuovi l'applicatore e premi **Conferma Inserimento**.

Se l'inserimento non riesce, **AAPS** ti dice quanti tentativi restano. Quando non restano tentativi, la patch lancia un allarme **Errore inserimento ago** e va sostituita.

L'erogazione di insulina inizia appena l'inserimento è confermato.

## Messaggi sul bolo

Se la patch rifiuta un bolo, **AAPS** ti dice il motivo. Per esempio *Impossibile erogare il bolo. Bolo disponibile: 2,8 U* significa che la patch può erogare adesso solo quella quantità.

Se fermi un bolo e la patch non conferma l'arresto, **AAPS** aspetta che il bolo finisca e registra la quantità indicata dalla patch. Se un bolo non è stato registrato (per esempio perché è stato fermato mentre era in corso), **AAPS** lo aggiunge dal totale della patch e ti chiede di controllare l'IOB prima di riprovare.

## Sospendere e riprendere l'erogazione di insulina

Premi **Sospendi erogazione** nella schermata del micro e seleziona per quanto tempo l'erogazione deve restare in pausa: da 30 minuti a 4 ore, a passi di 30 minuti. L'erogazione non riprende da sola: quando la pausa finisce, la patch lancia un avviso **Avvia Insulina**. Premi **Riprendi l'erogazione** nella schermata del micro, oppure **Avvia Insulina** nell'avviso, e conferma.

## Scartare una patch

Premi **Scarta patch** nella schermata del micro e conferma. L'erogazione di insulina si ferma e la patch non si può più usare. Togli la patch dal corpo e attivane una nuova.

Quando un allarme critico ha fermato la patch, l'allarme offre invece **Disattiva patch**. Premendolo, la patch viene scartata allo stesso modo.

Se la patch non è raggiungibile, puoi comunque scartarla. **AAPS** la rimuove e smette di contare la sua basale temporanea e il suo bolo esteso, ma alla patch non è stato detto di fermarsi. **AAPS** ti avvisa: *Non è stato possibile raggiungere la patch. È stata rimossa da AAPS ma non fermata, e potrebbe ancora erogare insulina. Toglila.* Togli subito la patch dal corpo.

(carelevo-alarms-and-notifications)=

## Allarmi e notifiche

La patch segnala eventi su tre livelli. Tutti sono mostrati come notifiche di **AAPS**.

### Allarmi critici

L'erogazione di insulina si è fermata. Agisci subito:

* **Insulina Bassa**: restano meno di 10 U. Disattiva la patch e cambiala.
* **Patch scaduta**: la patch ha raggiunto la fine della sua durata. Disattiva la patch e cambiala.
* **Batteria scarica**: scarta la patch e cambiala.
* **Temperatura Alta/Bassa**: spostati in un ambiente con una temperatura adatta, tra 40 ℉ e 99 ℉ (4.4 ℃ e 37.2 ℃).
* **Auto off**: la patch si è fermata perché l'avviso Auto off è stato ignorato. Premi **Avvia Insulina** per riavviare l'erogazione basale.
* **Timeout Applicazione Patch**, **Autodiagnosi Non Riuscita**, **Errore patch**, **Occlusione** e **Errore inserimento ago**: disattiva la patch e cambiala.

### Avvisi

L'erogazione di insulina continua, ma qualcosa richiede la tua attenzione:

* **Insulina Bassa**: il serbatoio ha raggiunto la quantità impostata in **Impostazione notifica insulina bassa**. Preparati a cambiare la patch.
* **La patch scadrà presto** e **Durata operativa della patch scaduta**: cambia la patch.
* **Batteria quasi scarica**: preparati a cambiare la patch.
* **Temperatura Alta/Bassa**: l'erogazione è in pausa finché la patch non torna tra 40 ℉ e 99 ℉ (4,4 ℃ e 37,2 ℃).
* **Auto off**: tocca **OK**. Se viene ignorato, l'avviso diventa un allarme critico e l'erogazione si ferma.
* **Attivazione patch incompleta**: tocca **OK** per completare l'attivazione.
* **Avvia Insulina**: la pausa che hai impostato è terminata. Tocca **Avvia Insulina** per riprendere l'erogazione.
* **Attiva Bluetooth** e **BLE Non Connesso**: il telefono non riesce a raggiungere la patch. Accendi il Bluetooth o controlla la connessione con la patch.

### Informazioni

Solo a titolo informativo: **Insulina Bassa**, **Notifica durata uso patch** (è trascorso il tempo impostato in **Impostazioni Notifiche Uso Patch**), **Notifica Controllo Patch**, **Cambio Fuso Orario** e **Controlla Glicemia** (a un orario impostato dopo un bolo).

La patch segnala anche quando parte o finisce la sua funzione di sospensione per glicemia bassa (**LGS**). **AAPS** non usa questa funzione; il loop gestisce da solo la glicemia bassa.

## Dove trovare aiuto

Segnala i problemi del driver CareLevo sulla [pagina delle segnalazioni GitHub di AAPS](https://github.com/nightscout/AndroidAPS/issues) o nei canali della community di AAPS, vedi [Dove posso trovare aiuto?](../GettingHelp/WhereCanIGetHelp.md).
