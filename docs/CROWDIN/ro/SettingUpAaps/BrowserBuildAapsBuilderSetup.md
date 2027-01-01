(aaps-builder-setup)=

# Pagina de configurare AAPS Builder

Construiți-vă propria aplicație **AAPS** în GitHub. Nu instalați programe și nu folosiți terminal. Prima dată durează aproximativ 10 minute, apoi porniți dumneavoastră fiecare construire.

Fiecare pas este explicat mai detaliat, cu capturi de ecran, în [Construire în browser cu AAPS Builder](#aaps-builder). Păstrați acea pagină deschisă într-o altă filă.

Butoanele de mai jos deschid GitHub într-o filă nouă din Chrome. Pentru a reveni la această pagină, apăsați butonul de file de lângă bara de adrese din Chrome (pătratul cu un număr) și alegeți această pagină.

(aaps-builder-setup-step1)=

## Pasul 1 – Crearea depozitului privat de construire

Aceasta creează propria copie privată a AAPS Builder în contul dumneavoastră GitHub: un depozit în care workflow-ul de construire este deja inclus. Numai dumneavoastră îl puteți vedea, precum și aplicațiile construite în el. **Nu** trebuie să faceți fork AndroidAPS: codul sursă AAPS este descărcat la fiecare construire din depozitul oficial AndroidAPS.

<label class="aapsb-label" for="aapsb-user">Numele dumneavoastră de utilizator GitHub</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Mai întâi conectați-vă la github.com în acest browser (nu aveți cont? creați unul gratuit). Apoi reveniți aici. Folosiți numele de utilizator (afișat în profilul dumneavoastră GitHub), nu adresa de e-mail: pagina întreabă GitHub dacă acest nume de utilizator există.

<label class="aapsb-label" for="aapsb-repo">Numele depozitului dumneavoastră</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Păstrați sugestia. Ați creat deja depozitul cu un alt nume? Scrieți aici exact acel nume.

```{note}
**Aveți deja un depozit AAPS Builder** (creat cu o versiune anterioară a acestei pagini)? Nu creați unul nou: scrieți aici numele lui exact, săriți peste butonul de mai jos și actualizați o singură dată workflow-ul acestuia: vedeți **Actualizarea copiei dumneavoastră** la sfârșitul acestui pas. Secretele dumneavoastră rămân neschimbate.

Dacă totuși doriți un depozit nou, alegeți un nume pe care nu îl aveți încă, de exemplu `my-aaps-2`, și folosiți același keystore la pasul 2.

Nu scrieți numele fork-ului dumneavoastră AndroidAPS: un fork este public și se construiește deja cu propriul workflow **AAPS CI**.
```

Depozitul dumneavoastră:<code class="aapsb-repoUrl"></code>

Verificați acest nume înainte de a folosi butoanele de mai jos: pagina își amintește numele de la ultima dumneavoastră vizită.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Creați depozitul meu privat</a>

Pe pagina GitHub care se deschide, totul este deja completat: șablonul `nightscout/aaps-builder`, contul dumneavoastră ca proprietar, numele depozitului dumneavoastră și **Private** (privat). Nu schimbați nimic și lăsați **Include all branches** (includeți toate ramurile) nebifat.

1. Faceți clic pe butonul verde **Create repository** (creare depozit).
2. GitHub afișează noul dumneavoastră depozit cu un dosar `.github` și un fișier `README.md`: workflow-ul de construire se află în el. Reveniți la această pagină pentru pasul 2.

```{admonition} Your new repository is empty (no files)?
:class: warning

Nu a fost creat din șablon. Ștergeți-l (**Settings** (setări) → partea de jos a paginii → **Delete this repository** (ștergere depozit)), apoi apăsați din nou **Creați depozitul meu privat**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Aveți deja depozitul: închideți fila GitHub și continuați cu această pagină. Dacă cheia dumneavoastră este deja în el, continuați cu [pasul 4](#aaps-builder-setup-step4). Consultați [depanarea](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Actualizarea copiei dumneavoastră (depozit AAPS Builder existent)</p>

Pașii de construire sunt actualizați pentru dumneavoastră: la fiecare construire, depozitul dumneavoastră rulează versiunea publicată de dezvoltatorii AAPS în nightscout/aaps-builder și nimic nu se schimbă în depozitul dumneavoastră. Înlocuiți fișierul workflow doar când [Actualizări și modificări ale documentației](../Maintenance/DocumentationUpdate.md) anunță acest lucru (de exemplu pentru o variantă nouă de construire) sau o singură dată, dacă depozitul dumneavoastră a fost creat cu o versiune mai veche a acestei pagini sau din șablonul vechi. Secretul dumneavoastră `KEYSTORE_SET` rămâne neschimbat.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">Deschideți cel mai nou workflow</a>

   Pe un computer, faceți clic pe **pictograma de copiere** („Copy raw file”, copiere fișier brut) din dreapta sus a fișierului. Pe un telefon, deschideți în schimb <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">versiunea text simplu</a>, apăsați lung textul → **Selectați tot** → **Copiați**.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Deschideți fișierul meu workflow</a>

   Deschide `.github/workflows/build.yml` în <code class="aapsb-repoUrl"></code>. Apăsați meniul **⋯** din dreapta sus a fișierului, apoi **Edit file… In place** (editare fișier pe loc; pe un computer, faceți clic pe creion).
3. Înlocuiți tot textul cu workflow-ul copiat (pe un telefon: apăsați lung → **Selectați tot** → **Lipiți**), apoi faceți clic de două ori pe **Commit changes…** (salvare modificări…). Prima linie a fișierului arată versiunea acestuia.

</div>

(aaps-builder-setup-step2)=

## Pasul 2 – Cheia de semnare

Aplicația trebuie semnată cu propria cheie. Folosiți întotdeauna aceeași cheie, altfel trebuie să dezinstalați AAPS (și să pierdeți setările acesteia) pentru a actualiza. Alegeți una dintre cele două file.

```{tab-set}

:::{tab-item} Am deja un keystore
De exemplu din Android Studio (.jks).

<label class="aapsb-label" for="aapsb-ksFile">Fișier keystore</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Parola keystore</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Aliasul cheii</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> Parola cheii este aceeași cu parola keystore</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Parola cheii</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Verificați și continuați</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
:::  

:::{tab-item} Creez o cheie nouă
Construiți AAPS pentru prima dată? O cheie nouă este creată aici, în browserul dumneavoastră. Nimic nu este trimis nicăieri.

<label class="aapsb-label" for="aapsb-newPass">Alegeți o parolă (cel puțin 8 caractere, fără litere cu diacritice)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Repetați parola</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Creați cheia</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**Salvați o copie de rezervă a cheii dumneavoastră!**

Descărcați fișierul. Păstrați aceste trei elemente împreună, într-un loc sigur, în afara telefonului (de ex. în propriul spațiu de stocare în cloud):

- fișierul `aaps-keystore.jks`
- parola dumneavoastră
- aliasul cheii: **`key0`**

Veți avea nevoie de toate trei dacă construiți vreodată AAPS în alt mod, de ex. cu Android Studio.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Descărcați copia de rezervă (aaps-keystore.jks)</button>

</div>
:::  

```

(aaps-builder-setup-step3)=

## Pasul 3 – Dați cheia depozitului dumneavoastră

<span id="aapsb-s3wait">Mai întâi terminați pasul 2.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Deschideți pagina de secrete</a>

   Se deschide: <code class="aapsb-repoUrl"></code>

   Apare „Page not found” (pagina nu a fost găsită) (404)? Mai întâi verificați dacă v-ați conectat la github.com în acest browser: GitHub afișează 404 pentru depozitele private atunci când nu v-ați conectat. Altfel, numele de utilizator sau numele depozitului din pasul 1 nu corespunde depozitului dumneavoastră: verificați-le pe github.com și introduceți-le în pasul 1.
2. Apăsați „Copiați numele”, apoi lipiți-l în câmpul mic „Name” (nume): `KEYSTORE_SET` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copiați numele</button>
3. Apăsați „Copiați secretul”, apoi lipiți codul lung în caseta mare „Secret”: <code id="aapsb-secretPreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copiați secretul</button> <span class="aapsb-msg" id="aapsb-copyMsg"></span>

   Secretul este un cod foarte lung (mii de caractere), NU cuvântul KEYSTORE_SET. Copiați și lipiți mai întâi numele, apoi codul lung.
4. Apăsați „Add secret” (adăugare secret). Gata, nu mai trebuie să faceți asta niciodată.

(aaps-builder-setup-step4)=

## Pasul 4 – Construirea aplicației

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">Deschideți pagina de construire</a>

   Se deschide: <code class="aapsb-repoUrl"></code>

   Apare „Page not found” (pagina nu a fost găsită) (404)? Mai întâi verificați dacă v-ați conectat la github.com în acest browser: GitHub afișează 404 pentru depozitele private atunci când nu v-ați conectat. Altfel, numele de utilizator sau numele depozitului din pasul 1 nu corespunde depozitului dumneavoastră: verificați-le pe github.com și introduceți-le în pasul 1.

   S-a deschis în schimb aplicația GitHub? Apăsați „RUN WORKFLOW” (rulare workflow), verificați versiunea și varianta, apoi apăsați din nou „RUN WORKFLOW”. Dacă aplicația afișează în continuare „Nothing to see here” (nimic de văzut aici), trageți lista în jos pentru a vedea construirea dumneavoastră.
2. Dacă vi se cere, faceți clic pe butonul verde pentru a activa workflow-urile.

   Lista de workflow-uri arată două intrări: folosiți „Build AAPS”. Ignorați „AAPS Builder”: conține pașii de construire și nu are buton „Run workflow”.
3. Faceți clic pe „Run workflow” (rulare workflow), apoi pe butonul verde „Run workflow”. „latest” construiește cea mai nouă versiune AAPS. ***sfat:*** *puteți construi o altă versiune scriind numele [tag](https://github.com/nightscout/AndroidAPS/tags)-ului în loc de „latest”*
4. Așteptați aproximativ 15–30 de minute. O bifă verde înseamnă că s-a terminat.

   Doriți un e-mail când construirea s-a terminat? GitHub vă trimite un e-mail doar când o construire eșuează. Pentru a primi unul și când construirea reușește: pe github.com, deschideți poza de profil → Settings (setări) → Notifications (notificări) → System (sistem) → Actions (acțiuni) și debifați „Only notify for failed workflows” (notifică doar pentru workflow-urile eșuate).

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Deschideți depozitul și verificați că are un dosar `.github` cu fișierul `workflows/build.yml`. Dacă depozitul este gol, nu a fost creat din șablon: ștergeți-l (**Settings** (setări) → partea de jos a paginii → **Delete this repository** (ștergere depozit)) și refaceți [pasul 1](#aaps-builder-setup-step1) cu butonul.
2. Fișierul există, dar GitHub afișează „This workflow does not exist” (acest workflow nu există): vedeți [depanarea](#aaps-builder-ts-workflow-not-found).
3. Deschideți fila Actions (acțiuni). Dacă scrie că workflow-urile sunt dezactivate, faceți clic pe butonul verde pentru a le activa. Apoi faceți clic pe „Build AAPS” în listă.
```

(aaps-builder-setup-step5)=

## Pasul 5 – Instalarea pe telefon

```{admonition} Before every update: back up your settings!
:class: warning

1. În AAPS: Mentenanță → Exportați setările. (Faceți acest lucru oricum în mod regulat, de ex. după o schimbare de profil sau o dată pe lună.)
2. Copiați fișierul exportat ÎN AFARA telefonului, de ex. în Google Drive sau Dropbox. O copie de rezervă care există doar pe telefon se pierde odată cu telefonul.
3. Păstrați acolo și fișierele APK, precum și mai multe exporturi mai vechi. Astfel puteți reveni oricând.

[Cum se exportă setările](#ExportImportSettings-Settings-Export) · [FAQ AAPS: cum se organizează copiile de rezervă](#FAQ-organize-backups)
```

1. Deschideți această pagină pe telefon, în browserul web (Chrome). Conectați-vă la github.com dacă vi se cere.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Deschideți construirile mele</a>

   S-a deschis în schimb aplicația GitHub? Aplicația nu poate descărca construiri. În aplicație, deschideți cea mai nouă construire și apăsați „Artifacts ↗” (artefacte), sau apăsați pictograma de partajare și alegeți Chrome (sau „Copy link” (copiere link), apoi lipiți linkul în bara de adrese din Chrome). Continuați în Chrome.

   Apare „Page not found” (pagina nu a fost găsită) (404)? Mai întâi verificați dacă v-ați conectat la github.com în acest browser: GitHub afișează 404 pentru depozitele private atunci când nu v-ați conectat. Altfel, numele de utilizator sau numele depozitului din pasul 1 nu corespunde depozitului dumneavoastră: verificați-le pe github.com și introduceți-le în pasul 1.

   Pentru ca linkurile GitHub să nu se mai deschidă în aplicație: Setări Android → Aplicații → GitHub → Deschidere în mod implicit → dezactivați „Deschideți linkurile acceptate”.
3. Apăsați cea mai nouă construire cu o bifă verde ✅.
4. Derulați în jos până la rezumatul construirii și apăsați linkul mare „📱 Download AAPS …” (sau derulați și mai jos până la „Artifacts” (artefacte) și apăsați aaps-….apk). Derulați cu degetul pe text, nu pe diagrama pașilor de construire.
5. Când descărcarea s-a terminat, apăsați fișierul și alegeți Instalare. Dacă vi se cere, permiteți instalarea de aplicații din această sursă.
6. aaps-wear-….apk este pentru un ceas inteligent. Săriți peste el dacă nu folosiți unul.

APK-ul nu este afișat sub „Code” (cod) în depozitul dumneavoastră, ci doar pe pagina de construire. Este păstrat 14 zile.

Versiune nouă AAPS? Faceți o copie de rezervă a setărilor, apoi construiți cu [pasul 4](#aaps-builder-setup-step4). Depozitul dumneavoastră nu construiește niciodată nimic de la sine.

(aaps-builder-setup-step6)=

## Pasul 6 – Opțional: aplicația în Google Drive

Doriți ca APK-ul să apară în Google Drive (păstrat pentru totdeauna)? Adăugați încă un secret, GDRIVE_OAUTH2. Această pagină îl obține de la Google pentru dumneavoastră. AAPS poate vedea și modifica apoi doar fișierele pe care le creează în Google Drive, nimic altceva.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Conectați Google Drive</a>

   Google se deschide într-o filă nouă. Alegeți contul Google și permiteți AAPS să vadă și să modifice propriile fișiere. Dacă Google spune că aplicația nu este verificată, apăsați „Advanced” (avansat), apoi „Go to …” (accesați …).
2. Apoi noua filă afișează o eroare de genul **"This site can't be reached"** (site-ul nu poate fi accesat) sau **"127.0.0.1 refused to connect"** (127.0.0.1 a refuzat conexiunea). **Este normal.** Răspunsul Google se află în adresa acelei file.

   Apăsați bara de adrese a acelei file, apoi pictograma de copiere de lângă adresă (pe un computer: selectați toată adresa și copiați-o). Începe cu `http://127.0.0.1:47913/`. Reveniți la această pagină în câteva minute: răspunsul este valabil doar o perioadă scurtă.
3. <label class="aapsb-label" for="aapsb-googleUrl">Lipiți aici adresa copiată</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">Obțineți GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">Deschideți pagina de secrete</a>

   Se deschide: <code class="aapsb-repoUrl"></code>

   Apare „Page not found” (pagina nu a fost găsită) (404)? Mai întâi verificați dacă v-ați conectat la github.com în acest browser: GitHub afișează 404 pentru depozitele private atunci când nu v-ați conectat. Altfel, numele de utilizator sau numele depozitului din pasul 1 nu corespunde depozitului dumneavoastră: verificați-le pe github.com și introduceți-le în pasul 1.
5. Apăsați „Copiați numele”, apoi lipiți-l în câmpul mic „Name” (nume): `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Copiați numele</button>
6. Apăsați „Copiați secretul”, apoi lipiți codul în caseta mare „Secret”: <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Copiați secretul</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Apăsați „Add secret” (adăugare secret).

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

O valoare de pe pagina de pregătire AAPS a celeilalte construiri în browser funcționează și ea: deschideți pagina de secrete, adăugați numele `GDRIVE_OAUTH2` și lipiți valoarea dumneavoastră. Vedeți [Salvarea construirilor în Google Drive](#aaps-builder-google-drive).
```

La următoarea construire, APK-urile sunt salvate și în Google Drive, în dosarul AAPS/&lt;version&gt;.

Dacă nu construiți timp de 6 luni sau dacă schimbați parola Google, Google oprește accesul. Construirea vă spune atunci acest lucru: refaceți acest pas.

----

Tot ce se află pe această pagină rulează în browserul dumneavoastră. Cheia și parolele dumneavoastră nu sunt trimise nicăieri, în afară de locul unde le lipiți dumneavoastră. Doar numele dumneavoastră de utilizator GitHub este trimis către GitHub, pentru a verifica dacă există. La pasul 6, răspunsul Google este trimis doar către Google, pentru a obține GDRIVE_OAUTH2. Workflow-ul de construire este întreținut de dezvoltatorii AAPS în [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), pe baza AAPS Builder (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Cod lung copiat: lipiți-l în caseta mare „Secret”, apoi apăsați „Add secret” (adăugare secret).</span>
- <span data-aapsb-msg="copiedName">Nume copiat: lipiți-l în câmpul mic „Name” (nume).</span>
- <span data-aapsb-msg="userOk">✓ Utilizator GitHub găsit.</span>
- <span data-aapsb-msg="userBad">✗ Niciun utilizator GitHub cu acest nume. Folosiți numele de utilizator (afișat în profilul dumneavoastră GitHub), nu adresa de e-mail.</span>
- <span data-aapsb-msg="copiedShort">Copiat ✓</span>
- <span data-aapsb-msg="needUser">Introduceți mai întâi numele de utilizator GitHub la pasul 1.</span>
- <span data-aapsb-msg="errPipe">Parolele și aliasul nu pot conține caracterul |</span>
- <span data-aapsb-msg="errNoFile">Alegeți fișierul keystore.</span>
- <span data-aapsb-msg="errEmpty">Completați parola și aliasul.</span>
- <span data-aapsb-msg="errPass">Parola keystore este greșită.</span>
- <span data-aapsb-msg="errKeyPass">Parola cheii este greșită.</span>
- <span data-aapsb-msg="errAlias">Aliasul nu a fost găsit în keystore. Disponibile: {aliases}</span>
- <span data-aapsb-msg="errFormat">Acesta nu pare a fi un fișier keystore.</span>
- <span data-aapsb-msg="okHave">Keystore în ordine! Continuați cu pasul 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Keystore citit. Parola va fi verificată la construire. Continuați cu pasul 3.</span>
- <span data-aapsb-msg="errShort">Parola trebuie să aibă cel puțin 8 caractere.</span>
- <span data-aapsb-msg="errAscii">Folosiți doar a–z, A–Z, 0–9 și simboluri precum ! ? # – fără spații, fără litere cu diacritice și fără |</span>
- <span data-aapsb-msg="errMatch">Parolele nu se potrivesc.</span>
- <span data-aapsb-msg="working">Se creează cheia…</span>
- <span data-aapsb-msg="okNew">Cheie creată. Descărcați copia de rezervă de mai jos, apoi continuați cu pasul 3.</span>
- <span data-aapsb-msg="gNoUrl">Lipiți mai întâi adresa întreagă a filei Google.</span>
- <span data-aapsb-msg="gNoCode">Această adresă nu conține un răspuns de la Google. Copiați adresa întreagă a filei care afișează eroarea, începând cu http://127.0.0.1:47913/</span>
- <span data-aapsb-msg="gDenied">Accesul Google nu a fost permis. Apăsați din nou „Conectați Google Drive” și permiteți accesul.</span>
- <span data-aapsb-msg="gOldUrl">Această adresă aparține unei încercări mai vechi. Apăsați din nou „Conectați Google Drive” și folosiți noua adresă.</span>
- <span data-aapsb-msg="gWorking">Se întreabă Google…</span>
- <span data-aapsb-msg="gFailed">Google nu a acceptat ({error}). Răspunsul este valabil doar câteva minute și doar o dată: apăsați din nou „Conectați Google Drive”.</span>
- <span data-aapsb-msg="gNoRefresh">Google nu a trimis acces pe termen lung. Apăsați din nou „Conectați Google Drive”.</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 este gata. Adăugați-l mai jos ca secret.</span>
- <span data-aapsb-msg="gCopied">Cod copiat: lipiți-l în caseta mare „Secret”, apoi apăsați „Add secret” (adăugare secret).</span>

</div>

<style>
  .rst-content .aapsb-label { display: block; font-weight: 700; margin: 14px 0 4px; }
  .rst-content .aapsb-input { display: block; width: 100%; max-width: 480px; padding: 8px 10px; font: inherit; border: 1px solid #ccc; border-radius: 4px; }
  .rst-content .aapsb-check { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
  .rst-content .aapsb-btn, .rst-content a.aapsb-btn:visited {
    display: inline-block; margin: 4px 0; padding: 8px 16px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700; text-decoration: none;
  }
  .rst-content .aapsb-btn:hover { background: #1f6391; color: #fff; }
  .rst-content .aapsb-btn.aapsb-secondary, .rst-content a.aapsb-btn.aapsb-secondary:visited { background: transparent; color: #2980b9; }
  .rst-content .aapsb-btn.aapsb-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsb-btn:disabled { opacity: .45; cursor: not-allowed; }
  .rst-content .aapsb-msg { display: inline-block; margin-left: 6px; }
  .rst-content .aapsb-msg.ok { color: #1a7f37; } .rst-content .aapsb-msg.err { color: #cf222e; } .rst-content .aapsb-msg.warn { color: #9a6700; }
  .rst-content .aapsb-box { background: #e7f2fa; border-radius: 4px; padding: 12px 14px; margin: 12px 0; }
  .rst-content section.aapsb-done > h2::after { content: " ✓"; color: #1a7f37; }
  .rst-content [hidden] { display: none !important; }
</style>

<script src="../_static/aaps-builder/aaps-builder.forge.min.js"></script>
<script>
// AAPS Builder setup page logic. Walks the user through creating a private copy of the
// github.com/nightscout/aaps-builder template (the build workflow is in it) and creating the
// KEYSTORE_SET secret. The repository then builds AAPS from the official source,
// github.com/nightscout/AndroidAPS, with GitHub Actions.
//
// The keystore and passwords never leave this browser. The only requests are asking GitHub's
// public API whether the typed username exists (only the name is sent) and, in the optional
// Google Drive step, sending Google's one-time answer to Google's token endpoint. The page's
// Content-Security-Policy (set in docs/shared.conf.py) allows only the AAPS documentation site
// itself, https://api.github.com and https://oauth2.googleapis.com/token.
//
// Based on AAPS Builder by the AAPS Builder authors (github.com/dio99/aaps-builder), GNU Affero
// General Public License v3.0 (AGPL-3.0). Modified for the AAPS documentation: texts in the page
// so they can be translated, workflow maintained in github.com/nightscout/aaps-builder.
// Vendor library: _static/aaps-builder/aaps-builder.forge.min.js = node-forge 1.3.1
// (BSD-3-Clause or GPL-2.0), https://github.com/digitalbazaar/forge, the unmodified
// dist/forge.min.js of the npm package node-forge@1.3.1.
(() => {
  const TEMPLATE = { owner: 'nightscout', name: 'aaps-builder' };
  const REPO_NAME = 'my-aaps';
  const WORKFLOW_PATH = '.github/workflows/build.yml';       // where the template puts it

  const $ = id => document.getElementById('aapsb-' + id);
  // The texts are in the page (hidden list above), so they are translated with it.
  const M = {};
  document.querySelectorAll('[data-aapsb-msg]').forEach(el => { M[el.dataset.aapsbMsg] = el.textContent.trim(); });
  const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => k in vars ? vars[k] : all);
  const store = {
    get: k => { try { return localStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { localStorage.setItem(k, v); } catch {} }
  };
  const done = step => { const el = document.getElementById('aaps-builder-setup-step' + step); if (el) el.closest('section').classList.add('aapsb-done'); };

  // ---------- step 1: links ----------
  const userInput = $('user');
  userInput.value = store.get('ghUser') || '';
  const user = () => userInput.value.trim().replace(/^@/, '');
  const repoInput = $('repo');
  repoInput.value = store.get('ghRepo') || REPO_NAME;
  const repo = () => repoInput.value.trim() || REPO_NAME;

  const LINKS = [
    ['openWorkflowFile', '/blob/HEAD/' + WORKFLOW_PATH],
    ['openSecrets', '/settings/secrets/actions/new'],
    ['openSecrets2', '/settings/secrets/actions/new'],
    ['openActions', '/actions/workflows/build.yml'],
    ['openRuns', '/actions/workflows/build.yml']
  ];

  function updateLinks() {
    const u = user();
    store.set('ghUser', u);
    store.set('ghRepo', repo());
    // GitHub's own "Use this template" page, with its documented prefill parameters: the copy is
    // private and contains the build workflow. owner=@me is the signed-in user.
    const p = new URLSearchParams({ template_owner: TEMPLATE.owner, template_name: TEMPLATE.name,
                                    owner: '@me', name: repo(), visibility: 'private' });
    $('createRepo').href = 'https://github.com/new?' + p;
    document.querySelectorAll('.aapsb-repoUrl').forEach(el => { el.textContent = `github.com/${u || '…'}/${repo()}`; });
    const base = `https://github.com/${encodeURIComponent(u)}/${encodeURIComponent(repo())}`;
    for (const [id, path] of LINKS) $(id).href = u ? base + path : '#aaps-builder-setup-step1';
  }
  userInput.addEventListener('input', updateLinks);
  // Check that the username exists (GitHub's public API, sends only the name)
  let userTimer;
  async function checkUser() {
    const u = user();
    if (!u) { $('userMsg').textContent = ''; return; }
    try {
      const r = await fetch(`https://api.github.com/users/${encodeURIComponent(u)}`);
      if (u !== user()) return;
      if (r.status === 200) msg('userMsg', t('userOk'), 'ok');
      else if (r.status === 404) msg('userMsg', t('userBad'), 'err');
      else $('userMsg').textContent = '';
    } catch { $('userMsg').textContent = ''; }
  }
  userInput.addEventListener('input', () => { clearTimeout(userTimer); userTimer = setTimeout(checkUser, 600); });
  repoInput.addEventListener('input', updateLinks);
  for (const [id] of LINKS) {
    $(id).addEventListener('click', e => { if (!user()) { e.preventDefault(); userInput.focus(); alert(t('needUser')); } });
  }
  $('createRepo').addEventListener('click', () => done(1));

  // ---------- helpers ----------
  const utf8 = s => new TextEncoder().encode(s);
  function bytesToB64(bytes) {
    let s = '';
    for (let i = 0; i < bytes.length; i += 0x8000) s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
    return btoa(s);
  }
  const binStrToBytes = s => Uint8Array.from(s, c => c.charCodeAt(0));
  const sha1 = async (...parts) => {
    const all = new Uint8Array(parts.reduce((n, p) => n + p.length, 0));
    let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
    return new Uint8Array(await crypto.subtle.digest('SHA-1', all));
  };
  const eq = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
  // JKS uses the password as UTF-16BE bytes
  const utf16be = s => { const b = new Uint8Array(s.length * 2); for (let i = 0; i < s.length; i++) { b[2*i] = s.charCodeAt(i) >> 8; b[2*i+1] = s.charCodeAt(i) & 255; } return b; };

  async function copyText(text) {
    try { await navigator.clipboard.writeText(text); }
    catch {
      const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta);
      ta.select(); document.execCommand('copy'); ta.remove();
    }
  }
  function msg(id, text, cls) { const el = $(id); el.className = 'aapsb-msg ' + cls; el.textContent = text; }

  // Step 3 stays hidden until the key is ready. It is a plain list in the text above.
  const step3List = $('openSecrets').closest('ol');
  if (step3List) step3List.hidden = true;

  let secretValue = null;
  function setSecret(ksBytes, storePass, alias, keyPass) {
    const raw = [bytesToB64(ksBytes), storePass, alias, keyPass].join('|');
    secretValue = bytesToB64(utf8(raw));
    $('secretPreview').textContent = secretValue.slice(0, 16) + '…';
    done(2);
    $('s3wait').hidden = true;
    if (step3List) step3List.hidden = false;
  }

  // ---------- step 2a: existing keystore ----------
  function parseJks(bytes) {
    const v = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
    if (v.getUint32(0) !== 0xFEEDFEED) return null;
    let o = 12; const n = v.getUint32(8); const entries = [];
    const readUtf = () => { const len = v.getUint16(o); o += 2; const s = new TextDecoder().decode(bytes.subarray(o, o + len)); o += len; return s; };
    const skipCert = () => { if (v.getUint32(4) === 2) readUtf(); const len = v.getUint32(o); o += 4 + len; };
    for (let i = 0; i < n; i++) {
      const tag = v.getUint32(o); o += 4;
      const alias = readUtf(); o += 8;
      if (tag === 1) {
        const len = v.getUint32(o); o += 4;
        const key = bytes.subarray(o, o + len); o += len;
        const chain = v.getUint32(o); o += 4;
        for (let c = 0; c < chain; c++) skipCert();
        entries.push({ alias, key });
      } else { skipCert(); }
    }
    return { entries, body: bytes.subarray(0, o), digest: bytes.subarray(o, o + 20) };
  }

  // Sun JKS KeyProtector: verify key password without fully decrypting
  async function jksKeyPassOk(encKeyInfo, pass) {
    // EncryptedPrivateKeyInfo: SEQ { AlgId, OCTET STRING data }
    const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, encKeyInfo)));
    const data = binStrToBytes(asn.value[1].value);
    const salt = data.subarray(0, 20), enc = data.subarray(20, data.length - 20), check = data.subarray(data.length - 20);
    const pw = utf16be(pass);
    const plain = new Uint8Array(enc.length);
    let d = salt;
    for (let off = 0; off < enc.length; off += 20) {
      d = await sha1(pw, d);
      for (let j = 0; j < 20 && off + j < enc.length; j++) plain[off + j] = enc[off + j] ^ d[j];
    }
    return eq(await sha1(pw, plain), check);
  }

  let haveBytes = null, haveKind = null, haveJks = null;
  $('ksFile').addEventListener('change', async () => {
    const f = $('ksFile').files[0]; $('haveMsg').textContent = '';
    if (!f) return;
    haveBytes = new Uint8Array(await f.arrayBuffer());
    haveJks = null; haveKind = null;
    try { haveJks = parseJks(haveBytes); } catch { haveJks = null; }
    if (haveJks) {
      haveKind = 'jks';
      const sel = $('ksAliasSel');
      sel.innerHTML = '';
      haveJks.entries.forEach(e => sel.add(new Option(e.alias, e.alias)));
      if (haveJks.entries.length > 0) {
        sel.hidden = false; $('ksAlias').hidden = true; $('ksAlias').value = haveJks.entries[0].alias;
        sel.onchange = () => { $('ksAlias').value = sel.value; };
      }
    } else if (haveBytes[0] === 0x30) {
      haveKind = 'p12';
      $('ksAliasSel').hidden = true; $('ksAlias').hidden = false;
    } else {
      msg('haveMsg', t('errFormat'), 'err');
    }
  });
  $('samePass').addEventListener('change', () => { $('keyPassWrap').hidden = $('samePass').checked; });

  $('haveGo').addEventListener('click', async () => {
    const pass = $('ksPass').value, alias = $('ksAlias').value.trim();
    const keyPass = $('samePass').checked ? pass : $('keyPass').value;
    if (!haveBytes) return msg('haveMsg', t('errNoFile'), 'err');
    if (!haveKind) return msg('haveMsg', t('errFormat'), 'err');
    if (!pass || !alias || !keyPass) return msg('haveMsg', t('errEmpty'), 'err');
    if ([pass, alias, keyPass].some(s => s.includes('|'))) return msg('haveMsg', t('errPipe'), 'err');

    try {
      if (haveKind === 'jks') {
        const d = await sha1(utf16be(pass), utf8('Mighty Aphrodite'), haveJks.body);
        if (!eq(d, haveJks.digest)) return msg('haveMsg', t('errPass'), 'err');
        const entry = haveJks.entries.find(e => e.alias.toLowerCase() === alias.toLowerCase());
        if (!entry) return msg('haveMsg', t('errAlias', { aliases: haveJks.entries.map(e => e.alias).join(', ') }), 'err');
        if (!(await jksKeyPassOk(entry.key, keyPass))) return msg('haveMsg', t('errKeyPass'), 'err');
        setSecret(haveBytes, pass, entry.alias, keyPass);
        return msg('haveMsg', t('okHave'), 'ok');
      }
      // PKCS12
      let p12;
      try {
        const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, haveBytes)));
        p12 = forge.pkcs12.pkcs12FromAsn1(asn, pass);
      } catch (e) {
        if (/password|MAC/i.test(String(e && e.message))) return msg('haveMsg', t('errPass'), 'err');
        // Could not parse locally; let the build validate it
        setSecret(haveBytes, pass, alias, keyPass);
        return msg('haveMsg', t('okHaveUnchecked'), 'warn');
      }
      const names = [...new Set(p12.safeContents.flatMap(sc => sc.safeBags.flatMap(b => (b.attributes.friendlyName || []))))];
      if (names.length && !names.some(n => n.toLowerCase() === alias.toLowerCase())) {
        return msg('haveMsg', t('errAlias', { aliases: names.join(', ') }), 'err');
      }
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHave'), 'ok');
    } catch (e) {
      console.error(e);
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHaveUnchecked'), 'warn');
    }
  });

  // ---------- step 2b: new keystore ----------
  // Use the browser's cryptographic RNG for everything forge needs (salts, IVs, serial)
  forge.random.getBytesSync = n => String.fromCharCode.apply(null, crypto.getRandomValues(new Uint8Array(n)));
  forge.random.getBytes = (n, cb) => cb ? cb(null, forge.random.getBytesSync(n)) : forge.random.getBytesSync(n);
  let newKsBytes = null;
  $('newGo').addEventListener('click', async () => {
    const p1 = $('newPass').value, p2 = $('newPass2').value;
    if (p1.length < 8) return msg('newMsg', t('errShort'), 'err');
    if (p1 !== p2) return msg('newMsg', t('errMatch'), 'err');
    if (!/^[\x21-\x7e]+$/.test(p1) || p1.includes('|')) return msg('newMsg', t('errAscii'), 'err');
    $('newGo').disabled = true;
    msg('newMsg', t('working'), '');
    try {
      const kp = await crypto.subtle.generateKey(
        { name: 'RSASSA-PKCS1-v1_5', modulusLength: 2048, publicExponent: new Uint8Array([1, 0, 1]), hash: 'SHA-256' },
        true, ['sign', 'verify']);
      const pkcs8 = new Uint8Array(await crypto.subtle.exportKey('pkcs8', kp.privateKey));
      const key = forge.pki.privateKeyFromAsn1(forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, pkcs8))));
      const cert = forge.pki.createCertificate();
      cert.publicKey = forge.pki.setRsaPublicKey(key.n, key.e);
      cert.serialNumber = '01' + forge.util.bytesToHex(forge.random.getBytesSync(8));
      cert.validity.notBefore = new Date();
      cert.validity.notAfter = new Date(); cert.validity.notAfter.setFullYear(cert.validity.notBefore.getFullYear() + 50);
      const subject = [{ name: 'commonName', value: 'AAPS' }];
      cert.setSubject(subject); cert.setIssuer(subject);
      cert.sign(key, forge.md.sha256.create());
      const asn = forge.pkcs12.toPkcs12Asn1(key, [cert], p1, { algorithm: '3des', friendlyName: 'key0', generateLocalKeyId: true });
      newKsBytes = binStrToBytes(forge.asn1.toDer(asn).getBytes());
      setSecret(newKsBytes, p1, 'key0', p1);
      $('backupBox').hidden = false;
      msg('newMsg', t('okNew'), 'ok');
    } catch (e) {
      console.error(e);
      msg('newMsg', String(e), 'err');
      $('newGo').disabled = false;
    }
  });
  $('downloadKs').addEventListener('click', () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([newKsBytes], { type: 'application/octet-stream' }));
    a.download = 'aaps-keystore.jks';
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });

  // ---------- step 6: Google Drive access (GDRIVE_OAUTH2) ----------
  // The same Google OAuth client, scope and PKCE flow as the AAPS preparation page
  // (github.com/nightscout/aaps-ci-preparation), so the build workflow reads the value the same
  // way: base64(client_id|refresh_token). Google sends the browser to a loopback address where
  // nothing listens: the tab shows an error, but its address holds the answer. The user copies that
  // address here, and this page sends the code to Google's token endpoint, and nowhere else.
  // The PKCE verifier stays in this tab, so the code is useless to anything else that sees it.
  const GOOGLE_CLIENT_ID = '705061051276-5ssikkg2ag39l7hj9t63saq549n3s2n5.apps.googleusercontent.com';
  const GOOGLE_REDIRECT = 'http://127.0.0.1:47913/aaps-builder';
  const session = {
    get: k => { try { return sessionStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { sessionStorage.setItem(k, v); } catch {} }
  };
  const randomHex = n => [...crypto.getRandomValues(new Uint8Array(n))].map(b => b.toString(16).padStart(2, '0')).join('');
  const b64url = bytes => bytesToB64(bytes).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

  // The link is ready before the tap, so the browser opens it as a normal link and does not
  // block it as a pop-up.
  async function setGoogleLink(verifier, state) {
    const challenge = b64url(new Uint8Array(await crypto.subtle.digest('SHA-256', utf8(verifier))));
    const p = new URLSearchParams({
      client_id: GOOGLE_CLIENT_ID, redirect_uri: GOOGLE_REDIRECT, response_type: 'code',
      scope: 'https://www.googleapis.com/auth/drive.file', access_type: 'offline',
      // consent: Google sends a refresh token only when the user is asked, also after an earlier grant
      prompt: 'consent', code_challenge_method: 'S256', code_challenge: challenge, state
    });
    $('googleAuth').href = 'https://accounts.google.com/o/oauth2/v2/auth?' + p;
  }
  // A new attempt: new verifier and state
  function newGoogleAttempt() {
    const verifier = randomHex(32), state = randomHex(16);
    session.set('gVerifier', verifier);
    session.set('gState', state);
    return setGoogleLink(verifier, state);
  }
  // Keep the attempt of this tab if the page is reloaded while the user is in the Google tab
  if (session.get('gVerifier') && session.get('gState')) setGoogleLink(session.get('gVerifier'), session.get('gState'));
  else newGoogleAttempt();

  let gdriveValue = null;
  $('googleGo').addEventListener('click', async () => {
    const text = $('googleUrl').value.trim();
    if (!text) return msg('googleMsg', t('gNoUrl'), 'err');
    let params;
    try { params = new URL(text).searchParams; } catch { return msg('googleMsg', t('gNoCode'), 'err'); }
    if (params.get('error')) return msg('googleMsg', t('gDenied'), 'err');
    const code = params.get('code');
    if (!code) return msg('googleMsg', t('gNoCode'), 'err');
    if (params.get('state') !== session.get('gState')) return msg('googleMsg', t('gOldUrl'), 'err');
    $('googleGo').disabled = true;
    msg('googleMsg', t('gWorking'), '');
    try {
      const r = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams({
          client_id: GOOGLE_CLIENT_ID, code, code_verifier: session.get('gVerifier'),
          grant_type: 'authorization_code', redirect_uri: GOOGLE_REDIRECT
        })
      });
      const data = await r.json().catch(() => ({}));
      if (!r.ok) {
        msg('googleMsg', t('gFailed', { error: data.error || r.status }), 'err');
        await newGoogleAttempt();
        return;
      }
      if (!data.refresh_token) { msg('googleMsg', t('gNoRefresh'), 'err'); await newGoogleAttempt(); return; }
      gdriveValue = bytesToB64(utf8(GOOGLE_CLIENT_ID + '|' + data.refresh_token));
      $('gdrivePreview').textContent = gdriveValue.slice(0, 16) + '…';
      $('gdriveReady').hidden = false;
      $('googleUrl').value = '';
      msg('googleMsg', t('gOk'), 'ok');
      done(6);
      await newGoogleAttempt();      // the code is used up; a new tap starts a new attempt
    } catch (e) {
      console.error(e);
      msg('googleMsg', t('gFailed', { error: String(e) }), 'err');
    } finally {
      $('googleGo').disabled = false;
    }
  });

  // ---------- step 3 / 6: copy secret names and values ----------
  document.querySelectorAll('[data-aapsb-copy]').forEach(b => b.addEventListener('click', async () => {
    const kind = b.dataset.aapsbCopy;
    const values = { name: 'KEYSTORE_SET', gdrive: 'GDRIVE_OAUTH2', secret: secretValue, gdriveValue };
    await copyText(values[kind]);
    if (kind === 'secret') msg('copyMsg', t('copied'), 'ok');
    if (kind === 'name') msg('copyMsg', t('copiedName'), 'ok');
    if (kind === 'gdriveValue') msg('gdriveCopyMsg', t('gCopied'), 'ok');
    const label = b.textContent;
    b.textContent = t('copiedShort');
    setTimeout(() => { b.textContent = label; }, 2000);
  }));

  updateLinks();
  checkUser();
})();
</script>
