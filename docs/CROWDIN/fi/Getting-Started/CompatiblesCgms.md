# Yhteensopivat CGM-järjestelmät

Tässä osiossa on lyhyt yleiskatsaus kaikista **AAPS**:n kanssa yhteensopivista **CGM/FGM**-järjestelmistä.

*Vinkki*: Jos pystyt näyttämään glukoositietosi xDrip-sovelluksessa, voit valita xDripin **verensokerilähteeksi** **AAPS**:ssä.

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

* [Yleisiä suosituksia](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Tietojen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [xDrip-asetukset](../CompatibleCgms/xDrip.md)
* [Nightscout verensokerilähteenä](../CompatibleCgms/CgmNightscoutUpload.md): Nightscoutia voi käyttää verensokerilähteenä closed loop -insuliinin annostelussa, mutta **tätä tapaa ei suositella**, koska se edellyttää vakaata mobiilidata- tai Wi-Fi-yhteyttä. Tällöin **AAPS** saa **CGM**-tietosi vain silloin, kun sinulla on verkkoyhteys Nightscout-sivustollesi. Luotettavampi ratkaisu on käyttää CGM-järjestelmää, jonka vastaanotin lähettää tiedot paikallisesti (broadcast) suoraan **AAPS**:ään (katso luettelo alla).

| CGM                                                                                                                           | Käytettävissä olevat [verensokerilähteet](#Config-Builder-bg-source)                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                                                    | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) tai [Ilmoitusten lukija](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                                                  | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) tai [Ilmoitusten lukija](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                                                 | [xDrip](../CompatibleCgms/xDrip.md) tai [Ilmoitusten lukija](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                                                    | BYODA, [xDrip](../CompatibleCgms/xDrip.md) tai [Ilmoitusten lukija](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                                                   | [xDrip](../CompatibleCgms/xDrip.md) tai [Ilmoitusten lukija](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                                                     | [Juggluco](../CompatibleCgms/Juggluco.md) (xDripin kanssa tai ilman)                                                                          |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                                                     | [xDrip](../CompatibleCgms/xDrip.md) (vain EU) tai [Juggluco](../CompatibleCgms/Juggluco.md) (xDripin kanssa tai ilman)                        |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                                        | [xDrip](../CompatibleCgms/xDrip.md) (Diabox lähettää lukemansa xDrip-lähteen kautta), Glimp tai Tomato (MiaoMiao). Tarvitaan lähetin          |
| [Eversense](../CompatibleCgms/Eversense.md)                                                                                   | [xDrip](../CompatibleCgms/xDrip.md), ESEL / muokattu (patched) Eversense-sovellus tai Ilmoitusten lukija                                      |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                                         | [xDrip](../CompatibleCgms/xDrip.md) tai MM640g + 600SeriesAndroidUploader-sovellus                                                            |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                                       | PocTech-sovellus                                                                                                                              |
| Glunovo                                                                                                                       | Glunovo-sovellus                                                                                                                              |
| Intelligo                                                                                                                     | Intelligo-sovellus                                                                                                                            |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                                                 | Syai/Ottai (Ottai- tai Syai Tag -sovelluksen kanssa)                                                                                          |
| Sibionics CGM                                                                                                                 | [Juggluco](../CompatibleCgms/Juggluco.md) tai SI App (muokatun (patched) SI App -sovelluksen tai Sibionics-sovelluksen kanssa)                |
| Sinocare                                                                                                                      | Sino App (muokatun (patched) Sino App -sovelluksen kanssa)                                                                                    |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                                            | MicroTech CGM -sovellus                                                                                                                       |
| [Instara](../CompatibleCgms/Instara.md)                                                                                       | Instara (Instara-sovelluksen kanssa)                                                                                                          |
| [Caresens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                                                   | xDrip Companion -sovellus tai [Juggluco](../CompatibleCgms/Juggluco.md)                                                                       |
| Mikä tahansa CGM-järjestelmä, jonka virallinen sovellus näyttää glukoosiarvon ilmoituksessa (Dexcom, Medtronic, Eversense, …) | Ilmoitusten lukija                                                                                                                            |

(GettingStarted-TrustedBGSource)=

## Luotetut verensokeritietojen lähteet

Kaupallisiin hybrid closed loop -järjestelmiin viranomaisten hyväksymät **CGM**-järjestelmät katsotaan luotetuiksi **verensokeritietojen** lähteiksi.

Jotta **AAPS** tunnistaa ne oikein, **verensokerilukemat** lähettävän sovelluksen on pystyttävä välittämään sensorin tiedot.

Luotetut tietolähteet sallivat **SMB**-annostelun aina.

**AAPS** tarkistaa sensorin, joka on nimetty viimeisimmässä sen vastaanottamassa **verensokerilukemassa**, riippumatta siitä, mikä **verensokerilähde** sen toimitti. Kun vaihdat **verensokerilähdettä**, **SMB**:n ”aina”-asetukset tulevat näkyviin vasta, kun ensimmäinen lukema uudesta lähteestä on saapunut.

| Sensori         |                                                                                 CGM-sovellus                                                                                 |
| --------------- |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                             BYODA, xDrip (**Direct, Native**), <br/>Dexcom-sovellus ([Ilmoitusten lukija](#DexcomG6-notification-reader))                              |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** ilman xDripiä), <br/>Dexcom-sovellus ([Ilmoitusten lukija](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** ilman xDripiä), <br/>Dexcom-sovellus ([Ilmoitusten lukija](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                                 xDrip (**Direct, Native**), <br/>Dexcom-sovellus ([Ilmoitusten lukija](#DexcomG6-notification-reader))                                 |
| Dexcom Stelo    |                                 xDrip (**Direct, Native**), <br/>Dexcom-sovellus ([Ilmoitusten lukija](#DexcomG7-notification-reader))                                 |
| Libre 2/2+ (EU) |                                  xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** ilman xDripiä tai **Patched Libre** xDripin kanssa)                                  |
| Libre 2/2+/3/3+ |                                              Juggluco (**xDrip broadcast** ilman xDripiä tai **Patched Libre** xDripin kanssa)                                               |
| Syai, Ottai     |                     Syai- tai Ottai-sovellus (**Syai/Ottai**-lähde tai **Ilmoitusten lukija**), <br/>Juggluco (**xDrip broadcast** ilman xDripiä)                      |

**Huomautus: xDrip Companion -sovellukset, Medtronic, Eversense ja kaikki muut sensorit eivät ole luotettuja tietolähteitä.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Myös jotkin internetyhteyttä tarvitsevat lähteet voivat olla luotettuja:
- xDrip **Dexcom Share follower** (mikä tahansa Dexcom-sensori)
- **Nightscout**-verensokerilähde (**AAPSClient** tai **AAPS**, joka seuraa Nightscout-sivustoasi), kun lähettävä sovellus nimeää jonkin yllä luetelluista sensoreista

Näitä lähteitä **ei suositella** closed loop -käyttöön. Kun puhelimesi tai CGM-tietoja lähettävä laite menettää yhteyden, **AAPS** ei saa **verensokerilukemia** eikä loop voi toimia. Lukemat saapuvat myös myöhässä, pilvipalvelun viiveen jälkeen. Käytä aina kun mahdollista CGM-sovellusta, joka lähettää lukemansa suoraan **AAPS**:lle samassa puhelimessa (kuten yllä olevassa taulukossa).

Muut seuraajatilat (xDrip Nightscout- tai Web follower, CareLink follower, Juggluco Nightscout) eivät ole koskaan luotettuja.
```
