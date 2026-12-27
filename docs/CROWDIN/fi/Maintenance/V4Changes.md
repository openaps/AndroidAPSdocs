(v4-changes)=
# Mitä AAPS v4:ssä muuttui

Tälle sivulle on koottu **AAPS** v3:n ja v4:n väliset merkittävät **toiminnan muutokset** – asiat, jotka toimivat eri tavalla, ovat siirtyneet tai on poistettu – jotta nykyiset käyttäjät tietävät, mitä odottaa päivityksen jälkeen. Katso myös [julkaisutiedot](ReleaseNotes.md) ja [päivitysohje](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 on poistettu

**AAPS** v3:ssa oli **kaksi** Nightscout-synkronoinnin lisäosaa:

- **NSClient** – vanha asiakasohjelma (Nightscoutin vanha REST / socket.io -rajapinta, jota kutsutaan myös nimellä *”v1”*), ja
- **NSClientV3** – asiakasohjelma Nightscoutin uudemmalle **API v3** -rajapinnalle.

**AAPS** v4:ssä vanha **NSClient (v1)** -lisäosa on **poistettu**. Nightscout-synkronointiin on jäljellä vain **NSClientV3**.

```{admonition} What you need to do
:class: important
Jos sinä (tai **AAPSClient**-seuraajasi) synkronoit vielä vanhalla **NSClient (v1)** -lisäosalla, vaihda **NSClientV3**:een ennen päivitystä tai sen jälkeen:

- Avaa **[Kokoonpano](../SettingUpAaps/ConfigBuilder.md) → Viestintä → NSClientV3**.
- Syötä **Nightscout URL** ja **käyttötunniste (access token)** (NSClientV3 käyttää käyttötunnistetta, *ei* vanhaa API secretiä – katso [tunnisteen luominen](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Nightscout-sivustosi on tuettava **API v3** -rajapintaa (Nightscout 15 tai uudempi). **AAPS** 4.0.2:sta alkaen sen on oltava Nightscout **15.0.9** tai uudempi, katso [Ruoka jaetaan Nightscoutin kautta](#v4changes-food-sync).
- Websocketit ovat **pakollisia** etäohjauksessa **AAPSClient**ista, molemmissa puhelimissa. **AAPS** 4.0.2:sta alkaen niille ei ole asetusta, katso [Pääpuhelin vain lähettää tietoja Nightscoutiin](#v4changes-nightscout-upload-only).
- **Täysi synkronointi** ei ota tietoja, jotka **NSClient (v1)** on kirjoittanut Nightscoutiin, katso [Pääpuhelin vain lähettää tietoja Nightscoutiin](#v4changes-nightscout-upload-only).
```

Tämä vaikuttaa vain siihen, miten sovellus viestii Nightscoutin kanssa; Nightscoutissa olevat tietosi eivät muutu.

---

## Alanavigointi: Hoidot, Tilanteet ja Hallinta

**AAPS** v3:ssa liikuit sovelluksessa **välilehtirivin** avulla (Yleisnäkymä, Toiminnot, Hoidot, …), ja useat ominaisuudet olivat **lisäosia**, jotka otettiin käyttöön Kokoonpanossa (**Toiminnot**, **Automaatio**, **Ruoka**, …).

**AAPS** v4:ssä välilehdet on poistettu, samoin Kokoonpanon silmä-valintaruutu, joka näytti lisäosan välilehtenä. Päänäkymä on **Yleisnäkymä**, ja **alanavigoinnista** avautuu kolme paneelia. **Toiminnot, Automaatio ja Ruoka eivät ole enää lisäosia** – [Kokoonpano](../SettingUpAaps/ConfigBuilder.md)-näkymässä (uudelleen nimetty Config Builder) ei ole mitään otettavaa käyttöön; niiden toiminnot ovat nyt näissä paneeleissa.

(v4changes-treatments)=
### Hoidot – syötä ja annostele

**Hoidot**-paneelissa kirjaat tai annostelet hoidon: **Boluslaskuri**, **Insuliini** (käsin annettu bolus), **Hiilihydraatit**, **Hoito** (insuliini ja hiilihydraatit yhdessä), **Kalibrointi**, **CGM** (avaa CGM-sovelluksesi, jos sellainen on määritetty) ja omat **[pikalaskurisi](../DailyLifeWithAaps/QuickWizards.md)**.

![Alhaalta nouseva Hoidot-paneeli](../images/v4/BehavioralChanges/treatments_sheet.png)

**Wear OS -kellossa** samat hoidot syötetään kellon **AAPS-valikosta** (Boluslaskuri / Laskuri, eCarbs, Hoito, …):

![Hoitotoiminnot kellon AAPS-valikossa](../images/v4/BehavioralChanges/treatments_watch.png)

### Tilanteet

Tilanteisiin sopivat esiasetuksesi – katso [Tilanteet](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Hallinta – hallitse ja aktivoi

**Hallinta**-paneelissa hallitset ja aktivoit kaiken muun: **[Profiili](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Insuliiniasetukset** (insuliinimäärityksesi), **[Tilapäinen tavoite](../DailyLifeWithAaps/TempTargets.md)**, **[Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md)**-esiasetukset, **[Tilanteet](../DailyLifeWithAaps/Scenes.md)**, **Automaatio**, **Ruoka**, **Pistokohtien kierto**, **Pumppu**, **[Valtuutetut clientit](../RemoteFeatures/ClientMasterControl.md)** – sekä pumpun toiminnot, jotka olivat ennen *Actions*-välilehdellä (**Jatkettu bolus**, **Peru tilapäinen basaali**, **Esitäyttö/täyttö**, **Sensorin asetus**, **Pumpun pariston vaihto**).

![Alhaalta nouseva Hallinta-paneeli](../images/v4/BehavioralChanges/manage_sheet.png)

Kaikki nykyiset automaatiosääntösi ja ruokamerkintäsi säilyvät; vain tapa, jolla pääset näihin ominaisuuksiin, on muuttunut.

(screens-action-tab)=
#### Minne Toiminnot-välilehti katosi?

**AAPS** 3.x:ssä oli ”Toiminnot”-välilehti. **AAPS** 4:ssä sen toiminnot ovat muualla:

* **Profiilin vaihto** ja **Profiilin prosenttiosuus**: napauta päänäkymässä [profiilin nimeä](#aaps-screens-profile--target) tai valitse **Hallinta → Profiili**. Katso [Profiilin prosenttiosuuden muuttaminen](#ProfileSwitch-change-percentage).
* **Tilapäinen tavoite**: paina päänäkymässä [tavoitetta](#aaps-screens-profile--target) tai valitse **Hallinta → Tilapäinen tavoite**.
* **Esitäyttö/täyttö**, **Sensorin asetus**, **Verensokerin mittaus** ja muut careportal-merkinnät: laajennetussa [tilapaneelissa](#aaps-screens-careportal), **Hallinta**-paneelissa tai [pikatoimintopalkin](../DailyLifeWithAaps/QuickLaunch.md) painikkeina.
* **Historiaselain**, **Tilastot** (TDD): **valikossa** (☰).

```{admonition} Profile switch and profile percentage
:class: note
**AAPS** v3:ssa profiilin nimen pitkä painallus avasi profiilin vaihdon ikkunan (prosenttiosuus, kesto, tilapäinen tavoite Aktiivisuus). **AAPS** v4:ssä **napauta** profiilin nimeä (tai valitse **Hallinta → Profiili**) ja napauta sitten oikeassa alakulmassa olevaa pyöreää **▶**-painiketta, niin samat asetukset avautuvat. Katso [Profiilin prosenttiosuuden muuttaminen](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Asetusten suojaus lukitsee nyt myös hallintanäkymät

**AAPS** v3:ssa [Asetusten suojaus](#Preferences-settings-protection) kysyi salasanaa vain, kun avasit asetukset. Pystyit silti lisäämään tai muokkaamaan profiileja **Paikallinen profiili** -välilehdellä ilman salasanaa.

**AAPS** v4:ssä asetusten suojaus kattaa myös muokkaamisen hallintanäkymissä: **Profiili**, **Insuliiniasetukset**, **Tilapäinen tavoite** ja **Pikalaskuri**. Jos asetuksesi on lukittu, nämä näkymät avautuvat **vain luku -tilassa**:

- Voit selata merkintöjä ja aktivoida (**▶ Aktivoi**) tai käyttää niitä.
- **Lisää / Muokkaa / Kloonaa / Poista** -painikkeet ovat **piilossa**. Vain yläpalkin **✏️-kynäkuvake** näyttää, että voit avata muokkauksen lukituksen.

![Profiili-näkymä vain luku -tilassa – alareunassa vain Aktivoi, yläpalkissa kynäkuvake](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Lisää, muokkaa, kloonaa tai poista merkintä napauttamalla yläpalkin **✏️-kynäkuvaketta** ja syöttämällä asetusten salasanasi (tai käytä biometriikkaa). Painikkeet tulevat näkyviin.

Jos sinun ei tarvitse suojata asetuksiasi, voit poistaa asetusten suojauksen käytöstä kohdassa **Asetukset → Suojaus**.
```

---

(v4changes-active-insulin)=
## Käytössä olevaa insuliinia ei voi muokata

**AAPS** v3:ssa pystyit muuttamaan käyttämäsi insuliinin DIA-arvoa milloin tahansa.

**AAPS** v4:ssä insuliini, jonka kohdalla on merkintä **AKTIIVINEN** näkymässä **Hallinta → Insuliiniasetukset**, näkyy harmaana: et voi muokata tai poistaa sitä.

Kun päivität, **AAPS** säilyttää insuliinin ja DIA:n, jotka v3:n profiilin vaihtoihin on jo tallennettu. Jos se löytää vanhempia merkintöjä, joiden insuliini on tiedossa mutta DIA ei, se käyttää niille oletus-DIA:ta ja näyttää kerran viestin, esimerkiksi *Vanhemmissa merkinnöissä ei ollut insuliinin vaikutusaikaa, joten insuliinille Lyumjev käytettiin 9,0 tunnin kestoa. Tarkista insuliiniasetuksesi — jo siirrettyjä merkintöjä ei päivitetä jälkikäteen.* Tarkista insuliiniasetuksesi, kun näet viestin.

Kun [tuot asetukset](#ExportImportSettings-import-from-aaps-3), jotka on viety **AAPS** 3.x:stä, kyseisen varmuuskopion insuliinia ei tuoda. Tarkista tuonnin jälkeen insuliini, jossa on merkintä **AKTIIVINEN**, kohdassa **Hallinta → Insuliiniasetukset**.

```{admonition} What you need to do
:class: important
Jos haluat muuttaa DIA:ta tai huippua, lisää uusi insuliini **+**-painikkeella, säädä sitä, tallenna se ja aktivoi se (**▶ Aktivoi**). Katso [Käytössä olevan insuliinin vaihtaminen](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## AAPSClientin etäohjaus vaatii pariksi yhdistämisen

**AAPS** v3:ssa **AAPSClient** ohjasi **AAPS**:ää kirjoittamalla careportal-hoitoja Nightscoutiin, eikä se pystynyt annostelemaan bolusta.

**AAPS** v4:ssä client ja pääpuhelin **yhdistetään pariksi** kerran, ja jokainen komento allekirjoitetaan. Pääpuhelin tarkistaa ja vahvistaa jokaisen komennon, ja client voi nyt myös annostella boluksen.

- Jokaisella clientilla on **[rooli](#client-master-control-roles)**, joka rajoittaa, mitä se saa tehdä.
- Suoraan Nightscoutiin (verkkosivustolla, muissa sovelluksissa) kirjoitettuja hoitoja ja muutoksia ei enää oteta käyttöön, katso [Pääpuhelin vain lähettää tietoja Nightscoutiin](#v4changes-nightscout-upload-only).
- Jokainen client saa **[oman Nightscout-käyttötunnisteen](#client-master-control-own-token)**, jossa on vain sen tarvitsemat oikeudet.

```{admonition} What you need to do
:class: important
Kytke pääpuhelimessa päälle **Salli client-ohjaus** (se on oletuksena pois). Yhdistä jokainen **AAPSClient** pariksi pääpuhelimen kanssa: katso [Master ↔ Client -ohjaus](#client-master-control). Kun pääpuhelimessa on admin-käyttötunniste, pääpuhelin näyttää QR-koodin, joka määrittää clientin ja yhdistää sen pariksi yhdellä skannauksella. Jos syötit aiemmin hoitoja Nightscout-verkkosivustolla, syötä ne nyt sen sijaan pariksi yhdistetyllä clientilla.
```

---

(v4changes-nightscout-upload-only)=
## Pääpuhelin vain lähettää tietoja Nightscoutiin

{bdg-info}`AAPS 4.0.2+`

**AAPS** 4.0.1:een asti saatoit valita NSClient-asetuksissa, mitä **AAPS** lähettää Nightscoutiin ja mitä se ottaa sieltä. Kun client-ohjaus oli päällä, pääpuhelin oli *kovennetussa tilassa* eikä ottanut muutoksia Nightscoutista.

**AAPS** 4.0.2:sta alkaen pääpuhelin toimii vain tällä tavalla:

- Pääpuhelin **lähettää** kaikki tietonsa Nightscoutiin, myös verensokerin. Asetukset ”**Lähetä tiedot NS:ään**”, ”**Lähetä verensokeritiedot NS:ään**” (verensokerilähteessä), kaikki ”**Vastaanota ... NS:stä**” -asetukset ja ”**Käytä websocketeja**” on poistettu.
- Se ottaa Nightscoutista vain verensokerin (kun sen verensokerilähde on **NSClient BG**), ruokaluettelon ja **täyden synkronoinnin** tiedot. Nightscout-verkkosivustolla tai muissa sovelluksissa tehtyjä hoitoja, tilapäisiä tavoitteita, profiilimuutoksia, käyttötilan muutoksia ja poistoja ei oteta käyttöön.
- **Salli client-ohjaus** on oletuksena **pois**, myös yksinkertaisessa tilassa. Se on kohdassa **Hallinta → Valtuutetut clientit** ja NSClient-asetusten kohdassa **Etäohjaus**. Jos pääpuhelimessa on jo pariksi yhdistettyjä clienteja, se pysyy päällä.
- Pääpuhelin pitää websocketin auki vain, kun **Salli client-ohjaus** on päällä tai sen verensokerilähde on Nightscout. Muuten se tarkistaa Nightscoutin 5 minuutin välein, eikä Nightscoutin hälytyksiä ja tiedotteita näytetä.
- **Täysi synkronointi** ottaa vain tiedot, jotka **AAPS**-master on kirjoittanut Nightscoutiin. Muiden sovellusten tietoja ja vanhan Nightscout API v1:n kautta kirjoitettuja tietoja (esimerkiksi **NSClient (v1)** tai Nightscoutin profiilieditori) ei oteta. Jos haluat ottaa kaiken kerran, laita tyhjä tiedosto nimeltä `full_sync_all` kansioon `AAPS/extra` ennen kuin käynnistät toiminnon **Täysi synkronointi**. Katso [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode).
- **AAPSClient** ottaa kaiken Nightscoutista, kuten ennenkin.

Päivityksen jälkeen **AAPS** ja **AAPSClient** näyttävät kerran ilmoituksen, joka selittää muutoksen. Uusi asennus ei näytä sitä.

```{admonition} What you need to do
:class: important
Jos olet aiemmin syöttänyt hoitoja, tilapäisiä tavoitteita tai profiilimuutoksia Nightscout-verkkosivustolla tai muissa sovelluksissa, käytä sen sijaan pariksi yhdistettyä **AAPSClientia**: kytke pääpuhelimessa päälle **Salli client-ohjaus** ja yhdistä client pariksi, katso [Master ↔ Client -ohjaus](#client-master-control).
```

---

(v4changes-food-sync)=
## Ruoka jaetaan Nightscoutin kautta

{bdg-info}`AAPS 4.0.2+`

**AAPS** 4.0.1:een asti ruokaluettelo tuli Nightscoutista vain toiminnolla **Täysi synkronointi**, eikä **AAPS**:ssä tehty ruokamuutos mennyt Nightscoutiin.

**AAPS** 4.0.2:sta alkaen:

- Nightscoutissa lisätty tai muutettu ruoka tulee **AAPS**:ään ilman **täyttä synkronointia**.
- Pääpuhelin lähettää ruokamuutoksensa Nightscoutiin. Se on ainoa puhelin, joka kirjoittaa ruokia Nightscoutiin.
- Pariksi yhdistetty **AAPSClient**, jonka rooli on **Omainen** tai korkeampi, muuttaa ruokia pääpuhelimen kautta samalla tavalla kuin muitakin tietoja. Kun clientia ei ole yhdistetty pariksi, se ei saa yhteyttä pääpuhelimeen tai sillä on alempi rooli, sen ruokaluettelo on vain luku -tilassa.
- Ruoka, joka poistetaan Nightscoutissa (ei **AAPS**:ssä), voi jäädä pääpuhelimeen. Poista ruoat **AAPS**:ssä.
- **AAPS** vaatii Nightscoutin version **15.0.9** tai uudemman. Jos Nightscout on vanhempi, **AAPS**:ssä tehty muutos voi epäonnistua, jos ruoka on luotu Nightscoutin ruokaeditorissa, ja ruokaeditori näyttää edelleen ruoat, jotka **AAPS** on poistanut. **AAPS** näyttää silloin ilmoituksen *”Nightscout … ei ole tuettu”*. Synkronointi jatkuu.

```{admonition} What you need to do
:class: important
Päivitä Nightscout-sivustosi versioon 15.0.9 tai uudempaan ennen kuin päivität **AAPS**:n, katso [sivustosi päivittäminen](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Päällekkäiset verensokeritiedot vaihtavat nyt loopin Low Glucose Suspend -tilaan

Kun **AAPS** saa saman verensokerilukeman kahdesti (punainen varoitusmerkki alapalkin verensokerilähteen pikakuvakkeessa), se ei pysty laskemaan trendiäsi luotettavasti, joten se lopettaa korjausinsuliinin antamisen.

**AAPS** v3:ssa tämä tapahtui huomaamatta taustalla: looppisi näkyi edelleen tilassa **Closed Loop**, vaikka se ei enää pystynyt korjaamaan.

**AAPS** v4:ssä muutos näkyy. Closed loop vaihdetaan **Low Glucose Suspend** -tilaan, ja loop-ikkuna kertoo syyn: *"LGS-tila verensokerilähteen kaksoisarvojen vuoksi"*. **AAPS** voi edelleen pienentää tai keskeyttää basaalisi suojatakseen sinua matalilta verensokereilta.

```{admonition} What you need to do
:class: important
Etsi ja poista päällekkäiset lukemat – katso [Verensokerin varoitusmerkki](#aaps-screens-bg-warning-sign).

Kun ne on poistettu, **AAPS** pysyy **Low Glucose Suspend** -tilassa. Se ei palaa itsestään **Closed Loop** -tilaan: napauta päänäkymän verensokeriympyrää ja valitse uudelleen **Closed Loop**.
```

---

(v4changes-tidepool)=
## Tidepool: tiedot näkyvät nyt laitenimellä AAPS

**AAPS** v3:ssa [Tidepooliin](../SettingUpAaps/Tidepool.md) lähetetyt tiedot näkyivät Tidepoolissa toisella laitenimellä.

**AAPS** v4:ssä tiedot näkyvät laitenimellä **AAPS**. Päivityksen jälkeen **AAPS** aloittaa Tidepoolissa uuden tietojoukon. Vanhemmat tietosi jäävät Tidepooliin vanhalle laitenimelle.

```{admonition} What you need to do
:class: important
Yleensä mitään ei tarvitse tehdä: uudet tiedot näkyvät yksinkertaisesti nimellä **AAPS**.

**Älä** suorita toimintoa ”**Täysi synkronointi**”, kun vanhat tiedot ovat vielä Tidepoolissa: samat tiedot olisivat silloin siellä kahteen kertaan. Jos haluat kaikki tietosi uudelle nimelle, käytä ensin [Tidepool-näkymän](#tidepool-menu) ”**Poista kaikki tiedot**” -painiketta (se poistaa myös **AAPS**:n lataamat vanhat tiedot) ja suorita sitten ”**Täysi synkronointi**”. Vain ne tiedot, jotka ovat vielä tallessa puhelimesi **AAPS**:ssä, voidaan lähettää uudelleen.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
