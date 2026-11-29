(medtrum-nano-300u)=
# Medtrum Nano 200U / 300U

These instructions are for configuring the Medtrum insulin pump.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pump capabilities with AAPS
* All loop functionality supported (SMB, TBR etc)
* Automatic DST and timezone handling
* Extended bolus is not supported by AAPS driver

## Hardware and software requirements
* **Compatible Medtrum pumpbase and reservoir patches**
    - Currently supported:
        - Medtrum TouchCare Nano 200U with pumpbase refs: **MD0201** and **MD8201**.
        - Medtrum TouchCare 300U with pumpbase ref: **MD8301**.
        - If you have an unsupported model and are willing to donate hardware or assist with testing, please contact us via discord [here](https://discordapp.com/channels/629952586895851530/1076120802476441641).
* **AAPS built and installed** using the [Build APK](../SettingUpAaps/BuildingAaps.md) instructions.
* **Compatible Android phone** with a BLE Bluetooth connection
    - See AAPS [Release Notes](../Maintenance/ReleaseNotes.md)

## Before you begin

**SAFETY FIRST** Do not attempt this process in an environment where you cannot recover from an error (extra patches, insulin, and pump control devices are must-haves).

**The PDM and Medtrum App will not work with a patch that is activated by AAPS.** Previously you may have used your PDM or Medtrum app to send commands to your pump. For security reasons you can only use the activated patch with the device or app that was used to activate it.

*This does NOT mean that you should throw away your PDM. It is recommended to keep it somewhere safe as a backup in case of emergencies, for instance if your phone gets lost or AAPS is not working correctly.*

**Your pump will not stop delivering insulin when it is not connected to AAPS** Default basal rates are programmed on the pump as defined in the current active profile. As long as AAPS is operational, it will send temporary basal rate commands that run for a maximum of 120 minutes. If for some reason the pump does not receive any new commands (for instance because communication was lost due to pump - phone distance) the pump will fall back to the default basal rate programmed on the pump once the Temporary Basal Rate ends.

**The AAPS Profile does not support a 30 minute basal rate time frame** If you are new to AAPS and are setting up your basal rate profile for the first time, please be aware that basal rates starting on a half-hour basis are not supported, and you will need to adjust your basal rate profile to start on the hour. For example, if you have a basal rate of 1.1 units which starts at 09:30 and has a duration of 2 hours ending at 11:30, this will not work. You will need to change this 1.1 unit basal rate to a time range of either 9:00-11:00 or 10:00-12:00. Even though the Medtrum pump hardware itself supports the 30 min basal rate profile increments, AAPS is not able to take them into account with its algorithms currently.

**0U/h profile basal rates are NOT supported in AAPS** While the Medtrum pump does support a zero basal rate, AAPS uses multiples of the profile basal rate to determine automated treatment and therefore cannot function with a zero basal rate. The minimum profile basal rate is 0.05 U/h.

Tilapäisen nollabasaalin voi asettaa ”Irrota pumppu” -toiminnolla tai yhdistelmällä ”Poista loop käytöstä” / tilapäinen basaali tai ”Keskeytä loop” / tilapäinen basaali.

## Setup

```{caution}
When you activate a patch with **AAPS**, you **MUST** turn off every other device that can talk to the Medtrum pump base, for example an active PDM or the Medtrum app.
```

### Step 1: Select Medtrum pump

#### Option 1: New installations

Jos asennat **AAPS**:n ensimmäistä kertaa, **Ohjattu käyttöönotto** opastaa sinut asetusten läpi. Valitse **Medtrum**, kun pääset **Pumppu**-vaiheeseen.

Jos olet epävarma, voit myös valita **Virtuaalipumppu** -vaihtoehdon ja valita **Medtrum**-pumpun myöhemmin, kun **AAPS** on määritetty (katso vaihtoehto 2).

![Ohjatun käyttöönoton pumppuvaihe](../images/setup-wizard/Wizard-Pump.png)

#### Vaihtoehto 2: Kokoonpano-näkymä

Olemassa olevassa asennuksessa voit valita **Medtrum**-pumpun kohdassa [Kokoonpano > Pumppu](#Config-Builder-pump):

Avaa vasemman yläkulman **valikko** (☰), napauta **Kokoonpano** > **Pumppu** ja valitse **Medtrum**-kortti. Only one pump can be active at a time.

![Kokoonpano > Pumppu ja Medtrum-lisäosa](../images/v4/Configuration/configuration_pump_list_4.png)

Kun se on valittu, **Medtrum**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Medtrum-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/medtrum_enabled.png)

**Avaa lisäosa** (tai **Hallinta → Pumppu**) avaa Medtrumin pumppunäkymän. You use it to change patches and to see the pump status. Before a patch is activated it looks like this:

![Medtrum pump screen before pairing](../images/v4/Pumps/medtrum_pump_screen.png)

(medtrum-step-2)=
### Step 2: Change Medtrum settings

Napauta **Asetukset** **Medtrum**-kortissa kohdassa **Kokoonpano** > **Pumppu**. You can also tap the gear icon in the top-right corner of the Medtrum pump screen. Tämä avaa **Medtrum-pumpun asetukset**:

![Medtrum driver settings](../images/v4/Pumps/medtrum_settings.png)

```{note}
**Sarjanumero**-asetusta ei enää ole. **AAPS** finds your pump base with a Bluetooth scan the first time you activate a patch (see [Step 3](#medtrum-activate-patch)), and remembers its serial number. To use a different pump base, see [Unpair](#medtrum-unpair).
```

#### Hälytysasetukset

***Default: Beep.***

This setting changes the way that the pump alerts you when there is a warning or error.

- **Äänimerkki**: patch piippaa hälytyksistä ja varoituksista.
- **Äänetön**: patch ei ilmoita hälytyksistä eikä varoituksista.

Note: In silent mode **AAPS** still sounds the alarm, depending on your phone's volume settings. If you do not respond to the alarm, the patch eventually beeps.

#### Ilmoitus pumpun varoituksesta

***Default: Enabled.***

This setting changes the way **AAPS** shows notifications for non-critical pump warnings. When enabled, a notification is shown on the phone when a pump warning occurs, including:
- Paristo vähissä
- Low reservoir (20 units)
- Patch expires soon

Suosittelemme pitämään tämän käytössä, kun pumpun hälytykset on asetettu tilaan **Äänetön**. In either case these warnings are also shown on the Medtrum pump screen under [Active alarms](#medtrum-active-alarms).

(medtrum-patch-expiration)=
#### Patchin vanheneminen

***Default: Enabled.***

This setting changes the behavior of the patch. When enabled, the patch expires after 3 days and gives an audible warning if you have sound enabled. After 3 days and 8 hours the patch stops working.

If this setting is disabled, the patch does not warn you before it stops. With recent pump base firmware, a patch runs for 5 days at most.

#### Pumpun vanhenemisvaroitus [tuntia]

***Default: 72 hours.***

This setting changes the time of the expiration warning. When [Patch Expiration](#medtrum-patch-expiration) is enabled, **AAPS** shows a notification this many hours after activation.

#### Tunnin enimmäisinsuliini [yksikköä]

***Default: 25U.***

This setting changes the maximum amount of insulin that can be delivered in one hour. If this limit is exceeded, the patch suspends and gives an alarm. Voit kuitata hälytyksen pumppunäkymän **Nollaa hälytykset** -painikkeella, katso [Reset alarms](#nano-reset-alarms).

Set this to a sensible value for your insulin requirements.

#### Päivän enimmäisinsuliini [yksikköä]

***Default: 80U.***

This setting changes the maximum amount of insulin that can be delivered in one day. If this limit is exceeded, the patch suspends and gives an alarm. Voit kuitata hälytyksen pumppunäkymän **Nollaa hälytykset** -painikkeella, katso [Reset alarms](#nano-reset-alarms).

Set this to a sensible value for your insulin requirements.

#### Etsi pumppua yhteysvirheen jälkeen

***Default: Off.***

Löytyy kohdasta **Lisäasetukset**.

Only enable this if you have connection problems. When enabled, the driver scans for the pump again before trying to reconnect to it. Make sure the Location permission for **AAPS** is set to "Allow all the time".

### Step 2b: AAPS alert settings

These settings are not part of the Medtrum driver. Avaa ne päänäkymän oikean yläkulman **Asetukset**-kuvakkeesta (ratas). See [Settings](../SettingUpAaps/Preferences.md) for more.

#### BT Watchdog

Avaa **Asetukset** > **Pumppu**:

![Asetukset > Pumppu](../images/preferences/settings_pump.png)

**BT Watchdog** switches off the phone's Bluetooth for one second if **AAPS** cannot connect to the pump. This may help on some phones where Bluetooth freezes.

Enable this setting if you often have connection problems with your pump.

#### Local alerts

Avaa **Asetukset** > **Paikalliset hälytykset**:

![Asetukset > Paikalliset hälytykset](../images/preferences/settings_local_alerts.png)

##### Hälytä, jos pumppuun ei saada yhteyttä

***Default: Enabled.***

This setting is forced on when the Medtrum driver is enabled. It alerts you when the pump is unreachable. This can happen when the pump is out of range, or when it is not responding because of a faulty patch or pump base, for example when water leaks between the pump base and the patch.

For safety reasons this setting cannot be disabled.

##### Pumpun yhteyskatkon raja

***Default: 30 min.***

This setting changes how long **AAPS** waits before alerting you that the pump is unreachable.

You can change this setting when using the Medtrum pump, but we recommend keeping it at 30 minutes for safety reasons.

(medtrum-activate-patch)=
### Step 3: Activate patch

**Before you continue:**
- Have your Medtrum pump base and a new reservoir patch ready.
- Turn off other devices that can talk to the Medtrum pump (PDM and Medtrum app).
- Ideally, make sure **AAPS** is set up and a [profile is activated](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Jos mikään profiili ei ole aktiivinen, aktivointi alkaa vaiheella **Profiili vaaditaan**, jossa valitset aktivoitavan profiilin.

#### Start the activation

Avaa [Medtrumin pumppunäkymä](#nano-overview) (**Hallinta → Pumppu**) ja napauta **Vaihda patch**. If you have set up [settings protection](#Preferences-protection), you must enter your password or PIN first.

If a patch is already active, you are asked to deactivate it first, see [Deactivate patch](#nano-deactivate-patch).

The activation is a step-by-step wizard. Follow the prompts to fill and activate a new patch. Voit keskeyttää missä tahansa vaiheessa napauttamalla **Peruuta**.

```{important}
Only put the patch on your body and insert the cannula when the wizard tells you to (after priming is complete).
```

The first steps you see depend on your setup:

1. **Profiili vaaditaan**: vain jos mikään profiili ei ole aktiivinen. Select the profile to apply, then continue.
2. **Etsi pumppu**: vain ensimmäisellä kerralla tai sen jälkeen, kun olet käyttänyt toimintoa [Unpair](#medtrum-unpair). Connect the pump base to a fresh patch to power it on. **AAPS** scans for nearby Medtrum pump bases (their names start with `MT`). Tap yours in the list. **AAPS** saves its serial number, then goes straight to filling the patch.

   ![Etsi pumppu -vaihe etsii Medtrum-pumppuyksikköä](../images/medtrum/activation/FindPump.png)

3. **Aktivoi patch**: vain kun **AAPS** tuntee jo pumppuyksikkösi. Näytössä lukee ”Ei aktiivista patchia. Aloita aktivointi painamalla **Seuraava**.” Varmista, että pumppuyksikköä **ei** ole vielä kytketty patchiin, ja napauta sitten **Seuraava**.

![Start Activation](../images/medtrum/activation/StartActivation.png)

#### Connect and fill the patch

![Fill the patch](../images/medtrum/activation/FillPatch.png)

Connect the pump base to the patch, remove the residual air and fill the patch with insulin. A minimum of 70 units is needed for activation. The screen shows the reservoir level. Do not attach the patch to your body yet.

Kun patch on tunnistettu ja täytetty, **Seuraava**-painike tulee näkyviin. Tap it.

#### Select insulin

This step only appears if you have more than one insulin set up in **AAPS**. Select the insulin you are filling the patch with. **AAPS** applies a profile switch with this insulin after activation.

#### Prime the patch

![Half press](../images/medtrum/activation/HalfPress.png)

Do **not** remove the safety lock. Paina patchin neulapainike puoliväliin ja aloita esitäyttö napauttamalla **Seuraava**.

![Prime progress](../images/medtrum/activation/PrimeProgress.png)

Wait for priming to complete.

![Prime complete](../images/medtrum/activation/PrimeComplete.png)

Kun esitäyttö on valmis, jatka napauttamalla **Seuraava**.

#### Pistokohtien kierto

Tämä vaihe näkyy vain, jos hallitset pumpun pistokohtia [Pistokohtien kierto](#Aapsscreens-site-rotation) -toiminnolla (asetus **Hallitse pumpun pistokohtien kiertoa**). Choose where you place the patch on your body, or skip this step.

#### Attach patch

![Attach patch](../images/medtrum/activation/AttachPatch.png)

Clean the skin and remove the stickers. Remove the safety lock, attach the patch to your body, and press the needle button to insert the cannula.

Aktivoi patch napauttamalla **Seuraava**.

#### Activate patch

![Activate patch](../images/medtrum/activation/ActivatePatch.png)

**AAPS** activates the pump and sets the initial basal rate. Please wait. When activation is complete, the following screen appears:

![Activation complete](../images/medtrum/activation/ActivationComplete.png)

```{admonition} Older screenshot
:class: note
Lukuun ottamatta **Etsi pumppu** -vaihetta yllä olevat aktivoinnin kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta ja voivat näyttää erilaisilta **AAPS** 4:ssä.
```

It shows how many units are left in the patch. Tap **OK** to return to the pump screen.

```{tip}
After a new activation, [export your settings](../Maintenance/ExportImportSettings.md). This lets you recover this patch session later, for example on a new phone.
```

(nano-deactivate-patch)=

### Deactivate patch

Deaktivoi aktiivinen patch avaamalla [Medtrumin pumppunäkymä](#nano-overview) (**Hallinta → Pumppu**) ja napauttamalla **Vaihda patch**.

![Deactivate patch](../images/medtrum/activation/DeactivatePatch.png)

You are asked to confirm that you want to deactivate the current patch. **Tätä ei voi perua.** Deaktivoi napauttamalla **Seuraava** tai palaa pumppunäkymään napauttamalla **Peruuta**.

![Deactivate progress](../images/medtrum/activation/DeactivateProgress.png)

Jos **AAPS** ei pysty deaktivoimaan patchia (esimerkiksi koska pumppuyksikkö on jo irrotettu patchista), unohda nykyinen patchin käyttöjakso napauttamalla **Hävitä**. You can then activate a new patch.

![Deactivate complete](../images/medtrum/activation/DeactivateComplete.png)

When deactivation is complete, retract the needle and remove the patch from your body. Remove the pump base and dispose of the used patch. Palaa pumppunäkymään napauttamalla **OK** tai aloita uuden patchin aktivointi napauttamalla **Seuraava**.

(nano-resume-interrupted-activation)=

### Resume interrupted activation

If a patch activation is interrupted, for example because the phone battery runs out, you can resume it. Avaa [Medtrumin pumppunäkymä](#nano-overview) (**Hallinta → Pumppu**) ja napauta **Vaihda patch**.

![Resume interrupted activation](../images/medtrum/activation/ActivationInProgress.png)

Jatka aktivointia napauttamalla **Seuraava**. Nollaa aktivoinnin tila napauttamalla **Hävitä**, jotta voit aktivoida uuden patchin.

![Reading activation status](../images/medtrum/activation/ReadingActivationStatus.png)

```{admonition} Older screenshot
:class: note
The screenshots in **Deactivate patch** and **Resume interrupted activation** are from an earlier **AAPS** version and may look different in **AAPS** 4.
```

The driver reads the activation status from the pump. If this works, the wizard continues at the step where it stopped.

(nano-overview)=

## Pump screen

Medtrumin pumppunäkymä (**Hallinta → Pumppu**) näyttää Medtrum-patchin nykyisen tilan. It also has buttons to change the patch, reset alarms and refresh the status. Yläreunan banneri näyttää tärkeät tilat, esimerkiksi **Patchia ei ole aktivoitu** tai **Pumppu on keskeytetty**.

![Medtrum pump screen with an active patch](../images/v4/Pumps/medtrum_pump_screen_active.png)

The screen can show these rows. Some rows only appear when they have a value.

- **Viimeisin yhteys**: kuinka kauan sitten **AAPS** viimeksi muodosti yhteyden pumppuun.
- **Viimeisin bolus**: viimeisin annosteltu bolus.
- **Paristo**: patchin pariston nykyinen jännite.
- **Säiliö**: säiliön nykyinen täyttötaso.
- **Sarjanumero**: pumppuyksikkösi sarjanumero.
- **Pumpun tila**: pumpun nykyinen tila. Esimerkiksi **Aktiivinen** (patch on aktivoitu ja toimii normaalisti) tai **Pysäytetty** (patchia ei ole aktivoitu).
- **Perusbasaalitaso**: profiilisi basaalitaso, joka on nyt käynnissä.
- **Tilapäinen basaali**: tilapäinen basaali, jos sellainen on käynnissä.
- **Aktiivinen bolus**: bolus, jota annostellaan juuri nyt.
- **Aktiiviset hälytykset**: katso [alempaa](#medtrum-active-alarms).
- **Pumpun tyyppi**: pumppuyksikkösi malli.
- **Laiteohjelmistoversio**: pumppuyksikön laiteohjelmistoversio.
- **Patchin nro**: aktivoidun patchin järjestysnumero. It goes up by one every time you activate a new patch.
- **Aktivointi**: patchin aktivoinnin päivämäärä ja kellonaika sekä kuinka kauan siitä on.
- **Patch vanhenee**: päivämäärä ja kellonaika, jolloin patch vanhenee. Näyttää **Ei käytössä**, jos [Patch Expiration](#medtrum-patch-expiration) ei ole käytössä.

(medtrum-active-alarms)=
### Aktiiviset hälytykset

This row shows any alarms that are active right now, for example a low reservoir or an expiring patch.

### Päivitä

This button refreshes the status of the patch. It is only available when a patch is active and **AAPS** is not connected to the pump at that moment.

### Vaihda patch

This button starts the wizard to change the patch. See [Activate patch](#medtrum-activate-patch) for more information.

(medtrum-unpair)=
### Pura pariliitos

This button only appears when **AAPS** knows a pump base. It clears the stored pump base serial number and disconnects. Kun seuraavan kerran aktivoit patchin, **AAPS** etsii pumppuyksikköä uudelleen (vaihe **Etsi pumppu**). Use this if you switch to a different pump base. Only do this when no patch is active.

(nano-reset-alarms)=

### Nollaa hälytykset

**Nollaa hälytykset** -painike näkyy pumppunäkymässä vain, kun patch on itse keskeyttänyt annostelun, esimerkiksi päivittäisen enimmäisinsuliinimäärän hälytyksen jälkeen. Tap it to reset the alarms and resume insulin delivery.

![Nollaa hälytykset](../images/medtrum/ResetAlarms.png)

```{admonition} Older screenshot
:class: note
The screenshot above is from an earlier **AAPS** version. **AAPS** 4:ssä pumppunäkymä näyttää erilaiselta, mutta **Nollaa hälytykset** -painike toimii samalla tavalla.
```

## Switching phone, export/import settings

When you switch to a new phone, do the following:
* [Export settings](../Maintenance/ExportImportSettings.md) on your old phone.
* Transfer the settings file from the old phone to the new phone, and import it into **AAPS**. Valitse tuontinäytössä **Korvaa myös pumpun asetukset**, muuten patchin käyttöjakso ei siirry uuteen puhelimeen.

The imported settings file must be from the patch session you are using now, otherwise the patch will not connect (see [Tubeless pumps](#ExportImportSettings-tubeless-pumps)).

After a settings import, the driver syncs the history with the pump. This can take a while, depending on the age of the settings file. The progress ("Syncing records, ... left") is shown on the main screen:

![Sync progress](../images/medtrum/SyncProgress.png)

(medtrum-nano-troubleshooting)=

## Troubleshooting

### Connection issues

If you have connection timeouts or other connection problems:
- In the Android app settings for **AAPS**, set the Location permission to "Allow all the time".
- Kokeile ottaa käyttöön **Etsi pumppua yhteysvirheen jälkeen** (Medtrum-asetukset > **Lisäasetukset**) ja **BT Watchdog** (**Asetukset** > **Pumppu**), katso [Vaihe 2](#medtrum-step-2).

### Bluetooth issues
For known issues with Bluetooth connections, dropouts of pump/pods, or activation and connection issues [Bluetooth Troubleshooting](../GettingHelp/BluetoothTroubleshooting.md)

### Activation interrupted

If the activation is interrupted, for example by an empty phone battery or a phone crash, you can resume it. Napauta pumppunäkymässä **Vaihda patch** ja noudata kohdan [Keskeytyneen aktivoinnin jatkaminen](#nano-resume-interrupted-activation) ohjeita.

### Preventing patch faults

The patch can give a variety of errors. To prevent frequent errors:
- Make sure the pumpbase is properly seated in the patch and no gaps are visible.
- When filling the patch do not apply excessive force to the plunger. Do not try to fill the patch beyond the maximum that applies to your model.

## Where to get help

All of the development work for the Medtrum driver is done by the community on a **volunteer** basis; we ask that you to remember that fact and use the following guidelines before requesting assistance:

-  **Level 0:** Read the relevant section of this documentation to ensure you understand how the functionality with which you are experiencing difficulty is supposed to work.
-  **Level 1:** If you are still encountering problems that you are not able to resolve by using this document, then please go to the *#Medtrum* channel on **Discord** by using [this invite link](https://discord.gg/4fQUWHZ4Mw).
-  **Level 2:** Search existing issues to see if your issue has already been reported at [Issues](https://github.com/nightscout/AAPS/issues). If it exists, please confirm/comment/add information on your problem. If not, please create a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach [your log files](../GettingHelp/AccessingLogFiles.md).
-  **Be patient - most of the members of our community consist of good-natured volunteers, and solving issues often requires time and patience from both users and developers.**