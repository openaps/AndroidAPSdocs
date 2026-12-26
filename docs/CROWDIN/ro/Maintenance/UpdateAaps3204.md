# Actualizarea la AAPS 3.2.0.4

(update-aaps-3204)=

## Construiți aplicația, nu o descărcați

**Aplicația AAPS (un fișier apk) nu este disponibilă pentru descărcare, din cauza reglementărilor privind dispozitivele medicale. Este legal să construiți aplicația pentru uz propriu, dar nu aveți voie să dați o copie altor persoane!**

Pentru detalii, consultați [FAQ pentru cei care folosesc bucla](../UsefulLinks/FAQ.md).

## Cerințele de calculator și de software pentru construirea AAPS 3.2.0.4

* Pentru a construi fișierul apk, poate fi necesară o anumită versiune de **[Android Studio](https://developer.android.com/studio/)**.

| Versiune AAPS           | Versiunea<br/>Android Studio<br/>preferată | Versiunea<br/>Android Studio<br/>alternativă | Gradle | JVM |
| ----------------------- | ------------------------------------------------------ | -------------------------------------------------------- | ------ |:--- |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                                    | până la Meerkat                                          | 8.2    | 17  |

„Versiunea preferată” vine împreună cu versiunea potrivită de JVM. Versiunea preferată este și versiunea minimă pe care o puteți folosi pentru a construi **AAPS**. **NU** veți putea construi cu o versiune mai veche decât cea „preferată”. Dacă folosiți o altă versiune, pot apărea probleme legate de versiunea JVM. Consultați pagina [Depanare Android Studio](#incompatible-gradle-jvm) pentru ajutor în rezolvarea acestor probleme. Dacă versiunea dumneavoastră actuală de Android Studio nu se află în tabel, trebuie mai întâi să o actualizați.

Versiunea Gradle este legată de codul sursă, deci veți primi întotdeauna versiunea corectă de Gradle când descărcați sau actualizați codul sursă. Este menționată aici doar ca referință; nu trebuie să faceți nimic în legătură cu ea.

* Sistemele Windows pe 32 de biți [nu sunt acceptate](#troubleshooting_androidstudio-unable-to-start-daemon-process) de Android Studio. Rețineți că **atât un procesor (CPU) pe 64 de biți, cât și un sistem de operare pe 64 de biți sunt condiții obligatorii.** Dacă sistemul dumneavoastră NU îndeplinește această condiție, trebuie să schimbați componenta hardware sau software afectată sau întregul sistem.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">OS (doar 64 biți)</th>
    <td class="tg-baqh">Windows 8 sau mai mare</td>
    <td class="tg-baqh">Mac OS 10.14 sau mai mare</td>
    <td class="tg-baqh">Orice Linux care acceptă Gnome, KDE, sau Unity DE;&nbsp;&nbsp;GNU C Library 2.31 sau mai recent</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">CPU (doar 64 biți)</th>
    <td class="tg-baqh">arhitectură x86_64 CPU; a doua generație Intel Core sau mai nou sau AMD CPU cu suport pentru un <br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-windows" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Windows Hypervisor</span></a></td>
    <td class="tg-baqh">chip-uri pe bază de ARM sau de a doua generație Intel Core sau mai noi cu suport pentru <br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-mac" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Hipervisor.Framework</span></a></td>
    <td class="tg-baqh">arhitectură x86_64 CPU; a doua generație Intel Core sau un procesor AMD cu suport pentru Virtualizare AMD (AMD-V) și SSSE3</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Memorie RAM</th>
    <td class="tg-baqh" colspan="3"><p align="center">8 GB sau mai mult</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Disc</th>
    <td class="tg-baqh" colspan="3"><p align="center">Cel puțin 30GB spațiu liber. Se recomandă SSD.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Rezoluție</th>
    <td class="tg-baqh" colspan="3"><p align="center">Minimum 1280 x 800<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Banda largă</td>
  </tr>
</tbody>
</table>

**Se recomandă insistent (dar nu este obligatoriu) să folosiți un SSD (Solid State Disk) în loc de un HDD (Hard Disk Drive), deoarece construirea fișierului apk AAPS va dura mai puțin.** Puteți totuși folosi un HDD pentru a construi fișierul apk **AAPS**. Dacă o faceți, procesul de construire poate dura mult timp până se finalizează, dar odată ce a început, îl puteți lăsa nesupravegheat.

## Ajutor și asistență în timpul construirii versiunii 3.2.0.4

Dacă întâmpinați dificultăți în procesul de construire a aplicației **AAPS**, există o secțiune dedicată [**Depanare Android Studio**](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html); vă rugăm să o consultați mai întâi.

Dacă credeți că ceva din instrucțiunile de construire este greșit, lipsește sau este neclar, sau dacă încă întâmpinați dificultăți, contactați alți utilizatori **AAPS** în grupul de pe [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) sau pe [Discord](https://discord.gg/4fQUWHZ4Mw). Dacă doriți să modificați ceva dumneavoastră (de exemplu, să actualizați capturile de ecran _etc._), trimiteți o [solicitare de modificare (pull request, PR)](../SupportingAaps/HowToEditTheDocs.md).

```{note}
Această pagină oferă imagini de exemplu atât pentru interfața **nouă**, cât și pentru cea veche (**clasică**) din Android Studio.
```

## Prezentare generală a actualizării de la 3.2.0.x la 3.2.0.4

```{contents} Steps for updating to 3.2.0.4
:depth: 1
:local: true
```

### Exportați setările curente

Exportați setările din versiunea **AAPS** existentă pe telefonul dumneavoastră. Poate nu veți avea nevoie de ele, dar mai bine prevenim decât să regretăm.

Dacă nu vă amintiți cum se face acest lucru, consultați pagina [Exportarea și importarea setărilor](ExportImportSettings.md).

### Actualizați copia locală AAPS

* Deschideți proiectul AAPS existent cu Android Studio. Poate fi nevoie să selectați proiectul. Apăsați (dublu) pe proiectul AAPS.

![Android Studio - Select Project](../images/update/01_ProjectSelection.png)

<br>

![Android Studio - Select Project](https://androidaps.readthedocs.io/en/3.1/_images/01_ProjectSelection.png)

* În bara de meniu din Android Studio, selectați Git -> Fetch

![Android Studio Menu - Git - Fetch](../images/update/02_GitFetch.png)

<br>

![Android Studio Menu - Git - Fetch](https://androidaps.readthedocs.io/en/3.1/_images/02_GitFetch.png)

* Veți vedea în colțul din dreapta jos un mesaj că Fetch a reușit.

![Android Studio Menu - Git - Fetch successful](../images/update/03_GitFetchSuccessful.png)

<br>

![Android Studio Menu - Git - Fetch successful](https://androidaps.readthedocs.io/en/3.1/_images/03_GitFetchSuccessful.png)

* Acum, în bara de meniu, selectați Git -> Pull

![Android Studio Menu - Git - Pull](../images/update/04_GitPull.png)

<br>

![Android Studio Menu - Git - Pull](https://androidaps.readthedocs.io/en/3.1/_images/04_GitPull.png)

* Lăsați toate opțiunile neschimbate (origin/master) și selectați Pull

![Android Studio - Git - Pull dialog](../images/update/05_GitPullOptions.png)

<br>

![Android Studio - Git - Pull dialog](https://androidaps.readthedocs.io/en/3.1/_images/05_GitPullOptions.png)

* Așteptați cât timp se descarcă; veți vedea informații în bara de jos. Când s-a terminat, veți vedea un mesaj de reușită.

  ```{note}
  Fișierele actualizate pot diferi! Acest lucru nu indică o problemă.
  ```


![Android Studio - Pull successful](../images/update/06_GitPullSuccess.png)

<br>

![Android Studio - Pull successful](https://androidaps.readthedocs.io/en/3.1/_images/06_GitPullSuccess.png)

* Va rula Gradle Sync pentru a descărca unele dependențe. Așteptați până se termină.

![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

<br>

![Android Studio - Gradle Sync](https://androidaps.readthedocs.io/en/3.1/_images/40_BackgroundTasks.png)

### Selectați versiunea JVM 17

- Deschideți vizualizarea Gradle făcând clic pe elefant (1) în partea dreaptă a Android Studio, deschideți setările (2) și selectați **Gradle Settings** (3):

![Deschideți Gradle Settings](../images/studioTroubleshooting/161_GradleSettings.png)

<br>

![Deschideți Gradle Settings](../images/studioTroubleshooting/09_GradleSettings.png)

- În câmpul **Gradle JDK** (1), verificați dacă este selectată versiunea potrivită: **jbr-17**. Dacă nu, apăsați pe câmp și verificați dacă versiunea există deja în listă. Dacă nu se află în listă (captura de ecran de mai jos arată un calculator pe care este disponibil doar **jbr-21**), selectați **Download JDK...** (2).

![Selectați Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)



- La Version (1), selectați **17**. La Vendor (2), selectați JetBrains Runtime sau orice alt Vendor. Location (3): nu modificați.

![Selectați JDK 17](https://androidaps.readthedocs.io/en/3.2/_images/163_JDKSelection.png)

- Închideți fereastra **Settings** cu **OK**.

### Selectați ramura AAPS 3.2.0.4

- În stânga jos, selectați simbolul Git, faceți clic dreapta pe 3.2.0.4 și alegeți Checkout.

![Selectați Download JDK](../images/studioTroubleshooting/17_Checkout.png)

<br>

![Selectați Download JDK](../images/studioTroubleshooting/17_CheckoutOld.png)

### Sincronizați proiectul cu Gradle

```{admonition} WARNING!
:class: warning
**Nu actualizați niciodată Gradle.** Sincronizați-l întotdeauna cu proiectul.
```

Pentru noua interfață, folosiți pictograma cu elefant și Sync Project with Gradle Files (sau urmați [aceasta](#gradle-resync)).

![Sincronizați proiectul cu fișiere Gradle](../images/studioTroubleshooting/06_GradleResyncElephant.png)

Sau ([aceasta](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html#gradle-resync)) pentru interfața clasică.

![Sincronizați proiectul cu fișiere Gradle](../images/studioTroubleshooting/06_GradleResyncElephantOld.png)

### Construiți APK-ul semnat 3.2.0.4

Codul sursă este acum versiunea lansată curentă, iar toate condițiile prealabile au fost verificate. Este momentul să construiți APK-ul semnat, așa cum este descris în [secțiunea despre construirea APK-ului semnat](#Building-APK-generate-signed-apk).

### Transferați și instalați APK-ul 3.2.0.4

Trebuie să transferați fișierul apk pe telefon pentru a-l putea instala.

```{note}
Dacă ați făcut construirea cu același keystore existent în Android Studio, nu trebuie să eliminați aplicația existentă de pe telefon. Când instalați fișierul apk, urmați indicațiile pentru instalarea actualizărilor.
În alte situații, de exemplu dacă ați creat un keystore nou în Android Studio pentru APK-ul semnat, trebuie să ștergeți aplicația veche înainte de a instala fișierul apk. **Nu uitați să exportați setările!**
```

Consultați instrucțiunile pentru [transferul și instalarea AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md)

### Verificați versiunea AAPS 3.2.0.4 pe telefon

După ce ați instalat noul fișier apk, puteți verifica versiunea AAPS de pe telefon apăsând meniul cu trei puncte din dreapta sus și apoi Despre. Ar trebui să vedeți versiunea curentă.

