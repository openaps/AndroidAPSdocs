(Insulin-Concentration)=
# Insuliinin pitoisuus

```{warning}
Kaikki kaupalliset pumput on suunniteltu käytettäviksi **VAIN** U100-insuliinin kanssa. Muun insuliinipitoisuuden käyttäminen pumpussa voi olla vaarallista. Vaikka yhä useampi käyttäjä käyttää AAPS:ää muiden pitoisuuksien kanssa, muunnos on aina hallittava ja se johtaa usein virheisiin (jopa hyvin kokeneilla käyttäjillä!).
```

## Insuliinin perusasioiden kertaus

Tässä luvussa käydään läpi insuliinin mittaamisen ja annostelun keskeiset käsitteet.

### Insuliiniyksikkö: vaikutuksen mitta

Insuliinia mitataan **kansainvälisinä yksikköinä (IU)**, jotka kuvaavat sen biologista aktiivisuutta (kykyä laskea verensokeria), eivät pelkkää fyysistä massaa.

- **Määritelmä:** 1 IU vastaa tietyn insuliinimäärän aktiivisuutta, joka on standardoitu **noin 0,04167 mg:aan**.
- **Tärkeää:** ”Yksikkö” tarkoittaa samaa biologista vaikutusta kaikissa insuliinityypeissä, mikä takaa yhdenmukaisen annostelun.

### Insuliinipitoisuudet

Insuliinia on eri vahvuisena, ja vahvuus määritellään yksikköinä millilitraa (ml) kohden.

- **U100:** Maailmanlaajuinen standardi, sisältää **100 IU/ml**.
- **U200–U500:** Väkevämmät insuliinit (esim. U200 sisältää 200 IU/ml) pienempiä pistosmääriä varten.
- **U40/U50:** Harvinaisempia, historiallisia pitoisuuksia (40 IU/ml ja 50 IU/ml). **U40 vaatii U40-insuliinille tarkoitetut ruiskut.**
- **Laimentaminen käsin:** Kliininen käytäntö, jolla valmistetaan hyvin laimeaa insuliinia (esim. U50, U10) harvinaisiin tilanteisiin, kuten vastasyntyneiden hoitoon tai äärimmäiseen insuliiniherkkyyteen. Tämä vaatii huolellista apteekkivalmistusta.

```{admonition} Critical Warning
:class: danger
Pitoisuuden käyttäminen laitteella, jolle se ei sovi, on erittäin vaarallista ja voi aiheuttaa vakavan yli- tai aliannostuksen. **Tarkista aina kolmesti, että insuliinin pitoisuus vastaa ruiskun, kynän tai pumpun määrityksiä.**
```

## Milloin käytetään muuta kuin standardipitoisuutta?

Vaikka insuliinipumput on suunniteltu U100-insuliinille, tietyt lääketieteelliset tilanteet vaativat muita kuin standardipitoisuuksia. Nämä tilanteet vaativat äärimmäistä varovaisuutta ja huolellista hallintaa.

### Käyttötapaus 1: laimennettu insuliini hyvin pieniin annoksiin

- **Tilanne:** Tyypin 1 diabeteksen hoito hyvin pienillä vauvoilla ja taaperoilla.
- **Ongelma:** Heidän insuliinintarpeensa on niin pieni, että pumpun pienin annosteltava annos (esim. 0,05 U) voi silti olla liian suuri. Tarkka glukoositasapaino on silloin vaikea saavuttaa, ja hypoglykemian riski on suuri.
- **Ratkaisu:** Käytä hyvin laimeaa insuliinia (esim. U10, eli 10 IU/ml).
- **Vaikutus:** Tämä suurentaa nestemäärää, joka annostellaan insuliiniyksikköä kohden. Kun insuliinin ”paketeista” tehdään tilavuudeltaan suurempia mutta pitoisuudeltaan heikompia, annosta voi säätää paljon hienojakoisemmin ja annostelu on tarkempaa pumpun nykyisillä asetuksilla.

