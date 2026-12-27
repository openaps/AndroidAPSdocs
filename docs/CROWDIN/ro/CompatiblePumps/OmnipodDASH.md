# Omnipod DASH

Aceste instrucțiuni sunt pentru configurarea pompei din generația **Omnipod DASH** **(NU Omnipod Eros)**. Driverul DASH este o metodă bine stabilită de a folosi bucla cu Omnipod.

```{contents} Table of contents
:depth: 1
:local: true
```

## Specificații Omnipod DASH

Caracteristici principale ale **Omnipod DASH** („DASH”):

- Pompele DASH se recunosc după **capacul albastru al acului** (pompa Eros, mai veche, are capacul acului transparent). Pompele sunt în rest identice în ceea ce privește dimensiunile fizice.
- DASH nu necesită un dispozitiv BLE link/bridge (NU este nevoie de RileyLink, OrangeLink sau EmaLink).
- Conexiunea Bluetooth a DASH este utilizată numai atunci când se trimite o comandă (spre exemplu un Bolus) și se deconectează imediat după emiterea comenzii.
- **AAPS** va aștepta accesibilitatea pompei pentru a trimite comenzi.
- La activarea pompei, **AAPS** va găsi și se va conecta la o nouă pompă DASH.
- Rază de acțiune preconizată: 5-10 metri (Rezultatele pot varia).

(omnipod-dash-constraints)=

