# Tervetuloa AAPS-dokumentaatioon

![kuva](./images/basic-outline-of-AAPS.png)

```{admonition} Latest Release
:class: note

31. lokakuuta 2026: Versio 4.0.0 on julkaistu. Katso [julkaisutiedoista](#latestrelease), mitä uutta on, ja päivitä noudattamalla [päivitysohjeen](./Maintenance/UpdateToNewVersion.md) ohjeita.

```

Android APS (**AAPS**) on avoimen lähdekoodin sovellus ihmisille, joilla on insuliinihoitoinen diabetes. Se on keinohaimajärjestelmä (APS), joka toimii Android-älypuhelimissa. **AAPS** käyttää OpenAPS-ohjelmistoalgoritmia ja pyrkii tekemään sen, mitä oikea haima tekee: pitämään verensokerin terveellisissä rajoissa automatisoidun insuliinin annostelun avulla. **AAPS**:n käyttöön tarvitset **kolme** yhteensopivaa laitetta: **(1)** Android-puhelimen, **(2)** jatkuvan glukoosinseurannan järjestelmän (CGM) ja **(3)** FDA/CE-hyväksytyn insuliinipumpun. Voit myös lisätä **(4)** pilvipalveluja, joilla voit ohjata **AAPS**:ää etänä, jakaa tietojasi ja tallentaa ne raportointipalvelimelle, sekä **(5)** älykellon.

Tässä dokumentaatiossa kerrotaan, miten **AAPS** otetaan käyttöön ja miten sitä käytetään. Voit liikkua **AAPS**-dokumentaatiossa joko vasemman reunan valikon kautta (ja kätevän **Search docs** -hakutoiminnon avulla) tai tämän sivun alareunan [hakemiston](#index-aaps-documentation-index) kautta.

## AAPS-dokumentaation yleiskatsaus (”dokumentaatio”)

Osiossa **1) Aloittaminen** [johdanto](Getting-Started/Introduction.md) selittää yleisesti, mihin keinohaimajärjestelmä (APS) on tarkoitettu. Siinä kerrotaan loopin taustasta yleisesti, miksi **AAPS** kehitettiin, verrataan **AAPS**:ää muihin järjestelmiin ja käsitellään turvallisuutta. Siinä annetaan vinkkejä siihen, miten voit keskustella **AAPS**:stä hoitotiimisi kanssa, selitetään, miksi sinun on rakennettava (build) **AAPS**-sovellus itse sen sijaan, että vain lataisit sen, ja annetaan yleiskuva **AAPS**-järjestelmän tyypillisistä yhteyksistä. Siinä käsitellään myös saavutettavuutta ja sitä, kenelle **AAPS**:stä on todennäköisesti hyötyä.

[Valmistautuminen AAPS:n käyttöön](./Getting-Started/PreparingForAaps.md) kertoo tarkemmin turvallisuusnäkökohdista sekä puhelimista, CGM-järjestelmistä (jatkuva glukoosinseuranta) ja insuliinipumpuista, jotka ovat yhteensopivia **AAPS**:n kanssa. Siinä annetaan yleiskuva prosessista, jonka käyt läpi, ja arvioidaan, kuinka kauan kestää, ennen kuin voit käyttää kaikkia **AAPS**:n toimintoja. Tämän osion avulla valmistaudut teknisesti kokoamaan **AAPS**-järjestelmäsi mahdollisimman nopeasti ja tehokkaasti. Alaosio [Yhteensopivat CGM-järjestelmät](./Getting-Started/CompatiblesCgms.md) kertoo, miten optimoit CGM-asetuksesi ja mitkä tasoitusvaihtoehdot ovat parhaita.

Kun ymmärrät prosessin hyvin, voit alkaa koota **AAPS**-loopiasi.

