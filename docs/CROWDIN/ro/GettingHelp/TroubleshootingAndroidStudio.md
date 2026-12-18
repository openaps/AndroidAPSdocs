(troubleshooting_androidstudio-troubleshooting-android-studio)=

# Depanare Android Studio

```{contents} List of common issues
:depth: 2
:local: true
```

(troubleshooting_androidstudio-lost-keystore)=
## Keystore pierdut
If you lost your keystore or its password, an apk signed with a new keystore cannot update your current **AAPS**: you have to uninstall and reinstall it. See [Reinstalling AAPS with a new keystore](#reinstall-aaps).

## Sincronizare Gradle eșuată
Gradle Sync can fail for various reasons. When you receive a message saying that 'gradle sync failed', open the "Build" tab (1) at the bottom of Android Studio and check what error message (2) is displayed.

![Gradle Failed](../images/studioTroubleshooting/07_GradleSyncFailed2.png)

```{contents} Likely reasons for gradle sync failures are:
:depth: 1
:local: true
```

*Important*: După ce ați urmat instrucțiunile pentru problema specifică, trebuie să declanșați din nou [sincronizare Gradle](#gradle-resync).

(troubleshooting_androidstudio-uncommitted-changes)=
### Modificări necomise

Dacă primiți un mesaj de eroare ca acesta:

![Gradle Uncommitted Changes](../images/studioTroubleshooting/02_GradleUncommitedChanges.png)

```
Construiți fișierul 'C:\Data\50-Android\AndroidAPS\app\build.gradle.ktss: 243

Există modificări neangajate.
Clonați din nou sursele, așa cum este descris în wiki, și nu permiteți actualizarea gradle
```

#### Step 1 - Check git installation
  * Open the terminal tab (1) at the bottom of Android Studio and copy the following text and paste or type into the terminal (2).
    ```
    git --version
    ```

    ![Versiunea Git în Gradle](../images/studioTroubleshooting/03_GitVersion.png)

    Note: There is a space and two hyphens between Git and version!

  * You must receive a message saying what Git version is installed, as you can see in the screenshot above. În acest caz, mergeți la [Pasul 2](#troubleshooting-android-studio-check-for-uncommitted-changes).

  * Dacă primiți un mesaj care spune
    ```
    Git: comanda nu a fost găsită
    ```
    your Git installation is not right.

  * [Check git installation](#BuildingAaps-steps-for-installing-git)

  * If you are on Windows and Git was just installed, you should restart your computer to make Git globally available after the installation

  * Dacă Git este instalat, ați repornit computerul (pe Windows) și Git tot nu poate fi găsit:

  * Search your computer for a file "git.exe".

    Note for yourself, which directory it is saved in.

  * Mergeți la variabilele de mediu (Environment variables) din Windows, selectați variabila „PATH” și apăsați „Edit”. Add the directory where you have found your Git installation.

  * Salvați și închideți.

  * Reporniți Android Studio.

(troubleshooting-android-studio-check-for-uncommitted-changes)=
#### Step 2: Check for uncommitted changes.

  * În Android Studio, deschideți fila 'Commit' (1) în partea stângă. ![Commit Tab: Uncommitted changes](../images/studioTroubleshooting/04_CommitTabWithChanges.png)
  * Puteți vedea fie „Changes” (numit „Default changeset” în versiunile mai vechi de Android Studio) (2), fie „Unversioned Files” (3):

    * For "Changes", you probably updated 'Gradle' or changed some of the file contents by mistake.

    * Right click on "Changes" and select "Rollback…" (1)

      ![Fila Commit: anularea modificărilor (Rollback)](../images/studioTroubleshooting/05_CommitTabRollback.png)

    * The files are fetched again from the Git server. Dacă nu există alte modificări în fila Commit, mergeți la [Pasul 3](#gradle-resync).

  * If you can see "Unversioned Files", you might have stored files in your source code directory by mistake. Maybe they are important files: like your keystore file, that should be moved elsewhere. If you don't know what those files are and you have not created them yourself, you can delete them.

    * Use your regular file explorer on your computer to move or cut and paste that file to a safe place.

    * Go back to Android Studio and click the Refresh button (4) within the Commit tab to make sure the file is not stored in the **AAPS** directory anymore.

      Dacă nu există alte modificări în fila Commit, mergeți la [Pasul 3](#gradle-resync).


#### Pasul 3: Resincronizați Gradle (din nou)

Urmați instrucțiunile de la [Resincronizare Gradle](#gradle-resync).

### Git Pull Eșuat - Spuneți-mi cine sunteți

Dacă vedeți acest mesaj, Git are nevoie să vă identificați.

![Identificare Git](../images/studioTroubleshooting/164_Git_Identify.png)

Open the terminal and type the following two commands, one after the other.

```
git config --global user.name "Numele tău aici"
git config --global user.email your.email@here.com
```

Your name needs to be written between quotation marks.

![Git identification fix](../images/studioTroubleshooting/164_Git_Identify2.png)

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

1.  Check in the [requirement table](#Building-APK-recommended-specification-of-computer-for-building-apk-file) which JVM version you need for the **AAPS** version you are building, and make a note of it.

2. Open the Gradle view by clicking on the elephant (1) on the right side of Android Studio and open the settings (2) and select **Gradle Settings** (3):

![Open Gradle Settings](../images/studioTroubleshooting/161_GradleSettings.png)

3.  In **Gradle JDK** field, check if the appropriate version is selected (1) If not, click on the field, and see if it is already available in the list. Exemplul de mai jos arată că JVM 21 este etichetat „jbr-21”. Dacă îl găsiți, selectați-l și ați terminat. If not available, then select **Download JDK** (2).


![Selectați Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)

4. In Version (1), select the JDK required for your **AAPS** version (the one you made a note of when you checked the requirement table). In Vendor (2) select any Vendor. Location (3): do not change. Click **Download** (4).

![Selectați JDK 17](../images/studioTroubleshooting/163_JDKSelection.png)

5.  Close the **Settings** dialog with **OK**.
6. You now need to restart the Gradle Sync. Urmați instrucțiunile de la [Resincronizare Gradle](#gradle-resync).

(incompatible-version-of-android-gradle-plugin)=
### Incompatible version of Android Gradle plugin

  Dacă primiți următorul mesaj de eroare

`Proiectul folosește o versiune incompatibilă (AGP x.x.x) a modulului Android Gradle. Ultima versiune acceptată este AGP x.x.x`

  ![Incompatible version of Android Gradle plugin](../images/studioTroubleshooting/15_InkompatibelAndroidGradlePlugin.png)

  You are using an outdated version of Android Studio. In the menu, go to Help > Check for updates and install any updates of Android Studio and its plugins that are found.

(troubleshooting_androidstudio-could-not-resolve-no-cached-version)=
### Nu s-a putut rezolva/nu există versiune cache

  You might get this error message:

![Nu s-a putut rezolva... No cached version](../images/studioTroubleshooting/08_NoCachedVersion.png)

  * În partea dreaptă, deschideți fila Gradle (1).

    Make sure the button shown at (2) is *NOT* selected.

    ![Modul offline Gradle](../images/studioTroubleshooting/10_GradleOfflineMode.png)

  * Acum trebuie să declanșați o [resincronizare Gradle](#gradle-resync)

(troubleshooting_androidstudio-unable-to-start-daemon-process)=
### Imposibil de pornit procesul daemon

  Dacă vedeți un mesaj de eroare ca cel de mai jos, probabil folosiți un sistem Windows 10 pe 32 biți. This is not supported by Android Studio 3.5.1 and above and unfortunately there is nothing that the **AAPS** developers can do about this!

  There is information on the internet about how to determine whether you have a 32-bit or 64-bit OS - i.e. [this one](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d).

  ![Captură de ecran: Unable to start daemon process](../images/studioTroubleshooting/AndroidStudioWin10_32bitError.png)

(gradle-resync)=
### Resincronizare Gradle

  If you can still see the message that the gradle sync failed, now select the link **Try again** (1). ![Gradle Sync Failed Mode](../images/studioTroubleshooting/01_GradleSyncFailed.png)


  If you don't see the message anymore, you can still trigger this manually:

  * Open the Gradle tab (1) on the right border of Android Studio.

    ![Reîncărcare Gradle](../images/studioTroubleshooting/06_GradleResyncManually.png)

  * Right-click on AAPS (2)

  * Click on "Reload Gradle Project" (3)

## Generează APK semnat generat cu succes cu 0 variante de construcție

When you generate the signed apk, you might get the notification that generation was successful but that '0 build variants' were generated:

![APK generated with 0 build variants](../images/studioTroubleshooting/14_BuildWith0Variants.png)

Acesta este un avertisment fals. Check the directory for your selected "Destination folder" for generation (step [Generate Signed APK](#Building-APK-generate-signed-apk)) and you will find the generated apk there!


## Aplicația a fost creată cu avertismente de compilator/kotlin

If your build completed successfully but you get compiler or kotlin warnings (indicated by a yellow or blue exclamation mark) then you can just ignore these warnings.

 ![Gradle finished with warnings](../images/studioTroubleshooting/13_BuildWithWarnings.png)

Your apk was built successfully and can be transferred to your phone!


## AAPS nu primește date CGM

* If you are using patched Dexcom G6 app: this app is outdated. Folosiți în schimb aplicația [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).

* Dacă folosiți xDrip: identificați receptorul așa cum este descris pe [pagina de setări xDrip](#xdrip-identify-receiver).


## Apk not installed

![phone app not installed](../images/studioTroubleshooting/Update_AppNotInstalled.png)

* Asigurați-vă că ați transferat fișierul „app-full-release.apk” pe telefon.
* This error usually means the new apk is signed with a different keystore than your installed **AAPS**. If you still have your previous keystore, select it and build again. Otherwise, see [Reinstalling AAPS with a new keystore](#reinstall-aaps).
* Dacă "Aplicația nu este instalată" este afișată pe telefon, urmați acești pași:

1. [Exportați setările](../Maintenance/ExportImportSettings.md) (în versiunea AAPS deja instalată pe telefon)
2. Dezinstalați **AAPS** de pe telefon.
3. Enable airplane mode & turn off Bluetooth.
4. Instalați noua versiune („app-full-release.apk”)
5. [Importați setările](../Maintenance/ExportImportSettings.md)
6. Turn Bluetooth back on and disable airplane mode

## Apk installed but old version

Dacă ați construit aplicația cu succes, ați transferat-o pe telefon și ați instalat-o cu succes, dar numărul versiunii a rămas același, poate ați uitat să [actualizați copia locală](#Update-to-new-version-update-your-local-copy)

## Niciuna dintre cele de mai sus nu a funcționat

Dacă niciunul dintre sfaturile de mai sus nu v-a ajutat, puteți încerca să construiți apk-ul de la zero:

1. [Exportați setările](../Maintenance/ExportImportSettings.md) (în versiunea AAPS deja instalată pe telefon)

2. Have your key password and key store password ready.

    Sau folosiți pur și simplu un keystore nou.

3. Construiți apk-ul de la zero, așa cum este descris [aici](#Building-APK-download-AAPS-code).

4. După ce ați construit apk-ul cu succes, ștergeți apk-ul existent de pe telefon, transferați noul apk pe telefon și instalați-l.
5. [Import settings](../Maintenance/ExportImportSettings.md) again to restore your objectives and settings.
6. You should check your battery optimization options and disable them again.

## Scenariul cel mai nefavorabil

If the above does not solve your build issue you may wish to try to uninstall Android Studio completely and rebuild from scratch.  Some users find that this can resolve their build problem.  When deleting Android Studio, do not delete Android user settings and **Make sure to uninstall all files associated with Android Studio.** If you do not completely remove Android Studio with all hidden files, uninstalling may cause new problems instead of solving your existing one(s). Manuale pentru dezinstalare completă pot fi găsite online, spre exemplu

[https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10](https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10).

Instalați Android Studio de la zero, așa cum este descris [aici](#Building-APK-install-android-studio).
