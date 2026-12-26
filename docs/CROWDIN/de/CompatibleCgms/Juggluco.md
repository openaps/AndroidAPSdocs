# Juggluco Einstellungen

Juggluco ist eine alternative App zu BYODA, xDrip usw. Sie kann die **BZ**-Daten Deines Sensors über Bluetooth lesen und an **AAPS** senden.

Juggluco kann mit den folgenden Sensoren verwendet werden:

- FreeStyle Libre: 2, 2+, 3 und 3+
- Dexcom: G7 und ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 und GS3
- Linx / Lumiflex / Aidex X

Der Dexcom G6, der ursprüngliche Dexcom ONE und die Medtronic-Sensoren stehen nicht auf der Kompatibilitätsliste von Juggluco.

Sofern noch nicht eingerichtet, lade als erstes [Juggluco](https://www.juggluco.nl/Juggluco/download.html) herunter.

Folge der [Anleitung](https://www.juggluco.nl/Jugglucohelp/introhelp.html), um Deinen Sensor mit Juggluco zu verbinden.

Es gibt 2 Wege, Juggluco mit **AAPS** zu verbinden

1. Juggluco > **AAPS** - schalte in Juggluco den xDrip-Broadcast ein. Trotz des Namens dieser Funktion werden die **BZ**-Daten mit dieser Einstellung an **AAPS** gesendet und nicht an die xDrip+-App
2. Juggluco > xDrip > **AAPS** - schalte „patched libre“ ein (das auch für andere Sensoren wie den G7 verwendet werden kann). Der Vorteil dieser Funktion: Bei Libre-Sensoren werden die Messwerte, die jede Minute kommen, gemittelt und zu 5-Minuten-Werten geglättet.

## Grundlegende Einstellungen für alle CGM-Systeme

### Nightscout Upload ausschalten

VERMEIDE, dass andere Apps **BZ**-Daten (Blutzucker und Behandlungen) zu Nightscout hochladen.

Deaktiviere in Juggluco jeden aktiven Nightscout-Uploader, um doppelte Daten zu vermeiden.

![Disable Nightscout Upload](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco zu AAPS

Juggluco kann **BZ**-Daten direkt an **AAPS** senden. Damit sind **SMBs** in **AAPS** immer möglich, wenn Du einen [vertrauenswürdigen Sensor](#GettingStarted-TrustedBGSource) nutzt und den Loop schließen möchtest.

Bei einem Libre 2/2+/3/3+ Sensor werden die Messwerte jede Minute an **AAPS** gesendet. Sie lösen in **AAPS** aber keine minütlichen Berechnungen aus.

Aktiviere in Juggluco den xDrip-Broadcast (nicht „Patched Libre“ aktivieren), bestätige und speichere die **AAPS**-Paketinformationen. Wähle in **AAPS** unter „Konfiguration“ die xDrip-**BZ**-Datenquelle.

Stelle in **AAPS** in der „Konfiguration“ von **AAPS** eine ausreichende [Glättung](./SmoothingBloodGlucoseData.md) ein.

![Juggluco zu AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco zu xDrip

Juggluco kann **BZ**-Daten an **xDrip** senden. xDrip sendet diese Daten dann an **AAPS**.

Aktiviere in Juggluco „Patched Libre“ (xDrip+-Broadcast nicht aktivieren), bestätige und speicher die Dexdrip-Paketinformationen. Wähle in **AAPS** die xDrip-BZ-Datenquelle.

Stelle in **AAPS** bei Bedarf eine ausreichende [Glättung](./SmoothingBloodGlucoseData.md) ein. Bei einem Libre 2/2+/3/3+ Sensor mittelt xDrip die minütlichen Messwerte und glättet sie zu 5-Minuten-Werten, [siehe hier](#libre2-value-smoothing-raw-values).

![Juggluco zu xDrip](../images/juggluco/Juggluco-xDrip+.png)
