(scenes)=
# Scene (predlošci za situacije)

**Scena** je imenovani predložak koji primjenjuje **skup radnji odjednom** — na primjer predložak *Spavanje*, *Tjelovježba* ili *Dan bolesti* koji jednim dodirom mijenja vaš profil, postavlja privremeni cilj, uključuje ili isključuje SMB i dodaje Careportal bilješku, po želji na zadano vrijeme.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Što je scena

Umjesto da svaki put kada se ponovi ista situacija ručno mijenjate više stvari, jednom ih postavite kao scenu i aktivirate je jednim dodirom. Scena može sadržavati bilo koju od ovih radnji:

- **Zamjena profila** — zamijenite profil i/ili ga promijenite postotkom (npr. 70 %).
- **Privremeni cilj** — postavite privremeni cilj (npr. *Aktivnost*, *Prije obroka* ili vlastitu vrijednost).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Način rada petlje** — promijenite način rada (npr. u oprezniji način).
- **Careportal bilješka** — zabilježite događaj (npr. *Tjelovježba*, *Bolest*) kako bi se prikazao na grafu i u Nightscoutu.

Scena ima i **trajanje** — zadano vrijeme (minute/sati/dani) ili *Neograničeno (ručni završetak)* — i **završnu radnju** koja se izvodi kada scena završi: **obavijest** ili **povezivanje** s drugom scenom (na primjer *Dan bolesti → Tjelovježba*).

---

## Upravljanje scenama

Otvorite **Upravljanje → Scene** da biste vidjeli, izradili, uredili, omogućili/onemogućili scene i promijenili im redoslijed.

![Zaslon za upravljanje scenama](../images/v4/Scenes/scenes_list.png)

Svaka kartica scene prikazuje:

- **potvrdni okvir** za omogućavanje/onemogućavanje scene,
- **ikonu** i **naziv**,
- sažetak — *„N radnji, trajanje“* i **→ povezanu scenu** ako je scena povezana s drugom,
- i tri gumba: **▶ aktiviraj**, **✏️ uredi**, **🗑️ izbriši**.

Dodirnite gumb **+** za izradu nove scene.

---

## Izrada ili uređivanje scene

### Počnite od predloška

Za **izradu** scene dodirnite gumb **+** na zaslonu Scene. Prvi korak je **Počni od predloška**: odaberite gotovu scenu za čestu situaciju — *Tjelovježba*, *Dan bolesti*, *Dan bolesti — povraćanje*, *Spavanje*, *Noć nakon tjelovježbe*, *Prije obroka*, *Alkohol*, *Vožnja*, *Kupanje*, *Lutealna faza*, *Vruće vrijeme*, *Medicinski zahvat* — ili počnite od scene *Prazno*. Svaki predložak **unaprijed popunjava preporučene radnje**, a sve možete prilagoditi u sljedećim koracima. Na primjer, predložak *Spavanje* traje 8 sati i postavlja privremeni cilj: odabire vaš predložak privremenog cilja *Prilagođeni* ako ga imate, a inače predložak birate u koraku *Privremeni cilj*.

![„Počni od predloška“ — odaberite početnu točku](../images/v4/Scenes/templates_picker.png)

Nakon što odaberete predložak, objašnjava se njegova svrha — *kada* i *zašto* ga koristiti — prije nego što nastavite:

![Objašnjenje predloška](../images/v4/Scenes/template_explanation.png)

### Prođite kroz radnje korak po korak

Ostatak uređivača je kratki čarobnjak **korak po korak**. Svaki korak je jedna vrsta radnje s prekidačem *„Uključi u scenu: …“* — uključite ga samo za radnje koje ova scena treba izvesti, a ostale ostavite isključene.

![Uređivač scene — korak Zamjena profila](../images/v4/Scenes/scene_editor.png)

