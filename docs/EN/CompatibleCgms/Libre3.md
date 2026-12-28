# **Freestyle Libre 3** and 3+

Freestyle Libre 3 (FSL3) requires a unique setup to receive BG values in to AAPS. xDrip can connect to the sensor itself, see [xDrip connects to the sensor](#libre3-xdrip-direct). There are also two ways of getting Freestyle Libre 3 (FSL3) values to AAPS with the separate app Juggluco, described below.

(libre3-xdrip-direct)=

## xDrip connects to the sensor (no other app)

xDrip can now connect to a Libre 3 sensor itself, by NFC and then Bluetooth. You need no other app: xDrip starts the sensor and reads it. In xDrip this data source is called **Li3**. It works with the 14-day and the 15-day sensor.

```{admonition} New in xDrip
:class: warning
This connection is new and few people have used it so far. Keep a meter or another way to see your glucose at hand, and do not rely on it as your only source.
```

What you should know before you choose it:

- You need an xDrip version that has the **Li3** data source, a phone with NFC, and internet once during the setup.
- Only one app can be connected to the sensor. Do not run the app of the sensor's manufacturer on the same sensor at the same time.
- A new sensor that xDrip starts without an account ID belongs to this xDrip installation only. It can never move to the manufacturer's app, and it is lost if you reinstall xDrip or clear its data.
- xDrip can take over a sensor that was started in the manufacturer's app. This needs the account ID. The manufacturer's app then gets no more readings and alarms from this sensor.
- xDrip gives a reading every 5 minutes. Keep it like this for **AAPS**: xDrip can also give a reading every minute (**Libre 1-minute**), but **AAPS** is made for 5-minute readings.
- The values are the values of the sensor. xDrip does not calibrate them. **Smooth Li3 readings** is off by default.
- If the phone was out of range, xDrip fills the gap from the history of the sensor when it is back.

To set it up:

1. Install xDrip and follow the [xDrip settings page](../CompatibleCgms/xDrip.md).
2. Follow the [xDrip instructions for the Libre 3](https://navid200.github.io/xDrip/docs/Libre/Li3.html). They explain the **Li3** data source, the permissions, the scan of the sensor and what to do when a message appears.
3. In **AAPS**, select **xDrip+** in [**Configuration → BG Source**](#Config-Builder-bg-source).

The readings are a [trusted BG data source](#GettingStarted-TrustedBGSource) in **AAPS**.

## With Juggluco

![FL3](../images/libre3/libre3_juggluco_xdrip_data_flow.jpeg)

The below methods for achieving this are using the separate app Juggluco. It uses Juggluco to receive raw, 1-minute interval data from the sensor which is then passed to xDrip or AAPS. 
New sensors can be started either with the Libre 3 App or directly in Juggluco. The guide below indicates the process for starting a sensor with the Juggluco app. If the sensor has been started with a Libreview account logged in, it is also possible to switch between Juggluco and the Libre 3 app as receiver.

Juggluco can also pass data to LibreView for sharing with health care providers when the sensor is started with the Libre 3 app.

Within xDrip the sensor can be calibrated in the range of -40 mg/dL to +20 mg/dL (-2.2 mmol/L to +1.1 mmol/L) to compensate for differences between a manual meter reading and the sensor readings.

## Method 1: use 1-minute readings directly
**AAPS** is tailored for 5-minute readings. Therefore processing 1-minute values has occasional limitations. 

See [here](#juggluco-to-aaps).


## Method 2: convert 1-minute readings into 5-minute values via xDrip 
This method uses Juggluco to receive raw, 1-minute interval data from the sensor which is then passed to xDrip to be smoothed into 5-minute interval data to be passed to AAPS. 

### Step 1: Setup Juggluco
Download and install the Juggluco app from [here](https://www.juggluco.nl/Juggluco/download.html).
Follow the instructions [here]( https://www.juggluco.nl/Juggluco/libre3/)

Make sure you send the glucose values to xDrip: In Juggluco's settings you can configure Juggluco to send its glucose value to other apps. Juggluco can send three types of such broadcasts: The **Patched Libre broadcast** was originally used by the patched Librelink app and can be used to send glucose values to xDrip.

### Step 2: Setup xDrip

The blood glucose values are received by the xDrip app on the smartphone.

- If not already set up then download [xDrip](https://github.com/NightscoutFoundation/xDrip) and follow the instructions on [xDrip settings page](../CompatibleCgms/xDrip.md).
- In xDrip select "Libre2 (patched app)" as data source.
- If necessary, enter "BgReading:d,xdrip libre_receiver:v" under Less Common Settings → Extra Logging Settings → Extra tags for logging. This will log additional error messages for troubleshooting.

![xDrip LibreLink logging](../images/Libre2_Tags.png)

- Technically, the current blood sugar value is transmitted to xDrip every minute. A weighted average filter calculates a smoothed value over the last 25 minutes by default. You can change the period in the NFC Scan features menu.

  → Hamburger menu → Settings → NFC Scan features → Smooth libre 3 data when using xxx method

  ![xDrip advanced settings Libre 2 & raw values](../images/libre3/xDrip_Libre3_Smooth.png)

  

### Step 3: Start sensor within xDrip

In xDrip start the sensor with "Start Sensor" and "not today". It is not necessary to hold the mobile phone onto the sensor. In fact "Start Sensor" will not physically start any Libre 3 sensor or interact with them in any case. This is simply to indicate xDrip that a new sensor is delivering blood sugar levels. If available, enter two blood-measured values for the initial calibration. Now the blood glucose values should be displayed in xDrip every 5 minutes. Skipped values, e.g. because you were too far away from your phone, will not be backfilled.

Wait at least 15-20 minutes if there is still no data.

After a sensor change xDrip will automatically detect the new sensor and will delete all calibration data. You may check your blood glucose after activation and make a new initial calibration.

### Step 4: Configure AAPS

- See [here](#juggluco-to-xdrip) and come back.

- If **AAPS** does not receive BG values when phone is in airplane mode, use "Identify receiver"
- Turn off Smoothing (done in xDrip already)

## Subsequent sensor changes

1. Open Juggluco and note the serial number of the existing sensor

![Libre serial number](../images/libre3/step_13.jpg)

2. Now simply scan your new sensor with your phone’s NFC reader. Juggluco will display a notice if the process had been started successfully.
3. When you are ready to deactivate the old sensor, then open the Juggluco menu by clicking anywhere in the empty space in the upper left hand corner of the screen.
4. Select the expired sensor and tap "Terminate"

![Terminate sensor](../images/libre3/step_14.jpg)

Note: When two sensors are active Juggluco will send the most recent value from either sensor to xDrip. If the sensors are not calibrated to read BG similarly, this may result in jumpy BG values being reported to xDrip. If you terminate the wrong sensor, you can reactivate it by simply scanning the sensor.

## Switch sensor between Libre 3 and Juggluco app

If the sensor has been started with a Libreview account logged in, it is also possible to switch between Juggluco and the Libre 3 app as receiver. This requires the following steps:

1. Install the Libre 3 app from Google Playstore
2. Set up the Libre 3 app with the Libreview account with which the sensor was activated.
3. Force stop the Juggluco app in the Android settings.
4. In the Libre 3 menu, click "Start Sensor", select "Yes", "Next" and scan your sensor.
5. After some minutes, the BG-Values should be visible within Libre 3 App.

In order to switch from the Libre 3 app to Juggluco, you need to force-stop Libre 3 app via Android settings and proceed with Step 1 & 2.

(libre3-experiences-and-troubleshooting)=
## Experiences and Troubleshooting

### Troubleshooting Libre3 -> Juggluco Connection

- Make sure you are using a current version of the Juggluco app
- Check your settings according to this guide
- You may sometimes have to force stop the Libre 3 app and Juggluco and restart it.
- Disable Bluetooth and enable it again
- Wait some time or try to close Juggluco
- Older versions of Juggluco (below 2.9.6) do not send subsequent data from the Libre3 sensor to connected devices (e.g. Juggluco on WearOS). You may need to click "Resend data" in the patched Libre3 app (Juggluco menu).

### Further help

Original instructions: [jkaltes website](https://www.juggluco.nl/Juggluco/libre3/)

Additional GitHub repo: [GitHub link](https://github.com/maheini/FreeStyle-Libre-3-patch)
