# Le schermate di AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)=

(AapsScreens-the-homescreen)=

## La schermata principale

![Schermata principale](../images/main/Home_Homescreen.png)

Questa è la prima schermata che vedi quando apri **AAPS** e contiene quasi tutte le informazioni che ti servono ogni giorno.

### Sezione A - Barra superiore

* Il **menu** (☰) a sinistra apre il menu di navigazione con **Cronologia trattamenti**, **Navigatore della cronologia**, **Statistiche**, **Assistente profilo**, **Manutenzione**, **Configurazione guidata**, **Configurazione** e altro.
* La **barra di ricerca** trova impostazioni, finestre e documentazione: basta iniziare a scrivere (vedi [Ricerca globale](../DailyLifeWithAaps/GlobalSearch.md)).
* L'icona **Impostazioni** (ingranaggio) a destra apre tutte le [impostazioni](../SettingUpAaps/Preferences.md).

La barra in alto compare quando **AAPS** si avvia, poi si nasconde per lasciare più spazio alla glicemia e ai grafici:

* **Trascina verso il basso** dalla parte alta dello schermo per mostrarla di nuovo, **spingi verso l'alto** per nasconderla. Resta visibile finché una ricerca è aperta.
* Mentre è nascosta, un piccolo pulsante **menu** (☰) resta a sinistra della pillola del profilo, e un piccolo pulsante **impostazioni** (ingranaggio) alla sua destra. Tocca il pulsante menu per aprire il menu: la barra in alto torna dietro il menu, così la ricerca è lì quando lo chiudi.
* Il menu si apre solo con il pulsante menu. Scorrere dal bordo sinistro dello schermo non lo apre, così puoi trascinare il grafico indietro nel tempo senza aprire il menu per sbaglio.

