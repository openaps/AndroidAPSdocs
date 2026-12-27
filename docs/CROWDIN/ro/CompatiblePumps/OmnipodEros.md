# Omnipod Eros

Aceste instrucțiuni sunt pentru configurarea pompei Omnipod Eros (**NU Omnipod Dash**).

```{admonition} Omnipod Eros is being phased out
:class: note

[Sistemul Omnipod](https://www.omnipod.com/current-podders/resources/omnipod-system) (Omnipod original, format din Personal Diabetes Manager (PDM) și din pompă) este retras de pe piață, iar data încheierii diferă de la o țară la alta. De exemplu, în Canada nu va mai fi disponibil după 30 iunie 2026. Dacă folosiți pompa Eros, planificați din timp trecerea la o pompă acceptată.
```

**Această aplicație face parte dintr-o soluție DIY (do-it-yourself/ o aplicație pe care o construiți singur) și nu este un produs finit; și necesită ca dumneavoastră să citiți, să învățați și să înțelegeți sistemul, de la construcție pana la modul de utilizare. You alone are responsible for what you do with it.**

```{contents} Table of contents
:depth: 1
:local: true
```

## Cerințe hardware și software

- **Dispozitiv de comunicare cu pompa**

> Componenta care face puntea de comunicarea de la telefonul cu AAPS activat către generația de pompe Eros.
> 
> > - ![OrangeLink](../images/omnipod/OrangeLink.png)  [Website OrangeLink](https://getrileylink.org/product/orangelink)
> > - ![RileyLink](../images/omnipod/RileyLink.png) [433MHz RileyLink](https://getrileylink.org/product/rileylink433)
> > - ![EmaLink](../images/omnipod/EmaLink.png)  [Site Emalink](https://github.com/sks01/EmaLink) - [Informații de contact](mailto:getemalink@gmail.com)
> > - ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [Informații de contact](mailto:Boshetyn@ukr.net)
> > - ![LoopLink](../images/omnipod/LoopLink.png)  [SiteLoopLink](https://www.getlooplink.org/) - [Informații de contact](https://jameswedding.substack.com/) - Netestat

- ![Android_phone](../images/omnipod/Android_phone.png)  **Telefon mobil**

> Componenta care va opera AAPS și va trimite comenzi de control către dispozitivul de comunicare cu pompa.
> 
> > - Un [telefon Android](#Phones-list-of-tested-phones) acceptat, pe care sunt configurate **AAPS** și componentele aferente.

- ![Omnipod_Pod](../images/omnipod/Omnipod_Pod.png)  **Dispozitiv de administrare insulină**

> Componenta care interpretează comenzile primite de la dispozitivul de comunicare cu pompa, venite de la telefonul dumneavoastră cu AAPS.
> 
> > - O nouă pompă Omnipod (generația Eros - **NU DASH**)

Aceste instrucțiuni presupun că începeți o sesiune nouă cu o pompă nouă. Dacă nu este cazul, aveți răbdare și începeți acest proces la următoarea schimbare a pompei.

În această pagină, **RileyLink** înseamnă oricare dintre dispozitivele de comunicare cu pompa enumerate mai sus.

## Înainte să începeți

**SIGURANȚA MAI ÎNTÂI** - nu încercați acest proces într-un loc în care nu puteți remedia o eroare (pompe de rezervă, insulină, RileyLink încărcat și telefoane sunt obligatorii).

**Telecomanda dumneavoastră Omnipod nu va mai funcționa după ce driverul AAPS pentru Omnipod activează pompa**. Anterior, ați folosit telecomanda Omnipod pentru a trimite comenzi la pompa Omnipod Eros. O pompă Omnipod Eros permite unui singur dispozitiv să comunice cu ea. Dispozitivul care activează cu succes pompa este singurul dispozitiv care are permisiunea de a comunica cu ea de atunci încolo. Aceasta înseamnă că odată ce activați o pompă Omnipod Eros cu RileyLink prin intermediul driverului AAPS pentru Omnipod, **nu veți mai putea folosi telecomanda cu pompa**. Driverul AAPS Omnipod cu RileyLink este acum telecomanda dumneavoastră în vigoare. *Aceasta NU înseamnă că trebuie să aruncați PDM-ul; este recomandat să îl păstrați ca rezervă și pentru urgențele în care AAPS nu funcționează corect.*

**Doar un singur RileyLink poate comunica la un moment dat cu o pompă.** **AAPS** reține un singur RileyLink asociat. Dacă asociați altul, acesta îl înlocuiește pe cel anterior.

**Pompa dumneavoastră nu se va închide atunci când dispozitivul RileyLink nu este în preajmă.** Când RileyLink este în afara razei de acțiune sau semnalul este blocat de la comunicarea cu pompa activă, pompa dumneavoastră va continua să administreze insulină bazală. La activarea unei pompe, profilul bazal definit în AAPS va fi programat în noua pompă. În cazul în care pierdeți contactul cu pompa, aceasta va reveni la acest profil bazal. Nu veți putea emite noi comenzi până când dispozitivul RileyLink nu va reveni în aria de acoperire și nu va putea restabili conexiunea.

**Profile cu rate bazale pe durate de 30 de minute nu sunt acceptate în AAPS.** Dacă sunteți la început în AAPS și configurați pentru prima dată profilul de rată a bazalei vă rugăm să rețineți că ratele bazale care încep de la jumătatea orei nu sunt acceptate și va trebui să vă ajustați profilul de rată bazală pentru a începe la fix. Spre exemplu, dacă aveți o rată bazală de 1,1 unități care începe la ora 09:30 și are o durată de 2 ore cu terminare la ora 11:30, aceasta nu va funcționa.  Va trebui să actualizați această rată bazală de 1,1 unități la un interval de timp de 9:00-11:00 sau 10:00-12:00.  Chiar dacă incrementele de 30 de minute ale profilului ratei bazale sunt acceptate de pompa Omnipod, AAPS nu le poate lua în considerare cu algoritmii săi în prezent.

## Activarea driverului Omnipod în AAPS

Puteți activa driverul Omnipod în AAPS în **două feluri**:

### Opțiunea 1: Asistentul de configurare

După instalarea unei versiuni noi de AAPS, **Asistentul de configurare** pornește automat. Dacă ați exportat deja setările dintr-o instalare anterioară, le puteți importa în asistent. Pentru instalările noi, continuați mai jos.

Parcurgeți [Asistentul de configurare AAPS](../SettingUpAaps/SetupWizard.md) până ajungeți la pasul **Pompă**, apoi selectați **Omnipod Eros** (descrierea este „Pump integration for Omnipod Eros”).

![Pasul Pompă din asistentul de configurare, cu Omnipod Eros](../images/setup-wizard/Wizard-Pump-Omnipod.png)

Asistentul de configurare nu asociază RileyLink. După ce terminați asistentul, deschideți ecranul pompei Omnipod și asociați RileyLink așa cum este descris în [secțiunea Configurare RileyLink](#OmnipodEros-rileylink-setup).

**SAU**

### Opțiunea 2: ecranul Configurație

Deschideți **meniul** din stânga sus (☰) > **Configurație** > **Pompă** și selectați **butonul radio** de la **Omnipod Eros**.

După selectare, cardul **Omnipod Eros** afișează două butoane, **Setări** și **Deschideți modulul**:

![Modulul Omnipod Eros selectat în Configurație > Pompă](../images/v4/Pumps/omnipod_enabled.png)

**Setări** deschide setările driverului Omnipod (vedeți [Setări Omnipod](#OmnipodEros-omnipod-settings)):

![Setările driverului Omnipod](../images/v4/Pumps/omnipod_settings.png)

**Deschideți modulul** deschide ecranul pompei Omnipod. Îl puteți deschide oricând și din ecranul principal, cu **Gestionați** > **Pompă**. Această pagină îl numește **ecranul pompei Omnipod**. Înainte ca un RileyLink să fie asociat și o pompă să fie activată, arată astfel:

![Ecranul pompei Omnipod înainte de asociere](../images/v4/Pumps/omnipod_pump_screen.png)

### Verificarea Selecției Driverului Omnipod

Pentru a verifica dacă ați activat driverul Omnipod, deschideți **Gestionați** > **Pompă** din ecranul principal. Ar trebui să vedeți ecranul pompei **Omnipod Eros** prezentat mai sus. Dacă nu ați asociat încă un RileyLink, **Stare RileyLink** afișează **Nepornit**, iar **Stare pompă** afișează **Nicio pompă activă**.

## Configurare Omnipod

Toate funcțiile pompei și ale RileyLink sunt butoane pe [ecranul pompei Omnipod](#OmnipodEros-omnipod-pod-tab) (**Gestionați** > **Pompă**). Unele butoane apar doar în anumite situații, de exemplu atunci când o pompă este activă.

> ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png) Reîmprospătați conectivitatea și starea pompei
> 
> ![pod_management](../images/omnipod/ICONS/omnipod_overview_pod_management.png) Gestionare pompă (activare, dezactivare, redare semnal sonor de test, Statistici RileyLink și istoric pompă)

```{admonition} Older screenshot
:class: note
Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 nu există butonul **POD MGMT** și nici meniul Administrare pompă: **Reîmprospătare** și toate acțiunile de administrare a pompei sunt butoane pe ecranul pompei Omnipod.
```

(OmnipodEros-rileylink-setup)=

### Setare RileyLink

Dacă ați asociat deja RileyLink, continuați cu [secțiunea Activarea unei pompe](#OmnipodEros-activating-a-pod) de mai jos.

*Notă: Un indicator vizual bun că RileyLink nu este conectat este faptul că butoanele de tratament (bara de instrumente QuickLaunch) de pe ecranul principal lipsesc. Aceasta va apărea, de asemenea, aproximativ în primele 30 de secunde după începerea AAPS, deoarece se conectează activ la RileyLink.*

1. Asigurați-vă că RileyLink este complet încărcat și pornit.

2. Așezați RileyLink [aproape de telefon](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) (la cel mult ~30 cm).

3. Deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**) și apăsați **Asociați RileyLink**.

4. Ecranul **Asociați RileyLink** începe imediat să caute dispozitive Bluetooth. Apăsați RileyLink-ul dumneavoastră în lista dispozitivelor găsite.

   ![Ecranul Asociați RileyLink în timpul căutării dispozitivelor](../images/omnipod/eros_pair_rileylink_scanning.png)

5. Când este afișat **RileyLink asociat cu succes**, împreună cu numele și adresa dispozitivului dumneavoastră, apăsați **OK**.

6. Înapoi pe ecranul pompei Omnipod, verificați dacă **Stare RileyLink** devine **Conectat**. **Stare pompă** ar trebui să afișeze **Nicio pompă activă**. Dacă RileyLink nu se conectează, apăsați **Resetați RileyLink** sau reporniți **AAPS**.

![RileyLink_Setup_1](../images/omnipod/RileyLink_Setup_1.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_3](../images/omnipod/RileyLink_Setup_3.png) ![RileyLink_Setup_4](../images/omnipod/RileyLink_Setup_4.png)

![RileyLink_Setup_5](../images/omnipod/RileyLink_Setup_5.png)

![RileyLink_Setup_6](../images/omnipod/RileyLink_Setup_6.png)

```{admonition} Older screenshot
:class: note
Cele șase capturi de ecran de mai sus (după pasul 6) provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 asociați RileyLink cu butonul **Asociați RileyLink** de pe ecranul pompei Omnipod, în loc de **Configurare RileyLink** din setările Omnipod, iar căutarea pornește automat.
```

```{note}
Pentru a trece la alt RileyLink (de exemplu un dispozitiv de rezervă), apăsați din nou **Asociați RileyLink** și selectați dispozitivul nou. Acesta îl înlocuiește pe cel asociat anterior. Nu trebuie să eliminați mai întâi dispozitivul vechi.
```

(OmnipodEros-activating-a-pod)=

### Activarea unei pompe

Înainte de a putea activa o pompă, asigurați-vă că RileyLink este asociat și că **Stare RileyLink** afișează **Conectat**. Butonul **Activați pompa** rămâne dezactivat până când RileyLink este gata.

*REAMINTIRE: Comunicarea cu pompa se realizează pe o rază limitată în timpul activării și al asocierii, din motive de siguranță și securitate. Înainte de asociere semnalul radio al pompei este mai slab, însă după ce acesta va fi asociat, acesta va opera la putere totală de semnal. În timpul acestor proceduri, asigurați-vă că pompa se află* [în imediata apropiere](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) *(la cel mult ~30 cm), dar nu deasupra RileyLink și nu chiar lângă el.*

01. Deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**) și apăsați **Activați pompa**.

    Dacă nu ați activat niciodată un profil, apare mai întâi pasul **Profil necesar**. Selectați profilul care se aplică la activare.

    > ![Activate_Pod_1](../images/omnipod/Activate_Pod_1.png) ![Activate_Pod_2](../images/omnipod/Activate_Pod_2.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Activați pompa** este un buton pe ecranul pompei Omnipod, nu în meniul **POD MGMT**.
    > ```

02. Este afișat ecranul **Umplere pompă**. Umpleți o pompă nouă cu suficientă insulină pentru 3 zile și așteptați două semnale sonore. Acestea înseamnă că a fost umplută cantitatea minimă de 80 de unități. Goliți complet seringa de umplere, chiar și după ce auziți cele două semnale sonore. Când calculați cantitatea totală de insulină de care aveți nevoie pentru 3 zile, vă rugăm să luați în considerare faptul că amorsarea pompei va utiliza 12 până la 15 unități. Nu scoateți încă capacul acului pompei.

    > ![Activate_Pod_3](../images/omnipod/Activate_Pod_3.png)
    > 
    > Asigurați-vă că pompa nouă și RileyLink se află în imediata apropiere una de cealaltă (la cel mult ~30 cm) și apăsați **Următor**.

03. **Selectați insulina** (apare doar dacă aveți configurată mai mult de o insulină): selectați insulina cu care umpleți pompa și apăsați **Următor**. După activare se aplică o schimbare de profil cu această insulină.

04. Pe ecranul **Inițializare pompă**, pompa va începe amorsarea (veți auzi un clic urmat de o serie de sunete ticăitoare pe măsură ce pompa se amorsează). Dacă RileyLink este în afara razei de comunicare a pompei care se activează, veți primi mesajul de eroare **Nu s-a primit răspuns de la pompă**. Dacă se întâmplă acest lucru, [apropiați RileyLink](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) (la cel mult ~30 cm) de pompă, dar nu deasupra ei și nu chiar lângă ea, și apăsați **Reîncercați**.

    > ![Activate_Pod_4](../images/omnipod/Activate_Pod_4.png) ![Activate_Pod_5](../images/omnipod/Activate_Pod_5.png)

05. Când amorsarea reușește, apare o bifă verde, iar butonul **Următor** devine activ. Apăsați **Următor**.

    > ![Activate_Pod_6](../images/omnipod/Activate_Pod_6.png)

06. **Locul de inserție** (apare doar dacă **Gestionați rotația locului de infuzare al pompei** este activat în [Rotație loc](#Aapsscreens-site-rotation)): selectați locul de pe corp unde plasați pompa și apăsați **Următor**.

07. Se afișează ecranul **Atașare pompă**. Pregătiți locul de infuzare pentru pompa nouă. Scoateți capacul de plastic al acului pompei și hârtia albă de protecție de pe adeziv, apoi aplicați pompa pe locul ales de pe corp. Dacă canula iese în afară, apăsați **Anulați** și aruncați pompa. Când ați terminat, apăsați **Următor**.

    > ![Activate_Pod_7](../images/omnipod/Activate_Pod_7.png)

08. Apare o fereastră de confirmare: „When you press OK, the cannula will be inserted” (Când apăsați OK, canula va fi inserată). **Apăsați OK DOAR dacă sunteți pregătit pentru inserarea canulei**.

    > ![Activate_Pod_8](../images/omnipod/Activate_Pod_8.png)

09. Pe ecranul **Inserare canulă**, poate dura ceva timp până când Omnipod răspunde și inserează canula (maximum 1-2 minute), așa că aveți răbdare.

    > Dacă RileyLink este în afara razei de comunicare a pompei care se activează, veți primi mesajul de eroare **Nu s-a primit răspuns de la pompă**. Dacă se întâmplă acest lucru, apropiați RileyLink (la cel mult ~30 cm) de pompă, dar nu deasupra ei și nu chiar lângă ea, și apăsați **Reîncercați**.
    > 
    > Dacă RileyLink este în afara razei de acțiune Bluetooth sau nu are conexiune activă la telefon, veți primi un mesaj de eroare **Niciun răspuns de la RileyLink**. Dacă se întâmplă acest lucru, apropiați RileyLink de telefon și apăsați **Reîncercați**.
    > 
    > *NOTĂ: Înainte de introducerea canulei, este o bună practică să strângeți pielea lângă punctul de inserție al canulei. Acest lucru asigură o inserare lină a acului și va reduce riscul de apariție a ocluziilor.*
    > 
    > ![Activate_Pod_9](../images/omnipod/Activate_Pod_9.png)
    > 
    > ![Activate_Pod_10](../images/omnipod/Activate_Pod_10.png) ![Activate_Pod_11](../images/omnipod/Activate_Pod_11.png)

10. Apare o bifă verde, iar butonul **Următor** devine activ după inserarea cu succes a canulei. Apăsați **Următor**.

    > ![Activate_Pod_12](../images/omnipod/Activate_Pod_12.png)

11. Se afișează ecranul **Pompă activată**. Verificați dacă canula a fost inserată corect și schimbați pompa dacă credeți că nu a fost. Apăsați **Finalizați**. Felicitări! Acum ați început o nouă sesiune activă de pompă.

    > ![Activate_Pod_13](../images/omnipod/Activate_Pod_13.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     Capturile de ecran din pașii 2-11 provin dintr-o versiune mai veche de **AAPS** și pot arăta diferit în **AAPS** 4. Pașii **Selectați insulina** și **Locul de inserție** nu sunt ilustrați.
    > ```

12. Reveniți la ecranul pompei Omnipod. Butonul **Activați pompa** este înlocuit de **Dezactivare pompă**, deoarece nu puteți activa o altă pompă fără a dezactiva mai întâi pompa activă.

    Ecranul pompei afișează acum informații despre pompa activă, inclusiv rata bazală curentă, nivelul rezervorului, insulina administrată, erorile și alertele pompei. Pentru mai multe detalii, vedeți secțiunea [Ecranul pompei Omnipod](#OmnipodEros-omnipod-pod-tab).

    ![Activate_Pod_14](../images/omnipod/Activate_Pod_14.png) ![Activate_Pod_15](../images/omnipod/Activate_Pod_15.png)

    ```{admonition} Older screenshot
    :class: note
    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 nu există meniul Administrare pompă: reveniți direct la ecranul pompei Omnipod, unde **Dezactivare pompă** înlocuiește **Activați pompa**.
    ```

```{note}
Dacă activarea a fost întreruptă după amorsare (de exemplu aplicația a fost închisă), apăsați din nou **Activați pompa**. Asistentul continuă de la pașii de inserare a canulei.
```

### Dezactivarea unei pompe

În condiții normale, durata de viață preconizată a unei pompe este de trei zile (72 de ore) și de încă 8 ore după avertismentul privind expirarea pompei, pentru un total de 80 de ore de utilizare totală a pompei.

Pentru a dezactiva o pompă (fie de la expirare, fie de la o defecțiune de pompă):

1. Deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**) și apăsați **Dezactivare pompă**.

   > ![Deactivate_Pod_1](../images/omnipod/Deactivate_Pod_1.png) ![Deactivate_Pod_2](../images/omnipod/Deactivate_Pod_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Dezactivare pompă** este un buton pe ecranul pompei Omnipod, nu în meniul **POD MGMT**.
   > ```

2. Pe ecranul **Dezactivare pompă**, asigurați-vă mai întâi că RileyLink se află în imediata apropiere a pompei, dar nu deasupra ei și nu chiar lângă ea. Apoi apăsați **Următor**. O fereastră întreabă *O pompă dezactivată nu poate fi folosită din nou. Dezactivați această pompă acum?* Apăsați **OK** pentru a începe dezactivarea pompei sau **Anulați** pentru a o păstra. Dezactivarea suspendă toată administrarea de insulină și nu poate fi anulată.

   > ![Deactivate_Pod_3](../images/omnipod/Deactivate_Pod_3.png)

3. Apare ecranul **Se dezactivează pompa**, iar pompa emite un semnal sonor de confirmare că dezactivarea a reușit.

   > ![Deactivate_Pod_4](../images/omnipod/Deactivate_Pod_4.png)
   > 
   > **DACĂ dezactivarea eșuează** și nu auziți semnalul sonor de confirmare, este posibil să primiți mesajul **Niciun răspuns de la RileyLink** sau **Nu s-a primit răspuns de la pompă**. Apăsați **Reîncercați** pentru a încerca din nou dezactivarea. Dacă dezactivarea continuă să eșueze, apăsați **Renunțați la pompă** și confirmați. **AAPS** uită apoi pompa. Administrarea insulinei **nu** a fost suspendată, așa că scoateți pompa de pe corp. Dacă pompa emite o alarmă sonoră continuă, este posibil să trebuiască s-o opriți manual (cu un ac sau cu o agrafă de birou), deoarece **Renunțați la pompă** nu o oprește.
   > 
   > > ![Deactivate_Pod_5](../images/omnipod/Deactivate_Pod_5.png)  ![Deactivate_Pod_6](../images/omnipod/Deactivate_Pod_6.png)

4. Când dezactivarea reușește, apare o bifă verde. Apăsați **Următor** pentru a afișa ecranul **Pompă dezactivată**. Acum puteți să dați jos pompa deoarece sesiunea activă a fost dezactivată.

   > ![Deactivate_Pod_7](../images/omnipod/Deactivate_Pod_7.png)

5. Apăsați **Finalizați** pentru a reveni la ecranul pompei Omnipod.

   > ![Deactivate_Pod_8](../images/omnipod/Deactivate_Pod_8.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran din pașii 2-5 provin dintr-o versiune mai veche de **AAPS** și pot arăta diferit în **AAPS** 4.
   > ```

6. Pe ecranul pompei Omnipod, verificați dacă **Stare RileyLink** afișează **Conectat** și **Stare pompă** afișează **Nicio pompă activă**.

   > ![Deactivate_Pod_9](../images/omnipod/Deactivate_Pod_9.png)  ![Deactivate_Pod_10](../images/omnipod/Deactivate_Pod_10.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Finalizați** vă readuce direct la ecranul pompei Omnipod; nu există meniul Administrare pompă și nici fila **Omnipod (POD)**.
   > ```

### Suspendarea și reluarea administrării insulinei

Procesul de mai jos arată cum suspendați și reluați administrarea insulinei.

*NOTĂ - dacă nu vedeți butonul **Suspendați***, acesta este ascuns în mod implicit. Activați **Afișați butonul Suspendare administrare pe ecranul pompei** în [setările Omnipod](#OmnipodEros-omnipod-settings), la **Altele**.

#### Suspendarea administrării insulinei

Folosiți această comandă pentru a pune pompa activă într-o stare suspendată. În această stare de suspendare, pompa nu va mai administra deloc insulină. Această comandă imită funcția de suspendare pe care telecomanda Omnipod originală o transmite unei pompe active.

1. Deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**) și apăsați **Suspendați**. Comanda de suspendare este trimisă prin RileyLink către pompa activă.

2. Când pompa a suspendat toată administrarea de insulină, **Stare pompă** afișează **Suspendat**, iar butonul **Suspendați** este înlocuit de **Reluați administrarea**.

   > ![Suspend_Insulin_Delivery_1](../images/omnipod/Suspend_Insulin_Delivery_1.png) ![Suspend_Insulin_Delivery_2](../images/omnipod/Suspend_Insulin_Delivery_2.png)
   > 
   > ![Suspend_Insulin_Delivery_3](../images/omnipod/Suspend_Insulin_Delivery_3.png)
   > 
   > ![Suspend_Insulin_Delivery_4](../images/omnipod/Suspend_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 acești pași se desfășoară pe ecranul pompei Omnipod, nu în fila **Omnipod (POD)**, iar rezultatul apare în **Stare pompă**.
   > ```

Dacă comanda eșuează, o fereastră **Avertisment** afișează „Suspendarea administrării a eșuat” împreună cu motivul. Verificați conexiunea RileyLink și încercați din nou.

#### Reluarea administrării de insulină

Utilizați această comandă pentru a instrui pompa activă, aflată în prezent în suspendare, pentru a relua administrarea insulinei. După ce comanda a fost procesată cu succes, insulina va relua administrarea normală folosind rata bazală curentă pe baza timpului curent din profilul bazal activ. Pompa va accepta din nou comenzi pentru bolus, RBT, și SMB.

1. Deschideți ecranul pompei Omnipod și verificați dacă **Stare pompă** afișează **Suspendat**. Apăsați **Reluați administrarea**.

2. Când comanda reușește, **Stare pompă** afișează din nou **Rulează**, iar butonul **Reluați administrarea** dispare (butonul **Suspendați** apare din nou dacă l-ați activat).

   > ![Resume_Insulin_Delivery_1](../images/omnipod/Resume_Insulin_Delivery_1.png) ![Resume_Insulin_Delivery_2](../images/omnipod/Resume_Insulin_Delivery_2.png)
   > 
   > ![Resume_Insulin_Delivery_3](../images/omnipod/Resume_Insulin_Delivery_3.png)
   > 
   > ![Resume_Insulin_Delivery_4](../images/omnipod/Resume_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 acești pași se desfășoară pe ecranul pompei Omnipod, nu în fila **Omnipod (POD)**, iar rezultatul apare în **Stare pompă**.
   > ```

Dacă comanda eșuează, o fereastră **Avertisment** afișează „Nu s-a reușit reluarea administrării” împreună cu motivul. Verificați conexiunea RileyLink și încercați din nou.

### Oprirea alertelor pompei

*NOTĂ - Butonul **Opriți alertele** apare pe ecranul pompei Omnipod doar cât timp pompa are o alertă activă (de exemplu alerta de expirare a pompei sau de rezervor aproape gol) și doar dacă **Opriți automat alertele pompei** este dezactivat.*

Procesul de mai jos arată cum opriți semnalele sonore ale pompei care încep când pompa atinge timpul de avertizare dinaintea expirării. Acest timp de avertizare se stabilește cu **Alertă cu câteva ore înainte de oprire (80 de ore)** în setările **Alerte** Omnipod. Durata maximă de viață a unei pompe este de 80 de ore (3 zile 8 ore), cu toate acestea, Insulet recomandă să nu fie depășită limita de 72 de ore (3 zile).

*NOTĂ - Dacă ați activat **Opriți automat alertele pompei** în setările **Alerte** Omnipod, **AAPS** oprește alerta automat la următoarea comunicare cu pompa și NU trebuie să o faceți manual.*

1. Când se atinge timpul de avertizare, pompa emite semnale sonore pentru a vă anunța că va expira în curând și trebuie schimbată. Pe ecranul pompei Omnipod, **Pompa expiră** afișează ora exactă la care expiră pompa (72 de ore după activare); devine **galben** cu 4 ore înainte. **Oprire definitivă pompă** afișează momentul în care pompa nu mai administrează insulină. **Alerte active ale pompei** afișează **Pompa va expira în curând**, iar butonul **Opriți alertele** apare. **AAPS** afișează de asemenea o notificare despre expirarea apropiată a pompei.

   > ![Acknowledge_Alerts_1](../images/omnipod/Acknowledge_Alerts_1.png) ![Acknowledge_Alerts_2](../images/omnipod/Acknowledge_Alerts_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 butonul **ACK ALERTS** se numește **Opriți alertele** și se află pe ecranul pompei Omnipod.
   > ```

2. Apăsați **Opriți alertele**. RileyLink trimite pompei comanda de a opri semnalele sonore de avertizare privind expirarea.

   > ![Acknowledge_Alerts_3](../images/omnipod/Acknowledge_Alerts_3.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4 butonul se numește **Opriți alertele**.
   > ```

3. Când alertele sunt oprite, pompa emite două semnale sonore. **Alerte active ale pompei** nu mai afișează avertizarea, butonul **Opriți alertele** dispare, iar pompa încetează semnalele sonore de avertizare privind expirarea.

   > ![Acknowledge_Alerts_4](../images/omnipod/Acknowledge_Alerts_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4 rezultatul apare pe ecranul pompei Omnipod: avertizarea dispare din **Alerte active ale pompei**.
   > ```

Dacă comanda eșuează (de exemplu RileyLink este în afara razei de comunicare a pompei), o fereastră **Avertisment** afișează „A eșuat oprirea alertelor” împreună cu motivul. Apropiați RileyLink de pompă și încercați din nou.

![Acknowledge_Alerts_5](../images/omnipod/Acknowledge_Alerts_5.png)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, fereastra **Avertisment** afișează „A eșuat oprirea alertelor” împreună cu motivul.
```

(OmnipodEros-view-pod-history)=

### Vedeți istoricul pompei

Această secțiune vă arată cum să examinați istoricul pompelor active și să filtrați după diferite categorii de acțiune. Instrumentul de istoric pompă vă permite să vizualizați acțiunile și rezultatele angajate față de pompa activă în timpul vieții sale de trei zile (72-80 de ore).

Această caracteristică este utilă pentru verificarea bolusurilor, a RBT, a modificărilor bazale care au fost făcute, dar este posibil să nu fiți sigur dacă acestea au fost finalizate. Restul categoriilor sunt utile în general pentru depanarea problemelor și determinarea ordinii evenimentelor care au avut loc până la un eșec.

*NOTĂ:* Comenzile **nesigure** vor apărea în istoricul pompei, dar din cauza naturii lor nu le puteți garanta exactitatea.

1. Deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**) și apăsați **Istoric pompă**.

   > ![Pod_History_1](../images/omnipod/Pod_History_1.png) ![Pod_History_2](../images/omnipod/Pod_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Istoric pompă** este un buton pe ecranul pompei Omnipod, nu în meniul **POD MGMT**.
   > ```

2. Ecranul **Istoric pompă** listează toate acțiunile pompei și rezultatele lor, cele mai recente primele, grupate pe zile. În mod implicit este selectat **Toate**. Apăsați unul dintre butoanele de filtrare din partea de sus pentru a afișa doar o categorie. Folosiți săgeata înapoi din stânga sus pentru a reveni la ecranul pompei Omnipod.

   > ![Ecranul Istoric pompă cu butoanele de filtrare](../images/omnipod/Pod_History_3.png)

   > ![Pod_History_4](../images/omnipod/Pod_History_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    A doua captură de ecran provine dintr-o versiune mai veche de **AAPS** și poate arăta diferit în **AAPS** 4.
   > ```

### Vizualizați setările și istoricul RileyLink

Ecranul **Statistici RileyLink** afișează setările RileyLink și ale pompei active, precum și istoricul comunicării ambelor. Are două file: **Setări** și **Istoric**.

Butonul **Statistici RileyLink** este ascuns în mod implicit. Pentru a-l afișa pe ecranul pompei Omnipod, activați **Afișați butonul Statistici RileyLink în meniul Administrare pompă** în [setările Omnipod](#OmnipodEros-omnipod-settings), la **Altele**.

#### Restabiliți manual comunicarea Bluetooth a dispozitivului de comunicare cu pompă

Dacă dispozitivul de comunicare cu pompa a fost o vreme în afara razei Bluetooth a telefonului, **Stare RileyLink** poate raporta **RileyLink inaccesibil** pe ecranul pompei Omnipod. În mod normal, **AAPS** se reconectează singur când dispozitivul revine în rază. Dacă nu se întâmplă acest lucru:

1. Asigurați-vă că RileyLink este pornit, încărcat și aproape de telefon.

2. Pe ecranul pompei Omnipod, apăsați **Resetați RileyLink**. Un mesaj confirmă **Configurația RileyLink resetată**. Vedeți [notele despre Resetați RileyLink](#OmnipodEros-reset-rileylink-config-notes) de mai jos.

3. Dacă conexiunea **Bluetooth** nu se restabilește, încercați să **dezactivați ** manual și apoi înapoi **să activați** funcția Bluetooth de pe telefonul dumneavoastră.

4. Dacă tot nu se reconectează, apăsați **Asociați RileyLink** și selectați din nou RileyLink.

5. După o reconectare reușită, **Stare RileyLink** afișează **Conectat**. Puteți verifica și **Starea conexiunii** în fila **Setări** a ecranului **Statistici RileyLink**. Felicitări, ați reconectat dispozitivul de comunicare cu pompa configurat la AAPS!

![RileyLink_Bluetooth_Reset_1](../images/omnipod/RileyLink_Bluetooth_Reset_1.png) ![RileyLink_Bluetooth_Reset_2](../images/omnipod/RileyLink_Bluetooth_Reset_2.png)

![RileyLink_Bluetooth_Reset_3](../images/omnipod/RileyLink_Bluetooth_Reset_3.png)

![RileyLink_Bluetooth_Reset_4](../images/omnipod/RileyLink_Bluetooth_Reset_4.png)

![RileyLink_Bluetooth_Reset_5](../images/omnipod/RileyLink_Bluetooth_Reset_5.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 vă reconectați cu **Resetați RileyLink** sau **Asociați RileyLink** de pe ecranul pompei Omnipod, nu cu butonul de reîmprospătare de pe ecranul Setări RileyLink.
```

#### Setări ale dispozitivului de comunicare cu pompă și ale pompei active

Acest ecran afișează informații și starea atât pentru dispozitivul de comunicare cu pompa asociat în prezent, cât și pentru pompa Omnipod Eros activă în prezent. Informațiile se actualizează automat.

1. Deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**) și apăsați **Statistici RileyLink**. Fila **Setări** afișează **RileyLink**-ul asociat în prezent și pompa activă (**Dispozitiv**).

   > ![RileyLink_Statistics_Settings_1](../images/omnipod/RileyLink_Statistics_Settings_1.png) ![RileyLink_Statistics_Settings_2](../images/omnipod/RileyLink_Statistics_Settings_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Statistici RileyLink** este un buton pe ecranul pompei Omnipod, nu în meniul **POD MGMT**.
   > ```

   > ![RileyLink_Statistics_Settings_3](../images/omnipod/RileyLink_Statistics_Settings_3.png)

##### Câmpurile RileyLink

> - **Adresă:** Adresa MAC a dispozitivului de comunicare cu pompa asociat.
> - **Nume:** Numele Bluetooth al dispozitivului de comunicare cu pompa asociat.
> - **Nivel baterie:** Nivelul curent al bateriei dispozitivului de comunicare cu pompa conectat. Apare doar când **Afișați nivel baterie raportat de OrangeLink/EmaLink/DiaLink** este activat.
> - **Stare conexiune**: Starea curentă a legăturii Bluetooth între dispozitivul de comunicare cu pompa și telefonul pe care rulează AAPS.
> - **Eroare conexiune:** Dacă există o eroare la conexiunea Bluetooth a dispozitivului de comunicare cu pompa, detaliile sunt afișate aici.
> - **Versiune Firmware:** Versiunea de firmware instalată pe dispozitivul de comunicare cu pompa conectat în prezent.

##### Câmpurile dispozitivului - cu o pompă activă

> - **Tip dispozitiv:** Tipul dispozitivului care comunică cu dispozitivul de comunicare cu pompa (Omnipod (Eros)).
> - **Model dispozitiv configurat:** Modelul dispozitivului configurat să comunice cu dispozitivul de comunicare cu pompa.
> - **Model dispozitiv conectat:** Modelul dispozitivului care comunică în prezent cu dispozitivul de comunicare cu pompa.
> - **Număr de serie pompă:** Numărul de serie al pompei activate în prezent.
> - **Frecvență pompă:** Frecvența radio folosită pentru comunicarea cu pompa.
> - **Ultima frecvență utilizată:** Ultima frecvență radio cunoscută folosită de pompă pentru a comunica cu dispozitivul de comunicare cu pompa.
> - **Ultima conexiune cu dispozitivul:** Data și ora ultimului contact al pompei cu dispozitivul de comunicare cu pompa.

(omnipod-eros-rileylink-and-active-pod-history)=
#### RileyLink și istoricul pompei active

Această filă listează, cele mai recente primele, fiecare stare sau acțiune a RileyLink sau a pompei conectate în prezent. Istoricul este disponibil doar pentru pompa activă în prezent. După schimbarea pompei, acest istoric este șters și sunt înregistrate și afișate doar evenimentele noii pompe activate.

1. Deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**), apăsați **Statistici RileyLink** și apoi apăsați fila **Istoric**.

   > ![RileyLink_Statistics_History_1](../images/omnipod/RileyLink_Statistics_History_1.png) ![RileyLink_Statistics_History_2](../images/omnipod/RileyLink_Statistics_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Statistici RileyLink** este un buton pe ecranul pompei Omnipod, nu în meniul **POD MGMT**.
   > ```

   > ![RileyLink_Statistics_History_3](../images/omnipod/RileyLink_Statistics_History_3.png)

##### Câmpuri

Fiecare intrare afișează:

> - **Dispozitiv:** Dispozitivul la care se referă acțiunea sau starea.
> - **Timp:** Ora evenimentului.
> - **Stare sau acțiune:** Starea dispozitivului sau acțiunea efectuată de acesta.

(OmnipodEros-omnipod-pod-tab)=

## Ecranul pompei Omnipod

Mai jos este o explicație a câmpurilor de stare și a butoanelor de pe **ecranul pompei Omnipod** (**Gestionați** > **Pompă**, sau **Configurație** > **Pompă** > **Deschideți modulul**).

Pictograma roată dințată din dreapta sus deschide [setările Omnipod](#OmnipodEros-omnipod-settings).

*NOTĂ: Dacă un câmp de stare afișează (uncertain), apăsați **Actualizați** pentru a reîmprospăta starea pompei și a șterge mesajul.*

![Ecranul pompei Omnipod](../images/v4/Pumps/omnipod_pump_screen.png)

![Omnipod_Tab](../images/omnipod/Omnipod_Tab.png)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**, în care acest ecran era fila **Omnipod (POD)**. În **AAPS** 4 este ecranul pompei Omnipod, iar unele nume de câmpuri și butoane diferă.
```

### Câmpuri

- **Stare RileyLink:** Afișează starea curentă a conexiunii RileyLink. Erorile sunt afișate cu roșu.

- *Nepornit* - niciun RileyLink nu este asociat încă sau conexiunea nu a pornit.
- *RileyLink inaccesibil* - dispozitivul de comunicare cu pompa fie nu se află în raza Bluetooth a telefonului, fie este oprit, fie are o defecțiune care împiedică comunicarea Bluetooth.
- *RileyLink este gata* - dispozitivul de comunicare cu pompa este pornit și inițializează activ conexiunea Bluetooth.
- *Conectat* - dispozitivul de comunicare cu pompa este pornit, conectat și capabil să comunice prin Bluetooth.

- **ID unic:** Afișează adresa pompei active.

- **Număr LOT:** Afișează numărul LOT al pompei active.

- **Număr de secvență:** Afișează numărul de serie (TID) al pompei.

- **Versiune Firmware:** Afișează versiunea de firmware a pompei active.

- **Timp pompă:** Afișează ora curentă din pompa activă. Este evidențiat când diferă de ora telefonului cu mai mult de 5 minute.

- **Pompa expiră:** Afișează data și ora la care va expira pompa activă. Textul devine galben în ultimele 4 ore dinaintea acestei ore. Nu devine niciodată roșu, deoarece pompa continuă să administreze insulină și după aceasta.

- **Oprire definitivă pompă:** Afișează sfârșitul perioadei de grație a pompei (8 ore după **Pompa expiră**, pentru o durată maximă de viață a pompei de 80 de ore). Textul devine galben când începe perioada de grație (la **Pompa expiră**) și roșu în ultimele 4 ore dinaintea opririi definitive. În timpul perioadei de grație afișează și timpul rămas, de exemplu *(17m remaining)*. La oprirea definitivă pompa nu mai administrează insulină și trebuie schimbată.

- **Stare pompă:** Afișează starea pompei active (de exemplu **Nicio pompă activă**, **Rulează** sau **Suspendat**).

- **Ultima conexiune:** Afișează ultima dată când s-a realizat comunicarea cu pompa activă. Textul devine roșu când [pragul pompă inaccesibilă](#OmnipodEros-troubleshooting) este depășit.

- *Acum câteva momente* - cu mai puțin de 20 de secunde în urmă.
- *Mai puțin de un minut în urmă* - cu mai mult de 20 de secunde, dar mai puțin de 60 de secunde în urmă.
- *1 minut în urmă* - cu mai mult de 60 de secunde, dar mai puțin de 120 de secunde (2 minute) în urmă
- *XX minute în urmă* - mai mult de 2 minute în urmă așa cum este definit de valoarea XX

- **Ultimul bolus:** Afișează doza ultimului bolus trimis pompei active și, între paranteze, cât timp a trecut de când a fost emis.

- **Rată bazală implicită:** Afișează rata bazală programată pentru ora curentă din profilul ratei bazale.

- **Rată bazală temporară:** Apare doar cât timp rulează o rată bazală temporară. O afișează în următorul format:

- Unități / oră @ ora la care a fost emisă RBT (minute rulate / total minute pentru care RBT va fi rulată)
- *Exemplu:* 0.00U/h @18:25 ( 90/120 minute)

- **Rezervor:** Afișează **Peste 50 U rămase** când în rezervor au rămas mai mult de 50 de unități. Sub această valoare este afișat numărul aproximativ de unități. Textul devine roșu sub pragul de rezervor aproape gol stabilit în [setările Alerte](#OmnipodEros-omnipod-settings).

- **Total administrat:** Afișează numărul total de unități de insulină administrate din rezervor. *Rețineți că aceasta este o aproximare deoarece amorsarea și umplerea pompei nu este un proces exact.*

- **Alerte active ale pompei:** Rezervat pentru alertele care rulează în prezent pe pompa activă. Folosit în mod normal atunci când expirarea pompei a trecut de 72 de ore și sunt rulate alerte sonore native.

- **Erori:** Afișează ultima eroare întâlnită (afișată cu roșu). Revizuiți [Istoricul de pompă](#OmnipodEros-view-pod-history), [Istoricul RileyLink](#omnipod-eros-rileylink-and-active-pod-history) și fișierele de jurnal pentru erorile din urmă și informații mai detaliate.

### Butoane

Butoanele din partea de jos a ecranului pompei se schimbă în funcție de situație. Butoanele care nu pot fi folosite momentan sunt estompate, de exemplu cât timp RileyLink nu este conectat.

**Butoane pentru starea pompei** (apar când o pompă este activă):

- **Actualizați:** Trimite o comandă de reîmprospătare pompei active pentru a-i actualiza starea. Folosiți-l pentru a reîmprospăta starea pompei și a șterge câmpurile de stare care conțin textul (uncertain). Vedeți secțiunea [Depanare](#OmnipodEros-troubleshooting) de mai jos pentru informaţii suplimentare.

  ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 este un buton text numit **Actualizați** pe ecranul pompei Omnipod.
  ```

- **Opriți alertele:** Oprește semnalele sonore și notificările de expirare a pompei și de rezervor aproape gol. Apare doar când pompa are o alertă activă și **Opriți automat alertele pompei** este dezactivat. După ce alertele sunt oprite, butonul dispare.

  ![ack_alerts](../images/omnipod/ICONS/omnipod_overview_ack_alerts.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 acest buton se numește **Opriți alertele**.
  ```

- **Setați ora:** Actualizează ora de pe pompă cu ora curentă a telefonului dumneavoastră. Apare doar când ora de pe pompă diferă de ora telefonului cu mai mult de 5 minute.

  ![set_time](../images/omnipod/ICONS/omnipod_overview_set_time.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 este un buton text numit **Setați ora** pe ecranul pompei Omnipod.
  ```

- **Suspendați:** Suspendă administrarea insulinei pe pompa activă. Afișat doar dacă este activat în setări (**Afișați butonul Suspendare administrare pe ecranul pompei**).

  ![suspend](../images/omnipod/ICONS/omnipod_overview_suspend.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 este un buton text numit **Suspendați** pe ecranul pompei Omnipod.
  ```

- **Reluați administrarea:** Reia administrarea insulinei pe pompa activă, aflată în prezent în suspendare. Apare doar cât timp pompa este suspendată.

  ![resume](../images/omnipod/ICONS/omnipod_overview_resume.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 este un buton text numit **Reluați administrarea** pe ecranul pompei Omnipod.
  ```

**Butoane pentru administrarea pompei și a RileyLink:**

![Omnipod_Tab_Pod_Management](../images/omnipod/Omnipod_Tab_Pod_Management.png)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4 nu există meniul Administrare pompă: aceste acțiuni sunt butoane direct pe ecranul pompei Omnipod.
```

- **Activați pompa:** Amorsează și activează o pompă nouă. Este afișat când nu este activă nicio pompă. Este activ doar când RileyLink este conectat.

  ![activați_pompa](../images/omnipod/ICONS/omnipod_overview_pod_management_activate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Activați pompa** este un buton pe ecranul pompei Omnipod, nu în meniul Administrare pompă.
  ```

- **Dezactivare pompă:** Dezactivează pompa activă în prezent. Apare imediat ce o pompă este asociată, inclusiv când o activare s-a oprit la jumătate (de exemplu pentru că pompa a avut o defecțiune în timpul activării). Este activ doar când RileyLink este conectat. **AAPS** vă cere să confirmați înainte de a dezactiva pompa.

- Utilizați această comandă pentru a dezactiva o pompă ce emite un semnal sonor încontinuu (eroare 49).
- Dacă dezactivarea eșuează, asistentul de dezactivare oferă opțiunea **Renunțați la pompă**.

  ![deactivate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_deactivate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Dezactivare pompă** este un buton pe ecranul pompei Omnipod, nu în meniul Administrare pompă.
  ```

- **Redați semnalul sonor de test:** Redă un singur semnal sonor de test pe pompă când este apăsat. Apare când o pompă este asociată.

  ![play_test_beep](../images/omnipod/ICONS/omnipod_overview_pod_management_play_test_beep.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Redați semnalul sonor de test** este un buton pe ecranul pompei Omnipod, nu în meniul Administrare pompă.
  ```

- **Istoric pompă:** Afișează istoricul activității pompei active. Vedeți [Vizualizarea istoricului pompei](#OmnipodEros-view-pod-history).

  ![pod_history](../images/omnipod/ICONS/omnipod_overview_pod_management_pod_history.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Istoric pompă** este un buton pe ecranul pompei Omnipod, nu în meniul Administrare pompă.
  ```

- **Asociați RileyLink:** Caută dispozitivul de comunicare cu pompa și îl asociază. Vedeți [Configurare RileyLink](#OmnipodEros-rileylink-setup).

- **Statistici RileyLink:** Deschide ecranul Statistici RileyLink, cu două file. Apare doar dacă este activat în setări (**Afișați butonul Statistici RileyLink în meniul Administrare pompă**).

- **Setări** - afișați informații despre setările dispozitivului RileyLink și ale pompei active
- **Istoric** - afișați istoricul de comunicare ale dispozitivului RileyLink și ale pompei

  ![rileylink_stats](../images/omnipod/ICONS/omnipod_overview_pod_management_rileylink_stats.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Statistici RileyLink** este un buton pe ecranul pompei Omnipod, nu în meniul Administrare pompă.
  ```

- **Resetați RileyLink:** Resetează configurația dispozitivului de comunicare cu pompa conectat în prezent. Când începe comunicarea, anumite date sunt trimise către RileyLink și setate în acesta:

- Se setează registrele de memorie
- Se setează protocoalele de comunicare
- Se setează frecvența radio reglată
  > 
  > Vedeți [notele suplimentare](#OmnipodEros-reset-rileylink-config-notes) de mai jos.

  ![reset_rileylink_config](../images/omnipod/ICONS/omnipod_overview_pod_management_reset_rileylink_config.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 acest buton se numește **Resetați RileyLink** și se află pe ecranul pompei Omnipod.
  ```

- **Renunțați la pompă:** Elimină starea unei pompe care nu răspunde, după o confirmare. Apare doar când o pompă a fost pornită, dar nu este complet asociată, deoarece dezactivarea corectă nu mai este posibilă:

- O pompă **nu este pe deplin asociată** şi astfel ignoră comenzile de dezactivare.
- O **pompă s-a blocat** în timpul procesului de asociere, între pași.
- O pompă **pur și simplu nu se asociază deloc.**
  > 
  > După ce renunțați la o pompă, **AAPS** nu mai poate comunica cu ea. Scoateți pompa de pe corp.

  ![discard_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_discard_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, **Renunțați la pompă** este un buton pe ecranul pompei Omnipod, nu în meniul Administrare pompă.
  ```

(OmnipodEros-reset-rileylink-config-notes)=

#### *Note despre Resetați RileyLink*

- Utilizarea primară a acestei funcții este atunci când dispozitivul activ de comunicare cu pompa nu răspunde și comunicarea este într-o stare blocată.
- Dacă dispozitivul de comunicare cu pompa este oprit și apoi pornit din nou, apăsați **Resetați RileyLink** pentru ca aceşti parametri de comunicare să fie setați din nou în dispozitivul de comunicare cu pompa.
- Dacă acest lucru nu este făcut, atunci AAPS va trebui să fie repornit după ce dispozitivul de comunicare cu pompa este repornit.
- Acest buton **NU** trebuie apăsat când treceți de la un dispozitiv de comunicare cu pompa la altul.

(OmnipodEros-omnipod-settings)=

## Setări Omnipod

Pentru a deschide setările driverului Omnipod, puteți:

- apăsa pictograma roată dințată din dreapta sus a ecranului pompei Omnipod (**Gestionați** > **Pompă**), sau
- deschide **meniul** din stânga sus (☰) > **Configurație** > **Pompă** și apăsa **Setări** pe cardul **Omnipod Eros**.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4 deschideți setările cu **Setări** de pe cardul **Omnipod Eros** sau cu pictograma roată dințată de pe ecranul pompei Omnipod, nu cu roata dințată din **Configurație** sau cu meniul cu 3 puncte.
```

Setările sunt grupate așa cum este listat mai jos. Apăsați un grup pentru a-l extinde. Majoritatea intrărilor sunt comutatoare pe care le puteți activa sau dezactiva:

![Setările driverului Omnipod](../images/v4/Pumps/omnipod_settings.png)

*NOTĂ: Un asterisc (\*) indică valoarea implicită pentru o setare activată.*

### RileyLink

Setări pentru dispozitivul de comunicare cu pompa. Asociați dispozitivul propriu-zis cu butonul **Asociați RileyLink** de pe ecranul pompei (vedeți [Configurare RileyLink](#OmnipodEros-rileylink-setup)).

- **Folosiți scanarea:** Scanează înainte de conectarea la OrangeLink. Acest lucru poate îmbunătăți conexiunile. Poate fi folosit și cu alte clone RileyLink, dacă este necesar.

- **Afișați nivel baterie raportat de OrangeLink/EmaLink/DiaLink:** Raportează nivelul real al bateriei OrangeLink/EmaLink/DiaLink. Este **recomandat cu insistență** ca toți utilizatorii de OrangeLink/EmaLink/DiaLink să activeze această setare.

- NU funcționează cu dispozitivul RileyLink original.
- Este posibil să nu funcționeze cu dispozitivele alternative RileyLink.
- Activat - Raportează nivelul bateriei curente pentru dispozitivele acceptate de comunicare cu pompa.
- Dezactivat - Raportează o valoare de n/a.

- **Activați jurnalizare pentru schimbarea bateriei în Acțiuni:** Disponibil doar când setarea de raportare a bateriei de mai sus este activată. Unele dispozitive de comunicare cu pompa pot folosi baterii obișnuite pe care le puteți schimba. Cu această setare activată, puteți înregistra o intrare în [careportal](#aaps-screens-careportal) **Schimbare baterie pompă** pentru a nota schimbarea și a reseta vechimea bateriei.

### Semnale sonore de confirmare

Furnizează semnale sonore de confirmare de la pompă pentru administrarea și modificările de bolus, bazală, SMB și RBT.

- **\*Semnal sonor pentru bolus activat:** Activați sau dezactivați semnalele sonore de confirmare atunci când este administrat un bolus.
- **Semnal sonor pentru bazală activat:** Activați sau dezactivați semnalele sonore de confirmare atunci când se setează o nouă rată bazală, se anulează rata bazală activă sau se modifică rata bazală curentă.
- **\*Semnal sonor pentru SMB activat:** Activați sau dezactivați semnalele sonore de confirmare atunci când este administrat un SMB.
- **Semnale sonore RBT:** Activează sau dezactivează mesajele de confirmare atunci când o RBT este setată sau anulată.

### Alerte

Furnizează alerte AAPS și anunțuri Nightscout pentru expirarea pompei, oprirea pompei și rezervorul scăzut, pe baza pragului definit în unități.

*Țineți cont că o notificare AAPS va fi emisă ÎNTOTDEAUNA pentru orice alertă după comunicarea inițială cu pompa de când alerta a fost declanșată. Închiderea notificării NU oprește alerta, DECÂT dacă **Opriți automat alertele pompei** este activat. Pentru a opri alerta MANUAL, deschideți ecranul pompei Omnipod și apăsați **Opriți alertele**.*

- **\*Memento de expirare activat:** Când este activat, pompa emite semnale sonore când se atinge timpul stabilit mai jos.
- **Alertă cu câteva ore înainte de oprire (80 de ore):** Numărul de ore înainte de oprirea pompei (80 de ore după activare) la care se declanșează memento-ul de expirare (1 până la 8 ore, implicit 8).
- **\*Alertă rezervor aproape gol activată:** Activați sau dezactivați o alertă atunci când în pompă se atinge limita de rezervor scăzut definită în câmpul Număr unități.
- **Număr unități:** Numărul de unități la care se declanșează alerta de rezervor aproape gol al pompei (5 până la 50, implicit 20).
- **Opriți automat alertele pompei:** Când este activat, se emite totuși o notificare, dar alerta este oprită automat la următoarea comunicare cu pompa după începerea alertei.

### Notificări

Oferă notificări AAPS și alerte sonore de telefon atunci când nu este sigur dacă evenimentele de tip RBT, SMB sau bolus au avut succes.

*NOTĂ: Acestea sunt doar notificări, nu sunt emise alerte sonore.*

- **\*Sunet pentru notificări TBR incerte activat:** Activați sau dezactivați această setare pentru a declanșa o alertă sonoră și o notificare vizuală atunci când AAPS nu este sigur dacă o TBR a fost setată cu succes.
- **\*Sunet pentru notificările SMB incerte activat:** Activați sau dezactivați această setare pentru a declanșa o alertă sonoră și o notificare vizuală atunci când AAPS nu este sigur dacă un SMB a fost administrat cu succes.
- **\*Sunet activat pentru notificări bolus incert:** Activați sau dezactivați această setare pentru a declanșa o alertă sonoră și o notificare vizuală atunci când AAPS nu este sigur dacă un bolus a fost administrat cu succes.

### Altele

Oferă setări avansate pentru a ajuta depanarea.

- **Afișați butonul Suspendare administrare pe ecranul pompei:** Ascunde sau afișează butonul **Suspendați** pe ecranul pompei Omnipod.
- **Afișați butonul Jurnal Puls în meniul Administrare pompă:** Această setare este încă listată, dar versiunea curentă a ecranului pompei nu are un buton **Jurnal Puls**.

- **Afișați butonul Statistici RileyLink în meniul Administrare pompă:** Ascunde sau afișează butonul **Statistici RileyLink** pe ecranul pompei Omnipod.
- **\*Detectare oră de vară/fus orar activată:** Permite detectarea automată a schimbărilor de fus orar dacă telefonul este folosit într-o zonă în care se aplică ora de vară.

### Schimbarea sau eliminarea unui dispozitiv activ de comunicare cu pompa (RileyLink)

Deoarece sunt disponibile multe modele alternative la RileyLink-ul original (cum ar fi OrangeLink sau EmaLink) sau este nevoie de mai multe dispozitive de comunicare cu pompa identice sau de rezervă, este posibil să trebuiască să treceți la alt dispozitiv.

Pentru a trece la alt dispozitiv, deschideți ecranul pompei Omnipod (**Gestionați** > **Pompă**), apăsați **Asociați RileyLink** și selectați dispozitivul nou, așa cum este descris în [Configurare RileyLink](#OmnipodEros-rileylink-setup). Dispozitivul nou îl înlocuiește pe cel asociat anterior.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_Add_1](../images/omnipod/RileyLink_Setup_Add_1.png)

![RileyLink_Setup_Add_2](../images/omnipod/RileyLink_Setup_Add_2.png)

![RileyLink_Setup_Add_3](../images/omnipod/RileyLink_Setup_Add_3.png) ![RileyLink_Setup_Add_4](../images/omnipod/RileyLink_Setup_Add_4.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 adăugați un dispozitiv cu **Asociați RileyLink** de pe ecranul pompei Omnipod, nu cu **Configurare RileyLink** din setările Omnipod, iar căutarea pornește automat.
```

Nu există un buton separat pentru eliminarea unui dispozitiv asociat. Dacă nu mai folosiți un RileyLink, asociați pur și simplu cel nou când aveți nevoie de el.

![RileyLink_Setup_Remove_1](../images/omnipod/RileyLink_Setup_Remove_1.png)

![RileyLink_Setup_Remove_2](../images/omnipod/RileyLink_Setup_Remove_2.png)

![RileyLink_Setup_Remove_3](../images/omnipod/RileyLink_Setup_Remove_3.png)

![RileyLink_Setup_Remove_4](../images/omnipod/RileyLink_Setup_Remove_4.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4 nu există butonul **Eliminați**: asocierea unui RileyLink nou îl înlocuiește pe cel anterior.
```

## Rândul de stare și careportal

Există câteva aspecte specifice modului în care pompa Omnipod diferă de pompele cu tub, mai ales după aplicarea unei pompe noi.

Vechimea **insulinei** și a **canulei** din [rândul de stare](#screens-sensor-level-battery) al ecranului principal sunt **resetate** la 0 zile și 0 ore **după fiecare schimbare a pompei**. Asta se face datorită modului în care pompa Omnipod este construită și funcționează. **Bateria pompei** și **rezervorul de insulină** sunt integrate înăuntrul fiecărei pompe. Deoarece pompa inserează canula direct în piele, la locul unde este aplicată pompa, pompele Omnipod nu folosesc un tub obișnuit. *Prin urmare, după schimbarea pompei, vechimea fiecăreia dintre aceste valori se resetează automat la zero.* **Vechimea bateriei pompei** nu este raportată, deoarece bateria din pompă durează întotdeauna mai mult decât pompa (maximum 80 de ore).

![Panou de stare extins al unei pompe plasture: vechimea canulei și a insulinei este 0h după schimbarea pompei, fără rând pentru bateria pompei](../images/omnipod/Actions_Tab.png)

### Niveluri

**Nivelul insulinei**

Raportarea cantității de insulină din pompa Omnipod Eros nu este exactă. Motivul este că nu se știe exact câtă insulină a fost introdusă în pompă, ci doar că, atunci când se aud cele 2 semnale sonore la umplerea pompei, au fost umplute cel puțin 80 de unități. O pompă poate ține maximum 200 de unități. Amorsarea poate introduce și ea variații, deoarece nu este un proces exact. Cu ambii factori, driverul Omnipod a fost scris pentru a oferi cea mai bună aproximare a insulinei rămase în rezervor.

> - **Peste 50 de unități** - raportează o valoare de 50+U atunci când mai mult de 50 de unități se află în rezervor.
> - **Sub 50 de unități** - raportează o valoare calculată aproximativă a insulinei rămase în rezervor.
> - **SMS** - Returnează valoarea sau 50+U pentru răspunsuri SMS
> - **Nightscout** - Încarcă în Nightscout valoarea de 50 atunci când sunt peste 50 de unități (versiunea 14.07 și mai vechi).  Versiunile mai noi vor raporta o valoare de 50+ atunci când depășesc 50 de unități.

**Nivelul bateriei**

Raportarea nivelului bateriei este o setare care poate fi activată pentru a returna nivelul de baterie curent al dispozitivelor de comunicare cu pompa, precum OrangeLink, EmaLink sau DiaLink.  Dispozitivul RileyLink nu poate raporta nivelul său al bateriei.  Nivelul bateriei este raportat după fiecare comunicare cu pompa, astfel încât nu se poate observa o creștere liniară atunci când se încarcă.  O reîmprospătare manuală va actualiza nivelul bateriei curente.  Atunci când un dispozitiv acceptat de comunicare cu pompa este deconectat, va fi raportată o valoare de 0%.

> - **Dispozitivul RileyLink NU poate raporta nivelul bateriei**
> - **„Afișați nivel baterie raportat de OrangeLink/EmaLink/DiaLink” - această setare TREBUIE activată în setările Omnipod pentru a raporta valorile nivelului bateriei**
> - **Raportarea nivelului bateriei funcționează numai pentru dispozitivele OrangeLink, EmaLink și DiaLink**
> - **Raportarea nivelului de baterie POATE funcționa pentru alte dispozitive (cu excepția RileyLink)**
> - **SMS** - Returnează nivelul bateriei curente ca răspuns atunci când există un nivel real, o valoare de n/a nu va fi returnată
> - **Nightscout** - Nivelul bateriei este raportat atunci când există un nivel real, o valoare de n/a nu va fi raportată

(OmnipodEros-troubleshooting)=

## Depanare

### Eșecuri pompă

Pompele se defectează uneori din diferite motive, inclusiv din cauza unor probleme de hardware ale pompei însăși. Cel mai bine este să nu sunați la Insulet pentru acestea, deoarece AAPS nu este un mod de utilizare aprobat. O listă de coduri de eroare poate fi găsită [aici](https://github.com/openaps/openomni/wiki/Fault-event-codes) pentru a ajuta la determinarea cauzei.

### Prevenirea erorii 49 de pompă

Acest eșec este legat de o stare incorectă a pompei pentru o comandă sau o eroare în timpul unei comenzi de administrare a insulinei. Înainte recomandam setarea sincronizării Nightscout pe *doar încărcare* pentru a preveni posibile erori. De la **AAPS** 4.0.2 așa este întotdeauna și nu este nimic de setat (vedeți [Nightscout](../SettingUpAaps/Nightscout.md)).

### Alerte de pompă indisponibilă

Vă recomandăm să setați alertele de pompă inaccesibilă la **120 de minute**. Apăsați pictograma **Setări** (roată dințată) din dreapta sus a ecranului principal, selectați **Alerte locale** > **Prag pompă inaccesibilă** și setați-l la **120**.

(OmnipodEros-import-settings-from-previous-aaps)=
### Importați setările din AAPS anterior

```{admonition} Importing settings can end your active Pod
:class: warning
Pe telefonul care folosește deja pompa, lăsați **Înlocuiți și setările pompei** nebifat: sesiunea pompei este păstrată și se importă doar celelalte setări. Bifați-o doar cu un fișier exportat în timpul pompei pe care o purtați acum. Vedeți [Pompe fără tub](#ExportImportSettings-tubeless-pumps).
```

Cea mai sigură modalitate de a reinstala **AAPS** este între două pompe:

1. Dezactivați sesiunea activă de pompă. Verificați dacă nu aveți o sesiune activă de pompă.
2. Exportați-vă setările și stocați o copie într-un loc sigur.
3. Dezinstalați versiunea anterioară a AAPS și reporniți telefonul.
4. Instalați noua versiune de AAPS și verificați dacă nu aveți o sesiune activă de pompă.
5. Importați setările și activați noua pompă.

### Alerte driver Omnipod

Rețineți că driverul Omnipod afișează o varietate de alerte specifice pe **ecranul principal**; majoritatea sunt informative și pot fi închise, iar unele oferă utilizatorului o acțiune de efectuat pentru a rezolva cauza alertei declanșate. Un rezumat al principalelor alerte pe care este posibil să le întâlniți este prezentat mai jos:

#### Nicio pompă activă

Nicio sesiune activă de pompă detectată. Această alertă poate fi dezactivată temporar prin apăsarea **AMÂNAȚI** dar va continua să se declanșeze atâta timp cât o nouă pompă nu a fost activată. Odată activată, această alertă este pusă în mod silențios automat.

#### Pompă suspendată

Alertă informațională că pompa a fost suspendată.

#### Setarea profilului bazalei a eșuat. Administrarea insulinei poate fi suspendată! Vă rugăm să reîmprospătați manual starea pompei pe ecranul pompei și să reluați administrarea dacă este necesar.

Alertă informativă că setarea profilului bazal al pompei a eșuat. Deschideți ecranul pompei Omnipod și apăsați **Actualizați**, apoi **Reluați administrarea** dacă este necesar.

#### Nu s-a putut verifica dacă bolusul SMB a avut loc cu succes. Dacă sunteți sigur că bolusul nu a reușit, ar trebui să ștergeți manual intrarea SMB din Tratamente.

Alertă că succesul bolusului SMB nu a putut fi verificat. Verificați câmpul **Ultimul bolus** de pe ecranul pompei Omnipod pentru a vedea dacă SMB a reușit. Dacă nu a reușit, eliminați intrarea din tratamente.

#### Nu este sigur dacă "sarcina bolus/RBT/SMB" s-a finalizat; vă rugăm verificați manual dacă a avut succes.

Datorită modului în care dispozitivul RileyLink și pompa Omnipod comunică, pot apărea situații în care este *incert* dacă o comandă a fost procesată cu succes. Necesitatea informării utilizatorului cu privire la această incertitudine era necesară.

Iată câteva exemple de situații în care poate apărea o notificare de incertitudine.

- **Bolusuri** - Bolusurile nesigure nu pot fi verificate automat. Notificarea va rămâne până la următorul bolus, dar o reîmprospătare manuală a pompei va șterge mesajul. *În mod implicit, semnalele sonore sunt activate pentru acest tip de notificare, deoarece utilizatorul va trebui să le verifice manual.*
- **RBT, Stări pompă, Schimbări profil, Schimbări fus orar** - o reîmprospătare manuală a pompei va șterge mesajul.
- **Abaterea orei pompei -** Când ora de pe pompă și ora de pe telefon diferă prea mult, bucla AAPS funcționează greu și nu poate face predicții și recomandări de doze exacte. Dacă diferența de timp dintre pompă și telefon depășește 5 minute, pe ecranul pompei Omnipod apare un buton **Setați ora**. Apăsați **Setați ora** pentru a sincroniza ora de pe pompă cu ora de pe telefon. Dacă după aceea **Stare pompă** afișează **Suspendat**, apăsați **Reluați administrarea** pentru a continua funcționarea normală a pompei.

## Cele mai bune practici

(OmnipodEros-optimal-omnipod-and-rileylink-positioning)=

### Poziționarea optimă a pompei Omnipod și a dispozitivului RileyLink

Antena utilizată pe RileyLink pentru a comunica cu o pompă Omnipod este o antenă spirală helică de 433 MHz. Datorită proprietăților sale de construcție, radiază un semnal omnidirecțional ca o gogoașă tridimensională cu axa Z reprezentând antena verticală în picioare. Aceasta înseamnă că există poziții optime pentru amplasarea dispozitivului RileyLink, în special în timpul activării pompei și a rutinelor de dezactivare.

![Toroid_w_CS](../images/omnipod/Toroid_w_CS.png)

> *(Fig 1. Reprezentarea grafică a unei antene spirale elicoidale cu diagramă de radiație omnidirecțională*)

Din motive de siguranță și securitate, *activarea* pompei trebuie să fie realizată la un interval *mai apropiat (~30 cm sau mai puțin)* decât alte operațiuni, cum ar fi administrarea unui bolus, setarea unei RBT sau pur și simplu reîmprospătarea stării pompei. Datorită naturii transmiterii semnalului de la antena RileyLink, este recomandat să NU se plaseze pompa direct pe sau lângă RileyLink.

Imaginea de mai jos arată modul optim de poziționare a dispozitivului RileyLink în timpul procedurilor de dezactivare și activare. Pompa se poate activa în alte poziții, dar veți avea cel mai mare succes folosind poziția din imaginea de mai jos.

*Notă: Dacă după poziționarea optimă comunicarea cu pompa și RileyLink eșuează, aceasta se poate datora unei baterii scăzute care scade intervalul de transmitere al antenei RileyLink. Pentru a evita această problemă, asigurați-vă că RileyLink este încărcat corespunzător sau conectat direct la un cablu de încărcare în timpul acestui proces.*

![Omnipod_pod_and_RileyLink_Position](../images/omnipod/Omnipod_pod_and_RileyLink_Position.png)

## Unde să obțineți ajutor

Toată munca de dezvoltare pentru driverul Omnipod este realizată de comunitate pe bază voluntară; vă cerem să vă amintiți acest lucru și să utilizați următoarele recomandări înainte de a solicita asistență:

- **Nivelul 0:** Citiți secțiunea relevantă a acestei documentații pentru a vă asigura că înțelegeți cum ar trebui să meargă funcționalitatea cu care aveți dificultăți.
- **Nivelul 1:** Dacă încă întâmpinați probleme pe care nu le puteți rezolva folosind acest document, apoi vă rugăm să mergeți la canalul *#androidaps* pe **Discord** folosind [această legătură de invitație](https://discord.gg/4fQUWHZ4Mw).
- **Nivelul 2:** Căutați în problemele existente pentru a vedea dacă problema dumneavoastră a fost deja raportată; dacă nu, vă rugăm să creați o nouă [problemă (issue)](https://github.com/nightscout/AndroidAPS/issues) și să atașați [fișierele jurnal](../GettingHelp/AccessingLogFiles.md).
- **Fiți răbdători - majoritatea membrilor comunității noastre sunt voluntari bine-voitori, și rezolvarea problemelor necesită adesea timp și răbdare atât din partea utilizatorilor cât și din partea dezvoltatorilor.**
