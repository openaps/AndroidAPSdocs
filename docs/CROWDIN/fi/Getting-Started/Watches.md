(smartwatches-and-aaps)=
# Älykellot ja AAPS

Erilaisilla älykelloilla voi näyttää osan **AAPS**:n tiedoista tai tehdä etätoimintoja.

Älykellolla voi ohjata **AAPS**:ää (pumppua ja sensoria) suoraan, kun käytössä on täysi Android-kello (jota pidetään ikään kuin pienenä [älypuhelimena](./Phones.md)).

Joillakin älykelloilla voi syöttää hoitoja tai tehdä muutakin, mutta itse puhelin hallitsee edelleen **AAPS**:ää.

Yhä useampi käyttää älykelloa **AAPS**:n kanssa: _sekä_ diabetesta sairastavat aikuiset että diabetesta sairastavien lasten vanhemmat ja omaiset.

## Älykellojen yleiset edut **AAPS**:n kanssa


Älykelloja voi mallista riippuen käyttää **AAPS**:n kanssa monella eri tavalla. Niillä voi ohjata **AAPS**:ää kokonaan tai osittain tai vain tarkistaa etänä glukoosiarvot, aktiivisen insuliinin (IOB) ja muita arvoja.

Älykellon yhdistäminen **AAPS**:ään voi olla hyödyllistä monissa tilanteissa, esimerkiksi autolla tai (moottori)pyörällä ajaessa ja liikunnan aikana. Joidenkin mielestä kellon vilkaiseminen (kokouksessa, juhlissa, ruokapöydässä jne.) on huomaamattomampaa kuin puhelimen katsominen. Turvallisuuden kannalta älykello voi olla hyödyllinen myös liikkeellä ollessa: käyttäjä voi pitää **AAPS**-puhelimensa piilossa (esimerkiksi laukussa) ja käyttää silti älykelloa etäohjaukseen.

## Erityiset edut **AAPS**:ää käyttäville vanhemmille/omaisille

Lapsen kohdalla - jos lapsen **AAPS**-puhelin on lähellä - omainen voi älykellolla seurata tai tehdä muutoksia ilman, että hänen tarvitsee käyttää **AAPS**-puhelinta. Tästä voi olla hyötyä esimerkiksi, jos **AAPS**-puhelin on piilossa pumppuvyössä.

Älykelloa voi käyttää joko PUHELINPOHJAISTEN etäohjaus- tai [pelkän seurannan](../RemoteFeatures/FollowingOnly.md) vaihtoehtojen _lisänä_ tai _vaihtoehtona_ niille.

Lisäksi toisin kuin vanhempien/omaisten seuraajapuhelimet (jotka tarvitsevat matkapuhelinverkon tai Wi-Fi-yhteyden), Bluetoothilla yhdistetyt älykellot voivat olla hyödyllisiä syrjäisissä paikoissa, kuten luolassa, veneessä tai vuoren rinteellä. Jos molemmat laitteet (**AAPS**-puhelin ja älykello) ovat samassa Wi-Fi-verkossa, ne voivat käyttää myös Wi-Fi-yhteyttä.

## Älykellon ja AAPS:n yhteistoiminnan eri tyypit

Älykelloja käytetään tällä hetkellä **AAPS**:n kanssa viidellä päätavalla. Ne on esitetty alla olevassa taulukossa: 

