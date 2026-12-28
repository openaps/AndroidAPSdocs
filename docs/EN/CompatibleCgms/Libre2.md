# Freestyle Libre 2 and 2+

The Freestyle Libre 2 sensor is now a real CGM even with the official app. Still, LibreLink cannot send data to AAPS. There are several solutions to use it with AAPS.

**AAPS** can also connect to the sensor itself, with no other app: see [AAPS connects to the sensor](#libre2-direct).

(libre2-direct)=

## AAPS connects to the sensor (Libre 2 and Libre 2 Plus)

{added}`4.1`

**AAPS** can read a FreeStyle Libre 2 or Libre 2 Plus sensor itself. It starts the sensor with an NFC scan and then gets the values over Bluetooth. No other app is needed. The readings are a [trusted BG data source](#GettingStarted-TrustedBGSource).

```{admonition} AAPS is then the only app that warns you
:class: warning
With this way, the app of the sensor's manufacturer loses its Bluetooth link to the sensor, so it cannot warn you. All glucose alarms and all sensor alerts come from **AAPS**. Check your alert settings in **AAPS** before you start.
```

```{admonition} Tested with one sensor type so far
:class: note
This way is new. It has been tested on a real sensor with a Libre 2 Plus (EU) only. During the first days, compare the readings in **AAPS** with finger-stick measurements, and check that readings also arrive when the phone screen is off.
```

(libre2-direct-requirements)=

### What you need

- A FreeStyle Libre 2 or Libre 2 Plus sensor. Other sensors are refused at the scan, with **This is not a Libre 2 or Libre 2 Plus sensor.** or **This sensor type is not supported.**
- A phone with NFC and Bluetooth. NFC is needed to start a sensor and to connect to it.
- The master phone. This BG source is not part of **AAPSClient**.
- No other app that uses the sensor: see [Other apps on the phone](#libre2-direct-other-apps).

(libre2-direct-other-apps)=

### Other apps on the phone

Only one app can connect to the sensor over Bluetooth.

- Before you scan, stop the other apps that use this sensor: the app of the sensor's manufacturer, xDrip+ or Juggluco.
- When **AAPS** connects to the sensor, the manufacturer's app, a reader or another phone loses its Bluetooth link to this sensor. **AAPS** tells you this and asks you before it changes anything.
- **AAPS** can join a sensor that is already running. It does not start the sensor again, and there is no new warm-up.
- If another phone or app connects to the sensor later, **AAPS** loses its link. See [Alerts](#libre2-direct-alerts).

(libre2-direct-bg-source)=

### Select the BG source

- Open the menu (top left) and go to [**Configuration → BG Source**](#Config-Builder-bg-source).
- In the group **AAPS connects to the sensor**, select **Libre 2 / 2 Plus**.
- Tap **Open plugin** to open the sensor screen. It has the tabs **Status** and **Readings**, and also **Other sensor** while **AAPS** knows a second sensor.

**AAPS** stores values from the sensor only while **Libre 2 / 2 Plus** is the selected BG source.

(libre2-direct-start)=

### Start a sensor

Put the sensor on your body first. Then, on the **Status** tab, tap **Start new sensor**. You scan the sensor two times: the first scan only reads it, the second scan starts it or connects to it.

1. **Before you start**. **AAPS** checks what must be ready. **Next** is only available when all points are ready:
   - **NFC is on**. If NFC is off, tap **Open settings** and turn it on.
   - Bluetooth permission: tap **Allow**.
   - **Bluetooth is on**. If Bluetooth is off, tap **Turn on**.
2. **Read the sensor**. Hold the top of the phone against the sensor. Keep it there until the scan ends. This scan changes nothing on the sensor.
3. **AAPS** shows the **Serial number** of the sensor and asks you:
   - **Start the sensor?** for a new sensor. **AAPS** will start it and connect to it by Bluetooth. **The warm-up starts at once and cannot be stopped.**
   - **Connect to the sensor?** for a sensor that is already running.

   Check the serial number and tap **Next**. Nothing has changed on the sensor yet.
4. **Scan the sensor again**. Hold the phone against the same sensor. This scan starts the sensor or connects to it.
5. **Sensor read**. **AAPS** shows how many values it saved. For a new sensor it also shows **The sensor was started. It needs 60 minutes to warm up.** Tap **Finish**.

```{admonition} Start the scan in AAPS
:class: note
A touch of the sensor with the phone does not open **AAPS**. Always start the scan with **Start new sensor** or **Scan sensor** on the sensor screen.
```

If a scan fails, the step stays open and shows why. Scan again.

| Message | What to do |
| --- | --- |
| **The sensor did not answer. Hold the phone still against the sensor and try again.** | Find the place of the NFC antenna on your phone (often at the top of the back) and hold it still on the sensor. |
| **The sensor was read, but AAPS could not use its data. Wait a minute and scan it again.** | Wait a minute and scan again. |
| **The sensor was read, but Bluetooth could not be enabled on it. Scan it again.** | Scan again. You do not have to confirm again. |
| **This is not the sensor you scanned first. Nothing was changed on it.** | You scanned two different sensors. Check the serial number and confirm again. |
| **Libre 2 is not the BG source. Select it in the Config Builder first.** | Select **Libre 2 / 2 Plus** in **Configuration → BG Source**. |
| **This is not a Libre 2 or Libre 2 Plus sensor.** / **This sensor type is not supported.** | This sensor cannot be used with this BG source. |

(libre2-direct-warmup)=

### Warm-up

A new sensor warms up for 60 minutes. During the warm-up the loop gets no glucose value.

- The main screen shows a **Warm-up** row with the time left.
- The banner on the **Status** tab shows when the first reading is expected, for example *Warming up. First reading at about 21:28, in 12 min*.

A sensor that was already running needs no new warm-up. **AAPS** takes the start time from the sensor and writes the sensor change for you. The sensor age on the main screen follows the wear time of the sensor: 14 days for a Libre 2, 15 days for a Libre 2 Plus.

(libre2-direct-status)=

### The sensor screen

The **Status** tab shows the sensor that feeds the loop:

- A banner with what the sensor does now, for example *Sensor OK, 6d 4h left*, *Waiting for the next reading*, *No reading for 14 min* or *The sensor is not connected by Bluetooth. Scan it to connect.*
- **Last reading**: the value, the trend and the time.
- **Bluetooth connection**: **Connected** is the usual state. Other states are **Connecting**, **Pairing with sensor**, **Waiting to retry**, **Not connected** and **Bluetooth is off**.
- **Last data**, **Sensor** (**Libre 2** or **Libre 2 Plus**), **Started**, **Ends**, **Sensor age** and **Serial number**.

Buttons:

- **Start new sensor**: opens the steps above for a new sensor.
- **Scan sensor**: shown when only a scan helps, because the sensor is not started or has no Bluetooth link to **AAPS**.
- **Reconnect**: makes **AAPS** connect to the sensor again.
- **Driver log**: lists what the connection did. Tap the share icon (**Share the log**) when you ask for help.
- **Remove sensor**: **AAPS** forgets this sensor and stops reading it.

The **Readings** tab lists the values that **AAPS** stored.

(libre2-direct-readings)=

### Readings

- The sensor sends a value every minute.
- If the phone was out of range, **AAPS** connects again by itself. The minutes it missed stay missing. **AAPS** fills a longer gap with one value for each quarter of an hour, which it gets from the sensor. A scan of the sensor brings more of these values.
- Values below 40 mg/dL (2.2 mmol/L) or above 500 mg/dL (27.8 mmol/L) are not stored.
- The sensor is calibrated in the factory. **AAPS** does not send a calibration to the sensor. If you want **AAPS** to correct the values, use **Linear calibration**: see [Where a calibration goes](#Config-Builder-calibration-where).

(libre2-direct-settings)=

### Settings

Tap the gear icon on the sensor screen. The settings are not shown in simple mode.

- **Reading interval** (1 to 5 minutes, 1 by default): how often a glucose value is stored.
  - At 1 minute, every value from the sensor is stored, with the trend arrow of the sensor.
  - At 2 to 5 minutes, only one value is stored in that time. **AAPS** then makes the trend arrow from the change over the last 15 minutes.

(libre2-direct-end)=

### End of the sensor and sensor change

- One hour before the end of the wear time, **AAPS** raises the alert **Libre sensor ends soon**.
- A sensor can still give values after its wear time. **AAPS** goes on reading it, for 12 hours at the most, and raises the alert **Libre sensor past its wear time** with the latest time it can read the sensor. Start a new sensor soon.
- When the sensor gives no more values, **AAPS** raises the alert **Libre sensor ended**.

You can start the next sensor before the sensor in use ends:

- Start it with **Start new sensor**. The sensor screen gets a tab **Other sensor** for the sensor whose values **AAPS** does not use now.
- **AAPS** stores the values of one sensor only. The other sensor takes over by itself when the sensor in use stops: it has ended or failed, it was removed, its Bluetooth link was lost, its wear time is over, or it gave no good value for 10 minutes. There is no button to switch.
- The main screen shows a row for the other sensor. When that sensor is ready, the row says **Ready, takes over by itself**.
- **AAPS** writes the sensor change when the new sensor takes over.
- Use **Remove sensor** to make **AAPS** forget a sensor you no longer wear.

(libre2-direct-alerts)=

### Alerts

| Alert | Meaning | What to do |
| --- | --- | --- |
| **Libre sensor error** | The sensor is connected but gives no usable glucose value. It comes after 3 bad values in a row. | Wait: it often passes by itself. Check your glucose with a meter if you need to. If the banner says **The sensor has failed. Start a new sensor.**, replace the sensor. |
| **Libre Bluetooth pairing lost** | The sensor does not accept the Bluetooth link of **AAPS** any more, for example because another phone or app connected to it. | Tap **Scan sensor** and scan the sensor to connect again. |
| **Libre sensor ends soon** | The sensor ends in about 1 hour. | Prepare a new sensor. |
| **Libre sensor past its wear time** | The wear time is over, but the sensor still gives values. | Start a new sensor. |
| **Libre sensor ended** | **AAPS** gets no more glucose values from this sensor. | Start a new sensor. |

- The alerts name the sensor with the end of its serial number only.
- These alerts affect insulin delivery, so they always ring: you cannot set them to **Silent** or **Off** (see [Alerts](#alerts)).
- **AAPS** raises no alert for a sensor while another sensor gives good values.
- The main screen shows a **Sensor issue** row while the sensor gives no usable value.
- When no sensor can send values, the BG source button in the bottom bar of the main screen shows an exclamation mark. Tap it to open the sensor screen.
- Low and high glucose alarms, and the alarm for missing readings, come from the [BG alarms of **AAPS**](#alerts-bg-alarms).

(libre2-direct-troubleshooting)=

### Troubleshooting

- **No reading for some minutes**: keep the phone near the sensor and check that Bluetooth is on. **AAPS** tries again by itself. You can also tap **Reconnect**.
- **The sensor is not connected by Bluetooth. Scan it to connect.**: tap **Scan sensor** and follow the steps.
- **Bluetooth is off on the phone. Turn it on to read the sensor.**: turn Bluetooth on. **AAPS** connects again by itself.
- **Next** stays grey in **Before you start**: turn on NFC and Bluetooth, and allow the Bluetooth permission.
- When you ask for help, open **Driver log** and share the log.

## 1. Use a Bluetooth bridge and OOP

Bluetooth transmitters can be used with the Libre 2 (EU) or 2+ (EU) and an out of process algorithm app. You can receive blood sugar readings every 5 minutes like with the [Libre 1](./Libre1.md). 

Check the bridge and app you want to use are compatible with your sensor and xDrip.

The Libre2 OOP (find it [here](#Libre2_OOP2)) is creating the same BG readings as with the original reader. AAPS with Libre 2 do a 10 to 25 minutes smoothing to avoid certain jumps. See below [Value smoothing & raw values](#libre2-value-smoothing-raw-values). OOP generates readings every 5 minutes with the average of the last 5 minutes. Therefore the BG readings are not that smooth but match the original reader device and faster follow the "real" BG readings. If you try to loop with OOP please enable all smoothing settings in xDrip.

There are some good reasons to use a Bluetooth transmitter:

-   You can choose various OOP2 calibration strategies (1): have the reader values using "no calibration", or calibrate the sensor like a Libre 1 using "calibrate based on raw" or ultimately calibrate the reader-like values with "calibrate based on glucose".  
    Make sure to leave OOP1 disabled (2).
    
    → Hamburger Menu → Settings → Less common settings → Other misc. options

![OOP2 Calibration](../images/Libre2_OOP2Calibration.png)

-   The Libre 2 sensor can be used 14.5 days as the Libre 1
-   8 hours backfilling is fully supported

Remark: The transmitter can be used in parallel to the LibreLink app without interfering with it.

### Start sensor

- → Hamburger Menu (1) → Start sensor (2) → Start sensor (3) → Answer "Not Today" (4).

![xDrip Start Libre Transmitter & Sensor 3](../images/xDrip_Libre_Transmitter03.png)

This will not physically start any Libre2 sensor or interact
with them in any case. This is simply to indicate xDrip that a new
sensor is delivering blood sugar levels. If available, enter two blood-measured
values for the initial calibration. Now the blood glucose
values should be displayed in xDrip every 5 minutes. Skipped values,
e.g. because you were too far away from your phone, will not be
backfilled.

After a sensor change xDrip will automatically detect the new sensor
and will delete all calibration data. You may check your blood glucose after
activation and make a new initial calibration.

### Configure AAPS (for looping only)

-   In **AAPS**, open the **menu** (☰) in the top-left corner, go to **Configuration** > **BG Source** and select **xDrip+**

![Configuration > BG Source with xDrip+ BG selected](../images/v4/Configuration/configuration_bg_source.png)

-   If AAPS does not receive BG values when phone is in airplane
    mode, use 'Identify receiver' as described on [xDrip settings page](#xdrip-identify-receiver).

## 2. Use xDrip direct connection

```{admonition} Libre 2 EU only
:class: warning
xDrip doesn't support direct connection to Libre 2 US and AUS.
Only Libre 2 and 2+ **EU** models.
```

- Follow [these instructions](./Libre2MinimalL00per.md) to setup xDrip as the original documentation links to an obsolete OOP2  version.
- Follow setup instructions on [xDrip settings page](../CompatibleCgms/xDrip.md).
- With a Libre 2+ you need xDrip version 2026.12.11 or newer. The OOP2 app is still needed.
- xDrip connects to the sensor by an NFC scan. Do not try to pair the sensor in the Bluetooth settings of the phone. See also the [xDrip instructions for the Libre 2 and 2+](https://navid200.github.io/xDrip/docs/Libre/Libre_Setup.html).

-   Select xDrip+ in [Configuration > BG Source](#Config-Builder-bg-source).

(libre2-value-smoothing-raw-values)=

### Value smoothing & raw values

Technically, the current blood sugar value is transmitted to xDrip every minute. A weighted average filter calculates a smoothed value over the last 25 minutes by default. You can change the period in the NFC Scan features menu.

→ Hamburger menu → Settings → NFC Scan features → Smooth libre 3 data when using xxx method

![xDrip advanced settings Libre 2 & raw values](../images/libre3/xDrip_Libre3_Smooth.png)

This is mandatory for looping. The curves look smooth and the loop results are great. The raw values on which the
alarms are based jitter a little more, but correspond to the values that
the reader also displays. In addition, the raw values can be displayed
in the xDrip graph in order to be able to react in time to rapid
changes. Please switch on Less Common Settings \> Advanced Settings for
Libre2 \> "show Raw values" and "show Sensors Infos". Then the raw
values are additionally displayed as small white dots and additional
sensor info is available in the system menu.

The raw values are very helpful when the blood sugar is moving fast.
Even if the dots are jumpier you would detect the tendency much better
than using the smoothed line to make proper therapy decisions.

→ Hamburger menu → Settings → Less common settings → Advanced settings for Libre 2

![xDrip advanced settings Libre 2 & raw values](../images/Libre2_RawValues.png)



#### Calibration

You can calibrate the Libre2 **with an offset of -40 mg/dL to +20 mg/dL
\[-2.2 mmol/L to +1.1 mmol/L\]** (intercept). The slope isn't changeable. Please check
by fingerpricking after setting a new sensor, keeping in mind it might not be accurate in the first 12 hours after insertion. Since there can be large differences to the blood measurements, verify every 24 hours and calibrate if necessary. If
the sensor is completely off after a few days, it should
then be replaced.

## 3. Use Diabox

- Install [Diabox](https://t.me/s/DiaboxApp). In Settings, Integration, enable Share data with other apps.

![Diabox](../images/Diabox.png)

- Select xDrip+ in [Configuration > BG Source](#Config-Builder-bg-source).

## 4. Use Juggluco

See [here](./Juggluco.md).
