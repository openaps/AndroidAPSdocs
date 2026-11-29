- - -
tocdepth: 1
- - -

# Docs updates & changes

## October 2026

- [Browser build with AAPS Builder](#aaps-builder): build workflow version 8, now maintained by the AAPS developers in the [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) repository. Setting up is one step shorter: [step 1](#aaps-builder-step1) of the [setup page](#aaps-builder-setup) creates your private repository as a copy of that repository, with the build workflow already in it, so there is no workflow to add any more. From now on the build steps are updated for you: your repository runs the version released by the AAPS developers at every build, without any change on your side (and still no automatic build). The build itself does not change, and your existing repository keeps working. To get these automatic updates, replace your `.github/workflows/build.yml` once as explained in [Updating AAPS](#aaps-builder-updates). Your `KEYSTORE_SET` secret stays as it is. The optional [Google Drive step](#aaps-builder-google-drive) now works on the setup page itself, on a phone or a computer: no preparation file needed @psonnera
- [Älykellot ja AAPS](#watches-external-companion-apps): **Samsung Tizen** -osion nimi on nyt **Ulkoiset kumppanisovellukset**, ja siinä luetellaan sovellukset, jotka lukevat **AAPS**:n broadcast-lähetystä (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 and later connect directly to **AAPS** without xDrip+: setup steps added, also summarized in [Configuration](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) and [Remote monitoring](../RemoteFeatures/RemoteMonitoring.md). Bluejay watches: GTS discontinued, current model updated @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 6. The build steps now use exact, reviewed versions of GitHub's tools and build machine, and the build explains clearly when the wrong text was pasted into the `KEYSTORE_SET` secret. The [setup page](#aaps-builder-setup) is now part of the documentation and translated, checks your GitHub username, and has clearer help for the secret, "Page not found" (404) and the GitHub app. If your `.github/workflows/build.yml` says version 5 or earlier, replace it as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- [AAPS web installer](#web-installer): now a documentation page, translated like the others. The old address still works @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 3 adds the `aapsclient3Release` variant (**AAPSClient3**, AAPS 4.0 and later). To build it, replace your `.github/workflows/build.yml` as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): removed the patched Dexcom G7 app (DiaKEM), which no longer works for new installs @psonnera
- [Browser build with AAPS Builder](#aaps-builder): build workflow version 2. Automatic weekly builds are removed (no schedule, no `AUTO_BUILD` / `AUTO_VARIANT` variables, no `built/…` tags): every build is started by you, with the version and variant you choose, and the workflow only has read access to your repository. If your `.github/workflows/build.yml` says version 1, replace it as explained in [Updating AAPS](#aaps-builder-updates). Added screenshots for every step @psonnera
- [Browser build with AAPS Builder](#aaps-builder): the build workflow is now part of this documentation. No template repository: you create an empty private repository and add the workflow from the setup page (new step 2). The workflow no longer checks an outside repository for updates. If you created your repository from the earlier template, replace `.github/workflows/build.yml` with the workflow from the setup page as explained in [Updating AAPS](#aaps-builder-updates) @psonnera
- New page [Browser build with AAPS Builder](#aaps-builder): build AAPS from an Android phone with a setup page hosted on this site, with automatic weekly builds and no preparation file. It replaces the Android instructions of the browser build (File Manager Plus pages removed). AAPS Builder created by @dio99, docs @psonnera

## August 2026

- [Transferring and Installing AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md): merged the *Android developer verification* page into the installation guide, added the [web installer](#android-developer-verification-web) (install the APK straight from the browser, exempt from verification) and wireless ADB @psonnera

## July 2026

- [Introduction](../Getting-Started/Introduction.md): accuracy review of the APS section. Corrected the Frontiers citation title and link, reframed it as background rather than a current market guide, updated the dual-hormone and full closed loop statements, clarified that the controller is not always a phone app, removed commercial brand names and unsourced user counts, and fixed OS-AID to *Open-Source Automated Insulin Delivery* @psonnera
- [Glossary](../UsefulLinks/Glossary.md): added **AID**, **FCL**, **HCL** and **OS-AID** entries, cross-linked from **APS** and **Closed Loop** @psonnera
- New page [Android developer verification](#android-developer-verification): impact of Google's upcoming verification requirement on installing self-built apps, with free installation methods (ADB, advanced flow, limited distribution account) @psonnera

## June 2026

- [Browser Build](#browser-build): restructured into a decision-first, multi-page flow (Fork → keystore Option 1/Option 2 with a dedicated page per device → Google Drive → Build → Troubleshooting); removed nested tabs and made installing File Manager Plus a prominent step @psonnera
- [Introduction](../Getting-Started/Introduction.md): terminology switched from *DIY* to *OS-AID* (Open-Source Automated Insulin Delivery), added Trio and Stelo, updated pump/CGM compatibility table @tmhastings

## March 2026

- [Add CLI Build option](../SettingUpAaps/CLIBuild.md) @je-l
- Rename *Computer Build* to *Android Studio Build*. Preserve file names for URLs.

## January 2025

- Julkaisu [3.4](#version3400) ja koottu dokumentaatiopäivitys (ohjattu käyttöönotto, Computer build -versiot, Kokoonpano)
- CGM list update. Dexcom G5, Tomato, Glimp removed.
- [Pistokohtien kierron käyttöliittymä](#Aapsscreens-site-rotation)
- [Käyttötila](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## December 2025

- [Profile tuning](../GettingHelp/ProfileTuning.md) from @robrub

## October 2025

- DiaKEM: new installs don't work after servers upgrade @psonnera
- Removed Libre 2 patched app (obsolete): doesn't work with new sensors @psonnera
- Reworked Omnipod DASH page @XiTatiON

## August 2025

- Updated versions and Android Studio prerequisites
- Added [3.3.2.1](#version3321) release, removed Android 16 references (fixed)
- Added [Browser Build](#browser-build) @Angus

## May 2025

- Added [3.2.0.4 upgrade page](#update-aaps-3204) @psonnera

## January 2025

- Quick wizard [long press feature](#Preferences-quick-wizard) @emilise
- [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) page rewritten @emilise

## December 2024

- Documentation of [3.3 version](#version3300) @emilise

## November 2024

- Update of [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md) @emilise
- Reorganization of [Wear OS Smartwatches](../WearOS/BuildingAapsWearOS.md) content @psonnera

## October 2024

- Update of several pages:
  - [Kuinka kauan se kestää](#preparing-how-long-will-it-take), [Järjestelmän osat](../Getting-Started/ComponentOverview.md), [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md), [AAPS-profiilisi](../SettingUpAaps/YourAapsProfile.md), [Kokoonpano (Config Builder)](../SettingUpAaps/ConfigBuilder.md) & [Asetukset](../SettingUpAaps/Preferences.md), [AAPS:n näkymät](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [COB Calculation](../DailyLifeWithAaps/CobCalculation.md), [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Building instructions for Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Technical work (deployment process for the documentation, files organization...) @psonnera & @emilise

***

Missing history from March 2022 to September 2024

With 3.2 rework, some obsolete information was removed. You can find it in the previous documentation version:

AAPS 3.1 documentation is available [here](https://androidaps.readthedocs.io/en/3.1/index.html).

***

```{dropdown} Older updates (2019 to 2022)
**Helmikuu 2022**

- [Verensokerin laadun varoitusmerkki](#aaps-screens-bg-warning-sign) @tanja
- [Medtronic-pumpun päivitys](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [Tarvittavat tarkistukset AAPS 3.0 -päivityksen jälkeen](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- Dokumentaation päivitys AAPS 3.0:aa varten (osittain) @xJoe
- [Wear OS ja AAPS 3.0](../WearOS/WearOsSmartwatch.md) @peterleimbach

**Tammikuu 2022**

- [Android Studion vianmääritys](../GettingHelp/TroubleshootingAndroidStudio.md) – päivitys @tanja

**Joulukuu 2021**

- [APK:n rakentaminen](../SettingUpAaps/BuildingAaps.md) – päivitys Android Studio Arctic Fox | 2020.3.1 @tanja
- [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) -tiedot lisätty @MilosKozak

**Marraskuu 2021**

- Parhaat käytännöt Libre 2 -sensorin kalibrointiin
- [ISF](../UsefulLinks/FAQ.md): vaikutuksen kuvaus muotoiltu uudelleen
- [Android Studion vianmäärityksen](../GettingHelp/TroubleshootingAndroidStudio.md) päivitys
- Muokattu (patched) [Dexcom](../CompatibleCgms/DexcomG6.md)-sovellus poistettu, koska se on vanhentunut

**Lokakuu 2021**

- [Julkaisutiedot](ReleaseNotes.md) AAPS 3.0 beta

**Syyskuu 2021**

- Suositeltu tietokoneen kokoonpano [AAPS-sovelluksen rakentamiseen](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**Kesäkuu 2021**

- [Kellotaulun sivulataus (sideload)](../WearOS/WearOsSmartwatch.md)

**Huhtikuu 2021**

- Luettelo Omnipod- ja Medtronic-pumppujen [viestintälaitteista](#CompatiblePumps-additional-communication-device)
- AAPS:n ennusteet [Nightscoutissa](#Nightscout-manual-nightscout-setup)

**Maaliskuu 2021**

- Kehittäjien viestintä siirretty Gitteristä [Discordiin](https://discord.gg/4fQUWHZ4Mw)

**Helmikuu 2021**

- Uusi navigointipalkki ja [kielen vaihto](../NavigateDoc/ChangeLanguageVersion.md)

**Tammikuu 2021**

- [Toiminnot-välilehti](#screens-action-tab) – lisätietoja sivulla ”AAPS:n näkymät”
- Dexcom G6 ja [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- Libre-älylukijan [akun varaustaso](#screens-sensor-level-battery)
- [Tehtävät](#objectives-objective3) – uusia kysymyksiä
- Muut [AAPS 2.8.0:n uudet toiminnot](#Releasenotes-version-2-8-0)

**Joulukuu 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) – muokattu (patched) sovellus ei toimi yhdysvaltalaisten sensorien kanssa
- [OpenAPS:n ehdottomat rajat](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3: Google Play -palveluiden asentaminen käsin

**Lokakuu 2020**

- Accu-Chek Combo – päivitys: [ajan säätö kesäaikaan siirryttäessä](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight – mahdollisuus [lähettää absoluuttiset arvot](#Accu-Chek-Insight-Pump-settings-in-aaps)
- Lokit – lisätietoja [kansion sijainnista](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros – tilannepäivitys
- [SMS-komennot – ajan synkronointi](../RemoteFeatures/SMSCommands.md)

**Syyskuu 2020**

- Suuri päivitys uutta AAPS-versiota 2.7 varten
- Lisätietoja on [julkaisutiedoissa](#Releasenotes-version-2-7-0)

**Kesäkuu 2020**

- Libre 2 – lisätietoja muokatusta (patched) Libre Link -sovelluksesta ja Bluetooth-lähettimien käytöstä
- [Aikavyöhykkeiden ylittäminen](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) Libre 2:n kanssa

**Toukokuu 2020**

- [Jatkettu bolus vain Dana- ja Insight-pumpuille](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insightin värinän poistaminen käytöstä](#Accu-Chek-Insight-Pump-vibration) (vain laiteohjelmisto 3.x)
- [Pienin pyynnön muutos](#Preferences-minimal-request-change) ilmoitusten määrän vähentämiseksi open loop -tilassa
- Muokattu (patched) Libre Link -sovellus – tarkista, onko muokkaus tehty oikein
- [Ennusteviivat](#aaps-screens-prediction-lines) – lisätietoja

**Huhtikuu 2020**

- Insuliinin kirjaaminen jälkikäteen (esim. ruiskulla annettu)
- Android 6:n tuki lopetetaan seuraavassa master-versiossa

**Maaliskuu 2020**

- [APK:n rakentaminen Android Studio 3.6.1:llä](../SettingUpAaps/BuildingAaps.md)
- [DanaRS ja laiteohjelmisto v3](../CompatiblePumps/DanaRS-Insulin-Pump.md) **ei tällä hetkellä toimi AAPS:n kanssa!**
- [Jatkettu bolus ja vaihto open loop -tilaan](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [APK:n päivittäminen Android Studio 3.6.1:llä](../Maintenance/UpdateToNewVersion.md)

**Helmikuu 2020**

- Automaation varoitukset
- [Autosens](#Open-APS-features-autosens) – lyhyt selitys
- Careportalin vaihtoehdot
- [Jatkettu bolus](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) -toiminto – closed loop poistetaan käytöstä
- Uusi [paikallinen profiili -lisäosa](../SettingUpAaps/ConfigBuilder.md)
- Esimerkkikokoonpano – Dexcom G6 -päivitys
- [Versio 2.6.0](#Releasenotes-version-2-6-0) – suuria uusia ominaisuuksia
- [Wear-komplikaatiot](../WearOS/WearOsSmartwatch.md)

**Tammikuu 2020**

- [Hiilihydraattien korjaus käsin](#screens-bolus-carbs) virheellisille hiilihydraattimerkinnöille
- [Kuvien koko](../SupportingAaps/HowToEditTheDocs.md) dokumentaatiota muokattaessa

**Joulukuu 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) – määritys kuvakaappauksin
- [Accu-Chek Insight ja Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) – kiertotie käyttöön
- [Glimp](#Config-Builder-bg-source) – versiota 4.15.57 ja uudempia tuetaan
- [Kellotaulut](../WearOS/WearOsSmartwatch.md) – suuri päivitys, paljon lisätietoja
- [Kellotaulun komplikaatiot](#Watchfaces-complications) – käytä suosikkikellotauluasi AAPS:n tietojen kanssa

**Marraskuu 2019**

- [Automaatio – poistetaan käytöstä, kun loop poistetaan käytöstä](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6:n lähettimen vaihdon päivitys](#xdrip-replace-transmitter)
- [Jatkettu bolus – miksi se ei toimi loopin kanssa](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [UKK – liikunta](#FAQ-sports)
- [Aloitusnäyttö – kuvaajan viivat](#aaps-screens-main-graph)
- [Insight – absoluuttisten arvojen poistaminen käytöstä NS Clientissa](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Medtronic-pumppu – mahdolliset kaksoismerkinnät](../CompatiblePumps/MedtronicPump.md)
- [Uusi Freestyle Libre 2 -opas](../CompatibleCgms/Libre2.md)
- [Profiilin vaihto prosenttiosuudella – esimerkki](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [SMS-komentojen päivitys](../RemoteFeatures/SMSCommands.md)
- [Android Studion vianmääritys](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Vianmääritys – linkkikokoelma](../GettingHelp/GeneralTroubleshooting.md)
- Päivitys – nopea läpikäynti kokeneille käyttäjille
- Dokumentaatio – päivitetty [muokkaus](#edit-the-docs-code-syntax) ja [kääntäminen](#translations-translation-of-the-documentation).

**Lokakuu 2019**

- [AAPS-version 2.5](#Releasenotes-version-2-5-0) päivitykset (erityisesti [päivityssivulla](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight – lokiasetukset](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [COB-laskenta omalla sivullaan](../DailyLifeWithAaps/CobCalculation.md)
- [COB – väärän COB-arvon tunnistus](#CobCalculation-detection-of-wrong-cob-values)
- [Dexcom G6:n vianmääritys](#DexcomG6-troubleshooting-g6)
- [Tehtävien päivitys, versio 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [Asetusten päivitys](../SettingUpAaps/Preferences.md)
- [SGLT-2:n estäjät – älä käytä loopin kanssa](#PreparingForAaps-no-sglt-2-inhibitors)
- [SMS-komentojen vianmääritys](#SMSCommands-troubleshooting)
- [xDrip – G6-lähettimen vaihdon päivitys](#xdrip-replace-transmitter)

**Syyskuu 2019**

- [Automaatiot](../DailyLifeWithAaps/Automations.md)
- [Boluslaskuri](#AapsScreens-wrong-cob-detection) – hiilihydraattien hidas imeytyminen
- [Nightscoutin tietoturva](#Nightscout-security-considerations)
- [Profiilin ajansiirto](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (lisätietoja)
- [Etäseuranta](../RemoteFeatures/RemoteMonitoring.md)
- [Mikä on closed loop -järjestelmä?](#Introduction-what-does-hybrid-closed-loop-mean)

**Elokuu 2019**

- Dexcom G6:n muokatun (patched) sovelluksen alue
- [Dexcom G6:n uusi lähetin](#xdrip-connect-g6-transmitter-for-the-first-time) (”firefly” / 8G...)
- What do I need? - new structure & additional information
- New structure
```
