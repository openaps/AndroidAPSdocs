(omnipod5)=
# Omnipod 5

Tento návod popisuje používání podů **Omnipod 5** s **AAPS**.

```{admonition} In development
:class: warning
Ovladač pumpy pro Omnipod 5 je ve vývoji. Zatím není součástí žádné vydané verze **AAPS** a běží jen v testovacích sestaveních. Obrazovky a kroky na této stránce se mohou do vydání ještě změnit.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Jak AAPS používá Omnipod 5

Ovladač pumpy pro Omnipod 5 funguje téměř stejně jako [ovladač pumpy pro Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** se k podu připojuje přes Bluetooth telefonu. RileyLink ani jiný můstek nepotřebujete.
- **AAPS** se připojí jen kvůli odeslání příkazu (například bolusu nebo **TBR**) nebo kvůli načtení stavu podu a hned potom se odpojí.
- **AAPS** ovládá pod jako běžnou pumpu: nastavuje bazální dávky, **TBR**, bolusy a **SMB**. Vlastní automatický režim podu se nikdy nepoužívá.
- Dávky a limity jsou stejné jako u DASH: bolusy po krocích 0,05 U, bazální dávky po krocích 0,05 U/h (minimum 0,05 U/h), **TBR** až 30 U/h a až na 12 hodin.
- Prodloužené bolusy nejsou podporovány.

Hlavní rozdíl oproti DASH je **osobní certifikát**. **AAPS** ho potřebuje ke spárování s podem Omnipod 5. Získáte ho jednou, před aktivací prvního podu, přihlášením ke svému účtu GitHub (viz [Získání certifikátu pro Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Požadavky

- Pody Omnipod 5.
- Kompatibilní telefon s Androidem a s Bluetooth Low Energy (viz [Telefony](../Getting-Started/Phones.md)).
- Sestavení **AAPS**, které obsahuje ovladač pumpy pro Omnipod 5.
- [Účet GitHub](#omnipod5-github-account) s ověřenou e-mailovou adresou, starý alespoň 7 dní.
- Připojení k internetu v telefonu při první aktivaci podu.
- Podporovaný [systém kontinuálního monitorování glykémie (CGM)](../Getting-Started/CompatiblesCgms.md), připojený k **AAPS** jako obvykle.

### Bezpečnost především

Nepřipojujte **AAPS** k podu poprvé, pokud nemáte:

1. Náhradní pody (3 nebo více).
2. Náhradní inzulín a pomůcky pro injekce.
3. Funkční ovladač Omnipod 5 nebo aplikaci Omnipod 5 pro případ, že **AAPS** selže.

### Pod komunikuje jen s AAPS

Pod může ovládat jen to zařízení, které ho aktivovalo. Jakmile **AAPS** pod aktivuje, nemůžete s tímto podem používat svůj ovladač Omnipod 5 ani aplikaci Omnipod 5. Ovladač Omnipod 5 nebo aplikaci si přesto ponechte jako zálohu pro další pod.

### Pod podává inzulín i bez AAPS

Při aktivaci **AAPS** naprogramuje do podu bazální dávky z vašeho aktivního [**profilu**](../SettingUpAaps/YourAapsProfile.md). **TBR** nastavené **AAPS** běží jen omezenou dobu. Pokud telefon ztratí spojení s podem, pod se po skončení **TBR** vrátí k těmto bazálním dávkám.

### Limity profilu

Platí stejné limity jako u DASH:

- Profily **AAPS** podporují jen bazální dávky, které začínají v celou hodinu. Dávku, která začíná v 09:30, je nutné posunout na 09:00 nebo 10:00.
- Bazální dávky 0 U/h nejsou v **profilu** podporovány. Místo toho použijte nulový **TBR**, **Odpojit pumpu** nebo **Pozastavit smyčku**.

(omnipod5-select)=
## Výběr Omnipod 5 v AAPS

1. Otevřete **nabídku** (☰) v levém horním rohu hlavní obrazovky a vyberte **Konfigurace**.
2. Klepněte na **Pumpa** a vyberte **Omnipod 5** (*„Integrace pumpy pro Omnipod 5.“*).
3. Karta **Omnipod 5** nyní ukazuje dvě tlačítka:
   - **Nastavení** otevře [nastavení Omnipod 5](#omnipod5-settings).
   - **Otevřít plugin** otevře [obrazovku pumpy Omnipod 5](#omnipod5-pump-screen).

![Plugin Omnipod 5 vybraný v Konfigurace > Pumpa](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Obrazovka pumpy Omnipod 5

Otevřete ji přes **Spravovat** > **Pumpa** nebo tlačítkem **Otevřít plugin** na kartě **Omnipod 5**. Zde aktivujete a deaktivujete pody, obnovujete stav podu a prohlížíte historii podu.

Bez aktivního podu ukazuje pole **Stav Podu** hodnotu **Žádný aktivní Pod** a zobrazí se tlačítko **Aktivovat Pod**:

![Obrazovka pumpy Omnipod 5 bez aktivního podu](../images/v4/Pumps/omnipod5_pump_screen.png)

S aktivním podem ukazuje obrazovka informace o podu a tlačítko **Deaktivovat Pod**:

![Obrazovka pumpy Omnipod 5 s aktivním podem](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Pole a tlačítka jsou stejná jako na obrazovce pumpy DASH: viz [Pole](#omnipod-dash-tab) a seznam tlačítek pod ním. Několik poznámek:

- **Stav doručení** se zobrazuje jen v sestaveních s inženýrským režimem.
- **Zásobník** ukazuje *Zbývá více než 50,00 U*, dokud v podu nezbývá méně než 50 jednotek. Potom ukazuje přesné množství.
- Po chybě podu ukazuje pole **Oznámení PDM** chybu tak, jak by ji ukázala aplikace Omnipod 5, například *Zjištěno ucpání*, *V podu došel inzulín*, *Pod vypršel*, *Pod vypnut* nebo *Chyba Podu*.
- Tlačítko pro pozastavení podu neexistuje. Chcete-li výdej inzulínu na chvíli zastavit, nastavte nulový **TBR**.

Ikona **Nastavení** (ozubené kolo) v pravém horním rohu otevře [nastavení Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Získání certifikátu pro Omnipod 5

**AAPS** potřebuje ke spárování s pody Omnipod 5 osobní certifikát. Získáte ho jednou, přihlášením přes GitHub. Potom můžete aktivovat nové pody i bez připojení k internetu.

Tento krok nemusíte spouštět sami: když stisknete **Aktivovat Pod** a certifikát ještě není nainstalovaný, **AAPS** nejprve otevře obrazovku **Importovat certifikát**.

(omnipod5-github-account)=
### Váš účet GitHub

Použijte účet GitHub, který používáte k sestavení **AAPS**. Účet musí:

- mít **ověřenou e-mailovou adresu**: musíte kliknout na potvrzovací odkaz, který vám GitHub poslal,
- být starý alespoň **7 dní**.

Pokud ještě účet GitHub nemáte, viz [Sestavení AAPS](../SettingUpAaps/BuildingAaps.md). Vytvořte si ho alespoň týden předtím, než chcete začít s Omnipod 5.

### Kroky

1. Ujistěte se, že je telefon připojený k internetu. Otevřete obrazovku pumpy Omnipod 5 a stiskněte **Aktivovat Pod**.

   Pokud připojení k internetu není, **AAPS** ukáže *Nelze se připojit. K získání certifikátu pro Omnipod 5 je potřeba připojení k internetu.* Připojte telefon k internetu a stiskněte **Zkuste to znovu**.

   ![Obrazovka Importovat certifikát bez připojení k internetu](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Otevře se obrazovka **Importovat certifikát** a načte stránku **Connect O5 to AAPS**. Přečtěte si ji a stiskněte **Sign in with GitHub**.

   Vaše přihlášení ke GitHubu se používá jen pro tento krok. **AAPS** ho neukládá.

   ![Stránka Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Otevře se přihlašovací stránka GitHubu: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager je služba, která vám certifikát vydá. Zadejte své uživatelské jméno nebo e-mailovou adresu pro GitHub a heslo a stiskněte **Sign in**.

   ![Přihlašovací stránka GitHubu](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Pokud na GitHubu používáte dvoufázové ověření, potvrďte přihlášení tak, jak to děláte obvykle. Například otevřete aplikaci GitHub Mobile a zadejte číslice zobrazené na telefonu.

   ![Stránka GitHubu pro dvoufázové ověření](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Na chvíli se zobrazí *You are being redirected to the authorized application*. Počkejte: na odkaz klepat nemusíte.

   ![Stránka s přesměrováním](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** ukáže *Certifikát pro Omnipod 5 byl importován* a průvodce aktivací se otevře v kroku **Naplnit Pod**. Pokračujte krokem 2 v části [Aktivovat Pod](#omnipod5-activate-pod).

GitHub vám pošle e-mail, že pro váš účet byla autorizována aplikace třetí strany (*OSAID Keymanager*) s oprávněním *user:email*. To je v pořádku: služba čte jen vaši e-mailovou adresu, aby ověřila váš účet.

![E-mail od GitHubu po přihlášení](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Certifikát je v telefonu uložený šifrovaně. Není součástí exportovaných nastavení. Po přeinstalaci **AAPS** nebo na novém telefonu vás **AAPS** při příštím stisknutí **Aktivovat Pod** znovu požádá o přihlášení přes GitHub. Ujistěte se, že telefon má v tu chvíli připojení k internetu.
```

