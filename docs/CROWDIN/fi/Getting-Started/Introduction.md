# Johdanto APS- ja AAPS-järjestelmiin

```{contents} In this page
:backlinks: entry
:depth: 2
```

## Mikä on ”keinohaimajärjestelmä” (Artificial Pancreas System)?

Ihmisen haima tekee paljon muutakin kuin säätelee verensokeria. Termillä **”keinohaimajärjestelmä” (Artificial Pancreas System, APS)** tarkoitetaan kuitenkin yleensä järjestelmää, joka pyrkii automaattisesti pitämään verensokerin terveellisissä rajoissa.

Yksinkertaisimmillaan tämä tehdään mittaamalla **glukoosiarvoja**, tekemällä niiden perusteella **laskelmia** ja annostelemalla sitten elimistöön (ennustetusti) oikea määrä **insuliinia**. Järjestelmä toistaa laskennan muutaman minuutin välein, ympäri vuorokauden. Se käyttää **hälytyksiä** ja **varoituksia** kertoakseen käyttäjälle, jos tilanne vaatii toimenpiteitä tai huomiota. Järjestelmä koostuu tyypillisesti **glukoosisensorista**, **insuliinipumpusta** ja **ohjaimesta**, joka tekee laskelmat. **AAPS**:ssä ja muissa avoimen lähdekoodin järjestelmissä ohjain on puhelimen sovellus. Useimmissa kaupallisissa järjestelmissä se on pumppuun sisäänrakennettu ohjelmisto, ja puhelinsovellusta käytetään lähinnä tietojen näyttämiseen ja ohjaukseen.

Taustatietoa closed loop -järjestelmien kehityksestä ja toiminnasta saat tästä vuoden 2022 katsausartikkelista, joka on hyvä lähtökohta. Huomaa, että artikkeli on vanhempi kuin useimmat nykyään saatavilla olevat järjestelmät, joten se ei ole opas siihen, mitä markkinoilla on tällä hetkellä:

