(omnipod5)=
# Omnipod 5

Tento návod je určený na používanie Podov **Omnipod 5** s **AAPS**.

```{admonition} In development
:class: warning
Ovládač pumpy pre Omnipod 5 je vo vývoji. Zatiaľ nie je súčasťou vydanej verzie **AAPS** a funguje iba v testovacích zostaveniach. Obrazovky a kroky na tejto stránke sa môžu do vydania ešte zmeniť.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Ako AAPS používa Omnipod 5

Ovládač pumpy pre Omnipod 5 funguje takmer rovnako ako [ovládač pumpy pre Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** sa k Podu pripája cez Bluetooth telefónu. Nepotrebujete RileyLink ani iné prepojovacie zariadenie.
- **AAPS** sa pripojí iba vtedy, keď posiela príkaz (napríklad bolus alebo **TBR**) alebo číta stav Podu, a hneď potom sa odpojí.
- **AAPS** ovláda Pod ako bežnú pumpu: nastavuje bazálne dávky, **TBR**, bolusy a **SMB**. Vlastný automatický režim Podu sa nikdy nepoužíva.
- Dávky a limity sú rovnaké ako pri DASH: bolusy v krokoch po 0,05 U, bazálne dávky v krokoch po 0,05 U/h (minimum 0,05 U/h), **TBR** až do 30 U/h na najviac 12 hodín.
- Predĺžené bolusy nie sú podporované.

Hlavný rozdiel oproti DASH je **osobný certifikát**. **AAPS** ho potrebuje na spárovanie s Podom Omnipod 5. Získate ho raz, pred aktiváciou prvého Podu, prihlásením sa svojím účtom GitHub (pozrite [Získanie certifikátu Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Požiadavky

- Pody Omnipod 5.
- Kompatibilný telefón s Androidom s Bluetooth Low Energy (pozrite [Telefóny](../Getting-Started/Phones.md)).
- Zostavenie **AAPS**, ktoré obsahuje ovládač pumpy pre Omnipod 5.
- [Účet GitHub](#omnipod5-github-account) s overenou e-mailovou adresou, starý aspoň 7 dní.
- Pripojenie telefónu na internet pri prvej aktivácii Podu.
- Podporovaný [systém na kontinuálne meranie glykémie (CGM)](../Getting-Started/CompatiblesCgms.md), pripojený k **AAPS** ako obvykle.

### Bezpečnosť predovšetkým

Nepripájajte **AAPS** k Podu prvýkrát, ak nemáte:

1. Náhradné Pody (3 alebo viac).
2. Náhradný inzulín a pomôcky na injekcie.
3. Funkčný ovládač Omnipod 5 alebo aplikáciu Omnipod 5 pre prípad, že **AAPS** zlyhá.

### Pod komunikuje iba s AAPS

Zariadenie, ktoré Pod aktivuje, je jediné zariadenie, ktoré ho môže ovládať. Keď **AAPS** Pod aktivuje, s týmto Podom už nemôžete používať svoj ovládač Omnipod 5 ani aplikáciu Omnipod 5. Ovládač Omnipod 5 alebo aplikáciu si napriek tomu ponechajte ako zálohu pre ďalší Pod.

### Pod podáva inzulín aj bez AAPS

Pri aktivácii **AAPS** naprogramuje do Podu bazálne dávky vášho aktívneho [**profilu**](../SettingUpAaps/YourAapsProfile.md). **TBR** nastavené **AAPS** bežia iba obmedzený čas. Ak telefón stratí spojenie s Podom, Pod sa po skončení **TBR** vráti k týmto bazálnym dávkam.

### Limity profilu

Platia rovnaké limity ako pri DASH:

- Profily **AAPS** podporujú iba bazálne dávky, ktoré začínajú celou hodinou. Dávku, ktorá začína o 09:30, treba presunúť na 09:00 alebo 10:00.
- Bazálne dávky 0 U/h nie sú v **profile** podporované. Namiesto toho použite nulový **TBR**, **Odpojiť pumpu** alebo **Pozastaviť uzavretý okruh**.

(omnipod5-select)=
## Výber Omnipod 5 v AAPS

1. Otvorte **ponuku** (☰) v ľavom hornom rohu hlavnej obrazovky a vyberte **Konfigurácia**.
2. Ťuknite na **Pumpa** a vyberte **Omnipod 5** (*„Integrácia pumpy pre Omnipod 5.“*).
3. Karta **Omnipod 5** teraz zobrazuje dve tlačidlá:
   - **Nastavenia** otvorí [nastavenia Omnipod 5](#omnipod5-settings).
   - **Otvoriť plugin** otvorí [obrazovku pumpy Omnipod 5](#omnipod5-pump-screen).

![Plugin Omnipod 5 vybraný v Konfigurácia > Pumpa](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Obrazovka pumpy Omnipod 5

Otvoríte ju cez **Spravovať** > **Pumpa** alebo tlačidlom **Otvoriť plugin** na karte **Omnipod 5**. Tu aktivujete a deaktivujete Pody, obnovujete stav Podu a prezeráte históriu Podu.

Bez aktívneho Podu zobrazuje pole **Stav Podu** hodnotu **Žiadny aktívny Pod** a je zobrazené tlačidlo **Aktivovať Pod**:

![Obrazovka pumpy Omnipod 5 bez aktívneho Podu](../images/v4/Pumps/omnipod5_pump_screen.png)

S aktívnym Podom obrazovka zobrazuje informácie o Pode a tlačidlo **Deaktivovať Pod**:

![Obrazovka pumpy Omnipod 5 s aktívnym Podom](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Polia a tlačidlá sú rovnaké ako na obrazovke pumpy DASH: pozrite [Polia](#omnipod-dash-tab) a zoznam tlačidiel pod nimi. Niekoľko poznámok:

- **Stav doručenia** sa zobrazuje iba vo vývojárskych (engineering mode) zostaveniach.
- **Zásobník** zobrazuje *Zostáva viac ako 50,00 U*, kým v Pode nezostane menej ako 50 jednotiek. Potom zobrazuje presné množstvo.
- Po poruche Podu zobrazí pole **PDM upozornenie** poruchu tak, ako by ju zobrazila aplikácia Omnipod 5, napríklad *Zistené upchatie*, *V Pode došiel inzulín*, *Pod expiroval*, *Pod sa vypol* alebo *Chyba Podu*.
- Neexistuje tlačidlo na pozastavenie Podu. Ak chcete na chvíľu zastaviť podávanie inzulínu, nastavte nulový **TBR**.

Ikona **Nastavenia** (ozubené koliesko) v pravom hornom rohu otvorí [nastavenia Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Získanie certifikátu Omnipod 5

**AAPS** potrebuje na spárovanie s Podmi Omnipod 5 osobný certifikát. Získate ho raz, prihlásením sa cez GitHub. Potom môžete aktivovať nové Pody aj bez pripojenia na internet.

Tento krok nemusíte spúšťať sami: keď stlačíte **Aktivovať Pod** a ešte nie je nainštalovaný žiadny certifikát, **AAPS** najprv otvorí obrazovku **Importovať certifikát**.

(omnipod5-github-account)=
### Váš účet GitHub

Použite účet GitHub, ktorý používate na zostavenie **AAPS**. Účet musí:

- mať **overenú e-mailovú adresu**: musíte kliknúť na potvrdzovací odkaz, ktorý vám GitHub poslal,
- byť starý aspoň **7 dní**.

Ak ešte nemáte účet GitHub, pozrite [Zostavenie AAPS](../SettingUpAaps/BuildingAaps.md). Vytvorte si ho aspoň týždeň predtým, ako chcete začať s Omnipod 5.

### Kroky

1. Uistite sa, že telefón je pripojený na internet. Otvorte obrazovku pumpy Omnipod 5 a stlačte **Aktivovať Pod**.

   Ak nie je pripojenie na internet, **AAPS** zobrazí *Nedá sa pripojiť. Na získanie certifikátu Omnipod 5 je potrebné pripojenie na internet.* Pripojte telefón na internet a stlačte **Skúsiť to znova**.

   ![Obrazovka Importovať certifikát bez pripojenia na internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Otvorí sa obrazovka **Importovať certifikát** a načíta stránku **Connect O5 to AAPS**. Prečítajte si ju a stlačte **Sign in with GitHub** (prihlásiť sa cez GitHub).

   Vaše prihlásenie do GitHubu sa používa iba na tento krok. **AAPS** ho neukladá.

   ![Stránka Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Otvorí sa prihlasovacia stránka GitHubu: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager je služba, ktorá vydáva váš certifikát. Zadajte svoje používateľské meno alebo e-mailovú adresu GitHub a heslo a stlačte **Sign in**.

   ![Prihlasovacia stránka GitHubu](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Ak na GitHube používate dvojfaktorové overenie, potvrďte prihlásenie tak, ako to robíte obvykle. Napríklad otvorte aplikáciu GitHub Mobile a zadajte číslice zobrazené v telefóne.

   ![Stránka dvojfaktorového overenia GitHubu](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Na chvíľu sa zobrazí *You are being redirected to the authorized application*. Počkajte: na odkaz nemusíte ťuknúť.

   ![Stránka presmerovania](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** zobrazí *Certifikát Omnipod 5 bol importovaný* a sprievodca aktiváciou sa otvorí v kroku **Naplniť Pod**. Pokračujte krokom 2 v časti [Aktivovať Pod](#omnipod5-activate-pod).

GitHub vám pošle e-mail, že pre váš účet bola autorizovaná aplikácia tretej strany (*OSAID Keymanager*) s rozsahom *user:email*. To je v poriadku: služba iba číta vašu e-mailovú adresu, aby skontrolovala váš účet.

![E-mail od GitHubu po prihlásení](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Certifikát je v telefóne uložený šifrovane. Nie je súčasťou exportovaných nastavení. Po preinštalovaní **AAPS** alebo v novom telefóne vás **AAPS** pri ďalšom stlačení **Aktivovať Pod** znova požiada o prihlásenie cez GitHub. Uistite sa, že telefón má v tej chvíli pripojenie na internet.
```

