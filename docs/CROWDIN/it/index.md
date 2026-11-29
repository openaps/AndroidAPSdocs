# Benvenuto nella documentazione di AAPS

![immagine](./images/basic-outline-of-AAPS.png)

```{admonition} Latest Release
:class: note

31 ottobre 2026: è uscita la versione 4.0.0. Controlla le [Note di rilascio](#latestrelease) per vedere le novità e segui le istruzioni del [manuale di aggiornamento](./Maintenance/UpdateToNewVersion.md) per aggiornare.

```

Android APS (**AAPS**) è un'app open source per le persone che convivono con il diabete insulino-dipendente. È un sistema di pancreas artificiale (APS) che funziona su smartphone Android. **AAPS** usa un algoritmo software OpenAPS e punta a fare ciò che fa un vero pancreas: mantenere la glicemia entro limiti sani grazie all'erogazione automatica di insulina. Per usare **AAPS** servono **tre** dispositivi compatibili: **(1)** un telefono Android, **(2)** un sistema di monitoraggio continuo della glicemia (CGM) e **(3)** un micro per insulina approvato FDA/CE. Puoi aggiungere anche **(4)** servizi cloud per controllare **AAPS** da remoto, condividere i tuoi dati e salvarli su un server di report, e **(5)** uno smartwatch.

Questa documentazione spiega come configurare e usare **AAPS**. Puoi navigare nella documentazione di **AAPS** con il menu a sinistra (e la comoda funzione **Cerca nei documenti**), oppure con l'[indice](#index-aaps-documentation-index) in fondo a questa pagina.

## Panoramica della documentazione di AAPS ("i documenti")

Sezione **1) Per iniziare**: l'[Introduzione](Getting-Started/Introduction.md) spiega il concetto generale di ciò che deve fare un sistema di pancreas artificiale (APS). Spiega il contesto del loop in generale, perché è nato **AAPS**, confronta **AAPS** con altri sistemi e tratta la sicurezza. Dà suggerimenti su come parlare di **AAPS** con il tuo team di cura, spiega perché devi creare tu l'app **AAPS** invece di scaricarla e dà una panoramica della tipica connettività di un sistema **AAPS**. Tratta anche l'accessibilità e chi può trarre vantaggio da **AAPS**.

[Prepararsi a iniziare con AAPS](./Getting-Started/PreparingForAaps.md) spiega meglio gli aspetti di sicurezza e quali telefoni, CGM (sistemi di monitoraggio continuo della glicemia) e micro per insulina sono compatibili con **AAPS**. Dà una panoramica del percorso che farai e un calendario indicativo per arrivare a usare tutte le funzioni di **AAPS**. Questa sezione ti prepara dal punto di vista tecnico a mettere insieme il tuo sistema **AAPS** nel modo più rapido ed efficiente possibile. La sottosezione [CGM compatibili](./Getting-Started/CompatiblesCgms.md) spiega come ottimizzare la configurazione del tuo CGM e quali opzioni di smoothing sono le migliori.

Ora che hai ben chiaro il percorso, puoi iniziare a montare il tuo loop **AAPS**.

La sezione **2) Creare l'app** spiega perché devi creare tu l'app **AAPS** invece di scaricarla, e ti guida passo dopo passo nella sua [creazione](./SettingUpAaps/BuildingAaps.md) (con un browser, Android Studio o la riga di comando) e poi nel trasferimento e nell'installazione sul telefono. Inizia con un passo facoltativo: creare un [account Google dedicato](./UsefulLinks/DedicatedGoogleAccountForAaps.md) dove conservare le tue build e i tuoi backup. Spiega anche la [verifica degli sviluppatori Android](#android-developer-verification), una modifica che Google introduce da settembre 2026 e che riguarda il modo di installare le app create da soli.

La sezione **3) Configurare il server di report** spiega come scegliere e [configurare il tuo server di report](./SettingUpAaps/SettingUpTheReportingServer.md) (Nightscout o Tidepool) per rivedere e condividere i tuoi dati.

