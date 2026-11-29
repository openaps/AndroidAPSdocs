# UKK loopin käyttäjille

Kysymysten lisääminen UKK:hon: noudata näitä [ohjeita](../SupportingAaps/HowToEditTheDocs.md)

## Yleistä

### Voinko vain ladata AAPS:n asennustiedoston?

Ei. AAPS:lle ei ole ladattavaa APK-tiedostoa. Sinun on [rakennettava](../SettingUpAaps/BuildingAaps.md) se itse. Syy on tämä:

AAPS:llä ohjataan pumppua ja annetaan insuliinia. Euroopan nykyisten säännösten mukaan kaikki luokkiin IIa tai IIb luokitellut järjestelmät ovat lääkinnällisiä laitteita, jotka tarvitsevat viranomaishyväksynnän (CE-merkinnän). Se edellyttää useita tutkimuksia ja hyväksyntöjä. Sääntelemättömän laitteen jakelu on laitonta. Samanlaisia säännöksiä on muuallakin maailmassa.

Säännös ei koske vain myyntiä (eli sitä, että jostakin saa rahaa), vaan kaikkea jakelua (myös ilmaiseksi antamista). Ainoa tapa käyttää sovellusta näiden säännösten puitteissa on rakentaa lääkinnällinen laite itse itselleen.

Siksi APK-tiedostoja ei ole saatavilla.

(FAQ-how-to-begin)=

### Miten aloitan?

Aloita sivulta [Valmistautuminen AAPS:n käyttöön](../Getting-Started/PreparingForAaps.md): se käy kaiken alla olevan läpi tarkemmin.

Ensin sinun on **hankittava loop-kelpoiset laitteet**:

