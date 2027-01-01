
# Julkaisutiedot

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Päivitä uuteen versioon noudattamalla [päivitysohjeiden](UpdateToNewVersion.md) ohjeita. Päivitysohjeiden sivun vianmääritysosio käsittelee myös yleisimmät ongelmat, joita **AAPS**:n päivittämisessä kohdataan.

```{admonition} Upgrading from AAPS v3?
:class: tip
Katso sivulta [Mitä AAPS v4:ssä muuttui](V4Changes.md) merkittävät toiminnalliset muutokset – ominaisuudet, jotka on siirretty, nimetty uudelleen tai poistettu.
```

Saat tällaisen ilmoituksen, kun uusi päivitys on saatavilla:

![Päivitystiedot](../images/AAPS_LoopDisable90days.png)

Jos et päivitä vanhenemispäivään mennessä, **AAPS** siirtyy Open Loop -tilaan.

AAPS-versioiden tuen päättymispäivät ovat sivulla [Tuen päättyminen (End of life)](EndOfLife.md).

**Älä ohita ilmoitusta.** **AAPS**:n uudet versiot sisältävät tärkeitä turvallisuuskorjauksia. Siksi jokaisen **AAPS**:n käyttäjän on päivitettävä uusimpaan versioon mahdollisimman pian. Tällä pyritään parantamaan jokaisen **AAPS**:n käyttäjän ja DIY-yhteisön turvallisuutta. Kiitos ymmärryksestäsi.

(maintenance-android-version-aaps-version)=

## Android-versio ja AAPS-versio

Jos älypuhelimesi Android-versio on vanhempi kuin Android 12, et voi käyttää AAPS v3.4:ää tai uudempaa, koska se vaatii vähintään Android 12:n.

Jotta vanhemman Android-version käyttäjät voisivat käyttää AAPS:n vanhempaa versiota, julkaistiin uusia versioita, joissa muutettiin vain versiotarkistusta. Muita parannuksia ei ole mukana.

Etsi Android-versiosi alla olevasta taulukosta ja käytä sitä vastaavaa **AAPS**-versiota. Koodi ladataan osoitteesta <https://github.com/nightscout/AndroidAPS> taulukossa näkyvästä haarasta.

