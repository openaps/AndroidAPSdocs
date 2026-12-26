# Construirea aplicației AAPS Wear

Aplicația **AAPS** pentru un ceas inteligent Wear OS (**apk-ul Wear**, `aaps-wear-….apk`) este un fișier de instalare separat de aplicația **AAPS** pentru telefon. Aveți nevoie de ambele: aplicația de pe telefon rulează bucla, iar aplicația de pe ceas îi afișează datele și îi poate trimite comenzi. Aplicația de pe ceas se instalează de pe telefon, consultați [Configurarea AAPS pe ceasul dumneavoastră Wear OS](WearOsSmartwatch.md).

Cele două aplicații funcționează împreună doar dacă se potrivesc:

- **Aceeași versiune AAPS** pe telefon și pe ceas.
- **Același keystore** folosit pentru semnarea ambelor aplicații.

Cel mai simplu mod de a vă asigura de acest lucru este să construiți ambele aplicații **în același timp**, în aceeași construire. Construirea în browser face acest lucru pentru dumneavoastră: fiecare construire produce împreună apk-ul pentru telefon și apk-ul Wear. Cu Android Studio sau din linia de comandă, construiți apk-ul Wear ca al doilea pas, imediat după apk-ul pentru telefon.

```{note}
Folosiți deja **AAPS** pe telefon, dar nu aveți apk-ul Wear din aceeași construire? Construiți din nou ambele aplicații, cu același keystore, și reinstalați și aplicația de pe telefon. Un apk Wear construit cu luni mai târziu sau cu o altă versiune de Android Studio este puțin probabil să fie compatibil cu aplicația de pe telefon.
```

## Versiuni Wear OS acceptate

**AAPS** funcționează pe ceasuri cu **Wear OS 3.0, 3.2 sau 3.5** (Android 11, nivel API 30) **sau mai nou** (Wear OS 4, 5 și 6). Ceasurile cu Wear OS 2 nu sunt acceptate.

```{warning}
Cadranele AAPS sunt disponibile pentru ceasurile inteligente Wear OS cu nivel API 30 până la 33 (Wear OS 3.0, 3.2, 3.5 și 4).<br>
Versiunile mai noi de Wear OS strică treptat cadranele AAPS — consultați [Modificările cadranelor în Wear OS](#wearos-watchface-changes) și [Limitările Wear OS 5](#BuildingAapsWearOs-WearOS5).
```

(building-aaps-wear-os-method)=

## Obținerea apk-ului Wear cu metoda dumneavoastră de construire

Urmați secțiunea pentru metoda pe care o folosiți la [construirea AAPS](../SettingUpAaps/BuildingAaps.md).

(building-aaps-wear-os-browser)=

### Construirea în browser (recomandat)

**Nu aveți nimic suplimentar de făcut.** Fiecare construire în browser produce două fișiere din aceeași sursă și cu același keystore:

- `aaps-….apk`: aplicația pentru telefon.
- `aaps-wear-….apk`: aplicația pentru ceas.

