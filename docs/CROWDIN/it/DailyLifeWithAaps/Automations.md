# Automazione

```{contents} In this page
:backlinks: entry
:depth: 2
```

## Cos'è un'Automazione?

"**Automazione**" è una funzione che può automatizzare dei compiti in AAPS.

L'Automazione esegue azioni specifiche in base a una o più condizioni o trigger. I trigger possono includere eventi irregolari come glicemia bassa o alta, o una certa quantità di insulina attiva (IOB) negativa. Le Automazioni possono gestire anche eventi ricorrenti, come pasti o attività fisica a certi orari, o quando l'utente è entro una certa distanza da una posizione GPS o nell'area di un SSID Wi-Fi. L'Automazione può eseguire il backup delle impostazioni di AAPS con una pianificazione o a ogni cambio di Pod.

Le regole di Automazione si creano e si modificano dalla schermata **Automazione** (**Gestisci → Automazione**). Ogni regola è definita da due elementi:

- Una o più condizioni, o "trigger", che avviano un'azione.

    Pensa a un orario, a un evento o al valore di una proprietà in AAPS

- Una o più azioni da eseguire.

    Per esempio un allarme, l'impostazione di una percentuale del profilo o l'esportazione delle impostazioni di AAPS al cambio del pod.


Le opzioni di Automazione sono molte e ti consigliamo di guardarle nell'app AAPS, nella sezione Automazione. Puoi anche cercare esempi di Automazioni di altri utenti nei gruppi di utenti AAPS su [**Facebook**](https://www.facebook.com/groups/AndroidAPSUsers) e [**Discord**](https://discord.gg/4fQUWHZ4Mw).

## Come possono aiutare le Automazioni

1. **Automatizzare i compiti ricorrenti:** eseguire azioni programmate senza intervento dell'utente.

1. **Meno stanchezza da decisioni:** il vantaggio principale delle **Automazioni** è togliere all'utente il peso di dover intervenire a mano in **AAPS**. [Una ricerca](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6286423/#ref4) stima che le persone con diabete di tipo 1 debbano prendere in media 180 decisioni in più al giorno. Le **Automazioni** possono alleggerire il carico mentale e liberare energie per altri aspetti della vita.

1. **Possibile miglior controllo glicemico:** per esempio, le **Automazioni** aiutano a impostare sempre i **Target Temporanei** quando servono, anche con giornate piene o nei momenti di distrazione. Per esempio, se un bambino con diabete ha sport a scuola il martedì alle 10 e il giovedì alle 14 e ha bisogno di un Target Temporaneo ("TT") alto 30 minuti prima dell'attività, il **Target Temporaneo** può essere attivato con un'**Automazione**.

1. **Personalizzare molto AAPS** per renderlo più o meno aggressivo in situazioni specifiche, secondo le preferenze dell'utente. Per esempio, avviare per un periodo di tempo definito una **Percentuale del profilo** ridotta se di notte compare **IOB** negativa, segno che il **Profilo** attuale può essere troppo forte.

L'esempio qui sotto mostra come un'**Automazione** possa eliminare dei passaggi.

L'utente fa sport ogni mattina alle 6: deve ricordarsi di impostare a mano in AAPS un "Target Temporaneo - Attività" alle 5, prima di allenarsi.

![Azioni manuali senza automazione](../images/Automations/automation_concept_manual.png)

L'utente ha impostato un'**Automazione** che alle 5 avvia un "Target Temporaneo - Attività", per avere **glicemia** e **IOB** ottimali in vista dello sport delle 6:

