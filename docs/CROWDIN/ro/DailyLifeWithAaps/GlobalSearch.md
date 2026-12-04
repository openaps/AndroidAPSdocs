(global-search)=
# Căutare globală

**AAPS** v4 are o casetă de **căutare globală** în partea de sus a ecranului principal. Type a word and it looks across the whole app at once — plugins, dialogs, settings screens, individual preferences — and, if you are online, the **AndroidAPS documentation** too. It is the fastest way to jump to a setting or screen without remembering where it lives.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Deschiderea căutării

Tap the **🔍 Search** field at the top of the **Overview** (next to the ☰ menu). Start typing and results appear as you type (after a short pause), grouped by category:

![Rezultatele căutării globale, grupate pe categorii](../images/v4/Search/search_results.png)

While the box is empty, **AAPS** shows your **Recent searches**, newest first (up to ten). Tap one to run that search again, or tap the **✕** at the end of a row to remove only that search from the list. A search is added to the list when you open one of its results, so half-typed words are not kept. The list is stored on this phone only: it is not included in a settings export and is not sent to **AAPSClient**.

Clear the box with the **✕**, or close search with the device **Back** button.

---

## Search in English *or* your own language

This is the part worth knowing: search matches against **both** the text in your **selected language** **and** the original **English** text.

- If your app is in, say, German or Czech, you can type the **localized** word **or** the **English** word — either finds the setting.
- A match on the **localized** title ranks highest, then the **English** title, then the localized and English **descriptions**.
- Matching ignores **accents/diacritics** (so *ů* matches *u*, *é* matches *e*) and is **case-insensitive**.

This means a guide or forum post written in English still leads you to the right setting even when your phone shows everything translated.

---

## What search covers

Rezultatele sunt grupate în aceste categorii:

- **Plugins** — every plugin visible in your build (the same ones listed under [Configuration](../SettingUpAaps/ConfigBuilder.md)). Each plugin row carries its **enable switch**, so you can enable or disable a plugin right from the results — tapping the row of a disabled (toggleable) plugin enables it. If your settings are [protected](#Preferences-settings-protection), switching a plugin asks for your settings password.
- **Dialogs** — the treatment/action and management screens (Bolus wizard, Insulin, Extended bolus, Calibration, Temp Target, Profile, …). Ecranele care nu se aplică versiunii dumneavoastră sunt omise (de exemplu *Asociați cu dispozitivul principal* pe un dispozitiv principal, *Clienți autorizați* pe un client).
- **Preference categories** — the settings **screens** and sub-screens, both built-in (General, Appearance, Protection, Alerts, Maintenance, …) and from plugins, plus the small settings groups reached from dialogs (Fill buttons, Insulin/Carbs button steps, status-light thresholds, wizard settings, …).
- **Preferences** — every **individual setting** that has a title. These are filtered to your build/mode, so you only see settings that actually apply (APS / NSClient / pump-control).
- **Documentation** — pages from the online **AndroidAPS docs** (see below).

```{admonition} Settings that belong to a disabled plugin
:class: note
A preference whose plugin is currently **disabled** still shows up — **greyed out** and not tappable — with a *“Plugin … disabled”* note, so you can tell the setting exists and which plugin to enable to reach it.

![A greyed-out setting from a disabled plugin](../images/v4/Search/search_disabled_plugin.png)
```

---

## Rezultate din documentație (online)

While the local search runs, **AAPS** also queries the official **AndroidAPS documentation** (hosted on ReadTheDocs) in parallel. Matching pages appear in a **Documentation** group at the bottom, each with a 📖 icon, the section title and a short snippet:

![Documentation (wiki) results with snippets](../images/v4/Search/search_documentation.png)

- If the documentation is translated into your app language, **AAPS** searches the translated pages and the English pages at the same time. Paginile în limba dumneavoastră apar primele, apoi paginile în engleză care nu au fost deja găsite.
- Tapping a documentation result opens that page in your **browser**.
- Documentation search needs **internet** — when you are offline you get a *“Documentation search requires internet connection”* note instead, and the local (in-app) results still work normally.

---

## Deschiderea unui rezultat

Tap a result to go straight to it:

- **Plugin** → opens that plugin.
- **Dialog** → opens that screen or dialog.
- **Preference category** → opens that settings screen.
- **Preference** → opens the setting **in place** (jumps to it within its screen).
- **Documentație** → deschide pagina în browser.

Opening settings and protected actions still respects your **[protection](#Preferences-protection)** (PIN/password), exactly as it would if you had navigated there by hand. After you act on a result you can press **Back** to return to your search results.

---

## Power-user shortcuts

Two special queries list a whole category at once:

- `%PLUGINS%` — list **all** plugins.
- `%DIALOGS%` — list **all** dialogs/action screens.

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
