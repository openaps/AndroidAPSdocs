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
- **SMB uključen/isključen** — uključite ili isključite super mikro boluse dok je scena aktivna. Scena ne mijenja vašu postavku **Omogući SMB**: dok je aktivna, odlučuje scena, a postavka ponovno vrijedi kada scena završi.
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

**Privremeni cilj** — unesite ciljnu vrijednost. Gumbi **Učitaj cilj iz predloška** ispod njega kopiraju cilj jednog od vaših predložaka privremenog cilja. Scena zadržava vlastitu vrijednost: ako kasnije promijenite predložak, scena se ne mijenja.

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

Dok je scena aktivna, ploča **Scene** u donjoj navigacijskoj traci ostaje dostupna za pokretanje druge scene:

![Ploča Scene dok je scena aktivna](../images/v4/Scenes/scenes_sheet_active.png)

Kada trajanje istekne samo od sebe, promjene se odmah poništavaju, a traka se mijenja u **Scena završena** s gumbom **Odbaci**. Odbacivanje samo uklanja traku sa zaslona — sama scena je već završila, pa pravila automatizacije i povezana scena nastavljaju bez čekanja na to.

(scenes-change-running)=
### Promjena aktivne scene

Ne morate završiti scenu da biste je prilagodili. Dok je scena aktivna, kartica na vrhu ploče **Scene** prikazuje što scena sada radi: **postotak profila**, **cilj**, **SMB** i vrijeme **završetka**. Da otvorite ploču, dodirnite **Scene** u donjoj navigacijskoj traci ili dodirnite traku scene na glavnom zaslonu.

- Vrijednost mijenjate gumbima **−** i **+**. Postotak profila mijenja se u koracima od 5. Promijenjena vrijednost prikazuje se u boji isticanja.
- Dodirnite **Primijeni**. Kao i kod pokretanja scene, dobivate potvrdu s popisom promjena prije nego što se išta primijeni.
- **Završi** završava scenu.

Vrijednost koju scena ne postavlja prikazuje ono što sada vrijedi. Ako je promijenite, postaje dio scene i završava s njom. Scena bez završetka prikazuje *Dok je ne završite*: njezin završetak ne može se pomaknuti. Promjena završetka ne šalje ništa novo pumpi; sljedeća scena pomiče se s novim završetkom.

(scenes-ongoing)=
### Scena Privremena

Kada nijedna scena nije aktivna, kartica na vrhu ploče **Scene** zove se **Privremena** (*Na neko vrijeme promijenite postotak profila, cilj ili SMB*). Dodirnite je da je otvorite, postavite željene vrijednosti i vrijeme završetka, a zatim dodirnite **Započni**. Time se pokreće scena koja se sastoji samo od tih vrijednosti:

- Ne sprema se na vaš popis scena.
- Uvijek ima završetak. Kartica predlaže završetak za jedan sat; pomaknite ga prema potrebi.
- Kada se pokrene, ponaša se kao svaka druga scena: možete je promijeniti ili završiti s iste kartice.

Zbog scene Privremena gumb **Scene** u donjoj navigacijskoj traci prikazuje se i kada niste izradili nijednu scenu.

(scenes-locks)=
### Što ne možete mijenjati dok je scena aktivna

Aktivna scena upravlja privremenim ciljem i profilom, kako bi njezin završetak mogao poništiti ono što je postavila. Dok je scena aktivna:

- Sama **zamjena profila** ili sam **privremeni cilj** odbijaju se, uz poruku *Scena „…“ je aktivna. Promijenite to u sceni ili najprije završite scenu.* Isto vrijedi s telefona, iz **AAPSClienta**, putem SMS naredbi i sa sata. Umjesto toga promijenite vrijednost u sceni (pogledajte gore) ili završite scenu.
- Na glavnom zaslonu dodir na profil ili na cilj otvara ploču **Scene** umjesto zaslona Profil ili Privremeni cilj.
- Privremeni cilj **Hipo** uvijek je dopušten, kao i njegovo završavanje. Dok je privremeni cilj Hipo aktivan, cilj na glavnom zaslonu otvara zaslon Privremeni cilj kao i obično.
- Bolus s privremenim ciljem *Prije obroka* i dalje se isporučuje. Izostavlja se samo privremeni cilj, a potvrda navodi *Privremeni cilj nije postavljen: scena „…“ je aktivna*.
- [Autotune](../AdvancedOptions/Autotune.md) zadržava svoj podešeni profil, ali sa zamjenom profila čeka dok scena ne završi.
- **Način rada** i postavka **Omogući SMB** nisu zaključani. Ispod **Omogući SMB** napomena vam govori kada scena odlučuje o SMB-u, na primjer *Scena Sport isključuje SMB. Ova postavka ponovno vrijedi kada scena završi.* Kada scena isključi SMB, rezultat petlje navodi *SMB je isključila scena …*. Scena može i uključiti SMB, ali vaši Ciljevi, vaša pumpa, način rada i maks. aktivni inzulin (IOB) i dalje mogu zabraniti SMB.

---

## Pokretanje scena iz automatizacije

Scenu ne morate pokretati ručno — **Automatizacija** to može učiniti umjesto vas. Kada pravilu automatizacije dodajete radnju (**Upravljanje → Automatizacija**), izbornik radnji ima kategoriju **Scene**:

- **Pokreni scenu** — aktivira scenu kada se aktiviraju okidači pravila (na primjer u zadano vrijeme, kada negdje stignete ili kada glukoza prijeđe neku granicu).
- **Zaustavi scenu** — završava scenu prije isteka njezina trajanja, na primjer kada napustite neko mjesto. Završava odabranu scenu samo ako je to scena koja je sada aktivna i ne pokreće sljedeću scenu.
- **Omogući scenu** / **Onemogući scenu** — scena postaje dostupna (ili nedostupna), ali se ne aktivira.

![Radnje „Scene“ u izborniku radnji automatizacije](../images/v4/Scenes/automation_scene_action.png)

Automatizacija može i **reagirati na** scenu: popis okidača sadrži okidač **Scena**, pa se pravilo može izvoditi samo dok je određena scena aktivna. Zajedno sa **završnom radnjom** scene (poništavanje, obavijest ili povezivanje s drugom scenom) scene se tako mogu automatski pokretati, nastavljati jedna na drugu i završavati.

Dok je scena aktivna, radnje Automatizacije koje pokreću ili zaustavljaju privremeni cilj, mijenjaju profil ili mijenjaju postotak profila ne izvršavaju se, jer tim vrijednostima upravlja scena. Da bi jedno pravilo moglo prijeći s jedne scene na sljedeću ili postaviti privremeni cilj nakon scene, stavite **Zaustavi scenu** na prvo mjesto u popisu radnji pravila — pogledajte [redoslijed radnji](#Automations-order-of-actions).

---

## Scene s glavnim uređajem/klijentom i satom

**Trenutno aktivna scena sinkronizira se** na svim vašim uparenim uređajima — aktivirajte je na jednom telefonu i prikazat će se i na ostalima.

Upareni **klijent** (**AAPSClient**) također može aktivirati, promijeniti ili završiti scenu te pokrenuti scenu Privremena: zahtjev se šalje **glavnom uređaju**, koji sam sastavlja potvrdu i primjenjuje je na vlastito stanje. Za to je potrebna [uloga](#client-master-control-roles) *Njegovatelj* ili viša te ista verzija **AAPS-a** na oba telefona. Kako to radi, pogledajte na stranici [Upravljanje glavni uređaj ↔ klijent (potpisano daljinsko upravljanje)](../RemoteFeatures/ClientMasterControl.md).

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
