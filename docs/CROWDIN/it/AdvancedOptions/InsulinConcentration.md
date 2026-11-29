(Insulin-Concentration)=
# Concentrazione dell'insulina

```{warning}
Tutti i micro commerciali sono progettati per essere usati **SOLO** con insulina U100. Usare in un micro un'altra concentrazione di insulina può essere pericoloso. Anche se sempre più persone usano AAPS con altre concentrazioni, la conversione va sempre gestita e porta spesso a errori (anche per utenti molto esperti!).
```

## Promemoria sulle basi dell'insulina

Questo capitolo spiega i concetti essenziali di misura ed erogazione dell'insulina.

### L'unità di insulina: una misura dell'azione

L'insulina si misura in **Unità Internazionali (UI)**, che quantificano la sua attività biologica (la capacità di abbassare la glicemia), non solo la sua massa fisica.

- **Definizione:** 1 UI corrisponde all'attività di una quantità precisa di insulina, standardizzata a **circa 0,04167 mg**.
- **Punto chiave:** una "unità" ha lo stesso effetto biologico in tutti i tipi di insulina, e garantisce dosaggi coerenti.

### Concentrazioni di insulina

L'insulina esiste in diverse concentrazioni, definite dal numero di unità per millilitro (ml).

- **U100:** lo standard mondiale, con **100 UI/ml**.
- **U200-U500:** insuline più concentrate (per esempio U200 ha 200 UI/ml) per iniettare volumi più piccoli.
- **U40/U50:** concentrazioni storiche e meno comuni (40 UI/ml e 50 UI/ml). **L'U40 richiede siringhe specifiche per U40.**
- **Diluizione manuale:** una pratica clinica per ottenere insulina molto diluita (per esempio U50, U10) in casi rari, come l'uso nei neonati o una sensibilità estrema. Richiede una preparazione meticolosa in farmacia.

```{admonition} Critical Warning
:class: danger
Usare una concentrazione con un dispositivo non adatto è estremamente pericoloso e può causare un grave sovradosaggio o sottodosaggio. **Controlla sempre tre volte che la concentrazione dell'insulina corrisponda alle specifiche della siringa, della penna o del micro.**
```

## Quando si usa una concentrazione non standard?

I micro per insulina sono progettati per l'insulina U100, ma alcune situazioni mediche specifiche richiedono concentrazioni non standard. Questi casi richiedono estrema cautela e una gestione meticolosa.

### Caso d'uso 1: insulina diluita per dosi molto basse

- **Scenario:** gestione del diabete di tipo 1 in neonati e bambini molto piccoli.
- **Problema:** il loro fabbisogno di insulina è così basso che la dose minima erogabile dal micro (per esempio 0,05 U) può essere ancora troppo grande. Questo rende difficile un controllo glicemico preciso e aumenta il rischio di ipoglicemia.
- **Soluzione:** usare insulina molto diluita (per esempio U10, cioè 10 UI/ml).
- **Effetto:** aumenta il volume di liquido erogato per ogni unità di insulina. Rendendo i "pacchetti" di insulina più grandi in volume ma più deboli in concentrazione, si possono fare regolazioni molto più fini e dosare con maggiore precisione con le impostazioni esistenti del micro.

```{admonition} Critical Safety Note on Dilution
:class: danger
La diluizione dell'insulina è una procedura ad alto rischio, che non va mai tentata a casa senza una formazione specifica e una supervisione medica. Deve essere eseguita da un professionista sanitario o da un caregiver formato, usando un diluente sterile progettato apposta per quel tipo di insulina. **Non usare mai acqua del rubinetto, soluzione fisiologica o altri liquidi**, perché possono disattivare l'insulina, alterarne l'azione e introdurre contaminanti pericolosi.
```

### Caso d'uso 2: insulina concentrata per un fabbisogno elevato o una forte insulino-resistenza

- **Scenario:** gestione di adulti o adolescenti con forte insulino-resistenza, o di persone che sentono dolore localizzato a causa degli additivi dell'insulina standard.
- **Problema:**
  1. **Fabbisogno elevato:** un fabbisogno giornaliero di insulina molto alto può superare il bolo massimo o i limiti di erogazione giornaliera del micro.
  1. **Dolore:** i conservanti presenti nell'insulina possono causare bruciore o irritazione durante l'infusione.
