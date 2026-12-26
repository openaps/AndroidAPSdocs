(Open-APS-features-DynamicISF)=
# ISF Dinamico (DynISF)

Finora, con **AMA** e **SMB**, l'**ISF** era definito nel **Profilo** ed era statico per ogni periodo definito della giornata. Ma in realtà l'**ISF** di una persona non è così statico e cambia con il livello di **glicemia**: con una glicemia alta serve più insulina per abbassare la **glicemia** di 50 mg/dL / 3 mmol/L che con una **glicemia** più bassa. [Autosens](#Open-APS-features-autosens) è stato il primo algoritmo che ha provato ad affrontare il problema, modificando l'**ISF** fuori dai pasti.

**ISF Dinamico** (detto anche **DynISF**) ha lo stesso scopo ma è più avanzato, perché si può usare in qualsiasi momento. È consigliato solo agli utenti esperti, che padroneggiano bene i controlli e il monitoraggio di **AAPS**. Prima di provarlo, leggi qui sotto [Cosa considerare prima di attivare ISF Dinamico](#dyn-isf-things-to-consider-when-activating-dynamicisf).

```{admonition} CAUTION - Automations or Profile Percentage change
:class: warning

Le **Automazioni** vanno sempre usate con cautela. Questo vale in particolare con **ISF Dinamico**.

Quando usi **ISF Dinamico**, disattiva ogni regola di **Automazione** che cambia temporaneamente il **Profilo**: farebbe diventare **ISF Dinamico** troppo aggressivo nei boli di correzione e causerebbe ipoglicemia. Questo è esattamente lo scopo di **ISF Dinamico**, quindi non serve dire ad **AAPS**, con un'Automazione, di dare insulina in più quando la **glicemia** è alta.

```

Per usare **ISF Dinamico**, il database di **AAPS** richiede almeno 7 giorni di dati **AAPS** dell'utente.

## Cosa fa l'ISF Dinamico?

**ISF Dinamico** adatta in modo dinamico il fattore di sensibilità all'insulina (**ISF**) in base a:

- Dose totale giornaliera di insulina (**TDD**);
- valori attuali e previsti della glicemia.

Quando usi l'**ISF Dinamico**, i valori di **ISF** inseriti nel **Profilo** non vengono più usati, tranne come riserva se nel database di **AAPS** non ci sono abbastanza dati TDD (*cioè* dopo una nuova installazione dell'app).

**SMB/AMA**: esempio di **Profilo** con **ISF** statico, impostato dall'utente e usato da **SMB** e **AMA**.

![ISF statico](../images/DynamicISF/profile_viewer_isf.png)

**ISF Dinamico**: esempio di **ISF** che cambia secondo quanto stabilito da **ISF Dinamico**.

![ISF dinamico](../images/DynamicISF/DynISF2.png)

La parte cerchiata in rosso mostra: `profile ISF` -> `ISF as calculated by DynISF`. <br/> Premendo su questa sezione si apre una finestra con informazioni aggiuntive, come l'**ISF** usato per il calcolatore e per l'assorbimento dei carboidrati (vedi sotto [Altri usi dell'ISF](#dynisf-other-usages-of-isf)).

Il valore di **DynISF** si può mostrare anche in un grafico: premi **Aggiungi grafico** sotto i grafici nella schermata principale e seleziona **VSENS** (sensibilità variabile). Compare come linea bianca (in basso nell'immagine qui sopra).

## Come viene calcolato l'ISF Dinamico?

**ISF Dinamico** usa il modello di Chris Wilson per determinare l'**ISF**, al posto del valore statico di **ISF** impostato nel **Profilo**. Una spiegazione dettagliata è qui: [Chris Wilson on Insulin Sensitivity (Correction Factor) with Loop and Learn, 2/6/2022](https://www.youtube.com/watch?v=oL49FhOts3c) (video in inglese).

L'equazione implementata per **ISF Dinamico** è: `ISF = 1800 / ((TDD * DynISF Adjust Factor) * Ln (( current BG / insulin divisor) + 1 ))`

Le variabili usate in questa equazione sono spiegate qui sotto.<br/> Nota: `Ln` indica il logaritmo naturale, una funzione matematica.

L'implementazione usa l'equazione qui sopra per calcolare l'**ISF** attuale e nelle [previsioni oref1 per **IOB**, **ZT** (zero-temping) e **UAM**](#aaps-screens-prediction-lines). Viene usata anche per i **COB** e nel Calcolatore (vedi sotto [Altri usi dell'ISF](#dynisf-other-usages-of-isf)).

### TDD (Dose totale giornaliera)
La TDD userà una combinazione dei valori seguenti:
1.  **TDD** media di 7 giorni;
2.  la **TDD** del giorno precedente;
3.  una media ponderata dell'insulina usata nelle ultime otto (8) ore, estrapolata a 24 ore.

La **TDD** usata nell'equazione qui sopra pesa per un terzo ciascuno dei valori elencati.

### Fattore di regolazione dell'ISF Dinamico

Si imposta nelle **Impostazioni** e serve a rendere **ISF Dinamico** più o meno aggressivo. Vedi sotto la sezione [Preferenze](#dyn-isf-preferences).

### Divisore dell'insulina
Il divisore dell'insulina dipende dal picco dell'insulina usata ed è inversamente proporzionale al tempo di picco. Per Lyumjev questo valore è 75, per Fiasp 65 e per l'insulina rapida normale 55.

### ISF basato sulla glicemia prevista per le decisioni di dosaggio

La sensibilità dinamica viene calcolata con il valore della **glicemia attuale** e mostrata in **AAPS** come il tuo ISF attuale. Ma per i calcoli di dosaggio l'algoritmo oref1 calcola e usa invece l'**ISF futuro**.

Questo serve a evitare di dare troppa insulina quando la **glicemia** è bassa o si prevede che scenda.

L'**ISF futuro** usa la stessa formula descritta sopra, ma può usare la **glicemia minima prevista** invece della **glicemia attuale**. La **glicemia minima prevista**, [come calcolata in oref1](#aaps-screens-how-predictions-become-a-dosing-decision), è il valore minimo che si prevede raggiunga la tua glicemia in tutto l'arco delle previsioni.

* Se la **glicemia** attuale è sopra il target<br/> **e** se i livelli di **glicemia** sono stabili, entro +/- 3 mg/dl:<br/>nella formula si usa questa glicemia: `average(minimum predicted BG, current BG)`.
* Se la **glicemia** finale prevista è sopra il target e i livelli di glucosio salgono,<br/> **oppure** se la **glicemia** finale prevista è sopra la **glicemia** attuale:<br/>nella formula si usa questa glicemia: `current BG`.
* In tutti gli altri casi:<br/>nella formula si usa questa glicemia: `minimum predicted BG`.

Per una spiegazione semplificata, guarda lo screenshot qui sotto, che illustra la situazione descritta sopra. I punti arancioni usano la **glicemia prevista**, i punti viola usano la **media (glicemia prevista, glicemia attuale)** e i punti blu usano la **glicemia attuale**.

![DynISF_BGValue.png](../images/DynamicISF/DynISF_BGValue.png)

(dynisf-other-usages-of-isf)=
## Altri usi dell'ISF

### ISF e assorbimento dei COB

Come descritto nella pagina [Calcolo COB](../DailyLifeWithAaps/CobCalculation.md), di solito l'assorbimento dei COB si calcola con questa formula:   
`absorbed_carbs = deviation * ic / isf`  
Con **ISF Dinamico**, l'**ISF** usato qui è la media dei valori di ISF Dinamico delle ultime 24 ore.

### ISF nel Calcolatore

Quando usi il [Calcolatore](#aaps-screens-bolus-wizard), l'**ISF** serve ad aggiungere una correzione se la **glicemia** è sopra il target.

Con **ISF Dinamico**, l'**ISF** usato qui è la media dei valori di ISF Dinamico delle ultime 24 ore.

(dyn-isf-preferences)=
## Impostazioni

Per attivarlo, seleziona **Usa sensibilità dinamica** in [Impostazioni > OpenAPS SMB](#Preferences-openaps-smb-settings). Le nuove impostazioni diventano disponibili una volta selezionate.

![Impostazioni di ISF Dinamico](../images/preferences/settings_dynamic_isf.png)

(dyn-isf-adjustment-factor)=
### Fattore di regolazione per ISF Dinamico (%)
**ISF Dinamico** funziona con un'unica regola che dovrebbe valere per tutti, e che implica che persone con la stessa **TDD** abbiano la stessa sensibilità. Poiché ogni persona ha la propria sensibilità, il **Fattore di regolazione** permette di definire se sei più o meno sensibile all'insulina della persona "standard".

Il **Fattore di regolazione** è un valore tra 1% e 300%. Agisce da moltiplicatore sul valore della **TDD**.

* Aumentare questo valore sopra il 100 % rende **DynISF** più aggressivo: i valori di **ISF** diventano *più piccoli* (_cioè_ serve più insulina per abbassare di poco la **glicemia**).
* Abbassare questo valore sotto il 100% rende **DynISF** meno aggressivo: i valori di **ISF** diventano più grandi (_cioè_ serve meno insulina per abbassare di poco la **glicemia**).

Il **Fattore di regolazione** cambia anche quando attivi un [**Cambio profilo** con percentuale](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Una **Percentuale del profilo** più bassa abbassa il **Fattore di regolazione**, e viceversa con una **Percentuale del profilo** più alta.

Per esempio, se il tuo **Fattore di regolazione** è 80% e attivi un **Cambio profilo** all'80%, il **Fattore di regolazione** risultante sarà `0.8*0.8=0.64`.

Quindi, con **DynISF**, puoi usare la **Percentuale del profilo** per regolare a mano e temporaneamente la tua sensibilità. Può essere utile per l'attività fisica (percentuale più bassa), la malattia (percentuale più alta) e simili.

### Soglia LGS

Valore di **glicemia** sotto il quale l'insulina viene sospesa (sospensione per glicemia bassa). Il valore predefinito usa il modello di target standard. Puoi impostare questo valore tra 60 mg/dL (3,3 mmol/L) e 100 mg/dL (5,5 mmol/L). Con valori sotto 65/3,6 si usa il modello predefinito.

### DynamicISF regola la sensibilità

Con ISF Dinamico, l'**ISF** è sempre calcolato in modo dinamico dal **TDD** e dalla glicemia attuale, che questa impostazione sia attiva o no.

Questa impostazione (*"Regola i calcoli di sensibilità quando si utilizza DynamicISF"*) sostituisce Autosens solo per la basale e il target. Usa il rapporto tra il **TDD** delle ultime 24 ore e il **TDD** medio di 7 giorni per aumentare o ridurre la velocità basale, nello stesso modo di Autosens. Se le opzioni per regolare il target con la sensibilità sono attive, questo rapporto regola anche il target.

Il rapporto non viene applicato all'**ISF**, perché la formula di ISF Dinamico usa già il **TDD**. Applicarlo di nuovo conterebbe due volte la stessa variazione di sensibilità.

Quando questa impostazione è disattivata, né la basale né il target vengono regolati in base alla sensibilità. Autosens resta disattivato finché ISF Dinamico è attivo.

Se nelle ultime 24 ore non è stata erogata insulina (per esempio, il micro era spento o con una basale temporanea a zero per un giorno intero), il **TDD** delle 24 ore è 0. In questo caso non viene fatta nessuna regolazione e il loop continua a funzionare.

```{admonition} High-carb days
:class: note
Un giorno con più carboidrati del solito aumenta il **TDD** delle 24 ore. Il rapporto lo interpreta come resistenza e aumenta la basale, anche se la tua sensibilità in realtà non è cambiata.
```

(dyn-isf-things-to-consider-when-activating-dynamicisf)=
## Cosa considerare prima di attivare ISF Dinamico

* **ISF Dinamico** è consigliato solo agli utenti esperti, che padroneggiano bene i controlli e il monitoraggio di **AAPS**. L'ideale è aver raggiunto un buon controllo con **SMB** prima di passare a **ISF Dinamico**.
* Come detto sopra, disattiva tutte le [**Automazioni**](../DailyLifeWithAaps/Automations.md) che attivano una **Percentuale del profilo** in base alla **glicemia**: sarebbero troppo aggressive e potrebbero erogare troppa insulina! Questo è già parte dell'algoritmo di **ISF Dinamico**.
* La [Percentuale del profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) viene considerata nel calcolo di ISF Dinamico (vedi sopra il [Fattore di regolazione dell'ISF Dinamico](#dyn-isf-adjustment-factor)). Usare a lungo una **Percentuale del profilo** diversa dal 100% è una cattiva pratica. Se ritieni che il tuo **Profilo** sia cambiato, crea un nuovo **Profilo** con i valori aggiornati, al posto di replicare il **Profilo** con una percentuale specifica.
* **ISF Dinamico** potrebbe non funzionare per tutti. In particolare, potresti avere risultati inattesi in una di queste situazioni:
  * Stile di vita variabile (alimentazione o attività fisica irregolari)
  * TDD o sensibilità non costanti da un giorno all'altro.
* Non esiste una guida precisa per impostare il valore iniziale del **Fattore di regolazione**. Come punto di partenza, però: se i valori del tuo **Profilo** sono corretti, quando sei in target e la **glicemia** è stabile, il valore **DynISF** dovrebbe essere circa uguale a quello che avevi prima nel **Profilo**.<br/>Se vedi che **ISF Dinamico** è troppo aggressivo, abbassa il **Fattore di regolazione**, e viceversa.
* Anche se **DynISF** non usa affatto l'**ISF del Profilo**, se noti che la tua sensibilità è molto diversa da quella salvata prima nel **Profilo**, valuta di tenerlo aggiornato. Può essere utile se perdi i dati di **AAPS** (_per es._ nuovo telefono, nuova versione di **AAPS**…), perché l'**ISF del Profilo** verrà usato come ripiego per i 7 giorni successivi.