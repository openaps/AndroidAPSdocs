(aaps-ci-troubleshooting)=

# Sestavení v prohlížeči: řešení problémů

```{note}
Na této stránce najdete tipy pro řešení problémů se [Sestavením v prohlížeči](../SettingUpAaps/BrowserBuild.md).
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### Krok 1: repozitář

(aaps-builder-ts-repo-exists)=

#### „my-aaps already exists in this account“

![Repozitář už existuje](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

Tento repozitář už máte, například z dřívějšího pokusu. Zavřete kartu GitHubu, ponechte tento název v kroku 1 stránky nastavení a pokračujte. Pokud jste pro něj už provedli kroky 2 a 3, váš klíč v něm stále je: pokračujte [krokem 4](#aaps-builder-step4). Pokud byl vytvořen starší verzí stránky nastavení, jednou aktualizujte jeho workflow podle části [Aktualizace AAPS](#aaps-builder-updates). Chcete začít znovu od začátku? Zadejte jiný název, například `my-aaps-2`, a v kroku 2 použijte stejné úložiště klíčů.

(aaps-builder-ts-user-not-found)=

#### „No GitHub user with this name“

![Uživatel GitHubu neexistuje](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- **„No GitHub user with this name“** v kroku 1: zadejte své uživatelské jméno na GitHubu tak, jak je uvedeno ve vašem profilu GitHub, ne e-mail.
- **Chybí tlačítko „Build AAPS“ nebo „Run workflow“, nebo je repozitář prázdný**: repozitář nebyl vytvořen ze šablony. Smažte ho (**Settings** → konec stránky → **Delete this repository**) a proveďte [krok 1](#aaps-builder-step1) znovu pomocí tlačítka **Vytvořit můj soukromý repozitář**.

### Krok 3: secret

(aaps-builder-ts-404)=

#### „Page not found“ (404)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **„Page not found“ (404), když stránka nastavení otevře GitHub**: přihlaste se na github.com ve stejném prohlížeči (GitHub ukazuje 404 u soukromých repozitářů, když nejste přihlášeni). Pokud jste přihlášeni, uživatelské jméno nebo název repozitáře v kroku 1 stránky nastavení neodpovídá vašemu repozitáři. Zadejte přesné názvy.

### Krok 4: sestavení

(aaps-builder-ts-workflow-not-found)=

#### „This workflow does not exist“

![Workflow neexistuje („This workflow does not exist“)](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

Hned po vytvoření repozitáře GitHub možná ještě nenačetl jeho soubor workflow: na kartě **Actions** chybí **Build AAPS** a není tam tlačítko **Run workflow**. Jakákoli malá změna v souboru přiměje GitHub, aby ho načetl:

1. Ve svém repozitáři otevřete **Code**, pak složku `.github`, pak `workflows` a pak soubor `build.yml`.
2. Klepněte na nabídku **⋯** vpravo nahoře u souboru a pak na **Edit file… In place** (na počítači klikněte na tužku).

   ![Nabídka souboru](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. Klepněte úplně na konec textu a přidejte prázdný řádek (Enter). Nahoře klepněte na **Commit changes…**.

   ![Editor](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. Znovu klepněte na **Commit changes**.

   ![Commit changes](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. Znovu otevřete kartu **Actions**: **Build AAPS** je teď v seznamu workflow (na telefonu se seznam otevře ikonou vlevo od **All workflows**). Klepněte na něj a pak na **Run workflow**.

   ![Seznam workflow](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### Sestavení selhalo (červený křížek)

1. Na stránce nastavení klepněte na **Otevřít moje sestavení** a pak na sestavení s červeným křížkem.

   ![Neúspěšné sestavení](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. Stránka sestavení ukazuje **Failure** a také, která část selhala: **AAPS / Check** (repozitář, secret, verze nebo varianta: nic se nesestavilo) nebo **AAPS / Build AAPS**.

   ![Stránka sestavení: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. Posuňte stránku dolů k **Annotations**, s prstem na textu, ne na diagramu. Červené řádky vysvětlují problém: klepnutím na **Show more** si přečtěte celou zprávu a pak ji najděte níže.

   ![Annotations](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **„Secret KEYSTORE_SET is missing“**: proveďte krok 3 stránky nastavení.
- **Sestavení se zastaví se zprávou „This repository is PUBLIC“**: ve svém repozitáři otevřete **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private** a potom sestavte znovu.
- **„Version … does not exist“**: sestavit lze jen vydané verze **AAPS**, tedy ty, které jsou na [stránce tagů](https://github.com/nightscout/AndroidAPS/tags) nightscout/AndroidAPS, například `3.3.2.0`. Název větve, například `dev`, nefunguje. Použijte `latest` nebo zadejte tag přesně tak, jak je uveden.
- **„Variant … is not supported“**: váš soubor workflow je ve starší verzi. Nahraďte ho podle části [Aktualizace AAPS](#aaps-builder-updates).
- **„The secret is too short“**, **„The secret is not a valid code“** nebo **„The secret does not contain a keystore“**: do secretu byl vložen špatný text, často samotné slovo `KEYSTORE_SET` nebo jen část kódu. Ve svém repozitáři otevřete **Settings** → **Secrets and variables** → **Actions**, upravte `KEYSTORE_SET` a znovu vložte dlouhý kód z tlačítka **Kopírovat secret** (pokud jste stránku nastavení zavřeli, nejprve zopakujte její krok 2).
- **„Keystore, password or alias is wrong“**: zkontrolujte heslo a alias svého úložiště klíčů a potom zopakujte kroky 2 a 3 stránky nastavení.
- **„Google Drive access has expired or was revoked“**: zopakujte [krok 6](#aaps-builder-google-drive) a aktualizujte secret `GDRIVE_OAUTH2`.
- **"Process completed with exit code 1" and a red line with only a link to `services.gradle.org`**, after less than a minute: the build could not download Gradle, a tool it needs to build the app. The Gradle website was not responding. Your repository and your settings are fine. Wait half an hour, then [run the build again](#aaps-ci-rerun).
- **Jiná chyba**: [přečtěte si log sestavení](#aaps-ci-read-the-logs) a pak [spusťte sestavení znovu](#aaps-ci-rerun). Pokud znovu selže stejným způsobem, požádejte o pomoc a uveďte název kroku, který selhal, a řádky s chybou. Nikdy nesdílejte obsah svých secretů.

### Krok 5: aplikace

- **Chybí odkaz Download, nebo se otevřela aplikace GitHub**: aplikace GitHub neumí stahovat sestavení. Otevřete sestavení v Chromu podle [kroku 5](#aaps-builder-step5). Aby se odkazy GitHubu neotevíraly v aplikaci: v Androidu **Nastavení** → **Aplikace** → **GitHub** → **Otevírat ve výchozím nastavení** → vypněte **Otevírat podporované odkazy**.

## Řešení problémů s AAPS-CI

(aaps-ci-read-the-logs)=
### Nejdřív: zjistěte, co se pokazilo

Když sestavení selže, GitHub uchová záznam (log) každého kroku. Z logu zjistíte, který krok selhal a proč. Přečtěte si ho dřív, než zkusíte cokoli jiného: chybovou zprávu hledáte na této stránce a právě na ni se vás budou ptát ti, kdo vám pomáhají.

1. Ve své kopii AndroidAPS na GitHubu otevřete **Actions**. Neúspěšné sestavení má červený křížek. Klepněte na jeho název.

   ![Neúspěšný běh v seznamu Actions](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. Souhrn běhu ukazuje **Failure** a pod ním úlohu, která selhala (**Build AAPS** s červeným křížkem).

   ![Souhrn běhu](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. Sjeďte dolů na **Annotations** a klepněte na červený řádek **Build AAPS**.

   ![Annotations](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. Otevře se úloha. Kroky s šedým zatržítkem proběhly v pořádku. Krok s červeným křížkem je ten, který selhal: GitHub ho pro vás otevře. Kroky po něm byly přeskočeny (šedé kolečko).

   ![Kroky úlohy](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. Přečtěte si řádky těsně nad `Error: Process completed with exit code 1.`: ty vysvětlují problém. V tomto příkladu selhal krok **Retrieving Google Drive access token** s chybou `invalid_grant` a `Token has been expired or revoked.`, viz [Vypršel Google Refresh Token](#aaps-ci-google-token-expired).

   ![Chyba v logu](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
Žádáte o pomoc? Sdílejte název kroku, který selhal, a řádky s chybou (stačí snímek obrazovky jako ten výše). Nikdy nesdílejte obsah svých secretů.
```