```{admonition} Critical Safety Note on Dilution
:class: danger
Insuliinin laimentaminen on suuren riskin toimenpide, jota ei saa koskaan yrittää kotona ilman erityistä koulutusta ja lääkärin valvontaa. Sen saa tehdä vain terveydenhuollon ammattilainen tai koulutettu omainen käyttäen steriiliä laimennusnestettä, joka on tarkoitettu juuri kyseiselle insuliinityypille. **Älä koskaan käytä vesijohtovettä, keittosuolaliuosta tai mitään muuta nestettä**, sillä ne voivat tehdä insuliinista tehottoman, muuttaa sen vaikutusta ja tuoda mukanaan vaarallisia epäpuhtauksia.
```

### Käyttötapaus 2: väkevämpi insuliini suureen insuliinintarpeeseen tai merkittävään insuliiniresistenssiin

- **Tilanne:** Aikuisten tai nuorten hoito, joilla on merkittävä insuliiniresistenssi, tai henkilöt, joille tavallisen insuliinin lisäaineet aiheuttavat paikallista kipua.
- **Ongelma:**
  1. **Suuri tarve:** Hyvin suuri päivittäinen insuliinintarve voi ylittää pumpun maksimiboluksen tai päivittäisen annostelun rajat.
  1. **Kipu:** Insuliinin säilöntäaineet voivat aiheuttaa kirvelyä tai ärsytystä infuusion aikana.
- **Ratkaisu:** Käytä väkevämpää insuliinia, kuten U200 (200 IU/ml).
- **Vaikutus:** Tarvittava insuliiniannos annostellaan puolta pienempänä nestemääränä. Käyttäjän on säädettävä pumpun sisäisiä asetuksia (esim. basaalitasot ja bolukset puolitetaan) kaksinkertaisen pitoisuuden vuoksi, jotta annosteltu yksikkömäärä on oikea. Tämä myös pienentää ihon alle annosteltavan, mahdollisesti ärsyttävän nesteen määrää.

## Miten insuliinin pitoisuutta hallitaan AAPS:ssä (AAPS 3 ja aiemmat)?

Muun kuin U100-insuliinin käyttö AAPS-loopissa vaatii huolellista määritystä, jotta ohjelmiston laskelmat vastaavat todellisuudessa annosteltavaa insuliinia. Yksi yleinen tapa on ”muokatun profiilin käyttö”.

### Muokatun profiilin käyttö

Tässä menetelmässä AAPS saadaan uskomaan, että potilaan insuliinintarve on todellista pienempi. Näin kompensoidaan se, että pumppu annostelee väkevämpää insuliinia kuin mille se on suunniteltu. Alla oleva esimerkki koskee U200-insuliinia U100-insuliinille suunnitellussa pumpussa.

- **Perusongelma:** U100-insuliinille suunniteltu pumppu on kalibroitu annostelemaan **10 µl** **1 yksikköä** kohden. Jos täytät sen U200-insuliinilla (1 yksikkö U200-insuliinia vastaa **5 µl** insuliinia), pumppu annostelee **10 µl** insuliinia, kun valitset pumpussa **1 yksikön**, mutta tämä tilavuus sisältää nyt **2 yksikköä U200-insuliinia**. Tämä johtaa 100 %:n yliannostukseen.
- **Ratkaisu ”profiilin vaihto 50 %”:** Tämän korjaamiseksi potilaan koko hoitoprofiili skaalataan AAPS:ssä ”kaksi kertaa heikommaksi”.
  1. Käyttäjä luo tavallisen U100-profiilinsa pohjalta uuden profiilin käyttämällä toimintoa ”profiilin vaihto **50 %**”.
  1. Näin syntyy uusi profiili, jossa:
     - **Basaalitasot** puolitetaan.
     - **Hiilihydraattisuhde (IC)** kaksinkertaistetaan (esim. 1:10 g muuttuu 1:20 g:ksi).
     - **Insuliiniherkkyys (ISF)** kaksinkertaistetaan (esim. ”1 yksikkö laskee verensokeria 50 mg/dL (2,8 mmol/L)” muuttuu muotoon ”1 yksikkö laskee sitä 100 mg/dL (5,6 mmol/L)”).