## Constrângeri/probleme AAPS cunoscute pentru Omnipod DASH
- Recomandarea generală este să rulați **AAPS** pe Android 14 sau 16. Comunitatea a raportat multe [probleme](https://github.com/nightscout/AndroidAPS/issues/3471) cu Android 15. Totuși, dacă folosiți Android 15, probabil va trebui să activați **Asociere Bluetooth** (în secțiunea **Setări avansate** din [setările Dash](#omnipod-dash-advanced-settings)) pentru a activa și folosi cu succes pompele. Vedeți [Depanare generală](../GettingHelp/GeneralTroubleshooting.md) pentru mai multe informații despre setările de asociere.
- Trecerea la ora de vară/iarnă și schimbările de fus orar nu sunt aplicate automat. După o schimbare de oră trebuie să actualizați manual pompa: apăsați **Actualizați** pe ecranul pompei DASH, apoi apăsați **Setați ora** (afișat când fusurile orare ale pompei și ale telefonului sunt diferite) sau efectuați o **schimbare de profil** (vedeți [Schimbarea fusului orar pentru Omnipod Dash](#timezone-traveling-with-pumps)).
- Dash acceptă doar rata bazale în pași de 0,05 U/h. Dacă încercați să setați bazala cu pași de 0,01 în profilul **AAPS**, AAPS nu vă va da un avertisment, chiar dacă pompa va rotunji rata bazală în pași de 0,05. Dacă deschideți **Istoric pompă** pe ecranul pompei DASH, va fi afișat că s-a setat bazala de 0,05. Acest lucru înseamnă, de asemenea, cea mai mică rată bazală permisă de DASH din **AAPS** este de 0,05U/h.
- Fișierul de setări conține sesiunea activă a pompei. Exportați setările după fiecare activare a unei pompe și vedeți [Exportul și importul setărilor](#omnipod-dash-export-import) înainte de a importa setări.
- La setarea unui profil bazal nou, DASH va suspenda administrarea înainte de a seta noul **Profil** bazal. Dacă apare o întrerupere sau o eroare de comunicare, administrarea poate rămâne suspendată până când **AAPS** setează din nou profilul bazal (la fiecare 15 minute) sau până când o reluați manual. Vedeți secțiunea [Reluarea administrării de insulină](#omnipod-dash-resuming-insulin-delivery) pentru detalii.
- În cazul în care alertele sunt configurate, iar pompa este pe cale să expire, pompa va continua să piuie până când alertele sunt reduse la tăcere, Vedeți [Suprimarea alertelor pompei](#omnipod-dash-silencing-pod-alerts) pentru detalii.
- Există o serie de probleme cunoscute cu Bluetooth, care pot cauza probleme de activare a pompei. Vedeți [Depanarea Bluetooth](../GettingHelp/BluetoothTroubleshooting.md) pentru problema cunoscută și soluțiile la aceste probleme.

(hardware-software-requirements)=

(omnipod-dash-hardware-software-requirements)=
## Cerințe hardware și software

- Omnipod DASH este identificat prin capacul albastru al acului.

![Pompă Omnipod](../images/DASH_images/Omnipod_Pod.png)

- **Un telefon Android compatibil** cu Bluetooth Low Energy (BLE) (vedeți [Telefoane](../Getting-Started/Phones.md) pentru mai multe informații). În plus, următoarele informații vă vor ghida cu privire la alte aspecte esențiale pentru activarea și utilizarea cu succes a DASH pe un telefon compatibil:
    -  Driverul **AAPS** Omnipod Dash se conectează cu pompa DASH folosind Bluetooth.  
      **AAPS** va stabili automat o nouă conexiune Bluetooth la pompă de fiecare dată când trebuie să trimită o comandă (spre exemplu, un bolus), după trimiterea comenzii, conexiunea Bluetooth este deconectată imediat.
       - **NOTĂ:**
         - Conexiunea Bluetooth poate fi întreruptă/perturbată de alte dispozitive Bluetooth conectate la telefonul care rulează **AAPS**, cum ar fi căștile șamd... Dispozitive ca acestea pot cauza erori de conectare sau probleme de activare ale pompei pe unele modele de telefoane. Este bine să consultați lista [configurațiilor hardware testate](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true) pentru configurații care funcționează, când alegeți telefonul pentru o configurație Omnipod DASH.
         - Există o serie de probleme cunoscute cu Bluetooth, care pot cauza probleme de activare a pompei (Vedeți [Depanarea](#omnipod-dash-troubleshooting) pentru sfaturi cu privire la alte probleme Bluetooth) în mod specific secțiunea [probleme legate de Bluetooth](#omnipod-dash-bluetooth-related-issues).
    - Telefonul trebuie să ruleze **Android 12 sau mai nou**, cu **AAPS** construit și instalat conform instrucțiunilor [**Construire AAPS**](../SettingUpAaps/BuildingAaps.md). Folosiți întotdeauna cea mai recentă versiune lansată.
- Un [**Senzor de monitorizare continuă a glicemiei (CGM)**](../Getting-Started/CompatiblesCgms.md) compatibil

Instrucțiunile de mai jos explică cum să activați o nouă sesiune de pompă prin utilizarea **AAPS**. Ar trebui să așteptați ca pompa curentă să fie aproape de expirare, pentru că va trebui să activați o pompă nouă cu **AAPS**. Odată ce o pompă este dezactivată, nu poate fi reutilizată/reactivată, dezactivarea este finală.

## Înainte să începeți

Asigurați-vă că ați citit și înțeles acest ghid, că ați citit și înțeles secțiunea **Înainte de a începe**, precum și  **[Constrângeri și Probleme Omnipod și AAPS](#omnipod-dash-constraints)** pentru a evita apariția unor probleme cunoscute.

### **SIGURANȚA MAI ÎNTÂI** - **NU AR TREBUI** să încercați să conectați **AAPS** la o pompă Omnipod DASH pentru prima oară fără să aveți acces la următoarele:
1. Pompe suplimentare (3 sau mai multe de rezervă)
2. Insulină de rezervă și stilouri de insulină
3. Un PDM Omnipod (În cazul în care**AAPS** nu funcționează)
4. Telefoanele acceptate sunt o necesitate! (Vedeți [Cerințele Hardware/Software](#hardware-software-requirements))
5. Versiunea corectă a AAPS construită și instalată

### Telecomanda dumneavoastră Omnipod Dash va fi redundantă după ce driverul AAPS Dash vă activează pompa.
- Înainte de utilizarea **AAPS** ar fi trebuit ca dumneavoastră sau persoana care vă îngrijește să gestioneze pompa folosind telecomanda Omnipod (sau în unele regiuni o aplicație de telefon) pentru a trimite comenzi către pompa DASH (spre exemplu un bolus).
- DASH poate facilita o singură conexiune cu un singur dispozitiv Bluetooth (de exemplu telecomanda sau telefon) pentru gestionare și trimiterea comenzilor.
- Dispozitivul care activează cu succes pompa este singurul dispozitiv care are permisiunea de a comunica cu acea pompă din acel moment. Asta înseamnă că odată ce activați DASH cu telefonul dumneavoastră Android folosind **AAPS**, **nu vei mai putea folosi telecomanda cu acea pompă!** Pentru perioada în care pompa este activă ** driverul Dash** care rulează pe telefonul dumneavoastră Android este acum noua telecomanda pentru pompă.
- **NU aruncați telecomanda Omnipod!** Se recomandă să fie păstrat ca o copie de rezervă și pentru urgențe, de exemplu când telefonul se pierde sau **AAPS** nu funcționează corect.

### Pompa **NU VA** opri administrarea insulinei atunci când nu este conectată la AAPS.
Ratele bazale implicite sunt programate pe pompă la momentul activării așa cum sunt definite în [**profilul**](../SettingUpAaps/YourAapsProfile.md) care este activat în prezent.  
Atâta timp cât **AAPS** este operațional va trimite comenzi de ajustare ale ratei bazale care vor rula pentru un maximum de 120 de minute.  
Când pentru vreun motiv anume pompa nu primește comenzi noi (de exemplu pentru că comunicarea a fost pierdută din cauza distanței pompă ➜ telefon) pompa va reveni la rata bazală implicită așa cum a fost setată în [**profilul**](../SettingUpAaps/YourAapsProfile.md) dumneavoastră.

### Profilul(urile) AAPS nu acceptă intervale de 30 minute pentru ratele bazale
Dacă sunteți la început cu **AAPS** și configurați [**profilul**](../SettingUpAaps/YourAapsProfile.md) ratei bazale pentru prima dată, vă rugăm să rețineți că ratele bazale la intervale de o jumătate de oră nu sunt acceptate. De exemplu, pe telecomanda Omnipod, dacă aveţi o rată bazală de 1,1 unități care începe la ora 09:30 și cu o durată de 2 ore care se termină la ora 11:30, nu este posibilă reproducerea exactă acestui **Profil** de bazale în **AAPS**.  
Va trebui să schimbați această rată bazală de 1,1 unități într-un interval de timp de fie 9:00-11:00, sau 10:00-12:00. Chiar dacă hardware-ul DASH însuși suportă incrementele de 30 de minute ale **profilului** ratei bazale, **AAPS** NU acceptă această caracteristică.

### Valori bazale de 0U/h ale profilului NU sunt acceptate în AAPS
Deși DASH acceptă o rată bazală de zero, **AAPS** folosește multiplii ai ratelor bazale din **Profil** pentru a determina tratamentul automat; nu poate funcționa cu rată bazală de zero.  
În schimb o rată bazală temporară de zero poate fi obținută prin funcția "Deconectare pompă", ori printr-o combinație de Oprire buclă/Rate bazale temporare sau Suspendare buclă/Rate bazale temporare.  
**NOTĂ:** Cea mai mică rată bazală permisă de către DASH în **AAPS** este 0,05U/h.

## Selectare Dash în AAPS

Există **două** moduri de a selecta driverul Omnipod DASH în **AAPS**:

### Opțiunea 1: Instalări noi

Când instalați **AAPS** pentru prima dată, **Asistentul de configurare** vă ghidează prin funcțiile principale și cerințele de instalare ale **AAPS**. Când ajungeți la pasul **Pompă**, selectați **Omnipod Dash**.

![Pasul Pompă din asistentul de configurare, cu Omnipod Dash](../images/setup-wizard/Wizard-Pump-Omnipod.png)

Dacă încă nu sunteți sigur, puteți selecta deocamdată **Pompă virtuală** și puteți selecta **Omnipod Dash** mai târziu, după configurarea **AAPS** (vedeți Opțiunea 2).

(omnipod-dash-option-2-config-builder)=
### Opțiunea 2: ecranul Configurație

Pe o instalare existentă puteți selecta pompa **Omnipod Dash** din ecranul **Configurație**:

1. Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal și selectați **Configurație**.
2. Apăsați **Pompă** și selectați butonul radio **Omnipod Dash** (*„Integrare pompă pentru Omnipod Dash (noul model cu Bluetooth, cu capac albastru al acului)”*).

3. După ce este selectat, cardul **Omnipod Dash** afișează două butoane:
   - **Setări** deschide [setările Dash](#omnipod-dash-settings).
   - **Deschideți modulul** deschide [ecranul pompei DASH](#omnipod-dash-tab).

   ![Modulul Omnipod Dash activat în Configurație > Pompă](../images/v4/Pumps/dash_enabled.png)

### Verificarea Selecției Driverului Omnipod

Pentru a verifica dacă **Omnipod Dash** este selectat, deschideți **Gestionați** (navigarea de jos a ecranului principal) și apăsați **Pompă**. Se deschide ecranul pompei DASH, descris în secțiunea următoare.

(omnipod-dash-tab)=

## Ecranul pompei DASH

Pe ecranul pompei DASH vă gestionați pompele: le activați și dezactivați, actualizați starea pompei, opriți alertele și consultați istoricul pompei. Deschideți-l cu **Gestionați** > **Pompă** sau cu **Deschideți modulul** pe cardul **Omnipod Dash** din **Configurație** > **Pompă**.

Acesta este ecranul fără pompă activă:

![Ecranul pompei DASH fără pompă activă](../images/v4/Pumps/dash_pump_screen.png)

Și acesta este ecranul cu pompă activă:

![Ecranul pompei DASH cu pompă activă](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

Pictograma **Setări** (roată dințată) din colțul din dreapta sus deschide [setările Dash](#omnipod-dash-settings).

***NOTĂ:** Dacă un câmp de pe ecranul pompei afișează (incert), apăsați **Actualizați** pentru a actualiza starea pompei.*

### Câmpuri

- **Adresă Bluetooth:** Adresa Bluetooth a pompei.

- **Calitatea conexiunii:** Cât de sigur se conectează **AAPS** la pompă, afișat ca *conexiuni reușite / toate încercările de conectare :: rata de succes*, de exemplu `412/420 :: 98.10 %`. După mai mult de 50 de conexiuni reușite, valoarea devine galbenă sub 90 % și roșie sub 70 %. O valoare scăzută indică o problemă de Bluetooth (vedeți [Probleme legate de Bluetooth](#omnipod-dash-bluetooth-related-issues)).

- **Stare administrare:** Starea brută a administrării, raportată de pompă. Acest câmp este afișat doar în versiunile construite în modul de inginerie.

- **ID unic:** ID-ul unic pe care **AAPS** l-a dat pompei în timpul activării.

- **Număr LOT:** Numărul lotului de producție al pompei.

- **Număr de secvență:** Numărul de secvență al pompei.

- **Versiune Firmware:** Versiunile firmware și Bluetooth ale pompei.

- **Timp pompă:** Ora curentă de pe pompă, cu fusul său orar. Textul devine roșu când fusul orar al pompei este diferit de cel al telefonului și galben când ora pompei diferă cu mai mult de 10 minute.

- **Pompa expiră:** Data și ora la care expiră pompa (72 de ore după activare). Textul devine galben în ultimele 4 ore dinaintea acestei ore. Nu devine niciodată roșu, deoarece pompa continuă să administreze insulină și după aceasta.

- **Oprire definitivă pompă:** Sfârșitul perioadei de grație a pompei (8 ore după **Pompa expiră**, pentru o durată maximă de funcționare a pompei de 80 de ore). Textul devine galben când începe perioada de grație (la **Pompa expiră**) și roșu în ultimele 4 ore dinaintea opririi definitive. În timpul perioadei de grație afișează și timpul rămas, de exemplu *(17m remaining)*. La oprirea definitivă pompa nu mai administrează insulină și trebuie schimbată.

  ![Pompa expiră cu galben și Oprire definitivă pompă cu roșu, cu mai puțin de o oră înainte de oprirea definitivă](../images/v4/Pumps/dash_pump_screen_grace_period.png)

- **Stare pompă:** Starea pompei: **Nicio pompă activă**, **Setare în desfășurare**, **Rulează**, **Suspendat** sau, după o defecțiune a pompei, **ALARM**.

- **Ultima conexiune:** Cu cât timp în urmă a comunicat **AAPS** ultima dată cu pompa.

  - *Acum câteva momente* - acum mai puțin de 10 secunde.

  - *Mai puțin de un minut în urmă* - între 10 și 60 de secunde în urmă.

  - *XX minute în urmă* - acum mai mult de 1 minut (și *X ore și XX minute în urmă* după o oră).

- **Ultimul bolus:** Cantitatea ultimului bolus trimis către pompă și cu cât timp în urmă a fost administrat. Un bolus neconfirmat este marcat cu (incert).

- **Rată bazală implicită:** Rata bazală programată pentru ora curentă în **profilul** dumneavoastră bazal.

- **Rată bazală temporară:** Rata bazală temporară (TBR) care rulează în prezent, cu ora de început și durata. Acest câmp este afișat doar cât timp rulează o TBR.

- **Rezervor:** Afișează *Peste 50 U rămase* când în rezervor au mai rămas mai mult de 50 de unități. Sub 50 de unități este afișată cantitatea exactă. Valoarea devine roșie sub 20 de unități.

- **Total administrat:** Cantitatea totală de insulină administrată din rezervor. Aceasta include insulina folosită pentru amorsare.

- **Alerte active ale pompei:** Alertele active în prezent pe pompă, de exemplu *Pompa va expira în curând* sau *Nivel rezervor scăzut*.

- **Erori:** Defecțiunea pompei, dacă pompa a căzut, afișată în roșu ca *Defecțiune pompă:* urmată de codul și numele defecțiunii, de exemplu *Defecțiune pompă: 020 ALARM_OCCLUDED*. Consultați [Istoric pompă](#omnipod-dash-view-pod-history) și fișierele jurnal pentru erori anterioare și informații mai detaliate. Vedeți [Defecțiunile pompei](#omnipod-dash-pod-failures).

- **Notificare telecomandă:** Afișată doar după o defecțiune a pompei. Arată defecțiunea așa cum ar fi afișat-o telecomanda Omnipod (PDM): un titlu (de exemplu *Ocluzie detectată*, *Rezervor gol* sau *Pompă expirată*), ce s-a întâmplat (de exemplu *Administrarea insulinei a fost oprită. Schimbați acum pompa.*) și un cod *Ref:*.

### Butoane

Butoanele din partea de jos a ecranului pompei se schimbă în funcție de starea pompei. Sunt afișate doar butoanele potrivite în acel moment.

- **Actualizați:** Cere pompei starea curentă.
  - *Folosiți-l pentru a actualiza starea pompei și pentru a șterge câmpurile care afișează (incert).*
  - *Vedeți secțiunea [Depanare](#omnipod-dash-troubleshooting) de mai jos pentru mai multe informații.*

- **Opriți alertele:** Oprește semnalele sonore de alertă ale pompei (de exemplu expirarea pompei sau rezervorul aproape gol). Este afișat doar cât timp pompa are o alertă activă. Vedeți [Oprirea alertelor pompei](#omnipod-dash-silencing-pod-alerts).

- **Reluați administrarea:** Reia administrarea insulinei pe o pompă suspendată. Este afișat doar când administrarea este suspendată. Vedeți [Reluarea administrării de insulină](#omnipod-dash-resuming-insulin-delivery).
  - *Nu există un buton **Suspendați**. Pentru a opri administrarea insulinei pentru o vreme, folosiți **Deconectați pompa** din [modul de funcționare](#AapsScreens-loop-status) de pe ecranul principal (apăsați cercul glicemiei): vedeți [Deconectarea pompei](#pumps-cannulas-disconnecting).*

- **Setați ora:** Actualizează pompa la fusul orar al telefonului dumneavoastră, trimițând din nou **profilul** bazal. Este afișat doar când fusul orar al pompei diferă de fusul orar al telefonului dumneavoastră.

- [**Activați pompa**](#omnipod-dash-activate-pod): Amorsează și activează o nouă pompă. Este afișat când nu este activă nicio pompă.

- [**Dezactivați pompa**](#omnipod-dash-deactivate-pod): Dezactivează pompa activă. Este afișat de îndată ce o pompă este asociată cu **AAPS**, inclusiv când o activare s-a oprit la jumătate (de exemplu pentru că pompa a avut o defecțiune în timpul activării). **AAPS** vă cere să confirmați înainte de a dezactiva pompa.

- **Redați semnalul sonor de test:** Face pompa să emită un singur semnal sonor de test.

- [**Istoric pompă**](#omnipod-dash-view-pod-history): Afișează istoricul activității pompei active.

- **Renunțați la pompă:** Elimină din **AAPS** o pompă nefinalizată. Este afișat doar când activarea unei pompe s-a oprit la jumătate. **AAPS** vă cere să confirmați. După eliminare, **AAPS** nu mai poate comunica cu acea pompă: scoateți-o de pe corp.

(omnipod-dash-activate-pod)=

## Activează pompă

1. Deschideți ecranul pompei DASH (**Gestionați** > **Pompă**) și apăsați **Activați pompa**. Se deschide asistentul de activare.

   ![Activate_Pod_2](../images/DASH_images/Activate_Pod/Activate_Pod_2.png)

   Dacă nu ați activat niciodată un **profil** în **AAPS**, asistentul afișează mai întâi pasul **Profil necesar**: selectați profilul de aplicat la activare și continuați.

2. Este afișat pasul **Umplere pompă**. Umpleți o pompă nouă cu suficientă insulină pentru 3 zile, **cel puțin 80 de unități**. Ascultați cele două semnale sonore ale pompei: ele înseamnă că s-a umplut cantitatea minimă de 80 de unități. Goliți complet seringa de umplere, chiar și după ce auziți cele două semnale sonore. Nu scoateți încă capacul acului pompei.

   ***NOTĂ:** Când calculați cantitatea de insulină de care aveți nevoie pentru 3 zile, nu uitați că amorsarea pompei folosește aproximativ 3-10 unități.*

   ![Activate_Pod_3](../images/DASH_images/Activate_Pod/Activate_Pod_3.png)

   ![Activate_Pod_4](../images/DASH_images/Activate_Pod/Activate_Pod_4.jpg)

   Asigurați-vă că pompa nouă și telefonul pe care rulează **AAPS** sunt aproape unul de celălalt și apăsați **Următor**.

3. Dacă folosiți mai multe tipuri de insulină în **AAPS**, este afișat pasul **Selectați insulina**. Acesta afișează insulina **Activ în prezent**. Dacă ați umplut pompa cu o altă insulină, apăsați **Schimbați** și selectați-o. **AAPS** aplică o **schimbare de profil** cu această insulină la finalul activării. Apăsați **Următor**.

   ![Pasul Selectați insulina](../images/v4/Pumps/dash_wizard_select_insulin.png)

4. La pasul **Inițializare pompă**, **AAPS** se asociază cu pompa nouă și o amorsează. Veți auzi un clic urmat de o serie de sunete de ticăit, în timp ce pompa se amorsează singură. Când acest lucru s-a terminat cu succes, apare butonul **Următor**. Apăsați **Următor**.

   ![Activate_Pod_5](../images/DASH_images/Activate_Pod/Activate_Pod_5.jpg)    ![Activate_Pod_6](../images/DASH_images/Activate_Pod/Activate_Pod_6.jpg)

   ***NOTĂ**: Dacă apare un mesaj de eroare precum _Scanare nereușită_ sau _'Could not find an available pod for activation'_ (se poate întâmpla), nu intrați în panică. Apăsați **Reîncercați**. În majoritatea cazurilor, activarea continuă apoi cu succes.*

   ![Activate_Pod_3](../images/DASH_images/Activate_pod_error.png)

   Dacă pompa a avut o defecțiune (de exemplu pentru că s-a depășit timpul de activare), în locul butonului **Reîncercați** este afișat **Dezactivați pompa**. Folosiți-l și începeți din nou cu o pompă nouă.

   Dacă apăsați **Anulați** înainte de finalizarea activării, **AAPS** vă cere să confirmați că doriți să ieșiți. Apăsați **OK** pentru a părăsi asistentul sau **Anulați** pentru a rămâne.

   ![Confirmarea de ieșire](../images/v4/Pumps/dash_wizard_exit_confirm.png)

5. Dacă gestionați rotația locurilor de infuzare în **AAPS** (**Gestionați rotația locului de infuzare al pompei** în setările [Rotație loc](#Aapsscreens-site-rotation)), este afișat pasul **Locul de inserție**. Selectați pe diagrama corpului unde veți plasa pompa și apăsați **Următor**, sau apăsați **Omiteți**.

   ![Pasul Locul de inserție](../images/v4/Pumps/dash_wizard_site_location.png)

6. Apoi pregătiți locul de infuzare pentru pompa nouă. Spălați-vă pe mâini pentru a evita orice risc de infecție. Curățați locul de infuzare cu apă și săpun sau cu un șervețel cu alcool și lăsați pielea să se usuce complet la aer înainte de a continua. Dacă adezivul vă irită pielea, puteți folosi un șervețel sau un spray de protecție a pielii.

   La pasul **Atașare pompă**, scoateți capacul albastru de plastic al acului pompei. Dacă canula sau altceva iese din pompă sau pompa arată neobișnuit, **OPRIȚI-VĂ**: apăsați **Anulați** și începeți din nou cu o pompă nouă. Dacă totul arată **OK**, scoateți hârtia albă de protecție de pe adeziv și lipiți pompa pe locul ales de pe corp.

   Când ați terminat, apăsați **Următor**.

   ![Activate_Pod_8](../images/DASH_images/Activate_Pod/Activate_Pod_8.jpg)

7. Apare o fereastră de confirmare: *Când apăsați OK, canula va fi introdusă.* **Apăsați OK DOAR dacă sunteți gata să introduceți canula!**

   ![Activate_Pod_9](../images/DASH_images/Activate_Pod/Activate_Pod_9.jpg)

8. La pasul **Inserare canulă**, **AAPS** setează programul bazal, iar pompa introduce canula. Acest lucru poate dura ceva timp (maximum 1-2 minute). **Aveți răbdare!**

   ***NOTĂ:** Este recomandat să ciupiți pielea lângă punctul de inserție al canulei înainte de introducerea acesteia. Astfel acul pătrunde mai ușor și scade riscul de ocluzii (blocaje).*

   ![Activate_Pod_10](../images/DASH_images/Activate_Pod/Activate_Pod_10.png)    ![Activate_Pod_11](../images/DASH_images/Activate_Pod/Activate_Pod_11.jpg)

9. Când canula a fost introdusă cu succes, apare butonul **Următor**. Apăsați **Următor**.

   ![Activate_Pod_12](../images/DASH_images/Activate_Pod/Activate_Pod_12.jpg)

10. Este afișat pasul **Pompă activată**. Verificați că canula a fost introdusă corect și schimbați pompa dacă credeți că nu a fost.

    Apăsați **Finalizați**.

    Felicitări! Tocmai ați început o nouă sesiune de pompă.

    ![Activate_Pod_13](../images/DASH_images/Activate_Pod/Activate_Pod_13.jpg)

11. Sunteți din nou pe ecranul pompei DASH. Acesta afișează acum informațiile pompei dumneavoastră active, inclusiv rata bazală curentă, nivelul rezervorului, insulina administrată, erorile și alertele pompei. **Activați pompa** este înlocuit de **Dezactivați pompa**: nu puteți activa o altă pompă fără a dezactiva mai întâi pompa activă.

    ***NOTĂ:** Pentru mai multe detalii despre informațiile afișate, vedeți [Ecranul pompei DASH](#omnipod-dash-tab).*

    ![Activate_Pod_15](../images/DASH_images/Activate_Pod/Activate_Pod_15.jpg)

    ***NOTĂ:** Este recomandat să exportați setările DUPĂ activarea pompei. Exportați setările după fiecare schimbare de pompă și o dată pe lună. Copiați fișierul de setări exportat într-un spațiu de stocare în cloud (de exemplu Google Drive) sau în alt loc din afara telefonului, în caz că pierdeți telefonul (vedeți [**Exportați setările**](../Maintenance/ExportImportSettings.md)).*

Dacă o activare anterioară s-a oprit după amorsarea pompei, apăsarea **Activați pompa** continuă de la pasul **Atașare pompă**.

(omnipod-dash-deactivate-pod)=

## Dezactivare pompă

În condiții normale, o pompă funcționează trei zile (72 de ore), plus o perioadă de grație de 8 ore după avertizarea de expirare a pompei: 80 de ore în total.

Pentru a dezactiva o pompă (fie pentru că a expirat, fie pentru că a avut o defecțiune):

1. Deschideți ecranul pompei DASH (**Gestionați** > **Pompă**) și apăsați **Dezactivați pompa**.

   ![Butonul Dezactivați pompa pe ecranul pompei DASH](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

2. La pasul **Dezactivare pompă**, apăsați **Următor**. O fereastră întreabă *O pompă dezactivată nu poate fi folosită din nou. Dezactivați această pompă acum?* Apăsați **OK** pentru a începe dezactivarea pompei sau **Anulați** pentru a o păstra. Dezactivarea suspendă toată administrarea de insulină și nu poate fi anulată.

   ![Deactivate_Pod_3](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_3.jpg)

   ![Confirmarea înainte de dezactivarea pod-ului](../images/v4/Pumps/dash_deactivate_confirm.png)

3. Pasul **Se dezactivează pompa** este afișat cât timp **AAPS** dezactivează pompa. Pompa emite un semnal sonor care confirmă că dezactivarea a reușit.

   ![Deactivate_Pod_4](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_4.jpg)

   ```{admonition} Older screenshot
   :class: note
   Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, asistentul își arată progresul printr-un rând de puncte în partea de sus, în loc de o bară de progres.
   ```

   Când dezactivarea s-a terminat cu succes, apare butonul **Următor**. Apăsați **Următor**.

   ![Deactivate_Pod_5](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_5.jpg)

   Dacă dezactivarea eșuează, sunt afișate un mesaj de eroare și un buton **Renunțați la pompă**. Vedeți [Eliminarea unei pompe](#omnipod-dash-discard-pod) mai jos înainte de a-l folosi. Puteți apăsa și **Anulați** și încerca din nou **Dezactivați pompa** mai târziu.

4. Este afișat pasul **Pompă dezactivată**. Scoateți pompa de pe corp și apăsați **Finalizați**.

   ![Deactivate_Pod_6](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_6.jpg)

5. Sunteți din nou pe ecranul pompei DASH. Verificați că în câmpul **Stare pompă** apare **Nicio pompă activă** și că butonul **Activați pompa** este afișat din nou.

   ![Ecranul pompei DASH cu mesajul Nicio pompă activă](../images/DASH_images/Enable_Dash/Enable_Dash_4.jpg)

(omnipod-dash-discard-pod)=

### Eliminarea unei pompe

Eliminați o pompă doar când toate încercările de comunicare cu ea eșuează. Dacă **AAPS** mai poate comunica cu pompa, folosiți în schimb **Dezactivați pompa**.

- **AAPS** vă cere să confirmați înainte de a elimina pompa.
- După aceea, **AAPS** nu mai poate comunica cu acea pompă.
- **Administrarea insulinei NU a fost suspendată**, deoarece pompa nu a fost dezactivată corect. **Scoateți pompa de pe corp!**
- Pasul **Pompă eliminată** confirmă că starea pompei a fost eliminată. Apăsați **Finalizați**. Acum puteți activa o pompă nouă.

(omnipod-dash-silencing-pod-alerts)=

## Oprirea alertelor pompei

Această secțiune explică cum să opriți semnalele sonore ale pompei când aceasta se apropie de sfârșitul duratei de funcționare. Momentul în care încep aceste semnale sonore depinde de setările **Alerte** (vedeți [Setări Dash](#omnipod-dash-settings)):

- **Reamintire cu câteva ore înainte de expirare (72 ore):** cu câte ore înainte de expirarea de la 72 de ore începe pompa să emită semnale sonore.
- **Alertă la ore înainte de oprire (80 de ore):** cu câte ore înainte de oprirea de la 80 de ore emite pompa din nou semnale sonore.

Durata maximă de funcționare a unei pompe este de 80 de ore (3 zile și 8 ore). Totuși, producătorul pompei recomandă să nu depășiți 72 de ore (3 zile).

***NOTĂ**: Butonul **Opriți alertele** este afișat pe ecranul pompei DASH doar cât timp pompa are o alertă activă, de exemplu expirarea pompei sau rezervorul aproape gol. Dacă butonul **Opriți alertele** nu este afișat, dar auziți pompa emițând semnale sonore, apăsați **Actualizați**.*

1. Când se atinge ora de reamintire, pompa emite semnale sonore pentru a vă spune că va expira în curând și că trebuie schimbată. Pe ecranul pompei DASH, câmpul **Pompa expiră (1)** afișează ora exactă la care expiră pompa (72 de ore după activare). Textul devine galben cu 4 ore înainte de această oră. După aceasta, **Oprire definitivă pompă** devine galben și afișează timpul rămas până când pompa nu mai administrează insulină. Câmpul **Alerte active ale pompei (2)** afișează **Pompa va expira în curând**, iar butonul **Opriți alertele (3)** este afișat.

   ![ACK_alerts_1](../images/DASH_images/ACK_Alerts/ACK_ALERTS_1.png)

2. Apăsați **Opriți alertele**. **AAPS** trimite pompei comanda de oprire a semnalelor sonore de expirare.

   ![ACK_alerts_2](../images/DASH_images/ACK_Alerts/ACK_ALERTS_2.png)

   ```{admonition} Older screenshot
   :class: note
   Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**, în care acest ecran era fila **DASH**. În **AAPS** 4, butonul **Opriți alertele** se află pe ecranul pompei DASH (**Gestionați** > **Pompă**).
   ```

3. După ce alertele au fost oprite, alerta nu mai este afișată în câmpul **Alerte active ale pompei**, butonul **Opriți alertele** dispare, iar pompa încetează semnalele sonore de expirare.

   ![ACK_alerts_3](../images/DASH_images/ACK_Alerts/ACK_ALERTS_3.png)

   ```{admonition} Older screenshot
   :class: note
   Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**, care afișa o fereastră de confirmare. În **AAPS** 4, confirmați rezultatul pe ecranul pompei DASH: alerta dispare din câmpul **Alerte active ale pompei**.
   ```

   Dacă comanda eșuează, **AAPS** afișează o fereastră de avertizare care începe cu *A eșuat oprirea alertelor*. Apăsați **Actualizați** și încercați din nou.

Alerta de rezervor aproape gol funcționează la fel. Când insulina rămasă în pompă scade la **Număr unități** setat în setările **Alerte**, pompa emite semnale sonore. Câmpul **Rezervor** afișează cantitatea rămasă, câmpul **Alerte active ale pompei** afișează **Nivel rezervor scăzut**, iar butonul **Opriți alertele** este afișat. Apăsați **Opriți alertele** pentru a opri semnalele sonore și planificați următoarea schimbare a pompei.

![Ecranul pompei DASH cu o alertă Nivel rezervor scăzut](../images/v4/Pumps/dash_low_reservoir_alert.png)

(omnipod-dash-view-pod-history)=

## Vedeți istoricul pompei

Această secțiune explică cum să consultați istoricul pompei active și cum să-l filtrați după tipul de acțiune. Istoricul pompei arată comenzile trimise către pompa activă și rezultatele lor, pe durata ei de funcționare de trei zile (72 - 80 de ore).

Este util pentru a verifica bolusurile, TBR-urile și comenzile bazale trimise către pompă. Celelalte categorii ajută la depanare și arată ordinea evenimentelor care au dus la o defecțiune.

**NOTĂ:** **Doar ultima comandă poate fi incertă**. Comenzile noi *nu sunt trimise* până când **ultima comandă „incertă” devine „confirmată” sau „infirmată”**. Pentru a „remedia” o comandă incertă, apăsați **Actualizați** pe ecranul pompei DASH.

1. Deschideți ecranul pompei DASH și apăsați **Istoric pompă**.

   ![Pod_history_2](../images/DASH_images/Pod_History/Pod_history_2.jpg)

   ```{admonition} Older screenshot
   :class: note
   Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, **Istoric pompă** este un buton direct pe ecranul pompei DASH, nu în meniul **Pod Management**.
   ```

2. Se deschide ecranul **Istoric pompă**, cu filtrul **All** selectat. Acesta listează fiecare comandă cu ora și rezultatul ei, cele mai noi primele, grupate pe zile. Folosiți butoanele de filtrare din partea de sus (de exemplu **Bolusuri** sau **Bazale**) pentru a afișa doar un tip de comandă. Apăsați săgeata înapoi pentru a reveni la ecranul pompei DASH.

   ![Butoanele de filtrare din Istoric pompă](../images/DASH_images/Pod_History/Pod_history_3.jpg) ![Lista din Istoric pompă cu TBR-uri, un SMB și o corecție a bazalei](../images/v4/Pumps/dash_pod_history_list.png)

   Pentru bolusuri, cantitatea este urmată de tipul bolusului când acesta nu este un bolus normal, de exemplu *0.05 U (SMB)* sau *0.05 U (Basal correction)*. O corecție bazală este un bolus foarte mic (un puls al pompei, 0,05 U) pe care driverul îl trimite singur; nu l-ați cerut dumneavoastră.

   ```{admonition} Why basal corrections happen
   :class: note
   Pompa administrează insulina bazală în pulsuri de 0,05 U, cronometrate de un ceas intern. De fiecare dată când rata bazală se schimbă (de exemplu când bucla setează o nouă **TBR**), pompa repornește acest ceas, iar pulsul către care număra se pierde. Deoarece bucla schimbă des rata bazală, mai ales noaptea, pompa poate ajunge să administreze mai puțină insulină bazală decât se aștepta.

   **AAPS** compară insulina bazală pe care pompa o raportează ca administrată cu cea care ar fi trebuit administrată. Când deficitul atinge jumătate de puls sau mai mult, driverul administrează un puls suplimentar ca bazală de corecție, astfel încât să primiți totuși insulina bazală cerută de profilul dumneavoastră și de buclă. Nu se trimite nicio corecție cât timp pompa este suspendată sau cât timp rulează o **TBR** zero.
   ```

(omnipod-dash-settings)=

## Setări Dash

Există două moduri de a deschide setările driverului Dash:

- Apăsați pictograma **Setări** (roată dințată) din colțul din dreapta sus al [ecranului pompei DASH](#omnipod-dash-tab).
- Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal și selectați **Configurație** > **Pompă**. Pe cardul **Omnipod Dash**, apăsați **Setări**.

Setările sunt grupate în patru secțiuni extensibile: **Semnale sonore de confirmare**, **Alerte**, **Notificări** și **Setări avansate**. Atingeți o secțiune pentru a o deschide:

![Setările Dash](../images/v4/Pumps/dash_settings.png)

Majoritatea setărilor sunt comutatoare pornit/oprit.

### Semnale sonore de confirmare

![Dash_settings_4](../images/DASH_images/Dash_settings/Dash_settings_4.jpg)

Semnale sonore de confirmare de la pompă pentru administrarea și schimbările de bolus, bazală, SMB și TBR.

**Semnal sonor pentru bolus activat:**    Pompa emite un semnal sonor când se administrează un bolus. Activat implicit.

**Semnal sonor pentru bazală activat:**    Pompa emite un semnal sonor când se setează o nouă rată bazală sau când rata bazală activă este anulată sau schimbată. Dezactivat implicit.

**Semnal sonor pentru SMB activat:**  Pompa emite un semnal sonor când se administrează un SMB. Activat implicit.

**Semnal sonor pentru TBR activat:**  Pompa emite un semnal sonor când se setează sau se anulează o TBR. Dezactivat implicit.

### Alerte

![Dash_settings_5](../images/DASH_images/Dash_settings/Dash_settings_5.jpg)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, aceste setări se află în secțiunea extensibilă **Alerte**.
```

Alerte ale pompei pentru expirarea pompei, oprirea ei și rezervorul aproape gol. Când schimbați aceste setări cât timp o pompă este activă, **AAPS** trimite pompei noile setări de alertă.

***NOTĂ:** O notificare **AAPS** este ÎNTOTDEAUNA afișată pentru orice alertă, după ce **AAPS** a comunicat cu pompa după declanșarea alertei. Închiderea notificării NU oprește alerta pompei. Pentru a opri alerta, deschideți ecranul pompei DASH și apăsați **Opriți alertele**.*

**Memento de expirare activat:**    Când este activat, pompa emite semnale sonore la atingerea orei de reamintire. Activat implicit.

**Reamintire cu câteva ore înainte de expirare (72 ore):** Cu câte ore înainte de expirarea pompei la 72 de ore începe reamintirea (1 până la 24 de ore; implicit 4).

**Alertă de expirare activată:**   Când este activată, pompa emite semnale sonore la atingerea orei alertei și din nou cu 1 oră înainte de oprire. Activat implicit.

**Alertă la ore înainte de oprire (80 de ore):**  Cu câte ore înainte de oprirea pompei la 80 de ore începe alerta (1 până la 8 ore; implicit 8).

**Alertă rezervor aproape gol activată:**    Pompa vă avertizează când insulina rămasă în rezervor scade la valoarea din **Număr unități**. Activat implicit.

**Număr unități:**    Numărul de unități la care se declanșează alerta de rezervor aproape gol (5 până la 50 de unități; implicit 20).

### Notificări

![Dash_settings_6](../images/DASH_images/Dash_settings/Dash_settings_6.jpg)

Alegeți dacă **AAPS** redă un sunet împreună cu notificările sale când nu este sigur dacă o TBR, un SMB sau un bolus a fost administrat și când administrarea este suspendată.

***NOTĂ:** Acestea sunt doar notificări pe telefon; pompa în sine nu emite semnale sonore.*

**Sunet pentru notificări TBR incerte activat:**  Redă un sunet cu notificarea când **AAPS** nu este sigur dacă o TBR a fost setată.

**Sunet pentru notificările SMB incerte activat:**  Redă un sunet cu notificarea când **AAPS** nu este sigur dacă un SMB a fost administrat.

**Sunet activat pentru notificări bolus incert:**    Redă un sunet cu notificarea când **AAPS** nu este sigur dacă un bolus a fost administrat.

**Sunet când notificarea de administrare suspendată este activă:**     Redă un sunet cu notificarea când administrarea insulinei este suspendată.

(omnipod-dash-advanced-settings)=

### Setări avansate

![Secțiunea Setări avansate](../images/v4/Pumps/dash_settings_advanced.png)

**Asociere Bluetooth:**  Asociază pompa cu telefonul prin Bluetooth. Încercați-o doar dacă pompa nu poate menține o conexiune stabilă, de exemplu pe Android 15 (vedeți [Constrângeri/probleme AAPS cunoscute pentru Omnipod DASH](#omnipod-dash-constraints)). Când este activată, telefonul afișează cereri de asociere pe care trebuie să le acceptați. Lăsați-o dezactivată dacă pompa se conectează fără probleme. Nu are efect sub Android 15. Dezactivat implicit.

## Vârsta insulinei și a canulei

[Rândul de stare](#screens-sensor-level-battery) de pe ecranul principal arată vârsta insulinei și a canulei. Cu Omnipod, acestea funcționează puțin diferit față de pompele cu tub: rândul pentru canulă se numește **Pompă plasture**.

**AAPS** înregistrează automat o schimbare de canulă și una de insulină de fiecare dată când activați o pompă. Astfel, vechimea pentru **Pompă plasture** și **Insulină** este pusă la zero după fiecare schimbare de pod. Nu trebuie să le înregistrați singur cu **Amorsare/Umplere**. Acest lucru se întâmplă pentru că pompa introduce canula direct în piele, în locul unde este atașată: Omnipod nu folosește tub.

Vârsta **Baterie pompă** nu este raportată: bateria și rezervorul de insulină sunt integrate în fiecare pompă, iar bateria durează întotdeauna mai mult decât pompa însăși (maximum 80 de ore).

![Panoul de stare extins cu Omnipod DASH: vechimea pentru Pompă plasture și Insulină, fără rândul Baterie pompă](../images/v4/Pumps/dash_status_panel.png)

### Nivel

**Nivelul insulinei**

Nivelul de insulină afișat este cantitatea raportată de pompă. Totuși, pompa raportează nivelul real al rezervorului doar când acesta este sub 50 de unități. Până atunci este afișat *Peste 50 U rămase*. Cantitatea raportată nu este exactă: când pompa raportează „gol”, în majoritatea cazurilor rezervorul mai conține câteva unități de insulină.

Ecranul pompei DASH afișează nivelul astfel:

  * **Peste 50 U rămase** - Pompa raportează mai mult de 50 de unități în rezervor.
  * **Sub 50 de unități** - Cantitatea exactă de insulină rămasă în rezervor, așa cum o raportează pompa.

Notă suplimentară:
  * **SMS** - Returnează valoarea sau 50+U când sunt peste 50 de unități, în răspunsurile SMS.
  * **Nightscout** - Încarcă 50 de unități cu eticheta *50+ U* când sunt peste 50 de unități: Nightscout afișează *50+ U*. Aplicațiile care citesc doar numărul afișează 50.

(omnipod-dash-troubleshooting)=

## Depanare

Prezenta secțiune se referă la problemele comune cunoscute și la soluțiile pentru utilizarea Omnipod DASH împreună cu AAPS. Există, de asemenea, secțiunea [Depanare generală](../GettingHelp/GeneralTroubleshooting.md) în documentație care ar trebui să fie reluată deoarece acoperă subiecte relevante și pentru unele probleme specifice pompei Omnipod.

---

(omnipod-dash-bluetooth-related-issues)=

## Probleme legate de Bluetooth

Pentru probleme cunoscute cu conexiunile Bluetooth, întreruperile pompei, activarea și problemele de conexiune [Depanarea Bluetooth](../GettingHelp/BluetoothTroubleshooting.md)

---

(omnipod-dash-delivery-suspended)=

### Administrarea insulinei suspendată

  - Ecranul pompei DASH nu are un buton **Suspendați**. Pentru a opri administrarea insulinei pentru o vreme, apăsați cercul glicemiei de pe ecranul principal pentru a deschide [modul de funcționare](#AapsScreens-loop-status) și selectați **Deconectați pompa** cu durata de care aveți nevoie. **AAPS** setează pe pod o **TBR** de zero și păstrează corectă valoarea **IOB**. Consultați [Deconectarea pompei](#pumps-cannulas-disconnecting).
  - În timpul **Comutării de profil**, DASH trebuie să suspende administrarea înainte de a seta noul **profil** bazal. Dacă comunicarea nu reușește între cele două comenzi, atunci administrarea poate rămâne suspendată. Când se întâmplă acest lucru:
     - Nu va fi nicio administrare a insulinei, nici bazală, SMB, bolusare manuală șamd.
     - Este posibil să existe notificări că una dintre comenzi este neconfirmată: acest lucru depinde de când a avut loc eșecul.
     - **AAPS** va încerca să seteze noul profil bazal la fiecare 15 minute.
     - **AAPS** va afișa o notificare care va informa că administrarea este suspendată la fiecare 15 minute, dacă administrarea este încă suspendată (reluarea administrării a eșuat).
     - Butonul [**Reluați administrarea**](#omnipod-dash-resuming-insulin-delivery) este afișat pe ecranul pompei DASH dacă doriți să reluați administrarea manual.
     - Dacă **AAPS** nu reia singur administrarea (acest lucru se întâmplă dacă pompa nu este accesibilă, sunetul este dezactivat, șamd), pompa va începe să emită semnale sonore de 4 ori pe minut timp de 3 minute; se repetă la fiecare 15 minute, dacă administrarea este încă suspendată timp de peste 20 de minute.
  - Pentru comenzile neconfirmate, apăsați **Actualizați** pe ecranul pompei DASH pentru a le confirma sau infirma.

*****NOTĂ:** Când auziți semnale sonore de la pompă, nu presupuneți că administrarea va continua fără a verifica telefonul, administrarea poate rămâne suspendată, ***așa că trebuie să verificați!******

(omnipod-dash-resuming-insulin-delivery)=

#### Reluarea administrării de insulină

Când administrarea insulinei este suspendată, trebuie să spuneți pompei să reia administrarea insulinei. După ce comanda a fost procesată cu succes, pompa administrează din nou insulină, folosind rata bazală pentru ora curentă din **profilul** bazal activ. Pompa acceptă din nou comenzi pentru bolus, **TBR** și **SMB**.

1. Deschideți ecranul pompei DASH și verificați că în câmpul **Stare pompă** apare **Suspendat**. Apăsați **Reluați administrarea** pentru a spune pompei să reia administrarea normală a insulinei.

   ![Resume_1](../images/DASH_images/Resume/Resume_1.jpg)

2. Când comanda a reușit, câmpul **Stare pompă** afișează **Rulează**, iar butonul **Reluați administrarea** dispare.

   Dacă comanda eșuează, **AAPS** afișează o fereastră de avertizare care începe cu *Nu s-a reușit reluarea administrării*. Apăsați **Actualizați** și încercați din nou.

   ![Avertizarea Nu s-a reușit reluarea administrării](../images/v4/Pumps/dash_resume_failed.png)

---
(omnipod-dash-pod-failures)=

### Eșecuri pompă

- Pompele se defectează uneori din diferite motive, inclusiv din cauza unor probleme de hardware ale pompei însăși.
- Este recomandat să nu deschideți tichete de suport sau cereri de înlocuire la Insulet, deoarece AAPS nu este o metodă de utilizare aprobată pentru pompe.
- O listă a codurilor de defecțiuni poate fi [**găsită aici**](https://github.com/openaps/openomni/wiki/Fault-event-codes) pentru a ajuta la determinarea cauzei.

Când o pompă are o defecțiune, nu mai administrează insulină și emite semnale sonore continue. **AAPS** afișează pe ecranul principal o notificare cu codul și numele defecțiunii și cu codul *Ref:*, de exemplu *Defecțiune pompă: 020 ALARM_OCCLUDED*. Apăsați **Renunțați** pentru a închide notificarea. Acest lucru nu oprește semnalele sonore ale pompei.

![O notificare de defecțiune a pompei](../images/v4/Pumps/dash_pod_fault_notification.png)

Pe ecranul pompei DASH, câmpul **Stare pompă** afișează **ALARM**, câmpul **Erori** afișează defecțiunea pompei, iar câmpul **Notificare telecomandă** o explică, de exemplu *Ocluzie detectată. Administrarea insulinei a fost oprită. Schimbați acum pompa. Verificați-vă glicemia*.

![Ecranul pompei DASH după o defecțiune a pompei](../images/v4/Pumps/dash_pump_screen_pod_fault.png)

O pompă cu defecțiune nu poate fi folosită din nou. Verificați-vă glicemia, apoi [dezactivați pompa](#omnipod-dash-deactivate-pod) și activați una nouă.

---
### Prevenirea erorii 49 de pompă

Acest eșec este legat de o stare incorectă a pompei pentru o comandă sau o eroare în timpul unei comenzi de administrare a insulinei. Asta se întâmplă atunci când driverul și pompa sunt în dezacord cu starea de fapt. Pompa (datorită unei măsuri de siguranță integrate) reacționează apoi cu un cod de eroare nevalorificabil 49 (0x31) care se termină cu ceea ce se știe ca un "sunet țipător": sunetul lung și iritant care poate fi oprit doar prin perforarea unei găuri la locul potrivit în spatele pompei. Originea exactă a "defecțiunii 49 a pompei" este adesea greu de identificat. Acest lucru se poate întâmpla, de exemplu, după blocări ale aplicației, când rulați o versiune de dezvoltare sau după o reinstalare.

---

### Alerte de pompă indisponibilă

Atunci când nu poate fi stabilită nicio comunicare cu pompa pentru o perioadă preconfigurată de timp o alertă de tip „Pompă indisponibilă” va fi emisă. Alertele de pompă inaccesibilă se pot configura apăsând pictograma **Setări** (roată dințată) din dreapta sus a ecranului principal, apoi selectând **Alerte locale** ➜ **Prag pompă inaccesibilă**. Valoarea recomandată este alertarea după **120** minute.

---
(omnipod-dash-export-import)=
### Exportul și importul setărilor

Exportul setărilor **AAPS** vă permite să restaurați toate setările și Obiectivele, de exemplu după reinstalarea **AAPS** sau pe un telefon nou. **Exportați setările imediat după fiecare activare a unei pompe** și copiați fișierul într-un loc sigur, în afara telefonului (de exemplu Google Drive), astfel încât să se poată restaura și pompa activă. Vedeți [Crearea și restaurarea copiilor de rezervă](#ExportImportSettings-Settings-Export).

```{admonition} Importing settings can end your active Pod
:class: warning
Pe telefonul care folosește deja pompa, lăsați **Înlocuiți și setările pompei** nebifat: sesiunea pompei este păstrată și se importă doar celelalte setări. Bifați-l doar pe un telefon nou, cu un fișier exportat în timpul pompei pe care o purtați acum. Vedeți [Pompe fără tub](#ExportImportSettings-tubeless-pumps).
```

Dacă setările importate conțin o pompă care nu mai este activă, vedeți secțiunea următoare.

---
### Importă setările care conțin starea pompei de la o pompă inactivă

Atunci când se importă setări care conțin date pentru o pompă care nu mai este activă, AAPS va încerca să se conecteze cu ea, ceea ce în mod evident va eșua. Nu puteți activa o pompă nouă în această situație.

Pentru a elimina vechea sesiune de pompă:
1. Pe ecranul pompei DASH, apăsați **Dezactivați pompa**. Dezactivarea va eșua, cel mai probabil.
2. Când eșuează, apăsați **Renunțați la pompă** și confirmați (vedeți [Eliminarea unei pompe](#omnipod-dash-discard-pod)).
3. După ce pompa veche este scoasă, puteți activa o pompă nouă.

### Eroare generică: java.lang.IllegalStateException: Se încearcă setarea unei adrese Bluetooth la ***, dar este deja setată la ***.

Dacă primiți această eroare atunci când încercați să inițializați o pompă nouă **AAPS** eșuează deoarece încă mai are setările pentru o pompă veche stocate în configurație.

![omnipod_address_in_use](../images/DASH_images/Errors/omnipod_address_in_use.png)

Acest lucru se poate întâmpla dacă restaurați dintr-o copie de rezervă sau dacă dezactivarea pompei eșuează.

Pentru a rezolva, apăsați **Anulați** pentru a părăsi activarea. Pe ecranul pompei DASH, apăsați **Renunțați la pompă**, dacă este afișat. Altfel apăsați **Dezactivați pompa** și, când dezactivarea eșuează, apăsați **Renunțați la pompă** (vedeți [Eliminarea unei pompe](#omnipod-dash-discard-pod)).

Acum ar trebui să puteți activa o pompă nouă.

---
### Reinstalarea AAPS

La dezinstalarea **AAPS** veți pierde toate setările, obiectivele și sesiunea de pompă curentă. **Pentru a le restaura asigurați-vă că aveți disponibil un fișier de setări exportate recent!**

Când folosiți o pompă activă, folosiți un export făcut în timpul sesiunii curente a pompei (vedeți [Exportul și importul setărilor](#omnipod-dash-export-import)).

1. Exportați setările și păstrați o copie într-un loc sigur (de exemplu Google Drive).
2. Dezinstalați **AAPS** și reporniți telefonul.
3. Instalați noua versiune de **AAPS**.
4. Importați-vă setările.
5. Verificați toate preferințele (opțional importați din nou setările).
6. Activați un nouă pompă.
7. Când s-a terminat: Exportați setările curente.

---
### Actualizarea AAPS la o versiune mai nouă

În cele mai multe cazuri nu este necesară dezinstalarea. Puteți instala "în loc" prin pornirea instalării pentru noua versiune. Acest lucru este posibil chiar și atunci când există o sesiune activă de pompă.

1. Exportați setările.
2. Instalați noua versiune **AAPS**.
3. Verificați că instalarea a reușit
4. Repornește pompa sau activează o pompă nouă.
5. Când s-a terminat: Exportați setările curente.

---
### Alerte driver Omnipod

Driverul Omnipod Dash prezintă o varietate de alerte unice pe **ecranul principal**; majoritatea sunt informative și pot fi închise, iar unele cer o acțiune din partea dumneavoastră pentru a rezolva cauza alertei declanșate.

Un rezumat al principalelor alerte pe care este posibil să le întâlniți este prezentat mai jos:

- *Defecțiune pompă: XXX NUME*, urmat de *Ref: ...*: pompa a avut o defecțiune și nu mai administrează insulină. Schimbați pompa. Vedeți [Defecțiunile pompei](#omnipod-dash-pod-failures).
- *Nicio pompă activă*: nu a fost găsită nicio sesiune de pompă. Această notificare revine până când activați o pompă nouă. După activarea unei pompe, dispare automat.
- *Administrarea insulinei este suspendată*: pompa a suspendat administrarea insulinei. Vedeți [Reluarea administrării de insulină](#omnipod-dash-resuming-insulin-delivery).
- *Setarea profilului bazal ar putea să fi eșuat. Administrarea insulinei poate fi suspendată! Vă rugăm să actualizați manual starea pompei pe ecranul pompei și să reluați administrarea dacă este necesar.* Setarea **profilului** bazal pe pompă poate să fi eșuat. Apăsați **Actualizați** pe ecranul pompei DASH și apăsați **Reluați administrarea** dacă apare.
- *Nu s-a putut verifica dacă SMB (X U) a reușit. Actualizați starea pompei pentru a confirma sau a infirma această comandă.* **AAPS** nu a putut confirma că **SMB** a fost administrat. Apăsați **Actualizați** pe ecranul pompei DASH și verificați câmpul **Ultimul bolus**.
- *Starea administrării bolusului este incertă. Reîmprospătați starea pompei pentru a confirma sau a infirma.* Același lucru pentru un bolus normal: apăsați **Actualizați** pe ecranul pompei DASH.
- *Fusul orar al pompei este diferit de fusul orar de pe telefon. Rata bazală este incorectă. Comutați profilul pentru a remedia* Vedeți nota despre ora de vară/iarnă și fusul orar în [Constrângeri/probleme AAPS cunoscute pentru Omnipod DASH](#omnipod-dash-constraints).

(omnipod-dash-where-to-get-help-for-dash)=

## Unde să obțineți ajutor

Toată activitatea de dezvoltare pentru DASH este făcută de comunitate pe o bază **voluntară**; vă rugăm să rețineți acest lucru și să utilizați următoarele instrucțiuni înainte de a solicita asistență:

-  **Nivelul 0:** Citiți secțiunea relevantă a acestei documentații pentru a vă asigura că înțelegeți cum ar trebui să meargă funcționalitatea cu care aveți dificultăți.
-  **Nivelul 1:** Dacă încă întâmpinați probleme pe care nu le puteți rezolva prin intermediul acestui document, apoi vă rugăm să mergeți la canalul *#AAPS* pe **Discord** folosind [acest link de invitație](https://discord.gg/4fQUWHZ4Mw). Există, de asemenea, numeroase grupuri de Facebook și alte grupuri pe care le puteți întreba de asemenea (vedeți [**Obținerea Ajutorului**](../GettingHelp/WhereCanIGetHelp.md))
-  **Nivelul 2:** Căutați problemele existente pentru a vedea dacă problema a fost deja raportată la [Issues](https://github.com/nightscout/AndroidAPS/issues). Dacă există, vă rugăm să confirmați/comentați/adăugați informații despre problema dumneavoastră. Dacă nu, vă rugăm să creați o nouă problemă [](https://github.com/nightscout/AndroidAPS/issues) și să atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).
-  **Fiți răbdători - majoritatea membrilor comunității noastre sunt voluntari bine-voitori, și rezolvarea problemelor necesită adesea timp și răbdare atât din partea utilizatorilor cât și din partea dezvoltatorilor.**

Atunci când solicitați ajutor veniți pregătit cu următoarele informații pentru a-i ajuta pe cei din comunitate cu întrebările și problemele dumneavoastră specifice:
- Marca și modelul telefonului Android
- Versiunea Android OS (de exemplu 15 sau 16)
  - Ați actualizat recent versiunea Android OS?
- Versiunea **AAPS** pe care o utilizați
- Descriere simplă în limba engleză a problemei cu care vă confruntați luând în considerare câteva dintre următoarele lucruri
   - A funcționat până acum?
   - Când a funcționat sau nu a funcționat?
   - Ați făcut vreo modificare în configurație sau în setările de profil?
   - Ați asociat un nou dispozitiv Bluetooth?
   - Ați actualizat sau instalat o aplicație nouă?
   - Cât de mult a funcționat înainte să înceteze să funcționeze?
