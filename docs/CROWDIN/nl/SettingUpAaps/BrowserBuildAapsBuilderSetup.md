(aaps-builder-setup)=

# AAPS Builder-instelpagina

Bouw je eigen **AAPS**-app in GitHub. Je hoeft geen programma's te installeren en geen terminal te gebruiken. De eerste keer duurt het ongeveer 10 minuten. Daarna start je elke build zelf.

Elke stap wordt uitgebreider uitgelegd, met schermafbeeldingen, in [Bouwen in de browser met AAPS Builder](#aaps-builder). Houd die pagina open in een ander tabblad.

De knoppen hieronder openen GitHub in een nieuw tabblad van Chrome. Om terug te komen naar deze pagina tik je op de tabbladknop naast de adresbalk van Chrome (het vierkantje met een getal) en kies je deze pagina.

(aaps-builder-setup-step1)=

## Stap 1 – Maak je privé build-repository

Dit maakt je eigen privé-kopie van AAPS Builder in je GitHub-account: een repository waar de build-workflow al in zit. Alleen jij kunt hem zien, en ook de apps die hij bouwt. Je hoeft AndroidAPS **niet** te forken: de broncode van AAPS wordt bij elke build gedownload uit de officiële AndroidAPS-repository.

<label class="aapsb-label" for="aapsb-user">Je GitHub-gebruikersnaam</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Log eerst in op github.com in deze browser (nog geen account? maak er gratis een aan). Kom daarna hier terug. Gebruik je gebruikersnaam (te zien in je GitHub-profiel), niet je e-mailadres: de pagina vraagt aan GitHub of deze gebruikersnaam bestaat.

<label class="aapsb-label" for="aapsb-repo">Naam van je repository</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Houd de voorgestelde naam. Heb je je repository al met een andere naam gemaakt? Typ dan hier precies die naam.

```{note}
**Heb je al een AAPS Builder-repository** (gemaakt met een eerdere versie van deze pagina)? Maak dan geen nieuwe: typ hier precies de naam ervan, sla de knop hieronder over en werk de workflow één keer bij: zie **Updating your copy** aan het eind van deze stap. Je secrets blijven zoals ze zijn.

Wil je toch een nieuwe repository? Kies dan een naam die je nog niet hebt, bijvoorbeeld `my-aaps-2`, en gebruik dezelfde keystore in stap 2.

Typ niet de naam van je fork van AndroidAPS: een fork is openbaar, en die bouwt al met zijn eigen workflow **AAPS CI**.
```

Je repository:<code class="aapsb-repoUrl"></code>

Controleer deze naam voordat je de knoppen hieronder gebruikt: de pagina onthoudt de naam van je vorige bezoek.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Mijn privé-repository maken</a>

Op de GitHub-pagina die opent, is alles al ingevuld: de template `nightscout/aaps-builder`, je account als eigenaar, de naam van je repository en **Private**. Verander niets en laat **Include all branches** uitgevinkt.

1. Klik op de groene knop **Create repository**.
2. GitHub toont je nieuwe repository met een map `.github` en een bestand `README.md`: daarin zit de build-workflow. Kom terug naar deze pagina voor stap 2.

```{admonition} Your new repository is empty (no files)?
:class: warning

Hij is niet gemaakt vanuit de template. Verwijder hem (**Settings** → onderaan de pagina → **Delete this repository**) en tik daarna opnieuw op **Mijn privé-repository maken**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Je hebt je repository al: sluit het GitHub-tabblad en ga verder op deze pagina. Staat je sleutel er al in, ga dan verder met [stap 4](#aaps-builder-setup-step4). Zie [probleemoplossing](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Je kopie bijwerken (bestaande AAPS Builder-repository)</p>

De bouwstappen worden voor je bijgewerkt: bij elke build gebruikt je repository de versie die de AAPS-ontwikkelaars in nightscout/aaps-builder hebben uitgebracht, en er verandert niets in je repository. Je vervangt je workflowbestand alleen als [Updates & wijzigingen in de documentatie](../Maintenance/DocumentationUpdate.md) dat aankondigt (bijvoorbeeld voor een nieuwe buildvariant), of één keer als je repository is gemaakt met een eerdere versie van deze pagina of met de oude template. Je secret `KEYSTORE_SET` blijft zoals het is.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">De nieuwste workflow openen</a>

   Op een computer klik je rechtsboven in het bestand op het **kopieerpictogram** ("Copy raw file"). Op een telefoon open je in plaats daarvan de <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">versie als platte tekst</a>, houd je de tekst ingedrukt → **Alles selecteren** → **Kopiëren**.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Mijn workflowbestand openen</a>

   Opent `.github/workflows/build.yml` in <code class="aapsb-repoUrl"></code>. Tik rechtsboven in het bestand op het menu **⋯** en daarna op **Edit file… In place** (op een computer: klik op het potlood).
3. Vervang de hele tekst door de gekopieerde workflow (op een telefoon: ingedrukt houden → **Alles selecteren** → **Plakken**) en klik daarna twee keer op **Commit changes…**. De eerste regel van het bestand toont de versie.

</div>

(aaps-builder-setup-step2)=

## Stap 2 – Je ondertekeningssleutel

De app moet met je eigen sleutel ondertekend worden. Gebruik altijd dezelfde sleutel. Anders moet je AAPS verwijderen (en verlies je de instellingen) om bij te werken. Kies een van de twee tabbladen.

`````{tab-set}

````{tab-item} Ik heb al een keystore
Bijvoorbeeld uit Android Studio (.jks).

<label class="aapsb-label" for="aapsb-ksFile">Keystore-bestand</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Keystore-wachtwoord</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Sleutelalias (key alias)</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> Het sleutelwachtwoord is hetzelfde als het keystore-wachtwoord</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Sleutelwachtwoord (key password)</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Controleren en doorgaan</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} Een nieuwe sleutel maken
Bouw je AAPS voor het eerst? Hier in je browser wordt een nieuwe sleutel gemaakt. Er wordt niets verstuurd.

