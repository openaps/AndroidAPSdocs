# Yleisiä CGM-suosituksia

## CGM hygiene

Whichever CGM system you are using, if you are going to use blood based calibration, then there are some very clear rules you should apply, whether or not you are using DIY CGM software or the official apps.

-   Make sure hands and kit are clean.
-   Try to calibrate when you have a series of dots with a flat arrow (15-30 minutes is usually enough)
-   Avoid calibrating when glucose levels are moving up or down.
-   Do “enough” calibrations – on official apps, you will be prompted for once or twice per day checks. On DIY systems you may not be, and should be careful about continuing without calibrations.
-   For sensors not requiring or not allowing calibration, check at least daily real blood sugar. AAPS will be as safe as your sensor readings are reliable.
-   If at all possible, calibrate with some of your readings in a lower range (4-5mmol/L or 72-90mg/dL) and some at a slightly higher level (7-9mmol/L or 126-160mg/dL) as this provides a better range for the point/slope calibration.

## Setting sensor (G6)

Kun asetat sensoria, asetinta ei kannata painaa liian lujaa, jotta vältät verenvuodon. The sensor contacts should not come into contact with blood.

After setting the sensor, the transmitter can be clicked into the sensor holder. Caution! First click in the square side and then press down the round side.

(general-cgm-troubleshooting)=
## Troubleshooting

### Connection problems

Bluetooth connection may be disturbed by other nearby Bluetooth devices such as blood glucose meters, headsets, tablets or kitchen devices such as microwave ovens or ceramic hobs. In this case xDrip does not display any BG values. When Bluetooth connection is re-established the data is backfilled.

### Sensor Errors

If recurring sensor errors occur try selecting a different body site to set your sensor. The sensor contacts should not come into contact with blood.

Often a "Sensor Error" can be corrected by immediate drinking and massage around the sensor!

### Jumpy values

You might try to change settings for noise blocking in xDrip (Settings - Inter-App Settings - Noise Blocking) i.e. "Block Very High noise and worse". Katso myös [Verensokeritietojen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md).

### Negative Sensor Age

![Sensor age on the Sensor row of the expanded status panel](../images/main/main_status_row_expanded.png)

Sensorin ikä näkyy päänäkymän tilapaneelin **Sensori**-rivillä (laajenna paneeli napauttamalla nuolta). Negatiivinen ikä syntyy, jos [Careportal-merkintöjä](#aaps-screens-careportal) ”Sensorin asetus” on kaksi tai jos sensorin asetusmerkinnän päivämäärä on väärä. Avaa **Hoitohistoria** (valikko ☰), valitse **Careportal**-välilehti ja poista virheellinen merkintä.
