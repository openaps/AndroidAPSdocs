# Configuració de Juggluco

Juggluco és una aplicació alternativa a BYODA, xDrip, etc. Pot llegir les dades de **glucèmia** del vostre sensor per Bluetooth i enviar-les a **AAPS**.

Juggluco es pot fer servir amb els sensors següents:

- FreeStyle Libre: 2, 2+, 3 i 3+
- Dexcom: G7 i ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 i GS3
- Linx / Lumiflex / Aidex X

El Dexcom G6, el Dexcom ONE original i els sensors Medtronic no són a la llista de sensors compatibles de Juggluco.

Si encara no el teniu configurat, descarregueu [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Seguiu les [instruccions](https://www.juggluco.nl/Jugglucohelp/introhelp.html) per connectar el vostre sensor a Juggluco.

Hi ha 2 maneres de connectar Juggluco amb **AAPS**

1. Juggluco > **AAPS** - activeu xDrip broadcast a Juggluco. Tot i el nom d'aquesta funció, aquesta opció permet enviar les dades de **glucèmia** a **AAPS** i no a l'aplicació xDrip+
2. Juggluco > xDrip > **AAPS** - activeu «patched libre» (que es pot fer servir per a altres sensors, com el G7). L'avantatge d'aquesta funció amb els sensors Libre és que es fa la mitjana de les lectures de cada minut i se suavitzen en lectures de cinc minuts.

## Configuració bàsica per a tots els sistemes CGM

### Desactivar l'enviament a Nightscout

EVITEU que una altra aplicació enviï dades de **glucèmia** (glucèmia i tractaments) a Nightscout.

Desactiveu qualsevol enviament actiu a Nightscout a Juggluco per evitar duplicats.

![Desactivar l'enviament a Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## De Juggluco a AAPS

Juggluco pot enviar les dades de **glucèmia** directament a **AAPS**. Això permet tenir els **SMB** sempre activats a **AAPS** si feu servir un [sensor de confiança](#GettingStarted-TrustedBGSource) i voleu tancar el llaç.

Amb un sensor Libre 2/2+/3/3+, les lectures de cada minut s'envien a **AAPS**, però **AAPS** no fa un càlcul cada minut.

Activeu xDrip broadcast a Juggluco (no activeu Patched Libre), confirmeu i deseu la informació del paquet d'**AAPS**. Seleccioneu l'origen de **glucèmia** xDrip a «Configurador» a **AAPS**.

Apliqueu un [suavitzat](./SmoothingBloodGlucoseData.md) suficient a **AAPS**, al «Configurador» d'**AAPS**.

![De Juggluco a AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## De Juggluco a xDrip

Juggluco pot enviar les dades de **glucèmia** a **xDrip**, que després envia aquestes dades a **AAPS**.

Activeu Patched Libre a Juggluco (no activeu xDrip broadcast), confirmeu i deseu la informació del paquet de dexdrip. Seleccioneu l'origen de glucèmia xDrip a **AAPS**.

Apliqueu un [suavitzat](./SmoothingBloodGlucoseData.md) suficient a **AAPS** si cal. Amb un sensor Libre 2/2+/3/3+, xDrip fa la mitjana de les lectures de cada minut i suavitza els valors per obtenir lectures de 5 minuts, [vegeu aquí](#libre2-value-smoothing-raw-values).

![De Juggluco a xDrip](../images/juggluco/Juggluco-xDrip+.png)
