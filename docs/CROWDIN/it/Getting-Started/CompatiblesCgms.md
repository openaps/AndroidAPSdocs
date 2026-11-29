# CGM compatibili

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
../CompatibleCgms/Caresens.md
```

* [Raccomandazioni generali](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Smoothing dei dati](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [xDrip Settings](../CompatibleCgms/xDrip.md)
* [Nightscout as BG Source](../CompatibleCgms/CgmNightscoutUpload.md): While it's possible to use Nightscout as a BG source for closed-loop insulin delivery, **this method is not recommended** due to its reliance on stable mobile data or Wi-Fi connectivity. This means your **CGM** data would only be received by **AAPS** when you have an online connection to your Nightscout site. For a more reliable setup, using a CGM with local broadcast from the receiver (as listed below) to **AAPS** is a much better option.

| CGM                                                                                                    | Available [BG Sources](#Config-Builder-bg-source)                                                                                              |
| ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                             | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) o [Lettore Notifiche](#DexcomG7-notification-reader)     |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                           | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) o [Lettore Notifiche](#DexcomG7-notification-reader)            |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                          | [xDrip](../CompatibleCgms/xDrip.md) o [Lettore Notifiche](#DexcomG7-notification-reader)                                                       |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                             | BYODA, [xDrip](../CompatibleCgms/xDrip.md) o [Lettore Notifiche](#DexcomG6-notification-reader)                                                |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                            | [xDrip](../CompatibleCgms/xDrip.md) o [Lettore Notifiche](#DexcomG6-notification-reader)                                                       |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                              | [Juggluco](../CompatibleCgms/Juggluco.md) (con o senza xDrip)                                                                                  |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                              | [xDrip](../CompatibleCgms/xDrip.md) (solo UE) o [Juggluco](../CompatibleCgms/Juggluco.md) (con o senza xDrip)                                  |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                 | [xDrip](../CompatibleCgms/xDrip.md) (Diabox invia le sue letture tramite la sorgente xDrip), Glimp o Tomato (MiaoMiao). Serve un trasmettitore |
| [Eversense](../CompatibleCgms/Eversense.md)                                                            | [xDrip](../CompatibleCgms/xDrip.md), ESEL/Eversense patched App or Notification Reader                                                         |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                  | [xDrip](../CompatibleCgms/xDrip.md) or MM640g + 600SeriesAndroidUploader App                                                                   |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                | App PocTech                                                                                                                                    |
| Glunovo                                                                                                | App Glunovo                                                                                                                                    |
| Intelligo                                                                                              | App Intelligo                                                                                                                                  |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                          | Syai/Ottai (con l'app Ottai o Syai Tag)                                                                                                        |
| Sibionics CGM                                                                                          | [Juggluco](../CompatibleCgms/Juggluco.md) or SI App (with the patched SI App or the Sibionics App)                                             |
| Sinocare                                                                                               | Sino App (with the patched Sino App)                                                                                                           |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                     | App MicroTech CGM                                                                                                                              |
| Instara                                                                                                | Instara (con l'app Instara)                                                                                                                    |
| [CareSens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                            | xDrip Companion App or [Juggluco](../CompatibleCgms/Juggluco.md)                                                                               |
| Any CGM whose official app shows the glucose value in a notification (Dexcom, Medtronic, Eversense, …) | Lettore Notifiche                                                                                                                              |

(GettingStarted-TrustedBGSource)=

## Trusted BG data sources

Regulatory approved **CGM**s for commercial hybrid closed loop systems are considered trusted **BG** data sources.

In order for **AAPS** to correctly identify them, the app sending **BG** readings must be able to provide sensor information.

Trusted data sources allow **SMB** delivery, all the time.

**AAPS** controlla il sensore indicato nell'ultima lettura di **glicemia** ricevuta, qualunque sia la sorgente **glicemia** che l'ha inviata. Dopo che hai cambiato la sorgente della **glicemia**, le impostazioni **SMB** "sempre" compaiono solo quando è arrivata la prima lettura dalla nuova sorgente.

| Sensore         |                                                                               App CGM                                                                                |
| --------------- |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                            BYODA, xDrip (**Direct, Native**), <br/>app Dexcom ([Lettore Notifiche](#DexcomG6-notification-reader))                             |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** senza xDrip), <br/>app Dexcom ([Lettore Notifiche](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** senza xDrip), <br/>app Dexcom ([Lettore Notifiche](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                                xDrip (**Direct, Native**), <br/>app Dexcom ([Lettore Notifiche](#DexcomG6-notification-reader))                                |
| Dexcom Stelo    |                                xDrip (**Direct, Native**), <br/>app Dexcom ([Lettore Notifiche](#DexcomG7-notification-reader))                                |
| Libre 2/2+ (EU) |                               xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** senza xDrip, oppure **Patched Libre** con xDrip)                                |
| Libre 2/2+/3/3+ |                                            Juggluco (**xDrip broadcast** without xDrip, or **Patched Libre** with xDrip)                                             |
| Syai, Ottai     |                      App Syai o Ottai (sorgente **Syai/Ottai** o **Lettore Notifiche**), <br/>Juggluco (**xDrip broadcast** senza xDrip)                       |

**Nota: le app xDrip Companion, Medtronic, Eversense e tutti gli altri sensori non sono sorgenti di dati affidabili.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Anche alcune sorgenti che richiedono una connessione a internet possono essere affidabili:
- xDrip **Dexcom Share follower** (qualsiasi sensore Dexcom)
- la sorgente glicemia **Nightscout** (**AAPSClient**, o **AAPS** che segue il tuo sito Nightscout), quando l'uploader indica uno dei sensori qui sopra

Queste sorgenti **non sono consigliate** per un ciclo chiuso. Quando il tuo telefono o l'uploader del CGM perde la connessione, **AAPS** non riceve letture di **glicemia** e non può fare il loop. Inoltre le letture arrivano tardi, a causa del ritardo del servizio cloud. Quando possibile, usa un'app CGM che invia le sue letture ad **AAPS** direttamente sul telefono (come nella tabella qui sopra).

Le altre modalità follower (xDrip Nightscout o Web follower, CareLink follower, Juggluco Nightscout) non sono mai affidabili.
```
