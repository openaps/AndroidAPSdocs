# Analizzare i tuoi dati

## Navigatore della cronologia di AAPS

**AAPS** conserva tutta la tua cronologia (**glicemia**, trattamenti, basale, target, **Cambio profilo**, …) in un database locale sul telefono. Questo database non fa parte dell'[esportazione delle impostazioni](../Maintenance/ExportImportSettings.md). Puoi consultarlo in **AAPS** stesso con il **Navigatore della cronologia** e la schermata **Statistiche** descritti più sotto. Per analisi e report a lungo termine, carica i tuoi dati su [Nightscout](../SettingUpAaps/Nightscout.md) o [Tidepool](../SettingUpAaps/Tidepool.md).

Puoi consultare la cronologia di **AAPS** nel **Navigatore della cronologia**: apri il **menu** (☰) e seleziona **Navigatore della cronologia**.

![Navigatore della cronologia](../images/v4/Screens/history_browser.png)

- Tocca la **scheda della data** per scegliere il giorno da consultare.
- I grafici si aprono ridotti, per mostrare **tutto il giorno selezionato**. Avvicina due dita sullo schermo per ingrandirne una parte.
- Usa le frecce **<** e **>** per spostarti di un giorno indietro o avanti, e **Adesso** per tornare al giorno corrente.
- I grafici mostrano gli stessi dati dei grafici della schermata principale (glicemia, trattamenti, basale, IOB, COB, attività, deviazioni...).

(reviewing-statistics)=
## Statistiche di AAPS

**AAPS** offre statistiche di monitoraggio di base.

