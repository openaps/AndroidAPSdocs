(Extended-Carbs-extended-carbs-ecarbs)=
# Carbohidrați extinși / eCarbs

## Ce sunt carbohidrații extinși (eCarbs) și când sunt utili?

Cu o pompă obișnuită, bolusurile extinse reprezintă o modalitate bună de a face față meselor grase sau altor mese absorbite lent care cresc glicemia pe termen mai lung decât al acțiunii insulinei. Cu toate acestea, într-un context de buclă, bolusurile extinse nu au prea mult sens (și ridică dificultăți tehnice), pentru că sunt de fapt o rată bazală temporară fixă și mare, care contravine modului de funcționare a buclei, care ajustează dinamic rata bazală. Pentru detalii, vedeți mai jos [bolusul extins](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment).

Cu toate acestea, încă mai există necesitatea de a face față acestor mese. De aceea AAPS acceptă așa-numiții carbohidrați extinși sau eCarbs.

eCarbs sunt carbohidrați împărțiți pe mai multe ore. Pentru mesele standard cu mai mulți carbohidrați decât grăsimi/proteină, de obicei este suficient să se introducă carbohidrații înainte (și să se reducă valoarea bolusului inițial, dacă este necesar) pentru a preveni administrarea prea rapidă a insulinei.  Dar pentru mesele cu absorbție mai lentă, unde introducerea întregii cantități de carbohidrați de la început duce la un surplus de insulină activă (IOB) din cauza micro-bolusurilor automate (SMB), se pot folosi carbohidrații extinși pentru a simula mai precis modul în care carbohidrații (și orice echivalent de carbohidrați introdus pentru alți macronutrienți) sunt absorbiți și influențează glicemia. Cu această informație, bucla poate administra SMB mai treptat pentru a face față acestor carbohidrați, ceea ce poate fi văzut ca un bolus extins dinamic (acest lucru ar trebui să funcționeze și fără SMB, dar este probabil mai puțin eficace).

**Notă:** eCarbs nu se limitează la mesele bogate în grăsimi / proteine: pot fi folosiți și în orice situație în care există influențe care cresc glicemia, de exemplu alte medicamente precum corticosteroizii.

## Mecanica folosirii eCarbs

Pentru a introduce eCarbs, deschideți dialogul **Carbohidrați** (**Tratamente** → **Carbohidrați**), introduceți totalul de carbohidrați, setați o **Durată** și, opțional, decalați începutul cu **Timp carbohidrați** (*numerele de mai jos sunt doar exemple; va trebui să încercați propriile valori pentru a obține un răspuns glicemic satisfăcător în cazurile dumneavoastră*):

![Introducerea carbohidraților](../images/eCarbs_Dialog.png)

eCarbs pe ecranul principal: numărul dintre paranteze din câmpul **COB** arată carbohidrații care urmează, iar graficul **COB** arată fiecare intrare eCarbs viitoare ca un marcaj portocaliu. Dacă nu vedeți un grafic **COB**, adăugați unul cu **Adăugați grafic**, sub grafice (vedeți [ecranele AAPS](../DailyLifeWithAaps/AapsScreens.md)).

![eCarbs în câmpul COB și pe graficul COB](../images/eCarbs_Graph.png)

(AapsScreens-carbs-type)=
## Tipul de carbohidrați în Asistentul bolusare: pâine, prăjitură sau pizza