<label class="aapsb-label" for="aapsb-newPass">Kies een wachtwoord (minstens 8 tekens, geen letters met accenten)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Herhaal het wachtwoord</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Sleutel maken</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**Bewaar een back-up van je sleutel!**

Download het bestand. Bewaar deze drie samen op een veilige plek buiten je telefoon (bijv. je eigen cloudopslag):

- het bestand `aaps-keystore.jks`
- je wachtwoord
- de alias van de sleutel: **`key0`**

Je hebt ze alle drie nodig als je AAPS ooit op een andere manier bouwt, bijv. met Android Studio.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Back-up downloaden (aaps-keystore.jks)</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## Stap 3 – Geef de sleutel aan je repository
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? Controleer eerst of je in deze browser bent ingelogd op github.com: GitHub toont 404 voor privé-repositories als je niet bent ingelogd. Anders past je gebruikersnaam of de naam van je repository in stap 1 niet bij je repository: controleer ze op github.com en typ ze in stap 1.
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. Kopieer en plak eerst de naam, daarna de lange code. 4. Tik op "Add secret". Klaar, dit hoef je nooit meer te doen.
(aaps-builder-setup-step4)=
## Stap 4 – De app bouwen

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">De buildpagina openen</a>

   Opent: <code class="aapsb-repoUrl"></code>

   Krijg je "Page not found" (404)? Controleer eerst of je in deze browser bent ingelogd op github.com: GitHub toont 404 voor privé-repositories als je niet bent ingelogd. Anders past je gebruikersnaam of de naam van je repository in stap 1 niet bij je repository: controleer ze op github.com en typ ze in stap 1. Is in plaats daarvan de GitHub-app geopend? Tik op "RUN WORKFLOW", controleer de versie en de variant en tik nog een keer op "RUN WORKFLOW". Toont de app nog steeds "Nothing to see here"? Trek de lijst dan omlaag om je build te zien.
