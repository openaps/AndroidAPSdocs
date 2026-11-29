# Juggluco nustatymai

Jei dar nesukonfigūravote, atsisiųskite [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Prijunkite jutiklį pagal [instrukcijas](https://www.juggluco.nl/Jugglucohelp/introhelp.html).

## Pagrindiniai nustatymai visoms NGJ sistemoms

### Išjunkite duomenų siuntimą į Nightscout

Neleiskite jokiai kitai programėlei siųsti duomenų (gliukozės ir terapijos įrašų) į Nightscout.

Juggluco išjunkite bet kokį įjungtą duomenų siuntimą į Nightscout.

![Duomenų siuntimo į Nightscout išjungimas](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Iš Juggluco į AAPS

Juggluco gali siųsti gliukozės kiekio kraujyje duomenis tiesiogiai į AAPS ir, jei naudojate [patikimą jutiklį](#GettingStarted-TrustedBGSource), leidžia visada naudoti SMB.

Naudojant Libre 2/2+/3/3+ jutiklį, kas minutę gaunami rodmenys bus siunčiami į AAPS, tačiau dėl to AAPS neatliks skaičiavimų kas minutę.

Juggluco įjunkite „xDrip broadcast“ (neįjunkite „Patched Libre“), patvirtinkite ir išsaugokite AAPS paketo informaciją. AAPS kaip glikemijos šaltinį pasirinkite xDrip.

AAPS taikykite pakankamą [glodinimą](./SmoothingBloodGlucoseData.md).

![Iš Juggluco į AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Iš Juggluco į xDrip

Juggluco gali siųsti gliukozės duomenis į xDrip, o xDrip juos perduos į AAPS.

Juggluco įjunkite „Patched Libre“ (neįjunkite „xDrip broadcast“), patvirtinkite ir išsaugokite dexdrip paketo informaciją. AAPS kaip glikemijos šaltinį pasirinkite xDrip.

Jei reikia, AAPS taikykite pakankamą [glodinimą](./SmoothingBloodGlucoseData.md). Naudojant Libre 2/2+/3/3+ jutiklį, xDrip kas minutę gaunamus rodmenis suvidurkina į 5 minučių rodmenis ir [taip pat juos glodina](#libre2-value-smoothing-raw-values).

![Iš Juggluco į xDrip](../images/juggluco/Juggluco-xDrip+.png)
