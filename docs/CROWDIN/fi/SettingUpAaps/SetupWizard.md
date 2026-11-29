# AAPS:n ohjattu käyttöönotto

```{contents} In this page
:backlinks: entry
:depth: 2
```

Kun käynnistät **AAPS**:n ensimmäisen kerran, ”**Ohjattu käyttöönotto**” opastaa sinua, jotta voit tehdä sovelluksen kaikki perusmääritykset nopeasti yhdellä kertaa. **Ohjattu käyttöönotto** opastaa sinua, jotta et unohda mitään tärkeää. Esimerkiksi **käyttöoikeusasetukset** ovat olennaisia, jotta **AAPS** on määritetty oikein.

Kaikkea ei kuitenkaan tarvitse määrittää valmiiksi heti ensimmäisellä kerralla, kun käytät **Ohjattua käyttöönottoa**, vaan voit helposti poistua siitä ja palata siihen myöhemmin. **Ohjatun käyttöönoton** jälkeen määrityksiä voi optimoida tai muuttaa kolmella tavalla. Niistä kerrotaan seuraavassa osiossa. Voit siis hyvin ohittaa joitakin ohjatun käyttöönoton kohtia ja määrittää ne helposti myöhemmin.

**Ohjatun käyttöönoton** aikana ja heti sen jälkeen et ehkä huomaa **AAPS**:ssä merkittäviä näkyviä muutoksia. Jotta voit ottaa **AAPS**-loopin käyttöön, sinun on edettävä **tehtävien** mukaan ja otettava toiminnot käyttöön yksi kerrallaan. Aloitat **tehtävän 1** ohjatun käyttöönoton lopussa. Sinä hallitset **AAPS**:ää, ei toisin päin.

```{admonition} Preview Objectives
:class: note
Jos haluat tietää, miten tehtävät rakentuvat, lue [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md), mutta palaa sitten tänne ja käy ohjattu käyttöönotto läpi ensin.

```

Kokemuksesta tiedämme, että aloittelijat painostavat usein itseään ottamaan **AAPS**:n käyttöön mahdollisimman nopeasti. Se voi johtaa turhautumiseen, koska opittavaa on paljon.

Käytä siis aikaa loopin määrittämiseen: hyvin toimivan **AAPS**-loopin hyödyt ovat valtavat.

```{admonition} Ask for Help
:class: note
Jos dokumentaatiossa on virhe tai sinulla on parempi idea jonkin asian selittämiseen, voit pyytää apua yhteisöltä, kuten kohdassa [Yhteydenpito muihin käyttäjiin](../GettingHelp/WhereCanIGetHelp.md) kerrotaan.
```
## Tervetuloviesti

Kun ohjattu käyttöönotto avautuu, se tervehtii sinua lyhyellä tervetuloviestillä ja näyttää heti näytön alareunassa ”**Käyttöoikeuksia tarvitaan**” -paneelin (katso seuraava osio).

Kun olet myöntänyt käyttöoikeudet, paneeli sulkeutuu ja tervetulonäyttöön tulee ”**Seuraava**”-painike. Jatka painamalla ”**Seuraava**”:

![Tervetuloa](../images/setup-wizard/Wizard-Welcome.png)

## Tarvittavat käyttöoikeudet

**AAPS** tarvitsee muutamia käyttöoikeuksia toimiakseen oikein. Ohjattu käyttöönotto kokoaa ne yhteen ”**Käyttöoikeuksia tarvitaan**” -paneeliin, ja jokaisella on oma ”**Myönnä**”-painikkeensa. Myönnä ne yksi kerrallaan – kunkin kohdan vieressä oleva kuvake muuttuu valintamerkiksi, kun se on tehty.

![Käyttöoikeudet](../images/setup-wizard/Wizard-Permissions.png)

### Akun optimointi

Älypuhelimen akun kulutus on otettava huomioon, koska akkujen suorituskyky on yhä melko rajallinen. Siksi älypuhelimesi Android-käyttöjärjestelmä rajoittaa sitä, kuinka paljon sovellukset saavat toimia ja käyttää suoritinaikaa ja siten akkua.

**AAPS**:n on kuitenkin toimittava säännöllisesti, _esim._ jotta se voi vastaanottaa glukoosilukemat muutaman minuutin välein ja päättää sitten algoritmin avulla määritystesi perusteella, miten glukoositasoihisi reagoidaan. Siksi se on suljettava akun optimoinnin ulkopuolelle.

Paina ”**Akun optimointi**” -kohdan vieressä ”**Myönnä**” ja valitse sitten ”Let app always run in background?” -valintaikkunassa ”**Salli**”:

![Taustalla toimimisen salliminen](../images/setup-wizard/Wizard-Permissions-Battery.png)

(SetupWizard-StoragePermission)=

### AAPS-hakemisto

**AAPS**:n on tallennettava asetuksensa ja lokitietonsa älypuhelimesi pysyvään tallennustilaan. Pysyvä tallennustila tarkoittaa, että tiedot ovat käytettävissä myös älypuhelimen uudelleenkäynnistyksen jälkeen. Muut tiedot yksinkertaisesti katoavat, koska niitä ei tallenneta pysyvään tallennustilaan.

Paina ”**AAPS-kansio**” -kohdan vieressä ”**Myönnä**”. Tämä avaa puhelimesi tiedostojärjestelmän, ja voit valita, mihin **AAPS** tallentaa tietonsa.