- **Korjattu tulos:** AAPS uskoo nyt, että potilas tarvitsee vain puolet insuliinista. Kun AAPS laskee ja käskee **1 yksikön** boluksen, pumppu (suunniteltu U100-insuliinille mutta täytetty U200-insuliinilla) annostelee **10 µl**, joka sisältää **2 todellista yksikköä U200-insuliinia**. Koska AAPS laski annoksen ”puolivahvan” profiilin perusteella, tämä **2 todellisen yksikön** annos on oikea, tarkoitettu annos. Loopin ”puolivahva” laskenta vastaa pumpun ”kaksinkertaista” annostelua.

```{admonition} Critical Risks and Common Errors
:class: caution

Tämä menetelmä tuo merkittäviä riskejä, koska sovelluksen tiedot ja fyysinen todellisuus ovat jatkuvasti ristiriidassa.

**Päävirhe: ”ulkoisen boluksen” ristiriita**

Yleisin virhe tapahtuu, kun insuliinia annostellaan ja kirjataan AAPS–pumppu-järjestelmän **ulkopuolella**.

- **Tilanne:** AAPS laskee muokatulla profiililla aterialle **5 yksikön** boluksen. Käyttäjä pistää sen U200-kynällä.
- **Kaksoisvirhe:**
  1. **Väärä annoksen valinta:** Käyttäjä ajattelee ”AAPS laskee 5 yksikköä” ja odottaa U200-kynän vuoksi annostelevansa **5 todellista yksikköä U200-insuliinia** ilman mitään muunnosta. Koska profiili on kuitenkin puolitettu, keho tarvitsee todellisuudessa **10 todellista yksikköä**. Tämä on **50 %:n aliannostus**, joka voi johtaa hyperglykemiaan.
  1. **Väärä aktiivisen insuliinin (IOB) laskenta (yliarvioitu IOB):** Kun käyttäjä kirjaa tämän ulkoisen boluksen AAPS:ään, hän kirjaa **5 yksikköä**. Tämä on väärin. Koska AAPS-profiili on U200-insuliinille, **1 yksikkö AAPS:ssä vastaa 2 todellista yksikköä**. Siksi kynällä annostellut 5 todellista yksikköä pitäisi kirjata sovellukseen **2,5 yksikkönä**. Kirjaamalla 5 yksikköä käyttäjä yliarvioi IOB:n 100 %. AAPS luulee nyt, että aktiivisena on 5 ”väkevöityä yksikköä” (vastaa 10 todellista yksikköä), vaikka aktiivisena on vain 5 todellista yksikköä. Tämän vuoksi loop voi vähentää basaali-insuliinia tai pienentää tulevia boluksia, mikä lisää alkuperäisen aliannostuksen aiheuttamaa hyperglykemian riskiä.

**Muut riskit:**

- **Harhaanjohtavat tiedot ja raportit:** Kaikki AAPS:n tai Nightscoutin tiedot – myös IOB, päivän kokonaisinsuliiniannos (TDD) ja historiaraportit – ovat ”väkevöityinä yksikköinä”. Tämä antaa vääristyneen kuvan käyttäjälle ja hänen hoitotiimilleen. Raporttia tarkasteleva lääkäri voi nähdä 30 yksikön TDD:n tietämättä, että potilas sai todellisuudessa 60 todellista yksikköä, mikä johtaa vääriin hoitoarvioihin.
- **Muuttunut ajattelumalli:** Pitkän käytön jälkeen käyttäjä alkaa ”ajatella” sovelluksen puolitetuilla arvoilla. Hän sisäistää, että hänen ISF:nsä on 100 mg/dL (5,6 mmol/L) tai basaalinsa 0,5 U/h, ja unohtaa, että nämä ovat ”väkevöityjä” arvoja. Tämä luo vaarallisen riippuvuuden järjestelmästä, ja käyttäjä menettää otteen todellisesta insuliinintarpeestaan. Se on turvallisuuden kannalta kriittistä pumpun vikaantuessa tai sovelluksen ongelmatilanteissa.

**Johtopäätös:** Tämä menetelmä vaatii ehdotonta valppautta, ja käyttäjän on jatkuvasti muunnettava arvoja sovelluksen ”väkevöidyn maailman” ja fyysisen maailman välillä. Mikä tahansa ulkoinen insuliinin annostelu tai tietojen tarkastelu rikkoo tämän ajattelumallin ja aiheuttaa vakavan riskin. Se muuttaa perusteellisesti jokaisen järjestelmän luvun merkityksen.
```