- **Soluzione:** usare un'insulina più concentrata, come l'U200 (200 UI/ml).
- **Effetto:** eroga la dose di insulina necessaria in metà volume. Per l'utente, le impostazioni interne del micro vanno adattate (per esempio basali e boli dimezzati) per tenere conto della concentrazione doppia, così da erogare il numero corretto di unità. Riduce anche il volume di liquido potenzialmente irritante erogato sotto la pelle.

## Come gestire la concentrazione dell'insulina con AAPS (AAPS 3 e precedenti)?

Usare insulina non U100 in un loop di AAPS richiede una configurazione meticolosa, per allineare i calcoli del software all'insulina realmente erogata. Un metodo comune è "usare un profilo modificato".

### Usare un profilo modificato

Questo metodo consiste nel far credere ad AAPS che il fabbisogno di insulina della persona sia più basso di quello reale, per compensare il fatto che il micro eroga un'insulina più concentrata di quella per cui è progettato. Il caso d'uso qui sotto riguarda insulina U200 messa in un micro progettato per U100.

- **Il problema di fondo:** un micro progettato per U100 è calibrato per erogare **10 µL** per **1 unità**. Se lo riempi con U200 (1 unità di U200 corrisponde a **5 µL** di insulina), quando selezioni **1 unità** sul micro eroga **10 µL** di insulina, ma quel volume ora contiene **2 unità di insulina U200**. Questo porta a un sovradosaggio del 100%.
- **La soluzione "Cambio profilo 50%":** Per correggere, tutto il profilo terapeutico della persona viene scalato per essere "due volte più debole" dentro AAPS.
  1. L'utente crea un nuovo profilo basato sul suo profilo standard U100, usando la funzione "Cambio profilo **50%**".
  1. Questo crea un nuovo profilo in cui:
     - Le **basali** sono dimezzate.
     - Il **Rapporto insulina/carboidrati (IC)** è raddoppiato (per esempio 1:10 g diventa 1:20 g).
     - Il **Fattore di sensibilità insulinica (ISF)** è raddoppiato (per esempio 1 unità abbassa la glicemia di 50 mg/dL (2,8 mmol/L) diventa 1 unità abbassa di 100 mg/dL (5,6 mmol/L)).
- **Il risultato corretto:** AAPS ora crede che la persona abbia bisogno di metà insulina. Quando calcola e ordina un bolo da **1 unità**, il micro (progettato per U100 ma riempito con U200) eroga i **10 µL**, che contengono **2 unità reali di insulina U200**. Poiché AAPS ha calcolato questa dose su un profilo a "metà forza", questa erogazione di **2 unità reali** è la dose corretta e voluta. I calcoli del loop a "metà forza" si allineano con l'erogazione del micro a "forza doppia".

```{admonition} Critical Risks and Common Errors
:class: caution

Questo metodo introduce rischi significativi, perché crea una distanza permanente tra i dati dell'app e la realtà fisica.

**L'errore principale: il "bolo esterno" sbagliato**

L'errore più comune capita quando si eroga e si registra l'insulina **fuori** dal sistema AAPS-micro.

- **Lo scenario:** AAPS, con il profilo modificato, calcola un bolo di **5 unità** per un pasto. L'utente lo inietta con una penna U200.
- **Il doppio errore:**
  1. **Dose scelta male:** l'utente pensa "AAPS calcola 5 unità" e, avendo una penna U200, si aspetta di erogare **5 unità reali di U200** senza nessuna conversione. Ma, poiché il profilo è dimezzato, il corpo ha in realtà bisogno di **10 unità reali**. È un **sottodosaggio del 50%**, che può portare a iperglicemia.
  1. **Calcolo sbagliato dell'insulina attiva (IOB), IOB sovrastimata:** quando l'utente registra questo bolo esterno in AAPS, inserisce **5 unità**. Questo è sbagliato. Poiché il profilo di AAPS è per U200, **1 unità in AAPS equivale a 2 unità reali**. Quindi le 5 unità reali erogate dalla penna vanno registrate come **2,5 unità** nell'app. Registrando 5 unità, l'utente sovrastima l'IOB del 100%. AAPS ora pensa che ci siano 5 "unità concentrate" attive (equivalenti a 10 unità reali) quando solo 5 unità reali sono attive. Questo può far sì che il loop riduca l'insulina basale o i boli futuri, peggiorando il rischio di iperglicemia dovuto al sottodosaggio iniziale.

**Altri rischi:**

- **Dati e report fuorvianti:** tutti i dati in AAPS o Nightscout, compresi IOB, dose totale giornaliera (TDD) e report storici, sono in "unità concentrate". Questo dà un quadro distorto alla persona e al suo team medico. Un medico che guarda un report può vedere un TDD di 30 unità e non accorgersi che la persona ha ricevuto in realtà 60 unità reali, e quindi valutare male la terapia.
- **Modello mentale alterato:** dopo un uso prolungato, l'utente inizia a "pensare" con i valori dimezzati dell'app. Interiorizza che il suo ISF è 100 mg/dL (5,6 mmol/L) o che la sua basale è 0,5 U/h, dimenticando che sono valori "concentrati". Questo crea una pericolosa dipendenza dal sistema e fa perdere il contatto con il proprio reale fabbisogno di insulina, che è fondamentale per la sicurezza in caso di guasto del micro o problemi dell'app.

**Conclusione:** questo metodo richiede la massima attenzione e costringe l'utente a convertire di continuo tra un "mondo concentrato" nell'app e il mondo fisico. Qualsiasi erogazione di insulina esterna o revisione dei dati rompe questo modello mentale e comporta un rischio grave. Cambia in modo radicale il significato di ogni numero del sistema.
```

