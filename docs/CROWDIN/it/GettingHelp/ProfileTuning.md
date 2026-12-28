(tweaking-the-aaps-profile)=
# Guida alla messa a punto del profilo

```{admonition} This is NOT a medical advice
:class: warning
Per supporto e consigli sulla gestione del tuo diabete, rivolgiti al tuo team di cura.</br>
Usa questa guida solo dopo aver [configurato correttamente il tuo **Profilo**](https://androidaps.readthedocs.io/en/latest/SettingUpAaps/YourAapsProfile.md) e aver completato tutti gli obiettivi di **AAPS**.
```

Questa guida spiega la logica dei risultati dell'algoritmo OpenAPS con un dato __Profilo__. Indica anche quali valori di **AAPS** si possono modificare quando si osservano certe situazioni o andamenti. I suggerimenti qui sotto sul test della basale possono essere diversi da quelli del tuo team di cura.

Usare il **closed loop** può rendere più facile il test della basale e può ridurre molto il rischio di ipoglicemia se la basale del tuo __Profilo__ è troppo forte.

## Modificare le impostazioni del profilo: come procedere

1. Assicurati di aver letto e capito le impostazioni e i consigli di __AAPS__ riportati qui sotto. Se non segui questi consigli, la regolazione può diventare problematica ed è meno probabile ottenere un __Profilo__ ben calibrato
2. Osserva e confronta con attenzione, **per diversi giorni**, cosa succede alla tua __glicemia__ e al tuo __IOB__.
3. Cerca gli andamenti di **AAPS** che si ripetono (quasi) ogni giorno alla stessa ora.
4. È importante farlo per diversi giorni. Usare i dati osservati in un solo giorno per decidere come modificare il __Profilo__ di solito dà risultati scarsi.
5. Solo dopo aver osservato un andamento che si ripete, per esempio alle 13 vedi un picco di __glicemia__ o un valore di __IOB__ negativo, comincia a fare piccole modifiche al tuo __Profilo__.
6. È importante fare una sola modifica alla volta. Per es.: aumenta la basale del 10% intorno alle 13.
7. Dopo ogni modifica, è importante controllare l'effetto su __glicemia__ e __IOB__ nei giorni successivi.
8. Ripeti questo ciclo: osserva, decidi, correggi di nuovo se serve

Non avere fretta, vai piano!

## Impostazioni e consigli durante la messa a punto della basale