## Pitoisuusparametrin käyttö (uusi ominaisuus AAPS 4.0:ssa)

Muokatun profiilin riskien vähentämiseksi uusi ominaisuus hallitsee insuliinin pitoisuutta suoraan AAPS:ssä. Tämä ominaisuus tekee muunnokset automaattisesti, joten itse sovellus toimii aina **todellisina kansainvälisinä yksikköinä (IU)**.

### Toimintaperiaate: automaattinen muunnos

Perusperiaate on sovelluksen logiikan ja pumppuyhteyden selkeä erottaminen:

- **AAPS käyttää kansainvälisiä yksiköitä:** AAPS:n päätietokanta, algoritmit, raportit ja lokit **käyttävät aina todellisia IU-yksiköitä**. Tämä tarkoittaa, että IOB, TDD ja hoitoasetukset (basaali, ISF, IC) vastaavat todellisia biologisia insuliiniyksiköitä.
- **Pumppuajuri käyttää väkevöityjä yksiköitä:** Kaikki pumppuajurille lähetetyt tai siltä saadut arvot muunnetaan automaattisesti valitun pitoisuuden perusteella ”väkevöidyiksi yksiköiksi”, joita pumppuajuri käsittelee.
  - **Esimerkki U200-insuliinilla:** Kun käyttäjä pyytää **1 yksikön bolusta**, pumppuajuri saa **0,5 CU (väkevöityä yksikköä)** ennen kuin se lähettää sen pumpulle. Pumppu (asetettu U100-insuliinille) annostelee silloin **5 µl**, joka sisältää **1 IU U200-insuliinia**.

### Hyödyt ja jäljelle jäävät riskit

**Hyödyt:**

- Muokattua profiilia ja siihen liittyviä päässälaskuvirheitä ei enää tarvita.
- Käyttäjät voivat aina ”ajatella” todellisina IU-yksiköinä.
- Kun annat ulkoisen boluksen kynällä, valitse kynästä vain odotettu insuliinimäärä (riippumatta käytetystä kynästä ja insuliinin pitoisuudesta). Muunnosta ei tarvita, koska U100- ja U200-kynissä yksiköt valitaan aina IU-yksikköinä.
- Kaikki AAPS:n raportit ja tiedot (TDD, IOB) ovat todellisina IU-yksiköinä, mikä selkeyttää tilannetta käyttäjälle ja hänen hoitotiimilleen.
- Ulkoisten bolusten väärin laskemisen riski poistuu, koska ne kirjataan todellisina IU-yksiköinä.

**Jäljelle jäävät riskit:**

