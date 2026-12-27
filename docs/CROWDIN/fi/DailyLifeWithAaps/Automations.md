# Automaatio

```{contents} In this page
:backlinks: entry
:depth: 2
```

## Mikä on automaatio?

”**Automaatio**” on toiminto, jolla AAPS:n tehtäviä voi automatisoida.

Automaatio suorittaa tiettyjä toimintoja yhden tai useamman ehdon tai laukaisimen perusteella. Laukaisimia voivat olla myös epäsäännölliset tapahtumat, kuten matala tai korkea verensokeri (VS) tai tietyn verran negatiivista aktiivista insuliinia (IOB). Automaatiot voivat hoitaa myös toistuvia tapahtumia, kuten aterioita tai liikuntaa tiettyyn aikaan päivästä, tai tilanteita, joissa käyttäjä on tietyn etäisyyden päässä GPS-sijainnista tai Wi-Fi-verkon (SSID) alueella. Automaatio voi varmuuskopioida AAPS:n asetukset aikataulun mukaan tai jokaisen podin vaihdon yhteydessä.

Automaatiosääntöjä luodaan ja muokataan **Automaatio**-näkymässä (**Hallinta → Automaatio**). Jokainen sääntö määritellään kahdella ominaisuudella:

- Yksi tai useampi ehto tai ”laukaisin” (trigger), joka käynnistää toiminnon.

    Esimerkiksi tietty aikataulu, tapahtuma tai AAPS:n jonkin ominaisuuden arvo

- Yksi tai useampi suoritettava toiminto.

    Esimerkiksi hälytys, profiilin prosenttiosuuden asettaminen tai AAPS:n asetusten vienti podin vaihdon yhteydessä.


