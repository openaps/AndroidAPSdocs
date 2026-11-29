# Full Closed Loop

```{contents} In this page
:backlinks: entry
:depth: 2
```

Il vantaggio principale del Full Closed Loop **FCL** è che può imitare un pancreas artificiale e rendere più semplice la gestione quotidiana senza dover fare il bolo per i pasti.

Il **loop ibrido** ('HCL') si basa su un algoritmo, ma richiede comunque che l'utente eroghi manualmente i boli prima dei pasti. Di conseguenza, il loop può andare in una sospensione temporanea (basale zero temporanea) per evitare di erogare troppa insulina.

Nel **FCL** non servono più boli legati alla dimensione del pasto: lascia fare all'algoritmo!  **AAPS** può gestire i pasti senza che l'utente dia alcun bolo e senza inserire carboidrati, in una modalità chiamata "pasti non dichiarati" **('UAM')**. **UAM** permette ad **AAPS** di tollerare meglio i carboidrati inseriti in modo errato, perché è più aggressivo.

## Cosa aspettarsi?

Esistono molti studi pubblicati sui risultati favorevoli che il **FCL** può ottenere. Per approfondire, consulta quanto segue:

1) ![NationalLibraryOfMedicine](../images/Logo_of_U.S._National_Library_of_Medicine.png) ![PubMed](../images/US-NLM-PubMed-Logo.png) National Library of Medicine, PubMed [First Use of Open-Source Automated Insulin Delivery AndroidAPS in Full Closed-Loop Scenario: Pancreas4ALL Randomized Pilot Study](https://pubmed.ncbi.nlm.nih.gov/36826996/);

2) ![NationalLibraryOfMedicine](../images/Logo_of_U.S._National_Library_of_Medicine.png) ClinicalTrials.gov National Library of Medicine, Clinical Trial [Feasibility and Safety Study of the Automated Insulin Delivery Closed Loop System Pancreas4ALL (ASAP)](https://www.clinicaltrials.gov/study/NCT04835350?term=Feasibility%20and%20Safety%20Study%20of%20the%20Automated%20Insulin%20Delivery%20Closed%20Loop%20System%20Pancreas4ALL%20(ASAP)&rank=1)

Per avere successo con il **FCL** l'utente deve:

- verificare di soddisfare i **requisiti del FCL**;
- creare **Automazioni** adatte alle esigenze della propria gestione quotidiana; e
- mettere a punto e regolare le impostazioni di **AAPS** (soprattutto le **Automazioni**).


## Considerazioni generali sul perché passare (o non passare) da HCL a FCL

Il **FCL** non è per tutti:

- Alcuni utenti **FCL** raggiungono un TIR (70-180) intorno al 90% e una HbA1c sotto il 6%, ma altri utenti preferiscono un controllo più stretto. In particolare, ridurre i valori sopra i 140 mg/dL con diete a base di carboidrati rapidi richiede probabilmente un pre-bolo.
- La messa a punto di **AAPS** può essere impegnativa. Non è per chi si sente sopraffatto da AAPS.  Dovrai dedicare alcune settimane per regolare e mettere a punto il tuo **FCL**. Investire questo tempo può dare risultati migliori e un miglior controllo della **glicemia**.
- La gestione dei pasti può diventare più facile, ma l'attività fisica può restare difficile nel **FCL**. La maggior parte di noi preferisce limitare gli spuntini sportivi per controllare il peso.
- Restano difficoltà nel creare un **FCL** per i bambini (ne parliamo sotto).


## Loop ibrido ben tarato

È consigliabile creare prima un **HCL** ben tarato, prima di pensare al passaggio al **FCL**.  Il successo con il **FCL** richiede una messa a punto molto personale delle tue impostazioni, in modo che **AAPS** possa dare l'insulina imitando da vicino il TUO loop ibrido che funziona bene.

Il **FCL** richiede che l'utente crei e metta a punto le sue **Automazioni**. Prima di iniziare con il **FCL**, però, l'utente deve conoscere bene le proprie esigenze di insulina. Gli errori possono essere nascosti da altri errori contrari. Questo può rendere instabile il sistema **FCL** e difficile da correggere in seguito. Con il tuo FCL puoi aspettarti un %TIR paragonabile a quello che vedi oggi con il tuo **HCL**.

**Il FCL è una configurazione fai-da-te di Automazioni stabilite dall'utente, analizzando i propri dati sia del loop ibrido che funziona bene sia delle prime esperienze con il FCL, mentre metti a punto le tue impostazioni.**

## Insulina rapida (Lyumjev, Fiasp)

Il **FCL** richiede un'insulina rapida.  Così, all'inizio del rialzo della **glicemia** legato al pasto, il **FCL** riesce a tenere la **glicemia** nel range (secondo la definizione comune, sotto 180 mg/dL (10 mmol/L)).

Uno studio basato su un modello (dettagli: vedi LINK FullLoop V2/March2023, sezione 2.2) può mostrare in termini quantitativi che le *insuline più rapide*

Fonte:

![IEEEControlSystemsMagazine](../images/IEEE_Control_Systems_Society_Logo_RGB.jpg) ![ResearchGate](../images/researchgate-logo-white.svg)



IEEE Control Systems Magazine, ResearchGate [The Artificial Pancreas and Meal Control: An Overview of Postprandial Glucose Regulation in Type 1 Diabetes](https://www.researchgate.net/publication/322866519_The_Artificial_Pancreas_and_Meal_Control_An_Overview_of_Postprandial_Glucose_Regulation_in_Type_1_Diabetes);

- porterà a picchi di **glicemia** molto più bassi rispetto alle insuline più lente;
- tollerare un primo bolo del pasto ritardato di un paio di minuti senza picchi troppo alti; e
- ridurre al minimo l'effetto sul picco della **glicemia** dovuto a carichi di carboidrati diversi (pasti di dimensioni diverse).

È improbabile che il **FCL** funzioni bene con insuline diverse da Lyumjev o Fiasp, a meno che l'utente segua una dieta con carboidrati da moderati a bassi.

Tuttavia, Fiasp o Lyumjev possono causare frequenti occlusioni del micro, anche dopo aver ottimizzato aspetti come la lunghezza dell'ago. È importante tenere d'occhio da quanto tempo hai la cannula o il pod. Molti utenti trovano che 48 ore sia il limite di efficacia dell'insulina, oltre il quale la cannula o il pod smettono di funzionare.

## Prerequisiti

Servono valori di **glicemia** e una connessione Bluetooth stabile, perché **AAPS** possa funzionare al meglio senza perdere tempo prezioso. Il **FCL** richiede un sistema tecnicamente stabile 24 ore su 24, 7 giorni su 7:

- le **prestazioni del tuo CGM**. Il tuo CGM non deve produrre valori di **glicemia** instabili, che il **FCL** potrebbe interpretare male come segno dell'inizio di un pasto. Allo stesso modo, le calibrazioni del **CGM** possono produrre risultati instabili.
- come e dove viene fatto lo smoothing del **CGM** e cosa può significare per la tua messa a punto. In particolare come viene definito il delta e il fatto che AAPS lo riconosca come segno dell'inizio di un pasto.
- Stabilità del Bluetooth per il micro e il CGM;
- evitare (o almeno riconoscere presto) le occlusioni del micro;
- il flusso dei dati, le app usate sul tuo telefono e le differenze tra i giorni di utilizzo del sensore;
- tenere tutti i componenti di **AAPS** ben carichi e avere a portata di mano i materiali di ricambio; e
- cambiare la cannula (o il pod) sempre abbastanza presto da ridurre il rischio di occlusione;

Quanto sopra varia in base ai componenti del tuo sistema **AAPS** e al tuo stile di vita.

## Limiti legati ai pasti

- Impostare un **FCL** può essere più facile per chi ha una dieta senza alimenti che agiscono molto in fretta sulla **glicemia** e schemi di pasti che non cambiano molto da un giorno all'altro. Questo non significa necessariamente pochi carboidrati.

- Una dieta ricca di grassi o proteine, o una digestione lenta/gastroparesi, rende le cose più facili e non più difficili per il **FCL**, perché i carboidrati tardivi coprono bene le inevitabili "code" di azione tardiva del bolo necessario intorno al picco.

### Indice glicemico ed effetto sulla glicemia

La difficoltà per la modalità **UAM** cresce con l'aumentare dell'effetto sulla glicemia ('Effect on Blood Glucose', 'EBG')

- Parti con moderazione/pochi carboidrati e metti a punto le impostazioni del tuo **Profilo**. Solo dopo "prova" i pasti con **EBG** alto.
- Valuta un bolo iniziale < 50% se mangi alimenti con **EBG** molto alto.

1) **Nessun EBG**: ad es. carne fresca, pesce, uova, pancetta, oli, formaggio. 2) **EBG basso**: ad es. verdura fresca e frutti di bosco, funghi, noci e frutta secca, latte, yogurt, ricotta. 3) **EBG moderato**: ad es. pane/pasta integrali, patate, riso selvatico, avena, frutta secca essiccata. 4) **EBG alto**: ad es. pane di frumento, baguette, pane tostato, waffle, biscotti, purè di patate, pasta, riso. 5) **EBG molto alto**: ad es. zucchero, bevande dolci, succhi di frutta, cornflakes, caramelle, dolciumi, patatine, bastoncini di pretzel salati.

