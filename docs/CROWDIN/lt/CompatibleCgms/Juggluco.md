# Juggluco nustatymai

Juggluco yra alternatyva BYODA, xDrip ir kitoms programėlėms. Ji per Bluetooth gali nuskaityti **KG** duomenis iš jūsų jutiklio ir siųsti juos į **AAPS**.

Juggluco galima naudoti su šiais jutikliais:

- FreeStyle Libre: 2, 2+, 3 ir 3+
- Dexcom: G7 ir ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 ir GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, pirmasis Dexcom ONE ir Medtronic jutikliai nėra Juggluco suderinamų jutiklių sąraše.

Jei dar nesukonfigūravote, atsisiųskite [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Prijunkite jutiklį prie Juggluco pagal [instrukcijas](https://www.juggluco.nl/Jugglucohelp/introhelp.html).

Yra 2 būdai prijungti Juggluco prie **AAPS**

1. Juggluco > **AAPS** – Juggluco įjunkite „xDrip broadcast“. Nepaisant funkcijos pavadinimo, šis nustatymas siunčia **KG** duomenis į **AAPS**, o ne į xDrip+ programėlę
2. Juggluco > xDrip > **AAPS** – įjunkite „patched libre“ (tinka ir kitiems jutikliams, pvz., G7). Šios funkcijos privalumas: naudojant Libre jutiklius, kas minutę gaunami rodmenys suvidurkinami ir suglodinami į penkių minučių rodmenis.

## Pagrindiniai nustatymai visoms NGJ sistemoms

### Išjunkite duomenų siuntimą į Nightscout

NELEISKITE kitoms programėlėms siųsti **KG** duomenų (gliukozės ir terapijos įrašų) į Nightscout.

Juggluco išjunkite bet kokį įjungtą duomenų siuntimą į Nightscout, kad duomenys nesidubliuotų.

![Duomenų siuntimo į Nightscout išjungimas](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Iš Juggluco į AAPS

Juggluco gali siųsti **KG** duomenis tiesiai į **AAPS**. Tada **SMB** programėlėje **AAPS** galima naudoti visada, jei naudojate [patikimą jutiklį](#GettingStarted-TrustedBGSource) ir norite uždaryti ciklą.

Naudojant Libre 2/2+/3/3+ jutiklį, kas minutę gaunami rodmenys bus siunčiami į **AAPS**, tačiau dėl to **AAPS** neatliks skaičiavimų kas minutę.

Juggluco įjunkite „xDrip broadcast“ (neįjunkite „Patched Libre“), patvirtinkite ir išsaugokite **AAPS** paketo informaciją. Pasirinkite xDrip kaip **KG** duomenų šaltinį skiltyje „Konfigūracija“ programėlėje **AAPS**.

Taikykite pakankamą [glodinimą](./SmoothingBloodGlucoseData.md) programėlėje **AAPS**: **AAPS** atidarykite skiltį „Konfigūracija“.

![Iš Juggluco į AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Iš Juggluco į xDrip

Juggluco gali siųsti **KG** duomenis į **xDrip**, o ši juos perduos į **AAPS**.

Juggluco įjunkite „Patched Libre“ (neįjunkite „xDrip broadcast“), patvirtinkite ir išsaugokite dexdrip paketo informaciją. Pasirinkite xDrip kaip glikemijos šaltinį programėlėje **AAPS**.

Jei reikia, **AAPS** taikykite pakankamą [glodinimą](./SmoothingBloodGlucoseData.md). Naudojant Libre 2/2+/3/3+ jutiklį, xDrip kas minutę gaunamus rodmenis suvidurkina ir suglodina į 5 minučių rodmenis, [žr. čia](#libre2-value-smoothing-raw-values).

![Iš Juggluco į xDrip](../images/juggluco/Juggluco-xDrip+.png)