Osiossa **2) Sovelluksen rakentaminen** selitetään, miksi sinun on rakennettava (build) **AAPS**-sovellus itse sen sijaan, että vain lataisit sen, ja opastetaan vaihe vaiheelta [sen rakentaminen](./SettingUpAaps/BuildingAaps.md) (selaimella, Android Studiolla tai komentorivillä) sekä sen siirtäminen ja asentaminen puhelimeesi. Se alkaa valinnaisella vaiheella: [erillisen Google-tilin](./UsefulLinks/DedicatedGoogleAccountForAaps.md) luomisella build-versioitasi ja varmuuskopioitasi varten. Siinä selitetään myös [Androidin kehittäjävahvistus (developer verification)](#android-developer-verification), muutos, jota Google ottaa käyttöön syyskuusta 2026 alkaen ja joka vaikuttaa itse rakennettujen sovellusten asentamiseen.

Osio **3) Raportointipalvelimen käyttöönotto** käsittelee [raportointipalvelimen](./SettingUpAaps/SettingUpTheReportingServer.md) (Nightscout tai Tidepool) valintaa ja käyttöönottoa, jotta voit tarkastella ja jakaa tietojasi.

Osio **4) [AAPS:n määrittäminen](./SettingUpAaps/SetupWizard.md)** käsittelee **AAPS**-sovelluksen käyttöönottoa ohjatun käyttöönoton avulla, sen yhdistämistä CGM-sovellukseesi ja joko oikeaan tai virtuaaliseen insuliinipumppuun sekä **AAPS**:n yhdistämistä raportointipalvelimeesi. Sen jälkeen tutustut kaikkeen, mitä **AAPS** osaa, turvallisen ja huolellisesti tahditetun prosessin kautta vaihe vaiheelta. Näin varmistetaan, että sinä (tai lapsesi) tunnet hyvin kaikki eri tasot ja valikkoasetukset ja osaat käyttää niitä varmasti, ennen kuin siirryt seuraavaan vaiheeseen, jota kutsutaan yleisesti seuraavaksi ”tehtäväksi”. Etenet näin, kunnes sinulla on tarpeeksi kokemusta sovelluksen edistyneempien vaihtoehtojen käyttöön. Nämä tehtävät on suunniteltu niin, että ne avaavat vähitellen lisää **AAPS**:n mahdollisuuksia ja siirtävät sinut Open Loopista Closed Loopiin.

Osio **5) [Arki AAPS:n kanssa](./DailyLifeWithAaps/AapsScreens.md)** käsittelee **AAPS**:n tärkeimpiä ominaisuuksia, jotta osaat käyttää (ja mukauttaa) **AAPS**:ää. Tähän kuuluu näkymien ymmärtäminen, aktiiviset hiilihydraatit (COB), herkkyys, DynamicISF, profiilin vaihto, tilapäiset tavoitteet, jatketut hiilihydraatit (eCarbs), automaatiot sekä [tietojesi tarkastelu](./Maintenance/Reviewing.md) historiaselaimessa ja tilastoissa. Siinä käsitellään myös usein esiin tulevia aiheita, kuten erilaisten aterioiden hallintaa, kanyylin ja sensorin vaihtoja, älypuhelimen päivityksiä, kesäajan muutoksia, [matkustamista AAPS:n kanssa](DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) ja urheilua. Yleiset kysymykset ja vastaukset löytyvät vianmääritysosiosta.

Osio **6) [AAPS:n etäominaisuudet](./RemoteFeatures/RemoteControl.md)** tuo esiin yhden **AAPS**:n todellisista vahvuuksista. **AAPS**:lle voi lähettää komentoja etänä tai sen tietoja voi pelkästään seurata monella eri tavalla. Tästä on yhtä lailla hyötyä huoltajille, jotka haluavat käyttää **AAPS**:ää alaikäisten hoidossa, ja aikuisille diabeetikoille, jotka haluavat seurata verensokeriaan (ja muita arvoja) kätevämmin kuin pelkästään puhelimesta (kellosta, autossa _jne._) tai haluavat, että myös läheiset voivat seurata tietoja. Tässä osiossa neuvotaan myös Android Auton käytössä, jotta näet glukoosiarvot autossa.

Osio **7) [Wear OS -älykellot](./WearOS/BuildingAapsWearOS.md)** antaa tietoa ja ohjeita Android **Wear OS** -älykellon käyttöön **AAPS**:n omien tai mukautettujen kellotaulujen kanssa, joko puhelimesi kaukosäätimenä tai pelkkänä näyttönä.