```{tip}
AAPS-oletushakemiston valitsemista suositellaan.</br>
**Älä** valitse AAPS-hakemiston alihakemistoa.
```

Oletushakemisto on **AAPS**, mutta voit käyttää mitä tahansa haluamaasi erillistä hakemistoa. Luo hakemisto tarvittaessa, siirry siihen ja valitse ”**USE THIS FOLDER**”:

![Kansion valinta](../images/setup-wizard/Wizard-Permissions-Directory.png)

Vahvista painamalla ”**ALLOW**”, että haluat antaa **AAPS**:lle pääsyn valittuun hakemistoon:

![Kansion käyttöoikeuden salliminen](../images/setup-wizard/Wizard-Permissions-Directory-Allow.png)

### Ilmoitukset

Android vaatii sovelluksille erityisen käyttöoikeuden, jos ne haluavat lähettää sinulle ilmoituksia.

On hyvä, että ilmoitukset voi poistaa käytöstä _esim._ sosiaalisen median sovelluksista, mutta on välttämätöntä, että sallit **AAPS**:n lähettää sinulle ilmoituksia.

Paina ”**Ilmoitukset**” -kohdan vieressä ”**Myönnä**” ja valitse järjestelmän kehotteessa ”**Salli**”:

![Ilmoitusten salliminen](../images/setup-wizard/Wizard-Permissions-Notifications.png)

### Hälytykset ja muistutukset

**Android 14:ssä ja uudemmissa** **AAPS** tarvitsee ”**Hälytykset ja muistutukset**” -käyttöoikeuden, jotta hälytykset voivat herättää näytön, kun **AAPS** on taustalla, ja jotta muistutukset (esimerkiksi **Automaatio**-toiminnosta) tulevat ajallaan.

Tämä kohta näkyy vain silloin, kun sitä tarvitaan. Kun **AAPS** on suljettu akun optimoinnin ulkopuolelle (katso yllä), Android myöntää tarkat hälytykset automaattisesti ja kohta katoaa. Jos kohta on edelleen luettelossa, paina ”**Hälytykset ja muistutukset**” -kohdan vieressä ”**Myönnä**”. Tämä avaa **AAPS**:n järjestelmäasetusnäytön; ota kytkin käyttöön ja palaa **AAPS**:ään. Android 13:ssa ja vanhemmissa tätä kohtaa ei näytetä, eikä mitään tarvitse tehdä.

Kun kaikissa käyttöoikeuksissa näkyy valintamerkki (kolme, tai Android 14:ssä ja uudemmissa neljä), ”**Käyttöoikeuksia tarvitaan**” -paneeli sulkeutuu itsestään ja voit jatkaa painamalla tervetulonäytössä ”**Seuraava**”.

(setup-wizard-bluetooth-battery-optimisation)=
### Bluetoothin akun optimointi

```{admonition} Extra Android setting, not part of the Wizard
:class: note
Seuraavat ovat Androidin lisämäärityksiä, jotka tehdään ohjatun käyttöönoton ulkopuolella. Tämä ei ole yksi yllä olevista ”Myönnä”-painikkeista, mutta se on tärkeää luotettavan pumppuyhteyden kannalta.
```

Androidin uudemmissa versioissa akun optimointi koskee myös järjestelmän Bluetooth-sovellusta.

Sen lisäksi, että poistat akun optimoinnin käytöstä **AAPS**:ltä, sinun on todennäköisesti poistettava se käytöstä myös Bluetooth-järjestelmäsovellukselta. Jos tätä ei tehdä, pumppuyhteys voi katkeilla ja aiheuttaa ongelmia.