La maggior parte dei valori fa riferimento alle [raccomandazioni](https://diabetesjournals.org/care/article/46/Supplement_1/S97/148053/6-Glycemic-Targets-Standards-of-Care-in-Diabetes) ADA 2023.

Per aprirle, apri il **menu** (☰) e seleziona **Statistiche**.

![Menu con Statistiche](../images/Maintenance/statistics.png)

La schermata **Statistiche** ha quattro schede: **Insulina**, **Tempo nell’intervallo**, **Glicemia** e **Ciclo**. Tocca una scheda, oppure scorri a sinistra o a destra per passare dall'una all'altra.

(reviewing-tdd)=
### Scheda Insulina: Dose totale giornaliera

La scheda **Dose totale giornaliera** mostra una riga per ogni giorno precedente (fino a una settimana) per cui **AAPS** ha dati sull'insulina, poi la loro **Media**, poi **Oggi** fino a ora. Subito dopo l'installazione di **AAPS** viene mostrato solo **Oggi**. Le colonne sono:

- **Basale**: solo la basale.
- **Bolo**: la somma dei boli dei trattamenti e degli SMB.
- **TDD totale**: la Dose totale giornaliera di insulina (**TDD**), cioè la somma di insulina bolo e basale erogata durante il giorno.
- **CHO**: i carboidrati dichiarati e i trattamenti CHO estesi.

La sezione **TDD** viene calcolata quando apri la pagina e richiede alcuni secondi. Tocca **Ricalcola** per calcolarla di nuovo.

![Statistiche: la scheda Insulina con la Dose totale giornaliera](../images/Maintenance/statistics2.png)

La **TDD** è la tua insulina bolo più basale al giorno. Alcuni medici usano - soprattutto per chi inizia con il micro - un rapporto basale-bolo di 50:50: la basale base totale (**TBB**, la somma delle tue velocità basali nelle 24 ore) dovrebbe quindi essere circa la metà della TDD. Altri preferiscono una TBB dal 32 % al 37 % della TDD.

Come la maggior parte delle regole pratiche, ha una validità reale limitata. Il tuo diabete può essere diverso!

### Scheda Tempo nell’intervallo

Tempo nell'intervallo (**TIR**): 70-180 mg/dL o 3,9-10 mmol/L.

Le informazioni sul **TIR** sono disponibili per 7 e 30 giorni, in base alla quantità di dati presenti nel database di **AAPS**.

Più sotto trovi le statistiche del Tempo in intervallo stretto (TITR) 70-140 mg/dL o 3,9-7,8 mmol/L (la schermata mostra questo intervallo come 70-141).

**Parla dei target con il tuo diabetologo**

Il tuo diabete può essere diverso. Qualsiasi target suggerito va discusso con il tuo endocrinologo o con il tuo team medico di riferimento. Se usate nel modo corretto, le statistiche di AAPS possono essere uno strumento efficace per seguire l'andamento della __glicemia__ e controllare i progressi.

![Statistiche](../images/Maintenance/statistics3.png)

Più sotto, la scheda **Dexcom TIR** mostra statistiche dettagliate del **TIR** degli ultimi 14 giorni.

**SD**: deviazione standard, un [indicatore](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3125941/) della variabilità della glicemia (più è alta, peggio è).

HbA1c: la stima dell'emoglobina glicata risultante, basata sulla media delle misurazioni del CGM. È un valore indicativo che può non coincidere con gli esami del sangue dell'HbA1c.

![Statistiche](../images/Maintenance/statistics4.png)

(reviewing-statistics-agp)=
### Scheda Glicemia: Profilo Glicemico Ambulatoriale (AGP)

Il **Profilo Glicemico Ambulatoriale** (**AGP**) mostra come si muove di solito la tua glicemia durante la giornata. Scegli il periodo con i pulsanti in alto: **Oggi**, **24h**, **7d**, **30d** o **90d**.

- **Il grafico**: un giorno da mezzanotte a mezzanotte. La linea è la **Mediana** (a quell'ora metà delle tue misurazioni era più bassa e metà più alta). Attorno ad essa, una fascia contiene la metà centrale delle tue misurazioni (**25–75%**) e una fascia più larga la maggior parte di esse (**10–90%**). Una fascia stretta significa che a quell'ora la tua glicemia è simile da un giorno all'altro. Le linee tratteggiate indicano il tuo **Limite BASSO**, 140 mg/dL (7,8 mmol/L) e il tuo **Limite ALTO**.
- **Panoramica glicemia**: il tempo passato nel tuo intervallo, nell'intervallo stretto (70–140 mg/dL o 3,9–7,8 mmol/L), sopra e sotto il tuo intervallo, poi la **Media** e la **Mediana** della glicemia. Il tuo intervallo è dato dal **Limite BASSO** e dal **Limite ALTO** impostati in [Intervallo di visualizzazione](#Preferences-range-for-visualization).
- **eA1c** e **GMI**: due stime dell'HbA1c calcolate dai valori del CGM, mostrate in % con lo stesso valore in mmol/mol sotto. Come l'HbA1c indicata sopra, possono non coincidere con gli esami del sangue dell'HbA1c.
- **SD** (deviazione standard) e **CV** (coefficiente di variazione): quanto varia la tua glicemia. Un valore più basso significa una glicemia più stabile.
- **Giorni**: quanti giorni di dati del CGM sono stati usati.

![Statistiche: la scheda Glicemia con il grafico AGP](../images/Maintenance/statistics_agp.png) ![Statistiche: Panoramica glicemia e parametri della glicemia](../images/Maintenance/statistics_agp2.png)

Sotto l'AGP, la scheda **Pentagono del glucosio (CGP)** disegna come pentagono cinque misure della tua glicemia degli ultimi 14 giorni. Un pentagono più piccolo significa un controllo glicemico migliore.

![Statistiche: il Pentagono glicemico](../images/Maintenance/statistics_cgp.png)

### Scheda Ciclo: Pattern ciclo TDD

Il **Pattern ciclo TDD** sovrappone i totali giornalieri di insulina in cicli di 28 giorni, per aiutarti a notare gli andamenti che si ripetono. Ogni ciclo è disegnato come una linea (**Cicli individuali**), insieme alla loro media.

- **TDD grezzo** / **TDD pulito**: scegli la dose totale giornaliera così come è stata erogata, oppure la TDD meno l'insulina per i carboidrati.
- **Scostamento ciclo**: sposta l'inizio del ciclo (da 0 a 27 giorni).

![Statistiche: la scheda Ciclo con il Pattern ciclo TDD](../images/Maintenance/statistics_cycle.png)

Servono almeno 56 giorni di dati (2 cicli). Con meno dati, la scheda mostra **Dati insufficienti (servono almeno 56 giorni per 2 cicli)**. Il pattern viene calcolato solo quando apri la scheda **Ciclo**, perché legge 168 giorni di dati.

(aaps-screens-treatments)=
## Cronologia trattamenti

Apri il **menu** (☰) nell'angolo in alto a sinistra della schermata principale e seleziona **Cronologia trattamenti**. In questa vista puoi vedere e modificare la cronologia dei trattamenti seguenti, ciascuno in una propria scheda (scorri la riga delle schede per vederle tutte):

* CHO e boli
* [Bolo esteso](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
* Basale temporanea
* [Target temporaneo](../DailyLifeWithAaps/TempTargets.md)
* [Cambio profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
* Careportale: note e voci del Careportale
* Modalità esecuzione: cronologia dello stato del loop
* Voce utente: altre note che non vengono inviate a Nightscout

Alla fine di ogni riga, piccole icone mostrano da dove arrivano i dati o dove sono stati inviati:
* Icona **Nightscout** (il logo di Nightscout): i dati arrivano da Nightscout o sono stati registrati su Nightscout
* Icona **Micro**: i dati arrivano dalla cronologia del micro (sono stati elaborati dal micro)
* Icona **cestino**: la voce è stata eliminata (viene mostrata solo quando visualizzi le voci eliminate con l'icona a forma di **occhio** in alto a destra)

(screens-bolus-carbs)=
### CHO e boli

![CHO e boli](../images/Maintenance/TreatmentsView1.png)

In questa scheda puoi vedere il registro dei boli e dei carboidrati. Ogni bolo (riga **1**) mostra l'IOB ancora attivo associato, accanto alla quantità di insulina. L'origine del bolo può essere:
* Pasto (inserito a mano con i pulsanti Insulina, Assistente Rapido o Calcolatore)
* SMB, quando si usa la funzione SMB

Le voci dei carboidrati (riga **2**) sono mostrate con la loro quantità in grammi.

Se hai usato il [Calcolatore](#aaps-screens-bolus-wizard) per calcolare la dose di insulina, puoi toccare il testo “Calc” sulla riga del bolo per vedere i dettagli di come è stato calcolato il bolo.

A seconda del micro usato, insulina e carboidrati possono essere mostrati in una sola riga, oppure in più righe: una per i dettagli del calcolo, una per i carboidrati e una per il bolo vero e proprio.

La Cronologia trattamenti può servire a correggere le voci di carboidrati errate (_per es._ se hai sovrastimato o sottostimato i carboidrati). Nota che non è possibile modificare una voce esistente: devi seguire questa procedura:

1. Controlla e annota i COB e l'IOB attuali nella schermata principale.
2. A seconda del micro, i carboidrati possono essere mostrati insieme all'insulina in una sola riga o come voce separata (per es. con Dana RS).
3. Rimuovi la voce con la quantità di carboidrati errata: tocca l'icona del cestino, seleziona le righe da rimuovere, poi tocca di nuovo l'icona del cestino per confermare.
4. Controlla che i carboidrati siano stati rimossi, guardando di nuovo i COB nella schermata principale.
5. Fai lo stesso per l'IOB, se c'è una sola riga che comprende carboidrati e insulina.

   → Se i carboidrati non vengono rimossi come previsto e ne aggiungi altri come spiegato qui (6.), i COB saranno troppo alti e questo potrebbe portare a un'erogazione di insulina troppo alta.

6. Inserisci di nuovo la quantità corretta di carboidrati (**Trattamenti → CHO** nella navigazione in basso, oppure un pulsante **CHO** di [QuickLaunch](#quicklaunch)) e assicurati di impostare l'ora corretta dell'evento.
7. Se c'è una sola riga che comprende carboidrati e insulina, devi aggiungere anche la quantità di insulina. Assicurati di impostare l'ora corretta dell'evento e, dopo aver confermato la nuova voce, controlla l'IOB nella schermata principale.

### Basale temporanea

![Basale temporanea](../images/Maintenance/TreatmentsView2.png)

Qui vengono mostrate le **basali temporanee** applicate dal loop. Quando una voce ha ancora un effetto sull'IOB, l'informazione è mostrata accanto alla velocità (riga **1**). Può essere:
* IOB positivo se la basale temporanea era più alta di quella impostata nel Profilo
* IOB negativo per una zero-temp (come nella riga **1**) o se la basale temporanea era più bassa di quella impostata nel Profilo

Eliminare le voci cambia solo i tuoi report in Nightscout e probabilmente altera il tuo IOB reale: non è consigliato.

A sinistra di una riga, una S rossa significa “Sospeso”: succede quando la basale al momento non viene erogata. È una situazione normale, per esempio durante il cambio del pod.

### Target temporaneo

![Target temporaneo](../images/Maintenance/TreatmentsView3.png)

Qui puoi vedere la cronologia dei target temporanei.

### Cambio profilo

![Cambio profilo](../images/Maintenance/TreatmentsView4.png)

Qui puoi vedere la cronologia dei cambi profilo. Per ogni cambio profilo puoi vedere più voci: la riga **1**, memorizzata sia in NS sia nella cronologia del micro, corrisponde al cambio vero e proprio. La riga **2**, memorizzata in Nightscout ma non nella cronologia del micro, corrisponde alla richiesta di cambio profilo fatta dall'utente.

Eliminare le voci influisce solo sui tuoi report in Nightscout e non cambierà mai il profilo attuale.

Puoi usare il pulsante **Clona** mostrato sulla riga **2** per fare una copia di un **Cambio profilo**. Per maggiori informazioni vedi [Il tuo Profilo AAPS > Gestisci i tuoi profili](#your-aaps-profile-clone-profile-switch).

### Careportal

![Careportal](../images/Maintenance/TreatmentsView5.png)

Questa scheda mostra tutte le note e le voci del Careportale registrate in Nightscout.

(AapsScreens-running-mode)= (aaps-screens-running-mode)=
### Modalità esecuzione

![Modalità esecuzione](../images/Maintenance/TreatmentsView6.png)

Questa scheda mostra la cronologia dei cambi dello [stato del loop](#AapsScreens-loop-status): aperto, chiuso, LGS, sospeso, disconnesso.

### Voce utente

![Voce utente](../images/screens/treatments_user_entry.png)

Questa scheda elenca le azioni fatte in **AAPS** dall'utente o da un'**Automazione** (cambi di modalità del loop, cambi profilo, trattamenti, esportazioni delle impostazioni...). Queste voci non vengono inviate a Nightscout.

------

## Qual è la differenza tra Nightscout e Tidepool?

Nightscout aiuta a conservare i dati di **AAPS** e offre molti [strumenti di report](https://nightscout.github.io/nightscout/reports/).

Tidepool invece permette di [consultare i propri dati](https://www.tidepool.org/viewing-your-data) e offre una [condivisione semplice con il tuo team diabetologico](https://www.tidepool.org/providers/how-it-works#tidepool-data-platform).