Automaatiovaihtoehtoja on paljon, ja käyttäjiä kannustetaan tutustumaan niihin AAPS-sovelluksen Automaatio-osiossa. Voit myös etsiä muiden käyttäjien automaatioesimerkkejä AAPS-käyttäjäryhmistä [**Facebookissa**](https://www.facebook.com/groups/AndroidAPSUsers) ja [**Discordissa**](https://discord.gg/4fQUWHZ4Mw).

## Miten automaatiot voivat auttaa

1. **Toistuvien tehtävien automatisointi:** ohjelmoidut toiminnot suoritetaan automaattisesti ilman käyttäjän toimia.

1. **Päätösväsymyksen vähentäminen:** **Automaatioiden** tärkein hyöty on, että käyttäjän ei tarvitse puuttua **AAPS**:n toimintaan käsin. [Tutkimuksen](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6286423/#ref4) mukaan tyypin 1 diabetesta sairastavien on tehtävä keskimäärin 180 ylimääräistä päätöstä päivässä. **Automaatiot** voivat keventää henkistä kuormaa, jolloin käyttäjän voimia vapautuu elämän muihin asioihin.

1. **Mahdollisesti parempi hoitotasapaino:** **automaatiot** voivat esimerkiksi varmistaa, että **tilapäiset tavoitteet** asetetaan aina tarvittaessa, myös kiireisinä aikoina tai kun asiat unohtuvat. Jos esimerkiksi diabetesta sairastavalla lapsella on koulussa liikuntaa tiistaisin klo 10 ja torstaisin klo 14 ja hän tarvitsee korkean tilapäisen tavoitteen (”TT”) 30 minuuttia ennen liikuntaa, **tilapäisen tavoitteen** voi ottaa käyttöön **automaatiolla**.

1. **AAPS:ää voi mukauttaa hyvin pitkälle** toimimaan tietyissä tilanteissa aggressiivisemmin tai varovaisemmin käyttäjän toiveiden mukaan. Esimerkiksi tilapäisesti pienennetyn **profiilin** prosenttiosuuden käynnistäminen määräajaksi, jos yöllä syntyy negatiivinen **IOB**, mikä viittaa siihen, että nykyinen **profiili** voi olla liian voimakas.

Alla oleva esimerkki näyttää, miten **automaatio** voi poistaa työvaiheita.

Käyttäjä liikkuu joka aamu klo 6: hänen on muistettava asettaa AAPS:ssä käsin tilapäinen tavoite ”Aktiivisuus” klo 5 ennen liikuntaa.

![Toiminnot käsin ilman automaatiota](../images/Automations/automation_concept_manual.png)

Käyttäjä on asettanut **automaation** käynnistämään klo 5 tilapäisen tavoitteen ”Aktiivisuus”, jotta hänen **verensokerinsa** ja **IOB**:nsa ovat sopivat klo 6 alkavaa liikuntaa varten:

![Automaation tekemät toiminnot](../images/Automations/automation_concept_automated.png)

## Tärkeää huomioitavaa ennen automaatioiden käyttöönottoa

1. Ennen tiettyjen automaatioiden määrittämistä **verensokerisi** hoitotasapainon pitäisi olla kohtuullinen **AAPS**:n kanssa. Automaatioilla ei pidä korjata epäoptimaalisia basaali-, **ISF**- tai **CR**-asetuksia (tästä lisää alempana). Vältä automaattista **profiilin vaihtoa** **verensokerin** nousun korjaamiseksi, kun nousu johtuu _esim._ ruoasta. Ne on parempi hoitaa muilla keinoilla (SMB:t jne.).

1. Kuten mikä tahansa tekniikka, **CGM:t**, **pumput** ja puhelimet voivat toimia väärin: tekniset ongelmat tai sensorivirheet voivat häiritä **automaatioiden** toimintoja, ja käyttäjän voi olla tarpeen puuttua tilanteeseen käsin.

1. **Automaatioiden tarpeet muuttuvat todennäköisesti, kun arkirutiinit muuttuvat**. Kun siirryt työ-, koulu- ja lomajaksojen välillä, aseta kalenteriisi muistutus tarkistaa, mitkä **automaatiot** ovat käytössä (niitä on helppo ottaa käyttöön ja poistaa käytöstä). Esimerkiksi kun lähdet lomalle etkä enää tarvitse koululiikuntaa tai päivittäistä liikuntaa varten määritettyä automaatiota, tai kun ajoituksia on muutettava.

1. **Automaatiot** voivat olla ristiriidassa keskenään. Uudet **automaatiot** kannattaa tarkistaa huolellisesti turvallisessa ympäristössä ja selvittää, miksi **automaatio** käynnistyi tai jäi käynnistymättä odotetulla tavalla.

1. Jos käytät Autosensia, yritä käyttää **tilapäisiä tavoitteita** **profiilin vaihtojen** sijaan. **Tilapäiset tavoitteet** eivät palauta Autosensia nollaan. **Profiilin vaihdot** palauttavat Autosensin nollaan.

1. Useimmat **automaatiot** kannattaa asettaa vain **rajatuksi ajaksi**, jonka jälkeen **AAPS** voi arvioida tilanteen uudelleen ja toistaa **automaation** tarvittaessa, jos ehto täyttyy edelleen. Esimerkiksi ”aloita tilapäinen tavoite 7,0 mmol/L 30 minuutiksi” tai ”aloita **profiili** 110 % 10 minuutiksi” _ja_ ”aloita tilapäinen tavoite 5,0 mmol/L 10 minuutiksi”. Jos **automaatioilla** tehdään pysyviä muutoksia (esim. voimakkaampi profiilin prosenttiosuus), hypoglykemian riski kasvaa.

## Milloin voin alkaa käyttää automaatioita?

**Automaatioita** voi alkaa käyttää **tehtävässä 10**.

## Missä automaatiot ovat AAPS:ssä?

Avaa päänäkymän alareunan navigoinnista **Hallinta** ja valitse **Automaatio**.

## Miten määritän automaation?

Määritä **automaatio** painamalla Automaatio-näkymän **+**-painiketta, jolloin luot ”säännön”:

![Automaation luonti](../images/Automations/automation_create.png)

* anna ”säännölle” nimi (Säännön nimi);
* paina **Ehto**-kohdan alla ”**MUOKKAA**”. Valitse **Ehto**-näkymässä, miten laukaisimet yhdistetään (**Ja**, **Tai**, **Poissulkeva tai**), ja paina ”**Lisää laukaisin**”:

![Automaation ehto](../images/Automations/automation_trigger_editor.png)

* lisää vähintään yksi laukaisin:

![Automaation laukaisimet](../images/Automations/automation_triggers.png)

* paina **Toiminto**-kohdan alla ”**LISÄÄ**” ja valitse yksi toiminto:

![Automaation toiminnot](../images/Automations/automation_actions.png)

* tallenna sääntö **Tallenna**-painikkeella ja varmista, että säännön nimen vasemmalla puolella oleva valintaruutu on valittuna, jotta **automaatio** on käytössä:

![Automaatio käytössä](../images/Automations/automation_rule_activated.png)

Poista **automaatiosääntö** käytöstä poistamalla valinta **automaation** nimen vasemmalla puolella olevasta valintaruudusta. Alla olevassa esimerkissä **automaatio** on joko käytössä (valittuna) tai ei käytössä (ei valittuna):

![Automaatiosääntöjä käytössä ja pois käytöstä](../images/Automations/automation_rule_activated_deactivated.png)


Kun määrität **automaatiota**, voit ensin testata sitä valitsemalla kohdassa ”Toiminnot” vaihtoehdon ”Ilmoitus”. Silloin **AAPS** näyttää ensin ilmoituksen sen sijaan, että se suorittaisi toiminnon automaattisesti. Kun olet varma, että ilmoitus tulee oikeaan aikaan ja oikeilla ehdoilla, voit päivittää **automaatiosäännön** niin, että ”Ilmoitus” korvataan varsinaisella toiminnolla.

![Hälytystoiminnot](../images/Automations/automation_alert_actions.png)

```{admonition} Important note
:class: note

**Automaatiot** ovat käytössä silloinkin, kun loop on poistettu käytöstä!
```


## Milloin säännöt tarkistetaan

**AAPS** tarkistaa kaikki **automaatiosäännöt** aina, kun uusi glukoosilukema on käsitelty. Säännöt arvioidaan siis CGM:si tahdissa, myös puhelimen näytön ollessa pois päältä. Säännöt tarkistetaan myös, kun puhelin alkaa latautua, kun verkko tai sijainti muuttuu ja kun Bluetooth-laite yhdistyy. Kerrallaan on käynnissä vain yksi tarkistus, joten sääntöä, jonka toiminnot kestävät jonkin aikaa (esimerkiksi pumppukomento), ei voida suorittaa kahdesti.

## Turvarajat

**Automaatioille** on asetettu turvarajat:

* **Automaation** asettaman **tilapäisen tavoitteen** on oltava välillä 72–180 mg/dL (tai 4–10 mmol/L).
* **Profiilin prosenttiosuuden** on oltava välillä 50–130 %.
* **Automaation** suorituskertojen (ja ensimmäisen suorituksen) välillä on 5 minuutin aikaraja.

## Negatiivisten arvojen oikea käyttö

```{admonition} Warning
:class: warning

Ole varovainen, kun valitset **automaatiossa** negatiivisen arvon
```

Ole varovainen, kun valitset **automaatioiden** ehdossa ”negatiivisen arvon”, esimerkiksi ehdolla ”on pienempi kuin”. Esimerkiksi:

![Vertailuoperaattorit](../images/Automations/automation_comparison_operators.png)

**Esimerkki 1:** Ehto **”on pienempi kuin”** ”-0,1 mmol/L” (tai ”-2 mg/dL”):

Käynnistää **automaation** mille tahansa luvulle, joka on **aidosti pienempi kuin** -0,1 (-2). Tähän kuuluvat luvut kuten -0,2, -0,3, -0,4 (-4, -6, -8) ja niin edelleen. Muista, että -0,1 (-2) itse **ei** sisälly tähän ehtoon. (Ehto ”on yhtä suuri tai pienempi kuin -0,1 mmol/L (-2 mg/dL)” _sisältäisi_ arvon -0,1 mmol/L tai -2 mg/dL).

**Esimerkki 2:** Ehto ”on suurempi kuin” -0,1 mmol/L (-2 mg/dL):

Käynnistää **automaation** mille tahansa luvulle, joka on **suurempi kuin** -0,1 mmol/L (-2 mg/dL). Tähän kuuluvat luvut kuten 0, 0,2, 0,4 mmol/L (0, 4, 8 mg/dL) ja kaikki muut positiiviset luvut.

On tärkeää miettiä tarkkaan, mitä **automaatiollasi** tarkalleen haluat, kun valitset näitä ehtoja ja arvoja.

(automations-automation-triggers)=
## Automaation laukaisimet

![Automaation laukaisimet](../images/Automations/automation_triggers.png)

Vieritä alas nähdäksesi luettelon loppuosan:

![Automaation laukaisimet, jatkoa](../images/Automations/automation_trigger_picker_2.png)

Käyttäjä voi valita erilaisia laukaisimia. Laukaisimet ovat ehtoja, joiden on täytyttävä, jotta automaatio suoritetaan. Alla oleva luettelo ei ole täydellinen:

**Laukaisin:** ehtojen yhdistäminen

**Vaihtoehdot:**

Useita ehtoja voi yhdistää seuraavasti:
* “Ja”
* “Tai”
* “Poissulkeva tai” (tarkoittaa, että toiminto tai toiminnot suoritetaan, jos yksi – ja vain yksi – ehdoista täyttyy)

**Laukaisin:** aika vs. toistuva aika

**Vaihtoehdot:**

* aika = yksittäinen ajankohta
* toistuva aika = jotain, mikä toistuu säännöllisesti (esim. kerran viikossa, joka arkipäivä jne.)

**Laukaisin:** sijainti

**Vaihtoehdot:**

* käyttäjä voi valita tarvitsemansa sijaintipalvelun kohdassa [Asetukset > Automaatio](#preferences-maintenance-settings).

**Laukaisin:** sijaintipalvelu

**Vaihtoehdot:**

* Käytä passiivista sijaintia: **AAPS** hakee sijainnin vain, kun muut sovellukset pyytävät sitä.
* Käytä verkkosijaintia: Wi-Fi-verkkosi sijainti.
* Käytä GPS-sijaintia (Huomio! Tämä voi kuluttaa akkua liikaa!)

**Laukaisimet**: pumpun ja sensorin tiedot

* Kanyylin ikä -laukaisin: käytettävissä kaikissa pumpuissa
* Insuliinin ikä -laukaisin: käytettävissä tuetuissa pumpuissa
* Pumpun pariston ikä -laukaisin: käytettävissä tuetuissa pumpuissa
* Sensorin ikä -laukaisin: aina käytettävissä
* Podin aktivointi -laukaisin: käytettävissä patch-pumpuissa

Huomaa, että kaikissa ikään liittyvissä laukaisimissa yhtäsuuruusvertailu tuskin koskaan laukeaa, joten silloin tarvitaan kaksi laukaisinta, jotka muodostavat välin

* Säiliön taso -laukaisin: käytettävissä kaikissa pumpuissa. Vertailu ”NOT\_AVAILABLE” ei toimi tässä laukaisimessa, koska arvo on **AAPS**:ssä aina täytetty
* Pumpun pariston varaus -laukaisin: käytettävissä tuetuissa pumpuissa. Vertailu ”NOT\_AVAILABLE” ei toimi tässä laukaisimessa, koska arvo on **AAPS**:ssä aina täytetty

(automations-automation-action)=
## Toiminto

![Automaation toiminnot](../images/Automations/automation_actions.png)

Vieritä alas nähdäksesi luettelon loppuosan:

![Automaation toiminnot, jatkoa](../images/Automations/automation_action_picker_2.png)

**Toiminnot:** aloita **tilapäinen tavoite**

**Vaihtoehdot:**

* **Verensokerin** on oltava välillä 72–180 mg/dL (4–10 mmol/L)
* **TT** toimii vain, jos aiempaa tilapäistä tavoitetta ei ole — **AAPS** lisää sääntöön tämän automaattisesti rivinä ”**Esiehdot: Temp target not exists**”

**Toiminnot:** lopeta **tilapäinen tavoite**

**Vaihtoehdot:**

ei mitään

**Toiminnot:** **Profiilin prosenttiosuus**

**Vaihtoehdot:**

* **Profiilin** on oltava välillä 50–130 %
* toimii vain, jos edellinen prosenttiosuus on 100 %

**Toiminnot:** **Vaihda tasoitus** (**Loop & insuliini** -ryhmässä)

**Vaihtoehdot:**

* valitse [tasoitusmenetelmä](../CompatibleCgms/SmoothingBloodGlucoseData.md), johon vaihdetaan. Luettelo on sama kuin kohdassa **Kokoonpano** > **Tasoitus**, ja toiminto tekee täsmälleen saman kuin muutos siellä: uusi menetelmä tallennetaan, synkronoidaan pariksi yhdistettyihin client-laitteisiin, ja verensokeritiedot tasoitetaan heti uudelleen.
* toimii vain, jos kyseinen tasoitusmenetelmä ei ole jo käytössä — **AAPS** lisää sääntöön tämän automaattisesti rivinä ”**Esiehdot: Tasoitus … ei ole käytössä**”. Kun valittu tasoitus on käytössä, sääntö ohitetaan hiljaa.
* Esimerkki: uusi sensori on ensimmäisenä päivänään usein kohinainen. Kaksi **Sensorin ikä** -laukaisimella varustettua sääntöä antavat voimakkaamman suodatuksen sensorin tasaantuessa ja sen jälkeen viiveettömän tasoituksen:
  * **Sensorin ikä** alle 24 h: **Vaihda tasoitus** → **Unscented Kalman Filter**
  * **Sensorin ikä** yli 24 h: **Vaihda tasoitus** → **Keskiarvotasoitus**

**Toiminnot:** **Muistiinpano** (luettelon **Hälytykset**-ryhmässä)

**Vaihtoehdot:**

* valitse kirjattava tapahtuma: **Muistiinpano**, **Liikunta**, **Kysymys**, **Tiedote** tai **Kanyylin vaihto**, sekä halutessasi muistiinpano. Toiminnon nimi muuttuu valitsemasi tapahtuman mukaiseksi.
* **Kesto** (kesto): käytetään tapahtumille **Muistiinpano**, **Liikunta** ja **Kanyylin vaihto**. **Kysymys** ja **Tiedote** eivät sisällä kestoa: ne kirjaavat sen sijaan nykyisen verensokerisi.
* **Kanyylin vaihto** nollaa kanyylin iän, aivan kuin olisit kirjannut kanyylin vaihdon käsin. Esimerkki: jotkin pumput (kuten Combo) kirjaavat säiliön vaihdon itse, mutta eivät kanyylin vaihtoa. Jos vaihdat aina molemmat samalla kertaa, sääntö, jossa **Insuliinin ikä** on alle 1 tunti ja **Kanyylin ikä** yli 24 tuntia, voi kirjata kanyylin vaihdon puolestasi.

![Muistiinpano-toiminnon tapahtumat](../images/Automations/automation_action_careportal_events.png) ![Muistiinpano-toiminto asetettuna tapahtumaan Kanyylin vaihto](../images/Automations/automation_action_careportal_site_change.png)

**Toiminnot:** **Lähetä SMS kaikkiin numeroihin** (**Hälytykset**-ryhmässä)

**Vaihtoehdot:**

* kirjoita viestin teksti. Viesti lähetetään kaikkiin puhelinnumeroihin, jotka on sallittu [SMS-viestinnän](../RemoteFeatures/SMSCommands.md) asetuksissa. Lisäosan ”SMS-viestintä” on oltava käytössä.

**Toiminnot:** **Vaihda profiiliksi** (**Profiili**-ryhmässä)

**Vaihtoehdot:**

* valitse käyttöön otettava **profiili**. Se otetaan käyttöön 100 %:n prosenttiosuudella ilman ajansiirtoa. Jos profiili on jo käytössä, toiminto ei tee mitään.

**Toiminnot:** **Ota SMB käyttöön / poista käytöstä** (**Loop & insuliini** -ryhmässä)

**Vaihtoehdot:**

* valitse **Päällä** tai **Pois**. Tämä muuttaa OpenAPS SMB:n asetusta **Ota SMB käyttöön** täsmälleen niin kuin olisit muuttanut sitä **Asetukset**-kohdassa, ja muutos pysyy, kunnes sinä tai jokin toinen sääntö muuttaa sen takaisin.

**Toiminnot:** **Suorita Autotune** (**Loop & insuliini** -ryhmässä)

**Vaihtoehdot:**

* valitse säädettävä profiili ja päivien määrä: katso [Autotunen ajaminen automaatiosäännöllä](#autotune-run-autotune-with-an-automation-rule).

**Toiminnot:** **Lopeta käsittely** (**Loop & insuliini** -ryhmässä)

**Vaihtoehdot:**

* ei mitään. Kun tämän toiminnon sisältävän säännön ehdot ovat tosia, **AAPS** ei tarkista luettelossa sen alapuolella olevia sääntöjä. Heti kun sen ehdot eivät enää ole tosia, alapuolella olevat säännöt tarkistetaan tavalliseen tapaan. Lisää se sääntöön, jonka on oltava etusijalla sen alapuolella oleviin sääntöihin nähden (katso [automaatioiden järjestys](#Automations-the-order-of-the-automations-in-the-list-matters)).

**Toiminnot:** **Suorita tilanne**, **Lopeta tilanne**, **Ota tilanne käyttöön**, **Poista tilanne käytöstä** (**Tilanteet**-ryhmässä)

**Vaihtoehdot:**

* valitse [tilanne](Scenes.md), joka suoritetaan, lopetetaan, otetaan käyttöön tai poistetaan käytöstä.
* **Lopeta tilanne** lopettaa valitun tilanteen vain, jos juuri se on nyt käynnissä. Jos jokin muu tilanne on käynnissä, siihen ei kosketa, ja sääntö ohitetaan, kun valittu tilanne ei ole käynnissä. Tilanne päättyy samoin kuin jos olisit lopettanut sen itse: sen jatkotilanne ei käynnisty.
* Kun [tilanne](Scenes.md) on käynnissä, se hallitsee tilapäistä tavoitetta ja profiilia. Toiminnot, jotka aloittavat tai lopettavat tilapäisen tavoitteen, vaihtavat profiilin tai muuttavat profiilin prosenttiosuutta, vaativat silloin, että ”mikään tilanne ei ole käynnissä”, paitsi jos samassa säännössä on ennen niitä toiminto **Lopeta tilanne**.

(Automations-order-of-actions)=
### Toimintojen järjestys säännössä

Säännön toiminnot suoritetaan luettelon järjestyksessä. Kun säännössä on useampi kuin yksi toiminto, jokaisella toiminnolla on kahva: kosketa sitä pitkään ja vedä toimintoa ylös tai alas.

Järjestyksellä on merkitystä **esiehdoille**, jotka **AAPS** lisää sääntöön. Aiempi toiminto voi lopettaa sen, minkä on oltava lopetettuna ennen myöhempää toimintoa:

* *Lopeta tilapäinen tavoite*, sitten *Aloita tilapäinen tavoite*: sääntö suoritetaan myös silloin, kun tilapäinen tavoite on käynnissä, koska ensimmäinen toiminto lopettaa sen.
* *Lopeta tilanne*, sitten *Suorita tilanne* (tai tilapäisen tavoitteen tai profiilin toiminto): sääntö suoritetaan myös silloin, kun ensimmäinen tilanne on käynnissä. Näin yksi sääntö voi vaihtaa tilanteesta toiseen.

Säännön alla näkyvät esiehdot päivittyvät jokaisen siirron jälkeen. Jokainen esiehto tarkistetaan uudelleen juuri ennen kuin sen toiminto suoritetaan. Jos aiempi toiminto ei saanut aikaan sitä, mitä tarvittiin, sääntö pysähtyy siihen, ja [automaation loki](#Automations-automation-logs) kertoo syyn, esimerkiksi *Pysäytetty, ehto ei täyty nyt: Tilapäistä tavoitetta ei ole*.

Kun toiminto on lisätty, oletusarvot on muutettava halutuiksi napsauttamalla ja säätämällä niitä.

![Tilapäisen tavoitteen toiminnon arvot](../images/Automations/automation_action_temp_target_values.png)

(Automations-the-order-of-the-automations-in-the-list-matters)=
## **Automaatioiden** järjestyksellä luettelossa on merkitystä
 **AAPS** suorittaa luodut säännöt tärkeysjärjestyksessä **automaatioluettelon** ylimmästä alkaen. Jos esimerkiksi ”Low”-**automaatio** on tärkein **automaatio** ja kaikkia muita sääntöjä tärkeämpi, tämän **automaation** pitäisi olla käyttäjän **automaatioluettelon** ylimpänä, kuten alla:


![Automaatiosääntöjen luettelo](../images/Automations/automation_rule_list.png)

Muuta **automaatiosääntöjen** tärkeysjärjestystä koskettamalla pitkään säännön oikealla puolella olevaa **=**-kahvaa. Järjestä **automaatiot** uudelleen siirtämällä sääntöjä ylös tai alas.

![Automaatiosääntöjen järjestäminen uudelleen](../images/Automations/automation_rule_reorder.png)

## Automaatiosääntöjen poistaminen

Poista **automaatiosääntö** napsauttamalla roskakorikuvaketta.

![Automaatiosääntöjen poistaminen](../images/Automations/automation_rule_delete.png)

## Esimerkkejä automaatioista

Alla on esimerkkejä **automaatioista**. Lisää keskustelua **automaatioista** ja siitä, miten käyttäjät ovat mukauttaneet **automaatioitaan**, löytyy Facebookin keskusteluryhmistä tai Discordista. Alla olevia esimerkkejä ei pidä kopioida, ellei käyttäjä ymmärrä hyvin, miten **automaatio** toimii.

(automations-low-glucose-temp-target)=
### Tilapäinen tavoite matalalla glukoosilla

Tämä **automaatio** käynnistää automaattisesti **tilapäisen tavoitteen**, kun **verensokeri** laskee tietyn rajan alle — tässä, kun glukoosi on alle 70 mg/dL, aloitetaan 110 mg/dL:n tavoite 30 minuutiksi:

![Esimerkki: matalan glukoosin sääntö](../images/Automations/automation_example_low_glucose_rule.png)

### Lounasajan tilapäinen tavoite (Sijainti-ehdolla)

![Esimerkki: lounassääntö](../images/Automations/automation_example_lunch_rule.png)

Tämä **automaatio** on luotu käyttäjälle, joka syö lounaansa töissä suunnilleen samaan aikaan joka arkipäivä. Se käynnistyy vain, jos käyttäjä on määritetyssä sijainnissa (”Sijainti”).  Jos käyttäjä ei siis jonain päivänä ole töissä, tämä **automaatio** ei käynnisty.

Tämä **automaatio** asettaa klo 13.00 matalan **tilapäisen tavoitteen** (Ateria pian), joka ohjaa verensokerin arvoon 90 mg/dL (tai 5 mmol/L) lounaan valmisteluna.

Laukaisimella ”Sijainti” on nimi, sijainti (napauta **Valitse kartalta** tai käytä nykyistä sijaintiasi) ja säde metreinä. Se laukeaa, kun olet alueen sisällä (tai ulkopuolella):

![Esimerkki: lounassääntö sijaintiehdolla](../images/Automations/automation_example_lunch_location_condition.png)

”Ja”-yhdistelyn vuoksi **automaatio** toteutuu vain ”valittuna aikana” ja jos käyttäjä on valitussa sijainnissa.

**Automaatio** ei käynnisty tässä sijainnissa muina aikoina eikä tähän aikaan valitun sijainnin 50 metrin säteen ulkopuolella.

### Wi-Fi SSID -sijaintiin perustuva automaatio

Wi-Fi SSID on hyvä vaihtoehto käynnistää **automaatio** tietyn Wi-Fi-verkon kantaman sisällä (verrattuna GPS:ään): se on melko tarkka, kuluttaa vähemmän akkua ja toimii sisätiloissa, joissa GPS ja muut sijaintipalvelut eivät ehkä ole käytettävissä.

Tässä toinen esimerkki **tilapäisen tavoitteen** asettamisesta vain työpäivinä ennen aamiaista (1).


**Automaatio** laukeaa klo 5.30 vain maanantaista perjantaihin (2)  
ja kun puhelin on yhdistetty kodin Wi-Fi-verkkoon (3).


Se asettaa sitten **tilapäisen tavoitteen** 75 mg/dL 30 minuutiksi (4). Sijainnin lisäämisen etuja on esimerkiksi se, että sääntö ei laukea, kun käyttäjä on lomamatkalla.

![Wi-Fi-sääntö: säännön nimi (1), arkipäivien aikaehto (2) ja Wi-Fi SSID -ehto (3)](../images/Automations/automation_example_wifi_rule.png)

Vieritä alas nähdäksesi toiminnon: **tilapäinen tavoite** 75 mg/dL 30 minuutiksi (4).

![Wi-Fi-säännön toiminto: tilapäinen tavoite 75 mg/dL 30 minuutiksi (4)](../images/Automations/automation_example_wifi_action.png)

Tässä kuvakaappaus **automaation** laukaisimista:

1) Pää-”AND”-ehdon alla (molempien ehtojen on täytyttävä, jotta sääntö laukeaa) 1) Recurring time = M,T,W,T,F At 5:30am  
1) Wi-Fi SSID = My_Home_WiFi_Name

![Esimerkki: Wi-Fi-ehto](../images/Automations/automation_example_wifi_condition.png)

(automating-preference-settings-export)=

## Asetusten viennin automatisointi

### Automaattiset viennit: ajastettu (päivittäin)

Kuvakaappaukset automaation laukaisimista:

1) Ehto: Toistuva aika = M,T,W,T,F At 8:00am 1) Toiminto: Asetusten vienti (kirjoita kohtaan ”Teksti hoitoihin” ”Daily”)

![Ajastetut viennit](../images/Automations/automation_settings_export_daily.png)

Huomautus: viennin suoritus kirjataan Careportaliin

Toiminto odottaa, kunnes vienti on mennyt perille jokaiseen valitsemaasi paikkaan (paikallinen, pilvitallennus tai molemmat). Jos yksi paikka epäonnistuu, toiminto epäonnistuu ja viesti kertoo, mikä niistä, esimerkiksi ”*Asetukset vietiin paikallisesti, mutta vienti pilvitallennukseen EPÄONNISTUI!*”.

### Automaattiset viennit: podin aktivointi (vain patch-pumput)

Kuvakaappaukset automaation laukaisimista:

1) Ehto: Podin aktivointi 1) Toiminto: Asetusten vienti (kirjoita kohtaan ”Teksti hoitoihin” ”Pod Activation: settings export”)

