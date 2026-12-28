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
- **SMB til/fra** — slå super micro boluser til eller fra, mens scenen er aktiv. Scenen ændrer ikke din indstilling **Aktiver SMB**: mens den kører, bestemmer scenen, og indstillingen gælder igen, når scenen slutter.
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

**Midlertidigt mål** — indtast målværdien. Knapperne **Hent målværdi fra** under den kopierer målværdien fra et af dine forvalg for midlertidige mål. Scenen beholder sin egen værdi: hvis du senere ændrer forvalget, ændres scenen ikke.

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

Mens en scene er aktiv, er arket **Scener** i den nederste navigation stadig tilgængeligt, så du kan starte en anden scene:

![Arket Scener, mens en scene er aktiv](../images/v4/Scenes/scenes_sheet_active.png)

Når varigheden selv løber ud, bliver ændringerne fortrudt med det samme, og banneret skifter til **Scene afsluttet** med knappen **Afvis**. Når du afviser, fjernes kun banneret fra skærmen — selve scenen er allerede slut, så automatiseringsregler og en kædet scene fortsætter uden at vente på det.

(scenes-change-running)=
### Ændring af den kørende scene

Du behøver ikke at afslutte en scene for at justere den. Mens en scene kører, viser et kort øverst i arket **Scener**, hvad den gør nu: **profilprocenten**, **målværdien**, **SMB** og **slut**tidspunktet. For at åbne arket skal du trykke på **Scener** i den nederste navigation eller trykke på scenebanneret på hovedskærmen.

- Ændr en værdi med **−** og **+**. Profilprocenten ændres i trin på 5. En ændret værdi vises i accentfarven.
- Tryk på **Anvend**. Ligesom når du starter en scene, får du en bekræftelse, der viser ændringen, før noget bliver anvendt.
- **Afslut** afslutter scenen.

En værdi, som scenen ikke indstiller, viser det, der gælder nu. Hvis du ændrer den, bliver den en del af scenen og slutter sammen med den. En scene uden sluttidspunkt viser *Indtil du afslutter den*: dens sluttidspunkt kan ikke flyttes. En ændring af sluttidspunktet sender ikke noget nyt til pumpen; en opfølgende scene flytter med det nye sluttidspunkt.

(scenes-ongoing)=
### Scenen Igangværende

Når ingen scene kører, hedder kortet øverst i arket **Scener** **Igangværende** (*Ændr profilprocenten, målværdien eller SMB i et stykke tid*). Tryk på det for at åbne det, indstil de værdier, du ønsker, og sluttidspunktet, og tryk derefter på **Start**. Det starter en scene, der kun består af disse værdier:

- Den gemmes ikke i din liste over scener.
- Den har altid et sluttidspunkt. Kortet foreslår en time fra nu; flyt det, som du har brug for.
- Når den kører, opfører den sig som enhver anden scene: du kan ændre den eller afslutte den fra det samme kort.

På grund af scenen Igangværende er knappen **Scener** i den nederste navigation der, også når du ikke har oprettet nogen scene.

(scenes-locks)=
### Det kan du ikke ændre, mens en scene kører

En kørende scene ejer det midlertidige mål og profilen, så den ved sin afslutning kan fortryde det, den har indstillet. Mens en scene kører:

- Et **profilskift** eller et **midlertidigt mål** for sig selv afvises med beskeden *Scenen "…" kører. Lav ændringen i scenen, eller afslut scenen først.* Det er det samme fra telefonen, **AAPSClient**, SMS-kommandoer og uret. Ændr i stedet værdien i scenen (se ovenfor), eller afslut scenen.
- På hovedskærmen åbner et tryk på profilen eller på målværdien arket **Scener** i stedet for skærmen Profil eller Midlertidigt mål.
- Et midlertidigt mål **Hypo** er altid tilladt, og det er også tilladt at afslutte det. Mens et midlertidigt mål Hypo kører, åbner målværdien på hovedskærmen skærmen Midlertidigt mål som sædvanligt.
- En bolus med et midlertidigt mål *Spiser snart* gives stadig. Kun det midlertidige mål udelades, og bekræftelsen siger *Midlertidigt mål er ikke sat: scenen "…" kører*.
- [Autotune](../AdvancedOptions/Autotune.md) beholder sin justerede profil, men venter med profilskiftet, indtil scenen er slut.
- **Loop-tilstanden** og indstillingen **Aktiver SMB** er ikke låst. Under **Aktiver SMB** fortæller en note dig, når en scene bestemmer SMB, f.eks. *Scenen Sport slår SMB fra. Denne indstilling gælder igen, når scenen slutter.* Når en scene slår SMB fra, siger loop-resultatet *SMB slået fra af scenen …*. En scene kan også slå SMB til, men dine læringsmål, din pumpe, loop-tilstanden og maks. IOB kan stadig forbyde SMB.

---

## Start scener fra Automatisering

En scene behøver ikke at blive startet manuelt — **Automatisering** kan starte den for dig. Når du tilføjer en handling til en automatiseringsregel (**Administrer → Automatisering**), har listen over handlinger en kategori **Scener**:

- **Kør scene** — aktiver en scene, når reglens udløsere bliver opfyldt (f.eks. på et bestemt tidspunkt, når du kommer til et bestemt sted, eller når glukose krydser en grænse).
- **Stop scene** — afslut en scene, før dens varighed er udløbet, f.eks. når du forlader et sted. Den afslutter kun den valgte scene, hvis det er den scene, der kører nu, og den starter ikke den opfølgende scene.
- **Aktiver scene** / **Deaktiver scene** — gør en scene tilgængelig (eller ikke tilgængelig) uden at aktivere den.

![Handlingerne »Scener« i listen over handlinger i Automatisering](../images/v4/Scenes/automation_scene_action.png)

Automatisering kan også **reagere på** en scene: listen over udløsere har udløseren **Scene**, så en regel kun kører, mens en bestemt scene er aktiv. Sammen med en scenes **sluthandling** (fortryd, giv besked eller kæd til en anden scene) kan scener på denne måde starte, følge efter hinanden og slutte automatisk.

Mens en scene kører, kører de automatiseringshandlinger, der starter eller stopper et midlertidigt mål, skifter profil eller ændrer profilprocenten, ikke, fordi scenen ejer disse værdier. Hvis én regel skal skifte fra en scene til den næste eller sætte et midlertidigt mål efter en scene, så sæt **Stop scene** først i reglens liste over handlinger — se [rækkefølgen af handlingerne](#Automations-order-of-actions).

---

## Scener med hovedenhed/klient og et ur

Den **aktuelt aktive scene bliver synkroniseret** på alle dine parrede enheder — aktiver den på én telefon, så viser de andre den også.

En parret **klient** (**AAPSClient**) kan også aktivere, ændre eller afslutte en scene og starte scenen Igangværende: anmodningen sendes til **hovedenheden**, som laver bekræftelsen og anvender den på sin egen tilstand. Det kræver [rollen](#client-master-control-roles) *Omsorgsperson* eller højere og den samme **AAPS**-version på begge telefoner. Se [Styring mellem hovedenhed ↔ klient (signeret fjernstyring)](../RemoteFeatures/ClientMasterControl.md) for at se, hvordan det virker.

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
