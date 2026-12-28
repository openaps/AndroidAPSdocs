(quicklaunch)=

(quicklaunch-overview-quick-action-toolbar)=
# Barra QuickLaunch

**QuickLaunch** è la piccola **barra delle azioni rapide** che appare in basso nella panoramica di **AAPS**, appena sopra la navigazione in basso. È una riga di pulsanti personalizzabile: scegli tu quali azioni mettere e in quale ordine, così le cose che fai più spesso sono sempre a un tocco di distanza nella schermata principale.

```{contents} Table of contents
:depth: 2
:local: true
```

![La barra QuickLaunch nella panoramica](../images/v4/QuickLaunch/quicklaunch_toolbar.png)

---

## Usare la barra

La barra si trova nella **panoramica**, tra i grafici e la navigazione in basso:

![La barra QuickLaunch al suo posto nella panoramica](../images/v4/QuickLaunch/quicklaunch_overview.png)

- **Tocca** un'icona per eseguire la sua azione, esattamente come se l'avessi aperta dalla sua schermata normale (un bolo o un trattamento mostrano comunque prima la solita conferma).
- **Tieni premuta** un'icona per vedere un **suggerimento** con il nome dell'azione e una breve descrizione.
- Se aggiungi **più pulsanti di quanti ne entrano** nello schermo, quelli in più vanno in un **menu extra** (il pulsante **⋮** alla fine della barra).
- Ogni icona mantiene il **colore** della sua azione (ad es. insulina, carboidrati, target temporaneo), così la riconosci a colpo d'occhio.

```{admonition} The toolbar is always there
:class: note
L'ultimo pulsante è sempre **Configura Avvio Rapido** (l'ingranaggio **⚙️**). Non si può rimuovere, così puoi sempre raggiungere la schermata di configurazione direttamente dalla barra. Di default la barra contiene solo due pulsanti: il **Calcolatore** e questo ingranaggio.
```

---

## Configurare QuickLaunch

Tocca l'ingranaggio **⚙️** sulla barra (oppure apri **[Configurazione](../SettingUpAaps/ConfigBuilder.md) → … → Configura Avvio Rapido**) per aprire la schermata **Configura Avvio Rapido** (*“Personalizza i pulsanti di azione rapida nella panoramica”*).

![Configura Avvio Rapido: prima le Azioni selezionate, poi il catalogo delle azioni da aggiungere](../images/v4/QuickLaunch/quicklaunch_config.png)

La schermata ha due parti:

- **Azioni selezionate** (in alto): i pulsanti che ci sono ora nella tua barra, nell'ordine della barra.
- Sotto c'è un **catalogo**: tutte le azioni che puoi aggiungere, raggruppate per categoria. Ogni voce del catalogo ha un pulsante **➕** per aggiungerla.

### Azioni selezionate: riordinare, modificare, rimuovere

Ogni azione selezionata ha:

