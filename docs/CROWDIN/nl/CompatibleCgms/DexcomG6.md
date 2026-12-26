# Dexcom G6 en ONE

## Algemeen

-   Volg de algemene aanbevelingen voor CGM-hygiëne en het plaatsen van de sensor [hier](../CompatibleCgms/GeneralCGMRecommendation.md).

## Algemene tips voor loopen met G6 en ONE

- Recente zenders heten Firefly. Sensoren kunnen niet opnieuw gestart worden zonder de zender te verwijderen. De zender zelf kan niet gereset worden. Deze zenders maken ook geen ruwe data.

- Als je sensoren opnieuw start, zorg dan dat je klaar bent om te kalibreren en let goed op afwijkingen.

- Pre-soaken van de G6/ONE met fabriekskalibratie geeft waarschijnlijk afwijkende resultaten. Wanneer je Pre-soakt is het waarschijnlijk het beste om de sensor te kalibreren.

Lees meer in het [artikel](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/) van Tim Street op [www.diabettech.com](https://www.diabettech.com).

## Wanneer je de G6 of ONE gebruikt met xDrip

- Als je dat nog niet gedaan hebt: download [xDrip](https://github.com/NightscoutFoundation/xDrip) en pas de instellingen aan volgens de [pagina met xDrip-instellingen](../CompatibleCgms/xDrip.md).
- Selecteer xDrip in [**Configuratie → BG bron**](#Config-Builder-bg-source).
- De zenders van de Dexcom G6 en ONE kunnen tegelijk verbonden zijn met de Dexcom-ontvanger (of de t:slim-pomp) en met één app op je telefoon.
- Als je xDrip als ontvanger gebruikt, verwijder dan eerst de Dexcom-app. **Je kunt xDrip en de Dexcom-app niet tegelijk met de zender verbinden!**
- Als je Clarity nodig hebt en ook de alarmen van xDrip wilt gebruiken, gebruik dan de [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (alleen G6) met lokale broadcast naar xDrip.
- Je kunt xDrip ook gebruiken als companion app van de officiële Dexcom-app, maar dan kunnen de BG-waarden later binnenkomen. Wil je de notificaties van de Dexcom-app zonder xDrip lezen, als vertrouwde gegevensbron, gebruik dan de [Notificatielezer](#DexcomG6-notification-reader).
- Met de huidige zenders gebruikt xDrip altijd het [eigen algoritme van de zender](https://navid200.github.io/xDrip/docs/Native-Algorithm.html); er is geen reden om dit uit te zetten. [Preventieve herstarts](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) werken alleen bij oude zenders (firmware 1.6.5.25 of ouder). Daar zijn ze nodig om te voorkomen dat de sensor na 10 dagen stopt. Recente (Firefly) zenders negeren ze. Lees [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) voordat je een herstart probeert.
- Alles over de sensor en de zender zelf staat op de [xDrip Dexcom-pagina](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Wanneer je de G6 gebruikt met de Build Your Own Dexcom App

```{admonition} Old app version
:class: warning
Dexcom BYODA is nu een zeer oude versie van de app en kan niet bijgewerkt worden.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) ondersteunt lokale broadcast naar AAPS en/of xDrip

-   Met deze app kun je jouw Dexcom G6 gebruiken met elke Android smartphone.
-   Verwijder de originele Dexcom-app of de aangepaste Dexcom-app als je een van die apps eerder gebruikte (**stop niet** de sensor die nu loopt)
-   Installeer de gedownloade apk
-   Voer de sensorcode en het serienummer van de zender in de aangepaste app in.
-   Ga in de instellingen van de telefoon naar apps > Dexcom G6 > machtigingen > extra machtigingen en tik op 'Access Dexcom app'.
-   Na korte tijd moet BYODA het signaal van de zender oppikken.

### Instellingen voor AAPS

-   Selecteer **BYODA** in [**Configuratie → BG bron**](#Config-Builder-bg-source).

-   Als je geen waarden ontvangt, selecteer dan een andere gegevensbron en selecteer daarna opnieuw **BYODA**. Dan vraagt AAPS om de machtigingen om de verbinding tussen AAPS en de BYODA-broadcast te maken.

### Instellingen voor xDrip

-   Selecteer '640G/Eversense' als gegevensbron.
-   Het commando 'start sensor' moet in xDrip uitgevoerd worden om waarden te ontvangen. Dit heeft geen invloed op je huidige sensor, die door de Build Your Own Dexcom App wordt bestuurd.

(DexcomG6-notification-reader)=
## Wanneer je de G6 of ONE gebruikt met de Notificatielezer

De officiële Dexcom G6- of ONE-app blijft met de zender verbonden. **AAPS** leest de glucosewaarde direct uit de notificatie van de Dexcom-app, zonder een andere app ertussen.

```{admonition} Trusted data source
:class: note
Metingen van de Dexcom G6- en ONE-apps zijn een [vertrouwde bron van BG-gegevens](#GettingStarted-TrustedBGSource): SMB's kunnen altijd toegestaan worden.
```

Vergeleken met BYODA of xDrip heeft de Notificatielezer beperkingen:

- **Geen trendpijl van de app**: **AAPS** berekent de trend zelf uit je metingen van de laatste 4 tot 15 minuten. Direct na een onderbreking heeft een meting geen trendpijl.
- **Geen aanvulling achteraf (backfill)**: metingen die zijn gemist terwijl de telefoon uit stond of buiten bereik was, gaan verloren.
- Elke meting krijgt de tijd waarop de notificatie verscheen, niet de exacte tijd van de sensormeting.
- Alleen waarden tussen 40 en 405 mg/dl (2,2 en 22,5 mmol/l) worden gelezen. "LOW" en "HIGH" worden niet gelezen.

### De Dexcom-app instellen

-   Houd de Dexcom-app geïnstalleerd en verbonden met de zender.
-   Zorg dat de Dexcom-app de actuele glucosewaarde in de notificatie toont. De notificaties moeten zichtbaar blijven: zet ze niet op stil en verberg ze niet.
-   Gebruik in de Dexcom-app dezelfde glucose-eenheden (mg/dl of mmol/l) als in **AAPS**. Anders kan **AAPS** de waarde niet lezen.

### Configuratie in AAPS

-   Selecteer **Notificatielezer** in [**Configuratie → BG bron**](#Config-Builder-bg-source) en bevestig de wijziging.

    ![BG bron: Notificatielezer geselecteerd](../images/NotificationReader_BgSource.png)

-   Terug op het hoofdscherm toont **AAPS** **Vereiste machtigingen**. Tik naast **Toegang tot notificaties** op **Toestaan**.

    ![Vereiste machtigingen: Toegang tot notificaties](../images/NotificationReader_Permissions.png)

-   Android opent de lijst voor toegang tot meldingen (de naam hangt af van je Android-versie, bijvoorbeeld *Meldingen lezen, beantwoorden en beheren*). Selecteer **AAPS**, zet **Toegang tot meldingen toestaan** aan en bevestig met **Toestaan**.

    ![Android vraagt om toegang tot meldingen toe te staan voor AAPS](../images/NotificationReader_AllowDialog.png)

    Android waarschuwt dat **AAPS** al je meldingen zou kunnen lezen. **AAPS** leest alleen de notificaties van ondersteunde CGM-apps en negeert alle andere.

    ![Toegang tot meldingen toegestaan voor AAPS](../images/NotificationReader_AccessOn.png)

-   Als **Toegang tot meldingen toestaan** grijs is (*Beheerd door beperkte instelling*), blokkeert Android dit omdat **AAPS** niet uit de Play Store is geïnstalleerd. Open de app-info van **AAPS** (druk lang op het **AAPS**-pictogram > **App-info**), tik rechtsboven op het menu met de drie puntjes en selecteer **Beperkte instellingen toestaan**. Ga dan terug naar het scherm voor toegang tot meldingen en sta de toegang toe.
-   Metingen verschijnen in **AAPS** als de Dexcom-app een nieuwe waarde toont.

```{warning}
Als de notificatie van de Dexcom-app meer dan één glucosegetal toont, of geen, slaat **AAPS** die notificatie over.
```


(DexcomG6-troubleshooting-g6)=
## Probleemoplossing G6 en ONE

### Probleemoplossing specifiek voor Dexcom G6/ONE

-   Scrol omlaag naar **Troubleshooting** [hier](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### Algemene probleemoplossing

Algemene probleemoplossing voor CGM's vind je [hier](#general-cgm-troubleshooting).

### Nieuwe zender met lopende sensor

Als je de zender wilt wisselen tijdens een lopende sensorsessie, kun je proberen de zender te verwijderen zonder de sensorhouder te beschadigen. Een video vind je [hier](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). Als je in plaats daarvan kiest voor [deze oplossing](https://youtu.be/tx-kTsrkNUM), moet je voorzichtig zijn om met de strip de [contacten van de sensor niet te beschadigen](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html).
