# Nastavení Juggluco

Juggluco je alternativní aplikace k BYODA, xDrip atd. Umí přes Bluetooth číst data **glykémie** z vašeho senzoru a posílat je do **AAPS**.

Juggluco lze použít s těmito senzory:

- FreeStyle Libre: 2, 2+, 3 a 3+
- Dexcom: G7 a ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 a GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, původní Dexcom ONE a senzory Medtronic nejsou na seznamu senzorů kompatibilních s Juggluco.

Pokud ještě nemáte Juggluco nastavené, stáhněte si [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Pro připojení senzoru k Juggluco postupujte podle [návodu](https://www.juggluco.nl/Jugglucohelp/introhelp.html).

Juggluco lze s **AAPS** propojit 2 způsoby

1. Juggluco > **AAPS** - v Juggluco zapněte xDrip broadcast. Navzdory svému názvu toto nastavení posílá data **glykémie** do **AAPS**, a ne do aplikace xDrip+
2. Juggluco > xDrip > **AAPS** - zapněte „patched libre“ (lze použít i pro jiné senzory, například G7). Výhodou této funkce u senzorů Libre je, že se minutové hodnoty zprůměrují a vyhladí na pětiminutové hodnoty.

## Základní nastavení pro všechny systémy CGM

### Vypněte nahrávání do Nightscoutu

NEDOVOLTE, aby do Nightscoutu nahrávala data **glykémie** (glykémii a ošetření) jiná aplikace.

V Juggluco vypněte veškeré aktivní nahrávání do Nightscoutu, aby se data nezdvojovala.

![Vypnutí nahrávání do Nightscoutu](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco do AAPS

Juggluco umí posílat data **glykémie** přímo do **AAPS**. Pokud používáte [důvěryhodný senzor](#GettingStarted-TrustedBGSource) a chcete uzavřít smyčku, jsou **SMB** v **AAPS** povoleny po celou dobu.

Při použití senzoru Libre 2/2+/3/3+ se do **AAPS** posílají hodnoty každou minutu, ale **AAPS** kvůli nim nepočítá každou minutu.

V Juggluco zapněte xDrip broadcast (Patched Libre nezapínejte), potvrďte a uložte informace o balíčku **AAPS**. V **AAPS** vyberte v části „Konfigurace“ zdroj dat **glykémie** xDrip.

V **AAPS** nastavte dostatečné [vyhlazování](./SmoothingBloodGlucoseData.md) v části „Konfigurace“ aplikace **AAPS**.

![Juggluco do AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco do xDrip

Juggluco umí posílat data **glykémie** do **xDrip**, který je pak pošle do **AAPS**.

V Juggluco zapněte Patched Libre (xDrip broadcast nezapínejte), potvrďte a uložte informace o balíčku dexdrip. V **AAPS** vyberte zdroj dat glykémie xDrip.

V případě potřeby nastavte v **AAPS** dostatečné [vyhlazování](./SmoothingBloodGlucoseData.md). Při použití senzoru Libre 2/2+/3/3+ xDrip minutové hodnoty zprůměruje a vyhladí na pětiminutové, [viz zde](#libre2-value-smoothing-raw-values).

![Juggluco do xDrip](../images/juggluco/Juggluco-xDrip+.png)
