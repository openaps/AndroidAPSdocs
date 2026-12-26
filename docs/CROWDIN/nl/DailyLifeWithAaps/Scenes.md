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
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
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

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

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

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Het scherm Scènes terwijl een scène actief is](../images/v4/Scenes/scenes_sheet_active.png)

Als de tijdsduur vanzelf afloopt, worden de wijzigingen direct teruggedraaid en verandert de banner in **Scène beëindigd** met een knop **Negeren**. Negeren haalt alleen de banner van het scherm — de scène zelf is al voorbij. Automatiseringsregels en een vervolgscène gaan dus door zonder hierop te wachten.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Scènes starten vanuit Automatisering

Je hoeft een scène niet met de hand te starten — **Automatisering** kan dat voor je doen. Als je een actie toevoegt aan een automatiseringsregel (**Beheren → Automatisering**), heeft de actiekiezer een categorie **Scènes**:

- **Scène uitvoeren** — activeer een scène als de triggers van de regel afgaan (bijvoorbeeld op een vaste tijd, als je ergens aankomt, of als de glucose over een grens gaat).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Scène inschakelen** / **Scène uitschakelen** — maak een scène beschikbaar (of niet beschikbaar) zonder hem te activeren.

![De acties “Scènes” in de actiekiezer van Automatisering](../images/v4/Scenes/automation_scene_action.png)

Automatisering kan ook **reageren op** een scène: in de lijst met triggers staat een trigger **Scène**. Zo kan een regel alleen werken terwijl een bepaalde scène actief is. Samen met de **eindactie** van een scène (terugdraaien, melden of doorgaan in een andere scène) kunnen scènes zo automatisch beginnen, op elkaar volgen en eindigen.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scènes met master/client en een horloge

De **scène die nu actief is, wordt gesynchroniseerd** met al je gekoppelde apparaten — activeer hem op één telefoon en de andere tonen hem ook.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Zie [Master ↔ Client besturing](../RemoteFeatures/ClientMasterControl.md) voor hoe dat werkt.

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