2. Als dat gevraagd wordt, klik je op de groene knop om workflows aan te zetten.
De lijst met workflows toont twee items: gebruik "Build AAPS". Negeer "AAPS Builder": daarin staan de buildstappen en het heeft geen knop "Run workflow".
3. Klik op "Run workflow" en daarna op de groene knop "Run workflow". "latest" bouwt de nieuwste versie van AAPS. ***tip:*** *je kunt een andere versie bouwen door de naam van de [tag](https://github.com/nightscout/AndroidAPS/tags) te typen in plaats van "latest"*
4. Wacht ongeveer 15–30 minuten. Een groen vinkje betekent dat de build klaar is.
Wil je een e-mail krijgen als de build klaar is? GitHub stuurt je alleen een e-mail als een build mislukt. Om er ook een te krijgen als hij lukt: open op github.com je profielfoto → Settings → Notifications → System → Actions en zet het vinkje bij "Only notify for failed workflows" uit.

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Open je repository en controleer of er een map `.github` met het bestand `workflows/build.yml` in staat. Is de repository leeg, dan is hij niet gemaakt vanuit de template: verwijder hem (**Settings** → onderaan de pagina → **Delete this repository**) en doe [stap 1](#aaps-builder-setup-step1) opnieuw met de knop.
2. Het bestand is er, maar GitHub toont "This workflow does not exist": zie [probleemoplossing](#aaps-builder-ts-workflow-not-found).
3. Open het tabblad Actions. Staat er dat workflows uitgeschakeld zijn? Klik dan op de groene knop om ze aan te zetten. Klik daarna in de lijst op "Build AAPS".
```

(aaps-builder-setup-step5)=

## Stap 5 – Installeren op je telefoon

```{admonition} Before every update: back up your settings!
:class: warning

1. In AAPS: Onderhoud → Exporteer instellingen. (Doe dit sowieso regelmatig, bijv. na een wijziging van je profiel of één keer per maand.)
2. Kopieer het geëxporteerde bestand NAAR BUITEN de telefoon, bijv. naar Google Drive of Dropbox. Een back-up die alleen op de telefoon staat, raak je samen met de telefoon kwijt.
3. Bewaar daar ook de APK-bestanden en een paar oudere exports. Dan kun je altijd terug.

[Instellingen exporteren](#ExportImportSettings-Settings-Export) · [AAPS FAQ: back-ups ordenen](#FAQ-organize-backups)
```

1. Open deze pagina op je telefoon, in de webbrowser (Chrome). Log in op github.com als daarom gevraagd wordt.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Mijn builds openen</a>

   Is in plaats daarvan de GitHub-app geopend? Die kan geen builds downloaden. Open in de app de nieuwste build en tik op "Artifacts ↗", of tik op het deelicoon en kies Chrome (of "Copy link" en plak de link daarna in de adresbalk van Chrome). Ga verder in Chrome.

   Krijg je "Page not found" (404)? Controleer eerst of je in deze browser bent ingelogd op github.com: GitHub toont 404 voor privé-repositories als je niet bent ingelogd. Anders past je gebruikersnaam of de naam van je repository in stap 1 niet bij je repository: controleer ze op github.com en typ ze in stap 1.

   Zo voorkom je dat GitHub-links in de app openen: Android-instellingen → Apps → GitHub → Standaard openen → zet "Ondersteunde links openen" uit.
3. Tik op de nieuwste build met een groen vinkje ✅.
4. Scrol omlaag naar de samenvatting van de build en tik op de grote link "📱 Download AAPS …" (of scrol verder omlaag naar "Artifacts" en tik op aaps-….apk). Scrol met je vinger op de tekst, niet op het schema met de buildstappen.
5. Als de download klaar is, tik je op het bestand en kies je Installeren. Als erom gevraagd wordt, sta dan het installeren van apps uit deze bron toe.
6. aaps-wear-….apk is voor een smartwatch. Sla het over als je er geen gebruikt.

De APK staat niet onder "Code" in je repository, alleen op de buildpagina. Hij wordt 14 dagen bewaard.

Nieuwe versie van AAPS? Maak een back-up van je instellingen en bouw hem daarna met [stap 4](#aaps-builder-setup-step4). Je repository bouwt nooit zelf iets.

(aaps-builder-setup-step6)=

## Stap 6 – Optioneel: de app in Google Drive krijgen

Wil je dat de APK in je Google Drive verschijnt (voor altijd bewaard)? Voeg nog één secret toe: GDRIVE_OAUTH2. Deze pagina haalt het voor je op bij Google. AAPS kan dan alleen de bestanden zien en wijzigen die het zelf in je Google Drive maakt, verder niets.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Google Drive verbinden</a>

   Google opent in een nieuw tabblad. Kies je Google-account en geef AAPS toestemming om zijn eigen bestanden te zien en te wijzigen. Zegt Google dat de app niet geverifieerd is? Tik dan op "Advanced" (Geavanceerd) en daarna op "Go to …" (Ga naar …).
2. Het nieuwe tabblad toont dan een foutmelding zoals **"This site can't be reached"** (Kan deze site niet bereiken) of **"127.0.0.1 refused to connect"**. **Dat is normaal.** Het antwoord van Google staat in het adres van dat tabblad.

   Tik op de adresbalk van dat tabblad en dan op het kopieerpictogram naast het adres (op een computer: selecteer het hele adres en kopieer het). Het begint met `http://127.0.0.1:47913/`. Kom binnen een paar minuten terug naar deze pagina: het antwoord is maar korte tijd geldig.
3. <label class="aapsb-label" for="aapsb-googleUrl">Plak hier het gekopieerde adres</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">GDRIVE_OAUTH2 ophalen</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">De pagina met secrets openen</a>

   Opent: <code class="aapsb-repoUrl"></code>

   Krijg je "Page not found" (404)? Controleer eerst of je in deze browser bent ingelogd op github.com: GitHub toont 404 voor privé-repositories als je niet bent ingelogd. Anders past je gebruikersnaam of de naam van je repository in stap 1 niet bij je repository: controleer ze op github.com en typ ze in stap 1.
5. Tik op "Naam kopiëren" en plak het in het kleine veld "Name": `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Naam kopiëren</button>
6. Tik op "Secret kopiëren" en plak de code in het grote vak "Secret": <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Secret kopiëren</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Tik op "Add secret".

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

Een waarde van de AAPS-voorbereidingspagina van de andere manier van bouwen in de browser werkt ook: open de pagina met secrets, voeg de naam `GDRIVE_OAUTH2` toe en plak je waarde. Zie [De app ook in Google Drive opslaan](#aaps-builder-google-drive).
```

Bij de volgende build worden de APK's ook in Google Drive opgeslagen, in de map AAPS/&lt;version&gt;.

Als je 6 maanden niet bouwt of je Google-wachtwoord verandert, stopt Google de toegang. De build meldt dat dan: doe deze stap opnieuw.

----

Alles op deze pagina draait in je browser. Je sleutel en wachtwoorden worden nooit verstuurd, behalve naar de plek waar je ze zelf plakt. Alleen je GitHub-gebruikersnaam wordt naar GitHub gestuurd, om te controleren of die bestaat. In stap 6 wordt het antwoord van Google alleen naar Google gestuurd, om GDRIVE_OAUTH2 te krijgen. De build-workflow wordt door de AAPS-ontwikkelaars onderhouden in [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) en is gebaseerd op AAPS Builder (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Lange code gekopieerd: plak hem in het grote vak "Secret" en tik daarna op "Add secret".</span>
- <span data-aapsb-msg="copiedName">Naam gekopieerd: plak hem in het kleine veld "Name".</span>
- <span data-aapsb-msg="userOk">✓ GitHub-gebruiker gevonden.</span>
- <span data-aapsb-msg="userBad">✗ Geen GitHub-gebruiker met deze naam. Gebruik je gebruikersnaam (te zien in je GitHub-profiel), niet je e-mailadres.</span>
- <span data-aapsb-msg="copiedShort">Gekopieerd ✓</span>
- <span data-aapsb-msg="needUser">Vul eerst je GitHub-gebruikersnaam in bij stap 1.</span>
- <span data-aapsb-msg="errPipe">Wachtwoorden en alias mogen het teken | niet bevatten</span>
- <span data-aapsb-msg="errNoFile">Kies je keystore-bestand.</span>
- <span data-aapsb-msg="errEmpty">Vul het wachtwoord en de alias in.</span>
- <span data-aapsb-msg="errPass">Verkeerd keystore-wachtwoord.</span>
- <span data-aapsb-msg="errKeyPass">Verkeerd sleutelwachtwoord.</span>
- <span data-aapsb-msg="errAlias">Alias niet gevonden in de keystore. Beschikbaar: {aliases}</span>
- <span data-aapsb-msg="errFormat">Dit lijkt geen keystore-bestand te zijn.</span>
- <span data-aapsb-msg="okHave">Keystore OK! Ga verder met stap 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Keystore gelezen. Het wachtwoord wordt gecontroleerd als je bouwt. Ga verder met stap 3.</span>
- <span data-aapsb-msg="errShort">Het wachtwoord moet minstens 8 tekens hebben.</span>
- <span data-aapsb-msg="errAscii">Gebruik alleen a–z, A–Z, 0–9 en tekens zoals ! ? # – geen spaties, geen letters met accenten en geen |</span>
- <span data-aapsb-msg="errMatch">De wachtwoorden zijn niet gelijk.</span>
- <span data-aapsb-msg="working">Sleutel wordt gemaakt…</span>
- <span data-aapsb-msg="okNew">Sleutel gemaakt. Download hieronder de back-up en ga daarna verder met stap 3.</span>
- <span data-aapsb-msg="gNoUrl">Plak eerst het hele adres van het Google-tabblad.</span>
- <span data-aapsb-msg="gNoCode">In dit adres staat geen antwoord van Google. Kopieer het hele adres van het tabblad met de foutmelding, beginnend met http://127.0.0.1:47913/</span>
- <span data-aapsb-msg="gDenied">Toegang tot Google is niet toegestaan. Tik opnieuw op "Google Drive verbinden" en sta de toegang toe.</span>
- <span data-aapsb-msg="gOldUrl">Dit adres hoort bij een eerdere poging. Tik opnieuw op "Google Drive verbinden" en gebruik het nieuwe adres.</span>
- <span data-aapsb-msg="gWorking">Google wordt gevraagd…</span>
- <span data-aapsb-msg="gFailed">Google heeft het niet geaccepteerd ({error}). Het antwoord is maar een paar minuten geldig en maar één keer: tik opnieuw op "Google Drive verbinden".</span>
- <span data-aapsb-msg="gNoRefresh">Google heeft geen toegang voor lange tijd gegeven. Tik opnieuw op "Google Drive verbinden".</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 is klaar. Voeg het hieronder toe als secret.</span>
- <span data-aapsb-msg="gCopied">Code gekopieerd: plak hem in het grote vak "Secret" en tik daarna op "Add secret".</span>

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
