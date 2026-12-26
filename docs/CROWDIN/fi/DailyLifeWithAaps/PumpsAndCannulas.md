# Pumput ja kanyylit

## Infuusiosettien vaihto: insuliinisäiliöt ja kanyylit

Alla kuvattu toimenpide koskee vain letkullisia pumppuja, ei patch-pumppuja (letkuttomat pumput), kuten Omnipod, Medtrum Nano, Accu-Chek Solo jne. Tätä toimenpidettä kutsutaan joskus ”setin vaihdoksi”: ”täydessä” setin vaihdossa vaihdetaan insuliinisäiliö ja kanyyli, ”osittaisessa” setin vaihdossa vain kanyyli.

Patch-pumput täyttyvät ja täyttävät kanyylinsa itse omassa aktivointiohjelmassaan, ja niiden kanyyli on jo kehossa. **AAPS** ei tarjoa niille täyttötoimintoa: **Esitäyttö/täyttö** ei näy **Hallinta**-paneelissa eikä pikatoimintopalkissa. Poikkeus on [Equil](../CompatiblePumps/Equil5.3.md), jonka voi irrottaa pohjalevystään ja täyttää ilmaan. Katso pumppusi sivu kohdasta [Yhteensopivat pumput](../Getting-Started/CompatiblePumps.md).

Ampullia tai säiliötä ei voi vaihtaa fyysisesti **AAPS**:n kautta, vaan vaihto tehdään suoraan pumpulla. Kun vaihto on tehty, se on kirjattava **AAPS**:ään käsin.

(pumps-cannulas-changing-reservoir-and-cannula)=
### Ohje sekä pumpun säiliön että kanyylin vaihtamiseen