(omnipod5-activate-pod)=
## Aktivovať Pod

1. Otvorte obrazovku pumpy Omnipod 5 (**Spravovať** > **Pumpa**) a stlačte **Aktivovať Pod**.

   Pri prvej aktivácii vás **AAPS** najprv požiada, aby ste [získali certifikát](#omnipod5-certificate).

   Ak ste v **AAPS** ešte nikdy neaktivovali **profil**, sprievodca najprv zobrazí krok **Vyžaduje sa profil**: vyberte profil, ktorý sa má pri aktivácii použiť, a pokračujte.

2. V kroku **Naplniť Pod** naplňte nový Pod dostatočným množstvom inzulínu na 3 dni, **aspoň 80 jednotkami**. Počúvajte, či Pod dvakrát pípne: znamená to, že bolo naplnené minimálne množstvo 80 jednotiek. Plniacu striekačku úplne vyprázdnite, aj po dvoch pípnutiach. Kryt ihly Podu zatiaľ neodstraňujte.

   ***POZNÁMKA:** Plnenie Podu spotrebuje približne 3–10 jednotiek. Myslite na to, keď počítate inzulín potrebný na 3 dni.*

   Držte nový Pod blízko telefónu a stlačte **Ďalej**.

   ![Krok Naplniť Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Ak v **AAPS** používate viac ako jeden inzulín, zobrazí sa krok **Zvoliť inzulín**. **Bude aktivovaný** zobrazuje inzulín, ktorý bude **AAPS** používať. Ak ste Pod naplnili iným inzulínom, stlačte **Zmeniť** a vyberte ho. Po dokončení aktivácie **AAPS** vykoná s týmto inzulínom **Prepnutie profilu**. Stlačte **Ďalej**.

   ![Krok Zvoliť inzulín](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. V kroku **Inicializovať Pod** sa **AAPS** spáruje s novým Podom a naplní ho. Budete počuť cvaknutie a potom sériu tikavých zvukov, keď sa Pod sám plní. Po dokončení sa zobrazí tlačidlo **Ďalej**. Stlačte **Ďalej**.

   ![Krok Inicializovať Pod počas párovania](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Krok Inicializovať Pod po dokončení](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Ak sa zobrazí chyba, napríklad *Skenovanie zlyhalo* alebo *Nájdených príliš veľa Podov*, stlačte **Opakovať**. Pri chybe *Nájdených príliš veľa Podov* sa najprv vzdiaľte od iných Podov, ktoré čakajú na aktiváciu.

5. Ak v **AAPS** spravujete striedanie miest vpichu pumpy (**Spravovať rotáciu umiestnenia pumpy** v nastaveniach [Striedanie miest](#Aapsscreens-site-rotation)), zobrazí sa krok **Miesto aplikácie**. Na schéme tela ťuknite na miesto, kam umiestnite Pod, a stlačte **Ďalej**, alebo stlačte **Preskočiť**.

   ![Krok Miesto aplikácie](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Pripravte miesto vpichu: umyte si ruky, očistite pokožku mydlom a vodou alebo alkoholovým tampónom a nechajte ju úplne uschnúť.

   V kroku **Nasaďte Pod** odstráňte z Podu kryt ihly. Ak z Podu vyčnieva kanyla alebo čokoľvek iné, **ZASTAVTE**: stlačte **Zrušiť** a začnite znova s novým Podom. Ak všetko vyzerá normálne, odstráňte z lepidla ochrannú fóliu a nalepte Pod na zvolené miesto. Stlačte **Ďalej**.

   ![Krok Nasaďte Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Dialóg vás požiada o potvrdenie: *Keď stlačíte OK, kanyla sa vloží.* **Stlačte OK iba vtedy, keď je Pod nalepený na tele.**

   ![Potvrdenie pred vložením kanyly](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. V kroku **Vložiť kanylu** **AAPS** nastaví váš plán bazálu a Pod vloží kanylu. Môže to trvať 1–2 minúty. Keď je kanyla vložená, zobrazí sa tlačidlo **Ďalej**. Stlačte **Ďalej**.

   ***POZNÁMKA:** Ak pred vložením kanyly zovriete kožu v blízkosti Podu, kanyla vnikne hladšie.*

   ![Krok Vložiť kanylu počas vkladania](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Krok Vložiť kanylu po dokončení](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Zobrazí sa krok **Pod aktivovaný**. Skontrolujte, či bola kanyla vložená správne. Ak si myslíte, že nie, Pod vymeňte. Stlačte **Dokončiť**.

   ![Krok Pod aktivovaný](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Obrazovka pumpy teraz zobrazuje váš aktívny Pod so **Stavom Podu** *V prevádzke*. Tlačidlo **Aktivovať Pod** nahradí tlačidlo **Deaktivovať Pod**: aktívny Pod musíte deaktivovať, až potom môžete aktivovať nový.

    ***POZNÁMKA:** Po každej aktivácii Podu exportujte svoje nastavenia a skopírujte súbor na bezpečné miesto mimo telefónu (pozrite [Exportovať nastavenia](../Maintenance/ExportImportSettings.md)).*

Ak sa aktivácia zastavila po naplnení Podu, stlačením **Aktivovať Pod** pokračujete od kroku **Nasaďte Pod**.

(omnipod5-daily-use)=
## Deaktivácia, výstrahy a história Podu

Fungujú rovnako ako pri DASH:

- [Deaktivovať Pod](#omnipod-dash-deactivate-pod) a [Vyradenie Podu](#omnipod-dash-discard-pod), keď Pod už nereaguje.
- [Obnovenie podávania inzulínu](#omnipod-dash-resuming-insulin-delivery), keď podávanie zostalo pozastavené po **Prepnutí profilu**.
- [Stíšenie výstrah Podu](#omnipod-dash-silencing-pod-alerts) pre výstrahy o expirácii a nízkom stave zásobníka.
- [Zobrazenie histórie Podu](#omnipod-dash-view-pod-history) vrátane malých bolusov *Korekcia bazálu*, ktoré ovládač pumpy posiela sám.

Pod expiruje 72 hodín po aktivácii (**Expirácia Podu**). Ešte 8 hodín (lehota) podáva inzulín a zastaví sa v čase **Definitívny koniec Podu**, 80 hodín po aktivácii.

(omnipod5-settings)=
## Nastavenia Omnipod 5

Otvoríte ich ikonou **Nastavenia** (ozubené koliesko) na obrazovke pumpy Omnipod 5 alebo tlačidlom **Nastavenia** na karte **Omnipod 5** v **Konfigurácia** > **Pumpa**.

Nastavenia sú rovnaké ako nastavenia DASH, v troch častiach:

- [Potvrdzovacie pípnutia](#omnipod-dash-settings): pípnutia Podu pri boluse, bazále, **SMB** a **TBR**.
- **Výstrahy**: pripomienka expirácie, výstraha expirácie a výstraha nízkeho stavu zásobníka. Keď ich zmeníte počas aktívneho Podu, **AAPS** pošle nové nastavenia výstrah do Podu.
- **Notifikácie**: či **AAPS** prehrá zvuk, keď si nie je istý, že bol **TBR**, **SMB** alebo bolus podaný, a keď je podávanie pozastavené.

Nie je tu časť **Rozšírené nastavenia**: Bluetooth párovanie nie je pre Omnipod 5 dostupné.

(omnipod5-troubleshooting)=
## Riešenie problémov

Väčšina problémov je rovnaká ako pri DASH: pozrite [Riešenie problémov](#omnipod-dash-troubleshooting) a [Problémy súvisiace s Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Nasledujúce problémy sa týkajú iba Omnipod 5.

### Problémy s certifikátom

- *Nedá sa pripojiť. Na získanie certifikátu Omnipod 5 je potrebné pripojenie na internet.*: pripojte telefón na internet a stlačte **Skúsiť to znova**.
- GitHub odmietne prihlásenie: skontrolujte, či je e-mailová adresa vášho účtu GitHub overená a či je účet starý aspoň 7 dní.
- *Chyba pri importe certifikátu* alebo *Certifikát sa nepodarilo importovať. Prosím, skúste to znova.*: vráťte sa na obrazovku pumpy a znova stlačte **Aktivovať Pod**.
- *WebView v tomto zariadení nepodporuje prepojenie pre certifikát.*: aktualizujte **Android System WebView** z Obchodu Google Play a skúste to znova.

### Neisté príkazy

Ak telefón stratí spojenie s Podom počas posielania príkazu, **AAPS** si nemusí byť istý, či bol príkaz vykonaný. Potom zobrazí notifikáciu, napríklad *Nedá sa overiť, či bol SMB bolus (0,55 U) podaný. Obnovte stav Podu, aby sa tento príkaz potvrdil alebo zamietol.*

Keď je Pod v dosahu, stlačte **Obnoviť** na obrazovke pumpy Omnipod 5. Kým nie je neistý príkaz potvrdený alebo zamietnutý, **AAPS** neposiela nové bolusy ani **TBR** (*Predchádzajúcu dávku sa nepodarilo v Pode potvrdiť, preto nová nebola odoslaná.*).

### Poruchy Podu

Keď Pod zlyhá, prestane podávať inzulín a pípa. **AAPS** zobrazí notifikáciu s kódom poruchy. Pole **PDM upozornenie** na obrazovke pumpy vám povie, čo sa stalo, tak ako by to urobila aplikácia Omnipod 5, napríklad *Zistené upchatie. Podávanie inzulínu bolo zastavené. Vymeňte Pod. Skontrolujte si glykémiu.*

Skontrolujte si glykémiu, potom [deaktivujte Pod](#omnipod-dash-deactivate-pod) a aktivujte nový. Zlyhaný Pod sa už nedá znova použiť.

(omnipod5-help)=
## Kde získať pomoc

Ovládač pumpy pre Omnipod 5 vytvárajú dobrovoľníci. Najprv si prečítajte túto stránku a [stránku Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Potom sa opýtajte v kanáli *#AAPS* na **Discorde** ([pozvánka](https://discord.gg/4fQUWHZ4Mw)) alebo pozrite [Kde získať pomoc](../GettingHelp/WhereCanIGetHelp.md). Chyby nahláste na [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) spolu so svojimi [log súbormi](../GettingHelp/AccessingLogFiles.md).
