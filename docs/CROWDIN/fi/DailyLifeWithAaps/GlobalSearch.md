(global-search)=
# Yleinen haku

**AAPS** v4 has a **global search** box at the top of the main screen. Kirjoita sana, niin haku käy läpi koko sovelluksen kerralla — lisäosat, valintaikkunat, asetusnäkymät ja yksittäiset asetukset — ja, jos olet verkossa, myös **AndroidAPS-dokumentaation**. It is the fastest way to jump to a setting or screen without remembering where it lives.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Opening search

Napauta **🔍 Hae** -kenttää **päänäkymän** yläreunassa (☰-valikon vieressä). Start typing and results appear as you type (after a short pause), grouped by category:

![Global search results, grouped by category](../images/v4/Search/search_results.png)

Kun kenttä on tyhjä, **AAPS** näyttää **Viimeisimmät haut** -luettelon, uusin ensin (enintään kymmenen). Tap one to run that search again, or tap the **✕** at the end of a row to remove only that search from the list. A search is added to the list when you open one of its results, so half-typed words are not kept. The list is stored on this phone only: it is not included in a settings export and is not sent to **AAPSClient**.

Tyhjennä kenttä **✕**-painikkeella tai sulje haku laitteen **Takaisin**-painikkeella.

---

## Search in English *or* your own language

This is the part worth knowing: search matches against **both** the text in your **selected language** **and** the original **English** text.

- If your app is in, say, German or Czech, you can type the **localized** word **or** the **English** word — either finds the setting.
- A match on the **localized** title ranks highest, then the **English** title, then the localized and English **descriptions**.
- Matching ignores **accents/diacritics** (so *ů* matches *u*, *é* matches *e*) and is **case-insensitive**.

This means a guide or forum post written in English still leads you to the right setting even when your phone shows everything translated.

---

## What search covers

Results are grouped into these categories:

- **Lisäosat** — jokainen buildissasi näkyvä lisäosa (samat, jotka on lueteltu [kokoonpanossa](../SettingUpAaps/ConfigBuilder.md)). Each plugin row carries its **enable switch**, so you can enable or disable a plugin right from the results — tapping the row of a disabled (toggleable) plugin enables it.
- **Valintaikkunat** — hoito-, toiminto- ja hallintanäkymät (Boluslaskuri, Insuliini, Jatkettu bolus, Kalibrointi, Tilapäinen tavoite, Profiili, …). Näkymät, jotka eivät koske buildiasi, jätetään pois (esimerkiksi *Yhdistä pariksi masterin kanssa* master-laitteessa ja *Valtuutetut clientit* client-laitteessa).
- **Asetusryhmät** — asetusten **näkymät** ja alanäkymät, sekä sisäänrakennetut (Yleiset, Ulkoasu, Suojaus, Hälytykset, Ylläpito, …) että lisäosien omat, sekä dialogeista avattavat pienet asetusryhmät (Täyttö-painikkeet, Insuliini- ja Hiilihydraatit-painikkeiden askeleet, tilavalojen kynnysarvot, boluslaskurin asetukset, …).
- **Asetukset** — jokainen **yksittäinen asetus**, jolla on otsikko. These are filtered to your build/mode, so you only see settings that actually apply (APS / NSClient / pump-control).
- **Dokumentaatio** — sivut verkossa olevasta **AndroidAPS-dokumentaatiosta** (katso alla).

```{admonition} Settings that belong to a disabled plugin
:class: note
A preference whose plugin is currently **disabled** still shows up — **greyed out** and not tappable — with a *“Plugin … disabled”* note, so you can tell the setting exists and which plugin to enable to reach it.

![A greyed-out setting from a disabled plugin](../images/v4/Search/search_disabled_plugin.png)
```

---

## Documentation results (online)

While the local search runs, **AAPS** also queries the official **AndroidAPS documentation** (hosted on ReadTheDocs) in parallel. Osuvat sivut näkyvät alareunassa **Dokumentaatio**-ryhmässä, kukin 📖-kuvakkeen, osion otsikon ja lyhyen otteen kanssa:

![Documentation (wiki) results with snippets](../images/v4/Search/search_documentation.png)

- If the documentation is translated into your app language, **AAPS** searches the translated pages and the English pages at the same time. Pages in your language come first, then the English pages that were not already found.
- Tapping a documentation result opens that page in your **browser**.
- Dokumentaatiohaku vaatii **internetyhteyden** — kun olet offline-tilassa, näet sen sijaan huomautuksen *“Dokumentaation haku vaatii internetyhteyden”*, ja paikalliset (sovelluksen sisäiset) tulokset toimivat edelleen normaalisti.

---

## Opening a result

Tap a result to go straight to it:

- **Plugin** → opens that plugin.
- **Valintaikkuna** → avaa näkymän tai valintaikkunan.
- **Preference category** → opens that settings screen.
- **Preference** → opens the setting **in place** (jumps to it within its screen).
- **Dokumentaatio** → avaa sivun selaimessasi.

Opening settings and protected actions still respects your **[protection](#Preferences-protection)** (PIN/password), exactly as it would if you had navigated there by hand. Kun olet käyttänyt tulosta, voit palata hakutuloksiin painamalla **Takaisin**.

---

## Power-user shortcuts

Two special queries list a whole category at once:

- `%PLUGINS%` — list **all** plugins.
- `%DIALOGS%` — listaa **kaikki** valintaikkunat ja toimintonäkymät.

---

```{admonition} The index stays current
:class: note
The search index is built the first time you search and kept ready after that. It is rebuilt automatically when you **enable/disable a plugin** or **change the app language**, so results always reflect your current setup.
```

---


<!-- =====================================================================
     Screenshots captured from a real master device (query "bolus"):
       - search_results.png        (categorized local results: Dialogs / Preference categories / Preferences)
       - search_disabled_plugin.png (greyed-out preference from a disabled plugin)
       - search_documentation.png   (online ReadTheDocs results with 📖 icon + snippets)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