![Frontiers](../images/FRONTIERS_Logo_Grey_RGB.png) [Closed-Loop Insulin Delivery Systems: Past, Present, and Future Directions](https://www.frontiersin.org/journals/endocrinology/articles/10.3389/fendo.2022.919942/full) (Templer, _Frontiers in Endocrinology_, 2022).

Niin sanotut ”kaksihormonijärjestelmät” annostelevat insuliinin lisäksi glukagonia. Tavoitteena on estää vaikeita hypoja ja mahdollistaa vieläkin tiukempi verensokerin hallinta. Ensimmäinen tällainen järjestelmä on hyväksytty Euroopassa, mutta sitä toimitetaan vain tutkimusten ja hankkeiden kautta, ja muita on vielä kehitteillä. Yhtäkään ei ole vielä yleisesti myynnissä.

Keinohaimaa voi ajatella [”diabeteksesi autopilottina”](https://www.artificialpancreasbook.com/). Mitä se tarkoittaa?

Lentokoneessa autopilotti ei tee ihmislentäjän koko työtä, eikä lentäjä voi nukkua koko lentoa. Autopilotti helpottaa lentäjän työtä. Se vapauttaa lentäjän jatkuvasta koneen ohjaamisen taakasta, jolloin lentäjä voi keskittyä laajempaan valvontaan. Autopilotti saa signaaleja eri antureista, tietokone arvioi tiedot yhdessä lentäjän määritysten kanssa ja tekee sitten tarvittavat säädöt sekä varoittaa lentäjää mahdollisista ongelmista. Lentäjän ei enää tarvitse huolehtia jatkuvasta päätöksenteosta, ja tätä vertausta voi soveltaa **AAPS**:ään.

![kuva](../images/autopilot.png)

(Introduction-what-does-hybrid-closed-loop-mean)=
## Mitä hybrid closed loop tarkoittaa?

Paras ratkaisu tyypin 1 diabetekseen olisi ”toiminnallinen parannuskeino” (todennäköisesti haiman solujen siirre, joka on suojattu immuunijärjestelmältä). Sillä välin kun tyypin 1 diabeetikoiden (T1D) yhteisö odottaa sitä, ”full closed loop” -keinohaima (täysin itsesäätelevä järjestelmä) on luultavasti seuraavaksi paras vaihtoehto. Kyseessä on tekninen järjestelmä, joka ei tarvitse käyttäjältä mitään toimia (kuten insuliinibolusten antamista aterioille tai liikunnasta ilmoittamista) ja joka silti säätelee verensokeria hyvin. Lähes kaikki arkikäytössä olevat järjestelmät ovat ”hybridi” closed loop -järjestelmiä, koska niissä yhdistyvät automatisoitu teknologia ja käyttäjän omat toimet. Ensimmäiset full closed loop -järjestelmät hyväksyttiin Euroopassa vuonna 2026, mutta yksikään ei ole vielä laajasti saatavilla.

## Miten ja miksi loopin käyttö alkoi?

Kaupallisen teknologian kehitys tyypin 1 diabetesta (T1D) sairastaville on hyvin hidasta. Vuonna 2013 T1D-yhteisö perusti #WeAreNotWaiting-liikkeen. He kehittivät itse järjestelmiä olemassa olevan hyväksytyn teknologian (insuliinipumppujen ja sensorien) avulla parantaakseen verensokerin hallintaa, turvallisuutta ja elämänlaatua. Näitä kutsutaan OS-AID-järjestelmiksi (Open-Source Automated Insulin Delivery, avoimen lähdekoodin automatisoitu insuliinin annostelu; aiemmin DIY-järjestelmät), koska terveysviranomaiset (FDA, NHS jne.) eivät ole virallisesti hyväksyneet niitä. Saatavilla on neljä pääasiallista OS-AID-järjestelmää: [OpenAPS](https://openaps.org/what-is-openaps/), **AAPS**, [Loop](https://loopkit.github.io/loopdocs/#what-is-loop) ja [Trio](https://triodocs.org).

Hyvä tapa ymmärtää OS-AID-loopin perusteet on lukea Dana Lewisin kirja ”Automated Insulin Delivery”. Voit lukea kirjan maksutta [täällä](https://www.artificialpancreasbook.com/) (tai ostaa painetun version). Jos haluat tietää enemmän [OpenAPS](https://openaps.org/what-is-openaps/)-järjestelmästä, josta **AAPS** on kehitetty, [OpenAPS-verkkosivusto](https://openaps.org/what-is-openaps/) on erinomainen tietolähde.

Markkinoille on tullut myös useita kaupallisia hybridi closed loop -järjestelmiä. Ne eroavat paljon OS-AID-järjestelmistä, lähinnä koska monissa niistä on ”oppiva algoritmi”, joka säätää annosteltavan insuliinin määrää aiempien päivien insuliinintarpeesi perusteella. Monet OS-AID-yhteisön jäsenet ovat jo kokeilleet kaupallisia järjestelmiä ja verranneet niitä omaan OS-AID-järjestelmäänsä. Saat lisätietoa eri järjestelmien eroista kysymällä niille omistetuissa Facebook-ryhmissä, [AAPS:n Facebook-ryhmässä](https://www.facebook.com/groups/AndroidAPSUsers/) tai [Discordissa](https://discord.com/invite/4fQUWHZ4Mw).

## Mikä on Android APS (AAPS)?

![kuva](../images/basic-outline-of-AAPS.png)

**Kuva 1**. Android APS (Artificial Pancreas System) -järjestelmän eli AAPS:n perusrakenne.

Android APS (**AAPS**) on hybridi closed loop -järjestelmä (osittain itsesäätelevä insuliinipumppujärjestelmä) eli keinohaimajärjestelmä (Artificial Pancreas System, APS). Se laskee insuliiniannokset vakiintuneilla [OpenAPS](https://openaps.org/)-algoritmeilla (sääntöjen joukko), jotka #WeAreNotWaiting-T1D-yhteisö on kehittänyt.

Koska OpenAPS on yhteensopiva vain tiettyjen vanhempien insuliinipumppujen kanssa, **AAPS** (jota voi käyttää useampien insuliinipumppujen kanssa) kehitettiin alun perin vuonna 2016 perheenjäsenelle, jolla on tyypin 1 diabetes. Noista alkuajoista lähtien **AAPS**:ää on jatkuvasti kehittänyt ja hionut joukko vapaaehtoisia ohjelmistokehittäjiä ja muita harrastajia, joilla on yhteys tyypin 1 diabeteksen maailmaan. Nykyään **AAPS**:ää käyttävät tuhannet ihmiset ympäri maailmaa. Se on erittäin muokattava ja monipuolinen järjestelmä, ja koska se on avointa lähdekoodia, se on myös helposti yhteensopiva monien muiden avoimen lähdekoodin diabetesohjelmistojen ja -alustojen kanssa. Nykyisen **AAPS**-järjestelmän perusosat näkyvät yllä olevassa **kuvassa 1**.



## Mitkä ovat AAPS:n perusosat?

AAPS:n ”aivot” on **sovellus**, jonka rakennat itse. Tähän on olemassa yksityiskohtaiset vaiheittaiset ohjeet. Sen jälkeen asennat **AAPS-sovelluksen** [yhteensopivaan](../Getting-Started/Phones.md) **Android-älypuhelimeen** (**1**). Monet käyttäjät pitävät loopin mieluummin erillisessä puhelimessa kuin pääpuhelimessaan. Sinun ei siis välttämättä tarvitse käyttää Android-puhelinta kaikkeen muuhun elämässäsi, vain AAPS-loopin pyörittämiseen.

**Android-älypuhelimeen** on asennettava **AAPS**:n lisäksi myös toinen sovellus. Tämä [lisäsovellus](../Getting-Started/CompatiblesCgms.md) vastaanottaa glukoositiedot sensorilta (**2**) Bluetoothin kautta ja lähettää ne sitten puhelimen sisällä **AAPS-sovellukselle**.

**AAPS-sovellus** käyttää OpenAPS:n päätöksentekoprosessia (**algoritmia**). Aloittelijat käyttävät aluksi perusalgoritmia **oref0**, mutta AAPS:n käytössä edetessäsi voit vaihtaa uudempaan **oref1**-algoritmiin. Se, kumpaa algoritmia käytät (oref0 vai oref1), riippuu siitä, kumpi sopii parhaiten juuri sinun tilanteeseesi.  Molemmissa tapauksissa algoritmi ottaa huomioon useita tekijöitä ja tekee nopeat laskelmat aina, kun sensorilta tulee uusi lukema. Algoritmi lähettää sitten insuliinipumpulle (**3**) Bluetoothin kautta ohjeet siitä, kuinka paljon insuliinia annostellaan. Kaikki tiedot voidaan lähettää mobiilidatan tai Wi-Fin kautta internetiin (**4**). Nämä tiedot voidaan haluttaessa myös jakaa seuraajille ja/tai kerätä analysointia varten. Voit myös halutessasi yhdistää puhelimeen [älykellon](../Getting-Started/Watches.md) (**5**), jolloin näet tietosi yhdellä silmäyksellä ja voit joillakin kelloilla lähettää peruskomentoja **AAPS**:ään.

## Mitä etuja AAPS-järjestelmällä on?

**AAPS**:n käyttämä OpenAPS-algoritmi säätelee verensokeria ilman käyttäjän toimia käyttäjän määrittämien asetusten mukaan (tärkeimpiä ovat basaalitasot, insuliiniherkkyydet, hiilihydraattisuhteet, insuliinin vaikutusaika jne.) ja reagoi uusiin sensoritietoihin 5 minuutin välein.

Käyttäjien kertomia **AAPS**:n etuja ovat muun muassa laajat hienosäätömahdollisuudet, **Automaatio** ja järjestelmän parempi läpinäkyvyys potilaalle/omaiselle. Tämä voi johtaa diabeteksesi (tai hoitamasi läheisen diabeteksen) parempaan hallintaan, mikä puolestaan voi parantaa elämänlaatua ja lisätä mielenrauhaa.

Kun käytät siihen aikaa, **AAPS** voi mahdollisesti:

- keventää tyypin 1 diabeteksen hoitoon liittyvää stressiä ja kuormitusta;

- vähentää tyypin 1 diabeteksen aiheuttamien arkisten päätösten suurta määrää;

- mahdollistaa henkilökohtaisen ja dynaamisen insuliinin annostelun reaaliaikaisten tietojen perusteella, mikä voi vähentää hypojen hoidon tarvetta ja hyperglykemiajaksoja;

- lisätä tietoa insuliinihoidosta ja itsevarmuutta asetusten hienosäätöön;

- antaa mahdollisuuden luoda automaattisia asetuksia (**automaatiot**), jotka on räätälöity elämäntapaasi sopiviksi;

- parantaa unen laatua ja vähentää yöllisten toimenpiteiden tarvetta;

- mahdollistaa insuliinin annostelun etäseurannan ja -hallinnan tyypin 1 diabeetikoiden omaisille; ja

- kaikkien kannettavien diabeteslaitteidesi (jatkuvan glukoosinseurannan näyttölaitteen ja insuliinia annostelevien laitteiden) yhdistäminen yhteen **AAPS**:n ohjaamaan Android-puhelimeen.


Viime kädessä **AAPS** voi auttaa ihmisiä hoitamaan diabetestaan paremmin, mikä johtaa tasaisempiin verensokereihin ja parempaan pitkän aikavälin terveyteen.

### Erityisiä etuja ovat:

#### 1) Sisäänrakennettu turvallisuus
Voit lukea oref0- ja oref1-algoritmien turvallisuusominaisuuksista [täältä](https://openaps.org/reference-design/). Käyttäjä hallitsee itse omia turvallisuusrajojaan.

#### 2) Laitteiden joustavuus

**AAPS** toimii monien insuliinipumppujen ja sensorien kanssa ja tarjoaa joustavuutta elämän muuttuessa. Jos esimerkiksi tulet allergiseksi Dexcom-sensorin kiinnitystarran liimalle, voit vaihtaa sen sijaan Libre-sensoriin. Käyttäjien ei tarvitse rakentaa (build) tai asentaa **AAPS**-sovellusta uudelleen. Laitteiston vaihtamiseksi riittää, että valitset toisen pumpun tai verensokerin lähteen kohdassa **Kokoonpano**. **AAPS** ei ole riippuvainen tietyistä pumppuajureista, ja siinä on myös ”virtuaalipumppu”, jolla käyttäjät voivat kokeilla turvallisesti ennen kuin käyttävät sitä itsellään.

#### 3) Erittäin muokattava, laajat asetusmahdollisuudet

Käyttäjät voivat helposti lisätä tai poistaa moduuleja tai toimintoja, ja **AAPS**:ää voi käyttää sekä open loop- että closed loop -tilassa. Tässä on joitakin esimerkkejä **AAPS**-järjestelmän mahdollisuuksista:

 a) Voit asettaa matalamman **verensokeritavoitteen** 30 minuuttia ennen syömistä; tavoitteen voi asettaa jopa 72 mg/dL:iin (4,0 mmol/L).

 b) Jos olet insuliiniresistentti ja verensokerisi on siksi korkea, voit asettaa **AAPS**:ssä **automaatio**säännön, joka käynnistyy, kun verensokeri nousee yli 8 mmol/L:n (144 mg/dL), ja vaihtaa (esimerkiksi) 120 %:n profiiliin (jolloin basaali kasvaa 20 % ja myös muut tekijät vahvistuvat verrattuna tavalliseen **profiiliisi**). Automaatio on voimassa asettamasi ajan. Tällaisen automaation voi asettaa toimimaan vain tiettyinä viikonpäivinä, tiettyinä kellonaikoina ja jopa tietyissä paikoissa.

 c) Jos lapsesi hyppää trampoliinilla ilman ennakkovaroitusta, **AAPS**:llä voi keskeyttää insuliinin annostelun määräajaksi suoraan puhelimesta.

 d) Kun letkullinen pumppu yhdistetään uudelleen uinnin ajaksi tehdyn irrotuksen jälkeen, **AAPS** laskee irrotuksen aikana väliin jääneen basaali-insuliinin ja annostelee sen varovasti nykyisen verensokerisi mukaan. Insuliini, jota ei tarvita, voidaan ohittaa yksinkertaisesti ”perumalla” väliin jäänyt basaali.

 e) **AAPS**:ssä voit asettaa eri tilanteisiin eri profiileja ja vaihtaa niiden välillä helposti. Esimerkiksi ominaisuudet, jotka nopeuttavat koholla olevan verensokerin laskemista (kuten super micro bolukset (”**SMB**”) ja ilmoittamattomat ateriat (”**UAM**”)), voidaan asettaa toimimaan vain päiväsaikaan, jos olet huolissasi yöllisistä hypoista.

Nämä ovat vain esimerkkejä. Ominaisuuksien koko kirjo antaa valtavasti joustavuutta arkeen, myös urheiluun, sairastumisiin, hormonikiertoon _jne_. Lopulta käyttäjä päättää itse, miten tätä joustavuutta käyttää, eikä kaikille sopivaa valmista automaatiota ole olemassa.

#### 4) Etäseuranta
Etäseurantaan on monia mahdollisia kanavia (Sugarmate, Dexcom Follow, xDrip, Android Auto _jne._), joista on hyötyä vanhemmille/omaisille ja aikuisille tietyissä tilanteissa (nukkuessa/ajaessa), kun tarvitaan muokattavia hälytyksiä. Joissakin sovelluksissa (xDrip) voit myös kytkeä hälytykset kokonaan pois, mikä on kätevää, jos uusi sensori on vasta ”asettumassa” (soaking) eikä sitä haluta vielä käyttää loopin kanssa.

#### 5) Etäohjaus
**AAPS**:n merkittävä etu kaupallisiin järjestelmiin verrattuna on, että seuraajat voivat lähettää **AAPS**-järjestelmään monenlaisia komentoja todennetuilla tekstiviestikomennoilla (SMS) tai pariksi yhdistetyllä **AAPSClient**-sovelluksella. Tätä ominaisuutta käyttävät paljon sellaisten lasten vanhemmat, joilla on tyypin 1 diabetes ja jotka käyttävät **AAPS**:ää.

Etäohjausominaisuudet voivat olla hyvin hyödyllisiä: esimerkiksi leikkipuistossa, jos haluat antaa omasta puhelimestasi bolusta etukäteen välipalaa varten, kun lapsesi on leikin keskellä. Järjestelmää voi myös seurata älykellosta (_esim._ Garmin) tai lähettää siitä peruskomentoja (_esim._ Wear OS -kellosta, kuten Samsung Galaxy Watchista).

#### 6) Ei kaupallisia rajoitteita avointen sovellusrajapintojen ansiosta
Avoimen lähdekoodin lisäksi, jonka ansiosta **AAPS**:n lähdekoodia voi tarkastella milloin tahansa, avointen ohjelmointirajapintojen periaate antaa myös muille kehittäjille mahdollisuuden tuoda mukaan uusia ideoita. **AAPS** on tiiviisti integroitu Nightscoutiin. Tämä nopeuttaa kehitystä ja antaa käyttäjille mahdollisuuden lisätä ominaisuuksia, jotka tekevät elämästä diabeteksen kanssa vielä helpompaa. Hyviä esimerkkejä tällaisista integraatioista ovat [Nightscout](https://nightscout.github.io/), [Nightscout Reporter](https://nightscout-reporter.zreptil.de/), xDrip, [M5 stack](https://github.com/mlukasek/M5_NightscoutMon/wiki) jne. Avoimen lähdekoodin kehittäjien ja kaupallisten järjestelmien kehittäjien välillä käydään jatkuvaa vuoropuhelua. Kaupalliset järjestelmät omaksuvat monia OS-AID-innovaatioita vähitellen. Niissä kehitys on ymmärrettävästi hitaampaa, osittain koska eri yritysten järjestelmien (pumppujen, sovellusten, sensorien _jne_.) väliset rajapinnat on neuvoteltava ja lisensoitava huolellisesti. Tämä voi myös hidastaa innovaatioita, jotka ovat potilaalle käteviä (tai pienelle potilasryhmälle, jolla on hyvin erityinen tarve), mutta jotka eivät tuota merkittävää voittoa.

#### 7) Yksityiskohtainen sovelluskäyttöliittymä
**AAPS**:n avulla on helppo seurata esimerkiksi pumpun insuliinimäärää, kanyylin ikää, sensorin ikää, pumpun pariston ikää, aktiivista insuliinia _jne_. Monet toiminnot voi tehdä **AAPS**-sovelluksella (pumpun esitäyttö, pumpun irrottaminen _jne_.) pumpun sijaan, joten pumppu voi pysyä taskussa tai vyöllä (sinun tai hoitamasi läheisen).

#### 8) Saavutettavuus ja edullisuus
**AAPS** antaa niille, joilla ei ole varaa maksaa itse tai joilla ei ole rahoitusta/vakuutusta, pääsyn hybridi closed loop -järjestelmään, joka on kehityksen osalta käsitteellisesti vuosia kaupallisia järjestelmiä edellä. Tällä hetkellä tarvitset **AAPS**:n käyttöönottoon raportointipalvelimen (Nightscout tai Tidepool), vaikka sitä ei tarvita **AAPS**-loopin päivittäiseen käyttöön. Monet jatkavat Nightscoutin käyttöä tietojensa keräämiseen ja etäseurantaan. Vaikka **AAPS** itse on maksuton, Nightscoutin käyttöönotto jonkin palvelualustan kautta voi maksaa (0–12 €) sen mukaan, kuinka paljon tukea haluat (katso vertailutaulukko) ja haluatko jatkaa Nightscoutin käyttöä käyttöönoton jälkeen. **AAPS** toimii monien edullisten (alkaen noin 150 €) [Android-puhelinten](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true) kanssa. Saatavilla on eri versioita eri alueille ja kielille, ja myös [sokeat](#accessibility-for-users-aaps-who-are-partially-or-completely-blind) voivat käyttää AAPS:ää.

#### 9) Tuki
Mikään automatisoitu insuliinin annostelujärjestelmä ei ole täydellinen. Kaupallisissa ja avoimen lähdekoodin järjestelmissä on monia samoja häiriöitä sekä tiedonsiirrossa että tilapäisissä laitevioissa. Tukea on saatavilla AAPS-käyttäjien yhteisöltä Facebookissa, Discordissa ja GitHubissa. He ovat suunnitelleet ja kehittäneet **AAPS**:n ja käyttävät sitä eri puolilla maailmaa. Kaupallisille APS-järjestelmille on myös Facebook-tukiryhmiä sekä klinikoiden ja valmistajien tukea. Kannattaa jutella näiden järjestelmien käyttäjien tai entisten käyttäjien kanssa ja kysyä heidän kokemuksiaan yleisistä häiriöistä, koulutusohjelman laadusta ja jatkuvan tuen tasosta.

#### 10) Ennustettavuus, läpinäkyvyys ja turvallisuus
**AAPS** on läpinäkyvä, looginen ja ennustettava, minkä vuoksi voi olla helpompi huomata, milloin jokin asetus on väärin, ja korjata se. Näet tarkalleen, mitä järjestelmä tekee ja miksi, ja voit asettaa sen toimintarajat. Näin hallinta (ja vastuu) on sinun käsissäsi. Tämä voi antaa käyttäjälle luottamusta ja paremmat yöunet.

#### 11) Pääsy edistyneisiin ominaisuuksiin kehitysversioiden (dev) kautta, mukaan lukien full closed loop
Tämä **AAPS**-dokumentaatio keskittyy **AAPS**:n yleisesti käytettyyn **”master”**-haaraan. Tutkimus- ja kehitystyötä tehdään kuitenkin jatkuvasti. Kokeneemmat käyttäjät voivat halutessaan tutustua **development**-haaran kokeellisiin ominaisuuksiin. Kehitystyö keskittyy keinoihin, joilla päästään täyteen closed loop -toimintaan (ateriabolusta _ym._ ei tarvitse antaa), ja yleisesti siihen, että elämä tyypin 1 diabeteksen kanssa olisi mahdollisimman helppoa.

#### 12) Mahdollisuus osallistua itse jatkokehitykseen
Tyypin 1 diabetes voi olla hyvin turhauttava ja eristävä sairaus. Voi olla todella palkitsevaa hallita omaa diabetesteknologiaansa ja voida ”antaa eteenpäin” auttamalla muita heidän matkallaan heti, kun itse edistyy. Voit kouluttaa itseäsi, löytää esteet ja etsiä uusia kehitysaskeleita sekä jopa osallistua niiden ja dokumentaation tekemiseen. Yhteisössä on muita, joilla on sama tavoite ja joiden kanssa voit vaihtaa ideoita ja tehdä yhteistyötä. Tämä on #WeAreNotWaiting-liikkeen ydin.

## Miten AAPS eroaa pistoshoidosta (MDI) ja open loop -käytöstä?

Monipistoshoidossa (MDI, (a) alla olevassa **kuvassa 2**) pistetään yleensä kerran päivässä pitkävaikutteista insuliinia (_esim._ Tresiba) ja aterioilla tai korjauksiin nopeammin vaikuttavaa insuliinia (_esim._ Novorapid, Fiasp). Pumppuhoidossa ilman looppia (b) pumppu annostelee nopeavaikutteista insuliinia basaalina ennalta ohjelmoiduilla tasoilla, ja aterioille tai korjauksiin annetaan boluksia pumpun kautta. Loopin perusajatus on, että loop-sovellus käyttää sensorin glukoositietoja ja käskee pumpun lopettaa insuliinin annostelun, kun se ennustaa verensokerisi olevan laskemassa liian matalaksi, ja antamaan lisäinsuliinia, jos glukoosiarvosi nousevat ja niiden ennustetaan nousevan liian korkeiksi (c). Vaikka kuva on todellisuuteen verrattuna yksinkertaistettu, sen tarkoitus on näyttää eri tapojen keskeiset erot. Erittäin hyvä glukoositasapaino on mahdollista saavuttaa millä tahansa näistä kolmesta tavasta.

![21-06-23 AAPS glucose MDI etc](../images/basic-overview-mdi-open-and-closed-loop.png)


**Kuva 2**. Perusyleiskuva: (a) monipistoshoito (MDI), (b) open loop -pumppuhoito ja (c) hybrid closed loop -pumppuhoito.

## Miten AAPS eroaa muista loop-järjestelmistä?

25. kesäkuuta 2023 alkaen saatavilla on neljä merkittävää avoimen lähdekoodin closed loop -järjestelmää: [OpenAPS](https://openaps.readthedocs.io/), **AAPS**, [Loop](https://loopkit.github.io/loopdocs/#what-is-loop) ja [Trio](https://triodocs.org) (aiemmin FreeAPS X). Eri järjestelmien ominaisuudet näkyvät alla olevassa taulukossa:


| Laitetyyppi | Nimi                                                                       | [AAPS](https://wiki.aaps.app)               | [Loop](https://loopkit.github.io/loopdocs/) | [Open APS](https://openaps.readthedocs.io/en/latest/) | [Trio](https://triodocs.org)                |
| ----------- | -------------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------- | ----------------------------------------------------- | ------------------------------------------- |
| Puhelin     | Android                                                                    | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| Puhelin     | iPhone                                                                     | ![ei saatavilla](../images/unavailable.png) | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| Rig         | pieni tietokone (1)                                                        | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png) | ![saatavilla](../images/available.png)                | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [Dana I](../CompatiblePumps/DanaRS-Insulin-Pump.md)                        | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| PUMPPU      | [Dana RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)                       | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| PUMPPU      | [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)                         | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [Omnipod (Dash)](../CompatiblePumps/OmnipodDASH.md)                        | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| PUMPPU      | [Omnipod (Eros)](../CompatiblePumps/OmnipodEros.md)                        | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| PUMPPU      | [Diaconn G8](../CompatiblePumps/DiaconnG8.md)                              | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [EOPatch 2](../CompatiblePumps/EOPatch2.md)                                | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [Medtrum TouchCare Nano 200U](../CompatiblePumps/MedtrumNano.md)           | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| PUMPPU      | [Medtrum TouchCare 300U](../CompatiblePumps/MedtrumNano.md)                | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| PUMPPU      | [Roche Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)               | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [Roche Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)              | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [Vanhemmat Medtronic-pumput](../CompatiblePumps/MedtronicPump.md)          | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)                | ![saatavilla](../images/available.png)      |
| PUMPPU      | [Equil 5.3](../CompatiblePumps/Equil5.3.md)                                | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [CareLevo](../CompatiblePumps/CareLevo.md)                                 | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| PUMPPU      | [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)                          | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| CGM         | [Dexcom G7/One+/Stelo](../CompatibleCgms/DexcomG7.md)                      | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| CGM         | [Dexcom One](../CompatibleCgms/DexcomG6.md)                                | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| CGM         | [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                 | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)                | ![saatavilla](../images/available.png)      |
| CGM         | [Libre 3/3+](../CompatibleCgms/Libre3.md)                                  | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| CGM         | [Libre 2/2+](../CompatibleCgms/Libre2.md)                                  | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| CGM         | [Libre 1](../CompatibleCgms/Libre1.md)                                     | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| CGM         | [Eversense](../CompatibleCgms/Eversense.md)                                | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png)           | ![saatavilla](../images/available.png)      |
| CGM         | [MM640g/MM630g](../CompatibleCgms/MM640g.md)                               | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| CGM         | [PocTech](../CompatibleCgms/PocTech.md)                                    | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| CGM         | [Ottai](../CompatibleCgms/OttaiM8.md)                                      | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| CGM         | [Syai Tag](../CompatibleCgms/SyaiTagX1.md)                                 | ![saatavilla](../images/available.png)      | ![ei saatavilla](../images/unavailable.png) | ![ei saatavilla](../images/unavailable.png)           | ![ei saatavilla](../images/unavailable.png) |
| CGM         | [Nightscout verensokerilähteenä](../CompatibleCgms/CgmNightscoutUpload.md) | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)      | ![saatavilla](../images/available.png)                | ![saatavilla](../images/available.png)      |

_Taulukon huomautukset:_
1. **Rig** on pieni tietokone ilman näyttöä, jota kuljetat mukanasi. Yksi tuettu laitetyyppi on Intel Edison + Explorer Board ja toinen Raspberry Pi + Explorer HAT tai Adafruit RFM69HCW Bonnet. Ensimmäiset APS-järjestelmät perustuivat tähän ratkaisuun, koska matkapuhelimilla ei voitu ajaa tarvittavia algoritmeja. Näiden järjestelmien käyttö on vähentynyt, koska käyttöönotto matkapuhelimissa on helpottunut ja puhelimissa on valmiina näyttö. Intel on myös lopettanut Intel Edisonin myynnin. Erinomaiset OpenAPS-algoritmit **oref0** ja **oref1** ovat nyt osa AAPS:ää ja Triota.


Terveydenhuollon ammattilaiset kirjoittivat terveydenhuollon ammattilaisille kansainvälisen, vertaisarvioidun konsensuslausuman, joka sisältää käytännön ohjeita avoimen lähdekoodin loopin käytöstä. Se julkaistiin johtavassa lääketieteellisessä lehdessä vuonna 2022: [_Lancet Diabetes Endocrinol_, 2022; 10: 58–74](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/)(_1_). Se kannattaa lukea (myös diabetesklinikkasi kannattaa), ja siinä tiivistetään eri avoimen lähdekoodin hybridi closed loop -järjestelmien tärkeimmät tekniset erot.

Järjestelmästä on vaikea saada ”tuntumaa” käyttämättä sitä tai juttelematta sen käyttäjien kanssa, joten ota rohkeasti yhteyttä muihin Facebookissa tai Discordissa ja kysy. Useimpien mielestä **AAPS** on uskomattoman kehittynyt verrattuna muihin hybridi closed loop -järjestelmiin (erityisesti kaupallisiin järjestelmiin), ja siinä on valtava määrä yllä käsiteltyjä muokattavia asetuksia ja ominaisuuksia. Joidenkin mielestä tämä voi tuntua aluksi hieman ylivoimaiselta, mutta kaikkia mahdollisuuksia ei tarvitse tutkia kerralla. Voit edetä niin hitaasti tai nopeasti kuin haluat, ja apua on saatavilla joka vaiheessa.


## Käyttääkö AAPS tekoälyä tai jotain oppivaa algoritmia?

**AAPS**:n nykyisessä versiossa (4.0) ei ole koneoppimisalgoritmeja, monimuuttujaisia insuliinivastemalleja eikä tekoälyä. Järjestelmän toiminta on siis avointa ja läpinäkyvää, ja sen voivat ymmärtää paitsi asiantuntijat myös lääkärit ja potilaat. Se tarkoittaa myös, että jos aikataulusi vaihtelee voimakkaasti (esimerkiksi stressaavasta työviikosta rentouttavaan lomaan) ja tarvitset todennäköisesti selvästi eri määrän insuliinia, voit heti vaihtaa **AAPS**:n käyttämään heikompaa/vahvempaa mukautettua profiilia. ”Oppiva järjestelmä” tekee tämän säädön puolestasi automaattisesti, mutta insuliinin annostelun mukautuminen kestää todennäköisesti kauemmin.

(which-system-is-right-for-me-or-my-dependent)=
## Mikä järjestelmä sopii minulle tai läheiselle, jonka hoidosta vastaan?

Käytännössä järjestelmän valintaa rajoittaa usein se, mikä pumppu sinulla jo on tai minkä voit saada hoitopaikastasi, sekä puhelinvalintasi (Apple vai Android). Jos sinulla ei vielä ole pumppua, sinulla on eniten järjestelmävaihtoehtoja. Teknologia kehittyy jatkuvasti: pumppujen valmistus lopetetaan ja uusia pumppuja ja sensoreita tulee markkinoille. Useimmat avoimen lähdekoodin järjestelmät toimivat yleisimpien sensorien (Libre ja Dexcom) kanssa, tai ne mukautetaan nopeasti toimimaan uusien sensorien kanssa noin vuoden kuluessa niiden julkaisusta (pienellä viiveellä turvallisuus- ja vakaustestauksen vuoksi).

Useimmat **AAPS**-käyttäjät kertovat, että aika tavoitealueella on pidentynyt, HbA1c laskenut ja elämänlaatu parantunut, kun järjestelmä voi säätää basaalitasoja automaattisesti yöllä unen aikana. Tämä pätee useimpiin hybrid closed loop -järjestelmiin. Jotkut pitävät hyvin yksinkertaisesta järjestelmästä, jota ei voi juuri muokata (jolloin saatat suosia kaupallista järjestelmää), ja toiset pitävät tällaista hallinnan puutetta hyvin turhauttavana (jolloin saatat suosia avoimen lähdekoodin järjestelmää). Jos sinulla (tai hoitamallasi läheisellä) on vasta todettu diabetes, yleinen polku on totutella ensin monipistoshoitoon (MDI) ja glukoosisensoriin, siirtyä sitten pumppuun, jota voi käyttää loopin kanssa, ja siirtyä sen jälkeen **AAPS**:ään. Jotkut (etenkin pienet lapset) voivat kuitenkin siirtyä suoraan pumppuun.

On tärkeää huomata, että **AAPS**-käyttäjän on oltava aktiivinen ja selvitettävä ja korjattava ongelmat itse yhteisön avulla. Tämä on hyvin erilainen ajattelutapa kuin kaupallista järjestelmää käytettäessä. **AAPS**:n kanssa käyttäjällä on enemmän hallintaa mutta myös vastuuta, ja hänen on oltava sinut sen kanssa.

## Onko AAPS:n kaltaisten avoimen lähdekoodin järjestelmien käyttö turvallista?

### AAPS-järjestelmän turvallisuus
Tarkempi kysymys on luultavasti ”onko se turvallista **verrattuna** nykyiseen insuliinin annostelutapaani?”, koska mikään insuliinin annostelutapa ei ole riskitön. **AAPS**:ssä on monia tarkistuksia ja varmistuksia. Tuoreessa [artikkelissa](https://www.liebertpub.com/doi/epub/10.1089/dia.2019.0375) tutkittiin **AAPS**:n käyttöä tietokonesimulaatiossa, mikä oli tehokas tapa testata objektiivisesti järjestelmän turvallisuutta ja tehoa. Yleisemmin tuhannet ihmiset ympäri maailmaa käyttävät avoimen lähdekoodin automatisoituja insuliinin annostelujärjestelmiä, ja käyttö yleistyy maailmanlaajuisesti.

Mikä tahansa radioyhteyttä käyttävä laite voidaan hakkeroida, ja tämä pätee myös insuliinipumppuun, jota ei käytetä loopin kanssa. Tällä hetkellä emme tiedä kenenkään yrittäneen vahingoittaa ketään hakkeroimalla hänen diabetekseen liittyviä lääkinnällisiä laitteitaan. Tällaisilta riskeiltä voi kuitenkin suojautua monella tavalla:

1.  Rajoita pumpun asetuksissa sekä sallittu maksimibolus että tilapäisen basaalin maksimiasetukset määriin, joita pidät turvallisimpina. Nämä ovat ehdottomia rajoja, joita emme usko kenenkään vihamielisen hakkerin pystyvän kiertämään.

2.  Ota CGM-hälytykset käyttöön sekä korkeille että matalille arvoille.

3.  Seuraa insuliinin annostelua verkossa. Nightscoutin käyttäjät voivat asettaa lisähälytyksiä monenlaisiin tilanteisiin, myös sellaisiin, jotka ovat paljon todennäköisempiä kuin vihamielinen hyökkäys. Korkeiden ja matalien arvojen lisäksi Nightscout voi näyttää diagnostisia tietoja, joilla voi varmistaa, että pumppu toimii halutulla tavalla, kuten nykyisen aktiivisen insuliinin (IOB), pumpun tilapäisten basaalien historian ja pumpun bolushistorian. Sen voi myös asettaa varoittamaan käyttäjiä ennakolta ei-toivotuista tilanteista, kuten ennustetuista korkeista ja matalista arvoista, vähäisestä insuliinimäärästä säiliössä ja pumpun pariston tyhjenemisestä.

Jos insuliinipumppuusi kohdistettaisiin vihamielinen hyökkäys, nämä keinot pienentäisivät riskiä merkittävästi. Jokaisen mahdollisen **AAPS**-käyttäjän on punnittava **AAPS**:n käyttöön liittyviä riskejä verrattuna jonkin muun järjestelmän käytön riskeihin.

#### Verensokerin hallinnan liian nopeaan parantamiseen liittyvät turvallisuusnäkökohdat

HbA1c:n nopea lasku ja parempi verensokerin hallinta kuulostavat houkuttelevilta. Keskimääräisen verensokerin laskeminen _liian nopeasti_ minkä tahansa closed loop -järjestelmän käyttöönoton yhteydessä voi kuitenkin aiheuttaa pysyviä vaurioita, myös silmiin, sekä kivuliaan neuropatian (hermovaurion), joka ei koskaan parane. Nämä vauriot voi välttää yksinkertaisesti laskemalla arvoja hitaammin. Jos HbA1c-arvosi on tällä hetkellä koholla ja olet siirtymässä AAPS:ään (tai mihin tahansa muuhun closed loop -järjestelmään), keskustele tästä mahdollisesta riskistä hoitotiimisi kanssa ennen aloittamista ja sopikaa yhdessä aikataulusta. Yleisempää tietoa glukoosiarvojen turvallisesta laskemisesta sekä linkkejä lääketieteelliseen kirjallisuuteen on turvallisuusosiossa [täällä](#preparing-safety-first).

#### Laitteisiin, tarvikkeisiin ja muihin lääkkeisiin liittyvä lääketieteellinen turvallisuus

Käytä keinohaimaloopissa testattua, täysin toimivaa FDA- tai CE-hyväksyttyä insuliinipumppua ja CGM:ää. Näihin osiin tehdyt laitteisto- tai ohjelmistomuutokset voivat aiheuttaa odottamatonta insuliinin annostelua, mikä on käyttäjälle merkittävä riski. Jos löydät tai sinulle tarjotaan rikkinäisiä, muunneltuja tai itse tehtyjä insuliinipumppuja tai CGM-näyttölaitteita, älä käytä niitä AAPS-järjestelmän rakentamiseen.

Käytä alkuperäisiä tarvikkeita, kuten asettimia, kanyyleja ja insuliinisäiliöitä, jotka pumppusi ja CGM:si valmistaja on hyväksynyt. Testaamattomat tai muokatut tarvikkeet voivat tehdä CGM-arvoista epätarkkoja ja aiheuttaa virheitä insuliinin annostelussa. Väärin annosteltu insuliini on erittäin vaarallista – älä leiki hengelläsi muokkaamalla tarvikkeitasi.

Älä käytä SGLT2:n estäjiä (gliflotsiineja) **AAPS**:ää käyttäessäsi, koska ne laskevat verensokeria arvaamattomasti. Tämän vaikutuksen yhdistäminen järjestelmään, joka pienentää basaalitasoja nostaakseen verensokeria, on vaarallista. Lisätietoja on pääasiallisessa [turvallisuusosiossa](#preparing-safety-first).

(introduction-how-can-i-approach-discussing-aaps-with-my-clinical-team)=
## Miten voin ottaa AAPS:n puheeksi hoitotiimini kanssa?

Käyttäjiä kannustetaan kertomaan lääkärilleen aikomuksestaan käyttää **AAPS**:ää. Älä pelkää keskustella avoimesti diabetestiimisi kanssa, jos aiot käyttää **AAPS**:ää (tai mitä tahansa muuta OS-AID-looppia). Avoimuus ja luottamus potilaan ja lääkärin välillä on ensiarvoisen tärkeää.

### Ehdotettu toimintatapa:
Aloita keskustelu lääkärisi kanssa ja selvitä, kuinka hyvin hän tuntee diabetesteknologian, kuten CGM:t, pumput, hybridiloopit ja kaupalliset loop-järjestelmät, ja millainen asenne hänellä on niihin. Lääkärisi/endokrinologisi pitäisi tuntea perusteknologia ja olla valmis keskustelemaan kanssasi alueellaan saatavilla olevien kaupallisten loop-tuotteiden viimeaikaisesta kehityksestä.

#### Paikallinen ennakkotapaus

Kysy lääkäriesi/endokrinologiesi näkemyksiä OS-AID-loopista _vs._ kaupallisista loop-järjestelmistä ja arvioi heidän tietämystään tällä alueella. Tuntevatko he **AAPS**:n, ja voivatko he kertoa sinulle hyödyllisiä kokemuksia työskentelystä OS-AID-looppia käyttävien potilaiden kanssa?

Kysy, onko hoitotiimilläsi potilaita, jotka jo käyttävät OS-AID-looppia. Potilaan tietosuojan vuoksi lääkärit eivät voi antaa sinulle muiden potilaiden tietoja ilman heidän suostumustaan. Jos kuitenkin haluat, **voit** pyytää heitä antamaan **sinun** yhteystietosi OS-AID-looppia jo käyttävälle potilaalle, jos lääkäri arvelee, että tulisitte hyvin juttuun, ja kertoa, että potilas saa mielelläsi ottaa sinuun yhteyttä ja keskustella OS-AID-loopista. Lääkärien ei ole pakko tehdä tätä, mutta jotkut tekevät sen mielellään, koska he ymmärtävät vertaistuen merkityksen tyypin 1 diabeteksen hoidossa. Voi myös olla hyödyllistä tavata paikallisia ystävällisiä OS-AID-loopin käyttäjiä. Tämä on tietysti sinun päätöksesi, eikä se ole välttämätöntä.

#### Kansallinen ja kansainvälinen ennakkotapaus

Jos sinusta tuntuu, ettei hoitotiimisi tue loopin käyttöä **AAPS**:n kanssa, seuraavista keskustelun aiheista voi olla apua:

a) **AAPS**-järjestelmän ovat suunnitelleet potilaat ja heidän omaisensa. Se on suunniteltu ennen kaikkea turvalliseksi, mutta se perustuu myös potilaiden syvälliseen kokemukseen. **AAPS**-käyttäjiä on tuhansia ympäri maailmaa. Siksi klinikkasi potilaiden joukossa on todennäköisesti muitakin, jotka käyttävät OS-AID-looppia (tiesivätpä he siitä tai eivät).

b) Tuore vertaisarvioitu ohjeistus, joka julkaistiin kansainvälisesti johtavassa lääketieteellisessä lehdessä [The Lancet](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/pdf/nihms-1765784.pdf)(_1_), on vahvistanut, että OS-AID-loopit ovat **turvallisia** ja **tehokkaita parantamaan diabeteksen hoitotasapainoa**, mukaan lukien aikaa tavoitealueella. Johtavissa lehdissä, kuten [Nature](https://doi.org/10.1038/d41586-023-02648-9)(_3_), julkaistaan säännöllisesti artikkeleita, jotka tuovat esiin OS-AID-loop-yhteisön edistysaskeleita.

c) **AAPS**:n käyttöönotto tarkoittaa _asteittaista_ siirtymistä ”open” loop -pumppuhoidosta low-glucose suspend -vaiheen kautta hybrid ”closed” loop -käyttöön suorittamalla joukon tehtäviä. Kyseessä on siis jäsennelty ohjelma, jossa käyttäjän on osoitettava osaamisensa jokaisessa vaiheessa ja hienosäädettävä perusasetuksensa (basaali, ISF ja ICR) ennen kuin hän voi sulkea loopin.

d) OS-AID-yhteisö tarjoaa sinulle teknistä tukea GitHubissa, Discordissa ja suljetuissa Facebook-ryhmissä.

e) Voit tuoda vastaanotolle **sekä CGM- että insuliinin loop-/pumppuhoitotiedot** yhdistettyinä raportteina (Nightscoutin tai Tidepoolin kautta) joko tulostettuina tai näytöltä (jos otat mukaan kannettavan tietokoneen tai tabletin). Kun CGM- ja insuliinitiedot ovat yhdessä, lääkärisi voi käyttää aikansa tehokkaammin raporttiesi läpikäyntiin, ja se helpottaa edistymisesi arviointia.

