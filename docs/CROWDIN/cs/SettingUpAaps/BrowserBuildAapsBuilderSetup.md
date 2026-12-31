(aaps-builder-setup)=

# Stránka nastavení AAPS Builder

Sestavte si vlastní aplikaci **AAPS** na GitHubu. Nic neinstalujete, žádný terminál. Poprvé to trvá asi 10 minut, potom každé sestavení spouštíte sami.

Každý krok je podrobněji vysvětlen, včetně snímků obrazovky, na stránce [Sestavení v prohlížeči s AAPS Builder](#aaps-builder). Nechte tu stránku otevřenou na jiné kartě.

Tlačítka níže otevírají GitHub na nové kartě Chromu. Pro návrat na tuto stránku klepněte na tlačítko karet vedle adresního řádku Chromu (čtverec s číslem) a zvolte tuto stránku.

(aaps-builder-setup-step1)=

## Krok 1 – Vytvořte si soukromý repozitář pro sestavení

Tímto si ve svém účtu GitHub vytvoříte vlastní soukromou kopii AAPS Builder: repozitář, ve kterém už je sestavovací workflow. Jen vy vidíte jeho obsah a aplikace, které v něm vzniknou. **Nemusíte** vytvářet fork AndroidAPS: zdrojový kód AAPS se při každém sestavení stáhne z oficiálního repozitáře AndroidAPS.

<label class="aapsb-label" for="aapsb-user">Vaše uživatelské jméno na GitHubu</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Nejprve se v tomto prohlížeči přihlaste na github.com (nemáte účet? vytvořte si ho zdarma). Potom se sem vraťte. Použijte své uživatelské jméno (je uvedené ve vašem profilu GitHub), ne e-mail: stránka se GitHubu zeptá, zda toto uživatelské jméno existuje.

<label class="aapsb-label" for="aapsb-repo">Název vašeho repozitáře</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Ponechte navržený název. Už jste repozitář vytvořili s jiným názvem? Zadejte sem přesně tento název.

```{note}
**Už máte repozitář AAPS Builder** (vytvořený starší verzí této stránky)? Nevytvářejte nový: zadejte sem jeho přesný název, tlačítko níže přeskočte a jednou aktualizujte jeho workflow: viz rámeček **Updating your copy** na konci tohoto kroku. Vaše secrety zůstanou, jak jsou.

Pokud přesto chcete nový repozitář, zvolte název, který ještě nemáte, například `my-aaps-2`, a v kroku 2 použijte stejné úložiště klíčů.

Nezadávejte název svého forku AndroidAPS: fork je veřejný a už se sestavuje vlastním workflow **AAPS CI**.
```

Váš repozitář: <code class="aapsb-repoUrl"></code>

Než použijete tlačítka níže, zkontrolujte tento název: stránka si pamatuje název z vaší poslední návštěvy.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Vytvořit můj soukromý repozitář</a>

Na stránce GitHubu, která se otevře, je už vše vyplněné: šablona `nightscout/aaps-builder`, váš účet jako vlastník, název vašeho repozitáře a **Private**. Nic neměňte a volbu **Include all branches** nechte nezaškrtnutou.

1. Klepněte na zelené tlačítko **Create repository**.
2. GitHub zobrazí váš nový repozitář se složkou `.github` a souborem `README.md`: v něm je sestavovací workflow. Kvůli kroku 2 se vraťte na tuto stránku.

```{admonition} Your new repository is empty (no files)?
:class: warning

Nebyl vytvořen ze šablony. Smažte ho (**Settings** → dole na stránce → **Delete this repository**) a potom znovu klepněte na **Vytvořit můj soukromý repozitář**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Repozitář už máte: zavřete kartu GitHubu a pokračujte na této stránce. Pokud v něm už je váš klíč, pokračujte [krokem 4](#aaps-builder-setup-step4). Viz [řešení problémů](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Aktualizace vaší kopie (existující repozitář AAPS Builder)</p>

Kroky sestavení se aktualizují za vás: při každém sestavení váš repozitář spustí verzi vydanou vývojáři AAPS v nightscout/aaps-builder a ve vašem repozitáři se nic nemění. Soubor workflow nahrazujete jen tehdy, když to oznámí [Aktualizace a změny dokumentace](../Maintenance/DocumentationUpdate.md) (například kvůli nové variantě sestavení), nebo jednou, pokud byl váš repozitář vytvořen podle starší verze této stránky nebo ze staré šablony. Váš secret `KEYSTORE_SET` zůstává beze změny.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">Otevřít nejnovější workflow</a>

   Na počítači klikněte na **ikonu kopírování** („Copy raw file“) vpravo nahoře u souboru. Na telefonu místo toho otevřete <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">verzi jako prostý text</a>, podržte prst na textu → **Vybrat vše** → **Kopírovat**.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Otevřít můj soubor workflow</a>

   Otevře `.github/workflows/build.yml` v <code class="aapsb-repoUrl"></code>. Klepněte na nabídku **⋯** vpravo nahoře u souboru a potom na **Edit file… In place** (na počítači klikněte na tužku).
3. Nahraďte celý text zkopírovaným workflow (na telefonu: podržte prst → **Vybrat vše** → **Vložit**) a potom dvakrát klikněte na **Commit changes…**. První řádek souboru ukazuje jeho verzi.

</div>

(aaps-builder-setup-step2)=

## Krok 2 – Váš podpisový klíč

Aplikace musí být podepsaná vaším vlastním klíčem. Vždy používejte stejný klíč, jinak budete muset pro aktualizaci AAPS odinstalovat (a přijít o jeho nastavení). Zvolte jednu ze dvou karet.

`````{tab-set}

````{tab-item} Už mám úložiště klíčů
Například z Android Studia (.jks).

<label class="aapsb-label" for="aapsb-ksFile">Soubor úložiště klíčů</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Heslo úložiště klíčů</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Alias klíče</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> Heslo klíče je stejné jako heslo úložiště klíčů</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Heslo klíče</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Zkontrolovat a pokračovat</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} Vytvořit nový klíč
Sestavujete AAPS poprvé? Nový klíč se vytvoří zde ve vašem prohlížeči. Nic se nikam neposílá.

