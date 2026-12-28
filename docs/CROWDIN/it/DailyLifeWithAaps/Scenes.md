(scenes)=
# Scene (preset per le situazioni)

Una **scena** è un preset con un nome che applica **un gruppo di azioni in una volta**: per esempio un preset *Sonno*, *Esercizio fisico* o *Giorno di malattia* che cambia il profilo, imposta un target temporaneo, attiva o disattiva gli SMB e aggiunge una nota del Careportal con un solo tocco, se vuoi per una durata stabilita.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Cos'è una scena

Invece di cambiare più cose a mano ogni volta che si presenta una situazione ricorrente, le imposti una volta sola come scena e la attivi con un tocco. Una scena può raggruppare queste azioni:

- **Cambio profilo**: cambia profilo e/o lo scala in percentuale (ad es. 70 %).
- **Target temporaneo**: imposta un target temporaneo (ad es. *Attività*, *Pasto a breve*, oppure un valore personalizzato).
- **SMB attivati/disattivati** — attiva o disattiva i super-micro-boli mentre la scena è attiva. La scena non cambia la tua impostazione **Abilita SMB**: mentre è in esecuzione decide la scena, e l'impostazione vale di nuovo quando la scena termina.
- **Modalità del loop**: cambia la modalità di esecuzione (ad es. con una modalità più prudente).
- **Nota del Careportal**: registra un evento (ad es. *Esercizio fisico*, *Malattia*) che compare nel grafico e in Nightscout.

Una scena ha anche una **durata**, che può essere un tempo fisso (minuti/ore/giorni) oppure *Indefinito (fine manuale)*, e un'**azione finale** che viene eseguita quando termina: una **notifica**, oppure il **passaggio a catena** a un'altra scena (per esempio *Giorno di malattia → Esercizio fisico*).

---

## Gestire le scene

Apri **Gestisci → Scene** per vedere, creare, modificare, abilitare/disabilitare e riordinare le tue scene.

![La schermata di gestione delle scene](../images/v4/Scenes/scenes_list.png)

Ogni scheda scena mostra:

- una **casella** per abilitare o disabilitare la scena,
- un'**icona** e un **nome**,
- un riepilogo, *“N azioni, durata”*, e la **→ scena a catena** se passa a un'altra scena,
- e tre pulsanti: **▶ attiva**, **✏️ modifica**, **🗑️ elimina**.

Tocca il pulsante **+** per creare una nuova scena.

---

## Creare o modificare una scena

### Inizia da un modello

Per **creare** una scena, tocca il pulsante **+** nella schermata Scene. Il primo passo è **Inizia da un modello**: scegli una scena pronta per una situazione comune (*Esercizio fisico*, *Giorno di malattia*, *Giorno di Malattia — Vomito*, *Sonno*, *Notte Post-Esercizio*, *Pre-pasto*, *Alcool*, *Guida*, *Fare il bagno*, *Fase luteale*, *Meteo Caldo*, *Procedura Medica*) oppure parti da una scena *Vuoto*. Ogni modello **compila già le azioni consigliate** e puoi cambiare tutto nei passi successivi. Per esempio, il modello *Sonno* dura 8 ore e imposta un target temporaneo: seleziona il tuo preset di target temporaneo *Personalizzato* se ne hai uno, altrimenti scegli un preset nel passo *Target temporaneo*.

![“Inizia da un modello”: scegli un punto di partenza](../images/v4/Scenes/templates_picker.png)

Dopo aver scelto un modello, ne viene spiegato lo scopo (*quando* e *perché* usarlo) prima di continuare:

![La spiegazione di un modello](../images/v4/Scenes/template_explanation.png)

### Passo dopo passo con le azioni

Il resto dell'editor è una breve procedura guidata **passo dopo passo**. Ogni passo riguarda un tipo di azione e ha un interruttore *“Includi … nella scena”*: attivalo solo per le azioni che vuoi far eseguire a questa scena e lascia spente le altre.

