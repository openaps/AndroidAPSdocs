(aaps-ci-troubleshooting)=

# Construirea în browser: depanare

```{note}
Această pagină adună sfaturi de depanare pentru [construirea în browser](../SettingUpAaps/BrowserBuild.md).
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### Pasul 1: depozitul

(aaps-builder-ts-repo-exists)=

#### „my-aaps already exists in this account” (my-aaps există deja în acest cont)

![Depozitul există deja](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

Aveți deja acest depozit, de exemplu de la o încercare anterioară. Închideți fila GitHub, păstrați acel nume la pasul 1 al paginii de configurare și continuați. Dacă ați făcut deja pașii 2 și 3 pentru el, cheia dumneavoastră este încă în el: continuați cu [pasul 4](#aaps-builder-step4). Dacă a fost creat cu o versiune mai veche a paginii de configurare, actualizați o singură dată workflow-ul lui, așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates). Preferați să începeți de la zero? Introduceți alt nume, de exemplu `my-aaps-2`, și folosiți același keystore la pasul 2.

(aaps-builder-ts-user-not-found)=

#### „No GitHub user with this name” (niciun utilizator GitHub cu acest nume)

![Niciun utilizator GitHub](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- **„No GitHub user with this name”** (niciun utilizator GitHub cu acest nume) la pasul 1: introduceți numele de utilizator GitHub, așa cum apare în profilul GitHub, nu adresa de e-mail.
- **Nu există butonul „Build AAPS” sau „Run workflow”, ori depozitul este gol**: depozitul nu a fost creat din șablon. Ștergeți-l (**Settings** (setări) → partea de jos a paginii → **Delete this repository** (ștergere depozit)) și refaceți [pasul 1](#aaps-builder-step1) cu butonul **Creați depozitul meu privat**.

### Pasul 3: secretul

(aaps-builder-ts-404)=

#### „Page not found” (404) (pagina nu a fost găsită)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **„Page not found” (404) (pagina nu a fost găsită) când pagina de configurare deschide GitHub**: conectați-vă la github.com în același browser (GitHub afișează 404 pentru depozitele private când nu v-ați conectat). Dacă v-ați conectat, numele de utilizator sau numele depozitului din pasul 1 al paginii de configurare nu corespunde depozitului dumneavoastră. Introduceți numele exacte.

### Pasul 4: construirea

(aaps-builder-ts-workflow-not-found)=

#### „This workflow does not exist” (acest workflow nu există)

![Acest workflow nu există](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

Imediat după crearea depozitului, este posibil ca GitHub să nu fi citit încă fișierul workflow: **Build AAPS** lipsește din fila **Actions** (acțiuni) și nu există butonul **Run workflow** (rulare workflow). Orice mică modificare a fișierului face ca GitHub să îl citească:

1. În depozitul dumneavoastră, deschideți **Code** (cod), apoi dosarul `.github`, apoi `workflows`, apoi fișierul `build.yml`.
2. Apăsați meniul **⋯** din dreapta sus a fișierului, apoi **Edit file… In place** (editare fișier pe loc; pe un computer, faceți clic pe creion).

   ![Meniul fișierului](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. Apăsați chiar la sfârșitul textului și adăugați o linie goală (Enter). Apăsați **Commit changes…** (salvare modificări) în partea de sus.

   ![Editor](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. Apăsați din nou **Commit changes**.

   ![Commit changes (salvare modificări)](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. Deschideți din nou fila **Actions**: **Build AAPS** se află acum în lista de workflow-uri (pe un telefon, lista se deschide cu pictograma din stânga lui **All workflows**). Apăsați-l, apoi **Run workflow**.

   ![Lista de workflow-uri](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### Construirea a eșuat (cruce roșie)

1. Pe pagina de configurare, apăsați **Deschideți construirile mele** și apăsați construirea cu cruce roșie.

   ![Construire eșuată](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. Pagina construirii afișează **Failure** (eșec) și partea care a eșuat: **AAPS / Check** (depozitul, secretul, versiunea sau varianta: nu s-a construit nimic) sau **AAPS / Build AAPS**.

   ![Pagina construirii: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. Derulați în jos până la **Annotations** (adnotări), cu degetul pe text, nu pe diagramă. Liniile roșii explică problema: apăsați **Show more** (afișare mai mult) pentru a citi tot mesajul, apoi căutați-l mai jos.

   ![Annotations](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **„Secret KEYSTORE_SET is missing”** (lipsește secretul KEYSTORE_SET): faceți pasul 3 al paginii de configurare.
- **Construirea se oprește cu „This repository is PUBLIC”** (acest depozit este PUBLIC): în depozitul dumneavoastră, deschideți **Settings** (setări) → **General** → **Danger Zone** (zonă periculoasă) → **Change visibility** (schimbare vizibilitate) → **Private** (privat), apoi construiți din nou.
- **„Version … does not exist”** (versiunea … nu există): pot fi construite doar versiunile publicate ale **AAPS**, cele de pe [pagina de etichete (tags)](https://github.com/nightscout/AndroidAPS/tags) a nightscout/AndroidAPS, de exemplu `3.3.2.0`. Un nume de ramură, cum ar fi `dev`, nu funcționează. Folosiți `latest` sau introduceți o etichetă exact cum apare în listă.
- **„Variant … is not supported”** (varianta … nu este acceptată): fișierul dumneavoastră workflow este o versiune mai veche. Înlocuiți-l așa cum este explicat în [Actualizarea AAPS](#aaps-builder-updates).
- **„The secret is too short”** (secretul este prea scurt), **„The secret is not a valid code”** (secretul nu este un cod valid) sau **„The secret does not contain a keystore”** (secretul nu conține un keystore): în secret a fost lipit textul greșit, adesea chiar cuvântul `KEYSTORE_SET` sau doar o parte din cod. În depozitul dumneavoastră, deschideți **Settings** (setări) → **Secrets and variables** (secrete și variabile) → **Actions** (acțiuni), editați `KEYSTORE_SET` și lipiți din nou codul lung de la **Copiați secretul** (refaceți mai întâi pasul 2 al paginii de configurare dacă ați închis-o).
- **„Keystore, password or alias is wrong”** (keystore-ul, parola sau aliasul sunt greșite): verificați parola și aliasul keystore-ului, apoi refaceți pașii 2 și 3 ai paginii de configurare.
- **„Google Drive access has expired or was revoked”** (accesul Google Drive a expirat sau a fost revocat): refaceți [pasul 6](#aaps-builder-google-drive) și actualizați secretul `GDRIVE_OAUTH2`.
- **„Process completed with exit code 1” și o linie roșie doar cu un link către `services.gradle.org`**, după mai puțin de un minut: construirea nu a putut descărca Gradle, un instrument de care are nevoie pentru a construi aplicația. Site-ul Gradle nu răspundea. Depozitul și setările dumneavoastră sunt în regulă. Așteptați o jumătate de oră, apoi [rulați din nou construirea](#aaps-ci-rerun).
- **Altă eroare**: [citiți jurnalul de construire](#aaps-ci-read-the-logs), apoi [rulați din nou construirea](#aaps-ci-rerun). Dacă eșuează din nou la fel, cereți ajutor și dați numele pasului care a eșuat și liniile de eroare. Nu partajați niciodată conținutul secretelor dumneavoastră.

### Pasul 5: aplicația

- **Nu există linkul Download sau s-a deschis aplicația GitHub**: aplicația GitHub nu poate descărca construiri. Deschideți construirea în Chrome așa cum este explicat la [pasul 5](#aaps-builder-step5). Pentru ca linkurile GitHub să nu se mai deschidă în aplicație: **Setări** Android → **Aplicații** → **GitHub** → **Deschidere în mod implicit** → dezactivați **Deschideți linkurile acceptate**.

## Depanare AAPS-CI

(aaps-ci-read-the-logs)=
### Mai întâi: aflați ce a mers greșit

Când o construire eșuează, GitHub păstrează un jurnal al fiecărui pas. Jurnalul vă arată ce pas a eșuat și de ce. Citiți-l înainte de a încerca orice altceva: mesajul de eroare este ceea ce căutați în această pagină și ceea ce vă vor cere cei care vă ajută.

1. În copia dumneavoastră GitHub a AndroidAPS, deschideți **Actions**. O construire eșuată are o cruce roșie. Apăsați numele ei.

   ![Execuție eșuată în lista Actions](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. Rezumatul execuției arată **Failure** și, mai jos, jobul care a eșuat (**Build AAPS**, cu o cruce roșie).

   ![Rezumatul execuției](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. Derulați în jos până la **Annotations** și apăsați linia roșie **Build AAPS**.

   ![Annotations](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. Jobul se deschide. Pașii cu o bifă gri au reușit. Pasul cu crucea roșie este cel care a eșuat: GitHub îl deschide pentru dumneavoastră. Pașii de după el au fost omiși (cerc gri).

   ![Pașii jobului](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. Citiți liniile de chiar deasupra `Error: Process completed with exit code 1.`: ele explică problema. În acest exemplu, pasul **Retrieving Google Drive access token** a eșuat cu `invalid_grant` și `Token has been expired or revoked.`, consultați [Tokenul de reîmprospătare Google a expirat](#aaps-ci-google-token-expired).

   ![Eroarea din jurnal](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
Cereți ajutor? Trimiteți numele pasului care a eșuat și liniile de eroare (o captură de ecran ca cea de mai sus este suficientă). Nu partajați niciodată conținutul secretelor dumneavoastră.
```

