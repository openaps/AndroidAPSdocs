(aaps-builder-setup)=

# AAPS Builderin asetussivu

Rakenna oma **AAPS**-sovelluksesi GitHubissa. Ei asennettavia ohjelmia, ei päätettä. Ensimmäisellä kerralla vie noin 10 minuuttia, sen jälkeen käynnistät jokaisen build-ajon itse.

Jokainen vaihe selitetään tarkemmin kuvakaappausten kanssa sivulla [Selainrakennus AAPS Builderilla](#aaps-builder). Pidä se sivu auki toisessa välilehdessä.

Alla olevat painikkeet avaavat GitHubin uuteen Chrome-välilehteen. Palataksesi tälle sivulle napauta Chromen osoiterivin vieressä olevaa välilehtipainiketta (neliö, jossa on numero) ja valitse tämä sivu.

(aaps-builder-setup-step1)=

## Vaihe 1 – Luo yksityinen build-repositorio

Tämä luo GitHub-tilillesi oman yksityisen kopion AAPS Builderista: repositorion, jossa build-työnkulku on valmiina. Vain sinä näet sen ja sen rakentamat sovellukset. AndroidAPS:ää **ei** tarvitse forkata: AAPS:n lähdekoodi ladataan jokaisessa build-ajossa virallisesta AndroidAPS-repositoriosta.

<label class="aapsb-label" for="aapsb-user">Your GitHub username</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Kirjaudu ensin github.com-sivustolle tällä selaimella (eikö sinulla ole tiliä? luo tili maksutta). Palaa sitten tänne. Käytä käyttäjänimeäsi (näkyy GitHub-profiilissasi), älä sähköpostiosoitettasi: sivu kysyy GitHubilta, onko tämä käyttäjänimi olemassa.

<label class="aapsb-label" for="aapsb-repo">Name of your repository</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Pidä ehdotettu nimi. Loitko repositoriosi jo toisella nimellä? Kirjoita täsmälleen se nimi tähän.

```{note}
**Onko sinulla jo AAPS Builder -repositorio** (tehty tämän sivun aiemmalla versiolla)? Älä luo uutta: kirjoita sen tarkka nimi tähän, ohita alla oleva painike ja päivitä sen työnkulku kerran: katso **Updating your copy** tämän vaiheen lopussa. Secretisi pysyvät ennallaan.

Jos haluat silti uuden repositorion, valitse nimi, jota sinulla ei vielä ole, esimerkiksi `my-aaps-2`, ja käytä samaa keystorea vaiheessa 2.

Älä kirjoita AndroidAPS-forkisi nimeä: fork on julkinen, ja se rakentaa jo omalla **AAPS CI** -työnkulullaan.
```

Your repository: <code class="aapsb-repoUrl"></code>

Tarkista tämä nimi ennen kuin käytät alla olevia painikkeita: sivu muistaa nimen edelliseltä käyntikerraltasi.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Create my private repository</a>

Avautuvalla GitHub-sivulla kaikki on jo täytetty: malli `nightscout/aaps-builder`, tilisi omistajana, repositoriosi nimi ja **Private**. Älä muuta mitään, ja jätä **Include all branches** valitsematta.

1. Napsauta vihreää **Create repository** -painiketta.
2. GitHub näyttää uuden repositoriosi, jossa on kansio `.github` ja tiedosto `README.md`: build-työnkulku on siinä. Palaa tälle sivulle vaihetta 2 varten.

```{admonition} Your new repository is empty (no files)?
:class: warning

Sitä ei luotu mallista. Poista se (**Settings** → sivun alaosa → **Delete this repository**) ja napauta sitten uudelleen **Create my private repository**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Sinulla on jo repositoriosi: sulje GitHub-välilehti ja jatka tällä sivulla. Jos avaimesi on jo siinä, jatka [vaiheesta 4](#aaps-builder-setup-step4). Katso [vianmääritys](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Updating your copy (olemassa oleva AAPS Builder -repositorio)</p>

Build-vaiheet päivitetään puolestasi: jokaisessa build-ajossa repositoriosi suorittaa AAPS-kehittäjien nightscout/aaps-builder-repositoriossa julkaiseman version, eikä repositoriossasi muutu mitään. Korvaat työnkulkutiedostosi vain silloin, kun [Dokumentaation päivitykset ja muutokset](../Maintenance/DocumentationUpdate.md) ilmoittaa siitä (esimerkiksi uuden build-variantin vuoksi), tai kerran, jos repositoriosi on tehty tämän sivun aiemmalla versiolla tai vanhasta mallista. `KEYSTORE_SET`-secretisi pysyy ennallaan.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">Open the newest workflow</a>

   Napsauta tietokoneella tiedoston oikeassa yläkulmassa olevaa **kopiointikuvaketta** (”Copy raw file”). Avaa puhelimella sen sijaan <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">pelkkä teksti -versio</a>, paina tekstiä pitkään → **Select all** → **Copy**.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Open my workflow file</a>

   Avaa tiedoston `.github/workflows/build.yml` kohteessa <code class="aapsb-repoUrl"></code>. Napauta tiedoston oikean yläkulman **⋯**-valikkoa ja sitten **Edit file… In place** (tietokoneella napsauta kynäkuvaketta).
3. Korvaa koko teksti kopioidulla työnkululla (puhelimessa: paina pitkään → **Select all** → **Paste**) ja napsauta sitten kahdesti **Commit changes…**. Tiedoston ensimmäinen rivi näyttää sen version.

</div>

(aaps-builder-setup-step2)=

## Vaihe 2 – Allekirjoitusavaimesi

Sovellus on allekirjoitettava omalla avaimellasi. Käytä aina samaa avainta, muuten joudut päivittääksesi poistamaan AAPS:n (ja menettämään sen asetukset). Valitse toinen kahdesta välilehdestä.

`````{tab-set}

````{tab-item} I already have a keystore
Esimerkiksi Android Studiosta (.jks).

<label class="aapsb-label" for="aapsb-ksFile">Keystore file</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Keystore password</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Key alias</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> Key password is the same as the keystore password</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Key password</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Check and continue</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} Create a new key
Rakennatko AAPS:n ensimmäistä kertaa? Uusi avain luodaan tässä selaimessasi. Mitään ei lähetetä minnekään.

