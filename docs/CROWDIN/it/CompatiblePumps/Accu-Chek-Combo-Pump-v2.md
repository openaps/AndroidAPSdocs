# Accu-Chek Combo

**Questo software fa parte di una soluzione fai da te (DIY) e non è un prodotto, ma richiede che TU lo legga, lo impari e capisca il sistema, compreso come si usa. Non gestisce il diabete al posto tuo, ma ti permette di migliorare il tuo diabete e la tua qualità di vita se sei disposto a dedicargli il tempo necessario. Non avere fretta, concediti il tempo per imparare. Sei l'unico responsabile di quello che farai con questo software.**

```{admonition} Accu-Chek Combo is being phased out
:class: note

Roche si ritira dal mercato dei micro per insulina per concentrare la sua offerta sul diabete sul CGM Accu-Chek SmartGuide. Ha comunicato la fine delle vendite dei micro Accu-Chek Combo e Accu-Chek Insight; anche la micropompa Accu-Chek Solo, l'ultima rimasta, viene dismessa (ultime consegne in Germania a fine 2025). Il cambiamento avviene per regioni, a partire dalla Germania, e ci si aspetta che seguano gli altri mercati europei. Se usi questo micro, pianifica per tempo il passaggio a un micro supportato.
```

```{contents} Table of contents
:depth: 1
:local: true
```

## Funzioni del micro con AAPS

* Comunica con **AAPS** tramite il Bluetooth nativo del telefono, senza bisogno di un dispositivo di comunicazione aggiuntivo.
* Gestione automatica di ora legale e fuso orario.

## Requisiti hardware e software

