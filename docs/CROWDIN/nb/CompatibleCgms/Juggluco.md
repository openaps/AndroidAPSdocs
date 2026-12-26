# Juggluco

Juggluco er en alternativ app til BYODA, xDrip osv. som kan lese **BS**-data fra sensoren din via Bluetooth og sende dem til **AAPS**.

Juggluco kan brukes med disse sensorene:

- FreeStyle Libre: 2, 2+, 3 og 3+
- Dexcom: G7 og ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 og GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, den opprinnelige Dexcom ONE og sensorer fra Medtronic står ikke på Jugglucos liste over kompatible sensorer.

Hvis Juggluco ikke allerede er satt opp, laster du ned [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Følg [instruksjonene](https://www.juggluco.nl/Jugglucohelp/introhelp.html) for å koble sensoren din til Juggluco.

Det er 2 måter å koble Juggluco til **AAPS** på

1. Juggluco > **AAPS** – slå på xDrip broadcast i Juggluco. Til tross for navnet på denne funksjonen sender denne innstillingen **BS**-data til **AAPS** og ikke til xDrip+-appen
2. Juggluco > xDrip > **AAPS** – slå på «patched libre» (som også kan brukes for andre sensorer, som G7). Fordelen med denne funksjonen er at for Libre-sensorer blir målingene hvert minutt slått sammen til et gjennomsnitt og jevnet ut til målinger hvert 5. minutt.

## Grunninnstillinger for alle CGM-systemer

### Deaktiver Nightscout-opplaster

UNNGÅ at andre apper laster opp **BS**-data (blodsukker og behandlinger) til Nightscout.

Deaktiver all aktiv opplasting til Nightscout i Juggluco for å unngå duplikater.

![Deaktiver opplasting til Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco til AAPS

Juggluco kan sende **BS**-data direkte til **AAPS**, noe som alltid gjør **SMB-er** i **AAPS** mulig hvis du bruker en [pålitelig sensor](#GettingStarted-TrustedBGSource) og vil lukke loopen.

Når du bruker en Libre 2/2+/3/3+-sensor, sendes målinger hvert minutt til **AAPS**, men de utløser ikke beregninger hvert minutt i **AAPS**.

Aktiver xDrip broadcast i Juggluco (ikke aktiver Patched Libre), bekreft og lagre pakkeinformasjonen for **AAPS**. Velg xDrip som **BS**-kilde under «Konfigurasjon» i **AAPS**.

Bruk tilstrekkelig [utjevning](./SmoothingBloodGlucoseData.md) i **AAPS** under «Konfigurasjon» i **AAPS**.

![Juggluco til AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco til xDrip

Juggluco kan sende **BS**-data til **xDrip**, som så sender dataene videre til **AAPS**.

Aktiver Patched Libre i Juggluco (ikke aktiver xDrip broadcast), bekreft og lagre pakkeinformasjonen for dexdrip. Velg xDrip som BS-kilde i **AAPS**.

Bruk tilstrekkelig [utjevning](./SmoothingBloodGlucoseData.md) i **AAPS** om nødvendig. Når du bruker en Libre 2/2+/3/3+-sensor, lager xDrip et gjennomsnitt av målingene hvert minutt og jevner dem ut til målinger hvert 5. minutt, [se her](#libre2-value-smoothing-raw-values).

![Juggluco til xDrip](../images/juggluco/Juggluco-xDrip+.png)
