# Automatizare

```{contents} In this page
:backlinks: entry
:depth: 2
```

## Ce este o Automatizare?

„**Automatizarea**” este o funcție care poate automatiza sarcini în AAPS.

Automatizarea efectuează acțiuni specifice pe baza uneia sau mai multor condiții sau declanșatoare. Declanșatoarele pot include evenimente neregulate, cum ar fi niveluri scăzute sau crescute ale glicemiei în sânge (BG) sau o cantitate negativă stabilită de insulină la bord (IOB). Automatizările pot gestiona și evenimente recurente, cum ar fi mesele sau exercițiile fizice la anumite ore din zi, sau când utilizatorul se află la o anumită distanță de o locație GPS sau într-o zonă cu un anumit SSID Wi-Fi. Automatizarea poate face copiile de rezervă ale setărilor AAPS pe baza unei planificări sau la fiecare schimbare de pompă (Omnipod).

Regulile de automatizare se creează și se modifică din ecranul **Automatizare** (**Gestionați → Automatizare**). Fiecare regulă este definită de două caracteristici:

- Una sau mai multe condiții sau "declanșatoare" care inițiază o acțiune.

    Gândiți-vă la un anumită planificare, un eveniment sau valori ale caracteristicilor în AAPS

- Una sau mai multe acțiuni de efectuat.

    Cum ar fi o alarmă, setarea unui procentaj de profil sau exportul setărilor AAPS la schimbarea pompei (Pod).