La sezione **4) [Configurare AAPS](./SettingUpAaps/SetupWizard.md)** spiega come configurare l'app **AAPS** con la configurazione guidata, collegarla alla tua app CGM e a un micro reale o virtuale, e collegare **AAPS** al tuo server di report. Poi scopri tutto ciò che **AAPS** può fare, con un percorso sicuro, attento e graduale. Così sei certo che tu (o tuo figlio) conosca bene e si trovi a proprio agio con tutti i livelli e le configurazioni dei menu, prima di passare alla fase successiva, di solito chiamata il prossimo "Obiettivo". Continui così finché non hai abbastanza esperienza per iniziare a usare le opzioni più avanzate dell'app. Questi Obiettivi sono pensati per sbloccare gradualmente più funzioni di **AAPS** e passare dal Loop aperto al Loop chiuso.

La sezione **5) [Vita quotidiana con AAPS](./DailyLifeWithAaps/AapsScreens.md)** tratta le funzioni principali di **AAPS**, per aiutarti a usare (e personalizzare) **AAPS**. Comprende: capire le schermate, i CHO attivi, la sensibilità, l'ISF Dinamico, il cambio profilo, i Target Temporanei, i carboidrati estesi (o eCarbs), le automazioni e [rivedere i tuoi dati](./Maintenance/Reviewing.md) nel browser della cronologia e nelle statistiche. Tratta anche temi frequenti come gestire diversi tipi di pasto, come comportarsi con i cambi di cannula e sensore, gli aggiornamenti dello smartphone, il cambio dell'ora legale, i [viaggi con AAPS](DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) e lo sport. Le domande e risposte più comuni si trovano nella sezione sulla risoluzione dei problemi.

La sezione **6) [Funzioni remote di AAPS](./RemoteFeatures/RemoteControl.md)** mette in luce un vero punto di forza di **AAPS**. Ci sono molte possibilità per inviare comandi da remoto ad **AAPS**, o semplicemente seguirne i dati. È utile sia a chi assiste minori e vuole usare **AAPS**, sia agli adulti con diabete che vogliono controllare la glicemia (e altri dati) in modo più comodo che solo sul telefono (su un orologio, in auto _ecc._), o che desiderano far seguire i dati anche alle persone vicine. Questa sezione spiega anche come usare Android Auto per vedere la glicemia in auto.

La sezione **7) [Smartwatch Wear OS](./WearOS/BuildingAapsWearOS.md)** dà informazioni e procedure per usare uno smartwatch Android **Wear OS** con i quadranti dedicati di **AAPS** o con quadranti personalizzati, come telecomando del telefono o solo come indicatore.


La sezione **8) [Manutenzione di AAPS](./Maintenance/ExportImportSettings.md)** spiega come esportare e salvare le tue impostazioni (molto importante se perdi o rompi il telefono), riporta le note dell'ultima versione, spiega come aggiornare **AAPS** e che cosa succede quando una versione arriva a fine vita. Puoi aspettarti una nuova versione e 2-3 aggiornamenti obbligatori all'anno. Questi aggiornamenti sono necessari, come per ogni software, perché correggono piccoli errori e migliorano **AAPS**. C'è una sezione dedicata agli "aggiornamenti" nella risoluzione dei problemi, con le domande più comuni.

La sezione **9) [Aiuto e risoluzione dei problemi](GettingHelp/WhereCanIGetHelp.md)** ti indica i posti migliori dove trovare aiuto generale su **AAPS**. È l'unico posto dove andare quando qualcosa non funziona: l'hub [Risoluzione problemi](GettingHelp/GeneralTroubleshooting.md) raccoglie, per argomento, le soluzioni ai problemi più comuni e le [Domande frequenti (FAQ)](UsefulLinks/FAQ.md) rispondono alle domande più frequenti. È molto importante, per metterti in contatto il prima possibile con altre persone, chiarire i dubbi e risolvere i problemi più comuni. Molte persone usano già **AAPS** con successo, ma prima o poi ognuno ha una domanda che non riesce a risolvere da solo. Grazie al grande numero di utenti, i tempi di risposta alle domande sono di solito molto rapidi, in genere poche ore. Non preoccuparti di chiedere aiuto: non esistono domande stupide! Invitiamo gli utenti di qualsiasi livello di esperienza a fare tutte le domande che ritengono necessarie per iniziare in sicurezza. Questa sezione comprende la risoluzione dei problemi generale per **AAPS** e **AAPSClient** (un'app companion di sola visualizzazione), e spiega come inviare agli sviluppatori i dati di **AAPS** (file di log) per un controllo, se pensi che ci sia un problema tecnico di **AAPS**.

La sezione **10)** tratta le **[Opzioni avanzate di AAPS](./AdvancedOptions/FullClosedLoop.md)**, come passare dall'uso di **AAPS** con loop ibrido (bolo per i pasti _ecc._) al full closed loop (senza bolo), come [mettere a punto il tuo profilo](./GettingHelp/ProfileTuning.md) e usare Autotune, e illustra le modalità di sviluppo e di engineering. La maggior parte degli utenti si trova benissimo con la versione principale, o "Master", di **AAPS**, senza guardare queste opzioni. Questa sezione è per chi ha già un buon controllo e vuole migliorare ancora il proprio sistema.

