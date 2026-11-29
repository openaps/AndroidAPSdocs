- - -
tocdepth: 1
- - -

# Aggiornamenti e modifiche della documentazione

## Ottobre 2026

- [Browser build with AAPS Builder](#aaps-builder): build workflow version 8, now maintained by the AAPS developers in the [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) repository. Setting up is one step shorter: [step 1](#aaps-builder-step1) of the [setup page](#aaps-builder-setup) creates your private repository as a copy of that repository, with the build workflow already in it, so there is no workflow to add any more. From now on the build steps are updated for you: your repository runs the version released by the AAPS developers at every build, without any change on your side (and still no automatic build). La build in sé non cambia e il tuo repository esistente continua a funzionare. To get these automatic updates, replace your `.github/workflows/build.yml` once as explained in [Updating AAPS](#aaps-builder-updates). Your `KEYSTORE_SET` secret stays as it is. The optional [Google Drive step](#aaps-builder-google-drive) now works on the setup page itself, on a phone or a computer: no preparation file needed @psonnera
- [Smartwatch e AAPS](#watches-external-companion-apps): la sezione **Samsung Tizen** diventa **App companion esterne** ed elenca le app che leggono la trasmissione (broadcast) di **AAPS** (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 and later connect directly to **AAPS** without xDrip+: setup steps added, also summarized in [Configuration](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) and [Remote monitoring](../RemoteFeatures/RemoteMonitoring.md). Orologi Bluejay: GTS non più prodotto, aggiornato il modello attuale @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 6. The build steps now use exact, reviewed versions of GitHub's tools and build machine, and the build explains clearly when the wrong text was pasted into the `KEYSTORE_SET` secret. The [setup page](#aaps-builder-setup) is now part of the documentation and translated, checks your GitHub username, and has clearer help for the secret, "Page not found" (404) and the GitHub app. If your `.github/workflows/build.yml` says version 5 or earlier, replace it as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- [AAPS web installer](#web-installer): now a documentation page, translated like the others. Il vecchio indirizzo funziona ancora @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 3 adds the `aapsclient3Release` variant (**AAPSClient3**, AAPS 4.0 and later). To build it, replace your `.github/workflows/build.yml` as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): removed the patched Dexcom G7 app (DiaKEM), which no longer works for new installs @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 2. Automatic weekly builds are removed (no schedule, no `AUTO_BUILD` / `AUTO_VARIANT` variables, no `built/…` tags): every build is started by you, with the version and variant you choose, and the workflow only has read access to your repository. If your `.github/workflows/build.yml` says version 1, replace it as explained in [Updating AAPS](#aaps-builder-updates). Added screenshots for every step @psonnera
- [Browser build with AAPS Builder](#aaps-builder): the build workflow is now part of this documentation. No template repository: you create an empty private repository and add the workflow from the setup page (new step 2). Il workflow non controlla più gli aggiornamenti in un repository esterno. If you created your repository from the earlier template, replace `.github/workflows/build.yml` with the workflow from the setup page as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- New page [Browser build with AAPS Builder](#aaps-builder): build AAPS from an Android phone with a setup page hosted on this site, with automatic weekly builds and no preparation file. It replaces the Android instructions of the browser build (File Manager Plus pages removed). AAPS Builder creato da @dio99, documentazione di @psonnera

## Agosto 2026

- [Transferring and Installing AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md): merged the *Android developer verification* page into the installation guide, added the [web installer](#android-developer-verification-web) (install the APK straight from the browser, exempt from verification) and wireless ADB @psonnera

## Luglio 2026

- [Introduction](../Getting-Started/Introduction.md): accuracy review of the APS section. Corrected the Frontiers citation title and link, reframed it as background rather than a current market guide, updated the dual-hormone and full closed loop statements, clarified that the controller is not always a phone app, removed commercial brand names and unsourced user counts, and fixed OS-AID to *Open-Source Automated Insulin Delivery* @psonnera
- [Glossary](../UsefulLinks/Glossary.md): added **AID**, **FCL**, **HCL** and **OS-AID** entries, cross-linked from **APS** and **Closed Loop** @psonnera
- New page [Android developer verification](#android-developer-verification): impact of Google's upcoming verification requirement on installing self-built apps, with free installation methods (ADB, advanced flow, limited distribution account) @psonnera

## Giugno 2026

- [Browser Build](#browser-build): restructured into a decision-first, multi-page flow (Fork → keystore Option 1/Option 2 with a dedicated page per device → Google Drive → Build → Troubleshooting); removed nested tabs and made installing File Manager Plus a prominent step @psonnera
- [Introduction](../Getting-Started/Introduction.md): terminology switched from *DIY* to *OS-AID* (Open-Source Automated Insulin Delivery), added Trio and Stelo, updated pump/CGM compatibility table @tmhastings

## Marzo 2026

- [Add CLI Build option](../SettingUpAaps/CLIBuild.md) @je-l
- Rename *Computer Build* to *Android Studio Build*. Mantenuti i nomi dei file per gli URL.

## Gennaio 2025

- [3.4](#version3400) release and documentation update roll-up (Wizard, Computer build versions, Config Builder)
- CGM list update. Rimossi Dexcom G5, Tomato e Glimp.
- [Interfaccia per la rotazione dei siti](#Aapsscreens-site-rotation)
- [Modalità esecuzione](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## Dicembre 2025

- [Profile tuning](../GettingHelp/ProfileTuning.md) from @robrub

## Ottobre 2025

- DiaKEM: le nuove installazioni non funzionano dopo l'aggiornamento dei server @psonnera
- Removed Libre 2 patched app (obsolete): doesn't work with new sensors @psonnera
- Pagina di Omnipod DASH rielaborata @XiTatiON

## Agosto 2025

- Updated versions and Android Studio prerequisites
- Added [3.3.2.1](#version3321) release, removed Android 16 references (fixed)
- Added [Browser Build](#browser-build) @Angus

## Maggio 2025

- Aggiunta la [pagina di aggiornamento alla 3.2.0.4](#update-aaps-3204) @psonnera

## Gennaio 2025

- Quick wizard [long press feature](#Preferences-quick-wizard) @emilise
- Pagina [ISF Dinamico](../DailyLifeWithAaps/DynamicISF.md) riscritta @emilise

## Dicembre 2024

- Documentazione della [versione 3.3](#version3300) @emilise

## Novembre 2024

- Update of [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md) @emilise
- Riorganizzazione dei contenuti sugli [smartwatch Wear OS](../WearOS/BuildingAapsWearOS.md) @psonnera

## Ottobre 2024

- Aggiornamento di diverse pagine:
  - [How long will it take](#preparing-how-long-will-it-take), [Component Overview](../Getting-Started/ComponentOverview.md), [Completing the objectives](../SettingUpAaps/CompletingTheObjectives.md), [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md), [Config Builder](../SettingUpAaps/ConfigBuilder.md) & [Preferences](../SettingUpAaps/Preferences.md), [AAPS screens](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [COB Calculation](../DailyLifeWithAaps/CobCalculation.md), [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Building instructions for Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Lavoro tecnico (processo di pubblicazione della documentazione, organizzazione dei file...) @psonnera e @emilise

***

Missing history from March 2022 to September 2024

With 3.2 rework, some obsolete information was removed. You can find it in the previous documentation version:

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
