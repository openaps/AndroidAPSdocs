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
- Nightscout-sivustosi on tuettava **API v3** -rajapintaa (Nightscout 15 tai uudempi). From **AAPS** 4.0.2 it must be Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).
- Websocketit ovat **pakollisia** etäohjauksessa **AAPSClient**ista, molemmissa puhelimissa. From **AAPS** 4.0.2 there is no setting for them, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Data that **NSClient (v1)** wrote to Nightscout is not taken by **Full sync**, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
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

When you [import settings](#ExportImportSettings-import-from-aaps-3) exported from **AAPS** 3.x, the insulin of that backup is not imported. After the import, check the insulin marked **ACTIVE** in **Manage → Insulin settings**.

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
- Treatments and changes typed directly into Nightscout (the website, other apps) are no longer applied, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Jokainen client saa **[oman Nightscout-käyttötunnisteen](#client-master-control-own-token)**, jossa on vain sen tarvitsemat oikeudet.

```{admonition} What you need to do
:class: important
On the main phone, turn on **Allow client control** (it is off by default). Pair each **AAPSClient** with the main phone: see [Master ↔ Client control](#client-master-control). Kun pääpuhelimessa on admin-käyttötunniste, pääpuhelin näyttää QR-koodin, joka määrittää clientin ja yhdistää sen pariksi yhdellä skannauksella. Jos syötit aiemmin hoitoja Nightscout-verkkosivustolla, syötä ne nyt sen sijaan pariksi yhdistetyllä clientilla.
```

---

(v4changes-nightscout-upload-only)=
## The main phone only uploads to Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 you could choose in the NSClient settings what **AAPS** uploads to Nightscout and what it takes from it. While client control was on, the main phone was in *hardened mode* and took no changes from Nightscout.

From **AAPS** 4.0.2 this is the only way the main phone works:

- The main phone **uploads** all its data to Nightscout, BG included. The settings "**Upload data to NS**", "**Upload BG data to NS**" (in the BG source), all "**Receive ... from NS**" settings and "**Use websockets**" are removed.
- It takes from Nightscout only BG (when **NSClient BG** is its BG source), the food list, and the data of a **Full sync**. Treatments, temp targets, profile changes, running mode changes and deletes made on the Nightscout website or in other apps are not applied.
- **Allow client control** is **off** by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings under **Remote control**. A main phone that already has paired clients keeps it on.
- The main phone keeps a websocket open only while **Allow client control** is on or Nightscout is its BG source. Otherwise it checks Nightscout every 5 minutes, and Nightscout alarms and announcements are not shown.
- **Full sync** takes only the data that an **AAPS** master wrote to Nightscout. Data from other apps, and data written through the old Nightscout API v1 (for example by **NSClient (v1)** or the Nightscout profile editor), is not taken. To take everything once, put an empty file named `full_sync_all` in `AAPS/extra` before you start **Full sync**. See [What the master takes from Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** takes everything from Nightscout, as before.

After the update, **AAPS** and **AAPSClient** show a notification once that explains the change. A new install does not show it.

```{admonition} What you need to do
:class: important
If you used to enter treatments, temp targets or profile changes on the Nightscout website or in other apps, use a paired **AAPSClient** instead: turn on **Allow client control** on the main phone and pair the client, see [Master ↔ Client control](#client-master-control).
```

---

(v4changes-food-sync)=
## Food is shared through Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 the food list came from Nightscout only with a **Full sync**, and a food change made in **AAPS** did not go to Nightscout.

From **AAPS** 4.0.2:

- A food that is added or changed in Nightscout comes to **AAPS** without a **Full sync**.
- The main phone uploads its food changes to Nightscout. It is the only phone that writes food to Nightscout.
- A paired **AAPSClient** with the role **Caregiver** or higher changes food through the main phone, as it changes the other records. When the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only.
- A food that is deleted in Nightscout (not in **AAPS**) can stay on the main phone. Remove foods in **AAPS**.
- **AAPS** needs Nightscout **15.0.9** or newer. With an older Nightscout, a change from **AAPS** can fail for a food that was made in the Nightscout food editor, and the food editor still shows foods that **AAPS** removed. **AAPS** then shows the notice *"Nightscout … is not supported"*. The synchronization continues.

```{admonition} What you need to do
:class: important
Update your Nightscout site to version 15.0.9 or newer before you update **AAPS**, see [updating your site](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Päällekkäiset verensokeritiedot vaihtavat nyt loopin Low Glucose Suspend -tilaan

Kun **AAPS** saa saman verensokerilukeman kahdesti (punainen varoitusmerkki alapalkin verensokerilähteen pikakuvakkeessa), se ei pysty laskemaan trendiäsi luotettavasti, joten se lopettaa korjausinsuliinin antamisen.

**AAPS** v3:ssa tämä tapahtui huomaamatta taustalla: looppisi näkyi edelleen tilassa **Closed Loop**, vaikka se ei enää pystynyt korjaamaan.

**AAPS** v4:ssä muutos näkyy. Closed loop vaihdetaan **Low Glucose Suspend** -tilaan, ja loop-ikkuna kertoo syyn: *"LGS-tila verensokerilähteen kaksoisarvojen vuoksi"*. **AAPS** voi edelleen pienentää tai keskeyttää basaalisi suojatakseen sinua matalilta verensokereilta.

```{admonition} What you need to do
:class: important
Etsi ja poista päällekkäiset lukemat – katso [Verensokerin varoitusmerkki](#aaps-screens-bg-warning-sign).

Kun ne on poistettu, **AAPS** pysyy **Low Glucose Suspend** -tilassa. Se ei palaa itsestään **Closed Loop** -tilaan: paina loop-kuvaketta pitkään ja valitse uudelleen **Closed Loop**.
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
