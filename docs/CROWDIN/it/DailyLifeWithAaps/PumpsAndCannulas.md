# Micro e cannule

## Cambiare i set di infusione: serbatoi di insulina e cannule

La procedura descritta qui sotto vale solo per i micro con catetere e non per i micro patch come Omnipod, Medtrum Nano, Accu-Chek Solo ecc. Questa procedura viene a volte chiamata "cambio del set": il cambio "completo" include serbatoio dell'insulina e cannula, quello "parziale" riguarda solo la cannula.

I micro patch si riempiono e si preparano da soli nella loro procedura guidata di attivazione, e la loro cannula è già nel corpo. **AAPS** non offre il riempimento (priming) per questi micro: **Carica/Riempi** non compare nel pannello **Gestisci** né in QuickLaunch. L'eccezione è l'[Equil](../CompatiblePumps/Equil5.3.md), che si può staccare dalla sua base e riempire nell'aria. Vedi la pagina del tuo micro in [Micro compatibili](../Getting-Started/CompatiblePumps.md).

Il cambio fisico della cartuccia o del serbatoio non si può fare da **AAPS**: va fatto direttamente sul micro. Una volta finito, devi registrarlo a mano in **AAPS**.

(pumps-cannulas-changing-reservoir-and-cannula)=
### Guida per cambiare sia il serbatoio del micro sia la cannula

