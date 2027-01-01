
# Release notes

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Please follow the instructions in the [update manual](UpdateToNewVersion.md) to update to a new version. The troubleshooting section also addresses the most common difficulties encountered when updating **AAPS** on the update manual page.

```{admonition} Upgrading from AAPS v3?
:class: tip
See [What changed in AAPS v4](V4Changes.md) for the notable behavioral changes — features that have moved, been renamed, or been removed.
```

You will receive a notification like this when a new update is available:

![Update info](../images/AAPS_LoopDisable90days.png)

If you do not update until expiration date **AAPS** will switch to Open Loop.

See [End of life](EndOfLife.md) for AAPS version end dates.

**Do not ignore the notification.** New versions of **AAPS** provide important safety fixes. Therefore, every **AAPS** user must update to the latest version as soon as possible. This is an effort to try to improve the safety for each **AAPS** user and the DIY community. Thank you for your understanding.

(maintenance-android-version-aaps-version)=

## Android version and AAPS version

If your smartphone uses an Android Version older than Android 12 you will not be able to use AAPS v3.4 and up as it requires at least Android 12.

In order to allow users with older Android to use older version of AAPS new versions were pushed which only change version verification. No other improvements are included.

Find your Android version in the table below and use the matching **AAPS** version. The code is downloaded from <https://github.com/nightscout/AndroidAPS> using the branch shown.

| Your Android version | AAPS version to use | Branch to download |
| -------------------- | ------------------- | ------------------ |
| Android 12 and up    | Latest version      | [master](https://github.com/nightscout/AndroidAPS) (default) |
| Android 11           | **3.3.2.1**         | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10        | **3.2.0.4**         | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8            | **2.8.2.1**         | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7            | **2.6.2**           | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2) |

## WearOS version

- AAPS requires WearOS 3.0, 3.2 or 3.5 (Android 11, API level 30) or newer. WearOS 2 watches are not supported.

```{tip}
WearOS 5, API level 34 (Android 14) has [limitations](#BuildingAapsWearOs-WearOS5).
```

Versions with a heading are the latest release for each Android version (see the table above). The other releases follow in between, with their notes or a link to them on GitHub.

(version410)=

## Version 4.1.0

Release date: not defined yet

**AAPS** 4.1 is in development and not released yet. This list follows the development version and can still change.

**New**

