# Juggluco-instellingen

Juggluco is een alternatieve app voor BYODA, xDrip enz. De app kan via bluetooth **BG**-gegevens van je sensor lezen en naar **AAPS** sturen.

Juggluco werkt met de volgende sensoren:

- FreeStyle Libre: 2, 2+, 3 en 3+
- Dexcom: G7 en ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 en GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, de oorspronkelijke Dexcom ONE en Medtronic-sensoren staan niet op de lijst met compatibele sensoren van Juggluco.

Als het nog niet geïnstalleerd is, download dan [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Volg de [instructies](https://www.juggluco.nl/Jugglucohelp/introhelp.html) om je sensor met Juggluco te verbinden.

Er zijn 2 manieren om Juggluco met **AAPS** te verbinden

1. Juggluco > **AAPS** - zet 'xDrip broadcast' aan in Juggluco. Ondanks de naam van deze functie stuurt deze instelling **BG**-gegevens naar **AAPS** en niet naar de xDrip+-app
2. Juggluco > xDrip > **AAPS** - zet ‘patched libre’ aan (ook te gebruiken voor andere sensoren, zoals de G7). Het voordeel van deze functie is dat bij Libre-sensoren de metingen van elke minuut worden gemiddeld en vloeiend gemaakt tot metingen per 5 minuten.

## Basisinstellingen voor alle CGM systemen

### Nightscout upload uitschakelen

VOORKOM dat andere apps **BG**-gegevens (bloedglucose en behandelingen) naar Nightscout uploaden.

Schakel alle actieve uploaders naar Nightscout uit in Juggluco om dubbele gegevens te voorkomen.

![Nightscout-upload uitschakelen](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco naar AAPS

Juggluco kan **BG**-gegevens rechtstreeks naar **AAPS** sturen. Daardoor zijn **SMB's** in **AAPS** altijd mogelijk als je een [vertrouwde sensor](#GettingStarted-TrustedBGSource) gebruikt en de loop wilt sluiten.

Bij een Libre 2/2+/3/3+ sensor worden de metingen elke minuut naar **AAPS** gestuurd, maar ze starten niet elke minuut een berekening in **AAPS**.

Zet in Juggluco 'xDrip broadcast' aan (zet 'Patched Libre' niet aan), bevestig en sla de pakketinformatie van **AAPS** op. Selecteer de xDrip-**BG**-gegevensbron onder ‘Configuratie’ in **AAPS**.

Zorg in **AAPS**, onder ‘Configuratie’ van **AAPS**, dat de waarden voldoende [vloeiend gemaakt](./SmoothingBloodGlucoseData.md) worden.

![Juggluco naar AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco naar xDrip

Juggluco kan **BG**-gegevens naar **xDrip** sturen. xDrip stuurt deze gegevens dan naar **AAPS**.

Zet in Juggluco 'Patched Libre' aan (zet 'xDrip broadcast' niet aan), bevestig en sla de pakketinformatie van dexdrip op. Selecteer de xDrip-BG-gegevensbron in **AAPS**.

Zorg in **AAPS** zo nodig dat de waarden voldoende [vloeiend gemaakt](./SmoothingBloodGlucoseData.md) worden. Bij een Libre 2/2+/3/3+ sensor maakt xDrip van de metingen per minuut een gemiddelde en maakt de waarden vloeiend tot metingen per 5 minuten, [zie hier](#libre2-value-smoothing-raw-values).

![Juggluco naar xDrip](../images/juggluco/Juggluco-xDrip+.png)
