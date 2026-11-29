- - -
tocdepth: 1
- - -

# Actualizări și modificări ale documentației

## Octombrie 2026

- [Browser build with AAPS Builder](#aaps-builder): build workflow version 8, now maintained by the AAPS developers in the [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) repository. Setting up is one step shorter: [step 1](#aaps-builder-step1) of the [setup page](#aaps-builder-setup) creates your private repository as a copy of that repository, with the build workflow already in it, so there is no workflow to add any more. From now on the build steps are updated for you: your repository runs the version released by the AAPS developers at every build, without any change on your side (and still no automatic build). The build itself does not change, and your existing repository keeps working. To get these automatic updates, replace your `.github/workflows/build.yml` once as explained in [Updating AAPS](#aaps-builder-updates). Your `KEYSTORE_SET` secret stays as it is. The optional [Google Drive step](#aaps-builder-google-drive) now works on the setup page itself, on a phone or a computer: no preparation file needed @psonnera
- [Smartwatches and AAPS](#watches-external-companion-apps): the **Samsung Tizen** section becomes **External Companion Apps** and lists the apps that read the **AAPS** broadcast (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 and later connect directly to **AAPS** without xDrip+: setup steps added, also summarized in [Configuration](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) and [Remote monitoring](../RemoteFeatures/RemoteMonitoring.md). Bluejay watches: GTS discontinued, current model updated @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 6. The build steps now use exact, reviewed versions of GitHub's tools and build machine, and the build explains clearly when the wrong text was pasted into the `KEYSTORE_SET` secret. The [setup page](#aaps-builder-setup) is now part of the documentation and translated, checks your GitHub username, and has clearer help for the secret, "Page not found" (404) and the GitHub app. If your `.github/workflows/build.yml` says version 5 or earlier, replace it as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- [AAPS web installer](#web-installer): now a documentation page, translated like the others. Adresa veche funcționează în continuare @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 3 adds the `aapsclient3Release` variant (**AAPSClient3**, AAPS 4.0 and later). Pentru a o construi, înlocuiți fișierul `.github/workflows/build.yml` așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): removed the patched Dexcom G7 app (DiaKEM), which no longer works for new installs @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 2. Automatic weekly builds are removed (no schedule, no `AUTO_BUILD` / `AUTO_VARIANT` variables, no `built/…` tags): every build is started by you, with the version and variant you choose, and the workflow only has read access to your repository. If your `.github/workflows/build.yml` says version 1, replace it as explained in [Updating AAPS](#aaps-builder-updates). Au fost adăugate capturi de ecran pentru fiecare pas @psonnera
- [Browser build with AAPS Builder](#aaps-builder): the build workflow is now part of this documentation. No template repository: you create an empty private repository and add the workflow from the setup page (new step 2). The workflow no longer checks an outside repository for updates. If you created your repository from the earlier template, replace `.github/workflows/build.yml` with the workflow from the setup page as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- New page [Browser build with AAPS Builder](#aaps-builder): build AAPS from an Android phone with a setup page hosted on this site, with automatic weekly builds and no preparation file. Înlocuiește instrucțiunile Android ale construirii în browser (paginile File Manager Plus au fost eliminate). AAPS Builder created by @dio99, docs @psonnera

## August 2026

- [Transferring and Installing AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md): merged the *Android developer verification* page into the installation guide, added the [web installer](#android-developer-verification-web) (install the APK straight from the browser, exempt from verification) and wireless ADB @psonnera

## Iulie 2026

- [Introduction](../Getting-Started/Introduction.md): accuracy review of the APS section. Corrected the Frontiers citation title and link, reframed it as background rather than a current market guide, updated the dual-hormone and full closed loop statements, clarified that the controller is not always a phone app, removed commercial brand names and unsourced user counts, and fixed OS-AID to *Open-Source Automated Insulin Delivery* @psonnera
- [Glossary](../UsefulLinks/Glossary.md): added **AID**, **FCL**, **HCL** and **OS-AID** entries, cross-linked from **APS** and **Closed Loop** @psonnera
- New page [Android developer verification](#android-developer-verification): impact of Google's upcoming verification requirement on installing self-built apps, with free installation methods (ADB, advanced flow, limited distribution account) @psonnera

## Iunie 2026

- [Browser Build](#browser-build): restructured into a decision-first, multi-page flow (Fork → keystore Option 1/Option 2 with a dedicated page per device → Google Drive → Build → Troubleshooting); removed nested tabs and made installing File Manager Plus a prominent step @psonnera
- [Introduction](../Getting-Started/Introduction.md): terminology switched from *DIY* to *OS-AID* (Open-Source Automated Insulin Delivery), added Trio and Stelo, updated pump/CGM compatibility table @tmhastings

## Martie 2026

- [Add CLI Build option](../SettingUpAaps/CLIBuild.md) @je-l
- Rename *Computer Build* to *Android Studio Build*. Preserve file names for URLs.

## ianuarie 2025

- Versiunea [3.4](#version3400) și o serie de actualizări ale documentației (Asistent de configurare, versiunile pentru construirea pe calculator, Configurație)
- CGM list update. Dexcom G5, Tomato și Glimp au fost eliminate.
- [Site rotation UI](#Aapsscreens-site-rotation)
- [Mod de funcționare](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## Decembrie 2025

- [Ajustarea profilului](../GettingHelp/ProfileTuning.md) de la @robrub

## Octombrie 2025

- DiaKEM: instalările noi nu funcționează după actualizarea serverelor @psonnera
- Removed Libre 2 patched app (obsolete): doesn't work with new sensors @psonnera
- Pagina Omnipod DASH a fost refăcută @XiTatiON

## August 2025

- Updated versions and Android Studio prerequisites
- Added [3.3.2.1](#version3321) release, removed Android 16 references (fixed)
- Added [Browser Build](#browser-build) @Angus

## Mai 2025

- Added [3.2.0.4 upgrade page](#update-aaps-3204) @psonnera

## ianuarie 2025

- Quick wizard [long press feature](#Preferences-quick-wizard) @emilise
- [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) page rewritten @emilise

## Decembrie 2024

- Documentation of [3.3 version](#version3300) @emilise

## Noiembrie 2024

- Actualizarea paginii [Profilul dumneavoastră AAPS](../SettingUpAaps/YourAapsProfile.md) @emilise
- Reorganization of [Wear OS Smartwatches](../WearOS/BuildingAapsWearOS.md) content @psonnera

## Octombrie 2024

- Actualizarea mai multor pagini:
  - [How long will it take](#preparing-how-long-will-it-take), [Component Overview](../Getting-Started/ComponentOverview.md), [Completing the objectives](../SettingUpAaps/CompletingTheObjectives.md), [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md), [Config Builder](../SettingUpAaps/ConfigBuilder.md) & [Preferences](../SettingUpAaps/Preferences.md), [AAPS screens](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [Calcul COB](../DailyLifeWithAaps/CobCalculation.md), [ISF dinamic](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Instrucțiuni de construire pentru Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Lucrări tehnice (procesul de publicare a documentației, organizarea fișierelor...) @psonnera și @emilise

***

Missing history from March 2022 to September 2024

With 3.2 rework, some obsolete information was removed. Le puteți găsi în versiunea anterioară a documentației:

AAPS 3.1 documentation is available [here](https://androidaps.readthedocs.io/en/3.1/index.html).

***

```{dropdown} Older updates (2019 to 2022)
**Februarie 2022**

- [Semnul de avertizare pentru calitatea glicemiei](#aaps-screens-bg-warning-sign) @tanja
- [Actualizare pentru pompa Medtronic](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [Verificări necesare după actualizarea la AAPS 3.0](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- Actualizarea documentației pentru AAPS 3.0 (parțial) @xJoe
- [Wear OS pentru AAPS 3.0](../WearOS/WearOsSmartwatch.md) @peterleimbach

**Ianuarie 2022**

- [Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md) - actualizare @tanja

**Decembrie 2021**

- [Construirea APK](../SettingUpAaps/BuildingAaps.md) - actualizare pentru Android Studio Arctic Fox | 2020.3.1 @tanja
- Au fost adăugate informații despre [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) @MilosKozak

**Noiembrie 2021**

- Bune practici pentru calibrarea unui senzor Libre 2
- [ISF](../UsefulLinks/FAQ.md) - reformularea efectului
- Actualizare [Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- A fost eliminată aplicația [Dexcom](../CompatibleCgms/DexcomG6.md) modificată, pentru că este învechită

**Octombrie 2021**

- [Note de lansare](ReleaseNotes.md) AAPS 3.0 beta

**Septembrie 2021**

- Specificațiile recomandate ale computerului pentru [construirea aplicației AAPS](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**Iunie 2021**

- [Instalarea manuală a cadranelor (sideload)](../WearOS/WearOsSmartwatch.md)

**Aprilie 2021**

- Lista [dispozitivelor de comunicare](#CompatiblePumps-additional-communication-device) pentru pompele Omnipod și Medtronic
- Predicțiile AAPS în [Nightscout](#Nightscout-manual-nightscout-setup)

**Martie 2021**

- Comunicarea dezvoltatorilor s-a mutat de pe gitter pe [Discord](https://discord.gg/4fQUWHZ4Mw)

**Februarie 2021**

- Bară de navigare nouă și [schimbarea limbii](../NavigateDoc/ChangeLanguageVersion.md)

**Ianuarie 2021**

- [Fila Acțiuni](#screens-action-tab) - mai multe detalii pe pagina „Ecranele AAPS”
- Dexcom G6 cu [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- [Nivelul bateriei](#screens-sensor-level-battery) cititorului inteligent Libre
- [Obiective](#objectives-objective3) - întrebări noi
- Alte [funcții noi din AAPS 2.8.0](#Releasenotes-version-2-8-0)

**Decembrie 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) - aplicația modificată nu funcționează cu senzorii din SUA
- [Limite fixe OpenAPS (stabilite în cod)](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3 - instalarea manuală a Google Play Service

**Octombrie 2020**

- Accu-Chek Combo - actualizare despre [ajustarea orei la trecerea la ora de vară](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight - opțiunea de a [încărca valori absolute](#Accu-Chek-Insight-Pump-settings-in-aaps)
- Jurnale - mai multe detalii despre [locația dosarului](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros - actualizare de stare
- [Comenzi prin SMS - sincronizarea orei](../RemoteFeatures/SMSCommands.md)

**Septembrie 2020**

- Actualizare majoră pentru noua versiune AAPS 2.7
- Pentru detalii vedeți [notele de lansare](#Releasenotes-version-2-7-0)

**Iunie 2020**

- Libre 2 - mai multe detalii despre aplicația Libre Link modificată și folosirea transmițătoarelor Bluetooth
- [Călătoria între fusuri orare](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) cu Libre 2

**Mai 2020**

- [Bolus extins doar pentru pompele Dana și Insight](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight - dezactivarea vibrației](#Accu-Chek-Insight-Pump-vibration) (doar firmware 3.x)
- [Schimbarea minimă pentru cerere](#Preferences-minimal-request-change), pentru a reduce numărul de notificări în modul buclă deschisă
- Aplicația Libre Link modificată - verificați dacă este modificată corect
- [Liniile de predicție](#aaps-screens-prediction-lines) - mai multe detalii

**Aprilie 2020**

- Înregistrarea insulinei cu o oră din trecut (de ex. administrată cu seringa)
- Suportul pentru Android 6 va fi întrerupt în următoarea versiune master

**Martie 2020**

- [Construirea APK cu Android Studio 3.6.1](../SettingUpAaps/BuildingAaps.md)
- [DanaRS cu firmware v3](../CompatiblePumps/DanaRS-Insulin-Pump.md) **nu poate fi folosit în prezent cu AAPS!**
- [Bolus extins și trecerea la buclă deschisă](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Actualizarea APK cu Android Studio 3.6.1](../Maintenance/UpdateToNewVersion.md)

**Februarie 2020**

- Avertismente pentru automatizare
- [Autosens](#Open-APS-features-autosens) - explicație scurtă
- Alternative pentru Careportal
- Funcția [Bolus extins](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) - bucla închisă va fi dezactivată
- [Modulul nou Profil local](../SettingUpAaps/ConfigBuilder.md)
- Exemplu de configurare - actualizare Dexcom G6
- [Versiunea 2.6.0](#Releasenotes-version-2-6-0) - funcții noi importante
- [Complicații Wear](../WearOS/WearOsSmartwatch.md)

**Ianuarie 2020**

- [Corectarea manuală a carbohidraților](#screens-bolus-carbs) pentru înregistrări greșite de carbohidrați
- [Dimensiunea imaginilor](../SupportingAaps/HowToEditTheDocs.md) la editarea documentației

**Decembrie 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - configurare cu capturi de ecran
- [Accu-Chek Insight și Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) - soluție de ocolire pentru folosire
- [Glimp](#Config-Builder-bg-source) - sunt acceptate versiunea 4.15.57 și cele mai noi
- [Cadrane](../WearOS/WearOsSmartwatch.md) - actualizare majoră, mult mai multe detalii
- [Complicații pentru cadrane](#Watchfaces-complications) - folosiți cadranul preferat cu datele AAPS

**Noiembrie 2019**

- [Automatizare - dezactivare la dezactivarea buclei](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 - actualizare despre înlocuirea transmițătorului](#xdrip-replace-transmitter)
- [Bolus extins - de ce nu funcționează în contextul buclei](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [FAQ - sport](#FAQ-sports)
- [Ecranul principal - liniile din grafic](#aaps-screens-main-graph)
- [Insight - dezactivarea valorilor absolute în NS Client](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Pompa Medtronic - posibile înregistrări duble](../CompatiblePumps/MedtronicPump.md)
- [Tutorial nou pentru Freestyle Libre 2](../CompatibleCgms/Libre2.md)
- [Schimbare de profil cu procent - exemplu](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [Actualizarea comenzilor prin SMS](../RemoteFeatures/SMSCommands.md)
- [Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Depanare - colecție de linkuri](../GettingHelp/GeneralTroubleshooting.md)
- Actualizare - ghid rapid pentru utilizatorii cu experiență
- Documentație - actualizare pentru [editare](#edit-the-docs-code-syntax) și [traducere](#translations-translation-of-the-documentation).

**Octombrie 2019**

- Actualizări pentru [AAPS versiunea 2.5](#Releasenotes-version-2-5-0) (mai ales pe [pagina de actualizare](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight - opțiuni de jurnal](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Calculul COB pe o pagină separată](../DailyLifeWithAaps/CobCalculation.md)
- [COB - detectarea valorilor COB greșite](#CobCalculation-detection-of-wrong-cob-values)
- [Depanare specifică pentru Dexcom G6](#DexcomG6-troubleshooting-g6)
- [Actualizarea obiectivelor pentru versiunea 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [Actualizarea preferințelor](../SettingUpAaps/Preferences.md)
- [Inhibitori SGLT-2 - nu îi folosiți cu bucla](#PreparingForAaps-no-sglt-2-inhibitors)
- [Depanarea comenzilor prin SMS](#SMSCommands-troubleshooting)
- [xDrip - actualizare despre înlocuirea transmițătorului G6](#xdrip-replace-transmitter)

**Septembrie 2019**

- [Automatizare](../DailyLifeWithAaps/Automations.md)
- [Calculator de bolus](#AapsScreens-wrong-cob-detection) - absorbție lentă a carbohidraților
- [Securitatea Nightscout](#Nightscout-security-considerations)
- [Decalarea în timp a profilului](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (mai multe detalii)
- [Monitorizarea la distanță](../RemoteFeatures/RemoteMonitoring.md)
- [Ce este un sistem cu buclă închisă?](#Introduction-what-does-hybrid-closed-loop-mean)

**August 2019**

- Dexcom G6 - regiunea aplicației modificate
- [Transmițător nou Dexcom G6](#xdrip-connect-g6-transmitter-for-the-first-time) („firefly” / 8G...)
- De ce am nevoie? - structură nouă și informații suplimentare
- Structură nouă
```
