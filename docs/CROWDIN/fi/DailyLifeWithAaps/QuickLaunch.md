(quicklaunch)=
# Pikatoiminnot (yleisnäkymän pikatoimintopalkki)

**Pikatoiminnot** on pieni **pikatoimintopalkki**, joka on **AAPS**:n yleisnäkymän alareunassa heti alanavigoinnin yläpuolella. It is a customizable row of one-tap buttons: you decide which actions live there, in which order, so the things you do most often are always one tap away on the main screen.

```{contents} Table of contents
:depth: 2
:local: true
```

![Pikatoimintopalkki yleisnäkymässä](../images/v4/QuickLaunch/quicklaunch_toolbar.png)

---

## Using the toolbar

The toolbar sits on the **overview**, between the graphs and the bottom navigation:

![Pikatoimintopalkki paikallaan yleisnäkymässä](../images/v4/QuickLaunch/quicklaunch_overview.png)

- **Tap** an icon to run its action — exactly as if you had opened it from its normal screen (a bolus or treatment still shows its usual confirmation first).
- **Long-press** an icon to see a **tooltip** with the action's name and a short description.
- If you add **more buttons than fit** on screen, the extra ones move into an **overflow menu** (the **⋮** button at the end of the toolbar).
- Each icon keeps its action's **color** (e.g. insulin, carbs, temp target), so it is recognizable at a glance.

```{admonition} The toolbar is always there
:class: note
Viimeinen painike on aina **Määritä pikatoiminnot** (**⚙️**-ratas). It cannot be removed, so you can always reach the configuration screen straight from the toolbar. Oletuksena työkalupalkissa on vain kaksi painiketta — **Boluslaskuri** ja tämä ratas.
```

---

## Pikatoimintopalkin määrittäminen

Tap the **⚙️** gear on the toolbar (or open **[Configuration](../SettingUpAaps/ConfigBuilder.md) → … → Määritä pikatoiminnot**) avataksesi **Määritä pikatoiminnot** -näkymän (*“Mukauta yleisnäkymän pikatoimintopainikkeita”*).

![Määritä pikatoiminnot — ylhäällä valitut toiminnot, sen alla lisättävien toimintojen luettelo](../images/v4/QuickLaunch/quicklaunch_config.png)

The screen has two parts:

- **Valitut toiminnot** (ylhäällä) — työkalupalkissa tällä hetkellä olevat painikkeet työkalupalkin järjestyksessä.
- A **catalog** below it — every action you can add, grouped by category. Each catalog entry has a **➕** button to add it.

### Selected actions — reorder, edit, remove

Each selected action has:

- a **⠿ drag handle** — press and drag to **reorder** the buttons (the order here is the order on the toolbar),
- a **−** button — **remove** it from the toolbar,
- ja vain **Profiili**-pikakuvakkeella **✏️**-painike sen prosenttiosuuden ja keston muokkaamiseen (katso [Profiilin pikakuvakkeet](#profile-shortcuts)).

Muutokset tulevat voimaan **heti** — erillistä *Tallenna*-painiketta ei ole. Adding an action drops it at the end of the toolbar; reorder it from there.

---

## The action categories

The catalog groups everything you can add into the following categories, in this order. Luokkia, joissa ei ole mitään tarjottavaa (esim. sinulla ei ole yhtään tilannetta), ei yksinkertaisesti näytetä.

### Treatment

Jokapäiväiset hoito- ja CGM-valintaikkunat:

- **Insuliini** — annostele bolus käsin.
- **Hiilihydraatit** — kirjaa hiilihydraatit ilman insuliinia.
- **Boluslaskuri** — avaa boluslaskurin.
- **Hoito** — kirjaa insuliini ja hiilihydraatit yhdessä.
- **CGM** — open your CGM app (e.g. xDrip).
- **Kalibrointi** — kalibroi CGM-sensori.

### Careportal

The care-portal events and device-maintenance records:

- **Verensokerin mittaus**, **Muistiinpano**, **Liikunta**, **Kysymys**, **Tiedote**,
- **Sensorin asetus**, **Pumpun pariston vaihto**, **Kanyylin vaihto**, **Esitäyttö/täyttö**, **Pistokohtien kierto**.

**Esitäyttö/täyttö** ja **Pumpun pariston vaihto** näytetään vain, jos pumppusi käyttää niitä. Esimerkiksi patch-pumput tekevät täytön ja pariston vaihdon omissa aktivointivaiheissaan, joten näitä kohtia ei näytetä niille (kuten **Hallinta**-valikossakaan).

![The Care Portal category in the catalog](../images/v4/QuickLaunch/quicklaunch_categories_2.png)

Nämä ovat samat kohdat, joihin muuten pääsisit **[Hoidot](#v4changes-treatments)**- ja **[Hallinta](#v4changes-manage)**-valikoista — pikatoimintopalkki vain tuo käyttämäsi kohdat yleisnäkymään.

### Hallinta

The screens of the **[Manage](#v4changes-manage)** sheet, in the same order, so you can open the one you use most from the toolbar:

- **Profiili**, **Insuliiniasetukset** (insuliinimääritysten hallinta ja aktivointi — nimetty tarkoituksella eri tavalla kuin **Insuliini**, koska se painike annostelee boluksen), **Tilapäinen tavoite**, **Pikalaskuri**, **Tilanteet**, **Automaatio**, **Ruoka**,
- **Käyttötila** — sulje tai avaa loop, keskeytä se tai irrota pumppu,
- **Valtuutetut clientit** — vain master-laitteessa tai yhdistetyssä client-laitteessa.

These buttons open the screen; they do not start anything by themselves. Jos haluat käynnistää tilanteen tai pikalaskurin yhdellä napautuksella, lisää se alla olevasta **Tilanteet**- tai **Pikalaskuri** -luokasta.

![The Manage category in the catalog](../images/v4/QuickLaunch/quicklaunch_categories_manage.png) ![The Manage category, continued](../images/v4/QuickLaunch/quicklaunch_categories_manage_2.png)

### Pikalaskuri

Jokainen **[pikalaskuri](QuickWizards.md)**-esiasetuksesi voidaan lisätä painikkeeksi, joten toistuva ateria on yhden napautuksen päässä yleisnäkymästä. Painikkeessa on esiasetuksen nimi ja hiilihydraatti- tai insuliinimäärä. Napauttaminen suorittaa pikalaskurin tavallisen vahvistuksen kanssa.

Pikalaskureita, jotka on asetettu näkymään vain kellossa, ei tarjota. Työkalupalkin pikalaskuripainike noudattaa samoja sääntöjä kuin **Hoidot**-valikossa: se on piilossa [voimassaoloaikansa](#quickwizard_validity) ulkopuolella ja hetken aikaa käytön jälkeen. Se pysyy työkalupalkin asetuksissa ja tulee takaisin, kun pikalaskuria voi taas käyttää.

### Scenes

Jokainen käytössä oleva **[tilanne](Scenes.md)** voidaan lisätä painikkeeksi. Napauttaminen pyytää vahvistuksen ja aktivoi sitten tilanteen (saman toimintokokonaisuuden, jonka saisit Tilanteet-näkymästä). Tämä luokka näkyy vain, jos sinulla on vähintään yksi tilanne.

Työkaluvihje ja luettelo näyttävät saman yhteenvedon kuin **Hallinta → Tilanteet**, esimerkiksi *"3 actions, 2 h → Cooldown"*, jossa nuolen jälkeinen nimi on seuraava tilanne.

### Automation

Your **user-action** automation rules (the ones you trigger by hand) can be added as buttons. Tapping one asks for confirmation, then runs that rule's actions.

```{admonition} Automation buttons run on the master
:class: note
Automation executes on the **master**, so automation shortcuts are offered and run only on the master. They are not available on a paired **[client](../RemoteFeatures/ClientMasterControl.md)**.
```

### Tilapäisten tavoitteiden esiasetukset (tilapäisten tavoitteiden esiasetukset)

Jokainen **[tilapäisen tavoitteen](TempTargets.md)** esiasetuksesi voidaan lisätä painikkeeksi (sen nimi, tavoite ja kesto näytetään, esimerkiksi *"Ateria pian — 5,0 mmol/L, 45 min"*). Tapping it asks for confirmation, then starts that temp target.

![Dynaamiset luokat — Pikalaskuri ja Tilapäisten tavoitteiden esiasetukset (Tilanteet ja Automaatio näkyvät, kun niitä on)](../images/v4/QuickLaunch/quicklaunch_dynamic.png)

(profile-shortcuts)=
### Profile

Every **[profile](ProfileSwitch-ProfilePercentage.md)** can be added as a **shortcut** that performs a **profile switch** in one tap. Unlike most shortcuts, a Profile shortcut carries its own **percentage** and **duration**, which you set after adding it with the **✏️** button:

- **Prosenttiosuus** (30–250 %, 5 %:n askelin) — skaalaa profiilia, kun se otetaan käyttöön. 100 % uses it as-is.
- **Kesto** (0–10080 min eli enintään 7 päivää, 10 minuutin askelin) — kuinka kauan vaihto kestää. **0 = Permanent** (until you switch again).

![Profile shortcuts and plugin categories in the catalog](../images/v4/QuickLaunch/quicklaunch_categories.png)

This lets you keep several buttons for the **same** profile at different strengths — for example *“Profile 100 %”* and *“Profile 70 % for 2 h”* — and apply either with a single tap. (You can add the same profile more than once with different settings.)

### Plugins

![Plugin shortcuts in the catalog](../images/v4/QuickLaunch/quicklaunch_categories_6.png)

Finally, any **enabled plugin** that has its own screen can be added as a shortcut to open it directly. Nämä on ryhmitelty lisäosan tyypin mukaan — **Pumppu**, **Verensokerilähde**, **APS**, **Loop**, **Herkkyyden tunnistus**, **Tasoitus**, **Kalibrointi**, **Rajoitukset**, **Viestintä** ja **Yleiset** — joten voit esimerkiksi siirtyä suoraan pumppu- tai loop-näkymääsi yleisnäkymästä.

---

## QuickLaunch and Master/Client

Toisin kuin useimmat asetuksesi, **pikatoimintopalkki määritetään laitekohtaisesti** — se tallennetaan **paikallisesti, eikä sitä synkronoida** master-laitteen ja yhdistettyjen client-laitteiden välillä, joten jokaisella laitteella on oma painikejoukkonsa. (It *is* included in a settings **backup/export**, so a restore brings it back on the same device.)

Se, mitä kukin laite voi laittaa työkalupalkkiinsa, riippuu silti siitä, mitä laitteessa on: pikalaskurit, tilanteet, tilapäisten tavoitteiden esiasetukset ja profiilit synkronoidaan kaikki, joten client-laitteen luettelo tarjoaa samat kohdat — valitset ne vain laitekohtaisesti. A few details to know:

- Painikkeet, joiden kohdetta ei enää ole (poistettu pikalaskuri, tilanne tai esiasetus, käytöstä poistettu sääntö), **ohitetaan automaattisesti**.
- **Automaatio**-pikakuvakkeita tarjotaan ja ne toimivat vain **master**-laitteessa (automaatiot suoritetaan master-laitteessa). Tilanne-, pikalaskuri-, tilapäisen tavoitteen ja profiilin painikkeet ovat käytettävissä client-laitteessa.
- Kun napautat client-laitteessa painiketta, joka on suoritettava master-laitteessa (bolus, tilapäinen tavoite, profiilin vaihto tai tilanne), **master** suorittaa sen ja laatii vahvistuksen. See [Master ↔ Client control](../RemoteFeatures/ClientMasterControl.md).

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