- **Ajattelumallin muutos:** Käyttäjien, jotka siirtyvät pois ”muokatun profiilin” menetelmästä, on vaihdettava profiilinsa takaisin oikeaan todelliseen profiiliin (eli kaksi kertaa vahvempaan, jos he tulevat U200-insuliinista), ja he tarvitsevat aikaa **ajattelumallinsa** muuttamiseen. Kun he ovat tottuneet sovelluksen ”väkevöityihin” arvoihin, heidän on opittava uudelleen luottamaan kaikkialla näytettäviin **todellisiin, piilottamattomiin IU-arvoihin**. Tähän sopeutumisjaksoon liittyy väärintulkinnan riski.
- **Bolus suoraan pumpusta:** Pumpun oman bolustoiminnon käyttö (AAPS:n ohi) johtaa 100 %:n yliannostukseen, koska pumppu annostelee U200-insuliinia U100-tilavuuslaskelmilla.
- **Yleinen varoitus:** Muiden kuin standardipitoisuuksien käyttö on edelleen riskejä sisältävä edistynyt menetelmä, eikä sitä suositella virallisesti.

```{admonition} Never use the pump's own interface (tube pump users) to deliver a bolus manually
:class: danger
Kiinnitä pumppuusi pysyvä muistilappu **”U200-insuliini”**, jotta et koskaan unohda sitä!
```

### Käyttöliittymän näkymät

Selkeyden vuoksi käyttöliittymä näyttää tarvittaessa sekä todelliset että väkevöidyt yksiköt. Huomaa, että käyttöliittymä ei muutu, jos nykyinen insuliini on U100.

**Esimerkkejä näkymistä:**

- **Boluksen eteneminen -valintaikkuna:**
  - Boluksen eteneminen -valintaikkuna on osa AAPS:n pääsovellusta, joten siinä näytetään vain IU-tiedot (käyttäjän valinnan mukaisesti): **`2.50 U / 10.00 U delivered`**
- **Pumppuajurin näkymä (nykyinen tila):**
  - Pumpun yleisnäkymässä annosteltu määrä näytetään molempina yksikköinä; esimerkiksi jos `U200` on valittu: **`Last Bolus: 10 U (5 CU) (10')`**

**Huomaa:** Molemmat yksiköt (U ja CU) näkyvät vain pumpun pääyleisnäkymässä. Pumpustasi riippuen joissakin muissa näkymissä voidaan näyttää vain väkevöidyt yksiköt. Pumppuajurien historiatiedot ovat yleensä edelleen ”väkevöityinä yksikköinä”.

### Ominaisuuden käyttöönotto

Luontaisten turvallisuusriskien vuoksi tämä parametri ei ole oletuksena käytössä. Ota se käyttöön suorittamalla tehtävä 3 ja ottamalla käyttöön **Insuliinin pitoisuuden tuki** kohdassa Yleiset asetukset.

### Uuden insuliinin luominen eri pitoisuudella

Jos haluat luoda insuliinin eri pitoisuudella, avaa ensin **Hallinta → Insuliiniasetukset**.

- Napauta näytön alareunan ”+”-kuvaketta.
- Valitse uusi haluttu pitoisuus pudotusvalikosta (saatavilla ovat U10, U20, U50, U100 ja U200).
  - Laimennetut pitoisuudet, kuten U10, U20 tai U50, ovat lapsille, joiden basaalitasot ovat hyvin pieniä.
  - U200 on lähinnä aikuisille, joiden insuliinintarve on suuri.

  ![Pitoisuuden pudotusvalikko Insuliiniasetukset-näkymässä](../images/v4/Insulin/insulin_concentration_dropdown.png)

- Säädä huippuaika ja insuliinin vaikutusaika (DIA) ja muokkaa halutessasi insuliinin lempinimeä.
- Napauta näytön oikeassa yläkulmassa olevaa tallennuspainiketta.

Tässä vaiheessa insuliini on luotu, mutta sitä ei voi valita suoraan **Insuliiniasetukset** -näkymästä.

### Pitoisuuden vaihtaminen U100:sta Uxxx:ään (AAPS 4)

