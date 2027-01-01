(medtrum-nano-300u)=
# Medtrum Nano 200U / 300U

Nämä ohjeet koskevat Medtrum-insuliinipumpun määrittämistä.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pumpun ominaisuudet AAPS:n kanssa
* Kaikkia loopin toimintoja tuetaan (SMB, TBR jne.)
* Kesäajan ja aikavyöhykkeiden automaattinen käsittely
* AAPS:n ajuri ei tue jatkettua bolusta

## Laitteisto- ja ohjelmistovaatimukset
* **Yhteensopivat Medtrum-pumppuyksiköt ja säiliöpatchit**
    - Tällä hetkellä tuetaan:
        - Medtrum TouchCare Nano 200U, pumppuyksiköt (pump base) ref: **MD0201** ja **MD8201**.
        - Medtrum TouchCare 300U, pumppuyksikkö (pump base) ref: **MD8301**.
        - Jos sinulla on malli, jota ei tueta, ja olet valmis lahjoittamaan laitteiston tai auttamaan testauksessa, ota meihin yhteyttä Discordissa [täällä](https://discordapp.com/channels/629952586895851530/1076120802476441641).
* **AAPS rakennettuna ja asennettuna** ohjeen [AAPS:n rakentaminen](../SettingUpAaps/BuildingAaps.md) mukaisesti.
* **Yhteensopiva Android-puhelin**, jossa on BLE Bluetooth -yhteys
    - Katso [AAPS:n julkaisutiedot](../Maintenance/ReleaseNotes.md)

## Ennen kuin aloitat

**TURVALLISUUS ENSIN** Älä tee tätä tilanteessa, jossa et pysty korjaamaan mahdollista virhettä (varapatchit, insuliini ja pumpun ohjauslaitteet ovat välttämättömiä).

**PDM-laite ja Medtrum-sovellus eivät toimi patchin kanssa, jonka AAPS on aktivoinut.** Olet ehkä aiemmin lähettänyt komentoja pumpullesi PDM-laitteella tai Medtrum-sovelluksella. Turvallisuussyistä voit käyttää aktivoitua patchia vain sillä laitteella tai sovelluksella, jolla se aktivoitiin.

*Tämä EI tarkoita, että sinun pitäisi heittää PDM-laitteesi pois. Sitä kannattaa säilyttää turvallisessa paikassa varalaitteena hätätilanteita varten, esimerkiksi jos puhelimesi katoaa tai AAPS ei toimi oikein.*

**Pumppusi ei lopeta insuliinin annostelua, kun se ei ole yhteydessä AAPS:ään** Pumppuun on ohjelmoitu oletusbasaalitasot nykyisen aktiivisen profiilin mukaisesti. Niin kauan kuin AAPS toimii, se lähettää tilapäisen basaalin komentoja, jotka ovat voimassa enintään 120 minuuttia. Jos pumppu ei jostain syystä saa uusia komentoja (esimerkiksi koska yhteys katkesi pumpun ja puhelimen välisen etäisyyden vuoksi), pumppu palaa siihen ohjelmoituun oletusbasaalitasoon, kun tilapäinen basaali päättyy.

**AAPS-profiili ei tue puolen tunnin välein alkavia basaalitasoja** Jos olet uusi AAPS:n käyttäjä ja määrität basaaliprofiiliasi ensimmäistä kertaa, huomaa, että puolelta tunnilta alkavia basaalitasoja ei tueta. Sinun on muutettava basaaliprofiilisi niin, että jaksot alkavat tasatunnilta. Esimerkiksi jos sinulla on 1,1 yksikön basaalitaso, joka alkaa klo 9.30 ja kestää 2 tuntia päättyen klo 11.30, tämä ei toimi. Sinun on muutettava tämän 1,1 yksikön basaalitason aikaväliksi joko 9.00–11.00 tai 10.00–12.00. Vaikka Medtrum-pumpun laitteisto itse tukee 30 minuutin jaksoja basaaliprofiilissa, AAPS:n algoritmit eivät tällä hetkellä pysty ottamaan niitä huomioon.

**Profiilin 0 U/h basaalitasoja EI tueta AAPS:ssä** Vaikka Medtrum-pumppu tukee nollabasaalia, AAPS käyttää profiilin basaalitason monikertoja automaattisen hoidon määrittämiseen, eikä se siksi voi toimia nollabasaalilla. Profiilin pienin basaalitaso on 0,05 U/h.

Tilapäisen nollabasaalin voi asettaa ”Irrota pumppu” -toiminnolla tai yhdistelmällä ”Poista loop käytöstä” / tilapäinen basaali tai ”Keskeytä loop” / tilapäinen basaali.

## Käyttöönotto

```{caution}
Kun aktivoit patchin **AAPS**:llä, sinun **ON PAKKO** sammuttaa kaikki muut laitteet, jotka voivat viestiä Medtrumin pumppuyksikön kanssa, esimerkiksi aktiivinen PDM-laite tai Medtrum-sovellus.
```

### Vaihe 1: Valitse Medtrum-pumppu

#### Vaihtoehto 1: Uudet asennukset

Jos asennat **AAPS**:n ensimmäistä kertaa, **Ohjattu käyttöönotto** opastaa sinut asetusten läpi. Valitse **Medtrum**, kun pääset **Pumppu**-vaiheeseen.

Jos olet epävarma, voit myös valita **Virtuaalipumppu** -vaihtoehdon ja valita **Medtrum**-pumpun myöhemmin, kun **AAPS** on määritetty (katso vaihtoehto 2).

![Ohjatun käyttöönoton pumppuvaihe](../images/setup-wizard/Wizard-Pump.png)

#### Vaihtoehto 2: Kokoonpano-näkymä

Olemassa olevassa asennuksessa voit valita **Medtrum**-pumpun kohdassa [Kokoonpano > Pumppu](#Config-Builder-pump):

Avaa vasemman yläkulman **valikko** (☰), napauta **Kokoonpano** > **Pumppu** ja valitse **Medtrum**-kortti. Vain yksi pumppu voi olla aktiivisena kerrallaan.

![Kokoonpano > Pumppu ja Medtrum-lisäosa](../images/v4/Configuration/configuration_pump_list_4.png)

Kun se on valittu, **Medtrum**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Medtrum-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/medtrum_enabled.png)

**Avaa lisäosa** (tai **Hallinta → Pumppu**) avaa Medtrumin pumppunäkymän. Sen avulla vaihdat patchit ja näet pumpun tilan. Ennen kuin patch on aktivoitu, näkymä näyttää tältä:

![Medtrumin pumppunäkymä ennen pariksi yhdistämistä](../images/v4/Pumps/medtrum_pump_screen.png)

(medtrum-step-2)=
### Vaihe 2: Muuta Medtrumin asetuksia

Napauta **Asetukset** **Medtrum**-kortissa kohdassa **Kokoonpano** > **Pumppu**. Voit myös napauttaa Medtrumin pumppunäkymän oikean yläkulman rataskuvaketta. Tämä avaa **Medtrum-pumpun asetukset**:

![Medtrum-ajurin asetukset](../images/v4/Pumps/medtrum_settings.png)

```{note}
**Sarjanumero**-asetusta ei enää ole. **AAPS** löytää pumppuyksikkösi Bluetooth-haulla, kun aktivoit patchin ensimmäisen kerran (katso [Vaihe 3](#medtrum-activate-patch)), ja muistaa sen sarjanumeron. Jos haluat käyttää toista pumppuyksikköä, katso [Pura pariliitos](#medtrum-unpair).
```

#### Hälytysasetukset

***Oletus: Äänimerkki.***

Tämä asetus muuttaa tapaa, jolla pumppu ilmoittaa sinulle varoituksesta tai virheestä.

- **Äänimerkki**: patch piippaa hälytyksistä ja varoituksista.
- **Äänetön**: patch ei ilmoita hälytyksistä eikä varoituksista.

Huomaa: äänettömässä tilassa **AAPS** antaa silti hälytysäänen puhelimesi äänenvoimakkuusasetusten mukaan. Jos et reagoi hälytykseen, patch alkaa lopulta piipata.

#### Ilmoitus pumpun varoituksesta

***Oletus: käytössä.***

Tämä asetus muuttaa tapaa, jolla **AAPS** näyttää ilmoitukset pumpun ei-kriittisistä varoituksista. Kun asetus on käytössä, puhelimessa näytetään ilmoitus, kun pumppu antaa varoituksen, esimerkiksi:
- Paristo vähissä
- Säiliö lähes tyhjä (20 yksikköä)
- Patch vanhenee pian

Suosittelemme pitämään tämän käytössä, kun pumpun hälytykset on asetettu tilaan **Äänetön**. Kummassakin tapauksessa nämä varoitukset näkyvät myös Medtrumin pumppunäkymässä kohdassa [Aktiiviset hälytykset](#medtrum-active-alarms).

(medtrum-patch-expiration)=
#### Patchin vanheneminen

***Oletus: käytössä.***

Tämä asetus muuttaa patchin toimintaa. Kun asetus on käytössä, patch vanhenee 3 päivän kuluttua ja antaa äänivaroituksen, jos äänet ovat käytössä. 3 päivän ja 8 tunnin kuluttua patch lakkaa toimimasta.

Jos tämä asetus ei ole käytössä, patch ei varoita sinua ennen kuin se lakkaa toimimasta. Pumppuyksikön uusimmalla laiteohjelmistolla patch toimii enintään 5 päivää.

#### Pumpun vanhenemisvaroitus [tuntia]

***Oletus: 72 tuntia.***

Tämä asetus muuttaa vanhenemisvaroituksen ajankohdan. Kun [Patchin vanheneminen](#medtrum-patch-expiration) on käytössä, **AAPS** näyttää ilmoituksen, kun aktivoinnista on kulunut näin monta tuntia.

#### Tunnin enimmäisinsuliini [yksikköä]

***Oletus: 25 U.***

Tämä asetus muuttaa insuliinin enimmäismäärää, joka voidaan annostella yhden tunnin aikana. Jos tämä raja ylittyy, patch keskeyttää annostelun ja antaa hälytyksen. Voit kuitata hälytyksen pumppunäkymän **Nollaa hälytykset** -painikkeella, katso [Reset alarms](#nano-reset-alarms).

Aseta tähän järkevä arvo insuliinintarpeesi mukaan.

#### Päivän enimmäisinsuliini [yksikköä]

***Oletus: 80 U.***

Tämä asetus muuttaa insuliinin enimmäismäärää, joka voidaan annostella yhden vuorokauden aikana. Jos tämä raja ylittyy, patch keskeyttää annostelun ja antaa hälytyksen. Voit kuitata hälytyksen pumppunäkymän **Nollaa hälytykset** -painikkeella, katso [Reset alarms](#nano-reset-alarms).

Aseta tähän järkevä arvo insuliinintarpeesi mukaan.

Molemmat enimmäisarvot ovat insuliiniyksikköinä (U), myös silloin, kun käytät väkevöityä insuliinia, kuten U200. **AAPS** muuntaa ne patchia varten. Suurin arvo, jonka voit asettaa, riippuu patchista ja pitoisuudesta: U100-insuliinilla Nano 200U -patch hyväksyy enintään 40 U tunnissa ja 180 U päivässä.

Jos käytät U200-insuliinia ja asetit nämä arvot **AAPS**-versiossa 4.0.1 tai vanhemmassa: patch pysähtyi vasta, kun määrä oli kaksinkertainen asettamaasi arvoon verrattuna. Nyt se pysähtyy näkemäsi arvon kohdalla. Tarkista, että molemmat arvot sopivat edelleen tarpeisiisi.

#### Etsi pumppua yhteysvirheen jälkeen

***Oletus: pois päältä.***

Löytyy kohdasta **Lisäasetukset**.

Ota tämä käyttöön vain, jos sinulla on yhteysongelmia. Kun asetus on käytössä, ajuri etsii pumppua uudelleen ennen kuin se yrittää muodostaa yhteyden siihen uudelleen. Varmista, että **AAPS**:n sijaintilupa (Sijainti) on asetettu tilaan ”Salli aina”.

### Vaihe 2b: AAPS:n hälytysasetukset

Nämä asetukset eivät kuulu Medtrum-ajuriin. Avaa ne päänäkymän oikean yläkulman **Asetukset**-kuvakkeesta (ratas). Lisätietoja on sivulla [Asetukset](../SettingUpAaps/Preferences.md).

#### BT Watchdog

Avaa **Asetukset** > **Pumppu**:

![Asetukset > Pumppu](../images/preferences/settings_pump.png)

**BT Watchdog** sammuttaa puhelimen Bluetoothin sekunniksi, jos **AAPS** ei saa yhteyttä pumppuun. Tämä voi auttaa joissakin puhelimissa, joissa Bluetooth jumittuu.

Ota tämä asetus käyttöön, jos sinulla on usein yhteysongelmia pumpun kanssa.

#### Paikalliset hälytykset

Avaa **Asetukset** > **Paikalliset hälytykset**:

![Asetukset > Paikalliset hälytykset](../images/preferences/settings_local_alerts.png)

##### Hälytä, jos pumppuun ei saada yhteyttä

***Oletus: käytössä.***

Tämä asetus on pakotettu käyttöön, kun Medtrum-ajuri on käytössä. Se hälyttää, kun pumppua ei tavoiteta. Näin voi käydä, kun pumppu on kantaman ulkopuolella tai kun se ei vastaa viallisen patchin tai pumppuyksikön vuoksi, esimerkiksi kun pumppuyksikön ja patchin väliin vuotaa vettä.

Turvallisuussyistä tätä asetusta ei voi poistaa käytöstä.

##### Pumpun yhteyskatkon raja

***Oletus: 30 min.***

Tämä asetus muuttaa sitä, kuinka kauan **AAPS** odottaa ennen kuin se hälyttää, ettei pumppua tavoiteta.

Voit muuttaa tätä asetusta Medtrum-pumppua käyttäessäsi, mutta turvallisuussyistä suosittelemme pitämään sen 30 minuutissa.

(medtrum-activate-patch)=
### Vaihe 3: Aktivoi patch

**Ennen kuin jatkat:**
- Pidä Medtrum-pumppuyksikkösi ja uusi säiliöpatch valmiina.
- Sammuta muut laitteet, jotka voivat viestiä Medtrum-pumpun kanssa (PDM-laite ja Medtrum-sovellus).
- Varmista mieluiten, että **AAPS** on määritetty ja [profiili on aktivoitu](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Jos mikään profiili ei ole aktiivinen, aktivointi alkaa vaiheella **Profiili vaaditaan**, jossa valitset aktivoitavan profiilin.

#### Aktivoinnin aloittaminen

Avaa [Medtrumin pumppunäkymä](#nano-overview) (**Hallinta → Pumppu**) ja napauta **Vaihda patch**. Jos olet ottanut käyttöön [asetusten suojauksen](#Preferences-protection), sinun on ensin annettava salasanasi tai PIN-koodisi.

Jos patch on jo aktiivinen, sinua pyydetään ensin poistamaan se käytöstä, katso [Patchin käytöstä poistaminen](#nano-deactivate-patch).

Aktivointi etenee ohjattuna vaihe vaiheelta. Täytä ja aktivoi uusi patch näytön ohjeiden mukaan. Voit keskeyttää missä tahansa vaiheessa napauttamalla **Peruuta**.

```{important}
Kiinnitä patch kehoosi ja aseta kanyyli vasta, kun ohjattu toiminto kehottaa tekemään niin (esitäytön valmistuttua).
```

Ensimmäiset näkyvät vaiheet riippuvat asetuksistasi:

1. **Profiili vaaditaan**: vain jos mikään profiili ei ole aktiivinen. Valitse käytettävä profiili ja jatka.
2. **Etsi pumppu**: vain ensimmäisellä kerralla tai sen jälkeen, kun olet käyttänyt toimintoa [Unpair](#medtrum-unpair). Kytke pumppuyksikkö uuteen patchiin, jotta se käynnistyy. **AAPS** etsii lähellä olevia Medtrum-pumppuyksiköitä (niiden nimet alkavat `MT`). Napauta omaasi luettelossa. **AAPS** tallentaa sen sarjanumeron ja siirtyy suoraan patchin täyttöön.

   ![Etsi pumppu -vaihe etsii Medtrum-pumppuyksikköä](../images/medtrum/activation/FindPump.png)

3. **Aktivoi patch**: vain kun **AAPS** tuntee jo pumppuyksikkösi. Näytössä lukee ”Ei aktiivista patchia. Aloita aktivointi painamalla **Seuraava**.” Varmista, että pumppuyksikköä **ei** ole vielä kytketty patchiin, ja napauta sitten **Seuraava**.

![Aktivoinnin aloitus](../images/medtrum/activation/StartActivation.png)

#### Patchin kytkeminen ja täyttö

![Patchin täyttö](../images/medtrum/activation/FillPatch.png)

Kytke pumppuyksikkö patchiin, poista jäljelle jäänyt ilma ja täytä patch insuliinilla. Aktivointiin tarvitaan vähintään 70 yksikköä. Näytössä näkyy säiliön täyttötaso. Älä kiinnitä patchia vielä kehoosi.

Kun patch on tunnistettu ja täytetty, **Seuraava**-painike tulee näkyviin. Napauta sitä.

#### Insuliinin valinta

Tämä vaihe näkyy vain, jos olet määrittänyt **AAPS**:ään useamman kuin yhden insuliinin. Valitse insuliini, jolla täytät patchin, ja napauta sitten **Seuraava**. Jos valitsit muun kuin käytössä olevan insuliinin, **AAPS** vaihtaa siihen nyt, ennen esitäyttöä. Jos **AAPS** ei voi tehdä vaihtoa, ohjattu toiminto pysyy tässä vaiheessa ja viesti kertoo syyn.

#### Patchin esitäyttö

![Puolivälipainallus](../images/medtrum/activation/HalfPress.png)

**Älä** poista turvalukkoa. Paina patchin neulapainike puoliväliin ja aloita esitäyttö napauttamalla **Seuraava**.

![Esitäytön edistyminen](../images/medtrum/activation/PrimeProgress.png)

Odota, että esitäyttö valmistuu.

![Esitäyttö valmis](../images/medtrum/activation/PrimeComplete.png)

Kun esitäyttö on valmis, jatka napauttamalla **Seuraava**.

#### Pistokohtien kierto

Tämä vaihe näkyy vain, jos hallitset pumpun pistokohtia [Pistokohtien kierto](#Aapsscreens-site-rotation) -toiminnolla (asetus **Hallitse pumpun pistokohtien kiertoa**). Valitse, mihin kohtaan kehoasi kiinnität patchin, tai ohita tämä vaihe.

#### Patchin kiinnitys

![Patchin kiinnitys](../images/medtrum/activation/AttachPatch.png)

Puhdista iho ja poista suojatarrat. Poista turvalukko, kiinnitä patch kehoosi ja paina neulapainiketta kanyylin asettamiseksi.

Aktivoi patch napauttamalla **Seuraava**.

#### Patchin aktivointi

![Patchin aktivointi](../images/medtrum/activation/ActivatePatch.png)

**AAPS** aktivoi pumpun ja asettaa aloitusbasaalitason. Odota hetki. Kun aktivointi on valmis, näkyviin tulee seuraava näyttö:

![Aktivointi valmis](../images/medtrum/activation/ActivationComplete.png)

```{admonition} Older screenshot
:class: note
Lukuun ottamatta **Etsi pumppu** -vaihetta yllä olevat aktivoinnin kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta ja voivat näyttää erilaisilta **AAPS** 4:ssä.
```

Siinä näkyy, montako yksikköä patchissa on jäljellä. Palaa pumppunäkymään napauttamalla **OK**.

Jos patch pysäytti insuliinin annostelun itse aktivoinnin aikana, tämä näyttö kertoo sen punaisella ja näyttää syyn, esimerkiksi *keskeytetty: päivän enimmäismäärä ylittyi*. Patch on aktiivinen. Etsi syy, esimerkiksi liian matala insuliinin enimmäismäärän asetus, ja napauta sitten pumppunäkymässä **Nollaa hälytykset**, katso [Nollaa hälytykset](#nano-reset-alarms).

```{tip}
Uuden aktivoinnin jälkeen [vie asetuksesi](../Maintenance/ExportImportSettings.md). Näin voit palauttaa tämän patchin käyttöjakson myöhemmin, esimerkiksi uudessa puhelimessa.
```

(nano-deactivate-patch)=

### Patchin käytöstä poistaminen

Deaktivoi aktiivinen patch avaamalla [Medtrumin pumppunäkymä](#nano-overview) (**Hallinta → Pumppu**) ja napauttamalla **Vaihda patch**.

![Patchin käytöstä poistaminen](../images/medtrum/activation/DeactivatePatch.png)

Sinua pyydetään vahvistamaan, että haluat poistaa nykyisen patchin käytöstä. **Tätä ei voi perua.** Deaktivoi napauttamalla **Seuraava** tai palaa pumppunäkymään napauttamalla **Peruuta**.

![Käytöstä poistamisen edistyminen](../images/medtrum/activation/DeactivateProgress.png)

Jos **AAPS** ei pysty deaktivoimaan patchia (esimerkiksi koska pumppuyksikkö on jo irrotettu patchista), unohda nykyinen patchin käyttöjakso napauttamalla **Hävitä**. Sen jälkeen voit aktivoida uuden patchin.

![Käytöstä poisto valmis](../images/medtrum/activation/DeactivateComplete.png)

Kun käytöstä poisto on valmis, vedä neula sisään ja irrota patch kehostasi. Irrota pumppuyksikkö ja hävitä käytetty patch. Palaa pumppunäkymään napauttamalla **OK** tai aloita uuden patchin aktivointi napauttamalla **Seuraava**.

(nano-resume-interrupted-activation)=

### Keskeytyneen aktivoinnin jatkaminen

Jos patchin aktivointi keskeytyy, esimerkiksi koska puhelimen akku loppuu, voit jatkaa sitä. Avaa [Medtrumin pumppunäkymä](#nano-overview) (**Hallinta → Pumppu**) ja napauta **Vaihda patch**.

![Keskeytyneen aktivoinnin jatkaminen](../images/medtrum/activation/ActivationInProgress.png)

Jatka aktivointia napauttamalla **Seuraava**. Nollaa aktivoinnin tila napauttamalla **Hävitä**, jotta voit aktivoida uuden patchin.

![Aktivoinnin tilan lukeminen](../images/medtrum/activation/ReadingActivationStatus.png)

```{admonition} Older screenshot
:class: note
Kohtien **Patchin käytöstä poistaminen** ja **Keskeytyneen aktivoinnin jatkaminen** kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta ja voivat näyttää erilaisilta **AAPS** 4:ssä.
```

Ajuri lukee aktivoinnin tilan pumpusta. Jos tämä onnistuu, ohjattu toiminto jatkuu siitä vaiheesta, johon se jäi.

(nano-overview)=

## Pumppunäkymä

Medtrumin pumppunäkymä (**Hallinta → Pumppu**) näyttää Medtrum-patchin nykyisen tilan. Siinä on myös painikkeet patchin vaihtamiseen, hälytysten nollaamiseen ja tilan päivittämiseen. Yläreunan banneri näyttää tärkeät tilat, esimerkiksi **Patchia ei ole aktivoitu** tai **Pumppu on keskeytetty**.

![Medtrumin pumppunäkymä, kun patch on aktiivinen](../images/v4/Pumps/medtrum_pump_screen_active.png)

Näytössä voi näkyä seuraavat rivit. Jotkin rivit näkyvät vain, kun niillä on arvo.

- **Viimeisin yhteys**: kuinka kauan sitten **AAPS** viimeksi muodosti yhteyden pumppuun.
- **Viimeisin bolus**: viimeisin annosteltu bolus.
- **Paristo**: patchin pariston nykyinen jännite.
- **Säiliö**: säiliön nykyinen täyttötaso.
- **Sarjanumero**: pumppuyksikkösi sarjanumero.
- **Pumpun tila**: pumpun nykyinen tila. Esimerkiksi **Aktiivinen** (patch on aktivoitu ja toimii normaalisti) tai **Pysäytetty** (patchia ei ole aktivoitu).
- **Perusbasaalitaso**: profiilisi basaalitaso, joka on nyt käynnissä.
- **Tilapäinen basaali**: tilapäinen basaali, jos sellainen on käynnissä.
- **Aktiivinen bolus**: bolus, jota annostellaan juuri nyt.
- **Aktiiviset hälytykset**: katso [alempaa](#medtrum-active-alarms).
- **Pumpun tyyppi**: pumppuyksikkösi malli.
- **Laiteohjelmistoversio**: pumppuyksikön laiteohjelmistoversio.
- **Patchin nro**: aktivoidun patchin järjestysnumero. Se kasvaa yhdellä aina, kun aktivoit uuden patchin.
- **Aktivointi**: patchin aktivoinnin päivämäärä ja kellonaika sekä kuinka kauan siitä on.
- **Patch vanhenee**: päivämäärä ja kellonaika, jolloin patch vanhenee. Näyttää **Ei käytössä**, jos [Patch Expiration](#medtrum-patch-expiration) ei ole käytössä.

(medtrum-active-alarms)=
### Aktiiviset hälytykset

Tällä rivillä näkyvät juuri nyt aktiiviset hälytykset, esimerkiksi lähes tyhjä säiliö tai vanhenemassa oleva patch.

### Päivitä

Tämä painike päivittää patchin tilan. Se on käytettävissä vain, kun patch on aktiivinen eikä **AAPS** ole sillä hetkellä yhteydessä pumppuun.

### Vaihda patch

Tämä painike käynnistää ohjatun patchin vaihdon. Lisätietoja on kohdassa [Patchin aktivointi](#medtrum-activate-patch).

(medtrum-unpair)=
### Pura pariliitos

Tämä painike näkyy vain, kun **AAPS** tuntee pumppuyksikön. Se poistaa tallennetun pumppuyksikön sarjanumeron ja katkaisee yhteyden. Kun seuraavan kerran aktivoit patchin, **AAPS** etsii pumppuyksikköä uudelleen (vaihe **Etsi pumppu**). Käytä tätä, jos vaihdat toiseen pumppuyksikköön. Tee tämä vain, kun mikään patch ei ole aktiivinen.

(nano-reset-alarms)=

### Nollaa hälytykset

**Nollaa hälytykset** -painike näkyy pumppunäkymässä vain, kun patch on itse keskeyttänyt annostelun, esimerkiksi päivittäisen enimmäisinsuliinimäärän hälytyksen jälkeen. Napauta sitä nollataksesi hälytykset ja jatkaaksesi insuliinin annostelua.

![Nollaa hälytykset](../images/medtrum/ResetAlarms.png)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä pumppunäkymä näyttää erilaiselta, mutta **Nollaa hälytykset** -painike toimii samalla tavalla.
```

## Puhelimen vaihtaminen, asetusten vienti ja tuonti

Kun vaihdat uuteen puhelimeen, toimi näin:
* [Vie asetukset](../Maintenance/ExportImportSettings.md) vanhassa puhelimessasi.
* Siirrä asetustiedosto vanhasta puhelimesta uuteen ja tuo se **AAPS**:ään. Valitse tuontinäytössä **Korvaa myös pumpun asetukset**, muuten patchin käyttöjakso ei siirry uuteen puhelimeen.

Tuotavan asetustiedoston on oltava nyt käytössä olevan patchin käyttöjaksolta, muuten patch ei muodosta yhteyttä (katso [Letkuttomat pumput](#ExportImportSettings-tubeless-pumps)).

Asetusten tuonnin jälkeen ajuri synkronoi historiatiedot pumpun kanssa. Tämä voi kestää jonkin aikaa asetustiedoston iän mukaan. Edistyminen (”Synkronoidaan tietueita, ... jäljellä”) näkyy päänäkymässä:

![Synkronoinnin edistyminen](../images/medtrum/SyncProgress.png)

(medtrum-nano-troubleshooting)=

## Vianmääritys

### Yhteysongelmat

Jos sinulla on yhteyden aikakatkaisuja tai muita yhteysongelmia:
- Aseta **AAPS**:n Android-sovellusasetuksissa sijaintilupa (Sijainti) tilaan ”Salli aina”.
- Kokeile ottaa käyttöön **Etsi pumppua yhteysvirheen jälkeen** (Medtrum-asetukset > **Lisäasetukset**) ja **BT Watchdog** (**Asetukset** > **Pumppu**), katso [Vaihe 2](#medtrum-step-2).

### Bluetooth-ongelmat
Bluetooth-yhteyksien tunnetut ongelmat, pumppujen tai podien yhteyskatkokset sekä aktivointi- ja yhteysongelmat: katso [Bluetooth-vianmääritys](../GettingHelp/BluetoothTroubleshooting.md)

### Aktivointi keskeytyi

Jos aktivointi keskeytyy, esimerkiksi puhelimen akun loppumisen tai puhelimen kaatumisen vuoksi, voit jatkaa sitä. Napauta pumppunäkymässä **Vaihda patch** ja noudata kohdan [Keskeytyneen aktivoinnin jatkaminen](#nano-resume-interrupted-activation) ohjeita.

### Patchin vikojen ehkäiseminen

Patch voi antaa monenlaisia virheitä. Näin ehkäiset toistuvia virheitä:
- Varmista, että pumppuyksikkö on kunnolla paikallaan patchissa eikä rakoja näy.
- Älä paina mäntää liian voimakkaasti, kun täytät patchia. Älä yritä täyttää patchia yli mallillesi määritetyn enimmäismäärän.

## Mistä saat apua

Medtrum-ajurin koko kehitystyön tekee yhteisö **vapaaehtoisesti**. Pyydämme, että muistat tämän ja noudatat seuraavia ohjeita ennen kuin pyydät apua:

-  **Taso 0:** Lue tämän dokumentaation asiaa koskeva osio, jotta ymmärrät, miten ongelmia aiheuttavan toiminnon pitäisi toimia.
-  **Taso 1:** Jos kohtaat edelleen ongelmia, joita et pysty ratkaisemaan tämän dokumentin avulla, mene **Discordin** *#Medtrum*-kanavalle [tällä kutsulinkillä](https://discord.gg/4fQUWHZ4Mw).
-  **Taso 2:** Tarkista olemassa olevista issueista, onko ongelmastasi jo ilmoitettu: [Issues](https://github.com/nightscout/AAPS/issues). Jos on, vahvista ongelma, kommentoi sitä tai lisää siihen tietoja. Jos ei, luo [uusi issue](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).
-  **Ole kärsivällinen – useimmat yhteisömme jäsenet ovat hyväntahtoisia vapaaehtoisia, ja ongelmien ratkaiseminen vaatii usein aikaa ja kärsivällisyyttä sekä käyttäjiltä että kehittäjiltä.**