Apk-ul Wear urmează [varianta](#browserbuild-variant) pe care ați selectat-o pentru construire: `fullRelease` oferă aplicația **AAPS Wear**, `aapsclientRelease` aplicația **AAPSClient Wear**, `pumpcontrolRelease` aplicația **PumpControl Wear**. Fiecare aplicație Wear comunică doar cu aplicația corespunzătoare de pe telefon.

Unde găsiți apk-ul Wear:

- **AAPS Builder**: pe pagina de construire, derulați în jos la **Artifacts** (artefacte) și descărcați `aaps-wear-….apk` de lângă aplicația pentru telefon, cum se arată în [Pasul 5 – Instalați aplicația pe telefon](#aaps-builder-step5). Descărcați-l pe telefonul pe care rulează **AAPS** dacă instalați aplicația de ceas de pe telefon (Wear Installer 2 sau Easy Fire Tools), sau pe computerul dumneavoastră dacă folosiți ADB.

  ![Artifacts cu aplicațiile pentru telefon și ceas](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

- **Fork cu Google Drive**: deschideți Google Drive, dosarul `AAPS`, apoi dosarul versiunii pe care ați construit-o. Conține apk-ul pentru telefon și apk-ul Wear, consultați [Pasul 4 – Construirea APK-ului](#github-build-apk).

  ![Locația în Google Drive](../images/update/CI/GitHubActions5.png)

Păstrați apk-ul Wear împreună cu apk-ul pentru telefon în copiile de rezervă. Cu **AAPS Builder**, fișierele rămân pe pagina de construire doar 14 zile.

Următorul pas: instalați apk-ul Wear pe ceas, consultați [Configurarea AAPS pe ceasul dumneavoastră Wear OS](WearOsSmartwatch.md).

(building-aaps-wear-os-android-studio)=

### Android Studio

Apk-ul Wear se construiește ca apk-ul pentru telefon, printr-o a doua construire semnată. Faceți acest lucru imediat după apk-ul pentru telefon, cu aceeași versiune de Android Studio și același keystore.

- Urmați instrucțiunile pentru [Construirea în Android Studio](../SettingUpAaps/ComputerBuild.md).
- Când ajungeți la [selectarea modulului](#Building-APK-wearapk) în „Construirea apk-ului AAPS semnat”, asigurați-vă că selectați **`AndroidAPS.wear`**.

![Modulul Wear](../images/Building-the-App/wear_build1.png)

Selectați „**fullRelease**” pentru a genera fișierul apk **AAPS** Wear.

![Modulul Wear](../images/Building-the-App/wear_build2.png)

Dacă preferați, puteți construi în schimb **„pumpcontrolRelease”** din meniul derulant, care vă permite doar controlul de la distanță al pompei, fără funcționarea în buclă.

Următorul pas: instalați apk-ul Wear pe ceas, consultați [Configurarea AAPS pe ceasul dumneavoastră Wear OS](WearOsSmartwatch.md).

(building-aaps-wear-os-troubleshooting)=

#### Depanarea construirii cu Android Studio

În timpul construirii aplicației **AAPS** complete (și, de fapt, a oricărei aplicații semnate), Android Studio generează un fișier .json în același dosar. Acest lucru provoacă apoi erori legate de [modificări necomise](#troubleshooting_androidstudio-uncommitted-changes) atunci când încercați să construiți următoarea aplicație semnată, de exemplu aplicația **AAPS** Wear. Cel mai rapid mod de a rezolva problema este să mergeți la dosarul în care a fost construită aplicația AAPS completă; dosarul dumneavoastră arată probabil cam așa:

`C:\Users\Your Name\AndroidStudioProjects\AndroidAPS\app\full\release.`

Ștergeți fișierul .json care nu este necesar sau mutați-l în afara dosarului. Apoi încercați din nou să construiți aplicația **AAPS** Wear. Dacă nu funcționează, [ghidul de depanare](../GettingHelp/TroubleshootingAndroidStudio.md) mai detaliat vă va ajuta să identificați fișierul exact care cauzează problema; acesta poate fi chiar fișierul dumneavoastră keystore.

(building-aaps-wear-os-cli)=

### Linia de comandă

Urmați [Instrucțiuni de construire din linia de comandă](../SettingUpAaps/CLIBuild.md) și repetați pașii de construire și semnare pentru modulul `wear`, cu același keystore:

```sh
./gradlew :wear:assembleFullRelease
```

Apk-ul Wear nesemnat este scris în `wear/build/outputs/apk/full/release/`. Semnați-l cu `apksigner` exact ca apk-ul pentru telefon, apoi instalați-l pe ceas, consultați [Configurarea AAPS pe ceasul dumneavoastră Wear OS](WearOsSmartwatch.md).
