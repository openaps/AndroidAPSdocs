# Tehtävien suorittaminen

**AAPS**:ssä on sarja tehtäviä (**Tehtävät**), jotka on suoritettava. Ne auttavat käyttäjää etenemään yksinkertaisesta open loop -käytöstä hybrid closed loop -käyttöön ja **AAPS**:n kaikkiin toimintoihin. **Tehtävien** suorittamisen tarkoitus on varmistaa, että:

* olet määrittänyt kaiken oikein **AAPS**-määrityksissäsi;
* olet oppinut **AAPS**:n keskeiset ominaisuudet; ja
* ymmärrät perusasiat siitä, mitä järjestelmäsi pystyy tekemään, jotta voit käyttää **AAPS**:ää luottavaisin mielin.

Kun **AAPS** asennetaan ensimmäistä kertaa, jokainen tehtävä on suoritettava ennen kuin voit siirtyä seuraavaan. Uusia ominaisuuksia avautuu vähitellen sitä mukaa, kun etenet **tehtävästä** toiseen.

**Tehtävät 1–8** ohjaavat sinut **AAPS**:n määrittämisestä älypuhelimessa ”perustason” hybrid closed loop -käyttöön. Tähän kuluu noin 6 viikkoa. Voit edetä **tehtävään 5** asti virtuaalipumpulla (ja käyttää sillä välin jotakin muuta tapaa insuliinin annosteluun). **Tehtävät 9 ja 10** on suunniteltu testaamaan **AAPS**:n edistyneempiä ominaisuuksia diabeteksesi paremman hoitotasapainon saavuttamiseksi. Niiden suorittaminen kestää jopa 3 kuukautta, mahdollisesti kauemmin. Lisätietoja arvioidusta ajankäytöstä löydät täältä: [Kuinka kauan siihen menee?](#preparing-how-long-will-it-take)

**Tehtävissä** etenemisen lisäksi voit tarvittaessa myös poistaa edistymisesi ja [palata aiempaan tehtävään](#CompletingTheObjectives-go-back-in-objectives).

## Varmuuskopioi asetuksesi

```{admonition} Note
:class: note

**AAPS**-asetusten vientiä suositellaan jokaisen **tehtävän** suorittamisen jälkeen!
```

On erittäin suositeltavaa, että [viet asetuksesi](../Maintenance/ExportImportSettings.md) jokaisen tehtävän suorittamisen jälkeen, jotta et menetä **AAPS**:ssä saavuttamaasi edistymistä. Vienti luo **asetustiedoston** (.json), joka kannattaa varmuuskopioida yhteen tai useampaan turvalliseen paikkaan (esim. Google Drive, kiintolevy, sähköpostin liite _jne._). Näin **AAPS**:ssä saavutettu edistyminen tallentuu. Jos puhelimesi katoaa tai poistat edistymisesi vahingossa, json-tiedoston voi ladata takaisin **AAPS**:ään tuomalla tuoreen asetustiedoston. Varmuuskopioitu **asetustiedosto** tarvitaan myös, jos tarvitset jostain syystä uuden **AAPS**-älypuhelimen (puhelimen vaihto, katoaminen, rikkoutuminen _jne._)

**Asetustiedostoon** tallentuu sekä edistymisesi **tehtävissä** että kaikki **AAPS**-asetuksesi, kuten **maksimibolus** _jne._

**Tehtävät** on aloitettava alusta, jos sinulla ei ole asetuksistasi varmuuskopiota ja **AAPS**-älypuhelimellesi tapahtuu jotain. **Tehtävien** läpikäyminen vie aikaa, ja niiden suorittamista uudelleen esimerkiksi kadonneen älypuhelimen vuoksi kannattaa välttää.

(objectives-objective1)=
## Tehtävä 1: Visualisoinnin ja seurannan määrittäminen sekä basaalien ja suhteiden analysointi

**Tehtävässä 1** käyttäjä tekee **AAPS**:n tekniset perusmääritykset. Et voi edetä ennen kuin tämä vaihe on suoritettu.

- Valitse oikea CGM/FGM kohdassa [Kokoonpano → Verensokerilähde](#Config-Builder-bg-source). Katso lisätietoja sivulta [Yhteensopivat CGM-järjestelmät](../Getting-Started/CompatiblesCgms.md).
- Valitse oikea pumppu kohdassa [Kokoonpano → Pumppu](#Config-Builder-pump), jotta pumppusi voi viestiä **AAPS**:n kanssa. Valitse **Virtuaalipumppu**, jos käytät pumppumallia, jolle **AAPS**:ssä ei ole loopin käyttöön sopivaa ajuria, tai jos haluat käydä ensimmäiset **tehtävät** läpi käyttäen insuliinin annosteluun toista järjestelmää. Katso lisätietoja sivulta [Yhteensopivat pumput](../Getting-Started/CompatiblePumps.md).
- Jos käytät Nightscoutia:
  - Noudata [Nightscout](../SettingUpAaps/Nightscout.md)-sivun ohjeita, jotta **Nightscout** voi vastaanottaa ja näyttää **AAPS**:n tiedot.
  - Huomaa, että **NSClientV3**:n URL-osoitteen lopussa **_ei saa_ olla ”/api/v1/”** – katso [Asetukset → NSClientV3](#Preferences-nsclient).
- Jos käytät Tidepoolia:
  - Noudata [Tidepool](../SettingUpAaps/Tidepool.md)-sivun ohjeita, jotta **Tidepool** voi vastaanottaa ja näyttää **AAPS**:n tiedot.

Huomaa: *Sinun on ehkä odotettava seuraavaa sensorin glukoosilukemaa, ennen kuin **AAPS** tunnistaa sen.*

(objectives-objective2)=
## Tehtävä 2: Opi ohjaamaan AAPS:ää

**Tehtävässä 2** on suoritettava useita ”osatehtäviä”, kuten alla olevassa kuvakaappauksessa näkyy. Jokainen tehtävä näyttää tilansa (**1**): oranssi ”**Ei vielä suoritettu**” muuttuu muotoon ”**Suoritettu, hienoa!**” heti, kun **AAPS** on rekisteröinyt toiminnon. Napauta tehtävän alla olevaa **Vihje**-painiketta (**2**), niin siihen liittyvä dokumentaatio avautuu, jos jokin toiminto ei ole sinulle vielä tuttu.

![Kuvakaappaus: tehtävä 2](../images/objectives/Objective2_V2_5.png)

**Tehtävän 2** osatehtävät ovat:
- Aseta **profiilisi** 90 %:iin 10 minuutin ajaksi.
  - _Vihje_: Napauta päänäkymässä profiilisi nimeä, niin **Profiili**-näkymä avautuu. Käytä sitten **Aktivoi** (▶) -painiketta ja aseta prosenttiosuus ja kesto. Lisätietoja sivulla [Profiilin vaihto ja profiilin prosenttiosuus](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).
  - _Huomaa_: **AAPS** ei hyväksy alle 0,05 U/h:n basaalitasoja. Jos **profiilissasi** on enintään 0,05 U/h:n basaalitasoja, sinun on luotava tilapäinen **profiili**, jossa basaalitasot ovat suuremmat, ennen kuin suoritat tämän tehtävän. Vaihda takaisin tavalliseen **profiiliisi**, kun olet suorittanut tämän tehtävän.
- Simuloi ”suihkussa käyntiä” [irrottamalla pumppusi](#AapsScreens-loop-status) **AAPS**:ssä 1 tunnin ajaksi.
  - _Vihje_: napauta päänäkymän verensokeriympyrää, niin Loop-valintaikkuna avautuu, ja valitse sitten kesto kohdasta **Irrota pumppu**.
- Lopeta ”suihkussa käynti” yhdistämällä pumppusi uudelleen.
  - _Vihje_: paina ”disconnected”-kuvaketta, niin loop-ikkuna avautuu uudelleen, ja valitse **Yhdistä pumppu uudelleen**.
- Aseta mukautettu [**tilapäinen tavoite**](../DailyLifeWithAaps/TempTargets.md) 10 minuutin ajaksi.
  - _Vihje_: paina päänäkymän tavoitealuetta, niin tilapäisen tavoitteen näkymä avautuu.
- Näytä **Loop**-lisäosan sisältö.
  - _Vihje_: avaa **Kokoonpano → Loop** ja napauta ”**Avaa lisäosa**”.
- Vieritä tai zoomaa verensokerikuvaajaa nähdäksesi pidempiä tai lyhyempiä aikajaksoja.


(objectives-objective3)=
## Tehtävä 3: Osoita tietosi

**Tehtävässä 3** käyttäjän on läpäistävä monivalintakoe, joka testaa **AAPS**-osaamistasi.

Osa käyttäjistä pitää **tehtävää 3** vaikeimpana suorittaa. Lue **AAPS**-dokumentaatiota kysymysten rinnalla. Jos olet aidosti jumissa, vaikka olet etsinyt vastausta **AAPS**-dokumentaatiosta, hae [Facebook](https://www.facebook.com/groups/AndroidAPSUsers)- tai [Discord](https://discord.gg/4fQUWHZ4Mw)-ryhmästä hakusanalla ”Objective 3” (koska kysymyksesi on todennäköisesti kysytty aiemmin – ja ryhmä on vastannut siihen). Näissä ryhmissä saat ystävällisiä vihjeitä, tai sinut ohjataan **AAPS**-dokumentaation oikeaan kohtaan.

Sillä välin:
- Jotta Open Loop -tilassa ilmoituksia ja tehtäviä päätöksiä (tilapäiset basaalit) olisi vähemmän, aseta **profiiliisi** laaja tavoitealue, _esim._ 90–150 mg/dL tai 5,0–8,5 mmol/L.
- Voit halutessasi asettaa yöksi väljemmän ylärajan tai jopa poistaa Open Loop -tilan käytöstä.

Jatka **tehtävää 3** napauttamalla kysymysriviä, niin kysymys avautuu. Lue jokainen kysymys huolellisesti ja valitse vastauksesi.

Kuhunkin kysymykseen voi olla useampi kuin yksi oikea vastaus! Jos valitset väärän vastauksen, kysymys lukitaan 1 tunniksi, ennen kuin voit palata vastaamaan siihen uudelleen. Huomaa, että vastausten järjestys on voinut muuttua, kun yrität seuraavan kerran. Näin varmistetaan, että luet ne huolellisesti ja todella ymmärrät, onko kukin vastaus oikein vai ei.

```{admonition} __What happens if new question(s) are added to an Objective when I update to a newer version of AAPS?__
:class: note
**AAPS**:ään lisätään aika ajoin uusia ominaisuuksia, joiden vuoksi **tehtäviin**, erityisesti **tehtävään 3**, voidaan joutua lisäämään uusi kysymys. Tämän vuoksi jokainen **tehtävään 3** lisätty uusi kysymys merkitään keskeneräiseksi, koska **AAPS** vaatii sinua vastaamaan siihen. Älä huoli: koska jokainen **tehtävä** on itsenäinen, **et menetä AAPS:n nykyisiä toimintoja**, kunhan muut **tehtävät** pysyvät suoritettuina.
```

## Tehtävä 4: Aloitus open loopilla

**Tehtävän 4** tarkoitus on oppia tunnistamaan, kuinka usein **AAPS** arvioi käyttäjän basaalitasoa glukoosiarvoihin nähden ja suosittelee tilapäisen basaalin muutoksia. Tässä **tehtävässä** otat open loopin käyttöön ensimmäistä kertaa, hyväksyt 20 ehdotettua tilapäisen basaalin muutosta ja tarvittaessa teet ne käsin pumppuusi. Näet myös, miten [**tilapäiset tavoitteet**](../DailyLifeWithAaps/TempTargets.md) vaikuttavat. Jos tilapäisen basaalin asettaminen **AAPS**:ssä ei ole sinulle vielä tuttua, katso pumpun toiminnot **Hallinta**-paneelista ([Minne Actions-välilehti katosi?](#screens-action-tab)).

Tämän tehtävän suorittamisen vähimmäisaika: **7 päivää**. Tämä on pakollinen odotusaika. Seuraavaan **tehtävään** ei voi siirtyä, vaikka kaikki basaalimuutokset olisi jo tehty.

- Valitse Open Loop napauttamalla päänäkymän verensokeriympyrää (katso [Loopin tila](#AapsScreens-loop-status)) ja valitsemalla käyttötilaksi **Open Loop**.
- Tee käsin vähintään 20 tilapäisen basaalin ehdotusta 7 päivän aikana: syötä ne (fyysiseen) pumppuusi ja vahvista AAPS:ssä, että olet hyväksynyt ne. Varmista, että nämä basaalimuutokset näkyvät **AAPS**:ssä ja **Nightscoutissa**.
- Käytä [**tilapäisiä tavoitteita**](../DailyLifeWithAaps/TempTargets.md) tarvittaessa. Kun olet hoitanut hypoglykemian, käytä ennalta määritettyä hypon tilapäistä tavoitetta, jotta järjestelmä ei ylikorjaa, kun verensokeri nousee takaisin.
- Jos käytät tässä vaiheessa yhä [yksinkertaista tilaa](#preferences-simple-mode), nyt on luultavasti hyvä hetki poistaa se käytöstä.

Voit edelleen käyttää [**tehtävässä 3**](#objectives-objective3) kuvattuja vinkkejä, jotta Open Loop -tilassa ehdotettuja basaalimuutoksia tulisi vähemmän. Lisäksi voit muuttaa suositeltujen basaalimuutosten vähimmäisprosenttia asetuksella ”**Open Loop -tilan pienin muutos**” kohdassa **Asetukset → Loop**. Mitä suurempi arvo, sitä vähemmän muutosilmoituksia saat.

![Open Loop -tilan pienin muutospyyntö](../images/objectives/OpenLoop_MinimalRequestChange2.png)

```{admonition} Note
:class: note

Sinun ei tarvitse toteuttaa jokaista järjestelmän suositusta!
```
(objectives-objective5)=
## Tehtävä 5: Open loopin ymmärtäminen, mukaan lukien sen tilapäisten basaalien suositukset

**Tehtävässä 5** alat ymmärtää, miten tilapäisen basaalin suositukset muodostuvat. Tähän kuuluu [basaalin määrityslogiikka](#aaps-screens-how-predictions-become-a-dosing-decision), vaikutuksen analysointi seuraamalla [ennusteviivoja **AAPS**-päänäkymässä](#aaps-screens-prediction-lines) (tai Nightscoutissa) sekä **OpenAPS SMB** -lisäosan näkymässä (**Kokoonpano → APS → Avaa lisäosa**) näkyvien yksityiskohtaisten laskelmien tarkastelu.

Tämän tehtävän suorittamisen arvioitu kesto: **7 päivää**.

Tässä **tehtävässä** sinun on määritettävä ja asetettava ”Maksimibasaalitaso” (max-basal) -arvosi sivulla [OpenAPS-ominaisuudet](#Open-APS-features-max-u-h-a-temp-basal-can-be-set-to) kuvatulla tavalla. Tämän arvon voi asettaa kohdassa [Asetukset → OpenAPS SMB](#Preferences-openaps-smb-settings). [Yksinkertaisessa tilassa](#preferences-simple-mode) **AAPS** asettaa tämän arvon automaattisesti, eikä sinun tarvitse muuttaa sitä. Jos käytät yhä virtuaalipumppua, varmista, että tämä turva-asetus on asetettu sekä **AAPS**:ään että insuliinipumppuusi.

Voit halutessasi asettaa [**profiilisi** glukoositavoitteen](#profile-glucose-targets) tavallista korkeammaksi, kunnes olet tottunut **AAPS**:n laskelmiin ja asetuksiin. Voit halutessasi kokeilla **glukoositavoitteen** säätämistä **profiilissasi** kapeammaksi alueeksi (esimerkiksi enintään 1 mmol/L [enintään 20 mg/dL] leveäksi) ja seurata, miten järjestelmä toimii.

![Stop-merkki](../images/sign_stop.png)

```{admonition} If you have been using a virtual pump, change to a real insulin pump now!
:class: note

Jos käytät open loopia virtuaalipumpulla, **pysähdy tähän**. Napauta tämän **tehtävän** lopussa **Tarkista** vasta, kun olet siirtynyt käyttämään ”oikeaa” pumppua, joka annostelee insuliinia.

```

![blank](../images/blank.png)

(objectives-objective6)=
## Tehtävä 6: Loopin sulkemisen aloittaminen Low Glucose Suspend -tilassa

![Varoitusmerkki](../images/sign_warning.png)
```{admonition} Closed loop will not correct high **BG** values in **Objective 6** as it is limited to **Low Glucose Suspend** only!
:class: note
Sinun on silti korjattava korkeat verensokeriarvot itse (käsin pumpulla tai kynällä annettavilla korjauksilla)!
```

**Tehtävässä 6** suljet loopin ja otat käyttöön sen **Low Glucose Suspend** (LGS) -tilan, kun [max IOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) on asetettu nollaan. Sinun on pysyttävä LGS-tilassa 5 päivää, jotta tämä **tehtävä** suoritetaan. Käytä tämä aika sen tarkistamiseen, että **profiilisi** asetukset ovat oikeat ja ettei LGS-tapahtumia käynnisty liian usein.

Tämän tehtävän suorittamisen vähimmäisaika: **5 päivää**. Tämä on pakollinen odotusaika. Et voi siirtyä seuraavaan **tehtävään** ennen kuin tämä aika on kulunut.

On ratkaisevan tärkeää, että nykyinen **profiilisi** (basaali, ISF, IC) on testattu hyvin, ennen kuin suljet loopin **LGS**-tilassa. Virheelliset **profiilin** asetukset voivat johtaa hypoglykemiatilanteisiin, jotka on hoidettava käsin. Tarkka **profiili** vähentää matalan verensokerin hoidon tarvetta 5 päivän jakson aikana.

**Jos sinulla on edelleen usein tai vakavia matalan verensokerin jaksoja, harkitse [insuliinisi DIA:n](#Config-Builder-insulin-dia), basaalin, ISF:n ja hiilihydraattisuhteiden hienosäätöä.** Katso [Facebook](https://www.facebook.com/groups/AndroidAPSUsers)- tai [Discord](https://discord.gg/4fQUWHZ4Mw)-ryhmää, joissa tästä on keskusteltu paljon.


**Tehtävän 6** aikana **AAPS** ohittaa maxIOB-asetuksen ja asettaa sen nollaan. **Tämä ohitus päättyy, kun siirryt tehtävään 7.**

Tämä tarkoittaa, että kun olet **tehtävässä 6** ja sensorin glukoosiarvot laskevat, **AAPS** vähentää basaalinsuliinin annostelua puolestasi. Jos sensorin glukoosiarvot kuitenkin nousevat, **AAPS** nostaa basaalitason **profiilisi** arvon yläpuolelle vain, jos **basaali-IOB** on negatiivinen aiemman **LGS**-tapahtuman vuoksi. Muuten **AAPS** ei nosta basaalia nykyisen profiiliarvosi yläpuolelle, vaikka glukoosiarvot nousisivat. Tämä varovaisuus auttaa välttämään hypoglykemioita, kun opettelet käyttämään **AAPS**:ää.

**Tämän vuoksi sinun on hoidettava korkeat glukoosiarvot käsin annettavilla korjausboluksilla.**

- Jos IOB on negatiivinen (katso alla oleva kuvakaappaus), **tehtävässä 6** voi käynnistyä tilapäinen basaali (TBR) > 100 %.

![Esimerkki negatiivisesta IOB:stä](../images/objectives/Objective6_negIOB.png)

- Aseta tavoitealueesi hieman tavallista korkeammaksi varmuuden vuoksi ja turvamarginaaliksi.
- Ota käyttöön ”Low Glucose Suspend” -tila napauttamalla päänäkymän verensokeriympyrää ja valitsemalla käyttötilaksi **Low Glucose Suspend**.
- Seuraa aktiivisia tilapäisiä basaaleja yleisnäkymän turkoosista basaalitekstistä tai yleisnäkymän kuvaajan turkoosista basaalikäyrästä.
- Hoidettujen hypoglykemioiden jälkeen verensokerisi voi tilapäisesti nousta jyrkästi, koska basaalia ei voi nostaa verensokerin noustessa takaisin.

(objectives-objective7)=
## Tehtävä 7: Closed loopin hienosäätö, maxIOB:n nostaminen yli 0:n ja verensokeritavoitteiden asteittainen laskeminen

**Tehtävän 7** suorittamiseksi sinun on suljettava loopisi ja nostettava [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)-arvoa. **maxIOB** asetettiin automaattisesti nollaan **tehtävässä 6** Low Glucose Suspend -tilan vuoksi. Näin ei enää ole. **AAPS** alkaa käyttää määrittämääsi maxIOB-arvoa korkeiden glukoosiarvojen korjaamiseen. [Yksinkertaisessa tilassa](#preferences-simple-mode) **AAPS** asettaa maxIOB-arvon automaattisesti, eikä sinun tarvitse muuttaa sitä.

Tämän tehtävän suorittamisen vähimmäisaika: **1 päivä**. Tämä on pakollinen odotusaika. Seuraavaan **tehtävään** ei voi siirtyä ennen kuin tämä aika on kulunut.

- Valitse **Closed Loop** napauttamalla päänäkymän verensokeriympyrää (katso [Loopin tila](#AapsScreens-loop-status)) ja valitsemalla käyttötilaksi **Closed Loop**. Pysy **Closed Loop** -tilassa 1 päivän ajan.

- Nosta ”Max IOB SMB:lle” -arvoa (OpenAPS:ssä nimeltään ”max-iob”) vähitellen yli 0:n, kunnes löydät sinulle parhaiten sopivat asetukset.

Tämän asetuksen oletussuositus on ”**keskimääräinen ateriabolus + 3 × suurin päivittäinen basaali**”, jossa ”suurin päivittäinen basaali” on vuorokauden minkä tahansa aikasegmentin suurin tuntiarvo.

![suurin päivittäinen basaali](../images/MaxDailyBasal2.png)

Tätä suositusta kannattaa pitää lähtökohtana. Jos noudatat tätä sääntöä, mutta huomaat AAPS:n annostelevan liikaa insuliinia glukoosiarvojen noustessa, sinun on ehkä:
* laskettava ”Max IOB SMB:lle” -arvoa;
* tarkistettava **profiilisi** asetukset ja tehtävä vain yksi muutos kerrallaan.

Vaihtoehtoisesti, jos olet hyvin insuliiniresistentti, nosta **maxIOB**-arvoa erittäin varovasti.

Kun olet varma, kuinka suuri **maxIOB** sopii loopin käyttötapaasi, laske **glukoositavoitteesi** haluamallesi tasolle.

(objectives-objective8)=
## Tehtävä 8: Basaalien ja suhteiden säätäminen tarvittaessa ja sitten Autosensin käyttöönotto

Tässä **tehtävässä** tarkastelet uudelleen **profiilisi** toimivuutta ja käytät [Autosens](#Open-APS-features-autosens)-toimintoa virheellisten asetusten osoittimena.

Tämän tehtävän suorittamisen vähimmäisaika: **7 päivää**. Tämä on pakollinen odotusaika. Seuraavaan **tehtävään** ei voi siirtyä ennen kuin tämä aika on kulunut.

Ota [Autosens](../DailyLifeWithAaps/KeyAapsFeatures.md) käyttöön 7 päivän ajaksi ([yksinkertaisessa tilassa](#preferences-simple-mode) se on oletuksena käytössä) ja seuraa [**yleisnäkymän** kuvaajan valkoista viivaa](#AapsScreens-section-g-additional-graphs), joka näyttää insuliiniherkkyytesi nousevan tai laskevan esimerkiksi liikunnan tai hormonien vuoksi. Seuraa **OpenAPS SMB** -lisäosan näkymää (**Kokoonpano → APS → Avaa lisäosa**), josta näet, miten **AAPS** säätää herkkyyttä, basaaleja ja tavoitteita sen mukaisesti.

Nyt on hyvä hetki tarkistaa [herkkyyden tunnistuksen](#Config-Builder-sensitivity-detection) asetukset. Voit tarkastella herkkyyttäsi päänäkymän [lisäkuvaajassa](#AapsScreens-section-g-additional-graphs).

Lisäksi voit käyttää [Autotunea](#autotune-how-autotune-calculates-adjustments) kertaluonteisesti tarkistaaksesi, että basaalisi ovat yhä oikeat, tai tehdä perinteisen basaalitestin.

(objectives-objective9)=
## Tehtävä 9: Muiden oref1-ominaisuuksien, kuten super micro boluksen (SMB), käyttöönotto päiväsaikaan

**Tehtävässä 9** opettelet käyttämään **”Super Micro Bolus (SMB)”** -toimintoa yhtenä keskeisenä toimintona. Kun olet käynyt läpi pakolliset luettavat, ymmärrät hyvin, mitä SMB-annokset ovat, miten ne toimivat ja miksi basaali asetetaan tilapäisesti nollaan SMB-annosten jälkeen (zero-temping).

Tämän tehtävän suorittamisen vähimmäisaika: **28 päivää**. Tämä on pakollinen odotusaika. Seuraavaan tehtävään ei voi siirtyä ennen kuin tämä aika on kulunut.

- [Tämän dokumentaation SMB-osio](#Open-APS-features-super-micro-bolus-smb) ja [OpenAPS-dokumentaation oref1-osio](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html) ovat pakollista luettavaa, jotta ymmärrät **SMB**:n ja **zero-temping**-käsitteen (basaalin tilapäinen asettaminen nollaan).
- Kun olet lukenut ne, voit [nostaa maxIOB-arvoa](#Open-APS-features-maximum-total-iob-openaps-cant-go-over), jotta **SMB**-annokset toimivat tehokkaammin. maxIOB sisältää nyt kaiken **IOB**:n, ei vain kertynyttä basaalia. Tämä raja keskeyttää **SMB**-annokset, kunnes IOB laskee tämän arvon alle (_esim._ **maxIOB** on asetettu 7 U:hun ja ateriaa varten annetaan 8 U:n bolus: SMB-annokset keskeytetään eikä niitä anneta, ennen kuin **IOB** laskee alle 7 U:n). Hyvä lähtökohta on asettaa **maxIOB** = **keskimääräinen ateriabolus + 3 × suurin päivittäinen basaali**, jossa ”suurin päivittäinen basaali” on vuorokauden minkä tahansa aikasegmentin suurin tuntiarvo. Katso vertailukohdaksi [tehtävä 7](#objectives-objective7).
- Arvioi hiilihydraattiesi imeytymisnopeutta ja harkitse ”min_5m_carbimpact”-parametrin muuttamista kohdassa [Asetukset → Imeytymisasetukset → min_5m_carbimpact](#Preferences-min_5m_carbimpact), jos imeytyminen on mielestäsi liian hidasta tai liian nopeaa.

(objectives-objective10)=
## Tehtävä 10: Automaatio

**Automaatiot** tulevat käyttöön, kun **tehtävä 10** aloitetaan.

Tämän tehtävän suorittamisen vähimmäisaika: **28 päivää**. Tämä on pakollinen odotusaika. Seuraavaan tehtävään ei voi siirtyä ennen kuin tämä aika on kulunut.

Lue ensin dokumentaation sivu [Automaatio](../DailyLifeWithAaps/Automations.md).

Määritä yksinkertaisin mahdollinen automaatiosääntö, esimerkiksi Android-ilmoitus muutaman minuutin kuluttua:
- Avaa **Hallinta → Automaatio** ja napauta **+**-painiketta (**Lisää sääntö**).
- Kirjoita **Säännön nimi**, esimerkiksi ”My first automation notification”.
- Napauta kohdassa **Ehto** ”**MUOKKAA**”.
  - Napauta ”**Lisää laukaisin**” ja valitse ”**Aika**”. **AAPS** luo merkinnän tälle päivälle nykyiseen kellonaikaan.
  - Muuta aikaa niin, että sääntö käynnistyy muutaman minuutin kuluttua.
  - Palaa sääntöön napauttamalla **Tallenna**-kuvaketta (oikeassa yläkulmassa).
- Napauta kohdassa **Toiminto** ”**LISÄÄ**” ja valitse ”**Ilmoitus**”.
  - Kirjoita toimintokorttiin viesti, esimerkiksi ”My first automation”.
- Napauta **Tallenna**-kuvaketta (oikeassa yläkulmassa) ja varmista, että sääntö on **Käytössä**.
- Odota, kunnes aika käynnistää ilmoituksen (huomaa, että puhelimestasi riippuen se voi tulla muutaman minuutin myöhässä)

Sen jälkeen voit kokeilla hyödyllisemmän **automaation** määrittämistä. Dokumentaation sivulla on muutamia esimerkkejä, ja voit hakea [Facebook](https://www.facebook.com/groups/AndroidAPSUsers)-ryhmästä kuvakaappauksia hakusanalla ”Automation”. [Discord](https://discord.gg/4fQUWHZ4Mw)-yhteisössä on myös oma kanava tälle aiheelle.

Jos esimerkiksi syöt joka aamu saman aamiaisen samaan aikaan ennen koulua tai töitä, voit luoda **automaation**, kuten ”before-breakfast-target”, joka asettaa hieman matalamman **tilapäisen tavoitteen** 30 minuuttia ennen aamiaista. Tällöin ehtoosi kuuluu todennäköisesti ”Toistuva aika”, jossa valitaan tietyt viikonpäivät (maanantai, tiistai, keskiviikko, torstai, perjantai) ja tietty kellonaika (6.30). Toimintona on ”Aloita tilapäinen tavoite”, jossa tavoitearvo on tavallista matalampi ja kesto 30 minuuttia.

## Kun kaikki tehtävät on suoritettu

Kun olet suorittanut kaikki **tehtävät**, luettelossa näkyy jokaisen kohdalla valintamerkki ja suorituspäivä. **Tehtävät**-kohta katoaa alanavigoinnista; voit silti avata luettelon kohdasta **Kokoonpano → Rajoitukset → Tehtävät → Avaa lisäosa**.

![Kaikki tehtävät suoritettu](../images/objectives/objectives_completed.png)

Paina tehtävän alla olevaa ”**Näytä lisää**”, niin näet sen tehtävät uudelleen:

![Suoritetun tehtävän tiedot](../images/objectives/objective_1_details.png)

(CompletingTheObjectives-go-back-in-objectives)=
## Paluu aiempiin tehtäviin

Jos haluat jostain syystä palata aiempiin **tehtäviin**, avaa suoritettu **tehtävä** ”**Näytä lisää**”-painikkeella ja napauta ”**Nollaa suoritettu tila**”:

![Paluu aiempiin tehtäviin](../images/objectives/Objective_ClearFinished.png)

Samalla tavalla **tehtävän**, jota parhaillaan suoritat, voi aloittaa alusta valitsemalla ”**Nollaa aloitettu tila**”.
