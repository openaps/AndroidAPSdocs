- - -
tocdepth: 1
- - -

# Aggiornamenti e modifiche della documentazione

## Ottobre 2026

- [Build da browser con AAPS Builder](#aaps-builder): versione 8 del workflow di build, ora gestita dagli sviluppatori di AAPS nel repository [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder). La configurazione è più breve di un passaggio: il [passaggio 1](#aaps-builder-step1) della [pagina di configurazione](#aaps-builder-setup) crea il tuo repository privato come copia di quel repository, con il workflow di build già incluso, quindi non devi più aggiungere nessun workflow. D'ora in poi i passaggi di build vengono aggiornati per te: il tuo repository usa a ogni build la versione rilasciata dagli sviluppatori di AAPS, senza nessuna modifica da parte tua (e ancora senza build automatica). La build in sé non cambia e il tuo repository esistente continua a funzionare. Per avere questi aggiornamenti automatici, sostituisci una volta il tuo file `.github/workflows/build.yml` come spiegato in [Aggiornare AAPS](#aaps-builder-updates). Il tuo segreto `KEYSTORE_SET` resta com'è. Il [passaggio facoltativo di Google Drive](#aaps-builder-google-drive) ora funziona nella pagina di configurazione stessa, da telefono o da computer: non serve nessun file di preparazione @psonnera
- [Smartwatch e AAPS](#watches-external-companion-apps): la sezione **Samsung Tizen** diventa **App companion esterne** ed elenca le app che leggono la trasmissione (broadcast) di **AAPS** (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 e successive si collegano direttamente a **AAPS** senza xDrip+: aggiunti i passaggi di configurazione, riassunti anche in [Configurazione](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) e [Monitoraggio remoto](../RemoteFeatures/RemoteMonitoring.md). Orologi Bluejay: GTS non più prodotto, aggiornato il modello attuale @psonnera
- [Build da browser con AAPS Builder](#aaps-builder): versione 6 del workflow di build. I passaggi di build ora usano versioni esatte e verificate degli strumenti di GitHub e della macchina di build. Inoltre la build spiega chiaramente quando nel segreto `KEYSTORE_SET` è stato incollato il testo sbagliato. La [pagina di configurazione](#aaps-builder-setup) ora fa parte della documentazione ed è tradotta, controlla il tuo nome utente GitHub e offre un aiuto più chiaro sul segreto, su "Pagina non trovata" (404) e sull'app GitHub. Se il tuo file `.github/workflows/build.yml` indica la versione 5 o precedente, sostituiscilo come spiegato in [Aggiornare AAPS](#aaps-builder-updates) @psonnera
- [Web installer di AAPS](#web-installer): ora è una pagina della documentazione, tradotta come le altre. Il vecchio indirizzo funziona ancora @psonnera
- [Build da browser con AAPS Builder](#aaps-builder): la versione 3 del workflow di build aggiunge la variante `aapsclient3Release` (**AAPSClient3**, AAPS 4.0 e successive). Per crearla, sostituisci il tuo file `.github/workflows/build.yml` come spiegato in [Aggiornare AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): rimossa l'app Dexcom G7 modificata (patched) (DiaKEM), che non funziona più per le nuove installazioni @psonnera
- [Build da browser con AAPS Builder](#aaps-builder): versione 2 del workflow di build. Le build settimanali automatiche sono state rimosse (nessuna pianificazione, nessuna variabile `AUTO_BUILD` / `AUTO_VARIANT`, nessun tag `built/…`): ogni build viene avviata da te, con la versione e la variante che scegli, e il workflow ha solo l'accesso in lettura al tuo repository. Se il tuo file `.github/workflows/build.yml` indica la versione 1, sostituiscilo come spiegato in [Aggiornare AAPS](#aaps-builder-updates). Aggiunte schermate per ogni passaggio @psonnera
- [Build da browser con AAPS Builder](#aaps-builder): il workflow di build ora fa parte di questa documentazione. Nessun repository modello: crei un repository privato vuoto e aggiungi il workflow dalla pagina di configurazione (nuovo passaggio 2). Il workflow non controlla più gli aggiornamenti in un repository esterno. Se hai creato il tuo repository dal modello precedente, sostituisci `.github/workflows/build.yml` con il workflow della pagina di configurazione, come spiegato in [Aggiornare AAPS](#aaps-builder-updates) @psonnera
- Nuova pagina [Build da browser con AAPS Builder](#aaps-builder): crea AAPS da un telefono Android con una pagina di configurazione ospitata su questo sito, con build settimanali automatiche e senza file di preparazione. Sostituisce le istruzioni Android della build da browser (rimosse le pagine su File Manager Plus). AAPS Builder creato da @dio99, documentazione di @psonnera

## Agosto 2026

- [Trasferire e installare AAPS sul telefono](../SettingUpAaps/TransferringAndInstallingAaps.md): la pagina sulla *verifica degli sviluppatori Android* è stata unita alla guida all'installazione, è stato aggiunto il [web installer](#android-developer-verification-web) (installa l'APK direttamente dal browser, esente dalla verifica) ed è stato aggiunto ADB wireless @psonnera

## Luglio 2026

- [Introduzione](../Getting-Started/Introduction.md): revisione di accuratezza della sezione sull'APS. Corretti il titolo e il link della citazione di Frontiers, riformulata come informazione di contesto e non come guida attuale al mercato, aggiornate le affermazioni su doppio ormone e full closed loop, chiarito che il controller non è sempre un'app per telefono, rimossi i nomi commerciali e i numeri di utenti senza fonte, e corretto OS-AID in *Open-Source Automated Insulin Delivery* @psonnera
- [Glossario](../UsefulLinks/Glossary.md): aggiunte le voci **AID**, **FCL**, **HCL** e **OS-AID**, con rimandi da **APS** e **Loop chiuso** @psonnera
- Nuova pagina [Verifica degli sviluppatori Android](#android-developer-verification): impatto del futuro obbligo di verifica di Google sull'installazione di app create da te, con metodi di installazione gratuiti (ADB, procedura avanzata, account di distribuzione limitata) @psonnera

## Giugno 2026

- [Build da browser](#browser-build): riorganizzata in un percorso su più pagine che parte dalla scelta (Fork → keystore Opzione 1/Opzione 2 con una pagina dedicata per ogni dispositivo → Google Drive → Build → Risoluzione problemi); rimosse le schede annidate e resa evidente l'installazione di File Manager Plus @psonnera
- [Introduzione](../Getting-Started/Introduction.md): la terminologia passa da *DIY* a *OS-AID* (Open-Source Automated Insulin Delivery), aggiunti Trio e Stelo, aggiornata la tabella di compatibilità di micro e CGM @tmhastings

## Marzo 2026

- [Aggiunta l'opzione Build da riga di comando (CLI)](../SettingUpAaps/CLIBuild.md) @je-l
- *Computer Build* rinominato in *Android Studio Build*. Mantenuti i nomi dei file per gli URL.

## Gennaio 2025

- Versione [3.4](#version3400) e riepilogo degli aggiornamenti della documentazione (Calcolatore, versioni della build da computer, Configurazione)
- Aggiornamento dell'elenco dei CGM. Rimossi Dexcom G5, Tomato e Glimp.
- [Interfaccia per la rotazione dei siti](#Aapsscreens-site-rotation)
- [Modalità esecuzione](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## Dicembre 2025

- [Mettere a punto il Profilo di AAPS](../GettingHelp/ProfileTuning.md) da @robrub

## Ottobre 2025

- DiaKEM: le nuove installazioni non funzionano dopo l'aggiornamento dei server @psonnera
- Rimossa l'app Libre 2 modificata (patched), perché obsoleta: non funziona con i nuovi sensori @psonnera
- Pagina di Omnipod DASH rielaborata @XiTatiON

## Agosto 2025

- Aggiornate le versioni e i prerequisiti di Android Studio
- Aggiunta la versione [3.3.2.1](#version3321), rimossi i riferimenti ad Android 16 (corretti)
- Aggiunta la [Build da browser](#browser-build) @Angus

## Maggio 2025

- Aggiunta la [pagina di aggiornamento alla 3.2.0.4](#update-aaps-3204) @psonnera

## Gennaio 2025

- Assistente Rapido - [funzione di pressione prolungata](#Preferences-quick-wizard) @emilise
- Pagina [ISF Dinamico](../DailyLifeWithAaps/DynamicISF.md) riscritta @emilise

## Dicembre 2024

- Documentazione della [versione 3.3](#version3300) @emilise

## Novembre 2024

- Aggiornamento di [Il tuo Profilo AAPS](../SettingUpAaps/YourAapsProfile.md) @emilise
- Riorganizzazione dei contenuti sugli [smartwatch Wear OS](../WearOS/BuildingAapsWearOS.md) @psonnera

## Ottobre 2024

- Aggiornamento di diverse pagine:
  - [Quanto tempo ci vorrà](#preparing-how-long-will-it-take), [Panoramica dei componenti](../Getting-Started/ComponentOverview.md), [Obiettivi](../SettingUpAaps/CompletingTheObjectives.md), [Il tuo profilo AAPS](../SettingUpAaps/YourAapsProfile.md), [Configurazione](../SettingUpAaps/ConfigBuilder.md) e [Preferenze](../SettingUpAaps/Preferences.md), [Le schermate di AAPS](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [Calcolo dei CHO attivi](../DailyLifeWithAaps/CobCalculation.md), [ISF Dinamico](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Istruzioni per creare l'APK con Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Lavoro tecnico (processo di pubblicazione della documentazione, organizzazione dei file...) @psonnera e @emilise

***

Cronologia mancante da marzo 2022 a settembre 2024

Con la revisione della versione 3.2, sono state rimosse alcune informazioni obsolete. Le trovi nella versione precedente della documentazione:

La documentazione di AAPS 3.1 è disponibile [qui](https://androidaps.readthedocs.io/en/3.1/index.html).

***

```{dropdown} Older updates (2019 to 2022)
**Febbraio 2022**

- [Segnale di avviso sulla qualità della glicemia](#aaps-screens-bg-warning-sign) @tanja
- [Aggiornamento del micro Medtronic](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [Controlli necessari dopo l'aggiornamento ad AAPS 3.0](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- Documentazione aggiornata per AAPS 3.0 (in parte) @xJoe
- [Wear OS per AAPS 3.0](../WearOS/WearOsSmartwatch.md) @peterleimbach

**Gennaio 2022**

- [Risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md) - aggiornamento @tanja

**Dicembre 2021**

- [Creare l'APK](../SettingUpAaps/BuildingAaps.md) - aggiornamento ad Android Studio Arctic Fox | 2020.3.1 @tanja
- Aggiunte informazioni su [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) @MilosKozak

**Novembre 2021**

- Buone pratiche per calibrare un sensore Libre 2
- [ISF](../UsefulLinks/FAQ.md) - nuova formulazione dell'impatto
- Aggiornamento della pagina di [risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- Rimossa l'app [Dexcom](../CompatibleCgms/DexcomG6.md) modificata (patched), perché è obsoleta

**Ottobre 2021**

- [Note di rilascio](ReleaseNotes.md) di AAPS 3.0 beta

**Settembre 2021**

- Specifiche consigliate del computer per [creare l'app AAPS](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**Giugno 2021**

- [Installazione manuale dei quadranti (sideload)](../WearOS/WearOsSmartwatch.md)

**Aprile 2021**

- Elenco dei [dispositivi di comunicazione](#CompatiblePumps-additional-communication-device) per i micro Omnipod e Medtronic
- Previsioni di AAPS in [Nightscout](#Nightscout-manual-nightscout-setup)

**Marzo 2021**

- La comunicazione tra gli sviluppatori è passata da gitter a [discord](https://discord.gg/4fQUWHZ4Mw)

**Febbraio 2021**

- Nuova barra di navigazione e [cambio lingua](../NavigateDoc/ChangeLanguageVersion.md)

**Gennaio 2021**

- [Scheda Azione](#screens-action-tab) - più dettagli nella pagina "Schermate di AAPS"
- Dexcom G6 con [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- [Livello della batteria](#screens-sensor-level-battery) del lettore smart per Libre
- [Obiettivi](#objectives-objective3) - nuove domande
- Altre [nuove funzioni di AAPS 2.8.0](#Releasenotes-version-2-8-0)

**Dicembre 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) - l'app modificata (patched) non funziona con i sensori USA
- [Limiti fissi di OpenAPS](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3 - installazione manuale di Google Play Services

**Ottobre 2020**

- Accu-Chek Combo - aggiornamento sull'[adeguamento dell'ora legale](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight - opzione per [caricare i valori assoluti](#Accu-Chek-Insight-Pump-settings-in-aaps)
- Log - più dettagli sulla [posizione della cartella](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros - aggiornamento dello stato
- [Comandi SMS - sincronizzazione dell'ora](../RemoteFeatures/SMSCommands.md)

**Settembre 2020**

- Grande aggiornamento per la nuova versione di AAPS 2.7
- Per i dettagli vedi le [note di rilascio](#Releasenotes-version-2-7-0)

**Giugno 2020**

- Libre 2 - più dettagli sull'app Libre Link modificata (patched) e sull'uso dei trasmettitori Bluetooth
- [Viaggi tra fusi orari](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) con Libre 2

**Maggio 2020**

- [Bolo esteso solo per i micro Dana e Insight](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Disattivare la vibrazione di Insight](#Accu-Chek-Insight-Pump-vibration) (solo firmware 3.x)
- [Frequenza minima delle richieste](#Preferences-minimal-request-change) per ridurre il numero di notifiche in modalità loop aperto
- App Libre Link modificata (patched) - verifica che sia stata modificata correttamente
- [Linee di previsione](#aaps-screens-prediction-lines) - più dettagli

**Aprile 2020**

- Inserire insulina con data passata (cioè iniettata con la siringa)
- Il supporto di Android 6 verrà interrotto nella prossima versione master

**Marzo 2020**

- [Creare l'APK con Android Studio 3.6.1](../SettingUpAaps/BuildingAaps.md)
- [DanaRS con firmware v3](../CompatiblePumps/DanaRS-Insulin-Pump.md) **non può essere usato con AAPS al momento!**
- [Bolo esteso e passaggio al loop aperto](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Aggiornare l'APK con Android Studio 3.6.1](../Maintenance/UpdateToNewVersion.md)

**Febbraio 2020**

- Avvertenze sulle Automazioni
- [Autosens](#Open-APS-features-autosens) - breve spiegazione
- Alternative al Careportal
- Funzione [bolo esteso](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) - il loop chiuso verrà disattivato
- Nuovo [plugin Profilo locale](../SettingUpAaps/ConfigBuilder.md)
- Esempio di configurazione - aggiornamento Dexcom G6
- [Versione 2.6.0](#Releasenotes-version-2-6-0) - nuove funzioni importanti
- [Complicazioni dello smartwatch](../WearOS/WearOsSmartwatch.md)

**Gennaio 2020**

- [Correzione manuale dei carboidrati](#screens-bolus-carbs) per le voci di carboidrati errate
- [Dimensione delle immagini](../SupportingAaps/HowToEditTheDocs.md) quando si modifica la documentazione

**Dicembre 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - configurazione con screenshot
- [Accu-Chek Insight e Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) - soluzione alternativa per l'uso
- [Glimp](#Config-Builder-bg-source) - supportata la versione 4.15.57 e successive
- [Quadranti](../WearOS/WearOsSmartwatch.md) - grande aggiornamento, con molti più dettagli
- [Complicazioni dei quadranti](#Watchfaces-complications) - usa il tuo quadrante preferito con i dati di AAPS

**Novembre 2019**

- [Automazione - disattivazione quando si disattiva il loop](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 - aggiornamento sulla sostituzione del trasmettitore](#xdrip-replace-transmitter)
- [Bolo esteso - perché non funziona in un loop](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [FAQ - sport](#FAQ-sports)
- [Schermata principale - linee sul grafico](#aaps-screens-main-graph)
- [Insight - Disattivare i valori assoluti in NS Client](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Micro Medtronic - possibili voci doppie](../CompatiblePumps/MedtronicPump.md)
- [Nuovo tutorial per Freestyle Libre 2](../CompatibleCgms/Libre2.md)
- [Cambio profilo con percentuale - esempio](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [Aggiornamento dei comandi SMS](../RemoteFeatures/SMSCommands.md)
- [Risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Risoluzione problemi - raccolta di link](../GettingHelp/GeneralTroubleshooting.md)
- Aggiornamento - guida rapida per utenti esperti
- Documentazione - aggiornamento di [modifica](#edit-the-docs-code-syntax) e [traduzione](#translations-translation-of-the-documentation).

**Ottobre 2019**

- Aggiornamenti per la [versione 2.5 di AAPS](#Releasenotes-version-2-5-0) (soprattutto nella [pagina di aggiornamento](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight - opzioni di log](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Calcolo dei COB in una pagina separata](../DailyLifeWithAaps/CobCalculation.md)
- [COB - rilevamento di valori COB errati](#CobCalculation-detection-of-wrong-cob-values)
- [Dexcom G6 - risoluzione problemi specifica](#DexcomG6-troubleshooting-g6)
- [Obiettivi - aggiornamento alla versione 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [Aggiornamento delle Preferenze](../SettingUpAaps/Preferences.md)
- [Inibitori SGLT-2 - non usarli durante il loop](#PreparingForAaps-no-sglt-2-inhibitors)
- [Risoluzione problemi dei comandi SMS](#SMSCommands-troubleshooting)
- [xDrip - aggiornamento sulla sostituzione del trasmettitore G6](#xdrip-replace-transmitter)

**Settembre 2019**

- [Automazione](../DailyLifeWithAaps/Automations.md)
- [Calcolatore del bolo](#AapsScreens-wrong-cob-detection) - assorbimento lento dei carboidrati
- [Sicurezza di Nightscout](#Nightscout-security-considerations)
- [Spostamento orario del profilo](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (più dettagli)
- [Monitoraggio remoto](../RemoteFeatures/RemoteMonitoring.md)
- [Cos'è un sistema a loop chiuso?](#Introduction-what-does-hybrid-closed-loop-mean)

**Agosto 2019**

- Dexcom G6 - regione dell'app modificata (patched)
- [Nuovo trasmettitore Dexcom G6](#xdrip-connect-g6-transmitter-for-the-first-time) ("firefly" / 8G...)
- Di cosa ho bisogno? - nuova struttura e informazioni aggiuntive
- Nuova struttura
```
