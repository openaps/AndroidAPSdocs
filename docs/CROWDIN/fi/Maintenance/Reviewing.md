# Tietojesi tarkastelu

## AAPS:n historiaselain

**AAPS** tallentaa kaiken historiasi (**verensokeri**, hoidot, basaali, tavoitteet, **profiilin vaihto**, …) puhelimen paikalliseen tietokantaan. Tämä tietokanta ei sisälly [asetusten vientiin](../Maintenance/ExportImportSettings.md). Voit tarkastella sitä itse **AAPS**:ssä alla kuvatuilla **Historiaselain**- ja **Tilastot**-näkymillä. Pitkän aikavälin tarkastelua ja raportteja varten lähetä tietosi [Nightscoutiin](../SettingUpAaps/Nightscout.md) tai [Tidepooliin](../SettingUpAaps/Tidepool.md).

**AAPS**:n historiaa voi tarkastella **Historiaselain** -näkymässä: avaa **valikko** (☰) ja valitse **Historiaselain**.

![Historiaselain](../images/v4/Screens/history_browser.png)

- Napauta **päivämääräkorttia** ja valitse päivä, jota haluat tarkastella.
- Kuvaajat avautuvat loitonnettuina niin, että ne näyttävät **koko valitun päivän**. Lähennä osaa päivästä nipistämällä.
- Siirry päivä taaksepäin tai eteenpäin nuolilla **<** ja **>**, ja palaa nykyiseen päivään painikkeella **Nyt**.
- Kuvaajat näyttävät samat tiedot kuin päänäkymän kuvaajat (verensokeri, hoidot, basaali, IOB, COB, aktiivisuus, poikkeamat...).

(reviewing-statistics)=
## AAPS:n tilastot

**AAPS** tarjoaa perustilastoja seurantaa varten.

