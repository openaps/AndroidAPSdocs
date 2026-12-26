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
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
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

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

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

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Tilanteet-paneeli, kun tilanne on aktiivinen](../images/v4/Scenes/scenes_sheet_active.png)

Kun kesto päättyy itsestään, muutokset perutaan heti ja ilmoituspalkki muuttuu muotoon **Tilanne päättyi**, jossa on **Hylkää**-painike. Kuittaaminen vain poistaa ilmoituspalkin näytöltä — tilanne itse on jo päättynyt, joten automaatiosäännöt ja ketjutettu tilanne jatkavat odottamatta sitä.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Tilanteiden käynnistäminen automaatioilla

Tilannetta ei tarvitse käynnistää käsin — **automaatio** voi käynnistää sen puolestasi. Kun lisäät toiminnon automaatiosääntöön (**Hallinta → Automaatio**), toimintojen valitsimessa on **Tilanteet**-luokka:

- **Suorita tilanne** — käynnistä tilanne, kun säännön laukaisimet täyttyvät (esimerkiksi tiettyyn aikaan, kun saavut johonkin paikkaan tai kun glukoosiarvo ylittää kynnysarvon).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Ota tilanne käyttöön** / **Poista tilanne käytöstä** — tee tilanteesta käytettävissä oleva (tai ei käytettävissä oleva) käynnistämättä sitä.

![”Tilanteet”-toiminnot automaation toimintojen valitsimessa](../images/v4/Scenes/automation_scene_action.png)

Automaatio voi myös **reagoida** tilanteeseen: laukaisinluettelossa on **Tilanne**-laukaisin, joten sääntö voi toimia vain, kun tietty tilanne on aktiivinen. Yhdessä tilanteen **lopetustoiminnon** (peruminen, ilmoitus tai ketjutus toiseen tilanteeseen) kanssa tämä antaa tilanteiden alkaa, jatkua ja päättyä automaattisesti.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Tilanteet Master/Client-käytössä ja kellossa

**Parhaillaan aktiivinen tilanne synkronoidaan** kaikkiin yhdistettyihin laitteisiisi — käynnistä se yhdessä puhelimessa, niin muutkin näyttävät sen.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Katso, miten se toimii: [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md).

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
