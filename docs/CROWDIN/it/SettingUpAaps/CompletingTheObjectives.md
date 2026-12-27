# Obiettivi

**AAPS** ha una serie di **Obiettivi** da completare. Ti aiutano a passare dal semplice loop aperto al loop chiuso ibrido e a tutte le funzioni di **AAPS**. Completare gli **Obiettivi** serve a far sì che tu abbia:

* configurato correttamente tutto il tuo sistema **AAPS**;
* imparato le funzioni essenziali di **AAPS**;
* una conoscenza di base di ciò che il tuo sistema può fare, per sentirti sicuro quando usi **AAPS**.

Quando installi **AAPS** per la prima volta, devi completare ogni obiettivo prima di passare al successivo. Le nuove funzioni si sbloccano a poco a poco, man mano che avanzi negli **Obiettivi**.

Gli **Obiettivi da 1 a 8** ti guidano dalla configurazione di **AAPS** sul tuo smartphone fino al loop chiuso ibrido "di base". Ci vorranno circa 6 settimane per completarlo. Puoi arrivare fino all'**Obiettivo 5** con un micro virtuale (e, nel frattempo, con un altro metodo per erogare l'insulina). Gli **Obiettivi 9 e 10** servono a mettere alla prova le funzioni più avanzate di **AAPS**, per controllare meglio il tuo diabete. Richiedono fino a 3 mesi, forse di più. Per maggiori dettagli sulla suddivisione stimata dei tempi vedi: [Quanto tempo ci vorrà?](#preparing-how-long-will-it-take)

Oltre ad avanzare negli **Obiettivi**, se necessario puoi anche annullare i tuoi progressi e [tornare a un obiettivo precedente](#CompletingTheObjectives-go-back-in-objectives).

## Fai il backup delle impostazioni

```{admonition} Note
:class: note

Dopo aver completato ogni **Obiettivo** è consigliato esportare le impostazioni di **AAPS**!
```

Ti consigliamo vivamente di [esportare le impostazioni](../Maintenance/ExportImportSettings.md) dopo ogni obiettivo completato, per non perdere i progressi fatti in **AAPS**. L'esportazione crea un **file delle impostazioni** (.json) che va salvato in uno o più posti sicuri (per esempio Google Drive, disco fisso, allegato e-mail _ecc._). Così i progressi fatti in **AAPS** sono al sicuro. Se perdi il telefono o cancelli per errore i tuoi progressi, puoi ricaricare il file json in **AAPS** importando un file delle impostazioni recente. Un **file delle impostazioni** di backup serve anche quando hai bisogno di un nuovo smartphone per **AAPS**, per qualsiasi motivo (aggiornamento, telefono perso o rotto _ecc._).

Il file delle **impostazioni** salva non solo i tuoi progressi negli **Obiettivi**, ma anche tutte le impostazioni di **AAPS**, come il **bolo massimo** _ecc._

Se non hai un backup delle impostazioni e succede qualcosa al tuo smartphone con **AAPS**, dovrai ricominciare gli **Obiettivi** dall'inizio. Avanzare negli **Obiettivi** richiede tempo. Dover rifare tutto, per esempio perché hai perso lo smartphone, è una situazione da evitare.

(objectives-objective1)=
## Obiettivo 1: Impostazione della visualizzazione e del monitoraggio, analisi di basali e rapporti

L'**Obiettivo 1** richiede di impostare la tua configurazione tecnica di base in **AAPS**. Non puoi andare avanti finché questo passo non è completato.

- Seleziona il CGM/FGM giusto in [Configurazione → Sorgente Glicemia](#Config-Builder-bg-source). Per maggiori informazioni vedi [CGM compatibili](../Getting-Started/CompatiblesCgms.md) (Sorgente Glicemia).
- Seleziona il micro giusto in [Configurazione → Micro](#Config-Builder-pump), così il tuo micro può comunicare con **AAPS**. Seleziona il **micro virtuale** se usi un modello di micro senza un driver **AAPS** per il loop, oppure se vuoi svolgere i primi **Obiettivi** usando un altro sistema per erogare l'insulina. Per maggiori informazioni vedi [Micro compatibili](../Getting-Started/CompatiblePumps.md).
- Se usi Nightscout:
  - Segui le istruzioni nella pagina [Nightscout](../SettingUpAaps/Nightscout.md) per assicurarti che **Nightscout** possa ricevere e mostrare i dati di **AAPS**.
  - Nota: l'URL in **NSClientV3** deve essere **_senza_ "/api/v1/"** alla fine - vedi [Impostazioni → NSClientV3](#Preferences-nsclient).
- Se usi Tidepool:
  - Segui le istruzioni nella pagina [Tidepool](../SettingUpAaps/Tidepool.md) per assicurarti che **Tidepool** possa ricevere e mostrare i dati di **AAPS**.

Nota: *Può essere necessario aspettare la prossima lettura della glicemia del sensore prima che **AAPS** la riconosca.*

(objectives-objective2)=
## Obiettivo 2: Impara a controllare AAPS

L'**Obiettivo 2** richiede di svolgere vari "compiti", come mostra lo screenshot qui sotto. Ogni compito mostra il suo stato (**1**): la scritta arancione "**Non ancora completato**" diventa "**Completato, ben fatto!**" appena **AAPS** registra l'azione. Tocca **Suggerimento** (**2**) sotto un compito per aprire la documentazione relativa, se non conosci ancora quell'azione.

![Screenshot dell'obiettivo 2](../images/objectives/Objective2_V2_5.png)

I compiti per completare l'**Obiettivo 2** sono:
- Imposta il tuo **Profilo** al 90% per una durata di 10 minuti.
  - _Suggerimento_: tocca il nome del tuo Profilo nella schermata principale per aprire la schermata del **Profilo**, poi usa il pulsante **Attiva** (▶) e imposta percentuale e durata. Maggiori informazioni in [Cambio profilo e Percentuale del profilo](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).
  - _Nota_: **AAPS** non accetta velocità basali inferiori a 0,05 U/h. Se il tuo **Profilo** contiene velocità di 0,05 U/h o meno, prima di svolgere questo compito devi creare un **Profilo** temporaneo con velocità basali più alte. Dopo aver completato questo compito, torna al tuo **Profilo** normale.
- Simula la "doccia" [disconnettendo il micro](#AapsScreens-loop-status) in **AAPS** per 1 ora.
  - _Suggerimento_: tocca il cerchio della glicemia nella schermata principale per aprire la finestra del Loop, poi scegli una durata sotto **Disconnetti micro**.
- Termina la "doccia" riconnettendo il micro.
  - _Suggerimento_: premi l'icona "disconnesso" per riaprire la finestra del loop e scegli **Riconnetti micro**.
- Imposta un [**Target Temporaneo**](../DailyLifeWithAaps/TempTargets.md) personalizzato con una durata di 10 minuti.
  - _Suggerimento_: premi l'intervallo target nella schermata principale per aprire la schermata del target temporaneo.
- Mostra il contenuto del plugin **Loop**.
  - _Suggerimento_: apri **Configurazione → Loop** e tocca "**Apri plugin**".
- Scorri o ingrandisci il grafico della glicemia per vedere intervalli di tempo più lunghi o più brevi.


(objectives-objective3)=
## Objective 3: Prove your knowledge

L'**Obiettivo 3** richiede di superare un esame a risposta multipla, pensato per verificare la tua conoscenza di **AAPS**.

Per alcuni utenti l'**Obiettivo 3** è il più difficile da completare. Leggi la documentazione di **AAPS** insieme alle domande. Se sei davvero bloccato dopo aver cercato nella documentazione di **AAPS**, cerca "Objective 3" nel gruppo [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) o [Discord](https://discord.gg/4fQUWHZ4Mw) (è probabile che la tua domanda sia già stata fatta, e che il gruppo abbia già risposto). Questi gruppi possono darti suggerimenti cordiali oppure indicarti la parte giusta della documentazione di **AAPS**.

Nel frattempo:
- Per ridurre il numero di notifiche e di decisioni (velocità basali temporanee) che ti vengono chieste in loop aperto, imposta un intervallo target ampio nel tuo **Profilo**, _ad es._ 90 - 150 mg/dl oppure 5,0 - 8,5 mmol/l.
- Di notte potresti impostare un limite superiore più largo, o anche disattivare il loop aperto.

Per andare avanti con l'**Obiettivo 3**, tocca una riga di domanda per aprirla. Leggi con attenzione ogni domanda e seleziona la tua risposta (o le tue risposte).

Per ogni domanda, le risposte corrette possono essere più di una! Se scegli una risposta sbagliata, la domanda viene bloccata per 1 ora prima che tu possa tornare a rispondere di nuovo. Fai attenzione: la volta successiva l'ordine delle risposte può essere cambiato. Serve a farti leggere con attenzione e capire davvero se ogni risposta è giusta o no.

```{admonition} __What happens if new question(s) are added to an Objective when I update to a newer version of AAPS?__
:class: note
Ogni tanto vengono aggiunte a **AAPS** nuove funzioni che possono richiedere una nuova domanda negli **Obiettivi**, in particolare nell'**Obiettivo 3**. Per questo motivo ogni nuova domanda aggiunta all'**Obiettivo 3** viene segnata come "incompleta", perché **AAPS** ti chiede di rispondere. Non preoccuparti: ogni **Obiettivo** è indipendente, quindi **non perdi le funzioni già attive di AAPS**, a patto che gli altri **Obiettivi** restino completati.
```

## Obiettivo 4: Avvio in un loop aperto

Lo scopo dell'**Obiettivo 4** è capire ogni quanto **AAPS** confronta la velocità basale con i valori di glicemia e raccomanda modifiche della basale temporanea. In questo **Obiettivo** attiverai per la prima volta il loop aperto e accetterai 20 modifiche proposte della velocità basale temporanea. Se serve, le applicherai a mano sul tuo micro. Osserverai anche l'effetto dei [**Target Temporanei**](../DailyLifeWithAaps/TempTargets.md). Se non sai ancora come impostare una basale temporanea in **AAPS**, guarda le azioni del micro nel foglio **Gestisci** ([Dov'è finita la scheda Azioni?](#screens-action-tab)).

Il tempo minimo per completare questo obiettivo: **7 giorni**. È un tempo di attesa obbligatorio. Non puoi passare al prossimo **Obiettivo** prima, anche se hai già applicato tutte le modifiche della basale.

- Seleziona il loop aperto toccando il cerchio della glicemia nella schermata principale (vedi [Stato loop](#AapsScreens-loop-status)) e scegliendo **Loop aperto** come modalità di esecuzione.
- Esegui manualmente almeno 20 suggerimenti di basale temporanea nell'arco di 7 giorni: inseriscili nel tuo micro (fisico) e conferma in AAPS di averli accettati. Controlla che queste modifiche della basale compaiano in **AAPS** e in **Nightscout**.
- Usa i [**Target Temporanei**](../DailyLifeWithAaps/TempTargets.md) quando serve. Dopo aver trattato un'ipoglicemia, usa il target temporaneo predefinito "Ipoglicemia" per evitare che il sistema corregga troppo durante la risalita.
- Se a questo punto sei ancora in [Modalità semplice](#preferences-simple-mode), è probabilmente il momento giusto per disattivarla.

Per ridurre il numero di modifiche della basale proposte in loop aperto, puoi sempre usare i consigli descritti nell'[**Obiettivo 3**](#objectives-objective3). Inoltre puoi cambiare la percentuale minima per le modifiche raccomandate della basale con l'impostazione "**Cambio minimo modalità aperta**" in **Impostazioni → Loop**. Più alto è il valore, meno notifiche di cambio riceverai.

![Cambio minimo richiesto in loop aperto](../images/objectives/OpenLoop_MinimalRequestChange2.png)

```{admonition} Note
:class: note

Non devi eseguire ogni singola raccomandazione del sistema!
```
(objectives-objective5)=
## Obiettivo 5: Comprensione del tuo loop aperto, incluse le relative raccomandazioni sulle basali temporanee

Con l'**Obiettivo 5** inizierai a capire come vengono ricavate le raccomandazioni sulla basale temporanea. Questo include la [determinazione della logica della basale](#aaps-screens-how-predictions-become-a-dosing-decision), l'analisi dell'effetto osservando le [linee di previsione nella **Panoramica di AAPS**](#aaps-screens-prediction-lines) (o in Nightscout) e la lettura dei calcoli dettagliati nella schermata del plugin **OpenAPS SMB** (**Configurazione → APS → Apri plugin**).

Tempo stimato per completare questo obiettivo: **7 giorni**.

Questo **Obiettivo** richiede di determinare e impostare il valore della "Velocità basale massima" (max-basal), come descritto in [OpenAPS-features](#Open-APS-features-max-u-h-a-temp-basal-can-be-set-to). Puoi impostare questo valore in [Impostazioni → OpenAPS SMB](#Preferences-openaps-smb-settings). In [modalità semplice](#preferences-simple-mode), **AAPS** imposta questo valore da solo e non devi cambiarlo. Se usi ancora un micro virtuale, assicurati che questa impostazione di sicurezza sia attiva sia in **AAPS** sia nel tuo micro.

Finché non ti senti sicuro dei calcoli e delle impostazioni di **AAPS**, potresti impostare il [target glicemico del **Profilo**](#profile-glucose-targets) più alto del solito. Puoi provare a regolare il **target glicemico** del tuo **Profilo** con un intervallo più stretto (diciamo 1 mmol/l o meno [20 mg/dl o meno] di ampiezza) e osservare il comportamento che ne risulta.

![Segnale di stop](../images/sign_stop.png)

```{admonition} If you have been using a virtual pump, change to a real insulin pump now!
:class: note

Se sei in loop aperto con un micro virtuale, **fermati qui**. Premi **Verifica** alla fine di questo **Obiettivo** solo dopo essere passato a un micro "vero" che eroga insulina.

```

![vuoto](../images/blank.png)

(objectives-objective6)=
## Obiettivo 6: Avvio della chiusura del loop con sospensione a glicemia bassa

![Segnale di avvertimento](../images/sign_warning.png)
```{admonition} Closed loop will not correct high **BG** values in **Objective 6** as it is limited to **Low Glucose Suspend** only!
:class: note
Dovrai comunque correggere da solo i valori di glicemia alta (a mano, con correzioni dal micro o dalla penna)!
```

Con l'**Obiettivo 6** chiuderai il loop e attiverai la modalità **Sospensione a glicemia bassa (LGS)**, mentre il [max IOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) è impostato a zero. Per completare questo **obiettivo** devi restare 5 giorni in modalità LGS. Usa questo tempo per controllare che le impostazioni del tuo **Profilo** siano precise e che gli eventi LGS non scattino troppo spesso.

Tempo minimo per completare questo obiettivo: **5 giorni**. È un tempo di attesa obbligatorio. Non puoi passare al prossimo **Obiettivo** prima che questo tempo sia trascorso.

È fondamentale che il tuo **Profilo** attuale (basale, ISF, IC) sia stato ben collaudato prima di chiudere il loop in modalità **LGS**. Impostazioni del **Profilo** sbagliate possono portarti in ipoglicemia, e dovrai trattarla a mano. Un **Profilo** preciso aiuta a ridurre i trattamenti per glicemia bassa durante i 5 giorni.

**Se hai ancora ipoglicemie frequenti o gravi, valuta di rivedere il [DIA del tuo tipo di insulina](#Config-Builder-insulin-dia), la basale, l'ISF e i rapporti dei carboidrati.** Nel gruppo [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) o [Discord](https://discord.gg/4fQUWHZ4Mw) se ne discute molto.


Durante l'**Obiettivo 6**, **AAPS** porta a zero l'impostazione maxIOB. **Questa modifica termina quando passi all'Obiettivo 7.**

Quindi, nell'**Obiettivo 6**, se la glicemia del sensore scende, **AAPS** riduce per te l'erogazione di insulina basale. Ma se la glicemia del sensore sale, **AAPS** aumenta la velocità basale sopra il valore del tuo **Profilo** solo se la **basale IOB** è negativa a causa di un **LGS** precedente. Altrimenti **AAPS** non aumenta la basale oltre il valore del tuo profilo attuale, anche se la glicemia sale. Questa cautela serve a evitare le ipoglicemie mentre impari a usare **AAPS**.

**Di conseguenza, devi gestire i valori di glicemia alta con boli di correzione manuali.**

- Se il tuo IOB è negativo (vedi lo screenshot qui sotto), nell'**Obiettivo 6** può partire una velocità basale temporanea (TBR) > 100%.

![Esempio di IOB negativo](../images/objectives/Objective6_negIOB.png)

- Imposta l'intervallo target un po' più alto di quello che useresti di solito, per sicurezza e per avere un margine.
- Attiva la modalità "Sospensione a glicemia bassa" toccando il cerchio della glicemia nella schermata principale e scegliendo **Sospensione a glicemia bassa (LGS)** come modalità di esecuzione.
- Osserva le basali temporanee attive guardando il testo turchese della basale nella schermata principale (OVERVIEW) o la basale turchese disegnata nel grafico della schermata principale.
- Per un certo periodo potresti avere picchi dopo aver trattato un'ipoglicemia, senza che il sistema possa aumentare la basale durante la risalita.

(objectives-objective7)=
## Obiettivo 7: Regolazione del loop chiuso, aumento di maxIOB sopra 0 e abbassamento graduale dei target glicemici

Per completare l'**Obiettivo 7** devi chiudere il loop e alzare il [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over). **maxIOB** è stato azzerato automaticamente nell'**Obiettivo 6**, a causa della modalità Sospensione a glicemia bassa. Ora non è più così. **AAPS** inizia a usare il valore maxIOB che hai definito per correggere i valori di glicemia alta. In [modalità semplice](#preferences-simple-mode), **AAPS** imposta maxIOB da solo e non devi cambiarlo.

Tempo minimo per completare questo obiettivo: **1 giorno**. È un tempo di attesa obbligatorio. Non puoi passare al prossimo **Obiettivo** finché questo periodo non è trascorso.

- Seleziona **Loop chiuso** toccando il cerchio della glicemia nella schermata principale (vedi [Stato loop](#AapsScreens-loop-status)) e scegliendo **Loop chiuso** come modalità di esecuzione. Resta in **Loop chiuso** per 1 giorno.

- Alza piano il tuo 'IOB massimo per SMB' (in OpenAPS si chiama 'max-iob') sopra 0, finché trovi le impostazioni più adatte a te.

La raccomandazione predefinita per questa impostazione è "**bolo medio del pasto + 3 volte la basale massima giornaliera**", dove "basale massima giornaliera" è il valore orario più alto in qualsiasi fascia oraria della giornata.

![basale massima giornaliera](../images/MaxDailyBasal2.png)

Questa raccomandazione va vista come un punto di partenza. Se usi questa regola ma vedi che AAPS eroga troppa insulina quando la glicemia sale, potresti dover:
* abbassa il valore "IOB massimo per SMB";
* controlla le impostazioni del tuo **Profilo**, cambiando una sola cosa alla volta.

In alternativa, se sei molto insulino-resistente, alza il valore **maxIOB** con molta cautela.

Quando hai capito quanto **maxIOB** è adatto al tuo modo di usare il loop, abbassa i tuoi **target glicemici** al livello che desideri.

(objectives-objective8)=
## Obiettivo 8: Adatta basali e rapporti se necessario, quindi attiva Autosens

In questo **obiettivo** riesaminerai le prestazioni del tuo **Profilo** e userai la funzione [Autosens](#Open-APS-features-autosens) come indicatore di impostazioni sbagliate.

Tempo minimo per completare questo obiettivo: **7 giorni**. È un tempo di attesa obbligatorio. Non puoi passare al prossimo **Obiettivo** finché questo periodo non è trascorso.

Attiva [Autosens](../DailyLifeWithAaps/KeyAapsFeatures.md) per 7 giorni (in [modalità semplice](#preferences-simple-mode) è attivo di default) e osserva la [linea bianca nel grafico della **Panoramica**](#AapsScreens-section-g-additional-graphs): mostra la tua sensibilità all'insulina che sale o scende per sport, ormoni ecc. Tieni d'occhio la schermata del plugin **OpenAPS SMB** (**Configurazione → APS → Apri plugin**), dove **AAPS** adatta di conseguenza sensibilità, basali e target.

È un buon momento per rivedere le tue impostazioni di [Rilevamento sensibilità](#Config-Builder-sensitivity-detection). Puoi vedere la tua sensibilità nella schermata principale, in un [grafico aggiuntivo](#AapsScreens-section-g-additional-graphs).

Inoltre puoi usare [Autotune](#autotune-how-autotune-calculates-adjustments) una tantum per controllare che le tue basali siano ancora precise, oppure fare un test tradizionale della basale.

(objectives-objective9)=
## Obiettivo 9: Abilitazione di funzioni oref1 aggiuntive per l'uso diurno, come il super micro bolo (SMB)

Nell'**Obiettivo 9** affronterai e userai il **"Super Micro Bolo (SMB)"**, una funzione centrale. Dopo le letture obbligatorie avrai capito bene cosa sono gli SMB, come funzionano e perché, dopo un SMB, la basale viene messa temporaneamente a zero (zero-temping).

Tempo minimo per completare questo obiettivo: **28 giorni**. È un tempo di attesa obbligatorio. Non puoi passare all'Obiettivo successivo prima che sia passato questo tempo.

- La [sezione SMB di questa documentazione](#Open-APS-features-super-micro-bolus-smb) e la [parte su oref1 nella documentazione di openAPS](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html) sono letture obbligatorie per capire gli **SMB** e il concetto di **zero-temping**.
- Poi puoi [alzare il maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) per far funzionare meglio gli **SMB**. Ora maxIOB include tutto l'**IOB**, non solo la basale accumulata. Questa soglia sospende gli **SMB** finché l'IOB non scende sotto questo valore (_ad es._ se **maxIOB** è 7 U e fai un bolo di 8 U per coprire un pasto: gli SMB restano in pausa e non vengono erogati finché l'**IOB** non scende sotto 7 U). Un buon punto di partenza è impostare **maxIOB** = **bolo medio del pasto + 3 volte la basale massima giornaliera**, dove "basale massima giornaliera" è il valore orario più alto in qualsiasi fascia oraria della giornata. Vedi l'[obiettivo 7](#objectives-objective7) come riferimento.
- Valuta la velocità di assorbimento dei carboidrati e pensa di cambiare il parametro "min_5m_carbimpact" in [Impostazioni → Impostazioni assorbimento → min_5m_carbimpact](#Preferences-min_5m_carbimpact) se ti sembra troppo lento o troppo veloce.

(objectives-objective10)=
## Obiettivo 10: Automazione

Le **Automazioni** diventano disponibili quando inizi l'**Obiettivo 10**.

Tempo minimo per completare questo obiettivo: **28 giorni**. È un tempo di attesa obbligatorio. Non puoi passare all'Obiettivo successivo prima che sia passato questo tempo.

Leggi prima la pagina di documentazione [Automazioni](../DailyLifeWithAaps/Automations.md).

Crea la regola di automazione più semplice; per esempio, fai partire una notifica Android tra pochi minuti:
- Apri **Gestisci → Automazione** e tocca il pulsante **+** (**Aggiungi regola**).
- Inserisci un **Nome task**, per esempio "La mia prima notifica di automazione".
- Sotto **Condizione**, tocca "**MODIFICA**".
  - Tocca "**Aggiungi trigger**" e seleziona "**Ora**". **AAPS** crea una voce per oggi all'ora attuale.
  - Cambia l'ora in modo che scatti tra pochi minuti.
  - Tocca l'icona **Salva** (in alto a destra) per tornare alla regola.
- Sotto **Azione**, tocca "**AGGIUNGI**" e seleziona "**Notifica**".
  - Scrivi un messaggio nella scheda dell'azione, per esempio "La mia prima automazione".
- Tocca l'icona **Salva** (in alto a destra) e controlla che la regola sia **Abilitato**.
- Aspetta che l'orario faccia partire la notifica (a seconda del telefono può arrivare con qualche minuto di ritardo)

Poi puoi provare a creare un'**Automazione** più utile. La pagina di documentazione offre alcuni esempi, e nel gruppo [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) puoi cercare screenshot di "Automation". Nella community [Discord](https://discord.gg/4fQUWHZ4Mw) c'è anche un canale dedicato.

Per esempio, se ogni mattina fai la stessa colazione alla stessa ora prima di scuola o lavoro, puoi creare un'**Automazione** come "target-prima-colazione" che imposta un **Target Temporaneo** un po' più basso 30 minuti prima di fare colazione. In questo caso la tua condizione conterrà probabilmente un "Tempo ricorrente", cioè la scelta di alcuni giorni della settimana (lunedì, martedì, mercoledì, giovedì, venerdì) e di un orario preciso (06:30). L'azione sarà "Avvia target temporaneo" con un valore target più basso del solito e una durata di 30 minuti.

## Quando tutti gli obiettivi sono completati

Quando hai raggiunto tutti gli **Obiettivi**, l'elenco mostra ognuno con una spunta e la data in cui l'hai raggiunto. La voce **Obiettivi** scompare dalla navigazione in basso; puoi comunque aprire l'elenco con **Configurazione → Vincoli → Obiettivi → Apri plugin**.

![Tutti gli obiettivi raggiunti](../images/objectives/objectives_completed.png)

Premi "**Di Più**" sotto un obiettivo per rivederne i compiti:

![Dettagli di un obiettivo raggiunto](../images/objectives/objective_1_details.png)

(CompletingTheObjectives-go-back-in-objectives)=
## Tornare indietro negli obiettivi

Se per qualche motivo vuoi tornare indietro negli **Obiettivi**, apri l'**Obiettivo** finito con "**Di Più**" e tocca "**Reset stato completato**":

![Tornare indietro negli obiettivi](../images/objectives/Objective_ClearFinished.png)

Allo stesso modo, puoi riavviare l'**Obiettivo** su cui stai lavorando con "**Reset stato avviato**".
