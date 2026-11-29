# Päivitys AAPS 3.2.0.4 -versioon

(update-aaps-3204)=

## Rakenna itse lataamisen sijaan

**AAPS-sovellusta (apk-tiedostoa) ei voi ladata valmiina lääkinnällisiä laitteita koskevien säädösten vuoksi. Sovelluksen rakentaminen omaan käyttöön on laillista, mutta et saa antaa kopiota muille!**

Lisätietoja on [UKK-sivulla](../UsefulLinks/FAQ.md).

## Tietokone- ja ohjelmistovaatimukset AAPS 3.2.0.4:n rakentamiseen

* APK:n rakentamiseen voidaan tarvita tietty **[Android Studio](https://developer.android.com/studio/)** -versio.

| AAPS-versio             | Suositeltu<br/>Android Studio<br/>-versio | Vaihtoehtoinen<br/>Android Studio<br/>-versio | Gradle | JVM |
| ----------------------- | ----------------------------------------------------- | --------------------------------------------------------- | ------ |:--- |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                                   | Meerkatiin asti                                           | 8.2    | 17  |

”Suositellun version” mukana tulee sopiva JVM-versio. Suositeltu versio on myös vanhin versio, jolla voit rakentaa **AAPS**:n. Et **VOI** rakentaa versiolla, joka on vanhempi kuin ”suositeltu” versio. Jos käytät eri versiota, voit kohdata JVM-versioon liittyviä ongelmia. Katso sivulta [Android Studion vianmääritys](#incompatible-gradle-jvm) apua näiden ongelmien ratkaisemiseen. Jos nykyistä Android Studio -versiotasi ei ole taulukossa, sinun on ensin päivitettävä se.

Gradle-versio on sidottu lähdekoodiin. Saat aina oikean Gradle-version, kun lataat tai päivität lähdekoodin. Se mainitaan tässä vain tiedoksi, sinun ei tarvitse tehdä sille mitään.

* Android Studio ei tue [32-bittisiä Windows-järjestelmiä](#troubleshooting_androidstudio-unable-to-start-daemon-process). Muista, että sekä **64-bittinen suoritin että 64-bittinen käyttöjärjestelmä ovat pakollisia.** Jos järjestelmäsi EI täytä tätä ehtoa, sinun on vaihdettava kyseinen laitteisto tai ohjelmisto tai koko järjestelmä.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">Käyttöjärjestelmä (vain 64-bittinen)</th>
    <td class="tg-baqh">Windows 8 tai uudempi</td>
    <td class="tg-baqh">Mac OS 10.14 tai uudempi</td>
    <td class="tg-baqh">Mikä tahansa Linux, joka tukee Gnome-, KDE- tai Unity-työpöytäympäristöä;&nbsp;&nbsp;GNU C Library 2.31 tai uudempi</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Suoritin (vain 64-bittinen)</th>
    <td class="tg-baqh">x86_64-suoritinarkkitehtuuri; 2. sukupolven Intel Core tai uudempi tai AMD-suoritin, joka tukee <br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-windows" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Windows Hypervisor</span></a> -tekniikkaa</td>
    <td class="tg-baqh">ARM-pohjaiset sirut tai 2. sukupolven Intel Core tai uudempi, joka tukee <br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-mac" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Hypervisor.Framework</span></a> -tekniikkaa</td>
    <td class="tg-baqh">x86_64-suoritinarkkitehtuuri; 2. sukupolven Intel Core tai uudempi tai AMD-suoritin, joka tukee AMD-virtualisointia (AMD-V) ja SSSE3:a</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">RAM-muisti</th>
    <td class="tg-baqh" colspan="3"><p align="center">8 Gt tai enemmän</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Levy</th>
    <td class="tg-baqh" colspan="3"><p align="center">Vähintään 30 Gt vapaata tilaa. SSD-levyä suositellaan.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Näytön tarkkuus</th>
    <td class="tg-baqh" colspan="3"><p align="center">Vähintään 1280 x 800<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Laajakaista</td>
  </tr>
</tbody>
</table>

**On erittäin suositeltavaa (ei pakollista) käyttää SSD-levyä (Solid State Disk) HDD-levyn (Hard Disk Drive) sijaan, koska AAPS:n APK-tiedoston rakentaminen vie silloin vähemmän aikaa.**  Voit silti käyttää HDD-levyä **AAPS**:n APK-tiedoston rakentamiseen. Silloin rakentaminen voi kestää kauan, mutta kun se on käynnistynyt, voit jättää sen käyntiin ilman valvontaa.

## Apua ja tukea 3.2.0.4:n rakentamisen aikana

Jos **AAPS**-sovelluksen rakentamisessa tulee ongelmia, katso ensin erillinen osio [**Android Studion vianmääritys**](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html).

Jos mielestäsi rakennusohjeissa on jotain väärin, puuttuu tai on epäselvää, tai sinulla on yhä vaikeuksia, ota yhteyttä muihin **AAPS**:n käyttäjiin [Facebookissa](https://www.facebook.com/groups/AndroidAPSUsers) tai [Discordissa](https://discord.gg/4fQUWHZ4Mw). Jos haluat muuttaa jotain itse (päivittää kuvakaappauksia _tms._), tee [pull request (PR)](../SupportingAaps/HowToEditTheDocs.md).

```{note}
Tällä sivulla on esimerkkikuvia sekä uudesta (**New**) että vanhasta (**Classic**) Android Studion käyttöliittymästä.
```

## Yleiskatsaus: päivitys 3.2.0.x:stä 3.2.0.4:ään

```{contents} Steps for updating to 3.2.0.4
:depth: 1
:local: true
```

### Vie nykyiset asetuksesi

Vie asetuksesi puhelimesi nykyisestä **AAPS**-versiosta. Et ehkä tarvitse niitä, mutta varminta on varautua.

Katso sivu [Asetusten vienti ja tuonti](ExportImportSettings.md), jos et muista, miten tämä tehdään.

### Päivitä paikallinen AAPS-kopiosi

* Avaa nykyinen AAPS-projektisi Android Studiossa. Sinun on ehkä valittava projektisi. Napsauta (kaksoisnapsauta) AAPS-projektia.

![Android Studio - Select Project](../images/update/01_ProjectSelection.png)

<br>

![Android Studio - Select Project](https://androidaps.readthedocs.io/en/3.1/_images/01_ProjectSelection.png)

* Valitse Android Studion valikkorivillä Git -> Fetch

![Android Studio -valikko - Git - Fetch](../images/update/02_GitFetch.png)

<br>

![Android Studio -valikko - Git - Fetch](https://androidaps.readthedocs.io/en/3.1/_images/02_GitFetch.png)

* Oikeaan alakulmaan tulee viesti, että Fetch onnistui.

![Android Studio -valikko - Git - Fetch onnistui](../images/update/03_GitFetchSuccessful.png)

<br>

![Android Studio -valikko - Git - Fetch onnistui](https://androidaps.readthedocs.io/en/3.1/_images/03_GitFetchSuccessful.png)

* Valitse nyt valikkoriviltä Git -> Pull

![Android Studio -valikko - Git - Pull](../images/update/04_GitPull.png)

<br>

![Android Studio -valikko - Git - Pull](https://androidaps.readthedocs.io/en/3.1/_images/04_GitPull.png)

* Jätä kaikki valinnat ennalleen (origin/master) ja valitse Pull

![Android Studio - Git - Pull -valintaikkuna](../images/update/05_GitPullOptions.png)

<br>

![Android Studio - Git - Pull -valintaikkuna](https://androidaps.readthedocs.io/en/3.1/_images/05_GitPullOptions.png)

* Odota latauksen ajan, näet sen tietona alapalkissa. Kun lataus on valmis, näet onnistumisviestin.

  ```{note}
  Päivitetyt tiedostot voivat vaihdella! Tämä ei tarkoita ongelmaa.
  ```


![Android Studio - Pull onnistui](../images/update/06_GitPullSuccess.png)

<br>

![Android Studio - Pull onnistui](https://androidaps.readthedocs.io/en/3.1/_images/06_GitPullSuccess.png)

* Gradle Sync käynnistyy ja lataa joitakin riippuvuuksia. Odota, kunnes se on valmis.

![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

<br>

![Android Studio - Gradle Sync](https://androidaps.readthedocs.io/en/3.1/_images/40_BackgroundTasks.png)

### Valitse JVM-versio 17

- Avaa Gradle-näkymä napsauttamalla Android Studion oikeassa reunassa olevaa norsua (1), avaa asetukset (2) ja valitse **Gradle Settings** (3):

![Avaa Gradle Settings](../images/studioTroubleshooting/161_GradleSettings.png)

<br>

![Avaa Gradle Settings](../images/studioTroubleshooting/09_GradleSettings.png)

- Tarkista kentästä **Gradle JDK** (1), että oikea versio **jbr-17** on valittuna. Jos ei ole, napsauta kenttää ja katso, onko se jo luettelossa. Jos sitä ei ole luettelossa (alla olevassa kuvakaappauksessa tietokoneella on saatavilla vain **jbr-21**), valitse **Download JDK...** (2).

![Valitse Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)



- Valitse kohdassa Version (1) **17**. Valitse kohdassa Vendor (2) JetBrains Runtime tai mikä tahansa toimittaja. Location (3): älä muuta.

![Valitse JDK 17](https://androidaps.readthedocs.io/en/3.2/_images/163_JDKSelection.png)

- Sulje **Settings**-ikkuna valitsemalla **OK**.

### Valitse AAPS 3.2.0.4 -haara

- Valitse vasemmasta alakulmasta Git-symboli, napsauta hiiren oikealla painikkeella 3.2.0.4 ja valitse Checkout.

![Valitse Download JDK](../images/studioTroubleshooting/17_Checkout.png)

<br>

![Valitse Download JDK](../images/studioTroubleshooting/17_CheckoutOld.png)

### Synkronoi projekti Gradlen kanssa

```{admonition} WARNING!
:class: warning
**Älä koskaan päivitä Gradlea.** Synkronoi se aina projektin kanssa.
```

Uudessa käyttöliittymässä käytä norsukuvaketta ja valitse Sync Project with Gradle Files (tai noudata [näitä ohjeita](#gradle-resync)).

![Sync Project with Gradle Files](../images/studioTroubleshooting/06_GradleResyncElephant.png)

Tai klassisessa käyttöliittymässä noudata ([näitä ohjeita](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html#gradle-resync)).

![Sync Project with Gradle Files](../images/studioTroubleshooting/06_GradleResyncElephantOld.png)

### Rakenna allekirjoitettu 3.2.0.4-APK

Lähdekoodisi on nyt nykyinen julkaistu versio, ja kaikki edellytykset on tarkistettu. Nyt on aika rakentaa allekirjoitettu APK osion [Allekirjoitetun APK:n rakentaminen](#Building-APK-generate-signed-apk) mukaisesti.

### Siirrä ja asenna 3.2.0.4-APK

Sinun on siirrettävä APK puhelimeesi, jotta voit asentaa sen.

```{note}
Jos rakensit APK:n Android Studiossa samalla olemassa olevalla keystorella, sinun ei tarvitse poistaa puhelimessa olevaa sovellusta. Kun asennat APK:n, asenna päivitykset kehotteiden mukaan.
Muissa tilanteissa, esimerkiksi jos luot Android Studiossa uuden keystoren allekirjoitettua APK:ta varten, sinun on poistettava vanha sovellus ennen APK:n asentamista. **Muista viedä asetuksesi!**
```

Katso ohjeet sivulta [AAPS:n siirtäminen ja asentaminen älypuhelimeen](../SettingUpAaps/TransferringAndInstallingAaps.md)

### Tarkista AAPS-versio 3.2.0.4 puhelimesta

Kun olet asentanut uuden APK:n, voit tarkistaa AAPS-version puhelimestasi napauttamalla oikean yläkulman kolmen pisteen valikkoa ja sitten Tietoja. Sinun pitäisi nähdä nykyinen versio.