Osio **8) [AAPS:n ylläpito](./Maintenance/ExportImportSettings.md)** käsittelee asetusten vientiä ja varmuuskopiointia (mikä on hyvin tärkeää, jos puhelimesi katoaa tai rikkoutuu), kertoo uusimman version tiedot, kuvaa yksityiskohtaisesti **AAPS**:n päivittämisen ja selittää, mitä tapahtuu, kun version tuki päättyy. Voit odottaa, että vuodessa julkaistaan yksi uusi versio ja 2–3 pakollista päivitystä. Nämä päivitykset on tehtävä, kuten kaikissa ohjelmistoissa, koska niissä korjataan pieniä virheitä ja parannetaan **AAPS**:ää. Päivittämiselle on oma vianmääritysosio, jossa käsitellään yleisiä kysymyksiä.

Osion **9) [Apu ja vianmääritys](GettingHelp/WhereCanIGetHelp.md)** pitäisi ohjata sinut parhaisiin paikkoihin, joista saat yleistä apua **AAPS**:n kanssa. Se on ainoa paikka, johon mennä, kun jokin ei toimi: [vianmäärityksen](GettingHelp/GeneralTroubleshooting.md) keskussivu kokoaa aiheittain ratkaisut yleisimpiin ongelmiin, ja [UKK](UsefulLinks/FAQ.md) vastaa usein kysyttyihin kysymyksiin. Tämä on hyvin tärkeää, jotta saat mahdollisimman nopeasti yhteyden muihin, saat vastauksia kysymyksiisi ja vältät tavalliset sudenkuopat. Monet käyttävät jo **AAPS**:ää onnistuneesti, mutta jokaisella tulee jossain vaiheessa kysymys, jota hän ei pysty ratkaisemaan yksin. Koska käyttäjiä on paljon, kysymyksiin vastataan yleensä hyvin nopeasti, tyypillisesti muutamassa tunnissa. Älä epäröi pyytää apua, tyhmiä kysymyksiä ei ole! Kannustamme kaikkia käyttäjiä kokemustasosta riippumatta kysymään niin paljon kuin tarvitsee, jotta he pääsevät alkuun turvallisesti. Tämä osio sisältää yleistä vianmääritystä **AAPS**:lle ja **AAPSClient**-sovellukselle (seurantaan tarkoitettu oheissovellus) sekä ohjeet siihen, miten lähetät **AAPS**-tietosi (lokitiedostot) kehittäjille tutkittavaksi, jos epäilet **AAPS**:ssä teknistä ongelmaa.

Osio **10)** käsittelee **[AAPS:n lisäasetuksia](./AdvancedOptions/FullClosedLoop.md)**, kuten sitä, miten siirryt **AAPS**:n hybrid closed loop -käytöstä (boluksia aterioille _jne._) full closed loop -käyttöön (ei boluksia), miten [hienosäädät profiiliasi](./GettingHelp/ProfileTuning.md) ja käytät Autotunea, ja kuvaa kehitys- ja engineering-tilat. Useimmat käyttäjät pärjäävät hyvin pää- eli ”Master”-versiolla **AAPS**:stä tutustumatta näihin vaihtoehtoihin. Tämä osio on käyttäjille, joiden hoitotasapaino on jo hyvä ja jotka haluavat parantaa järjestelmäänsä edelleen.

Osiossa **11) [Miten tukea AAPS:ää](SupportingAaps/HowCanIHelp.md)** kerromme, miten voit tukea tätä projektia. Voit lahjoittaa rahaa, laitteita tai asiantuntemusta. Voit ehdottaa tai tehdä muutoksia dokumentaatioon itse, auttaa [dokumentaation kääntämisessä](SupportingAaps/Translations.md) ja luovuttaa tietojasi Open Humans -projektiin.

