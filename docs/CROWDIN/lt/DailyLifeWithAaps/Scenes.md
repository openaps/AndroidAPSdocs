(scenes)=
# Scenarijai (situacijų ruošiniai)

**Scenarijus** – tai pavadintas ruošinys, kuris **iš karto atlieka kelis veiksmus**. Pavyzdžiui, ruošinys *Miegas*, *Sportas* arba *Liga* vienu paspaudimu pakeičia profilį, nustato laikiną tikslą, įjungia arba išjungia SMB ir prideda terapijos įrašą, jei norite – nustatytam laikui.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Kas yra scenarijus

Užuot kaskart rankiniu būdu keitę kelis dalykus, kai pasikartoja ta pati situacija, juos vieną kartą nustatote kaip scenarijų ir aktyvuojate vienu paspaudimu. Scenarijus gali apjungti bet kuriuos iš šių veiksmų:

- **Profilio keitimas** – pakeisti profilį ir (arba) pakeisti jo procentą (pvz., 70 %).
- **Laikinas tikslas** – nustatyti laikiną tikslą (pvz., *Sportas*, *Netrukus valgysiu* arba savo reikšmę).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Veikimo režimas** – pakeisti veikimo režimą (pvz., į atsargesnį režimą).
- **Terapijos įrašas** – įrašyti įvykį (pvz., *Sportas*, *Liga*), kad jis būtų rodomas grafike ir Nightscout.

Scenarijus taip pat turi **trukmę** – fiksuotą laiką (minutes / valandas / dienas) arba *Neterminuota (baigiama rankiniu būdu)* – ir **pabaigos veiksmą**, kuris atliekamas scenarijui pasibaigus: tai gali būti **pranešimas** arba **perėjimas** į kitą scenarijų (pavyzdžiui, *Liga → Sportas*).

---

## Scenarijų tvarkymas

Atidarykite **Valdymas → Scenarijai**, kad galėtumėte peržiūrėti, kurti, redaguoti, įjungti / išjungti savo scenarijus ir keisti jų tvarką.

![Scenarijų tvarkymo ekranas](../images/v4/Scenes/scenes_list.png)

Kiekvienoje scenarijaus kortelėje rodoma:

- **žymimasis langelis** scenarijui įjungti / išjungti,
- **piktograma** ir **pavadinimas**,
- santrauka – *„N veiksmai(-ų), trukmė“* ir **→ kitas scenarijus**, jei po šio scenarijaus pereinama į kitą,
- ir trys mygtukai: **▶ aktyvuoti**, **✏️ redaguoti**, **🗑️ ištrinti**.

Paspauskite mygtuką **+**, kad sukurtumėte naują scenarijų.

---

## Scenarijaus kūrimas arba redagavimas

### Pradėkite nuo ruošinio

Norėdami **sukurti** scenarijų, ekrane Scenarijai paspauskite mygtuką **+**. Pirmas žingsnis yra **Pradėti nuo ruošinio**: pasirinkite paruoštą scenarijų dažnai situacijai – *Sportas*, *Liga*, *Liga — vėmimas*, *Miegas*, *Naktis po sporto*, *Prieš valgį*, *Alkoholis*, *Vairavimas*, *Maudymasis*, *Liuteininė fazė*, *Karštas oras*, *Medicininė procedūra* – arba pradėkite nuo scenarijaus *Tuščias*. Kiekvienas ruošinys **iš anksto užpildo rekomenduojamus veiksmus**, o kituose žingsniuose galite viską pakeisti. Pavyzdžiui, ruošinys *Miegas* trunka 8 valandas ir nustato laikiną tikslą: jis pasirenka jūsų laikino tikslo ruošinį *Pasirinktinis*, jei toks yra, o kitu atveju ruošinį pasirenkate žingsnyje *Laikinas tikslas*.

![„Pradėti nuo ruošinio“ – pasirinkite, nuo ko pradėti](../images/v4/Scenes/templates_picker.png)