Nella sezione **11) [Come aiutare AAPS](SupportingAaps/HowCanIHelp.md)** trovi le informazioni per sostenere questo progetto. Puoi donare denaro, attrezzature o competenze. Puoi proporre o fare tu stesso modifiche alla documentazione, aiutare con la [traduzione della documentazione](SupportingAaps/Translations.md) e condividere i tuoi dati con il progetto Open Humans.

La sezione **12) Risorse** contiene documentazione archiviata o aggiuntiva, tra cui una sottosezione per i [clinici](UsefulLinks/ClinicianGuideToAaps.md) interessati alla tecnologia open source del pancreas artificiale come **AAPS**, o per i pazienti che vogliono condividere queste informazioni con i propri clinici. Il tema è trattato anche nell'introduzione. In questa sezione trovi anche altri riferimenti e risorse sul diabete e sul loop. Include il [Glossario](./UsefulLinks/Glossary.md), un elenco degli acronimi (o nomi brevi) usati in **AAPS**. Qui trovi, per esempio, che cosa significano i termini ISF o TT.


 ### Vuoi iniziare con **AAPS**? Scopri di più su **AAPS** nell'[Introduzione](Getting-Started/Introduction.md).

```{admonition} SAFETY NOTICE
:class: danger
La sicurezza di **AAPS** dipende dalle funzioni di sicurezza del tuo hardware (telefono, micro, CGM). Usa solo un micro e un CGM completamente funzionanti e approvati FDA/CE. Non usare micro o ricevitori CGM rotti, modificati o costruiti in proprio. Usa solo materiali di consumo originali (inseritori, cannule e serbatoi di insulina) approvati dal produttore per il tuo micro e il tuo CGM. L'uso di materiali non testati o modificati può causare imprecisioni ed errori nel dosaggio dell'insulina, con un rischio significativo per l'utente. 

Non usare **AAPS** se prendi inibitori dell'SGLT-2 (gliflozine), perché abbassano i livelli di zucchero nel sangue. Aumenti il rischio di chetoacidosi diabetica (DKA) per la ridotta erogazione di insulina e di ipoglicemia per i livelli più bassi di zucchero nel sangue. 
```

```{admonition} Disclaimer
:class: note

- Tutte le informazioni e il codice descritti qui sono solo a scopo informativo e didattico. Usa [Nightscout](https://nightscout.github.io/) e **AAPS** a tuo rischio e non usare le informazioni o il codice per prendere decisioni mediche. Nightscout al momento non fa alcun tentativo di conformità alla normativa HIPAA sulla privacy. 
- Il codice di github.com è usato senza garanzia né supporto formale di alcun tipo. Per i dettagli, leggi il file LICENSE di questo repository.
- Tutti i nomi di prodotti e aziende, i marchi, i marchi di servizio, i marchi registrati e i marchi di servizio registrati sono di proprietà dei rispettivi titolari. Vengono usati solo a scopo informativo e non implicano alcuna affiliazione o approvazione da parte loro.

**AAPS** non ha alcun legame con, e non è approvato da: [SOOIL](http://www.sooil.com/eng/), [Dexcom](https://www.dexcom.com/), [Accu-Chek, Roche Diabetes Care](https://www.accu-chek.com/), [Insulet](https://www.insulet.com/), [Medtronic](https://www.medtronic.com/), [Diaconn](https://www.diaconn.com/en/index.html), [EOFlow](http://www.eoflow.com/), [MicroTech Medical (Equil)](https://www.microtechmd.com/), [Medtrum](https://www.medtrum.com/), [Senseonics (Eversense)](https://www.senseonics.com/), [i-SENS (CareSens)](https://i-sens.com/), [POCTech](https://poctechcorp.com/en/), [Ottai](https://ottai.com/) o [Syai](https://www.syai.com/).

```

