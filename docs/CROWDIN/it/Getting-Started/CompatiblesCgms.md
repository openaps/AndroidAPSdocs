# CGM compatibili

Questa sezione offre una panoramica dei **CGM/FGM** compatibili con **AAPS**.

*Suggerimento*: se riesci a vedere i tuoi dati di glicemia nell'app xDrip, in **AAPS** puoi scegliere xDrip come sorgente della **glicemia**.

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

* [Raccomandazioni generali](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Smoothing dei dati](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [Impostazioni di xDrip](../CompatibleCgms/xDrip.md)
* [Nightscout come Sorgente Glicemia](../CompatibleCgms/CgmNightscoutUpload.md): puoi usare Nightscout come sorgente glicemia per l'erogazione di insulina a ciclo chiuso, ma **questo metodo è sconsigliato**, perché dipende da una connessione stabile ai dati mobili o al Wi-Fi. Significa che **AAPS** riceve i dati del tuo **CGM** solo quando sei online e connesso al tuo sito Nightscout. Per una configurazione più affidabile, è molto meglio usare un CGM con trasmissione locale dal ricevitore a **AAPS** (come nell'elenco qui sotto).

| CGM                                                                                                                  | [Sorgenti Glicemia](#Config-Builder-bg-source) disponibili                                                                                     |
| -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                                           | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) o [Lettore Notifiche](#DexcomG7-notification-reader)     |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                                         | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) o [Lettore Notifiche](#DexcomG7-notification-reader)            |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                                        | [xDrip](../CompatibleCgms/xDrip.md) o [Lettore Notifiche](#DexcomG7-notification-reader)                                                       |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                                           | BYODA, [xDrip](../CompatibleCgms/xDrip.md) o [Lettore Notifiche](#DexcomG6-notification-reader)                                                |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                                          | [xDrip](../CompatibleCgms/xDrip.md) o [Lettore Notifiche](#DexcomG6-notification-reader)                                                       |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                                            | [Juggluco](../CompatibleCgms/Juggluco.md) (con o senza xDrip)                                                                                  |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                                            | [xDrip](../CompatibleCgms/xDrip.md) (solo UE) o [Juggluco](../CompatibleCgms/Juggluco.md) (con o senza xDrip)                                  |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                               | [xDrip](../CompatibleCgms/xDrip.md) (Diabox invia le sue letture tramite la sorgente xDrip), Glimp o Tomato (MiaoMiao). Serve un trasmettitore |
| [Eversense](../CompatibleCgms/Eversense.md)                                                                          | [xDrip](../CompatibleCgms/xDrip.md), app ESEL/Eversense modificata (patched) o Lettore Notifiche                                               |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                                | [xDrip](../CompatibleCgms/xDrip.md) oppure MM640g + app 600SeriesAndroidUploader                                                               |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                              | App PocTech                                                                                                                                    |
| Glunovo                                                                                                              | App Glunovo                                                                                                                                    |
| Intelligo                                                                                                            | App Intelligo                                                                                                                                  |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                                        | Syai/Ottai (con l'app Ottai o Syai Tag)                                                                                                        |
| Sibionics CGM                                                                                                        | [Juggluco](../CompatibleCgms/Juggluco.md) oppure App SI (con l'App SI modificata o con l'app Sibionics)                                        |
| Sinocare                                                                                                             | App Sino (con l'App Sino modificata)                                                                                                           |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                                   | App MicroTech CGM                                                                                                                              |
| [Instara](../CompatibleCgms/Instara.md)                                                                              | Instara (con l'app Instara)                                                                                                                    |
| [CareSens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                                          | App xDrip Companion oppure [Juggluco](../CompatibleCgms/Juggluco.md)                                                                           |
| Qualsiasi CGM la cui app ufficiale mostra il valore della glicemia in una notifica (Dexcom, Medtronic, Eversense, …) | Lettore Notifiche                                                                                                                              |

(GettingStarted-TrustedBGSource)=

## Sorgenti di dati glicemia affidabili

I **CGM** approvati dagli enti regolatori per i sistemi commerciali ibridi a ciclo chiuso sono considerati sorgenti di dati **glicemia** affidabili.

Perché **AAPS** li riconosca correttamente, l'app che invia le letture della **glicemia** deve fornire anche le informazioni sul sensore.

Le sorgenti di dati affidabili permettono sempre l'erogazione di **SMB**.

**AAPS** controlla il sensore indicato nell'ultima lettura di **glicemia** ricevuta, qualunque sia la sorgente **glicemia** che l'ha inviata. Dopo che hai cambiato la sorgente della **glicemia**, le impostazioni **SMB** "sempre" compaiono solo quando è arrivata la prima lettura dalla nuova sorgente.

| Sensore         |                                                                               App CGM                                                                                |
| --------------- |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                            BYODA, xDrip (**Direct, Native**), <br/>app Dexcom ([Lettore Notifiche](#DexcomG6-notification-reader))                             |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** senza xDrip), <br/>app Dexcom ([Lettore Notifiche](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** senza xDrip), <br/>app Dexcom ([Lettore Notifiche](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                                xDrip (**Direct, Native**), <br/>app Dexcom ([Lettore Notifiche](#DexcomG6-notification-reader))                                |
| Dexcom Stelo    |                                xDrip (**Direct, Native**), <br/>app Dexcom ([Lettore Notifiche](#DexcomG7-notification-reader))                                |
| Libre 2/2+ (UE) |                               xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** senza xDrip, oppure **Patched Libre** con xDrip)                                |
| Libre 2/2+/3/3+ |                                            Juggluco (**xDrip broadcast** senza xDrip, oppure **Patched Libre** con xDrip)                                            |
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
