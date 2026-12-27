(for-clinicians-a-general-introduction-and-guide-to-aaps)=

# Terveydenhuollon ammattilaisille: johdanto ja opas AAPS:ään

```{note}
Tämä sivu on yleistason johdanto terveydenhuollon ammattilaisille. Sivu tarkistettiin viimeksi kesäkuussa 2026. AAPS kehittyy jatkuvasti, joten tarkimmat ja ajantasaisimmat tiedot löydät aina [AAPS:n päädokumentaatiosta](../index.md).
```

Tämä sivu on tarkoitettu terveydenhuollon ammattilaisille, jotka ovat kiinnostuneita AAPS:n kaltaisesta avoimen lähdekoodin keinohaimatekniikasta, tai potilaille, jotka haluavat jakaa näitä tietoja hoitotiiminsä kanssa.

Tässä oppaassa on yleistason tietoa itse rakennetuista (DIY) closed loop -järjestelmistä ja erityisesti siitä, miten AAPS toimii. Lisätietoja kaikista näistä aiheista löydät [kattavasta AAPS-dokumentaatiosta verkossa](../index.md). Jos sinulla on kysyttävää, pyydä potilaaltasi lisätietoja tai ota rohkeasti yhteyttä yhteisöön. (Jos et käytä sosiaalista mediaa (esim. [Twitter](https://twitter.com/kozakmilos) tai Facebook), voit lähettää sähköpostia osoitteeseen developers@aaps.app). [Täältä löydät myös joitakin uusimpia tutkimuksia ja hoitotuloksiin liittyviä tietoja](https://openaps.org/outcomes/).

## DIY closed loop -järjestelmän rakentamisen vaiheet:

AAPS:n käytön aloittamiseen tarvitaan seuraavat vaiheet:

* Hanki [yhteensopiva pumppu](../Getting-Started/CompatiblePumps.md), [yhteensopiva Android-laite](../Getting-Started/Phones.md) ja [yhteensopiva CGM-lähde](../Getting-Started/CompatiblesCgms.md).
* [Lataa AAPS:n lähdekoodi ja rakenna ohjelmisto](../SettingUpAaps/BuildingAaps.md).
* [Määritä ohjelmisto viestimään diabeteslaitteiden kanssa ja aseta asetukset ja turvallisuusvalinnat](../SettingUpAaps/SetupWizard.md).

## Miten itse rakennettu (DIY) closed loop toimii

Ilman closed loop -järjestelmää diabetesta sairastava henkilö kerää tiedot pumpusta ja CGM:stä, päättää mitä tehdä ja toimii itse.

Automatisoidussa insuliinin annostelussa järjestelmä tekee saman: se kerää tiedot pumpusta, CGM:stä ja käyttäjän syötteistä, laskee näiden tietojen avulla, kuinka paljon enemmän tai vähemmän insuliinia tarvitaan (perusbasaalitason ylä- tai alapuolella), ja tekee tarvittavat muutokset tilapäisillä basaalitasoilla, jotta verensokeri pysyy tavoitealueella tai palaa sinne lopulta.

Jos AAPS:ää käyttävä laite hajoaa tai joutuu pumpun kantaman ulkopuolelle, pumppu palaa viimeisimmän tilapäisen basaalin päätyttyä tavalliseksi pumpuksi, jossa ennalta ohjelmoidut basaalitasot ovat käytössä.

## Miten tiedot kerätään:

AAPS:ssä Android-laitteessa toimii erityinen sovellus, joka tekee laskelmat, ja laite viestii Bluetoothin kautta tuetun pumpun kanssa. AAPS voi viestiä muiden laitteiden ja pilven kanssa Wi-Fin tai mobiilidatan kautta kerätäkseen lisätietoja ja kertoakseen potilaalle, omaisille ja muille läheisille, mitä se tekee ja miksi.

Android-laitteen on:

* viestittävä pumpun kanssa ja luettava sen historiatiedot - kuinka paljon insuliinia on annosteltu
* viestittävä CGM:n kanssa (joko suoraan tai pilven kautta) - nähdäkseen, miten verensokeri käyttäytyy ja on käyttäytynyt

Kun laite on kerännyt nämä tiedot, algoritmi suoritetaan ja se tekee päätökset asetusten perusteella (ISF, hiilihydraattisuhde, DIA, tavoite jne.). Tarvittaessa se antaa sitten pumpulle komentoja insuliinin annostelunopeuden muuttamiseksi.

Se kerää myös kaikki tiedot boluksista, syödyistä hiilihydraateista ja tilapäisten tavoitteiden muutoksista pumpusta ja käyttäjän syötteistä (AAPS:ssä tai pariksi yhdistetyssä seuraajan puhelimessa) ja käyttää niitä insuliinin annostelunopeuden laskemiseen.

## Mistä se tietää, mitä tehdä?

Avoimen lähdekoodin ohjelmisto on suunniteltu niin, että laite voi helposti tehdä sen työn, jonka ihmiset ennen tekivät itse (manuaalisessa hoidossa) laskiessaan, miten insuliinin annostelua pitäisi muuttaa. Ensin se kerää tiedot kaikista tukilaitteista ja pilvestä, valmistelee tiedot ja tekee laskelmat, ennustaa, miten verensokerin odotetaan käyttäytyvän seuraavien tuntien aikana eri skenaarioissa, ja laskee muutokset, joita tarvitaan verensokerin pitämiseksi tavoitealueella tai sen palauttamiseksi sinne. Seuraavaksi se lähettää tarvittavat muutokset pumpulle. Sitten se lukee tiedot takaisin ja toistaa tämän yhä uudelleen.

Koska tärkein syöte on CGM:stä tuleva verensokeriarvo, on tärkeää, että CGM-tiedot ovat laadukkaita.

AAPS on suunniteltu kirjaamaan läpinäkyvästi kaikki keräämänsä syötetiedot, niistä tehdyn suosituksen ja jokaisen tehdyn toimenpiteen. Siksi kysymykseen ”miksi se tekee X?” on helppo vastata milloin tahansa lokeja tarkastelemalla.

## Esimerkkejä AAPS-algoritmin päätöksenteosta:

AAPS käyttää samaa ydinalgoritmia ja samoja ominaisuuksia kuin OpenAPS. Algoritmi tekee useita ennusteita (asetusten ja tilanteen perusteella), jotka kuvaavat erilaisia skenaarioita siitä, mitä tulevaisuudessa voi tapahtua. Nightscoutissa nämä näkyvät ”violetteina viivoina”. AAPS erottaa nämä [ennusteviivat](#aaps-screens-prediction-lines) eri väreillä. Lokeissa kerrotaan, mikä näistä ennusteista ja mikä aikaväli ohjaa tarvittavia toimenpiteitä.

### Tässä on esimerkkejä violeteista ennusteviivoista ja siitä, miten ne voivat erota toisistaan:

![Esimerkkejä violeteista ennusteviivoista](../images/Prediction_lines.jpg)

(clinicianguide-dosing-scenarios)=

### Tässä on esimerkkejä eri aikaväleistä, jotka vaikuttavat insuliinin annostelun tarvittaviin muutoksiin:

### Tilanne 1 - Nollabasaali turvallisuuden vuoksi

Tässä esimerkissä verensokeri nousee lyhyellä aikavälillä, mutta pidemmällä aikavälillä sen ennustetaan olevan matala. Itse asiassa sen ennustetaan laskevan tavoitteen *ja* turvarajan alapuolelle. Matalan verensokerin estämiseksi AAPS antaa turvallisuuden vuoksi nollabasaalin (tilapäinen basaali 0 %), kunnes eventualBG (millä tahansa aikavälillä) on rajan yläpuolella.

![Annostelutilanne 1](../images/Dosing_scenario_1.jpg)

### Tilanne 2 - Nollabasaali turvallisuuden vuoksi

Tässä esimerkissä verensokerin ennustetaan laskevan matalaksi lyhyellä aikavälillä, mutta lopulta nousevan tavoitteen yläpuolelle. Koska lyhyen aikavälin matala arvo on kuitenkin turvarajan alapuolella, AAPS antaa nollabasaalin, kunnes mikään ennusteviivan piste ei ole enää rajan alapuolella.

![Annostelutilanne 2](../images/Dosing_scenario_2.jpg)

### Tilanne 3 - Insuliinia tarvitaan lisää

Tässä esimerkissä lyhyen aikavälin ennuste näyttää notkahduksen tavoitteen alapuolelle. Sen ei kuitenkaan ennusteta laskevan turvarajan alapuolelle. Lopullinen verensokeri on tavoitteen yläpuolella. Siksi AAPS pidättäytyy lisäämästä insuliinia, joka edistäisi lyhyen aikavälin matalaa verensokeria (eli insuliinia, joka saisi ennusteen laskemaan rajan alapuolelle). Sen jälkeen se arvioi insuliinin lisäämistä, jotta lopullisen ennustetun verensokerin alin taso laskee tavoitteeseen, heti kun se on turvallista. *(Asetuksista sekä tarvittavan insuliinin määrästä ja ajoituksesta riippuen tämä insuliini voidaan annostella tilapäisinä basaaleina tai SMB:inä (super micro bolus)).*

![Annostelutilanne 3](../images/Dosing_scenario_3.jpg)

### Tilanne 4 - Matala tilapäinen basaali turvallisuuden vuoksi

Tässä esimerkissä AAPS näkee, että verensokeri nousee jyrkästi selvästi tavoitteen yläpuolelle. Insuliinin vaikutuksen ajoituksen vuoksi kehossa on kuitenkin jo tarpeeksi insuliinia tuomaan verensokerin lopulta tavoitealueelle. Itse asiassa verensokerin ennustetaan lopulta laskevan tavoitteen alapuolelle. Siksi AAPS ei anna lisäinsuliinia, jotta se ei edistäisi pidemmän aikavälin matalaa verensokeria. Vaikka verensokeri on korkea tai nousee, tässä tilanteessa on todennäköisesti käytössä matala tilapäinen basaali.

![Annostelutilanne 4](../images/Dosing_scenario_4.jpg)

## Asetusten optimointi ja muutosten tekeminen

Terveydenhuollon ammattilaisena, jolla ei ehkä ole kokemusta AAPS:stä tai itse rakennetuista (DIY) closed loop -järjestelmistä, voit kokea haastavaksi auttaa potilastasi optimoimaan asetuksiaan tai tekemään muutoksia hoitotulosten parantamiseksi. Yhteisöllä on useita työkaluja ja [oppaita](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/optimize-your-settings.html), jotka auttavat potilaita tekemään pieniä, testattuja muutoksia asetustensa parantamiseksi.

Tärkeintä potilaille on muuttaa yhtä asetusta kerrallaan ja seurata vaikutusta 2–3 päivän ajan ennen kuin muuttaa toista asetusta (paitsi jos muutos on selvästi huono ja pahentaa tilannetta, jolloin aiempaan asetukseen kannattaa palata heti). Ihmisillä on taipumus kääntää kaikkia nuppeja ja muuttaa kaikkea kerralla; mutta jos niin tekee, asetukset voivat jäädä jatkossa entistä huonommiksi, ja tunnetusti hyvään tilaan voi olla vaikea palata.

Yksi tehokkaimmista työkaluista asetusten muuttamiseen on automaattinen laskentatyökalu basaalitasoille, ISF:lle ja hiilihydraattisuhteelle. Tätä kutsutaan nimellä ”[Autotune](#autotune-how-autotune-calculates-adjustments)”. Se on suunniteltu niin, että tiedot ohjaavat sinua tai potilastasi tekemään asetuksiin vähittäisiä muutoksia. Yhteisössä hyväksi käytännöksi on todettu, että Autotune-raportit ajetaan (tai tarkastellaan) ensin, ennen kuin asetuksia yritetään säätää käsin. Autotune on sisäänrakennettu AAPS:ään lisäosana (plugin) (**Kokoonpano** → **Yleiset** → **Autotune**); katso [Autotune](../AdvancedOptions/Autotune.md). Sen voi ajaa tarvittaessa tai automaattisesti. Koska nämä parametrit ovat edellytys sekä tavalliselle pumppuhoidolle että closed loop -insuliinin annostelulle, Autotune-tulosten käsittely ja näiden parametrien säätäminen on luonteva yhtymäkohta terveydenhuollon ammattilaiseen.

Lisäksi ihmisen toiminta (manuaalisen diabeteksen hoidon ajalta opittu) vaikuttaa usein tuloksiin, myös itse rakennetun (DIY) closed loop -järjestelmän kanssa. Jos esimerkiksi verensokerin ennustetaan laskevan matalaksi ja AAPS vähentää insuliinia laskun aikana, verensokerin nostamiseen arvosta 70 mg/dL (3,9 mmol/L) voi riittää vain pieni määrä hiilihydraatteja (esim. 3–4 g). Monessa tapauksessa joku voi kuitenkin hoitaa matalaa verensokeria paljon suuremmalla hiilihydraattimäärällä (esim. pitäytymällä 15:n sääntöön), mikä aiheuttaa nopeamman verensokeripiikin sekä ylimääräisen glukoosin takia että siksi, että insuliinia oli vähennetty matalaa edeltäneenä aikana.

## OpenAPS

**Tämä opas on muokattu [OpenAPS:n terveydenhuollon ammattilaisille tarkoitetusta oppaasta](https://openaps.readthedocs.io/en/latest/docs/Resources/clinician-guide-to-OpenAPS.html) (The clinician's guide to OpenAPS).** OpenAPS on järjestelmä, joka on kehitetty toimimaan pienellä kannettavalla tietokoneella (jota yleensä kutsutaan nimellä ”rig”). AAPS käyttää monia OpenAPS:ssä toteutettuja tekniikoita ja jakaa suuren osan sen logiikasta ja algoritmeista, minkä vuoksi tämä opas on hyvin samankaltainen kuin alkuperäinen opas. Suuri osa OpenAPS:ää koskevista tiedoista on helppo soveltaa AAPS:ään; tärkein ero on laitteistoalusta, jolla kukin ohjelmisto toimii.

## Yhteenveto

Tämä on yleistason kuvaus siitä, miten AAPS toimii. Lisätietoja saat kysymällä potilaaltasi, ottamalla yhteyttä yhteisöön tai lukemalla koko AAPS-dokumentaation verkossa.

Suositeltavaa lisälukemista:

* [AAPS:n koko dokumentaatio](../index.md)
* [OpenAPS Reference Design](https://OpenAPS.org/reference-design/), joka kertoo, miten OpenAPS on suunniteltu turvalliseksi: https://openaps.org/reference-design/
* [OpenAPS:n koko dokumentaatio](https://openaps.readthedocs.io/en/latest/index.html) 
  * Katso tästä dokumentaatiosta, [miten AAPS muuttaa ennusteet annostelupäätökseksi](#aaps-screens-how-predictions-become-a-dosing-decision), tai taustalla olevan algoritmin tekniset yksityiskohdat [OpenAPS:n determine-basal-dokumentaatiosta](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html#understanding-the-determine-basal-logic)