| Kellon kokoonpano       | Ominaisuudet                                      | Vaatimukset                                                                                                                                                                                                                                                                                                                            |
| ----------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Itsenäinen (standalone) | AAPS ilman puhelinta                              | Täysi Android-älykello (tarkista Androidin vähimmäisversio)</br> Asennettuna **app-fullRelease**                                                                                                                                                                                                                                       |
| Täysi etäohjaus         | Useimmat AAPS:n toiminnot                         | Android **Wear OS** -kello (tarkista Android/API)</br>Asennettuna **wear-fullRelease**                                                                                                                                                                                                                                                 |
| Etäohjaus               | AAPSClientin toiminnot                            | Android **Wear OS** -kello (tarkista Android/API)</br>Asennettuna **[wear-aapsclientRelease](https://github.com/nightscout/AndroidAPS/releases)**                                                                                                                                                                                      |
| Etäohjaus               | Osa AAPSClientin toiminnoista                     | Garmin-kellot</br>(vain vanhemmat Samsung Tizen- ja Fitbit-kokoonpanot, ei suositella)</br>Katso alla.                                                                                                                                                                                                                                 |
| Näyttö                  | Glukoosi, trendi, IOB, COB, loopin ja pumpun tila | Monet älykellot **AAPS**-puhelimessa olevan oheissovelluksen kautta, joka saa tiedot [Ulkoiset kumppanisovellukset](#watches-external-companion-apps) -lähetyksestä: [WatchDrip+](https://bigdigital.home.blog/) (Xiaomi, Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (Wear OS), G-Watch</br>Katso alla. |

## Ennen kuin ostat älykellon…

Ostamasi älykellomalli riippuu toiminnoista, joita haluat. [Puhelimet-sivulla](#Phones-list-of-tested-phones) voi olla hyödyllistä tietoa, mukaan lukien testattujen puhelinten luettelo, jossa on myös joitakin älykelloja.

Suosittuja kellomerkkejä ovat Samsung Galaxy, Garmin, Fossil ja Mi band. Yllä olevassa taulukossa esitetyt vaihtoehdot selitetään tarkemmin alla, jotta voit päättää, mikä älykello sopii tilanteeseesi.

Jos yhdistät älykellon puhelimessa olevaan **AAPS**:ään tarkoituksena käyttää **AAPS**:ää etänä, sinun on myös selvitettävä, ovatko laitteet yhteensopivia keskenään, erityisesti jos puhelimesi on vanhempi tai harvinainen.

Jos haluat yleensä vain seurata glukoosiarvoja etkä käyttää **AAPS**:ää, voit valita laajemmasta joukosta edullisia ja yksinkertaisempia kelloja.

Paras tapa valita älykello on hakea ”watch”-julkaisuja **AAPS**:n Discord- tai Facebook-ryhmistä. Lue muiden kokemuksia ja kysy tarkempia kysymyksiä, jos vanhemmista julkaisuista ei löydy vastausta.

## Täysi Android

Kuulostaa houkuttelevalta vaihtoehdolta, eikö? Tällä hetkellä kuitenkin vain muutama innokas kokeilee **AAPS**:ää itsenäisellä kellolla. Älykelloja, joissa on järkevä käyttöliittymä ja jotka toimivat hyvin myös itsenäisessä **AAPS**-käytössä CGM-sovelluksesi kanssa, on rajallisesti. Suosittuja malleja ovat LEMFO LEM 15 Pro ja 16. Kelloon on asennettava **AAPS**:n ”full”-apk (apk, joka yleensä asennetaan älypuhelimeen) eikä **AAPS**:n ”wear”-apk.

Vaikka ei ole selkeää määritelmää, josta tietäisi, toimiiko kello hyvin itsenäisessä **AAPS**-käytössä, seuraavat ominaisuudet auttavat:

1)  Android 12 tai uudempi. 2)  Kellotaulun saa pois ”neliö”-tilasta, jolloin teksti on suurempaa ja helpompi lukea. 3)  Erittäin hyvä akunkesto. 4)  Hyvä Bluetooth-kantama.

Suurin osa itsenäisten **AAPS**-kellojen turhautumisista johtuu pienen näytön käyttämisestä ja siitä, että AAPS:n full-sovelluksen nykyistä käyttöliittymää ei ole suunniteltu kellolle. Pienen näytön vuoksi saatat haluta käyttää kosketuskynää **AAPS**-asetusten muokkaamiseen kellossa, eivätkä kaikki AAPS:n painikkeet välttämättä näy kellon näytöllä.

Lisähaasteena on, että riittävää akunkestoa on vaikea saada, ja kellot, joissa on riittävä akku, ovat usein kookkaita ja paksuja. Käyttäjät raportoivat ongelmia: kamppailu käyttöjärjestelmän ja virransäästöasetusten kanssa, vaikeudet käynnistää sensoreita kellossa, heikko Bluetooth-kantama (yhteyden ylläpitoon sekä sensoriin että pumppuun) ja kyseenalainen vesitiiviys. Esimerkkejä on alla olevissa kuvissa.

![kuva](../images/watches/watch_standalone_aaps_and_xdrip.png)

Jos olet kiinnostunut itsenäisen kellon käyttöönotosta, lue lisätietoja julkaisuista ja kommenteista **AAPS**:n Facebook-ryhmässä (hyviä hakusanoja ovat ”standalone” ja ”Lemfo”) ja Discordissa.

## Wear OS