f) Jos hoitotiimisi vastustaa edelleen voimakkaasti, anna lääkärillesi tulosteet tässä tekstissä linkitetyistä viiteartikkeleista ja anna hänelle linkki **AAPS**:n lääkäreille tarkoitettuun osioon: [Terveydenhuollon ammattilaisille – yleinen johdanto ja opas **AAPS**:ään](../UsefulLinks/ClinicianGuideToAaps.md)

#### Muiden lääkärien tuki OS-AID-loopille

Lehdessä [Lancet Diabetes Endocrinology](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/)(_1_) julkaistu artikkeli (jonka yhteisvetäjinä toimivat King’s ja Guy’s and St Thomas’ NHS Foundation Trust sekä tohtori Sufyan Hussain, diabetologian erikoislääkäri (consultant diabetologist) ja King’sin honorary senior lecturer Lontoosta) tarjoaa:

a) **Vakuutus** ammattilaisille siitä, että OS-AID-keinohaimajärjestelmät / avoin lähdekoodi ovat ”turvallinen ja tehokas hoitovaihtoehto” tyypin 1 diabetekseen, sekä ohjeita suosituksiin, keskusteluihin, tukeen ja dokumentointiin;

b) **Tunnustus** siitä, että avoimen lähdekoodin automatisoidut insuliinin annostelujärjestelmät (”AID”) voivat pidentää aikaa tavoitealueella (TIR) ja samalla vähentää verensokerin vaihtelua sekä hypo- ja hyperglykemiajaksojen määrää eri ikäryhmissä, sukupuolissa ja yhteisöissä;

