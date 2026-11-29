# Päivitys Android Studiolla

## Rakenna itse lataamisen sijaan

**AAPS**:ää ei voi ladata valmiina lääkinnällisiä laitteita koskevien säädösten vuoksi. Sovelluksen rakentaminen omaan käyttöön on laillista, mutta et saa antaa kopiota muille! Lisätietoja on [UKK-sivulla](../UsefulLinks/FAQ.md).

```{note}
Jos haluat rakentaa **AAPS**:n uudella tietokoneella: kopioi keystore-varmuuskopiotiedostosi uudelle tietokoneelle. Seuraa silloin tämän oppaan sijaan [**AAPS**:n ensimmäisen rakentamisen ohjetta](../SettingUpAaps/BuildingAaps.md). Ainoa ero on, että uuden keystoren luomisen sijaan voit valita sen, jonka kopioit uudelle tietokoneelle.
```

## Yleiskuva: AAPS:n päivittäminen uuteen versioon Android Studiolla

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

Jos sinulla on ongelmia, katso erillinen sivu [Android Studion vianmääritys](../GettingHelp/TroubleshootingAndroidStudio.md).

### Vie asetuksesi

Vie asetuksesi puhelimesi nykyisestä **AAPS**-versiosta. Et ehkä tarvitse niitä, mutta varminta on varautua.

Katso sivu [Asetusten vienti ja tuonti](ExportImportSettings.md), jos et muista, miten tämä tehdään.

### Tarkista Android Studion versio

Vähimmäisversio kerrotaan [rakennusohjeissa](#Building-APK-recommended-specification-of-computer-for-building-apk-file). Jos versiosi on vanhempi, [päivitä ensin Android Studio](#Building-APK-install-android-studio)!

(Update-to-new-version-update-your-local-copy)=
### Päivitä paikallinen kopiosi

* Avaa nykyinen AAPS-projektisi Android Studiossa. Sinun on ehkä valittava projektisi. Napsauta (kaksoisnapsauta) AAPS-projektia.

  ![Android Studio - Select Project](../images/update/01_ProjectSelection.png)

* Valitse Android Studion valikkorivillä Git -> Fetch

   ![Android Studio -valikko - Git - Fetch](../images/update/02_GitFetch.png)

* Oikeaan alakulmaan tulee viesti, että Fetch onnistui.

   ![Android Studio -valikko - Git - Fetch onnistui](../images/update/03_GitFetchSuccessful.png)

* Valitse nyt valikkoriviltä Git -> Pull

   ![Android Studio -valikko - Git - Pull](../images/update/04_GitPull.png)

* Jätä kaikki valinnat ennalleen (origin/master) ja valitse Pull

   ![Android Studio - Git - Pull -valintaikkuna](../images/update/05_GitPullOptions.png)

* Odota latauksen ajan, näet sen tietona alapalkissa. Kun lataus on valmis, näet onnistumisviestin.

  ```{note}
  Päivitetyt tiedostot voivat vaihdella! Tämä ei tarkoita ongelmaa.
  ```

   ![Android Studio - Pull onnistui](../images/update/06_GitPullSuccess.png)

* Gradle Sync käynnistyy ja lataa joitakin riippuvuuksia. Odota, kunnes se on valmis.

  ![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

### Tarkista JVM-versio

Tämä tarkistus on erityisen tärkeä, jos olet jo rakentanut aiemman **AAPS**-version samalla tietokoneella.

Tarkista [rakennusohjeista](#Building-APK-recommended-specification-of-computer-for-building-apk-file) JVM:n vaadittu versio, joka vastaa nyt rakentamaasi **AAPS**-versiota. Varmista sitten kohdan [Incompatible Gradle JVM](#incompatible-gradle-jvm) ohjeiden avulla, että käytät oikeaa versiota.

(Update-to-new-version-build-the-signed-apk)=
### Rakenna allekirjoitettu APK

Lähdekoodisi on nyt nykyinen julkaistu versio, ja kaikki edellytykset on tarkistettu. Nyt on aika rakentaa allekirjoitettu APK osion [Allekirjoitetun APK:n rakentaminen](#Building-APK-generate-signed-apk) mukaisesti.

(Update-to-new-version-transfer-and-install)=

### Siirrä ja asenna APK
Sinun on siirrettävä APK puhelimeesi, jotta voit asentaa sen.

```{note}
Jos rakensit APK:n Android Studiossa samalla olemassa olevalla keystorella, sinun ei tarvitse poistaa puhelimessa olevaa sovellusta. Kun asennat APK:n, asenna päivitykset kehotteiden mukaan.
Muissa tilanteissa, esimerkiksi jos luot Android Studiossa uuden keystoren allekirjoitettua APK:ta varten, sinun on poistettava vanha sovellus ennen APK:n asentamista. **Muista viedä asetuksesi!**
```

Katso ohjeet sivulta [AAPS:n siirtäminen ja asentaminen älypuhelimeen](../SettingUpAaps/TransferringAndInstallingAaps.md). Kun Googlen [Androidin kehittäjävahvistus](#android-developer-verification) on voimassa (syyskuusta 2026 alkaen, maasta riippuen), asenna sovellus [ADB:llä](#android-developer-verification-adb) APK-tiedoston napauttamisen sijaan.

Jatka [tästä](#Update-to-new-version-check-aaps-version-on-phone).

(update-computer-build-troubleshooting)=

## Vianmääritys

Jos jokin menee pieleen, älä panikoi.

Hengitä syvään!

Tarkista sitten, onko ongelmasi jo kuvattu erillisellä sivulla [Android Studion vianmääritys](../GettingHelp/TroubleshootingAndroidStudio.md).

Jos tarvitset lisää apua, ota yhteyttä muihin **AAPS**-käyttäjiin [Facebookissa](https://www.facebook.com/groups/AndroidAPSUsers) tai [Discordissa](https://discord.gg/4fQUWHZ4Mw).