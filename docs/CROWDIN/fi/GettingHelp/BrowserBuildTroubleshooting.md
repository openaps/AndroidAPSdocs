(aaps-ci-troubleshooting)=

# Selainrakennuksen vianmääritys

```{note}
Tälle sivulle on koottu vianmääritysvinkkejä [selainrakennusta](../SettingUpAaps/BrowserBuild.md) varten.
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### Vaihe 1: repositorio

(aaps-builder-ts-repo-exists)=

#### ”my-aaps already exists in this account”

![Repositorio on jo olemassa](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

Sinulla on jo tämä repositorio, esimerkiksi aiemmasta yrityksestä. Sulje GitHub-välilehti, pidä sama nimi asetussivun vaiheessa 1 ja jatka. Jos teit sille jo vaiheet 2 ja 3, avaimesi on edelleen siinä: jatka [vaiheesta 4](#aaps-builder-step4). Jos se tehtiin asetussivun aiemmalla versiolla, päivitä sen työnkulku kerran kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan. Haluatko aloittaa alusta? Kirjoita toinen nimi, esimerkiksi `my-aaps-2`, ja käytä samaa keystorea vaiheessa 2.

(aaps-builder-ts-user-not-found)=

#### ”No GitHub user with this name”

![Ei GitHub-käyttäjää](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- **”No GitHub user with this name”** vaiheessa 1: kirjoita GitHub-käyttäjänimesi sellaisena kuin se näkyy GitHub-profiilissasi, älä sähköpostiosoitettasi.
- **Ei ”Build AAPS”- tai ”Run workflow” -painiketta, tai repositorio on tyhjä**: repositoriota ei luotu mallista. Poista se (**Settings** → sivun alaosa → **Delete this repository**) ja tee [vaihe 1](#aaps-builder-step1) uudelleen **Create my private repository** -painikkeella.

### Vaihe 3: secret

(aaps-builder-ts-404)=

#### ”Page not found” (404)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **”Page not found” (404), kun asetussivu avaa GitHubin**: kirjaudu sisään github.comiin samassa selaimessa (GitHub näyttää yksityisille repositorioille 404-virheen, jos et ole kirjautunut sisään). Jos olet kirjautunut sisään, asetussivun vaiheessa 1 annettu käyttäjänimi tai repositorion nimi ei vastaa repositoriotasi. Kirjoita nimet täsmälleen oikein.

### Vaihe 4: build-ajo

(aaps-builder-ts-workflow-not-found)=

#### ”This workflow does not exist”

![This workflow does not exist](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

Heti repositorion luomisen jälkeen GitHub ei ehkä ole vielä lukenut sen työnkulkutiedostoa: **Build AAPS** puuttuu **Actions**-välilehdeltä, eikä **Run workflow** -painiketta ole. Mikä tahansa pieni muutos tiedostoon saa GitHubin lukemaan sen:

1. Avaa repositoriossasi **Code**, sitten kansio `.github`, sitten `workflows` ja sitten tiedosto `build.yml`.
2. Napauta tiedoston oikeassa yläkulmassa olevaa **⋯**-valikkoa ja sitten **Edit file… In place** (tietokoneella napsauta kynää).

   ![Tiedostovalikko](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. Napauta tekstin aivan loppua ja lisää tyhjä rivi (Enter). Napauta yläreunassa **Commit changes…**.

   ![Editori](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. Napauta uudelleen **Commit changes**.

   ![Commit changes](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. Avaa **Actions**-välilehti uudelleen: **Build AAPS** on nyt työnkulkujen luettelossa (puhelimessa luettelo avautuu **All workflows** -kohdan vasemmalla puolella olevasta kuvakkeesta). Napauta sitä ja sitten **Run workflow**.

   ![Työnkulkujen luettelo](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### Build-ajo epäonnistui (punainen rasti)

1. Napauta asetussivulla **Open my builds** ja napauta build-ajoa, jossa on punainen rasti.

   ![Epäonnistunut build-ajo](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. Build-ajon sivulla näkyy **Failure** ja se, mikä osa epäonnistui: **AAPS / Check** (repositorio, secret, versio tai variantti: mitään ei rakennettu) tai **AAPS / Build AAPS**.

   ![Build-ajon sivu: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. Vieritä alas kohtaan **Annotations** pitäen sormea tekstin päällä, ei kaavion. Punaiset rivit selittävät ongelman: lue koko viesti napauttamalla **Show more** ja etsi se sitten alta.

   ![Annotations](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **”Secret KEYSTORE_SET is missing”**: tee asetussivun vaihe 3.
- **Build-ajo pysähtyy ilmoitukseen ”This repository is PUBLIC”**: avaa repositoriossasi **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private** ja rakenna sitten uudelleen.
- **”Version … does not exist”**: vain julkaistuja **AAPS**-versioita voi rakentaa, eli niitä, jotka ovat nightscout/AndroidAPS-repositorion [tags-sivulla](https://github.com/nightscout/AndroidAPS/tags), kuten `3.3.2.0`. Haaran nimi, kuten `dev`, ei toimi. Käytä arvoa `latest` tai kirjoita tagi täsmälleen luettelon mukaisesti.
- **”Variant … is not supported”**: työnkulkutiedostosi on vanhempi versio. Korvaa se kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan.
- **”The secret is too short”**, **”The secret is not a valid code”** tai **”The secret does not contain a keystore”**: secretiin liitettiin väärä teksti, usein itse sana `KEYSTORE_SET` tai vain osa koodista. Avaa repositoriossasi **Settings** → **Secrets and variables** → **Actions**, muokkaa secretiä `KEYSTORE_SET` ja liitä pitkä koodi uudelleen kohdasta **Copy secret** (tee ensin asetussivun vaihe 2 uudelleen, jos suljit sivun).
- **”Keystore, password or alias is wrong”**: tarkista keystoresi salasana ja alias ja tee sitten asetussivun vaiheet 2 ja 3 uudelleen.
- **”Google Drive access has expired or was revoked”**: tee [vaihe 6](#aaps-builder-google-drive) uudelleen ja päivitä `GDRIVE_OAUTH2`-secret.
- **”Process completed with exit code 1” ja punainen rivi, jossa on vain linkki osoitteeseen `services.gradle.org`**, alle minuutin kuluttua: build-ajo ei pystynyt lataamaan Gradlea, työkalua, jota se tarvitsee sovelluksen rakentamiseen. Gradlen verkkosivusto ei vastannut. Repositoriosi ja asetuksesi ovat kunnossa. Odota puoli tuntia ja [aja build sitten uudelleen](#aaps-ci-rerun).
- **Jokin muu virhe**: [lue build-loki](#aaps-ci-read-the-logs) ja [aja build sitten uudelleen](#aaps-ci-rerun). Jos se epäonnistuu uudelleen samalla tavalla, pyydä apua ja kerro epäonnistuneen vaiheen nimi ja virherivit. Älä koskaan jaa secretiesi sisältöä.

### Vaihe 5: sovellus

- **Ei Download-linkkiä, tai GitHub-sovellus avautui**: GitHub-sovelluksella ei voi ladata build-ajojen tiedostoja. Avaa build-ajo Chromessa [vaiheen 5](#aaps-builder-step5) ohjeiden mukaan. Jotta GitHub-linkit eivät avaudu sovelluksessa: Androidin **Asetukset** → **Sovellukset** → **GitHub** → **Avaa oletuksena** → kytke pois **Avaa tuetut linkit**.

## AAPS-CI:n vianmääritys

(aaps-ci-read-the-logs)=
### Ensin: selvitä, mikä meni vikaan

Kun build-ajo epäonnistuu, GitHub tallentaa lokin jokaisesta vaiheesta. Lokista näet, mikä vaihe epäonnistui ja miksi. Lue se ennen kuin kokeilet mitään muuta: virheilmoitus on se, mitä etsit tältä sivulta ja mitä auttajat kysyvät sinulta.

1. Avaa AndroidAPS:n GitHub-kopiossasi **Actions**. Epäonnistuneen build-ajon kohdalla on punainen rasti. Napauta sen nimeä.

   ![Epäonnistunut ajo Actions-luettelossa](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. Ajon yhteenvedossa näkyy **Failure** ja sen alla epäonnistunut työ (**Build AAPS**, punaisella rastilla).

   ![Ajon yhteenveto](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. Vieritä alas kohtaan **Annotations** ja napauta punaista **Build AAPS** -riviä.

   ![Annotations](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. Työ avautuu. Harmaalla valintamerkillä merkityt vaiheet onnistuivat. Punaisella rastilla merkitty vaihe on se, joka epäonnistui: GitHub avaa sen puolestasi. Sen jälkeiset vaiheet ohitettiin (harmaa ympyrä).

   ![Työn vaiheet](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. Lue rivit juuri ennen riviä `Error: Process completed with exit code 1.`: ne selittävät ongelman. Tässä esimerkissä vaihe **Retrieving Google Drive access token** epäonnistui virheillä `invalid_grant` ja `Token has been expired or revoked.`, katso [Googlen refresh token on vanhentunut](#aaps-ci-google-token-expired).

   ![Virhe lokissa](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
Pyydätkö apua? Kerro epäonnistuneen vaiheen nimi ja virherivit (yllä olevan kaltainen kuvakaappaus käy hyvin). Älä koskaan jaa secretiesi sisältöä.
```