![Vienti podin aktivoinnin yhteydessä](../images/Automations/automation_settings_export_pod_activation.png)

Huomautus: viennin suoritus kirjataan Careportaliin. Huomautus: automaatio ei käynnisty **lainkaan**, jos et ole aiemmin vienyt asetuksia käsin. Katso automaattisen asetusten viennin oikea käyttöönotto kohdasta [Asetukset → Ylläpito](#preferences-maintenance-settings).


(Automations-automation-logs)=
## Automaation lokit

**AAPS** näyttää viimeisimpien **automaatiotapahtumien** lokin **Automaatio**-näkymän alaosassa sääntöjen alapuolella. Sen avulla voit tarkistaa, että sääntösi laukesivat odottamaasi aikaan.

Alla olevassa esimerkissä sääntö **Low glucose temp target** (1) (katso yllä [Tilapäinen tavoite matalalla glukoosilla](#automations-low-glucose-temp-target)) on käytössä. Loki (2) näyttää, että klo 15.09 glukoosi laski alle 70 mg/dL:n ja sääntö laukesi:
* toiminto oli ”Aloita tilapäinen tavoite: 110mg/dL@30 min”: **tilapäinen tavoite** 110 mg/dL 30 minuutiksi;
* Lopussa oleva **OK** tarkoittaa, että toiminto suoritettiin onnistuneesti.

![Automaatio-näkymä: käytössä oleva sääntö (1) ja sen lokimerkintä (2)](../images/Automations/automation_example_log.png)

(automations-troubleshooting)=

## Vianmääritys

* Ongelma: __AAPS ei käynnistä automaatioitani.__

Varmista, että **automaation** nimen vasemmalla puolella oleva valintaruutu on valittuna, jotta sääntö on käytössä:

![Automaatiosääntöjä käytössä ja pois käytöstä](../images/Automations/automation_rule_activated_deactivated.png)

* Ongelma: __Automaationi käynnistyvät väärässä järjestyksessä.__

Tarkista sääntöjesi tärkeysjärjestys yllä kuvatulla tavalla.

* Ongelma: __Ehdossa näkyy ”Tuntematon laukaisin … - ei koskaan tosi”.__

Säännössä on laukaisin, jota tämä **AAPS**-versio ei osaa lukea, esimerkiksi kun olet palannut vanhempaan versioon tai tuonut asetukset uudemmasta versiosta. Tällainen laukaisin ei ole koskaan tosi, joten sääntö ei suoritu. Laukaisin säilytetään muuttamattomana, jotta uudempi versio voi yhä käyttää sitä. Muokkaa sääntöä ja vaihda laukaisin, tai päivitä **AAPS**.

## Vaihtoehtoja automaatioille

Kokeneille käyttäjille on muitakin tapoja automatisoida tehtäviä, esimerkiksi IFTTT tai kolmannen osapuolen Android-sovellus nimeltä Automate. 