## Usare il parametro di concentrazione (nuova funzione in AAPS 4.0)

Per ridurre i rischi del profilo modificato, una nuova funzione gestisce la concentrazione dell'insulina direttamente dentro AAPS. Questa funzione fa le conversioni in automatico, così l'app principale lavora sempre in **Unità Internazionali (UI) reali**.

### Come funziona: la conversione automatica

Il principio di base è una netta separazione tra la logica dell'app e la comunicazione con il micro:

- **AAPS usa le Unità Internazionali:** il database principale di AAPS, gli algoritmi, i report e i log **usano sempre UI reali**. Questo significa che IOB, TDD e impostazioni terapeutiche (basale, ISF, IC) riflettono le vere unità biologiche di insulina.
- **Il driver del micro usa Unità Concentrate:** tutti i valori inviati al driver del micro o ricevuti da esso vengono convertiti in automatico per gestire le "Unità Concentrate" nel driver, in base alla concentrazione selezionata.
  - **Esempio con U200:** quando l'utente chiede un **bolo da 1 unità**, il driver del micro riceve **0,5 CU (Unità Concentrate)** prima di inviarlo al micro. Il micro (impostato per U100) eroga allora **5 µL**, che contengono **1 UI di insulina U200**.

### Vantaggi e rischi che restano

**Vantaggi:**

- Elimina la necessità di un profilo modificato e gli errori di conversione mentale che comporta.
- Si può sempre "pensare" in UI reali.
- Per un bolo esterno con la penna, basta selezionare sulla penna la quantità di insulina prevista (qualunque sia la penna e la concentrazione usata). Non serve nessuna conversione, perché le penne U100 e U200 usano sempre le UI per scegliere le unità.
- Tutti i report e i dati di AAPS (TDD, IOB) sono in UI reali, e questo dà chiarezza alla persona e al suo team medico.
- Elimina il rischio di sbagliare il calcolo dei boli esterni, perché vengono registrati in UI reali.

**Rischi che restano:**

- **Passaggio del modello mentale:** chi passa dal metodo del "profilo modificato" deve riportare il profilo a quello reale corretto (cioè il doppio più forte, se viene da U200) e ha bisogno di tempo per adattare il proprio **modello mentale**. Dopo essersi abituati ai valori "concentrati" nell'app, devono reimparare a fidarsi delle **UI reali, senza nascondigli**, mostrate ovunque. Questo periodo di adattamento comporta un rischio di interpretazioni sbagliate.
- **Bolo manuale dal micro:** usare la funzione di bolo del micro stesso (senza passare da AAPS) causa un sovradosaggio del 100%, perché il micro eroga insulina U200 con calcoli di volume per U100.
- **Avvertenza generale:** usare concentrazioni non standard resta una procedura avanzata con dei rischi e non è raccomandata ufficialmente.

```{admonition} Never use the pump's own interface (tube pump users) to deliver a bolus manually
:class: danger
Attacca sul micro una nota permanente **"Insulina U200"** come promemoria, per non dimenticarlo mai!
```

