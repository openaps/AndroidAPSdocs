# Target Temporanei

## Cosa sono i Target Temporanei e dove posso impostarli e configurarli?

Un **Target Temporaneo** (o **TT**, in breve) è una funzione di **AAPS** che permette di cambiare l'[intervallo target di **glicemia**](#profile-glucose-targets) per attività programmate. Questo avviene perché **AAPS** regola l'insulina usata dall'utente.

Un target di glicemia, soprattutto se è di breve durata (meno di 4 ore), non deve per forza essere il *valore reale* che ti aspetti o vuoi raggiungere: è un buon modo per dire ad **AAPS** di essere più o meno aggressivo, mantenendo comunque la glicemia nell'intervallo.

I target temporanei possono essere definiti entro questi limiti:

|         | Target temporaneo     |
| ------- | --------------------- |
| Minimo  | 4 mmol/L o 72 mg/dL   |
| Massimo | 10 mmol/L o 180 mg/dL |

**AAPS** offre tre preset di **Target Temporaneo** integrati, adatti all'attività fisica (**Attività**), ai pasti (**Pasto a breve**) e a una ipoglicemia prevista (**Ipoglicemia**). Si trovano nella schermata **Target Temporaneo** (**Gestisci** → **Target Temporaneo**), che puoi aprire anche toccando il **chip del target** nella schermata principale.

Dovresti avere aspettative realistiche sui risultati che si possono ottenere scegliendo un **Target Temporaneo** in **AAPS**. Raggiungere la **glicemia** desiderata dipende da molti fattori: l'affidabilità delle impostazioni di **AAPS**, il controllo generale della **glicemia**, l'**IOB**, la sensibilità all'insulina, la resistenza all'insulina, l'intensità dello sforzo durante l'attività fisica e così via.

Un **Target Temporaneo** può richiedere circa 30 minuti o più per raggiungere la **glicemia** desiderata. **AAPS** non può raggiungere un target di **glicemia** con effetto immediato: tienine conto quando scegli un **Target Temporaneo**.

Le sezioni sotto riassumono le caratteristiche del **target temporaneo Attività fisica**, del **target temporaneo Pasto a breve** e del **target temporaneo Ipoglicemia**. I valori mostrati sono quelli predefiniti all'installazione: puoi [modificare ogni preset](#TempTargets-change-preset-defaults) secondo le tue esigenze.

### TT - Attività fisica

![TT Attività fisica](../images/v4/TempTarget/TempTarget2.png)

**Target di glicemia (preset predefinito, modificabile)**

AAPS cercherà di raggiungere 140 mg/dL o 7,8 mmol/L per 1 h 30 min

**Altre cose da considerare quando scegli**:

A seconda del livello di **glicemia**, **AAPS** "ridurrà" l'insulina per raggiungere il target di **glicemia**. Se la **glicemia** non è nell'intervallo (cioè è sopra il target di **glicemia** scelto nel tuo **Profilo**), **AAPS** può lasciare attiva la basale.

In modalità loop chiuso, gli **SMB**:

- *possono essere* disattivati (ne parliamo più sotto); e/o
- la basale può essere attivata se **AAPS** ha un **IOB** negativo, oppure < 0.

Potresti anche valutare di:

- *selezionare* questo **TT** 1-2 ore prima dell'esercizio programmato, per avere meno IOB (il momento giusto per questo TT varia da persona a persona); e
- *selezionare* un Profilo temporaneo (ridotto) per la durata dell'attività programmata, per avere meno **IOB**;
- *assicurarti* che il **TT** sia *disattivato* poco prima dell'esercizio, perché l'**IOB** è già ridotto e alcuni utenti hanno una salita rapida della **glicemia** dopo l'esercizio.

### TT - Pasto a breve

![TT Pasto a breve](../images/v4/TempTarget/TempTarget1.png)

**Target di glicemia (preset predefinito, modificabile)**

AAPS cercherà di raggiungere 90 mg/dL o 5,0 mmol/L per 45 minuti

