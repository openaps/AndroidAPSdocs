(quickwizards)=
# Pikalaskurit (yhden napautuksen bolukset)

**Pikalaskuri** on tallennettu yhden napautuksen painike toistuvaa ateriaa tai tilannetta varten. Siihen on tallennettu kiinteä määrä **hiilihydraatteja** (ja tapa annostella niille), joten voit annostella boluksen — tai pelkästään kirjata hiilihydraatit — yhdellä napautuksella ja vahvistuksella sen sijaan, että avaisit koko boluslaskurin joka kerta.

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

Editorin tärkeimmät kentät ovat:

- **Painikkeen teksti** — painikkeessa näkyvä teksti.
- **Hiilihydraatit** ja **Hiilihydraattien aika** — hiilihydraattimäärä ja sen aikasiirtymä.
- **Voimassaoloaika** — katso [Voimassaolo](#quickwizard_validity).
- **Laskurin asetukset** ja **Laitteen valinta** — katso alla.

---

## Kolme tilaa

Editorin yläreunan valitsin — **Laskuri / Insuliini / Hiilihydraatit** — määrää, **mitä painike tekee**, kun sitä napautetaan:

- **Laskuri** — suorittaa koko **boluslaskurin** määritetyille hiilihydraateille käyttäen nykyistä **verensokeria, IOB:tä, COB:tä ja trendiä** (alla olevien *Laskurin asetukset* -asetusten mukaan). Se annostelee *lasketun* boluksen ja kirjaa hiilihydraatit. Tämä on perinteinen pikalaskuri.
- **Insuliini** — annostelee **kiinteän, ennalta asettamasi insuliinimäärän** — ilman laskentaa.
- **Hiilihydraatit** — kirjaa määritetyt **hiilihydraatit ainoastaan**, **ilman bolusta**.

---

## Laskurin asetukset (Laskuri-tila)

**Laskuri**-tilan painikkeelle valitset, mitä tietoja laskenta käyttää:

- **Käytä VS:ää**, **Käytä COB:tä**, **Käytä IOB:tä** (ja *Vain positiivinen IOB*), **Käytä trendiä** (*Kaikki / Vain positiivinen / Vain negatiivinen*), **Käytä tilapäistä tavoitetta**, **Käytä hälytystä**.
- **Boluksen prosenttiosuus** — skaalaa laskettua bolusta.
- **Lisää eCarbs** — ajastaa lisäksi jatketut hiilihydraatit.

![Laskurin asetukset, Boluksen prosenttiosuus ja Laitteen valinta](../images/v4/QuickWizard/quickwizard_options.png)

---

## Voimassaolo — milloin painike näkyy

(quickwizard_validity)=

**Voimassaoloaika** (*Alkaen / Asti*) määrää, **milloin** pikalaskuri näytetään ja on käytettävissä. Esimerkiksi aikavälille **06:00–10:00** asetettu painike näkyy vain aamulla — joten *Breakfast*-pikalaskuri ei sotke näyttöäsi (eikä tule napautetuksi vahingossa) päivällisellä. Aikavälin ulkopuolella painike on piilotettu **Hoidot**-valikosta ja [pikatoimintopalkista](QuickLaunch.md). Työkalupalkin painiketta ei poisteta: se palaa, kun aikaväli alkaa uudelleen.

Kun voimassaoloaika on alle 4 tuntia, painike piilotetaan myös 30 minuutiksi käytön jälkeen, jotta samaa ateriaa ei syötetä vahingossa kahdesti.

---

## Käyttökohdat — missä sitä käytetään

**Laitteen valinta** -kytkimet määräävät, missä kukin pikalaskuri näkyy:

- **Näytä puhelimessa** — se näkyy **[Hoidot](../Maintenance/V4Changes.md)-valikossa** (laskettu annos näkyy suoraan painikkeessa). Puhelimessa näkyvän pikalaskurin voi myös **kiinnittää pikatoimintopainikkeeksi yleisnäkymään**: avaa *Määritä pikatoiminnot* (⚙ [pikatoimintopalkissa](QuickLaunch.md)) ja lisää se **Pikalaskuri** -luokasta.
- **Näytä kellossa** — se näkyy **Wear OS -kellon Pikalaskuri-ruudussa** (pyyhkäise siihen kellon ruutukarusellissa ja suorita painike napauttamalla — samoin kuin [Tilanne-ruudussa](#scenes-from-watch)).

```{admonition} Don't see Device Selection?
:class: note
**Laitteen valinta** -osio näkyy editorissa vain, kun **Wear**-lisäosa on käytössä ja sen **Wear-ohjaus** -asetus on päällä. Muuten jokainen pikalaskuri näkyy yksinkertaisesti puhelimessa.
```

Puhelimessa pikalaskurit näkyvät alhaalta nousevan **Hoidot**-paneelin yläosassa:

![Pikalaskurit (ylhäällä) avoimessa Hoidot-paneelissa](../images/v4/QuickWizard/quickwizard_in_treatments.png)

…ja pikatoimintopainikkeena yleisnäkymässä:

![Pikalaskurin pikatoimintopainike yleisnäkymässä](../images/v4/QuickWizard/quickwizard_overview.png)

![Pikalaskuri-ruutu Wear OS -kellossa](../images/v4/QuickWizard/quickwizard_watch_tile.png)

Yhdistetty **client**-laite (**AAPSClient**) voi myös käynnistää pikalaskurin — **master**-laite laskee ja annostelee sen (katso [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md)).

Käynnistettiinpä pikalaskuri mistä tahansa, sen napauttaminen näyttää aina **vahvistuksen** (master-laitteen laatiman vahvistuksen, kun se käynnistetään client-laitteesta tai kellosta) ennen kuin mitään annostellaan.

Pikalaskuri hylätään, jos sen annos on suurempi kuin maksimibolus tai jos sen hiilihydraatit tai eCarbs ovat suurempia kuin hiilihydraattien enimmäismäärä (esimerkiksi sen jälkeen, kun olet laskenut rajaa). Kun hiilihydraatit ylittävät rajan, painike **Hoidot**-valikossa on pois käytöstä. Muokkaa pikalaskuria tai rajaa.

---

## Lisääminen ja poistaminen

- **➕ Add** — luo uusi pikalaskuri.
- **⧉ Kloonaa** — kopioi olemassa oleva pohjaksi.
- **🗑️ Delete** — poista pikalaskuri.

Kun pikalaskureita on kaksi tai enemmän, voit myös muuttaa niiden järjestystä karusellissa: napauta yläpalkin **Järjestä uudelleen**-kuvaketta (⇅), siirrä keskellä olevaa korttia **◀ / ▶ -siirtopainikkeilla** ja vahvista sitten **✓**-painikkeella. (Painikkeet näyttävät samalta kuin [profiilien järjestyksen muuttamisessa](ProfileSwitch-ProfilePercentage.md).)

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
