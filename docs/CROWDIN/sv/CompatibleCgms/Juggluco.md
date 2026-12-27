# Inställningar för Juggluco

Juggluco är en alternativ app till BYODA, xDrip med flera. Den kan läsa **BG**-data från din sensor via Bluetooth och skicka dem till **AAPS**.

Juggluco kan användas med följande sensorer:

- FreeStyle Libre: 2, 2+, 3 och 3+
- Dexcom: G7 och ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 och GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, den ursprungliga Dexcom ONE och Medtronic-sensorer finns inte på Jugglucos lista över kompatibla sensorer.

Om du inte redan har gjort det: ladda ned [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Följ [instruktionerna](https://www.juggluco.nl/Jugglucohelp/introhelp.html) för att ansluta din sensor till Juggluco.

Du kan ansluta Juggluco till **AAPS** på 2 sätt

1. Juggluco > **AAPS** - slå på xDrip broadcast i Juggluco. Trots namnet skickar den här inställningen **BG**-data till **AAPS** och inte till appen xDrip+
2. Juggluco > xDrip > **AAPS** - slå på ”patched libre” (som också kan användas för andra sensorer, till exempel G7). Fördelen med den här funktionen för Libre-sensorer är att värden från varje minut görs om till medelvärden och jämnas ut till värden var 5:e minut.

## Grundinställningar för alla CGM-system

### Stäng av uppladdning till Nightscout

UNDVIK att andra appar laddar upp **BG**-data (blodsocker och behandlingar) till Nightscout.

Inaktivera all aktiv uppladdning till Nightscout i Juggluco för att undvika dubbletter.

![Stäng av uppladdning till Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco till AAPS

Juggluco kan skicka **BG**-data direkt till **AAPS**. Då är **SMB** alltid aktiverat i **AAPS**, om du använder en [pålitlig sensor](#GettingStarted-TrustedBGSource) och vill köra sluten loop.

När du använder en Libre 2/2+/3/3+-sensor skickas värden varje minut till **AAPS**, men de startar inte en beräkning varje minut i **AAPS**.

Aktivera xDrip broadcast i Juggluco (aktivera inte Patched Libre), bekräfta och spara paketinformationen för **AAPS**. Välj **BG**-källan xDrip under ”Konfiguration” i **AAPS**.

Använd tillräcklig [utjämning](./SmoothingBloodGlucoseData.md) i **AAPS** under ”Konfiguration” i **AAPS**.

![Juggluco till AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco till xDrip

Juggluco kan skicka **BG**-data till **xDrip**, som sedan skickar dessa data till **AAPS**.

Slå på Patched Libre i Juggluco (slå inte på xDrip broadcast), bekräfta och spara paketinformationen för dexdrip. Välj BG-källan xDrip i **AAPS**.

Använd tillräcklig [utjämning](./SmoothingBloodGlucoseData.md) i **AAPS** om det behövs. När du använder en Libre 2/2+/3/3+-sensor beräknar xDrip medelvärden av värdena från varje minut och jämnar ut dem till värden var 5:e minut, [se här](#libre2-value-smoothing-raw-values).

![Juggluco till xDrip](../images/juggluco/Juggluco-xDrip+.png)
