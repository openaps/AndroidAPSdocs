# Omnipod DASH

Nämä ohjeet koskevat **Omnipod DASH** -sukupolven pumpun määrittämistä **(EI Omnipod Erosia)**. DASH-ajuri on vakiintunut tapa käyttää looppia Omnipodin kanssa.

```{contents} Table of contents
:depth: 1
:local: true
```

## Omnipod DASH -järjestelmän tekniset tiedot

**Omnipod DASH** -järjestelmän (”DASH”) tärkeimmät ominaisuudet:

- DASH-podit tunnistaa **sinisestä neulansuojuksesta** (vanhemmassa EROS-podissa on läpinäkyvä neulansuojus). Muuten podit ovat fyysisiltä mitoiltaan samanlaisia.
- DASH ei tarvitse BLE-linkkiä tai siltalaitetta (RileyLink-, OrangeLink- tai EmaLink-laitetta EI tarvita).
- DASHin Bluetooth-yhteyttä käytetään vain komentoa lähetettäessä (esim. bolus), ja yhteys katkaistaan heti komennon lähettämisen jälkeen.
- **AAPS** odottaa, että podi on tavoitettavissa, ennen kuin se lähettää komentoja.
- Podin aktivoinnissa **AAPS** etsii uuden DASH-podin ja yhdistää siihen.
- Odotettu kantama puhelimesta: 5–10 metriä (vaihtelee).

(omnipod-dash-constraints)=

