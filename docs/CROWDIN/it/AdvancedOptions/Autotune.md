(how-to-use-autotune-plugin)=

# Autotune

Il plugin Autotune è un'implementazione dell'algoritmo Autotune di OpenAPS dentro AAPS. Analizza lo storico recente di AAPS per suggerire correzioni a basali, ISF e rapporto dei carboidrati.

Il plugin Autotune è disponibile nelle versioni di AAPS dalla [3.4](#version3400), ma è nascosto di default.

(autotune-how-autotune-calculates-adjustments)=
## Come Autotune calcola le correzioni

Autotune guarda indietro nel tuo storico recente di AAPS (letture del CGM, boli, carboidrati e basali temporanee) e individua dove il tuo **Profilo** (basali, ISF, rapporto dei carboidrati) non corrisponde del tutto a quello che è successo davvero alla tua glicemia.

Per ogni punto dati di 5 minuti confronta la **variazione reale della glicemia** con la variazione prevista dal tuo Profilo, e mette lo scostamento ottenuto in uno di tre gruppi:

* scostamenti avvenuti senza CHO attivi e senza attività dell'insulina (usati per regolare le **basali**, ora per ora),
* scostamenti avvenuti dopo un bolo o una correzione senza carboidrati (usati per regolare l'**ISF**), oppure
* scostamenti avvenuti mentre i carboidrati venivano assorbiti (usati per regolare il **rapporto dei carboidrati**).

Poi guarda l'andamento degli scostamenti in ogni gruppo (usando i percentili invece di una semplice media, così pochi dati disturbati non falsano il risultato) e propone un nuovo valore per quell'ora o quel parametro.

Per evitare che una singola esecuzione corregga troppo, ogni esecuzione di Autotune sposta un valore solo di una parte del percorso verso ciò che indicano i dati: fino al 10% per ISF e rapporto dei carboidrati, e fino al 20% per ogni segmento di basale. La deriva complessiva è inoltre limitata dalle impostazioni **Autosens max** / **Autosens min** (vedi [Altre impostazioni](#autotune-other-settings) qui sotto), gli stessi limiti che frenano Autosens. Per questo Autotune va eseguito più volte (giorno dopo giorno, o ogni notte) invece di fidarsi dopo una sola esecuzione: i risultati dovrebbero convergere piano piano, e un grosso salto in una sola esecuzione è un segnale per ricontrollare i tuoi dati (carboidrati dimenticati, un giorno con sensore difettoso, _ecc._) invece di fidarsi alla cieca.

Autotune si può usare in tre modi: a mano, una tantum, dal plugin (come descritto sotto); in automatico ogni notte con una [regola di automazione](#autotune-run-autotune-with-an-automation-rule); oppure, del tutto fuori da AAPS, come strumento a riga di comando su dati esportati, come descrivono alcune guide della comunità per usarlo senza un telefono su cui AAPS è in funzione.

*Per l'algoritmo oref0 in tutti i dettagli matematici, vedi la [documentazione di Autotune di OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autotune.html).*

## Mostrare il plugin Autotune

Crea un file vuoto chiamato `enable_autotune` nella sottocartella `extra` della [Directory AAPS](#preferences-maintenance-settings) del tuo telefono.

***NOTA: controlla nelle impostazioni di AAPS dove si trova la tua Directory AAPS e verifica di aver messo il file in quella giusta. Diversi utenti hanno messo il file nella cartella sbagliata.***

![Attivare Autotune](../images/Autotune/Autotune_0.png)

Riavvia **AAPS**. Poi apri il **menu** (☰), seleziona **Configurazione**, poi la categoria **Generale**, e spunta **Autotune**. La scheda ora mostra **Impostazioni** e **Apri plugin**:

![Autotune spuntato in Configurazione > Generale](../images/v4/Configuration/configuration_general_autotune.png)

## Interfaccia utente di Autotune

Tocca **Apri plugin** sulla scheda **Autotune** per aprire la schermata di Autotune:

![Schermata di Autotune con il profilo, il numero di giorni di dati e un avviso sul profilo selezionato](../images/Autotune/Autotune_1b.png)

- Nel menu a tendina Profilo puoi selezionare il profilo di input che vuoi regolare (di default è selezionato il tuo profilo attivo)
  - Nota: ogni volta che selezioni un nuovo profilo, i risultati precedenti vengono rimossi e il **Numero di giorni di dati** torna al valore predefinito
- Poi il **Numero di giorni di dati** (chiamato **Tune days** nelle versioni precedenti) serve a scegliere quanti giorni usare nel calcolo per regolare il tuo profilo. Il valore minimo è 1 giorno e il massimo è 30 giorni. Questo numero non deve essere troppo piccolo, per ottenere risultati iterativi corretti e uniformi (più di 7 giorni per ogni calcolo)
  - Nota: ogni volta che cambi il **Numero di giorni di dati**, i risultati precedenti vengono rimossi
- Ultima esecuzione è un link che recupera l'ultimo calcolo valido. Se non hai avviato Autotune nel giorno corrente, o se i risultati precedenti sono stati rimossi da una modifica dei parametri di calcolo sopra, puoi recuperare i parametri e i risultati dell'ultima esecuzione riuscita.
- L'Avviso ti mostra, per esempio, alcune informazioni sul profilo selezionato (se hai più valori di IC o più valori di ISF)
  - Nota: il calcolo di Autotune funziona con un solo valore di IC e un solo valore di ISF. Al momento non esiste un algoritmo Autotune per regolare un IC circadiano o un ISF circadiano. Se il tuo profilo di input ha più valori, nella sezione Avviso puoi vedere il valore medio usato per regolare il tuo profilo.
- Il pulsante Controlla il profilo di input apre il Visualizzatore profilo per darti una verifica rapida del tuo profilo (unità, IC, ISF, basale e target)
  - Nota: Autotune regola solo IC (valore singolo), ISF (valore singolo) e basale (con variazione circadiana). Unità e target restano invariati nel profilo di output.

- "Esegui Autotune" avvia il calcolo di Autotune con il profilo selezionato e il numero di giorni di dati selezionato
  - Nota: il calcolo di Autotune può richiedere molto tempo. Dopo l'avvio puoi passare a un'altra schermata (home, ...) e tornare più tardi nel plugin Autotune per vedere i risultati

  ![Avvio di Autotune](../images/Autotune/Autotune_2b.png)

- Durante l'esecuzione vedrai qui sotto i risultati intermedi

  - Nota: durante l'esecuzione le impostazioni sono bloccate, quindi non puoi più cambiare il profilo di input selezionato né il numero di giorni. Se vuoi avviare un'altra esecuzione con altri parametri, dovrai aspettare la fine del calcolo in corso.

  ![Autotune durante l'esecuzione](../images/Autotune/Autotune_3b.png)

- Quando il calcolo di Autotune è finito, vedrai il risultato (profilo Tuned) e quattro pulsanti sotto.

  ![Risultato di Autotune](../images/Autotune/Autotune_4b.png)

- È importante confrontare sempre il profilo di input (colonna "Profile"), il profilo di output (colonna "Tuned") e la percentuale di variazione di ogni valore (colonna "%").

- Per le basali vedi anche il numero di "giorni mancanti". Hai dei giorni mancanti quando Autotune non ha abbastanza dati classificati come "Basale" per regolare la basale in quel periodo (per esempio dopo ogni pasto, quando c'è assorbimento dei carboidrati). Questo numero deve essere il più basso possibile, soprattutto quando la basale è importante (per esempio di notte o a fine pomeriggio)

- Il pulsante "Compara profili" apre il confronto tra i profili. Il profilo di input è in blu, il profilo di output (chiamato "Tuned") è in rosso.

  - Nota: nell'esempio qui sotto il profilo di input ha una variazione circadiana per IC e ISF, ma il profilo di output calcolato ha un solo valore. Se per te è importante avere un profilo di output circadiano, vedi [Profilo circadiano di IC o ISF](#autotune-circadian-ic-or-isf-profile) qui sotto.

  ![Autotune Compara profili](../images/Autotune/Autotune_5.png)

- Se ti fidi dei risultati (bassa percentuale di variazione tra profilo di input e profilo di output), puoi cliccare sul pulsante "Attiva profilo" e poi su OK per confermare.

  - "Attiva profilo" crea in automatico un nuovo profilo "Regolato" nel tuo elenco dei profili (**Gestisci → Profilo**).
  - Se hai già un profilo chiamato "Tuned" in **Gestisci → Profilo**, questo profilo viene aggiornato con il profilo calcolato da Autotune prima dell'attivazione

  ![Autotune Attiva profilo](../images/Autotune/Autotune_6.png)

- Se pensi che il profilo Tuned vada corretto (per esempio se alcune variazioni ti sembrano troppo grandi), puoi cliccare sul pulsante "Copia nel profilo locale"

  - In **Gestisci → Profilo** viene creato un nuovo profilo con il prefisso "Tuned" e la data e l'ora dell'esecuzione

  ![Autotune Copia nel profilo locale](../images/Autotune/Autotune_7.png)

- Puoi poi modificare il profilo Tuned: apri **Gestisci** > **Profilo**, scorri fino alla scheda chiamata "Tuned" con la data e l'ora dell'esecuzione, e tocca il pulsante **Modifica** (matita)

  - i valori nel profilo vengono arrotondati nell'interfaccia utente in base alle capacità del tuo micro

  ![Autotune aggiornamento del profilo locale](../images/Autotune/Autotune_8.png)

- Se vuoi sostituire il tuo profilo di input con il risultato di Autotune, clicca sul pulsante "Aggiorna il profilo di input" e conferma il popup con OK

  - Nota: se clicchi su "Attiva profilo" dopo "Aggiorna il profilo di input", attivi il tuo profilo aggiornato e non il profilo "Tuned" predefinito.

  ![Autotune Aggiorna il profilo di input](../images/Autotune/Autotune_9.png)

- Se hai aggiornato il tuo profilo di input, il pulsante "Aggiorna il profilo di input" viene sostituito dal pulsante "Ripristina il profilo di input" (vedi lo screenshot qui sotto). In questo modo puoi vedere subito se il tuo attuale profilo di input in **Gestisci → Profilo** include già il risultato dell'ultima esecuzione oppure no. Con questo pulsante puoi anche recuperare il tuo profilo di input senza il risultato di Autotune

  ![Autotune Aggiorna il profilo di input](../images/Autotune/Autotune_10.png)



## Impostazioni di Autotune

(autotune-plugin-settings)=

### Impostazioni del plugin Autotune

  ![Impostazioni di Autotune in AAPS 4](../images/preferences/settings_autotune.png)

```{admonition} Only DEV
:class: note
La funzione **Cambia automaticamente il profilo** è disponibile solo in modalità Dev/Engineering.
```

- **Cambia automaticamente il profilo** (predefinito Off): vedi [Eseguire Autotune con una regola di automazione](#autotune-run-autotune-with-an-automation-rule) qui sotto. Se imposti questa opzione su On, il profilo di input viene aggiornato automaticamente con il profilo Tuned, che viene poi attivato.
  - **Fai attenzione: devi fidarti e verificare, per diversi giorni di seguito, che dopo un aggiornamento e un'attivazione del profilo Tuned senza modifiche il tuo loop migliori**

- **Classifica UAM come basale** (predefinito: disattivato): questa impostazione è per chi usa AAPS senza inserire carboidrati (Full UAM). Con Off impedisce di classificare l'UAM come basale.
  - Nota: se in un giorno viene rilevata almeno un'ora di assorbimento di carboidrati, tutti i dati classificati come "UAM" vengono classificati come basale, qualunque sia questa impostazione (On o Off)
- **Giorni di regolazione predefiniti** (predefinito 5): con questa impostazione puoi definire il valore predefinito. Ogni volta che selezioni un nuovo profilo nel plugin Autotune, il **Numero di giorni di dati** viene sostituito da questo valore predefinito
- **Usa IC/ISF circadiano** (predefinito Off): vedi [Profilo circadiano di IC o ISF](#autotune-circadian-ic-or-isf-profile) qui sotto.

(autotune-other-settings)=
### Altre impostazioni

- Autotune usa anche il rapporto massimo e minimo di Autosens per limitare la variazione. Puoi vedere e regolare questi valori in [**Impostazioni** > **Impostazioni assorbimento** > **Impostazioni avanzate**](../SettingUpAaps/Preferences.md) (**Autosens max** e **Autosens min**).

  ![Autosens max e Autosens min nelle impostazioni avanzate di assorbimento](../images/preferences/settings_absorption_advanced.png)



## Funzione avanzata

(autotune-circadian-ic-or-isf-profile)=

### Profilo circadiano di IC o ISF

- Se nel tuo profilo hai una forte variazione di IC e/o ISF e ti fidi completamente dei tuoi orari e della tua variazione circadiana, puoi attivare **Usa IC/ISF circadiano** (chiamato "Apply average result in circadian IC/ISF" nelle versioni precedenti)

  - Nota che il calcolo di Autotune viene sempre fatto con un solo valore, e la variazione circadiana non viene regolata da Autotune. Questa impostazione applica solo la variazione media calcolata per IC e/o ISF sui tuoi valori circadiani

- Nello screenshot qui sotto vedi il profilo Tuned con Applica variazione media su Off (a sinistra) e su On (a destra)

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_13.png)



### Regolare giorni specifici della settimana

- Se tocchi l'icona a forma di **occhio** a destra del campo **Numero di giorni di dati**, vedi la selezione dei giorni. Puoi indicare quali giorni della settimana includere nel calcolo di Autotune (nello screenshot qui sotto vedi un esempio per i "giorni lavorativi", con sabato e domenica esclusi dal calcolo di Autotune)
  - Se il numero di giorni inclusi nel calcolo di Autotune è inferiore al **Numero di giorni di dati**, a destra del selettore dei giorni vedi quanti giorni verranno inclusi (10 giorni nell'esempio qui sotto)
  - Questa impostazione dà buoni risultati solo se il numero di giorni rimanenti non è troppo piccolo (per esempio se regoli un profilo specifico per i giorni del weekend con solo sabato e domenica selezionati, imposta il **Numero di giorni di dati** ad almeno 21 o 28, per avere 6 o 8 giorni inclusi nel calcolo di Autotune)

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_14b.png)

- Durante il calcolo di Autotune puoi vedere l'avanzamento ("Partial result day 1 / 4 tuned" nell'esempio qui sotto, con sabato e domenica esclusi)

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_15b.png)



(autotune-run-autotune-with-an-automation-rule)=

## Eseguire Autotune con una regola di automazione

```{admonition} Only DEV
:class: note
La funzione **Cambia automaticamente il profilo** è disponibile solo in modalità Dev/Engineering.
```

Il primo passo è definire il trigger giusto per una regola di automazione con Autotune:

Nota: per saperne di più su come impostare una regola di automazione, vedi [qui](../DailyLifeWithAaps/Automations.md).

- Dovresti selezionare il trigger Tempo ricorrente: esegui Autotune una sola volta al giorno; Autotune è pensato per essere eseguito ogni giorno (a ogni nuova esecuzione ti sposti di un giorno avanti e la modifica del profilo dovrebbe diventare presto minima)

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_16.png)

- All'inizio è meglio eseguire Autotune di giorno, per poter controllare i risultati. Se vuoi eseguire Autotune di notte, nel trigger devi selezionare le 4:00 o più tardi, per includere il giorno corrente nel prossimo calcolo di Autotune.

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_17.png)

- Poi puoi selezionare l'azione **Esegui Autotune** (nel gruppo **Loop & insulina**)

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_18.png)

- Puoi poi regolare i parametri dell'azione per la tua esecuzione. In una nuova azione, **Seleziona il profilo da regolare** mostra il primo profilo del tuo elenco di profili locali, il campo **Giorni di regolazione** è vuoto e tutti i giorni sono selezionati. Scegli il profilo da regolare e inserisci il numero di **Giorni di regolazione** (da 1 a 30).

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_19b.png)

- Dopo alcuni giorni, se ti fidi completamente dei risultati di Autotune e la percentuale di modifica è bassa, puoi attivare nelle [impostazioni di Autotune](#autotune-plugin-settings) l'opzione "**Cambia automaticamente il profilo**", per aggiornare e attivare in automatico il profilo regolato dopo il calcolo.

Nota: se vuoi regolare automaticamente profili per giorni specifici della settimana (per esempio un profilo per i "giorni del weekend" e uno per i "giorni lavorativi"), crea una regola per ogni profilo, seleziona gli stessi giorni nel Trigger e nell'Azione Autotune, imposta i giorni di regolazione abbastanza alti da avere almeno 6 o 8 giorni nella regolazione, e non dimenticare di selezionare un'ora dopo le 4:00 nel trigger...

- Qui sotto trovi un esempio di regola che gira ogni giorno lavorativo (da lunedì a venerdì) alle 04:00 e regola il profilo "Normal" con 14 **Giorni di regolazione**, solo giorni lavorativi (quindi nel calcolo di Autotune sono inclusi solo 10 giorni).

  ![Schermata predefinita di Autotune](../images/Autotune/Autotune_20b.png)



## Consigli e trucchi

Autotune lavora con le informazioni presenti nel tuo database: se hai appena installato AAPS su un nuovo telefono, dovrai aspettare alcuni giorni prima di poter avviare Autotune con abbastanza giorni per ottenere risultati utili.

Autotune è solo un aiuto: è importante controllare regolarmente se sei d'accordo con il profilo calcolato. Se hai dei dubbi, cambia le impostazioni di Autotune (per esempio il numero di giorni) oppure copia i risultati nel profilo locale e correggi il profilo prima di usarlo.

Usa sempre Autotune a mano per diversi giorni e controlla i risultati prima di applicarli. Inizia a usare l'automazione solo quando ti fidi del tutto dei risultati di Autotune e quando la variazione tra profilo precedente e profilo calcolato diventa molto piccola (mai prima)

- Autotune può funzionare molto bene per alcuni utenti e per altri no, quindi **se non ti fidi del risultato di Autotune, non usarlo**

È anche importante analizzare i risultati di Autotune per capire (o provare a capire) perché Autotune propone queste modifiche

- puoi avere un aumento o una diminuzione generale della forza del tuo profilo (per esempio un aumento della basale totale associato a una diminuzione dei valori di ISF e IC). può essere associato a diversi giorni di seguito con correzione Autosens sopra il 100% (serve più aggressività) o sotto il 100% (sei più sensibile)
- A volte Autotune propone un equilibrio diverso tra basali e IC/ISF (per esempio basale più bassa e IC/ISF più aggressivi)

Ti consigliamo di non usare Autotune nei casi seguenti:

- Non inserisci tutti i tuoi carboidrati
  - Se non inserisci i carboidrati di correzione per un'ipoglicemia, Autotune vede un aumento inatteso della glicemia e aumenta le tue basali 4 ore prima. Potrebbe essere l'opposto di quello che ti serve per evitare l'ipoglicemia, soprattutto in piena notte. Per questo è importante inserire tutti i carboidrati, soprattutto quelli di correzione per le ipoglicemie.
- Hai molti periodi con UAM rilevato durante il giorno.
  - Hai inserito tutti i tuoi carboidrati e li hai stimati correttamente?
  - Tutti i periodi UAM (tranne se in un giorno non inserisci carboidrati e la classificazione dell'UAM come basale è disattivata) vengono classificati come basale: questo può aumentare molto la tua basale (molto più del necessario)

- Il tuo assorbimento dei carboidrati è molto lento: se la maggior parte dell'assorbimento è calcolata con il parametro min_5m_carbimpact (questi periodi si riconoscono da un puntino arancione in cima alla curva dei COB), il calcolo dei COB può essere sbagliato e dare risultati sbagliati.
  - Quando fai sport, di solito sei più sensibile e la glicemia non sale molto, quindi durante o dopo un'attività è normale vedere dei periodi con carboidrati lenti. Ma se hai troppo spesso un assorbimento lento dei carboidrati inatteso, potrebbe servire una correzione del profilo (un valore di IC più alto) oppure min_5m_carbimpact è un po' troppo alto.
- Hai dei "giorni molto brutti", per esempio fermo per diverse ore in iperglicemia con una quantità enorme di insulina per riuscire a rientrare nel range, oppure dopo un cambio sensore hai lunghi periodi di valori di glicemia sbagliati. Se nelle ultime settimane hai solo uno o due "giorni brutti", puoi disattivarli a mano nel calcolo di Autotune per escluderli, e **controllare comunque con attenzione se puoi fidarti dei risultati**
- Se la percentuale di modifica è troppo alta
  - Puoi provare ad aumentare il numero di giorni per ottenere risultati più uniformi
