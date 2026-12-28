(quicklaunch)=

(quicklaunch-overview-quick-action-toolbar)=
# Pikatoimintopalkki

**Pikatoiminnot** on pieni **pikatoimintopalkki**, joka on **AAPS**:n yleisnäkymän alareunassa heti alanavigoinnin yläpuolella. Se on mukautettava rivi yhden napautuksen painikkeita: päätät itse, mitkä toiminnot siinä ovat ja missä järjestyksessä, joten useimmin tekemäsi asiat ovat aina yhden napautuksen päässä päänäkymässä.

```{contents} Table of contents
:depth: 2
:local: true
```

![Pikatoimintopalkki yleisnäkymässä](../images/v4/QuickLaunch/quicklaunch_toolbar.png)

---

## Työkalupalkin käyttö

Työkalupalkki on **yleisnäkymässä** kuvaajien ja alanavigoinnin välissä:

![Pikatoimintopalkki paikallaan yleisnäkymässä](../images/v4/QuickLaunch/quicklaunch_overview.png)

- **Napauta** kuvaketta suorittaaksesi sen toiminnon — täsmälleen kuin olisit avannut sen sen tavallisesta näkymästä (bolus tai hoito näyttää edelleen ensin tavallisen vahvistuksensa).
- **Paina pitkään** kuvaketta nähdäksesi **työkaluvihjeen**, jossa on toiminnon nimi ja lyhyt kuvaus.
- Jos lisäät **enemmän painikkeita kuin näytölle mahtuu**, ylimääräiset siirtyvät **lisävalikkoon** (työkalupalkin lopussa oleva **⋮**-painike).
- Jokainen kuvake säilyttää toimintonsa **värin** (esim. insuliini, hiilihydraatit, tilapäinen tavoite), joten sen tunnistaa yhdellä silmäyksellä.

```{admonition} The toolbar is always there
:class: note
Viimeinen painike on aina **Määritä pikatoiminnot** (**⚙️**-ratas). Sitä ei voi poistaa, joten pääset aina asetusnäkymään suoraan työkalupalkista. Oletuksena työkalupalkissa on vain kaksi painiketta — **Boluslaskuri** ja tämä ratas.
```

---

## Pikatoimintopalkin määrittäminen

Napauta työkalupalkin **⚙️**-ratasta (tai avaa **[Kokoonpano](../SettingUpAaps/ConfigBuilder.md) → … → Määritä pikatoiminnot**) avataksesi **Määritä pikatoiminnot** -näkymän (*“Mukauta yleisnäkymän pikatoimintopainikkeita”*).

![Määritä pikatoiminnot — ylhäällä valitut toiminnot, sen alla lisättävien toimintojen luettelo](../images/v4/QuickLaunch/quicklaunch_config.png)

Näkymässä on kaksi osaa:

- **Valitut toiminnot** (ylhäällä) — työkalupalkissa tällä hetkellä olevat painikkeet työkalupalkin järjestyksessä.
- Sen alla **luettelo** — kaikki lisättävissä olevat toiminnot luokittain ryhmiteltyinä. Jokaisessa luettelon kohdassa on **➕**-painike sen lisäämistä varten.

### Valitut toiminnot — järjestäminen, muokkaaminen, poistaminen

Jokaisella valitulla toiminnolla on:

- **⠿-vetokahva** — paina ja vedä **järjestääksesi** painikkeet uudelleen (järjestys tässä on järjestys työkalupalkissa),
- **−**-painike — **poistaa** sen työkalupalkista,
- ja vain **Profiili**-pikakuvakkeella **✏️**-painike sen prosenttiosuuden ja keston muokkaamiseen (katso [Profiilin pikakuvakkeet](#profile-shortcuts)).

Muutokset tulevat voimaan **heti** — erillistä *Tallenna*-painiketta ei ole. Lisätty toiminto sijoittuu työkalupalkin loppuun; järjestä se sieltä uudelleen.

---

## Toimintojen luokat

Luettelo ryhmittelee kaiken lisättävän seuraaviin luokkiin tässä järjestyksessä. Luokkia, joissa ei ole mitään tarjottavaa (esim. sinulla ei ole yhtään tilannetta), ei yksinkertaisesti näytetä.

### Hoito

Jokapäiväiset hoito- ja CGM-valintaikkunat:

- **Insuliini** — annostele bolus käsin.
- **Hiilihydraatit** — kirjaa hiilihydraatit ilman insuliinia.
- **Boluslaskuri** — avaa boluslaskurin.
- **Hoito** — kirjaa insuliini ja hiilihydraatit yhdessä.
- **CGM** — avaa CGM-sovelluksesi (esim. xDrip).
- **Kalibrointi** — kalibroi CGM-sensori.

### Careportal

Careportal-tapahtumat ja laitteiden huoltomerkinnät:

- **Verensokerin mittaus**, **Muistiinpano**, **Liikunta**, **Kysymys**, **Tiedote**,
- **Sensorin asetus**, **Pumpun pariston vaihto**, **Kanyylin vaihto**, **Esitäyttö/täyttö**, **Pistokohtien kierto**.

**Esitäyttö/täyttö** ja **Pumpun pariston vaihto** näytetään vain, jos pumppusi käyttää niitä. Esimerkiksi patch-pumput tekevät täytön ja pariston vaihdon omissa aktivointivaiheissaan, joten näitä kohtia ei näytetä niille (kuten **Hallinta**-valikossakaan).

![Careportal-luokka luettelossa](../images/v4/QuickLaunch/quicklaunch_categories_2.png)

Nämä ovat samat kohdat, joihin muuten pääsisit **[Hoidot](#v4changes-treatments)**- ja **[Hallinta](#v4changes-manage)**-valikoista — pikatoimintopalkki vain tuo käyttämäsi kohdat yleisnäkymään.

### Hallinta

**[Hallinta](#v4changes-manage)**-paneelin näkymät samassa järjestyksessä, joten voit avata eniten käyttämäsi suoraan työkalupalkista:

- **Profiili**, **Insuliiniasetukset** (insuliinimääritysten hallinta ja aktivointi — nimetty tarkoituksella eri tavalla kuin **Insuliini**, koska se painike annostelee boluksen), **Tilapäinen tavoite**, **Pikalaskuri**, **Tilanteet**, **Automaatio**, **Ruoka**,
- **Käyttötila** — sulje tai avaa loop, keskeytä se tai irrota pumppu,
- **Valtuutetut clientit** — vain master-laitteessa tai yhdistetyssä client-laitteessa.

Nämä painikkeet avaavat näkymän; ne eivät itse käynnistä mitään. Jos haluat käynnistää tilanteen tai pikalaskurin yhdellä napautuksella, lisää se alla olevasta **Tilanteet**- tai **Pikalaskuri** -luokasta.

![Hallinta-luokka luettelossa](../images/v4/QuickLaunch/quicklaunch_categories_manage.png) ![Hallinta-luokka jatkuu](../images/v4/QuickLaunch/quicklaunch_categories_manage_2.png)

### Pikalaskuri

Jokainen **[pikalaskuri](QuickWizards.md)**-esiasetuksesi voidaan lisätä painikkeeksi, joten toistuva ateria on yhden napautuksen päässä yleisnäkymästä. Painikkeessa on esiasetuksen nimi ja hiilihydraatti- tai insuliinimäärä. Napauttaminen suorittaa pikalaskurin tavallisen vahvistuksen kanssa.

Pikalaskureita, jotka on asetettu näkymään vain kellossa, ei tarjota. Työkalupalkin pikalaskuripainike noudattaa samoja sääntöjä kuin **Hoidot**-valikossa: se on piilossa [voimassaoloaikansa](#quickwizard_validity) ulkopuolella ja hetken aikaa käytön jälkeen. Se pysyy työkalupalkin asetuksissa ja tulee takaisin, kun pikalaskuria voi taas käyttää.

### Tilanteet

Jokainen käytössä oleva **[tilanne](Scenes.md)** voidaan lisätä painikkeeksi. Napauttaminen pyytää vahvistuksen ja aktivoi sitten tilanteen (saman toimintokokonaisuuden, jonka saisit Tilanteet-näkymästä). Tämä luokka näkyy vain, jos sinulla on vähintään yksi tilanne.

Työkaluvihje ja luettelo näyttävät saman yhteenvedon kuin **Hallinta → Tilanteet**, esimerkiksi *"3 actions, 2 h → Cooldown"*, jossa nuolen jälkeinen nimi on seuraava tilanne.

### Automaatio

**Käyttäjän toiminto** -automaatiosääntösi (ne, jotka käynnistät käsin) voidaan lisätä painikkeiksi. Napauttaminen pyytää vahvistuksen ja suorittaa sitten säännön toiminnot.

```{admonition} Automation buttons run on the master
:class: note
Automaatiot suoritetaan **master**-laitteessa, joten automaatioiden pikakuvakkeita tarjotaan ja ne toimivat vain master-laitteessa. Ne eivät ole käytettävissä pariksi yhdistetyssä **[client](../RemoteFeatures/ClientMasterControl.md)**-laitteessa.
```

### Tilapäisten tavoitteiden esiasetukset (tilapäisten tavoitteiden esiasetukset)

Jokainen **[tilapäisen tavoitteen](TempTargets.md)** esiasetuksesi voidaan lisätä painikkeeksi (sen nimi, tavoite ja kesto näytetään, esimerkiksi *"Ateria pian — 5,0 mmol/L, 45 min"*). Napauttaminen pyytää vahvistuksen ja käynnistää sitten tilapäisen tavoitteen.

![Dynaamiset luokat — Pikalaskuri ja Tilapäisten tavoitteiden esiasetukset (Tilanteet ja Automaatio näkyvät, kun niitä on)](../images/v4/QuickLaunch/quicklaunch_dynamic.png)

(profile-shortcuts)=
### Profiili

Jokainen **[profiili](ProfileSwitch-ProfilePercentage.md)** voidaan lisätä **pikakuvakkeeksi**, joka tekee **profiilin vaihdon** yhdellä napautuksella. Toisin kuin useimmat pikakuvakkeet, Profiili-pikakuvakkeella on oma **prosenttiosuus** ja **kesto**, jotka asetat lisäämisen jälkeen **✏️**-painikkeella:

- **Prosenttiosuus** (30–250 %, 5 %:n askelin) — skaalaa profiilia, kun se otetaan käyttöön. 100 % käyttää sitä sellaisenaan.
- **Kesto** (0–10080 min eli enintään 7 päivää, 10 minuutin askelin) — kuinka kauan vaihto kestää. **0 = Pysyvä** (kunnes vaihdat uudelleen).

![Profiilin pikakuvakkeet ja lisäosaluokat luettelossa](../images/v4/QuickLaunch/quicklaunch_categories.png)

Näin voit pitää useita painikkeita **samalle** profiilille eri voimakkuuksilla — esimerkiksi *“Profile 100 %”* ja *“Profile 70 % for 2 h”* — ja ottaa kumman tahansa käyttöön yhdellä napautuksella. (Voit lisätä saman profiilin useammin kuin kerran eri asetuksilla.)

### Lisäosat

![Lisäosien pikakuvakkeet luettelossa](../images/v4/QuickLaunch/quicklaunch_categories_6.png)

Lopuksi mikä tahansa **käytössä oleva lisäosa**, jolla on oma näkymä, voidaan lisätä pikakuvakkeeksi, joka avaa sen suoraan. Nämä on ryhmitelty lisäosan tyypin mukaan — **Pumppu**, **Verensokerilähde**, **APS**, **Loop**, **Herkkyyden tunnistus**, **Tasoitus**, **Kalibrointi**, **Rajoitukset**, **Viestintä** ja **Yleiset** — joten voit esimerkiksi siirtyä suoraan pumppu- tai loop-näkymääsi yleisnäkymästä.

---

## Pikatoimintopalkki ja Master/Client

Toisin kuin useimmat asetuksesi, **pikatoimintopalkki määritetään laitekohtaisesti** — se tallennetaan **paikallisesti, eikä sitä synkronoida** master-laitteen ja yhdistettyjen client-laitteiden välillä, joten jokaisella laitteella on oma painikejoukkonsa. (Se *sisältyy* asetusten **varmuuskopioon/vientiin**, joten palautus tuo sen takaisin samaan laitteeseen.)

Se, mitä kukin laite voi laittaa työkalupalkkiinsa, riippuu silti siitä, mitä laitteessa on: pikalaskurit, tilanteet, tilapäisten tavoitteiden esiasetukset ja profiilit synkronoidaan kaikki, joten client-laitteen luettelo tarjoaa samat kohdat — valitset ne vain laitekohtaisesti. Muutama yksityiskohta:

- Painikkeet, joiden kohdetta ei enää ole (poistettu pikalaskuri, tilanne tai esiasetus, käytöstä poistettu sääntö), **ohitetaan automaattisesti**.
- **Automaatio**-pikakuvakkeita tarjotaan ja ne toimivat vain **master**-laitteessa (automaatiot suoritetaan master-laitteessa). Tilanne-, pikalaskuri-, tilapäisen tavoitteen ja profiilin painikkeet ovat käytettävissä client-laitteessa.
- Kun napautat client-laitteessa painiketta, joka on suoritettava master-laitteessa (bolus, tilapäinen tavoite, profiilin vaihto tai tilanne), **master** suorittaa sen ja laatii vahvistuksen. Katso [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md).

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - quicklaunch_toolbar.png    (cropped close-up of the overview toolbar pill)
       - quicklaunch_overview.png   (full overview showing the toolbar in place)
       - quicklaunch_config.png     (Configure QuickLaunch: Selected actions + Treatment + start of Manage)
       - quicklaunch_dynamic.png    (catalog: Quick Wizard / Scenes / Automation / Temp Target Presets)
       - quicklaunch_categories.png (catalog: Profile shortcuts + plugin categories)
     No QuickLaunch action was actually run (nothing delivered; only scrolled).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
