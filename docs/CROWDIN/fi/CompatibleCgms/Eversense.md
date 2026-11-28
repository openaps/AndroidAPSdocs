# Eversense

There are four different methods to access the readings from Eversense:

- ESEL companion mode
- ESEL patched mode
- xDrip companion app
- Notification Reader (built into **AAPS**)

## ESEL

Get and install the [ESEL app](https://github.com/BernhardRo/Esel/tree/master/apk), following these [instructions](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel).

- In ESEL, open the three dots menu (⋮) at the top right and select **Settings** (also available from the ☰ menu). In the settings:
  - Enable "Send to AAPS and xDrip"
  - **Disable** "Send to Nightscout"
  - As the BG data from Eversense can be noisy, it is recommended to enable "Smooth Data" in ESEL.

![ESEL Broadcast](../images/ESEL.png)

### Companion Mode

Reads the data from the Eversense app notifications (works with the standard Eversense App, available since ESEL version 3.0.1).

1. Use the official Eversense App from the Google Play Store
   - Valinnainen, mutta tarvitaan puuttuvien tietojen täydentämiseen: kirjaudu Eversense-tilillesi
   - In Sync, enable Auto synchronization
2. Configuration of ESEL:
   - Disable the setting "Get data from patched Eversense App"
   - Puuttuvien tietojen täydentämiseen: ota käyttöön ”Fill missing data from eversensedms.com”
   - Provide as Email address and password your Eversense login data
3. Aseta ”MM640g” verensokerilähteeksi kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).

### Patched Eversense App

 Vaatii Eversense-sovelluksen muokatun (patched) version (toimii täysin ilman verkkoyhteyttä, myös puuttuvien tietojen täydentäminen).

1. Uninstall the Eversense App (Warning: your local historical data (older than 1 week) will be lost!)

2. Install the [patched Eversense app](https://cr4ck3d3v3r53n53.club) and use it as described by the vendor

   - Start the Eversense App, login, connect to your transmitter and use it just like the normal app.

3. Configuration of ESEL:

   - Enable the setting "Get data from patched Eversense App"



![ESEL Broadcast](../images/ESELpatch.png)

If you run ESEL with a fresh installation of Eversense for the first time, it can take up to 15min until your first values appear in xDrip!

4. Aseta ”MM640g” verensokerilähteeksi kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).

## xDrip

xDrip can read notifications from the vendor app, like ESEL does. Puuttuvien lukemien täydennys (backfill) ei ole käytettävissä.

- Download and install xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip)
- As data source in xDrip “Companion App” must be selected.
- Valitse xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).
- Adjust the xDrip settings according to the explanations on the xDrip settings page [xDrip settings](../CompatibleCgms/xDrip.md).
- Enable [Exponential Smoothing](../CompatibleCgms/SmoothingBloodGlucoseData.md) in AAPS.

## Notification Reader

**AAPS** can read the glucose values directly from the notifications posted by the official Eversense app, without any other app in between. Puuttuvien lukemien täydennys (backfill) ei ole käytettävissä.

This works with the **Eversense 365** app, both the US version and the version for other countries.

- Valitse **Ilmoitusten lukija** kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source) ja anna **AAPS**:lle pääsy ilmoituksiin, kun sitä pyydetään.
- Make sure the Eversense app shows the current glucose value in its notification.

```{warning}
BG values reading frequency is not always 5 minutes and duplicates can occur.
```