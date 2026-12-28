(build-instructions-for-the-command-line)=

# Build da riga di comando

```{admonition} For users familiar with the command-line and git
:class: note

Il modo più semplice per creare AAPS è la [Build da browser](./BrowserBuild.md).
```

Testato con Fedora e Debian Linux; gli altri sistemi dovrebbero funzionare con pochi adattamenti.

## Requisiti

Controlla la versione minima di Java richiesta in [questa tabella](#Building-APK-recommended-specification-of-computer-for-building-apk-file). Installa il pacchetto OpenJDK adatto con il gestore di pacchetti del sistema. Per esempio in Debian i pacchetti hanno nomi come `openjdk-21-jdk`. Deve includere i programmi `javac` e `keytool`.

Scarica il pacchetto *Android Command line tools* dalla [pagina di Android Studio](https://developer.android.com/studio#command-line-tools-only). Android Studio non è necessario. Altre informazioni sull'installazione di questo pacchetto si trovano nella [documentazione di sdkmanager](https://developer.android.com/tools/sdkmanager). Dopo aver installato il pacchetto, devi impostare a mano due [variabili d'ambiente](https://developer.android.com/tools/variables): `ANDROID_HOME` e `PATH`. Infine esegui `sdkmanager --licenses` per terminare l'installazione.

## Creare AAPS con il Gradle wrapper

### 1. Genera un file keystore Java per firmare AAPS

Se hai già un file keystore per firmare AAPS, riusa quello.

```sh
keytool -genkeypair -v \
  -keystore aaps-keystore.jks \
  -alias aaps-key \
  -keyalg RSA \
  -keysize 4096 \
  -validity 20000
```

Ti serviranno il file keystore e la passphrase ogni volta che aggiorni AAPS.

### 2. Compila il file APK di AAPS

Clona il [repository git](https://github.com/nightscout/AndroidAPS) se non l'hai già clonato. AAPS usa il branch master per l'ultima versione stabile: assicurati di essere sul branch o sul tag che vuoi creare.

Esegui `./gradlew :app:assembleFullRelease` nel repository. Scarica da solo Gradle e le dipendenze, poi compila il codice. Quando la build riesce, dovresti avere un APK non firmato in `app/build/outputs/apk/full/release/app-full-release-unsigned.apk`. Dovrebbe aver installato anche il programma `apksigner` in `$ANDROID_HOME`. Aggiorna di nuovo il tuo `PATH`.

### 3. Crea un file APK firmato partendo da quello non firmato

<!-- Suggest building outside the git repo, to minimize risk of accidental APK commits -->

Vai nella tua cartella home e crea un file APK firmato:

```sh
apksigner sign \
  --ks path/to/aaps-keystore.jks \
  --ks-key-alias aaps-key \
  --out app-full-release-signed.apk \
  ./AndroidAPS/app/build/outputs/apk/full/release/app-full-release-unsigned.apk
```

Ora hai `app-full-release-signed.apk` pronto per l'installazione o l'aggiornamento.
