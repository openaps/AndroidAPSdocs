(scenes)=
# Scènes (voorinstellingen voor situaties)

Een **scène** is een voorinstelling met een naam die **een groep acties in één keer uitvoert**. Bijvoorbeeld een voorinstelling *Slaap*, *Beweging/sport* of *Ziektedag* die met één tik je profiel wisselt, een tijdelijk streefdoel instelt, SMB aan- of uitzet en een Careportal-notitie toevoegt. Als je wilt, doet hij dat voor een vaste tijdsduur.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Wat is een scène

Je hoeft niet elke keer met de hand meerdere dingen te veranderen als een bekende situatie terugkomt. Je stelt ze één keer in als scène en zet die aan met één tik. Een scène kan elk van deze acties bevatten:

- **Profiel wissel** — wissel van profiel en/of verander het met een percentage (bijv. 70 %).
- **Tijdelijk streefdoel** — stel een tijdelijk streefdoel in (bijv. *Activiteit*, *Eet Binnenkort* of een eigen waarde).
- **SMB aan/uit** — zet super-microbolussen aan of uit zolang de scène actief is. De scène verandert je instelling **Sta SMB toe** niet: zolang de scène loopt, beslist de scène, en de instelling geldt weer als de scène eindigt.
- **Loopmodus** — verander de bedrijfsmodus (bijv. naar een voorzichtigere modus).
- **Careportal-notitie** — sla een gebeurtenis op (bijv. *Sport*, *Ziekte*), zodat deze in de grafiek en in Nightscout te zien is.

Een scène heeft ook een **tijdsduur** — een vaste tijd (minuten/uren/dagen) of *Onbeperkt (handmatig einde)* — en een **eindactie** die wordt uitgevoerd als de scène afloopt: een **melding**, of de scène kan **doorgaan** in een andere scène (bijvoorbeeld *Ziektedag → Beweging/sport*).

---

## Scènes beheren

Open **Beheren → Scènes** om je scènes te bekijken, te maken, te bewerken, aan of uit te zetten en de volgorde te veranderen.

![Het scherm voor het beheren van scènes](../images/v4/Scenes/scenes_list.png)

Elke scènekaart toont:

- een **selectievakje** om de scène aan of uit te zetten,
- een **pictogram** en een **naam**,
- een samenvatting — *“N acties, tijdsduur”* — en de **→ vervolgscène** als de scène doorgaat in een andere scène,
- en drie knoppen: **▶ activeren**, **✏️ bewerken**, **🗑️ verwijderen**.

Tik op de knop **+** om een nieuwe scène te maken.

---

## Een scène maken of bewerken

### Begin met een sjabloon

Om een scène te **maken**, tik je op de knop **+** in het scherm Scènes. De eerste stap is **Aanmaken op basis van een sjabloon**: kies een kant-en-klare scène voor een veelvoorkomende situatie — *Beweging/sport*, *Ziektedag*, *Ziektedag - overgeven*, *Slaap*, *Nacht na beweging/sport*, *Voor de maaltijd*, *Alcohol*, *Autorijden*, *Baden*, *Luteale fase*, *Warm Weer*, *Medische Procedure* — of begin met een *Blanco* scène. Elk sjabloon **vult de aanbevolen acties alvast in**. Je kunt alles aanpassen in de volgende stappen. Het sjabloon *Slaap* duurt bijvoorbeeld 8 uur en stelt een tijdelijk streefdoel in: het kiest je voorinstelling *Aangepast* als je die hebt, en anders kies je een voorinstelling in de stap *Tijdelijk streefdoel*.

![“Aanmaken op basis van een sjabloon” — kies een beginpunt](../images/v4/Scenes/templates_picker.png)

Nadat je een sjabloon hebt gekozen, wordt het doel ervan uitgelegd — *wanneer* en *waarom* je het gebruikt — voordat je verdergaat:

![De uitleg bij een sjabloon](../images/v4/Scenes/template_explanation.png)