<label class="aapsb-label" for="aapsb-newPass">Zvolte heslo (alespoň 8 znaků, bez písmen s diakritikou)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Zopakujte heslo</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Vytvořit klíč</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**Uložte si zálohu klíče!**

Stáhněte soubor. Tyto tři věci uchovávejte pohromadě na bezpečném místě mimo telefon (například ve vlastním cloudovém úložišti):

- soubor `aaps-keystore.jks`
- vaše heslo
- alias klíče: **`key0`**

Všechny tři budete potřebovat, pokud budete někdy sestavovat AAPS jiným způsobem, například v Android Studiu.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Stáhnout zálohu (aaps-keystore.jks)</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## Krok 3 – Předejte klíč svému repozitáři
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? Nejprve zkontrolujte, že jste v tomto prohlížeči přihlášeni na github.com: GitHub ukazuje 404 u soukromých repozitářů, když nejste přihlášeni. Jinak vaše uživatelské jméno nebo název repozitáře v kroku 1 neodpovídá vašemu repozitáři: zkontrolujte je na github.com a zadejte je v kroku 1.
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. Nejprve zkopírujte a vložte název, potom dlouhý kód. 4. Klepněte na „Add secret“. Hotovo, tento krok už nikdy nemusíte opakovat.
(aaps-builder-setup-step4)=
## Krok 4 – Sestavte aplikaci

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">Otevřít stránku sestavení</a>

   Otevře: <code class="aapsb-repoUrl"></code>

   GitHub ukazuje „Page not found“ (404)? Nejprve zkontrolujte, že jste v tomto prohlížeči přihlášeni na github.com: GitHub ukazuje 404 u soukromých repozitářů, když nejste přihlášeni. Jinak vaše uživatelské jméno nebo název repozitáře v kroku 1 neodpovídá vašemu repozitáři: zkontrolujte je na github.com a zadejte je v kroku 1. Místo toho se otevřela aplikace GitHub? Klepněte na „RUN WORKFLOW“, zkontrolujte verzi a variantu a znovu klepněte na „RUN WORKFLOW“. Pokud aplikace stále ukazuje „Nothing to see here“, stáhněte seznam dolů a uvidíte své sestavení.
