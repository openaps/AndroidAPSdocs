# CGM-uri compatibile

This section provides a brief overview of all compatible **CGMs/FGMs** with **AAPS**.

*Tip*: If you can display your glucose data in xDrip app, you can choose xDrip as **BG** source in **AAPS**.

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

* [Recomandări generale](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Netezirea datelor](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [Setări xDrip](../CompatibleCgms/xDrip.md)
* [Nightscout as BG Source](../CompatibleCgms/CgmNightscoutUpload.md): While it's possible to use Nightscout as a BG source for closed-loop insulin delivery, **this method is not recommended** due to its reliance on stable mobile data or Wi-Fi connectivity. This means your **CGM** data would only be received by **AAPS** when you have an online connection to your Nightscout site. For a more reliable setup, using a CGM with local broadcast from the receiver (as listed below) to **AAPS** is a much better option.

| CGM                                                                                                    | Available [BG Sources](#Config-Builder-bg-source)                                                                                             |
| ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                             | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) sau [Cititor notificări](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                           | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) sau [Cititor notificări](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                          | [xDrip](../CompatibleCgms/xDrip.md) sau [Cititor notificări](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                             | BYODA, [xDrip](../CompatibleCgms/xDrip.md) sau [Cititor notificări](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                            | [xDrip](../CompatibleCgms/xDrip.md) sau [Cititor notificări](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                              | [Juggluco](../CompatibleCgms/Juggluco.md) (cu sau fără xDrip)                                                                                 |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                              | [xDrip](../CompatibleCgms/xDrip.md) (EU only) or [Juggluco](../CompatibleCgms/Juggluco.md) (with or without xDrip)                            |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                 | [xDrip](../CompatibleCgms/xDrip.md) (Diabox sends its readings through the xDrip source), Glimp or Tomato (MiaoMiao). Necesită transmițător   |
| [Eversense](../CompatibleCgms/Eversense.md)                                                            | [xDrip](../CompatibleCgms/xDrip.md), aplicația ESEL/Eversense modificată sau Cititor notificări                                               |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                  | [xDrip](../CompatibleCgms/xDrip.md) sau MM640g + aplicația 600SeriesAndroidUploader                                                           |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                | Aplicația PocTech                                                                                                                             |
| Glunovo                                                                                                | Aplicația Glunovo                                                                                                                             |
| Intelligo                                                                                              | Aplicația Intelligo                                                                                                                           |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                          | Syai/Ottai (cu aplicația Ottai sau Syai Tag)                                                                                                  |
| Sibionics CGM                                                                                          | [Juggluco](../CompatibleCgms/Juggluco.md) or SI App (with the patched SI App or the Sibionics App)                                            |
| Sinocare                                                                                               | Sino App (with the patched Sino App)                                                                                                          |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                     | Aplicația MicroTech CGM                                                                                                                       |
| [Instara](../CompatibleCgms/Instara.md)                                                                | Instara (cu aplicația Instara)                                                                                                                |
| [Caresens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                            | xDrip Companion App or [Juggluco](../CompatibleCgms/Juggluco.md)                                                                              |
| Any CGM whose official app shows the glucose value in a notification (Dexcom, Medtronic, Eversense, …) | Cititor notificări                                                                                                                            |

(GettingStarted-TrustedBGSource)=

## Surse de date de glicemie de încredere

Regulatory approved **CGM**s for commercial hybrid closed loop systems are considered trusted **BG** data sources.

In order for **AAPS** to correctly identify them, the app sending **BG** readings must be able to provide sensor information.

Trusted data sources allow **SMB** delivery, all the time.

**AAPS** verifică senzorul numit în ultima valoare de **glicemie** primită, indiferent de sursa de **glicemie** care a trimis-o. După ce schimbați sursa de **glicemie**, setările **SMB** „întotdeauna” apar doar după ce a sosit prima valoare de la noua sursă.

| Senzor          |                                                                                  CGM app                                                                                   |
| --------------- |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                            BYODA, xDrip (**Direct, Native**), <br/>aplicația Dexcom ([Cititor notificări](#DexcomG6-notification-reader))                            |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** fără xDrip), <br/>aplicația Dexcom ([Cititor notificări](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** fără xDrip), <br/>aplicația Dexcom ([Cititor notificări](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                               xDrip (**Direct, Native**), <br/>aplicația Dexcom ([Cititor notificări](#DexcomG6-notification-reader))                                |
| Dexcom Stelo    |                               xDrip (**Direct, Native**), <br/>aplicația Dexcom ([Cititor notificări](#DexcomG7-notification-reader))                                |
| Libre 2/2+ (EU) |                                     xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** fără xDrip sau **Patched Libre** cu xDrip)                                      |
| Libre 2/2+/3/3+ |                                                  Juggluco (**xDrip broadcast** fără xDrip sau **Patched Libre** cu xDrip)                                                  |
| Syai, Ottai     |                      Aplicația Syai sau Ottai (sursa **Syai/Ottai** sau **Cititor notificări**), <br/>Juggluco (**xDrip broadcast** fără xDrip)                      |

**Notă: aplicațiile xDrip Companion, Medtronic, Eversense și toți ceilalți senzori nu sunt surse de date de încredere.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Unele surse care au nevoie de o conexiune la internet pot fi și ele de încredere:
- xDrip **Dexcom Share follower** (orice senzor Dexcom)
- sursa de glicemie **Nightscout** (**AAPSClient** sau **AAPS** care urmărește site-ul dumneavoastră Nightscout), când aplicația care încarcă datele (uploader) numește unul dintre senzorii de mai sus

Aceste surse **nu sunt recomandate** pentru o buclă închisă. Când telefonul dumneavoastră sau aplicația care încarcă datele CGM pierde conexiunea, **AAPS** nu primește valori de **glicemie** și nu poate rula bucla. În plus, valorile ajung mai târziu, din cauza întârzierii serviciului cloud. Folosiți, ori de câte ori este posibil, o aplicație CGM care trimite valorile direct la **AAPS** pe telefon (așa cum este listat în tabelul de mai sus).

Alte moduri de urmăritor (xDrip Nightscout sau Web follower, CareLink follower, Juggluco Nightscout) nu sunt niciodată de încredere.
```
