(transferring-and-installing-aaps-on-your-smartphone)=

# AAPS:n siirtäminen ja asentaminen

Edellisessä osiossa, [**AAPS**:n rakentaminen](../SettingUpAaps/BuildingAaps.md), teit tietokoneella **AAPS**-sovelluksen (joka on .apk-tiedosto).

Seuraavaksi **siirrät** **AAPS**-APK-tiedoston (sekä muut mahdollisesti tarvitsemasi sovellukset, kuten BYODA, xDrip tai jokin muu CGM-vastaanottosovellus) Android-älypuhelimeesi ja **asennat** sovelluksen (tai sovellukset). Kun **AAPS** on asennettu älypuhelimeen, voit siirtyä kohtaan [**AAPS-loopin määrittäminen**](../SettingUpAaps/SetupWizard.md).

Tällä sivulla kerrotaan myös [Androidin kehittäjävahvistuksesta](#android-developer-verification) (Android developer verification). Se on Googlen syyskuusta 2026 alkaen käyttöön ottama muutos, joka vaikuttaa itse rakennettujen sovellusten asentamiseen. Lisäksi sivulla kerrotaan [maksuttomista asennustavoista](#android-developer-verification-free-methods), jotka toimivat muutoksen jälkeenkin.

```{contents} Table of contents
:depth: 1
:local: true
```

## AAPS:n asentaminen napauttamalla APK-tiedostoa

Nykyisin **AAPS** asennetaan siirtämällä APK-tiedosto puhelimeen ja avaamalla (”napauttamalla”) se. **AAPS**-APK-tiedoston voi siirtää tietokoneelta älypuhelimeen monella tavalla. Tässä kerromme kaksi eri tapaa:

* Vaihtoehto 1 -  Käytä Google Drivea (Gdrive)
* Vaihtoehto 2 -  Käytä USB-kaapelia

Huomaa, että siirto sähköpostilla voi aiheuttaa ongelmia, eikä sitä suositella.

```{admonition} Android developer verification
:class: warning
Google ottaa [Androidin kehittäjävahvistuksen](#android-developer-verification) käyttöön syyskuusta 2026 alkaen (ensin Brasiliassa, Indonesiassa, Singaporessa ja Thaimaassa; koko maailmassa vuonna 2027). Siellä, missä vahvistus on käytössä, APK-tiedoston asentaminen napauttamalla tiedostoa – kuten molemmissa alla olevissa vaihtoehdoissa – on estetty. Käytä siinä tapauksessa jotakin tämän sivun alempana kuvatuista [maksuttomista asennustavoista](#android-developer-verification-free-methods).
```

### Vaihtoehto 1. Tiedostojen siirto Google Drivella

Avaa [Google.com](https://www.google.com/) verkkoselaimessa ja kirjaudu Google-tilillesi.

Valitse oikeasta yläkulmasta Google-valikosta Drive-sovellus.

![Drive-sovelluksen käynnistäminen](../images/install/GoogleDriveInWebbrowser.png)

Napsauta vasemmassa yläkulmassa **New** (tai napsauta hiiren kakkospainikkeella tyhjää kohtaa tiedostojesi ja kansioidesi alapuolella) ja valitse **File upload**.

![APK-tiedoston lataaminen Google Drive -sovellukseen](../images/install/GoogleDriveUploadFile.png)

APK-tiedoston pitäisi nyt olla ladattuna Google Driveen.

#### APK-tiedoston asentaminen Google Drive -sovelluksella

Siirry puhelimeesi ja käynnistä Google Drive -sovellus. Sovellus on esiasennettu, ja löydät sen muiden Google-sovellusten joukosta tai hakemalla sovelluksen nimellä.

![Google Drive -sovelluksen käynnistäminen](../images/install/GoogleDriveMobileAPPLaunch.png)

Käynnistä APK-asennus napauttamalla tiedoston nimeä puhelimen Google Drive -sovelluksessa.

![APK-asennuksen käynnistäminen](../images/install/GoogleDriveMobileUploadedAPK.png)

Jos saat turvallisuusilmoituksen, jonka mukaan sovellusten asentaminen Google Drivesta ei tällä hetkellä ole sallittua, napauta ”Asetukset” ja salli asennus vain tämän hetken ajaksi. Estä se sen jälkeen uudelleen, koska jatkuvasti sallittuna se on tietoturvariski.

![Google Driven turvallisuusilmoitus](../images/install/GoogleDriveMobileMissingSecuritySetting.png)

![Google Driven turvallisuusilmoitus](../images/install/GoogleDriveMobileSettingSecuritySetting.png)

Kun asennus on valmis, tämä vaihe on tehty.

Sinun pitäisi nähdä **AAPS**-kuvake ja pystyä avaamaan sovellus.

```{warning}
**TÄRKEÄ TURVALLISUUSILMOITUS**
Muistitko estää asennuksen Google Drivesta uudelleen?
```

Jatka kohtaan [AAPS-loopin määrittäminen](../SettingUpAaps/SetupWizard.md).

### Vaihtoehto 2. Tiedostojen siirto USB-kaapelilla

Toinen tapa siirtää AAPS-APK-tiedosto on [USB-kaapeli](https://support.google.com/android/answer/9064445?hl=en).

Siirrä tiedosto tietokoneelta puhelimen ”downloads”-kansioon.

Puhelimessa sinun on sallittava asennus tuntemattomista lähteistä. Ohjeita tähän löytyy internetistä (_esim._ [täältä](https://www.expressvpn.com/de/support/vpn-setup/enable-apk-installs-android/) tai [täältä](https://www.androidcentral.com/unknown-sources)).

Kun olet siirtänyt tiedoston vetämällä sen puhelimeen, avaa puhelimen ”Downloads”-kansio ja paina AAPS-APK-tiedostoa:

![APK-tiedosto Downloads-kansiossa](../images/install/install_01_downloads_apk.png)

Ensimmäisellä kerralla Android ilmoittaa, että puhelin ei saa asentaa tuntemattomia sovelluksia tästä lähteestä. Paina ”**Asetukset**”:

![Turvallisuusilmoitus tuntemattomista sovelluksista](../images/install/install_02_unknown_apps_notice.png)

Ota käyttöön ”**Salli tästä lähteestä**” ja palaa sitten takaisin:

![Salli tästä lähteestä käytössä](../images/install/install_04_unknown_apps_allowed.png)

Paina APK-tiedostoa uudelleen ja valitse ”**Install**”:

![Asennuskehote](../images/install/install_05_install_prompt.png)

Kun asennus on valmis, käynnistä **AAPS** painamalla ”**Avaa**” tai paina ”**Valmis**”, jos haluat avata sen myöhemmin:

![Sovellus asennettu](../images/install/install_07_app_installed.png)

```{warning}
**TÄRKEÄ TURVALLISUUSILMOITUS**
Muista poistaa ”Salli tästä lähteestä” uudelleen käytöstä asennuksen jälkeen, koska jatkuvasti käytössä oleva asetus on tietoturvariski.
```

Jatka kohtaan [AAPS-loopin määrittäminen](../SettingUpAaps/SetupWizard.md).

(transferring-installing-play-protect-warning)=
## Google Play Protect -varoitus

Kun asennat **AAPS**:n, Google Play Protect saattaa varoittaa, että sovellus ei ole turvallinen, että se on rakennettu vanhemmalle Android-versiolle eikä sisällä uusimpia tietosuojaominaisuuksia.

![Google Play Protect -varoitus](../images/troubleshooting/InstallGPP.png)

Tämä on odotettavaa itse rakennetun sovelluksen kohdalla. Napauta **More details** ja sitten **Install anyway**.

Jos asennus **estetään** ilmoituksella vahvistamattomasta kehittäjästä (eikä kyse ole pelkästä varoituksesta), katso alempana [Androidin kehittäjävahvistus](#android-developer-verification).

(android-developer-verification)=

## Androidin kehittäjävahvistus

Google ottaa käyttöön **Androidin kehittäjävahvistuksen** (Android developer verification): useimmissa Android-puhelimissa sovellukset asentuvat vain, jos vahvistettu kehittäjä on rekisteröinyt ne Googlelle. Tämä koskee myös APK-tiedostosta asennettavia sovelluksia (”sideloading”) – ja juuri niin asennat itse rakentamasi **AAPS**-sovelluksen.

### Mikä muuttuu

Kun asennat **AAPS**:n puhelimeen, jossa on Googlen palvelut (”sertifioitu” Android-laite – käytännössä jokainen Play Kaupan kanssa myyty puhelin), Android tarkistaa, onko sovelluksen kehittäjä rekisteröity Googlelle. Jos ei ole, tavallinen asennus napauttamalla APK-tiedostoa estetään.

**Tarkistus tehdään, kun sovellus asennetaan tai päivitetään.** Se ei poista sovelluksia, jotka on jo asennettu ja jotka ovat käytössä.

Google ottaa tämän käyttöön vähitellen:

| Milloin     | Mitä tapahtuu                                                                                                                                                                      |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Elokuu 2026 | Maksuttomat ”limited distribution” -kehittäjätilit (rajoitettu jakelu) avautuvat kaikkialla maailmassa, ja ”advanced flow” (lisävaihtoehtoinen asennustapa) alkaa tulla puhelimiin |
| 30.9.2026   | Vahvistus tulee pakolliseksi **Brasiliassa, Indonesiassa, Singaporessa ja Thaimaassa** sovelluksille, jotka asennetaan Google Playsta ja muutamasta muusta sovelluskaupasta        |
| 2027        | Vaatimus laajenee **muualle maailmaan** ja **kaikkiin asennuksiin**, myös APK-tiedostoihin                                                                                         |

Google julkaisee tiedot [Android developer verification](https://developer.android.com/developer-verification) -sivuilla, joilla on myös [usein kysytyt kysymykset (FAQ)](https://developer.android.com/developer-verification/guides/faq). Google saattaa vielä muuttaa päivämääriä ja yksityiskohtia; tätä sivua päivitetään käyttöönoton edetessä.

### Koskeeko tämä minua?

- **AAPS:n rakentamiseen tämä ei vaikuta lainkaan.** [Selainrakennus](#browser-build), [rakentaminen Android Studiolla](ComputerBuild.md) ja [rakentaminen komentorivillä (CLI)](CLIBuild.md) toimivat täsmälleen kuten ennenkin, eikä keystore muutu.
- **Nykyinen AAPS:si toimii edelleen.** Vahvistus tarkistetaan vain sovellusta asennettaessa tai päivitettäessä.
- **Jos asut Brasiliassa, Indonesiassa, Singaporessa tai Thaimaassa:** 30.9.2026 alkaen vahvistus on pakollinen sovelluksille, jotka asennetaan Google Playsta ja muutamasta muusta sovelluskaupasta. Googlen mukaan APK-tiedoston suora asentaminen ei kuulu tähän ensimmäiseen vaiheeseen, joten **AAPS**:n pitäisi asentua edelleen tavalliseen tapaan. Valmistele silti jo nyt jokin alla olevista [maksuttomista asennustavoista](#android-developer-verification-free-methods), jotta tilanne ei yllätä sinua, jos tämä muuttuu.
- **Jos asut muualla:** sinulle mikään ei muutu ennen vuotta 2027, ja voit hyvin olla toistaiseksi tekemättä mitään. Ota kuitenkin käyttöön jokin alla olevista [maksuttomista asennustavoista](#android-developer-verification-free-methods) silloin, kun kaikki vielä toimii: huono hetki huomata esto on se päivä, jona päivitys hylätään ja edessäsi on [advanced flow’n](#android-developer-verification-advanced-flow) 24 tunnin odotus.
- **Vanhat puhelimet:** vahvistus koskee puhelimia, joissa on Android 7 tai uudempi, eli jokaista puhelinta, jossa **AAPS** toimii.

(android-developer-verification-free-methods)=

## Maksuttomat tavat asentaa AAPS

Sinun **ei** tarvitse maksaa Googlelle mitään, jotta voit jatkaa **AAPS**:n käyttöä. Maksuttomia tapoja on useita; valitse se, joka sopii tilanteeseesi.

```{admonition} Which method should I use?
:class: tip
- Sinulla on **tietokone** (rakensitpa **AAPS**:n millä tavalla tahansa): käytä [ADB:tä](#android-developer-verification-adb) tai, jos haluat välttää komentorivin, [verkkoasenninta](#android-developer-verification-web). Kumpaakaan ei koske vahvistus, niissä ei ole rajoituksia, eikä niihin tarvita Google-tiliä.
- Sinulla **ei ole lainkaan tietokonetta**: käytä puhelimessasi [advanced flow’ta](#android-developer-verification-advanced-flow).
- Haluat rekisteröityä Googlelle, jotta tavallinen ”napauta APK-tiedostoa” -asennus toimii edelleen: tähän on olemassa [maksuton limited distribution -tili](#android-developer-verification-limited-account), mutta sitä ei ole testattu **AAPS**:n kanssa.
```

(android-developer-verification-adb)=

### Vaihtoehto 1: Asennus ADB:llä (tarvitaan tietokone)

ADB (Android Debug Bridge) on Googlen virallinen työkalu, jolla sovelluksia asennetaan tietokoneelta puhelimeen USB-kaapelin kautta. Google on vahvistanut, että **ADB:llä asennetut sovellukset eivät vaadi vahvistusta** – ei odotusaikaa, ei laiterajaa eikä rekisteröintiä.

Kertaluonteinen valmistelu:

1. Ota puhelimessa käyttöön piilotetut kehittäjäasetukset: avaa **Asetukset** > **Tietoja puhelimesta** (joissakin puhelimissa **Ohjelmistotiedot**) ja napauta **Koontiversion numero** seitsemän kertaa, kunnes puhelin vahvistaa, että olet kehittäjä.
1. Palaa **Asetukset**-päävalikkoon, avaa uusi kohta **Kehittäjäasetukset** ja ota käyttöön **USB-virheenkorjaus**.
1. Varmista tietokoneella, että ADB on käytettävissä:
   - Jos käytät **Android Studiota**, ADB on asennettu sen mukana.
   - Muussa tapauksessa lataa Googlen maksuton [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) ja pura kansio. Asennusta ei tarvita; ADB on kansiossa oleva `adb`-ohjelma.

**AAPS**:n asentaminen (ja myöhemmin päivittäminen):

1. Liitä puhelin tietokoneeseen USB-kaapelilla. APK-tiedostoa ei tarvitse ensin siirtää puhelimeen: ADB lähettää sen suoraan tietokoneelta.
1. Hyväksy puhelimessa kehote **Allow USB debugging?** (vain ensimmäisellä kerralla).
1. Avaa tietokoneella pääte (komentokehote) kansiossa, jossa ADB ja **AAPS**-APK-tiedosto ovat, ja suorita:

   ```
   adb install -r app-full-release.apk
   ```

   Korvaa `app-full-release.apk` APK-tiedostosi todellisella nimellä. Valitsin `-r` päivittää jo asennetun **AAPS**:n niin, että kaikki sen tiedot ja asetukset säilyvät.

1. Odota, kunnes näkyviin tulee `Success`. **AAPS** on nyt asennettu puhelimeesi.

Samaa komentoa käytetään jokaisessa tulevassa päivityksessä. [Wear OS -sivuilla](../WearOS/WearOsSmartwatch.md) ADB:tä käytetään jo samalla tavalla kellosovelluksen asentamiseen.

Jos et halua käyttää kaapelia: Android 11:ssä ja uudemmissa **Langaton virheenkorjaus** (myös kohdassa **Kehittäjäasetukset**) tekee saman Wi-Fin kautta, kun olet kerran muodostanut pariliitoksen puhelimessa näkyvällä koodilla.

(android-developer-verification-web)=

### Vaihtoehto 2: Asennus verkkosivulta (tietokone, ei komentoriviä)

Jos komentorivi ei ole sinua varten, verkkosivu voi tehdä suoraan selaimessasi täsmälleen saman kuin ADB. Koska se viestii puhelimen kanssa samalla mekanismilla kuin ADB, sitä koskee **sama vapautus vahvistuksesta** – mutta mitään ei tarvitse ladata, kansiota ei tarvitse purkaa eikä komentoja tarvitse kirjoittaa.

Tämä on helpoin tapa, jos käytit [selainrakennusta](#browser-build) etkä ole koskaan avannut komentoriviä.

1. Ota puhelimessa käyttöön **USB debugging** (yllä olevan [ADB-menetelmän](#android-developer-verification-adb) vaiheet 1 ja 2 – kertaluonteinen asetus).
1. Avaa selaimessasi **[AAPS-verkkoasennin](#web-installer)**.
1. Liitä puhelin USB-kaapelilla ja seuraa sivun ohjeita: yhdistä, valitse APK-tiedostosi ja asenna.

Kolme asiaa, jotka on hyvä tietää:

- Se toimii vain **Chromessa, Edgessä tai Operassa**. Firefox ja Safari eivät pysty viestimään USB-laitteiden kanssa.
- Vain yksi ohjelma kerrallaan voi käyttää puhelimen ADB-yhteyttä, joten **sulje Android Studio** (tai mikä tahansa muu ADB:tä käyttävä ohjelma) ennen yhdistämistä.
- Tällä tavalla yhdistetty verkkosivu saa puhelimesi täyden hallinnan. **Käytä vain yllä olevaa osoitetta** **AAPS**-dokumentaatiosta – älä koskaan hakukoneella löydettyä asennussivua. **AAPS**-verkkoasennin toimii kokonaan selaimessasi: APK-tiedostoasi ei lähetetä minnekään.

```{admonition} No computer? A second phone works too
:class: tip
Verkkoasennin toimii myös **toisen Android-puhelimen Chromesta** USB-C–USB-C-kaapelilla – joten vanhempi voi asentaa **AAPS**:n lapsen puhelimeen, vaikka kotona ei olisi tietokonetta.
```

(android-developer-verification-advanced-flow)=

### Vaihtoehto 3: ”Advanced flow” puhelimessa (tietokonetta ei tarvita)

Google tarjoaa kokeneille käyttäjille, jotka ymmärtävät vahvistamattomien sovellusten asentamisen riskit, varaväylän nimeltä **advanced flow**. Google alkoi tuoda sitä puhelimiin elokuussa 2026, ennen kuin vaatimus tulee voimaan, joten voit ottaa sen käyttöön jo nyt. Se on kertaluonteinen asetus itse puhelimessa, ja sen valmistuminen **kestää 24 tuntia**:

1. Ota käyttöön piilotetut kehittäjäasetukset (katso yllä olevan ADB-menetelmän vaihe 1) ja avaa sitten **Asetukset** > **Kehittäjäasetukset** > **Apps from unverified developers**.
1. Ota käyttöön **Allow apps from unverified developers**. Puhelin pyytää näytön lukitustasi varmistaakseen, että kyse on sinusta.
1. Puhelin kysyy, pyytääkö joku sinua ottamaan tämän asetuksen käyttöön, ja kertoo, että pankit, viranomaiset tai poliisi eivät koskaan pyytäisi sinua tekemään niin. Lue varoitus ja vahvista, ettei kukaan painosta tai ohjaa sinua (tämä on suoja huijareita vastaan).
1. **Käynnistä puhelin uudelleen.** Tämä aloittaa kertaluonteisen **24 tunnin odotusajan**.
1. Palaa 24 tunnin kuluttua kohtaan **Asetukset** > **Kehittäjäasetukset** > **Apps from unverified developers** viimeistelläksesi asetuksen.
1. Valitse, sallitaanko vahvistamattomat sovellukset **7 days** (7 päiväksi) vai **indefinitely** (toistaiseksi). Valitse **AAPS**:ää varten **indefinitely**, muuten seuraava päivityksesi estetään, kun 7 päivää on kulunut.

Tämän asetuksen jälkeen **AAPS**-APK:n asentaminen tai päivittäminen toimii kuten nykyään, mutta näkyviin tulee yksi lisävaroitus siitä, että sovellus on vahvistamattomalta kehittäjältä – napauta **Install anyway**.

Hyvä tietää:

- Voit poistaa **Kehittäjäasetukset** jälkeenpäin käytöstä: advanced flow pysyy käytössä. Google ei myöskään anna sovelluksille (kuten pankkisovelluksille) mitään keinoa havaita, että advanced flow on käytössä.
- Jos poistat advanced flow’n käytöstä, **AAPS**:n asentaminen **tai päivittäminen** estetään taas (asennettu **AAPS** toimii edelleen). Sinulla on 10 minuuttia aikaa ottaa se uudelleen käyttöön; sen jälkeen 24 tunnin odotusaika alkaa alusta.
- Puhelimen kellon muuttaminen ei lyhennä odotusaikaa, eikä ADB voi ohittaa sitä.
- Googlen mukaan valintasi seuraa Google-tiliäsi muihin laitteisiisi, joten uusi puhelin ei pitäisi tarkoittaa uutta 24 tunnin odotusta.
- Jos et löydä kehittäjäasetuksista kohtaa **Apps from unverified developers**, puhelimesi ei ole vielä saanut tätä ominaisuutta. Ominaisuus tulee järjestelmäkomponentin **Android Developer Verifier** mukana, ja Google jakelee sitä vähitellen Play Kaupan kautta. Voit nopeuttaa sitä avaamalla **Android Developer Verifier** -sivun Play Kaupassa.

```{note}
Google kuvaa tätä ensimmäiseksi versioksi ja saattaa vielä muuttaa näyttöjä ja vaiheita; tähän osioon lisätään kuvakaappaukset, kun lopullinen versio on saatavilla.
```

(android-developer-verification-limited-account)=

### Vaihtoehto 4: Rekisteröityminen Googlelle (maksuton limited distribution -tili)

Google tarjoaa harrastajille ja henkilökohtaiseen käyttöön **maksuttoman** kehittäjätilityypin nimeltä **limited distribution account** (rajoitetun jakelun tili). Se on ollut kaikkien käytettävissä elokuusta 2026 alkaen:

- **Ei henkilöllisyystodistusta** eikä **maksua** (toisin kuin maksullisessa kehittäjätilissä, jota ei tarvita **AAPS**:n henkilökohtaiseen käyttöön). Tarvitset kuitenkin Google-tilin, jossa on kaksivaiheinen vahvistus, Google-maksuprofiilin, jossa on virallinen nimesi ja osoitteesi, sekä yhteydenottoon käytettävän sähköpostiosoitteen.
- Rekisteröit sovelluksesi paketin nimen Googlen Android Developer Consolessa ja valtuutat puhelimet, joihin sen saa asentaa, enintään **20 laitetta**. Valtuutus tehdään puhelimen ja konsolin välisellä kättelyllä QR-koodin tai linkin avulla.
- Rekisteröinnin jälkeen tavallinen asennus (APK-tiedoston napauttaminen) toimii taas valtuutetuissa puhelimissa ilman ADB:tä ja ilman advanced flow’ta.
- Limited distribution -tilin voi myöhemmin päivittää täydeksi tiliksi, mutta ei toisin päin.

```{warning}
Google ei ole kertonut, miten rekisteröinti toimii, kun monet ihmiset rakentavat saman avoimen lähdekoodin sovelluksen: jokaisella itse rakennetulla **AAPS**:llä on sama paketin nimi (`info.nightscout.androidaps`) mutta eri allekirjoitusavain, ja Googlen FAQ:n mukaan muiden jo käyttämää paketin nimeä ei voi suoraan ottaa omaksi, vaan se vaatii lisätarkistuksen. Tällaisen tarkistuksen lopputulosta ei tiedetä, eikä maksullinen kehittäjätili (25 dollaria ja henkilöllisyystodistus) auta tässä: maksaminen poistaa vain 20 laitteen rajan, ei paketin nimen tarkistusta.

Tästä syystä vaiheittaisia ohjeita ei voi vielä kirjoittaa. Tämä osio täydennetään, kun rekisteröintiä on testattu **AAPS**:n kanssa. Sillä välin ADB, verkkoasennin ja yllä kuvattu advanced flow ovat luotettavia vaihtoehtoja.
```

## Mikä ei muutu

- **AAPS**:n rakentaminen itse millä tahansa kolmesta [rakennustavasta](BuildingAaps.md).
- GitHub-tilisi, build-repositoriosi (AAPS Builder) tai forkkisi sekä keystoresi.
- Asennettu **AAPS**-sovelluksesi, asetuksesi ja [tehtäväsi](CompletingTheObjectives.md).
- Puhelimet ilman Googlen palveluja sekä [ADB-asennukset](#android-developer-verification-adb) yleensä.

## Mistä saat apua

1. **Lue** Googlen [kehittäjävahvistuksen FAQ](https://developer.android.com/developer-verification/guides/faq), jos sinulla on kysyttävää itse vahvistuksesta.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md), jos asennus estetään.
3. Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, maasi ja tarkka ilmoitus, joka näkyy, kun asennus epäonnistuu.

```{toctree}
:hidden:

AAPS-verkkoasennin <WebInstaller.md>
```
