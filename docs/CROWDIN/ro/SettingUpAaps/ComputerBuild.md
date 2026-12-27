<!-- Android Studio Build, FKA Computer Build. Preserve filenames to avoid breaking URLs. -->

# Construirea în Android Studio

Aceasta este metoda tradițională de a construi aplicația AAPS.

Puteți construi aplicația fără calculator folosind metoda [Construirea în browser](./BrowserBuild.md).

## Construiți aplicația, nu o descărcați

**Aplicația AAPS (un fișier apk) nu este disponibilă pentru descărcare, din cauza reglementărilor privind dispozitivele medicale. Este legal să construiți aplicația pentru uz propriu, dar nu aveți voie să dați o copie altor persoane!**

Pentru detalii, consultați [FAQ pentru cei care folosesc bucla](../UsefulLinks/FAQ.md).

---

(Building-APK-recommended-specification-of-computer-for-building-apk-file)=
## Specificații pentru calculator și software pentru construirea AAPS

* Pentru a construi fișierul apk, poate fi necesară o anumită versiune de **[Android Studio](https://developer.android.com/studio/)**. Vedeți tabelul de mai jos:

| Versiune AAPS           | Versiunea<br/>Android Studio<br/>preferată | Versiunea<br/>Android Studio<br/>alternativă | Gradle | JVM |
| ----------------------- | ------------------------------------------------------ | -------------------------------------------------------- | ------ |:--- |
| 2.6.2                   | 3.6.1                                                  |                                                          | 5.6.4  | 11  |
| 2.8.2.1                 | 4.1.1                                                  |                                                          | 6.1.1  | 13  |
| [3.1.0.3](#version3100) | 2020.3.1                                               | testat până la Quail 4                                   | 7.3.3  | 17  |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                                    | testat până la Quail 4                                   | 8.2    | 17  |
| [3.3.1.3](#version3300) | Ladybug Feature Drop (2024.2.2)                        | testat până la Quail 4                                   | 8.10   | 21  |
| [3.3.2](#version3300)   | Meerkat (2024.3.1)                                     | testat până la Quail 4                                   | 8.11.1 | 21  |
| [3.3.2.1](#version3321) | Narwhal (2025.1.2)                                     | testat până la Quail 4                                   | 8.13   | 21  |
| [3.4.2.6](#version3426) | Panda 2 (2025.3.2)                                     | testat până la Quail 4                                   | 9      | 21  |
| [4.0.0](#version400)    | Rabbit 2 (2026.2.2)                                    | Rabbit 2 (2026.2.2)                                      | 9.8    | 21  |
| [4.0.1](#version401)    | Rabbit 2 (2026.2.2)                                    | Ultima                                                   | 9.9    | 21  |

„Versiunea preferată” vine împreună cu versiunea potrivită de JVM. Versiunea preferată este și versiunea minimă pe care o puteți folosi pentru a construi **AAPS**. **NU** veți putea construi cu o versiune mai veche decât cea „preferată”. Dacă folosiți o altă versiune, pot apărea probleme legate de versiunea JVM. Consultați pagina [Depanare Android Studio](#troubleshooting_androidstudio-uncommitted-changes) pentru a rezolva aceste probleme. Dacă versiunea dumneavoastră actuală de Android Studio nu se află în tabel, trebuie mai întâi să o actualizați.

Versiunea Gradle este legată de codul sursă, deci veți primi întotdeauna versiunea corectă de Gradle când descărcați sau actualizați codul sursă. Este menționată aici doar ca referință; nu trebuie să faceți nimic în legătură cu ea.

* Sistemele Windows pe 32 de biți [nu sunt acceptate](#troubleshooting_androidstudio-unable-to-start-daemon-process) de Android Studio. Rețineți că **atât un procesor (CPU) pe 64 de biți, cât și un sistem de operare pe 64 de biți sunt condiții obligatorii.** Dacă sistemul dumneavoastră NU îndeplinește această condiție, trebuie să schimbați componenta hardware sau software afectată sau întregul sistem.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">OS (doar 64 biți)</th>
    <td class="tg-baqh">Windows 10 sau mai nou</td>
    <td class="tg-baqh">macOS 12 sau mai nou</td>
    <td class="tg-baqh">Orice distribuție Linux care acceptă Gnome, KDE sau Unity DE;&nbsp;&nbsp;GNU C Library (glibc) 2.31 sau mai nou</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">CPU (doar 64 biți)</th>
    <td class="tg-baqh">Procesor x86_64 din 2017 sau mai nou (Intel Core i5 generația a 8-a, AMD Ryzen sau mai nou) cu <a href="https://developer.android.com/studio/install" target="_blank" rel="noopener noreferrer">suport pentru virtualizare</a> (Intel VT-x sau AMD-V) activat în BIOS</td>
    <td class="tg-baqh">Apple Silicon (M1 sau mai nou) sau Intel Core generația a 6-a sau mai nou (suportul pentru Mac-urile Intel este eliminat treptat)</td>
    <td class="tg-baqh">Procesor x86_64 din 2017 sau mai nou (Intel Core i5 generația a 8-a, AMD Ryzen sau mai nou) cu suport pentru virtualizare (Intel VT-x sau AMD-V) activat în BIOS</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Memorie RAM</th>
    <td class="tg-baqh" colspan="3"><p align="center">16 GB sau mai mult (8 GB este minimul strict doar pentru Android Studio, se recomandă 32 GB)</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Disc</th>
    <td class="tg-baqh" colspan="3"><p align="center">Cel puțin 32 GB spațiu liber. Se recomandă SSD.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Rezoluție</th>
    <td class="tg-baqh" colspan="3"><p align="center">Minimum 1280 x 800 (se recomandă 1920 x 1080)<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Banda largă</td>
  </tr>
</tbody>
</table>

**Se recomandă insistent (dar nu este obligatoriu) să folosiți un SSD (Solid State Disk) în loc de un HDD (Hard Disk Drive), deoarece construirea fișierului apk AAPS va dura mai puțin.** Puteți totuși folosi un HDD pentru a construi fișierul apk **AAPS**. Dacă o faceți, procesul de construire poate dura mult timp până se finalizează, dar odată ce a început, îl puteți lăsa nesupravegheat.

## Ajutor și asistență în timpul procesului de construire

Dacă întâmpinați dificultăți în procesul de construire a aplicației **AAPS**, există o secțiune dedicată, [**Depanare Android Studio**](../GettingHelp/TroubleshootingAndroidStudio.md); vă rugăm să o consultați mai întâi.

Dacă credeți că ceva din instrucțiunile de construire este greșit, lipsește sau este neclar, sau dacă încă întâmpinați dificultăți, contactați alți utilizatori **AAPS** în grupul de pe [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) sau pe [Discord](https://discord.gg/4fQUWHZ4Mw). Dacă doriți să modificați ceva dumneavoastră (de exemplu, să actualizați capturile de ecran _etc._), trimiteți o [solicitare de modificare (pull request, PR)](../SupportingAaps/HowToEditTheDocs.md).

## Ghid pas cu pas pentru construirea aplicației AAPS

```{admonition} WARNING
:class: warning
Dacă ați mai construit AAPS înainte, nu trebuie să parcurgeți din nou toți pașii următori.
Treceți direct la [ghidul de actualizare](../Maintenance/UpdateToNewVersion.md)!
```

```{contents} The overall steps for building the **AAPS** apk file
:depth: 1
:local: true
```

În acest ghid veți găsi _exemplu_ capturi de ecran pentru construirea fișierului **AAPS**. Pentru că  **Android Studio** - programul pe care îl folosim pentru a construi **AAPS** - este actualizat în mod regulat, este posibil ca aceste capturi de ecran să nu fie identice cu instalarea, dar ar trebui să fie în continuare posibile de urmat.

Deoarece **Android Studio** rulează pe Windows, Mac OS X și Linux, pot exista diferențe minore între pașii pentru platformele diferite.

(install-git-if-you-dont-have-it)=
### Instalare Git

```{admonition} Why Git? 
:class: dropdown

Git este cunoscut ca „_Versioning Control System_” (VCS, sistem de control al versiunilor).\
Git este un program care vă permite să urmăriți modificările din cod și să colaborați cu alte persoane. Veți folosi Git pentru a face o copie a codului sursă **AAPS** de pe siteul GitHub pe calculatorul local. Apoi veți folosi Android Studio pe calculator pentru a construi aplicația **AAPS** (apk). 
```

(BuildingAaps-steps-for-installing-git)=
#### Pași pentru instalarea Git

1.  Verificați dacă nu aveți deja **Git** instalat. Puteți face acest lucru tastând "git" în bara de căutare Windows - dacă vedeți **"Git bash"** sau o altă formă de Git, este deja instalat și puteți merge direct la [instalare Android Studio](#Building-APK-install-android-studio):


![Git_installed](../images/Building-the-App/001_check_git_installed.png)

2. Dacă nu aveți Git instalat, descărcați și instalați cea mai recentă versiune pentru sistemul dumneavoastră din secțiunea "Download" de [**aici**](https://git-scm.com/downloads). Orice versiune Git recentă ar trebui să funcționeze, selectați versiunea corectă în funcție de sistemul dumneavoastră, fie Mac, Windows sau Linux.

**Notă pentru utilizatorii Mac:** pagina web Git vă va ghida, de asemenea, să instalați un program suplimentar numit "homebrew" pentru a facilita instalarea. Dacă instalați Git via homebrew, nu este nevoie să schimbați preferințele.

(Make_a_note_of_Git_path)=

* În timpul instalării, când vi se cere să "selectați locația destinației" notează _unde_ Git este instalat (**calea de instalare**) pe care va trebui să o verificați în pasul următor. Va fi ceva similar cu "C:\Program Files\Git\cmd\git.exe"

*  Pe măsură ce treceți prin câțiva pași ai instalării Git, pur și simplu acceptați toate opțiunile implicite.

*  După instalare, dacă ați uitat să notați locul în care a fost instalat Git, îl puteți găsi după cum urmează: introduceți "git" în bara de căutare PC; clic dreapta pe "Git bash", selectați "Deschide locația fișierului" deasupra pictogramei "Git bash" cu mouse-ul, care apoi va dezvălui unde este instalat.

* Reporniți calculatorul înainte de pasul următor.

(Building-APK-install-android-studio)=
### Instalați Android Studio

- **Trebuie să fiți online tot timpul în timpul următorilor pași, deoarece Android Studio descarcă mai multe actualizări**

```{admonition} What is Android Studio?
:class: dropdown
Android Studio este un program care rulează pe calculatorul dumneavoastră. Vă permite să descărcați codul sursă de pe internet (folosind Git) și să construiți aplicații telefon inteligent (și ceasul inteligent). Nu puteți „strica” o versiune **AAPS** care funcționează în buclă pe un telefon construind o aplicație nouă sau actualizată pe calculator cu Android Studio; sunt procese complet separate. 
```

Unul dintre cele mai importante lucruri la instalarea Android Studio este **să aveți răbdare!** În timpul instalării și instalării, Android Studio descarcă multe lucruri, ce vor dura timp.

```{admonition} Different UI
:class: warning
Notă importantă: Android Studio și-a schimbat interfața în ultimele versiuni. Acest ghid arată pașii cu *interfața nouă (new UI)*. Capturile de ecran au fost făcute cu „Ladybug”, deci versiunile mai noi pot arăta ușor diferit. Dacă folosiți încă interfața mai veche, poate doriți să treceți mai întâi Android Studio la interfața nouă urmând [aceste instrucțiuni](#computerbuild-NewUI).
```

Versiunea de Android Studio este foarte importantă. Vedeți instrucțiunile [de mai sus](#Building-APK-recommended-specification-of-computer-for-building-apk-file) pentru a alege versiunea corectă a Android Studio.

Descărcați versiunea actuală [a Android Studio](https://developer.android.com/studio) sau o versiune mai veche din [**Arhive**](https://developer.android.com/studio/archive) și acceptați acordurile de descărcare.

![DownloadAndroidStudio](../images/Building-the-App/010_DownloadLadybug.png)

După terminarea descărcării, porniți aplicația descărcată pentru a o instala pe calculator. S-ar putea să fie nevoie să acceptați/confirmați unele avertismente despre aplicațiile descărcate din partea Windows!

Instalați Android Studio prin apăsarea pe "Următorul", așa cum se arată în următoarele capturi de ecran. **Nu** trebuie să schimbați vreo setare!

![Welcome_to_Android_Studio_Setup](../images/Building-the-App/011_InstallLadybug.png)

Dacă vreți să economisiți spațiu pe hard disk, puteți debifa Android Virtual Device: nu este folosit pentru construirea **AAPS**.

![Choose_components](../images/Building-the-App/012_InstallLadybug.png)

![Configuration_Settings](../images/Building-the-App/013_InstallLadybug.png)

Acum apăsați pe "Instalați":

![Choose_start_Menu_Folder](../images/Building-the-App/014_InstallLadybug.png)

Odată terminat, apăsați pe "Următorul"

![Installation_Complete](../images/Building-the-App/015_InstallLadybug.png)

În ultimul pas, apăsați „Finish” pentru a porni Android Studio pentru prima dată.

![Completing_Android_Studio_Setup](../images/Building-the-App/016_InstallLadybug.png)

Veți fi întrebat dacă doriți să ajutați la îmbunătățirea Android Studio. Alegeți opțiunea dorită de dumneavoastră, nu va conta deloc pentru următorii pași.

![Help_improve_Android_Studio](../images/Building-the-App/020_ImproveAS.png)

Ecranul de întâmpinare vă salută la instalarea Android Studio. Apăsați "Următorul".

![Bine ați venit](../images/Building-the-App/022_WelcomeAndroidStudioInstallation.png)

Selectați "Standard" ca tip de instalare.

![Install_Type](../images/Building-the-App/023_DefaultInstallation.png)

Verificați setările prin apăsarea din nou pe "Următorul".

![Verify_Settings](../images/Building-the-App/024_DefaultInstallation.png)

Acum trebuie să acceptați acordurile de licență. Aveți două secțiuni (1 + 3) în partea stângă pe care trebuie să le selectați una după cealaltă și după aceea să selectați fiecare "Accept" (2 + 4) în partea dreaptă.

Apoi butonul "Terminat" (5) poate fi apăsat.

![License_Agreement](../images/Building-the-App/025_LicenseAgreement.png)

Unele pachete Android vor fi acum descărcate și instalate. Aveți răbdare și așteptați.

Când se termină, veți găsi următorul ecran unde puteți selecta "Finalizați" din nou.

![Downloading_Components](../images/Building-the-App/026_DownloadFinished.png)

Veți vedea acum ecranul de întâmpinare al Android Studio.

![Welcome_to_Android_Studio](../images/Building-the-App/031_WelcomeAndroidStudio.png)


(Building-APK-download-AAPS-code)=
### Descărcați codul AAPS

```{admonition} Why can it take a long time to download the AAPS code?
:class: dropdown

Prima dată când se descarcă **AAPS**, Android Studio se conectează prin internet la site-ul GitHub pentru a descărca codul sursă al **AAPS**. Aceasta ar trebui să dureze aproximativ 1 minut. 

Android Studio va folosi apoi **Gradle** (un instrument de dezvoltare pentru aplicații Android) pentru a identifica celelalte componente necesare construirii pe calculatorul dumneavoastră. 
```

Pe ecranul de întâmpinare Android Studio, verificați că „**Projects**” (1) este evidențiat în stânga.

Apoi apăsați „**Clone Repository**” (2) în dreapta:

![Get_from_VCS](../images/Building-the-App/032_GetVCS.png)

Acum îi vom spune aplicației Android Studio de unde să obțină codul:

![Get from Version Control](../images/Building-the-App/033_CloneGit.png)

* "Adresa URL a depozitului" ar trebui selectată (implicit) în stânga (1).
* "Git" ar trebui selectat (implicit) ca versiune de control (2).
* Acum copiați acest URL:
    ```
    https://github.com/nightscout/AndroidAPS.git
    ```
    și inserați-l în caseta de text URL (3).

* Verificați ca dosarul implicit pentru salvarea codului clonat să nu existe deja pe calculatorul dumneavoastră (4). Îl puteți schimba într-un alt dosar, dar nu uitați unde l-ați stocat!
* Acum apăsați pe butonul "Clonați" (5).

```{admonition} INFORMATION
:class: note
Notați directorul. Aici este stocat codul dumneavoastră sursă!
```

Veți vedea acum un ecran care vă va spune că depozitul este clonat:

![cloning_repository](../images/Building-the-App/034_CloningProgress.png)

La un moment dat, Android Studio se va închide și va începe din nou. S-ar putea să fiți întrebat dacă doriți să aveți încredere în proiect. Apăsați pe "Aveți încredere în proiect":

  ![Trust project](../images/Building-the-App/035_TrustProject.png)


Doar pentru utilizatorii de Windows: Dacă firewall-ul solicită permisiune, permiteți accesul:

 ![Java permisiuni Firewall](../images/Building-the-App/AndroidStudio361_18.png)

După ce depozitul este clonat cu succes, Android Studio va deschide proiectul clonat.

(computerbuild-NewUI)=
```{admonition} New UI
:class: note
Android Studio și-a schimbat recent interfața. Instalările noi de Android Studio folosesc implicit interfața nouă (new UI)!

Doar dacă Android Studio arată diferit, poate fi nevoie să treceți la interfața nouă:
Apăsați meniul hamburger din stânga sus, apoi selectați **Settings** (sau **Preferences** pe calculatoarele Apple).
În **Appearance & Behavior**, mergeți la **New UI** și bifați **Enable new UI**. Apoi reporniți Android Studio pentru a o folosi.

Dacă nu găsiți opțiunea **New UI**, nu vă faceți griji: o folosiți deja!
```


După ce s-a deschis Android Studio, așteptați cu răbdare (poate dura câteva minute) și, mai ales, **nu** actualizați proiectul așa cum sugerează fereastra pop-up.

Android Studio va începe automat o "sincronizare proiect Gradle", care va dura câteva minute până se termină. Îl puteți vedea (încă) cum rulează:

![AS_download_dependencies](../images/Building-the-App/036_GradleSyncing.png)

```{admonition} NEVER UPDATE GRADLE!
:class: warning

Android Studio poate recomanda actualizarea sistemului gradle. **Nu actualizați niciodată gradle!** Aceasta va duce la dificultăți.
```

Doar pe calculatoarele cu Windows: este posibil să primiți o notificare despre Windows Defender: apăsați **Automatically** și confirmați; construirea va rula mai repede!

![Windows Defender](../images/Building-the-App/037_WindowsDefender.png)


Puteți lăsa sincronizarea Gradle să ruleze și să urmați deja pașii următori.

(Building-APK-set-git-path-in-preferences)=
### Setați calea Git în preferințele Android Studio

Acum îi vom spune aplicației Android Studio unde să găsească Git, pe care l-ați instalat [mai devreme](#install-git-if-you-dont-have-it).

* Doar pentru utilizatorii de Windows: asigurați-vă că ați repornit calculatorul după [instalarea Git](#install-git-if-you-dont-have-it). Dacă nu, reporniți acum și redeschideți Android Studio

În colțul din stânga sus al **Android Studio**, deschideți meniul hamburger și navigați la **File** > **Settings** (pe Windows) sau la **Android Studio** > **Preferences** (pe Mac). Se deschide fereastra următoare: apăsați pentru a extinde lista **Version Control** (1) și selectați **Git** (2)

![Version_control_Git](../images/Building-the-App/038_SettingsGit.png)

Verificați dacă **Android Studio** poate găsi automat calea corectă **Path to Git executable** (calea către executabilul Git), apăsând butonul „Test” (1):

![Git Executable](../images/Building-the-App/039_GitTest.png)


Dacă setarea automată reușește, versiunea curentă de **Git** va fi afișată lângă cale.

   ![Git_version_displayed](../images/Building-the-App/039_GitTestSuccess.png)


Dacă **git.exe** nu este găsit automat sau dacă apăsarea pe „Test” dă o eroare, puteți fie să
* introduceți manual calea pe care ați notat-o [mai devreme](#BuildingAaps-steps-for-installing-git), sau
* apăsați pictograma dosarului (1) și navigați manual la directorul în care a fost instalat **git.exe** [mai devreme](#BuildingAaps-steps-for-installing-git)
* Verificați setările cu butonul **Test**!

  ![Git not found](../images/Building-the-App/039_GitTestError.png)

(Building-APK-generate-signed-apk)=
### Construiți APK "semnat" AAPS

```{admonition} Why does the AAPS app need to be "signed"?
:class: dropdown

Android cere ca fiecare aplicație să fie _semnată_, pentru a garanta că poate fi actualizată ulterior doar din aceeași sursă de încredere care a publicat aplicația originală. Pentru mai multe informații despre acest subiect, urmați [acest link](https://developer.android.com/studio/publish/app-signing.html#generate-key). 

În cazul nostru, aceasta înseamnă doar că generăm un fișier de semnare, numit „keystore”, și îl folosim când construim aplicația **AAPS**.
```


**Important: asigurați-vă că sincronizarea gradle s-a încheiat cu succes înainte de a continua!**


Apăsați pe meniul hamburger din stânga sus pentru a deschide bara de meniu. Selectați **Build** (1), apoi selectați **Generate Signed App Bundle / APK** (2)

![Construiți apk](../images/Building-the-App/040_GenerateSignedAPK.png)

Selectați „APK” (1) în loc de „Android App Bundle” și apăsați „Next” (2):

![APK in loc de pachet](../images/Building-the-App/041_APK.png)

În ecranul următor, asigurați-vă că „Module” este setat la „AndroidAPS.app” (1). Partea dinaintea „.app” este numele dosarului în care ați clonat codul.

(Building-APK-wearapk)=
```{admonition} INFORMATION!
:class: note
Dacă vreți să creați apk-ul pentru ceas, trebuie să selectați acum AndroidAPS.wear!
```
![Create_key_store](../images/Building-the-App/042_CreateNewKey.png)

Apăsați pe "Creați nou..." (2) pentru a începe să creați propriul fișier keystore.

```{admonition} INFORMATION!
:class: note
Va trebui să creați keystore-ul o singură dată.
Dacă ați mai construit AAPS, NU creați un keystore nou, ci selectați-l pe cel existent și introduceți parolele acestuia!
```

**_Notă:_** Keystore-ul este un fișier în care sunt stocate informațiile pentru semnarea aplicației. Este criptat și informația este securizată cu parole.

![Create key store (crearea keystore-ului)](../images/Building-the-App/043_Keystore.png)

* Apăsați pe simbolul "dosar" (1) pentru a selecta o cale pe calculator pentru fișierul dumneavoastră keystore.

  **Nu** folosiți dosarul în care ați stocat codul sursă, ci un dosar pe care l-ați transfera și pe un calculator nou.

```{admonition} WARNING!
:class: warning
Notați-vă unde este stocat keystore-ul. Veți avea nevoie de el când veți construi următoarea actualizare AAPS!
```

* Acum alegeți o parolă simplă (și notați-o), introduceți-o în caseta cu parolă (2), și confirmați (2).

  Parolele pentru fișierul keystore și cheia nu trebuie să fie sofisticate. Dacă vă pierdeți parola în viitor, consultați [Reinstalarea AAPS cu un keystore nou](#reinstall-aaps).

```{warning}
**Evitați caracterele speciale în parole.** Folosiți doar litere și cifre pentru parolele keystore-ului și ale cheii. În special, nu folosiți `$`, un backtick, `"` sau `\`. Dacă veți trece ulterior la [Construirea în browser](#aaps-ci-option2) și veți refolosi acest keystore, aceste caractere pot face ca pasul de semnare să eșueze; consultați [Construirea în browser: depanare](#aaps-ci-password-special-characters).
```

* Aliasul implicit (3) pentru cheia dumneavoastră este "key0", lăsați acest lucru neschimbat.

* Acum aveți nevoie de o parolă pentru cheia dumneavoastră. Pentru a-l păstra simplu, dacă doriți, puteți utiliza aceeași parolă pe care ați folosit-o mai sus pentru fișierul keystore. Introduceți o parolă (4) și confirmați-o.

```{admonition} WARNING!
:class: warning
Notați aceste parole! Veți avea nevoie de ele când construiți următoarea actualizare AAPS!
```

* Valabilitatea este în mod implicit de 25 de ani, lăsați-o așa cum este.

* Introduceți prenumele și numele (5). Nu trebuie adăugate alte informații, dar sunteți liber să le completați (6-7).

* Apăsați "OK" (8) pentru a continua:


Pe pagina **Generate signed App Bundle or APK** va fi afișată acum calea către keystore. Acum reintroduceți parola pentru Key Store (1) și parola Key (2) și bifați căsuța (3) pentru memorarea parolelor, astfel încât să nu fie nevoie să le introduceți din nou data viitoare când generați fișierul APK (de exemplu, atunci când faceți actualizarea la o versiune nouă de AAPS). Apăsați pe "Următorul" (4):

![Rețineți parolele](../images/Building-the-App/044_RememberPwd.png)


Pe ecranul următor, selectați varianta de construire „fullRelease” (1) și apăsați „Create” (3). Ar trebui să rețineți dosarul de destinație afișat la (2), deoarece mai târziu veți găsi acolo fișierul apk construit!

   ![Selectați varianta de construire](../images/Building-the-App/045_BuildPath.png)

Android Studio va construi acum apk-ul **AAPS**. Acesta va arăta „Gradle Build rulează” (2) în dreapta jos. Procesul durează o vreme, în funcție de calculator și de conexiunea la internet, deci **aveți răbdare!** Dacă vreți să urmăriți progresul construirii, apăsați pe micul ciocan „build” (1) din partea de jos a Android Studio:

![Gradle Running](../images/Building-the-App/046_BuildRunning.png)

Acum puteți urmări progresul construirii:

![Android_Studio_building](../images/Building-the-App/047_BuildDetails.png)

Android Studio va afișa informația "CONSTRUIRE REUȘITĂ" după ce construcția este finalizată. Este posibil să vedeți o notificare de tip fereastră emergentă (pop-up) pe care puteți apăsa pentru a selecta "localizați". Dacă l-ați ratat, apăsați pictograma de notificări (1) pentru a afișa Notifications, apoi apăsați **locate** (2):

![Construirea s-a încheiat](../images/Building-the-App/049_ReopenNotification.png)

**_Dacă construirea nu a reușit, consultați [secțiunea Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)._**

În caseta de Notificări, apăsați pe linkul albastru "localizați":

![Localizarea fișierului construit](../images/Building-the-App/048_BuildFinished.png) Se va deschide managerul de fișiere și vă va arăta fișierul apk pe care tocmai l-ați construit.

   ![Locația fișierului apk](../images/Building-the-App/050_LocateAPK.png)

Felicitări! Acum că ați construit fișierul apk **AAPS**, îl veți transfera pe telefon în secțiunea următoare a documentației.

```{tip}
Dacă credeți că ați putea dori în viitor să folosiți un ceas inteligent Android Wear, acesta este cel mai bun moment pentru a construi apk-ul AAPS Wear, pentru a fi sigur că se va sincroniza cu apk-ul AAPS.
```

Treceți la etapa următoare: [Transferul și instalarea **AAPS**](../SettingUpAaps/TransferringAndInstallingAaps.md).



