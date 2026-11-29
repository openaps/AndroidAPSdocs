# Full Closed Loop

```{contents} In this page
:backlinks: entry
:depth: 2
```

Full closed loop -käytön (**FCL**, täysin itsesäätelevä järjestelmä) suurin vetovoima on, että se voi jäljitellä keinohaimaa ja helpottaa päivittäistä hoitoa ilman, että aterioille tarvitsee ottaa bolusta.

Vaikka **hybrid closed loop** ('HCL', osittain itsesäätelevä insuliinipumppujärjestelmä) perustuu algoritmiin, käyttäjän on silti annettava bolukset itse ennen aterioita. Tämän vuoksi loop voi pysäyttää annostelun tilapäisesti (tilapäinen nollabasaali) estääkseen insuliinin yliannostelun.

**FCL**-käytössä aterian kokoon perustuvia boluksia ei enää tarvita: jätä se algoritmin hoidettavaksi!  **AAPS** pystyy hoitamaan ateriat ilman, että käyttäjä ottaa bolusta tai syöttää hiilihydraatteja, tilassa nimeltä ‘un-announced meals’ (ilmoittamattomat ateriat) **(‘UAM’)**. **UAM** auttaa **AAPS**:ää sietämään virheellisiä hiilihydraattimerkintöjä paremmin, koska se toimii aggressiivisemmin.

## Mitä on odotettavissa?

On julkaistu monia tutkimuksia hyvistä tuloksista, joita **FCL**:llä voidaan saavuttaa. Lisää luettavaa:

