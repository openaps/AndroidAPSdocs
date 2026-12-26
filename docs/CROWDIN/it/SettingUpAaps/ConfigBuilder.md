# Configurazione (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
Il **Config Builder** ora si chiama **Configurazione** e si trova nel **menu** (☰). Vedi [Cosa è cambiato in AAPS v4](#v4-changes).
```

In **Configurazione** scegli quali plugin sono attivi (CGM, micro, algoritmo APS, sensibilità, sincronizzazione, …) e apri ogni plugin e le sue impostazioni. Qui sotto trovi una [guida passo passo](#configuration-v4); il resto della pagina descrive ogni sezione in dettaglio.

(configuration-v4)=
## Configurazione in AAPS v4

In **AAPS** v4, tocca il **menu** (☰) nell'**angolo in alto a sinistra** della schermata principale e scegli **Configurazione** (_“Imposta la tua configurazione (CGM, Micro, ...) e abilita funzionalità”_).

![Il menu in alto a sinistra con la voce Configurazione](../images/v4/Configuration/configuration_menu.png)

I plugin sono raggruppati per **categoria**, per esempio _Smoothing_, _Calibrazione_, _Rilevamento sensibilità_, _APS_, _Comunicazione_ e _Generale_. Each category is a card. The category name is a small label at the top of the card, and each **enabled** plugin has its own line in large text under it (e.g. _APS → OpenAPS SMB_). When more than three plugins are enabled, a **+N** line shows how many more there are. A category without an enabled plugin shows _None_.

- Tap a **plugin's line** to open that plugin directly: its own screen, or its settings if it has no screen.
- Tap the **swap button** of the card to open the category, where you switch plugins on or off.

The **Configuration** screen and the plugins open without your settings password. If your settings are [protected](#Preferences-settings-protection), the password is asked when you tap the swap button, because that is where plugins are switched.

![La schermata Configurazione, con l'elenco delle categorie di plugin](../images/v4/Configuration/configuration_plugins.png)

Dentro una categoria vedi i plugin disponibili per quella categoria. Nelle categorie a scelta singola scegli quello attivo; alcune categorie sono a scelta multipla (_“Scegli tutte le opzioni che si applicano.”_). Ogni plugin offre due azioni:

- **Apri plugin**: apre la schermata del plugin.
- **Impostazioni** — apre le preferenze del plugin (le impostazioni possono essere raggruppate in sezioni espandibili).

![Una categoria con i suoi plugin, ognuno con “Apri plugin” e “Impostazioni”](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### L'icona del telefono: “sincronizzato dal master”

Una piccola **icona del telefono** accanto a una categoria o a un'impostazione indica che quella voce è **sincronizzata dal master**: il suo valore/la sua scelta arriva a questo dispositivo tramite il canale NSClientV3 (Nightscout).

Su un **client** (**AAPSClient**) queste voci restano **sincronizzate con il master**. L'icona è mostrata solo su un client, quindi non compare nello screenshot qui sopra, che è stato fatto nell'app principale **AAPS**. Su un client di solito compare su _Smoothing_, _Calibrazione_, _Rilevamento sensibilità_ e _APS_. Come master e client restano allineati, e quali impostazioni puoi cambiare da un lato o dall'altro, è spiegato in [Controllo Master ↔ Client](#client-master-config-prefs).

La stessa icona compare anche **dentro le impostazioni**, accanto alle singole preferenze sincronizzate. Nell'esempio qui sotto _Taglio di assorbimento_ ha l'icona; le impostazioni senza l'icona sono configurate su ogni dispositivo:

![Le impostazioni di un plugin: l'icona del telefono indica le preferenze sincronizzate](../images/v4/ClientMaster/preferences_synced_icon.png)

Le voci **senza** l'icona sono configurate **su ogni dispositivo**. L'esempio più importante è la connessione **NSClientV3 (Comunicazione)** stessa — l'**URL di Nightscout** e il **token di accesso** si impostano su ogni telefono separatamente, quindi **non** mostrano l'icona del telefono.

---

(Config-Builder-tab-or-hamburger-menu)=
## Aprire la schermata di un plugin

Puoi aprire la schermata di ogni plugin in uno di questi modi (le schede e la casella con l'occhio di **AAPS** v3 non ci sono più, vedi [Cosa è cambiato in AAPS v4](#v4-changes)):

- **Configuration** → tap the plugin's line in the card of its category, or open the category with the swap button and tap **Open plugin**,
- il pannello **Gestisci** nella barra di navigazione in basso, per le schermate che usi di più (Profilo, Impostazioni insulina, Micro, Automazione, Cibo...),
- un pulsante di [Avvio Rapido](../DailyLifeWithAaps/QuickLaunch.md) che aggiungi tu,
- la **barra di ricerca** nella schermata principale.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## Profilo

Questo modulo non può essere disattivato perché è una parte centrale di **AAPS**.

Vedi [Il tuo profilo AAPS](../SettingUpAaps/YourAapsProfile.md) per capire le basi di cosa contiene il tuo **Profilo**.

(insulin)=
(Config-Builder-insulin)=
## Insulina

![Impostazioni insulina](../images/manage/insulin_settings.png)

In **AAPS** 4 l'insulina non è più un plugin da selezionare in **Configurazione**. Apri **Gestisci → Impostazioni insulina** per configurare l'insulina che usi.

L'editor dell'insulina ti permette di:

- dare all'insulina un **Soprannome dell'insulina**, così è facile riconoscerla,
- impostare il **Picco** (tempo fino alla massima attività dell'insulina, in minuti) e il **DIA** (durata dell'azione dell'insulina, in ore), scrivendo il valore o usando i pulsanti **–** / **+**,
- toccare un pulsante preimpostato di **Carica picco da** (**NovoRapid** (75 min), **Fiasp** (55 min) o **Lyumjev** (45 min)) per inserire in un solo passo il tempo del picco standard di quell'insulina.

Gli intervalli consentiti sono gli stessi per qualsiasi insulina:

- **DIA**: da 5 a 9 ore (da 5 a 10 ore se il tipo di paziente è impostato su **Gravidanza**). Vedi [Durata dell'azione dell'insulina (DIA) e picco](#Config-Builder-insulin-dia) per scegliere un valore.
- **Picco**: da 35 a 120 minuti.

Le curve **IOB** (insulina attiva) e **Attività** mostrate in fondo all'editor si aggiornano mentre cambi i valori, così vedi subito come le tue impostazioni cambiano l'azione dell'insulina.

Altre informazioni per capire il profilo dell'insulina come viene mostrato in **AAPS** si trovano [qui](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### Cambiare l'insulina in uso (DIA o picco)

L'insulina segnata come **ATTIVO** è quella usata dal tuo profilo in esecuzione. I suoi campi sono in grigio: non puoi modificarla né eliminarla. Così il nome dell'insulina mostrato nel tuo profilo in esecuzione corrisponde sempre alle impostazioni davvero in uso.

Per cambiare il DIA o il picco che usi:

1. Apri **Gestisci → Impostazioni insulina**. Se la schermata si apre in sola lettura (una **✏️ matita** nella barra superiore), tocca la matita e sblocca le impostazioni.
2. Tocca **+** (_Aggiungi nuova insulina_). **AAPS** crea una copia dell'insulina mostrata sullo schermo.
3. Imposta il nuovo **Picco** e/o il nuovo **DIA**, poi tocca l'icona di salvataggio (in alto a destra).
4. Tocca **▶** (_Attiva insulina_) e conferma. La nuova insulina ora è segnata come **ATTIVO**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** aggiunge in automatico il picco, il DIA e la concentrazione al nome dell'insulina (per esempio _Fiasp 55m 8h U100_), così puoi distinguere a colpo d'occhio le tue configurazioni.
```

Puoi eliminare la vecchia insulina quando non è più attiva.

### I preset di "Carica picco da"

In **AAPS** 4 non c'è un elenco di tipi di insulina da cui scegliere. Ogni insulina usa la stessa curva di attività esponenziale; cambiano solo il suo **Picco** e il **DIA**. I preset **Carica picco da** nell'editor dell'insulina inseriscono con un tocco il picco consigliato per le insuline più comuni (la piccola ⓘ accanto a **Carica picco da** le elenca con i loro valori di picco). Dopo puoi comunque regolare il **Picco** e il **DIA**.

Cambia il picco rispetto al valore consigliato solo se capisci l'effetto che ha. Il [grafico della curva dell'insulina](#AapsScreens-insulin-profile) ti aiuta a capire le curve.

#### NovoRapid

![Curva dell'insulina con il picco di NovoRapid](../images/Profile/ConfBuild_Insulin_RAO.png)

- consigliato per Humalog, Novolog e NovoRapid (chiamato _Rapid-Acting Oref_ in **AAPS** v3)
- Picco = 75 minuti dopo l'iniezione

#### Fiasp

![Curva dell'insulina con il picco di Fiasp](../images/Profile/ConfBuild_Insulin_URO.png)

- consigliato per Fiasp (chiamato _Ultra-Rapid Oref_ in **AAPS** v3)
- Picco = 55 minuti dopo l'iniezione

(Config-Builder-lyumjev)=
#### Lyumjev

![Curva dell'insulina con il picco di Lyumjev](../images/Profile/ConfBuild_Insulin_L.png)

- consigliato per Lyumjev
- Picco = 45 minuti dopo l'iniezione

#### Picco personalizzato

- In **AAPS** 4 non esiste un tipo di insulina separato "Free-Peak Oref": inserisci qualsiasi **Picco** (da 35 a 120 minuti) direttamente nell'[editor dell'insulina](#Config-Builder-insulin), senza usare un preset.
- Un picco personalizzato è utile se usi un'insulina che non è nell'elenco, o una miscela di insuline diverse.

(Config-Builder-insulin-dia)=
### Durata dell'azione dell'insulina (DIA) e picco

```{warning}
Nel loop, ridurre il DIA o il picco aumenta sempre l'insulina somministrata. In AAPS il DIA funziona in modo diverso rispetto ai sistemi AID commerciali, e modifiche fatte senza attenzione a queste impostazioni possono cambiare il dosaggio dell'insulina molto più o molto meno del previsto.
```

AAPS descrive l'andamento nel tempo dell'azione dell'insulina con una formula matematica, configurata con le impostazioni **DIA** e **picco**, che sono strettamente legate. Il DIA è la durata teorica fino a quando l'IOB arriva a zero, e il picco è il momento in cui l'effetto dell'insulina è più forte. Da qui si ottengono una curva dell'IOB e una curva di attività, che è semplicemente la **velocità** con cui l'IOB diminuisce.

Considera che, quando AAPS è in loop, è normale avere periodi di [basale temporanea zero (zero-temping)](#Open-APS-features-super-micro-bolus-smb). Questa insulina basale mancante viene sottratta per intero dall'IOB, e questo spiega perché l'IOB in pratica arriva a zero molte ore prima del DIA configurato. Puoi vedere separatamente l'[IOB del bolo e l'IOB basale](#aaps-screens-iob-cob-basal-sens) dalla schermata principale.

Per configurare il DIA e il picco, tocca **Gestisci** nella schermata principale e poi tocca **Impostazioni insulina**. AAPS mostra così la configurazione dell'insulina attiva:

![Esempio di configurazione dell'insulina](../images/manage/insulin_profile.png)

In questo esempio il picco è impostato a 55 minuti, il DIA a 8 ore e la [concentrazione dell'insulina](#Insulin-Concentration) è quella standard di 100 UI/mL.

Per l'effetto dello zero-temping spiegato sopra e per la formula usata in AAPS per il decadimento dell'IOB, la maggior parte degli utenti imposta un DIA decisamente più alto che nei sistemi commerciali. In generale, molte persone trovano che un **DIA** di 9 h funzioni bene per loro. Quando avrai più esperienza con AAPS e un profilo ben calibrato, puoi provare a trovare impostazioni personalizzate di DIA e picco con le informazioni qui sotto.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

Poiché in AAPS la velocità basale influisce in modo indiretto sulla diminuzione dell'IOB, velocità basali troppo alte possono nascondere un DIA troppo alto, e viceversa. Conviene quindi regolare prima con attenzione le velocità basali, e solo dopo modificare il DIA e il picco. Considera anche che le impostazioni DIA e picco si influenzano a vicenda: l'effetto del DIA dipende dal picco, e viceversa.

Questi grafici mostrano l'effetto esatto del DIA e del picco sulle curve dell'IOB, su tutto l'intervallo di valori consentiti.

Modifica del DIA:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

Modifica del picco:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

Infine, un confronto in cui DIA e picco vengono modificati insieme. L'idea è che i due valori cambiano nella stessa proporzione, così che `49/35 ~ 7/5`. Allo stesso modo, `120/93 ~ 9/7`. Gli intervalli restano uguali qualunque siano il DIA o il picco di partenza, purché la variazione relativa sia la stessa per entrambi.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

Quando DIA e picco vengono modificati in questo modo, ogni punto della curva si sposta nella stessa proporzione.

````

#### Altre letture sulla configurazione di DIA e picco

- [Dettagli tecnici e storia da OpenAPS, il predecessore di AAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) su Diabettech.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) su See My CGM (archivio).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) e altri articoli su Bionic Wookie, che consigliano un DIA di 9 ore per Lyumjev, Fiasp, NovoRapid, Humalog.

(Config-Builder-bg-source)=
## Sorgente Glicemia
Seleziona la sorgente della glicemia che usi. Vedi la pagina [CGM compatibili](../Getting-Started/CompatiblesCgms.md) (Sorgente Glicemia) per maggiori informazioni sulla configurazione.

![Configurazione > Sorgente Glicemia](../images/v4/Configuration/configuration_bg_source.png)

Scorri verso il basso per vedere le altre sorgenti:

![Configurazione > Sorgente Glicemia, continua](../images/v4/Configuration/configuration_bg_source_2.png)

![Configurazione > Sorgente Glicemia, fine dell'elenco](../images/v4/Configuration/configuration_bg_source_3.png)

- [BG xDrip+](../CompatibleCgms/xDrip.md) - anche per app compatibili come [Juggluco](../CompatibleCgms/Juggluco.md)
- [BG NSClient](../CompatibleCgms/CgmNightscoutUpload.md) - solo se sai cosa stai facendo, vedi [Sorgente Glicemia](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp - sono supportate solo la versione 4.15.57 e le più recenti
- [BYODA (Build Your Own Dexcom App)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- MicroTech CGM App - per il CGM Aidex / LinX
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) - app Tomato per il dispositivo MiaoMiao
- [Glunovo](https://infinovo.com/) - app Glunovo per il sistema CGM Glunovo
- Intelligo - app Intelligo
- Syai/Ottai - per le app Syai e Ottai (vedi [Syai Tag](../CompatibleCgms/SyaiTagX1.md) e [Ottai](../CompatibleCgms/OttaiM8.md))
- App SI - SI App modificata (patched) o app Sibionics per il CGM Sibionics
- App Sino - app modificata (patched) per il CGM Sinocare
- Lettore Notifiche - legge i valori della glicemia dalle notifiche mostrate dalle app CGM ufficiali (Dexcom, Medtronic, Eversense, ecc.)
- Instara - app Instara
- BG casuale - genera dati glicemici casuali per i test. Si può attivare solo in una build di sviluppo (engineering) con il **Micro virtuale**, quindi in una normale installazione di **AAPS** non si può usare.

## Smoothing

![Configurazione > Smoothing](../images/v4/Configuration/configuration_smoothing.png)

Vedi [Smoothing dei dati glicemici](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Calibrazione

Scegli come **AAPS** tratta i valori che riceve dal tuo sensore:

- **Nessuna calibrazione**: i valori del sensore sono usati così come sono. Usala quando il sensore è già calibrato in fabbrica e preciso. È l'impostazione predefinita.
- **Calibrazione lineare**: **AAPS** corregge i valori del sensore con una pendenza e uno scostamento che calcola dalle tue misure capillari.

Come usare **Calibrazione lineare**:

1. Seleziona **Calibrazione lineare** nella categoria **Calibrazione**.
2. Quando inserisci un nuovo sensore, registra il cambio sensore: usa **Registra cambio sensore** nella schermata di calibrazione, oppure registra un inserimento sensore CGM nel Careportal. Così **AAPS** sa quando è iniziata la sessione del sensore. Se **AAPS** nota un'interruzione di più di 30 minuti nelle letture, può chiederti di segnare un cambio sensore; questa richiesta appare solo sul master, non su un client.
3. Apri il plugin e premi **Aggiungi calibrazione**. Inserisci il tuo valore capillare. **AAPS** lo abbina al valore del sensore degli ultimi 10 minuti.

Una calibrazione è accettata solo se:

- è registrato un cambio sensore e da allora sono passate almeno **2 ore** (riscaldamento),
- la tua glicemia è stabile. Se cambia troppo velocemente, la finestra te lo dice e mostra il limite,
- c'è una lettura del CGM degli ultimi 10 minuti,
- è per il momento attuale. Non puoi inserire valori capillari più vecchi.

Come funziona la correzione:

- **AAPS** traccia una retta attraverso le coppie del sensore attuale: `corrected value = slope × sensor value + offset`.
- Le coppie più recenti contano più di quelle vecchie: una coppia di 2 giorni conta circa il 37 %, una coppia di 4 giorni circa il 14 %. Così la linea segue il tuo sensore quando i suoi valori si spostano nel tempo.
- Servono almeno **2 coppie**.
- Se le coppie sono vicine tra loro (meno di 54 mg/dL / 3 mmol/L di distanza), i valori vengono solo spostati (scostamento, senza pendenza).
- La pendenza è mantenuta tra 0,55 e 1,6. Una pendenza fuori da questo intervallo viene limitata al valore più vicino.
- Limite di sicurezza: se la correzione a 100 mg/dL (5,5 mmol/L) fosse più di ±30 mg/dL (1,7 mmol/L), non viene applicata nessuna correzione. Questo ti protegge da un inserimento sbagliato.

Cosa cambia:

- Il valore corretto è usato ovunque: la glicemia nella schermata principale, il grafico e il loop. Le letture del sensore in sé non vengono modificate. La correzione viene applicata sopra, anche alle letture precedenti del sensore attuale.
- Un nuovo cambio sensore riparte da zero. Le coppie dei sensori precedenti non contano più.
- Nel grafico, una calibrazione appare come un segno all'altezza del valore capillare.
- Le calibrazioni vengono sincronizzate tramite Nightscout, così i tuoi client mostrano gli stessi valori corretti.

Controllare e rimuovere le voci:

- **Apri plugin** mostra lo stato (per esempio _Pendenza 0,85, correzione a metà intervallo -0,4_), un grafico delle tue coppie con la retta e l'elenco delle voci.
- Se una voce è sbagliata (per esempio avevi dello zucchero sul dito), premi l'icona del cestino accanto alla voce. La linea viene ricalcolata subito.

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+ ha una sua calibrazione. Calibra in un solo posto, così i valori del sensore non vengono corretti due volte.
```

```{admonition} Calibrate with care
:class: warning
Un valore capillare sbagliato porta a valori di glicemia sbagliati e quindi a dosi di insulina sbagliate. Lavati le mani prima di misurare e non calibrare mentre la glicemia cambia velocemente.
```

![Configurazione > Calibrazione](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## Micro
Seleziona il micro che usi. Vedi la pagina [Micro compatibili](../Getting-Started/CompatiblePumps.md) per altre informazioni sulla configurazione.

![Configurazione > Micro](../images/v4/Configuration/configuration_pump_list_1.png)

Scorri in basso per vedere tutti i driver dei micro:

![Configurazione > Micro, continua](../images/v4/Configuration/configuration_pump_list_2.png)

![Configurazione > Micro, continua](../images/v4/Configuration/configuration_pump_list_3.png)

![Configurazione > Micro, fine dell'elenco](../images/v4/Configuration/configuration_pump_list_4.png)

Quando selezioni un altro micro, **AAPS** ti chiede di confermare il cambio:

![Conferma del cambio di plugin](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean (per il micro DanaR del mercato coreano)
- Dana Rv2 (micro DanaR con aggiornamento firmware non ufficiale)
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod per [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash per [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- Micro virtuale: loop aperto - solo suggerimenti di **AAPS**
  - quando muovi i primi passi con **AAPS**, durante i primi [obiettivi](../SettingUpAaps/CompletingTheObjectives.md)
  - per i micro che non hanno ancora un driver

(config-builder-wrong-pump-data)=
### Messaggio: "Data is coming from different pump"

**AAPS** ricorda il micro a cui è connesso (tipo di micro e numero di serie). Se riceve dati da un altro micro, per esempio dopo che il tuo micro è stato sostituito da uno nuovo dello stesso modello, mostra questo messaggio e ignora i dati di quel micro:

![I dati arrivano da un micro differente](../images/Screen_DifferentPump.png)

Per usare il nuovo micro, cambia il driver del micro: seleziona **Micro virtuale**, conferma, poi seleziona di nuovo il tuo micro. Poi **AAPS** registra il micro a cui è connesso ora.

(Config-Builder-sensitivity-detection)=

## Rilevamento sensibilità

![Configurazione > Rilevamento sensibilità](../images/v4/Configuration/configuration_sensitivity_detection.png)

Seleziona il tipo di rilevamento della sensibilità. Per più dettagli sui diversi tipi, [leggi qui](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). Analizza i dati storici in tempo reale e fa degli aggiustamenti se nota che reagisci all'insulina in modo più sensibile (o, al contrario, più resistente) del solito. Altri dettagli su come viene calcolato il rapporto di sensibilità si trovano in [Funzioni principali di AAPS > Autosens](#Open-APS-features-autosens).

Puoi vedere la tua sensibilità nella schermata principale in un [grafico aggiuntivo](#AapsScreens-section-g-additional-graphs), selezionando SENS% e guardando la linea bianca. Nota: devi essere all'[Obiettivo 8](#objectives-objective8) perché il rilevamento della sensibilità/[Autosens](#Open-APS-features-autosens) possa correggere in automatico la quantità di insulina erogata. Prima di arrivare a quell'obiettivo, la percentuale Autosens / la linea nel grafico viene mostrata solo come informazione.

### Impostazioni assorbimento
**AAPS** has two settings for the minimum carb impact, each with its own default: **SMB min 5m carbs impact** (default 8) is used with **Sensitivity Oref1**, and **AMA min 5m carbs impact** (default 3) with the other sensitivity plugins. You do not need to change anything by hand when you change the sensitivity plugin or the algorithm. See [min_5m_carbimpact](#Preferences-min_5m_carbimpact). Il valore è usato solo quando mancano letture del **CGM** o quando l'attività fisica "consuma" tutto l'aumento della glicemia che altrimenti porterebbe **AAPS** a ridurre i COB. Nei momenti in cui l'[assorbimento dei carboidrati](../DailyLifeWithAaps/CobCalculation.md) non può essere calcolato in modo dinamico in base alle reazioni della tua glicemia, applica ai tuoi carboidrati una riduzione predefinita. In pratica è una misura di sicurezza.

(Config-Builder-aps)=
## APS

![Configurazione > APS](../images/v4/Configuration/configuration_aps.png)

Seleziona l'algoritmo APS che vuoi usare per gli aggiustamenti della terapia. Puoi vedere i dettagli attivi dell'algoritmo scelto con **Apri plugin**.
- OpenAPS AMA
  - Advanced Meal Assist: un algoritmo più vecchio, non più consigliato.
  - In parole semplici, il vantaggio è che dopo un bolo per il pasto il sistema può aumentare la basale più in fretta, SE inserisci i carboidrati in modo affidabile.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus: l'algoritmo più recente, consigliato a tutti gli utenti.
  - Al contrario di AMA, SMB non usa le velocità basali temporanee per controllare la glicemia, ma soprattutto piccoli **Super Micro Boli**.
  - Nota: è consigliato usare questo algoritmo fin dall'inizio, anche se gli SMB non saranno davvero erogati fino all'[Obiettivo 9](#objectives-objective9).
- [Auto ISF](#Open-APS-features-auto-isf)
  - Algoritmo sperimentale per utenti esperti. Compare nell'elenco solo dopo aver completato gli obiettivi.

If switching from AMA to SMB algorithm, you do not need to change _min_5m_carbimpact_ by hand: the SMB setting is a separate one, with its own default of **8**. You find it in [Settings → Absorption settings](#Preferences-min_5m_carbimpact).

## Loop

Questo modulo non può essere disattivato perché è una parte centrale di **AAPS**.

![Configurazione > Loop](../images/v4/Configuration/configuration_loop.png)

## Vincoli

![Configurazione > Vincoli](../images/v4/Configuration/configuration_constraints.png)

### Obiettivi

**AAPS** ha un programma di apprendimento (una serie di obiettivi) che devi completare passo dopo passo. Serve a guidarti in sicurezza nella configurazione di un sistema a loop chiuso.

Vedi la pagina [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md) per altre informazioni.

## Comunicazione

In questa categoria (chiamata **Sincronizzazione** in **AAPS** v3) scegli se e dove vuoi che **AAPS** invii i tuoi dati.

![Configurazione > Comunicazione](../images/v4/Configuration/configuration_communication.png)

Scorri in basso per vedere il resto dell'elenco:

![Configurazione > Comunicazione, continua](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

Può essere usato come [server di report](../SettingUpAaps/SettingUpTheReportingServer.md) e/o per il [monitoraggio remoto](../RemoteFeatures/RemoteMonitoring.md) e il [controllo remoto](../RemoteFeatures/RemoteControl.md).

Vedi [Sincronizzazione con il server di report](#SetupWizard-synchronization-with-the-reporting-server-and-more) per configurare la sincronizzazione con NSClientV3.

### Tidepool

Può essere usato come [server di report](../SettingUpAaps/SettingUpTheReportingServer.md).

Vedi [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

Serve a **inviare** dati, come i valori della glicemia e i trattamenti, a xDrip+ sullo stesso telefono. Nelle sue impostazioni c'è anche **Invia lo status a xDrip+**, una riga di stato con IOB e COB che xDrip+ e alcune app companion per orologi mostrano.

### Open Humans

Vedi [Open Humans](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Smartwatch
Controlla e gestisci **AAPS** da un orologio Wear OS. La configurazione dell'orologio è spiegata in [Smartwatch Wear OS](../WearOS/WearOsSmartwatch.md). Dopo aver attivato il plugin, scegli le sue opzioni in [Impostazioni > Smartwatch](#preferences-wear). L'uso dell'orologio è spiegato in [Usare AAPS con il tuo smartwatch Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### App companion esterne

Trasmette i dati di stato di **AAPS** sul telefono, così le altre app installate possono mostrarli, per esempio app companion per orologi o widget. La trasmissione include glicemia e andamento, IOB, COB, basale e basale temporanea, nome del profilo, stato del loop, batteria del telefono e del micro, livello del serbatoio e avanzamento del bolo. Attivalo solo se un'app companion che usi richiede questi dati.

Le app che leggono questa trasmissione sono [WatchDrip+](https://bigdigital.home.blog/) (orologi Xiaomi e Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (complicazioni e widget per Wear OS, e Android Auto tramite GlucoDataAuto) e l'app G-Watch. La loro configurazione è descritta in [Smartwatch e AAPS](#watches-external-companion-apps). Alcune usano anche **Invia lo status a xDrip+** del plugin **xDrip** qui sopra, per una riga di stato con IOB e COB.

Nelle versioni precedenti questo plugin si chiamava **Samsung Tizen**, dall'[app G-Watch per orologi Samsung Tizen](#Watchfaces-tizen) per cui era stato creato all'inizio.

### Garmin

Connessione a un dispositivo Garmin (Fenix, Edge...)
## Trattamenti
Apri il **menu** (☰) e seleziona [Cronologia trattamenti](#aaps-screens-treatments) per vedere i trattamenti registrati. Se vuoi modificare o cancellare una voce (per es. hai mangiato meno carboidrati del previsto), seleziona 'Rimuovi' e inserisci il nuovo valore (cambia l'ora se serve) tramite **Trattamenti → CHO** nella barra di navigazione in basso (vedi [CHO](#screens-bolus-carbs)).

## Generale

In **AAPS** 4 la categoria **Generale** di **Configurazione** contiene solo **Autotune**. Le altre funzioni descritte qui sotto sono sempre disponibili e non serve più attivarle qui; ogni paragrafo indica dove trovarle.

![Configurazione > Generale](../images/v4/Configuration/configuration_general.png)

### Panoramica

La [schermata principale](#AapsScreens-the-homescreen) di **AAPS** non è più un plugin e non ha impostazioni proprie in **Configurazione**. Le opzioni che prima erano qui si trovano in **Impostazioni** (icona dell'ingranaggio): [Mostra le note nelle finestre di dialogo](#Preferences-show-notes-field-in-treatments-dialogs), [Indicatori di stato](#Preferences-status-lights) e la [Percentuale bolo](#Preferences-deliver-this-part-of-bolus-wizard-result) usata dal calcolatore. L'opzione super bolo di **AAPS** 3.x [non è disponibile come impostazione](#Preferences-advanced-settings-overview) in **AAPS** 4.

(Config-Builder-actions)=
### Azioni

La scheda Azioni di **AAPS** 3.x non esiste più. I suoi pulsanti ora sono nel pannello **Gestisci**: vedi [Dov'è finita la scheda Azioni?](#screens-action-tab).

### Automazione

**Gestisci → Automazione** ti permette di gestire le tue [Automazioni](../DailyLifeWithAaps/Automations.md), a partire dall'[Obiettivo 10](#objectives-objective10).

(Config-Builder-sms-communicator)=
### Comunicazioni SMS
Permette a chi si prende cura di te di controllare a distanza alcune funzioni di **AAPS** tramite SMS; vedi [Comandi SMS](../RemoteFeatures/SMSCommands.md) per altre informazioni sulla configurazione.

### Cibo
**Gestisci → Cibo** mostra i cibi preimpostati definiti nel database degli alimenti di Nightscout; vedi il [Readme di Nightscout](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods) per altre informazioni sulla configurazione.

Nota: le voci non possono essere usate nel calcolatore di **AAPS**. (Solo visualizzazione)

(Config-Builder-autotune)=
### Autotune

Puoi attivare Autotune, vedi [qui](../AdvancedOptions/Autotune.md).

### Manutenzione

Apri il **menu** (☰) e seleziona **Manutenzione** per esportare / importare le impostazioni e gestire i file di log.

![Schermata Manutenzione, file di log](../images/screens/maintenance.png)

![Schermata Manutenzione, gestione dei file](../images/screens/maintenance_2.png)

![Schermata Manutenzione, gestione del database](../images/screens/maintenance_3.png)

### Configurazione (Config Builder)

Ora si chiama **Configurazione**: è questa pagina.