### Visualizzazione nell'interfaccia utente

Per maggiore chiarezza, l'interfaccia utente mostra sia le unità reali sia quelle concentrate dove serve. Nota che l'interfaccia utente resta invariata se l'insulina attuale è U100.

**Esempi di visualizzazione:**

- **Finestra Progresso bolo:**
  - La finestra Progresso bolo fa parte dell'app principale AAPS, quindi mostra solo le informazioni in UI (coerenti con la scelta dell'utente): **`2.50 U / 10.00 U delivered`**
- **Interfaccia del driver del micro (stato attuale):**
  - Nella panoramica del micro, la quantità erogata è mostrata in entrambe le unità; per esempio, se è selezionato `U200`: **`Last Bolus: 10 U (5 CU) (10')`**

**Nota bene:** entrambe le unità (U e CU) sono visibili solo nella panoramica principale del micro. A seconda del tuo micro, puoi avere altre schermate in cui sono mostrate solo le Unità Concentrate. Lo storico nei driver dei micro di solito resta in "Unità Concentrate".

### Attivare la funzione

Per i rischi di sicurezza insiti nella funzione, questo parametro non è attivo di default. Per attivarlo, completa l'Obiettivo 3 e attiva **Supporto della concentrazione di insulina** in Impostazioni generali.

### Creare una nuova insulina con un'altra concentrazione

Per creare un'insulina con un'altra concentrazione, apri prima **Gestisci → Impostazioni insulina**.

- Clicca sull'icona "+" in fondo alla schermata.
- Seleziona la nuova concentrazione desiderata dal menu a tendina (sono disponibili U10, U20, U50, U100, U200).
  - Le concentrazioni diluite come U10, U20 o U50 sono per i bambini con basali molto basse.
  - L'U200 è più adatta agli adulti con un alto fabbisogno di insulina.

  ![Il menu a tendina della concentrazione in Impostazioni insulina](../images/v4/Insulin/insulin_concentration_dropdown.png)

- Regola il picco, la Durata attività insulina (DIA) e personalizza il Soprannome dell'insulina (facoltativo).
- Usa il pulsante di salvataggio in alto a destra della schermata.

A questo punto l'insulina è stata creata, ma non può essere selezionata direttamente da **Impostazioni insulina**.

### Passare dalla concentrazione U100 a Uxxx (AAPS 4)

```{admonition} Switching concentration is only allowed during a reservoir or patch/pod change
:class: warning
Per sicurezza, AAPS registra un cambio di concentrazione solo durante un cambio del serbatoio o un cambio del patch/pod.
```

Se parti da insulina U100, tutto il tuo profilo, i dati storici e i report sono coerenti con lo standard delle Unità Internazionali, quindi il passaggio è molto "facile":

- Per un micro patch/pod, hai un passaggio dedicato quando cambi il micro, per selezionare l'insulina che ci metti dentro.
- Per un micro con tubo, clicca il pulsante Carica/Riempi (per il Cambio insulina) nella Panoramica (vista espansa della barra di stato), poi clicca il pulsante "Cambia".

