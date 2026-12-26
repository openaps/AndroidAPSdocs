(scenes)=
# Scener (forhåndsinnstilte situasjoner)

En **scene** er en forhåndsinnstilling med navn som utfører **en pakke med handlinger på en gang** — for eksempel en *Søvn*-, *Trening*- eller *Sykedag*-innstilling som bytter profil, setter et midlertidig mål, slår SMB av eller på og legger til en merknad i helseportalen med ett trykk, eventuelt for en bestemt varighet.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Hva er en scene

I stedet for å endre flere ting for hånd hver gang en situasjon gjentar seg, setter du dem opp én gang som en scene og aktiverer den med ett trykk. En scene kan samle hvilke som helst av disse handlingene:

- **Profilbytte** — bytt profil og/eller skaler den i prosent (f.eks. 70 %).
- **Midlertidig mål** — sett et midlertidig mål (f.eks. *Aktivitet*, *Spise snart* eller en egen verdi).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Loop-modus** — endre kjøremodus (f.eks. til en mer forsiktig modus).
- **Merknad i helseportalen** — registrer en hendelse (f.eks. *Trening*, *Sykdom*) slik at den vises på grafen og i Nightscout.

En scene har også en **varighet** — en fast tid (minutter/timer/dager) eller *Ubestemt (manuell slutt)* — og en **avslutningshandling** som kjøres når den er ferdig: enten et **varsel**, eller den kan **gå videre** til en annen scene (for eksempel *Sykedag → Trening*).

---

## Administrere scener

Åpne **Administrer → Scener** for å se, lage, redigere, aktivere/deaktivere og endre rekkefølgen på scenene dine.

![Skjermen for administrering av scener](../images/v4/Scenes/scenes_list.png)

Hvert scenekort viser:

- en **avkrysningsboks** for å aktivere/deaktivere scenen,
- et **ikon** og et **navn**,
- et sammendrag — *«N handlinger, varighet»*, og **→ oppfølgingsscenen** hvis den går videre til en annen scene,
- og tre knapper: **▶ aktiver**, **✏️ rediger**, **🗑️ slett**.

Trykk på **+**-knappen for å lage en ny scene.

---

## Lage eller redigere en scene

### Start fra en mal

For å **lage** en scene, trykk på **+**-knappen på skjermen Scener. Det første steget er **Start fra mal**: velg en ferdig scene for en vanlig situasjon — *Trening*, *Sykedag*, *Sykedag — Oppkast*, *Søvn*, *Natt etter trening*, *Før måltid*, *Alkohol*, *Bilkjøring*, *Bading*, *Lutealfase*, *Varmt vær*, *Medisinsk prosedyre* — eller start fra en *Tom* scene. Hver mal **fyller inn de anbefalte handlingene på forhånd**, og du kan justere alt i de neste stegene. For eksempel varer malen *Søvn* i 8 timer og setter et midlertidig mål: den velger det forhåndsinnstilte midlertidige målet *Egendefinert* hvis du har det, ellers velger du en forhåndsinnstilling i steget *Midlertidig mål*.

![«Start fra mal» — velg et utgangspunkt](../images/v4/Scenes/templates_picker.png)

Når du har valgt en mal, får du en forklaring på hva den er til — *når* og *hvorfor* du bør bruke den — før du går videre:

![Forklaringen til en mal](../images/v4/Scenes/template_explanation.png)

### Gå gjennom handlingene steg for steg

Resten av redigeringen er en kort veiviser **steg for steg**. Hvert steg er én handlingstype med en bryter *«Inkluder … i scenen»* — slå den på bare for de handlingene du vil at denne scenen skal utføre, og la resten være av.

![Redigering av scene — steget Profilbytte](../images/v4/Scenes/scene_editor.png)

