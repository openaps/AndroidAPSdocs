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
- **SMB zap/vyp** – zapne alebo vypne SMB (Super Micro Bolus), kým je scéna aktívna. Scéna nemení vaše nastavenie **Povoliť SMB**: kým beží, rozhoduje scéna, a nastavenie začne znova platiť, keď sa scéna skončí.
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

**Dočasný cieľ** – zadajte hodnotu cieľa. Tlačidlá **Načítať cieľ z** pod ňou skopírujú cieľ jednej z vašich predvolieb dočasného cieľa. Scéna si uchováva vlastnú hodnotu: keď predvoľbu neskôr zmeníte, scéna sa nezmení.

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

Kým je scéna aktívna, panel **Scény** na spodnej navigačnej lište zostáva dostupný na spustenie inej scény:

![Panel Scény počas aktívnej scény](../images/v4/Scenes/scenes_sheet_active.png)

Keď trvanie skončí samo, zmeny sa hneď vrátia späť a banner sa zmení na **Scéna ukončená** s tlačidlom **Zatvoriť**. Zatvorenie iba odstráni banner z obrazovky – samotná scéna už skončila, takže pravidlá automatizácie a nadväzujúca scéna pokračujú bez čakania naň.

(scenes-change-running)=
### Zmena bežiacej scény

Scénu nemusíte ukončiť, aby ste ju upravili. Kým scéna beží, karta v hornej časti panela **Scény** zobrazuje, čo scéna práve robí: **percento profilu**, **cieľ**, **SMB** a čas **konca**. Panel otvoríte ťuknutím na **Scény** na spodnej navigačnej lište alebo ťuknutím na banner scény na hlavnej obrazovke.

- Hodnotu zmeňte pomocou **−** a **+**. Percento profilu sa mení po krokoch 5. Zmenená hodnota sa zobrazí vo zvýrazňovacej farbe.
- Ťuknite na **Použiť**. Rovnako ako pri spustení scény dostanete potvrdenie, ktoré uvádza zmenu, skôr než sa čokoľvek vykoná.
- **Koniec** scénu ukončí.

Hodnota, ktorú scéna nenastavuje, zobrazuje, čo platí teraz. Ak ju zmeníte, stane sa súčasťou scény a skončí sa spolu s ňou. Scéna bez konca zobrazuje *Kým ju neukončíte*: jej koniec sa nedá posunúť. Zmena konca neposiela do pumpy nič nové; nadväzujúca scéna sa posunie s novým koncom.

(scenes-ongoing)=
### Scéna Prebiehajúca

Keď nebeží žiadna scéna, karta v hornej časti panela **Scény** sa volá **Prebiehajúca** (*Dočasne zmeniť percento profilu, cieľovú glykémiu alebo SMB*). Ťuknutím ju otvorte, nastavte požadované hodnoty a čas konca a potom ťuknite na **Spustiť**. Tým sa spustí scéna zložená iba z týchto hodnôt:

- Neuloží sa do vášho zoznamu scén.
- Vždy má koniec. Karta navrhuje jednu hodinu od teraz; posuňte koniec podľa potreby.
- Keď už beží, správa sa ako každá iná scéna: môžete ju zmeniť alebo ukončiť z tej istej karty.

Vďaka scéne Prebiehajúca je tlačidlo **Scény** na spodnej navigačnej lište dostupné, aj keď ste žiadnu scénu nevytvorili.

(scenes-locks)=
### Čo nemôžete zmeniť, kým scéna beží

Bežiacej scéne patrí dočasný cieľ a profil, aby jej koniec mohol vrátiť späť to, čo nastavila. Kým scéna beží:

- Samostatné **prepnutie profilu** alebo samostatný **dočasný cieľ** je odmietnutý so správou *Scéna „…“ je spustená. Vykonajte zmenu v scéne alebo najprv scénu ukončite.* Platí to rovnako z telefónu, z **AAPSClient**, z SMS príkazov aj z hodiniek. Zmeňte hodnotu radšej v scéne (pozrite vyššie) alebo scénu ukončite.
- Na hlavnej obrazovke ťuknutie na profil alebo na cieľ otvorí panel **Scény** namiesto obrazovky Profil alebo Dočasný cieľ.
- Dočasný cieľ **Hypo** je povolený vždy, a rovnako aj jeho ukončenie. Kým beží dočasný cieľ Hypo, cieľ na hlavnej obrazovke otvára obrazovku Dočasný cieľ ako zvyčajne.
- Bolus s dočasným cieľom *Pred jedlom* sa aj tak podá. Vynechá sa iba dočasný cieľ a potvrdenie uvádza *Dočasný cieľ nebol nastavený: je spustená scéna „…“*.
- [Autotune](../AdvancedOptions/Autotune.md) si ponechá svoj vyladený profil, ale s prepnutím profilu počká, kým sa scéna neskončí.
- **Režim prevádzky** a nastavenie **Povoliť SMB** nie sú uzamknuté. Pod nastavením **Povoliť SMB** vám poznámka povie, kedy o SMB rozhoduje scéna, napríklad *Scéna Šport vypína SMB. Toto nastavenie sa znova uplatní po ukončení scény.* Keď scéna vypne SMB, výsledok okruhu uvádza *SMB vypnuté scénou …*. Scéna môže SMB aj zapnúť, ale vaše ciele, vaša pumpa, režim prevádzky a max IOB môžu SMB stále zakázať.

---

## Spúšťanie scén z automatizácie

Scénu nemusíte spúšťať ručne – môže ju za vás spustiť **Automatizácia**. Keď do pravidla automatizácie (**Spravovať → Automatizácia**) pridávate akciu, výber akcií má kategóriu **Scény**:

- **Spustiť scénu** – aktivuje scénu, keď sa splnia spúšťače pravidla (napríklad v nastavenom čase, keď niekam prídete, alebo keď glykémia prekročí hranicu).
- **Zastaviť scénu** – ukončí scénu skôr, než uplynie jej trvanie, napríklad keď odchádzate z nejakého miesta. Vybranú scénu ukončí iba vtedy, keď je to scéna, ktorá práve beží, a nespustí nadväzujúcu scénu.
- **Povoliť scénu** / **Zakázať scénu** – scénu sprístupní (alebo ju urobí nedostupnou) bez toho, aby ju aktivovala.

![Akcie „Scény“ vo výbere akcií automatizácie](../images/v4/Scenes/automation_scene_action.png)

Automatizácia môže na scénu aj **reagovať**: zoznam spúšťačov obsahuje spúšťač **Scéna**, takže pravidlo sa môže vykonať iba vtedy, keď je aktívna určitá scéna. V kombinácii s **akciou po skončení** scény (vrátenie späť, notifikácia alebo nadviazanie na inú scénu) sa tak scény môžu automaticky spúšťať, nadväzovať na seba a končiť.

Kým scéna beží, akcie automatizácie, ktoré spúšťajú alebo zastavujú dočasný cieľ, prepínajú profil alebo menia percento profilu, sa nevykonajú, pretože tieto hodnoty patria scéne. Aby jedno pravidlo mohlo prepnúť z jednej scény na ďalšiu alebo po scéne nastaviť dočasný cieľ, dajte **Zastaviť scénu** na prvé miesto v zozname akcií pravidla – pozrite [poradie akcií](#Automations-order-of-actions).

---

## Scény s Master/Client a hodinkami

**Práve aktívna scéna sa synchronizuje** na všetky vaše spárované zariadenia – aktivujte ju na jednom telefóne a ostatné ju zobrazia tiež.

Spárovaný **klient** (**AAPSClient**) môže tiež aktivovať, zmeniť alebo ukončiť scénu a spustiť scénu Prebiehajúca: požiadavka sa odošle do **hlavného zariadenia**, ktoré zostaví potvrdenie a použije ho na svoj vlastný stav. Na to je potrebná [rola](#client-master-control-roles) *Opatrovateľ* alebo vyššia a rovnaká verzia **AAPS** na oboch telefónoch. Ako to funguje, pozrite [Ovládanie Master ↔ Client](../RemoteFeatures/ClientMasterControl.md).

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
