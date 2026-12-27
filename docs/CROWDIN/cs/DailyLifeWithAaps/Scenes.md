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
- **SMB zap/vyp** – zapne nebo vypne super mikro bolusy, dokud je scéna aktivní. Scéna nemění vaše nastavení **Povolit SMB**: dokud běží, rozhoduje scéna, a nastavení začne znovu platit, až scéna skončí.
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

**Dočasný cíl** – zadejte hodnotu cíle. Tlačítka **Načíst cíl z** pod ní zkopírují cíl jedné z vašich předvoleb dočasného cíle. Scéna si uchovává vlastní hodnotu: když předvolbu později změníte, scéna se nezmění.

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

Dokud je scéna aktivní, zůstává panel **Scény** ve spodní navigaci dostupný pro spuštění jiné scény:

![Panel Scény, když je scéna aktivní](../images/v4/Scenes/scenes_sheet_active.png)

Když trvání skončí samo, změny se hned vrátí a banner se změní na **Scéna ukončena** s tlačítkem **Zavřít**. Zavřením se jen odstraní banner z obrazovky – samotná scéna už skončila, takže pravidla automatizace i navazující scéna pokračují a na zavření nečekají.

(scenes-change-running)=
### Změna běžící scény

Scénu nemusíte ukončit, abyste ji upravili. Když scéna běží, karta v horní části panelu **Scény** ukazuje, co scéna právě dělá: **procento profilu**, **cíl**, **SMB** a čas **konce**. Panel otevřete klepnutím na **Scény** ve spodní navigaci nebo klepnutím na banner scény na hlavní obrazovce.

- Hodnotu změňte pomocí **−** a **+**. Procento profilu se mění po krocích 5. Změněná hodnota se zobrazí ve zvýrazňovací barvě.
- Klepněte na **Použít**. Stejně jako při spuštění scény dostanete potvrzení, které uvádí změnu, než se cokoli provede.
- **Konec** scénu ukončí.

Hodnota, kterou scéna nenastavuje, ukazuje, co platí teď. Pokud ji změníte, stane se součástí scény a skončí spolu s ní. Scéna bez konce ukazuje *Dokud ji neukončíte*: její konec nelze posunout. Změna konce neposílá do pumpy nic nového; navazující scéna se posune s novým koncem.

(scenes-ongoing)=
### Scéna Probíhající

Když neběží žádná scéna, jmenuje se karta v horní části panelu **Scény** **Probíhající** (*Na chvíli změňte procento profilu, cíl nebo SMB*). Klepnutím ji otevřete, nastavte požadované hodnoty a čas konce a potom klepněte na **Spustit**. Tím se spustí scéna složená jen z těchto hodnot:

- Neuloží se do vašeho seznamu scén.
- Vždy má konec. Karta navrhuje jednu hodinu od teď; posuňte konec podle potřeby.
- Jakmile běží, chová se jako každá jiná scéna: můžete ji změnit nebo ukončit ze stejné karty.

Díky scéně Probíhající je tlačítko **Scény** ve spodní navigaci dostupné, i když jste žádnou scénu nevytvořili.

(scenes-locks)=
### Co nemůžete změnit, dokud scéna běží

Běžící scéně patří dočasný cíl a profil, aby její konec mohl vrátit zpět to, co nastavila. Dokud scéna běží:

- Samostatné **přepnutí profilu** nebo samostatný **dočasný cíl** je odmítnut se zprávou *Scéna „…“ je spuštěna. Změňte to v nastavení scény nebo ji nejprve ukončete.* Platí to stejně z telefonu, z **AAPSClient**, z SMS příkazů i z hodinek. Změňte hodnotu raději ve scéně (viz výše), nebo scénu ukončete.
- Na hlavní obrazovce klepnutí na profil nebo na cíl otevře panel **Scény** místo obrazovky Profil nebo Dočasný cíl.
- Dočasný cíl **Hypo** je povolen vždy, a stejně tak jeho ukončení. Dokud běží dočasný cíl Hypo, otevírá cíl na hlavní obrazovce obrazovku Dočasný cíl jako obvykle.
- Bolus s dočasným cílem *Před jídlem* se přesto podá. Vynechá se jen dočasný cíl a potvrzení uvádí *Dočasný cíl není nastaven: scéna „…“ je spuštěna*.
- [Autotune](../AdvancedOptions/Autotune.md) si ponechá svůj vyladěný profil, ale s přepnutím profilu počká, až scéna skončí.
- **Režim smyčky** a nastavení **Povolit SMB** nejsou uzamčeny. Pod nastavením **Povolit SMB** vám poznámka řekne, kdy o SMB rozhoduje scéna, například *Scéna Sport vypne SMB. Toto nastavení se znovu použije, až scéna skončí.* Když scéna vypne SMB, výsledek smyčky uvádí *SMB jsou vypnuté scénou …*. Scéna může SMB také zapnout, ale vaše cíle, vaše pumpa, režim smyčky a max. IOB mohou SMB stále zakázat.

---

## Spouštění scén z automatizace

Scénu nemusíte spouštět ručně – může ji za vás spustit **Automatizace**. Když do pravidla automatizace přidáváte akci (**Spravovat → Automatizace**), výběr akcí obsahuje kategorii **Scény**:

- **Spustit scénu** – aktivuje scénu, když se splní spouštěče pravidla (například v nastavený čas, když někam dorazíte nebo když glykémie překročí mez).
- **Zastavit scénu** – ukončí scénu dříve, než uplyne její doba trvání, například když odcházíte z nějakého místa. Vybranou scénu ukončí jen tehdy, když je to scéna, která právě běží, a nespustí navazující scénu.
- **Povolit scénu** / **Zakázat scénu** – zpřístupní (nebo znepřístupní) scénu, aniž by ji aktivovaly.

![Akce „Scény“ ve výběru akcí automatizace](../images/v4/Scenes/automation_scene_action.png)

Automatizace může na scénu také **reagovat**: seznam spouštěčů obsahuje spouštěč **Scéna**, takže pravidlo se může provést jen tehdy, když je aktivní určitá scéna. Spolu s **koncovou akcí** scény (vrácení změn, oznámení nebo navázání na další scénu) tak mohou scény automaticky začínat, navazovat na sebe a končit.

Dokud scéna běží, akce automatizace, které spouštějí nebo zastavují dočasný cíl, přepínají profil nebo mění procento profilu, se neprovedou, protože tyto hodnoty patří scéně. Aby jedno pravidlo mohlo přepnout z jedné scény na další nebo po scéně nastavit dočasný cíl, dejte **Zastavit scénu** na první místo v seznamu akcí pravidla – viz [pořadí akcí](#Automations-order-of-actions).

---

## Scény s hlavním zařízením/klientem a s hodinkami

**Právě aktivní scéna se synchronizuje** na všech vašich spárovaných zařízeních – aktivujete ji na jednom telefonu a ostatní ji zobrazí také.

Spárovaný **klient** (**AAPSClient**) může také aktivovat, změnit nebo ukončit scénu a spustit scénu Probíhající: požadavek se odešle do **hlavního zařízení**, které sestaví potvrzení a použije ho na svůj vlastní stav. K tomu je potřeba [role](#client-master-control-roles) *Pečovatel* nebo vyšší a stejná verze **AAPS** na obou telefonech. Jak to funguje, popisuje stránka [Ovládání master ↔ klient](../RemoteFeatures/ClientMasterControl.md).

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