Osio **12) Lisämateriaalit** sisältää arkistoitua tai täydentävää dokumentaatiota, mukaan lukien alaosion [terveydenhuollon ammattilaisille](UsefulLinks/ClinicianGuideToAaps.md), jotka ovat kiinnostuneita avoimen lähdekoodin keinohaimateknologiasta, kuten **AAPS**:stä, tai potilaille, jotka haluavat jakaa tällaista tietoa hoitotiiminsä kanssa. Tätä aihetta käsitellään myös johdannossa. Tässä osiossa on myös lisää diabetekseen ja looppiin liittyviä lähteitä ja materiaaleja. Siihen kuuluu [sanasto](./UsefulLinks/Glossary.md), luettelo **AAPS**:ssä käytetyistä lyhenteistä (tai lyhyistä nimistä). Täältä löydät esimerkiksi sen, mitä lyhenteet ISF tai TT tarkoittavat.


 ### Haluatko aloittaa **AAPS**:n käytön? Lue lisää **AAPS**:stä [johdannosta](Getting-Started/Introduction.md).

```{admonition} SAFETY NOTICE
:class: danger
**AAPS**:n turvallisuus perustuu laitteistosi (puhelin, pumppu, CGM) turvaominaisuuksiin. Käytä vain täysin toimivaa, FDA/CE-hyväksyttyä insuliinipumppua ja CGM-järjestelmää. Älä käytä rikkinäisiä, muokattuja tai itse tehtyjä insuliinipumppuja tai CGM-vastaanottimia. Käytä vain alkuperäisiä kulutustarvikkeita (asettimia, kanyyleja ja insuliinisäiliöitä), jotka valmistaja on hyväksynyt käytettäväksi pumppusi ja CGM:si kanssa. Testaamattomat tai muokatut tarvikkeet voivat aiheuttaa epätarkkuutta ja virheitä insuliinin annostelussa, mikä on käyttäjälle merkittävä riski. 

Älä käytä **AAPS**:ää, jos käytät SGLT2:n estäjiä (gliflotsiineja), koska ne laskevat verensokeria. Lisäät diabeettisen ketoasidoosin (DKA) riskiä, koska insuliinia annostellaan vähemmän, ja hypoglykemian riskiä, koska verensokeri laskee. 
```

```{admonition} Disclaimer
:class: note

- Kaikki tässä kuvatut tiedot ja koodi ovat vain tiedotus- ja opetustarkoituksiin. Käytä [Nightscoutia](https://nightscout.github.io/) ja **AAPS**:ää omalla vastuullasi, äläkä käytä tietoja tai koodia lääketieteellisten päätösten tekemiseen. Nightscout ei tällä hetkellä pyri noudattamaan HIPAA-tietosuojavaatimuksia. 
- Sivuston github.com koodia käytetään ilman minkäänlaista takuuta tai virallista tukea. Katso lisätiedot tämän repositorion LICENSE-tiedostosta.
- Kaikki tuote- ja yritysnimet, tavaramerkit, palvelumerkit, rekisteröidyt tavaramerkit ja rekisteröidyt palvelumerkit ovat omistajiensa omaisuutta. Niiden käyttö on vain tiedottavaa, eikä se tarkoita minkäänlaista yhteyttä niihin tai niiden hyväksyntää.

**AAPS** ei ole yhteydessä seuraaviin, eivätkä ne ole hyväksyneet sitä: [SOOIL](http://www.sooil.com/eng/), [Dexcom](https://www.dexcom.com/), [Accu-Chek, Roche Diabetes Care](https://www.accu-chek.com/), [Insulet](https://www.insulet.com/), [Medtronic](https://www.medtronic.com/), [Diaconn](https://www.diaconn.com/en/index.html), [EOFlow](http://www.eoflow.com/), [MicroTech Medical (Equil)](https://www.microtechmd.com/), [Medtrum](https://www.medtrum.com/), [Senseonics (Eversense)](https://www.senseonics.com/), [i-SENS (CareSens)](https://i-sens.com/), [POCTech](https://poctechcorp.com/en/), [Ottai](https://ottai.com/) tai [Syai](https://www.syai.com/).

```

(index-aaps-documentation-index)=

## AAPS-dokumentaation hakemisto

