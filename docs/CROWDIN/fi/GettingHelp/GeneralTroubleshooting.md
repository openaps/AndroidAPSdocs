(generaltroubleshooting)=

# Vianmääritys

**Aloita tästä, kun jokin ei toimi.** Vianmääritystietoa on monilla dokumentaation sivuilla. Tämä sivu kokoaa ne yhteen: se on aiheittain lajiteltu linkkikokoelma, joka auttaa sinua ratkaisemaan yleisimmät ongelmat.

Jos et löydä vastausta alta, katso myös:

* [UKK](../UsefulLinks/FAQ.md) eli vastauksia usein kysyttyihin kysymyksiin, ja
* [Profiilin hienosäätöopas](ProfileTuning.md), jos loopisi toimii, mutta glukoositasapainosi kaipaa parannusta.

```{admonition} Still stuck?
:class: tip
Jos mikään linkeistä ei ratkaise ongelmaasi, katso [Mistä saan apua AAPS:n kanssa](WhereCanIGetHelp.md) ja kysy yhteisöltä (Facebook, Discord), tai lähetä [lokitiedostosi](AccessingLogFiles.md) kehittäjille.
```

---

(generaltroubleshooting-aaps-app)=

## AAPS-sovellus

### Rakentaminen ja päivittäminen

