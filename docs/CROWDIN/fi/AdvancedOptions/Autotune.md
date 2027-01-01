(how-to-use-autotune-plugin)=

# Autotune

Autotune-lisäosa on OpenAPS:n autotune-algoritmin toteutus AAPS:ssä. Se analysoi viimeaikaisen AAPS-historiasi ja ehdottaa muutoksia basaalitasoihisi, ISF-arvoosi ja hiilihydraattisuhteeseesi.

Autotune-lisäosa on ollut saatavilla AAPS-versiosta [3.4](#version3400) alkaen, mutta se on oletuksena piilotettu.

(autotune-how-autotune-calculates-adjustments)=
## Miten Autotune laskee muutokset

Autotune käy läpi viimeaikaisen AAPS-historiasi – CGM-lukemat, bolukset, hiilihydraatit ja tilapäiset basaalit – ja selvittää, missä **profiilisi** (basaalitasot, ISF, hiilihydraattisuhde) ei aivan vastaa sitä, mitä verensokerillesi todella tapahtui.

Jokaisen 5 minuutin datapisteen kohdalla se vertaa **verensokerin todellista muutosta** profiilisi ennustamaan muutokseen ja lajittelee syntyneen poikkeaman yhteen kolmesta ryhmästä:

* poikkeamat, jotka tapahtuivat ilman aktiivisia hiilihydraatteja ja ilman insuliinin vaikutusta (käytetään **basaalitasojen** hienosäätöön tunti kerrallaan),
* poikkeamat, jotka tapahtuivat boluksen/korjauksen jälkeen ilman hiilihydraatteja (käytetään **ISF**:n hienosäätöön), tai
* poikkeamat, jotka tapahtuivat hiilihydraattien imeytyessä (käytetään **hiilihydraattisuhteen** hienosäätöön).

Sen jälkeen se tarkastelee kunkin ryhmän poikkeamien mallia (käyttäen persentiilejä pelkän keskiarvon sijaan, jotta muutama kohinainen datapiste ei vääristä tulosta) ja ehdottaa uutta arvoa kyseiselle tunnille/parametrille.

Jotta yksittäinen ajo ei korjaisi liikaa, jokainen Autotune-ajo siirtää arvoa vain osan matkasta kohti sitä, mitä data ehdottaa: enintään 10 % ISF:lle ja hiilihydraattisuhteelle ja enintään 20 % kullekin basaalisegmentille. Kokonaismuutosta rajoittavat lisäksi asetukset **Max autosens ratio** / **Min autosens ratio** (katso alempaa kohta [Muut asetukset](#autotune-other-settings)) – samat rajat, jotka rajoittavat Autosensia. Siksi Autotune on tarkoitettu ajettavaksi toistuvasti (päivä päivältä tai öisin) eikä sen tulokseen pidä luottaa yhden ajon jälkeen: tulosten pitäisi lähestyä vähitellen oikeaa arvoa, ja suuri hyppy yhdessä ajossa on merkki siitä, että tietosi kannattaa tarkistaa (puuttuvat hiilihydraatit, huono sensoripäivä _jne._) sen sijaan, että luottaisit tulokseen sokeasti.

Autotunen voi ajaa kolmella tavalla: käsin kertaluonteisesti lisäosassa (kuten alla kuvataan), automaattisesti joka yö [automaatiosäännöllä](#autotune-run-autotune-with-an-automation-rule) tai – kokonaan AAPS:n ulkopuolella – erillisenä komentorivityökaluna vietyjen tietojen pohjalta. Joissakin yhteisön oppaissa kuvataan näin sen käyttöä ilman puhelinta, jossa AAPS on käynnissä.

*Taustalla olevan oref0-algoritmin tarkat matemaattiset yksityiskohdat löydät [OpenAPS:n Autotune-dokumentaatiosta](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autotune.html).*

## Autotune-lisäosan tuominen näkyviin

Luo tyhjä tiedosto nimeltä `enable_autotune` puhelimesi [AAPS-hakemiston](#preferences-maintenance-settings) alikansioon `extra`.

***HUOMAA: Tarkista AAPS:n asetuksista, missä AAPS-hakemistosi on, ja että laitoit tiedoston oikeaan hakemistoon. Useat käyttäjät ovat laittaneet tiedoston väärään kansioon.***

![Ota Autotune käyttöön](../images/Autotune/Autotune_0.png)

Käynnistä **AAPS** uudelleen. Avaa sitten **valikko** (☰), valitse **Kokoonpano**, sitten **Yleiset**-luokka ja valitse **Autotune**. Kortissa näkyvät sen jälkeen **Asetukset** ja **Avaa lisäosa**:

![Autotune valittuna kohdassa Kokoonpano > Yleiset](../images/v4/Configuration/configuration_general_autotune.png)

## Autotunen käyttöliittymä

Avaa Autotune-näkymä napauttamalla **Autotune**-kortin **Avaa lisäosa**:

![Autotune-näkymä, jossa ovat profiili, datapäivien määrä ja varoitus valitusta profiilista](../images/Autotune/Autotune_1b.png)

- Voit valita Profiili-pudotusvalikosta syöteprofiilin, jota haluat hienosäätää (oletuksena valittuna on nykyinen aktiivinen profiilisi)
  - Huomautus: aina kun valitset uuden profiilin, aiemmat tulokset poistetaan ja **Tietojen päivien määrä** palautetaan oletusarvoonsa
- Kohdassa **Tietojen päivien määrä** (vanhemmissa versioissa **Tune days**) valitaan, montako päivää laskennassa käytetään profiilisi hienosäätöön. Pienin arvo on 1 päivä ja suurin 30 päivää. Luku ei saa olla liian pieni, jotta iteratiiviset tulokset ovat oikeita ja tasaisia (yli 7 päivää kutakin laskentaa kohden)
  - Huomautus: aina kun muutat **Tietojen päivien määrä** -arvoa, aiemmat tulokset poistetaan
- ”Viimeisin ajo” on linkki, joka palauttaa viimeisimmän kelvollisen laskentasi. Jos et ole käynnistänyt Autotunea kuluvana päivänä tai jos aiemmat tulokset poistettiin yllä olevan laskentaparametrin muutoksen vuoksi, voit palauttaa viimeisimmän onnistuneen ajon parametrit ja tulokset.
- Varoitus näyttää esimerkiksi tietoja valitusta profiilista (jos sinulla on useita IC-arvoja tai useita ISF-arvoja)
  - Huomautus: Autotune-laskenta toimii vain yhdellä IC-arvolla ja yhdellä ISF-arvolla. Tällä hetkellä ei ole olemassa Autotune-algoritmia, joka hienosäätäisi vuorokausivaihtelevaa IC- tai ISF-arvoa. Jos syöteprofiilissasi on useita arvoja, näet varoitusosiossa keskiarvon, jota käytetään profiilisi hienosäätöön.
- Tarkista lähtöprofiili -painike avaa Profile Viewer -näkymän, jossa voit nopeasti tarkistaa profiilisi (yksiköt, IC, ISF, basaali ja tavoite)
  - Huomautus: Autotune hienosäätää vain IC-arvosi (yksi arvo), ISF-arvosi (yksi arvo) ja basaalin (vuorokausivaihtelun kanssa). Yksiköt ja tavoite pysyvät tulosprofiilissa ennallaan.

- ”Suorita Autotune” käynnistää Autotune-laskennan valitulla profiililla ja valitulla datapäivien määrällä
  - Huomautus: Autotune-laskenta voi kestää kauan. Kun laskenta on käynnistetty, voit siirtyä toiseen näkymään (aloitusnäyttö, ...) ja palata myöhemmin Autotune-lisäosaan katsomaan tuloksia

  ![Autotune-ajon käynnistys](../images/Autotune/Autotune_2b.png)

- Ajon aikana näet alla välitulokset

  - Huomautus: Ajon aikana asetukset on lukittu, joten et voi enää vaihtaa valittua syöteprofiilia tai päivien määrää. Sinun on odotettava nykyisen laskennan päättymistä, jos haluat käynnistää uuden ajon muilla parametreilla.

  ![Autotune ajon aikana](../images/Autotune/Autotune_3b.png)

- Kun Autotune-laskenta on valmis, näet tuloksen (hienosäädetty profiili ”Säädetty”) ja sen alla neljä painiketta.

  ![Autotunen tulos](../images/Autotune/Autotune_4b.png)

- On tärkeää verrata aina syöteprofiilia (sarake ”Profiili”), tulosprofiilia (sarake ”Säädetty”) ja kunkin arvon muutosprosenttia (sarake ”%”).

- Basaalitasoille näet myös puuttuvien päivien määrän (sarake ”Puuttuu”). Puuttuvia päiviä syntyy, kun Autotunella ei ole tarpeeksi ”Basaali”-luokiteltua dataa basaalitason hienosäätöön kyseiselle jaksolle (esimerkiksi jokaisen aterian jälkeen, kun hiilihydraatit imeytyvät). Tämän luvun pitäisi olla mahdollisimman pieni, erityisesti silloin, kun basaali on tärkeä (esimerkiksi yöllä tai iltapäivän lopulla)

- ”Vertaa profiileja” -painike avaa profiilien vertailunäkymän. Syöteprofiili on sininen ja tulosprofiili (nimeltään ”Säädetty”) punainen.

  - Huomautus: alla olevassa esimerkissä syöteprofiilin IC- ja ISF-arvoissa on vuorokausivaihtelua, mutta laskettu tulosprofiili sisältää vain yhden arvon. Jos tarvitset vuorokausivaihtelevan tulosprofiilin, katso alempaa kohta [Vuorokausivaihteleva IC- tai ISF-profiili](#autotune-circadian-ic-or-isf-profile).

  ![Autotune: profiilien vertailu](../images/Autotune/Autotune_5.png)

- Jos luotat tuloksiin (syöte- ja tulosprofiilin välinen muutosprosentti on pieni), voit napsauttaa ”Aktivoi profiili” -painiketta ja vahvistaa napsauttamalla OK.

  - ”Aktivoi profiili” luo automaattisesti profiililistaasi (**Hallinta → Profiili**) uuden profiilin ”Säädetty”.
  - Jos kohdassa **Hallinta → Profiili** on jo profiili nimeltä ”Säädetty”, tämä profiili päivitetään lasketulla Autotune-profiililla ennen aktivointia

  ![Autotune: profiilin aktivointi](../images/Autotune/Autotune_6.png)

- Jos mielestäsi ”Säädetty”-profiilia on säädettävä (esimerkiksi jos jotkin muutokset ovat mielestäsi liian suuria), voit napsauttaa ”Kopioi paikalliseksi profiiliksi” -painiketta

  - Kohtaan **Hallinta → Profiili** luodaan uusi profiili, jonka nimessä on etuliite ”Säädetty” sekä ajon päivämäärä ja kellonaika

  ![Autotune: kopiointi paikalliseen profiiliin](../images/Autotune/Autotune_7.png)

- Voit sen jälkeen muokata ”Säädetty”-profiilia: avaa **Hallinta** > **Profiili**, pyyhkäise korttiin, jonka nimi on ”Säädetty” ja ajon päivämäärä ja kellonaika, ja napauta **Muokkaa**-painiketta (kynä)

  - profiilin arvot pyöristetään käyttöliittymässä pumppusi ominaisuuksien mukaan

  ![Autotune: paikallisen profiilin päivitys](../images/Autotune/Autotune_8.png)

- Jos haluat korvata syöteprofiilisi Autotunen tuloksella, napsauta ”Päivitä lähtöprofiili” -painiketta ja vahvista ponnahdusikkuna valitsemalla OK

  - Huomautus: jos napsautat ”Aktivoi profiili” ”Päivitä lähtöprofiili” -toiminnon jälkeen, aktivoit päivitetyn profiilisi etkä oletusarvoista ”Säädetty”-profiilia.

  ![Autotune: syöteprofiilin päivitys](../images/Autotune/Autotune_9.png)

- Jos olet päivittänyt syöteprofiilisi, ”Päivitä lähtöprofiili” -painikkeen tilalle tulee ”Palauta lähtöprofiili” -painike (katso kuvakaappaus alla). Näin näet heti, sisältääkö nykyinen syöteprofiilisi kohdassa **Hallinta → Profiili** jo viimeisimmän ajon tuloksen vai ei. Tällä painikkeella voit myös palauttaa syöteprofiilisi ilman Autotunen tulosta

  ![Autotune: syöteprofiilin päivitys](../images/Autotune/Autotune_10.png)



## Autotunen asetukset

(autotune-plugin-settings)=

### Autotune-lisäosan asetukset

  ![Autotunen asetukset AAPS 4:ssä](../images/preferences/settings_autotune.png)

```{admonition} Only DEV
:class: note
**Vaihda profiili automaattisesti** -toiminto on käytettävissä vain Dev/Engineering-tilassa.
```

- **Vaihda profiili automaattisesti** (oletuksena pois): katso alempaa kohta [Autotunen ajaminen automaatiosäännöllä](#autotune-run-autotune-with-an-automation-rule). Jos kytket tämän asetuksen päälle, syöteprofiili päivitetään automaattisesti ”Säädetty”-profiililla ja se aktivoidaan.
  - **Ole varovainen: sinun on varmistettava ja tarkistettava useiden seuraavien päivien ajan, että ”Säädetty”-profiilin päivitys ja aktivointi ilman muutoksia parantaa looppiasi**

- **Luokittele UAM basaaliksi** (oletuksena pois): Tämä asetus on tarkoitettu käyttäjille, jotka käyttävät AAPS:ää syöttämättä lainkaan hiilihydraatteja (Full UAM). Kun asetus ei ole käytössä, UAM-jaksoja ei luokitella basaaliksi.
  - Huomautus: jos päivän aikana on havaittu vähintään tunnin verran hiilihydraattien imeytymistä, kaikki ”UAM”-luokiteltu data luokitellaan basaaliksi tästä asetuksesta riippumatta (käytössä tai ei käytössä)
- **Säätöpäivien oletusmäärä** (oletus 5): Tällä asetuksella voit määrittää oletusarvon. Aina kun valitset Autotune-lisäosassa uuden profiilin, **Tietojen päivien määrä** korvataan tällä oletusarvolla
- **Käytä vuorokausirytmin mukaista IC/ISF:ää** (oletus pois): katso alempaa kohta [Vuorokausivaihteleva IC- tai ISF-profiili](#autotune-circadian-ic-or-isf-profile).

(autotune-other-settings)=
### Muut asetukset

- Autotune rajoittaa muutoksia myös asetuksilla Max autosens ratio ja Min autosens ratio. Näet ja voit säätää näitä arvoja kohdassa [**Asetukset** > **Imeytymisasetukset** > **Lisäasetukset**](../SettingUpAaps/Preferences.md) (**Autosens max** ja **Autosens min**).

  ![Autosens max ja Autosens min imeytymisen lisäasetuksissa](../images/preferences/settings_absorption_advanced.png)



## Lisäominaisuus

(autotune-circadian-ic-or-isf-profile)=

### Vuorokausivaihteleva IC- tai ISF-profiili

- Jos profiilisi IC- ja/tai ISF-arvoissa on suurta vaihtelua ja luotat täysin vuorokausirytmisi ajoitukseen ja vaihteluun, voit ottaa käyttöön asetuksen **Käytä vuorokausirytmin mukaista IC/ISF:ää** (vanhemmissa versioissa ”Apply average result in circadian IC/ISF”)

  - Huomaa, että Autotune-laskenta tehdään aina yhdellä arvolla, eikä Autotune hienosäädä vuorokausivaihtelua. Tämä asetus vain soveltaa IC:lle ja/tai ISF:lle laskettua keskimääräistä muutosta vuorokausivaihteleviin arvoihisi

- Alla olevassa kuvakaappauksessa näkyy ”Säädetty”-profiili, kun Apply average variation on Off (vasemmalla) ja On (oikealla)

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_13.png)



### Tiettyjen viikonpäivien hienosäätö

- Jos napautat **Tietojen päivien määrä** -kentän oikealla puolella olevaa **silmä**-kuvaketta, näet päivien valinnan. Voit määrittää, mitkä viikonpäivät otetaan mukaan Autotune-laskentaan (alla olevassa kuvakaappauksessa on esimerkki ”arkipäivistä”, joissa lauantai ja sunnuntai on jätetty pois Autotune-laskennasta)
  - Jos Autotune-laskentaan otettujen päivien määrä on pienempi kuin **Tietojen päivien määrä**, näet päivävalitsimen oikealla puolella, montako päivää laskentaan otetaan mukaan (alla olevassa esimerkissä 10 päivää)
  - Tämä asetus antaa hyviä tuloksia vain, jos jäljelle jääviä päiviä ei ole liian vähän (esimerkiksi jos hienosäädät viikonloppupäivien profiilia ja valittuina ovat vain sunnuntai ja lauantai, aseta **Tietojen päivien määrä** vähintään arvoon 21 tai 28, jotta Autotune-laskentaan tulee mukaan 6 tai 8 päivää)

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_14b.png)

- Autotune-laskennan aikana näet laskennan edistymisen (alla olevassa esimerkissä ”Osittainen tulos: päivä 1 / 4 säädetty”, lauantai ja sunnuntai pois jätettyinä)

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_15b.png)



(autotune-run-autotune-with-an-automation-rule)=

## Autotunen ajaminen automaatiosäännöllä

```{admonition} Only DEV
:class: note
**Vaihda profiili automaattisesti** -toiminto on käytettävissä vain Dev/Engineering-tilassa.
```

Ensimmäinen vaihe on määrittää Autotunea käyttävälle automaatiosäännölle oikea laukaisin (trigger):

Huomautus: lisätietoa automaatiosäännön määrittämisestä on [täällä](../DailyLifeWithAaps/Automations.md).

- Valitse laukaisimeksi ”Toistuva aika”: aja Autotune vain kerran päivässä. Autotune on suunniteltu ajettavaksi päivittäin (jokaisella uudella ajolla jakso siirtyy päivän eteenpäin, ja profiilin muutosten pitäisi nopeasti olla hyvin pieniä)

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_16.png)

- Alussa on parempi ajaa Autotune päivällä, jotta voit tarkistaa tulokset. Jos haluat ajaa Autotunen yöllä, sinun on valittava laukaisimeen klo 4 tai myöhäisempi aika, jotta kuluva päivä tulee mukaan seuraavaan Autotune-laskentaan.

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_17.png)

- Sen jälkeen voit valita **Suorita Autotune** -toiminnon (ryhmässä **Loop & insuliini**)

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_18.png)

- Sen jälkeen voit säätää ajon toiminnon parametreja. Uudessa toiminnossa **Valitse säädettävä profiili** näyttää paikallisen profiililistasi ensimmäisen profiilin, **Säätöpäivät** -kenttä on tyhjä ja kaikki päivät ovat valittuina. Valitse säädettävä profiili ja syötä päivien määrä kenttään **Säätöpäivät** (1–30).

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_19b.png)

- Jos muutaman päivän jälkeen luotat täysin Autotunen tuloksiin ja muutosprosentti on pieni, voit ottaa [Autotunen asetuksissa](#autotune-plugin-settings) käyttöön asetuksen ”**Vaihda profiili automaattisesti**”, jolloin hienosäädetty profiili päivitetään ja aktivoidaan automaattisesti laskennan jälkeen.

Huomautus: jos haluat hienosäätää automaattisesti profiileja tietyille viikonpäiville (esimerkiksi yhden profiilin ”viikonlopuille” ja toisen ”arkipäiville”), luo jokaiselle profiilille oma sääntö, valitse samat päivät laukaisimessa (Trigger) ja Autotune-toiminnossa (Action). Säätöpäivät-arvon on oltava niin suuri, että hienosäätö tehdään varmasti vähintään 6 tai 8 päivän tiedoilla, ja muista valita laukaisimeen klo 4 jälkeinen aika...

- Alla on esimerkki säännöstä, joka ajetaan jokaisena arkipäivänä (maanantaista perjantaihin) klo 04.00 ja joka säätää profiilia ”Normal” arvolla 14 kentässä **Säätöpäivät**, vain arkipäivät (joten Autotune-laskentaan otetaan mukaan vain 10 päivää).

  ![Autotunen oletusnäkymä](../images/Autotune/Autotune_20b.png)



## Vinkkejä

Autotune käyttää tietokannassasi olevia tietoja. Jos olet juuri asentanut AAPS:n uuteen puhelimeen, sinun on odotettava useita päiviä, ennen kuin voit käynnistää Autotunen niin monella päivällä, että tulokset ovat merkityksellisiä.

Autotune on vain apuväline. On tärkeää tarkistaa säännöllisesti, oletko samaa mieltä lasketusta profiilista. Jos olet epävarma, muuta Autotunen asetuksia (esimerkiksi päivien määrää) tai kopioi tulokset paikalliseen profiiliin ja säädä profiilia ennen sen käyttöä.

Aja Autotunea aina ensin useita päiviä käsin ja tarkista tulokset ennen niiden käyttöönottoa. Vasta kun luotat täysin Autotunen tuloksiin ja kun edellisen ja lasketun profiilin välinen ero on hyvin pieni, aloita automaation käyttö (ei koskaan aiemmin)

- Autotune voi toimia hyvin joillekin käyttäjille ja huonosti toisille, joten **jos et luota Autotunen tulokseen, älä käytä sitä**

On myös tärkeää analysoida Autotunen tuloksia, jotta ymmärrät (tai yrität ymmärtää), miksi Autotune ehdottaa näitä muutoksia

- profiilisi kokonaisvoimakkuus voi kasvaa tai pienentyä (esimerkiksi basaalin kokonaismäärä kasvaa ja samalla ISF- ja IC-arvot pienenevät). siihen voi liittyä useita peräkkäisiä päiviä, joina autosens-korjaus on yli 100 % (tarvitaan voimakkaampaa annostelua) tai alle 100 % (olet herkempi)
- Joskus Autotune ehdottaa erilaista tasapainoa basaalitasojen ja IC/ISF-arvojen välille (esim. pienempi basaali ja voimakkaammat IC/ISF-arvot)

Suosittelemme, ettet käytä Autotunea seuraavissa tapauksissa:

- Et syötä kaikkia hiilihydraattejasi
  - Jos et syötä hypoglykemian korjaukseen käytettyjä hiilihydraatteja, Autotune näkee odottamattoman verensokerin nousun ja suurentaa basaalitasojasi 4 tuntia aiemmin. Se voi olla päinvastoin kuin mitä tarvitset hypoglykemian välttämiseksi, erityisesti keskellä yötä. Siksi on tärkeää syöttää kaikki hiilihydraatit, erityisesti hypoglykemian korjaukseen käytetyt.
- Sinulla on päivän aikana paljon jaksoja, joissa on havaittu UAM.
  - Oletko syöttänyt kaikki hiilihydraattisi ja arvioinut ne oikein?
  - Kaikki UAM-jaksot (paitsi jos et syötä päivän aikana lainkaan hiilihydraatteja ja UAM-jaksojen luokittelu basaaliksi on poistettu käytöstä): kaikki UAM-jaksosi luokitellaan basaaliksi, mikä voi suurentaa basaaliasi paljon (paljon enemmän kuin on tarpeen)

- Hiilihydraattiesi imeytyminen on hyvin hidasta: jos suurin osa hiilihydraattien imeytymisestä lasketaan min_5m_carbimpact-parametrilla (näet nämä jaksot pienenä oranssina pisteenä COB-käyrän yläosassa), COB-laskenta voi olla väärä ja johtaa vääriin tuloksiin.
  - Kun urheilet, olet yleensä herkempi eikä verensokerisi nouse paljon, joten liikunnan aikana tai sen jälkeen on tavallista nähdä jaksoja, joissa hiilihydraatit imeytyvät hitaasti. Jos sinulla on kuitenkin liian usein odottamattoman hidasta hiilihydraattien imeytymistä, saatat tarvita profiilin säätöä (suurempi IC-arvo) tai min_5m_carbimpact-arvosi voi olla hieman liian suuri.
- Sinulla on ”todella huonoja päiviä”, esimerkiksi olet ollut jumissa useita tunteja hyperglykemiassa ja tarvinnut valtavan määrän insuliinia päästäksesi takaisin tavoitealueelle, tai sensorin vaihdon jälkeen sinulla on pitkiä jaksoja vääriä verensokeriarvoja. Jos sinulla on viime viikkoina ollut vain yksi tai kaksi ”huonoa päivää”, voit poistaa nämä päivät käsin Autotune-laskennasta ja jälleen **tarkistaa huolellisesti, voitko luottaa tuloksiin**
- Jos muutosprosentti on liian suuri
  - Voit kokeilla suurentaa päivien määrää saadaksesi tasaisempia tuloksia