Useimmat arvot perustuvat ADA:n vuoden 2023 [suosituksiin](https://diabetesjournals.org/care/article/46/Supplement_1/S97/148053/6-Glycemic-Targets-Standards-of-Care-in-Diabetes).

Avaa ne avaamalla **valikko** (☰) ja valitsemalla **Tilastot**.

![Valikko, jossa Tilastot](../images/Maintenance/statistics.png)

**Tilastot**-näkymässä on neljä välilehteä: **Insuliini**, **Aika tavoitealueella**, **Glukoosi** ja **Kierto**. Napauta välilehteä tai siirry niiden välillä pyyhkäisemällä vasemmalle tai oikealle.

(reviewing-tdd)=
### Insuliini-välilehti: Päivän kokonaisinsuliiniannos

**Päivän kokonaisinsuliiniannos** -kortti näyttää yhden rivin kultakin edelliseltä päivältä (enintään viikon ajalta), jolta **AAPS**:llä on insuliinitietoja, sitten niiden keskiarvon (**Keskiarvo**) ja sitten tähänastisen päivän (**Tänään**). Heti **AAPS**:n asentamisen jälkeen näkyy vain **Tänään**. Sarakkeet ovat:

- **Basaali**: vain basaali.
- **Bolus**: bolushoitojen ja SMB-annosten summa.
- **TDD yhteensä**: päivän kokonaisinsuliiniannos (**TDD**), eli päivän aikana annosteltujen bolus- ja basaali-insuliinien summa.
- **Hiilihydraatit**: syötetyt hiilihydraatit ja eCarbs-hoidot.

**TDD**-osio lasketaan, kun avaat sivun, ja laskenta kestää muutaman sekunnin. Laske uudelleen napauttamalla **Laske uudelleen**.

![Tilastot: Insuliini-välilehti ja Päivän kokonaisinsuliiniannos](../images/Maintenance/statistics2.png)

**TDD** on päivän bolus- ja basaali-insuliinisi yhteensä. Jotkut lääkärit käyttävät – etenkin uusille pumpun käyttäjille – basaalin ja boluksen suhdetta 50:50: tällöin perusbasaalin kokonaismäärän (**TBB**, basaalitasojesi summa 24 tunnin ajalta) pitäisi olla noin puolet TDD:stä. Toiset suosivat TBB:tä, joka on 32 %–37 % TDD:stä.

Kuten useimmilla nyrkkisäännöillä, tälläkin on vain rajallinen todellinen pätevyys. Diabeteksesi voi poiketa muista!

### Aika tavoitealueella -välilehti

Aika tavoitealueella (**TIR**): 70–180 mg/dL tai 3,9–10 mmol/L.

**TIR**-tiedot ovat saatavilla 7 ja 30 päivältä sen mukaan, kuinka paljon tietoja **AAPS**:n tietokannassa on.

Alempana on tilastot ajasta tiukalla tavoitealueella (TITR) 70–140 mg/dL tai 3,9–7,8 mmol/L (näkymä näyttää tämän alueen muodossa 70-141).

**Keskustele tavoitteista lääkärisi kanssa**

Diabeteksesi voi poiketa muista. Keskustele kaikista ehdotetuista tavoitteista endokrinologisi tai hoitotiimisi kanssa. Oikein käytettyinä AAPS:n tilastot voivat olla tehokas työkalu __verensokerin__ trendien seuraamiseen ja edistymisen tarkkailuun.

![Tilastot](../images/Maintenance/statistics3.png)

Alempana **Dexcom TIR** -kortti näyttää yksityiskohtaiset **TIR**-tilastot 14 päivältä.

**SD**: keskihajonta, verensokerin vaihtelun [mittari](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3125941/) (suurin = huonoin).

HbA1c: arvio tuloksena olevasta glykoituneesta hemoglobiinista CGM-mittausten keskiarvon perusteella. Tämä on suuntaa antava arvo, joka ei välttämättä vastaa verikokeen HbA1c-tulosta.

![Tilastot](../images/Maintenance/statistics4.png)

(reviewing-statistics-agp)=
### Glukoosi-välilehti: Ambulatorinen glukoosiprofiili (AGP)

**Ambulatorinen glukoosiprofiili** (**AGP**) näyttää, miten glukoosiarvosi tavallisesti vaihtelevat päivän aikana. Valitse ajanjakso yläreunan painikkeilla: **Tänään**, **24 h**, **7 pv**, **30 pv** tai **90 pv**.

- **Kaavio**: yksi vuorokausi keskiyöstä keskiyöhön. Viiva on mediaani (**Mediaani**): puolet lukemistasi kyseisellä tunnilla oli pienempiä ja puolet suurempia. Sen ympärillä yksi vyöhyke sisältää lukemiesi keskimmäisen puolikkaan (**25–75 %**) ja leveämpi vyöhyke suurimman osan niistä (**10–90 %**). Kapea vyöhyke tarkoittaa, että glukoosiarvosi on kyseisellä tunnilla samankaltainen päivästä toiseen. Katkoviivat merkitsevät arvoja **ALARAJA**, 140 mg/dL (7,8 mmol/L) ja **YLÄRAJA**.
- **Glukoositasapainon yhteenveto**: aika tavoitealueellasi, tiukalla tavoitealueella (70–140 mg/dL tai 3,9–7,8 mmol/L), tavoitealueen yläpuolella ja alapuolella, sitten glukoosisi keskiarvo (**Keskiarvo**) ja mediaani (**Mediaani**). Tavoitealueesi on asetuksissa [Näytettävä alue](#Preferences-range-for-visualization) määritetty **ALARAJA** ja **YLÄRAJA**.
- **eA1c** ja **GMI**: kaksi CGM-lukemistasi laskettua HbA1c-arviota, jotka näytetään prosentteina ja niiden alla sama arvo yksikössä mmol/mol. Kuten yllä oleva HbA1c, ne eivät välttämättä vastaa verikokeen HbA1c-tuloksiasi.
- **SD** (keskihajonta) ja **CV** (variaatiokerroin): kuinka paljon glukoosisi vaihtelee. Pienempi arvo tarkoittaa tasaisempaa glukoosia.
- **Päivät**: kuinka monen päivän CGM-tietoja käytettiin.

![Tilastot: Glukoosi-välilehti ja AGP-kuvaaja](../images/Maintenance/statistics_agp.png) ![Tilastot: Glukoositasapainon yhteenveto ja glukoosimittarit](../images/Maintenance/statistics_agp2.png)

AGP:n alapuolella oleva **Glukoosiviisikulmio (CGP)** -kortti piirtää viisi viimeisen 14 päivän glukoosisi mittaria viisikulmioksi. Pienempi viisikulmio tarkoittaa parempaa glukoositasapainoa.

![Tilastot: Glukoosiviisikulmio](../images/Maintenance/statistics_cgp.png)

### Kierto-välilehti: TDD-jaksokuvio

**TDD-jaksokuvio** näyttää päivittäiset insuliinin kokonaismääräsi päällekkäin 28 päivän jaksoissa, jotta huomaat toistuvat mallit. Jokainen sykli piirretään viivana (**Yksittäiset kierrot**) yhdessä niiden keskiarvon kanssa.

- **Raaka TDD** / **Puhdistettu TDD**: valitse päivän kokonaisinsuliiniannos sellaisenaan kuin se annosteltiin tai TDD, josta on vähennetty hiilihydraateille annettu insuliini.
- **Kierron siirtymä**: siirtää syklin alkua (0–27 päivää).

![Tilastot: Kierto-välilehti ja TDD-jaksokuvio](../images/Maintenance/statistics_cycle.png)

Tietoja tarvitaan vähintään 56 päivältä (2 kiertoa). Jos tietoja on vähemmän, kortti näyttää viestin **Ei tarpeeksi tietoja (2 kiertoon tarvitaan vähintään 56 päivää)**. Kuvio lasketaan vasta, kun avaat **Kierto**-välilehden, koska se lukee 168 päivän tiedot.

(aaps-screens-treatments)=
## Hoitohistoria

Avaa päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Hoitohistoria**. Tässä näkymässä voit tarkastella ja muuttaa seuraavien hoitojen historiaa, kutakin omalla välilehdellään (pyyhkäise välilehtiriviä nähdäksesi ne kaikki):

* Hiilihydraatit ja bolus
* [Jatkettu bolus](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
* Tilapäinen basaali
* [Tilapäinen tavoite](../DailyLifeWithAaps/TempTargets.md)
* [Profiilin vaihto](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
* Careportal: muistiinpanot ja Careportal-merkinnät
* Käyttötila: loopin tilan historia
* Käyttäjän merkintä: muut muistiinpanot, joita ei lähetetä Nightscoutiin

Kunkin rivin lopussa pienet kuvakkeet näyttävät, mistä tiedot ovat peräisin tai minne ne on lähetetty:
* **Nightscout**-kuvake (Nightscoutin logo): tiedot ovat peräisin Nightscoutista tai ne on tallennettu Nightscoutiin
* **Pumppu**-kuvake: tiedot ovat peräisin pumpun historiasta (pumppu on käsitellyt ne)
* **Roskakori**-kuvake: merkintä on poistettu (se näkyy vain, kun näytät poistetut merkinnät oikean yläkulman **silmä**-kuvakkeella)

(screens-bolus-carbs)=
### Hiilihydraatit ja bolus

![Hiilihydraatit ja bolus](../images/Maintenance/TreatmentsView1.png)

Tällä välilehdellä voit tarkastella bolus- ja hiilihydraattilokia. Jokaisen boluksen (rivi **1**) insuliinimäärän vieressä näkyy siihen liittyvä jäljellä oleva IOB. Boluksen alkuperä voi olla joko:
* Ateria (syötetty käsin Insuliini-, Pikalaskuri- tai Laskuri-painikkeilla)
* SMB, kun käytät SMB-toimintoa

Hiilihydraattimerkinnät (rivi **2**) näytetään grammamäärineen.

Jos olet laskenut insuliiniannoksen [boluslaskurilla](#aaps-screens-bolus-wizard), voit painaa bolusrivin tekstiä ”Laskuri” nähdäksesi, miten bolus laskettiin.

Käytetystä pumpusta riippuen insuliini ja hiilihydraatit voivat näkyä yhdellä rivillä tai useammalla rivillä: yksi laskennan tiedoille, yksi hiilihydraateille ja yksi itse bolukselle.

Hoitohistoria-näkymän avulla voit korjata virheelliset hiilihydraattimerkinnät (_esim._ jos arvioit hiilihydraatit liian suuriksi tai pieniksi). Huomaa, että olemassa olevaa merkintää ei voi muokata, vaan sinun on toimittava näin:

1. Tarkista ja muista päänäkymän nykyiset COB- ja IOB-arvot.
2. Pumpusta riippuen hiilihydraatit voivat näkyä yhdessä insuliinin kanssa yhdellä rivillä tai erillisenä merkintänä (esim. Dana RS:llä).
3. Poista merkintä, jossa on väärä hiilihydraattimäärä: paina roskakorikuvaketta, valitse poistettavat rivit ja viimeistele painamalla roskakorikuvaketta uudelleen.
4. Varmista, että hiilihydraatit on poistettu, tarkistamalla päänäkymän COB uudelleen.
5. Tee sama IOB:lle, jos hiilihydraatit ja insuliini ovat samalla rivillä.

   → Jos hiilihydraatteja ei poisteta tarkoitetulla tavalla ja lisäät hiilihydraatteja tässä kuvatulla tavalla (6.), COB on liian suuri, mikä voi johtaa liian suureen insuliinin annosteluun.

6. Syötä oikea hiilihydraattimäärä uudelleen (alanavigoinnin **Hoidot → Hiilihydraatit** tai [pikatoimintopalkin](#quicklaunch) **Hiilihydraatit**-painike) ja varmista, että asetat oikean tapahtuma-ajan.
7. Jos hiilihydraatit ja insuliini ovat samalla rivillä, sinun on lisättävä myös insuliinimäärä. Varmista, että asetat oikean tapahtuma-ajan, ja tarkista päänäkymän IOB uuden merkinnän vahvistamisen jälkeen.

### Tilapäinen basaali

![Tilapäinen basaali](../images/Maintenance/TreatmentsView2.png)

Loopin asettamat **tilapäiset basaalit** näytetään tässä. Kun merkinnällä on vielä vaikutusta IOB:hen, tieto näytetään tason vieressä (rivi **1**). Se voi olla:
* Positiivinen IOB, jos tilapäinen basaali oli suurempi kuin profiilissa asetettu
* Negatiivinen IOB nollabasaalin aikana (kuten rivillä **1**) tai jos tilapäinen basaali oli pienempi kuin profiilissa asetettu

Merkintöjen poistaminen vaikuttaa vain Nightscoutin raportteihisi ja todennäköisesti vääristää todellisen IOB:si – sitä ei suositella.

Rivin vasemmassa reunassa oleva punainen S tarkoittaa ”Suspend” (keskeytetty): niin käy, kun basaalia ei parhaillaan annostella. Tämä on normaali tilanne esimerkiksi podin vaihdon aikana.

### Tilapäinen tavoite

![Tilapäinen tavoite](../images/Maintenance/TreatmentsView3.png)

Tilapäisten tavoitteiden historia näkyy tässä.

### Profiilin vaihto

![Profiilin vaihto](../images/Maintenance/TreatmentsView4.png)

Profiilin vaihtojen historia näkyy tässä. Voit nähdä useita merkintöjä aina, kun vaihdat profiilia: rivi **1**, joka on tallennettu sekä NS:ään että pumpun historiaan (Pump History), vastaa varsinaista vaihtoa. Rivi **2**, joka on tallennettu Nightscoutiin mutta ei pumpun historiaan, vastaa käyttäjän tekemää profiilin vaihdon pyyntöä.

Merkintöjen poistaminen vaikuttaa vain Nightscoutin raportteihisi eikä koskaan muuta nykyistä profiilia.

Voit kopioida **profiilin vaihdon** rivillä **2** näkyvällä **Kloonaa**-painikkeella. Lisätietoja on kohdassa [AAPS-profiilisi > Profiilien hallinta](#your-aaps-profile-clone-profile-switch).

### Careportal

![Care portal](../images/Maintenance/TreatmentsView5.png)

Tämä välilehti näyttää kaikki Nightscoutiin tallennetut muistiinpanot ja Careportal-merkinnät.

(AapsScreens-running-mode)= (aaps-screens-running-mode)=
### Käyttötila

![Käyttötila](../images/Maintenance/TreatmentsView6.png)

Tämä välilehti näyttää [loopin tilan](#AapsScreens-loop-status) muutosten historian: open, closed, LGS, suspend, disconnect.

### Käyttäjän merkintä

![Käyttäjän merkintä](../images/screens/treatments_user_entry.png)

Tämä välilehti luettelee toiminnot, jotka käyttäjä tai **automaatio** on tehnyt **AAPS**:ssä (loopin tilan muutokset, profiilin vaihdot, hoidot, asetusten viennit...). Näitä merkintöjä ei lähetetä Nightscoutiin.

------

## Mitä eroa on Nightscoutilla ja Tidepoolilla?

Nightscoutiin käyttäjä voi tallentaa **AAPS:n** tiedot, ja se tarjoaa monipuolisia [raportointityökaluja](https://nightscout.github.io/nightscout/reports/).

Tidepoolissa taas käyttäjä voi [tarkastella tietojaan](https://www.tidepool.org/viewing-your-data), ja se tarjoaa [helpon tavan jakaa tiedot diabeteshoitotiimisi kanssa](https://www.tidepool.org/providers/how-it-works#tidepool-data-platform).