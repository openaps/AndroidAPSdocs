# Cambio profilo e Percentuale del profilo

Questa sezione spiega cosa sono un **Cambio profilo** e una **Percentuale del profilo**. Come creare un **Profilo** è spiegato in [Il tuo profilo AAPS](#your-aaps-profile-create-and-edit-profiles).

Quando inizi con **AAPS**, devi creare un **Profilo**, capire come eseguire un **Cambio profilo** e conoscere l'effetto di una **Percentuale del profilo** in **AAPS**. Le funzioni di un **Cambio profilo** o di una **Percentuale del profilo** possono essere particolarmente utili per:

- il ciclo mestruale: in **Automazioni** puoi impostare una variazione in percentuale all'interno di un **Profilo**, per permettere ad **AAPS** di tenere conto delle diverse fasi del ciclo ormonale e della resistenza all'insulina prevista.

- l'esercizio fisico: in **Automazioni** puoi impostare una variazione in percentuale all'interno di un **Profilo** per l'esercizio fisico, così da ridurre l'insulina basale.

- chi lavora a turni o con orari variabili: puoi impostare uno sfasamento temporale nel **Profilo**, cambiando il numero di ore del **Profilo** in base a quanto più tardi o più presto la persona andrà a dormire o si sveglierà.

Perché usare una **Percentuale profilo** invece di una variazione temporanea della basale? Per essere più efficace, una **Percentuale profilo** applica una riduzione o un aumento proporzionale a: basale, ISF e I:C. Così **AAPS** calcola in modo equilibrato l'insulina da erogare all'utente. Ridurre solo la basale nel **Profilo** in **AAPS** serve a poco se l'algoritmo continua a usare gli stessi rapporti per ISF e I:C.

(ProfileSwitch-change-percentage)=

## Cambiare la Percentuale del profilo dalla schermata principale

Ti serve almeno un **Profilo** salvato. Una **Percentuale del profilo** si applica sempre con un **Cambio profilo**: attivi di nuovo un **Profilo**, questa volta con una percentuale.

```{admonition} Vieni da AAPS 3? :class: note Un tocco lungo sul nome del profilo non apre più la finestra del cambio profilo. **Tocca** il nome del profilo, poi tocca il pulsante rotondo **▶** in basso a destra: si aprono le stesse impostazioni (percentuale, durata, target temporaneo Attività).

    <br />1. Nella schermata principale, **tocca il nome del profilo** (accanto alla stella). Si apre la [schermata Profilo](#ProfileSwitch-manage-v4) sulla scheda del **Profilo** in uso, contrassegnata da **ATTIVO**.
    
       ![Tocca il nome del profilo nella schermata principale per aprire la schermata Profilo](../images/v4/Profiles/ProfileSwitch2.png)
    
    2. Per tenere lo stesso **Profilo**, lascia selezionata la scheda **ATTIVO**. Per cambiare anche **Profilo**, scorri fino a un'altra scheda.
    3. Tocca il pulsante rotondo **▶** (**Attiva**) in basso a destra. Si apre la schermata **Attiva**.
    4. Imposta la **Percentuale** con **−** / **+** (a passi del 5 %), oppure scrivila (da 30 a 250 %). Il campo parte sempre da **100 %**: non mostra la percentuale attualmente in uso. Per esempio, scrivi **80** per il 20 % di insulina in meno, o **120** per il 20 % in più.
    5. Imposta la **Durata** in minuti:
       * **0** mantiene la nuova percentuale fino al prossimo **Cambio profilo**;
       * qualsiasi altro valore termina il cambio dopo quel tempo, e **AAPS** torna al **Profilo** che era in uso prima.
    
       ![La schermata Attiva impostata all'80 % per 60 minuti](../images/v4/Profiles/profile_activate_percentage.png)
    
    6. Tocca **▶ Attiva** in fondo alla schermata. Controlla il riepilogo nella finestra **Cambio profilo** e tocca **OK**.
    
       ![La finestra di conferma: profilo, percentuale e durata](../images/v4/Profiles/profile_activate_confirm.png)
    
    Tornando alla schermata principale, il nome del profilo mostra la percentuale e il tempo rimasto, per esempio *Normal (80%) (59')*, e diventa giallo mentre è in corso un cambio con una durata. Una stella segna il cambio sul grafico della glicemia. Vedi [la schermata principale](#aaps-screens-profile--target).
    
    ![La schermata principale mentre è in corso un cambio profilo all'80 %](../images/v4/Profiles/profile_switch_running.png)
    
    Per **tornare al 100 %** prima della fine, ripeti i passi e lascia **Percentuale** a 100 e **Durata** a 0.
    
    ```{admonition} Percentuali con un solo tocco
    :class: tip
    Se usi spesso la stessa percentuale (sport, malattia), aggiungi una [scorciatoia del profilo](#profile-shortcuts) alla barra Avvio Rapido, oppure crea una [scena](Scenes.md). Entrambe applicano con un solo tocco un profilo con percentuale e durata già impostate.
    

(ProfileSwitch-manage-v4)=

## Gestire e attivare i profili (Gestisci → Profilo)

In **AAPS** v4 i profili si gestiscono e si attivano dalla schermata **Gestisci** (navigazione in basso) → **Profilo** (*“Gestisci e attiva i profili”*).

La schermata Profilo mostra i tuoi profili come un **carosello di schede da scorrere**. La scheda del profilo in uso è contrassegnata da **ATTIVO** e mostra la sua basale giornaliera totale (per esempio *∑ 30,15 U*). Sotto la scheda selezionata vedi i dettagli di quel profilo: il tipo di **insulina** e gli schemi di **IC**, **ISF**, **basale** e **target** con i grafici.

Quando è in corso un cambio profilo temporaneo, la scheda **ATTIVO** mostra la sua percentuale e lo sfasamento temporale con il tempo rimasto, per esempio *110% +2 h · 2 h 40 min*, sopra una barra di avanzamento. Entrambi vengono aggiornati ogni 30 secondi. I dettagli sottostanti hanno quindi due colonne: i valori del profilo in blu e i valori in uso con la percentuale in rosso.

![La schermata Profilo: carosello dei profili, dettagli e barra delle azioni](../images/v4/Profiles/profile_manage.png)

I pulsanti in basso agiscono sul profilo **selezionato**: **➕ Aggiungi**, **✏️ Modifica**, **⧉ Clona** e **Cancella**, e il pulsante rotondo **▶ Attiva** a destra. Per sapere come compilare i quattro schemi nell'editor (IC / ISF / BAS / TARG), vedi [Il tuo profilo AAPS](#your-aaps-profile-create-and-edit-profiles).

**⧉ Clona** usa l'icona dei due quadrati, spesso usata per *copia*, ma qui non c'è niente da incollare: il duplicato si crea in un solo passo. Conferma *Clonare profilo "Normal"?* e un nuovo profilo chiamato *Copia Normal* (o *Copia 2 Normal* se quel nome è già usato) viene aggiunto alla fine del carosello e selezionato, pronto per **✏️ Modifica** (dove puoi anche rinominarlo). Non è la stessa cosa che clonare un **Cambio profilo** passato dalla cronologia dei Trattamenti: quello crea un nuovo profilo *con la percentuale e lo sfasamento temporale applicati*. Vedi [Conservare un cambio profilo per usarlo più avanti](#ProfileSwitch-keep-for-later).

(ProfileSwitch-read-only-mode)= **Solo il pulsante ▶ Attiva?** Le tue impostazioni sono protette, quindi la schermata si apre in sola lettura. Tocca la **✏️ matita** nella barra in alto e inserisci la password delle impostazioni. Vedi [La protezione delle impostazioni ora blocca anche le schermate di gestione](#v4changes-read-only-management).

### Riordinare i profili

Se hai più di un profilo, puoi scegliere il loro ordine nel carosello: tocca l'icona **Riordina** (⇅, due frecce una su e una giù) nella barra in alto. L'indicatore di pagina è sostituito dai **pulsanti di spostamento ◀ / ▶** con l'indicazione *posizione / totale*: sposta la scheda al centro prima o dopo, poi conferma con **✓** (oppure annulla con **✕**). Il nuovo ordine viene salvato una sola volta, quando confermi.

![Modalità Riordina: pulsanti di spostamento e indicazione della posizione](../images/v4/Profiles/profile_reorder.png)

### Attivare un profilo

Seleziona un profilo e tocca **▶ Attiva**. La schermata **Attiva** ti permette di adattare come viene applicato il **Cambio profilo**:

![La schermata Attiva: percentuale, durata, sfasamento temporale, ora](../images/v4/Profiles/profile_activate.png)

- **Percentuale** (30–250 %, parte sempre da 100 %): modifica in scala tutto il profilo. Il 100 % lo usa così com'è; per esempio il 70 % riduce del 30 % la basale e la dose di insulina calcolata (sia i boli del pasto sia le correzioni). Non cambia i tuoi target glicemici né l'assorbimento dei carboidrati. Per l'effetto completo vedi [Percentuale del profilo](#ProfileSwitch-profile-percentage).
- **Durata** (0–10080 minuti, cioè fino a 7 giorni): per quanto tempo dura il cambio. **0 = indefinito** (finché non fai un altro cambio); un valore diverso da zero torna al profilo precedente alla fine.
- **Target temporaneo / Attività**: compare solo se imposti una **Durata** e una **Percentuale** sotto il 100 %. Attivalo per avviare anche un [Target Temporaneo Attività](#TempTargets-activity-temp-target) della stessa durata, come faresti prima di fare esercizio fisico.
- **Sfasamento temporale**: mostra *0h*; tocca **Cambia** per spostare lo schema avanti o indietro fino a 23 ore (utile per il lavoro a turni o i viaggi). Vedi [Sfasamento temporale](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile).
- **Riusa**: compare quando il cambio in corso ha una percentuale diversa dal 100 % o uno sfasamento temporale, per esempio **Riusa 80% 0h**. Toccalo per inserire la stessa percentuale e lo stesso sfasamento temporale, per esempio per prolungare un cambio che sta per finire.
    
    ![Il pulsante Riusa mentre è in corso un cambio all'80 %](../images/v4/Profiles/profile_activate_reuse.png)

- **Ora**: di base *Ora*. Puoi scegliere un altro momento, fino a 24 ore prima o dopo adesso. Un cambio impostato nel futuro parte a quell'ora; anche il Target Temporaneo Attività impostato con esso parte a quell'ora.
    
    ![Scegliere l'ora di un cambio profilo](../images/v4/Profiles/profile_activate_time_picker.png)

- **Note**: compare solo se [Mostra le note nelle finestre di dialogo](#Preferences-show-notes-field-in-treatments-dialogs) è attivo.

Se le basali con la percentuale scelta non sono compatibili con il tuo micro, in alto compare un avviso e **▶ Attiva** resta disattivato: scegli un'altra percentuale.

Tocca **▶ Attiva**, poi **OK** nella finestra di conferma. Il profilo in uso mostra poi il badge **ATTIVO** sulla sua scheda.

```{admonition} Il tuo micro può arrotondare le basali :class: note Ogni micro può erogare le basali solo a passi suoi (per esempio 0,05 U/h), quindi arrotonda le basali del tuo **Profilo**. **AAPS** usa poi la basale che il micro eroga davvero, così IOB e TDD restano corretti. Se il micro eroga al giorno un po' più o un po' meno insulina del tuo **Profilo**, l'avviso *"Profilo basale aggiornato nel micro"* ti dice di quanto, per esempio *"eroga 10,00 U al giorno invece di 10,12 U"*.

Se il micro segnala una basale molto lontana dal tuo **Profilo**, **AAPS** mantiene la basale del **Profilo** e ti chiede di controllare le basali nel micro.

    <br />```{admonition} Percentuale e sfasamento temporale: un solo profilo può bastare
    :class: note
    Invece di creare tanti profili simili, tieni un profilo di base e applicalo con una **percentuale** o uno **sfasamento temporale** diversi per le situazioni che si ripetono (malattia, esercizio fisico, viaggi). È proprio quello che automatizzano le [scene](Scenes.md).
    

Un cambio profilo non si fa solo da questa schermata. Lo stesso cambio può partire anche da un **orologio Wear OS**, da un **client** accoppiato (vedi [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md)), da una **[scena](Scenes.md)** o da una regola di **Automazione**.

Mentre una [scena](Scenes.md) è in esecuzione, è la scena a gestire il profilo: un cambio profilo viene rifiutato finché la scena non termina. Per cambiare la percentuale, cambiala nella scena — vedi [Modificare la scena in esecuzione](#scenes-change-running).

(ProfileSwitch-profile-percentage)=

## Percentuale del profilo

È importante che tu capisca le caratteristiche essenziali di una **Percentuale del profilo**. Quando applichi un aumento o una riduzione in percentuale a un **Cambio profilo**, la stessa percentuale viene applicata per alzare o abbassare i parametri impostati nel **Profilo**.

Per esempio: un **Cambio profilo** al 130% (significa che sei più resistente all'insulina del 30%) dice ad **AAPS** di:

- **aumentare** la basale del 30%; 
- **abbassare** l'**ISF**, dividendolo per 1,3;
- **abbassare** l'**I:C**, dividendolo per 1,3.

Ricorda: abbassare l'**ISF** o l'**I:C** significa un rapporto più forte e più insulina erogata. Chi è nuovo in **AAPS** può dimenticarlo facilmente.

Una volta selezionata, **AAPS** riadatta la basale predefinita e **AAPS** (in loop aperto o chiuso) continua a lavorare sopra il **Profilo** con la percentuale scelta.

L'effetto di una Percentuale del **Profilo** è riassunto nella tabella qui sotto:

| Cambio profilo  
Percentuale |   Effetto    |     I:C  
g/U     | Esempio  
15 g |          ISF  
mmol/l/U  
mg/dl/U          | U per abbassare  
di 2 mmol/l  
di 40 mg/dl |
|:----------------------------:|:------------:|:-----------------:|:--------------:|:------------------------------------------:|:-------------------------------------------:|
|             90%              |  Più debole  | 5/0,9  
=**5,55** |     2,7 U      | 2,2/0,9  
=**2,4**  
  
40/0,9  
=**44,4** |                    0,8 U                    |
|           **100%**           | **Standard** |       **5**       |    **3 U**     |                **2,2  
40**                |                  **0,9** U                  |
|             130%             |  Più forte   | 5/1,3  
=**3,85** |     3,9 U      | 2,2/1,3  
=**1,7**  
  
40/1,3  
=**30,8** |                    1,2 U                    |

(ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)=

## Sfasamento temporale del Profilo circadiano in percentuale

Uno 'sfasamento temporale' nel tuo **Profilo** sposta le impostazioni del **Profilo** lungo l'orologio della giornata ('circadiano') del numero di ore che inserisci. Può essere utile per:

- **lavoratori notturni o a turni**: chi lavora di notte cambia il numero di ore nel **Profilo** in base a quanto più tardi/prima andrà a dormire o si sveglierà; 
- **chi cambia fuso orario durante un viaggio**; oppure
- **chi è un bambino con diabete di tipo 1**: ha una routine fissa per la nanna e la sua resistenza all'insulina è già considerata nel **Profilo**. Se per qualche motivo è previsto che il bambino vada a letto più tardi, chi si prende cura di lui può applicare uno 'sfasamento temporale' al **Profilo** del bambino. Così **AAPS** reagisce alla resistenza all'insulina nel momento desiderato.

La domanda è sempre: le impostazioni di quale ora del **Profilo** devono sostituire quelle dell'ora attuale? Quest'ora deve essere spostata di x ore. Fai quindi attenzione alle direzioni descritte nell'esempio seguente:

- Ora attuale: 12:00
- **Positivo** sfasamento temporale 
    - 2:00 **+10 h** -> 12:00
    - A causa dello sfasamento temporale positivo, vengono usate le impostazioni delle 2:00 al posto di quelle normalmente usate alle 12:00.
- **Negativo** sfasamento temporale 
    - 22:00 **-10 h** -> 12:00
    - A causa dello sfasamento temporale negativo, vengono usate le impostazioni delle 22:00 al posto di quelle normalmente usate alle 12:00.

![Direzioni dello sfasamento temporale del cambio profilo](../images/v4/Profiles/ProfileSwitch_PlusMinus2.png)

Questo meccanismo, che salva delle "istantanee" del **Profilo**, permette un calcolo molto più preciso del passato e la possibilità di seguire le modifiche del **Profilo**.

(ProfileSwitch-keep-for-later)=

## Conservare un cambio profilo per usarlo più avanti

Dopo aver fatto un cambio profilo con percentuale e/o sfasamento temporale, puoi copiare questo profilo temporaneo in un nuovo profilo.

Per farlo, apri il menu (☰) → **Trattamenti** e vai alla scheda **Cambio profilo**, vedi [Clonare un Cambio profilo in un nuovo Profilo](#your-aaps-profile-clone-profile-switch).