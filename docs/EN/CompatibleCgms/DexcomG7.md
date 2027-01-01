# Dexcom G7, ONE+ and Stelo


##   Fundamental in advance

Noteworthy is the fact that the G7, ONE+ and Stelo systems, compared to the G6, do not smooth the values, neither in the app, nor in the reader. More details about this [here](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app).

```{admonition} Smoothing method 
Read [Smoothing method](../CompatibleCgms/SmoothingBloodGlucoseData.md) suggestions to use for Dexcom G7/ONE+/Stelo
```

(DexcomG7-choose)=

## Choose how AAPS gets the readings

There are several ways to bring the readings of a Dexcom G7, ONE+ or Stelo into **AAPS**. Choose one way first, then follow its section on this page. Only one app on the phone can connect to the sensor at a time, so the ways cannot be mixed for the same sensor.

| Way | Sensors | Which app connects to the sensor | [Trusted BG source](#GettingStarted-TrustedBGSource) |
| --- | --- | --- | --- |
| [**AAPS** connects to the sensor](#DexcomG7-direct) (from **AAPS** 4.1) | G7, ONE+ | **AAPS** | Yes |
| [xDrip](#DexcomG7-xdrip-direct) | G7, ONE+, Stelo | xDrip | Yes |
| [Build Your Own Dexcom App](#DexcomG7-byoda) | G7 | BYODA | Yes |
| [Juggluco](#DexcomG7-juggluco) | G7, ONE+ | Juggluco | Yes |
| [xDrip Companion App](#DexcomG7-xdrip-companion-app) | G7, ONE+, Stelo | Dexcom app | No |
| [Notification Reader](#DexcomG7-notification-reader) | G7, ONE+, Stelo | Dexcom app | Yes |

If you want to keep the Dexcom app connected to the sensor, choose the xDrip Companion App or the Notification Reader. With all other ways, the Dexcom app must not use the sensor.

(DexcomG7-direct)=

## AAPS connects to the sensor (G7 and ONE+)

{added}`4.1`

From **AAPS** 4.1, **AAPS** can connect to a Dexcom G7 or ONE+ sensor itself, over Bluetooth. No other app is needed. The readings are a [trusted BG data source](#GettingStarted-TrustedBGSource), with the trend arrow of the sensor, and readings missed while the phone was out of range are read again from the sensor (backfill).

```{admonition} AAPS is then the only app that warns you
:class: warning
With this way, the Dexcom app does not run with the sensor, so it cannot warn you. All glucose alarms and all sensor alerts come from **AAPS**. Check your alert settings in **AAPS** before you start.
```

(DexcomG7-direct-requirements)=

### What you need

- A Dexcom G7 or Dexcom ONE+ sensor. **AAPS** cannot tell a G7 from a ONE+: both use the same BG source, **Dexcom G7 / ONE+**.
- The Dexcom Stelo is **not** accepted. It gives a reading every 15 minutes, not every 5, and it is not made for insulin dosing. **AAPS** does not show a Stelo in the sensor list. For a Stelo, use one of the other ways on this page.
- The applicator of the sensor. It carries a small square code and a 4-digit code. Keep it until the sensor is connected.
- The pairing certificates, once on each phone: see [Pairing certificates](#DexcomG7-direct-certificates).
- No other app that uses the sensor: see [Other apps on the phone](#DexcomG7-direct-other-apps).

(DexcomG7-direct-other-apps)=

### Other apps on the phone

A sensor talks to one phone app at a time. If the Dexcom app, xDrip+ or Juggluco uses the sensor, the sensor may refuse **AAPS**.

- Before you start, close these apps or turn off their connection to the sensor. The start screen in **AAPS** lists the apps it finds on the phone under **Other sensor apps on this phone**.
- **AAPS** can join a sensor that is already running. It does not end the sensor session.
- It is not certain that the Dexcom app can use the sensor again afterwards.
- The xDrip Companion App and the Notification Reader need the Dexcom app connected to the sensor. Do not use them together with this way.

```{admonition} A sensor locks itself after several refusals
:class: warning
A sensor that refuses the phone several times in a row locks itself for a while and then sends no readings to any app. To prevent this, **AAPS** waits 15 minutes after a refusal before it asks again, and stops after 3 refusals in a row. If this happens, check the 4-digit code, close the other apps that use the sensor, and start the sensor again.
```

(DexcomG7-direct-bg-source)=

### Select the BG source

- Open the menu (top left) and go to [**Configuration → BG Source**](#Config-Builder-bg-source).
- From **AAPS** 4.1 the BG sources are listed in three groups: **AAPS connects to the sensor**, **Through another app** and **For testing only**.
- In the group **AAPS connects to the sensor**, select **Dexcom G7 / ONE+**.
- Tap **Open plugin** to open the sensor screen. It has the tabs **Status** and **Readings**, and also **Pre-soak** while a second sensor is running.

(DexcomG7-direct-start)=

### Start a sensor

Apply the sensor as usual. Then, on the **Status** tab of the sensor screen, tap **Start new sensor**. **AAPS** guides you through these steps:

1. **Which sensor do you start?** Tap **Main sensor**. **AAPS** uses its readings for the loop. (**Pre-soak** is for a second sensor, see [Pre-soak sensor](#DexcomG7-direct-presoak).)
2. **Before you start**. **AAPS** checks what must be ready. **Next** is only available when all points are ready:
   - **Bluetooth permission**: tap **Allow Bluetooth**.
   - **Bluetooth**: tap **Turn on Bluetooth** if it is off.
   - **Pairing certificates**: tap **Scan the certificate code**, see [Pairing certificates](#DexcomG7-direct-certificates).
3. **Sensor code**. Tap **Scan the applicator code** and point the camera at the small square code on the applicator itself. The other codes on the box and its papers do not work here. You can also type the 4-digit code from the applicator.
4. **Find the sensor**. Keep the phone right next to the sensor.
   - If you scanned the applicator code, **AAPS** looks for this sensor by itself. This can take up to 5 minutes. You do not have to tap anything.
   - If you typed the code, tap the sensor you have just applied in the list. It can take up to 5 minutes until it is in the list. Sensor names start with `DX02` or `DXCM`. A sensor marked **in use by another phone** is connected to another phone or app.
5. **Check and connect**. Check the sensor name and the code, then tap **Connect as main sensor**. If another sensor was your main sensor, **AAPS** stops reading it now.
6. **AAPS** connects to the sensor. Keep the phone close to the sensor. **If the phone asks to pair, accept it.** This can take up to 5 minutes. You can tap **Continue in the background**: **AAPS** goes on connecting.

```{admonition} Each sensor has its own code
:class: note
Use the code of the new applicator, not the code of the sensor you used before. If the sensor does not accept the code, **AAPS** shows **Change code** so that you can enter it again.
```

(DexcomG7-direct-certificates)=

### Pairing certificates

A new sensor asks the app for pairing certificates before it accepts the phone. **AAPS** does not contain these certificates. You bring them into **AAPS** once on each phone, by scanning a QR code that holds them. Without them, a new sensor cannot be started.

- In the step **Before you start**, tap **Scan the certificate code** and point the camera at the QR code with the certificates.
- **AAPS** reads a settings QR code in the format that xDrip+ uses for its settings codes, and takes only the certificates from it. Nothing else in **AAPS** is changed.
- The codes on the sensor, its box and its papers do not work here.
- **AAPS** keeps the certificates in a private file. They are not part of the settings export, so you scan them again on a new phone.
- If the sensor status later says that the sensor asks for the pairing certificates, tap **Start new sensor**, scan them there, and connect the sensor again.

(DexcomG7-direct-warmup)=

### Warm-up

A new sensor warms up first. During the warm-up the loop gets no glucose value.

- The main screen shows a **Warm-up** row with the time left. It shows **Waiting** while the time is not known yet.
- The banner on the **Status** tab shows when the first reading is expected, for example *Warming up. First reading at about 21:28, in 12 min*.
- When the first usable reading arrives, **AAPS** raises the message **Warm-up done**.

A sensor that was already running (for example started with another app before) needs no new warm-up. **AAPS** takes the start time from the sensor itself, and writes the sensor change for you. The sensor age on the main screen follows the length the sensor reports.

(DexcomG7-direct-status)=

### Sensor status screen

The **Status** tab shows the sensor that feeds the loop:

- A banner with what the sensor does now, for example *Sensor OK, 6 days, 4 hours left. Next reading in about 3 min*, *No reading for 14 min* or *Grace period: the sensor stops in 5 hours. Change it now.*
- **Bluetooth connection**: **Closed between readings (normal)** is the usual state. The sensor opens the connection only for a short time about every 5 minutes.
- **Last reading**, **Sensor** (the name, and *G7 15-day sensor* for a sensor that runs 15 days), **Sensor state**, **Started**, **Sensor age**, **Ends** and **Grace period ends**, **Serial number**, **Pairing code** and **Status message**.
- Buttons: **Start new sensor**, **Try connecting again** (after a failed connection) and **Driver log**. The driver log lists what the connection did. Use **Share the log** when you ask for help.

Below these, **AAPS** shows cards when they apply: a broken phone link, **Direct to watch**, **Sensor calibration**, and **Sensor is near its end** in the last 12 hours of its usable time.

(DexcomG7-direct-alerts)=

### Sensor issues and alerts

- **Sensor issue**: the sensor is connected but sends no usable glucose value. The main screen shows a **Sensor issue** row at once, with the time since when (*Since 14:05*). The alert **Sensor issue** comes after 15 minutes. This often passes by itself. Check your glucose with a meter if you need to.
- **Sensor failed**: the sensor reports an error or stopped before its end. Replace the sensor.
- **Sensor ending soon**: comes 12 hours before the end of the usable time. Prepare a new sensor.
- **Sensor ended**: the usable time is over. Replace the sensor.
- **Phone link to the sensor is broken**: see [Repair the phone link](#DexcomG7-direct-repair).

The alerts **Sensor failed**, **Sensor ended**, **Sensor issue**, **Phone link to the sensor is broken** and **Sensor switch not complete** affect dosing: they cannot be set to silent or turned off in the alert settings.

Low and high glucose alarms, and the alarm for missing readings, are not part of this list: they come from the [glucose alarms of **AAPS**](#alerts-bg-alarms).

(DexcomG7-direct-presoak)=

### Pre-soak sensor (second sensor)

You can apply the next sensor some hours before the sensor in use ends. It warms up and settles on the body next to the main sensor. The loop does not use it until you switch to it. This is called a pre-soak sensor.

**Start it**

- A pre-soak sensor is only possible next to a main sensor. Start the main sensor first.
- Tap **Start new sensor** and choose **Pre-soak**. The steps are the same as for the main sensor. At the end, tap **Connect as pre-soak**.
- In the last 12 hours of the main sensor, the card **Sensor is near its end** offers the button **Start a pre-soak sensor**.
- One sensor cannot be the main sensor and the pre-soak sensor at the same time.

**Follow it**

- The sensor screen gets a **Pre-soak** tab. It shows the state of the second sensor: **Warming up**, then **Settling**, then **Ready to switch**, and the **Readings collected**.
- The main screen shows a **Pre-soak sensor** row: **Warming up**, then for example **Ready in 8 h**, then **Ready to switch**. The row also shows the last value of the pre-soak sensor with its time, for example *5.6 mmol/L at 14:05*. You can compare it with the glucose of the sensor in use. Before the first value, it shows the number of readings.
- While the status row is closed, it shows **Pre-soak** next to the sensor icon, and **Ready** when the sensor is ready.
- A paired **AAPSClient** shows the same row. The last value can be up to 15 minutes old there.
- The sensor is **Ready to switch** when it has been on the body for 12 hours and has sent 6 valid readings. **AAPS** then raises the message **Pre-soak sensor ready**.

**Switch to it**

- On the main screen, tap **Switch** in the **Pre-soak sensor** row and confirm. Or tap **Switch to this sensor** on the **Pre-soak** tab.
- From then on the loop uses the pre-soak sensor, and **AAPS** stops reading the sensor that was in use. **This cannot be undone.**
- You can switch before the 12 hours are over: tap **Switch** on the main screen, or **Switch to it now** on the **Pre-soak** tab. This is possible from the first valid reading after the warm-up, if that reading is recent. **AAPS** then asks **Switch before the sensor has settled?** and warns you: the readings can be less accurate in the first hours.
- If the sensor in use has failed or ended, you can switch at once, also while the pre-soak sensor still warms up. Its readings then go to the loop when they come. The alerts **Sensor failed** and **Sensor ended** then have a button **Switch to pre-soak sensor**.
- A paired **AAPSClient** with the **Caregiver** role (or **Admin**) has the same **Switch** button on its main screen. The master checks the sensor and writes the confirmation, so the rules and the warning are the same on every phone. See [Client roles](#client-master-control-roles).
- **Cancel pre-soak** makes **AAPS** forget the second sensor and the readings it has collected. To use this sensor later, start it again with its code.

**Automatic switch**

In the settings of the sensor screen (gear icon), **Switch to the pre-soak sensor automatically** is off by default. When it is on:

- **AAPS** switches by itself when the pre-soak sensor has been on the body for the number of hours set in **Hours before the automatic switch** (6 to 24 hours, 12 by default), if its recent readings are good.
- If the sensor in use fails or ends before that, the switch is made at once.
- **AAPS** raises the message **Switched to the pre-soak sensor**. The sensor in use is stopped, and the rest of its life is lost.
- You can still switch by hand before that.

If the alert **Sensor switch not complete** appears, the switch was made but a step after it failed. Open the **Status** tab, check which sensor is in use and bring it back in range.

(DexcomG7-direct-calibration)=

### Calibration

With this BG source, a calibration goes to the sensor itself, as with the Dexcom app. **AAPS** does not correct the readings in the app.

- Enter the finger prick value with **Calibration** in **Treatments**. The dialog says that the value goes to the sensor.
- **The sensor keeps the value, and it cannot be removed later. Make sure it is right.**
- The value is also stored as a BG check, so you see it on the graph.
- Only the sensor in use takes a calibration, not the pre-soak sensor.

**AAPS** sends a calibration only when all of this is true:

- The value is from 40 to 400 mg/dL (2.2 to 22.2 mmol/L).
- The finger prick is not more than one hour old.
- The sensor is not warming up and has not stopped.
- The sensor has sent a reading in the last 10 minutes, and this reading has a trend.
- Glucose is not changing faster than 2 mg/dL (0.1 mmol/L) per minute. Calibrate when your glucose is stable.

The value goes out the next time **AAPS** and the sensor talk, usually within a few minutes. The card **Sensor calibration** on the **Status** tab then shows what the sensor answered, and the last value sent.

```{admonition} Do not send a value twice
:class: warning
If the card says that the sensor did not give a clear answer, do not send the value again. Compare the sensor with a finger prick within the next hour before you rely on its readings. Enter the value again only when the card says that the value was not sent or did not reach the sensor.
```

(DexcomG7-direct-repair)=

### Repair the phone link

On some phones, the Bluetooth pairing saved on the phone can get out of date. The sensor then accepts the phone and closes the connection at once, and the phone gets no readings. **AAPS** raises the alert **Phone link to the sensor is broken** and shows a card with the same name on the **Status** tab.

- Choose a moment when you can watch the phone for a few minutes.
- On the **Status** tab, tap **Repair**.
- In the next minutes Android asks to pair with the sensor. **Accept it at once: the request only waits a few seconds.**
- The repair can take a few sensor cycles (a cycle is about 5 minutes). The card goes away when the link works again.

(DexcomG7-direct-watch)=

### Direct to watch (Wear OS)

With **Direct to watch**, your Wear OS watch also reads the sensor itself, next to the phone. The watch face keeps showing glucose values when the phone is away. It needs a watch with Wear OS 3 or newer and the [**AAPS** Wear app](../WearOS/WearOsSmartwatch.md) with the **Wear** plugin enabled.

**Turn it on**

- On the phone, open the settings of the sensor screen (gear icon) and turn on **Direct to watch**. It is off by default. The setting is only shown when the **Wear** plugin is enabled.
- On the watch, allow Bluetooth for **AAPS** when it asks.
- **Accept the pairing request on the watch.** It comes when the sensor next connects, within about 5 minutes, and stays for about 25 seconds only.
- Allow unrestricted battery use for **AAPS** on the watch when it asks. Otherwise the watch may put **AAPS** to sleep and miss readings.
- The watch gets the sensor, its code and the pairing certificates from the phone. You do not enter anything on the watch.

**See what it does**

- On the phone, the card **Direct to watch** on the **Status** tab shows what the watch reports, for example **Pairing: accept the request on the watch**, **Paired, waiting for the next reading** or **Connected**.
- On the watch, open the **AAPS** menu, then **Status**, then **Direct to watch**. The screen shows the state of the connection and the time of the last reading from the sensor.
- Only the main sensor is read by the watch, never the pre-soak sensor.

**What the watch does while the phone is away**

- The watch face shows the readings the watch took itself. IOB, COB, basal and the insulin now line of the Overview watchface are blank when the phone has sent nothing for 15 minutes.
- The watch can raise its own **Low glucose** and **Urgent low glucose** alarm when it has no reading from the phone for 15 minutes. You silence it on the watch.
- The readings of the watch stay on the watch. The loop does not use them, unless you turn on the setting below.

**Loop uses watch readings**

This setting (below **Direct to watch**) is off by default. Turn it on only if your phone often loses the sensor.

- When the phone misses a reading but the watch has it, the watch sends it to the phone and the loop uses it. Only readings of the same sensor are used.
- When only the watch still reads the sensor, **AAPS** raises the alert **Phone lost the sensor**. The loop then works only while the watch is on you and near the phone.

(DexcomG7-xdrip-direct)=

## 1. xDrip (direct connection to G7, ONE+ or Stelo)

- xDrip connects to the sensor itself: uninstall the Dexcom app, as only one app can connect to the sensor. To keep the Dexcom app, use [xDrip Companion App](#DexcomG7-xdrip-companion-app) instead.
- Follow the instructions here: [xDrip G7, ONE+ and Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). A recent xDrip release is required — see the linked page for the minimum version.
- Select xDrip in [**Configuration → BG Source**](#Config-Builder-bg-source).

- Adjust the xDrip settings according to the explanations on the xDrip settings page [xDrip settings](../CompatibleCgms/xDrip.md).

(DexcomG7-byoda)=

## 2. Build Your Own Dexcom App (G7 only)

```{admonition} Old app version
:class: warning
Dexcom BYODA is now a very old version of the app and cannot be updated. Not available for ONE+ or Stelo.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) supports local broadcast to AAPS

-   This app lets you use your Dexcom G7 with any Android smartphone.
-   Uninstall the original Dexcom app
-   Install the downloaded apk
-   Enter sensor code in patched app
-   After a short time BYODA should pick up the sensor signal.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip Companion App (G7, ONE+ and Stelo)

The official Dexcom app stays connected to the sensor. xDrip reads the glucose values from the notifications of the Dexcom app and sends them to **AAPS**.

```{admonition} Not a trusted data source
:class: note
**AAPS** does not consider xDrip in Companion App mode a [trusted BG data source](#GettingStarted-TrustedBGSource): SMBs are not allowed all the time.

To read the Dexcom app notifications without xDrip, as a trusted data source, use the [Notification Reader](#DexcomG7-notification-reader).
```

### Read the Dexcom app notifications

- Keep the Dexcom app installed and connected to the sensor. Its notifications must stay visible: do not silence or hide them.
- Download and install [xDrip](https://github.com/NightscoutFoundation/xDrip). Use the same glucose units in xDrip as in the Dexcom app.
- In xDrip, go to **Settings** > **Hardware Data Source** and select **Companion App**.

  ![xDrip Hardware Data Source: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip asks for permission to read notifications. Tap **OK**, then select **xDrip** in the list and turn on **Allow notification access**.

  ![Notification access list](../images/xDrip_Companion_NotificationAccess1.png)

- If **Allow notification access** is greyed out (*Controlled by Restricted Setting*), Android blocks it because xDrip was not installed from the Play Store:

  ![Notification access controlled by restricted setting](../images/xDrip_Companion_Restricted.png)

  Open the xDrip app info (long press the xDrip icon > **App info**), tap the three dots menu at the top right and select **Allow restricted settings**. Then go back to the notification access screen and allow it.

  ![App info: Allow restricted settings](../images/xDrip_Companion_AllowRestricted.png)

  ![Notification access allowed for xDrip](../images/xDrip_Companion_NotificationAccess2.png)

- Readings appear in xDrip when the Dexcom app shows a new value. If nothing appears, you may need to start a sensor in xDrip: this has no effect on the real sensor. Stelo gives a reading every 15 minutes in this mode.

### Companion Bluetooth (G7)

When the Dexcom app is connected to a G7 sensor, xDrip can also listen to the readings the sensor sends to the Dexcom app over Bluetooth. xDrip does not pair with the sensor and you do not need to enter the sensor code: the Dexcom app stays in control.

With **Companion Bluetooth**, xDrip gets the exact time and trend of each reading from the sensor, instead of the time the notification appeared, and fills gaps when the phone was out of range (backfill).

- In xDrip, go to **Settings** > **Less common settings** > **Bluetooth Settings** and enable **Companion Bluetooth**.

  ![xDrip Bluetooth Settings: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- This does not work on all phones and Android versions. Disable it if you see problems.
- If an old Dexcom sensor is still in the phone's Bluetooth list, xDrip might listen to the wrong one: in Android **Settings** > **Connected devices**, forget sensors you no longer use.
- Companion Bluetooth is made for the G7. With ONE+ and Stelo, rely on notifications.

### Configuration in AAPS

- Select xDrip in [**Configuration → BG Source**](#Config-Builder-bg-source).
- Adjust the xDrip settings according to the explanations on the xDrip settings page [xDrip settings](../CompatibleCgms/xDrip.md).

(DexcomG7-juggluco)=

## 4. Juggluco (G7 and ONE+)

Version 9.0+ required

- Disable the app previously connected to the sensor: Uninstall the app or use "Force Stop." Disable "Nearby Devices" permission in app settings. Restrict the app's battery usage.
  
- Forget the sensor in Bluetooth settings: In Android settings, find the sensor in bonded devices and select "Forget." Dexcom G7 sensor names start with DXCM.
  
- Avoid interference from other sensors: Keep old Dexcom sensors out of Bluetooth range.

- Connect the G7 sensor to Juggluco: Open Juggluco → Left menu → Photo. Scan the data matrix on the G7 sensor's applicator. Wait up to 5 minutes for Juggluco to find the sensor.

- Pairing requirements: Agree to pair the sensor with Juggluco. Ensure the screen isn’t locked during pairing. If pairing fails, wait 5 minutes before trying again.

- Exception: Wear OS watches can bond without pressing an agree button.

(DexcomG7-notification-reader)=

## 5. Notification Reader (G7, ONE+ and Stelo)

{added}`4.0`

The official Dexcom app stays connected to the sensor. **AAPS** reads the glucose value directly from the notification of the Dexcom app, without any other app in between.

```{admonition} Trusted data source
:class: note
Readings from the Dexcom G7, ONE+ and Stelo apps are a [trusted BG data source](#GettingStarted-TrustedBGSource): SMBs can be allowed all the time.
```

Compared to the other methods on this page, the Notification Reader has limits:

- **No trend arrow from the app**: **AAPS** works out the trend itself from your readings of the last 4 to 15 minutes. Right after a gap, a reading has no trend arrow.
- **No backfill**: readings missed while the phone was off or out of range are lost.
- Each reading gets the time the notification appeared, not the exact time of the sensor reading.
- Only values between 40 and 405 mg/dL (2.2 and 22.5 mmol/L) are read. "LOW" and "HIGH" are not read.
- Stelo gives a reading every 15 minutes.

### Set up the Dexcom app

- Keep the Dexcom app installed and connected to the sensor.
- Make sure the Dexcom app shows the current glucose value in its notification. Its notifications must stay visible: do not silence or hide them.
- Use the same glucose units (mg/dL or mmol/L) in the Dexcom app as in **AAPS**. Otherwise **AAPS** cannot read the value.

### Configuration in AAPS

- Select **Notification Reader** in [**Configuration → BG Source**](#Config-Builder-bg-source) and confirm the switch.

  ![BG Source: Notification Reader selected](../images/NotificationReader_BgSource.png)

- Back on the main screen, **AAPS** shows **Permissions Required**. Next to **Notification Access**, tap **Grant**.

  ![Permissions Required: Notification Access](../images/NotificationReader_Permissions.png)

- Android opens its notification access list (its name depends on your Android version, for example *Notification read, reply & control*). Select **AAPS**, turn on **Allow notification access** and confirm with **Allow**.

  ![Android asks to allow notification access for AAPS](../images/NotificationReader_AllowDialog.png)

  Android warns that **AAPS** could read all your notifications. **AAPS** only reads the notifications of supported CGM apps and ignores all others.

  ![Notification access allowed for AAPS](../images/NotificationReader_AccessOn.png)

- If **Allow notification access** is greyed out (*Controlled by Restricted Setting*), Android blocks it because **AAPS** was not installed from the Play Store. Open the **AAPS** app info (long press the **AAPS** icon > **App info**), tap the three dots menu at the top right and select **Allow restricted settings**. Then go back to the notification access screen and allow it.
- Readings appear in **AAPS** when the Dexcom app shows a new value.

```{warning}
If the Dexcom app notification shows more than one glucose number, or none, **AAPS** skips that notification.
```
