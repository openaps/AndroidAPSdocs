# Valmistautuminen AAPS:n käyttöön

Tervetuloa. Tämä dokumentaatio on tarkoitettu opastamaan käyttäjiä, jotka valmistautuvat ottamaan käyttöön Android Artificial Pancreas Systemin (**AAPS**).

## Dokumentaatiossa liikkuminen

Dokumentaation rakenteen **hakemisto** ja selitys löytyvät [täältä](../index.md). Pääset sinne myös napsauttamalla **AAPS**-symbolia dokumentaation vasemmassa yläkulmassa. Sieltä löydät yleiskatsauksen dokumentaation eri osioiden tarkoituksesta. Voit myös liikkua dokumentaatiossa tämän sivun vasemmalla puolella olevien otsikoiden avulla. Lisäksi **AAPS**-symbolin alapuolella on kätevä hakutoiminto.

Pyrimme tekemään **AAPS**:n ominaisuuksien ja rajoitusten selvittämisen helpoksi. Voi olla pettymys huomata dokumentaation lukemiseen käytetyn ajan jälkeen, ettei sinulla ehkä ole yhteensopivaa insuliinipumppua tai CGM:ää tai että **AAPS** toimii eri tavalla kuin toivoit.

Monet **AAPS**-dokumentaation kokemukseen liittyvät yksityiskohdat ovat ymmärrettävämpiä, kun käytät **AAPS**:ää oikeasti. Aivan kuten urheilulajin oppiminen pelkkiä sääntöjä lukemalla on vaikeaa, myös **AAPS**:n kohdalla tarvitaan sekä turvallisen käytön sääntöjen perusteiden opettelua että sen oppimista, miten sääntöjä parhaiten sovelletaan, kun alat käyttää **AAPS**:ää.

(preparing-safety-first)=

## Turvallisuus ensin
”Suuri valta tuo mukanaan suuren vastuun…”

### Tekninen turvallisuus
**AAPS**:ssä on laaja joukko turvaominaisuuksia. Niistä seuraa rajoituksia, jotka poistuvat vähitellen, kun suoritat vaiheittain [tehtäviä](../SettingUpAaps/CompletingTheObjectives.md). Niissä testataan tiettyjä parametreja ja vastataan monivalintakysymyksiin. **AAPS**:n ominaisuudet avautuvat sitä mukaa, kun tehtävät suoritetaan onnistuneesti. Näin käyttäjä voi siirtyä turvallisesti vaiheittain Open Loop -tilasta Closed Loop -tilaan ja oppia samalla **AAPS**:n eri ominaisuuksista.

[Tehtävät](../SettingUpAaps/CompletingTheObjectives.md) on suunniteltu antamaan paras mahdollinen johdatus **AAPS**:ään, ja niissä on huomioitu tyypilliset virheet ja yleiset suuntaukset, joita **AAPS**-kehittäjät ovat havainneet uusilla käyttäjillä. Virheitä voi sattua, koska aloittelija on kokematon ja liian innokas aloittamaan **AAPS**:n käytön tai on jättänyt tärkeitä asioita huomiotta. [Tehtävien](../SettingUpAaps/CompletingTheObjectives.md) tarkoitus on vähentää näitä ongelmia.

### Lääketieteellinen turvallisuus
```{admonition} Avoid permanent and painful damage to your eyes and nerves
:class: danger
Varovaisuutta suositellaan, kun verensokeritasapaino paranee ja HbA1c laskee nopeasti 
```

Tärkeä turvallisuusnäkökohta on, että **HbA1c:n nopea lasku ja verensokeritasapainon paraneminen voi aiheuttaa pysyviä vaurioita niille, joiden glukoosiarvot ovat olleet koholla jo pitkään**. Monet diabetesta sairastavat eivät tiedä tästä, eivätkä kaikki lääkärit kerro potilailleen tästä asiasta.

