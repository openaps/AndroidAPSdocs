# SMS-komennot

```{contents} Table of contents
:depth: 2
```

Useimmat etäsäädöt (tilapäiset tavoitteet, hiilihydraatit, profiilin vaihdot ja pariksi yhdistämisen jälkeen myös bolukset) voi tehdä [**AAPSClient**-sovelluksella](../RemoteFeatures/RemoteMonitoring.md) Android-puhelimessa, jossa on internetyhteys, katso [Master ↔ Client -ohjaus](#client-master-control) (**AAPSClient**-sovelluksen iPhone-versio on kehitteillä, katso [AAPSClient-sovellus](AapsClient.md)). SMS-komennot ovat edelleen vaihtoehto, joka toimii ilman internetiä, ja ainoa etäohjauskeino, jos käytät seuraajana iPhonea eikä sinulla vielä ole **AAPSClient**-sovellusta.

**SMS-komennot ovat todella hyödyllisiä:**
1. Tavalliseen etäohjaukseen

2. Jos haluat antaa insuliinibolusta etänä ilman pariksi yhdistettyä **AAPSClient**-sovellusta

3. Alueilla, joilla internetyhteys on heikko: tekstiviestit menevät perille, mutta mobiilidata- tai internetyhteys on rajallinen. Tämä on erittäin hyödyllistä syrjäisillä seuduilla (esim. retkeillessä tai laskettelemassa).

4. Jos muu etäohjaustapasi (**AAPSClient**) ei tilapäisesti toimi

## Turvallisuus ensin

Jos otat **SMS-viestintä** -lisäosan käyttöön **AAPS**:ssä, muista, että puhelin, josta etäkomentoja annetaan, voidaan varastaa ja/tai joku muu voi käyttää sitä. Lukitse puhelimesi aina vähintään PIN-koodilla. Vahva salasana ja/tai biometrinen lukitus ovat erittäin suositeltavia. Varmista, että se on eri kuin APK:n pääsalasana (salasana, jota tarvitaan **AAPS**:n asetusten vientiin).

Lisäksi suosittelemme sallimaan SMS-komennoille [toisen puhelinnumeron](#SMSCommands-authorized-phone-numbers). Näin voit toisesta numerosta [poistaa](#SMSCommands-other) SMS-viestinnän käytöstä, jos pääasiallinen etäohjauspuhelimesi joutuu vääriin käsiin.

Boluskomentojen välinen vähimmäisviive on oletuksena 15 minuuttia laskettuna hetkestä, jolloin pumppu hyväksyy boluksen. Turvallisuussyistä sinun on lisättävä vähintään kaksi sallittua puhelinnumeroa, jotta voit muuttaa tämän lyhyemmäksi viiveeksi. Jos yrität antaa etäbolusta uudelleen 15 minuutin sisällä edellisestä boluksesta, saat vastauksen ”Etäbolus ei ole käytettävissä. Yritä myöhemmin uudelleen”

AAPS ilmoittaa sinulle myös tekstiviestillä, kun etäkomentosi, kuten bolus tai profiilin vaihto, on suoritettu. Suosittelemme asettamaan vahvistusviestit menemään vähintään kahteen eri puhelinnumeroon siltä varalta, että toinen vastaanottava puhelin varastetaan.

**Jos annat bolusta SMS-komennoilla, sinun on kirjattava hiilihydraatit erikseen (toinen tekstiviesti, AAPSClient...)!** Jos et tee niin, IOB on oikein mutta COB liian pieni, mikä voi johtaa siihen, että korjausbolusta ei anneta, koska **AAPS** olettaa, että aktiivista insuliinia on liikaa.

Arkaluonteisissa komennoissa on turvallisuuden lisäämiseksi käytettävä todennussovellusta, joka antaa aikaan perustuvan kertakäyttöisen salasanan.

Jos haluat estää omaisen puhelinta lähettämästä SMS-komentoja, käytä **AAPS**:n hätäpainiketta ”[Nollaa todennussovellukset](#sms-commands-authenticator-setup)” tai lähetä SMS-komento ”[SMS stop](#SMSCommands-other)”. Kun nollaat todennussovellukset, KAIKKI omaisten puhelimet lakkaavat kelpaamasta. Sinun on määritettävä ne uudelleen.

## SMS-komentojen käyttöönotto

```{contents} The overall process is as follows
:depth: 1
:local: true
```

(sms-commands-authenticator-setup)=
### Todennussovelluksen määritys

Kaksivaiheista tunnistautumista käytetään turvallisuuden parantamiseksi.

Lataa omaisen puhelimeen (App Storesta tai Google Playsta) todennussovellus ja asenna se. Suosittuja maksuttomia sovelluksia ovat:
  - [Authy](https://authy.com/download/)
  - Google Authenticator - [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) / [iOS](https://apps.apple.com/de/app/google-authenticator/id388497605)
  - [LastPass Authenticator](https://lastpass.com/auth/)
  - [FreeOTP Authenticator](https://freeotp.github.io/)

Nämä todennussovellukset tuottavat aikarajoitetun, kertakäyttöisen 6-numeroisen salasanan, samaan tapaan kuin mobiilipankissa tai verkkokaupassa. Voit käyttää muutakin todennussovellusta, kunhan se tukee RFC 6238 TOTP -tunnisteita. Microsoft Authenticator ei toimi.

### Tarkista puhelimen asetukset

Siirry puhelimessasi kohtaan **Sovellukset > AAPS > Luvat**. Varmista, että **SMS** ja **Phone** on sallittu.

![kuva](../images/remote_control_and_following/remote-control-08.png)

```{admonition} "App was denied access to SMS"
:class: tip
Android voi estää **SMS**-luvan sovelluksilta, joita ei ole asennettu sovelluskaupasta, kuten **AAPS**:ltä. Jos näet tämän viestin antaessasi **SMS**-luvan, avaa puhelimen **Asetukset > Sovellukset > AAPS**, napauta oikean yläkulman **⋮**-valikkoa ja valitse **Salli rajoitetut asetukset**. Anna sitten **SMS**-lupa uudelleen.
```

![Sovellukselta evättiin SMS-käyttöoikeus](../images/remote_control_and_following/sms_permission_restricted.png)

### Päivämäärän ja kellonajan synkronointi

Molempien puhelinten kellonajan on oltava synkronoitu. Paras tapa on asettaa aika automaattisesti verkosta. Aikaerot voivat aiheuttaa tunnistautumisongelmia.

Tarkista sekä **AAPS**-puhelimesta että omaisen puhelimesta, että päivämäärä ja kellonaika ovat synkronoituja. Tarkka tapa riippuu laitteestasi; voit joutua kokeilemaan eri asetuksia.

Esimerkki (Samsung S23): **Settings > General management > Date and time**: varmista, että **Automatic date and time** on valittuna.

Jotkin vaihtoehdot voivat olla harmaina, koska niiden muuttaminen vaatii perhetilin ylläpitäjän, jos puhelin on määritetty lapsen tiliksi. Omaisen tai vanhemman iPhonessa tämän päivämäärä- ja aika-asetuksen nimi on ”set automatically”. Jos et ole varma, oletko synkronoinut puhelimet, älä huoli: voit ottaa SMS-komennot käyttöön ja selvittää asian jälkikäteen, jos se näyttää aiheuttavan ongelmia (pyydä tarvittaessa apua).

### AAPS-asetukset

Kun puhelimen asetukset on tarkistettu, siirry itse **AAPS**-sovelluksessa kohtaan [**Kokoonpano** → **Viestintä**](../SettingUpAaps/ConfigBuilder.md) ja ota **SMS-viestintä** -lisäosa käyttöön.

Avaa **SMS-viestintä** -asetukset.

Ota käyttöön **Salli etäkomennot SMS-viesteillä**. Asetukset **Pakollinen lisä-PIN kertakäyttökoodin lopussa** ja **Todennussovelluksen määritys** tulevat näkyviin vasta, kun tämä on otettu käyttöön:

![SMS-viestinnän asetukset](../images/remote_control_and_following/sms_communicator_settings.png)

(SMSCommands-authorized-phone-numbers)=
#### Sallitut puhelinnumerot

Kirjoita omaisen puhelinnumero(t). Lisää maatunnus ja jätä puhelinnumeron ensimmäinen ”0” pois, kuten näissä esimerkeissä:
* Iso-Britannian puhelinnumero: +447976304596
* Yhdysvaltain puhelinnumero: +11234567890
* Ranskan puhelinnumero:  +33612344567
* _jne._

Huomaa, että numeron edessä olevaa ”+”-merkkiä saatetaan tarvita tai olla tarvitsematta sijainnistasi riippuen. Selvitä tämä lähettämällä testiviesti: vastaanotettu muoto näkyy **SMS-viestintä** -lisäosan näkymässä (**Kokoonpano** → **Viestintä** → **SMS-viestintä** → **Avaa lisäosa**).

Jos lisäät useamman puhelinnumeron, erota ne puolipisteillä **ILMAN välilyöntiä numeroiden välissä** (tämä on ratkaisevan tärkeää!). Valitse **OK**:

![Sallitut puhelinnumerot](../images/remote_control_and_following/sms_allowed_numbers.png)

#### Etäboluksen vähimmäisväli

- Voit määrittää SMS:llä annettujen kahden boluksen välisen vähimmäisviiveen (minuutteina).
- Turvallisuussyistä sinun on lisättävä vähintään kaksi sallittua puhelinnumeroa, jotta voit muuttaa tätä arvoa.

#### Pakollinen lisä-PIN kertakäyttökoodin lopussa

Turvallisuussyistä vastauskoodin perään on lisättävä PIN-koodi. Valitse PIN-koodi, jota sinä (ja muut omaiset) käytätte todennussovelluksen koodin lopussa SMS-komentoa lähetettäessä.

PIN-koodin vaatimukset:

* vähintään 6 numeroa
* vain numeroita

Turvallisempaa PIN-koodia varten älä käytä samaa numeroa monta kertaa (_esim._ 111111) tai numerosarjaa (_esim._ 123456).

![Pakollinen lisä-PIN kertakäyttökoodin lopussa](../images/remote_control_and_following/sms_pin.png)

#### Todennussovelluksen määritys

* Napauta **Todennussovelluksen määritys** ja noudata näytön vaiheittaisia ohjeita.
* Avaa asentamasi todennussovellus _omaisen puhelimessa_, luo uusi yhteys ja
* Skannaa omaisen puhelimella QR-koodi, joka näkyy kohdan **Skannaa koodi AAPS:n OTP-koodien määrittämiseksi** alla.

![Todennussovelluksen määritys QR-koodilla](../images/remote_control_and_following/sms_authenticator_setup.png)

* Kirjoita kohdan **Testaa kertakäyttöistä salasanaa** alla kenttään **Tarkistettava koodi** omaisen puhelimen todennussovelluksen kertakäyttökoodi ja sen perään PIN-koodisi:

Esimerkki:
* Todennussovelluksen koodi on 457051
* Pakollinen PIN-koodisi on 2401
* Tarkistettava koodi: 4570512401

Jos syöte on oikein, punainen teksti ”VÄÄRÄ PIN” muuttuu automaattisesti vihreäksi ”OK”-tekstiksi. **Painettavaa painiketta ei ole!** Prosessi on nyt valmis, koodin kirjoittamisen jälkeen ei tarvitse painaa mitään ”OK”-painiketta:

![Testaa kertakäyttöistä salasanaa ja Nollaa todennussovellukset](../images/remote_control_and_following/sms_authenticator_test.png)

SMS-komentojen pitäisi nyt olla käyttövalmiita.

Käytä **Todennussovelluksen määritys** -näkymän alareunan **Nollaa todennussovellukset** -painiketta, jos haluat poistaa määritetyt todennussovellukset. (Kun nollaat todennussovellukset, KAIKKI jo määritetyt todennussovellukset lakkaavat kelpaamasta. Sinun on määritettävä ne uudelleen.)

## SMS-komentojen käyttö

### Ensimmäiset askeleet SMS-komentojen kanssa

1)  Tarkista, että kaikki on määritetty oikein: testaa yhteys lähettämällä omaisen puhelimesta **AAPS**-puhelimeen tekstiviesti ”bg”. Saat vastauksen, joka muistuttaa tässä näkyvää:

![kuva](../images/remote_control_and_following/remote-control-06.png)

Jos et saa vastausta, katso alla oleva [vianmääritys](#SMSCommands-troubleshooting)-osio.

2)  Kokeile nyt SMS-komentoa, joka vaatii todennussovelluksen, _esim._ ”target hypo”. Omaisen puhelin saa vastausviestin, jossa sinua pyydetään kirjoittamaan todennussovelluksen **kuusinumeroinen salasana** ja sen perään lisäksi salainen **PIN**-koodi, jonka vain omaiset/seuraajat tietävät (yhteensä kahdentoista numeron jono, jos PIN-koodissasi on 6 numeroa).

Kun lähetät SMS-komennon ensimmäistä kertaa, kokeile sitä **AAPS**-puhelimen lähellä, jotta näet, miten se toimii:

![kuva](../images/remote_control_and_following/remote-control-16.png)

Omaisen puhelin saa **AAPS**:ltä vastausviestin, joka vahvistaa, onko etä-SMS-komento suoritettu onnistuneesti.

Jos komento onnistuu, saat sen vahvistavan vastauksen. Jos tulee ongelma, saat virheilmoituksen. Yleisiä virheitä on kuvattu alla kohdassa [vianmääritys](#SMSCommands-troubleshooting).

**Vinkki**: Jos tekstiviestejä lähetetään paljon, voi olla hyödyllistä, että puhelinliittymässä (jokaisessa käytettävässä puhelimessa) on rajattomat tekstiviestit.

### Ateriabolusten antaminen SMS-komennoilla

Insuliinin etäbolus voidaan antaa **SMS-komennoilla** tai pariksi yhdistetyllä **AAPSClient**-sovelluksella (katso [Master ↔ Client -ohjaus](#client-master-control)); Nightscout-verkkosivun kautta sitä ei voi antaa. Hiilihydraatit voi ilmoittaa myös SMS:llä tai **AAPSClient**-sovelluksella. SMS:llä ei voi lähettää sekä hiilihydraatti- että insuliinikomentoa samassa tekstiviestissä. Komennot on lähetettävä erikseen seuraavasti:

1)  Lähetä insuliinibolus (_esim._”bolus 2” antaa 2 yksikön boluksen) SMS-komennolla; tämä vastaa **AAPS**:n kohtaa **Hoidot** → **Insuliini**. 2)  Lähetä hiilihydraatit (_esim._ ”carbs 20” ilmoittaa 20 g hiilihydraatteja). Tämä vastaa **AAPS**:n kohtaa **Hoidot** → **Hiilihydraatit**.

Hypoglykemioiden välttämiseksi on hyvä aloittaa varovasti ja antaa bolukseksi **vähemmän insuliinia** kuin hiilihydraattisuhteesi mukaan tarvittaisiin, koska et ota huomioon nykyistä glukoositasoa tai glukoositrendiä.

**Komentojen lähetysjärjestyksellä on merkitystä**. Jos ilmoitat suuren hiilihydraattimäärän millä tahansa tavalla ja SMB on käytössä, **AAPS** voi heti antaa osan insuliinista bolukseksi. Jos siis yrität lähettää insuliiniboluksen hiilihydraattien ilmoittamisen _jälkeen_, voit joutua turhauttavaan odotukseen ja saada ”bolus in progress” -viestin, ja sinun on sitten tarkistettava, mitä on annettu SMB:nä. Tai jos et huomaa, että SMB:tä annetaan, ja oma myöhempi boluksesi myös onnistuu, aterialle voidaan antaa kaiken kaikkiaan liikaa insuliinia. Kun annat ateriaboluksia etänä, lähetä siksi aina insuliinibolus _ennen_ hiilihydraattien ilmoittamista. Halutessasi voit yhdistää **AAPSClient**-sovelluksen ja SMS-komennot: pariksi yhdistetyssä **AAPSClient**-sovelluksessa kirjatut hiilihydraatit eivät tarvitse tunnistuskoodia, joten ne ovat nopeampia kuin SMS-komennot. Nightscout-verkkosivulla kirjattuja hiilihydraatteja tai muita hoitoja **ei** oteta käyttöön, kun client-ohjaus on päällä; **AAPS** on silloin [kovennetussa tilassa](#client-master-control-hardened-mode).

(SMSCommands-commands)=
## Komennot

```{contents} List of command groups
:depth: 1
:local: true
```

Komennot on lähetettävä englanniksi. Vastaus tulee omalla kielelläsi, jos vastausteksti on jo [käännetty](#translations-translate-strings-for-AAPS-app). Komennoissa kirjainkoolla ei ole väliä: voit käyttää pieniä tai isoja kirjaimia.

![SMS-komentojen esimerkki](../images/remote_control_and_following/SMSCommands.png)

Alla olevat **SMS-komentotaulukot** näyttävät kaikki mahdolliset SMS-komennot. _Esimerkkiarvot_ on annettu ymmärtämisen helpottamiseksi. Komennoilla on sama mahdollisten arvojen alue (tavoitteet, profiilin prosenttiosuus jne.) kuin itse **AAPS**-sovelluksessa.

(authentication-or-not)=
### Tunnistautuminen vai ei?

Jotkin SMS-komennot antavat vastauksen heti, ja jotkin vaativat vahvan **tunnistautumisen** todennussovelluksella. Yksinkertainen kysely, kuten ”**VS**” (joka pyytää nykyisen glukoosiarvon), on nopea kirjoittaa, ei vaadi tunnistautumista ja palauttaa alla näkyvät **AAPS**:n tilatiedot:

![kuva](../images/remote_control_and_following/remote-control-06.png)

Komennot, jotka vaativat enemmän turvallisuutta, edellyttävät koodin kirjoittamista, esimerkiksi:

![SMS tunnistettu](../images/remote_control_and_following/remote-control-07.png)

Alla olevien taulukoiden *Auth*-sarake (tunnistautuminen) kertoo, vaatiiko komento tällaisen vahvan tunnistautumisen.

### CGM-tiedot

| Komento    | Auth  | Toiminto ja *vastaus*                                                                                                                                                                                                             |
| ---------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BG         | Ei    | Palauttaa: viimeisin VS, muutos (delta), IOB (bolus ja basaali), COB<br/>*Last BG: 5.6 4min ago, Delta: -0,2 mmol, IOB: 0.20U (Bolus: 0.10U Basal: 0.10U)*                                                                  |
| CAL 5.6/90 | Kyllä | Kalibroi CGM:n arvolla 5.6/90<br/>(käytä glukoosiyksikkösi mukaista arvoa)<br/>Toimii vain, jos se on määritetty oikein **AAPS**:ssä.<br/>*Kalibrointi lähetetty. Vastaanotto on otettava käyttöön xDrip+:ssa.* |

### Pumppu

| Komento              | Auth  | Toiminto ja *vastaus*                                                                                |
| -------------------- | ----- | ---------------------------------------------------------------------------------------------------- |
| PUMPPU               | Ei    | LastConn: 1 min ago<br/>Temp: 0.00U/h @11:38 5/30min<br/>IOB: 0.5U Reserv: 34U Batt: 100 |
| PUMP DISCONNECT *30* | Kyllä | Irrottaa pumpun *30* minuutiksi                                                                      |
| PUMP CONNECT         | Kyllä | Pumppu yhdistetty uudelleen                                                                          |

### Basaali

| Komento           | Auth  | Toiminto ja *vastaus*                              |
| ----------------- | ----- | -------------------------------------------------- |
| BASAL 0.3         | Kyllä | Aloittaa tilapäisen basaalin 0,3 U/h 30 minuutiksi |
| BASAL 0.3 20      | Kyllä | Aloittaa tilapäisen basaalin 0,3 U/h 20 minuutiksi |
| BASAL 30%         | Kyllä | Aloittaa tilapäisen basaalin 30 % 30 minuutiksi    |
| BASAL 30% 50      | Kyllä | Aloittaa tilapäisen basaalin 30 % 50 minuutiksi    |
| BASAL STOP/CANCEL | Kyllä | Lopettaa tilapäisen basaalin                       |

Jotkin pumput hyväksyvät tilapäisen basaalin vain prosentteina, toiset vain yksikköinä U/h. Jos käytät toista muotoa, **AAPS** vastaa *”Tämä pumppu hyväksyy tilapäisen basaalin vain prosentteina, ei U/h-arvona.”* (tai päinvastoin) eikä aseta mitään. Keston on oltava pumppusi tilapäisen basaalin kestoaskeleen monikerta.


### Loop

| Komento           | Auth  | Toiminto ja *vastaus*                                                                                                                                                                                                                                                                        |
| ----------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LOOP STATUS       | Ei    | Vastaus riippuu todellisesta tilasta:<br/> - *Loop ei ole käytössä*, jos loop on pois käytöstä<br/> - *Loop on käytössä*, jos loop on closed, open tai LGS<br/> - *Pumppu irrotettu*, jos pumppu on irrotettu<br/> - *Keskeytetty (10 min)*, jos loop on keskeytetty |
| LOOP STOP/DISABLE | Kyllä | Pumppu palaa ohjelmoituun basaalitasoon.<br/>*Loop on poistettu käytöstä*                                                                                                                                                                                                              |
| LOOP SUSPEND 20   | Kyllä | *Loop keskeytetty*                                                                                                                                                                                                                                                                           |
| LOOP RESUME       | Kyllä | *Loopia jatkettu*                                                                                                                                                                                                                                                                            |
| LOOP CLOSED       | Kyllä | *Nykyinen käyttötila: Closed Loop*                                                                                                                                                                                                                                                           |
| LOOP LGS          | Kyllä | *Nykyinen käyttötila: Low Glucose Suspend*                                                                                                                                                                                                                                                   |

### Bolus

Etäbolus ei ole sallittu 15 minuuttiin (tätä arvoa voi muuttaa vain, jos on lisätty 2 puhelinnumeroa) edellisen boluskomennon tai etäkomennon jälkeen! Tällöin vastaus olisi *Etäbolus ei ole käytettävissä. Yritä myöhemmin uudelleen.* Tämä vastaus lähetetään myös, kun pumppu antaa parhaillaan bolusta.

| Komento              | Auth  | Toiminto ja *vastaus*                                                                                                                                                         |
| -------------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BOLUS 1.2            | Kyllä |                                                                                                                                                                               |
| BOLUS 0.60 MEAL      | Kyllä | Antaa määritetyn 0,60 U:n boluksen<br/>**ja** asettaa [Ateria pian -tilapäisen tavoitteen](#TempTargets-eating-soon-temp-target)                                        |
| CARBS 5              | Kyllä | Kirjaa 5 g ilman bolusta                                                                                                                                                      |
| CARBS 5 17:35/5:35PM | Kyllä | Kirjaa 5 g klo 17:35.<br/>Hyväksytty aikamuoto riippuu<br/> puhelimen aika-asetuksesta (12 h/24 h).                                                               |
| EXTENDED 2 120       | Kyllä | Aloittaa jatketun boluksen 2 U 120 minuutiksi.<br/>Vain [yhteensopivilla pumpuilla](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only). |
| EXTENDED STOP/CANCEL | Kyllä | Lopettaa jatketun boluksen                                                                                                                                                    |

### Profiili

| Komento        | Auth  | Toiminto ja *vastaus*                                                                                                                     |
| -------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| PROFILE STATUS | Ei    | Nykyinen profiili ja prosenttiosuus                                                                                                       |
| PROFILE LIST   | Ei    | **AAPS**:n nykyinen profiililuettelo, esim.:<br/>1. Profile1<br/> 2. Profile2                                                 |
| PROFILE 1      | Kyllä | Vaihtaa luettelon profiiliin 1.<br/>Käytä numeroita, jotka **PROFILE LIST** palauttaa,<br/>älä profiilien tallennettuja nimiä |
| PROFILE 2 30   | Kyllä | Vaihtaa profiiliin Profile2 30 %                                                                                                          |

Prosenttiosuuden on oltava 30–250 %, kuten sovelluksessa. Tämän alueen ulkopuolinen arvo hylätään ennen kuin sinulta kysytään tunnistuskoodia.

### Tilapäiset tavoitteet

| Komento                   | Auth  | Toiminto ja *vastaus*                            |
| ------------------------- | ----- | ------------------------------------------------ |
| TARGET MEAL/ACTIVITY/HYPO | Kyllä | Asettaa tilapäisen tavoitteen MEAL/ACTIVITY/HYPO |
| TARGET STOP/CANCEL        | Kyllä | Peruu tilapäisen tavoitteen                      |


(SMSCommands-other)=
### Muut

| Komento          | Auth  | Toiminto ja *vastaus*                                                                                                                                                                                                                                                               |
| ---------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RESTART          | Kyllä | Käynnistää AAPS:n uudelleen. Hyödyllinen, jos sinulla on ongelmia, jotka yleensä korjaantuvat uudelleenkäynnistyksellä.                                                                                                                                                             |
| SMS DISABLE/STOP | Kyllä | SMS-etäpalvelun poistamiseksi käytöstä vastaa koodilla.<br/>Muista, että voit ottaa sen uudelleen käyttöön<br/>vain suoraan **AAPS**-pääpuhelimesta.                                                                                                                    |
| HELP             | Ei    | Palauttaa kaikki kyseltävissä olevat toiminnot:<br/>BG, LOOP, PUMP, BASAL, BOLUS, EXTENDED, CAL, PROFILE, TARGET, SMS, CARBS, HELP, RESTART<br/>Lähetä lisäksi komento ***HELP ***FUNCTION******, niin saat luettelon<br/>kaikista kyseisen osion vaihtoehdoista. |
| HELP BOLUS       |       | *BOLUS 1.2<br/>BOLUS 1.2 MEAL*                                                                                                                                                                                                                                                |

(SMSCommands-troubleshooting)=
## Vianmääritys ja UKK

```{contents} List of questions and issues
:depth: 1
:local: true
```

### Mitä SMS-komennoilla _ei_ voi tehdä?

1)  **Et voi asettaa _tilapäistä_ profiilin vaihtoa** (esimerkiksi profiilia ”profile exercise” 60 minuutiksi), mutta voit vaihtaa pysyvästi profiiliin ”profile exercise”. Tilapäiset profiilin vaihdot voi sen sijaan asettaa **AAPSClient**-sovelluksella.

2)  **Et voi perua automaatioita** etkä **asettaa itse määriteltyjä tavoitteita**, mutta on olemassa likimääräisiä ratkaisuja: Kuvitellaan esimerkiksi, että tavallinen profiilin tavoite on 5,5. Olet asettanut AAPS:ään automaation, joka asettaa aina korkean tavoitteen 7,0 klo 14.30–15.30 koulun liikuntatunnin vuoksi, ja automaation ehtona on, että ”tilapäistä tavoitetta ei ole”. Tällä viikolla sinulle kerrotaan lyhyellä varoitusajalla, että liikuntatunti on peruttu ja sen tilalla on pizzansyöntihetki, mutta lapsesi on jo koulussa **AAPS**-puhelimen kanssa. Jos automaatio käynnistää korkean tilapäisen tavoitteen 7,0 ja perut sen (**AAPS**-puhelimessa tai etänä), automaation ehdot täyttyvät edelleen ja **AAPS** yksinkertaisesti asettaa korkean tavoitteen uudelleen minuutin kuluttua.

**Jos pääsisit käsiksi AAPS-puhelimeen**, voisit poistaa automaation käytöstä tai muokata sitä, tai jos et halua tehdä niin, voisit yksinkertaisesti asettaa uuden tilapäisen tavoitteen 5,6 60 minuutiksi painamalla päänäkymän tavoitetta tai valitsemalla **Hallinta** → **Tilapäinen tavoite**. Tämä estäisi automaatiota asettamasta korkeaa tavoitetta 7,0.

**Jos et pääse käsiksi AAPS-puhelimeen**, SMS-komennoilla voi tehdä likimääräisen korjauksen: esimerkiksi komennolla ”target meal” voit asettaa tavoitteeksi 5,0 45 minuutiksi (muut oletustavoitteet ovat 8,0 liikunnalle tai hypolle, katso taulukko). SMS-komennoilla et kuitenkaan voi määrittää _tiettyä_ tavoitearvoa (esimerkiksi 5,6 60 minuutiksi); siihen tarvitset **AAPSClient**-sovelluksen.

### Mitä tapahtuu, jos muutan mieleni juuri lähettämäni komennon suhteen?

**AAPS** toteuttaa vain viimeisimmän komennon. Jos siis kirjoitat ”bolus 1.5” ja lähetät sitten tunnistautumatta uuden komennon ”bolus 1”, se ohittaa aiemman 1.5-komennon. **AAPS** lähettää omaisen puhelimeen aina vastauksen, joka vahvistaa SMS-komennon ennen kuin sinua pyydetään kirjoittamaan tunnistuskoodi, sekä vastauksen toiminnon jälkeen.

### Miksi en saanut vastausta SMS-komentoon?

Syy voi olla jokin seuraavista:

1)  Viesti ei ole mennyt perille puhelimeen (verkko-ongelmat). 2)  **AAPS** käsittelee pyyntöä vielä (_esim._ bolus, jonka antaminen voi kestää jonkin aikaa annostelunopeudesta riippuen). 3)  **AAPS**-puhelimella ei ole hyvää Bluetooth-yhteyttä pumppuun komennon saapuessa, ja komento on epäonnistunut (tästä tulee yleensä hälytys **AAPS**-puhelimeen).

### SMS-komentoihin ei tule mitään vastausta

Kokeile poistaa omaisen puhelimesta ja/tai **AAPS**-puhelimesta käytöstä seuraavat asetukset:
* **Send as chat message** ![Poista SMS chat-viestinä käytöstä](../images/remote_control_and_following/SMSdisableChat.png)
* Jos käytät Android Messages- tai Google Messages -sovellusta, poista RCS-viestit käytöstä:
  - avaa kyseinen tekstiviestiketju Messages-sovelluksessa
  - Valitse oikean yläkulman valikko (kolme pistettä)
  - valitse ”Details”
  - Ota käyttöön ”Only send SMS and MMS messages” ![Poista RCS chat-viestinä käytöstä](../images/remote_control_and_following/SMSdisableRCS.png)

### Virheet komentojen suorittamisessa

Komento voi epäonnistua useasta syystä:

* SMS-komentojen käyttöönotto on keskeneräinen tai virheellinen
* Lähetit komennon väärässä muodossa (esim. ”disconnect pump 45” eikä ”pump disconnect 45”)
* Käytit väärää tai vanhentunutta todennussovelluksen koodia (yleensä kannattaa odottaa muutama sekunti uutta koodia, jos nykyinen on vanhenemassa)
* Koodi ja PIN olivat oikein, mutta tekstiviestin lähtö tai saapuminen viivästyi, joten **AAPS** laski todennussovelluksen koodin vanhentuneen
* **AAPS**-puhelin on pumpun kantaman ulkopuolella tai ei saa yhteyttä pumppuun
* Järjestelmä antaa jo bolusta

Yleisiä virheitä on alla olevissa esimerkeissä:

![kuva](../images/remote_control_and_following/remote-control-17.png)

### Miten voin pysäyttää komennon, kun se on jo tunnistettu?

Et voi. Voit kuitenkin perua SMS:llä lähetetyn boluksen itse **AAPS**-puhelimessa yksinkertaisesti perumalla sen bolusikkunassa, jos ehdit nopeasti. Monet SMS-komennot (paitsi bolukset ja hiilihydraattien ilmoitukset) voi helposti perua, tai virheen sattuessa voi tehdä toimia ei-toivottujen vaikutusten lieventämiseksi.

Myös bolus- ja hiilihydraattivirheiden kohdalla voit yhä toimia. Jos olet esimerkiksi ilmoittanut 20 g hiilihydraatteja, mutta lapsesi syö vain 10 g, etkä sinä (tai paikalla oleva omainen) pysty poistamaan hoitoa suoraan **AAPS**-puhelimesta, voit asettaa korkean tilapäisen tavoitteen tai pienennetyn profiilin, jotta **AAPS** toimii vähemmän aggressiivisesti.

### Useita tekstiviestejä

Jos saat saman viestin toistuvasti (_esim._ profiilin vaihto), olet ehkä vahingossa luonut silmukan muiden sovellusten kanssa. Se voi olla esimerkiksi xDrip. Varmista siinä tapauksessa, että xDrip (tai mikään muu sovellus) ei lähetä hoitoja Nightscoutiin.

Jos toinen sovellus on asennettu useaan puhelimeen, poista lähetys käytöstä kaikista.

(sms-commands-too-many-messages)=
### Saan aivan liikaa tekstiviestejä SMS-komennoista. Voinko vähentää niiden määrää tai lopettaa ne?

SMS-komentojen käyttö voi tuottaa paljon automaattisia viestejä **AAPS**-puhelimesta omaisen puhelimeen. Saat myös viestejä, esimerkiksi ”Pumpun basaaliprofiili päivitetty”, jos **AAPS**:ssä on automaatioita. Jos tekstiviestejä lähetetään paljon, voi olla hyödyllistä, että **AAPS**-puhelimen liittymässä (ja jokaisessa käytettävässä omaisen puhelimessa) on rajattomat tekstiviestit, ja että tekstiviestien ilmoitukset, hälytykset ja värinät poistetaan käytöstä kaikista puhelimista. SMS-komentoja ei voi käyttää niin, ettei näitä päivityksiä tulisi. Siksi voit haluta lapsesi kanssa (jos hän on tarpeeksi vanha) suoraan viestimiseen jonkin muun tavan kuin tekstiviestit. **AAPS**-käyttäjien omaisten yleisesti käyttämiä muita viestisovelluksia ovat WhatsApp, LINE, Telegram ja Facebook Messenger.

”Pumpun basaaliprofiili päivitetty” -tekstiviestin voi poistaa käytöstä, kun profiilin muutos on tullut Nightscoutista. Luo tätä varten AAPS-hakemistosi `extra`-kansioon tiedosto, jonka nimi on **täsmälleen** `do_not_send_sms_on_profile_change`.