**Altre cose da considerare quando scegli**:

In modalità loop chiuso, gli **SMB**:

- resteranno attivi; e/o
- la basale può essere attivata anche in base alle impostazioni del tuo **Profilo**.

A seconda del livello di **glicemia**, **AAPS** "aumenterà" l'insulina entro i parametri impostati in **AAPS** per raggiungere il target di **glicemia** desiderato.

### TT - Ipoglicemia

![TT Ipoglicemia](../images/v4/TempTarget/TempTarget3.png)

**Target di glicemia (preset predefinito, modificabile)**

AAPS cercherà di raggiungere 160 mg/dL o 8,9 mmol/L per 1 ora

**Altre cose da considerare quando scegli**:

In modalità loop chiuso, gli **SMB**:

- *possono essere* disattivati (ne parliamo più sotto); e/o
- la basale può essere attivata se **AAPS** ha un **IOB** negativo, oppure < 0.

(TempTargets-manage-v4)=

## Impostare e gestire i target temporanei (Gestisci → Target Temporaneo)

In **AAPS** v4 gestisci i **preset** dei TT e avvii un target temporaneo dalla schermata **Gestisci** (navigazione in basso) → **Target Temporaneo** (*“Gestisci e imposta target temporanei”*).

![La schermata Target Temporaneo: carosello dei preset, editor e barra delle azioni](../images/v4/TempTarget/tt_management.png)

La schermata ha tre parti:

1. **Carosello dei preset** (in alto): scorri tra i tuoi preset di TT. Ogni scheda mostra **nome**, **target** e **durata** del preset; il TT in corso è evidenziato.
2. **Editor** (al centro): il **Target temporaneo** e la **Durata** che verranno davvero applicati, più una data e un'ora di **Attivazione**.
3. **Barra delle azioni** (in basso): **➕ aggiungi**, **cancella** e il pulsante **▶ attiva**.

Selezionando la scheda di un preset, il suo **target** e la sua **durata** vengono caricati nell'editor.

```{note}
**Preset integrati e personalizzati**

I preset integrati (**Pasto a breve**, **Attività** e **Ipoglicemia**) esistono sempre e **non si possono cancellare** (puoi però cambiarne i valori e salvarli). I preset che crei tu sono **personalizzati** e puoi modificarli o cancellarli liberamente.
```

### Attivare un target temporaneo

