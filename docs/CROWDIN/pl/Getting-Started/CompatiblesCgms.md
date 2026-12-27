# Kompatybilne systemy CGM

Ta sekcja daje krótki przegląd wszystkich systemów **CGM/FGM** zgodnych z **AAPS**.

*Wskazówka*: Jeśli możesz wyświetlić swoje dane glukozy w aplikacji xDrip, możesz wybrać xDrip jako źródło **BG** w **AAPS**.

<!-- List of hidden pages to avoid overcrowding the table of contents -->

```{toctree}
:hidden:

../CompatibleCgms/GeneralCGMRecommendation.md
../CompatibleCgms/SmoothingBloodGlucoseData.md
../CompatibleCgms/xDrip.md
../CompatibleCgms/CgmNightscoutUpload.md
../CompatibleCgms/DexcomG6.md
../CompatibleCgms/DexcomG7.md
../CompatibleCgms/Juggluco.md
../CompatibleCgms/Libre1.md
../CompatibleCgms/Libre2.md
../CompatibleCgms/Libre2MinimalL00per.md
../CompatibleCgms/Libre3.md
../CompatibleCgms/Eversense.md
../CompatibleCgms/MM640g.md
../CompatibleCgms/PocTech.md
../CompatibleCgms/OttaiM8.md
../CompatibleCgms/SyaiTagX1.md
../CompatibleCgms/Instara.md
../CompatibleCgms/Caresens.md
```

