# Il tuo profilo AAPS

Il tuo **Profilo AAPS** è un insieme di quattro parametri chiave che definiscono come **AAPS** deve erogare l'insulina in base alla glicemia del sensore. Questi sono i parametri principali su cui si basa **AAPS**. Man mano che completi gli **Obiettivi**, sblocchi altri parametri modificabili (come le impostazioni SMB), ma il funzionamento di queste funzioni dipende dal fatto che il tuo **Profilo** di base sia corretto. Il **Profilo** comprende:
* [target glicemici](#profile-glucose-targets),
* [velocità basali](#your-aaps-profile-basal-rates) (BR),
* [fattori di sensibilità insulinica](#your-aaps-profile-insulin-sensitivity-factor) (ISF) e
* [rapporti insulina-carboidrati](#your-aaps-profile-insulin-to-carbs-ratio) (IC o ICR).

```{admonition} Where did DIA go?
:class: note
La **durata d'azione dell'insulina (DIA)** non fa più parte del tuo **Profilo**. Ora si imposta per ogni insulina: vedi [Gestisci → Impostazioni insulina](#Config-Builder-insulin-dia).
```

Come parte della gestione di **AAPS**, controlla e verifica sempre con attenzione che le impostazioni del tuo **Profilo** siano corrette. Ti consigliamo di impostare i parametri nell'ordine in cui sono presentati qui. Cerca di impostare bene un parametro prima di cambiarne un altro. Procedi a piccoli passi, invece di fare grandi cambiamenti tutti insieme. Non dimenticare di attivare il nuovo profilo dopo ogni modifica. Fai regolarmente il [backup delle impostazioni del tuo **Profilo**](#YourAapsProfile_Profile-backup), esportando le impostazioni.

Le impostazioni del tuo **Profilo** influiscono l'una sull'altra: puoi avere impostazioni "sbagliate" che in certe situazioni funzionano bene insieme, ma in altre no. Per esempio, se una basale troppo alta coincide con un **CR** troppo alto. Questo significa che devi considerare le impostazioni una per una e controllare che funzionino bene insieme in situazioni diverse.

Puoi usare [Autotune](https://autotuneweb.azurewebsites.net/) come guida per ragionare, ma non va seguito alla cieca: potrebbe non funzionare bene per te o non in tutte le situazioni.

```{admonition} Your diabetes may vary
:class: note
I **Profili** variano molto da persona a persona.

Per le velocità basali (BR), i fattori di sensibilità insulinica (ISF) e i rapporti insulina-carboidrati (IC o ICR), i valori assoluti e l'andamento del fabbisogno di insulina cambiano molto da persona a persona, a seconda della biologia, del sesso, dell'età, della forma fisica ecc., oltre che di fattori a breve termine come una malattia o l'attività fisica recente. Per approfondire, il libro [“Bright Spots and Landmines”](https://diatribe.org/bright-spots-and-landmines/) di Adam Brown è un'ottima lettura.

```

Gli ultimi quattro parametri (target glicemici, velocità basali, fattori di sensibilità insulinica e rapporti insulina-carboidrati) possono avere valori diversi, anche ogni ora se serve, nell'arco delle 24 ore.

![Cambio orario della basale](../images/MaxDailyBasal2.png)

Qui sotto trovi gli screenshot di **AAPS** con un profilo _di esempio_. Nota: il profilo di esempio qui sotto mostra un gran numero di fasce orarie. Quando inizi con **AAPS**, il tuo profilo sarà probabilmente molto più semplice.

![Esempio di profilo attivo](../images/v4/Profiles/Profile-Example-Active.png)

(profile-glucose-targets)=
## Target glicemici

### Descrizione

Il tuo **target glicemico** è un valore fondamentale e tutti i calcoli di **AAPS** si basano su di esso. È diverso dall'intervallo target in cui di solito vuoi mantenere i valori di glicemia. Il target viene usato nei calcoli di **AAPS**: se **AAPS** prevede che la tua **glicemia** finirà fuori dall'intervallo target, interviene per riportarla in quell'intervallo.

I target possono essere impostati entro questi limiti:

|         | Target _basso_        | Target _alto_           |
| ------- | --------------------- | ----------------------- |
| Minimo  | 4,4 mmol/L o 80 mg/dL | 5 mmol/L o 90 mg/dL     |
| Massimo | 10 mmol/L o 180 mg/dL | 11,1 mmol/L o 200 mg/dL |

### Impatto

Se il target nel tuo **Profilo** è molto ampio (diciamo 3 mmol/L o più [50 mg/dL o più]), vedrai spesso poca azione di **AAPS**. Questo perché si prevede che la **glicemia** si trovi da qualche parte in quell'ampio intervallo, quindi è poco probabile che **AAPS** applichi una basale temporanea.

### Come impostarlo

La **figura qui sotto** mostra un esempio di come impostare il target in un profilo **AAPS**.

![Target](../images/v4/Profiles/Profile_Target.png)

I target della **glicemia** si impostano in base alle tue preferenze e alle tue esigenze. Per esempio, se temi le ipoglicemie di notte, puoi impostare il target un po' più alto, a 117 mg/dL (6,5 mmol/L), dalle 21 alle 7. Se vuoi essere sicuro di avere abbastanza insulina attiva (IOB) la mattina prima del bolo per la colazione, puoi impostare un target più basso di 81 mg/dL (4,5 mmol/L) dalle 7 alle 8.

Con il [Loop aperto](#KeyAapsFeatures-OpenLoop), soprattutto mentre completi [i primi obiettivi](../SettingUpAaps/CompletingTheObjectives.md), un target con un intervallo ampio può essere una buona scelta mentre impari come si comporta **AAPS** e regoli il tuo **Profilo**.<br/> Con il [Loop chiuso](#KeyAapsFeatures-ClosedLoop) (a partire dall'**[Obiettivo 6](#objectives-objective6)**), ti consigliamo di ridurre l'intervallo fino ad avere un solo target per ogni ora del giorno (target _basso_ = target _alto_), per essere sicuro che **AAPS** reagisca subito alle variazioni della **glicemia**.

(your-aaps-profile-basal-rates)=

## Velocità basali

### Descrizione

La tua velocità basale di insulina (unità/ora) fornisce l'insulina di fondo, che mantiene stabile la glicemia quando non mangi e non fai attività fisica.

Il micro eroga ogni pochi minuti piccole quantità di insulina rapida, per evitare che il fegato rilasci troppo glucosio e per far entrare il glucosio nelle cellule del corpo. L'insulina basale di solito è tra il 40 e il 50% della dose totale giornaliera (TDD), a seconda della dieta, e di solito segue un ritmo circadiano, con un picco e una valle del fabbisogno di insulina nelle 24 ore. Per saperne di più, è molto utile il capitolo 6 di [“Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) di Gary Scheiner.

La maggior parte degli educatori sul diabete di tipo 1 (e delle persone con diabete di tipo 1!) concorda che prima bisogna sistemare le basali, e solo dopo cercare di ottimizzare ISF e ICR.

### Impatto

Velocità basali corrette ti permettono di svegliarti nell'intervallo target e di saltare i pasti, o di mangiare prima o più tardi nella giornata, senza andare alto o basso.

Una basale troppo alta può causare glicemie basse. E viceversa.

**AAPS** usa come riferimento la basale predefinita. Se la basale è troppo alta, una "temp zero" conta come un IOB negativo più grande di quello reale. Questo porta **AAPS** a dare in seguito più correzioni del necessario, per riportare alla fine l'IOB a zero.

Quindi una basale troppo alta crea **glicemie** basse sia con la basale predefinita, sia dopo alcune ore, quando **AAPS** corregge verso il target.

Al contrario, una basale troppo bassa può portare a glicemie alte e all'incapacità di riportare i valori al target.

### Come impostarlo

La **figura qui sotto** mostra un esempio di come impostare le velocità basali in un profilo **AAPS**.

![Velocità basali](../images/v4/Profiles/Profile_BasalRates.png)

Impostare bene le basali si fa per tentativi ed errori, e va fatto insieme al tuo team diabetologico.

Esistono metodi per testare le basali, che di solito prevedono di osservare le basali e il fabbisogno di insulina durante un digiuno <u>intermittente</u> di 24 ore. Anche se devi testare le basali per tutta la giornata, non è consigliato digiunare per 24 ore di fila. Questo perché il corpo attiva dei meccanismi, come gli ormoni, per compensare. Un metodo consigliato è digiunare per 8 ore in 3 giorni diversi.

Il metodo consigliato è sospendere il loop (per sicurezza puoi impostare AAPS su [**LGS**](#KeyAapsFeatures-LGS) per evitare le ipoglicemie, come per raggiungere l'[obiettivo 6](#objectives-objective6)); così si torna alla tua basale di fondo predefinita. Osserva come cambia la tua **glicemia**: se scende, la basale è troppo alta. E viceversa.<br/> Un metodo alternativo (forse più difficile) è lasciare attivo il loop e vedere come cambia l'**IOB**. Se l'**IOB** è negativo, la basale è troppo alta. E viceversa. Attenzione: questo metodo si basa sull'**ISF** per correggere la **glicemia**, quindi funziona solo se anche gli altri valori sono impostati abbastanza bene.<br/> Un altro modo per regolare le basali è osservare l'azione del loop durante la notte, quando tutti i CHO attivi sono esauriti. Questo metodo è particolarmente utile per i bambini, quando è difficile digiunare o il fabbisogno di insulina cambia spesso. [Il dott. Saleh Adi di Tidepool](https://www.youtube.com/watch?v=-fpWnGRhLSo) spiega come analizzare le curve notturne della glicemia per ottimizzare le basali.

[Qui](../GettingHelp/ProfileTuning.md) trovi come modificare il profilo basale, analizzando gli andamenti con il loop chiuso.

Quando agisci in base al risultato del test delle basali, le modifiche al **Profilo** vanno fatte 1 o 2 ore (a seconda del tipo di insulina) prima dell'aumento o del calo. Ripeti il test quanto serve, finché non sei sicuro delle tue impostazioni delle **velocità basali**.

(your-aaps-profile-basal-not-compatible)=
#### Messaggio: "La basale non è compatibile con il micro attuale"

Ogni micro ha dei limiti: una basale minima e una massima che può erogare e, per alcuni micro (per esempio Dana, Accu-Chek Combo, Medtronic e Diaconn G8), basali che possono cambiare solo a ora piena. **AAPS** controlla il tuo profilo rispetto al micro che usi, **dopo** aver applicato la percentuale che scegli.

Se una basale è fuori da questi limiti, la schermata **Attiva** mostra questo messaggio e il pulsante **Attiva** resta grigio:

![Schermata Attiva con il messaggio "La basale non è compatibile con il micro attuale"](../images/v4/Profiles/profile_activate_pump_incompatible.png)

Per esempio, con una basale di 0,10 U/h di notte e una percentuale del profilo del 35 %, **AAPS** dovrebbe erogare 0,035 U/h. Questo è meno di quanto può erogare un micro Dana (0,04 U/h).

Per risolvere, puoi:

* scegliere un'altra percentuale: una **più alta** se una basale diventa troppo bassa, una **più bassa** se una basale diventa troppo alta, oppure
* [modificare il profilo](#your-aaps-profile-create-and-edit-profiles) e cambiare la basale.

L'editor del profilo ti permette di far iniziare le basali solo a ora piena. Una basale che inizia, per esempio, alle 06:30 può venire solo da un profilo più vecchio, per esempio dopo il passaggio a un micro che non la supporta.

(your-aaps-profile-insulin-sensitivity-factor)=

## Fattore di sensibilità insulinica (ISF)

### Descrizione

Il fattore di sensibilità insulinica (a volte chiamato fattore di correzione) indica di quanto scende la glicemia con 1 unità di insulina.

**In mg/dL:** Se hai un **ISF** di 40, ogni unità di insulina abbassa la glicemia di circa 40 mg/dL (per esempio, la glicemia scende da 140 mg/dL a 100 mg/dL).

**In mmol/L:** Se hai un **ISF** di 1,5, ogni unità di insulina abbassa la glicemia di circa 1,5 mmol/L (per esempio da 8 mmol/L a 6,5 mmol/L).

Da questi esempi vedi che più l'**ISF** è _piccolo_, meno sei sensibile all'insulina. Quindi se riduci l'ISF da 40 a 35 (mg/dL) o da 1,5 a 1,3 (mmol/L), si dice spesso che rafforzi il tuo **ISF**. Al contrario, aumentare il valore dell'**ISF** da 40 a 45 (mg/dL) o da 1,5 a 1,8 (mmol/L) significa indebolire il tuo **ISF**.

### Impatto

Un **ISF più basso / più forte** (ad es. 40 invece di 50) significa che l'insulina abbassa la tua **glicemia** di meno per unità. Questo porta a una correzione più aggressiva / più forte da parte del loop, con **più insulina**. Se il tuo **ISF** è troppo forte (valore piccolo), può causare una **glicemia** bassa.

Un **ISF più alto / più debole** (ad es. 45 invece di 35) significa che l'insulina abbassa la tua **glicemia** di più per unità. Questo porta a una correzione meno aggressiva / più debole da parte del loop, con **meno insulina**. Se il tuo **ISF** è troppo debole (valore grande), può causare una **glicemia** alta.

**Esempio:**
* La **glicemia** è 190 mg/dL (10,5 mmol/L) e il target è 100 mg/dL (5,6 mmol/L).
* Quindi vuoi una correzione di `190 - 100 = 90 mg/dL` oppure `10.5 - 5.6 = 4.9 mmol/L`
* Se `ISF = 30` -> `90 / 30 = 3` oppure `ISF = 1.63` -> `4.9 / 1.63 = 3`: 3 unità di insulina
* Se `ISF = 45` -> `90 / 45 = 2` oppure `ISF = 2.45` -> `4.9 / 2.45 = 2`: 2 unità di insulina

Un **ISF** troppo basso (e quindi più aggressivo, non è raro) può causare "correzioni eccessive", perché **AAPS** calcola che serva più insulina del necessario per correggere una **glicemia** alta. Questo può portare a glicemie "sulle montagne russe" (soprattutto a digiuno), come mostra l'immagine qui sotto. In questo caso devi aumentare il valore dell'**ISF**, per rendere **AAPS** meno aggressivo. Così **AAPS** eroga correzioni più piccole ed evita di correggere troppo una **glicemia** alta, finendo con una **glicemia** bassa.

![ISF troppo basso](../images/v4/Profiles/isf.jpg)

Al contrario, un **ISF** troppo alto può causare correzioni insufficienti: la **glicemia** resta sopra il target, soprattutto di notte.

### Come impostarlo

Guarda la **figura qui sotto** per un esempio di come impostare i valori di ISF in un profilo **AAPS**.

![ISF del profilo](../images/v4/Profiles/Profile_ISF.png)

Un punto di partenza semplice per stabilire l'ISF di giorno è calcolarlo dalla dose totale giornaliera (TDD) con la regola del 1700 (94). Trovi più dettagli nel capitolo 7 di [“Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) di Gary Scheiner.

| 1700 (se misuri in mg/dL) o 94 (mmol/L) / TDD = ISF approssimativo.<br/><br/>Esempio: TDD = 40 U<br/>ISF approssimativo (mg/dL) = 1700/40 = 43<br/>ISF approssimativo (mmol/L) = 94/40 = 2,4 |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                                                                                                                                                                                                                      |

Se le tue basali sono corrette, puoi fare questa prova sospendendo il loop, controllando che l'**IOB** sia zero e prendendo qualche zolletta di zucchero per arrivare a un livello "alto" stabile.

Poi prendi una quantità stimata di insulina (secondo l'attuale 1/ISF) per arrivare alla glicemia target.

Fai attenzione, perché spesso viene impostato troppo basso. Troppo basso significa che 1 U farà scendere la glicemia più in fretta del previsto.

(your-aaps-profile-insulin-to-carbs-ratio)=

## Rapporto insulina-carboidrati (ICR)

### Descrizione

L'**ICR** indica quanti grammi di carboidrati copre una unità di insulina.

Alcune persone usano anche **I:C** al posto di **ICR**, oppure parlano di rapporto carboidrati: **CR**.

Per esempio, un rapporto insulina-carboidrati di 1 a 10 (1:10) significa che prendi 1 U di insulina ogni 10 grammi di carboidrati mangiati. Un pasto di 25 g di carboidrati richiederebbe 2,5 U di insulina.

Se il tuo **ICR** è più debole (valore più alto), per esempio 1:20, ti servirebbero solo 0,5 U di insulina per coprire 10 g di carboidrati. Un pasto di 25 g di carboidrati richiederebbe 25/20 = 1,25 U di insulina.

È normale avere **ICR** diversi in momenti diversi della giornata, a causa degli ormoni e dell'attività fisica. Molte persone hanno l'**ICR** più basso/forte intorno alla colazione, perché tendono a essere più insulino-resistenti. Quindi, per esempio, l'**ICR** di un adulto potrebbe essere 1:8 a colazione, 1:10 a pranzo e 1:10 a cena, ma questi andamenti non valgono per tutti: alcune persone sono più insulino-resistenti all'ora di cena e allora hanno bisogno di un **ICR** più forte/piccolo.

> **NOTA:**
> 
> In alcuni paesi europei si usavano le unità di pane per stabilire quanta insulina serve per il cibo. All'inizio 1 unità di pane equivaleva a 12 g di carboidrati, poi alcuni sono passati a 10 g di carboidrati.
> 
> In questo modello la quantità di carboidrati era fissa e la quantità di insulina era variabile. ("Quanta insulina serve per coprire una unità di pane?")
> 
> Con l'**ICR** la quantità di insulina è fissa e la quantità di carboidrati è variabile. ("Quanti g di carboidrati copre una unità di insulina?")
> 
> Esempio:
> 
> Fattore unità di pane (UP = 12 g di carboidrati): 2,4 U/UP -> Ti servono 2,4 unità di insulina quando mangi una unità di pane.
> 
> **ICR** corrispondente: 12 g / 2,4 U = 5,0 g/U -> 5,0 g di carboidrati possono essere coperti con una unità di insulina.
> 
> Fattore UP 2,4 U / 12 g   ===>   IC = 12 g / 2,4 U = 5,0 g/U
> 
> Le tabelle di conversione si trovano online, ad es. [qui](https://www.mylife-diabetescare.com/files/media/03_Documents/11_Software/FAS/SOF_FAS_App_KI-Verha%CC%88ltnis_MSTR-DE-AT-CH.pdf).

### Impatto

Un **ICR più basso / più forte** significa meno cibo per unità, cioè ricevi più insulina per una quantità fissa di carboidrati. Si può dire anche "più aggressivo". Se il tuo IC è troppo forte, ricevi troppa insulina e questo può causare **glicemie** basse.

Un **ICR più alto / più debole** = più cibo per unità, cioè ricevi meno insulina per una quantità fissa di carboidrati. Si può dire anche "meno aggressivo". Se il tuo IC è troppo debole, ricevi meno insulina di quella che ti serve e questo può causare **glicemie** alte.

### Come impostarlo

La **figura qui sotto** mostra un esempio di **ICR** di un utente e di come impostarlo in un **Profilo AAPS**. Quando inserisci questi valori, inserisci solo la seconda parte del rapporto: un rapporto insulina-carboidrati di 1:3,5 si inserisce semplicemente come "3,5".

![ICR del profilo](../images/v4/Profiles/Profile_ICR.png)

Se, dopo che il pasto è stato digerito e l'**IOB** è tornato a zero, la tua **glicemia** resta più alta di prima del pasto, probabilmente il tuo **ICR** è troppo debole (_cioè_ il numero è troppo alto e va abbassato gradualmente). Al contrario, se la tua **glicemia** è più bassa di prima del pasto, l'**ICR** è troppo forte (_cioè_ il numero è troppo piccolo e va alzato gradualmente).

Se le tue basali sono corrette, puoi fare una prova: controlla che l'**IOB** sia zero e che tu sia nell'intervallo target, mangia carboidrati esattamente noti e prendi una quantità stimata di insulina in base al rapporto insulina-carboidrati attuale. La cosa migliore è mangiare il cibo che mangi di solito a quell'ora del giorno e contare con precisione i suoi carboidrati.

## Domande frequenti sul profilo

```{contents} Common questions related to the Profile
:depth: 1
:local: true
```

### Perché è importante avere il profilo giusto

**Perché dovrei cercare di impostare bene il mio profilo? Non può pensarci il loop da solo?**

Un loop chiuso ibrido _può_ provare a correggere l'erogazione di insulina per ridurre il cattivo controllo glicemico causato da valori sbagliati nel **Profilo**. Può farlo, per esempio, sospendendo l'erogazione di insulina se stai per andare in ipoglicemia. Tuttavia puoi ottenere un controllo glicemico molto migliore se le impostazioni del tuo **Profilo** sono già il più vicino possibile a ciò che serve al tuo corpo. Questo è uno dei motivi per cui **AAPS** usa obiettivi a tappe per passare dal loop aperto al loop chiuso ibrido. Inoltre ci saranno momenti in cui dovrai aprire il loop (avvio del sensore, guasto del sensore _ecc._), a volte nel mezzo della notte, e vorrai avere le impostazioni giuste anche per queste situazioni.

Se inizi con **AAPS** dopo aver usato un altro sistema di micro, aperto o a loop chiuso, hai già un'idea ragionevole dei valori da usare per le basali (**BR**), i fattori di sensibilità insulinica (**ISF**) e i rapporti insulina-carboidrati (**ICR**).

Se passi dalle iniezioni (MDI) ad **AAPS**, è una buona idea informarti prima su come passare dalle iniezioni al micro, e pianificare e fare il passaggio con attenzione, d'accordo con il tuo team diabetologico. ["Pumping insulin"](https://amzn.eu/d/iaCsFa2) di John Walsh e Ruth Roberts e [“Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) di Gary Scheiner sono molto utili.

### Cosa causa i picchi alti dopo i pasti con il loop chiuso?
Prima di tutto controlla la tua basale e fai un test della basale senza carboidrati. Se è corretto e la tua **glicemia** scende sotto il target dopo che i carboidrati sono stati assorbiti del tutto, prova a impostare in **AAPS** un Target Temporaneo "pasto in arrivo" un po' prima del pasto, oppure pensa a un tempo di pre-bolo adatto insieme al tuo diabetologo. <br/> Se la tua **glicemia** è troppo alta dopo il pasto ed è ancora troppo alta quando i carboidrati sono stati assorbiti del tutto, valuta con il tuo diabetologo di abbassare l'**ICR**. Se la tua **glicemia** è troppo alta con **CHO attivi** e troppo bassa quando i carboidrati sono stati assorbiti del tutto, pensa con il tuo diabetologo ad alzare l'**ICR** e a un tempo di pre-bolo adatto.

### Sono bloccato in alto e il loop non mi fa scendere
I possibili motivi per cui **AAPS** non dà abbastanza insulina sono:
* l'**ISF** non è abbastanza forte
* La basale potrebbe non essere abbastanza forte
* Potrebbe intervenire un'impostazione di sicurezza, come **maxIOB**. Oppure **SMB** è disattivato in questo momento, a seconda delle tue impostazioni.
* È stata creata un'Automazione che ha preso il posto di **AAPS**.

Vedi anche [Mettere a punto il Profilo di AAPS](../GettingHelp/ProfileTuning.md).

### Ho un IOB negativo: è un problema?
**IOB** negativo significa che la quantità di insulina assoluta (basale + bolo) nel tuo corpo è inferiore alla basale. Fa sì che **AAPS** invii più insulina appena la **glicemia** inizia a salire, perché considera che manchi insulina; questo può causare una **glicemia** bassa più tardi.

Ecco alcuni motivi per cui potresti avere un IOB negativo e cosa fare:
* una basale troppo forte: modifica il tuo **Profilo**
* troppo bolo al pasto precedente: modifica il tuo **Profilo** o controlla se fai il bolo al momento giusto.
* DIA troppo breve per il tuo tipo di insulina, con accumulo di insulina: modificalo in [Gestisci → Impostazioni insulina](#Config-Builder-insulin-dia)
* attività fisica: la prossima volta pensa di usare una [Percentuale del profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) più bassa durante l'attività, per tenere conto dell'aumento di sensibilità.

## Gestire i tuoi profili

```{contents} Operations that you can perform on your **Profiles** in **AAPS**
:depth: 1
:local: true
```
(your-aaps-profile-create-and-edit-profiles)=
### Creare e modificare i profili

In **AAPS** v4 i tuoi profili si trovano nella schermata **Gestisci** (navigazione in basso) → **Profilo**, mostrati come un carosello di schede da scorrere con una barra delle azioni (**➕ Aggiungi**, **✏️ Modifica**, **⧉ Clona**, **🗑️ Cancella**, **▶ Attiva**). Per gestire e attivare un profilo, vedi [Gestire e attivare i profili](#ProfileSwitch-manage-v4). Vieni da **AAPS** v3, dove i profili avevano una loro scheda? Vedi [Cosa è cambiato in AAPS v4](#v4changes-manage).

Toccando **✏️ Modifica** si apre l'editor. Imposta il **nome** e le **unità** del profilo, poi compila i quattro programmi usando le schede:

- **IC** — rapporto insulina-carboidrati (g/U)
- **ISF** — fattore di sensibilità insulinica
- **BAS** — velocità basali
- **TARG** — intervallo target

![L'editor del profilo — schede IC / ISF / BAS / TARG](../images/setup-wizard/Wizard-Profile-IC.png)

Ogni programma è un elenco di **fasce orarie**: aggiungi una fascia, imposta l'ora di inizio e il valore, poi tocca **Salva**.

Se modifichi il tuo **Profilo**, assicurati di modificare il **Profilo** giusto: la scheda del profilo in uso è contrassegnata **ATTIVO**, ma la scheda selezionata sullo schermo potrebbe essere un'altra.

(your-aaps-profile-profile-from-scratch-for-a-kid)=
### Creare da zero un profilo per un bambino

L'[Assistente profilo](#aaps-screens-profile-helper) (menu ☰ → **Assistente profilo**) può aiutarti a creare un profilo per un bambino (fino a 18 anni).

**Nota importante:**

**L'Assistente profilo serve ad aiutarti a trovare il profilo iniziale per tuo figlio. Anche se si basa su set di dati di due ospedali diversi, parla sempre con il tuo team medico prima di usare un nuovo profilo!**

L'Assistente profilo offre set di dati di due ospedali diversi per bambini, per trovare il profilo iniziale per tuo figlio fino a 18 anni.

![Assistente profilo bambini 1](../images/v4/Profiles/ProfileHelperKids1.png)

1. Assicurati di essere nella scheda **Profilo 1**.
2. In **Tipo profilo** assicurati di aver selezionato "Profilo predefinito".
3. Regola il Profilo predefinito (basato sul set di dati di un ospedale) inserendo l'età del bambino e il TDD totale **oppure** il peso.
4. Passa alla scheda **Profilo 2**.
5. Premi **Tipo profilo** e seleziona "Profilo DPV predefinito".
6. Regola il Profilo DPV predefinito (basato sul set di dati di un altro ospedale) inserendo l'età del bambino, il TDD totale e la percentuale di basale. Nota: il set di dati DPV fornisce solo le **velocità basali**, quindi IC e ISF risultano zero per questo profilo.
7. Apri la scheda **Confronto**. Viene mostrato il confronto dei due profili regolati (vedi lo screenshot qui sotto).
8. Se vuoi iniziare a modificare il tuo profilo partendo da uno di questi suggerimenti, usa il pulsante **Clona** in fondo al confronto.

![Assistente profilo bambini 2](../images/v4/Profiles/ProfileHelperKids2.png)

### Cambiare profilo

Vedi [Cambio profilo e Percentuale del profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).

(your-aaps-profile-clone-profile-switch)=
### Clonare un Cambio profilo in un nuovo Profilo

![Cambio profilo](../images/Maintenance/TreatmentsView4.png)

La [Cronologia trattamenti](#aaps-screens-treatments) mostra tutti i **Cambi profilo** passati. Nella scheda **Cambio profilo** puoi usare un **Cambio profilo** passato come base per creare un nuovo **Profilo**. In questo caso, lo spostamento orario e la percentuale vengono applicati al nuovo profilo locale. Usa il pulsante **Clona** che si trova sulla riga **2**.

Ora puoi andare alla [schermata Profilo](#your-aaps-profile-create-and-edit-profiles) (**Gestisci → Profilo**) per modificare il Profilo appena creato.

(YourAapsProfile_Profile-backup)=
### Backup del profilo

Essendo un'impostazione fondamentale del tuo sistema di loop, i tuoi **Profili** sono molto sensibili e non vuoi assolutamente perderli.

* I tuoi **Profili** sono salvati nel database di **AAPS**.
* Quando **NSClientV3** è configurato (vedi [Sincronizzazione](#SetupWizard-synchronization-with-the-reporting-server-and-more)), anche i tuoi **Profili** vengono caricati automaticamente su Nightscout.
* Fanno anche parte delle [impostazioni esportate](../Maintenance/ExportImportSettings.md). Quindi assicurati di avere un backup in un posto sicuro.

### Modificare i profili da Nightscout

Se è attivo, le modifiche al **Profilo** fatte direttamente in Nightscout possono essere ricevute in **AAPS**. L'impostazione si chiama "**Ricevi il profilo da NS**" e fa parte delle opzioni di **Accettazione dati Nightscout** (l'accettazione dei dati da Nightscout è disattivata per impostazione predefinita, vedi il [passo Controllo client della Configurazione guidata](../SettingUpAaps/SetupWizard.md)); la trovi subito con la **barra di ricerca** nella schermata principale. Se il controllo client è attivo, l'impostazione è nascosta e **AAPS** non prende nessuna modifica al profilo da Nightscout ([modalità protetta](#client-master-control-hardened-mode)); modifica invece il profilo su un client accoppiato, oppure caricalo una volta con **Sincronizzazione completa**.

Può essere utile prima di fare grandi modifiche a un **Profilo** più esteso. Possono essere inseriti più facilmente tramite l'interfaccia web, _ad es._ per copiare a mano i dati da un foglio di calcolo.

Per farlo, però, è importante clonare l'intero **record del database**, che contiene diversi profili, nell'editor di Nightscout (freccia blu nello screenshot qui sotto). Il nuovo record del database avrà quindi la data attuale. Dopo il salvataggio, il **Profilo** modificato/nuovo può essere attivato in **AAPS** con un normale [Cambio profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).

![Clonare i record del database](../images/v4/Profiles/Nightscout_Profile_Editor.PNG)

(your-aaps-profile-compare-profiles)=
### Confrontare due profili

Puoi anche usare l'[Assistente profilo](#aaps-screens-profile-helper) (menu ☰ → **Assistente profilo**) per confrontare due profili o due cambi profilo diversi (la percentuale di uno dei tuoi profili usata in precedenza in un [cambio profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)).

![Assistente profilo 1](../images/v4/Profiles/ProfileHelper1.png)

1. Assicurati di essere nella scheda **Profilo 1**.
2. In **Tipo profilo** seleziona "Profilo disponibile" per scegliere tra tutti i **Profili** salvati.
3. Scegli il **Profilo** da cui vuoi partire per il confronto.
4. Passa alla scheda **Profilo 2**.
5. In **Tipo profilo** seleziona "Cambio profilo" per scegliere nella cronologia di tutti i tuoi **Cambi profilo**.
6. Scegli il **Cambio profilo** con cui vuoi confrontarlo.
7. Apri la scheda **Confronto**. Viene mostrato il confronto dei due profili (vedi lo screenshot qui sotto).

![Assistente profilo 2](../images/v4/Profiles/ProfileHelper2.png)