| Android-versiosi       | Käytettävä AAPS-versio | Ladattava haara                                                  |
| ---------------------- | ---------------------- | ---------------------------------------------------------------- |
| Android 12 ja uudemmat | Uusin versio           | [master](https://github.com/nightscout/AndroidAPS) (oletus)      |
| Android 11             | **3.3.2.1**            | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10          | **3.2.0.4**            | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8              | **2.8.2.1**            | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7              | **2.6.2**              | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## WearOS-versio

- AAPS vaatii WearOS 3.0:n, 3.2:n tai 3.5:n (Android 11, API-taso 30) tai uudemman. WearOS 2 -kelloja ei tueta.

```{tip}
WearOS 5:ssä, API-taso 34 (Android 14), on [rajoituksia](#BuildingAapsWearOs-WearOS5).
```

Otsikolla merkityt versiot ovat kunkin Android-version uusin julkaisu (katso yllä oleva taulukko). Muut julkaisut ovat niiden välissä omine tietoineen tai linkkeineen GitHubiin.

(latestrelease)=

(version402)=

## Versio 4.0.2

Julkaisupäivä: 29-12-2026

4.0.2 muuttaa sitä, miten pääpuhelin käyttää Nightscoutia. Lue [Pääpuhelin vain lähettää tietoja Nightscoutiin](#v4changes-nightscout-upload-only) ennen kuin päivität.

4.0.2 vaatii **Nightscoutin 15.0.9** tai uudemman. Päivitä Nightscout ensin, katso [Ruoka jaetaan Nightscoutin kautta](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
Pääpuhelin ei enää ota vastaan hoitoja, tilapäisiä tavoitteita, profiilimuutoksia tai käyttötilan muutoksia, jotka on syötetty Nightscout-verkkosivustolla tai muissa sovelluksissa. Jos haluat tehdä muutoksia toisesta puhelimesta, käytä pariksi yhdistettyä [AAPSClientia](../RemoteFeatures/ClientMasterControl.md) ja kytke pääpuhelimessa päälle **Salli client-ohjaus**.
```

**Uutta**

- Wear OS 6 @olorinmaia @t1dude:
  - [Yleisnäkymäkellotaulu](#wearos-overview-watchface): yksinkertainen kellotaulu, joka näyttää samalta kuin puhelimen yleisnäkymä
  - Kellotaulut ovat puhelimen **Wear**-näkymässä kortteina, joissa on esikatselu ([AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface))
  - Uusi komplikaatio **Säiliö** ([Komplikaatiot](#Watchfaces-complications))
  - **Tavoite**-komplikaatio voi olla Yleisnäkymäkellotaulun [sivupalkki](#wearos-overview-watchface-side-bars), jossa näkyy tilapäisen tavoitteen jäljellä oleva aika
- Wear OS: [Tilapäinen tavoite -valitsin](#WearOsSmartwatch-temp-target-picker), jossa ovat kaikki puhelimen esiasetukset, myös itse luomasi. Tilapäinen tavoite -ruutu voi näyttää omat esiasetuksesi @olorinmaia

**Muutettu**

- Nightscout @MilosKozak:
  - Pääpuhelin lähettää aina kaikki tietonsa, myös verensokerin. Lähetyksen, Nightscoutista tulevien tietojen vastaanottamisen ja websocketien asetukset on poistettu ([Asetukset](#Preferences-nsclient-synchronization))
  - Pääpuhelin ottaa Nightscoutista vain verensokerin (kun verensokerilähde on Nightscout), ruokaluettelon ja täyden synkronoinnin tiedot. Se, mitä kutsuttiin kovennetuksi tilaksi, on nyt aina päällä ([Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode))
  - **Salli client-ohjaus** on oletuksena pois, myös yksinkertaisessa tilassa. Se on kohdassa **Hallinta → Valtuutetut clientit** ja NSClient-asetuksissa. Jos pääpuhelimessa on pariksi yhdistettyjä clienteja, se pysyy päällä
  - Pääpuhelin pitää websocketin auki vain, kun client-ohjaus on päällä tai verensokerilähde on Nightscout; muuten se tarkistaa Nightscoutin 5 minuutin välein
  - Täysi synkronointi ottaa vain tiedot, jotka AAPS-master on kirjoittanut. Tiedosto `full_sync_all` kansiossa `AAPS/extra` saa yhden täyden synkronoinnin ottamaan kaiken ([NSClientin vianmääritys](#troubleshooting-nsclient-full-sync-nothing))
  - Ilmoitus selittää muutoksen kerran päivityksen jälkeen, pääpuhelimessa ja AAPSClientissa
  - Tarvitaan Nightscout 15.0.9 tai uudempi. Jos Nightscout on vanhempi, AAPS näyttää ilmoituksen ([Ruoka jaetaan Nightscoutin kautta](#v4changes-food-sync))
- Ruoka @MilosKozak:
  - Nightscoutissa lisätty tai muutettu ruoka tulee AAPS:ään ilman täyttä synkronointia (#5675)
  - Pääpuhelin lähettää ruokamuutoksensa Nightscoutiin. Pariksi yhdistetty AAPSClient, jonka rooli on Omainen, muuttaa ruokia pääpuhelimen kautta ([Ruoka jaetaan Nightscoutin kautta](#v4changes-food-sync))
- [Tilanteet](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - Käynnissä oleva tilanne hallitsee tilapäistä tavoitetta ja profiilia: niitä ei voi muuttaa tilanteen ulkopuolella, paitsi tilapäinen Hypo-tavoite ([Mitä et voi muuttaa, kun tilanne on käynnissä](#scenes-locks))
  - Aktiivista tilannetta voi muuttaa sen ollessa käynnissä. Sen profiilin prosenttiosuus muuttuu 5 prosenttiyksikön askelin ([Aktiivisen tilanteen muuttaminen](#scenes-change-running))
  - **Käynnissä oleva** -kortti käynnistää joksikin aikaa tilanteen asettamillasi arvoilla tallentamatta sitä tilanteidesi luetteloon ([”Käynnissä oleva” -tilanne](#scenes-ongoing))
  - Tilanne säilyttää oman tavoitearvonsa. **Lataa tavoite lähteestä** kopioi tilapäisen tavoitteen esiasetuksen tavoitteen
- [Automaatio](../DailyLifeWithAaps/Automations.md): uusi toiminto **Lopeta tilanne** @olorinmaia
- Päänäkymä @MilosKozak:
  - Uusi tilalohko: käyttötila on piirretty verensokeriympyrän ympärille, ja painikkeet näyttävät, mitä loop tekee insuliinille nyt, sekä herkkyyden sanoin ([Tilalohko](#aaps-screens-profile--target))
  - Yläpalkki piiloutuu kaikissa asetteluissa. Valikkopainike ja asetuspainike pysyvät profiilipainikkeen vieressä
  - [Widgetit](../DailyLifeWithAaps/Widgets.md) **AAPS-widget** ja **AAPS-glukoosiympyrä** näyttävät samalta kuin päänäkymän tilalohko
- [Kokoonpano](#configuration-v4): yksi kortti luokkaa kohden. Lisäosan napauttaminen avaa sen, vaihtopainike vaihtaa sen @MilosKozak
- Asetukset: ilmoituspalkki kertoo, kun yksinkertainen tila piilottaa asetuksia ([Yksinkertainen tila](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - AAPS tarkistaa pumpun sarjanumeron ja laiteohjelmiston pariksi yhdistämisen yhteydessä
  - Tarjolla ovat vain bolusnopeudet 1,5 U/min ja 3 U/min: suuremmalla nopeudella pumppu antaa vain osan boluksesta. Aiemmin valittu suurempi nopeus muutetaan arvoon 3 U/min (#5869)
  - Kun säiliö tai paristo vaihdetaan ja vanha infuusiosetti jää käyttöön, toiminnossa on vaihe ilman poistamiseen ennen kuin pumppu laitetaan takaisin pohjalevylle (#5854)
  - Säiliön matalaan tasoon perustuvat automaatiot eivät enää käynnisty sovelluksen käynnistyessä, kun tasoa ei vielä tiedetä (#5768)
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - Tunnin ja päivän enimmäisinsuliini ovat insuliiniyksikköinä, myös väkevöityä insuliinia käytettäessä. U200-insuliinilla patch pysähtyi aiemmin vasta kaksinkertaisen arvon kohdalla
  - Patchin vaihdon ohjattu toiminto vaihtaa valittuun insuliiniin insuliinivaiheessa, ennen esitäyttöä
  - Patch, joka pysäyttää insuliinin annostelun itse aktivoinnin aikana, aktivoidaan, ja viimeinen näyttö kertoo, miksi se pysähtyi
- Asetusten vienti [automaatiolla](../DailyLifeWithAaps/Automations.md): toiminto odottaa pilveen lähettämistä ja epäonnistuu, jos jokin valittu paikka epäonnistuu @MilosKozak
- Profiiliapuri: yli 18 vuoden iälle käytetään 18-vuotiaan profiilia (#5689) @MilosKozak

**Tekijät**

@MilosKozak @olorinmaia @Philoul @t1dude

Täydellinen muutosloki: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Versio 4.0.1

Julkaisupäivä: 30-11-2026

4.0.1 on lähinnä version 4.0.0 korjausjulkaisu. Päivitä.

**Uutta**

- [Päänäkymä](#the-homescreen): rauhallisempi ulkoasu. Verensokeri pysyy ylhäällä, basaali, SMB:t ja hoidot piirretään VS-kuvaajaan, viivat ovat hillitympiä ja ruudukko on pisteistä @MilosKozak
- [Yleinen haku](../DailyLifeWithAaps/GlobalSearch.md): viimeisimmät haut, joista jokaisen voi poistaa @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (Yhdysvaltojen ulkopuolella) Ilmoitusten lukijan kautta @BernhardRo
- xDrip: Libre 3 -lähde tunnistetaan Libre 3:ksi @ahaarrestad
- [Tilastot](../Maintenance/Reviewing.md): eA1c ja GMI myös yksikössä mmol/mol; PGR käyttää julkaistun artikkelin kaavaa @MilosKozak
- Pumput: pumpun, joka ei enää vastaa, voi poistaa @MilosKozak
- DanaR: Säiliö vähissä -asetus @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Esitäyttö/täyttö on taas käytettävissä @MilosKozak
- [Tilanteet](../DailyLifeWithAaps/Scenes.md): tilapäinen tavoite Uni-pohjassa @MilosKozak
- Kieli: heprea lisätty @MilosKozak

**Korjaukset**

- Pumput @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: jos boluksen, tilapäisen basaalin tai jatketun boluksen vastaus katosi, asia tarkistetaan pumpusta, ja pysäytetystä boluksesta lasketaan vain se, mitä annettiin
  - Dana RS/i: pariksi yhdistäminen ei enää epäonnistu vanhan sidonnan tai pumpun toisen tarkistusvastauksen vuoksi
  - Omnipod DASH: 16,15 U:n bolusta ei enää hylätä
  - Profiilin kirjoitus: kirjoitusta, jota pumppu ei tehnyt, ei ilmoiteta tehdyksi
  - [Insuliinin vaihto](../AdvancedOptions/InsulinConcentration.md): hälytys eikä yhtään annosta, kunnes pumpussa on uusi pitoisuus
  - Combo: jokainen pumpun virheestä johtuva lukitus päättyy aikakatkaisun jälkeen
- [Carelevo](../CompatiblePumps/CareLevo.md): insuliinin täyttöopas käyttää 1 mL, kuten virallinen sovellus @Kisu-Choi
- Loop ja laskenta @MilosKozak:
  - [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md): TDD-arvo 0 ei enää pysäytä loopia
  - Virhe kuvaajan vaiheessa tai AMA-lokissa ei enää ohita loopin ajoa
  - AutoISF: SMB-annostelusuhteen VS-alue näytetään profiilin yksikössä
  - Autotune: korjauksia jatkettuihin boluksiin, päiviin ilman glukoosiarvoja ja ISF-pisteisiin, joissa insuliini ei vaikuta
- Nightscout ja clientit @MilosKozak:
  - Yksi virheellinen hoito ei enää pysäytä synkronointia, ja kestot ”ilman päättymistä” säilyvät
  - Välilyönti Nightscoutin osoitteessa ei enää kaada sovellusta
  - Päivitetty AAPSClient säilyttää tietojensa DIA-arvon
  - Client, joka lakkasi lähettämästä tietoja, ei enää näytä viimeistä akkunsa varaustasoa
  - Säiliö voi olla ”tuntematon” arvon 0 sijaan Nightscoutissa, kellossa ja automaatiossa
- Suojaus ja asetukset @MilosKozak:
  - Yksi kysely kaikille pyynnöille, pääsalasana toimii aina, ja sormenjälkeä pyydetään uudelleen, kun järjestelmä keskeytti sen
  - Asetusten tallennus: turvallisempi kirjoitus ja Keystoren käsittely
  - Lisäosan vaihtaminen kysyy asetusten salasanan, myös haun kautta (katso [Kokoonpano](../SettingUpAaps/ConfigBuilder.md))
  - SMS-viestintä pysyy käytössä, kun päivität 3.x-versiosta
  - Tuonti: 3.x-varmuuskopion insuliini lisätään insuliiniluetteloon
- Ilmoitukset: ääni loppuu, kun kiireellinen hälytys, jossa ei ole toimintoja, pyyhkäistään pois @jbr7rr
- Automaatio: uusi glukoosiehto alkaa pienimmästä arvosta, ja laukaisineditorissa tehty valinta näkyy heti @sashasochka @olorinmaia
- Kuvaajat: verensokerin alla olevat kuvaajat seuraavat VS-kuvaajan zoomausta myös, kun historiaa on vähän @olorinmaia; uusin lukema ei enää puutu @MilosKozak
- Pistokohdan valitsin: sijaintien nimet on käännetty @olorinmaia
- Päänäkymä: tilatasojen värit, syöttöpainikkeet vierityksen kanssa, Samsung Now bar -teksti @premnirmal
- Ei valkoista välähdystä näkymien välillä @mcnelson
- NS-ruoka: desimaaliarvo ei enää hävitä koko ruokaluetteloa @Philoul
- Oikealta vasemmalle luettavat kielet: kuvaajat pysyvät vasemmalta oikealle, deltan etumerkki pysyy edessä @MilosKozak
- Verensokeriarvot pyöristetään, ei katkaista @MilosKozak
- Paljon pienempiä korjauksia näkymiin: matalat ikkunat, pitkät nimet, vaaka-asento, vaalea teema @MilosKozak
- Käännökset: kiitos kaikille Crowdinin kääntäjille

**Tekijät**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Täydellinen muutosloki: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Versio 4.0.0**

Julkaisupäivä: 31-10-2026

**Uudet ominaisuudet**

- Uusi käyttöliittymä: puhelinsovellus rakennettu uudelleen Jetpack Composella @MilosKozak
- [Yleinen haku](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Siirtyminen Kotlin Multiplatformiin, client-sovellus Windows-, Mac- ja Linux-työpöydille sekä iOS:lle @MilosKozak
- [Tilanteet](../DailyLifeWithAaps/Scenes.md): tallenna joukko toimintoja ja suorita ne yhdessä @MilosKozak
- [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md): lähetä komentoja client-puhelimesta masteriin @MilosKozak
  - [Client-roolit](#client-master-control-roles): Vain luku, Ateriat, Omainen tai Ylläpitäjä kullekin clientille @MilosKozak
  - [Kovennettu tila](#client-master-control-hardened-mode): kun client-ohjaus on päällä, master hyväksyy muutokset vain pariksi yhdistetyiltä clienteilta @MilosKozak
  - Pariksi yhdistäminen QR-koodilla, joka myös määrittää Nightscoutin clientille, tai PIN-koodilla; pariksi yhdistämisen salaisuus vaihdetaan heti pariksi yhdistämisen jälkeen @MilosKozak
  - [Oma Nightscout-käyttötunniste](#client-master-control-own-token) kullekin clientille, vain niillä oikeuksilla, joita client tarvitsee @MilosKozak
- [Insuliinin pitoisuuden](../AdvancedOptions/InsulinConcentration.md) tuki (U200, U500) pumpuissa, boluslaskurissa ja profiileissa @Philoul @MilosKozak
- Insuliinien hallinta: insuliiniluettelo, lempinimet, valinta profiilissa ja boluslaskurissa @Philoul
- Kalibrointilisäosa (plugin) @MilosKozak
- [Tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md): Unscented Kalman Filter (UKF) @piecycle
- Uudet [automaatiotoiminnot](#automations-automation-action): **Vaihda tasoitus** @olorinmaia sekä **Suorita tilanne**, **Ota tilanne käyttöön** tai **Poista tilanne käytöstä** @MilosKozak
- [Pistokohtien kierto](#Aapsscreens-site-rotation): seuraa ja kierrätä pistokohtia @Philoul @MilosKozak
- [Autotune](../AdvancedOptions/Autotune.md) uudistettu @Philoul
- Uudet [widgetit](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Saavutettavuus: puhelinsovellus toimii näytönlukuohjelman kanssa – nimetyt säätimet, puhuttu tila, kuvaajien kuvaukset ja otsikot silmäilyä varten @MilosKozak
- [Asetusten tuonti](../Maintenance/ExportImportSettings.md): voi säilyttää pumpun asetukset @MilosKozak
- Pysyvä ilmoitus käyttää Androidin live-päivityksiä (live updates), ja siinä on Samsung Now bar -tuki ja delta @premnirmal
- Verensokerikuvaaja: [paina pitkään](#aaps-screens-graph-press-and-hold) nähdäksesi lukeman arvot, kaikissa yleisnäkymän kuvaajissa @t1dude @olorinmaia
- Suorituskyvyn parannuksia @MilosKozak
- Automaattiset jatketut hiilihydraatit (eCarbs) boluslaskurissa @MilosKozak

**Uudet laitteet**

- **CareLevo**: uusi [pumppuajuri](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: tuki @MilosKozak
- **Instara**: uusi CGM-lähde @leohunt

**Pumppuajureiden parannukset**

- Pumppujen yleisnäkymät rakennettu uudelleen: Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn ja Equil @MilosKozak
- **Omnipod DASH**: PDM-laitteen tyyliset Ref-koodit ja luettavat vikakuvaukset, ajautumisen kompensointi aina päällä, parempi bolustyypin raportointi @nl-ruud
- **Omnipod**: ehdoton päättymispäivä Dashille ja Erosille @mcnelson
- **DanaR, RS**: pumppuemulaattori testausta varten @MilosKozak
- **Equil**: pumppuemulaattori testausta varten @MilosKozak
- Paljon pumppu- ja loop-korjauksia @MilosKozak ja muut

**Wear OS**

- [Kellosovellus](../WearOS/WearOsSmartwatch.md) tehty uudelleen Composella, uudet ruudut ja komplikaatiot, kellotaulun automaattinen asennus (Watch Face Push) Wear OS 6:ssa ja uudemmissa @olorinmaia @Philoul
- CustomWatchface saatavilla WearOS 6.0:lle (GW7, GW8, GW9...) erillisellä WFF-kellotaululla @Philoul @olorinmaia
- CustomWatchface voi nyt sisältää 5 mukautettavaa komplikaatiopaikkaa (uusi ominaisuus vain vanhemmille kelloille) @Philoul
- Uusi [AAPS-komplikaatioihin perustuva WFF-kellotaulu](#wearos-complications-watchface-setup) @olorinmaia
- Korjauksia boluslaskurin ja pikalaskurin tuloksiin @olorinmaia
- Uudet näkymät VS-kuvaaja ja Käyttötila päävalikossa @olorinmaia
- Boluslaskuri: [Ateriatyyppi](#WearOsSmartwatch-wizard-meal-type)-sivu, joka jakaa hiilihydraatit kuten puhelimen boluslaskuri, ja [syöntiaika](#WearOsSmartwatch-wizard-carb-time) sekä *Aika syödä* -muistutus kellossa @olorinmaia
- [Puhelimen hälytykset kellossa](#WearOsSmartwatch-phone-alarms): kello näyttää hälytyksen ja tarjoaa valinnat Hiljennä ja Mykistä 5 min @olorinmaia

**Rakentaminen**

- CI-työnkulut tag-/haara-buildeille, JDK-versioiden vastaavuudet @Angus-repo

**Tekijät**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Täydellinen muutosloki: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Versio 3.4.2.6

- Equil: vakauden parannus @MilosKozak

---

(version3425)=

**Versio 3.4.2.5**

- Equil: kilpatilanteen (race condition) korjaus @MilosKozak

---

(version3424)=

**Versio 3.4.2.4**

- Equil-korjauksia @MilosKozak
- NS-profiilin synkronoinnin korjaus @MilosKozak

---

(version3423)=

**Versio 3.4.2.3**

- Dash: ajautumisen (drift) ratkaisu @nl-ruud
- NSClientV3: korjattu katko uudelleenyhdistämisen jälkeen @MilosKozak
- Automaatio: korjattu deserialisointi @MilosKozak
- Equil: korjattu paristoraportti @MilosKozak
- Työnkulun siivous @vanelsberg
- Equil: parannettu virheistä palautuminen @MilosKozak
- DanaRS: korjattu kotimaisen pumppumallin tiedonsiirto @MilosKozak
- Insight: korjattu TBR-synkronointi @MilosKozak
- Dash: korjattu aktivointivirhe @nl-ruud

---

(version3422)=

**Versio 3.4.2.2**

- Korjattu Equilin ja Medtronicin ongelmia
- Parannettu Medtrumin turvallisuutta

---

(version3421)=

**Versio 3.4.2.1**

- Equil: korjattu pariksi yhdistäminen ja edistymisen valintaikkuna @MilosKozak

---

(version3420)=

**Versio 3.4.2.0**

Julkaisupäivä: 02-04-2026

- Equil: korjattu vastus eri malleille @hhfcvmars
- Tidepool: korjattu istunto @MilosKozak
- Medtrum: korjattu aktivointipolku estämällä kaksinkertainen täyttö @MilosKozak
- COB: korjattu COB-laskenta (kattaa vaarallisen reunatapauksen) @MilosKozak

---

(version3410)=

**Versio 3.4.1.0**

Julkaisupäivä: 08-03-2026

**Ydin**

- Korjattu kesäajan (DST) käsittely @MilosKozak
- Parannettu ja yhtenäistetty tavallisen tavoitteen tunnistus (mgdl > 99, mmol > 5.5) @MilosKozak
- SMS: RESTART suojattu PIN-koodilla @MilosKozak
- Ylläpito: varoitus, jos valittu väärä kansio @MilosKozak

**Pumppuajureiden parannukset**

- **Omnipod DASH**: BLE-ajurin koodi siirretty omnipod/common-moduuliin @jwoglom
- **Omnipod DASH**: yritetty korjata yhteyden tila @MilosKozak
- **Omnipod**: profiilin tarkistus ennen podin aktivointia podien hukkaamisen estämiseksi (#4534) @brianV
- **Medtronic**: korjattu sama koodaustyyppi asetusten valintaikkunassa @mifi100
- **Medtronic**: pumppujen yhteisten luokkien valmistelu (Tandemin valmistelu) @andy-rozman
- **RileyLink**: koodauksen korjaus (#4519) @mifi100
- **Equil**: laajennettu insuliinipumppujen yhteensopivuutta sarjanumeron etuliitteen perusteella (#4510) @hhfcvmars
- **Equil**: lisätty lokitus @MilosKozak
- **Diaconn G8**: korjattu lokin synkronointivirhe ja lisätty laiteohjelmiston 3.58+ tuki @miyeongkim
- **Diaconn**: korjattu TBR:n keston yksikkömuunnos @miyeongkim
- **Diaconn**: historian synkronointiin käytetään commandQueue.loadEvents() @miyeongkim
- Insuliinin annostelu sallittu, kun loop on keskeytetty mutta pumppu on käytettävissä @cschuijt

**Pilvi / varmuuskopio**

- Lisätty varmuuskopio Google Driveen @Angus-repo
- Käyttöliittymälle ilmoitetaan pilvitallennuksen virhetilan muutoksesta @Angus-repo
- Paikallinen tallennus ja pilvitallennus sallittu samanaikaisesti @Angus-repo

**Tidepool**

- Parannettu Tidepoolin OAuth2-siirtymää @MilosKozak
- Korjattu Tidepoolin päättymätön BLOCKED-tila, korjattu tyhjien SSID-tunnisteiden hylkääminen @michaeln-synapse

**NSClient**

- NSCv3: parannettu uudelleenyhdistämistä @MilosKozak

**Wear OS**

- Uusi IOB näytetään boluslaskurin tuloksessa, jos laskennassa käytetään IOB:tä @olorinmaia
- Korjattu kellon BolusProgress kokonaismäärän kanssa @Philoul

**Käyttöliittymä**

- Parannettu pistokohtien kierron ic_none-kuvaketta @Philoul
- Korjattu, ettei pistokohtien kierron pumppuasetusta käytetty @samfundev

**Tekijät**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Versio 3.4.0.0**

Julkaisupäivä: 31-12-2025

**Ennen päivitystä:**

* Tämä versio vaatii Google Android 12.0:n tai uudemman. Tarkista puhelimesi versio ennen kuin yrität päivittää.
* Päivitä uusimpaan Android Studioon tai, mieluummin, ota käyttöön selainrakennus.

**Uudet ominaisuudet**

* Käyttötila @MilosKozak
  * [Loopin tilan historia](#AapsScreens-running-mode) näytetään hoitovälilehdillä
  * [Loopin tilan näyttäminen ja muuttaminen AAPSClientista](#RemoteControl_aapsclient).<br>Huom.: vaatii asetuksen [NSClient > Synkronointi > Vastaanota käyttötila NS:stä](#Preferences-nsclient-synchronization)
* [Uudet CGM:t](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* [Pistokohtien kierron](#Aapsscreens-site-rotation) tuki @Philoul
* Uusi [automaatiotoiminto](#automations-automation-action): SMB:n käyttöön ottaminen tai poistaminen käytöstä @MilosKozak
* Syai CGM on [luotettu lähde](#GettingStarted-TrustedBGSource) ja tukee edistynyttä suodatusta @MilosKozak

**Wear OS -parannukset**

* huomattavasti pienempi akunkulutus @MilosKozak
* käyttöliittymän parannuksia ja korjauksia @olorinmaia
* koodi kirjoitettu lähes kokonaan uudelleen vastaamaan nykyisiä kirjastoja (aiemmin WearOS 2) @MilosKozak
* 2 uutta komplikaatiota laajennetuille tiedoille @Philoul
* Siirretty nykyaikaiseen komplikaatioiden tarjoajaan (complication provider) DataStoren kanssa @MilosKozak

**Muistivuotojen korjaukset**

* Korjattu koodin muistivuotoja @MilosKozak
* Lisätty LeakCanary-muistivuotoraportointi Firebase Crashlyticsiin @MilosKozak

**Pumppuajureiden parannukset**

* **DanaI**: korjattu yhteyden katkeamisongelmia @MilosKozak
* **RileyLink**: nopeampi tiedonsiirto viiveitä minimoimalla @mifi100
* **Medtrum**: lisätty patchin aktivointiajan ja iän näyttö @vanelsberg, salasanan isojen kirjainten korjaus @MilosKozak
* **Combo**: korjattu testien kilpatilanteet (race conditions) @MilosKozak @dv1
* **Equil**: optimoitu yhteydet, pienempi akunkulutus @MilosKozak

**Nightscout-synkronointi**

* Parannettu kaksoiskappaleiden poistoa NS-virheen yhteydessä @MilosKozak

**Käyttöliittymän ja käytettävyyden parannukset**

* erilaisia parannuksia @MilosKozak @Philoul @olorinmaia

**Automaatio**

* Uusi SMB-ohjaustoiminto – SMB:n käyttöön ottaminen / poistaminen käytöstä automaatiolla @MilosKozak

**Testaus**

* Lisätty kattavat yksikkötestit Equil-, Eopatch-, Dana- ja Medtronic-pumpuille @MilosKozak
* Parannettu testien vakautta ja kattavuutta useissa moduuleissa @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (tuki Tidepoolin uudelle tunnistautumiselle) @MilosKozak

---

(version3321)=

## Versio 3.3.2.1

Julkaisupäivä: 13-08-2025

- Korjattu Omnipodin Bluetooth-yhteys Android 16:ssa
- CI-prosessi (selainrakennus)
- Korjattu mmol-mgdl-muunnos
- Korjattu väärä ajan valinta valintaikkunoissa joillakin aikavyöhykkeillä
- Korjattu avainten lukeminen yksinkertaisessa tilassa
- Korjattu puuttuvat ennusteet kellossa
- Parannettu Kokoonpano
- Parannettu NSCv3:n täysi synkronointi

---

(version3300)=

**Versio 3.3.2.0**

Julkaisupäivä: 27-03-2025

**Miten päivität**

* Tämän version rakentamiseen tarvitaan [Android Studion versio ”Meerkat”](#Building-APK-recommended-specification-of-computer-for-building-apk-file) tai uudempi. Jos olet jo rakentanut 3.3.x-version, sinun on päivitettävä Android Studio uudelleen.

(version-enforcement)=

**Tästä versiosta alkaen ilmoituksia ja version pakottamista on yksinkertaistettu ja lievennetty, ja ne toimivat seuraavasti:**

*  Ei vanhenemista, kun laite on offline-tilassa (ei internetyhteyttä). Se tarkoittaa, että 60 ja 90 päivän lisäaikoja ei enää ole.
*  Vanhenemisen jälkeen LGS-tila pakotetaan käyttöön
*  Saat varoituksia/ilmoituksia harvemmin:
   - 28+ päivää jäljellä: 7 päivän välein
   - 27–14 päivää jäljellä: 3 päivän välein
   - sen jälkeen kerran päivässä
   - Ilmoitus luodaan keskipäivän jälkeen, jotta se ei häiritse sinua öisin
* Ilmoituksia on vain kahdenlaisia
   - Uusi versio saatavilla (ei vaikuta AAPS:ään)
   - Sovellus vanhenee tiettynä tulevana päivänä (ei vielä vaikuta AAPS:ään) / on vanhentunut (AAPS siirtyy LGS-tilaan)

**Uutta**

* SMS RESTART -komento @MilosKozak
* Profiilin vaihdon parametrit kellossa @olorinmaia
* Tumma tila AAPS V2 -kellotaululle @olorinmaia
* G7-tiedonvaihdon parannuksia @olorinmaia
* Widgetin määritys @MilosKozak
* Valintanappien käyttöliittymän parannuksia @olorinmaia
* Automaatio: sijainnin valinta kartalta @MilosKozak
* Versio näkyy päänäkymissä @MilosKozak
* Rakentaminen olemassa olevalla git-järjestelmällä on pakollista (ei zip-latauksia)
* Versio näytetään päänäkymässä @MilosKozak
* Tidepool-lähetyksen parannuksia @ConstantinMatheis

**Virheenkorjaukset**

* Dashin sidonnan purkamisen korjaus @Andreas
* Garmin-korjauksia @robertbuessow @suside
* Korjattu IOB:n näyttäminen valintaikkunoissa @olorinmaia
* Tehtävien oikeinkirjoituksen ja tarkistusten parannuksia @MilosKozak
* Korjattu emuloitujen TBR:ien piirtäminen @MilosKozak
* Korjattu suojauksen ohittaminen @tdrkDev

---

**Versio 3.3.1.3**

Julkaisupäivä: 21-01-2025

**Virheenkorjaukset**

* Dash: sidonta (bonding) on valinnainen (oletuksena pois) @MilosKozak
* Equil: korjattu 10+ U:n bolus, hälytysten parannuksia @EquilHack
* Garmin: kellon parannuksia @swissalpine
* Kellon parannuksia @olorinmaia
* Loopin tilan ohjaus kellosta @tdrkDev
* Vakauden parannuksia

*  **[Todennussovelluksen määritys](#sms-commands-authenticator-setup) voidaan joutua tekemään uudelleen.**

---

**Versio 3.3.1.2**

Julkaisupäivä: 15-01-2025

**Miten päivität**

* Tämän version rakentamiseen tarvitaan [Android Studion versio ”Ladybug Feature Drop”](#Building-APK-recommended-specification-of-computer-for-building-apk-file) tai uudempi. **Tämä ei ole sama kuin pelkkä ”Ladybug”.** Jos olet jo rakentanut 3.3.x-version, sinun on päivitettävä Android Studio uudelleen.

**Virheenkorjaukset**

* Dash: sidonta (bonding) käytössä Android 15+:ssa
* Dexcom-painike palautettu yleisnäkymään
* Equil: toimimattoman pumpun poistaminen sallittu
* Varoitus, kun DynamicISF-säätökerroin on nolla
* NSCv3: ratkaistu websocket-tiedonsiirto puhelimissa, joiden kellonaika poikkeaa hieman
* SMS-komennot: korjattu OneTimePassword. **[Todennussovelluksen määritys](#sms-commands-authenticator-setup) voidaan joutua tekemään uudelleen.**
* Korjattu ongelma, jossa joitakin asetuksia ei voinut enää muokata.
* Korjattu pääsalasanan nollaus virtuaalipumpun kanssa.
* Korjattu suurten asetusvarmuuskopiotiedostojen tuonti.

---

**Versio 3.3.1.0**

Julkaisupäivä: 06-01-2025

**Käyttöliittymän muutokset**

* [Lisätty värit erottamaan AAPSClient ja AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Parannettu käyttäjän toimintojen (Users actions) asettelua ja kuvakkeita

**Muut toiminnot**

* Uusi automaation laukaisin: [askelmäärä](#screen-heart-rate-steps) @Roman Rihter
* Kaiken vastaanottaminen sallittu NSCv3:n täydessä synkronoinnissa (myös aiemmin synkronoimattomat tiedot, kuten TBR) @MilosKozak
* NSClient v3: tiedotteet toimivat (_eli_ AAPSClientista AAPS:ään) @MilosKozak

**Tekniset muutokset ja virheenkorjaukset**

* Korjattu Insightin kaatuminen @philoul
* Korjattu liian monien deviceStatus-merkintöjen luominen Nightscoutiin @MilosKozak
* Korjattu hiilihydraattien imeytyminen @MilosKozak
* Korjattu valintanappien ja valintaruutujen väri @MilosKozak
* Korjattu virhe DynISF-prosentin siirrossa @MilosKozak
* Ratkaistu väärään paikkaan sijoittunut DynISF-ilmoitus @MilosKozak
* Korjattu virhe kellotauluissa @philoul

---

**Versio 3.3.0.0**

Julkaisupäivä: 29-12-2024

**Tärkeimmät ominaisuudet**

* **[Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md)** -ominaisuus ei ole enää erillinen lisäosa, vaan se sisältyy nyt [OpenAPS SMB](#Config-Builder-aps) -lisäosan valinnaksi, ja sen toiminnassa on joitakin muutoksia:
  * **Profiilin vaihto** ja **profiilin prosenttiosuus** otetaan nyt huomioon **Dynamic ISF**:ssä dynaamisen herkkyyden voimakkuuden osalta
  * Viimeisen 24 tunnin keskimääräinen **ISF** lasketaan, ja tätä arvoa käytetään boluslaskurissa ja **COB**-laskennassa. **Profiilin ISF**-arvoa ei käytetä lainkaan (paitsi varavaihtoehtona, kun historiatietoja ei ole saatavilla)
  * DynamicISF-dokumentaatiosivu on kirjoitettu uudelleen. Lue tärkeä osio [Huomioitavaa Dynamic ISF:ää käyttöön otettaessa](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [Asetukset ”Ota SMB aina käyttöön” ja ”Ota SMB käyttöön hiilihydraattien jälkeen”](#Open-APS-features-enable-smb-always) nyt käytettävissä FreeStyle Libre 2- ja Libre 3 -käyttäjille
  * Huom.: vaatii xDrip+:n tai Jugglucon uusimman version.
* Uusia **automaation** laukaisimia
* Automaattiset asetusten viennit

**Miten päivität**

* Ennen päivitystä:
  * **<span style="color:red">Tämä versio vaatii Google Android 11.0:n tai uudemman</span>**. Tarkista puhelimesi versio ennen kuin yrität päivittää.
  * Jos käytät ”vanhaa” Combo-ajuria ruffy-laitteen kanssa, siirry [natiiviin Combo-ajuriin](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) ennen päivitystä
  * Menetät aloitusnäytön [lisäkuvaajat](#AapsScreens-section-g-additional-graphs) päivityksen aikana: kirjaa tarvittaessa nykyinen kokoonpanosi muistiin, jotta voit luoda ne uudelleen päivityksen jälkeen.
  * [Bluetooth-yhteysongelmia, joita joillakin on Android 15:ssä](../Getting-Started/Phones.md), tämä julkaisu **EI** ratkaise (kyse on Androidin ongelmasta, ei **AAPS**:n). Korjaus on saatavilla versiossa 3.3.1.2.
  * Aloitusnäytön BYODA-painike ei ole enää käytettävissä Androidin rajoitusten vuoksi. Tämä on korjattu versiossa 3.3.1.2.
* Päivitysohjeet: noudata opasta [AAPS:n päivittäminen uuteen versioon](../Maintenance/UpdateToNewVersion.md).
  * Tämän version rakentamiseen tarvitaan [Android Studion versio ”Ladybug”](#Building-APK-recommended-specification-of-computer-for-building-apk-file) tai uudempi. Jos sinulla on jo asennettuna vanhempi Android Studio -versio, sinun on ehkä <span style="color:red">määritettävä JVM-versioksi 21</span>. Katso [Android Studion vianmääritys > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Vinkki – jos et halua menettää **AAPS**-historiaasi, tee AINA PÄIVITYS (UPDATE) äläkä POISTA JA ASENNA (UNINSTALL/INSTALL) uudelleen. Varmuuden vuoksi varmuuskopioi nykyiset **AAPS**-asetuksesi ja vanha APK, jotta voit palata vanhaan versioon, jos jokin menee pieleen.
* Päivityksen jälkeen:
  * Määritä uusi [”AAPS-kansio” -asetus](#preferences-maintenance-logdirectory) Ylläpito-välilehdellä.

**Yksityiskohtaiset muutokset**

**CGM:t ja pumput**

* [Asetukset ”Ota SMB aina käyttöön” ja ”Ota SMB käyttöön hiilihydraattien jälkeen”](#Open-APS-features-enable-smb-always) FreeStyle Libre 2- ja Libre 3 -käyttäjille @MilosKozak
* [Medtrum-ajurin](../CompatiblePumps/MedtrumNano.md) parannuksia @jbr77rr
  * Tiedonsiirron parannuksia, mukaan lukien uusi asetus, jolla kierretään ongelmia joissakin älypuhelimissa
  * Säiliön täyttötaso näytetään aktivoinnin alussa
  * Korjattu virhe, jossa aktivointi palaa alkuun eikä käyttäjä voi viedä aktivointia loppuun
  * Palaute synkronoinnin tilasta ja muita selvennyksiä
* Uusi tuettu pumppu: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* Uudet tuetut CGM:t: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer ja [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Insight-ajuri kirjoitettu uudelleen Kotlinilla @Philoul
* Poistettu vanha, ruffysta riippuva Combo-ajuri

**Käyttöliittymän muutokset**

* [Yksinkertainen tila](#preferences-simple-mode) on oletuksena käytössä uudessa asennuksessa @MilosKozak
* Uusia [pikalaskurin](#Preferences-quick-wizard) valintoja @radicalb
  * Pikalaskuri käyttää nyt boluksen laskennassa ja näyttämisessä samaa logiikkaa kuin boluslaskuri. Voit nyt käyttää pikalaskurin ”Hiilihydraattien aika” -kenttää ennakkobolukseen.
* Uusi [kuvaajan asteikon valikko](#aaps-screens-main-graph); [lisäkuvaajien valikon](#AapsScreens-activate-optional-information) käyttöliittymäparannuksia @Philoul
* [Kokoonpanon asettelun parannus](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * Osiot ovat nyt oletuksena suljettuina. Avaa ne nuolesta.
* Vaihteleva herkkyys näkyy AAPSClientissa
* Boluslaskurin käyttöliittymän parannuksia @kenzo44
* Korjattu tekstin näyttäminen pumppuvälilehdillä vaalean teeman kanssa @jbr77rr

**Muut toiminnot**

* [Automaattiset asetusten viennit](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* Uusi [automaation laukaisin](#automations-automation-triggers) @vanelsberg
  * Podin aktivointi (vain patch-pumput)
* Uusia [automaation laukaisimia](#automations-automation-triggers) @jbr77rr
  * Kanyylin ikä, insuliinin ikä, pariston ikä, sensorin ikä, säiliön taso, pumpun pariston varaus
* Negatiivisten hiilihydraattien syöttö sallittu @MilosKozak
* Uusi parametri [”AAPS-kansio”](#preferences-maintenance-settings), jolla voit valita oletuksesta poikkeavan tallennuskansion.
* [Insuliinimerkinnät sallittu, kun pumppu on keskeytetty](#aaps-screens-buttons-insulin) @jbr77rr
* Päivitetty [tehtävä 2](#objectives-objective2) @MilosKozak
  * Tarkistetaan, että pääsalasana on asetettu ja tiedossa
* Satunnaiset hiilihydraatit testitilassa @MilosKozak
* Korjattu virhe TDD-laskennassa @MilosKozak
* SMS-komennot: mahdollisuus [**jättää** lähettämättä tekstiviesti NS:stä tulevasta profiilin vaihdosta](#sms-commands-too-many-messages) @MilosKozak

**Älykellot**

* kellon ja kellotaulujen parannuksia @Philoul @MilosKozak @olorinmaia
* Kellon ruudut automaation toiminnoista @Philoul
* AAPS:n, AAPSClientin ja AAPSClient2:n yhdistetyt kellotaulut useamman potilaan seurantaan @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Tekniset muutokset**

* [lokitiedostojen sijainnin muutos](#Accessing-logfiles-accessing-logfiles)
* uusi sisäinen moduulirakenne @MilosKozak
* tallennuskerros erotettu pääkoodista @MilosKozak
* build-tiedostot kirjoitettu uudelleen kts-muotoon @MilosKozak
* algoritmit kirjoitettu uudelleen Kotlinilla paremman suorituskyvyn vuoksi @MilosKozak
* valtavasti uusia yksikkötestejä @MilosKozak ja muut
* lisää koodia muunnettu Kotliniksi @MilosKozak
* uusi asetusten hallinta, xml \-\> kotlin @MilosKozak
* uusi CI-määritys, CI ajetaan omilla palvelimilla @MilosKozak
* kirjastot päivitetty uusimpaan versioon, toml @MilosKozak
* siirtyminen Kotlin 2.0:aan, Java 21 @MilosKozak

---

(version3204)=

## [Versio 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Julkaisupäivä: 27-02-2024

Tämä versio on viimeinen, joka tukee Android 10:tä. Jos et voi päivittää Android 11:een, [päivitä AAPS versioon 3.2.0.4](#update-aaps-3204).

**Muutokset**

- xDrip G7 -tuki
- Medtrum-korjauksia
- Automaation kuvakkeen korjaus
- Tehtävän 1 suorittamisen korjaus

---

(version3200)=

**Versio 3.2.0.0, omistettu @Philoul**

Julkaisupäivä: 23-10-2023

**Tärkeitä vihjeitä**

- NS 15 vaaditaan
- Kun NS v3 -lisäosassa käytetään websocketeja, NS:n käyttöliittymän kautta (plus-painike) syötettyjä hoitoja ja muiden v1 API:a käyttävien sovellusten tietoja ei lähetetä AAPS:ään. Tämä korjataan NS:n tulevassa julkaisussa. Käytä aina samaa clientia (v1 tai v3) AAPS:ssä ja AAPSClientissa, kunnes NS siirtyy sisäisesti kokonaan v3:een. Sama pätee AAPS:ään ja AAPSClientiin itseensä.
- Websocketit toimivat v3-lisäosassa samaan tapaan kuin v1-lisäosassa. Ilman websocketeja AAPS ajastaa säännölliset lataukset NS:stä, minkä pitäisi vähentää virrankulutusta, koska yhteys NS:ään ei ole jatkuvasti auki. Toisaalta se tarkoittaa viiveitä tietojen vaihdossa. Lue [täältä](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) kehitystiimin tärkeät huomautukset ennen kuin otat sen käyttöön!
- Jos käytät xDripiä CGM-lähteenä, sinun on valittava se uudelleen päivityksen jälkeen sisäisten muutosten vuoksi
- Tidepoolia voi käyttää NS:n sijaan ensimmäisen tehtävän suorittamiseen
- Jos lähetät tietoja xDrip+:aan, sinun on määritettävä xDrip-synkronointilisäosa. Jotta xDrip vastaanottaa verensokeriarvoja AAPS:stä, lähteeksi on valittava ”xDrip+ Sync Follower”
- Jos haluat siirtyä ComboV2-ajuriin, Ruffy on poistettava ja pumppu yhdistettävä uudelleen pariksi AAPS:ään
- Jotta voit käyttää DynISF-lisäosaa, sinun on aloitettava tehtävä 11 (kaikkien aiempien on oltava suoritettuja, jotta 11:n voi aloittaa)

**Muutokset**

- EOPatch2 / GlucomenDay -pumppuajuri @jungsomyeonggithub @MilosKozak
- ComboV2-pumppuajuri (Ruffya ei tarvita) @dv1
- Medtrum Nano -ajuri @jbr7rr
- Korealaisen DanaI:n tuki @MilosKozak
- Glunovo CGM -tuki @christinadamianou
- G7-tuki @MilosKozak @rICTx-T1D @khskekec
- NSClient v3 -lisäosa @MilosKozak
- Tidepool-tuki @MilosKozak
- Tasoituslisäosa @MilosKozak, @justmara, eksponentiaalinen tasoitus @nichi (Tsunami), keskiarvotasoitus @jbr7rr
- DynamicISF-lisäosa @Chris Wilson, @tim2000s
- Garmin-kellotaulu ja sykkeen (HeartRate) tuki @buessow
- Uusi logo @thiagomsoares
- Uusi kellotaulu @Philoul
- korjattu valtavasti version 3.1 ongelmia
- muistiinpanojen lisääminen sallittu useammissa paikoissa @Sergey Zorchenko
- Käyttöliittymän korjauksia @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- uudet SMS-komennot LOOP LGS/CLOSED @pzadroga
- kellon käännökset @Andries-Smit
- xDrip-tiedonsiirto siirretty erilliseen moduuliin @MilosKozak
- sisäiset muutokset: päivitetyt kirjastoversiot, rx3-siirtymä, uusi moduulirakenne @MilosKozak
- Diaconn-ajurin korjauksia @miyeongkim
- lisää tietokannan ylläpitovalintoja @MilosKozak
- AAPSClient kertoo, onko pääpuhelin kytketty laturiin @MilosKozak
- Muutos boluslaskurissa. Jos CGM ei ole käytettävissä, prosenttiosuus ohitetaan (eli käytetään 100 %)
- siirtyminen kts-build-järjestelmään @MilosKozak
- parannettu CI-integraatio @MilosKozak @buessow
- testien siivous @ryanhaining @MilosKozak
- yli 110 000 uutta koodiriviä, 240 000 muutettua riviä, 6884 muutettua tiedostoa

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**Tärkeitä huomautuksia Nightscoutin v3- ja v1-API:n käytöstä AAPS:n kanssa**

v1 on vanha protokolla, jota käytetään tietojen vaihtoon NS-verkkosivuston ja NS-palvelimen välillä. Siinä on monia rajoituksia
- v1 lähettää vain 2 päivän tiedot
- v1 lähettää kaikki 2 päivän tiedot jokaisen uudelleenyhdistämisen yhteydessä
- websocketien käyttö on pakollista = jatkuva yhteys, suurempi akunkulutus
- kun yhteys NS:ään katkeaa usein, yhteys keskeytetään 15 minuutiksi suuren datankulutuksen estämiseksi

v3 on uusi protokolla. Turvallisempi ja tehokkaampi
- käyttötunnisteita käyttämällä voit määrittää käyttöoikeudet tarkemmin
- protokolla on tehokkaampi molemmissa päissä (AAPS ja NS)
- Se voi lukea NS:stä jopa 3 kuukauden tiedot
- voit valita jokaisella laitteella, käytätkö websocketeja vai et (käyttö tarkoittaa nopeampia päivityksiä, käyttämättä jättäminen pienempää virrankulutusta mutta hitaampia päivityksiä, eli minuutteja)
- NSClientia ei keskeytetä yhteyskatkoksissa

RAJOITUKSET
- AAPS 3.2:n kanssa on käytettävä NS 15:tä
- v3 ei näe v1-protokollalla tehtyjä päivityksiä (tämä todennäköisesti ratkaistaan jossakin NS:n tulevassa versiossa)
- toiseen suuntaan v1 näkee v3:n tekemät muutokset vanhan, tehottoman muutosten seurantatavan vuoksi
- muista, että NS käyttää toistaiseksi sisäisesti yhä v1:tä, joten tietoja ei voi syöttää NS:n verkkokäyttöliittymän kautta, jos käytät v3:a. Jos haluat syöttää tietoja etänä, sinun on käytettävä AAPSClientia tai tekstiviestejä (SMS)

SUOSITELTU ASETUS
- kaiken edellä mainitun vuoksi sinun kannattaa valita vain yksi tapa ja käyttää sitä kaikilla laitteilla (muista, että kaikki muut lähettäjät (uploaders) käyttävät tätä kirjoitettaessa v1:tä). Jos päätät siirtyä v3:een, valitse v3 AAPS:ssä ja kaikissa AAPSClienteissa
- v3 on suositeltava tehokkuutensa vuoksi
- websocketien käyttö v3:n kanssa on oma valintasi
- on ERITTÄIN suositeltavaa antaa AAPS:n kerätä kaikki tiedot ja lähettää ne NS:ään ainoana lähettäjänä. Kaikkien muiden laitteiden/sovellusten pitäisi vain lukea NS:stä. Näin estät ristiriidat ja synkronointivirheet. Tämä pätee myös verensokeritietojen viemiseen NS:ään Dexcom Share -liittimellä tms.

---

(version3100)=

**Versio 3.1.0**

Julkaisupäivä: 19-07-2022

[Julkaisutiedot](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Versio 3.0.0**

Julkaisupäivä: 31-01-2022

[Julkaisutiedot](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Versio 2.8.2.1

Julkaisupäivä: 05-10-2021

Tämä versio on viimeinen, joka tukee Android 8:aa. [Julkaisutiedot](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Versio 2.8.2**

Julkaisupäivä: 23-01-2021

[Julkaisutiedot](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**Versio 2.8.1.1**

Julkaisupäivä: 12-01-2021

[Julkaisutiedot](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Versio 2.8.0**

Julkaisupäivä: 01-01-2021

[Julkaisutiedot](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Versio 2.7.0**

Julkaisupäivä: 24-09-2020

[Julkaisutiedot](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Versio 2.6.1.4**

Julkaisupäivä: 04-05-2020

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Versio 2.6.1.3**

Julkaisupäivä: 03-05-2020

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Versio 2.6.1.2**

Julkaisupäivä: 19-04-2020

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Versio 2.6.1.1**

Julkaisupäivä: 06-04-2020

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Versio 2.6.1**

Julkaisupäivä: 21-03-2020

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Versio 2.6.0**

Julkaisupäivä: 29-02-2020

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Versio 2.5.1**

Julkaisupäivä: 31-10-2019

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Versio 2.5.0**

Julkaisupäivä: 26-10-2019

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Versio 2.3**

Julkaisupäivä: 25-04-2019

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Versio 2.2.2**

Julkaisupäivä: 07-04-2019

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Versio 2.2**

Julkaisupäivä: 29-03-2019

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Versio 2.1**

Julkaisupäivä: 03-03-2019

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Versio 2.0**

Julkaisupäivä: 03-11-2018

[Julkaisutiedot](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Versio 1.0**

```{admonition} First version of **AAPS**
:class: note

Ensimmäinen testiversio aloitettiin vuonna 2015, ja ensimmäinen julkaisu tehtiin vuonna 2016.

Näiden julkaisujen tarkkaa aikajärjestystä ei tällä hetkellä ole saatavilla, mutta koska tätä on kysytty useita kertoja, kirjaamme sen tähän.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
