# Accu-Chek Combo

**Acesta aplicație face parte dintr-o soluție DIY (do-it-yourself/ o aplicație pe care o construiești singur) și nu este un produs finit; ea solicita implicarea utilizatorului: să citească, să învețe și să înțeleagă sistemul, de la construcție pana la modul de utilizare. Nu este un facut pentru a vă gestiona tratamentul diabetul in totalitate, dar vă permite să vă îmbunătățiți calitatea vieții alaturi de diabet, dacă sunteți dispus să acordați timpul necesar. Acordați-vă timp pentru a învăța sa-l intelegeti si folosi. You alone are responsible for what you do with it.**

```{admonition} Accu-Chek Combo is being phased out
:class: note

Roche se retrage de pe piața pompelor de insulină, pentru a-și reorienta portofoliul de diabet către CGM-ul Accu-Chek SmartGuide. Compania a anunțat încetarea vânzărilor pompelor Accu-Chek Combo și Accu-Chek Insight; micropompa Accu-Chek Solo, rămasă în ofertă, este și ea retrasă treptat (ultimele livrări în Germania, la sfârșitul anului 2025). Schimbarea se aplică pe regiuni, începând cu Germania; se așteaptă ca și alte piețe europene să urmeze. Dacă folosiți această pompă, planificați din timp trecerea la o pompă acceptată.
```

```{contents} Table of contents
:depth: 1
:local: true
```

## Capacități pompă cu AAPS

* Comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
* Gestionare automată a orei de vară (DST) și a fusului orar.

## Cerințe hardware și software