![L'editor della scena: il passo Cambio profilo](../images/v4/Scenes/scene_editor.png)

Scorri i passi con **Avanti**/**Indietro**: *Cambio profilo*, *Target temporaneo*, *SMB*, *Modalità del loop*, *Nota del Careportal*, poi la **durata**, l'**azione finale** (notifica o passaggio a un'altra scena) e infine il **nome e l'icona** della scena. Salva quando hai finito. (Per **modificare** una scena esistente, tocca il suo pulsante **✏️**: vai direttamente a questi passi.)

Ogni passo inizia con una breve spiegazione di cosa fa l'azione. I passi si presentano così, qui con il modello *Esercizio fisico*:

**Target temporaneo** — inserisci il valore del target. I pulsanti **Carica target da** sotto copiano il target di uno dei tuoi preset dei Target Temporanei. La scena mantiene il proprio valore: se cambi il preset più tardi, la scena non cambia.

![Il passo Target temporaneo](../images/v4/Scenes/scene_editor_step3.png)

**SMB**: abilita o disabilita gli SMB mentre la scena è attiva:

![Il passo SMB](../images/v4/Scenes/scene_editor_step4.png)

**Modalità esecuzione**: se vuoi, cambia la modalità del loop:

![Il passo Modalità esecuzione](../images/v4/Scenes/scene_editor_step5.png)

**Careportal**: il tipo di evento e la nota da registrare:

![Il passo Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Durata**: per quanto tempo la scena resta attiva; 0 significa finché non la termini tu:

![Il passo Durata](../images/v4/Scenes/scene_editor_step7.png)

**Scena successiva**: se vuoi, la scena che parte quando questa termina:

![Il passo Scena successiva](../images/v4/Scenes/scene_editor_followup.png)

**Scena**: il nome e l'icona. Premi **Termina** per salvare:

![Il passo nome e icona](../images/v4/Scenes/scene_editor_step9.png)

---

## Attivare una scena

Attiva una scena dall'elenco **Scene** (il pulsante **▶**) oppure dalla voce **Scene** della navigazione in basso. Nel pannello **Scene** della navigazione in basso, ogni scena mostra lo stesso riepilogo dell'elenco Scene, e la **matita** in alto nel pannello apre **Gestisci → Scene** per creare o modificare le tue scene.

![Il pannello Scene della navigazione in basso](../images/v4/Scenes/scenes_sheet.png)

Se la [protezione del bolo](#Preferences-protection) è attiva, **AAPS** la richiede prima che una scena parta o termini. Per cambiare una scena serve invece la [protezione delle impostazioni](#Preferences-settings-protection).

Prima che venga applicato qualcosa, ricevi una **conferma** che elenca esattamente cosa farà la scena, così puoi controllarla:

![Conferma di attivazione della scena, con l'elenco delle azioni](../images/v4/Scenes/scene_confirmation.png)

Se la scena passa a un'altra scena, la conferma finisce con **→** e il nome della scena successiva, come nell'elenco Scene.

Se avvii la scena dalla voce **Scene** della navigazione in basso, la conferma è una finestra più semplice con lo stesso elenco di azioni. Premi **OK** per attivare:

![Conferma della scena avviata dalla navigazione in basso](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Dopo la conferma, le azioni vengono applicate e la **scena attiva** compare in alto nella panoramica con un pulsante **Termina scena**. Se la scena passa a un'altra scena, il banner indica anche il nome della scena successiva:

![Il banner della scena attiva nella panoramica, con il pulsante Termina scena](../images/v4/Scenes/scene_active_banner.png)

Le azioni della scena restano attive finché:

- la sua **durata** finisce (viene eseguita l'**azione finale**: una notifica, oppure il passaggio alla scena successiva), oppure
- tocchi **Termina scena** per terminarla a mano. Se la scena passa a un'altra scena, hai due scelte: **Salta a** la scena successiva (la scena attiva termina e quella successiva parte subito), oppure **Termina scena** (la scena attiva termina e quella successiva non parte).

Una scena senza scena successiva ti chiede solo una conferma:

![Finestra Termina scena](../images/v4/Scenes/scene_end_dialog.png)

Terminare una scena **annulla** le modifiche che aveva fatto (per esempio il cambio profilo e il target temporaneo che aveva avviato). La finestra **Termina scena** elenca cosa verrà annullato, per esempio *Annulla target temporaneo*, *Ripristina la modifica del profilo*, *Riattiva SMB* o *Annulla la modifica della modalità esecuzione*. Le voci del Careportal create dalla scena restano: in questo caso la finestra dice *Le voci del careportale non verranno ripristinate*. La conferma chiede *Terminare la scena "..." e ripristinare le modifiche?* ed elenca cosa verrà annullato, una riga per ogni modifica: per esempio *Annulla target temporaneo*, *Ripristina la modifica del profilo*, *Riattiva SMB* o *Annulla la modifica della modalità esecuzione*. Le note del Careportal restano: in questo caso l'elenco termina con *Le voci del careportale non verranno ripristinate*. Ottieni la stessa conferma sia che termini la scena dal banner nella schermata principale, sia dalla schermata Scene.

Mentre una scena è attiva, il pannello **Scene** della navigazione in basso resta disponibile per avviare un'altra scena:

![Il pannello Scene mentre una scena è attiva](../images/v4/Scenes/scenes_sheet_active.png)

Quando la durata finisce da sola, le modifiche vengono annullate subito e il banner cambia in **Scena conclusa** con un pulsante **Ignora**. Ignorare cancella solo il banner dallo schermo: la scena è già finita, quindi le regole di automazione e una scena successiva proseguono senza aspettare.

(scenes-change-running)=
### Modificare la scena in esecuzione

Non devi terminare una scena per regolarla. Mentre una scena è in esecuzione, una scheda in alto nel pannello **Scene** mostra cosa fa ora: la **percentuale del profilo**, il **target**, gli **SMB** e l'ora di **fine**. Per aprire il pannello, tocca **Scene** nella navigazione in basso o tocca il banner della scena nella schermata principale.

- Cambia un valore con **−** e **+**. La percentuale del profilo cambia a passi di 5. Un valore modificato è mostrato nel colore di accento.
- Tocca **Applica**. Come quando avvii una scena, ricevi una conferma che elenca la modifica prima che venga applicato qualcosa.
- **Fine** termina la scena.

Un valore che la scena non imposta mostra ciò che vale ora. Se lo cambi, diventa parte della scena e termina con lei. Una scena senza una fine mostra *Fino alla fine*: la sua fine non può essere spostata. Cambiare la fine non invia nulla di nuovo al micro; una scena successiva si sposta con la nuova fine.

(scenes-ongoing)=
### La scena In corso

Quando nessuna scena è in esecuzione, la scheda in alto nel pannello **Scene** si chiama **In corso** (*Cambia la percentuale del profilo, il target o SMB per un po'*). Toccala per aprirla, imposta i valori che vuoi e l'ora di fine, poi tocca **Avvia**. Questo avvia una scena fatta solo di questi valori:

- Non viene salvata nel tuo elenco di scene.
- Ha sempre una fine. La scheda propone un'ora a partire da adesso; spostala come ti serve.
- Una volta avviata, si comporta come qualsiasi altra scena: puoi modificarla o terminarla dalla stessa scheda.

Grazie alla scena In corso, il pulsante **Scene** della navigazione in basso c'è anche quando non hai creato nessuna scena.

(scenes-locks)=
### Cosa non puoi cambiare mentre una scena è in esecuzione

Una scena in esecuzione gestisce il Target Temporaneo e il profilo, così la sua fine può annullare ciò che ha impostato. Mentre una scena è in esecuzione:

- Un **cambio profilo** o un **Target Temporaneo** fatto a parte viene rifiutato, con il messaggio *Scena "…" è in esecuzione. Modificala nella scena o termina prima la scena.* È lo stesso dal telefono, da **AAPSClient**, dai comandi SMS e dall'orologio. Cambia invece il valore nella scena (vedi sopra), oppure termina la scena.
- Nella schermata principale, un tocco sul profilo o sul target apre il pannello **Scene** invece della schermata Profilo o Target Temporaneo.
- Un Target Temporaneo **Ipoglicemia** è sempre consentito, e anche terminarlo. Mentre un Target Temporaneo Ipoglicemia è in corso, il target nella schermata principale apre la schermata Target Temporaneo come al solito.
- Un bolo con un Target Temporaneo *Pasto a breve* viene comunque erogato. Solo il Target Temporaneo viene tralasciato, e la conferma dice *Target Temporaneo non impostato: scena "…" è in esecuzione*.
- [Autotune](../AdvancedOptions/Autotune.md) mantiene il suo profilo calcolato, ma aspetta con il cambio profilo finché la scena non è terminata.
- La **modalità di esecuzione** e l'impostazione **Abilita SMB** non sono bloccate. Sotto **Abilita SMB**, una nota ti dice quando è una scena a decidere gli SMB, per esempio *La scena Sport disabilita l'SMB. Questa impostazione si applica nuovamente alla fine della scena.* Quando una scena disattiva gli SMB, il risultato del loop dice *SMB disattivato dalla scena …*. Una scena può anche attivare gli SMB, ma i tuoi obiettivi, il tuo micro, la modalità di esecuzione e l'IOB massimo possono comunque vietare gli SMB.

---

## Avviare le scene dall'Automazione

Una scena non deve per forza essere avviata a mano: può avviarla l'**Automazione** per te. Quando aggiungi un'azione a una regola di automazione (**Gestisci → Automazione**), la selezione delle azioni ha una categoria **Scene**:

- **Esegui scena**: attiva una scena quando scattano i trigger della regola (per esempio a un'ora stabilita, quando arrivi in un posto o quando la glicemia supera una soglia).
- **Ferma scena** — termina una scena prima che la sua durata finisca, per esempio quando lasci un luogo. Termina la scena selezionata solo se è quella in esecuzione in quel momento, e non avvia la scena successiva.
- **Abilita scena** / **Disabilita scena**: rendono una scena disponibile (o non disponibile) senza attivarla.

![Le azioni “Scene” nella selezione delle azioni dell'Automazione](../images/v4/Scenes/automation_scene_action.png)

L'automazione può anche **reagire a** una scena: nell'elenco dei trigger c'è un trigger **Scena**, quindi una regola può essere eseguita solo mentre è attiva una certa scena. Insieme all'**azione finale** di una scena (annullare, notificare o passare a un'altra scena), questo permette alle scene di partire, susseguirsi e finire in automatico.

Mentre una scena è in esecuzione, le azioni di Automazione che avviano o fermano un Target Temporaneo, cambiano il profilo o cambiano la percentuale del profilo non vengono eseguite, perché è la scena a gestire questi valori. Per far passare una sola regola da una scena alla successiva, o impostare un Target Temporaneo dopo una scena, metti **Ferma scena** per prima nell'elenco delle azioni della regola — vedi [l'ordine delle azioni](#Automations-order-of-actions).

---

## Scene con Master/Client e con un orologio

La **scena attiva in questo momento è sincronizzata** su tutti i tuoi dispositivi accoppiati: la attivi su un telefono e gli altri la mostrano.

Anche un **client** accoppiato (**AAPSClient**) può attivare, modificare o terminare una scena e avviare la scena In corso: la richiesta viene inviata al **master**, che prepara la conferma e la applica sul proprio stato. Serve il [ruolo](#client-master-control-roles) *Caregiver* o superiore, e la stessa versione di **AAPS** su entrambi i telefoni. Vedi [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md) per capire come funziona.

(scenes-from-watch)=
### Da un orologio Wear OS

Le scene sono disponibili su un **orologio Wear OS** come **riquadro Scena**. Scorri fino al riquadro **Scena** nel carosello dei riquadri dell'orologio (se non c'è ancora, aggiungilo prima dall'elenco dei riquadri del carosello) e tocca la scena che vuoi avviare:

![Il riquadro Scena su un orologio Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Il riquadro ha quattro slot. Di default ogni slot si riempie **in automatico** con la scena successiva tra quelle abilitate, nell'ordine che hanno sul telefono. Per scegliere tu, **tieni premuto il riquadro** e apri le sue impostazioni: per ognuno dei quattro slot puoi lasciare **Automatico**, fissare una **scena specifica**, oppure selezionare **Nessuno** per lasciare lo slot vuoto. Uno slot fissato su una scena che nel frattempo è stata eliminata o disabilitata mostra **Non disponibile**: scegli un'altra scena per quello slot.

L'orologio mostra poi una conferma: tocca **✓** per attivare, oppure scorri indietro per annullare:

![Conferma di una scena sull'orologio](../images/v4/Scenes/scene_watch_confirm.png)

Come su un client, il **master prepara la conferma ed esegue la scena**; l'orologio si limita a inoltrare la richiesta (tramite il telefono client, se l'orologio è accoppiato a un client).

Mentre una scena è in esecuzione, o finché sul telefono è ancora visibile il banner **Scena conclusa**, il riquadro mostra un pulsante **Fine** con sotto il nome della scena. Toccalo per terminare la scena attiva, o per cancellare il banner rimasto, direttamente dal polso.

Se la scena in esecuzione passa a un'altra scena, il riquadro mostra anche un pulsante **Salta** con sotto il nome della scena successiva. Sono le stesse due scelte del telefono:

- **Fine**: la scena attiva termina. La conferma ti dice che la scena successiva non partirà.
- **Salta**: la scena attiva termina e la scena successiva parte subito. La conferma indica i nomi di entrambe le scene.

Anche la [schermata Stato loop](#WearOsSmartwatch-loop-status) dell'orologio mostra la scena attiva, il tempo che le resta e la scena successiva.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