(index-aaps-documentation-index)=

## Indice della documentazione di AAPS

```{toctree}
:caption: Usare questa documentazione
:titlesonly:

Cambiare lingua e versione <./NavigateDoc/ChangeLanguageVersion.md>
Cercare nella documentazione <./NavigateDoc/SearchDoc.md>
Aggiornamenti della documentazione <./Maintenance/DocumentationUpdate.md>
```
```{toctree}
:caption: 1) Per iniziare

Introduzione ad APS e AAPS <./Getting-Started/Introduction.md>
Prepararsi a iniziare con AAPS <./Getting-Started/PreparingForAaps.md>
Panoramica dei componenti <./Getting-Started/ComponentOverview.md>
- Micro compatibili <./Getting-Started/CompatiblePumps.md>
- CGM compatibili <./Getting-Started/CompatiblesCgms.md>
- Telefoni <./Getting-Started/Phones.md>
- Smartwatch e AAPS <./Getting-Started/Watches.md>
```

```{toctree}
:caption: 2) Creare l'app

Un account Google dedicato per AAPS (opzionale) <./UsefulLinks/DedicatedGoogleAccountForAaps.md>
Creare AAPS <./SettingUpAaps/BuildingAaps.md>
- Build da browser <./SettingUpAaps/BrowserBuild.md>
- Build con Android Studio <./SettingUpAaps/ComputerBuild.md>
- Build da riga di comando <./SettingUpAaps/CLIBuild.md>
Trasferire e installare AAPS sul telefono <./SettingUpAaps/TransferringAndInstallingAaps.md>
```
```{toctree}
:caption: 3) Configurare il server di report

Configurare il server di report <./SettingUpAaps/SettingUpTheReportingServer.md>
- Nightscout <./SettingUpAaps/Nightscout.md>
- Tidepool <./SettingUpAaps/Tidepool.md>
```
```{toctree}
:caption: 4) Configurare AAPS

Configurazione guidata di AAPS <./SettingUpAaps/SetupWizard.md>
Il tuo profilo AAPS <./SettingUpAaps/YourAapsProfile.md>
Modificare la configurazione di AAPS <./SettingUpAaps/ChangeAapsConfiguration.md>
- Configurazione <./SettingUpAaps/ConfigBuilder.md>
- Impostazioni <./SettingUpAaps/Preferences.md>
Obiettivi <./SettingUpAaps/CompletingTheObjectives.md>
```

```{toctree}
:caption: 5) Vita quotidiana con AAPS

Le schermate di AAPS <./DailyLifeWithAaps/AapsScreens.md>
Funzioni principali di AAPS <./DailyLifeWithAaps/KeyAapsFeatures.md>
Calcolo dei CHO attivi (COB) <./DailyLifeWithAaps/CobCalculation.md>
Rilevamento della sensibilità <./DailyLifeWithAaps/SensitivityDetectionAndCob.md>
ISF Dinamico <./DailyLifeWithAaps/DynamicISF.md>
Cambio profilo e Percentuale profilo <./DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md>
Target Temporanei <./DailyLifeWithAaps/TempTargets.md>
Carboidrati estesi (eCarbs) <./DailyLifeWithAaps/ExtendedCarbs.md>
Assistente Rapido <./DailyLifeWithAaps/QuickWizards.md>
Scene <./DailyLifeWithAaps/Scenes.md>
Automazioni <./DailyLifeWithAaps/Automations.md>
Barra QuickLaunch <./DailyLifeWithAaps/QuickLaunch.md>
Widget della schermata Home <./DailyLifeWithAaps/Widgets.md>
Database degli alimenti <./DailyLifeWithAaps/Food.md>
Ricerca globale <./DailyLifeWithAaps/GlobalSearch.md>
Rivedere i tuoi dati <./Maintenance/Reviewing.md>
AAPS per i bambini <./DailyLifeWithAaps/AapsForChildren.md>
Micro e cannule <./DailyLifeWithAaps/PumpsAndCannulas.md>
Cambio di fuso orario e ora legale <./DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md>

```

