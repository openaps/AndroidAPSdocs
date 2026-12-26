# CGM-uri compatibile

Această secțiune oferă o prezentare scurtă a tuturor **CGM-urilor/FGM-urilor** compatibile cu **AAPS**.

*Sfat*: dacă puteți afișa datele de glicemie în aplicația xDrip, puteți alege xDrip ca sursă de **glicemie** în **AAPS**.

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
* [Nightscout ca sursă glicemie](../CompatibleCgms/CgmNightscoutUpload.md): deși este posibil să folosiți Nightscout ca sursă de glicemie pentru administrarea insulinei în buclă închisă, **această metodă nu este recomandată**, deoarece depinde de date mobile sau de o conexiune Wi-Fi stabilă. Aceasta înseamnă că datele **CGM** ar fi primite de **AAPS** doar atunci când aveți o conexiune online la site-ul dumneavoastră Nightscout. Pentru o configurație mai fiabilă, este o opțiune mult mai bună să folosiți un CGM cu transmitere locală de la receptor (așa cum este listat mai jos) către **AAPS**.

| CGM                                                                                                                  | [Surse glicemie](#Config-Builder-bg-source) disponibile                                                                                       |
| -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                                           | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) sau [Cititor notificări](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                                         | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) sau [Cititor notificări](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                                        | [xDrip](../CompatibleCgms/xDrip.md) sau [Cititor notificări](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                                           | BYODA, [xDrip](../CompatibleCgms/xDrip.md) sau [Cititor notificări](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                                          | [xDrip](../CompatibleCgms/xDrip.md) sau [Cititor notificări](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                                            | [Juggluco](../CompatibleCgms/Juggluco.md) (cu sau fără xDrip)                                                                                 |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                                            | [xDrip](../CompatibleCgms/xDrip.md) (doar UE) sau [Juggluco](../CompatibleCgms/Juggluco.md) (cu sau fără xDrip)                               |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                               | [xDrip](../CompatibleCgms/xDrip.md) (Diabox trimite citirile prin sursa xDrip), Glimp sau Tomato (MiaoMiao). Necesită transmițător            |
| [Eversense](../CompatibleCgms/Eversense.md)                                                                          | [xDrip](../CompatibleCgms/xDrip.md), aplicația ESEL/Eversense modificată sau Cititor notificări                                               |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                                | [xDrip](../CompatibleCgms/xDrip.md) sau MM640g + aplicația 600SeriesAndroidUploader                                                           |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                              | Aplicația PocTech                                                                                                                             |
| Glunovo                                                                                                              | Aplicația Glunovo                                                                                                                             |
| Intelligo                                                                                                            | Aplicația Intelligo                                                                                                                           |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                                        | Syai/Ottai (cu aplicația Ottai sau Syai Tag)                                                                                                  |
| Sibionics CGM                                                                                                        | [Juggluco](../CompatibleCgms/Juggluco.md) sau Aplicația SI (cu aplicația SI modificată sau cu aplicația Sibionics)                            |
| Sinocare                                                                                                             | Aplicația Sino (cu aplicația Sino modificată)                                                                                                 |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                                   | Aplicația MicroTech CGM                                                                                                                       |
| [Instara](../CompatibleCgms/Instara.md)                                                                              | Instara (cu aplicația Instara)                                                                                                                |
| [Caresens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                                          | Aplicația xDrip Companion sau [Juggluco](../CompatibleCgms/Juggluco.md)                                                                       |
| Orice CGM a cărui aplicație oficială afișează valoarea glicemiei într-o notificare (Dexcom, Medtronic, Eversense, …) | Cititor notificări                                                                                                                            |

(GettingStarted-TrustedBGSource)=

## Surse de date de glicemie de încredere

**CGM**-urile aprobate de autoritățile de reglementare pentru sistemele comerciale hibride în buclă închisă sunt considerate surse de date de **glicemie** de încredere.

Pentru ca **AAPS** să le identifice corect, aplicația care trimite citirile de **glicemie** trebuie să poată furniza informații despre senzor.

Sursele de date de încredere permit administrarea **SMB** în permanență.

**AAPS** verifică senzorul numit în ultima valoare de **glicemie** primită, indiferent de sursa de **glicemie** care a trimis-o. După ce schimbați sursa de **glicemie**, setările **SMB** „întotdeauna” apar doar după ce a sosit prima valoare de la noua sursă.

| Senzor          |                                                                               Aplicație CGM                                                                                |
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
