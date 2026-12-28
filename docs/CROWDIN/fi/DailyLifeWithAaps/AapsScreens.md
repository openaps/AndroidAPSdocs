# AAPS:n näkymät

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)=

(AapsScreens-the-homescreen)=

## Päänäkymä

![Päänäkymä](../images/main/Home_Homescreen.png)

Tämä on ensimmäinen näkymä, jonka näet avatessasi **AAPS**:n, ja siinä on suurin osa tiedoista, joita tarvitset päivittäin.

### Osio A - Yläpalkki

* Vasemmalla oleva **valikko** (☰) avaa sivuvalikon, jossa ovat muun muassa **Hoitohistoria**, **Historiaselain**, **Tilastot**, **Profiiliapuri**, **Ylläpito**, **Ohjattu käyttöönotto** ja **Kokoonpano**.
* **Hakupalkki** löytää asetukset, valintaikkunat ja dokumentaation — ala vain kirjoittaa (katso [Yleinen haku](../DailyLifeWithAaps/GlobalSearch.md)).
* Oikealla oleva **Asetukset**-kuvake (ratas) avaa kaikki [asetukset](../SettingUpAaps/Preferences.md).

Yläpalkki näkyy, kun **AAPS** käynnistyy. Sitten se piiloutuu, jotta verensokerille ja kuvaajille jää enemmän tilaa:

* **Vedä alas** näytön yläreunasta, niin palkki näkyy taas. **Työnnä ylös**, niin se piiloutuu. Se pysyy näkyvissä, kun haku on auki.
* Kun palkki on piilossa, pieni **valikko**painike (☰) pysyy profiilipainikkeen vasemmalla puolella ja pieni **asetukset**-painike (ratas) sen oikealla puolella. Avaa valikko napauttamalla valikkopainiketta: yläpalkki palaa valikon taakse, joten haku on näkyvissä, kun suljet valikon.
* Valikko avautuu vain valikkopainikkeesta. Pyyhkäisy näytön vasemmasta reunasta ei avaa sitä, joten voit vetää kuvaajaa ajassa taaksepäin avaamatta valikkoa vahingossa.

