(scenes)=
# Scény (predvoľby pre situácie)

**Scéna** je pomenovaná predvoľba, ktorá použije **viac akcií naraz** – napríklad predvoľba *Spánok*, *Cvičenie* alebo *Choroba*, ktorá jedným ťuknutím prepne profil, nastaví dočasný cieľ, zapne alebo vypne SMB a pridá poznámku do Starostlivosti, voliteľne na nastavený čas.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Čo je scéna

Namiesto toho, aby ste pri každej opakovanej situácii menili viac vecí ručne, nastavíte ich raz ako scénu a aktivujete ju jedným ťuknutím. Scéna môže obsahovať ktorékoľvek z týchto akcií:

- **Prepnutie profilu** – prepne profil a/alebo ho zmení na percento (napr. 70 %).
- **Dočasný cieľ** – nastaví dočasný cieľ (napr. *Aktivita*, *Pred jedlom* alebo vlastnú hodnotu).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Režim okruhu** – zmení režim prevádzky (napr. na opatrnejší režim).
- **Poznámka v Starostlivosti** – zaznamená udalosť (napr. *Pohyb*, *Choroba*), aby sa zobrazila v grafe a v Nightscoute.

Scéna má aj **trvanie** – pevný čas (minúty/hodiny/dni) alebo *Neurčitý (manuálne ukončenie)* – a **akciu po skončení**, ktorá sa vykoná, keď scéna skončí: buď **notifikáciu**, alebo môže scéna **nadviazať** na inú scénu (napríklad *Choroba → Cvičenie*).

---

## Správa scén

Otvorte **Spravovať → Scény**, kde môžete scény prezerať, vytvárať, upravovať, povoliť/zakázať a meniť ich poradie.

![Obrazovka správy scén](../images/v4/Scenes/scenes_list.png)

Každá karta scény zobrazuje:

- **políčko** na povolenie/zakázanie scény,
- **ikonu** a **názov**,
- zhrnutie – *„N akcií, trvanie“* a **→ nadväzujúcu scénu**, ak scéna nadväzuje na inú,
- a tri tlačidlá: **▶ aktivovať**, **✏️ upraviť**, **🗑️ vymazať**.

Novú scénu vytvoríte ťuknutím na tlačidlo **+**.

---

## Vytvorenie alebo úprava scény

### Začať od šablóny

Ak chcete scénu **vytvoriť**, ťuknite na obrazovke Scény na tlačidlo **+**. Prvý krok je **Začať od šablóny**: vyberte si hotovú scénu pre bežnú situáciu – *Cvičenie*, *Choroba*, *Choroba – vracanie*, *Spánok*, *Noc po cvičení*, *Pred jedlom*, *Alkohol*, *Šoférovanie*, *Kúpanie*, *Luteálna fáza*, *Horúce počasie*, *Lekársky zákrok* – alebo začnite s *Prázdnou* scénou. Každá šablóna **predvyplní odporúčané akcie** a všetko môžete upraviť v ďalších krokoch. Napríklad šablóna *Spánok* trvá 8 hodín a nastaví dočasný cieľ: vyberie vašu predvoľbu dočasného cieľa *Voliteľný*, ak ju máte, inak predvoľbu vyberiete v kroku *Dočasný cieľ*.

![„Začať od šablóny“ – výber východiskového bodu](../images/v4/Scenes/templates_picker.png)

Keď vyberiete šablónu, zobrazí sa vysvetlenie jej účelu – *kedy* a *prečo* ju použiť – a až potom pokračujete:

![Vysvetlenie šablóny](../images/v4/Scenes/template_explanation.png)

### Prechod cez akcie

Zvyšok editora je krátky sprievodca **krok za krokom**. Každý krok je jeden typ akcie s prepínačom *„Zahrnúť … do scény“* – zapnite ho iba pri akciách, ktoré má táto scéna vykonať, a ostatné nechajte vypnuté.

![Editor scény – krok Prepnutie profilu](../images/v4/Scenes/scene_editor.png)