Există o gamă largă de opțiuni de automatizare, iar utilizatorii sunt încurajați să le studieze în cadrul aplicației AAPS, în secțiunea Automatizare. Puteți căuta exemple de Automatizări ale altor utilizatori și în grupurile de utilizatori AAPS de pe [**Facebook**](https://www.facebook.com/groups/AndroidAPSUsers) și [**Discord**](https://discord.gg/4fQUWHZ4Mw).

## Cum poate ajuta automatizarea

1. **Automatizarea sarcinilor recurente:** executarea automată a acțiunilor programate, fără intervenția utilizatorului.

1. **Reducerea oboselii decizionale:** Beneficiul principal al **Automatizărilor** este de a scuti utilizatorul de sarcina de a face intervenții manuale în **AAPS**. [Cercetările](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6286423/#ref4) estimează că 180 de decizii zilnice suplimentare trebuie luate de cei care trăiesc cu diabet de tip 1. **Automatizările** pot reduce povara mentală, eliberând energia mentală a utilizatorului pentru alte aspecte ale vieții.

1. **Îmbunătățirea potențială a controlului glicemic:** de exemplu **Automatizările** se pot asigura că **Țintele temporare** sunt întotdeauna stabilite atunci când este necesar, chiar și în situații de program încărcat sau în perioade de uitare. De exemplu, dacă un copil cu diabet zaharat are sporturi programate la școală marți, la ora 10:00 și joi, la ora 14:00 și necesită o țintă temporară ("TT") acționată cu 30 de minute înainte de activitatea sportivă; **Ținta temporară** poate fi activată prin intermediul unei **Automatizări**.

1. **Personalizarea intensă a AAPS**, pentru a fi mai agresiv sau mai puțin agresiv în situații specifice, în funcție de preferința utilizatorului. De exemplu, declanșarea unei reduceri temporare a **Profilului** % pentru o perioadă de timp determinată dacă se strânge **IOB** negativ la mijlocul nopții, ceea ce indică că **Profilul** existent poate fi prea puternic.

Exemplul de mai jos ilustrează cum o **Automatizare** poate permite eliminarea pașilor.

Utilizatorul face exerciții fizice în fiecare dimineață la ora 6: trebuie să își amintească să seteze manual în AAPS, la ora 5, o „Țintă temporară - Exercițiu fizic”, înainte de exerciții.

![Acțiuni manuale fără automatizare](../images/Automations/automation_concept_manual.png)

Utilizatorul a setat o **Automatizare** care declanșează la ora 5 o ‘Țintă temporară - Exercițiu fizic’, pentru ca **glicemia** și **IOB** să fie optime în vederea exercițiilor de la ora 6:

![Acțiuni făcute de o automatizare](../images/Automations/automation_concept_automated.png)

## Considerații-cheie înainte de a începe cu automatizările

1. Înainte de a configura anumite automatizări, ar trebui să aveți un control rezonabil **al glicemiei** cu **AAPS**. Automatizările nu ar trebui folosite pentru a compensa setări nepotrivite ale bazalei, **ISF** sau **IC** (vedeți mai jos). Evitați să setați o **schimbare a profilului** automată pentru a compensa creșterile de **glicemie** din cauza _, spre exemplu, _ alimentelor, acestea sunt gestionate mai bine prin intermediul altor strategii (SMB șamd).

1. Ca orice tehnologie, **CGM**, **pompele** și telefoanele se pot defecta: probleme tehnice sau erori ale senzorului pot întrerupe acțiunile **Automatizărilor** și poate fi nevoie de intervenție manuală.

1. **Cerințele pentru Automatizări se vor schimba probabil odată cu schimbarea rutinelor**. Atunci când schimbați între perioade de lucru/școală/vacanță, setați un memento în calendar pentru a verifica care **Automatizări** sunt în prezent active (sunt ușor de activat și de dezactivat). De exemplu, dacă plecați în vacanță și nu mai aveți nevoie de o Automatizare configurată pentru sportul de la școală sau pentru exercițiile zilnice, sau trebuie să ajustați orele.

1. **Automatizările** pot intra în conflict unele cu altele, și este bine să revizuiești orice nouă **Automatizare** care se stabilește cu atenție într-un mediu sigur; și să înțelegeți de ce o **automatizare** poate sau nu să fi fost declanșată în modul în care vă așteptați.

1. Dacă utilizați Autosens, încercați să faceți uz de **Ținte Temporare** în locul **Schimbărilor de profil**. **Țintele temporare** nu resetează Autosens înapoi la 0. **Schimbările de profil** resetează Autosens.

1. Majoritatea **Automatizărilor** ar trebui setate doar pe o **durată limitată**, după care **AAPS** poate reevalua și repeta **Automatizarea**, dacă este necesar și dacă condiția este în continuare îndeplinită. De exemplu, „porniți ținta temporară de 7,0 mmol/L pentru 30 de minute” sau „porniți **Profilul** 110% pentru 10 minute” _și_ „porniți ținta temporară de 5,0 mmol/L pentru 10 minute”. Folosirea **Automatizărilor** pentru a crea modificări permanente (de ex. la un %profil mai puternic) riscă să provoace hipoglicemie.

## Când pot începe să folosesc Automatizarea?

**Automatizările** pot fi începute la **obiectivul 10**.

## Unde se găsesc Automatizările în AAPS?

Deschideți **Gestionați** din navigarea de jos a ecranului principal și selectați **Automatizare**.

## Cum pot configura o Automatizare?

Pentru a configura o **Automatizare**, apăsați butonul **+** de pe ecranul Automatizare, pentru a crea o „regulă”:

![Crearea unei automatizări](../images/Automations/automation_create.png)

* dați un titlu „regulii” (Numele regulii);
* apăsați „**EDITAȚI**” sub **Condiție**. Pe ecranul **Condiție**, alegeți cum se combină declanșatoarele (**Și**, **Sau**, **Sau exclusiv**) și apăsați „**Adăugați declanșator**”:

![Condiția automatizării](../images/Automations/automation_trigger_editor.png)

* adăugați cel puțin un declanșator:

![Declanșatoarele automatizării](../images/Automations/automation_triggers.png)

* apăsați „**ADĂUGAȚI**” sub **Acțiune** și selectați o acțiune:

![Acțiunile automatizării](../images/Automations/automation_actions.png)

* salvați regula cu butonul **Salvați** și asigurați-vă că este „bifată” caseta din stânga numelui regulii, pentru a activa **Automatizarea**:

![Automatizare activată](../images/Automations/automation_rule_activated.png)

Pentru a dezactiva o regulă de **Automatizare**, debifați caseta din stânga numelui **Automatizării**. Exemplul de mai jos arată o **Automatizare** activată („bifată”) sau dezactivată („debifată”):

![Reguli de automatizare pornite și oprite](../images/Automations/automation_rule_activated_deactivated.png)


Când configurați o **Automatizare**, o puteți testa mai întâi activând opțiunea „notificare” de la „Acțiuni”. Astfel, **AAPS** afișează mai întâi o notificare, în loc să automatizeze efectiv o acțiune. Când sunteți sigur că notificarea a fost declanșată la momentul și în condițiile corecte, regula de **Automatizare** poate fi actualizată pentru a înlocui „Notificarea” cu o „Acțiune”.

![Acțiuni de alertă](../images/Automations/automation_alert_actions.png)

```{admonition} Important note
:class: note

**Automatizările** sunt active și când Bucla este dezactivată!
```


## Când sunt verificate regulile

**AAPS** verifică toate regulile de **Automatizare** de fiecare dată când a fost procesată o nouă valoare a glicemiei, deci regulile sunt evaluate în ritmul CGM-ului dumneavoastră, inclusiv când ecranul telefonului este stins. Regulile sunt verificate și când telefonul începe să se încarce, când se schimbă rețeaua sau locația și când se conectează un dispozitiv Bluetooth. Rulează o singură verificare la un moment dat, deci o regulă ale cărei acțiuni durează (de exemplu o comandă către pompă) nu poate fi executată de două ori.

## Limite de siguranță

Pentru **Automatizări** există limite de siguranță:

* O **țintă temporară** setată de o **Automatizare** trebuie să fie între 72 și 180 mg/dL (sau între 4 și 10 mmol/L).
* **Procentajul profilului** trebuie să fie între 50% și 130%.
* Între două execuții ale **Automatizării** (și înainte de prima execuție) există o limită de timp de 5 minute.

## Utilizarea corectă a valorilor negative

```{admonition} Warning
:class: warning

Aveți grijă când alegeți o valoare negativă în **Automatizare**
```

Aveți grijă când alegeți o „valoare negativă” în „Condiție”, cum ar fi „mai mică decât”, în **Automatizări**. Spre exemplu:

![Operatori de comparație](../images/Automations/automation_comparison_operators.png)

**Exemplul 1:** crearea unei condiții **„este mai mică decât”** „-0,1 mmol/l” (sau „-2 mg/dl”) va:

Declanșați o **Automatizare** pentru orice număr **strict mai mic** decât -0,1 (-2). Aceasta include numere precum -0,2, -0,3, -0,4 (-4, -6, -8) și așa mai departe. Rețineți că -0,1 (-2) în sine **nu este** inclus în această condiție. (Condiția „este mai mică sau egală cu -0,1 mmol/l (-2 mg/dl)” _ar include_ -0,1 mmol/l sau -2 mg/dl).

**Exemplul 2:** Crearea unei condiții „este mai mare decât” -0,1 mmol/L (-2 mg/dL) va:

Declanșa o **Automatizare** pentru orice număr **mai mare** decât -0,1 mmol/L (-2 mg/dL). Aceasta include numere precum 0, 0,2, 0,4 mmol/L (0, 4, 8 mg/dL) și orice alt număr pozitiv.

Este important să luați în considerare cu atenție intenția exactă a **Automatizării** dumneavoastră când alegeți aceste condiții și valori.

(automations-automation-triggers)=
## Declanșatoarele automatizării

![Declanșatoarele automatizării](../images/Automations/automation_triggers.png)

Derulați în jos pentru a vedea restul listei:

![Declanșatoarele automatizării, continuare](../images/Automations/automation_trigger_picker_2.png)

Utilizatorul poate selecta diverse „declanșatoare”. Declanșatoarele sunt condițiile care trebuie îndeplinite pentru ca automatizarea să se execute. Lista de mai jos nu este exhaustivă:

**Declanșator:** conectarea condițiilor

**Opțiuni:**

Mai multe condiții pot fi legate prin
* "Și"
* "Sau"
* „Sau exclusiv” (ceea ce înseamnă că, dacă se aplică una - și doar una - dintre condiții, acțiunea sau acțiunile vor avea loc)

**Declanșator:** timp față de timp recurent

**Opțiuni:**

* timp = un eveniment la un moment unic
* timp recurent = ceva ce se întâmplă regulat (de ex. o dată pe săptămână, în fiecare zi lucrătoare etc.)

**Declanșator:** locație

**Opțiuni:**

* în [Setări > Automatizare](#preferences-maintenance-settings), utilizatorul poate selecta serviciul de localizare dorit.

**Declanșator:** serviciu de localizare

**Opțiuni:**

* Utilizați localizarea pasivă: **AAPS** preia locația doar atunci când alte aplicații o solicită.
* Utilizați localizarea bazată pe rețea: locația rețelei Wi-Fi.
* Utilizați localizarea GPS (Atenție! Acest lucru poate consuma excesiv bateria!)

**Declanșatoare** : date despre pompă și senzor

* Declanșatorul Vechimea canulei: disponibil pentru toate pompele
* Declanșatorul Vechimea insulinei: disponibil pentru pompele acceptate
* Declanșatorul Vechimea bateriei: disponibil pentru pompele acceptate
* Declanșatorul Vechimea senzorului: întotdeauna disponibil
* Declanșatorul Activarea pompei: disponibil pentru pompele de tip patch

Rețineți că, pentru toate declanșatoarele legate de vechime, comparația „egal” se declanșează cu greu, așa că în acel caz sunt necesare două declanșatoare pentru a crea un interval

* Declanșatorul Nivel rezervor: disponibil pentru toate pompele; comparația „NOT\_AVAILABLE” nu funcționează pentru acest declanșator, deoarece valoarea este întotdeauna completată în **AAPS**
* Declanșatorul Nivel baterie pompă: disponibil pentru pompele acceptate; comparația „NOT\_AVAILABLE” nu funcționează pentru acest declanșator, deoarece valoarea este întotdeauna completată în **AAPS**

(automations-automation-action)=
## Acțiune

![Acțiunile automatizării](../images/Automations/automation_actions.png)

Derulați în jos pentru a vedea restul listei:

![Acțiunile automatizării, continuare](../images/Automations/automation_action_picker_2.png)

**Acțiuni:** pornire **țintă temporară**

**Opțiuni:**

* **Glicemia** trebuie să fie între 72 mg/dL și 180 mg/dL (4 mmol/L și 10 mmol/L)
* **TT** funcționează doar dacă nu există o țintă temporară anterioară — **AAPS** adaugă automat la regulă o linie „**Precondiții: Țintă temporară nu există**”

**Acțiuni:** oprire **țintă temporară**

**Opțiuni:**

niciunul

**Acțiuni:** **Procentaj de profil**

**Opțiuni:**

* **Profilul** trebuie să fie între 50% și 130%
* funcționează doar dacă Procentajul anterior este 100%

**Acțiuni:** **Schimbați netezirea** (în grupul **Buclă & insulină**)

**Opțiuni:**

* selectați [metoda de netezire](../CompatibleCgms/SmoothingBloodGlucoseData.md) la care doriți să treceți. Lista este aceeași ca în **Configurație** > **Netezire**, iar acțiunea face exact ce face o schimbare de acolo: metoda nouă este salvată, sincronizată cu clienții asociați, iar datele de glicemie sunt netezite din nou imediat.
* rulează doar dacă acea metodă de netezire nu este deja activă — **AAPS** adaugă automat la regulă o linie „**Precondiții: Netezirea … nu este activă**”. După ce netezirea selectată este activă, regula este omisă fără niciun mesaj.
* Exemplu: un senzor nou are adesea mult zgomot în prima zi. Două reguli cu declanșatorul **Vechimea senzorului** dau o filtrare mai puternică cât timp senzorul se stabilizează și o netezire fără întârziere după aceea:
  * **Vechimea senzorului** mai mică de 24 h: **Schimbați netezirea** la **Filtru Kalman Nescentrat**
  * **Vechimea senzorului** mai mare de 24 h: **Schimbați netezirea** la **Netezire medie**

**Acțiuni:** **Notă** (în grupul **Alerte** din listă)

**Opțiuni:**

* selectați evenimentul de înregistrat: **Notă**, **Activitate fizică**, **Întrebare**, **Anunț** sau **Schimbare canulă/loc infuzie**, și o notă opțională. Numele acțiunii se schimbă în evenimentul selectat.
* **Durată**: folosită pentru **Notă**, **Activitate fizică** și **Schimbare canulă/loc infuzie**. **Întrebare** și **Anunț** nu au durată: ele înregistrează în schimb glicemia dumneavoastră curentă.
* **Schimbare canulă/loc infuzie** resetează vechimea canulei, ca și cum ați fi înregistrat manual o schimbare a locului de infuzie. Exemplu: unele pompe (precum Combo) înregistrează singure schimbarea rezervorului, dar nu și schimbarea locului de infuzie. Dacă schimbați întotdeauna ambele odată, o regulă cu **Vechimea insulinei** mai mică de 1 oră și **Vechimea canulei** mai mare de 24 de ore poate înregistra schimbarea locului de infuzie în locul dumneavoastră.

![Evenimentele acțiunii Notă](../images/Automations/automation_action_careportal_events.png) ![Acțiunea Notă setată pe Schimbare canulă/loc infuzie](../images/Automations/automation_action_careportal_site_change.png)

**Acțiuni:** **Trimiteți SMS către toate numerele** (în grupul **Alerte**)

**Opțiuni:**

* introduceți textul mesajului. Este trimis către toate numerele de telefon permise în setările [Comunicator SMS](../RemoteFeatures/SMSCommands.md). Pluginul Comunicator SMS trebuie să fie activat.

**Acțiuni:** **Schimbați profilul în** (în grupul **Profil**)

**Opțiuni:**

* selectați **Profilul** de activat. Se activează la 100%, fără decalaj orar. Dacă acest profil este deja activ, acțiunea nu face nimic.

**Acțiuni:** **Activați/dezactivați SMB** (în grupul **Buclă & insulină**)

**Opțiuni:**

* alegeți **Pornit** sau **Oprit**. Aceasta modifică setarea **Activați SMB** din OpenAPS SMB, exact ca și cum ați fi modificat-o în **Setări**, și rămâne așa până când dumneavoastră sau o altă regulă o schimbați înapoi.

**Acțiuni:** **Rulați Autotune** (în grupul **Buclă & insulină**)

**Opțiuni:**

* selectați profilul de ajustat și numărul de zile: vedeți [Rularea Autotune cu o regulă de automatizare](#autotune-run-autotune-with-an-automation-rule).

**Acțiuni:** **Oprire procesare** (în grupul **Buclă & insulină**)

**Opțiuni:**

* niciunul. Cât timp condițiile unei reguli cu această acțiune sunt adevărate, **AAPS** nu verifică regulile aflate sub ea în listă. Imediat ce condițiile ei sunt din nou false, regulile de dedesubt sunt verificate ca de obicei. Adăugați-o la o regulă care trebuie să aibă prioritate față de regulile de sub ea (vedeți [ordinea Automatizărilor](#Automations-the-order-of-the-automations-in-the-list-matters)).

**Acțiuni:** **Rulați scenariul**, **Opriți scenariul**, **Activați scenariul**, **Dezactivați scenariul** (în grupul **Scenarii**)

**Opțiuni:**

* selectați [scenariul](Scenes.md) de rulat, oprit, activat sau dezactivat.
* **Opriți scenariul** încheie scenariul selectat numai dacă el este scenariul care rulează acum. Dacă rulează alt scenariu, acesta nu este atins, iar regula este sărită cât timp scenariul selectat nu rulează. Scenariul se încheie ca și cum l-ați fi oprit dumneavoastră: scenariul lui de continuare nu este pornit.
* Cât timp rulează un [scenariu](Scenes.md), ținta temporară și profilul îi aparțin. Acțiunile care pornesc sau opresc o țintă temporară, schimbă profilul sau schimbă procentajul profilului au atunci nevoie de „niciun scenariu nu rulează”, cu excepția cazului în care o acțiune **Opriți scenariul** se află înaintea lor în aceeași regulă.

(Automations-order-of-actions)=
### Ordinea acțiunilor într-o regulă

Acțiunile unei reguli rulează în ordinea din listă. Când o regulă are mai multe acțiuni, fiecare acțiune are un mâner: apăsați-l și țineți-l apăsat pentru a trage acțiunea în sus sau în jos.

Ordinea contează pentru **Precondițiile** pe care **AAPS** le adaugă unei reguli. O acțiune anterioară poate încheia ceea ce o acțiune ulterioară are nevoie să fie încheiat:

* *Opriți ținta temporară*, apoi *Porniți o țintă temporară*: regula rulează și cât timp o țintă temporară este activă, deoarece prima acțiune o încheie.
* *Opriți scenariul*, apoi *Rulați scenariul* (sau o acțiune de țintă temporară sau de profil): regula rulează și cât timp rulează primul scenariu. Astfel, o singură regulă poate trece de la un scenariu la altul.

Precondițiile afișate sub regulă se actualizează la fiecare mutare. Fiecare precondiție este verificată din nou chiar înainte de rularea acțiunii ei. Dacă o acțiune anterioară nu a reușit ce era necesar, regula se oprește acolo, iar [jurnalul Automatizării](#Automations-automation-logs) spune de ce, de exemplu *Oprit, nu este adevărat acum: Ținta temporară nu există*.

După adăugarea „Acțiunii”, valorile implicite trebuie schimbate la numărul dorit, apăsând pe ele și ajustându-le.

![Valori pentru acțiunea țintă temporară](../images/Automations/automation_action_temp_target_values.png)

(Automations-the-order-of-the-automations-in-the-list-matters)=
## Ordinea **Automatizărilor** din listă contează
 **AAPS** va aplica regulile create în ordinea priorității, începând de sus din lista de **Automatizări**. De exemplu, dacă **Automatizarea** „Glicemie scăzută” este cea mai importantă **Automatizare**, mai importantă decât toate celelalte reguli, atunci această **Automatizare** trebuie să apară în partea de sus a listei de **Automatizări** a utilizatorului, așa cum se vede mai jos:


![Lista regulilor de automatizare](../images/Automations/automation_rule_list.png)

Pentru a reprioritiza regulile de **Automatizare**, apăsați și țineți apăsat mânerul **=** din partea dreaptă a regulii. Reordonați **Automatizările** mutând regulile în sus sau în jos.

![Reordonarea regulilor de automatizare](../images/Automations/automation_rule_reorder.png)

## Cum ștergeți regulile de Automatizare

Pentru a șterge o regulă de **Automatizare**, apăsați pictograma coșului de gunoi.

![Ștergerea regulilor de automatizare](../images/Automations/automation_rule_delete.png)

## Exemple de Automatizări

Mai jos sunt exemple de **Automatizări**. Mai multe discuții despre **Automatizări** și despre felul în care utilizatorii și-au personalizat **Automatizarea** găsiți în grupurile de discuții de pe Facebook sau pe Discord. Exemplele de mai jos nu trebuie reproduse fără ca utilizatorul să înțeleagă bine cum va funcționa **Automatizarea**.

(automations-low-glucose-temp-target)=
### Țintă temporară în caz de hipoglicemie

Această **Automatizare** pornește automat o **Țintă temporară** când **glicemia** scade sub un anumit prag: aici, când glicemia este mai mică de 70 mg/dl, se pornește o țintă de 110 mg/dl pentru 30 de minute:

![Exemplu: regulă pentru glicemie scăzută](../images/Automations/automation_example_low_glucose_rule.png)

### Țintă temporară la prânz (cu „Locație”)

![Exemplu: regulă pentru prânz](../images/Automations/automation_example_lunch_rule.png)

Această **Automatizare** a fost creată pentru un utilizator care mănâncă la serviciu, în fiecare zi lucrătoare, aproximativ la aceeași oră, dar este declanșată doar dacă utilizatorul se află într-o „locație” stabilită.  Astfel, dacă într-o zi utilizatorul nu este la serviciu, această **Automatizare** nu se va activa.

Această **Automatizare** va seta la ora 13:00 o **țintă temporară** mică (Mănânc în curând) pentru a aduce glicemia la 90 mg/dL (sau 5 mmol/L) în pregătirea pentru prânz.

„Declanșatorul” de locație are un nume, o poziție (apăsați **Alegeți de pe hartă** sau folosiți locația curentă) și o rază în metri, și se activează când vă aflați în interiorul (sau în exteriorul) zonei:

![Exemplu: regulă pentru prânz cu condiție de localizare](../images/Automations/automation_example_lunch_location_condition.png)

Din cauza conexiunii „Și”, **Automatizarea** are loc doar la „ora aleasă” și dacă utilizatorul se află în locația selectată.

**Automatizarea** nu va fi declanșată la nicio altă oră în această locație și nici la această oră în afara razei de 50 de metri în jurul poziției alese.

### Automatizare pe baza locației prin SSID Wi-Fi

Folosirea unui SSID Wi-Fi este o bună opțiune pentru a declanșa o **Automatizare** cât timp vă aflați în raza unei anumite rețele Wi-Fi (față de GPS): este destul de precisă, consumă mai puțină baterie și funcționează în spații închise, unde GPS-ul și alte servicii de localizare ar putea să nu fie disponibile.

Iată un alt exemplu de setare a unei **Ținte temporare** doar în zilele lucrătoare, înainte de micul dejun (1).


**Automatizarea** se va declanșa la ora 05:30 doar de luni până vineri (2)  
și doar când telefonul este conectat la rețeaua Wi-Fi de acasă (3).


Apoi va seta o **țintă temporară** de 75 mg/dL pentru 30 de minute (4). Unul dintre avantajele includerii locației este că nu se va declanșa dacă utilizatorul călătorește în vacanță, de exemplu.

![Regulă Wi-Fi: numele regulii (1), condiția de oră în zilele lucrătoare (2) și condiția SSID Wi-Fi (3)](../images/Automations/automation_example_wifi_rule.png)

Derulați în jos pentru a vedea acțiunea: o **țintă temporară** de 75 mg/dL pentru 30 de minute (4).

![Acțiunea regulii Wi-Fi: pornire țintă temporară de 75 mg/dL pentru 30 de minute (4)](../images/Automations/automation_example_wifi_action.png)

Iată captura de ecran care detaliază declanșatoarele **Automatizării**:

1) Sub „ȘI” principal (ambele condiții trebuie îndeplinite pentru declanșare) 1) Timp recurent = L, M, Mi, J, V la 5:30 dimineața  
1) SSID Wi-Fi = My_Home_WiFi_Name

![Exemplu: condiție Wi-Fi](../images/Automations/automation_example_wifi_condition.png)

(automating-preference-settings-export)=

## Automatizarea exportului setărilor din preferințe

### Exporturi fără intervenție: programate (zilnic)

Capturi de ecran care detaliază declanșatoarele automatizării:

1) Condiție: Timp recurent = L, M, Mi, J, V la 8:00 dimineața 1) Acțiune: Setări Export (pentru "Text în tratamente" introduceți "Zilnic")

![Exporturi programate](../images/Automations/automation_settings_export_daily.png)

Notă: execuția exportului va fi înregistrată în Careportal

Acțiunea așteaptă până când exportul a ajuns în fiecare loc pe care l-ați ales (local, stocare cloud sau ambele). Dacă un loc eșuează, acțiunea eșuează, iar mesajul spune care, de exemplu „*Setările au fost exportate local, dar exportul în stocarea cloud A EȘUAT!*”.

### Exporturi fără intervenție: activarea pompei (doar pompe de tip patch)

Capturi de ecran care detaliază declanșatoarele automatizării:

1) Condiție: Activare pompă 1) Acțiune: Setări Export (pentru "Text în tratamente" introduceți "Activare Pompă: setări export")

