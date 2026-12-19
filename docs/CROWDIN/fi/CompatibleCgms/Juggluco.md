# Jugglucon asetukset

Juggluco is alternative app to BYODA, xDrip etc that can read **BG** data from your sensor via bluetooth which is sent to **AAPS**.

Juggluco can be used with the following sensors:

- FreeStyle Libre: 2, 2+, 3 and 3+
- Dexcom: G7 and ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 and GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, the original Dexcom ONE and Medtronic sensors aren't on Juggluco’s compatible list.

Jos et ole vielä ottanut sitä käyttöön, lataa [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Follow the [instructions](https://www.juggluco.nl/Jugglucohelp/introhelp.html) to connect your sensor to Juggluco.

There are 2 ways to connect Juggluco with **AAPS**

1. Juggluco > **AAPS** - turn on xDrip broadcast in Juggluco. Despite the name of this feature, this setting allows **BG** data to be fed into **AAPS** rather than xDrip+ app
2. Juggluco > xDrip > **AAPS** - turn on ‘patched libre’ (which can be used for other sensors like G7). The advantage of this feature is with Libre Sensors, one-minute readings get averaged and smoothed into five-minute readings.

## Perusasetukset kaikille CGM-järjestelmille

### Poista Nightscout-lähetys käytöstä

AVOID other app uploading **BG** data (blood glucose and treatments) to Nightscout.

Disable any active uploader to Nightscout in Juggluco to avoid duplication.

![Poista Nightscout Upload käytöstä](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Jugglucosta AAPS:ään

Juggluco can send **BG** data directly to **AAPS**, enabling **SMBs** in **AAPS** always if you are using a [trusted sensor](#GettingStarted-TrustedBGSource) and wish to close loop.

When using a Libre 2/2+/3/3+ sensor, minute-by-minute readings will be sent to **AAPS** but will not trigger minute-by-minute calculations in **AAPS**.

Enable xDrip broadcast in Juggluco (do not enable Patched Libre), confirm and save the **AAPS** package information. Select the xDrip **BG** data source under ‘Configuration’ in **AAPS**.

Apply sufficient [smoothing](./SmoothingBloodGlucoseData.md) in **AAPS** under **AAPS’** “Configuration’.

![Jugglucosta AAPS:ään](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Jugglucosta xDripiin

Juggluco can send **BG** data to **xDrip** which will then send this data to **AAPS**.

Ota Jugglucossa käyttöön Patched Libre (älä ota käyttöön xDrip broadcast -asetusta), vahvista ja tallenna dexdrip-pakettitiedot. Select the xDrip BG data source in **AAPS**.

Apply sufficient [smoothing](./SmoothingBloodGlucoseData.md) in **AAPS** if necessary. When using a Libre 2/2+/3/3+ sensor, xDrip will average the minute-by-minute and smooth the values to 5-minute readings [see here](#libre2-value-smoothing-raw-values).

![Jugglucosta xDripiin](../images/juggluco/Juggluco-xDrip+.png)
