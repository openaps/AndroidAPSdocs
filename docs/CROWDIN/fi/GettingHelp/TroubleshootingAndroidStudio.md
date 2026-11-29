(troubleshooting_androidstudio-troubleshooting-android-studio)=

# Android Studion vianmääritys

```{contents} List of common issues
:depth: 2
:local: true
```

(troubleshooting_androidstudio-lost-keystore)=
## Kadonnut keystore
Jos olet kadottanut keystoresi tai sen salasanan, uudella keystorella allekirjoitettu apk ei voi päivittää nykyistä **AAPS**:ääsi: sinun on poistettava se ja asennettava uudelleen. Katso [AAPS:n uudelleenasennus (uusi keystore)](#reinstall-aaps).

## Gradle Sync failed (Gradle-synkronointi epäonnistui)
Gradle Sync voi epäonnistua monesta syystä. Kun saat ilmoituksen ”gradle sync failed”, avaa Android Studion alareunasta ”Build”-välilehti (1) ja tarkista, mikä virheilmoitus (2) näkyy.

![Gradle Failed](../images/studioTroubleshooting/07_GradleSyncFailed2.png)

```{contents} Likely reasons for gradle sync failures are:
:depth: 1
:local: true
```

*Tärkeää*: Kun olet noudattanut omaa ongelmaasi koskevia ohjeita, sinun on käynnistettävä [Gradle-synkronointi](#gradle-resync) uudelleen.

(troubleshooting_androidstudio-uncommitted-changes)=
### Uncommitted changes (commitoimattomat muutokset)

Jos saat tällaisen virheilmoituksen:

![Gradle Uncommitted Changes](../images/studioTroubleshooting/02_GradleUncommitedChanges.png)

```
Build file 'C:\Data\50-Android\AndroidAPS\app\build.gradle.kts' line: 243

There are uncommitted changes.
Kloonaa lähdekoodi uudelleen wikin ohjeiden mukaan äläkä salli Gradle-päivitystä
```

#### Vaihe 1 – Tarkista Git-asennus
  * Avaa Android Studion alareunasta pääte-välilehti (terminal) (1), kopioi seuraava teksti ja liitä tai kirjoita se päätteeseen (2).
    ```
    git --version
    ```

    ![Gradle, Git-versio](../images/studioTroubleshooting/03_GitVersion.png)

    Huomautus: sanojen git ja version välissä on välilyönti ja kaksi yhdysmerkkiä!

  * Sinun pitäisi saada ilmoitus siitä, mikä Git-versio on asennettu, kuten yllä olevassa kuvakaappauksessa näkyy. Siirry tässä tapauksessa [vaiheeseen 2](#troubleshooting-android-studio-check-for-uncommitted-changes).

  * Jos saat ilmoituksen
    ```
    Git: command not found
    ```
    Git-asennuksesi ei ole kunnossa.

  * [Tarkista Git-asennus](#BuildingAaps-steps-for-installing-git)

  * Jos käytät Windowsia ja Git on juuri asennettu, käynnistä tietokone uudelleen, jotta Git on asennuksen jälkeen käytettävissä kaikkialla

  * Jos Git on asennettu, olet käynnistänyt tietokoneen uudelleen (Windowsissa) eikä Gitiä silti löydy:

  * Etsi tietokoneeltasi tiedosto ”git.exe”.

    Ota itsellesi muistiin, mihin hakemistoon se on tallennettu.

  * Avaa Windowsin ympäristömuuttujat (Environment variables), valitse muuttuja ”PATH” ja napsauta Edit. Lisää hakemisto, josta löysit Git-asennuksesi.

  * Tallenna ja sulje.

  * Käynnistä Android Studio uudelleen.

(troubleshooting-android-studio-check-for-uncommitted-changes)=
#### Vaihe 2: Tarkista commitoimattomat muutokset (uncommitted changes).

  * Avaa Android Studiossa vasemmalta puolelta ”Commit”-välilehti (1). ![Commit-välilehti: Uncommitted changes](../images/studioTroubleshooting/04_CommitTabWithChanges.png)
  * Näet joko kohdan ”Changes” (vanhemmissa Android Studion versioissa ”Default changeset”) (2) tai ”Unversioned Files” (3):

    * Jos näet kohdan ”Changes”, olet luultavasti päivittänyt Gradlen tai muuttanut vahingossa joidenkin tiedostojen sisältöä.

    * Napsauta hiiren kakkospainikkeella kohtaa ”Changes” ja valitse ”Rollback…” (1)

      ![Commit-välilehti: Rollback changes](../images/studioTroubleshooting/05_CommitTabRollback.png)

    * Tiedostot haetaan uudelleen Git-palvelimelta. Jos Commit-välilehdellä ei ole muita muutoksia, siirry [vaiheeseen 3](#gradle-resync).

  * Jos näet kohdan ”Unversioned Files”, olet ehkä vahingossa tallentanut tiedostoja lähdekoodihakemistoosi. Ne voivat olla tärkeitä tiedostoja, kuten keystore-tiedostosi, joka pitäisi siirtää muualle. Jos et tiedä, mitä nämä tiedostot ovat, etkä ole luonut niitä itse, voit poistaa ne.

    * Siirrä tiedosto tietokoneesi tavallisella tiedostonhallinnalla turvalliseen paikkaan (tai leikkaa ja liitä se sinne).

    * Palaa Android Studioon ja napsauta Commit-välilehden Refresh-painiketta (4) varmistaaksesi, ettei tiedosto ole enää **AAPS**-hakemistossa.

      Jos Commit-välilehdellä ei ole muita muutoksia, siirry [vaiheeseen 3](#gradle-resync).


#### Vaihe 3: Synkronoi Gradle uudelleen (taas)

Noudata ohjeita kohdassa [Gradle Resync](#gradle-resync).

### Git Pull Failed - Please tell me who you are

Jos näet tämän ilmoituksen, Git tarvitsee tiedon siitä, kuka olet.

![Gitin tunnistautuminen](../images/studioTroubleshooting/164_Git_Identify.png)

Avaa pääte (terminal) ja kirjoita seuraavat kaksi komentoa peräkkäin.

```
git config --global user.name "Your name here"
git config --global user.email your.email@here.com
```

Nimesi on kirjoitettava lainausmerkkien väliin.

![Gitin tunnistautumisen korjaus](../images/studioTroubleshooting/164_Git_Identify2.png)

(troubleshooting_androidstudio-android-gradle-plugin-requires-java-11-to-run)=

(incompatible-gradle-jvm)=
### Incompatible Gradle JVM (yhteensopimaton Gradle JVM)

![Incompatible Gradle JVM (yhteensopimaton Gradle JVM)](../images/studioTroubleshooting/160_InkompatibelAndroidGradleJVM.png)

```
Your build is currently configured to use incompatible Java 21.0.3 and Gradle 8.2.
Cannot sync the project.

We recommend upgrading to Gradle version 8.9.

The minimum compatible Gradle version is 8.5.

The maximum compatible Gradle JVM version is 19.
```

Tai:

```
Cause: error: invalid source release: 21
```

Jos saat yllä olevan virheilmoituksen, sinun on ladattava oikea JVM-versio ennen kuin voit yrittää rakentaa uudelleen:

1.  Tarkista [vaatimustaulukosta](#Building-APK-recommended-specification-of-computer-for-building-apk-file), mitä JVM-versiota rakentamasi **AAPS**-versio tarvitsee, ja kirjaa se muistiin.

2. Avaa Gradle-näkymä napsauttamalla Android Studion oikeassa reunassa olevaa norsua (1), avaa asetukset (2) ja valitse **Gradle Settings** (3):

![Avaa Gradle Settings](../images/studioTroubleshooting/161_GradleSettings.png)

3.  Tarkista **Gradle JDK** -kentästä, onko oikea versio valittuna (1). Jos ei ole, napsauta kenttää ja katso, onko versio jo luettelossa. Alla olevassa esimerkissä JVM 21:n nimenä on ”jbr-21”. Jos löydät sen, valitse se, ja olet valmis. Jos sitä ei ole, valitse **Download JDK** (2).


![Valitse Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)

4. Valitse kohdassa Version (1) **AAPS**-versiosi vaatima JDK (se, jonka kirjasit muistiin vaatimustaulukkoa tarkistaessasi). Valitse kohdassa Vendor (2) mikä tahansa toimittaja. Location (3): älä muuta. Napsauta **Download** (4).

![Valitse JDK 17](../images/studioTroubleshooting/163_JDKSelection.png)

5.  Sulje **Settings**-ikkuna valitsemalla **OK**.
6. Nyt sinun on käynnistettävä Gradle Sync uudelleen. Noudata ohjeita kohdassa [Gradle Resync](#gradle-resync).

(incompatible-version-of-android-gradle-plugin)=
### Incompatible version of Android Gradle plugin (Android Gradle -lisäosan yhteensopimaton versio)

  Jos saat seuraavan virheilmoituksen

`The project is using an incompatible version (AGP x.x.x) of the Android Gradle plugin. Latest supported version is AGP x.x.x`

  ![Incompatible version of Android Gradle plugin (Android Gradle -lisäosan yhteensopimaton versio)](../images/studioTroubleshooting/15_InkompatibelAndroidGradlePlugin.png)

  Käytät vanhentunutta Android Studion versiota. Valitse valikosta Help > Check for updates ja asenna kaikki löytyvät Android Studion ja sen lisäosien päivitykset.

(troubleshooting_androidstudio-could-not-resolve-no-cached-version)=
### Could not resolve/No cached version

  Saatat saada tämän virheilmoituksen:

![Could not resolve... No cached version](../images/studioTroubleshooting/08_NoCachedVersion.png)

  * Avaa oikealta puolelta Gradle-välilehti (1).

    Varmista, että kohdassa (2) näkyvä painike *EI* ole valittuna.

    ![Gradle Offline Mode](../images/studioTroubleshooting/10_GradleOfflineMode.png)

  * Nyt sinun on käynnistettävä [Gradle Resync](#gradle-resync)

(troubleshooting_androidstudio-unable-to-start-daemon-process)=
### Unable to start daemon process

  Jos näet alla olevan kaltaisen virheilmoituksen, käytät luultavasti 32-bittistä Windows 10 -järjestelmää. Android Studio 3.5.1 ja uudemmat eivät tue tätä, eivätkä **AAPS**:n kehittäjät valitettavasti voi asialle mitään!

  Verkosta löytyy tietoa siitä, miten selvität, onko käyttöjärjestelmäsi 32- vai 64-bittinen, esim. [tämä sivu](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d).

  ![Kuvakaappaus: Unable to start daemon process](../images/studioTroubleshooting/AndroidStudioWin10_32bitError.png)

(gradle-resync)=
### Gradle Resync

  Jos näet edelleen ilmoituksen, että Gradle-synkronointi epäonnistui, valitse nyt linkki **Try again** (1). ![Gradle Sync Failed Mode](../images/studioTroubleshooting/01_GradleSyncFailed.png)


  Jos ilmoitus ei enää näy, voit silti käynnistää tämän käsin:

  * Avaa Gradle-välilehti (1) Android Studion oikeasta reunasta.

    ![Gradle Reload](../images/studioTroubleshooting/06_GradleResyncManually.png)

  * Napsauta hiiren kakkospainikkeella AAPS (2)

  * Napsauta ”Reload Gradle Project” (3)

## Generate Signed APK generated successfully with 0 build variants

Kun luot allekirjoitetun apk:n, saatat saada ilmoituksen, että luonti onnistui, mutta luotiin ”0 build variants”:

![APK luotu 0 build-variantilla](../images/studioTroubleshooting/14_BuildWith0Variants.png)

Tämä on väärä varoitus. Tarkista hakemisto, jonka valitsit luontia varten kohtaan ”Destination folder” (vaihe [Generate Signed APK](#Building-APK-generate-signed-apk)), niin löydät luodun apk:n sieltä!


## Sovellus luotiin, mutta kääntäjä/Kotlin antoi varoituksia

Jos build-ajo onnistui, mutta saat kääntäjän tai Kotlinin varoituksia (keltainen tai sininen huutomerkki), voit vain ohittaa nämä varoitukset.

 ![Gradle valmistui varoituksin](../images/studioTroubleshooting/13_BuildWithWarnings.png)

Apk:si rakennettiin onnistuneesti, ja sen voi siirtää puhelimeesi!


## AAPS ei saa CGM-tietoja

* Jos käytät muokattua (patched) Dexcom G6 -sovellusta: tämä sovellus on vanhentunut. Käytä sen sijaan [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)-sovellusta.

* Jos käytät xDripiä: tunnista vastaanotin (Identify receiver) [xDripin asetussivulla](#xdrip-identify-receiver) kuvatulla tavalla.


## Apk ei asennu

![puhelimen sovellusta ei asennettu](../images/studioTroubleshooting/Update_AppNotInstalled.png)

* Varmista, että olet siirtänyt tiedoston ”app-full-release.apk” puhelimeesi.
* Tämä virhe tarkoittaa yleensä, että uusi apk on allekirjoitettu eri keystorella kuin asennettu **AAPS**. Jos sinulla on vielä aiempi keystoresi, valitse se ja rakenna uudelleen. Muussa tapauksessa katso [AAPS:n uudelleenasennus (uusi keystore)](#reinstall-aaps).
* Jos puhelimessasi näkyy ”App not installed”, toimi näin:

1. [Vie asetukset](../Maintenance/ExportImportSettings.md) (puhelimeesi jo asennetussa AAPS-versiossa)
2. Poista **AAPS** puhelimestasi.
3. Kytke lentokonetila päälle ja Bluetooth pois.
4. Asenna uusi versio (”app-full-release.apk”)
5. [Asetusten tuonti](../Maintenance/ExportImportSettings.md)
6. Kytke Bluetooth takaisin päälle ja lentokonetila pois

## Apk asentui, mutta versio on vanha

Jos rakensit sovelluksen onnistuneesti, siirsit sen puhelimeesi ja asensit sen onnistuneesti, mutta versionumero pysyy samana, olet ehkä unohtanut [päivittää paikallisen kopiosi](#Update-to-new-version-update-your-local-copy)

## Mikään yllä olevista ei auttanut

Jos mikään yllä olevista vinkeistä ei auttanut, voit harkita apk:n rakentamista alusta alkaen:

1. [Vie asetukset](../Maintenance/ExportImportSettings.md) (puhelimeesi jo asennetussa AAPS-versiossa)

2. Pidä avaimen salasana (key password) ja keystoren salasana (key store password) valmiina.

    Tai käytä vain uutta keystorea.

3. Rakenna apk alusta alkaen [tässä](#Building-APK-download-AAPS-code) kuvatulla tavalla.

4. Kun olet rakentanut apk:n onnistuneesti, poista puhelimessasi oleva apk, siirrä uusi apk puhelimeesi ja asenna se.
5. [Tuo asetukset](../Maintenance/ExportImportSettings.md) uudelleen, jotta tehtäväsi ja asetuksesi palautuvat.
6. Tarkista akun optimoinnin asetukset ja kytke optimointi taas pois.

## Pahin mahdollinen tilanne

Jos yllä oleva ei ratkaise build-ongelmaasi, voit kokeilla poistaa Android Studion kokonaan ja rakentaa kaiken alusta alkaen.  Jotkut käyttäjät ovat huomanneet, että tämä voi ratkaista build-ongelman.  Kun poistat Android Studion, älä poista Androidin käyttäjäasetuksia ja **varmista, että poistat kaikki Android Studioon liittyvät tiedostot.** Jos et poista Android Studiota kokonaan kaikkine piilotiedostoineen, poistaminen voi aiheuttaa uusia ongelmia nykyisten ratkaisemisen sijaan. Ohjeita täydelliseen poistoon löytyy verkosta, esim.

[https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10](https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10).

Asenna Android Studio alusta alkaen [tässä](#Building-APK-install-android-studio) kuvatulla tavalla.
