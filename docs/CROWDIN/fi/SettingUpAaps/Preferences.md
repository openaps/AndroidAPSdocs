# Asetukset

**AAPS** v4:ssä asetukset löytyvät **Asetukset**-näkymästä. Niihin pääsee kolmella tavalla – katso tarkemmin [AAPS:n kokoonpanon muuttaminen](../SettingUpAaps/ChangeAapsConfiguration.md):

1. Napauta päänäkymän oikeassa yläkulmassa olevaa **Asetukset**-kuvaketta (ratas): kaikki asetukset laajennettaviin osioihin ryhmiteltyinä.
2. Napauta **Kokoonpano**-näkymässä aktiivisen lisäosan alla olevaa kohtaa ”**Asetukset**”: vain kyseisen lisäosan asetukset.
3. Käytä päänäkymän yläosassa olevaa **hakupalkkia**: ala vain kirjoittaa osaa etsimästäsi tekstistä. Näin löydät yksittäisiä asetuksia (myös niitä, jotka eivät näy Asetukset-näkymässä), ikkunoita ja dokumentaatiota.

![Hakutulokset haulle "target"](../images/preferences/settings_search.png)

- **Osiot** avataan ja suljetaan napauttamalla niitä. Näkyvät osiot riippuvat käyttöön ottamistasi lisäosista ja [yksinkertaisesta tilasta](#preferences-simple-mode).

![Asetukset-näkymä laajennettavine osioineen](../images/v4/Configuration/settings_overview.png)

```{contents}
:backlinks: entry
:depth: 2
```

(Preferences-general)=
## Yleistä

![Asetukset > Yleiset](../images/preferences/settings_general.png)

**Yksiköt**

- Valitse yksiköksi mmol/L tai mg/dL mieltymystesi mukaan.

**Kieli**

- Oletuksena **AAPS** käyttää puhelimen kieltä (suositeltu).

- Jos haluat **AAPS**:n eri kielelle kuin puhelimen, valitse kieli tässä. Android 13:ssa ja uudemmissa **AAPS** rekisteröi sen omaksi sovelluskielekseen Androidissa, joten kaikki sen näkymät, päänäkymä, widgetit ja numeroiden kirjoitustapa noudattavat sitä.
- Asetuksen nimi on aina **Language**, ja jokainen kieli on luettelossa omalla nimellään (esimerkiksi *Deutsch*, *Français* tai *Polski*). Näin löydät kielesi uudelleen, vaikka **AAPS** olisi asetettu kielelle, jota et osaa lukea.

- Kun vaihdat kielen, **AAPS**:n tekstit vaihtuvat uudelle kielelle heti. Jos joissakin teksteissä näkyy vielä vanha kieli, käynnistä **AAPS** uudelleen.
- Android 12:ssa tätä asetusta ei näytetä: **AAPS** käyttää aina puhelimen kieltä.
- Asetus on piilotettu [yksinkertaisessa tilassa](#preferences-simple-mode).

(preferences-simple-mode)= **Yksinkertainen tila**

**Yksinkertainen tila** on oletuksena käytössä, kun asennat **AAPS**:n ensimmäisen kerran. Kun **Yksinkertainen tila** on käytössä, suuri osa asetuksista on piilotettu, ja ne korvataan ennalta määritetyillä arvoilla. Poista yksinkertainen tila käytöstä, kun olet tutustunut **AAPS**:n käyttöliittymään ja asetuksiin.

While Simple mode hides something in a settings list, a banner at the top of the list says "*Simple mode is on, so some settings are hidden*". Tap the banner to go to the switch in **General**.

**Insuliinin pitoisuuden tuki**

- Ottaa käyttöön tuen eri insuliinipitoisuuksille (U50, U200, ...). Ota tämä käyttöön vain, jos todella käytät muuta pitoisuutta kuin U100, ja lue varoitukset huolellisesti.
- Asetus on piilotettu [yksinkertaisessa tilassa](#preferences-simple-mode).

**Pidä näyttö päällä**

- Pakottaa Androidin pitämään näytön päällä koko ajan. Tämä on hyödyllistä esimerkiksi esityksissä. Se kuluttaa kuitenkin paljon akkua. Siksi älypuhelin kannattaa kytkeä laturiin.

**Instanssin nimi**

- Tätä puhelinta käyttävän henkilön nimi. Sen avulla tämä **AAPS**-asennus erotetaan muista raporteissa ja synkronoinnissa, esimerkiksi jos perheessäsi kaksi tyypin 1 diabetesta sairastavaa lasta käyttää **AAPS**:ää.
- Käytetään vietyjen asetustiedostojen nimissä.
- Näytetään [Dual Watchface](../WearOS/WearOsSmartwatch.md) -kellotaulussa.

(Preferences-skin)=
### Teema

**AAPS** 3.x:n ulkoasuvalintaa (Original, Low resolution, Large display...) ei enää ole **AAPS** 4:ssä. Uusi käyttöliittymä mukautuu näyttöösi automaattisesti, ja värimallia voi muuttaa kohdassa [Ulkoasu](#preferences-appearance).

(preferences-appearance)=
## Ulkoasu

![Asetukset > Ulkoasu](../images/preferences/settings_appearance.png)

(Preferences-range-for-visualization)=
### Näytettävä alue

Valitse ylä- ja alarajat **AAPS**:n päänäkymän ja älykellon verensokerikuvaajalle. Tämä vaikuttaa vain näyttöön, ei verensokerisi tavoitealueeseen. Esimerkki: 70–180 mg/dL tai 3,9–10 mmol/L

(Preferences-show-notes-field-in-treatments-dialogs)=
### Näytä muistiinpanot valintaikkunoissa

Voit lisätä hoitoihin lyhyitä muistiinpanoja (boluslaskuri, hiilihydraatit, insuliini...)

Asetus on piilotettu [yksinkertaisessa tilassa](#preferences-simple-mode).

### Sovelluksen värimalli

Valitse vaalea teema, tumma teema tai puhelimen järjestelmäasetuksen mukainen teema.

(Preferences-protection)=
## Suojaus

![Asetukset > Suojaus](../images/preferences/settings_protection.png)

Valitsitpa minkä tahansa suojauksen (oma salasana, PIN-koodi tai biometrinen tunnistus), kehote hyväksyy myös **pääsalasanasi**. Jos unohdat oman salasanasi tai PIN-koodisi, syötä sen sijaan pääsalasana.

Omaa salasanaa tai PIN-koodia, jota et ole koskaan syöttänyt, pidetään suojauksen puuttumisena: **AAPS** ei kysy sitä.

(Preferences-master-password)=
### Pääsalasana

Pakollinen, jotta voit [viedä asetukset](../Maintenance/ExportImportSettings.md), koska ne salataan versiosta 2.7 alkaen.

Jos unohdit pääsalasanasi, katso [Miten pääsalasana nollataan?](#FAQ-reset-master-password)

**Biometrinen suojaus ei ehkä toimi OnePlus-puhelimissa. Tämä on OnePlusin tunnettu ongelma joissakin puhelimissa.**

![Pääsalasanan asettaminen](../images/preferences/master_password_dialog.png)

(Preferences-settings-protection)=
### Asetusten suojaus

- Suojaa asetuksesi salasanalla tai puhelimen biometrisella tunnistuksella (esim. jos [lapsi käyttää **AAPS**:ää](../RemoteFeatures/RemoteMonitoring.md)). Jos otat tämän toiminnon käyttöön, sinulta pyydetään tunnistautumista aina, kun haluat avata minkä tahansa asetuksiin liittyvän näkymän.

- Hallintanäkymät (**Profiili**, **Insuliiniasetukset**, **Tilapäinen tavoite**, **Pikalaskuri**) avautuvat silloin **vain luku -tilassa**. Voit edelleen ottaa merkinnän käyttöön tai käyttää sitä, mutta lisääminen, muokkaaminen, kloonaaminen ja poistaminen on piilotettu, kunnes avaat asetustesi lukituksen. Katso [Asetusten suojaus lukitsee nyt myös hallintanäkymät](#v4changes-read-only-management).

- Käytä omaa salasanaa, jos haluat käyttää pääsalasanaa vain [vietyjen asetusten](../Maintenance/ExportImportSettings.md) suojaamiseen ja eri salasanaa asetusten muokkaamiseen.

- Jos käytät omaa salasanaa, napauta riviä ”Asetusten salasana” ja aseta salasana [yllä](#Preferences-master-password) kuvatulla tavalla.

### Sovelluksen suojaus

Jos sovellus on suojattu, sinun on syötettävä salasana tai käytettävä puhelimen biometrista tunnistusta avataksesi **AAPS**:n, ja uudelleen, kun palaat siihen [suojauksen aikakatkaisun](#Preferences-password-and-pin-retention) jälkeen. Siihen asti näyttö pysyy peitettynä: verensokeriasi, IOB:tä ja kuvaajia ei voi lukea kehotteen takaa.

Jos peruutat kehotteen tai tunnistus epäonnistuu, **AAPS** näyttää ilmoituksen *Todennus epäonnistui* ja sulkee näkymänsä. Se toimii edelleen taustalla, jos se avattiin aiemmin onnistuneesti.

### Boluksen suojaus

- Boluksen suojaus voi olla hyödyllinen, jos **AAPS**:ää käyttää pieni lapsi ja annat [boluksia SMS-viestillä](../RemoteFeatures/SMSCommands.md).

- **Boluksen suojaus** voidaan valita vasta, kun **Asetusten suojaus** (taso 2) on asetettu.

- Alla olevassa esimerkissä boluksen suojaus käyttää **Pääsalasana** -salasanaa: **AAPS** kysyy sitä ennen kuin se avaa hoitoikkunan, kuten **Insuliini**. Jos valitset **Biometrinen** ja biometrinen tunnistus ei toimi, voit syöttää sen sijaan pääsalasanan.

![Tunnistautuminen vaaditaan -kehote, joka kysyy pääsalasanaa](../images/preferences/bolus_protection_prompt.png)

(Preferences-password-and-pin-retention)=
### Salasanan ja PIN-koodin voimassaolo

**Suojauksen aikakatkaisu** määrittää, kuinka kauan (sekunteina) asetukset tai bolustoiminnot pysyvät avattuina, kun olet syöttänyt salasanan oikein.

## Hoidon turvallisuus

![Asetukset > Turvallisuus](../images/preferences/settings_safety.png)

(preferences-patient-type)=
### Potilaan ikä

- Turvarajat asetetaan tässä asetuksessa valitsemasi iän mukaan.
- Jos alat törmätä näihin ehdottomiin rajoihin (kuten maksimibolukseen), on aika siirtyä yksi taso ylöspäin.
- On huono ajatus valita todellista ikää korkeampi ikä, koska se voi johtaa yliannostukseen, jos insuliini-ikkunaan syötetään väärä arvo (esimerkiksi jos desimaalierotin jää pois).
- Jos haluat tietää näiden ohjelmaan kiinteästi määritettyjen turvarajojen tarkat arvot, vieritä [tällä sivulla](../DailyLifeWithAaps/KeyAapsFeatures.md) käyttämäsi algoritmiominaisuuden kohtaan.

(Preferences-maximum-bolus)=
### Maksimibolus

- Määrittää suurimman bolusinsuliinin määrän insuliiniyksikköinä, jonka **AAPS** saa annostella kerralla.
- Tämä asetus on turvaraja, joka estää valtavan boluksen annostelun vahingossa tehdyn syötteen tai käyttäjän virheen vuoksi.
- Suosittelemme asettamaan tähän järkevän määrän, joka vastaa suunnilleen suurinta bolusinsuliinin määrää, jonka todennäköisesti koskaan tarvitset ateriaan tai korjausannokseen.
- Tätä rajoitusta sovelletaan myös boluslaskurin tuloksiin.

### Suurin sallittu hiilihydraattimäärä

- Määrittää suurimman hiilihydraattimäärän grammoina, jolle **AAPS**:n boluslaskuri saa laskea annoksen.
- Tämä asetus on turvaraja, joka estää valtavan boluksen annostelun vahingossa tehdyn syötteen tai käyttäjän virheen vuoksi.
- Suosittelemme asettamaan tähän järkevän määrän, joka vastaa suunnilleen suurinta hiilihydraattimäärää, jonka todennäköisesti koskaan tarvitset ateriaan.

## Verensokerilähde

Valitsemasi [verensokerilähteen](#Config-Builder-bg-source) asetukset näkyvät omana osionaan. Esimerkiksi **xDrip+ BG** -lähteellä:

![Asetukset > xDrip+ BG](../images/preferences/settings_xdrip.png)

- **Kirjaa sensorin vaihto**: luo sensorin vaihdon hoitotapahtuma automaattisesti, kun sensori asetetaan.

## Päänäkymä

**AAPS** 3.x:ssä nämä asetukset oli ryhmitelty ”Overview”-osioon. **AAPS** 4:ssä ne määritetään suoraan niistä päänäkymän osista, joihin ne kuuluvat.

(Preferences-buttons)=
### Pikatoimintopainikkeet

Määritä, mitkä toimintopainikkeet näkyvät päänäkymässä: napauta päänäkymän alareunan keskellä olevaa pientä **ratasta** (”Määritä pikatoiminnot”) ja lisää **Lisää**-painikkeella toiminnot, joihin haluat nopean pääsyn (hoidot, CGM-toiminnot, careportal-merkinnät...).

![Määritä pikatoiminnot](../images/preferences/quicklaunch_config.png)

(Preferences-quick-wizard)=
### Pikalaskuri

Luo mukautettuja painikkeita tietyille vakioaterioille tai välipaloille. Ne näytetään päänäkymässä. Hyödyllinen usein syödyille vakioaterioille.

Määrität jokaiselle painikkeelle hiilihydraatit ja boluksen laskentatavan. Määritä sitten, minä aikana painike näkyy päänäkymässä – vain yksi painike aikaväliä kohden. Painike ei näy määritetyn aikavälin ulkopuolella eikä silloin, kun aktiivista insuliinia (IOB) on tarpeeksi kattamaan Pikalaskuri-painikkeessa määritetyt hiilihydraatit. Jos eri aterioille on määritetty eri ajat, päänäkymässä on aina vuorokaudenajan mukaan sopiva vakioateriapainike.

Voit hallita pikalaskurin esiasetuksiasi kirjoittamalla päänäkymän hakupalkkiin ”Pikalaskuri” ja avaamalla **Pikalaskuri - Hallitse pikalaskurin esiasetuksia**.

Kun napautat Pikalaskuri-painiketta, **AAPS** laskee ja ehdottaa näille hiilihydraateille bolusta nykyisten suhteidesi perusteella (ottaen huomioon verensokeriarvon tai aktiivisen insuliinin, jos se on asetettu).

Ehdotus on vahvistettava ennen kuin insuliinia annostellaan.

(Preferences-default-temp-targets)=
### Oletusarvoiset tilapäiset tavoitteet

[Tilapäisillä tavoitteilla (TT)](../DailyLifeWithAaps/TempTargets.md) voit muuttaa verensokerin tavoitetta tietyksi ajaksi. Kun asetat oletusarvoiset tilapäiset tavoitteet, voit helposti muuttaa tavoitettasi liikuntaa, pian syömistä jne. varten.

Napauta päänäkymässä **tavoitealuetta**, niin **Tilapäinen tavoite** -näkymä avautuu. Selaa esiasetuskortteja (Ateria pian, Aktiivisuus, Hypo) ja muuta kunkin esiasetuksen tavoitetta ja kestoa kohdassa **Esiasetukset**. Esiasetetut arvot ovat:

* Ateria pian: tavoite 90 mg/dL / 5,0 mmol/L, kesto 45 min
* Aktiivisuus: tavoite 140 mg/dL / 7,8 mmol/L, kesto 90 min
* Hypo: tavoite 160 mg/dL / 8,9 mmol/L, kesto 60 min

![Tilapäisen tavoitteen esiasetukset](../images/preferences/temp_target_presets.png)

Lue, [miten tilapäiset tavoitteet otetaan käyttöön](#TempTargets-where-can-i-select-a-temp-target).

### Esitäytön/täytön vakiomäärät

Jos haluat täyttää letkun tai kanyylin **AAPS**:n kautta, voit tehdä sen päänäkymän laajennetun tilapaneelin **Esitäyttö/täyttö**-painikkeilla.

Kolmen täyttöpainikkeen oletusmäärät voi määrittää **Esitäyttö/täyttö**-asetuksissa katetrisi pituuden mukaan. Avaa ne kirjoittamalla päänäkymän hakupalkkiin ”prime”.

![Esitäytön/täytön vakiomäärät](../images/preferences/settings_prime_fill.png)

(Preferences-status-lights)=
### Tilavalot

Tilavalot antavat visuaalisen varoituksen seuraavista:

- Sensorin ikä
- Insuliinin ikä (montako päivää säiliö on ollut käytössä)
- Säiliön täyttöaste (yksikköä)
- Kanyylin ikä
- Pumpun pariston ikä
- Pumpun pariston varaus (%)

Jos varoitusraja ylittyy, arvot näytetään keltaisina. Jos kriittinen raja ylittyy, arvot näytetään punaisina.

Jos haluat muuttaa raja-arvoja, laajenna päänäkymän tilapaneeli (tilarivin oikealla puolella oleva nuoli) ja napauta ”Tila”-kohdan vieressä olevaa pientä **Asetukset**-kuvaketta:

![Tilavalot](../images/preferences/status_lights.png)

Napauta kohdetta (**Kanyyli**, **Insuliini**, **Sensori** tai **Pumpun paristo**), niin sen varoitus- ja kriittiset raja-arvot avautuvat:

![Kanyylin tilavalojen raja-arvot](../images/preferences/status_lights_cannula.png)

Viimeisellä valinnalla voit tuoda nämä asetukset Nightscoutista, jos ne on määritetty siellä. Lisätietoja on [Nightscoutin dokumentaatiossa](https://nightscout.github.io/nightscout/setup_variables/#age-pills).

(Preferences-deliver-this-part-of-bolus-wizard-result)=
### Boluslaskurin asetukset

Avaa **Boluslaskuri** -asetukset kirjoittamalla päänäkymän hakupalkkiin ”bolus”:

![Boluslaskurin asetukset](../images/preferences/settings_bolus_wizard.png)

**Boluksen prosenttiosuus** asettaa boluslaskurilla lasketun boluksen [oletusprosentin](#AapsScreens-section-j).

Oletus on 100 %: ei korjausta. Vaikka asetat tähän eri arvon, voit silti muuttaa sitä aina, kun käytät boluslaskuria. Jos asetus on 75 % ja sinun olisi pitänyt antaa bolusta 10 U, boluslaskuri ehdottaa vain 7,5 yksikön ateriabolusta.

Kun käytetään [SMB:tä](#objectives-objective9), monet eivät anna ateriabolusta 100 %:sti tarvittavasta insuliinista vaan vain osan siitä (esim. 75 %) ja antavat SMB:n ja UAM:n (Unattended Meal Detection, ilmoittamattomien aterioiden tunnistus) hoitaa loput. Alle 100 %:n arvo voi olla hyödyllinen:
* ihmisille, joiden ruoansulatus on hidas: koko boluksen antaminen heti voi aiheuttaa hypoglykemian, koska insuliini vaikuttaa nopeammin kuin ruoka sulaa.
* jotta **AAPS**:llä on enemmän tilaa hoitaa itse **verensokerin nousu**. Molemmissa tapauksissa **AAPS** korvaa boluksen puuttuvan osan SMB:illä, jos ja kun se katsoo sen aiheelliseksi.

**Käytä bolusneuvojaa**

Kun tämä on käytössä ja käytät boluslaskuria verensokerisi ollessa korkea (hyperglykemia), saat varoituksen, jossa kysytään, haluatko antaa boluksen etukäteen ja syödä myöhemmin, kun **verensokerisi** on palannut tavoitealueelle.

(Preferences-advanced-settings-overview)=
### Superbolus

**AAPS** 3.x:n Superbolus-valinta ei ole asetuksena käytettävissä **AAPS** 4:ssä.

## Loop

Katso loop-tilan vaihtaminen nyt kohdasta [AAPS:n näkymät > Päänäkymä > Loopin tila](#AapsScreens-loop-status).

(Preferences-minimal-request-change)=
### Open Loop -tilan pienin muutos

Kun käytät **Open loop** -tilaa, saat ilmoituksen aina, kun **AAPS** suosittelee basaalitason muuttamista. Voit vähentää ilmoitusten määrää joko käyttämällä [laajempaa verensokerin tavoitealuetta](#profile-glucose-targets) tai suurentamalla asetuksen ”**Open Loop -tilan pienin muutos**” prosenttiarvoa. Tämä määrittää suhteellisen muutoksen, joka tarvitaan ilmoituksen käynnistymiseen.

![Asetukset > Loop](../images/preferences/settings_loop.png)

## Advanced Meal Assist (AMA) tai Super Micro Bolus (SMB)

[Kokoonpano > APS](../SettingUpAaps/ConfigBuilder.md) -asetustesi mukaan voit valita kahdesta algoritmista:

- [Advanced meal assist (OpenAPS AMA)](#Open-APS-features-advanced-meal-assist-ama) - algoritmin tila vuonna 2017
- [Super Micro Bolus (OpenAPS SMB)](#Open-APS-features-super-micro-bolus-smb) - uusin algoritmi, suositellaan aloittelijoille

[**AAPS**-versiosta 3.3](#version3300) alkaen [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md) -toiminto on siirretty OpenAPS SMB:hen.

### OpenAPS AMA

Kaikki OpenAPS AMA:n asetukset on kuvattu omassa osiossaan kohdassa [AAPS:n tärkeimmät ominaisuudet > Advanced Meal Assist (AMA)](#Open-APS-features-advanced-meal-assist-ama).

(Preferences-openaps-smb-settings)=
### OpenAPS SMB

Kaikki OpenAPS SMB:n asetukset on kuvattu omassa osiossaan kohdassa [AAPS:n tärkeimmät ominaisuudet > Super Micro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb).

Näkyvien asetusten luettelo riippuu edistymisestäsi [tehtävissä](../SettingUpAaps/CompletingTheObjectives.md) ja [yksinkertaisesta tilasta](#preferences-simple-mode). Uudessa asennuksessa näkyy vain **Käytä dynaamista herkkyyttä**. Kun tehtävät on suoritettu, osio näyttää tältä:

![Asetukset > OpenAPS SMB, ensimmäinen osa](../images/preferences/settings_openaps_smb_1.png)

![Asetukset > OpenAPS SMB, SMB-valinnat](../images/preferences/settings_openaps_smb_2.png)

![Asetukset > OpenAPS SMB, UAM ja tarvittavat hiilihydraatit](../images/preferences/settings_openaps_smb_3.png)

Osion alareunan **Lisäasetukset** sisältää arvoja, joita sinun ei yleensä tarvitse muuttaa:

![Asetukset > OpenAPS SMB > Lisäasetukset](../images/preferences/settings_openaps_smb_advanced.png)

![Asetukset > OpenAPS SMB > Lisäasetukset, jatkoa](../images/preferences/settings_openaps_smb_advanced_2.png)

## Imeytymisasetukset

![Asetukset > Imeytymisasetukset](../images/preferences/settings_absorption.png)

(Preferences-min_5m_carbimpact)=
### SMB: hiilihydraattien vähimmäisvaikutus / 5 min (min_5m_carbimpact)

Asetus on piilotettu [yksinkertaisessa tilassa](#preferences-simple-mode).

Algoritmi käyttää BGI:tä (blood glucose impact, insuliinin vaikutus verensokeriin) määrittääkseen, milloin [hiilihydraatit imeytyvät](../DailyLifeWithAaps/CobCalculation.md).

Kun hiilihydraattien imeytymistä ei voi laskea dynaamisesti verensokerisi muutosten perusteella, **AAPS** käyttää hiilihydraateillesi oletusarvoista vähenemisnopeutta. Pohjimmiltaan se on siis varmistus (failsafe). Tätä arvoa käytetään vain silloin, kun **CGM**-lukemissa on katkoksia tai kun liikunta ”kuluttaa” kaiken verensokerin nousun, jonka perusteella **AAPS** muuten vähentäisi COB-arvoa.

Yksinkertaisesti sanottuna: algoritmi ”tietää”, miten verensokerisi *pitäisi* käyttäytyä nykyisen insuliiniannoksen ym. vaikutuksesta. Aina kun odotetusta käyttäytymisestä on positiivinen poikkeama, osa hiilihydraateista imeytyy/vähenee. Suuri muutos = paljon hiilihydraatteja jne.

The min_5m_carbimpact is the minimum effect of carbs on your BG, in mg/dL per 5 minutes (also when you use mmol/L). While you have COB, **AAPS** takes at least this much away from COB every 5 minutes, even when your BG does not show it.

To see what the value means in grams of carbs, divide it by your carb sensitivity and multiply by 12. The carb sensitivity is your ISF divided by your IC: it tells how much 1 g of carbs raises your BG. The result is the minimum amount of carbs that leaves COB per hour.

For example, with an ISF of 40 mg/dL per unit and an IC of 10 g per unit, 1 g of carbs raises BG by 4 mg/dL. A value of 8 then means that COB goes down by at least 8 ÷ 4 × 12 = 24 g per hour.

There are two settings, each with its own default. Both take values from 1 to 12:

- **SMB min 5m carbs impact**, default 8: used with the sensitivity plugin **Sensitivity Oref1**.
- **AMA min 5m carbs impact**, default 3: used with the other sensitivity plugins.

You do not need to change one of them by hand when you change the sensitivity plugin or the algorithm. The defaults were chosen by the developers of the algorithm as a failsafe. They are not clinically tested values. The source is [OpenAPS's preferences and safety settings documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html?highlight=carbimpact#min-5m-carbimpact).

```{admonition} Be careful when you change this value
:class: warning
- A value that is **too high** brings COB to zero too early. The loop then gives less insulin, and your BG can stay high for some time.
- A value that is **too low** keeps COB for hours after the carbs are absorbed. The loop then gives insulin for carbs that are no longer there, which can cause hypoglycemia. This is the more dangerous side.

Change the value in small steps, and watch your COB and BG after meals for several days.
```

If COB often goes to zero too early, or if you often see the orange dots described below, check your IC and ISF first: see [Why does the algorithm not detect COB correctly?](#cob-calculation-why-not-detected). For a meal that is absorbed slowly, [extended carbs](../DailyLifeWithAaps/ExtendedCarbs.md) spread the carbs over several hours.

Päänäkymän COB-kuvaaja näyttää, milloin min_5m_carbimpact on käytössä: COB-käyrän yläreunaan tulee oransseja pisteitä.

![COB-kuvaaja](../images/main/cob_graph_min_5m_carbimpact.png)

### Imeytymisen katkaisu

Aika, jonka jälkeen mikä tahansa ateria katsotaan imeytyneeksi; jäljellä olevat hiilihydraatit poistetaan laskennasta. Jos syöt usein runsasrasvaisia tai -proteiinisia aterioita, sinun on pidennettävä aterian imeytymisaikaa.

### Lisäasetukset - Autosens-suhde

![Imeytymisen lisäasetukset](../images/preferences/settings_absorption_advanced.png)

- Määritä [autosens](#Open-APS-features-autosens)-suhteen minimi ja maksimi.
- Yleensä vakioarvoja (maks. 1,2 ja min. 0,7) ei pidä muuttaa.

## Pumppu

![Asetukset > Pumppu](../images/preferences/settings_pump.png)

### BT Watchdog

Ota BT watchdog käyttöön tarvittaessa (esim. Dana-pumpuille). Se kytkee Bluetoothin pois päältä sekunniksi, jos pumppuun ei saada yhteyttä. Tämä voi auttaa joissakin puhelimissa, joissa Bluetooth-pino jumittuu.

## Pumpun asetukset

Tämän osion valinnat vaihtelevat sen mukaan, minkä pumppuajurin olet valinnut kohdassa [Kokoonpano > Pumppu](#Config-Builder-pump). Yhdistä pumppusi pariksi ja määritä se [pumppukohtaisten ohjeiden](../Getting-Started/CompatiblePumps.md) mukaan.

Esimerkiksi **Virtuaalipumppu**-lisäosalla osion nimi on **Virtuaalipumpun asetukset**. You choose the **Pump type** the virtual pump imitates. The pump status is always uploaded to Nightscout, so the switch "Upload pump status to NS" is gone:

![Asetukset > Virtuaalipumpun asetukset](../images/preferences/settings_virtual_pump.png)

## Tidepool

Lisätietoja on omalla [Tidepool](../SettingUpAaps/Tidepool.md)-sivullaan.

(Preferences-nsclient)=
## NSClientV3

![Asetukset > NSClientV3](../images/preferences/settings_nsclient.png)

NSClient-lisäosa (näkyy kokoonpanovalikossa nimellä **NSClientV3**) synkronoi tietosi Nightscoutin kanssa. Se käyttää Nightscoutin API v3:a.

```{admonition} Data uploaders
:class: warning

Kun käytät NSClientV3:a, kaikkien tietoja lähettävien sovellusten on käytettävä Nightscoutin API v3:a. Jos jokin muu tietoja lähettävä sovellus (esimerkiksi CGM-sovelluksesi) ei tue API v3:a, **anna AAPS:n lähettää kaikki tiedot** (verensokeri, hoidot, ...) Nightscoutiin ja poista kyseinen lähetys käytöstä.
```

- Aseta *Nightscout URL* (esim. <https://yoursitename.yourplatform.dom>).
- **Varmista, että URL-osoitteen lopussa EI ole /api/v1/.**
- Luo Nightscoutissa *[Admin token](https://nightscout.github.io/nightscout/security/#create-a-token)* (V3 API:n käyttö vaatii [Nightscout 15](https://nightscout.github.io/update/update/) -version, ja **AAPS** 4.0.2 vaatii Nightscoutin 15.0.9 tai uudemman) ja syötä se kenttään **Nightscoutin käyttötunniste** (ei API Secretiä!). **AAPSClient**-sovelluksessa voit sen sijaan skannata pääpuhelimen QR-koodin, jolloin clientille määritetään oma käyttötunniste. PIN-koodilla pariksi yhdistetty client saa pariksi yhdistämisen jälkeen pääpuhelimelta oman käyttötunnisteensa. Katso [Clientin oma Nightscout-käyttötunniste](#client-master-control-own-token).
- Tarkista kirjoitusvirheet tästä, jos jumitut tehtävässä 1.

(Preferences-nsclient-synchronization)=
### Synkronointi

**AAPS** 4.0.2:sta alkaen synkronointiasetuksia ei ole. **AAPS** lähettää kaikki tietonsa Nightscoutiin ja ottaa sieltä vain verensokerin (kun verensokerilähteesi on Nightscout), ruokaluettelon ja **täyden synkronoinnin** tiedot. Katso [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode).

Websocket pitää yhteyden Nightscoutiin auki, joten tiedot ja komennot saapuvat heti. **AAPSClient** käyttää sellaista aina. Pääpuhelin käyttää sellaista vain, kun **Salli client-ohjaus** on päällä tai sen verensokerilähde on Nightscout; muuten se tarkistaa Nightscoutin 5 minuutin välein.

### Hälytysasetukset

![Hälytysasetukset](../images/preferences/settings_nsclient_alarms.png)

- Kohdassa Hälytysasetukset voit valita, mitä Nightscout-hälytyksiä sovellus käyttää. **AAPS** hälyttää, kun Nightscout-hälytys käynnistyy.
- Jotta hälytykset soivat, sinun on asetettava Urgent High-, High-, Low- ja Urgent Low -hälytysarvot [Nightscout-muuttujiin](https://nightscout.github.io/nightscout/setup_variables/#alarms).
- Ne toimivat vain, kun sinulla on yhteys Nightscoutiin, ja ne on tarkoitettu vanhemmille ja omaisille.
- Pääpuhelimessa ne toimivat vain, kun **Salli client-ohjaus** on päällä tai verensokerilähde on Nightscout, koska vain silloin puhelin pitää websocketin auki.
- Jos **CGM**-lähde on puhelimessasi (esim. xDrip tai BYODA), käytä sen hälytyksiä Nightscout-hälytysten sijaan.
- NS-tiedotteet välittää Nightscoutin [tiedotteet (announcements)](https://nightscout.github.io/nightscout/discover/#announcement) **AAPS**:n ilmoituksiin.
- Nightscout alarms and announcements arrive through the websocket connection. On a main phone they only work while **Allow client control** is on or Nightscout is the BG source; otherwise a note under both switches says so.
- Voit muuttaa vanhojen tietojen (stale data) ja kiireellisten vanhojen tietojen (urgent stale data) hälytysten kynnysarvoja: hälytys tulee, kun Nightscoutista ei ole saatu tietoja tietyn ajan kuluessa.

### Etäohjaus

**Salli client-ohjaus** antaa pariksi yhdistettyjen **AAPSClient**-puhelinten lähettää komentoja tähän puhelimeen. Se on oletuksena pois, myös yksinkertaisessa tilassa. Sama kytkin on kohdan **Hallinta → Valtuutetut clientit** yläosassa, jossa pariksi yhdistettyjä clienteja hallitaan. Kun se on päällä, puhelin pitää websocketin Nightscoutiin auki, mikä kuluttaa hieman enemmän akkua. Kytkintä ei näytetä **AAPSClientissa**. Katso erillinen sivu [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md).

### Yhteysasetukset

![NSClientin yhteysasetukset](../images/preferences/settings_nsclient_connection.png)

- Yhteysasetukset määrittävät, milloin Nightscout-yhteys on käytössä.
- Rajoita Nightscout-lähetys vain Wi-Fi-yhteyteen tai jopa tiettyihin Wi-Fi-verkkojen SSID-tunnuksiin.
- Jos haluat käyttää vain tiettyä Wi-Fi-verkkoa, voit syöttää sen SSID-tunnuksen.
- Useat SSID-tunnukset voi erottaa puolipisteellä.
- Jos haluat poistaa kaikki SSID-tunnukset, kirjoita kenttään välilyönti.

(Preferences-advanced-settings-nsclient)=
### Lisäasetukset (NSClientV3)

![NSClientin lisäasetukset](../images/preferences/settings_nsclient_advanced.png)

Lisäasetusten valinnat ovat itsestään selviä.

## SMS-viestintä

Lisätietoja on omalla [SMS-komennot](../RemoteFeatures/SMSCommands.md)-sivullaan.

(preferences-wear)=
## Wear

Tämä osio näkyy, kun **Wear**-lisäosa on otettu käyttöön kohdassa [Kokoonpano > Viestintä](#Config-Builder-wear). Lisätietoja on omilla sivuillaan [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md) ja [AAPS:n käyttö Wear OS -älykellolla](../RemoteFeatures/RemoteControlWearOS.md).

![Asetukset > Wear](../images/preferences/settings_wear.png)

- **Wear-ohjaus**: sallii hoitojen ja muiden toimintojen lähettämisen kellosta. Ilman sitä kello vain näyttää tietoja: puhelin hylkää kaikki kellon komennot, ja komplikaation napauttaminen, joka avaisi ohjausnäkymän, avaa sen sijaan kellon **AAPS**-valikon.

**Kellon boluslaskurin asetukset** määrittää, mitkä laskelmat sisältyvät kellon boluslaskurin tulokseen. Kellossa syötät vain hiilihydraatit; nämä kytkimet korvaavat valinnat, jotka tekisit puhelimen boluslaskurissa:

- **Sisällytä VS laskuriin**: lisää korjaus nykyisen glukoosiarvosi ja tavoitteesi erotukselle.
- **Sisällytä tilapäinen tavoite laskuriin**: käytä tässä korjauksessa käynnissä olevaa tilapäistä tavoitetta profiilin tavoitteen sijaan.
- **Sisällytä trendi laskuriin**: ota nykyinen glukoositrendi huomioon.
- **Sisällytä COB laskuriin**: lisää insuliinia hiilihydraateille, jotka ovat vielä aktiivisia.
- **Sisällytä IOB laskuriin**: vähennä insuliini, joka on vielä aktiivisena.

![Asetukset > Wear > Kellon boluslaskurin asetukset](../images/preferences/settings_wear_wear_wizard.png)

**Mukautetun kellotaulun asetukset** sisältää valinnan **Valtuuta mukautetut kellotaulut**. Mukautettu kellotaulutiedosto voi sisältää arvoja joillekin kellon asetuksille. Kun tämä kytkin on päällä, tällaisen kellotaulun lataaminen saa muuttaa näitä kellon asetuksia; kun se on pois päältä, kellotaulu ladataan, mutta asetukset pysyvät ennallaan:

![Asetukset > Wear > Mukautetun kellotaulun asetukset](../images/preferences/settings_wear_custom_watchface.png)

**Yleiset asetukset** sisältää valinnan **Ilmoita SMB:stä**, jolla saat kelloon ilmoituksen aina, kun SMB annostellaan:

![Asetukset > Wear > Yleiset asetukset](../images/preferences/settings_wear_general.png)

## Autotune

Tämä osio näkyy, kun **Autotune**-lisäosa on otettu käyttöön kohdassa [Kokoonpano > Yleiset](#Config-Builder-autotune). Asetukset on kuvattu omalla [Autotune](../AdvancedOptions/Autotune.md)-sivullaan.

![Asetukset > Autotune](../images/preferences/settings_autotune.png)

## Automaatio

![Asetukset > Automaatio](../images/preferences/settings_automation.png)

Valitse, mitä sijaintipalvelua käytetään:

- Käytä passiivista sijaintia: **AAPS** hakee sijainnin vain, jos muut sovellukset pyytävät sitä
- Käytä verkkosijaintia: Wi-Fi-verkkosi sijainti
- Käytä GPS-sijaintia (Huomio! Voi kuluttaa akkua runsaasti!)

## Paikalliset hälytykset

![Asetukset > Paikalliset hälytykset](../images/preferences/settings_local_alerts.png)

Asetusten pitäisi olla itsestään selviä.

**Ohita Älä häiritse -tila** (oletuksena päällä): **AAPS**:n hälytykset soivat, vaikka puhelin olisi äänettömällä tai Älä häiritse -tilassa. Kytke se pois päältä, jos **AAPS**:n pitää noudattaa näitä tiloja: hälytykset eivät silloin soi, ja Älä häiritse -tilassa ne vain värisevät, puhelimessa ja kellossa. Älä häiritse -tilan aikana tulevat loopin ehdotukset näytetään ilman ääntä.

Kun hälytys soi, hälytysnäytössä on valinnat **Mykistä 5 minuutiksi**, **Hiljennä hälytys** (näyttö pysyy auki, joten voit lukea viestin) ja **Hiljennä ja sulje**. Jos pyyhkäiset hälytysilmoituksen pois ilmoitusalueelta, hälytys vaimenee. Kun avaat **AAPS**:n myöhemmin, hälytys, johon et vastannut, näytetään uudelleen.

(preferences-alarm-sound-volume-vibration)=
### Hälytyksen ääni, äänenvoimakkuus ja värinä

- **Ääni**: **AAPS**:n hälytysäänet ovat sisäänrakennettuja, eikä niitä voi vaihtaa.
- **Äänenvoimakkuus**: **AAPS**:ssä ei ole omaa äänenvoimakkuusasetusta. Kun **Ohita Älä häiritse -tila** on päällä, hälytykset noudattavat puhelimen hälytysten äänenvoimakkuutta. Kun se on pois päältä, ne noudattavat ilmoitusten äänenvoimakkuutta.
- **Lisää ilmoituksen äänenvoimakkuutta vähitellen** (oletuksena päällä): hälytys alkaa hiljaa ja voimistuu. Kytke se pois päältä, jos haluat hälytyksen soivan heti täydellä äänenvoimakkuudella.
- **Värinä**: siirry puhelimen asetuksissa kohtaan **Sovellukset** > **AAPS** > **Ilmoitukset**. **AAPS-hälytykset** -luettelo näkyy siellä ensimmäisen hälytyksen jälkeen. Napauta hälytystä, jos haluat kytkeä sen **värinän** päälle tai pois. Pidä nämä hälytykset päällä.

![AAPS:n hälytykset puhelimen ilmoitusasetuksissa](../images/preferences/settings_alarm_channels.png) ![Yhden AAPS-hälytyksen värinäasetus](../images/preferences/settings_alarm_channel.png)

- Glukoosihälytykset (korkea, matala, ei tietoja) tulevat CGM-sovelluksestasi tai Nightscoutista: aseta niiden ääni ja värinä siellä.

(preferences-maintenance-settings)=
## Ylläpitoasetukset

![Asetukset > Ylläpito](../images/preferences/settings_maintenance.png)

**Sähköpostin vastaanottaja**: lokien oletusvastaanottaja on <logs@aaps.app>.

**Lähetettävien lokien määrä**: kuinka monta uusinta lokitiedostoa liitetään, kun lähetät lokit.

**Tietovalinnat**

![Tietovalinnat](../images/preferences/settings_data_choices.png)

Voit auttaa **AAPS**:n kehittämisessä lähettämällä kaatumisraportteja kehittäjille.

**Asetusten automaattinen vienti**<br/> Kun otat tämän toiminnon käyttöön, sallit **AAPS**:n viedä asetukset ilman käyttäjän toimia. Tätä varten pääsalasana tallennetaan turvallisesti puhelimeesi (vain sinne) seuraavan manuaalisen viennin yhteydessä. Tallennettua salasanaa käytetään enintään 4 viikon ajan. 4 viikon kuluttua saat ilmoituksen, että salasana on vanhenemassa. Sen jälkeen salasanan voi 1 viikon lisäajan kuluessa päivittää viemällä asetukset käsin ylläpitovalikosta.

Kun 1 viikon lisäaika on kulunut, tallennettu salasana vanhenee, ja kaikki automaattiset asetusten viennit keskeytyvät. Käyttäjä saa ilmoituksen, jossa häntä pyydetään syöttämään salasana uudelleen. [(**Automated settings exports**)](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export) kirjataan **AAPS**:n 'Careportal'- ja 'Käyttäjän merkintä' -luetteloihin Hoidot-kohdassa.

Kun olet ottanut tämän valinnan käyttöön, tee asetusten vienti käsin. Silloin sinulta kysytään salasanaa, jotta **AAPS** voi tallentaa sen.

### Lokitiedostot

AAPS tallentaa lokeja vianmääritystä varten.

Älä poista tätä toimintoa käytöstä: se auttaa selvittämään syyt, jos jokin menee vikaan.

Jos sinun on lähetettävä lokit kehittäjille, kuvaa ongelma sähköpostissa tarkasti. Lokit kannattaa lähettää vasta, kun sinua pyydetään tekemään niin [GitHubiin tehdyn ongelmailmoituksen (issue)](https://github.com/nightscout/AndroidAPS/issues) jälkeen.

AAPS:n lokit löytyvät puhelimen muistista -> Android -> data -> info.nightscout.androidaps -> files.

Lokien käsittely (lokiasetukset, lokien lähettäminen ja poistaminen) ja tiedostojen hallinta löytyvät **Ylläpito**-näkymästä, jonka avaat päänäkymän vasemman yläkulman **valikosta** (☰):

![Ylläpito-näkymä](../images/preferences/maintenance_file_management.png)

(preferences-maintenance-logdirectory)=

### Paikallisen AAPS-kansion asettaminen

**Ylläpito**-näkymässä on myös **AAPS-kansio**. Tällä asetuksella käyttäjä voi valita puhelimestaan kansion, johon **AAPS** tallentaa asetukset, lokit ja muut tiedostot. Kun kansio on valittu, sen polku (esimerkiksi `Documents/AAPS`) näkyy kohdan **AAPS-kansio** alla, joten näet aina, minne tiedostosi tallennetaan.

On erittäin suositeltavaa käyttää kansiota, joka on suoraan puhelimen muistin päätasolla. Oletus on AAPS.

![Paikallisen kansion sijainti](../images/preferences/maintenance_settings_directory.png)

Jos valitset AAPS-kansion alikansion, näet virheilmoituksen. Napauta ”OK” ja yritä uudelleen valitsemalla oikea kansio (yhtä tasoa ylempänä). Älä valitse ”DISMISS”, ellet tiedä tarkalleen, mitä teet.

![Paikallisen kansion sijainti](../images/preferences/maintenance_settings_wrongdirectory.png)

Android voi huomaamatta poistaa kansion käyttöoikeuden, esimerkiksi kun asennat **AAPS**:n uudelleen tai tyhjennät sen tallennustilan. Kun näin käy, **AAPS** näyttää pysyvän ilmoituksen **Pääsy AAPS-kansioon menetettiin**, ja asetusten paikallinen vienti lakkaa toimimasta, kunnes palaat tänne ja valitset kansion uudelleen. Tee tämä viipymättä, muuten puhelimessa olevat varmuuskopiot eivät enää päivity.

(preferences-maintenance-cloud)=

### Pilvikansion asettaminen

Voit viedä asetuksesi, lokisi ja CSV-tietosi pilvipalveluun.

1. Avaa **valikko** (☰), valitse **Ylläpito** ja napauta **Pilvikansio** (kohdan **Tiedostojen hallinta** alla).

   ![Pilvikansio Ylläpito-valikossa](../images/preferences/maintenance_settings_cloud.png)

2. Valitse kohdassa **Valitse tallennustyyppi** vaihtoehto **Google Drive**.

   ![Valitse tallennustyyppi -ikkuna](../images/preferences/maintenance_cloud_select_storage.png)

3. Googlen kirjautumissivu avautuu. Valitse Google-tili, johon varmuuskopiosi tallennetaan (voit käyttää [erillistä Google-tiliä](../UsefulLinks/DedicatedGoogleAccountForAaps.md)).

   ![Googlen kirjautumissivu: valitse tili](../images/preferences/maintenance_cloud_google_account.png)

4. Tarkista, että tili on oikea, ja anna **AAPS**:lle käyttöoikeus napauttamalla **Jatka**. Jos olet määrittänyt pilvikansion aiemmin, sivulla lukee, että **AAPS**:llä on jo joitakin käyttöoikeuksia.

   ![Googlen sivu, joka pyytää antamaan AAPS:lle käyttöoikeuden, ja Jatka-painike](../images/preferences/maintenance_cloud_google_access.png)

5. Kun palaat **AAPS**:ään, päänäkymän alareunaan tulee viesti **Tunnistautuminen pilvitallennukseen onnistui**:

   ![Tunnistautuminen pilvitallennukseen onnistui -viesti](../images/preferences/maintenance_cloud_auth_success.png)

   **Ylläpito**-valikossa kohdassa **Pilvikansio** on nyt vihreä piste, ja **Pilvi**-painikkeet kohtien **Lähetä lokit**, **Vie asetukset**, **Tuo asetukset** ja **Vie käyttäjän merkinnät Exceliin (csv)** vieressä ovat käytettävissä.

   ![Ylläpito-valikko, kun pilvitallennus on määritetty: Pilvi-painikkeet ovat käytettävissä, ja Pilvikansio-kohdassa on tyhjennyskuvake](../images/preferences/maintenance_settings_cloud_ready.png)

Jos haluat lopettaa viennin pilveen, napauta **Ylläpito**-valikon **Pilvikansio** -rivin lopussa olevaa **✕**-kuvaketta (**Tyhjennä asetukset**) (se näkyy, kun pilvipalvelu on määritetty) ja vahvista **Tyhjennä pilviasetukset**. Tämä palauttaa paikallisen tallennuksen käyttöön ja poistaa valtuutuksen.

## Open Humans

Voit auttaa yhteisöä lahjoittamalla tietojasi tutkimushankkeisiin! Lisätietoja on [Open Humans -sivulla](../SupportingAaps/OpenHumans.md).

Kohdassa **Asetukset → Open Humans** voit määrittää, milloin tiedot lähetetään
- vain kun puhelin on yhteydessä Wi-Fi-verkkoon
- vain latauksen aikana
