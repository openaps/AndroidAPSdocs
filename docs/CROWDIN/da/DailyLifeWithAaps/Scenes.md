(scenes)=
# Scener (forudindstillinger til situationer)

En **scene** er en forudindstilling med et navn, som udfører **flere handlinger på én gang** — f.eks. en forudindstilling til *Søvn*, *Motion* eller *Sygedag*, som skifter din profil, sætter et midlertidigt mål, slår SMB til eller fra og tilføjer et Careportal-notat med et enkelt tryk, eventuelt i en bestemt periode.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Hvad er en scene

I stedet for at ændre flere ting manuelt, hver gang en situation gentager sig, sætter du dem op én gang som en scene og aktiverer den med ét tryk. En scene kan samle alle disse handlinger:

- **Profilskift** — skift profil og/eller juster den med en procent (f.eks. 70%).
- **Midlertidigt mål** — sæt et midlertidigt mål (f.eks. *Aktivitet*, *Spiser snart* eller en brugerdefineret værdi).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Loop-tilstand** — skift loop-tilstand (f.eks. til en mere forsigtig tilstand).
- **Careportal-notat** — registrer en hændelse (f.eks. *Motion*, *Sygdom*), så den vises på grafen og i Nightscout.

En scene har også en **varighed** — en fast tid (minutter/timer/dage) eller *Ubegrænset (manuel afslutning)* — og en **sluthandling**, som udføres, når scenen slutter: enten en **notifikation**, eller scenen kan **kædes** sammen med en anden scene (f.eks. *Sygedag → Motion*).

---

## Administrer scener

Åbn **Administrer → Scener** for at se, oprette, redigere, aktivere/deaktivere og ændre rækkefølgen af dine scener.

![Skærmen til at administrere scener](../images/v4/Scenes/scenes_list.png)

Hvert scenekort viser:

- et **afkrydsningsfelt** til at aktivere/deaktivere scenen,
- et **ikon** og et **navn**,
- et resumé — *»N handlinger, varighed«* — og **→ kædet scene**, hvis scenen er kædet sammen med en anden,
- og tre knapper: **▶ aktiver**, **✏️ rediger**, **🗑️ slet**.

Tryk på knappen **+** for at oprette en ny scene.

---

## Opret eller rediger en scene

### Start fra en skabelon

For at **oprette** en scene skal du trykke på knappen **+** på skærmen Scener. Det første trin er **Start fra skabelon**: vælg en færdig scene til en almindelig situation — *Motion*, *Sygedag*, *Sygedag — opkast*, *Søvn*, *Nat efter motion*, *Før måltid*, *Alkohol*, *Bilkørsel*, *Badning*, *Lutealfase*, *Varmt vejr*, *Medicinsk indgreb* — eller start fra en *Tom* scene. Hver skabelon **udfylder de anbefalede handlinger på forhånd**, og du kan justere alt i de følgende trin. For eksempel varer skabelonen *Søvn* 8 timer og sætter et midlertidigt mål: den vælger dit *brugerdefinerede* forvalg for midlertidigt mål, hvis du har et, ellers vælger du et forvalg i trinnet *Midlertidigt mål*.

![»Start fra skabelon« — vælg et udgangspunkt](../images/v4/Scenes/templates_picker.png)

Når du har valgt en skabelon, bliver dens formål forklaret — *hvornår* og *hvorfor* du skal bruge den — før du fortsætter:

![Forklaring af en skabelon](../images/v4/Scenes/template_explanation.png)

### Gå igennem handlingerne

Resten af editoren er en kort guide, som går **trin for trin**. Hvert trin er én type handling med en kontakt *»Medtag … i scenen«* — slå den kun til for de handlinger, som scenen skal udføre, og lad resten være slået fra.

![Sceneeditoren — trinnet Profilskift](../images/v4/Scenes/scene_editor.png)