- Fai tutte le prove con il [closed loop attivo](#AapsScreens-loop-status).
- **Disattiva (<u>OFF</u>) tutte le [automazioni](../DailyLifeWithAaps/Automations.md)**
- **Disattiva (<u>OFF</u>) [DynISF](#Open-APS-features-DynamicISF), [AutoISF](#Open-APS-features-auto-isf) e [AutoSens](#Open-APS-features-autosens)**, così non cercheranno di adattare il tuo profilo.
- Non fare azioni manuali (bolo manuale, Target Temporanei ecc.) durante le prove: lascia che il sistema usi solo le impostazioni del **Profilo**.
- Per i [grafici aggiuntivi](#AapsScreens-section-g-additional-graphs): nel grafico 1 usa Insulina attiva e Basale. Nel grafico 2 usa CHO attivi (e Variazione di sensibilità). Nel grafico 3 usa Deviazioni e Impatto sulla glicemia. Quando chiedi consiglio, includi sempre questi grafici negli screenshot.
- COB=0[*](#profiletuning-cob-zero)

Altre situazioni da evitare se possibile, perché influenzano i dati e possono portare a conclusioni sbagliate:
- Nessuna attività fisica.
- Nessuno stress.
- Nessuna malattia.
- Nessun clima estremo, con temperature molto alte o molto basse.
- Nessuna sessione del micro o del CGM andata male.
- Nessun carboidrato non dichiarato.

Tieni presente anche che:
- Se il tuo [profilo basale](#your-aaps-profile-basal-rates) è corretto, quando sei in target con COB=0[*](#profiletuning-cob-zero) e IOB=0, resti sempre in target qualunque sia il tuo **ISF** (l'**ISF** si usa solo quando sei sopra il tuo target di **glicemia**).
- Devi controllare l'**IOB** attuale e anche il grafico dell'**IOB**, per vedere come l'**IOB** è cambiato nelle ultime ore.

(profiletuning-cob-zero)=

***COB = 0**

Significa che il pasto è stato digerito e nel tuo corpo non ci sono più carboidrati.

**AAPS** potrebbe indicare [COB=0 anche se hai ancora carboidrati attivi](../DailyLifeWithAaps/CobCalculation.md).

(profiletuning-cob-zero-early)=

**I COB arrivano a 0 troppo presto**

Se i COB vanno a 0 mentre la tua glicemia sale ancora per il pasto, e vedi punti arancioni nel grafico dei COB, **AAPS** ha tolto i carboidrati con l'[assorbimento minimo dei carboidrati](#cob-calculation-oref1), più velocemente di quanto tu li abbia assorbiti.

- Controlla prima il tuo I:C e il tuo ISF: vedi [Perché l'algoritmo non rileva correttamente i COB?](#cob-calculation-why-not-detected).
- Per un pasto che viene assorbito lentamente, i [carboidrati estesi](../DailyLifeWithAaps/ExtendedCarbs.md) distribuiscono i carboidrati su più ore.
- Puoi abbassare **SMB impatto min CHO in 5m** (vedi [min_5m_carbimpact](#Preferences-min_5m_carbimpact)). Leggi prima l'avviso qui sotto.
- **Sensibilità AAPS** e **Sensibilità WeightedAverage** calcolano il minimo in base alla dimensione di ogni pasto. Ma solo **Sensibilità Oref1** rileva i pasti non dichiarati (UAM): vedi [Rilevamento sensibilità](../DailyLifeWithAaps/SensitivityDetectionAndCob.md).

```{admonition} Be careful when you change this value
:class: warning
- Un valore **troppo alto** porta i COB a zero troppo presto. Il loop allora dà meno insulina, e la tua glicemia può restare alta per un po' di tempo.
- Un valore **troppo basso** mantiene i COB per ore dopo che i carboidrati sono stati assorbiti. Il loop allora dà insulina per carboidrati che non ci sono più, e questo può causare ipoglicemia. Questo è il lato più pericoloso.

Cambia il valore a piccoli passi, e osserva i tuoi COB e la tua glicemia dopo i pasti per diversi giorni.
```

## Definizioni del [Profilo](../SettingUpAaps/YourAapsProfile.md)

Un **Profilo troppo forte** indica una combinazione di questi fattori:

- Il valore dell'[ISF](#your-aaps-profile-insulin-sensitivity-factor) è troppo piccolo.
- Il valore della [basale](#your-aaps-profile-basal-rates) è troppo grande.
- Il valore dell'[I:C](#your-aaps-profile-insulin-to-carbs-ratio) è troppo piccolo.

## Osservazioni sull'IOB

*Nota: nei report di Nightscout puoi usare anche il grafico IOB di Loopalyzer per vedere l'IOB su più giorni.*

Se dopo qualche giorno osservi questi andamenti, valuta le modifiche seguenti:

### IOB positivo

- La basale del **Profilo** potrebbe non essere abbastanza forte (anche per cose come cibo non dichiarato, malattia, cattivo assorbimento nel sito ecc.)

![IOB positivo](../images/troubleshooting/profiletuning/PositiveInsulin.png)

### IOB negativo

- Basale predefinita troppo forte.
- Può essere l'effetto di un esercizio o di un'attività fisica precedente.

![IOB negativo](../images/troubleshooting/profiletuning/NegativeInsulin.png)

- Pasto precedente: troppo bolo (che ha causato una basale temporanea a zero molto lunga)

![IOB negativo](../images/troubleshooting/profiletuning/NegativeInsulin2.png)

## Osservazioni sul target glicemico

### Glicemia sempre alta

- Il valore dell'__ISF__ è alto e non abbastanza forte (l'insulina calcolata è troppo debole)

![Glicemia sempre alta](../images/troubleshooting/profiletuning/StuckHigh.png)

- La basale del __Profilo__ potrebbe non essere abbastanza forte (gli **SMB** non hanno abbastanza "scorta di basale" da usare)
- Potrebbe essere intervenuto un limite di sicurezza ([MaxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)?) che limita l'insulina erogata. Controlla nella schermata del plugin **APS** (**Configurazione → APS → Apri plugin**); vedi [SMB](#Open-APS-features-super-micro-bolus-smb).
- Problema tecnico: assorbimento nel sito, set di infusione, ...

### Glicemia sempre bassa

- __ISF__ troppo forte: il valore va aumentato
- Basale del __Profilo__ troppo forte (soprattutto se anche l'IOB è negativo)

### Montagne russe (alti e bassi)

- **ISF** troppo forte? Vedi il tuo [Profilo AAPS](#your-aaps-profile-insulin-sensitivity-factor)

![Montagne russe](../images/troubleshooting/profiletuning/StrongISF.png)

## Osservazioni sulla glicemia dopo i pasti

### Salita rapida e glicemia che va alta

- Il cibo contiene carboidrati veloci (come il succo di frutta).
- Valuta di fare un pre-bolo, o un pre-bolo un po' più anticipato.
- Bolo (IC o % erogata) non abbastanza forte.

![Salita alta](../images/troubleshooting/profiletuning/FastRise.png)

### Salita rapida e poi glicemia che va bassa

- Valuta di fare un pre-bolo: il tuo **Profilo** potrebbe essere troppo aggressivo (sovra-correzione della salita)
- Bolo troppo forte.



## [Come calcolare il tuo I:C](#your-aaps-profile-insulin-to-carbs-ratio)

1. Prima di tutto, nel tuo **Profilo** servono le impostazioni di basale predefinite corrette.
2. Parti con la glicemia in target, meglio senza IOB negativo.
3. Annota l'insulina totale erogata in **Gestisci → Micro** (o nella cronologia del micro) e chiamala insulina iniziale. Misura con grande precisione una porzione nota di carboidrati e annota l'ora di inizio e l'IOB iniziale. Poi inserisci in **AAPS** i carboidrati e il bolo con il calcolatore (usando l'I:C attualmente configurato). Non dimenticare di mangiare i carboidrati ;)
4. Dopo alcune ore, quando COB=0[*](#profiletuning-cob-zero) e la glicemia è tornata in target, annota l'ora di fine e l'IOB finale. Controlla il totale dell'insulina erogata come prima e chiamalo insulina finale. *NOTA: l'intervallo di tempo NON è importante, purché sia più lungo della tua digestione*
5. Dalla differenza tra l'insulina iniziale e quella finale, sottrai o aggiungi la differenza IOB finale - IOB iniziale. Poi sottrai l'insulina basale calcolata dalle impostazioni del tuo **Profilo**.
6. Se la __glicemia__ è in target, ottieni l'insulina totale usata per "digerire" i tuoi carboidrati. Calcola il tuo **I:C**.

### Spiegazione dei calcoli dell'I:C

- Con un **Profilo** che ha la basale predefinita corretta, in qualsiasi intervallo di tempo dovresti restare in target e avere un IOB vicino a 0. Ricevi solo la basale del tuo **Profilo**.
- A questa aggiungi carboidrati e bolo. Aspetta che il corpo digerisca tutti i carboidrati e che la **glicemia** torni in target. L'insulina usata sarà la somma della basale e dell'insulina necessaria per i carboidrati. Calcola l'insulina usata per la basale (con il tuo **Profilo**): l'insulina in più è quella usata per digerire i carboidrati.
- Se l'intervallo di tempo è troppo breve, resteranno carboidrati non digeriti, quindi l'"insulina necessaria per i carboidrati" sarà sbagliata.
- Se l'intervallo di tempo è troppo lungo, non succede nulla di male. Userai tutti i carboidrati e riceverai più basale. Alla fine sottrarrai la basale dall'insulina totale usata, quindi un intervallo più lungo (con più basale) non influisce sul risultato.

Scritta in origine da @Robby (Discord) con consigli e trucchi per mettere a punto il **Profilo AAPS**, poi rivista e modificata dalla community (grazie!).