(omnipod5-activate-pod)=
## Aktivovat Pod

1. Otevřete obrazovku pumpy Omnipod 5 (**Spravovat** > **Pumpa**) a stiskněte **Aktivovat Pod**.

   Poprvé vás **AAPS** nejprve požádá, abyste [získali certifikát](#omnipod5-certificate).

   Pokud jste v **AAPS** ještě nikdy neaktivovali **profil**, průvodce nejdřív zobrazí krok **Vyžadován profil**: vyberte profil, který se má použít při aktivaci, a pokračujte.

2. V kroku **Naplnit Pod** naplňte nový pod dostatkem inzulínu na 3 dny, **alespoň 80 jednotkami**. Poslouchejte, zda pod dvakrát pípne: znamená to, že bylo naplněno minimum 80 jednotek. Stříkačku vyprázdněte úplně, i po dvou pípnutích. Kryt jehly podu zatím nesundávejte.

   ***POZNÁMKA:** Plnění podu spotřebuje asi 3–10 jednotek. Pamatujte na to, když počítáte inzulín, který potřebujete na 3 dny.*

   Držte nový pod blízko telefonu a stiskněte **Další**.

   ![Krok Naplnit Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Pokud v **AAPS** používáte více než jeden inzulín, zobrazí se krok **Vybrat inzulín**. **Bude aktivován** ukazuje inzulín, který bude **AAPS** používat. Pokud jste pod naplnili jiným inzulínem, stiskněte **Změnit** a vyberte ho. Po dokončení aktivace **AAPS** provede **přepnutí profilu** s tímto inzulínem. Stiskněte **Další**.

   ![Krok Vybrat inzulín](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. V kroku **Inicializovat Pod** se **AAPS** spáruje s novým podem a naplní ho. Uslyšíte cvaknutí a potom sérii tikavých zvuků, jak se pod sám plní. Když to skončí, objeví se tlačítko **Další**. Stiskněte **Další**.

   ![Krok Inicializovat Pod během párování](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Krok Inicializovat Pod po dokončení](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Pokud se zobrazí chyba, například *Skenování se nezdařilo* nebo *Nalezeno příliš mnoho Podů*, stiskněte **Opakovat**. Při chybě *Nalezeno příliš mnoho Podů* se nejprve vzdalte od jiných podů, které čekají na aktivaci.

5. Pokud v **AAPS** spravujete střídání míst pumpy (**Spravovat střídání míst pumpy** v nastavení [Rotace míst aplikace](#Aapsscreens-site-rotation)), zobrazí se krok **Umístění**. Na schématu těla klepněte na místo, kam pod umístíte, a stiskněte **Další**, nebo stiskněte **Přeskočit**.

   ![Krok Umístění](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Připravte místo vpichu: umyjte si ruce, očistěte kůži mýdlem a vodou nebo alkoholovým tamponem a nechte ji úplně oschnout.

   V kroku **Nasaďte Pod** sundejte z podu kryt jehly. Pokud z podu vyčnívá kanyla nebo cokoli jiného, **ZASTAVTE**: stiskněte **Zrušit** a začněte znovu s novým podem. Pokud vše vypadá normálně, sloupněte ochrannou fólii z lepicí vrstvy a nalepte pod na zvolené místo. Stiskněte **Další**.

   ![Krok Nasaďte Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Dialog vás požádá o potvrzení: *Když stisknete OK, kanyla se vloží.* **Stiskněte OK, jen když je pod nalepený na těle.**

   ![Potvrzení před vložením kanyly](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. V kroku **Vložit kanylu** **AAPS** nastaví váš bazální rozpis a pod vloží kanylu. Může to trvat 1–2 minuty. Když je kanyla vložena, objeví se tlačítko **Další**. Stiskněte **Další**.

   ***POZNÁMKA:** Když před vložením kanyly stisknete kůži v okolí podu, kanyla vnikne hladčeji.*

   ![Probíhající krok Vložit kanylu](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Krok Vložit kanylu po dokončení](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Zobrazí se krok **Pod aktivován**. Zkontrolujte, že kanyla byla vložena správně. Pokud si myslíte, že ne, pod vyměňte. Stiskněte **Dokončit**.

   ![Krok Pod aktivován](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Obrazovka pumpy nyní ukazuje váš aktivní pod, **Stav Podu** je *Běží*. **Aktivovat Pod** je nahrazeno tlačítkem **Deaktivovat Pod**: než budete moct aktivovat nový pod, musíte ten aktivní deaktivovat.

    ***POZNÁMKA:** Po každé aktivaci podu exportujte svá nastavení a soubor zkopírujte na bezpečné místo mimo telefon (viz [Vytváření a obnova záloh](../Maintenance/ExportImportSettings.md)).*

Pokud se aktivace zastavila až po naplnění podu, stisknutí **Aktivovat Pod** pokračuje od kroku **Nasaďte Pod**.

(omnipod5-daily-use)=
## Deaktivace, výstrahy a historie podu

Funguje to stejně jako u DASH:

- [Deaktivovat Pod](#omnipod-dash-deactivate-pod) a [Vyřazení podu](#omnipod-dash-discard-pod), když pod už neodpovídá.
- [Obnovení výdeje inzulínu](#omnipod-dash-resuming-insulin-delivery), když výdej zůstal po **přepnutí profilu** pozastavený.
- [Ztišení výstrah podu](#omnipod-dash-silencing-pod-alerts) pro výstrahy o konci životnosti a o nízkém stavu zásobníku.
- [Zobrazení historie podu](#omnipod-dash-view-pod-history), včetně malých bolusů *Korekce bazálu*, které ovladač pumpy posílá sám.

Pod vyprší 72 hodin po aktivaci (**Expirace Podu**). Inzulín podává ještě během 8hodinové doby tolerance a zastaví se v čase **Definitivní konec podu**, 80 hodin po aktivaci.

(omnipod5-settings)=
## Nastavení Omnipod 5

Otevřete je ikonou **Nastavení** (ozubené kolo) na obrazovce pumpy Omnipod 5 nebo tlačítkem **Nastavení** na kartě **Omnipod 5** v **Konfigurace** > **Pumpa**.

Nastavení jsou stejná jako u DASH, ve třech částech:

- [Potvrzovací pípnutí](#omnipod-dash-settings): pípnutí podu při bolusu, bazálu, **SMB** a **TBR**.
- **Výstrahy**: připomínka konce životnosti, výstraha konce životnosti a výstraha nízkého stavu zásobníku. Když je změníte během aktivního podu, **AAPS** pošle nové nastavení výstrah do podu.
- **Oznámení**: zda **AAPS** přehraje zvuk, když si není jisté, že byl **TBR**, **SMB** nebo bolus podán, a když je výdej pozastavený.

Část **Rozšířená nastavení** zde není: Bluetooth bonding není pro Omnipod 5 k dispozici.

(omnipod5-troubleshooting)=
## Řešení problémů

Většina problémů je stejná jako u DASH: viz [Řešení problémů](#omnipod-dash-troubleshooting) a [Řešení problémů s Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Následující problémy se týkají jen Omnipod 5.

### Problémy s certifikátem

- *Nelze se připojit. K získání certifikátu pro Omnipod 5 je potřeba připojení k internetu.*: připojte telefon k internetu a stiskněte **Zkuste to znovu**.
- GitHub přihlášení odmítne: zkontrolujte, že e-mailová adresa vašeho účtu GitHub je ověřená a že je účet starý alespoň 7 dní.
- *Chyba při importu certifikátu* nebo *Certifikát se nepodařilo importovat. Zkuste to prosím znovu.*: vraťte se na obrazovku pumpy a znovu stiskněte **Aktivovat Pod**.
- *WebView v tomto zařízení nepodporuje most pro certifikát.*: aktualizujte **Android System WebView** z Obchodu Google Play a zkuste to znovu.

### Nejisté příkazy

Pokud telefon ztratí spojení s podem během odesílání příkazu, **AAPS** nemusí vědět, zda byl příkaz proveden. Potom ukáže oznámení, například *Nelze ověřit, zda byl SMB bolus (0,55 U) podán. Obnovte stav podu a tím tento příkaz potvrďte nebo zamítněte.*

Až bude pod v dosahu, stiskněte na obrazovce pumpy Omnipod 5 **Obnovit**. Dokud není nejistý příkaz potvrzen nebo zamítnut, **AAPS** neposílá nové bolusy ani **TBR** (*Dřívější dávku se nepodařilo s podem potvrdit, a proto nová dávka nebyla odeslána.*).

### Chyby podu

Když pod selže, přestane podávat inzulín a pípá. **AAPS** ukáže oznámení s kódem chyby. Pole **Oznámení PDM** na obrazovce pumpy vám řekne, co se stalo, stejně jako aplikace Omnipod 5, například *Zjištěno ucpání. Doručení inzulínu zastaveno. Vyměňte Pod. Zkontrolujte glykémii.*

Zkontrolujte glykémii, pak [pod deaktivujte](#omnipod-dash-deactivate-pod) a aktivujte nový. Pod, který selhal, nelze znovu použít.

(omnipod5-help)=
## Kde získat pomoc

Ovladač pumpy pro Omnipod 5 vytvářejí dobrovolníci. Nejprve si přečtěte tuto stránku a [stránku o Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Potom se zeptejte v kanálu *#AAPS* na **Discordu** ([pozvánka](https://discord.gg/4fQUWHZ4Mw)) nebo viz [Kde mohu získat pomoc](../GettingHelp/WhereCanIGetHelp.md). Chyby hlaste na [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) s vašimi [log soubory](../GettingHelp/AccessingLogFiles.md).