Krokmi prechádzate tlačidlami **Ďalej**/**Späť**: *Prepnutie profilu*, *Dočasný cieľ*, *SMB*, *Režim okruhu*, *Poznámka v Starostlivosti*, potom **trvanie**, **akcia po skončení** (notifikácia alebo nadviazanie na inú scénu) a nakoniec **názov a ikona** scény. Keď skončíte, scénu uložte. (Ak chcete existujúcu scénu **upraviť**, ťuknite na jej tlačidlo **✏️** – dostanete sa priamo do týchto krokov.)

Každý krok začína krátkym vysvetlením, čo akcia robí. Kroky vyzerajú takto, tu so šablónou *Cvičenie*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Krok Dočasný cieľ](../images/v4/Scenes/scene_editor_step3.png)

**SMB** – zapne alebo vypne SMB, kým je scéna aktívna:

![Krok SMB](../images/v4/Scenes/scene_editor_step4.png)

**Režim prevádzky** – voliteľne zmení režim okruhu:

![Krok Režim prevádzky](../images/v4/Scenes/scene_editor_step5.png)

**Starostlivosť** – typ udalosti a poznámka, ktoré sa zaznamenajú:

![Krok Starostlivosť](../images/v4/Scenes/scene_editor_step6.png)

**Trvanie** – ako dlho zostane scéna aktívna; 0 znamená, kým ju sami neukončíte:

![Krok Trvanie](../images/v4/Scenes/scene_editor_step7.png)

**Nadväzujúca scéna** – voliteľne scéna, ktorá sa spustí, keď táto skončí:

![Krok Nadväzujúca scéna](../images/v4/Scenes/scene_editor_followup.png)

**Scéna** – názov a ikona. Uložte stlačením **Dokončiť**:

![Krok názov a ikona](../images/v4/Scenes/scene_editor_step9.png)

---

## Aktivácia scény

Scénu aktivujete zo zoznamu **Scény** (tlačidlo **▶**) alebo z položky **Scény** na spodnej navigačnej lište. V paneli **Scény** na spodnej navigačnej lište má každá scéna rovnaké zhrnutie ako v zozname scén. **Ceruzka** v hornej časti panela otvorí **Spravovať → Scény**, kde môžete scény vytvárať alebo upravovať.

![Panel Scény na spodnej navigačnej lište](../images/v4/Scenes/scenes_sheet.png)

Ak je zapnutá [ochrana bolusu](#Preferences-protection), **AAPS** si ju vyžiada pred spustením alebo ukončením scény. Na zmenu scény je namiesto toho potrebná [ochrana nastavení](#Preferences-settings-protection).

Pred použitím čohokoľvek sa zobrazí **potvrdenie**, ktoré presne vypíše, čo scéna urobí, aby ste to mohli skontrolovať:

![Potvrdenie aktivácie scény so zoznamom akcií](../images/v4/Scenes/scene_confirmation.png)

Ak scéna nadväzuje na inú, potvrdenie končí znakom **→** a názvom nadväzujúcej scény, rovnako ako v zozname scén.

Keď scénu spustíte z položky **Scény** na spodnej navigačnej lište, potvrdenie je jednoduchšie dialógové okno s rovnakým zoznamom akcií. Aktivujte stlačením **OK**:

![Potvrdenie scény pri spustení zo spodnej navigačnej lišty](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Po potvrdení sa akcie použijú a **aktívna scéna** sa zobrazí v hornej časti prehľadu s tlačidlom **Ukončiť scénu**. Ak scéna nadväzuje na inú, banner uvádza aj názov nadväzujúcej scény:

![Banner aktívnej scény v prehľade s tlačidlom Ukončiť scénu](../images/v4/Scenes/scene_active_banner.png)

Akcie scény platia, kým:

- neskončí jej **trvanie** (vykoná sa **akcia po skončení** – notifikácia alebo nadviazanie na ďalšiu scénu), alebo
- neťuknete na **Ukončiť scénu** a neukončíte ju ručne. Ak scéna nadväzuje na inú, máte dve možnosti: **Prejsť na** nadväzujúcu scénu (aktívna scéna skončí a nadväzujúca sa spustí hneď), alebo **Ukončiť scénu** (aktívna scéna skončí a nadväzujúca sa nespustí).

Scéna bez nadväzujúcej scény sa iba spýta na potvrdenie:

![Dialógové okno Ukončiť scénu](../images/v4/Scenes/scene_end_dialog.png)

Ukončenie scény **vráti späť** zmeny, ktoré urobila (napríklad prepnutie profilu a dočasný cieľ, ktoré spustila). Dialóg **Ukončiť scénu** uvádza, čo sa vráti späť, napríklad *Zrušiť dočasný cieľ*, *Vrátiť zmenu profilu*, *Znovu povoliť SMB* alebo *Zrušiť prepísanie režimu prevádzky*. Záznamy v Starostlivosti vytvorené scénou zostanú: dialóg potom uvádza *Záznamy v Starostlivosti sa nevrátia späť*. Potvrdenie sa pýta *Ukončiť scénu "..." a vrátiť zmeny?* a vypíše, čo sa vráti späť, jeden riadok za každú zmenu: napríklad *Zrušiť dočasný cieľ*, *Vrátiť zmenu profilu*, *Znovu povoliť SMB* alebo *Zrušiť prepísanie režimu prevádzky*. Poznámky v Starostlivosti zostanú: zoznam potom končí riadkom *Záznamy v Starostlivosti sa nevrátia späť*. Rovnaké potvrdenie dostanete, či scénu ukončíte z bannera na hlavnej obrazovke, alebo z obrazovky Scény.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Panel Scény počas aktívnej scény](../images/v4/Scenes/scenes_sheet_active.png)

Keď trvanie skončí samo, zmeny sa hneď vrátia späť a banner sa zmení na **Scéna ukončená** s tlačidlom **Zatvoriť**. Zatvorenie iba odstráni banner z obrazovky – samotná scéna už skončila, takže pravidlá automatizácie a nadväzujúca scéna pokračujú bez čakania naň.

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

## Spúšťanie scén z automatizácie

Scénu nemusíte spúšťať ručne – môže ju za vás spustiť **Automatizácia**. Keď do pravidla automatizácie (**Spravovať → Automatizácia**) pridávate akciu, výber akcií má kategóriu **Scény**:

- **Spustiť scénu** – aktivuje scénu, keď sa splnia spúšťače pravidla (napríklad v nastavenom čase, keď niekam prídete, alebo keď glykémia prekročí hranicu).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Povoliť scénu** / **Zakázať scénu** – scénu sprístupní (alebo ju urobí nedostupnou) bez toho, aby ju aktivovala.

![Akcie „Scény“ vo výbere akcií automatizácie](../images/v4/Scenes/automation_scene_action.png)

Automatizácia môže na scénu aj **reagovať**: zoznam spúšťačov obsahuje spúšťač **Scéna**, takže pravidlo sa môže vykonať iba vtedy, keď je aktívna určitá scéna. V kombinácii s **akciou po skončení** scény (vrátenie späť, notifikácia alebo nadviazanie na inú scénu) sa tak scény môžu automaticky spúšťať, nadväzovať na seba a končiť.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scény s Master/Client a hodinkami

**Práve aktívna scéna sa synchronizuje** na všetky vaše spárované zariadenia – aktivujte ju na jednom telefóne a ostatné ju zobrazia tiež.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Ako to funguje, pozrite [Ovládanie Master ↔ Client](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### Z hodiniek s Wear OS

Scény sú na **hodinkách s Wear OS** dostupné ako **dlaždica Scéna**. V karuseli dlaždíc na hodinkách prejdite potiahnutím na dlaždicu **Scéna** (ak tam ešte nie je, najprv ju pridajte zo zoznamu dlaždíc) a ťuknite na scénu, ktorú chcete spustiť:

![Dlaždica Scéna na hodinkách s Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Dlaždica má štyri pozície. Predvolene sa každá pozícia vyplní **automaticky** ďalšou z vašich povolených scén, v poradí ako v telefóne. Ak si chcete vybrať sami, **dlho podržte dlaždicu** a otvorte jej nastavenia: pre každú zo štyroch pozícií môžete ponechať **Automatická**, pripnúť **konkrétnu scénu** alebo zvoliť **Žiadny**, aby pozícia zostala prázdna. Pozícia pripnutá na scénu, ktorá bola medzitým vymazaná alebo zakázaná, zobrazuje **Nedostupná** – vyberte pre ňu inú scénu.

Hodinky potom zobrazia potvrdenie – ťuknutím na **✓** scénu aktivujete, potiahnutím späť ju zrušíte:

![Potvrdenie scény na hodinkách](../images/v4/Scenes/scene_watch_confirm.png)

Rovnako ako pri klientovi, **potvrdenie vytvorí a scénu spustí master**; hodinky iba prenesú požiadavku (cez telefón klienta, ak sú hodinky spárované s klientom).

Kým scéna beží – alebo sa na telefóne ešte zobrazuje jej banner **Scéna ukončená** – dlaždica zobrazuje tlačidlo **Koniec** a pod ním názov scény. Ťuknutím naň môžete priamo zo zápästia ukončiť aktívnu scénu alebo odstrániť zostávajúci banner.

Ak bežiaca scéna nadväzuje na inú, dlaždica zobrazuje aj tlačidlo **Preskočiť** a pod ním názov nadväzujúcej scény. Sú to tie isté dve možnosti ako v telefóne:

- **Koniec** – aktívna scéna skončí. Potvrdenie vám oznámi, že nadväzujúca scéna sa nespustí.
- **Preskočiť** – aktívna scéna skončí a nadväzujúca scéna sa spustí hneď. Potvrdenie uvádza obe scény.

[Obrazovka Stav okruhu](#WearOsSmartwatch-loop-status) na hodinkách tiež zobrazuje aktívnu scénu, zostávajúci čas a nadväzujúcu scénu.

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
