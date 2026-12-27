- - -
tocdepth: 1
- - -

# Dokumentacijos atnaujinimai ir pakeitimai

## 2026 m. spalis

- [Kūrimas naršyklėje su AAPS Builder](#aaps-builder): kūrimo darbo eigos 8 versija, kurią dabar prižiūri AAPS kūrėjai saugykloje [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder). Sąranka trumpesnė vienu žingsniu: [sąrankos puslapio](#aaps-builder-setup) [1 žingsnis](#aaps-builder-step1) sukuria jūsų privačią saugyklą kaip tos saugyklos kopiją, kurioje jau yra kūrimo darbo eiga, todėl darbo eigos pridėti nebereikia. Nuo šiol kūrimo žingsniai atnaujinami už jus: kiekvieno kūrimo metu jūsų saugykla naudoja AAPS kūrėjų išleistą versiją, jums nieko keisti nereikia (ir automatinio kūrimo vis dar nėra). Pats kūrimas nesikeičia, o esama saugykla toliau veikia. Kad gautumėte šiuos automatinius atnaujinimus, vieną kartą pakeiskite savo `.github/workflows/build.yml`, kaip paaiškinta skyriuje [AAPS atnaujinimas](#aaps-builder-updates). Jūsų slaptoji reikšmė `KEYSTORE_SET` lieka tokia pati. Pasirenkamas [Google Drive žingsnis](#aaps-builder-google-drive) dabar veikia pačiame sąrankos puslapyje, telefone arba kompiuteryje: paruošimo failo nebereikia @psonnera
- [Išmanieji laikrodžiai ir AAPS](#watches-external-companion-apps): skyrius **Samsung Tizen** tapo skyriumi **Išorinės susietos programėlės**, jame išvardytos programėlės, kurios skaito **AAPS** transliaciją (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 ir naujesnės versijos jungiasi tiesiai prie **AAPS** be xDrip+: pridėti sąrankos žingsniai, jie taip pat trumpai aprašyti puslapiuose [Konfigūracija](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) ir [Nuotolinis stebėjimas](../RemoteFeatures/RemoteMonitoring.md). Bluejay laikrodžiai: GTS nebegaminamas, atnaujinta informacija apie dabartinį modelį @psonnera
- [Kūrimas naršyklėje su AAPS Builder](#aaps-builder): kūrimo darbo eigos (workflow) 6 versija. Kūrimo žingsniai dabar naudoja tikslias, patikrintas GitHub įrankių ir kūrimo mašinos versijas, o kūrimas aiškiai praneša, jei į slaptąją reikšmę `KEYSTORE_SET` įklijuotas neteisingas tekstas. [Sąrankos puslapis](#aaps-builder-setup) dabar yra dokumentacijos dalis ir yra išverstas, jis tikrina jūsų GitHub naudotojo vardą ir turi aiškesnę pagalbą apie slaptąją reikšmę (secret), „Page not found“ (404) ir GitHub programėlę. Jei jūsų `.github/workflows/build.yml` nurodyta 5 ar senesnė versija, pakeiskite jį, kaip paaiškinta skyriuje [AAPS atnaujinimas](#aaps-builder-updates) @psonnera
- [AAPS žiniatinklio diegimo programa](#web-installer): dabar tai dokumentacijos puslapis, verčiamas kaip ir kiti. Senas adresas vis dar veikia @psonnera
- [Kūrimas naršyklėje su AAPS Builder](#aaps-builder): kūrimo darbo eigos 3 versija prideda variantą `aapsclient3Release` (**AAPSClient3**, AAPS 4.0 ir naujesnė). Norėdami jį sukurti, pakeiskite savo `.github/workflows/build.yml`, kaip paaiškinta skyriuje [AAPS atnaujinimas](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): pašalinta pataisyta Dexcom G7 programėlė (DiaKEM), kuri nebeveikia naujai įdiegus @psonnera
- [Kūrimas naršyklėje su AAPS Builder](#aaps-builder): kūrimo darbo eigos 2 versija. Automatiniai savaitiniai kūrimai pašalinti (nėra tvarkaraščio, nėra kintamųjų `AUTO_BUILD` / `AUTO_VARIANT`, nėra žymų `built/…`): kiekvieną kūrimą paleidžiate jūs, su jūsų pasirinkta versija ir variantu, o darbo eiga turi tik skaitymo prieigą prie jūsų saugyklos. Jei jūsų `.github/workflows/build.yml` nurodyta 1 versija, pakeiskite jį, kaip paaiškinta skyriuje [AAPS atnaujinimas](#aaps-builder-updates). Pridėtos kiekvieno žingsnio ekrano kopijos @psonnera
- [Kūrimas naršyklėje su AAPS Builder](#aaps-builder): kūrimo darbo eiga dabar yra šios dokumentacijos dalis. Nebėra šablono saugyklos: sukuriate tuščią privačią saugyklą ir pridedate darbo eigą iš sąrankos puslapio (naujas 2 žingsnis). Darbo eiga nebetikrina atnaujinimų išorinėje saugykloje. Jei saugyklą sukūrėte iš ankstesnio šablono, pakeiskite `.github/workflows/build.yml` darbo eiga iš sąrankos puslapio, kaip paaiškinta skyriuje [AAPS atnaujinimas](#aaps-builder-updates) @psonnera
- Naujas puslapis [Kūrimas naršyklėje su AAPS Builder](#aaps-builder): AAPS kūrimas iš Android telefono naudojant šioje svetainėje esantį sąrankos puslapį, su automatiniais savaitiniais kūrimais ir be paruošimo failo. Jis pakeičia kūrimo naršyklėje Android instrukcijas (File Manager Plus puslapiai pašalinti). AAPS Builder sukūrė @dio99, dokumentaciją – @psonnera

## 2026 m. rugpjūtis

- [AAPS perkėlimas ir įdiegimas](../SettingUpAaps/TransferringAndInstallingAaps.md): puslapis *Android kūrėjų tapatybės patikrinimas* sujungtas su diegimo instrukcija, pridėta [žiniatinklio diegimo programa](#android-developer-verification-web) (APK įdiegiamas tiesiai iš naršyklės, be patikrinimo) ir belaidis ADB @psonnera

## 2026 m. liepa

- [Įvadas](../Getting-Started/Introduction.md): APS skyriaus tikslumo peržiūra. Ištaisytas Frontiers citatos pavadinimas ir nuoroda, ji pateikta kaip foninė informacija, o ne dabartinis rinkos vadovas, atnaujinti teiginiai apie dviejų hormonų sistemas ir visiškai uždarą ciklą, paaiškinta, kad valdymo įrenginys ne visada yra telefono programėlė, pašalinti komerciniai prekių ženklai ir nepagrįsti naudotojų skaičiai, OS-AID pataisytas į *Open-Source Automated Insulin Delivery* @psonnera
- [Terminų žodynas](../UsefulLinks/Glossary.md): pridėti įrašai **AID**, **FCL**, **HCL** ir **OS-AID**, su nuorodomis iš **APS** ir **Uždaras ciklas** @psonnera
- Naujas puslapis [Android kūrėjų tapatybės patikrinimas](#android-developer-verification): kaip būsimas Google patikrinimo reikalavimas paveiks pačių sukurtų programėlių diegimą, ir nemokami diegimo būdai (ADB, išplėstinė eiga, ribotos platinimo paskyra) @psonnera

## 2026 m. birželis

- [Kūrimas naršyklėje](#browser-build): pertvarkyta į kelių puslapių eigą, kur pirmiausia priimamas sprendimas (Fork → raktų saugyklos 1 / 2 variantas su atskiru puslapiu kiekvienam įrenginiui → Google Drive → Kūrimas → Trikčių šalinimas); pašalinti įdėtiniai skirtukai, o File Manager Plus įdiegimas tapo aiškiai matomu žingsniu @psonnera
- [Įvadas](../Getting-Started/Introduction.md): terminas *DIY* pakeistas į *OS-AID* (atvirojo kodo automatinis insulino tiekimas), pridėti Trio ir Stelo, atnaujinta pompų / NGJ suderinamumo lentelė @tmhastings

## 2026 m. kovas

- [Pridėtas kūrimo komandinėje eilutėje (CLI) būdas](../SettingUpAaps/CLIBuild.md) @je-l
- *Computer Build* pervadintas į *Android Studio Build*. URL adresuose išsaugomi failų pavadinimai.

## 2025 m. sausis

- [3.4](#version3400) versijos ir dokumentacijos atnaujinimų suvestinė (vedlys, kūrimo kompiuteryje versijos, Config Builder)
- NGJ sąrašo atnaujinimas. Pašalinti Dexcom G5, Tomato, Glimp.
- [Infuzijos vietų rotacijos sąsaja](#Aapsscreens-site-rotation)
- [Veikimo režimas](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## 2025 m. gruodis

- [Profilio derinimas](../GettingHelp/ProfileTuning.md), autorius @robrub

## 2025 m. spalis

- DiaKEM: po serverių atnaujinimo nauji įdiegimai neveikia @psonnera
- Pašalinta pataisyta Libre 2 programėlė (pasenusi): ji neveikia su naujais jutikliais @psonnera
- Perdarytas Omnipod DASH puslapis @XiTatiON

## 2025 m. rugpjūtis

- Atnaujintos versijos ir Android Studio reikalavimai
- Pridėta [3.3.2.1](#version3321) versija, pašalintos nuorodos į Android 16 (ištaisyta)
- Pridėtas [kūrimas naršyklėje](#browser-build) @Angus

## 2025 m. gegužė

- Pridėtas [atnaujinimo į 3.2.0.4 puslapis](#update-aaps-3204) @psonnera

## 2025 m. sausis

- Greitojo vedlio [ilgo paspaudimo funkcija](#Preferences-quick-wizard) @emilise
- Puslapis [Dinaminis JIF](../DailyLifeWithAaps/DynamicISF.md) perrašytas @emilise

## 2024 m. gruodis

- [3.3 versijos](#version3300) dokumentacija @emilise

## 2024 m. lapkritis

- Atnaujintas puslapis [Jūsų AAPS profilis](../SettingUpAaps/YourAapsProfile.md) @emilise
- [Wear OS išmaniųjų laikrodžių](../WearOS/BuildingAapsWearOS.md) turinio pertvarkymas @psonnera

## 2024 m. spalis

- Atnaujinti keli puslapiai:
  - [Kiek laiko tai užtruks](#preparing-how-long-will-it-take), [Komponentų apžvalga](../Getting-Started/ComponentOverview.md), [Mokymo etapų atlikimas](../SettingUpAaps/CompletingTheObjectives.md), [Jūsų AAPS profilis](../SettingUpAaps/YourAapsProfile.md), [Konfigūracija](../SettingUpAaps/ConfigBuilder.md) ir [Nustatymai](../SettingUpAaps/Preferences.md), [AAPS ekranai](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [AAO apskaičiavimas](../DailyLifeWithAaps/CobCalculation.md), [Dinaminis JIF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Kūrimo instrukcijos Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Techniniai darbai (dokumentacijos diegimo procesas, failų tvarka...) @psonnera & @emilise

***

Trūksta istorijos nuo 2022 m. kovo iki 2024 m. rugsėjo

Atnaujinus į 3.2, pašalinta dalis pasenusios informacijos. Ją galite rasti ankstesnėje dokumentacijos versijoje:

AAPS 3.1 dokumentacija pasiekiama [čia](https://androidaps.readthedocs.io/en/3.1/index.html).

***

```{dropdown} Older updates (2019 to 2022)
**2022 m. vasaris**

- [KG kokybės įspėjimo ženklas](#aaps-screens-bg-warning-sign) @tanja
- [Medtronic pompos atnaujinimas](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [Būtini patikrinimai atnaujinus į AAPS 3.0](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- AAPS 3.0 dokumentacijos atnaujinimas (iš dalies) @xJoe
- [Wear OS AAPS 3.0 versijai](../WearOS/WearOsSmartwatch.md) @peterleimbach

**2022 m. sausis**

- [Android Studio trikčių šalinimas](../GettingHelp/TroubleshootingAndroidStudio.md) – atnaujinta @tanja

**2021 m. gruodis**

- [APK kūrimas](../SettingUpAaps/BuildingAaps.md) – atnaujinta pagal Android Studio Arctic Fox | 2020.3.1 @tanja
- Pridėta informacija apie [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) @MilosKozak

**2021 m. lapkritis**

- Geriausia praktika kalibruojant Libre 2 jutiklį
- [JIF](../UsefulLinks/FAQ.md) – perrašytas poveikio aprašymas
- Atnaujintas [Android Studio trikčių šalinimas](../GettingHelp/TroubleshootingAndroidStudio.md)
- Pašalinta modifikuota [Dexcom](../CompatibleCgms/DexcomG6.md) programėlė, nes ji pasenusi

**2021 m. spalis**

- [Versijų informacija](ReleaseNotes.md) AAPS 3.0 beta

**2021 m. rugsėjis**

- Rekomenduojamos kompiuterio savybės, norint [sukurti AAPS programėlę](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**2021 m. birželis**

- [Laikrodžio ciferblato įdiegimas rankiniu būdu](../WearOS/WearOsSmartwatch.md)

**2021 m. balandis**

- [Ryšio įrenginių](#CompatiblePumps-additional-communication-device) sąrašas Omnipod ir Medtronic pompoms
- AAPS prognozės [Nightscout](#Nightscout-manual-nightscout-setup)

**2021 m. kovas**

- Kūrėjų bendravimas perkeltas iš gitter į [discord](https://discord.gg/4fQUWHZ4Mw)

**2021 m. vasaris**

- Nauja navigacijos juosta ir [kalbos keitimas](../NavigateDoc/ChangeLanguageVersion.md)

**2021 m. sausis**

- [Skirtukas Veiksmai](#screens-action-tab) – daugiau informacijos puslapyje „AAPS ekranai“
- Dexcom G6 su [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- Libre išmaniojo skaitytuvo [baterijos lygis](#screens-sensor-level-battery)
- [Mokymo etapai](#objectives-objective3) – nauji klausimai
- Kitos [naujos AAPS 2.8.0 funkcijos](#Releasenotes-version-2-8-0)

**2020 m. gruodis**

- [Libre 2](../CompatibleCgms/Libre2.md) – modifikuota programėlė neveikia su JAV jutikliais
- [OpenAPS griežtai nustatytos ribos](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3: Google Play paslaugų diegimas rankiniu būdu

**2020 m. spalis**

- Accu-Chek Combo – atnaujinta [laiko keitimas pereinant prie vasaros laiko](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight – galimybė [siųsti absoliučias reikšmes](#Accu-Chek-Insight-Pump-settings-in-aaps)
- Žurnalai – daugiau informacijos apie [aplanko vietą](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros – būsenos atnaujinimas
- [SMS komandos – laiko sinchronizavimas](../RemoteFeatures/SMSCommands.md)

**2020 m. rugsėjis**

- Didelis atnaujinimas naujai AAPS 2.7 versijai
- Daugiau informacijos rasite [versijos informacijoje](#Releasenotes-version-2-7-0)

**2020 m. birželis**

- Libre 2 – daugiau informacijos apie modifikuotą Libre Link programėlę ir Bluetooth siųstuvų naudojimą
- [Kelionės per laiko juostas](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) su Libre 2

**2020 m. gegužė**

- [Ištęstas bolusas tik Dana ir Insight pompoms](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight vibracijos išjungimas](#Accu-Chek-Insight-Pump-vibration) (tik su 3.x programine įranga)
- [Mažiausias užklausos pokytis](#Preferences-minimal-request-change), kad atviro ciklo režime būtų mažiau pranešimų
- Modifikuota Libre Link programėlė – patikrinkite, ar ji modifikuota teisingai
- [Prognozių linijos](#aaps-screens-prediction-lines) – daugiau informacijos

**2020 m. balandis**

- Insulino įrašymas atgaline data (pvz., suleisto švirkštu)
- Kitoje master versijoje Android 6 nebebus palaikomas

**2020 m. kovas**

- [APK kūrimas su Android Studio 3.6.1](../SettingUpAaps/BuildingAaps.md)
- [DanaRS su v3 programine įranga](../CompatiblePumps/DanaRS-Insulin-Pump.md) **šiuo metu negali būti naudojama su AAPS!**
- [Ištęstas bolusas ir perjungimas į atvirą ciklą](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [APK atnaujinimas su Android Studio 3.6.1](../Maintenance/UpdateToNewVersion.md)

**2020 m. vasaris**

- Automatizacijos įspėjimai
- [Autosens](#Open-APS-features-autosens) – trumpas paaiškinimas
- Careportal alternatyvos
- Funkcija [Ištęstas bolusas](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) – uždaras ciklas bus išjungtas
- Naujas [vietinio profilio įskiepis](../SettingUpAaps/ConfigBuilder.md)
- Pavyzdinė sąranka – atnaujinta Dexcom G6
- [2.6.0 versija](#Releasenotes-version-2-6-0) – svarbios naujos funkcijos
- [Wear komplikacijos](../WearOS/WearOsSmartwatch.md)

**2020 m. sausis**

- [Angliavandenių korekcija rankiniu būdu](#screens-bolus-carbs) klaidingiems angliavandenių įrašams
- [Paveikslėlių dydis](../SupportingAaps/HowToEditTheDocs.md) redaguojant dokumentaciją

**2019 m. gruodis**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) – nustatymas su ekrano vaizdais
- [Accu-Chek Insight ir Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) – kaip apeiti problemą
- [Glimp](#Config-Builder-bg-source) – palaikoma 4.15.57 ir naujesnė versija
- [Laikrodžio ciferblatai](../WearOS/WearOsSmartwatch.md) – didelis atnaujinimas, daug daugiau informacijos
- [Laikrodžio ciferblato komplikacijos](#Watchfaces-complications) – naudokite mėgstamą ciferblatą su AAPS duomenimis

**2019 m. lapkritis**

- [Automatizacija – išjungimas, kai išjungiamas ciklas](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 siųstuvo keitimo atnaujinimas](#xdrip-replace-transmitter)
- [Ištęstas bolusas – kodėl jis neveikia cikle](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [DUK – sportas](#FAQ-sports)
- [Pagrindinis ekranas – linijos grafike](#aaps-screens-main-graph)
- [Insight – absoliučių reikšmių išjungimas NS Client](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Medtronic pompa – galimi pasikartojantys įrašai](../CompatiblePumps/MedtronicPump.md)
- [Nauja Freestyle Libre 2 instrukcija](../CompatibleCgms/Libre2.md)
- [Profilio keitimas su procentais – pavyzdys](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [SMS komandų atnaujinimas](../RemoteFeatures/SMSCommands.md)
- [Android Studio trikčių šalinimas](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Trikčių šalinimas – nuorodų rinkinys](../GettingHelp/GeneralTroubleshooting.md)
- Atnaujinimas – trumpas aprašymas patyrusiems naudotojams
- Dokumentacija – atnaujinta [redagavimas](#edit-the-docs-code-syntax) ir [vertimas](#translations-translation-of-the-documentation).

**2019 m. spalis**

- [AAPS 2.5 versijos](#Releasenotes-version-2-5-0) atnaujinimai (ypač [atnaujinimo puslapyje](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight – žurnalo parinktys](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [AAO apskaičiavimas atskirame puslapyje](../DailyLifeWithAaps/CobCalculation.md)
- [AAO – klaidingos AAO reikšmės aptikimas](#CobCalculation-detection-of-wrong-cob-values)
- [Dexcom G6 trikčių šalinimas](#DexcomG6-troubleshooting-g6)
- [Mokymo etapų atnaujinimas 2.5 versijai](../SettingUpAaps/CompletingTheObjectives.md)
- [Nustatymų atnaujinimas](../SettingUpAaps/Preferences.md)
- [SGLT-2 inhibitoriai – nenaudokite, kai naudojate ciklą](#PreparingForAaps-no-sglt-2-inhibitors)
- [SMS komandų trikčių šalinimas](#SMSCommands-troubleshooting)
- [xDrip – atnaujintas G6 siųstuvo keitimas](#xdrip-replace-transmitter)

**2019 m. rugsėjis**

- [Automatizacija](../DailyLifeWithAaps/Automations.md)
- [Boluso skaičiuoklė](#AapsScreens-wrong-cob-detection) – lėtas angliavandenių įsisavinimas
- [Nightscout sauga](#Nightscout-security-considerations)
- [Profilio laiko poslinkis](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (daugiau informacijos)
- [Nuotolinis stebėjimas](../RemoteFeatures/RemoteMonitoring.md)
- [Kas yra uždaro ciklo sistema?](#Introduction-what-does-hybrid-closed-loop-mean)

**2019 m. rugpjūtis**

- Dexcom G6 modifikuotos programėlės regionas
- [Naujas Dexcom G6 siųstuvas](#xdrip-connect-g6-transmitter-for-the-first-time) („firefly“ / 8G...)
- Ko man reikia? - nauja struktūra ir papildoma informacija
- Nauja struktūra
```