- BG sources: **AAPS** connects to the sensor itself, with no other app:
  - **Dexcom G7 / ONE+**, with a start wizard, a sensor screen, a pre-soak sensor and **Direct to watch** ([AAPS connects to the sensor](#DexcomG7-direct))
  - **Eversense** (E3 and 365): **AAPS** connects to the transmitter, with calibration from **AAPS** ([Direct connection](#eversense-direct-connection))
  - **Libre 2 / 2 Plus**: **AAPS** starts and reads the sensor over NFC and Bluetooth, with a value every minute ([AAPS connects to the sensor](#libre2-direct))
- [Alerts and alarms](#alerts):
  - **AAPS** has its own BG alarms: urgent low, low, high, persistent high, falling fast, rising fast, predicted low and missed readings
  - In **Alert kinds** you choose, for each phone, how each alert rings. Alerts that affect insulin delivery always ring
  - The alarm screen has **Silence this phone for** and **Dismiss**. A BG alarm that is dismissed on every paired phone says **Dismiss on every phone**. BG alarms can be paused
  - **Test** plays an alert as it will ring. The test of an alarm also shows on the phone and on the watch
  - Every phone rings its own BG alarms, with the same rules on the master and on its clients ([Alarms on the master and on clients](#client-master-control-alarms))
  - **Alarm screen over other apps** is a new recommended permission ([Setup wizard](#setup-wizard-alarm-screen-over-other-apps))
- Pumps:
  - **Omnipod 5** is a new pump driver ([Omnipod 5](../CompatiblePumps/Omnipod5.md))
  - **Change patch** in **Manage** starts the change of a patch or pod, for all patch pumps and pods. It asks for the bolus protection
- Main screen:
  - The status card shows the sensor warm-up, a sensor issue and the pre-soak sensor, when **AAPS** connects to the sensor itself. A paired **AAPSClient** shows the same rows ([Dexcom G7](#DexcomG7-direct-warmup), [Libre 2](#libre2-direct-warmup))
  - A **CGM** button in **Manage** opens the screen of the sensor, when **AAPS** connects to the sensor itself ([CGM, Calibration and Change patch](#aaps-screens-cgm-calibration-buttons))
  - A client with the **Caregiver** role can switch the loop to the pre-soak sensor ([Pre-soak sensor](#DexcomG7-direct-presoak))

**Changed**

- [Configuration](#Config-Builder-bg-source): the BG sources are in three groups: **AAPS connects to the sensor**, **Through another app** and **For testing only**
- Calibration: your BG source decides where a calibration goes, also for a calibration sent by SMS or from a paired client ([Where a calibration goes](#Config-Builder-calibration-where))
- Main screen:
  - The BG source shortcut in the bottom bar shows a **!** when the sensor that **AAPS** connects to needs you ([BG warning sign](#aaps-screens-bg-warning-sign))
  - The sensor age limits follow the lifetime of the sensor, when the BG source knows it
  - A profile value outside the safety limits shows a card instead of an alarm ([Hard limit cards](#key-aaps-features-hard-limit-cards))
- Settings: the section **Local alerts** is now called **Alerts**. The settings **Alert on carbs required**, **Alert if no BG data is received** and **NS alarms** are gone: these are now alert kinds ([Preferences](#preferences-alerts))
- Pumps:
  - Pump alarms of Omnipod, Dana, Diaconn G8, Equil, CareLevo, Accu-Chek Combo and Medtrum are **AAPS** alerts
  - [Medtrum](#medtrum-pump-alarms): the setting **Notification on pump warning** is gone. The warnings of the patch are alerts, and a low battery of the patch rings as an alarm. The alert **Pump is suspended** has a **Reset alarms** button
  - Medtrum: the patch wizard tells what happened and what to do, in place of "Unexpected state" ([The wizard shows an error](#medtrum-wizard-errors)). When a bolus end is not known, **AAPS** counts the whole bolus until it can read the patch
  - Medtrum: after **Unpair**, the temp basal and the last bolus of the old pump base no longer stay in **AAPS**
  - [Accu-Chek Combo](#combov2-alerts): a wrong basal profile on the pump, an unknown temp basal and an unknown bolus are alerts too
  - Accu-Chek Combo: **Unpair** also works with Bluetooth off, tells what it does, and is refused while a bolus runs ([pump screen](#combov2-tab-contents))
  - Accu-Chek Combo: a message tells when another app keeps the Bluetooth of the phone busy (#5767)
  - Accu-Chek Combo: pairing also works on phones that need an authenticated Bluetooth connection (#5496)
  - Accu-Chek Combo fixes: Stop before the bolus starts gives no insulin (#5812); a high temp basal is never above the rate asked for (#5725); the temp basal in **AAPS** agrees with the pump (#5833, #5813, #5798); **AAPS** uses the basal profile that the pump runs (#5832); a bolus asked for 5 minutes or more after an unknown bolus was found is delivered (#5632); a connection lost after a button press on the pump no longer blocks the next command (#5767); the **Pump is suspended** card goes away when the pump runs again; the pairing PIN is no longer written to the log
  - Omnipod DASH and Omnipod 5: when a pod fails during a bolus and cannot report the amount, **AAPS** counts the whole bolus and tells you ([Pod Failures](#omnipod-dash-pod-failures))
  - Equil: **Reset Databases** also clears the pump history
  - Omnipod DASH and Omnipod 5: **AAPS** updates the pod time by itself after a time zone or DST change ([Time zone and DST changes](#omnipod-dash-time-change))
  - Omnipod DASH: the **Bluetooth bonding** setting is removed
  - The search for a pump in a pairing wizard stops after 30 seconds and offers **Scan again**
  - The setup wizard can finish without an active patch or pod
  - With Bluetooth off on the phone, a pump command fails after 10 seconds and a card asks you to turn Bluetooth on ([Bluetooth is off on the phone](#bluetoothtroubleshooting-bluetooth-off))
  - A reservoir level that was not read yet is no longer taken as empty: automations on a low reservoir level no longer run at app start, for all pumps (#5768)
- Wear OS: a phone alarm on the watch has the same answers as its notification on the phone ([Phone alarms on the watch](#WearOsSmartwatch-phone-alarms))

---

(version403)=

## Version 4.0.3

Release date: not defined yet

**AAPS** 4.0.3 is in development and not released yet. This list follows the development version and can still change.

**New**

- Wear OS:
  - The main menu of the watch has three lists, as the bottom bar of the phone: **Treatments**, **Scenes** and **Manage** ([Treatments list](#WearOsSmartwatch-treatments-list))
  - [Scene picker](#WearOsSmartwatch-scene-picker): change or end the running scene and start the Ongoing scene from the watch. The Scene tile can show **Ongoing**, **Scenes** and a **Change** button
  - [Treatments list](#WearOsSmartwatch-treatments-list) with your QuickWizard entries
  - [Profile picker](#WearOsSmartwatch-profile-picker): switch to another profile from the watch
  - A tap on the time of the [Overview watchface](#wearos-overview-watchface) opens the scene picker

**Changed**

- Wear OS:
  - The [Overview watchface](#wearos-aaps-v4-watchface) is the default watchface and the first card on the **Wear** screen. A watchface you chose stays
  - While a scene runs, a temp target or a profile switch from the watch opens the scene picker
  - [Loop Status](#WearOsSmartwatch-loop-status) shows the temp basal that runs and the SMB that was given, as the insulin now line does. The Scene card shows **SMB** when the scene changes it. On AAPSClient a percent temp basal no longer shows as U/h (#5937)
  - A picker opened from the menu stays open after a choice
  - A QuickWizard entry with valid hours over midnight shows on the Quick Wizard tile
  - Fixes: no wrong age on complications before the first reading (#5893); the watch vibrates once for each bolus and keeps the progress notification of the next bolus (#5890); the Pump and TDD status screens have no confirm page (#5892); a small negative IOB keeps its minus sign on complications; a reading below 36 mg/dL shows right on the watch; the *time to eat* alarm comes back after a watch restart
- Main screen:
  - The arrow of the insulin now chip follows the last loop run only while the loop gives insulin by itself
  - With Autosens off, the chips stay beside BG on a narrow phone

---

(latestrelease)=

(version402)=

## Version 4.0.2

Release date: 29-12-2026

4.0.2 changes how the main phone uses Nightscout. Please read [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only) before you update.

4.0.2 needs **Nightscout 15.0.9** or newer. Please update Nightscout first, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
The main phone no longer takes treatments, temp targets, profile changes or running mode changes that were entered on the Nightscout website or in other apps. To make changes from another phone, use a paired [AAPSClient](../RemoteFeatures/ClientMasterControl.md) and turn on **Allow client control** on the main phone.
```

**New**

- Wear OS 6 @olorinmaia @t1dude:
  - [Overview watchface](#wearos-overview-watchface): a simple watchface that looks like the overview on the phone
  - The watchfaces are cards with a preview on the **Wear** screen of the phone ([the watchface AAPS installs](#wearos-aaps-v4-watchface))
  - New complication **Reservoir** ([Complications](#Watchfaces-complications))
  - The **Target** complication can be a [side bar](#wearos-overview-watchface-side-bars) of the Overview watchface, with the time left of a temporary target
- Wear OS: a [Temp Target picker](#WearOsSmartwatch-temp-target-picker) with all presets of the phone, also the ones you made yourself. The Temp Target tile can show your own presets @olorinmaia

**Changed**

- Nightscout @MilosKozak:
  - The main phone always uploads all its data, BG included. The settings for upload, for receiving data from Nightscout and for websockets are removed ([Preferences](#Preferences-nsclient-synchronization))
  - The main phone takes from Nightscout only BG (when Nightscout is the BG source), the food list and the data of a Full sync. What was called hardened mode is now always on ([What the master takes from Nightscout](#client-master-control-hardened-mode))
  - **Allow client control** is off by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings. A main phone with paired clients keeps it on
  - The main phone keeps a websocket open only while client control is on or Nightscout is the BG source; otherwise it checks Nightscout every 5 minutes
  - Full sync takes only the data that an AAPS master wrote. The file `full_sync_all` in `AAPS/extra` makes one Full sync take everything ([Troubleshooting NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - A notification explains the change once after the update, on the main phone and on AAPSClient
  - Nightscout 15.0.9 or newer is necessary. With an older Nightscout, AAPS shows a notice ([Food is shared through Nightscout](#v4changes-food-sync))
  - AAPSClient says when Nightscout does not accept its token or the token may only read, at PIN pairing and later with a notification. It also says when the main phone no longer knows it, for example after the main phone was replaced ([Troubleshooting](#client-master-control-troubleshooting))
- Food @MilosKozak:
  - A food that is added or changed in Nightscout comes to AAPS without a Full sync (#5675)
  - The main phone uploads its food changes to Nightscout. A paired AAPSClient with the role Caregiver changes food through the main phone ([Food is shared through Nightscout](#v4changes-food-sync))
- [Scenes](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - A running scene owns the temp target and the profile: they cannot be changed outside the scene, except a Hypo temp target ([What you cannot change while a scene runs](#scenes-locks))
  - The running scene can be changed while it runs; its profile percentage moves in steps of 5 ([Changing the running scene](#scenes-change-running))
  - The **Ongoing** card starts a scene from values you set for a while, without saving it in your list of scenes ([The Ongoing scene](#scenes-ongoing))
  - A scene keeps its own target value. **Load target from** copies the target of a temp target preset
- [Automation](../DailyLifeWithAaps/Automations.md): new action **Stop scene** @olorinmaia
- Main screen @MilosKozak:
  - New status block: the running mode is drawn around the BG circle, and chips show what the loop does with insulin now and the sensitivity in words ([Status block](#aaps-screens-profile--target))
  - The top bar hides in every layout. A menu button and a settings button stay beside the profile pill
  - The [widgets](../DailyLifeWithAaps/Widgets.md) **AAPS widget** and **AAPS glucose circle** look like the status block of the main screen
- [Configuration](#configuration-v4): one card per category. A tap on a plugin opens it, the swap button changes it @MilosKozak
- Settings: a banner tells when Simple mode hides settings ([Simple mode](#preferences-simple-mode)) @MilosKozak
- Settings: a failed save is tried again, and **AAPS** warns when it cannot save its settings and pump data (#5828) ([Troubleshooting](#generaltroubleshooting-aaps-app)) @MilosKozak
- Wear OS: the watch waits for the answer of the phone after a request and after the confirm, up to 20 seconds, and says when the phone did not answer ([When the phone answers slowly](#WearOsSmartwatch-waiting-for-phone))
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - AAPS checks the serial number and firmware of the pump at pairing
  - Only the bolus speeds 1.5 U/min and 3 U/min are offered: at a faster speed the pump gives only a part of the bolus. A faster speed that was chosen before is set to 3 U/min (#5869)
  - A reservoir or battery change with the old infusion set has a step to purge the air before the pump goes back on the base plate (#5854)
  - Automations on a low reservoir level no longer run at app start, while the level is not known yet (#5768)
  - The pairing and reservoir change wizards no longer skip the **Select Insulin** and **Site Rotation** steps
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - The hourly and daily maximum insulin are in units of insulin, also with a concentrated insulin. With U200 the patch stopped at twice the value before
  - The patch change wizard switches to the chosen insulin at the insulin step, before the prime
  - A patch that stops insulin delivery by itself during the activation is activated, and the last screen says why it stopped
- Settings export by [Automation](../DailyLifeWithAaps/Automations.md): the action waits for the cloud upload and fails when a chosen place fails @MilosKozak
- Profile helper: an age above 18 gets the profile of age 18 (#5689) @MilosKozak

**Contributors**

@MilosKozak @olorinmaia @Philoul @t1dude

Full changelog: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Version 4.0.1

Release date: 30-11-2026

4.0.1 is mostly a fix release for 4.0.0. Please update.

**New**

- [Main screen](#the-homescreen): a calmer design. BG stays at the top, basal, SMBs and treatments are drawn on the BG graph, quieter lines and a dotted grid @MilosKozak
- [Global search](../DailyLifeWithAaps/GlobalSearch.md): recent searches, each can be deleted @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (outside the US) through the Notification Reader @BernhardRo
- xDrip: the Libre 3 source is recognized as Libre 3 @ahaarrestad
- [Statistics](../Maintenance/Reviewing.md): eA1c and GMI also in mmol/mol; PGR uses the formula of the paper @MilosKozak
- Pumps: a pump that does not answer any more can be removed @MilosKozak
- DanaR: low reservoir option @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Prime/Fill is back @MilosKozak
- [Scenes](../DailyLifeWithAaps/Scenes.md): temp target in the Sleep template @MilosKozak
- Language: Hebrew added @MilosKozak

**Fixes**

- Pumps @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: a bolus, temp basal or extended bolus whose answer was lost is checked on the pump, and a stopped bolus counts only what was given
  - Dana RS/i: pairing no longer fails on an old bond or a second pump check answer
  - Omnipod DASH: a bolus of 16.15 U is no longer refused
  - Profile write: a write the pump did not do is not reported as done
  - [Insulin change](../AdvancedOptions/InsulinConcentration.md): alarm, and no doses, until the pump has the new concentration
  - Combo: every pump error lockout ends after its timeout
- [Carelevo](../CompatiblePumps/CareLevo.md): the insulin fill guide uses 1 mL, as in the official app @Kisu-Choi
- Loop and calculation @MilosKozak:
  - [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md): a TDD of 0 no longer stops the loop
  - An error in a graph step or in the AMA log no longer skips the loop run
  - AutoISF: the SMB delivery ratio BG range is shown in the profile unit
  - Autotune: fixes for extended boluses, days with no glucose, and ISF points with no insulin acting
- Nightscout and clients @MilosKozak:
  - One bad treatment no longer stops the sync, and "no end" durations stay
  - A space in the Nightscout address no longer crashes the app
  - An upgraded AAPSClient keeps the DIA of its records
  - A client that stopped uploading no longer shows its last battery level
  - The reservoir can be "unknown", instead of 0, on Nightscout, the watch and in automation
- Protection and settings @MilosKozak:
  - One prompt for all requests, the master password always works, fingerprint is asked again when the system stopped it
  - Settings store: safer writes and Keystore handling
  - Switching a plugin asks for the settings password, also from search (see [Configuration](../SettingUpAaps/ConfigBuilder.md))
  - SMS Communicator stays enabled after an upgrade from 3.x
  - Import: the insulin of a 3.x backup is added to the insulin list
- Notifications: the sound stops when an urgent alarm without actions is swiped away @jbr7rr
- Automation: a new glucose condition starts at the lowest value, and a pick in the trigger editor is shown at once @sashasochka @olorinmaia
- Graphs: the graphs below BG follow the BG zoom also with little history @olorinmaia; the newest reading is no longer missing @MilosKozak
- Site picker: the location names are translated @olorinmaia
- Main screen: status level colours, input buttons with scrolling, Samsung Now bar text @premnirmal
- No white flash between screens @mcnelson
- NS food: a decimal value no longer loses the whole food list @Philoul
- Right-to-left languages: graphs stay left to right, the delta keeps its sign in front @MilosKozak
- BG values are rounded, not truncated @MilosKozak
- Many smaller fixes on the screens: short windows, long names, landscape, light theme @MilosKozak
- Translations: thanks to all translators on Crowdin

**Contributors**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Full changelog: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Version 4.0.0**

Release date: 31-10-2026

**New features**

- New user interface: phone app rebuilt in Jetpack Compose @MilosKozak
- [Global search](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Kotlin Multiplatform migration, client for Windows, Mac, Linux desktop and iOS @MilosKozak
- [Scenes](../DailyLifeWithAaps/Scenes.md): save a set of actions and run them together @MilosKozak
- [Master ↔ Client control](../RemoteFeatures/ClientMasterControl.md): send commands from a client phone to the master @MilosKozak
  - [Client roles](#client-master-control-roles): Read-only, Meals, Caregiver or Admin for each client @MilosKozak
  - [Hardened mode](#client-master-control-hardened-mode): with client control on, the master takes changes only from paired clients @MilosKozak
  - Pairing with a QR code that also sets up Nightscout on the client, or with a PIN; the pairing secret is replaced right after pairing @MilosKozak
  - [Own Nightscout token](#client-master-control-own-token) for each client, with only the rights a client needs @MilosKozak
- [Insulin concentration](../AdvancedOptions/InsulinConcentration.md) support (U200, U500) across pumps, wizard and profiles @Philoul @MilosKozak
- Insulin management: insulin catalogue, nicknames, selection in profile and wizard @Philoul
- Calibration plugin @MilosKozak
- [Smoothing](../CompatibleCgms/SmoothingBloodGlucoseData.md): Unscented Kalman Filter (UKF) @piecycle
- New [automation actions](#automations-automation-action): **Change smoothing** @olorinmaia, and **Run**, **Enable** or **Disable scene** @MilosKozak
- [Site rotation](#Aapsscreens-site-rotation): track and rotate infusion sites @Philoul @MilosKozak
- [Autotune](../AdvancedOptions/Autotune.md) rework @Philoul
- New [widgets](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Accessibility: the phone app works with a screen reader - named controls, spoken status, graph descriptions and headings to skim @MilosKozak
- [Settings import](../Maintenance/ExportImportSettings.md): can keep the pump settings @MilosKozak
- Persistent notification uses Android live updates, with Samsung Now bar support and the delta @premnirmal
- BG graph: [press and hold](#aaps-screens-graph-press-and-hold) to see the values at a reading, on every graph of the overview @t1dude @olorinmaia
- Performance improvements @MilosKozak
- Automatic e-carbs in Bolus wizard @MilosKozak

**New devices**

- **CareLevo**: new [pump driver](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: support @MilosKozak
- **Instara**: new CGM source @leohunt

**Pump Driver Improvements**

- Pump overview screens rebuilt for Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn and Equil @MilosKozak
- **Omnipod DASH**: PDM style Ref codes and readable fault descriptions, drift compensation always on, better bolus type reporting @nl-ruud
- **Omnipod**: hard-end date for Dash & Eros @mcnelson
- **DanaR, RS**: pump emulator for testing @MilosKozak
- **Equil**: pump emulator for testing @MilosKozak
- Many pump and loop fixes @MilosKozak and others

**Wear OS**

- [Watch app](../WearOS/WearOsSmartwatch.md) rebuilt in Compose, new tiles and complications, automatic watch face install (Watch Face Push) on Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface available for WearOS 6.0 (GW7, GW8, GW9...) with a WFF dedicated watchface @Philoul @olorinmaia
- CustomWatchface can now include 5 Complication slots you can customize (new feature only available for older watches) @Philoul
- New [WFF watchface based on AAPS complications](#wearos-complications-watchface-setup) @olorinmaia
- Corrections in Bolus wizard and Quick wizard result @olorinmaia
- New BG graph and Running mode activity in main menu @olorinmaia
- Bolus wizard: [meal type](#WearOsSmartwatch-wizard-meal-type) page that splits the carbs like the phone wizard, and [carb time](#WearOsSmartwatch-wizard-carb-time) with the *time to eat* reminder on the watch @olorinmaia
- [Phone alarms on the watch](#WearOsSmartwatch-phone-alarms): the watch shows the alarm and offers Silence and Mute 5 min @olorinmaia

**Build**

- CI workflows for tag/branch builds, JDK version mapping @Angus-repo

**Contributors**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Full changelog: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Version 3.4.2.6

- Equil: improve stability @MilosKozak

---

(version3425)=

**Version 3.4.2.5**

- Equil fix race condition @MilosKozak

---

(version3424)=

**Version 3.4.2.4**

- Equil fixes @MilosKozak
- NS profile sync fix @MilosKozak

---

(version3423)=

**Version 3.4.2.3**

- Dash: Drift resolution @nl-ruud
- NSClientV3: Fix gap after reconnection @MilosKozak  
- Automation: Fix deserialization @MilosKozak
- Equil: Fix battery report @MilosKozak 
- Cleanup workflow @vanelsberg 
- Equil: improve error recovery @MilosKozak 
- DanaRS: fix domestic pump communication @MilosKozak 
- Insight: Fix TBR sync @MilosKozak 
- Dash: Fix activation bug @nl-ruud

---

(version3422)=

**Version 3.4.2.2**

- Fixing issues with Equil and Medtronic
- Improve safety of Medtrum

---

(version3421)=

**Version 3.4.2.1**

- Equil: fix Pairing and progress dialog @MilosKozak

---

(version3420)=

**Version 3.4.2.0**

Release date: 02-04-2026

- Equil: Fix resistance for different models @hhfcvmars
- Tidepool: Fix session @MilosKozak
- Medtrum: Fix activation path by preventing double fill @MilosKozak
- COB: Fix COB calculation (covers dangerous edge case) @MilosKozak

---

(version3410)=

**Version 3.4.1.0**

Release date: 08-03-2026

**Core**

- Fix DST handling @MilosKozak
- Improve and unify normal target identification (mgdl > 99, mmol > 5.5) @MilosKozak
- SMS: protect RESTART by PIN @MilosKozak
- Maintenance: warn if wrong directory selected @MilosKozak

**Pump Driver Improvements**

- **Omnipod DASH**: refactor BLE driver code to omnipod/common module @jwoglom
- **Omnipod DASH**: try to fix connection state @MilosKozak
- **Omnipod**: validate profile before pod activation to prevent wasting pods (#4534) @brianV
- **Medtronic**: fix same encoding type displayed in settings dialog @mifi100
- **Medtronic**: prepare pump common classes (Tandem preparation) @andy-rozman
- **RileyLink**: encoding fix (#4519) @mifi100
- **Equil**: expand insulin pump compatibility by serial number prefix (#4510) @hhfcvmars
- **Equil**: add logging @MilosKozak
- **Diaconn G8**: fix log sync bug and add firmware 3.58+ support @miyeongkim
- **Diaconn**: fix TBR duration unit conversion @miyeongkim
- **Diaconn**: use commandQueue.loadEvents() for history sync @miyeongkim
- Allow insulin delivery while loop is suspended but pump is available @cschuijt

**Cloud / Backup**

- Add backup to Google Drive @Angus-repo
- Notify UI on cloud storage error state change @Angus-repo
- Allow both local and cloud storage at the same time @Angus-repo

**Tidepool**

- Improve Tidepool OAuth2 migration @MilosKozak
- Fix indefinite Tidepool BLOCKED state, fix rejecting empty SSIDs @michaeln-synapse

**NSClient**

- NSCv3: improve reconnection @MilosKozak

**Wear OS**

- Display New IOB in Wizard Result if IOB is used in calculations @olorinmaia
- Fix Wear BolusProgress with Total Amount @Philoul

**UI**

- Improve ic_none icon for Site Rotation @Philoul
- Fix site rotation manage pump setting not being used @samfundev

**Contributors**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Version 3.4.0.0**

Release date: 31-12-2025

**Before upgrading:**

* This version requires Google Android 12.0 or above. Check your phone version before attempting to update.
* Update to latest Android Studio or better setup using browser build.

**New features**

* Running mode @MilosKozak
  * Show [loop status history](#AapsScreens-running-mode) in treatment tabs
  * Show and allow changing [loop status from AAPSClient](#RemoteControl_aapsclient).<br>NB : needs the setting [NSClient > Synchronization > Receive Running mode events](#Preferences-nsclient-synchronization)
* [New CGMs](../Getting-Started/CompatiblesCgms.md) : Glunovo, Intelligo, Sinocare
* [Site rotation](#Aapsscreens-site-rotation) support @Philoul
* New [automation action](#automations-automation-action) : enable or disable SMBs @MilosKozak
* Syai CGM is [trusted source](#GettingStarted-TrustedBGSource) and supports advanced filtering @MilosKozak

**Wear OS Improvements**

* dramatically reduced battery usage @MilosKozak 
* UI improvements and fixes @olorinmaia
* almost complete rewritten code to match current level of libs (WearOS 2 previously) @MilosKozak
* 2 new complications for extended data @Philoul
* Migrated to modern complication provider with DataStore @MilosKozak

**Memory Leak Fixes**

* Fixed memory leaks in code @MilosKozak
* Added LeakCanary memory leak reporting to Firebase Crashlytics @MilosKozak

**Pump Driver Improvements**

* **DanaI**: fixed disconnection issues @MilosKozak
* **RileyLink**: Speedup communication by minimizing delays @mifi100
* **Medtrum**: Added patch activation time and age display @vanelsberg, password uppercase fix @MilosKozak
* **Combo**: Fixed Test race conditions @MilosKozak @dv1
* **Equil**: Optimized connectivity, reduced battery usage @MilosKozak

**Nightscout Sync**

* Improved deduplication on NS failure @MilosKozak

**UI/UX Improvements**

* various improvements @MilosKozak @Philoul @olorinmaia

**Automation**

* New SMB control action - enable/disable SMB via automation @MilosKozak

**Testing**

* Added comprehensive unit tests for Equil, Eopatch, Dana, and Medtronic pumps @MilosKozak
* Improved test stability and coverage across multiple modules @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (Support for new Tidepool authentication) @MilosKozak

---

(version3321)=

## Version 3.3.2.1

Release date: 13-08-2025

- Fixed Omnipod Bluetooth connection on Android 16
- CI process (Browser build)
- Fix mmol-mgdl conversion
- Fix wrong time selection in dialogs in some timezones
- Fix reading keys in simple mode
- Fix missed predictions on wear
- Improved ConfigBuilder
- Improved NSCv3 full sync

---

(version3300)=

**Version 3.3.2.0**

Release date: 27-03-2025

**How to upgrade**

* [Android Studio version called "Meerkat"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) or above is required to build this version. If you already built a 3.3.x version, you need to upgrade Android Studio again.

(version-enforcement)=

**Starting this version, notification and version enforcement has been simplified and softened and works the following way:**

*  No expiration when device is offline (if no connection to the internet). It means no 60 and 90 days grace periods anymore.
*  After expiration LGS mode is enforced
*  You'll receive warning/notifications less often:
   - 28+ days remaining: every 7 days
   - 27-14 days remaining: every 3 days
   - then once a day
   - Notification will be generated after noon to not bother you during nights
* There are only 2 kinds of notification
   - New version available (has no effect on AAPS)
   - Application is expiring on some date in the future (still no effect on AAPS) / has expired (AAPS will turn into LGS mode)

**News**

* SMS RESTART command @MilosKozak
* Watch Profile switch parameters @olorinmaia
* Dark mode AAPS V2 watchface @olorinmaia
* G7 data exchange improvements @olorinmaia
* Widget configuration @MilosKozak
* Radiobuttons UI improvements @olorinmaia
* Automation: position choosing from map @MilosKozak
* Version visible on main screens @MilosKozak
* Compilation with existing git system is enforced (no zip downloads)
* Show version on main screen @MilosKozak
* Tidepool upload improvements @ConstantinMatheis

**Bug fixes**

* Dash unbonding fix @Andreas
* Garmin fixes @robertbuessow @suside
* Fix of IOB displaying in dialogs @olorinmaia
* Objectives spelling and validation improvements @MilosKozak
* Fixed rendering of emulated TBRs @MilosKozak
* Fixed bypassing security @tdrkDev

---

**Version 3.3.1.3**

Release date: 21-01-2025

**Bug fixes**

* Dash: bonding is optional (default off) @MilosKozak
* Equil: fixed bolus 10+U, alarm improvements @EquilHack
* Garmin: watch improvements @swissalpine
* Watch improvements @olorinmaia
* Control loop status from watch @tdrkDev
* Stability improvements

*  **New [setup of Authenticator](#sms-commands-authenticator-setup) may be needed.**

---

**Version 3.3.1.2**

Release date: 15-01-2025

**How to upgrade**

* [Android Studio version called "Ladybug Feature Drop"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) or above is required to build this version. **This is not the same as plain "Ladybug".** If you already built a 3.3.x version, you need to upgrade Android Studio again.

**Bug fixes**

* Dash: use bonding on Android 15+
* Restored Dexcom button on Overview
* Equil: allowed remove non working pump
* Warn when DynISF Adjustment Factor is zero
* NSCv3: resolve websocket communication on phones with slightly different time
* SMS Commands: fix OneTimePassword. **New [setup of Authenticator](#sms-commands-authenticator-setup) may be needed.**
* Fix issue where some preferences could not be edited anymore.
* Fix reset of master password with virtual pump.
* Fixed import of large settings backup files.

---

**Version 3.3.1.0**

Release date: 06-01-2025

**UI changes**

* [Added colors to differentiate between AAPSClient and AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Improved Users actions layout and icons

**Other functionalities**

* New automation trigger : [steps count](#screen-heart-rate-steps) @Roman Rihter
* Allow to receive everything on NSCv3 full sync (including data previously not synced such as TBR) @MilosKozak
* NSClient v3 : make Announcement work (_i.e._ from AAPSClient to AAPS) @MilosKozak

**Technical changes & bug fixes**

* Fix Insight crash @philoul
* Fix creation of extra-numerous deviceStatus entries in Nightscout @MilosKozak
* Fix carbs absorption @MilosKozak
* Fixed color of RadioButtons & CheckBoxes @MilosKozak
* Fixed bug in DynISF percentage migration @MilosKozak
* Resolved misplaced DynISF notification @MilosKozak
* Fixed bug in watchfaces @philoul

---

**Version 3.3.0.0**

Release date: 29-12-2024

**Main features**

* **[Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md)** feature is no more a dedicated plugin, but is now included as an option of [OpenAPS SMB](#Config-Builder-aps) plugin, along with some changes in its behavior: 
  * **Profile Switch** and **Profile Percentage** is now taken into account for **Dynamic ISF** in respect of dynamic sensitivity strengthness
  * The average **ISF** of the last 24h is calculated and this value is used for bolus wizard and **COB** calculation. **Profile ISF** value is not used at all (except fallback when history data is not available)
  * DynamicISF documentation page has been rewritten. Please read the important section [Things to consider when activating Dynamic ISF](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [Enable “SMB always” and “SMB after carbs”](#Open-APS-features-enable-smb-always) for FreeStyle Libre 2 and Libre 3 users
  * Note : Requires latest version of xDrip+ or Juggluco.
* New **Automation** triggers
* Unattended settings exports

**How to upgrade**

* Before upgrading: 
  * **<span style="color:red">This version requires Google Android 11.0 or above</span>**. Check your phone version before attempting to update.
  * If you use the “old” Combo driver with ruffy device, migrate to the [native Combo driver](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) before update
  * You will lose your [additional graphs](#AapsScreens-section-g-additional-graphs) on the HomeScreen during upgrade: make a manual note of your current configuration if needed, so that you can recreate them after upgrade.
  * The [Bluetooth connectivity issues some people encounter on Android 15](../Getting-Started/Phones.md) are **NOT** solved by this release (this is an Android issue, not **AAPS**). A fix is available in 3.3.1.2.
  * The BYODA button on the homescreen is no longer available due to Android limitations. This is fixed in 3.3.1.2.
* Update instructions: follow the [Update to a new version](../Maintenance/UpdateToNewVersion.md) guide.
  * [Android Studio version called "Ladybug"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) or above is required to build this version. If you already have an older version of Android Studio installed, you may need to <span style="color:red">configure the JVM version to 21</span>. See [Troubleshooting Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Tip - if you do not want to lose your **AAPS** history ALWAYS do an UPDATE and NOT an UNINSTALL/INSTALL. As a precaution, back up your current **AAPS** settings and old APK to revert to an old version should anything go wrong. 
* After upgrading:
  * Set the new [“AAPS directory” setting](#preferences-maintenance-logdirectory), in the Maintenance tab.

**Detailed changes**

**CGMs and Pumps**

* [Enable “SMB always” and “SMB after carbs”](#Open-APS-features-enable-smb-always) for FreeStyle Libre 2 and Libre 3 users @MilosKozak
* [Medtrum driver](../CompatiblePumps/MedtrumNano.md) improvements @jbr77rr
  * Communication improvements, including new setting to workaround problems on some smartphones
  * Show reservoir level at start of activation
  * Fix bug where activation returns to start and user cannot finish the activation
  * Feedback for sync status and other clarifications
* New supported pump : [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* New supported CGMs : [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer and [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Insight driver rewritten to kotlin @Philoul
* Removed old ruffy dependent Combo driver

**UI changes**

* [Simple mode](#preferences-simple-mode) activated by default on fresh install @MilosKozak
* New [QuickWizard](#Preferences-quick-wizard) options @radicalb
  * The QuickWizard now uses the same logic for bolus calculation and display as the calculator. You can now use the “carb time” field in QuickWizard to pre-bolus.
* New [graph scale menu](#aaps-screens-main-graph); [additional graphs menu](#AapsScreens-activate-optional-information) UI improvements @Philoul
* [ConfigBuilder layout improvement](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * Sections are now collapsed by default. Use arrow to expand.
* Variable sensitivity visible in AAPSClient
* BolusWizard UI improvements @kenzo44
* Fix text display in pump tabs when using light theme @jbr77rr

**Other functionalities**

* [Unattended settings exports](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* New [Automation trigger](#automations-automation-triggers) @vanelsberg
  * Pod Activation (patch pump only)
* New [Automation triggers](#automations-automation-triggers) @jbr77rr
  * Cannula age, Insulin age, Battery age, Sensor age, Reservoir level, Pump battery level
* Allowing negative carbs entry @MilosKozak
* New Parameter [“AAPS directory”](#preferences-maintenance-settings) to choose a storage directory different from the default one.
* Allow for [insulin records when pump suspended](#aaps-screens-buttons-insulin) @jbr77rr
* Updated [Objective 2](#objectives-objective2) @MilosKozak
  * Check that master password is set and known
* Random carbs in test mode @MilosKozak
* Fixed bug in TDD calculation @MilosKozak
* SMS Commands : allow to [**not** send SMS for profile change](#sms-commands-too-many-messages) coming from NS @MilosKozak

**Smartwatches**

* wear and watchfaces improvement @Philoul @MilosKozak @olorinmaia
* Watch tiles from Automation actions @Philoul
* Combined watchfaces from AAPS, AAPSClient and AAPSClient2 to monitor more patients @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Technical changes**

* [log files location change](#Accessing-logfiles-accessing-logfiles)
* new internal modules structure @MilosKozak
* split persistence layer from main code @MilosKozak
* build files rewritten to kts @MilosKozak
* algorithms rewritten to kotlin for better performance @MilosKozak
* tons of new unit tests @MilosKozak and others
* more code converted to kotlin @MilosKozak
* new preferences management, xml \-\> kotlin @MilosKozak
* new CI configuration, run CI on own servers @MilosKozak
* libraries updated to latest version, toml @MilosKozak
* migration to kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [Version 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Release date: 27-02-2024

This version is the last one supporting Android 10. If you cannot upgrade to Android 11, [update AAPS to 3.2.0.4](#update-aaps-3204).

**Changes**

- xDrip G7 support
- Medtrum fixes
- Automation icon fix
- Passing objective 1 fix

---

(version3200)=

**Version 3.2.0.0 dedicated to @Philoul**

Release date: 23-10-2023

**Important hints**

- NS 15 is required
- While using websockets in NS v3 plugin treatments entered through NS UI (plus button) and other applications using v1 API are not sent to AAPS. This will be fixed in future release of NS. Always use the same client (v1 or v3) in AAPS and AAPSClient until NS fully switch to v3 internally. The same is valid for AAPS and AAPSClient itself.
- Websockets in v3 plugin work in a similar manner as v1 plugin. Without websockets enabled AAPS schedules regularly downloads from NS which should lead to lower power consumption because NS is not permanently connected. On the opposite side it means delays in exchanging data. Please read [here](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) the important comments from the dev team before you use it!
- If you are using xdrip as cgm source you must select it again after update due to internal changes
- Tidepool can be used as a replacement of NS to pass first objective
- If you send to xDrip+ you must configure xDrip synchronization plugin. In order to receive BGs from AAPS in xDrip, “xDrip+ Sync Follower” must be selected as source
- If you want to switch to ComboV2 driver, Ruffy must be uninstalled and pump paired again to AAPS
- In order to use DynISF plugin you have to start Objective 11 (all previous must be in finished state to allow start of 11)

**Changes**

- EOPatch2 / GlucomenDay pump driver @jungsomyeonggithub @MilosKozak
- ComboV2 pump driver (no need of Ruffy) @dv1
- Medtrum Nano driver @jbr7rr
- Korean DanaI support @MilosKozak
- Glunovo CGM support @christinadamianou
- G7 support @MilosKozak @rICTx-T1D @khskekec
- NSClient v3 plugin @MilosKozak
- Tidepool support @MilosKozak
- Smoothing plugin @MilosKozak, @justmara, Exponential smoothing @nichi (Tsunami), Average smoothing @jbr7rr
- DynamicISF plugin @Chris Wilson, @tim2000s
- Garmin watchface & HeartRate support @buessow
- New logo @thiagomsoares
- New watchface @Philoul
- fixed tons of issues from 3.1 version
- allow add notes on more places @Sergey Zorchenko
- UI fixes @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- new SMS commands LOOP LGS/CLOSED @pzadroga
- wear translations @Andries-Smit
- xdrip communication moved to separate module @MilosKozak
- internal changes: updated libs versions, rx3 migration, new modules structure @MilosKozak
- Diaconn driver fixes @miyeongkim
- more database maintenance options @MilosKozak
- AAPSClient provides info if main phone is plugged in electricity @MilosKozak
- Change in BolusWizard. If CGM is not available percentage is ignored (ie 100% is used)
- migration to kts build system @MilosKozak
- improved CI integration @MilosKozak @buessow
- tests cleanup @ryanhaining @MilosKozak
- new 110k+ lines of code, changed 240k lines, 6884 changed files

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**Important comments on using v3 versus v1 API for Nightscout with AAPS**

v1 is the old protocol used for exchanging data between NS web site and NS server. It has many limitations
- v1 sends only 2 days of data
- v1 sends all 2 days of data on every reconnection
- using websockets is mandatory = permanent connection, more battery consumption
- during frequent disconnects to NS connection is paused for 15 minutes to prevent high data usage

v3 is new protocol. More safe and efficient
- while using tokens you can better define access rights
- protocol is more efficient on both sides (AAPS & NS)
- It can read up to 3 months of data from NS
- you can choose to use or to not use websockets on every device (using means faster updates, not using means lower power consumption, but slower updates ie. minutes)
- NSClient is not paused on disconnections

LIMITATIONS
- NS 15 must be used with AAPS 3.2
- v3 doesn't see updates done by v1 protocol (probably it will be resolved in some future version of NS)
- in the opposite direction, because of the old ineffective method of tracking changes, v1 sees changes done by v3
- remember NS still uses v1 internally so far thus is not possible to enter data through NS web UI if you are using v3. You must use AAPSClient or SMS if you want to enter data remotely

RECOMMENDED SETTING
- because of all above you should choose only one method and use it on all devices (remember all other uploaders at time of writing this are using v1). If you decide to go to v3, select v3 in AAPS and all AAPSClients
- v3 is preferred because of efficiency
- using websockets or not using with v3 depends on your preference
- it is HIGHLY recommended to let AAPS gather all data and then upload it to NS as a single uploader. All other devices/applications should only read from NS. By doing it you'll prevent conflicts and sync errors. This is valid for getting BG data to NS using Dexcom Share connector etc. too

---

(version3100)=

**Version 3.1.0**

Release date: 19-07-2022

[Release notes](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Version 3.0.0**

Release date: 31-01-2022

[Release notes](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Version 2.8.2.1

Release date: 05-10-2021

This version is the last one supporting Android 8. [Release notes](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Version 2.8.2**

Release date: 23-01-2021

[Release notes](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**Version 2.8.1.1**

Release date: 12-01-2021

[Release notes](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Version 2.8.0**

Release date: 01-01-2021

[Release notes](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Version 2.7.0**

Release date: 24-09-2020

[Release notes](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Version 2.6.1.4**

Release date: 04-05-2020

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Version 2.6.1.3**

Release date: 03-05-2020

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Version 2.6.1.2**

Release date: 19-04-2020

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Version 2.6.1.1**

Release date: 06-04-2020

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Version 2.6.1**

Release date: 21-03-2020

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Version 2.6.0**

Release date: 29-02-2020

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Version 2.5.1**

Release date: 31-10-2019

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Version 2.5.0**

Release date: 26-10-2019

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Version 2.3**

Release date: 25-04-2019

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Version 2.2.2**

Release date: 07-04-2019

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Version 2.2**

Release date: 29-03-2019

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Version 2.1**

Release date: 03-03-2019

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Version 2.0**

Release date: 03-11-2018

[Release notes](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Version 1.0**

```{admonition} First version of **AAPS**
:class: note

The first test version started in 2015 and the first release was in 2016.

The exact chronology of these releases is not available at the moment but as this question has been asked several times we document it here.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
