(Open-APS-features-DynamicISF)=
# Dynamic ISF (DynISF)

Tähän asti **AMA**:ssa ja **SMB**:ssä **ISF** määritettiin **profiilissa**, ja se oli kiinteä kullekin päivän määritetylle jaksolle. Todellisuudessa ihmisen **ISF** ei kuitenkaan ole näin kiinteä, vaan se vaihtelee **verensokerin** tason mukaan: kun verensokeri on korkea, käyttäjä tarvitsee enemmän insuliinia laskeakseen **verensokeriaan** 50 mg/dL / 3 mmol/L kuin matalammalla **verensokerilla**. [Autosens](#Open-APS-features-autosens) oli ensimmäinen algoritmi, joka yritti ratkaista tämän ongelman säätämällä **ISF**:ää aterioiden ulkopuolella.

**Dynamic ISF** (myös **DynISF**) palvelee samaa tarkoitusta, mutta on kehittyneempi, koska sitä voi käyttää koko ajan. Sitä suositellaan vain kokeneille käyttäjille, jotka hallitsevat hyvin **AAPS**:n säädöt ja seurannan. Lue alla oleva kohta [Huomioitavaa Dynamic ISF:n käyttöönotossa](#dyn-isf-things-to-consider-when-activating-dynamicisf) ennen kuin kokeilet sitä.

```{admonition} CAUTION - Automations or Profile Percentage change
:class: warning

**Automations** should always be used with care. This is particularly so with **Dynamic ISF**.

When using **Dynamic ISF**, disable any temporary **Profile** change as an **Automation** rule, because it would cause **Dynamic ISF** to be overly aggressive in correction bolusing and result in hypoglycemia. This is the exact purpose of **Dynamic ISF** and so there is no need for **AAPS** to be told to provide additional insulin by way of Automation in the event of high **BGs**.

```

**Dynamic ISF** vaatii, että **AAPS:n** tietokannassa on vähintään 7 päivän **AAPS**-tiedot käyttäjältä.

## Mitä Dynamic ISF tekee?

**Dynamic ISF** säätää insuliiniherkkyyttä (**ISF**) dynaamisesti käyttäjän seuraavien tietojen perusteella:

- päivän kokonaisinsuliiniannos (**TDD**); ja
- nykyiset ja ennustetut verensokeriarvot.

Kun **Dynamic ISF** on käytössä, **profiiliin** syötettyjä **ISF**-arvoja ei käytetä enää lainkaan, paitsi varalla, jos **AAPS**:n tietokannassa ei ole tarpeeksi TDD-tietoja (*eli* sovellus on juuri asennettu uudelleen).

**SMB/AMA** – esimerkki käyttäjän **profiilista**, jossa on käyttäjän asettama kiinteä **ISF**, jota **SMB** ja **AMA** käyttävät.

![Kiinteä ISF](../images/DynamicISF/profile_viewer_isf.png)

**Dynamic ISF** – esimerkki käyttäjän **ISF**:stä, joka muuttuu **Dynamic ISF**:n määrittämällä tavalla.

![Dyn ISF](../images/DynamicISF/DynISF2.png)

Punaisella ympyröity kohta näyttää: `profile ISF` -> `ISF as calculated by DynISF`. <br/> Tämän kohdan napauttaminen avaa ikkunan, jossa on lisätietoja, kuten laskurissa ja hiilihydraattien imeytymisessä käytetty **ISF** (katso alla [ISF:n muut käyttötavat](#dynisf-other-usages-of-isf)).

**DynISF**-arvon voi näyttää myös kuvaajana: napauta päänäkymän kuvaajien alla **Lisää kuvaaja** ja valitse **VHERK** (vaihteleva herkkyys). Se näkyy valkoisena viivana (yllä olevan kuvan alaosassa).

## Miten Dynamic ISF lasketaan?

**Dynamic ISF** määrittää **ISF**:n Chris Wilsonin mallilla eikä käytä käyttäjän **profiiliin** asettamaa kiinteää **ISF**-arvoa. Yksityiskohtainen selitys löytyy täältä: [Chris Wilson on Insulin Sensitivity (Correction Factor) with Loop and Learn, 2/6/2022](https://www.youtube.com/watch?v=oL49FhOts3c).

Käytössä oleva **Dynamic ISF** -kaava on: `ISF = 1800 / ((TDD * DynISF Adjust Factor) * Ln (( current BG / insulin divisor) + 1 ))`

Kaavan muuttujat on kuvattu alla.<br/> Huomautus: `Ln` tarkoittaa luonnollista logaritmia, joka on matemaattinen funktio.

Toteutus käyttää yllä olevaa kaavaa nykyisen **ISF**:n laskemiseen sekä oref1:n [ennusteissa **IOB**, **ZT** (nollabasaali) ja **UAM**](#aaps-screens-prediction-lines). Sitä käytetään myös **COB**:ssä ja boluslaskurissa (katso alla [ISF:n muut käyttötavat](#dynisf-other-usages-of-isf)).

### TDD (päivän kokonaisinsuliiniannos)
TDD lasketaan seuraavien arvojen yhdistelmänä:
1.  7 päivän keskimääräinen **TDD**;
2.  edellisen päivän **TDD**; ja
3.  viimeisten kahdeksan (8) tunnin insuliininkäytön painotettu keskiarvo 24 tunnille laajennettuna.

Yllä olevassa kaavassa käytetty **TDD** painottaa kutakin yllä olevaa arvoa kolmanneksella.

### DynamicISF-säätökerroin

Tämä määritetään käyttäjän **Asetukset**-kohdassa, ja sillä tehdään **Dynamic ISF**:stä aggressiivisempi tai varovaisempi. Katso alla oleva kohta [Asetukset](#dyn-isf-preferences).

### Insuliinijakaja
Insuliinijakaja riippuu käytetyn insuliinin vaikutushuipusta ja on kääntäen verrannollinen huippuaikaan. Lyumjeville arvo on 75, Fiaspille 65 ja tavalliselle nopeavaikutteiselle insuliinille 55.

### Annostelupäätöksissä käytetään ennustettuun verensokeriin perustuvaa ISF:ää

Dynaaminen herkkyys lasketaan **nykyisellä verensokeriarvolla**, ja se näytetään **AAPS**:ssä nykyisenä ISF:änä. Annostelulaskelmissa oref1-algoritmi kuitenkin laskee ja käyttää sen sijaan **Future ISF** -arvoa (tuleva ISF).

Näin estetään liian suuren insuliinimäärän annostelu, kun **verensokeri** on matala tai sen ennustetaan laskevan matalaksi.

**Future ISF** käyttää samaa yllä kuvattua kaavaa, paitsi että se voi käyttää **nykyisen verensokerin** sijaan **pienintä ennustettua verensokeria**. **Pienin ennustettu verensokeri** ([oref1:n laskemana](#aaps-screens-how-predictions-become-a-dosing-decision)) on pienin arvo, johon verensokerisi ennustetaan laskevan koko ennusteen aikana.

* Jos nykyinen **verensokeri** on tavoitteen yläpuolella<br/> **ja** jos **verensokeri** on tasainen, ±3 mg/dL:n sisällä:<br/>kaavassa käytetään verensokerina arvoa `average(minimum predicted BG, current BG)`.
* Jos lopullinen **verensokeri** on tavoitteen yläpuolella ja glukoosiarvot nousevat<br/> **tai** lopullinen **verensokeri** on nykyistä **verensokeria** korkeampi:<br/>kaavassa käytetään verensokerina arvoa `current BG`.
* Muussa tapauksessa:<br/>kaavassa käytetään verensokerina arvoa `minimum predicted BG`.

Yksinkertaistetun selityksen saat alla olevasta kuvakaappauksesta, joka havainnollistaa yllä kuvattua tilannetta. Oranssit pisteet käyttävät **ennustettua verensokeria**, violetit pisteet **keskiarvoa (ennustettu verensokeri, nykyinen verensokeri)** ja siniset pisteet **nykyistä verensokeria**.

![DynISF_BGValue.png](../images/DynamicISF/DynISF_BGValue.png)

(dynisf-other-usages-of-isf)=
## ISF:n muut käyttötavat

### ISF ja COB:n imeytyminen

Kuten sivulla [COB-laskenta](../DailyLifeWithAaps/CobCalculation.md) kuvataan, COB:n imeytyminen lasketaan yleensä tällä kaavalla:   
`absorbed_carbs = deviation * ic / isf`  
Kun **Dynamic ISF** on käytössä, tässä käytetty **ISF** on viimeisten 24 tunnin Dynamic ISF -arvojen keskiarvo.

### ISF boluslaskurissa

Kun käytät [boluslaskuria](#aaps-screens-bolus-wizard), **ISF**:ää käytetään korjauksen lisäämiseen, jos **verensokeri** on tavoitteen yläpuolella.

Kun **Dynamic ISF** on käytössä, tässä käytetty **ISF** on viimeisten 24 tunnin Dynamic ISF -arvojen keskiarvo.

(dyn-isf-preferences)=
## Asetukset

Ota käyttöön valitsemalla **Käytä dynaamista herkkyyttä** kohdassa [Asetukset > OpenAPS SMB](#Preferences-openaps-smb-settings). Uudet asetukset tulevat näkyviin, kun toiminto on valittu.

![Dynamic ISF -asetukset](../images/preferences/settings_dynamic_isf.png)

(dyn-isf-adjustment-factor)=
### DynamicISF-säätökerroin
**Dynamic ISF** perustuu yhteen sääntöön, jonka oletetaan pätevän kaikkiin. Se tarkoittaa, että ihmisillä, joilla on sama **TDD**, olisi sama herkkyys. Koska jokaisella on oma henkilökohtainen herkkyytensä, **säätökerroin** antaa käyttäjän määrittää, onko hän insuliinille herkempi vai vähemmän herkkä kuin ”tavallinen” ihminen.

**Säätökerroin** on arvo väliltä 1–300 %. Se toimii **TDD**-arvon kertoimena.

* Kun nostat arvoa yli 100 %:n, **DynISF** toimii aggressiivisemmin: **ISF**-arvot *pienenevät* (_eli_ **verensokerin** laskemiseen hieman tarvitaan enemmän insuliinia)
* Kun lasket arvoa alle 100 %:n, **DynISF** toimii varovaisemmin: **ISF**-arvot suurenevat (_eli_ **verensokerin** laskemiseen hieman tarvitaan vähemmän insuliinia).

**Adjustment Factor** muuttuu myös, kun otat käyttöön [prosenttiosuudella tehdyn **profiilin vaihdon**](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Pienempi **Profiilin prosenttiosuus** pienentää **Adjustment Factor** -arvoa, ja suurempi **Profiilin prosenttiosuus** vastaavasti suurentaa sitä.

Esimerkiksi jos **Adjustment Factor** on 80 % ja **profiilin vaihto** 80 %:iin tehdään, tuloksena oleva **Adjustment Factor** on `0.8*0.8=0.64`.

Tämä tarkoittaa, että **DynISF**:ää käyttäessäsi voit hienosäätää herkkyyttäsi tilapäisesti käsin **Profiilin prosenttiosuus** -asetuksella. Tästä voi olla hyötyä esimerkiksi liikunnassa (pienempi prosentti) tai sairastaessa (suurempi prosentti).

### LGS-raja

**Verensokeriarvo**, jonka alapuolella insuliinin annostelu keskeytetään (low glucose suspend). Oletusarvo käyttää tavallista tavoitemallia. Käyttäjä voi asettaa arvon väliltä 60 mg/dL (3,3 mmol/L) – 100 mg/dL (5,5 mmol/L). Alle 65/3,6 olevat arvot johtavat oletusmallin käyttöön.

### DynamicISF säätää herkkyyttä

Kun DynamicISF on käytössä, **ISF** lasketaan aina dynaamisesti **TDD**:n ja nykyisen verensokerin perusteella, oli tämä asetus päällä tai pois.

Tämä asetus (*”Säädä herkkyyden laskentaa, kun DynamicISF on käytössä”*) korvaa Autosensin vain basaalin ja tavoitteen osalta. Se nostaa tai laskee basaalitasoa viimeisten 24 tunnin **TDD**:n ja 7 päivän keskimääräisen **TDD**:n suhteen perusteella, samalla tavalla kuin Autosens. Jos tavoitteen säätö herkkyyden mukaan on otettu käyttöön, tämä suhde säätää myös tavoitetta.

Suhdetta ei käytetä **ISF**:ään, koska DynamicISF-kaava käyttää jo **TDD**:tä. Jos sitä käytettäisiin uudelleen, sama herkkyyden muutos laskettaisiin kahdesti.

Kun tämä asetus on pois, basaalia tai tavoitetta ei säädetä herkkyyden mukaan. Autosens pysyy poissa käytöstä, kun DynamicISF on aktiivinen.

Jos insuliinia ei ole annettu viimeisten 24 tunnin aikana (esimerkiksi pumppu oli pois päältä tai tilapäisellä nollabasaalilla koko päivän), 24 tunnin **TDD** on 0. Silloin säätöä ei tehdä, ja loop jatkaa toimintaansa.

```{admonition} High-carb days
:class: note
Päivä, jolloin syöt tavallista enemmän hiilihydraatteja, nostaa 24 tunnin **TDD**:tä. Suhde tulkitsee tämän resistenssiksi ja nostaa basaalia, vaikka herkkyytesi ei olisi oikeasti muuttunut.
```

(dyn-isf-things-to-consider-when-activating-dynamicisf)=
## Huomioitavaa Dynamic ISF:n käyttöönotossa

* **Dynamic ISF** on suositeltava vain kokeneille käyttäjille, jotka hallitsevat hyvin **AAPS:n** säädöt ja seurannan. Käyttäjän hoitotasapainon pitäisi mieluiten olla hyvä **SMB**:n kanssa ennen siirtymistä **Dynamic ISF**:ään.
* Kuten yllä mainittiin, poista käytöstä kaikki [**automaatiot**](../DailyLifeWithAaps/Automations.md), jotka ottavat käyttöön **Profiilin prosenttiosuus** -arvon **verensokerin** perusteella, koska se on liian aggressiivista ja voi johtaa liialliseen insuliinin annosteluun! Tämä sisältyy jo **Dynamic ISF** -algoritmiin.
* [Profiilin prosenttiosuus](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) otetaan huomioon Dynamic ISF -laskennassa (katso yllä [DynamicISF-säätökerroin](#dyn-isf-adjustment-factor)). On huono käytäntö käyttää pitkään muuta **Profiilin prosenttiosuus** -arvoa kuin 100 %. Jos huomaat, että **profiilisi** on muuttunut, luo uusi **profiili** päivitetyillä arvoilla sen sijaan, että käyttäisit **profiilia** tietyllä prosenttiosuudella.
* **Dynamic ISF** ei välttämättä sovi kaikille. Saatat saada odottamattomia tuloksia erityisesti, jos jokin näistä tilanteista koskee sinua:
  * Vaihteleva elämäntapa (epäsäännöllinen syöminen tai liikunta)
  * Päivästä toiseen vaihteleva TDD tai herkkyys.
* **Säätökertoimen** alkuarvon asettamiseen ei ole tarkkaa ohjetta. Lähtökohtana kuitenkin: jos **profiilisi** arvot ovat oikeat, kun olet tavoitealueella ja **verensokeri** on tasainen, **DynISF**-arvon pitäisi olla suunnilleen sama kuin aiemmin **profiilissasi** ollut arvo.<br/>Jos huomaat, että **Dynamic ISF** on liian aggressiivinen, pienennä **säätökerrointa**, ja päinvastoin.
* Vaikka **DynISF** ei käytä **profiilin ISF**:ää lainkaan, harkitse sen pitämistä ajan tasalla, jos huomaat herkkyytesi poikkeavan paljon **profiiliisi** aiemmin tallennetusta arvosta. Tästä voi olla hyötyä, jos menetät **AAPS**-tietosi (_esim._ uusi puhelin, uusi **AAPS**-versio…), koska **profiilin ISF**:ää käytetään varalla seuraavat 7 päivää.