# Kompatibla CGM-system

Det här avsnittet ger en kort översikt över alla **CGM/FGM** som fungerar med **AAPS**.

*Tips*: Om du kan visa dina glukosvärden i appen xDrip kan du välja xDrip som **BG**-källa i **AAPS**.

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

* [Allmänna rekommendationer för CGM](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Utjämning av blodsockerdata](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [xDrip-inställningar](../CompatibleCgms/xDrip.md)
* [Nightscout som BG-källa](../CompatibleCgms/CgmNightscoutUpload.md): Det går att använda Nightscout som BG-källa för insulindosering i sluten loop, men **den här metoden rekommenderas inte**, eftersom den kräver stabil mobildata eller Wi-Fi. Det betyder att **AAPS** bara får dina **CGM**-data när du har en internetanslutning till din Nightscout-sida. En mer pålitlig lösning är att använda en CGM som skickar värdena från mottagaren till **AAPS** med lokal sändning (se listan nedan). Det är ett mycket bättre alternativ.

| CGM                                                                                              | Tillgängliga [BG-källor](#Config-Builder-bg-source)                                                                                                 |
| ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                       | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) eller [Läsare för aviseringar](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                     | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) eller [Läsare för aviseringar](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                    | [xDrip](../CompatibleCgms/xDrip.md) eller [Läsare för aviseringar](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                       | BYODA, [xDrip](../CompatibleCgms/xDrip.md) eller [Läsare för aviseringar](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                      | [xDrip](../CompatibleCgms/xDrip.md) eller [Läsare för aviseringar](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                        | [Juggluco](../CompatibleCgms/Juggluco.md) (med eller utan xDrip)                                                                                    |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                        | [xDrip](../CompatibleCgms/xDrip.md) (endast EU) eller [Juggluco](../CompatibleCgms/Juggluco.md) (med eller utan xDrip)                              |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                           | [xDrip](../CompatibleCgms/xDrip.md) (Diabox skickar sina värden via källan xDrip), Glimp eller Tomato (MiaoMiao). Behöver en sändare                |
| [Eversense](../CompatibleCgms/Eversense.md)                                                      | [xDrip](../CompatibleCgms/xDrip.md), ESEL/patchad Eversense-app eller Läsare för aviseringar                                                        |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                            | [xDrip](../CompatibleCgms/xDrip.md) eller MM640g + appen 600SeriesAndroidUploader                                                                   |
| [PocTech](../CompatibleCgms/PocTech.md)                                                          | PocTech-appen                                                                                                                                       |
| Glunovo                                                                                          | Glunovo-appen                                                                                                                                       |
| Intelligo                                                                                        | Intelligo-appen                                                                                                                                     |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                    | Syai/Ottai (med appen Ottai eller Syai Tag)                                                                                                         |
| Sibionics CGM                                                                                    | [Juggluco](../CompatibleCgms/Juggluco.md) eller SI App (med den patchade SI App eller Sibionics-appen)                                              |
| Sinocare                                                                                         | Sino App (med den patchade Sino App)                                                                                                                |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                               | MicroTech CGM-appen                                                                                                                                 |
| [Instara](../CompatibleCgms/Instara.md)                                                          | Instara (med Instara-appen)                                                                                                                         |
| [Caresens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                      | xDrip som följeslagarapp (Companion App) eller [Juggluco](../CompatibleCgms/Juggluco.md)                                                            |
| Alla CGM vars officiella app visar glukosvärdet i en avisering (Dexcom, Medtronic, Eversense, …) | Läsare för aviseringar                                                                                                                              |

(GettingStarted-TrustedBGSource)=

## Pålitliga BG-källor

**CGM**-system som är godkända av myndigheter för kommersiella hybrida slutna loopsystem räknas som pålitliga **BG**-källor.

För att **AAPS** ska kunna känna igen dem rätt måste appen som skickar **BG**-värdena kunna skicka information om sensorn.

Pålitliga BG-källor tillåter alltid **SMB**.

**AAPS** kontrollerar vilken sensor som anges i det senaste **BG**-värdet som den har tagit emot, oavsett vilken **BG**-källa som skickade det. När du har bytt **BG**-källa visas inställningarna för **SMB** "alltid" först när det första värdet från den nya källan har kommit.

| Sensor          |                                                                                  CGM-app                                                                                   |
| --------------- |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                            BYODA, xDrip (**Direct, Native**), <br/>Dexcom-appen ([Läsare för aviseringar](#DexcomG6-notification-reader))                            |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** utan xDrip), <br/>Dexcom-appen ([Läsare för aviseringar](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** utan xDrip), <br/>Dexcom-appen ([Läsare för aviseringar](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                               xDrip (**Direct, Native**), <br/>Dexcom-appen ([Läsare för aviseringar](#DexcomG6-notification-reader))                                |
| Dexcom Stelo    |                               xDrip (**Direct, Native**), <br/>Dexcom-appen ([Läsare för aviseringar](#DexcomG7-notification-reader))                                |
| Libre 2/2+ (EU) |                                   xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** utan xDrip, eller **Patched Libre** med xDrip)                                    |
| Libre 2/2+/3/3+ |                                                Juggluco (**xDrip broadcast** utan xDrip, eller **Patched Libre** med xDrip)                                                |
| Syai, Ottai     |                   Appen Syai eller Ottai (källan **Syai/Ottai** eller **Läsare för aviseringar**), <br/>Juggluco (**xDrip broadcast** utan xDrip)                    |

**Obs! Följeslagarappar (Companion) i xDrip, Medtronic, Eversense och alla andra sensorer är inte pålitliga BG-källor.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Vissa källor som behöver en internetanslutning kan också vara pålitliga:
- **Dexcom Share follower** i xDrip (alla Dexcom-sensorer)
- BG-källan **Nightscout** (**AAPSClient**, eller **AAPS** som följer din Nightscout-sida), när uppladdaren anger en av sensorerna ovan

Dessa källor **rekommenderas inte** för en sluten loop. När din telefon eller CGM-uppladdaren tappar anslutningen får **AAPS** inga **BG**-värden och kan inte loopa. Värdena kommer också sent, efter molntjänstens fördröjning. Använd när det går en CGM-app som skickar sina värden direkt till **AAPS** på telefonen (som i tabellen ovan).

Andra följarlägen (Nightscout follower eller Web follower i xDrip, CareLink follower, Nightscout i Juggluco) är aldrig pålitliga.
```
