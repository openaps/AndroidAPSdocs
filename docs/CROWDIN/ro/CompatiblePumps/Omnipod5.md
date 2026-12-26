(omnipod5)=
# Omnipod 5

Aceste instrucțiuni sunt pentru folosirea pompelor **Omnipod 5** cu **AAPS**.

```{admonition} In development
:class: warning
Driverul Omnipod 5 este în dezvoltare. Nu face încă parte dintr-o versiune **AAPS** publicată și rulează doar în versiunile de test. Ecranele și pașii de pe această pagină se pot schimba până la publicare.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Cum folosește AAPS pompa Omnipod 5

Driverul Omnipod 5 funcționează aproape la fel ca [driverul Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** se conectează la pompă prin Bluetooth-ul telefonului. Nu este nevoie de RileyLink sau de alt dispozitiv de legătură (bridge).
- **AAPS** se conectează doar pentru a trimite o comandă (de exemplu un bolus sau o **TBR**) sau pentru a citi starea pompei și se deconectează imediat după aceea.
- **AAPS** controlează pompa ca pe o pompă obișnuită: setează ratele bazale, **TBR**-urile, bolusurile și **SMB**-urile. Modul automat propriu al pompei nu este folosit niciodată.
- Dozele și limitele sunt aceleași ca la DASH: bolusuri în pași de 0,05 U, rate bazale în pași de 0,05 U/h (minimum 0,05 U/h), **TBR**-uri de până la 30 U/h, pentru maximum 12 ore.
- Bolusurile extinse nu sunt acceptate.

Principala diferență față de DASH este **certificatul personal**. **AAPS** are nevoie de el pentru a se asocia cu o pompă Omnipod 5. Îl obțineți o singură dată, înainte să activați prima pompă, conectându-vă cu contul GitHub (vedeți [Obțineți certificatul Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Cerințe

- Pompe Omnipod 5.
- Un telefon Android compatibil, cu Bluetooth Low Energy (vedeți [Telefoane](../Getting-Started/Phones.md)).
- O versiune **AAPS** care conține driverul Omnipod 5.
- Un [cont GitHub](#omnipod5-github-account) cu o adresă de e-mail verificată, creat de cel puțin 7 zile.
- O conexiune la internet pe telefon, prima dată când activați o pompă.
- Un [sistem de monitorizare continuă a glicemiei (CGM)](../Getting-Started/CompatiblesCgms.md) compatibil, conectat la **AAPS** ca de obicei.

### Siguranța înainte de toate

Nu conectați **AAPS** la o pompă pentru prima dată fără să aveți:

1. Pompe de rezervă (3 sau mai multe).
2. Insulină de rezervă și materiale pentru injecții.
3. O telecomandă sau o aplicație Omnipod 5 funcțională, în cazul în care **AAPS** nu funcționează.

### Pompa comunică doar cu AAPS

Dispozitivul care activează o pompă este singurul dispozitiv care o poate controla. După ce **AAPS** a activat o pompă, nu mai puteți folosi telecomanda sau aplicația Omnipod 5 cu acea pompă. Păstrați totuși telecomanda sau aplicația, ca rezervă pentru următoarea pompă.

### Pompa continuă să administreze insulină fără AAPS

La activare, **AAPS** programează în pompă ratele bazale ale [**Profilului**](../SettingUpAaps/YourAapsProfile.md) activ. **TBR**-urile setate de **AAPS** rulează pentru un timp limitat. Dacă telefonul pierde legătura cu pompa, pompa revine la aceste rate bazale când se termină **TBR**-ul.

### Limitele profilului

Se aplică aceleași limite ca la DASH:

- Profilurile **AAPS** acceptă doar rate bazale care încep la oră fixă. O rată care începe la 09:30 trebuie mutată la 09:00 sau la 10:00.
- Ratele bazale de 0 U/h nu sunt acceptate într-un **Profil**. Folosiți în schimb o **TBR** zero, **Deconectați pompa** sau **Suspendați bucla**.

(omnipod5-select)=
## Selectarea Omnipod 5 în AAPS

1. Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal și selectați **Configurație**.
2. Apăsați **Pompă** și selectați **Omnipod 5** (*„Integrarea pompei pentru Omnipod 5.”*).
3. Cardul **Omnipod 5** afișează acum două butoane:
   - **Setări** deschide [setările Omnipod 5](#omnipod5-settings).
   - **Deschideți modulul** deschide [ecranul pompei Omnipod 5](#omnipod5-pump-screen).

![Modulul Omnipod 5 selectat în Configurație > Pompă](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Ecranul pompei Omnipod 5

Îl deschideți cu **Gestionați** > **Pompă** sau cu **Deschideți modulul** de pe cardul **Omnipod 5**. Aici activați și dezactivați pompele, actualizați starea pompei și consultați istoricul pompei.

Fără o pompă activă, câmpul **Stare pompă** afișează **Nicio pompă activă** și este afișat butonul **Activați pompa**:

![Ecranul pompei Omnipod 5 fără o pompă activă](../images/v4/Pumps/omnipod5_pump_screen.png)

Cu o pompă activă, ecranul afișează informațiile despre pompă și butonul **Dezactivați pompa**:

![Ecranul pompei Omnipod 5 cu o pompă activă](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Câmpurile și butoanele sunt aceleași ca pe ecranul pompei DASH: vedeți [Câmpuri](#omnipod-dash-tab) și lista de butoane de sub această secțiune. Câteva observații:

- **Stare administrare** este afișat doar în versiunile cu mod inginer.
- **Rezervor** afișează *Peste 50,00 U rămase* până când în pompă rămân mai puțin de 50 de unități. Apoi afișează cantitatea exactă.
- După o defecțiune a pompei, câmpul **Notificare telecomandă** afișează defecțiunea așa cum ar fi afișat-o aplicația Omnipod 5, de exemplu *Blocaj detectat*, *Pompa nu mai are insulină*, *Pompă expirată*, *Pompă oprită* sau *Eroare pompă*.
- Nu există niciun buton pentru suspendarea pompei. Pentru a opri administrarea insulinei pentru un timp, setați o **TBR** zero.

Pictograma **Setări** (roată dințată) din colțul din dreapta sus deschide [setările Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Obțineți certificatul Omnipod 5

**AAPS** are nevoie de un certificat personal pentru a se asocia cu pompele Omnipod 5. Îl obțineți o singură dată, conectându-vă cu GitHub. După aceea, puteți activa pompe noi fără conexiune la internet.

Nu trebuie să porniți singur acest pas: când apăsați **Activați pompa** și nu este instalat încă niciun certificat, **AAPS** deschide mai întâi ecranul **Importați certificatul**.

(omnipod5-github-account)=
### Contul dumneavoastră GitHub

Folosiți contul GitHub pe care îl folosiți pentru a construi **AAPS**. Contul trebuie:

- să aibă o **adresă de e-mail verificată**: trebuie să fi apăsat linkul de confirmare pe care vi l-a trimis GitHub,
- să fie creat de cel puțin **7 zile**.

Dacă nu aveți încă un cont GitHub, vedeți [Construire AAPS](../SettingUpAaps/BuildingAaps.md). Creați-l cu cel puțin o săptămână înainte de data la care vreți să începeți cu Omnipod 5.

### Pași

1. Asigurați-vă că telefonul este conectat la internet. Deschideți ecranul pompei Omnipod 5 și apăsați **Activați pompa**.

   Dacă nu există conexiune la internet, **AAPS** afișează *Nu se poate conecta. Este necesară o conexiune la internet pentru a obține certificatul Omnipod 5.* Conectați telefonul la internet și apăsați **Încercați din nou**.

   ![Ecranul Importați certificatul fără conexiune la internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Se deschide ecranul **Importați certificatul** și se încarcă pagina **Connect O5 to AAPS**. Citiți-o și apăsați **Sign in with GitHub** (conectare cu GitHub).

   Datele de conectare GitHub sunt folosite doar pentru acest pas. Ele nu sunt salvate de **AAPS**.

   ![Pagina Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Se deschide pagina de conectare GitHub: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager este serviciul care emite certificatul dumneavoastră. Introduceți numele de utilizator GitHub sau adresa de e-mail și parola, apoi apăsați **Sign in**.

   ![Pagina de conectare GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Dacă folosiți autentificarea în doi pași pe GitHub, confirmați conectarea așa cum o faceți de obicei. De exemplu, deschideți aplicația GitHub Mobile și introduceți cifrele afișate pe telefon.

   ![Pagina GitHub pentru autentificarea în doi pași](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Pentru un moment este afișat *You are being redirected to the authorized application*. Așteptați: nu trebuie să apăsați linkul.

   ![Pagina de redirecționare](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** afișează *Certificatul Omnipod 5 a fost importat* și asistentul de activare se deschide la pasul **Umplere pompă**. Continuați cu [Activați pompa](#omnipod5-activate-pod), pasul 2.

GitHub vă trimite un e-mail că o aplicație terță (*OSAID Keymanager*) cu permisiunea *user:email* a fost autorizată pentru contul dumneavoastră. Acest lucru este normal: serviciul citește doar adresa dumneavoastră de e-mail, pentru a verifica contul.

![E-mailul de la GitHub după conectare](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Certificatul este salvat criptat pe telefon. Nu face parte din setările exportate. După o reinstalare a **AAPS** sau pe un telefon nou, **AAPS** vă cere să vă conectați din nou cu GitHub data viitoare când apăsați **Activați pompa**. Asigurați-vă că telefonul are conexiune la internet în acel moment.
```

