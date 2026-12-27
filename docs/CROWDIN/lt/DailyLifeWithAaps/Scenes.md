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
- **SMB įjungimas / išjungimas** – įjunkite arba išjunkite super mikro bolusus, kol scenarijus aktyvus. Scenarijus nekeičia jūsų nustatymo **Naudoti SMB**: kol jis veikia, sprendžia scenarijus, o nustatymas vėl galioja, kai scenarijus baigiasi.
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

**Laikinas tikslas** – įveskite tikslo reikšmę. Po juo esantys mygtukai **Įkelti tikslą iš** nukopijuoja vieno iš jūsų laikino tikslo ruošinių tikslą. Scenarijus išlaiko savo reikšmę: jei vėliau pakeisite ruošinį, scenarijus nepasikeis.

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

Kol scenarijus aktyvus, apatinės navigacijos langas **Scenarijai** lieka pasiekiamas, kad galėtumėte paleisti kitą scenarijų:

![Langas Scenarijai, kai scenarijus aktyvus](../images/v4/Scenes/scenes_sheet_active.png)

Kai trukmė baigiasi savaime, pakeitimai iš karto atšaukiami, o juosta pasikeičia į **Scenarijus baigtas** su mygtuku **Atmesti**. Atmetimas tik pašalina juostą iš ekrano – pats scenarijus jau baigtas, todėl automatizacijos taisyklės ir tolesnis scenarijus veikia jo nelaukdami.

(scenes-change-running)=
### Veikiančio scenarijaus keitimas

Norint pakoreguoti scenarijų, jo baigti nereikia. Kol scenarijus veikia, kortelė lango **Scenarijai** viršuje rodo, ką jis dabar daro: **profilio procentą**, **tikslą**, **SMB** ir **pabaigos** laiką. Norėdami atidaryti langą, apatinėje navigacijoje bakstelėkite **Scenarijai** arba pagrindiniame ekrane bakstelėkite scenarijaus juostą.

- Reikšmę keiskite mygtukais **−** ir **+**. Profilio procentas keičiasi žingsniais po 5. Pakeista reikšmė rodoma akcento spalva.
- Bakstelėkite **Taikyti**. Kaip ir paleidžiant scenarijų, prieš ką nors taikant gausite patvirtinimą, kuriame nurodytas pakeitimas.
- **Baigti** užbaigia scenarijų.

Reikšmė, kurios scenarijus nenustato, rodo tai, kas galioja dabar. Jei ją pakeisite, ji taps scenarijaus dalimi ir baigsis kartu su juo. Scenarijus be pabaigos rodo *Kol patys baigsite*: jo pabaigos perkelti negalima. Pabaigos pakeitimas nieko naujo į pompą nesiunčia; tolesnis scenarijus persikelia kartu su nauja pabaiga.

(scenes-ongoing)=
### Vienkartinis scenarijus

Kai neveikia joks scenarijus, kortelė lango **Scenarijai** viršuje vadinasi **Vienkartinis** (*Laikinai pakeisti profilio procentą, tikslą arba SMB*). Bakstelėkite ją, kad atidarytumėte, nustatykite norimas reikšmes ir pabaigos laiką, tada bakstelėkite **Pradėti**. Taip paleidžiamas scenarijus, sudarytas tik iš šių reikšmių:

- Jis neišsaugomas jūsų scenarijų sąraše.
- Jis visada turi pabaigą. Kortelė siūlo vieną valandą nuo dabar; pakeiskite ją pagal poreikį.
- Paleistas jis elgiasi kaip bet kuris kitas scenarijus: galite jį keisti arba baigti toje pačioje kortelėje.

Dėl vienkartinio scenarijaus apatinės navigacijos mygtukas **Scenarijai** rodomas net tada, kai nesate sukūrę jokio scenarijaus.

(scenes-locks)=
### Ko negalima keisti, kol veikia scenarijus

Veikiančiam scenarijui priklauso laikinas tikslas ir profilis, kad jam pasibaigus būtų galima atšaukti tai, ką jis nustatė. Kol veikia scenarijus:

