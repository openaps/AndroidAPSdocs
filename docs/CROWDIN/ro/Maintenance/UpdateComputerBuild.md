# Actualizarea cu Android Studio

## Construiți aplicația, nu o descărcați

**AAPS** nu poate fi descărcată, din cauza reglementărilor privind dispozitivele medicale. Este legal să construiți aplicația pentru uz propriu, dar nu aveți voie să dați o copie altor persoane! Pentru detalii, consultați [FAQ pentru cei care folosesc bucla](../UsefulLinks/FAQ.md).

```{note}
Dacă doriți să construiți **AAPS** pe un computer nou: copiați fișierul keystore de rezervă pe noul computer. Apoi urmați [procedura de construire inițială **AAPS**](../SettingUpAaps/BuildingAaps.md) în locul acestui ghid. Singura diferență este că, în loc să creați un keystore nou, puteți selecta keystore-ul pe care l-ați copiat pe noul computer.
```

## Prezentare generală a actualizării AAPS la o versiune nouă, folosind Android Studio

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

Dacă întâmpinați probleme, consultați pagina separată [Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

### Exportați setările

Exportați setările din versiunea **AAPS** existentă pe telefonul dumneavoastră. Poate nu veți avea nevoie de ele, dar mai bine prevenim decât să regretăm.

Dacă nu vă amintiți cum se face acest lucru, consultați pagina [Exportarea și importarea setărilor](ExportImportSettings.md).

### Verificați versiunea Android Studio

Versiunea minimă necesară este descrisă în [Instrucțiunile de construire](#Building-APK-recommended-specification-of-computer-for-building-apk-file). Dacă versiunea dumneavoastră este mai veche, [actualizați mai întâi Android Studio](#Building-APK-install-android-studio)!

(Update-to-new-version-update-your-local-copy)=
### Actualizați-vă copia locală

* Deschideți proiectul AAPS existent cu Android Studio. Poate fi nevoie să selectați proiectul. Apăsați (dublu) pe proiectul AAPS.

  ![Android Studio - Select Project](../images/update/01_ProjectSelection.png)

* În bara de meniu din Android Studio, selectați Git -> Fetch

   ![Android Studio Menu - Git - Fetch](../images/update/02_GitFetch.png)

* Veți vedea în colțul din dreapta jos un mesaj că Fetch a reușit.

   ![Android Studio Menu - Git - Fetch successful](../images/update/03_GitFetchSuccessful.png)

* Acum, în bara de meniu, selectați Git -> Pull

   ![Android Studio Menu - Git - Pull](../images/update/04_GitPull.png)

* Lăsați toate opțiunile neschimbate (origin/master) și selectați Pull

   ![Android Studio - Git - Pull dialog](../images/update/05_GitPullOptions.png)

* Așteptați cât timp se descarcă; veți vedea informații în bara de jos. Când s-a terminat, veți vedea un mesaj de reușită.

  ```{note}
  Fișierele actualizate pot diferi! Acest lucru nu indică o problemă.
  ```

   ![Android Studio - Pull successful](../images/update/06_GitPullSuccess.png)

* Va rula Gradle Sync pentru a descărca unele dependențe. Așteptați până se termină.

  ![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

### Verificați versiunea JVM

Această verificare este recomandată în special dacă ați construit deja o versiune anterioară a **AAPS** pe același computer.

În [Instrucțiunile de construire](#Building-APK-recommended-specification-of-computer-for-building-apk-file), verificați versiunea JVM necesară, care corespunde versiunii **AAPS** pe care o construiți acum. Apoi urmați pașii descriși la [Incompatible Gradle JVM](#incompatible-gradle-jvm) pentru a vă asigura că folosiți versiunea corectă.

(Update-to-new-version-build-the-signed-apk)=
### Construiți APK-ul semnat

Codul sursă este acum versiunea lansată curentă, iar toate condițiile prealabile au fost verificate. Este momentul să construiți APK-ul semnat, așa cum este descris în [secțiunea despre construirea APK-ului semnat](#Building-APK-generate-signed-apk).

(Update-to-new-version-transfer-and-install)=

### Transferați și instalați APK-ul
Trebuie să transferați fișierul apk pe telefon pentru a-l putea instala.

```{note}
Dacă ați făcut construirea cu același keystore existent în Android Studio, nu trebuie să eliminați aplicația existentă de pe telefon. Când instalați fișierul apk, urmați indicațiile pentru instalarea actualizărilor.
În alte situații, de exemplu dacă ați creat un keystore nou în Android Studio pentru APK-ul semnat, trebuie să ștergeți aplicația veche înainte de a instala fișierul apk. **Nu uitați să exportați setările!**
```

Consultați instrucțiunile pentru [transferul și instalarea AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md). Acolo unde [verificarea dezvoltatorilor Android](#android-developer-verification) de către Google este aplicată (din septembrie 2026, în funcție de țara dumneavoastră), instalați cu [ADB](#android-developer-verification-adb) în loc să apăsați fișierul APK.

Continuați [aici](#Update-to-new-version-check-aaps-version-on-phone).

(update-computer-build-troubleshooting)=

## Depanare

Dacă ceva nu merge bine, nu intrați în panică.

Respirați adânc!

Apoi verificați dacă problema dumneavoastră este deja descrisă pe pagina separată [Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

Dacă aveți nevoie de ajutor suplimentar, apelați la alți utilizatori **AAPS** pe [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) sau [Discord](https://discord.gg/4fQUWHZ4Mw).