## Omnipod DASH -järjestelmän tunnetut AAPS-rajoitukset ja -ongelmat
- Yleinen suositus on käyttää **AAPS**:ää Android 14:ssä tai 16:ssa. Yhteisö on raportoinut Android 15:ssä monia [ongelmia](https://github.com/nightscout/AndroidAPS/issues/3471). Jos kuitenkin käytät Android 15:tä, sinun on todennäköisesti otettava käyttöön **Bluetooth-sidonta** [DASH-asetusten](#omnipod-dash-advanced-settings) osiossa **Lisäasetukset**, jotta podien aktivointi ja käyttö onnistuu. Lisätietoja sidonta-asetuksista on sivulla [Vianmääritys (aloita tästä)](../GettingHelp/GeneralTroubleshooting.md).
- Kesäajan ja aikavyöhykkeen muutoksia ei oteta käyttöön automaattisesti. Kellonajan muutoksen jälkeen sinun on päivitettävä podi käsin: paina DASH-pumppunäkymässä **Päivitä** ja sitten **Aseta aika** (näkyy, kun podin ja puhelimen aikavyöhykkeet eroavat) tai tee **Profiilin vaihto** (katso [Omnipod Dash -aikavyöhykkeen vaihto](#timezone-traveling-with-pumps)).
- DASH tukee basaalitasoja vain 0,05 U/h:n askelin. Jos yrität asettaa **AAPS-profiilissasi** basaalin 0,01:n askelin, AAPS ei anna varoitusta, vaikka podi pyöristää tason ylöspäin 0,05:n askeliin. Jos avaat DASH-pumppunäkymässä **Podin historia** -näkymän, siinä näkyy, että basaaliksi asetettiin 0,05. Tämä tarkoittaa myös, että pienin DASHin sallima basaalitaso **AAPS**:ssä on 0,05 U/h.
- Asetustiedosto sisältää aktiivisen podin käyttöjakson. Vie asetuksesi jokaisen podin aktivoinnin jälkeen, ja lue [Asetusten vienti ja tuonti](#omnipod-dash-export-import) ennen kuin tuot asetuksia.
- Kun uusi basaaliprofiili asetetaan, DASH keskeyttää annostelun ennen uuden basaali**profiilin** asettamista. Jos yhteys katkeaa tai tulee virhe, annostelu voi jäädä keskeytetyksi, kunnes **AAPS** asettaa basaaliprofiilin uudelleen (15 minuutin välein) tai jatkat annostelua käsin. Katso lisätietoja osiosta [Insuliinin annostelun jatkaminen](#omnipod-dash-resuming-insulin-delivery).
- Jos hälytykset on määritetty ja podi on vanhenemassa, podi piippaa, kunnes hälytykset hiljennetään. Katso lisätietoja osiosta [Podin hälytysten hiljentäminen](#omnipod-dash-silencing-pod-alerts).
- Bluetoothiin liittyy useita tunnettuja ongelmia, jotka voivat aiheuttaa ongelmia podin aktivoinnissa. Tunnetut ongelmat ja niiden ratkaisut löydät sivulta [Bluetooth-vianmääritys](../GettingHelp/BluetoothTroubleshooting.md).

(hardware-software-requirements)=

(omnipod-dash-hardware-software-requirements)=
## Laitteisto- ja ohjelmistovaatimukset

- Omnipod DASH -podin tunnistaa sinisestä neulansuojuksesta.

![Omnipod-podi](../images/DASH_images/Omnipod_Pod.png)

- **Yhteensopiva Android-puhelin**, jossa on Bluetooth Low Energy (BLE) (lisätietoja sivulla [Puhelimet](../Getting-Started/Phones.md)). Lisäksi seuraavat tiedot auttavat sinua huomioimaan muita tärkeitä asioita, jotta DASHin aktivointi ja käyttö yhteensopivalla puhelimella onnistuu:
    -  **AAPS**:n Omnipod Dash -ajuri yhdistää DASH-podiin Bluetoothin kautta.  
      **AAPS** muodostaa automaattisesti uuden Bluetooth-yhteyden podiin aina, kun sen täytyy lähettää komento (esim. bolus), ja katkaisee Bluetooth-yhteyden heti komennon lähettämisen jälkeen.
       - **HUOMAUTUS:**
         - Muut **AAPS**:ää käyttävään puhelimeen yhdistetyt Bluetooth-laitteet, kuten nappikuulokkeet, voivat katkaista tai häiritä Bluetooth-yhteyttä. Tällaiset laitteet voivat joissakin puhelinmalleissa aiheuttaa yhteysvirheitä tai ongelmia podin aktivoinnissa. Kun valitset puhelinta Omnipod DASH -kokoonpanoon, kannattaa tutustua [testattujen laitteistokokoonpanojen](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true) luetteloon, jossa on toimiviksi todettuja kokoonpanoja.
         - Bluetoothiin liittyy useita tunnettuja ongelmia, jotka voivat aiheuttaa ongelmia podin aktivoinnissa (katso muita Bluetooth-ongelmia koskevia neuvoja osiosta [Vianmääritys](#omnipod-dash-troubleshooting)), erityisesti osio [Bluetoothiin liittyvät ongelmat](#omnipod-dash-bluetooth-related-issues).
    - Puhelimessa on oltava **Android 12 tai uudempi**, ja **AAPS** on rakennettava ja asennettava [**AAPS:n rakentaminen**](../SettingUpAaps/BuildingAaps.md) -ohjeiden mukaisesti. Käytä aina uusinta julkaistua versiota.
- Tuettu [**jatkuvan glukoosinseurannan järjestelmä (CGM)**](../Getting-Started/CompatiblesCgms.md)

Alla olevat ohjeet kertovat, miten aloitat uuden podin käyttöjakson **AAPS**:llä. Odota, kunnes nykyinen podisi on vanhenemassa, sillä sinun on aktivoitava uusi podi **AAPS**:llä. Kun podi on deaktivoitu, sitä ei voi käyttää tai aktivoida uudelleen: deaktivointi on lopullinen.

## Ennen kuin aloitat

Varmista, että olet lukenut ja ymmärtänyt koko tämän oppaan, osion **Ennen kuin aloitat** sekä osion **[Omnipodin ja AAPS:n rajoitukset ja ongelmat](#omnipod-dash-constraints)**, jotta vältät tunnetut ongelmat.

### **TURVALLISUUS ENSIN** – Sinun **EI PIDÄ** yrittää yhdistää **AAPS**:ää podiin ensimmäistä kertaa, ellei sinulla ole käytettävissäsi kaikkia seuraavia:
1. Ylimääräisiä podeja (vähintään 3 varalla)
2. Varainsuliinia ja monipistoshoidon (MDI) välineet
3. Toimiva Omnipod PDM -laite (siltä varalta, että **AAPS** ei toimi)
4. Tuettu puhelin on välttämätön! (Katso [Laitteisto- ja ohjelmistovaatimukset](#hardware-software-requirements))
5. Oikea AAPS-versio rakennettuna ja asennettuna

### Omnipod Dash PDM -laitteesi muuttuu tarpeettomaksi, kun AAPS:n Dash-ajuri aktivoi podisi.
- Ennen **AAPS**:n käyttöä sinä tai omaisesi olette ohjanneet podia Omnipod PDM -laitteella (tai joillakin alueilla puhelinsovelluksella) ja lähettäneet sillä komentoja DASHille (esim. bolus).
- DASH voi olla yhteydessä vain yhteen Bluetooth-laitteeseen (esim. PDM-laite tai puhelin), jolla sitä ohjataan ja jolla sille lähetetään komentoja.
- Laite, joka aktivoi podin onnistuneesti, on siitä eteenpäin ainoa laite, joka saa olla yhteydessä kyseiseen podiin. Tämä tarkoittaa, että kun aktivoit DASHin Android-puhelimellasi **AAPS**:n avulla, **et voi enää käyttää PDM-laitettasi kyseisen podin kanssa!** Niin kauan kuin podi on aktiivinen, Android-puhelimessasi toimiva **AAPS**:n Dash-ajuri on podisi uusi PDM.
- **ÄLÄ heitä PDM-laitettasi pois!** Sitä suositellaan säilytettäväksi varalaitteena ja hätätilanteita varten, esimerkiksi jos puhelimesi katoaa tai **AAPS** ei toimi oikein.

### Podisi **EI** lopeta insuliinin annostelua, kun se ei ole yhteydessä AAPS:ään.
Oletusbasaalitasot ohjelmoidaan podiin aktivoinnin yhteydessä nykyisen aktiivisen [**profiilin**](../SettingUpAaps/YourAapsProfile.md) mukaisesti.  
Niin kauan kuin **AAPS** toimii, se lähettää basaalitason säätökomentoja, jotka ovat voimassa enintään 120 minuuttia.  
Jos podi jostain syystä ei saa uusia komentoja (esimerkiksi koska yhteys katkesi podin ja puhelimen välisen etäisyyden vuoksi), podi palaa automaattisesti [**profiilissasi**](../SettingUpAaps/YourAapsProfile.md) määritettyihin oletusbasaalitasoihin.

### AAPS-profiilit eivät tue 30 minuutin basaalijaksoja
Jos olet uusi **AAPS**:n käyttäjä ja määrität basaalitason [**profiilisi**](../SettingUpAaps/YourAapsProfile.md) ensimmäistä kertaa, huomaa, että puolelta tunnilta alkavia basaalitasoja ei tueta. Jos Omnipod PDM -laitteessasi on esimerkiksi 1,1 yksikön basaalitaso, joka alkaa klo 9.30 ja kestää 2 tuntia päättyen klo 11.30, tätä basaali**profiilia** ei voi toistaa täsmälleen samanlaisena **AAPS**:ssä.  
Sinun on muutettava tämän 1,1 yksikön basaalitason aikaväliksi joko 9.00–11.00 tai 10.00–12.00. Vaikka DASH-laitteisto itse tukee 30 minuutin jaksoja basaali**profiilissa**, **AAPS** EI tue tätä ominaisuutta.

### 0 U/h:n basaalitasoja profiilissa EI tueta AAPS:ssä
Vaikka DASH tukee nollabasaalia, **AAPS** käyttää automaattisten hoitojen määrittämiseen käyttäjän **profiilin** basaalitason kerrannaisia, joten se ei voi toimia nollabasaalilla.  
Tilapäisen nollabasaalin voi sen sijaan toteuttaa ”Irrota pumppu” -toiminnolla tai yhdistämällä toiminnot Poista loop käytöstä ja Tilapäinen basaali tai Keskeytä loop ja Tilapäinen basaali.  
**HUOM:** Pienin DASHin sallima basaalitaso **AAPS**:ssä on 0,05 U/h.

## DASH-järjestelmän valitseminen AAPS:ssä

Omnipod DASH -ajurin voi valita **AAPS**:ssä **kahdella** tavalla:

### Vaihtoehto 1: Uudet asennukset

Kun asennat **AAPS**:n ensimmäistä kertaa, **Ohjattu käyttöönotto** opastaa sinut **AAPS**:n tärkeimpien ominaisuuksien ja asennusvaatimusten läpi. Kun pääset **Pumppu**-vaiheeseen, valitse **Omnipod Dash**.

![Ohjatun käyttöönoton Pumppu-vaihe, jossa Omnipod Dash](../images/setup-wizard/Wizard-Pump-Omnipod.png)

Jos et ole vielä varma, voit valita nyt **Virtuaalipumppu** -pumpun ja valita **Omnipod Dash** myöhemmin **AAPS**:n käyttöönoton jälkeen (katso vaihtoehto 2).

(omnipod-dash-option-2-config-builder)=
### Vaihtoehto 2: Kokoonpano-näkymä

Olemassa olevassa asennuksessa voit valita **Omnipod Dash** -pumpun **Kokoonpano**-näkymästä:

1. Avaa päänäkymän vasemmasta yläkulmasta **valikko** (☰) ja valitse **Kokoonpano**.
2. Napauta **Pumppu** ja valitse **Omnipod Dash** -valintanappi (*"Pumppuintegraatio Omnipod Dash -pumpulle (uusi Bluetooth-malli, jossa on sininen neulansuojus)"*).

3. Kun se on valittu, **Omnipod Dash** -kortissa näkyy kaksi painiketta:
   - **Asetukset** avaa [DASH-asetukset](#omnipod-dash-settings).
   - **Avaa lisäosa** avaa [DASH-pumppunäkymän](#omnipod-dash-tab).

   ![Omnipod Dash -lisäosa käytössä kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/dash_enabled.png)

### Omnipod-ajurin valinnan tarkistaminen

Tarkistaaksesi, että **Omnipod Dash** on valittu, avaa **Hallinta** (päänäkymän alareunan navigointi) ja napauta **Pumppu**. DASH-pumppunäkymä avautuu seuraavassa osiossa kuvatulla tavalla.

(omnipod-dash-tab)=

## DASH-pumppunäkymä

DASH-pumppunäkymässä hallitset podejasi: aktivoit ja deaktivoit ne, päivität podin tilan, hiljennät hälytykset ja tarkastelet podin historiatietoja. Avaa se valitsemalla **Hallinta** > **Pumppu** tai painamalla **Avaa lisäosa** **Omnipod Dash** -kortissa kohdassa **Kokoonpano** > **Pumppu**.

Tältä näkymä näyttää ilman aktiivista podia:

![DASH-pumppunäkymä ilman aktiivista podia](../images/v4/Pumps/dash_pump_screen.png)

Ja tältä näkymä näyttää, kun podi on aktiivinen:

![DASH-pumppunäkymä, kun podi on aktiivinen](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

Oikean yläkulman **Asetukset**-kuvake (ratas) avaa [DASH-asetukset](#omnipod-dash-settings).

***HUOM:** Jos pumppunäkymän kentässä näkyy (epävarma), päivitä podin tila painamalla **Päivitä**.*

### Kentät

- **Bluetooth-osoite:** Podin Bluetooth-osoite.

- **Yhteyden laatu:** Kuinka luotettavasti **AAPS** saa yhteyden podiin, muodossa *onnistuneet yhteydet / kaikki yhteysyritykset :: onnistumisprosentti*, esimerkiksi `412/420 :: 98.10 %`. Yli 50 onnistuneen yhteyden jälkeen arvo muuttuu keltaiseksi alle 90 %:ssa ja punaiseksi alle 70 %:ssa. Matala arvo viittaa Bluetooth-ongelmaan (katso [Bluetoothiin liittyvät ongelmat](#omnipod-dash-bluetooth-related-issues)).

- **Annostelun tila:** Podin ilmoittama annostelutila raakamuodossa. Tämä kenttä näkyy vain engineering mode -versioissa.

- **Yksilöllinen tunnus:** Yksilöllinen tunnus, jonka **AAPS** antoi podille aktivoinnin aikana.

- **Eränumero (LOT):** Podin valmistuserän numero.

- **Järjestysnumero:** Podin järjestysnumero.

- **Laiteohjelmiston versio:** Podin laiteohjelmiston ja Bluetoothin versiot.

- **Podin aika:** Podin nykyinen kellonaika ja aikavyöhyke. Teksti muuttuu punaiseksi, kun podin aikavyöhyke eroaa puhelimen aikavyöhykkeestä, ja keltaiseksi, kun podin kellonaika poikkeaa yli 10 minuuttia.

- **Podi vanhenee:** Päivämäärä ja kellonaika, jolloin podi vanhenee (72 tuntia aktivoinnin jälkeen). Teksti muuttuu keltaiseksi viimeisten 4 tunnin aikana ennen tätä hetkeä. Se ei koskaan muutu punaiseksi, koska podi jatkaa insuliinin annostelua tämän jälkeenkin.

- **Podin ehdoton päättymisaika:** Podin lisäajan loppu (8 tuntia **Podi vanhenee** -hetken jälkeen, jolloin podin enimmäiskäyttöaika on 80 tuntia). Teksti muuttuu keltaiseksi, kun lisäaika alkaa (**Podi vanhenee** -hetkellä), ja punaiseksi viimeisten 4 tunnin aikana ennen lopullista päättymistä. Lisäajan aikana kentässä näkyy myös jäljellä oleva aika, esimerkiksi *(17 min jäljellä)*. Podi lopettaa insuliinin annostelun lopullisessa päättymishetkessä, ja se on vaihdettava.

  ![Podi vanhenee näkyy keltaisena ja Podin ehdoton päättymisaika punaisena, kun ehdottomaan päättymiseen on alle tunti](../images/v4/Pumps/dash_pump_screen_grace_period.png)

- **Podin tila:** podin tila on **Ei aktiivista podia**, **Käyttöönotto käynnissä**, **Käynnissä**, **Keskeytetty** tai podin vian jälkeen **ALARM**.

- **Viimeisin yhteys:** Kuinka kauan sitten **AAPS** viimeksi oli yhteydessä podiin.

  - *Hetki sitten* – alle 10 sekuntia sitten.

  - *Alle minuutti sitten* – 10–60 sekuntia sitten.

  - *XX minuuttia sitten* – yli 1 minuutti sitten (ja tunnin jälkeen *X tuntia ja XX minuuttia sitten*).

- **Viimeisin bolus:** Viimeisimmän podille lähetetyn boluksen määrä ja kuinka kauan sitten se annettiin. Vahvistamaton bolus on merkitty tekstillä (epävarma).

- **Perusbasaalitaso:** Basaali**profiilisi** nykyiselle kellonajalle ohjelmoitu basaalitaso.

- **Tilapäinen basaalitaso:** Parhaillaan käynnissä oleva tilapäinen basaali (TBR), sen alkamisaika ja kesto. Tämä kenttä näkyy vain, kun TBR on käynnissä.

- **Säiliö:** Näyttää *Yli 50 U jäljellä*, kun säiliössä on jäljellä yli 50 yksikköä. Alle 50 yksikön kohdalla näytetään tarkka määrä. Arvo muuttuu punaiseksi alle 20 yksikön kohdalla.

- **Annosteltu yhteensä:** Säiliöstä annosteltu insuliinin kokonaismäärä. Tämä sisältää esitäyttöön käytetyn insuliinin.

- **Podin aktiiviset hälytykset:** Podissa parhaillaan aktiiviset hälytykset, esimerkiksi *Podi vanhenee pian* tai *Säiliö vähissä*.

- **Virheet:** Podin vika, jos podi on vikaantunut, punaisella muodossa *Podin vika:* ja sen perässä vikakoodi ja nimi, esimerkiksi *Podin vika: 020 ALARM_OCCLUDED*. Aiemmat virheet ja tarkemmat tiedot löydät [Podin historia](#omnipod-dash-view-pod-history) -näkymästä ja lokitiedostoista. Katso [Podin viat](#omnipod-dash-pod-failures).

- **PDM-ilmoitus:** Näkyy vain podin vian jälkeen. Se näyttää vian samalla tavalla kuin Omnipod PDM -laite olisi sen näyttänyt: otsikon (esimerkiksi *Tukos havaittu*, *Tyhjä säiliö* tai *Podi vanhentunut*), mitä tapahtui (esimerkiksi *Insuliinin annostelu pysähtyi. Vaihda podi nyt.*) ja *Viite:*-koodin.

### Painikkeet

Pumppunäkymän alareunan painikkeet muuttuvat podin tilan mukaan. Vain sillä hetkellä järkevät painikkeet näytetään.

- **Päivitä:** Kysyy podilta sen nykyisen tilan.
  - *Käytä sitä podin tilan päivittämiseen ja (epävarma)-merkintöjen poistamiseen kentistä.*
  - *Lisätietoja on alla olevassa [Vianmääritys](#omnipod-dash-troubleshooting)-osiossa.*

- **Hiljennä hälytykset:** Lopettaa podin hälytyspiippaukset (esimerkiksi podin vanhenemisesta tai säiliön vähäisestä insuliinista). Näkyy vain, kun podissa on aktiivinen hälytys. Katso [Podin hälytysten hiljentäminen](#omnipod-dash-silencing-pod-alerts).

- **Jatka annostelua:** Jatkaa insuliinin annostelua keskeytetyssä podissa. Näkyy vain, kun annostelu on keskeytetty. Katso [Insuliinin annostelun jatkaminen](#omnipod-dash-resuming-insulin-delivery).
  - ***Keskeytä**-painiketta ei ole. Jos haluat pysäyttää insuliinin annostelun hetkeksi, valitse **Irrota pumppu** päänäkymän [käyttötilasta](#AapsScreens-loop-status) (napauta verensokeriympyrää): katso [Pumpun irrottaminen](#pumps-cannulas-disconnecting).*

- **Aseta aika:** Päivittää podin puhelimesi aikavyöhykkeeseen lähettämällä basaali**profiilisi** uudelleen. Näkyy vain, kun podin aikavyöhyke eroaa puhelimesi aikavyöhykkeestä.

- [**Aktivoi podi**](#omnipod-dash-activate-pod): Täyttää ja aktivoi uuden podin. Näkyy, kun yksikään podi ei ole aktiivinen.

- [**Deaktivoi podi**](#omnipod-dash-deactivate-pod): Deaktivoi aktiivisen podin. Näkyy heti, kun podi on yhdistetty pariksi **AAPS**:n kanssa, myös silloin, kun aktivointi keskeytyi kesken (esimerkiksi koska podi vikaantui aktivoinnin aikana). **AAPS** pyytää sinua vahvistamaan ennen kuin se deaktivoi podin.

- **Soita testiääni:** Saa podin soittamaan yhden testipiippauksen.

- [**Podin historia**](#omnipod-dash-view-pod-history): Näyttää aktiivisen podin toimintahistorian.

- **Hävitä podi:** Poistaa keskeneräisen podin **AAPS**:stä. Näkyy vain, kun podin aktivointi keskeytyi kesken. **AAPS** pyytää sinua vahvistamaan. Hävittämisen jälkeen **AAPS** ei voi enää olla yhteydessä kyseiseen podiin: irrota se kehostasi.

(omnipod-dash-activate-pod)=

## Podin aktivointi

1. Avaa DASH-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Aktivoi podi**. Ohjattu aktivointi avautuu.

   ![Activate_Pod_2](../images/DASH_images/Activate_Pod/Activate_Pod_2.png)

   Jos et ole koskaan aiemmin aktivoinut **profiilia** **AAPS**:ssä, ohjattu toiminto näyttää ensin **Profiili vaaditaan** -vaiheen: valitse profiili, joka otetaan käyttöön aktivoinnissa, ja jatka.

2. Näkyviin tulee **Täytä podi** -vaihe. Täytä uusi podi insuliinilla, joka riittää 3 päiväksi, **vähintään 80 yksiköllä**. Kuuntele, piippaako podi kahdesti: piippaukset tarkoittavat, että vähimmäismäärä 80 yksikköä on täytetty. Tyhjennä täyttöruisku kokonaan, vaikka olisit jo kuullut kaksi piippausta. Älä vielä poista podin neulansuojusta.

   ***HUOM:** Kun lasket 3 päivän insuliinitarvettasi, muista, että podin esitäyttöön kuluu noin 3–10 yksikköä.*

   ![Activate_Pod_3](../images/DASH_images/Activate_Pod/Activate_Pod_3.png)

   ![Activate_Pod_4](../images/DASH_images/Activate_Pod/Activate_Pod_4.jpg)

   Varmista, että uusi podi ja **AAPS**:ää käyttävä puhelin ovat lähellä toisiaan, ja paina **Seuraava**.

3. Jos käytät **AAPS**:ssä useampaa kuin yhtä insuliinia, näkyviin tulee **Valitse insuliini** -vaihe. Siinä näkyy **Nyt käytössä** -insuliini (tällä hetkellä aktiivinen). Jos täytit podin eri insuliinilla, paina **Vaihda** ja valitse se. **AAPS** tekee tällä insuliinilla **Profiilin vaihto** -toiminnon, kun aktivointi on valmis. Paina **Seuraava**.

   ![Valitse insuliini -vaihe](../images/v4/Pumps/dash_wizard_select_insulin.png)

4. **Alusta podi** -vaiheessa **AAPS** yhdistää uuden podin pariksi ja täyttää sen. Kuulet napsahduksen ja sen jälkeen sarjan tikittäviä ääniä, kun podi tekee esitäytön. Kun tämä on onnistunut, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ![Activate_Pod_5](../images/DASH_images/Activate_Pod/Activate_Pod_5.jpg)    ![Activate_Pod_6](../images/DASH_images/Activate_Pod/Activate_Pod_6.jpg)

   ***HUOM**: Jos näkyviin tulee virheilmoitus, kuten _Haku epäonnistui_ tai _'Could not find an available pod for activation'_ (näin voi käydä), älä hätäile. Paina **Yritä uudelleen**. Useimmiten aktivointi jatkuu sen jälkeen onnistuneesti.*

   ![Activate_Pod_3](../images/DASH_images/Activate_pod_error.png)

   Jos podi on vikaantunut (esimerkiksi koska sen aktivointiaika ylittyi), **Yritä uudelleen**-painikkeen sijaan näkyy **Deaktivoi podi**. Käytä sitä ja aloita alusta uudella podilla.

   Jos painat **Peruuta** ennen kuin aktivointi on valmis, **AAPS** pyytää sinua vahvistamaan, että haluat poistua. Paina **OK** poistuaksesi ohjatusta toiminnosta tai **Peruuta** jäädäksesi.

   ![Poistumisen vahvistus](../images/v4/Pumps/dash_wizard_exit_confirm.png)

5. Jos hallitset pumpun pistokohtien kiertoa **AAPS**:ssä (**Hallitse pumpun pistokohtien kiertoa** [Site Rotation](#Aapsscreens-site-rotation) -asetuksissa), näkyviin tulee **Pistokohdan sijainti** -vaihe. Valitse kehokaaviosta kohta, johon aiot kiinnittää podin, ja paina **Seuraava** tai paina **Ohita**.

   ![Pistokohdan sijainti -vaihe](../images/v4/Pumps/dash_wizard_site_location.png)

6. Valmistele seuraavaksi pistokohta uutta podia varten. Pese kätesi infektioriskin välttämiseksi. Puhdista pistokohta saippualla ja vedellä tai alkoholipyyhkeellä ja anna ihon kuivua kokonaan ilmassa ennen kuin jatkat. Jos kiinnitystarra ärsyttää ihoasi, harkitse ihoa suojaavan pyyhkeen tai suihkeen käyttöä.

   Poista **Kiinnitä podi** -vaiheessa podin sininen muovinen neulansuojus. Jos kanyyli tai jokin muu osa työntyy ulos podista tai podi näyttää epätavalliselta, **LOPETA**: paina **Peruuta** ja aloita alusta uudella podilla. Jos kaikki näyttää olevan **kunnossa**, irrota kiinnitystarran valkoinen suojapaperi ja kiinnitä podi valitsemaasi kohtaan kehossasi.

   Kun olet valmis, paina **Seuraava**.

   ![Activate_Pod_8](../images/DASH_images/Activate_Pod/Activate_Pod_8.jpg)

7. Näkyviin tulee vahvistusikkuna: *Kun painat OK, kanyyli asetetaan.* **Paina OK VAIN, jos olet valmis kanyylin asettamiseen!**

   ![Activate_Pod_9](../images/DASH_images/Activate_Pod/Activate_Pod_9.jpg)

8. **Aseta kanyyli** -vaiheessa **AAPS** asettaa basaaliaikataulusi ja podi asettaa kanyylin. Tämä voi kestää jonkin aikaa (enintään 1–2 minuuttia). **Ole kärsivällinen!**

   ***HUOM:** Hyvä käytäntö on nipistää ihoa kanyylin asetuskohdan läheltä ennen kuin kanyyli asetetaan. Tämä auttaa neulaa menemään sisään tasaisesti ja pienentää tukosten riskiä.*

   ![Activate_Pod_10](../images/DASH_images/Activate_Pod/Activate_Pod_10.png)    ![Activate_Pod_11](../images/DASH_images/Activate_Pod/Activate_Pod_11.jpg)

9. Kun kanyyli on asetettu onnistuneesti, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ![Activate_Pod_12](../images/DASH_images/Activate_Pod/Activate_Pod_12.jpg)

10. Näkyviin tulee **Podi aktivoitu** -vaihe. Tarkista, että kanyyli on asettunut oikein, ja vaihda podi, jos epäilet, ettei se ole.

    Paina **Valmis**.

    Onnittelut! Olet nyt aloittanut uuden podin käyttöjakson.

    ![Activate_Pod_13](../images/DASH_images/Activate_Pod/Activate_Pod_13.jpg)

11. Olet taas DASH-pumppunäkymässä. Siinä näkyvät nyt aktiivisen podisi tiedot, kuten nykyinen basaalitaso, säiliön insuliinimäärä, annosteltu insuliini sekä podin virheet ja hälytykset. **Aktivoi podi** korvautuu painikkeella **Deaktivoi podi**: et voi aktivoida toista podia deaktivoimatta ensin aktiivista podia.

    ***HUOM:** Lisätietoja näytetyistä tiedoista on osiossa [DASH-pumppunäkymä](#omnipod-dash-tab).*

    ![Activate_Pod_15](../images/DASH_images/Activate_Pod/Activate_Pod_15.jpg)

    ***HUOM:** Hyvä käytäntö on viedä asetukset podin aktivoinnin JÄLKEEN. Vie asetuksesi jokaisen podin vaihdon jälkeen ja kerran kuukaudessa. Kopioi viety asetustiedosto pilvitallennukseen (esimerkiksi Google Driveen) tai muualle kuin puhelimeesi siltä varalta, että puhelin katoaa (katso [**Asetusten vienti**](../Maintenance/ExportImportSettings.md)).*

Jos aiempi aktivointi keskeytyi podin täytön jälkeen, **Aktivoi podi** -painike jatkaa **Kiinnitä podi** -vaiheesta.

(omnipod-dash-deactivate-pod)=

## Podin deaktivointi

Normaalisti podi kestää kolme päivää (72 tuntia) ja lisäksi 8 tunnin lisäajan podin vanhenemisvaroituksen jälkeen: yhteensä 80 tuntia.

Podin deaktivointi (joko koska se vanheni tai koska se vikaantui):

1. Avaa DASH-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Deaktivoi podi**.

   ![Deaktivoi podi -painike DASH-pumppunäkymässä](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

2. Paina **Deaktivoi podi** -vaiheessa **Seuraava**. Ikkunassa kysytään *Deaktivoitua podia ei voi käyttää uudelleen. Deaktivoidaanko tämä podi nyt?* Paina **OK** aloittaaksesi podin deaktivoinnin tai **Peruuta** säilyttääksesi sen. Deaktivointi keskeyttää kaiken insuliinin annostelun, eikä sitä voi perua.

   ![Deactivate_Pod_3](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_3.jpg)

   ![Vahvistus ennen podin deaktivointia](../images/v4/Pumps/dash_deactivate_confirm.png)

3. **Deaktivoidaan podia** -vaihe näkyy, kun **AAPS** deaktivoi podia. Podi piippaa vahvistukseksi, että deaktivointi onnistui.

   ![Deactivate_Pod_4](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_4.jpg)

   ```{admonition} Older screenshot
   :class: note
   Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä ohjattu toiminto näyttää edistymisen yläreunassa pisterivinä edistymispalkin sijaan.
   ```

   Kun deaktivointi on onnistunut, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ![Deactivate_Pod_5](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_5.jpg)

   Jos deaktivointi epäonnistuu, näkyviin tulee virheilmoitus ja **Hävitä podi** -painike. Lue alla oleva osio [Podin hävittäminen](#omnipod-dash-discard-pod) ennen kuin käytät sitä. Voit myös painaa **Peruuta** ja yrittää **Deaktivoi podi** -toimintoa myöhemmin uudelleen.

4. Näkyviin tulee **Podi deaktivoitu** -vaihe. Irrota podi kehostasi ja paina **Valmis**.

   ![Deactivate_Pod_6](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_6.jpg)

5. Olet taas DASH-pumppunäkymässä. Tarkista, että **Podin tila** -kentässä näkyy **Ei aktiivista podia** ja että **Aktivoi podi** -painike näkyy taas.

   ![DASH-pumppunäkymä, jossa näkyy Ei aktiivista podia](../images/DASH_images/Enable_Dash/Enable_Dash_4.jpg)

(omnipod-dash-discard-pod)=

### Podin hävittäminen

Hävitä podi vain, jos kaikki yhteysyritykset siihen epäonnistuvat jatkuvasti. Jos **AAPS** saa vielä yhteyden podiin, käytä sen sijaan **Deaktivoi podi** -toimintoa.

- **AAPS** pyytää sinua vahvistamaan ennen kuin se hävittää podin.
- Sen jälkeen **AAPS** ei voi enää olla yhteydessä kyseiseen podiin.
- **Insuliinin annostelua EI ole keskeytetty**, koska podia ei deaktivoitu asianmukaisesti. **Irrota podi kehostasi!**
- **Podi hävitetty** -vaihe vahvistaa, että podin tilatiedot on hävitetty. Paina **Valmis**. Voit nyt aktivoida uuden podin.

(omnipod-dash-silencing-pod-alerts)=

## Podin hälytysten hiljentäminen

Tässä osiossa kerrotaan, miten lopetat podin piippaukset, kun podin käyttöikä lähestyy loppuaan. Piippausten alkamisaika riippuu **Hälytykset**-asetuksista (katso [DASH-asetukset](#omnipod-dash-settings)):

- **Muistutus tuntia ennen vanhenemista (72 tuntia):** kuinka monta tuntia ennen 72 tunnin vanhenemista podi alkaa piipata.
- **Hälytys tuntia ennen sammumista (80 tuntia):** kuinka monta tuntia ennen 80 tunnin sammumista podi piippaa uudelleen.

Podin enimmäiskäyttöaika on 80 tuntia (3 päivää 8 tuntia). Podin valmistaja suosittelee kuitenkin, ettei 72 tuntia (3 päivää) ylitetä.

***HUOM**: **Hiljennä hälytykset** -painike näkyy DASH-pumppunäkymässä vain, kun podissa on aktiivinen hälytys, esimerkiksi podin vanheneminen tai säiliö lähes tyhjä. Jos **Hiljennä hälytykset** -painike ei näy, mutta kuulet podin piippaavan, paina **Päivitä**.*

1. Kun muistutusaika koittaa, podi piippaa kertoakseen, että se vanhenee pian ja että se on vaihdettava. DASH-pumppunäkymän **Podi vanhenee (1)** -kentässä näkyy tarkka aika, jolloin podi vanhenee (72 tuntia aktivoinnin jälkeen). Teksti muuttuu keltaiseksi 4 tuntia ennen tätä hetkeä. Sen jälkeen **Podin ehdoton päättymisaika** muuttuu keltaiseksi ja näyttää jäljellä olevan ajan siihen, kun podi lopettaa insuliinin annostelun. **Podin aktiiviset hälytykset (2)** -kentässä näkyy **Podi vanhenee pian**, ja **Hiljennä hälytykset (3)** -painike tulee näkyviin.

   ![ACK_alerts_1](../images/DASH_images/ACK_Alerts/ACK_ALERTS_1.png)

2. Paina **Hiljennä hälytykset**. **AAPS** lähettää podille komennon lopettaa vanhenemispiippaukset.

   ![ACK_alerts_2](../images/DASH_images/ACK_Alerts/ACK_ALERTS_2.png)

   ```{admonition} Older screenshot
   :class: note
   Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta, jossa tämä näkymä oli **DASH**-välilehti. **AAPS** 4:ssä **Hiljennä hälytykset** -painike on DASH-pumppunäkymässä (**Hallinta** > **Pumppu**).
   ```

3. Kun hälytykset on vaiennettu, hälytys ei enää näy **Podin aktiiviset hälytykset** -kentässä, **Hiljennä hälytykset** -painike katoaa ja podi lopettaa vanhenemispiippaukset.

   ![ACK_alerts_3](../images/DASH_images/ACK_Alerts/ACK_ALERTS_3.png)

   ```{admonition} Older screenshot
   :class: note
   Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta, jossa näytettiin vahvistusikkuna. **AAPS** 4:ssä tarkistat tuloksen DASH-pumppunäkymästä: hälytys on poistunut **Podin aktiiviset hälytykset** -kentästä.
   ```

   Jos komento epäonnistuu, **AAPS** näyttää varoitusikkunan, joka alkaa tekstillä *Hälytysten hiljentäminen epäonnistui*. Paina **Päivitä** ja yritä uudelleen.

Säiliö lähes tyhjä -hälytys toimii samalla tavalla. Kun podissa jäljellä oleva insuliini laskee **Hälytykset**-asetuksissa määritettyyn **Yksiköiden määrä** -määrään, podi piippaa. **Säiliö**-kentässä näkyy jäljellä oleva määrä, **Podin aktiiviset hälytykset** -kentässä näkyy **Säiliö vähissä**, ja **Hiljennä hälytykset** -painike tulee näkyviin. Lopeta piippaukset painamalla **Hiljennä hälytykset** ja suunnittele seuraava podin vaihto.

![DASH-pumppunäkymä, jossa on Säiliö vähissä -hälytys](../images/v4/Pumps/dash_low_reservoir_alert.png)

(omnipod-dash-view-pod-history)=

## Podin historiatietojen tarkastelu

Tässä osiossa kerrotaan, miten tarkastelet aktiivisen podisi historiatietoja ja suodatat niitä toiminnon tyypin mukaan. Podin historiatiedoissa näkyvät aktiiviselle podillesi lähetetyt komennot ja niiden tulokset podin kolmen päivän (72–80 tunnin) käyttöiän ajalta.

Niistä on hyödyllistä tarkistaa podille lähetetyt bolukset, TBR:t ja basaalikomennot. Muut luokat auttavat vianmäärityksessä ja näyttävät vikaan johtaneiden tapahtumien järjestyksen.

**HUOM:** **Vain viimeisin komento voi olla epävarma**. Uusia komentoja *ei lähetetä*, ennen kuin **viimeisin ”epävarma” komento on ”vahvistettu” tai ”hylätty”**. ”Korjaa” epävarma komento painamalla DASH-pumppunäkymässä **Päivitä**.

1. Avaa DASH-pumppunäkymä ja paina **Podin historia**.

   ![Pod_history_2](../images/DASH_images/Pod_History/Pod_history_2.jpg)

   ```{admonition} Older screenshot
   :class: note
   Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä **Podin historia** on painike suoraan DASH-pumppunäkymässä eikä **Pod Management** -valikossa.
   ```

2. **Podin historia** -näkymä avautuu, ja **Kaikki**-suodatin on valittuna. Siinä luetellaan jokainen komento aikoineen ja tuloksineen päivittäin ryhmiteltynä, uusin ensin. Näytä vain yksi komentotyyppi yläreunan suodatinpainikkeilla (esimerkiksi **Bolukset** tai **Basaalit**). Palaa DASH-pumppunäkymään painamalla takaisin-nuolta.

   ![Podin historian suodatinpainikkeet](../images/DASH_images/Pod_History/Pod_history_3.jpg) ![Podin historialuettelo, jossa on TBR:iä, SMB ja basaalikorjaus](../images/v4/Pumps/dash_pod_history_list.png)

   Bolusten kohdalla määrän perässä näkyy bolustyyppi, jos kyseessä ei ole tavallinen bolus, esimerkiksi *0.05 U (SMB)* tai *0.05 U (Basaalikorjaus)*. Basaalikorjaus on hyvin pieni bolus (yksi podin pulssi, 0,05 U), jonka ajuri lähettää itsestään; et pyytänyt sitä.

   ```{admonition} Why basal corrections happen
   :class: note
   Podi annostelee basaali-insuliinia 0,05 U:n pulsseina, jotka ajoitetaan sisäisellä kellolla. Aina kun basaalitaso muuttuu (esimerkiksi kun loop asettaa uuden **TBR**:n), podi käynnistää tämän kellon uudelleen, ja pulssi, jota kohti se oli laskemassa, menetetään. Koska loop muuttaa basaalitasoa usein, etenkin yöllä, podi voi lopulta annostella vähemmän basaali-insuliinia kuin odotettiin.

   **AAPS** vertaa podin ilmoittamaa annosteltua basaali-insuliinia siihen, mitä sen olisi pitänyt annostella. Kun vaje on puoli pulssia tai enemmän, ajuri annostelee yhden ylimääräisen pulssin basaalikorjauksena, jotta saat silti profiilisi ja loopin pyytämän basaali-insuliinin. Korjausta ei lähetetä, kun podi on keskeytettynä tai kun nolla-**TBR** on käynnissä.
   ```

(omnipod-dash-settings)=

## DASH-asetukset

Dash-ajurin asetukset voi avata kahdella tavalla:

- Paina [DASH-pumppunäkymän](#omnipod-dash-tab) oikean yläkulman **Asetukset**-kuvaketta (ratas).
- Avaa päänäkymän vasemmasta yläkulmasta **valikko** (☰) ja valitse **Kokoonpano** > **Pumppu**. Paina **Omnipod Dash** -kortissa **Asetukset**.

Asetukset on ryhmitelty neljään avattavaan osioon: **Vahvistusäänimerkit**, **Hälytykset**, **Ilmoitukset** ja **Lisäasetukset**. Avaa osio napauttamalla sitä:

![DASH-asetukset](../images/v4/Pumps/dash_settings.png)

Useimmat asetukset ovat päälle/pois-kytkimiä.

### Vahvistusäänimerkit

![Dash_settings_4](../images/DASH_images/Dash_settings/Dash_settings_4.jpg)

Podin vahvistuspiippaukset bolusten, basaalin, SMB:n ja TBR:n annostelusta ja muutoksista.

**Bolusäänimerkit käytössä:** Podi piippaa, kun bolus annostellaan. Oletuksena päällä.

**Basaaliäänimerkit käytössä:** Podi piippaa, kun uusi basaalitaso asetetaan tai kun aktiivinen basaalitaso perutaan tai sitä muutetaan. Oletuksena pois.

**SMB-äänimerkit käytössä:** Podi piippaa, kun SMB annostellaan. Oletuksena päällä.

**TBR-äänimerkit käytössä:** Podi piippaa, kun TBR asetetaan tai perutaan. Oletuksena pois.

### Hälytykset

![Dash_settings_5](../images/DASH_images/Dash_settings/Dash_settings_5.jpg)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä nämä asetukset ovat avattavassa **Hälytykset**-osiossa.
```

Podin hälytykset podin vanhenemisesta, sammumisesta ja säiliön vähäisestä insuliinista. Kun muutat näitä asetuksia podin ollessa aktiivinen, **AAPS** lähettää uudet hälytysasetukset podille.

***HUOM:** **AAPS** näyttää AINA ilmoituksen jokaisesta hälytyksestä, kun **AAPS** on ollut yhteydessä podiin hälytyksen laukeamisen jälkeen. Ilmoituksen sulkeminen EI lopeta podin hälytystä. Lopeta hälytys avaamalla DASH-pumppunäkymä ja painamalla **Hiljennä hälytykset**.*

**Vanhenemismuistutus käytössä:** Kun tämä on päällä, podi piippaa, kun muistutusaika koittaa. Oletuksena päällä.

**Muistutus tuntia ennen vanhenemista (72 tuntia):** Kuinka monta tuntia ennen podin 72 tunnin vanhenemista muistutus alkaa (1–24 tuntia; oletus 4).

**Vanhenemishälytys käytössä:** Kun tämä on päällä, podi piippaa, kun hälytysaika koittaa, ja uudelleen 1 tunti ennen sammumista. Oletuksena päällä.

**Hälytys tuntia ennen sammumista (80 tuntia):** Kuinka monta tuntia ennen podin 80 tunnin sammumista hälytys alkaa (1–8 tuntia; oletus 8).

**Säiliö vähissä -hälytys käytössä:** Podi hälyttää, kun säiliössä jäljellä oleva insuliini laskee **Yksiköiden määrä** -asetuksen arvoon. Oletuksena päällä.

**Yksiköiden määrä:** Yksikkömäärä, jossa säiliö lähes tyhjä -hälytys laukeaa (5–50 yksikköä; oletus 20).

### Ilmoitukset

![Dash_settings_6](../images/DASH_images/Dash_settings/Dash_settings_6.jpg)

Valitse, soittaako **AAPS** äänen ilmoitustensa yhteydessä, kun on epävarmaa, annosteltiinko TBR, SMB tai bolus, ja kun annostelu on keskeytetty.

***HUOM:** Nämä ovat vain puhelimen ilmoituksia; podi itse ei piippaa.*

**Ääni epävarmoille TBR-ilmoituksille käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun **AAPS** ei ole varma, asetettiinko TBR.

**Ääni epävarmoille SMB-ilmoituksille käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun **AAPS** ei ole varma, annosteltiinko SMB.

**Ääni epävarmoille bolusilmoituksille käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun **AAPS** ei ole varma, annosteltiinko bolus.

**Ääni annostelun keskeytyksen ilmoituksessa käytössä:** Soittaa äänen ilmoituksen yhteydessä, kun insuliinin annostelu on keskeytetty.

(omnipod-dash-advanced-settings)=

### Lisäasetukset

![Lisäasetukset-osio](../images/v4/Pumps/dash_settings_advanced.png)

**Bluetooth-sidonta:** Sitoo (bonding) podin puhelimeen Bluetoothin kautta. Kokeile sitä vain, jos podi ei pysty pitämään vakaata yhteyttä, esimerkiksi Android 15:ssä (katso [Omnipod DASH -järjestelmän tunnetut AAPS-rajoitukset ja -ongelmat](#omnipod-dash-constraints)). Kun se on päällä, puhelin näyttää pariliitospyyntöjä, jotka sinun on hyväksyttävä. Jätä se pois päältä, jos podi saa yhteyden ongelmitta. Sillä ei ole vaikutusta Android 15:tä vanhemmissa versioissa. Oletuksena pois.

## Insuliinin ja kanyylin ikä

Päänäkymän [tilarivillä](#screens-sensor-level-battery) näkyy insuliinisi ja kanyylisi ikä. Omnipodissa nämä toimivat hieman eri tavalla kuin letkullisissa pumpuissa: kanyylin rivin nimi on **Patch-pumppu**.

**AAPS** kirjaa kanyylin vaihdon ja insuliinin vaihdon automaattisesti aina, kun aktivoit podin. Tämä nollaa **Patch-pumppu**- ja **Insuliini**-iät jokaisen podin vaihdon jälkeen. Sinun ei tarvitse kirjata niitä itse **Esitäyttö/täyttö**-toiminnolla. Tämä johtuu siitä, että podi asettaa kanyylin suoraan ihoon kiinnityskohdassaan: Omnipodissa ei ole letkua.

**Pumpun paristo** -ikää ei ilmoiteta: paristo ja insuliinisäiliö ovat sisäänrakennettuja jokaiseen podiin, ja paristo kestää aina pidempään kuin itse podi (enintään 80 tuntia).

![Laajennettu tilapaneeli Omnipod DASHin kanssa: Patch-pumppu- ja Insuliini-iät, ei Pumpun paristo -riviä](../images/v4/Pumps/dash_status_panel.png)

### Taso

**Insuliinin määrä**

Näytetty insuliinimäärä on podin ilmoittama määrä. Podi ilmoittaa kuitenkin säiliön todellisen insuliinimäärän vasta, kun se on alle 50 yksikköä. Siihen asti näytetään *Yli 50 U jäljellä*. Ilmoitettu määrä ei ole tarkka: kun podi ilmoittaa säiliön olevan ”tyhjä”, säiliössä on useimmiten vielä muutama yksikkö insuliinia jäljellä.

DASH-pumppunäkymä näyttää määrän seuraavasti:

  * **Yli 50 U jäljellä** – Podi ilmoittaa säiliössä olevan yli 50 yksikköä.
  * **Alle 50 yksikköä** – Säiliössä jäljellä olevan insuliinin tarkka määrä podin ilmoittamana.

Lisähuomautus:
  * **SMS** – Palauttaa SMS-vastauksissa arvon tai yli 50 yksikön kohdalla 50+U.
  * **Nightscout** – Lähettää arvon 50 yksikköä ja tunnisteen *50+ U*, kun yksiköitä on yli 50: Nightscout näyttää *50+ U*. Sovellukset, jotka lukevat vain luvun, näyttävät arvon 50.

(omnipod-dash-troubleshooting)=

## Vianmääritys

Tässä osiossa käsitellään Omnipod DASHin ja AAPS:n yleisiä tunnettuja ongelmia ja niiden ratkaisuja. Dokumentaatiossa on myös osio [Vianmääritys (aloita tästä)](../GettingHelp/GeneralTroubleshooting.md), joka kannattaa lukea, sillä se käsittelee myös joitakin podin ongelmiin liittyviä aiheita.

---

(omnipod-dash-bluetooth-related-issues)=

## Bluetoothiin liittyvät ongelmat

Bluetooth-yhteyksien tunnetut ongelmat, pumppujen tai podien yhteyskatkokset sekä aktivointi- ja yhteysongelmat: katso [Bluetooth-vianmääritys](../GettingHelp/BluetoothTroubleshooting.md)

---

(omnipod-dash-delivery-suspended)=

### Annostelu keskeytetty

  - DASH-pumppunäkymässä ei ole **Keskeytä**-painiketta. Jos haluat pysäyttää insuliinin annostelun hetkeksi, avaa [käyttötila](#AapsScreens-loop-status) napauttamalla päänäkymän verensokeriympyrää ja valitse **Irrota pumppu** ja tarvitsemasi kesto. **AAPS** asettaa podiin nolla-**TBR**:n ja pitää **IOB**:n oikeana. Katso [Pumpun irrottaminen](#pumps-cannulas-disconnecting).
  - **Profiilin vaihto** -toiminnon aikana DASHin täytyy keskeyttää annostelu ennen uuden basaali**profiilin** asettamista. Jos yhteys katkeaa näiden kahden komennon välillä, annostelu voi jäädä keskeytetyksi. Kun näin käy:
     - Insuliinia ei annostella lainkaan: ei basaalia, SMB:tä, käsin annettuja boluksia jne.
     - Saatat saada ilmoituksen, että toista komennoista ei ole vahvistettu: tämä riippuu siitä, missä vaiheessa virhe tapahtui.
     - **AAPS** yrittää asettaa uuden basaaliprofiilin 15 minuutin välein.
     - Jos annostelu on edelleen keskeytettynä (annostelun jatkaminen epäonnistui), **AAPS** näyttää 15 minuutin välein ilmoituksen, että annostelu on keskeytetty.
     - DASH-pumppunäkymässä näkyy [**Jatka annostelua**](#omnipod-dash-resuming-insulin-delivery) -painike, jos haluat jatkaa annostelua käsin.
     - Jos **AAPS** ei pysty itse jatkamaan annostelua (näin käy, jos podi ei ole tavoitettavissa, ääni on mykistetty jne.), podi alkaa piipata 4 kertaa minuutissa 3 minuutin ajan, ja tämä toistuu 15 minuutin välein, jos annostelu on ollut keskeytettynä yli 20 minuuttia.
  - Jos komentoja ei ole vahvistettu, vahvista tai hylkää ne painamalla DASH-pumppunäkymässä **Päivitä**.

*****HUOM:** Kun kuulet podin piippaavan, älä oleta, että annostelu jatkuu, ennen kuin olet tarkistanut puhelimen. Annostelu voi jäädä keskeytetyksi, ***joten sinun on tarkistettava se!******

(omnipod-dash-resuming-insulin-delivery)=

#### Insuliinin annostelun jatkaminen

Kun insuliinin annostelu on keskeytetty, sinun on käskettävä podia jatkamaan insuliinin annostelua. Kun komento on käsitelty onnistuneesti, podi annostelee taas insuliinia aktiivisen basaali**profiilisi** nykyisen kellonajan basaalitason mukaan. Podi hyväksyy taas bolus-, **TBR**- ja **SMB**-komennot.

1. Avaa DASH-pumppunäkymä ja tarkista, että **Podin tila** -kentässä näkyy **Keskeytetty**. Paina **Jatka annostelua**, niin podi jatkaa normaalia insuliinin annostelua.

   ![Resume_1](../images/DASH_images/Resume/Resume_1.jpg)

2. Kun komento onnistui, **Podin tila** -kentässä näkyy **Käynnissä** ja **Jatka annostelua** -painike katoaa.

   Jos komento epäonnistuu, **AAPS** näyttää varoitusikkunan, joka alkaa tekstillä *Annostelun jatkaminen epäonnistui*. Paina **Päivitä** ja yritä uudelleen.

   ![Annostelun jatkaminen epäonnistui -varoitus](../images/v4/Pumps/dash_resume_failed.png)

---
(omnipod-dash-pod-failures)=

### Podin viat

- Podit vikaantuvat toisinaan monista eri syistä, myös itse podin laitteistovikojen vuoksi.
- Hyvä käytäntö on olla tekemättä tuki- tai vaihtopyyntöjä Insuletille, koska AAPS ei ole hyväksytty tapa käyttää podeja.
- Syyn selvittämistä helpottava luettelo vikakoodeista [**löytyy täältä**](https://github.com/openaps/openomni/wiki/Fault-event-codes).

Kun podi vikaantuu, se lopettaa insuliinin annostelun ja piippaa jatkuvasti. **AAPS** näyttää päänäkymässä ilmoituksen, jossa on vikakoodi ja nimi sekä *Viite:*-koodi, esimerkiksi *Podin vika: 020 ALARM_OCCLUDED*. Sulje ilmoitus painamalla **Hylkää**. Tämä ei lopeta podin piippausta.

![Podin vikailmoitus](../images/v4/Pumps/dash_pod_fault_notification.png)

DASH-pumppunäkymässä **Podin tila** -kentässä näkyy **ALARM**, **Virheet**-kentässä näkyy podin vika, ja **PDM-ilmoitus** -kenttä selittää sen, esimerkiksi *Tukos havaittu. Insuliinin annostelu pysähtyi. Vaihda podi nyt. Tarkista verensokerisi*.

![DASH-pumppunäkymä podin vian jälkeen](../images/v4/Pumps/dash_pump_screen_pod_fault.png)

Vikaantunutta podia ei voi käyttää uudelleen. Tarkista verensokerisi, [deaktivoi podi](#omnipod-dash-deactivate-pod) ja aktivoi uusi.

---
### Virheen 49 aiheuttamien podivikojen ehkäiseminen

Tämä vika liittyy podin virheelliseen tilaan komentoa varten tai virheeseen insuliinin annostelukomennon aikana. Tällöin ajuri ja podi ovat eri mieltä todellisesta tilasta. Podi reagoi tähän (sisäänrakennetun turvatoiminnon vuoksi) virhekoodilla 49 (0x31), josta se ei voi palautua. Tuloksena on niin sanottu ”screamer”: pitkä, ärsyttävä piippaus, jonka voi lopettaa vain lävistämällä reiän oikeaan kohtaan podin takapuolella. ”49 pod failure” -vian tarkkaa syytä on usein vaikea jäljittää. Näin voi käydä esimerkiksi sovelluksen kaatumisen jälkeen, kehitysversiota käytettäessä tai uudelleenasennuksen jälkeen.

---

### Pumppu ei ole tavoitettavissa -hälytykset

Kun podiin ei saada yhteyttä ennalta määritetyn ajan kuluessa, näytetään ”Pumppu ei ole tavoitettavissa” -hälytys. ”Pumppu ei ole tavoitettavissa” -hälytykset voi määrittää painamalla päänäkymän oikean yläkulman **Asetukset**-kuvaketta (ratas) ja valitsemalla sitten **Paikalliset hälytykset** ➜ **Pumpun yhteyskatkon raja**. Suositeltu arvo on hälytys **120** minuutin jälkeen.

---
(omnipod-dash-export-import)=
### Asetusten vienti ja tuonti

Kun viet **AAPS**:n asetukset, voit palauttaa kaikki asetuksesi ja tehtäväsi esimerkiksi **AAPS**:n uudelleenasennuksen jälkeen tai uudessa puhelimessa. **Vie asetuksesi heti jokaisen podin aktivoinnin jälkeen** ja kopioi tiedosto turvalliseen paikkaan puhelimesi ulkopuolelle (esimerkiksi Google Driveen), jotta myös aktiivinen podi voidaan palauttaa. Katso [Varmuuskopioiden luominen ja palauttaminen](#ExportImportSettings-Settings-Export).

```{admonition} Importing settings can end your active Pod
:class: warning
Puhelimessa, joka jo ohjaa podia, jätä **Korvaa myös pumpun asetukset** valitsematta: podin käyttöjakso säilyy, ja vain muut asetukset tuodaan. Valitse se vain uudessa puhelimessa ja vain tiedostolla, joka on viety parhaillaan käyttämäsi podin aikana. Katso [Letkuttomat pumput](#ExportImportSettings-tubeless-pumps).
```

Jos tuodut asetukset sisältävät podin, joka ei ole enää aktiivinen, katso seuraava osio.

---
### Passiivisen podin tilatietoja sisältävien asetusten tuominen

Kun tuot asetuksia, jotka sisältävät tietoja podista, joka ei ole enää aktiivinen, AAPS yrittää yhdistää siihen, mikä luonnollisesti epäonnistuu. Tässä tilanteessa et voi aktivoida uutta podia.

Vanhan podin käyttöjakson poistaminen:
1. Paina DASH-pumppunäkymässä **Deaktivoi podi**. Deaktivointi epäonnistuu todennäköisesti.
2. Kun se epäonnistuu, paina **Hävitä podi** ja vahvista (katso [Podin hävittäminen](#omnipod-dash-discard-pod)).
3. Kun vanha podi on poistettu, voit aktivoida uuden podin.

### Generic error: java.lang.IllegalStateException: Trying to set a Bluetooth Address to ***, but it is already set to ***.

Jos saat tämän virheen yrittäessäsi ottaa uutta podia käyttöön, **AAPS** epäonnistuu, koska sen kokoonpanoon on yhä tallennettu vanhan podin asetukset.

![omnipod_address_in_use](../images/DASH_images/Errors/omnipod_address_in_use.png)

Näin voi käydä, jos palautat tiedot varmuuskopiosta tai podin deaktivointi epäonnistuu.

Ratkaise tilanne painamalla **Peruuta** ja poistumalla aktivoinnista. Paina DASH-pumppunäkymässä **Hävitä podi**, jos se näkyy. Muussa tapauksessa paina **Deaktivoi podi**, ja kun deaktivointi epäonnistuu, paina **Hävitä podi** (katso [Podin hävittäminen](#omnipod-dash-discard-pod)).

Nyt sinun pitäisi pystyä aktivoimaan uusi podi.

---
### AAPS:n uudelleenasennus

Kun poistat **AAPS**:n asennuksen, menetät kaikki asetuksesi, tehtäväsi ja nykyisen podin käyttöjakson. **Jotta voit palauttaa ne, varmista, että sinulla on tuore asetusten vientitiedosto!**

Kun podi on aktiivinen, käytä nykyisen podin käyttöjakson aikana tehtyä vientiä (katso [Asetusten vienti ja tuonti](#omnipod-dash-export-import)).

1. Vie asetuksesi ja tallenna kopio turvalliseen paikkaan (esim. Google Driveen).
2. Poista **AAPS**:n asennus ja käynnistä puhelin uudelleen.
3. Asenna **AAPS**:n uusi versio.
4. Tuo asetuksesi.
5. Tarkista kaikki asetukset (voit myös tuoda asetukset uudelleen).
6. Aktivoi uusi podi.
7. Kun olet valmis: vie nykyiset asetukset.

---
### AAPS:n päivittäminen uudempaan versioon

Useimmiten asennusta ei tarvitse poistaa. Voit tehdä ”päälle”-asennuksen (in-place) käynnistämällä uuden version asennuksen. Tämä onnistuu myös podin käyttöjakson ollessa käynnissä.

1. Vie asetuksesi.
2. Asenna **AAPS**:n uusi versio.
3. Varmista, että asennus onnistui
4. Jatka podin annostelua tai aktivoi uusi podi.
5. Kun olet valmis: vie nykyiset asetukset.

---
### Omnipod-ajurin hälytykset

Omnipod Dash -ajuri näyttää **päänäkymässä** erilaisia omia hälytyksiään. Useimmat niistä ovat tiedotteita, jotka voi sulkea, mutta osa vaatii käyttäjältä toimenpiteitä hälytyksen syyn ratkaisemiseksi.

Alla on yhteenveto tärkeimmistä hälytyksistä, joita saatat kohdata:

- *Podin vika: XXX NAME* ja sen perässä *Viite: ...*: podi on vikaantunut ja lopettanut insuliinin annostelun. Vaihda podi. Katso [Podin viat](#omnipod-dash-pod-failures).
- *Ei aktiivista podia*: podin käyttöjaksoa ei löytynyt. Tämä ilmoitus palaa jatkuvasti, kunnes aktivoit uuden podin. Kun podi on aktivoitu, ilmoitus katoaa automaattisesti.
- *Insuliinin annostelu keskeytetty*: podi on keskeyttänyt insuliinin annostelun. Katso [Insuliinin annostelun jatkaminen](#omnipod-dash-resuming-insulin-delivery).
- *Basaaliprofiilin asettaminen on ehkä epäonnistunut. Annostelu voi olla keskeytetty! Päivitä podin tila käsin pumppunäkymässä ja jatka annostelua tarvittaessa.* Basaali**profiilin** asettaminen podiin on ehkä epäonnistunut. Paina DASH-pumppunäkymässä **Päivitä** ja paina **Jatka annostelua**, jos se näkyy.
- *SMB:n (X U) onnistumista ei voitu varmistaa. Päivitä podin tila, jotta komento vahvistetaan tai hylätään.* **AAPS** ei pystynyt vahvistamaan, että **SMB** annosteltiin. Paina DASH-pumppunäkymässä **Päivitä** ja tarkista **Viimeisin bolus** -kenttä.
- *Boluksen annostelun tila on epävarma. Päivitä podin tila, niin näet, onnistuiko bolus.* Sama koskee tavallista bolusta: paina DASH-pumppunäkymässä **Päivitä**.
- *Podin aikavyöhyke poikkeaa puhelimen aikavyöhykkeestä. Basaalitaso on väärä. Korjaa vaihtamalla profiili* Katso kesäaikaa ja aikavyöhykettä koskeva huomautus osiossa [Omnipod DASH -järjestelmän tunnetut AAPS-rajoitukset ja -ongelmat](#omnipod-dash-constraints).

(omnipod-dash-where-to-get-help-for-dash)=

## Mistä saat apua

Kaikki DASHin kehitystyö tehdään yhteisössä **vapaaehtoisvoimin**; muista tämä ja noudata seuraavia ohjeita ennen kuin pyydät apua:

-  **Taso 0:** Lue tämän dokumentaation asiaa koskeva osio, jotta ymmärrät, miten ongelmia aiheuttavan toiminnon pitäisi toimia.
-  **Taso 1:** Jos sinulla on edelleen ongelmia, joita et pysty ratkaisemaan tämän dokumentin avulla, siirry **Discordin** kanavalle *#AAPS* [tämän kutsulinkin](https://discord.gg/4fQUWHZ4Mw) kautta. Voit kysyä myös monissa Facebook- ja muissa ryhmissä (katso [**Mistä saan apua AAPS:n kanssa**](../GettingHelp/WhereCanIGetHelp.md))
-  **Taso 2:** Etsi olemassa olevista ilmoituksista, onko ongelmasi jo raportoitu sivulla [Issues](https://github.com/nightscout/AndroidAPS/issues). Jos on, vahvista ongelma, kommentoi sitä tai lisää siihen tietoja. Jos ei, luo [uusi issue](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).
-  **Ole kärsivällinen – useimmat yhteisömme jäsenet ovat hyväntahtoisia vapaaehtoisia, ja ongelmien ratkaiseminen vaatii usein aikaa ja kärsivällisyyttä sekä käyttäjiltä että kehittäjiltä.**

Kun pyydät apua, valmistaudu antamaan seuraavat tiedot, jotta yhteisö voi auttaa juuri sinun kysymyksissäsi ja ongelmissasi:
- Android-puhelimen merkki ja malli
- Android-käyttöjärjestelmän versio (esim. 15 tai 16)
  - Oletko päivittänyt Android-käyttöjärjestelmän version äskettäin?
- **AAPS**:n versio, jota käytät
- Selkeä kuvaus kohtaamastasi ongelmasta, jossa otat huomioon esimerkiksi seuraavat asiat
   - Toimiko se aiemmin?
   - Milloin se toimi ja milloin ei?
   - Teitkö muutoksia kokoonpanoon tai profiilin asetuksiin?
   - Yhdistitkö pariksi uuden Bluetooth-laitteen?
   - Päivititkö tai asensitko uuden sovelluksen?
   - Kuinka kauan se toimi ennen kuin se lakkasi toimimasta?
