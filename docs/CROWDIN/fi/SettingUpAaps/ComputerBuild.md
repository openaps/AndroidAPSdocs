<!-- Android Studio Build, FKA Computer Build. Preserve filenames to avoid breaking URLs. -->

# Rakentaminen Android Studiolla

Tämä on perinteinen tapa rakentaa (build) AAPS-sovelluksesi.

Voit rakentaa sovelluksen ilman tietokonetta [selainrakennuksella](./BrowserBuild.md).

## Rakenna itse lataamisen sijaan

**AAPS-sovellusta (apk-tiedostoa) ei voi ladata valmiina lääkinnällisiä laitteita koskevien säädösten vuoksi. Sovelluksen rakentaminen omaan käyttöön on laillista, mutta et saa antaa kopiota muille!**

Lisätietoja on [UKK-sivulla](../UsefulLinks/FAQ.md).

---

(Building-APK-recommended-specification-of-computer-for-building-apk-file)=
## AAPS:n rakentamiseen tarvittavan tietokoneen ja ohjelmistojen vaatimukset

* APK:n rakentamiseen voidaan tarvita tietty **[Android Studio](https://developer.android.com/studio/)** -versio. Katso alla oleva taulukko:

| AAPS-versio             | Suositeltu<br/>Android Studio<br/>-versio | Vaihtoehtoinen<br/>Android Studio<br/>-versio | Gradle | JVM |
| ----------------------- | ----------------------------------------------------- | --------------------------------------------------------- | ------ |:--- |
| 2.6.2                   | 3.6.1                                                 |                                                           | 5.6.4  | 11  |
| 2.8.2.1                 | 4.1.1                                                 |                                                           | 6.1.1  | 13  |
| [3.1.0.3](#version3100) | 2020.3.1                                              | testattu versioon Quail 4 asti                            | 7.3.3  | 17  |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                                   | testattu versioon Quail 4 asti                            | 8.2    | 17  |
| [3.3.1.3](#version3300) | Ladybug Feature Drop (2024.2.2)                       | testattu versioon Quail 4 asti                            | 8.10   | 21  |
| [3.3.2](#version3300)   | Meerkat (2024.3.1)                                    | testattu versioon Quail 4 asti                            | 8.11.1 | 21  |
| [3.3.2.1](#version3321) | Narwhal (2025.1.2)                                    | testattu versioon Quail 4 asti                            | 8.13   | 21  |
| [3.4.2.6](#version3426) | Panda 2 (2025.3.2)                                    | testattu versioon Quail 4 asti                            | 9      | 21  |
| [4.0.0](#version400)    | Rabbit 2 (2026.2.2)                                   | Rabbit 2 (2026.2.2)                                       | 9.8    | 21  |
| [4.0.1](#version401)    | Rabbit 2 (2026.2.2)                                   | Uusin                                                     | 9.9    | 21  |

”Suositellun version” mukana tulee sopiva JVM-versio. Suositeltu versio on myös vanhin versio, jolla voit rakentaa **AAPS**:n. Et **VOI** rakentaa versiolla, joka on vanhempi kuin ”suositeltu” versio. Jos käytät eri versiota, voit kohdata JVM-versioon liittyviä ongelmia. Katso [Android Studion vianmääritys](#troubleshooting_androidstudio-uncommitted-changes) -sivulta apua näiden ongelmien ratkaisemiseen. Jos nykyistä Android Studio -versiotasi ei ole taulukossa, sinun on ensin päivitettävä se.

Gradle-versio on sidottu lähdekoodiin. Saat aina oikean Gradle-version, kun lataat tai päivität lähdekoodin. Se mainitaan tässä vain tiedoksi, sinun ei tarvitse tehdä sille mitään.

* Android Studio ei tue [32-bittisiä Windows-järjestelmiä](#troubleshooting_androidstudio-unable-to-start-daemon-process). Muista, että sekä **64-bittinen suoritin että 64-bittinen käyttöjärjestelmä ovat pakollisia.** Jos järjestelmäsi EI täytä tätä ehtoa, sinun on vaihdettava kyseinen laitteisto tai ohjelmisto tai koko järjestelmä.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">Käyttöjärjestelmä (vain 64-bittinen)</th>
    <td class="tg-baqh">Windows 10 tai uudempi</td>
    <td class="tg-baqh">macOS 12 tai uudempi</td>
    <td class="tg-baqh">Mikä tahansa Linux-jakelu, joka tukee Gnome-, KDE- tai Unity DE -työpöytää;&nbsp;&nbsp;GNU C Library (glibc) 2.31 tai uudempi</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Suoritin (vain 64-bittinen)</th>
    <td class="tg-baqh">Vuonna 2017 tai myöhemmin julkaistu x86_64-suoritin (Intel 8. sukupolven Core i5, AMD Ryzen tai uudempi), jossa <a href="https://developer.android.com/studio/install" target="_blank" rel="noopener noreferrer">virtualisointituki</a> (Intel VT-x tai AMD-V) on otettu käyttöön BIOSissa</td>
    <td class="tg-baqh">Apple Silicon (M1 tai uudempi) tai 6. sukupolven Intel Core tai uudempi (Intel-Macien tuki on poistumassa)</td>
    <td class="tg-baqh">Vuonna 2017 tai myöhemmin julkaistu x86_64-suoritin (Intel 8. sukupolven Core i5, AMD Ryzen tai uudempi), jossa virtualisointituki (Intel VT-x tai AMD-V) on otettu käyttöön BIOSissa</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">RAM-muisti</th>
    <td class="tg-baqh" colspan="3"><p align="center">16 Gt tai enemmän (8 Gt on ehdoton vähimmäismäärä pelkälle Android Studiolle, 32 Gt on suositeltava)</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Levy</th>
    <td class="tg-baqh" colspan="3"><p align="center">Vähintään 32 Gt vapaata tilaa. SSD-levyä suositellaan.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Näytön tarkkuus</th>
    <td class="tg-baqh" colspan="3"><p align="center">Vähintään 1280 x 800 (suositus 1920 x 1080)<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Laajakaista</td>
  </tr>
</tbody>
</table>

**On erittäin suositeltavaa (ei pakollista) käyttää SSD-levyä (Solid State Disk) HDD-levyn (Hard Disk Drive) sijaan, koska AAPS:n APK-tiedoston rakentaminen vie silloin vähemmän aikaa.**  Voit silti käyttää HDD-levyä **AAPS**:n APK-tiedoston rakentamiseen. Silloin rakentaminen voi kestää kauan, mutta kun se on käynnistynyt, voit jättää sen käyntiin ilman valvontaa.

## Apua ja tukea rakentamisen aikana

Jos **AAPS**-sovelluksen rakentamisessa tulee vaikeuksia, katso ensin erillinen osio [**Android Studion vianmääritys**](../GettingHelp/TroubleshootingAndroidStudio.md).

Jos mielestäsi rakennusohjeissa on jotain väärin, puuttuu tai on epäselvää, tai sinulla on yhä vaikeuksia, ota yhteyttä muihin **AAPS**:n käyttäjiin [Facebookissa](https://www.facebook.com/groups/AndroidAPSUsers) tai [Discordissa](https://discord.gg/4fQUWHZ4Mw). Jos haluat muuttaa jotain itse (päivittää kuvakaappauksia _tms._), tee [pull request (PR)](../SupportingAaps/HowToEditTheDocs.md).

## Vaiheittainen opas AAPS-sovelluksen rakentamiseen

```{admonition} WARNING
:class: warning
Jos olet rakentanut AAPS:n aiemmin, sinun ei tarvitse tehdä kaikkia seuraavia vaiheita uudelleen.
Siirry suoraan [päivitysoppaaseen](../Maintenance/UpdateToNewVersion.md)!
```

```{contents} The overall steps for building the **AAPS** apk file
:depth: 1
:local: true
```

Tästä oppaasta löydät _esimerkki_kuvakaappauksia **AAPS**-APK-tiedoston rakentamisesta. Koska **Android Studio** – ohjelmisto, jolla rakennamme **AAPS**-APK:n – päivittyy säännöllisesti, nämä kuvakaappaukset eivät välttämättä ole täysin samanlaisia kuin omassa asennuksessasi, mutta niitä pitäisi silti pystyä seuraamaan.

Koska **Android Studio** toimii Windows-, Mac OS X- ja Linux-alustoilla, vaiheissa voi olla myös pieniä eroja alustojen välillä.

(install-git-if-you-dont-have-it)=
### Asenna Git

```{admonition} Why Git? 
:class: dropdown

Git on niin sanottu ”_versionhallintajärjestelmä_” (Versioning Control System, VCS).\
Git on ohjelma, jonka avulla voit seurata koodin muutoksia ja tehdä yhteistyötä muiden kanssa. Gitin avulla teet kopion **AAPS**:n lähdekoodista GitHub-verkkosivustolta omalle tietokoneellesi. Sen jälkeen käytät tietokoneesi Android Studiota **AAPS**-sovelluksen (APK) rakentamiseen. 
```

(BuildingAaps-steps-for-installing-git)=
#### Gitin asennuksen vaiheet

1.  Tarkista, ettei **Git** ole jo asennettuna. Voit tehdä tämän kirjoittamalla ”git” Windowsin hakupalkkiin. Jos näet **”Git bash”** tai jonkin muun Gitin muodon, se on jo asennettu, ja voit siirtyä suoraan [Android Studion asentamiseen](#Building-APK-install-android-studio):


![Git_installed](../images/Building-the-App/001_check_git_installed.png)

2. Jos Git ei ole asennettuna, lataa ja asenna järjestelmällesi uusin versio [**täältä**](https://git-scm.com/downloads) ”Download”-osiosta. Mikä tahansa tuore Git-versio toimii. Valitse järjestelmällesi oikea versio: Mac, Windows tai Linux.

**Huomautus Mac-käyttäjille:** Gitin verkkosivu opastaa sinua asentamaan myös lisäohjelman nimeltä ”homebrew”, joka helpottaa asennusta. Jos asennat Gitin homebrew’n kautta, mitään asetuksia ei tarvitse muuttaa.

(Make_a_note_of_Git_path)=

* Kun asennuksen aikana sinulta kysytään ”select destination location”, kirjaa muistiin, _mihin_ Git asennetaan (”**asennuspolku**”). Tarvitset sitä seuraavassa vaiheessa. Se on suunnilleen ”C:\Program Files\Git\cmd\git.exe”

*  Kun etenet Gitin asennuksen vaiheiden läpi, hyväksy vain kaikki oletusvaihtoehdot.

*  Jos unohdit asennuksen jälkeen kirjata muistiin, mihin Git asennettiin, löydät sen näin: kirjoita ”git” tietokoneen hakupalkkiin, napsauta hiiren oikealla painikkeella ”Git bash”, valitse ”open file location” ja vie hiiren osoitin ”Git bash” -kuvakkeen päälle, jolloin näet, mihin se on asennettu.

* Käynnistä tietokone uudelleen ennen seuraavaa vaihetta.

(Building-APK-install-android-studio)=
### Asenna Android Studio

- **Sinun on oltava verkossa koko ajan seuraavien vaiheiden aikana, koska Android Studio lataa useita päivityksiä**

```{admonition} What is Android Studio?
:class: dropdown
Android Studio on ohjelma, joka toimii tietokoneellasi. Sen avulla voit ladata lähdekoodia internetistä (Gitin avulla) ja rakentaa älypuhelin- (ja älykello-) sovelluksia. Et voi ”rikkoa” älypuhelimessasi mahdollisesti toimivaa, looppaavaa **AAPS**-versiota rakentamalla uuden tai päivitetyn sovelluksen tietokoneellasi Android Studiolla: nämä ovat täysin erillisiä prosesseja. 
```

Yksi tärkeimmistä asioista Android Studiota asennettaessa on **kärsivällisyys!** Asennuksen ja käyttöönoton aikana Android Studio lataa paljon tavaraa, mikä vie aikaa.

```{admonition} Different UI
:class: warning
Tärkeä huomautus: Android Studion käyttöliittymä muuttui viimeisimmissä julkaisuissa. Tämä opas näyttää vaiheet *uudella käyttöliittymällä* (new UI). Kuvakaappaukset on otettu ”Ladybug”-versiolla, joten uudemmat versiot voivat näyttää hieman erilaisilta. Jos käytät yhä vanhempaa käyttöliittymää, kannattaa ehkä ensin vaihtaa Android Studio uuteen käyttöliittymään [näiden ohjeiden](#computerbuild-NewUI) mukaan.
```

Android Studion versio on erittäin tärkeä. Katso [yllä olevista ohjeista](#Building-APK-recommended-specification-of-computer-for-building-apk-file), mikä Android Studion versio sinun pitää valita.

Lataa [Android Studion nykyinen versio](https://developer.android.com/studio) tai vanhempi versio [**Archives**](https://developer.android.com/studio/archive)-sivulta (arkisto) ja hyväksy latausehdot.

![DownloadAndroidStudio](../images/Building-the-App/010_DownloadLadybug.png)

Kun lataus on valmis, käynnistä ladattu sovellus asentaaksesi sen tietokoneellesi. Sinun on ehkä hyväksyttävä/vahvistettava joitakin Windowsin varoituksia ladatuista sovelluksista!

Asenna Android Studio napsauttamalla ”Next”, kuten seuraavissa kuvakaappauksissa näytetään. Sinun **ei** tarvitse muuttaa mitään asetuksia!

![Welcome_to_Android_Studio_Setup](../images/Building-the-App/011_InstallLadybug.png)

Jos haluat säästää kiintolevytilaa, voit poistaa valinnan kohdasta Android Virtual Device: sitä ei käytetä **AAPS**:n rakentamiseen.

![Choose_components](../images/Building-the-App/012_InstallLadybug.png)

![Configuration_Settings](../images/Building-the-App/013_InstallLadybug.png)

Napsauta nyt ”Install”:

![Choose_start_Menu_Folder](../images/Building-the-App/014_InstallLadybug.png)

Kun asennus on valmis, paina ”Next”

![Installation_Complete](../images/Building-the-App/015_InstallLadybug.png)

Napsauta viimeisessä vaiheessa ”Finish” käynnistääksesi Android Studion ensimmäistä kertaa.

![Completing_Android_Studio_Setup](../images/Building-the-App/016_InstallLadybug.png)

Sinulta kysytään, haluatko auttaa Android Studion parantamisessa. Valitse haluamasi vaihtoehto; se ei vaikuta mitenkään seuraaviin vaiheisiin.

![Help_improve_Android_Studio](../images/Building-the-App/020_ImproveAS.png)

Tervetulonäyttö toivottaa sinut tervetulleeksi Android Studion asennukseen. Paina ”Next”.

![Tervetuloa](../images/Building-the-App/022_WelcomeAndroidStudioInstallation.png)

Valitse asennustyypiksi ”Standard”.

![Install_Type](../images/Building-the-App/023_DefaultInstallation.png)

Vahvista asetukset napsauttamalla taas ”Next”.

![Verify_Settings](../images/Building-the-App/024_DefaultInstallation.png)

Nyt sinun on hyväksyttävä käyttöoikeussopimukset. Vasemmalla puolella on kaksi osiota (1 + 3), jotka sinun on valittava vuorotellen, ja kummassakin valitse oikealta ”Accept” (2 + 4).

Sen jälkeen voit napsauttaa ”Finish”-painiketta (5).

![License_Agreement](../images/Building-the-App/025_LicenseAgreement.png)

Nyt ladataan ja asennetaan joitakin Android-paketteja. Ole kärsivällinen ja odota.

Kun se on valmis, näet seuraavan näytön, jossa voit taas valita ”Finish”.

![Downloading_Components](../images/Building-the-App/026_DownloadFinished.png)

Näet nyt Android Studion tervetulonäytön (Welcome).

![Welcome_to_Android_Studio](../images/Building-the-App/031_WelcomeAndroidStudio.png)


(Building-APK-download-AAPS-code)=
### Lataa AAPS:n koodi

```{admonition} Why can it take a long time to download the AAPS code?
:class: dropdown

Kun **AAPS** ladataan ensimmäisen kerran, Android Studio muodostaa internetin kautta yhteyden GitHub-verkkosivustoon ladatakseen **AAPS**:n lähdekoodin. Tämän pitäisi kestää noin minuutin. 

Sen jälkeen Android Studio käyttää **Gradlea** (Android-sovellusten kehitystyökalu) tunnistaakseen muut osat, joita näiden kohteiden rakentamiseen tietokoneellasi tarvitaan. 
```

Tarkista Android Studion tervetulonäytössä (Welcome), että ”**Projects**” (1) on korostettuna vasemmalla.

Napsauta sitten oikealla ”**Clone Repository**” (2):

![Get_from_VCS](../images/Building-the-App/032_GetVCS.png)

Kerromme nyt Android Studiolle, mistä koodi haetaan:

![Get from Version Control](../images/Building-the-App/033_CloneGit.png)

* Vasemmalla (1) pitäisi olla valittuna (oletuksena) ”Repository URL”.
* Versionhallinnaksi (2) pitäisi olla valittuna (oletuksena) ”Git”.
* Kopioi nyt tämä URL-osoite:
    ```
    https://github.com/nightscout/AndroidAPS.git
    ```
    ja liitä se URL-tekstikenttään (3).

* Tarkista, ettei kloonatun koodin tallennukseen käytettävää (oletus)hakemistoa ole jo tietokoneellasi (4). Voit vaihtaa sen johonkin toiseen hakemistoon, mutta muista, mihin tallensit sen!
* Napsauta nyt ”Clone”-painiketta (5).

```{admonition} INFORMATION
:class: note
Kirjaa hakemisto muistiin. Siellä lähdekoodisi on tallennettuna!
```

Näet nyt näytön, joka kertoo, että repositoriota kloonataan:

![cloning_repository](../images/Building-the-App/034_CloningProgress.png)

Jossain vaiheessa Android Studio sulkeutuu ja käynnistyy uudelleen. Sinulta voidaan kysyä, luotatko projektiin. Napsauta ”Trust project”:

  ![Trust project](../images/Building-the-App/035_TrustProject.png)


Vain Windows-käyttäjät: jos palomuuri pyytää lupaa, myönnä käyttöoikeus:

 ![Palomuurin lupa javalle](../images/Building-the-App/AndroidStudio361_18.png)

Kun repositorio on kloonattu onnistuneesti, Android Studio avaa kloonatun projektin.

(computerbuild-NewUI)=
```{admonition} New UI
:class: note
Android Studion käyttöliittymä muuttui hiljattain. Android Studion uudet asennukset käyttävät oletuksena uutta käyttöliittymää (new UI)!

Vain jos Android Studiosi näyttää erilaiselta, sinun on ehkä vaihdettava uuteen käyttöliittymään:
Napsauta vasemmassa yläkulmassa olevaa hamburger-valikkoa ja valitse **Settings** (tai Apple-tietokoneissa **Preferences**).
Siirry kohdassa **Appearance & Behavior** kohtaan **New UI** ja valitse **Enable new UI**. Käynnistä sitten Android Studio uudelleen, jotta voit alkaa käyttää sitä.

Jos et löydä vaihtoehtoa **New UI**, älä huolestu: käytät sitä jo!
```


Kun Android Studio on avautunut, odota kärsivällisesti (tämä voi kestää muutaman minuutin) ja **älä** varsinkaan päivitä projektia ponnahdusikkunan ehdotuksen mukaisesti.

Android Studio käynnistää automaattisesti ”Gradle project sync” -toiminnon (Gradle-synkronointi), joka kestää pari minuuttia. Näet sen olevan (yhä) käynnissä:

![AS_download_dependencies](../images/Building-the-App/036_GradleSyncing.png)

```{admonition} NEVER UPDATE GRADLE!
:class: warning

Android Studio saattaa suositella gradle-järjestelmän päivittämistä. **Älä koskaan päivitä gradlea!** Se aiheuttaa ongelmia.
```

Vain Windows-tietokoneet: saatat saada ilmoituksen, että Windows Defender on käynnissä. Napsauta **Automatically** ja vahvista; se nopeuttaa build-ajoa!

![Windows Defender](../images/Building-the-App/037_WindowsDefender.png)


Voit jättää gradle-synkronoinnin käyntiin ja jatkaa jo seuraaviin vaiheisiin.

(Building-APK-set-git-path-in-preferences)=
### Aseta Gitin polku Android Studion asetuksissa

Kerromme nyt Android Studiolle, mistä se löytää Gitin, jonka asensit [aiemmin](#install-git-if-you-dont-have-it).

* Vain Windows-käyttäjät: varmista, että olet käynnistänyt tietokoneesi uudelleen [Gitin asentamisen](#install-git-if-you-dont-have-it) jälkeen. Jos et ole, käynnistä se nyt uudelleen ja avaa Android Studio uudelleen

Avaa **Android Studion** vasemmasta yläkulmasta hamburger-valikko ja siirry kohtaan **File** > **Settings** (Windowsissa) tai **Android Studio** > **Preferences** (Macissa). Tämä avaa seuraavan ikkunan. Laajenna avattava valikko **Version Control** (1) napsauttamalla ja valitse **Git** (2)

![Version_control_Git](../images/Building-the-App/038_SettingsGit.png)

Tarkista napsauttamalla ”Test”-painiketta (1), löytääkö **Android Studio** automaattisesti oikean polun kohtaan **Path to Git executable**:

![Git Executable](../images/Building-the-App/039_GitTest.png)


Jos automaattinen asetus onnistuu, **Gitin** nykyinen versio näkyy polun vieressä.

   ![Git_version_displayed](../images/Building-the-App/039_GitTestSuccess.png)


Jos **git.exe**-tiedostoa ei löydy automaattisesti tai ”Test”-painikkeen napsauttaminen antaa virheen, voit joko
* kirjoittaa käsin polun, jonka tallensit [aiemmin](#BuildingAaps-steps-for-installing-git), tai
* napsauttaa kansiokuvaketta (1) ja siirtyä käsin hakemistoon, johon **git.exe** asennettiin [aiemmin](#BuildingAaps-steps-for-installing-git)
* Tarkista asetuksesi **Test**-painikkeella!

  ![Gitiä ei löydy](../images/Building-the-App/039_GitTestError.png)

(Building-APK-generate-signed-apk)=
### Rakenna AAPS:n ”allekirjoitettu” APK

```{admonition} Why does the AAPS app need to be "signed"?
:class: dropdown

Android vaatii, että jokainen sovellus on _allekirjoitettu_. Näin varmistetaan, että sen voi myöhemmin päivittää vain samasta luotetusta lähteestä, joka julkaisi alkuperäisen sovelluksen. Lisätietoa tästä aiheesta saat [tästä linkistä](https://developer.android.com/studio/publish/app-signing.html#generate-key). 

Meidän tarkoituksiimme tämä tarkoittaa vain sitä, että luomme allekirjoitustiedoston eli ”keystore”-tiedoston ja käytämme sitä, kun rakennamme **AAPS**-sovelluksen.
```


**Tärkeää: varmista ennen jatkamista, että gradle-synkronointi on päättynyt onnistuneesti!**


Avaa valikkorivi napsauttamalla vasemmassa yläkulmassa olevaa hamburger-valikkoa. Valitse **Build** (1) ja valitse sitten **Generate Signed App Bundle / APK** (2)

![APK:n rakentaminen](../images/Building-the-App/040_GenerateSignedAPK.png)

Valitse ”APK” (1) ”Android App Bundle” -vaihtoehdon sijaan ja napsauta ”Next” (2):

![APK bundlen sijaan](../images/Building-the-App/041_APK.png)

Varmista seuraavassa näytössä, että ”Module”-kohdan arvo on ”AndroidAPS.app” (1). ”.app”-osaa edeltävä osa on sen kansion nimi, johon kloonasit koodin.

(Building-APK-wearapk)=
```{admonition} INFORMATION!
:class: note
Jos haluat luoda APK:n kellollesi, sinun on nyt valittava AndroidAPS.wear!
```
![Create_key_store](../images/Building-the-App/042_CreateNewKey.png)

Napsauta ”Create new...” (2) aloittaaksesi keystoren luomisen.

```{admonition} INFORMATION!
:class: note
Keystore tarvitsee luoda vain kerran.
Jos olet rakentanut AAPS:n aiemmin, ÄLÄ luo uutta keystorea, vaan valitse nykyinen keystoresi ja kirjoita sen salasanat!
```

**_Huomautus:_** Keystore on tiedosto, johon sovelluksen allekirjoittamiseen tarvittavat tiedot tallennetaan. Se on salattu, ja tiedot on suojattu salasanoilla.

![Keystoren luominen](../images/Building-the-App/043_Keystore.png)

* Napsauta ”kansio”-symbolia (1) valitaksesi tietokoneeltasi polun keystorellesi.

  **Älä** käytä hakemistoa, johon tallensit lähdekoodisi, vaan jotain hakemistoa, jonka siirtäisit myös uudelle tietokoneelle.

```{admonition} WARNING!
:class: warning
Kirjaa itsellesi muistiin, mihin keystoresi on tallennettu. Tarvitset sitä, kun rakennat seuraavan AAPS-päivityksen!
```

* Valitse nyt yksinkertainen salasana (ja kirjaa se muistiin), kirjoita se salasanakenttään (2) ja vahvista se (2).

  Keystoren ja avaimen salasanojen ei tarvitse olla monimutkaisia. Jos kadotat salasanasi tulevaisuudessa, katso [AAPS:n uudelleenasennus (uusi keystore)](#reinstall-aaps).

```{warning}
**Vältä erikoismerkkejä salasanoissasi.** Käytä keystoren ja avaimen salasanoissa vain kirjaimia ja numeroita. Älä varsinkaan käytä merkkejä `$`, gravis (backtick), `"` tai `\`. Jos vaihdat myöhemmin [selainrakennukseen](#aaps-ci-option2) ja käytät tätä keystorea uudelleen, nämä merkit voivat saada allekirjoitusvaiheen epäonnistumaan, katso [Selainrakennuksen vianmääritys](#aaps-ci-password-special-characters).
```

* Avaimesi oletusalias (3) on ”key0”; jätä se ennalleen.

* Nyt tarvitset avaimellesi salasanan. Yksinkertaisuuden vuoksi voit halutessasi käyttää samaa salasanaa, jota käytit yllä keystorelle. Kirjoita salasana (4) ja vahvista se.

```{admonition} WARNING!
:class: warning
Kirjaa nämä salasanat muistiin! Tarvitset niitä, kun rakennat seuraavan AAPS-päivityksen!
```

* Voimassaoloaika on oletuksena 25 vuotta; jätä se ennalleen.

* Kirjoita etu- ja sukunimesi (5). Muita tietoja ei tarvitse lisätä, mutta voit lisätä niitä halutessasi (6–7).

* Jatka napsauttamalla ”OK” (8):


**Generate signed App Bundle or APK** -sivulla näkyy nyt keystoresi polku. Kirjoita nyt uudelleen Key Store -salasana (1) ja Key-salasana (2) ja valitse valintaruutu (3), jotta salasanat muistetaan. Näin sinun ei tarvitse kirjoittaa niitä uudelleen, kun rakennat APK:n seuraavan kerran (esim. kun päivität uuteen AAPS-versioon). Napsauta ”Next” (4):

![Muista salasanat](../images/Building-the-App/044_RememberPwd.png)


Valitse seuraavassa näytössä build-variantti ”fullRelease” (1) ja napsauta ”Create” (3). Muista kohdassa (2) näkyvä kohdekansio, koska löydät rakentamasi APK-tiedoston myöhemmin sieltä!

   ![Valitse build-variantti](../images/Building-the-App/045_BuildPath.png)

Android Studio rakentaa nyt **AAPS**-APK:n. Oikeassa alakulmassa näkyy ”Gradle Build running” (2). Prosessi vie jonkin aikaa tietokoneestasi ja internetyhteydestäsi riippuen, joten **ole kärsivällinen!** Jos haluat seurata build-ajon etenemistä, napsauta Android Studion alareunassa olevaa pientä vasaraa ”build” (1):

![Gradle käynnissä](../images/Building-the-App/046_BuildRunning.png)

Nyt voit seurata rakentamisen etenemistä:

![Android_Studio_building](../images/Building-the-App/047_BuildDetails.png)

Kun build-ajo on valmis, Android Studio näyttää tiedon ”BUILD SUCCESSFUL”. Saatat nähdä ponnahdusilmoituksen, jota napsauttamalla voit valita ”locate”. Jos et huomaa tätä, avaa Notifications napsauttamalla ilmoituskuvaketta (1) ja napsauta sitten **locate** (2):

![Build-ajo valmis](../images/Building-the-App/049_ReopenNotification.png)

**_Jos build-ajo ei onnistunut, katso osio [Android Studion vianmääritys](../GettingHelp/TroubleshootingAndroidStudio.md)._**

Napsauta Notifications-ruudussa sinistä linkkiä ”locate”:

![Buildin sijainnin etsiminen](../images/Building-the-App/048_BuildFinished.png) Tiedostonhallinta avautuu ja näyttää juuri rakentamasi APK-tiedoston.

   ![APK-tiedoston sijainti](../images/Building-the-App/050_LocateAPK.png)

Onnittelut! Nyt olet rakentanut **AAPS**-APK-tiedoston. Dokumentaation seuraavassa osiossa siirrät tämän tiedoston älypuhelimeesi.

```{tip}
Jos arvelet haluavasi käyttää tulevaisuudessa Android Wear -älykelloa, nyt on paras aika rakentaa AAPS Wear -APK, jotta se on varmasti synkronoitu AAPS-APK:si kanssa.
```

Siirry seuraavaan vaiheeseen: [**AAPS**:n siirtäminen ja asentaminen älypuhelimeen](../SettingUpAaps/TransferringAndInstallingAaps.md).