* Jos build-ajo epäonnistuu, katso [Jos build-ajo epäonnistuu](#building-aaps-troubleshooting): siinä on kunkin rakennustavan vianmääritysosio:
  * [AAPS Builder](#aaps-builder-troubleshooting)
  * [Selainrakennus](#aaps-ci-troubleshooting)
  * [Android Studio](TroubleshootingAndroidStudio.md)
* Kadonnut tai uusi keystore: [AAPS:n uudelleenasennus](#reinstall-aaps)
* **AAPS**:n päivittäminen: [AAPS Builderilla](#aaps-builder-updates), [selainrakennuksella (fork)](#update-browser-build-troubleshooting), [Android Studiolla](#update-computer-build-troubleshooting)

### Asentaminen

* [Google Play Protect -varoitus](#transferring-installing-play-protect-warning): sovellus ilmoitetaan vaaralliseksi.
* Asennus **estetään** ja näkyviin tulee viesti vahvistamattomasta kehittäjästä: katso maksuttomat asennustavat kohdasta [Androidin kehittäjävahvistus](#android-developer-verification).

### Asetukset

* [Profiili: ”Basal rate is not compatible with the current pump”](#your-aaps-profile-basal-not-compatible)
* [Pumppu: ”Data is coming from different pump”](#config-builder-wrong-pump-data)
* [Nightscout Client](TroubleshootingNsClient.md)
* **”AAPS-asetuksia ei voi lukea”** käynnistyksessä: asetukset on salattu avaimella, jota Android säilyttää **AAPS**:ää varten, eikä tämä avain enää avaa niitä, esimerkiksi sen jälkeen, kun puhelimen keystore on nollattu. Kun tämä näkymä on näkyvissä, **AAPS** ei ole käynnissä eikä ohjaa pumppua. Napauta **Yritä uudelleen**: se sulkee **AAPS**:n ja käynnistää sen uudelleen. Jos se ei auta, käynnistä puhelin uudelleen. Käytä **Aloita alusta** -vaihtoehtoa vain, kun mikään muu ei auta: se siirtää lukukelvottoman asetustiedoston sivuun (se nimetään uudelleen ja säilytetään) ja käynnistää **AAPS**:n tyhjillä asetuksilla. Tuo sitten viimeisin [vientitiedostosi](../Maintenance/ExportImportSettings.md).

### Käyttö

* [Väärät hiilihydraattiarvot (hidas hiilihydraattien imeytyminen)](#CobCalculation-detection-of-wrong-cob-values)
* [Automaatiot](#automations-troubleshooting)
* [Full Closed Loop](#full-closed-loop-troubleshooting)

---

(generaltroubleshooting-bluetooth-related-issues)=


## Bluetoothiin liittyvät ongelmat

Bluetooth-yhteyksien tunnetut ongelmat, pumppujen tai podien yhteyskatkokset sekä aktivointi- ja yhteysongelmat: katso [Bluetooth-vianmääritys](../GettingHelp/BluetoothTroubleshooting.md)

---

(generaltroubleshooting-android-related-issues)=

## Androidiin liittyvät ongelmat

### Akun optimointi

**AAPS** voi auttaa sinua löytämään puhelimellesi oikeat asetukset: avaa **valikko** (☰) > **Tietoja** ja napauta **Don't kill my app?**. Se avaa puhelinmerkkisi ohjeet [Don't kill my app](https://dontkillmyapp.com/) -sivustolla. Myös [ohjattu käyttöönotto](#setup-wizard-bluetooth-battery-optimisation) pyytää sinua poistamaan akun optimoinnin käytöstä **AAPS**:ltä ja Bluetoothilta.

Androidissa on virransäästöasetuksia, jotka ovat oletuksena käytössä. Nämä asetukset keskeyttävät automaattisesti sovellukset, joita järjestelmä ei tarvitse toimiakseen, jotta sovellukset, joiden ei tarvitse olla aina käynnissä, kuluttaisivat vähemmän akkua.

Kun tämä on käytössä, se aiheuttaa hyvin todennäköisesti ongelmia **AAPS**:lle ja muille sitä tukeville sovelluksille, kuten **xDripille**.

On tärkeää varmistaa, että olet poistanut akun optimoinnin käytöstä, jotta **AAPS** ja muut sitä tukevat sovellukset pysyvät aina toiminnassa.

Puhelimesi mallista ja valmistajasta riippuen asetus voi olla poistettava käytöstä useammassa kuin yhdessä paikassa.

***HUOMAUTUS:** Poista Bluetooth-palvelun akun optimointi käytöstä alla olevien vaiheiden mukaan, jos puhelimessasi on tämä vaihtoehto. Samoilla vaiheilla voit poistaa sen käytöstä myös **AAPS**:ltä ja muilta sovelluksilta, mutta kuvakaappaukset näyttävät sen vain Bluetooth-palvelulle.*

#### Pixel-puhelimet (vakio-Android)

* Avaa Androidin asetukset ja valitse ”Apps”.

  ![Android Settings¦Apps](../images/troubleshooting/pixel/01_androidsettings.png)

* Valitse ”Näytä kaikki sovellukset”

  ![Näytä kaikki sovellukset](../images/troubleshooting/pixel/02_apps.png)

* Valitse oikealla olevasta valikosta ”Show system” (näytä järjestelmäsovellukset).

  ![Järjestelmäsovellusten näyttäminen](../images/troubleshooting/pixel/03_allapps.png)

* Etsi nyt sovellus ”Bluetooth” ja valitse se.

  ![Bluetooth-sovellus](../images/troubleshooting/pixel/03_bluetooth.png)

* Napsauta ”Sovelluksen akunkäyttö” ja valitse ”Rajoittamaton” (joissakin vanhemmissa Android-versioissa ”Ei optimoitu”).

  ![Bluetoothin akun optimointi](../images/troubleshooting/pixel/04_btunrestricted.png)


#### Samsung-puhelimet

* Avaa Androidin asetukset ja valitse ”Apps”

* Valitse kuvakkeesta, jonka pitäisi muuttaa lajittelutapaa (1), ”Show system apps” (2).

  ![Sovellussuodatin](../images/troubleshooting/samsung/Samsung01_Apps.png)

  ![Järjestelmäsovellusten näyttäminen](../images/troubleshooting/samsung/Samsung02_ShowSystemApps.png)

* Etsi nyt Bluetooth-sovellus ja valitse se nähdäksesi sen asetukset.

  ![Bluetooth-sovellus](../images/troubleshooting/samsung/Samsung03_BtApp.png)

* Valitse ”battery”.

  ![Battery](../images/troubleshooting/samsung/Samsung04_Battery.png)

* Aseta se tilaan ”Rajoittamaton” (joissakin vanhemmissa Android-versioissa ”Ei optimoitu”).

  ![Rajoittamaton](../images/troubleshooting/samsung/Samsung05_NotOptimized.png)

#### Huawei-puhelimet

Katso tämä opas: [Huawein Bluetooth ja akun optimointi](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-cgm)=

## Jatkuva glukoosinseuranta (CGM)

Hyödyllisiä linkkejä CGM-järjestelmien tunnettuihin ongelmiin ja niiden ratkaisuihin.

* [Yleistä](#general-cgm-troubleshooting)
* [Dexcom G6](#DexcomG6-troubleshooting-g6)
* [Libre 2 ja Minimal Looper](#minimallooper-troubleshooting)
* [Libre 3](#libre3-experiences-and-troubleshooting)
* [xDrip – ei CGM-tietoja](#xdrip-identify-receiver)
* [xDrip – Dexcomin vianmääritys](#xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)

---

(generaltroubleshooting-pumps)=

## Pumput

Hyödyllisiä linkkejä pumppujen tunnettuihin ongelmiin ja niiden ratkaisuihin

* [Accu-Chek Combo](#combov2-tips-for-basic-usage)
* [Accu-Chek Insight](#Accu-Chek-Insight-Pump-insight-specific-errors)
* [CareLevo](#carelevo-alarms-and-notifications)
* [DanaRS](#DanaRS-Insulin-Pump-dana-rs-specific-errors)
* [Diaconn G8](#diaconn-g8-bluetooth-troubleshooting)
* [EOPatch2](#eopatch2-alarms-and-warnings)
* [Medtronic + RileyLink](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)
* [Medtrum Nano](#medtrum-nano-troubleshooting)
* [Omnipod DASH](#omnipod-dash-troubleshooting)
* [Omnipod Eros](#OmnipodEros-troubleshooting)

---

(generaltroubleshooting-phones)=

## Puhelimet

Hyödyllisiä linkkejä puhelinten tunnettuihin ongelmiin ja niiden ratkaisuihin

* [Luettelo testatuista puhelin- ja laitekokoonpanoista](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true)
* [Jelly](../CompatiblePhones/Jelly.md)
* [Huawein Bluetooth ja akun optimointi](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-remote-control)=

## Etäohjaus

* [AAPSClient ja etäohjaus (pariksi yhdistäminen, komennot eivät tule perille)](#client-master-control-troubleshooting)
* [’Nightscoutin käyttötunniste’ -ongelmat](#remotecontrol-nightscout-access-token)
* [SMS-komennot](#SMSCommands-troubleshooting)
* [Android Auto](#android-auto-troubleshooting)

---

(generaltroubleshooting-smartwatches)=

## Älykellot

Hyödyllisiä linkkejä älykellojen tunnettuihin ongelmiin ja niiden ratkaisuihin

* [Wear-sovelluksen vianmääritys](#Watchfaces-troubleshooting-the-wear-app)
* [Kello ja puhelin eivät kommunikoi keskenään](#wear-os-watch-phone-communication)
* [Wear OS 5](#wear-os-5-troubleshooting)
* [Wear-sovelluksen rakentaminen](#building-aaps-wear-os-troubleshooting)
