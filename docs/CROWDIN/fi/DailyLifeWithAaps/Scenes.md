(scenes)=
# Tilanteet (tilanteiden esiasetukset)

**Tilanne** on nimetty esiasetus, joka ottaa käyttöön **joukon toimintoja kerralla** — esimerkiksi *Uni*-, *Liikunta*- tai *Sairaspäivä* -esiasetus, joka vaihtaa profiilisi, asettaa tilapäisen tavoitteen, kytkee SMB:n päälle tai pois ja lisää care portal -merkinnän yhdellä napautuksella, halutessasi määräajaksi.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Mikä tilanne on

Sen sijaan, että muuttaisit useita asioita käsin aina toistuvan tilanteen tullessa, määrität ne kerran tilanteeksi ja otat sen käyttöön yhdellä napautuksella. Tilanne voi sisältää mitä tahansa näistä toiminnoista:

- **Profiilin vaihto** — vaihda profiilia ja/tai skaalaa sitä prosentilla (esim. 70 %).
- **Tilapäinen tavoite** — aseta tilapäinen tavoite (esim. *Aktiivisuus*, *Ateria pian* tai oma arvo).
- **SMB on/off** — ota SMB (super micro bolus) käyttöön tai pois käytöstä, kun tilanne on aktiivinen.
- **Käyttötila** — vaihda käyttötilaa, esim. varovaisempaan tilaan.
- **Careportal-merkintä** — kirjaa tapahtuma (esim. *Liikunta*, *Sairaus*), jotta se näkyy kuvaajassa ja Nightscoutissa.

Tilanteella on myös **kesto** — kiinteä aika (minuutteja/tunteja/päiviä) tai *Toistaiseksi (lopetus käsin)* — ja **lopetustoiminto**, joka suoritetaan, kun tilanne päättyy: joko **ilmoitus**, tai tilanne voi **ketjuttua** toiseen tilanteeseen (esimerkiksi *Sairaspäivä → Liikunta*).

---

## Tilanteiden hallinta

Avaa **Hallinta → Tilanteet** nähdäksesi, luodaksesi, muokataksesi, ottaaksesi käyttöön / poistaaksesi käytöstä ja järjestääksesi tilanteitasi.

![Tilanteet-hallintanäkymä](../images/v4/Scenes/scenes_list.png)

Jokaisessa tilannekortissa näkyy:

- **valintaruutu** tilanteen ottamiseksi käyttöön tai pois käytöstä,
- **kuvake** ja **nimi**,
- yhteenveto — *“N actions, duration”* — ja **→ ketjutettu tilanne**, jos tilanne ketjuttuu toiseen,
- ja kolme painiketta: **▶ Aktivoi**, **✏️ Muokkaa**, **🗑️ Poista**.

Luo uusi tilanne napauttamalla **+**-painiketta.

---

## Tilanteen luominen tai muokkaaminen

### Aloita pohjasta

**Luo** tilanne napauttamalla Tilanteet-näkymän **+**-painiketta. Ensimmäinen vaihe on **Aloita pohjasta**: valitse valmis tilanne yleiseen tarpeeseen — *Liikunta*, *Sairaspäivä*, *Sairaspäivä — oksentelu*, *Uni*, *Liikunnan jälkeinen yö*, *Ennen ateriaa*, *Alkoholi*, *Ajaminen*, *Kylpeminen*, *Luteaalivaihe*, *Kuuma sää*, *Lääketieteellinen toimenpide* — tai aloita tyhjästä tilanteesta (*Tyhjä*). Jokainen pohja **täyttää valmiiksi suositellut toiminnot**, ja voit muuttaa kaikkea seuraavissa vaiheissa. Esimerkiksi *Uni*-malli kestää 8 tuntia ja asettaa tilapäisen tavoitteen: se valitsee *Mukautettu*-esiasetuksesi, jos sinulla on sellainen, muuten valitset esiasetuksen *Tilapäinen tavoite* -vaiheessa.

![”Aloita pohjasta” — valitse lähtökohta](../images/v4/Scenes/templates_picker.png)

