(quickwizards)=
# Pikalaskurit (yhden napautuksen bolukset)

**Pikalaskuri** on tallennettu yhden napautuksen painike toistuvaa ateriaa tai tilannetta varten. It carries a fixed amount of **carbs** (and how to dose for them), so you can deliver a bolus — or just log carbs — with a single tap and a confirmation, instead of opening the full bolus calculator every time.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Pikalaskurien avaaminen

Avaa **Hallinta**-näkymä (alareunan navigointi) ja valitse **Pikalaskuri** (*“Hallitse pikalaskurin esiasetuksia”*).

---

## Pikalaskurien hallinta

Pikalaskurisi näytetään **pyyhkäistävänä korttikarusellina** (jokaisessa kortissa näkyy painikkeen teksti, hiilihydraatit ja voimassaoloaika). Alla oleva editori määrittää **valitun** pikalaskurin. Alareunan toimintopalkissa on **➕ Lisää**, **⧉ Kloonaa**, **🗑️ Poista** ja **▶**-painike valitun pikalaskurin suorittamiseen.

![Pikalaskurieditori — tila, hiilihydraatit, syöntiaika ja voimassaoloaika](../images/v4/QuickWizard/quickwizard_editor.png)

The editor's main fields are:

- **Painikkeen teksti** — painikkeessa näkyvä teksti.
- **Hiilihydraatit** ja **Hiilihydraattien aika** — hiilihydraattimäärä ja sen aikasiirtymä.
- **Voimassaoloaika** — katso [Voimassaolo](#quickwizard_validity).
- **Laskurin asetukset** ja **Laitteen valinta** — katso alla.

---

## The three modes

Editorin yläreunan valitsin — **Laskuri / Insuliini / Hiilihydraatit** — määrää, **mitä painike tekee**, kun sitä napautetaan:

- **Laskuri** — suorittaa koko **boluslaskurin** määritetyille hiilihydraateille käyttäen nykyistä **verensokeria, IOB:tä, COB:tä ja trendiä** (alla olevien *Laskurin asetukset* -asetusten mukaan). It delivers the *calculated* bolus and records the carbs. Tämä on perinteinen pikalaskuri.
- **Insuliini** — annostelee **kiinteän, ennalta asettamasi insuliinimäärän** — ilman laskentaa.
- **Hiilihydraatit** — kirjaa määritetyt **hiilihydraatit ainoastaan**, **ilman bolusta**.

---

## Calculator Options (Wizard mode)

**Laskuri**-tilan painikkeelle valitset, mitä tietoja laskenta käyttää:

- **Käytä VS:ää**, **Käytä COB:tä**, **Käytä IOB:tä** (ja *Vain positiivinen IOB*), **Käytä trendiä** (*Kaikki / Vain positiivinen / Vain negatiivinen*), **Käytä tilapäistä tavoitetta**, **Käytä hälytystä**.
- **Boluksen prosenttiosuus** — skaalaa laskettua bolusta.
- **Lisää eCarbs** — ajastaa lisäksi jatketut hiilihydraatit.

![Calculator Options, Bolus percentage and Device Selection](../images/v4/QuickWizard/quickwizard_options.png)

---

## Validity — when the button appears

(quickwizard_validity)= **Voimassaoloaika** (*Alkaen / Asti*) määrää, **milloin** pikalaskuri näytetään ja on käytettävissä. Esimerkiksi aikavälille **06:00–10:00** asetettu painike näkyy vain aamulla — joten *Breakfast*-pikalaskuri ei sotke näyttöäsi (eikä tule napautetuksi vahingossa) päivällisellä. Aikavälin ulkopuolella painike on piilotettu **Hoidot**-valikosta ja [pikatoimintopalkista](QuickLaunch.md). A toolbar button is not deleted: it comes back when the window opens again.

When the valid time range is shorter than 4 hours, the button is also hidden for 30 minutes after you use it, so that the same meal is not entered twice by mistake.

---

## Invocation points — where you use it

**Laitteen valinta** -kytkimet määräävät, missä kukin pikalaskuri näkyy:

- **Näytä puhelimessa** — se näkyy **[Hoidot](../Maintenance/V4Changes.md)-valikossa** (laskettu annos näkyy suoraan painikkeessa). Puhelimessa näkyvän pikalaskurin voi myös **kiinnittää pikatoimintopainikkeeksi yleisnäkymään**: avaa *Määritä pikatoiminnot* (⚙ [pikatoimintopalkissa](QuickLaunch.md)) ja lisää se **Pikalaskuri** -luokasta.
- **Näytä kellossa** — se näkyy **Wear OS -kellon Pikalaskuri-ruudussa** (pyyhkäise siihen kellon ruutukarusellissa ja suorita painike napauttamalla — samoin kuin [Tilanne-ruudussa](#scenes-from-watch)).

```{admonition} Don't see Device Selection?
:class: note
**Laitteen valinta** -osio näkyy editorissa vain, kun **Wear**-lisäosa on käytössä ja sen **Wear-ohjaus** -asetus on päällä. Muuten jokainen pikalaskuri näkyy yksinkertaisesti puhelimessa.
```

Puhelimessa pikalaskurit näkyvät alhaalta nousevan **Hoidot**-paneelin yläosassa:

![Pikalaskurit (ylhäällä) avoimessa Hoidot-paneelissa](../images/v4/QuickWizard/quickwizard_in_treatments.png)

…and as a quick-action button on the overview:

![Pikalaskurin pikatoimintopainike yleisnäkymässä](../images/v4/QuickWizard/quickwizard_overview.png)

![Pikalaskuri-ruutu Wear OS -kellossa](../images/v4/QuickWizard/quickwizard_watch_tile.png)

Yhdistetty **client**-laite (**AAPSClient**) voi myös käynnistää pikalaskurin — **master**-laite laskee ja annostelee sen (katso [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md)).

Käynnistettiinpä pikalaskuri mistä tahansa, sen napauttaminen näyttää aina **vahvistuksen** (master-laitteen laatiman vahvistuksen, kun se käynnistetään client-laitteesta tai kellosta) ennen kuin mitään annostellaan.

Pikalaskuri hylätään, jos sen annos on suurempi kuin maksimibolus tai jos sen hiilihydraatit tai eCarbs ovat suurempia kuin hiilihydraattien enimmäismäärä (esimerkiksi sen jälkeen, kun olet laskenut rajaa). Kun hiilihydraatit ylittävät rajan, painike **Hoidot**-valikossa on pois käytöstä. Muokkaa pikalaskuria tai rajaa.

---

## Adding and removing

- **➕ Add** — luo uusi pikalaskuri.
- **⧉ Clone** — duplicate one as a starting point.
- **🗑️ Delete** — poista pikalaskuri.

Kun pikalaskureita on kaksi tai enemmän, voit myös muuttaa niiden järjestystä karusellissa: napauta yläpalkin **Järjestä uudelleen**-kuvaketta (⇅), siirrä keskellä olevaa korttia **◀ / ▶ -siirtopainikkeilla** ja vahvista sitten **✓**-painikkeella. (The controls look the same as [reordering profiles](ProfileSwitch-ProfilePercentage.md).)

Pikalaskurit kuuluvat synkronoituihin asetuksiin, joten ne jaetaan master-laitteen ja yhdistettyjen client-laitteiden kesken.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - quickwizard_editor.png   (Manage → QuickWizard: carousel, mode, carbs, carb time, valid time range)
       - quickwizard_options.png  (Calculator Options, Bolus percentage, Device Selection)
       - quickwizard_overview.png (the QuickWizard quick-action button on the overview)
       - quickwizard_watch_tile.png (the Wear OS QuickWizard tile)
     No QuickWizard was actually run (no bolus delivered).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