Pasirinkus ruošinį, prieš tęsiant paaiškinama jo paskirtis – *kada* ir *kodėl* jį naudoti:

![Ruošinio paaiškinimas](../images/v4/Scenes/template_explanation.png)

### Veiksmų žingsniai

Likusi redaktoriaus dalis yra trumpas vedlys, einantis **žingsnis po žingsnio**. Kiekvienas žingsnis yra vienas veiksmo tipas su jungikliu *„Įtraukti … į scenarijų“* – įjunkite jį tik tiems veiksmams, kuriuos turi atlikti šis scenarijus, o kitus palikite išjungtus.

![Scenarijaus redaktorius – žingsnis Profilio keitimas](../images/v4/Scenes/scene_editor.png)

Eikite per žingsnius mygtukais **Toliau** / **Atgal**: *Profilio keitimas*, *Laikinas tikslas*, *SMB*, *Veikimo režimas*, *Terapijos įrašas*, tada **trukmė**, **pabaigos veiksmas** (pranešti arba pereiti į kitą scenarijų) ir galiausiai scenarijaus **pavadinimas ir piktograma**. Baigę išsaugokite. (Norėdami **redaguoti** esamą scenarijų, paspauskite jo mygtuką **✏️** – iš karto pateksite į šiuos žingsnius.)

Kiekvienas žingsnis prasideda trumpu paaiškinimu, ką veiksmas daro. Žingsniai atrodo taip (čia su ruošiniu *Sportas*):

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Žingsnis Laikinas tikslas](../images/v4/Scenes/scene_editor_step3.png)

**SMB** – įjungti arba išjungti SMB, kol scenarijus aktyvus:

![Žingsnis SMB](../images/v4/Scenes/scene_editor_step4.png)

**Veikimo režimas** – jei norite, pakeiskite ciklo režimą:

![Žingsnis Veikimo režimas](../images/v4/Scenes/scene_editor_step5.png)

**Terapija** – įvykio tipas ir pastaba, kuriuos reikia įrašyti:

![Žingsnis Terapija](../images/v4/Scenes/scene_editor_step6.png)

**Trukmė** – kiek laiko scenarijus lieka aktyvus; 0 reiškia, kol jį baigsite patys:

![Žingsnis Trukmė](../images/v4/Scenes/scene_editor_step7.png)

**Tolesnis scenarijus** – jei norite, scenarijus, kuris prasideda, kai baigiasi šis:

![Žingsnis Tolesnis scenarijus](../images/v4/Scenes/scene_editor_followup.png)

**Scenarijus** – pavadinimas ir piktograma. Paspauskite **Baigti**, kad išsaugotumėte:

![Žingsnis Pavadinimas ir piktograma](../images/v4/Scenes/scene_editor_step9.png)

---

## Scenarijaus aktyvavimas

Scenarijų aktyvuokite iš sąrašo **Scenarijai** (mygtuku **▶**) arba per punktą **Scenarijai** apatinėje navigacijoje. Apatinės navigacijos lange **Scenarijai** kiekvienam scenarijui rodoma ta pati santrauka kaip ir scenarijų sąraše, o **pieštukas** lango viršuje atidaro **Valdymas → Scenarijai**, kur galite kurti arba redaguoti scenarijus.

![Apatinės navigacijos langas Scenarijai](../images/v4/Scenes/scenes_sheet.png)

