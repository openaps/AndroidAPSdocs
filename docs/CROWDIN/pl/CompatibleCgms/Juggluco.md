# Ustawienia Juggluco

Juggluco to alternatywna aplikacja dla BYODA, xDrip itp. Odczytuje dane **BG** z twojego sensora przez Bluetooth i wysyła je do **AAPS**.

Juggluco działa z następującymi sensorami:

- FreeStyle Libre: 2, 2+, 3 i 3+
- Dexcom: G7 i ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 i GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, pierwszy Dexcom ONE i sensory Medtronic nie są na liście sensorów zgodnych z Juggluco.

Jeśli jeszcze go nie masz, pobierz [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Połącz sensor z Juggluco według [instrukcji](https://www.juggluco.nl/Jugglucohelp/introhelp.html).

Są 2 sposoby połączenia Juggluco z **AAPS**

1. Juggluco > **AAPS** - włącz xDrip broadcast w Juggluco. Mimo swojej nazwy to ustawienie pozwala przesyłać dane **BG** do **AAPS**, a nie do aplikacji xDrip+
2. Juggluco > xDrip > **AAPS** - włącz „patched libre” (można tego użyć także dla innych sensorów, np. G7). Zaleta tej funkcji: przy sensorach Libre odczyty co minutę są uśredniane i wygładzane do odczytów co 5 minut.

## Podstawowe ustawienia dla wszystkich systemów CGM

### Wyłącz uploader Nightscout

NIE pozwalaj innej aplikacji wysyłać danych **BG** (glikemii i leczenia) do Nightscout.

Wyłącz w Juggluco każde aktywne wysyłanie danych do Nightscout, aby uniknąć podwójnych danych.

![Wyłącz wysyłanie do Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco do AAPS

Juggluco może wysyłać dane **BG** bezpośrednio do **AAPS**. Jeśli używasz [zaufanego sensora](#GettingStarted-TrustedBGSource) i chcesz zamknąć pętlę, **SMB** są wtedy w **AAPS** dozwolone zawsze.

Przy sensorze Libre 2/2+/3/3+ odczyty co minutę są wysyłane do **AAPS**, ale nie powodują obliczeń w **AAPS** co minutę.

Włącz w Juggluco xDrip broadcast (nie włączaj Patched Libre), potwierdź i zapisz informacje o pakiecie **AAPS**. Wybierz źródło danych **BG** xDrip w „Konfiguracja” w **AAPS**.

Ustaw w **AAPS** odpowiednie [wygładzanie](./SmoothingBloodGlucoseData.md) w „Konfiguracja” aplikacji **AAPS**.

![Juggluco do AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco do xDrip

Juggluco może wysyłać dane **BG** do **xDrip**, który potem przesyła je do **AAPS**.

Włącz w Juggluco Patched Libre (nie włączaj xDrip broadcast), potwierdź i zapisz informacje o pakiecie dexdrip. Wybierz źródło danych BG xDrip w **AAPS**.

W razie potrzeby ustaw odpowiednie [wygładzanie](./SmoothingBloodGlucoseData.md) w **AAPS**. Przy sensorze Libre 2/2+/3/3+ xDrip uśrednia odczyty co minutę i wygładza wartości do odczytów co 5 minut, [zobacz tutaj](#libre2-value-smoothing-raw-values).

![Juggluco do xDrip](../images/juggluco/Juggluco-xDrip+.png)
