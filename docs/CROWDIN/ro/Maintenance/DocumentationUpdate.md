- - -
tocdepth: 1
- - -

# Actualizări și modificări ale documentației

## Octombrie 2026

- [Construirea în browser cu AAPS Builder](#aaps-builder): versiunea 8 a fluxului de construire, întreținută acum de dezvoltatorii AAPS în depozitul [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder). Configurarea este cu un pas mai scurtă: [pasul 1](#aaps-builder-step1) din [pagina de configurare](#aaps-builder-setup) creează depozitul dumneavoastră privat ca o copie a acelui depozit, cu fluxul de construire deja inclus, deci nu mai trebuie adăugat niciun flux. De acum înainte, pașii de construire sunt actualizați pentru dumneavoastră: depozitul dumneavoastră rulează la fiecare construire versiunea publicată de dezvoltatorii AAPS, fără nicio modificare din partea dumneavoastră (și tot fără construire automată). Construirea în sine nu se schimbă, iar depozitul dumneavoastră existent continuă să funcționeze. Pentru a primi aceste actualizări automate, înlocuiți o singură dată fișierul `.github/workflows/build.yml` așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates). Secretul dumneavoastră `KEYSTORE_SET` rămâne neschimbat. [Pasul opțional Google Drive](#aaps-builder-google-drive) funcționează acum chiar pe pagina de configurare, pe telefon sau pe computer: nu mai este nevoie de fișier de pregătire @psonnera
- [Ceasurile inteligente și AAPS](#watches-external-companion-apps): secțiunea **Samsung Tizen** devine **Aplicații tip companion externe** și listează aplicațiile care citesc transmisia (broadcast) **AAPS** (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 și versiunile ulterioare se conectează direct la **AAPS**, fără xDrip+: au fost adăugați pașii de configurare, rezumați și în [Configurație](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) și [Monitorizarea la distanță](../RemoteFeatures/RemoteMonitoring.md). Ceasuri Bluejay: GTS întrerupt, modelul actual a fost actualizat @psonnera
- [Construirea în browser cu AAPS Builder](#aaps-builder): versiunea 6 a fluxului de construire. Pașii de construire folosesc acum versiuni exacte, verificate, ale instrumentelor GitHub și ale mașinii de construire, iar construirea explică clar când a fost lipit textul greșit în secretul `KEYSTORE_SET`. [Pagina de configurare](#aaps-builder-setup) face acum parte din documentație și este tradusă, vă verifică numele de utilizator GitHub și oferă ajutor mai clar pentru secret, pentru „Page not found” (404) și pentru aplicația GitHub. Dacă fișierul dumneavoastră `.github/workflows/build.yml` indică versiunea 5 sau mai veche, înlocuiți-l așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates) @psonnera
- [Instalatorul web AAPS](#web-installer): este acum o pagină din documentație, tradusă ca celelalte. Adresa veche funcționează în continuare @psonnera
- [Construirea în browser cu AAPS Builder](#aaps-builder): versiunea 3 a fluxului de construire adaugă varianta `aapsclient3Release` (**AAPSClient3**, AAPS 4.0 și versiunile ulterioare). Pentru a o construi, înlocuiți fișierul `.github/workflows/build.yml` așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): aplicația Dexcom G7 modificată (patched, DiaKEM) a fost eliminată, deoarece nu mai funcționează pentru instalările noi @psonnera
- [Construirea în browser cu AAPS Builder](#aaps-builder): versiunea 2 a fluxului de construire. Construirile săptămânale automate au fost eliminate (fără program, fără variabilele `AUTO_BUILD` / `AUTO_VARIANT`, fără etichete `built/…`): fiecare construire este pornită de dumneavoastră, cu versiunea și varianta alese de dumneavoastră, iar fluxul are doar acces de citire la depozitul dumneavoastră. Dacă fișierul dumneavoastră `.github/workflows/build.yml` indică versiunea 1, înlocuiți-l așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates). Au fost adăugate capturi de ecran pentru fiecare pas @psonnera
- [Construirea în browser cu AAPS Builder](#aaps-builder): fluxul de construire face acum parte din această documentație. Fără depozit șablon: creați un depozit privat gol și adăugați fluxul din pagina de configurare (pasul nou 2). Fluxul nu mai verifică un depozit extern pentru actualizări. Dacă ați creat depozitul din șablonul anterior, înlocuiți `.github/workflows/build.yml` cu fluxul din pagina de configurare, așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates) @psonnera
- Pagină nouă [Construirea în browser cu AAPS Builder](#aaps-builder): construiți AAPS de pe un telefon Android, cu o pagină de configurare găzduită pe acest site, cu construiri săptămânale automate și fără fișier de pregătire. Înlocuiește instrucțiunile Android ale construirii în browser (paginile File Manager Plus au fost eliminate). AAPS Builder creat de @dio99, documentație @psonnera

## August 2026

- [Transferul și instalarea AAPS pe telefonul dumneavoastră inteligent](../SettingUpAaps/TransferringAndInstallingAaps.md): pagina *Verificarea dezvoltatorilor Android* a fost integrată în ghidul de instalare, a fost adăugat [instalatorul web](#android-developer-verification-web) (instalați APK direct din browser, scutit de verificare) și ADB wireless @psonnera

## Iulie 2026

- [Introducere în APS și AAPS](../Getting-Started/Introduction.md): verificarea exactității secțiunii despre APS. Titlul și linkul citării Frontiers au fost corectate, citarea a fost reformulată ca material de fundal, nu ca ghid actual al pieței, afirmațiile despre dual-hormonal și bucla complet închisă au fost actualizate, s-a precizat că regulatorul nu este întotdeauna o aplicație de telefon, denumirile comerciale și numărul de utilizatori fără sursă au fost eliminate, iar OS-AID a fost corectat în *Open-Source Automated Insulin Delivery* @psonnera
- [Glosar](../UsefulLinks/Glossary.md): au fost adăugate intrările **AID**, **FCL**, **HCL** și **OS-AID**, cu trimiteri din **APS** și **Buclă închisă** @psonnera
- Pagină nouă [Verificarea dezvoltatorilor Android](#android-developer-verification): impactul cerinței de verificare anunțate de Google asupra instalării aplicațiilor construite de utilizator, cu metode de instalare gratuite (ADB, flux avansat, cont de distribuție limitată) @psonnera

## Iunie 2026

- [Construirea în browser](#browser-build): restructurată într-un flux pe mai multe pagini, care începe cu decizia (Fork → keystore Opțiunea 1/Opțiunea 2, cu o pagină dedicată pentru fiecare dispozitiv → Google Drive → Construire → Depanare); filele imbricate au fost eliminate, iar instalarea File Manager Plus a devenit un pas bine evidențiat @psonnera
- [Introducere în APS și AAPS](../Getting-Started/Introduction.md): terminologia a trecut de la *DIY* la *OS-AID* (Open-Source Automated Insulin Delivery), au fost adăugate Trio și Stelo, iar tabelul de compatibilitate pentru pompe/CGM a fost actualizat @tmhastings

## Martie 2026

- [Opțiunea de construire din linia de comandă (CLI) a fost adăugată](../SettingUpAaps/CLIBuild.md) @je-l
- *Computer Build* a fost redenumit *Android Studio Build*. Numele fișierelor au fost păstrate pentru adrese URL.

## ianuarie 2025

- Versiunea [3.4](#version3400) și o serie de actualizări ale documentației (Asistent de configurare, versiunile pentru construirea pe calculator, Configurație)
- Lista CGM a fost actualizată. Dexcom G5, Tomato și Glimp au fost eliminate.
- [Interfața pentru rotația locurilor de aplicare](#Aapsscreens-site-rotation)
- [Mod de funcționare](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## Decembrie 2025

- [Ajustarea profilului](../GettingHelp/ProfileTuning.md) de la @robrub

## Octombrie 2025

- DiaKEM: instalările noi nu funcționează după actualizarea serverelor @psonnera
- Aplicația Libre 2 modificată (patched) a fost eliminată (depășită): nu funcționează cu senzorii noi @psonnera
- Pagina Omnipod DASH a fost refăcută @XiTatiON

## August 2025

- Versiunile și cerințele preliminare Android Studio au fost actualizate
- Versiunea [3.3.2.1](#version3321) a fost adăugată, iar referințele la Android 16 au fost eliminate (problemă rezolvată)
- [Construirea în browser](#browser-build) a fost adăugată @Angus

## Mai 2025

- Pagina [de actualizare la 3.2.0.4](#update-aaps-3204) a fost adăugată @psonnera

## ianuarie 2025

- Funcția de [apăsare lungă](#Preferences-quick-wizard) pentru Asistentul Rapid @emilise
- Pagina [ISF dinamic](../DailyLifeWithAaps/DynamicISF.md) a fost rescrisă @emilise

## Decembrie 2024

- Documentația [versiunii 3.3](#version3300) @emilise

## Noiembrie 2024

- Actualizarea paginii [Profilul dumneavoastră AAPS](../SettingUpAaps/YourAapsProfile.md) @emilise
- Reorganizarea conținutului [Ceasuri inteligente Wear OS](../WearOS/BuildingAapsWearOS.md) @psonnera

## Octombrie 2024

- Actualizarea mai multor pagini:
  - [Cât timp durează](#preparing-how-long-will-it-take), [Prezentare generală componentă](../Getting-Started/ComponentOverview.md), [Îndeplinirea obiectivelor](../SettingUpAaps/CompletingTheObjectives.md), [Profilul dumneavoastră AAPS](../SettingUpAaps/YourAapsProfile.md), [Config Builder](../SettingUpAaps/ConfigBuilder.md) și [Setări](../SettingUpAaps/Preferences.md), [Ecranele AAPS](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [Calcul COB](../DailyLifeWithAaps/CobCalculation.md), [ISF dinamic](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Instrucțiuni de construire pentru Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Lucrări tehnice (procesul de publicare a documentației, organizarea fișierelor...) @psonnera și @emilise

***

Istoricul lipsă din martie 2022 până în septembrie 2024

Odată cu refacerea versiunii 3.2, unele informații depășite au fost eliminate. Le puteți găsi în versiunea anterioară a documentației:

Documentația pentru AAPS 3.1 este disponibilă [aici](https://androidaps.readthedocs.io/en/3.1/index.html).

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
