(scenes)=
# Scény (předvolby situací)

**Scéna** je pojmenovaná předvolba, která provede **více akcí najednou** – například předvolba *Spánek*, *Cvičení* nebo *Nemoc*, která jedním klepnutím přepne profil, nastaví dočasný cíl, zapne nebo vypne SMB a přidá poznámku do Péče, případně na nastavenou dobu.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Co je scéna

Místo toho, abyste při každé opakující se situaci ručně měnili několik věcí, nastavíte je jednou jako scénu a aktivujete ji jedním klepnutím. Scéna může obsahovat kteroukoli z těchto akcí:

- **Přepnutí profilu** – přepne profil a/nebo ho upraví procentem (např. 70 %).
- **Dočasný cíl** – nastaví dočasný cíl (např. *Aktivita*, *Před jídlem* nebo vlastní hodnotu).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Režim smyčky** – změní režim smyčky (např. na opatrnější režim).
- **Poznámka v Péči** – zaznamená událost (např. *Cvičení*, *Nemoc*), aby se zobrazila v grafu a v Nightscoutu.

Scéna má také **trvání** – pevně danou dobu (minuty/hodiny/dny) nebo *Neurčený (ruční ukončení)* – a **koncovou akci**, která se provede, když scéna skončí: buď **oznámení**, nebo může scéna **navázat** na další scénu (například *Nemoc → Cvičení*).

---

## Správa scén

Otevřete **Spravovat → Scény**, kde můžete scény zobrazit, vytvořit, upravit, povolit/zakázat a změnit jejich pořadí.

![Obrazovka pro správu scén](../images/v4/Scenes/scenes_list.png)

Každá karta scény ukazuje:

- **zaškrtávací políčko** pro povolení/zakázání scény,
- **ikonu** a **název**,
- souhrn – *„N akcí, trvání“* – a **→ navazující scénu**, pokud na scénu navazuje další,
- a tři tlačítka: **▶ aktivovat**, **✏️ upravit**, **🗑️ smazat**.

Novou scénu vytvoříte klepnutím na tlačítko **+**.

---

## Vytvoření nebo úprava scény

### Začít ze šablony

Scénu **vytvoříte** klepnutím na tlačítko **+** na obrazovce Scény. Prvním krokem je **Začít ze šablony**: vyberte hotovou scénu pro běžnou situaci – *Cvičení*, *Nemoc*, *Nemoc — zvracení*, *Spánek*, *Noc po cvičení*, *Před jídlem*, *Alkohol*, *Řízení*, *Koupání*, *Luteální fáze*, *Horké počasí*, *Lékařský zákrok* – nebo začněte *Prázdnou* scénou. Každá šablona **předvyplní doporučené akce** a vše můžete upravit v dalších krocích. Například šablona *Spánek* trvá 8 hodin a nastaví dočasný cíl: vybere vaši předvolbu dočasného cíle *Volitelný*, pokud ji máte, jinak předvolbu vyberete v kroku *Dočasný cíl*.

![„Začít ze šablony“ – výběr počátečního bodu](../images/v4/Scenes/templates_picker.png)

Po výběru šablony se nejprve vysvětlí její účel – *kdy* a *proč* ji použít – a teprve potom pokračujete:

![Vysvětlení šablony](../images/v4/Scenes/template_explanation.png)

### Projděte akce krok za krokem

Zbytek editoru je krátký průvodce **krok za krokem**. Každý krok je jeden typ akce s přepínačem *„Zahrnout … do scény“* – zapněte ho jen u akcí, které má tato scéna provést, a ostatní nechte vypnuté.

![Editor scény – krok Přepnutí profilu](../images/v4/Scenes/scene_editor.png)

