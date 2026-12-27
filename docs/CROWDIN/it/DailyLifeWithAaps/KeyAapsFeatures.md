# Funzioni principali di AAPS

## Modalità loop

Lo stato del loop è mostrato nella schermata principale con una delle icone qui sotto.

**AAPS** offre diverse modalità loop, come Loop chiuso (1), Sospensione a glicemia bassa (LGS - 2) e Loop aperto (3).

Vedi [Le schermate di AAPS > La schermata principale > Stato loop](#AapsScreens-loop-status) per sapere come scegliere la modalità loop e per le altre icone nell'immagine (da 4 a 6).

![Stato loop](../images/main/main_loop_status.png)

(KeyAapsFeatures-OpenLoop)=

### Loop aperto

**AAPS** valuta di continuo tutti i dati disponibili (IOB, COB, glicemia...) e fa suggerimenti di trattamento (basali temporanee) su come adattare la terapia, se serve.

I suggerimenti non vengono eseguiti in automatico (come nel loop chiuso). I suggerimenti devono essere eseguiti a mano da te sul micro (se usi il micro virtuale) oppure con un pulsante se **AAPS** è collegato a un micro reale.

Quando **AAPS** ha un suggerimento, nella navigazione in basso della schermata principale compare una voce **Loop** con un punto verde. Premila per leggere il suggerimento ("Accetta nuova basale temporanea") con velocità, durata e motivo, poi premi **Esegui** per applicarlo:

![Suggerimento del loop aperto con il pulsante Esegui](../images/screens/loop_tab.png)

Un suggerimento è valido solo per pochi minuti. Se ha più di circa 9 minuti, o se nel frattempo il loop è stato sospeso o il micro scollegato, **AAPS** lo rifiuta e non viene inviato nulla al micro (*"Questo suggerimento è troppo vecchio. Nulla è stato inviato al micro. Attendi il prossimo."*). Aspetta il prossimo suggerimento.

Questa opzione serve per imparare come funziona **AAPS** o se usi un micro non supportato. Sarai in Loop aperto, qualunque scelta tu faccia qui, fino alla fine dell'**[Obiettivo 5](#objectives-objective5)**.

(KeyAapsFeatures-LGS)=

### Sospensione a glicemia bassa (LGS)

In questa modalità [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) è impostato a zero.

Significa che se la glicemia sta scendendo, **AAPS** può ridurre la basale per te. Ma se la glicemia sta salendo, non viene fatta nessuna correzione automatica. Le tue basali restano uguali a quelle definite nel tuo **Profilo** attuale. Solo se l'IOB è negativo (per una precedente sospensione a glicemia bassa) viene data altra insulina per abbassare la **glicemia**.

Questa modalità è disponibile a partire dall'**[Obiettivo 6](#objectives-objective6)**.

Oltre a sceglierla tu, **AAPS** può passare da solo a questa modalità: mentre lavori all'**[Obiettivo 6](#objectives-objective6)**, e ogni volta che rileva letture di glicemia duplicate (vedi [Segnale di avviso glicemia](#aaps-screens-bg-warning-sign)).

(KeyAapsFeatures-ClosedLoop)=

### Loop chiuso

**AAPS** valuta di continuo tutti i dati disponibili (IOB, COB, glicemia...) e adatta in automatico il trattamento se serve (*cioè* senza altri interventi da parte tua) per raggiungere il [valore o intervallo target](#profile-glucose-targets) impostato (erogazione di boli, basale temporanea, sospensione dell'insulina per evitare un'ipoglicemia ecc.).

Il Loop chiuso lavora entro numerosi limiti di sicurezza, che puoi impostare uno per uno.

Il Loop chiuso è possibile solo se sei all'**[Obiettivo 7](#objectives-objective7)** o oltre e usi un micro supportato.

(autosens)= (Open-APS-features-autosens)=

## Autosens

- Autosens è un algoritmo che osserva le deviazioni della glicemia (positive/negative/neutre).
- Cerca di capire quanto sei sensibile o resistente in base a queste deviazioni.
- L'implementazione di oref in **OpenAPS** lavora su una combinazione di dati di 24 e di 8 ore. Usa quella delle due che è più sensibile.
- Se arrivi da oref1, probabilmente noterai che il sistema può essere meno dinamico nei cambiamenti, perché usa a seconda dei casi 24 o 8 ore di sensibilità.
- Cambiare una cannula o cambiare un profilo riporta il rapporto di Autosens al 100% (un cambio profilo in percentuale con durata non azzera Autosens).
- Autosens regola la tua basale e l'ISF (cioè imita ciò che fa uno spostamento del Profilo).
- Se mangi carboidrati in continuazione per molto tempo, Autosens è meno efficace in quel periodo, perché i carboidrati sono esclusi dal calcolo del delta della **glicemia**.
- Le deviazioni vengono convertite in un **rapporto di sensibilità** (una percentuale): un rapporto sotto il 100% significa che AAPS pensa che tu sia più sensibile all'insulina di quanto assume il tuo **Profilo** (quindi abbassa la basale effettiva e alza il valore ISF), mentre un rapporto sopra il 100% significa che sei più resistente (quindi alza la basale e abbassa il valore ISF).
- Di base questo rapporto resta tra 0,7 (70%, più sensibile) e 1,2 (120%, più resistente), così una serie di dati insoliti non può portare il tuo dosaggio troppo lontano dal tuo **Profilo**. Questi limiti si possono cambiare nelle impostazioni avanzate del rilevamento della sensibilità.
- Autosens e [Autotune](../AdvancedOptions/Autotune.md) affrontano lo stesso problema su scale di tempo diverse: Autosens corregge il tuo dosaggio *in tempo reale*, minuto per minuto, in base alle ultime 8-24 ore, mentre Autotune riscrive lentamente il tuo *Profilo* in base a settimane di storico. Usarli entrambi è normale e previsto: si completano, non si duplicano.

*Per la spiegazione tecnica completa dell'algoritmo autosens, vedi la [documentazione di Autosens di OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autosens.html).*

(Open-APS-features-super-micro-bolus-smb)=

## Super Micro Bolus (SMB)

**SMB**, abbreviazione di **Super micro bolus**, è una funzione di OpenAPS introdotta dal 2018 nell'algoritmo Oref1. A differenza di **AMA**, **SMB** non usa basali temporanee per controllare la glicemia, ma soprattutto **piccoli super micro boli**. Dove **AMA** aggiungerebbe 1,0 U di insulina con una basale temporanea, **SMB** eroga più super micro boli a piccoli passi, a **intervalli di 5 minuti**, per esempio 0,4 U, 0,3 U, 0,2 U e 0,1 U. Allo stesso tempo (per motivi di sicurezza) la basale effettiva viene impostata a 0 U/h per un certo periodo, per evitare un sovradosaggio (**'zero-temping'**). Così il sistema può correggere la glicemia più in fretta che con l'aumento della basale temporanea in **AMA**.

Grazie a SMB, per i pasti con soli carboidrati "lenti" può bastare dire al sistema la quantità di carboidrati prevista e lasciare il resto ad **AAPS**. Però questo può causare picchi post-prandiali (dopo i pasti) più alti, perché il pre-bolo non è possibile. Oppure, se serve anche con un pre-bolo, puoi fare un **bolo iniziale** che copre **solo in parte** i carboidrati (per esempio 2/3 della quantità stimata) e lasciare che **SMB** eroghi il resto dell'insulina.

![SMB sul grafico IOB](../images/SMBs.png)

Gli SMB sono mostrati sul [grafico IOB](#aaps-screens-iob) con triangoli blu. [Tieni premuto](#aaps-screens-graph-press-and-hold) sul grafico in corrispondenza di un triangolo per vedere quanta insulina è stata erogata, oppure usa la [Cronologia trattamenti](#aaps-screens-treatments).

Le funzioni di **SMB** contengono alcuni meccanismi di sicurezza:

1. **Dose singola massima di SMB**  
  La dose singola massima di SMB può essere solo il più piccolo tra questi valori:
  
        * valore corrispondente alla basale attuale (come regolata da autosens) per la durata impostata in "Max minuti di basale a cui limitare SMB", per esempio la quantità di basale dei prossimi 30 minuti, oppure
        * metà della quantità di insulina richiesta al momento, oppure
        * la parte rimanente del tuo valore maxIOB nelle impostazioni.
      

2. **Basali temporanee basse**  
  Le basali temporanee basse (chiamate 'low temp') o le basali temporanee a 0 U/h (chiamate 'zero-temp') vengono attivate più spesso con **SMB**. È voluto, per motivi di sicurezza, e non ha effetti negativi se il **Profilo** è impostato correttamente. Nel grafico principale, la curva dell'IOB (linea gialla sottile) dice più dell'andamento delle basali temporanee.

3. **Pasti non dichiarati**  
  Calcoli aggiuntivi per prevedere l'andamento della glicemia, per esempio con **UAM** (pasti non dichiarati). Anche senza carboidrati inseriti a mano, **UAM** può riconoscere in automatico un forte aumento della glicemia dovuto a pasti, adrenalina o altro, e provare a correggerlo con **SMB**. Per sicurezza funziona anche al contrario: può fermare l'SMB prima, se si verifica un calo improvviso e inatteso della glicemia. Per questo l'UAM dovrebbe essere sempre attivo insieme a SMB.

SMB non decide da solo che serve insulina: si basa sulle stesse previsioni miste della glicemia (glicemia finale, zero-temp, COB, UAM) descritte in [come AAPS trasforma le previsioni in una decisione di dosaggio](#aaps-screens-how-predictions-become-a-dosing-decision). SMB e zero-temping sono semplicemente i due strumenti che AAPS usa per agire su quella decisione.

**Per usare SMB devi aver iniziato l'[obiettivo 9](#objectives-objective9).**

Vedi anche la [documentazione oref1/SMB di OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html#understanding-super-micro-bolus-smb) per la spiegazione tecnica completa, oppure [le informazioni di Tim su SMB](https://www.diabettech.com/artificial-pancreas/understanding-smb-and-oref1/) per un testo scritto dalla comunità.

Le impostazioni di OpenAPS SMB sono descritte qui sotto.

(Open-APS-features-max-u-h-a-temp-basal-can-be-set-to)=

### Velocità basale massima

Questa impostazione di sicurezza determina la velocità basale temporanea massima che il micro può erogare. È noto anche come **max-basal**.

Il valore è in unità all'ora (U/h). Si consiglia di impostare un valore ragionevole. Un buon consiglio per impostare questo parametro è:

**MAX-BASAL = BASALE PIÙ ALTA x 4**

Per esempio, se la basale più alta nel tuo profilo è 0,5 U/h, puoi moltiplicarla per 4 e ottenere 2 U/h.

**AAPS** limita questo valore con un 'limite fisso' in base a [Impostazioni > Sicurezza > Età del paziente](#preferences-patient-type). I limiti fissi sono questi:

- Bambino: 2
- Adolescente: 5
- Adulto: 10
- Adulto insulino-resistente: 12
- Gravidanza: 25

*Vedi anche la [panoramica dei limiti fissi](#Open-APS-features-overview-of-hard-coded-limits).*

(Open-APS-features-maximum-total-iob-openaps-cant-go-over)=

### IOB massimo per SMB

Questo valore determina l'**insulina attiva (IOB)** massima (basale e bolo) sotto la quale **AAPS** resta quando lavora in loop chiuso. È noto anche come **maxIOB**.

Se l'IOB attuale (per esempio dopo un bolo del pasto) supera il valore definito, il loop smette di erogare insulina finché l'IOB non scende sotto il valore.

Un buon punto di partenza per questo parametro è:

      maxIOB = bolo medio del pasto + 3x la basale massima giornaliera
    

Fai attenzione e vai con pazienza quando regoli il tuo **max-IOB**. È diverso per ognuno e può dipendere anche dalla dose totale giornaliera (TDD) media.

**AAPS** limita questo valore con un 'limite fisso' in base a [Impostazioni > Sicurezza > Età del paziente](#preferences-patient-type). I limiti fissi sono questi:

- Bambino: 7
- Adolescente: 13
- Adulto: 22
- Adulto insulino-resistente: 30
- Gravidanza: 70

*Vedi anche la [panoramica dei limiti fissi](#Open-APS-features-overview-of-hard-coded-limits).*

Nota: quando usi **SMB**, il **max-IOB** si calcola in modo diverso che in AMA. In **AMA**, maxIOB è un parametro di sicurezza per l'**IOB** basale, mentre in modalità SMB include anche l'IOB del bolo.

### Usa sensibilità dinamica

Questa è la funzione [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Quando è attiva, compaiono nuove impostazioni. Le impostazioni sono spiegate nella pagina [DynamicISF](#dyn-isf-preferences).

### Usa Autosens

Questa è la funzione [Autosens](#Open-APS-features-autosens). Quando usi DynamicISF non puoi usare Autosens, perché sono due algoritmi diversi che modificano la stessa variabile (la sensibilità).

Autosens osserva le deviazioni della glicemia (positive/negative/neutre). Cerca di capire quanto sei sensibile o resistente in base a queste deviazioni e regola di conseguenza la basale e l'ISF.

Quando è attiva, compaiono nuove impostazioni.

#### La sensibilità aumenta il target

Se questa opzione è attiva, il rilevamento della sensibilità (autosens) può alzare il target quando rileva sensibilità (sotto il 100%). In questo caso il tuo target viene alzato della percentuale di sensibilità rilevata.

Se il target viene modificato dal rilevamento della sensibilità, è mostrato con uno sfondo verde nella schermata principale.

![Target modificato da autosens](../images/main/main_target_modified_by_autosens.png)

Questa impostazione è disponibile quando è attiva una tra "Usa sensibilità dinamica" e "Usa Autosens".

#### La resistenza abbassa il target

Se questa opzione è attiva, il rilevamento della sensibilità (autosens) può abbassare il target quando rileva resistenza (sopra il 100%). In questo caso il tuo target viene abbassato della percentuale di resistenza rilevata.

Questa impostazione è disponibile quando è attiva una tra "Usa sensibilità dinamica" e "Usa Autosens".

### Abilita SMB

Attivala per usare la funzione SMB. Se è disattivata, non verrà erogato nessun **SMB**. Mentre è in esecuzione una [scena](Scenes.md) che imposta gli SMB, è la scena a decidere e una nota sotto questa impostazione lo dice; l'impostazione vale di nuovo quando la scena termina.

Quando è attiva, compaiono nuove impostazioni.

(Open-APS-features-enable-smb-with-high-temp-targets)=

#### Abilita SMB con target temporanei "alti"

Se questa impostazione è attiva, gli **SMB** vengono erogati anche quando hai scelto un **Target Temporaneo** alto (da 100 mg/dl o 5,6 mmol/l in su, qualunque sia il target del **Profilo**). Attivala con cautela: gli **SMB** possono diventare troppo aggressivi se le tue impostazioni non sono ben tarate o se il tuo **Profilo** varia spesso (per esempio nei bambini).

Quando questa impostazione è disattivata, un **Target Temporaneo** alto disattiva gli **SMB**. Per esempio, se questa opzione è disattivata, gli **SMB** si possono disabilitare impostando un **Target Temporaneo** da 100 mg/dl o 5,6 mmol/l in su. Questa opzione disabilita gli **SMB** anche se un'altra condizione cerca di abilitarli, tranne con un **Target Temporaneo** basso come **Pasto a breve** (o qualsiasi **Target Temporaneo** da 98 mg/dl o 5,4 mmol/l in giù), che può comunque erogare **SMB** per portare la **glicemia** verso il target.

Questa impostazione non attiva **SMB** da sola. Con un target temporaneo alto, **SMB** viene erogato solo se anche una delle altre impostazioni qui sotto (per esempio **Abilita SMB sempre** o **Abilita SMB con COB**) lo permette.

(Open-APS-features-enable-smb-always)=

#### Abilita SMB sempre

Se questa impostazione è attiva, SMB è sempre abilitato (indipendentemente da COB, target temporanei o boli). Se questa impostazione è attiva, le altre impostazioni di abilitazione qui sotto non hanno effetto. Però, se **Abilita SMB con target temporanei "alti"** è disattivata e c'è un target temporaneo alto, gli SMB sono disabilitati.

Questa impostazione è disponibile solo se **AAPS** rileva che usi una [sorgente di dati glicemia affidabile](#GettingStarted-TrustedBGSource), con filtri avanzati. FreeStyle Libre 1 non è considerato una sorgente affidabile, per il rischio che ripeta all'infinito vecchi dati di glicemia se il sensore si guasta.

I dati rumorosi potrebbero far credere ad **AAPS** che la glicemia stia salendo molto in fretta, e quindi portare all'erogazione di SMB non necessari. Per saperne di più su rumore e smoothing dei dati, vedi [qui](../CompatibleCgms/SmoothingBloodGlucoseData.md).

#### Abilita SMB con COB

Se questa impostazione è attiva, SMB è abilitato quando i CHO attivi (COB) sono maggiori di 0.

Questa impostazione non è visibile se "Abilita SMB sempre" è attivo.

#### Abilita SMB con target temporanei "bassi"

Se questa impostazione è attiva, SMB è abilitato quando è impostato un target temporaneo (pasto a breve, attività, ipo, personalizzato). Se questa impostazione è attiva ma **Abilita SMB con target temporanei "alti"** è disattivata, SMB è abilitato con un target temporaneo basso (98 mg/dl o 5,4 mmol/l in giù) ma disabilitato con un target temporaneo alto.

Questa impostazione non è visibile se "Abilita SMB sempre" è attivo.

#### Abilita SMB dopo i CHO

Se è attiva, SMB è abilitato per 6 ore dopo la dichiarazione dei carboidrati, anche se i CHO attivi (COB) sono arrivati a 0.

Per sicurezza, questa impostazione è disponibile solo se **AAPS** rileva che usi una sorgente di dati glicemia affidabile. Non è visibile se "Abilita SMB sempre" è attivo.

Questa impostazione è disponibile solo se **AAPS** rileva che usi una [sorgente di dati glicemia affidabile,](#GettingStarted-TrustedBGSource) con filtri avanzati. FreeStyle Libre 1 non è considerato una sorgente affidabile, per il rischio che ripeta all'infinito vecchi dati di glicemia se il sensore si guasta.

I dati rumorosi potrebbero far credere ad **AAPS** che la glicemia stia salendo molto in fretta, e quindi portare all'erogazione di SMB non necessari. Per saperne di più su rumore e smoothing dei dati, vedi [qui](../CompatibleCgms/SmoothingBloodGlucoseData.md).  
Questa impostazione non è visibile se "Abilita SMB sempre" è attivo.

#### Intervallo SMB

Questa funzione limita la frequenza degli SMB. Questo valore determina il tempo minimo tra due SMB. Ricorda che il loop gira a ogni nuovo valore di glicemia (di solito ogni 5 minuti). Togli 2 minuti per dare al loop un po' di tempo in più per finire. Per esempio, se vuoi un SMB a ogni esecuzione del loop, imposta 3 minuti.

Valore predefinito: 3 min.

(Open-APS-features-max-minutes-of-basal-to-limit-smb-to)=

#### Max minuti di basale a cui limitare SMB

Questa è un'impostazione di sicurezza importante. Questo valore determina quanto SMB può essere erogato in base alla quantità di insulina basale in un dato tempo, quando è coperto dai CHO attivi (COB).

Un valore più alto permette a SMB di essere più aggressivo. Dovresti partire dal valore predefinito di 30 minuti. Dopo un po' di esperienza, aumenta il valore a passi di 15 minuti e osserva gli effetti su più pasti.

Si consiglia di non superare i 90 minuti, perché si arriverebbe a un punto in cui l'algoritmo potrebbe non riuscire a gestire un calo della glicemia con basale a 0 U/h ('zero-temp'). Imposta anche degli allarmi, soprattutto se stai ancora provando nuove impostazioni: ti avvisano ben prima di un'ipoglicemia.

Valore predefinito: 30 min.

#### Max minuti di basale a cui limitare SMB per UAM

Questa impostazione permette di regolare la forza di SMB durante UAM, quando non ci sono più carboidrati.

Valore predefinito: lo stesso di **Max minuti di basale a cui limitare SMB**.

Questa impostazione è visibile solo se "Abilita SMB" e "Abilita UAM" sono attivi.

(enable-uam)=

### Abilita UAM

Con questa opzione attiva, l'algoritmo SMB può riconoscere i pasti non dichiarati. È utile se dimentichi di dire ad **AAPS** i tuoi carboidrati, se li stimi male e la quantità inserita è sbagliata, o se un pasto con molti grassi e proteine dura più del previsto. Senza nessun inserimento di carboidrati, UAM può riconoscere un rapido aumento della glicemia causato da carboidrati, adrenalina ecc. e prova a correggerlo con gli SMB. Funziona anche al contrario: se la glicemia scende in fretta, può fermare gli SMB prima.

**Quindi UAM dovrebbe essere sempre attivato quando usi SMB.**

(key-aaps-features-minimal-carbs-required-for-suggestion)=

### Soglia carboidrati necessari

Grammi minimi di carboidrati per mostrare un avviso con il suggerimento di carboidrati. Ti verrà suggerito di mangiare altri carboidrati quando il progetto di riferimento rileva che servono carboidrati. In questo caso riceverai una notifica che puoi rimandare di 5, 15 o 30 minuti.

Se vuoi, le notifiche sui CHO richiesti possono essere inviate a Nightscout: in tal caso viene mostrato e trasmesso un avviso.

In ogni caso, i carboidrati necessari verranno mostrati nella sezione CHO attivi della schermata principale.

![Mostra i carboidrati necessari nella schermata principale](../images/main/main_screen_carbs_required.png)

### Impostazioni avanzate

Per il riferimento completo dei parametri (comprese le impostazioni non trattate qui), vedi la [documentazione di OpenAPS sulle preferenze e le impostazioni di sicurezza](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Usa sempre il delta medio breve** (invece del delta semplice) Se abiliti questa funzione, **AAPS** usa il delta medio breve della glicemia degli ultimi 15 minuti, che di solito è la media degli ultimi tre valori. Aiuta **AAPS** a essere più stabile con sorgenti di dati rumorose come xDrip e Libre.

**Moltiplicatore di sicurezza max basale giornaliera** Questo è un limite di sicurezza importante. Il valore predefinito (che difficilmente va cambiato) è 3. Significa che ad **AAPS** non sarà mai permesso impostare una basale temporanea superiore a 3 volte la basale oraria più alta programmata nel micro e/o nel profilo di chi lo usa. Esempio: se la tua basale più alta è 1,0 U/h e il moltiplicatore di sicurezza max basale giornaliera è 3, **AAPS** può impostare una basale temporanea massima di 3,0 U/h (= 3 x 1,0 U/h).

Valore predefinito: 3 (da non cambiare se non ne hai davvero bisogno e se non sai cosa stai facendo)

**Moltiplicatore di sicurezza basale corrente** Questo è un altro limite di sicurezza importante. Il valore predefinito (che anch'esso difficilmente va cambiato) è 4. Significa che ad **AAPS** non sarà mai permesso impostare una basale temporanea superiore a 4 volte la basale oraria corrente programmata nel micro e/o nel profilo di chi lo usa.

Valore predefinito: 4 (da non cambiare se non ne hai davvero bisogno e se non sai cosa stai facendo)

* * *

(Open-APS-features-auto-isf)=

## Auto ISF

**Auto ISF** è un algoritmo **sperimentale** per utenti esperti. Si basa su OpenAPS SMB e aggiunge regole che rendono il fattore di sensibilità all'insulina (ISF) più forte o più debole in base a come si comporta la tua glicemia.

È una funzione di sviluppo: si può attivare solo in una [build dev](../AdvancedOptions/DevBranch.md) con la **Engineering Mode** attiva. In una normale build di rilascio resta forzata su off e quindi non compare in **Configurazione → APS**. Completare gli [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md) non la sblocca.

Dopo averlo selezionato, le sue **Impostazioni** contengono quelle di OpenAPS SMB più un gruppo **Impostazioni AutoISF**:

- **Abilita AutoISF**: attiva le modifiche dell'ISF. Senza di essa, l'algoritmo si comporta come OpenAPS SMB.
- **AutoISF min** e **AutoISF max**: quanto debole e quanto forte può diventare l'ISF, come per i limiti di Autosens. Con il valore predefinito 1,0 l'effetto è disattivato.
- **Pesi**: ognuno governa una regola, e il valore predefinito 0,0 disattiva la regola. 
  - mentre la glicemia **accelera**, l'ISF viene rafforzato (più insulina);
  - mentre la glicemia **rallenta**, l'ISF viene indebolito (meno insulina);
  - mentre la glicemia è **sotto il target**, l'ISF viene indebolito;
  - mentre la glicemia è **sopra il target**, l'ISF viene rafforzato;
  - un peso **post-prandiale** e un peso **di durata** agiscono dopo i pasti e quando la glicemia resta alta a lungo.
- **Ratio di erogazione SMB** (con un minimo, un massimo e un intervallo di glicemia): quale parte dell'insulina necessaria può essere erogata come SMB.
- **Estensione range SMB massima**: di quale fattore si può superare il limite abituale della dimensione degli SMB ([max minuti di basale](#Open-APS-features-max-minutes-of-basal-to-limit-smb-to), 30 minuti come valore predefinito). Il valore predefinito 1 non cambia nulla; è possibile arrivare fino a 5. Aumenta questo valore sperimentale lentamente e con cautela.
- **Soglia IOB percentuale**: la percentuale di max IOB oltre la quale gli SMB vengono disabilitati.

    {admonition} Solo per utenti esperti
    :class: danger
    Con i valori predefiniti Auto ISF non cambia nulla. Ogni valore che alzi rende **AAPS** più aggressivo. Cambia un valore alla volta, a piccoli passi, e osserva il risultato per diversi giorni. Fai estrema attenzione con un **AutoISF max** sopra 2,5.

(Open-APS-features-advanced-meal-assist-ama)=

## Advanced Meal Assist (AMA)

AMA, abbreviazione di "advanced meal assist" (assistente avanzato ai pasti), è una funzione di OpenAPS del 2017 (oref0). OpenAPS Advanced Meal Assist (AMA) permette al sistema di alzare più in fretta la basale temporanea dopo un bolo del pasto, se inserisci i carboidrati in modo affidabile.

Trovi altre informazioni nella [documentazione di OpenAPS](https://newer-docs.readthedocs.io/en/latest/docs/walkthrough/phase-4/advanced-features.html#advanced-meal-assist-or-ama).

### Velocità basale massima (OpenAPS "max-basal")

Questa impostazione di sicurezza impedisce ad **AAPS** di erogare una basale pericolosamente alta e limita la basale temporanea a x U/h. Si consiglia di impostare un valore ragionevole. Un buon consiglio è prendere la basale più alta del tuo profilo e moltiplicarla per 4, e comunque almeno per 3. Per esempio, se la basale più alta del tuo profilo è 1,0 U/h, puoi moltiplicarla per 4 per ottenere 4 U/h e impostare il 4 come parametro di sicurezza.

Non puoi scegliere un valore qualsiasi: per sicurezza c'è un 'limite fisso', che dipende dall'età del paziente. Il 'limite fisso' per maxIOB è più basso in AMA che in SMB. Per i bambini il valore è il più basso, mentre per gli adulti insulino-resistenti è il più alto.

I parametri fissi in **AAPS** sono:

- Bambino: 2
- Adolescente: 5
- Adulto: 10
- Adulto insulino-resistente: 12
- Gravidanza: 25

*Vedi anche la [panoramica dei limiti fissi](#Open-APS-features-overview-of-hard-coded-limits).*

### IOB massimo per AMA

Questo parametro limita lo IOB basale massimo con cui **AAPS** funziona ancora. Se l'IOB è più alto, smette di dare altra insulina basale finché l'IOB basale non scende sotto il limite.

Il valore predefinito è 2, ma dovresti alzare questo parametro piano piano per vedere quanto ti influenza e quale valore va meglio. È diverso per ognuno e dipende anche dalla dose giornaliera totale media (TDD). Per sicurezza c'è un limite, che dipende dall'età del paziente. Il 'limite fisso' per maxIOB è più basso in AMA che in SMB.

- Bambino: 3
- Adolescente: 5
- Adulto: 7
- Adulto insulino-resistente: 12
- Gravidanza: 25

*Vedi anche la [panoramica dei limiti fissi](#Open-APS-features-overview-of-hard-coded-limits).*

### Usa Autosens (AMA)

Qui puoi scegliere se usare o no il [rilevamento sensibilità](../DailyLifeWithAaps/SensitivityDetectionAndCob.md) autosens.

### Autosens regola anche i target

Se questa opzione è attiva, autosens può regolare anche i target (oltre a basale e ISF). Questo rende **AAPS** più 'aggressivo' oppure no. Così il target effettivo potrebbe essere raggiunto più in fretta.

### Impostazioni avanzate

- Di solito non devi cambiare le impostazioni in questa finestra!
- Se vuoi cambiarle comunque, assicurati di capire cosa stai facendo: vedi il riferimento completo dei parametri nella [documentazione di OpenAPS sulle preferenze e le impostazioni di sicurezza](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Usa sempre il delta medio breve** (invece del delta semplice) Se abiliti questa funzione, **AAPS** usa il delta medio breve della glicemia degli ultimi 15 minuti, che di solito è la media degli ultimi tre valori. Aiuta **AAPS** a lavorare in modo più stabile con sorgenti di dati rumorose come xDrip e Libre.

**Moltiplicatore di sicurezza max basale giornaliera** Questo è un limite di sicurezza importante. Il valore predefinito (che difficilmente va cambiato) è 3. Significa che ad **AAPS** non sarà mai permesso impostare una basale temporanea superiore a 3 volte la basale oraria più alta programmata nel micro di chi lo usa. Esempio: se la tua basale più alta è 1,0 U/h e il moltiplicatore di sicurezza max basale giornaliera è 3, **AAPS** può impostare una basale temporanea massima di 3,0 U/h (= 3 x 1,0 U/h).

Valore predefinito: 3 (da non cambiare se non ne hai davvero bisogno e se non sai cosa stai facendo)

**Moltiplicatore di sicurezza basale corrente** Questo è un altro limite di sicurezza importante. Il valore predefinito (che anch'esso difficilmente va cambiato) è 4. Significa che ad **AAPS** non sarà mai permesso impostare una basale temporanea superiore a 4 volte la basale oraria corrente programmata nel micro di chi lo usa.

Valore predefinito: 4 (da non cambiare se non ne hai davvero bisogno e se non sai cosa stai facendo)

**Bolo posticipato - Divisore DIA** La funzione “bolo posticipato” (bolus snooze) agisce dopo un bolo del pasto. **AAPS** non imposta basali temporanee basse dopo un pasto nel periodo pari al DIA diviso per il parametro “bolo posticipato”. Il valore predefinito è 2. Significa che con un DIA di 5 ore il “bolo posticipato” dura 5 h : 2 = 2,5 h.

Valore predefinito: 2

* * *

(Open-APS-features-overview-of-hard-coded-limits)=

## Panoramica dei limiti fissi

|            | Bambino | Adolescente | Adulto | Adulto insulino-resistente | Gravidanza |
| ---------- | ------- | ----------- | ------ | -------------------------- | ---------- |
| MAXBOLUS   | 5       | 10          | 17     | 25                         | 60         |
| MINDIA     | 5       | 5           | 5      | 5                          | 5          |
| MAXDIA     | 9       | 9           | 9      | 9                          | 10         |
| MINIC      | 2       | 2           | 2      | 2                          | 0,3        |
| MAXIC      | 100     | 100         | 100    | 100                        | 100        |
| MAXIOB_AMA | 3       | 5           | 7      | 12                         | 25         |
| MAXIOB_SMB | 7       | 13          | 22     | 30                         | 70         |
| MAXBASAL   | 2       | 5           | 10     | 12                         | 25         |