Kun olet valinnut pohjan, sen tarkoitus selitetään — *milloin* ja *miksi* sitä käytetään — ennen kuin jatkat:

![Pohjan selitys](../images/v4/Scenes/template_explanation.png)

### Käy toiminnot läpi vaihe vaiheelta

Editorin loppuosa on lyhyt **vaiheittainen** ohjattu toiminto. Jokainen vaihe on yksi toimintotyyppi, jossa on *”Sisällytä … tilanteeseen”* -kytkin — kytke se päälle vain niille toiminnoille, jotka haluat tämän tilanteen tekevän, ja jätä muut pois päältä.

![Tilanne-editori — Profiilin vaihto -vaihe](../images/v4/Scenes/scene_editor.png)

Käy vaiheet läpi **Seuraava**/**Takaisin**-painikkeilla: *Profiilin vaihto*, *Tilapäinen tavoite*, *SMB*, *Käyttötila*, *Careportal-merkintä*, sitten **kesto**, **lopetustoiminto** (ilmoitus tai ketjutus toiseen tilanteeseen) ja lopuksi tilanteen **nimi ja kuvake**. Tallenna, kun olet valmis. (Kun haluat **muokata** olemassa olevaa tilannetta, napauta sen **✏️**-painiketta — pääset suoraan näihin vaiheisiin.)

Jokainen vaihe alkaa lyhyellä selityksellä siitä, mitä toiminto tekee. Vaiheet näyttävät tältä, tässä *Liikunta*-mallilla:

**Tilapäinen tavoite** — valitse yksi tilapäisten tavoitteiden esiasetuksistasi:

![Tilapäinen tavoite -vaihe](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — ota SMB käyttöön tai pois käytöstä, kun tilanne on aktiivinen:

![SMB-vaihe](../images/v4/Scenes/scene_editor_step4.png)

**Käyttötila** — vaihda halutessasi loopin käyttötilaa:

![Käyttötila-vaihe](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — kirjattava tapahtumatyyppi ja huomautus:

![Careportal-vaihe](../images/v4/Scenes/scene_editor_step6.png)

**Kesto** — kuinka kauan tilanne pysyy aktiivisena; 0 tarkoittaa, kunnes lopetat sen itse:

![Kesto-vaihe](../images/v4/Scenes/scene_editor_step7.png)

**Jatkotilanne** — halutessasi tilanne, joka alkaa, kun tämä päättyy:

![Jatkotilanne-vaihe](../images/v4/Scenes/scene_editor_followup.png)

**Tilanne** — nimi ja kuvake. Tallenna painamalla **Valmis**:

![Nimen ja kuvakkeen vaihe](../images/v4/Scenes/scene_editor_step9.png)

---

## Tilanteen käynnistäminen

Käynnistä tilanne **Tilanteet**-luettelosta (**▶**-painike) tai alanavigoinnin **Tilanteet**-kohdasta. Alanavigoinnin **Tilanteet**-paneelissa jokaisessa tilanteessa näkyy sama yhteenveto kuin Tilanteet-luettelossa, ja paneelin yläreunan **kynä** avaa **Hallinta → Tilanteet** -näkymän, jossa voit luoda tai muokata tilanteita.

![Alanavigoinnin Tilanteet-paneeli](../images/v4/Scenes/scenes_sheet.png)

Jos [bolussuojaus](#Preferences-protection) on päällä, **AAPS** kysyy sitä ennen kuin tilanne alkaa tai päättyy. Tilanteen muuttaminen vaatii sen sijaan [asetusten suojauksen](#Preferences-settings-protection).

Ennen kuin mitään otetaan käyttöön, saat **vahvistuksen**, jossa luetellaan tarkalleen, mitä tilanne tekee, joten voit tarkistaa sen:

![Tilanteen käynnistyksen vahvistus, jossa luetellaan sen sisältämät toiminnot](../images/v4/Scenes/scene_confirmation.png)

Jos tilanne ketjuttuu toiseen, vahvistuksen lopussa on **→** ja jatkotilanteen nimi samalla tavalla kuin Tilanteet-luettelossa.

Kun käynnistät tilanteen alanavigoinnin **Tilanteet**-kohdasta, vahvistus on yksinkertaisempi valintaikkuna, jossa on sama toimintoluettelo. Ota käyttöön painamalla **OK**:

![Tilanteen vahvistus alanavigoinnista käynnistettäessä](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Kun olet vahvistanut, toiminnot otetaan käyttöön ja **aktiivinen tilanne** näytetään yleisnäkymän yläreunassa **Lopeta tilanne** -painikkeen kanssa. Jos tilanne ketjuttuu toiseen, ilmoituspalkissa näkyy myös jatkotilanteen nimi:

![Aktiivisen tilanteen ilmoituspalkki yleisnäkymässä ja Lopeta tilanne -painike](../images/v4/Scenes/scene_active_banner.png)

Tilanteen toiminnot ovat voimassa, kunnes:

- sen **kesto** päättyy (**lopetustoiminto** suoritetaan — ilmoitus tai ketjutus seuraavaan tilanteeseen), tai
- napautat **Lopeta tilanne** lopettaaksesi sen käsin. Jos tilanne ketjuttuu toiseen, sinulla on kaksi vaihtoehtoa: **Siirry tilanteeseen** (aktiivinen tilanne päättyy ja jatkotilanne alkaa heti) tai **Lopeta tilanne** (aktiivinen tilanne päättyy eikä jatkotilanne ala).

Tilanne, jolla ei ole jatkotilannetta, pyytää vain vahvistuksen:

![Lopeta tilanne -valintaikkuna](../images/v4/Scenes/scene_end_dialog.png)

Tilanteen lopettaminen **peruu** sen tekemät muutokset (esimerkiksi sen käynnistämän profiilin vaihdon ja tilapäisen tavoitteen). **Lopeta tilanne** -dialogi luettelee, mitä perutaan, esimerkiksi *Peru tilapäinen tavoite*, *Peru profiilin muutos*, *Ota SMB uudelleen käyttöön* tai *Peru käyttötilan muutos*. Tilanteen tekemät Careportal-merkinnät jäävät: valintaikkunassa lukee silloin *Careportal-merkintöjä ei peruta*. Vahvistus kysyy *Lopetetaanko tilanne "..." ja perutaanko muutokset?* ja luettelee, mitä perutaan, yksi rivi muutosta kohden: esimerkiksi *Peru tilapäinen tavoite*, *Peru profiilin muutos*, *Ota SMB uudelleen käyttöön* tai *Peru käyttötilan muutos*. Care portal -merkinnät jäävät: luettelon lopussa lukee silloin *Careportal-merkintöjä ei peruta*. Saat saman vahvistuksen, lopetitpa tilanteen päänäkymän ilmoituspalkista tai Tilanteet-näkymästä.

Kun tilanne on aktiivinen, päänäkymän profiilin ja tavoitteen vieressä on pieni tilanteen kuvake, jos tilanne on asettanut ne. Alanavigoinnin **Tilanteet**-paneeli on edelleen käytettävissä toisen tilanteen käynnistämiseen:

![Tilanteet-paneeli, kun tilanne on aktiivinen](../images/v4/Scenes/scenes_sheet_active.png)

Kun kesto päättyy itsestään, muutokset perutaan heti ja ilmoituspalkki muuttuu muotoon **Tilanne päättyi**, jossa on **Hylkää**-painike. Kuittaaminen vain poistaa ilmoituspalkin näytöltä — tilanne itse on jo päättynyt, joten automaatiosäännöt ja ketjutettu tilanne jatkavat odottamatta sitä.

---

## Tilanteiden käynnistäminen automaatioilla

Tilannetta ei tarvitse käynnistää käsin — **automaatio** voi käynnistää sen puolestasi. Kun lisäät toiminnon automaatiosääntöön (**Hallinta → Automaatio**), toimintojen valitsimessa on **Tilanteet**-luokka:

- **Suorita tilanne** — käynnistä tilanne, kun säännön laukaisimet täyttyvät (esimerkiksi tiettyyn aikaan, kun saavut johonkin paikkaan tai kun glukoosiarvo ylittää kynnysarvon).
- **Ota tilanne käyttöön** / **Poista tilanne käytöstä** — tee tilanteesta käytettävissä oleva (tai ei käytettävissä oleva) käynnistämättä sitä.

![”Tilanteet”-toiminnot automaation toimintojen valitsimessa](../images/v4/Scenes/automation_scene_action.png)

Automaatio voi myös **reagoida** tilanteeseen: laukaisinluettelossa on **Tilanne**-laukaisin, joten sääntö voi toimia vain, kun tietty tilanne on aktiivinen. Yhdessä tilanteen **lopetustoiminnon** (peruminen, ilmoitus tai ketjutus toiseen tilanteeseen) kanssa tämä antaa tilanteiden alkaa, jatkua ja päättyä automaattisesti.

---

## Tilanteet Master/Client-käytössä ja kellossa

**Parhaillaan aktiivinen tilanne synkronoidaan** kaikkiin yhdistettyihin laitteisiisi — käynnistä se yhdessä puhelimessa, niin muutkin näyttävät sen.

Yhdistetty **client**-laite (**AAPSClient**) voi myös käynnistää tai lopettaa tilanteen: pyyntö lähetetään **master**-laitteelle, joka laatii vahvistuksen ja ottaa tilanteen käyttöön omassa tilassaan. Katso, miten se toimii: [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### Wear OS -kellosta

Tilanteet ovat käytettävissä **Wear OS -kellossa** **Tilanne-ruutuna**. Pyyhkäise kellon ruutukarusellissa **Tilanne**-ruutuun (lisää se ensin karusellin ruutuluettelosta, jos sitä ei vielä ole) ja napauta tilannetta, jonka haluat käynnistää:

![Tilanne-ruutu Wear OS -kellossa](../images/v4/Scenes/scene_watch_tile.png)

Ruudussa on neljä paikkaa. Oletuksena jokainen paikka täyttyy **automaattisesti** seuraavalla käytössä olevalla tilanteellasi siinä järjestyksessä, jossa ne ovat puhelimessa. Jos haluat valita itse, **paina ruutua pitkään** ja avaa sen asetukset: jokaiselle neljälle paikalle voit pitää **Automaattinen**-valinnan, kiinnittää **tietyn tilanteen** tai valita **Ei mitään**, jolloin paikka jää tyhjäksi. Paikka, johon on kiinnitetty sittemmin poistettu tai käytöstä poistettu tilanne, näyttää **Ei saatavilla** — valitse sille toinen tilanne.

Kello näyttää sitten vahvistuksen — ota käyttöön napauttamalla **✓** tai peru pyyhkäisemällä takaisin:

![Tilanteen vahvistaminen kellossa](../images/v4/Scenes/scene_watch_confirm.png)

Aivan kuten client-laitteessa, **master laatii vahvistuksen ja suorittaa tilanteen**; kello vain välittää pyynnön (client-puhelimen kautta, jos kello on yhdistetty client-laitteeseen).

Kun tilanne on käynnissä — tai sen **Tilanne päättyi** -ilmoituspalkki näkyy vielä puhelimessa — ruudussa näkyy **Lopeta**-painike, jonka alla on tilanteen nimi. Napauta sitä lopettaaksesi aktiivisen tilanteen tai poistaaksesi jäljelle jääneen ilmoituspalkin suoraan ranteestasi.

Jos käynnissä oleva tilanne ketjuttuu toiseen, ruudussa näkyy myös **Ohita**-painike, jonka alla on jatkotilanteen nimi. Nämä ovat samat kaksi vaihtoehtoa kuin puhelimessa:

- **Lopeta** — aktiivinen tilanne päättyy. Vahvistus kertoo, että jatkotilanne ei ala.
- **Ohita** — aktiivinen tilanne päättyy ja jatkotilanne alkaa heti. Vahvistuksessa mainitaan molemmat tilanteet.

Kellon [Loop Status -näkymä](#WearOsSmartwatch-loop-status) näyttää myös aktiivisen tilanteen, sen jäljellä olevan ajan ja sen jatkotilanteen.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