În [Asistentul bolusare](#aaps-screens-bolus-wizard), trei butoane sub câmpul **Carbohidrați** vă permit să alegeți cât de repede este absorbită masa dumneavoastră. Alegeți unul înainte de a confirma. În funcție de tip, **AAPS** consideră o parte din carbohidrații introduși ca fiind carbohidrați obișnuiți și adaugă mai târziu [carbohidrați extinși („eCarbs”)](#Extended-Carbs-extended-carbs-ecarbs) pentru mesele lente și bogate. Apăsați pictograma **(i)** de lângă butoane pentru a vedea alimentele tipice pentru tipul selectat și ce face acesta cu carbohidrații dumneavoastră.

| Tip                  | Alimente tipice (exemple din aplicație)                                                                                             | Carbohidrați acum, folosiți pentru bolus | eCarbs adăugați                                         |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------- |
| **Pâine** (implicit) | Pâine, produse de patiserie sărate, iaurt, fructe, cartofi, orez, fulgi de ovăz, legume                                             | 100 %                                    | Nimic                                                   |
| **Prăjitură**        | Găluște, paste, preparate asiatice bogate în carbohidrați și grăsimi, produse de patiserie dulci și cu drojdie, cereale, miere, gem | 90 %                                     | 20 %, începând peste 60 de minute, distribuiți pe 2 ore |
| **Pizza**            | Lasagna, pizza, hamburgeri, cartofi prăjiți, cartofi copți, chipsuri                                                                | 80 %                                     | 35 %, începând peste 60 de minute, distribuiți pe 3 ore |

**Exemplu**: introduceți 100 g și alegeți **Pizza**. Bolusul este calculat pentru 80 g, înregistrați acum. 35 g de eCarbs încep peste 1 oră și sunt distribuiți pe 3 ore.

Bine de știut:
* Nu este o simplă împărțire: la **Prăjitură** și **Pizza**, carbohidrații înregistrați însumează **mai mult decât ați introdus** (110 % și 115 %). Surplusul se află doar în eCarbs.
* Bolusul acoperă doar carbohidrații consumați acum. **AAPS** nu face bolus în avans pentru eCarbs: bucla îi ia în calcul când încep, ca orice alți [eCarbs](#Extended-Carbs-extended-carbs-ecarbs).
* Dacă setați un **Timp carbohidrați**, eCarbs încep la 60 de minute după acel moment.
* Dialogul de confirmare arată eCarbs pe un rând separat, _de ex._ „eCarbs 35g / 3h (+60min)”.
* Gramele sunt rotunjite în jos la numere întregi.
* Procentele, întârzierile și duratele sunt fixe; nu pot fi modificate în setări.
* Alegerea nu este reținută: asistentul se deschide de fiecare dată pe **Pâine**.

______________________________________________________________________

O modalitate de a gestiona grăsimile și proteinele cu această funcție este descrisă aici: [https://adriansloop.blogspot.com/2018/04/page-margin-0.html](https://adriansloop.blogspot.com/2018/04/page-margin-0.html)

______________________________________________________________________

## Configurare recomandată, scenariu exemplu și note importante

Configurarea recomandată este folosirea pluginului APS OpenAPS SMB, cu SMB activat și cu preferința *Activați SMB cu COB* activată.

Un scenariu, de exemplu pentru o pizza, poate fi să administrați un bolus (parțial) în avans prin *Asistentul bolusare* și apoi să folosiți dialogul *Carbohidrați* pentru a introduce carbohidrații rămași, pe o durată de 4-6 ore, începând după 1 sau 2 ore.

Pentru un start mai rapid, *Asistentul bolusare* poate adăuga eCarbs pentru dumneavoastră: alegeți [tipul de carbohidrați](#AapsScreens-carbs-type) **Prăjitură** sau **Pizza** sub câmpul **Carbohidrați** (vedeți mai sus). Cantitățile și momentele sunt fixe, așa că folosiți în schimb dialogul *Carbohidrați* dacă doriți alte valori.

**Note importante:** Desigur, va trebui să încercați și să vedeți ce valori concrete funcționează pentru dumneavoastră. Puteți ajusta cu atenție și setarea *max minutes of basal to limit SMB to* pentru a face algoritmul mai agresiv sau mai puțin agresiv. În cazul meselor cu conținut scăzut de carbohidrați, și conținut ridicat lipidic sau proteic poate fi suficient să utilizați doar carbohidrați extinși fără bolusuri manuale (a se vedea postarea de blog de mai sus). Atunci când carbohidrații extinși sunt generați, o notă Careportal este, de asemenea, creată pentru a documenta toate intrările, pentru a facilita iterarea și îmbunătățirea intrărilor.

(extended-bolus-and-why-they-wont-work-in-closed-loop-environment)=
## Bolusurile extinse și de ce nu funcționează într-un sistem de buclă închisă

După cum s-a menționat mai sus, bolusurile extinse sau multiunde nu funcționează cu adevărat într-un sistem de tip buclă închisă. [Vedeți mai jos](#why-extended-boluses-won-t-work-in-a-closed-loop-environment) detalii

(Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)=
### Bolus extins și comutarea la buclă deschisă - doar pompele Dana și Insight

Anumite persoane solicitau oricum opțiunea de a utiliza bolusul extins în AAPS, deoarece doreau să trateze alimentele speciale în felul în care se obișnuiseră.

De aceea **AAPS** oferă un bolus extins pentru utilizatorii de pompe Dana și Insight: deschideți **Gestionați** și selectați **Bolus extins**.

**AAPS** vă avertizează mai întâi că bucla închisă va fi oprită cât timp rulează bolusul extins. Apăsați **OK** pentru a continua:

![Avertisment: bolusul extins oprește modul buclă închisă](../images/extended_bolus_stops_loop.png)

Introduceți cantitatea de **Insulină** și **Durata**, apoi apăsați butonul de confirmare din partea de jos și **OK**:

![Dialogul bolusului extins cu 2 U pe 60 de minute](../images/extended_bolus_dialog.png)

La pompa Insight, bolusul extins *nu este disponibil* dacă se folosește [emularea TBR](#Accu-Chek-Insight-Pump-settings-in-aaps).

Cât timp bolusul extins este în curs, bucla funcționează în modul **Buclă deschisă** (ecranul principal afișează **Buclă deschisă** în pastila de profil, iar săgeata din jurul cercului glicemiei devine albastră), iar bucla închisă este pornită din nou automat când bolusul extins se termină:

![Pictograma Buclă deschisă pe ecranul principal în timp ce rulează un bolus extins](../images/extended_bolus_main_screen.png)

Meniul **Gestionați** afișează un buton **Renunțați** cu rata și timpul scurs / total (de exemplu **Renunțați 2.00 U/h 1/60'**). Apăsați pe el pentru a opri bolusul extins mai devreme:

![Butonul Renunțați al unui bolus extins în curs, în meniul Gestionați](../images/extended_bolus_running_manage.png)

(why-extended-boluses-won-t-work-in-a-closed-loop-environment)=
### De ce bolusurile extinse nu vor funcționa într-un sistem buclă închisă

1. Bucla determină că acum 1,55U/h urmează să fie administrat. Dacă aceasta este administrată sub formă de bolus extins sau RBT nu contează pentru algoritm. De fapt, unele pompe folosesc bolusul extins. Ce ar trebui să se întâmple? Majoritatea driverelor de pompă opresc atunci bolusul extins -> Nu a fost nevoie nici măcar să îl porniți.

2. Dacă ați avut bolusul extins ca intrare, ce trebuie să se întâmple în model?

   1. Ar trebui ca acesta să fie considerat neutru împreună cu rata bazală (BR), iar bucla să lucreze pe baza lui? Apoi bucla ar trebui să poată reduce bolusul dacă, de exemplu, glicemia scade prea mult și toată insulina "neutră" este înlăturată?
   2. Ar trebui ca bolusul extins să fie doar adăugat? Deci buclei ar trebui să i se permită pur și simplu să continue? Chiar și cu cea mai severă hipoglicemie? Nu cred că este așa de bine: O hipoglicemie este prevăzută, însă nu trebuie prevenită?

3. IOB pe care bolusul extins îl acumulează se materializează după 5 minute la următoarea rulare. În consecință, bucla ar oferi mai puțină bazală. Deci nu se schimbă prea mult... cu excepția faptului că se pierde posibilitatea de a evita hipoglicemia.