<label class="aapsb-label" for="aapsb-newPass">Choose a password (at least 8 characters, no accented letters)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Repeat the password</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Create key</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**Tallenna avaimesi varmuuskopio!**

Lataa tiedosto. Säilytä nämä kolme yhdessä turvallisessa paikassa puhelimesi ulkopuolella (esim. omassa pilvitallennustilassasi):

- tiedosto `aaps-keystore.jks`
- salasanasi
- avaimen alias: **`key0`**

Tarvitset kaikki kolme, jos joskus rakennat AAPS:n muulla tavalla, esim. Android Studiolla.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Download backup (aaps-keystore.jks)</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## Vaihe 3 – Anna avain repositoriollesi
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? Tarkista ensin, että olet kirjautunut github.com-sivustolle tällä selaimella: GitHub näyttää yksityisille repositorioille 404, kun et ole kirjautunut. Muuten vaiheen 1 käyttäjänimesi tai repositorion nimi ei vastaa repositoriotasi: tarkista ne github.com-sivustolla ja kirjoita ne vaiheeseen 1.
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. Kopioi ja liitä ensin nimi, sitten pitkä koodi. 4. Napauta ”Add secret”. Valmis, tätä ei tarvitse koskaan tehdä uudelleen.
(aaps-builder-setup-step4)=
## Vaihe 4 – Rakenna sovellus

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">Open the build page</a>

   Avaa: <code class="aapsb-repoUrl"></code>

   Näkyykö ”Page not found” (404)? Tarkista ensin, että olet kirjautunut github.com-sivustolle tällä selaimella: GitHub näyttää yksityisille repositorioille 404, kun et ole kirjautunut. Muuten vaiheen 1 käyttäjänimesi tai repositorion nimi ei vastaa repositoriotasi: tarkista ne github.com-sivustolla ja kirjoita ne vaiheeseen 1. Avautuiko sen sijaan GitHub-sovellus? Napauta ”RUN WORKFLOW”, tarkista versio ja variantti ja napauta uudelleen ”RUN WORKFLOW”. Jos sovellus näyttää yhä ”Nothing to see here”, vedä luetteloa alas, niin näet build-ajosi.
