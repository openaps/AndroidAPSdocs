# AAPS:n tärkeimmät ominaisuudet

## Loopin käyttötila

Loopin tila näkyy päänäkymässä yhtenä alla olevista kuvakkeista.

**AAPS**:ssä on useita loop-tiloja, kuten Closed Loop (1), Low Glucose Suspend (LGS - 2) ja Open Loop (3).

Katso kohdasta [AAPS:n näkymät > Päänäkymä > Loopin tila](#AapsScreens-loop-status), miten loop-tila valitaan ja mitä kuvan muut kuvakkeet (4–6) tarkoittavat.

![Loopin tila](../images/main/main_loop_status.png)

(KeyAapsFeatures-OpenLoop)=

### Open Loop

**AAPS** arvioi jatkuvasti kaikkia käytettävissä olevia tietoja (IOB, COB, VS...) ja antaa hoitoehdotuksia (tilapäisiä basaalitasoja) siitä, miten hoitoasi tarvittaessa säädetään.

Ehdotuksia ei toteuteta automaattisesti (kuten closed loop -tilassa). Käyttäjän on toteutettava ehdotukset itse joko syöttämällä ne käsin pumppuun (jos käytössä on virtuaalipumppu) tai painikkeella, jos **AAPS** on yhdistetty oikeaan pumppuun.

Kun **AAPS**:llä on ehdotus, päänäkymän alareunan navigointiin ilmestyy **Loop**-kohta, jossa on vihreä piste. Paina sitä, niin näet ehdotuksen (”Hyväksy uusi tilapäinen basaali”) tason, keston ja perustelun. Toteuta ehdotus painamalla **Suorita**:

![Open loop -ehdotus ja Suorita-painike](../images/screens/loop_tab.png)

Ehdotus on voimassa vain muutaman minuutin. Jos se on yli noin 9 minuuttia vanha tai jos loop on sillä välin keskeytetty tai pumppu irrotettu, **AAPS** hylkää sen eikä pumppuun lähetetä mitään (*”Tämä ehdotus on liian vanha. Pumppuun ei lähetetty mitään. Odota seuraavaa.”*). Odota seuraavaa ehdotusta.

Tämä vaihtoehto on tarkoitettu **AAPS**:n toimintaan tutustumiseen tai tilanteisiin, joissa käytät pumppua, jota ei tueta. Olet Open Loop -tilassa riippumatta siitä, mitä tässä valitset, kunnes **[tehtävä 5](#objectives-objective5)** on suoritettu.

(KeyAapsFeatures-LGS)=

### Low Glucose Suspend (LGS)

Tässä tilassa [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) on asetettu nollaan.

Tämä tarkoittaa, että jos verensokeri laskee, **AAPS** voi pienentää basaalia puolestasi. Jos verensokeri taas nousee, automaattista korjausta ei tehdä. Basaalitasosi pysyvät samoina kuin nykyisessä **profiilissasi**. Vain jos IOB on negatiivinen (aiemman Low Glucose Suspendin vuoksi), lisäinsuliinia annetaan **verensokerin** laskemiseksi.

Tämä tila on käytettävissä tehtävästä **[6](#objectives-objective6)** alkaen.

Sen lisäksi, että voit valita tämän tilan itse, **AAPS** voi myös vaihtaa siihen itse: kun suoritat tehtävää **[6](#objectives-objective6)** ja aina kun se havaitsee päällekkäisiä verensokerilukemia (katso [verensokerin varoitusmerkki](#aaps-screens-bg-warning-sign)).

(KeyAapsFeatures-ClosedLoop)=

### Closed Loop

**AAPS** arvioi jatkuvasti kaikkia käytettävissä olevia tietoja (IOB, COB, VS...) ja säätää hoitoa tarvittaessa automaattisesti (*eli* ilman, että sinun tarvitsee tehdä mitään) saavuttaakseen asetetun [tavoitealueen tai -arvon](#profile-glucose-targets) (bolusten annostelu, tilapäinen basaalitaso, insuliinin katkaisu hypoglykemian välttämiseksi jne.).

Closed Loop toimii lukuisten turvarajojen puitteissa, ja ne voi asettaa yksilöllisesti.

Closed Loop on mahdollinen vain, jos olet tehtävässä **[7](#objectives-objective7)** tai pidemmällä ja käytät tuettua pumppua.

(autosens)= (Open-APS-features-autosens)=

## Autosens

- Autosens on algoritmi, joka tarkastelee verensokerin poikkeamia (positiivisia/negatiivisia/neutraaleja).
- Se yrittää päätellä näiden poikkeamien perusteella, kuinka herkkä tai resistentti olet insuliinille.
- **OpenAPS**:n oref-toteutus käyttää yhdistelmää 24 ja 8 tunnin tiedoista. Se käyttää niistä sitä, joka on herkempi.
- Jos olet aiemmin käyttänyt oref1:tä, huomaat luultavasti, että järjestelmä reagoi muutoksiin vähemmän dynaamisesti, koska herkkyys lasketaan joko 24 tai 8 tunnin tiedoista.
- Kanyylin vaihto tai profiilin vaihto palauttaa Autosens-suhteen 100 %:iin (prosenttiperusteinen profiilin vaihto, jolla on kesto, ei nollaa Autosensia).
- Autosens säätää basaalia ja ISF:ää (eli jäljittelee sitä, mitä profiilin vaihto tekee).
- Jos syöt hiilihydraatteja jatkuvasti pitkän ajan, Autosens toimii sinä aikana heikommin, koska hiilihydraatit jätetään pois **verensokerin** muutosten (delta) laskennasta.
- Poikkeamat muunnetaan **herkkyyssuhteeksi** (prosenttiluvuksi): alle 100 %:n suhde tarkoittaa, että AAPS arvioi sinun olevan insuliinille herkempi kuin **profiilisi** olettaa (joten se pienentää vaikuttavaa basaalia ja suurentaa ISF-arvoa), kun taas yli 100 %:n suhde tarkoittaa, että olet resistentimpi (joten se suurentaa basaalia ja pienentää ISF-arvoa).
- Oletuksena tämä suhde pidetään välillä 0,7 (70 %, herkempi) ja 1,2 (120 %, resistentimpi), jotta poikkeuksellinen data ei voi viedä annostelua liian kauas **profiilistasi**. Näitä rajoja voi säätää Herkkyyden tunnistus -asetusten lisäasetuksissa.
- Autosens ja [Autotune](../AdvancedOptions/Autotune.md) ratkaisevat saman perusongelman eri aikaskaaloilla: Autosens hienosäätää *reaaliaikaista* annostelua minuutti minuutilta viimeisten 8–24 h:n perusteella, kun taas Autotune muokkaa hitaasti itse *profiiliasi* viikkojen historiatietojen perusteella. Molempien käyttäminen on normaalia ja odotettua – ne täydentävät toisiaan eivätkä tee samaa työtä kahteen kertaan.

*Autosens-algoritmin tarkka tekninen kuvaus on [OpenAPS:n Autosens-dokumentaatiossa](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autosens.html).*

(Open-APS-features-super-micro-bolus-smb)=

## Super Micro Bolus (SMB)

**SMB** (lyhenne sanoista **Super micro bolus**) on OpenAPS-ominaisuus, joka otettiin käyttöön vuodesta 2018 alkaen Oref1-algoritmissa. Toisin kuin **AMA**, **SMB** ei säädä glukoosiarvoja pääasiassa tilapäisillä basaalitasoilla, vaan **pienillä mikroboluksilla**. Tilanteessa, jossa **AMA** lisäisi 1,0 IU insuliinia tilapäisellä basaalitasolla, **SMB** annostelee useita mikroboluksia pienissä erissä **5 minuutin välein**, esim. 0,4 IU, 0,3 IU, 0,2 IU ja 0,1 IU. Samaan aikaan (turvallisuussyistä) varsinainen basaalitaso asetetaan joksikin aikaa arvoon 0 IU/h yliannostuksen estämiseksi (**'zero-temping'**, nollabasaali). Näin järjestelmä voi säätää verensokeria nopeammin kuin **AMA**:n tilapäisen basaalitason noston avulla.

SMB:n ansiosta aterioilla, joissa on vain ”hitaita” hiilihydraatteja, voi riittää, että kerrot järjestelmälle suunnitellun hiilihydraattimäärän ja jätät loput **AAPS**:lle. Tämä voi kuitenkin johtaa korkeampiin aterianjälkeisiin huippuihin, koska bolusta ei voi antaa etukäteen ennen ateriaa. Voit myös antaa (tarvittaessa jo ennen ateriaa) **aloitusboluksen**, joka kattaa hiilihydraateista **vain osan** (esim. 2/3 arvioidusta määrästä), ja antaa **SMB**:n annostella loput insuliinista.

![SMB:t IOB-kuvaajassa](../images/SMBs.png)

SMB:t näkyvät [IOB-kuvaajassa](#aaps-screens-iob) sinisinä kolmioina. [Paina pitkään](#aaps-screens-graph-press-and-hold) kuvaajaa kolmion kohdalta, niin näet annostellun insuliinimäärän, tai käytä [Hoitohistoria](#aaps-screens-treatments) -näkymää.

**SMB**:ssä on joitakin turvamekanismeja:

1. **Suurin yksittäinen SMB-annos**  
  Suurin yksittäinen SMB-annos voi olla enintään pienin seuraavista arvoista:
  
        * arvo, joka vastaa nykyistä basaalitasoa (autosensin säätämänä) asetuksessa ”Basaalin enimmäisminuutit SMB:n rajoittamiseen” määritetyn ajan, esim. seuraavan 30 minuutin basaalimäärä, tai
        * puolet tällä hetkellä tarvittavasta insuliinimäärästä, tai
        * asetuksissa määritetyn maxIOB-arvosi jäljellä oleva osuus.
      

2. **Matalat tilapäiset basaalitasot**  
  Matalia tilapäisiä basaalitasoja ('low temps') tai tilapäisiä basaalitasoja 0 U/h ('zero-temps') käytetään **SMB**:n kanssa enemmän. Tämä on tarkoituksellista turvallisuussyistä, eikä sillä ole haitallisia vaikutuksia, jos **profiili** on asetettu oikein. Pääkuvaajassa IOB-käyrä (keltainen ohut viiva) kertoo enemmän kuin tilapäisten basaalitasojen kulku.

3. **Un-Announced Meals** (ilmoittamattomat ateriat)  
  Lisälaskelmat glukoosiarvon kulun ennustamiseksi, esim. **UAM** (un-announced meals, ilmoittamattomat ateriat). Vaikka et syöttäisi hiilihydraatteja käsin, **UAM** voi automaattisesti tunnistaa aterioista, adrenaliinista tai muista tekijöistä johtuvan merkittävän glukoosiarvon nousun ja yrittää korjata sitä **SMB**:llä. Turvallisuuden vuoksi tämä toimii myös toisin päin: SMB voidaan lopettaa aiemmin, jos glukoosiarvo laskee odottamattoman nopeasti. Siksi UAM:n pitäisi aina olla käytössä SMB:n kanssa.

SMB ei päätä itse, että insuliinia tarvitaan – se perustuu samoihin yhdistettyihin verensokeriennusteisiin (eventual BG, zero-temp, COB, UAM), jotka kuvataan kohdassa [miten AAPS muuttaa ennusteet annostelupäätökseksi](#aaps-screens-how-predictions-become-a-dosing-decision). SMB ja nollabasaali ovat vain ne kaksi keinoa, joilla AAPS toteuttaa tämän päätöksen.

**Sinun on täytynyt aloittaa [tehtävä 9](#objectives-objective9), jotta voit käyttää SMB:tä.**

Katso myös tarkka tekninen kuvaus [OpenAPS:n oref1/SMB-dokumentaatiosta](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html#understanding-super-micro-bolus-smb) tai yhteisön kirjoittama selitys [Timin SMB-tiedoista](https://www.diabettech.com/artificial-pancreas/understanding-smb-and-oref1/).

OpenAPS SMB:n asetukset kuvataan alla.

(Open-APS-features-max-u-h-a-temp-basal-can-be-set-to)=

### Maksimibasaalitaso

Tämä turva-asetus määrittää suurimman tilapäisen basaalitason, jonka insuliinipumppu saa annostella. Sitä kutsutaan myös nimellä **max-basal**.

Arvo ilmoitetaan yksikköinä tunnissa (U/h). Tälle kannattaa asettaa järkevä arvo. Hyvä suositus tämän asetuksen arvoksi on:

**MAX-BASAL = SUURIN BASAALITASO x 4**

Jos esimerkiksi profiilisi suurin basaalitaso olisi 0,5 U/h, voisit kertoa sen 4:llä ja saada arvoksi 2 U/h.

**AAPS** rajoittaa tätä arvoa ehdottomalla rajalla ('hard limit') asetuksen [Asetukset > Turvallisuus > Potilaan ikä](#preferences-patient-type) mukaan. Ehdottomat rajat ovat seuraavat:

- Lapsi: 2
- Nuori: 5
- Aikuinen: 10
- Insuliiniresistentti aikuinen: 12
- Raskaus: 25

*Katso myös [ehdottomien rajojen yhteenveto](#Open-APS-features-overview-of-hard-coded-limits).*

(Open-APS-features-maximum-total-iob-openaps-cant-go-over)=

### Max IOB SMB:lle

Tämä arvo määrittää suurimman **aktiivisen insuliinin** määrän (basaali- ja bolus-IOB), jonka alapuolella **AAPS** pysyy closed loop -tilassa. Sitä kutsutaan myös nimellä **maxIOB**.

Jos nykyinen IOB (esim. ateriaboluksen jälkeen) on määritettyä arvoa suurempi, loop lopettaa insuliinin annostelun, kunnes IOB on taas rajan alapuolella.

Hyvä lähtökohta tämän asetuksen arvoksi on:

      maxIOB = keskimääräinen ateriabolus + 3x suurin basaalitaso
    

Ole varovainen ja kärsivällinen, kun säädät **max-IOB**-arvoa. Se on jokaisella erilainen ja voi riippua myös keskimääräisestä päivän kokonaisinsuliiniannoksesta (TDD).

**AAPS** rajoittaa tätä arvoa ehdottomalla rajalla ('hard limit') asetuksen [Asetukset > Turvallisuus > Potilaan ikä](#preferences-patient-type) mukaan. Ehdottomat rajat ovat seuraavat:

- Lapsi: 7
- Nuori: 13
- Aikuinen: 22
- Insuliiniresistentti aikuinen: 30
- Pregnant (raskaana oleva): 70

*Katso myös [ehdottomien rajojen yhteenveto](#Open-APS-features-overview-of-hard-coded-limits).*

Huomaa: kun käytät **SMB**:tä, **max-IOB** lasketaan eri tavalla kuin AMA:ssa. **AMA**:ssa maxIOB on basaali-**IOB**:n turvaraja, kun taas SMB-tilassa se sisältää myös bolus-IOB:n.

### Käytä dynaamista herkkyyttä

Tämä on [DynamicISF](../DailyLifeWithAaps/DynamicISF.md)-ominaisuus. Kun asetus on käytössä, uusia asetuksia tulee näkyviin. Asetukset selitetään [DynamicISF](#dyn-isf-preferences)-sivulla.

### Käytä Autosensia

Tämä on [Autosens](#Open-APS-features-autosens)-ominaisuus. Kun käytät DynamicISF:ää, Autosensia ei voi käyttää, koska ne ovat kaksi eri algoritmia, jotka muuttavat samaa muuttujaa (herkkyyttä).

Autosens tarkastelee verensokerin poikkeamia (positiivisia/negatiivisia/neutraaleja). Se yrittää päätellä näiden poikkeamien perusteella, kuinka herkkä tai resistentti olet insuliinille, ja säätää basaalitasoa ja ISF:ää niiden mukaan.

Kun asetus on käytössä, uusia asetuksia tulee näkyviin.

#### Herkkyys nostaa tavoitetta

Jos tämä asetus on käytössä, herkkyyden tunnistus (autosens) voi nostaa tavoitetta, kun se havaitsee herkkyyttä (alle 100 %). Tällöin tavoitettasi nostetaan havaitun herkkyyden prosenttiosuudella.

Jos tavoitetta muutetaan herkkyyden tunnistuksen vuoksi, se näkyy päänäkymässäsi vihreällä taustalla.

![Autosensin muuttama tavoite](../images/main/main_target_modified_by_autosens.png)

Tämä asetus on käytettävissä, kun joko ”Käytä dynaamista herkkyyttä” tai ”Käytä Autosensia” on käytössä.

#### Resistenssi laskee tavoitetta

Jos tämä asetus on käytössä, herkkyyden tunnistus (autosens) voi laskea tavoitetta, kun se havaitsee resistenssiä (yli 100 %). Tällöin tavoitettasi lasketaan havaitun resistenssin prosenttiosuudella.

Tämä asetus on käytettävissä, kun joko ”Käytä dynaamista herkkyyttä” tai ”Käytä Autosensia” on käytössä.

### Ota SMB käyttöön

Ota tämä käyttöön, jos haluat käyttää SMB-toimintoa. Jos asetus ei ole käytössä, **SMB**-boluksia ei anneta. Kun [tilanne](Scenes.md), joka määrittää SMB:n, on käynnissä, tilanne päättää, ja tämän asetuksen alla oleva huomautus kertoo siitä. Asetus on taas voimassa, kun tilanne päättyy.

Kun asetus on käytössä, uusia asetuksia tulee näkyviin.

(Open-APS-features-enable-smb-with-high-temp-targets)=

#### Ota SMB käyttöön korkealla tilapäisellä tavoitteella

Jos tämä asetus on käytössä, **SMB**-boluksia annetaan edelleen, vaikka käyttäjä olisi valinnut korkean **tilapäisen tavoitteen** (korkea tarkoittaa 100 mg/dL tai 5,6 mmol/L ja yli, riippumatta **profiilin** tavoitteesta). Ole varovainen, kun otat sen käyttöön: **SMB**-boluksista voi tulla liian aggressiivisia, jos asetuksiasi ei ole säädetty hyvin tai jos **profiilisi** vaihtelee usein (esimerkiksi lapsilla).

Kun tämä asetus ei ole käytössä, korkea **tilapäinen tavoite** poistaa **SMB**:t käytöstä. Jos tämä asetus ei esimerkiksi ole käytössä, **SMB**:t voi poistaa käytöstä asettamalla **tilapäisen tavoitteen**, joka on 100 mg/dL tai 5,6 mmol/L tai yli. Tämä asetus poistaa **SMB**:t käytöstä myös riippumatta siitä, mikä muu ehto yrittää ottaa SMB:n käyttöön – lukuun ottamatta matalaa **tilapäistä tavoitetta**, kuten **Ateria pian** (tai mitä tahansa **tilapäistä tavoitetta**, joka on 98 mg/dL tai 5,4 mmol/L tai alle), jolloin **SMB**-boluksia voidaan edelleen antaa **verensokerin** ohjaamiseksi kohti tavoitetta.

Tämä asetus ei yksinään ota **SMB**:tä käyttöön. Korkealla tilapäisellä tavoitteella **SMB**:tä annetaan vain, jos jokin muista alla olevista asetuksista (esimerkiksi **Ota SMB aina käyttöön** tai **Ota SMB käyttöön COB:n aikana**) myös sallii sen.

(Open-APS-features-enable-smb-always)=

#### Ota SMB aina käyttöön

Jos tämä asetus on käytössä, SMB on aina käytössä (riippumatta COB:stä, tilapäisistä tavoitteista tai boluksista). Jos tämä asetus on käytössä, alla olevilla muilla käyttöönottoasetuksilla ei ole vaikutusta. Jos **Ota SMB käyttöön korkealla tilapäisellä tavoitteella** ei kuitenkaan ole käytössä ja korkea tilapäinen tavoite on asetettu, SMB:t eivät ole käytössä.

Tämä asetus on käytettävissä vain, jos **AAPS** havaitsee, että käytät [luotettavaa verensokerilähdettä](#GettingStarted-TrustedBGSource), jossa on kehittynyt suodatus. FreeStyle Libre 1 -sensoria ei pidetä luotettavana lähteenä, koska sensorivian sattuessa se voi toistaa vanhoja verensokeriarvoja loputtomasti.

Kohinainen data voi saada **AAPS**:n luulemaan, että verensokeri nousee todella nopeasti, jolloin se annostelee tarpeettomia SMB-boluksia. Lisätietoa kohinasta ja tietojen tasoituksesta on [täällä](../CompatibleCgms/SmoothingBloodGlucoseData.md).

#### Ota SMB käyttöön COB:n aikana

Jos tämä asetus on käytössä, SMB on käytössä, kun COB on suurempi kuin 0.

Tämä asetus ei näy, jos ”Ota SMB aina käyttöön” on päällä.

#### Ota SMB käyttöön matalalla tilapäisellä tavoitteella

Jos tämä asetus on käytössä, SMB on käytössä, kun tilapäinen tavoite on asetettu (Ateria pian, Aktiivisuus, Hypo, Mukautettu). Jos tämä asetus on käytössä, mutta **Ota SMB käyttöön korkealla tilapäisellä tavoitteella** ei ole käytössä, SMB on käytössä matalalla tilapäisellä tavoitteella (98 mg/dL tai 5,4 mmol/L tai alle), mutta ei korkealla tilapäisellä tavoitteella.

Tämä asetus ei näy, jos ”Ota SMB aina käyttöön” on päällä.

#### Ota SMB käyttöön hiilihydraattien jälkeen

Jos asetus on käytössä, SMB on käytössä 6 h hiilihydraattien ilmoittamisen jälkeen, vaikka COB olisi jo 0.

Turvallisuussyistä tämä asetus on käytettävissä vain, jos **AAPS** havaitsee, että käytät luotettavaa verensokerilähdettä. Se ei näy, jos ”Ota SMB aina käyttöön” on päällä.

Tämä asetus on käytettävissä vain, jos **AAPS** havaitsee, että käytät [luotettavaa verensokerilähdettä,](#GettingStarted-TrustedBGSource) jossa on kehittynyt suodatus. FreeStyle Libre 1 -sensoria ei pidetä luotettavana lähteenä, koska sensorivian sattuessa se voi toistaa vanhoja verensokeriarvoja loputtomasti.

Kohinainen data voi saada **AAPS**:n luulemaan, että verensokeri nousee todella nopeasti, jolloin se annostelee tarpeettomia SMB-boluksia. Lisätietoa kohinasta ja tietojen tasoituksesta on [täällä](../CompatibleCgms/SmoothingBloodGlucoseData.md).  
Tämä asetus ei näy, jos ”Ota SMB aina käyttöön” on päällä.

#### SMB-väli

Tämä toiminto rajoittaa SMB-bolusten tiheyttä. Tämä arvo määrittää SMB-bolusten välisen vähimmäisajan. Huomaa, että loop suoritetaan aina, kun uusi glukoosiarvo saapuu (yleensä 5 minuutin välein). Vähennä 2 minuuttia, jotta loopilla on lisäaikaa suorittaa kierroksensa loppuun. Jos haluat esimerkiksi, että SMB annetaan joka loop-kierroksella, aseta arvoksi 3 minuuttia.

Oletusarvo: 3 min.

(Open-APS-features-max-minutes-of-basal-to-limit-smb-to)=

#### Basaalin enimmäisminuutit SMB:n rajoittamiseen

Tämä on tärkeä turva-asetus. Tämä arvo määrittää, kuinka paljon SMB:tä voidaan antaa tietyn ajan basaali-insuliinimäärän perusteella, kun COB kattaa sen.

Mitä suurempi arvo, sitä aggressiivisemmin SMB voi toimia. Aloita oletusarvosta 30 minuuttia. Kun sinulle on kertynyt kokemusta, suurenna arvoa 15 minuutin askelin ja seuraa vaikutuksia useiden aterioiden ajan.

Arvoa ei suositella asetettavaksi yli 90 minuutin, koska silloin algoritmi ei ehkä enää pysty hallitsemaan laskevaa verensokeria basaalilla 0 U/h ('zero-temp'). Aseta myös hälytykset, erityisesti jos testaat vielä uusia asetuksia. Ne varoittavat sinua hyvissä ajoin ennen hypoglykemiaa.

Oletusarvo: 30 min.

#### UAM: basaalin enimmäisminuutit SMB:n rajoittamiseen

Tällä asetuksella voit säätää SMB:n voimakkuutta UAM-tilanteessa, kun hiilihydraatteja ei enää ole jäljellä.

Oletusarvo: sama kuin **Basaalin enimmäisminuutit SMB:n rajoittamiseen**.

Tämä asetus näkyy vain, jos ”Ota SMB käyttöön” ja ”Ota UAM käyttöön” ovat päällä.

(enable-uam)=

### Ota UAM käyttöön

Kun tämä asetus on käytössä, SMB-algoritmi voi tunnistaa ilmoittamattomat ateriat. Tästä on apua, jos unohdat kertoa **AAPS**:lle hiilihydraateista tai arvioit ne väärin ja syötetty hiilihydraattimäärä on väärä, tai jos runsaasti rasvaa ja proteiinia sisältävän aterian vaikutus kestää odotettua pidempään. Ilman hiilihydraattimerkintääkin UAM voi tunnistaa hiilihydraateista, adrenaliinista tms. johtuvan nopean glukoosiarvon nousun ja yrittää korjata sitä SMB-boluksilla. Tämä toimii myös päinvastoin: jos glukoosiarvo laskee nopeasti, se voi lopettaa SMB-bolukset aiemmin.

**Siksi UAM:n pitäisi aina olla käytössä, kun käytät SMB:tä.**

(key-aaps-features-minimal-carbs-required-for-suggestion)=

### Hiilihydraattitarpeen raja

Hiilihydraattien vähimmäismäärä grammoina, jolla näytetään hiilihydraattiehdotuksen varoitus. Lisähiilihydraattien syömistä ehdotetaan, kun referenssialgoritmi havaitsee, että hiilihydraatteja tarvitaan. Tällöin saat ilmoituksen, jonka voit torkuttaa 5, 15 tai 30 minuutiksi.

Hiilihydraattitarpeen ilmoitukset voidaan haluttaessa lähettää Nightscoutiin. Silloin näytetään ja jaetaan tiedote (announcement).

Joka tapauksessa tarvittavat hiilihydraatit näytetään päänäkymän COB-osiossa.

![Tarvittavat hiilihydraatit päänäkymässä](../images/main/main_screen_carbs_required.png)

### Lisäasetukset

Täydellinen parametriluettelo (myös asetukset, joita ei käsitellä tässä) on [OpenAPS:n asetus- ja turva-asetusdokumentaatiossa](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Käytä aina lyhyttä keskimääräistä deltaa** Jos otat tämän käyttöön, **AAPS** käyttää verensokerin lyhyen ajan keskimääräistä muutosta (delta) viimeisten 15 minuutin ajalta, mikä on yleensä kolmen viimeisen arvon keskiarvo. Tämä auttaa **AAPS**:ää toimimaan vakaammin kohinaisten tietolähteiden, kuten xDripin ja Libren, kanssa.

**Päivän maksimibasaalin turvakerroin** Tämä on tärkeä turvaraja. Oletusarvo (jota tuskin tarvitsee muuttaa) on 3. Tämä tarkoittaa, että **AAPS** ei voi koskaan asettaa tilapäistä basaalitasoa, joka on yli 3x pumppuusi ja/tai profiiliisi ohjelmoitu suurin tuntikohtainen basaalitaso. Esimerkki: jos suurin basaalitasosi on 1,0 U/h ja ”Päivän maksimibasaalin turvakerroin” on 3, **AAPS** voi asettaa enintään 3,0 U/h:n tilapäisen basaalitason (= 3 x 1,0 U/h).

Oletusarvo: 3 (älä muuta, ellei sinun todella tarvitse ja tiedät, mitä teet)

**Nykyisen basaalin turvakerroin** Tämä on toinen tärkeä turvaraja. Oletusarvo (jota myöskään tuskin tarvitsee muuttaa) on 4. Tämä tarkoittaa, että **AAPS** ei voi koskaan asettaa tilapäistä basaalitasoa, joka on yli 4x pumppuusi ja/tai profiiliisi ohjelmoitu nykyinen tuntikohtainen basaalitaso.

Oletusarvo: 4 (älä muuta, ellei sinun todella tarvitse ja tiedät, mitä teet)

* * *

(Open-APS-features-auto-isf)=

## Auto ISF

**Auto ISF** on **kokeellinen** algoritmi kokeneille käyttäjille. Se perustuu OpenAPS SMB:hen ja lisää sääntöjä, jotka vahvistavat tai heikentävät insuliiniherkkyyttä (ISF) sen mukaan, miten glukoosiarvosi käyttäytyy.

Se on kehitysvaiheen ominaisuus: sen voi ottaa käyttöön vain [dev-versiossa](../AdvancedOptions/DevBranch.md), jossa **Engineering-tila** on käytössä. Tavallisessa julkaisuversiossa se on pakotetusti pois käytöstä, eikä sitä siksi näytetä kohdassa **Kokoonpano → APS**. [Tehtävien](../SettingUpAaps/CompletingTheObjectives.md) suorittaminen ei avaa sitä käyttöön.

Kun olet valinnut sen, sen **Asetukset**-kohdassa ovat OpenAPS SMB:n asetukset sekä **AutoISF-asetukset** -ryhmä:

- **Ota AutoISF käyttöön**: ottaa ISF:n säädöt käyttöön. Ilman sitä algoritmi toimii kuten OpenAPS SMB.
- **AutoISF min** ja **AutoISF max**: kuinka heikoksi ja kuinka vahvaksi ISF saa muuttua, samaan tapaan kuin Autosensin rajat. Oletusarvolla 1,0 vaikutus on pois käytöstä.
- **Painokertoimet**: kukin painokerroin ohjaa yhtä sääntöä, ja oletusarvo 0,0 poistaa säännön käytöstä. 
  - kun glukoosiarvon nousu **kiihtyy**, ISF:ää vahvistetaan (enemmän insuliinia);
  - kun glukoosiarvon muutos **hidastuu**, ISF:ää heikennetään (vähemmän insuliinia);
  - kun glukoosiarvo on **tavoitteen alapuolella**, ISF:ää heikennetään;
  - kun glukoosiarvo on **tavoitteen yläpuolella**, ISF:ää vahvistetaan;
  - **aterianjälkeinen** (post-prandial) painokerroin ja **kesto**painokerroin vaikuttavat aterioiden jälkeen ja silloin, kun glukoosiarvo pysyy pitkään korkeana.
- **SMB-annostelusuhde** (minimi, maksimi ja verensokerialue): kuinka suuri osa tarvittavasta insuliinista voidaan annostella SMB:nä.
- **SMB:n enimmäisalueen laajennus**: millä kertoimella SMB:n tavallisen kokorajan ([max minutes of basal](#Open-APS-features-max-minutes-of-basal-to-limit-smb-to), oletuksena 30 minuuttia) saa ylittää. Oletusarvo 1 ei muuta mitään; enintään 5 on mahdollinen. Suurenna tätä kokeellista arvoa hitaasti ja varovasti.
- **IOB-rajan prosenttiosuus**: max IOB:n prosenttiosuus, jonka ylittyessä SMB:t poistetaan käytöstä.

    {admonition} Vain kokeneille käyttäjille
    :class: danger
    Oletusarvoillaan Auto ISF ei muuta mitään. Jokainen arvo, jota nostat, tekee **AAPS**:stä aggressiivisemman. Muuta yhtä arvoa kerrallaan, pienin askelin, ja seuraa tulosta useiden päivien ajan. Ole erittäin varovainen, jos **AutoISF max** on yli 2,5.

(Open-APS-features-advanced-meal-assist-ama)=

## Advanced Meal Assist (AMA)

AMA (lyhenne sanoista ”advanced meal assist”) on OpenAPS-ominaisuus vuodelta 2017 (oref0). OpenAPS Advanced Meal Assist (AMA) antaa järjestelmän nostaa tilapäistä basaalia nopeammin ateriaboluksen jälkeen, jos syötät hiilihydraatit luotettavasti.

Lisätietoa on [OpenAPS-dokumentaatiossa](https://newer-docs.readthedocs.io/en/latest/docs/walkthrough/phase-4/advanced-features.html#advanced-meal-assist-or-ama).

### Maksimibasaalitaso (OpenAPS:n ”max-basal”)

Tämä turva-asetus estää **AAPS**:ää koskaan antamasta vaarallisen korkeaa basaalitasoa ja rajoittaa tilapäisen basaalitason arvoon x U/h. Tälle kannattaa asettaa järkevä arvo. Hyvä suositus on ottaa profiilisi suurin basaalitaso ja kertoa se 4:llä, vähintään kuitenkin 3:lla. Jos esimerkiksi profiilisi suurin basaalitaso on 1,0 U/h, voit kertoa sen 4:llä, jolloin saat arvon 4 U/h, ja asettaa turva-asetukseksi 4.

Et voi valita mitä tahansa arvoa: turvallisuussyistä on olemassa ehdoton raja ('hard limit'), joka riippuu potilaan iästä. maxIOB:n ehdoton raja on AMA:ssa matalampi kuin SMB:ssä. Lapsilla arvo on pienin ja insuliiniresistenteillä aikuisilla suurin.

**AAPS**:n kiinteät parametrit ovat:

- Lapsi: 2
- Nuori: 5
- Aikuinen: 10
- Insuliiniresistentti aikuinen: 12
- Raskaus: 25

*Katso myös [ehdottomien rajojen yhteenveto](#Open-APS-features-overview-of-hard-coded-limits).*

### Max IOB AMA:lle

Tämä parametri rajoittaa suurimman basaali-IOB:n, jolla **AAPS** vielä toimii. Jos IOB on suurempi, se lopettaa ylimääräisen basaali-insuliinin annostelun, kunnes basaali-IOB on rajan alapuolella.

Oletusarvo on 2, mutta nosta tätä parametria hitaasti, jotta näet, kuinka paljon se vaikuttaa sinuun ja mikä arvo sopii parhaiten. Se on jokaisella erilainen ja riippuu myös keskimääräisestä päivän kokonaisinsuliiniannoksesta (TDD). Turvallisuussyistä on olemassa raja, joka riippuu potilaan iästä. maxIOB:n ehdoton raja on AMA:ssa matalampi kuin SMB:ssä.

- Lapsi: 3
- Nuori: 5
- Aikuinen: 7
- Insuliiniresistentti aikuinen: 12
- Raskaus: 25

*Katso myös [ehdottomien rajojen yhteenveto](#Open-APS-features-overview-of-hard-coded-limits).*

### Käytä Autosensia (AMA)

Tässä voit valita, haluatko käyttää [herkkyyden tunnistusta](../DailyLifeWithAaps/SensitivityDetectionAndCob.md) (autosens) vai et.

### Autosens säätää tavoitteita

Jos tämä asetus on käytössä, autosens voi säätää myös tavoitteita (basaalin ja ISF:n lisäksi). Näin **AAPS** voi toimia ”aggressiivisemmin” tai ei. Tämän avulla varsinainen tavoite saatetaan saavuttaa nopeammin.

### Lisäasetukset

- Yleensä sinun ei tarvitse muuttaa tämän valintaikkunan asetuksia!
- Jos haluat kuitenkin muuttaa niitä, varmista, että ymmärrät mitä teet – katso täydellinen parametriluettelo [OpenAPS:n asetus- ja turva-asetusdokumentaatiosta](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html).

**Käytä aina lyhyttä keskimääräistä deltaa** Jos otat tämän käyttöön, **AAPS** käyttää verensokerin lyhyen ajan keskimääräistä muutosta (delta) viimeisten 15 minuutin ajalta, mikä on yleensä kolmen viimeisen arvon keskiarvo. Tämä auttaa **AAPS**:ää toimimaan vakaammin kohinaisten tietolähteiden, kuten xDripin ja Libren, kanssa.

**Päivän maksimibasaalin turvakerroin** Tämä on tärkeä turvaraja. Oletusarvo (jota tuskin tarvitsee muuttaa) on 3. Tämä tarkoittaa, että **AAPS** ei voi koskaan asettaa tilapäistä basaalitasoa, joka on yli 3x pumppuusi ohjelmoitu suurin tuntikohtainen basaalitaso. Esimerkki: jos suurin basaalitasosi on 1,0 U/h ja ”Päivän maksimibasaalin turvakerroin” on 3, **AAPS** voi asettaa enintään 3,0 U/h:n tilapäisen basaalitason (= 3 x 1,0 U/h).

Oletusarvo: 3 (älä muuta, ellei sinun todella tarvitse ja tiedät, mitä teet)

**Nykyisen basaalin turvakerroin** Tämä on toinen tärkeä turvaraja. Oletusarvo (jota myöskään tuskin tarvitsee muuttaa) on 4. Tämä tarkoittaa, että **AAPS** ei voi koskaan asettaa tilapäistä basaalitasoa, joka on yli 4x pumppuusi ohjelmoitu nykyinen tuntikohtainen basaalitaso.

Oletusarvo: 4 (älä muuta, ellei sinun todella tarvitse ja tiedät, mitä teet)

**Boluksen torkun DIA-jakaja** ”Bolus snooze” -toiminto vaikuttaa ateriaboluksen jälkeen. **AAPS** ei aseta matalia tilapäisiä basaalitasoja aterian jälkeen ajanjaksona, joka on DIA jaettuna ”bolus snooze” -parametrilla. Oletusarvo on 2. Eli kun DIA on 5h, ”bolus snooze” kestää 5h : 2 = 2,5h.

Oletusarvo: 2

* * *

(Open-APS-features-overview-of-hard-coded-limits)=

## Ehdottomien rajojen yhteenveto

|            | Lapsi | Nuori | Aikuinen | Insuliiniresistentti aikuinen | Raskaus |
| ---------- | ----- | ----- | -------- | ----------------------------- | ------- |
| MAXBOLUS   | 5     | 10    | 17       | 25                            | 60      |
| MINDIA     | 5     | 5     | 5        | 5                             | 5       |
| MAXDIA     | 9     | 9     | 9        | 9                             | 10      |
| MINIC      | 2     | 2     | 2        | 2                             | 0,3     |
| MAXIC      | 100   | 100   | 100      | 100                           | 100     |
| MAXIOB_AMA | 3     | 5     | 7        | 12                            | 25      |
| MAXIOB_SMB | 7     | 13    | 22       | 30                            | 70      |
| MAXBASAL   | 2     | 5     | 10       | 12                            | 25      |