**AAPS**:n koodissa on sovelluslaajennus, jonka voi asentaa [**Wear OS** -älykelloihin](https://wearos.google.com/#oem-carousel).

![Kokoonpano > Viestintä, Wear käytössä](../images/v4/Configuration/configuration_communication_wear.png)

Varmista, että älykellosi täyttää **AAPS**:n [vaatimukset](#maintenance-android-version-aaps-version).

### Mikä _on_ Wear OS?

Kolme ensimmäistä älykellovaihtoehtoa edellyttävät, että älykellossa on **Wear OS**.

**Wear OS** on käyttöjärjestelmä, joka toimii joissakin nykyaikaisissa Android-älykelloissa. Jos älykellon kuvauksessa mainitaan vain _yhteensopivuus_ Androidin ja iOS:n kanssa, se ei tarkoita, että kellossa on Wear OS. Siinä voi olla jokin muu valmistajakohtainen käyttöjärjestelmä, joka ei ole yhteensopiva **AAPS**:n kanssa. Jotta älykellolla voi asentaa ja käyttää mitä tahansa **AAPS**- tai **AAPSClient**-versiota, kellossa on oltava **Wear OS 3.0, 3.2 tai 3.5** (Android 11, API-taso 30) **tai uudempi**. Jokainen Wear OS -versio perustuu tiettyyn Android-versioon: **Wear OS 3** on Android 11 (API-taso 30), **Wear OS 4** on Android 13 (API-taso 33), **Wear OS 5** on Android 14 (API-taso 34) ja **Wear OS 6** on Android 16 (API-taso 36). Wear OS 2 -kelloissa **AAPS** ei toimi.

Jos asennat **AAPS**:n wear.apk-tiedoston **Wear OS** -kelloon, voit valita useista erilaisista mukautetuista **AAPS**-kellotauluista. Voit myös käyttää älykellon tavallista kellotaulua, jossa **AAPS**:n tiedot näkyvät kellotaulun pienissä ruuduissa, joita kutsutaan ”komplikaatioiksi”. Komplikaatio on mikä tahansa ominaisuus, joka näkyy kellotaulussa kellonajan lisäksi.

```{note}
Viimeaikaiset **Wear OS** -muutokset rikkovat vähitellen mukautettuja **AAPS**-kellotauluja (mitä uudempi Wear OS -versio, sitä vakavammin), mutta **komplikaatiot** toimivat edelleen. Lue ennen kellon ostamista tai päivittämistä [Wear OS -kellotaulujen muutokset](#wearos-watchface-changes).
```


### Miltä älykelloni voisi näyttää?

Kun olet [asentanut **AAPS**:n kelloosi](../WearOS/WearOsSmartwatch.md), voit suoraan valita haluamasi kellotaulun näistä **AAPS**-kellotauluista. Useimmissa kelloissa painat vain aloitusnäyttöä pitkään, kunnes näyttö pienenee, ja pyyhkäiset oikealle valitaksesi toisen näkymän:

![kuva](../images/watches/watchfaces_aaps_selection.png)

Nämä ovat **AAPS**:n sisäänrakennetut perusnäkymät. [Kellotauluja on enemmänkin](#WearOS_changing-to-AAPS-watchface), ja voit käyttää myös [komplikaatioita](#Watchfaces-complications).

### Miten käytän Wear OS -kelloa arjessa?

Lisätietoja kellotauluista ja päivittäisestä käytöstä, mukaan lukien oman kellotaulun tekeminen (ja jakaminen), on osiossa [Wear AAPS -sovelluksen käyttö älykellossa](../WearOS/WearOsSmartwatch.md).

(Watchfaces-tizen)=

(watches-external-companion-apps)=

## Ulkoiset kumppanisovellukset

**AAPS** voi lähettää tilansa muille samaan puhelimeen asennetuille sovelluksille: glukoosiarvon ja trendin, IOB:n, COB:n, basaalin ja tilapäisen basaalin, profiilin nimen, loopin tilan, puhelimen akun ja pumpun pariston varaustason, säiliön täyttötason ja boluksen etenemisen. Useat kellojen oheissovellukset lukevat tämän lähetyksen ja näyttävät tiedot kelloissa, joita **AAPS** ei tue suoraan. Jos haluat lähettää tiedot, ota **Ulkoiset kumppanisovellukset** käyttöön kohdassa **Kokoonpano** > **Viestintä** (katso [Ulkoiset kumppanisovellukset](#external-companion-apps) Kokoonpano-sivulla). Tiedot lähetetään jokaisen uuden lukeman yhteydessä, eikä lähetystä voi pyytää erikseen: oheissovelluksen päivityspainike ei vaikuta **AAPS**:ään.

![Kokoonpano > Viestintä: Ulkoiset kumppanisovellukset -kortti](../images/v4/Configuration/configuration_external_companion_apps.png)

Tätä lähetystä käyttäviä tunnettuja oheissovelluksia:

- [WatchDrip+](https://bigdigital.home.blog/) Xiaomi- ja Amazfit-kelloille, katso [Xiaomi- ja Amazfit-kellot](#watches-xiaomi-amazfit) alla.
- [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) Wear OS -kelloille, komplikaationa tai widgetinä. Se on hyödyllinen varavaihtoehto Wear OS -versioissa, joissa **AAPS**-kellotaulut eivät toimi luotettavasti, katso [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md). Sen oheissovellus GlucoDataAuto näyttää samat tiedot autossa Android Auton kautta.
- [G-Watch-sovellus](https://play.google.com/store/apps/details?id=sk.trupici.g_watch) Samsung Tizen -kelloille ja sen myöhempi Wear OS -versio. Aiemmissa **AAPS**-versioissa lisäosan nimi oli tämän sovelluksen mukaan **Samsung Tizen**.

```{warning}
**G-Watch-sovellusta** ja sen **Wear OS** -versiota ei enää ylläpidetä, ja Samsung on siirtänyt älykellonsa Tizenistä Wear OS:ään. G-Watch on merkityksellinen vain olemassa oleville, vanhemmille kokoonpanoille, eikä sitä suositella uusiin asennuksiin. Tuoreimmat uutiset löydät erillisestä [Facebook-ryhmästä](https://www.facebook.com/groups/gwatchapp).
```

(Watchfaces-garmin)=

## Garmin

Garmin ConnectIQ -kaupassa on joitakin Garmin-kellotauluja, jotka integroituvat [AAPS](https://apps.garmin.com/search?keywords=androidaps):ään.

![Kokoonpano > Viestintä: Garmin-kortti](../images/v4/Configuration/configuration_garmin.png)

[AAPS Glucose Watch](https://apps.garmin.com/apps/3d163641-8b13-456e-84c3-470ecd781fb1) integroituu suoraan **AAPS**:ään. Se näyttää glukoosilukemien lisäksi loopin tilatietoja (aktiivinen insuliini, tilapäinen basaali) ja lähettää sykelukemat **AAPS**:ään. Se on saatavilla ConnectIQ-kaupassa; ota **Garmin**-lisäosa käyttöön kohdassa **Kokoonpano → Viestintä**. ![AAPS Glucose Watch -kellotaulu ja numeroidut kentät](../images/watches/Garmin_WF-annotated.png)

1. Kuvaajan korkein ja matalin glukoosiarvo
2. Glukoosin muutos minuutissa
3. Aktiivinen insuliini (IOB)
4. Aika viimeisimmästä glukoosilukemasta (minuutit:sekunnit)
5. Tilapäinen basaali prosentteina profiilin basaalitasosta
6. Viimeisten 2 tunnin glukoosikuvaaja
7. Nykyinen glukoosiarvo



## Fitbit

```{warning}
Google siirtää Fitbitin Google Healthiin ja poistaa kolmansien osapuolten sovellukset ja kellotaulut Fitbit-kelloista EU:ssa. Siksi Fitbit-kellotaulut **eivät ole enää suositeltava vaihtoehto**, eikä Fitbitin ostamista **AAPS**:n kanssa käytettäväksi suositella.
```

Olemassa oleville Fitbit-kelloille [Nightscoutin verkkosivuilla](https://nightscout.github.io/nightscout/wearable/#fitbit) on lueteltu joitakin pelkän seurannan vaihtoehtoja, kuten [Glance](https://glancewatchface.com/). Nekin ovat kolmansien osapuolten kellotauluja, joten sama EU-rajoitus koskee niitä.

## Vain seuranta

Nämä älykellot näyttävät osan **AAPS**:n tiedoista; osa niistä vaatii muita sovelluksia.

Saatavilla on laaja valikoima edullisia älykelloja, joita voi käyttää pelkkään tietojen näyttämiseen. Jos käytät Nightscoutia, hyvä yleiskatsaus kaikista vaihtoehdoista on [täällä](https://nightscout.github.io/nightscout/wearable/#)

Alla on joitakin **AAPS**-käyttäjien suosimia pelkän seurannan kellovaihtoehtoja:

(watches-xiaomi-amazfit)=
### Xiaomi- ja Amazfit-kellot

**WatchDrip+** on yhteisön kehittämä oheissovellus, joka näyttää glukoosi- ja looptietoja useissa älykellomalleissa, lähinnä Xiaomi- (_esim._ Mi Band) ja Amazfit-merkkien kelloissa:

![kuva](../images/watches/watch_watchdrip_plus.png)

Versiosta 0.5 alkaen **WatchDrip+** lukee tietonsa suoraan **AAPS**:stä ilman xDrip+:aa välittäjänä. **AAPS**-puhelimessa:

1. Ota **Ulkoiset kumppanisovellukset** käyttöön kohdassa **Kokoonpano** > **Viestintä**, katso [yllä](#watches-external-companion-apps). Se antaa nykyisen glukoosiarvon, muutoksen (delta), trendinuolen, IOB:n ja pumpun tilan.
2. Ota **xDrip**-lisäosa käyttöön kohdassa **Kokoonpano** > **Viestintä** ja kytke sen asetuksista päälle **Lähetä tila xDrip+:aan**. Se antaa IOB/COB-tilarivin, ja kellon glukoosikuvaaja täyttyy muutaman lukeman jälkeen.
3. Jos xDrip+ on asennettu puhelimeen, poista sen **Broadcast Service API** käytöstä (xDrip+ > Settings > Inter-app settings), jotta kello ei saa tietoja kahteen kertaan. Jos xDrip+ vain välitti tietoja kelloon, voit poistaa sen asennuksen.

WatchDrip+:n päivityspainike ei toimi **AAPS**:n kanssa: tiedot saapuvat jokaisen uuden lukeman yhteydessä.


Voit lukea niistä lisää, myös niiden käyttöönotosta, [WatchDrip+-verkkosivustolla](https://bigdigital.home.blog/). Näiden kellojen etu on, että ne ovat pieniä ja melko edullisia. Ne ovat suosittu vaihtoehto erityisesti lapsille ja niille, joilla on pienet ranteet.

### Pebble-kello

![kuva](../images/watches/watch_pebble.png)

![kuva](../images/watches/watch_pebble_watchface.png)


Pebble-kelloja ([valmistus lopetettu](https://en.wikipedia.org/wiki/Pebble_(watch))) myytiin yleisesti vuosina 2013–2016, ja niitä voi yhä saada käytettyinä. Fitbit osti Pebblen omaisuuden. Pebblen käyttäjät voivat katsoa Nightscout-tietoja Urchin-kellotaululla. Näytettäviä tietoja ovat esimerkiksi IOB, voimassa oleva tilapäinen basaali ja ennusteet. Jos käytät open loopia, voit luoda IFTTT:llä appletin, joka lähettää joko tekstiviestin tai pushover-ilmoituksen, kun **AAPS**:ltä on saapunut ilmoitus (Notification).

### [Bluejay-kellot](https://bluejay.website/)


![BlueJay U3 -kello](../images/watches/bluejay_u3.png)


Nämä ovat ainutlaatuisia laitteita, jotka voivat vastaanottaa glukoositietoja **suoraan** Dexcom-lähettimestä. Harva tietää, että Dexcom G6/G7 -lähettimet lähettävät nykyisen glukoositiedon _kahdella_ erillisellä kanavalla: puhelinkanavalla ja lääkinnällisellä kanavalla. Bluejay-kellot voi asettaa vastaanottamaan glukoositietoja kummalta tahansa kanavalta, joten jos **AAPS** käyttää puhelinkanavaa, Bluejay-kellot voivat käyttää lääkinnällistä kanavaa.

Tärkein etu on, että kello on riippumaton sekä puhelimesta että loop-järjestelmästä. Jos esimerkiksi irrottaudut pumpusta ja **AAPS**-puhelimesta rannalla tai huvipuistossa ja olet **AAPS**-puhelimen kantaman ulkopuolella, saat silti lukemat Dexcomilta suoraan Bluejay-kelloon.

Alkuperäisen **Bluejay GTS** -kellon valmistus on lopetettu, eikä se pysty lukemaan Dexcom G7:ää. Myöhemmät mallit (U1 ja sitten nykyinen **U3**, jota myydään kirjoitushetkellä ennakkokäyttöversiona) ovat täysiä Android-kelloja, joissa on xDrip ja jotka keräävät tiedot suoraan Dexcom G6:sta ja G7:stä. Valmistaja kuvaa kelloa tutkimustyökaluksi, joka ei ole tarkoitettu lääkinnälliseen käyttöön. Raportoituja haittoja ovat, että kello ei aina saa lukemaa 5 minuutin välein ja että akku on ladattava usein. Tarkista nykyinen malli ja saatavuus [Bluejayn verkkosivustolta](https://bluejay.website/).

### Apple watch

Katso [Nightscout kellossasi](https://nightscout.github.io/nightscout/wearable/#).

Apple watch tukee nyt suoraa yhteyttä G7-sensoriin, ja sitä voi käyttää samanaikaisesti **AAPS**:n kanssa.