c) **Suositus**, että terveydenhuollon ammattilaisten tulee **tukea** tyypin 1 diabetesta sairastavia potilaita tai heidän omaisiaan, jotka päättävät hoitaa diabetestaan avoimen lähdekoodin AID-järjestelmällä;

d) Suositus, että terveydenhuollon ammattilaisten tulee pyrkiä perehtymään kaikkiin hoitovaihtoehtoihin, joista voi olla hyötyä potilaille, myös saatavilla oleviin avoimen lähdekoodin AID-järjestelmiin.  Jos terveydenhuollon ammattilaisilla ei ole resursseja perehtyä asiaan tai heillä on juridisia tai viranomaismääräyksiin liittyviä huolia, heidän tulee harkita **yhteistyötä muiden terveydenhuollon ammattilaisten kanssa**, joilla resursseja on;

e) Korostus siitä, että kaikilla CGM:n käyttäjillä tulee olla aina reaaliaikainen ja avoin pääsy **omiin terveystietoihinsa**

f) Korostus siitä, että näille avoimen lähdekoodin järjestelmille ei ole tehty samoja viranomaisarviointeja kuin kaupallisesti saatavilla oleville lääketieteellisille teknologioille, eikä niille ole kaupallista teknistä tukea. **Laajaa yhteisön tukea on kuitenkin saatavilla**; ja

