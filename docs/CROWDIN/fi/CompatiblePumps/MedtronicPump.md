# Medtronic-pumput

Ajuri ei toimi minkään uudemman mallin kanssa, mukaan lukien kaikki G-kirjaimeen päättyvät mallit (530G, 600-sarja [630G, 640G, 670G], 700-sarja [770G, 780G] jne.).

Seuraavat mallin ja laiteohjelmiston yhdistelmät ovat yhteensopivia:

- 512/712 (mikä tahansa laiteohjelmistoversio)
- 515/715 (mikä tahansa laiteohjelmistoversio)
- 522/722 (mikä tahansa laiteohjelmistoversio)
- 523/723 (laiteohjelmisto 2.4A tai vanhempi)
- 554/754, EU-versio (laiteohjelmisto 2.6A tai vanhempi)
- 554/754, Kanadan versio (laiteohjelmisto 2.7A tai vanhempi)

Pumppujen laiteohjelmistoversion tarkistamisesta kerrotaan [OpenAPS-dokumentaatiossa](https://openaps.readthedocs.io/en/latest/docs/Gear%20Up/pump.html#how-to-check-pump-firmware-check-for-absence-of-pc-connect) ja [LoopDocsissa](https://loopkit.github.io/loopdocs/build/step3/#medtronic-pump-firmware).

    {contents} Sisällysluettelo
    :depth: 1
    :local: true

## Pumpun ominaisuudet AAPS:n kanssa

* Vaatii RileyLink-yhteensopivan laitteen viestimään **AAPS**:n kanssa.
* Kesäajan ja aikavyöhykkeiden automaattinen käsittely.

## Laitteisto- ja ohjelmistovaatimukset

- **Puhelin:** Medtronic-ajurin pitäisi toimia minkä tahansa Bluetooth-yhteyksiä tukevan Android-puhelimen kanssa. **TÄRKEÄÄ: Puhelinvalmistajien Bluetooth-toteutukset vaihtelevat, joten eri puhelinmallit voivat käyttäytyä eri tavoin. Esimerkiksi jotkin puhelimet käsittelevät Bluetoothin käyttöönottoa ja poistamista käytöstä eri tavalla. Tämä voi vaikuttaa käyttökokemukseen, kun AAPS:n on muodostettava yhteys Rileylink-tyyppiseen laitteeseesi uudelleen.**
- **RileyLink-yhteensopiva laite:** Android-puhelimet eivät voi viestiä Medtronic-pumppujen kanssa ilman erillistä laitetta, joka hoitaa viestinnän. Tämä laite on yhteydessä puhelimeesi Bluetoothin kautta ja pumppuusi yhteensopivan radioyhteyden kautta. Ensimmäinen tällainen laite oli nimeltään Rileylink, mutta nyt saatavilla on useita muitakin vaihtoehtoja, joissa voi olla lisätoimintoja.
    
    - Rileylink on saatavilla osoitteesta [getrileylink.org](https://getrileylink.org/product/rileylink916)
    - Orangelink on saatavilla osoitteesta [getrileylink.org](https://getrileylink.org/product/orangelink)
    - Emalink (useita malleja) on saatavilla osoitteesta [github.com](https://github.com/sks01/EmaLink)
    - Gnarl (vaatii hieman lisää omaa rakentelua) – tiedot osoitteessa [github.com](https://github.com/ecc1/gnarl)

Eri Rileylink-yhteensopivien laitteiden vertailutaulukko löytyy osoitteesta [getrileylink.org](https://getrileylink.org/rileylink-compatible-hardware-comparison-chart)

(MedtronicPump-configuration-of-the-pump)=

## Pumpun määrittäminen

Seuraavat asetukset on tehtävä pumppuun, jotta AAPS voi lähettää komentoja etänä. Kunkin asetuksen kohdalla suluissa ovat vaiheet, joilla muutos tehdään Medtronic 715 -pumpussa. Tarkat vaiheet voivat vaihdella pumpun tyypin ja/tai laiteohjelmistoversion mukaan.

- **Ota etätila käyttöön pumpussa** (paina pumpussa Act ja siirry kohtaan Utilities -> Remote Options, valitse On ja valitse seuraavassa näytössä Add ID ja lisää mikä tahansa satunnainen tunnus, esimerkiksi 111111). Remote ID -luettelossa on oltava vähintään yksi tunnus, jotta pumppu odottaa etäyhteyttä.
- **Aseta maksimibasaalitaso** (paina pumpussa Act ja siirry kohtaan Basal ja valitse sitten Max Basal Rate). Jos esimerkiksi asetat tämän arvon neljä kertaa suurimman tavallisen basaalitasosi suuruiseksi, 400 %:n tilapäinen basaalitaso on mahdollinen. Pumpun sallima enimmäisarvo on 34,9 yksikköä tunnissa.
- **Aseta maksimibolus** (paina pumpussa Act ja siirry kohtaan Bolus ja valitse sitten Max Bolus). Tämä on suurin bolus, jonka pumppu hyväksyy. Pumpun sallima enimmäisarvo on 25.
- **Aseta profiiliksi Standard**. (Paina pumpussa Act ja siirry kohtaan Basal ja sitten Select Patterns.) Pumppu tarvitsee vain yhden profiilin, koska AAPS hallitsee eri profiileja puhelimessasi. Muita basaaliohjelmia (patterns) ei tarvita.
- **Aseta tilapäisen basaalin tyyppi** (paina pumpussa Act ja siirry kohtaan Basal ja sitten Temp Basal Type). Valitse Absolute (ei Percent).

## Puhelimen/AAPS:n määrittäminen Medtronicia varten

- **Älä yhdistä RileyLink-yhteensopivaa laitetta pariksi puhelimesi Bluetooth-valikossa.** Jos yhdistät sen pariksi puhelimen Bluetooth-valikossa, AAPS ei näe Rileylink-yhteensopivaa laitettasi, kun noudatat alla olevia ohjeita.
- Poista puhelimesi automaattinen näytön kierto käytöstä. Joissakin laitteissa automaattinen näytön kierto käynnistää Bluetooth-istunnot uudelleen, mikä aiheuttaa ongelmia Medtronic-pumpullesi. 
- Medtronic-pumpun voi määrittää AAPS:ssä kahdella tavalla:

1. Ohjatun käyttöönoton käyttäminen uuden asennuksen yhteydessä
2. Kohdassa **Kokoonpano** > **Pumppu** valitsemalla **Medtronic**
    
    ![Kokoonpano > Pumppu ja Medtronic-lisäosa](../images/v4/Configuration/configuration_pump_list_3.png)
    
    Kun se on valittu, **Medtronic**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:
    
    ![Medtronic-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/medtronic_enabled.png)
    
    **Asetukset** avaa Medtronic-ajurin asetukset:
    
    ![Medtronic-ajurin asetukset](../images/v4/Pumps/medtronic_settings.png)
    
    **Avaa lisäosa** (tai **Hallinta** > **Pumppu**) avaa Medtronic-pumppunäkymän. Ennen kuin pumppu on yhdistetty pariksi, näkymä näyttää tältä:
    
    ![Medtronic-pumppunäkymä ennen pariksi yhdistämistä](../images/v4/Pumps/medtronic_pump_screen.png)

Kun määrität Medtronic-pumppua ohjatulla käyttöönotolla, voi käydä niin, ettet pysty viemään määritystä loppuun Bluetooth-ongelmien vuoksi (esim. et saa yhteyttä pumppuun). Jos näin käy, valitse virtuaalipumppu, jotta saat määrityksen valmiiksi ja voit jatkaa vianmääritystä vaihtoehdolla 2.

Kun määrität AAPS:ää toimimaan Medtronic-pumppusi kanssa, sinun on asetettava seuraavat kohdat **Asetukset**-näkymässä (katso yllä oleva asetuskuva):

- **Pumpun sarjanumero**: näkyy pumpun takapuolella ja alkaa kirjaimilla SN. Syötä vain näkyvät 6 numeroa ilman kirjaimia (esim. 123456).
- **Pumpun tyyppi**: käyttämäsi pumpun malli (esim. 522). 
- **Pumpun taajuus**: vaihtoehtoja on kaksi sen mukaan, missä pumppusi alun perin myytiin. Katso [UKK](#MedtronicPump-faq), jos et ole varma, kumman vaihtoehdon valitset: 
    - Yhdysvalloissa ja Kanadassa käytetty taajuus on 916 MHz
    - muualla maailmassa (Worldwide) käytetty taajuus on 868 MHz
- **Pumpun maksimibasaalitaso (U/h)**: tämän on vastattava pumppuusi tehtyä asetusta (katso yllä kohta Pumpun määrittäminen). Tämäkin asetus on valittava huolellisesti, koska se määrää, kuinka paljon AAPS voi annostella basaalitason kautta. Tämä asettaa käytännössä suurimman tilapäisen basaalitason. Jos esimerkiksi asetat tämän arvon neljä kertaa suurimman tavallisen basaalitasosi suuruiseksi, 400 %:n tilapäinen basaalitaso on mahdollinen. Pumpun sallima enimmäisarvo on 34,9 yksikköä tunnissa.
- **Pumpun maksimibolus (U)** (tunnissa): tämän on vastattava pumppuusi tehtyä asetusta (katso yllä kohta Pumpun määrittäminen). Tätä asetusta on harkittava huolellisesti, koska se määrää, kuinka suuren boluksen AAPS voi koskaan asettaa.
- **Viive ennen boluksen aloitusta (s)**: kuinka monta sekuntia boluksen antamisen jälkeen kuluu, ennen kuin komento todella lähetetään pumppuun. Tämän ajan kuluessa käyttäjä voi perua boluksen, jos boluskomento lähetettiin vahingossa. AAPS:n kautta aloitettua bolusta ei voi perua. Jo alkaneen boluksen voi perua vain keskeyttämällä pumpun käsin ja jatkamalla sen jälkeen annostelua.
- **Medtronic-koodaus**: määrää, missä Medtronic-koodaus tehdään (laitteistossa vai ohjelmistossa). Hardware-koodauksen valitseminen (eli koodaus tehdään Rileylink-yhteensopivassa laitteessa) on suositeltavaa, koska silloin dataa lähetetään vähemmän. Software-koodauksen valitseminen (eli koodaus tehdään AAPS:ssä) voi auttaa, jos yhteys katkeilee usein. Tämä asetus ohitetaan, jos Rileylink-laitteissasi on laiteohjelmistoversio 0.x.
- **Paristotyyppi (Power View)**: jotta jäljellä oleva paristovaraus voidaan määrittää oikein, valitse käytössä olevan AAA-pariston tyyppi. Kun valittuna on jokin muu kuin yksinkertainen näkymä, AAPS näyttää lasketun jäljellä olevan paristovarauksen prosentteina ja voltteina. Seuraavat vaihtoehdot ovat käytettävissä:
    
    - Ei valittu (yksinkertainen näkymä)
    - Alkaliini (laajennettu näkymä)
    - Litium (laajennettu näkymä)
    - NiZn (laajennettu näkymä)
    - NiMH (laajennettu näkymä)
- **Käytä hakua**: ottaa käyttöön Bluetooth-haun ennen yhteyden muodostamista Rileylink-yhteensopiviin laitteisiisi. Tämän pitäisi parantaa laitteeseen muodostetun yhteyden luotettavuutta.

- **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus**: tätä ominaisuutta tukevat vain uudemmat link-laitteet, kuten EmaLink tai OrangeLink. Arvo näkyy Medtronic-pumppunäkymässä kohdassa **RileyLinkin akku**.
- **Aseta neutraalit tilapäiset basaalit**: oletuksena Medtronic-pumput piippaavat tasatunnein, kun tilapäinen basaalitaso on käytössä. Tämän asetuksen ottaminen käyttöön voi vähentää piippauksia: tilapäinen basaali keskeytetään tasatunnin vaihteessa piippauksen estämiseksi.

(pairing-your-rileylink-compatible-device)=

### RileyLink-yhteensopivan laitteen pariksi yhdistäminen

RileyLink-yhteensopiva laitteesi yhdistetään pariksi Medtronic-pumppunäkymästä, ei puhelimesi Bluetooth-valikosta:

- Avaa pumppunäkymä (**Hallinta** > **Pumppu** tai **Avaa lisäosa** Medtronic-kortissa kohdassa **Kokoonpano** > **Pumppu**).
- Napauta **Yhdistä RileyLink pariksi**. **AAPS** etsii lähellä olevia RileyLink-yhteensopivia laitteita.
- Napauta laitettasi luettelossa. Kun näkyviin tulee **RileyLink yhdistetty pariksi**, napauta **OK**.

## Medtronic-pumppunäkymä

Avaa Medtronic-pumppunäkymä valitsemalla **Hallinta** > **Pumppu**. Pumppunäkymässä näkyvät pumpun nykyiset tilatiedot sekä joitakin Medtronic-kohtaisia toimintoja (katso yllä oleva pumppunäkymän kuva).

- **RileyLinkin tila**: puhelimesi ja Rileylink-yhteensopivan laitteen välisen yhteyden nykyinen tila. Tilana pitäisi näkyä aina Yhdistetty. Mikä tahansa muu tila voi vaatia käyttäjän toimia. 
- **RileyLinkin akku**: EmaLink- tai OrangeLink-laitteesi nykyinen akun varaustaso. Näkyy vain, jos **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus** on otettu käyttöön Medtronic-asetuksissa.
- **Pumpun tila**: pumppuyhteyden nykyinen tila. Koska pumppu ei ole jatkuvasti yhteydessä, tässä näkyy enimmäkseen unikuvake. Muita mahdollisia tiloja on useita, esimerkiksi ”Herätetään”, kun AAPS yrittää antaa komentoa, tai muut mahdolliset pumppukomennot, kuten ”Hae aika”, ”Aseta TBR” jne.
- **Paristo**: näyttää pariston tilan Medtronic-asetusten **Paristotyyppi (Power View)** -kohdassa valitun arvon perusteella.
- **Viimeisin yhteys**: kuinka kauan sitten viimeisin onnistunut pumppuyhteys muodostettiin.
- **Viimeisin bolus**: kuinka kauan sitten viimeisin onnistunut bolus annettiin.
- **Perusbasaalitaso**: aktiivisen profiilisi basaalitaso, joka on pumpussa käynnissä tällä tunnilla.
- **Tilapäinen basaali**: parhaillaan annettava tilapäinen basaali, joka voi olla 0 yksikköä tunnissa.
- **Säiliö**: kuinka paljon insuliinia säiliössä on (päivitetään vähintään kerran tunnissa).
- **Virheet**: virheteksti, jos on ongelma (näkyy useimmiten, jos asetuksissa on virhe).

Näytön alareunassa ovat nämä painikkeet:

- **Päivitä** päivittää pumpun nykyisen tilan. Käytä tätä vain, jos yhteys on ollut poikki pitkään, koska tämä vaatii kaikkien tietojen täydellisen päivityksen (historian haku, ajan haku/asetus, profiilin haku, pariston tilan haku jne.).
- **Yhdistä RileyLink pariksi**: etsii RileyLink-yhteensopivan laitteesi ja yhdistää sen (katso [yllä](#pairing-your-rileylink-compatible-device)).
- **Pumpun historia**: näyttää pumpun historian (katso [alla](#MedtronicPump-pump-history)).
- **RL-tilastot**: näyttää RL Stats -tiedot (katso [alla](#MedtronicPump-rl-status-rileylink-status)).
- **Herätä ja viritä** ja **Nollaa RileyLink**: katso alla [Actions](#medtronic-actions).
- **Poista bolusesto**: näkyy vain hetken boluksen jälkeen, kun **AAPS** odottaa pumpun saavan boluksen annettua. Sen napauttaminen lopettaa odotuksen.

(MedtronicPump-pump-history)=

## Pumpun historia

![Pumpun historianäkymä suodatinpainikkeineen](../images/Medtronic03.png)

Pumpun historia haetaan 5 minuutin välein ja tallennetaan paikallisesti. Vain viimeisten 24 tunnin historia tallennetaan. Näin pumpun toimintaa on helppo tarkastella, jos sitä tarvitaan. Tallennetaan vain AAPS:n kannalta olennaiset kohteet, eikä mukana ole merkityksettömiä asetustoimintoja.

Avaa se napauttamalla pumppunäkymässä **Pumpun historia**. Oletuksena valittuna on **Kaikki**. Napauta jotakin yläreunan suodatinpainikkeista (esimerkiksi **Bolukset**, **Basaalit** tai **Hälytykset**), jos haluat näyttää vain yhden merkintätyypin.

(MedtronicPump-rl-status-rileylink-status)=

## RL Status (RileyLinkin tila)

![RileyLinkin tila – Asetukset](../images/Medtronic04.png) ![RileyLinkin tila – Historia](../images/Medtronic05.png)

RileyLinkin tila -ikkunassa on kaksi välilehteä:

- **Asetukset**: näyttää RileyLink-yhteensopivan laitteen asetukset: Configured Address, Connected Device, Connection Status, Connection Error ja RileyLink Firmware -versiot. ”Laitteen tyyppi” on aina ”Medtronic-pumppu”, malli on pumppusi malli, ”Sarjanumero” on määritetty sarjanumero, ”Pumpun taajuus” näyttää käyttämäsi taajuuden ja ”Viimeksi käytetty taajuus” on viimeksi käytetty taajuus.
- **Historia**: näyttää viestintähistorian; RileyLink-merkinnät näyttävät RileyLinkin tilamuutokset ja Medtronic-merkinnät näyttävät, mitä komentoja pumppuun lähetettiin.

(medtronic-actions)=

## Toiminnot

Kun Medtronic-ajuri on käytössä, pumppunäkymässä (**Hallinta** > **Pumppu**) on käytettävissä kaksi lisätoimintoa:

- **Herätä ja viritä** – Jos AAPS ei ole saanut yhteyttä pumppuusi pitkään aikaan (yhteys pitäisi muodostua 5 minuutin välein), voit pakottaa virityksen (Tune Up). Tämä yrittää saada yhteyden pumppuusi käymällä läpi kaikki pumppusi mahdollisesti käyttämät radiotaajuudet. Jos yhteys onnistuu, onnistunut taajuus asetetaan oletukseksi. Virityksen (tune-up) ollessa käynnissä se näkyy pumppunäkymän RileyLink-tilassa. Jos viritys epäonnistuu (esimerkiksi koska pumppu oli kantaman ulkopuolella), **AAPS** yrittää uudelleen itsestään noin 10 minuutin välein.
- **Nollaa RileyLink** – Jos nollaat RileyLink-yhteensopivan laitteesi, sinun on ehkä käytettävä tätä toimintoa, jotta laite voidaan määrittää uudelleen (taajuus, taajuustyyppi ja koodaus asetetaan).

## Tärkeitä huomautuksia

### Nightscoutin asetuksiin on kiinnitettävä erityistä huomiota

AAPS käyttää synkronointiin sarjanumeroa, ja sarjanumero näkyy Nightscoutissa. Koska vanhan Medtronic-pumpun sarjanumeron tuntemisella voi ohjata pumppua etänä, huolehdi erityisesti Nightscout-sivustosi suojaamisesta, jotta pumppusi sarjanumero ei vuoda. Katso https://nightscout.github.io/nightscout/security/

### OpenAPS-käyttäjät

OpenAPS-käyttäjien kannattaa huomata, että AAPS käyttää Medtronicin kanssa täysin eri lähestymistapaa kuin OpenAPS. AAPS:ää käytettäessä pumppua käytetään ensisijaisesti puhelimen kautta. Tavallisessa käytössä pumpun valikkoa tarvitaan todennäköisesti vain säiliötä vaihdettaessa. Tämä eroaa paljon OpenAPS:stä, jossa ainakin osa boluksesta annetaan yleensä pikabolus-painikkeilla. Jos pumpulla annetaan bolus käsin, voi syntyä ongelmia, jos AAPS yrittää antaa boluksen samaan aikaan. Tällaisten ongelmien estämiseksi on tarkistuksia, mutta tätä tulisi silti välttää aina kun mahdollista.

### Lokitiedot

Jos sinun on tehtävä Medtronic-pumpun toiminnan vianmääritystä, valitse näytön vasemmasta yläkulmasta valikkokuvake ja valitse Ylläpito ja Lokiasetukset. Medtronic-ongelmien vianmääritystä varten on tarkistettava Pump, PumpComm ja PumpBTComm.

### Medtronic CGM

Medtronic CGM ei ole tällä hetkellä tuettu.

### Pumpun käyttö käsin

Vältä boluksien antamista tai tilapäisten basaalien (TBR) asettamista käsin pumpusta. Kaikki tällaiset komennot tulisi lähettää AAPS:n kautta. Jos käytät komentoja käsin, niiden välillä on oltava vähintään 3 minuuttia, jotta ongelmien riski pienenee.

### Aikavyöhykkeen muutokset ja kesäaika (DST) eli matkustaminen Medtronic-pumpun ja AAPS:n kanssa

AAPS tunnistaa aikavyöhykkeen muutokset automaattisesti ja päivittää pumpun ajan, kun puhelimesi siirtyy uuteen aikaan.

Itään matkustaminen tarkoittaa, että nykyiseen aikaan lisätään tunteja (esim. GMT+0:sta GMT+2:een), mikä ei aiheuta ongelmia, koska päällekkäisyyttä ei synny (eli sama tunti ei voi esiintyä kahdesti). Länteen matkustaminen voi kuitenkin aiheuttaa ongelmia, koska käytännössä palaat ajassa taaksepäin, mikä voi johtaa virheellisiin IOB-tietoihin.

Kehittäjät tietävät länteen matkustamisen ongelmat, ja mahdollista ratkaisua työstetään. Lisätietoja löydät osoitteesta https://github.com/andyrozman/RileyLinkAAPS/issues/145 Toistaiseksi ole tietoinen siitä, että tämä ongelma voi ilmetä, ja seuraa tilannetta tarkasti, kun vaihdat aikavyöhykettä.

### Onko GNARL täysin yhteensopiva Rileylink-yhteensopiva laite?

GNARL-koodi tukee täysin kaikkia AAPS:n Medtronic-ajurin käyttämiä toimintoja, joten se on täysin yhteensopiva. On tärkeää huomata, että tämä vaatii lisätyötä, koska sinun on hankittava yhteensopiva laitteisto ja ladattava GNARL-koodi laitteeseen.

**Tekijän huomautus:** GNARL-ohjelmisto on yhä kokeellinen ja vain vähän testattu, eikä sitä pidä pitää yhtä turvallisena käyttää kuin RileyLinkiä.

(MedtronicPump-faq)=

## UKK

(MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)=

### Mitä teen, jos yhteys RileyLinkiin ja/tai pumppuun katkeaa?

Yhteysongelmien ratkaisemiseksi voit kokeilla useita keinoja.

- Napauta pumppunäkymässä (**Hallinta** > **Pumppu**) **Herätä ja viritä**, kuten yllä on kuvattu.
- Poista Bluetooth käytöstä puhelimessasi, odota 10 sekuntia ja ota se sitten uudelleen käyttöön. Tämä pakottaa Rileylink-laitteen muodostamaan yhteyden puhelimeen uudelleen.
- Nollaa Rileylink-laite. Sen jälkeen sinun on napautettava pumppunäkymässä (**Hallinta** > **Pumppu**) **Nollaa RileyLink**.
- Muut käyttäjät ovat todenneet seuraavien vaiheiden palauttavan yhteyden, kun muut keinot eivät ole auttaneet: 
    1. Käynnistä puhelin uudelleen
    2. Käynnistä Rileylink-laite uudelleen *samalla, kun* puhelin käynnistyy uudelleen
    3. Avaa AAPS ja anna yhteyden palautua

### Miten selvitän, mitä taajuutta pumppuni käyttää

![Pumpun malli](../images/Medtronic06.png)

Pumpun takapuolelta löydät rivin, jossa on mallinumerosi sekä erityinen 3 kirjaimen koodi. Kaksi ensimmäistä kirjainta määräävät taajuustyypin ja viimeinen värin. Taajuuden mahdolliset arvot ovat:

- NA – Pohjois-Amerikka (taajuuden valinnassa sinun on valittava ”Yhdysvallat ja Kanada (916 MHz)”)
- CA – Kanada (taajuuden valinnassa sinun on valittava ”Yhdysvallat ja Kanada (916 MHz)”)
- WW – muu maailma (taajuuden valinnassa sinun on valittava ”Maailmanlaajuinen (868 MHz)”)

(MedtronicPump-pump-unreachable)=

### Näin korjaat ”Pumppu ei ole tavoitettavissa” -virheen

Jotkin Medtronic-pumput ilmoittavat ”Pumppu ei ole tavoitettavissa” -virheestä **AAPS**-päivityksen jälkeen. Korjaa se vaihtamalla koodaustyyppiä:

1. Siirry kohtaan **Kokoonpano** > **Pumppu** ja napauta **Medtronic**-kortissa **Asetukset**.
2. Aseta **Medtronic-koodaus** -asetukseksi **Laitteistopohjainen 4b6b-koodaus**.

## Mistä saat apua

Medtronic-ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).