1. In **AAPS**, disconnetti il micro: tocca il cerchio della glicemia nella schermata principale per aprire la [modalità di esecuzione](#AapsScreens-loop-status) e seleziona **Disconnetti micro** per 1 ora. La freccia intorno al cerchio della glicemia diventa grigia con un simbolo di pausa, e la pillola del profilo mostra che il micro è disconnesso.

2. Cambia fisicamente il serbatoio di insulina: stacca fisicamente il micro dal corpo e cambia serbatoio/cartuccia e cannula seguendo le istruzioni del produttore.

3. Riempi il catetere e la cannula (priming): puoi farlo direttamente sul micro. Assicurati di eliminare tutte le bolle d'aria nel catetere.

4. Applica la nuova cannula sul corpo. Dopo che la cannula è inserita e l'ago è stato tolto, nella cannula applicata resta un piccolo spazio d'aria, che va riempito anch'esso. Per comunicarlo ad **AAPS** e riempire il sito: apri **Carica/Riempi** (nel pannello di stato espanso della schermata principale, nel pannello **Gestisci**, oppure come pulsante di [QuickLaunch](QuickLaunch.md)) e spunta **Registra cambio posizione cannula** e/o **Registra cambio cartuccia insulina**, a seconda di cosa hai cambiato. Ora premi la quantità predefinita per il riempimento della cannula (di solito circa 0,3 U, ma controlla che il valore sia giusto per la tua cannula) e seleziona **OK**. Leggi il messaggio di riepilogo e conferma il riempimento toccando **OK**.

   ![Carica/Riempi nel pannello Gestisci con un micro con catetere](../images/v4/Screens/manage_sheet_tube_pump.png)


5. Riconnetti il micro in **AAPS**: premi la spina grigia e seleziona **Riconnetti micro** per continuare con il loop.

### Informazioni utili sul cambio di insulina/cannula

* Registrare un cambio di posizione della cannula riporta Autosens al 100%. Azzera anche le età e gli indicatori di stato di cannula e insulina nella schermata principale di **AAPS**.

* Puoi impostare o modificare le quantità predefinite di riempimento nelle impostazioni **Carica/Riempi**: scrivi "prime" nella barra di ricerca della schermata principale per aprirle (vedi [Preferenze](../SettingUpAaps/Preferences.md)). Nel foglietto di istruzioni nella confezione delle cannule trovi quante unità servono per riempire la tua cannula (dipende dalla lunghezza dell'ago e del catetere).

* L'insulina erogata con la funzione di riempimento non viene considerata da **AAPS** nel calcolo dell'insulina attiva (IOB) ed è segnata nella [Cronologia trattamenti](#aaps-screens-treatments) come "Prime".
* **Carica/Riempi** funziona anche quando il micro è [disconnesso](#pumps-cannulas-disconnecting) in **AAPS**, quindi non devi ricollegare il micro prima di riempire un nuovo set. Viene rifiutato solo quando il micro stesso segnala di essere sospeso.

* **AAPS** non terrà conto nemmeno dell'insulina erogata con un bolo dal micro durante una disconnessione. Se fai un bolo direttamente dal micro mentre **AAPS** è disconnesso, quando riconnetti il micro puoi comunicare questa insulina (senza erogarla di nuovo) nella finestra **Insulina** (vedi [Registrare l'insulina erogata senza fare davvero un bolo](#pumps-cannulas-announce-insulin) più sotto).

### Problemi di cannula, sito di infusione, catetere e/o micro

Se sei sicuro di non aver ricevuto insulina per un certo periodo, anche se **AAPS** ha registrato il contrario, e sai esattamente quando è iniziato il problema (_ad es._ togli la cannula e vedi che si era piegata durante l'inserimento), puoi correggerlo in **AAPS**. Tieni presente che l'insulina potrebbe invece essere stata erogata, ma agire con lentezza per qualche motivo.

```{admonition} Caution - Risk of Hypoglycemia
:class: danger
Elimina un'erogazione di insulina da **AAPS** solo con ESTREMA prudenza, nel caso in cui l'insulina _sia_ stata davvero erogata, e controlla con attenzione la glicemia nelle 24 h successive.
```

Per togliere i boli e gli SMB che sai di non aver ricevuto, apri il **menu** (☰), seleziona [Cronologia trattamenti](#aaps-screens-treatments) e, nella scheda **CHO e boli**, elimina con prudenza i boli registrati a partire dal momento in cui è successo il problema. Questo corregge il valore dell'"insulina attiva" (IOB), fondamentale per i calcoli di **AAPS**: se torni alla schermata principale vedrai che l'IOB è diminuito. Tieni presente che non puoi eliminare l'insulina basale che **AAPS** calcola come erogata: **AAPS** continuerà quindi a tenerne conto.

Nei casi meno chiari di problemi di erogazione dell'insulina, _ad es._ perdite, occlusioni o tunneling, in cui non sei sicuro di quando sia iniziato il problema o pensi che una parte dell'insulina sia stata erogata, devi fare attenzione. Puoi accorgertene sentendo l'odore dell'insulina, vedendo il cerotto bagnato, notando glicemie alte o ricevendo un allarme. Non saprai mai quanta insulina è finita nella pelle (e potrebbe iniziare ad agire dopo un po'), quindi sarà difficile stabilire quanta insulina togliere dal valore attuale di "insulina attiva" (IOB). Una strategia è mettere in pausa il loop per 5 ore (o per la durata d'azione della tua insulina) dopo aver risolto il problema di erogazione, e poi riprendere il loop. Così l'IOB sarà corretto quando riprendi il loop.

(pumps-cannulas-disconnecting)=
## Disconnettere il micro per la doccia o per l'attività fisica

Se togli il micro per la doccia, il bagno, il nuoto, gli sport di contatto o altre attività, devi far sapere ad **AAPS** che non viene erogata insulina, così l'IOB resta corretto. Il micro può essere disconnesso dalla [modalità di esecuzione](#AapsScreens-loop-status) nella schermata principale: tocca il cerchio della glicemia e seleziona **Disconnetti micro** con la durata che ti serve. Se l'attività dura più del previsto, apri di nuovo la stessa finestra e scegli una nuova durata sotto **Disconnetti micro**: la disconnessione viene prolungata e la nuova durata parte da adesso. Non devi prima riconnettere il micro.

Mentre il micro è disconnesso non ricevi insulina, quindi dovresti riconnetterlo ogni due ore per recuperare la basale mancante. Puoi farlo riconnettendo il micro e facendo un bolo con le quantità di basale mancanti (_ad es._ delle ultime due ore) prima di disconnetterlo di nuovo. Questo aiuta a evitare una grave mancanza di insulina, che potrebbe portare a chetoacidosi diabetica (DKA). Se è scomodo riconnettere il micro durante l'attività (il sito della cannula è coperto, _ad es._ da una muta), valuta di fare invece un'iniezione con la penna. Puoi registrare questa iniezione manuale in **AAPS** e non serve farlo nel momento dell'iniezione (annota solo l'ora): quando riconnetti il micro puoi comunicare l'insulina e indicare l'ora in cui è stata davvero erogata.

(pumps-cannulas-announce-insulin)=
## Registrare l'insulina erogata senza fare davvero un bolo

Per registrare insulina erogata dal micro mentre **AAPS** era disconnesso, o insulina fatta con la penna: apri la [finestra Insulina](#aaps-screens-buttons-insulin) (**Trattamenti** nella barra di navigazione in basso, o un pulsante di Avvio Rapido), inserisci la quantità in unità e attiva **Il bolo sarà solo registrato (non erogato dal micro)**. Una riga **Ora** (impostata su **Ora**) ti permette poi di registrare l'ora reale dell'iniezione: puoi ignorarla se l'iniezione è recente. Se il bolo è stato fatto un po' di tempo fa, usa **-** per spostare indietro l'ora (_ad es._ -30 min), oppure apri la riga con la freccetta per scegliere data e ora esatte. **AAPS** terrà così conto della durata d'azione dell'insulina e calcolerà di conseguenza l'insulina ancora presente nel corpo.

Se usi **AAPS** come caregiver, puoi disconnettere (e riconnettere) il micro da remoto molto facilmente con un [comando SMS](../RemoteFeatures/SMSCommands.md), usando comandi come "pump disconnect 120" e "pump connect 120". La durata della disconnessione remota va da 1 a 120 min (in questo esempio è di 120 minuti). È molto utile se il telefono con **AAPS** è scomodo da raggiungere, per esempio perché è nella cintura del micro di un bambino che corre verso la piscina, oppure perché è sorvegliato (o usato) da un adolescente.

## Riconnettere il micro dopo l'attività

Dopo una disconnessione lunga (1 - 2 ore) è abbastanza comune che **AAPS** calcoli un IOB negativo. Quando riconnetti il micro, a seconda delle tue preferenze, della glicemia attuale, del cibo previsto o dell'attività successiva, puoi:

a) Riconnetti semplicemente il micro in **AAPS** (da grigio a verde, per il loop chiuso) e lascia che sia **AAPS** a ricominciare a erogare insulina

_oppure_

b) Se vuoi essere più aggressivo (per esempio perché stai andando verso l'iperglicemia), puoi aprire il [Calcolatore](#aaps-screens-bolus-wizard) e fare un bolo con zero carboidrati, per erogare subito come bolo l'insulina mancante calcolata.

Quale strategia preferire è molto personale, ed è meglio scoprirlo provando.


(Aapsscreens-site-rotation)=
## Rotazione del Sito

**Gestisci → Rotazione del Sito** apre la finestra Rotazione del Sito in modalità Vista:

- Con i due pulsanti in alto (icona della cannula e icona del sensore) puoi mostrare solo i siti delle cannule, solo i siti dei sensori, oppure entrambi
- Sono disponibili tutti gli eventi di cambio cannula e cambio sensore degli ultimi 45 giorni.
- Tocca un'area del corpo, o una voce nell'elenco sotto, per filtrare l'elenco e vedere solo le voci di quell'area. L'area selezionata viene evidenziata in verde chiaro.
- Tocca l'icona a **matita** accanto a una voce per aprire la vista Modifica e cambiare Posizione del sito, Freccia o Nota

![Modalità Vista](../images/SiteRotation/ViewMode.png)

- L'icona a **ingranaggio** (in alto a destra) apre le impostazioni: **Profilo utente per rotazione sito** apre una finestra in cui scegli **Uomo**, **Donna** o **Bambino**, mentre gli interruttori **Gestisci la rotazione del sito del micro** e **Gestisci la rotazione del sito del CGM** selezionano quali siti gestisci.

![Impostazioni](../images/SiteRotation/Settings.png)

![Finestra Profilo utente per rotazione sito](../images/SiteRotation/Type.png)

*Nota: questa impostazione decide se la finestra Rotazione del Sito (modalità modifica) si apre in automatico quando crei una nuova voce con il pulsante "Carica/Riempi" o con il pulsante "Inserimento sensore".*

- Per un cambio di sito fatto direttamente dal micro, devi aprire la modalità Vista e modificare la nuova voce per scegliere Posizione e Freccia

La modalità Modifica ti permette di scegliere Posizione, Freccia e Nota della voce selezionata:

- La voce che stai modificando è mostrata sotto le immagini del corpo, con la sua icona del tipo (cannula o sensore)
- Le viste frontale e posteriore sono affiancate: tocca l'area in cui l'hai applicato
- Quando hai selezionato un sito (evidenziato in verde), nella lista sotto vedi tutte le voci fatte in questo sito negli ultimi 45 giorni.

![Modalità Modifica](../images/SiteRotation/EditMode.png)

- Puoi aggiungere una freccia facoltativa toccando l'icona della freccia a destra della voce: la finestra **Seleziona Freccia** ti permette di indicare una posizione più precisa o l'orientamento del pod

![Posizione](../images/SiteRotation/EditModeSub.png)

- Puoi anche aggiungere una **Nota** sul sito selezionato
- Tocca l'icona **salva** (in alto a destra) per registrare il sito

Puoi filtrare in modo grafico sull'immagine, oppure cliccando un evento terapia nell'elenco Per togliere il filtro, clicca sull'immagine fuori da qualsiasi sito

![Filtro](../images/SiteRotation/Filtering.png)