```{admonition} Switching concentration is only allowed during a reservoir or patch/pod change
:class: warning
Turvallisuussyistä AAPS kirjaa pitoisuuden vaihdon vain säiliön vaihdon tai patch-pumpun / podin vaihdon yhteydessä.
```

Kun aloitat U100-insuliinista, koko profiilisi, historiatietosi ja raporttisi ovat kansainvälisten yksiköiden standardin mukaisia, joten vaihto on hyvin ”helppo”:

- Patch-pumpussa tai podissa pumpun vaihtoon kuuluu oma vaihe, jossa valitset siihen laitetun insuliinin.
- Letkupumpussa napauta Esitäyttö/täyttö-painiketta (insuliinin vaihtoa varten) päänäkymässä (laajennettu tilapalkki) ja napauta sitten ”Vaihda”-painiketta.

1. Valitse haluttu pitoisuus pudotusvalikosta (esim. `U200`).
1. Valitse sitten oikea insuliini alta. Kunnes vahvistat, insuliinin nimen yläpuolella lukee **Otetaan käyttöön** (eikä **Nyt käytössä**).

   ![Valittu mutta vielä vahvistamaton insuliini: Otetaan käyttöön](../images/v4/Insulin/insulin_will_be_activated.png)

1. **Tärkeää:** pitoisuuden vaihto kirjataan AAPS:ään vasta, kun profiilin vaihto on viety pumppuun.
   - Tämä vaihe on pakollinen kaikissa patch-pumpuissa ja podeissa.
   - Letkupumpuissa odota, että profiilin vaihto viedään pumppuun, tai tee se kohdassa **Hallinta → Profiili** tai **Insuliiniasetukset**.

Siinä kaikki!

```{admonition} If the profile cannot be written to the pump
:class: warning
Uusi insuliini on jo pumpussa ennen kuin uuden pitoisuuden profiili kirjoitetaan siihen. Ennen kuin profiili on kirjoitettu, pumppu annostelee väärän määrän insuliinia.

- Kun profiilia ei ole vielä kirjoitettu, **AAPS** hylkää bolukset, SMB:t, TBR:t ja jatketut bolukset: *Uuden insuliinin profiilia ei ole vielä kirjoitettu pumppuun. Insuliinia ei voi antaa ennen kuin se on kirjoitettu.* Esitäyttö ja peruminen toimivat edelleen.
- Jos profiilin kirjoittaminen epäonnistuu, **AAPS** antaa **Insuliinin vaihto epäonnistui** -hälytyksen ja toistaa sen jokaisella uudella yrityksellä, kunnes profiili on kirjoitettu. **Irrota tai poista pumppu**, tarkista verensokerisi ja anna tarvittaessa insuliinia muulla tavalla. Yhdistä pumppu uudelleen vasta, kun profiili on kirjoitettu.
- Jos itse esitäyttö epäonnistuu, insuliinia ei myöskään vaihdeta. Jos uusi insuliini on jo pumpussa, älä yhdistä pumppua, ja tee insuliinin vaihto uudelleen.
```

Jos tilapäinen **profiilin vaihto** (vaihto, jolla on kesto) on käynnissä, kun vaihdat insuliinin, uusi insuliini annetaan myös profiilille, joka palaa käyttöön tilapäisen vaihdon päättyessä. Vanha insuliini ei palaa käyttöön.

### Pitoisuuden vaihtaminen, kun käytät U200-insuliinia 50 %:n profiilin kanssa (AAPS 4)

Kun pumpussasi on jo U200-insuliinia 50 %:n profiilin kanssa, sinun on tehtävä lisävaiheita verrattuna tavalliseen vaihtoon U100-insuliinista.