(omnipod5-activate-pod)=
## Activează pompă

1. Deschideți ecranul pompei Omnipod 5 (**Gestionați** > **Pompă**) și apăsați **Activați pompa**.

   Prima dată, **AAPS** vă cere mai întâi să [obțineți certificatul](#omnipod5-certificate).

   Dacă nu ați activat niciodată un **profil** în **AAPS**, asistentul afișează mai întâi pasul **Profil necesar**: selectați profilul de aplicat la activare și continuați.

2. La pasul **Umplere pompă**, umpleți o pompă nouă cu suficientă insulină pentru 3 zile, **cel puțin 80 de unități**. Ascultați cele două semnale sonore ale pompei: ele înseamnă că minimul de 80 de unități a fost umplut. Goliți complet seringa de umplere, chiar și după cele două semnale sonore. Nu scoateți încă capacul acului pompei.

   ***NOTĂ:** Amorsarea pompei folosește aproximativ 3-10 unități. Țineți cont de acest lucru când calculați insulina de care aveți nevoie pentru 3 zile.*

   Țineți pompa nouă aproape de telefon și apăsați **Următor**.

   ![Pasul Umplere pompă](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Dacă folosiți mai multe tipuri de insulină în **AAPS**, este afișat pasul **Selectați insulina**. **Va fi activată** arată insulina pe care o va folosi **AAPS**. Dacă ați umplut pompa cu o altă insulină, apăsați **Schimbați** și selectați-o. **AAPS** aplică o **schimbare de profil** cu această insulină la finalul activării. Apăsați **Următor**.

   ![Pasul Selectați insulina](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. La pasul **Inițializare pompă**, **AAPS** se asociază cu pompa nouă și o amorsează. Auziți un clic, apoi o serie de ticăituri în timp ce pompa se amorsează singură. Când acest lucru s-a terminat, apare butonul **Următor**. Apăsați **Următor**.

   ![Pasul Inițializare pompă în timpul asocierii](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Pasul Inițializare pompă la final](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Dacă este afișată o eroare, cum ar fi *Scanare nereușită* sau *Au fost găsite prea multe pompe*, apăsați **Reîncercați**. Pentru *Au fost găsite prea multe pompe*, îndepărtați-vă mai întâi de alte pompe care așteaptă să fie activate.

5. Dacă gestionați rotația locurilor de infuzare în **AAPS** (**Gestionați rotația locului de infuzare al pompei** în setările [Rotație loc](#Aapsscreens-site-rotation)), este afișat pasul **Locul de inserție**. Apăsați pe diagrama corpului locul unde veți pune pompa și apăsați **Următor** sau apăsați **Omiteți**.

   ![Pasul Locul de inserție](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Pregătiți locul de infuzie: spălați-vă pe mâini, curățați pielea cu apă și săpun sau cu un șervețel cu alcool și lăsați-o să se usuce complet.

   La pasul **Atașare pompă**, scoateți capacul acului pompei. Dacă iese canula sau orice altceva din pompă, **OPRIȚI-VĂ**: apăsați **Anulați** și începeți din nou cu o pompă nouă. Dacă totul arată normal, îndepărtați folia de pe adeziv și lipiți pompa pe locul ales. Apăsați **Următor**.

   ![Pasul Atașare pompă](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. O fereastră vă cere să confirmați: *Când apăsați OK, canula va fi introdusă.* **Apăsați OK doar când pompa este atașată pe corp.**

   ![Confirmarea înainte de introducerea canulei](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. La pasul **Inserare canulă**, **AAPS** setează programul bazal, iar pompa introduce canula. Acest lucru poate dura 1-2 minute. Când canula a fost introdusă, apare butonul **Următor**. Apăsați **Următor**.

   ***NOTĂ:** Dacă prindeți pielea între degete lângă pompă înainte de introducerea canulei, canula intră mai ușor.*

   ![Pasul Inserare canulă în desfășurare](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Pasul Inserare canulă la final](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Este afișat pasul **Pompă activată**. Verificați dacă canula a fost introdusă corect. Schimbați pompa dacă credeți că nu a fost. Apăsați **Finalizați**.

   ![Pasul Pompă activată](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Ecranul pompei arată acum pompa activă, cu **Stare pompă** *Rulează*. **Activați pompa** este înlocuit de **Dezactivați pompa**: trebuie să dezactivați pompa activă înainte să puteți activa una nouă.

    ***NOTĂ:** Exportați setările după fiecare activare a pompei și copiați fișierul într-un loc sigur, în afara telefonului (vedeți [Exportați setările](../Maintenance/ExportImportSettings.md)).*

Dacă o activare s-a oprit după ce pompa a fost amorsată, apăsarea pe **Activați pompa** continuă de la pasul **Atașare pompă**.

(omnipod5-daily-use)=
## Dezactivare, alerte și istoricul pompei

Acestea funcționează la fel ca la DASH:

- [Dezactivați pompa](#omnipod-dash-deactivate-pod) și [Renunțarea la o pompă](#omnipod-dash-discard-pod) când pompa nu mai răspunde.
- [Reluarea administrării insulinei](#omnipod-dash-resuming-insulin-delivery) când administrarea a rămas suspendată după o **Schimbare de profil**.
- [Oprirea alertelor pompei](#omnipod-dash-silencing-pod-alerts) pentru alertele de expirare și de rezervor aproape gol.
- [Vizualizarea istoricului pompei](#omnipod-dash-view-pod-history), inclusiv bolusurile mici de *Corecție bazală* pe care driverul le trimite singur.

O pompă expiră la 72 de ore după activare (**Pompa expiră**). Ea continuă să administreze insulină încă 8 ore (perioada de grație) și se oprește la **Oprire definitivă pompă**, la 80 de ore după activare.

(omnipod5-settings)=
## Setări Omnipod 5

Le deschideți cu pictograma **Setări** (roată dințată) de pe ecranul pompei Omnipod 5 sau cu **Setări** de pe cardul **Omnipod 5** din **Configurație** > **Pompă**.

Setările sunt aceleași ca setările DASH, în trei secțiuni:

- [Semnale sonore de confirmare](#omnipod-dash-settings): semnalele sonore ale pompei pentru bolus, bazală, **SMB** și **TBR**.
- **Alerte**: mementoul de expirare, alerta de expirare și alerta de rezervor aproape gol. Când le schimbați în timp ce o pompă este activă, **AAPS** trimite noile setări de alertă la pompă.
- **Notificări**: dacă **AAPS** redă un sunet atunci când nu este sigur că o **TBR**, un **SMB** sau un bolus a fost administrat și atunci când administrarea este suspendată.

Nu există secțiunea **Setări avansate**: asocierea Bluetooth nu este disponibilă pentru Omnipod 5.

(omnipod5-troubleshooting)=
## Depanare

Majoritatea problemelor sunt aceleași ca la DASH: vedeți [Depanare](#omnipod-dash-troubleshooting) și [Depanarea Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Problemele de mai jos sunt specifice pentru Omnipod 5.

### Probleme cu certificatul

- *Nu se poate conecta. Este necesară o conexiune la internet pentru a obține certificatul Omnipod 5.*: conectați telefonul la internet și apăsați **Încercați din nou**.
- Conectarea la GitHub este refuzată: verificați dacă adresa de e-mail a contului GitHub este verificată și dacă contul a fost creat de cel puțin 7 zile.
- *Eroare la importul certificatului* sau *Certificatul nu a putut fi importat. Vă rugăm să încercați din nou.*: reveniți la ecranul pompei și apăsați din nou **Activați pompa**.
- *WebView-ul acestui dispozitiv nu acceptă puntea pentru certificat.*: actualizați **Android System WebView** din Magazin Google Play și încercați din nou.

### Comenzi incerte

Dacă telefonul pierde legătura cu pompa în timp ce trimite o comandă, **AAPS** poate să nu fie sigur dacă acea comandă a fost executată. Atunci afișează o notificare, de exemplu *Nu s-a putut verifica dacă bolusul SMB (0,55 U) a reușit. Reîmprospătați starea pompei pentru a confirma sau infirma această comandă.*

Apăsați **Actualizați** pe ecranul pompei Omnipod 5 când pompa este în raza de acțiune. Până când comanda incertă este confirmată sau infirmată, **AAPS** nu trimite bolusuri sau **TBR**-uri noi (*O doză anterioară nu a putut fi confirmată cu pompa, așa că nu a fost trimisă una nouă.*).

### Defecțiuni ale pompei

Când o pompă se defectează, ea oprește administrarea insulinei și emite semnale sonore. **AAPS** afișează o notificare cu codul defecțiunii. Câmpul **Notificare telecomandă** de pe ecranul pompei vă spune ce s-a întâmplat, așa cum ar face aplicația Omnipod 5, de exemplu *Blocaj detectat. Administrarea insulinei a fost oprită. Schimbați acum pompa. Verificați glicemia.*

Verificați-vă glicemia, apoi [dezactivați pompa](#omnipod-dash-deactivate-pod) și activați una nouă. O pompă cu defecțiune nu poate fi folosită din nou.

(omnipod5-help)=
## Unde să obțineți ajutor

Driverul Omnipod 5 este făcut de voluntari. Citiți mai întâi această pagină și [pagina Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Apoi întrebați pe canalul *#AAPS* de pe **Discord** ([link de invitație](https://discord.gg/4fQUWHZ4Mw)) sau vedeți [Unde pot primi ajutor](../GettingHelp/WhereCanIGetHelp.md). Raportați erorile în [GitHub issues](https://github.com/nightscout/AndroidAPS/issues), împreună cu [fișierele jurnal](../GettingHelp/AccessingLogFiles.md).
