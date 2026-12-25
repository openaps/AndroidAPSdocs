# Juggluco-indstillinger

Juggluco er en alternativ app til BYODA, xDrip osv. Den kan læse **BS**-data fra din sensor via Bluetooth og sende dem til **AAPS**.

Juggluco kan bruges med følgende sensorer:

- FreeStyle Libre: 2, 2+, 3 og 3+
- Dexcom: G7 og ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 og GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, den oprindelige Dexcom ONE og Medtronic-sensorer er ikke på Jugglucos liste over kompatible sensorer.

Hvis du ikke allerede har sat den op, så download [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Følg [vejledningen](https://www.juggluco.nl/Jugglucohelp/introhelp.html) for at forbinde din sensor til Juggluco.

Du kan forbinde Juggluco med **AAPS** på 2 måder

1. Juggluco > **AAPS** - slå xDrip broadcast til i Juggluco. Trods navnet sender denne indstilling **BS**-data til **AAPS** og ikke til xDrip+-appen
2. Juggluco > xDrip > **AAPS** - slå »patched libre« til (den kan også bruges til andre sensorer, f.eks. G7). Fordelen ved denne funktion med Libre-sensorer er, at målinger hvert minut bliver til et gennemsnit og udjævnes til målinger hvert 5. minut.

## Grundindstillinger for alle CGM-systemer

### Deaktiver Nightscout-uploader

UNDGÅ, at andre apps uploader **BS**-data (blodsukker og behandlinger) til Nightscout.

Deaktiver enhver aktiv upload til Nightscout i Juggluco for at undgå dubletter.

![Deaktiver Nightscout-upload](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco til AAPS

Juggluco kan sende **BS**-data direkte til **AAPS**. Så er **SMB** altid aktiveret i **AAPS**, hvis du bruger en [pålidelig sensor](#GettingStarted-TrustedBGSource) og ønsker at køre lukket loop.

Når du bruger en Libre 2/2+/3/3+-sensor, sendes målinger hvert minut til **AAPS**, men de starter ikke en beregning hvert minut i **AAPS**.

Aktiver xDrip broadcast i Juggluco (aktiver ikke Patched Libre), bekræft og gem pakkeoplysningerne for **AAPS**. Vælg **BS**-kilden xDrip under »Konfiguration« i **AAPS**.

Brug tilstrækkelig [udjævning](./SmoothingBloodGlucoseData.md) i **AAPS** under »Konfiguration« i **AAPS**.

![Juggluco til AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco til xDrip

Juggluco kan sende **BS**-data til **xDrip**, som derefter sender disse data til **AAPS**.

Aktiver Patched Libre i Juggluco (aktiver ikke xDrip broadcast), bekræft og gem pakkeoplysningerne for dexdrip. Vælg BS-kilden xDrip i **AAPS**.

Brug tilstrækkelig [udjævning](./SmoothingBloodGlucoseData.md) i **AAPS**, hvis det er nødvendigt. Når du bruger en Libre 2/2+/3/3+-sensor, beregner xDrip gennemsnittet af målingerne hvert minut og udjævner værdierne til målinger hvert 5. minut, [se her](#libre2-value-smoothing-raw-values).

![Juggluco til xDrip](../images/juggluco/Juggluco-xDrip+.png)
