- - -
tocdepth: 1
- - -

# Dokumentaation päivitykset ja muutokset

## Lokakuu 2026

- [Selainrakennus AAPS Builderilla](#aaps-builder): build-työnkulun versio 8, jota AAPS:n kehittäjät nyt ylläpitävät repositoriossa [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder). Käyttöönotto on yhtä vaihetta lyhyempi: [asetussivun](#aaps-builder-setup) [vaihe 1](#aaps-builder-step1) luo yksityisen repositoriosi kopiona kyseisestä repositoriosta, ja build-työnkulku on jo valmiina siinä, joten työnkulkua ei enää tarvitse lisätä. Tästä lähtien build-vaiheet päivittyvät puolestasi: repositoriosi käyttää jokaisessa build-ajossa AAPS:n kehittäjien julkaisemaa versiota ilman, että sinun tarvitsee muuttaa mitään (eikä automaattisia build-ajoja edelleenkään ole). Itse build-ajo ei muutu, ja nykyinen repositoriosi toimii edelleen. Saadaksesi nämä automaattiset päivitykset korvaa tiedosto `.github/workflows/build.yml` kerran kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan. `KEYSTORE_SET`-secretisi pysyy ennallaan. Valinnainen [Google Drive -vaihe](#aaps-builder-google-drive) toimii nyt suoraan asetussivulla, puhelimella tai tietokoneella: valmistelutiedostoa ei tarvita @psonnera
- [Älykellot ja AAPS](#watches-external-companion-apps): **Samsung Tizen** -osion nimi on nyt **Ulkoiset kumppanisovellukset**, ja siinä luetellaan sovellukset, jotka lukevat **AAPS**:n broadcast-lähetystä (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 ja uudemmat muodostavat yhteyden suoraan **AAPS**:ään ilman xDrip+:aa: asennusvaiheet lisätty, ja ne on tiivistetty myös sivuille [Kokoonpano](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) ja [Etäseuranta](../RemoteFeatures/RemoteMonitoring.md). Bluejay-kellot: GTS:n valmistus lopetettu, nykyinen malli päivitetty @psonnera
- [Selainrakennus AAPS Builderilla](#aaps-builder): build-työnkulun versio 6. Build-vaiheet käyttävät nyt GitHubin työkalujen ja build-koneen tarkkoja, tarkistettuja versioita, ja build-ajo kertoo selvästi, jos `KEYSTORE_SET`-secretiin on liitetty väärä teksti. [Asetussivu](#aaps-builder-setup) on nyt osa dokumentaatiota ja käännetty, se tarkistaa GitHub-käyttäjänimesi, ja siinä on selkeämpi ohje secretiin, ”Page not found” (404) -virheeseen ja GitHub-sovellukseen. Jos tiedostossasi `.github/workflows/build.yml` lukee versio 5 tai vanhempi, korvaa se kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan @psonnera
- [AAPS:n verkkoasennin](#web-installer): nyt dokumentaation sivu, joka käännetään kuten muutkin. Vanha osoite toimii edelleen @psonnera
- [Selainrakennus AAPS Builderilla](#aaps-builder): build-työnkulun versio 3 lisää variantin `aapsclient3Release` (**AAPSClient3**, AAPS 4.0 ja uudemmat). Jos haluat rakentaa sen, korvaa tiedosto `.github/workflows/build.yml` kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): muokattu (patched) Dexcom G7 -sovellus (DiaKEM) poistettu, koska se ei enää toimi uusissa asennuksissa @psonnera
- [Selainrakennus AAPS Builderilla](#aaps-builder): build-työnkulun versio 2. Automaattiset viikoittaiset build-ajot on poistettu (ei ajastusta, ei muuttujia `AUTO_BUILD` / `AUTO_VARIANT`, ei tageja `built/…`): käynnistät jokaisen build-ajon itse valitsemallasi versiolla ja variantilla, ja työnkululla on vain lukuoikeus repositorioosi. Jos tiedostossasi `.github/workflows/build.yml` lukee versio 1, korvaa se kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan. Kuvakaappaukset lisätty jokaiseen vaiheeseen @psonnera
- [Selainrakennus AAPS Builderilla](#aaps-builder): build-työnkulku on nyt osa tätä dokumentaatiota. Ei mallirepositoriota: luot tyhjän yksityisen repositorion ja lisäät työnkulun asetussivulta (uusi vaihe 2). Työnkulku ei enää tarkista päivityksiä ulkopuolisesta repositoriosta. Jos loit repositoriosi aiemmasta mallista, korvaa `.github/workflows/build.yml` asetussivun työnkululla kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan @psonnera
- Uusi sivu [Selainrakennus AAPS Builderilla](#aaps-builder): rakenna AAPS Android-puhelimella tällä sivustolla olevan asetussivun avulla, automaattisin viikoittaisin build-ajoin ja ilman valmistelutiedostoa. Se korvaa selainrakennuksen Android-ohjeet (File Manager Plus -sivut poistettu). AAPS Builderin on luonut @dio99, dokumentaatio @psonnera

## Elokuu 2026

- [AAPS:n siirtäminen ja asentaminen älypuhelimeen](../SettingUpAaps/TransferringAndInstallingAaps.md): *Androidin kehittäjävahvistus* -sivu yhdistetty asennusohjeeseen, lisätty [verkkoasennin](#android-developer-verification-web) (APK:n asennus suoraan selaimesta, vapautettu vahvistuksesta) ja langaton ADB @psonnera

## Heinäkuu 2026

- [Johdanto](../Getting-Started/Introduction.md): APS-osion tarkkuustarkistus. Korjattu Frontiers-viittauksen otsikko ja linkki, esitetty se taustatietona eikä ajantasaisena markkinaoppaana, päivitetty kaksihormonijärjestelmiä ja full closed loopia koskevat lausumat, selvennetty, ettei ohjain ole aina puhelinsovellus, poistettu kaupalliset tuotenimet ja lähteettömät käyttäjämäärät sekä korjattu OS-AID muotoon *Open-Source Automated Insulin Delivery* @psonnera
- [Sanasto](../UsefulLinks/Glossary.md): lisätty hakusanat **AID**, **FCL**, **HCL** ja **OS-AID**, ristiviittaukset hakusanoista **APS** ja **Closed Loop** @psonnera
- Uusi sivu [Androidin kehittäjävahvistus](#android-developer-verification): Googlen tulevan vahvistusvaatimuksen vaikutus itse rakennettujen sovellusten asentamiseen sekä maksuttomat asennustavat (ADB, advanced flow, limited distribution -tili) @psonnera

## Kesäkuu 2026

- [Selainrakennus](#browser-build): järjestetty uudelleen päätöksestä alkavaksi, usean sivun kuluksi (Fork → keystore, vaihtoehto 1/vaihtoehto 2, jokaiselle laitteelle oma sivu → Google Drive → Build → vianmääritys); sisäkkäiset välilehdet poistettu ja File Manager Plus -sovelluksen asentamisesta tehty näkyvä vaihe @psonnera
- [Johdanto](../Getting-Started/Introduction.md): termi *DIY* vaihdettu termiin *OS-AID* (Open-Source Automated Insulin Delivery), lisätty Trio ja Stelo, päivitetty pumppujen ja CGM:ien yhteensopivuustaulukko @tmhastings

## Maaliskuu 2026

- [Lisätty komentorivirakennus (CLI)](../SettingUpAaps/CLIBuild.md) @je-l
- Sivun *Computer Build* nimeksi muutettu *Android Studio Build*. Tiedostonimet säilytetään URL-osoitteita varten.

## Tammikuu 2025

- Julkaisu [3.4](#version3400) ja koottu dokumentaatiopäivitys (ohjattu käyttöönotto, Computer build -versiot, Kokoonpano)
- CGM-luettelon päivitys. Dexcom G5, Tomato ja Glimp poistettu.
- [Pistokohtien kierron käyttöliittymä](#Aapsscreens-site-rotation)
- [Käyttötila](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## Joulukuu 2025

- [Profiilin hienosäätöopas](../GettingHelp/ProfileTuning.md), kirjoittanut @robrub

## Lokakuu 2025

- DiaKEM: uudet asennukset eivät toimi palvelinpäivityksen jälkeen @psonnera
- Muokattu (patched) Libre 2 -sovellus poistettu (vanhentunut): se ei toimi uusien sensorien kanssa @psonnera
- Omnipod DASH -sivu uudistettu @XiTatiON

## Elokuu 2025

- Versiot ja Android Studion vaatimukset päivitetty
- Lisätty julkaisu [3.3.2.1](#version3321), poistettu viittaukset Android 16:een (korjattu)
- Lisätty [Selainrakennus](#browser-build) @Angus

## Toukokuu 2025

- Lisätty [version 3.2.0.4 päivityssivu](#update-aaps-3204) @psonnera

## Tammikuu 2025

- Pikalaskurin [pitkän painalluksen toiminto](#Preferences-quick-wizard) @emilise
- [DynamicISF](../DailyLifeWithAaps/DynamicISF.md)-sivu kirjoitettu uudelleen @emilise

## Joulukuu 2024

- [Version 3.3](#version3300) dokumentaatio @emilise

## Marraskuu 2024

- Sivun [AAPS-profiilisi](../SettingUpAaps/YourAapsProfile.md) päivitys @emilise
- [Wear OS -älykelloja](../WearOS/BuildingAapsWearOS.md) koskevan sisällön uudelleenjärjestely @psonnera

## Lokakuu 2024

- Useita sivuja päivitetty:
  - [Kuinka kauan se kestää](#preparing-how-long-will-it-take), [Järjestelmän osat](../Getting-Started/ComponentOverview.md), [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md), [AAPS-profiilisi](../SettingUpAaps/YourAapsProfile.md), [Kokoonpano (Config Builder)](../SettingUpAaps/ConfigBuilder.md) & [Asetukset](../SettingUpAaps/Preferences.md), [AAPS:n näkymät](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [COB-laskenta](../DailyLifeWithAaps/CobCalculation.md), [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Rakennusohjeet Android Studio Ladybugille](../SettingUpAaps/BuildingAaps.md) @tanja
- Tekninen työ (dokumentaation julkaisuprosessi, tiedostojen järjestys...) @psonnera & @emilise

***

Historia puuttuu maaliskuusta 2022 syyskuuhun 2024

Version 3.2 uudistuksen yhteydessä vanhentuneita tietoja poistettiin. Ne löytyvät dokumentaation edellisestä versiosta:

AAPS 3.1:n dokumentaatio on saatavilla [täällä](https://androidaps.readthedocs.io/en/3.1/index.html).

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
- Mitä tarvitsen? - uusi rakenne ja lisätietoja
- Uusi rakenne
```