g) Suositus, että **sääntelyä ja lainsäädäntöä** tulee päivittää, jotta on selvää, että tällaisten avoimen lähdekoodin järjestelmien eettinen ja tehokas käyttö hoidossa sallitaan.

Toinen artikkeli lehdessä [Medical Law International, 2021](http://pure-oai.bham.ac.uk/ws/files/120241375/0968533221997510.pdf)(_4_) korostaa myös, että Yhdistyneen kuningaskunnan General Medical Councilin ”consent guidance” -ohjeistus painottaa vahvasti lääkärin ja potilaan yhteistä päätöksentekoa. Lääkärin tulee selittää OS-AID APS:n mahdolliset hyödyt, riskit, rasitteet ja haittavaikutukset, ja hän voi suositella tiettyä vaihtoehtoa painostamatta potilasta.

Viime kädessä potilas punnitsee näitä tekijöitä sekä mahdollisia muita kuin kliinisiä asioita, jotka koskevat häntä, ja päättää, minkä hoitovaihtoehdon hän hyväksyy, jos minkään.

Jos lääkäri huomaa vastaanotolla, että hänen potilaansa käyttää OS-AID-järjestelmää, häntä ei vapauteta velvollisuudesta seurata potilasta pelkästään siksi, ettei hän määrännyt potilaan käyttämää teknologiaa; lääkärien on jatkettava potilaiden seurantaa.

Lääkäreitä ei (ainakaan Yhdistyneessä kuningaskunnassa) ole kielletty määräämästä lääkkeitä, joilla ei ole myyntilupaa, ja he voivat käyttää kliinistä harkintaansa. Heidän tulee siksi käyttää kliinistä harkintaansa päättäessään, sopiiko OS-AID APS tietylle potilaalle, ja keskustella potilaan kanssa siitä, mitä he pitävät sen hyvinä ja huonoina puolina.

#### Yllä mainitut artikkelit sekä muita hyödyllisiä linkkejä ja kannanottoja on lueteltu alla:

1. Open-source automated insulin delivery: international consensus statement and practical guidance for health-care professionals [_Lancet Diabetes Endocrinol_, (2022) _10_, 58–74](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8720075/)
2. [In Silico Trials of an Open-Source Android-Based Artificial Pancreas: A New Paradigm to Test Safety and Efficacy of Do-It-Yourself Systems, 2020](https://www.liebertpub.com/doi/epub/10.1089/dia.2019.0375)
3. A DIY ‘bionic pancreas’ is changing diabetes care — what's next? [_Nature_ (2023), _620_, 940-941](https://doi.org/10.1038/d41586-023-02648-9)
4. Prescribing unapproved medical devices? The case of DIY artificial pancreas systems [_Medical law international_, (2021), _21_, 42-68](http://pure-oai.bham.ac.uk/ws/files/120241375/0968533221997510.pdf)
5. [Berlin Institute of Health position statement, 2022](https://www.bihealth.org/en/notices/do-it-yourself-solutions-for-people-with-diabetes-are-safe-and-recommended)
6. Do-It-Yourself Automated Insulin Delivery: A Health-care Practitioner User’s Guide (Diabetes Canadan kannanotto ja opas) [_Canadian Journal of Diabetes_ (2023), _47_, E8, 389-397](https://www.canadianjournalofdiabetes.com/article/S1499-2671(23)00138-7/fulltext)
7.  Alankomaat (EN/NL) – lääkäreille – [how to help people on open source automated insulin delivery systems](https://www.diabetotech.com/blog/how-to-help-people-on-open-source-automated-insulin-delivery-systems)
8. First Use of Open-Source Automated Insulin Delivery AndroidAPS in Full Closed-Loop Scenario: Pancreas4ALL Randomized Pilot Study [_Diabetes Technol. Ther._, 25, _5_, 2023](https://www.liebertpub.com/doi/pdf/10.1089/dia.2022.0562?casa_token=D13eFx5vCwwAAAAA:MYvO8hChbViXVJFgov1T11RXBPx2N_wOMThLHwl3TVUxbCuANegPrIFRC5R5VXx_S71FoQYW-qg)
9. Pre-school and school-aged children benefit from the switch from a sensor-augmented pump to an AndroidAPS hybrid closed loop: A retrospective analysis [_Pediatr. Diabetes_ 2021, _22_, 594-604. 2021](https://onlinelibrary.wiley.com/doi/epdf/10.1111/pedi.13190)
10. OPEN-hankkeen tulokset; EU-rahoitteinen hanke ”Outcomes of Patient’s Evidence with Novel, Do-it-Yourself Artificial Pancreas Technology” (https://www.open-diabetes.eu/publications)



## Miksi en voi vain ladata AAPS:ää ja ottaa sitä heti käyttöön?

**AAPS**-sovellusta ei ole saatavilla Google Playsta – sinun on juridisista syistä rakennettava se itse lähdekoodista. **AAPS**:llä ei ole myyntilupaa, eli minkään maan viranomainen ei ole hyväksynyt sitä. **AAPS**:n käyttö katsotaan lääketieteelliseksi kokeeksi, jonka teet itsellesi, ja se tapahtuu käyttäjän omalla vastuulla.

Järjestelmän käyttöönotto vaatii kärsivällisyyttä, päättäväisyyttä ja teknisen osaamisen asteittaista kartuttamista. Kaikki tiedot ja tuki löytyvät tästä dokumentaatiosta, muualta verkosta tai muilta, jotka ovat jo tehneet sen. Tuhannet ihmiset ympäri maailmaa ovat onnistuneesti rakentaneet **AAPS**:n ja käyttävät sitä nyt.

**AAPS**:n kehittäjät suhtautuvat turvallisuuteen erittäin vakavasti ja haluavat, että muilla on hyvä kokemus **AAPS**:n käytöstä. Siksi on välttämätöntä, että jokainen käyttäjä (tai omainen, jos käyttäjä on lapsi):

- tekee (build) AAPS-järjestelmän itse ja käy läpi **Tehtävät**, jotta hänellä on kohtuullisen hyvät henkilökohtaiset asetukset ja hän ymmärtää **AAPS**:n toiminnan perusteet siihen mennessä, kun hän ”sulkee loopin”;

- varmuuskopioi järjestelmänsä viemällä ja tallentamalla tärkeät tiedostot (kuten keystore- ja asetusten .json-tiedoston) turvalliseen paikkaan, jotta järjestelmän voi tarvittaessa ottaa nopeasti uudelleen käyttöön;

- päivittää uudempiin master-versioihin sitä mukaa kuin niitä julkaistaan; ja

- ylläpitää ja valvoo järjestelmää varmistaakseen, että se toimii oikein.

## Miten AAPS-järjestelmä on yhteydessä muihin laitteisiin ja palveluihin?

**Kuvassa 3 (alla)** on yksi esimerkki **AAPS**-järjestelmästä käyttäjälle, joka ei tarvitse seuraajia, jotka olisivat vuorovaikutuksessa järjestelmän kanssa. Myös muita avoimen lähdekoodin ohjelmistoja ja alustoja, joita kuvassa ei näytetä, voidaan liittää järjestelmään.

![21-06-23 AAPS connectivity no followers](../images/AAPS-connectivity-no-followers.png)


**Kuva 4 (alla)** näyttää **AAPS**-järjestelmän kaikki mahdollisuudet käyttäjälle, jolla on seuraajia ja jonka järjestelmää on seurattava ja säädettävä etänä (kuten tyypin 1 diabetesta sairastavalla lapsella). Myös muita avoimen lähdekoodin ohjelmistoja ja alustoja, joita kuvassa ei näytetä, voidaan liittää järjestelmään.

![21-06-23 AAPS overview with followers](../images/AAPS-overview-with-followers.png)

## Miten AAPS:ää kehitetään ja parannetaan jatkuvasti?

Useimmat **AAPS**-käyttäjät käyttävät AAPS:n täysin testattua **master**-versiota, joka on testattu virheiden ja ongelmien varalta ennen sen julkaisemista yhteisölle. Kulisseissa kehittäjät kokeilevat uusia parannuksia ja testaavat niitä **AAPS**:n kehittäjäversioissa (**dev**) yhdessä käyttäjäyhteisön kanssa, joka on valmis päivittämään virheenkorjauksia lyhyelläkin varoitusajalla. Jos parannukset toimivat hyvin, ne julkaistaan uutena **AAPS**:n ”master”-versiona. Jokaisesta uudesta master-julkaisusta ilmoitetaan Facebook-ryhmässä, jotta tavalliset **AAPS**-käyttäjät voivat lukea siitä ja päivittää uuteen master-versioon.

Jotkut kokeneet ja itsevarmat **AAPS**-käyttäjät tekevät kokeiluja uusilla teknologioilla ja **AAPS**-sovelluksen dev-versioilla. Niistä voi olla kiinnostavaa lukea vähemmän seikkailunhaluisille käyttäjille, joiden ei tarvitse tehdä kokeiluja itse! Näistä kokeiluista kerrotaan yleensä myös Facebook-ryhmässä.

Voit lukea lisää joistakin näistä kokeiluista ja keskusteluista uusista teknologioista täältä:

Tim Street [https://www.diabettech.com/](https://www.diabettech.com/)

David Burren [https://bionicwookie.com/](https://bionicwookie.com/)

## Kuka voi hyötyä AAPS:stä?

| Käyttäjätyyppi                                 |
| ---------------------------------------------- |
| ✔️ tyypin 1 diabeetikko                        |
| ✔️ tyypin 1 diabeetikon omainen tai vanhempi   |
| ✔️ sokeat tyypin 1 diabeetikot                 |
| ✔️ *lääkärit ja terveydenhuollon ammattilaiset |

Yllä olevassa taulukossa oletetaan, että käyttäjällä on sekä jatkuvan glukoosinseurannan laite (CGM) että insuliinipumppu.

*Kaikki **AAPS**:n tiedot voidaan antaa terveydenhuollon ammattilaisten käyttöön tiedonjakoalustojen kautta. Näihin kuuluu Nightscout, joka tallentaa ja näyttää reaaliaikaisesti CGM-tiedot, insuliinin annostelun, hiilihydraattimerkinnät, ennusteet ja asetukset. Nightscoutin tietoihin kuuluu päivä- ja viikkoraportteja, jotka voivat tukea terveydenhuollon ammattilaisten ja tyypin 1 diabetesta sairastavien potilaiden keskusteluja tarkemmilla tiedoilla glukoositasapainosta ja mahdollisista käyttäytymiseen liittyvistä seikoista.

(accessibility-for-users-aaps-who-are-partially-or-completely-blind)=

### Saavutettavuus AAPS-käyttäjille, jotka ovat heikkonäköisiä tai sokeita

#### AAPS:n päivittäinen käyttö:
Sokeat voivat käyttää AAPS:ää. Android-laitteiden käyttöjärjestelmässä on TalkBack-niminen ohjelma. Sen avulla näyttöä voi käyttää puhepalautteen avulla osana käyttöjärjestelmää. TalkBackin avulla voit käyttää sekä älypuhelintasi että AAPS:ää näkemättä näyttöä.

#### AAPS-sovelluksen rakentaminen:
Käyttäjänä rakennat AAPS-sovelluksen Android Studiossa. Monet käyttävät tähän Microsoft Windowsia, jossa on TalkBackia vastaava näytönlukuohjelma. Koska Android Studio on Java-sovellus, ”Java Access Bridge” -komponentti on otettava käyttöön Ohjauspaneelissa (Control Panel). Muuten tietokoneen näytönlukuohjelma ei puhu Android Studiossa.

Tapa riippuu käyttöjärjestelmästäsi. Alla on kuvattu kaksi tapaa:

1) Kirjoita Windowsin Käynnistä-valikon hakukenttään ”Ohjauspaneeli” (Control Panel) ja avaa se Enter-näppäimellä. Avautuu ”Kaikki ohjauspaneelin kohteet” (All Control Panel Items).

Avaa ”Helppokäyttökeskus” (Ease of Access Centre).

Avaa sitten ”Käytä tietokonetta ilman näyttöä” (Use computer without a display) Enter-näppäimellä.

Valitse kohdassa **Kuule teksti ääneen luettuna** (Hear text read aloud) **Ota Lukija käyttöön** (turn on narrator) ja **Ota äänikuvaus käyttöön** (turn on audio display) ja napsauta sitten **Käytä** (apply).

tai:

2) Paina Windows-näppäintä, kirjoita hakukenttään ”Ohjauspaneeli” (Control Panel) ja avaa se Enter-näppäimellä. Avautuu ”Kaikki ohjauspaneelin kohteet” (All Control Panel Items).

Paina E-kirjainta päästäksesi kohtaan ”Helppokäyttökeskus” (Ease of Access Centre) ja avaa se Enter-näppäimellä.

Avaa sitten ”Käytä tietokonetta ilman näyttöä” (Use computer without a display) Enter-näppäimellä.

Sieltä löydät alareunasta valintaruudun ”Enable Java Access Bridge”; valitse se.

Valmis, sulje vain ikkuna! Näytönlukuohjelman pitäisi nyt toimia.



Kiinnostaako sinua, miten AAPS:n käyttöönotto aloitetaan? Tutustu [valmistautumista](../Getting-Started/PreparingForAaps.md) käsittelevään osioon.
