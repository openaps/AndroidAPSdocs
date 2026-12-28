(build-instructions-for-the-command-line)=

# Construirea din linia de comandă

```{admonition} For users familiar with the command-line and git
:class: note

Cea mai simplă opțiune de construire a AAPS este alternativa [Construirea în browser](./BrowserBuild.md).
```

Testat cu Fedora și Debian Linux; celelalte sisteme ar trebui să funcționeze cu ajustări minime.

## Cerințe

Consultați versiunea minimă necesară de Java în [acest tabel](#Building-APK-recommended-specification-of-computer-for-building-apk-file). Instalați pachetul OpenJDK potrivit, folosind managerul de pachete al sistemului. De exemplu, în Debian pachetele au nume precum `openjdk-21-jdk`. Trebuie să includă fișierele executabile `javac` și `keytool`.

Descărcați pachetul *Android Command line tools* de pe [pagina Android Studio](https://developer.android.com/studio#command-line-tools-only). Android Studio în sine nu este necesar. Mai multe informații despre instalarea acestui pachet găsiți în [documentația sdkmanager](https://developer.android.com/tools/sdkmanager). După instalarea pachetului, trebuie să setați manual două [variabile de mediu](https://developer.android.com/tools/variables): `ANDROID_HOME` și `PATH`. La final, rulați `sdkmanager --licenses` pentru a încheia instalarea.

## Construirea AAPS cu Gradle wrapper

### 1. Generați un fișier keystore Java pentru semnarea AAPS

Dacă aveți deja un fișier keystore pentru semnarea AAPS, refolosiți-l.

```sh
keytool -genkeypair -v \
  -keystore aaps-keystore.jks \
  -alias aaps-key \
  -keyalg RSA \
  -keysize 4096 \
  -validity 20000
```

Veți avea nevoie de fișierul keystore și de parola acestuia la fiecare actualizare a AAPS.

### 2. Compilați fișierul APK al AAPS

Clonați [depozitul git](https://github.com/nightscout/AndroidAPS), dacă nu este deja clonat. AAPS folosește ramura master pentru ultima versiune stabilă; asigurați-vă că vă aflați pe ramura/eticheta pe care vreți să o construiți.

Rulați `./gradlew :app:assembleFullRelease` în depozit. Comanda descarcă automat Gradle și dependențele, apoi compilează codul. Dacă construirea reușește, veți avea un APK nesemnat în `app/build/outputs/apk/full/release/app-full-release-unsigned.apk`. Ar trebui să se fi instalat și un fișier `apksigner` în `$ANDROID_HOME`. Actualizați din nou `PATH`.

### 3. Creați un fișier APK semnat pornind de la cel nesemnat

<!-- Suggest building outside the git repo, to minimize risk of accidental APK commits -->

Mergeți în directorul dumneavoastră principal (home) și creați un fișier APK semnat:

```sh
apksigner sign \
  --ks path/to/aaps-keystore.jks \
  --ks-key-alias aaps-key \
  --out app-full-release-signed.apk \
  ./AndroidAPS/app/build/outputs/apk/full/release/app-full-release-unsigned.apk
```

Acum aveți `app-full-release-signed.apk`, gata pentru instalare sau actualizare.