![Export la activarea pompei](../images/Automations/automation_settings_export_pod_activation.png)

Notă: execuția exportului va fi înregistrată în Careportal. Notă: Automatizarea nu se va declanșa **deloc** dacă nu ați făcut mai întâi un export manual al setărilor. Vedeți [Setări → Mentenanță](#preferences-maintenance-settings) pentru activarea corectă a exportului setărilor fără intervenție.


(Automations-automation-logs)=
## Jurnalele Automatizării

**AAPS** afișează un jurnal al celor mai recente evenimente **Automatizare** în partea de jos a ecranului **Automatizare**, sub reguli. Folosiți-l pentru a verifica dacă regulile dumneavoastră s-au declanșat când v-ați așteptat.

În exemplul de mai jos este activată regula **Țintă temporară în caz de hipoglicemie** (1) (vedeți mai sus [Țintă temporară în caz de hipoglicemie](#automations-low-glucose-temp-target)). Jurnalul (2) arată că la ora 03:09 PM glicemia a scăzut sub 70 mg/dL și regula s-a declanșat:
* acțiunea a fost „Start temp target: 110mg/dL@30 min”: o **țintă temporară** de 110 mg/dL pentru 30 de minute;
* **OK** la final înseamnă că acțiunea a fost efectuată cu succes.

![Ecranul Automatizare: o regulă activată (1) și intrarea ei din jurnal (2)](../images/Automations/automation_example_log.png)

(automations-troubleshooting)=

## Depanare

* Problemă: __Automatizările mele nu sunt declanșate de AAPS?__

Verificați că este „bifată” caseta din stânga numelui **Automatizării**, pentru a vă asigura că regula este activată:

![Reguli de automatizare pornite și oprite](../images/Automations/automation_rule_activated_deactivated.png)

* Problemă: __Automatizările mele sunt declanșate în ordine greșită.__

Verificați ordinea de prioritate a regulilor, așa cum s-a discutat mai sus.

* Problemă: __O condiție afișează „Declanșator necunoscut … - niciodată adevărat”.__

Regula conține un declanșator pe care această versiune de **AAPS** nu îl poate citi, de exemplu după ce v-ați întors la o versiune mai veche sau după ce ați importat setări dintr-una mai nouă. Un astfel de declanșator nu este niciodată adevărat, deci regula nu rulează. Este păstrat neschimbat, astfel încât o versiune mai nouă să îl poată folosi în continuare. Editați regula și înlocuiți declanșatorul sau actualizați **AAPS**.

## Alternative la Automatizări

Utilizatorii avansați pot automatiza sarcini și în alte moduri, folosind IFTTT sau o aplicație Android terță numită Automate. 
