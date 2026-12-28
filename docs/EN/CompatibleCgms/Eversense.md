# Eversense

There are five different methods to access the readings from Eversense:

- Direct connection (built into **AAPS**, from **AAPS** 4.1)
- ESEL companion mode
- ESEL patched mode
- xDrip companion app
- Notification Reader (built into **AAPS**)

(eversense-which-way)=

## Which method to choose

The main question is which app holds the Bluetooth connection to your transmitter. Only one app can be connected to the transmitter at a time.

- With the **direct connection**, **AAPS** itself connects to the transmitter. The official Eversense app must be stopped. You calibrate in **AAPS**, and **AAPS** raises the transmitter alerts on your phone.
- With all other methods, the official (or patched) Eversense app stays connected to the transmitter, and **AAPS** receives the readings from that app.

| Method | Official Eversense app | Missed readings are filled in | Where you calibrate |
| --- | --- | --- | --- |
| [Direct connection](#eversense-direct-connection) | Stopped. Needed only to set up a new sensor or transmitter | Eversense 365: yes. Eversense E3: no | **AAPS** |
| [ESEL companion mode](#eversense-esel-companion-mode) | Running | Yes, with an Eversense account and internet | Eversense app |
| [ESEL patched mode](#eversense-esel-patched-app) | Replaced by the patched app | Yes, also offline | Patched Eversense app |
| [xDrip](#eversense-xdrip) | Running | No | Eversense app |
| [Notification Reader](#eversense-notification-reader) | Running | No | Eversense app |

Only the direct connection is a [trusted BG data source](#GettingStarted-TrustedBGSource): with it, SMBs can be allowed all the time. With the other methods, Eversense readings are not a trusted data source.

(eversense-direct-connection)=

## Direct connection

{added}`4.1`

From **AAPS** 4.1, **AAPS** can connect to the Eversense transmitter over Bluetooth, without any other app in between. The **BG** source is called **Eversense**.

```{warning}
The direct connection is new in **AAPS** 4.1. It has not been tested with every transmitter and every firmware version. During the first days, compare the readings in **AAPS** with finger-stick measurements, and check that readings arrive every 5 minutes, also when the phone screen is off.
```

(eversense-direct-requirements)=

### What you need

- An **Eversense E3** or an **Eversense 365** transmitter. These are the only models the pairing offers, each as a USA version and a version for other countries.
- A sensor that is already set up with the transmitter in the official Eversense app. **AAPS** does not do the first setup of a sensor or a transmitter.
- For an Eversense 365: your Eversense account (username and password) and an internet connection for the first connection. The transmitter registers with the Eversense server once.
- For an Eversense E3: an Eversense account is optional. Without an account, the readings are not uploaded to the Eversense cloud.

```{admonition} The official Eversense app must be stopped
:class: warning
Two apps cannot use the same transmitter. Before you pair, force stop the official Eversense app (Android settings → Apps → Eversense → Force stop). As long as **AAPS** is connected to the transmitter, do not use the official app.
```

(eversense-direct-setup)=

### Set up the direct connection

1. Set up the sensor and the transmitter in the official Eversense app, if this is not done yet. Then force stop the official app.
2. In **AAPS**, open [**Configuration → BG Source**](#Config-Builder-bg-source). Under **AAPS connects to the sensor**, select **Eversense**.
3. On the main screen, open the **Manage** sheet and tap **CGM**. The Eversense screen opens on **Status & Connection**. Its banner shows **No transmitter paired.**
4. Tap **Pair transmitter** and follow the steps below.

(eversense-direct-pairing)=

### Pair the transmitter

1. **Before you start**: check the points on the screen.
   - The official app is force stopped.
   - Put the transmitter in pairing mode: press its button three times, until the light blinks. **AAPS** finds the transmitter only in pairing mode.
   - Keep the phone near the transmitter, with Bluetooth on.
2. **Eversense account**: under **Which Eversense do you use?**, select your model: **Eversense E3 (USA)**, **Eversense E3 (other countries)**, **Eversense 365 (USA)** or **Eversense 365 (other countries)**. Enter **Username** and **Password** and tap **Sign in**. **AAPS** checks the login with the Eversense server at once.
   - With an Eversense E3 you can tap **Continue without signing in** instead.
   - If you have no account yet, create one in the Eversense app or on the page linked on this screen.
3. **Select Eversense transmitter**: **AAPS** scans for 10 seconds. Tap your transmitter in the list. The number in its name helps if several transmitters are nearby. If nothing is found, check the pairing mode and Bluetooth, and scan again.
4. **AAPS** connects to the transmitter. An Eversense 365 registers with Eversense online the first time; this can take a minute.
5. When you see **Paired with … Readings follow.**, tap **Finish**.

The banner on **Status & Connection** now shows **Connected**. The first reading follows with the next measurement of the transmitter.

If the pairing fails:

| Message | What to do |
| --- | --- |
| **Eversense did not accept this username or password. Check them, and that the right Eversense is chosen.** | Check the username, the password and the model (E3 or 365, USA or other countries). |
| **Cannot reach Eversense. Check the internet connection.** | Check the internet connection of the phone. |
| **Eversense answered with an error. Try again later.** | Wait and try again. |
| **The transmitter did not answer. Keep it near the phone, check that the official app is force stopped, and try again.** | Force stop the official app, keep the phone near the transmitter and try again. |
| **Cannot connect. Eversense must be the active BG source, and Bluetooth must be on.** | Select **Eversense** as **BG** source and switch Bluetooth on. |

Your Eversense login is not included when you export the **AAPS** settings. After you import the settings on a new phone, pair the transmitter again.

(eversense-direct-attention)=

### When the connection needs your attention

When the transmitter is not paired or the login does not work, a **BG** source button with an exclamation mark appears in the bottom bar of the main screen ("CGM not paired" or "CGM sign-in failed"). Tap it to open the Eversense screen. The banner on top of **Status & Connection** tells you what to do:

| Banner | Meaning | What to do |
| --- | --- | --- |
| **No transmitter paired.** | **AAPS** knows no transmitter. | Tap **Pair transmitter**. |
| **No transmitter paired. Before you pair … again on this phone, forget it in the phone's Bluetooth settings.** | The phone still remembers the transmitter after **Unpair**. | Remove the transmitter in the Bluetooth settings of the phone, then pair again. |
| **Sign-in required. Open Eversense account to sign in.** | A transmitter is known, but no login is stored. An Eversense 365 cannot connect without it. | Tap the **Eversense account** row and sign in. |
| **Eversense refused the stored login. Open the Eversense account row to sign in again.** | The Eversense server did not accept the stored username or password, for example after you changed the password. | Tap the **Eversense account** row and sign in again. |
| **Not connected** | A transmitter is paired, but there is no Bluetooth connection now. **AAPS** tries again on its own. | Keep the phone near the transmitter. Check that Bluetooth is on and that the official app is not running. |

The **Eversense account** row lets you add or change the login at any time, without pairing again. Select the **Region** of your account (**USA** or **Other countries**), enter **Username** and **Password** and tap **Sign in**.

(eversense-direct-status)=

### The Eversense screen

Open it with **Manage → CGM**. It has two parts: **Status & Connection** and **Glucose**.

**Status & Connection** shows, under the banner:

| Row | What it shows |
| --- | --- |
| **Transmitter**, **Sensor** | The serial numbers. A dash means that the number is not available. For an Eversense E3 the transmitter number is always a dash. |
| **Last sync** | When **AAPS** last read the status from the transmitter. |
| **Battery** | The battery level of the transmitter. |
| **Placement signal** | How well the transmitter reads the sensor, in words and in percent, for example **Good (63 %)**. |
| **Sensor inserted**, **Sensor ends** | The insertion date, and the end of the sensor life that **AAPS** calculates from it: 180 days for an Eversense E3, 365 days for an Eversense 365. |
| **Calibration phase** | The phase the transmitter reports, for example **Warm-up**, **Initialization**, **Daily calibration** or **Weekly calibration**. |
| **Last calibration**, **Next calibration** | The times the transmitter reports. |
| **Firmware** | The firmware version of the transmitter. |
| **Alarm** | Eversense 365 only: an alarm that is active on the transmitter now. The row disappears when the transmitter no longer reports the alarm. |
| **Eversense account** | The username you are signed in with. Tap to sign in or to change the login. |
| **Transmitter alarms (vibration)** | The low and high glucose limits stored on the transmitter. Tap to change them (see [below](#eversense-direct-transmitter-alarms)). |
| **Last cloud upload** | The last successful upload to the Eversense cloud, and any problem with the upload. |
| **Documentation** | Opens the description of the plugin in the browser. |

The buttons at the bottom:

- **Sync now**: reads the status and the glucose from the transmitter again. It works only while the transmitter is connected.
- **Transmitter Placement**: opens the placement guide.
- **Calibrate transmitter**: opens the calibration form.
- **Unpair** (or **Pair transmitter** when no transmitter is paired).

**Glucose** lists the readings stored in **AAPS**, with their source.

An Eversense 365 keeps a history: after a connection loss, **AAPS** reads the missed readings from the transmitter. For an Eversense E3, **AAPS** reads only the current value. Readings missed while the E3 was not connected stay missing.

(eversense-direct-calibration)=

### Calibrate from AAPS

With the direct connection you calibrate in **AAPS**. The value goes to the transmitter, as from the official app. Follow the calibration rules of your Eversense system (when to calibrate, how to measure).

1. Measure your blood glucose with a finger stick.
2. On **Status & Connection**, tap **Calibrate transmitter**.
3. Enter the finger-stick value. The field starts empty on purpose. The transmitter accepts values from 40 to 400 mg/dL (2.2 to 22.2 mmol/L); the form offers only this range.
4. Confirm.

If the transmitter is not connected at that moment, the confirmation says **The transmitter is not connected now. AAPS connects it first, which can take up to 30 seconds.**

After the transmitter has received the calibration:

- The main screen shows **Calibration in progress** with a countdown of 15 minutes. It only tells you that a calibration was sent.
- The value is also stored as a **BG** check. You see it on the graph and in the treatments, and it is uploaded to Nightscout.

An Eversense E3 reports whether it can take a calibration now. If it cannot, **AAPS** tells you why before you confirm:

| Message | Meaning |
| --- | --- |
| **Calibration not possible now: glucose is changing too fast. Try again when it is stable.** | Wait until your glucose is stable. |
| **Calibration not possible now: the last calibration was too recent.** | Wait and try again later. |
| **Calibration not possible now: the transmitter does not have enough sensor data yet.** | Keep the transmitter over the sensor and try again later. |
| **Calibration not possible: no working sensor is linked to the transmitter.** | The sensor has ended or is not linked. Check the sensor in the official app. |
| **Calibration not possible now: the transmitter cannot take one in its present state.** | Check the transmitter alerts and the placement. |

For both models, **Failed to submit calibration. Make sure the transmitter is connected and ready.** means that the transmitter did not take the value. Nothing was stored. Check the connection and try again.

(eversense-direct-placement)=

### Check the transmitter placement

Tap **Transmitter Placement** on **Status & Connection** to open the **Transmitter Placement Guide**. It shows the live signal between transmitter and sensor, with five bars, a percentage and the time of the last update. Move the transmitter slowly over the sensor and watch the signal:

| Signal | Advice shown |
| --- | --- |
| **Excellent** | Great placement! Keep the transmitter in this position. |
| **Good** | Good placement. Signal is strong. |
| **Fair** | Signal is acceptable. Try moving the transmitter slightly for a better reading. |
| **Weak** | Weak signal. Reposition the transmitter closer to the sensor. |
| **Poor** | Poor signal. Make sure the transmitter is placed directly over the sensor site. |

When the transmitter gets no signal from the sensor three times in a row, **AAPS** raises the alert **Eversense transmitter not detecting — check placement**. It ends when the signal is back.

(eversense-direct-alerts)=

### Alerts from the transmitter

With the direct connection the official app is not there to warn you. **AAPS** takes this over and raises the alerts of the transmitter on the phone. They are sorted by what they mean for the loop:

| What it means | Examples | How **AAPS** alerts |
| --- | --- | --- |
| No reading now, or a reading that cannot be trusted | **Transmitter error**, **High sensor temperature**, **Low sensor temperature**, **No sensor detected**, **Sensor replacement**, **Calibration expired**, **Battery empty**, **Invalid transmitter time**, **Calibrate again**, **New calibration needed**, **Glucose suspended**, transmitter not placed | Critical alert. It cannot be set to silent or switched off. |
| The same will happen soon if you do nothing | **Low battery**, **Calibration past due**, calibration due | Warning. It cannot be set to silent or switched off. |
| No effect on the loop now, but you have to act | Transmitter near the end of its life, **Vibration motor**, sensor ends in 1 to 10 days | Warning |
| Information | Sensor ends in 11 to 60 days, calibration phase, battery status | Information card |

Some alerts have fixed rules:

- **Battery**: **Eversense transmitter battery low: … % — please charge your transmitter.** comes at 10 % or less, once per discharge. It can come again after the battery was above 20 %.
- **Calibration**: **Eversense calibration is due — open AAPS to calibrate your sensor.** comes once per calibration day.
- **End of the sensor**: one notice when 60 days or less are left, one when 30 days or less are left, and one every day during the last 10 days. These notices come after noon.
- **Firmware**: **Eversense firmware: … — open the official Eversense app to check for updates** is shown once per firmware version. It is information only.

```{admonition} Glucose alarms of the transmitter
:class: note
The transmitter still vibrates on your body at its own low and high glucose limits. **AAPS** does not ring on the phone for these transmitter alarms (low, high, out of range, predicted, falling or rising fast). The phone uses the glucose alarms of **AAPS**, which are calculated from the readings. On **Status & Connection**, such an alarm of an Eversense 365 is shown as **(transmitter only)**.
```

(eversense-direct-transmitter-alarms)=

### Change the vibration limits of the transmitter

The row **Transmitter alarms (vibration)** shows the limits stored on the transmitter, for example **Low 70 · High 180**, or **(off)** behind the high limit when the high alarm is switched off.

1. While the transmitter is connected, tap the row.
2. Change **Low glucose warning threshold** or **High glucose warning threshold**. The values are in mg/dL. The range under each field shows which values the transmitter accepts.
3. Switch **High glucose alarm on the transmitter** on or off.
4. Tap **Save**. **AAPS** reads the values back from the transmitter. **The transmitter confirmed the alarm settings.** means that they are stored. After **Could not confirm all changes. Recheck the values shown.**, check the values on the screen and save again if needed.

These limits control only the transmitter vibration. The phone uses the **AAPS** glucose alarm settings.

(eversense-direct-cloud)=

### Upload to the Eversense cloud

**AAPS** can upload the readings to your Eversense account (Eversense DMS), as the official app does. You need to be signed in.

- Open the Eversense screen and tap the gear icon. **Enable cloud upload** switches the upload on or off. It is on by default.
- **AAPS** uploads once an hour when the phone is online. **Sync now** in these settings uploads the pending data at once. An Eversense 365 must also be connected by Bluetooth.
- The first upload after signing in starts with at most the last 24 hours.
- **Last cloud upload** on **Status & Connection** shows the result: a time, **Cloud upload disabled**, **Phone offline**, **Not connected**, **Upload not confirmed** or **Not signed in: readings are not uploaded to the Eversense cloud.**

A failed upload never loses a reading in **AAPS**: readings are stored in **AAPS** first.

(eversense-direct-unpair)=

### Replace the transmitter, or go back to the official app

1. On **Status & Connection**, tap **Unpair** and confirm. **AAPS** forgets the transmitter, ends its alerts and removes the Bluetooth bond of the phone. The Eversense login stays stored.
2. If the banner asks you to forget the transmitter in the phone's Bluetooth settings, do this before you pair the same transmitter again.
3. Use the official Eversense app for what **AAPS** cannot do: the setup of a new sensor or of a new transmitter.
4. To continue with **AAPS**, force stop the official app again and tap **Pair transmitter**. The pairing can reuse the stored login.

## ESEL

Get and install the [ESEL app](https://github.com/BernhardRo/Esel/tree/master/apk), following these [instructions](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel).

- In ESEL, open the three dots menu (⋮) at the top right and select **Settings** (also available from the ☰ menu). In the settings:
  - Enable "Send to AAPS and xDrip"
  - **Disable** "Send to Nightscout"
  - As the BG data from Eversense can be noisy, it is recommended to enable "Smooth Data" in ESEL.

![ESEL Broadcast](../images/ESEL.png)

(eversense-esel-companion-mode)=

### Companion Mode

Reads the data from the Eversense app notifications (works with the standard Eversense App, available since ESEL version 3.0.1).

1. Use the official Eversense App from the Google Play Store
   - Optional, but required for backfilling: Login to your Eversense account
   - In Sync, enable Auto synchronization
2. Configuration of ESEL:
   - Disable the setting "Get data from patched Eversense App"
   - For backfilling: Enable "Fill missing data from eversensedms.com"
   - Provide as Email address and password your Eversense login data
3. Set "MM640g" as BG source in [**Configuration → BG Source**](#Config-Builder-bg-source).

(eversense-esel-patched-app)=

### Patched Eversense App

 Requires a patched version of the Eversense App (works completely offline, including backfilling).

1. Uninstall the Eversense App (Warning: your local historical data (older than 1 week) will be lost!)

2. Install the [patched Eversense app](https://cr4ck3d3v3r53n53.club) and use it as described by the vendor

   - Start the Eversense App, login, connect to your transmitter and use it just like the normal app.

3. Configuration of ESEL:

   - Enable the setting "Get data from patched Eversense App"

   

![ESEL Broadcast](../images/ESELpatch.png)

If you run ESEL with a fresh installation of Eversense for the first time, it can take up to 15min until your first values appear in xDrip!

4. Set "MM640g" as BG source in [**Configuration → BG Source**](#Config-Builder-bg-source).

(eversense-xdrip)=

## xDrip

xDrip can read notifications from the vendor app, like ESEL does. No backfilling available.

- Download and install xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip)
- As data source in xDrip “Companion App” must be selected.
- Select xDrip in [**Configuration → BG Source**](#Config-Builder-bg-source).
- Adjust the xDrip settings according to the explanations on the xDrip settings page [xDrip settings](../CompatibleCgms/xDrip.md).
- Enable [Exponential Smoothing](../CompatibleCgms/SmoothingBloodGlucoseData.md) in AAPS.

(eversense-notification-reader)=

## Notification Reader

{added}`4.0`

**AAPS** can read the glucose values directly from the notifications posted by the official Eversense app, without any other app in between. No backfilling available.

This works with the **Eversense 365** app, both the US version and the version for other countries.

- Select **Notification Reader** in [**Configuration → BG Source**](#Config-Builder-bg-source) and grant **AAPS** access to notifications when asked.
- Make sure the Eversense app shows the current glucose value in its notification.

```{warning}
BG values reading frequency is not always 5 minutes and duplicates can occur.
```