- Atskiras **profilio keitimas** arba **laikinas tikslas** atmetamas su pranešimu *Vykdomas scenarijus „…“. Pakeiskite tai scenarijuje arba pirmiausia baikite scenarijų.* Taip yra ir telefone, ir **AAPSClient**, ir SMS komandose, ir laikrodyje. Vietoj to pakeiskite reikšmę scenarijuje (žr. aukščiau) arba baikite scenarijų.
- Pagrindiniame ekrane bakstelėjus profilį arba tikslą, vietoj profilio arba laikino tikslo ekrano atidaromas langas **Scenarijai**.
- Laikinas tikslas **Hipo** leidžiamas visada, taip pat ir jo užbaigimas. Kol veikia laikinas tikslas „Hipo“, tikslas pagrindiniame ekrane kaip įprasta atidaro laikino tikslo ekraną.
- Bolusas su laikinu tikslu *Netrukus valgysiu* vis tiek suleidžiamas. Praleidžiamas tik laikinas tikslas, o patvirtinime rašoma *Laikinas tikslas nenustatytas: vykdomas scenarijus „…“*.
- [Autotune](../AdvancedOptions/Autotune.md) išsaugo suderintą profilį, bet su profilio keitimu laukia, kol scenarijus baigsis.
- **Veikimo režimas** ir nustatymas **Naudoti SMB** neužrakinami. Po nustatymu **Naudoti SMB** pastaba nurodo, kada SMB sprendžia scenarijus, pavyzdžiui, *Scenarijus Sportas išjungia SMB. Šis nustatymas vėl galios, kai scenarijus baigsis.* Kai scenarijus išjungia SMB, ciklo rezultate rašoma *SMB išjungė scenarijus …*. Scenarijus gali ir įjungti SMB, bet jūsų mokymo etapai, pompa, veikimo režimas ir maks. AIO vis tiek gali uždrausti SMB.

---

## Scenarijų paleidimas automatizacija

Scenarijaus nebūtina paleisti rankiniu būdu – jį už jus gali paleisti **Automatizacija**. Kai automatizacijos taisyklei pridedate veiksmą (**Valdymas → Automatizacija**), veiksmų pasirinkime yra kategorija **Scenarijai**:

- **Paleisti scenarijų** – aktyvuoti scenarijų, kai įvykdomos taisyklės sąlygos (pavyzdžiui, nustatytu laiku, kai kur nors atvykstate arba kai gliukozė peržengia ribą).
- **Sustabdyti scenarijų** – baigti scenarijų, kol nepasibaigė jo trukmė, pavyzdžiui, kai išvykstate iš kurios nors vietos. Jis baigia pasirinktą scenarijų tik tada, jei būtent tas scenarijus dabar veikia, ir nepaleidžia tolesnio scenarijaus.
- **Įjungti scenarijų** / **Išjungti scenarijų** – padaryti scenarijų pasiekiamą (arba nepasiekiamą) jo neaktyvuojant.

![Kategorijos „Scenarijai“ veiksmai automatizacijos veiksmų pasirinkime](../images/v4/Scenes/automation_scene_action.png)

Automatizacija taip pat gali **reaguoti į** scenarijų: sąlygų sąraše yra sąlyga **Scenarijus**, todėl taisyklė gali veikti tik tada, kai aktyvus tam tikras scenarijus. Kartu su scenarijaus **pabaigos veiksmu** (atšaukti, pranešti arba pereiti į kitą scenarijų) tai leidžia scenarijams automatiškai prasidėti, tęstis ir baigtis.

Kol veikia scenarijus, automatizacijos veiksmai, kurie pradeda arba sustabdo laikiną tikslą, keičia profilį arba profilio procentą, nevykdomi, nes šios reikšmės priklauso scenarijui. Kad viena taisyklė galėtų perjungti iš vieno scenarijaus į kitą arba po scenarijaus nustatyti laikiną tikslą, taisyklės veiksmų sąraše pirmuoju įrašykite **Sustabdyti scenarijų** – žr. [veiksmų tvarka](#Automations-order-of-actions).

---

## Scenarijai su pagrindiniu įrenginiu / klientu ir laikrodžiu

**Šiuo metu aktyvus scenarijus sinchronizuojamas** visuose jūsų susietuose įrenginiuose – aktyvuokite jį viename telefone, ir kiti jį taip pat parodys.

Susietas **klientas** (**AAPSClient**) taip pat gali aktyvuoti, keisti arba baigti scenarijų ir paleisti vienkartinį scenarijų: užklausa siunčiama **pagrindiniam įrenginiui**, kuris parengia patvirtinimą ir pritaiko jį savo būsenai. Tam reikia [vaidmens](#client-master-control-roles) *Prižiūrintis asmuo* arba aukštesnio ir tos pačios **AAPS** versijos abiejuose telefonuose. Kaip tai veikia, žr. [Pagrindinio įrenginio ↔ kliento valdymas](../RemoteFeatures/ClientMasterControl.md).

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