* [Ogólne zalecenia](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Wygładzanie danych](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [Ustawienia xDrip](../CompatibleCgms/xDrip.md)
* [Nightscout jako źródło BG](../CompatibleCgms/CgmNightscoutUpload.md): Nightscout można użyć jako źródła BG w zamkniętej pętli, ale **ta metoda nie jest zalecana**, ponieważ zależy od stabilnego połączenia przez dane komórkowe lub Wi-Fi. Oznacza to, że **AAPS** otrzyma Twoje dane z **CGM** tylko wtedy, gdy masz połączenie z internetem i ze swoją stroną Nightscout. Bardziej niezawodne rozwiązanie to CGM, który wysyła dane lokalnie z odbiornika (jak podano niżej) do **AAPS**. To dużo lepsza opcja.

| CGM                                                                                                               | Dostępne [źródła BG](#Config-Builder-bg-source)                                                                                               |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                                        | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) lub [Odczyt powiadomień](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                                      | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) lub [Odczyt powiadomień](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                                     | [xDrip](../CompatibleCgms/xDrip.md) lub [Odczyt powiadomień](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                                        | BYODA, [xDrip](../CompatibleCgms/xDrip.md) lub [Odczyt powiadomień](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                                       | [xDrip](../CompatibleCgms/xDrip.md) lub [Odczyt powiadomień](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                                         | [Juggluco](../CompatibleCgms/Juggluco.md) (z xDrip lub bez niego)                                                                             |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                                         | [xDrip](../CompatibleCgms/xDrip.md) (tylko w UE) lub [Juggluco](../CompatibleCgms/Juggluco.md) (z xDrip lub bez niego)                        |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                            | [xDrip](../CompatibleCgms/xDrip.md) (Diabox wysyła swoje odczyty przez źródło xDrip), Glimp lub Tomato (MiaoMiao). Potrzebny nadajnik         |
| [Eversense](../CompatibleCgms/Eversense.md)                                                                       | [xDrip](../CompatibleCgms/xDrip.md), zmodyfikowana aplikacja ESEL/Eversense (patched) lub Odczyt powiadomień                                  |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                             | [xDrip](../CompatibleCgms/xDrip.md) lub MM640g + aplikacja 600SeriesAndroidUploader                                                           |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                           | Aplikacja PocTech                                                                                                                             |
| Glunovo                                                                                                           | Aplikacja Glunovo                                                                                                                             |
| Intelligo                                                                                                         | Aplikacja Intelligo                                                                                                                           |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                                     | Syai/Ottai (z aplikacją Ottai lub Syai Tag)                                                                                                   |
| Sibionics CGM                                                                                                     | [Juggluco](../CompatibleCgms/Juggluco.md) lub SI App (ze zmodyfikowaną aplikacją SI App (patched) lub aplikacją Sibionics)                    |
| Sinocare                                                                                                          | Sino App (ze zmodyfikowaną aplikacją Sino App (patched))                                                                                      |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                                | Aplikacja MicroTech CGM                                                                                                                       |
| [Instara](../CompatibleCgms/Instara.md)                                                                           | Instara (z aplikacją Instara)                                                                                                                 |
| [CareSens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                                       | Aplikacja xDrip Companion lub [Juggluco](../CompatibleCgms/Juggluco.md)                                                                       |
| Każdy CGM, którego oficjalna aplikacja pokazuje wartość glukozy w powiadomieniu (Dexcom, Medtronic, Eversense, …) | Odczyt powiadomień                                                                                                                            |

(GettingStarted-TrustedBGSource)=

## Zaufane źródła danych BG

Systemy **CGM** dopuszczone przez urzędy do komercyjnych systemów hybrydowej zamkniętej pętli są uznawane za zaufane źródła danych **BG**.

Aby **AAPS** mógł je poprawnie rozpoznać, aplikacja, która wysyła odczyty **BG**, musi przekazywać informacje o sensorze.

Zaufane źródła danych pozwalają na podawanie **SMB** przez cały czas.

**AAPS** sprawdza sensor podany w ostatnim odczycie **BG**, który otrzymał, niezależnie od tego, które źródło **BG** go dostarczyło. Po zmianie źródła **BG** ustawienia **SMB** „zawsze” pojawiają się dopiero wtedy, gdy przyjdzie pierwszy odczyt z nowego źródła.

| Sensor          |                                                                               Aplikacja CGM                                                                               |
| --------------- |:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                           BYODA, xDrip (**Direct, Native**), <br/>aplikacja Dexcom ([Odczyt powiadomień](#DexcomG6-notification-reader))                            |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** bez xDrip), <br/>aplikacja Dexcom ([Odczyt powiadomień](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** bez xDrip), <br/>aplikacja Dexcom ([Odczyt powiadomień](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                               xDrip (**Direct, Native**), <br/>aplikacja Dexcom ([Odczyt powiadomień](#DexcomG6-notification-reader))                               |
| Dexcom Stelo    |                               xDrip (**Direct, Native**), <br/>aplikacja Dexcom ([Odczyt powiadomień](#DexcomG7-notification-reader))                               |
| Libre 2/2+ (EU) |                                      xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** bez xDrip lub **Patched Libre** z xDrip)                                      |
| Libre 2/2+/3/3+ |                                                  Juggluco (**xDrip broadcast** bez xDrip lub **Patched Libre** z xDrip)                                                   |
| Syai, Ottai     |                     Aplikacja Syai lub Ottai (źródło **Syai/Ottai** lub **Odczyt powiadomień**), <br/>Juggluco (**xDrip broadcast** bez xDrip)                      |

**Uwaga: aplikacje xDrip Companion, Medtronic, Eversense i wszystkie inne sensory nie są zaufanymi źródłami danych.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Niektóre źródła, które potrzebują połączenia z internetem, też mogą być zaufane:
- xDrip **Dexcom Share follower** (dowolny sensor Dexcom)
- źródło BG **Nightscout** (**AAPSClient** lub **AAPS** obserwujący Twoją stronę Nightscout), gdy uploader podaje jeden z sensorów wymienionych wyżej

Te źródła **nie są zalecane** do zamkniętej pętli. Gdy telefon lub uploader CGM straci połączenie, **AAPS** nie otrzymuje odczytów **BG** i pętla nie może działać. Odczyty przychodzą też później, z opóźnieniem usługi w chmurze. Gdy tylko to możliwe, używaj aplikacji CGM, która wysyła odczyty do **AAPS** bezpośrednio na telefonie (jak w tabeli powyżej).

Inne tryby obserwującego (xDrip Nightscout lub Web follower, CareLink follower, Juggluco Nightscout) nigdy nie są zaufane.
```
