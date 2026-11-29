# Creare l'app AAPS per Wear OS

L'app **AAPS** per uno smartwatch Wear OS (l'**apk Wear**, `aaps-wear-….apk`) è un file di installazione separato dall'app **AAPS** per il telefono. Ti servono entrambe: l'app sul telefono esegue il loop, l'app sull'orologio ne mostra i dati e può inviarle comandi. L'app per l'orologio si installa dal telefono, vedi [AAPS su smartwatch Wear OS](WearOsSmartwatch.md).

Le due app funzionano insieme solo se corrispondono:

- La **stessa versione di AAPS** sul telefono e sull'orologio.
- Lo **stesso keystore** usato per firmare entrambe le app.

Il modo più semplice per esserne sicuri è creare entrambe le app **nello stesso momento**, nella stessa build. La build da browser lo fa per te: ogni build produce insieme l'apk del telefono e l'apk Wear. Con Android Studio o da riga di comando, crei l'apk Wear come secondo passaggio, subito dopo l'apk del telefono.

```{note}
Usi già **AAPS** sul telefono, ma non hai l'apk Wear della stessa build? Crea di nuovo entrambe le app, con lo stesso keystore, e reinstalla anche l'app sul telefono. Un apk Wear creato mesi dopo, o con una versione diversa di Android Studio, difficilmente è compatibile con l'app sul telefono.
```

## Versioni di Wear OS supportate

**AAPS** funziona su orologi con **Wear OS 3.0, 3.2 o 3.5** (Android 11, API level 30) **o più recente** (Wear OS 4, 5 e 6). Gli orologi con Wear OS 2 non sono supportati.

```{warning}
I quadranti di AAPS sono disponibili per smartwatch Wear OS con API level da 30 a 33 (Wear OS 3.0, 3.2, 3.5 e 4).<br>
Le versioni più recenti di Wear OS rovinano via via i quadranti di AAPS: vedi [Modifiche ai quadranti di Wear OS](#wearos-watchface-changes) e le [limitazioni di Wear OS 5](#BuildingAapsWearOs-WearOS5).
```

(building-aaps-wear-os-method)=

## Ottenere l'apk Wear con il tuo metodo di build

Segui la sezione del metodo che usi per [creare AAPS](../SettingUpAaps/BuildingAaps.md).

(building-aaps-wear-os-browser)=

### Build da browser (consigliata)

**Non devi fare nulla di più.** Ogni build da browser produce due file, dallo stesso codice e con lo stesso keystore:

- `aaps-….apk`: l'app per il telefono.
- `aaps-wear-….apk`: l'app per l'orologio.

L'apk Wear segue la [variante](#browserbuild-variant) che hai scelto per la build: `fullRelease` dà l'app **AAPS Wear**, `aapsclientRelease` l'app **AAPSClient Wear**, `pumpcontrolRelease` l'app **PumpControl Wear**. Ogni app Wear comunica solo con la sua app corrispondente sul telefono.

Dove trovare l'apk Wear:

- **AAPS Builder**: nella pagina della build, scorri in basso fino ad **Artifacts** (file prodotti) e scarica `aaps-wear-….apk` accanto all'app del telefono, come mostrato in [Passo 5 – Installa l'app sul telefono](#aaps-builder-step5). Scaricalo sul telefono che esegue **AAPS** se installi l'app dell'orologio dal telefono (Wear Installer 2 o Easy Fire Tools), oppure sul computer se usi ADB.

  ![Artifacts con le app per il telefono e per l'orologio](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

- **Fork con Google Drive**: apri il tuo Google Drive, la cartella `AAPS`, poi la cartella della versione che hai creato. Contiene l'apk del telefono e l'apk Wear, vedi [Build da browser – Passo 4: Crea l'APK](#github-build-apk).

  ![Posizione su Google Drive](../images/update/CI/GitHubActions5.png)

Conserva l'apk Wear insieme all'apk del telefono nei tuoi backup. Con **AAPS Builder**, i file restano sulla pagina della build solo per 14 giorni.

Poi: installa l'apk Wear sull'orologio, vedi [AAPS su smartwatch Wear OS](WearOsSmartwatch.md).

(building-aaps-wear-os-android-studio)=

### Android Studio

L'apk Wear si crea come l'apk del telefono, con una seconda build firmata. Fallo subito dopo l'apk del telefono, con la stessa versione di Android Studio e lo stesso keystore.

- Segui le istruzioni di [Build con Android Studio](../SettingUpAaps/ComputerBuild.md).
- Quando arrivi alla [selezione del modulo](#Building-APK-wearapk) in "Crea l'apk firmato di AAPS", assicurati di selezionare **`AndroidAPS.wear`**.

![Modulo Wear](../images/Building-the-App/wear_build1.png)

Seleziona "**fullRelease**" per generare il file apk Wear di **AAPS**.

![Modulo Wear](../images/Building-the-App/wear_build2.png)

Se preferisci, dal menu a discesa puoi creare invece **“pumpcontrolRelease”**: ti permette di controllare il micro a distanza, ma senza il loop.

Poi: installa l'apk Wear sull'orologio, vedi [AAPS su smartwatch Wear OS](WearOsSmartwatch.md).

(building-aaps-wear-os-troubleshooting)=

#### Risoluzione problemi della build con Android Studio

Durante la creazione dell'app **AAPS** completa (e in realtà di qualsiasi app firmata), Android Studio genera un file .json nella stessa cartella. Questo causa poi errori di [modifiche non committate](#troubleshooting_androidstudio-uncommitted-changes) quando provi a creare la app firmata successiva, come l'app Wear di **AAPS**. Il modo più rapido per risolvere è andare nella cartella in cui è stata creata l'app AAPS completa. La tua cartella è probabilmente simile a questa:

`C:\Users\Your Name\AndroidStudioProjects\AndroidAPS\app\full\release.`

Elimina il file .json che non serve, oppure spostalo fuori dalla cartella. Poi prova di nuovo a creare l'app Wear di **AAPS**. Se non funziona, la [guida alla risoluzione dei problemi](../GettingHelp/TroubleshootingAndroidStudio.md) più dettagliata ti aiuta a individuare il file che causa il problema. Potrebbe essere anche il tuo file keystore.

(building-aaps-wear-os-cli)=

### Riga di comando

Segui [Build da riga di comando](../SettingUpAaps/CLIBuild.md) e ripeti i passaggi di compilazione e firma per il modulo `wear`, con lo stesso keystore:

```sh
./gradlew :wear:assembleFullRelease
```

L'apk Wear non firmato viene scritto in `wear/build/outputs/apk/full/release/`. Firmalo con `apksigner` esattamente come l'apk del telefono, poi installalo sull'orologio, vedi [AAPS su smartwatch Wear OS](WearOsSmartwatch.md).
