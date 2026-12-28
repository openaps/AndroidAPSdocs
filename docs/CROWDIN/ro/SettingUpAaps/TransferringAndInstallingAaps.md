(transferring-and-installing-aaps-on-your-smartphone)=

# Transferul și instalarea AAPS

În secțiunea anterioară, [Construirea **AAPS**](../SettingUpAaps/BuildingAaps.md), ați construit aplicația AAPS</strong> **(care este un fișier apk) pe un computer.</p>

Următorii pași sunt să **transferați** fișierul APK **AAPS** (precum și alte aplicații de care puteți avea nevoie, cum ar fi BYODA, xDrip sau altă aplicație receptor CGM) pe telefonul dumneavoastră Android, apoi să **instalați** aplicația sau aplicațiile. După instalarea **AAPS** pe telefonul inteligent, veți putea trece la [**configurarea buclei AAPS**](../SettingUpAaps/SetupWizard.md).

Această pagină explică și [verificarea dezvoltatorilor Android](#android-developer-verification), o schimbare pe care Google o introduce din septembrie 2026 și care afectează instalarea aplicațiilor construite de dumneavoastră, precum și [metodele gratuite de instalare](#android-developer-verification-free-methods) care continuă să funcționeze după această schimbare.

```{contents} Table of contents
:depth: 1
:local: true
```

## Instalarea AAPS prin apăsarea fișierului APK

În prezent, instalați **AAPS** transferând fișierul APK pe telefon și deschizându-l (apăsându-l). Există mai multe modalități de a transfera fișierul APK **AAPS** de pe computer pe telefonul inteligent. Aici explicăm două căi diferite:

* Opțiunea 1 - Folosiți Google drive (Gdrive)
* Opțiunea 2 – Utilizarea unui cablu USB

Vă rugăm să rețineți că transferul prin e-mail poate provoca dificultăți și este descurajat.

```{admonition} Android developer verification
:class: warning
Google introduce [verificarea dezvoltatorilor Android](#android-developer-verification) din septembrie 2026 (începând cu Brazilia, Indonezia, Singapore și Thailanda; în toată lumea în 2027). Acolo unde este aplicată, instalarea unui APK prin apăsarea fișierului — așa cum este descrisă în ambele opțiuni de mai jos — este blocată. În acest caz, folosiți una dintre [metodele gratuite de instalare](#android-developer-verification-free-methods) de mai jos în această pagină.
```

### Opțiunea 1. Utilizați Google Drive pentru a transfera fișiere

Deschideți [Google.com](https://www.google.com/) în navigatorul de internet și autentificați-vă în contul dumneavoastră Google.

În partea dreaptă sus selectați aplicația Drive din meniul Google.

![Porniți aplicația Drive](../images/install/GoogleDriveInWebbrowser.png)

Apăsați **Nou** în stânga sus (sau faceți clic dreapta pe o zonă goală de sub fișierele și dosarele dumneavoastră) și selectați **Încărcare fișier**.

![Încărcați fișierul apk cu aplicația Google Drive](../images/install/GoogleDriveUploadFile.png)

Fișierul apk ar trebui să fie acum încărcat pe Google Drive.

#### Utilizați aplicația Google Drive pentru a executa fișierul apk pentru instalare

Comutați la mobil și porniți aplicația Google Drive. Este o aplicație preinstalată și poate fi găsită în locul în care celelalte aplicații Google sunt localizate sau prin căutarea numelui aplicației.

![porniți aplicația Google Drive](../images/install/GoogleDriveMobileAPPLaunch.png)

Porniți instalarea apk apăsând numele fișierului în aplicația Google Drive de pe telefon.

![lansați instalarea apk](../images/install/GoogleDriveMobileUploadedAPK.png)

Dacă primiți o notificare de securitate care spune că momentan nu aveți voie să instalați aplicații din Google Drive, apăsați „Setări” și permiteți acest lucru pentru scurt timp, apoi interziceți-l din nou după aceea, deoarece este un risc de securitate să îl lăsați activat tot timpul.

![Notificare de securitate Google Drive](../images/install/GoogleDriveMobileMissingSecuritySetting.png)

![Notificare de securitate Google Drive](../images/install/GoogleDriveMobileSettingSecuritySetting.png)

După ce instalarea se termină, ați încheiat acest pas.

Ar trebui să vedeți pictograma **AAPS** și să puteți deschide aplicația.

```{warning}
**NOTIFICAT DE SIGURANȚĂ**
V-ați amintit să nu permiteți instalarea de pe Google Drive?
```

Vă rugăm să continuați cu [configurarea buclei AAPS](../SettingUpAaps/SetupWizard.md).

### Opțiunea 2. Utilizați un cablu USB pentru a transfera fișiere

A doua metodă de transfer al fișierului apk AAPS este cu un [cablu USB](https://support.google.com/android/answer/9064445?hl=en).

Transferați fișierul din locul său de pe calculator în dosarul "Descărcări" de pe telefon.

Pe telefon, va trebui să permiteți instalarea din surse necunoscute. Explicații despre cum să faceți acest lucru pot fi găsite pe internet (_spre exemplu_ [aici](https://www.expressvpn.com/de/support/vpn-setup/enable-apk-installs-android/) sau [aici](https://www.androidcentral.com/unknown-sources)).

După ce ați transferat fișierul prin tragere, deschideți dosarul „Descărcări” de pe telefon și apăsați fișierul apk AAPS:

![Fișierul apk din dosarul Descărcări](../images/install/install_01_downloads_apk.png)

La prima instalare, Android vă spune că telefonul nu are voie să instaleze aplicații necunoscute din această sursă. Apăsați „**Setări**”:

![Notificare de securitate pentru aplicații necunoscute](../images/install/install_02_unknown_apps_notice.png)

Activați „**Permiteți din această sursă**”, apoi reveniți:

![Permiteți din această sursă activat](../images/install/install_04_unknown_apps_allowed.png)

Apăsați din nou fișierul apk și selectați „**Instalați**”:

![Solicitarea de instalare](../images/install/install_05_install_prompt.png)

Când instalarea s-a încheiat, apăsați „**Deschideți**” pentru a porni **AAPS** sau „**Gata**” pentru a-l deschide mai târziu:

![Aplicația instalată](../images/install/install_07_app_installed.png)

```{warning}
**NOTĂ IMPORTANTĂ DE SIGURANȚĂ**
Nu uitați să dezactivați din nou „Permiteți din această sursă” după instalare, deoarece este un risc de securitate să îl lăsați activat tot timpul.
```

Vă rugăm să continuați cu [configurarea buclei AAPS](../SettingUpAaps/SetupWizard.md).

(transferring-installing-play-protect-warning)=
## Avertisment Google Play Protect

Când instalați **AAPS**, Google Play Protect vă poate avertiza că aplicația nu este sigură, că a fost construită pentru o versiune mai veche de Android și că nu include cele mai recente protecții de confidențialitate.

![Avertisment Google Play Protect](../images/troubleshooting/InstallGPP.png)

Acest lucru este normal pentru o aplicație pe care ați construit-o singur. Apăsați **Mai multe detalii**, apoi **Instalați oricum**.

Dacă instalarea este **blocată** cu un mesaj despre un dezvoltator neverificat (nu doar un avertisment), consultați mai jos [Verificarea dezvoltatorilor Android](#android-developer-verification).

(android-developer-verification)=

## Verificarea dezvoltatorilor Android

Google introduce **verificarea dezvoltatorilor Android**: pe majoritatea telefoanelor Android, aplicațiile se vor instala doar dacă au fost înregistrate la Google de un dezvoltator verificat. Aceasta se aplică și aplicațiilor instalate dintr-un fișier APK („sideloading”) — adică modul în care instalați aplicația **AAPS** construită de dumneavoastră.

### Ce se schimbă

Când instalați **AAPS** pe un telefon cu servicii Google (un dispozitiv Android „certificat” — practic orice telefon vândut cu Play Store), Android va verifica dacă aplicația provine de la un dezvoltator înregistrat la Google. Dacă nu, instalarea obișnuită prin apăsarea fișierului APK este blocată.

**Verificarea are loc la instalarea sau la actualizarea unei aplicații.** Ea nu elimină aplicațiile care sunt deja instalate și rulează.

Google introduce treptat această verificare:

| Când               | Ce se întâmplă                                                                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| August 2026        | Conturile gratuite de dezvoltator cu „distribuție limitată” sunt deschise în toată lumea, iar „fluxul avansat” începe să fie livrat pe telefoane                    |
| 30 septembrie 2026 | Verificarea este aplicată în **Brazilia, Indonezia, Singapore și Thailanda**, pentru aplicațiile instalate din Google Play și din alte câteva magazine de aplicații |
| 2027               | Aplicarea se extinde în **restul lumii** și la **toate instalările**, inclusiv fișierele APK                                                                        |

Google publică detaliile pe paginile [Android developer verification](https://developer.android.com/developer-verification), inclusiv un [FAQ](https://developer.android.com/developer-verification/guides/faq). Google poate încă ajusta datele și detaliile; această pagină va fi actualizată pe măsură ce introducerea avansează.

### Mă afectează acest lucru?

- **Construirea AAPS nu este afectată deloc.** [Construirea în browser](#browser-build), [construirea cu Android Studio](ComputerBuild.md) și [construirea din linia de comandă](CLIBuild.md) funcționează exact ca înainte, iar keystore-ul dumneavoastră nu se schimbă.
- **AAPS-ul dumneavoastră actual continuă să funcționeze.** Verificarea se face doar la instalarea sau la actualizarea unei aplicații.
- **Dacă locuiți în Brazilia, Indonezia, Singapore sau Thailanda:** din 30 septembrie 2026, verificarea este aplicată pentru aplicațiile instalate din Google Play și din alte câteva magazine de aplicații. Google precizează că instalarea directă a unui fișier APK nu este acoperită de acest prim pas, deci **AAPS** ar trebui să se instaleze în continuare ca de obicei. Cu toate acestea, pregătiți de pe acum una dintre [metodele gratuite de instalare](#android-developer-verification-free-methods) de mai jos, ca să nu fiți luat prin surprindere dacă lucrurile se schimbă.
- **Dacă locuiți în altă parte:** nu se schimbă nimic pentru dumneavoastră înainte de 2027, iar a nu face nimic deocamdată este o alegere legitimă. Dar configurați una dintre [metodele gratuite de instalare](#android-developer-verification-free-methods) de mai jos cât timp nimic nu este defect: să descoperiți blocarea chiar în ziua în care o actualizare este refuzată, având în față așteptarea de 24 de ore a [fluxului avansat](#android-developer-verification-advanced-flow), este momentul nepotrivit.
- **Telefoane vechi:** verificarea se aplică telefoanelor cu Android 7 sau mai nou, adică tuturor telefoanelor care pot rula **AAPS**.

(android-developer-verification-free-methods)=

## Moduri gratuite de a instala AAPS

**Nu** trebuie să plătiți nimic către Google pentru a continua să folosiți **AAPS**. Există mai multe metode gratuite; alegeți-o pe cea care se potrivește situației dumneavoastră.

```{admonition} Which method should I use?
:class: tip
- Aveți un **computer** (indiferent cum ați construit **AAPS**): folosiți [ADB](#android-developer-verification-adb) sau, dacă preferați să evitați linia de comandă, [instalatorul web](#android-developer-verification-web). Ambele sunt scutite de verificare, nu au limite și nu necesită un cont Google.
- **Nu aveți deloc computer**: folosiți [fluxul avansat](#android-developer-verification-advanced-flow) pe telefon.
- Preferați să vă înregistrați la Google pentru ca instalarea obișnuită, prin „apăsarea APK-ului”, să continue să funcționeze: există un [cont gratuit cu distribuție limitată](#android-developer-verification-limited-account), dar nu a fost testat cu **AAPS**.
```

(android-developer-verification-adb)=

### Opțiunea 1: Instalare cu ADB (este nevoie de un computer)

ADB (Android Debug Bridge) este instrumentul oficial Google pentru instalarea aplicațiilor de pe un computer pe un telefon, printr-un cablu USB. Google a confirmat că **aplicațiile instalate cu ADB nu necesită verificare** — nu există perioadă de așteptare, nici limită de dispozitive, nici înregistrare.

Pregătire făcută o singură dată:

1. Pe telefon, activați opțiunile ascunse pentru dezvoltatori: mergeți la **Setări** > **Despre telefon** (pe unele telefoane **Informații software**) și apăsați de șapte ori **Număr versiune**, până când telefonul confirmă că sunteți dezvoltator.
1. Reveniți la **Setări** principale, deschideți noua intrare **Opțiuni dezvoltator** și activați **Depanare USB**.
1. Pe computer, asigurați-vă că ADB este disponibil:
   - Dacă folosiți **Android Studio**, ADB este deja instalat odată cu acesta.
   - Altfel, descărcați [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) gratuite de la Google și dezarhivați dosarul. Nu este nevoie de instalare; ADB este programul `adb` din acel dosar.

Instalarea (și, ulterior, actualizarea) **AAPS**:

1. Conectați telefonul la computer cu un cablu USB. Nu este nevoie să transferați mai întâi fișierul APK pe telefon: ADB îl trimite direct de pe computer.
1. Pe telefon, acceptați solicitarea **Permiteți depanarea USB?** (doar prima dată).
1. Pe computer, deschideți un terminal (linia de comandă) în dosarul care conține ADB și fișierul APK **AAPS** și rulați:

   ```
   adb install -r app-full-release.apk
   ```

   Înlocuiți `app-full-release.apk` cu numele real al fișierului dumneavoastră APK. Opțiunea `-r` actualizează un **AAPS** deja instalat, păstrând toate datele și setările acestuia.

1. Așteptați până când este afișat `Success`. **AAPS** este acum instalat pe telefonul dumneavoastră.

Aceeași comandă se folosește pentru fiecare actualizare viitoare. [Paginile Wear OS](../WearOS/WearOsSmartwatch.md) folosesc deja ADB în același mod pentru a instala aplicația pentru ceas.

Dacă preferați să nu folosiți un cablu: pe Android 11 și mai nou, **depanarea wireless** (tot în **Opțiuni dezvoltator**) poate face același lucru prin Wi-Fi, după o asociere făcută o singură dată cu un cod afișat pe telefon.

(android-developer-verification-web)=

### Opțiunea 2: Instalare dintr-o pagină web (computer, fără linie de comandă)

Dacă linia de comandă nu este pentru dumneavoastră, o pagină web poate face exact ce face ADB, direct din browser. Deoarece comunică cu telefonul prin același mecanism ca ADB, are **aceeași scutire de verificare** — dar nu aveți nimic de descărcat, niciun dosar de dezarhivat și nicio comandă de scris.

Aceasta este cea mai simplă variantă dacă ați folosit [construirea în browser](#browser-build) și nu ați deschis niciodată o linie de comandă.

1. Activați **Depanare USB** pe telefon (pașii 1 și 2 din [metoda ADB](#android-developer-verification-adb) de mai sus — configurare făcută o singură dată).
1. Deschideți **[instalatorul web AAPS](#web-installer)** în browser.
1. Conectați telefonul cu un cablu USB și urmați instrucțiunile de pe pagină: conectați, alegeți fișierul APK și instalați.

Trei lucruri de reținut:

- Funcționează doar în **Chrome, Edge sau Opera**. Firefox și Safari nu pot comunica cu dispozitivele USB.
- Doar un singur program poate folosi conexiunea ADB a telefonului la un moment dat, deci **închideți Android Studio** (sau orice altceva care folosește ADB) înainte de conectare.
- O pagină web conectată în acest mod primește control complet asupra telefonului dumneavoastră. **Folosiți doar adresa de mai sus**, din documentația **AAPS** — niciodată o pagină de instalare găsită printr-un motor de căutare. Instalatorul web **AAPS** rulează integral în browserul dumneavoastră: fișierul APK nu este încărcat nicăieri.

```{admonition} No computer? A second phone works too
:class: tip
Instalatorul web funcționează și din **Chrome pe alt telefon Android**, cu un cablu USB-C la USB-C — astfel, un părinte poate instala **AAPS** pe telefonul copilului fără să existe un computer în casă.
```

(android-developer-verification-advanced-flow)=

### Opțiunea 3: „Fluxul avansat” pe telefon (nu este nevoie de computer)

Google oferă o ieșire de urgență pentru utilizatorii experimentați care înțeleg riscurile instalării aplicațiilor neverificate, numită **flux avansat**. Google a început să îl livreze pe telefoane în august 2026, înainte de aplicarea verificării, deci îl puteți configura de pe acum. Este o configurare făcută o singură dată, pe telefonul însuși, care **durează 24 de ore**:

1. Activați opțiunile ascunse pentru dezvoltatori (vezi pasul 1 al metodei ADB de mai sus), apoi deschideți **Setări** > **Opțiuni dezvoltator** > **Aplicații de la dezvoltatori neverificați**.
1. Activați **Permiteți aplicații de la dezvoltatori neverificați**. Telefonul vă cere blocarea ecranului pentru a confirma că sunteți dumneavoastră.
1. Telefonul întreabă dacă cineva vă cere să activați această setare și explică faptul că băncile, autoritățile sau poliția nu v-ar cere niciodată acest lucru. Citiți avertismentul și confirmați că nimeni nu vă face presiuni și nu vă îndrumă (aceasta este o protecție împotriva escrocilor).
1. **Reporniți telefonul.** Aceasta începe o **perioadă de așteptare de 24 de ore**, o singură dată.
1. După 24 de ore, reveniți la **Setări** > **Opțiuni dezvoltator** > **Aplicații de la dezvoltatori neverificați** pentru a încheia configurarea.
1. Alegeți dacă permiteți aplicațiile neverificate timp de **7 zile** sau **pe termen nelimitat**. Pentru **AAPS**, alegeți **pe termen nelimitat**, altfel următoarea actualizare va fi blocată după trecerea celor 7 zile.

După această configurare, instalarea sau actualizarea APK-ului **AAPS** funcționează ca în prezent, cu un avertisment în plus că aplicația provine de la un dezvoltator neverificat — apăsați **Instalați oricum**.

Bine de știut:

- Puteți dezactiva din nou **Opțiuni dezvoltator** după aceea: fluxul avansat rămâne activat. De asemenea, Google nu oferă aplicațiilor (cum ar fi aplicațiile bancare) nicio posibilitate de a detecta că fluxul avansat este activat.
- Dacă dezactivați fluxul avansat, instalarea **sau actualizarea** **AAPS** este din nou blocată (**AAPS** instalat continuă să funcționeze). Aveți la dispoziție 10 minute pentru a-l reactiva; după aceea, perioada de așteptare de 24 de ore începe din nou.
- Schimbarea ceasului telefonului nu scurtează perioada de așteptare, iar ADB nu o poate sări.
- Google precizează că alegerea dumneavoastră urmează contul dumneavoastră Google pe celelalte dispozitive, deci un telefon nou nu ar trebui să însemne încă o așteptare de 24 de ore.
- Dacă nu găsiți **Aplicații de la dezvoltatori neverificați** în opțiunile pentru dezvoltatori, telefonul dumneavoastră nu a primit încă această funcție. Ea este livrată de o componentă de sistem numită **Android Developer Verifier**, pe care Google o distribuie treptat prin Play Store. Puteți accelera procesul deschizând **Android Developer Verifier** în Play Store.

```{note}
Google descrie aceasta ca pe o primă versiune și poate încă schimba ecranele și pașii; această secțiune va fi actualizată cu capturi de ecran odată ce versiunea finală este disponibilă.
```

(android-developer-verification-limited-account)=

### Opțiunea 4: Înregistrare la Google (cont gratuit cu distribuție limitată)

Google oferă un tip **gratuit** de cont de dezvoltator pentru pasionați și uz personal, numit **cont cu distribuție limitată**, deschis tuturor din august 2026:

- **Fără act de identitate** și **fără taxă** (spre deosebire de contul de dezvoltator plătit, care nu este necesar pentru uzul personal al **AAPS**). Aveți nevoie de un cont Google cu verificare în doi pași, de un profil de plăți Google cu numele și adresa dumneavoastră legale și de o adresă de e-mail de contact.
- Înregistrați numele pachetului aplicației în Google Android Developer Console și autorizați telefoanele pe care poate fi instalată, până la **20 de dispozitive**, printr-o confirmare cu un cod QR sau un link între telefon și consolă.
- După înregistrare, instalarea obișnuită (apăsarea fișierului APK) funcționează din nou pe telefoanele autorizate, fără ADB și fără fluxul avansat.
- Un cont cu distribuție limitată poate fi ulterior transformat într-un cont complet, dar nu și invers.

```{warning}
Google nu a explicat cum funcționează înregistrarea atunci când mulți oameni construiesc aceeași aplicație open-source: fiecare **AAPS** construit de utilizator folosește același nume de pachet (`info.nightscout.androidaps`) cu o cheie de semnare diferită, iar FAQ-ul Google precizează că un nume de pachet deja folosit de alții nu poate fi revendicat direct și necesită o verificare suplimentară. Rezultatul unei astfel de verificări nu este cunoscut, iar contul de dezvoltator plătit (25 USD și act de identitate) nu ajută aici: plata elimină doar limita de 20 de dispozitive, nu verificarea numelui pachetului.

Din acest motiv, instrucțiunile pas cu pas nu pot fi scrise încă. Această secțiune va fi completată după ce înregistrarea va fi testată cu **AAPS**. Între timp, ADB, instalatorul web și fluxul avansat de mai sus sunt alternative sigure.
```

## Ce nu se schimbă

- Construirea **AAPS** de către dumneavoastră, cu oricare dintre cele trei [metode de construire](BuildingAaps.md).
- Contul dumneavoastră GitHub, depozitul de construire (AAPS Builder) sau fork-ul și keystore-ul.
- Aplicația **AAPS** instalată, setările dumneavoastră și [obiectivele](CompletingTheObjectives.md).
- Telefoanele fără servicii Google și, în general, [instalările cu ADB](#android-developer-verification-adb).

## Unde să obțineți ajutor

1. **Citiți** [FAQ-ul Google despre verificarea dezvoltatorilor](https://developer.android.com/developer-verification/guides/faq) pentru întrebări despre verificarea în sine.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md), dacă o instalare este blocată.
3. Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, țara dumneavoastră și mesajul exact afișat când instalarea eșuează.

```{toctree}
:hidden:

Instalator web AAPS <WebInstaller.md>
```