***HUOMAA: xDripin dokumentaatiossa kerrotaan, miten tämä tehdään: [xDripin dokumentaatio](https://navid200.github.io/xDrip/docs/BluetoothBatteryOpt.html)***

Noudata näitä vaiheita Android 16:ssa; muissa versioissa näkymät poikkeavat hieman kuvakaappauksista:

1. Avaa Androidin asetukset, hae **Apps** ja avaa sovellusasetukset.

   ![settings_apps](../images/setup-wizard/settings_apps.png)

2. Näet sovellusasetukset, mutta luettelo on laajennettava, jotta kaikki sovellukset näkyvät: laajenna se napsauttamalla **Näytä kaikki sovellukset**.

   ![settings_apps](../images/setup-wizard/apps_not_expanded.png)

3. Koska Bluetooth-sovellus on järjestelmäsovellus, se on oletuksena piilotettu, joten järjestelmäsovellukset on tuotava näkyviin. Napsauta oikeassa yläkulmassa **kolmea pistettä** (⋮) (1). Napsauta sitten **Show system** (2).

   ![settings_apps](../images/setup-wizard/show_system.png)

4. Hae sovellus `Bluetooth` ja napsauta `Bluetooth` ja/tai `Legacy Bluetooth`. Jos molemmat ovat olemassa, tee toimenpide kummallekin.

   ***HUOMAA: `Bluetooth MIDI Service` voidaan turvallisesti jättää huomiotta, AAPS ei käytä sitä***

   ![settings_apps_1](../images/setup-wizard/apps_search_blue_13-14.png)    ![settings_apps_2](../images/setup-wizard/apps_search_blue_12.png)    ![settings_apps_3](../images/setup-wizard/apps_search_blue_15.png)

   1. Napsauta Android 12:ssa `Battery`, Android 13:ssa ja uudemmissa `App battery usage`.

   ![settings_apps_16](../images/setup-wizard/app_bluetooth.png)   ![settings_apps_12](../images/setup-wizard/app_bluetooth_12.png)

5. Valitse Android 12:ssa ja uudemmissa vaihtoehto `Rajoittamaton`. Android 15:ssä ja uudemmissa sinun on laajennettava asetus `Salli taustakäyttö`: napsauta tätä varten punaisella korostettua kohtaa ja viimeistele sitten vaiheen 6 mukaisesti.

   ![bluetooth_settings_apps_12](../images/setup-wizard/app_bluetooth_unrestricted_12-14.png)    ![bluetooth_settings_apps_15](../images/setup-wizard/app_bluetooth_allow_background.png)

6. Valitse Android 16:ssa `Rajoittamaton`

   ![settings_apps](../images/setup-wizard/app_bluetooth_allow_background_unrestrict.png)

## Käyttöoikeussopimus

Loppukäyttäjän käyttöoikeussopimuksessa on tärkeää tietoa **AAPS**:n käytön oikeudellisista näkökohdista. Lue se huolellisesti.

Jos et ymmärrä loppukäyttäjän käyttöoikeussopimusta tai et voi hyväksyä sitä, älä käytä **AAPS**:ää lainkaan!

Jos ymmärrät ja hyväksyt, paina ”**YMMÄRRÄN JA HYVÄKSYN**” -painiketta ja jatka ohjatun käyttöönoton ohjeiden mukaan:

![EULA](../images/setup-wizard/Wizard-EULA.png)

”**Seuraava**”-painike tulee näkyviin, kun olet hyväksynyt. Paina ”**Seuraava**”.

Seuraavassa näytössä, ”**Käyttöoikeudet**”, käyttöoikeudet luetellaan uudelleen. Kaikissa niissä pitäisi näkyä valintamerkki, koska myönsit ne alussa. Jos jokin puuttuu, paina sen vieressä ”**Myönnä**”. Jatka painamalla ”**Seuraava**”:

![Käyttöoikeudet myönnetty](../images/setup-wizard/Wizard-Permissions-Granted.png)

## Pääsalasana

Koska **AAPS**:n määritykset sisältävät arkaluonteisia tietoja (_esim._ Nightscout-palvelimesi käyttötunnisteen eli access tokenin), ne salataan salasanalla, jonka asetat tässä.

Ohjattu käyttöönotto näyttää tekstin ”**Salasanaa ei ole asetettu**”. Paina ”**Aseta**”:

![Pääsalasanaa ei ole asetettu](../images/setup-wizard/Wizard-MasterPassword-NotSet.png)

Tämä avaa ”**Suojaus**”-näkymän. Paina ”**Pääsalasana**” (näkyy tekstinä ”Salasanaa ei ole asetettu”):

![Suojaus](../images/setup-wizard/Wizard-Protection.png)

Kirjoita sama salasana molempiin kenttiin ja paina ”**OK**”:

![Salasana](../images/setup-wizard/Wizard-Password.png)

Palaa takaisin vasemman yläkulman nuolella. Ohjattu käyttöönotto näyttää nyt tekstin ”**Salasana asetettu!**”:

![Pääsalasana asetettu](../images/setup-wizard/Wizard-MasterPassword-Set.png)

```{admonition} Do not lose your Master Password
:class: danger
**ÄLÄ HUKKAA PÄÄSALASANAASI**. Kirjoita se muistiin _esim._ Google Driveen, joka on hyvä paikka, koska Google varmuuskopioi sen puolestasi. Älypuhelimesi tai tietokoneesi voi hajota, eikä sinulla ehkä ole ajantasaista kopiota. Jos unohdat pääsalasanasi, profiilimääritystesi ja **Tehtävät**-edistymisesi palauttaminen myöhemmin voi olla vaikeaa. Katso [Miten pääsalasanan voi nollata?](#FAQ-reset-master-password)
```

Kun olet valmis, siirry seuraavaan näkymään painamalla ”**Seuraava**”.

(setup-wizard-import-settings)=
## Asetusten tuonti

Tämä näyttö näytetään vain, jos **AAPS** löytää **AAPS**-hakemistosta aiemmin viedyt asetukset (”Tallennettuja asetuksia löytyi”), esimerkiksi kun asennat sovelluksen uudelleen tai siirryt uuteen puhelimeen.

- Jos haluat palauttaa aiemmat määrityksesi, paina ”**Tuo asetukset**” – katso [Asetusten vienti ja tuonti](../Maintenance/ExportImportSettings.md). Onnistuneen tuonnin jälkeen ohjattu käyttöönotto sulkeutuu: tuodut asetukset korvaavat jäljellä olevat vaiheet.
- Jos haluat aloittaa uusilla määrityksillä, paina ”**Seuraava**” ja jatka ohjattua käyttöönottoa.

![Asetusten tuonti](../images/setup-wizard/Wizard-ImportSettings.png)

## Yksiköt (mg/dL <-> mmol/L)

Valitse, ovatko glukoosiarvosi yksikössä mg/dL vai mmol/L, ja paina sitten ”**Seuraava**”-painiketta:

![Yksiköt](../images/setup-wizard/Wizard-Units.png)

## Näyttöasetukset

Tässä asetat sensorin glukoosinäytölle rajat ”**ALARAJA**” ja ”**YLÄRAJA**”. Näiden kahden rajan väliset glukoosiarvot näytetään tavoitealueella oleviksi. Voit toistaiseksi jättää oletusarvot (72 ja 180 mg/dL) ja muuttaa niitä myöhemmin.

Valitsemasi arvot vaikuttavat vain kuvaajan esitykseen, eivät mihinkään muuhun.

Glukoositavoitteesi _esim._ määritetään erikseen profiilissasi.

Alue, jolta TIR (aika tavoitealueella) analysoidaan, määritetään erikseen raportointipalvelimessasi.

Säädä rajoja tarvittaessa ”−”- / ”+”-painikkeilla ja paina sitten ”**Seuraava**”-painiketta:

![Näyttöasetukset](../images/setup-wizard/Wizard-Display.png)

(SetupWizard-synchronization-with-the-reporting-server-and-more)=
## Viestintä

”**Viestintä**”-näkymässä luetellaan lisäosat, joilla tietojasi ladataan, synkronoidaan ja lähetetään:

- **SMS-viestintä** – **AAPS**:n etäohjaus SMS-komennoilla
- **NSClientV3** – synkronoi tietosi Nightscoutin kanssa v3-API:n kautta
- **Tidepool** – lähettää tiedot Tidepooliin
- **xDrip** – lähettää tiedot xDripiin
- **Open Humans** – lähetä ja lahjoita diabetestietosi tieteellisiin hankkeisiin
- **Wear** – **AAPS**:n seuranta ja ohjaus Wear OS -kellosta
- **Ulkoiset kumppanisovellukset** – tietojen lähetys erilaisiin ulkoisiin sovelluksiin
- **Garmin** – yhteys Garmin-laitteeseen

![Viestintä](../images/setup-wizard/Wizard-Communication.png)

Vieritä alas nähdäksesi luettelon loppuosan:

![Lisää Communication-lisäosia](../images/setup-wizard/Wizard-Communication-More.png)

Voisit määrittää useita näistä jo nyt, mutta ensimmäisellä kerralla keskitymme vain raportointipalvelimeen. Jos et pysty määrittämään sitä tällä hetkellä, ohita se toistaiseksi – voit määrittää sen myöhemmin.

Tässä esimerkissä käytämme raportointipalvelimena Nightscoutia. Ota ”**NSClientV3**” käyttöön valitsemalla sen oikealla puolella oleva valintaruutu. Tidepoolin kanssa se on vielä yksinkertaisempaa, koska tarvitset vain omat kirjautumistietosi.

Kun se on käytössä, määritä se painamalla NSClientV3:n alla ”**Asetukset**”:

![NSClientV3](../images/setup-wizard/Wizard-Communication-NSClient.png)

Tässä määrität Nightscout-raportointipalvelimen. NSClientV3:n asetukset näytetään yhtenä vieritettävänä sivuna:

![NSClientV3:n asetukset](../images/setup-wizard/Wizard-NSClientV3.png)

Paina ”**Nightscout URL**” ja kirjoita oman Nightscout-palvelimesi osoite (URL, jonka olet itse määrittänyt tai jonka palveluntarjoajasi on antanut sinulle). Vahvista painamalla ”**OK**”.

Paina ”**Nightscoutin käyttötunniste**” ja kirjoita Nightscout-palvelimesi käyttötunniste (access token). Ilman tätä käyttötunnistetta yhteys ei toimi. Jos sinulla ei vielä ole sitä, katso raportointipalvelimen määrittämistä koskeva dokumentaatio.

Jätä ”**Käytä websocketeja**” käyttöön, jotta yhteys Nightscoutiin toimii reaaliajassa. Websocket-yhteys on **pakollinen** etäohjauksessa **AAPSClient**-sovelluksesta, molemmissa puhelimissa.

Muut osiot voi toistaiseksi jättää oletusasetuksiin. Ne kuvataan tässä, jotta tiedät myöhemmin, mistä ne löytyvät:

**Hälytysasetukset** – Nightscoutin hälytykset, tiedotteet ja vanhojen tietojen raja-arvot. Jätä kytkimet toistaiseksi pois päältä; avaamme ne vain, jotta tiedät näistä vaihtoehdoista.

**Yhteysasetukset** – valitse, miten tiedot siirretään. Omaisten on otettava käyttöön ”**Käytä mobiilidataa**”, muuten hoidettavan henkilön (_esim._ lapsen) puhelin ei voi ladata tietoja Wi-Fi-verkon kantaman ulkopuolella, _esim._ koulumatkalla. Muut käyttäjät voivat poistaa matkapuhelinverkon kautta tapahtuvan siirron käytöstä säästääkseen dataa tai akkua. Jos olet epävarma, jätä kaikki käyttöön.

![Yhteysasetukset](../images/setup-wizard/Wizard-NSClientV3-Connection.png)

**Lisäasetukset** – ota käyttöön ”**Kirjaa sovelluksen käynnistys**”, jos haluat nähdä Nightscoutissa, milloin sovellus käynnistyy uudelleen (hyödyllistä omaisille). Pidä ”**Luo tiedotteet virheistä**” ja ”**Luo tiedotteet hiilihydraattitarpeesta**” käytössä. Jätä ”**Käytä hidasta synkronointia**” pois päältä; sitä tarvitaan vain, jos Nightscout-palvelin käsittelee suuria tietomääriä hitaasti.

![Lisäasetukset](../images/setup-wizard/Wizard-NSClientV3-Advanced.png)

Palaa lisäosien luetteloon ja siirry seuraavaan näkymään painamalla ”**Seuraava**”.

## Client-ohjaus

**AAPS**-versiosta 4 alkaen **AAPSClient**-sovellusta käyttävät client-laitteet voidaan **yhdistää pariksi** tämän puhelimen (**master**) kanssa, ja ne voivat ohjata sitä Nightscoutin kautta lähetetyillä allekirjoitetuilla komennoilla. Tämä on uusi suositeltu tapa ohjata **AAPS**:ää etänä – katso täydellinen selitys ja käyttöönotto kohdasta [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md).

Tässä näytössä sinun ei tarvitse nyt määrittää mitään; voit yhdistää client-laitteita milloin tahansa myöhemmin kohdasta **Hallinta → Valtuutetut clientit**. Siellä lisäät client-laitteen **QR-koodilla** (se määrittää Nightscoutin myös client-laitteeseen) tai **PIN-koodilla** ja annat sille **roolin**.

- ”**Valtuutetut clientit**” – hallitse yhdistettyjä client-laitteita, joilla on lupa ohjata tätä master-puhelinta.
- ”**Tietojen vastaanotto Nightscoutista**” – suoraan Nightscoutiin syötettyjen hoitojen ja tietojen hyväksyminen (vanha, vähemmän turvallinen tapa) on nyt oletuksena pois päältä. Avaa nämä asetukset vain, jos tarvitset sitä edelleen, _esim._ tietojen syöttämiseen Nightscoutin tai kolmannen osapuolen sovellusten kautta.

Kun client-ohjaus on jo käytössä – [yksinkertaisessa tilassa](#preferences-simple-mode) aina – tämä puhelin on [kovennetussa tilassa](#client-master-control-hardened-mode): se ottaa muutoksia vastaan vain yhdistetyiltä client-laitteilta, joten näytössä selitetään kovennettu tila eikä tarjota ”**Tietojen vastaanotto Nightscoutista**” -asetuksia.

![Client-ohjaus](../images/setup-wizard/Wizard-ClientControl.png)

”**Tietojen vastaanotto Nightscoutista**” avaa ”**Synkronointi**”-asetukset, joissa jokaisella Nightscoutista vastaanotettavalla tietotyypillä on oma kytkimensä:

![Tietojen vastaanotto Nightscoutista -asetukset](../images/setup-wizard/Wizard-ClientControl-Synchronization.png)

Siirry seuraavaan näkymään painamalla ”**Seuraava**”.

(setup-wizard-instance-name)=
## Kuka käyttää tätä puhelinta?

Tässä kirjoitat tätä puhelinta käyttävän henkilön nimen. Sen avulla tämä **AAPS**-instanssi erotetaan muista raporteissa ja synkronoinnissa, esimerkiksi jos perheessäsi kaksi lasta käyttää **AAPS**:ää. Nimeä käytetään myös vietyjen asetustiedostojen nimissä, ja se näytetään kellossa.

Se voi olla mitä tahansa. Voit muuttaa sitä myöhemmin kohdassa **Asetukset → Yleiset → Instanssin nimi**.

Siirry seuraavaan näkymään painamalla ”**Seuraava**”.

![Nimi](../images/setup-wizard/Wizard-Name.png)

## Potilastyyppi

Tässä valitset ”Potilastyyppi” -asetuksen. Se on tärkeä, koska **AAPS**-ohjelmistossa on potilaan iän mukaan erilaiset rajat. Tämä on tärkeää turvallisuussyistä.

Tässä määrität myös aterialle **suurimman sallitun boluksen**. Se on suurin bolus, jonka tarvitset tavallisten aterioidesi kattamiseen. Se on turvaominaisuus, joka auttaa välttämään vahingossa tapahtuvan insuliinin yliannostelun, kun annat ateriabolusta.

Toinen raja on periaatteeltaan samanlainen, mutta se koskee odottamaasi suurinta hiilihydraattimäärää.

Kun olet asettanut nämä arvot, siirry seuraavaan näkymään painamalla ”**Seuraava**”:

![Potilas](../images/setup-wizard/Wizard-PatientType.png)

## Insuliini

Tässä määrität pumpussasi käytettävän insuliinin. Uusissa insuliiniprofiileissa **DIA:n on oltava vähintään 5 h**.

Avaa insuliinieditori painamalla ”**Insuliini**”-painiketta:

![Insuliini](../images/setup-wizard/Wizard-Insulin.png)

Editorissa voit antaa insuliinille **lempinimen** ja asettaa sen **Huippu**-arvon (minuutteina) ja **DIA**-arvon (tunteina). Nopein tapa on ladata valmis esiasetus kohdasta ”**Lataa huippuaika lähteestä**” – valitse **Novorapid**, **Fiasp** tai **Lyumjev** – jolloin huippu täytetään puolestasi. Alareunan kuvaaja näyttää esikatselun tuloksena syntyvästä insuliinin vaikutuskäyrästä.

![Insuliinieditori](../images/setup-wizard/Wizard-Insulin-Novorapid.png)

Valitse insuliiniasi vastaava esiasetus, esimerkiksi **Fiasp**:

![Insuliini Fiasp](../images/setup-wizard/Wizard-Insulin-Fiasp.png)

```{admonition} Use your insulin brand's preset peak
:class: danger
Älä muuta huippua, ellet ole asiantuntija – yleensä esiasetusten arvot toimivat hyvin kullekin insuliinivalmisteelle.
```

Jos olet uusi **AAPS**-käyttäjä, aseta **DIA** 9 tuntiin – katso syy kohdasta [Insuliinin vaikutusaika (DIA) ja huippu](#Config-Builder-insulin-dia).

```{admonition} "Insulin configuration changed" dialog
:class: note
Jos yhdistetty client-laite (_esim._ toinen puhelin) on muuttanut insuliinimäärityksiä, näkyviin tulee valintaikkuna. Lataa sen muutokset painamalla **OK** tai jatka muokkaamista painamalla **Peruuta** (seuraava tallennuksesi korvaa sen muutokset).
```

![Insuliini muutettu](../images/setup-wizard/Wizard-Insulin-Changed.png)

Paina tallennuskuvaketta (oikeassa yläkulmassa) ja siirry sitten seuraavaan näkymään painamalla ”**Seuraava**”.

## Verensokerilähde

Tässä valitset, mistä **AAPS** saa glukoositietonsa. Lue [verensokerilähteesi](../Getting-Started/CompatiblesCgms.md) dokumentaatio.

Lähteitä on monia – vieritä luetteloa ja valitse käyttämäsi lähde:

![Verensokerilähde](../images/setup-wizard/Wizard-BGSource.png)

Kun valitset lähteen, sen kortti laajenee ja näyttää kaksi painiketta: ”**Asetukset**”, jolla säädetään tietojen vastaanottoa, ja ”**Avaa lisäosa**”, joka avaa lähteen oman näkymän. Alla olevassa esimerkissä on valittu **BYODA**. Joissakin lähteissä ei ole tässä vaiheessa mitään määritettävää, joten voit yleensä siirtyä suoraan seuraavaan näkymään:

![Verensokerilähteen asetukset](../images/setup-wizard/Wizard-BGSource-Settings.png)

Kun olet tehnyt valintasi, siirry seuraavaan näkymään painamalla ”**Seuraava**”.

(setup-wizard-profile)=
## Profiili

Nyt siirrymme ohjatun käyttöönoton hyvin tärkeään osaan.

Lue [profiileja](../SettingUpAaps/YourAapsProfile.md) koskeva dokumentaatio, ennen kuin yrität syöttää profiilisi tiedot seuraavassa näkymässä.

```{admonition} Working profile required - no exceptions here !
:class: danger
Tarkka profiili on välttämätön, jotta **AAPS** toimii turvallisesti.

Profiilisi on oltava määritetty ja käyty läpi lääkärisi kanssa, ja sen toimivuus on oltava osoitettu onnistuneilla basaalitason, ISF:n ja IC:n testeillä!

Jos robotti saa väärää syötettä, se epäonnistuu – johdonmukaisesti. **AAPS** voi toimia vain sille annettujen tietojen perusteella. Jos profiilisi on liian voimakas, vaarana on hypoglykemia, ja jos se on liian heikko, vaarana on hyperglykemia. 
```

Avaa profiilieditori painamalla ”**Profiili**”-painiketta:

![Profiili](../images/setup-wizard/Wizard-Profile.png)

Editori avautuu tyhjänä (”Ei tietueita”). Luo uusi profiili painamalla alareunan ”**+**”-painiketta:

![Tyhjä profiili](../images/setup-wizard/Wizard-Profile-Empty.png)

Tarvittaessa sinulla voi pidemmällä aikavälillä olla useita profiileja. Tässä luomme vain yhden.

```{admonition} Profile only for tutorial - not for your usage
:class: note
Tässä oleva esimerkkiprofiili näyttää vain, miten tiedot syötetään.

Sen ei ole tarkoitus olla tarkka tai hyvin optimoitu profiili, koska jokaisen ihmisen tarpeet ovat hyvin erilaiset.

Älä käytä sitä varsinaiseen looppaukseen!
```

Uudessa profiilissa (esimerkiksi ”**LocalProfile1**”) on neljä välilehteä: **IC**, **ISF**, **BAS** ja **TAV**. Nimeä profiili uudelleen painamalla profiilin nimen vieressä olevaa kynää. Täytä jokainen välilehti – välilehti pysyy punaisena ja näyttää virheilmoituksen, kunnes siinä on kelvolliset arvot:

![Uusi profiili, jossa on virheitä](../images/setup-wizard/Wizard-Profile-New-Error.png)

Paina ”**IC**” ja syötä [IC](#your-aaps-profile-insulin-to-carbs-ratio)-arvosi. Lisää aikajaksoja ”**+**”-painikkeella:

![IC](../images/setup-wizard/Wizard-Profile-IC.png)

Paina ”**ISF**” ja syötä [ISF-arvosi](#your-aaps-profile-insulin-sensitivity-factor):

![ISF](../images/setup-wizard/Wizard-Profile-ISF.png)

Paina ”**BAS**” ja syötä [basaaliarvosi](#your-aaps-profile-basal-rates):

![BAS](../images/setup-wizard/Wizard-Profile-BAS.png)

Paina ”**TAV**” ja syötä verensokerin tavoitearvosi.

Open loop -käytössä tämä tavoite voi olla laajempi alue, koska muuten **AAPS** ilmoittaa sinulle jatkuvasti, että tilapäistä basaalia tai jotakin muuta asetusta pitää muuttaa, mikä voi olla uuvuttavaa.

Myöhemmin closed loop -käytössä ylä- ja alarajalle asetetaan yleensä sama arvo. Silloin **AAPS**:n on helpompi saavuttaa tavoite, ja diabeteksesi hoitotasapaino paranee kokonaisuutena.

![TAV](../images/setup-wizard/Wizard-Profile-TARG.png)

Kun kaikki neljä välilehteä ovat kelvollisia, **tallennuskuvake** (oikeassa yläkulmassa) aktivoituu. Tallenna profiili painamalla sitä:

![Tallennuskuvake](../images/setup-wizard/Wizard-Profile-SaveIcon.png)

Sulje editori vasemman yläkulman ”**X**”-merkillä. Profiilin yhteenvedossa näkyvät sitten sen nimi, päivän kokonaisbasaali (∑), yksiköt sekä IC- ja ISF-arvot kuvaajineen:

![Tallenna](../images/setup-wizard/Wizard-Profile-Save.png)

```{admonition} Several defined but only one active profile
:class: note
Voit määrittää useita profiileja, mutta kerrallaan voi olla aktiivisena vain yksi profiili.
```

Paina oikeassa alakulmassa olevaa ”**▶**”-painiketta (aktivointi). ”**Aktivoi**”-näkymä avautuu. Koska mitään insuliinia ei vielä ole käytössä, se pyytää ensin valitsemaan käyttämäsi insuliinin, jotta profiilin vaihto voi tallentaa sen. ”**Aktivoi**”-painike pysyy harmaana, kunnes teet sen:

![Valitse ensin insuliini](../images/setup-wizard/Wizard-Profile-Switch-NoInsulin.png)

Paina ”**Valitse insuliini**” ja valitse aiemmin määrittämäsi insuliini. Jätä prosenttiosuudeksi 100 % ja paina ”**Aktivoi**”:

![Aktivointi](../images/setup-wizard/Wizard-Profile-Activate.png)

Profiilin vaihdon valintaikkuna tulee näkyviin. Jätä tässä tapauksessa esiasetetut arvot ennalleen ja vahvista painamalla ”**OK**”:

```{admonition} Profile switch dialog
:class: note
Opit myöhemmin, miten tällä yleisellä valintaikkunalla hoidetaan tilanteita, kuten sairaus tai urheilu, joissa profiilia on muutettava olosuhteisiin sopivaksi.
```

![Vaihto](../images/setup-wizard/Wizard-Profile-Switch.png)

Profiilisi on nyt aktiivinen. Siirry seuraavaan näkymään painamalla ”**Seuraava**”.

## Insuliinipumppu

Nyt valitset insuliinipumppusi. Lue [insuliinipumppusi](../Getting-Started/CompatiblePumps.md) dokumentaatio.

Vieritä luetteloa ja valitse pumppusi. Tässä esimerkissä käytämme ”**Virtuaalipumppu**” -lisäosaa, joka on hyödyllinen silloin, kun vielä opettelet etkä ole vielä yhdistänyt oikeaa pumppua:

![Pumppu](../images/setup-wizard/Wizard-Pump.png)

Tuettuja pumppuja on monia – vieritä alaspäin löytääksesi omasi:

![Lisää pumppuja](../images/setup-wizard/Wizard-Pump-More.png)

Kun valitset oikean pumpun, **AAPS** pyytää vahvistusta, koska se kopioi profiilisi basaalitasot pumppuun ja korvaa pumppuun tallennetut basaalitasot. Paina ”**OK**” vain, jos **AAPS**-profiilisi basaalitasot ovat oikein; muuten paina ”**Peruuta**” ja vaihda pumppuun myöhemmin:

![Vahvistus oikeaa pumppua valittaessa](../images/setup-wizard/Wizard-Pump-Confirmation.png)

Jos valitsemasi pumppu viestii Bluetoothin kautta, **AAPS** pyytää lupaa yhdistää lähellä oleviin laitteisiin, kun olet käynyt ohjatun käyttöönoton loppuun (katso [Bluetooth-käyttöoikeus](#setup-wizard-bluetooth-permission)).

Jos olet jo määrittänyt profiilisi ja osaat yhdistää pumppusi, voit yhdistää sen nyt. Muuten jätä toistaiseksi valinnaksi **Virtuaalipumppu** – voit vaihtaa sen milloin tahansa tai poistua ohjatusta käyttöönotosta vasemman yläkulman nuolella ja antaa **AAPS**:n ensin näyttää sinulle verensokeriarvoja.

Siirry seuraavaan näkymään painamalla ”**Seuraava**”.

## APS-algoritmi

Käytä APS-algoritmina OpenAPS SMB -algoritmia. Nimestä huolimatta algoritmin SMB-toiminto on poissa käytöstä, kunnes olet tutustunut AAPS:ään ja käynyt läpi ensimmäiset tehtävät. OpenAPS SMB on joka tapauksessa uudempi ja yleensä parempi kuin OpenAPS AMA.

SMB on alussa poissa käytöstä, koska SMB-toiminto reagoi nopeammin verensokerin nousuun antamalla Super Micro Boluksen sen sijaan, että se nostaisi basaalitason prosenttiosuutta. Koska profiilisi ei alussa yleensä ole yhtä hyvä kuin kokemuksen myötä, toiminto on aluksi poissa käytöstä.

```{admonition} Only use the older algorithm **OpenAPS AMA** if you know what you are doing
:class: note
OpenAPS AMA on perusalgoritmi, joka ei tue mikrobolusten käyttöä korkeiden arvojen korjaamiseen. Joissakin tilanteissa tämän algoritmin käyttö voi olla parempi, mutta sitä ei suositella.
```

Valitse ”**OpenAPS SMB**” ja katso tiedot painamalla ”**Asetukset**”:

![APS](../images/setup-wizard/Wizard-APS.png)

Ainoa vaihtoehto tässä on ”**Käytä dynaamista herkkyyttä**”. Jätä se pois päältä äläkä muuta toistaiseksi mitään – lue vain teksti.

**Tehtävien** asettamien rajoitusten vuoksi et voi tällä hetkellä joka tapauksessa käyttää ”closed loop”- etkä ”SMB”-toimintoja.

Palaa takaisin ja siirry seuraavaan näkymään painamalla ”**Seuraava**”:

![APS-asetukset](../images/setup-wizard/Wizard-APS-Settings.png)

## Herkkyyden tunnistus

Jätä vakioherkkyyslisäosaksi valituksi ”**Sensitivity Oref1**”:

![Herkkyys](../images/setup-wizard/Wizard-Sensitivity.png)

Jos painat ”**Asetukset**”, voit tarkistaa imeytymisasetukset; oletusarvot (_esim._ 6 h:n imeytymisen katkaisuaika) sopivat toistaiseksi.

![Herkkyysasetukset](../images/setup-wizard/Wizard-Sensitivity-Settings.png)

Siirry seuraavaan näkymään painamalla ”**Seuraava**”.

## Tehtävän 1 aloittaminen

Siirryt nyt tehtäviin – ne ovat edellytys **AAPS**:n muiden toimintojen käyttöön saamiselle.

Paina ”**Avaa Tehtävät**”:

![Tehtävät](../images/setup-wizard/Wizard-Objectives.png)

Tässä aloitamme tehtävän 1, vaikka asetuksemme eivät vielä ole täysin valmiita tämän tehtävän onnistuneeseen suorittamiseen. Mutta tämä on alku.

Paina **tehtävän 1** ”**Aloita**”-painiketta:

![Tehtävät-luettelo](../images/setup-wizard/Wizard-Objectives-List.png)

Tehtävä laajenee ja näyttää sen yksittäiset tarkistuskohdat. Näet, että olet jo edistynyt jonkin verran, mutta osa kohdista on vielä tekemättä:

![Tehtävä aloitettu](../images/setup-wizard/Wizard-Objectives-Started.png)

Palaa takaisin ja viimeistele ohjattu käyttöönotto painamalla ”**VALMIS**”:

![Valmis](../images/setup-wizard/Wizard-Objectives-Finish.png)

Kun olet painanut ”**VALMIS**”, siirryt **AAPS**:n päänäkymään. ”**Ilmoitus**”-paneeli voi avautua tiedotusviesteineen, esimerkiksi juuri tekemästäsi profiilin vaihdosta – poista kukin viesti painamalla sen alla ”**Hylkää**”.

Jos poistut vahingossa ohjatusta käyttöönotosta missä tahansa vaiheessa, voit joko käynnistää sen uudelleen tai muuttaa [AAPS-loopin määrityksiä](../SettingUpAaps/ChangeAapsConfiguration.md) käsin.

(setup-wizard-bluetooth-permission)=
## Bluetooth-käyttöoikeus

Jos valitset Bluetoothin kautta yhdistettävän pumpun (esimerkiksi **Omnipod Dash**), banneri muistuttaa, että **AAPS** tarvitsee Bluetooth-käyttöoikeuden. Voit toistaiseksi painaa ”**Hylkää**” – käyttöoikeus myönnetään, kun olet käynyt ohjatun käyttöönoton loppuun:

![Bluetooth tarvitaan](../images/setup-wizard/Wizard-Pump-Bluetooth.png)

Kun ohjattu käyttöönotto on valmis, **AAPS**:n päänäkymässä näkyy ”**Käyttöoikeuksia tarvitaan**” -paneeli. Muut käyttöoikeudet on jo myönnetty; paina ”**Bluetooth**”-kohdan vieressä ”**Myönnä**”:

![Bluetoothin Myönnä-painike](../images/setup-wizard/Wizard-Bluetooth-Permission.png)

Valitse ”**Allow**”, jotta **AAPS** voi löytää pumppusi ja yhdistää siihen:

![Bluetoothin salliminen](../images/setup-wizard/Wizard-Bluetooth-Allow.png)

Jos **AAPS**-looppisi on nyt kokonaan määritetty, siirry seuraavaan osioon [”Tehtävien suorittaminen”](../SettingUpAaps/CompletingTheObjectives.md).