1) ![NationalLibraryOfMedicine](../images/Logo_of_U.S._National_Library_of_Medicine.png) ![PubMed](../images/US-NLM-PubMed-Logo.png) National Library of Medicine, PubMed [First Use of Open-Source Automated Insulin Delivery AndroidAPS in Full Closed-Loop Scenario: Pancreas4ALL Randomized Pilot Study](https://pubmed.ncbi.nlm.nih.gov/36826996/);

2) ![NationalLibraryOfMedicine](../images/Logo_of_U.S._National_Library_of_Medicine.png) ClinicalTrials.gov National Library of Medicine, Clinical Trial [Feasibility and Safety Study of the Automated Insulin Delivery Closed Loop System Pancreas4ALL (ASAP)](https://www.clinicaltrials.gov/study/NCT04835350?term=Feasibility%20and%20Safety%20Study%20of%20the%20Automated%20Insulin%20Delivery%20Closed%20Loop%20System%20Pancreas4ALL%20(ASAP)&rank=1)

Onnistunut **FCL** edellyttää, että käyttäjä:

- tarkistaa, täyttyvätkö **FCL**:n edellytykset;
- määrittää omiin päivittäisiin hoitotarpeisiinsa sopivat **automaatiot**; ja
- hienosäätää **AAPS**:n asetuksia (erityisesti **automaatioita**).


## Yleisiä näkökohtia: miksi siirtyä (tai olla siirtymättä) HCL:stä FCL:ään

**FCL** ei sovi kaikille:

- Jotkut **FCL**:n käyttäjät saavuttavat noin 90 %:n TIR:n (70–180) ja alle 6 %:n HbA1c:n, mutta toiset haluavat tiukemman hoitotasapainon. Erityisesti yli 140 mg/dL:n arvojen minimointi nopeita hiilihydraatteja sisältävällä ruokavaliolla vaatii luultavasti boluksen ottamista etukäteen ennen ateriaa.
- **AAPS**:n hienosäätö voi olla haastavaa. Se ei sovi käyttäjille, jotka kokevat AAPS:n ylivoimaiseksi.  Sinun on varattava muutama viikko **FCL**:n säätämiseen ja hienosäätöön. Ajan käyttäminen tähän voi tuottaa parempia tuloksia ja paremman **verensokerin** hallinnan.
- Aterioiden hoito voi helpottua, mutta liikunta voi silti olla haastavaa **FCL**-käytössä. Useimmat meistä haluavat rajoittaa liikunnan aikaisia välipaloja painonhallinnan vuoksi.
- Lasten **FCL**:n toteuttamisessa on edelleen vaikeuksia (käsitellään alempana).


## Hyvin säädetty hybrid closed loop

On suositeltavaa saada ensin aikaan hyvin säädetty **HCL**, ennen kuin harkitset siirtymistä **FCL**:ään.  Onnistunut **FCL** edellyttää käyttäjän asetusten hyvin henkilökohtaista hienosäätöä, jotta **AAPS** voi antaa insuliinia tavalla, joka jäljittelee tarkasti SINUN toimivaa hybrid closed loop -käyttöäsi.

**FCL** edellyttää, että käyttäjä määrittää ja hienosäätää **automaatiot**. Käyttäjän on kuitenkin ymmärrettävä omat insuliinitarpeensa varmasti ennen kuin hän aloittaa **FCL**:n. Virheet voivat peittyä vastakkaisilla virheillä. Tämä voi tehdä **FCL**-järjestelmästä epävakaan, ja sitä on myöhemmin vaikea korjata. Voit odottaa saavuttavasi FCL:llä suunnilleen saman %TIR-arvon kuin nykyisellä **HCL**:lläsi.

**FCL on käyttäjän itse rakentama (DIY) automaatioiden kokonaisuus, jonka käyttäjä määrittää analysoimalla tietojaan sekä onnistuneesta HCL-käytöstään että FCL:n alkuvaiheen kokemuksista asetuksia hienosäätäessään.**

## Nopea insuliini (Lyumjev, Fiasp)

**FCL** vaatii nopeaa insuliinia.  Näin **FCL** pystyy aterian aiheuttaman **verensokerin** nousun alussa pitämään **verensokerin** tavoitealueella (yleisen määritelmän mukaan alle 180 mg/dL (10 mmol/L)).

Mallinnustutkimus (lisätietoja: LINK FullLoop V2/March2023; siellä osio 2.2) voi osoittaa määrällisesti, että *nopeammat insuliinit*

Lähde:

![IEEEControlSystemsMagazine](../images/IEEE_Control_Systems_Society_Logo_RGB.jpg) ![ResearchGate](../images/researchgate-logo-white.svg)



IEEE Control Systems Magazine, ResearchGate [The Artificial Pancreas and Meal Control: An Overview of Postprandial Glucose Regulation in Type 1 Diabetes](https://www.researchgate.net/publication/322866519_The_Artificial_Pancreas_and_Meal_Control_An_Overview_of_Postprandial_Glucose_Regulation_in_Type_1_Diabetes);

- johtavat merkittävästi matalampiin **verensokeri**huippuihin kuin hitaammat insuliinit;
- sietävät muutaman minuutin viiveen ensimmäisessä ateriaboluksessa ilman kohtuuttoman korkeita huippuja; ja
- pienentävät eri hiilihydraattimäärien (aterioiden koon) vaikutusta **verensokeri**huippuun.

**FCL** tuskin toimii tehokkaasti muilla insuliineilla kuin Lyumjevilla tai Fiaspilla, ellei käyttäjä noudata hyvin maltillista tai vähähiilihydraattista ruokavaliota.

Fiasp tai Lyumjev voi kuitenkin aiheuttaa toistuvia pumpun tukoksia, vaikka esimerkiksi neulan pituus olisi optimoitu. On tärkeää seurata kanyylin tai podin käyttöaikaa. Monien käyttäjien kokemuksen mukaan insuliinin teho säilyy noin 48 tuntia, minkä jälkeen kanyyli tai podi alkaa pettää.

## Edellytykset

**Verensokeri**arvot ja vakaa Bluetooth-yhteys ovat välttämättömiä, jotta **AAPS** toimii parhaalla tavalla menettämättä arvokasta aikaa. **FCL** vaatii teknisesti vakaan järjestelmän ympäri vuorokauden (24/7):

- **CGM:si toimivuus**. CGM:si ei saa tuottaa hyppiviä **verensokeri**arvoja, jotka **FCL** voisi tulkita väärin merkiksi alkavasta ateriasta. Samoin **CGM**:n kalibroinnit voivat aiheuttaa hyppiviä tuloksia.
- miten ja missä **CGM**-tietojen tasoitus tehdään, ja mitä se voi tarkoittaa hienosäädöllesi. Erityisesti se, miten delta määritellään ja miten AAPS tunnistaa sen merkiksi alkavasta ateriasta.
- pumpun ja CGM:n Bluetooth-yhteyden vakaus;
- pumpun tukosten välttäminen (tai ainakin niiden varhainen tunnistaminen);
- tiedonkulku ja puhelimesi käyttämät sovellukset sekä erot sensorin eri käyttöpäivien välillä;
- kaikkien **AAPS**:n osien pitäminen hyvin ladattuina ja varaosien pitäminen lähellä; ja
- kanyylin (tai podin) vaihtaminen aina riittävän ajoissa tukosriskin pienentämiseksi;

Yllä olevat asiat vaihtelevat **AAPS**-järjestelmäsi osien ja elämäntapasi mukaan.

## Aterioihin liittyvät rajoitukset

- **FCL**:n käyttöönotto voi olla helpompaa ihmisille, joiden ruokavalio ei sisällä ruoka-aineita, jotka nostavat **verensokeria** nopeasti ja paljon, ja joiden ateriarytmi ei vaihtele rajusti päivästä toiseen. Tämä ei välttämättä tarkoita vähähiilihydraattista ruokavaliota.

- Rasva- tai proteiinipitoinen ruokavalio tai hidas ruoansulatus/gastropareesi tekevät asiat **FCL**:lle pikemminkin helpommiksi kuin vaikeammiksi, koska myöhäiset hiilihydraatit kattavat hyvin huippuhetken ympärillä tarvitun boluksen väistämättömän myöhäisen vaikutuksen ”hännän”.

### Glykeeminen indeksi ja vaikutus verensokeriin

Haaste **UAM**-tilalle kasvaa sitä mukaa, mitä suurempi ’vaikutus verensokeriin’ (’Effect on Blood Glucose’, ’EBG’) on

- Aloita maltillisesti/matalalta ja hienosäädä **profiilisi** asetukset. Vasta sen jälkeen ”testaa” aterioita, joiden **EBG** on korkea.
- Harkitse < 50 %:n alkubolusta, jos syöt ruokaa, jonka **EBG** on hyvin korkea.

1) **Ei EBG:tä**: esim. tuore liha, kala, kananmunat, pekoni, öljyt, juusto. 2) **Matala EBG**: esim. tuoreet vihannekset ja marjat, sienet, pähkinät, maito, jogurtti, raejuusto. 3) **Kohtalainen EBG**: esim. täysjyväleipä/-nuudelit, perunat, villiriisi, kaura, kuivatut hedelmät. 4) **Korkea EBG**: esim. vehnäleivät, patonki, paahtoleipä, vohvelit, keksit, perunamuusi, nuudelit, riisi. 5) **Hyvin korkea EBG**: esim. sokeri, makeat juomat, hedelmämehut, maissihiutaleet, karkit, makeiset, perunalastut, suolaiset pretzel-tikut.