(aaps-ci-update-secret)=
#### Actualizarea unui secret

Multe remedieri înseamnă înlocuirea valorii unui secret. În copia dumneavoastră GitHub a AndroidAPS, mergeți la **Settings** → **Secrets and variables** → **Actions** și apăsați creionul de lângă secret.

![Lista de secrete](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

Introduceți sau lipiți noua valoare și apăsați **Update secret**. GitHub nu arată niciodată valoarea veche: câmpul este întotdeauna gol.

![Update secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### Rulați din nou construirea după o remediere

După ce ați remediat cauza, nu trebuie să începeți de la zero: deschideți execuția eșuată, apăsați **...** (sus, în dreapta), apoi **Re-run failed jobs**.

![Meniul Re-run](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

Apăsați **Re-run jobs**. Puteți porni și o construire nouă din **Run workflow**, ca de obicei.

![Fereastra Re-run](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### Pagina web aaps-ci-preparation
  - Pagina de pregătire este afișată de un server local temporar (de exemplu Simple Web Server pe un computer), care primește și tokenul de reîmprospătare Google.
  - Dacă vedeți ecranul de mai jos, serverul local s-a oprit sau nu poate fi accesat.
  - Închideți pagina de pregătire, verificați dacă serverul local rulează, apoi redeschideți aaps-ci-preparation.html în același mod ca la Pasul 2 și parcurgeți pașii rămași. Acest lucru este necesar în special la crearea conexiunii inițiale cu Google în timpul configurării.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### Tokenul de reîmprospătare Google a expirat
  - Tokenurile de reîmprospătare Google OAuth2 expiră dacă nu sunt folosite timp de 6 luni și pot deveni invalide și în alte situații (de exemplu, ați schimbat parola contului Google sau ați revocat manual accesul). Pentru mai multe detalii, consultați [documentația Google OAuth2](https://developers.google.com/identity/protocols/oauth2).
  - În [jurnalul de construire](#aaps-ci-read-the-logs), pasul **Retrieving Google Drive access token** eșuează cu `invalid_grant` și `Token has been expired or revoked.`:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - Dacă construirea eșuează din cauza unui token de reîmprospătare Google expirat sau revocat, trebuie să repetați pașii [Autorizare Google Drive](#aaps-ci-google-drive-auth) pentru a obține un nou token `GDRIVE_OAUTH2`, să [actualizați secretul](#aaps-ci-update-secret) în depozitul dumneavoastră GitHub, apoi să [rulați din nou construirea](#aaps-ci-rerun).
  - Dacă autorizarea eșuează din nou sau Google nu vă mai cere consimțământul, eliminați mai întâi accesul existent al AAPS din contul dumneavoastră Google, consultați [mai jos](#aaps-ci-google-remove-access).

(aaps-ci-google-remove-access)=
### Eliminați accesul AAPS din contul dumneavoastră Google și reluați autorizarea
  - Dacă autorizarea Google Drive continuă să eșueze sau dacă doriți să începeți de la zero, eliminați mai întâi accesul acordat anterior AAPS, apoi repetați autorizarea.
  - Pe telefon, deschideți [https://myaccount.google.com](https://myaccount.google.com), apăsați **Securitate**, derulați în jos până la **Conexiunile dvs. la aplicații și servicii terță parte** și deschideți lista aplicațiilor conectate. Puteți merge și direct la [https://myaccount.google.com/connections](https://myaccount.google.com/connections).
  - Apăsați **AAPS** în listă.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - Pagina arată accesul pe care l-ați acordat AAPS (fișierele Google Drive folosite cu aplicația). Apăsați **Ștergeți toate conexiunile** pentru a elimina conexiunea sau apăsați **Vedeți detalii** pentru a o verifica mai întâi.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - Pe pagina de detalii, apăsați **Eliminați tot accesul**.

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - Apăsați **Confirmați**.

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Google confirmă că AAPS nu mai are acces. AAPS nu mai apare în lista aplicațiilor conectate.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - Acum reluați autorizarea de la zero: închideți **ambele**, pagina de pregătire și aplicația de gestionare a fișierelor, redeschideți aaps-ci-preparation.html din aplicația de gestionare a fișierelor și repetați pașii [Autorizare Google Drive](#aaps-ci-google-drive-auth). Google vă va cere să acordați din nou accesul, iar pagina va furniza un nou token `GDRIVE_OAUTH2`.
  - [Actualizați secretul `GDRIVE_OAUTH2`](#aaps-ci-update-secret) din depozitul dumneavoastră GitHub cu noul token, apoi [rulați din nou construirea](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### Dezactivați programele care pot afecta verificarea OAuth
  - Dezactivați orice VPN sau aplicație de securitate (firewall, antimalware,...) de pe telefon înainte de a încerca să obțineți cheia OAuth.

(aaps-ci-actions-permission)=
### Verificați setările de permisiuni GitHub Actions
  - Asigurați-vă că politicile GitHub Actions sunt setate la “Allow all actions and reusable workflows” (Settings → Actions → General). Dacă îl modificați, apăsați **Salvați** sub opțiuni.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` și `actions/setup-java@v4` nu au voie să fie folosite în `xxxxx/AndroidAPS`. Acțiunile din acest flux de lucru trebuie să fie: într-un depozit deținut de `xxxxx`

(aaps-ci-workflow-permissions)=
### Verificați setările de permisiuni ale fluxului de lucru GitHub
  - Dacă build-ul eșuează imediat cu o eroare „Invalid workflow file” similară cu cea de mai jos, permisiunile implicite ale fluxului de lucru din depozitul dumneavoastră sunt prea restrictive:

```
Fișier flux de lucru invalid
Fluxul de lucru nu este valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Eroare la chemarea fluxului de lucru 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
"Curățarea” funcției imbricate solicită "acțiuni”, dar îi sunt permise doar "acțiuni: niciunul”.
```

  - Asigurați-vă că Workflow permissions sunt setate la “Read and write permissions” (Settings → Actions → General → Workflow permissions), apoi salvați și rulați din nou fluxul de lucru de construire.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### Construirea eșuează la verificarea parolei keystore-ului
  - În [jurnalul de construire](#aaps-ci-read-the-logs), pasul **Validating keystore, alias and password** eșuează cu `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect`, urmat de `Keystore was tampered with, or password was incorrect`. Construirea se oprește aici: keystore-ul și parolele sunt verificate înainte de construirea AAPS.

  ![Parola greșită a keystore-ului în jurnalul de construire](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - Fluxul de lucru de construire păstrează intact fiecare caracter al parolelor dumneavoastră. Introduceți `KEYSTORE_PASSWORD` și `KEY_PASSWORD` exact așa cum sunt, fără a adăuga o bară oblică inversă sau orice alt caracter de evadare. Dacă ați adăugat bare oblice inverse, [actualizați secretele](#aaps-ci-update-secret) cu parola exact așa cum este. Exemplul de mai jos este greșit: parola este `Example2026`, bara oblică inversă a fost adăugată.

  ![Parolă introdusă cu o bară oblică inversă adăugată](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - Dacă construirea tot eșuează la semnarea APK-ului, deși parola dumneavoastră este corectă, iar parola conține `$`, un accent grav (backtick), `"` sau `\`, fișierul fluxului de lucru din copia dumneavoastră este mai vechi de septembrie 2026 și încă interpretează aceste caractere. [Sincronizați copia dumneavoastră](#Update-to-new-version-update-your-repo) cu cea mai recentă versiune dev, apoi rulați din nou fluxul de lucru de construire.
  - Bara verticală `|` este un caz special. Pagina de pregătire de la [Opțiunea 1](#aaps-ci-option1) combină keystore-ul, parolele și aliasul într-un singur secret `KEYSTORE_SET`, separate prin `|`, iar fluxul de lucru îl desparte la acest caracter. Parola generată de pagina de pregătire conține doar litere și cifre, deci acest lucru nu se poate întâmpla cu Opțiunea 1. Se poate întâmpla doar dacă ați alcătuit singur un secret `KEYSTORE_SET` dintr-o parolă care conține `|`. În acest caz, ștergeți `KEYSTORE_SET` și introduceți în schimb secretele separate de la [Opțiunea 2](#aaps-ci-option2).