1. In **AAPS**, disconnect the pump: tap the BG circle on the main screen to open the [running mode](#AapsScreens-loop-status) and select **Disconnect pump** for 1 hour. The arrow around the BG circle turns grey with a pause mark, and the profile pill shows that the pump is disconnected.

2. Vaihda insuliinisäiliö fyysisesti: irrota pumppu kehostasi ja vaihda säiliö/ampulli ja kanyyli valmistajan ohjeiden mukaan.

3. Täytä letku ja kanyyli: tämän voi tehdä suoraan pumpulla. Poista letkusta varmasti kaikki ilmakuplat.

4. Kiinnitä uusi kanyyli kehoon. Kun kanyyli on asetettu ja neula poistettu, kiinnitetyssä kanyylissa on pieni ilmarako, joka on myös täytettävä. Näin kirjaat tämän **AAPS**:ään ja täytät kanyylin: avaa **Esitäyttö/täyttö** (päänäkymän laajennetusta tilapaneelista, **Hallinta**-paneelista tai [pikatoimintopalkin](QuickLaunch.md) painikkeena) ja valitse tilanteen mukaan **Kirjaa kanyylin vaihto** ja/tai **Kirjaa insuliinisäiliön vaihto**, jotta vaihto kirjataan. Paina nyt kanyylin oletustäyttömäärää (se on yleensä noin 0,3 U, mutta tarkista, että arvo on oikea kanyylillesi) ja valitse **OK**. Lue yhteenvetoviesti ja vahvista täyttö napauttamalla **OK**.

   ![Esitäyttö/täyttö Hallinta-paneelissa letkullisella pumpulla](../images/v4/Screens/manage_sheet_tube_pump.png)


5. Yhdistä pumppu takaisin **AAPS**:ssä: paina harmaata pistokekuvaketta ja valitse **Yhdistä pumppu uudelleen**, jotta looppaus jatkuu.

### Hyödyllistä tietoa insuliinin ja kanyylin vaihdosta

* Kanyylin vaihdon kirjaaminen palauttaa Autosensin arvoon 100 %. Se nollaa myös vastaavat kanyylin/insuliinin tilavalot ja iät **AAPS**:n päänäkymässä.

* Voit asettaa tai säätää oletustäyttömääriä **Esitäyttö/täyttö**-asetuksissa – kirjoita ”prime” päänäkymän hakupalkkiin avataksesi ne (katso [Asetukset](../SettingUpAaps/Preferences.md)). Katso kanyylipakkauksen käyttöohjeesta, montako yksikköä kanyylisi täyttöön tarvitaan (määrä riippuu neulan ja letkun pituudesta).

* **AAPS** ei ota täyttötoiminnolla annosteltua insuliinia huomioon laskiessaan aktiivista insuliinia (IOB), ja se merkitään [Hoitohistoria](#aaps-screens-treatments)-näkymään nimellä ”Esitäyttö”.
* **Esitäyttö/täyttö** toimii myös, kun pumppu on [irrotettu](#pumps-cannulas-disconnecting) **AAPS**:ssä, joten pumppua ei tarvitse yhdistää takaisin ennen uuden setin täyttöä. Se estetään vain silloin, kun pumppu itse ilmoittaa, että annostelu on keskeytetty.

* **AAPS** ei myöskään ota huomioon insuliinia, joka on annettu boluksena pumpulta pumpun irrotuksen aikana. Jos annat boluksen suoraan pumpulta, kun **AAPS** on irrotettu, voit pumpun takaisin yhdistämisen jälkeen kirjata tämän insuliinin (antamatta sitä boluksena) **Insuliini**-ikkunassa (katso alta [Annetun insuliinin kirjaaminen ilman bolusta](#pumps-cannulas-announce-insulin)).

### Kanyyliin, pistokohtaan, letkuun ja/tai pumppuun liittyvät ongelmat

Jos olet varma, ettet ole saanut insuliinia jonkin aikaa, vaikka **AAPS** on kirjannut sen annetuksi, ja tiedät tarkalleen, milloin ongelma alkoi (_esim._ poistat kanyylin ja huomaat, että se taittui asettamisen aikana), voit korjata tämän **AAPS**:ssä. Muista kuitenkin, että insuliini on ehkä sittenkin annosteltu, mutta se vaikuttaa jostain syystä hitaasti.

```{admonition} Caution - Risk of Hypoglycemia
:class: danger
Poista insuliinin annostelu **AAPS**:stä vain ÄÄRIMMÄISEN varovasti, sillä insuliinia on _voitu_ todellisuudessa annostella, ja seuraa verensokeria tarkasti seuraavat 24 h.
```

Jos haluat poistaa boluksia ja SMB:itä, joiden tiedät jääneen annostelematta, avaa **valikko** (☰), valitse [Hoitohistoria](#aaps-screens-treatments) ja poista **Hiilihydraatit ja bolus** -välilehdellä kirjatut boluksesi varovaisesti alkaen hetkestä, jolloin ongelma tapahtui. Tämä korjaa aktiivisen insuliinin (IOB) arvon, joka on keskeinen **AAPS**:n laskelmille; kun palaat päänäkymään, näet, että IOB on pienentynyt. Huomaa, että et voi poistaa basaali-insuliinia, jonka **AAPS** laskee annostelluksi, joten **AAPS** ottaa sen edelleen huomioon.

Jos insuliinin annostelun ongelma on vähemmän ilmeinen, _esim._ vuoto, tukos tai insuliinin valuminen kanyylia pitkin (tunneling), etkä tiedä, milloin ongelma alkoi, tai uskot, että osa insuliinista annosteltiin, sinun on oltava varovainen. Voit huomata nämä ongelmat esimerkiksi insuliinin ”hajusta”, märästä kiinnitystarrasta, korkeista glukoosiarvoista tai hälytyksestä. Koska et koskaan tiedä, paljonko insuliinia ihoosi on päätynyt (ja se voi alkaa vaikuttaa jonkin ajan kuluttua), on vaikea määrittää oikeaa insuliinimäärää, joka pitäisi vähentää nykyisestä aktiivisen insuliinin (IOB) arvosta. Yksi tapa on keskeyttää looppaus 5 tunniksi (tai oman insuliinin vaikutusaikasi (DIA) ajaksi) sen jälkeen, kun olet korjannut insuliinin annosteluongelman, ja jatkaa looppausta sen jälkeen. Näin IOB on oikein, kun aloitat looppauksen uudelleen.

(pumps-cannulas-disconnecting)=
## Pumpun irrottaminen suihkun tai liikunnan ajaksi

Jos irrotat pumpun suihkun, kylvyn, uinnin, kontaktilajien tai muun toiminnan ajaksi, sinun on kerrottava **AAPS**:lle, ettei insuliinia annostella, jotta IOB pysyy oikeana. The pump can be disconnected from the [running mode](#AapsScreens-loop-status) on the main screen: tap the BG circle and select **Disconnect pump** with the duration you need. Jos toiminta kestää suunniteltua kauemmin, avaa sama ikkuna uudelleen ja valitse uusi kesto kohdasta **Irrota pumppu**: irrotus pitenee, ja uusi kesto alkaa tästä hetkestä. Pumppua ei tarvitse yhdistää ensin takaisin.

Koska et saa insuliinia pumpun ollessa irrotettuna, sinun kannattaa yhdistää pumppu takaisin kahden tunnin välein ja korvata puuttuva basaali. Voit tehdä tämän yhdistämällä pumpun, antamalla puuttuvan basaalin määrän (_esim._ kahdelta viimeiseltä tunnilta) boluksena ja irrottamalla pumpun sitten uudelleen. Näin vältät vakavan insuliinin puutteen, joka voi johtaa diabeettiseen ketoasidoosiin (DKA). Jos pumpun yhdistäminen takaisin on hankalaa toiminnan aikana (kanyylin kohta on _esim._ märkäpuvun alla), harkitse pistosta insuliinikynällä. Tämän pistoksen voi kirjata **AAPS**:ään, eikä sitä tarvitse kirjata pistoshetkellä (merkitse vain pistoksen aika muistiin), koska voit pumpun takaisin yhdistämisen jälkeen kirjata insuliinin ja asettaa sen todellisen antoajan taaksepäin.

(pumps-cannulas-announce-insulin)=
## Annetun insuliinin kirjaaminen ilman bolusta

Näin kirjaat insuliinin, joka annettiin pumpulta **AAPS**:n ollessa irrotettuna, tai kynäpistokset: avaa [Insuliini-ikkuna](#aaps-screens-buttons-insulin) (alanavigoinnin **Hoidot** tai QuickLaunch-painike), syötä määrä yksikköinä ja ota käyttöön **Bolus vain kirjataan (pumppu ei annostele sitä)**. Sen jälkeen **Aika**-rivillä (asetettu arvoon **Nyt**) voit kirjata pistoksen todellisen ajan: voit jättää sen huomiotta, jos pistos annettiin äskettäin. Jos bolus annettiin jokin aika sitten, siirrä aikaa taaksepäin painikkeella **-** (_esim._ -30 min) tai avaa rivi nuolikuvakkeella ja valitse tarkka päivämäärä ja aika. **AAPS** ottaa sitten huomioon insuliinin vaikutusajan ja laskee sen mukaan, paljonko insuliinia elimistössä vielä on.

Jos käytät **AAPS**:ää omaisena, voit irrottaa (ja yhdistää takaisin) pumpun etänä hyvin helposti [SMS-komennolla](../RemoteFeatures/SMSCommands.md), esimerkiksi komennoilla "pump disconnect 120" ja "pump connect 120". Etäirrotuksen kesto voi olla 1–120 min (tässä esimerkissä 120 minuuttia). Tämä on erittäin hyödyllistä, jos **AAPS**-puhelimeen on hankala päästä käsiksi, esimerkiksi kun se on pumppuvyössä uimahalliin juoksevalla lapsella tai teini vartioi sitä tarkasti (tai käyttää sitä).

## Pumpun yhdistäminen takaisin liikunnan jälkeen

Pitkän irrotuksen (1–2 tuntia) jälkeen on melko tavallista, että **AAPS** laskee IOB:si olevan nyt negatiivinen. Kun yhdistät pumpun takaisin, voit mieltymyksesi, nykyisen glukoosiarvon, suunnitellun ruokailun tai tulevan liikunnan mukaan joko:

a) Yhdistää pumpun vain takaisin **AAPS**:ssä (harmaa muuttuu vihreäksi, closed loop -käytössä) ja antaa **AAPS**:n aloittaa insuliinin annostelu uudelleen

_tai_

b) Jos haluat toimia aggressiivisemmin (esimerkiksi olet menossa kohti hyperglykemiaa), voit avata [boluslaskurin](#aaps-screens-bolus-wizard) ja antaa boluksen nollalle hiilihydraatille, jolloin laskettu puuttuva insuliini annostellaan heti boluksena.

Kumpi tapa sopii sinulle paremmin, on hyvin yksilöllistä, ja sen löytää parhaiten kokeilemalla.


(Aapsscreens-site-rotation)=
## Pistokohtien kierto

**Hallinta → Pistokohtien kierto** avaa Pistokohtien kierto -ikkunan View mode -tilassa (katselutila):

- Ylhäällä olevilla kahdella painikkeella (kanyylikuvake ja sensorikuvake) voit näyttää vain kanyylien kohdat, vain sensorien kohdat tai molemmat
- Kaikki viimeisten 45 päivän kanyylin- ja sensorinvaihtotapahtumat ovat käytettävissä.
- Napauta pistokohdan aluetta tai yhtä alla olevan luettelon merkintää, niin luettelossa näkyvät vain valitun alueen merkinnät. Valittu alue korostetaan vaaleanvihreällä.
- Napauta merkinnän vieressä olevaa **kynä**kuvaketta, niin muokkausnäkymä avautuu ja voit päivittää merkinnän pistokohdan sijainnin, nuolen tai muistiinpanon

![Katselutila](../images/SiteRotation/ViewMode.png)

- **Ratas**kuvake (oikealla ylhäällä) avaa asetukset: **Käyttäjäprofiili pistokohtien kiertoon** avaa ikkunan, jossa valitset **Mies**, **Nainen** tai **Lapsi**, ja kytkimillä **Hallitse pumpun pistokohtien kiertoa** ja **Hallitse CGM:n pistokohtien kiertoa** valitset, mitä pistokohtia hallitset.

![Asetukset](../images/SiteRotation/Settings.png)

![Käyttäjäprofiili pistokohtien kiertoon -ikkuna](../images/SiteRotation/Type.png)

*Huomautus: tämä asetus määrää, avautuuko Pistokohtien kierto -ikkuna (Edit mode) automaattisesti, kun uusi merkintä tehdään ”Esitäyttö/täyttö”- tai ”Sensorin asetus” -painikkeella.*

- Jos kanyylin vaihto on tehty suoraan pumpulta, sinun on avattava katselutila ja muokattava uutta merkintää, jotta voit valita sijainnin ja nuolen

Muokkaustilassa voit valita valittuun merkintään liittyvän sijainnin, nuolen ja muistiinpanon:

- Muokattava merkintä näkyy kehokuvien alapuolella tyyppikuvakkeineen (kanyyli tai sensori)
- Etu- ja takanäkymä näkyvät vierekkäin: napauta aluetta, johon asetit sen
- Kun pistokohta on valittu (korostettu vihreällä), alla olevassa luettelossa näkyvät kaikki tähän kohtaan viimeisten 45 päivän aikana tehdyt merkinnät.

![Muokkaustila](../images/SiteRotation/EditMode.png)

- Voit lisätä valinnaisen nuolen napauttamalla merkinnän oikealla puolella olevaa nuolikuvaketta: **Valitse nuoli** -ikkunassa voit määrittää tarkemman kohdan tai podin asennon

![Sijainti](../images/SiteRotation/EditModeSub.png)

- Voit myös lisätä valitusta pistokohdasta muistiinpanon (**Muistiinpano**)
- Tallenna pistokohta napauttamalla **tallennus**kuvaketta (oikealla ylhäällä)

Suodatuksen voi tehdä kuvassa graafisesti tai napauttamalla luettelossa olevaa hoitotapahtumaa Poista suodatus napauttamalla kuvaa minkä tahansa pistokohdan ulkopuolelta

![Suodatus](../images/SiteRotation/Filtering.png)
