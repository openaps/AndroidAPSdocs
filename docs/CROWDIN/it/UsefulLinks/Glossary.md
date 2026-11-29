# Glossario

**AAPS** = AndroidAPS è il nome dell'app Android.

**AAPSClient** = l'app per chi segue (follower) e per chi assiste (caregiver). Su un telefono follower segue l'**AAPS** di un utente tramite il suo sito **Nightscout** e, una volta accoppiata con il telefono **AAPS**, lo controlla a distanza. Da non confondere con **NSClient**. Maggiori informazioni → [Wiki - 'L'app AAPSClient'](../RemoteFeatures/AapsClient.md) e [Controllo Master ↔ Client](#client-master-control).

**Attività** = attività dell'insulina: la velocità con cui diminuisce l'IOB. Vedi [Wiki - 'DIA'](#Config-Builder-insulin-dia) e il relativo **BGI**.

**AID** = Automated Insulin Delivery (erogazione automatica dell'insulina). Il termine usato di solito nella pratica clinica e nella ricerca per un sistema che regola automaticamente l'erogazione di insulina usando i dati del **CGM**. **APS** e **loop chiuso** hanno lo stesso significato → vedi anche **OS-AID**.

**APS** = Artificial Pancreas System (sistema di pancreas artificiale) → vedi anche **AID**.

**AMA** = Advanced Meal Assist (assistenza avanzata ai pasti). Un algoritmo che permette ad **AAPS** di aumentare la basale in modo più deciso dopo un bolo del pasto. Maggiori informazioni → [Wiki - 'Advanced Meal Assist (AMA)'](#Open-APS-features-advanced-meal-assist-ama).

**Fattore di regolazione** = usato in **DynamicISF**: è un valore tra 1% e 300% che si imposta nelle **Impostazioni** dell'utente. Agisce come un moltiplicatore del valore **TDD**. Vedi [Wiki - Fattore di regolazione per ISF Dinamico](#dyn-isf-adjustment-factor)

**Android Auto** = un sistema che mostra sul display dell'auto alcune funzioni dello smartphone Android, tra cui **AAPS**. Maggiori informazioni → [Wiki - 'Android Auto'](../RemoteFeatures/AndroidAuto.md).

**APK** = Android application Package. Un file di installazione del software. Maggiori informazioni → [Wiki - 'Creare AAPS'](../SettingUpAaps/BuildingAaps.md).

**Autosens** = calcolo della sensibilità all'insulina in una finestra di 24 ore e in una di 8 ore ecc. Maggiori informazioni → [DIABETTECH - **Autosens**](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/).

**Azure** = piattaforma di cloud computing per ospitare l'app web **Nightscout** → vedi anche **Nightscout**.

**BAT** = spia di stato per la batteria scarica del micro, mostrata nella riga di stato della schermata principale di **AAPS** → vedi anche **CAN** / **RES** / **SEN**.

**BG** = glicemia.

**BGI** = impatto sulla glicemia (blood glucose impact). Quanto la **glicemia** "dovrebbe" salire o scendere in base alla sola attività dell'insulina.

**Sorgente Glicemia** = un'impostazione di AAPS per configurare la sorgente dei dati di glicemia. Vedi [Wiki - Sorgente Glicemia](#Config-Builder-bg-source)

**Bridge** = un dispositivo aggiuntivo che trasforma un **FGM** in un **CGM** (ponte).

**BR** = Basal Rate (velocità basale). La quantità di insulina in un dato intervallo di tempo per mantenere stabile la **glicemia**. → vedi anche **IC** / **ISF**.

**BYODA** = Build Your Own Dexcom App. Un modo per creare la propria app Dexcom per leggere i dati del sensore Dexcom G6.

**CAGE** = Cannula AGE (età della cannula). Mostrata nella schermata principale di **AAPS** e in Nightscout, in base alle voci **Carica/Riempi** del Careportal dell'utente → vedi anche **Nightscout**.

**CAN** = spia di stato per il cambio cannula in ritardo, mostrata nella riga di stato della schermata principale di **AAPS** → vedi anche **BAT** / **RES** / **SEN**.

**CGM** = Continuous Glucose Monitor (monitor continuo della glicemia) → vedi anche **FGM**.

**Loop chiuso** (Closed Loop) = un sistema che regola in automatico la basale erogata all'utente in base all'algoritmo di **AAPS** e alle impostazioni del **Profilo** dell'utente, senza chiedere la sua approvazione. Per maggiori informazioni → [Wiki - “loop chiuso”](#KeyAapsFeatures-ClosedLoop) e vedi anche **HCL** / **FCL**.

**COB** = CHO attivi (Carbs On Board). È la quantità di carboidrati che il corpo dell'utente ha ancora a disposizione da digerire → vedi anche IOB.

**CSF** = Carbs Sensitivity Factor (fattore di sensibilità ai carboidrati). cioè di quanto aumenta la **glicemia** dell'utente per 1 g di carboidrati assorbito.

**DIA** = Duration of Insulin Action (durata dell'azione dell'insulina). Maggiori informazioni → [Wiki - 'DIA'](#Config-Builder-insulin-dia) e vedi anche → [DIABETTECH - 'DIA'](https://www.diabettech.com/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/).

**DST** = ora legale (Daylight Saving Time). Vedi [Wiki - Cambio di fuso orario e ora legale](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md).

**ISF Dinamico (o DynISF)** = una funzione di **AAPS** che adatta in modo dinamico il fattore di sensibilità insulinica (**ISF**) in base a **TDD** e **glicemia** dell'utente.

**eCarbs** = extended Carbs (CHO estesi). Carboidrati distribuiti su più ore (per esempio per coprire grassi e proteine), che permettono ad **AAPS** di distribuire l'insulina come un bolo esteso. Maggiori informazioni → [Wiki - 'Carboidrati estesi (eCarbs)'](../DailyLifeWithAaps/ExtendedCarbs.md)

**FCL** = Full Closed Loop (loop chiuso completo). Un loop che non richiede nessun intervento dell'utente ai pasti: niente conteggio dei carboidrati e niente bolo del pasto. Per maggiori informazioni → [Wiki - “loop chiuso completo”](../AdvancedOptions/FullClosedLoop.md) e vedi anche **HCL**.

**FGM** = Flash Glucose Monitor (monitor flash della glicemia), come Abbott Freestyle Libre. Per maggiori informazioni → [Wiki - “Sorgente Glicemia”](#Config-Builder-bg-source) e vedi anche “CGM”.

**git** = uno strumento per conservare e scaricare il codice sorgente di **AAPS**.

**GitHub** = un servizio web che ospita il codice sorgente di **AAPS** e il suo controllo delle versioni (tiene traccia delle modifiche ai file e coordina il lavoro su di essi, soprattutto per i team), e può anche creare l'app. Serve anche per gli aggiornamenti dell'**APK**. Per maggiori informazioni → [Wiki - “Aggiornare l'APK”](../Maintenance/UpdateToNewVersion.md).

**Glimp** = un'app per raccogliere i valori da Freestyle Libre.

**HCL (o Hybrid Closed Loop)** = un loop che automatizza l'erogazione di insulina tra i pasti, ma richiede ancora che l'utente faccia il bolo per i pasti. Quasi tutti i sistemi in uso ogni giorno, compreso **AAPS**, sono loop chiusi ibridi → vedi anche **FCL** / **Loop chiuso**.

**IC (I:C, ICR, CR, rapporto carboidrati)** = Rapporto Insulina-Carboidrati. Nota: per convenzione si esprime in g/U, anche se la sigla fa pensare al contrario.

**IOB** = insulina attiva (Insulin On Board). L'insulina attiva nel corpo dell'utente. Vedi [Wiki - Insulina attiva](#aaps-screens-iob)

**ISF** = Insulin Sensitivity Factor (fattore di sensibilità insulinica). La diminuzione attesa della glicemia dovuta a una unità di insulina. L'unità è mg/dL/U oppure mmol/L/U. Le due non sono equivalenti senza una conversione!

**Keystore (o JKS)** = un Java Key Store: un file cifrato in cui vengono conservati i tuoi certificati e le tue chiavi personali da sviluppatore, necessari per creare (e ricreare) il tuo **AAPS**.

**LGS** = Low Glucose Suspend (sospensione per glicemia bassa). Vedi [Wiki - Sospensione per glicemia bassa](#KeyAapsFeatures-LGS)

**LineageOS** = sistema operativo libero e open source per smartphone e altri dispositivi. Se usi Accu-Chek Combo, vedi [Wiki - micro Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md).

**File di log** = i registri di **AAPS** con le azioni dell'utente (utili per cercare e risolvere problemi). Maggiori informazioni → [Wiki - 'File di log'](../GettingHelp/AccessingLogFiles.md).

**maxIOB** = IOB totale massimo. È una funzione di sicurezza e impedisce ad **AAPS** di erogare più insulina di quanto impostato dall'utente. Maggiori informazioni → [Wiki - 'IOB totale massimo che OpenAPS non può superare'](#Open-APS-features-maximum-total-iob-openaps-cant-go-over).

**min_5m_carbimpact** = funzione di sicurezza: un calcolo dell'assorbimento predefinito dei carboidrati, usato quando non si può stabilirlo dalle reazioni della glicemia dell'utente. Per maggiori informazioni → [Wiki - “min_5m_carbimpact”](#Preferences-min_5m_carbimpact).

**Nightscout** = progetto open source per accedere ai dati del **CGM** e creare report. Il centro dei dati di **AAPS** dell'utente: può creare report per vedere i dati storici di **Nightscout**, come HbA1c attesa, tempo nel target o ricerca di schemi nei dati tramite il grafico dei percentili, ecc.

**Nightscout** → vedi anche **Nightscout Reporter**. È particolarmente utile per i genitori che seguono la gestione del diabete dei figli.

**Nightscout Reporter Tool** = uno strumento che crea report in PDF dai dati dell'app web di Nightscout. Vedi 'Nightscout Reporter', 'NS Reporter' su Facebook.

**NSClient** (**NSClientV3**) = il plugin di **AAPS** che sincronizza i dati con **Nightscout** (**Configurazione** → **Comunicazione**). Non è la stessa cosa di **AAPSClient**, l'app per chi segue. Maggiori informazioni → [Wiki - 'NSClient'](#Preferences-nsclient).

**OpenAPS** = Open Artificial Pancreas System, il progetto che ha preceduto AAPS e ne è la base.

**Sistema a loop aperto** = una funzione di **AAPS** che suggerisce delle regolazioni, che l'utente deve eseguire a mano in **AAPS**. Maggiori informazioni → [Wiki - 'Loop aperto'](#KeyAapsFeatures-OpenLoop).

**Oref0 / Oref1** = rilevamento della sensibilità e "reference design implementation version 0/1" (versione 0/1 dell'implementazione di riferimento). È l'algoritmo principale di OpenAPS. Per maggiori informazioni → [Wiki - “rilevamento della sensibilità”](../DailyLifeWithAaps/SensitivityDetectionAndCob.md).

**OS-AID** = Open-Source Automated Insulin Delivery (erogazione automatica dell'insulina open source). Un sistema **AID** costruito con software open source, come **AAPS**, **OpenAPS**, Loop o Trio. Questi sistemi non sono approvati formalmente dagli enti sanitari (FDA, NHS ecc.) → vedi anche **AID**.

**Tempo di picco** = il momento in cui l'insulina erogata ha il massimo effetto. Maggiori informazioni → [Wiki - 'Durata dell'azione dell'insulina (DIA) e picco'](#Config-Builder-insulin-dia).

**PH** = Pump History (storico del micro). Lo trovi nello storico dei trattamenti di **AAPS**: apri il **menu** (☰) in alto a sinistra nella schermata principale e scegli **Trattamenti**.

**Previsioni** = previsioni della **glicemia** futura, basate su calcoli diversi. Maggiori informazioni → [Wiki - 'linee di previsione'](#aaps-screens-prediction-lines).

**Profilo** = le impostazioni di base della terapia dell'utente (velocità basale, **DIA**, **IC**, **ISF**, target di **glicemia**). **AAPS** usa solo i profili creati in **AAPS** (**Gestisci** → **Profilo**), ma i **Profili** di **Nightscout** possono essere copiati (sincronizzati) in **AAPS**. Maggiori informazioni → [Wiki - 'Il tuo profilo AAPS'](../SettingUpAaps/YourAapsProfile.md).

**Cambio profilo** = passaggio (temporaneo) del **Profilo** dell'utente a un altro **Profilo** salvato in **AAPS**.

**Percentuale del profilo** = un aumento o una diminuzione percentuale (temporanea) applicata al **Profilo** dell'utente per un periodo di tempo scelto.

**RES** = spia di stato per il cambio serbatoio in ritardo, mostrata nella riga di stato della schermata principale di **AAPS** → vedi anche **BAT** / **CAN** / **SEN**.

**RileyLink** = dispositivo hardware open source che fa da ponte tra Bluetooth Low Energy (BLE) e la comunicazione wireless a 916 MHz (usata dai vecchi micro Medtronic) o a 433 MHz (usata dai micro Omnipod Eros).

**SAGE** = Sensor AGE (età del sensore). Mostrata nella schermata principale di **AAPS** e in **Nightscout**, in base alle voci **Inserimento sensore** del Careportal dell'utente → vedi anche **Nightscout**.

**SEN** = spia di stato per il cambio sensore in ritardo, mostrata nella riga di stato della schermata principale di **AAPS** → vedi anche **BAT** / **CAN** / **RES**.

**Rilevamento sensibilità** = calcolo della sensibilità all'insulina in seguito a esercizio fisico, ormoni, ecc. vedi anche → [DIABETTECH - 'Autosens'](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/).

**Rumore del sensore** = un termine per descrivere le letture instabili del **CGM**, che fanno "saltare" i valori di **glicemia**. Maggiori informazioni → [Wiki - 'Smoothing dei dati glicemici'](../CompatibleCgms/SmoothingBloodGlucoseData.md).

**SMB** = Super Micro Bolus. Una funzione di **AAPS** che eroga l'insulina più in fretta per correggere la **glicemia**. Maggiori informazioni → [Wiki - '**SMB**'](#Open-APS-features-super-micro-bolus-smb) e vedi anche **UAM**.

**Super bolo** = spostamento di insulina dalla basale al bolo per correggere più in fretta la **glicemia**.

**TBB** = total base basal (somma della velocità basale nelle 24 ore) → vedi anche **TBR** / **TDD**.

**TBR** = basale temporanea (temporary basal rate) → vedi anche **TBB** / **TDD**.

**TDD** = total daily dose (dose giornaliera totale: bolo + basale al giorno) → vedi anche **TBB** / **TBR**.

**TT** = target temporaneo (temporary target): aumento o diminuzione temporanea del target (intervallo) di **glicemia** dell'utente, ad es. per mangiare o fare sport. Maggiori informazioni → [Wiki - 'Target Temporanei'](../DailyLifeWithAaps/TempTargets.md).

**UAM** = unannounced meals (pasti non dichiarati). Rilevamento di un aumento importante della **glicemia** dovuto a pasti, adrenalina o altre cause, con il tentativo di correggerlo. Maggiori informazioni → [Wiki - 'UAM'](#enable-uam) e vedi anche **SMB**.

**Micro virtuale** (Virtual pump) = una funzione di **AAPS** che permette all'utente di provare le funzioni di **AAPS**, o permette alle persone con diabete il cui modello di micro non ha un driver **AAPS** di usare **AAPS** come loop aperto → vedi anche **Loop aperto**.

**Sfondo** (Wallpaper) = l'immagine di sfondo di **AAPS**, vedi la pagina dei telefoni.

**xDrip** = software open source per leggere i sistemi **CGM**.

**Zero-temp** = basale temporanea allo 0% (nessuna erogazione di insulina basale).

→ vedi anche [la documentazione di OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Resources/glossary.html)