Kroky procházejte tlačítky **Další**/**Zpět**: *Přepnutí profilu*, *Dočasný cíl*, *SMB*, *Režim smyčky*, *Poznámka v Péči*, potom **trvání**, **koncová akce** (oznámení nebo navázání na další scénu) a nakonec **název a ikona** scény. Až budete hotovi, uložte. (Pro **úpravu** existující scény klepněte na její tlačítko **✏️** – dostanete se přímo do těchto kroků.)

Každý krok začíná krátkým vysvětlením, co akce dělá. Kroky vypadají takto, zde se šablonou *Cvičení*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Krok Dočasný cíl](../images/v4/Scenes/scene_editor_step3.png)

**SMB** – povolí nebo zakáže SMB, dokud je scéna aktivní:

![Krok SMB](../images/v4/Scenes/scene_editor_step4.png)

**Režim smyčky** – volitelně změní režim smyčky:

![Krok Režim smyčky](../images/v4/Scenes/scene_editor_step5.png)

**Péče** – typ události a poznámka, které se zaznamenají:

![Krok Péče](../images/v4/Scenes/scene_editor_step6.png)

**Trvání** – jak dlouho zůstane scéna aktivní; 0 znamená, dokud ji sami neukončíte:

![Krok Trvání](../images/v4/Scenes/scene_editor_step7.png)

**Navazující scéna** – volitelně scéna, která se spustí, když tato skončí:

![Krok Navazující scéna](../images/v4/Scenes/scene_editor_followup.png)

**Scéna** – název a ikona. Uložte stisknutím **Dokončit**:

![Krok Název a ikona](../images/v4/Scenes/scene_editor_step9.png)

---

## Aktivace scény

Scénu aktivujete ze seznamu **Scény** (tlačítko **▶**) nebo z položky **Scény** ve spodní navigaci. V panelu **Scény** ve spodní navigaci ukazuje každá scéna stejný souhrn jako v seznamu scén. **Tužka** nahoře v panelu otevře **Spravovat → Scény**, kde scény vytvoříte nebo upravíte.

![Panel Scény ve spodní navigaci](../images/v4/Scenes/scenes_sheet.png)

Pokud je zapnutá [ochrana bolusu](#Preferences-protection), **AAPS** se na ni zeptá před spuštěním nebo ukončením scény. Pro změnu scény je místo toho potřeba [ochrana nastavení](#Preferences-settings-protection).

Než se cokoli provede, zobrazí se **potvrzení** s přesným seznamem toho, co scéna udělá, abyste to mohli zkontrolovat:

![Potvrzení aktivace scény se seznamem jejích akcí](../images/v4/Scenes/scene_confirmation.png)

Pokud na scénu navazuje další, potvrzení končí znakem **→** a názvem navazující scény, stejně jako v seznamu scén.

Když scénu spustíte z položky **Scény** ve spodní navigaci, potvrzení je jednodušší dialog se stejným seznamem akcí. Aktivujte stisknutím **OK**:

![Potvrzení scény při spuštění ze spodní navigace](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Po potvrzení se akce provedou a **aktivní scéna** se zobrazí nahoře na přehledu s tlačítkem **Ukončit scénu**. Pokud na scénu navazuje další, banner uvádí i název navazující scény:

![Banner aktivní scény na přehledu s tlačítkem Ukončit scénu](../images/v4/Scenes/scene_active_banner.png)

Akce scény platí, dokud:

- neskončí její **trvání** (provede se **koncová akce** – oznámení, nebo navázání na další scénu), nebo
- ji ručně neukončíte klepnutím na **Ukončit scénu**. Pokud na scénu navazuje další, máte dvě možnosti: **Přeskočit na** navazující scénu (aktivní scéna skončí a navazující se spustí hned), nebo **Ukončit scénu** (aktivní scéna skončí a navazující se nespustí).

Scéna bez navazující scény vás jen požádá o potvrzení:

![Dialog Ukončit scénu](../images/v4/Scenes/scene_end_dialog.png)

Ukončení scény **vrátí** změny, které provedla (například přepnutí profilu a dočasný cíl, které spustila). Dialog **Ukončit scénu** uvádí, co se vrátí zpět, například *Zrušit dočasný cíl*, *Vrátit změnu profilu*, *Znovu povolit SMB* nebo *Zrušit přepsání běžícího režimu*. Záznamy péče vytvořené scénou zůstanou: dialog pak uvádí *Záznamy ošetření nebudou vráceny*. Potvrzení se ptá *Ukončit scénu "..." a vrátit změny?* a vypíše, co se vrátí zpět, jeden řádek na každou změnu: například *Zrušit dočasný cíl*, *Vrátit změnu profilu*, *Znovu povolit SMB* nebo *Zrušit přepsání běžícího režimu*. Poznámky v Péči zůstanou: seznam pak končí řádkem *Záznamy ošetření nebudou vráceny*. Stejné potvrzení dostanete, ať scénu ukončíte z banneru na hlavní obrazovce, nebo z obrazovky Scény.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Panel Scény, když je scéna aktivní](../images/v4/Scenes/scenes_sheet_active.png)

Když trvání skončí samo, změny se hned vrátí a banner se změní na **Scéna ukončena** s tlačítkem **Zavřít**. Zavřením se jen odstraní banner z obrazovky – samotná scéna už skončila, takže pravidla automatizace i navazující scéna pokračují a na zavření nečekají.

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

## Spouštění scén z automatizace

Scénu nemusíte spouštět ručně – může ji za vás spustit **Automatizace**. Když do pravidla automatizace přidáváte akci (**Spravovat → Automatizace**), výběr akcí obsahuje kategorii **Scény**:

- **Spustit scénu** – aktivuje scénu, když se splní spouštěče pravidla (například v nastavený čas, když někam dorazíte nebo když glykémie překročí mez).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Povolit scénu** / **Zakázat scénu** – zpřístupní (nebo znepřístupní) scénu, aniž by ji aktivovaly.

![Akce „Scény“ ve výběru akcí automatizace](../images/v4/Scenes/automation_scene_action.png)

Automatizace může na scénu také **reagovat**: seznam spouštěčů obsahuje spouštěč **Scéna**, takže pravidlo se může provést jen tehdy, když je aktivní určitá scéna. Spolu s **koncovou akcí** scény (vrácení změn, oznámení nebo navázání na další scénu) tak mohou scény automaticky začínat, navazovat na sebe a končit.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scény s hlavním zařízením/klientem a s hodinkami

**Právě aktivní scéna se synchronizuje** na všech vašich spárovaných zařízeních – aktivujete ji na jednom telefonu a ostatní ji zobrazí také.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Jak to funguje, popisuje stránka [Ovládání master ↔ klient](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### Z hodinek s Wear OS

Na **hodinkách s Wear OS** jsou scény dostupné jako **dlaždice Scéna**. V řadě dlaždic na hodinkách přejeďte na dlaždici **Scéna** (pokud tam ještě není, nejprve ji přidejte ze seznamu dlaždic) a klepněte na scénu, kterou chcete spustit:

![Dlaždice Scéna na hodinkách s Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Dlaždice má čtyři pozice. Ve výchozím stavu se každá pozice vyplní **automaticky** další z vašich povolených scén, v pořadí jako v telefonu. Pokud chcete vybírat sami, **dlouze stiskněte dlaždici** a otevřete její nastavení: pro každou ze čtyř pozic můžete ponechat **Automaticky**, připnout **konkrétní scénu**, nebo vybrat **Žádná** a pozici nechat prázdnou. Pozice připnutá ke scéně, která byla mezitím smazána nebo zakázána, ukazuje **Nedostupný** – vyberte pro ni jinou scénu.

Hodinky pak zobrazí potvrzení – klepnutím na **✓** scénu aktivujete, přejetím zpět akci zrušíte:

![Potvrzení scény na hodinkách](../images/v4/Scenes/scene_watch_confirm.png)

Stejně jako u klienta **vytvoří potvrzení a spustí scénu hlavní zařízení**; hodinky jen předají požadavek (přes klientský telefon, pokud jsou hodinky spárované s klientem).

Když scéna běží – nebo když je v telefonu ještě zobrazený její banner **Scéna ukončena** – ukazuje dlaždice tlačítko **Konec** a pod ním název scény. Klepnutím na něj ukončíte aktivní scénu, nebo zavřete zbylý banner, přímo ze zápěstí.

Pokud na běžící scénu navazuje další, ukazuje dlaždice také tlačítko **Přeskočit** a pod ním název navazující scény. Jsou to stejné dvě možnosti jako v telefonu:

- **Konec** – aktivní scéna skončí. Potvrzení vám oznámí, že navazující scéna se nespustí.
- **Přeskočit** – aktivní scéna skončí a navazující scéna se spustí hned. Potvrzení uvádí obě scény.

Na [obrazovce Stav smyčky](#WearOsSmartwatch-loop-status) hodinek se také zobrazuje aktivní scéna, zbývající čas a navazující scéna.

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