Prođite kroz korake gumbima **Sljedeći**/**Natrag**: *Zamjena profila*, *Privremeni cilj*, *SMB*, *Način rada*, *Careportal bilješka*, zatim **trajanje**, **završna radnja** (obavijest ili povezivanje s drugom scenom) i na kraju **naziv i ikona** scene. Kada završite, spremite scenu. (Za **uređivanje** postojeće scene dodirnite njezin gumb **✏️** — odmah dolazite do ovih koraka.)

Svaki korak počinje kratkim objašnjenjem što radnja radi. Koraci izgledaju ovako, ovdje s predloškom *Tjelovježba*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Korak Privremeni cilj](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — omogućite ili onemogućite SMB dok je scena aktivna:

![Korak SMB](../images/v4/Scenes/scene_editor_step4.png)

**Način rada** — po želji promijenite način rada petlje:

![Korak Način rada](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — vrsta događaja i bilješka koja se bilježi:

![Korak Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Trajanje** — koliko dugo scena ostaje aktivna; 0 znači dok je sami ne završite:

![Korak Trajanje](../images/v4/Scenes/scene_editor_step7.png)

**Sljedeća scena** — po želji scena koja se pokreće kada ova završi:

![Korak Sljedeća scena](../images/v4/Scenes/scene_editor_followup.png)

**Scena** — naziv i ikona. Pritisnite **Završi** za spremanje:

![Korak naziva i ikone](../images/v4/Scenes/scene_editor_step9.png)

---

## Aktiviranje scene

Scenu aktivirajte s popisa **Scene** (gumb **▶**) ili preko stavke **Scene** u donjoj navigacijskoj traci. U ploči **Scene** donje navigacijske trake svaka scena prikazuje isti sažetak kao na popisu Scene, a **olovka** na vrhu ploče otvara **Upravljanje → Scene** za izradu ili uređivanje scena.

![Ploča Scene u donjoj navigacijskoj traci](../images/v4/Scenes/scenes_sheet.png)

Ako je uključena [zaštita bolusa](#Preferences-protection), **AAPS** je traži prije pokretanja ili završetka scene. Za promjenu scene umjesto toga potrebna je [zaštita postavki](#Preferences-settings-protection).

Prije nego što se išta primijeni, dobivate **potvrdu** s točnim popisom onoga što će scena napraviti, tako da je možete provjeriti:

![Potvrda aktivacije scene s popisom uključenih radnji](../images/v4/Scenes/scene_confirmation.png)

Ako je scena povezana s drugom, potvrda završava sa **→** i nazivom te sljedeće scene, isto kao na popisu Scene.

Kada scenu pokrenete preko stavke **Scene** u donjoj navigacijskoj traci, potvrda je jednostavniji dijaloški okvir s istim popisom radnji. Pritisnite **U redu** za aktivaciju:

![Potvrda scene pokrenute iz donje navigacijske trake](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Nakon potvrde radnje se primjenjuju, a **aktivna scena** prikazuje se na vrhu Pregleda s gumbom **Završi scenu**. Ako je scena povezana s drugom, traka navodi i naziv sljedeće scene:

![Traka aktivne scene u Pregledu, s gumbom Završi scenu](../images/v4/Scenes/scene_active_banner.png)

Radnje scene ostaju na snazi dok:

- ne istekne njezino **trajanje** (izvodi se **završna radnja** — obavijest ili prelazak na sljedeću scenu) ili
- ne dodirnete **Završi scenu** da biste je ručno završili. Ako je scena povezana s drugom, imate dvije mogućnosti: **Preskoči na** sljedeću scenu (aktivna scena završava, a sljedeća počinje odmah) ili **Završi scenu** (aktivna scena završava, a sljedeća se ne pokreće).

Scena bez sljedeće scene samo traži potvrdu:

![Dijaloški okvir Završi scenu](../images/v4/Scenes/scene_end_dialog.png)

Završetak scene **poništava** promjene koje je napravila (na primjer zamjenu profila i privremeni cilj koje je pokrenula). Dijaloški okvir **Završi scenu** navodi što će se poništiti, na primjer *Otkaži privremeni cilj*, *Poništi promjenu profila*, *Ponovno omogući SMB* ili *Otkaži promjenu načina rada*. Unosi Careportala koje je napravila scena ostaju: dijaloški okvir tada kaže *Unosi u CarePortal neće biti poništeni*. Potvrda pita *Završiti scenu „...“ i poništiti promjene?* i navodi što će se poništiti, jedan redak po promjeni: na primjer *Otkaži privremeni cilj*, *Poništi promjenu profila*, *Ponovno omogući SMB* ili *Otkaži promjenu načina rada*. Careportal bilješke ostaju: popis tada završava s *Unosi u CarePortal neće biti poništeni*. Istu potvrdu dobivate bez obzira na to završavate li scenu s trake na glavnom zaslonu ili sa zaslona Scene.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Ploča Scene dok je scena aktivna](../images/v4/Scenes/scenes_sheet_active.png)

Kada trajanje istekne samo od sebe, promjene se odmah poništavaju, a traka se mijenja u **Scena završena** s gumbom **Odbaci**. Odbacivanje samo uklanja traku sa zaslona — sama scena je već završila, pa pravila automatizacije i povezana scena nastavljaju bez čekanja na to.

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

## Pokretanje scena iz automatizacije

Scenu ne morate pokretati ručno — **Automatizacija** to može učiniti umjesto vas. Kada pravilu automatizacije dodajete radnju (**Upravljanje → Automatizacija**), izbornik radnji ima kategoriju **Scene**:

- **Pokreni scenu** — aktivira scenu kada se aktiviraju okidači pravila (na primjer u zadano vrijeme, kada negdje stignete ili kada glukoza prijeđe neku granicu).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Omogući scenu** / **Onemogući scenu** — scena postaje dostupna (ili nedostupna), ali se ne aktivira.

![Radnje „Scene“ u izborniku radnji automatizacije](../images/v4/Scenes/automation_scene_action.png)

Automatizacija može i **reagirati na** scenu: popis okidača sadrži okidač **Scena**, pa se pravilo može izvoditi samo dok je određena scena aktivna. Zajedno sa **završnom radnjom** scene (poništavanje, obavijest ili povezivanje s drugom scenom) scene se tako mogu automatski pokretati, nastavljati jedna na drugu i završavati.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scene s glavnim uređajem/klijentom i satom

**Trenutno aktivna scena sinkronizira se** na svim vašim uparenim uređajima — aktivirajte je na jednom telefonu i prikazat će se i na ostalima.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Kako to radi, pogledajte na stranici [Upravljanje glavni uređaj ↔ klijent (potpisano daljinsko upravljanje)](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### S Wear OS sata

Scene su dostupne na **Wear OS satu** kao **pločica Scena**. Prijeđite prstom do pločice **Scena** u nizu pločica na satu (ako je još nema, najprije je dodajte s popisa pločica) i dodirnite scenu koju želite pokrenuti:

![Pločica Scena na Wear OS satu](../images/v4/Scenes/scene_watch_tile.png)

Pločica ima četiri mjesta. Prema zadanim postavkama svako se mjesto **automatski** popunjava sljedećom od vaših omogućenih scena, redoslijedom kao na telefonu. Ako želite sami birati, **dugo pritisnite pločicu** i otvorite njezine postavke: za svako od četiri mjesta možete ostaviti **Automatski**, prikvačiti **određenu scenu** ili odabrati **Nijedan** da mjesto ostane prazno. Mjesto prikvačeno za scenu koja je u međuvremenu izbrisana ili onemogućena prikazuje **Nedostupno** — odaberite drugu scenu za to mjesto.

Sat zatim prikazuje potvrdu — dodirnite **✓** za aktivaciju ili prijeđite prstom natrag za odustajanje:

![Potvrda scene na satu](../images/v4/Scenes/scene_watch_confirm.png)

Isto kao kod klijenta, **glavni uređaj izrađuje potvrdu i pokreće scenu**; sat samo prosljeđuje zahtjev (preko telefona klijenta, ako je sat uparen s klijentom).

Dok scena radi — ili se njezina traka **Scena završena** još prikazuje na telefonu — pločica prikazuje gumb **Završi** s nazivom scene ispod njega. Dodirnite ga da biste sa zapešća završili aktivnu scenu ili uklonili preostalu traku.

Ako je aktivna scena povezana s drugom, pločica prikazuje i gumb **Preskoči** s nazivom sljedeće scene ispod njega. To su iste dvije mogućnosti kao na telefonu:

- **Završi** — aktivna scena završava. Potvrda vam govori da se sljedeća scena neće pokrenuti.
- **Preskoči** — aktivna scena završava, a sljedeća scena počinje odmah. Potvrda navodi obje scene.

[Zaslon Status petlje](#WearOsSmartwatch-loop-status) na satu također prikazuje aktivnu scenu, preostalo vrijeme i sljedeću scenu.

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