Gå gjennom stegene med **Neste**/**Tilbake**: *Profilbytte*, *Midlertidig mål*, *SMB*, *Loop-modus*, *Merknad i helseportalen*, deretter **varigheten**, **avslutningshandlingen** (varsle eller gå videre til en annen scene), og til slutt scenens **navn og ikon**. Lagre når du er ferdig. (For å **redigere** en scene som finnes fra før, trykk på **✏️**-knappen — da går du rett inn i disse stegene.)

Hvert steg starter med en kort forklaring på hva handlingen gjør. Stegene ser slik ut, her med malen *Trening*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Steget Midlertidig mål](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — aktiver eller deaktiver SMB mens scenen er aktiv:

![Steget SMB](../images/v4/Scenes/scene_editor_step4.png)

**Kjøremodus** — endre eventuelt loop-modus:

![Steget Kjøremodus](../images/v4/Scenes/scene_editor_step5.png)

**Helseportal** — hendelsestypen og merknaden som skal registreres:

![Steget Helseportal](../images/v4/Scenes/scene_editor_step6.png)

**Varighet** — hvor lenge scenen skal være aktiv; 0 betyr til du avslutter den selv:

![Steget Varighet](../images/v4/Scenes/scene_editor_step7.png)

**Oppfølgingsscene** — eventuelt scenen som starter når denne slutter:

![Steget Oppfølgingsscene](../images/v4/Scenes/scene_editor_followup.png)

**Scene** — navnet og ikonet. Trykk på **Fullfør** for å lagre:

![Steget navn og ikon](../images/v4/Scenes/scene_editor_step9.png)

---

## Aktivere en scene

Aktiver en scene fra listen **Scener** (**▶**-knappen) eller fra **Scener** i navigasjonslinjen nederst. I arket **Scener** i navigasjonslinjen nederst viser hver scene det samme sammendraget som i listen Scener, og **blyanten** øverst i arket åpner **Administrer → Scener**, der du kan lage eller redigere scenene dine.

![Arket Scener i navigasjonslinjen nederst](../images/v4/Scenes/scenes_sheet.png)

Hvis [sikkerhet for bolus](#Preferences-protection) er slått på, ber **AAPS** om den før en scene starter eller avsluttes. For å endre en scene trengs i stedet [sikkerhet for innstillinger](#Preferences-settings-protection).

Før noe utføres, får du en **bekreftelse** som viser nøyaktig hva scenen vil gjøre, slik at du kan se over det:

![Bekreftelse ved aktivering av scene, med listen over handlinger i pakken](../images/v4/Scenes/scene_confirmation.png)

Hvis scenen går videre til en annen scene, slutter bekreftelsen med **→** og navnet på oppfølgingsscenen, på samme måte som i listen Scener.

Når du starter scenen fra **Scener** i navigasjonslinjen nederst, er bekreftelsen en enklere dialog med den samme listen over handlinger. Trykk på **OK** for å aktivere:

![Bekreftelse av scene når den startes fra navigasjonslinjen nederst](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Når du har bekreftet, utføres handlingene, og den **aktive scenen** vises øverst i oversikten med en **Avslutt scene**-knapp. Hvis scenen går videre til en annen scene, viser banneret også navnet på oppfølgingsscenen:

![Banneret for aktiv scene i oversikten, med knappen Avslutt scene](../images/v4/Scenes/scene_active_banner.png)

Scenens handlinger gjelder til:

- **varigheten** er over (da kjøres **avslutningshandlingen** — et varsel, eller den går videre til neste scene), eller
- du trykker på **Avslutt scene** for å avslutte den manuelt. Hvis scenen går videre til en annen scene, får du to valg: **Hopp over til** oppfølgingsscenen (den aktive scenen avsluttes og oppfølgingsscenen starter nå), eller **Avslutt scene** (den aktive scenen avsluttes og oppfølgingsscenen starter ikke).

En scene uten oppfølgingsscene ber deg bare om å bekrefte:

![Dialogen Avslutt scene](../images/v4/Scenes/scene_end_dialog.png)

Når en scene avsluttes, **tilbakestilles** endringene den gjorde (for eksempel profilbyttet og det midlertidige målet den startet). Dialogen **Avslutt scene** viser hva som blir angret, for eksempel *Avbryt midlertidig mål*, *Omgjør profilbytte*, *Aktiver SMB igjen* eller *Avbryt overstyring av kjøremodus*. Oppføringer i helseportalen som scenen har laget, blir værende: dialogen sier da *Oppføringer i helseportal vil ikke bli tilbakestilt*. Bekreftelsen spør *Avslutte scene «...» og tilbakestille endringer?* og viser hva som blir angret, én linje per endring: for eksempel *Avbryt midlertidig mål*, *Omgjør profilbytte*, *Aktiver SMB igjen* eller *Avbryt overstyring av kjøremodus*. Merknader i helseportalen blir værende: listen slutter da med *Oppføringer i helseportal vil ikke bli tilbakestilt*. Du får den samme bekreftelsen enten du avslutter scenen fra banneret på hovedskjermen eller fra skjermen Scener.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Arket Scener mens en scene er aktiv](../images/v4/Scenes/scenes_sheet_active.png)

Når varigheten går ut av seg selv, tilbakestilles endringene med en gang, og banneret endres til **Scene avsluttet** med en **Forkast**-knapp. Å forkaste fjerner bare banneret fra skjermen — selve scenen er allerede over, så automasjonsregler og en oppfølgingsscene fortsetter uten å vente på det.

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

## Starte scener fra Automasjon

En scene trenger ikke å startes for hånd — **Automasjon** kan kjøre den for deg. Når du legger til en handling i en automasjonsregel (**Administrer → Automasjon**), har handlingsvelgeren en kategori **Scener**:

- **Kjør scene** — aktiver en scene når regelens utløsere slår til (for eksempel på et bestemt klokkeslett, når du kommer til et sted, eller når glukose krysser en grense).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Aktiver scene** / **Deaktiver scene** — gjør en scene tilgjengelig (eller utilgjengelig) uten å aktivere den.

![Handlingene under «Scener» i handlingsvelgeren i Automasjon](../images/v4/Scenes/automation_scene_action.png)

Automasjon kan også **reagere på** en scene: listen over utløsere har en **Scene**-utløser, så en regel kan kjøre bare mens en bestemt scene er aktiv. Sammen med scenens **avslutningshandling** (tilbakestille, varsle eller gå videre til en annen scene) gjør dette at scener kan starte, følge etter hverandre og avslutte automatisk.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scener med hovedenhet/klient og en klokke

Den **aktive scenen synkroniseres** mellom alle de parede enhetene dine — aktiver den på én telefon, og de andre viser den også.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Se [Hovedenhet ↔ klientstyring](../RemoteFeatures/ClientMasterControl.md) for hvordan det virker.

(scenes-from-watch)=
### Fra en Wear OS-klokke

Scener er tilgjengelige på en **Wear OS-klokke** som en **Scene-flis**. Sveip til **Scene**-flisen i klokkens flis-karusell (legg den til fra karusellens flisliste først hvis den ikke er der ennå), og trykk på scenen du vil starte:

![Scene-flisen på en Wear OS-klokke](../images/v4/Scenes/scene_watch_tile.png)

Flisen har fire plasser. Som standard fylles hver plass **automatisk** med den neste av de aktiverte scenene dine, i samme rekkefølge som på telefonen. Hvis du vil velge selv, **trykk og hold på flisen** og åpne innstillingene: for hver av de fire plassene kan du beholde **Automatisk**, feste en **bestemt scene**, eller velge **Ingen** for å la plassen være tom. En plass som er festet til en scene som senere er slettet eller deaktivert, viser **Utilgjengelig** — velg en annen scene for den.

Klokken viser så en bekreftelse — trykk på **✓** for å aktivere, eller sveip tilbake for å avbryte:

![Bekreftelse av en scene på klokken](../images/v4/Scenes/scene_watch_confirm.png)

Akkurat som på en klient er det **hovedenheten som lager bekreftelsen og kjører scenen**; klokken sender bare forespørselen videre (via klienttelefonen, hvis klokken er paret med en klient).

Mens en scene kjører — eller banneret **Scene avsluttet** fortsatt vises på telefonen — viser flisen en **Avslutt**-knapp med navnet på scenen under. Trykk på den for å avslutte den aktive scenen, eller for å fjerne banneret som er igjen, rett fra håndleddet.

Hvis scenen som kjører, går videre til en annen scene, viser flisen også en **Hopp over**-knapp med navnet på oppfølgingsscenen under. Dette er de samme to valgene som på telefonen:

- **Avslutt** — den aktive scenen avsluttes. Bekreftelsen forteller deg at oppfølgingsscenen ikke vil starte.
- **Hopp over** — den aktive scenen avsluttes, og oppfølgingsscenen starter nå. Bekreftelsen viser navnet på begge scenene.

Klokkens [Loopstatus-skjerm](#WearOsSmartwatch-loop-status) viser også den aktive scenen, hvor lang tid den har igjen, og oppfølgingsscenen.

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
