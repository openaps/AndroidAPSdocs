# Settings

**AAPS** v4:ssä asetukset löytyvät **Asetukset**-näkymästä. There are three routes to reach them — see [Making changes to your AAPS' configuration](../SettingUpAaps/ChangeAapsConfiguration.md) for details:

1. Napauta päänäkymän oikeassa yläkulmassa olevaa **Asetukset**-kuvaketta (ratas): kaikki asetukset laajennettaviin osioihin ryhmiteltyinä.
2. Napauta **Kokoonpano**-näkymässä aktiivisen lisäosan alla olevaa kohtaa ”**Asetukset**”: vain kyseisen lisäosan asetukset.
3. Use the **search bar** on top of the main screen: just start typing part of the text you are looking for. Näin löydät yksittäisiä asetuksia (myös niitä, jotka eivät näy Asetukset-näkymässä), ikkunoita ja dokumentaatiota.

![Search results for "target"](../images/preferences/settings_search.png)

- **Sections** are opened and closed by tapping them. Näkyvät osiot riippuvat käyttöön ottamistasi lisäosista ja [yksinkertaisesta tilasta](#preferences-simple-mode).

![Asetukset-näkymä laajennettavine osioineen](../images/v4/Configuration/settings_overview.png)

```{contents}
:backlinks: entry
:depth: 2
```

(Preferences-general)=
## General

![Asetukset > Yleiset](../images/preferences/settings_general.png)

**Yksiköt**

- Set units to mmol/L or mg/dL depending on your preferences.

**Language**

- By default **AAPS** follows the language of the phone (recommended).

- If you want **AAPS** in another language than the phone, choose it here. On Android 13 and newer, **AAPS** registers it as its own app language in Android, so all its screens, the main screen, the widgets and the way numbers are written follow it.
- The setting is always called **Language**, and each language is listed in its own name (for example *Deutsch*, *Français* or *Polski*). So you can find your language again, even when **AAPS** is set to a language you cannot read.

- When you change the language, the texts of **AAPS** switch to the new language straight away. If some texts still show the old language, restart **AAPS**.
- On Android 12 this setting is not shown: **AAPS** always uses the language of the phone.
- Setting hidden in [simple mode](#preferences-simple-mode).

(preferences-simple-mode)= **Yksinkertainen tila**

**Yksinkertainen tila** on oletuksena käytössä, kun asennat **AAPS**:n ensimmäisen kerran. Kun **Yksinkertainen tila** on käytössä, suuri osa asetuksista on piilotettu, ja ne korvataan ennalta määritetyillä arvoilla. Poista yksinkertainen tila käytöstä, kun olet tutustunut **AAPS**:n käyttöliittymään ja asetuksiin.

**Insuliinin pitoisuuden tuki**

- Enables support for different insulin concentrations (U50, U200, ...). Only enable this if you really use a concentration other than U100, and read the warnings carefully.
- Setting hidden in [simple mode](#preferences-simple-mode).

**Pidä näyttö päällä**

- Forces Android to keep the screen on at all times. This is useful for presentations etc. But it consumes a lot of battery power. Therefore, it is recommended to connect the smartphone to a charger cable.

**Instanssin nimi**

- The name of the person using this phone. It tells this **AAPS** instance apart in reports and synchronization, for example if two children with type 1 diabetes in your family use **AAPS**.
- Used in the names of exported settings files.
- Displayed in the [Dual Watchface](../WearOS/WearOsSmartwatch.md).

(Preferences-skin)=
### Skin

The skin selection from **AAPS** 3.x (Original, Low resolution, Large display...) no longer exists in **AAPS** 4. The new interface adapts to your screen automatically, and the color scheme can be changed in [Appearance](#preferences-appearance).

(preferences-appearance)=
## Appearance

![Asetukset > Ulkoasu](../images/preferences/settings_appearance.png)

(Preferences-range-for-visualization)=
### Näytettävä alue

Choose the high and low marks for the BG-graph on **AAPS** main screen and smartwatch. It is only the visualization, not the target range for your BG. Example: 70 - 180 mg/dL or 3.9 - 10 mmol/L

(Preferences-show-notes-field-in-treatments-dialogs)=
### Näytä muistiinpanot valintaikkunoissa

Gives you the option to add short text notes to your treatments (bolus wizard, carbs, insulin...)

Setting hidden in [simple mode](#preferences-simple-mode).

### Sovelluksen värimalli

Choose between the light theme, the dark theme, or following the phone's system setting.

(Preferences-protection)=
## Protection

![Asetukset > Suojaus](../images/preferences/settings_protection.png)

Whatever protection you choose (custom password, PIN or biometric), the prompt also accepts your **master password**. If you forget a custom password or PIN, enter the master password instead.

A custom password or PIN that you never entered counts as no protection: **AAPS** does not ask for it.

(Preferences-master-password)=
### Master password

Mandatory to be able to [export settings](../Maintenance/ExportImportSettings.md) as they are encrypted from version 2.7.

If you forgot your master password, see [How to reset the master password?](#FAQ-reset-master-password)

**Biometric protection may not work on OnePlus phones. This is a known issue of OnePlus on some phones.**

![Set master password](../images/preferences/master_password_dialog.png)

(Preferences-settings-protection)=
### Asetusten suojaus

- Protect your settings with a password or phone's biometric authentication (i.e. [child is using **AAPS**](../RemoteFeatures/RemoteMonitoring.md)). If you enable this feature, you will be prompted for authentication each time you want to access any Settings related view.

- Hallintanäkymät (**Profiili**, **Insuliiniasetukset**, **Tilapäinen tavoite**, **Pikalaskuri**) avautuvat silloin **vain luku -tilassa**. You can still activate or use an entry, but adding, editing, cloning and deleting are hidden until you unlock your settings. Katso [Asetusten suojaus lukitsee nyt myös hallintanäkymät](#v4changes-read-only-management).

- Custom password should be used if you want to use master password just for securing [exported settings](../Maintenance/ExportImportSettings.md), and use a different one for editing the settings.

- Jos käytät omaa salasanaa, napauta riviä ”Asetusten salasana” ja aseta salasana [yllä](#Preferences-master-password) kuvatulla tavalla.

### Application protection

If the app is protected, you must enter the password or use the phone's biometric authentication to open **AAPS**, and again when you come back to it after the [protection timeout](#Preferences-password-and-pin-retention). Until you do, the screen stays covered: your BG, IOB and graphs cannot be read behind the prompt.

Jos peruutat kehotteen tai tunnistus epäonnistuu, **AAPS** näyttää ilmoituksen *Todennus epäonnistui* ja sulkee näkymänsä. It still runs in the background if it was opened successfully before.

### Bolus protection

- Bolus protection might be useful if **AAPS** is used by a small child and you [bolus via SMS](../RemoteFeatures/SMSCommands.md).

- **Boluksen suojaus** voidaan valita vasta, kun **Asetusten suojaus** (taso 2) on asetettu.

- Alla olevassa esimerkissä boluksen suojaus käyttää **Pääsalasana** -salasanaa: **AAPS** kysyy sitä ennen kuin se avaa hoitoikkunan, kuten **Insuliini**. Jos valitset **Biometrinen** ja biometrinen tunnistus ei toimi, voit syöttää sen sijaan pääsalasanan.

![Authentication required prompt asking for the master password](../images/preferences/bolus_protection_prompt.png)

(Preferences-password-and-pin-retention)=
### Password and PIN retention

**Suojauksen aikakatkaisu** määrittää, kuinka kauan (sekunteina) asetukset tai bolustoiminnot pysyvät avattuina, kun olet syöttänyt salasanan oikein.

## Treatment safety

![Asetukset > Turvallisuus](../images/preferences/settings_safety.png)

(preferences-patient-type)=
### Patient age

- Safety limits are set based on the age you select in this setting.
- If you start hitting these hard limits (like max bolus) it's time to move one step up.
- It's a bad idea to select higher than real age because it can lead to overdosing by entering the wrong value in the insulin dialog (by skipping the decimal separator, for example).
- If you want to know the actual numbers for these hard-coded safety limits, scroll to the algorithm feature you are using on [this page](../DailyLifeWithAaps/KeyAapsFeatures.md).

(Preferences-maximum-bolus)=
### Maximum bolus

- Defines the maximum amount of bolus insulin, in insulin units, that **AAPS** is allowed to deliver at once.
- This setting exists as a safety limit to prevent the delivery of a massive bolus due to accidental input or user error.
- It is recommended to set this to a sensible amount that corresponds roughly to the maximum amount of bolus insulin that you are ever likely to need for a meal or correction dose.
- This restriction is also applied to the results of the bolus calculator.

### Suurin sallittu hiilihydraattimäärä

- Defines the maximum amount of carbs, in grams, that **AAPS** bolus calculator is allowed to dose for.
- This setting exists as a safety limit to prevent the delivery of a massive bolus due to accidental input or user error.
- It is recommended to set this to a sensible amount that corresponds roughly to the maximum amount of carbs that you are ever likely to need for a meal.

## BG source

The settings of your selected [BG source](#Config-Builder-bg-source) appear as their own section. For example with **xDrip+ BG**:

![Asetukset > xDrip+ BG](../images/preferences/settings_xdrip.png)

- **Lähetä verensokeritiedot NS:ään**: **AAPS** lähettää vastaanotetut verensokeriarvot Nightscoutiin. Only enable this if the CGM app itself is not already uploading them.
- **Kirjaa sensorin vaihto**: luo sensorin vaihdon hoitotapahtuma automaattisesti, kun sensori asetetaan.

## The main screen

In **AAPS** 3.x these settings were grouped in an "Overview" section. In **AAPS** 4 they are configured directly from the main screen elements they belong to.

(Preferences-buttons)=
### QuickLaunch buttons

Määritä, mitkä toimintopainikkeet näkyvät päänäkymässä: napauta päänäkymän alareunan keskellä olevaa pientä **ratasta** (”Määritä pikatoiminnot”) ja lisää **Lisää**-painikkeella toiminnot, joihin haluat nopean pääsyn (hoidot, CGM-toiminnot, careportal-merkinnät...).

![Configure QuickLaunch](../images/preferences/quicklaunch_config.png)

(Preferences-quick-wizard)=
### Pikalaskuri

Create customized buttons for certain standard meals or snacks which will be displayed on the main screen. Useful for standard meals frequently eaten.

For each button, you define the carbs and calculation method for the bolus. Then, you define during which time period the button will be visible on your main screen - just one button per period. Painike ei näy määritetyn aikavälin ulkopuolella eikä silloin, kun aktiivista insuliinia (IOB) on tarpeeksi kattamaan Pikalaskuri-painikkeessa määritetyt hiilihydraatit. If different times are specified for the different meals you will always have the appropriate standard meal button on the main screen, depending on the time of day.

Voit hallita pikalaskurin esiasetuksiasi kirjoittamalla päänäkymän hakupalkkiin ”Pikalaskuri” ja avaamalla **Pikalaskuri - Hallitse pikalaskurin esiasetuksia**.

Kun napautat Pikalaskuri-painiketta, **AAPS** laskee ja ehdottaa näille hiilihydraateille bolusta nykyisten suhteidesi perusteella (ottaen huomioon verensokeriarvon tai aktiivisen insuliinin, jos se on asetettu).

The proposal has to be confirmed before insulin is delivered.

(Preferences-default-temp-targets)=
### Default temp targets

[Temporary targets (TT)](../DailyLifeWithAaps/TempTargets.md) allow you to change your blood glucose target for a certain time period. When setting a default TT, you can easily change your target for activity, eating soon etc.

Napauta päänäkymässä **tavoitealuetta**, niin **Tilapäinen tavoite** -näkymä avautuu. Selaa esiasetuskortteja (Ateria pian, Aktiivisuus, Hypo) ja muuta kunkin esiasetuksen tavoitetta ja kestoa kohdassa **Esiasetukset**. Preset values are:

* Eating soon: target 90 mg/dL / 5.0 mmol/L, duration 45 min
* Activity: target 140 mg/dL / 7.8 mmol/L, duration 90 min
* Hypo: target 160 mg/dL / 8.9 mmol/L, duration 60 min

![Tilapäisen tavoitteen esiasetukset](../images/preferences/temp_target_presets.png)

Learn how to [activate Temp Targets here](#TempTargets-where-can-i-select-a-temp-target).

### Fill/Prime standard insulin amounts

Jos haluat täyttää letkun tai kanyylin **AAPS**:n kautta, voit tehdä sen päänäkymän laajennetun tilapaneelin **Esitäyttö/täyttö**-painikkeilla.

Kolmen täyttöpainikkeen oletusmäärät voi määrittää **Esitäyttö/täyttö**-asetuksissa katetrisi pituuden mukaan. Type "prime" in the main screen search bar to open them.

![Prime/Fill standard amounts](../images/preferences/settings_prime_fill.png)

(Preferences-status-lights)=
### Status lights

Status lights give a visual warning for:

- Sensor age
- Insulin age (days reservoir is used)
- Reservoir level (units)
- Cannula age
- Pump battery age
- Pump battery level (%)

If the warning threshold is exceeded, values will be shown in yellow. If the critical threshold is exceeded, values will be shown in red.

Jos haluat muuttaa raja-arvoja, laajenna päänäkymän tilapaneeli (tilarivin oikealla puolella oleva nuoli) ja napauta ”Tila”-kohdan vieressä olevaa pientä **Asetukset**-kuvaketta:

![Status lights](../images/preferences/status_lights.png)

Napauta kohdetta (**Kanyyli**, **Insuliini**, **Sensori** tai **Pumpun paristo**), niin sen varoitus- ja kriittiset raja-arvot avautuvat:

![Status lights thresholds for the cannula](../images/preferences/status_lights_cannula.png)

The last option allows you to import those settings from Nightscout if defined there. See [Nightscout documentation](https://nightscout.github.io/nightscout/setup_variables/#age-pills) for more information.

(Preferences-deliver-this-part-of-bolus-wizard-result)=
### Bolus wizard settings

Avaa **Boluslaskuri** -asetukset kirjoittamalla päänäkymän hakupalkkiin ”bolus”:

![Bolus wizard settings](../images/preferences/settings_bolus_wizard.png)

**Boluksen prosenttiosuus** asettaa boluslaskurilla lasketun boluksen [oletusprosentin](#AapsScreens-section-j).

Default is 100%: no correction. Even when setting a different value here, you can still change each time you use the bolus wizard. If this setting is 75 % and you had to bolus 10U, the bolus wizard will propose a meal bolus of only 7.5 units.

When using [SMB](#objectives-objective9), many people do not meal-bolus 100% of needed insulin, but only a part of it (e.g. 75 %) and let the SMB with UAM (Unattended Meal Detection) do the rest. Using a value lower than 100% here can be useful:
* for people with slow digestion: sending all the bolus upfront can cause hypo because the insulin action is faster than the digestion.
* to leave more room to **AAPS** to deal by itself with **BG rise**. In both cases, **AAPS** will compensate for the missing part of the bolus with SMBs, if/when deemed adequate.

**Käytä bolusneuvojaa**

When enabled, if you use the bolus wizard while you are in hyperglycemia, you will get a warning, prompting you if you wish to pre-bolus and eat later, when your **BG** gets back in range.

(Preferences-advanced-settings-overview)=
### Superbolus

The Superbolus option of **AAPS** 3.x is not available as a setting in **AAPS** 4.

## Loop

See [AAPS screens > The main screen > Loop status](#AapsScreens-loop-status) to change loop mode now.

(Preferences-minimal-request-change)=
### Open Loop -tilan pienin muutos

When using **Open loop**, you will receive notifications every time **AAPS** recommends adjusting the basal rate. Voit vähentää ilmoitusten määrää joko käyttämällä [laajempaa verensokerin tavoitealuetta](#profile-glucose-targets) tai suurentamalla asetuksen ”**Open Loop -tilan pienin muutos**” prosenttiarvoa. This defines the relative change required to trigger a notification.

![Asetukset > Loop](../images/preferences/settings_loop.png)

## Advanced Meal Assist (AMA) or Super Micro Bolus (SMB)

[Kokoonpano > APS](../SettingUpAaps/ConfigBuilder.md) -asetustesi mukaan voit valita kahdesta algoritmista:

- [Advanced meal assist (OpenAPS AMA)](#Open-APS-features-advanced-meal-assist-ama) - state of the algorithm in 2017
- [Super Micro Bolus (OpenAPS SMB)](#Open-APS-features-super-micro-bolus-smb) - most recent algorithm recommended for beginners

As of [**AAPS** version 3.3](#version3300), the [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md) feature has been moved into OpenAPS SMB.

### OpenAPS AMA

All the settings for OpenAPS AMA are described in the dedicated section in [Key AAPS Features > Advanced Meal Assist (AMA)](#Open-APS-features-advanced-meal-assist-ama).

(Preferences-openaps-smb-settings)=
### OpenAPS SMB

All the settings for OpenAPS SMB are described in the dedicated section in [Key AAPS Features > Super Micro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb).

Näkyvien asetusten luettelo riippuu edistymisestäsi [tehtävissä](../SettingUpAaps/CompletingTheObjectives.md) ja [yksinkertaisesta tilasta](#preferences-simple-mode). Uudessa asennuksessa näkyy vain **Käytä dynaamista herkkyyttä**. Kun tehtävät on suoritettu, osio näyttää tältä:

![Asetukset > OpenAPS SMB, ensimmäinen osa](../images/preferences/settings_openaps_smb_1.png)

![Asetukset > OpenAPS SMB, SMB-valinnat](../images/preferences/settings_openaps_smb_2.png)

![Asetukset > OpenAPS SMB, UAM ja tarvittavat hiilihydraatit](../images/preferences/settings_openaps_smb_3.png)

Osion alareunan **Lisäasetukset** sisältää arvoja, joita sinun ei yleensä tarvitse muuttaa:

![Asetukset > OpenAPS SMB > Lisäasetukset](../images/preferences/settings_openaps_smb_advanced.png)

![Asetukset > OpenAPS SMB > Lisäasetukset, jatkoa](../images/preferences/settings_openaps_smb_advanced_2.png)

## Absorption settings

![Asetukset > Imeytymisasetukset](../images/preferences/settings_absorption.png)

(Preferences-min_5m_carbimpact)=
### SMB: hiilihydraattien vähimmäisvaikutus / 5 min (min_5m_carbimpact)

Setting hidden in [simple mode](#preferences-simple-mode).

The algorithm uses BGI (blood glucose impact) to determine when [carbs are absorbed](../DailyLifeWithAaps/CobCalculation.md).

At times when carb absorption can’t be dynamically worked out based on your blood's reactions, **AAPS** inserts a default decay to your carbs. Basically, it is a failsafe. This value is only used during gaps in **CGM** readings or when physical activity “uses up” all the blood glucose rise that would otherwise cause **AAPS** to decay COB.

To put it simply: The algorithm "knows" how your BGs *should* behave when affected by the current dose of insulin etc. Whenever there is a positive deviation from the expected behavior, some carbs are absorbed/decayed. Big change=many carbs etc.

The min_5m_carbimpact does define the default carb absorption impact per 5 minutes. For the full parameter reference see [OpenAPS's preferences and safety settings documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html?highlight=carbimpact#min-5m-carbimpact).

Standard value for AMA is 3, for SMB it's 8.

The COB graph on the main screen indicates when min_5m_carbimpact is being used by putting orange dots along the top of the COB curve.

![COB graph](../images/main/cob_graph_min_5m_carbimpact.png)

### Absorption cutoff

Time at which any meal is considered absorbed; remaining carbs will be cut off. If you often eat high fat or protein meals you will need to increase your meal absorption time.

### Advanced settings - autosens ratio

![Absorption advanced settings](../images/preferences/settings_absorption_advanced.png)

- Define min. and max. [autosens](#Open-APS-features-autosens) ratio.
- Normally standard values (max. 1.2 and min. 0.7) should not be changed.

## Pump

![Asetukset > Pumppu](../images/preferences/settings_pump.png)

### BT Watchdog

Activate BT watchdog if necessary (e.g. for Dana pumps). It switches off Bluetooth for one second if no connection to the pump is possible. This may help on some phones where the Bluetooth stack freezes.

## Pump settings

Tämän osion valinnat vaihtelevat sen mukaan, minkä pumppuajurin olet valinnut kohdassa [Kokoonpano > Pumppu](#Config-Builder-pump). Pair and set up your pump according to the [pump-related instructions](../Getting-Started/CompatiblePumps.md).

Esimerkiksi **Virtuaalipumppu**-lisäosalla osion nimi on **Virtuaalipumpun asetukset**. Valitset kohdassa **Pumpun tyyppi** pumpun, jota virtuaalipumppu jäljittelee, ja sen, lähetetäänkö sen tila Nightscoutiin:

![Asetukset > Virtuaalipumpun asetukset](../images/preferences/settings_virtual_pump.png)

## Tidepool

More information on the dedicated [Tidepool](../SettingUpAaps/Tidepool.md) page.

(Preferences-nsclient)=
## NSClientV3

![Asetukset > NSClientV3](../images/preferences/settings_nsclient.png)

The NSClient plugin (shown as **NSClientV3** in the configuration menu) synchronizes your data with Nightscout. It uses the Nightscout API v3.

```{admonition} Data uploaders
:class: warning

When using NSClientV3, all uploaders must use the Nightscout API v3. If another uploader (for example your CGM app) is not API v3 compliant, **let AAPS upload all data** (BG, treatments, ...) to Nightscout and disable that uploader.
```

- Set your *Nightscout URL* (i.e. <https://yoursitename.yourplatform.dom>).
- **Make sure that the URL is WITHOUT /api/v1/ at the end.**
- Luo Nightscoutissa *[Admin token](https://nightscout.github.io/nightscout/security/#create-a-token)* (V3 API:n käyttö vaatii [Nightscout 15](https://nightscout.github.io/update/update/) -version) ja syötä se kenttään **Nightscoutin käyttötunniste** (ei API Secretiä!). On **AAPSClient** you can scan the main phone's QR code instead, which sets up a token of the client's own. A client paired with the PIN gets its own token from the main phone after pairing. See [The client's own Nightscout token](#client-master-control-own-token).
- This enables data to be read and written between both the Nightscout website and **AAPS**.
- Tarkista kirjoitusvirheet tästä, jos jumitut tehtävässä 1.
- Pidä ”Käytä websocketeja” käytössä (suositeltu). Websockets are **mandatory** for remote control from **AAPSClient**, on both phones.

(Preferences-nsclient-synchronization)=
### Synchronization

![Synchronization options](../images/preferences/settings_nsclient_sync.png)

Synchronization choices will depend on the way you will want to use **AAPS**.

You can select which data you want to [upload and download to or from Nightscout](#Nightscout-aaps-settings).

Kun client-ohjaus on käytössä (aina yksinkertaisessa tilassa), nämä asetukset ovat piilossa: **AAPS** on silloin [kovennetussa tilassa](#client-master-control-hardened-mode), ei hyväksy suoraan Nightscoutissa tehtyjä muutoksia ja lähettää kaikki tietonsa.

### Alarm options

![Alarm options](../images/preferences/settings_nsclient_alarms.png)

- Alarm options allows you to select which Nightscout alarms to use through the app. **AAPS** will alarm when a Nightscout alarm triggers.
- For the alarms to sound you need to set the Urgent High, High, Low and Urgent Low alarm values in your [Nightscout variables](https://nightscout.github.io/nightscout/setup_variables/#alarms).
- Ne toimivat vain, kun sinulla on yhteys Nightscoutiin, ja ne on tarkoitettu vanhemmille ja omaisille.
- If you have the **CGM** source on your phone (i.e. xDrip or BYODA) then use those alarms instead of Nightscout Alarms.
- NS announcements will echo Nightscout [announcements](https://nightscout.github.io/nightscout/discover/#announcement) in the **AAPS** notifications.
- You can change stale data and urgent stale data alarms threshold when no data is received from Nightscout after a certain time.

### Remote control

Kytkin ”**Salli client-ohjaus**” ei ole enää näissä asetuksissa: se on kohdan **Hallinta → Valtuutetut clientit** yläosassa, jossa yhdistettyjä clienteja hallitaan. Katso oma sivunsa [Master ↔ Client -ohjaus](../RemoteFeatures/ClientMasterControl.md), myös [kovennettu tila](#client-master-control-hardened-mode), jonka tämä kytkin ottaa käyttöön.

### Connection settings

![NSClient connection settings](../images/preferences/settings_nsclient_connection.png)

- Connection settings define when Nightscout connection will be enabled.
- Restrict Nightscout upload to Wi-Fi only or even to certain Wi-Fi SSIDs.
- If you want to use only a specific Wi-Fi network you can enter its Wi-Fi SSID.
- Multiple SSIDs can be separated by semicolon.
- To delete all SSIDs enter a blank space in the field.

(Preferences-advanced-settings-nsclient)=
### Advanced settings (NSClientV3)

![NSClient advanced settings](../images/preferences/settings_nsclient_advanced.png)

Options in advanced settings are self-explanatory.

## SMS Communicator

More information on the dedicated [SMS Commands](../RemoteFeatures/SMSCommands.md) page.

(preferences-wear)=
## Wear

Tämä osio näkyy, kun **Wear**-lisäosa on otettu käyttöön kohdassa [Kokoonpano > Viestintä](#Config-Builder-wear). Lisätietoja on omilla sivuillaan [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md) ja [AAPS:n käyttö Wear OS -älykellolla](../RemoteFeatures/RemoteControlWearOS.md).

![Asetukset > Wear](../images/preferences/settings_wear.png)

- **Wear-ohjaus**: sallii hoitojen ja muiden toimintojen lähettämisen kellosta. Ilman sitä kello vain näyttää tietoja: puhelin hylkää kaikki kellon komennot, ja komplikaation napauttaminen, joka avaisi ohjausnäkymän, avaa sen sijaan kellon **AAPS**-valikon.

**Kellon boluslaskurin asetukset** määrittää, mitkä laskelmat sisältyvät kellon boluslaskurin tulokseen. On the watch you only enter the carbs; these switches replace the choices you would make in the bolus wizard on the phone:

- **Sisällytä VS laskuriin**: lisää korjaus nykyisen glukoosiarvosi ja tavoitteesi erotukselle.
- **Sisällytä tilapäinen tavoite laskuriin**: käytä tässä korjauksessa käynnissä olevaa tilapäistä tavoitetta profiilin tavoitteen sijaan.
- **Sisällytä trendi laskuriin**: ota nykyinen glukoositrendi huomioon.
- **Sisällytä COB laskuriin**: lisää insuliinia hiilihydraateille, jotka ovat vielä aktiivisia.
- **Sisällytä IOB laskuriin**: vähennä insuliini, joka on vielä aktiivisena.

![Asetukset > Wear > Kellon boluslaskurin asetukset](../images/preferences/settings_wear_wear_wizard.png)

**Mukautetun kellotaulun asetukset** sisältää valinnan **Valtuuta mukautetut kellotaulut**. A custom watchface file can include values for some watch settings. When this switch is on, loading such a watchface is allowed to change those settings on the watch; when it is off, the watchface is loaded but the settings stay as they are:

![Asetukset > Wear > Mukautetun kellotaulun asetukset](../images/preferences/settings_wear_custom_watchface.png)

**Yleiset asetukset** sisältää valinnan **Ilmoita SMB:stä**, jolla saat kelloon ilmoituksen aina, kun SMB annostellaan:

![Asetukset > Wear > Yleiset asetukset](../images/preferences/settings_wear_general.png)

## Autotune

Tämä osio näkyy, kun **Autotune**-lisäosa on otettu käyttöön kohdassa [Kokoonpano > Yleiset](#Config-Builder-autotune). The settings are described on the dedicated [Autotune](../AdvancedOptions/Autotune.md) page.

![Asetukset > Autotune](../images/preferences/settings_autotune.png)

## Automation

![Asetukset > Automaatio](../images/preferences/settings_automation.png)

Select which location service shall be used:

- Käytä passiivista sijaintia: **AAPS** hakee sijainnin vain, jos muut sovellukset pyytävät sitä
- Käytä verkkosijaintia: Wi-Fi-verkkosi sijainti
- Käytä GPS-sijaintia (Huomio! May cause excessive battery drain!)

## Local alerts

![Asetukset > Paikalliset hälytykset](../images/preferences/settings_local_alerts.png)

Settings should be self-explanatory.

**Ohita Älä häiritse -tila** (oletuksena päällä): **AAPS**:n hälytykset soivat, vaikka puhelin olisi äänettömällä tai Älä häiritse -tilassa. Turn it off if **AAPS** should respect those modes: the alarms do not ring then, and in Do Not Disturb they only vibrate, on the phone and on the watch. Loop suggestions that arrive during Do Not Disturb are shown without a sound.

Kun hälytys soi, hälytysnäytössä on valinnat **Mykistä 5 minuutiksi**, **Hiljennä hälytys** (näyttö pysyy auki, joten voit lukea viestin) ja **Hiljennä ja sulje**. Swiping the alarm notification away in the notification tray mutes the alarm. When you open **AAPS** later, an alarm you did not answer is shown again.

(preferences-alarm-sound-volume-vibration)=
### Alarm sound, volume and vibration

- **Ääni**: **AAPS**:n hälytysäänet ovat sisäänrakennettuja, eikä niitä voi vaihtaa.
- **Volume**: **AAPS** has no volume setting of its own. Kun **Ohita Älä häiritse -tila** on päällä, hälytykset noudattavat puhelimen hälytysten äänenvoimakkuutta. With it off, they follow the notification volume.
- **Lisää ilmoituksen äänenvoimakkuutta vähitellen** (oletuksena päällä): hälytys alkaa hiljaa ja voimistuu. Turn it off to ring at full volume right away.
- **Värinä**: siirry puhelimen asetuksissa kohtaan **Sovellukset** > **AAPS** > **Ilmoitukset**. **AAPS-hälytykset** -luettelo näkyy siellä ensimmäisen hälytyksen jälkeen. Tap an alarm to turn its **Vibration** on or off. Keep these alarms turned on.

![AAPS alarms in the phone's notification settings](../images/preferences/settings_alarm_channels.png) ![Vibration setting of one AAPS alarm](../images/preferences/settings_alarm_channel.png)

- Glucose alarms (high, low, no data) come from your CGM app or Nightscout: set their sound and vibration there.

(preferences-maintenance-settings)=
## Ylläpitoasetukset

![Asetukset > Ylläpito](../images/preferences/settings_maintenance.png)

**Sähköpostin vastaanottaja**: lokien oletusvastaanottaja on <logs@aaps.app>.

**Lähetettävien lokien määrä**: kuinka monta uusinta lokitiedostoa liitetään, kun lähetät lokit.

**Tietovalinnat**

![Data choices](../images/preferences/settings_data_choices.png)

You can help develop **AAPS** further by sending crash reports to the developers.

**Asetusten automaattinen vienti**<br/> Kun otat tämän toiminnon käyttöön, sallit **AAPS**:n viedä asetukset ilman käyttäjän toimia. For this the master password is securely stored on your phone (only) at the next manual export. The stored password will be used for up to 4 weeks. After 4 weeks you will be notified the password is about to expire. During a grace period of 1 week, the password can then be refreshed by manually exporting settings from the maintenance menu.

After the grace period of 1 week has passed the stored password expires and any automated settings export will abort while notifying the user, asking to reenter the password. [(**Automated settings exports**)](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export) kirjataan **AAPS**:n 'Careportal'- ja 'Käyttäjän merkintä' -luetteloihin Hoidot-kohdassa.

After enabling this option, make sure to perform a manual settings export, where you will be requested for your password, so that **AAPS** can store it.

### Log files

AAPS will save logs for troubleshooting.

Do not disable this feature: it will help understanding the reasons if something goes wrong.

If you need to send the logs to the developers, make sure you accurately describe the issue in the email. It is preferable to send logs only after being requested to do so, following an [issue report in GitHub](https://github.com/nightscout/AndroidAPS/issues).

You can find AAPS logs in your phone memory -> Android -> data -> info.nightscout.androidaps -> files.

Lokien käsittely (lokiasetukset, lokien lähettäminen ja poistaminen) ja tiedostojen hallinta löytyvät **Ylläpito**-näkymästä, jonka avaat päänäkymän vasemman yläkulman **valikosta** (☰):

![Ylläpito-näkymä](../images/preferences/maintenance_file_management.png)

(preferences-maintenance-logdirectory)=

### Setting the local AAPS directory

**Ylläpito**-näkymässä on myös **AAPS-kansio**. This setting allows the user to choose a directory on their phone where **AAPS** will store preferences, logs, and other files. Kun kansio on valittu, sen polku (esimerkiksi `Documents/AAPS`) näkyy kohdan **AAPS-kansio** alla, joten näet aina, minne tiedostosi tallennetaan.

It is strongly recommended to use a directory directly in the main entry of your phone memory. Default is AAPS.

![Local directory location](../images/preferences/maintenance_settings_directory.png)

If you select a subdirectory of AAPS, you will see an error message. Tap "OK" and retry, selecting the correct directory (one above). Do not select "DISMISS" unless you clearly know what you are doing.

![Local directory location](../images/preferences/maintenance_settings_wrongdirectory.png)

Android can silently take the directory permission away, for example after you reinstall **AAPS** or clear its storage. Kun näin käy, **AAPS** näyttää pysyvän ilmoituksen **Pääsy AAPS-kansioon menetettiin**, ja asetusten paikallinen vienti lakkaa toimimasta, kunnes palaat tänne ja valitset kansion uudelleen. Do this promptly, otherwise your backups on the phone are no longer refreshed.

(preferences-maintenance-cloud)=

### Setting a cloud directory

You can export your settings, logs and CSV data to a cloud service.

1. Avaa **valikko** (☰), valitse **Ylläpito** ja napauta **Pilvikansio** (kohdan **Tiedostojen hallinta** alla).

   ![Pilvikansio Ylläpito-valikossa](../images/preferences/maintenance_settings_cloud.png)

2. Valitse kohdassa **Valitse tallennustyyppi** vaihtoehto **Google Drive**.

   ![Valitse tallennustyyppi -ikkuna](../images/preferences/maintenance_cloud_select_storage.png)

3. A Google sign-in page opens. Choose the Google account that will hold your backups (you can use a [dedicated Google account](../UsefulLinks/DedicatedGoogleAccountForAaps.md)).

   ![Google sign-in page: choose an account](../images/preferences/maintenance_cloud_google_account.png)

4. Check that the account is the right one and tap **Continue** to give **AAPS** access. If you set up the cloud directory before, the page says that **AAPS** already has some access.

   ![Google page asking to give AAPS access, with the Continue button](../images/preferences/maintenance_cloud_google_access.png)

5. Kun palaat **AAPS**:ään, päänäkymän alareunaan tulee viesti **Tunnistautuminen pilvitallennukseen onnistui**:

   ![Tunnistautuminen pilvitallennukseen onnistui -viesti](../images/preferences/maintenance_cloud_auth_success.png)

   **Ylläpito**-valikossa kohdassa **Pilvikansio** on nyt vihreä piste, ja **Pilvi**-painikkeet kohtien **Lähetä lokit**, **Vie asetukset**, **Tuo asetukset** ja **Vie käyttäjän merkinnät Exceliin (csv)** vieressä ovat käytettävissä.

   ![Ylläpito-valikko, kun pilvitallennus on määritetty: Pilvi-painikkeet ovat käytettävissä, ja Pilvikansio-kohdassa on tyhjennyskuvake](../images/preferences/maintenance_settings_cloud_ready.png)

Jos haluat lopettaa viennin pilveen, napauta **Ylläpito**-valikon **Pilvikansio** -rivin lopussa olevaa **✕**-kuvaketta (**Tyhjennä asetukset**) (se näkyy, kun pilvipalvelu on määritetty) ja vahvista **Tyhjennä pilviasetukset**. This switches back to local storage and clears the authorization.

## Open Humans

You can help the community by donating your data to research projects! Details are described on the [Open Humans page](../SupportingAaps/OpenHumans.md).

Kohdassa **Asetukset → Open Humans** voit määrittää, milloin tiedot lähetetään
- only if connected to Wi-Fi
- only if charging
