# Configuration (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
**Config Builder** on nyt nimeltään **Kokoonpano**, ja se löytyy **valikosta** (☰). Katso [Mitä AAPS v4:ssä muuttui](#v4-changes).
```

**Kokoonpano**-näkymässä valitset, mitkä lisäosat (plugins) ovat käytössä (CGM, pumppu, APS-algoritmi, herkkyys, synkronointi, …) and open each plugin and its settings. The [walkthrough](#configuration-v4) is below; the rest of this page describes each section in detail.

(configuration-v4)=
## Kokoonpano-näkymä AAPS v4:ssä

Napauta **AAPS** v4:ssä päänäkymän **vasemmassa yläkulmassa** olevaa **valikkoa** (☰) ja valitse **Kokoonpano** (_“Määritä kokoonpanosi (CGM, pumppu, …) ja ota ominaisuuksia käyttöön”_).

![Vasemman yläkulman valikko ja sen Kokoonpano-kohta](../images/v4/Configuration/configuration_menu.png)

Lisäosat on ryhmitelty **luokkiin** — esimerkiksi _Tasoitus_, _Kalibrointi_, _Herkkyyden tunnistus_, _APS_, _Viestintä_ ja _Yleiset_. Each row shows the category name and the **currently active** plugin (e.g. _APS → OpenAPS SMB_). Tap a row to open a category.

![Kokoonpano-näkymä, jossa näkyvät lisäosien luokat](../images/v4/Configuration/configuration_plugins.png)

Inside a category you see the plugins available for it. Yhden valinnan luokissa valitset käytössä olevan lisäosan; joissakin luokissa voi valita useita (_“Valitse kaikki sopivat”_). Each plugin offers two actions:

- **Avaa lisäosa** — avaa lisäosan oman näkymän.
- **Asetukset** — avaa lisäosan asetukset (asetukset voivat olla ryhmitelty laajennettaviin osioihin).

![Luokka ja sen lisäosat, joissa kussakin on ”Avaa lisäosa” ja ”Asetukset”](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### The mobile icon — “synced from the master”

A small **mobile (phone) icon** next to a category or setting means that item is **synchronized from the master** — its value/selection is delivered to this device over the NSClientV3 (Nightscout) channel.

**Client-laitteessa** (**AAPSClient**) nämä kohteet **pidetään synkronoituina master-puhelimen kanssa**. Kuvake näkyy vain client-laitteessa, joten se ei näy yllä olevassa kuvakaappauksessa, joka on otettu **AAPS**-pääsovelluksesta. Client-laitteessa se näkyy yleensä kohdissa _Tasoitus_, _Kalibrointi_, _Herkkyyden tunnistus_ ja _APS_. Se, miten master ja client-laitteet pysyvät yhdenmukaisina — ja mitä asetuksia voit muuttaa kummastakin laitteesta — kuvataan kohdassa [Master ↔ Client -ohjaus](#client-master-config-prefs).

The same icon also appears **inside the settings**, next to the individual preferences that are synced. Alla olevassa esimerkissä kuvake on asetuksessa _Imeytymisen katkaisu_; asetukset, joissa kuvaketta ei ole, määritetään laitekohtaisesti:

![A plugin's settings — the mobile icon marks the synced preferences](../images/v4/ClientMaster/preferences_synced_icon.png)

Items **without** the icon are configured **per device**. The most important example is the **NSClientV3 (Communication)** connection itself — the **Nightscout URL**, **access token** and **websockets** are set on each phone individually, so they do **not** show the mobile icon.

---

(Config-Builder-tab-or-hamburger-menu)=
## Opening a plugin screen

Each plugin screen is opened in one of these ways (the tabs and the eye checkbox of **AAPS** v3 are gone, see [What changed in AAPS v4](#v4-changes)):

- **Kokoonpano** → lisäosan luokka → **Avaa lisäosa**,
- alanavigoinnin **Hallinta**-paneeli useimmin käyttämillesi näkymille (Profiili, Insuliiniasetukset, Pumppu, Automaatio, Ruoka...),
- itse lisäämäsi [pikatoimintopalkin](../DailyLifeWithAaps/QuickLaunch.md) painike,
- päänäkymän **hakupalkki**.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## Profile

This module cannot be disabled as it is a core part of **AAPS**.

See [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md) for a basic understanding of what goes inside your **Profile**.

(insulin)=
(Config-Builder-insulin)=
## Insulin

![Insulin settings](../images/manage/insulin_settings.png)

**AAPS** 4:ssä insuliini ei ole enää **Kokoonpano**-näkymässä valittava lisäosa. Avaa **Hallinta → Insuliiniasetukset** ja määritä käyttämäsi insuliini.

The insulin editor lets you:

- anna insuliinille **Insuliinin lempinimi**, jotta se on helppo tunnistaa,
- aseta **Huippu** (aika insuliinin suurimpaan vaikutukseen minuutteina) ja **DIA** (insuliinin vaikutusaika tunteina) joko kirjoittamalla arvo tai **–** / **+** -painikkeilla,
- napauta jotakin **Lataa huippuaika lähteestä** -esiasetuspainiketta — **Novorapid** (75 min), **Fiasp** (55 min) tai **Lyumjev** (45 min) — niin kyseisen insuliinin tavallinen huippuaika täytetään yhdellä kertaa.

The allowed ranges are the same whatever insulin you use:

- **DIA**: 5 to 9 hours (5 to 10 hours if the patient type is set to **Pregnant**). See [Duration of insulin action (DIA) and peak](#Config-Builder-insulin-dia) to choose a value.
- **Huippu**: 35–120 minuuttia.

Editorin alareunassa näkyvät **IOB**- (aktiivinen insuliini) ja **Aktiivisuus**-käyrät päivittyvät, kun muutat arvoja, joten näet heti, miten asetuksesi muovaavat insuliinin vaikutusta.

More information to understand the Insulin Profile as shown in **AAPS** [here](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### Changing the insulin in use (DIA or peak)

Insuliini, jossa on merkintä **AKTIIVINEN**, on se, jota käytössä oleva profiilisi käyttää. Its fields are greyed out: you cannot edit or delete it. This way, the insulin name shown in your running profile always matches the settings actually in use.

To change the DIA or peak you are using:

1. Avaa **Hallinta → Insuliiniasetukset**. If the screen opens read-only (a **✏️ pencil** in the top bar), tap the pencil and unlock your settings.
2. Napauta **+** (_Lisää uusi insuliini_). **AAPS** creates a copy of the insulin shown on screen.
3. Aseta uusi **Huippu** ja/tai **DIA** ja napauta sitten tallennuskuvaketta (oikeassa yläkulmassa).
4. Tap **▶** (_Activate insulin_) and confirm. Uusi insuliini saa merkinnän **AKTIIVINEN**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** adds the peak, DIA and concentration to the insulin name automatically (for example _Fiasp 55m 8h U100_), so you can tell your configurations apart at a glance.
```

You can delete the old insulin once it is no longer active.

### ”Lataa huippuaika lähteestä” -esiasetukset

In **AAPS** 4 there is no list of insulin types to choose from. Kaikki insuliinit käyttävät samaa eksponentiaalista aktiivisuuskäyrää; vain niiden **Huippu** ja **DIA** eroavat. Insuliinieditorin **Lataa huippuaika lähteestä** -esiasetukset täyttävät yleisimpien insuliinien suositellun huippuajan yhdellä napautuksella (pieni ⓘ **Lataa huippuaika lähteestä** -kohdan vieressä luettelee ne huippuarvoineen). Voit silti säätää **Huippu**- ja **DIA**-arvoja jälkikäteen.

Only change the peak away from its recommended value if you understand the effect of doing so. The [insulin curve graph](#AapsScreens-insulin-profile) helps you to understand the curves.

#### Novorapid

![Insulin curve with the Novorapid peak](../images/Profile/ConfBuild_Insulin_RAO.png)

- recommended for Humalog, Novolog and Novorapid (called _Rapid-Acting Oref_ in **AAPS** v3)
- Peak = 75 minutes after injection

#### Fiasp

![Insulin curve with the Fiasp peak](../images/Profile/ConfBuild_Insulin_URO.png)

- recommended for Fiasp (called _Ultra-Rapid Oref_ in **AAPS** v3)
- Peak = 55 minutes after injection

(Config-Builder-lyumjev)=
#### Lyumjev

![Insulin curve with the Lyumjev peak](../images/Profile/ConfBuild_Insulin_L.png)

- recommended for Lyumjev
- Peak = 45 minutes after injection

#### Custom peak

- **AAPS** 4:ssä ei ole erillistä ”Free-Peak Oref” -insuliinityyppiä: syötä mikä tahansa **Huippu** (35–120 minuuttia) suoraan [insuliinieditorissa](#Config-Builder-insulin) ilman esiasetusta.
- A custom peak is useful if you use an insulin that is not in the list, or a mixture of different insulins.

(Config-Builder-insulin-dia)=
### Duration of insulin action (DIA) and peak

```{warning}
In looping, decreasing DIA or peak will always increase administered insulin. DIA works differently in AAPS than in commercial AID systems, and careless changes to these settings can change insulin dosing in a way which is much larger or smaller than expected.
```

AAPS mallintaa insuliinin vaikutuksen aikajanaa matemaattisella kaavalla, joka määritetään **DIA**-asetuksella ja siihen läheisesti liittyvällä **Huippu**-asetuksella (huippuaika). DIA is the theoretical duration until IOB reaches zero and peak is the point in time when the effect of insulin is strongest. This yields an IOB curve and an activity curve, which is simply the **rate** of IOB decay.

Consider that when AAPS is looping, it's normal to have periods of [zero-temping](#Open-APS-features-super-micro-bolus-smb). This missing basal insulin is fully subtracted from the IOB, explaining why IOB will in practice reach zero many hours earlier than the configured DIA. Voit tarkastella [bolus-IOB:tä ja basaali-IOB:tä](#aaps-screens-iob-cob-basal-sens) erikseen päänäkymästä.

Määritä DIA ja huippuaika napauttamalla päänäkymässä **Hallinta** ja sitten **Insuliiniasetukset**. AAPS displays the active insulin configuration like this:

![Sample insulin configuration](../images/manage/insulin_profile.png)

In this example, the peak setting is 55 minutes, DIA is 8 hours and [insulin concentration](#Insulin-Concentration) is the standard 100 IU/mL.

Due to the influence of zero-temping explained above and the formula used for IOB decay in AAPS, most users set a clearly higher DIA than in commercial systems. In general, many people find that a **DIA** of 9h works well for them. After you have more experience with AAPS and have a well-tuned profile, you can try to find personalized DIA and peak settings with the information below.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

Since the basal rate has an indirect influence on IOB decay in AAPS, it follows that too high basal rates can mask too high DIA, and vice versa. It makes sense to first carefully tune basal rates before adjusting DIA and peak. Additionally, consider that the DIA and peak settings interact, in the sense that the effect of DIA depends on peak, and vice versa.

These charts show the exact impact of DIA and peak on the IOB curves, across the range of allowed values.

Adjusting DIA:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

Adjusting peak:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

Finally, a comparison adjusting DIA and peak in parallel. The logic here is that both values are adjusted in the same relative amounts, so that `49/35 ~ 7/5`. Or similarly, `120/93 ~ 9/7`. The intervals will be consistent regardless of the baseline DIA or peak, as long as the relative change is the same for both.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

Note that when DIA and peak are adjusted in this fashion, every point in the curve will shift by the same relative amount.

````

#### Further reading on DIA and peak configuration

- [Technical details and historical background from the AAPS predecessor, OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) on Diabettech.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) on See My CGM (archive).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) and other articles on Bionic Wookie, recommending a DIA of 9h for Lyumjev, Fiasp, NovoRapid, Humalog.

(Config-Builder-bg-source)=
## BG Source
Select the blood glucose source you are using. See [BG Source](../Getting-Started/CompatiblesCgms.md) page for more setup information.

![Kokoonpano > Verensokerilähde](../images/v4/Configuration/configuration_bg_source.png)

Scroll down to see the other sources:

![Kokoonpano > Verensokerilähde, jatkoa](../images/v4/Configuration/configuration_bg_source_2.png)

![Kokoonpano > Verensokerilähde, luettelon loppu](../images/v4/Configuration/configuration_bg_source_3.png)

- [xDrip+ BG](../CompatibleCgms/xDrip.md) - also for compatible apps such as [Juggluco](../CompatibleCgms/Juggluco.md)
- [NSClient BG](../CompatibleCgms/CgmNightscoutUpload.md) - only if you know what you are doing, see [BG Source](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp - only version 4.15.57 and newer are supported
- [BYODA (Build Your Own Dexcom App)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- MicroTech CGM -sovellus - Aidex / LinX CGM -järjestelmälle
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) - Tomato App for MiaoMiao device
- [Glunovo](https://infinovo.com/) - Glunovo App for Glunovo CGM system
- Intelligo - Intelligo App
- Syai/Ottai - for the Syai and Ottai apps (see [Syai Tag](../CompatibleCgms/SyaiTagX1.md) and [Ottai](../CompatibleCgms/OttaiM8.md))
- SI App - patched SI App or Sibionics App for Sibionics CGM
- Sino App - patched app for Sinocare CGM
- Notification Reader - reads glucose values from the notifications shown by official CGM apps (Dexcom, Medtronic, Eversense, etc.)
- Instara - Instara App
- Random BG - generates random BG data for testing. Sen voi ottaa käyttöön vain engineering-versiossa (kehittäjäversio) **Virtuaalipumppu**-lisäosan kanssa, joten tavallisessa **AAPS**-asennuksessa sitä ei voi käyttää.

## Tasoitus

![Kokoonpano > Tasoitus](../images/v4/Configuration/configuration_smoothing.png)

Katso [Verensokeritietojen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Calibration

Choose how **AAPS** treats the values it receives from your sensor:

- **Ei kalibrointia**: sensoriarvoja käytetään sellaisenaan. Use this when the sensor is already factory-calibrated and accurate. This is the default.
- **Lineaarinen kalibrointi**: **AAPS** korjaa sensoriarvoja kulmakertoimella (slope) ja siirtymällä (offset), jotka se laskee sormenpäämittaustesi merkinnöistä.

**Lineaarinen kalibrointi** -asetuksen käyttö:

1. Valitse **Kalibrointi**-luokasta **Lineaarinen kalibrointi**.
2. Kun otat uuden sensorin käyttöön, kirjaa sensorin vaihto: käytä kalibrointinäkymän **Kirjaa sensorin vaihto** -toimintoa tai tee Careportalissa CGM sensor insert -merkintä. This tells **AAPS** when the sensor session started. Jos **AAPS** huomaa lukemissa yli 30 minuutin aukon, se voi pyytää sinua merkitsemään sensorin vaihdon; tämä kehote näkyy vain master-puhelimessa, ei client-laitteessa.
3. Avaa lisäosa ja napauta **Lisää kalibrointi**. Enter your fingerstick value. **AAPS** pairs it with the sensor value from the last 10 minutes.

A calibration is accepted only when:

- a sensor change is logged and at least **2 hours** have passed since then (warm-up),
- your glucose is stable. If it changes too fast, the dialog tells you and shows the limit,
- there is a CGM reading from the last 10 minutes,
- it is for the current moment. You cannot enter older fingerstick values.

How the correction works:

- **AAPS** draws a straight line through the pairs of the current sensor: `corrected value = slope × sensor value + offset`.
- Newer pairs count more than older ones: a pair that is 2 days old counts about 37 %, a 4-day-old pair about 14 %. The line therefore follows your sensor as it drifts.
- At least **2 pairs** are needed.
- If the pairs are close together (less than 54 mg/dL / 3 mmol/L apart), only the values are shifted (offset, no slope).
- The slope is kept between 0.55 and 1.6. A slope outside this range is limited to the nearest value.
- Safety limit: if the correction at 100 mg/dL (5.5 mmol/L) would be more than ±30 mg/dL (1.7 mmol/L), no correction is applied. This protects you from a wrong entry.

What it changes:

- Korjattua arvoa käytetään kaikkialla: päänäkymän verensokeriarvossa, kuvaajassa ja loopissa. The sensor readings themselves are not changed. The correction is applied on top, also to the earlier readings of the current sensor.
- A new sensor change starts from zero. Pairs from earlier sensors no longer count.
- On the graph, a calibration is shown as a marker at the fingerstick value.
- Kalibroinnit synkronoidaan Nightscoutin kautta, joten client-laitteesi näyttävät samat korjatut arvot.

Check and remove entries:

- **Avaa lisäosa** näyttää tilan (esimerkiksi _Slope 0.85, mid-range correction -0.4_), kaavion pareistasi ja niiden suorasta sekä merkintöjen luettelon.
- If an entry is wrong (for example, you had sugar on your finger), tap the bin icon next to it. The line is calculated again at once.

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+ has its own calibration. Calibrate in one place only, so that the sensor values are not corrected twice.
```

```{admonition} Calibrate with care
:class: warning
A wrong fingerstick value leads to wrong glucose values and therefore to wrong insulin dosing. Wash your hands before measuring, and do not calibrate while your glucose is changing fast.
```

![Kokoonpano > Kalibrointi](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## Pump
Select the pump you are using. See [Compatible pumps](../Getting-Started/CompatiblePumps.md) page for more setup information.

![Kokoonpano > Pumppu](../images/v4/Configuration/configuration_pump_list_1.png)

Scroll down to see all the pump drivers:

![Kokoonpano > Pumppu, jatkoa](../images/v4/Configuration/configuration_pump_list_2.png)

![Kokoonpano > Pumppu, jatkoa](../images/v4/Configuration/configuration_pump_list_3.png)

![Kokoonpano > Pumppu, luettelon loppu](../images/v4/Configuration/configuration_pump_list_4.png)

When you select another pump, **AAPS** asks you to confirm the change:

![Switch plugin confirmation](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean (for domestic DanaR pump)
- Dana Rv2 (DanaR pump with unofficial firmware upgrade)
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod for [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash for [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- Virtual pump: open loop - **AAPS** suggestions only
  - kun otat ensimmäisiä askeleitasi **AAPS**:n kanssa, ensimmäisten [tehtävien](../SettingUpAaps/CompletingTheObjectives.md) aikana
  - for pump which doesn't have any driver yet

(config-builder-wrong-pump-data)=
### Message: "Data is coming from different pump"

**AAPS** remembers the pump it is connected to (pump type and serial number). If it receives data from another pump, for example after your pump was replaced by a new one of the same model, it shows this message and ignores the data from that pump:

![Data is coming from different pump](../images/Screen_DifferentPump.png)

Jos haluat käyttää uutta pumppua, vaihda pumppuajuri: valitse **Virtuaalipumppu**, vahvista ja valitse sitten oma pumppusi uudelleen. **AAPS** then registers the pump it is connected to now.

(Config-Builder-sensitivity-detection)=

## Sensitivity Detection

![Kokoonpano > Herkkyyden tunnistus](../images/v4/Configuration/configuration_sensitivity_detection.png)

Select the type of sensitivity detection. For more details of different designs please [read on here](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). This will analyze historical data on the go and make adjustments if it recognizes that you are reacting more sensitively (or conversely, more resistant) to insulin than usual. More details about how the sensitivity ratio itself is calculated can be found in [Key AAPS Features > Autosens](#Open-APS-features-autosens).

Voit tarkastella herkkyyttäsi päänäkymän [lisäkuvaajassa](#AapsScreens-section-g-additional-graphs) valitsemalla SENS% ja seuraamalla valkoista viivaa. Huomaa, että sinun on oltava [tehtävässä 8](#objectives-objective8), jotta herkkyyden tunnistus/[Autosens](#Open-APS-features-autosens) voi säätää annosteltavan insuliinin määrää automaattisesti. Before reaching that objective, the Autosens percentage / the line in your graph is displayed for information only.

### Absorption settings
If you use Oref1 with **SMB** you must change **min_5m_carbimpact** to 8. The value is only used during gaps in **CGM** readings or when physical activity "uses up" all the blood glucose rise that would otherwise cause **AAPS** to decay COB. At times when [carb absorption](../DailyLifeWithAaps/CobCalculation.md) can't be dynamically worked out based on your blood's reactions it inserts a default decay to your carbs. Basically, it is a failsafe.

(Config-Builder-aps)=
## APS

![Kokoonpano > APS](../images/v4/Configuration/configuration_aps.png)

Select the desired APS algorithm for therapy adjustments. Voit tarkastella valitun algoritmin aktiivisia tietoja **Avaa lisäosa** -toiminnolla.
- OpenAPS AMA
  - Advanced Meal Assist: older algorithm not recommended anymore.
  - In simple terms, the benefits are after you give yourself a meal bolus, the system can high-temp more quickly IF you enter carbs reliably.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus: most recent algorithm recommended for all users.
  - In contrast to AMA, SMB does not use temporary basal rates to control glucose levels, but mainly small **Super Micro Boluses**.
  - Huomaa: Tätä algoritmia suositellaan käytettäväksi alusta asti, vaikka SMB-annoksia ei todellisuudessa annostella ennen [tehtävää 9](#objectives-objective9).
- [Auto ISF](#Open-APS-features-auto-isf)
  - Experimental algorithm for advanced users. Se näkyy luettelossa vasta, kun tehtävät on suoritettu.

Jos vaihdat AMA-algoritmista SMB-algoritmiin, _min_5m_carbimpact_ on muutettava käsin arvoon **8** (SMB:n oletusarvo) kohdassa [Asetukset → Imeytymisasetukset](#Preferences-min_5m_carbimpact).

## Loop

This module cannot be disabled as it is a core part of **AAPS**.

![Kokoonpano > Loop](../images/v4/Configuration/configuration_loop.png)

## Constraints

![Kokoonpano > Rajoitukset](../images/v4/Configuration/configuration_constraints.png)

### Objectives

**AAPS**:ssä on oppimisohjelma (sarja tehtäviä), joka sinun on suoritettava vaihe vaiheelta. This should guide you safely through setting up a closed loop system.

Katso lisätietoja sivulta [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md).

## Communication

Tässä luokassa (**AAPS** v3:ssa nimeltään **Synkronointi**) valitset, lähettääkö **AAPS** tietojasi ja minne.

![Kokoonpano > Viestintä](../images/v4/Configuration/configuration_communication.png)

Scroll down to see the rest of the list:

![Kokoonpano > Viestintä, jatkoa](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

Can be used as a [reporting server](../SettingUpAaps/SettingUpTheReportingServer.md) and/or for [remote monitoring](../RemoteFeatures/RemoteMonitoring.md), [remote control](../RemoteFeatures/RemoteControl.md).

See [Synchronization with the reporting server](#SetupWizard-synchronization-with-the-reporting-server-and-more) to set up NSClientV3 synchronization.

### Tidepool

Can be used as a [reporting server](../SettingUpAaps/SettingUpTheReportingServer.md).

See [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

Used to **send** data such as glucose values and treatments to xDrip+ on the same phone. Sen asetuksissa on myös **Lähetä tila xDrip+:aan**: tilarivi, jossa näkyvät IOB ja COB ja jonka xDrip+ ja jotkin kellojen kumppanisovellukset näyttävät.

### Open Humans

See [Open Humans](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Wear
Monitor and control **AAPS** from a Wear OS watch. Kellon käyttöönotto kuvataan sivulla [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md). Kun olet ottanut lisäosan käyttöön, valitse sen asetukset kohdassa [Asetukset > Wear](#preferences-wear). Using the watch is explained on [Operation of AAPS via your Wear OS smartwatch](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### Ulkoiset kumppanisovellukset

Broadcasts **AAPS** status data on the phone so that other apps installed on it can display it — for example watch or widget companion apps. The broadcast includes glucose and trend, IOB, COB, basal and temp basal, profile name, loop status, phone and pump battery, reservoir level and bolus progress. Enable it only if a companion app you use asks for this data.

Apps known to read this broadcast are [WatchDrip+](https://bigdigital.home.blog/) (Xiaomi and Amazfit watches), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (Wear OS complications and widgets, and Android Auto through GlucoDataAuto) and the G-Watch app. Their setup is described on [Smartwatches and AAPS](#watches-external-companion-apps). Osa niistä käyttää myös yllä olevan **xDrip**-lisäosan **Lähetä tila xDrip+:aan** -asetusta tilariviin, jossa näkyvät IOB ja COB.

In earlier versions this plugin was called **Samsung Tizen**, after the [G-Watch app for Samsung Tizen watches](#Watchfaces-tizen) it was first made for.

### Garmin

Connection to Garmin device (Fenix, Edge...)
## Treatments
Avaa **valikko** (☰) ja valitse [Hoitohistoria](#aaps-screens-treatments) nähdäksesi kirjatut hoitotapahtumat. Jos haluat muokata tai poistaa merkinnän (esim. söit vähemmän hiilihydraatteja kuin odotit), valitse 'Poista' ja syötä uusi arvo (muuta aikaa tarvittaessa) alanavigoinnin kohdassa **Hoidot → Hiilihydraatit** (katso [Hiilihydraatit](#screens-bolus-carbs)).

## General

**AAPS** 4:ssä **Kokoonpano**-näkymän **Yleiset**-luokassa on vain **Autotune**. The other features described below are always available and no longer need to be enabled here; each paragraph says where to find them.

![Kokoonpano > Yleiset](../images/v4/Configuration/configuration_general.png)

### Overview

**AAPS**:n [päänäkymä](#AapsScreens-the-homescreen) ei ole enää lisäosa, eikä sillä ole omia asetuksia **Kokoonpano**-näkymässä. Täällä aiemmin olleet asetukset ovat nyt kohdassa **Asetukset** (rataskuvake): [Näytä muistiinpanot valintaikkunoissa](#Preferences-show-notes-field-in-treatments-dialogs), [Tilavalot](#Preferences-status-lights) ja boluslaskurin käyttämä [Boluksen prosenttiosuus](#Preferences-deliver-this-part-of-bolus-wizard-result). The super bolus option of **AAPS** 3.x is [not available as a setting](#Preferences-advanced-settings-overview) in **AAPS** 4.

(Config-Builder-actions)=
### Actions

The Actions tab of **AAPS** 3.x no longer exists. Sen painikkeet ovat nyt **Hallinta**-paneelissa — katso [Minne Actions-välilehti katosi?](#screens-action-tab).

### Automation

**Hallinta → Automaatio** -kohdassa voit hallita [automaatioitasi](../DailyLifeWithAaps/Automations.md) [tehtävästä 10](#objectives-objective10) alkaen.

(Config-Builder-sms-communicator)=
### SMS Communicator
Antaa omaisten ohjata joitakin **AAPS**:n toimintoja etänä tekstiviestein, katso lisää käyttöönotto-ohjeita sivulta [SMS-komennot](../RemoteFeatures/SMSCommands.md).

### Food
**Hallinta → Ruoka** näyttää Nightscoutin ruokatietokantaan määritetyt ruokien esiasetukset, katso lisää käyttöönotto-ohjeita [Nightscoutin Readme-tiedostosta](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods).

Note: Entries cannot be used in the **AAPS** calculator. (View only)

(Config-Builder-autotune)=
### Autotune

You can enable Autotune, see [here](../AdvancedOptions/Autotune.md).

### Maintenance

Avaa **valikko** (☰) ja valitse **Ylläpito**, kun haluat viedä tai tuoda asetuksia ja hallita lokitiedostoja.

![Ylläpito-näkymä, lokitiedostot](../images/screens/maintenance.png)

![Ylläpito-näkymä, tiedostojen hallinta](../images/screens/maintenance_2.png)

![Ylläpito-näkymä, tietokannan hallinta](../images/screens/maintenance_3.png)

### Config Builder

Nykyään nimeltään **Kokoonpano**: tämä sivu.