(aaps-ci-update-secret)=
#### Päivitä secret

Monessa korjauksessa secretin arvo vaihdetaan. Siirry AndroidAPS-kopiossasi GitHubissa kohtaan **Settings** → **Secrets and variables** → **Actions** ja napauta secretin vieressä olevaa kynää.

![Secret-luettelo](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

Syötä tai liitä uusi arvo ja napauta **Update secret**. GitHub ei koskaan näytä vanhaa arvoa: kenttä on aina tyhjä.

![Update secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### Aja build uudelleen korjauksen jälkeen

Kun olet korjannut syyn, sinun ei tarvitse aloittaa alusta: avaa epäonnistunut ajo, napauta **...** (oikeassa yläkulmassa) ja sitten **Re-run failed jobs**.

![Re-run-valikko](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

Napauta **Re-run jobs**. Voit myös aloittaa uuden build-ajon tavalliseen tapaan kohdasta **Run workflow**.

![Re-run-ikkuna](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### aaps-ci-preparation-verkkosivu
  - Valmistelusivun näyttää tilapäinen paikallinen palvelin (esimerkiksi Simple Web Server tietokoneella), joka myös vastaanottaa Googlen refresh tokenin.
  - Jos näet alla olevan näytön, paikallinen palvelin on pysähtynyt tai siihen ei saada yhteyttä.
  - Sulje valmistelusivu, tarkista, että paikallinen palvelin on käynnissä, avaa sitten aaps-ci-preparation.html uudelleen samalla tavalla kuin vaiheessa 2 ja suorita loput vaiheet. Tätä tarvitaan erityisesti, kun Google-yhteys luodaan ensimmäisen kerran käyttöönoton aikana.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### Googlen refresh token on vanhentunut
  - Googlen OAuth2-refresh tokenit vanhenevat, jos niitä ei käytetä 6 kuukauteen, ja ne voivat muuttua kelvottomiksi myös muissa tilanteissa (esim. jos olet vaihtanut Google-tilisi salasanan tai perunut käyttöoikeuden käsin). Lisätietoja on [Googlen OAuth2-dokumentaatiossa](https://developers.google.com/identity/protocols/oauth2).
  - [Build-lokissa](#aaps-ci-read-the-logs) vaihe **Retrieving Google Drive access token** epäonnistuu virheillä `invalid_grant` ja `Token has been expired or revoked.`:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - Jos build-ajosi epäonnistuu vanhentuneen tai perutun Googlen refresh tokenin vuoksi, sinun on tehtävä [Google Drive Auth](#aaps-ci-google-drive-auth) -vaiheet uudelleen saadaksesi uuden `GDRIVE_OAUTH2`-tokenin, [päivitettävä secret](#aaps-ci-update-secret) GitHub-repositoriossasi ja sitten [ajettava build uudelleen](#aaps-ci-rerun).
  - Jos valtuutus epäonnistuu uudelleen tai Google ei enää kysy suostumustasi, poista ensin AAPS:n nykyinen käyttöoikeus Google-tililtäsi, katso [alla](#aaps-ci-google-remove-access).

(aaps-ci-google-remove-access)=
### Poista AAPS:n käyttöoikeus Google-tililtäsi ja aloita valtuutus alusta
  - Jos Google Driven valtuutus epäonnistuu toistuvasti tai haluat aloittaa puhtaalta pöydältä, poista ensin AAPS:lle aiemmin antamasi käyttöoikeus ja tee valtuutus sitten uudelleen.
  - Avaa puhelimessasi [https://myaccount.google.com](https://myaccount.google.com), napauta **Security**, vieritä alas kohtaan **Your connections to third-party apps & services** ja avaa linkitettyjen sovellusten luettelo. Voit myös siirtyä suoraan osoitteeseen [https://myaccount.google.com/connections](https://myaccount.google.com/connections).
  - Napauta luettelossa **AAPS**.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - Sivulla näkyy AAPS:lle antamasi käyttöoikeus (sovelluksen kanssa käytettävät Google Drive -tiedostot). Poista yhteys napauttamalla **Delete all** tai tarkista se ensin napauttamalla **See details**.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - Napauta tietosivulla **Remove all access**.

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - Napauta **Vahvista**.

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Google vahvistaa, että AAPS:llä ei enää ole käyttöoikeutta. AAPS ei enää näy linkitettyjen sovellusten luettelossa.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - Aloita nyt valtuutus puhtaasti alusta: sulje **sekä** valmistelusivu että tiedostonhallintasovellus, avaa aaps-ci-preparation.html uudelleen tiedostonhallinnasta ja tee [Google Drive Auth](#aaps-ci-google-drive-auth) -vaiheet uudelleen. Google pyytää sinua antamaan käyttöoikeuden uudelleen, ja sivu antaa uuden `GDRIVE_OAUTH2`-tokenin.
  - [Päivitä `GDRIVE_OAUTH2`-secret](#aaps-ci-update-secret) GitHub-repositoriossasi uudella tokenilla ja [aja build sitten uudelleen](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### Poista käytöstä ohjelmistot, jotka voivat häiritä OAuth-vahvistusta
  - Poista puhelimesta käytöstä kaikki VPN- ja tietoturvasovellukset (palomuuri, haittaohjelmien torjunta, ...) ennen kuin yrität hankkia OAuth-avaimen.

(aaps-ci-actions-permission)=
### Tarkista GitHub Actionsin lupa-asetukset
  - Varmista, että GitHub Actionsin käytännöt on asetettu tilaan ”Allow all actions and reusable workflows” (Settings → Actions → General). Jos muutat sitä, paina asetusten alla olevaa **Save**-painiketta.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### Tarkista GitHubin työnkulkujen lupa-asetukset
  - Jos build-ajo epäonnistuu heti alla olevan kaltaisella ”Invalid workflow file” -virheellä, repositoriosi työnkulkujen oletusluvat ovat liian rajoittavat:

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - Varmista, että Workflow permissions on asetettu tilaan ”Read and write permissions” (Settings → Actions → General → Workflow permissions), tallenna ja aja build-työnkulku sitten uudelleen.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### Build-ajo epäonnistuu keystoren salasanan tarkistuksessa
  - [Build-lokissa](#aaps-ci-read-the-logs) vaihe **Validating keystore, alias and password** epäonnistuu virheellä `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect`, jonka jälkeen tulee `Keystore was tampered with, or password was incorrect`. Build-ajo pysähtyy siihen: keystore ja salasanat tarkistetaan ennen kuin AAPS rakennetaan.

  ![Väärä keystoren salasana build-lokissa](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - Build-työnkulku säilyttää salasanojesi jokaisen merkin muuttumattomana. Syötä `KEYSTORE_PASSWORD` ja `KEY_PASSWORD` täsmälleen sellaisinaan lisäämättä kenoviivaa tai muuta escape-merkkiä. Jos lisäsit kenoviivoja, [päivitä secretit](#aaps-ci-update-secret) niin, että salasana on täsmälleen sellaisenaan. Alla oleva esimerkki on väärin: salasana on `Example2026`, ja kenoviiva on lisätty.

  ![Salasana, johon on lisätty kenoviiva](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - Jos build-ajo epäonnistuu edelleen APK:n allekirjoituksessa, vaikka salasanasi on oikein, ja salasanassa on `$`, gravis (backtick), `"` tai `\`, forkkisi työnkulkutiedosto on syyskuuta 2026 vanhempi ja tulkitsee yhä nämä merkit. [Synkronoi forkkisi](#Update-to-new-version-update-your-repo) uusimpaan dev-versioon ja aja build-työnkulku sitten uudelleen.
  - Pystyviiva `|` on erikoistapaus. [Vaihtoehdon 1](#aaps-ci-option1) valmistelusivu yhdistää keystoren, salasanat ja aliaksen yhdeksi `KEYSTORE_SET`-secretiksi, jossa osat erotetaan merkillä `|`, ja työnkulku jakaa sen osiin tämän merkin kohdalta. Valmistelusivun luomassa salasanassa on vain kirjaimia ja numeroita, joten näin ei voi käydä vaihtoehdossa 1. Näin voi käydä vain, jos kokosit `KEYSTORE_SET`-secretin itse salasanasta, jossa on merkki `|`. Poista siinä tapauksessa `KEYSTORE_SET` ja syötä sen sijaan [vaihtoehdon 2](#aaps-ci-option2) erilliset secretit.