* O pompă de insulină Accu-Chek Combo (orice versiune de firmware, funcționează toate).
* Un dispozitiv Smartpix sau Realtyme împreună cu Softul de Configurare 360 pentru a configura pompa. (Roche trimite clienților lor la cerere și gratuit dispozitivele Smartpix împreuna cu softul de configurare)
* Un telefon compatibil cu Android 12 sau mai nou. Vedeți [notele de lansare](#maintenance-android-version-aaps-version) pentru detalii.
* Aplicația **AAPS** instalată pe telefon.

Unele telefoane pot funcționa mai bine decât altele, în funcție de calitatea conexiunii prin Bluetooth și dacă au sau nu o logică suplimentară foarte agresivă de economisire a energiei. O listă de telefoane poate fi găsită în documentul [Telefoane AAPS](#Phones-list-of-tested-phones). Atenție la faptul că aceasta nu este o listă completă și reflectă doar experiența avută de utilizator în folosire. Vă încurajăm să scrieți și experiența pe care o aveți dumneavoastră, cu scopul de a ajuta și alte persoane în luarea unei decizii (toate aceste proiecte sunt despre a vă aduce propria contribuție la binele comunității).

(combov2-before-you-begin)=
## Înainte să începeți

**SIGURANȚA MAI ÎNTÂI** - nu încercați acest proces într-un mediu în care nu vă puteți recupera după o eroare. Țineți la îndemână dispozitivul Smartpix / Realtyme, împreună cu programul de configurare 360. Planificați pentru a petrece aproximativ o oră pentru a configura totul și pentru a verifica dacă totul funcționează corect.

Fiți conștienți de următoarele limitări:

* Bolusul extins și bolusul multiplu nu sunt acceptate în prezent (puteți utiliza [Carbohidrați extinși](../DailyLifeWithAaps/ExtendedCarbs.md)).
* Doar un singur profil bazal (primul) este acceptat.
* Cea mai mică rată bazală din **Profil** este 0,05 U/h. **AAPS** refuză un **Profil** cu o rată mai mică. Combo rotunjește ratele bazale la pașii proprii (0,01 U/h sub 1 U/h, 0,05 U/h până la 10 U/h, 0,1 U/h peste). **AAPS** folosește ratele pe care pompa le administrează în realitate.
* Ratele bazale temporare sunt limitate la 500% din rata bazală curentă. **AAPS** ține cont de această limită.
* Bucla este dezactivată dacă profilul actual activ al pompei nu este profilul cu numărul 1. Acest lucru continuă până când profilul nr. 1 este făcut profil activ; după aceea, la următoarea conectare a AAPS (fie singur, după un timp, fie pentru că apăsați **Actualizați** pe ecranul pompei Accu-Chek Combo), va observa că profilul nr. 1 este cel curent și va activa din nou bucla.
* Dacă bucla solicită ca o RBT care rulează să fie anulată, Combo va seta o RBT de 90% sau 110% timp de 15 minute. Acest lucru se datorează faptului că anularea unui RBT provoacă o alertă în pompă care provoacă o mulțime de vibrații, iar aceste vibrații nu pot fi dezactivate.
* Stabilitatea conexiunii Bluetooth variază în funcție de telefon, ceea ce cauzează apariția alertei „Pompă indisponibilă” și nu se mai realizează nici o altă conexiune între telefon și pompă. Dacă apare această eroare, asigurați-vă că Bluetooth este activat, apăsați **Actualizați** pe ecranul pompei (**Gestionați** > **Pompă**) pentru a vedea dacă a fost cauzată de o problemă trecătoare, iar dacă tot nu se stabilește nicio conexiune, reporniți telefonul, ceea ce de obicei rezolvă problema.
* Există și o altă problemă, în care repornirea nu ajută, ci trebuie apăsat un buton de pe pompă (ceea ce resetează stiva Bluetooth a pompei), înainte ca pompa să accepte din nou conexiuni de la telefon.
* Setarea unei RBT în pompă ar trebui evitată, deoarece doar bucla ar trebuie să ia astfel de decizii și să facă astfel de acțiuni - ar trebui să fie singura care controlează RBT-urile. Detectarea unei RBT noi în pompă durează până la 20 de minute și efectul RBT-ului va fi luat în calcul doar începând cu momentul detecției, astfel că în cazul cel mai rău pot exista 20 de minute a unei RBT a cărei valoare să nu se reflecte în IOB.

Driverul este scris în prezent pentru a suporta următoarele limbi de pe Combo. (Acest lucru nu are legătură cu limba din AAPS - este limba afișată în LCD al pompei Combo însăși.)

* Engleză
* Spaniolă
* Franceză
* Italiană
* Rusă
* Turcă
* Poloneză
* Cehă
* Maghiară
* Slovacă
* Română
* Croată
* Olandeză
* Greacă
* Finlandeză
* Norvegiană
* Portugheză
* Suedeză
* Daneză
* Germană
* Slovenă
* Lituaniană

**Important**: Dacă pompa este setată într-o limbă care nu face parte din această listă, vă rugăm să contactați dezvoltatorii și să setați limba pompei într-una din listă. În caz contrar, driverul nu va funcționa corect.

## Configurare telefon

Este foarte important să vă asigurați că optimizările bateriei sunt oprite. AAPS deja detectează automat când este supus acestor optimizări și solicită ca acestea să fie dezactivate. Dar, pe telefoanele Android moderne, Bluetooth _în sine_ este o aplicație (o aplicație de sistem). Și, de obicei, "Aplicația Bluetooth" rulează _cu optimizările bateriei în mod implicit_. Ca rezultat, Bluetooth poate refuza să răspundă atunci când telefonul are ca scop să economisească energie deoarece oprește aplicația Bluetooth. Aceasta înseamnă că în setările aplicației de sistem Bluetooth, optimizările bateriei trebuie de asemenea dezactivate. Din păcate, cum se poate găsi aplicația de sistem Bluetooth diferă între telefoane. În modul implicit Android, accesați Setări -> Aplicații -> Vedeți toate aplicațiile N (N = numărul de aplicații de pe telefon). Apoi, deschideți meniul în colțul din dreapta sus, apăsați pe "Afișați sistem" sau "Afișați aplicațiile de sistem" sau "Toate aplicațiile". Acum, în noua listă extinsă de aplicații, căutați o aplicație "Bluetooth". Selectați, și pe informațiile sale despre aplicație, apăsați pe "Baterie". Acolo, dezactivați optimizările bateriei (uneori numite "utilizarea bateriei").

## Configurare Combo

* Configurați pompa folosind programul de configurare Accu-Chek 360. Dacă nu aveți acest software, contactați linia telefonică de suport Accu-Chek. De obicei, aceștia vor trimite către utilizatorii înregistrați un CD conținând software-ul "360° Pump Configuration Software" și un dispozitiv de conectare USB-infraroșu SmartPix (de asemenea, se poate folosi și dispozitivul Realtyme).

  - **Setări recomandate** (marcat cu verde în poze):

     * Setați/lăsați configurația de meniu ca "Standard", aceasta va afișa doar meniurile/acțiunile suportate pe pompă și le va ascunde pe cele care nu sunt acceptate (bolus extins/multival, rate bazale multiple), ceea ce determină restricționarea funcționalității buclei pentru că nu este posibil să rulați bucla într-o manieră sigură când este folosită.
     * Verificați că _Quick Info Text_ este denumit exact "QUICK INFO" (fără ghilimele; se găsește la _Opțiuni pompă de insulină_).
     * Setați RBT _Ajustare maximă_ la 500%
     * Dezactivați _Semnalizați terminarea Ratei Bazale Temporare_
     * Setați RBT _Incrementarea duratei_ la 15 minute
     * Activați Bluetooth-ul

  - **Setări recomandate** (marcat cu albastru în poze)

     * Stabiliți alarma de cartuș pe terminate așa cum considerați necesar
     * Configurați un bolus maxim potrivit indicațiilor dumneavoastră terapeutice pentru a vă proteja de o eventuală eroare posibilă în software
     * În mod similar, configurați o durată maximă a RBT ca un mijloc de protecție. Permiteți cel puțin 3 ore, deoarece opțiunea de a deconecta pompa timp de 3 ore stabilește un 0% pentru 3 ore.
     * Activați blocarea tastelor de pe pompă pentru a preveni bolusarea din pompă, mai ales când pompa a fost utilizată înainte și bolusarea rapidă era un obicei.
     * Stabiliți un interval minim de 5.5, respectiv 5 pentru timpul după care ecranul să se stingă automat sau meniurile să se stingă automat. Aceasta permite AAPS să își revină mult mai rapid din situații de eroare și reduce numărul de vibrații ce pot apărea în cazul unor astfel de erori

  ![Captură de ecran al meniului setărilor de utilizator](../images/combo/combo-menu-settings.png)

  ![Captură de ecran a setărilor RBT](../images/combo/combo-tbr-settings.png)

  ![Captură de ecran al setărilor de bolus](../images/combo/combo-bolus-settings.png)

  ![Captură de ecran al setărilor cartușului de insulină](../images/combo/combo-insulin-settings.png)

## Activarea driverului și asocierea cu Combo

* Deschideți **meniul** (☰) din colțul din stânga sus, mergeți la [**Configurație** > **Pompă**](../SettingUpAaps/ConfigBuilder.md) și selectați **Accu-Chek Combo**.

  ![Configurație > Pompă cu modulul Accu-Chek Combo](../images/v4/Configuration/configuration_pump_list_1.png)

  După ce este selectat, cardul **Accu-Chek Combo** arată două butoane, **Setări** și **Deschideți modulul**:

  ![Modulul Accu-Chek Combo selectat în Configurație > Pompă](../images/v4/Pumps/accu_chek_combo_enabled.png)

  **Setări** deschide setările driverului Accu-Chek Combo (vedeți [Setări](#combov2-preferences) mai jos):

  ![Setările driverului Accu-Chek Combo](../images/v4/Pumps/accu_chek_combo_settings.png)

  **Deschideți modulul** (sau **Gestionați** > **Pompă**) deschide ecranul pompei Accu-Chek Combo. Înainte de asocierea unei pompe, afișează **Nu este asociat cu pompa**:

  ![Ecranul pompei Accu-Chek Combo înainte de asociere](../images/v4/Pumps/accu_chek_combo_pump_screen.png)

* Pe ecranul pompei, atingeți **Asociere**. Se deschide ecranul **Asociați pompa**. Urmați pașii afișați pe ecran, apoi atingeți **Începeți asocierea**. Când Android cere permisiunea de a face telefonul vizibil pentru alte dispozitive Bluetooth, atingeți **Permiteți**. La un moment dat, Combo afișează pe ecran un PIN de asociere de 10 cifre, iar **AAPS** îl solicită. Introduceți acel PIN în câmpul **PIN de 10 cifre**.

  ![Ecranul Asociați pompa cu butonul Începeți asocierea](../images/combo/combov2-pairing-screen-1.png)

  ![Android cere permisiunea de a face telefonul vizibil pentru alte dispozitive Bluetooth](../images/combo/combov2-pairing-bt-visible-prompt.png)

  ![Asocierea Combo în curs, se caută pompa](../images/combo/combov2-pairing-screen-2.png)

  Următoarele imagini provin dintr-o versiune mai veche a **AAPS**. Pașii și textele sunt aceleași, dar ecranele arată puțin diferit.

  ![Captură de ecran a interfeței de asociere Combo 3](../images/combo/combov2-pairing-screen-3.png)

  ![Captură de ecran a interfeței de asociere Combo 4](../images/combo/combov2-pairing-screen-4.png)

  ![Captură de ecran a interfeței de asociere Combo 4](../images/combo/combov2-pairing-screen-5.png)

* Dacă PIN-ul este introdus greșit, **AAPS** afișează **Codul PIN nu a funcționat. Verificați dacă nu există o greșeală de tastare. Dacă problema persistă, anulați și reîncercați asocierea.**

  ![Captură de ecran a interfeței de asociere Combo 3](../images/combo/combov2-pairing-screen-incorrect-pin.png)

* Când este afișat **Asociat cu succes cu Combo**, apăsați **OK**. Reveniți la ecranul pompei, care arată acum starea pompei (vedeți [Conținutul ecranului pompei Accu-Chek Combo](#combov2-tab-contents) mai jos). Butonul **Asociere** este înlocuit cu **Dezasociați**.

* Pentru a verifica configurarea (cu pompa **deconectată** de la orice canulă pentru a fi în siguranță!) utilizați AAPS pentru a seta o RBT de 500% pentru 15 minute și administrați un bolus. Pompa ar trebui să aibă acum un RBT activă și să afișeze bolusul în istoric. AAPS ar trebui, de asemenea, să afișeze RBT activă și bolusul administrat.

* Pe Combo, este recomandat să activați blocarea tastelor pentru a preveni bolusul de la pompă, în special când pompa a fost utilizată înainte și utilizarea funcției de "bolus rapid" era un obicei.

## Note despre asociere

Accu-Chek Combo a fost dezvoltată înainte ca Bluetooth 4.0 să fie lansat și la doar un an de la lansarea primei versiuni de Android. Acesta este motivul pentru care modul ei de asociere cu alte dispozitive nu este 100 % compatibil cu modul în care se face astăzi în Android. Pentru a depăși pe deplin această situație, AAPS ar avea nevoie de permisiuni la nivelul sistemului, care sunt disponibile doar pentru aplicațiile de sistem. Acestea sunt instalate de către producătorii de telefoane pe telefon - utilizatorii nu pot instala aplicațiile de sistem.

Consecința este că asocierea nu va fi niciodată 100% fără probleme. În special, în timpul asocierii, dialogul Android cu privire la PIN Bluetooth poate apărea pe scurt și poate dispărea automat. Dar câteodată rămâne pe ecran și cere un cod PIN de 4 cifre. (Aceasta nu trebuie confundată cu codul PIN de asociere Combo de 10 cifre) Nu introduceți nimic, doar apăsați pe butonul de anulare. Dacă asocierea nu continuă, urmați instrucțiunile de pe ecran pentru a reîncerca încercarea de asociere.

(combov2-tab-contents)=
## Conținutul ecranului pompei Accu-Chek Combo

Pentru a deschide ecranul pompei, mergeți la **Gestionați** > **Pompă**. După ce o pompă este asociată, afișează următoarele informații (elementele sunt listate de sus în jos):

![Captură de ecran a ecranului pompei Accu-Chek Combo cu pompa asociată (versiune AAPS mai veche)](../images/combo/combov2-tab-with-pairing.png)

1. **Stare driver**: Driverul poate fi într-una din următoarele stări:
   - **Deconectat**: nu există conexiune Bluetooth; driverul este în această stare cea mai mare parte a timpului și se conectează la pompă numai când este nevoie - astfel se economisește energie
   - **Se conectează**
   - **Se verifică pompa**: pompa este conectată, dar driverul efectuează în acest moment verificări de siguranță, pentru a se asigura că totul este în regulă și la zi
   - **Pregătit**: driverul este pregătit să accepte comenzi de la AAPS
   - **Suspendat**: pompa este suspendată (afișată ca „stopped” pe Combo)
   - O descriere a comenzii care se execută, de exemplu **Se setează profilul bazalei** sau **Se actualizează starea pompei**
   - **Eroare**: a apărut o eroare; conexiunea a fost întreruptă, orice comandă în derulare a fost oprită
2. **Ultima conexiune**: cu câte minute în urmă s-a conectat driverul cu succes la Combo; dacă depășește 30 de minute, acest element este afișat cu roșu
3. **Baterie**: nivelul bateriei; Combo indică numai **Plin**, **Scăzut** sau **Gol** și nu oferă nimic mai exact (cum ar fi un procent), așa că aici sunt afișate numai aceste trei niveluri
4. **Rezervor**: Câte UI se află acum în rezervorul pompei Combo
5. **Ultimul bolus**: cu câte minute în urmă a fost administrat ultimul bolus; dacă încă nu a fost administrat niciunul de la pornirea AAPS, nu este afișat
6. **Bazală temporară**: detalii despre bazala temporară activă în prezent; dacă nu este activă niciuna, nu este afișat
7. **Rată bazală normală**: Rata bazală de bază activă acum („de bază” înseamnă rata bazală fără nicio TBR activă care să influențeze factorul ratei bazale)
8. **Număr de serie**: numărul de serie al pompei Combo, așa cum îl indică pompa (corespunde numărului de serie de pe spatele pompei Combo)
9. **Adresa Bluetooth**: Adresa Bluetooth de 6 octeți a pompei Combo, afișată în formatul `XX:XX:XX:XX:XX:XX`

Cât timp driverul face ceva (de exemplu, setează un profil bazal), o casetă de sub listă descrie activitatea curentă, cu o bară de progres subțire care arată progresul.

Combo poate fi operat prin Bluetooth în modul _terminal de la distanță_ sau în modul de _comandă _. Modul terminal de la distanță corespunde „modului de control de la distanță” de pe glucometrul Combo, care imită ecranul LCD și cele patru butoane ale pompei. Unele comenzi trebuie să fie efectuate în acest mod de către driver, deoarece nu au niciun fel de omolog în modul de comandă. Acest din urmă mod este mult mai rapid, dar, după cum s-a afirmat, limitat ca domeniu de aplicare. Când modul terminal la distanță este activ, ecranul curent al terminalului la distanță este afișat în câmpul aflat chiar deasupra desenului Combo. Când driverul schimbă în modul de comandă totuși, acel câmp este lăsat necompletat.

(Nu puteți influența acest lucru; driverul decide singur ce mod să folosească. Este doar o notă, ca să știți de ce uneori puteți vedea cadre Combo în acel câmp.)

În partea de jos există aceste butoane:

- **Actualizați**: declanșează imediat o actualizare a stării pompei. Este folosit și pentru a anunța AAPS că o eroare descoperită anterior a fost remediată și că AAPS poate verifica din nou dacă totul este în regulă (mai multe despre aceasta mai jos, în [secțiunea despre alerte](#combov2-alerts)). Îl puteți atinge numai când driverul este deconectat, suspendat sau în starea de eroare.
- **Dezasociați**: dezasociază pompa Combo asociată de la **AAPS** și de la Android, după ce confirmați **Sigur doriți să dezasociați pompa?**. Când nu este asociată nicio pompă, acest buton este înlocuit cu **Asociere**.

(combov2-preferences)=
## Setări

Aceste setări sunt disponibile pentru driverul Combo (**Configurație** > **Pompă** > **Accu-Chek Combo** > **Setări**, sau pictograma de setări (roata dințată) de pe ecranul pompei). Elementele sunt listate de sus în jos:

1. **Durată descoperire (în secunde)**: la asociere, driverul face telefonul vizibil pentru pompă. Aceasta controlează cât timp durează această descoperire. În mod implicit, se selectează maximul (300 secunde = 5 minute). Android nu permite ca descoperirea să dureze la nesfârșit, așa că trebuie aleasă o durată.
2. **Autodetectați și introduceți automat schimbarea rezervorului de insulină**: dacă este activat, driverul introduce „schimbarea rezervorului” pe care în mod normal ați introduce-o singur cu **Gestionați** > **Amorsare/Umplere**. Acest lucru este explicat [în detaliu, mai jos](#combov2-autodetections).
3. **Autodetectați și introduceți automat schimbarea bateriei**: dacă este activat, driverul introduce „schimbarea bateriei” pe care în mod normal ați introduce-o singur cu **Gestionați** > **Schimbare baterie pompă**. Acest lucru este explicat [în detaliu, mai jos](#combov2-autodetections).
4. **Activați jurnalizarea Combo detaliată**: Aceasta mărește foarte mult cantitatea de jurnale scrise de driver. **ATENȚIE**: Nu activați decât dacă vi se cere de către un dezvoltator. Altfel, acest lucru poate adăuga mult zgomot în jurnalele **AAPS** și le poate reduce utilitatea.

Asocierea și dezasocierea se fac pe ecranul pompei, nu în setări (vedeți mai sus).

(combov2-autodetections)=
## Autodetectare și introducerea automată a modificărilor de baterie și ale rezervorului

Driverul este capabil să detecteze modificările bateriei și ale rezervorului prin ținerea evidenței nivelurilor bateriei și rezervorului. Dacă nivelul bateriei a fost raportat de Combo ca fiind scăzut ultima dată când starea pompei a fost actualizată, și acum, în timpul actualizării noii stări a pompei, nivelul bateriei apare ca normal, apoi driverul concluzionează că utilizatorul trebuie să fi înlocuit bateria. Aceeași logică este utilizată și pentru nivelul rezervorului: Dacă acum este mai mare decât înainte, aceasta este interpretată ca o schimbare a rezervorului.

Acest lucru funcționează numai dacă bateria și rezervorul sunt înlocuite atunci când aceste niveluri sunt raportate ca fiind de nivel jos _și_ bateria și rezervorul sunt umplute suficient.

Aceste autodetectări pot fi dezactivate în [setările](#combov2-preferences) driverului.

(combov2-alerts)=
## Alerte (avertismente și erori) și modul în care acestea sunt tratate

Combo afișează alerte ca ecrane de la terminalul de la distanță. Avertismentele sunt afișate cu un cod „Wx” (x este o cifră), împreună cu o scurtă descriere. Un exemplu este "W7", "TBR OVER". Erorile sunt similare, dar apare în schimb codul "Ex".

Anumite avertismente sunt respinse automat de către driver. Acestea sunt:

- W1 „reservoir low” : driverul o transformă într-un avertisment de „rezervor scăzut”, afișat pe ecranul principal AAPS
- W2 „battery low” : driverul o transformă într-un avertisment de „baterie scăzută”, afișat pe ecranul principal AAPS
- W3, W6, W7, W8 : toate acestea sunt pur informative pentru utilizator, astfel încât driverul poate să le respingă automat

Alte avertismente _nu_ sunt respinse automat. De asemenea, erorile _nu sunt niciodată_ respinse automat. Ambele sunt gestionate în același fel: ele determină driverul să producă un dialog de alertă deasupra interfeței AAPS, și de asemenea să anuleze orice comandă în derulare. Apoi driverul trece în starea „eroare” (vedeți [conținutul ecranului pompei Accu-Chek Combo, mai sus](#combov2-tab-contents)). Această stare nu permite executarea comenzilor. Utilizatorul trebuie să gestioneze eroarea de pe pompă; de exemplu, o eroare de ocluzie poate necesita înlocuirea canulei. După ce utilizatorul a remediat eroarea, funcționarea normală poate fi reluată atingând **Actualizați** pe ecranul pompei Accu-Chek Combo. Driverul se conectează apoi la pompa Combo și îi actualizează starea, verifică dacă vreo eroare mai este încă afișată pe ecran șamd. De asemenea, driverul reîmprospătează automat starea pompei după un timp, așa că apăsarea manuală a butonului nu este obligatorie.

Bolusarea este un caz special. Se face în modul de comandă Combo, care nu raportează în timpul bolusului că a apărut vreo alerta. În consecință, driverul nu poate respinge automat avertismentele _în timpul_ unui bolus. Aceasta înseamnă că, din păcate, pompa va emite semnale sonore până la terminarea bolusului. Alerta cea mai comună din timpul unui bolus este de obicei W1 "rezervor golit". **Nu** închideți manual avertismentele Combo direct pe pompă în timpul unui bolus. Riscați să întrerupeți bolusul. Driverul se va ocupa de avertisment odată ce bolusul s-a terminat.

Alertele care au loc în timp ce driverul nu este conectat la Combo nu vor fi observate de către driver. Combo nu are nici o modalitate de a împinge automat acea alertă la telefon; întotdeauna telefonul este cel care trebuie să inițieze conexiunea. În consecință, alerta va persista până când driverul se conectează la pompă. Puteți atinge **Actualizați** pe ecranul pompei pentru a declanșa o conectare și a lăsa driverul să trateze alerta pe loc (în loc să așteptați până când AAPS decide singur să inițieze o conexiune).

**IMPORTANT**: Dacă are loc o eroare sau apare un avertisment care nu este unul dintre cele respinse automat, driverul intră în starea de eroare. În această stare, bucla **VA FI BLOCATĂ** până când starea pompei este reîmprospătată! Este deblocată după ce starea pompei este actualizată (fie atingând **Actualizați**, fie prin actualizarea automată eventuală a driverului) și nu mai este afișată nicio eroare.

## Lucruri despre care trebuie să fiți atent când utilizați Combo

* Țineți cont că acesta nu este un produs, mai ales la început, utilizatorul trebuie să monitorizeze și să înțeleagă sistemul, limitările și modul în care poate eșua. Se recomandă ferm să NU utilizați acest sistem atunci când persoana care îl utilizează nu este capabilă să înțeleagă complet sistemul.
* Datorită modului în care merge funcționalitatea de control de la distanță a pompei Combo, mai multe operațiuni (în special setarea unui profil bazal) sunt lente în comparație cu alte pompe. Aceasta este o limitare regretabilă a Combo, care nu poate fi depășită.
* Nu stabiliți sau anulați o RBT direct în pompă. Bucla presupune controlul RBT și nu poate funcționa în mod fiabil în caz contrar, din moment ce nu este posibil să se determine ora de începere a RBT care a fost setată de către utilizatorul pompei.
* Nu apăsați niciun buton de pe pompă în timp ce AAPS comunică cu pompa (simbolul Bluetooth este afișat în pompă în timp ce este conectat la AAPS). Acest lucru va întrerupe conexiunea Bluetooth. Faceți acest lucru numai dacă există probleme cu stabilirea unei conexiuni (vedeți secțiunea ["Înainte să începeți" de deasupra](#combov2-before-you-begin)).
* Nu apăsați niciun buton în timp ce pompa bolusează. În special, nu încercați să respingeți alertele prin apăsarea de butoane. Vedeți [secțiunea despre alerte](#combov2-alerts) pentru o explicație mai detaliată de ce.

## Listă de verificare atunci când nu poate fi stabilită nicio conexiune cu Combo

Driverul face tot posibilul să se conecteze la Combo, și folosește câteva trucuri pentru a maximiza fiabilitatea. Cu toate acestea, uneori, conexiunile nu sunt stabilite. Iată câțiva pași de făcut pentru a încerca să remediem această situație.

1. Apăsați un buton de pe Combo. Uneori, stiva de Bluetooth a pompei Combo devine non-responsivă și nu mai acceptă conexiuni. Prin apăsarea unui buton din Combo și aprinderea afișajului LCD, stiva Bluetooth este resetată. De cele mai multe ori, acesta este singurul pas necesar pentru rezolvarea problemelor de conectare.
2. Reporniți telefonul. Acest lucru ar putea fi necesar dacă există o problemă cu stiva Bluetooth a telefonului în sine.
3. Dacă capacul de baterie al Combo-ului este vechi, luați în considerare înlocuirea lui. Capacele vechi de baterie pot cauza probleme cu sursa de alimentare a Combo, care afectează Bluetooth.
4. Dacă încercările de conexiune tot nu reușesc, luați în considerare dezasocierea și apoi reasocierea pompei.

(combov2-tips-for-basic-usage)=
## Sfaturi pentru utilizarea de bază

### Cum se asigură buna derulare a operațiunilor

* Purtați **întotdeauna telefonul inteligent cu dumneavoastră** și lăsați-l lângă pat noaptea. Deoarece pompa poate ajunge în spatele sau sub corpul dumneavoastră în timpul somnului, cel mai bine este o poziție mai înaltă (pe un raft sau pe o scândură).
* Asigurați-vă întotdeauna că bateria pompei este cât se poate de încărcată. Vedeți secțiunea despre baterie pentru sfaturi privind bateria.
* Ori de câte ori este posibil, folosiți pompa numai prin aplicația AAPS. Pentru a facilita acest lucru, activați blocarea tastelor pe pompă la **PUMP SETTINGS / KEY LOCK / ON**. Tastele pompei trebuie folosite doar la schimbarea bateriei sau a cartușului.

![Blocarea tastelor](../images/combo/combo-tips-keylock.png)

### Pompă indisponibilă. Ce puteți face?

#### Activați alarma de pompă indisponibilă
* În **AAPS**, apăsați pictograma **Setări** (roată dințată) din dreapta sus a ecranului principal, mergeți la **Alerte locale**, activați **Alertă dacă pompa nu este accesibilă** și setați **Prag pompă inaccesibilă** la **31** de minute.
* Acest lucru vă va oferi suficient timp pentru a nu declanșa alarma când părăsiți camera în timp ce telefonul dumneavoastră este lăsat pe birou, dar vă informează dacă pompa este indisponibilă pentru o perioadă de timp care depășește durata unei rate bazale temporare.

#### Restabilire disponibilitate pompă

* Când AAPS raportează o alarmă de **pompă indisponibilă**, mai întâi deblocați tastele și **apăsați orice tastă de pe pompă** (de exemplu tasta „jos”). De îndată ce afișajul pompei s-a stins, apăsați **Actualizați** pe ecranul pompei Accu-Chek Combo (**Gestionați** > **Pompă**). De cele mai multe ori, comunicarea funcționează din nou.
* Dacă acest lucru nu ajută, reporniți telefonul dumneavoastră inteligent. După repornire, AAPS va fi reactivat și o nouă conexiune va fi stabilită cu pompa.

* Testele efectuate cu telefoane inteligente diferite au arătat că anumite telefoane inteligente declanșează mai des decât altele eroarea "pompă indisponibilă". Vedeți [Telefoane AAPS](#Phones-list-of-tested-phones) pentru telefoane inteligente testate cu succes.

#### Cauzele fundamentale și consecințele erorilor frecvente de comunicare
* Pe telefoanele cu **memorie mică** (sau **setări agresive de economisire a energiei**), AAPS este adesea închis. Puteți observa acest lucru prin faptul că butoanele pentru tratamente (bara de instrumente QuickLaunch) de pe ecranul principal nu sunt afișate la deschiderea AAPS, deoarece sistemul se inițializează. Acest lucru poate declanșa "alarma de pompă indisponibilă" la pornire. În câmpul **Ultima conexiune** de pe ecranul pompei (**Gestionați** > **Pompă**) puteți verifica când a comunicat AAPS ultima dată cu pompa.

![Nicio conexiune cu pompa](../images/combo/combov2-tips-no-connection-to-pump.png)

* Această eroare poate consuma bateria pompei mai repede, deoarece profilul bazal este citit din pompă atunci când aplicația este repornită.
* De asemenea, crește probabilitatea de a cauza eroarea care determină pompa să respingă toate conexiunile primite până când se apasă un buton de pe pompă.

### Anularea ratei bazale temporare eșuează
* Ocazional, AAPS nu poate anula automat o alertă **TBR CANCELED**. Atunci trebuie fie să apăsați **Actualizați** pe ecranul pompei Accu-Chek Combo, fie să confirmați alarma de pe pompă.

### Considerații despre bateria pompei

#### Schimbarea bateriei
* După o alarmă de **baterie scăzută**, bateria trebuie schimbată cât mai curând posibil, pentru a avea întotdeauna suficientă energie pentru o comunicare Bluetooth fiabilă cu telefonul, chiar dacă telefonul se află la o distanță mai mare de pompă.
* Chiar și după o alarmă **baterie scăzută**, bateria poate fi folosită pentru o perioadă semnificativă de timp. Cu toate acestea, se recomandă să aveți întotdeauna o baterie nouă cu dumneavoastră după ce o alarmă "baterie scăzută" a sunat.
* Înainte de a schimba bateria, atingeți simbolul **Buclă** de pe ecranul principal și selectați **Suspendați bucla** pentru 1 oră.
* Așteptați ca telefonul să comunice cu pompa și ca logo-ul Bluetooth de pe pompă să dispară.

![Bluetooth activat](../images/combo/combo-tips-compo.png)

* Deblocați tastele pompei, puneți pompa în modul stop, confirmați o posibilă rată bazală temporară anulată și schimbați bateria rapid.
* Nu trebuie să resetați ceasul pompei după schimbarea bateriei: AAPS actualizează automat data și ora pompei.
* Apoi puneți pompa din nou în modul de funcționare și selectați **Reluați** când apăsați pictograma **Buclă suspendată** de pe ecranul principal.
* AAPS va seta din nou o rată bazală temporară necesară la primirea următoarei valori a glicemiei.

(Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)=
#### Tipul de baterie și cauzele duratei scurte de viață a bateriei
* Deoarece comunicarea intensivă prin Bluetooth consumă multă energie, folosiți doar **baterii de înaltă calitate**, ca Energizer Ultimate Lithium, bateriile „power one” din pachetul de service Accu-Chek „mare” sau, dacă doriți o baterie reîncărcabilă, baterii Eneloop.

![Energizer](../images/combo/combo-tips-energizer.jpg) ![OnePower](../images/combo/combo-tips-power-one.png)

Durata de viață tipică a diferitelor tipuri de baterii este următoarea:
* **Energizer Ultimate Lithium**: 4 până la 7 săptămâni
* **Power One Alkaline** (Varta) din pachetul de service: 2 până la 4 săptămâni
* Baterii **Eneloop reîncărcabile** (BK-3MCCE): 1 până la 3 săptămâni

Dacă durata de viață a bateriei este semnificativ mai scurtă decât cea de mai sus, vă rugăm să verificați următoarele cauze:
* Există unele variante ale capacului cu filet al bateriei pompei Combo care scurtcircuitează parțial bateriile și le descarcă rapid. Capacele fără această problemă pot fi recunoscute după contactele metalice aurite.
* Dacă ceasul pompei nu „supraviețuiește” unei schimbări scurte a bateriei, probabil este stricat condensatorul care menține ceasul în funcțiune în timpul unei scurte întreruperi a alimentării. În acest caz, ar putea ajuta înlocuirea pompei de către Roche, ceea ce nu reprezintă o problemă în perioada de garanție.
* Hardware-ul și software-ul telefonului (sistemul de operare Android și stiva Bluetooth) influențează și ele durata de viață a bateriei pompei, chiar dacă factorii exacți nu sunt încă pe deplin cunoscuți. Dacă aveți ocazia, încercați un alt telefon inteligent și comparați durata de viață a bateriei.

### Bolus extins, bolus multiplu
Algoritmul OpenAPS nu acceptă un bolus extins sau un bolus multiplu în paralel. Dar un tratament similar poate fi obținut prin următoarele alternative:
* Folosiți **e-Carbs** când introduceți carbohidrații sau când folosiți Asistentul bolusare, introducând carbohidrații întregii mese și durata în care vă așteptați ca carbohidrații să ajungă ca glucoză în sânge. Sistemul va calcula apoi cantități mici de carbohidrați, distribuite uniform pe toată durata, ceea ce va face ca algoritmul să asigure o dozare echivalentă de insulină, verificând în același timp permanent creșterea/scăderea generală a glicemiei. Pentru o abordare de tip bolus multiplu, puteți de asemenea să combinați un bolus imediat mai mic cu carbohidrați extinși.
* Înainte de masă, setați o țintă temporară **Mănânc în curând** de 80 mg/dL (4,4 mmol/L) pentru mai multe ore (apăsați ținta de pe ecranul principal sau **Gestionați** > **Țintă temporară**). Durata ar trebui să se bazeze pe intervalul pe care l-ați alege pentru un bolus extins. Acest lucru vă va menține ținta mai mică decât de obicei și, prin urmare, va crește cantitatea de insulină furnizată.
* Apoi folosiți **Asistentul bolusare** pentru a introduce toți carbohidrații mesei, dar nu aplicați direct valorile pe care le sugerează. Dacă un bolus multiplu urmează să fie administrat, corectați în jos dozajul de insulină. În funcție de masă, algoritmul trebuie acum să furnizeze SMB suplimentare sau rate bazale temporare mai mari pentru a contracara creșterea glicemiei. Aici, limita de siguranță a ratei bazale (Max U/h, IOB bazal maxim) trebuie experimentată cu foarte mare atenție și, dacă este necesar, modificată temporar.

* Nu folosiți bolusul extins sau multiplu direct pe pompă. Driverul nu le suportă (vedeți [Înainte să începeți](#combov2-before-you-begin)); dacă totuși se administrează un bolus multiplu direct pe pompă, **AAPS** îl înregistrează din istoricul pompei ca un bolus normal plus un bolus extins, astfel încât este luat în calcul în IOB. Un bolus extins nu funcționează într-un mediu de buclă închisă (vedeți [această pagină](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment) pentru detalii).

### Alarme la administrarea bolusului
* După fiecare bolus, driverul citește istoricul de bolusuri al pompei. Acesta este un mecanism de siguranță pentru calcularea corectă a insulinei active (IOB), chiar și atunci când un bolus este administrat direct de pe pompă.
* Înainte de un bolus, dacă istoricul pompei conține un bolus despre care **AAPS** nu știa (de exemplu, un bolus administrat direct pe pompă), bolusul cerut **nu este administrat**, deoarece a fost calculat fără acea insulină. **AAPS** afișează **Istoricul pompei conține un bolus despre care AAPS nu știa. Bolusul cerut nu a fost administrat...** Verificați istoricul bolusurilor din pompă și IOB. Dacă este încă nevoie de un bolus, calculați-l din nou. Acest lucru se aplică și atunci când bolusul necunoscut este găsit la o conexiune nouă.
* Dacă bolusul a fost administrat, dar istoricul pompei conținea și alte bolusuri despre care **AAPS** nu știa, acestea sunt înregistrate acum, iar **AAPS** vă cere să verificați IOB înainte de următorul bolus.
* Dacă se pierde conexiunea cu pompa **în timpul** unui bolus, **AAPS** nu înregistrează 0 U: afișează cât administrase pompa până atunci și avertizează că pompa ar putea încă administra restul. **Nu administrați din nou un bolus.** **AAPS** citește cantitatea reală din istoricul pompei la următoarea conexiune.
* Dacă se pierde conexiunea în timp ce **AAPS** trimite bolusul, nu se știe dacă pompa l-a primit. Verificați istoricul bolusurilor de pe pompă înainte de următorul bolus.
* Dacă **AAPS** nu poate confirma că un bolus a fost administrat, afișează **Administrarea bolusului a eșuat. Se pare că nu a fost administrat niciun bolus. Pentru siguranță, verificați pompa, ca să evitați un bolus dublu, și apoi administrați din nou bolusul.** Bolusurile nu sunt reîncercate niciodată automat.

## Unde să obțineți ajutor

Driverul Combo este dezvoltat de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).