Kun puhelin on pystyasennossa, verensokerisi, sen vieressä olevat arvot, [AAPSClientin](../RemoteFeatures/AapsClient.md) tilakortti ja [tilavalot](#aaps-screens-status-lights) pysyvät näytön yläosassa. Vain kuvaajat vierivät niiden alla.

Vaaka-asennossa tai pienessä ikkunassa (jaettu näyttö) yläpalkki piiloutuu myös itsestään hetken kuluttua. Saat sen taas näkyviin vetämällä alas sarakkeen yläreunasta.

(aaps-screens-profile--target)=

### Osio B - Tilalohko

Tilalohko on päänäkymän yläosa:

* Yläreunan **profiilipainike** näyttää [käyttötilan](#AapsScreens-loop-status) ja [nykyisen profiilisi](#aaps-screens-current-profile).
* **Verensokeriympyrä** näyttää viimeisimmän verensokerisi, ja käyttötila on piirretty sen vasemman reunan ympärille.
* Verensokerin vieressä **IOB** ja **COB** näkyvät suurina lukuina.
* Niiden alla pienemmät painikkeet näyttävät, mitä loop tekee [insuliinille nyt](#aaps-screens-iob-cob-basal-sens), sekä [tavoitteen](#aaps-screens-target) ja [herkkyyden](#aaps-screens-iob-cob-basal-sens).

Kapealla näytöllä tai suurella järjestelmän fontilla IOB, COB ja painikkeet siirtyvät verensokeriympyrän alle. Painikkeissa näkyy aina koko teksti: jos ne eivät mahdu verensokerin viereen, ne siirtyvät sen alla olevalle riville.

#### Nykyinen verensokeri

CGM:n viimeisin verensokerilukema näkyy vasemmalla suuressa ympyrässä. Sen yhteydessä näkyvät myös ero edelliseen lukemaan (delta) ja lukeman ikä. Kun lukema on liian vanha, verensokeriarvo on yliviivattu.

Arvon ympärillä oleva rengas näyttää trendin: se kohoaa kärjeksi siihen suuntaan, johon verensokeri on menossa. Nopea nousu tai lasku (kaksois- tai kolmoisnuoli) piirretään kahtena viivana.

Kun uusi lukema saapuu, verensokerirenkaan sisällä oleva ohut harmaa rengas täyttyy ylhäältä myötäpäivään sen aikaa, kun **AAPS** laskee. Kun rengas on täynnä, IOB, COB ja ennusteet ovat ajan tasalla tämän lukeman kanssa.

Verensokeriarvon väri kertoo, missä arvo on suhteessa määritettyyn [alueeseen](#Preferences-range-for-visualization).

* vihreä = tavoitealueella
* punainen = tavoitealueen alapuolella
* keltainen = tavoitealueen yläpuolella

![Verensokeriympyrä tavoitealueella, vihreä](../images/main/Home_Delta.png) ![Verensokeriympyrä tavoitealueen yläpuolella, keltainen](../images/main/Home_Delta_high.png) ![Verensokeriympyrä tavoitealueen alapuolella, punainen](../images/main/Home_Delta_low.png)

(loop-status)=

(AapsScreens-loop-status)=

#### Loopin tila

![Loopin tila](../images/main/main_loop_status.png)

Loopin käyttötila näkyy kahdessa paikassa:

* **Verensokeriympyrän ympärillä**: ympyrän vasenta reunaa pitkin kulkee ylöspäin katkoviivasta muodostuva nuoli, jolla on tilan väri. Kun loop ei ole käynnissä (loop keskeytetty, pumppu irrotettu tai loop poistettu käytöstä), nuolen kärjen tilalla on taukomerkki. Kun **AAPS** laskee uuden lukeman jälkeen, nuolta pitkin liikkuu valo.
* **Profiilipainikkeen alussa**: [closed loop](#KeyAapsFeatures-ClosedLoop) -tilassa painikkeessa näkyy vain profiilisi, koska verensokeriympyrä näyttää loopin jo. Kaikissa muissa tiloissa näet tilan nimen, sen jäljellä olevan ajan, jos sellainen on, sekä [tilanteen](../DailyLifeWithAaps/Scenes.md) merkin, jos tilanne käynnisti sen. Keskeytetty loop tai irrotettu pumppu näytetään värillisellä taustalla.

Käyttötilojen värit:

1. Vihreä = [closed loop](#KeyAapsFeatures-ClosedLoop), loop käynnissä
2. Violetti = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Sininen = [open loop](#KeyAapsFeatures-OpenLoop)
4. Punainen = loop poistettu käytöstä (ei toimi pysyvästi)
5. Punainen, jossa taukomerkki = loop keskeytetty (tilapäisesti tauolla, mutta basaali-insuliinia annetaan) - jäljellä oleva aika näkyy profiilipainikkeessa
6. Harmaa, jossa taukomerkki = pumppu irrotettu (tilapäisesti ei lainkaan insuliinin annostelua) - jäljellä oleva aika näkyy profiilipainikkeessa

(aaps-screens-smb-triangle)=

{bdg-info}`AAPS 4.0.2+` Closed loop -tilassa pieni kolmio verensokeriympyrän ympärillä olevan nuolen alapäässä näyttää [SMB:n](#Open-APS-features-super-micro-bolus-smb) tilan. Se on sama kolmio kuin SMB:illä kuvaajassa:

* **täytetty** kolmio: SMB on päällä, ja viimeisin loop-kierros salli sen. Kolmio on täytetty myös silloin, kun loop ei antanut SMB:tä, koska insuliinia ei tarvittu.
* **ääriviivakolmio**: SMB on päällä asetuksissasi, mutta viimeisin loop-kierros ei sallinut sitä
* **ei** kolmiota: SMB on pois, tai algoritmissa ei ole SMB:tä (AMA)

Kolmio näyttää, mitä viimeisin loop-kierros päätti, joten se voi muuttua jokaisella kierroksella. Esimerkkejä siitä, miksi loop-kierros ei salli SMB:tä:

* korkea tilapäinen tavoite, kun [Ota SMB käyttöön korkealla tilapäisellä tavoitteella](#Open-APS-features-enable-smb-with-high-temp-targets) on pois
* mikään **Ota SMB käyttöön** -asetuksista ei päde nyt, esimerkiksi aktiivisia hiilihydraatteja (COB) ei ole ja [Ota SMB aina käyttöön](#Open-APS-features-enable-smb-always) on pois
* glukoosisi on matala, tai ennuste menee liian matalaksi
* glukoosisi nousee hyvin nopeasti, yli 20 % arvostaan 5 minuutissa
* jotakin tehtävää ei ole vielä saavutettu, tai pumppu ei voi antaa SMB:itä

Kolmio on pelkkä ääriviiva myös silloin, kun loop ei ole ollut käynnissä viimeisten 10 minuutin aikana. Pariksi yhdistetty **AAPSClient** ja [Yleisnäkymäkellotaulu](#wearos-overview-watchface) näyttävät saman kolmion kuin pääpuhelin.

Avaa Loop-valintaikkuna napauttamalla **verensokeriympyrää** tai profiilipainikkeen alussa olevaa käyttötilaa. Valintaikkunan sisältö riippuu nykyisestä tilasta:

* Kun loop on **käynnissä** (closed, open tai LGS), voit vaihtaa käyttötilaa (Closed Loop, Low Glucose Suspend, Open Loop tai Poista loop käytöstä), **keskeyttää** loopin tai **irrottaa** pumpun valitsemaksesi ajaksi.
* Kun loop on **poistettu käytöstä**, voit ottaa sen uudelleen käyttöön valitsemalla käyttötilan tai irrottaa pumpun.
* Kun loop on **keskeytetty**, voit **jatkaa** sitä, irrottaa pumpun tai pidentää keskeytystä valitsemalla uuden keston kohdasta **Keskeytä loop**.
* Kun pumppu on **irrotettu**, voit **yhdistää** pumpun uudelleen tai pidentää irrotusta valitsemalla uuden keston kohdasta **Irrota pumppu**.

Kun pidennät keskeytystä tai irrotusta, uusi kesto **alkaa nyt**: se korvaa jäljellä olevan ajan, eikä sitä lisätä siihen. Sinun ei tarvitse ensin jatkaa looppia tai yhdistää pumppua uudelleen.

Valintaikkuna, kun loop on käynnissä closed loop -tilassa:

![Loop-valintaikkuna closed loop -tilassa](../images/loop/loop_dialog_closed_loop.png)

Valintaikkuna, kun loop on keskeytetty: **Jatka** ja kestot keskeytyksen pidentämiseen:

![Loop-valintaikkuna, kun loop on keskeytetty](../images/loop/loop_dialog_suspended.png)

Valintaikkuna, kun pumppu on irrotettu: **Yhdistä pumppu uudelleen** ja kestot irrotuksen pidentämiseen:

![Loop-valintaikkuna, kun pumppu on irrotettu](../images/loop/loop_dialog_disconnected.png)

Valintaikkuna Low Glucose Suspend -tilassa, open loop -tilassa ja silloin, kun loop on poistettu käytöstä, eroaa vain tarjolla olevien käyttötilojen osalta:

![Loop-valintaikkuna Low Glucose Suspend -tilassa](../images/loop/loop_dialog_lgs.png)

![Loop-valintaikkuna open loop -tilassa](../images/loop/loop_dialog_open_loop.png)

![Loop-valintaikkuna, kun loop on poistettu käytöstä](../images/loop/loop_dialog_disabled.png)

Näin päänäkymä näyttää kussakin tilassa. Kuvaajan yläreunan väripalkki muuttuu tilan vaihtumisen hetkellä.

Low Glucose Suspend:

![Päänäkymä Low Glucose Suspend -tilassa](../images/main/main_screen_loop_lgs.png)

Open loop:

![Päänäkymä open loop -tilassa](../images/main/main_screen_loop_open.png)

Loop poistettu käytöstä:

![Päänäkymä, kun loop on poistettu käytöstä](../images/main/main_screen_loop_disabled.png)

Loop keskeytetty — jäljellä oleva aika näkyy profiilipainikkeessa:

![Päänäkymä, kun loop on keskeytetty](../images/main/main_screen_loop_suspended.png)

Pumppu irrotettu — jäljellä oleva aika näkyy profiilipainikkeessa. Hoitopainikkeet pysyvät pikatoimintopalkissa, joten voit edelleen kirjata kynällä annetun insuliinin tai hiilihydraatit:

![Päänäkymä, kun pumppu on irrotettu](../images/main/main_screen_pump_disconnected.png)

Jokainen valinta on vahvistettava.

```{warning}
**Hälytys: pumppu ei hyväksynyt tilapäistä nollabasaalia**

Kun pumppu on irrotettu, **AAPS** pitää pumpussa tilapäisen nollabasaalin ja asettaa sen uudelleen, jos se puuttuu. Jos tämä ei vieläkään onnistu 10 minuutin kuluttua, **AAPS** antaa kiireellisen hälytyksen: *”Pumppu ei hyväksynyt nollabasaalia. Se saattaa yhä antaa basaali-insuliinia. Tarkista pumppu.”* Hälytys toistuu 15 minuutin välein, kunnes tilapäinen nollabasaali on asetettu tai irrotus päättyy. Jos näet sen, tarkista pumppusi: se voi annostella basaali-insuliinia, vaikka **AAPS** näyttää sen irrotettuna.
```

Huomaa: tarjolla olevat tilat riippuvat siitä, miten pitkälle olet edennyt [tehtävissä](../SettingUpAaps/CompletingTheObjectives.md) — Closed Loop ja LGS tulevat käyttöön vasta, kun suoritat niitä.

(aaps-screens-bg-warning-sign)=

#### Verensokerin varoitusmerkki

Jos **AAPS** havaitsee ongelman vastaanottamissaan verensokerilukemissa, päänäkymän alapalkkiin ilmestyy pikakuvake verensokerilähteeseesi (nimetty lähteen mukaan, esimerkiksi **xDrip+ BG**) punaisella varoitusmerkillä. Napauta sitä avataksesi [verensokerilähteen näkymän](#aaps-screens-bg-source).

##### Kaksinkertaiset verensokeritiedot

Punainen varoitusmerkki kehottaa sinua toimimaan heti: saat **kaksinkertaisia verensokeritietoja**, mikä estää loopia toimimasta oikein. **AAPS** ei pysty laskemaan verensokerisi trendiä luotettavasti kaksinkertaisista lukemista, joten se lopettaa korjaukset.

Jos loopisi oli closed loop -tilassa, **AAPS** vaihtaa sen [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) -tilaan: verensokeriympyrän ympärillä oleva nuoli muuttuu violetiksi, ja profiilipainikkeessa näkyy **LGS**.

![Kaksinkertaiset verensokeritiedot: LGS-loop-kuvake ja verensokerilähteen pikakuvake punaisella varoitusmerkillä](../images/bg_warn_red.png)

Napauta verensokeriympyrää: yläreunan **Rajoitukset**-kortti kertoo syyn: ”BgQualityCheck: LGS-tila verensokerilähteen kaksoisarvojen vuoksi”.

![Käyttötilan valintaikkuna: LGS kaksinkertaisten arvojen vuoksi](../images/main/bg_doubled_constraint.png)

```{note}
**Loopisi on Low Glucose Suspend -tilassa**

Loopisi on edelleen käynnissä, mutta vain suojaamassa sinua matalilta verensokereilta: **AAPS** voi yhä pienentää tai keskeyttää basaaliasi, mutta se ei anna lainkaan korjausinsuliinia ennen kuin olet ratkaissut ongelman!
```

Sinun on selvitettävä, miksi saat kaksinkertaisia verensokeriarvoja:

* Onko Dexcom bridge käytössä Nightscout-sivustollasi? Poista bridge käytöstä: avaa Nightscout-palvelusi hallintapaneeli, muokkaa ”enable”-muuttujaa ja poista siitä ”bridge”-osa. (Heroku: [lisätietoja on täällä](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Lähettääkö useampi lähde verensokeriarvojasi Nightscoutiin? **AAPS** lähettää verensokerisi aina, joten älä ota lähetystä käyttöön xDripissä tai muissa sovelluksissa.
* Onko sinulla seuraajia, jotka vastaanottavat verensokeriarvosi mutta lähettävät ne myös uudelleen Nightscout-sivustollesi?

Jos haluat poistaa varoituksen heti ja saada loopin taas korjaamaan, poista kaksinkertaiset merkinnät verensokerilähteen näkymästä: napauta alapalkin pikakuvaketta. Kaksinkertainen lukema on korostettu punaisella. Aloita valinta painamalla lukemaa pitkään, valitse kaksinkertaiset lukemat ja napauta oikeassa yläkulmassa olevaa roskakorikuvaketta.

![Verensokerilähteen näkymä: kaksinkertaiset lukemat valittu poistettaviksi](../images/main/bg_source_delete_duplicates.png)

Jos kaksoisarvoja on kuitenkin paljon, voi olla helpompaa

* [varmuuskopioi asetuksesi](../Maintenance/ExportImportSettings.md),
* nollaa tietokantasi Ylläpito-valikossa ja
* [tuo asetuksesi](../Maintenance/ExportImportSettings.md) takaisin

```{important}
**Vaihda takaisin Closed Loop -tilaan itse**

**AAPS** ei palaa **Closed Loop** -tilaan itsestään, kun kaksinkertaiset arvot on poistettu. Napauta päänäkymän verensokeriympyrää ja valitse uudelleen **Closed Loop**.
```

##### Tasaiset verensokeritiedot

Joidenkin verensokerilähteiden kanssa (Libre 1, AiDEX, Glutec, Medtronic ja lähteet, jotka eivät ilmoita sensorityyppiään) **AAPS** tarkistaa myös lukemat, jotka eivät muutu: jos verensokerisi on muuttunut alle 2 mg/dL (0,1 mmol/L) 45 minuutin aikana, tietoja pidetään virheellisinä. Verensokerilähteen pikakuvakkeessa näkyy silloin punainen tasaisen trendin merkki, ja loop lopettaa korotetun tilapäisen basaalin eikä anna korjausinsuliinia, ennen kuin lukemat taas muuttuvat. Tarkista sensorisi ja sovellus, joka lähettää lukemat.

##### Epäsäännölliset verensokeritiedot

Kun lukemia tulee epäsäännöllisin välein tai osa puuttuu, **AAPS** laskee 5 minuutin arvot uudelleen saatavilla olevista lukemista. Näin käy esimerkiksi sensorin vaihdon jälkeen tai Libre-sensoreilla, joiden ajoitus siirtyy minuutin tai kaksi muutaman tunnin välein. Loop toimii edelleen, eikä sinun tarvitse tehdä mitään. **AAPS** 4 ei enää näytä tästä keltaista varoitusmerkkiä.

(aaps-screens-current-profile)=

#### Nykyinen profiili

Nykyinen profiili näkyy yläreunan profiilipainikkeessa tähtikuvakkeen vieressä.

Napauta profiilin nimeä avataksesi [Profiili-näkymän](#aaps-screens-profile), jossa voit katsoa profiilin tiedot ja [vaihtaa profiilista toiseen](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Kun [tilanne](../DailyLifeWithAaps/Scenes.md) on käynnissä, napautus avaa sen sijaan **Tilanteet**-paneelin, jossa voit muuttaa tilanteen profiilin prosenttiosuutta (katso [Aktiivisen tilanteen muuttaminen](#scenes-change-running)).

Jos haluat **muuttaa profiilin prosenttiosuutta** (ja sen kestoa), napauta profiilin nimeä ja napauta sitten Profiili-näkymän oikeassa alakulmassa olevaa pyöreää **▶** (Aktivoi) -painiketta. **AAPS** 3.x:ssä tämä näkymä avautui painamalla profiilin nimeä pitkään; **AAPS** 4:ssä pitkä painallus ei tee mitään. Vaihe vaiheelta: [Profiilin prosenttiosuuden muuttaminen](#ProfileSwitch-change-percentage).

![Profiili, jossa on aktiivinen profiilin vaihto](../images/main/main_profile_switch.png)

1. Tavallinen näkymä, kun profiili on aktivoitu normaalisti.
2. Profiilin vaihto, jonka prosenttiosuus on 90 % ja jäljellä oleva kesto 9 minuuttia — tähti ja profiilin nimi muuttuvat keltaisiksi, kun tilapäinen profiilin vaihto on käynnissä, ja tummempi sävy täyttää painiketta ajan kuluessa.
3. Profiilin vaihto, jossa on 1 tunnin ajansiirto ja jäljellä oleva kesto 9 minuuttia.

(aaps-screens-target)=

#### Tavoite

![Tilapäisen tavoitteen jäljellä oleva kesto](../images/main/main_temp_target.png)

Nykyinen verensokerin tavoitetaso näkyy tavoitepainikkeessa IOB:n ja COB:n alla.

Avaa **[Tilapäinen tavoite](../DailyLifeWithAaps/TempTargets.md)** -näkymä napauttamalla tavoitepainiketta. Kun [tilanne](../DailyLifeWithAaps/Scenes.md) on käynnissä, napautus avaa sen sijaan **Tilanteet**-paneelin, jossa voit muuttaa tilanteen tavoitetta (katso [Aktiivisen tilanteen muuttaminen](#scenes-change-running)).

1. Tavallinen näkymä: profiilissasi määritetty tavoitealue.
2. Jos tilapäinen tavoite on asetettu, painikkeessa näkyy käytetyn esiasetuksen kuvake omassa värissään ja jäljellä oleva aika minuutteina suluissa.

Painikkeilla ei ole värillistä taustaa. Kun tilapäinen tavoite on käynnissä, sen painikkeessa on haalea palkki. Tummempi sävy täyttää palkkia ajan kuluessa, kuten edistymispalkissa.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Dynaamisen tavoitteen säädön näyttäminen

Kun käytät [SMB-algoritmia](#Config-Builder-aps) ja [Autosens](#Open-APS-features-autosens)-toimintoa, **AAPS** voi säätää tavoitettasi dynaamisesti herkkyyden perusteella.

Ota käyttöön toinen tai molemmat seuraavista asetuksista [OpenAPS SMB -asetuksissa](#Preferences-openaps-smb-settings):

* ”Herkkyys nostaa tavoitetta” ja/tai
* ”Resistenssi laskee tavoitetta”

Jos **AAPS** havaitsee resistenssiä tai herkkyyttä, tavoite muuttuu profiilissa asetetusta, ja näytetyn tavoitteen väri muuttuu säädön merkiksi.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, basaali ja herkkyys

![IOB, COB, basaali ja herkkyys](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: aktiivinen insuliini - elimistössäsi vaikuttavan insuliinin määrä, näytetään suurena lukuna verensokerin vieressä  
    Aktiivisen insuliinin määrä olisi nolla, jos käynnissä olisi vain tavallinen basaalisi eikä aiemmista boluksista olisi jäljellä insuliinia. 
    * IOB voi olla negatiivinen, jos basaalia on äskettäin annosteltu tavallista vähemmän.
    * Napauta IOB:tä nähdäksesi bolus- ja basaali-insuliinin jaon (kuvan ensimmäinen valintaikkuna — tässä negatiivinen IOB jakson jälkeen, jolloin basaalia annettiin vähemmän)
2. **COB**: [aktiiviset hiilihydraatit](../DailyLifeWithAaps/CobCalculation.md) - aiemmin syömäsi hiilihydraatit, jotka eivät ole vielä imeytyneet, näytetään suurena lukuna IOB:n vieressä 
    * Hiilihydraatteja, jotka syötit myöhempään ajankohtaan, ei vielä lasketa COB:hen. Ne näytetään COB-nimen paikalla, esimerkiksi **50 g myöhemmin**.
    * COB-arvon alla oleva teksti **hidas imeytyminen** tarkoittaa, että hiilihydraattisi imeytyivät hitaammin kuin **AAPS** olettaa yli neljänneksen ajan viime tunnista, joten COB voi olla liian suuri. Sääntö on sama kuin [boluslaskurin varoituksessa](#AapsScreens-wrong-cob-detection).
3. **Insuliini nyt** -painike näyttää, mitä loop tekee insuliinille nyt: pieni kuvake, tilapäinen basaali prosenttiosuutena profiilisi basaalista (**100 %**, kun profiilin basaali on käynnissä) ja viimeisimmän loop-kierroksen antama SMB, esimerkiksi **0 % +0,4 U**. Kuvake on pieni IOB-alue, jonka vieressä on nuoli. Kun loop lisää insuliinia (enemmän basaalia tai SMB), alue nousee ja nuoli osoittaa **ylös**. Kun loop vähentää insuliinia (vähemmän basaalia), alue laskee ja nuoli osoittaa **alas**. Jos muutosta ei ole, alue on tasainen ja haalea, ja nuolen tilalla on yhtäsuuruusmerkki.
4. **Herkkyys**-painike näyttää [Autosensin](#Open-APS-features-autosens) tuloksen sanoin: **Resistentti +5 %**, kun insuliini vaikuttaa heikommin kuin profiilisi olettaa (loop käyttää enemmän), **Herkkä −10 %**, kun se vaikuttaa vahvemmin (loop käyttää vähemmän), **Normaali**, kun ero profiiliisi on alle 5 %, ja **Pois**, kun Autosens ei ole käytössä tai sillä ei ole vielä tulosta. Napauta sitä nähdäksesi tiedot (kuvan toinen valintaikkuna): valintaikkunan alussa on selkeä lause, esimerkiksi *Insuliini vaikuttaa noin 5 % heikommin kuin profiilisi olettaa. Loop käyttää noin 5 % enemmän.*, ja sen jälkeen näytetään Autosens-arvo sekä profiilin ISF ja tehollinen ISF. Kun [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) on käytössä, valintaikkuna muistuttaa, että käytettävä ISF muuttuu myös verensokerisi mukaan. Jos loop käyttää eri arvoa kuin viimeisin Autosens-tulos (esimerkiksi koska tilapäinen tavoite muuttaa herkkyyttäsi), valintaikkuna näyttää myös tämän arvon nimellä **Autosens algoritmissa**.

IOB-valintaikkuna, joka avautuu IOB:tä napauttamalla:

![IOB-valintaikkuna, jossa bolusten IOB ja basaalin IOB](../images/main/main_chip_iob.png)

Napauta Insuliini nyt -painiketta nähdäksesi käynnissä olevan tilapäisen basaalitason, sen alkamisajan ja sen, kuinka kauan se on ollut käynnissä:

![Tilapäisen basaalin valintaikkuna](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Hiilihydraattitarve

![Hiilihydraattitarve näkyy COB-arvon yläpuolella](../images/main/main_screen_carbs_required.png)

Hiilihydraattiehdotuksia annetaan, kun algoritmi havaitsee, että tarvitaan hiilihydraatteja. Määrä, esimerkiksi **Tarvitaan 45 g**, näkyy COB-nimen paikalla COB-arvon yläpuolella. Jos syötit myös hiilihydraatteja myöhempään ajankohtaan, näytetään tarvittavat hiilihydraatit, koska niihin on reagoitava nyt.

Näin käy, kun oref-algoritmi arvioi, ettei se pysty estämään matalaa verensokeria nollabasaalilla (tilapäinen basaali 0 %), ja tarvitset hiilihydraatteja korjaamiseen.

Hiilihydraatti-ilmoitukset ovat paljon kehittyneempiä kuin boluslaskurin ilmoitukset. Voit nähdä hiilihydraattiehdotuksen, vaikka boluslaskuri ei näytä puuttuvia hiilihydraatteja.

Hiilihydraattitarpeen ilmoitukset voidaan haluttaessa lähettää Nightscoutiin. Silloin näytetään ja jaetaan tiedote (announcement).

(aaps-screens-status-lights)=

### Osio C - Tilarivi

![Tilarivi](../images/main/main_status_row.png)

Tilarivi antaa visuaalisen varoituksen seuraavista:

* Kanyylin ikä
* Insuliinin ikä (säiliön käyttöpäivät) ja säiliön täyttötaso (yksikköä)
* Sensorin ikä
* Pumpun pariston ikä ja varaustaso (%)

Jos varoitusraja ylittyy, arvot näytetään keltaisina.

Jos kriittinen raja ylittyy, arvot näytetään punaisina.

Ikä näytetään aina lyhyessä muodossa näytön koosta riippumatta: *4h* ensimmäisenä päivänä, *3d4h* myöhemmin.

Raja-arvoja voi muuttaa pienestä **Asetukset**-kuvakkeesta, joka näkyy, kun tilarivi on **laajennettu** (oikealla oleva nuoli) — katso [Status lights](#Preferences-status-lights).

Laajennetun tilapaneelin joidenkin rivien lopussa on myös painike vaihdon kirjaamiseen. Se nollaa vastaavan iän: **Sensori**-rivin **Lisää** kirjaa sensorin asettamisen. Jos pumppusi tukee sitä, **Esitäyttö/täyttö** näkyy **Kanyyli**- (tai **Patch-pumppu**-) ja **Insuliini**-riveillä ja **Lisää** **Pumpun paristo** -rivillä.

![Laajennettu tilapaneeli: ”Esitäyttö/täyttö” Kanyyli- ja Insuliini-riveillä sekä ”Lisää” Sensori- ja Pumpun paristo -riveillä](../images/main/main_status_row_expanded.png)

Käyttämästäsi pumpusta riippuen sinulla ei välttämättä ole kaikkia näitä kuvakkeita.

(screens-sensor-level-battery)=

#### Sensorin varaustaso (akku)

Toimii CGM-järjestelmissä, joissa on erillinen lähetin, kuten MiaoMiao 2. (Teknisesti sensorin on lähetettävä akun varaustason tieto xDripiin.)

Raja-arvot voi asettaa kohdassa [Tilavalot](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Osio D - Pääkuvaaja

![Pääkuvaaja](../images/main/main_graph.png)

Kuvaaja näyttää verensokerisi (VS) sellaisena kuin glukoosisensorisi (CGM) sen mittaa.

Voit muuttaa näkyvää aikaväliä vierittämällä kuvaajaa ja zoomaamalla nipistyseleellä.

Vihreä alue näyttää [näytettävän alueesi](#Preferences-range-for-visualization) ALARAJAN ja YLÄRAJAN välissä. Ruudukko piirretään haaleina pisteinä. Verensokeriarvo, joka on piirretty renkaana eikä täytettynä pisteenä, on arvio, jonka **AAPS** lisäsi täyttämään kahden lukeman välisen aukon. Sen väri kertoo silti, onko arvo matala, tavoitealueella vai korkea.

Kuvaajassa näytetään myös nämä tiedot:

* Basaali: piirretään kuvaajan alareunaan, ALARAJAN alle (katso [Basaalit](#aaps-screens-basals) alla)
* Käsin annetut bolukset: sininen kolmio heti verensokerikäyrän yläpuolella, kärki alaspäin kohti sen hetken lukemaa, ja insuliinimäärä
* Hiilihydraattimerkinnät: oranssi kolmio heti verensokerikäyrän alapuolella, kärki ylöspäin kohti lukemaa, ja hiilihydraattimäärä. Ateria, joka on syötetty boluksen kanssa, näyttää yhdeltä merkiltä, jonka lukema jakaa kahtia.
* Kolmioita on kolmea kokoa (pieni, keskikokoinen, suuri) sen mukaan, miten suuri määrä on verrattuna päivän suurimpaan. Jos sillä hetkellä ei ole verensokerilukemaa (sensorikatko), kolmio piirretään kuvaajan alareunaan.
* Boluksen määrä on kirjoitettu kolmion yläpuolelle ja hiilihydraattien määrä kolmion alapuolelle. Kun merkit ovat liian lähellä toisiaan, jokin määrä voi jäädä pois: paina kuvaajaa pitkään nähdäksesi sen.
* [SMB:t](#Open-APS-features-super-micro-bolus-smb): pienet, vaaleammat siniset kolmiot, jotka seisovat kuvaajan alareunalla ja osoittavat ylös
* Verensokerin mittaukset ja kalibroinnit: piirretään omaan mitattuun arvoonsa. Niissä näkyy arvo ja pisteviiva sensorikäyrään, joten voit verrata niitä
* Profiilissa määritetty tai tilapäisellä tavoitteella muutettu tavoite: vaaleanharmaa vyöhyke
* Profiilin vaihdot: tähtikuvakkeet kuvaajan yläreunassa

VS-kuvaajan yläpuolella oleva ohut kaista näyttää:

* Loopin tila: vaalea väri, kun [käyttötila](#AapsScreens-loop-status) on jokin muu kuin closed loop: sininen = open loop, violetti = LGS, punainen = loop poistettu käytöstä, keltainen = loop keskeytetty, harmaa = pumppu irrotettu, oranssi = superbolus. Näiden muutosten historia on luettelossa [Käyttötila](#AapsScreens-running-mode)
* Tapahtumat, kuten tiedotteet, liikunnan tai muistiinpanot, harmaina kuvakkeina. Kuvakkeet, jotka menisivät päällekkäin, yhdistetään yhdeksi kuvakkeeksi, jossa on tapahtumien määrä. Napauta kuvaketta tai väriä nähdäksesi, mikä se on.

Pisteet, jotka osoittavat, missä **AAPS**:n oli arvattava hiilihydraattien imeytyminen (COB failover, katso [COB-laskenta](../DailyLifeWithAaps/CobCalculation.md)), ovat COB-kuvaajan COB-viivalla.

Napauta kuvaajassa **Verensokerin mittaus** -merkintää nähdäksesi sen arvon ja muistiinpanon, jos kirjoitit sellaisen.

(aaps-screens-graph-press-and-hold)=

#### Arvojen katsominen tiettynä ajankohtana

**Paina pitkään** verensokerikuvaajaa hetken ajan nähdäksesi yhden lukeman arvot. Piste merkitsee lähimmän lukeman, kaikkiin kuvaajiin piirretään katkoviiva sen kohdalle, ja kuvaajan yläreunan ponnahdusikkunassa näkyvät:

* aika ja verensokeriarvo
* IOB, COB (vain, kun se on yli 0 g) ja basaalitaso sillä hetkellä — basaalikuvake näyttää, oliko tilapäinen basaali käynnissä, kuten päänäkymässä
* kaikki sen hetken bolukset, SMB:t ja hiilihydraatit, samoilla kolmioilla kuin kuvaajissa

Pidä sormi näytöllä ja liikuta sitä vasemmalle tai oikealle siirtyäksesi lukemasta toiseen. Tunnet kevyen värähdyksen jokaisen lukeman kohdalla, eikä kuvaaja vieritä tämän aikana. Ponnahdusikkuna pysyy näkyvissä 2 sekuntia sen jälkeen, kun nostat sormesi.

Tämä toimii samalla tavalla verensokerikuvaajan alla olevissa [lisäkuvaajissa](#aaps-screens-additional-graphs) (IOB, COB...): paina mitä tahansa niistä pitkään.

![Verensokerikuvaajan pitkä painallus: ponnahdusikkuna näyttää ajan, verensokerin, IOB:n ja basaalin](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Kellonajan muutokset

Kun puhelimen kello on hypännyt kesäaikaan siirryttäessä tai uudella aikavyöhykkeellä, verensokerikuvaajaan merkitään tämä hetki pystysuoralla katkoviivalla, jonka alapäässä on pieni kellokuvake. Sama katkoviiva kulkee myös alla olevien [lisäkuvaajien](#aaps-screens-additional-graphs) läpi.

![Kellonajan muutoksen merkki: katkoviiva ja kellokuvake ”nyt”-viivan vieressä](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Valinnaisten tietojen näyttäminen

Avaa kuvaajan asetukset painamalla kuvaajan oikeassa yläkulmassa olevaa **kynä**kuvaketta:

![Pääkuvaajan asetukset](../images/main/main_graph_settings.png)

* **Kuvaajan korkeus** säätää kuvaajan korkeutta.
* **AKT** näyttää kuvaajan päällä insuliinin aktiivisuuskäyrän: yhtenäinen kelta-vihreä viiva <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (älä sekoita sitä keltaiseen pisteviivalla piirrettyyn UAM-ennusteeseen)
* **ENN** näyttää kuvaajan päällä [ennusteviivat](#aaps-screens-prediction-lines) (katso alla)

(aaps-screens-prediction-lines)=

#### Ennusteviivat

Kun **ENN** on käytössä, AAPS piirtää ennusteensa **pisteviivoina** ”nyt”-viivan oikealle puolelle. Jokaisella ennusteella on oma värinsä. Tumma teema käyttää samojen värien vaaleampia sävyjä, ja vihreän tavoitealueen sisällä oleva viiva voi näyttää hieman vihreämmältä.

| Viiva                      | Vaalea teema                                                                                                                      | Tumma teema                                                                                                                        | Mitä se ennustaa                    |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| **IOB** (sininen)          | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | vain insuliini                      |
| **COB** (oranssi)          | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | aktiiviset hiilihydraatit           |
| **UAM** (keltainen)        | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | ilmoittamaton ateria                |
| **ZT** (syaani)            | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | nollabasaali (insuliini pysäytetty) |
| **aCOB** (vaalean oranssi) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | vain vanhempi AMA-algoritmi         |

Kun kaksi ennustetta antaa samat arvot, niiden pisteet menevät päällekkäin ja näet vain toisen väreistä (esimerkiksi UAM IOB:n päällä, kun verensokeri on tasainen).

* **COB**-viiva (oranssi): [aktiiviset hiilihydraatit](CobCalculation.md) (oranssi on koko AAPS:ssä COB:n ja hiilihydraattien väri)
    
    Tämä ennusteviiva näyttää, mihin verensokerisi (ei itse COB!) on menossa nykyisten **Profiili**-asetusten perusteella, olettaen että hiilihydraattien imeytymisestä johtuvat poikkeamat pysyvät samoina. Tämä viiva näkyy vain, jos tiedossa on aktiivisia hiilihydraatteja (COB).

* **IOB**-viiva (sininen): aktiivinen insuliini (sininen on koko AAPS:ssä IOB:n ja insuliinin väri)
    
    Tämä ennusteviiva näyttää, mitä tapahtuisi pelkän insuliinin vaikutuksesta. Esimerkiksi jos annoit insuliinia etkä sitten syönyt yhtään hiilihydraatteja.

* **ZT**-viiva (syaani): nollabasaali (ennustettu verensokeri, jos asetettaisiin tilapäinen basaali 0 %)
    
    Tämä ennusteviiva näyttää, miten verensokerin kulku muuttuisi, jos pumppu lopettaisi kaiken insuliinin annostelun (tilapäinen basaali 0 %). Viiva päättyy, kun se nousee tavoitteesi yläpuolelle.
    
    *Tämä viiva näkyy vain, kun käytössä on [SMB](#Config-Builder-aps)-algoritmi.*

* **UAM**-viiva (keltainen): [ilmoittamattomat ateriat](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Ilmoittamattomat ateriat (UAM) tarkoittavat, että glukoosiarvoissa havaitaan merkittävä nousu, jonka syy on ateria, adrenaliini tai jokin muu tekijä. Ennusteviiva muistuttaa **oranssia COB-viivaa**, mutta se olettaa poikkeamien pienenevän tasaisesti (nykyinen pienenemisnopeus jatkuu).
    
    *Tämä viiva näkyy vain, kun käytössä on [SMB](#Config-Builder-aps)-algoritmi, **Ota UAM käyttöön** on päällä OpenAPS SMB -asetuksissa ja verensokeri nousee enemmän kuin pelkkä insuliini selittää.*

* **aCOB**-viiva (vaalea, läpikuultava oranssi): nopeutettu hiilihydraattien imeytyminen
    
    Muistuttaa COB:tä, mutta olettaa hiilihydraattien imeytymisnopeudeksi vakion 10 mg/dL/5m (0,555 mmol/L/5m). Vanhentunut, ja siitä on vain vähän hyötyä.
    
    *Tämä viiva näkyy vain, kun käytössä on vanhempi [AMA](#Config-Builder-aps)-algoritmi.*

Yleensä todellinen glukoosikäyräsi päätyy näiden viivojen keskelle tai lähelle sitä viivaa, jonka oletukset vastaavat parhaiten tilannettasi.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Miten AAPS tekee ennusteista annostelupäätöksen

AAPS ei annostele insuliinia pelkän nykyisen verensokerisi perusteella — jokaisella loopin kierroksella (noin 5 minuutin välein) se tarkastelee kaikkia yllä olevia ennusteviivoja yhdessä ja päättelee turvallisimman toimintatavan.

Perussääntö on **turvallisuus ensin**: jos *mikä tahansa* ennusteviiva laskee millä tahansa aikavälillä alemman turvarajasi alapuolelle, AAPS asettaa nollabasaalin (tilapäinen basaali 0 %) eikä anna enempää insuliinia, vaikka nykyinen verensokerisi olisi korkea. Vasta kun jokainen ennusteviiva pysyy tämän rajan yläpuolella, AAPS harkitsee lisäinsuliinin antamista.

Kun lisäinsuliinin antaminen on turvallista, AAPS katsoo yhdistetyistä ennusteista, mihin verensokerin ennustetaan lopulta päätyvän (**eventual BG**, lopullinen verensokeri), ja laskee, kuinka paljon korjausta tarvitaan tämän lopullisen verensokerin palauttamiseksi tavoitteeseen — joko korotettuna tilapäisenä basaalina tai (jos oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)-algoritmi on käytössä) pienenä välittömänä boluksena. Jos verensokeri on nyt korkea mutta laskee jo itsestään riittävästi, AAPS odottaa tai voi jopa pienentää basaalitasoa sen sijaan, että antaisi insuliinia, joka vain painaisi myöhemmän matalan verensokerin vielä matalammaksi.

Esimerkkejä tästä päätöslogiikasta oikeiden kuvakaappausten kera on [Terveydenhuollon ammattilaisille -sivun annosteluesimerkeissä](#clinicianguide-dosing-scenarios) — ne on kirjoitettu terveydenhuollon ammattilaisille, mutta ne koskevat kaikkia AAPS:n käyttäjiä.

*Tarkka tekninen kuvaus siitä, miten nämä ennusteet ja niistä seuraava annostelupäätös lasketaan, on [OpenAPS:n determine-basal-dokumentaatiossa](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Basaalit

Basaali piirretään VS-kuvaajan alareunaan vaaleammalla sinisellä niin, että se pysyy ALARAJAN alla: näkyvissä oleva suurin basaali ulottuu hieman yli puoliväliin ALARAJASTA.

**Yhtenäinen sininen** viiva näyttää pumpun basaalin annostelun ja kuvaa todellista annostelua ajan kuluessa. Sen alla oleva alue on täytetty kevyesti.

**Sininen katkoviiva** näyttää, mikä basaalitaso olisi ilman tilapäisiä basaalimuutoksia (TBR).

#### Aktiivisuus

**Ohut keltainen** viiva näyttää insuliinin aktiivisuuden.

Se perustuu verensokerin odotettuun laskuun, jonka elimistössäsi oleva insuliini aiheuttaa, jos muita tekijöitä (kuten hiilihydraatteja) ei olisi.

(AapsScreens-section-g-additional-graphs)=

(aaps-screens-additional-graphs)=

### Osio E - Lisäkuvaajat

Voit ottaa käyttöön lisäkuvaajia pääkuvaajan alapuolelle. [Yksinkertaisessa tilassa](#preferences-simple-mode) lisäkuvaajat on esiasetettu, eikä niitä voi muuttaa. Poista **Yksinkertainen tila** käytöstä, jos haluat määrittää lisäkuvaajat itse.

Lisäkuvaajat seuraavat pääkuvaajaa: kun vierität tai zoomaat verensokerikuvaajaa, ne liikkuvat mukana. Lisäkuvaajan vetäminen sivusuunnassa vierittää myös kaikkia kuvaajia. Niissä ei ole omia aikamerkintöjä — katso aika verensokerikuvaajasta.

Voit määrittää lisäkuvaajan painamalla sen oikeassa yläkulmassa olevaa **kynä**kuvaketta:

![Lisäkuvaajien asetukset](../images/main/main_additional_graph_settings.png)

Valitse painikkeet (chips), jotka vastaavat tietoja, jotka haluat nähdä tässä kuvaajassa. **Poista**-painike poistaa kuvaajan.

Uudessa **AAPS**-asennuksessa ei ole aluksi kuvaajaa VS-kuvaajan alla, koska VS-kuvaaja näyttää jo basaalin, bolukset, SMB:t ja hiilihydraatit. Jos käytit **AAPS**:ää jo aiemmin, kuvaajasi säilyvät: IOB (ja Aktiivisuus) sekä COB näkyvät VS-kuvaajan alla myös päivityksen jälkeen.

Voit luoda uuden kuvaajan painamalla viimeisen kuvaajan alla olevaa **Lisää kuvaaja** -painiketta ja valitsemalla sen painikkeet samalla tavalla:

![Lisää kuvaaja](../images/main/graph_add.png)

Uusi kuvaaja lisätään muiden alle — tässä toinen lisäkuvaaja, jossa **HERK%** ja **POIK**:

![Päänäkymä, jossa toinen lisäkuvaaja](../images/main/main_screen_additional_graph.png)

Useimmille käyttäjille riittävät seuraavat lisäkuvaajat:

* Kuvaaja 1: IOB, BAS
* Kuvaaja 2: COB, herkkyyden muutos
* Kuvaaja 3: poikkeamat ja BGI.

#### Absoluuttinen insuliini (ABS)

Aktiivinen insuliini mukaan lukien bolukset **ja basaali**.

(aaps-screens-iob)=

#### Aktiivinen insuliini (IOB)

Näyttää aktiivisen insuliinisi (IOB) (= elimistössäsi vaikuttava insuliini). Siihen sisältyy boluksista ja tilapäisestä basaalista tuleva insuliini (**mutta ei profiilissasi asetettuja basaalitasoja**).

Jos insuliinin vaikutusajan (DIA) aikana ei olisi ollut [SMB:itä](#Open-APS-features-super-micro-bolus-smb), boluksia eikä tilapäisiä basaaleja (TBR), tämä olisi nolla.

SMB:t näytetään [VS-kuvaajan](#aaps-screens-main-graph) alareunassa pieninä sinisinä kolmioina kolmessa koossa sen mukaan, miten suuri määrä on verrattuna päivän suurimpaan SMB:hen.

IOB voi olla negatiivinen, jos sinulla ei ole jäljellä bolusinsuliinia ja tilapäinen basaali on ollut pitkään nolla tai matala.

Väheneminen riippuu [DIA- ja insuliinityyppiasetuksistasi](#Config-Builder-insulin-dia).

#### Aktiiviset hiilihydraatit (COB)

Näyttää aktiiviset hiilihydraattisi (COB) (= elimistössäsi olevat hiilihydraatit, jotka eivät ole vielä imeytyneet).

Hiilihydraattien väheneminen riippuu [algoritmin havaitsemista poikkeamista](../DailyLifeWithAaps/CobCalculation.md).

Jos algoritmi havaitsee odotettua nopeampaa hiilihydraattien imeytymistä, insuliinia annetaan lisää, ja se kasvattaa IOB:tä (enemmän tai vähemmän turvallisuusasetuksistasi riippuen).

#### Herkkyyden muutos (SENS%)

Näyttää herkkyyden, jonka [Autosens](#Open-APS-features-autosens) on havainnut.

Herkkyys on laskelma siitä, miten herkkä olet insuliinille esimerkiksi liikunnan tai hormonien vuoksi.

Huomaa, että sinun on oltava [tehtävässä 8](#objectives-objective8), jotta herkkyyden tunnistus/[Autosens](#Open-APS-features-autosens) voi säätää annosteltavan insuliinin määrää automaattisesti. Ennen kuin olet saavuttanut tämän tehtävän, kuvaajan viiva on vain tiedoksi.

### Vaihteleva herkkyys (VSENS)

Näyttää herkkyyden, jonka [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) on laskenut. Tiedot näkyvät vain, jos käytät tätä toimintoa.

(screen-heart-rate-steps)=

#### Syke (HR) & askeleet

Nämä tiedot voivat olla saatavilla, kun käytät [Wear-älykelloa](../WearOS/WearOsSmartwatch.md). Ota ne käyttöön **AAPS**:n Wear-sovelluksessa ja anna lupa terveystietojen käyttöön.

Askeleet piirretään pylväinä ja syke kaarevana viivana, joka katkeaa kohdissa, joissa kello ei lähettänyt tietoja.

#### Poikkeamat (DEV)

* **Harmaat** palkit näyttävät hiilihydraateista johtuvan poikkeaman.
* **Vihreät** palkit näyttävät, että verensokeri on korkeampi kuin algoritmi odotti. Vihreitä palkkeja käytetään resistenssin lisäämiseen [Autosensissa](#Open-APS-features-autosens).
* **Punaiset** palkit näyttävät, että verensokeri on matalampi kuin algoritmi odotti. Punaisia palkkeja käytetään herkkyyden lisäämiseen [Autosensissa](#Open-APS-features-autosens).
* **Keltaiset** palkit näyttävät UAM:sta johtuvan poikkeaman.
* **Mustat** palkit näyttävät pieniä poikkeamia, joita ei oteta huomioon herkkyydessä

#### Verensokerivaikutus (-BGI)

Tämä viiva näyttää, kuinka paljon verensokerin ”pitäisi” nousta tai laskea pelkän insuliinin aktiivisuuden perusteella.

![Poikkeamat ja BGI](../images/main/graph_dev_bgi.png)

Tämä viiva kannattaa näyttää yhdessä poikkeamapalkkien kanssa. Niillä on sama asteikko, mutta se on eri kuin muiden valinnaisten tietojen asteikko, joten ne kannattaa näyttää omassa kuvaajassaan, kuten yllä. BGI-viivan ja poikkeamapalkkien vertaaminen on toinen tapa ymmärtää, miten **verensokeri** vaihtelee. Tässä kohdassa **1** poikkeamapalkit ovat selvästi BGI-viivan yläpuolella: verensokeri nousee enemmän kuin pelkkä insuliinin aktiivisuus selittää (esimerkiksi hiilihydraattien jälkeen). Kohdassa **2** poikkeamapalkit ovat nollan alapuolella (punaiset): verensokeri on matalampi kuin algoritmi odotti.

### Osio F - pikatoimintopalkki

![Pikatoimintopalkki](../images/main/main_quicklaunch_toolbar.png)

Näytön alareunan kelluvassa työkalupalkissa ovat **[Pikatoiminnot](../DailyLifeWithAaps/QuickLaunch.md)**-painikkeesi. Pieni **ratas** avaa pikatoimintojen asetukset, joissa valitset näytettävät painikkeet (hoidot, careportal-merkinnät, CGM-toiminnot, **Hallinta**-paneelin näkymät, [Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md)-painikkeet, [Tilanteet](../DailyLifeWithAaps/Scenes.md) ja muuta).

Yllä näkyy tyypillinen kokoonpano: **Insuliini**, **Hiilihydraatit** ja **Boluslaskuri**.

Kun pumppu on **irrotettu**, hoitopainikkeet pysyvät työkalupalkissa, esimerkiksi kynällä annetun insuliinin kirjaamista varten (katso [Insuliini](#aaps-screens-buttons-insulin) alla). Samat toiminnot ovat käytettävissä myös alanavigoinnin [Hoidot-paneelissa](#aaps-screens-treatments-sheet).

(aaps-screens-buttons-insulin)=

#### Insuliini

![Insuliini-valintaikkuna](../images/v4/Screens/insulin_dialog.png)

Tietyn insuliinimäärän antamiseen ilman [boluslaskuria](#aaps-screens-bolus-wizard).

Kun otat käyttöön **Aloita Ateria pian -TT** -asetuksen, voit käynnistää automaattisesti [”Ateria pian” -tilapäisen tavoitteen](#TempTargets-eating-soon-temp-target).

Jos et halua antaa bolusta pumpulla vaan kirjata insuliinimäärän (esim. kynällä annetun insuliinin), ota käyttöön ”**Bolus vain kirjataan (pumppu ei annostele sitä)**”. Lisärivi **Aika**, jonka arvo on **Nyt**, antaa sinun kirjata aiemmin pistetyn insuliinin: muuta sitä painikkeilla **-** / **+** tai napauta nuolta kirjoittaaksesi minuutit tai valitaksesi päivämäärän ja kellonajan.

![Aika-rivi suljettuna](../images/v4/Screens/insulin_dialog_record_only_time.png) ![Aika-rivi avattuna nuolella](../images/v4/Screens/insulin_dialog_time_open.png)

Voit kasvattaa insuliinimäärää nopeasti painikkeilla **+0.5 / +1.0 / +2.0**. Lisäysarvoja voi muuttaa [boluslaskurin asetuksissa](#Preferences-deliver-this-part-of-bolus-wizard-result).

Insuliini-valintaikkunaa voi käyttää myös silloin, kun pumppu on keskeytetty tai irrotettu, esim. kynällä pistetyn insuliinin kirjaamiseen. Tällöin ”**Bolus vain kirjataan (pumppu ei annostele sitä)**” on pakotettu päälle (näkyy punaisena), ja näkyviin tulee lisäkenttiä insuliinityypin valintaan sekä **Aika**-siirtymä aiemmin pistetylle insuliinille:

![Insuliini-valintaikkuna, kun pumppu on irrotettu](../images/main/insulin_dialog_pump_disconnected.png)

#### Hiilihydraatit

![Hiilihydraatit-valintaikkuna](../images/v4/Screens/carbs_dialog.png)

Hiilihydraattien kirjaamiseen ilman bolusta.

Tietyt [esiasetetut tilapäiset tavoitteet](#TempTargets-hypo-temp-target) (Hypo, Ateria pian, Aktiivisuus) voi käynnistää suoraan yläreunan kytkimillä.

**Hiilihydraattien aika**: milloin syöt tai olet syönyt hiilihydraatit.

**Kesto**: käytetään [”jatkettuihin hiilihydraatteihin”](ExtendedCarbs.md). Tämä rivi on suljettu, jotta et kirjoita grammoja siihen vahingossa: muuta arvoa painikkeilla **-** / **+** tai napauta nuolta avataksesi rivin ja kirjoittaaksesi arvon.

Voit kasvattaa hiilihydraattimäärää nopeasti painikkeilla **+5 / +10 / +20**.

#### Pikalaskuri

Syötä hiilihydraattimäärä ja aseta laskennan perustiedot helposti yhdellä valmiiksi määritetyllä painikkeella.

Tiedot määritetään kohdassa [Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Osio G - Alanavigointi

Alanavigointipalkista pääset seuraaviin:

* **Hoidot** — pikatoimintopaneeli, jossa ovat hoitotoimintosi:
    
    ![Hoidot-paneeli](../images/v4/Screens/treatments_sheet.png)

* **Tilanteet** — avaa paneelin, jonka yläosassa on aktiivinen tilanne tai [”Käynnissä oleva” -tilanne](#scenes-ongoing) ja sen alla [tilanteesi](../DailyLifeWithAaps/Scenes.md) sekä **Automaatio**-säännöt, jotka on merkitty valinnalla **Käyttäjän toiminto**. Käynnistät ne tästä. Kohteet, joita ei voi käynnistää juuri nyt, näkyvät himmennettyinä, ja niiden kohdalla kerrotaan syy. Paneelin yläreunan **kynä** avaa kohdan **Hallinta → Tilanteet**.

* **Hallinta** — keskus kaikelle, mitä hallinnoit **AAPS**:ssä: Profiili, Insuliiniasetukset, Tilapäinen tavoite, Pikalaskuri, Tilanteet, Automaatio, Ruoka, Pistokohtien kierto, Pumppu ja Valtuutetut clientit. Niiden alla ovat laite- ja basaalitoiminnot, kuten Sensorin asetus ja Tilapäinen basaali. Jotkin kohdat näkyvät vain, kun ne koskevat kokoonpanoasi — esimerkiksi Esitäyttö/täyttö ja pariston vaihto riippuvat pumpustasi, ja Tilapäinen basaali, Jatkettu bolus sekä Careportal-merkinnät on piilotettu [yksinkertaisessa tilassa](#preferences-simple-mode):
    
    ![Hallinta-paneeli](../images/v4/Screens/manage_sheet.png)

* **Tehtävät** — edistymisesi [tehtävissä](../SettingUpAaps/CompletingTheObjectives.md). Merkki näyttää, kuinka monta on suoritettu. Tämä kohta katoaa, kun kaikki tehtävät on suoritettu, eikä sitä ole **AAPSClient**-sovelluksessa.

(aaps-screens-notifications)=

#### Ilmoitukset

Alapalkin yläpuolelle oikealle voi ilmestyä **ilmoituskupla**. Se kokoaa **AAPS**:n aktiiviset ilmoitukset. Pieni numero näyttää, kuinka monta niitä on. Sen väri määräytyy tärkeimmän ilmoituksen mukaan: punainen kiireelliselle viestille, vihreä pelkälle tiedolle.

![Päänäkymä, jossa ilmoituskupla](../images/main/main_screen_notification_bubble.png)

Napauta kuplaa avataksesi **Ilmoitus**-paneelin. Jokaisessa viestissä näkyy aika, jolloin se annettiin. Poista viesti painamalla sen alla olevaa **Hylkää**-painiketta. Joissakin viesteissä on sen sijaan toinen painike, joka vie sinut huomiota vaativaan asetukseen.

![Ilmoituspaneeli, jossa yksi viesti ja sen Hylkää-painike](../images/main/main_notification_panel.png)

(bolus-wizard)=

(aaps-screens-bolus-wizard)=

## Boluslaskuri

![Boluslaskuri](../images/v4/Screens/bolus_wizard.png)

Kun haluat antaa ateriaboluksen, annat sen tavallisesti täältä.

### Osio I

**Laskelma**-otsikko näyttää lasketun boluksen. Jos aktiivisen insuliinin määrä on jo suurempi kuin laskettu bolus, näytetään vain tarvittavien hiilihydraattien määrä.

Boluslaskuria voi käyttää nykyisestä **verensokeristasi** riippumatta, myös silloin, kun se on liian korkea tai liian matala. Jos **verensokeri** on tavoitteen yläpuolella, ateriabolukseen lisätään korjaus. Jos **verensokeri** on tavoitteen alapuolella, bolusta pienennetään, ja jos aktiivista insuliinia on jo enemmän kuin tarvitaan, laskuri kertoo insuliinin ehdottamisen sijaan, kuinka paljon hiilihydraatteja vielä tarvitaan.

Otsikon alla oleva kuvakerivi näyttää, mitkä tiedot otetaan mukaan laskentaan (verensokeri, trendi, IOB, tilapäinen tavoite, COB). Kuvaketta painamalla otat tiedon mukaan laskentaan tai jätät sen pois. **(i)**-kuvake näyttää laskennan yksityiskohtaiset luvut.

#### COB:n ja IOB:n yhdistelmät ja niiden merkitys

* Turvallisuussyistä IOB-tietoa ei voi poistaa käytöstä, kun COB on käytössä, koska saisit muuten liikaa insuliinia, kun **AAPS** ei ottaisi huomioon jo annettua insuliinia.
* Jos otat käyttöön COB:n ja IOB:n, laskennassa otetaan huomioon imeytymättömät hiilihydraatit, joita ei ole vielä katettu insuliinilla, sekä kaikki tilapäisenä basaalina (TBR) tai SMB:nä annettu insuliini.
* Jos otat käyttöön IOB:n ilman COB:tä, **AAPS** ottaa huomioon jo annetun insuliinin, mutta ei vähennä sitä vielä imeytymättömistä hiilihydraateista. Tämä johtaa ilmoitukseen puuttuvista hiilihydraateista (”missing carbs”).
* Jos annat bolusta **lisäruoalle** pian ateriaboluksen jälkeen (esim. jälkiruoalle), voi olla hyödyllistä **poistaa kaikki tiedot käytöstä**. Näin lasketaan vain uudet hiilihydraatit, koska pääateria ei välttämättä ole vielä imeytynyt. Siksi IOB ei vastaa COB:tä tarkasti pian ateriaboluksen jälkeen.
* Turvallisuussyistä **tilapäinen tavoite** otetaan laskentaan mukaan vain, jos otat sen tiedon käyttöön itse.

(AapsScreens-section-j)=

### Osio J - Syöttökentät

Kirjoita **Hiilihydraatit**-kenttään arviosi niiden hiilihydraattien määrästä **grammoina**, joille haluat antaa bolusta. Kentän alla olevilla **+**-painikkeilla voit lisätä hiilihydraatteja nopeasti. **AAPS** toimii vain grammoilla: jos lasket leipäyksikköinä tai vaihtoyksikköinä (*esim.* DAFNE-menetelmän ”CHO”-yksiköt), muunna ne grammoiksi ennen syöttämistä. Katso profiilisivun [huomautus leipäyksiköistä](#your-aaps-profile-insulin-to-carbs-ratio).

#### Hiilihydraattien tyyppi: leipä, kakku tai pizza

**Hiilihydraatit**-kentän alla olevat **Leipä**-, **Kakku**- ja **Pizza**-painikkeet kertovat **AAPS**:lle, kuinka nopeasti ateria imeytyy. **Kakku**- ja **Pizza**-valinnoilla bolus kattaa nyt vain osan hiilihydraateista, ja loput lisätään myöhemmin eCarbs-merkintöinä. Prosenttiosuudet ja ajoitukset ovat [Hiilihydraattien tyyppi: leipä, kakku tai pizza](#AapsScreens-carbs-type) -kohdassa sivulla Jatketut hiilihydraatit (eCarbs).

**Korjaus**-rivillä voit muuttaa lopullista annosta, jos siihen on jokin syy.

Vain **Hiilihydraatit**-kenttä on aina auki. Muut rivit (**Korjaus**, **Hiilihydraattien aika**, **VS** ja **Käytä prosenttiosuutta**) ovat suljettuina: ne näyttävät arvonsa **-** / **+**-painikkeiden kanssa, joten voit muuttaa arvoa pienin askelin. Napauta nuolta avataksesi rivin ja kirjoittaaksesi arvon, ja napauta sitä uudelleen sulkeaksesi rivin. Näin vältät kirjoittamasta grammoja vahingossa **Korjaus**-kenttään.

![Suljetut rivit boluslaskurissa](../images/v4/Screens/bolus_wizard_bottom.png)

Napauta mitä tahansa kohtaa **Profiili**-rivillä avataksesi profiiliesi luettelon, ja napauta sitten nimeä käyttääksesi sitä profiilia tässä laskennassa.

![Profiililuettelo boluslaskurissa](../images/v4/Screens/bolus_wizard_profile_list.png)

**Hiilihydraattien aika** -kenttä on esiboluksen antamista varten: sillä voit kertoa järjestelmälle, että hiilihydraatteja on odotettavissa vasta jonkin ajan kuluttua. Voit kirjoittaa tähän kenttään negatiivisen luvun, jos annat bolusta jo syödyille hiilihydraateille.

**Aseta hälytys** (syömismuistutus): kun syötät tulevan syöntiajan, näkyviin tulee ”**Aseta hälytys**” -kytkin, jotta saat annettuna aikana muistutuksen syödä **AAPS**:ään syöttämäsi hiilihydraatit:

![Hälytyksen asettaminen tuleville hiilihydraateille](../images/v4/Screens/bolus_wizard_set_alarm.png)

Muistutus alkaa, kun bolus on annosteltu. Sen ollessa käynnissä päänäkymän **Aika syödä** -palkki laskee aikaa alaspäin, ja siinä ovat painikkeet **Lopeta** ja **+5 min**. **+5 min** siirtää odotuksen loppua viisi minuuttia myöhemmäksi, ja palkki näyttää koko odotusajan. Kun aika on kulunut, muistutus soi omalla äänellään, joka muistuttaa pehmeää munakelloa. Hälytysnäytössä on **Hiljennä hälytys** (näyttö pysyy auki) ja **Hiljennä ja sulje** -painikkeiden lisäksi **+5 min**, joka aloittaa uuden viiden minuutin odotuksen. Kun muistutus on soinut, palkissa lukee *Aika on kulunut*, ja siinä ovat **+5 min** ja **Hylkää**. **Hiljennä ja sulje** poistaa myös palkin. Kun muistutus on käynnissä, puhelimen ilmoitus kertoo, milloin muistutus soi, esimerkiksi *Soi klo 19.25*, ja näyttää jäljellä olevan ajan otsikossaan; kello ei näytä tätä ilmoitusta toiseen kertaan. Palkki ja hälytys näkyvät myös **AAPSClient**-sovelluksessa ja [kellossa](#WearOsSmartwatch-wizard-carb-time). Muistutus ei luo ajastinta puhelimesi kellosovellukseen. Jos Android ei anna **AAPS**:n asettaa hälytyksiä, laskuri pyytää sinua sallimaan **AAPS**:lle *Hälytykset ja muistutukset* -oikeuden Androidin asetuksissa. Kelloa (muistutusta) ei tarjota menneelle syöntiajalle.

![Aika syödä -palkki päänäkymässä, jossa +5 min ja Lopeta](../images/main/main_eat_reminder_bar.png)

![Aika syödä -hälytysnäyttö: +5 min, Hiljennä hälytys, Hiljennä ja sulje](../images/main/eat_reminder_alarm.png)

**VS**-kentässä on tavallisesti valmiina CGM:si viimeisin lukema. Jos sinulla ei ole toimivaa CGM:ää, kenttä on tyhjä. Kun lukema on tuore, **VS**-rivi pysyy suljettuna. Kenttä päivittyy uusien lukemien mukaan niin kauan kuin laskuri on auki, kunnes muutat sitä itse.

Alareunan tulospainike näyttää ehdotetun boluksen. Kun painat sitä, sinulta pyydetään vahvistus ennen kuin insuliinia annostellaan. Kun vahvistus odottaa, loop ei anna SMB:tä, joten vahvistamasi bolus on edelleen oikea. Jos SMB:tä annostellaan sillä hetkellä, **OK** odottaa, kunnes se on valmis.

Hyvä tietää:

* Jos laskettu bolus on suurempi kuin **[Maksimibolus](#Preferences-maximum-bolus)**, se pienennetään suurimpaan bolukseen, ja vahvistuksessa näkyy varoitus ”Boluksen rajoitusta sovellettu”. [Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md) sen sijaan hylätään.
* Kun bolus vain kirjataan (esimerkiksi pumpun ollessa irrotettuna), varoitus ”**Bolus vain kirjataan (pumppu ei annostele sitä)**” pysyy valintaikkunan yläreunassa myös vierittäessäsi.
* Käsin antamasi bolus on etusijalla annostelua odottavaan [SMB:hen](#Open-APS-features-super-micro-bolus-smb) nähden: SMB jätetään antamatta, ja loop laskee uudelleen. Jos SMB:tä annostellaan juuri nyt, bolus hylätään viestillä ”SMB:tä annostellaan juuri nyt. Yritä uudelleen, kun se on valmis.” Insuliinia ei anneta, eikä boluksen kanssa syötettyjä hiilihydraatteja tallenneta: odota hetki ja syötä ne uudelleen.

(AapsScreens-wrong-cob-detection)=

#### Väärän COB-arvon tunnistus

![Hidas hiilihydraattien imeytyminen](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Jos näet yllä olevan varoituksen boluslaskurin käytön jälkeen, **AAPS** on havainnut, että laskettu COB-arvo voi olla väärä. Jos siis haluat antaa uuden boluksen edellisen aterian jälkeen, kun COB-arvoa on vielä jäljellä, varo yliannostusta!

Lisätietoja on [COB-laskenta](#CobCalculation-detection-of-wrong-cob-values)-sivun vihjeissä.

Etsitkö **AAPS** 3.x:n **Toiminnot**-välilehteä? Sen toiminnot siirtyivät päänäkymään, **Hallinta**-paneeliin ja pikatoimintopalkkiin: katso [Minne Actions-välilehti katosi?](#screens-action-tab).

(aaps-screens-careportal)=

## Careportal-merkinnät

[Tilarivillä](#screens-sensor-level-battery) näkyvät iät ja tasot (sensori, insuliini, kanyyli, pumpun paristo) perustuvat careportal-merkintöihin: **Esitäyttö/täyttö** (kirjaa kanyylin vaihdot ja insuliinisäiliön vaihdot), **Sensorin asetus** ja **Pumpun pariston vaihto**.

Voit kirjata ne päänäkymän laajennetusta tilapaneelista, **Hallinta**-paneelista tai [Pikatoiminnot](../DailyLifeWithAaps/QuickLaunch.md)-painikkeilla.

**Esitäyttö/täyttö** kirjaa kanyylin vaihdon ja/tai insuliinisäiliön vaihdon, ja sillä voi annostella täyttömäärän:

![Esitäyttö/täyttö -valintaikkuna](../images/dialogs/prime_fill.png)

**Sensorin asetus** ja **Pumpun pariston vaihto** kysyvät vain tapahtuman ajan:

![Sensorin asetus -valintaikkuna](../images/dialogs/sensor_insert.png)

![Pumpun pariston vaihto -valintaikkuna](../images/dialogs/pump_battery_change.png) Liikunta-, tiedote-, kysymys- ja muistiinpanomerkinnät vastaavat Nightscoutin careportalia ja ovat muistiinpanojen erityismuotoja.

Vieritä **Hallinta**-paneelissa alas ja paina **Careportal** näyttääksesi nämä merkinnät: **Verensokerin mittaus**, **Muistiinpano**, **Liikunta**, **Kysymys** ja **Tiedote**.

![Hallinta-paneelin Careportal-osio](../images/v4/Screens/manage_sheet_careportal.png)

**Verensokerin mittaus**, **Kysymys** ja **Tiedote** antavat sinun syöttää glukoosiarvon (mittarista, sensorista tai muusta lähteestä), muistiinpanon ja tapahtuman ajan. **Kysymys**- ja **Tiedote**-merkinnöissä glukoosirivi on suljettu, ja sen arvon vieressä näkyy mittaustyyppi: jos muutat arvoa, tyyppi vaihtuu **Sensori**-arvosta **Mittari**-arvoksi.

![Kysymys, jossa suljettu glukoosirivi](../images/dialogs/careportal_question.png)

![Verensokerin mittaus -valintaikkuna](../images/dialogs/careportal_bg_check.png)

**Muistiinpano** ja **Liikunta** antavat sinun syöttää keston (suljettu rivi: käytä painikkeita **-** / **+** tai napauta nuolta kirjoittaaksesi sen), muistiinpanon ja tapahtuman ajan:

![Liikunta-valintaikkuna](../images/dialogs/careportal_exercise.png)

Kaikissa näissä valintaikkunoissa (**Esitäyttö/täyttö**, **Sensorin asetus**, **Pumpun pariston vaihto** ja careportal-merkinnät) tapahtuman aika käyttää samaa **Aika**-riviä kuin [Insuliini-valintaikkuna](#aaps-screens-buttons-insulin) ja boluslaskuri: siirrä aikaa 5 minuutin askelin painikkeilla **-** / **+** (enintään viikon taaksepäin ja 12 tuntia eteenpäin) tai napauta nuolta valitaksesi minkä tahansa päivämäärän ja kellonajan.

## Pistokohtien kierto

**Hallinta → Pistokohtien kierto** kirjaa kehokarttaan, mihin kukin kanyyli ja sensori on asetettu, jotta voit vaihdella asetuskohtia: katso [Pistokohtien kierto](#Aapsscreens-site-rotation) sivulla Pumput ja kanyylit.

**TDD** (päivän kokonaisinsuliiniannos) ja basaalin ja boluksen suhteen nyrkkisääntö selitetään [Tilastot-näkymän Insuliini-välilehden](#reviewing-tdd) yhteydessä.

(AapsScreens-insulin-profile)=

## Insuliini

![Insuliini-näkymä](../images/manage/insulin_profile.png)

**Hallinta → Insuliiniasetukset** näyttää insuliinikokoonpanosi ja antaa hallita niitä. Jokainen kokoonpano näytetään kortilla, jossa ovat sen **huippuaika** ja **[DIA](#Config-Builder-insulin-dia)**. Käytössä oleva on merkitty **AKTIIVINEN**. Kortin alla näet aktiivisuuskäyrän. Voit muokata minkä tahansa kokoonpanon lempinimeä, huippuaikaa ja DIA:ta, paitsi aktiivisen kokoonpanon: jos haluat vaihtaa käyttämäsi insuliinin, [lisää uusi kokoonpano ja aktivoi se](#Config-Builder-insulin-change-active).

Katso [Insuliinin vaikutusaika](#Config-Builder-insulin-dia), niin saat lisätietoja siitä, mikä se on ja miten se asetetaan.

## Pumpun tila

![Virtuaalipumpun tilanäkymä](../images/v4/Pumps/virtual_pump_screen.png)

**Hallinta → Pumppu** (tai **Kokoonpano → Pumppu → Avaa lisäosa**) näyttää pumppusi tilan: viimeisimmän yhteyden, perusbasaalitason, pariston, säiliön...

* Näytettävät tiedot riippuvat pumppusi mallista.
* Lisätietoja on sivulla [Yhteensopivat pumput](../Getting-Started/CompatiblePumps.md).

## Loop, AMA / SMB

**Kokoonpano → Loop → Avaa lisäosa** (ja **Kokoonpano → APS → Avaa lisäosa**) näyttävät tietoja algoritmin laskelmista ja siitä, miksi **AAPS** toimii niin kuin toimii: viimeisin ajo, siitä seurannut pyyntö ja rajoitukset. **Loop**-näkymä luettelee vain ne rajoitukset, jotka todella rajoittivat annosteltua tilapäistä basaalia tai SMB:tä (ja syyn, miksi closed loop ei ole sallittu, jos näin on); **APS**-näkymä luettelee kaikki laskentaan vaikuttaneet rajoitukset.

Laskelmat tehdään aina, kun järjestelmä saa CGM:ltä uuden lukeman.

Lisätietoja on [Kokoonpano (Config Builder) -sivun APS-osiossa](#Config-Builder-aps).

(aaps-screens-profile)=

## Profiili

![Profiili](../images/screens/Screenshots_Profile.png)

**Hallinta → Profiili** (tai profiilin nimen napautus päänäkymässä) avaa Profiili-näkymän: profiilisi pyyhkäistävinä kortteina sekä painikkeet profiilin lisäämiseen, muokkaamiseen, kopioimiseen, poistamiseen ja **aktivoimiseen**.

Profiilissa ovat henkilökohtaiset diabetesasetuksesi. Lisätietoja on sivulla **[AAPS-profiilisi](../SettingUpAaps/YourAapsProfile.md)**.

## Automaatio

![Automaatio](../images/v4/Screens/automation_overview.png)

**Hallinta → Automaatio** luettelee automaatiosääntösi. Katso erillinen sivu [täältä](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Kokoonpano → Viestintä → NSClientV3 → Avaa lisäosa** näyttää yhteyden tilan Nightscout-sivustoosi: URL-osoitteen, websocketin tilan, jonon ja synkronoinnin lokin.

Asetuksia voi muuttaa [NSClient-asetuksissa](#Preferences-nsclient).

Vianmääritys: katso tämä [sivu](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Verensokerilähde - xDrip, BYODA...

![Verensokerilähde-näkymä](../images/screens/Screenshots_BGSource.png)

**Kokoonpano → Verensokerilähde → Avaa lisäosa** näyttää CGM-lukemien historian ja antaa mahdollisuuden poistaa lukemia virhetilanteissa (esim. compression low eli sensorin puristumisesta johtuva virheellinen matala lukema) tai kaksinkertaisia lukemia.

## Hoitohistoria

Avaa **valikko** (☰) ja valitse **Hoitohistoria** katsoaksesi, tarkistaaksesi ja korjataksesi kaiken, mitä **AAPS** on kirjannut: hiilihydraatit ja bolukset, tilapäiset basaalit, tilapäiset tavoitteet, profiilin vaihdot, careportal-merkinnät, loopin tilan muutokset ja käyttäjän merkinnät. Katso [Hoitohistoria](#aaps-screens-treatments) sivulla Tietojesi tarkastelu.

## Historiaselain

![Historiaselain](../images/v4/Screens/history_browser.png)

Avaa **valikko** (☰) ja valitse **Historiaselain**.

Voit selata **AAPS**:n historiaa taaksepäin. Katso erillinen sivu [Tietojesi tarkastelu > Historiaselain](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Tilastot

![Tilastot](../images/v4/Screens/statistics.png)

Avaa **valikko** (☰) ja valitse **Tilastot**.

Näyttää neljällä välilehdellä tilastot päivän kokonaisinsuliiniannoksesta (TDD), ajasta tavoitealueella (TIR), glukoosiprofiilistasi vuorokauden aikana (AGP) ja insuliinikiertojesi mallista. Katso erillinen sivu [Tietojesi tarkastelu > Tilastot](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Profiiliapuri

Avaa **valikko** (☰) ja valitse **Profiiliapuri**.

![Profiiliapuri](../images/screens/profile_helper.png)

Profiiliapurilla voit verrata profiileja ja luoda aloitusprofiileja lapsille. Katso [AAPS-profiilisi](../SettingUpAaps/YourAapsProfile.md) — osiot [Profiilin luominen lapselle alusta alkaen](#your-aaps-profile-profile-from-scratch-for-a-kid) ja [Kahden profiilin vertailu](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Aloitusnäytön widgetit

**AAPS** tarjoaa viisi widgetiä, jotka voit lisätä puhelimesi aloitusnäyttöön, jotta näet tietosi avaamatta sovellusta. Katso erillinen sivu [Aloitusnäytön widgetit](../DailyLifeWithAaps/Widgets.md).

![AAPS-widgetit aloitusnäytössä](../images/widgets/home_widgets_full_circle_small.png)