2. Jos sitä pyydetään, ota työnkulut käyttöön napsauttamalla vihreää painiketta.
Työnkulkuluettelossa on kaksi kohtaa: käytä kohtaa ”Build AAPS”. Ohita ”AAPS Builder”: se sisältää build-vaiheet, eikä siinä ole ”Run workflow” -painiketta.
3. Napsauta ”Run workflow” ja sitten vihreää ”Run workflow” -painiketta. ”latest” rakentaa uusimman AAPS-version. ***vinkki:*** *voit rakentaa toisen version kirjoittamalla sen [tagin](https://github.com/nightscout/AndroidAPS/tags) nimen ”latest”-sanan tilalle*
4. Odota noin 15–30 minuuttia. Vihreä valintamerkki tarkoittaa, että se on valmis.
Haluatko sähköpostin, kun build-ajo on valmis? GitHub lähettää sinulle sähköpostia vain, kun build-ajo epäonnistuu. Saadaksesi viestin myös onnistumisesta: avaa github.com-sivustolla profiilikuvasi → Settings → Notifications → System → Actions ja poista valinta kohdasta ”Only notify for failed workflows”.

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Avaa repositoriosi ja tarkista, että siinä on kansio `.github`, jossa on tiedosto `workflows/build.yml`. Jos repositorio on tyhjä, sitä ei luotu mallista: poista se (**Settings** → sivun alaosa → **Delete this repository**) ja tee [vaihe 1](#aaps-builder-setup-step1) uudelleen painikkeella.
2. Tiedosto on olemassa, mutta GitHub näyttää ”This workflow does not exist”: katso [vianmääritys](#aaps-builder-ts-workflow-not-found).
3. Avaa Actions-välilehti. Jos siinä lukee, että työnkulut on poistettu käytöstä, ota ne käyttöön napsauttamalla vihreää painiketta. Napsauta sitten luettelosta ”Build AAPS”.
```

(aaps-builder-setup-step5)=

## Vaihe 5 – Asenna puhelimeesi

```{admonition} Before every update: back up your settings!
:class: warning

1. AAPS:ssä: Ylläpito → Vie asetukset. (Tee tämä joka tapauksessa säännöllisesti, esim. profiilin muutoksen jälkeen tai kerran kuukaudessa.)
2. Kopioi viety tiedosto POIS puhelimesta, esim. Google Driveen tai Dropboxiin. Varmuuskopio, joka on vain puhelimessa, katoaa puhelimen mukana.
3. Säilytä siellä myös APK-tiedostot ja useita vanhempia vientitiedostoja. Silloin voit aina palata takaisin.

[Asetusten vieminen](#ExportImportSettings-Settings-Export) · [AAPS:n usein kysytyt kysymykset: varmuuskopioiden järjestäminen](#FAQ-organize-backups)
```

1. Avaa tämä sivu puhelimellasi verkkoselaimessa (Chrome). Kirjaudu github.com-sivustolle, jos sitä pyydetään.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Open my builds</a>

   Avautuiko sen sijaan GitHub-sovellus? Sillä ei voi ladata build-ajojen tuloksia. Avaa sovelluksessa uusin build-ajo ja napauta ”Artifacts ↗”, tai napauta jakokuvaketta ja valitse Chrome (tai ”Copy link”, ja liitä linkki Chromen osoiteriville). Jatka Chromessa.

   Näkyykö ”Page not found” (404)? Tarkista ensin, että olet kirjautunut github.com-sivustolle tällä selaimella: GitHub näyttää yksityisille repositorioille 404, kun et ole kirjautunut. Muuten vaiheen 1 käyttäjänimesi tai repositorion nimi ei vastaa repositoriotasi: tarkista ne github.com-sivustolla ja kirjoita ne vaiheeseen 1.

   Jos et halua GitHub-linkkien avautuvan sovelluksessa: Androidin Asetukset → Sovellukset → GitHub → Avaa oletuksena → poista käytöstä ”Avaa tuetut linkit”.
3. Napauta uusinta build-ajoa, jossa on vihreä valintamerkki ✅.
4. Vieritä alas build-ajon yhteenvetoon ja napauta isoa linkkiä ”📱 Download AAPS …” (tai vieritä alemmas kohtaan ”Artifacts” ja napauta aaps-….apk). Vieritä sormella tekstin kohdalla, älä build-vaiheiden kaavion kohdalla.
5. Kun lataus on valmis, napauta tiedostoa ja valitse Install (Asenna). Jos sitä kysytään, salli sovellusten asentaminen tästä lähteestä.
6. aaps-wear-….apk on älykelloa varten. Ohita se, jos et käytä älykelloa.

APK ei näy repositoriosi kohdassa ”Code”, vain build-sivulla. Se säilyy 14 päivää.

Uusi AAPS-versio? Varmuuskopioi asetuksesi ja rakenna se sitten [vaiheella 4](#aaps-builder-setup-step4). Repositoriosi ei koskaan rakenna mitään itsestään.

(aaps-builder-setup-step6)=

## Vaihe 6 – Valinnainen: sovellus Google Driveen

Haluatko APK:n näkyvän Google Drivessasi (säilyy pysyvästi)? Lisää yksi secret lisää, GDRIVE_OAUTH2. Tämä sivu hakee sen sinulle Googlelta. AAPS voi silloin nähdä ja muuttaa vain Google Driveesi itse luomiaan tiedostoja, ei mitään muuta.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Connect Google Drive</a>

   Google avautuu uuteen välilehteen. Valitse Google-tilisi ja anna AAPS:lle lupa nähdä ja muuttaa omia tiedostojaan. Jos Google ilmoittaa, ettei sovellusta ole vahvistettu, napauta ”Advanced” ja sitten ”Go to …”.
2. Uusi välilehti näyttää sitten virheen, kuten **”This site can't be reached”** tai **”127.0.0.1 refused to connect”** (tai vastaavan viestin selaimesi kielellä). **Tämä on odotettua.** Googlen vastaus on kyseisen välilehden osoitteessa.

   Napauta kyseisen välilehden osoiteriviä ja sitten osoitteen vieressä olevaa kopiointikuvaketta (tietokoneella: valitse koko osoite ja kopioi se). Se alkaa `http://127.0.0.1:47913/`. Palaa tälle sivulle muutaman minuutin kuluessa: vastaus on voimassa vain lyhyen aikaa.
3. <label class="aapsb-label" for="aapsb-googleUrl">Paste the copied address here</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">Get GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">Open the secrets page</a>

   Avaa: <code class="aapsb-repoUrl"></code>

   Näkyykö ”Page not found” (404)? Tarkista ensin, että olet kirjautunut github.com-sivustolle tällä selaimella: GitHub näyttää yksityisille repositorioille 404, kun et ole kirjautunut. Muuten vaiheen 1 käyttäjänimesi tai repositorion nimi ei vastaa repositoriotasi: tarkista ne github.com-sivustolla ja kirjoita ne vaiheeseen 1.
5. Napauta ”Copy name” ja liitä nimi pieneen ”Name”-kenttään: `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Copy name</button>
6. Napauta ”Copy secret” ja liitä koodi isoon ”Secret”-ruutuun: <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Copy secret</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Napauta ”Add secret”.

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

Myös toisen selainrakennustavan AAPS-valmistelusivulta saatu arvo toimii: avaa secrets-sivu, lisää nimi `GDRIVE_OAUTH2` ja liitä arvosi. Katso [Build-ajojen tallentaminen Google Driveen](#aaps-builder-google-drive).
```

Seuraavasta build-ajosta alkaen APK-tiedostot tallennetaan myös Google Driveen kansioon AAPS/&lt;version&gt;.

Jos et rakenna 6 kuukauteen tai vaihdat Google-salasanasi, Google lopettaa pääsyn. Build-ajo kertoo silloin siitä: tee tämä vaihe uudelleen.

----

Kaikki tällä sivulla toimii selaimessasi. Avaintasi ja salasanojasi ei koskaan lähetetä minnekään, paitsi sinne, minne liität ne itse. Vain GitHub-käyttäjänimesi lähetetään GitHubiin, jotta voidaan tarkistaa, että se on olemassa. Vaiheessa 6 Googlen vastaus lähetetään vain Googlelle GDRIVE_OAUTH2-arvon hakemiseksi. Build-työnkulkua ylläpitävät AAPS-kehittäjät repositoriossa [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), ja se perustuu AAPS Builderiin (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Pitkä koodi kopioitu: liitä se isoon ”Secret”-ruutuun ja napauta sitten ”Add secret”.</span>
- <span data-aapsb-msg="copiedName">Nimi kopioitu: liitä se pieneen ”Name”-kenttään.</span>
- <span data-aapsb-msg="userOk">✓ GitHub user found.</span>
- <span data-aapsb-msg="userBad">✗ Tällä nimellä ei löydy GitHub-käyttäjää. Käytä käyttäjänimeäsi (näkyy GitHub-profiilissasi), älä sähköpostiosoitettasi.</span>
- <span data-aapsb-msg="copiedShort">Kopioitu ✓</span>
- <span data-aapsb-msg="needUser">Kirjoita ensin GitHub-käyttäjänimesi vaiheeseen 1.</span>
- <span data-aapsb-msg="errPipe">Salasanoissa ja aliaksessa ei saa olla merkkiä |</span>
- <span data-aapsb-msg="errNoFile">Valitse keystore-tiedostosi.</span>
- <span data-aapsb-msg="errEmpty">Täytä salasana ja alias.</span>
- <span data-aapsb-msg="errPass">Väärä keystoren salasana.</span>
- <span data-aapsb-msg="errKeyPass">Väärä avaimen salasana.</span>
- <span data-aapsb-msg="errAlias">Aliasta ei löydy keystoresta. Käytettävissä: {aliases}</span>
- <span data-aapsb-msg="errFormat">Tämä ei näytä keystore-tiedostolta.</span>
- <span data-aapsb-msg="okHave">Keystore OK! Continue with step 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Keystore luettu. Salasana tarkistetaan build-ajon yhteydessä. Jatka vaiheeseen 3.</span>
- <span data-aapsb-msg="errShort">Salasanassa on oltava vähintään 8 merkkiä.</span>
- <span data-aapsb-msg="errAscii">Käytä vain merkkejä a–z, A–Z, 0–9 ja symboleja, kuten ! ? # – ei välilyöntejä, ei aksentillisia kirjaimia (myöskään ä, ö tai å) eikä merkkiä |</span>
- <span data-aapsb-msg="errMatch">Salasanat eivät täsmää.</span>
- <span data-aapsb-msg="working">Luodaan avainta…</span>
- <span data-aapsb-msg="okNew">Key created. Lataa alla oleva varmuuskopio ja jatka sitten vaiheeseen 3.</span>
- <span data-aapsb-msg="gNoUrl">Liitä ensin Google-välilehden koko osoite.</span>
- <span data-aapsb-msg="gNoCode">Tässä osoitteessa ei ole Googlen vastausta. Kopioi virhettä näyttävän välilehden koko osoite, joka alkaa http://127.0.0.1:47913/</span>
- <span data-aapsb-msg="gDenied">Google-pääsyä ei sallittu. Napauta uudelleen ”Connect Google Drive” ja salli pääsy.</span>
- <span data-aapsb-msg="gOldUrl">Tämä osoite kuuluu aiempaan yritykseen. Napauta uudelleen ”Connect Google Drive” ja käytä uutta osoitetta.</span>
- <span data-aapsb-msg="gWorking">Kysytään Googlelta…</span>
- <span data-aapsb-msg="gFailed">Google ei hyväksynyt sitä ({error}). Vastaus on voimassa vain muutaman minuutin ja vain kerran: napauta uudelleen ”Connect Google Drive”.</span>
- <span data-aapsb-msg="gNoRefresh">Google ei lähettänyt pitkäaikaista pääsyä. Napauta uudelleen ”Connect Google Drive”.</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 is ready. Lisää se secretiksi alla.</span>
- <span data-aapsb-msg="gCopied">Koodi kopioitu: liitä se isoon ”Secret”-ruutuun ja napauta sitten ”Add secret”.</span>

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