Scorri fino al preset che vuoi (i suoi valori vengono caricati nell'editor), se vuoi modifica **target** e **durata** nell'editor, poi tocca **▶ Attiva**. Una conferma mostra il target, la durata e il motivo esatti prima che parta qualcosa:

![Conferma di attivazione](../images/v4/TempTarget/TempTarget8.png)

Dopo la conferma, il target temporaneo parte subito (oppure all'ora di **Attivazione** scelta) e dura per la **durata** impostata.

```{important}
**Modificare i numeri vale una sola volta: non cambia il preset**

Il **target** e la **durata** nell'editor sono i valori che **Attiva** userà *subito*. Se li cambi, la modifica è **temporanea**: vale solo per questa attivazione e **non modifica il preset salvato**. Così puoi "ritoccare e attivare" un TT una tantum (per esempio attivare *Attività* con un target leggermente diverso oggi) senza cambiare per sempre il preset.
```

### Salvare le modifiche a un preset

Se *vuoi* tenere un valore modificato, **Salva**: quando l'editor è diverso dal preset selezionato, nella barra degli strumenti in alto compare un'icona **Salva**. Toccandola, il **target** e la **durata** attuali (e il nome, per i preset personalizzati) vengono salvati nel preset selezionato. Per i preset integrati compare nella barra delle azioni anche un pulsante **Ripristina i valori predefiniti** (↺): riporta i valori predefiniti del preset.

![Schermata Target Temporaneo con l'icona Salva e il pulsante Ripristina i valori predefiniti](../images/v4/TempTarget/tt_preset_save_revert.png)

Quindi la regola pratica è:

- **Attiva** → usa i numeri **una volta** (il preset resta invariato).
- **Salva** → i numeri diventano i **nuovi valori predefiniti** del preset.

Per riportare un preset integrato com'era all'inizio, selezionalo e tocca il pulsante **↺ Ripristina**: compare nella barra delle azioni solo per un preset **integrato** i cui valori attuali sono diversi da quelli di fabbrica, e ripristina il suo **target** e la sua **durata** originali.

### Aggiungere e rimuovere preset

- **➕ Aggiungi**: crea un **nuovo preset personalizzato** con i valori attuali dell'editor. La nuova scheda compare nel carosello.
- **Cancella**: rimuove il preset **personalizzato** selezionato. I preset integrati (*Pasto a breve*, *Attività*, *Ipoglicemia*) non si possono cancellare.

Quando hai almeno due preset **personalizzati**, puoi anche cambiarne l'ordine nel carosello: tocca l'icona **Riordina** (⇅) nella barra in alto, sposta la scheda al centro con i **pulsanti ◀ / ▶**, poi conferma con **✓**. I preset integrati restano al loro posto: si possono spostare solo quelli personalizzati. (I controlli sono gli stessi del [riordino dei profili](ProfileSwitch-ProfilePercentage.md).)

I tuoi preset fanno parte della configurazione sincronizzata, quindi sono condivisi tra il master e i client accoppiati.

### Altri modi per impostare un target temporaneo

Un target temporaneo si può impostare anche senza aprire questa schermata:

- con gli **interruttori TT nella finestra CHO**: vedi [sotto](#TempTargets-carbs-dialog),
- con un **pulsante preset nella [barra QuickLaunch](QuickLaunch.md)**: la categoria *Preimpostazioni target temporaneo* in *Configura Avvio Rapido* offre un pulsante a un tocco per ognuno dei tuoi preset,
- da un **orologio Wear OS**: il [selettore del Target Temporaneo](#WearOsSmartwatch-temp-target-picker) elenca tutti i tuoi preset, e il [tile Target Temporaneo](#WearOsSmartwatch-wear-os-tiles) ha pulsanti per quelli che usi di più,
- da un **client** accoppiato: vedi [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md),
- come parte di una **[scena](Scenes.md)** (l'azione *Target temporaneo*), oppure
- da una regola di **Automazione** (*Avvia target temporaneo* / *Ferma target temporaneo*).

Mentre una [scena](Scenes.md) è in esecuzione, è la scena a gestire il Target Temporaneo: un nuovo Target Temporaneo viene rifiutato in tutti questi modi, tranne un Target Temporaneo **Ipoglicemia**. Cambia invece il target nella scena — vedi [Cosa non puoi cambiare mentre una scena è in esecuzione](#scenes-locks).

* * *

(TempTargets-where-can-i-select-a-temp-target)=

## Dove posso selezionare un Target Temporaneo?

Il modo più rapido è toccare il **chip del target** nella schermata principale (mostra il tuo intervallo target attuale):

![Chip del target nella schermata principale](../images/v4/TempTarget/TempTarget6.png)

Si apre la schermata **Target Temporaneo** descritta sopra: scorri fino a un preset e tocca **▶ Attiva**. La stessa schermata si raggiunge anche con **Gestisci** → **Target Temporaneo**.

(TempTargets-carbs-dialog)=

Quando inserisci i carboidrati non serve aprire la schermata **Target Temporaneo**: la **finestra CHO** (**Trattamenti** → **CHO**) ha in alto gli interruttori **Avvia TT Ipoglicemia**, **Avvia TT Pasto a breve** e **Avvia TT Attività fisica**. Attivane uno e il preset corrispondente viene attivato insieme all'inserimento dei carboidrati:

![Interruttori TT nella finestra CHO](../images/v4/TempTarget/TempTarget5.png)

```{note}
**Target Temporaneo Ipoglicemia automatico**

Se apri la **finestra CHO** mentre la glicemia è sotto 72 mg/dl (4 mmol/l), **AAPS** preseleziona per te l'interruttore **Avvia TT Ipoglicemia** (a meno che sia già in corso un target temporaneo più alto con una durata residua più lunga).
```

(TempTargets-change-preset-defaults)=

## Dove posso cambiare il Target Temporaneo predefinito e sostituirlo con le mie preferenze?

**Target** e **durata** di ogni preset si modificano direttamente nella schermata **Target Temporaneo**: non c'è più una voce separata nelle preferenze:

1. Apri la schermata **Target Temporaneo** (tocca il chip del target, oppure **Gestisci** → **Target Temporaneo**).
2. Scorri fino al preset che vuoi cambiare.
3. Modifica **Target temporaneo** e/o **Durata** nell'editor.
4. Tocca l'icona **Salva** che compare nella barra degli strumenti in alto.

![Modifica di un preset: icona Salva nella barra degli strumenti, Ripristina nella barra delle azioni](../images/v4/TempTarget/TempTarget7.png)

Finché l'editor è diverso dai valori di fabbrica di un preset integrato, nella barra delle azioni compare anche un pulsante **↺ Ripristina**: toccalo per riportare il target e la durata originali del preset.

## Come annullo un Target Temporaneo?

Mentre un target temporaneo è in corso, il chip del target nella schermata principale mostra il target e il tempo che resta. Toccalo: nella schermata **Target Temporaneo** il preset in corso è evidenziato come **ATTIVO** e, alla fine della barra in basso, appare un pulsante rosso **✗ Annulla**, subito a sinistra del pulsante **▶ Attiva**. Toccalo e conferma:

![Annullare un target temporaneo in corso](../images/v4/TempTarget/TempTarget9.png)

Un target temporaneo in corso si può fermare anche da un **orologio Wear OS**, da un **client** accoppiato o con una regola di **Automazione** (*Ferma target temporaneo*).

(TempTargets-hypo-temp-target)=

## Target Temporaneo Ipoglicemia

**Target Temporaneo Ipoglicemia** permette ad **AAPS** di evitare che tu vada in ipoglicemia riducendo l'insulina. Se prevedi che la tua **glicemia** scenderà troppo: di solito **AAPS** dovrebbe gestirlo, ma molto dipende dalla stabilità delle impostazioni di **AAPS**. Un **Target Temporaneo Ipoglicemia** ti permette di anticipare l'ipoglicemia prevista e dire ad **AAPS** di ridurre l'insulina.

A volte, dopo aver mangiato i carboidrati per trattare l'ipoglicemia, la **glicemia** può salire in fretta, e **AAPS** correggerà la salita rapida della **glicemia** abilitando gli **SMB**.

Alcuni utenti vogliono evitare che vengano erogati **SMB** durante un **Target Temporaneo Ipoglicemia**. Si ottiene disattivando *Abilita SMB con target temporanei "alti"* in **Impostazioni** → **OpenAPS SMB** (vedi più sotto):

- Avanzato, obiettivo 9: l'utente può abilitare *“Target temporaneo "alto" aumenta la sensibilità”* per **target temporanei** di 100 mg/dL (5,6 mmol/L) o più in OpenAPS SMB, e **AAPS** sarà più sensibile.

- Avanzato, obiettivo 9: l'utente può disattivare *“Abilita SMB con target temporanei "alti"”*, così, anche se **AAPS** ha COB > 0, “Abilita SMB con target temporanei "bassi"” o “Abilita SMB sempre” abilitati e OpenAPS SMB attivo, **AAPS** non darà SMB mentre sono attivi target temporanei alti.

Nota: se apri la **finestra CHO** mentre la glicemia è sotto 72 mg/dl o 4 mmol/l, **AAPS** preseleziona in automatico l'interruttore **Avvia TT Ipoglicemia**.

(TempTargets-activity-temp-target)=

## Target Temporaneo Attività fisica

Prima e durante l'attività fisica, potresti avere bisogno di un target più alto per evitare l'ipoglicemia durante l'attività.

Per semplificare il **Target Temporaneo Attività fisica**, puoi configurare un **Target Temporaneo - Attività fisica** predefinito che alza i livelli di **glicemia** riducendo l'insulina, per rallentare la discesa della **glicemia** ed evitare l'ipoglicemia.

Se sei nuovo con **AAPS**, potresti dover fare delle prove e personalizzare le impostazioni predefinite di **Target Temporaneo - Attività fisica**, per farla funzionare al meglio per te. Ognuno è diverso quando si tratta di ottenere una glicemia stabile durante l'attività fisica. Vedi anche la [sezione sullo sport nelle Domande frequenti (FAQ)](#FAQ-sports).

Alcuni utenti preferiscono anche attivare un **Cambio profilo** (cioè un Profilo ridotto < 100% per diminuire l'insulina erogata da **AAPS**) prima e durante il **Target Temporaneo - Attività fisica**. Puoi avviarli entrambi in un passo: tocca il nome del profilo nella schermata principale, tocca il pulsante rotondo **▶**, imposta una **Percentuale** sotto il 100 % e una **Durata**, poi attiva **Target temporaneo / Attività**. Vedi [Cambiare la percentuale del profilo](#ProfileSwitch-change-percentage).

Avanzato, Obiettivo 9: puoi attivare *Target temporaneo "alto" aumenta la sensibilità* per i **Target Temporanei** di 100 mg/dl (5,6 mmol/l) o più in OpenAPS **SMB**. Un target di 99 mg/dL (5,5 mmol/L) è un target normale, né alto né basso. In questo caso **AAPS** è più sensibile.

Inoltre, se *Abilita SMB con target temporanei "alti"* è disattivato, **AAPS** non erogherà **SMB**, anche con COB > 0, *Abilita SMB con target temporanei "bassi"* o *Abilita SMB sempre* attivo e OpenAPS **SMB** attivo.

(TempTargets-eating-soon-temp-target)=

## Target Temporaneo Pasto a breve

Il **target temporaneo Pasto a breve** può aiutare a far scendere dolcemente la **glicemia** e ad avere abbastanza **IOB** prima di mangiare.

Questo può essere uno strumento importante per gli utenti che non fanno il pre-bolo; però l'efficacia del **target temporaneo Pasto a breve** dipende da diversi fattori, tra cui: le impostazioni dell'utente, se segue una dieta povera di carboidrati e se usa un'insulina ad azione rapida (come Fiasp o Lyumjev) per evitare di dover fare il pre-bolo. Di solito, finché non hanno esperienza con **AAPS**, gli utenti dovrebbero fare un pre-bolo quando usano il **target temporaneo Pasto a breve**, soprattutto se seguono una dieta ricca di carboidrati.

Puoi leggere di più sulla "modalità Pasto a breve" nell'articolo ['How to do “eating soon” mode'](https://diyps.org/2015/03/26/how-to-do-eating-soon-mode-diyps-lessons-learned/) (in inglese) oppure [qui](https://diyps.org/tag/eating-soon-mode/).

Avanzato, [Obiettivo 9](#objectives-objective9): se usi OpenAPS SMB e hai *Target temporaneo "basso" riduce la sensibilità*, **AAPS** lavora in modo un po' più aggressivo. Per questa opzione il **Target Temporaneo** deve essere di 98 mg/dl (5,4 mmol/l) o meno.

## Come disattivo gli SMB durante i Target Temporanei?

Per farlo apri **Impostazioni** → **OpenAPS SMB** e disattiva *Abilita SMB con target temporanei "alti"*.

![Preferenza Abilita SMB con target temporanei "alti"](../images/v4/TempTarget/TempTargetSMB.png)

Così **AAPS** non erogherà **SMB**, anche con COB > 0, *Abilita SMB con target temporanei "bassi"* o *Abilita SMB sempre* attivo e OpenAPS SMB attivo.