![Indice glicemico ed effetto sulla glicemia](../images/fullClosedLoop01.png)

I pasti più difficili per il **FCL** sono quelli fatti solo di alimenti con **EBG** molto alto e alto (vedi il rosso nell'immagine): non solo la **glicemia** sale in fretta, ma c'è anche poca componente di grassi/proteine/fibre che bilanci l'inevitabile "coda" di azione dell'insulina, che arriverebbe cercando di controllare prima la glicemia alta.

Il consumo irregolare di spuntini e bevande dolci ricchi di carboidrati a rapido assorbimento è un problema per il **FCL**.


## Prepararsi all'attività fisica/sport

Quando fai attività fisica o sei attivo, con un micro o un loop ibrido si consiglia di ridurre la **IOB** prima dell'attività.

Con il **FCL**, l'algoritmo è tarato per riconoscere **UAM** e dare automaticamente insulina contro i rialzi della **glicemia**.  Un **Target Temporaneo** alto e una **Percentuale profilo** più bassa (già attivi all'incirca all'inizio del pasto) vanno impostati con largo anticipo prima di ogni attività.

Livelli di attività insoliti o irregolari creano difficoltà al **FCL**. Per l'attività fisica serve pianificare in anticipo (soprattutto se vuoi ridurre il bisogno di carboidrati o spuntini di soccorso durante un'ipoglicemia da sport). Dopo una giornata attiva si consiglia di impostare per la notte una **Percentuale profilo** più bassa, dopo che la cena è stata digerita del tutto: imposta nelle **Automazioni** un target di **BG** elevato (>100 mg/dL), con **Abilita SMB con target temporanei "alti"** disattivato nelle **Impostazioni** di **AAPS**.

