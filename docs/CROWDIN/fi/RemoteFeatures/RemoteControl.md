# AAPS:n etäohjaus

```{contents} In this page
:backlinks: entry
:depth: 2
```

**AAPS**:n etähallintaan on neljä erittäin tehokasta työkalua:

1) [SMS-komennot](#RemoteControl_SMS-Commands) (seuraajan puhelin voi olla Android tai iOS), 2) [AAPSClient](#RemoteControl_aapsclient) (seuraajan laite on Android-puhelin tai -tabletti tai Windows-, Mac- tai Linux-tietokone; iPhonessa [rakennat sovelluksen itse](#aapsclient-iphone)) 3) [Nightscout](#RemoteControl_nightscout) (Android, iOS tai muu tietokone/laite), lähinnä seurantaan: katso kyseisen osion huomautus [client-ohjauksesta](#client-master-control).  
4) [Älykellot](#RemoteControl_smartwatches) (Android)

Kolme ensimmäistä sopivat lähinnä omaisille ja vanhemmille, mutta älykellot ovat erittäin hyödyllisiä omaisille ja vanhemmille **sekä** diabetesta sairastaville aikuisille itselleen.

![kuva](../images/remote_control_and_following/AAPS_overview_remote_control_01.png)

(RemoteControl_SMS-Commands)=

## 1) SMS-komennot

Katso erillinen [SMS-komennot](../RemoteFeatures/SMSCommands.md)-sivu.

(RemoteControl_aapsclient)=
## 2) AAPSClient

**AAPSClient** näyttää hyvin samanlaiselta kuin **AAPS** itse, ja se tarjoaa omaiselle samat näkymät ja painikkeet komentojen lähettämiseen **AAPS**:lle etänä:

![AAPSClientin aloitusnäyttö](../images/v4/AapsClient/aapsclient_home.png)

(remotecontrol-aapsclient-versions)=
### Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista

Client-sovelluksesta on 3 versiota: **AAPSClient**, **AAPSClient2** ja **AAPSClient3**. Ne toimivat samalla tavalla. Ainoa ero on, että ne voi asentaa rinnakkain samaan seuraajan puhelimeen.

Yhtä henkilöä seuraava omainen tarvitsee vain **AAPSClient**-sovelluksen. Jos haluat seurata ja ohjata etänä toista henkilöä (jolla on oma **Nightscout**-sivusto ja oma **AAPS**-puhelin), asenna lisäksi **AAPSClient2**, ja kolmatta henkilöä varten **AAPSClient3**. Jokainen sovellus otetaan käyttöön ja [yhdistetään pariksi](#aapsclient-pairing-with-the-master) erikseen sen henkilön **Nightscout**-sivuston ja **AAPS**-puhelimen kanssa, jota se seuraa.

Jotta sovellukset erottaa toisistaan, joillakin osilla on eri väri: keltainen **AAPSClient**, sininen **AAPSClient2** ja vihreä **AAPSClient3**. Nämä osat ovat sovelluksen kuvake, widgetin tausta ja sovelluksen aloitusnäytön **AAPS**-tilaosio. <br/> Huomautus: widgetin taustan läpinäkymättömyyden voi asettaa widgetin asetuksissa. Jos läpinäkymättömyys on pieni, väriä on vaikea nähdä.

![AAPSClientin, AAPSClient2:n ja AAPSClient3:n widgetin ja tilaosion värit](../images/remote_control_and_following/AAPSClient_and_AAPSClient2.png)

### Lataus ja asennus

**AAPSClient** voidaan asentaa yhteen tai useampaan seuraajan puhelimeen (esim. vanhemman 1 ja vanhemman 2 seuraajapuhelimiin), jotta molemmat omaiset saavat pääsyn potilaan **AAPS**-puhelimeen ja voivat ohjata sitä etänä.

Lataa **AAPSClient** siirtymällä [GitHub-repositorioon](https://github.com/nightscout/AndroidAPS/releases/) ja napsauta tiedostoa **“app-AAPSClient-release_x.x.x.x”** (versio voi olla uudempi kuin alla olevassa kuvakaappauksessa):

![kuva](../images/remote_control_and_following/AAPSClient_download_02.png)

Siirry sitten tietokoneesi _downloads_-kansioon (ladatut tiedostot). Windowsissa _downloads_ (ladatut tiedostot) näkyy oikeanpuoleisessa palkissa:

![kuva](../images/remote_control_and_following/AAPSClient_download_folder_03.png)

Kun lataus on valmis, napsauta _show in folder_ löytääksesi tiedoston.

**AAPSClient**-apk-tiedoston voi nyt joko:

siirtää USB-kaapelilla seuraajan puhelimeen; tai vetää Google Drive -kansioon ja lisätä sitten seuraajan puhelimeen napauttamalla tiedostoa ”app-AAPSClient-release”.

Jos tarvitset **AAPS**:ää itsellesi ja **AAPSClient**-sovellusta jonkun toisen seuraamiseen, sinun on rakennettava **AAPSClient** itse sen sijaan, että lataisit sen GitHub-repositoriosta yllä kuvatulla tavalla. Syy on se, että **AAPS**:ää ja **AAPSClient**-sovellusta ei voi asentaa samaan puhelimeen, jos ne on allekirjoitettu eri avaimella. <br/> Jos haluat rakentaa **AAPSClient**-sovelluksen itse, noudata samaa menettelyä kuin [AAPS:n tavallisessa rakentamisessa](../SettingUpAaps/BuildingAaps.md). Valitse **Generate signed App Bundle or APK** -sivulla **aapsclientRelease** eikä **fullRelease**.

Sama sääntö pätee, kun asennat useita client-sovelluksia (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) yhteen seuraajan puhelimeen: ne kaikki on allekirjoitettava **samalla avaimella**. Muuten Android kieltäytyy asentamasta toista sovellusta (virhe `INSTALL_FAILED_DUPLICATE_PERMISSION`).

### Synkronointi: AAPSClientin ja AAPS:n asetukset

Kun __AAPSClient__-apk on asennettu seuraajan puhelimeen, varmista, että **NSClientV3** on määritetty samalla tavalla molemmissa puhelimissa Nightscout 15:tä varten (katso [päivitysohjeet](../Maintenance/UpdateToNewVersion.md)). Alla oleva esimerkki näyttää synkronoinnin asetukset NSClientV3:lla ja Nightscout 15:llä; __AAPS__:ssä on käytettävissä myös muita tietolähteitä (esim. xDrip).

Kohdassa **Kokoonpano** > **Viestintä** käyttäjä synkronoi tietonsa Nightscoutin kanssa __NSClientV3__:n avulla (v3-rajapintaa käyttäen), ja se määritetään samalla tavalla sekä __AAPS__:ssä että seuraajan puhelimessa.

![Kokoonpano > Viestintä, NSClientV3 valittuna](../images/v4/Configuration/configuration_communication.png)

Käyttäjän on varmistettava, että __molemmat__ puhelimet, AAPS ja AAPS Client, on synkronoitu keskenään ottamalla NSClientV3 käyttöön kummassakin. Seuraajan puhelimessa tämän voi tehdä myös skannaamalla **AAPS**:n näyttämän QR-koodin, katso alla [AAPSClientin yhdistäminen pariksi AAPS:n kanssa](#remotecontrol-pairing):

- Syötä **Nightscout URL** NSClientV3:n **Asetukset**-kohtaan

- Syötä **Nightscoutin käyttötunniste** samoihin asetuksiin. Noudata [näitä ohjeita](https://nightscout.github.io/nightscout/security/#create-a-token). Käytä **AAPS**-puhelimessa **admin-käyttötunnistetta**: sen avulla **AAPS** luo jokaiselle seuraajan puhelimelle oman käyttötunnisteen.

- Ota **Käytä websocketeja** käyttöön **molemmissa** puhelimissa. Websocket-yhteys on **pakollinen** etäohjauksessa **AAPSClient**-sovelluksesta, molemmissa puhelimissa. Ilman niitä **AAPSClient** voi seurata **AAPS**:ää, mutta ei ohjata sitä. Molemmissa puhelimissa ne myös nopeuttavat synkronointia, mutta akkua kuluu hieman enemmän.

  Nightscout-palveluntarjoajasi on tuettava websocketeja. Jos websocket-yhteys katkeilee jatkuvasti, etäohjaus ei toimi. Katso [NSClientin vianmääritys](../GettingHelp/TroubleshootingNsClient.md).

![Asetukset > NSClientV3, jossa Nightscout URL, Nightscoutin käyttötunniste ja Käytä websocketeja](../images/preferences/settings_nsclient.png)


Käyttäjän on varmistettava, että sekä __AAPSClient__ että __AAPS__ näyttävät tilan ”Yhdistetty” kummankin puhelimen **NSClientV3**-näkymässä. Tässä vaiheessa **AAPSClient** seuraa **AAPS**:ää (verensokeri, hoidot, profiili), mutta ei voi vielä ohjata sitä: yhdistä puhelimet pariksi alla kuvatulla tavalla.

(remotecontrol-pairing)=
### AAPSClientin yhdistäminen pariksi AAPS:n kanssa (etäohjaus)

**AAPS**:n versiosta 4 alkaen **AAPSClient** ohjaa **AAPS**:ää suojatun, **pariksi yhdistetyn** yhteyden kautta. Pelkkä synkronointi ei riitä: ennen kuin puhelimet on yhdistetty pariksi, **AAPSClient** näyttää vain **Hallinta**-välilehden, jossa on vain luku -tilassa oleva **Profiili** sekä **Yhdistä pariksi masterin kanssa**.

1. Avaa **AAPS**-puhelimessa **Hallinta → Valtuutetut clientit** ja ota käyttöön **Salli client-ohjaus** (se on oletuksena pois päältä ja yksinkertaisessa tilassa aina päällä).
2. Napauta **+**, anna seuraajan puhelimelle nimi, valitse käyttöönottotapa ja valitse sen **rooli**:
   - **QR-koodi: Nightscout ja pariksi yhdistäminen** — **AAPS** näyttää QR-koodin, joka ottaa Nightscoutin käyttöön seuraajan puhelimessa ja yhdistää sen pariksi yhdellä skannauksella. Tämä edellyttää admin-käyttötunnistetta **AAPS**-puhelimen NSClientV3-asetuksissa.
   - **PIN** — seuraajan puhelimelle, jossa ei ole kameraa ja joka on jo yhteydessä Nightscoutiin: kirjoita muistiin kertakäyttöinen **PIN** (voimassa noin kaksi minuuttia).
3. Skannaa koodi **AAPSClient**-puhelimessa (ohjatussa käyttöönotossa tai kohdassa **Hallinta → Yhdistä pariksi masterin kanssa → Skannaa QR-koodi**) tai avaa **Hallinta → Yhdistä pariksi masterin kanssa** ja syötä PIN. Vahvista.

Seuraajan puhelin näkyy sitten tilassa **Aktiivinen** **Valtuutetut clientit** -luettelossa, ja **AAPSClient** näyttää välilehdet **Hoidot**, **Tilanteet** ja **Hallinta**. Seuraajan puhelin saa oman Nightscout-käyttötunnisteen, jossa on vain sen tarvitsemat oikeudet. Koko menettely kuvakaappauksineen ja vianmäärityksineen on sivulla [Master ↔ Client -ohjaus](#client_master_master_setup).

Tarkista, että asetukset toimivat: syötä hiilihydraatteja **AAPSClient**-sovelluksessa, vahvista näytetty määrä ja tarkista, että merkintä näkyy **Hoidot**-näkymässä molemmissa puhelimissa.

(remotecontrol-nightscout-access-token)=

### ’Nightscoutin käyttötunniste’ -asetusten ongelmien vianmääritys

’Nightscoutin käyttötunniste’ -asetuksen tarkka määritys voi vaihdella sen mukaan, onko Nightscout-palveluntarjoajasi maksullinen palvelu vai ei.

Jos **AAPS** ei hyväksy ’Nightscoutin käyttötunniste’ -tunnistetta ja käytät maksullista Nightscout-palvelua, kannattaa ensin kysyä Nightscout-palveluntarjoajaltasi, miten ’Nightscoutin käyttötunniste’ -ongelmat ratkaistaan. Muussa tapauksessa ota yhteyttä **AAPS**-ryhmään, mutta tarkista ensin, että olet noudattanut [näitä ohjeita](https://nightscout.github.io/nightscout/security/#create-a-token) oikein.

### Mitä AAPSClient tarjoaa

Kun pariksi yhdistäminen on tehty, **AAPSClient** tarjoaa omaiselle lähes samat näkymät kuin **AAPS** itse:

- **Hoidot**: insuliinibolus, hiilihydraatit ja boluslaskuri.
- **Tilanteet**: [tilanteiden](../DailyLifeWithAaps/Scenes.md) käynnistys ja lopetus.
- **Hallinta**: profiilit, insuliiniasetukset, tilapäiset tavoitteet, pikalaskuri, automaatio, ruoat, pistokohtien kierto, pariksi yhdistäminen ja käynnissä oleva tilapäinen basaali.
- **Päävalikko**: hoitohistoria, historiaselain, tilastot, ylläpito, kokoonpano.

**AAPSClient**-sovelluksessa ei ole pumppua eikä tehtäviä. Tarkempi kuvaus on sivulla [AAPSClient-sovellus](AapsClient.md).

**AAPSClient**-sovelluksella omainen voi tehdä etänä matkapuhelin- tai internetverkon kautta useimmat säädöt, jotka **AAPS**:ssä voi tehdä suoraan, **insuliinibolukset mukaan lukien**. Jokainen komento allekirjoitetaan ja lähetetään Nightscoutin kautta **AAPS**-puhelimeen, joka tarkistaa sen omiin tietoihinsa nähden, rajoittaa sitä, näyttää sinulle oman vahvistuksensa ja vasta sitten suorittaa sen. **AAPSClient** _voi_ olla paljon nopeampi kuin [SMS-komennot](../RemoteFeatures/SMSCommands.md), erityisesti komennoissa, jotka vaatisivat todennuksen.

Nightscoutiin muilla tavoilla (esimerkiksi Nightscout-verkkosivustolla) syötettyjä hoitoja ei toteuteta, kun client-ohjaus on päällä: **AAPS** on silloin [kovennetussa tilassa](#client-master-control-hardened-mode) ja hyväksyy muutoksia vain pariksi yhdistetyiltä client-sovelluksilta. Kun client-ohjaus on pois päältä, ne toteutetaan vain, jos vastaavat **Vastaanota**-asetukset on otettu käyttöön [NSClient-asetusten Synkronointi-osiossa](#Preferences-nsclient-synchronization).

Etäohjausta **AAPSClient**-sovelluksella suositellaan vain, jos synkronointisi toimii hyvin (_eli_ et näe ei-toivottuja tietomuutoksia, kuten TT:n, TBR:n jne. itsestään muuttumista).

### AAPSClient ja älykellovaihtoehdot

Älykello voi olla erittäin hyödyllinen työkalu, kun **AAPS**:ää käytetään lasten kanssa. Mahdollisia kokoonpanoja on muutamia. Jos **AAPSClient** on asennettu omaisen puhelimeen, [**AAPSClient WearOS** -sovelluksen](https://github.com/nightscout/AndroidAPS/releases/) voi ladata ja asentaa yhteensopivaan älykelloon, joka on yhdistetty vanhemman puhelimeen. Tämä näyttää nykyisen verensokerin ja loopin tilan. Kun **AAPSClient** on yhdistetty pariksi **AAPS**:n kanssa, kellon toiminnot (mukaan lukien bolukset, hiilihydraatit, tilapäiset tavoitteet ja profiilin vaihdot) välitetään **AAPSClientin** kautta **AAPS**:lle, joka vahvistaa ja suorittaa ne: katso [Wear OS clientissä](#clientmastercontrol-wear-os-on-a-client). Lisää älykelloista voit lukea [täältä](#remotecontrol-smartwatches).

(RemoteControl_nightscout)=
## 3) Nightscout

Sen lisäksi, että Nightscout on palvelin ”pilvessä”, on olemassa myös erillinen **Nightscout**-sovellus, jonka voit ladata suoraan iPhonesi App Storesta. Jos seuraajan puhelimesi on Android-puhelin, erillistä Nightscout-sovellusta ei ole, ja on parempi käyttää [**AAPSClient**](#RemoteControl_aapsclient)-sovellusta. Jos haluat vain seurata etkä lähettää hoitoja, voit ladata ja asentaa [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch)-sovelluksen Play Kaupasta.

Kun olet asentanut **Nightscout**-sovelluksen iPhoneesi, avaa sovellus ja seuraa asennusohjeita. Syötä Nightscout-osoitteesi (katso alla vasemmalla). Osoitteen muoto voi vaihdella sen mukaan, miten Nightscoutisi on palveluna järjestetty. (_esim._ http://youraddresshere.herokuapp.com). Syötä sitten Nightscoutin API secret (katso alla oikealla). Jos sovellus ei kysy API-salasanaa, sinun on syötettävä se napauttamalla sovelluksen yläreunassa olevaa riippulukkoa:

![kuva](../images/remote_control_and_following/remote-control-24.png)

Lisätietoa asetuksista saat suoraan [Nightscoutin](https://nightscout.github.io/nightscout/discover/) sivuilta

Kun kirjaudut ensimmäisen kerran, näkymä on hyvin yksinkertainen. Mukauta näyttöasetuksia valitsemalla oikean yläkulman ”hamburger”-valikko ja vierittämällä alas:

![kuva](../images/remote_control_and_following/remote-control-25.png)

Vieritä alas kohtaan ”Settings”. Voit halutessasi vaihtaa kohdan ”scale” arvoksi ”linear”, koska verensokerinäytön oletus on logaritminen. Valitse kohdassa ”render basal” arvo ”default”, jotta pumpun basaali näkyy.

![kuva](../images/remote_control_and_following/remote-control-25b.png)

Valitse haluamasi asetukset. Poista hälytysten valinta, jos käytät hälytyksiin jotain muuta sovellusta.

![kuva](../images/remote_control_and_following/remote-control-26.png)

Jatka vierittämistä alas, kunnes pääset kohtaan ”show plugins”.

Varmista, että ”careportal” on valittuna. Voit valita myös monia muita tietoja (hyödyllisimmät ovat: IOB, care portal, pump, cannula age, insulin age, basal profile ja OpenAPS).

Tärkeää: napauta nyt alareunan ”save”, jotta muutokset tulevat voimaan.

![kuva](../images/remote_control_and_following/remote-control-27.png)

Kun painat ”save”, sovellus palaa Nightscoutin päänäkymään, joka näyttää suunnilleen tältä:

1. Nykyinen glukoosiarvo
2. Tietoa AAPS-järjestelmän tilasta - napauta näytön yksittäisiä välilehtiä nähdäksesi lisätietoja. Lisää tai poista näitä näyttövaihtoehtoja hamburger-valikosta.
3. Viimeaikainen glukoosikäyrä ja hoidot (hiilihydraatit, bolukset)
4. Pidemmän aikavälin glukoosikäyrä
5. ”Hamburger”-valikko näyttöasetuksiin, raporttien luomiseen, profiilien muokkaamiseen ja Nightscoutin ylläpitotyökaluihin
6. ”**+**”-valikko hoitojen syöttämiseen (katso [alta](#RemoteControl_nightscout-treatments), milloin **AAPS** toteuttaa ne).
7. Valitse näytettävä aikajakso
8. Basaali-insuliiniprofiili
9. Vihreä viiva = aiemmat glukoosiarvot Siniset viivat = ennustetut glukoosiarvot

![kuva](../images/remote_control_and_following/remote-control-28.png)

Tarkemmin Nightscout-sovelluksen vasemman yläkulman valikosta:

1. Careportal - jälkikäteen muokkaus
2. Hälytykset päälle/pois
3. Hamburger - asetuksiin
4. Careportal - hoidon kirjaaminen (katso [alta](#RemoteControl_nightscout-treatments), milloin **AAPS** toteuttaa nämä)

![Nightscoutin yläpalkki](../images/remote_control_and_following/remote-control-29.png)

Tämän näytön harmaissa välilehdissä on valtavasti tietoa **AAPS**-järjestelmän tilasta (ja vielä enemmän tietoa tulee näkyviin, kun napautat välilehteä):

1. 5 minuutin glukoositrendi
2. Boluslaskurin esikatselu (Bolus wizard preview)
3. Paina Basal nähdäksesi nykyisen profiilisi ja basaalitiedot
4. Aika viimeisimmästä CGM-lukemasta AAPS:ssä
5. **Pumppu**: insuliini, paristo % ja milloin AAPS oli viimeksi yhteydessä pumppuun
6. Milloin AAPS viimeksi päivitti tiedot - jos tästä on yli 5 minuuttia, AAPS-puhelimen ja pumpun/CGM:n välillä voi olla yhteysongelma
7. Paina IOB nähdäksesi basaali- ja bolusinsuliinin jakauman
8. Säiliössä olevan insuliinin ikä
9. Kanyylin ikä
10. AAPS-puhelimen akun tila
11. Tietokantasi koko. Jos se täyttyy liikaa (vain itse ylläpidetty Nightscout – palveluntarjoajien sivuilla tällä ei ole merkitystä), yhteyksissä voi alkaa esiintyä ongelmia. Voit pienentää kokoa poistamalla tietoja Admin tools -valikossa (hamburger-valikon kautta).

![kuva](../images/remote_control_and_following/remote-control-30.png)

![kuva](../images/remote_control_and_following/remote-control-31.png)

Sulje ponnahdusikkuna painamalla sivun alareunan ”refresh”.

(RemoteControl_nightscout-treatments)=
### Hoitojen lähettäminen AAPS:lle Nightscout-sovelluksen kautta

**AAPS** 4:ssä tuettu tapa ohjata **AAPS**:ää etänä on **pariksi yhdistetty AAPSClient**, katso [Master ↔ Client -ohjaus](#client-master-control): jokaisella client-sovelluksella on [rooli](#client-master-control-roles), joka rajoittaa sen toimintoja, ja jokainen komento on client-sovelluksen allekirjoittama, minkä jälkeen **AAPS**-puhelin tarkistaa ja vahvistaa sen. Kun client-ohjaus on päällä, **AAPS**-puhelin on [kovennetussa tilassa](#client-master-control-hardened-mode): Nightscout-verkkosivustolla tai Nightscout-sovelluksessa syötettyjä hoitoja, tilapäisiä tavoitteita ja profiilin vaihtoja **ei** toteuteta. Nightscout-sovellus on silloin pelkkä seurantatyökalu.

```{admonition} Only when client control is off
:class: warning
Jos **Salli client-ohjaus** on pois päältä kohdassa **Hallinta → Valtuutetut clientit** (eikä yksinkertainen tila ole päällä), **AAPS** toteuttaa Nightscoutin careportal-merkinnät vain niille tietotyypeille, jotka olet ottanut käyttöön kohdassa **Receive** [NSClientV3-asetusten Synkronointi-osiossa](#Preferences-nsclient-synchronization): hiilihydraatit, tilapäiset tavoitteet, profiilin vaihdot ja muut careportal-merkinnät. Insuliinia ei koskaan anneta tällä tavalla: Nightscoutissa syötetty ”Correction bolus” on vain *ilmoitettu*, ja **AAPS** laskee sen aktiiviseksi insuliiniksi (IOB) antamatta sitä. Tätä kokoonpanoa ei suositella etäohjaukseen; käytä sen sijaan pariksi yhdistettyä **AAPSClient**-sovellusta.
```

Lue lisää **Nightscoutin** vaihtoehdoista [täältä](https://nightscout.github.io/)

### Vinkkejä Nightscout-sovelluksen käyttöön

1). Jos ”jumitut” jollekin sivulle ja haluat nähdä päänäkymän uudelleen, napauta ”refresh” (alhaalla keskellä). Se vie sinut takaisin **Nightscoutin** aloitussivulle, jossa on verensokerikuvaaja.

Näet puhelimessa käytössä olevan profiilin painamalla kuvaajan yläpuolella olevia kuvakkeita. Lisätietoja (nykyinen hiilihydraattisuhde, herkkyys, aikavyöhyke jne.) näet painamalla ”basal”, ja ”OpenAPS” antaa tietoa profiilista, nykyisestä tavoitteesta jne. Myös puhelimen akun ja pumpun pariston varaustasoa (%) voi seurata. BWP kertoo, mitä algoritmi arvioi tapahtuvan tulevaisuudessa nykyisen IOB:n ja COB:n perusteella.

#### Muut valikon kuvakkeet: mitä kynä (muokkaus) tarkoittaa?

Muokkauskynällä voit (teknisesti) siirtää tai poistaa viimeisten 48 tunnin bolus- tai korjausmerkintöjä.

Lisätietoa tästä [täällä](https://nightscout.github.io/nightscout/discover/#edit-mode-edit)

Tästä voisi olla hyötyä ilmoitettujen (mutta ilman bolusta jääneiden) hiilihydraattien poistamisessa, mutta käytännössä se ei tällä hetkellä toimi hyvin **AAPS**:n kanssa. Suosittelemme tekemään tällaiset muutokset suoraan **AAPS**-sovelluksessa.

(RemoteControl_smartwatches)= (remotecontrol-smartwatches)=

## 4) Älykellot

### Vaihtoehto 1) AAPS:n ohjaus Wear OS -kellosta

![Wear-etäohjaus 1](../images/remote_control_and_following/Wear_Remote1.png)

Kun olet [ottanut **AAPS**:n käyttöön kellossasi](../WearOS/BuildingAapsWearOS.md), kattavat tiedot älykellon kellotauluista ja niiden toiminnoista löydät sivulta [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md).

Lyhyesti: älykellosta voi käynnistää seuraavat toiminnot:

* asettaa tilapäisen tavoitteen

* käyttää boluslaskuria (laskennan muuttujat voi määrittää puhelimen asetuksissa)

* antaa jatkettuja hiilihydraatteja (eCarbs)

* antaa boluksen (insuliini + hiilihydraatit)

* kellon asetukset

* tila

* tarkistaa pumpun tilan

* tarkistaa loopin tilan

* tarkistaa ja vaihtaa profiilin, CPP (Circadian Percentage Profile = ajansiirto + prosenttiosuus)

* näyttää TDD:n (päivän kokonaisinsuliiniannos = bolus + basaali päivässä)

* Etäbolus, kun omainen ja tyypin 1 diabetesta sairastava lapsi ovat eri paikoissa (tämä on mahdollista **AAPS**-kellolla ja **AAPS**-puhelimella, jos molemmat laitteet ovat yhteydessä verkkoon)

#### Yhteydenpito omaisilta kelloon muilla sovelluksilla (kuten WhatsApp)

Kelloon voi lisätä muita sovelluksia, kuten WhatsAppin, esimerkiksi viestien lähettämiseen omaisten ja lasten välillä. On tärkeää, että puhelimeen on liitetty vain YKSI Google-tili. Muuten kello ei siirrä näitä tietoja. Samsung-tilin luominen edellyttää vähintään 13 vuoden ikää, ja tili on luotava samalla sähköpostiosoitteella, jota käytetään Android-puhelimessa.

Video WhatsAppin käyttöönotosta viestintään Galaxy Watch 4 -kellossa (WhatsAppin kaikki toiminnot eivät ole käytettävissä) on [täällä](https://gorilla-fitnesswatches.com/how-to-get-whatsapp-on-galaxy-watch-4/)

Kun teet säätöjä sekä **AAPS**-puhelimen **Galaxy wearable** -sovelluksessa että kellossa, WhatsApp-viesteistä voi saada ilmoituksen kevyellä värinällä, ja WhatsApp-viesti voi näkyä nykyisen kellotaulun päällä.

### Vaihtoehto 2) **AAPS** kellossa puhelimen **AAPS**:n etäohjaukseen

Samaan tapaan kuin seuraajan puhelinta käytettäessä **AAPSClient**-sovelluksen tai SMS-komentojen kanssa (katso yllä olevat osiot), älykelloa voi käyttää **AAPS**:n etäohjaukseen ja täydellisten profiilitietojen näyttämiseen. Keskeinen ero seuraajan puhelimeen on, että älykellon ja **AAPS**-puhelimen välinen yhteys kulkee Bluetoothin kautta eikä tarvitse Nightscoutia eikä todennuskoodia. Sivuhuomautuksena: jos Bluetoothilla yhdistetyt älykello ja **AAPS**-puhelin ovat lisäksi Wi-Fi- tai mobiilidataverkossa, kello on yhteydessä **AAPS**-puhelimeen myös sitä kautta, mikä pidentää yhteyden kantamaa. Tämä mahdollistaa myös boluksen antamisen etänä, kun **AAPS**-kelloa käyttävä omainen ja tyypin 1 diabetesta sairastava lapsi (jolla on **AAPS**-puhelin) ovat eri paikoissa. Tästä voi olla hyötyä esimerkiksi silloin, kun lapsi on koulussa.

Etäohjaukseen käytettävä älykello on siksi usein hyödyllinen kaikissa tilanteissa, joissa:

a)  **AAPSClient** tai **SMS**-komennot eivät toimi; tai

b)  käyttäjä haluaa välttää todennuskoodin kirjoittamisen (jota SMS-komennot edellyttävät).

Älykello tarvitsee **Wear OS 3:n tai uudemman**, jotta sillä voi ohjata **AAPS**:ää. Tarkista kellon tekniset tiedot ja katso sivu [Älykellot](../Getting-Started/Watches.md). Etsi tietoa tai kysy **AAPS**:n Facebook- tai Discord-ryhmissä, jos olet epävarma.

Alla on ohjeet **AAPS**:n käyttöönottoon suositussa Samsung Galaxy Watch 4 (40 mm) -kellossa. Myös [Garmin](https://apps.garmin.com/en-US/apps/a2eebcac-d18a-4227-a143-cd333cf89b55?fbclid=IwAR0k3w3oes-OHgFdPO-cGCuTSIpqFJejHG-klBTm_rmyEJo6gdArw8Nl4Zc#0)-kello on suosittu valinta. Jos olet ottanut käyttöön jonkin muun älykellon ja uskot kokemuksesi hyödyttävän muita, lisää se näille sivuille ([dokumentaation muokkaaminen](../SupportingAaps/HowToEditTheDocs.md)) ja jaa havaintosi laajemman **AAPS**-yhteisön kanssa.

### Vaihtoehto 3) AAPSClient kellossa puhelimen **AAPS**:n etäohjaukseen

![Wear-etäohjaus 2](../images/remote_control_and_following/Wear_Remote2.png)

Kellon ohjelmiston, **AAPSClient** Wear apk:n, voi ladata suoraan [GitHubista](https://github.com/nightscout/AndroidAPS/releases/).

Lataa ohjelmisto napsauttamalla kellosovellusta, joka vastaa puhelimen client-sovellusta: **wear-aapsclient-release_**_version_ kuuluu **AAPSClient**-sovellukselle, **wear-aapsclient2-release_**_version_ kuuluu **AAPSClient2**-sovellukselle (katso [Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista](#remotecontrol-aapsclient-versions)):

![kuva](../images/remote_control_and_following/github_release_wear_aapsclient_apk.png)


Valitse sitten ”save as” ja tallenna tiedosto sopivaan paikkaan tietokoneellasi:


![kuva](../images/remote_control_and_following/save_as_wear_aapsclient_apk.png)






**AAPSClient**-kellosovelluksen (wear apk) voi siirtää puhelimeen ja asentaa kelloon samalla tavalla kuin **AAPS**-kellosovelluksen, kuten kohdassa [Kellosovelluksen siirtäminen AAPS-puhelimeen](#remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone) kuvataan  









