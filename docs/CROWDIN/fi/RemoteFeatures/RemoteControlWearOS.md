(operation-of-aaps-via-your-wear-os-smartwatch)=

# Etäohjaus Wear OS -kellosta

(Watchfaces-aaps-watchfaces)=

## AAPS-kellotaulut

```{warning}
Perinteiset **AAPS**-kellotaulut toimivat vain Wear OS 5:ssä ja sitä vanhemmissa, ja Wear OS 5 rajoittaa niitä jo. **Wear OS 6:ssa ja uudemmissa** kellosovellus asentaa niiden sijaan yhden kellotaulun Googlen Watch Face Format -muodossa: mukautetun kellotaulusi kuvana tai **Komplikaatiokellotaulu** -kellotaulun. Katso kohdasta [Wear OS -kellotaulujen muutokset](#wearos-watchface-changes), mikä lakkaa toimimasta missäkin Wear OS -versiossa, ja Wear OS 6:n osalta kohta [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface).
```

Wear OS 5:ssä ja sitä vanhemmissa **AAPS**-kellosovellukseen on sisäänrakennettu useita perinteisiä kellotauluja. Niissä näkyvät glukoosiarvo ja muutos (delta), IOB, voimassa oleva basaalitaso ja lukemien kuvaaja. Niissä toimii kaksi napautusta:

* Kaksoisnapauta glukoosiarvoa avataksesi **AAPS**-päävalikon
* Kaksoisnapauta kuvaajaa vaihtaaksesi sen aikavälin