```{toctree}
:caption: 6) Funzioni remote di AAPS

Monitoraggio remoto <./RemoteFeatures/RemoteMonitoring.md>
Solo monitoraggio <./RemoteFeatures/FollowingOnly.md>
Android Auto <./RemoteFeatures/AndroidAuto.md>
Controllo remoto <./RemoteFeatures/RemoteControl.md>
L'app AAPSClient <./RemoteFeatures/AapsClient.md>
Controllo Master ↔ Client <./RemoteFeatures/ClientMasterControl.md>
Comandi SMS <./RemoteFeatures/SMSCommands.md>

```
```{toctree}
:caption: 7) Smartwatch Wear OS

AAPS per Wear OS <./WearOS/BuildingAapsWearOS.md>
Usare lo smartwatch <./WearOS/WearOsSmartwatch.md>
Controllo remoto <./RemoteFeatures/RemoteControlWearOS.md>
Riferimento per i quadranti personalizzati <./ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md>
Sito di scambio per quadranti personalizzati <./ExchangeSiteCustomWatchfaces/index.md>

```

```{toctree}
:caption: 8) Manutenzione di AAPS

Creare e ripristinare i backup <./Maintenance/ExportImportSettings.md>
Note di rilascio <./Maintenance/ReleaseNotes.md>
Cosa è cambiato in AAPS v4 <./Maintenance/V4Changes.md>
Aggiornare a una nuova versione o a un altro branch <./Maintenance/UpdateToNewVersion.md>
- Aggiornare con un browser (fork) <./Maintenance/UpdateBrowserBuild.md>
- Aggiornare con Android Studio <./Maintenance/UpdateComputerBuild.md>
Fine del ciclo di vita <./Maintenance/EndOfLife.md>

```

```{toctree}
:caption: 9) Aiuto e risoluzione dei problemi

Dove posso trovare aiuto? <./GettingHelp/WhereCanIGetHelp.md>
Risoluzione problemi (inizia da qui) <./GettingHelp/GeneralTroubleshooting.md>
- Risoluzione problemi Bluetooth <./GettingHelp/BluetoothTroubleshooting.md>
- Risoluzione problemi di NSClient <./GettingHelp/TroubleshootingNsClient.md>
- Risoluzione problemi di Android Studio <./GettingHelp/TroubleshootingAndroidStudio.md>
- Build da browser: risoluzione problemi <./GettingHelp/BrowserBuildTroubleshooting.md>
- Reinstallare AAPS con un nuovo keystore <./GettingHelp/ReinstallAaps.md>
- Accedere ai file di log <./GettingHelp/AccessingLogFiles.md>
Domande frequenti (FAQ) <./UsefulLinks/FAQ.md>
```

```{toctree}
:caption: 10) Opzioni avanzate di AAPS

Full Closed Loop <./AdvancedOptions/FullClosedLoop.md>
Mettere a punto il Profilo di AAPS <./GettingHelp/ProfileTuning.md>
Autotune <./AdvancedOptions/Autotune.md>
Concentrazione dell'insulina <./AdvancedOptions/InsulinConcentration.md>
Branch di sviluppo (dev) <./AdvancedOptions/DevBranch.md>
Build da browser: cherry-pick di un commit <./AdvancedOptions/BrowserBuildCherryPick.md>

```
```{toctree}
:caption: 11) Come sostenere AAPS

Come aiutare AAPS <./SupportingAaps/HowCanIHelp.md>
Modificare la documentazione <./SupportingAaps/HowToEditTheDocs.md>
Tradurre app e documentazione <./SupportingAaps/Translations.md>
Stato delle traduzioni di app e documentazione <./SupportingAaps/StateOfTranslations.md>
Open Humans Uploader <./SupportingAaps/OpenHumans.md>

```
```{toctree}
:caption: 12) Risorse

Glossario <./UsefulLinks/Glossary.md>
Risorse generali sul diabete e sul loop <./UsefulLinks/BackgroundReading.md>
Per i clinici <./UsefulLinks/ClinicianGuideToAaps.md>
```
