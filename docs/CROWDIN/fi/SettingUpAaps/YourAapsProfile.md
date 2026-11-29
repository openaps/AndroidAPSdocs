# AAPS-profiilisi

**AAPS-profiilisi** on neljän keskeisen parametrin kokonaisuus, joka määrittää, miten **AAPS** annostelee insuliinia sensorin glukoosiarvojen perusteella. Nämä ovat tärkeimmät parametrit, joiden varaan **AAPS** rakentuu. Kun etenet **tehtävissä**, saat käyttöön lisää muokattavia parametreja (kuten SMB-asetukset), mutta näiden ominaisuuksien toimivuus riippuu siitä, että perustana oleva **profiilisi** on oikein. **Profiiliin** kuuluvat:
* [glukoositavoitteet](#profile-glucose-targets),
* [basaalitasot](#your-aaps-profile-basal-rates) (BR),
* [insuliiniherkkyydet](#your-aaps-profile-insulin-sensitivity-factor) (ISF) ja
* [insuliini-hiilihydraattisuhteet](#your-aaps-profile-insulin-to-carbs-ratio) (IC tai ICR).

```{admonition} Where did DIA go?
:class: note
**Insuliinin vaikutusaika (DIA)** ei ole enää osa **profiiliasi**. Se asetetaan sen sijaan insuliinikohtaisesti – katso [Hallinta → Insuliiniasetukset](#Config-Builder-insulin-dia).
```

Osana **AAPS**:n hallintaa käyttäjien tulee jatkuvasti arvioida ja tarkastella **profiilinsa** asetusten oikeellisuutta. Asetukset kannattaa käydä läpi siinä järjestyksessä, jossa ne esitetään tässä. Pyri saamaan yksi asetus kohdalleen ennen kuin muutat seuraavaa. Etene pienin askelin äläkä tee suuria muutoksia kerralla. Muista aktivoida uusi profiili jokaisen muutoksen jälkeen. [Varmuuskopioi **profiilisi**](#YourAapsProfile_Profile-backup) asetukset säännöllisesti viemällä asetuksesi.

**Profiilisi** asetukset vaikuttavat toisiinsa – sinulla voi olla ”vääriä” asetuksia, jotka toimivat hyvin yhdessä tietyissä tilanteissa mutta eivät toisissa. Esimerkiksi, jos liian korkea basaali osuu samaan aikaan liian korkean **CR**:n kanssa. Siksi sinun on tarkasteltava asetuksia yksitellen ja tarkistettava, että ne toimivat hyvin yhdessä erilaisissa tilanteissa.

Voit käyttää [Autotunea](https://autotuneweb.azurewebsites.net/) ajattelusi tukena, mutta sitä ei pidä noudattaa sokeasti: se ei ehkä toimi hyvin sinulla tai kaikissa tilanteissa.

```{admonition} Your diabetes may vary
:class: note
**Profiilit** eroavat paljon ihmisestä toiseen.

Basaalitasojen (BR), insuliiniherkkyyksien (ISF) ja insuliini-hiilihydraattisuhteiden (IC tai ICR) absoluuttiset arvot ja insuliinin tarpeen vaihtelut eroavat paljon ihmisestä toiseen. Ne riippuvat biologiastasi, sukupuolestasi, iästäsi, kunnostasi jne. sekä lyhytaikaisemmista tekijöistä, kuten sairaudesta ja äskettäisestä liikunnasta. Lisäohjeita saat Adam Brownin kirjasta [”Bright Spots and Landmines”](https://diatribe.org/bright-spots-and-landmines/), joka on erinomainen.

```

Neljälle viimeiselle parametrille (glukoositavoitteet, basaalitasot, insuliiniherkkyydet ja insuliini-hiilihydraattisuhteet) voi asettaa eri arvoja vuorokauden eri aikoihin, tarvittaessa tunneittain vaihtuvina.

![Basaalin tunneittainen muutos](../images/MaxDailyBasal2.png)

Alla on kuvakaappauksia **AAPS**:stä _esimerkki_profiilista. Huomaa, että alla olevassa esimerkkiprofiilissa on paljon aikapisteitä. Kun aloitat **AAPS**:n käytön, profiilisi on todennäköisesti paljon yksinkertaisempi.

![Esimerkki aktiivisesta profiilista](../images/v4/Profiles/Profile-Example-Active.png)

(profile-glucose-targets)=
## Glukoositavoitteet

### Kuvaus

**Glukoositavoitteesi** on keskeinen arvo, ja kaikki **AAPS**:n laskelmat perustuvat siihen. Se on eri asia kuin tavoitealue, jolla yleensä pyrit pitämään verensokeriarvosi. Tavoitetta käytetään **AAPS**:n laskelmissa: jos **AAPS** ennustaa, että **verensokerisi** päätyy tavoitealueen ulkopuolelle, se ryhtyy toimiin palauttaakseen sen alueelle.

Tavoitteet voi asettaa näiden rajojen sisällä:

|           | _Alempi_ tavoite        | _Ylempi_ tavoite          |
| --------- | ----------------------- | ------------------------- |
| Vähintään | 4,4 mmol/L tai 80 mg/dL | 5 mmol/L tai 90 mg/dL     |
| Enintään  | 10 mmol/L tai 180 mg/dL | 11,1 mmol/L tai 200 mg/dL |

### Vaikutus

Jos **profiilisi** tavoite on hyvin laaja (esimerkiksi 3 mmol/L tai enemmän [50 mg/dL tai enemmän]), **AAPS** tekee usein vain vähän toimenpiteitä. Tämä johtuu siitä, että **verensokerin** ennustetaan olevan jossain tuolla laajalla alueella, joten **AAPS** tuskin asettaa tilapäisiä basaaleja.

### Näin asetat sen

**Alla olevassa kuvassa** on esimerkki siitä, miten tavoite voidaan asettaa **AAPS**-profiilissa.

![Tavoite](../images/v4/Profiles/Profile_Target.png)

**Verensokeritavoitteet** asetetaan omien mieltymystesi ja tarpeidesi mukaan. Jos esimerkiksi pelkäät öisiä hypoglykemioita, voit asettaa tavoitteen hieman korkeammaksi, 117 mg/dL (6,5 mmol/L), klo 21–7. Jos haluat varmistaa, että sinulla on aamulla riittävästi aktiivista insuliinia (IOB) ennen aamiaisbolusta, voit asettaa matalamman tavoitteen 81 mg/dL (4,5 mmol/L) klo 7–8.

Kun käytät [Open Loop](#KeyAapsFeatures-OpenLoop) -tilaa, erityisesti edetessäsi [ensimmäisissä tehtävissä](../SettingUpAaps/CompletingTheObjectives.md), laaja tavoitealue voi olla hyvä vaihtoehto, kun opettelet, miten **AAPS** toimii, ja säädät **profiiliasi**.<br/> Kun käytät [Closed Loop](#KeyAapsFeatures-ClosedLoop) -tilaa (alkaen **[tehtävästä 6](#objectives-objective6)**), aluetta suositellaan kavennettavaksi, kunnes sinulla on jokaiselle vuorokaudenajalle yksi tavoite (_alaraja_ = _yläraja_). Näin **AAPS** reagoi nopeasti **verensokerin** vaihteluihin.

(your-aaps-profile-basal-rates)=

## Basaalitasot

### Kuvaus

Insuliinin basaalitaso (yksikköä tunnissa) antaa taustainsuliinin, joka pitää glukoosiarvosi vakaina, kun et syö etkä liiku.

Insuliinipumppu annostelee muutaman minuutin välein pieniä määriä nopeavaikutteista insuliinia, jotta maksa ei vapauta liikaa glukoosia ja jotta glukoosi siirtyy elimistön soluihin. Basaali-insuliinin osuus on yleensä 40–50 % päivän kokonaisinsuliiniannoksesta (TDD) ruokavaliosta riippuen, ja se noudattaa tavallisesti vuorokausirytmiä: insuliinin tarpeessa on 24 tunnin aikana yksi huippu ja yksi notko. Lisätietoja saat Gary Scheinerin kirjan [”Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) luvusta 6, joka on erittäin hyödyllinen.

Useimmat tyypin 1 diabeteksen hoidon ohjaajat (ja tyypin 1 diabeetikot!) ovat yhtä mieltä siitä, että basaalitasot kannattaa saada kohdalleen ennen kuin yrität optimoida ISF:ää ja ICR:ää.

### Vaikutus

Oikeiden basaalitasojen ansiosta heräät tavoitealueelta ja voit jättää aterioita väliin – tai syödä – aiemmin tai myöhemmin päivällä ilman, että verensokeri nousee korkeaksi tai laskee matalaksi.

Liian korkea basaalitaso voi johtaa mataliin verensokereihin. Ja päinvastoin.

**AAPS** käyttää oletusbasaalitasoa vertailukohtana (”baselines”). Jos basaalitaso on liian korkea, ”nollabasaali” (tilapäinen basaali 0 U/h) lasketaan suuremmaksi negatiiviseksi IOB:ksi kuin pitäisi. Tämän vuoksi **AAPS** tekee jälkikäteen enemmän korjauksia kuin pitäisi saadakseen IOB:n lopulta nollaan.

Liian korkea basaalitaso aiheuttaa siis **matalia verensokereita** sekä oletustasolla että myös joitakin tunteja myöhemmin, kun **AAPS** korjaa kohti tavoitetta.

Vastaavasti liian matala basaalitaso voi johtaa korkeisiin verensokereihin, eikä verensokeri laske tavoitteeseen.

### Näin asetat sen

**Alla olevassa kuvassa** on esimerkki siitä, miten basaalitasot voidaan asettaa **AAPS**-profiilissa.

![Basaalitasot](../images/v4/Profiles/Profile_BasalRates.png)

Basaalitasot saadaan kohdalleen kokeilemalla, ja se pitää tehdä yhdessä diabetestiimisi kanssa.

Basaalin testaamiseen on menetelmiä, joissa yleensä seurataan basaalitasoja ja insuliinin tarvetta <u>jaksottaisen</u> paaston aikana 24 tunnin jaksolla. Vaikka basaalitasot on testattava koko vuorokauden ajalta, 24 tunnin yhtäjaksoista paastoa ei suositella. Tämä johtuu siitä, että elimistö käynnistää korvaavia mekanismeja, kuten hormoneja. Suositeltu tapa on paastota kolmena eri päivänä 8 tunnin ajan.

Suositeltu menetelmä on keskeyttää loop (turvallisuuden vuoksi voit asettaa AAPS:n [**LGS**](#KeyAapsFeatures-LGS)-tilaan matalien verensokerien välttämiseksi, kuten [tehtävän 6](#objectives-objective6) suorittamisessa), jolloin käytössä on oletusbasaalitasosi. Seuraa, miten **verensokerisi** muuttuu: jos se laskee, basaalitaso on liian korkea. Ja päinvastoin.<br/> Toinen tapa (voi olla hankalampi) on pitää loop käynnissä ja seurata, miten **IOB** muuttuu. Jos **IOB** on negatiivinen, basaalitasosi on liian korkea. Ja päinvastoin. Huomaa, että tämä menetelmä käyttää **ISF**:ää **verensokerin** korjaamiseen, joten onnistuminen edellyttää, että muutkin asetukset ovat kohtuullisen hyvin kohdallaan.<br/> Basaalitasoja voi säätää myös seuraamalla loopin toimintaa yöllä, kun kaikki COB on imeytynyt. Tämä menetelmä sopii erityisesti lapsille, kun paastoaminen on vaikeaa tai insuliinin tarve muuttuu usein. [Tidepoolin Dr Saleh Adi](https://www.youtube.com/watch?v=-fpWnGRhLSo) esittelee hyödyllisiä tapoja analysoida yön verensokerikäyriä basaalitasojen optimoimiseksi.

Katso [täältä](../GettingHelp/ProfileTuning.md), miten voit hienosäätää basaaliprofiiliasi analysoimalla closed loop -käytön aikaisia malleja.

Kun teet muutoksia basaalitestauksen tulosten perusteella, tee muutokset **profiiliin** 1–2 tuntia (insuliinityypistä riippuen) ennen verensokerin nousua tai laskua. Toista testi tarvittaessa, kunnes olet tyytyväinen **basaalitasojesi** asetuksiin.

(your-aaps-profile-basal-not-compatible)=
#### Ilmoitus: ”Basaalitaso ei sovi nykyiselle pumpulle”

Jokaisella pumpulla on rajat: pienin ja suurin basaalitaso, jonka se voi annostella, ja joissakin pumpuissa (esimerkiksi Dana, Accu-Chek Combo, Medtronic ja Diaconn G8) basaalitasot voivat vaihtua vain tasatunnein. **AAPS** tarkistaa profiilisi käyttämääsi pumppua vasten valitsemasi prosenttiosuuden soveltamisen **jälkeen**.

Jos jokin basaalitaso on näiden rajojen ulkopuolella, **Aktivoi**-näkymässä näkyy tämä ilmoitus ja **Aktivoi**-painike pysyy harmaana:

![Aktivoi-näkymä, jossa on ilmoitus "Basaalitaso ei sovi nykyiselle pumpulle"](../images/v4/Profiles/profile_activate_pump_incompatible.png)

Esimerkiksi, jos yöllinen basaalitaso on 0,10 U/h ja profiilin prosenttiosuus 35 %, **AAPS**:n pitäisi annostella 0,035 U/h. Tämä on vähemmän kuin Dana-pumppu pystyy annostelemaan (0,04 U/h).

Ratkaise ongelma joko:

* valitsemalla toinen prosenttiosuus: **suurempi**, jos basaalitasosta tulee liian matala, tai **pienempi**, jos basaalitasosta tulee liian korkea, tai
* [muokkaamalla profiilia](#your-aaps-profile-create-and-edit-profiles) ja muuttamalla basaalitasoa.

Profiilieditorissa basaalitasot voi aloittaa vain tasatunnein. Esimerkiksi klo 6.30 alkava basaalitaso voi olla peräisin vain vanhemmasta profiilista, esimerkiksi kun olet vaihtanut pumppuun, joka ei tue sitä.

(your-aaps-profile-insulin-sensitivity-factor)=

## Insuliiniherkkyys (ISF)

### Kuvaus

Insuliiniherkkyys (ISF, jota kutsutaan joskus korjauskertoimeksi) kertoo, kuinka paljon 1 yksikkö insuliinia laskee verensokeriasi.

**Yksikkönä mg/dL:** Jos **ISF**:si on 40, jokainen insuliiniyksikkö laskee verensokeriasi noin 40 mg/dL (esimerkiksi verensokerisi laskee 140 mg/dL:stä 100 mg/dL:iin).

**Yksikkönä mmol/L:** Jos **ISF**:si on 1,5, jokainen insuliiniyksikkö laskee verensokeriasi noin 1,5 mmol/L (esimerkiksi 8 mmol/L:stä 6,5 mmol/L:iin).

Näistä esimerkeistä näet, että mitä _pienempi_ **ISF**-arvo on, sitä vähemmän herkkä olet insuliinille. Jos siis pienennät ISF:ää 40:stä 35:een (mg/dL) tai 1,5:stä 1,3:een (mmol/L), tätä kutsutaan usein **ISF**:n vahvistamiseksi. Vastaavasti **ISF**-arvon suurentaminen 40:stä 45:een (mg/dL) tai 1,5:stä 1,8:aan (mmol/L) heikentää **ISF**:ääsi.

### Vaikutus

**Matalampi / vahvempi ISF** (esim. 40 eikä 50) tarkoittaa, että insuliini laskee **verensokeriasi** vähemmän yksikköä kohden. Tämä johtaa loopin aggressiivisempaan / vahvempaan korjaukseen, jossa annetaan **enemmän insuliinia**. Jos **ISF**:si on liian vahva (pieni arvo), se voi johtaa **matalaan verensokeriin**.

**Korkeampi / heikompi ISF** (esim. 45 eikä 35) tarkoittaa, että insuliini laskee **verensokeriasi** enemmän yksikköä kohden. Tämä johtaa loopin vähemmän aggressiiviseen / heikompaan korjaukseen, jossa annetaan **vähemmän insuliinia**. Jos **ISF**:si on liian heikko (suuri arvo), se voi johtaa **korkeaan verensokeriin**.

**Esimerkki:**
* **Verensokeri** on 190 mg/dL (10,5 mmol/L) ja tavoite 100 mg/dL (5,6 mmol/L).
* Haluat siis korjauksen `190 - 100 = 90 mg/dL` tai `10.5 - 5.6 = 4.9 mmol/L`
* Jos `ISF = 30` -> `90 / 30 = 3` tai `ISF = 1.63` -> `4.9 / 1.63 = 3`: 3 yksikköä insuliinia
* Jos `ISF = 45` -> `90 / 45 = 2` tai `ISF = 2.45` -> `4.9 / 2.45 = 2`: 2 yksikköä insuliinia

Liian matala **ISF** (ja siksi aggressiivisempi, mikä ei ole harvinaista) voi johtaa ”ylikorjauksiin”, koska **AAPS** laskee käyttäjän tarvitsevan korkean **verensokerin** korjaamiseen enemmän insuliinia kuin todellisuudessa tarvitaan. Tämä voi aiheuttaa ”vuoristorataa” verensokeriarvoissa (erityisesti paastotessa), kuten alla olevassa kuvassa. Tällöin **ISF**-arvoa pitää suurentaa, jotta **AAPS** toimii vähemmän aggressiivisesti. Näin **AAPS** antaa pienempiä korjausannoksia eikä ylikorjaa korkeaa **verensokeria** niin, että seurauksena on **matala verensokeri**.

![Liian matala ISF](../images/v4/Profiles/isf.jpg)

Vastaavasti liian korkeaksi asetettu **ISF** voi johtaa alikorjauksiin, jolloin **verensokerisi** pysyy tavoitteen yläpuolella – tämä näkyy erityisesti öisin.

### Näin asetat sen

**Alla olevassa kuvassa** on esimerkki siitä, miten ISF-arvot voidaan asettaa **AAPS**-profiilissa.

![Profiilin ISF](../images/v4/Profiles/Profile_ISF.png)

Päiväajan ISF:n määrittämisessä voit aloittaa päivän kokonaisinsuliiniannoksesta (TDD) käyttämällä 1700 (94) -sääntöä. Lisätietoja on Gary Scheinerin kirjan [”Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) luvussa 7.

| 1700 (jos mittaat yksikössä mg/dL) tai 94 (mmol/L) / TDD = arvioitu ISF.<br/><br/>Esimerkki: TDD = 40 U<br/>Arvioitu ISF (mg/dL) = 1700/40 = 43<br/>Arvioitu ISF (mmol/L) = 94/40 = 2,4 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                                                                                                                                                                                                                 |

Jos basaalitasosi ovat oikein, voit testata tätä keskeyttämällä loopin, tarkistamalla, että **IOB** on nolla, ja ottamalla muutaman glukoositabletin, jotta verensokeri nousee vakaalle ”korkealle” tasolle.

Ota sitten arvioitu määrä insuliinia (nykyisen 1/ISF:n mukaan) päästäksesi tavoiteverensokeriin.

Ole tarkkana, sillä tämä asetetaan melko usein liian matalaksi. Liian matala tarkoittaa, että 1 U laskee verensokeria odotettua nopeammin.

(your-aaps-profile-insulin-to-carbs-ratio)=

## Insuliini-hiilihydraattisuhde (ICR)

### Kuvaus

**ICR** kertoo, kuinka monta grammaa hiilihydraatteja yksi insuliiniyksikkö kattaa.

Jotkut käyttävät lyhenteen **ICR** sijaan lyhennettä **I:C** tai puhuvat hiilihydraattisuhteesta: **CR**.

Esimerkiksi insuliini-hiilihydraattisuhde 1:10 tarkoittaa, että otat 1 U insuliinia jokaista syömääsi 10 grammaa hiilihydraatteja kohden. Ateria, jossa on 25 g hiilihydraatteja, vaatisi 2,5 U insuliinia.

Jos **ICR**:si on heikompi (suurempi arvo), esimerkiksi 1:20, tarvitset vain 0,5 U insuliinia kattamaan 10 g hiilihydraatteja. Ateria, jossa on 25 g hiilihydraatteja, vaatisi 25/20 = 1,25 U insuliinia.

On tavallista, että **ICR** on eri vuorokaudenaikoina erilainen hormonitasojen ja liikunnan vuoksi. Monella on matalin/vahvin **ICR** aamiaisen aikaan, koska he ovat silloin yleensä insuliiniresistentimpiä. Esimerkiksi yhden aikuisen käyttäjän **ICR** voisi olla 1:8 aamiaisella, 1:10 lounaalla ja 1:10 päivällisellä. Nämä mallit eivät kuitenkaan ole yleispäteviä: jotkut ovat insuliiniresistentimpiä päivällisaikaan ja tarvitsevat silloin vahvemman/pienemmän **ICR**:n.

> **HUOMAUTUS:**
> 
> Joissakin Euroopan maissa käytettiin leipäyksiköitä (bread units) määrittämään, kuinka paljon insuliinia ruokaan tarvitaan. Alussa 1 leipäyksikkö vastasi 12 g hiilihydraatteja, myöhemmin osa siirtyi 10 g:aan hiilihydraatteja.
> 
> Tässä mallissa hiilihydraattien määrä oli kiinteä ja insuliinin määrä vaihteli. (”Kuinka paljon insuliinia tarvitaan yhden leipäyksikön kattamiseen?”)
> 
> Kun käytetään **ICR**:ää, insuliinin määrä on kiinteä ja hiilihydraattien määrä vaihtelee. (”Kuinka monta grammaa hiilihydraatteja yksi insuliiniyksikkö kattaa?”)
> 
> Esimerkki:
> 
> Leipäyksikkökerroin (BU = 12 g hiilihydraatteja): 2,4 U/BU -> Tarvitset 2,4 yksikköä insuliinia, kun syöt yhden leipäyksikön.
> 
> Vastaava **ICR**: 12g / 2,4 U = 5,0 g/U -> Yksi insuliiniyksikkö kattaa 5,0 g hiilihydraatteja.
> 
> BU-kerroin 2,4 U / 12g   ===>   IC = 12g / 2,4 U = 5,0 g/U
> 
> Muuntotaulukoita on saatavilla verkossa, esim. [täällä](https://www.mylife-diabetescare.com/files/media/03_Documents/11_Software/FAS/SOF_FAS_App_KI-Verha%CC%88ltnis_MSTR-DE-AT-CH.pdf).

### Vaikutus

**Matalampi / vahvempi ICR** tarkoittaa vähemmän ruokaa yksikköä kohden, eli saat enemmän insuliinia samaan hiilihydraattimäärään. Tätä voidaan kutsua myös ”aggressiivisemmaksi”. Jos IC:si on liian vahva, saat liikaa insuliinia, mikä voi johtaa **mataliin verensokereihin**.

**Korkeampi / heikompi ICR** = enemmän ruokaa yksikköä kohden, eli saat vähemmän insuliinia samaan hiilihydraattimäärään. Tätä voidaan kutsua myös ”vähemmän aggressiiviseksi”. Jos IC:si on liian heikko, saat vähemmän insuliinia kuin tarvitset, mikä voi johtaa **korkeisiin verensokereihin**.

### Näin asetat sen

**Alla olevassa kuvassa** on esimerkki erään käyttäjän **ICR**:stä ja siitä, miten se voidaan asettaa **AAPS-profiilissa**. Kun syötät näitä arvoja, syötät suhteen jälkimmäisen osan. Insuliini-hiilihydraattisuhde 1:3,5 syötetään siis pelkästään muodossa ”3,5”.

![Profiilin ICR](../images/v4/Profiles/Profile_ICR.png)

Jos **verensokerisi** on aterian sulamisen jälkeen ja **IOB**:n palattua nollaan korkeampi kuin ennen ateriaa, **ICR**:si on todennäköisesti liian heikko (_eli_ luku on liian suuri, ja sitä pitää pienentää vähitellen). Vastaavasti, jos **verensokerisi** on matalampi kuin ennen ateriaa, **ICR** on liian vahva (_eli_ luku on liian pieni, ja sitä pitää suurentaa vähitellen).

Jos basaalitasosi ovat oikein, voit testata tarkistamalla, että **IOB** on nolla ja että olet tavoitealueella, syömällä tarkasti tunnetun määrän hiilihydraatteja ja ottamalla arvioidun määrän insuliinia nykyisen insuliini-hiilihydraattisuhteen perusteella. Paras on syödä ruokaa, jota tavallisesti syöt siihen aikaan päivästä, ja laskea sen hiilihydraatit tarkasti.

## Yleisiä kysymyksiä profiilista

```{contents} Common questions related to the Profile
:depth: 1
:local: true
```

### Miksi on tärkeää, että profiili on oikein

**Miksi minun pitäisi yrittää saada profiilini asetukset oikeiksi? Eikö loop voi vain hoitaa sen?**

Hybridi closed loop -järjestelmä _voi_ yrittää säätää insuliinin annostelua, jotta virheellisten **profiilin** arvojen aiheuttama huono glukoositasapaino jäisi mahdollisimman vähäiseksi. Se voi tehdä tämän esimerkiksi pidättämällä insuliinin annostelua, jos verensokerisi on laskemassa hypoglykemiaan. Saavutat kuitenkin paljon paremman glukoositasapainon, jos **profiilisi** asetukset ovat jo valmiiksi mahdollisimman lähellä sitä, mitä elimistösi tarvitsee. Tämä on yksi syy siihen, että **AAPS** käyttää vaiheittaisia tehtäviä siirryttäessä open loop -pumppuhoidosta kohti hybrid closed loop -järjestelmää. Lisäksi tulee tilanteita, joissa sinun on avattava loop (sensorin lämpenemisvaihe, sensorivirhe _jne._), joskus keskellä yötä, ja silloin haluat, että asetuksesi ovat oikein.

Jos aloitat **AAPS**:n käytön toisen open loop- tai closed loop -pumppujärjestelmän jälkeen, sinulla on jo melko hyvä käsitys siitä, mitä arvoja käyttää basaalitasoille (**BR**), insuliiniherkkyyksille (**ISF**) ja insuliini-hiilihydraattisuhteille (**ICR**).

Jos siirryt pistoshoidosta (MDI) **AAPS**:iin, on hyvä ensin perehtyä siihen, miten siirrytään pistoshoidosta pumppuhoitoon, ja suunnitella ja toteuttaa siirtymä huolellisesti yhdessä diabetestiimisi kanssa. John Walshin ja Ruth Robertsin kirja [”Pumping insulin”](https://amzn.eu/d/iaCsFa2) ja Gary Scheinerin kirja [”Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) ovat erittäin hyödyllisiä.

### Mikä aiheuttaa korkeita aterianjälkeisiä piikkejä closed loop -käytössä?
Tarkista ensin basaalitasosi ja tee basaalitestaus ilman hiilihydraatteja. Jos se on oikein ja **verensokerisi** laskee tavoitteeseen hiilihydraattien imeydyttyä kokonaan, kokeile asettaa **AAPS**:ssä ”Ateria pian” -tilapäinen tavoite jonkin aikaa ennen ateriaa tai mieti endokrinologisi kanssa sopivaa aikaa ottaa bolus ennen ateriaa (ennakkobolus). <br/> Jos **verensokerisi** on liian korkea aterian jälkeen ja yhä liian korkea hiilihydraattien imeydyttyä kokonaan, harkitse endokrinologisi kanssa **ICR**:n pienentämistä. Jos **verensokerisi** on liian korkea, kun **COB**:ia on jäljellä, ja liian matala hiilihydraattien imeydyttyä kokonaan, mieti endokrinologisi kanssa **ICR**:n suurentamista ja sopivaa aikaa ottaa bolus ennen ateriaa (ennakkobolus).

### Verensokerini on jumissa korkealla, eikä loop laske sitä
Mahdollisia syitä siihen, ettei **AAPS** anna tarpeeksi insuliinia:
* **ISF** ei ole tarpeeksi vahva
* Basaalitaso ei ehkä ole tarpeeksi vahva
* Jokin turva-asetus voi rajoittaa, kuten **maxIOB**. Tai **SMB** ei asetuksistasi riippuen ole tällä hetkellä käytössä.
* On asetettu automaatio, joka on ohittanut **AAPS**:n.

Katso myös [Profiilin hienosäätöopas](../GettingHelp/ProfileTuning.md).

### Minulla on negatiivinen IOB – onko se ongelma?
Negatiivinen **IOB** tarkoittaa, että elimistössäsi olevan insuliinin kokonaismäärä (basaali + bolus) on pienempi kuin basaali. Sen vuoksi **AAPS** antaa lisää insuliinia heti, kun **verensokeri** alkaa nousta, koska se katsoo, että insuliinia puuttuu. Tämä voi johtaa myöhemmin **matalaan verensokeriin**.

Tässä on joitakin syitä negatiiviseen IOB:hen ja mitä voit tehdä:
* liian vahva basaali: säädä **profiiliasi**
* liian suuri bolus edellisellä aterialla: säädä **profiiliasi** tai tarkista, otatko boluksen oikeaan aikaan.
* Insuliinityypillesi asetettu DIA on liian lyhyt, jolloin insuliinia kasautuu (insulin stacking): säädä sitä kohdassa [Hallinta → Insuliiniasetukset](#Config-Builder-insulin-dia)
* liikunta: harkitse ensi kerralla matalamman [profiilin prosenttiosuuden](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) käyttöä liikunnan aikana, koska herkkyytesi kasvaa.

## Profiiliesi hallinta

```{contents} Operations that you can perform on your **Profiles** in **AAPS**
:depth: 1
:local: true
```
(your-aaps-profile-create-and-edit-profiles)=
### Profiilien luominen ja muokkaaminen

**AAPS** v4:ssä profiilisi löytyvät **Hallinta**-näkymästä (alanavigointi) → **Profiili**. Ne näkyvät pyyhkäistävinä kortteina, joiden alla on toimintopalkki (**➕ Lisää**, **✏️ Muokkaa**, **⧉ Kloonaa**, **🗑️ Poista**, **▶ Aktivoi**). Profiilin hallinnasta ja aktivoinnista kerrotaan kohdassa [Profiilien hallinta ja aktivointi](#ProfileSwitch-manage-v4). Siirrytkö **AAPS** v3:sta, jossa profiileilla oli oma välilehti? Katso [Mitä AAPS v4:ssä muuttui](#v4changes-manage).

**✏️ Muokkaa** -painikkeen napautus avaa editorin. Aseta profiilin **nimi** ja **yksiköt** ja täytä sitten neljä aikataulua välilehdillä:

- **IC** – insuliini-hiilihydraattisuhde (g/U)
- **ISF** – insuliiniherkkyys
- **BAS** – basaalitasot
- **TAV** – tavoitealue

![Profiilieditori – välilehdet IC / ISF / BAS / TARG](../images/setup-wizard/Wizard-Profile-IC.png)

Jokainen aikataulu on luettelo **aikajaksoista** (time blocks): lisää jakso, aseta sen alkamisaika ja arvo ja napauta sitten **Tallenna**.

Jos muutat **profiiliasi**, varmista, että muokkaat oikeaa **profiilia**: käytössä olevan profiilin kortissa on merkintä **AKTIIVINEN**, mutta näytöllä valittuna oleva kortti voi olla jokin toinen.

(your-aaps-profile-profile-from-scratch-for-a-kid)=
### Profiilin luominen alusta lapselle

[Profiiliapuri](#aaps-screens-profile-helper) (valikko ☰ → **Profiiliapuri**) voi auttaa sinua luomaan profiilin lapselle (enintään 18-vuotiaalle).

**Tärkeä huomautus:**

**Profiiliapuri on tarkoitettu auttamaan sinua löytämään lapsellesi aloitusprofiilin. Vaikka se perustuu kahden eri sairaalan aineistoihin, keskustele aina hoitotiimisi kanssa ennen uuden profiilin käyttöönottoa!**

Profiiliapuri tarjoaa kahden eri sairaalan lapsiaineistot, joiden avulla löydät aloitusprofiilin enintään 18-vuotiaalle lapsellesi.

![Profiiliapuri, lapset 1](../images/v4/Profiles/ProfileHelperKids1.png)

1. Varmista, että olet **Profiili 1** -välilehdellä.
2. Varmista, että **Profiilin tyyppi** -kohdassa on valittuna ”Oletusprofiili”.
3. Säädä oletusprofiilia (perustuu sairaalan aineistoon) syöttämällä lapsen ikä ja joko TDD yhteensä **tai** paino.
4. Vaihda **Profiili 2** -välilehdelle.
5. Paina **Profiilin tyyppi** ja valitse ”DPV-oletusprofiili”.
6. Säädä DPV-oletusprofiilia (perustuu toisen sairaalan aineistoon) syöttämällä lapsen ikä, TDD Total ja basaalin prosenttiosuus. Huomaa, että DPV-aineisto antaa vain **basaalitasot**, joten IC ja ISF näkyvät tässä profiilissa nollana.
7. Avaa **Vertailu**-välilehti. Näytölle tulee kahden säädetyn profiilin vertailu (katso kuvakaappaus alla).
8. Jos haluat alkaa hienosäätää profiiliasi jonkin näistä ehdotuksista pohjalta, käytä vertailun alareunassa olevaa **Kloonaa**-painiketta.

![Profiiliapuri, lapset 2](../images/v4/Profiles/ProfileHelperKids2.png)

### Profiilin vaihtaminen

Katso [Profiilin vaihto ja profiilin prosenttiosuus](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).

(your-aaps-profile-clone-profile-switch)=
### Profiilin vaihdon kloonaaminen uudeksi profiiliksi

![Profiilin vaihto](../images/Maintenance/TreatmentsView4.png)

[Hoitohistoria](#aaps-screens-treatments)-näkymässä näkyvät kaikki aiemmat **profiilin vaihdot**. **Profiilin vaihto** -välilehdellä voit käyttää aiempaa **profiilin vaihtoa** pohjana uudelle **profiilille**. Tällöin ajansiirto ja prosenttiosuus sisällytetään uuteen paikalliseen profiiliin. Käytä rivillä **2** näkyvää **Kloonaa**-painiketta.

Nyt voit siirtyä [Profiili-näkymään](#your-aaps-profile-create-and-edit-profiles) (**Hallinta → Profiili**) ja muokata juuri luotua profiilia.

(YourAapsProfile_Profile-backup)=
### Profiilin varmuuskopio

**Profiilisi** ovat loop-järjestelmäsi keskeinen asetus. Ne ovat erittäin tärkeitä, etkä todellakaan halua menettää niitä.

* **Profiilisi** tallennetaan **AAPS**:n tietokantaan.
* Kun **NSClientV3** on otettu käyttöön (katso [Synkronointi](#SetupWizard-synchronization-with-the-reporting-server-and-more)), **profiilisi** lähetetään myös Nightscoutiin automaattisesti.
* Ne ovat myös osa [vietyjä asetuksia](../Maintenance/ExportImportSettings.md). Säilytä siis varmuuskopio turvallisessa paikassa.

### Profiilien muokkaaminen Nightscoutista

Jos asetus on käytössä, suoraan Nightscoutissa tehdyt **profiilin** muutokset voidaan vastaanottaa **AAPS**:ään. Asetuksen nimi on ”**Vastaanota profiilivarasto NS:stä**”, ja se kuuluu **Tietojen vastaanotto Nightscoutista** -asetuksiin (tietojen vastaanotto Nightscoutista on oletuksena pois päältä, katso [ohjatun käyttöönoton Client-ohjaus -vaihe](../SettingUpAaps/SetupWizard.md)). Löydät asetuksen nopeasti päänäkymän **hakupalkilla** (search bar). Kun client-ohjaus on käytössä, asetus on piilotettu eikä **AAPS** ota vastaan profiilin muutoksia Nightscoutista ([kovennettu tila](#client-master-control-hardened-mode)). Muokkaa profiilia sen sijaan yhdistetyllä client-laitteella tai lataa se kerran **Täysi synkronointi** -toiminnolla.

Tästä voi olla apua, kun aiot tehdä suuria muutoksia laajempaan **profiiliin**. Ne on helpompi syöttää verkkokäyttöliittymän kautta, _esim._ kun kopioit tietoja käsin laskentataulukosta.

Tätä varten on kuitenkin tärkeää kloonata Nightscout-editorissa koko **tietue** (database record), joka sisältää useita profiileja (sininen nuoli alla olevassa kuvakaappauksessa). Uusissa tietueissa on silloin nykyinen päivämäärä. Tallennuksen jälkeen muutetun tai uuden **profiilin** voi aktivoida **AAPS**:ssä tavallisella [profiilin vaihdolla](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).

![Tietueiden kloonaus](../images/v4/Profiles/Nightscout_Profile_Editor.PNG)

(your-aaps-profile-compare-profiles)=
### Kahden profiilin vertailu

Voit myös käyttää [Profiiliapuria](#aaps-screens-profile-helper) (valikko ☰ → **Profiiliapuri**) kahden eri profiilin tai profiilin vaihdon vertailuun (profiilin vaihto = jonkin profiilisi prosenttiosuus, jota on aiemmin käytetty [profiilin vaihdossa](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)).

![Profiiliapuri 1](../images/v4/Profiles/ProfileHelper1.png)

1. Varmista, että olet **Profiili 1** -välilehdellä.
2. Valitse **Profiilin tyyppi** -kohdassa ”Käytettävissä oleva profiili”, niin voit valita kaikista tallennetuista **profiileista**.
3. Valitse **profiili**, josta haluat vertailla.
4. Vaihda **Profiili 2** -välilehdelle.
5. Valitse **Profiilin tyyppi** -kohdassa ”Profiilin vaihto”, niin voit valita kaikkien **profiilin vaihtojesi** historiasta.
6. Valitse **profiilin vaihto**, johon haluat verrata.
7. Avaa **Vertailu**-välilehti. Näytölle tulee kahden profiilin vertailu (katso kuvakaappaus alla).

![Profiiliapuri 2](../images/v4/Profiles/ProfileHelper2.png)