## Ostacoli per i bambini

Il **FCL** può presentare difficoltà in più per i bambini, tra cui:

- Lyumjev o Fiasp potrebbero non essere disponibili o ben tollerate.
- La basale oraria può essere molto bassa e dare una base scarsa per **SMB** grandi.
- L'alimentazione può essere ricca di componenti dolci. Con il tipico basso volume di sangue di un corpo piccolo, c'è una forte tendenza a picchi molto alti di **glicemia**.
- Gli ormoni della crescita e i marcati cambiamenti di sensibilità all'insulina rendono difficile mantenere il **FCL** tarato con precisione.


## Abilitare gli SMB potenziati: sicurezza

Nel **HCL** sono previste restrizioni di sicurezza sulle dimensioni dei boli che il loop può dare automaticamente.

Chi usa il **FCL** non deve più dare un bolo consistente all'inizio del pasto. Questo significa che i limiti di dimensione degli **SMB** devono essere ampliati, per rendere il loop capace di erogare **SMB** abbastanza grandi.

Se usi **AAPS** nella versione Master, si consiglia di impostare le **Impostazioni** di **AAPS** con la dimensione massima consentita degli **SMB**, così che il **FCL** possa dare (maxUAMSMBBasalMinutes=120, cioè 2 ore di basale a quell'ora del giorno).

Se la tua basale è molto bassa, i limiti **SMB** che ne risultano potrebbero essere troppo bassi per permettere un controllo sufficiente dei rialzi postprandiali della **glicemia**. Una possibile soluzione è evitare le diete che causano forti picchi di **glicemia**. L'algoritmo [Auto ISF](#Open-APS-features-auto-isf) (disponibile solo in una build dev con modalità engineering) ha un'impostazione **Estensione range SMB massima** che amplia di un fattore >1 il massimo standard di 2 ore di basale e ti permette di alzare il **Ratio di erogazione SMB** predefinito del 50%.

**Segui le istruzioni per far sì che AAPS imiti il tuo bolo con un paio di SMB**.

Controlla ogni tanto la schermata del plugin **APS** (**Configurazione → APS → Apri plugin**) per vedere se i tuoi **SMB** possono essere abbastanza grandi da erogare l'insulina che serve al loop intorno all'inizio dei pasti.

Altrimenti, i tuoi sforzi di messa a punto a volte non porteranno a nulla!


```{admonition} Boosting **ISF** can become dangerous
:class: danger

Osserva e analizza con attenzione le dimensioni degli **SMB** subito dopo l'inizio del pasto. Procedi per passi e non modificare più di 1 o 2 parametri alla volta.

Le impostazioni di **AAPS** devono essere configurate abbastanza bene da gestire la TUA (!) varietà di pasti.
```

## Riconoscimento del pasto/le tue Automazioni per la spinta

Per un **FCL** efficace, l'**ISF** è il parametro di messa a punto fondamentale. Se usi **AAPS** Master + **Automazioni**, al riconoscimento del pasto (tramite i delta della glicemia) deve essere attivato automaticamente un **cambio di profilo > 100%**, che fornisce l'**ISF** più incisivo.

**AAPS** Master permette fino al 130% di **Profilo** temporaneo in modalità **HCL**. Rafforzare l'**ISF** si fa in 3 passi:

- Passo 1 - controlla l'**ISF** valido per l'ora di questo pasto nel **Profilo**, e guarda se ad esempio Autosens suggerisce una modifica che tiene conto dello stato attuale (ultime ore) della sensibilità all'insulina del corpo.
- Passo 2 - applica un fattore (1/Profilo%, come impostato nell'**Automazione**) per rafforzare l'**ISF**.
- Passo 3 - verifica che l'**ISF** suggerito rientri nei limiti di sicurezza impostati.

### Modelli di Automazione per il FCL

Caselle da spuntare in alto. Hai questa opzione:

- Nell'elenco delle **Automazioni** puoi togliere la spunta (a sinistra di ogni campo): OFF => questo disattiva quell'**Automazione**. Ad esempio puoi farlo per tutte le **Automazioni** **FCL** legate alla colazione, per passare all'**HCL** a colazione.

- Per ogni regola di **Automazione** puoi spuntare la casella Azione utente => allora le Azioni definite non vengono eseguite automaticamente quando le Condizioni sono vere. Invece, la schermata principale di **AAPS** ti avvisa ogni volta che il tuo **FCL** darebbe automaticamente un **SMB**. Hai quindi la possibilità di dire "sì" o "no". Questo è utilissimo nella fase di messa a punto.

Questa funzione può essere utile in situazioni come la sindrome "piede a terra", con un rialzo improvviso della **glicemia** quando ci si alza al mattino, quando però l'utente vuole evitare una risposta completamente automatica di tipo "colazione iniziata".

La sezione seguente spiega come combinare le Condizioni delle **Automazioni** e come affrontare le situazioni in cui **AAPS** deve aumentare (o diminuire) l'erogazione di insulina. Poiché l'**ISF** non si può regolare direttamente, per i nostri scopi aumentare la **Percentuale profilo** oltre il 100% ha lo stesso effetto.

### SMB grandi automatici al rialzo della glicemia

La chiave per un **FCL** di successo: **all'inizio delle salite della BG dovute ai pasti, il loop deve dare SMB automatici molto grandi il più presto possibile**, “per recuperare” lo **IOB** necessario (confronta con il bolo che dai di solito per un pasto simile in **HCL**!)

Per farlo, analizza i dati del tuo **HCL** per capire quali **delta** probabilmente non sono legati ai pasti e quali invece possono esserlo.

- Poiché puoi definire l'**Automazione** in una finestra di tempo predefinita, devi analizzare solo quella.
- Se fai pasti molto diversi (ad es. una colazione piuttosto ricca di carboidrati ma un pranzo povero di carboidrati) puoi scegliere di creare due (serie di) **Automazioni** diverse per ciascuna fascia oraria.
- Escludi le notti se vedi salti occasionali dovuti a ipoglicemie da compressione
- Di solito basta usare il delta degli ultimi 5 minuti.
- Ma puoi anche usare una delle medie dei delta. Confrontando i delta nelle condizioni delle tue **Automazioni** puoi anche definire azioni più o meno aggressive, a seconda che la **glicemia** salga in modo accelerato o no.

> ( delta – delta medio breve )>n   è un termine che si può usare per riconoscere l'accelerazione, per attivare il primo **SMB** al primo segno di rialzo della **glicemia**. -                                                                             
> Attenzione: non è possibile usarlo con valori **CGM** scarsi o molto smussati!

Un **CGM** con dati lacunosi mette l'utente in una brutta posizione perché, per stare dalla parte della sicurezza, devi "alzare l'asticella" nella definizione di quale delta sia sicuramente il segno di un pasto iniziato. Questo significa:

- il **FCL** perde altro tempo, con picchi di **glicemia** più alti e un %**TIR** più basso;
- non puoi usare un delta più precoce o più piccolo, che potrebbe attivare, anche senza un pasto, gli **SMB** che dovrebbero sostituire il bolo dell'utente nel **FCL**.

Inoltre, i primi rialzi dopo un pasto sono caratterizzati da una **IOB bassa**. Con questo in mente, un'Automazione (#1) per una cena può essere fatta così:

![Automazione #1: delta di 8 o più e IOB sotto 4 alla sera avvia il profilo al 130% per 12 min](../images/fullClosedLoop02.png)

Automazione #1

Se le Condizioni sono vere, **AAPS** darebbe 1 o 2 **SMB** nei successivi 12 minuti, usando un **ISF** rafforzato in base alla **Percentuale profilo** aumentata impostata (nell'esempio, un aumento del 30% di insulinReq). Finché queste Condizioni restano vere, la regola di **Automazione** si estende di altri 12 minuti. Un pasto povero di carboidrati può avere un rialzo della **glicemia** più lento. Sarebbe utile un'altra Automazione (#2) che si attivi con un delta più basso e dia una spinta di insulina più debole.

![Automazione #2: delta di 5 o più e IOB sotto 5,5 avvia il profilo al 115% per 12 min](../images/fullClosedLoop03.png)

La stessa **Automazione** probabilmente si attiverà anche nei pasti più ricchi di carboidrati, quando il rialzo ripido definito nell'Automazione#1 è finito.

Devi "organizzare in fasi" queste due (+ magari una terza) **Automazioni** in modo che si adattino a quello che vedi nei tuoi pasti (varietà) => scegliere le dimensioni dei salti, i criteri **IOB** e le amplificazioni adatte sarà un processo di messa a punto per tentativi.  Inoltre, se inserisci fasce orarie adatte nelle Condizioni, puoi creare facilmente Automazioni diverse per i vari pasti della giornata (colazione, pranzo, cena).

Nota che, ancora nella fase di rialzo (!), l'"eccesso" di **IOB** deve essere bloccato, perché gli effetti tardivi dell'**insulina** (la "**coda**" dopo 3-5 ore) non superino la capacità di frenata del loop tramite zero-temping ("togliere" basale per ridurre il rischio di ipoglicemia).

Con i pasti abbondanti c'è **a volte un secondo rialzo**. A quel punto di solito anche la IOB è scesa un po' e le Automazioni più aggressive tornano ad attivarsi. (Controlla che la tua condizione IOB nell'Automazione #2 non sia impostata troppo bassa perché questo avvenga).

Poco dopo i primi **SMB** arriva una **fase di equilibrio** in cui un'erogazione moderata di insulina dovrebbe coprire i carboidrati ancora in assorbimento. (Tranne che nei pasti poveri di carboidrati, dove il loop potrebbe vedere un rialzo della **glicemia** troppo debole e andare subito in zero-temping).

In questa fase la schermata principale di **AAPS** (dove vedi CHO attivi=0 nel full loop **UAM**) potrebbe chiedere altri carboidrati. In modalità **UAM** questo significa semplicemente che puoi fare un controllo di plausibilità molto approssimativo: è probabile che nel tuo corpo ci sia ancora quella quantità di carboidrati non assorbiti del pasto di circa un'ora fa (di cui non hai dato alcuna informazione al loop)?


### Soglia di IOB

Spesso le **Automazioni** #1 e/o #2 fanno salire la IOB a valori che di solito bastano per **i tuoi** pasti. Per una messa a punto personale, guarda nei dati del tuo **HCL** i valori massimi di IOB che si presentano con i pasti gestiti bene (spesso: il tuo bolo del pasto) e oltre quale valore alla fine si è verificata un'ipoglicemia (o è servito altro carboidrato).

Le **soglie di IOB** sensate, oltre le quali ridurre l'aggressività del loop, possono non essere uguali per ogni pasto. Soprattutto però nella prima ora dopo l'inizio del pasto, che è molto importante in modalità **UAM**. Sarà diverso per ogni utente. Per alcuni utenti vengono assorbiti solo circa 30 g/ora, e può essere possibile definire una **IOB** sensata indipendente dal pasto esatto.

Per pasti eccezionali, o per abbassarla se segue dello sport, la soglia di **IOB** si può cambiare rapidamente nella tua **Automazione**.

L'Automazione (#3), "iobTH reached => **SMBs** off”, serve a terminare (o mettere in pausa, finché non arriva un'altra salita dovuta ai carboidrati) il rinforzo aggressivo degli **SMB**.

![Automazione #3: IOB di 5,5 o più, senza Target Temporaneo attivo, avvia un Target Temporaneo di 111 mg/dL](../images/fullClosedLoop04.png)

Automazione #3

Dice al loop che sopra la tua **soglia di IOB** è meglio non usare altri **SMB**

- L'esempio lo fa impostando TT=111 (un valore un po' arbitrario: scegli un numero>100 che riconosci facilmente come lo stop automatico degli **SMB**)
- In [Impostazioni → OpenAPS SMB](#Preferences-openaps-smb-settings) di **AAPS**, in generale non permettere gli **SMB** con target elevato.                                                                                                                   
  L'insulina necessaria dovrà allora essere erogata con molta più cautela attraverso il "collo di bottiglia" delle **TBR**

**Attenzione: l'Automazione #3 funziona solo quando non c'è un TT attivo.** Quindi, se hai usato un EatingSoonTT, deve essere terminato a quel punto, cioè di solito 30-40 minuti dopo l'inizio del pasto.

Un modo per farlo è creare una Condizione di **Automazione** che termini un eventuale EatingSoonTT in corso quando **IOB**>65% * iobTH.
> Come lavorare con EatingSoonTT Alcuni looper impostano un EatingSoonTT circa un'ora o più prima dell'inizio del pasto (premendo il pulsante TT, oppure in automatico con un target di **glicemia** più basso nel **Profilo** se le fasce orarie dei pasti sono abbastanza fisse), solo per garantire una **glicemia** iniziale bassa e una **IOB** leggermente aumentata. Ma se il **FCL** è sempre in cammino verso il target, questo può servire a poco, e puoi preferire definire un'**Automazione** che imposta un EatingSoonTT quando riconosce l'inizio del pasto (delta della glicemia, o accelerazione = delta > delta medio). In questa fase un **TT** basso è importante, perché ogni **SMB** viene calcolato dal tuo loop con (glicemia prevista meno TT)/sens, quindi un TT piccolo rende maggiore l'insulinReq risultante.

Dopo che sono stati dati i primi **SMB** potenziati, la iobTH impostata e l'**Automazione** #3 dovrebbero trovare un buon equilibrio: limitare il picco della glicemia, ma anche non portare a un'ipoglicemia dopo il pasto.

Se la tua colazione ha un contenuto di carboidrati molto diverso dalla tua cena media, può esserti utile definire **Automazioni** valide nelle rispettive fasce orarie, con **iobTH** diverse (e magari anche delta diversi e una diversa **Percentuale profilo**). Sia tu, nel definire il tuo spettro di pasti e le impostazioni (soprattutto **iobTH**), sia il loop, nel gestire l'andamento della curva della **glicemia**, dovete accettare certi picchi per ridurre il pericolo di ipoglicemia verso la fine dei **DIA** degli **SMB**.

### Stagnazione con glicemia alta

Se dopo un pasto "ricco" vedi una lunga stagnazione con **glicemia alta**, l'**Automazione** #4 (sotto), "post-meal High", aiuta contro la resistenza da acidi grassi: dopo pasti a più portate, una grande pizza unta o una serata a base di raclette, la curva della glicemia può formare due gobbe o, molto spesso, un lungo altopiano alto.

![Automazione #4: glicemia sopra 160 mg/dL e Autosens sotto 120% avvia il profilo al 120% per 15 min](../images/fullClosedLoop05.png)

Automazione #4

![Automazione #5: profilo al 120% e glicemia sotto 150 mg/dL torna al profilo normale](../images/fullClosedLoop06.png)

Automazione #5

L'Automazione #4, "post-meal High", è adatta anche nel loop ibrido.

In più serve un'Automazione di chiusura #5, "Stop pmH", che riduce l'aggressività dell'erogazione di insulina non appena la glicemia scende. (Spesso però il loop limita comunque l'insulina per prevenire l'ipoglicemia, perché la glicemia prevista è già bassa).

## Prevenzione dell'ipoglicemia

Il problema di fondo è che il **FCL** **UAM** (senza inserimento di carboidrati) **non può sapere quanti g di carboidrati sono ancora da assorbire** e potrebbe consumare quell'insulina della "coda" senza che tu vada in ipoglicemia.

Con **SMB** potenziati, il **FCL** "recupera" quello che prima facevamo con un bolo del pasto. Ma, **verso la "coda" dell'azione dell'insulina, la prevenzione dell'ipoglicemia può diventare un tema serio**.

Per prepararti al **FCL**, devi guardare più da vicino l'**andamento nel tempo della IOB** con i pasti tipici e valutare **quando diventa eccessiva e come puoi intercettarlo mettendo a punto le tue Automazioni**. Questo è possibile perché abbiamo diverse "viti" di regolazione. Può essere difficile farlo bene

In generale non ha senso continuare a ottimizzare le impostazioni per un solo tipo di pasto. Quando hai una buona impostazione, ad esempio per un tipo di pranzo che fai spesso, prova come funziona con altri tipi di pasto e come puoi trovare un "compromesso".

Per evitare l'ipoglicemia nelle ore 3 – 5 dopo il pasto, riduci l'aggressività prima che si accumuli troppa IOB. Approcci specifici:

- Diventa sempre più moderato con l'**ISF** già durante il rialzo della glicemia, come negli esempi di Automazione #1 e #2.
- Definisci la soglia di IOB oltre la quale **AAPS** diventa molto più prudente (Automazione #3, sopra). Nota che questa **IOB** può essere superata dall'ultimo **SMB** prima che faccia effetto, e poi ancora dalle TBR se il loop vede un insulinReq. I carboidrati che vengono assorbiti daranno un movimento contrario verso una IOB più bassa.
- La soglia di IOB si può differenziare in base ai pasti: clonando le automazioni, puoi differenziare facilmente le fasce orarie di colazione, pranzo e cena (o anche per luogo, come la mensa dell'azienda o la casa dei suoceri)
> Puoi differenziare ancora di più all'interno di queste fasce orarie impostando TT diversi per pasti con pochi carboidrati e pasti con carboidrati rapidi, ecc. Così puoi "codificare" le diverse classi di pasto che possono capitare a quell'ora del giorno e richiamarle con **Automazioni** messe a punto apposta per loro. Probabilmente non è necessario, a meno che le tue abitudini alimentari non cambino molto.

Prima di una sfida alimentare particolare puoi alzare la soglia di **IOB** o cambiare un'altra cosa in una qualsiasi delle tue Automazioni in meno di 5 secondi, direttamente sul telefono con AAPS (**Gestisci → Automazione**).

Il rischio di ipoglicemia alcune ore dopo il pasto dipende in sostanza da questo: la composizione del pasto era tale che le **code di insulina usate contro la maggior parte dei carboidrati** verranno **consumate dai "carboidrati estesi"** (assorbimento eccessivo o ritardato dei carboidrati, proteine, grassi, fibre)?

Con il tempo imparerai gli schemi e metterai a punto le tue Automazioni. Magari cambierai anche un po' le tue abitudini alimentari, ad esempio concedendoti ogni tanto un piccolo(!) spuntino tardivo, che può aiutare a mantenere un buon **equilibrio tra azione dell'insulina e assorbimento dei carboidrati** per **tutto** il tempo del pasto (digestione, assorbimento). Così rendi la vita più facile al loop (e a te stesso).

### Ordine delle Automazioni programmate

Possono nascere problemi da definizioni sovrapposte nelle **Automazioni**. Esempio: il problema è che delta >8 è anche delta >5, cioè possono esserci due **Automazioni** in conflitto. Cosa fa allora il loop? Decide sempre in base alla sequenza in cui le tue **Automazioni** compaiono in **Gestisci → Automazione**.  Esempio: la regola delta > +8 deve venire per prima (e avviare la spinta più forte se tutte le condizioni sono vere); poi viene il controllo di delta >5 (e una risposta più leggera). Se fai il contrario, la regola delta>8 non entrerebbe mai in funzione, perché delta>5 è già vera e la questione è chiusa.
> Consiglio per le Automazioni: cambiare l'ordine è molto facile. In **Gestisci → Automazione**, tieni premuta la maniglia **=** a destra di una regola e trascinala in un'altra posizione.

Inoltre è molto facile e veloce cambiare qualsiasi condizione o azione in qualsiasi momento, in pochi secondi, direttamente sul telefono con AAPS; ad esempio se ti aspetta un pasto fuori dall'ordinario. (Ma non dimenticare di rimetterlo normale per/il giorno dopo).

(full-closed-loop-troubleshooting)=

## Risoluzione problemi

### Come tornare al loop ibrido

Puoi togliere la spunta alle caselle delle **Automazioni** legate al tuo **FCL**, tornare a fare il bolo per i pasti e inserire di nuovo i carboidrati. Se avevi rimosso i pulsanti **Insulina** o **Calcolatore** dalla schermata principale, rimettili nella configurazione della [barra QuickLaunch](#quicklaunch) (restano sempre disponibili sotto **Trattamenti** nella navigazione in basso). Ricorda che ora sei di nuovo tu a dover fare il bolo per i pasti.

Può essere saggio usare il **FCL** solo per i pasti (fasce orarie) in cui le **Automazioni** sono definite del tutto e attivate, e togliere la spunta solo a quelle degli altri pasti in cui preferisci fare **HCL** (o per cui non ne hai ancora definite, nel tuo periodo di transizione).

Ad esempio, una volta definite le **Automazioni** per le fasce orarie della cena, è perfettamente possibile, senza altri passaggi, usare il **FCL** solo per la cena, mentre colazione e pranzo restano in **HCL** come sei abituato.



### Le precondizioni per il FCL ci sono ancora?

- Il **Profilo** di base è ancora corretto?
- La qualità del **CGM** è peggiorata?
- Rivedi i prerequisiti (sopra).

### La glicemia sale troppo

- I pasti non vengono riconosciuti in fretta
    - Controlla la (in)stabilità del Bluetooth
    - Controlla se puoi impostare delta più piccoli per attivare il primo **SMB**
    - Prova con un aperitivo o una zuppa un paio di minuti prima dell'inizio del pasto
- Gli SMB sono troppo deboli
    - Controlla l'ordine delle **Automazioni** (ad es.: delta grande prima del delta piccolo)
    - Controlla (in tempo reale) nella schermata del plugin **APS** se la basale oraria del profilo e il limite di minuti impostato (max 120) limitano la dimensione consentita degli SMB
    - Controlla (in tempo reale) nella schermata del plugin **APS** se il %profilo deve essere impostato più alto
- Se tutte le tue impostazioni sono al limite, forse dovrai accettare l'iperglicemia temporanea oppure cambiare l'alimentazione.
> Se sei pronto a provare una build dev, [Auto ISF](#Open-APS-features-auto-isf) permette anche dimensioni degli SMB ancora più ampie. Alcuni utenti usano anche un piccolo pre-bolo nel loro "FCL". Questo però interferisce con l'andamento della curva della glicemia e quindi con il riconoscimento dei rialzi e degli **SMB** attivati, e perciò non è facile da applicare con un vantaggio complessivo convincente.
- Un'osservazione importante degli utenti pilota è che il modo in cui le curve di glicemia e IOB arrivano all'inizio del pasto conta molto per il picco dei carboidrati: Scendere (ad es. verso un EatingSoonTT impostato), accumulare un po' di IOB e curvare già verso una forte accelerazione positiva sembra molto utile per tenere bassi i picchi.

### La glicemia scende troppo

- I pasti vengono riconosciuti per errore
    - Controlla se puoi impostare delta più grandi per attivare il primo **SMB**
    - Spunta "Azione utente" nell'Automazione relativa, così in futuro potrai decidere al momento di bloccare l'esecuzione dell'Automazione se non è legata a un pasto
    - Per evitare che gli spuntini attivino gli **SMB** come per un pasto, imposta un TT>100 quando fai uno spuntino (come faresti comunque per lo sport e per gli spuntini anti-ipoglicemia)
- Gli SMB erogano troppa insulina in totale
    - Controlla (in tempo reale) nella schermata del plugin **APS** se l'**Estensione range SMB massima** deve essere impostata più piccola
    - Controlla (in tempo reale) nella schermata del plugin **APS** se la **Percentuale profilo** deve essere impostata più piccola
    - Probabilmente puoi impostare più basso il rapporto di erogazione SMB. Nota che in questo caso funziona su tutti gli **SMB** (tutte le fasce orarie),
- Problemi con la "coda" di insulina dopo i pasti
    - Potresti dover mangiare uno spuntino (se vedi una previsione di ipoglicemia) o prendere zucchero in compresse (se sei già in ipoglicemia). Ma tieni presente che i carboidrati richiesti che il loop ti può indicare a un certo punto sono molto probabilmente esagerati, perché il loop non sa assolutamente nulla dei carboidrati che hai mangiato (mentre tu puoi stimare quanti ne restano ancora da assorbire, anche da grassi e proteine).
    - Sarebbe un'informazione preziosa sapere se il problema nasce già soprattutto nella fase di rialzo della glicemia. Allora impostare una iobTH più bassa può essere un rimedio facile.
    - Se il bisogno di carboidrati extra si presenta spesso, annota quanti grammi sono serviti (senza contare quelli presi in eccesso, che hanno richiesto di nuovo altra insulina).  Poi usa il valore IC del tuo profilo per stimare quanta insulina in meno avrebbe dovuto erogare l'**SMB** e porta questa informazione nella tua messa a punto (riguardo alla **Percentuale profilo** nelle **Automazioni**, o magari anche alla iobTH impostata). Questo può riguardare gli **SMB** dati quando la glicemia era alta, o anche gli **SMB** dati durante la salita della **BG**.
    - Può darsi benissimo che tu debba semplicemente accettare picchi di **glicemia** più alti per non andare in ipoglicemia. Oppure cambia dieta, con meno carboidrati e più proteine e grassi.


### Altre informazioni

Resta in contatto con gli altri utenti **FCL**.

Discussione sul Full Closed Loop con le Automazioni:

- Inglese:   [Canale Discord](https://discord.gg/ChXj8BaKwA)

- Tedesco:  [Comunità tedesca dei looper](https://de.loopercommunity.org/t/ueber-die-kategorie-full-loop/10107)
