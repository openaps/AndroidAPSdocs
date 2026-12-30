# Tilapäiset tavoitteet

## Mitä tilapäiset tavoitteet ovat, ja missä voin asettaa ja määrittää ne?

**Tilapäinen tavoite** (lyhyesti **TT**, Temp-Target) on **AAPS**:n ominaisuus, jonka avulla käyttäjä voi muuttaa [**verensokerin** tavoitealuetta](#profile-glucose-targets) suunniteltuja tilanteita varten. **AAPS** tekee tämän säätämällä käyttäjän insuliinin annostelua.

Glukoositavoitteen, varsinkaan lyhytaikaisen (kesto alle 4 tuntia), ei tarvitse olla se *todellinen arvo*, johon odotat tai haluat glukoositasosi päätyvän. Sen sijaan se on hyvä tapa kertoa **AAPS**:lle, että sen pitää toimia aggressiivisemmin tai varovaisemmin, samalla kun glukoosiarvosi pysyvät tavoitealueella.

Tilapäiset tavoitteet voi asettaa näiden rajojen sisällä:

|           | Tilapäinen tavoite      |
| --------- | ----------------------- |
| Vähintään | 4 mmol/L tai 72 mg/dL   |
| Enintään  | 10 mmol/L tai 180 mg/dL |

**AAPS**:ssä on kolme sisäänrakennettua **tilapäisen tavoitteen** esiasetusta: liikuntaan (**Aktiivisuus**), aterioihin (**Ateria pian**) ja ennakoituun hypoglykemiaan (**Hypo**). Ne löytyvät **Tilapäinen tavoite** -näkymästä (**Hallinta** → **Tilapäinen tavoite**), jonka voit avata myös napauttamalla päänäkymän **target chip** -painiketta.

Käyttäjien odotusten tulee olla realistisia sen suhteen, mitä **tilapäisellä tavoitteella** voidaan **AAPS**:ssä saavuttaa. Halutun **verensokeri**tavoitteen saavuttaminen riippuu monista tekijöistä, kuten käyttäjän **AAPS**-asetusten luotettavuudesta, yleisestä **verensokeri**tasapainosta, **IOB**:stä, insuliiniherkkyydestä, insuliiniresistenssistä, liikunnan rasittavuudesta ja niin edelleen.

**Tilapäisellä tavoitteella** voi kestää noin 30 minuuttia tai kauemmin saavuttaa haluttu **verensokeri**tavoite. **AAPS** ei voi saavuttaa **verensokeri**tavoitetta välittömästi, ja käyttäjien tulee muistaa tämä valitessaan **tilapäisen tavoitteen**.

Alla olevissa osioissa on yhteenveto tilapäisistä tavoitteista **Aktiivisuus-TT**, **Ateria pian -TT** ja **Hypo-TT**. Näytetyt arvot ovat oletusarvoja – voit [säätää jokaista esiasetusta](#TempTargets-change-preset-defaults) omien tarpeidesi mukaan.

### TT - Aktiivisuus

![TT Aktiivisuus](../images/v4/TempTarget/TempTarget2.png)

**Verensokeritavoite (oletusesiasetus, säädettävissä)**

AAPS pyrkii saavuttamaan 140 mg/dL tai 7,8 mmol/L 1 h 30 min ajaksi

**Muita asioita, jotka käyttäjät voivat ottaa huomioon valitessaan**:

**Verensokerin** tasosta riippuen **AAPS** ”vähentää” insuliinin annostelua saavuttaakseen **verensokeri**tavoitteen. Jos **verensokeri**tavoite ei ole alueella (eli on käyttäjän **profiilissa** valitun **verensokeri**tavoitteen yläpuolella), **AAPS** voi pitää basaalin päällä.

Closed loop -tilassa **SMB**:

- *voi olla* pois käytöstä (käsitellään tarkemmin alla); ja/tai
- basaali voi olla käytössä, jos **AAPS**:ssä on negatiivinen **IOB** tai < 0.

Käyttäjät voivat myös harkita:

- tämän **TT**:n *valitsemista* 1–2 tuntia ennen suunniteltua liikuntaa, jotta IOB on pienempi (oikea ajoitus vaihtelee henkilöittäin); ja
- tilapäisen profiilin *valitsemista* (pienennys) suunnitellun liikunnan ajaksi, jotta **IOB** on pienempi;
- *varmistamista*, että **TT** ajoitetaan *päättymään* vähän ennen liikuntaa, koska **IOB** on jo pienentynyt ja joillakin käyttäjillä **verensokeri** nousee nopeasti liikunnan jälkeen.

### TT - Ateria pian

![TT Ateria pian](../images/v4/TempTarget/TempTarget1.png)

**Verensokeritavoite (oletusesiasetus, säädettävissä)**

AAPS pyrkii saavuttamaan 90 mg/dL tai 5,0 mmol/L 45 minuutin ajaksi

**Muita asioita, jotka käyttäjät voivat ottaa huomioon valitessaan**:

Closed loop -tilassa **SMB**:

- pysyy käytössä; ja/tai
- basaali voi olla myös käytössä käyttäjän **profiilin** asetuksista riippuen.

**Verensokerin** tasosta riippuen **AAPS** ”lisää” insuliinin annostelua käyttäjän **AAPS**-asetusten rajoissa saavuttaakseen halutun **verensokeri**tavoitteen.

### TT - Hypo

![TT Hypo](../images/v4/TempTarget/TempTarget3.png)

**Verensokeritavoite (oletusesiasetus, säädettävissä)**

AAPS pyrkii saavuttamaan 160 mg/dL tai 8,9 mmol/L 1 tunnin ajaksi

**Muita asioita, jotka käyttäjät voivat ottaa huomioon valitessaan**:

Closed loop -tilassa **SMB**:

- *voi olla* pois käytöstä (käsitellään tarkemmin alla); ja/tai
- basaali voi olla käytössä, jos **AAPS**:ssä on negatiivinen **IOB** tai < 0.

(TempTargets-manage-v4)=

## Tilapäisten tavoitteiden asettaminen ja hallinta (Hallinta → Tilapäinen tavoite)

**AAPS** v4:ssä hallitset TT-**esiasetuksiasi** ja aloitat tilapäisen tavoitteen **Hallinta**-näkymästä (alanavigointi) → **Tilapäinen tavoite** (*“Hallitse ja aseta tilapäisiä tavoitteita”*).

![Tilapäinen tavoite -näkymä – esiasetusten karuselli, editori ja toimintopalkki](../images/v4/TempTarget/tt_management.png)

Näkymässä on kolme osaa:

1. **Esiasetusten karuselli** (ylhäällä) – pyyhkäise TT-esiasetustesi läpi. Jokaisessa kortissa näkyy esiasetuksen **nimi**, **tavoite** ja **kesto**; käynnissä oleva TT on korostettu.
2. **Editori** (keskellä) – **Tilapäinen tavoite** ja **Kesto**, joita todella käytetään, sekä **Aktivointi**-päivämäärä ja -aika (aloitus).
3. **Toimintopalkki** (alhaalla) – **➕ Lisää**, **Poista** ja **▶ Aktivoi** -painike.

Kun valitset esiasetuksen kortin, sen **tavoite** ja **kesto** latautuvat editoriin.

```{note}
**Sisäänrakennetut ja mukautetut esiasetukset**

Sisäänrakennetut esiasetukset – **Ateria pian**, **Aktiivisuus** ja **Hypo** – ovat aina olemassa, eikä niitä **voi poistaa** (voit kuitenkin muuttaa niiden arvoja ja tallentaa). Itse luomasi esiasetukset ovat **mukautettuja** (custom), ja niitä voi muokata tai poistaa vapaasti.
```

### Tilapäisen tavoitteen aktivointi

Pyyhkäise haluamaasi esiasetukseen (sen arvot latautuvat editoriin), säädä halutessasi **tavoitetta**/**kestoa** editorissa ja napauta sitten **▶ Aktivoi**. Vahvistusikkunassa näkyy tarkka tavoite, kesto ja syy ennen kuin mitään käynnistyy:

![Aktivoinnin vahvistus](../images/v4/TempTarget/TempTarget8.png)

Kun vahvistat, tilapäinen tavoite alkaa heti (tai valittuna **Aktivointi**-aikana) ja kestää asetetun **keston** ajan.

```{important}
**Lukujen muokkaus koskee vain tätä kertaa – se ei muuta esiasetusta**

Editorin **tavoite** ja **kesto** ovat arvot, joita **Aktivoi** käyttää *juuri nyt*. Jos muutat niitä, muutos on **tilapäinen**: se koskee vain tätä aktivointia eikä **muuta tallennettua esiasetusta**. Näin voit ”säätää ja aktivoida” kertaluonteisen TT:n (esimerkiksi aktivoida *Aktiivisuus*-esiasetuksen tänään hieman eri tavoitteella) muuttamatta esiasetusta pysyvästi.
```

### Muutosten tallentaminen esiasetukseen

Jos *haluat* säilyttää muokatun arvon, tallenna se **Tallenna**-kuvakkeella: kun editorin arvot eroavat valitusta esiasetuksesta, yläpalkkiin tulee **Tallenna**-kuvake. Sen napauttaminen tallentaa nykyisen **tavoitteen** ja **keston** (ja mukautetuissa esiasetuksissa myös nimen) valittuun esiasetukseen. Sisäänrakennetuissa esiasetuksissa toimintopalkkiin tulee myös **Palauta oletukset** -painike (↺): se palauttaa esiasetuksen oletusarvot.

![Tilapäinen tavoite -näkymä, jossa Tallenna-kuvake ja Palauta oletukset -painike](../images/v4/TempTarget/tt_preset_save_revert.png)

Nyrkkisääntö on siis:

- **Aktivoi** → käytä lukuja **kerran** (esiasetus ei muutu).
- **Tallenna** → tee luvuista esiasetuksen **uudet oletusarvot**.

Jos haluat palauttaa sisäänrakennetun esiasetuksen alkuperäiseen tilaan, valitse se ja napauta **↺ Palauta** -painiketta. Painike näkyy toimintopalkissa vain, kun kyseessä on **sisäänrakennettu** esiasetus, jonka arvot eroavat tehdasasetuksista, ja se palauttaa esiasetuksen alkuperäisen **tavoitteen** ja **keston**.

### Esiasetusten lisääminen ja poistaminen

- **➕ Lisää** – luo **uuden mukautetun esiasetuksen** editorin nykyisistä arvoista. Uusi kortti näkyy karusellissa.
- **Poista** – poistaa valitun **mukautetun** esiasetuksen. Sisäänrakennettuja esiasetuksia (*Ateria pian*, *Aktiivisuus*, *Hypo*) ei voi poistaa.

Kun sinulla on vähintään kaksi **mukautettua** esiasetusta, voit myös muuttaa niiden järjestystä karusellissa: napauta yläpalkin **Järjestä uudelleen**-kuvaketta (⇅), siirrä keskellä olevaa korttia **◀ / ▶ -siirtopainikkeilla** ja vahvista lopuksi **✓**-painikkeella. Sisäänrakennetut esiasetukset pysyvät paikallaan – vain mukautettuja esiasetuksia voi siirtää. (Painikkeet näyttävät samalta kuin [profiilien järjestyksen muuttamisessa](ProfileSwitch-ProfilePercentage.md).)

Esiasetuksesi kuuluvat synkronoituihin asetuksiin, joten ne jaetaan master-laitteesi ja yhdistettyjen client-laitteiden kesken.

### Muita tapoja asettaa tilapäinen tavoite

Tilapäisen tavoitteen voi asettaa myös avaamatta tätä näkymää:

- **Hiilihydraatit-valintaikkunan TT-kytkimillä** – katso [alla](#TempTargets-carbs-dialog),
- **esiasetuspainikkeella [pikatoimintopalkissa](QuickLaunch.md)** – *Määritä pikatoiminnot* -kohdan *Tilapäisten tavoitteiden esiasetukset* -luokka tarjoaa yhden napautuksen painikkeen jokaiselle esiasetuksellesi,
- **Wear OS -kellosta**: [Tilapäinen tavoite -valitsin](#WearOsSmartwatch-temp-target-picker) näyttää kaikki esiasetuksesi, ja [Tilapäinen tavoite -ruudussa](#WearOsSmartwatch-wear-os-tiles) on painikkeet niille, joita käytät eniten,
- yhdistetystä **client-laitteesta** – katso [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md),
- osana **[tilannetta](Scenes.md)** (*Tilapäinen tavoite* -toiminto), tai
- **Automaatio**-säännöllä (*Aloita tilapäinen tavoite* / *Lopeta tilapäinen tavoite*).

Kun [tilanne](Scenes.md) on käynnissä, se hallitsee tilapäistä tavoitetta: uusi tilapäinen tavoite hylätään kaikilla näillä tavoilla, paitsi tilapäinen **Hypo**-tavoite. Muuta tavoitetta sen sijaan tilanteessa — katso [Mitä et voi muuttaa, kun tilanne on käynnissä](#scenes-locks).

* * *

(TempTargets-where-can-i-select-a-temp-target)=

## Missä voin valita tilapäisen tavoitteen?

Nopein tapa on napauttaa päänäkymän **tavoitepainiketta** (se näyttää nykyisen tavoitealueesi):

![Tavoitepainike päänäkymässä](../images/v4/TempTarget/TempTarget6.png)

Se avaa yllä kuvatun **Tilapäinen tavoite** -näkymän – pyyhkäise esiasetukseen ja napauta **▶ Aktivoi**. Samaan näkymään pääsee myös kohdasta **Hallinta** → **Tilapäinen tavoite**.

(TempTargets-carbs-dialog)=

Kun syötät hiilihydraatteja, sinun ei tarvitse avata **Tilapäinen tavoite** -näkymää lainkaan: **Hiilihydraatit-valintaikkunan** (**Hoidot** → **Hiilihydraatit**) yläosassa on kytkimet **Aloita Hypo-TT**, **Aloita Ateria pian -TT** ja **Aloita Aktiivisuus-TT**. Kun kytket yhden niistä päälle, vastaava esiasetus aktivoituu hiilihydraattimerkinnän yhteydessä:

![TT-kytkimet Hiilihydraatit-valintaikkunassa](../images/v4/TempTarget/TempTarget5.png)

```{note}
**Automaattinen Hypo-TT**

Jos avaat **Hiilihydraatit-valintaikkunan**, kun glukoosiarvosi on alle 72 mg/dL (4 mmol/L), **AAPS** valitsee **Aloita Hypo-TT** -kytkimen valmiiksi puolestasi (paitsi jos käynnissä on jo korkeampi tilapäinen tavoite, jonka jäljellä oleva kesto on pidempi).
```

(TempTargets-change-preset-defaults)=

## Missä voin muuttaa tilapäisen tavoitteen oletusarvoja omien mieltymysteni mukaan?

Jokaisen esiasetuksen **tavoitetta** ja **kestoa** muokataan suoraan **Tilapäinen tavoite** -näkymässä – tälle ei ole enää erillistä kohtaa asetuksissa:

1. Avaa **Tilapäinen tavoite** -näkymä (napauta target chip -painiketta tai valitse **Hallinta** → **Tilapäinen tavoite**).
2. Pyyhkäise esiasetukseen, jota haluat muuttaa.
3. Säädä editorissa **Tilapäinen tavoite**- ja/tai **Kesto**-arvoa.
4. Napauta yläpalkkiin ilmestyvää **Tallenna**-kuvaketta.

![Esiasetuksen muokkaus – Tallenna-kuvake yläpalkissa, Revert toimintopalkissa](../images/v4/TempTarget/TempTarget7.png)

Kun editorin arvot eroavat sisäänrakennetun esiasetuksen tehdasarvoista, toimintopalkkiin tulee myös **↺ Palauta** -painike – napauta sitä palauttaaksesi esiasetuksen alkuperäisen tavoitteen ja keston.

## Miten peruutan tilapäisen tavoitteen?

Kun tilapäinen tavoite on käynnissä, päänäkymän tavoitepainike näyttää tavoitteen ja jäljellä olevan ajan. Napauta sitä – **Tilapäinen tavoite** -näkymässä käynnissä oleva esiasetus on korostettu merkinnällä **AKTIIVINEN**, ja alareunan työkalupalkin loppuun, heti **▶ Aktivoi** -painikkeen vasemmalle puolelle, tulee punainen **✗ Peruuta** -painike. Napauta sitä ja vahvista:

![Käynnissä olevan tilapäisen tavoitteen peruutus](../images/v4/TempTarget/TempTarget9.png)

Käynnissä olevan tilapäisen tavoitteen voi pysäyttää myös **Wear OS -kellosta**, yhdistetystä **client-laitteesta** tai **Automaatio**-säännöllä (*Lopeta tilapäinen tavoite*).

(TempTargets-hypo-temp-target)=

## Hypo-TT (tilapäinen tavoite hypoglykemiaan)

**Hypo-TT** auttaa **AAPS**:ää estämään käyttäjän verensokerin laskemisen matalaksi vähentämällä insuliinin annostelua. Jos käyttäjä ennakoi **verensokerinsa** laskevan matalaksi: yleensä **AAPS**:n pitäisi hoitaa tilanne, mutta paljon riippuu käyttäjän **AAPS**-asetusten vakaudesta. **Hypo-TT**:n avulla käyttäjä voi ehtiä ennakoidun matalan verensokerin edelle ja ohjata **AAPS**:n vähentämään insuliinia.

Joskus hypoglykemian hoitoon syötyjen hiilihydraattien jälkeen käyttäjän **verensokeri** voi nousta nopeasti, ja **AAPS** korjaa nopeasti nousevaa **verensokeria** ottamalla **SMB**:t käyttöön.

Jotkut käyttäjät haluavat välttää **SMB**:ien antamisen **Hypo-TT**:n aikana. Tämä tehdään poistamalla asetus *'Ota SMB käyttöön korkealla tilapäisellä tavoitteella'* käytöstä kohdassa **Asetukset** → **OpenAPS SMB** (katso tarkemmin alla):

- Edistynyt, tehtävä 9: käyttäjä voi ottaa OpenAPS SMB:ssä käyttöön asetuksen *“Korkea tilapäinen tavoite nostaa herkkyyttä”* **tilapäisille tavoitteille**, jotka ovat 100 mg/dL (5,6 mmol/L) tai korkeampia, jolloin **AAPS** on herkempi.

- Edistynyt, tehtävä 9: käyttäjä voi poistaa käytöstä asetuksen *“Ota SMB käyttöön korkealla tilapäisellä tavoitteella”*, jolloin **AAPS** ei anna SMB:itä korkeiden tilapäisten tavoitteiden aikana, vaikka **AAPS**:ssä olisi COB > 0, “Ota SMB käyttöön matalalla tilapäisellä tavoitteella” tai “Ota SMB aina käyttöön” olisi käytössä ja OpenAPS SMB aktiivinen.

Huomautus: jos avaat **Hiilihydraatit-valintaikkunan**, kun verensokerisi on alle 72 mg/dL tai 4 mmol/L, **AAPS** valitsee **Aloita Hypo-TT** -kytkimen automaattisesti valmiiksi.

(TempTargets-activity-temp-target)=

## Aktiivisuus-TT (tilapäinen tavoite liikuntaan)

Ennen liikuntaa ja sen aikana käyttäjä voi tarvita korkeamman tavoitteen hypoglykemian estämiseksi.

**Aktiivisuus-TT**:n käytön helpottamiseksi käyttäjä voi määrittää oletusarvoisen **Aktiivisuus-TT**:n, joka nostaa **verensokeria** vähentämällä insuliinin annostelua. Näin **verensokerin** lasku hidastuu ja hypoglykemia vältetään.

**AAPS**:n uusien käyttäjien voi olla tarpeen kokeilla ja mukauttaa **Aktiivisuus-TT**:n oletusasetuksia, jotta ominaisuus toimii heille parhaiten. Jokainen on erilainen, kun tavoitteena on vakaa verensokeri liikunnan aikana. Katso myös [UKK:n liikuntaa käsittelevä osio](#FAQ-sports).

Jotkut käyttäjät aktivoivat mieluummin myös **profiilin vaihdon** (profiilin pienennys < 100 %, jolloin **AAPS** annostelee vähemmän insuliinia) ennen **Aktiivisuus-TT**:tä ja sen ollessa käynnissä. Voit aloittaa molemmat yhdellä kertaa: napauta profiilin nimeä päänäkymässä, napauta pyöreää **▶**-painiketta, aseta **Prosenttiosuus** alle 100 % ja **Kesto** ja kytke sitten päälle **Tilapäinen tavoite / Aktiivisuus**. Katso [Profiilin prosenttiosuuden muuttaminen](#ProfileSwitch-change-percentage).

Edistynyt, tehtävä 9: käyttäjät voivat ottaa OpenAPS **SMB**:ssä käyttöön asetuksen *'Korkea tilapäinen tavoite nostaa herkkyyttä'* **tilapäisille tavoitteille**, jotka ovat 100 mg/dL (5,6 mmol/L) tai korkeampia. Tavoite 99 mg/dL (5,5 mmol/L) on tavallinen tavoite, ei korkea eikä matala. Silloin **AAPS** on herkempi.

Lisäksi, jos *'Ota SMB käyttöön korkealla tilapäisellä tavoitteella'* on pois käytöstä, **AAPS** ei anna **SMB**:itä, vaikka COB > 0, *'Ota SMB käyttöön matalalla tilapäisellä tavoitteella'* tai *'Ota SMB aina käyttöön'* olisi käytössä ja OpenAPS **SMB** aktiivinen.

(TempTargets-eating-soon-temp-target)=

## Ateria pian -TT (tilapäinen tavoite ennen ateriaa)

**Ateria pian -TT** voi auttaa laskemaan **verensokeria** loivasti ja varmistamaan, että **IOB**:tä on riittävästi ennen syömistä.

Tämä voi olla tärkeä työkalu käyttäjille, jotka eivät ota bolusta etukäteen (pre-bolus). **Ateria pian -TT**:n teho riippuu kuitenkin monista tekijöistä, kuten käyttäjän asetuksista, siitä syökö hän vähähiilihydraattista ruokavaliota ja siitä, käyttääkö hän nopeavaikutteista insuliinia (kuten Fiasp tai Lyumjev), jotta bolusta ei tarvitse ottaa etukäteen. Tavallisesti käyttäjien kannattaa ottaa bolus etukäteen **Ateria pian -TT**:tä käyttäessään, kunnes heillä on kokemusta **AAPS**:stä, ja erityisesti silloin, jos he syövät runsashiilihydraattista ruokavaliota.

Voit lukea lisää ”Eating soon mode” -toiminnosta artikkelista ['How to do “eating soon” mode'](https://diyps.org/2015/03/26/how-to-do-eating-soon-mode-diyps-lessons-learned/) tai [täältä](https://diyps.org/tag/eating-soon-mode/).

Edistynyt, [tehtävä 9](#objectives-objective9): Jos käytät OpenAPS SMB:tä ja asetus *'Matala tilapäinen tavoite laskee herkkyyttä'* on käytössä, **AAPS** toimii hieman aggressiivisemmin. Tämä asetus edellyttää, että **tilapäinen tavoite** on 98 mg/dL (5,4 mmol/L) tai matalampi.

## Miten poistan SMB:n käytöstä tilapäisten tavoitteiden aikana?

Tee tämä avaamalla **Asetukset** → **OpenAPS SMB** ja poistamalla *'Ota SMB käyttöön korkealla tilapäisellä tavoitteella'* käytöstä.

![Ota SMB käyttöön korkealla tilapäisellä tavoitteella -asetus](../images/v4/TempTarget/TempTargetSMB.png)

Näin **AAPS** ei anna **SMB**:itä, vaikka COB > 0, *'Ota SMB käyttöön matalalla tilapäisellä tavoitteella'* tai *'Ota SMB aina käyttöön'* olisi käytössä ja OpenAPS SMB aktiivinen.