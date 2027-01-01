(operation-of-aaps-via-your-wear-os-smartwatch)=

# Controllo remoto da un orologio Wear OS

(Watchfaces-aaps-watchfaces)=

## Quadranti di AAPS

```{warning}
I quadranti classici di **AAPS** funzionano solo con Wear OS 5 e precedenti, e Wear OS 5 li limita già. Con **Wear OS 6 e successivi** l'app dell'orologio installa un solo quadrante nel Watch Face Format di Google: il tuo quadrante personalizzato come immagine, oppure il **Watchface con complicazioni**. Vedi [Modifiche ai quadranti di Wear OS](#wearos-watchface-changes) per sapere cosa smette di funzionare in ogni versione di Wear OS, e [il quadrante che AAPS installa](#wearos-aaps-v4-watchface) per Wear OS 6.
```

Con Wear OS 5 e precedenti, nell'app per l'orologio di **AAPS** sono integrati diversi quadranti classici. Mostrano il valore di glicemia con la variazione, l'IOB, la velocità basale attiva e un grafico delle letture. Funzionano due tocchi:

* Tocca due volte il valore di glicemia per aprire il menu principale di **AAPS**
* Tocca due volte il grafico per cambiare il suo intervallo di tempo

Con qualsiasi versione di Wear OS, le [complicazioni](#Watchfaces-complications) e i [tile](#WearOsSmartwatch-wear-os-tiles) descritti in questa pagina funzionano con ogni quadrante che ha spazio per mostrarli.

## Configurazione

Attiva **Smartwatch** in [**Configurazione** > **Comunicazione**](#Config-Builder-wear).

Per erogare un bolo o fare altre azioni dall'orologio, attiva **Controllo dello smartwatch**. Le opzioni del calcolatore per l'orologio si impostano nello stesso posto: vedi [Impostazioni > Smartwatch](#preferences-wear). Se **Controllo dello smartwatch** è disattivato, il telefono rifiuta ogni trattamento o cambio di modalità inviato dall'orologio, e l'orologio mostra *"Il controllo da smartwatch è disattivato nelle impostazioni Wear sul telefono."*

Con **Apri plugin** sulla scheda **Smartwatch** apri la schermata Wear:

![Schermata del plugin Wear](../images/screens/wear_plugin.png)

La riga in alto mostra il nome dell'orologio connesso, oppure **(Nessuno smartwatch connesso)**. Da questa schermata puoi

* Reinvia tutti i dati. Può essere utile se l'orologio non è stato connesso per un po' e vuoi inviargli le informazioni.
* Apri le impostazioni dell'orologio direttamente dal telefono.
* Scegliere quale quadrante installa **AAPS** sull'orologio (**Watchface installata sull'orologio**: il tuo quadrante personalizzato, oppure il quadrante con complicazioni). Questa scheda è mostrata solo mentre è connesso un orologio con **Wear OS 6** o successivo. Vedi [il quadrante che AAPS installa](#wearos-aaps-v4-watchface).
* Gestire la **Watchface personalizzata** (la scheda è mostrata mentre un orologio è connesso): **Carica watchface** invia un quadrante personalizzato all'orologio, **Informazioni watchface** elenca i dettagli del quadrante caricato e i campi che contiene, **Più quadranti** apre nel browser il [sito di scambio](../ExchangeSiteCustomWatchfaces/index.md) e **Esporta template** salva un template che puoi modificare. Sotto i pulsanti è mostrata un'anteprima del quadrante caricato. Vedi [Passare a un quadrante di AAPS](#WearOS_changing-to-AAPS-watchface).

Assicurati che le notifiche di AAPS non siano bloccate sull'orologio. La conferma di un'azione (per esempio un bolo o un target temporaneo) arriva con una notifica che devi far scorrere e spuntare.

## Accedere al menu principale di AAPS

![Menu principale di AAPS sull'orologio](../images/wearos/main_menu.png)

Per aprire il menu principale di **AAPS**, usa uno di questi modi:

* apri **AAPS** dall'elenco delle app dell'orologio
* tocca una complicazione di **AAPS** che apre il menu, vedi [Impostazioni delle complicazioni](#WearOsSmartwatch-complication-settings)
* tocca il tile **Grafico BG** con **Azione al tocco** impostata su **Menu principale**, vedi [Impostazioni dei tile](#WearOsSmartwatch-wear-os-tiles)
* su un quadrante classico di **AAPS**, tocca due volte il valore di glicemia

(WearOsSmartwatch-loop-status)=

## Schermata Stato loop

La schermata **Stato loop** riassume cosa sta facendo il loop, senza dover prendere il telefono. Aprila dal menu principale di AAPS (**Stato loop**, oppure **Stato → Loop**), oppure toccando la complicazione **Glicemia**. Il menu **Stato** ha anche una pagina **Micro** e una pagina **TDD** con le dosi totali giornaliere.

![Menu Stato: Micro, Loop e TDD](../images/wearos/status_menu.png)

![Schermata Stato loop](../images/wearos/loop_status.png)

La schermata è un elenco di schede. Scorri in basso per vederle tutte:

* **Modalità esecuzione** — la modalità attuale (loop chiuso, loop aperto, LGS, sospeso, disconnesso…) e, per una modalità temporanea, per quanto tempo ancora resta attiva.
* **Risultato del loop** — quando il loop è stato eseguito l'ultima volta, e la basale temporanea o l'SMB che ha richiesto.
* **Scena** — solo mentre è attiva una [scena](#scenes-from-watch): il suo nome, il tempo rimasto (oppure **Fino alla fine** per una scena senza ora di fine) e la scena **Follow-up** che parte quando finisce.
* **Target** — il tuo target, e il target temporaneo se ce n'è uno attivo.
* **Profilo** — il nome del profilo attivo, con la sua **Percentuale** e il suo **Timeshift** quando non hanno i valori predefiniti. Un cambio profilo temporaneo è evidenziato e mostra per quanto tempo ancora resta attivo e il profilo a cui **Ritorna a** quando finisce.
* **Sensibilità** — le stesse righe del chip della sensibilità nella schermata principale del telefono: il valore di Autosens e l'ISF del profilo, variabile ed effettivo.

Una piccola icona di scena accanto a una modalità di esecuzione, a un target temporaneo o a un cambio profilo significa che è stato **impostato dalla scena attiva**. La stessa icona è mostrata nel selettore della **Modalità esecuzione**.

![Scheda Profilo con un cambio profilo temporaneo impostato da una scena](../images/wearos/loop_status_profile_scene.png)

(WearOsSmartwatch-bolus-calculator)=

## Il calcolatore del bolo sull'orologio

Apri **Calcolatore** dal menu principale di **AAPS**, dal [tile Azioni](#WearOsSmartwatch-wear-os-tiles) o da una complicazione impostata per aprire il calcolatore. Passa per alcune pagine; scorri da destra a sinistra per andare avanti:

| CHO                                                                     | Richiesta                                                               | Risultato                                                              | Calcolo                                                                            | Conferma                                                               |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ![Pagina Carboidrati](../images/wearos/calculator/calculator_carbs.png) | ![Pagina Richiesta](../images/wearos/calculator/calculator_request.png) | ![Pagina Risultato](../images/wearos/calculator/calculator_result.png) | ![Dettagli del calcolo](../images/wearos/calculator/calculator_result_details.png) | ![Pagina Conferma](../images/wearos/calculator/calculator_confirm.png) |

1. **Carboidrati**: inserisci i carboidrati con i pulsanti **+10**, **+5**, **−** e **+**.
2. **Richiesta**: l'ultima pagina prima che subentri il telefono. Mostra quello che hai inserito: i carboidrati e, se li usi, il tipo di pasto, il tempo dei carboidrati e la percentuale, vedi [Pagine opzionali](#WearOsSmartwatch-calculator-optional-pages). Tocca la spunta per inviare la richiesta al telefono, che esegue il calcolo.
3. **Risultato**: il bolo che **AAPS** propone, con sotto i carboidrati: i carboidrati subito e gli eCarbs più tardi, il tempo dei carboidrati e la campanella del promemoria per mangiare. Regola la dose con **−** e **+**, vedi sotto. Scorri in basso fino alla scheda **Calcolo**: toccala per vedere ogni riga del calcolo, come sul telefono.
4. **Conferma**: scorri alla seconda pagina e tocca la spunta. Il telefono eroga il bolo e registra i carboidrati.

(WearOsSmartwatch-calculator-optional-pages)=

### Pagine opzionali

Tre impostazioni dell'orologio aggiungono ciascuna una pagina dopo **Carboidrati**. Sono disattivate in modo predefinito. Apri il menu principale di **AAPS**, poi **Impostazioni** > **Interfaccia**, e attiva quelle che vuoi; se ne attivi più di una, le pagine seguono questo ordine: **Tipo di pasto**, **Tempo Carbo**, **Percentuale**. I puntini in basso nel calcolatore mostrano quante pagine ha.

| Impostazioni                                                                                       | Tipo di pasto                                                                 | Tempo Carbo                                                                 | Percentuale                                                                  |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| ![Impostazioni del calcolatore sull'orologio](../images/wearos/calculator/calculator_settings.png) | ![Pagina Tipo di pasto](../images/wearos/calculator/calculator_meal_type.png) | ![Pagina Tempo Carbo](../images/wearos/calculator/calculator_carb_time.png) | ![Pagina Percentuale](../images/wearos/calculator/calculator_percentage.png) |

* **Calcolatore Tipo Di Pasto**: **Pane**, **Dolce** o **Pizza**, che divide i carboidrati di un pasto lento in carboidrati subito ed eCarbs più tardi, vedi [Scegliere il tipo di pasto](#WearOsSmartwatch-wizard-meal-type).
* **Calcolatore Tempo Del Pasto**: i minuti che mancano al pasto, con una campanella **Imposta allarme** per il promemoria per mangiare, vedi [Tempo dei carboidrati e promemoria per mangiare](#WearOsSmartwatch-wizard-carb-time).
* **Calcolatore percentuale**: una percentuale del bolo calcolato, per esempio il 70 % se vuoi una dose più piccola. Parte dalla **Percentuale bolo** delle [impostazioni del Calcolatore](#Preferences-deliver-this-part-of-bolus-wizard-result) del telefono, cioè il 100 % se non l'hai cambiata. Vedi anche la nota in [Regolare il bolo nella pagina del risultato](#WearOsSmartwatch-wizard-result).

(WearOsSmartwatch-wizard-result)=

### Regolare il bolo nella pagina del risultato

La pagina del risultato mostra il bolo che **AAPS** propone, insieme a un pulsante **−** e a un pulsante **+**. Usali per regolare la dose prima di confermarla, senza tornare al telefono.

| Proposto                                                                        | Di Più                                                                               | Meno                                                                                   |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| ![Il bolo proposto](../images/wearos/calculator/calculator_result_proposed.png) | ![Il bolo aumentato di 0,20 U](../images/wearos/calculator/calculator_result_up.png) | ![Il bolo diminuito di 0,10 U](../images/wearos/calculator/calculator_result_down.png) |

* Ogni pressione cambia il bolo di **un passo del tuo micro**, così le quantità proposte corrispondono sempre a quelle che il micro può davvero erogare.
* **Tieni premuto** un pulsante per continuare a cambiare il valore. Più a lungo tieni premuto, più va veloce.
* Non puoi scendere sotto **0 U**, né salire sopra l'impostazione di **bolo massimo**.

Il totale aggiornato è mostrato nella pagina del risultato, così vedi sempre la quantità che stai per confermare. La variazione è mostrata dopo i carboidrati, per esempio *(+0,20 U)*, e il pulsante che hai usato diventa verde per aumentare o rosso per diminuire.

Se **AAPS** ha dovuto limitare la dose, per esempio perché il bolo calcolato supera l'impostazione di **bolo massimo**, lo dice una riga di avviso color ambra sotto il totale (per esempio *"Bolus constraint applied"*). Lo stesso vale per una quantità di carboidrati limitata.

```{note}
**Non è la stessa cosa di Calcolatore percentuale**

L'impostazione **Calcolatore percentuale** ti permette di inserire una *percentuale* del bolo calcolato **prima** che appaia la pagina del risultato. I pulsanti **−** e **+** regolano la *quantità finale* **nella** pagina del risultato. Puoi usare entrambi.
```

(WearOsSmartwatch-wizard-meal-type)=

### Scegliere il tipo di pasto

Il calcolatore dell'orologio può dividere i carboidrati di un pasto lento in carboidrati subito ed eCarbs più tardi, come il [tipo di carboidrati](#AapsScreens-carbs-type) del calcolatore sul telefono. Attiva **Calcolatore Tipo Di Pasto** in **Impostazioni** > **Interfaccia** dell'orologio. L'impostazione è disattivata in modo predefinito, e in quel caso la pagina **Tipo di pasto** viene saltata.

* Dopo aver inserito i carboidrati, una pagina **Tipo di pasto** mostra tre icone: **Pane**, **Dolce** e **Pizza**. Tocca un'icona: sotto le icone compaiono il suo nome e i carboidrati che ne risultano, per esempio *65 g* per il pane, oppure *52+22 g* per la pizza (52 g subito e 22 g di eCarbs più tardi). **Pane** è il valore predefinito e tiene tutti i carboidrati subito.
* Le pagine di richiesta e di conferma mostrano i carboidrati nello stesso modo (*52+22 g*). La pagina del risultato mostra anche quando iniziano gli eCarbs e quanto durano.
* Il bolo è calcolato solo per i carboidrati mangiati subito. La divisione usa gli stessi numeri del calcolatore sul telefono.

(WearOsSmartwatch-wizard-carb-time)=

### Tempo dei carboidrati e promemoria per mangiare

Se **Calcolatore Tempo Del Pasto** è attivo in **Impostazioni** > **Interfaccia** dell'orologio, dopo i carboidrati arriva una pagina **Tempo Carbo**: i minuti che mancano al pasto, come il [tempo dei carboidrati](#aaps-screens-bolus-wizard) del calcolatore sul telefono. **Ora** è il valore predefinito. **−** e **+** lo spostano a passi di 5 minuti, fino a un'ora prima o dopo adesso. Un orario nel passato è per carboidrati che hai già mangiato.

Con un orario nel futuro, sotto il valore compare una campanella **Imposta allarme**. È attiva in modo predefinito; toccala per disattivarla. Le pagine di richiesta e di risultato mostrano il tempo dei carboidrati, per esempio *+30 min*, e la campanella. Il telefono registra i carboidrati a quell'ora, sposta con sé gli eCarbs del tipo di pasto e avvia il suo promemoria **È ora di mangiare**.

| Risultato                                                                                                         | Grafico BG                                                                            | In esecuzione                                                                          | È ora di mangiare                                                              |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| ![Pagina del risultato con un tempo dei carboidrati](../images/wearos/calculator/calculator_result_carb_time.png) | ![Il promemoria nel grafico BG](../images/wearos/eat_reminder/eat_reminder_graph.png) | ![Il promemoria in esecuzione](../images/wearos/eat_reminder/eat_reminder_running.png) | ![Il promemoria suona](../images/wearos/eat_reminder/eat_reminder_ringing.png) |

Il promemoria vive anche sull'orologio, quindi suona anche quando il telefono non è a portata di mano:

* La schermata **Grafico BG**, il tile **Grafico BG** e il grafico del **Watchface con complicazioni** disegnano una linea arancione tratteggiata dove suona il promemoria, con accanto i minuti rimasti.
* Mentre è attivo, nel flusso delle notifiche c'è una notifica silenziosa **È ora di mangiare** con **Stop** e **+5 min**. Torna a comparire se la fai scorrere via, finché il promemoria non è finito.
* Quando arriva il momento, l'orologio vibra, e di nuovo ogni mezzo minuto per cinque minuti finché non rispondi. La notifica offre **Silenzia** e **+5 min**, e anche farla scorrere via la silenzia.

**Stop**, **Silenzia** e **+5 min** fanno la stessa cosa sull'orologio, sul telefono e su un **AAPSClient**, e tutti mostrano lo stesso promemoria.

(Watchfaces-complications)=

## Complicazioni

La *complicazione* è un termine dell'orologeria tradizionale, dove indica un'aggiunta al quadrante principale, come un'altra piccola finestra o un sotto-quadrante (con la data, il giorno della settimana, la fase lunare, ecc.). Wear OS 2.0 introduce questo concetto per permettere fornitori di dati personalizzati, come meteo, notifiche, contatori di attività fisica e altro, da aggiungere a qualsiasi quadrante che supporti le complicazioni.

L'app AAPS per Wear OS supporta le complicazioni dalla build `2.6` e permette di configurare qualsiasi quadrante di terze parti che le supporta per mostrare i dati di AAPS (glicemia con la tendenza, IOB, COB, ecc.).

Le complicazioni servono anche come **scorciatoia** per le funzioni di AAPS. Toccandole puoi aprire menu e finestre di AAPS (a seconda del tipo e della configurazione della complicazione).

![Il Watchface con complicazioni, con ogni posto occupato da una complicazione di AAPS](../images/wearos/complications_on_watchface.png)

### Tipi di complicazione

L'app AAPS per Wear OS fornisce solo dati grezzi, in formati predefiniti. Spetta al quadrante di terze parti decidere dove e come mostrare le complicazioni: layout, bordo, colore e carattere. Tra i molti tipi di complicazione di Wear OS, AAPS usa:

* `SHORT TEXT` - Contiene due righe di testo, di 7 caratteri ciascuna, a volte chiamate valore ed etichetta. Di solito sono mostrate dentro un cerchio o una piccola pillola, una sotto l'altra o affiancate. È una complicazione con pochissimo spazio. AAPS cerca di togliere i caratteri superflui per farla stare: arrotonda i valori, toglie gli zeri iniziali e finali, ecc.
* `LONG TEXT` - Contiene due righe di testo, di circa 20 caratteri ciascuna. Di solito sono mostrate dentro un rettangolo o una pillola lunga, una sotto l'altra. Si usa per più dettagli e per lo stato in forma di testo.
* `RANGED VALUE` - Usato per valori in un intervallo predefinito, come una percentuale. Contiene un'icona e un'etichetta, e di solito è mostrata come un quadrante circolare di avanzamento.
* `LARGE IMAGE` - Immagine di sfondo personalizzata che si può usare come sfondo (se il quadrante lo supporta).
* `SMALL IMAGE` / `MONOCHROMATIC IMAGE` - Una piccola icona. In un posto `SMALL IMAGE` AAPS la disegna con i suoi colori; in un posto `MONOCHROMATIC IMAGE` è il quadrante a colorarla.

### Configurare una complicazione

Per aggiungere una complicazione al quadrante, configuralo con una pressione lunga e tocca l'icona a forma di ingranaggio sotto. A seconda di come il quadrante le configura: tocca i segnaposto oppure entra nel menu di configurazione delle complicazioni del quadrante. Le complicazioni di AAPS sono raggruppate sotto la voce di menu AAPS.

Quando configuri le complicazioni sul quadrante, Wear OS mostra e filtra l'elenco delle complicazioni che stanno nel posto scelto sul quadrante. Se non trovi una complicazione nell'elenco, probabilmente il suo tipo non può essere usato in quel posto.

### Complicazioni fornite da AAPS

AAPS fornisce le complicazioni qui sotto. "Apre" è ciò che fa un tocco con **Azione al tocco della complicazione** lasciata su **Default**, vedi [Impostazioni delle complicazioni](#WearOsSmartwatch-complication-settings).

**Glicemia**

* **Glicemia** (`SHORT TEXT`, apre *Stato loop*): il valore di glicemia con la freccia di tendenza nella prima riga, l'età della lettura e la variazione nella seconda.
* **Glicemia (grande)** (`SHORT TEXT`, apre *Grafico BG*): il valore di glicemia da solo nella prima riga, così il quadrante può disegnarlo grande. L'età e la freccia di tendenza sono nella seconda riga.
* **Grafico BG** (`SMALL IMAGE` / `LARGE IMAGE`, apre *Grafico BG*): il grafico della glicemia come immagine, per i quadranti con un posto per le immagini. È il grafico del **Watchface con complicazioni**.
* **Stato Completo** (`LONG TEXT`, apre *Menu*): quasi tutti i dati in una riga: il valore di glicemia con la freccia di tendenza, la variazione e l'età della lettura, poi i CHO attivi, l'insulina attiva e la velocità basale.
* **Stato completo (capovolto)** (`LONG TEXT`, apre *Menu*): lo stesso, con le due righe scambiate, per i quadranti che mostrano solo una delle due righe di un posto `LONG TEXT`.

**Insulina e carboidrati**

* **Icona IoB** (`SHORT TEXT`, apre *Bolo*): l'insulina attiva con l'icona di una siringa.
* **IoB Dettagliato** (`SHORT TEXT`, apre *Bolo*): l'insulina attiva totale nella prima riga, la parte di bolo e quella di basale nella seconda.
* **Icona CoB** (`SHORT TEXT`, apre *Calcolatore*): i CHO attivi con l'icona dei carboidrati.
* **CoB dettagliato** (`SHORT TEXT`, apre *Calcolatore*): i CHO attivi adesso nella prima riga, i carboidrati ancora in arrivo (eCarbs) nella seconda.
* **CoB & IoB** (`SHORT TEXT`, apre *Calcolatore*): l'insulina attiva nella prima riga, i CHO attivi nella seconda.

**Basale e target**

* **Velocità basale** (`SHORT TEXT`, apre *Menu*): la velocità basale attuale.
* **BR & IoB** (`SHORT TEXT`, apre *Menu*): l'insulina attiva nella prima riga, la velocità basale nella seconda.
* **BR & Target** (`SHORT TEXT`, apre *Selettore del Target Temporaneo*): il target nella prima riga, con il tempo che resta quando è in corso un target temporaneo, e la velocità basale nella seconda.
* **Target** (`RANGED VALUE` / `SHORT TEXT`, apre *Selettore del Target Temporaneo*): il target nella prima riga e, mentre è in corso un target temporaneo, il tempo che gli resta nella seconda. {bdg-info}`AAPS 4.0.2+` Come indicatore mostra anche quanto tempo resta del target temporaneo. L'indicatore è pieno all'inizio e vuoto alla fine. Senza un target temporaneo è vuoto. Vedi [Barre laterali](#wearos-overview-watchface-side-bars) del Panoramica watchface.
* **BR, CoB & IoB** (`SHORT TEXT`, apre *Menu*): la velocità basale nella prima riga, i CHO attivi e l'insulina attiva nella seconda.

**Loop e telefono**

* **Modalità esecuzione** (`SMALL IMAGE` / `ICON`, apre *Selettore della modalità esecuzione*): la modalità attuale del loop come icona: loop chiuso, loop aperto, sospensione per glicemia bassa, sospeso, disconnesso o disabilitato. Un tocco apre un selettore con i cambi di modalità consentiti in quel momento, per esempio **Sospendi loop**, **Disconnetti micro**, **Riprendi loop** o **Riconnetti micro**. Lo stesso selettore è nel menu principale di **AAPS**, sotto **Modalità esecuzione**.
* **Batteria uploader/telefono** (`RANGED VALUE` / `SHORT TEXT` / `ICON`, apre *Menu*): la batteria del telefono con **AAPS**, come indicatore con un'icona della batteria, come numero, o come sola icona. Si aggiorna insieme agli altri dati di **AAPS**, di solito ogni 5 minuti con una nuova lettura.
* **Serbatoio** {bdg-info}`AAPS 4.0.2+` (`RANGED VALUE` / `SHORT TEXT`, apre *Menu*): l'insulina rimasta nel micro, come indicatore con un'icona del serbatoio o come numero. Un micro patch misura il suo serbatoio solo fino a un limite. Un pod mostra "50+ U" con l'indicatore pieno finché non ha meno di 50 U. Per gli altri micro l'indicatore è pieno a 200 U o più.

Il selettore della **Modalità esecuzione**, aperto dalla complicazione, dal menu principale o dal tile Modalità esecuzione:

![Selettore della modalità di esecuzione con le modalità a cui puoi passare](../images/wearos/running_mode_picker.png)

(WearOsSmartwatch-temp-target-picker)=

### Selettore del Target Temporaneo

{bdg-info}`AAPS 4.0.2+` Il selettore del **Target Temporaneo** è un elenco dei target temporanei che puoi avviare. Un tocco sulla complicazione **BR & Target** o sulla complicazione **Target** lo apre. Lo aprono anche **Target Temporaneo** nel menu principale, **TempT** nel tile Azioni e **Preimpostazioni** nel tile Target Temporaneo. Prima della 4.0.2 questi aprivano la finestra per un target temporaneo personalizzato.

| È attivo un target temporaneo                                                                                                            | Preset che hai creato sul telefono                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Selettore del Target Temporaneo con il target temporaneo in corso, Annulla e il primo preset](../images/wearos/temp_target_picker.png) | ![Selettore del Target Temporaneo con due preset dell'utente e Target temporaneo personalizzato](../images/wearos/temp_target_picker_own_presets.png) |

* **La parte in alto** mostra il target in uso ora, con la sua unità. Per un target temporaneo con una fine mostra anche il tempo che resta. Un'icona di scena accanto al tempo significa che la [scena](#scenes-from-watch) attiva ha impostato il target.
* **Annulla** ferma il target temporaneo in corso. Compare solo mentre è in corso un target temporaneo.
* **I preset del telefono**, nello stesso ordine del telefono. Prima ci sono **Pasto a breve**, **Attività** e **Ipoglicemia**, poi i preset che hai creato tu, con una matita viola. Ogni preset mostra il suo target e la sua durata. Per aggiungere o cambiare un preset, vedi [Impostare e gestire i target temporanei](#TempTargets-manage-v4).
* **Target temporaneo personalizzato** apre la finestra dove imposti tu la durata e il target.

Un tocco su una riga invia la richiesta al telefono. Confermala sull'orologio, come per ogni altra azione.

Mentre una [scena](../DailyLifeWithAaps/Scenes.md) è in esecuzione, il telefono rifiuta un nuovo target temporaneo, tranne **Ipoglicemia**, e l'orologio mostra il messaggio del telefono. Vedi [Cosa non puoi cambiare mentre una scena è in esecuzione](#scenes-locks).

L'orologio riceve l'elenco dei preset dal telefono. Un telefono con un **AAPS** precedente alla 4.0.2 non invia nessun elenco. In questo caso il selettore mostra i tre preset fissi **Pasto**, **Attività fisica** e **Ipoglicemia**, senza target e durata, e nessuno dei preset che hai creato.

(WearOsSmartwatch-complication-settings)=

### Impostazioni delle complicazioni

Nel menu principale di **AAPS** sull'orologio, apri **Impostazioni** > **Complicazione**:

![Impostazioni > Complicazione sull'orologio](../images/wearos/settings_complication.png)

* **Azione al tocco della complicazione** (predefinita `Default`): cosa apre un tocco su una complicazione di **AAPS**, per tutte le complicazioni insieme: 
  * *Default*: ciò che apre la complicazione stessa, vedi l'elenco sopra
  * *Menu*: il menu principale di **AAPS**
  * *Calcolatore*: il calcolatore del bolo
  * *Trattamento*: la finestra del trattamento, insulina e carboidrati
  * *eCarbs*: la finestra degli eCarbs
  * *Stato*: il menu Stato
  * *Modalità esecuzione*: il selettore della modalità di esecuzione. Richiede che **Controllo dello smartwatch** sia attivo nelle impostazioni Smartwatch del telefono, altrimenti si apre il menu principale.
  * *Nessuno*: un tocco non fa nulla
* **Intervallo orario grafico glicemia** (predefinito `3 ore`): quante ore mostra la complicazione **Grafico BG**, 1, 3 o 6. Il tile Grafico BG ha un'impostazione propria.
* **Unicode nelle complicazioni** (predefinito `On`): le complicazioni usano simboli Unicode come `Δ` per la variazione, `⁞` come separatore e `⎍` per la velocità basale. Come appaiono dipende dal carattere del quadrante. Mettilo su `Off` quando un quadrante li disegna come riquadri o spazi vuoti.

(WearOsSmartwatch-wear-os-tiles)=

## Tile di Wear OS

I tile sono le pagine che raggiungi scorrendo dal quadrante. **AAPS** ne offre sette, ciascuno con un massimo di quattro pulsanti. Un tocco su un pulsante apre la finestra corrispondente sull'orologio, oppure ti chiede di confermare, e poi il telefono esegue il lavoro. Un tile è una scorciatoia, non uno schermo di stato: non conserva lo stato dell'app sul telefono.

Prima di usare i tile, attiva **Controllo dello smartwatch** in [Impostazioni > Smartwatch](#preferences-wear).

### Aggiungere un tile

Ci sono due modi, a seconda del tuo orologio e del tuo telefono:

1. Sull'orologio: scorri dal quadrante oltre l'ultimo tile fino a **Aggiungi tile** e scegli un tile di **AAPS**. Sulla maggior parte degli orologi, anche una pressione lunga su un tile apre la vista per aggiungere e rimuovere.
2. Sul telefono, nell'app companion del tuo orologio (**Galaxy Wearable** per Samsung, **Wear OS** per le altre marche): apri **Tile**, tocca **Aggiungi** e scegli i tile di **AAPS** che vuoi. Puoi cambiare l'ordine dei tile trascinandoli.

![I sette tile di AAPS nell'app companion](../images/wearos/tiles/tiles_list_companion_app.png)

### Impostazioni dei tile

I tile **Azioni**, **Target Temporaneo**, **Grafico BG** e **Scena** hanno impostazioni sull'orologio. Apri il menu principale di **AAPS**, poi **Impostazioni** > **Tile**, e scegli il tile. Anche una pressione lunga sul tile apre le sue impostazioni, tranne che sugli orologi Pixel. Gli altri tre tile sono riempiti dal telefono e non hanno nulla da impostare sull'orologio.

| Menu principale                                                                         | Impostazioni                                                             | Tile                                                                    |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| ![Menu principale di AAPS, Impostazioni](../images/wearos/tiles/tile_settings_menu.png) | ![Impostazioni, Tile](../images/wearos/tiles/tile_settings_settings.png) | ![Tile, scegli il tile](../images/wearos/tiles/tile_settings_tiles.png) |

Le impostazioni di un tile sono un elenco dei suoi quattro posti. Tocca un posto per scegliere cosa mostra, oppure **Nessuno** per lasciarlo vuoto.

| Pressione lunga sul tile                                                                            | Impostazioni del tile Target Temporaneo                                                                              |
| --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| ![Pressione lunga su un tile, tocca la matita](../images/wearos/tiles/tile_settings_long_press.png) | ![Impostazioni del tile Target Temporaneo, una voce per posto](../images/wearos/tiles/tile_settings_temp_target.png) |

Ogni tile ha quattro posti. Un tile con più voci mostra le prime quattro.

### Tile Azioni

![Tile Azioni](../images/wearos/tiles/tile_actions.png)

Scorciatoie verso le finestre dell'app **AAPS** per l'orologio. Scegli fino a quattro di queste nelle impostazioni del tile:

* **Calc**: il calcolatore del bolo, con l'inserimento dei carboidrati, una percentuale opzionale [1] e un tipo di pasto opzionale [2]
* **Tratt**: insulina e carboidrati in un colpo solo
* **Insulina**: un bolo, inserito in unità
* **CHO**: carboidrati, anche estesi. Si accetta anche una quantità **negativa**, fino ai CHO attivi attuali, per correggere carboidrati inseriti prima. Le rimozioni di carboidrati sono mostrate nel grafico BG dell'orologio.
* **CHO estesi**: carboidrati estesi
* **TempT**: il [selettore del Target Temporaneo](#WearOsSmartwatch-temp-target-picker), con i preset del telefono e un target temporaneo personalizzato. Prima di **AAPS** 4.0.2 apriva la finestra per un target e una durata a scelta.
* **Cambio profilo**: un cambio profilo con percentuale, spostamento orario e durata

![Impostazioni del tile Azioni: una voce per posto](../images/wearos/tiles/tile_settings_actions.png)

Le finestre che i pulsanti aprono. Scorri da destra a sinistra per raggiungere la pagina successiva di una finestra, e tocca la spunta nell'ultima pagina per inviare la richiesta al telefono:

| Tratt                                                                                            | Insulina                                                               | CHO                                                            | CHO estesi                                                           | Target temporaneo personalizzato                                                                        | Cambio profilo                                                                     |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| ![Finestra del trattamento, pagina dell'insulina](../images/wearos/dialogs/dialog_treatment.png) | ![Finestra dell'insulina](../images/wearos/dialogs/dialog_insulin.png) | ![Finestra dei CHO](../images/wearos/dialogs/dialog_carbs.png) | ![Finestra degli eCarbs](../images/wearos/dialogs/dialog_ecarbs.png) | ![Finestra del Target Temporaneo, pagina della durata](../images/wearos/dialogs/dialog_temp_target.png) | ![Finestra del cambio profilo](../images/wearos/dialogs/dialog_profile_switch.png) |

[1] In **Impostazioni** > **Interfaccia** dell'orologio, attiva **Calcolatore percentuale** per mostrare l'inserimento della percentuale nel calcolatore del bolo. La percentuale predefinita viene da ["Percentuale bolo"](#Preferences-deliver-this-part-of-bolus-wizard-result) del telefono. Le altre impostazioni del calcolatore sono quelle del telefono, in **Impostazioni** > **Impostazioni del Calcolatore**.

[2] In **Impostazioni** > **Interfaccia** dell'orologio, attiva **Calcolatore Tipo Di Pasto** per mostrare la pagina **Tipo di pasto**, dove scegli **Pane**, **Dolce** o **Pizza** per dividere i carboidrati di un pasto lento in carboidrati subito ed eCarbs più tardi. Vedi [Scegliere il tipo di pasto](#WearOsSmartwatch-wizard-meal-type).

### Tile Target Temporaneo

![Tile Target Temporaneo](../images/wearos/tiles/tile_temp_target.png)

Target temporanei dai preset del telefono. Imposta durata e target di ogni preset sul telefono, in **Impostazioni** > [Target temporanei predefiniti](#Preferences-default-temp-targets). Scegli fino a quattro di queste nelle impostazioni del tile:

* **Attività fisica**: per lo sport
* **Pasto**: pasto in arrivo, un target più basso per avere più insulina attiva al momento del pasto
* **Ipoglicemia**: un target più alto durante il trattamento di un'ipoglicemia
* **Manuale**: un target e una durata a scelta
* **Annulla**: ferma il target temporaneo in corso
* **Preimpostazioni** {bdg-info}`AAPS 4.0.2+`: apre il [selettore del Target Temporaneo](#WearOsSmartwatch-temp-target-picker) con tutti i preset del telefono.
* **I preset che hai creato sul telefono** {bdg-info}`AAPS 4.0.2+`: ognuno può avere un posto nel tile. Il posto mostra il nome del preset e una matita viola. Se cancelli un preset sul telefono, il suo posto nel tile resta vuoto, e le impostazioni del tile mostrano **Non disponibile** per quel posto.

### Tile Assistente Rapido

![Tile Assistente Rapido](../images/wearos/tiles/tile_quick_wizard.png)

Le voci dell'[Assistente Rapido](#quickwizards) del telefono che hanno **Mostra sull'orologio** attivo, entro il loro orario di validità. Una voce di carboidrati mostra i suoi carboidrati in g, una voce di insulina la sua dose fissa in U. Un tocco esegue la voce dopo una conferma sull'orologio. Non c'è nulla da impostare sull'orologio: modifica le voci sul telefono e attiva **Mostra sull'orologio** sotto **Selezione dispositivo** per ogni voce che vuoi sul tile. Fuori dall'orario di validità di tutte le tue voci, il tile mostra **Nessuna configurazione disponibile**.

![Una voce di Assistente Rapido con Mostra sull'orologio attivo, e il tile in cui appare](../images/wearos/quickwizard_watch_phone.png)

### Tile Scena

![Tile Scena](../images/wearos/tiles/tile_scene.png)

Le [Scene](#scenes-from-watch) del telefono. Nelle impostazioni del tile, ognuno dei quattro posti è impostato su **Automatico**, **Nessuno** o una scena. Un posto **Automatico** prende la scena successiva dall'elenco del telefono che nessun altro posto ha già preso. Un posto impostato su una scena che non esiste più sul telefono mostra **Non disponibile**.

![Impostazioni del tile Scena, quattro posti impostati su Automatico](../images/wearos/tiles/tile_settings_scene.png)

### Tile Modalità esecuzione

![Tile Modalità esecuzione](../images/wearos/tiles/tile_running_mode.png)

Le [modalità di esecuzione](#aaps-screens-running-mode) a cui puoi passare da quella attuale, con le stesse icone del telefono: loop chiuso, sospensione per glicemia bassa, loop aperto, disabilita loop, sospendi loop e disconnetti micro, oppure riprendi e riconnetti mentre una di queste è attiva. **Sospendi loop** e **Disconnetti micro** chiedono prima una durata. Il telefono decide quali modalità sono offerte; l'orologio mostra le prime quattro e omette **Disabilita loop** quando nell'elenco c'è **Sospendi loop**.

### Tile Azione utente

![Tile Azione utente](../images/wearos/tiles/tile_user_action.png)

Un pulsante per ogni [automazione](#automations-automation-triggers) del telefono il cui trigger è **Azione utente**. Un tocco ti chiede di confermare, poi il telefono esegue le azioni dell'automazione. I pulsanti prendono il nome dalle automazioni, quindi dai loro nomi brevi. Non c'è nulla da impostare sull'orologio.

### Tile Grafico BG

![Tile Grafico BG](../images/wearos/tiles/tile_bg_graph.png)

Il valore di glicemia con freccia, variazione ed età; sotto, IOB, COB, velocità basale e target; poi il grafico BG con le previsioni, i boli, i carboidrati e gli SMB. Due impostazioni sull'orologio: **Intervallo di tempo** (1, 3 o 6 ore) e **Azione al tocco**, che apre il **Grafico BG** completo, il **Menu principale** o la schermata **Stato loop**.

![La schermata Grafico BG](../images/wearos/bg_graph.png)

![Impostazioni del tile Grafico BG: Intervallo di tempo e Azione al tocco](../images/wearos/tiles/tile_settings_bg_graph.png)

## Always on

Questa sezione e la successiva valgono per i quadranti classici di **AAPS** su Wear OS 5 e precedenti. Su Wear OS 6 il **Watchface con complicazioni** ha un proprio display always-on, vedi [il quadrante che AAPS installa](#wearos-aaps-v4-watchface).

Una lunga durata della batteria è una sfida per gli smartwatch Android Wear OS. Alcuni smartwatch arrivano fino a 30 ore prima di dover essere ricaricati. Per risparmiare al massimo la batteria, il display dovrebbe essere spento quando non lo usi. La maggior parte degli orologi supporta il display "Always on" (sempre acceso).

Dalla versione 3 di AAPS possiamo usare "Semplifica UI" in modalità always-on. Questa interfaccia contiene solo la glicemia, la direzione e l'ora. Questa interfaccia è ottimizzata per il risparmio energetico: si aggiorna meno spesso, mostra meno informazioni e accende meno pixel per risparmiare batteria sui display OLED.

La modalità con interfaccia semplificata è disponibile per i quadranti Digital Style e Personalizzato. L'interfaccia semplificata è opzionale e si configura nelle impostazioni del quadrante (tieni premuto il quadrante e tocca "modifica" o l'icona a forma di ingranaggio). Seleziona la configurazione "Semplifica UI" e impostala su "Modalità Always On" o "Always On e Ricarica".

### Modalità notturna

Durante la ricarica sarebbe utile che il display restasse "always-on" e mostrasse la tua glicemia durante la notte. Però i quadranti standard sono troppo luminosi e hanno troppe informazioni, e con gli occhi assonnati i dettagli sono difficili da leggere. Per questo abbiamo aggiunto un'opzione che semplifica l'interfaccia del quadrante solo durante la ricarica, se è impostata nella configurazione.

La modalità con interfaccia semplificata è disponibile per i quadranti Digital Style e Personalizzato. L'interfaccia semplificata è opzionale e si configura nelle impostazioni del quadrante (tieni premuto il quadrante e tocca "modifica" o l'icona a forma di ingranaggio). Seleziona la configurazione "Semplifica UI" e impostala su "Durante la ricarica" o "Always On e Ricarica".

Le opzioni sviluppatore di Android permettono all'orologio di restare attivo durante la ricarica. Per rendere disponibili le opzioni sviluppatore, vedi la [documentazione ufficiale](https://developer.android.com/training/wearables/get-started/debugging). Imposta “Rimani attivo durante la ricarica” su “on” nelle opzioni sviluppatore.

Nota: non tutti i display gestiscono bene la modalità always-on. Può causare il burn-in dello schermo, soprattutto sui vecchi display OLED. In genere gli orologi abbassano la luminosità del display per evitare il burn-in; controlla il manuale del tuo orologio, il sito del produttore o internet per dei consigli.

![Quadrante da comodino](../images/wearos/Watchface_nightstand.jpg)

![Interfaccia semplificata](../images/wearos/Watchface_simplified_ui.png)

(WearOsSmartwatch-phone-alarms)=

## Allarmi del telefono sull'orologio

![Un allarme del telefono sull'orologio](../images/wearos/alarm/phone_alarm_ringing.png)

L'orologio mostra gli allarmi del telefono, così vedi perché il telefono suona e puoi rispondere dal polso. L'orologio vibra, e di nuovo ogni mezzo minuto per cinque minuti finché non rispondi. Una notifica mostra il titolo e il testo dell'allarme, con le stesse risposte del promemoria [è ora di mangiare](#WearOsSmartwatch-wizard-carb-time):

* **Silenzia**, oppure scorri via la notifica: l'allarme si ferma e la schermata dell'allarme sul telefono si chiude.
* **Muto 5 min**: l'allarme si ferma e suona di nuovo dopo cinque minuti, sul telefono e sull'orologio.

Sull'orologio arrivano due tipi di allarme:

* La schermata dell'allarme del telefono (errori del micro, allarmi delle automazioni, allarmi della glicemia): **Silenzia** e **Muto 5 min**.
* Notifiche urgenti con un suono, come *Micro irraggiungibile* o un allarme di Nightscout: solo **Silenzia**. Il telefono ha solo **Ignora** per queste, e tornano da sole finché dura la loro causa.

Il promemoria *è ora di mangiare* non viene inviato in questo modo: lo fa suonare l'orologio da solo.

## Scorciatoia Posticipa avviso

L'orologio [mostra l'allarme](#WearOsSmartwatch-phone-alarms) da solo; la scorciatoia è un secondo modo per silenziarlo, con una sola pressione. Puoi creare una scorciatoia per posticipare gli avvisi/allarmi di AAPS. Silenziare il suono dall'orologio è comodo e più rapido, senza dover prendere il telefono. Nota: devi comunque controllare il messaggio di allarme sul telefono e gestirlo di conseguenza, ma puoi farlo più tardi. Se il tuo orologio ha due pulsanti, puoi assegnare un tasto al programma `Posticipa avviso AAPS`.

Per collegare il pulsante sul Samsung Watch 4 vai in `Settings > Advanced Features > Customize Buttons > Double press > Posticipa avviso AAPS`

Su un quadrante con complicazioni, una complicazione **App shortcut** impostata su **Posticipa avviso AAPS** fa la stessa cosa con un tocco. L'[impostazione alternativa del Watchface con complicazioni](#wearos-complications-watchface-setup) usa per questo il suo posto in alto a destra.

### Posticipare xDrip

Se usi xDrip e hai xDrip installato sull'orologio, la scorciatoia 'Posticipa avviso AAPS' posticipa anche qualsiasi allarme di xDrip.

## Consigli su prestazioni e durata della batteria

Gli orologi Wear OS sono dispositivi con pochissima energia a disposizione. Le dimensioni della cassa dell'orologio limitano la capacità della batteria inclusa. Anche con i recenti progressi di hardware e software, gli orologi Wear OS hanno ancora bisogno di essere ricaricati ogni giorno.

Se la durata della batteria che osservi è più corta di un giorno (dall'alba al tramonto), ecco alcuni consigli per risolvere i problemi.

Le parti che consumano di più la batteria sono:

* Display attivo con la retroilluminazione accesa (LED) o alla massima intensità (OLED)
* Disegno sullo schermo
* Comunicazione radio via Bluetooth

Non possiamo fare compromessi sulla comunicazione (servono dati aggiornati) e vogliamo mostrare i dati più recenti, quindi la maggior parte delle ottimizzazioni si può fare sul *tempo di accensione del display*:

* I quadranti di serie di solito sono ottimizzati meglio di quelli personalizzati scaricati dallo store.
* È meglio usare quadranti che limitano la quantità di dati mostrati in modalità inattiva / attenuata.
* Fai attenzione se mischi altre complicazioni, come i widget meteo di terze parti o altri che usano dati da fonti esterne.
* Parti da quadranti più semplici. Aggiungi una complicazione alla volta e osserva come influisce sulla durata della batteria.
* Usa un tema scuro sul quadrante. Sui display OLED meno pixel accesi significano meno consumo e meno burn-in.
* Verifica cosa funziona meglio sul tuo orologio: i quadranti di serie di AAPS o altri quadranti con le complicazioni di AAPS.
* Osserva per alcuni giorni, con diversi livelli di attività. La maggior parte degli orologi accende il display quando lo guardi, quando lo muovi e con altri comportamenti legati all'uso.
* Controlla le impostazioni globali del sistema che influenzano le prestazioni: notifiche, retroilluminazione/timeout del display attivo, quando si attiva il GPS.
* Guarda l'[elenco di telefoni e orologi testati](#Phones-list-of-tested-phones) e [chiedi alla community](../GettingHelp/WhereCanIGetHelp.md) le esperienze degli altri utenti e la durata della batteria che hanno riscontrato.
* **Non possiamo garantire che i dati mostrati sul quadrante o nella complicazione siano aggiornati**. Alla fine, spetta a Wear OS decidere quando aggiornare un quadrante o una complicazione. Anche quando l'app AAPS richiede un aggiornamento, il sistema può decidere di rimandarlo o ignorarlo per risparmiare batteria. Nel dubbio, e con la batteria dell'orologio scarica, controlla sempre l'app AAPS principale sul telefono.

(Watchfaces-troubleshooting-the-wear-app)=

## Risoluzione problemi dell'app Wear

Se l'orologio non mostra dati o mostra dati vecchi, controlla prima la connessione tra l'orologio e il telefono, vedi [Risoluzione problemi della comunicazione tra orologio AAPS e telefono AAPS](#wear-os-watch-phone-communication). Per un orologio con Wear OS 5, vedi anche le [raccomandazioni generali per la risoluzione dei problemi con Wear OS 5](#wear-os-5-troubleshooting). Una complicazione che non si aggiorna ha le stesse cause di un tile o di un quadrante che non si aggiorna, quindi controlla prima quelli.

## Sono disponibili anche altri quadranti personalizzati di AAPS

[Qui](../ExchangeSiteCustomWatchfaces/index.md) puoi scaricare file Zip con quadranti personalizzati creati da altri utenti.

## Crea il tuo quadrante

Se vuoi creare un tuo quadrante, segui la [guida qui](../ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md).

Quando hai creato una watchface personalizzata, puoi condividere la tua watchface personalizzata di **AAPS** con gli altri: il file zip si può caricare nella cartella "ExchangeSiteCustomWatchfaces" con una Pull Request su GitHub. Quando la pull request viene unita (merge), il team della documentazione estrae il file CustomWatchface.png e ne fa precedere il nome da quello del file Zip.

(WearOsSmartwatch-complications-watchface-download)=

## Crea la tua versione del Watchface con complicazioni

Il **Watchface con complicazioni** che **AAPS** installa su Wear OS 6 (vedi [il quadrante che AAPS installa](#wearos-aaps-v4-watchface)) è creato con **Watch Face Studio** di Samsung. Il file del progetto si scarica gratis, quindi puoi modificarlo a tuo gusto, oppure usarlo su un orologio con Wear OS 5 o precedente dove **AAPS** non lo installa:

[Watchface con complicazioni (AAPS V4), zip](https://github.com/openaps/AndroidAPSdocs/raw/refs/heads/master/docs/_static/wearos/Complications_watchface_AAPS_V4.zip)

Lo zip contiene quattro file:

* `AAPS V4_0_2.wfs`: il progetto. Aprilo in [Watch Face Studio](https://developer.samsung.com/watch-face-studio/download.html), cambia quello che vuoi e installalo da lì sull'orologio.
* `com.watchfacestudio.aapsv4.apk`: il quadrante così com'è, pronto da installare con [adb](https://developer.android.com/tools/releases/platform-tools): `adb install com.watchfacestudio.aapsv4.apk` con l'orologio connesso tramite debug ADB.
* `README.txt`: le due impostazioni consigliate per le complicazioni, le stesse della [pagina Wear OS](#wearos-complications-watchface-setup).
* `AAPS V4.png`: un'anteprima.

```{note}
**Non è un quadrante personalizzato**

Lo zip non è un quadrante personalizzato da usare con **Carica watchface** nel plugin **Smartwatch**, e il telefono non può installarlo. Va decompresso e installato sull'orologio con Watch Face Studio o con adb, come sopra.
```