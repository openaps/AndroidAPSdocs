(aaps-builder)=

# Selainrakennus AAPS Builderilla

```{note}
Tämä on suositeltu tapa rakentaa AAPS **Android-puhelimella**. Se toimii myös millä tahansa tietokoneen selaimella. Muut tavat rakentaa tietokoneella tai iPhonella löydät [Selainrakennus](BrowserBuild.md)-yleiskatsauksesta.
```

```{contents} In this page
:backlinks: entry
:depth: 2
```

**AAPS Builder** rakentaa AAPS-sovelluksen puolestasi GitHubissa, joka on maksuton koodin säilytykseen tarkoitettu verkkosivusto. Puhelimeesi ei tarvitse asentaa mitään, eikä valmistelutiedostoa tarvitse avata.

Asetussivu opastaa sinut läpi. Ensimmäisellä kerralla se vie noin 10 minuuttia:

1. Luo GitHub-tilillesi oma **yksityinen kopio** AAPS Builderista: asetussivu avaa GitHubin valmiiksi täytettynä, sinä vain vahvistat. Build-työnkulku, eli tiedosto, joka kertoo GitHubille, miten AAPS rakennetaan, on siinä jo valmiina.
2. Luo tai lataa **allekirjoitusavaimesi** (keystore).
3. Anna avain repositoriollesi GitHub-**secretinä**.
4. **Rakenna** sovellus. Yksi build-ajo kestää 15–30 minuuttia.
5. **Lataa ja asenna** sovellus puhelimeesi.

AndroidAPS:ää **ei** tarvitse forkata: AAPS:n lähdekoodi ladataan jokaisessa build-ajossa virallisesta AndroidAPS-repositoriosta. Et **myöskään** tarvitse Google Drivea: lataat sovelluksen suoraan GitHubista.

```{admonition} Where the code comes from
:class: note

Build-työnkulkua ylläpitävät AAPS-kehittäjät [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder)-repositoriossa, ja sinun repositoriosi on sen kopio. Kopiosi [työnkulku](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml) on lyhyt: se suorittaa siinä repositoriossa säilytettävät [build-vaiheet](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/aaps-builder.yml), joten parannukset tulevat sinulle ilman muutoksia repositorioosi. Voit lukea molemmat tiedostot. Build-ajon aikana työnkulku lataa vain AAPS:n virallisen lähdekoodin ja GitHubin omat rakennustyökalut. Keystoresi ei koskaan poistu selaimestasi ja yksityisestä repositoriostasi.
```

(aaps-builder-before-you-start)=

## Ennen kuin aloitat

Tarvitset:

- **GitHub-tilin** (maksuton). Jos sinulla ei ole tiliä, luo se ensin osoitteessa [github.com](https://github.com/signup).
- **Verkkoselaimen**: Chrome puhelimessasi tai mikä tahansa selain tietokoneella. Kirjaudu github.com-sivustolle tällä selaimella ennen kuin aloitat.
- **Onko puhelimessasi GitHub-sovellus?** Voit pitää sen. Silloin jotkin asetussivun painikkeet avaavat sovelluksen Chromen sijaan. Rakentaminen toimii sovelluksessa, mutta sovelluksella **ei voi ladata** valmista AAPS:ää: [vaihe 5](#aaps-builder-step5) näyttää, miten vaihdat lataamista varten Chromeen.
- **Nykyisen keystoresi** (`.jks`-tiedosto), sen salasanan ja aliaksen, jos olet rakentanut AAPS:n aiemmin ja haluat päivittää sen asentamatta uudelleen.

```{warning}
**Build-repositoriosi on pysyttävä yksityisenä.** Kaikki, mitä build-ajo tuottaa, näkyy jokaiselle, joka näkee repositorion. Asetussivu luo sinulle yksityisen repositorion. Älä koskaan muuta sitä julkiseksi, äläkä **forkkaa** AAPS Builderia sen sijaan: fork on aina julkinen.

Yksityinen repositorio saa kuukaudessa 2000 maksutonta GitHub Actions -minuuttia, mikä riittää useaan build-ajoon.
```

```{warning}
**Uusi avain vai nykyinen avain: tämä ratkaisee, voitko päivittää AAPS:n.**

- **Puhelimessasi on jo AAPS, joka on rakennettu keystorella, joka sinulla on yhä tallessa**: valitse asetussivulla **I already have a keystore** (minulla on jo keystore) ja lähetä se. Seuraava build-ajosi päivittää AAPS:n paikallaan. Rakensitko AAPS:n aiemmalla selainrakennuksella (omalla forkillasi)? Keystoresi on forkissasi: [hae siitä ensin kopio](#aaps-builder-from-fork).
- **Rakennat AAPS:n ensimmäistä kertaa, tai olet kadottanut keystoresi tai sen salasanan**: valitse **Create a new key** (luo uusi avain). Uudella avaimella allekirjoitettu sovellus **ei voi päivittää** toisella avaimella allekirjoitettua AAPS:ää. Sinun on vietävä asetuksesi, kopioitava tiedosto pois puhelimestasi, poistettava vanha AAPS, asennettava uusi ja tuotava sitten asetuksesi: katso [AAPS:n uudelleenasennus (uusi keystore)](#reinstall-aaps).

Käytä sen jälkeen aina samaa avainta. Kun luot uuden avaimen, lataa sivun tarjoama varmuuskopio ja säilytä se salasanansa ja aliaksensa (`key0`) kanssa turvallisessa paikassa puhelimesi ulkopuolella.
```

(aaps-builder-from-fork)=

## Siirtyminen aiemmasta selainrakennuksesta (fork)

Ohita tämä osio, jos et ole koskaan rakentanut AAPS:ää aiemmalla selainrakennustavalla (oma kopiosi eli fork AndroidAPS:stä GitHubissa, valmistelutiedosto ja Google Drive).

Keystoresi on tallennettu forkkiisi secreteinä. GitHub ei koskaan näytä secretiä uudelleen, joten et voi kopioida sitä uuteen repositorioosi. Hae ensin kopio keystorestasi ja käytä sitä sitten [vaiheessa 2](#aaps-builder-step2) valinnalla **I already have a keystore**.

```{warning}
Älä valitse **Create a new key**. Uudella avaimella rakennettu AAPS ei voi päivittää puhelimessasi olevaa AAPS:ää.
```

Kumpi tilanne on sinun?

- **Käytit vaihtoehtoa 2** (latasit oman keystoresi Android Studiosta), ja sinulla on yhä `.jks`-tiedosto, sen salasanat ja sen alias: sinun ei tarvitse tehdä tässä mitään. Käytä tätä tiedostoa vaiheessa 2.
- **Käytit vaihtoehtoa 1** (valmistelutiedosto loi avaimesi), tai sinulla ei enää ole keystore-tiedostoasi: vie se forkistasi alla kuvatulla tavalla.

Keystoren vieminen forkista:

1. Avaa forkissasi **Settings** → **Secrets and variables** → **Actions** ja lisää secret nimeltä `ZIP_PASSWORD`. Valitse salasana, jossa on vain englannin aakkosten kirjaimia (ei ä, ö tai å) ja numeroita. Se suojaa tiedoston, jonka olet luomassa.
2. Avaa forkisi **Actions**-välilehti, napauta **CI Keystore Export** ja sitten **Run workflow**. Lisätietoja: [Keystoren vieminen](#ci-keystore-export).
3. Kun ajossa on vihreä valintamerkki, avaa Google Drivesi: tiedosto `keystore.zip` on kansiossa **AAPS** → **KeyStore**. Jos ajo epäonnistuu Google Drive -vaiheessa, forkisi pääsy Google Driveen on vanhentunut: katso [Google refresh token expired](#aaps-ci-google-token-expired).
4. Lataa `keystore.zip` ja avaa se `ZIP_PASSWORD`-salasanallasi: tietokoneella tai puhelimessa tiedostonhallintasovelluksella, joka osaa avata salasanalla suojattuja ZIP-tiedostoja. Se sisältää:
   - `keystore.jks`: keystoresi,
   - `keyStoreInfo.txt`: `KEYSTORE_PASSWORD`, `KEY_PASSWORD` ja `ALIAS` (yleensä `key0`).
5. Kopioi `keystore.jks` puhelimeesi (tai Google Driveen, jotta voit valita sen sieltä).

Asetussivun [vaiheessa 2](#aaps-builder-step2):

1. Napauta **I already have a keystore**.
2. Valitse kohdassa **Keystore file** `keystore.jks`.
3. Kirjoita kohtaan **Keystore password** `keyStoreInfo.txt`-tiedoston `KEYSTORE_PASSWORD`.
4. Valitse tai kirjoita kohtaan **Key alias** `keyStoreInfo.txt`-tiedoston `ALIAS`.
5. Jos `KEY_PASSWORD` on eri kuin `KEYSTORE_PASSWORD`, poista valinta kohdasta **Key password is the same as the keystore password** ja kirjoita `KEY_PASSWORD`.

Säilytä `keystore.zip` ja sen `ZIP_PASSWORD` turvallisessa paikassa puhelimesi ulkopuolella: se on avaimesi varmuuskopio.

Jos haluat tallentaa myös AAPS Builderin build-ajojen tulokset Google Driveen, tee [vaihe 6](#aaps-builder-google-drive): asetussivu hakee sinulle uuden `GDRIVE_OAUTH2`-arvon. Voit pitää forkisi, kunnes AAPS Builderilla rakennettu AAPS on asennettu puhelimeesi.

## Avaa asetussivu

**→ [Avaa AAPS Builderin asetussivu](#aaps-builder-setup)**

Asetussivu on osa tätä dokumentaatiota, ja se on omalla kielelläsi. Pidä tämä sivu auki myös toisessa välilehdessä: alla olevat osiot selittävät asetussivun jokaisen vaiheen tarkemmin kuvakaappausten kanssa.

Asetussivu avaa jokaisen GitHub-sivun uuteen Chrome-välilehteen. Palataksesi asetussivulle napauta Chromen osoiterivin vieressä olevaa välilehtipainiketta (neliö, jossa on numero) ja valitse AAPS Builderin asetussivu.

![Välilehtien vaihto](../images/Building-the-App/CI/AapsBuilder36_TabSwitcher.png)

Asetussivu toimii kokonaan selaimessasi: avaintasi ja salasanojasi ei lähetetä mihinkään, paitsi siihen GitHub-secretiin, johon liität ne itse. Vain GitHub-käyttäjänimesi lähetetään GitHubiin, jotta voidaan tarkistaa, että se on olemassa. Se muistaa GitHub-käyttäjänimesi ja repositoriosi nimen, joten voit palata sille milloin tahansa avataksesi uudelleen secrets-sivusi tai build-ajosi.

![AAPS Builderin asetussivu](../images/Building-the-App/CI/AapsBuilder30_Step1.png)

(aaps-builder-step1)=

## Vaihe 1 – Luo yksityinen build-repositorio

Tämä vaihe luo GitHub-tilillesi oman yksityisen kopion AAPS Builderista, ja build-työnkulku on siinä valmiina. Vain sinä näet sen ja sen rakentamat sovellukset.

1. Varmista, että olet kirjautunut github.com-sivustolle tällä selaimella.

2. Kirjoita kohtaan **Your GitHub username** GitHub-käyttäjänimesi, älä sähköpostiosoitettasi. Sivu tarkistaa sen GitHubista: **✓ GitHub user found** tarkoittaa, että se on oikein.

3. Pidä kohdassa **Name of your repository** ehdotettu nimi `my-aaps`. Jos olet jo luonut repositoriosi toisella nimellä, kirjoita täsmälleen se nimi.

   ```{note}
   **Onko sinulla jo AAPS Builder -repositorio** (tehty asetussivun aiemmalla versiolla)? Älä luo uutta: kirjoita sen tarkka nimi, ohita **Create my private repository** ja päivitä sen työnkulku kerran kohdan [AAPS:n päivittäminen](#aaps-builder-updates) ohjeiden mukaan. Secretisi pysyvät ennallaan. Jos haluat silti uuden repositorion, valitse nimi, jota sinulla ei vielä ole, esimerkiksi `my-aaps-2`, ja käytä samaa keystorea vaiheessa 2.

   Älä kirjoita AndroidAPS-forkisi nimeä: fork on julkinen, ja se rakentaa jo omalla **AAPS CI** -työnkulullaan.
   ```

   ![Asetussivun vaihe 1 täytettynä](../images/Building-the-App/CI/AapsBuilder31_Step1Filled.png)

4. Tarkista rivi **Your repository:** siinä näkyy `github.com/<your username>/my-aaps`. Asetussivu muistaa nimen edelliseltä käyntikerraltasi: tarkista se joka kerta ennen kuin käytät sen painikkeita.

5. Napauta **Create my private repository**.

   ![Repositoriorivi ja Create my private repository -painike](../images/Building-the-App/CI/AapsBuilder33_Step1Button.png)

6. GitHub avaa uudessa välilehdessä sivun **Create a new repository**. Kaikki on jo täytetty: kohdassa **Start with a template** on malli `nightscout/aaps-builder` ja **Include all branches** pois päältä, ja kohdassa **General** tilisi on **Owner** ja nimenä on valitsemasi nimi.

   ![GitHubin Create a new repository -sivu](../images/Building-the-App/CI/AapsBuilder32_GitHubNewRepo.png)

   Älä muuta mitään.

7. Vieritä alas: kohdassa **Configuration** asetus **Choose visibility** on jo **Private**. Napauta vihreää **Create repository** -painiketta.

   ![Visibility Private ja Create repository -painike](../images/Building-the-App/CI/AapsBuilder34_GitHubCreate.png)

   GitHub näyttää uuden repositoriosi: siinä on kansio `.github` (jossa on build-työnkulku) ja tiedosto `README.md`. **Palaa asetussivun välilehdelle** vaihetta 2 varten: napauta Chromen osoiterivin vieressä olevaa välilehtipainiketta ja valitse asetussivu.

   ![Uusi repositorio](../images/Building-the-App/CI/AapsBuilder35_RepoCreated.png)

```{warning}
**Onko uusi repositoriosi tyhjä** ilman tiedostoja? Sitä ei luotu mallista, eikä sillä voi rakentaa. Poista se (**Settings** → sivun alaosa → **Delete this repository**) ja napauta sitten asetussivulla uudelleen **Create my private repository**.
```

```{tip}
Ilmoittaako GitHub **my-aaps already exists in this account**? Sinulla on jo repositoriosi: sulje GitHub-välilehti ja jatka asetussivulla. Jos avaimesi on jo siinä, jatka [vaiheesta 4](#aaps-builder-step4). Katso [vianmääritys](#aaps-builder-ts-repo-exists).
```

(aaps-builder-step2)=

## Vaihe 2 – Allekirjoitusavaimesi

Sovellus on allekirjoitettava omalla avaimellasi. Valitse toinen kahdesta välilehdestä. Lue ensin [varoitus uudesta tai nykyisestä avaimesta](#aaps-builder-before-you-start).

![Asetussivun vaihe 2: kaksi avainvaihtoehtoa](../images/Building-the-App/CI/AapsBuilder40_Step3.png)

### I already have a keystore

1. Napauta **I already have a keystore**.
2. Valitse kohdassa **Keystore file** `.jks`-tiedostosi (tai `.keystore`, `.p12`, `.pfx`). Jos käytät puhelinta, kopioi tiedosto ensin puhelimeesi tai Google Driveen.
3. Kirjoita kohtaan **Keystore password** keystoren salasana.
4. Valitse kohdassa **Key alias** aliaksesi luettelosta tai kirjoita se, jos luetteloa ei ole. Android Studiolla tehdyissä keystoreissa se on yleensä `key0`.
5. Jos avaimesi salasana on eri kuin keystoren salasana, poista valinta kohdasta **Key password is the same as the keystore password** ja kirjoita avaimen salasana.
6. Napauta **Check and continue**.

Sivu tarkistaa salasanan ja aliaksen laitteellasi. **Keystore OK! Continue with step 3.** tarkoittaa, että kaikki on kunnossa. Jos sivu ilmoittaa, että salasana tarkistetaan build-ajon yhteydessä, jatka silti: build-ajo kertoo, jos jokin on vialla.

### Create a new key

1. Napauta **Create a new key**.

2. Valitse salasana ja kirjoita se kahdesti. Säännöt: vähintään 8 merkkiä, vain kirjaimet a–z ja A–Z, numerot 0–9 ja symbolit, kuten `! ? #`. Ei välilyöntejä, ei aksentillisia kirjaimia (myöskään ä, ö tai å) eikä merkkiä `|`.

3. Napauta **Create key**. Kestää muutaman sekunnin, ennen kuin **Key created** tulee näkyviin.

   ![Uuden avaimen lomake, salasana kirjoitettuna kahdesti](../images/Building-the-App/CI/AapsBuilder41_NewKey.png)

4. Napauta **Download backup (aaps-keystore.jks)**. Jos Chrome kysyy **Download file again?** (ladataanko tiedosto uudelleen?), puhelimessasi on jo vanhempi samanniminen varmuuskopio: napauta **Download again** (lataa uudelleen). Chrome tallentaa silloin uuden avaimen nimellä `aaps-keystore (1).jks`: se on tähän avaimeen kuuluva tiedosto. Säilytä se äläkä sekoita sitä vanhempaan.

   Säilytä nämä kolme yhdessä turvallisessa paikassa puhelimesi ulkopuolella (esimerkiksi omassa pilvitallennuksessasi):

   - tiedosto `aaps-keystore.jks`,
   - salasanasi,
   - avaimen alias: **`key0`**.

   Tarvitset kaikki kolme, jos joskus rakennat AAPS:n muulla tavalla, esimerkiksi Android Studiolla. Aiemmalla asetussivun versiolla luoduilla avaimilla on alias `aaps`.

   ![Avain luotu ja varmuuskopioruutu](../images/Building-the-App/CI/AapsBuilder42_KeyCreated.png)

(aaps-builder-step3)=

## Vaihe 3 – Anna avain repositoriollesi

Vaihe 3 avautuu, kun vaihe 2 on tehty. Avaimesi, sen salasanat ja sen alias pakataan yhdeksi arvoksi, `KEYSTORE_SET`-secretiksi.

1. Napauta **Open the secrets page**.

![Asetussivun vaihe 3](../images/Building-the-App/CI/AapsBuilder43_Step4.png)

2. GitHub avaa repositoriosi **New secret** -sivun. Puhelimessa se on asetusvalikon alapuolella: vieritä alas.

![GitHubin New secret -lomake](../images/Building-the-App/CI/AapsBuilder11_NewSecret.png)

3. Vaihda asetussivun välilehdelle ja napauta **Copy name**. Vaihda takaisin GitHub-välilehdelle ja liitä se pieneen **Name**-kenttään. Nimi on `KEYSTORE_SET`.

4. Vaihda asetussivun välilehdelle ja napauta **Copy secret**. Vaihda takaisin GitHub-välilehdelle ja liitä se isoon **Secret**-ruutuun (puhelimessa paina pitkään). Secret on hyvin pitkä koodi, tuhansia merkkejä: asetussivu näyttää sen ensimmäiset merkit painikkeen vieressä. Älä liitä sinne sanaa `KEYSTORE_SET`.

5. Napauta **Add secret**. `KEYSTORE_SET` näkyy nyt kohdassa **Repository secrets**.

![Repository secrets -luettelo, jossa näkyy KEYSTORE_SET](../images/Building-the-App/CI/AapsBuilder13_SecretList.png)

Tämä tarvitsee tehdä vain kerran.

```{tip}
Näyttääkö GitHub **Page not found** (404)? Tarkista ensin, että olet kirjautunut github.com-sivustolle tällä selaimella: GitHub näyttää yksityisille repositorioille 404, kun et ole kirjautunut. Muuten vaiheen 1 käyttäjänimi tai repositorion nimi ei vastaa repositoriotasi. Tarkista nimi github.com-sivustolla, korjaa se vaiheessa 1 ja napauta painiketta uudelleen.
```

(aaps-builder-step4)=

## Vaihe 4 – Rakenna sovellus

1. Napauta asetussivulla **Open the build page**. GitHub avaa repositoriosi **Build AAPS** -sivun.

   ![GitHubin Build AAPS -sivu ja Run workflow -painike](../images/Building-the-App/CI/AapsBuilder15_BuildPage.png)

   Jos sen sijaan avautuu **GitHub-sovellus**: napauta **RUN WORKFLOW**, tarkista versio ja variantti ja napauta uudelleen **RUN WORKFLOW**. Sovellus saattaa silti näyttää **Nothing to see here**: päivitä luettelo vetämällä sitä alas, niin näet build-ajosi. Jatka sitten alla olevasta vaiheesta 4.

2. Jos GitHub pyytää, ota työnkulut käyttöön napauttamalla vihreää painiketta.

   Työnkulkuluettelossa on kaksi kohtaa: käytä kohtaa **Build AAPS**. Ohita **AAPS Builder**: se sisältää build-vaiheet, eikä siinä ole **Run workflow** -painiketta.

3. Napauta **Run workflow**. Pieni lomake avautuu:
   - **Version**: pidä `latest`, jos haluat rakentaa uusimman AAPS-julkaisun, tai kirjoita julkaisun versionumero, kuten `4.0.0`.
   - **Variant**: pidä `fullRelease` tavallista käyttöä varten pumpun kanssa. Muut variantit selitetään kohdassa [build-variantit](#browserbuild-variant). `aapsclient3Release` rakentaa **AAPSClient3**-sovelluksen, joka on saatavilla **AAPS**-versiosta 4.0 alkaen (katso [Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista](#remotecontrol-aapsclient-versions)).
   - Napauta vihreää **Run workflow** -painiketta.

   ![Run workflow -lomake, jossa latest ja fullRelease](../images/Building-the-App/CI/AapsBuilder16_RunWorkflow.png)

4. Build-ajo alkaa ja näyttää tilan **In progress**. Siinä on kaksi osaa: ensin **AAPS / Check**, sitten **AAPS / Build AAPS**.

   ![Build-ajo käynnissä](../images/Building-the-App/CI/AapsBuilder45_BuildRunning.png)

5. Odota 15–30 minuuttia. Vihreä valintamerkki tarkoittaa, että build-ajo on valmis. Punainen risti tarkoittaa, että se epäonnistui: avaa build-ajo ja lue viesti, katso sitten [vianmääritys](#aaps-builder-troubleshooting).

   ![Valmis build-ajo vihreällä valintamerkillä](../images/Building-the-App/CI/AapsBuilder22_BuildDone.png)

   ```{tip}
   **Sähköposti, kun build-ajo on valmis:** GitHub lähettää sinulle sähköpostia vain, kun build-ajo epäonnistuu. Saadaksesi sähköpostin myös onnistumisesta: avaa github.com-sivustolla profiilikuvasi → **Settings** → **Notifications** → **System** → **Actions** ja poista valinta kohdasta **Only notify for failed workflows**.
   ```

Jos **Build AAPS**- tai **Run workflow** -painiketta ei ole:

- Avaa repositoriosi ja tarkista, että siinä on kansio `.github`, jossa on tiedosto `workflows/build.yml`. Jos repositorio on tyhjä, sitä ei luotu mallista: poista se (**Settings** → sivun alaosa → **Delete this repository**) ja tee [vaihe 1](#aaps-builder-step1) uudelleen painikkeella.
- Tiedosto on olemassa, mutta GitHub näyttää **This workflow does not exist**: katso [vianmääritys](#aaps-builder-ts-workflow-not-found).
- Avaa **Actions**-välilehti. Jos siinä lukee, että työnkulut on poistettu käytöstä, ota ne käyttöön napauttamalla vihreää painiketta ja napauta sitten luettelosta **Build AAPS**.

(aaps-builder-step5)=

## Vaihe 5 – Asenna sovellus puhelimeesi

```{warning}
**Ennen jokaista päivitystä** [vie asetuksesi](#ExportImportSettings-Automating-Settings-Export) AAPS:ssä ja kopioi tiedosto **pois puhelimesta** (Google Drive, Dropbox…). Säilytä siellä myös useita vanhempia vientitiedostoja ja APK-tiedostoja, jotta voit aina palata takaisin.
```

1. Avaa asetussivu puhelimellasi **Chromessa**. Kirjaudu github.com-sivustolle, jos sitä pyydetään.
2. Napauta **Open my builds** ja sitten uusinta build-ajoa, jossa on vihreä valintamerkki.

   ```{admonition} The GitHub app opened instead of Chrome?
   :class: note

   GitHub-sovelluksella ei voi ladata build-ajojen tuloksia. Avaa sovelluksessa uusin build-ajo ja napauta sitten **Artifacts ↗**, tai napauta ylhäällä jakokuvaketta ja valitse **Chrome** (tai **Copy link**, ja liitä linkki Chromen osoiteriville). Build-ajo avautuu Chromessa: jatka siellä seuraavasta vaiheesta.

   Jos et halua GitHub-linkkien avautuvan sovelluksessa: Androidin **Asetukset** → **Sovellukset** → **GitHub** → **Avaa oletuksena** → poista käytöstä **Avaa tuetut linkit**.
   ```

   ![Valmis build-ajo: tila Success ja 2 artifactia](../images/Building-the-App/CI/AapsBuilder50_RunSummary.png)

3. Vieritä alas build-ajon yhteenvetoon ja napauta linkkiä **Download AAPS**.

   ![Build-ajon yhteenveto ja Download AAPS -linkki](../images/Building-the-App/CI/AapsBuilder51_DownloadLink.png)

   ```{tip}
   Vieritä sormella tekstin kohdalla, älä build-vaiheiden kaavion kohdalla: muuten kaavio liikkuu sivun sijaan.
   ```

   Voit myös vierittää alemmas kohtaan **Artifacts** ja napauttaa latauskuvaketta tiedoston `aaps-….apk` vieressä.

   ![Artifacts, joissa puhelin- ja kellosovellus](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

4. Kun lataus on valmis, avaa Chromen valikko **⋮** → **Downloads** (Lataukset), napauta `aaps-….apk` ja valitse **Install** (Asenna). Jos sitä kysytään, salli sovellusten asentaminen tästä lähteestä.

   ![Chromen Downloads, jossa AAPS:n APK](../images/Building-the-App/CI/AapsBuilder29_Downloads.png)

`aaps-wear-….apk` on älykellosovellus. Ohita se, jos et käytä älykelloa.

Sovellus säilyy build-sivulla **14 päivää**. Se ei näy repositoriosi kohdassa **Code**. Kopioi se turvalliseen paikkaan puhelimesi ulkopuolelle yhdessä asetusten vientitiedostojen kanssa.

Lisää tapoja asentaa sovellus: katso [AAPS:n siirtäminen ja asentaminen](TransferringAndInstallingAaps.md).

```{note}
Syyskuusta 2026 alkaen Googlen [Android-kehittäjien vahvistus](#android-developer-verification) voi maastasi riippuen estää APK:n asentamisen tiedostoa napauttamalla. Maksuttomat kiertotavat selitetään sillä sivulla.
```

(aaps-builder-google-drive)=

## Vaihe 6 (valinnainen) – Tallenna sovellus myös Google Driveen

Voit myös tallentaa jokaisen build-ajon tuloksen Google Driveesi kansioon `AAPS/<version>`. Tämä on valinnaista: sovellus on aina saatavilla build-sivulla.

Siihen tarvitaan yksi secret lisää, `GDRIVE_OAUTH2`. Asetussivun vaihe 6 hakee sen sinulle Googlelta, puhelimella tai tietokoneella. **AAPS** voi silloin nähdä ja muuttaa vain Google Driveesi itse luomiaan tiedostoja, ei mitään muuta.

1. Napauta asetussivulla **Connect Google Drive**. Google avautuu uuteen välilehteen.

2. Valitse Google-tilisi ja salli pääsy. Jos Google ilmoittaa, ettei sovellusta ole vahvistettu, napauta **Advanced** ja sitten **Go to …**.

   ![Choose an account](../images/Building-the-App/CI/AapsBuilder61_GoogleChoose.png)

   ![Continue](../images/Building-the-App/CI/AapsBuilder63_GoogleContinue.png)

3. Uusi välilehti näyttää sitten virheen, kuten **This site can't be reached** tai **127.0.0.1 refused to connect** (tai vastaava viesti selaimesi kielellä). **Tämä on odotettua:** Googlen vastaus on kyseisen välilehden osoitteessa. Napauta osoiteriviä ja sitten osoitteen vieressä olevaa kopiointikuvaketta (tietokoneella: valitse koko osoite ja kopioi se). Se alkaa `http://127.0.0.1:47913/`.

   ![This site can't be reached](../images/Building-the-App/CI/AapsBuilder64_GoogleAnswer.png)

   ![Kopiointikuvake](../images/Building-the-App/CI/AapsBuilder65_CopyAddress.png)

4. Palaa asetussivun välilehdelle muutaman minuutin kuluessa: Googlen vastaus on voimassa vain lyhyen aikaa ja vain kerran. Liitä osoite kenttään **Paste the copied address here** ja napauta **Get GDRIVE_OAUTH2**. Sivulla näkyy **GDRIVE_OAUTH2 is ready**.

   ![Osoite liitetty](../images/Building-the-App/CI/AapsBuilder67_Pasted.png)

   ![GDRIVE_OAUTH2 is ready](../images/Building-the-App/CI/AapsBuilder68_Ready.png)

5. Napauta **Open the secrets page**. Napauta **Copy name** ja liitä se pieneen **Name**-kenttään (nimi on `GDRIVE_OAUTH2`). Napauta **Copy secret**, liitä se isoon **Secret**-ruutuun ja napauta **Add secret**.

   ![Lisää secret](../images/Building-the-App/CI/AapsBuilder69_AddSecret.png)

Seuraavasta build-ajosta alkaen APK-tiedostot tallennetaan myös Google Driveen.

Onko sinulla jo `GDRIVE_OAUTH2`-arvo muiden selainrakennustapojen valmistelutiedostosta? Sekin toimii: lisää se `GDRIVE_OAUTH2`-secretiksi.

Google lopettaa pääsyn, jos et rakenna 6 kuukauteen tai jos vaihdat Google-salasanasi. Build-ajo kertoo silloin siitä: tee nämä vaiheet uudelleen. Katso [Google refresh token expired](#aaps-ci-google-token-expired).

(aaps-builder-updates)=

## AAPS:n päivittäminen

Repositoriosi ei koskaan rakenna mitään itsestään: sinä päätät, milloin rakennetaan, mikä versio ja mikä variantti. Kun uusi AAPS-versio julkaistaan:

1. [Varmuuskopioi asetuksesi](#aaps-builder-step5) vaiheen 5 ohjeiden mukaan.
2. Rakenna uusi versio kuten [vaiheessa 4](#aaps-builder-step4). Pidä `latest` tai kirjoita julkaisun versionumero.
3. Lataa ja asenna se kuten [vaiheessa 5](#aaps-builder-step5).

**Build-vaiheiden päivitykset** tulevat sinulle itsestään: jokaisessa build-ajossa repositoriosi suorittaa AAPS-kehittäjien nightscout/aaps-builder-repositoriossa julkaisemat build-vaiheet. Repositoriossasi ei muutu mitään, eikä automaattista build-ajoa ole.

**Työnkulkutiedostosi päivitykset** ovat harvinaisia: vain silloin, kun **Run workflow** -lomake muuttuu, esimerkiksi uuden build-variantin vuoksi, tai kerran, jos repositoriosi on tehty asetussivun aiemmalla versiolla (tyhjä repositorio, jossa on lyhyt työnkulkutiedosto) tai vanhasta mallista. Sivu [Dokumentaation päivitykset ja muutokset](../Maintenance/DocumentationUpdate.md) kertoo siitä. `KEYSTORE_SET`-secretisi pysyy ennallaan. Avaa asetussivulla vaiheen 1 lopussa oleva **Updating your copy**:

1. Napauta **Open the newest workflow**. Napsauta tietokoneella tiedoston oikeassa yläkulmassa olevaa **kopiointikuvaketta** ("Copy raw file"). Avaa puhelimella sen sijaan **pelkkä teksti -versio**, paina tekstiä pitkään ja valitse sitten **Select all** ja **Copy**.
2. Napauta **Open my workflow file**, sitten tiedoston oikean yläkulman **⋯**-valikkoa ja **Edit file… In place** (tietokoneella napsauta kynää).
3. Korvaa koko teksti kopioidulla työnkululla (puhelimessa paina pitkään: **Select all** ja sitten **Paste**).
4. Napauta **Commit changes…** ja sitten **Commit changes**.

Tiedoston ensimmäinen rivi näyttää sen version.

## Vianmääritys

Menikö jokin pieleen? Katso [AAPS Builderin vianmääritys](#aaps-builder-troubleshooting).

```{toctree}
:hidden:

AAPS Builderin asetussivu <BrowserBuildAapsBuilderSetup.md>
```