* Un Roche Accu-Chek Combo (qualsiasi firmware, funzionano tutti).
* Un dispositivo Smartpix o Realtyme insieme al software 360 Configuration Software per configurare il micro. (Roche invia gratuitamente ai suoi clienti, su richiesta, i dispositivi Smartpix e il software di configurazione.)
* Un telefono compatibile con Android 12 o più recente. Vedi le [note di rilascio](#maintenance-android-version-aaps-version) per i dettagli.
* L'app **AAPS** installata sul telefono.

Alcuni telefoni possono funzionare meglio di altri, a seconda della qualità del supporto Bluetooth e del fatto che abbiano o no una logica di risparmio energetico aggiuntiva e molto aggressiva. Un elenco di telefoni si trova nella pagina [Telefoni](#Phones-list-of-tested-phones). Tieni presente che questo elenco non è completo e riflette l'esperienza personale degli utenti. Ti invitiamo a inserire anche la tua esperienza e ad aiutare così gli altri (in questi progetti conta restituire agli altri quello che si riceve).

(combov2-before-you-begin)=
## Prima di iniziare

**PRIMA LA SICUREZZA** - non provare questa procedura in un ambiente in cui non puoi rimediare a un errore. Tieni a portata di mano il dispositivo Smartpix / Realtyme e il 360 Configuration Software. Prevedi circa un'ora per configurare tutto e controllare che tutto funzioni correttamente.

Tieni presenti questi limiti:

* Il bolo esteso e il bolo multiwave al momento non sono supportati (puoi usare invece i [Carboidrati estesi (eCarbs)](../DailyLifeWithAaps/ExtendedCarbs.md)).
* È supportato un solo profilo basale (il primo).
* La basale più bassa nel tuo **Profilo** è 0,05 U/h. **AAPS** rifiuta un **Profilo** con una velocità più bassa. Il Combo arrotonda le basali ai suoi passi (0,01 U/h sotto 1 U/h, 0,05 U/h fino a 10 U/h, 0,1 U/h sopra). **AAPS** usa le velocità che il micro eroga davvero.
* Le basali temporanee sono limitate al 500% della basale attuale. **AAPS** tiene conto di questo limite.
* Il loop è disattivato se il profilo attualmente attivo sul micro non è il profilo n. 1. Questo continua finché il profilo n. 1 non viene reso quello attivo; quando succede, alla connessione successiva di AAPS (da sola dopo un po' oppure perché tocchi **Aggiorna** sulla schermata del micro Accu-Chek Combo) vedrà che il profilo n. 1 è quello attuale e riattiverà il loop.
* Se il loop chiede di annullare una TBR in corso, il Combo imposta invece una TBR del 90% o del 110% per 15 minuti. Questo perché annullare davvero una TBR causa sul micro un avviso con molte vibrazioni, che non possono essere disattivate.
* La stabilità della connessione Bluetooth varia da telefono a telefono e causa avvisi "micro irraggiungibile", cioè non si riesce più a stabilire la connessione con il micro. Se si verifica questo errore, assicurati che il Bluetooth sia attivo, tocca **Aggiorna** nella schermata del micro (**Gestisci** > **Micro**) per vedere se era un problema momentaneo e, se ancora non si stabilisce una connessione, riavvia il telefono: di solito risolve.
* C'è un altro problema in cui il riavvio non aiuta, ma bisogna premere un tasto sul micro (che resetta lo stack Bluetooth del micro) prima che il micro accetti di nuovo connessioni dal telefono.
* Evita di impostare una TBR sul micro, perché il loop assume il controllo delle TBR. Rilevare una nuova TBR sul micro può richiedere fino a 20 minuti e l'effetto della TBR viene considerato solo dal momento in cui viene rilevata: nel caso peggiore ci possono essere 20 minuti di TBR che non sono riflessi nell'IOB.

Il driver è attualmente scritto per supportare queste lingue sul Combo. (Non c'entra con la lingua di AAPS: è la lingua mostrata sull'LCD del Combo stesso.)

* Inglese
* Spagnolo
* Francese
* Italiano
* Russo
* Turco
* Polacco
* Ceco
* Ungherese
* Slovacco
* Rumeno
* Croato
* Olandese
* Greco
* Finlandese
* Norvegese
* Portoghese
* Svedese
* Danese
* Tedesco
* Sloveno
* Lituano

**Importante**: se il tuo micro è impostato su una lingua che non è in questo elenco, contatta gli sviluppatori e imposta il micro su una lingua di questo elenco. Altrimenti il driver non funzionerà correttamente.

## Configurazione del telefono

È molto importante assicurarsi che le ottimizzazioni della batteria siano disattivate. AAPS rileva già da solo quando è soggetta a queste ottimizzazioni e chiede nella sua interfaccia di disattivarle. Ma sui telefoni Android moderni il Bluetooth _stesso_ è un'app (un'app di sistema). E di solito quell'"app Bluetooth" viene eseguita _con le ottimizzazioni della batteria attive per impostazione predefinita_. Per questo il Bluetooth può smettere di rispondere quando il telefono vuole risparmiare energia, perché chiude l'app Bluetooth. Quindi anche nelle impostazioni di quell'app di sistema Bluetooth le ottimizzazioni della batteria devono essere disattivate. Purtroppo il modo di trovare l'app di sistema Bluetooth cambia da telefono a telefono. In Android standard vai su Settings -> Apps -> See all N apps (N = il numero di app sul tuo telefono). Poi apri il menu in alto a destra e tocca "Show system" o "Show system apps" o "All apps". Ora, nell'elenco di app appena esteso, cerca un'app "Bluetooth". Selezionala e, nella sua schermata "App info", tocca "Battery". Qui disattiva le ottimizzazioni della batteria (a volte chiamate "battery usage").

## Configurazione del Combo

* Configura il micro con l'Accu-Chek 360 Configuration Software. Se non hai il software, contatta l'assistenza telefonica di Accu-Chek. Di solito inviano agli utenti registrati un CD con il "360° Pump Configuration Software" e un dispositivo di connessione USB-infrarossi SmartPix (va bene anche il dispositivo Realtyme, se lo hai).

  - **Impostazioni obbligatorie** (segnate in verde negli screenshot):

     * Imposta o lascia la configurazione del menu su "Standard": sul micro compaiono così solo i menu e le azioni supportati e vengono nascosti quelli non supportati (bolo esteso/multiwave, più basali), che limitano il loop perché con essi non è possibile usare il loop in modo sicuro.
     * Verifica che il _Quick Info Text_ sia impostato su "QUICK INFO" (senza virgolette, lo trovi in _Insulin Pump Options_).
     * Imposta la _Maximum Adjustment_ della TBR al 500%
     * Disattiva _Signal End of Temporary Basal Rate_
     * Imposta la _Duration increment_ della TBR a 15 min
     * Attiva il Bluetooth

  - **Impostazioni consigliate** (segnate in blu negli screenshot)

     * Imposta l'allarme di cartuccia quasi vuota come preferisci
     * Imposta un bolo massimo adatto alla tua terapia, per proteggerti da eventuali errori del software
     * Allo stesso modo imposta la durata massima della TBR come misura di sicurezza. Consenti almeno 3 ore, perché l'opzione per scollegare il micro per 3 ore imposta lo 0% per 3 ore.
     * Attiva il blocco tasti sul micro per evitare di fare boli dal micro, soprattutto se il micro è stato usato prima e fare il bolo rapido era un'abitudine.
     * Imposta il timeout del display a 5,5 e il timeout del menu a 5, cioè il minimo. Così AAPS può riprendersi più in fretta dalle situazioni di errore e si riducono le vibrazioni che possono verificarsi durante questi errori

  ![Schermata delle impostazioni del menu utente](../images/combo/combo-menu-settings.png)

  ![Schermata delle impostazioni TBR](../images/combo/combo-tbr-settings.png)

  ![Schermata delle impostazioni del bolo](../images/combo/combo-bolus-settings.png)

  ![Schermata delle impostazioni della cartuccia di insulina](../images/combo/combo-insulin-settings.png)

## Attivare il driver e accoppiarlo con il Combo

* Apri il **menu** (☰) in alto a sinistra, vai su [**Configurazione** > **Micro**](../SettingUpAaps/ConfigBuilder.md) e seleziona **Accu-Chek Combo**.

  ![Configurazione > Micro con il plugin Accu-Chek Combo](../images/v4/Configuration/configuration_pump_list_1.png)

  Dopo la selezione, la scheda **Accu-Chek Combo** mostra due pulsanti, **Impostazioni** e **Apri plugin**:

  ![Il plugin Accu-Chek Combo selezionato in Configurazione > Micro](../images/v4/Pumps/accu_chek_combo_enabled.png)

  **Impostazioni** apre le impostazioni del driver Accu-Chek Combo (vedi [Impostazioni](#combov2-preferences) qui sotto):

  ![Impostazioni del driver Accu-Chek Combo](../images/v4/Pumps/accu_chek_combo_settings.png)

  **Apri plugin** (oppure **Gestisci** > **Micro**) apre la schermata del micro Accu-Chek Combo. Prima dell'accoppiamento mostra **Non accoppiato a un micro**:

  ![Schermata del micro Accu-Chek Combo prima dell'accoppiamento](../images/v4/Pumps/accu_chek_combo_pump_screen.png)

* Nella schermata del micro tocca **Accoppiamento**. Si apre la schermata **Accoppia micro**. Segui i passi mostrati sullo schermo, poi tocca **Avvia accoppiamento**. Quando Android chiede il permesso di rendere il telefono visibile ad altri dispositivi Bluetooth, tocca **Consenti**. Alla fine il Combo mostra sul suo schermo un PIN di accoppiamento di 10 cifre e **AAPS** te lo chiede. Inserisci quel PIN nel campo **PIN a 10 cifre**.

  ![La schermata Accoppia micro con il pulsante Avvia accoppiamento](../images/combo/combov2-pairing-screen-1.png)

  ![Android che chiede di rendere il telefono visibile ad altri dispositivi Bluetooth](../images/combo/combov2-pairing-bt-visible-prompt.png)

  ![Accoppiamento Combo in corso, ricerca del micro](../images/combo/combov2-pairing-screen-2.png)

  Le immagini seguenti vengono da una versione precedente di **AAPS**. I passi e i testi sono gli stessi, ma le schermate hanno un aspetto leggermente diverso.

  ![Schermata di accoppiamento del Combo 3](../images/combo/combov2-pairing-screen-3.png)

  ![Schermata di accoppiamento del Combo 4](../images/combo/combov2-pairing-screen-4.png)

  ![Schermata di accoppiamento del Combo 4](../images/combo/combov2-pairing-screen-5.png)

* Se il PIN viene inserito in modo errato, **AAPS** mostra **Il PIN non ha funzionato. Controlla se c'è stato un errore di battitura. Se continua ad accadere, annulla e riprova l'accoppiamento.**

  ![Schermata di accoppiamento del Combo 3](../images/combo/combov2-pairing-screen-incorrect-pin.png)

* Quando compare **Accoppiato al Combo con successo**, tocca **OK**. Torni alla schermata del micro, che ora mostra lo stato del micro (vedi [Contenuto della schermata del micro Accu-Chek Combo](#combov2-tab-contents) qui sotto). Il pulsante **Accoppiamento** viene sostituito da **Disaccoppia**.

* Per verificare la configurazione (con il micro **scollegato** da qualsiasi cannula, per sicurezza!) usa AAPS per impostare una TBR del 500% per 15 min e fai un bolo. Il micro dovrebbe ora avere una TBR in corso e il bolo nello storico. Anche AAPS dovrebbe mostrare la TBR attiva e il bolo erogato.

* Sul Combo si consiglia di attivare il blocco tasti per evitare di fare boli dal micro, soprattutto se il micro è stato usato prima e usare la funzione "bolo rapido" era un'abitudine.

## Note sull'accoppiamento

L'Accu-Chek Combo è stato sviluppato prima dell'uscita del Bluetooth 4.0 e solo un anno dopo la prima versione di Android. Per questo il suo modo di accoppiarsi con altri dispositivi non è compatibile al 100% con il modo in cui si fa oggi in Android. Per superare del tutto il problema, AAPS avrebbe bisogno di permessi a livello di sistema, disponibili solo per le app di sistema. Queste app sono installate nel telefono dai produttori: gli utenti non possono installare app di sistema.

La conseguenza è che l'accoppiamento non andrà mai al 100% senza problemi. In particolare, durante l'accoppiamento la finestra Android per il PIN Bluetooth può comparire per un attimo e sparire da sola. A volte però resta sullo schermo e chiede un PIN di 4 cifre. (Non confonderlo con il PIN di accoppiamento del Combo, di 10 cifre.) Non inserire nulla, premi solo Annulla. Se l'accoppiamento non continua, segui le istruzioni sullo schermo per ripetere il tentativo.

(combov2-tab-contents)=
## Contenuto della schermata del micro Accu-Chek Combo

Per aprire la schermata del micro vai su **Gestisci** > **Micro**. Dopo l'accoppiamento mostra queste informazioni (gli elementi sono elencati dall'alto in basso):

![Schermata del micro Accu-Chek Combo con accoppiamento (versione precedente di AAPS)](../images/combo/combov2-tab-with-pairing.png)

1. **Stato driver**: il driver può trovarsi in uno di questi stati:
   - **Disconnesso**: non c'è connessione Bluetooth; il driver è in questo stato per la maggior parte del tempo e si connette al micro solo quando serve - così si risparmia energia
   - **Connessione**
   - **Controllo micro**: il micro è connesso, ma il driver sta eseguendo controlli di sicurezza per assicurarsi che tutto sia a posto e aggiornato
   - **Pronto**: il driver è pronto ad accettare comandi da AAPS
   - **Sospeso**: il micro è sospeso (sul Combo compare come "stopped")
   - La descrizione del comando in esecuzione, per esempio **Impostazione profilo basale** o **Aggiornamento stato micro**
   - **Errore**: si è verificato un errore; la connessione è stata chiusa e qualsiasi comando in corso è stato interrotto
2. **Ultima connessione**: quanti minuti fa il driver si è connesso al Combo con successo; se supera i 30 minuti, questa voce è mostrata in rosso
3. **Batteria**: livello della batteria; il Combo indica solo **Carica**, **Bassa** o **Scarica** e non offre nulla di più preciso (come una percentuale), quindi qui si vedono solo questi tre livelli
4. **Serbatoio**: quante UI ci sono ora nel serbatoio del Combo
5. **Ultimo bolo**: quanti minuti fa è stato erogato l'ultimo bolo; se dopo l'avvio di AAPS non ne è stato erogato nessuno, non viene mostrato
6. **Basale temporanea**: dettagli sulla basale temporanea attiva; se non ce n'è nessuna, non viene mostrato
7. **Velocità basale originale**: la basale originale attualmente attiva ("originale" significa la basale senza alcuna TBR attiva che ne modifichi il fattore)
8. **Numero seriale**: numero di serie del Combo come indicato dal micro (corrisponde al numero di serie sul retro del Combo)
9. **Indirizzo bluetooth**: l'indirizzo Bluetooth del Combo di 6 byte, mostrato nel formato `XX:XX:XX:XX:XX:XX`

Mentre il driver sta facendo qualcosa (per esempio impostando un profilo basale), un riquadro sotto l'elenco descrive l'attività in corso, con una sottile barra di avanzamento.

Il Combo può essere usato tramite Bluetooth in modalità _terminale remoto_ (remote-terminal) o in modalità _comando_ (command). La modalità terminale remoto corrisponde alla "modalità telecomando" sul glucometro del Combo, che riproduce l'LCD del micro e i suoi quattro tasti. Alcuni comandi devono essere eseguiti in questa modalità dal driver, perché non hanno un equivalente nella modalità comando. Quest'ultima modalità è molto più veloce ma, come detto, limitata. Quando è attiva la modalità terminale remoto, la schermata attuale del terminale remoto è mostrata nel campo che si trova subito sopra il disegno del Combo. Quando però il driver passa alla modalità comando, quel campo resta vuoto.

(Non puoi influenzarlo; il driver decide da solo quale modalità usare. È solo una nota per farti capire perché a volte vedi i fotogrammi del Combo in quel campo.)

In basso ci sono questi pulsanti:

- **Aggiorna**: avvia subito un aggiornamento dello stato del micro. Serve anche a far sapere ad AAPS che un errore trovato in precedenza è stato risolto e che AAPS può controllare di nuovo che sia tutto a posto (ne parliamo meglio più sotto in [la sezione sugli avvisi](#combov2-alerts)). Puoi toccarlo solo quando il driver è disconnesso, sospeso o in stato di errore.
- **Disaccoppia**: disaccoppia il Combo accoppiato da **AAPS** e da Android, dopo che hai confermato **Vuoi davvero disaccoppiare il micro?**. Quando nessun micro è accoppiato, questo pulsante viene sostituito da **Accoppiamento**.

(combov2-preferences)=
## Impostazioni

Queste impostazioni sono disponibili per il driver del Combo (**Configurazione** > **Micro** > **Accu-Chek Combo** > **Impostazioni**, oppure l'icona delle impostazioni (ingranaggio) nella schermata del micro). Gli elementi sono elencati dall'alto in basso:

1. **Durata ricerca (in secondi)**: durante l'accoppiamento il driver rende il telefono visibile al micro. Questo controlla per quanto tempo dura la visibilità. Per impostazione predefinita è selezionato il massimo (300 secondi = 5 minuti). Android non permette una visibilità illimitata, quindi bisogna scegliere una durata.
2. **Rileva e inserisci automaticamente il cambio del serbatoio di insulina**: se attivo, il driver inserisce il "cambio serbatoio" che di solito inseriresti tu con **Gestisci** > **Carica/Riempi**. Lo spieghiamo [più in dettaglio qui sotto](#combov2-autodetections).
3. **Rileva e inserisci automaticamente il cambio batteria**: se attivo, il driver inserisce il "cambio batteria" che di solito inseriresti tu con **Gestisci** > **Cambio batteria micro**. Lo spieghiamo [più in dettaglio qui sotto](#combov2-autodetections).
4. **Abilita log verboso del Combo**: aumenta molto la quantità di log scritti dal driver. **ATTENZIONE**: non attivarlo se non te lo chiede uno sviluppatore. Altrimenti può aggiungere molto rumore ai log di **AAPS** e ridurne l'utilità.

L'accoppiamento e il disaccoppiamento si fanno nella schermata del micro, non nelle impostazioni (vedi sopra).

(combov2-autodetections)=
## Rilevare e inserire automaticamente i cambi di batteria e di serbatoio

Il driver riesce a rilevare i cambi di batteria e di serbatoio tenendo traccia dei livelli di batteria e di serbatoio. Se l'ultima volta che lo stato del micro è stato aggiornato il Combo indicava il livello di batteria come basso e ora, nel nuovo aggiornamento, il livello risulta normale, il driver conclude che l'utente ha sostituito la batteria. La stessa logica vale per il livello del serbatoio: se ora è più alto di prima, viene interpretato come un cambio di serbatoio.

Funziona solo se batteria e serbatoio vengono sostituiti quando questi livelli sono indicati come bassi _e_ la batteria e il serbatoio nuovi sono sufficientemente carichi.

Questi rilevamenti automatici possono essere disattivati nelle [impostazioni](#combov2-preferences) del driver.

(combov2-alerts)=
## Avvisi (avvertenze ed errori) e come vengono gestiti

Il Combo mostra gli avvisi come schermate del terminale remoto. Le avvertenze sono mostrate con un codice "Wx" (x è una cifra), insieme a una breve descrizione. Un esempio è "W7", "TBR OVER". Gli errori sono simili, ma compaiono con un codice "Ex".

Alcune avvertenze vengono chiuse automaticamente dal driver. Sono:

- W1 "reservoir low" : il driver lo trasforma in un avviso di "serbatoio quasi vuoto" mostrato nella schermata principale di AAPS
- W2 "battery low" : il driver lo trasforma in un avviso di "batteria scarica" mostrato nella schermata principale di AAPS
- W3, W6, W7, W8 : sono tutte solo informative per l'utente, quindi il driver può chiuderle in automatico senza rischi

Le altre avvertenze _non_ vengono chiuse automaticamente. Anche gli errori non vengono _mai_ chiusi automaticamente. Entrambi vengono gestiti allo stesso modo: il driver mostra una finestra di avviso sopra l'interfaccia di AAPS e interrompe l'esecuzione di qualsiasi comando in corso. Il driver passa poi allo stato "errore" (vedi [il contenuto della schermata del micro Accu-Chek Combo qui sopra](#combov2-tab-contents)). In questo stato non si può eseguire nessun comando. L'utente deve gestire l'errore sul micro; per esempio, un errore di occlusione può richiedere la sostituzione della cannula. Quando l'utente ha risolto l'errore, si può riprendere il funzionamento normale toccando **Aggiorna** sulla schermata del micro Accu-Chek Combo. Il driver si connette poi al Combo e ne aggiorna lo stato, controllando tra l'altro se sullo schermo è ancora mostrato un errore. Inoltre il driver aggiorna da solo lo stato del micro dopo un po', quindi premere a mano quel pulsante non è obbligatorio.

Il bolo è un caso speciale. Viene eseguito nella modalità comando del Combo, che durante il bolo non segnala la comparsa di un avviso. Di conseguenza il driver non può chiudere automaticamente le avvertenze _durante_ un bolo. Questo significa che purtroppo il micro suonerà finché il bolo non è finito. L'avviso più comune durante un bolo di solito è W1 "reservoir low". **Non** chiudere a mano le avvertenze del Combo sul micro stesso durante un bolo. Rischi di interrompere il bolo. Il driver gestirà l'avvertenza quando il bolo è finito.

Gli avvisi che compaiono mentre il driver non è connesso al Combo non vengono notati dal driver. Il Combo non ha modo di inviare da solo l'avviso al telefono: è sempre il telefono che deve avviare la connessione. Di conseguenza l'avviso resta finché il driver non si connette al micro. Puoi toccare **Aggiorna** nella schermata del micro per avviare una connessione e far gestire subito l'avviso al driver (invece di aspettare che sia AAPS stessa a decidere di avviare una connessione).

**IMPORTANTE**: se si verifica un errore, o compare un'avvertenza che non è tra quelle chiuse automaticamente, il driver passa allo stato di errore. In questo stato il loop **RESTA BLOCCATO** finché lo stato del micro non viene aggiornato! Si sblocca dopo l'aggiornamento dello stato del micro (toccando **Aggiorna** o con l'aggiornamento automatico del driver) e quando non viene più mostrato alcun errore.

## Cose a cui fare attenzione quando usi il Combo

* Ricorda che questo non è un prodotto: soprattutto all'inizio l'utente deve controllare e capire il sistema, i suoi limiti e come può guastarsi. Si sconsiglia fortemente di usare questo sistema se la persona che lo usa non è in grado di capirlo del tutto.
* Per come funziona il telecomando del Combo, diverse operazioni (soprattutto l'impostazione di un profilo basale) sono lente rispetto ad altri micro. È un limite sfortunato del Combo che non si può superare.
* Non impostare e non annullare una TBR sul micro. Il loop assume il controllo delle TBR e altrimenti non può funzionare in modo affidabile, perché non è possibile stabilire l'ora di inizio di una TBR impostata dall'utente sul micro.
* Non premere nessun tasto sul micro mentre AAPS comunica con il micro (sul micro è mostrato il logo Bluetooth finché è connesso ad AAPS). Farlo interrompe la connessione Bluetooth. Fallo solo se ci sono problemi a stabilire la connessione (vedi [la sezione "Prima di iniziare" qui sopra](#combov2-before-you-begin)).
* Non premere nessun tasto mentre il micro sta erogando un bolo. In particolare, non cercare di chiudere gli avvisi premendo i tasti. Vedi [la sezione sugli avvisi](#combov2-alerts) per una spiegazione più dettagliata del perché.

## Checklist per quando non si riesce a stabilire la connessione con il Combo

Il driver fa del suo meglio per connettersi al Combo e usa alcuni trucchi per essere il più affidabile possibile. Comunque a volte la connessione non si stabilisce. Ecco alcuni passaggi da provare per rimediare.

1. Premi un tasto sul Combo. A volte lo stack Bluetooth del Combo smette di rispondere e non accetta più connessioni. Premendo un tasto sul Combo e facendo mostrare qualcosa all'LCD, lo stack Bluetooth viene resettato. Nella maggior parte dei casi è l'unico passaggio necessario per risolvere i problemi di connessione.
2. Riavvia il telefono. Può servire se c'è un problema nello stack Bluetooth del telefono stesso.
3. Se il coperchio della batteria del Combo è vecchio, valuta di sostituirlo. I coperchi della batteria vecchi possono causare problemi all'alimentazione del Combo, che si ripercuotono sul Bluetooth.
4. Se i tentativi di connessione continuano a fallire, valuta di disaccoppiare e poi accoppiare di nuovo il micro.

(combov2-tips-for-basic-usage)=
## Consigli per l'uso di base

### Come assicurare un funzionamento regolare

* **Porta sempre con te lo smartphone**, e di notte tienilo vicino al letto. Poiché durante il sonno il micro può trovarsi dietro o sotto il corpo, funziona meglio una posizione più alta (su uno scaffale o una mensola).
* Assicurati sempre che la batteria del micro sia il più carica possibile. Vedi la sezione sulla batteria per i consigli sulla batteria.
* Quando possibile, usa il micro solo tramite l'app AAPS. Per farlo, attiva il blocco tasti sul micro in **PUMP SETTINGS / KEY LOCK / ON**. Solo per cambiare la batteria o la cartuccia serve usare i tasti del micro.

![Blocco tasti](../images/combo/combo-tips-keylock.png)

### Micro non raggiungibile. Cosa fare?

#### Attivare l'allarme micro irraggiungibile
* In **AAPS** tocca l'icona **Impostazioni** (ingranaggio) in alto a destra nella schermata principale, vai su **Avvisi locali**, attiva **Avviso se il micro è irraggiungibile** e imposta **Soglia micro irraggiungibile** a **31** minuti.
* Così hai tempo sufficiente per non far scattare l'allarme quando esci dalla stanza lasciando il telefono sulla scrivania, ma vieni avvisato se il micro non è raggiungibile per un tempo superiore alla durata di una basale temporanea.

#### Ripristinare la raggiungibilità del micro

* Quando AAPS segnala un allarme **micro irraggiungibile**, sblocca prima il blocco tasti e **premi un tasto qualsiasi sul micro** (per esempio il tasto "giù"). Appena il display del micro si spegne, tocca **Aggiorna** sulla schermata del micro Accu-Chek Combo (**Gestisci** > **Micro**). Di solito poi la comunicazione funziona di nuovo.
* Se non basta, riavvia lo smartphone. Dopo il riavvio AAPS viene riattivata e viene stabilita una nuova connessione con il micro.

* I test con vari smartphone hanno mostrato che certi smartphone causano l'errore "micro irraggiungibile" più spesso di altri. Vedi [Telefoni](#Phones-list-of-tested-phones) per gli smartphone testati con successo.

#### Cause e conseguenze degli errori di comunicazione frequenti
* Sui telefoni con **poca memoria** (o con impostazioni di **risparmio energetico aggressivo**) AAPS viene spesso chiusa. Lo si capisce dal fatto che i pulsanti dei trattamenti (barra QuickLaunch) nella schermata principale non compaiono all'apertura di AAPS, perché il sistema si sta inizializzando. Questo può far scattare "allarmi micro irraggiungibile" all'avvio. Nel campo **Ultima connessione** della schermata del micro (**Gestisci** > **Micro**) puoi controllare quando AAPS ha comunicato per l'ultima volta con il micro.

![Nessuna connessione al micro](../images/combo/combov2-tips-no-connection-to-pump.png)

* Questo errore può scaricare più in fretta la batteria del micro, perché al riavvio dell'app il profilo basale viene letto dal micro.
* Aumenta anche la probabilità di causare l'errore per cui il micro rifiuta tutte le connessioni in entrata finché non viene premuto un tasto sul micro.

### L'annullamento della basale temporanea non riesce
* Ogni tanto AAPS non riesce a chiudere in automatico un avviso **TBR CANCELED**. Allora devi toccare **Aggiorna** sulla schermata del micro Accu-Chek Combo oppure confermare l'allarme sul micro.

### Considerazioni sulla batteria del micro

#### Cambiare la batteria
* Dopo un allarme di **batteria scarica**, la batteria va cambiata il prima possibile per avere sempre abbastanza energia per una comunicazione Bluetooth affidabile con lo smartphone, anche se il telefono è a una distanza maggiore dal micro.
* Anche dopo un allarme di **batteria scarica**, la batteria può durare ancora a lungo. Si consiglia comunque di avere sempre con sé una batteria nuova dopo che è suonato un allarme di "batteria scarica".
* Prima di cambiare la batteria, tocca il simbolo **Loop** nella schermata principale e seleziona **Sospendi loop** per 1 ora.
* Aspetta che il telefono comunichi con il micro e che il logo Bluetooth sul micro si spenga.

![Bluetooth attivo](../images/combo/combo-tips-compo.png)

* Sblocca il blocco tasti sul micro, metti il micro in modalità stop, conferma un'eventuale basale temporanea annullata e cambia la batteria in fretta.
* Dopo il cambio della batteria non devi reimpostare l'orologio del micro: AAPS aggiorna automaticamente data e ora del micro.
* Poi rimetti il micro in modalità di funzionamento e seleziona **Riprendi** toccando l'icona **Loop sospeso** nella schermata principale.
* AAPS reimposterà un'eventuale basale temporanea necessaria all'arrivo del prossimo valore di glicemia.

(Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)=
#### Tipo di batteria e cause di una batteria che dura poco
* Poiché la comunicazione Bluetooth intensa consuma molta energia, usa solo **batterie di alta qualità** come le Energizer Ultimate Lithium, le "power one" del "grande" service pack Accu-Chek, oppure, se vuoi una batteria ricaricabile, le Eneloop.

![Energizer](../images/combo/combo-tips-energizer.jpg) ![OnePower](../images/combo/combo-tips-power-one.png)

Gli intervalli di durata tipici dei diversi tipi di batteria sono questi:
* **Energizer Ultimate Lithium**: da 4 a 7 settimane
* **Power One Alkaline** (Varta) del service pack: da 2 a 4 settimane
* Batterie **ricaricabili Eneloop** (BK-3MCCE): da 1 a 3 settimane

Se la durata della tua batteria è molto più breve degli intervalli indicati sopra, controlla queste possibili cause:
* Alcune varianti del coperchio a vite della batteria del micro Combo mettono in parziale cortocircuito le batterie e le scaricano in fretta. I coperchi senza questo problema si riconoscono dai contatti metallici dorati.
* Se l'orologio del micro non "sopravvive" a un cambio batteria rapido, è probabile che sia rotto il condensatore che tiene in funzione l'orologio durante una breve interruzione di alimentazione. In questo caso può aiutare la sostituzione del micro da parte di Roche, che durante il periodo di garanzia non è un problema.
* Anche l'hardware e il software dello smartphone (sistema operativo Android e stack Bluetooth) influenzano la durata della batteria del micro, anche se i fattori esatti non sono ancora del tutto noti. Se puoi, prova un altro smartphone e confronta la durata della batteria.

### Bolo esteso, bolo multiwave
L'algoritmo OpenAPS non supporta un bolo esteso o multiwave in parallelo. Ma si può ottenere un trattamento simile con queste alternative:
* Usa gli **e-Carbs** quando inserisci i carboidrati o usi il Calcolatore: inserisci i carboidrati dell'intero pasto e il tempo in cui ti aspetti che arrivino come glucosio nel sangue. Il sistema calcola poi piccoli carboidrati distribuiti in modo uniforme per tutta la durata, così l'algoritmo eroga una dose di insulina equivalente continuando a controllare l'aumento o la diminuzione complessiva della glicemia. Per un approccio simile al bolo multiwave puoi anche combinare un bolo immediato più piccolo con gli e-carbs.
* Prima di mangiare, imposta per diverse ore un target temporaneo **Pasto a breve** di 80 mg/dL (4,4 mmol/L) (premi sul target nella schermata principale, oppure **Gestisci** > **Target Temporaneo**). La durata dovrebbe basarsi sull'intervallo che sceglieresti per un bolo esteso. Così il target resta più basso del solito e quindi aumenta la quantità di insulina erogata.
* Poi usa il **Calcolatore** per inserire tutti i carboidrati del pasto, ma non applicare direttamente i valori che suggerisce. Se si vuole erogare un bolo simile al multiwave, riduci la dose di insulina. A seconda del pasto, ora l'algoritmo deve erogare SMB aggiuntivi o basali temporanee più alte per contrastare l'aumento della glicemia. Qui il limite di sicurezza della basale (Max U/h, IOB massimo della basale) va sperimentato con molta cautela e, se necessario, modificato temporaneamente.

* Non usare il bolo esteso o multiwave direttamente sul micro. Il driver non li supporta (vedi [Prima di iniziare](#combov2-before-you-begin)); se un bolo multiwave viene comunque erogato sul micro, **AAPS** lo registra dallo storico del micro come un bolo normale più un bolo esteso, quindi viene contato nell'IOB. Un bolo esteso non funziona in un ambiente di loop chiuso (vedi [questa pagina](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment) per i dettagli).

### Allarmi durante l'erogazione del bolo
* Dopo ogni bolo il driver legge lo storico dei boli del micro. È un meccanismo di sicurezza per calcolare correttamente l'insulina attiva (IOB), anche quando un bolo viene erogato direttamente dal micro.
* Prima di un bolo, se lo storico del micro contiene un bolo che **AAPS** non conosceva (per esempio un bolo dato direttamente sul micro), il bolo richiesto **non viene erogato**, perché è stato calcolato senza quell'insulina. **AAPS** mostra **Lo storico del micro contiene un bolo che AAPS non conosceva. Il bolo richiesto non è stato erogato...** Controlla lo storico dei boli sul micro e il tuo IOB. Se serve ancora un bolo, calcolalo di nuovo. Vale anche quando il bolo sconosciuto viene trovato a una nuova connessione.
* Se il bolo è stato erogato ma lo storico del micro conteneva anche altri boli che **AAPS** non conosceva, vengono registrati ora e **AAPS** ti chiede di controllare l'IOB prima del bolo successivo.
* Se la connessione al micro si perde **durante** un bolo, **AAPS** non registra 0 U: mostra quanto il micro aveva erogato fino a quel momento e avverte che il micro potrebbe erogare ancora il resto. **Non fare di nuovo il bolo.** **AAPS** legge la quantità reale dallo storico del micro alla connessione successiva.
* Se la connessione si perde mentre **AAPS** invia il bolo, non si sa se il micro l'abbia ricevuto. Controlla lo storico dei boli sul micro prima del bolo successivo.
* Se **AAPS** non riesce a confermare che un bolo è stato erogato, mostra **Erogazione del bolo fallita. Sembra che nessun bolo sia stato erogato. Per essere sicuro, controlla il micro per evitare un doppio bolo e poi fai di nuovo il bolo.** I boli non vengono mai ripetuti automaticamente.

## Dove trovare aiuto

Il driver del Combo è sviluppato dalla comunità su base **volontaria**. Prima di chiedere aiuto, per favore:

1. **Leggi** la sezione corrispondente di questa documentazione per capire come dovrebbe funzionare la funzione.
2. **Chiedi** sul canale *#AAPS* di [Discord](https://discord.gg/4fQUWHZ4Mw), o in uno degli altri [canali della community](../GettingHelp/WhereCanIGetHelp.md).
3. **Segnala un bug** cercando tra i [problemi già aperti](https://github.com/nightscout/AndroidAPS/issues); se il tuo non c'è, apri una [nuova segnalazione](https://github.com/nightscout/AndroidAPS/issues) e allega i tuoi [file di log](../GettingHelp/AccessingLogFiles.md).

Quando chiedi aiuto, indica marca e modello del telefono, versione di Android, versione di **AAPS**, e una descrizione semplice del problema (cosa è cambiato, quando ha funzionato l'ultima volta).
