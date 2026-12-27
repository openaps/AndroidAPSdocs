(troubleshooting_androidstudio-troubleshooting-android-studio)=

# Depanare Android Studio

```{contents} List of common issues
:depth: 2
:local: true
```

(troubleshooting_androidstudio-lost-keystore)=
## Keystore pierdut
Dacă ați pierdut keystore-ul sau parola acestuia, un apk semnat cu un keystore nou nu poate actualiza **AAPS** existent: trebuie să îl dezinstalați și să îl reinstalați. Consultați [Reinstalarea AAPS cu un keystore nou](#reinstall-aaps).

## Sincronizare Gradle eșuată
Gradle Sync poate eșua din mai multe motive. Când primiți un mesaj care spune că „gradle sync failed”, deschideți fila „Build” (1) din partea de jos a Android Studio și verificați ce mesaj de eroare (2) este afișat.

![Gradle eșuat](../images/studioTroubleshooting/07_GradleSyncFailed2.png)

```{contents} Likely reasons for gradle sync failures are:
:depth: 1
:local: true
```

*Important*: După ce ați urmat instrucțiunile pentru problema specifică, trebuie să declanșați din nou [sincronizare Gradle](#gradle-resync).

(troubleshooting_androidstudio-uncommitted-changes)=
### Modificări necomise

Dacă primiți un mesaj de eroare ca acesta:

![Modificări neangajate în Gradle](../images/studioTroubleshooting/02_GradleUncommitedChanges.png)

```
Construiți fișierul 'C:\Data\50-Android\AndroidAPS\app\build.gradle.ktss: 243

Există modificări neangajate.
Clonați din nou sursele, așa cum este descris în wiki, și nu permiteți actualizarea gradle
```

#### Pasul 1 - Verificați instalarea git
  * Deschideți fila terminal (1) din partea de jos a Android Studio, copiați următorul text și lipiți-l sau tastați-l în terminal (2).
    ```
    git --version
    ```

    ![Versiunea Git în Gradle](../images/studioTroubleshooting/03_GitVersion.png)

    Notă: Între Git și version există un spațiu și două cratime!

  * Trebuie să primiți un mesaj care spune ce versiune Git este instalată, așa cum vedeți în captura de ecran de mai sus. În acest caz, mergeți la [Pasul 2](#troubleshooting-android-studio-check-for-uncommitted-changes).

  * Dacă primiți un mesaj care spune
    ```
    Git: comanda nu a fost găsită
    ```
    instalarea dumneavoastră Git nu este corectă.

  * [Verificarea instalării git](#BuildingAaps-steps-for-installing-git)

  * Dacă folosiți Windows și Git tocmai a fost instalat, ar trebui să reporniți computerul pentru ca Git să fie disponibil global după instalare

  * Dacă Git este instalat, ați repornit computerul (pe Windows) și Git tot nu poate fi găsit:

  * Căutați pe computer un fișier „git.exe”.

    Notați-vă în ce director este salvat.

  * Mergeți la variabilele de mediu (Environment variables) din Windows, selectați variabila „PATH” și apăsați „Edit”. Adăugați directorul în care ați găsit instalarea Git.

  * Salvați și închideți.

  * Reporniți Android Studio.

(troubleshooting-android-studio-check-for-uncommitted-changes)=
#### Pasul 2: Verificați dacă există modificări neangajate.

  * În Android Studio, deschideți fila 'Commit' (1) în partea stângă. ![Fila Commit: modificări neangajate](../images/studioTroubleshooting/04_CommitTabWithChanges.png)
  * Puteți vedea fie „Changes” (numit „Default changeset” în versiunile mai vechi de Android Studio) (2), fie „Unversioned Files” (3):

    * La „Changes”, probabil ați actualizat „Gradle” sau ați modificat din greșeală conținutul unor fișiere.

    * Faceți clic dreapta pe „Changes” și selectați „Rollback…” (1)

      ![Fila Commit: anularea modificărilor (Rollback)](../images/studioTroubleshooting/05_CommitTabRollback.png)

    * Fișierele sunt preluate din nou de pe serverul Git. Dacă nu există alte modificări în fila Commit, mergeți la [Pasul 3](#gradle-resync).

  * Dacă vedeți „Unversioned Files”, este posibil să fi salvat din greșeală fișiere în directorul codului sursă. Poate sunt fișiere importante: de exemplu fișierul keystore, care trebuie mutat în altă parte. Dacă nu știți ce sunt acele fișiere și nu le-ați creat dumneavoastră, le puteți șterge.

    * Folosiți exploratorul de fișiere obișnuit de pe computer pentru a muta sau a tăia și a lipi acel fișier într-un loc sigur.

    * Reveniți în Android Studio și faceți clic pe butonul Refresh (4) din fila Commit, pentru a vă asigura că fișierul nu mai este în directorul **AAPS**.

      Dacă nu există alte modificări în fila Commit, mergeți la [Pasul 3](#gradle-resync).


#### Pasul 3: Resincronizați Gradle (din nou)

Urmați instrucțiunile de la [Resincronizare Gradle](#gradle-resync).

### Git Pull Eșuat - Spuneți-mi cine sunteți

Dacă vedeți acest mesaj, Git are nevoie să vă identificați.

![Identificare Git](../images/studioTroubleshooting/164_Git_Identify.png)

Deschideți terminalul și tastați următoarele două comenzi, una după alta.

```
git config --global user.name "Numele tău aici"
git config --global user.email your.email@here.com
```

Numele dumneavoastră trebuie scris între ghilimele.

![Remedierea identificării Git](../images/studioTroubleshooting/164_Git_Identify2.png)

(troubleshooting_androidstudio-android-gradle-plugin-requires-java-11-to-run)=

(incompatible-gradle-jvm)=
### Gradle JVM incompatibil

![Gradle JVM incompatibil](../images/studioTroubleshooting/160_InkompatibelAndroidGradleJVM.png)

```
Construcția dumneavoastră este configurată să folosească Java 21.0.3 și Gradle 8.2 incompatibile.
Nu se poate sincroniza proiectul.

We recommend upgrading to Gradle version 8.9.

Versiunea minimă compatibilă Gradle este 8.5.

Versiunea maximă compatibilă de Gradle JVM este 19.
```

Sau:

```
Cauză: eroare: lansare sursă nevalidă: 21
```

Dacă primiți mesajul de eroare de mai sus, trebuie să descărcați versiunea JVM corectă înainte să încercați din nou construirea:

1.  Verificați în [tabelul de cerințe](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ce versiune JVM vă trebuie pentru versiunea **AAPS** pe care o construiți și notați-o.

2. Deschideți vizualizarea Gradle făcând clic pe elefant (1) în partea dreaptă a Android Studio, deschideți setările (2) și selectați **Gradle Settings** (3):

![Deschideți Gradle Settings](../images/studioTroubleshooting/161_GradleSettings.png)

3.  În câmpul **Gradle JDK**, verificați dacă este selectată versiunea potrivită (1). Dacă nu, faceți clic pe câmp și vedeți dacă este deja disponibilă în listă. Exemplul de mai jos arată că JVM 21 este etichetat „jbr-21”. Dacă îl găsiți, selectați-l și ați terminat. Dacă nu este disponibil, selectați **Download JDK** (2).


![Selectați Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)

4. În Version (1), selectați JDK-ul cerut de versiunea dumneavoastră **AAPS** (cea pe care ați notat-o când ați verificat tabelul de cerințe). În Vendor (2) selectați orice furnizor. Location (3): nu modificați. Faceți clic pe **Download** (4).

![Selectați JDK 17](../images/studioTroubleshooting/163_JDKSelection.png)

5.  Închideți fereastra **Settings** cu **OK**.
6. Acum trebuie să reporniți Gradle Sync. Urmați instrucțiunile de la [Resincronizare Gradle](#gradle-resync).

(incompatible-version-of-android-gradle-plugin)=
### Versiune incompatibilă a pluginului Android Gradle

  Dacă primiți următorul mesaj de eroare

`Proiectul folosește o versiune incompatibilă (AGP x.x.x) a modulului Android Gradle. Ultima versiune acceptată este AGP x.x.x`

  ![Versiune incompatibilă a pluginului Android Gradle](../images/studioTroubleshooting/15_InkompatibelAndroidGradlePlugin.png)

  Folosiți o versiune învechită a Android Studio. În meniu, mergeți la Help > Check for updates și instalați toate actualizările găsite pentru Android Studio și pentru pluginurile sale.

(troubleshooting_androidstudio-could-not-resolve-no-cached-version)=
### Nu s-a putut rezolva/nu există versiune cache

  Este posibil să primiți acest mesaj de eroare:

![Nu s-a putut rezolva... No cached version](../images/studioTroubleshooting/08_NoCachedVersion.png)

  * În partea dreaptă, deschideți fila Gradle (1).

    Asigurați-vă că butonul de la (2) *NU* este selectat.

    ![Modul offline Gradle](../images/studioTroubleshooting/10_GradleOfflineMode.png)

  * Acum trebuie să declanșați o [resincronizare Gradle](#gradle-resync)

(troubleshooting_androidstudio-unable-to-start-daemon-process)=
### Imposibil de pornit procesul daemon

  Dacă vedeți un mesaj de eroare ca cel de mai jos, probabil folosiți un sistem Windows 10 pe 32 biți. Aceasta nu este acceptată de Android Studio 3.5.1 și versiunile ulterioare și, din păcate, dezvoltatorii **AAPS** nu pot face nimic în privința acestui lucru!

  Pe internet există informații despre cum puteți afla dacă sistemul dumneavoastră de operare este pe 32 sau pe 64 de biți - de exemplu [acesta](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d).

  ![Captură de ecran: Unable to start daemon process](../images/studioTroubleshooting/AndroidStudioWin10_32bitError.png)

(gradle-resync)=
### Resincronizare Gradle

  Dacă mai vedeți mesajul că gradle sync a eșuat, selectați acum linkul **Try again** (1). ![Modul Gradle Sync Failed](../images/studioTroubleshooting/01_GradleSyncFailed.png)


  Dacă nu mai vedeți mesajul, îl puteți totuși declanșa manual:

  * Deschideți fila Gradle (1) de pe marginea dreaptă a Android Studio.

    ![Reîncărcare Gradle](../images/studioTroubleshooting/06_GradleResyncManually.png)

  * Faceți clic dreapta pe AAPS (2)

  * Faceți clic pe „Reload Gradle Project” (3)

## Generează APK semnat generat cu succes cu 0 variante de construcție

Când generați apk-ul semnat, este posibil să primiți notificarea că generarea a reușit, dar că au fost generate „0 build variants”:

![APK generat cu 0 variante de construcție](../images/studioTroubleshooting/14_BuildWith0Variants.png)

Acesta este un avertisment fals. Verificați directorul „Destination folder” selectat pentru generare (pasul [Generate Signed APK](#Building-APK-generate-signed-apk)) și veți găsi acolo apk-ul generat!


## Aplicația a fost creată cu avertismente de compilator/kotlin

Dacă construirea s-a terminat cu succes, dar primiți avertismente de compilator sau kotlin (indicate printr-un semn de exclamare galben sau albastru), puteți ignora aceste avertismente.

 ![Gradle terminat cu avertismente](../images/studioTroubleshooting/13_BuildWithWarnings.png)

Apk-ul dumneavoastră a fost construit cu succes și poate fi transferat pe telefon!


## AAPS nu primește date CGM

* Dacă folosiți aplicația Dexcom G6 modificată (patched): această aplicație este depășită. Folosiți în schimb aplicația [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).

* Dacă folosiți xDrip: identificați receptorul așa cum este descris pe [pagina de setări xDrip](#xdrip-identify-receiver).


## Apk neinstalat

![aplicația nu este instalată pe telefon](../images/studioTroubleshooting/Update_AppNotInstalled.png)

* Asigurați-vă că ați transferat fișierul „app-full-release.apk” pe telefon.
* Această eroare înseamnă de obicei că noul apk este semnat cu un alt keystore decât **AAPS** instalat. Dacă încă aveți keystore-ul anterior, selectați-l și construiți din nou. În caz contrar, consultați [Reinstalarea AAPS cu un keystore nou](#reinstall-aaps).
* Dacă "Aplicația nu este instalată" este afișată pe telefon, urmați acești pași:

1. [Exportați setările](../Maintenance/ExportImportSettings.md) (în versiunea AAPS deja instalată pe telefon)
2. Dezinstalați **AAPS** de pe telefon.
3. Activați modul avion și opriți Bluetooth.
4. Instalați noua versiune („app-full-release.apk”)
5. [Importați setările](../Maintenance/ExportImportSettings.md)
6. Porniți din nou Bluetooth și dezactivați modul avion

## Apk instalat, dar versiune veche

Dacă ați construit aplicația cu succes, ați transferat-o pe telefon și ați instalat-o cu succes, dar numărul versiunii a rămas același, poate ați uitat să [actualizați copia locală](#Update-to-new-version-update-your-local-copy)

## Niciuna dintre cele de mai sus nu a funcționat

Dacă niciunul dintre sfaturile de mai sus nu v-a ajutat, puteți încerca să construiți apk-ul de la zero:

1. [Exportați setările](../Maintenance/ExportImportSettings.md) (în versiunea AAPS deja instalată pe telefon)

2. Pregătiți parola cheii (key password) și parola keystore-ului.

    Sau folosiți pur și simplu un keystore nou.

3. Construiți apk-ul de la zero, așa cum este descris [aici](#Building-APK-download-AAPS-code).

4. După ce ați construit apk-ul cu succes, ștergeți apk-ul existent de pe telefon, transferați noul apk pe telefon și instalați-l.
5. [Importați din nou setările](../Maintenance/ExportImportSettings.md) pentru a restaura obiectivele și setările.
6. Ar trebui să verificați opțiunile de optimizare a bateriei și să le dezactivați din nou.

## Scenariul cel mai nefavorabil

Dacă cele de mai sus nu vă rezolvă problema de construire, puteți încerca să dezinstalați complet Android Studio și să construiți din nou de la zero.  Unii utilizatori constată că acest lucru le poate rezolva problema de construire.  Când ștergeți Android Studio, nu ștergeți setările utilizatorului Android și **asigurați-vă că dezinstalați toate fișierele asociate cu Android Studio.** Dacă nu eliminați complet Android Studio împreună cu toate fișierele ascunse, dezinstalarea poate cauza probleme noi în loc să o rezolve pe cea existentă. Manuale pentru dezinstalare completă pot fi găsite online, spre exemplu

[https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10](https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10).

Instalați Android Studio de la zero, așa cum este descris [aici](#Building-APK-install-android-studio).