Kaikissa Wear OS -versioissa tällä sivulla kuvatut [komplikaatiot](#Watchfaces-complications) ja [ruudut](#WearOsSmartwatch-wear-os-tiles) toimivat minkä tahansa kellotaulun kanssa, jossa niille on tilaa.

## Määritykset

Ota **Wear** käyttöön kohdassa [**Kokoonpano** > **Viestintä**](#Config-Builder-wear).

Jos haluat antaa boluksen tai tehdä muita toimintoja kellosta, ota käyttöön **Wear-ohjaus**. Kellon boluslaskurin asetukset määritetään samassa paikassa: katso [Asetukset > Wear](#preferences-wear). Kun **Wear-ohjaus** on pois päältä, puhelin hylkää kaikki kellosta lähetetyt hoidot ja tilan muutokset, ja kellossa näkyy *"Wear-ohjaus on poistettu käytöstä puhelimen Wear-asetuksissa."*

Kun valitset **Wear**-kortilta **Avaa lisäosa**, avautuu Wear-näkymä:

![Wear-lisäosan näkymä](../images/screens/wear_plugin.png)

Ylimmällä rivillä näkyy yhdistetyn kellon nimi tai **(Kelloa ei ole yhdistetty)**. Tässä näkymässä voit

* Lähetä kaikki tiedot uudelleen. Voi olla hyödyllinen, jos kello ei ole ollut yhteydessä vähään aikaan ja haluat lähettää tiedot kelloon.
* Avaa kellon asetukset suoraan puhelimesta.
* valita, minkä kellotaulun **AAPS** asentaa kelloon (**Kelloon asennettu kellotaulu**: mukautettu kellotaulusi tai komplikaatiokellotaulu). Tämä kortti näkyy vain, kun yhdistettynä on **Wear OS 6** -kello tai uudempi. Katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface).
* hallita kohtaa **Mukautettu kellotaulu** (kortti näkyy, kun kello on yhdistetty): **Lataa kellotaulu** lähettää mukautetun kellotaulun kelloon, **Kellotaulun tiedot** näyttää ladatun kellotaulun tiedot ja sen sisältämät kentät, **Lisää kellotauluja** avaa selaimessa [vaihtosivuston](../ExchangeSiteCustomWatchfaces/index.md), ja **Vie pohja** tallentaa mallin, jota voit muokata. Ladatun kellotaulun esikatselu näkyy painikkeiden alla. Katso [AAPS-kellotauluun vaihtaminen](#WearOS_changing-to-AAPS-watchface).

Varmista, että AAPS:n ilmoituksia ei ole estetty kellossa. Toiminnon (esim. bolus, tilapäinen tavoite) vahvistus tulee ilmoituksena, jota sinun on pyyhkäistävä ja jonka valintamerkkiä sinun on napautettava.

## AAPS:n päävalikon avaaminen

![AAPS-päävalikko kellossa](../images/wearos/main_menu.png)

Avaa **AAPS**:n päävalikko jollakin näistä tavoista:

* avaa **AAPS** kellon sovellusluettelosta
* napauta **AAPS**-komplikaatiota, joka avaa valikon, katso [Komplikaatioihin liittyvät asetukset](#WearOsSmartwatch-complication-settings)
* napauta **VS-kuvaaja** -ruutua, jonka **Napautustoiminto** -asetuksena on **Päävalikko**, katso [Ruutujen asetukset](#WearOsSmartwatch-wear-os-tiles)
* kaksoisnapauta glukoosiarvoa perinteisessä **AAPS**-kellotaulussa

(WearOsSmartwatch-loop-status)=

## Loopin tila -näkymä

**Loopin tila** -näkymä antaa yhteenvedon siitä, mitä loop tekee, ilman että puhelinta tarvitsee ottaa esiin. Avaa se AAPS:n päävalikosta (**Loopin tila** tai **Tila → Loop**) tai napauttamalla **Verensokeri**-komplikaatiota. **Tila**-valikossa on myös **Pumppu**-sivu ja **TDD**-sivu, jossa näkyvät päivän kokonaisinsuliiniannokset.

![Tila-valikko: Pumppu, Loop ja TDD](../images/wearos/status_menu.png)

![Loopin tila -näkymä](../images/wearos/loop_status.png)

Näkymä on luettelo kortteja. Vieritä alas nähdäksesi ne kaikki:

* **Käyttötila** – nykyinen tila (closed loop, open loop, LGS, keskeytetty, irrotettu…) ja tilapäisen tilan osalta, kuinka kauan se on vielä voimassa.
* **Loopin tulos** – milloin loop viimeksi ajettiin ja sen pyytämä tilapäinen basaali tai SMB.
* **Tilanne** – vain kun [tilanne](#scenes-from-watch) on aktiivinen: sen nimi, jäljellä oleva aika (tai **Kunnes lopetetaan**, jos tilanteella ei ole päättymisaikaa) ja **Jatkotilanne**, joka alkaa sen päättyessä.
* **Tavoitteet** – tavoitteesi ja tilapäinen tavoite, jos sellainen on käynnissä.
* **Profiili** – aktiivisen profiilin nimi sekä sen **Prosenttiosuus** ja **Ajansiirto**, jos ne poikkeavat oletusarvoista. Tilapäinen profiilin vaihto on korostettu, ja siinä näkyy, kuinka kauan se on vielä voimassa ja mihin profiiliin se palaa (**Palaa profiiliin**) päättyessään.
* **Herkkyys** – samat rivit kuin puhelimen päänäkymän herkkyyskentässä: autosens-arvo sekä profiilin, muuttuva ja efektiivinen ISF.

Pieni tilanne-kuvake käynnissä olevan tilan, tilapäisen tavoitteen tai profiilin vaihdon vieressä tarkoittaa, että sen on **asettanut aktiivinen tilanne**. Sama kuvake näkyy **Käyttötila** -valitsimessa.

![Profiili-kortti, jossa on tilanteen asettama tilapäinen profiilin vaihto](../images/wearos/loop_status_profile_scene.png)

(WearOsSmartwatch-bolus-calculator)=

## Kellon boluslaskuri

Avaa **Laskuri** **AAPS**:n päävalikosta, [Toiminnot-ruudusta](#WearOsSmartwatch-wear-os-tiles) tai komplikaatiosta, joka on asetettu avaamaan laskuri. Se etenee muutaman sivun läpi; pyyhkäise oikealta vasemmalle jatkaaksesi:

| Hiilihydraatit                                                          | Pyyntö                                                            | Tulos                                                           | Laskelma                                                                       | Vahvistus                                                            |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| ![Hiilihydraattisivu](../images/wearos/calculator/calculator_carbs.png) | ![Pyyntösivu](../images/wearos/calculator/calculator_request.png) | ![Tulossivu](../images/wearos/calculator/calculator_result.png) | ![Laskelman tiedot](../images/wearos/calculator/calculator_result_details.png) | ![Vahvistussivu](../images/wearos/calculator/calculator_confirm.png) |

1. **Hiilihydraatit**: syötä hiilihydraatit painikkeilla **+10**, **+5**, **−** ja **+**.
2. **Pyyntö**: viimeinen sivu ennen kuin puhelin ottaa ohjat. Siinä näkyy, mitä syötit: hiilihydraatit sekä ateriatyyppi, syöntiaika ja prosenttiosuus, jos käytät niitä, katso [Valinnaiset sivut](#WearOsSmartwatch-calculator-optional-pages). Napauta valintamerkkiä lähettääksesi sen puhelimeen, joka tekee laskennan.
3. **Tulos**: **AAPS**:n ehdottama bolus ja sen alla hiilihydraatit: hiilihydraatit nyt ja eCarbs myöhemmin, syöntiaika ja syömismuistutuksen kellosymboli. Säädä annosta painikkeilla **−** ja **+**, katso alla. Vieritä alas **Laskelma**-korttiin: napauta sitä nähdäksesi laskelman jokaisen rivin, samoin kuin puhelimessa.
4. **Vahvista**: pyyhkäise toiselle sivulle ja napauta valintamerkkiä. Puhelin annostelee boluksen ja tallentaa hiilihydraatit.

(WearOsSmartwatch-calculator-optional-pages)=

### Valinnaiset sivut

Kolme kellon asetusta lisäävät kukin yhden sivun **Hiilihydraatit**-sivun jälkeen. Ne ovat oletuksena pois päältä. Avaa **AAPS**:n päävalikko, sitten **Asetukset** > **Käyttöliittymä**, ja ota käyttöön haluamasi; jos useampi on päällä, sivut tulevat järjestyksessä **Ateriatyyppi**, **Hiilihydraattien aika**, **Prosenttiosuus**. Laskurin alareunan pisteet näyttävät, montako sivua siinä on.

| Asetukset                                                                           | Ateriatyyppi                                                              | Hiilihydraattien aika                                                                | Prosenttiosuus                                                          |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| ![Laskurin asetukset kellossa](../images/wearos/calculator/calculator_settings.png) | ![Ateriatyyppisivu](../images/wearos/calculator/calculator_meal_type.png) | ![Hiilihydraattien aika -sivu](../images/wearos/calculator/calculator_carb_time.png) | ![Prosenttisivu](../images/wearos/calculator/calculator_percentage.png) |

* **Laskurin ateriatyyppi**: **Leipä**, **Kakku** tai **Pizza**, joka jakaa hitaan aterian hiilihydraatit nyt syötäviin hiilihydraatteihin ja myöhempiin eCarbs-hiilihydraatteihin, katso [Ateriatyypin valinta](#WearOsSmartwatch-wizard-meal-type).
* **Laskurin hiilihydraattien aika**: minuutit syömiseen, ja syömismuistutusta varten **Aseta hälytys** -kellosymboli, katso [Syöntiaika ja syömismuistutus](#WearOsSmartwatch-wizard-carb-time).
* **Laskurin prosenttiosuus**: prosenttiosuus lasketusta boluksesta, esimerkiksi 70 %, kun haluat pienemmän annoksen. Se alkaa puhelimen [Bolus wizard settings](#Preferences-deliver-this-part-of-bolus-wizard-result) -asetusten **Boluksen prosenttiosuus** -arvosta, joka on 100 %, ellet ole muuttanut sitä. Katso myös huomautus kohdassa [Boluksen säätäminen tulossivulla](#WearOsSmartwatch-wizard-result).

(WearOsSmartwatch-wizard-result)=

### Boluksen säätäminen tulossivulla

Tulossivulla näkyy **AAPS**:n ehdottama bolus sekä painikkeet **−** ja **+**. Niillä voit säätää annosta ennen vahvistamista palaamatta puhelimeen.

| Ehdotettu                                                                      | Enemmän                                                                             | Vähemmän                                                                              |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| ![Ehdotettu bolus](../images/wearos/calculator/calculator_result_proposed.png) | ![Bolusta suurennettu 0,20 U](../images/wearos/calculator/calculator_result_up.png) | ![Bolusta pienennetty 0,10 U](../images/wearos/calculator/calculator_result_down.png) |

* Jokainen painallus muuttaa bolusta **pumppusi yhden askeleen** verran, joten tarjotut määrät vastaavat aina sitä, mitä pumppusi pystyy todella annostelemaan.
* **Paina pitkään** painiketta, niin arvo muuttuu jatkuvasti. Mitä pidempään pidät painettuna, sitä nopeammin arvo muuttuu.
* Et voi mennä alle **0 U**:n etkä yli **Suurin sallittu bolus** -asetuksesi.

Kokonaismäärä näkyy tulossivulla, joten näet aina määrän, jonka olet vahvistamassa. Muutos näkyy hiilihydraattien jälkeen, esimerkiksi *(+0.20 U)*, ja käyttämäsi painike muuttuu vihreäksi, kun lisäät, tai punaiseksi, kun vähennät.

Jos **AAPS**:n piti rajoittaa annosta esimerkiksi siksi, että laskettu bolus ylittää **Suurin sallittu bolus** -asetuksesi, kokonaismäärän alla oleva meripihkanvärinen varoitusrivi kertoo siitä (esimerkiksi *"Boluksen rajoitusta sovellettu"*). Sama koskee rajoitettua hiilihydraattimäärää.

```{note}
**Tämä ei ole sama kuin Laskurin prosenttiosuus**

**Laskurin prosenttiosuus** -asetuksella syötät lasketusta boluksesta *prosenttiosuuden* **ennen** kuin tulossivu tulee näkyviin. Painikkeet **−** ja **+** säätävät *lopullista määrää* **itse** tulossivulla. Voit käyttää molempia.
```

(WearOsSmartwatch-wizard-meal-type)=

### Ateriatyypin valinta

Kellon laskuri voi jakaa hitaan aterian hiilihydraatit nyt syötäviin hiilihydraatteihin ja myöhempiin eCarbs-hiilihydraatteihin, samoin kuin puhelimen boluslaskurin [hiilihydraattityyppi](#AapsScreens-carbs-type). Ota **Laskurin ateriatyyppi** käyttöön kellon kohdassa **Asetukset** > **Käyttöliittymä**. Asetus on oletuksena pois päältä, ja silloin **Ateriatyyppi** -sivu ohitetaan.

* Kun olet syöttänyt hiilihydraatit, **Ateriatyyppi** -sivulla näkyy kolme kuvaketta: **Leipä**, **Kakku** ja **Pizza**. Napauta kuvaketta: sen nimi ja sen antamat hiilihydraatit näkyvät kuvakkeiden alla, esimerkiksi *65 g* (Leipä) tai *52+22 g* (Pizza: 52 g nyt ja 22 g eCarbs-hiilihydraatteja myöhemmin). **Leipä** on oletus, ja silloin kaikki hiilihydraatit lasketaan syödyiksi nyt.
* Pyyntö- ja vahvistussivuilla hiilihydraatit näkyvät samalla tavalla (*52+22 g*). Tulossivulla näkyy myös, milloin eCarbs alkavat ja kuinka kauan ne kestävät.
* Bolus lasketaan vain nyt syötäville hiilihydraateille. Jako käyttää samoja lukuja kuin puhelimen boluslaskuri.

(WearOsSmartwatch-wizard-carb-time)=

### Syöntiaika ja syömismuistutus

Kun **Laskurin hiilihydraattien aika** on otettu käyttöön kellon kohdassa **Asetukset** > **Käyttöliittymä**, hiilihydraattien jälkeen tulee **Hiilihydraattien aika** -sivu: minuutit syömiseen, samoin kuin puhelimen boluslaskurin [syöntiaika](#aaps-screens-bolus-wizard). **Nyt** on oletus. **−** ja **+** siirtävät sitä 5 minuutin askelin, enintään tunnin verran nykyhetkeä aiemmaksi tai myöhemmäksi. Mennyt aika on hiilihydraateille, jotka olet jo syönyt.

Kun aika on tulevaisuudessa, arvon alle ilmestyy **Aseta hälytys** -kellosymboli. Se on oletuksena päällä; napauta sitä kytkeäksesi sen pois. Pyyntö- ja tulossivuilla näkyvät syöntiaika, esimerkiksi *+30 min*, ja kellosymboli. Puhelin tallentaa hiilihydraatit kyseiseen aikaan, siirtää ateriatyypin eCarbs-hiilihydraatit sen mukana ja käynnistää **Aika syödä** -muistutuksensa.

| Tulos                                                                                          | VS-kuvaaja                                                                       | Käynnissä                                                                            | Aika syödä                                                               |
| ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| ![Tulossivu, jossa on syöntiaika](../images/wearos/calculator/calculator_result_carb_time.png) | ![Muistutus VS-kuvaajassa](../images/wearos/eat_reminder/eat_reminder_graph.png) | ![Käynnissä oleva muistutus](../images/wearos/eat_reminder/eat_reminder_running.png) | ![Muistutus soi](../images/wearos/eat_reminder/eat_reminder_ringing.png) |

Muistutus on myös kellossa, joten se soi silloinkin, kun puhelin ei ole lähettyvillä:

* **VS-kuvaaja** -näkymä, **VS-kuvaaja** -ruutu ja **Komplikaatiokellotaulu** -kellotaulun kuvaaja piirtävät oranssin katkoviivan kohtaan, jossa muistutus soi, ja sen viereen jäljellä olevat minuutit.
* Kun muistutus on käynnissä, ilmoitusvirrassa on äänetön **Aika syödä** -ilmoitus, jossa on painikkeet **Lopeta** ja **+5 min**. Jos pyyhkäiset sen pois, se palaa, kunnes muistutus on ohi.
* Kun aika koittaa, kello värisee, ja uudelleen puolen minuutin välein viiden minuutin ajan, kunnes vastaat. Ilmoituksessa on vaihtoehdot **Hiljennä** ja **+5 min**, ja myös sen pois pyyhkäiseminen hiljentää sen.

**Lopeta**, **Hiljennä** ja **+5 min** toimivat samoin kellossa, puhelimessa ja **AAPSClient**-sovelluksessa, ja kaikissa näkyy sama muistutus.

(Watchfaces-complications)=

## Komplikaatiot

*Komplikaatio* on perinteisen kelloseppätaidon termi. Se tarkoittaa lisäystä pääkellotauluun, kuten toista pientä ikkunaa tai pikkukellotaulua (päivämäärä, viikonpäivä, kuun vaihe jne.). Wear OS 2.0 tuo tämän ajatuksen kelloihin: mukautetut tietolähteet, kuten sää, ilmoitukset, kuntoilulaskurit ja muut, voidaan lisätä mihin tahansa kellotauluun, joka tukee komplikaatioita.

AAPS:n Wear OS -sovellus tukee komplikaatioita versiosta `2.6` alkaen, ja minkä tahansa kolmannen osapuolen kellotaulun, joka tukee komplikaatioita, voi määrittää näyttämään AAPS:n tietoja (verensokeri ja trendi, IOB, COB jne.).

Komplikaatiot toimivat myös AAPS:n toimintojen **pikakuvakkeina**. Niitä napauttamalla voit avata AAPS:n valikoita ja valintaikkunoita (komplikaation tyypistä ja asetuksista riippuen).

![Komplikaatiokellotaulu, jonka jokaisessa paikassa on AAPS-komplikaatio](../images/wearos/complications_on_watchface.png)

### Komplikaatioiden tyypit

AAPS:n Wear OS -sovellus antaa vain raakatietoja ennalta määritetyissä muodoissa. Kolmannen osapuolen kellotaulu päättää, missä ja miten komplikaatiot näytetään, myös niiden asettelun, reunuksen, värin ja fontin. Wear OS:n monista komplikaatiotyypeistä AAPS käyttää näitä:

* `SHORT TEXT` - Sisältää kaksi tekstiriviä, kummassakin 7 merkkiä; niitä kutsutaan joskus arvoksi ja nimikkeeksi. Näytetään yleensä ympyrän tai pienen kapselin sisällä – allekkain tai vierekkäin. Tämä komplikaatio on hyvin pieni. AAPS yrittää poistaa tarpeettomat merkit, jotta tiedot mahtuvat: se pyöristää arvoja, poistaa arvojen alku- ja loppunollat jne.
* `LONG TEXT` - Sisältää kaksi tekstiriviä, kummassakin noin 20 merkkiä. Näytetään yleensä suorakulmion tai pitkän kapselin sisällä – allekkain. Sitä käytetään tarkempiin tietoihin ja tekstimuotoiseen tilaan.
* `RANGED VALUE` - Käytetään ennalta määritetyn alueen arvoille, kuten prosenttiosuudelle. Siinä on kuvake ja nimike, ja se näytetään yleensä pyöreänä edistymismittarina.
* `LARGE IMAGE` - Mukautettu taustakuva, jota voidaan käyttää taustana (jos kellotaulu tukee sitä).
* `SMALL IMAGE` / `MONOCHROMATIC IMAGE` - Pieni kuvake. `SMALL IMAGE` -paikassa AAPS piirtää sen omalla värillään; `MONOCHROMATIC IMAGE` -paikassa kellotaulu sävyttää sen.

### Komplikaation määrittäminen

Kun haluat lisätä komplikaation kellotauluun, paina kellotaulua pitkään ja napauta alla olevaa rataskuvaketta. Kellotaulun asetuksista riippuen joko napauta paikkamerkkejä tai avaa kellotaulun komplikaatioiden asetusvalikko. AAPS:n komplikaatiot on ryhmitelty AAPS-valikkokohdan alle.

Kun määrität komplikaatioita kellotauluun, Wear OS näyttää ja suodattaa luettelon komplikaatioista, jotka sopivat kellotaulun valittuun komplikaatiopaikkaan. Jos jotain komplikaatiota ei löydy luettelosta, syy on luultavasti sen tyyppi, jota ei voi käyttää kyseisessä paikassa.

### AAPS:n komplikaatiot

AAPS tarjoaa alla luetellut komplikaatiot. ”Avaa” kertoo, mitä napautus tekee, kun **Komplikaation napautustoiminto** on jätetty arvoon **Oletus**, katso [Komplikaatioihin liittyvät asetukset](#WearOsSmartwatch-complication-settings).

**Glukoosi**

* **Verensokeri** (`SHORT TEXT`, avaa *Loopin tila*): glukoosiarvo ja trendinuoli ensimmäisellä rivillä, lukeman ikä ja muutos (delta) toisella.
* **Verensokeri (suuri)** (`SHORT TEXT`, avaa *VS-kuvaaja*): pelkkä glukoosiarvo ensimmäisellä rivillä, jotta kellotaulu voi piirtää sen suurena. Ikä ja trendinuoli ovat toisella rivillä.
* **VS-kuvaaja** (`SMALL IMAGE` / `LARGE IMAGE`, avaa *VS-kuvaaja*): VS-kuvaaja kuvana kellotauluille, joissa on kuvapaikka. Tämä on **Komplikaatiokellotaulu** -kellotaulun kuvaaja.
* **Täysi tila** (`LONG TEXT`, avaa *Valikko*): suurin osa tiedoista yhdellä rivillä: glukoosiarvo ja trendinuoli, muutos ja lukeman ikä, sitten aktiiviset hiilihydraatit, aktiivinen insuliini ja basaalitaso.
* **Täysi tila (käännetty)** (`LONG TEXT`, avaa *Valikko*): sama, mutta rivit vaihdettu keskenään, kellotauluille, jotka näyttävät `LONG TEXT` -paikan kahdesta rivistä vain toisen.

**Insuliini ja hiilihydraatit**

* **IOB-kuvake** (`SHORT TEXT`, avaa *Bolus*): aktiivinen insuliini ruiskukuvakkeen kanssa.
* **IOB (yksityiskohtainen)** (`SHORT TEXT`, avaa *Bolus*): aktiivinen insuliini yhteensä ensimmäisellä rivillä, bolus- ja basaaliosuudet toisella.
* **COB-kuvake** (`SHORT TEXT`, avaa *Laskuri*): aktiiviset hiilihydraatit hiilihydraattikuvakkeen kanssa.
* **COB (yksityiskohtainen)** (`SHORT TEXT`, avaa *Laskuri*): nyt aktiiviset hiilihydraatit ensimmäisellä rivillä, vielä tulevat hiilihydraatit (eCarbs) toisella.
* **CoB & IoB** (`SHORT TEXT`, avaa *Laskuri*): aktiivinen insuliini ensimmäisellä rivillä, aktiiviset hiilihydraatit toisella.

**Basaali ja tavoite**

* **Basaalitaso** (`SHORT TEXT`, avaa *Valikko*): nykyinen basaalitaso.
* **BR & IoB** (`SHORT TEXT`, avaa *Valikko*): aktiivinen insuliini ensimmäisellä rivillä, basaalitaso toisella.
* **Basaalitaso & tavoite** (`SHORT TEXT`, avaa *Tilapäinen tavoite -valitsin*): tavoite ensimmäisellä rivillä ja sen kanssa jäljellä oleva aika, kun tilapäinen tavoite on käynnissä, sekä basaalitaso toisella rivillä.
* **Tavoite** (`RANGED VALUE` / `SHORT TEXT`, avaa *Tilapäinen tavoite -valitsin*): tavoite ensimmäisellä rivillä ja, kun tilapäinen tavoite on käynnissä, sen jäljellä oleva aika toisella. {bdg-info}`AAPS 4.0.2+` Mittarina se näyttää myös, kuinka paljon tilapäisen tavoitteen aikaa on jäljellä. Mittari on alussa täynnä ja lopussa tyhjä. Ilman tilapäistä tavoitetta se on tyhjä. Katso Yleisnäkymäkellotaulun kohta [Sivupalkit](#wearos-overview-watchface-side-bars).
* **BR, CoB & IoB** (`SHORT TEXT`, avaa *Valikko*): basaalitaso ensimmäisellä rivillä, aktiiviset hiilihydraatit ja aktiivinen insuliini toisella.

**Loop ja puhelin**

* **Käyttötila** (`SMALL IMAGE` / `ICON`, avaa *käyttötilan valitsin*): nykyinen loop-tila kuvakkeena: closed loop, open loop, low glucose suspend, keskeytetty, irrotettu tai poistettu käytöstä. Napautus avaa valitsimen, jossa ovat juuri nyt sallitut tilan muutokset, esimerkiksi **Keskeytä loop**, **Irrota pumppu**, **Jatka loopia** tai **Yhdistä pumppu uudelleen**. Sama valitsin on **AAPS**-päävalikossa kohdassa **Käyttötila**.
* **Lähettävän laitteen/puhelimen akku** (`RANGED VALUE` / `SHORT TEXT` / `ICON`, avaa *Valikko*): **AAPS**-puhelimen akku mittarina akkukuvakkeen kanssa, lukuna tai pelkkänä kuvakkeena. Se päivittyy yhdessä muiden **AAPS**-tietojen kanssa, yleensä 5 minuutin välein uuden lukeman myötä.
* **Säiliö** {bdg-info}`AAPS 4.0.2+` (`RANGED VALUE` / `SHORT TEXT`, avaa *Valikko*): pumpussa jäljellä oleva insuliini mittarina säiliökuvakkeen kanssa tai lukuna. Patch-pumppu mittaa säiliönsä vain tiettyyn rajaan asti. Podi näyttää ”50+ U” ja täyden mittarin, kunnes siinä on alle 50 U. Muilla pumpuilla mittari on täynnä, kun säiliössä on 200 U tai enemmän.

**Käyttötila**-valitsin, kun se avataan komplikaatiosta, päävalikosta tai Käyttötila-ruudusta:

![Käyttötilan valitsin ja tilat, joihin voit vaihtaa](../images/wearos/running_mode_picker.png)

(WearOsSmartwatch-temp-target-picker)=

### Tilapäinen tavoite -valitsin

{bdg-info}`AAPS 4.0.2+` **Tilapäinen tavoite** -valitsin on luettelo tilapäisistä tavoitteista, jotka voit käynnistää. Se avautuu, kun napautat komplikaatiota **Basaalitaso & tavoite** tai **Tavoite**. Sen avaavat myös päävalikon **Tilapäinen tavoite**, Toiminnot-ruudun **TT** ja Tilapäinen tavoite -ruudun **Esiasetukset**. Ennen versiota 4.0.2 nämä avasivat mukautetun tilapäisen tavoitteen ikkunan.

| Tilapäinen tavoite on käynnissä                                                                                                                              | Puhelimessa luomasi esiasetukset                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Tilapäinen tavoite -valitsin, jossa näkyvät käynnissä oleva tilapäinen tavoite, Peruuta ja ensimmäinen esiasetus](../images/wearos/temp_target_picker.png) | ![Tilapäinen tavoite -valitsin, jossa näkyvät kaksi käyttäjän esiasetusta ja Mukautettu tilapäinen tavoite](../images/wearos/temp_target_picker_own_presets.png) |

* **Ylimpänä** näkyy nyt käytössä oleva tavoite yksikköineen. Jos tilapäisellä tavoitteella on päättymisaika, myös jäljellä oleva aika näkyy. Tilannekuvake ajan vieressä tarkoittaa, että aktiivinen [tilanne](#scenes-from-watch) on asettanut tavoitteen.
* **Peruuta** pysäyttää käynnissä olevan tilapäisen tavoitteen. Se näkyy vain, kun tilapäinen tavoite on käynnissä.
* **Puhelimen esiasetukset** samassa järjestyksessä kuin puhelimessa. Ensin tulevat **Ateria pian**, **Aktiivisuus** ja **Hypo**, sitten itse luomasi esiasetukset, joissa on violetti kynä. Jokaisessa esiasetuksessa näkyy sen tavoite ja kesto. Jos haluat lisätä esiasetuksen tai muuttaa sitä, katso [Tilapäisten tavoitteiden asettaminen ja hallinta](#TempTargets-manage-v4).
* **Mukautettu tilapäinen tavoite** avaa ikkunan, jossa asetat keston ja tavoitteen itse.

Rivin napautus lähettää pyynnön puhelimeen. Vahvista se kellossa, kuten kaikki muutkin toiminnot.

Kun [tilanne](../DailyLifeWithAaps/Scenes.md) on käynnissä, puhelin hylkää uuden tilapäisen tavoitteen, paitsi **Hypo**-tavoitteen, ja kello näyttää puhelimen viestin. Katso [Mitä et voi muuttaa, kun tilanne on käynnissä](#scenes-locks).

Kello saa esiasetusten luettelon puhelimesta. Puhelin, jonka **AAPS** on vanhempi kuin 4.0.2, ei lähetä luetteloa. Valitsin näyttää silloin kolme kiinteää esiasetusta **Ateria pian**, **Aktiivisuus** ja **Hypo** ilman tavoitetta ja kestoa, eikä yhtään itse luomaasi esiasetusta.

(WearOsSmartwatch-complication-settings)=

### Komplikaatioihin liittyvät asetukset

Avaa kellon **AAPS**-päävalikosta **Asetukset** > **Komplikaatio**:

![Asetukset > Komplikaatio kellossa](../images/wearos/settings_complication.png)

* **Komplikaation napautustoiminto** (oletus `Oletus`): mitä **AAPS**-komplikaation napautus avaa, kaikille komplikaatioille kerralla: 
  * *Oletus*: se, minkä komplikaatio itse avaa, katso yllä oleva luettelo
  * *Valikko*: **AAPS**-päävalikko
  * *Laskuri*: boluslaskuri
  * *Hoito*: hoitoikkuna, insuliini ja hiilihydraatit
  * *eCarbs*: eCarbs-ikkuna
  * *Tila*: tilavalikko
  * *Käyttötila*: käyttötilan valitsin. Vaatii, että **Wear-ohjaus** on otettu käyttöön puhelimen Wear-asetuksissa; muuten avautuu sen sijaan päävalikko.
  * *Ei mitään*: napautus ei tee mitään
* **VS-kuvaajan aikaväli** (oletus `3 tuntia`): kuinka monta tuntia **VS-kuvaaja**-komplikaatio näyttää, 1, 3 tai 6. VS-kuvaaja -ruudulla on oma asetuksensa.
* **Unicode komplikaatioissa** (oletus `Päällä`): komplikaatiot käyttävät Unicode-symboleja, kuten `Δ` deltalle, `⁞` erottimena ja `⎍` basaalitasolle. Niiden ulkoasu riippuu kellotaulun fontista. Valitse tähän `Pois`, jos kellotaulu piirtää ne laatikkoina tai tyhjinä.

(WearOsSmartwatch-wear-os-tiles)=

## Wear OS -ruudut

Ruudut ovat sivuja, joihin pääset pyyhkäisemällä kellotaulusta. **AAPS** tuo niitä seitsemän, ja jokaisessa on enintään neljä painiketta. Painikkeen napautus avaa kellossa vastaavan ikkunan tai pyytää sinua vahvistamaan, ja sen jälkeen puhelin tekee työn. Ruutu on pikakuvake, ei tilanäyttö: se ei säilytä puhelinsovelluksen tilaa.

Ennen kuin käytät ruutuja, ota käyttöön **Wear-ohjaus** kohdassa [Asetukset > Wear](#preferences-wear).

### Ruudun lisääminen

Tapoja on kaksi, kellosta ja puhelimesta riippuen:

1. Kellossa: pyyhkäise kellotaulusta viimeisen ruudun ohi kohtaan **Add tile** ja valitse **AAPS**-ruutu. Useimmissa kelloissa myös ruudun pitkä painallus avaa lisäys- ja poistonäkymän.
2. Puhelimessa kellosi kumppanisovelluksessa (Samsungilla **Galaxy Wearable**, muilla merkeillä **Wear OS**): avaa **Ruudut**, napauta **Lisää** ja valitse haluamasi **AAPS**-ruudut. Ruutujen järjestystä voi muuttaa vetämällä.

![Seitsemän AAPS-ruutua kumppanisovelluksessa](../images/wearos/tiles/tiles_list_companion_app.png)

### Ruutujen asetukset

Ruuduilla **Toiminnot**, **Tilapäinen tavoite**, **VS-kuvaaja** ja **Tilanne** on asetuksia kellossa. Avaa **AAPS**-päävalikko, sitten **Asetukset** > **Ruudut**, ja valitse ruutu. Myös ruudun pitkä painallus avaa sen asetukset, paitsi Pixel-kelloissa. Muut kolme ruutua täytetään puhelimesta, eikä niissä ole kellossa mitään asetettavaa.

| Päävalikko                                                                   | Asetukset                                                               | Ruudut                                                                   |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| ![AAPS-päävalikko, Asetukset](../images/wearos/tiles/tile_settings_menu.png) | ![Asetukset, Ruudut](../images/wearos/tiles/tile_settings_settings.png) | ![Ruudut, valitse ruutu](../images/wearos/tiles/tile_settings_tiles.png) |

Ruudun asetukset ovat luettelo sen neljästä paikasta. Napauta paikkaa valitaksesi, mitä siinä näkyy, tai valitse **Ei mitään**, jos haluat jättää sen tyhjäksi.

| Pitkä painallus ruudulla                                                                        | Tilapäinen tavoite -ruudun asetukset                                                                                     |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| ![Pitkä painallus ruudulla, napauta kynää](../images/wearos/tiles/tile_settings_long_press.png) | ![Tilapäinen tavoite -ruudun asetukset, yksi kohta paikkaa kohden](../images/wearos/tiles/tile_settings_temp_target.png) |

Jokaisessa ruudussa on neljä paikkaa. Jos ruudussa on enemmän kohtia, se näyttää neljä ensimmäistä.

### Toiminnot-ruutu

![Toiminnot-ruutu](../images/wearos/tiles/tile_actions.png)

Pikakuvakkeet **AAPS**-kellosovelluksen ikkunoihin. Valitse ruudun asetuksissa enintään neljä näistä:

* **Laskuri**: boluslaskuri, jossa on hiilihydraattisyöte, valinnainen prosenttiosuus [1] ja valinnainen ateriatyyppi [2]
* **Hoito**: insuliini ja hiilihydraatit kerralla
* **Insuliini**: bolus yksiköinä
* **Hiilihydraatit**: hiilihydraatit, myös jatketut hiilihydraatit. **Negatiivinen** määrä hyväksytään nykyiseen COB-arvoon asti, jotta voit korjata aiemmin syöttämiäsi hiilihydraatteja. Hiilihydraattien poistot näkyvät kellon VS-kuvaajassa.
* **eCarbs**: jatketut hiilihydraatit
* **TT**: [Tilapäinen tavoite -valitsin](#WearOsSmartwatch-temp-target-picker), jossa ovat puhelimen esiasetukset ja mukautettu tilapäinen tavoite. Ennen **AAPS**-versiota 4.0.2 se avasi ikkunan oman tavoitteen ja keston asettamiseen.
* **Profiilin vaihto**: profiilin vaihto prosenttiosuudella, ajansiirrolla ja kestolla

![Toiminnot-ruudun asetukset: yksi kohta paikkaa kohden](../images/wearos/tiles/tile_settings_actions.png)

Painikkeiden avaamat ikkunat. Pyyhkäise oikealta vasemmalle päästäksesi ikkunan seuraavalle sivulle, ja napauta viimeisellä sivulla valintamerkkiä lähettääksesi pyynnön puhelimeen:

| Hoito                                                                         | Insuliini                                                               | Hiilihydraatit                                                             | eCarbs                                                       | Mukautettu tilapäinen tavoite                                                             | Profiilin vaihto                                                                |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| ![Hoito-ikkuna, insuliinisivu](../images/wearos/dialogs/dialog_treatment.png) | ![Insuliini-valintaikkuna](../images/wearos/dialogs/dialog_insulin.png) | ![Hiilihydraatit-valintaikkuna](../images/wearos/dialogs/dialog_carbs.png) | ![eCarbs-ikkuna](../images/wearos/dialogs/dialog_ecarbs.png) | ![Tilapäinen tavoite -ikkuna, kestosivu](../images/wearos/dialogs/dialog_temp_target.png) | ![Profiilin vaihto -ikkuna](../images/wearos/dialogs/dialog_profile_switch.png) |

[1] Ota kellon kohdassa **Asetukset** > **Käyttöliittymä** käyttöön **Laskurin prosenttiosuus**, niin prosenttisyöte näkyy boluslaskurissa. Oletusprosentti tulee puhelimen [”Boluksen prosenttiosuus”](#Preferences-deliver-this-part-of-bolus-wizard-result) -asetuksesta. Muut laskurin asetukset ovat puhelimen asetuksia kohdassa **Asetukset** > **Bolus wizard settings**.

[2] Ota kellon kohdassa **Asetukset** > **Käyttöliittymä** käyttöön **Laskurin ateriatyyppi**, niin näkyviin tulee **Ateriatyyppi** -sivu, jolla valitset **Leipä**, **Kakku** tai **Pizza** jakaaksesi hitaan aterian hiilihydraatit nyt syötäviin hiilihydraatteihin ja myöhempiin eCarbs-hiilihydraatteihin. Katso [Ateriatyypin valinta](#WearOsSmartwatch-wizard-meal-type).

### Tilapäinen tavoite -ruutu

![Tilapäinen tavoite -ruutu](../images/wearos/tiles/tile_temp_target.png)

Tilapäiset tavoitteet puhelimen esiasetuksista. Aseta kunkin esiasetuksen kesto ja tavoite puhelimessa kohdassa **Asetukset** > [Default temp targets](#Preferences-default-temp-targets). Valitse ruudun asetuksissa enintään neljä näistä:

* **Aktiivisuus**: liikuntaa varten
* **Ateria pian**: pian syömässä; matalampi tavoite, jotta aterian aikaan aktiivista insuliinia on enemmän
* **Hypo**: korkeampi tavoite hypoglykemian hoidon aikana
* **Manuaalinen**: oma tavoite ja kesto
* **Peruuta**: pysäyttää käynnissä olevan tilapäisen tavoitteen
* **Esiasetukset** {bdg-info}`AAPS 4.0.2+`: avaa [Tilapäinen tavoite -valitsimen](#WearOsSmartwatch-temp-target-picker), jossa ovat kaikki puhelimen esiasetukset.
* **Puhelimessa luomasi esiasetukset** {bdg-info}`AAPS 4.0.2+`: jokaisella voi olla oma paikka ruudussa. Paikassa näkyvät esiasetuksen nimi ja violetti kynä. Jos poistat esiasetuksen puhelimesta, sen paikka ruudussa jää tyhjäksi, ja ruudun asetuksissa kyseisen paikan kohdalla lukee **Ei saatavilla**.

### Pikalaskuri-ruutu

![Pikalaskuri-ruutu](../images/wearos/tiles/tile_quick_wizard.png)

Puhelimen [Pikalaskuri](#quickwizards)-kohdat, joissa **Näytä kellossa** on päällä, niiden voimassaoloaikoina. Hiilihydraattikohta näyttää hiilihydraattinsa grammoina (g), insuliinikohta kiinteän annoksensa yksikköinä (U). Napautus suorittaa kohdan, kun se on vahvistettu kellossa. Kellossa ei ole mitään asetettavaa: muokkaa kohtia puhelimessa ja ota **Näytä kellossa** käyttöön kohdassa **Laitteen valinta** jokaiselle kohdalle, jonka haluat ruutuun. Kaikkien kohtiesi voimassaoloaikojen ulkopuolella ruudussa näkyy **Asetuksia ei ole saatavilla**.

![Pikalaskuri-kohta, jossa Näytä kellossa on päällä, ja ruutu, jossa se näkyy](../images/wearos/quickwizard_watch_phone.png)

### Tilanne-ruutu

![Tilanne-ruutu](../images/wearos/tiles/tile_scene.png)

Puhelimen [tilanteet](#scenes-from-watch). Jokainen neljästä paikasta asetetaan ruudun asetuksissa arvoon **Automaattinen**, **Ei mitään** tai yhteen tilanteeseen. **Automaattinen**-paikka ottaa puhelimen luettelosta seuraavan tilanteen, jota mikään muu paikka ei ole varannut. Paikka, joka on asetettu tilanteeseen, jota ei enää ole puhelimessa, näyttää **Ei saatavilla**.

![Tilanne-ruudun asetukset, neljä paikkaa asetettu arvoon Automaattinen](../images/wearos/tiles/tile_settings_scene.png)

### Käyttötila-ruutu

![Käyttötila-ruutu](../images/wearos/tiles/tile_running_mode.png)

[Käyttötilat](#aaps-screens-running-mode), joihin voit vaihtaa nykyisestä, samoilla kuvakkeilla kuin puhelimessa: closed loop, low glucose suspend, open loop, loopin poistaminen käytöstä, loopin keskeyttäminen ja pumpun irrottaminen, tai jatkaminen ja uudelleenyhdistäminen, kun jokin niistä on käynnissä. **Keskeytä loop** ja **Irrota pumppu** kysyvät ensin kestoa. Puhelin päättää, mitkä tilat tarjotaan; kello näyttää neljä ensimmäistä ja jättää **Poista loop käytöstä** -kohdan pois, kun luettelossa on **Keskeytä loop**.

### Käyttäjän toiminto -ruutu

![Käyttäjän toiminto -ruutu](../images/wearos/tiles/tile_user_action.png)

Yksi painike jokaiselle puhelimen [automaatiolle](#automations-automation-triggers), jonka laukaisin on **Käyttäjän toiminto**. Napautus pyytää vahvistusta, ja sitten puhelin suorittaa automaation toiminnot. Painikkeet nimetään automaatioiden mukaan, joten anna niille lyhyet nimet. Kellossa ei ole mitään asetettavaa.

### VS-kuvaaja -ruutu

![VS-kuvaaja -ruutu](../images/wearos/tiles/tile_bg_graph.png)

Glukoosiarvo nuolen, muutoksen ja iän kanssa, sen alla IOB, COB, basaalitaso ja tavoite, sekä VS-kuvaaja ennusteineen, boluksineen, hiilihydraatteineen ja SMB:ineen. Kaksi asetusta kellossa: **Aikaväli** (1, 3 tai 6 tuntia) ja **Napautustoiminto**, joka avaa koko **VS-kuvaaja** -näkymän, **Päävalikko** -valikon tai **Loopin tila** -näkymän.

![VS-kuvaaja -näkymä](../images/wearos/bg_graph.png)

![VS-kuvaaja -ruudun asetukset: Aikaväli ja Napautustoiminto](../images/wearos/tiles/tile_settings_bg_graph.png)

## Always on (aina päällä)

Tämä ja seuraava osio koskevat perinteisiä **AAPS**-kellotauluja Wear OS 5:ssä ja sitä vanhemmissa. Wear OS 6:ssa **Komplikaatiokellotaulu** -kellotaululla on oma always-on-näyttönsä, katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface).

Pitkä akunkesto on haaste Android Wear OS -älykelloille. Jotkin älykellot kestävät jopa 30 tuntia ennen latausta. Sammuta näyttö, kun et käytä sitä, niin virtaa säästyy mahdollisimman paljon. Useimmat kellot tukevat ”Always on” -näyttöä (aina päällä).

AAPS-versiosta 3 alkaen voit käyttää always-on-tilan aikana ”Yksinkertaista käyttöliittymä” -asetusta. Tässä käyttöliittymässä näkyvät vain verensokeri, suunta ja kellonaika. Tämä käyttöliittymä on optimoitu virrankulutukseltaan: se päivittyy harvemmin, näyttää vähemmän tietoa ja valaisee vähemmän pikseleitä, mikä säästää virtaa OLED-näytöissä.

Yksinkertaistettu käyttöliittymä on käytettävissä Digital Style- ja Custom-kellotauluissa. Yksinkertaistettu käyttöliittymä on valinnainen, ja se määritetään kellotaulun asetuksista (paina kellotaulua pitkään ja napauta ”Muokkaa” tai rataskuvaketta). Valitse asetus ”Yksinkertaista käyttöliittymä” ja aseta sen arvoksi ”Aina päällä -tila” tai ”Aina päällä ja latauksessa”.

### Yötila

Latauksen aikana olisi hyödyllistä, jos näyttö voisi pysyä ”always-on”-tilassa ja näyttää verensokerisi yön aikana. Tavalliset kellotaulut ovat kuitenkin liian kirkkaita, niissä on liikaa tietoa, ja yksityiskohtia on vaikea lukea unisin silmin. Siksi lisäsimme kellotauluun asetuksen, joka yksinkertaistaa käyttöliittymän vain latauksen aikana, kun se on valittu asetuksista.

Yksinkertaistettu käyttöliittymä on käytettävissä Digital Style- ja Custom-kellotauluissa. Yksinkertaistettu käyttöliittymä on valinnainen, ja se määritetään kellotaulun asetuksista (paina kellotaulua pitkään ja napauta ”Muokkaa” tai rataskuvaketta). Valitse asetus ”Yksinkertaista käyttöliittymä” ja aseta sen arvoksi ”Latauksen aikana” tai ”Aina päällä ja latauksessa”.

Androidin kehittäjäasetuksilla kello voi pysyä hereillä latauksen aikana. Kehittäjäasetukset saat käyttöön [virallisen dokumentaation](https://developer.android.com/training/wearables/get-started/debugging) ohjeilla. Ota kehittäjäasetuksissa käyttöön asetus ”Pysy hereillä latauksen aikana” (Stay awake when charging).

Huomautus: kaikki näytöt eivät kestä always-on-tilaa kovin hyvin. Se voi aiheuttaa näytön kiinnipalamista (burn-in), erityisesti vanhemmissa OLED-näytöissä. Kellot yleensä himmentävät näyttöä kiinnipalamisen estämiseksi; katso ohjeita kellon käyttöoppaasta, valmistajalta tai internetistä.

![Kellotaulu Nightstand](../images/wearos/Watchface_nightstand.jpg)

![Yksinkertaistettu käyttöliittymä](../images/wearos/Watchface_simplified_ui.png)

(WearOsSmartwatch-phone-alarms)=

## Puhelimen hälytykset kellossa

![Puhelimen hälytys kellossa](../images/wearos/alarm/phone_alarm_ringing.png)

Kello näyttää puhelimen hälytykset, joten näet, miksi puhelin päästää äänen, ja voit vastata ranteesta. Kello värisee, ja uudelleen puolen minuutin välein viiden minuutin ajan, kunnes vastaat. Ilmoituksessa näkyvät hälytyksen otsikko ja teksti, ja siinä on samat vastausvaihtoehdot kuin [Aika syödä](#WearOsSmartwatch-wizard-carb-time) -muistutuksessa:

* **Hiljennä** tai pyyhkäisy: hälytys loppuu, ja puhelimen hälytysnäkymä sulkeutuu.
* **Mykistä 5 min**: hälytys loppuu ja soi uudelleen viiden minuutin kuluttua, puhelimessa ja kellossa.

Kelloon tulee kahdenlaisia hälytyksiä:

* Puhelimen hälytysnäkymä (pumppuvirheet, automaatiohälytykset, VS-hälytykset): **Hiljennä** ja **Mykistä 5 min**.
* Kiireelliset ilmoitukset, joissa on ääni, kuten *Pumppu ei ole tavoitettavissa* tai Nightscout-hälytys: vain **Hiljennä**. Puhelimessa niille on vain **Hylkää**, ja ne palaavat itsestään niin kauan kuin niiden syy jatkuu.

*Aika syödä* -muistutusta ei lähetetä näin: kello soittaa sen itse.

## Hälytyksen torkku -pikakuvake

Kello [näyttää hälytyksen](#WearOsSmartwatch-phone-alarms) itse; pikakuvake on toinen tapa hiljentää se, yhdellä painalluksella. Voit luoda pikakuvakkeen, jolla AAPS:n varoitukset/hälytykset voi torkuttaa. Äänen mykistäminen kellosta on kätevää ja nopeampaa, kun puhelinta ei tarvitse ottaa esiin. Huomautus: sinun on silti tarkistettava hälytysviesti puhelimesta ja toimittava sen mukaan, mutta voit tehdä sen myöhemmin. Jos kellossasi on kaksi painiketta, voit määrittää painikkeen `AAPS Snooze Alert` -ohjelmalle (suomenkielisessä kellossa AAPS: hälytyksen torkku).

Samsung Watch 4 -kellossa painikkeen voi liittää kohdassa `Settings > Advanced Features > Customize Buttons > Double press > AAPS Snooze Alert`

Kellotaulussa, jossa on komplikaatioita, **Sovelluksen pikakuvake** (App shortcut) -komplikaatio, joka on asetettu avaamaan **AAPS: hälytyksen torkku**, tekee saman yhdellä napautuksella. [Komplikaatiokellotaulun vaihtoehtoinen asetus](#wearos-complications-watchface-setup) käyttää siihen kellotaulun oikean yläkulman paikkaa.

### xDripin torkku

Kun käytät xDripiä ja xDrip on asennettu kelloon, 'AAPS: hälytyksen torkku' -pikakuvake torkuttaa myös kaikki xDripin hälytykset.

## Suorituskyky- ja akunkestovinkkejä

Wear OS -kelloissa on käytettävissä hyvin vähän virtaa. Kellon kotelon koko rajoittaa sen sisällä olevan akun kapasiteettia. Laitteiston ja ohjelmiston viimeaikaisesta kehityksestä huolimatta Wear OS -kellot on edelleen ladattava päivittäin.

Jos akku kestää käytössä alle päivän (aamusta iltaan), tässä on vinkkejä ongelmien selvittämiseen.

Eniten akkua kuluttavat:

* Aktiivinen näyttö, jossa taustavalo on päällä (LED) tai täysi kirkkaus (OLED)
* Piirtäminen näytölle
* Radioliikenne Bluetoothin kautta

Koska tiedonsiirrosta ei voi tinkiä (tarvitsemme ajantasaiset tiedot) ja haluamme uusimpien tietojen näkyvän, useimmat optimoinnit voi tehdä *näyttöajan* alueella:

* Valmiit (stock) kellotaulut ovat yleensä paremmin optimoituja kuin kaupasta ladatut mukautetut kellotaulut.
* On parempi käyttää kellotauluja, jotka rajoittavat näytettävien tietojen määrää passiivisessa / himmennetyssä tilassa.
* Ole varovainen, kun käytät muita komplikaatioita, kuten kolmannen osapuolen säävidgettejä tai muita ulkoisten lähteiden tietoja käyttäviä komplikaatioita.
* Aloita yksinkertaisemmilla kellotauluilla. Lisää yksi komplikaatio kerrallaan ja seuraa, miten ne vaikuttavat akunkestoon.
* Käytä kellotaulussa tummaa teemaa. OLED-näytöissä vähemmän valaistuja pikseleitä tarkoittaa pienempää virrankulutusta ja vähemmän kiinnipalamista.
* Tarkista, kumpi toimii kellossasi paremmin: AAPS:n omat kellotaulut vai muut kellotaulut AAPS-komplikaatioiden kanssa.
* Seuraa muutaman päivän ajan erilaisilla aktiivisuusprofiileilla. Useimmat kellot aktivoivat näytön, kun vilkaiset kelloa, liikutat sitä tai käytät sitä muuten.
* Tarkista järjestelmän yleiset asetukset, jotka vaikuttavat suorituskykyyn: ilmoitukset, taustavalon / aktiivisen näytön aikakatkaisu, milloin GPS on käytössä.
* Katso [testattujen puhelinten ja kellojen luettelo](#Phones-list-of-tested-phones) ja [kysy yhteisöltä](../GettingHelp/WhereCanIGetHelp.md) muiden käyttäjien kokemuksia ja raportoituja akunkestoja.
* **Emme voi taata, että kellotaulussa tai komplikaatiossa näkyvät tiedot ovat ajan tasalla**. Viime kädessä Wear OS päättää, milloin kellotaulu tai komplikaatio päivitetään. Vaikka AAPS-sovellus pyytää päivitystä, järjestelmä voi päättää lykätä tai ohittaa päivitykset akun säästämiseksi. Jos olet epävarma ja kellon akku on vähissä, tarkista tiedot aina puhelimen AAPS-pääsovelluksesta.

(Watchfaces-troubleshooting-the-wear-app)=

## Wear-sovelluksen vianmääritys

Jos kellossa ei näy tietoja tai tiedot ovat vanhoja, tarkista ensin kellon ja puhelimen välinen yhteys, katso [AAPS-kellon ja AAPS-puhelimen välisen yhteyden vianmääritys](#wear-os-watch-phone-communication). Jos kellossasi on Wear OS 5, katso myös [yleiset vianmääritysohjeet Wear OS 5:lle](#wear-os-5-troubleshooting). Komplikaatiolla, joka ei päivity, on samat syyt kuin ruudulla tai kellotaululla, joka ei päivity, joten tarkista ne ensin.

## Saatavilla on myös muita mukautettuja AAPS-kellotauluja

[Täältä](../ExchangeSiteCustomWatchfaces/index.md) voit ladata muiden käyttäjien tekemiä mukautettuja kellotauluja Zip-tiedostoina.

## Tee oma kellotaulusi

Jos haluat tehdä oman kellotaulun, noudata [tätä ohjetta](../ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md).

Kun olet tehnyt mukautetun kellotaulun, voit jakaa oman **AAPS**-kellotaulusi muiden kanssa: zip-tiedoston voi lähettää GitHubissa kansioon "ExchangeSiteCustomWatchfaces" Pull Requestin kautta. Kun pull request yhdistetään (merge), dokumentaatiotiimi purkaa CustomWatchface.png-tiedoston ja lisää sen nimen alkuun Zip-tiedoston nimen.

(WearOsSmartwatch-complications-watchface-download)=

## Tee oma versiosi komplikaatiokellotaulusta

**Komplikaatiokellotaulu**, jonka **AAPS** asentaa Wear OS 6:een (katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface)), on tehty Samsungin **Watch Face Studio** -työkalulla. Sen projektitiedoston voi ladata ilmaiseksi, joten voit muokata sitä mieleiseksesi tai käyttää sitä kellossa, jossa on Wear OS 5 tai vanhempi ja johon **AAPS** ei sitä asenna:

[Complications watchface (AAPS V4), zip](https://github.com/openaps/AndroidAPSdocs/raw/refs/heads/master/docs/_static/wearos/Complications_watchface_AAPS_V4.zip)

Zip-tiedostossa on neljä tiedostoa:

* `AAPS V4_0_2.wfs`: projekti. Avaa se [Watch Face Studiossa](https://developer.samsung.com/watch-face-studio/download.html), muuta haluamasi ja asenna se sieltä kelloon.
* `com.watchfacestudio.aapsv4.apk`: kellotaulu sellaisenaan, valmiina asennettavaksi [adb-työkalulla](https://developer.android.com/tools/releases/platform-tools): `adb install com.watchfacestudio.aapsv4.apk`, kun kello on yhdistetty ADB-virheenkorjauksella.
* `README.txt`: kaksi suositeltua komplikaatioiden asetusta, samat kuin [Wear OS -sivulla](#wearos-complications-watchface-setup).
* `AAPS V4.png`: esikatselukuva.

```{note}
**Tämä ei ole mukautettu kellotaulu**

Zip-tiedosto ei ole **Wear**-lisäosan **Lataa kellotaulu** -toiminnolla ladattava mukautettu kellotaulu, eikä puhelin voi asentaa sitä. Se on purettava ja asennettava kelloon Watch Face Studiolla tai adb:llä, kuten yllä.
```