![Glykeeminen indeksi ja vaikutus verensokeriin](../images/fullClosedLoop01.png)

**FCL**:lle vaikeimpia aterioita ovat ne, jotka koostuvat pelkästään ruoka-aineista, joiden **EBG** on hyvin korkea tai korkea (ks. punainen kuvassa): **verensokeri** ei ainoastaan nouse nopeasti, vaan aterian rasva-, proteiini- ja kuituosuus on myös pieni, eikä se tasapainota insuliinin vaikutuksen väistämätöntä ”häntää”, joka seuraa yrityksistä hillitä korkeaa glukoosia jo aiemmin.

Nopeasti imeytyviä hiilihydraatteja sisältävien välipalojen ja makeiden juomien epäsäännöllinen nauttiminen on **FCL**:lle ongelmallista.


## Valmistautuminen liikuntaan/urheiluun

Kun liikut tai olet aktiivinen, pumppua tai hybrid closed loopia käytettäessä on suositeltavaa, että käyttäjä vähentää **IOB**:tä ennen liikuntaa.

**FCL**:ssä algoritmi on säädetty tunnistamaan **UAM**-tilanteet ja annostelemaan insuliinia automaattisesti **verensokerin** nousujen torjumiseksi.  Korkea **tilapäinen tavoite** ja pienempi **profiilin prosenttiosuus** (voimassa jo aterian alun tienoilla) on asetettava hyvissä ajoin ennen liikuntaa.

Epätavalliset tai epäsäännölliset liikuntamäärät tuottavat **FCL**:lle vaikeuksia. Liikunta vaatii ennakkosuunnittelua (erityisesti, jos haluat vähentää liikunnan aikaisten matalien verensokerien vuoksi tarvittavia ”pelastushiilihydraatteja”/välipaloja). Aktiivisen päivän jälkeen on suositeltavaa asettaa yöksi pienempi **profiilin prosenttiosuus**, kun ilta-ateria on kokonaan sulanut: aseta **automaatioissa** korotettu (>100 mg/dL) **verensokeri**tavoite ja kytke **AAPS**:n **Asetukset**-kohdasta pois **Ota SMB käyttöön korkealla tilapäisellä tavoitteella**.

## Lasten haasteet

**FCL** voi tuoda lapsille lisähaasteita, kuten:

- Lyumjev tai Fiasp ei ehkä ole saatavilla tai sitä ei siedetä hyvin.
- Tuntikohtainen basaalitaso voi olla hyvin matala, mikä on huono pohja suurille **SMB**:ille.
- Ruokavalio voi sisältää paljon makeaa. Pienen kehon tyypillisesti pienen veritilavuuden vuoksi taipumus hyvin korkeisiin **verensokeri**piikkeihin on voimakas.
- Kasvuhormonit ja insuliiniherkkyyden huomattavat muutokset vaikeuttavat **FCL**:n pitämistä tarkasti säädettynä.


## Tehostettujen SMB:iden käyttöönotto: turvallisuus

**HCL**:ssä on turvarajoituksia sille, kuinka suuria boluksia loop voi antaa automaattisesti.

**FCL**:n käyttäjien ei enää tarvitse ottaa isoa bolusta aterian alussa. Tämän vuoksi **SMB**:iden kokorajoituksia on laajennettava, jotta loop pystyy antamaan riittävän suuria **SMB**:itä.

Jos käytät **AAPS**:n Master-versiota, on suositeltavaa, että **AAPS**:n **Asetukset**-kohdassa sallitaan suurin mahdollinen **SMB**-koko, jonka **FCL** voi antaa (maxUAMSMBBasalMinutes=120, eli kyseisen vuorokaudenajan 2 tunnin basaalimäärä).