Gå igennem trinnene med **Næste**/**Tilbage**: *Profilskift*, *Midlertidigt mål*, *SMB*, *Loop-tilstand*, *Careportal-notat*, derefter **varigheden**, **sluthandlingen** (notifikation eller kæde til en anden scene) og til sidst scenens **navn og ikon**. Gem, når du er færdig. (For at **redigere** en eksisterende scene skal du trykke på dens knap **✏️** — så kommer du direkte ind i disse trin.)

Hvert trin starter med en kort forklaring af, hvad handlingen gør. Trinnene ser sådan ud, her med skabelonen *Motion*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Trinnet Midlertidigt mål](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — aktiver eller deaktiver SMB, mens scenen er aktiv:

![Trinnet SMB](../images/v4/Scenes/scene_editor_step4.png)

**Loop-tilstand** — skift eventuelt loop-tilstand:

![Trinnet Loop-tilstand](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — den type hændelse og det notat, der skal registreres:

![Trinnet Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Varighed** — hvor længe scenen er aktiv; 0 betyder, indtil du selv afslutter den:

![Trinnet Varighed](../images/v4/Scenes/scene_editor_step7.png)

**Opfølgende scene** — eventuelt den scene, der starter, når denne slutter:

![Trinnet Opfølgende scene](../images/v4/Scenes/scene_editor_followup.png)

**Scene** — navnet og ikonet. Tryk på **Afslut** for at gemme:

![Trinnet med navn og ikon](../images/v4/Scenes/scene_editor_step9.png)

---

## Aktiver en scene

Aktiver en scene fra listen **Scener** (knappen **▶**) eller fra punktet **Scener** i den nederste navigation. I arket **Scener** i den nederste navigation viser hver scene det samme resumé som i listen Scener, og **blyanten** øverst i arket åbner **Administrer → Scener**, hvor du kan oprette eller redigere dine scener.

![Arket Scener i den nederste navigation](../images/v4/Scenes/scenes_sheet.png)

Hvis [Bolusbeskyttelse](#Preferences-protection) er slået til, beder **AAPS** om den, før en scene starter eller slutter. For at ændre en scene skal du i stedet bruge [Beskyttelse af indstillinger](#Preferences-settings-protection).

Før noget bliver udført, får du en **bekræftelse**, som viser præcis, hvad scenen vil gøre, så du kan kontrollere det:

![Bekræftelse af aktivering af en scene med listen over de samlede handlinger](../images/v4/Scenes/scene_confirmation.png)

Hvis scenen er kædet sammen med en anden, slutter bekræftelsen med **→** og navnet på den opfølgende scene, på samme måde som i listen Scener.

Når du starter scenen fra punktet **Scener** i den nederste navigation, er bekræftelsen en enklere dialog med den samme liste over handlinger. Tryk på **OK** for at aktivere:

![Bekræftelse af scenen, når den startes fra den nederste navigation](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Når du har bekræftet, bliver handlingerne udført, og den **aktive scene** vises øverst i oversigten med knappen **Afslut scene**. Hvis scenen er kædet sammen med en anden, viser banneret også navnet på den opfølgende scene:

![Banneret for den aktive scene i oversigten med knappen Afslut scene](../images/v4/Scenes/scene_active_banner.png)

Scenens handlinger gælder, indtil:

- dens **varighed** slutter (**sluthandlingen** udføres — en notifikation, eller den næste scene i kæden starter), eller
- du trykker på **Afslut scene** for at afslutte den manuelt. Hvis scenen er kædet sammen med en anden, får du to valg: **Spring til** den opfølgende scene (den aktive scene slutter, og den opfølgende scene starter nu) eller **Afslut scene** (den aktive scene slutter, og den opfølgende scene starter ikke).

En scene uden opfølgende scene beder dig kun om at bekræfte:

![Dialogen Afslut scene](../images/v4/Scenes/scene_end_dialog.png)

Når en scene afsluttes, bliver de ændringer, den har lavet, **fortrudt** (f.eks. det profilskift og det midlertidige mål, som scenen startede). Dialogen **Afslut scene** viser, hvad der bliver fortrudt, f.eks. *Annuller midlertidigt mål*, *Fortryd profilskift*, *Aktiver SMB igen* eller *Annuller ændring af loop-tilstand*. Careportal-poster, som scenen har lavet, bliver: dialogen siger så *Careportal-poster bliver ikke fortrudt*. Bekræftelsen spørger *Afslut scene "..." og fortryd ændringer?* og viser, hvad der bliver fortrudt, én linje pr. ændring: f.eks. *Annuller midlertidigt mål*, *Fortryd profilskift*, *Aktiver SMB igen* eller *Annuller ændring af loop-tilstand*. Careportal-poster bliver: listen slutter så med *Careportal-poster bliver ikke fortrudt*. Du får den samme bekræftelse, uanset om du afslutter scenen fra banneret på hovedskærmen eller fra skærmen Scener.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Arket Scener, mens en scene er aktiv](../images/v4/Scenes/scenes_sheet_active.png)

Når varigheden selv løber ud, bliver ændringerne fortrudt med det samme, og banneret skifter til **Scene afsluttet** med knappen **Afvis**. Når du afviser, fjernes kun banneret fra skærmen — selve scenen er allerede slut, så automatiseringsregler og en kædet scene fortsætter uden at vente på det.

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

## Start scener fra Automatisering

En scene behøver ikke at blive startet manuelt — **Automatisering** kan starte den for dig. Når du tilføjer en handling til en automatiseringsregel (**Administrer → Automatisering**), har listen over handlinger en kategori **Scener**:

- **Kør scene** — aktiver en scene, når reglens udløsere bliver opfyldt (f.eks. på et bestemt tidspunkt, når du kommer til et bestemt sted, eller når glukose krydser en grænse).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Aktiver scene** / **Deaktiver scene** — gør en scene tilgængelig (eller ikke tilgængelig) uden at aktivere den.

![Handlingerne »Scener« i listen over handlinger i Automatisering](../images/v4/Scenes/automation_scene_action.png)

Automatisering kan også **reagere på** en scene: listen over udløsere har udløseren **Scene**, så en regel kun kører, mens en bestemt scene er aktiv. Sammen med en scenes **sluthandling** (fortryd, giv besked eller kæd til en anden scene) kan scener på denne måde starte, følge efter hinanden og slutte automatisk.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scener med hovedenhed/klient og et ur

Den **aktuelt aktive scene bliver synkroniseret** på alle dine parrede enheder — aktiver den på én telefon, så viser de andre den også.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Se [Styring mellem hovedenhed ↔ klient (signeret fjernstyring)](../RemoteFeatures/ClientMasterControl.md) for at se, hvordan det virker.

(scenes-from-watch)=
### Fra et Wear OS-ur

Scener er tilgængelige på et **Wear OS-ur** som et **Scene-felt**. Swipe til feltet **Scene** i urets karrusel af felter (tilføj det først fra karrusellens liste over felter, hvis det ikke er der endnu), og tryk på den scene, du vil starte:

![Feltet Scene på et Wear OS-ur](../images/v4/Scenes/scene_watch_tile.png)

Feltet har fire pladser. Som standard bliver hver plads **automatisk** udfyldt med den næste af dine aktiverede scener, i den rækkefølge de har på telefonen. Hvis du selv vil vælge, så **tryk længe på feltet** og åbn dets indstillinger: for hver af de fire pladser kan du beholde **Automatisk**, fastgøre en **bestemt scene** eller vælge **Ingen** for at lade pladsen være tom. En plads, der er fastgjort til en scene, som siden er blevet slettet eller deaktiveret, viser **Ikke tilgængelig** — vælg en anden scene til pladsen.

Uret viser derefter en bekræftelse — tryk på **✓** for at aktivere, eller swipe tilbage for at annullere:

![Bekræftelse af en scene på uret](../images/v4/Scenes/scene_watch_confirm.png)

Ligesom på en klient er det **hovedenheden, der laver bekræftelsen og kører scenen**; uret sender kun anmodningen videre (via klienttelefonen, hvis uret er parret med en klient).

Mens en scene kører — eller dens banner **Scene afsluttet** stadig vises på telefonen — viser feltet knappen **Afslut** med navnet på scenen under den. Tryk på den for at afslutte den aktive scene eller for at fjerne det resterende banner, direkte fra dit håndled.

Hvis den kørende scene er kædet sammen med en anden, viser feltet også knappen **Spring over** med navnet på den opfølgende scene under den. Det er de samme to valg som på telefonen:

- **Afslut** — den aktive scene slutter. Bekræftelsen fortæller dig, at den opfølgende scene ikke vil starte.
- **Spring over** — den aktive scene slutter, og den opfølgende scene starter nu. Bekræftelsen viser navnene på begge scener.

Urets [skærm Loop-status](#WearOsSmartwatch-loop-status) viser også den aktive scene, den tid der er tilbage, og den opfølgende scene.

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