Jei įjungta [bolusų apsauga](#Preferences-protection), **AAPS** jos paprašo prieš pradedant arba baigiant scenarijų. Scenarijui keisti vietoj jos reikia [nustatymų apsaugos](#Preferences-settings-protection).

Prieš atliekant bet ką, rodomas **patvirtinimas**, kuriame tiksliai išvardyta, ką scenarijus padarys, kad galėtumėte tai peržiūrėti:

![Scenarijaus aktyvavimo patvirtinimas su apjungtų veiksmų sąrašu](../images/v4/Scenes/scene_confirmation.png)

Jei po scenarijaus pereinama į kitą, patvirtinimo pabaigoje rodoma **→** ir to tolesnio scenarijaus pavadinimas, taip pat kaip scenarijų sąraše.

Kai scenarijų paleidžiate per punktą **Scenarijai** apatinėje navigacijoje, patvirtinimas yra paprastesnis dialogas su tuo pačiu veiksmų sąrašu. Paspauskite **OK**, kad aktyvuotumėte:

![Scenarijaus patvirtinimas, kai jis paleidžiamas iš apatinės navigacijos](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Jums patvirtinus, veiksmai atliekami, o **aktyvus scenarijus** rodomas pagrindinio ekrano viršuje su mygtuku **Baigti scenarijų**. Jei po scenarijaus pereinama į kitą, juostoje taip pat nurodomas tolesnis scenarijus:

![Aktyvaus scenarijaus juosta pagrindiniame ekrane su mygtuku Baigti scenarijų](../images/v4/Scenes/scene_active_banner.png)

Scenarijaus veiksmai galioja, kol:

- baigiasi jo **trukmė** (atliekamas **pabaigos veiksmas** – pranešimas arba perėjimas į kitą scenarijų), arba
- paspaudžiate **Baigti scenarijų** ir baigiate jį rankiniu būdu. Jei po scenarijaus pereinama į kitą, turite du pasirinkimus: **Pereiti prie** tolesnio scenarijaus (aktyvus scenarijus baigiamas, o tolesnis prasideda dabar) arba **Baigti scenarijų** (aktyvus scenarijus baigiamas, o tolesnis neprasideda).

Scenarijus be tolesnio scenarijaus tik paprašo patvirtinti:

![Dialogas Baigti scenarijų](../images/v4/Scenes/scene_end_dialog.png)

Baigiant scenarijų, jo atlikti pakeitimai **atšaukiami** (pavyzdžiui, jo pradėtas profilio keitimas ir laikinas tikslas). Dialoge **Baigti scenarijų** išvardijama, kas bus atšaukta, pvz., *Atšaukti laikiną tikslą*, *Atšaukti profilio keitimą*, *Vėl įjungti SMB* arba *Atšaukti veikimo režimo pakeitimą*. Scenarijaus sukurti terapijos įrašai lieka: tada dialoge rodoma *Terapijos įrašai nebus atšaukti*. Patvirtinimo lange klausiama *Baigti scenarijų „...“ ir atšaukti pakeitimus?* ir išvardijama, kas bus atšaukta, po vieną eilutę kiekvienam pakeitimui: pavyzdžiui, *Atšaukti laikiną tikslą*, *Atšaukti profilio keitimą*, *Vėl įjungti SMB* arba *Atšaukti veikimo režimo pakeitimą*. Terapijos pastabos lieka: tada sąrašo pabaigoje rodoma *Terapijos įrašai nebus atšaukti*. Tą patį patvirtinimo langą matysite, nesvarbu, ar scenarijų baigiate per juostą pagrindiniame ekrane, ar ekrane Scenarijai.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Langas Scenarijai, kai scenarijus aktyvus](../images/v4/Scenes/scenes_sheet_active.png)

Kai trukmė baigiasi savaime, pakeitimai iš karto atšaukiami, o juosta pasikeičia į **Scenarijus baigtas** su mygtuku **Atmesti**. Atmetimas tik pašalina juostą iš ekrano – pats scenarijus jau baigtas, todėl automatizacijos taisyklės ir tolesnis scenarijus veikia jo nelaukdami.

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

## Scenarijų paleidimas automatizacija

Scenarijaus nebūtina paleisti rankiniu būdu – jį už jus gali paleisti **Automatizacija**. Kai automatizacijos taisyklei pridedate veiksmą (**Valdymas → Automatizacija**), veiksmų pasirinkime yra kategorija **Scenarijai**:

- **Paleisti scenarijų** – aktyvuoti scenarijų, kai įvykdomos taisyklės sąlygos (pavyzdžiui, nustatytu laiku, kai kur nors atvykstate arba kai gliukozė peržengia ribą).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Įjungti scenarijų** / **Išjungti scenarijų** – padaryti scenarijų pasiekiamą (arba nepasiekiamą) jo neaktyvuojant.

![Kategorijos „Scenarijai“ veiksmai automatizacijos veiksmų pasirinkime](../images/v4/Scenes/automation_scene_action.png)

Automatizacija taip pat gali **reaguoti į** scenarijų: sąlygų sąraše yra sąlyga **Scenarijus**, todėl taisyklė gali veikti tik tada, kai aktyvus tam tikras scenarijus. Kartu su scenarijaus **pabaigos veiksmu** (atšaukti, pranešti arba pereiti į kitą scenarijų) tai leidžia scenarijams automatiškai prasidėti, tęstis ir baigtis.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scenarijai su pagrindiniu įrenginiu / klientu ir laikrodžiu

**Šiuo metu aktyvus scenarijus sinchronizuojamas** visuose jūsų susietuose įrenginiuose – aktyvuokite jį viename telefone, ir kiti jį taip pat parodys.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Kaip tai veikia, žr. [Pagrindinio įrenginio ↔ kliento valdymas](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### Iš Wear OS laikrodžio

Scenarijai **Wear OS laikrodyje** pasiekiami kaip **plytelė Scenarijus**. Laikrodžio plytelių karuselėje perslinkite iki plytelės **Scenarijus** (jei jos dar nėra, pirmiausia pridėkite ją iš karuselės plytelių sąrašo) ir paspauskite scenarijų, kurį norite paleisti:

![Plytelė Scenarijus Wear OS laikrodyje](../images/v4/Scenes/scene_watch_tile.png)

Plytelėje yra keturios vietos. Pagal numatymą kiekviena vieta **automatiškai** užpildoma kitu iš jūsų įjungtų scenarijų ta tvarka, kokia jie išdėstyti telefone. Norėdami pasirinkti patys, **ilgai palaikykite plytelę** ir atidarykite jos nustatymus: kiekvienai iš keturių vietų galite palikti **Automatiškai**, prisegti **konkretų scenarijų** arba pasirinkti **Nėra**, kad vieta liktų tuščia. Vieta, prisegta prie scenarijaus, kuris vėliau buvo ištrintas arba išjungtas, rodo **Nepasiekiama** – pasirinkite jai kitą scenarijų.

Tada laikrodis parodo patvirtinimą – paspauskite **✓**, kad aktyvuotumėte, arba perbraukite atgal, kad atšauktumėte:

![Scenarijaus patvirtinimas laikrodyje](../images/v4/Scenes/scene_watch_confirm.png)

Kaip ir kliente, **patvirtinimą sudaro ir scenarijų paleidžia pagrindinis įrenginys**; laikrodis tik perduoda užklausą (per kliento telefoną, jei laikrodis susietas su klientu).

Kol scenarijus veikia – arba telefone vis dar rodoma jo juosta **Scenarijus baigtas** – plytelėje rodomas mygtukas **Baigti**, o po juo scenarijaus pavadinimas. Paspauskite jį, kad baigtumėte aktyvų scenarijų arba pašalintumėte likusią juostą tiesiai nuo riešo.

Jei po veikiančio scenarijaus pereinama į kitą, plytelėje taip pat rodomas mygtukas **Praleisti**, o po juo tolesnio scenarijaus pavadinimas. Tai tie patys du pasirinkimai kaip ir telefone:

- **Baigti** – aktyvus scenarijus baigiamas. Patvirtinime nurodoma, kad tolesnis scenarijus neprasidės.
- **Praleisti** – aktyvus scenarijus baigiamas, o tolesnis scenarijus prasideda dabar. Patvirtinime nurodomi abu scenarijai.

Laikrodžio [ekrane „Ciklo būsena“](#WearOsSmartwatch-loop-status) taip pat rodomas aktyvus scenarijus, likęs jo laikas ir tolesnis scenarijus.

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
