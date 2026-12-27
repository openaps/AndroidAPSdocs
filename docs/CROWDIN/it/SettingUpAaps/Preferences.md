# Impostazioni

In **AAPS** v4 le preferenze si trovano nella schermata **Impostazioni**. Ci sono tre modi per raggiungerle: per i dettagli vedi [Modificare la configurazione di AAPS](../SettingUpAaps/ChangeAapsConfiguration.md):

1. Tocca l'icona **Impostazioni** (ingranaggio) in alto a destra nella schermata principale: tutte le impostazioni, raggruppate in sezioni espandibili.
2. In **Configurazione**, tocca "**Impostazioni**" sotto un plugin attivo: solo le impostazioni di quel plugin.
3. Usa la **barra di ricerca** in alto nella schermata principale: inizia a scrivere una parte del testo che cerchi. Trova le singole impostazioni (anche quelle non visibili nella schermata Impostazioni), le finestre di dialogo e la documentazione.

![Risultati della ricerca per "target"](../images/preferences/settings_search.png)

- Le **sezioni** si aprono e si chiudono toccandole. Le sezioni che vedi dipendono dai plugin attivi e dalla [modalità semplice](#preferences-simple-mode).

![La schermata Impostazioni con le sue sezioni espandibili](../images/v4/Configuration/settings_overview.png)

```{contents}
:backlinks: entry
:depth: 2
```

(Preferences-general)=
## Generale

![Impostazioni > Generale](../images/preferences/settings_general.png)

**Unità**

- Imposta le unità su mmol/L o mg/dL, come preferisci.

**Lingua**

- Per impostazione predefinita **AAPS** segue la lingua del telefono (consigliato).

- Se vuoi **AAPS** in una lingua diversa da quella del telefono, sceglila qui. Su Android 13 e successivi, **AAPS** la registra in Android come lingua propria dell'app, quindi tutte le sue schermate, la schermata principale, i widget e il modo di scrivere i numeri la seguono.
- L'impostazione si chiama sempre **Language**, e ogni lingua è scritta nella lingua stessa (per esempio *Deutsch*, *Français* o *Polski*). Così puoi ritrovare la tua lingua anche quando **AAPS** è impostato in una lingua che non sai leggere.

- Quando cambi la lingua, i testi di **AAPS** passano subito alla nuova lingua. Se alcuni testi restano nella lingua precedente, riavvia **AAPS**.
- Su Android 12 questa impostazione non è mostrata: **AAPS** usa sempre la lingua del telefono.
- Impostazione nascosta in [modalità semplice](#preferences-simple-mode).

(preferences-simple-mode)=

**Modalità semplice**

La **modalità semplice** è attiva per impostazione predefinita quando installi **AAPS** per la prima volta. In **modalità semplice**, molte impostazioni sono nascoste e le preferenze sono sostituite da valori predefiniti. Quando hai preso confidenza con l'interfaccia e le impostazioni di **AAPS**, disattiva la modalità semplice.

Mentre la modalità semplice nasconde qualcosa in un elenco di impostazioni, un banner in alto nell'elenco dice "*La modalità semplice è attiva, quindi alcune impostazioni sono nascoste*". Tocca il banner per andare all'interruttore in **Generale**.

**Supporto della concentrazione di insulina**

- Attiva il supporto per diverse concentrazioni di insulina (U50, U200, ...). Attivalo solo se usi davvero una concentrazione diversa da U100, e leggi con attenzione gli avvisi.
- Impostazione nascosta in [modalità semplice](#preferences-simple-mode).

**Mantieni lo schermo acceso**

- Obbliga Android a tenere sempre lo schermo acceso. È utile per le presentazioni e simili. Ma consuma molta batteria. Perciò ti consigliamo di collegare il telefono a un caricatore.

**Nome istanza**

- Il nome della persona che usa questo telefono. Serve a distinguere questa istanza di **AAPS** nei report e nella sincronizzazione, ad esempio se due bambini con diabete di tipo 1 della tua famiglia usano **AAPS**.
- Viene usato nei nomi dei file delle impostazioni esportate.
- Mostrato nel [quadrante Dual](../WearOS/WearOsSmartwatch.md).

(Preferences-skin)=
### Skin

La scelta dello skin di **AAPS** 3.x (Originale, Bassa risoluzione, Schermo grande...) non esiste più in **AAPS** 4. La nuova interfaccia si adatta da sola al tuo schermo, e puoi cambiare lo schema colori in [Aspetto](#preferences-appearance).

(preferences-appearance)=
## Aspetto

![Impostazioni > Aspetto](../images/preferences/settings_appearance.png)

(Preferences-range-for-visualization)=
### Intervallo di visualizzazione

Scegli i limiti alto e basso del grafico della glicemia nella schermata principale di **AAPS** e sullo smartwatch. È solo la visualizzazione, non l'intervallo target della tua glicemia. Esempio: 70 - 180 mg/dL oppure 3,9 - 10 mmol/L

(Preferences-show-notes-field-in-treatments-dialogs)=
### Mostra le note nelle finestre di dialogo

Ti permette di aggiungere brevi note di testo ai tuoi trattamenti (Calcolatore, carboidrati, insulina...)

Impostazione nascosta in [modalità semplice](#preferences-simple-mode).

### Schema colori app

Scegli tra tema chiaro, tema scuro, oppure segui l'impostazione di sistema del telefono.

(Preferences-protection)=
## Protezione

![Impostazioni > Protezione](../images/preferences/settings_protection.png)

Qualunque protezione tu scelga (password personalizzata, PIN o biometrica), la richiesta accetta anche la tua **password master**. Se dimentichi una password personalizzata o un PIN, inserisci invece la password master.

Una password personalizzata o un PIN che non hai mai impostato vale come nessuna protezione: **AAPS** non lo chiede.

(Preferences-master-password)=
### Password Master

Obbligatoria per poter [esportare le impostazioni](../Maintenance/ExportImportSettings.md), perché dalla versione 2.7 sono criptate.

Se hai dimenticato la password master, vedi [Come reimpostare la password master?](#FAQ-reset-master-password)

**La protezione biometrica potrebbe non funzionare sui telefoni OnePlus. È un problema noto di OnePlus su alcuni telefoni.**

![Imposta la password master](../images/preferences/master_password_dialog.png)

(Preferences-settings-protection)=
### Protezione impostazioni

- Proteggi le tue impostazioni con una password o con l'autenticazione biometrica del telefono (ad esempio quando [un bambino usa **AAPS**](../RemoteFeatures/RemoteMonitoring.md)). Se attivi questa funzione, ti verrà chiesta l'autenticazione ogni volta che vuoi aprire una schermata delle impostazioni.

- Le schermate di gestione (**Profilo**, **Impostazioni insulina**, **Target Temporaneo**, **Assistente Rapido**) si aprono allora in **sola lettura**. Puoi ancora attivare o usare una voce, ma aggiungere, modificare, clonare ed eliminare non è possibile finché non sblocchi le impostazioni. Vedi [La protezione delle impostazioni ora blocca anche le schermate di gestione](#v4changes-read-only-management).

- Usa la password personalizzata se vuoi usare la password master solo per proteggere le [impostazioni esportate](../Maintenance/ExportImportSettings.md), e una password diversa per modificare le impostazioni.

- Se usi una password personalizzata, tocca la riga "Password impostazioni" per impostare la password come descritto [sopra](#Preferences-master-password).

### Protezione applicazione

Se l'app è protetta, devi inserire la password o usare l'autenticazione biometrica del telefono per aprire **AAPS**, e di nuovo quando ci torni dopo il [timeout di protezione](#Preferences-password-and-pin-retention). Finché non lo fai, lo schermo resta coperto: la glicemia, l'IOB e i grafici non si vedono dietro la richiesta.

Se annulli la richiesta o l'autenticazione non riesce, **AAPS** mostra *Autorizzazione fallita* e chiude la sua schermata. Continua comunque a funzionare in background, se prima era stato aperto correttamente.

### Protezione bolo

- La protezione bolo può essere utile se **AAPS** è usato da un bambino piccolo e tu [fai il bolo tramite SMS](../RemoteFeatures/SMSCommands.md).

- La **Protezione bolo** si può selezionare solo dopo aver impostato la **Protezione impostazioni** (Livello 2).

- Nell'esempio qui sotto, la protezione bolo usa la **Password Master**: **AAPS** la chiede prima di aprire una finestra di trattamento come **Insulina**. Con **Biometrico**, se l'autenticazione biometrica non funziona, puoi inserire la password master.

![Richiesta di autenticazione che chiede la password master](../images/preferences/bolus_protection_prompt.png)

(Preferences-password-and-pin-retention)=
### Password e conservazione del PIN

Il **Timeout protezione** definisce per quanto tempo (in secondi) le funzioni delle impostazioni o del bolo restano sbloccate dopo aver inserito correttamente la password.

## Sicurezza dei trattamenti

![Impostazioni > Sicurezza](../images/preferences/settings_safety.png)

(preferences-patient-type)=
### Età del paziente

- I limiti di sicurezza vengono impostati in base all'età che selezioni in questa impostazione.
- Se inizi a raggiungere questi limiti rigidi (come il bolo massimo), è ora di passare al livello successivo.
- È una cattiva idea scegliere un'età più alta di quella reale, perché può portare a un sovradosaggio se inserisci un valore sbagliato nella finestra insulina (ad esempio se salti il separatore decimale).
- Se vuoi conoscere i valori esatti di questi limiti di sicurezza fissi, vai alla funzione dell'algoritmo che usi in [questa pagina](../DailyLifeWithAaps/KeyAapsFeatures.md).

(Preferences-maximum-bolus)=
### Bolo massimo

- Definisce la quantità massima di insulina in bolo, in unità di insulina, che **AAPS** può erogare in una volta sola.
- Questa impostazione è un limite di sicurezza: impedisce l'erogazione di un bolo enorme per un inserimento accidentale o un errore dell'utente.
- Ti consigliamo di impostare un valore ragionevole, che corrisponda più o meno alla quantità massima di insulina in bolo di cui avrai mai bisogno per un pasto o per una correzione.
- Questo limite viene applicato anche ai risultati del Calcolatore.

### Carboidrati massimi consentiti

- Definisce la quantità massima di carboidrati, in grammi, per cui il Calcolatore di **AAPS** può calcolare un bolo.
- Questa impostazione è un limite di sicurezza: impedisce l'erogazione di un bolo enorme per un inserimento accidentale o un errore dell'utente.
- Ti consigliamo di impostare un valore ragionevole, che corrisponda più o meno alla quantità massima di carboidrati di cui avrai mai bisogno per un pasto.

## Sorgente glicemia

Le impostazioni della [sorgente glicemia](#Config-Builder-bg-source) che hai scelto compaiono come sezione a parte. Ad esempio con **BG xDrip+**:

![Impostazioni > BG xDrip+](../images/preferences/settings_xdrip.png)

- **Registra cambio sensore**: crea automaticamente un evento di cambio sensore quando viene inserito il sensore.

## La schermata principale

In **AAPS** 3.x queste impostazioni erano raggruppate in una sezione "Panoramica". In **AAPS** 4 si configurano direttamente dagli elementi della schermata principale a cui appartengono.

(Preferences-buttons)=
### Pulsanti QuickLaunch

Definisci quali pulsanti di azione sono visibili nella schermata principale: tocca il piccolo **ingranaggio** in basso al centro della schermata principale ("Configura Avvio Rapido") e **Aggiungi** le azioni a cui vuoi accedere in modo rapido (trattamenti, azioni del CGM, voci del Careportal...).

![Configura Avvio Rapido](../images/preferences/quicklaunch_config.png)

(Preferences-quick-wizard)=
### Assistente Rapido

Crea pulsanti personalizzati per certi pasti o spuntini standard, che saranno mostrati nella schermata principale. Utile per i pasti standard che mangi spesso.

Per ogni pulsante, definisci i carboidrati e il metodo di calcolo del bolo. Poi definisci in quale fascia oraria il pulsante è visibile nella schermata principale: un solo pulsante per fascia. Il pulsante non sarà visibile fuori dalla fascia oraria indicata, o se hai già abbastanza insulina attiva (IOB) per coprire i carboidrati definiti nel pulsante Assistente Rapido. Se imposti orari diversi per i vari pasti, avrai sempre nella schermata principale il pulsante del pasto standard giusto, in base all'ora del giorno.

Per gestire i preset dell'Assistente Rapido, scrivi "Assistente Rapido" nella barra di ricerca della schermata principale e apri **Assistente Rapido - Gestisci i preset dell'Assistente Rapido**.

Se tocchi il pulsante Assistente Rapido, **AAPS** calcola e propone un bolo per quei carboidrati in base ai tuoi rapporti attuali (tenendo conto della glicemia o dell'insulina attiva, se impostati).

La proposta deve essere confermata prima dell'erogazione dell'insulina.

(Preferences-default-temp-targets)=
### Target temporanei predefiniti

I [Target Temporanei (TT)](../DailyLifeWithAaps/TempTargets.md) ti permettono di cambiare il tuo target glicemico per un certo periodo di tempo. Se imposti un TT predefinito, puoi cambiare facilmente il target per l'attività fisica, per un pasto a breve e così via.

Tocca l'**intervallo target** nella schermata principale per aprire la schermata **Target Temporaneo**. Scorri le schede dei preset (Pasto a breve, Attività, Ipoglicemia) e cambia il target e la durata di ogni preset in **Impostazioni Preset**. I valori predefiniti sono:

* Pasto a breve: target 90 mg/dL / 5,0 mmol/L, durata 45 min
* Attività: target 140 mg/dL / 7,8 mmol/L, durata 90 min
* Ipoglicemia: target 160 mg/dL / 8,9 mmol/L, durata 60 min

![Preset dei Target Temporanei](../images/preferences/temp_target_presets.png)

Scopri come [attivare i Target Temporanei qui](#TempTargets-where-can-i-select-a-temp-target).

### Quantità standard di insulina Carica/Riempi

Se vuoi riempire il tubo o la cannula tramite **AAPS**, puoi farlo con i pulsanti **Carica/Riempi** nel pannello di stato espanso della schermata principale.

Le quantità predefinite dei tre pulsanti di riempimento si definiscono nelle impostazioni **Carica/Riempi**, in base alla lunghezza del tuo catetere. Scrivi "riempi" nella barra di ricerca della schermata principale per aprirle.

![Quantità standard Carica/Riempi](../images/preferences/settings_prime_fill.png)

(Preferences-status-lights)=
### Indicatori di stato

Gli indicatori di stato danno un avviso visivo per:

- Età del sensore
- Età dell'insulina (giorni di utilizzo del serbatoio)
- Livello serbatoio (unità)
- Età della cannula
- Età della batteria del micro
- Livello della batteria del micro (%)

Se superi la soglia di avviso, i valori vengono mostrati in giallo. Se superi la soglia critica, i valori vengono mostrati in rosso.

Per cambiare le soglie, espandi il pannello di stato nella schermata principale (freccia a destra della riga di stato) e tocca la piccola icona **Impostazioni** accanto a "Stato":

![Indicatori di stato](../images/preferences/status_lights.png)

Tocca una voce (**Cannula**, **Insulina**, **Sensore** o **Batteria micro**) per aprire le sue soglie di avviso e critica:

![Soglie degli indicatori di stato per la cannula](../images/preferences/status_lights_cannula.png)

L'ultima opzione ti permette di importare queste impostazioni da Nightscout, se sono definite lì. Per maggiori informazioni, vedi la [documentazione di Nightscout](https://nightscout.github.io/nightscout/setup_variables/#age-pills).

(Preferences-deliver-this-part-of-bolus-wizard-result)=
### Impostazioni del Calcolatore

Scrivi "bolo" nella barra di ricerca della schermata principale per aprire le impostazioni del **Calcolatore**:

![Impostazioni del Calcolatore](../images/preferences/settings_bolus_wizard.png)

La **Percentuale bolo** imposta la [percentuale predefinita](#AapsScreens-section-j) del bolo calcolato quando usi il Calcolatore.

Il valore predefinito è 100%: nessuna correzione. Anche se qui imposti un valore diverso, puoi comunque cambiarlo ogni volta che usi il Calcolatore. Se questa impostazione è al 75 % e dovevi fare un bolo di 10 U, il Calcolatore ti propone un bolo del pasto di sole 7,5 unità.

Con [SMB](#objectives-objective9), molte persone non fanno il bolo del pasto con il 100% dell'insulina necessaria, ma solo con una parte (ad esempio il 75 %), e lasciano che sia l'SMB con UAM (rilevamento dei pasti non dichiarati) a fare il resto. Usare qui un valore inferiore al 100% può essere utile:
* per chi ha una digestione lenta: erogare tutto il bolo subito può causare un'ipoglicemia, perché l'insulina agisce più in fretta della digestione.
* per lasciare più spazio ad **AAPS** per gestire da solo **l'aumento della glicemia**. In entrambi i casi, **AAPS** compensa la parte mancante del bolo con gli SMB, se e quando lo ritiene opportuno.

**Abilita consiglio bolo**

Se è attivo e usi il Calcolatore mentre sei in iperglicemia, ricevi un avviso che ti chiede se vuoi fare un pre-bolo e mangiare più tardi, quando la tua **glicemia** sarà tornata nel range.

(Preferences-advanced-settings-overview)=
### Superbolo

L'opzione Superbolo di **AAPS** 3.x non è disponibile come impostazione in **AAPS** 4.

## Loop

Per cambiare ora la modalità del loop, vedi [Le schermate di AAPS > La schermata principale > Stato loop](#AapsScreens-loop-status).

(Preferences-minimal-request-change)=
### Cambio minimo modalità aperta

Con **Loop aperto**, ricevi una notifica ogni volta che **AAPS** consiglia di modificare la basale. Per ridurre il numero di notifiche puoi usare un [intervallo target glicemico più ampio](#profile-glucose-targets), oppure aumentare la percentuale dell'impostazione "**Cambio minimo modalità aperta**". Definisce la variazione relativa necessaria per attivare una notifica.

![Impostazioni > Loop](../images/preferences/settings_loop.png)

## Advanced Meal Assist (AMA) o Super Micro Bolus (SMB)

In base alle tue impostazioni in [Configurazione > APS](../SettingUpAaps/ConfigBuilder.md) puoi scegliere tra due algoritmi:

- [Advanced meal assist (OpenAPS AMA)](#Open-APS-features-advanced-meal-assist-ama) - lo stato dell'algoritmo nel 2017
- [Super Micro Bolus (OpenAPS SMB)](#Open-APS-features-super-micro-bolus-smb) - l'algoritmo più recente, consigliato ai principianti

Dalla [versione 3.3 di **AAPS**](#version3300), la funzione [ISF Dinamico](../DailyLifeWithAaps/DynamicISF.md) è stata spostata dentro OpenAPS SMB.

### OpenAPS AMA

Tutte le impostazioni di OpenAPS AMA sono descritte nella sezione dedicata in [Funzioni principali di AAPS > Advanced Meal Assist (AMA)](#Open-APS-features-advanced-meal-assist-ama).

(Preferences-openaps-smb-settings)=
### OpenAPS SMB

Tutte le impostazioni di OpenAPS SMB sono descritte nella sezione dedicata in [Funzioni principali di AAPS > Super Micro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb).

L'elenco delle impostazioni che vedi dipende dai tuoi progressi negli [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md) e dalla [modalità semplice](#preferences-simple-mode). In una nuova installazione viene mostrato solo **Usa sensibilità dinamica**. Una volta completati gli obiettivi, la sezione si presenta così:

![Impostazioni > OpenAPS SMB, prima parte](../images/preferences/settings_openaps_smb_1.png)

![Impostazioni > OpenAPS SMB, opzioni SMB](../images/preferences/settings_openaps_smb_2.png)

![Impostazioni > OpenAPS SMB, UAM e carboidrati richiesti](../images/preferences/settings_openaps_smb_3.png)

Le **Impostazioni avanzate** in fondo alla sezione contengono valori che di solito non devi cambiare:

![Impostazioni > OpenAPS SMB > Impostazioni avanzate](../images/preferences/settings_openaps_smb_advanced.png)

![Impostazioni > OpenAPS SMB > Impostazioni avanzate, continua](../images/preferences/settings_openaps_smb_advanced_2.png)

## Impostazioni assorbimento

![Impostazioni > Impostazioni assorbimento](../images/preferences/settings_absorption.png)

(Preferences-min_5m_carbimpact)=
### SMB impatto min CHO in 5m (min_5m_carbimpact)

Impostazione nascosta in [modalità semplice](#preferences-simple-mode).

L'algoritmo usa il BGI (impatto sulla glicemia) per stabilire quando i [carboidrati sono assorbiti](../DailyLifeWithAaps/CobCalculation.md).

Quando l'assorbimento dei carboidrati non può essere calcolato in modo dinamico dalle reazioni del tuo sangue, **AAPS** applica ai tuoi carboidrati un decadimento predefinito. In pratica è una misura di sicurezza. Finché hai dei COB, **AAPS** confronta, ogni 5 minuti, l'effetto dei carboidrati che vede nella tua glicemia con questo minimo, e usa il maggiore dei due.

In parole semplici: l'algoritmo "sa" come *dovrebbero* comportarsi le tue glicemie sotto l'effetto della dose di insulina attuale e così via. Ogni volta che c'è una deviazione positiva rispetto al comportamento previsto, una parte dei carboidrati viene assorbita/decade. Grande variazione = molti carboidrati, e così via.

Il min_5m_carbimpact è l'effetto minimo dei carboidrati sulla tua glicemia, in mg/dL ogni 5 minuti (anche quando usi mmol/L). Finché hai dei COB, **AAPS** toglie dai COB almeno questa quantità ogni 5 minuti, anche quando la tua glicemia non lo mostra.

Per capire cosa significa il valore in grammi di carboidrati, dividilo per la tua sensibilità ai carboidrati e moltiplica per 12. La sensibilità ai carboidrati è il tuo ISF diviso per il tuo IC: dice di quanto 1 g di carboidrati alza la tua glicemia. Il risultato è la quantità minima di carboidrati che esce dai COB ogni ora.

Per esempio, con un ISF di 40 mg/dL per unità e un IC di 10 g per unità, 1 g di carboidrati alza la glicemia di 4 mg/dL. Un valore di 8 significa allora che i COB scendono di almeno 8 ÷ 4 × 12 = 24 g all'ora.

Da dove viene il minimo dipende dal [plugin di sensibilità](../DailyLifeWithAaps/SensitivityDetectionAndCob.md):

- **Sensibilità Oref1** usa l'impostazione fissa **SMB impatto min CHO in 5m**. Il valore predefinito è 8, e accetta valori da 1 a 12. I carboidrati che restano dopo il tempo di **Taglio di assorbimento** vengono rimossi.
- **Sensibilità AAPS** e **Sensibilità WeightedAverage** non usano un valore fisso. Per ogni pasto, **AAPS** divide i carboidrati per il **Tempo massimo di assorbimento**, così i COB arrivano a zero al più tardi alla fine di quel tempo.

L'impostazione **AMA impatto min CHO in 5m** (valore predefinito 3) appartiene all'algoritmo OpenAPS AMA. Questo calcolo dei COB non la usa.

Non devi cambiare nessuna impostazione a mano quando cambi il plugin di sensibilità o l'algoritmo. I valori predefiniti sono stati scelti dagli sviluppatori dell'algoritmo come misura di sicurezza. Non sono valori testati clinicamente. La fonte è la [documentazione di OpenAPS su preferenze e impostazioni di sicurezza](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html?highlight=carbimpact#min-5m-carbimpact).

Per sapere cosa significa questo per i COB di un pasto, vedi [Calcolo COB](#cob-calculation-oref1). Per sapere cosa fare quando i COB arrivano a zero troppo presto, vedi la [Guida alla messa a punto del profilo](#profiletuning-cob-zero-early).

Il grafico dei CHO attivi nella schermata principale indica quando viene usato min_5m_carbimpact, mettendo dei puntini arancioni lungo la parte alta della curva dei CHO attivi.

![Grafico CHO attivi](../images/main/cob_graph_min_5m_carbimpact.png)

### Taglio di assorbimento

Tempo dopo il quale ogni pasto è considerato assorbito; i carboidrati rimasti vengono tagliati. Se mangi spesso pasti ricchi di grassi o proteine, dovrai aumentare il tempo di assorbimento dei pasti.

### Impostazioni avanzate - rapporto autosens

![Impostazioni avanzate di assorbimento](../images/preferences/settings_absorption_advanced.png)

- Definisci il rapporto min. e max. di [autosens](#Open-APS-features-autosens).
- Di solito i valori standard (max. 1,2 e min. 0,7) non vanno cambiati.

## Micro

![Impostazioni > Micro](../images/preferences/settings_pump.png)

### BT Watchdog

Attiva il watchdog BT se necessario (ad esempio per i micro Dana). Spegne il Bluetooth per un secondo se non è possibile connettersi al micro. Può aiutare su alcuni telefoni in cui lo stack Bluetooth si blocca.

## Impostazioni micro

Le opzioni qui cambiano in base al driver del micro che hai selezionato in [Configurazione > Micro](#Config-Builder-pump). Accoppia e configura il tuo micro seguendo le [istruzioni specifiche per il micro](../Getting-Started/CompatiblePumps.md).

Ad esempio con il **Micro virtuale**, la sezione si chiama **Impostazioni micro virtuale**. Scegli il **Tipo micro** che il micro virtuale imita. Lo stato del micro viene sempre caricato su Nightscout, quindi l'interruttore "Carica stato micro su NS" non c'è più:

![Impostazioni > Impostazioni micro virtuale](../images/preferences/settings_virtual_pump.png)

## Tidepool

Maggiori informazioni nella pagina dedicata a [Tidepool](../SettingUpAaps/Tidepool.md).

(Preferences-nsclient)=
## NSClientV3

![Impostazioni > NSClientV3](../images/preferences/settings_nsclient.png)

Il plugin NSClient (mostrato come **NSClientV3** nel menu di configurazione) sincronizza i tuoi dati con Nightscout. Usa l'API v3 di Nightscout.

```{admonition} Data uploaders
:class: warning

Quando usi NSClientV3, tutti gli uploader devono usare l'API v3 di Nightscout. Se un altro uploader (ad esempio l'app del tuo CGM) non è compatibile con l'API v3, **fai caricare tutti i dati ad AAPS** (glicemia, trattamenti, ...) su Nightscout e disattiva quell'uploader.
```

- Imposta il tuo *URL di Nightscout* (ad esempio <https://yoursitename.yourplatform.dom>).
- **Assicurati che l'URL NON finisca con /api/v1/.**
- In Nightscout crea un *[token Admin](https://nightscout.github.io/nightscout/security/#create-a-token)* (serve [Nightscout 15](https://nightscout.github.io/update/update/) per usare l'API V3, e **AAPS** 4.0.2 richiede Nightscout 15.0.9 o successivo) e inseriscilo in **Token di accesso Nightscout** (non la tua API Secret!). Su **AAPSClient** puoi invece scansionare il QR code del telefono principale, che imposta un token proprio del client. Un client accoppiato con il PIN riceve dal telefono principale un token proprio, dopo l'accoppiamento. Vedi [Il token Nightscout del client](#client-master-control-own-token).
- Se sei bloccato nell'Obiettivo 1, ricontrolla se ci sono errori di battitura qui.

(Preferences-nsclient-synchronization)=
### Sincronizzazione

Da **AAPS** 4.0.2 non ci sono impostazioni di sincronizzazione. **AAPS** carica tutti i suoi dati su Nightscout e prende da Nightscout solo la glicemia (quando Nightscout è la tua sorgente glicemia), l'elenco dei cibi e i dati di una **Sincronizzazione completa**. Vedi [Cosa prende il master da Nightscout](#client-master-control-hardened-mode).

Un websocket tiene aperta la connessione con Nightscout, così dati e comandi arrivano subito. **AAPSClient** ne usa sempre uno. Il telefono principale ne usa uno solo quando **Consenti controllo client** è attivo o Nightscout è la sua sorgente glicemia; altrimenti controlla Nightscout ogni 5 minuti.

### Opzioni allarme

![Opzioni allarme](../images/preferences/settings_nsclient_alarms.png)

- Opzioni allarme ti permette di scegliere quali allarmi di Nightscout usare tramite l'app. **AAPS** suona un allarme quando scatta un allarme di Nightscout.
- Perché gli allarmi suonino, devi impostare i valori degli allarmi Urgent High, High, Low e Urgent Low nelle [variabili di Nightscout](https://nightscout.github.io/nightscout/setup_variables/#alarms).
- Funzionano solo quando sei connesso a Nightscout e sono pensate per genitori e caregiver.
- Sul telefono principale funzionano solo quando **Consenti controllo client** è attivo o Nightscout è la sorgente glicemia, perché solo in questo caso il telefono tiene aperto un websocket.
- Se hai la sorgente **CGM** sul telefono (ad esempio xDrip o BYODA), usa i suoi allarmi invece degli allarmi di Nightscout.
- Gli Annunci NS riportano gli [annunci](https://nightscout.github.io/nightscout/discover/#announcement) di Nightscout nelle notifiche di **AAPS**.
- Gli allarmi e gli annunci di Nightscout arrivano attraverso la connessione websocket. Su un telefono principale funzionano solo quando **Consenti controllo client** è attivo o Nightscout è la sorgente della glicemia; altrimenti una nota sotto entrambi gli interruttori lo dice.
- Puoi cambiare le soglie degli allarmi per dati non aggiornati e dati urgenti non aggiornati, quando non arrivano dati da Nightscout dopo un certo tempo.

### Controllo remoto

**Consenti controllo client** permette ai telefoni **AAPSClient** accoppiati di inviare comandi a questo telefono. È disattivato per impostazione predefinita, anche in modalità semplice. Lo stesso interruttore si trova in cima a **Gestisci → Client autorizzati**, dove si gestiscono i client accoppiati. Quando è attivo, il telefono tiene aperto un websocket verso Nightscout, e questo consuma un po' più di batteria. L'interruttore non viene mostrato su **AAPSClient**. Vedi la pagina dedicata [Controllo Master ↔ Client](../RemoteFeatures/ClientMasterControl.md).

### Impostazioni connessione

![Impostazioni di connessione di NSClient](../images/preferences/settings_nsclient_connection.png)

- Le impostazioni di connessione definiscono quando attivare la connessione a Nightscout.
- Limita il caricamento su Nightscout al solo Wi-Fi, o anche solo a certi SSID Wi-Fi.
- Se vuoi usare solo una rete Wi-Fi specifica, puoi inserire il suo SSID.
- Puoi separare più SSID con un punto e virgola.
- Per cancellare tutti gli SSID, inserisci uno spazio vuoto nel campo.

(Preferences-advanced-settings-nsclient)=
### Impostazioni avanzate (NSClientV3)

![Impostazioni avanzate di NSClient](../images/preferences/settings_nsclient_advanced.png)

Le opzioni delle impostazioni avanzate si spiegano da sole.

## Comunicazioni SMS

Maggiori informazioni nella pagina dedicata ai [Comandi SMS](../RemoteFeatures/SMSCommands.md).

(preferences-wear)=
## Smartwatch

Questa sezione compare quando il plugin **Smartwatch** è attivo in [Configurazione > Comunicazione](#Config-Builder-wear). Maggiori informazioni nelle pagine dedicate [AAPS su smartwatch Wear OS](../WearOS/WearOsSmartwatch.md) e [Controllo remoto con Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

![Impostazioni > Smartwatch](../images/preferences/settings_wear.png)

- **Controllo dello smartwatch**: permette di inviare trattamenti e altre azioni dall'orologio. Senza questa opzione, l'orologio mostra solo i dati: il telefono rifiuta qualsiasi comando dall'orologio, e toccando una complicazione che aprirebbe una schermata di controllo si apre invece il menu di **AAPS** sull'orologio.

**Impostazioni Calcolatore orologio** definisce quali calcoli sono inclusi nel risultato del Calcolatore sull'orologio. Sull'orologio inserisci solo i carboidrati; questi interruttori sostituiscono le scelte che faresti nel Calcolatore sul telefono:

- **Includi la glicemia nel Calcolatore**: aggiunge una correzione per la differenza tra la tua glicemia attuale e il tuo target.
- **Includi il target temporaneo nel Calcolatore**: usa il target temporaneo in corso, invece del target del profilo, per questa correzione.
- **Includi la tendenza nel Calcolatore**: tiene conto della tendenza attuale della glicemia.
- **Includi COB nel Calcolatore**: aggiunge insulina per i carboidrati ancora attivi.
- **Includi IOB nel Calcolatore**: sottrae l'insulina ancora attiva.

![Impostazioni > Smartwatch > Impostazioni Calcolatore orologio](../images/preferences/settings_wear_wear_wizard.png)

**Impostazioni watchface personalizzata** contiene **Autorizza watchface personalizzate**. Un file di quadrante personalizzato può includere valori per alcune impostazioni dell'orologio. Quando questo interruttore è attivo, il caricamento di un quadrante di questo tipo può cambiare quelle impostazioni sull'orologio; quando è spento, il quadrante viene caricato ma le impostazioni restano come sono:

![Impostazioni > Smartwatch > Impostazioni watchface personalizzata](../images/preferences/settings_wear_custom_watchface.png)

**Impostazioni generali** contiene **Notifica su SMB**, per ricevere una notifica sull'orologio ogni volta che viene erogato un SMB:

![Impostazioni > Smartwatch > Impostazioni generali](../images/preferences/settings_wear_general.png)

## Autotune

Questa sezione compare quando il plugin **Autotune** è attivo in [Configurazione > Generale](#Config-Builder-autotune). Le impostazioni sono descritte nella pagina dedicata [Autotune](../AdvancedOptions/Autotune.md).

![Impostazioni > Autotune](../images/preferences/settings_autotune.png)

## Automazione

![Impostazioni > Automazione](../images/preferences/settings_automation.png)

Seleziona quale servizio di localizzazione usare:

- Usa localizzazione passiva: **AAPS** prende la posizione solo se la richiedono altre app
- Usa localizzazione di rete: posizione del tuo Wi-Fi
- Usa localizzazione GPS (Attenzione! Può scaricare molto la batteria!)

## Avvisi locali

![Impostazioni > Avvisi locali](../images/preferences/settings_local_alerts.png)

Le impostazioni dovrebbero essere chiare da sole.

**Ignora la modalità Non Disturbare** (attiva per impostazione predefinita): gli allarmi di **AAPS** suonano anche quando il telefono è in silenzioso o in modalità Non Disturbare. Disattivala se **AAPS** deve rispettare quelle modalità: allora gli allarmi non suonano e, in modalità Non Disturbare, vibrano soltanto, sul telefono e sull'orologio. I suggerimenti del loop che arrivano durante la modalità Non Disturbare vengono mostrati senza suono.

Quando suona un allarme, la schermata dell'allarme offre **Silenzia per 5 minuti**, **Silenzia allarme** (la schermata resta aperta, così puoi leggere il messaggio) e **Silenzia e chiudi**. Se fai scorrere via la notifica dell'allarme nel pannello delle notifiche, l'allarme viene silenziato. Quando riapri **AAPS** più tardi, un allarme a cui non hai risposto viene mostrato di nuovo.

(preferences-alarm-sound-volume-vibration)=
### Suono, volume e vibrazione degli allarmi

- **Suono**: i suoni degli allarmi di **AAPS** sono integrati e non si possono cambiare.
- **Volume**: **AAPS** non ha una propria impostazione del volume. Con **Ignora la modalità Non Disturbare** attiva, gli allarmi seguono il volume della sveglia del telefono. Con l'opzione disattivata, seguono il volume delle notifiche.
- **Aumenta gradualmente il volume delle notifiche** (attiva per impostazione predefinita): l'allarme inizia piano e diventa sempre più forte. Disattivala per far suonare l'allarme subito al volume massimo.
- **Vibrazione**: nelle impostazioni del telefono vai su **App** > **AAPS** > **Notifiche**. Lì l'elenco **Allarmi AAPS** compare dopo il primo allarme. Tocca un allarme per attivare o disattivare la sua **Vibrazione**. Tieni attivi questi allarmi.

![Allarmi AAPS nelle impostazioni delle notifiche del telefono](../images/preferences/settings_alarm_channels.png) ![Impostazione della vibrazione di un allarme AAPS](../images/preferences/settings_alarm_channel.png)

- Gli allarmi della glicemia (alta, bassa, nessun dato) arrivano dalla tua app CGM o da Nightscout: imposta lì il loro suono e la loro vibrazione.

(preferences-maintenance-settings)=
## Impostazioni di manutenzione

![Impostazioni > Manutenzione](../images/preferences/settings_maintenance.png)

**Destinatario email**: il destinatario standard dei log è <logs@aaps.app>.

**Numero di log da inviare**: quanti dei file di log più recenti vengono allegati quando invii i log.

**Scelta dei dati**

![Scelta dei dati](../images/preferences/settings_data_choices.png)

Puoi aiutare a sviluppare ulteriormente **AAPS** inviando ai programmatori i rapporti sugli arresti anomali.

**Esportazione Impostazioni Non presidiata**<br/> Se attivi questa funzione, permetti ad **AAPS** di eseguire l'esportazione delle impostazioni senza il tuo intervento. Per questo la password master viene salvata in modo sicuro sul tuo telefono (solo lì) alla prossima esportazione manuale. La password salvata viene usata per un massimo di 4 settimane. Dopo 4 settimane ricevi una notifica che la password sta per scadere. Durante un periodo di tolleranza di 1 settimana, puoi rinnovare la password esportando le impostazioni a mano dal menu Manutenzione.

Finito il periodo di tolleranza di 1 settimana, la password salvata scade e ogni esportazione automatica delle impostazioni si interrompe, avvisandoti e chiedendoti di inserire di nuovo la password. Le [(**esportazioni automatiche delle impostazioni**)](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export) vengono registrate nelle liste 'Careportal' e 'Voce utente' di **AAPS**, sotto Trattamenti.

Dopo aver attivato questa opzione, esegui un'esportazione manuale delle impostazioni: ti verrà chiesta la password, così **AAPS** potrà salvarla.

### File di log

AAPS salva i log per la risoluzione dei problemi.

Non disattivare questa funzione: aiuta a capire le cause se qualcosa va storto.

Se devi inviare i log ai programmatori, descrivi con precisione il problema nell'email. È meglio inviare i log solo quando ti viene chiesto, dopo una [segnalazione di problema su GitHub](https://github.com/nightscout/AndroidAPS/issues).

Trovi i log di AAPS nella memoria del telefono -> Android -> data -> info.nightscout.androidaps -> files.

La gestione dei log (impostazioni, invio ed eliminazione dei log) e la gestione dei file si trovano nella schermata **Manutenzione**, che si apre dal **menu** (☰) in alto a sinistra nella schermata principale:

![Schermata Manutenzione](../images/preferences/maintenance_file_management.png)

(preferences-maintenance-logdirectory)=

### Impostare la cartella locale di AAPS

La schermata **Manutenzione** include anche la **Directory AAPS**. Questa impostazione ti permette di scegliere una cartella del telefono dove **AAPS** salva preferenze, log e altri file. Dopo aver scelto una cartella, il suo percorso (ad esempio `Documents/AAPS`) viene mostrato sotto **Directory AAPS**, così vedi sempre dove sono salvati i tuoi file.

Ti consigliamo vivamente di usare una cartella direttamente nella radice della memoria del telefono. Il valore predefinito è AAPS.

![Posizione della cartella locale](../images/preferences/maintenance_settings_directory.png)

Se selezioni una sottocartella di AAPS, vedrai un messaggio di errore. Tocca "OK" e riprova, selezionando la cartella giusta (quella sopra). Non selezionare "DISMISS" se non sai bene cosa stai facendo.

![Posizione della cartella locale](../images/preferences/maintenance_settings_wrongdirectory.png)

Android può togliere in silenzio il permesso sulla cartella, ad esempio dopo aver reinstallato **AAPS** o cancellato i suoi dati. Quando succede, **AAPS** mostra una notifica fissa **Access to the AAPS directory was lost** (accesso alla directory AAPS perso) e l'esportazione locale delle impostazioni smette di funzionare, finché non torni qui e selezioni di nuovo la cartella. Fallo subito, altrimenti i backup sul telefono non vengono più aggiornati.

(preferences-maintenance-cloud)=

### Impostare una cartella cloud

Puoi esportare impostazioni, log e dati CSV su un servizio cloud.

1. Apri il **menu** (☰), seleziona **Manutenzione** e tocca **Directory Cloud** (sotto **Gestione dei file**).

   ![Directory Cloud nel menu Manutenzione](../images/preferences/maintenance_settings_cloud.png)

2. In **Seleziona il Tipo di Storage**, seleziona **Google Drive**.

   ![Finestra Seleziona il Tipo di Storage](../images/preferences/maintenance_cloud_select_storage.png)

3. Si apre una pagina di accesso a Google. Scegli l'account Google che conterrà i tuoi backup (puoi usare un [account Google dedicato](../UsefulLinks/DedicatedGoogleAccountForAaps.md)).

   ![Pagina di accesso a Google: scegli un account](../images/preferences/maintenance_cloud_google_account.png)

4. Controlla che l'account sia quello giusto e tocca **Continue** (Continua) per dare accesso ad **AAPS**. Se hai già configurato la cartella cloud in passato, la pagina dice che **AAPS** ha già un certo accesso.

   ![Pagina di Google che chiede di dare accesso ad AAPS, con il pulsante Continue](../images/preferences/maintenance_cloud_google_access.png)

5. Tornato in **AAPS**, in fondo alla schermata principale compare il messaggio **Autenticazione archiviazione cloud riuscita**:

   ![Messaggio di autenticazione archiviazione cloud riuscita](../images/preferences/maintenance_cloud_auth_success.png)

   Nel menu **Manutenzione**, **Directory Cloud** ora ha un pallino verde, e i pulsanti **Cloud** accanto a **Invia log**, **Esporta impostazioni**, **Importa impostazioni** ed **Esporta voci utente in Excel (csv)** sono disponibili.

   ![Menu Manutenzione con archiviazione cloud configurata: pulsanti Cloud disponibili e icona di cancellazione su Directory Cloud](../images/preferences/maintenance_settings_cloud_ready.png)

Per smettere di esportare sul cloud, tocca l'icona **✕** (**Cancella impostazioni**) alla fine della riga **Directory Cloud** nel menu **Manutenzione** (compare quando è configurato un servizio cloud) e conferma **Cancella Impostazioni Cloud**. Così torni all'archiviazione locale e l'autorizzazione viene cancellata.

## Open Humans

Puoi aiutare la community donando i tuoi dati a progetti di ricerca! I dettagli sono nella [pagina Open Humans](../SupportingAaps/OpenHumans.md).

In **Impostazioni → Open Humans** puoi definire quando caricare i dati
- solo se connesso al Wi-Fi
- solo in carica
