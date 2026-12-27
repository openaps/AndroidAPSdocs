(aaps-builder)=

# Construire în browser cu AAPS Builder

```{note}
Aceasta este metoda recomandată pentru a construi AAPS de pe un **telefon Android**. Funcționează și din browserul oricărui computer. Pentru celelalte moduri de a construi de pe un computer sau de pe un iPhone, vedeți prezentarea generală [Construire în browser](BrowserBuild.md).
```

```{contents} In this page
:backlinks: entry
:depth: 2
```

**AAPS Builder** construiește pentru dumneavoastră aplicația AAPS în GitHub, site-ul gratuit de găzduire a codului. Nu trebuie să instalați nimic pe telefon și nu trebuie să deschideți niciun fișier de pregătire.

O pagină de configurare vă ghidează prin proces. Prima dată durează aproximativ 10 minute:

1. Creați propria **copie privată** a AAPS Builder în contul dumneavoastră GitHub: pagina de configurare deschide GitHub cu totul completat, dumneavoastră doar confirmați. Workflow-ul de construire, fișierul care spune GitHub cum să construiască AAPS, este deja inclus în ea.
2. Creați sau încărcați **cheia de semnare** (keystore-ul).
3. Dați cheia depozitului dumneavoastră ca **secret** GitHub.
4. **Construiți** aplicația. O construire durează 15–30 de minute.
5. **Descărcați și instalați** aplicația pe telefon.

**Nu** trebuie să faceți fork AndroidAPS: codul sursă AAPS este descărcat la fiecare construire din depozitul oficial AndroidAPS. De asemenea, **nu** aveți nevoie de Google Drive: descărcați aplicația direct de pe GitHub.

```{admonition} Where the code comes from
:class: note

Workflow-ul de construire este întreținut de dezvoltatorii AAPS în depozitul [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), iar depozitul dumneavoastră este o copie a acestuia. [Workflow-ul](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml) din copia dumneavoastră este scurt: el rulează [pașii de construire](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/aaps-builder.yml) păstrați în acel depozit, astfel încât îmbunătățirile ajung la dumneavoastră fără nicio modificare în depozitul dumneavoastră. Puteți citi ambele fișiere. La construire, workflow-ul descarcă doar codul sursă oficial AAPS și instrumentele de construire proprii GitHub. Keystore-ul dumneavoastră nu părăsește niciodată browserul și depozitul dumneavoastră privat.
```

(aaps-builder-before-you-start)=

## Înainte de a începe

Veți avea nevoie de:

- Un **cont GitHub** (gratuit). Dacă nu aveți unul, creați-l mai întâi pe [github.com](https://github.com/signup).
- Un **browser web**: Chrome pe telefon sau orice browser pe un computer. Conectați-vă la github.com în acel browser înainte de a începe.
- **Aveți aplicația GitHub pe telefon?** Puteți să o păstrați. Unele butoane ale paginii de configurare deschid atunci aplicația în loc de Chrome. Construirea funcționează în aplicație, dar aplicația **nu poate descărca** AAPS finalizat: [pasul 5](#aaps-builder-step5) arată cum să treceți la Chrome pentru descărcare.
- **Keystore-ul existent** (fișier `.jks`), parola și aliasul acestuia, dacă ați mai construit AAPS și doriți să îl actualizați fără reinstalare.

```{warning}
**Depozitul dumneavoastră de construire trebuie să rămână privat.** Tot ce produce o construire este vizibil pentru oricine poate vedea depozitul. Pagina de configurare creează pentru dumneavoastră un depozit privat. Nu îl faceți niciodată public și nu faceți **fork** AAPS Builder în loc: un fork este întotdeauna public.

Un depozit privat primește 2000 de minute GitHub Actions gratuite pe lună, ceea ce este suficient pentru mai multe construiri.
```

```{warning}
**Cheie nouă sau cheie existentă: aceasta decide dacă puteți actualiza AAPS.**

- **Aveți deja AAPS pe telefon, construit cu un keystore pe care îl mai aveți**: alegeți **Am deja un keystore** pe pagina de configurare și încărcați-l. Următoarea construire va actualiza AAPS pe loc. Ați construit AAPS cu construirea anterioară în browser (propriul fork)? Keystore-ul dumneavoastră se află în fork: [obțineți mai întâi o copie a acestuia](#aaps-builder-from-fork).
- **Construiți AAPS pentru prima dată sau ați pierdut keystore-ul ori parola acestuia**: alegeți **Creez o cheie nouă**. O aplicație semnată cu o cheie nouă **nu poate actualiza** un AAPS semnat cu altă cheie. Trebuie să exportați setările, să copiați fișierul în afara telefonului, să dezinstalați vechiul AAPS, să instalați noul AAPS, apoi să importați setările: vedeți [Reinstalarea AAPS cu un keystore nou](#reinstall-aaps).

Folosiți apoi mereu aceeași cheie. Când creați o cheie nouă, descărcați copia de rezervă oferită de pagină și păstrați-o împreună cu parola și aliasul (`key0`) într-un loc sigur, în afara telefonului.
```

(aaps-builder-from-fork)=

## Dacă veniți de la construirea anterioară în browser (fork)

Săriți peste această secțiune dacă nu ați construit niciodată AAPS cu metoda anterioară de construire în browser (propria copie, sau fork, a AndroidAPS în GitHub, cu fișierul de pregătire și Google Drive).

Keystore-ul dumneavoastră este stocat ca secrete în fork. GitHub nu mai afișează niciodată un secret, deci nu îl puteți copia în noul dumneavoastră depozit. Obțineți mai întâi o copie a keystore-ului, apoi folosiți-o la [pasul 2](#aaps-builder-step2) cu **Am deja un keystore**.

```{warning}
Nu alegeți **Creez o cheie nouă**. AAPS construit cu o cheie nouă nu poate actualiza AAPS de pe telefonul dumneavoastră.
```

Care este cazul dumneavoastră?

- **Ați folosit Opțiunea 2** (ați încărcat propriul keystore din Android Studio) și aveți încă fișierul `.jks`, parolele și aliasul: nu aveți nimic de făcut aici. Folosiți acel fișier la pasul 2.
- **Ați folosit Opțiunea 1** (fișierul de pregătire v-a creat cheia) sau nu mai aveți fișierul keystore: exportați-l din fork așa cum este descris mai jos.

Pentru a exporta keystore-ul din fork:

1. În fork, deschideți **Settings** (setări) → **Secrets and variables** (secrete și variabile) → **Actions** (acțiuni) și adăugați un secret numit `ZIP_PASSWORD`. Alegeți o parolă cu litere englezești și cifre. Ea protejează fișierul pe care urmează să îl creați.
2. Deschideți fila **Actions** (acțiuni) a fork-ului, apăsați **CI Keystore Export**, apoi **Run workflow** (rulare workflow). Mai multe detalii: [Exportați-vă keystore-ul](#ci-keystore-export).
3. Când execuția are o bifă verde, deschideți Google Drive: fișierul `keystore.zip` se află în dosarul **AAPS** → **KeyStore**. Dacă execuția eșuează la pasul Google Drive, accesul Google Drive al fork-ului a expirat: vedeți [Jetonul de reîmprospătare Google a expirat](#aaps-ci-google-token-expired).
4. Descărcați `keystore.zip` și deschideți-l cu `ZIP_PASSWORD`: pe un computer sau pe telefon, cu o aplicație de gestionare a fișierelor care poate deschide fișiere ZIP protejate cu parolă. Conține:
   - `keystore.jks`: keystore-ul dumneavoastră,
   - `keyStoreInfo.txt`: `KEYSTORE_PASSWORD`, `KEY_PASSWORD` și `ALIAS` (de obicei `key0`) ale dumneavoastră.
5. Copiați `keystore.jks` pe telefon (sau în Google Drive, pentru a-l alege de acolo).

La [pasul 2](#aaps-builder-step2) al paginii de configurare:

1. Apăsați **Am deja un keystore**.
2. În **Fișier keystore**, alegeți `keystore.jks`.
3. În **Parola keystore**, introduceți `KEYSTORE_PASSWORD` din `keyStoreInfo.txt`.
4. În **Aliasul cheii**, alegeți sau introduceți `ALIAS` din `keyStoreInfo.txt`.
5. Dacă `KEY_PASSWORD` este diferită de `KEYSTORE_PASSWORD`, debifați **Parola cheii este aceeași cu parola keystore** și introduceți `KEY_PASSWORD`.

Păstrați `keystore.zip` și `ZIP_PASSWORD` într-un loc sigur, în afara telefonului: este copia de rezervă a cheii dumneavoastră.

Pentru a salva în Google Drive și construirile AAPS Builder, faceți [pasul 6](#aaps-builder-google-drive): pagina de configurare obține pentru dumneavoastră un nou `GDRIVE_OAUTH2`. Puteți păstra fork-ul până când AAPS construit cu AAPS Builder este instalat pe telefon.

## Deschideți pagina de configurare

**→ [Deschideți pagina de configurare AAPS Builder](#aaps-builder-setup)**

Pagina de configurare face parte din această documentație, în limba dumneavoastră. Păstrați și această pagină deschisă într-o altă filă: secțiunile de mai jos explică mai detaliat fiecare pas al paginii de configurare, cu capturi de ecran.

Pagina de configurare deschide fiecare pagină GitHub într-o filă nouă din Chrome. Pentru a reveni la pagina de configurare, apăsați butonul de file de lângă bara de adrese din Chrome (pătratul cu un număr) și alegeți pagina de configurare AAPS Builder.

![Comutatorul de file](../images/Building-the-App/CI/AapsBuilder36_TabSwitcher.png)

Pagina de configurare rulează în întregime în browserul dumneavoastră: cheia și parolele nu sunt trimise nicăieri, cu excepția secretului GitHub în care le lipiți dumneavoastră. Doar numele dumneavoastră de utilizator GitHub este trimis către GitHub, pentru a verifica dacă există. Pagina își amintește numele de utilizator GitHub și numele depozitului, astfel încât să puteți reveni oricând pentru a redeschide pagina de secrete sau construirile dumneavoastră.

![Pagina de configurare AAPS Builder](../images/Building-the-App/CI/AapsBuilder30_Step1.png)

(aaps-builder-step1)=

## Pasul 1 – Crearea depozitului privat de construire

Acest pas creează propria copie privată a AAPS Builder în contul dumneavoastră GitHub, cu workflow-ul de construire deja inclus. Numai dumneavoastră îl puteți vedea, precum și aplicațiile construite în el.

1. Asigurați-vă că v-ați conectat la github.com în acest browser.

2. În **Numele dumneavoastră de utilizator GitHub**, introduceți numele de utilizator GitHub, nu adresa de e-mail. Pagina îl verifică la GitHub: **✓ Utilizator GitHub găsit** înseamnă că este corect.

3. În **Numele depozitului dumneavoastră**, păstrați sugestia `my-aaps`. Dacă ați creat deja depozitul cu un alt nume, introduceți exact acel nume.

   ```{note}
   **Aveți deja un depozit AAPS Builder** (creat cu o versiune anterioară a paginii de configurare)? Nu creați unul nou: introduceți numele lui exact, săriți peste **Creați depozitul meu privat** și actualizați o singură dată workflow-ul acestuia, așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates). Secretele dumneavoastră rămân neschimbate. Dacă totuși doriți un depozit nou, alegeți un nume pe care nu îl aveți încă, de exemplu `my-aaps-2`, și folosiți același keystore la pasul 2.

   Nu scrieți numele fork-ului dumneavoastră AndroidAPS: un fork este public și se construiește deja cu propriul workflow **AAPS CI**.
   ```

   ![Pasul 1 al paginii de configurare, completat](../images/Building-the-App/CI/AapsBuilder31_Step1Filled.png)

4. Verificați linia **Depozitul dumneavoastră:** aceasta afișează `github.com/<numele dumneavoastră de utilizator>/my-aaps`. Pagina de configurare își amintește numele de la ultima dumneavoastră vizită: verificați-l de fiecare dată înainte de a folosi butoanele ei.

5. Apăsați **Creați depozitul meu privat**.

   ![Linia depozitului și butonul Creați depozitul meu privat](../images/Building-the-App/CI/AapsBuilder33_Step1Button.png)

6. GitHub deschide **Create a new repository** (creare depozit nou) într-o filă nouă. Totul este deja completat: sub **Start with a template** (pornire cu un șablon), șablonul `nightscout/aaps-builder` cu **Include all branches** (includeți toate ramurile) dezactivat, iar sub **General**, contul dumneavoastră ca **Owner** (proprietar) și numele pe care l-ați ales.

   ![Pagina GitHub „Create a new repository” (creare depozit nou)](../images/Building-the-App/CI/AapsBuilder32_GitHubNewRepo.png)

   Nu schimbați nimic.

7. Derulați în jos: sub **Configuration** (configurație), **Choose visibility** (alegeți vizibilitatea) este deja **Private** (privat). Apăsați butonul verde **Create repository** (creare depozit).

   ![Vizibilitate Private și butonul Create repository](../images/Building-the-App/CI/AapsBuilder34_GitHubCreate.png)

   GitHub afișează noul dumneavoastră depozit: acesta conține un dosar `.github` (cu workflow-ul de construire) și un fișier `README.md`. **Reveniți la fila paginii de configurare** pentru pasul 2: apăsați butonul de file de lângă bara de adrese din Chrome și alegeți pagina de configurare.

   ![Depozit nou](../images/Building-the-App/CI/AapsBuilder35_RepoCreated.png)

```{warning}
**Noul dumneavoastră depozit este gol**, fără fișiere? Nu a fost creat din șablon și nu poate construi. Ștergeți-l (**Settings** (setări) → partea de jos a paginii → **Delete this repository** (ștergere depozit)), apoi apăsați din nou **Creați depozitul meu privat** pe pagina de configurare.
```

```{tip}
GitHub afișează **my-aaps already exists in this account** (my-aaps există deja în acest cont)? Aveți deja depozitul: închideți fila GitHub și continuați cu pagina de configurare. Dacă cheia dumneavoastră este deja în el, continuați cu [pasul 4](#aaps-builder-step4). Consultați [depanarea](#aaps-builder-ts-repo-exists).
```

(aaps-builder-step2)=

## Pasul 2 – Cheia de semnare

Aplicația trebuie semnată cu propria cheie. Alegeți una dintre cele două file. Citiți mai întâi [avertismentul despre cheia nouă sau cheia existentă](#aaps-builder-before-you-start).

![Pasul 2 al paginii de configurare: cele două opțiuni pentru cheie](../images/Building-the-App/CI/AapsBuilder40_Step3.png)

### Am deja un keystore

1. Apăsați **Am deja un keystore**.
2. În **Fișier keystore**, alegeți fișierul `.jks` (sau `.keystore`, `.p12`, `.pfx`). Pe un telefon, copiați mai întâi fișierul pe telefon sau în Google Drive.
3. În **Parola keystore**, introduceți parola keystore-ului.
4. În **Aliasul cheii**, alegeți aliasul din listă sau introduceți-l dacă nu există listă. Pentru keystore-urile create cu Android Studio, este de obicei `key0`.
5. Dacă parola cheii este diferită de parola keystore-ului, debifați **Parola cheii este aceeași cu parola keystore** și introduceți parola cheii.
6. Apăsați **Verificați și continuați**.

Pagina verifică parola și aliasul pe dispozitivul dumneavoastră. **Keystore în ordine! Continuați cu pasul 3.** înseamnă că totul este în ordine. Dacă spune că parola va fi verificată la construire, continuați oricum: construirea vă anunță dacă ceva nu este în regulă.

### Creez o cheie nouă

1. Apăsați **Creez o cheie nouă**.

2. Alegeți o parolă și introduceți-o de două ori. Reguli: cel puțin 8 caractere, doar literele a–z și A–Z, cifrele 0–9 și simboluri precum `! ? #`. Fără spații, fără litere cu diacritice și fără caracterul `|`.

3. Apăsați **Creați cheia**. Durează câteva secunde până când apare **Cheie creată**.

   ![Formularul pentru cheia nouă, cu parola introdusă de două ori](../images/Building-the-App/CI/AapsBuilder41_NewKey.png)

4. Apăsați **Descărcați copia de rezervă (aaps-keystore.jks)**. Dacă Chrome întreabă **Descărcați fișierul din nou?**, pe telefon există deja o copie de rezervă mai veche cu același nume: apăsați **Descărcați din nou**. Chrome salvează apoi cheia nouă ca `aaps-keystore (1).jks`: acesta este fișierul care aparține acestei chei; păstrați-l și nu îl confundați cu cel mai vechi.

   Păstrați aceste trei elemente împreună, într-un loc sigur, în afara telefonului (de exemplu în propriul spațiu de stocare în cloud):

   - fișierul `aaps-keystore.jks`,
   - parola dumneavoastră,
   - aliasul cheii: **`key0`**.

   Aveți nevoie de toate trei dacă construiți vreodată AAPS în alt mod, de exemplu cu Android Studio. Cheile create cu o versiune anterioară a paginii de configurare au aliasul `aaps`.

   ![Cheia creată și caseta de copie de rezervă](../images/Building-the-App/CI/AapsBuilder42_KeyCreated.png)

(aaps-builder-step3)=

## Pasul 3 – Dați cheia depozitului dumneavoastră

Pasul 3 se deblochează când pasul 2 este terminat. Cheia, parolele și aliasul acesteia sunt împachetate într-o singură valoare, secretul `KEYSTORE_SET`.

1. Apăsați **Deschideți pagina de secrete**.

![Pasul 3 al paginii de configurare](../images/Building-the-App/CI/AapsBuilder43_Step4.png)

2. GitHub deschide pagina **New secret** (secret nou) a depozitului dumneavoastră. Pe un telefon, aceasta se află sub meniul de setări: derulați în jos.

![Formularul GitHub „New secret”](../images/Building-the-App/CI/AapsBuilder11_NewSecret.png)

3. Treceți la fila paginii de configurare și apăsați **Copiați numele**. Treceți înapoi la fila GitHub și lipiți-l în câmpul mic **Name** (nume). Numele este `KEYSTORE_SET`.

4. Treceți la fila paginii de configurare și apăsați **Copiați secretul**. Treceți înapoi la fila GitHub și lipiți-l în caseta mare **Secret** (apăsare lungă pe un telefon). Secretul este un cod foarte lung, de mii de caractere: pagina de configurare afișează primele caractere lângă buton. Nu lipiți acolo cuvântul `KEYSTORE_SET`.

5. Apăsați **Add secret** (adăugare secret). `KEYSTORE_SET` apare acum sub **Repository secrets** (secretele depozitului).

![Lista secretelor depozitului cu KEYSTORE_SET](../images/Building-the-App/CI/AapsBuilder13_SecretList.png)

Trebuie să faceți acest lucru o singură dată.

```{tip}
GitHub afișează **Page not found** (pagina nu a fost găsită) (404)? Mai întâi verificați dacă v-ați conectat la github.com în acest browser: GitHub afișează 404 pentru depozitele private atunci când nu v-ați conectat. Altfel, numele de utilizator sau numele depozitului din pasul 1 nu corespunde depozitului dumneavoastră. Verificați numele pe github.com, corectați-l la pasul 1 și apăsați din nou butonul.
```

(aaps-builder-step4)=

## Pasul 4 – Construirea aplicației

1. Pe pagina de configurare, apăsați **Deschideți pagina de construire**. GitHub deschide pagina **Build AAPS** a depozitului dumneavoastră.

   ![Pagina GitHub Build AAPS cu butonul Run workflow](../images/Building-the-App/CI/AapsBuilder15_BuildPage.png)

   Dacă se deschide în schimb **aplicația GitHub**: apăsați **RUN WORKFLOW** (rulare workflow), verificați versiunea și varianta, apoi apăsați din nou **RUN WORKFLOW**. Aplicația poate afișa în continuare **Nothing to see here** (nimic de văzut aici): trageți lista în jos pentru a o reîmprospăta și a vedea construirea. Apoi continuați cu pasul 4 de mai jos.

2. Dacă GitHub cere, apăsați butonul verde pentru a activa workflow-urile.

   Lista de workflow-uri arată două intrări: folosiți **Build AAPS**. Ignorați **AAPS Builder**: conține pașii de construire și nu are butonul **Run workflow**.

3. Apăsați **Run workflow** (rulare workflow). Se deschide un mic formular:
   - **Version** (versiune): păstrați `latest` pentru a construi cea mai nouă versiune AAPS sau introduceți un număr de versiune, de exemplu `4.0.0`.
   - **Variant** (variantă): păstrați `fullRelease` pentru utilizarea obișnuită cu o pompă. Celelalte variante sunt explicate la [variantele de construire](#browserbuild-variant). `aapsclient3Release` construiește **AAPSClient3**, disponibil începând cu versiunea 4.0 a **AAPS** (vedeți [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions)).
   - Apăsați butonul verde **Run workflow** (rulare workflow).

   ![Formularul Run workflow cu latest și fullRelease](../images/Building-the-App/CI/AapsBuilder16_RunWorkflow.png)

4. Construirea pornește și afișează **In progress** (în curs), cu două părți: **AAPS / Check**, apoi **AAPS / Build AAPS**.

   ![Construire în curs](../images/Building-the-App/CI/AapsBuilder45_BuildRunning.png)

5. Așteptați 15–30 de minute. O bifă verde înseamnă că construirea s-a terminat. O cruce roșie înseamnă că a eșuat: deschideți construirea pentru a citi mesajul, apoi vedeți [depanarea](#aaps-builder-troubleshooting).

   ![Construire terminată, cu bifă verde](../images/Building-the-App/CI/AapsBuilder22_BuildDone.png)

   ```{tip}
   **E-mail când o construire s-a terminat:** GitHub vă trimite un e-mail doar când o construire eșuează. Pentru a primi un e-mail și când reușește: pe github.com, deschideți poza de profil → **Settings** (setări) → **Notifications** (notificări) → **System** (sistem) → **Actions** (acțiuni) și debifați **Only notify for failed workflows** (notifică doar pentru workflow-urile eșuate).
   ```

Dacă nu există butonul **Build AAPS** sau **Run workflow**:

- Deschideți depozitul și verificați că are un dosar `.github` cu fișierul `workflows/build.yml`. Dacă depozitul este gol, nu a fost creat din șablon: ștergeți-l (**Settings** (setări) → partea de jos a paginii → **Delete this repository** (ștergere depozit)) și refaceți [pasul 1](#aaps-builder-step1) cu butonul.
- Fișierul există, dar GitHub afișează **This workflow does not exist** (acest workflow nu există): vedeți [depanarea](#aaps-builder-ts-workflow-not-found).
- Deschideți fila **Actions** (acțiuni). Dacă scrie că workflow-urile sunt dezactivate, apăsați butonul verde pentru a le activa, apoi apăsați **Build AAPS** în listă.

(aaps-builder-step5)=

## Pasul 5 – Instalarea aplicației pe telefon

```{warning}
**Înainte de fiecare actualizare**, [exportați setările](#ExportImportSettings-Automating-Settings-Export) în AAPS și copiați fișierul **în afara telefonului** (Google Drive, Dropbox…). Păstrați acolo și mai multe exporturi mai vechi, precum și fișierele APK, pentru a putea reveni oricând.
```

1. Pe telefon, deschideți pagina de configurare în **Chrome**. Conectați-vă la github.com dacă vi se cere.
2. Apăsați **Deschideți construirile mele**, apoi cea mai nouă construire cu o bifă verde.

   ```{admonition} The GitHub app opened instead of Chrome?
   :class: note

   Aplicația GitHub nu poate descărca construiri. În aplicație, deschideți cea mai nouă construire, apoi apăsați **Artifacts ↗** (artefacte) sau apăsați pictograma de partajare din partea de sus și alegeți **Chrome** (sau **Copy link** (copiere link), apoi lipiți linkul în bara de adrese din Chrome). Construirea se deschide în Chrome: continuați acolo cu pasul următor.

   Pentru ca linkurile GitHub să nu se mai deschidă în aplicație: **Setări** Android → **Aplicații** → **GitHub** → **Deschidere în mod implicit** → dezactivați **Deschideți linkurile acceptate**.
   ```

   ![Construire terminată: starea Success și 2 artefacte](../images/Building-the-App/CI/AapsBuilder50_RunSummary.png)

3. Derulați în jos până la rezumatul construirii și apăsați linkul **Download AAPS**.

   ![Rezumatul construirii cu linkul Download AAPS](../images/Building-the-App/CI/AapsBuilder51_DownloadLink.png)

   ```{tip}
   Derulați cu degetul pe text, nu pe diagrama pașilor de construire: diagrama se mișcă în loc de pagină.
   ```

   Puteți derula și mai jos până la **Artifacts** (artefacte) și apăsați pictograma de descărcare de lângă `aaps-….apk`.

   ![Artifacts cu aplicațiile pentru telefon și ceas](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

4. Când descărcarea s-a terminat, deschideți meniul Chrome **⋮** → **Descărcări**, apăsați `aaps-….apk` și alegeți **Instalare**. Dacă vi se cere, permiteți instalarea de aplicații din această sursă.

   ![Descărcările din Chrome cu APK-ul AAPS](../images/Building-the-App/CI/AapsBuilder29_Downloads.png)

`aaps-wear-….apk` este aplicația pentru ceasul inteligent. Săriți peste ea dacă nu folosiți unul.

Aplicația este păstrată pe pagina de construire timp de **14 zile**. Nu este afișată sub **Code** (cod) în depozitul dumneavoastră. Copiați-o într-un loc sigur, în afara telefonului, împreună cu exporturile setărilor.

Pentru mai multe moduri de instalare a aplicației, vedeți [Transferul și instalarea AAPS](TransferringAndInstallingAaps.md).

```{note}
Din septembrie 2026, [verificarea dezvoltatorilor Android](#android-developer-verification) de la Google poate bloca instalarea APK-ului prin apăsarea fișierului, în funcție de țara dumneavoastră. Soluții gratuite sunt explicate pe acea pagină.
```

(aaps-builder-google-drive)=

## Pasul 6 (opțional) – Salvarea aplicației și în Google Drive

Puteți salva și fiecare construire în Google Drive, în dosarul `AAPS/<version>`. Acest pas este opțional: aplicația este întotdeauna disponibilă pe pagina de construire.

Necesită încă un secret, `GDRIVE_OAUTH2`. Pasul 6 al paginii de configurare îl obține pentru dumneavoastră de la Google, pe un telefon sau pe un computer. **AAPS** poate vedea și modifica apoi doar fișierele pe care le creează în Google Drive, nimic altceva.

1. Pe pagina de configurare, apăsați **Conectați Google Drive**. Google se deschide într-o filă nouă.

2. Alegeți contul Google și permiteți accesul. Dacă Google spune că aplicația nu este verificată, apăsați **Advanced** (avansat), apoi **Go to …** (accesați …).

   ![Choose an account (alegeți un cont)](../images/Building-the-App/CI/AapsBuilder61_GoogleChoose.png)

   ![Continue (continuare)](../images/Building-the-App/CI/AapsBuilder63_GoogleContinue.png)

3. Noua filă afișează apoi o eroare precum **This site can't be reached** (site-ul nu poate fi accesat) sau **127.0.0.1 refused to connect** (127.0.0.1 a refuzat conexiunea). **Este normal:** răspunsul Google se află în adresa acelei file. Apăsați bara de adrese, apoi pictograma de copiere de lângă adresă (pe un computer: selectați toată adresa și copiați-o). Începe cu `http://127.0.0.1:47913/`.

   ![This site can't be reached (site-ul nu poate fi accesat)](../images/Building-the-App/CI/AapsBuilder64_GoogleAnswer.png)

   ![Pictograma de copiere](../images/Building-the-App/CI/AapsBuilder65_CopyAddress.png)

4. Reveniți la fila paginii de configurare în câteva minute: răspunsul Google este valabil doar o perioadă scurtă și doar o dată. Lipiți adresa în **Lipiți aici adresa copiată** și apăsați **Obțineți GDRIVE_OAUTH2**. Pagina afișează **GDRIVE_OAUTH2 este gata**.

   ![Adresa lipită](../images/Building-the-App/CI/AapsBuilder67_Pasted.png)

   ![GDRIVE_OAUTH2 este gata](../images/Building-the-App/CI/AapsBuilder68_Ready.png)

5. Apăsați **Deschideți pagina de secrete**. Apăsați **Copiați numele**, apoi lipiți-l în câmpul mic **Name** (nume) (numele este `GDRIVE_OAUTH2`). Apăsați **Copiați secretul**, lipiți-l în caseta mare **Secret** și apăsați **Add secret** (adăugare secret).

   ![Adăugarea secretului](../images/Building-the-App/CI/AapsBuilder69_AddSecret.png)

De la următoarea construire, APK-urile sunt salvate și în Google Drive.

Aveți deja o valoare `GDRIVE_OAUTH2` din fișierul de pregătire al celorlalte metode de construire în browser? Funcționează și aceasta: adăugați-o ca secret `GDRIVE_OAUTH2`.

Google oprește accesul dacă nu construiți timp de 6 luni sau dacă schimbați parola Google. Construirea vă anunță atunci: refaceți acești pași. Vedeți [Jetonul de reîmprospătare Google a expirat](#aaps-ci-google-token-expired).

(aaps-builder-updates)=

## Actualizarea AAPS

Depozitul dumneavoastră nu construiește niciodată nimic de la sine: dumneavoastră decideți când construiți, ce versiune și ce variantă. Când este lansată o nouă versiune AAPS:

1. [Faceți o copie de rezervă a setărilor](#aaps-builder-step5) așa cum este explicat la pasul 5.
2. Construiți noua versiune ca la [pasul 4](#aaps-builder-step4). Păstrați `latest` sau introduceți numărul versiunii.
3. Descărcați-o și instalați-o ca la [pasul 5](#aaps-builder-step5).

**Actualizările pașilor de construire** ajung singure la dumneavoastră: la fiecare construire, depozitul dumneavoastră rulează pașii de construire publicați de dezvoltatorii AAPS în nightscout/aaps-builder. Nimic nu se schimbă în depozitul dumneavoastră și nu există construire automată.

**Actualizările fișierului workflow** sunt rare: doar când se schimbă formularul **Run workflow** (rulare workflow), de exemplu pentru o nouă variantă de construire, sau o singură dată dacă depozitul a fost creat cu o versiune anterioară a paginii de configurare (un depozit gol cu un fișier workflow scurt) sau din vechiul șablon. Pagina [Actualizări și modificări ale documentației](../Maintenance/DocumentationUpdate.md) anunță acest lucru. Secretul dumneavoastră `KEYSTORE_SET` rămâne neschimbat. Pe pagina de configurare, deschideți **Actualizarea copiei dumneavoastră** la sfârșitul pasului 1:

1. Apăsați **Deschideți cel mai nou workflow**. Pe un computer, faceți clic pe **pictograma de copiere** („Copy raw file”, copiere fișier brut) din dreapta sus a fișierului. Pe un telefon, deschideți în schimb **versiunea text simplu**, apăsați lung textul, apoi **Selectați tot** și **Copiați**.
2. Apăsați **Deschideți fișierul meu workflow**, apoi meniul **⋯** din dreapta sus a fișierului și **Edit file… In place** (editare fișier pe loc; pe un computer, faceți clic pe creion).
3. Înlocuiți tot textul cu workflow-ul copiat (apăsare lungă pe un telefon: **Selectați tot**, apoi **Lipiți**).
4. Apăsați **Commit changes…** (salvare modificări…), apoi **Commit changes**.

Prima linie a fișierului arată versiunea acestuia.

## Depanare

A survenit o eroare? Vedeți [depanarea AAPS Builder](#aaps-builder-troubleshooting).

```{toctree}
:hidden:

Pagina de configurare AAPS Builder <BrowserBuildAapsBuilderSetup.md>
```