Näihin vaurioihin voi kuulua **näön menetys ja pysyvä neuropatia (kipu)**. Vaurioiden syntyminen on mahdollista välttää laskemalla keskimääräisiä glukoosiarvoja hitaammin. Jos HbA1c-arvosi on tällä hetkellä koholla ja olet siirtymässä **AAPS**:ään (tai mihin tahansa muuhun closed loop -järjestelmään), _muista_ keskustella tästä mahdollisesta riskistä hoitotiimisi kanssa ennen aloittamista, ja sopikaa yhdessä aikataulu, jossa turvallisia glukoositavoitteita lasketaan vähitellen. Voit helposti asettaa **AAPS**:ssä aluksi korkeammat glukoositavoitteet (tällä hetkellä korkein valittavissa oleva tavoite on 11,1 mmol/L, mutta voit tarvittaessa myös pitää profiilisi tarkoituksella heikkona) ja laskea tavoitetta sitten kuukausien kuluessa.

#### Kuinka nopeasti voin laskea HbA1c-arvoani ilman pysyvien vaurioiden riskiä?

Eräässä 76 potilaan retrospektiivisessä [tutkimuksessa](https://pubmed.ncbi.nlm.nih.gov/1464975/) raportoitiin, että retinopatian etenemisen riski kasvoi 1,6-, 2,4- ja 3,8-kertaiseksi, jos HbA1c laski 6 kuukauden aikana 1 %, 2 % tai 3 % (vastaavasti). He ehdottivat, että **”HbA1c-arvon laskun minkä tahansa 6 kuukauden jakson aikana tulisi rajoittua alle 2 %:iin retinopatian etenemisen ehkäisemiseksi....Liian nopea lasku glukoositasapainon hoidon alussa voi aiheuttaa retinopatian etenemisen vakavan tai ohimenevän pahenemisen.”**

Huom. Jos käytät eri HbA1c-yksiköitä (mmol/mol eikä %), [täältä](https://www.diabetes.co.uk/hba1c-units-converter.html) löydät HbA1c-laskurin.

Toisessa retrospektiivisessä [arvioinnissa](https://academic.oup.com/brain/article/138/1/43/337923), jossa oli 954 potilasta, tutkijat totesivat:

**”Kun HbA1c laski 2–3 prosenttiyksikköä 3 kuukaudessa, absoluuttinen riski sairastua diabeteksen hoidon aiheuttamaan neuropatiaan oli 20 %. Kun HbA1c laski >4 prosenttiyksikköä 3 kuukaudessa, absoluuttinen riski sairastua diabeteksen hoidon aiheuttamaan neuropatiaan ylitti 80 %.”**

Tätä työtä koskevassa [kommentaarissa](https://academic.oup.com/brain/article/138/1/2/340563) oltiin samaa mieltä siitä, että komplikaatioiden välttämiseksi **tavoitteena tulisi olla A1c-arvon laskeminen <2 % 3 kuukauden aikana.** Voit lukea muita aiheen katsauksia [täältä](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6587545/pdf/DOM-21-454.pdf) ja [täältä](https://www.mdpi.com/1999-4923/15/7/1791).

Yleisesti tiedetään, että _äskettäin_ diagnosoidut tyypin 1 diabeetikot (joiden HbA1c on usein hyvin korkea diagnoosihetkellä, ennen insuliinihoidon aloittamista) näyttävät pystyvän laskemaan HbA1c-arvoaan nopeasti heti diagnoosin jälkeen ilman, että näitä riskejä esiintyy samassa määrin, koska heidän verensokerinsa ei ole ollut koholla yhtä pitkään. Se on kuitenkin asia, josta sinun kannattaa keskustella hoitavan lääkärisi kanssa.

(PreparingForAaps-no-sglt-2-inhibitors)=
### Ei SGLT2:n estäjiä

```{admonition} NO SGLT-2 inhibitors
:class: danger
SGLT2:n estäjät, joita kutsutaan myös gliflotsiineiksi, estävät glukoosin takaisinimeytymistä munuaisissa. Gliflotsiinit laskevat verensokeria ennalta arvaamattomasti, joten niitä EI SAA käyttää closed loop -järjestelmän, kuten AAPS:n, kanssa! Ketoasidoosin ja/tai hypoglykemian riski olisi merkittävä! Tämän lääkkeen yhdistäminen järjestelmään, joka laskee basaalitasoja verensokerin nostamiseksi, on erityisen vaarallista. 

Lyhyesti:
- **Esimerkki 1: hypoglykemian riski**
>Lounaalla annat **AAPS**:n avulla boluksen 45 g:n hiilihydraattiannokselle. Ongelma on, että estäjät saavat elimistön poistamaan osan hiilihydraateista AAPS:n tietämättä. Tällöin elimistössäsi on liikaa insuliinia imeytyneisiin hiilihydraatteihin nähden, mikä johtaa hypoglykemiaan.

- **Esimerkki 2: ketoasidoosin riski**
>Estäjät poistavat osan hiilihydraateista taustalla, mikä laskee verensokeriasi. **AAPS** käskee pumppua automaattisesti vähentämään insuliinin annostelua, myös basaalia. Ajan mittaan tämä voi johtaa siihen, että verensokerisi pysyy tavoitearvon alapuolella, kunnes elimistössä ei ole tarpeeksi taustainsuliinia hiilihydraattien hyödyntämiseen, mikä johtaa ketoasidoosiin. Tavallisesti tyypin 1 diabeetikoille kehittyy ketoasidoosi, koska pumppu pettää. Tämä laukaisisi hälytyksiä puhelimessa ja näkyisi korkeana verensokeriarvona. Gliflotsiinien vaara on kuitenkin se, että AAPS ei antaisi hälytyksiä, koska pumppu toimii edelleen ja verensokeri voi pysyä tavoitealueella.

SGLT2:n estäjien yleisiä kauppanimiä ovat muun muassa Invokana, Farxiga, Jardiance, Glyxambi, Synjardy, Steglatro ja Xigduo XR.
```


### AAPS-loopin keskeiset periaatteet

Loopin keskeiset periaatteet ja käsitteet on ymmärrettävä ennen **AAPS**:n käyttöä. Tämä onnistuu, kun käytät omaa aikaasi **AAPS**-dokumentaation lukemiseen ja suoritat tehtävät, joiden tarkoitus on antaa sinulle vankka pohja **AAPS**:n turvalliseen ja tehokkaaseen käyttöön. **AAPS**-dokumentaation määrä voi aluksi tuntua ylivoimaiselta, mutta ole kärsivällinen ja luota prosessiin - oikealla lähestymistavalla pääset perille!

Eteneminen riippuu yksilöstä, mutta huomaa, että kaikkien tehtävien suorittaminen kestää tyypillisesti 6–9 viikkoa. Moni aloittaa **AAPS**:n rakentamisen, asentamisen ja määrittämisen hyvissä ajoin ennen kuin alkaa käyttää sitä. Tämän helpottamiseksi järjestelmässä on ”virtuaalipumppu”, jota voi käyttää ensimmäisten tehtävien aikana. Näin voit tutustua **AAPS**:ään ilman, että sillä annostellaan insuliinia. Yksityiskohtainen aikataulu on alla. Huomaa, että **AAPS**:n tehtävän 7 kohdalla käytät jo closed loopia; myöhemmät tehtävät tuovat lisäominaisuuksia, kuten **SMB**:n ja **automaatiot**, jotka ovat hyödyllisiä joillekin käyttäjille, mutta eivät välttämättömiä **AAPS**:n perustoiminnalle.

Onnistuminen **AAPS**:n kanssa vaatii aktiivista otetta, halua pohtia verensokeritietoja ja joustavuutta tehdä **AAPS**:ään tarvittavat muutokset tulosten parantamiseksi. Aivan kuten urheilulajia on lähes mahdotonta oppia pelkkiä sääntöjä lukemalla, sama pätee **AAPS**:ään.

#### Varaudu viiveisiin ja pieniin ongelmiin, kun saat kaiken käyttövalmiiksi

**AAPS**:n käytön alkuvaiheessa sinulla voi olla vaikeuksia saada kaikki loopin osat viestimään keskenään (ja mahdollisten seuraajien kanssa) sekä hienosäätää asetuksiasi. Joitakin ongelmia ei voi ratkaista ennen kuin **AAPS** on arkikäytössä, mutta apua on runsaasti saatavilla Facebook-ryhmässä ja Discordissa. Suunnittele siis etukäteen ja valitse ongelmien selvittämiseen ja ratkaisemiseen ”hyvä” aika, kuten rauhallinen viikonloppuaamu (eli ei myöhään illalla tai väsyneenä, eikä ennen tärkeää kokousta tai matkaa).

#### Teknologian yhteensopivuus

**AAPS** on yhteensopiva vain tietyntyyppisten insuliinipumppujen, CGM-järjestelmien ja puhelimien kanssa, eikä kaikki teknologia ole saatavilla kaikissa maissa. Välttääksesi pettymykset ja turhautumisen lue [CGM](../Getting-Started/CompatiblesCgms.md)-, [pumppu](../Getting-Started/CompatiblePumps.md)- ja [puhelin](../Getting-Started/Phones.md)-osiot.

#### Sovelluksen rakentamiseen kuluva aika ja eteneminen täyteen loopiin

**AAPS**-sovelluksen rakentamiseen kuluva aika riippuu osaamistasi ja teknisistä taidoistasi. Kokemattomalta käyttäjältä **AAPS**:n rakentaminen voi kestää tyypillisesti puolesta päivästä koko päivään (yhteisön avulla). Prosessi nopeutuu huomattavasti uudempien **AAPS**-versioiden kohdalla, kun kokemusta kertyy.

Useat tämän dokumentaation osat auttavat sinua rakentamisessa:

- [AAPS:n rakentaminen](../SettingUpAaps/BuildingAaps.md) opastaa sinut vaihe vaiheelta sovelluksen rakentamisen ja puhelimeen asentamisen läpi;

- [UKK](../UsefulLinks/FAQ.md) vastaa yleisiin kysymyksiin ja selittää todennäköisimmät virheet; ja

- [Vianmääritys](../GettingHelp/GeneralTroubleshooting.md)-osio kokoaa ratkaisut yleisimpiin ongelmiin aiheittain.

Closed loopin käyttöön pääsemiseen kuluva aika riippuu yksilöstä; arvioitu aikataulu **AAPS**:n täyteen loop-käyttöön on esitetty [alla](#preparing-how-long-will-it-take).


#### Keystore ja asetusten vientitiedosto

”Keystore” (.jks-tiedosto) on salasanalla salattu tiedosto, joka on yksilöllinen juuri sinun **AAPS**-kopiollesi. Android-puhelimesi käyttää sitä varmistaakseen, ettei kukaan muu voi päivittää kopiotasi ilman keystorea. Lyhyesti: **AAPS**:n rakentamisen yhteydessä sinun tulee:

1.  Tallentaa keystore-tiedostosi (.jks-tiedosto, jolla sovellus allekirjoitetaan) turvalliseen paikkaan;

2.  Kirjoittaa muistiin keystore-tiedostosi salasana.

Keystoren tallennustapa riippuu rakennustavastasi:

- **Rakentaminen Android Studiolla (tietokone)**: keystore luodaan rakentamisen aikana - katso sivulta [Generate signed APK](#Building-APK-generate-signed-apk) ohjeet siitä, mihin se tallennetaan.
- **AAPS Builder**: säilytä varmuuskopiotiedosto `aaps-keystore.jks`, jota asetussivu tarjosi avainta luodessasi, sekä sen salasana ja alias. Jos lähetit oman keystoresi, säilytä se tiedosto.
- **Selainrakennus forkin avulla**: lataa kopio Google Driveesi erillisellä [Export keystore](#ci-keystore-export) -työnkululla (workflow).

Näin voit käyttää täsmälleen samaa keystore-tiedostoa aina, kun **AAPS**:stä tehdään päivitetty versio. **AAPS**-päivityksiä tarvitaan keskimäärin 2 vuodessa.

Lisäksi **AAPS**:llä voit [viedä kaikki asetuksesi tiedostoon](../Maintenance/ExportImportSettings.md). Näin voit palauttaa järjestelmäsi turvallisesti ja mahdollisimman vähin häiriöin, kun vaihdat puhelinta tai päivität tai asennat sovelluksen uudelleen. 

#### Vianmääritys

Ota rohkeasti yhteyttä AAPS-yhteisöön, jos olet epävarma jostakin - tyhmiä kysymyksiä ei ole! Kaikkia käyttäjiä kokemustasosta riippumatta kannustetaan kysymään. Kysymyksiin vastataan yleensä nopeasti, koska **AAPS**-käyttäjiä on paljon.

##### [kysy AAPS:n Facebook-ryhmässä](https://www.facebook.com/groups/AndroidAPSUsers/)

##### [kysy AAPS:n Discord-kanavalla](https://discord.gg/4fQUWHZ4Mw)





#### [Mistä saa apua](../GettingHelp/WhereCanIGetHelp.md)?

Tämän osion tarkoitus on antaa uusille käyttäjille linkkejä lähteisiin, joista saa apua. Näihin kuuluu yhteisön tuki: sekä uudet että kokeneet käyttäjät voivat selventää kysymyksiä ja auttaa ratkaisemaan AAPS:n tavallisimmat ongelmat.

#### [Osio terveydenhuollon ammattilaisille](../UsefulLinks/ClinicianGuideToAaps.md)

Tämä on [erityisesti terveydenhuollon ammattilaisille tarkoitettu osio](../UsefulLinks/ClinicianGuideToAaps.md) niille, jotka haluavat tietää lisää AAPS:stä ja avoimen lähdekoodin keinohaimatekniikasta. Johdanto-sivulla on myös ohjeita siihen, [miten keskustella hoitotiimisi kanssa](#introduction-how-can-i-approach-discussing-aaps-with-my-clinical-team).

## Mitä aiomme rakentaa ja asentaa?

Tämä kaavio antaa yleiskuvan **AAPS**-järjestelmän keskeisistä osista (sekä laitteista että ohjelmistoista):

![preparing_overview](../images/preparing_images/AAPS_preparing_overview_01.png)


Kolmen peruslaitteen (puhelin, pumppu, glukoosisensori) lisäksi tarvitaan: 1) **AAPS**-sovellus 2) raportointipalvelin ja 3) jatkuvan glukoosinseurannan (CGM) sovellus

### 1) Android-puhelinsovellus: **AAPS**

**AAPS** on sovellus, joka toimii Android-älypuhelimissa ja -laitteissa. Rakennat **AAPS**-sovelluksen (apk-tiedoston) itse vaiheittaisen ohjeen avulla: lataat **AAPS**:n lähdekoodin GitHubista, asennat tarvittavat ohjelmat (Android Studio, GitHub desktop) tietokoneellesi ja rakennat oman kopiosi **AAPS**-sovelluksesta. Sen jälkeen siirrät **AAPS**-sovelluksen älypuhelimeesi (sähköpostilla, USB-kaapelilla _tms._) ja asennat sen.

### 2) Raportointipalvelin: Nightscout (Tidepool*)

Jotta voit hyödyntää **AAPS**:ää täysin, sinun on otettava käyttöön Nightscout-palvelin. Voit [tehdä tämän itse](https://nightscout.github.io/nightscout/new_user/#free-diy) tai maksaa pienen maksun [hallinnoidusta Nightscout-palvelusta](https://nightscout.github.io/#nightscout-as-a-service), joka otetaan käyttöön puolestasi. Nightscout kerää **AAPS**:n tietoja ajan mittaan, ja se voi luoda yksityiskohtaisia raportteja, joissa CGM-tiedot ja insuliinin käyttö yhdistetään. Omaiset voivat myös käyttää Nightscoutia viestiäkseen etäältä **AAPS**-sovelluksen kanssa ja seuratakseen lapsensa diabeteksen hoitoa. Tällaisia etäominaisuuksia ovat glukoosi- ja insuliinitasojen reaaliaikainen seuranta, boluksen antaminen etänä (tekstiviestillä) ja ateriailmoitukset. Diabeteksen hoitotulosten analysointi tarkastelemalla CGM-tietoja erillään pumpun tiedoista on kuin ajaisi autoa niin, että kuljettaja on sokea ja matkustaja kuvailee näkymää. Tidepool on myös saatavilla Nightscoutin vaihtoehtona.

### 3) CGM-sensorin sovellus

Glukoosisensorisi/CGM:si mukaan tarvitset yhteensopivan sovelluksen, joka vastaanottaa glukoosilukemat ja lähettää ne **AAPS**:ään. Eri vaihtoehdot on esitetty alla, ja lisätietoja on [yhteensopivien CGM-järjestelmien osiossa](../Getting-Started/CompatiblesCgms.md):

![dexcom_options](../images/preparing_images/AAPS_connectivity_Dex_02.png) ![libre_options](../images/preparing_images/AAPSconnectivity_libre.png) ![eversense_options](../images/preparing_images/AAPS_connectivity_eversense.png)

### **AAPS**-järjestelmän ylläpito

Sekä **Nightscout** että **AAPS** on päivitettävä noin kerran vuodessa, kun parannettuja versioita julkaistaan. Joissakin tapauksissa päivitystä voi lykätä, toisissa se on erittäin suositeltava tai turvallisuuden kannalta välttämätön. Näistä päivityksistä ilmoitetaan Facebook-ryhmissä ja Discord-palvelimilla. Julkaisutiedoista (release notes) käy selvästi ilmi, mistä on kyse. Päivitysten aikaan moni kysyy todennäköisesti samanlaisia kysymyksiä kuin sinä, ja saat tukea päivitysten tekemiseen.

(preparing-how-long-will-it-take)=
## Kuinka kauan kaiken käyttöönotto kestää?

Kuten aiemmin mainittiin, **AAPS**:n käyttö on pikemminkin ”matka”, joka vaatii omaa aikaasi. Se ei ole kertaluonteinen asennus. Nykyisten arvioiden mukaan **AAPS**:n rakentaminen, **AAPS**- ja **CGM**-ohjelmistojen asentaminen ja määrittäminen sekä eteneminen open loop -tilasta hybridi closed loop -tilaan **AAPS**:n kanssa kestää kaikkiaan noin 4–6 kuukautta. Siksi on suositeltavaa, että rakennat **AAPS**-sovelluksen ja käyt läpi ensimmäiset tehtävät mahdollisimman pian, vaikka käyttäisit vielä muuta insuliinin annostelujärjestelmää (voit käyttää virtuaalipumppua tehtävään 5 asti).

Joissakin tehtävissä on kuluttava tietty määrä päiviä, jotta varmistetaan, että ymmärrät uuden toiminnon. Tätä odotusaikaa ei voi ohittaa; vähimmäisodotusajat on asetettu oman turvallisuutesi vuoksi.

Tässä on arvioitu aikataulu:

| Tehtävät                                                        |             Arvioitu aika              |
| --------------------------------------------------------------- |:--------------------------------------:|
| Dokumentaation ensimmäinen lukeminen                            |               1–2 päivää               |
| GitHubin määrittäminen selainrakennusta varten                  |               1–4 tuntia               |
| Raportointipalvelimen määrittäminen                             |                1 tunti                 |
| CGM-sovelluksen asentaminen (xDrip, BYODA, …)                   |                1 tunti                 |
| CGM → xDrip → AAPS: alkumääritys                                |                1 tunti                 |
| AAPS → pumppu: alkumääritys                                     |                1 tunti                 |
| AAPS → Nightscout/Tidepool: määritys (vain raportointi)         |                1 tunti                 |
| Valinnainen: Nightscout ↔ **AAPS** & NSFollowers: määritys      |                1 tunti                 |
| Tehtävä 1: Visualisoinnin ja seurannan määrittäminen            |                1 tunti                 |
| Tehtävä 2: Opi ohjaamaan AAPS:ää                                |                2 tuntia                |
| Tehtävä 3: Osoita tietosi                                       |           Enintään 14 päivää           |
| Tehtävä 4: Aloitus open loopilla                                |           Vähintään 7 päivää           |
| Tehtävä 5: Open loopin ymmärtäminen                             |                7 päivää                |
| Tehtävä 6: Loopin sulkemisen aloittaminen (Low Glucose Suspend) |    Vähintään 5, enintään 14 päivää     |
| Tehtävä 7: Closed loopin hienosäätö                             |  Vähintään 1 päivä, enintään 7 päivää  |
| Tehtävä 8: Säädä basaaleja ja suhteita, ota Autosens käyttöön   | Vähintään 7 päivää, enintään 14 päivää |
| Tehtävä 9: Super Micro Bolusin (SMB) käyttöönotto               |          Vähintään 28 päivää           |
| Tehtävä 10: Automaatio                                          |          Vähintään 28 päivää           |

Kun **AAPS** on täysin käytössä, sinun on silti hienosäädettävä asetuksiasi säännöllisesti diabeteksen hoidon parantamiseksi.

## Vaatimukset

### Lääketieteelliset näkökohdat

[Turvallisuusosion](#preparing-safety-first) lääketieteellisten varoitusten lisäksi parametrit vaihtelevat sen mukaan, mitä insuliinia käytät pumpussa.

#### Insuliinin valinta

**AAPS**:n laskelmat perustuvat insuliinipitoisuuteen 100 U/ml (sama kuin pumppujen vakio). Insuliini määritetään kohdassa **Hallinta → Insuliiniasetukset**: aseta sen **Huippu** ja **DIA**, tai käytä **Lataa huippuaika lähteestä** -toimintoa, joka täyttää jonkin esiasetuksen vakiohuippuajan:

- **Novorapid** (myös Humalog ja NovoLog)
- **Fiasp**
- **Lyumjev**

Kokeneet käyttäjät voivat syöttää minkä tahansa huippuajan (35–120 minuuttia) suoraan, esimerkiksi insuliiniseokselle. Katso [Insuliiniasetukset](#Config-Builder-insulin).


### Tekniikka

Tämän dokumentaation tavoitteena on vähentää tarvittava tekninen osaaminen ehdottomaan minimiin. **AAPS**-sovelluksen rakentamiseen on useita vaihtoehtoja - katso yleiskatsaus sivulta [AAPS:n rakentaminen](../SettingUpAaps/BuildingAaps.md):

- **Selainrakennus** (suositeltu): rakenna sovellus suoraan älypuhelimellasi GitHub Actionsin avulla, ilman tietokonetta tai Android Studiota. [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) -työkalulla tarvitset vain GitHub-tilin: lataat sovelluksen suoraan GitHubista. Fork-menetelmä vaatii lisäksi Google-tilin, jotta sovellus voidaan tallentaa Google Driveesi.
- **Rakentaminen Android Studiolla**: rakenna sovellus tietokoneellasi Android Studion avulla. Tätä käyttävät enimmäkseen kehittäjät, jotka aikovat muuttaa koodia.
- **Rakentaminen komentorivillä**: käyttäjille, jotka haluavat rakentaa sovelluksen paikallisesti asentamatta Android Studiota.

Sovelluksen rakentamisen lisäksi sinun on myös otettava käyttöön raportointipalvelin, määritettävä useita Android-puhelinsovelluksia ja kehitettävä osaamistasi diabeteksen hoidossa. Tämä onnistuu etenemällä vaihe vaiheelta, olemalla kärsivällinen ja **AAPS**-yhteisön avulla. Jos osaat jo käyttää internetiä ja hoitaa omia Gmail-sähköpostejasi, **AAPS**:n rakentaminen on sinulle mahdollinen tehtävä. Ota vain rauhassa.

### Älypuhelimet

#### AAPS ja Android-versiot

**AAPS**:n nykyinen versio (4.0) vaatii Android-älypuhelimen, jossa on Googlen **Android 12.0 tai uudempi**. Jos harkitset uuden puhelimen ostamista, Android 16 on suositeltava (tammikuun 2026 tilanne).<br/> Käyttäjiä kannustetaan vahvasti pitämään **AAPS**-versionsa ajan tasalla turvallisuussyistä. Jos et kuitenkaan voi käyttää laitetta, jossa on Android 12.0 tai uudempi, vanhemmille Android-versioille sopivia aiempia **AAPS**-versioita on edelleen saatavilla, katso: [Julkaisutiedot](#maintenance-android-version-aaps-version).

#### Älypuhelinmallin valinta
Ostamasi malli riippuu toiminnoista, joita haluat. [Puhelimet-sivulta](../Getting-Started/Phones.md) löydät suosituksia ja käyttäjien palautetta toimivista kokoonpanoista.

Käyttäjiä kannustetaan pitämään puhelimensa Android-versio ajan tasalla, myös tietoturvapäivitysten osalta. Jos olet kuitenkin uusi **AAPS**-käyttäjä tai et ole tekniikan asiantuntija, voit halutessasi lykätä puhelimesi päivittämistä, kunnes muut ovat päivittäneet ja vahvistaneet foorumeillamme, että se on turvallista.

```{admonition} Delaying Samsung phone updates
:class: warning
Samsung on valitettavasti tunnettu siitä, että se pakottaa päivityksiä puhelimiinsa, mikä voi aiheuttaa Bluetooth-yhteysongelmia. Jos haluat poistaa nämä pakotetut päivitykset käytöstä, sinun on otettava puhelimessa käyttöön ”kehittäjätila”:

1. Siirry kohtaan **Asetukset** > **Puhelimen tiedot** > **Ohjelmistotiedot** (Settings > About phone > Software information) ja napauta **Koontiversion numero** (Build number) -kohtaa, kunnes puhelin vahvistaa, että kehittäjätila on otettu käyttöön.
2. Palaa **Asetukset**-päävalikkoon, jossa pitäisi nyt näkyä uusi **Kehittäjäasetukset**-valikkokohta.
3. Avaa **Kehittäjäasetukset**, vieritä kohtaan **Automaattinen järjestelmäpäivitys** (Auto system update) ja poista se käytöstä.
```

```{admonition} Google Play Protect potential issue
:class: warning
On tullut useita ilmoituksia siitä, että Google Play Protect on sulkenut **AAPS**:n mielivaltaisesti joka aamu. Jos näin käy, sinun on mentävä Google Playn asetuksiin ja poistettava **Google Play Protect** käytöstä. Kaikki puhelinmallit tai Android-versiot eivät ole alttiita tälle.
```

```{admonition} Android developer verification
:class: note
Syyskuusta 2026 alkaen Google ottaa vähitellen käyttöön [Android developer verification](#android-developer-verification) -menettelyn (kehittäjien vahvistus), joka muuttaa itse rakennetun sovelluksen asennustapaa puhelimeen. Tämä ei vaikuta **AAPS**:n rakentamiseen, ja ilmaisia asennustapoja on edelleen saatavilla - katso lisätiedot linkitetyltä sivulta.
```