Jos basaalitasosi on hyvin matala, siitä johdetut **SMB**-rajat voivat olla liian matalia aterianjälkeisten **verensokerin** nousujen riittävään hallintaan. Yksi mahdollinen ratkaisu on välttää ruokavaliota, joka aiheuttaa voimakkaita **verensokeri**piikkejä. [Auto ISF](#Open-APS-features-auto-isf) -algoritmissa (saatavilla vain dev-versiossa, jossa engineering mode on käytössä) on **SMB:n enimmäisalueen laajennus** -asetus, joka laajentaa vakiomaksimia (2 tunnin basaalimäärä) kertoimella >1, ja sen avulla voit nostaa **SMB-annostelusuhde** -asetuksen oletusarvoa 50 %.

**Seuraa ohjeita, jotta AAPS voi jäljitellä bolustamistasi muutaman SMB:n avulla**.

Tarkista ajoittain **APS**-lisäosan näkymästä (**Kokoonpano → APS → Avaa lisäosa**), sallitaanko **SMB**:iesi olla riittävän suuria, jotta ne antavat aterian alun tienoilla tarvittavan insuliinin.

Muuten hienosäätöponnistelusi menevät joskus hukkaan!


```{admonition} Boosting **ISF** can become dangerous
:class: danger

Seuraa ja analysoi huolellisesti **SMB**-kokoja pian aterian alettua. Säädä vaiheittain, äläkä muuta kerralla useampaa kuin 1 tai 2 parametria.

**AAPS**:n asetusten on oltava riittävän hyvin määritetyt, jotta ne selviävät sinun (!) aterioidesi vaihtelusta.
```

## Aterioiden tunnistus / tehostusautomaatiot

Onnistuneessa **FCL**:ssä **ISF** on tärkein säädettävä parametri. Kun käytät **AAPS**:n Master-versiota + **automaatioita**, **> 100 %:n profiilin muutos on käynnistettävä automaattisesti, kun ateria tunnistetaan** (glukoosideltojen perusteella), ja sen on annettava tehostettu **ISF**.

**AAPS**:n Master-versio sallii **HCL**-tilassa enintään 130 %:n tilapäisen **profiilin**. **ISF**:n tehostaminen tehdään 3 vaiheessa:

- Vaihe 1 – tarkista tämän ateria-ajan tunnille **profiilissa** määritetty **ISF** ja katso, ehdottaako esim. Autosens muutosta, joka ottaa huomioon kehon nykyisen (viime tuntien) insuliiniherkkyyden.
- Vaihe 2 – käytä kerrointa (1/Profile%, kuten **automaatiossa** asetettu) **ISF**:n tehostamiseen.
- Vaihe 3 – tarkista, että ehdotettu **ISF** pysyy asetettujen turvarajojen sisällä.

### FCL:n automaatiomallit

Yläosassa on valintaruudut. Sinulla on seuraavat vaihtoehdot:

- **Automaatio**luettelossasi voit poistaa valintamerkin (kunkin kentän vasemmalla puolella) => Tämä poistaa kyseisen **automaation** käytöstä. Voit tehdä näin esimerkiksi kaikille aamiaiseen liittyville **FCL**-**automaatioille**, jolloin aamiaisella käytetään **HCL**:ää.

- Jokaiselle **automaatio**säännölle voit valita ruudun ”Käyttäjän toiminto” => tällöin määritettyjä toimintoja ei suoriteta automaattisesti, kun ehdot täyttyvät. Sen sijaan **AAPS**:n päänäkymä ilmoittaa sinulle aina, kun **FCL** antaisi automaattisesti **SMB**:n. Voit silloin vastata ”kyllä” tai ”ei”. Tämä on erittäin hyödyllistä hienosäätövaiheessa.

Tästä ominaisuudesta voi olla hyötyä tietyissä tilanteissa, kuten ”foot to floor” -ilmiössä, jossa **verensokeri** nousee äkillisesti aamulla ylös noustessa, mutta käyttäjä haluaa estää täysin automaattisen ”aamiainen alkoi” -reaktion.

Alla oleva osio neuvoo, miten **automaatioiden** ehtoja yhdistellään ja miten toimitaan tilanteissa, joissa **AAPS**:n pitäisi lisätä (tai vähentää) insuliinin annostelua. Koska **ISF**:ää ei voi säätää suoraan, **profiilin prosenttiosuuden** nostaminen yli 100 %:n ajaa meidän tarkoituksessamme saman asian.

### Automaattiset suuret SMB:t verensokerin noustessa

Onnistuneen **FCL**:n avain: **kun verensokeri alkaa nousta aterian vuoksi, loopin on annettava hyvin suuria automaattisia SMB:itä mahdollisimman nopeasti**, jotta tarvittava **IOB** ”saadaan kiinni” (vertaa tyypilliseen bolukseesi vastaavalla aterialla **HCL**:ssä!)

Tätä varten **HCL**-tietojasi on analysoitava, jotta voidaan päätellä, mitkä **deltat** eivät ehkä liity ateriaan ja mitkä saattavat liittyä.

- Koska voit määrittää **automaation** ennalta määritettyyn aikaikkunaan, sinun tarvitsee analysoida vain sitä.
- Jos syöt hyvin erilaisia aterioita (esim. melko hiilihydraattipitoinen aamiainen mutta vähähiilihydraattinen lounas), voit tehdä kumpaakin aikaväliä varten erilaiset **automaatiot** (tai automaatioryhmät).
- Jätä yöt pois, jos näet satunnaisia hyppäyksiä, jotka johtuvat compression low -lukemista (sensorin puristumisesta johtuvista virheellisistä matalista lukemista)
- Yleensä pelkkä viimeisten 5 minuutin delta riittää.
- Voit kuitenkin käyttää myös jotakin keskiarvodeltoista. Vertaamalla deltoja **automaatioidesi** ehdoissa voit jopa määrittää eri aggressiivisuuden toimintoja sen mukaan, nouseeko **verensokeri** kiihtyvästi vai ei.

> ( delta – short avg delta )>n   on lauseke, jota voi käyttää kiihtyvyyden tunnistamiseen, jotta ensimmäinen **SMB** käynnistyy heti, kun **verensokerin** nousun ensimmäinen merkki näkyy. -                                                                             
> Huomio: ei voi käyttää, jos **CGM**-arvot ovat huonolaatuisia tai voimakkaasti tasoitettuja!

Katkonaista dataa tuottava **CGM** asettaa käyttäjän huonoon asemaan, koska varmuuden vuoksi sinun on ”pelattava varman päälle” määritellessäsi, mikä delta on varmasti merkki alkaneesta ateriasta. Tämä tarkoittaa:

- **FCL** menettää lisää aikaa, mikä johtaa korkeampiin **verensokeri**huippuihin ja matalampaan %**TIR**-arvoon;
- et voi käyttää aikaisempaa tai pienempää deltaa, joka voisi ilman ateriaakin käynnistää ne **SMB**:t, joiden on tarkoitus korvata käyttäjän bolus **FCL**:ssä.

Lisäksi aterian jälkeisille ensimmäisille nousuille on tyypillistä, että **iob on matala**. Tätä silmällä pitäen päivällisen automaatio (#1) voisi näyttää tältä:

![Automaatio #1: delta 8 tai enemmän ja IOB alle 4 illalla käynnistää 130 %:n profiilin 12 minuutiksi](../images/fullClosedLoop02.png)

Automaatio #1

Jos ehdot täyttyvät, **AAPS** antaa seuraavien 12 minuutin aikana 1 tai 2 **SMB**:tä käyttäen tehostettua **ISF**:ää, joka perustuu asetettuun korotettuun **profiilin prosenttiosuuteen** (esimerkissä insulinReq-arvon 30 %:n tehostus). Niin kauan kuin nämä ehdot täyttyvät, **automaatio**sääntö jatkuu aina 12 minuuttia lisää. Vähähiilihydraattisen aterian jälkeen **verensokeri** voi nousta hitaammin. Sitä täydentäisi hyvin toinen automaatio (#2), joka käynnistyy pienemmällä deltalla ja antaa heikomman insuliinitehostuksen.

![Automaatio #2: delta 5 tai enemmän ja IOB alle 5,5 käynnistää 115 %:n profiilin 12 minuutiksi](../images/fullClosedLoop03.png)

Sama **automaatio** käynnistyy luultavasti myös hiilihydraattipitoisemmilla aterioilla, kun automaatiossa #1 määritetty jyrkkä nousu on ohi.

Sinun on ”porrastettava” nämä kaksi (+ ehkä kolmas) **automaatiota** sopimaan siihen, mitä näet aterioissasi (niiden vaihtelussa) => Sopivien hyppykokojen, **iob**-ehtojen ja tehostusten asettaminen on toistuva hienosäätöprosessi.  Jos lisäät ehtoihin sopivat aikavälit, voit myös helposti tehdä eri automaatiot päivän eri ateria-ajoille (aamiainen, lounas, päivällinen).

Huomaa, että jo nousuvaiheessa (!) **iob**:n ”ylivuoto” on estettävä, jotta **insuliinin** myöhäiset vaikutukset (”**häntä**” 3–5 tunnin kohdalla) eivät ylitä loopin jarrutuskykyä nollabasaalin avulla (”zero-temping”, basaalin ”poistaminen” hypoglykemiariskin pienentämiseksi).

Suurten aterioiden yhteydessä tulee **joskus toinen nousu**. Siihen mennessä myös iob on yleensä hieman laskenut, ja aggressiivisemmat automaatiot tulevat taas voimaan. (Tarkista, ettei automaation #2 iob-ehto ole asetettu niin matalaksi, että tämä estyy).

Pian muutaman ensimmäisen **SMB**:n jälkeen tulee **tasapainovaihe**, jossa maltillisen insuliinin annostelun pitäisi kattaa lisää imeytyvät hiilihydraatit. (Paitsi vähähiilihydraattisilla aterioilla, joissa loop saattaa nähdä liian heikon **verensokerin** nousun ja siirtyä jo nyt suoraan nollabasaaliin).

**AAPS**:n päänäkymä (jossa näet **UAM**-full loop -käytössä cob=0) voi tässä vaiheessa pyytää lisää hiilihydraatteja. **UAM**-tilassa se tarkoittaa yksinkertaisesti, että voit tehdä hyvin karkean uskottavuustarkistuksen: Onko kehossasi todennäköisesti noin paljon hiilihydraatteja imeytymättä noin tunti sitten syömästäsi ateriasta (josta et antanut loopillesi mitään tietoa)?


### iob-kynnys

Usein **automaatiot** #1 ja/tai #2 nostavat iob:n tasolle, joka tyypillisesti riittää **sinun** aterioillesi. Henkilökohtaista hienosäätöä varten katso **HCL**-tiedoistasi, mitkä ovat suurimmat iob-arvot hyvin hoidetuilla aterioilla (usein: ateriabolus) ja minkä suuruuden yläpuolella lopussa on tullut hypoglykemia (tai lisähiilihydraattien tarve).

Järkevät **iob-kynnykset**, joiden kohdalla loopin aggressiivisuutta kannattaa vähentää, eivät välttämättä ole samat kaikille aterioille. Erityisesti kuitenkin aterian alkua seuraavana ensimmäisenä tuntina, joka on **UAM**-tilassa hyvin ratkaiseva. Se vaihtelee käyttäjäkohtaisesti. Joillakin käyttäjillä imeytyy vain noin 30 g tunnissa, ja silloin voi olla mahdollista määrittää mielekäs **iob** aterian tarkasta koostumuksesta riippumatta.

Poikkeuksellisia aterioita varten, tai jos haluat laskea sitä ennen liikuntaa, **iob**-kynnyksen voi nopeasti asettaa toisin **automaatiossasi**.

Automaatio (#3), ”iobTH reached => **SMBs** off”, on määritetty lopettamaan (tai keskeyttämään, kunnes seuraava hiilihydraattien aiheuttama nousuaalto alkaa) aggressiivinen **SMB**-tehostus.

![Automaatio #3: IOB 5,5 tai enemmän eikä tilapäistä tavoitetta käynnissä käynnistää tilapäisen tavoitteen 111 mg/dL](../images/fullClosedLoop04.png)

Automaatio #3

Se kertoo loopille, että asettamasi **iob-kynnyksen** yläpuolella on parempi olla käyttämättä enää **SMB**:itä

- Annettu esimerkki tekee tämän asettamalla TT=111 (arvo on melko mielivaltainen; valitse luku>100, jonka tunnistat helposti automaattiseksi **SMB**-katkaisuksesi)
- **AAPS**:n kohdassa [Asetukset → OpenAPS SMB](#Preferences-openaps-smb-settings) älä yleensä salli **SMB**:tä korotetulla tavoitteella.                                                                                                                   
  Tarvittava insuliini on silloin annettava paljon varovaisemmin **TBR**:ien pullonkaulan kautta

**Huomio: automaatio #3 toimii vain, kun mikään TT ei ole aktiivinen.** Jos siis käytit EatingSoonTT:tä, sen on oltava päättynyt siihen mennessä, yleensä 30–40 minuuttia aterian alun jälkeen.

Yksi tapa tehdä tämä on määrittää **automaatioon** ehto, joka lopettaa mahdollisesti käynnissä olevan EatingSoonTT:n ehdolla **iob**>65% * iobTH.
> Tapoja käyttää EatingSoonTT:tä Jotkut loopin käyttäjät asettavat EatingSoonTT:n (painamalla TT-painiketta, tai automaattisesti laskemalla **profiilin** **verensokeri**tavoitetta, jos ruokailuajat ovat melko kiinteät) noin tunti tai enemmän ennen aterian alkua, jotta **verensokeri** on aterian alkaessa matala ja **iob** hieman koholla. Jos kuitenkin oletetaan, että **FCL** on aina matkalla kohti tavoitetta, tästä ei ehkä ole paljon hyötyä, ja voit mieluummin määrittää **automaation**, joka asettaa EatingSoonTT:n, kun aterian alku tunnistetaan (glukoosin delta tai kiihtyvyys = delta > avg delta). Matala **TT** on tässä vaiheessa tärkeä, koska loop laskee jokaisen **SMB**:n kaavalla (ennustettu glukoosi miinus TT)/sens, joten matala TT suurentaa tuloksena saatavaa insulinReq-arvoa.

Kun ensimmäiset tehostetut **SMB**:t on annettu, asettamasi iobTH:n ja **automaation** #3 pitäisi löytää hyvä tasapaino: glukoosihuippu rajoittuu, mutta aterian jälkeen ei tule hypoglykemiaa.

Jos aamiaisesi hiilihydraattimäärä poikkeaa huomattavasti keskimääräisestä päivällisestäsi, sinun voi olla hyödyllistä määrittää **automaatiot**, jotka ovat voimassa vastaavina vuorokaudenaikoina ja joilla on eri **iobTH** (ehkä myös eri deltat ja eri **profiilin prosenttiosuus**). Sekä sinun, kun määrität ateriavalikoimasi ja asetuksesi (erityisesti **iobTH**:n), että loopin, kun se hallitsee kehittyvää **verensokeri**käyrää, on hyväksyttävä tietyt huippukorkeudet, jotta hypoglykemian vaara **SMB**:iden **DIA**:n lopussa pienenee.

### Verensokeri jää korkealle

Jos ”runsaan” aterian jälkeen nähdään pitkäkestoinen pysähtyminen **korkeaan verensokeriin**, **automaatio** #4 (alla), ”post-meal High”, auttaa rasvahappojen aiheuttamaan insuliiniresistenssiin: Monen ruokalajin aterioiden, suuren rasvaisen pizzan tai raclette-illan jälkeen glukoosikäyrään voi muodostua kaksi kumpua tai hyvin usein pitkä korkea tasanne.

![Automaatio #4: glukoosi yli 160 mg/dL ja Autosens alle 120 % käynnistää 120 %:n profiilin 15 minuutiksi](../images/fullClosedLoop05.png)

Automaatio #4

![Automaatio #5: profiili 120 % ja glukoosi alle 150 mg/dL palauttaa normaalin profiilin](../images/fullClosedLoop06.png)

Automaatio #5

Automaatio #4, ”post-meal High”, sopii myös hybrid closed loop -käyttöön.

Lisäksi tarvitaan lopetusautomaatio #5, ”Stop pmH”, jotta insuliinin annostelun aggressiivisuutta vähennetään heti, kun glukoosiarvo laskee. (Usein loop rajoittaa kuitenkin lisäinsuliinia joka tapauksessa hypoglykemian ehkäisemiseksi, koska ennustettu glukoosi on jo matala).

## Hypoglykemian ehkäisy

Ydinongelma on, että **UAM**-**FCL** (ilman hiilihydraattimerkintöjä) **ei voi tietää, kuinka monta grammaa hiilihydraatteja on vielä imeytymättä** – hiilihydraatteja, jotka voisivat kuluttaa tuon ”hännän” insuliinin niin, ettet joudu sen vuoksi hypoglykemiaan.

Tehostettujen **SMB**:iden avulla **FCL** ”otti kiinni” sen, minkä ennen teimme ateriaboluksella. Mutta **insuliinin vaikutuksen ”hännän” loppupäässä hypoglykemian ehkäisystä voi tulla vakava kysymys**.

**FCL**:ään valmistautuessaan käyttäjän on tarkasteltava lähemmin **iob:n kehitystä ajan mittaan** tyypillisillä aterioilla ja arvioitava, **milloin sitä on liikaa ja miten voit estää sen hienosäätämällä automaatioitasi**. Tämä on mahdollista, koska meillä on useita säätöruuveja. Tämän saaminen kohdalleen voi olla haastavaa

Yleensä ei ole järkevää jatkaa asetusten optimointia vain yhdenlaiselle aterialle. Kun sinulla on riittävän hyvä asetus esimerkiksi yhdelle usein syömällesi lounastyypille, testaa, miten se toimii muiden aterioiden kanssa ja miten tekisit ”kompromissin”.

Ehkäistäksesi hypoglykemian 3–5 tuntia aterian jälkeen vähennä aggressiivisuutta, ennen kuin iob:tä kertyy liikaa. Keinoja:

- Lievennä **ISF**:ää asteittain jo glukoosin nousun aikana, kuten automaatioesimerkeissä #1 ja #2.
- Määritä iob-kynnys, josta alkaen **AAPS** toimii huomattavasti varovaisemmin (automaatio #3 yllä). Huomaa, että tämä **iob** voi ylittyä viimeisen ennen sen voimaantuloa annetun **SMB**:n vuoksi, ja sen jälkeen vielä lisää TBR:ien vuoksi, jos loop näkee insulinReq-tarvetta. Imeytyvät hiilihydraatit vetävät iob:tä vastakkaiseen suuntaan, matalammaksi.
- iob-kynnyksen voi eriyttää aterioiden mukaan: Kloonaamalla automaatiot voit helposti eriyttää ne aamiais-, lounas- ja päivällisaikoihin (tai jopa sijainteihin, kuten työpaikkaruokalaan tai anoppilaan jne.)
> Voit eriyttää näitä aikavälejä vielä lisää asettamalla eri TT:t esimerkiksi vähähiilihydraattisille ja nopeita hiilihydraatteja sisältäville aterioille, ja näin ”koodata” eri ateriatyyppejä, joita tähän vuorokaudenaikaan voi esiintyä, ja käynnistää ne niille erikseen hienosäädetyillä **automaatioilla**. Tämä ei luultavasti ole tarpeen, ellei ruokailutottumuksesi vaihtele paljon.

Ennen erityistä ateriahaastetta voit nostaa **iob**-kynnystäsi tai tehdä muun muutoksen mihin tahansa automaatioosi alle 5 sekunnissa suoraan AAPS-puhelimellasi (**Hallinta → Automaatio**).

Hypoglykemian vaara muutama tunti aterian jälkeen riippuu pohjimmiltaan siitä, oliko ateriasi koostumus sellainen, että **hiilihydraattien pääosan torjumiseen annetun insuliinin ”hännät”** **kuluvat ”jatkettuihin hiilihydraatteihin”** (runsas/viivästynyt hiilihydraattien imeytyminen, proteiini, rasva, kuitu).

Ajan myötä opit tunnistamaan toistuvia kuvioita ja hienosäädät automaatioitasi – ehkä jopa muutat hieman ruokailutottumuksiasi. Voit esimerkiksi nauttia satunnaisen myöhäisen pienen(!) välipalan, joka voi auttaa ylläpitämään hyvää **insuliinin vaikutuksen ja hiilihydraattien imeytymisen tasapainoa** **koko** aterian (ruoansulatuksen, imeytymisen) ajan. Näin teet elämän helpommaksi loopillesi (ja itsellesi).

### Ohjelmoitujen automaatioiden järjestys

Ongelmia voi syntyä, jos **automaatioiden** määritelmät menevät päällekkäin. Esimerkki: Ongelma on, että delta >8 on myös delta >5, eli kaksi **automaatiota** voi kilpailla keskenään. Mitä loop silloin tekee? Se ratkaisee aina sen järjestyksen mukaan, jossa **automaatiosi** näkyvät kohdassa **Hallinta → Automaatio**.  Esimerkki: Sääntö delta > +8 on oltava ensin (ja se käynnistää voimakkaimman tehostuksen, jos kaikki ehdot täyttyvät); sen jälkeen tulee tarkistus delta >5 (ja lievempi reaktio). Jos järjestys on päinvastainen, sääntö delta>8 ei koskaan tulisi voimaan, koska delta>5 täyttyy jo ensin, eikä muuta tarvita.
> Vinkki automaatioihin: Järjestyksen muuttaminen on hyvin helppoa. Kohdassa **Hallinta → Automaatio** kosketa pitkään säännön oikealla puolella olevaa **=**-kahvaa ja vedä se toiseen kohtaan.

Lisäksi minkä tahansa ehdon tai toiminnon säätäminen milloin tahansa on hyvin helppoa ja nopeaa, sekunneissa, suoraan AAPS-älypuhelimellasi; esimerkiksi jos olet menossa hyvin erityiseen ruokailutilaisuuteen. (Muista kuitenkin palauttaa se normaaliksi seuraavaksi päiväksi).

(full-closed-loop-troubleshooting)=

## Vianmääritys

### Paluu hybrid closed loop -käyttöön

Voit poistaa **FCL**:ään liittyvien **automaatioiden** valintaruutujen valinnat ja palata ottamaan bolukset aterioille ja syöttämään hiilihydraatit taas. Jos olet poistanut **Insuliini**- tai **Laskuri**-painikkeet päänäkymästä, lisää ne takaisin [pikatoimintopalkin](#quicklaunch) asetuksissa (ne ovat aina käytettävissä alanavigoinnin **Hoidot**-kohdassa). Muista, että nyt aterioiden bolukset ovat taas sinun vastuullasi.

Voi olla viisasta käyttää **FCL**:ää vain niille aterioille (aikaväleille), joille **automaatiot** on määritetty kokonaan ja valittu käyttöön, ja poistaa valinta vain muiden ateria-aikojen automaatioista, kun haluat käyttää **HCL**:ää (tai kun niille ei ole vielä määritetty automaatioita siirtymävaiheessa).

Esimerkiksi on täysin mahdollista ilman lisävaiheita, kun päivällisen aikavälien **automaatiot** on määritetty, käyttää **FCL**:ää vain päivällisillä, kun taas aamiainen ja lounas hoidetaan **HCL**:llä totuttuun tapaan.



### Ovatko FCL:n edellytykset edelleen voimassa?

- Ovatko **profiilisi** perusasetukset edelleen oikeat?
- Onko **CGM**:n laatu heikentynyt
- Katso edellytykset (yllä).

### Glukoosi nousee liian korkealle

- Ateriaa ei tunnisteta riittävän nopeasti
    - Tarkista Bluetooth-yhteyden (epä)vakaus
    - Tarkista, voisitko asettaa pienempiä deltoja ensimmäisen **SMB**:n käynnistämiseksi
    - Kokeile aperitiivia tai keittoa muutama minuutti ennen aterian alkua
- SMB:t ovat liian heikkoja
    - Tarkista **automaatioiden** järjestys (esim.: suuri delta ennen pientä deltaa)
    - Tarkista (reaaliajassa) **APS**-lisäosan näkymästä, rajoittavatko profiilin tuntibasaali ja asetetut minuutit (enintään 120) sallittua SMB-kokoa
    - Tarkista (reaaliajassa) **APS**-lisäosan näkymästä, pitääkö profiilin prosenttiosuutta suurentaa
- Jos kaikki asetuksesi ovat jo rajoilla, sinun on ehkä hyväksyttävä tilapäisesti korkea verensokeri tai muutettava ruokavaliotasi.
> Jos olet valmis testaamaan dev-versiota, [Auto ISF](#Open-APS-features-auto-isf) sallii myös entistä suuremmat SMB-koot. Jotkut käyttäjät ottavat ”FCL”-käytössäänkin pienen ennakkoboluksen. Tämä kuitenkin vaikuttaa siihen, miten glukoosikäyrä ja siten nousujen tunnistus ja käynnistyvät **SMB**:t käyttäytyvät, joten sitä ei ole helppo toteuttaa niin, että siitä olisi vakuuttavaa kokonaishyötyä.
- Pilottikäyttäjät havaitsivat tärkeän asian: se, miten glukoosi- ja iob-käyräsi lähestyvät aterian alkua, vaikuttaa paljon siihen, kuinka korkealle hiilihydraatit nostavat huippua: Laskeva suunta (esim. kohti asetettua EatingSoonTT:tä), hieman kertynyttä iob:tä ja käyrän kääntyminen jo kohti voimakasta positiivista kiihtyvyyttä näyttävät auttavan paljon pitämään huiput matalina.

### Glukoosi laskee liian matalalle

- Ateria tunnistetaan virheellisesti
    - Tarkista, voisitko asettaa suurempia deltoja ensimmäisen **SMB**:n käynnistämiseksi
    - Valitse ”Käyttäjän toiminto” kyseisessä automaatiossa, jotta voit jatkossa päättää tilanteen mukaan estää automaation suorittamisen, jos tilanne ei liity ateriaan
    - Jotta välipalat eivät käynnistäisi **SMB**:itä kuin ateria, aseta välipalan ajaksi TT>100 (kuten tekisit joka tapauksessa liikunnan ja hypoglykemiaa ehkäisevien välipalojen yhteydessä)
- SMB:t antavat kaiken kaikkiaan liikaa insuliinia
    - Tarkista (reaaliajassa) **APS**-lisäosan näkymästä, pitääkö **SMB:n enimmäisalueen laajennus** -asetusta pienentää
    - Tarkista (reaaliajassa) **APS**-lisäosan näkymästä, pitääkö **profiilin prosenttiosuutta** pienentää
    - Asetusta ”SMB-annostelusuhde” voi luultavasti pienentää. Huomaa, että tässä tapauksessa se vaikuttaa kaikkiin **SMB**:ihin (kaikkiin aikaväleihin),
- Insuliinin ”häntään” liittyvät ongelmat aterioiden jälkeen
    - Sinun on ehkä syötävä välipala (kun näet hypoglykemiaennusteen) tai glukoositabletteja (jos olet jo hypoglykemian puolella). Huomaa kuitenkin, että loopin jossain vaiheessa ilmoittama hiilihydraattitarve on hyvin todennäköisesti liioiteltu, koska loopilla ei ole mitään tietoa siitä, kuinka paljon syömiäsi hiilihydraatteja odottaa vielä imeytymistä (sinä taas voit ehkä arvioida, kuinka paljon, myös rasvoista ja proteiineista).
    - Hyödyllistä olisi tietää, alkaako ongelma pääosin jo verensokerin nousuvaiheessa. Silloin matalampi iobTH voi olla helppo ratkaisu.
    - Jos lisähiilihydraatteja tarvitaan usein, kirjaa ylös, montako grammaa tarvittiin (älä laske mukaan sitä, minkä mahdollisesti söit liikaa ja mikä vaati taas lisäinsuliinia).  Arvioi sitten profiilisi IC-arvon avulla, kuinka paljon vähemmän insuliinia **SMB**:n olisi pitänyt antaa, ja käytä tätä tietoa hienosäädössäsi (**profiilin prosenttiosuuden** osalta **automaatioissa**, tai ehkä myös asettamasi iobTH:n osalta). Tämä voi liittyä **SMB**:ihin, jotka annettiin glukoosin ollessa korkea, tai myös **verensokerin** nousun aikana annettuihin **SMB**:ihin.
    - Voi hyvin olla, että sinun on yksinkertaisesti hyväksyttävä korkeammat **verensokeri**huiput, jotta et mene matalalle. Tai vaihda ruokavalioon, jossa on vähemmän hiilihydraatteja ja enemmän proteiinia ja rasvaa.


### Lisätietoja

Pidä yhteyttä muihin **FCL**:n käyttäjiin.

Keskustelua full closed loop -käytöstä automaatioiden avulla:

- Englanniksi:   [Discord-kanava](https://discord.gg/ChXj8BaKwA)

- Saksaksi:  [German Looper Community](https://de.loopercommunity.org/t/ueber-die-kategorie-full-loop/10107)
