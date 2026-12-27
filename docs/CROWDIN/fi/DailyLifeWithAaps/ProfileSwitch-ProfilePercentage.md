# Profiilin vaihto ja profiilin prosenttiosuus

Tässä osiossa selitetään, mitä **profiilin vaihto** ja **profiilin prosenttiosuus** ovat. **Profiilin** luomisesta kerrotaan sivulla [AAPS-profiilisi](#your-aaps-profile-create-and-edit-profiles).

Kun aloitat **AAPS**:n käytön, sinun on luotava **profiili**, ymmärrettävä, miten **profiilin vaihto** tehdään, ja opittava, miten **profiilin prosenttiosuus** vaikuttaa **AAPS**:ssä. **Profiilin vaihdon** tai **profiilin prosenttiosuuden** ominaisuuksista voi olla erityistä hyötyä:

- kuukautiskierto – **profiilin** prosenttisäädön voi määrittää **Automaatio**-toiminnossa, jotta **AAPS** voi mukautua hormonikierron eri vaiheisiin ja ennakoituun insuliiniresistenssiin.

- liikunta – **profiilin** prosenttisäädön voi määrittää liikuntaa varten **Automaatio**-toiminnossa basaalin vähentämiseksi.

- yö- tai vuorotyö – vuorotyöläisille voi määrittää **profiilin** ajansiirron muuttamalla **profiilin** tuntimäärää sen mukaan, kuinka paljon myöhemmin tai aiemmin käyttäjä menee nukkumaan tai herää.

Miksi käyttää **profiilin prosenttiosuutta** tilapäisen basaalin säädön sijaan? Jotta **profiilin prosenttiosuus** olisi tehokkaampi, se pienentää tai suurentaa samassa suhteessa basaalia, ISF:ää ja I:C:tä. Näin **AAPS** laskee tasapainoisen kokonaisuuden, kun se annostelee käyttäjän insuliinia. Basaalin vähentämisestä käyttäjän **AAPS**-**profiilissa** on vain vähän hyötyä, jos algoritmi käyttää edelleen samoja ISF- ja I:C-arvoja.

(ProfileSwitch-change-percentage)=

## Profiilin prosenttiosuuden muuttaminen päänäkymästä

Tarvitset vähintään yhden tallennetun **profiilin**. **Profiilin prosenttiosuus** otetaan aina käyttöön **profiilin vaihdolla**: aktivoit **profiilin** uudelleen, tällä kertaa prosenttiosuuden kanssa.

```{admonition} Tuletko AAPS 3:sta? :class: note Pitkä painallus profiilin nimeen ei enää avaa profiilin vaihdon valintaikkunaa. **Napauta** profiilin nimeä ja napauta sitten oikeassa alakulmassa olevaa pyöreää **▶**-painiketta: se avaa samat asetukset (prosenttiosuus, kesto, Aktiivisuus-TT).

    <br />1. **Napauta profiilin nimeä** päänäkymässä (tähtikuvakkeen vieressä). [Profiili-näkymä](#ProfileSwitch-manage-v4) avautuu käytössä olevan **profiilin** kortin kohdalta, ja kortissa on merkintä **AKTIIVINEN**.
    
       ![Napauta profiilin nimeä päänäkymässä avataksesi Profile-näkymän](../images/v4/Profiles/ProfileSwitch2.png)
    
    2. Jos haluat pitää saman **profiilin**, jätä **AKTIIVINEN**-kortti valituksi. Jos haluat samalla vaihtaa **profiilia**, pyyhkäise toiseen korttiin.
    3. Napauta oikeassa alakulmassa olevaa pyöreää **▶**-painiketta (**Aktivoi**). **Aktivoi**-näkymä avautuu.
    4. Aseta **Prosenttiosuus** painikkeilla **−** / **+** (5 %:n askelin) tai kirjoita se (30–250 %). Kenttä alkaa aina arvosta **100 %**: se ei näytä tällä hetkellä käytössä olevaa prosenttiosuutta. Syötä esimerkiksi **80**, jos haluat 20 % vähemmän insuliinia, tai **120**, jos haluat 20 % enemmän.
    5. Aseta **Kesto** minuutteina:
       * **0** pitää uuden prosenttiosuuden voimassa, kunnes teet seuraavan **profiilin vaihdon**;
       * mikä tahansa muu arvo päättää vaihdon tämän ajan kuluttua, ja **AAPS** palaa **profiiliin**, joka oli käytössä ennen vaihtoa.
    
       ![Aktivoi profiili -näkymä, asetuksena 80 % ja 60 minuuttia](../images/v4/Profiles/profile_activate_percentage.png)
    
    6. Napauta näkymän alareunassa **▶ Aktivoi**. Tarkista yhteenveto **Profiilin vaihto** -valintaikkunassa ja napauta **OK**.
    
       ![Vahvistusikkuna – profiili, prosenttiosuus ja kesto](../images/v4/Profiles/profile_activate_confirm.png)
    
    Päänäkymässä profiilin nimen kohdalla näkyy nyt prosenttiosuus ja jäljellä oleva aika, esimerkiksi *Normal (80%) (59')*, ja nimi muuttuu keltaiseksi, kun kestollinen vaihto on käynnissä. Tähti merkitsee vaihdon glukoosikuvaajaan. Katso [päänäkymä](#aaps-screens-profile--target).
    
    ![Päänäkymä, kun 80 %:n profiilin vaihto on käynnissä](../images/v4/Profiles/profile_switch_running.png)
    
    Jos haluat **palata 100 %:iin** ennen kuin kesto päättyy, toista vaiheet ja pidä **Prosenttiosuus**-arvona 100 ja **Kesto**-arvona 0.
    
    ```{admonition} Prosenttiosuudet yhdellä napautuksella
    :class: tip
    Jos käytät usein samaa prosenttiosuutta (urheilu, sairaus), lisää [profiilin pikakuvake](#profile-shortcuts) pikatoimintopalkkiin tai luo [tilanne](Scenes.md). Molemmat ottavat profiilin käyttöön valmiiksi asetetulla prosenttiosuudella ja kestolla yhdellä napautuksella.
    

(ProfileSwitch-manage-v4)=

## Profiilien hallinta ja aktivointi (Hallinta → Profiili)

**AAPS** v4:ssä profiileja hallitaan ja aktivoidaan **Hallinta**-näkymästä (alanavigointi) → **Profiili** (*“Hallitse ja aktivoi profiileja”*).

Profiili-näkymä näyttää profiilisi **pyyhkäistävänä korttikarusellina**. Käytössä olevan profiilin kortissa on merkintä **AKTIIVINEN**, ja siinä näkyy profiilin päivän kokonaisbasaali (esim. *∑ 30.15 U*). Valitun kortin alla näet profiilin tiedot – **Insuliini**-tyypin sekä **IC**-, **ISF**-, **basaali**- ja **tavoite**-aikataulut kuvaajineen.

Kun tilapäinen vaihto on käynnissä, **AKTIIVINEN**-kortissa näkyy sen prosenttiosuus ja ajansiirto sekä jäljellä oleva aika, esimerkiksi *110% +2 h · 2 h 40 min*, edistymispalkin yläpuolella. Molemmat päivittyvät 30 sekunnin välein. Alla olevissa tiedoissa on silloin kaksi saraketta: profiilin arvot sinisellä ja prosenttiosuuden kanssa käytössä olevat arvot punaisella.

![Profiili-näkymä – profiilikaruselli, tiedot ja toimintopalkki](../images/v4/Profiles/profile_manage.png)

Alareunan painikkeet koskevat **valittua** profiilia: **➕ Lisää**, **✏️ Muokkaa**, **⧉ Kloonaa** ja **Poista**, sekä oikealla oleva pyöreä **▶ Aktivoi** -painike. Editorin neljän aikataulun (IC / ISF / BAS / TARG) täyttämisestä kerrotaan kohdassa [Profiilien luominen ja muokkaaminen](#your-aaps-profile-create-and-edit-profiles).

**⧉ Kloonaa** käyttää kahden neliön kuvaketta, jota käytetään usein *kopioinnille*, mutta mitään ei tarvitse liittää: kopio tehdään yhdellä kertaa. Vahvista *Kloonataanko profiili "Normal"?*, niin karusellin loppuun lisätään uusi profiili nimeltä *Normal kopio* (tai *Normal kopio 2*, jos nimi on jo käytössä). Se on valittuna ja valmiina painikkeelle **✏️ Muokkaa** (jossa voit myös nimetä sen uudelleen). Tämä ei ole sama asia kuin aiemman **profiilin vaihdon** kloonaaminen Hoitohistoria-näkymästä, mikä luo uuden profiilin, *johon prosenttiosuus ja ajansiirto on jo sovellettu*. Katso [Profiilin vaihdon säilyttäminen myöhempää käyttöä varten](#ProfileSwitch-keep-for-later).

(ProfileSwitch-read-only-mode)= **Näkyykö vain ▶ Aktivoi -painike?** Asetuksesi on suojattu, joten näkymä avautuu vain luku -tilassa. Napauta yläpalkin **✏️ kynää** ja syötä asetusten salasana. Katso [Asetusten suojaus lukitsee nyt myös hallintanäkymät](#v4changes-read-only-management).

### Profiilien järjestyksen muuttaminen

Jos sinulla on useampi kuin yksi profiili, voit valita niiden järjestyksen karusellissa: napauta yläpalkin **Järjestä uudelleen**-kuvaketta (⇅, kaksi nuolta ylös ja alas). Sivuilmaisimen tilalle tulevat **◀ / ▶ -siirtopainikkeet** ja *sijainti / yhteensä* -lukema – siirrä keskellä olevaa korttia aiemmaksi tai myöhemmäksi ja vahvista sitten painikkeella **✓** (tai hylkää painikkeella **✕**). Uusi järjestys tallennetaan kerran, kun vahvistat sen.

![Järjestyksen muutostila – siirtopainikkeet ja sijaintilukema](../images/v4/Profiles/profile_reorder.png)

### Profiilin aktivointi

Valitse profiili ja napauta **▶ Aktivoi**. **Aktivoi**-näkymässä voit räätälöidä, miten **profiilin vaihto** tehdään:

![Aktivoi profiili -näkymä – prosenttiosuus, kesto, ajansiirto, aika](../images/v4/Profiles/profile_activate.png)

- **Prosenttiosuus** (30–250 %, alkaa joka kerta arvosta 100 %) – skaalaa koko profiilin. 100 % käyttää profiilia sellaisenaan; esimerkiksi 70 % pienentää basaalia ja laskettua insuliiniannosta (sekä ateriabolukset että korjaukset) 30 %. Se ei muuta glukoositavoitteitasi eikä hiilihydraattien imeytymistä. Koko vaikutus kuvataan kohdassa [Profiilin prosenttiosuus](#ProfileSwitch-profile-percentage).
- **Kesto** (0–10080 minuuttia eli enintään 7 vuorokautta) – kuinka kauan vaihto kestää. **0 = toistaiseksi** (kunnes vaihdat uudelleen); nollasta poikkeava arvo palauttaa edellisen profiilin, kun aika päättyy.
- **Tilapäinen tavoite / Aktiivisuus** – näkyy vain, kun asetat **Kesto**-arvon ja alle 100 %:n **Prosenttiosuus**-arvon. Kytke se päälle, jos haluat samalla käynnistää [Aktiivisuus-TT:n](#TempTargets-activity-temp-target) samaksi ajaksi, kuten tekisit ennen liikuntaa.
- **Ajansiirto** – näyttää *0h*; napauta **Muuta**, jos haluat siirtää aikataulua eteen- tai taaksepäin enintään 23 tuntia (hyödyllistä vuorotyössä tai matkoilla). Katso [Ajansiirto](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile).
- **Käytä uudelleen** – näkyy, kun käynnissä olevan vaihdon prosenttiosuus on muu kuin 100 % tai siinä on ajansiirto, esimerkiksi **Käytä uudelleen 80 % 0 h**. Napauta sitä, niin sama prosenttiosuus ja ajansiirto täytetään valmiiksi, esimerkiksi jos haluat jatkaa pian päättyvää vaihtoa.
    
    ![Käytä uudelleen -painike, kun 80 %:n vaihto on käynnissä](../images/v4/Profiles/profile_activate_reuse.png)

- **Aika** – oletuksena *Nyt*. Voit valita toisen ajan, enintään 24 tuntia ennen nykyhetkeä tai sen jälkeen. Tulevaisuuteen asetettu vaihto alkaa kyseisenä aikana; sen kanssa asetettu Aktiivisuus-TT alkaa silloin myös samaan aikaan.
    
    ![Profiilin vaihdon ajan valitseminen](../images/v4/Profiles/profile_activate_time_picker.png)

- **Muistiinpanot** – näkyy vain, jos [Näytä muistiinpanot valintaikkunoissa](#Preferences-show-notes-field-in-treatments-dialogs) on päällä.

Jos valitun prosenttiosuuden basaalitasot eivät sovi pumpullesi, yläreunaan tulee varoitus ja **▶ Aktivoi** pysyy pois käytöstä: valitse toinen prosenttiosuus.

Napauta **▶ Aktivoi** ja sitten vahvistusikkunassa **OK**. Käytössä olevan profiilin kortissa on tämän jälkeen **AKTIIVINEN**-merkintä.

```{admonition} Pumppusi voi pyöristää basaalitasoja :class: note Jokainen pumppu voi antaa basaalia vain omin askelin (esimerkiksi 0,05 U/h), joten se pyöristää **profiilisi** tasot. **AAPS** käyttää sitten basaalia, jonka pumppu todella antaa, joten IOB ja TDD pysyvät oikeina. Jos pumppu antaa vuorokaudessa hieman enemmän tai vähemmän insuliinia kuin **profiilisi**, ilmoitus *"Pumpun basaaliprofiili päivitetty"* kertoo, kuinka paljon, esimerkiksi *"se antaa 10,00 U päivässä eikä 10,12 U"*.

Jos pumppu ilmoittaa basaalin, joka poikkeaa paljon **profiilistasi**, **AAPS** pitää **profiilin** basaalin ja pyytää sinua tarkistamaan pumpun basaalitasot.

    <br />```{admonition} Prosenttiosuudella ja ajansiirrolla yksi profiili riittää pitkälle
    :class: note
    Sen sijaan, että tekisit monta samanlaista profiilia, pidä yksi perusprofiili ja ota se käyttöön eri **prosenttiosuudella** tai **ajansiirrolla** toistuvissa tilanteissa (sairaus, liikunta, matkat). Juuri tämän [tilanteet](Scenes.md) automatisoivat.
    

Profiilin vaihto ei rajoitu tähän näkymään. Saman vaihdon voi käynnistää myös **Wear OS -kellosta**, pariksi yhdistetystä **client**-laitteesta (katso [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md)), **[tilanteella](Scenes.md)** tai **Automaatio**-säännöllä.

Kun [tilanne](Scenes.md) on käynnissä, se hallitsee profiilia: profiilin vaihto hylätään, kunnes tilanne päättyy. Jos haluat muuttaa prosenttiosuutta, muuta sitä tilanteessa — katso [Aktiivisen tilanteen muuttaminen](#scenes-change-running).

(ProfileSwitch-profile-percentage)=

## Profiilin prosenttiosuus

On tärkeää, että käyttäjä ymmärtää **profiilin prosenttiosuuden** keskeiset ominaisuudet. Kun **profiilin vaihtoon** lisätään prosentuaalinen lisäys tai vähennys, kaikki **profiiliin** asetetut käyttäjän parametrit nousevat tai laskevat samalla prosenttiosuudella.

Esimerkiksi **profiilin vaihto** 130 %:iin (tarkoittaa, että käyttäjä on 30 % insuliiniresistentimpi) ohjaa **AAPS**:n

- **nostamaan** basaalitasoa 30 %; 
- **pienentämään** **ISF**:ää jakamalla sen luvulla 1,3;
- **pienentämään** **I:C**:tä jakamalla sen luvulla 1,3.

Muista, että **ISF**:n tai **I:C**:n pienentäminen tarkoittaa voimakkaampaa suhdetta ja suurempaa annosteltavaa insuliinimäärää. Uudet **AAPS**:n käyttäjät voivat helposti unohtaa tämän.

Kun prosenttiosuus on valittu, **AAPS** säätää oletusbasaalitason uudelleen, ja **AAPS** (open tai closed loop) jatkaa toimintaansa valitun prosenttiosuuden **profiilin** pohjalta.

**Profiilin** prosenttiosuuden vaikutus on koottu alla olevaan taulukkoon:

| Profiilin vaihdon  
prosenttiosuus |   Vaikutus   |     I:C  
g/U     | Esimerkki  
15 g |          ISF  
mmol/L/U  
mg/dL/U          | Laskuun tarvittavat U  
2mmol/L  
40mg/dL |
|:----------------------------------:|:------------:|:-----------------:|:----------------:|:------------------------------------------:|:-----------------------------------------:|
|                90 %                |   Heikompi   | 5/0,9  
=**5,55** |      2,7 U       | 2,2/0,9  
=**2,4**  
  
40/0,9  
=**44,4** |                   0,8 U                   |
|             **100 %**              |  **Vakio**   |       **5**       |     **3 U**      |                **2,2  
40**                |                 **0,9** U                 |
|               130 %                | Voimakkaampi | 5/1,3  
=**3,85** |      3,9 U       | 2,2/1,3  
=**1,7**  
  
40/1,3  
=**30,8** |                   1,2 U                   |

(ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)=

## Vuorokausirytmin mukaisen prosenttiprofiilin ajansiirto

Käyttäjän **profiilin** ”ajansiirto”-toiminto siirtää käyttäjän **profiilin** asetuksia vuorokauden kellon (”vuorokausirytmi”) ympäri syötetyn tuntimäärän verran. Tästä voi olla apua:

- **yö- tai vuorotyöläisille**: yövuorojen tekeminen muuttamalla **profiilin** tuntimäärää sen mukaan, kuinka paljon myöhemmin tai aiemmin käyttäjä menee nukkumaan tai herää; 
- **käyttäjille, jotka vaihtavat aikavyöhykettä matkoilla**; tai
- **käyttäjille, jotka ovat tyypin 1 diabetesta sairastavia lapsia**: ja joilla on vakiintunut nukkumaanmenorutiini ja insuliiniresistenssi huomioitu **profiilissaan**. Jos lapsen nukkumaanmeno on jostain syystä odotettavissa myöhemmin, huoltaja voi tehdä lapsen **profiiliin** ”ajansiirron”, jotta **AAPS** reagoi insuliiniresistenssiin käyttäjän asettamana haluttuna ajankohtana.

Kysymys on aina siitä, minkä kellonajan **profiilin** asetusten pitäisi korvata nykyisen kellonajan asetukset. Aikaa on siirrettävä x tuntia. Kiinnitä siis huomiota suuntiin, jotka kuvataan seuraavassa esimerkissä:

- Nykyinen kellonaika: 12:00
- **Positiivinen** ajansiirto 
    - 2:00 **+10 h** -> 12:00
    - Positiivisen ajansiirron vuoksi kello 2:00 asetuksia käytetään niiden asetusten sijaan, joita normaalisti käytetään kello 12:00.
- **Negatiivinen** ajansiirto 
    - 22:00 **-10 h** -> 12:00
    - Negatiivisen ajansiirron vuoksi kello 22:00 asetuksia käytetään niiden asetusten sijaan, joita normaalisti käytetään kello 12:00.

![Profiilin vaihdon ajansiirron suunnat](../images/v4/Profiles/ProfileSwitch_PlusMinus2.png)

Tämä mekanismi, jossa **profiilista** otetaan tilannekuvia, mahdollistaa menneen ajan paljon tarkemman laskennan ja **profiilin** muutosten seurannan.

(ProfileSwitch-keep-for-later)=

## Profiilin vaihdon säilyttäminen myöhempää käyttöä varten

Kun olet tehnyt profiilin vaihdon prosenttiosuudella ja/tai ajansiirrolla, voit kopioida tämän tilapäisen profiilin uudeksi profiiliksi.

Avaa tätä varten valikko (☰) → **Hoidot** ja siirry **Profiilin vaihto** -välilehdelle, katso [Profiilin vaihdon kloonaaminen uudeksi profiiliksi](#your-aaps-profile-clone-profile-switch).