# Nastavenia Juggluco

Juggluco je alternatívna aplikácia k BYODA, xDrip atď. Dokáže cez Bluetooth čítať údaje **glykémie** z vášho senzora a posielať ich do **AAPS**.

Juggluco možno používať s týmito senzormi:

- FreeStyle Libre: 2, 2+, 3 a 3+
- Dexcom: G7 a ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 a GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, pôvodný Dexcom ONE a senzory Medtronic nie sú na zozname senzorov kompatibilných s Juggluco.

Ak ho ešte nemáte, stiahnite si [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Pri pripojení senzora k Juggluco postupujte podľa [návodu](https://www.juggluco.nl/Jugglucohelp/introhelp.html).

Juggluco možno s **AAPS** prepojiť 2 spôsobmi

1. Juggluco > **AAPS** - v Juggluco zapnite xDrip broadcast. Napriek svojmu názvu toto nastavenie posiela údaje **glykémie** do **AAPS**, a nie do aplikácie xDrip+
2. Juggluco > xDrip > **AAPS** - zapnite „patched libre“ (možno použiť aj pre iné senzory, napríklad G7). Výhodou tejto funkcie pri senzoroch Libre je, že sa minútové hodnoty spriemerujú a vyhladia na päťminútové hodnoty.

## Základné nastavenia pre všetky systémy CGM

### Vypnite nahrávanie do Nightscoutu

NEDOVOĽTE, aby do Nightscoutu nahrávala údaje **glykémie** (glykémiu a ošetrenia) iná aplikácia.

V Juggluco vypnite akékoľvek aktívne nahrávanie do Nightscoutu, aby sa údaje nezdvojovali.

![Vypnutie nahrávania do Nightscoutu](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco do AAPS

Juggluco môže posielať údaje **glykémie** priamo do **AAPS**. Ak používate [dôveryhodný senzor](#GettingStarted-TrustedBGSource) a chcete uzavrieť okruh, **SMB** sú v **AAPS** povolené vždy.

Pri senzore Libre 2/2+/3/3+ sa do **AAPS** budú posielať hodnoty každú minútu, ale **AAPS** nebude podľa nich počítať každú minútu.

V Juggluco zapnite xDrip broadcast (nezapínajte Patched Libre), potvrďte a uložte informácie o balíku **AAPS**. V **AAPS** vyberte v časti „Konfigurácia“ zdroj údajov **glykémie** xDrip.

V **AAPS** nastavte dostatočné [vyhladzovanie](./SmoothingBloodGlucoseData.md) v časti „Konfigurácia“ aplikácie **AAPS**.

![Juggluco do AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco do xDrip

Juggluco môže posielať údaje **glykémie** do **xDrip**, ktorý ich potom pošle do **AAPS**.

V Juggluco zapnite Patched Libre (nezapínajte xDrip broadcast), potvrďte a uložte informácie o balíku dexdrip. V **AAPS** vyberte zdroj údajov glykémie xDrip.

V prípade potreby nastavte v **AAPS** dostatočné [vyhladzovanie](./SmoothingBloodGlucoseData.md). Pri senzore Libre 2/2+/3/3+ xDrip minútové hodnoty spriemeruje a vyhladí na päťminútové, [pozrite tu](#libre2-value-smoothing-raw-values).

![Juggluco do xDrip](../images/juggluco/Juggluco-xDrip+.png)
