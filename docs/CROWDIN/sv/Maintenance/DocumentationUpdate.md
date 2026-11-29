- - -
tocdepth: 1
- - -

# Uppdateringar och ändringar i dokumentationen

## Oktober 2026

- [Bygge i webbläsaren med AAPS Builder](#aaps-builder): version 8 av byggarbetsflödet, som nu underhålls av AAPS-utvecklarna i repot [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder). Inställningen har ett steg mindre: [steg 1](#aaps-builder-step1) på [inställningssidan](#aaps-builder-setup) skapar ditt privata repo som en kopia av det repot, med byggarbetsflödet redan på plats. Du behöver alltså inte längre lägga till något arbetsflöde. Från och med nu uppdateras byggstegen åt dig: ditt repo kör den version som AAPS-utvecklarna har släppt vid varje bygge, utan att du behöver ändra något (och fortfarande inget automatiskt bygge). Själva bygget ändras inte, och ditt befintliga repo fortsätter att fungera. För att få dessa automatiska uppdateringar, ersätt din `.github/workflows/build.yml` en gång enligt [Uppdatera AAPS](#aaps-builder-updates). Din hemlighet `KEYSTORE_SET` förblir som den är. Det valfria [steget Google Drive](#aaps-builder-google-drive) fungerar nu direkt på inställningssidan, på en telefon eller en dator: ingen förberedelsefil behövs @psonnera
- [Smartklockor och AAPS](#watches-external-companion-apps): avsnittet **Samsung Tizen** heter nu **Externa hjälpappar** och listar apparna som läser sändningen från **AAPS** (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 och senare ansluter direkt till **AAPS** utan xDrip+: steg för inställning tillagda, också sammanfattade i [Konfiguration](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) och [Fjärrövervakning](../RemoteFeatures/RemoteMonitoring.md). Bluejay-klockor: GTS har slutat tillverkas, nuvarande modell uppdaterad @psonnera
- [Bygge i webbläsaren med AAPS Builder](#aaps-builder): version 6 av byggarbetsflödet. Byggstegen använder nu exakta, granskade versioner av GitHubs verktyg och byggmaskin. Bygget förklarar också tydligt när fel text har klistrats in i hemligheten `KEYSTORE_SET`. [Inställningssidan](#aaps-builder-setup) är nu en del av dokumentationen och översatt. Den kontrollerar ditt användarnamn på GitHub och har tydligare hjälp om hemligheten, "Page not found" (404) och GitHub-appen. Om det står version 5 eller tidigare i din `.github/workflows/build.yml`, ersätt den enligt [Uppdatera AAPS](#aaps-builder-updates) @psonnera
- [AAPS webbinstallerare](#web-installer): nu en sida i dokumentationen, översatt som de andra. Den gamla adressen fungerar fortfarande @psonnera
- [Bygge i webbläsaren med AAPS Builder](#aaps-builder): version 3 av byggarbetsflödet lägger till varianten `aapsclient3Release` (**AAPSClient3**, AAPS 4.0 och senare). För att bygga den, ersätt din `.github/workflows/build.yml` enligt [Uppdatera AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): tagit bort den patchade Dexcom G7-appen (DiaKEM), som inte längre fungerar för nya installationer @psonnera
- [Bygge i webbläsaren med AAPS Builder](#aaps-builder): version 2 av byggarbetsflödet. Automatiska veckobyggen är borttagna (inget schema, inga variabler `AUTO_BUILD` / `AUTO_VARIANT`, inga taggar `built/…`): du startar varje bygge själv, med den version och variant du väljer, och arbetsflödet har bara läsbehörighet till ditt repo. Om det står version 1 i din `.github/workflows/build.yml`, ersätt den enligt [Uppdatera AAPS](#aaps-builder-updates). Skärmbilder tillagda för varje steg @psonnera
- [Bygge i webbläsaren med AAPS Builder](#aaps-builder): byggarbetsflödet är nu en del av denna dokumentation. Inget mallrepo: du skapar ett tomt privat repo och lägger till arbetsflödet från inställningssidan (nytt steg 2). Arbetsflödet letar inte längre efter uppdateringar i ett externt repo. Om du skapade ditt repo från den tidigare mallen, ersätt `.github/workflows/build.yml` med arbetsflödet från inställningssidan enligt [Uppdatera AAPS](#aaps-builder-updates) @psonnera
- Ny sida [Bygge i webbläsaren med AAPS Builder](#aaps-builder): bygg AAPS från en Android-telefon med en inställningssida på denna webbplats, med automatiska veckobyggen och utan förberedelsefil. Den ersätter Android-instruktionerna för bygge i webbläsaren (sidorna om File Manager Plus borttagna). AAPS Builder skapat av @dio99, dokumentation av @psonnera

## Augusti 2026

- [Överföra och installera AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md): sidan *verifiering av Android-utvecklare* är nu en del av installationsguiden. Lagt till [webbinstalleraren](#android-developer-verification-web) (installera APK-filen direkt från webbläsaren, undantagen från verifiering) och trådlös ADB @psonnera

## Juli 2026

- [Introduktion](../Getting-Started/Introduction.md): granskning av korrektheten i avsnittet om APS. Rättat titel och länk för källan från Frontiers och beskrivit den som bakgrund i stället för en aktuell guide till marknaden. Uppdaterat påståendena om dubbelhormonsystem och helt sluten loop, förtydligat att styrenheten inte alltid är en app i telefonen, tagit bort kommersiella varumärken och antal användare utan källa, och rättat OS-AID till *Open-Source Automated Insulin Delivery* @psonnera
- [Ordlista](../UsefulLinks/Glossary.md): lagt till posterna **AID**, **FCL**, **HCL** och **OS-AID**, med länkar från **APS** och **Closed Loop** @psonnera
- Ny sida [verifiering av Android-utvecklare](#android-developer-verification): hur Googles kommande krav på verifiering påverkar installationen av appar som du byggt själv, med gratis sätt att installera (ADB, avancerat flöde, konto för begränsad distribution) @psonnera

## Juni 2026

- [Bygge i webbläsaren](#browser-build): omstrukturerat till ett flöde på flera sidor där du först fattar beslut (Fork → keystore Alternativ 1/Alternativ 2 med en egen sida per enhet → Google Drive → Bygge → Felsökning). Kapslade flikar borttagna och installationen av File Manager Plus är nu ett tydligt steg @psonnera
- [Introduktion](../Getting-Started/Introduction.md): terminologin ändrad från *DIY* till *OS-AID* (Open-Source Automated Insulin Delivery), lagt till Trio och Stelo, uppdaterat tabellen över kompatibla pumpar/CGM @tmhastings

## Mars 2026

- [Lagt till bygge från kommandoraden (CLI)](../SettingUpAaps/CLIBuild.md) @je-l
- Bytt namn från *Bygge på dator* till *Bygge med Android Studio*. Behåller filnamnen i URL:er.

## Januari 2025

- Version [3.4](#version3400) och samlad uppdatering av dokumentationen (guide, versioner för bygge på dator, Konfiguration)
- Uppdaterad lista över CGM. Dexcom G5, Tomato och Glimp borttagna.
- [Gränssnitt för platsrotation](#Aapsscreens-site-rotation)
- [Körläge](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## December 2025

- [Finjustering av profilen](../GettingHelp/ProfileTuning.md) av @robrub

## Oktober 2025

- DiaKEM: nya installationer fungerar inte efter uppgradering av servrarna @psonnera
- Tagit bort patchad app för Libre 2 (föråldrad): den fungerar inte med nya sensorer @psonnera
- Gjort om sidan om Omnipod DASH @XiTatiON

## Augusti 2025

- Uppdaterade versioner och krav för Android Studio
- Lagt till versionen [3.3.2.1](#version3321), tagit bort hänvisningar till Android 16 (åtgärdat)
- Lagt till [Bygge i webbläsaren](#browser-build) @Angus

## Maj 2025

- Lagt till [sida om uppgradering till 3.2.0.4](#update-aaps-3204) @psonnera

## Januari 2025

- [Funktion för långt tryck](#Preferences-quick-wizard) på snabbknappar @emilise
- Sidan [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) har skrivits om @emilise

## December 2024

- Dokumentation av [version 3.3](#version3300) @emilise

## November 2024

- Uppdatering av [Din AAPS-profil](../SettingUpAaps/YourAapsProfile.md) @emilise
- Omorganisation av innehållet om [Wear OS-smartklockor](../WearOS/BuildingAapsWearOS.md) @psonnera

## Oktober 2024

- Uppdatering av flera sidor:
  - [Hur lång tid tar det](#preparing-how-long-will-it-take), [Översikt över komponenterna](../Getting-Started/ComponentOverview.md), [Slutföra målen](../SettingUpAaps/CompletingTheObjectives.md), [Din AAPS-profil](../SettingUpAaps/YourAapsProfile.md), [Konfiguration](../SettingUpAaps/ConfigBuilder.md) och [Inställningar](../SettingUpAaps/Preferences.md), [AAPS-skärmar](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [Beräkning av COB](../DailyLifeWithAaps/CobCalculation.md), [Dynamisk ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Instruktioner för att bygga med Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Tekniskt arbete (process för att publicera dokumentationen, organisation av filer...) @psonnera och @emilise

***

Historik saknas från mars 2022 till september 2024

När version 3.2 gjordes om togs en del föråldrad information bort. Du hittar den i den tidigare versionen av dokumentationen:

Dokumentationen för AAPS 3.1 finns [här](https://androidaps.readthedocs.io/en/3.1/index.html).

***

```{dropdown} Older updates (2019 to 2022)
**Februari 2022**

- [Varningstecken för BG-kvalitet](#aaps-screens-bg-warning-sign) @tanja
- [Uppdatering om Medtronic-pump](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [Nödvändiga kontroller efter uppdatering till AAPS 3.0](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- Dokumentationen uppdaterad för AAPS 3.0 (delvis) @xJoe
- [Wear OS för AAPS 3.0](../WearOS/WearOsSmartwatch.md) @peterleimbach

**Januari 2022**

- [Felsökning av Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md) – uppdatering @tanja

**December 2021**

- [Bygga APK](../SettingUpAaps/BuildingAaps.md) – uppdatering för Android Studio Arctic Fox | 2020.3.1 @tanja
- Information om [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) tillagd @MilosKozak

**November 2021**

- Bästa sättet att kalibrera en Libre 2-sensor
- [ISF](../UsefulLinks/FAQ.md) – ny beskrivning av effekten
- Uppdatering av [felsökning av Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- Patchad [Dexcom](../CompatibleCgms/DexcomG6.md)-app borttagen eftersom den är föråldrad

**Oktober 2021**

- [Versionsinformation](ReleaseNotes.md) AAPS 3.0 beta

**September 2021**

- Rekommenderad datorspecifikation för att [bygga AAPS-appen](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**Juni 2021**

- [Installera urtavlor från annan källa (sideload)](../WearOS/WearOsSmartwatch.md)

**April 2021**

- Lista över [kommunikationsenheter](#CompatiblePumps-additional-communication-device) för Omnipod- och Medtronic-pumpar
- Prognoser från AAPS i [Nightscout](#Nightscout-manual-nightscout-setup)

**Mars 2021**

- Utvecklarnas kommunikation har flyttat från gitter till [Discord](https://discord.gg/4fQUWHZ4Mw)

**Februari 2021**

- Nytt navigeringsfält och [byte av språk](../NavigateDoc/ChangeLanguageVersion.md)

**Januari 2021**

- [Fliken Åtgärder](#screens-action-tab) – mer information på sidan 'AAPS-skärmar'
- Dexcom G6 med [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- [Batterinivå](#screens-sensor-level-battery) för Libre smart reader
- [Mål](#objectives-objective3) – nya frågor
- Andra [nya funktioner i AAPS 2.8.0](#Releasenotes-version-2-8-0)

**December 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) – patchad app fungerar inte med amerikanska sensorer
- [Fasta gränser i OpenAPS](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3 – manuell installation av Google Play-tjänster

**Oktober 2020**

- Accu-Chek Combo – uppdatering om [tidsjustering vid sommartid](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight – alternativ för att [ladda upp absoluta värden](#Accu-Chek-Insight-Pump-settings-in-aaps)
- Loggar – mer information om [mappens plats](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros – statusuppdatering
- [SMS-kommandon – tidssynkronisering](../RemoteFeatures/SMSCommands.md)

**September 2020**

- Stor uppdatering för den nya versionen AAPS 2.7
- Mer information finns i [versionsinformationen](#Releasenotes-version-2-7-0)

**Juni 2020**

- Libre 2 – mer information om patchad Libre Link-app och användning av Bluetooth-sändare
- [Resa mellan tidszoner](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) med Libre 2

**Maj 2020**

- [Förlängd bolus bara för Dana- och Insight-pumpar](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight – inaktivera vibration](#Accu-Chek-Insight-Pump-vibration) (bara firmware 3.x)
- [Minsta förändring för förfrågan](#Preferences-minimal-request-change) för att minska antalet aviseringar i läget öppen loop
- Patchad Libre Link-app – kontrollera att den är rätt patchad
- [Prognoslinjer](#aaps-screens-prediction-lines) – mer information

**April 2020**

- Logga insulin bakåt i tiden (t.ex. givet med spruta)
- Stöd för Android 6 tas bort i nästa master-version

**Mars 2020**

- [Bygga APK med Android Studio 3.6.1](../SettingUpAaps/BuildingAaps.md)
- [DanaRS med firmware v3](../CompatiblePumps/DanaRS-Insulin-Pump.md) **kan för närvarande inte användas med AAPS!**
- [Förlängd bolus och byte till öppen loop](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Uppdatera APK med Android Studio 3.6.1](../Maintenance/UpdateToNewVersion.md)

**Februari 2020**

- Varningar om automation
- [Autosens](#Open-APS-features-autosens) – kort förklaring
- Alternativ till Careportal
- Funktionen [Förlängd bolus](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) – sluten loop inaktiveras
- Nytt [plugin Lokal profil](../SettingUpAaps/ConfigBuilder.md)
- Exempel på konfiguration – uppdatering för Dexcom G6
- [Version 2.6.0](#Releasenotes-version-2-6-0) – stora nya funktioner
- [Komplikationer för Wear](../WearOS/WearOsSmartwatch.md)

**Januari 2020**

- [Manuell korrigering av kolhydrater](#screens-bolus-carbs) för felaktiga kolhydratposter
- [Bildstorlek](../SupportingAaps/HowToEditTheDocs.md) när du redigerar dokumentationen

**December 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) – inställning med skärmbilder
- [Accu-Chek Insight & Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) – en lösning för att använda dem
- [Glimp](#Config-Builder-bg-source) – version 4.15.57 och nyare stöds
- [Urtavlor](../WearOS/WearOsSmartwatch.md) – stor uppdatering, mycket mer information
- [Komplikationer för urtavlor](#Watchfaces-complications) – använd din favoriturtavla med data från AAPS

**November 2019**

- [Automation – inaktiveras när loopen inaktiveras](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 – uppdatering om byte av sändare](#xdrip-replace-transmitter)
- [Förlängd bolus – varför den inte fungerar med loopen](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Vanliga frågor – sport](#FAQ-sports)
- [Huvudskärmen – linjer i grafen](#aaps-screens-main-graph)
- [Insight – inaktivera absoluta värden i NS Client](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Medtronic-pump – möjliga dubbla poster](../CompatiblePumps/MedtronicPump.md)
- [Ny guide för Freestyle Libre 2](../CompatibleCgms/Libre2.md)
- [Profilbyte med procent – exempel](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [Uppdatering av SMS-kommandon](../RemoteFeatures/SMSCommands.md)
- [Felsökning av Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Felsökning – samling av länkar](../GettingHelp/GeneralTroubleshooting.md)
- Uppdatering – snabb genomgång för erfarna användare
- Dokumentation – uppdatering om [redigering](#edit-the-docs-code-syntax) och [översättning](#translations-translation-of-the-documentation).

**Oktober 2019**

- Uppdateringar för [AAPS version 2.5](#Releasenotes-version-2-5-0) (särskilt på [sidan om uppdatering](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight – loggalternativ](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Beräkning av COB på en egen sida](../DailyLifeWithAaps/CobCalculation.md)
- [COB – upptäcka fel COB-värde](#CobCalculation-detection-of-wrong-cob-values)
- [Felsökning för Dexcom G6](#DexcomG6-troubleshooting-g6)
- [Uppdatering av målen för version 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [Uppdatering av inställningar](../SettingUpAaps/Preferences.md)
- [SGLT-2-hämmare – använd dem inte när du loopar](#PreparingForAaps-no-sglt-2-inhibitors)
- [Felsökning av SMS-kommandon](#SMSCommands-troubleshooting)
- [xDrip – uppdatering om byte av G6-sändare](#xdrip-replace-transmitter)

**September 2019**

- [Automatisera](../DailyLifeWithAaps/Automations.md)
- [Kalkylator](#AapsScreens-wrong-cob-detection) – långsamt kolhydratupptag
- [Säkerhet för Nightscout](#Nightscout-security-considerations)
- [Tidsförskjutning av profil](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (mer information)
- [Fjärrövervakning](../RemoteFeatures/RemoteMonitoring.md)
- [Vad är ett system med sluten loop?](#Introduction-what-does-hybrid-closed-loop-mean)

**Augusti 2019**

- Dexcom G6 – region för patchad app
- [Dexcom G6 – ny sändare](#xdrip-connect-g6-transmitter-for-the-first-time) ("firefly" / 8G...)
- Vad behöver jag? - ny struktur och mer information
- Ny struktur
```