Muista, että vaikeinta ei luultavasti ole vaihdon oikea hallinta AAPS:ssä vaan aivojen uudelleenkouluttaminen ajattelemaan ”IU”-yksikköinä ”CU”-yksiköiden sijaan. Kaikki tavalliset bolusarvot (aamiainen, lounas, päivällinen...) ovat kaksi kertaa suurempia, samoin TDD:t, basaalitasot jne. Sinun on oltava hyvin varovainen, ettet tee virheitä ensimmäisten viikkojen aikana, kunnes ”ajattelet taas” kansainvälisinä yksikköinä.

- Valmistele ensin uusi profiili, jonka kaikki arvot ovat kansainvälisten yksiköiden mukaisia:
  - Tee tilapäinen 200 %:n profiilin vaihto tavallisesta käytössä olevasta profiilistasi.
  - Avaa valikko (☰) → **Hoidot**, siirry **Profiilin vaihto** -välilehdelle ja kloonaa uusi 200 %:n profiili (katso [Profiilin vaihdon kloonaus](#your-aaps-profile-clone-profile-switch)).
  - Vaihda takaisin tavalliseen profiiliisi seuraavaan säiliön tai patch-pumpun vaihtoon asti.
  - Siirry kohtaan **Hallinta → Profiili** ja nimeä tämä uusi profiili selkeällä nimellä (siitä tulee tuleva profiilisi, joka liittyy AAPS 4:ssä asetettuun U200-insuliiniin).
- Jos käytät Dynamic ISF (DynISF) -ominaisuutta, sinun on poistettava se käytöstä vähintään viikoksi:
  - Kaikki AAPS:ään tai Nightscoutiin tallennettu historiasi on väärissä yksiköissä (CU), eli puolet todellisesta arvosta kansainvälisinä yksikköinä. Odota vähintään viikko U200-insuliinin käytön jälkeen, ennen kuin otat sen uudelleen käyttöön.
- Nyt olet valmis vaihtamaan insuliinin (uudella **Insuliiniasetukset** -näkymässä määritetyllä U200-insuliinilla) seuraavan insuliinin vaihdon tai podin vaihdon yhteydessä.
- Kun uusi U200-insuliini on otettu oikein käyttöön, muista ottaa käyttöön ensimmäisessä vaiheessa määritetty uusi tavallinen profiili.

## Miten ulkoisia boluksia hallitaan eri kynillä?

### U200-insuliini 50 %:n profiilin kanssa (AAPS 3)

Muista, että kaikkien kynien asteikot ovat kansainvälisinä yksikköinä. Käytitpä mitä kynää tahansa (U100, U200), jos annat ulkoisen boluksen kynällä, sinun on tehtävä muunnos molempiin suuntiin:

- AAPS:stä kynään: jos laskuri ehdottaa bolusta tai sinulla on mielessä tietty määrä, kerro se kahdella, kun valitset määrän kynästä, verrattuna samaan AAPS:stä annettuun bolukseen.
- Kynästä AAPS:ään: jos valitsit kynästä määrän ulkoista bolusta varten, jaa tämä määrä kahdella, kun kirjaat oikean määrän AAPS:ään (Insuliini-painike, ulkoinen bolus), jotta IOB lasketaan oikein CU-yksikköinä (väkevöityinä yksikköinä).

### U200-insuliini AAPS 4:n sisäänrakennetulla pitoisuuden hallinnalla

Asiat ovat paljon yksinkertaisempia, kun AAPS hallitsee pitoisuuden itse: valitse vain odotettu määrä kynästä (riippumatta käytetystä kynästä ja insuliinista) ja kirjaa se AAPS:ään.

- Kun valitset Insuliini-painikkeen kautta ulkoisen boluksen, voit valita minkä tahansa **Insuliiniasetukset** -näkymässä määritetyn insuliinityypin (kynille lähinnä U100, U200). Näin lasketusta IOB:stä tulee hyvin tarkka, vaikka kynällä käytetyn insuliinin huippu ja DIA poikkeaisivat paljon pumpussa käytetyn insuliinin huipusta ja DIA:sta.