![Azioni eseguite da un'automazione](../images/Automations/automation_concept_automated.png)

## Cosa considerare prima di iniziare con le Automazioni

1. Prima di creare certe Automazioni, dovresti avere un buon controllo della **glicemia** con **AAPS**. Le Automazioni non vanno usate per compensare impostazioni non ottimali di basale, **ISF** o **CR** (ne parliamo meglio sotto). Evita di impostare un **Cambio profilo** automatico per compensare i rialzi di **glicemia** dovuti a _per es._ il cibo: è meglio gestirli in altri modi (SMB ecc.).

1. Come ogni tecnologia, **CGM**, **micro** e telefoni possono avere guasti: problemi tecnici o errori del sensore possono interrompere le azioni delle **Automazioni** e può servire un intervento manuale.

1. **I requisiti per le Automazioni possono cambiare con il cambiare delle abitudini**. Quando passi da un periodo di lavoro, scuola o vacanza a un altro, imposta un promemoria nel calendario per controllare quali **Automazioni** sono attive (sono facili da attivare e disattivare). Per esempio, se vai in vacanza e non ti serve più un'Automazione creata per lo sport a scuola o per l'attività fisica quotidiana, o devi cambiarne gli orari.

1. Le **Automazioni** possono andare in conflitto tra loro: controlla con attenzione ogni nuova **Automazione** in un ambiente sicuro e cerca di capire perché un'**Automazione** è scattata, o no, come ti aspettavi.

1. Se usi Autosens, prova a usare i **Target Temporanei** invece dei **Cambi profilo**. I **Target Temporanei** non riportano Autosens a 0. I **Cambi profilo** reimpostano Autosens.

1. La maggior parte delle **Automazioni** va impostata solo per un **tempo limitato**: poi **AAPS** può valutare di nuovo e ripetere l'**Automazione**, se serve e se la condizione è ancora vera. Per esempio, "avvia un target temporaneo di 7,0 mmol/L per 30 min" oppure "avvia **Profilo** al 110% per 10 min" _e_ "avvia un target temporaneo di 5,0 mmol/L per 10 min". Usare le **Automazioni** per fare cambiamenti permanenti (per es. un profilo con % più forte) rischia di causare ipoglicemia.

## Quando posso iniziare a usare le Automazioni?

Le **Automazioni** si possono usare a partire dall'**obiettivo 10**.

## Dove si trovano le Automazioni in AAPS?

Apri **Gestisci** nella navigazione in basso della schermata principale e seleziona **Automazione**.

## Come posso creare un'Automazione?

Per creare un'**Automazione**, premi il pulsante **+** nella schermata Automazione per creare una "regola":

![Creazione di un'Automazione](../images/Automations/automation_create.png)

* dai un titolo alla "regola" (Nome task);
* premi "**MODIFICA**" sotto **Condizione**. Nella schermata **Condizione**, scegli come combinare i trigger (**E**, **O**, **O esclusivo**) e premi "**Aggiungi trigger**":

![Condizione dell'Automazione](../images/Automations/automation_trigger_editor.png)

* aggiungi almeno un trigger:

![Trigger delle Automazioni](../images/Automations/automation_triggers.png)

* premi "**AGGIUNGI**" sotto **Azione** e seleziona un'azione:

![Azioni delle Automazioni](../images/Automations/automation_actions.png)

* salva la regola con il pulsante **Salva** e controlla che la casella a sinistra del nome della regola abbia la "spunta", per attivare l'**Automazione**:

![Automazione attivata](../images/Automations/automation_rule_activated.png)

Per disattivare una regola di **Automazione**, togli la spunta dalla casella a sinistra del nome dell'**Automazione**. L'esempio qui sotto mostra un'**Automazione** attivata (con la "spunta") o disattivata (senza "spunta"):

![Regole di automazione attivate e disattivate](../images/Automations/automation_rule_activated_deactivated.png)


Quando crei un'**Automazione**, puoi prima provarla attivando l'opzione "notifica" in "Azioni". Così **AAPS** mostra prima una notifica, invece di eseguire davvero un'azione. Quando sei sicuro che la notifica compare al momento e alle condizioni giuste, puoi modificare la regola di **Automazione** e sostituire la "Notifica" con un'"Azione".

![Azioni di avviso](../images/Automations/automation_alert_actions.png)

```{admonition} Important note
:class: note

Le **Automazioni** restano attive anche quando il Loop è disabilitato!
```


## Quando vengono controllate le regole

**AAPS** controlla tutte le regole di **Automazione** ogni volta che elabora una nuova lettura di glicemia: le regole sono valutate al ritmo del tuo CGM, anche a schermo spento. Le regole vengono controllate anche quando il telefono inizia a ricaricarsi, quando cambia la rete o la posizione e quando si connette un dispositivo Bluetooth. Viene eseguito un solo controllo alla volta, quindi una regola con azioni lunghe (per esempio un comando al micro) non può essere eseguita due volte.

## Limiti di sicurezza

Per le **Automazioni** ci sono dei limiti di sicurezza:

* Un **Target Temporaneo** impostato da un'**Automazione** deve essere tra 72 e 180 mg/dL (o tra 4 e 10 mmol/L).
* La **Percentuale del profilo** deve essere tra 50% e 130%.
* Tra un'esecuzione e l'altra di un'**Automazione** (e prima della prima esecuzione) ci sono almeno 5 minuti.

## Uso corretto dei valori negativi

```{admonition} Warning
:class: warning

Fai attenzione quando scegli un valore negativo in un'**Automazione**
```

Fai attenzione quando scegli un "valore negativo" nella "Condizione", come "è inferiore a", nelle **Automazioni**. Per esempio:

![Operatori di confronto](../images/Automations/automation_comparison_operators.png)

**Esempio 1:** creare una condizione **"è inferiore a"** "-0,1 mmol/l" (o "-2 mg/dl") farà:

Fa scattare un'**Automazione** per ogni numero **strettamente inferiore a** -0,1 (-2). Include numeri come -0,2, -0,3, -0,4 (-4, -6, -8) e così via. Ricorda che -0,1 (-2) stesso **non è** compreso in questa condizione. (La condizione "è uguale o inferiore a -0,1 mmol/l (-2 mg/dl)" _includerebbe_ -0,1 mmol/l o -2 mg/dl).

**Esempio 2:** una Condizione "è maggiore di" -0,1 mmol/L (-2 mg/dL) farà quanto segue:

Fa scattare un'**Automazione** per ogni numero **maggiore di** -0,1 mmol/L (-2 mg/dL). Include numeri come 0, 0,2, 0,4 mmol/L, (0, 4, 8 mg/dL) e ogni altro numero positivo.

È importante pensare bene a cosa vuoi ottenere con la tua **Automazione** quando scegli queste condizioni e questi valori.

(automations-automation-triggers)=
## Trigger delle Automazioni

![Trigger delle Automazioni](../images/Automations/automation_triggers.png)

Scorri in basso per vedere il resto dell'elenco:

![Trigger delle Automazioni, seguito](../images/Automations/automation_trigger_picker_2.png)

L'utente può scegliere tra vari "trigger". I trigger sono le condizioni che devono essere vere perché l'automazione venga eseguita. L'elenco qui sotto non è completo:

**Trigger:** collegamento delle condizioni

**Opzioni:**

Più condizioni possono essere collegate con
* "E"
* "O"
* "O esclusivo" (cioè le azioni avvengono se una sola delle condizioni, e non più di una, è vera)

**Trigger:** ora e tempo ricorrente

**Opzioni:**

* ora = singolo evento nel tempo
* tempo ricorrente = qualcosa che succede con regolarità (per es. una volta a settimana, ogni giorno lavorativo ecc.)

**Trigger:** posizione

**Opzioni:**

* in [Impostazioni > Automazione](#preferences-maintenance-settings), l'utente può scegliere il servizio di localizzazione che preferisce.

**Trigger:** servizio di localizzazione

**Opzioni:**

* Usa localizzazione passiva: **AAPS** rileva la posizione solo quando la richiedono altre app.
* Usa localizzazione di rete: posizione del tuo Wi-Fi.
* Usa localizzazione GPS (Attenzione! Può consumare molta batteria!)

**Trigger** : dati del micro e del sensore

* Trigger Età della cannula: disponibile per tutti i micro
* Trigger Età dell'insulina: disponibile per i micro supportati
* Trigger Età della batteria: disponibile per i micro supportati
* Trigger Età del sensore: sempre disponibile
* Trigger Attivazione pod: disponibile per i micro patch

Nota: con tutti i trigger sull'età, il confronto "uguale" difficilmente scatta; in quel caso servono due trigger per creare un intervallo

* Trigger Livello serbatoio: disponibile per tutti i micro; il confronto "NOT\_AVAILABLE" non funziona con questo trigger, perché in **AAPS** il valore è sempre presente
* Trigger Livello della batteria del micro: disponibile per i micro supportati; il confronto "NOT\_AVAILABLE" non funziona con questo trigger, perché in **AAPS** il valore è sempre presente

(automations-automation-action)=
## Azione

![Azioni delle Automazioni](../images/Automations/automation_actions.png)

Scorri in basso per vedere il resto dell'elenco:

![Azioni delle Automazioni, seguito](../images/Automations/automation_action_picker_2.png)

**Azioni:** avvia un **Target Temporaneo**

**Opzioni:**

* La **glicemia** deve essere tra 72 mg/dL e 180 mg/dL (4 mmol/L e 10 mmol/L)
* Il **TT** funziona solo se non c'è già un Target Temporaneo: **AAPS** aggiunge in automatico alla regola una riga "**Presupposti: Target temporaneo non esiste**"

**Azioni:** ferma un **Target Temporaneo**

**Opzioni:**

nessuno

**Azioni:** **Percentuale del profilo**

**Opzioni:**

* Il **Profilo** deve essere tra 50% e 130%
* funziona solo se la Percentuale precedente è 100%

**Azioni:** **Cambia smoothing** (nel gruppo **Loop & insulina**)

**Opzioni:**

* seleziona il [metodo di smoothing](../CompatibleCgms/SmoothingBloodGlucoseData.md) a cui passare. L'elenco è lo stesso di **Configurazione** > **Smoothing**, e l'azione fa esattamente ciò che fa un cambio lì: il nuovo metodo viene salvato, sincronizzato con i client accoppiati e i dati di glicemia vengono subito smussati di nuovo.
* viene eseguita solo se quel metodo di smoothing non è già attivo: **AAPS** aggiunge in automatico alla regola una riga "**Presupposti: Smoothing … non attivo**". Quando lo smoothing selezionato è già attivo, la regola viene saltata senza avvisi.
* Esempio: un sensore nuovo è spesso rumoroso nel primo giorno. Due regole con il trigger **Età del sensore** danno un filtro più forte mentre il sensore si assesta, e uno smoothing senza ritardo dopo:
  * **Età del sensore** inferiore a 24 h: **Cambia smoothing** in **Filtro Kalman**
  * **Età del sensore** superiore a 24 h: **Cambia smoothing** in **Smoothing medio**

**Azioni:** **Nota** (nel gruppo **Avvisi** dell'elenco)

**Opzioni:**

* seleziona l'evento da registrare: **Nota**, **Esercizio fisico**, **Domanda**, **Avviso** o **Cambio posizione cannula**, e una nota facoltativa. Il nome dell'azione cambia in quello dell'evento che selezioni.
* **Durata**: usata per **Nota**, **Esercizio fisico** e **Cambio posizione cannula**. **Domanda** e **Avviso** non hanno durata: registrano invece la tua glicemia attuale.
* **Cambio posizione cannula** azzera l'età della cannula, come se avessi registrato a mano un cambio di posizione. Esempio: alcuni micro (come il Combo) registrano da soli il cambio del serbatoio, ma non il cambio di posizione. Se cambi sempre entrambi insieme, una regola con **Età dell'insulina** inferiore a 1 ora ed **Età della cannula** superiore a 24 ore può registrare il cambio di posizione per te.

![Gli eventi dell'azione Nota](../images/Automations/automation_action_careportal_events.png) ![L'azione Nota impostata su Cambio posizione cannula](../images/Automations/automation_action_careportal_site_change.png)

**Azioni:** **Invia SMS a tutti i numeri** (nel gruppo **Avvisi**)

**Opzioni:**

* scrivi il testo del messaggio. Viene inviato a tutti i numeri di telefono autorizzati nelle impostazioni di [Comunicazioni SMS](../RemoteFeatures/SMSCommands.md). Il plugin Comunicazioni SMS deve essere attivo.

**Azioni:** **Cambia profilo in** (nel gruppo **Profilo**)

**Opzioni:**

* seleziona il **Profilo** da attivare. Viene attivato al 100%, senza spostamento orario. Se questo profilo è già attivo, l'azione non fa nulla.

**Azioni:** **Attiva/disattiva SMB** (nel gruppo **Loop & insulina**)

**Opzioni:**

* scegli **On** oppure **Off**. Cambia l'impostazione **Abilita SMB** di OpenAPS SMB, esattamente come se la cambiassi in **Impostazioni**, e resta così finché non la rimetti tu o un'altra regola.

**Azioni:** **Esegui Autotune** (nel gruppo **Loop & insulina**)

**Opzioni:**

* seleziona il profilo da regolare e il numero di giorni: vedi [Eseguire Autotune con una regola di automazione](#autotune-run-autotune-with-an-automation-rule).

**Azioni:** **Interrompi l'elaborazione** (nel gruppo **Loop & insulina**)

**Opzioni:**

* nessuna. Finché le condizioni di una regola con questa azione sono vere, **AAPS** non controlla le regole sotto di essa nell'elenco. Appena le sue condizioni tornano false, le regole sotto vengono controllate come di consueto. Aggiungila a una regola che deve avere la precedenza sulle regole sotto di essa (vedi [l'ordine delle Automazioni](#Automations-the-order-of-the-automations-in-the-list-matters)).

**Azioni:** **Esegui scena**, **Ferma scena**, **Abilita scena**, **Disabilita scena** (nel gruppo **Scene**)

**Opzioni:**

* seleziona la [scena](Scenes.md) da eseguire, fermare, abilitare o disabilitare.
* **Ferma scena** termina la scena selezionata solo se è la scena in esecuzione in quel momento. Se è in esecuzione un'altra scena, questa non viene toccata, e la regola viene saltata finché la scena selezionata non è in esecuzione. La scena termina come se l'avessi fermata tu: la sua scena successiva non viene avviata.
* Mentre una [scena](Scenes.md) è in esecuzione, è lei a gestire il Target Temporaneo e il profilo. Le azioni che avviano o fermano un Target Temporaneo, cambiano il profilo o cambiano la percentuale del profilo richiedono allora "nessuna scena in esecuzione", a meno che un'azione **Ferma scena** venga prima di loro nella stessa regola.

(Automations-order-of-actions)=
### L'ordine delle azioni in una regola

Le azioni di una regola vengono eseguite nell'ordine dell'elenco. Quando una regola ha più di un'azione, ogni azione ha una maniglia: tienila premuta per trascinare l'azione in alto o in basso.

L'ordine conta per i **Presupposti** che **AAPS** aggiunge a una regola. Un'azione precedente può terminare ciò che un'azione successiva ha bisogno di trovare terminato:

* *Ferma target temporaneo*, poi *Avvia target temporaneo*: la regola viene eseguita anche mentre un Target Temporaneo è in corso, perché la prima azione lo termina.
* *Ferma scena*, poi *Esegui scena* (o un'azione di Target Temporaneo o di profilo): la regola viene eseguita anche mentre la prima scena è in esecuzione. Così una sola regola può passare da una scena a un'altra.

I presupposti mostrati sotto la regola seguono ogni spostamento. Ogni presupposto viene controllato di nuovo subito prima che la sua azione venga eseguita. Se un'azione precedente non è riuscita a fare ciò che serviva, la regola si ferma lì e il [Registro delle Automazioni](#Automations-automation-logs) dice il perché, per esempio *Fermato, non vero adesso: Il target temporaneo non è impostato*.

Dopo aver aggiunto l'"Azione", devi cambiare i valori predefiniti con quelli che vuoi, toccandoli e modificandoli.

![Valori dell'azione Target Temporaneo](../images/Automations/automation_action_temp_target_values.png)

(Automations-the-order-of-the-automations-in-the-list-matters)=
## L'ordine delle **Automazioni** nell'elenco è importante
 **AAPS** esegue le regole create in ordine di priorità, a partire dall'alto dell'elenco delle **Automazioni**. Per esempio, se l'**Automazione** ‘Low’ è l'**Automazione** più importante, sopra tutte le altre regole, questa **Automazione** deve stare in cima alla lista delle **Automazioni** dell'utente, come mostrato sotto:


![Elenco delle regole di automazione](../images/Automations/automation_rule_list.png)

Per cambiare la priorità delle regole di **Automazione**, tieni premuta la maniglia **=** sul lato destro della regola. Riordina le **Automazioni** spostando le regole in su o in giù.

![Riordinare le regole di automazione](../images/Automations/automation_rule_reorder.png)

## Come cancellare le regole di Automazione

Per cancellare una regola di **Automazione**, tocca l'icona del cestino.

![Eliminare le regole di automazione](../images/Automations/automation_rule_delete.png)

## Esempi di Automazioni

Qui sotto trovi degli esempi di **Automazioni**. Altre discussioni sulle **Automazioni** e su come gli utenti hanno personalizzato la propria **Automazione** si trovano nei gruppi di discussione su Facebook o su Discord. Gli esempi qui sotto non vanno replicati senza aver capito bene come funzionerà l'**Automazione**.

(automations-low-glucose-temp-target)=
### Target Temporaneo per glicemia bassa

Questa **Automazione** avvia automaticamente un **Target Temporaneo** quando la **glicemia** scende sotto una certa soglia: qui, quando la glicemia è inferiore a 70 mg/dl, viene avviato un target di 110 mg/dl per 30 minuti:

![Esempio: regola per glicemia bassa](../images/Automations/automation_example_low_glucose_rule.png)

### Target Temporaneo all'ora di pranzo (con "Posizione")

![Esempio: regola per il pranzo](../images/Automations/automation_example_lunch_rule.png)

Questa **Automazione** è pensata per chi pranza al lavoro più o meno alla stessa ora ogni giorno lavorativo, e deve scattare solo se l'utente si trova in una certa "posizione".  Quindi, se un giorno l'utente non è al lavoro, questa **Automazione** non si attiva.

Questa **Automazione** imposta alle 13:00 un **Target Temporaneo** basso (Pasto a breve) per portare la glicemia a 90 mg/dL (o 5 mmol/L) in vista del pranzo.

Il trigger "Posizione" ha un nome, una posizione (tocca **Scegli dalla mappa**, oppure usa la tua posizione attuale) e un raggio in metri, e scatta quando sei dentro (o fuori) dall'area:

![Esempio: regola per il pranzo con condizione di posizione](../images/Automations/automation_example_lunch_location_condition.png)

A causa del collegamento "E", l'**Automazione** scatta solo nell'"ora scelta" e se l'utente si trova nella posizione selezionata.

L'**Automazione** non scatta in nessun altro momento in questo luogo, né a quest'ora fuori dal raggio di 50 metri attorno alla posizione scelta.

### Automazione con posizione basata sull'SSID Wi-Fi

Usare un SSID Wi-Fi è una buona opzione per far scattare un'**Automazione** quando sei nel raggio di una rete Wi-Fi specifica (rispetto al GPS): è abbastanza preciso, consuma meno batteria e funziona anche in ambienti chiusi, dove GPS e altri servizi di localizzazione potrebbero non essere disponibili.

Ecco un altro esempio: un **Target Temporaneo** solo nei giorni lavorativi, prima della colazione (1).


L'**Automazione** si attiva alle 5:30 solo dal lunedì al venerdì (2)  
e mentre il telefono è collegato alla rete Wi-Fi di casa (3).


Poi imposta un **Target Temporaneo** di 75 mg/dL per 30 minuti (4). Uno dei vantaggi di includere la posizione è che l'Automazione non scatta, per esempio, se l'utente è in viaggio in vacanza.

![Regola Wi-Fi: nome del task (1), condizione di orario nei giorni feriali (2) e condizione sull'SSID Wi-Fi (3)](../images/Automations/automation_example_wifi_rule.png)

Scorri in basso per vedere l'azione: un **Target Temporaneo** di 75 mg/dL per 30 minuti (4).

![Azione della regola Wi-Fi: avvia un target temporaneo di 75 mg/dL per 30 minuti (4)](../images/Automations/automation_example_wifi_action.png)

Ecco lo screenshot con i dettagli dei trigger delle **Automazioni**:

1) Sotto la "E" principale (devono essere vere entrambe le condizioni) 1) Tempo ricorrente = L,M,M,G,V alle 5:30  
1) Wi-Fi SSID = My_Home_WiFi_Name

![Esempio: condizione Wi-Fi](../images/Automations/automation_example_wifi_condition.png)

(automating-preference-settings-export)=

## Esportare automaticamente le impostazioni delle Preferenze

### Esportazioni automatiche: pianificate (ogni giorno)

Screenshot con i dettagli dei trigger delle Automazioni:

1) Condizione: Tempo ricorrente = L,M,M,G,V alle 8:00 1) Azione: Esportazione Impostazioni (in "Text in treatments" scrivi "Daily")

![Esportazioni pianificate](../images/Automations/automation_settings_export_daily.png)

Nota: l'esecuzione dell'esportazione viene registrata nel Careportal

L'azione aspetta che l'esportazione abbia raggiunto ogni posto che hai scelto (locale, archiviazione cloud o entrambi). Se un posto fallisce, l'azione fallisce e il messaggio dice quale, per esempio "*Impostazioni esportate localmente, ma l'esportazione su cloud è FALLITA!*".

### Esportazioni automatiche: attivazione del Pod (solo micro patch)

Screenshot con i dettagli dei trigger delle Automazioni:

1) Condizione: Attivazione pod 1) Azione: Esportazione Impostazioni (in "Text in treatments" scrivi "Pod Activation: settings export")

![Esportazione all'attivazione del Pod](../images/Automations/automation_settings_export_pod_activation.png)

Nota: l'esecuzione dell'esportazione viene registrata nel Careportal. Nota: l'Automazione **non scatta affatto** se prima non hai fatto un'esportazione manuale delle impostazioni. Vedi [Impostazioni → Manutenzione](#preferences-maintenance-settings) per attivare correttamente l'esportazione automatica delle impostazioni.


(Automations-automation-logs)=
## Registro delle Automazioni

**AAPS** mostra un registro degli eventi di **Automazione** più recenti in fondo alla schermata **Automazione**, sotto le regole. Usalo per verificare che le tue regole siano scattate come ti aspettavi.

Nell'esempio qui sotto è attiva la regola **Target Temporaneo per glicemia bassa** (1) (vedi sopra [Target Temporaneo per glicemia bassa](#automations-low-glucose-temp-target)). Il registro (2) mostra che alle 03:09 PM la glicemia è scesa sotto 70 mg/dL e la regola è scattata:
* l'azione era "Avvia target temporaneo: 110mg/dL@30 min": un **Target Temporaneo** di 110 mg/dL per 30 minuti;
* **OK** alla fine significa che l'azione è stata eseguita con successo.

![Schermata Automazione: una regola attiva (1) e la sua voce nel registro (2)](../images/Automations/automation_example_log.png)

(automations-troubleshooting)=

## Risoluzione problemi

* Problema: __le mie automazioni non vengono attivate da AAPS?__

Controlla che la casella a sinistra del nome dell'**Automazione** abbia la "spunta", così la regola è attiva:

![Regole di automazione attivate e disattivate](../images/Automations/automation_rule_activated_deactivated.png)

* Problema: __le mie automazioni vengono attivate nell'ordine sbagliato.__

Controlla l'ordine di priorità delle regole, come spiegato sopra.

* Problema: __una condizione mostra "Trigger sconosciuto … - mai vero".__

La regola contiene un trigger che questa versione di **AAPS** non riesce a leggere, per esempio dopo il ritorno a una versione più vecchia o dopo aver importato impostazioni da una versione più nuova. Un trigger così non è mai vero, quindi la regola non viene eseguita. Viene conservato com'è, così una versione più nuova può ancora usarlo. Modifica la regola e sostituisci il trigger, oppure aggiorna **AAPS**.

## Alternative alle Automazioni

Gli utenti esperti hanno altre possibilità per automatizzare i compiti, con IFTTT o con un'app Android di terze parti chiamata Automate. 