Su un telefono tenuto in verticale, la glicemia, i valori accanto, la scheda di stato di [AAPSClient](../RemoteFeatures/AapsClient.md) e gli [indicatori di stato](#aaps-screens-status-lights) restano nella parte alta dello schermo. Sotto scorrono solo i grafici.

In orientamento orizzontale o in una finestra piccola (schermo diviso), anche la barra in alto si nasconde da sola dopo un po'. Trascina verso il basso dalla cima di una colonna per mostrarla di nuovo.

(aaps-screens-profile--target)=

### Sezione B - Blocco di stato

Il blocco di stato è la parte alta della schermata principale:

* La **pillola del profilo** in alto mostra la [modalità di esecuzione](#AapsScreens-loop-status) e il tuo [profilo attuale](#aaps-screens-current-profile).
* Il **cerchio della glicemia** mostra la tua ultima glicemia, con la modalità di esecuzione disegnata intorno al suo lato sinistro.
* Accanto alla glicemia, **IOB** e **COB** sono mostrati come numeri grandi.
* Sotto, dei chip più piccoli mostrano cosa fa il loop con l'[insulina ora](#aaps-screens-iob-cob-basal-sens), il [target](#aaps-screens-target) e la [sensibilità](#aaps-screens-iob-cob-basal-sens).

Su uno schermo stretto o con un carattere di sistema grande, IOB, COB e i chip si spostano sotto il cerchio della glicemia. I chip mantengono sempre il testo intero: quando non ci stanno accanto alla glicemia, vanno nella riga sotto.

#### Glicemia attuale

L'ultima glicemia letta dal tuo CGM è mostrata nel grande cerchio a sinistra, insieme alla differenza rispetto alla lettura precedente (delta) e all'età della lettura. Quando la lettura è troppo vecchia, il valore della glicemia è barrato.

L'anello intorno al valore mostra la tendenza: forma una punta nella direzione in cui si muove la glicemia. Una salita o una discesa veloce (freccia doppia o tripla) è disegnata con due linee.

Quando arriva una nuova lettura, un sottile anello grigio dentro l'anello della glicemia cresce in senso orario partendo dall'alto mentre **AAPS** calcola. Quando è completo, IOB, COB e le previsioni sono aggiornati con questa lettura.

Il colore del valore di glicemia indica lo stato rispetto all'[intervallo](#Preferences-range-for-visualization) definito.

* verde = nell'intervallo
* rosso = sotto l'intervallo
* giallo = sopra l'intervallo

![Cerchio della glicemia nell'intervallo, verde](../images/main/Home_Delta.png) ![Cerchio della glicemia sopra l'intervallo, giallo](../images/main/Home_Delta_high.png) ![Cerchio della glicemia sotto l'intervallo, rosso](../images/main/Home_Delta_low.png)

(loop-status)=

(AapsScreens-loop-status)=

#### Stato loop

![Stato loop](../images/main/main_loop_status.png)

La modalità di esecuzione del loop è mostrata in due punti:

* **Intorno al cerchio della glicemia**: una freccia tratteggiata sale lungo il lato sinistro del cerchio, nel colore della modalità. Quando il loop non è in funzione (sospeso, disconnesso o disabilitato), un simbolo di pausa sostituisce la punta della freccia. Mentre **AAPS** calcola dopo una nuova lettura, una luce si muove lungo la freccia.
* **All'inizio della pillola del profilo**: in [loop chiuso](#KeyAapsFeatures-ClosedLoop) la pillola non mostra altro che il tuo profilo, perché il cerchio della glicemia mostra già il loop. In qualsiasi altra modalità vedi il nome della modalità, il tempo che resta se ne ha uno, e un badge della [scena](../DailyLifeWithAaps/Scenes.md) se è stata una scena ad avviarla. Un loop sospeso o un micro disconnesso è mostrato su uno sfondo colorato.

I colori delle modalità di esecuzione:

1. Verde = [loop chiuso](#KeyAapsFeatures-ClosedLoop), il loop è in funzione
2. Viola = [sospensione a glicemia bassa (LGS)](#KeyAapsFeatures-LGS)
3. Blu = [loop aperto](#KeyAapsFeatures-OpenLoop)
4. Rosso = loop disabilitato (non funziona, in modo permanente)
5. Rosso, con un simbolo di pausa = loop sospeso (in pausa temporanea, ma l'insulina basale viene erogata) - il tempo che resta è mostrato nella pillola
6. Grigio, con un simbolo di pausa = micro disconnesso (temporaneamente nessuna erogazione di insulina) - il tempo che resta è mostrato nella pillola

(aaps-screens-smb-triangle)=

{bdg-info}`AAPS 4.0.2+` In loop chiuso, un piccolo triangolo all'estremità bassa della freccia intorno al cerchio della glicemia mostra lo stato degli [SMB](#Open-APS-features-super-micro-bolus-smb). È lo stesso triangolo degli SMB nel grafico:

* triangolo **pieno**: gli SMB sono attivi e l'ultima esecuzione del loop li ha permessi. Il triangolo è pieno anche quando il loop non ha erogato SMB perché non serviva insulina.
* triangolo **vuoto (solo il contorno)**: gli SMB sono attivi nelle tue impostazioni, ma l'ultima esecuzione del loop non li ha permessi
* **nessun** triangolo: gli SMB sono disattivati, oppure l'algoritmo non ha gli SMB (AMA)

Il triangolo mostra che cosa ha deciso l'ultima esecuzione del loop, quindi può cambiare a ogni esecuzione. Questi sono esempi di motivi per cui un'esecuzione del loop non permette gli SMB:

* un target temporaneo alto, mentre [Abilita SMB con target temporanei "alti"](#Open-APS-features-enable-smb-with-high-temp-targets) è disattivato
* nessuna delle impostazioni **Abilita SMB** vale in questo momento, per esempio non ci sono carboidrati attivi mentre [Abilita SMB sempre](#Open-APS-features-enable-smb-always) è disattivato
* la tua glicemia è bassa, oppure la previsione scende troppo
* la tua glicemia sale molto in fretta, di più del 20% del suo valore in 5 minuti
* un obiettivo non è ancora raggiunto, oppure il micro non può erogare SMB

Il triangolo è solo un contorno anche quando il loop non è stato eseguito negli ultimi 10 minuti. Un **AAPSClient** associato e il [Panoramica watchface](#wearos-overview-watchface) mostrano lo stesso triangolo del telefono principale.

Tocca il **cerchio della glicemia**, o la modalità di esecuzione all'inizio della pillola, per aprire la finestra del Loop. Il contenuto della finestra dipende dallo stato attuale:

* Mentre il loop è **in esecuzione** (chiuso, aperto o LGS), puoi cambiare la modalità di esecuzione (Loop chiuso, Sospensione a glicemia bassa, Loop aperto o Disabilita loop), **sospendere** il loop o **disconnettere** il micro per una durata a scelta.
* Mentre il loop è **disabilitato**, puoi riattivarlo scegliendo una modalità di esecuzione, oppure disconnettere il micro.
* Mentre il loop è **sospeso**, puoi **riprenderlo**, disconnettere il micro, oppure scegliere una nuova durata sotto **Sospendi loop** per prolungare la sospensione.
* Mentre il micro è **disconnesso**, puoi **riconnettere** il micro, oppure scegliere una nuova durata sotto **Disconnetti micro** per prolungare la disconnessione.

Quando prolunghi una sospensione o una disconnessione, la nuova durata **parte da adesso**: sostituisce il tempo residuo, non si somma. Non devi prima riprendere il loop o riconnettere il micro.

La finestra mentre il loop è in esecuzione in loop chiuso:

![Finestra del Loop in loop chiuso](../images/loop/loop_dialog_closed_loop.png)

La finestra mentre il loop è sospeso, con **Riprendi** e le durate per prolungare la sospensione:

![Finestra del Loop mentre il loop è sospeso](../images/loop/loop_dialog_suspended.png)

La finestra mentre il micro è disconnesso, con **Riconnetti micro** e le durate per prolungare la disconnessione:

![Finestra del Loop mentre il micro è disconnesso](../images/loop/loop_dialog_disconnected.png)

La finestra in Sospensione a glicemia bassa, in loop aperto e a loop disabilitato differisce solo per le modalità di esecuzione offerte:

![Finestra del Loop in Sospensione a glicemia bassa](../images/loop/loop_dialog_lgs.png)

![Finestra del Loop in loop aperto](../images/loop/loop_dialog_open_loop.png)

![Finestra del Loop mentre il loop è disabilitato](../images/loop/loop_dialog_disabled.png)

Ecco come appare la schermata principale in ogni modalità. La fascia colorata in alto sul grafico cambia nel momento del passaggio.

Sospensione a glicemia bassa:

![Schermata principale in Sospensione a glicemia bassa](../images/main/main_screen_loop_lgs.png)

Loop aperto:

![Schermata principale in loop aperto](../images/main/main_screen_loop_open.png)

Loop disabilitato:

![Schermata principale con il loop disabilitato](../images/main/main_screen_loop_disabled.png)

Loop sospeso — il tempo che resta è mostrato nella pillola:

![Schermata principale con il loop sospeso](../images/main/main_screen_loop_suspended.png)

Micro disconnesso — il tempo che resta è mostrato nella pillola. I pulsanti dei trattamenti restano nella barra QuickLaunch, quindi puoi comunque registrare l'insulina fatta con una penna o i CHO:

![Schermata principale con il micro disconnesso](../images/main/main_screen_pump_disconnected.png)

Dopo ogni selezione serve una conferma.

```{warning}
**Allarme: il micro non ha accettato la basale temporanea a zero**

Mentre il micro è disconnesso, **AAPS** mantiene sul micro una basale temporanea a zero e la imposta di nuovo se manca. Se dopo 10 minuti non funziona ancora, **AAPS** lancia un allarme urgente: *"Il micro non ha accettato la basale temporanea pari a zero. Potrebbe ancora erogare insulina basale. Controlla il micro."* L'allarme si ripete ogni 15 minuti finché la basale temporanea a zero non è impostata o la disconnessione non termina. Se lo vedi, controlla il micro: potrebbe erogare insulina basale anche se **AAPS** lo mostra come disconnesso.
```

Nota: le modalità offerte dipendono dai tuoi progressi negli [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md): Loop chiuso e LGS diventano disponibili solo man mano che li completi.

(aaps-screens-bg-warning-sign)=

#### Segnale di avviso della glicemia

Se **AAPS** rileva un problema nelle glicemie che riceve, nella barra in basso della schermata principale compare, con un badge rosso di avviso, una scorciatoia alla tua sorgente glicemia (con il suo nome, per esempio **BG xDrip+**). Toccala per aprire la [schermata della Sorgente Glicemia](#aaps-screens-bg-source).

##### Dati glicemici duplicati

Il segnale rosso di avviso ti chiede di agire subito: stai ricevendo **dati glicemici duplicati**, che impediscono al loop di lavorare bene. **AAPS** non riesce a calcolare in modo affidabile l'andamento della glicemia con letture duplicate, quindi smette di correggere.

Se il tuo loop era chiuso, **AAPS** lo passa alla modalità [Sospensione a glicemia bassa (LGS)](#KeyAapsFeatures-LGS): la freccia intorno al cerchio della glicemia diventa viola e la pillola mostra **LGS**.

![Dati della glicemia duplicati: icona del loop LGS e scorciatoia della sorgente glicemia con un badge di avviso rosso](../images/bg_warn_red.png)

Tocca il cerchio della glicemia: la scheda **Vincoli** in alto ti dice il perché: "BgQualityCheck: Modalità LGS a causa di valori raddoppiati nella sorgente di glicemia".

![Finestra della modalità di esecuzione: LGS per valori doppi](../images/main/bg_doubled_constraint.png)

```{note}
**Il tuo loop è in Sospensione a glicemia bassa**

Il tuo loop continua a funzionare, ma solo per proteggerti dalle ipoglicemie: **AAPS** può ancora ridurre o sospendere la tua basale, ma non erogherà insulina di correzione finché non risolvi il problema!
```

Devi capire perché ricevi glicemie duplicate:

* Il bridge Dexcom è attivo sul tuo sito Nightscout? Disattiva il bridge: vai nel pannello di amministrazione della tua istanza Nightscout, modifica la variabile "enable" e togli la parte "bridge". (Per Heroku [trovi i dettagli qui](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Più sorgenti caricano la tua glicemia su Nightscout? **AAPS** carica sempre la tua glicemia, quindi non attivare il caricamento in xDrip o in altre app.
* Hai dei follower che possono ricevere la tua glicemia ma poi la caricano di nuovo sul tuo sito Nightscout?

Per eliminare subito l'avviso e far tornare a correggere il loop, cancella le letture duplicate dalla schermata della Sorgente Glicemia: tocca la scorciatoia nella barra in basso. La lettura duplicata è evidenziata in rosso. Premi a lungo una lettura per iniziare la selezione, spunta i duplicati e tocca l'icona del cestino in alto a destra.

![Schermata della Sorgente Glicemia: duplicati selezionati per l'eliminazione](../images/main/bg_source_delete_duplicates.png)

Tuttavia, quando i duplicati sono molti, può essere più facile

* [fai il backup delle tue impostazioni](../Maintenance/ExportImportSettings.md),
* reimposta il database nel menu Manutenzione e
* [importa di nuovo le tue impostazioni](../Maintenance/ExportImportSettings.md)

```{important}
**Torna tu al Loop chiuso**

**AAPS** non torna da solo al **Loop chiuso** quando i duplicati sono spariti. Tocca il cerchio della glicemia nella schermata principale e seleziona di nuovo **Loop chiuso**.
```

##### Dati glicemici piatti

Con alcune sorgenti glicemia (Libre 1, AiDEX, Glutec, Medtronic e sorgenti che non indicano il tipo di sensore), **AAPS** controlla anche le letture che non cambiano: se la tua glicemia è cambiata di meno di 2 mg/dl (0,1 mmol/l) per 45 minuti, i dati sono considerati errati. La scorciatoia alla sorgente glicemia mostra allora un badge rosso di andamento piatto, e il loop ferma ogni basale temporanea alta e non eroga insulina di correzione finché le letture non cambiano di nuovo. Controlla il tuo sensore e l'app che invia le letture.

##### Dati glicemici irregolari

Quando le letture arrivano a intervalli irregolari o alcune mancano, **AAPS** ricalcola i valori ogni 5 minuti a partire dalle letture che ha. Succede per esempio dopo un cambio sensore, o con i sensori Libre, il cui orario si sposta di un minuto o due ogni poche ore. Il loop continua a funzionare e non devi fare nulla. **AAPS** 4 non mostra più un segnale giallo di avviso per questo.

(aaps-screens-current-profile)=

#### Profilo attuale

Il profilo attuale è mostrato nella pillola in alto, accanto all'icona a stella.

Tocca il nome del profilo per aprire la [schermata del Profilo](#aaps-screens-profile), dove puoi vedere i dettagli del profilo e [passare da un profilo all'altro](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Mentre una [scena](../DailyLifeWithAaps/Scenes.md) è in esecuzione, il tocco apre invece il pannello **Scene**, dove cambi la percentuale del profilo della scena (vedi [Modificare la scena in esecuzione](#scenes-change-running)).

Per **cambiare la percentuale del profilo** (e la sua durata), tocca il nome del profilo, poi tocca il pulsante rotondo **▶** (Attiva) in basso a destra nella schermata del Profilo. In **AAPS** 3.x questa schermata si apriva con una pressione lunga sul nome del profilo; in **AAPS** 4 la pressione lunga non fa nulla. Passo per passo: [Cambiare la percentuale del profilo](#ProfileSwitch-change-percentage).

![Profilo con un cambio profilo attivo](../images/main/main_profile_switch.png)

1. Schermata normale, con un profilo attivato in modo standard.
2. Cambio profilo con una percentuale del 90% e una durata residua di 9 minuti — la stella e il nome del profilo diventano gialli mentre è in corso un cambio profilo temporaneo, e una tonalità più scura avanza sulla pillola man mano che il tempo passa.
3. Cambio profilo con uno spostamento orario di 1 ora e una durata residua di 9 minuti.

(aaps-screens-target)=

#### Target

![Durata residua del Target Temporaneo](../images/main/main_temp_target.png)

Il target attuale della glicemia è mostrato nel chip del target, sotto IOB e COB.

Tocca il chip del target per aprire la schermata **[Target Temporaneo](../DailyLifeWithAaps/TempTargets.md)**. Mentre una [scena](../DailyLifeWithAaps/Scenes.md) è in esecuzione, il tocco apre invece il pannello **Scene**, dove cambi il target della scena (vedi [Modificare la scena in esecuzione](#scenes-change-running)).

1. Schermata normale: l'intervallo target definito nel tuo profilo.
2. Se è impostato un target temporaneo, il chip mostra l'icona del preset usato nel suo colore, e il tempo rimanente in minuti tra parentesi.

I chip non hanno uno sfondo colorato. Il chip del Target Temporaneo prende uno sfondo leggero mentre un Target Temporaneo è in corso, e una tonalità più scura avanza sopra man mano che il tempo passa, come una barra di avanzamento.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Visualizzazione dell'adattamento dinamico del target

Con l'[algoritmo SMB](#Config-Builder-aps) e la funzione [Autosens](#Open-APS-features-autosens), **AAPS** può adattare dinamicamente il tuo target in base alla sensibilità.

Attiva una o entrambe le seguenti opzioni nelle [impostazioni OpenAPS SMB](#Preferences-openaps-smb-settings):

* "La sensibilità aumenta il target" e/o
* "La resistenza abbassa il target"

Se **AAPS** rileva resistenza o sensibilità, il target cambia rispetto a quello impostato nel profilo, e il target mostrato cambia colore per indicare la modifica.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, basale e sensibilità

![IOB, COB, basale e sensibilità](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulina attiva (IOB) - quantità di insulina attiva nel tuo corpo, mostrata come numero grande accanto alla glicemia  
    Il valore dell'insulina attiva sarebbe zero se fosse in funzione solo la tua basale standard e non restasse insulina dei boli precedenti. 
    * L'IOB può essere negativo se di recente ci sono stati periodi di basale ridotta.
    * Tocca IOB per vedere la divisione tra insulina del bolo e insulina basale (prima finestra nell'immagine — qui con un IOB negativo dopo un periodo di basale ridotta)
2. **COB**: [CHO attivi (COB)](../DailyLifeWithAaps/CobCalculation.md) - carboidrati che hai mangiato prima e non ancora assorbiti, mostrati come numero grande accanto a IOB 
    * I carboidrati che hai inserito per un momento successivo non sono ancora contati nei COB. Sono mostrati al posto del nome COB, per esempio **50 g più tardi**.
    * **assorbimento lento** sotto il valore dei COB significa che i tuoi carboidrati sono stati assorbiti più lentamente di quanto **AAPS** si aspetta per più di un quarto dell'ultima ora, quindi i COB possono essere troppo alti. È la stessa regola dell'[avviso del calcolatore del bolo](#AapsScreens-wrong-cob-detection).
3. Il chip **insulina ora** mostra cosa fa il loop con l'insulina ora: una piccola icona, la basale temporanea come percentuale della basale del tuo profilo (**100%** quando è in funzione la basale del profilo), e l'SMB erogato dall'ultima esecuzione del loop, per esempio **0% +0,4 U**. L'icona è una piccola area di IOB con una freccia accanto. Quando il loop aggiunge insulina (più basale, o un SMB), l'area sale e la freccia punta verso l'**alto**. Quando il loop toglie insulina (meno basale), l'area scende e la freccia punta verso il **basso**. Senza cambiamenti l'area è piatta e tenue, e un segno di uguale sostituisce la freccia.
4. Il chip **sensibilità** mostra a parole il risultato di [Autosens](#Open-APS-features-autosens): **Resistente +5%** quando l'insulina agisce meno di quanto si aspetta il tuo profilo (il loop ne usa di più), **Sensibile −10%** quando agisce di più (il loop ne usa di meno), **Normale** quando lo scostamento dal tuo profilo è inferiore al 5%, e **Off** quando Autosens è disattivato o non ha ancora un risultato. Toccalo per i dettagli (seconda finestra nell'immagine): la finestra inizia con una frase semplice, per esempio *L'insulina agisce circa il 5% in meno di quanto si aspetta il tuo profilo. Il loop ne usa circa il 5% in più.*, poi mostra il valore di Autosens, l'ISF del profilo e l'ISF effettivo. Con [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) ti ricorda che l'ISF in uso cambia anche con la tua glicemia. Se il loop lavora con un valore diverso dall'ultimo risultato di Autosens (per esempio perché un Target Temporaneo cambia la tua sensibilità), la finestra mostra anche quel valore come **Autosens nell'algoritmo**.

La finestra dell'IOB, aperta toccando IOB:

![Finestra dell'IOB con IOB del bolo e IOB basale](../images/main/main_chip_iob.png)

Tocca il chip insulina ora per vedere la basale temporanea in corso, quando è iniziata e da quanto tempo è in funzione:

![Finestra della basale temporanea](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### CHO richiesti

![Carboidrati richiesti mostrati sopra il valore dei COB](../images/main/main_screen_carbs_required.png)

I suggerimenti sui CHO compaiono quando il reference design rileva che servono carboidrati. La quantità, per esempio **45 g richiesto**, prende il posto del nome COB sopra il valore dei COB. Se hai inserito anche carboidrati per un momento successivo, vengono mostrati i carboidrati richiesti, perché sono la cosa da fare ora.

Succede quando l'algoritmo oref pensa di non riuscire a proteggerti con una temp a zero e servono carboidrati per risolvere.

Le notifiche sui CHO richiesti sono molto più sofisticate di quelle del Calcolatore. Potresti vedere un suggerimento sui CHO mentre il Calcolatore non mostra CHO mancanti.

Se vuoi, le notifiche sui CHO richiesti possono essere inviate a Nightscout: in tal caso viene mostrato e trasmesso un avviso.

(aaps-screens-status-lights)=

### Sezione C - Riga di stato

![Riga di stato](../images/main/main_status_row.png)

La riga di stato dà un avviso visivo per

* Età della cannula
* Età dell'insulina (giorni di utilizzo del serbatoio) e livello del serbatoio (unità)
* Età del sensore
* Età e livello (%) della batteria del micro

Se la soglia di avviso viene superata, i valori sono mostrati in giallo.

Se la soglia critica viene superata, i valori sono mostrati in rosso.

L'età è sempre mostrata in forma breve, qualunque sia la dimensione dello schermo: *4h* il primo giorno, *3d4h* dopo.

Le soglie si possono cambiare con la piccola icona **Impostazioni** che compare quando la riga di stato è **espansa** (freccia a destra): vedi [Indicatori di stato](#Preferences-status-lights).

Il pannello di stato espanso ha anche, alla fine di alcune righe, un pulsante per registrare un cambio, che azzera l'età corrispondente: **Aggiungi** nella riga **Sensore** registra l'inserimento di un sensore. Se il tuo micro lo supporta, **Carica/Riempi** compare nelle righe **Cannula** (o **Micro a patch**) e **Insulina**, e **Aggiungi** nella riga **Batteria micro**.

![Pannello di stato espanso con Carica/Riempi nelle righe Cannula e Insulina e Aggiungi nelle righe Sensore e Batteria micro](../images/main/main_status_row_expanded.png)

A seconda del micro che usi, potresti non avere tutte queste icone.

(screens-sensor-level-battery)=

#### Livello del sensore (batteria)

Funziona con un CGM con un trasmettitore aggiuntivo, come MiaoMiao 2. (Tecnicamente il sensore deve inviare a xDrip le informazioni sul livello della batteria.)

Le soglie si possono impostare negli [Indicatori di stato](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Sezione D - Grafico principale

![Grafico principale](../images/main/main_graph.png)

Il grafico mostra la tua glicemia letta dal tuo sensore (CGM).

Usa lo scorrimento e lo zoom con due dita sul grafico per cambiare l'intervallo di tempo visibile.

L'area verde mostra il tuo [intervallo di visualizzazione](#Preferences-range-for-visualization), tra il Limite BASSO e il Limite ALTO. La griglia è disegnata con punti tenui. Un valore di glicemia disegnato come un anello, e non come un punto pieno, è una stima che **AAPS** ha aggiunto per riempire un vuoto tra due letture; il suo colore mostra comunque se è basso, nell'intervallo o alto.

Questa informazione è mostrata anche in questo grafico:

* Basale: disegnata in fondo al grafico, sotto il Limite BASSO (vedi [Basali](#aaps-screens-basals) più sotto)
* Boli manuali: triangolo blu appena sopra la curva della glicemia, rivolto verso il basso sulla lettura di quel momento, con la quantità di insulina
* Inserimenti di CHO: triangolo arancione appena sotto la curva della glicemia, rivolto verso l'alto sulla lettura, con la quantità di CHO. Un pasto inserito insieme al suo bolo appare come un unico segno, diviso dalla lettura.
* I triangoli hanno tre dimensioni (piccola, media, grande), secondo la quantità rispetto alla più grande della giornata. Se in quel momento non c'è nessuna lettura della glicemia (vuoto del sensore), il triangolo è disegnato in fondo al grafico.
* La quantità di un bolo è scritta sopra il suo triangolo, e la quantità di carboidrati sotto il suo triangolo. Quando i marcatori sono troppo vicini, una quantità può non essere mostrata: tieni premuto il grafico per vederla.
* [SMB](#Open-APS-features-super-micro-bolus-smb): piccoli triangoli di un blu più chiaro, appoggiati sul bordo inferiore del grafico, con la punta verso l'alto
* Controlli della glicemia e calibrazioni: disegnati al loro valore misurato, con il valore e una linea punteggiata fino alla curva del sensore, così puoi confrontarli
* Target definito nel profilo o modificato da un target temporaneo: fascia grigio tenue
* Cambi profilo: icone a stella in alto nel grafico

Una striscia sottile sopra il grafico della glicemia mostra:

* Stato del loop: un colore chiaro quando la [modalità di esecuzione](#AapsScreens-loop-status) è diversa dal loop chiuso: blu = loop aperto, viola = LGS, rosso = loop disabilitato, giallo = loop sospeso, grigio = micro disconnesso, arancione = superbolo. La cronologia di questi cambiamenti è elencata in [Modalità esecuzione](#AapsScreens-running-mode)
* Eventi come avvisi, esercizio fisico o note, come icone grigie. Le icone che si sovrapporrebbero diventano un'unica icona con il numero degli eventi. Tocca un'icona o un colore per vedere di cosa si tratta.

I punti che mostrano dove **AAPS** ha dovuto stimare l'assorbimento dei carboidrati (calcolo dei COB di riserva, vedi [Calcolo COB](../DailyLifeWithAaps/CobCalculation.md)) sono sulla linea dei COB del grafico dei COB.

Tocca un **Controllo BG** nel grafico per vedere il suo valore e la sua nota, se ne hai scritta una.

(aaps-screens-graph-press-and-hold)=

#### Vedere i valori in un dato momento

**Tieni premuto** per un momento il grafico della glicemia per vedere i valori di una lettura. Un punto indica la lettura più vicina, in tutti i grafici viene tracciata una linea tratteggiata in quel momento, e un pop-up in alto sul grafico mostra:

* l'ora e il valore della glicemia
* IOB, COB (solo quando sono sopra 0 g) e la basale in quel momento: l'icona della basale indica se era in corso una basale temporanea, come nella schermata principale
* eventuali boli, SMB o CHO in quel momento, con gli stessi triangoli dei grafici

Tieni il dito sullo schermo e spostalo a sinistra o a destra per passare da una lettura alla successiva. Senti un leggero tocco a ogni lettura e il grafico non scorre mentre lo fai. Il pop-up resta per 2 secondi dopo che alzi il dito.

Funziona allo stesso modo sui [grafici aggiuntivi](#aaps-screens-additional-graphs) sotto il grafico della glicemia (IOB, COB...): tieni premuto su uno qualsiasi.

![Tieni premuto sul grafico della glicemia: il pop-up mostra ora, glicemia, IOB e basale](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Cambi di orario

Quando l'orologio del telefono ha subito un salto, per il passaggio all'ora legale o in un nuovo fuso orario, una linea verticale tratteggiata segna quel momento nel grafico della glicemia, con una piccola icona di orologio alla base. La stessa linea tratteggiata attraversa i [grafici aggiuntivi](#aaps-screens-additional-graphs) qui sotto.

![Il segnalino di cambio orario: una linea tratteggiata con un'icona di orologio, accanto alla linea dell'adesso](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Attiva le informazioni opzionali

Premi l'icona a **matita** nell'angolo in alto a destra del grafico per aprire le impostazioni del grafico:

![Impostazioni del grafico principale](../images/main/main_graph_settings.png)

* **Altezza grafico** regola l'altezza del grafico.
* **ACT** sovrappone la curva dell'attività dell'insulina: una linea continua giallo-verde <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (da non confondere con la previsione UAM gialla tratteggiata)
* **PRED** sovrappone le [linee di previsione](#aaps-screens-prediction-lines) (vedi sotto)

(aaps-screens-prediction-lines)=

#### Linee di previsione

Quando **PRED** è attivo, AAPS disegna le sue previsioni come **linee tratteggiate** a destra della linea dell'"adesso". Ogni previsione ha il suo colore. Il tema scuro usa tonalità più chiare degli stessi colori, e una linea dentro l'area verde del target può sembrare leggermente più verde.

| Linea                        | Tema chiaro                                                                                                                       | Tema scuro                                                                                                                         | Cosa prevede                      |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| **IOB** (blu)                | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | solo insulina                     |
| **COB** (arancione)          | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | CHO attivi                        |
| **UAM** (giallo)             | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | pasto non dichiarato              |
| **ZT** (azzurro)             | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | temp a zero (insulina fermata)    |
| **aCOB** (arancione pallido) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | solo con il vecchio algoritmo AMA |

Quando due previsioni danno gli stessi valori, i loro punti si sovrappongono e vedi solo uno dei colori (per esempio UAM sopra IOB quando la glicemia è piatta).

* Linea **COB** (arancione): [CHO attivi](CobCalculation.md) (in tutto AAPS l'arancione indica i COB e i carboidrati)
    
    Questa linea di previsione mostra dove andrà la tua glicemia (non i COB stessi!) in base alle impostazioni attuali del **Profilo**, supponendo che le deviazioni dovute all'assorbimento dei carboidrati restino costanti. Questa linea compare solo se ci sono CHO attivi noti.

* Linea **IOB** (blu): insulina attiva (in tutto AAPS il blu indica l'IOB e l'insulina)
    
    Questa linea di previsione mostra cosa succederebbe sotto l'effetto della sola insulina. Per esempio se hai fatto un bolo e poi non hai mangiato carboidrati.

* Linea **ZT** (azzurra): temp a zero (la glicemia prevista se fosse impostata una basale temporanea allo 0%)
    
    Questa linea di previsione mostra come cambierebbe la traiettoria della glicemia se il micro fermasse tutta l'erogazione di insulina (TBR allo 0%). La linea si ferma quando sale sopra il tuo target.
    
    *Questa linea compare solo quando si usa l'algoritmo [SMB](#Config-Builder-aps).*

* Linea **UAM** (gialla): [pasti non dichiarati](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Pasti non dichiarati significa che è stato rilevato un forte aumento della glicemia dovuto a pasti, adrenalina o altri fattori. La linea di previsione è simile alla **linea arancione dei COB**, ma suppone che le deviazioni diminuiscano a un ritmo costante (prolungando l'attuale ritmo di riduzione).
    
    *Questa linea compare solo quando si usa l'algoritmo [SMB](#Config-Builder-aps), **Abilita UAM** è attivo nelle impostazioni OpenAPS SMB e la glicemia sale più di quanto spieghi la sola insulina.*

* Linea **aCOB** (arancione pallido e trasparente): assorbimento accelerato dei carboidrati
    
    Simile ai COB, ma suppone una velocità fissa di assorbimento dei carboidrati di 10 mg/dL/5m (0,555 mmol/L/5m). Obsoleto e di utilità limitata.
    
    *Questa linea compare solo quando si usa il vecchio algoritmo [AMA](#Config-Builder-aps).*

Di solito la tua vera curva glicemica finisce in mezzo a queste linee, oppure vicino a quella le cui ipotesi assomigliano di più alla tua situazione.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Come AAPS trasforma le previsioni in una decisione di dosaggio

AAPS non eroga insulina basandosi solo sulla tua glicemia attuale: a ogni ciclo del loop (circa ogni 5 minuti) guarda insieme tutte le linee di previsione qui sopra e trova la linea d'azione più sicura.

La regola di base è **prima di tutto la sicurezza**: se *una qualsiasi* linea di previsione, in qualunque intervallo di tempo, scende sotto la tua soglia di sicurezza per la glicemia bassa, AAPS imposta una temp a zero (basale temporanea allo 0%) e non eroga altra insulina, anche se la tua glicemia attuale è alta. Solo quando ogni linea di previsione resta sopra quella soglia, AAPS valuta se erogare altra insulina.

Quando è sicuro erogare altra insulina, AAPS guarda dove la glicemia è prevista arrivare alla fine (la **glicemia finale prevista**, eventual BG) nelle previsioni combinate, e calcola quanta correzione serve per riportarla al target: la eroga con una basale temporanea aumentata oppure (se l'algoritmo oref1/[SMB](#Open-APS-features-super-micro-bolus-smb) è attivo) con un piccolo bolo immediato. Se la glicemia ora è alta ma sta già scendendo abbastanza da sola, AAPS aspetta, o può perfino ridurre la basale, invece di aggiungere insulina che spingerebbe ancora più in basso un'ipoglicemia successiva.

Per esempi pratici di questa logica decisionale con schermate reali, vedi gli [scenari di dosaggio nella guida per i clinici](#clinicianguide-dosing-scenarios): sono scritti per i clinici, ma valgono per qualsiasi utente di AAPS.

*Per la spiegazione tecnica completa di come vengono calcolate queste previsioni e la decisione di dosaggio che ne risulta, vedi la [documentazione di determine-basal di OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html) (in inglese).*

(aaps-screens-basals)=

#### Basali

La basale è disegnata in fondo al grafico della glicemia, in un blu più chiaro, così resta sotto il Limite BASSO: la basale più alta visibile arriva a poco più della metà del Limite BASSO.

Una linea **blu continua** mostra la basale erogata dal tuo micro e riflette l'erogazione reale nel tempo. L'area sotto la basale ha un riempimento leggero.

La linea **blu tratteggiata** è la velocità basale che ci sarebbe senza le regolazioni con basale temporanea (TBR).

#### Attività

La linea **gialla sottile** mostra l'attività dell'insulina.

Si basa sul calo di glicemia atteso dall'insulina presente nel tuo corpo, se non ci fossero altri fattori (come i carboidrati).

(AapsScreens-section-g-additional-graphs)=

(aaps-screens-additional-graphs)=

### Sezione E - Grafici aggiuntivi

Puoi attivare dei grafici aggiuntivi sotto il grafico principale. In [Modalità semplice](#preferences-simple-mode) i grafici aggiuntivi sono preimpostati e non si possono cambiare. Disattiva la **Modalità semplice** se vuoi impostare da solo la configurazione dei grafici aggiuntivi.

I grafici aggiuntivi seguono il grafico principale: quando fai scorrere o zoom sul grafico della glicemia, si muovono con lui. Anche trascinando di lato un grafico aggiuntivo, tutti i grafici scorrono. Non hanno etichette dell'ora proprie: leggi l'ora sul grafico della glicemia.

Per configurare un grafico aggiuntivo, premi l'icona a **matita** nel suo angolo in alto a destra:

![Altre impostazioni dei grafici](../images/main/main_additional_graph_settings.png)

Seleziona i chip corrispondenti ai dati che vuoi vedere in questo grafico; il pulsante **Rimuovi** elimina il grafico.

Una nuova installazione di **AAPS** parte senza grafici sotto il grafico della glicemia, perché il grafico della glicemia mostra già basale, boli, SMB e carboidrati. Se usavi già **AAPS**, i tuoi grafici vengono mantenuti: IOB (con Attività) e COB sono ancora mostrati sotto il grafico della glicemia dopo l'aggiornamento.

Per creare un altro grafico, premi **Aggiungi grafico** sotto l'ultimo grafico e seleziona i suoi chip nello stesso modo:

![Aggiungi grafico](../images/main/graph_add.png)

Il nuovo grafico è aggiunto sotto gli altri: qui un secondo grafico aggiuntivo con **SENS%** e **DEV**:

![Schermata principale con un secondo grafico aggiuntivo](../images/main/main_screen_additional_graph.png)

La maggior parte degli utenti trova adeguata questa configurazione dei grafici aggiuntivi:

* Grafico 1 con IOB, BAS
* Grafico 2 con COB, Variazione di sensibilità
* Grafico 3 con Deviazioni e BGI.

#### Insulina assoluta (ABS)

Insulina attiva, inclusi i boli **e la basale**.

(aaps-screens-iob)=

#### Insulina attiva (IOB)

Mostra l'insulina attiva (IOB) nel tuo corpo, cioè quella ancora in azione. Comprende l'insulina dei boli e delle basali temporanee (**ma esclude le basali impostate nel tuo profilo**).

Se durante il tempo DIA non ci fossero stati [SMB](#Open-APS-features-super-micro-bolus-smb), né boli, né TBR, questo valore sarebbe zero.

Gli SMB sono mostrati sul [grafico della glicemia](#aaps-screens-main-graph) come piccoli triangoli blu sul suo bordo inferiore, in tre dimensioni in base alla quantità rispetto all'SMB più grande della giornata.

L'IOB può essere negativo se non hai più insulina da boli e per un tempo lungo hai una basale temporanea a zero o bassa.

Il decadimento dipende dalle tue [impostazioni di DIA e del tipo di insulina](#Config-Builder-insulin-dia).

#### CHO attivi (COB)

Mostra i CHO attivi (COB), cioè i carboidrati nel tuo corpo non ancora assorbiti del tutto.

Il decadimento dipende dalle [deviazioni rilevate dall'algoritmo](../DailyLifeWithAaps/CobCalculation.md).

Se rileva un assorbimento di carboidrati più alto del previsto, verrà erogata insulina e l'IOB aumenterà (più o meno, a seconda delle tue impostazioni di sicurezza).

#### Variazione di sensibilità (SENS%)

Mostra la sensibilità rilevata da [Autosens](#Open-APS-features-autosens).

La sensibilità è un calcolo della sensibilità all'insulina, che cambia con l'attività fisica, gli ormoni ecc.

Nota: devi essere all'[Obiettivo 8](#objectives-objective8) perché il Rilevamento sensibilità/[Autosens](#Open-APS-features-autosens) possa adattare in automatico la quantità di insulina erogata. Prima di raggiungere quell'obiettivo, la linea nel tuo grafico è mostrata solo a titolo informativo.

### Sensibilità variabile (VSENS)

Mostra la sensibilità calcolata da [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Viene popolato solo se usi questa funzione.

(screen-heart-rate-steps)=

#### Frequenza cardiaca (HR) & Passi

Questi dati possono essere disponibili se usi uno [smartwatch Wear](../WearOS/WearOsSmartwatch.md). Attivali nell'app **AAPS** Wear e concedi il permesso per i dati sulla salute.

I passi sono disegnati come colonne e la frequenza cardiaca come una linea curva che si interrompe dove lo smartwatch non ha inviato dati.

#### Deviazioni (DEV)

* Le barre **grigie** mostrano una deviazione dovuta ai carboidrati.
* Le barre **verdi** mostrano che la glicemia è più alta di quanto l'algoritmo si aspettava. Le barre verdi indicano un aumento della resistenza in [Autosens](#Open-APS-features-autosens).
* Le barre **rosse** mostrano che la glicemia è più bassa di quanto l'algoritmo si aspettava. Le barre rosse indicano un aumento della sensibilità in [Autosens](#Open-APS-features-autosens).
* Le barre **gialle** mostrano una deviazione dovuta a UAM.
* Le barre **nere** mostrano piccole deviazioni che non vengono considerate per la sensibilità

#### Impatto sulla glicemia (-BGI)

Questa linea mostra di quanto la glicemia "dovrebbe" salire o scendere in base alla sola attività dell'insulina.

![Deviazioni e BGI](../images/main/graph_dev_bgi.png)

È utile mostrare questa linea insieme alle barre delle Deviazioni. Usano la stessa scala, ma diversa da quella degli altri dati opzionali, quindi è meglio mostrarle in un grafico separato, come sopra. Confrontare la linea BGI e le barre delle Deviazioni è un altro modo per capire come cambia la **glicemia**. Qui, nel momento segnato con **1**, le barre delle Deviazioni sono molto sopra la linea BGI: la glicemia sale più di quanto spieghi la sola attività dell'insulina (per esempio dopo i carboidrati). Nel momento segnato con **2**, le barre delle Deviazioni sono sotto lo zero (rosse): la glicemia è più bassa di quanto l'algoritmo si aspettava.

### Sezione F - Barra QuickLaunch

![Barra QuickLaunch](../images/main/main_quicklaunch_toolbar.png)

La barra mobile in fondo alla schermata contiene le tue azioni **[QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md)**. Il piccolo **ingranaggio** apre la configurazione di QuickLaunch, dove scegli quali pulsanti mostrare (trattamenti, voci del Careportal, azioni del CGM, le schermate del foglio **Gestisci**, i pulsanti [Assistente Rapido](../DailyLifeWithAaps/QuickWizards.md), le [Scene](../DailyLifeWithAaps/Scenes.md) e altro).

Qui sopra vedi una configurazione tipica: **Insulina**, **CHO** e **Calcolatore**.

Mentre il micro è **disconnesso**, i pulsanti dei trattamenti restano nella barra, per esempio per registrare l'insulina fatta con una penna (vedi [Insulina](#aaps-screens-buttons-insulin) più sotto). Le stesse azioni sono disponibili anche nel [foglio Trattamenti](#aaps-screens-treatments-sheet) della navigazione in basso.

(aaps-screens-buttons-insulin)=

#### Insulina

![Finestra dell'insulina](../images/v4/Screens/insulin_dialog.png)

Per erogare una certa quantità di insulina senza usare il [Calcolatore](#aaps-screens-bolus-wizard).

Attivando **Avvia TT Pasto a breve**, puoi avviare automaticamente il tuo [Target Temporaneo Pasto a breve](#TempTargets-eating-soon-temp-target).

Se non vuoi fare il bolo con il micro ma vuoi registrare una quantità di insulina (ad esempio insulina fatta con la penna), attiva "**Il bolo sarà solo registrato (non erogato dal micro)**". Una riga **Ora** aggiuntiva, impostata su **Adesso**, ti permette di registrare un'iniezione di insulina fatta nel passato: usa **-** / **+** per cambiarla, oppure tocca la freccia per scrivere i minuti o scegliere data e ora.

![La riga Ora, chiusa](../images/v4/Screens/insulin_dialog_record_only_time.png) ![La riga Ora, aperta con la freccia](../images/v4/Screens/insulin_dialog_time_open.png)

Puoi usare i pulsanti **+0,5 / +1,0 / +2,0** per aumentare in fretta la quantità di insulina. I valori degli incrementi si possono cambiare nelle [impostazioni del Calcolatore](#Preferences-deliver-this-part-of-bolus-wizard-result).

La finestra dell'insulina si può usare anche quando il micro è sospeso o disconnesso, per esempio per registrare l'insulina iniettata con una penna. In questo caso "**Il bolo sarà solo registrato (non erogato dal micro)**" è forzato su attivo (mostrato in rosso) e compaiono altri campi per scegliere il tipo di insulina e uno scostamento di **Ora** per un'iniezione fatta in passato:

![Finestra dell'insulina con il micro disconnesso](../images/main/insulin_dialog_pump_disconnected.png)

#### CHO

![Finestra dei CHO](../images/v4/Screens/carbs_dialog.png)

Per registrare i CHO senza fare un bolo.

Alcuni [Target Temporanei preimpostati](#TempTargets-hypo-temp-target) (Ipoglicemia, Pasto a breve, Attività) si possono avviare direttamente con gli interruttori in alto.

**Tempo Carbo**: quando mangerai / hai mangiato i carboidrati.

**Durata**: da usare per i ["carboidrati estesi"](ExtendedCarbs.md). Questa riga è chiusa, così non scrivi per errore i grammi al suo interno: usa **-** / **+** per cambiarla, oppure tocca la freccia per aprirla e scrivere un valore.

Puoi usare i pulsanti **+5 / +10 / +20** per aumentare in fretta la quantità di CHO.

#### Assistente Rapido

Inserisci facilmente la quantità di CHO e imposta le basi del calcolo con un solo pulsante preconfigurato.

I dettagli si impostano in [Assistente Rapido](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Sezione G - Navigazione in basso

La barra di navigazione in basso dà accesso a:

* **Trattamenti**: un foglio di azioni rapide con le tue azioni sui trattamenti:
    
    ![Foglio Trattamenti](../images/v4/Screens/treatments_sheet.png)

* **Scene** — apre un pannello con in alto la scena in esecuzione o la [scena In corso](#scenes-ongoing), poi le tue [scene](../DailyLifeWithAaps/Scenes.md) e le regole di **Automazione** contrassegnate come **Azione utente**. Le avvii da qui; gli elementi che non possono partire in questo momento sono attenuati, con il motivo. La **matita** in alto nel foglio apre **Gestisci → Scene**.

* **Gestisci**: il centro di tutto ciò che gestisci in **AAPS**: Profilo, Impostazioni insulina, Target Temporaneo, Assistente Rapido, Scene, Automazione, Cibo, Rotazione del Sito, Micro e Client autorizzati. Sotto ci sono le azioni sui dispositivi e sulla basale, come Inserimento sensore e Basale temporanea. Alcune voci compaiono solo se valgono per la tua configurazione: per esempio Carica/Riempi e il cambio della batteria dipendono dal tuo micro, e Basale temporanea, Bolo esteso e le voci del Careportal sono nascoste in [Modalità semplice](#preferences-simple-mode):
    
    ![Foglio Gestisci](../images/v4/Screens/manage_sheet.png)

* **Obiettivi**: i tuoi progressi negli [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md); un badge indica quanti sono completati. Questa voce scompare quando tutti gli obiettivi sono finiti, e non c'è in **AAPSClient**.

(aaps-screens-notifications)=

#### Notifiche

Sopra la barra in basso, a destra, può comparire una **bolla delle notifiche**. Raccoglie le notifiche attive di **AAPS**; il numero piccolo indica quante sono. Il suo colore segue la più importante: rosso per un messaggio urgente, verde per una semplice informazione.

![Schermata principale con la bolla delle notifiche](../images/main/main_screen_notification_bubble.png)

Tocca la bolla per aprire il pannello delle **Notifiche**. Ogni messaggio mostra l'ora in cui è stato generato. Premi **Ignora** sotto un messaggio per rimuoverlo; alcuni messaggi hanno invece un altro pulsante, che ti porta all'impostazione che richiede la tua attenzione.

![Pannello delle notifiche con un messaggio e il suo pulsante Ignora](../images/main/main_notification_panel.png)

(bolus-wizard)=

(aaps-screens-bolus-wizard)=

## Calcolatore

![Calcolatore](../images/v4/Screens/bolus_wizard.png)

Quando vuoi fare un bolo per un pasto, di solito lo fai da qui.

### Sezione I

L'intestazione **Calcolo** mostra il bolo calcolato. Se l'insulina attiva supera già il bolo calcolato, verrà mostrata solo la quantità di CHO ancora necessari.

Il Calcolatore si può usare con qualsiasi **glicemia**, anche quando è troppo alta o troppo bassa. Se la **glicemia** è sopra il target, al bolo del pasto viene aggiunta una correzione. Se la **glicemia** è sotto il target, il bolo viene ridotto e, se l'insulina già attiva è più di quella necessaria, il Calcolatore ti dice quanti CHO servono ancora, invece di proporre insulina.

La riga di icone sotto l'intestazione mostra quali dati entrano nel calcolo (glicemia, andamento, IOB, target temporaneo, COB). Premendo un'icona questa voce viene inclusa / esclusa dal calcolo; l'icona **(i)** mostra i numeri dettagliati del calcolo.

#### Combinazioni di COB e IOB e cosa significano

* Per sicurezza, l'IOB non si può disattivare quando i COB sono attivi, perché rischieresti di avere troppa insulina: **AAPS** non terrebbe conto di quella già erogata.
* Se attivi COB e IOB, vengono considerati i carboidrati non assorbiti non ancora coperti dall'insulina + tutta l'insulina erogata come TBR o SMB.
* Se attivi l'IOB senza i COB, **AAPS** tiene conto dell'insulina già erogata ma non la confronta con i carboidrati ancora da assorbire. Questo porta a un avviso di "CHO mancanti".
* Se fai un bolo per **cibo aggiuntivo** poco dopo un bolo per il pasto (per esempio un dolce in più), può essere utile **disattivare tutti i dati in ingresso**. In questo modo vengono aggiunti solo i nuovi CHO, perché il pasto principale non sarà necessariamente assorbito del tutto e subito dopo il bolo del pasto l'IOB non corrisponderà con precisione ai COB.
* Per sicurezza, un **Target Temporaneo** è incluso nel calcolo solo se attivi manualmente la sua voce.

(AapsScreens-section-j)=

### Sezione J - Campi di inserimento

Nel campo **CHO** inserisci la tua stima dei carboidrati, **in grammi**, per cui vuoi fare il bolo; i pulsanti **+** sotto servono ad aggiungerli in fretta. **AAPS** funziona solo con i grammi: se conti in unità di pane o scambi (*es.* gli scambi "CHO" di DAFNE), convertili in grammi prima di inserirli. Vedi la [nota sulle unità di pane](#your-aaps-profile-insulin-to-carbs-ratio) nella pagina del profilo.

#### Tipo di carboidrati: pane, dolce o pizza

Sotto il campo **CHO**, i pulsanti **Pane**, **Dolce** e **Pizza** dicono ad **AAPS** con che velocità viene assorbito il pasto. Con **Dolce** e **Pizza**, il bolo copre subito solo una parte dei carboidrati e il resto viene aggiunto dopo come eCarbs. Vedi [Tipo di carboidrati: pane, dolce o pizza](#AapsScreens-carbs-type) nella pagina Carboidrati estesi (eCarbs) per le percentuali e i tempi.

La riga **Correzione** serve se vuoi modificare la dose finale per qualche motivo.

Solo il campo **CHO** è sempre aperto. Le altre righe (**Correzione**, **Tempo Carbo**, **BG** e **Usa percentuale**) sono chiuse: mostrano il loro valore con i pulsanti **-** / **+**, così lo puoi cambiare a piccoli passi. Tocca la freccia per aprire una riga e scrivere un valore, e toccala di nuovo per chiuderla. Così eviti di scrivere per errore dei grammi nel campo **Correzione**.

![Righe chiuse nel Calcolatore](../images/v4/Screens/bolus_wizard_bottom.png)

Tocca un punto qualsiasi della riga **Profilo** per aprire l'elenco dei tuoi profili, poi tocca un nome per usare quel profilo in questo calcolo.

![L'elenco dei profili nel Calcolatore](../images/v4/Screens/bolus_wizard_profile_list.png)

Il campo **Tempo Carbo** serve per il pre-bolo: permette di dire al sistema che i carboidrati arriveranno dopo un po' di tempo. Puoi inserire un numero negativo in questo campo se stai facendo un bolo per carboidrati già assunti.

**Imposta allarme** (promemoria per mangiare): quando inserisci un tempo dei carboidrati nel futuro, compare un interruttore "**Imposta allarme**" che ti ricorda, all'ora indicata, di mangiare i carboidrati che hai inserito in **AAPS**:

![Imposta allarme per i CHO futuri](../images/v4/Screens/bolus_wizard_set_alarm.png)

Il promemoria parte quando il bolo è stato erogato. Mentre è in corso, sulla schermata principale una barra **È ora di mangiare** fa il conto alla rovescia, con **Stop** e **+5 min**. **+5 min** sposta di cinque minuti più avanti la fine dell'attesa, e la barra mostra l'attesa totale. Quando arriva il momento, il promemoria suona con un suono tutto suo, un dolce timer da cucina. Oltre a **Silenzia allarme** (la schermata resta aperta) e **Silenzia e chiudi**, la schermata dell'allarme offre **+5 min**, che avvia una nuova attesa di cinque minuti. Dopo che ha suonato, la barra mostra *Il tempo è scaduto* con **+5 min** e **Ignora**; anche **Silenzia e chiudi** rimuove la barra. Mentre il promemoria è attivo, una notifica sul telefono dice quando suona, per esempio *Suona a 19:25*, e mostra il tempo rimasto nella sua intestazione; l'orologio non mostra questa notifica una seconda volta. La barra e l'allarme sono mostrati anche su **AAPSClient** e sull'[orologio](#WearOsSmartwatch-wizard-carb-time). Il promemoria non crea un timer nell'app orologio del telefono. Se Android non permette ad **AAPS** di impostare allarmi, il Calcolatore ti chiede di consentire *Sveglie e promemoria* per **AAPS** nelle impostazioni di Android. La campanella non è disponibile per un tempo dei carboidrati nel passato.

![La barra È ora di mangiare sulla schermata principale, con +5 min e Stop](../images/main/main_eat_reminder_bar.png)

![La schermata dell'allarme È ora di mangiare: +5 min, Silenzia allarme, Silenzia e chiudi](../images/main/eat_reminder_alarm.png)

Il campo **BG** di solito è già compilato con l'ultima lettura del tuo CGM. Se non hai un CGM funzionante, resterà vuoto. Quando la lettura è recente, la riga **BG** resta chiusa. Il campo segue le nuove letture mentre il Calcolatore è aperto, finché non lo cambi tu.

Il pulsante del risultato in fondo mostra il bolo proposto; premendolo viene chiesta una conferma prima di erogare qualsiasi insulina. Mentre la conferma è in attesa, il loop non eroga SMB, così il bolo che confermi resta corretto. Se in quel momento viene erogato un SMB, **OK** aspetta che sia finito.

Da sapere:

* Se il bolo calcolato supera il tuo **[Bolo massimo](#Preferences-maximum-bolus)**, viene ridotto al bolo massimo e la conferma mostra l'avviso "Vincolo bolo applicato". Un [Assistente Rapido](../DailyLifeWithAaps/QuickWizards.md) invece viene rifiutato.
* Quando il bolo viene solo registrato (ad esempio mentre il micro è disconnesso), l'avviso "**Il bolo sarà solo registrato (non erogato dal micro)**" resta in alto nella finestra, anche quando scorri.
* Un bolo che fai a mano ha la precedenza su un [SMB](#Open-APS-features-super-micro-bolus-smb) in attesa di essere erogato: l'SMB viene scartato e il loop calcola di nuovo. Se un SMB è in erogazione proprio in quel momento, il tuo bolo viene rifiutato con il messaggio "Un SMB è in fase di erogazione. Riprova quando è finito." Non viene erogata insulina e i CHO inseriti con quel bolo non vengono salvati: aspetta un momento e inseriscili di nuovo.

(AapsScreens-wrong-cob-detection)=

#### Rilevamento errato dei COB

![Assorbimento lento dei carboidrati](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Se vedi l'avviso qui sopra dopo aver usato il Calcolatore, **AAPS** ha rilevato che il valore dei COB calcolato potrebbe essere sbagliato. Quindi, se vuoi fare un altro bolo dopo un pasto precedente con COB, fai attenzione al rischio di sovradosaggio!

Per i dettagli, vedi i consigli nella [pagina sul calcolo dei COB](#CobCalculation-detection-of-wrong-cob-values).

Cerchi la scheda **Azioni** di **AAPS** 3.x? Le sue funzioni sono passate alla schermata principale, al foglio **Gestisci** e alla barra QuickLaunch: vedi [Che fine ha fatto la scheda Azioni?](#screens-action-tab).

(aaps-screens-careportal)=

## Voci del Careportal

Le età e i livelli mostrati nella [riga di stato](#screens-sensor-level-battery) (sensore, insulina, cannula, batteria del micro) si basano sulle voci del Careportal: **Carica/Riempi** (registra i cambi di sito del micro e di cartuccia di insulina), **Inserimento sensore** e **Cambio batteria micro**.

Puoi registrarle dal pannello di stato espanso nella schermata principale, dal foglio **Gestisci**, oppure con i pulsanti [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md).

**Carica/Riempi** registra un cambio di sito del micro e/o un cambio di cartuccia di insulina, e può erogare una quantità di riempimento:

![Finestra Carica/Riempi](../images/dialogs/prime_fill.png)

**Inserimento sensore** e **Cambio batteria micro** chiedono solo l'ora dell'evento:

![Finestra Inserimento sensore](../images/dialogs/sensor_insert.png)

![Finestra Cambio batteria micro](../images/dialogs/pump_battery_change.png) Le voci Esercizio, avviso, domanda e nota riflettono il Careportal di Nightscout e sono forme particolari di note.

Nel foglio **Gestisci**, scorri in basso e premi **Careportal** per mostrare queste voci: **Controllo BG**, **Nota**, **Esercizio fisico**, **Domanda** e **Avviso**.

![Sezione Careportal del foglio Gestisci](../images/v4/Screens/manage_sheet_careportal.png)

**Controllo BG**, **Domanda** e **Avviso** ti permettono di inserire un valore di glicemia (da un glucometro, dal sensore o da un'altra fonte), una nota e l'ora dell'evento. In **Domanda** e **Avviso**, la riga della glicemia è chiusa e mostra il tipo di misura accanto al valore: se cambi il valore, il tipo passa da **Sensore** a **Glucometro**.

![Domanda con la riga della glicemia chiusa](../images/dialogs/careportal_question.png)

![Finestra Controllo BG](../images/dialogs/careportal_bg_check.png)

**Nota** ed **Esercizio fisico** ti permettono di inserire una durata (una riga chiusa: usa **-** / **+**, oppure tocca la freccia per scriverla), una nota e l'ora dell'evento:

![Finestra Esercizio fisico](../images/dialogs/careportal_exercise.png)

In tutte queste finestre (**Carica/Riempi**, **Inserimento sensore**, **Cambio batteria micro** e le voci del Careportal), l'ora dell'evento usa la stessa riga **Ora** della [finestra dell'insulina](#aaps-screens-buttons-insulin) e del Calcolatore: usa **-** / **+** per spostare l'ora a passi di 5 minuti (fino a una settimana indietro e 12 ore avanti), oppure tocca la freccia per scegliere una qualsiasi data e ora.

## Rotazione del Sito

**Gestisci → Rotazione del Sito** registra su una mappa del corpo dove hai messo ogni cannula e ogni sensore, così puoi ruotare i siti: vedi [Rotazione del Sito](#Aapsscreens-site-rotation) nella pagina Micro e cannule.

La **TDD** (dose totale giornaliera) e la regola pratica del rapporto basale/bolo sono spiegate nella [scheda Insulina delle Statistiche](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Insulina

![Schermata dell'insulina](../images/manage/insulin_profile.png)

**Gestisci → Impostazioni insulina** mostra e gestisce le tue configurazioni di insulina. Ogni configurazione è mostrata in una scheda con il suo **tempo di picco** e la sua **[DIA](#Config-Builder-insulin-dia)**; quella in uso è contrassegnata come **ATTIVO**. Sotto la scheda vedi la curva di attività. Puoi modificare il nome, il picco e la DIA di qualsiasi configurazione tranne quella attiva: per cambiare l'insulina che usi, [aggiungi una nuova configurazione e attivala](#Config-Builder-insulin-change-active).

Vedi [Durata dell'azione dell'insulina](#Config-Builder-insulin-dia) per sapere di più su cos'è e come impostarla.

## Stato micro

![Schermata di stato del micro virtuale](../images/v4/Pumps/virtual_pump_screen.png)

**Gestisci → Micro** (oppure **Configurazione → Micro → Apri plugin**) mostra lo stato del tuo micro: ultima connessione, basale di base, batteria, serbatoio...

* Le informazioni mostrate dipendono dal modello del tuo micro.
* Vedi la pagina [Micro compatibili](../Getting-Started/CompatiblePumps.md) per i dettagli.

## Loop, AMA / SMB

**Configurazione → Loop → Apri plugin** (e **Configurazione → APS → Apri plugin**) mostrano i dettagli dei calcoli dell'algoritmo e perché **AAPS** agisce in quel modo: ultima esecuzione, la richiesta risultante e i vincoli. La schermata del **Loop** elenca solo i vincoli che hanno davvero limitato la basale temporanea o l'SMB erogati (e perché il loop chiuso non è consentito, se è il caso); la schermata **APS** elenca tutti i vincoli entrati nel calcolo.

I calcoli vengono eseguiti ogni volta che il sistema riceve una nuova lettura dal CGM.

Per maggiori dettagli vedi la [sezione APS della pagina Configurazione](#Config-Builder-aps).

(aaps-screens-profile)=

## Profilo

![Profilo](../images/screens/Screenshots_Profile.png)

**Gestisci → Profilo** (oppure un tocco sul nome del profilo nella schermata principale) apre la schermata del Profilo: i tuoi profili come un carosello di schede da scorrere, con pulsanti per aggiungere, modificare, clonare, eliminare e **attivare** un profilo.

Il Profilo contiene le informazioni sulle tue impostazioni personali del diabete: per saperne di più vedi la pagina dettagliata **[Il tuo profilo AAPS](../SettingUpAaps/YourAapsProfile.md)**.

## Automazione

![Automazione](../images/v4/Screens/automation_overview.png)

**Gestisci → Automazione** elenca le tue regole di automazione. Vedi la pagina dedicata [qui](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Configurazione → Comunicazione → NSClientV3 → Apri plugin** mostra lo stato della connessione con il tuo sito Nightscout: URL, stato del websocket, coda e un registro dell'attività di sincronizzazione.

Le impostazioni si possono cambiare nelle [impostazioni di NSClient](#Preferences-nsclient).

Per la risoluzione dei problemi vedi questa [pagina](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Sorgente Glicemia - xDrip, BYODA...

![Schermata della Sorgente Glicemia](../images/screens/Screenshots_BGSource.png)

**Configurazione → Sorgente Glicemia → Apri plugin** mostra la cronologia delle letture del CGM e offre l'opzione di rimuovere le letture in caso di guasto (per esempio una compressione con valori bassi) o le letture duplicate.

## Cronologia trattamenti

Apri il **menu** (☰) e seleziona **Cronologia trattamenti** per vedere, controllare e correggere tutto ciò che **AAPS** ha registrato: CHO e boli, basali temporanee, target temporanei, cambi profilo, voci del Careportal, cambi di modalità del loop e voci dell'utente. Vedi [Cronologia trattamenti](#aaps-screens-treatments) nella pagina Rivedere i tuoi dati.

## Navigatore della cronologia

![Navigatore della cronologia](../images/v4/Screens/history_browser.png)

Apri il **menu** (☰) e seleziona **Navigatore della cronologia**.

Ti permette di tornare indietro nella cronologia di **AAPS**. Vedi la pagina dedicata [Rivedere i tuoi dati > Navigatore della cronologia](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Statistiche

![Statistiche](../images/v4/Screens/statistics.png)

Apri il **menu** (☰) e seleziona **Statistiche**.

Ti dà statistiche sulla tua dose totale giornaliera, sul tempo nell'intervallo, sul tuo profilo glicemico nell'arco della giornata (AGP) e sul tuo schema del ciclo dell'insulina, in quattro schede. Vedi la pagina dedicata [Rivedere i tuoi dati > Statistiche](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Assistente profilo

Apri il **menu** (☰) e seleziona **Assistente profilo**.

![Assistente profilo](../images/screens/profile_helper.png)

L'Assistente profilo ti permette di confrontare i profili e di generare profili di partenza per i bambini. Vedi [Il tuo profilo AAPS](../SettingUpAaps/YourAapsProfile.md), sezioni [Creare un Profilo da zero per un bambino](#your-aaps-profile-profile-from-scratch-for-a-kid) e [Confrontare due Profili](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widget nella schermata Home

**AAPS** offre cinque widget che puoi aggiungere alla schermata Home del telefono, per vedere i tuoi dati senza aprire l'app. Vedi la pagina dedicata [Widget nella schermata Home](../DailyLifeWithAaps/Widgets.md).

![Widget di AAPS nella schermata Home](../images/widgets/home_widgets_full_circle_small.png)