* [yhteensopiva insuliinipumppu](../Getting-Started/CompatiblePumps.md), 
* [Android-älypuhelin](../Getting-Started/Phones.md) (AAPS ei tue Applen iOS:ää – voit tutustua [iOS Loop](https://loopkit.github.io/loopdocs/) -järjestelmään) ja
* [jatkuvan glukoosinseurannan järjestelmä](../Getting-Started/CompatiblesCgms.md). 

Toiseksi sinun on **otettava käyttöön ohjelmisto-osat**: [AAPS](../SettingUpAaps/BuildingAaps.md), [CGM/FGM-lähde](../Getting-Started/CompatiblesCgms.md) ja [raportointipalvelin](../SettingUpAaps/SettingUpTheReportingServer.md).

Kolmanneksi sinun on opittava ja **ymmärrettävä OpenAPS:n viitesuunnitelma (reference design), jotta voit tarkistaa hoitoparametrisi**. Closed loopin perusperiaate on, että [basaalitasosi ja hiilihydraattisuhteesi](../SettingUpAaps/YourAapsProfile.md) ovat oikeat. Kaikki suositukset olettavat, että basaalitarpeesi on katettu ja että näkemäsi nousut tai laskut johtuvat muista tekijöistä (liikunta, stressi jne.), jotka siksi vaativat kertaluonteisia muutoksia. Muutoksia, joita closed loop voi turvallisuuden vuoksi tehdä, on rajoitettu (katso suurin sallittu tilapäinen basaalitaso [OpenAPS Reference Design](https://openaps.org/reference-design/) -kuvauksesta). Siksi et halua tuhlata sallittua annostelua väärän perusbasaalin korjaamiseen. Jos esimerkiksi saat usein matalia tilapäisiä basaaleja ennen ateriaa, basaaliasi pitää todennäköisesti säätää. Voit käyttää [Autotunea](#autotune-how-autotune-calculates-adjustments), joka käy läpi suuren määrän tietoja ja ehdottaa, pitääkö basaaleja ja/tai ISF:ää säätää ja miten, sekä pitääkö hiilihydraattisuhdetta muuttaa. Voit myös testata ja asettaa basaalisi [perinteisellä tavalla](https://integrateddiabetes.com/basal-testing/).

### Mitä käytännön asioita loopin käytössä on?

#### Salasanasuojaus

Jos et halua, että asetuksiasi voi muuttaa helposti, voit suojata ne salasanalla, PIN-koodilla tai puhelimen biometrisellä tunnistuksella (sormenjälki, kasvot). Avaa **Asetukset** > **Suojaus** > **Asetusten suojaus** ja valitse suojauksen tyyppi. Samassa paikassa voit suojata myös koko sovelluksen tai pelkät bolukset. Katso lisätietoja kohdasta [Asetusten suojaus](#Preferences-settings-protection).

#### Android Wear -älykellot

Jos annat bolukset tai muutat asetuksia AAPS:n kellosovelluksella, jokainen pyyntö on vahvistettava kellossa: lähettämisen jälkeen kello näyttää yhteenvedon ja **VAHVISTA**-painikkeen. Katso [AAPS:n käyttö Wear OS -älykellolla](../RemoteFeatures/RemoteControlWearOS.md).

(FAQ-disconnect-pump)=

#### Pumpun irrottaminen

Jos irrotat pumpun suihkun, kylvyn, uinnin, liikunnan tai muun toiminnan ajaksi, sinun on kerrottava AAPS:lle, ettei insuliinia anneta, jotta IOB pysyy oikeana.

Pumpun voi irrottaa AAPS:n päänäkymän [loop-kuvakkeella](#AapsScreens-loop-status): paina sitä ja valitse **Irrota pumppu** ja tarvitsemasi kesto. Jos toiminta kestää suunniteltua kauemmin, paina kuvaketta uudelleen ja valitse uusi kesto: pumppua ei tarvitse ensin yhdistää uudelleen. Katso kohdasta [Pumpun irrottaminen suihkun tai liikunnan ajaksi](#pumps-cannulas-disconnecting), miten vältät insuliinin puutteen pitkien irrotusten aikana.

#### Suositukset eivät perustu vain yhteen CGM-lukemaan

Turvallisuuden vuoksi suositukset eivät perustu yhteen CGM-lukemaan vaan keskimääräiseen muutokseen (delta). Jos lukemia jää välistä, voi siksi kestää hetken tietojen palattua, ennen kuin AAPS alkaa taas loopata.

#### Lisälukemista

Useissa blogeissa on hyviä vinkkejä, jotka auttavat ymmärtämään loopin käytännön käyttöä. Osa niistä ei ole enää verkossa: alla olevat linkit, joissa on merkintä ”archived copy”, avaavat Internet Archiveen tallennetun kopion.

    * [Fine-tuning Settings](https://web.archive.org/web/20171029031305/http://seemycgm.com/2017/10/29/fine-tuning-settings/) See my CGM (archived copy)
    * [Why DIA matters](https://web.archive.org/web/20231130035027/http://seemycgm.com/2017/08/09/why-dia-matters/) See my CGM (archived copy)
    * [Limiting meal spikes](https://diyps.org/2016/07/11/picture-this-how-to-do-eating-soon-mode/) #DIYPS
    * [Hormones and autosens](https://web.archive.org/web/20170902081839/http://seemycgm.com/2017/06/06/hormones-2/) See my CGM (archived copy)
    

(what-emergency-equipment-is-recommended-to-take-with-me)= (FAQ-emergency-equipment)=

### Mitä varavarusteita mukana kannattaa pitää?

Mukanasi on oltava samat varavarusteet kuin kenellä tahansa muulla insuliinipumppua käyttävällä tyypin 1 diabeetikolla. Kun käytät AAPS:ää loopina, on erittäin suositeltavaa, että mukanasi tai lähelläsi on seuraavat lisävarusteet:

* Varavirtalähde ja kaapelit älypuhelimen, kellon ja (tarvittaessa) BT-lukijan tai Link-laitteen lataamiseen
* Pumpun paristot
* Pääsy varmuuskopioihisi sekä puhelimessa että pilvessä (esim. Google Drive, Dropbox), jotta voit ottaa AAPS:n uudelleen käyttöön toisessa puhelimessa (katso [Varmuuskopioiden luominen ja palauttaminen](../Maintenance/ExportImportSettings.md)): 
  * AAPS:n ja muiden käyttämiesi sovellusten (esim. xDrip, Juggluco, BYODA) nykyinen [APK](../SettingUpAaps/BuildingAaps.md).
  * keystore-tiedostosi (APK:n rakentamisesta) ja sen salasana,
  * uusimmat asetusten vientitiedostosi AAPS:stä ja muista sovelluksistasi,
  * **AAPS**-pääsalasanasi: et voi tuoda asetustiedostoa ilman sitä. Jos unohdit sen, katso [Miten pääsalasanan voi nollata?](#FAQ-reset-master-password)

(FAQ-organize-backups)=

#### Miten järjestän varmuuskopioni?

Vie asetukset hyvin säännöllisesti: jokaisen podin tai säiliön vaihdon jälkeen, kun olet muuttanut profiiliasi, kun olet suorittanut tehtävän, jos vaihdat pumppua… Vaikka mikään ei muuttuisi, vie asetukset kerran kuukaudessa. Säilytä useita vanhoja vientitiedostoja.

**AAPS** voi tehdä tämän puolestasi: se voi viedä asetuksesi automaattisesti (esimerkiksi [automaatiolla](#ExportImportSettings-Automating-Settings-Export) jokaisen podin vaihdon jälkeen) ja tallentaa viennin suoraan pilvikansioon (Google Drive). Katso [Varmuuskopioiden luominen ja palauttaminen](../Maintenance/ExportImportSettings.md).

### Miten CGM/FGM-sensorin voi kiinnittää turvallisesti ja varmasti?

Voit teipata sen. Yleisimpiin CGM-järjestelmiin on saatavilla useita valmiiksi rei'itettyjä ”overpatch”-suojatarroja (hae Googlesta, eBaysta tai Amazonista). Jotkut loopin käyttäjät käyttävät edullisempaa tavallista kinesioteippiä tai rocktapea.

Voit kiinnittää sen. Voit myös ostaa olkavarteen kiinnitettäviä nauhoja, jotka pitävät CGM/FGM-sensorin paikallaan (hae Googlesta, eBaysta tai Amazonista).

## APS-algoritmi

### Miksi OpenAPS AMA näyttää ”dia: 3”, vaikka profiilissani on eri DIA?

Kun **OpenAPS AMA** on valittu kohdassa **Kokoonpano** > **APS**, **Avaa lisäosa** näyttää algoritmille lähetetyt tiedot. Sen **Profiili**-osiossa `dia` on aina 3.0 tai vähemmän:

![OpenAPS AMA -lisäosan näkymä, jossa profiilitiedoissa on dia 3.0](../images/screens/openaps_ama_plugin.png)

AMA:ssa DIA ei oikeastaan tarkoita ”insuliinin vaikutusaikaa”. Se on parametri, joka ennen liittyi DIA:han. Nyt se tarkoittaa ”missä ajassa korjauksen pitäisi olla valmis”. Sillä ei ole mitään tekemistä IOB:n laskennan kanssa. OpenAPS SMB:ssä tätä parametria ei enää tarvita.

## Muut asetukset

### Nightscout-asetukset

(FAQ-nsclient-blocked)=

#### AAPSClient (tai AAPS) ei lähetä tietoja: ”Blocked by…”. Mitä voin tehdä?

NSClientin tila näyttää, miksi tietoja ei lähetetä:

* **Estetty yhteysasetusten vuoksi**: yhteysasetukset eivät salli nykyistä yhteyttä. Esimerkiksi käytät mobiilidataa, mutta vain Wi-Fi on sallittu, tai et ole yhteydessä mihinkään sallituista Wi-Fi-verkoista (SSID).
* **Estetty latausasetusten vuoksi**: yhteysasetukset sallivat synkronoinnin vain puhelimen latautuessa (tai vain akkuvirralla), eikä niin ole juuri nyt.
* **Ei yhteyttä**: puhelimella ei ole internetyhteyttä.

Tarkista [NSClientin yhteysasetukset](#Preferences-nsclient): **Käytä mobiilidataa**, **Käytä verkkovierailua**, **Käytä WiFi-yhteyttä**, **WiFi SSID**, **Synkronoi akkuvirralla** ja **Synkronoi latauksen aikana**.

### CGM-asetukset

(FAQ-advanced-filtering)=

#### Miksi AAPS sanoo ”SMB aina ja hiilihydraattien jälkeen poistettu käytöstä, koska aktiivinen verensokerilähde ei tue edistynyttä suodatusta”?

**Ota SMB aina käyttöön** ja **Ota SMB käyttöön hiilihydraattien jälkeen** ovat käytettävissä vain [luotetun verensokeritietojen lähteen](#GettingStarted-TrustedBGSource) kanssa: sensorin ja CGM-sovelluksen, joka pystyy kertomaan **AAPS**:lle, mistä sensorista lukemat tulevat. Kaikilla muilla verensokerilähteillä **AAPS** poistaa nämä kaksi asetusta käytöstä ja näyttää tämän viestin. Tarkista luotettujen lähteiden luettelo ja jos sensorisi on siinä, varmista, että käytät jotakin sille mainituista CGM-sovelluksista. Katso myös [Verensokeritietojen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md).

### Pumppu

#### Paristot

Loopin käyttö voi kuluttaa pumpun paristoa tavallista käyttöä nopeammin, koska järjestelmä on Bluetoothin kautta yhteydessä pumppuun paljon useammin kuin käsin pumppua käyttävä. Paristo kannattaa vaihtaa 25 %:n kohdalla, koska silloin tiedonsiirto alkaa vaikeutua. Voit asettaa pumpun paristolle varoitushälytyksiä Nightscout-sivustosi PUMP_WARN_BATT_P-muuttujalla. Keinoja pidentää pariston käyttöikää:

* lyhennä aikaa, jonka LCD-näyttö pysyy päällä (pumpun asetusvalikossa)
* lyhennä aikaa, jonka taustavalo pysyy päällä (pumpun asetusvalikossa)
* valitse ilmoitusasetukseksi piippaus värinän sijaan (pumpun asetusvalikossa)
* paina pumpun painikkeita vain uudelleenlatausta varten, ja katso koko historia, pariston varaus ja säiliön insuliinimäärä AAPS:stä.
* Joissakin puhelimissa AAPS-sovellus suljetaan usein energian säästämiseksi tai RAM-muistin vapauttamiseksi. Kun AAPS alustetaan uudelleen jokaisen käynnistyksen yhteydessä, se muodostaa Bluetooth-yhteyden pumppuun ja lukee uudelleen nykyisen basaalitason ja bolushistorian. Tämä kuluttaa virtaa. Voit selvittää, tapahtuuko näin, ottamalla käyttöön asetuksen **Kirjaa sovelluksen käynnistys** NSClientin kohdassa **Lisäasetukset**: Nightscout saa tapahtuman jokaisesta AAPS:n uudelleenkäynnistyksestä, mikä helpottaa ongelman seuraamista. Voit vähentää tätä poistamalla akun optimoinnin käytöstä AAPS:ltä, jotta puhelin lakkaa sulkemasta sitä: katso [akun säästöasetukset](#FAQ-battery-savings) alempaa.
* puhdista pariston navat alkoholipyyhkeellä, jotta niihin ei jää valmistuksesta peräisin olevaa vahaa tai rasvaa.
* [Dana R/RS -pumpuissa](../CompatiblePumps/DanaRS-Insulin-Pump.md) käynnistys ottaa paristosta suuren virran tarkoituksella rikkoakseen passivointikalvon (joka estää energian hukkaa varastoinnin aikana), mutta se ei aina riko kalvoa täysin. Joko poista paristo ja aseta se takaisin 2–3 kertaa, kunnes näytössä näkyy 100 %, tai käytä paristoavainta oikosulkeaksesi pariston hetkeksi ennen asettamista: kosketa sillä molempia napoja sekunnin murto-osan ajan.
* katso myös lisävinkkejä [eri paristotyypeille](#Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)

#### Säiliön ja kanyylin vaihtaminen

Säiliö vaihdetaan suoraan pumpussa, ja sitten vaihto kirjataan **AAPS**:ään. Noudata vaiheittaista [ohjetta pumpun säiliön ja kanyylin vaihtamiseen](#pumps-cannulas-changing-reservoir-and-cannula).

### Taustakuva

AAPS-taustakuvan puhelimeesi löydät [puhelinsivulta](#Phones-phone-wallpaper).

### Päivittäinen käyttö

Monet alla kuvatuista tapauksista voi valmistella kerran [tilanteena](#scenes): esiasetuksena, joka vaihtaa profiilin, tilapäisen tavoitteen ja muut asetukset yhdellä napautuksella. **AAPS** tarjoaa valmiita malleja, esimerkiksi *Liikunta*, *Uni*, *Alkoholi* tai *Kylpeminen*.

#### Hygienia

(what-to-do-when-taking-a-shower-or-bath)=

##### Mitä tehdä suihkun tai kylvyn aikana?

Voit irrottaa pumpun suihkun tai kylvyn ajaksi. Et ehkä tarvitse sitä tänä lyhyenä aikana, mutta sinun pitää kertoa AAPS:lle, että olet irrottanut pumpun, jotta IOB-laskelmat pysyvät oikeina. Katso [yllä oleva kuvaus](#FAQ-disconnect-pump). [Tilannepohja](#scenes) *Kylpeminen* tekee tämän puolestasi.

#### Työ

Työstäsi riippuen voit käyttää työpäivinä eri hoitoparametreja. Loopin käyttäjänä sinun kannattaa harkita [profiilin vaihtoa](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) tavallista työpäivääsi varten. Voit esimerkiksi vaihtaa yli 100 %:n profiiliin, jos työsi on vähemmän fyysistä (esim. istumatyö), tai alle 100 %:n profiiliin, jos olet aktiivinen ja jaloillasi koko päivän. Voit myös harkita korkeaa tai matalaa tilapäistä tavoitetta tai [profiilisi ajansiirtoa](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile), kun teet töitä paljon tavallista aiemmin tai myöhemmin tai jos teet vuorotyötä. Voit myös luoda toisen profiilin (esim. ”koti” ja ”työpäivä”) ja tehdä päivittäin profiilin vaihdon siihen profiiliin, jota todella tarvitset, tai tallentaa työpäivän asetukset [tilanteena](#scenes).

### Vapaa-ajan toiminta

(FAQ-sports)=

#### Liikunta

Sinun on muutettava ennen looppia käyttämiäsi liikuntatottumuksia. Jos syöt vain yhden tai useamman liikuntaa varten tarkoitetun hiilihydraattiannoksen kuten ennenkin, closed loop -järjestelmä tunnistaa ne ja korjaa ne vastaavasti.

Sinulla olisi siis enemmän aktiivisia hiilihydraatteja, mutta samaan aikaan loop toimisi vastaan ja antaisi insuliinia.

Kun käytät looppia, kokeile näitä vaiheita:

* Tee [profiilin vaihto](#ProfileSwitch-change-percentage) alle 100 %:iin: napauta profiilin nimeä päänäkymässä, napauta pyöreää **▶**-painiketta ja aseta sitten **Prosenttiosuus** ja **Kesto**.
* Aseta [liikunnan tilapäinen tavoite](#TempTargets-activity-temp-target) tavallista tavoitettasi korkeammaksi. Kun prosenttiosuus on alle 100 % ja kesto on asetettu, samassa **Aktivoi**-näkymässä on **Tilapäinen tavoite / Aktiivisuus** -kytkin, joka käynnistää molemmat kerralla.
* Jos käytät SMB:tä, varmista, että [”Ota SMB käyttöön korkealla tilapäisellä tavoitteella”](#Open-APS-features-enable-smb-with-high-temp-targets) ja [”Ota SMB aina käyttöön”](#Open-APS-features-enable-smb-always) ovat pois päältä.

Näiden asetusten tekeminen ennen ja jälkeen on tärkeää. Tee muutokset ajoissa ennen liikuntaa ja ota huomioon lihasten glykogeenivarastojen täyttymisen vaikutus.

[Tilannepohjat](#scenes) *Liikunta* ja *Liikunnan jälkeinen yö* kokoavat nämä asetukset yhteen, joten voit käynnistää ne yhdellä napautuksella. Jos liikut säännöllisesti samaan aikaan (esim. kuntosalin ryhmäliikuntatunti), voit harkita [automaatiota](../DailyLifeWithAaps/Automations.md), joka käynnistää profiilin vaihdon ja tilapäisen tavoitteen tai tilanteen. Sijaintiin perustuva automaatio voisi myös olla vaihtoehto, mutta se vaikeuttaa ennakkoon valmistautumista.

Profiilin vaihdon prosenttiosuus, liikunnan tilapäisen tavoitteen arvo ja paras ajankohta muutoksille ovat yksilöllisiä. Kun etsit itsellesi sopivaa arvoa, aloita varovaisesti (aloita pienemmällä prosenttiosuudella ja korkeammalla tilapäisellä tavoitteella).

#### Seksi

Voit irrottaa pumpun ollaksesi ”vapaa”, mutta sinun pitää kertoa siitä AAPS:lle, jotta IOB-laskelmat pysyvät oikeina. Katso [yllä oleva kuvaus](#FAQ-disconnect-pump).

#### Alkoholin juominen

Alkoholin juominen on riskialtista closed loop -tilassa, koska algoritmi ei pysty ennustamaan alkoholin vaikuttamaa verensokeria oikein. Sinun on löydettävä oma tapasi hoitaa tämä käyttämällä seuraavia AAPS:n toimintoja:

* poistamalla closed loop -tilan käytöstä ja hoitamalla diabetesta käsin tai
* asettamalla korkeita tilapäisiä tavoitteita ja poistamalla UAM:n käytöstä, jotta loop ei kasvata IOB:tä ilmoittamattoman aterian vuoksi, tai
* tee [profiilin vaihto](#ProfileSwitch-change-percentage) selvästi alle 100 %:iin 

[Tilannepohja](#scenes) *Alkoholi* on lähtökohta, jota voit muokata oman tapasi mukaan.

Kun juot alkoholia, sinun on aina seurattava CGM:ää, jotta voit välttää hypoglykemian syömällä hiilihydraatteja.

#### Nukkuminen

##### Miten voin käyttää looppia yöllä ilman matkapuhelinverkon ja Wi-Fin säteilyä?

Monet käyttäjät laittavat puhelimen yöksi lentokonetilaan. Jos haluat loopin tukevan sinua nukkuessasi, toimi näin (tämä toimii vain, jos CGM-sovelluksesi toimii samassa puhelimessa kuin AAPS, kuten xDrip, Juggluco tai BYODA; se EI toimi, jos saat verensokerilukemat Nightscoutin kautta):

1. Laita puhelin lentokonetilaan.
2. Odota, kunnes lentokonetila on päällä.
3. Laita Bluetooth päälle.

Et nyt vastaanota puheluita etkä ole yhteydessä internetiin. Loop toimii kuitenkin edelleen.

Joillakin on ollut ongelmia paikallisen lähetyksen (local broadcast) kanssa (AAPS ei saa verensokeriarvoja xDripistä), kun puhelin on lentokonetilassa. Avaa xDripissä Settings > Inter-app settings > Identify receiver ja kirjoita `info.nightscout.androidaps`.

![xDrip Basic Inter-app Settings Identify receiver](../images/xDrip_InterApp_NS.png)

Jos haluat yöksi eri asetukset (esimerkiksi korkeamman tavoitteen), [tilannepohja](#scenes) *Uni* on hyvä lähtökohta.

#### Matkustaminen

##### Miten toimia aikavyöhykkeiden vaihtuessa?

Dana R- ja Dana R Korean -pumpuilla sinun ei tarvitse tehdä mitään. Muiden pumppujen osalta katso lisätietoja sivulta [Aikavyöhykkeen vaihto ja kesäaika](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md).

### Lääketieteelliset aiheet

#### Sairaalahoito

Jos haluat kertoa AAPS:stä ja DIY-loopista hoitotiimillesi, voit tulostaa [terveydenhuollon ammattilaisille tarkoitetun AAPS-oppaan](../UsefulLinks/ClinicianGuideToAaps.md).

#### Käynti endokrinologin vastaanotolla

##### Raportit

Voit joko näyttää Nightscout-raporttisi (https://YOUR-NS-SITE.com/report) tai katsoa [Nightscout Reporter](https://nightscout-reporter.zreptil.de/) -työkalua.

## Discordissa usein kysyttyjä kysymyksiä ja niiden vastauksia...

### Ongelmaani ei ole tässä luettelossa.

Katso [Mistä saan apua AAPS:n kanssa](../GettingHelp/WhereCanIGetHelp.md). Jos löysit ratkaisun itse, **muistuta meitä lisäämään se tähän luetteloon!**

### Rakentaminen ja asentaminen

(FAQ-build-errors)=

#### Minulla on ongelmia tai virheitä sovelluksen rakentamisessa.

Tarkista vianmäärityssivu sille tavalle, jolla rakennat **AAPS**:n (katso [AAPS:n rakentaminen](../SettingUpAaps/BuildingAaps.md)):

* rakentaminen selaimessa: [Selainrakennuksen vianmääritys](#aaps-ci-troubleshooting),
* rakentaminen Android Studiolla: [Android Studion vianmääritys](../GettingHelp/TroubleshootingAndroidStudio.md).

(FAQ-build-error-file-name-too-long)=

#### Rakennusvirhe: file name too long

Tämä virhe voi ilmetä, kun rakennat Android Studiolla: rakentaminen pysähtyy virheeseen, jonka mukaan tiedostonimi on liian pitkä. Mahdollisia ratkaisuja: Siirrä lähdekoodi kansioon, joka on lähempänä aseman juurikansiota (esim. ”C:\src\AndroidAPS”).

Android Studiossa: Varmista, että ”Gradle” on lopettanut synkronoinnin ja indeksoinnin, kun olet avannut projektin ja hakenut muutokset GitHubista. Suorita Build->Clean Project ennen kuin teet Rebuild Project -toiminnon. Suorita File->Invalidate Caches ja käynnistä Android Studio uudelleen.

(FAQ-running-dev-version)=

#### Hälytys: Käytössä dev-versio. Closed loop on poistettu käytöstä

**AAPS** näyttää tämän viestin, kun käytät kehitysversiota (dev) ilman engineering mode -tilaa: dev-versiossa closed loop toimii vain engineering mode -tilassa.

Dev-versio on tarkoitettu testaamiseen, ei varsinaiseen loopin käyttöön: lue [Dev-haara](../AdvancedOptions/DevBranch.md) ennen kuin jatkat.

Engineering mode -tilan käyttöönotto:

1. Lisää tiedosto nimeltä `engineering_mode` AAPS-kansiosi alikansioon `extra` (kansio, jonka valitsit ohjatussa käyttöönotossa, yleensä `AAPS/extra`). Mikä tahansa tiedosto käy, kunhan sen nimi on oikea.
2. Käynnistä **AAPS** uudelleen, jotta se löytää tiedoston.

Vihje: Tee kopio olemassa olevasta lokitiedostosta ja nimeä se uudelleen nimellä ”engineering_mode” (huom: ei tiedostopäätettä!).

### Tehtävät

#### Olen jumissa tehtävässä ja tarvitsen apua.

Lue ensin [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md). Jos olet edelleen jumissa, ota kuvakaappaus kysymyksestä ja vastauksista ja julkaise ne Discordin AAPS-kanavalla. Muista kertoa, mitkä vaihtoehdot valitsit (tai jätit valitsematta) ja miksi. Saat vihjeitä ja apua, mutta vastaukset sinun on löydettävä itse.

### Asetukset, salasanat ja varmuuskopiot

(FAQ-reset-master-password)=

#### Miten pääsalasanan voi nollata?

Jos unohdit pääsalasanasi, voit nollata sen pumppusi sarjanumeroksi:

1. Luo tyhjä tiedosto nimeltä `PasswordReset` (ei tiedostopäätettä) AAPS-kansiosi alikansioon `extra` (yleensä `AAPS/extra`).
2. Käynnistä **AAPS** uudelleen. Pumpun on oltava yhdistettynä: **AAPS** näyttää ”Odotetaan pumppua…” ja sen on luettava pumpun sarjanumero 30 sekunnin kuluessa.
  
  Käynnistä uudelleen sulkemalla **AAPS** kohdasta **valikko** (☰) > **Poistu** ja avaamalla se sitten uudelleen. **AAPS** etsii tiedostoa vain, kun se käynnistyy alusta. Näytön sulkeminen tai sovelluksen pyyhkäiseminen pois ei riitä, koska **AAPS** jatkaa toimintaansa taustalla. Jos ”Odotetaan pumppua…” ei tule näkyviin, käytä **AAPS**:n Androidin **Sovelluksen tiedot** -näkymässä **Pakota lopetus** -toimintoa tai käynnistä puhelin uudelleen. Myös nykyisen **AAPS**-APK:n asentaminen uudelleen asennetun sovelluksen päälle toimii: asetukset säilyvät.

3. **AAPS** näyttää ”Salasana asetettu!”: pääsalasanasi on nyt **pumpun sarjanumero**. `PasswordReset`-tiedosto poistetaan automaattisesti.

4. Avaa **Asetukset** > **Suojaus** > **Pääsalasana** ja aseta uusi salasana.

Jos pumppua ei tavoiteta ajoissa, mikään ei muutu: tarkista pumpun yhteys ja yritä uudelleen.

Tämä nollaa vain pääsalasanan. Asetusten, sovelluksen tai boluksen salasanaa tai PIN-koodia ei nollata, mutta voit aina käyttää niiden sijaan pääsalasanaa.

    {admonition} Vanhat asetustiedostot
    :class: warning
    Vanhalla pääsalasanalla viedyt asetustiedostot voi tuoda vain sillä vanhalla salasanalla.

(FAQ-where-are-settings-files)=

#### Mistä löydän asetustiedostot?

Asetustiedostot tallennetaan sen AAPS-kansion alikansioon `preferences`, jonka valitsit [ohjatussa käyttöönotossa](#SetupWizard-StoragePermission) (esimerkiksi `/internal storage/AAPS/preferences`). Jos olet määrittänyt pilvikansion (Google Drive), viennit voidaan tallentaa myös sinne. Katso [Varmuuskopioiden luominen ja palauttaminen](../Maintenance/ExportImportSettings.md).

VAROITUS: Älä kadota salasanaasi, sillä ilman sitä et voi tuoda salattua asetustiedostoa!

(FAQ-import-settings-earlier-versions)=

#### Miten tuon asetukset AAPS:n aiemmista versioista AAPS v3:een tai v4:ään?

Voit tuoda (AAPS v3:ssa tai v4:ssä) vain asetuksia, jotka on viety AAPS v2.8x:llä tai sitä uudemmalla. Jos käytit AAPS:n versiota, joka on vanhempi kuin v2.8x, tai sinun on käytettävä v2.8x:ää vanhempia asetusvientejä, sinun on ensin asennettava AAPS v2.8. Tuo v2.x:n vanhemmat asetukset v2.8:aan. Kun olet tarkistanut, että kaikki on kunnossa, voit viedä asetukset v2.8:sta. Asenna nykyinen AAPS-versio ja tuo siihen v2.8:n asetukset.

Jos käytät samaa avainta vanhan ja uuden version rakentamiseen, sinun ei tarvitse edes tuoda asetuksia. Voit asentaa uuden version vanhan päälle.

Uusia tehtäviä on lisätty. Sinun on suoritettava ne.

(FAQ-delete-treatments)=

#### Mistä voin poistaa hoitoja?

Avaa **valikko** (☰) ja valitse **Hoitohistoria**. Valitse merkintä painamalla sitä pitkään, napauta tarvittaessa muita merkintöjä ja napauta sitten **roskakori**kuvaketta ja vahvista. Katso [Hoitohistoria](#aaps-screens-treatments).

### Puhelin- ja yhteysongelmat

(FAQ-aaps-stops)=

#### AAPS pysähtyy joka päivä suunnilleen samaan aikaan.

* Google Play Protect voi sulkea **AAPS**:n joka aamu joissakin puhelimissa. Jos näin käy, avaa Google Playn asetukset ja poista **Google Play Protect** käytöstä.
* Tarkista, onko puhelimessa ”siivous”-sovelluksia (esim. CCleaner) ja poista ne.
* Poista kaikki akun optimoinnit käytöstä **AAPS**:ltä (katso [akun säästöasetukset](#FAQ-battery-savings) alempaa).

(FAQ-battery-savings)=

#### Miten akun säästöasetukset määritetään?

Puhelimesi voi keskeyttää **AAPS**:n ja siihen liittyvät sovellukset (CGM-sovellus, Bluetooth), kun et käytä sitä. Silloin **AAPS** ei voi tehdä työtään, ja Bluetooth-yhteydet sensoriin ja pumppuun (tai RileyLinkiin) voivat katketa, mikä aiheuttaa ”Pumppu ei ole tavoitettavissa” -hälytyksiä ja tiedonsiirtovirheitä.

Poista akun optimointi käytöstä **AAPS**:ltä, CGM-sovellukseltasi (esim. xDrip) ja Bluetooth-järjestelmäsovellukselta. Tapa riippuu puhelimen merkistä, mallista ja Android-versiosta:

* katso Pixel-, Samsung- ja Huawei-puhelimille [Akun optimointi](#generaltroubleshooting-android-related-issues),
* avaa **AAPS**:ssä **valikko** (☰) > **Tietoja** ja napauta **Don't kill my app?**, tai muille merkeille käy sivustolla [Don't kill my app](https://dontkillmyapp.com/).

Jos et ole varma, aiheuttavatko akun säästöasetukset ongelmasi, voit tilapäisesti poistaa kaikki puhelimen akun säästöasetukset käytöstä: akku tyhjenee nopeammin, mutta näet nopeasti, katoaako ongelma.

(FAQ-pump-unreachable-alerts)=

#### Pumppu ei ole tavoitettavissa -hälytyksiä useita kertoja päivässä tai yöllä.

Puhelimesi saattaa keskeyttää **AAPS**:n tai jopa Bluetoothin, jolloin yhteys pumppuun tai RileyLinkiin katkeaa (katso [akun säästöasetukset](#FAQ-battery-savings) yllä).

Voit myös muuttaa, milloin hälytys annetaan: paina päänäkymän oikeassa yläkulmassa olevaa **Asetukset**-kuvaketta (ratas) ja valitse sitten **Paikalliset hälytykset** > **Pumpun yhteyskatkon raja** (30–300 minuuttia). Tarkista pumppusi sivu: joillakin on suositusarvo, esim. 120 minuuttia [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) -pumpulle.

(FAQ-link-unresponsive)=

#### Link-laite, pumppu tai podi ei vastaa (RL/OL/EmaLink…)

Joissakin puhelimissa Bluetooth-yhteys Link-laitteisiin (RL/OL/EmaLink) katkeilee.

Joissakin Link-laitteet eivät vastaa (AAPS sanoo niiden olevan yhdistettyinä, mutta Link-laitteet eivät tavoita pumppua tai pysty ohjaamaan sitä).

Kokeile ensin pumppunäkymän **Nollaa RileyLink** -painiketta (katso pumppusi sivu: [Medtronic](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump), [Omnipod Eros](#OmnipodEros-reset-rileylink-config-notes)). Jos tämä ei auta, helpoin tapa saada kaikki osat toimimaan yhdessä on:

1. Sammuta Link-laite.
2. Sulje **AAPS** (**valikko** (☰) > **Poistu**).
3. Paina **AAPS**-kuvaketta pitkään, avaa Androidin **Sovelluksen tiedot**, napauta **Pakota lopetus** ja sitten **Tallennustila** > **Tyhjennä välimuisti** (ÄLÄ tyhjennä tallennustilaa/tietoja!).
4. Harvoin jotkin puhelimet on tässä vaiheessa käynnistettävä uudelleen. Voit kokeilla ilman uudelleenkäynnistystä.
5. Käynnistä Link-laite.
6. Käynnistä **AAPS**.
7. Napauta pumppunäkymässä **Yhdistä RileyLink pariksi** ja valitse Link-laitteesi uudelleen.

### Etäohjaus

(FAQ-aapsclient)=

#### AAPSClient-etäsovelluksen määrittäminen ja käyttö

**AAPSClient** on erillinen sovellus, jolla omainen voi seurata ja ohjata **AAPS**:ää etänä. **AAPS** v4:stä lähtien **AAPS**:n ohjaaminen AAPSClientista vaatii, että sovellukset yhdistetään kerran pariksi. Katso:

* [AAPSClient-sovellus](#aapsclient-app): asentaminen, ensimmäinen käynnistys ja yhdistäminen pariksi,
* [Master ↔ Client -ohjaus](#client-master-control): mitä voi ohjata ja miten yhdistäminen pariksi toimii,
* [AAPSClient älykellossa](#remotecontrol-smartwatches).

(FAQ-hardened-mode)=

#### Nightscout-sivustolla syöttämiäni hoitoja ei oteta käyttöön

Kyseessä on [kovennettu tila](#client-master-control-hardened-mode). Kun client-ohjaus on päällä – aina yksinkertaisessa tilassa – **AAPS** ottaa vastaan muutoksia vain pariksi yhdistetyiltä clienteilta, ei Nightscout-sivustolta eikä muista sovelluksista. Syötä ne sen sijaan pariksi yhdistetyssä **AAPSClient**-sovelluksessa.

### Hälytykset ja varoitukset

#### Minulla on punainen varoitusmerkki (punainen kolmio) / AAPS ei ota closed loopia käyttöön / Loop jää LGS-tilaan / minulla oli keltainen kolmio

Verensokerilähteen pikakuvakkeen punainen varoitusmerkki on AAPS:n turvaominaisuus. Katso koko selitys kohdasta [Verensokerin varoitusmerkki](#aaps-screens-bg-warning-sign).

Alapalkin verensokerilähteen pikakuvakkeessa oleva punainen varoitusmerkki (vanhempien versioiden punainen kolmio) tarkoittaa, että sinulla on kaksinkertaisia verensokeriarvoja eikä AAPS pysty laskemaan muutoksia (delta) tarkasti. Closed loop vaihtuu **Low Glucose Suspend** -tilaan: se edelleen pienentää tai keskeyttää basaaliasi suojatakseen sinua matalilta arvoilta, mutta ei anna korjausinsuliinia. Varoituksen poistamiseksi sinun on poistettava yksi verensokeriarvo jokaisesta kaksinkertaisesta arvosta. Avaa [verensokerilähteen näkymä](#aaps-screens-bg-source) napauttamalla pikakuvaketta: kaksoiskappale on korostettu punaisella. Paina pitkään yhtä poistettavaa riviä, valitse yksi rivi kustakin kaksinkertaisesta parista ja napauta roskakorikuvaketta. Sinun on ehkä nollattava AAPS:n tietokannat, jos kaksinkertaisia verensokeriarvoja on liikaa. Tässä tapauksessa menetät myös tilastot, IOB:n, COB:n ja valitun profiilin.

Kun varoitus on poistunut, AAPS ei palaa itsestään **Closed Loop** -tilaan. Paina päänäkymän loop-kuvaketta ja valitse uudelleen **Closed Loop**.

Ongelman mahdollinen syy: xDrip ja/tai NS täydentää verensokeriarvoja jälkikäteen (backfill).

Vanhempien versioiden keltainen kolmio tarkoitti epävakaata viivettä verensokerilukemien välillä (lukemia ei saatu säännöllisesti 5 minuutin välein tai lukemia puuttui). Tätä tapahtuu usein Libren kanssa tai G6-lähettimen vaihdon jälkeen. **AAPS** 4 ei enää näytä sitä: se laskee arvot uudelleen taustalla, ja loop toimii oikein.

### Omnipod DASH

(FAQ-move-dash-pod)=

#### Voinko siirtää aktiivisen DASH-podin toiseen puhelimeen?

Podin tila sisältyy vietyihin asetuksiin, joten aktiivisen podin voi siirtää toiseen puhelimeen viemällä asetukset juuri ennen siirtoa ja tuomalla ne toiseen puhelimeen. Tätä ei tueta virallisesti, ja on olemassa riski, että menetät podin: kokeile sitä mieluiten silloin, kun podisi on vanhenemassa.

Lue ensin nämä kohdat:

* [Asetusten vienti ja tuonti](#omnipod-dash-export-import) Omnipod DASH -sivulla ja [Letkuttomat pumput](#ExportImportSettings-tubeless-pumps): valitse uudessa puhelimessa **Korvaa myös pumpun asetukset** ja käytä tiedostoa, joka on viety nykyisen podisi ollessa käytössä,
* [Podin hävittäminen](#omnipod-dash-discard-pod), jotta voit poistaa podin vanhasta puhelimesta jälkeenpäin. Pidä vanha puhelin lentokonetilassa, kunnes podi on hävitetty, jotta kaksi puhelinta ei koskaan ole yhteydessä podiin samaan aikaan.