(aaps-ci-update-secret)=
#### Aktualizace secretu

Mnoho oprav znamená nahradit hodnotu secretu. Ve své kopii AndroidAPS na GitHubu přejděte na **Settings** → **Secrets and variables** → **Actions** a klepněte na tužku vedle secretu.

![Seznam secretů](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

Zadejte nebo vložte novou hodnotu a klepněte na **Update secret**. GitHub nikdy nezobrazí starou hodnotu: pole je vždy prázdné.

![Update secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### Opětovné spuštění sestavení po opravě

Když jste opravili příčinu, nemusíte začínat od začátku: otevřete neúspěšný běh, klepněte na **...** (vpravo nahoře) a pak na **Re-run failed jobs**.

![Nabídka Re-run](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

Klepněte na **Re-run jobs**. Nové sestavení můžete také spustit jako obvykle přes **Run workflow**.

![Dialog Re-run](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### Webová stránka aaps-ci-preparation
  - Přípravnou stránku zobrazuje dočasný místní server (například Simple Web Server na počítači), který také přijímá obnovovací token (refresh token) Google.
  - Pokud vidíte obrazovku níže, místní server se zastavil nebo není dostupný.
  - Zavřete přípravnou stránku, zkontrolujte, že místní server běží, pak znovu otevřete aaps-ci-preparation.html stejným způsobem jako v Kroku 2 a dokončete zbývající kroky. To je potřeba hlavně při prvním propojení s Googlem během nastavení.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### Vypršel Google Refresh Token
  - Obnovovací tokeny (refresh token) Google OAuth2 vyprší, pokud nejsou použity 6 měsíců. Mohou být také neplatné z jiných důvodů (např. jste změnili heslo k účtu Google nebo jste přístup ručně zrušili). Více informací najdete v [dokumentaci Google OAuth2](https://developers.google.com/identity/protocols/oauth2).
  - V [logu sestavení](#aaps-ci-read-the-logs) selže krok **Retrieving Google Drive access token** s chybou `invalid_grant` a `Token has been expired or revoked.`:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - Pokud sestavení selže kvůli vypršelému nebo zrušenému obnovovacímu tokenu Google, musíte znovu provést kroky [Google Drive Auth](#aaps-ci-google-drive-auth), abyste získali nový token `GDRIVE_OAUTH2`, pak [aktualizovat secret](#aaps-ci-update-secret) ve svém repozitáři na GitHubu a [spustit sestavení znovu](#aaps-ci-rerun).
  - Pokud autorizace znovu selže nebo se vás Google už neptá na souhlas, nejprve odeberte stávající přístup AAPS ze svého účtu Google, viz [níže](#aaps-ci-google-remove-access).

(aaps-ci-google-remove-access)=
### Odebrání přístupu AAPS z vašeho účtu Google a nová autorizace
  - Pokud autorizace Disku Google stále selhává nebo chcete začít znovu od čistého stavu, nejprve odeberte přístup, který jste dříve dali AAPS, a pak autorizaci proveďte znovu.
  - V telefonu otevřete [https://myaccount.google.com](https://myaccount.google.com), klepněte na **Zabezpečení** (Security), sjeďte dolů na **Vaše propojení s aplikacemi a službami třetích stran** (Your connections to third-party apps & services) a otevřete seznam propojených aplikací. Můžete také přejít přímo na [https://myaccount.google.com/connections](https://myaccount.google.com/connections).
  - V seznamu klepněte na **AAPS**.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - Stránka ukazuje přístup, který jste dali AAPS (soubory na Disku Google, které aplikace používá). Klepnutím na **Smazat vše** (Delete all) propojení odeberete. Klepnutím na **Zobrazit podrobnosti** (See details) si ho můžete nejprve prohlédnout.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - Na stránce podrobností klepněte na **Odebrat veškerý přístup** (Remove all access).

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - Klepněte na **Potvrdit** (Confirm).

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Google potvrdí, že AAPS už nemá přístup. AAPS se už v seznamu propojených aplikací nezobrazuje.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - Nyní spusťte autorizaci znovu od začátku: zavřete **obojí**, přípravnou stránku i aplikaci správce souborů, znovu otevřete aaps-ci-preparation.html ze správce souborů a znovu proveďte kroky [Google Drive Auth](#aaps-ci-google-drive-auth). Google vás znovu požádá o udělení přístupu a stránka vám poskytne nový token `GDRIVE_OAUTH2`.
  - [Aktualizujte secret `GDRIVE_OAUTH2`](#aaps-ci-update-secret) ve svém repozitáři na GitHubu novým tokenem a pak [spusťte sestavení znovu](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### Vypněte software, který může rušit ověření OAuth
  - Než se pokusíte získat klíč OAuth, vypněte v telefonu všechny VPN a bezpečnostní aplikace (firewall, antimalware, ...).

(aaps-ci-actions-permission)=
### Zkontrolujte nastavení oprávnění GitHub Actions
  - Ujistěte se, že zásady GitHub Actions jsou nastaveny na „Allow all actions and reusable workflows“ (Settings → Actions → General). Pokud to změníte, stiskněte **Save** pod možnostmi.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### Zkontrolujte nastavení oprávnění workflow na GitHubu
  - Pokud sestavení hned selže s chybou „Invalid workflow file“ podobnou té níže, jsou výchozí oprávnění workflow ve vašem repozitáři příliš omezená:

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - Ujistěte se, že oprávnění workflow jsou nastavena na „Read and write permissions“ (Settings → Actions → General → Workflow permissions), pak uložte a sestavovací workflow spusťte znovu.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### Sestavení selže při kontrole hesla úložiště klíčů
  - V [logu sestavení](#aaps-ci-read-the-logs) selže krok **Validating keystore, alias and password** s chybou `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect`, po které následuje `Keystore was tampered with, or password was incorrect`. Sestavení se tam zastaví: úložiště klíčů a hesla se kontrolují dřív, než se AAPS sestaví.

  ![Chybné heslo úložiště klíčů v logu sestavení](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - Sestavovací workflow zachová každý znak vašich hesel beze změny. Zadejte `KEYSTORE_PASSWORD` a `KEY_PASSWORD` přesně tak, jak jsou, bez přidaného zpětného lomítka nebo jiného escapovacího znaku. Pokud jste zpětná lomítka přidali, [aktualizujte secrety](#aaps-ci-update-secret) s heslem přesně tak, jak je. Níže uvedený příklad je chybný: heslo je `Example2026`, zpětné lomítko bylo přidáno.

  ![Heslo zadané s přidaným zpětným lomítkem](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - Pokud sestavení při podepisování APK stále selhává, i když je heslo správné, a heslo obsahuje `$`, zpětný apostrof (backtick), `"` nebo `\`, je soubor workflow ve vašem forku starší než září 2026 a tyto znaky ještě zpracovává. [Synchronizujte svůj fork](#Update-to-new-version-update-your-repo) s nejnovější verzí dev a pak sestavovací workflow spusťte znovu.
  - Svislá čára `|` je zvláštní případ. Přípravná stránka [Možnosti 1](#aaps-ci-option1) spojí úložiště klíčů, hesla a alias do jednoho secretu `KEYSTORE_SET`, oddělené znakem `|`, a workflow je podle tohoto znaku zase rozdělí. Heslo vytvořené přípravnou stránkou obsahuje jen písmena a číslice, takže u Možnosti 1 se to stát nemůže. Může se to stát jen tehdy, když jste si secret `KEYSTORE_SET` sestavili sami z hesla, které obsahuje `|`. V takovém případě smažte `KEYSTORE_SET` a místo něj zadejte samostatné secrety z [Možnosti 2](#aaps-ci-option2).