```{toctree}
:caption: Tämän dokumentaation käyttö
:titlesonly:

Kielen ja version vaihtaminen <./NavigateDoc/ChangeLanguageVersion.md>
Dokumentaation hakeminen <./NavigateDoc/SearchDoc.md>
Dokumentaation päivitykset <./Maintenance/DocumentationUpdate.md>
```
```{toctree}
:caption: 1) Aloittaminen

Johdanto AAPS:ään <./Getting-Started/Introduction.md>
Valmistautuminen AAPS:n käyttöön <./Getting-Started/PreparingForAaps.md>
Järjestelmän osat <./Getting-Started/ComponentOverview.md>
- Yhteensopivat pumput <./Getting-Started/CompatiblePumps.md>
- Yhteensopivat CGM-järjestelmät <./Getting-Started/CompatiblesCgms.md>
- Yhteensopivat puhelimet <./Getting-Started/Phones.md>
- Yhteensopivat älykellot <./Getting-Started/Watches.md>
```

```{toctree}
:caption: 2) Sovelluksen rakentaminen

Erillinen Google-tili AAPS:lle (valinnainen) <./UsefulLinks/DedicatedGoogleAccountForAaps.md>
AAPS:n rakentaminen <./SettingUpAaps/BuildingAaps.md>
- Selainrakennus <./SettingUpAaps/BrowserBuild.md>
- Rakentaminen Android Studiolla <./SettingUpAaps/ComputerBuild.md>
- Rakentaminen komentorivillä (CLI) <./SettingUpAaps/CLIBuild.md>
AAPS:n siirtäminen ja asentaminen <./SettingUpAaps/TransferringAndInstallingAaps.md>
```
```{toctree}
:caption: 3) Raportointipalvelimen käyttöönotto

Raportointipalvelimen käyttöönotto <./SettingUpAaps/SettingUpTheReportingServer.md>
- Nightscout <./SettingUpAaps/Nightscout.md>
- Tidepool <./SettingUpAaps/Tidepool.md>
```
```{toctree}
:caption: 4) AAPS:n määrittäminen

Ohjattu käyttöönotto <./SettingUpAaps/SetupWizard.md>
AAPS-profiilisi <./SettingUpAaps/YourAapsProfile.md>
AAPS:n kokoonpanon muuttaminen <./SettingUpAaps/ChangeAapsConfiguration.md>
- Kokoonpano (Config Builder) <./SettingUpAaps/ConfigBuilder.md>
- Asetukset <./SettingUpAaps/Preferences.md>
Tehtävien suorittaminen <./SettingUpAaps/CompletingTheObjectives.md>
```

```{toctree}
:caption: 5) Arki AAPS:n kanssa

AAPS:n näkymät <./DailyLifeWithAaps/AapsScreens.md>
AAPS:n tärkeimmät ominaisuudet <./DailyLifeWithAaps/KeyAapsFeatures.md>
COB-laskenta <./DailyLifeWithAaps/CobCalculation.md>
Herkkyyden tunnistus <./DailyLifeWithAaps/SensitivityDetectionAndCob.md>
Dynamic ISF <./DailyLifeWithAaps/DynamicISF.md>
Profiilin vaihto ja profiilin prosenttiosuus <./DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md>
Tilapäiset tavoitteet <./DailyLifeWithAaps/TempTargets.md>
Jatketut hiilihydraatit (eCarbs) <./DailyLifeWithAaps/ExtendedCarbs.md>
Pikalaskurit <./DailyLifeWithAaps/QuickWizards.md>
Tilanteet <./DailyLifeWithAaps/Scenes.md>
Automaatiot <./DailyLifeWithAaps/Automations.md>
Pikatoimintopalkki <./DailyLifeWithAaps/QuickLaunch.md>
Aloitusnäytön widgetit <./DailyLifeWithAaps/Widgets.md>
Ruokatietokanta <./DailyLifeWithAaps/Food.md>
Yleinen haku <./DailyLifeWithAaps/GlobalSearch.md>
Tietojesi tarkastelu <./Maintenance/Reviewing.md>
AAPS lapsille <./DailyLifeWithAaps/AapsForChildren.md>
Pumput ja kanyylit <./DailyLifeWithAaps/PumpsAndCannulas.md>
Aikavyöhykkeet matkoilla ja kesäaika <./DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md>

```

