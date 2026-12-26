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
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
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

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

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

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Il pannello Scene mentre una scena è attiva](../images/v4/Scenes/scenes_sheet_active.png)

Quando la durata finisce da sola, le modifiche vengono annullate subito e il banner cambia in **Scena conclusa** con un pulsante **Ignora**. Ignorare cancella solo il banner dallo schermo: la scena è già finita, quindi le regole di automazione e una scena successiva proseguono senza aspettare.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Avviare le scene dall'Automazione

Una scena non deve per forza essere avviata a mano: può avviarla l'**Automazione** per te. Quando aggiungi un'azione a una regola di automazione (**Gestisci → Automazione**), la selezione delle azioni ha una categoria **Scene**:

- **Esegui scena**: attiva una scena quando scattano i trigger della regola (per esempio a un'ora stabilita, quando arrivi in un posto o quando la glicemia supera una soglia).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Abilita scena** / **Disabilita scena**: rendono una scena disponibile (o non disponibile) senza attivarla.

![Le azioni “Scene” nella selezione delle azioni dell'Automazione](../images/v4/Scenes/automation_scene_action.png)

L'automazione può anche **reagire a** una scena: nell'elenco dei trigger c'è un trigger **Scena**, quindi una regola può essere eseguita solo mentre è attiva una certa scena. Insieme all'**azione finale** di una scena (annullare, notificare o passare a un'altra scena), questo permette alle scene di partire, susseguirsi e finire in automatico.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scene con Master/Client e con un orologio

La **scena attiva in questo momento è sincronizzata** su tutti i tuoi dispositivi accoppiati: la attivi su un telefono e gli altri la mostrano.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Vedi [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md) per capire come funziona.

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