1. Seleziona la concentrazione di destinazione nel menu a tendina (per esempio `U200`).
1. Poi seleziona sotto l'insulina giusta. Finché non confermi, la scritta sopra il suo nome dice **Sarà attivato** (al posto di **Attualmente attivo**).

   ![Un'insulina scelta ma non ancora confermata: Sarà attivato](../images/v4/Insulin/insulin_will_be_activated.png)

1. **Importante:** il cambio di concentrazione viene registrato in AAPS solo dopo che il Cambio profilo è stato applicato al micro.
   - Questo passaggio è obbligatorio per tutti i micro patch/pod.
   - Per i micro con tubo, aspetta che il Cambio profilo venga applicato al micro, oppure usa **Gestisci → Profilo** o **Impostazioni insulina**.

Tutto qui!

```{admonition} If the profile cannot be written to the pump
:class: warning
La nuova insulina è già nel micro prima che il profilo con la nuova concentrazione venga scritto nel micro. Finché il profilo non è scritto, il micro eroga una quantità di insulina sbagliata.

- Finché il profilo non è ancora scritto, **AAPS** rifiuta boli, SMB, TBR e boli estesi: *Il profilo con la nuova insulina non è ancora scritto nel micro. L'insulina non può essere erogata finché non è scritto.* Il riempimento e l'annullamento funzionano ancora.
- Se la scrittura del profilo non riesce, **AAPS** fa scattare un allarme **Cambio insulina non riuscito**, e lo fa scattare di nuovo a ogni tentativo, finché il profilo non è scritto. **Scollega o togli il micro**, controlla la glicemia e, se serve, fai l'insulina in un altro modo. Ricollega il micro solo dopo che il profilo è stato scritto.
- Se è il riempimento stesso a non riuscire, anche l'insulina non viene cambiata. Se la nuova insulina è già nel micro, non collegare il micro e ripeti il cambio insulina.
```

Se quando cambi l'insulina è in corso un **Cambio profilo** temporaneo (con una durata), la nuova insulina viene data anche al profilo che torna quando il cambio temporaneo finisce. La vecchia insulina non torna.

### Passare alla nuova gestione per chi usa insulina U200 associata a un profilo al 50% (AAPS 4)

Se parti da U200 già usata nel tuo micro, ma associata a un profilo al 50%, devi fare dei passaggi in più rispetto al passaggio standard da insulina U100.

Tieni presente che la parte più difficile probabilmente non sarà gestire bene il passaggio in AAPS, ma riabituare il cervello a pensare in "UI" invece che in "CU". Tutti i valori standard dei boli (colazione, pranzo, cena...) saranno il doppio, e lo stesso vale per i tuoi TDD, le basali e così via. Devi stare molto attento a non fare errori nelle prime settimane, finché non "pensi di nuovo" in Unità Internazionali.

- Per prima cosa, prepara un nuovo profilo con tutti i valori coerenti con le Unità Internazionali:
  - Fai un Cambio profilo temporaneo al 200% del tuo profilo standard in uso.
  - Apri il menu (☰) → **Trattamenti**, vai alla scheda **Cambio profilo** e clona il nuovo profilo al 200% (vedi [Clonare un Cambio profilo](#your-aaps-profile-clone-profile-switch)).
  - Torna al tuo profilo standard fino al prossimo cambio del serbatoio o del patch.
  - Vai in **Gestisci → Profilo** e rinomina questo nuovo profilo con un nome chiaro (sarà il tuo futuro profilo associato all'insulina U200 impostata in AAPS 4).
- Se usi la funzione ISF Dinamico (DynISF), devi disattivarla per almeno una settimana:
  - Tutto il tuo storico registrato in AAPS o Nightscout è nelle unità sbagliate (CU), la metà del valore reale in Unità Internazionali. Aspetta almeno una settimana con l'insulina U200 in uso prima di riattivarla.
- Ora sei pronto a cambiare insulina (con una nuova U200 definita in **Impostazioni insulina**) al prossimo Cambio insulina o Cambio pod.
- Quando la nuova insulina U200 è applicata correttamente, non dimenticare di applicare il nuovo profilo standard definito nel primo passaggio.

## Come gestire i boli esterni con penne diverse?

### Con insulina U200 associata a un profilo al 50% (AAPS 3)

Tieni presente che tutte le graduazioni delle penne sono in Unità Internazionali: qualunque penna usi (U100, U200), se fai un bolo esterno con una penna devi gestire la conversione nei due sensi:

- Da AAPS alla penna: se il Calcolatore propone un bolo, o se hai in mente una quantità precisa, moltiplica per 2 quando scegli la quantità sulla penna, rispetto allo stesso bolo erogato da AAPS.
- Dalla penna ad AAPS: se hai scelto una quantità sulla penna per fare un bolo esterno, dividi questa quantità per 2 per registrare la quantità giusta in AAPS (pulsante Insulina, bolo esterno), così da ottenere il calcolo corretto dell'IOB in CU (Unità Concentrate).

### Con insulina U200 usando la gestione della concentrazione inclusa in AAPS 4

Le cose sono molto più semplici con la gestione interna della concentrazione in AAPS: basta selezionare sulla penna la quantità prevista (qualunque sia la penna e l'insulina corrispondente) e registrarla in AAPS.

- Con il pulsante Insulina, se scegli un bolo esterno, puoi selezionare qualsiasi tipo di insulina definito in **Impostazioni insulina** (soprattutto U100 e U200 per le penne). In questo modo ottieni un IOB calcolato molto preciso, anche se il picco/DIA dell'insulina usata con la penna è molto diverso dal picco/DIA usato nel micro.