### Ga stap voor stap door de acties

De rest van de editor is een korte wizard die je **stap voor stap** doorloopt. Elke stap is één soort actie met een schakelaar *“… opnemen in scène”*. Zet die alleen aan voor de acties die deze scène moet uitvoeren, en laat de rest uit.

![De scène-editor — de stap Profiel wissel](../images/v4/Scenes/scene_editor.png)

Ga door de stappen met **Volgende**/**Terug**: *Profiel wissel*, *Tijdelijk streefdoel*, *SMB*, *Loopmodus*, *Careportal-notitie*, daarna de **tijdsduur**, de **eindactie** (melding of doorgaan in een andere scène) en tot slot de **naam en het pictogram** van de scène. Sla op als je klaar bent. (Om een bestaande scène te **bewerken**, tik je op de knop **✏️** — je komt dan direct in deze stappen.)

Elke stap begint met een korte uitleg van wat de actie doet. Zo zien de stappen eruit, hier met het sjabloon *Beweging/sport*:

**Tijdelijk streefdoel** — voer de streefwaarde in. De knoppen **Streefdoel overnemen uit** eronder kopiëren het streefdoel van een van je voorinstellingen voor tijdelijke streefdoelen. De scène houdt zijn eigen waarde: als je de voorinstelling later wijzigt, verandert de scène niet.

![De stap Tijdelijk streefdoel](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — zet SMB aan of uit zolang de scène actief is:

![De stap SMB](../images/v4/Scenes/scene_editor_step4.png)

**Bedrijfsmodus** — verander als je wilt de loopmodus:

![De stap Bedrijfsmodus](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — het type gebeurtenis en de notitie die worden opgeslagen:

![De stap Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Tijdsduur** — hoe lang de scène actief blijft; 0 betekent tot je hem zelf beëindigt:

![De stap Tijdsduur](../images/v4/Scenes/scene_editor_step7.png)

**Vervolg scène** — als je wilt, de scène die begint als deze afloopt:

![De stap Vervolg scène](../images/v4/Scenes/scene_editor_followup.png)

**Scène** — de naam en het pictogram. Druk op **Voltooien** om op te slaan:

![De stap naam en pictogram](../images/v4/Scenes/scene_editor_step9.png)

---

## Een scène activeren

Activeer een scène vanuit de lijst **Scènes** (de knop **▶**) of vanuit het onderdeel **Scènes** in de navigatie onderaan. In het scherm **Scènes** van de navigatie onderaan toont elke scène dezelfde samenvatting als in de lijst Scènes. Het **potlood** bovenaan dit scherm opent **Beheren → Scènes**, waar je scènes maakt of bewerkt.

![Het scherm Scènes van de navigatie onderaan](../images/v4/Scenes/scenes_sheet.png)

Als [Bolus beveiliging](#Preferences-protection) aan staat, vraagt **AAPS** daarom voordat een scène start of stopt. Voor het wijzigen van een scène is in plaats daarvan [Instellingen beveiliging](#Preferences-settings-protection) nodig.

Voordat er iets wordt uitgevoerd, krijg je een **bevestiging** met precies wat de scène gaat doen. Zo kun je het controleren:

![Bevestiging bij het activeren van een scène, met de acties die erin zitten](../images/v4/Scenes/scene_confirmation.png)

Als de scène doorgaat in een andere scène, eindigt de bevestiging met **→** en de naam van die vervolgscène, op dezelfde manier als in de lijst Scènes.

Als je de scène start vanuit het onderdeel **Scènes** van de navigatie onderaan, is de bevestiging een eenvoudiger venster met dezelfde lijst acties. Druk op **OK** om te activeren:

![Bevestiging van een scène, gestart vanuit de navigatie onderaan](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Nadat je hebt bevestigd, worden de acties uitgevoerd. De **actieve scène** staat dan bovenaan het overzicht met een knop **Beëindig scène**. Als de scène doorgaat in een andere scène, noemt de banner ook die vervolgscène:

![De banner van de actieve scène op het overzicht, met de knop Beëindig scène](../images/v4/Scenes/scene_active_banner.png)

De acties van de scène blijven actief tot:

- de **tijdsduur** voorbij is (dan wordt de **eindactie** uitgevoerd — een melding, of doorgaan in de volgende scène), of
- je op **Beëindig scène** tikt om hem met de hand te beëindigen. Als de scène doorgaat in een andere scène, heb je twee keuzes: **Ga naar** de vervolgscène (de actieve scène stopt en de vervolgscène begint nu), of **Beëindig scène** (de actieve scène stopt en de vervolgscène begint niet).

Bij een scène zonder vervolg hoef je alleen te bevestigen:

![Venster Beëindig scène](../images/v4/Scenes/scene_end_dialog.png)

Als je een scène beëindigt, worden de wijzigingen die hij heeft gedaan **teruggedraaid** (bijvoorbeeld de profielwissel en het tijdelijk streefdoel die hij heeft gestart). Het venster **Beëindig scène** toont wat ongedaan wordt gemaakt, bijvoorbeeld *Tijdelijk streefdoel annuleren*, *Profielwijziging terugdraaien*, *SMB heractiveren* of *Tijdelijke loopmodus annuleren*. Careportal-invoer die de scène heeft gemaakt, blijft staan: het venster zegt dan *CarePortal-vermeldingen worden niet teruggedraaid*. De bevestiging vraagt *Scène "..." beëindigen en de wijzigingen ongedaan maken?* en toont wat ongedaan wordt gemaakt, één regel per wijziging: bijvoorbeeld *Tijdelijk streefdoel annuleren*, *Profielwijziging terugdraaien*, *SMB heractiveren* of *Tijdelijke loopmodus annuleren*. Careportal-notities blijven staan: de lijst eindigt dan met *CarePortal-vermeldingen worden niet teruggedraaid*. Je krijgt dezelfde bevestiging, of je de scène nu beëindigt via de banner op het hoofdscherm of via het scherm Scènes.

Zolang een scène actief is, blijft het scherm **Scènes** van de navigatie onderaan beschikbaar om een andere scène te starten:

![Het scherm Scènes terwijl een scène actief is](../images/v4/Scenes/scenes_sheet_active.png)

Als de tijdsduur vanzelf afloopt, worden de wijzigingen direct teruggedraaid en verandert de banner in **Scène beëindigd** met een knop **Negeren**. Negeren haalt alleen de banner van het scherm — de scène zelf is al voorbij. Automatiseringsregels en een vervolgscène gaan dus door zonder hierop te wachten.

(scenes-change-running)=
### De lopende scène wijzigen

Je hoeft een scène niet te beëindigen om hem aan te passen. Zolang een scène loopt, toont een kaart bovenaan het scherm **Scènes** wat hij nu doet: het **profielpercentage**, het **streefdoel**, **SMB** en de **eind**tijd. Om het scherm te openen, tik je op **Scènes** in de navigatie onderaan of tik je op de scènebanner op het hoofdscherm.

- Wijzig een waarde met **−** en **+**. Het profielpercentage verandert in stappen van 5. Een gewijzigde waarde wordt in de accentkleur getoond.
- Tik op **Toepassen**. Net als bij het starten van een scène krijg je een bevestiging die de wijziging opsomt voordat er iets wordt toegepast.
- **Einde** beëindigt de scène.

Een waarde die de scène niet instelt, toont wat nu geldt. Als je hem wijzigt, wordt hij deel van de scène en eindigt hij samen met de scène. Een scène zonder einde toont *Totdat de scène wordt beëindigd*: het einde kan niet worden verplaatst. Het einde wijzigen stuurt niets nieuws naar de pomp; een vervolgscène schuift mee met het nieuwe einde.

(scenes-ongoing)=
### De scène Actief

Als er geen scène loopt, heet de kaart bovenaan het scherm **Scènes** **Actief** (*Het profielpercentage, het streefdoel of SMB tijdelijk aanpassen*). Tik erop om hem te openen, stel de gewenste waarden en de eindtijd in en tik daarna op **Start**. Dit start een scène die alleen uit deze waarden bestaat:

- Hij wordt niet opgeslagen in je lijst met scènes.
- Hij heeft altijd een einde. De kaart stelt één uur vanaf nu voor; verplaats het einde zoals je nodig hebt.
- Zodra hij loopt, gedraagt hij zich als elke andere scène: je kunt hem wijzigen of beëindigen vanaf dezelfde kaart.

Door de scène Actief is de knop **Scènes** van de navigatie onderaan er ook als je nog geen scène hebt gemaakt.

(scenes-locks)=
### Wat je niet kunt wijzigen zolang een scène loopt

Een lopende scène is de eigenaar van het tijdelijke streefdoel en het profiel, zodat het einde van de scène kan terugdraaien wat de scène heeft ingesteld. Zolang een scène loopt:

- Een losse **profielwissel** of een los **tijdelijk streefdoel** wordt geweigerd, met de melding *Scène "…" is actief. Wijzig de instelling in de scène of beëindig de scène eerst.* Dit is hetzelfde vanaf de telefoon, **AAPSClient**, SMS-opdrachten en het horloge. Wijzig in plaats daarvan de waarde in de scène (zie hierboven), of beëindig de scène.
- Op het hoofdscherm opent een tik op het profiel of op het streefdoel het scherm **Scènes** in plaats van het scherm Profiel of Tijdelijk streefdoel.
- Een tijdelijk streefdoel **Hypo** is altijd toegestaan, en het beëindigen ervan ook. Zolang een tijdelijk streefdoel Hypo loopt, opent het streefdoel op het hoofdscherm zoals gewoonlijk het scherm Tijdelijk streefdoel.
- Een bolus met een tijdelijk streefdoel *Eet binnenkort* wordt nog steeds gegeven. Alleen het tijdelijke streefdoel wordt weggelaten, en de bevestiging zegt *Tijdelijk streefdoel niet ingesteld: scène ‘…’ is actief*.
- [Autotune](../AdvancedOptions/Autotune.md) houdt zijn afgestemde profiel, maar wacht met de profielwissel tot de scène is geëindigd.
- De **loopmodus** en de instelling **Sta SMB toe** zijn niet vergrendeld. Onder **Sta SMB toe** vertelt een opmerking je wanneer een scène over SMB beslist, bijvoorbeeld *Scène Sport schakelt SMB uit. Deze instelling wordt bij het beëindigen van de scène teruggezet.* Als een scène SMB uitzet, zegt het loopresultaat *SMB is uitgeschakeld door scène …*. Een scène kan SMB ook aanzetten, maar je leerdoelen, je pomp, de loopmodus en max IOB kunnen SMB nog steeds verbieden.

---

## Scènes starten vanuit Automatisering

Je hoeft een scène niet met de hand te starten — **Automatisering** kan dat voor je doen. Als je een actie toevoegt aan een automatiseringsregel (**Beheren → Automatisering**), heeft de actiekiezer een categorie **Scènes**:

- **Scène uitvoeren** — activeer een scène als de triggers van de regel afgaan (bijvoorbeeld op een vaste tijd, als je ergens aankomt, of als de glucose over een grens gaat).
- **Stop scène** — beëindig een scène voordat de duur afloopt, bijvoorbeeld als je een plaats verlaat. De actie beëindigt de geselecteerde scène alleen als dat de scène is die nu loopt, en start de vervolgscène niet.
- **Scène inschakelen** / **Scène uitschakelen** — maak een scène beschikbaar (of niet beschikbaar) zonder hem te activeren.

![De acties “Scènes” in de actiekiezer van Automatisering](../images/v4/Scenes/automation_scene_action.png)

Automatisering kan ook **reageren op** een scène: in de lijst met triggers staat een trigger **Scène**. Zo kan een regel alleen werken terwijl een bepaalde scène actief is. Samen met de **eindactie** van een scène (terugdraaien, melden of doorgaan in een andere scène) kunnen scènes zo automatisch beginnen, op elkaar volgen en eindigen.

Zolang een scène loopt, worden de Automatisering-acties die een tijdelijk streefdoel starten of stoppen, het profiel wisselen of het profielpercentage wijzigen niet uitgevoerd, omdat de scène de eigenaar van deze waarden is. Om één regel van de ene scène naar de volgende te laten wisselen, of na een scène een tijdelijk streefdoel in te stellen, zet je **Stop scène** als eerste in de lijst met acties van de regel — zie [de volgorde van de acties](#Automations-order-of-actions).

---

## Scènes met master/client en een horloge

De **scène die nu actief is, wordt gesynchroniseerd** met al je gekoppelde apparaten — activeer hem op één telefoon en de andere tonen hem ook.

Een gekoppelde **client** (**AAPSClient**) kan ook een scène activeren, wijzigen of beëindigen, en de scène Actief starten: het verzoek wordt naar de **master** gestuurd. De master maakt de bevestiging en past die toe op zijn eigen toestand. Hiervoor is de [rol](#client-master-control-roles) *Verzorger* of hoger nodig, en dezelfde **AAPS**-versie op beide telefoons. Zie [Master ↔ Client besturing](../RemoteFeatures/ClientMasterControl.md) voor hoe dat werkt.

(scenes-from-watch)=
### Vanaf een Wear OS-horloge

Scènes zijn beschikbaar op een **Wear OS-horloge** als **Scène-tegel**. Veeg naar de tegel **Scène** in de tegelcarrousel van je horloge (voeg hem eerst toe uit de tegellijst van de carrousel als hij er nog niet staat) en tik op de scène die je wilt starten:

![De Scène-tegel op een Wear OS-horloge](../images/v4/Scenes/scene_watch_tile.png)

De tegel heeft vier plaatsen. Standaard vult elke plaats zich **automatisch** met de volgende van je ingeschakelde scènes, in dezelfde volgorde als op de telefoon. Om zelf te kiezen, **druk je lang op de tegel** en open je de instellingen ervan: voor elk van de vier plaatsen kun je **Automatisch** houden, een **bepaalde scène** vastzetten, of **Geen** kiezen om de plaats leeg te laten. Een plaats met een scène die intussen is verwijderd of uitgeschakeld, toont **Niet beschikbaar** — kies er dan een andere scène voor.

Het horloge toont daarna een bevestiging — tik op **✓** om te activeren, of veeg terug om te annuleren:

![Een scène bevestigen op het horloge](../images/v4/Scenes/scene_watch_confirm.png)

Net als bij een client **maakt de master de bevestiging en voert hij de scène uit**. Het horloge stuurt alleen het verzoek door (via de client-telefoon, als het horloge aan een client is gekoppeld).

Zolang een scène loopt — of de banner **Scène beëindigd** nog op de telefoon staat — toont de tegel een knop **Einde** met de naam van de scène eronder. Tik erop om de actieve scène te beëindigen, of om de overgebleven banner weg te halen, direct vanaf je pols.

Als de lopende scène doorgaat in een andere scène, toont de tegel ook een knop **Overslaan** met de naam van de vervolgscène eronder. Dit zijn dezelfde twee keuzes als op de telefoon:

- **Einde** — de actieve scène stopt. De bevestiging zegt dat de vervolgscène niet zal beginnen.
- **Overslaan** — de actieve scène stopt en de vervolgscène begint nu. De bevestiging noemt beide scènes.

Het [Loop status-scherm](#WearOsSmartwatch-loop-status) van het horloge toont ook de actieve scène, de tijd die nog over is en de vervolgscène.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
