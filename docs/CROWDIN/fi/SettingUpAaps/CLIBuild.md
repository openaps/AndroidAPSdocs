(build-instructions-for-the-command-line)=

# Rakentaminen komentorivillä

```{admonition} For users familiar with the command-line and git
:class: note

Helpoin tapa rakentaa AAPS on [selainrakennus](./BrowserBuild.md).
```

Testattu Fedora- ja Debian-Linuxilla; muiden järjestelmien pitäisi toimia pienin muutoksin.

## Vaatimukset

Tarkista vaadittu Java-vähimmäisversio [tästä taulukosta](#Building-APK-recommended-specification-of-computer-for-building-apk-file). Asenna sopiva OpenJDK-paketti järjestelmän paketinhallinnalla. Esimerkiksi Debianissa paketin nimi on muotoa `openjdk-21-jdk`. Siinä pitäisi olla mukana ohjelmat `javac` ja `keytool`.

Lataa *Android Command line tools* -paketti [Android Studion sivulta](https://developer.android.com/studio#command-line-tools-only). Itse Android Studiota ei tarvita. Lisätietoja paketin asentamisesta löytyy [sdkmanager-ohjeista](https://developer.android.com/tools/sdkmanager). Kun paketti on asennettu, aseta käsin kaksi [ympäristömuuttujaa](https://developer.android.com/tools/variables): `ANDROID_HOME` ja `PATH`. Viimeistele asennus lopuksi komennolla `sdkmanager --licenses`.

## AAPS:n rakentaminen Gradle wrapperilla

### 1. Luo Java-keystore-tiedosto AAPS:n allekirjoittamista varten

Jos sinulla on jo keystore-tiedosto AAPS:n allekirjoittamiseen, käytä sitä uudelleen.

```sh
keytool -genkeypair -v \
  -keystore aaps-keystore.jks \
  -alias aaps-key \
  -keyalg RSA \
  -keysize 4096 \
  -validity 20000
```

Tarvitset keystore-tiedoston ja sen tunnuslauseen aina, kun päivität AAPS:n.

### 2. AAPS:n APK-tiedoston kääntäminen

Kloonaa [git-repositorio](https://github.com/nightscout/AndroidAPS), jos et ole vielä kloonannut sitä. AAPS käyttää master-haaraa uusimmalle vakaalle versiolle; varmista, että olet haarassa tai tagissa, jonka haluat rakentaa.

Suorita repositoriossa komento `./gradlew :app:assembleFullRelease`. Se lataa automaattisesti Gradlen ja riippuvuudet ja kääntää sitten koodin. Kun build-ajo onnistuu, sinulla pitäisi olla allekirjoittamaton APK polussa `app/build/outputs/apk/full/release/app-full-release-unsigned.apk`. Sen pitäisi myös olla asentanut `apksigner`-ohjelman hakemistoon `$ANDROID_HOME`. Päivitä `PATH` uudelleen.

### 3. Allekirjoitetun APK-tiedoston luominen allekirjoittamattomasta

<!-- Suggest building outside the git repo, to minimize risk of accidental APK commits -->

Siirry kotihakemistoosi ja luo allekirjoitettu APK-tiedosto:

```sh
apksigner sign \
  --ks path/to/aaps-keystore.jks \
  --ks-key-alias aaps-key \
  --out app-full-release-signed.apk \
  ./AndroidAPS/app/build/outputs/apk/full/release/app-full-release-unsigned.apk
```

Nyt sinulla on `app-full-release-signed.apk` valmiina asennettavaksi tai päivitykseksi.
