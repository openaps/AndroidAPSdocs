(v4-changes)=
# What changed in AAPS v4

This page collects the notable **changes in behavior** between **AAPS** v3 and v4 — things that work differently, have moved, or have been removed — so existing users know what to expect when they update. See also the [Release Notes](ReleaseNotes.md) and the [update manual](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 has been removed

**AAPS** v3 shipped **two** Nightscout synchronization plugins:

- **NSClient** — the legacy client (the old Nightscout REST / socket.io API, also called *“v1”*), and
- **NSClientV3** — the client for the newer Nightscout **API v3**.

In **AAPS** v4 the legacy **NSClient (v1)** plugin has been **removed**. Only **NSClientV3** remains for synchronizing with Nightscout.

```{admonition} What you need to do
:class: important
Jos sinä (tai **AAPSClient**-seuraajasi) synkronoit vielä vanhalla **NSClient (v1)** -lisäosalla, vaihda **NSClientV3**:een ennen päivitystä tai sen jälkeen:

- Avaa **[Kokoonpano](../SettingUpAaps/ConfigBuilder.md) → Viestintä → NSClientV3**.
- Enter your **Nightscout URL** and an **access token** (NSClientV3 uses an access token, *not* the old API secret — see [creating a token](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Your Nightscout site must support the **API v3** (Nightscout 15 or newer).
- If you use **websockets**, enable or disable them on **both** the master and the follower — never on only one.
- Websockets are **mandatory** for remote control from **AAPSClient**, on both phones.
```

This affects only how the app talks to Nightscout; your data on Nightscout is unchanged.

---

## Alanavigointi: Hoidot, Tilanteet ja Hallinta

In **AAPS** v3 you moved around the app with a row of **tabs** (Overview, Actions, Treatments, …), and several features were **plugins** you enabled in the Config Builder (**Actions**, **Automation**, **Food**, …).

In **AAPS** v4 the tabs are gone, and so is the eye checkbox in the Config Builder that showed a plugin as a tab. The main screen is the **Overview**, and a **bottom navigation** gives you three sheets. **Toiminnot, Automaatio ja Ruoka eivät ole enää lisäosia** – [Kokoonpano](../SettingUpAaps/ConfigBuilder.md)-näkymässä (uudelleen nimetty Config Builder) ei ole mitään otettavaa käyttöön; niiden toiminnot ovat nyt näissä paneeleissa.

(v4changes-treatments)=
### Hoidot – syötä ja annostele

**Hoidot**-paneelissa kirjaat tai annostelet hoidon: **Boluslaskuri**, **Insuliini** (käsin annettu bolus), **Hiilihydraatit**, **Hoito** (insuliini ja hiilihydraatit yhdessä), **Kalibrointi**, **CGM** (avaa CGM-sovelluksesi, jos sellainen on määritetty) ja omat **[pikalaskurisi](../DailyLifeWithAaps/QuickWizards.md)**.

![Alhaalta nouseva Hoidot-paneeli](../images/v4/BehavioralChanges/treatments_sheet.png)

On a **Wear OS watch** the same treatments are entered from the watch's **AAPS menu** (Bolus wizard / Calculator, eCarbs, Treatment, …):

![The treatment actions in the watch's AAPS menu](../images/v4/BehavioralChanges/treatments_watch.png)

### Scenes

Tilanteisiin sopivat esiasetuksesi – katso [Tilanteet](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Hallinta – hallitse ja aktivoi

**Hallinta**-paneelissa hallitset ja aktivoit kaiken muun: **[Profiili](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Insuliiniasetukset** (insuliinimäärityksesi), **[Tilapäinen tavoite](../DailyLifeWithAaps/TempTargets.md)**, **[Pikalaskuri](../DailyLifeWithAaps/QuickWizards.md)**-esiasetukset, **[Tilanteet](../DailyLifeWithAaps/Scenes.md)**, **Automaatio**, **Ruoka**, **Pistokohtien kierto**, **Pumppu**, **[Valtuutetut clientit](../RemoteFeatures/ClientMasterControl.md)** – sekä pumpun toiminnot, jotka olivat ennen *Actions*-välilehdellä (**Jatkettu bolus**, **Peru tilapäinen basaali**, **Esitäyttö/täyttö**, **Sensorin asetus**, **Pumpun pariston vaihto**).

![Alhaalta nouseva Hallinta-paneeli](../images/v4/BehavioralChanges/manage_sheet.png)

All of your existing automation rules and food entries are kept; only the way you reach these features has changed.

(screens-action-tab)=
#### Where did the Actions tab go?

**AAPS** 3.x had an "Actions" tab. In **AAPS** 4 its functions live in other places:

* **Profiilin vaihto** ja **Profiilin prosenttiosuus**: napauta päänäkymässä [profiilin nimeä](#aaps-screens-profile--target) tai valitse **Hallinta → Profiili**. See [Change the Profile Percentage](#ProfileSwitch-change-percentage).
* **Tilapäinen tavoite**: paina päänäkymässä [tavoitetta](#aaps-screens-profile--target) tai valitse **Hallinta → Tilapäinen tavoite**.
* **Esitäyttö/täyttö**, **Sensorin asetus**, **Verensokerin mittaus** ja muut careportal-merkinnät: laajennetussa [tilapaneelissa](#aaps-screens-careportal), **Hallinta**-paneelissa tai [pikatoimintopalkin](../DailyLifeWithAaps/QuickLaunch.md) painikkeina.
* **Historiaselain**, **Tilastot** (TDD): **valikossa** (☰).

```{admonition} Profile switch and profile percentage
:class: note
In **AAPS** v3, a long press on the profile name opened the profile switch dialog (percentage, duration, Activity temp target). **AAPS** v4:ssä **napauta** profiilin nimeä (tai valitse **Hallinta → Profiili**) ja napauta sitten oikeassa alakulmassa olevaa pyöreää **▶**-painiketta, niin samat asetukset avautuvat. See [Change the Profile Percentage](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Settings protection now also locks the management screens

In **AAPS** v3, [Settings protection](#Preferences-settings-protection) asked for your password only when you opened the settings. You could still add or edit profiles in the **Local Profile** tab without it.

**AAPS** v4:ssä asetusten suojaus kattaa myös muokkaamisen hallintanäkymissä: **Profiili**, **Insuliiniasetukset**, **Tilapäinen tavoite** ja **Pikalaskuri**. If your settings are locked, these screens open **read-only**:

- You can browse the entries and **▶ Activate** or use them.
- **Lisää / Muokkaa / Kloonaa / Poista** -painikkeet ovat **piilossa**. Only the **✏️ pencil** in the top bar shows that you can unlock editing.

![The read-only Profile screen — only Activate at the bottom, pencil in the top bar](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
To add, edit, clone or delete an entry, tap the **✏️ pencil** in the top bar and enter your settings password (or use biometrics). The buttons appear.

Jos sinun ei tarvitse suojata asetuksiasi, voit poistaa asetusten suojauksen käytöstä kohdassa **Asetukset → Suojaus**.
```

---

(v4changes-active-insulin)=
## The insulin in use can't be edited

In **AAPS** v3, you could change the DIA of the insulin you were using at any time.

**AAPS** v4:ssä insuliini, jonka kohdalla on merkintä **AKTIIVINEN** näkymässä **Hallinta → Insuliiniasetukset**, näkyy harmaana: et voi muokata tai poistaa sitä.

When you upgrade, **AAPS** keeps the insulin and DIA that your v3 profile switches already stored. If it finds older records whose insulin is known but whose DIA is not, it uses a default DIA for them and shows a message once, for example *Older records had no insulin duration, so 9.0 hours was used for Lyumjev. Check your insulin settings — already migrated records are not updated afterwards.* Check your insulin settings when you see it.

When you [import settings](../Maintenance/ExportImportSettings.md) exported from **AAPS** 3.x, **AAPS** adds the insulin of that backup to your insulin list and tells you which one, for example *Added to your insulin list from the backup: Free-Peak Oref 38m 6h U100.* This insulin is not in use yet: select the right insulin when you activate your profile, and do this before Nightscout downloads your older treatments.

```{admonition} What you need to do
:class: important
To change the DIA or peak, add a new insulin with **+**, adjust it, save it and **▶ Activate** it. See [Changing the insulin in use](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## AAPSClient remote control needs pairing

In **AAPS** v3, **AAPSClient** controlled **AAPS** by writing care-portal treatments to Nightscout, and could not deliver a bolus.

In **AAPS** v4, the client and the main phone are **paired** once, and every command is signed. The main phone checks and confirms each command, and a client can now also deliver a bolus.

- Each client has a **[role](#client-master-control-roles)** that limits what it may do.
- While client control is on, the main phone is in **[hardened mode](#client-master-control-hardened-mode)**: treatments and changes typed directly into Nightscout (the website, other apps) are no longer applied.
- Each client gets a **[Nightscout token of its own](#client-master-control-own-token)** with only the rights it needs.

```{admonition} What you need to do
:class: important
Pair each **AAPSClient** with the main phone: see [Master ↔ Client control](#client-master-control). With an admin token on the main phone, the main phone shows a QR code that sets up and pairs the client in one scan. If you used to enter treatments on the Nightscout website, enter them on a paired client instead.
```

---

## Duplicate BG data now switches the loop to Low Glucose Suspend

When **AAPS** receives the same BG reading twice (a red warning badge on the BG source shortcut in the bottom bar), it cannot calculate your trend reliably, so it stops giving correction insulin.

In **AAPS** v3 this happened quietly in the background: your loop still showed as **Closed Loop**, even though it could no longer correct.

In **AAPS** v4 the change is visible. Closed loop vaihdetaan **Low Glucose Suspend** -tilaan, ja loop-ikkuna kertoo syyn: *"LGS-tila verensokerilähteen kaksoisarvojen vuoksi"*. **AAPS** can still reduce or suspend your basal to protect you against lows.

```{admonition} What you need to do
:class: important
Find and remove the duplicate readings — see [BG warning sign](#aaps-screens-bg-warning-sign).

Once they are gone, **AAPS** stays in **Low Glucose Suspend**. It does not go back to **Closed Loop** on its own: press and hold the loop icon and select **Closed Loop** again.
```

---

(v4changes-tidepool)=
## Tidepool: data now shows under the device name AAPS

In **AAPS** v3, the data uploaded to [Tidepool](../SettingUpAaps/Tidepool.md) was shown in Tidepool under another device name.

In **AAPS** v4, the data is shown under the device name **AAPS**. After the update, **AAPS** starts a new data set in Tidepool. Your older data stays in Tidepool under the old device name.

```{admonition} What you need to do
:class: important
Usually nothing: new data simply appears under **AAPS**.

**Älä** suorita toimintoa ”**Täysi synkronointi**”, kun vanhat tiedot ovat vielä Tidepoolissa: samat tiedot olisivat silloin siellä kahteen kertaan. Jos haluat kaikki tietosi uudelle nimelle, käytä ensin [Tidepool-näkymän](#tidepool-menu) ”**Poista kaikki tiedot**” -painiketta (se poistaa myös **AAPS**:n lataamat vanhat tiedot) ja suorita sitten ”**Täysi synkronointi**”. Only the data still stored in **AAPS** on your phone can be uploaded again.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