- una **⠿ maniglia di trascinamento**: tieni premuto e trascina per **riordinare** i pulsanti (l'ordine qui è l'ordine nella barra),
- un pulsante **−** per **rimuoverla** dalla barra,
- e, solo per una scorciatoia **Profilo**, un pulsante **✏️** per modificare percentuale e durata (vedi [Scorciatoie dei profili](#profile-shortcuts)).

Le modifiche valgono **subito**: non c'è un *Salva* separato. Un'azione aggiunta va in fondo alla barra: da lì puoi riordinarla.

---

## Le categorie di azioni

Il catalogo raggruppa tutto quello che puoi aggiungere nelle categorie seguenti, in quest'ordine. Le categorie senza nulla da offrire (ad es. non hai scene) semplicemente non vengono mostrate.

### Trattamento

Le finestre di uso quotidiano per i trattamenti e il CGM:

- **Insulina**: eroga un bolo a mano.
- **CHO**: registra carboidrati senza insulina.
- **Calcolatore**: apre il calcolatore del bolo.
- **Trattamento**: registra insieme insulina e carboidrati.
- **CGM**: apre la tua app del CGM (ad es. xDrip).
- **Calibrazione**: calibra il sensore del CGM.

### Careportal

Gli eventi del Careportal e le registrazioni di manutenzione dei dispositivi:

- **Controllo BG**, **Nota**, **Esercizio fisico**, **Domanda**, **Avviso**,
- **Inserimento sensore**, **Cambio batteria micro**, **Cambio posizione cannula**, **Carica/Riempi**, **Rotazione del Sito**.

**Carica/Riempi** e **Cambio batteria micro** compaiono solo se il tuo micro li usa. I micro patch, per esempio, si riempiono e cambiano la batteria nei loro passaggi di attivazione, quindi queste voci non vengono mostrate per loro (come nel pannello **Gestisci**).

![La categoria Careportal nel catalogo](../images/v4/QuickLaunch/quicklaunch_categories_2.png)

Sono le stesse voci che raggiungeresti altrimenti dai pannelli **[Trattamenti](#v4changes-treatments)** e **[Gestisci](#v4changes-manage)**: QuickLaunch mette solo quelle che usi nella panoramica.

### Gestisci

Le schermate del pannello **[Gestisci](#v4changes-manage)**, nello stesso ordine, così puoi aprire dalla barra quella che usi di più:

- **Profilo**, **Impostazioni insulina** (gestisci e attiva le configurazioni dell'insulina; ha un nome diverso da **Insulina** di proposito, perché quel pulsante eroga un bolo), **Target Temporaneo**, **Assistente Rapido**, **Scene**, **Automazione**, **Cibo**,
- **Modalità esecuzione**: chiudi o apri il loop, sospendilo o disconnetti il micro,
- **Client autorizzati**: solo su un master o su un client accoppiato.

Questi pulsanti aprono la schermata: non avviano nulla da soli. Per avviare una scena o un Assistente Rapido con un solo tocco, aggiungili dalla categoria **Scene** o **Assistente Rapido** qui sotto.

![La categoria Gestisci nel catalogo](../images/v4/QuickLaunch/quicklaunch_categories_manage.png) ![La categoria Gestisci, continua](../images/v4/QuickLaunch/quicklaunch_categories_manage_2.png)

### Assistente Rapido

Ognuno dei tuoi preset di **[Assistente Rapido](QuickWizards.md)** può essere aggiunto come pulsante, così un pasto ricorrente è a un tocco dalla panoramica. Il pulsante porta il nome del preset e mostra la quantità di carboidrati e insulina; toccandolo si esegue l'Assistente Rapido con la solita conferma.

Gli Assistenti Rapidi impostati per comparire solo sull'orologio non vengono offerti. Un pulsante Assistente Rapido nella barra segue le stesse regole del pannello **Trattamenti**: è nascosto fuori dal suo [intervallo di orario valido](#quickwizard_validity) e per poco tempo dopo l'uso. Resta nella configurazione della tua barra e ricompare quando l'Assistente Rapido si può usare di nuovo.

### Scene

Ogni **[scena](Scenes.md)** abilitata può essere aggiunta come pulsante. Toccandolo ti viene chiesta una conferma, poi la scena si attiva (è lo stesso insieme di azioni che avresti dalla schermata Scene). Questa categoria compare solo se hai almeno una scena.

Il suggerimento e il catalogo mostrano lo stesso riepilogo di **Gestisci → Scene**, per esempio *"3 azioni, 2 h → Cooldown"*, dove il nome dopo la freccia è la scena successiva.

### Automazione

Le tue regole di automazione con **azione dell'utente** (quelle che avvii a mano) possono essere aggiunte come pulsanti. Toccandone uno ti viene chiesta una conferma, poi vengono eseguite le azioni di quella regola.

```{admonition} Automation buttons run on the master
:class: note
L'automazione viene eseguita sul **master**, quindi le scorciatoie di automazione sono offerte ed eseguite solo sul master. Non sono disponibili su un **[client](../RemoteFeatures/ClientMasterControl.md)** accoppiato.
```

### Preimpostazioni target temporaneo

Ognuna delle tue preimpostazioni di **[Target Temporaneo](TempTargets.md)** può essere aggiunta come pulsante (ne vengono mostrati il nome, il target e la durata, per esempio *"Pasto a breve — 5,0 mmol/l, 45 min"*). Toccandola ti viene chiesta una conferma, poi parte quel target temporaneo.

![Le categorie dinamiche: Assistente Rapido e Preimpostazioni target temporaneo (Scene e Automazione compaiono se ne hai)](../images/v4/QuickLaunch/quicklaunch_dynamic.png)

(profile-shortcuts)=
### Profilo

Ogni **[profilo](ProfileSwitch-ProfilePercentage.md)** può essere aggiunto come **scorciatoia** che fa un **cambio profilo** con un solo tocco. A differenza della maggior parte delle scorciatoie, una scorciatoia Profilo ha la sua **percentuale** e la sua **durata**, che imposti dopo averla aggiunta con il pulsante **✏️**:

- **Percentuale** (30–250 %, a passi di 5 %): scala il profilo quando viene applicato. Con 100 % il profilo è usato così com'è.
- **Durata** (0–10080 min, cioè fino a 7 giorni, a passi di 10 min): per quanto tempo dura il cambio. **0 = Permanente** (finché non fai un altro cambio).

![Scorciatoie dei profili e categorie dei plugin nel catalogo](../images/v4/QuickLaunch/quicklaunch_categories.png)

Così puoi tenere più pulsanti per lo **stesso** profilo con intensità diverse, per esempio *“Profilo 100 %”* e *“Profilo 70 % per 2 h”*, e applicare l'uno o l'altro con un solo tocco. (Puoi aggiungere lo stesso profilo più volte con impostazioni diverse.)

### Plugin

![Scorciatoie dei plugin nel catalogo](../images/v4/QuickLaunch/quicklaunch_categories_6.png)

Infine, ogni **plugin abilitato** che ha una schermata propria può essere aggiunto come scorciatoia per aprirla direttamente. Sono raggruppati per tipo di plugin: **Micro**, **Sorgente Glicemia**, **APS**, **Loop**, **Rilevamento sensibilità**, **Smoothing**, **Calibrazione**, **Vincoli**, **Comunicazione** e **Generale**. Così puoi, per esempio, andare direttamente dalla panoramica alla schermata del tuo micro o del loop.

---

## QuickLaunch e Master/Client

A differenza della maggior parte delle impostazioni, la **barra QuickLaunch si configura per ogni dispositivo**: è salvata **in locale e non viene sincronizzata** tra il master e i client accoppiati, quindi ogni dispositivo ha i suoi pulsanti. (*È* invece inclusa nel **backup o nell'esportazione** delle impostazioni, quindi un ripristino la riporta sullo stesso dispositivo.)

Quello che ogni dispositivo può mettere nella sua barra dipende comunque da ciò che ha: Assistenti Rapidi, scene, preimpostazioni dei target temporanei e profili si sincronizzano tutti, quindi il catalogo di un client offre gli stessi elementi, e tu li scegli per ogni dispositivo. Alcuni dettagli da sapere:

- I pulsanti il cui elemento non esiste più (un Assistente Rapido, una scena o una preimpostazione eliminati, una regola disabilitata) vengono **saltati automaticamente**.
- Le scorciatoie **Automazione** sono offerte ed eseguite solo sul **master** (l'automazione viene eseguita sul master). I pulsanti di scene, Assistenti Rapidi, target temporanei e profili sono disponibili su un client.
- Quando tocchi su un client un pulsante che deve essere eseguito sul master (un bolo, un target temporaneo, un cambio profilo o una scena), il **master** lo esegue e prepara la conferma. Vedi [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md).

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - quicklaunch_toolbar.png    (cropped close-up of the overview toolbar pill)
       - quicklaunch_overview.png   (full overview showing the toolbar in place)
       - quicklaunch_config.png     (Configure QuickLaunch: Selected actions + Treatment + start of Manage)
       - quicklaunch_dynamic.png    (catalog: Quick Wizard / Scenes / Automation / Temp Target Presets)
       - quicklaunch_categories.png (catalog: Profile shortcuts + plugin categories)
     No QuickLaunch action was actually run (nothing delivered; only scrolled).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