2. Pokud se objeví výzva, klepněte na zelené tlačítko pro povolení workflow.
Seznam workflow obsahuje dvě položky: použijte „Build AAPS“. „AAPS Builder“ ignorujte: obsahuje kroky sestavení a nemá tlačítko „Run workflow“.
3. Klepněte na „Run workflow“ a potom na zelené tlačítko „Run workflow“. „latest“ sestaví nejnovější verzi AAPS. ***tip:*** *jinou verzi sestavíte tak, že místo „latest“ zadáte název jejího [tagu](https://github.com/nightscout/AndroidAPS/tags)*
4. Počkejte asi 15–30 minut. Zelená fajfka znamená, že je sestavení hotové.
Chcete e-mail, když je sestavení hotové? GitHub vám pošle e-mail jen tehdy, když sestavení selže. Pokud chcete e-mail dostat i po úspěšném sestavení: na github.com otevřete svůj profilový obrázek → Settings → Notifications → System → Actions a zrušte zaškrtnutí „Only notify for failed workflows“.

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Otevřete svůj repozitář a zkontrolujte, že obsahuje složku `.github` se souborem `workflows/build.yml`. Pokud je repozitář prázdný, nebyl vytvořen ze šablony: smažte ho (**Settings** → dole na stránce → **Delete this repository**) a znovu proveďte [krok 1](#aaps-builder-setup-step1) pomocí tlačítka.
2. Soubor tam je, ale GitHub ukazuje „This workflow does not exist“: viz [řešení problémů](#aaps-builder-ts-workflow-not-found).
3. Otevřete kartu Actions. Pokud je tam napsáno, že workflow jsou vypnutá, klepněte na zelené tlačítko pro jejich povolení. Potom v seznamu klepněte na „Build AAPS“.
```

(aaps-builder-setup-step5)=

## Krok 5 – Nainstalujte aplikaci do telefonu

```{admonition} Before every update: back up your settings!
:class: warning

1. V AAPS: Údržba → Exportovat nastavení. (Dělejte to stejně pravidelně, například po změně profilu nebo jednou měsíčně.)
2. Exportovaný soubor zkopírujte MIMO telefon, například na Disk Google nebo do Dropboxu. Záloha, která je jen v telefonu, se ztratí spolu s telefonem.
3. Uchovávejte tam i soubory APK a několik starších exportů. Pak se můžete vždy vrátit zpět.

[Jak exportovat nastavení](#ExportImportSettings-Settings-Export) · [Časté dotazy AAPS: jak uspořádat zálohy](#FAQ-organize-backups)
```

1. Otevřete tuto stránku v telefonu ve webovém prohlížeči (Chrome). Pokud budete vyzváni, přihlaste se na github.com.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Otevřít moje sestavení</a>

   Místo toho se otevřela aplikace GitHub? Neumí stahovat sestavení. V aplikaci otevřete nejnovější sestavení a klepněte na „Artifacts ↗“, nebo klepněte na ikonu sdílení a zvolte Chrome (nebo „Kopírovat odkaz“ a odkaz vložte do adresního řádku Chromu). Pokračujte v Chromu.

   GitHub ukazuje „Page not found“ (404)? Nejprve zkontrolujte, že jste v tomto prohlížeči přihlášeni na github.com: GitHub ukazuje 404 u soukromých repozitářů, když nejste přihlášeni. Jinak vaše uživatelské jméno nebo název repozitáře v kroku 1 neodpovídá vašemu repozitáři: zkontrolujte je na github.com a zadejte je v kroku 1.

   Aby se odkazy GitHubu neotevíraly v aplikaci: v Androidu Nastavení → Aplikace → GitHub → Otevírat ve výchozím nastavení → vypněte „Otevírat podporované odkazy“.
3. Klepněte na nejnovější sestavení se zelenou fajfkou ✅.
4. Posuňte se dolů k souhrnu sestavení a klepněte na velký odkaz „📱 Download AAPS …“ (nebo se posuňte níže k části „Artifacts“ a klepněte na aaps-….apk). Posouvejte prstem po textu, ne po diagramu kroků sestavení.
5. Když je stahování hotové, klepněte na soubor a zvolte Instalovat. Pokud budete vyzváni, povolte instalaci aplikací z tohoto zdroje.
6. aaps-wear-….apk je aplikace pro chytré hodinky. Pokud hodinky nepoužíváte, tento soubor vynechte.

APK se v repozitáři nezobrazuje v části „Code“, jen na stránce sestavení. Zůstává tam 14 dní.

Nová verze AAPS? Zálohujte si nastavení a potom ji sestavte podle [kroku 4](#aaps-builder-setup-step4). Váš repozitář nikdy nic nesestaví sám.

(aaps-builder-setup-step6)=

## Krok 6 – Volitelné: získejte aplikaci na Disk Google

Chcete, aby se APK objevilo na vašem Disku Google (a zůstalo tam natrvalo)? Přidejte ještě jeden secret, GDRIVE_OAUTH2. Tato stránka ho pro vás získá od Googlu. AAPS pak na vašem Disku Google uvidí a může měnit jen soubory, které samo vytvoří, nic jiného.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Připojit Disk Google</a>

   Google se otevře na nové kartě. Zvolte svůj účet Google a povolte AAPS zobrazovat a měnit jeho vlastní soubory. Pokud Google hlásí, že aplikace není ověřená, klepněte na „Rozšířená nastavení“ („Advanced“) a potom na „Přejít na …“ („Go to …“).
2. Pak nová karta zobrazí chybu, například **„Tento web není dostupný“** („This site can't be reached“) nebo **„127.0.0.1 refused to connect“**. **Tak to má být.** Odpověď Googlu je v adrese této karty.

   Klepněte na adresní řádek té karty a potom na ikonu kopírování vedle adresy (na počítači: označte celou adresu a zkopírujte ji). Začíná na `http://127.0.0.1:47913/`. Během několika minut se vraťte na tuto stránku: odpověď platí jen krátkou dobu.
3. <label class="aapsb-label" for="aapsb-googleUrl">Sem vložte zkopírovanou adresu</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">Získat GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">Otevřít stránku secretů</a>

   Otevře: <code class="aapsb-repoUrl"></code>

   GitHub ukazuje „Page not found“ (404)? Nejprve zkontrolujte, že jste v tomto prohlížeči přihlášeni na github.com: GitHub ukazuje 404 u soukromých repozitářů, když nejste přihlášeni. Jinak vaše uživatelské jméno nebo název repozitáře v kroku 1 neodpovídá vašemu repozitáři: zkontrolujte je na github.com a zadejte je v kroku 1.
5. Klepněte na „Kopírovat název“ a vložte ho do malého pole „Name“: `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Kopírovat název</button>
6. Klepněte na „Kopírovat secret“ a vložte kód do velkého pole „Secret“: <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Kopírovat secret</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Klepněte na „Add secret“.

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

Funguje i hodnota z přípravné stránky AAPS pro druhý způsob sestavení v prohlížeči: otevřete stránku secretů, přidejte název `GDRIVE_OAUTH2` a vložte svou hodnotu. Viz [Uložení sestavení na Disk Google](#aaps-builder-google-drive).
```

Od příštího sestavení se soubory APK ukládají také na Disk Google do složky AAPS/&lt;version&gt;.

Pokud 6 měsíců nic nesestavíte nebo změníte heslo ke Googlu, Google přístup zruší. Sestavení vám to pak oznámí: zopakujte tento krok.

----

Vše na této stránce běží ve vašem prohlížeči. Váš klíč a hesla se nikdy nikam neposílají, kromě míst, kam je sami vložíte. GitHubu se posílá jen vaše uživatelské jméno, aby se ověřilo, že existuje. V kroku 6 se odpověď Googlu posílá jen Googlu, aby se získal GDRIVE_OAUTH2. Sestavovací workflow spravují vývojáři AAPS v [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) a vychází z AAPS Builder (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Dlouhý kód zkopírován: vložte ho do velkého pole „Secret“ a potom klepněte na „Add secret“.</span>
- <span data-aapsb-msg="copiedName">Název zkopírován: vložte ho do malého pole „Name“.</span>
- <span data-aapsb-msg="userOk">✓ Uživatel GitHubu nalezen.</span>
- <span data-aapsb-msg="userBad">✗ Uživatel GitHubu s tímto jménem neexistuje. Použijte své uživatelské jméno (je uvedené ve vašem profilu GitHub), ne e-mail.</span>
- <span data-aapsb-msg="copiedShort">Zkopírováno ✓</span>
- <span data-aapsb-msg="needUser">Nejprve v kroku 1 zadejte své uživatelské jméno na GitHubu.</span>
- <span data-aapsb-msg="errPipe">Hesla a alias nesmí obsahovat znak |</span>
- <span data-aapsb-msg="errNoFile">Vyberte svůj soubor úložiště klíčů.</span>
- <span data-aapsb-msg="errEmpty">Vyplňte heslo a alias.</span>
- <span data-aapsb-msg="errPass">Špatné heslo úložiště klíčů.</span>
- <span data-aapsb-msg="errKeyPass">Špatné heslo klíče.</span>
- <span data-aapsb-msg="errAlias">Alias nebyl v úložišti klíčů nalezen. Dostupné: {aliases}</span>
- <span data-aapsb-msg="errFormat">Toto nevypadá jako soubor úložiště klíčů.</span>
- <span data-aapsb-msg="okHave">Úložiště klíčů je v pořádku! Pokračujte krokem 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Úložiště klíčů načteno. Heslo bude zkontrolováno při sestavení. Pokračujte krokem 3.</span>
- <span data-aapsb-msg="errShort">Heslo musí mít alespoň 8 znaků.</span>
- <span data-aapsb-msg="errAscii">Používejte jen a–z, A–Z, 0–9 a symboly jako ! ? # – bez mezer, bez písmen s diakritikou a bez |</span>
- <span data-aapsb-msg="errMatch">Hesla se neshodují.</span>
- <span data-aapsb-msg="working">Vytváří se klíč…</span>
- <span data-aapsb-msg="okNew">Klíč vytvořen. Stáhněte si zálohu níže a potom pokračujte krokem 3.</span>
- <span data-aapsb-msg="gNoUrl">Nejprve vložte celou adresu karty Googlu.</span>
- <span data-aapsb-msg="gNoCode">V této adrese není odpověď od Googlu. Zkopírujte celou adresu karty, která zobrazuje chybu. Začíná na http://127.0.0.1:47913/</span>
- <span data-aapsb-msg="gDenied">Přístup ke Googlu nebyl povolen. Klepněte znovu na „Připojit Disk Google“ a povolte přístup.</span>
- <span data-aapsb-msg="gOldUrl">Tato adresa patří ke staršímu pokusu. Klepněte znovu na „Připojit Disk Google“ a použijte novou adresu.</span>
- <span data-aapsb-msg="gWorking">Ptám se Googlu…</span>
- <span data-aapsb-msg="gFailed">Google odpověď nepřijal ({error}). Odpověď platí jen několik minut a jen jednou: klepněte znovu na „Připojit Disk Google“.</span>
- <span data-aapsb-msg="gNoRefresh">Google neposlal dlouhodobý přístup. Klepněte znovu na „Připojit Disk Google“.</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 je připraven. Přidejte ho níže jako secret.</span>
- <span data-aapsb-msg="gCopied">Kód zkopírován: vložte ho do velkého pole „Secret“ a potom klepněte na „Add secret“.</span>

</div>

<style>
  .rst-content .aapsb-label { display: block; font-weight: 700; margin: 14px 0 4px; }
  .rst-content .aapsb-input { display: block; width: 100%; max-width: 480px; padding: 8px 10px; font: inherit; border: 1px solid #ccc; border-radius: 4px; }
  .rst-content .aapsb-check { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
  .rst-content .aapsb-btn, .rst-content a.aapsb-btn:visited {
    display: inline-block; margin: 4px 0; padding: 8px 16px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700; text-decoration: none;
  }
  .rst-content .aapsb-btn:hover { background: #1f6391; color: #fff; }
  .rst-content .aapsb-btn.aapsb-secondary, .rst-content a.aapsb-btn.aapsb-secondary:visited { background: transparent; color: #2980b9; }
  .rst-content .aapsb-btn.aapsb-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsb-btn:disabled { opacity: .45; cursor: not-allowed; }
  .rst-content .aapsb-msg { display: inline-block; margin-left: 6px; }
  .rst-content .aapsb-msg.ok { color: #1a7f37; } .rst-content .aapsb-msg.err { color: #cf222e; } .rst-content .aapsb-msg.warn { color: #9a6700; }
  .rst-content .aapsb-box { background: #e7f2fa; border-radius: 4px; padding: 12px 14px; margin: 12px 0; }
  .rst-content section.aapsb-done > h2::after { content: " ✓"; color: #1a7f37; }
  .rst-content [hidden] { display: none !important; }
</style>

<script src="../_static/aaps-builder/aaps-builder.forge.min.js"></script>
<script>
// AAPS Builder setup page logic. Walks the user through creating a private copy of the
// github.com/nightscout/aaps-builder template (the build workflow is in it) and creating the
// KEYSTORE_SET secret. The repository then builds AAPS from the official source,
// github.com/nightscout/AndroidAPS, with GitHub Actions.
//
// The keystore and passwords never leave this browser. The only requests are asking GitHub's
// public API whether the typed username exists (only the name is sent) and, in the optional
// Google Drive step, sending Google's one-time answer to Google's token endpoint. The page's
// Content-Security-Policy (set in docs/shared.conf.py) allows only the AAPS documentation site
// itself, https://api.github.com and https://oauth2.googleapis.com/token.
//
// Based on AAPS Builder by the AAPS Builder authors (github.com/dio99/aaps-builder), GNU Affero
// General Public License v3.0 (AGPL-3.0). Modified for the AAPS documentation: texts in the page
// so they can be translated, workflow maintained in github.com/nightscout/aaps-builder.
// Vendor library: _static/aaps-builder/aaps-builder.forge.min.js = node-forge 1.3.1
// (BSD-3-Clause or GPL-2.0), https://github.com/digitalbazaar/forge, the unmodified
// dist/forge.min.js of the npm package node-forge@1.3.1.
(() => {
  const TEMPLATE = { owner: 'nightscout', name: 'aaps-builder' };
  const REPO_NAME = 'my-aaps';
  const WORKFLOW_PATH = '.github/workflows/build.yml';       // where the template puts it

  const $ = id => document.getElementById('aapsb-' + id);
  // The texts are in the page (hidden list above), so they are translated with it.
  const M = {};
  document.querySelectorAll('[data-aapsb-msg]').forEach(el => { M[el.dataset.aapsbMsg] = el.textContent.trim(); });
  const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => k in vars ? vars[k] : all);
  const store = {
    get: k => { try { return localStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { localStorage.setItem(k, v); } catch {} }
  };
  const done = step => { const el = document.getElementById('aaps-builder-setup-step' + step); if (el) el.closest('section').classList.add('aapsb-done'); };

  // ---------- step 1: links ----------
  const userInput = $('user');
  userInput.value = store.get('ghUser') || '';
  const user = () => userInput.value.trim().replace(/^@/, '');
  const repoInput = $('repo');
  repoInput.value = store.get('ghRepo') || REPO_NAME;
  const repo = () => repoInput.value.trim() || REPO_NAME;

  const LINKS = [
    ['openWorkflowFile', '/blob/HEAD/' + WORKFLOW_PATH],
    ['openSecrets', '/settings/secrets/actions/new'],
    ['openSecrets2', '/settings/secrets/actions/new'],
    ['openActions', '/actions/workflows/build.yml'],
    ['openRuns', '/actions/workflows/build.yml']
  ];

  function updateLinks() {
    const u = user();
    store.set('ghUser', u);
    store.set('ghRepo', repo());
    // GitHub's own "Use this template" page, with its documented prefill parameters: the copy is
    // private and contains the build workflow. owner=@me is the signed-in user.
    const p = new URLSearchParams({ template_owner: TEMPLATE.owner, template_name: TEMPLATE.name,
                                    owner: '@me', name: repo(), visibility: 'private' });
    $('createRepo').href = 'https://github.com/new?' + p;
    document.querySelectorAll('.aapsb-repoUrl').forEach(el => { el.textContent = `github.com/${u || '…'}/${repo()}`; });
    const base = `https://github.com/${encodeURIComponent(u)}/${encodeURIComponent(repo())}`;
    for (const [id, path] of LINKS) $(id).href = u ? base + path : '#aaps-builder-setup-step1';
  }
  userInput.addEventListener('input', updateLinks);
  // Check that the username exists (GitHub's public API, sends only the name)
  let userTimer;
  async function checkUser() {
    const u = user();
    if (!u) { $('userMsg').textContent = ''; return; }
    try {
      const r = await fetch(`https://api.github.com/users/${encodeURIComponent(u)}`);
      if (u !== user()) return;
      if (r.status === 200) msg('userMsg', t('userOk'), 'ok');
      else if (r.status === 404) msg('userMsg', t('userBad'), 'err');
      else $('userMsg').textContent = '';
    } catch { $('userMsg').textContent = ''; }
  }
  userInput.addEventListener('input', () => { clearTimeout(userTimer); userTimer = setTimeout(checkUser, 600); });
  repoInput.addEventListener('input', updateLinks);
  for (const [id] of LINKS) {
    $(id).addEventListener('click', e => { if (!user()) { e.preventDefault(); userInput.focus(); alert(t('needUser')); } });
  }
  $('createRepo').addEventListener('click', () => done(1));

  // ---------- helpers ----------
  const utf8 = s => new TextEncoder().encode(s);
  function bytesToB64(bytes) {
    let s = '';
    for (let i = 0; i < bytes.length; i += 0x8000) s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
    return btoa(s);
  }
  const binStrToBytes = s => Uint8Array.from(s, c => c.charCodeAt(0));
  const sha1 = async (...parts) => {
    const all = new Uint8Array(parts.reduce((n, p) => n + p.length, 0));
    let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
    return new Uint8Array(await crypto.subtle.digest('SHA-1', all));
  };
  const eq = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
  // JKS uses the password as UTF-16BE bytes
  const utf16be = s => { const b = new Uint8Array(s.length * 2); for (let i = 0; i < s.length; i++) { b[2*i] = s.charCodeAt(i) >> 8; b[2*i+1] = s.charCodeAt(i) & 255; } return b; };

  async function copyText(text) {
    try { await navigator.clipboard.writeText(text); }
    catch {
      const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta);
      ta.select(); document.execCommand('copy'); ta.remove();
    }
  }
  function msg(id, text, cls) { const el = $(id); el.className = 'aapsb-msg ' + cls; el.textContent = text; }

  // Step 3 stays hidden until the key is ready. It is a plain list, not a <div>: Crowdin breaks a list
  // in a <div> that stands directly after a heading.
  const step3List = $('openSecrets').closest('ol');
  if (step3List) step3List.hidden = true;

  let secretValue = null;
  function setSecret(ksBytes, storePass, alias, keyPass) {
    const raw = [bytesToB64(ksBytes), storePass, alias, keyPass].join('|');
    secretValue = bytesToB64(utf8(raw));
    $('secretPreview').textContent = secretValue.slice(0, 16) + '…';
    done(2);
    $('s3wait').hidden = true;
    if (step3List) step3List.hidden = false;
  }

  // ---------- step 2a: existing keystore ----------
  function parseJks(bytes) {
    const v = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
    if (v.getUint32(0) !== 0xFEEDFEED) return null;
    let o = 12; const n = v.getUint32(8); const entries = [];
    const readUtf = () => { const len = v.getUint16(o); o += 2; const s = new TextDecoder().decode(bytes.subarray(o, o + len)); o += len; return s; };
    const skipCert = () => { if (v.getUint32(4) === 2) readUtf(); const len = v.getUint32(o); o += 4 + len; };
    for (let i = 0; i < n; i++) {
      const tag = v.getUint32(o); o += 4;
      const alias = readUtf(); o += 8;
      if (tag === 1) {
        const len = v.getUint32(o); o += 4;
        const key = bytes.subarray(o, o + len); o += len;
        const chain = v.getUint32(o); o += 4;
        for (let c = 0; c < chain; c++) skipCert();
        entries.push({ alias, key });
      } else { skipCert(); }
    }
    return { entries, body: bytes.subarray(0, o), digest: bytes.subarray(o, o + 20) };
  }

  // Sun JKS KeyProtector: verify key password without fully decrypting
  async function jksKeyPassOk(encKeyInfo, pass) {
    // EncryptedPrivateKeyInfo: SEQ { AlgId, OCTET STRING data }
    const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, encKeyInfo)));
    const data = binStrToBytes(asn.value[1].value);
    const salt = data.subarray(0, 20), enc = data.subarray(20, data.length - 20), check = data.subarray(data.length - 20);
    const pw = utf16be(pass);
    const plain = new Uint8Array(enc.length);
    let d = salt;
    for (let off = 0; off < enc.length; off += 20) {
      d = await sha1(pw, d);
      for (let j = 0; j < 20 && off + j < enc.length; j++) plain[off + j] = enc[off + j] ^ d[j];
    }
    return eq(await sha1(pw, plain), check);
  }

  let haveBytes = null, haveKind = null, haveJks = null;
  $('ksFile').addEventListener('change', async () => {
    const f = $('ksFile').files[0]; $('haveMsg').textContent = '';
    if (!f) return;
    haveBytes = new Uint8Array(await f.arrayBuffer());
    haveJks = null; haveKind = null;
    try { haveJks = parseJks(haveBytes); } catch { haveJks = null; }
    if (haveJks) {
      haveKind = 'jks';
      const sel = $('ksAliasSel');
      sel.innerHTML = '';
      haveJks.entries.forEach(e => sel.add(new Option(e.alias, e.alias)));
      if (haveJks.entries.length > 0) {
        sel.hidden = false; $('ksAlias').hidden = true; $('ksAlias').value = haveJks.entries[0].alias;
        sel.onchange = () => { $('ksAlias').value = sel.value; };
      }
    } else if (haveBytes[0] === 0x30) {
      haveKind = 'p12';
      $('ksAliasSel').hidden = true; $('ksAlias').hidden = false;
    } else {
      msg('haveMsg', t('errFormat'), 'err');
    }
  });
  $('samePass').addEventListener('change', () => { $('keyPassWrap').hidden = $('samePass').checked; });

  $('haveGo').addEventListener('click', async () => {
    const pass = $('ksPass').value, alias = $('ksAlias').value.trim();
    const keyPass = $('samePass').checked ? pass : $('keyPass').value;
    if (!haveBytes) return msg('haveMsg', t('errNoFile'), 'err');
    if (!haveKind) return msg('haveMsg', t('errFormat'), 'err');
    if (!pass || !alias || !keyPass) return msg('haveMsg', t('errEmpty'), 'err');
    if ([pass, alias, keyPass].some(s => s.includes('|'))) return msg('haveMsg', t('errPipe'), 'err');

    try {
      if (haveKind === 'jks') {
        const d = await sha1(utf16be(pass), utf8('Mighty Aphrodite'), haveJks.body);
        if (!eq(d, haveJks.digest)) return msg('haveMsg', t('errPass'), 'err');
        const entry = haveJks.entries.find(e => e.alias.toLowerCase() === alias.toLowerCase());
        if (!entry) return msg('haveMsg', t('errAlias', { aliases: haveJks.entries.map(e => e.alias).join(', ') }), 'err');
        if (!(await jksKeyPassOk(entry.key, keyPass))) return msg('haveMsg', t('errKeyPass'), 'err');
        setSecret(haveBytes, pass, entry.alias, keyPass);
        return msg('haveMsg', t('okHave'), 'ok');
      }
      // PKCS12
      let p12;
      try {
        const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, haveBytes)));
        p12 = forge.pkcs12.pkcs12FromAsn1(asn, pass);
      } catch (e) {
        if (/password|MAC/i.test(String(e && e.message))) return msg('haveMsg', t('errPass'), 'err');
        // Could not parse locally; let the build validate it
        setSecret(haveBytes, pass, alias, keyPass);
        return msg('haveMsg', t('okHaveUnchecked'), 'warn');
      }
      const names = [...new Set(p12.safeContents.flatMap(sc => sc.safeBags.flatMap(b => (b.attributes.friendlyName || []))))];
      if (names.length && !names.some(n => n.toLowerCase() === alias.toLowerCase())) {
        return msg('haveMsg', t('errAlias', { aliases: names.join(', ') }), 'err');
      }
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHave'), 'ok');
    } catch (e) {
      console.error(e);
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHaveUnchecked'), 'warn');
    }
  });

  // ---------- step 2b: new keystore ----------
  // Use the browser's cryptographic RNG for everything forge needs (salts, IVs, serial)
  forge.random.getBytesSync = n => String.fromCharCode.apply(null, crypto.getRandomValues(new Uint8Array(n)));
  forge.random.getBytes = (n, cb) => cb ? cb(null, forge.random.getBytesSync(n)) : forge.random.getBytesSync(n);
  let newKsBytes = null;
  $('newGo').addEventListener('click', async () => {
    const p1 = $('newPass').value, p2 = $('newPass2').value;
    if (p1.length < 8) return msg('newMsg', t('errShort'), 'err');
    if (p1 !== p2) return msg('newMsg', t('errMatch'), 'err');
    if (!/^[\x21-\x7e]+$/.test(p1) || p1.includes('|')) return msg('newMsg', t('errAscii'), 'err');
    $('newGo').disabled = true;
    msg('newMsg', t('working'), '');
    try {
      const kp = await crypto.subtle.generateKey(
        { name: 'RSASSA-PKCS1-v1_5', modulusLength: 2048, publicExponent: new Uint8Array([1, 0, 1]), hash: 'SHA-256' },
        true, ['sign', 'verify']);
      const pkcs8 = new Uint8Array(await crypto.subtle.exportKey('pkcs8', kp.privateKey));
      const key = forge.pki.privateKeyFromAsn1(forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, pkcs8))));
      const cert = forge.pki.createCertificate();
      cert.publicKey = forge.pki.setRsaPublicKey(key.n, key.e);
      cert.serialNumber = '01' + forge.util.bytesToHex(forge.random.getBytesSync(8));
      cert.validity.notBefore = new Date();
      cert.validity.notAfter = new Date(); cert.validity.notAfter.setFullYear(cert.validity.notBefore.getFullYear() + 50);
      const subject = [{ name: 'commonName', value: 'AAPS' }];
      cert.setSubject(subject); cert.setIssuer(subject);
      cert.sign(key, forge.md.sha256.create());
      const asn = forge.pkcs12.toPkcs12Asn1(key, [cert], p1, { algorithm: '3des', friendlyName: 'key0', generateLocalKeyId: true });
      newKsBytes = binStrToBytes(forge.asn1.toDer(asn).getBytes());
      setSecret(newKsBytes, p1, 'key0', p1);
      $('backupBox').hidden = false;
      msg('newMsg', t('okNew'), 'ok');
    } catch (e) {
      console.error(e);
      msg('newMsg', String(e), 'err');
      $('newGo').disabled = false;
    }
  });
  $('downloadKs').addEventListener('click', () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([newKsBytes], { type: 'application/octet-stream' }));
    a.download = 'aaps-keystore.jks';
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });

  // ---------- step 6: Google Drive access (GDRIVE_OAUTH2) ----------
  // The same Google OAuth client, scope and PKCE flow as the AAPS preparation page
  // (github.com/nightscout/aaps-ci-preparation), so the build workflow reads the value the same
  // way: base64(client_id|refresh_token). Google sends the browser to a loopback address where
  // nothing listens: the tab shows an error, but its address holds the answer. The user copies that
  // address here, and this page sends the code to Google's token endpoint, and nowhere else.
  // The PKCE verifier stays in this tab, so the code is useless to anything else that sees it.
  const GOOGLE_CLIENT_ID = '705061051276-5ssikkg2ag39l7hj9t63saq549n3s2n5.apps.googleusercontent.com';
  const GOOGLE_REDIRECT = 'http://127.0.0.1:47913/aaps-builder';
  const session = {
    get: k => { try { return sessionStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { sessionStorage.setItem(k, v); } catch {} }
  };
  const randomHex = n => [...crypto.getRandomValues(new Uint8Array(n))].map(b => b.toString(16).padStart(2, '0')).join('');
  const b64url = bytes => bytesToB64(bytes).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

  // The link is ready before the tap, so the browser opens it as a normal link and does not
  // block it as a pop-up.
  async function setGoogleLink(verifier, state) {
    const challenge = b64url(new Uint8Array(await crypto.subtle.digest('SHA-256', utf8(verifier))));
    const p = new URLSearchParams({
      client_id: GOOGLE_CLIENT_ID, redirect_uri: GOOGLE_REDIRECT, response_type: 'code',
      scope: 'https://www.googleapis.com/auth/drive.file', access_type: 'offline',
      // consent: Google sends a refresh token only when the user is asked, also after an earlier grant
      prompt: 'consent', code_challenge_method: 'S256', code_challenge: challenge, state
    });
    $('googleAuth').href = 'https://accounts.google.com/o/oauth2/v2/auth?' + p;
  }
  // A new attempt: new verifier and state
  function newGoogleAttempt() {
    const verifier = randomHex(32), state = randomHex(16);
    session.set('gVerifier', verifier);
    session.set('gState', state);
    return setGoogleLink(verifier, state);
  }
  // Keep the attempt of this tab if the page is reloaded while the user is in the Google tab
  if (session.get('gVerifier') && session.get('gState')) setGoogleLink(session.get('gVerifier'), session.get('gState'));
  else newGoogleAttempt();

  let gdriveValue = null;
  $('googleGo').addEventListener('click', async () => {
    const text = $('googleUrl').value.trim();
    if (!text) return msg('googleMsg', t('gNoUrl'), 'err');
    let params;
    try { params = new URL(text).searchParams; } catch { return msg('googleMsg', t('gNoCode'), 'err'); }
    if (params.get('error')) return msg('googleMsg', t('gDenied'), 'err');
    const code = params.get('code');
    if (!code) return msg('googleMsg', t('gNoCode'), 'err');
    if (params.get('state') !== session.get('gState')) return msg('googleMsg', t('gOldUrl'), 'err');
    $('googleGo').disabled = true;
    msg('googleMsg', t('gWorking'), '');
    try {
      const r = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams({
          client_id: GOOGLE_CLIENT_ID, code, code_verifier: session.get('gVerifier'),
          grant_type: 'authorization_code', redirect_uri: GOOGLE_REDIRECT
        })
      });
      const data = await r.json().catch(() => ({}));
      if (!r.ok) {
        msg('googleMsg', t('gFailed', { error: data.error || r.status }), 'err');
        await newGoogleAttempt();
        return;
      }
      if (!data.refresh_token) { msg('googleMsg', t('gNoRefresh'), 'err'); await newGoogleAttempt(); return; }
      gdriveValue = bytesToB64(utf8(GOOGLE_CLIENT_ID + '|' + data.refresh_token));
      $('gdrivePreview').textContent = gdriveValue.slice(0, 16) + '…';
      $('gdriveReady').hidden = false;
      $('googleUrl').value = '';
      msg('googleMsg', t('gOk'), 'ok');
      done(6);
      await newGoogleAttempt();      // the code is used up; a new tap starts a new attempt
    } catch (e) {
      console.error(e);
      msg('googleMsg', t('gFailed', { error: String(e) }), 'err');
    } finally {
      $('googleGo').disabled = false;
    }
  });

  // ---------- step 3 / 6: copy secret names and values ----------
  document.querySelectorAll('[data-aapsb-copy]').forEach(b => b.addEventListener('click', async () => {
    const kind = b.dataset.aapsbCopy;
    const values = { name: 'KEYSTORE_SET', gdrive: 'GDRIVE_OAUTH2', secret: secretValue, gdriveValue };
    await copyText(values[kind]);
    if (kind === 'secret') msg('copyMsg', t('copied'), 'ok');
    if (kind === 'name') msg('copyMsg', t('copiedName'), 'ok');
    if (kind === 'gdriveValue') msg('gdriveCopyMsg', t('gCopied'), 'ok');
    const label = b.textContent;
    b.textContent = t('copiedShort');
    setTimeout(() => { b.textContent = label; }, 2000);
  }));

  updateLinks();
  checkUser();
})();
</script>
