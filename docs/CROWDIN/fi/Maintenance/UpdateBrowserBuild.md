# Päivitys selaimessa (fork)

```{tip}
Rakensitko AAPS:n **AAPS Builderilla**? Et tarvitse tätä sivua: katso [AAPS:n päivittäminen AAPS Builderilla](#aaps-builder-updates).
```

## Rakenna itse lataamisen sijaan

**AAPS**:ää ei voi ladata valmiina lääkinnällisiä laitteita koskevien säädösten vuoksi. Sovelluksen rakentaminen omaan käyttöön on laillista, mutta et saa antaa kopiota muille! Lisätietoja on [UKK-sivulla](../UsefulLinks/FAQ.md).

```{note}
Jos haluat päivittää **AAPS**:n selaimessa ensimmäistä kertaa: kopioi keystore-varmuuskopiotiedostosi Google Driveesi. Seuraa silloin tämän oppaan sijaan [**AAPS**:n selainrakennuksen ohjetta](../SettingUpAaps/BrowserBuild.md). Älä luo uutta keystorea, vaan valitse se, jonka kopioit tietokoneeltasi.
Tämä on pakollista vain ensimmäisellä kerralla; myöhemmissä päivityksissä voit seurata tätä opasta.
```

```{tip}
**Vaihdatko AAPS Builderiin?** [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) on yksinkertaisempi selainrakennus: forkia ei tarvitse synkronoida, ja lataat sovelluksen suoraan GitHubista. Sinun ei ole pakko vaihtaa: tämä ohje toimii edelleen. Jos vaihdat, hae ensin kopio keystorestasi forkistasi, kuten kohdassa [Siirtyminen aiemmasta selainrakennuksesta](#aaps-builder-from-fork) neuvotaan. Muuten uusi build-ajo ei pysty päivittämään puhelimesi AAPS:ää.
```

## Yleiskuva: AAPS:n päivittäminen uuteen versioon selaimessa

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

Jos sinulla on ongelmia, katso erillinen sivu [Selainrakennuksen vianmääritys](../GettingHelp/BrowserBuildTroubleshooting.md).

### Vie asetuksesi

Vie asetuksesi puhelimesi nykyisestä **AAPS**-versiosta. Et ehkä tarvitse niitä, mutta varminta on varautua.

Katso sivu [Asetusten vienti ja tuonti](ExportImportSettings.md), jos et muista, miten tämä tehdään.

(Update-to-new-version-update-your-repo)=
### Päivitä GitHub-repositoriosi

[Kirjaudu GitHubiin](https://github.com/login).

1. Valitse Repositories.
2. Vieritä alas ja valitse oma AndroidAPS-repositoriosi.

![Valitse AndroidAPS-repositorio](../images/update/CI/GitHubUpdate1.png)

3. Tarkista, että käytät omaa AndroidAPS-kopiotasi (Forked from nightscout/AndroidAPS).
4. Päivitä se napauttamalla Sync Fork (jäljessä olevien committien määrä voi poiketa kuvasta)



![AndroidAPS-repositorion synkronointi](../images/update/CI/GitHubUpdate2.png)

5. Napauta Update Branch

![AndroidAPS-repositorion päivitys](../images/update/CI/GitHubUpdate3.png)

Huomautus: jos olet vahingossa muuttanut AndroidAPS-kopiotasi, näet tämän näytön. Hylkää kaikki muutokset (commitit) palataksesi julkaistuun versioon.

![Ylimääräisten muutosten hylkääminen](../images/update/CI/GitHubUpdate4.png)

Olet nyt synkronoinut (päivittänyt) oman kopiosi **AAPS**:n uusimpaan julkaisuun. Hyvää työtä.

![Repositorio synkronoitu](../images/update/CI/GitHubUpdate5.png)

### Suorita työnkulku allekirjoitetun APK:n rakentamiseksi

1. Valitse AndroidAPS:n GitHub-kopiossasi Actions.
2. Laajenna All Workflows.
3. Valitse AAPS-CI

![Actions ja AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Vieritä alas ja napauta Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. Pidä haaraksi valittuna master. Tarkista kohdassa **Select AAPS Version**, että **4.0.0**, luettelon ylimpänä oleva uusin versio, on valittuna. Jos forkisi ei ole ajan tasalla, valmiiksi valittu versio on vanhempi: jos suoritat työnkulun lomakkeella sellaisenaan, rakennat uudelleen sen vanhemman version, eikä sovelluksesi päivity. Valitse [variantti](#browserbuild-variant) (fullRelease) ja napauta sitten Run workflow.

   ```{note}
   Versioluettelo on osa forkisi työnkulkua. Jos **4.0.0** puuttuu, forkiasi ei ole vielä synkronoitu: palaa kohtaan [Päivitä GitHub-repositoriosi](#Update-to-new-version-update-your-repo).
   ```



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. Näet viestin Workflow run was successfully requested. Päivitä selainsivu, niin voit seurata build-ajon etenemistä. Kun ajo on valmis, AAPS CI -toiminnon kohdalla näkyy vihreä valintamerkki. Olet onnistuneesti rakentanut **AAPS**:n päivitetyn version. Tämä tarkoittaa, että Master- ja Wear-APK tallennetaan nyt suoraan Google Driveesi (kuten alla). AAPSClient-APK:n voi ladata kohdasta Github > nightscout > AndroidAPS [täältä](https://github.com/nightscout/AndroidAPS/releases)


![Työnkulun seuraaminen](../images/update/CI/GitHubActions4.png)


### Asenna AAPS:n APK

1. Avaa Google Drivesi
2. Avaa kansio AAPS ja valitse uuden version kansio: sieltä löydät sekä puhelinversion että Android Wear -version.

![Sijainti Google Drivessa](../images/update/CI/GitHubActions5.png)

```{note}
Syyskuusta 2026 alkaen Googlen [Android-kehittäjien vahvistus](#android-developer-verification) voi maastasi riippuen estää APK:n asentamisen tiedostoa napauttamalla. Maksuttomat kiertotavat selitetään sillä sivulla.
```

Jatka [tästä](#Update-to-new-version-check-aaps-version-on-phone)

(update-browser-build-troubleshooting)=

## Vianmääritys

Jos jokin menee pieleen, älä panikoi.

Hengitä syvään!

Tarkista sitten, onko ongelmasi jo kuvattu: katso [AAPS Builderin vianmääritys](#aaps-builder-troubleshooting), jos rakennat **AAPS Builderilla**, tai muuten [Selainrakennuksen vianmääritys](#aaps-ci-troubleshooting).

Jos tarvitset lisää apua, ota yhteyttä muihin **AAPS**-käyttäjiin [Facebookissa](https://www.facebook.com/groups/AndroidAPSUsers) tai [Discordissa](https://discord.gg/4fQUWHZ4Mw).