```{toctree}
:caption: 6) AAPS:n etäominaisuudet

Etäseuranta <./RemoteFeatures/RemoteMonitoring.md>
Pelkkä seuranta <./RemoteFeatures/FollowingOnly.md>
Android Auto <./RemoteFeatures/AndroidAuto.md>
Etäohjaus <./RemoteFeatures/RemoteControl.md>
AAPSClient-sovellus <./RemoteFeatures/AapsClient.md>
Master ↔ Client -ohjaus <./RemoteFeatures/ClientMasterControl.md>
SMS-komennot <./RemoteFeatures/SMSCommands.md>

```
```{toctree}
:caption: 7) Wear OS -älykellot

AAPS Wear OS -kelloille <./WearOS/BuildingAapsWearOS.md>
Älykellon käyttö <./WearOS/WearOsSmartwatch.md>
Etäohjaus <./RemoteFeatures/RemoteControlWearOS.md>
Mukautettujen kellotaulujen viiteopas <./ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md>
Mukautettujen kellotaulujen vaihtosivusto <./ExchangeSiteCustomWatchfaces/index.md>

```

```{toctree}
:caption: 8) AAPS:n ylläpito

Asetusten vienti ja tuonti <./Maintenance/ExportImportSettings.md>
AAPS:n julkaisutiedot <./Maintenance/ReleaseNotes.md>
Mitä AAPS v4:ssä muuttui <./Maintenance/V4Changes.md>
AAPS:n päivittäminen uuteen versioon <./Maintenance/UpdateToNewVersion.md>
- Päivitys selaimessa (fork, AAPS-CI) <./Maintenance/UpdateBrowserBuild.md>
- Päivitys Android Studiolla <./Maintenance/UpdateComputerBuild.md>
Tuen päättyminen (End of life) <./Maintenance/EndOfLife.md>

```

```{toctree}
:caption: 9) Apu ja vianmääritys

Mistä saan apua AAPS:n kanssa <./GettingHelp/WhereCanIGetHelp.md>
Vianmääritys (aloita tästä) <./GettingHelp/GeneralTroubleshooting.md>
- Bluetooth-vianmääritys <./GettingHelp/BluetoothTroubleshooting.md>
- NSClientin vianmääritys <./GettingHelp/TroubleshootingNsClient.md>
- Android Studion vianmääritys <./GettingHelp/TroubleshootingAndroidStudio.md>
- Selaimessa rakentamisen vianmääritys <./GettingHelp/BrowserBuildTroubleshooting.md>
- AAPS:n uudelleenasennus (uusi keystore) <./GettingHelp/ReinstallAaps.md>
- Lokitiedostojen hakeminen <./GettingHelp/AccessingLogFiles.md>
UKK <./UsefulLinks/FAQ.md>
```

```{toctree}
:caption: 10) AAPS:n lisäasetukset

Full Closed Loop <./AdvancedOptions/FullClosedLoop.md>
Profiilin hienosäätöopas <./GettingHelp/ProfileTuning.md>
Autotune <./AdvancedOptions/Autotune.md>
Insuliinin pitoisuus <./AdvancedOptions/InsulinConcentration.md>
Dev-haara <./AdvancedOptions/DevBranch.md>
Selainrakennus: commitin poiminta (cherry-pick) <./AdvancedOptions/BrowserBuildCherryPick.md>

```
```{toctree}
:caption: 11) Miten tukea AAPS:ää

Miten voin auttaa <./SupportingAaps/HowCanIHelp.md>
Dokumentaation muokkaaminen <./SupportingAaps/HowToEditTheDocs.md>
Sovelluksen ja dokumentaation kääntäminen <./SupportingAaps/Translations.md>
Käännösten tila <./SupportingAaps/StateOfTranslations.md>
Open Humans Uploader <./SupportingAaps/OpenHumans.md>

```
```{toctree}
:caption: 12) Lisämateriaalit

Sanasto <./UsefulLinks/Glossary.md>
Yleistä tietoa diabeteksesta ja loopista <./UsefulLinks/BackgroundReading.md>
Terveydenhuollon ammattilaisille <./UsefulLinks/ClinicianGuideToAaps.md>
```
