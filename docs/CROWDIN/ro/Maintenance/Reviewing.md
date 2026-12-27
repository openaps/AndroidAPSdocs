# Revizuirea datelor dumneavoastră

## Vizualizare istoric AAPS

**AAPS** păstrează tot istoricul dumneavoastră (**glicemie**, tratamente, bazală, ținte, **schimbări de profil**, …) într-o bază de date locală pe telefon. Această bază de date nu face parte din [exportul de setări](../Maintenance/ExportImportSettings.md). O puteți consulta chiar în **AAPS**, cu **Vizualizare istoric** și cu ecranul **Statistici** descrise mai jos. Pentru revizuiri și rapoarte pe termen lung, încărcați datele în [Nightscout](../SettingUpAaps/Nightscout.md) sau în [Tidepool](../SettingUpAaps/Tidepool.md).

Istoricul **AAPS** poate fi consultat în **Vizualizare istoric**: deschideți **meniul** (☰) și selectați **Vizualizare istoric**.

![Vizualizare istoric](../images/v4/Screens/history_browser.png)

- Apăsați **cardul cu data** pentru a alege ziua pe care doriți să o revizuiți.
- Graficele se deschid micșorate, pentru a arăta **toată ziua selectată**. Apropiați degetele (ciupire) pentru a mări o parte din grafic.
- Folosiți săgețile **<** și **>** pentru a merge o zi înapoi sau înainte și **Acum** pentru a reveni la ziua curentă.
- Graficele arată aceleași date ca graficele de pe ecranul principal (glicemie, tratamente, bazală, IOB, COB, activitate, deviații...).

(reviewing-statistics)=
## Statisticile AAPS

**AAPS** oferă statistici de bază pentru monitorizare.

Majoritatea valorilor se bazează pe [recomandările](https://diabetesjournals.org/care/article/46/Supplement_1/S97/148053/6-Glycemic-Targets-Standards-of-Care-in-Diabetes) ADA 2023.

Pentru a le deschide, deschideți **meniul** (☰) și selectați **Statistici**.

![Meniu cu Statistici](../images/Maintenance/statistics.png)

Ecranul **Statistici** are patru file: **Insulină**, **Timp în interval**, **Glicemie** și **Ciclu**. Apăsați o filă sau glisați la stânga ori la dreapta pentru a trece de la una la alta.

(reviewing-tdd)=
### Fila Insulină: doza zilnică totală

Cardul **Doza zilnică totală** afișează câte un rând pentru fiecare zi anterioară (până la o săptămână) pentru care **AAPS** are date despre insulină, apoi **Media** lor și, la final, **Astăzi** până în acest moment. Imediat după instalarea **AAPS**, este afișat doar **Astăzi**. Coloanele sunt:

- **Bazală**: doar bazala.
- **Bolus**: suma bolusurilor și a SMB-urilor.
- **Total DZT**: doza zilnică totală de insulină (**DZT**), suma insulinei de bolus și bazală administrate în cursul zilei.
- **Carbohidrați**: carbohidrații declarați și tratamentele cu carbohidrați extinși (eCarbs).

Secțiunea **DZT** este calculată când deschideți pagina și durează câteva secunde. Apăsați **Recalculați** pentru a o calcula din nou.

![Statistici: fila Insulină cu doza zilnică totală](../images/Maintenance/statistics2.png)

**DZT** reprezintă insulina de bolus plus cea bazală pe zi. Unii medici folosesc - mai ales pentru cei care abia au început să folosească pompa - un raport bazală-bolus de 50:50: bazala totală de bază (**TBB**, suma ratelor bazale pe 24 de ore) ar trebui atunci să fie de aproximativ jumătate din DZT. Alții preferă o TBB de 32 % până la 37 % din DZT.

Ca majoritatea regulilor empirice, aceasta are o valabilitate reală limitată. Diabetul dumneavoastră poate fi diferit!

### Fila Timp în interval

Timp în interval (**TIR**): 70-180 mg/dl sau 3,9-10 mmol/l.

Informațiile **TIR** sunt disponibile pentru 7 și 30 de zile, în funcție de cantitatea de date din baza de date **AAPS**.

Statisticile Timp în interval strâns (TITR) 70-140 mg/dl sau 3,9-7,8 mmol/l sunt disponibile mai jos (ecranul afișează acest interval ca 70-141).

**Discutați țintele cu medicul diabetolog**

Diabetul dumneavoastră poate fi diferit. Orice țintă sugerată trebuie discutată cu medicul endocrinolog sau cu echipa medicală care vă îngrijește. Folosite corect, statisticile AAPS pot fi un instrument eficient pentru a urmări tendințele __glicemiei__ și progresul.

![Statistici](../images/Maintenance/statistics3.png)

Mai jos, cardul **Dexcom TIR** afișează statistici **TIR** detaliate pe 14 zile.

**SD**: abaterea standard, un [indicator](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3125941/) al variabilității glicemiei (cu cât este mai mare, cu atât este mai rău).

HbA1c: estimarea hemoglobinei glicate rezultate, pe baza mediei măsurătorilor CGM. Aceasta este o valoare orientativă, care poate să nu corespundă analizelor de HbA1c din sânge.

![Statistici](../images/Maintenance/statistics4.png)

(reviewing-statistics-agp)=
### Fila Glicemie: profilul ambulatoriu al glicemiei (AGP)

**Profilul ambulatoriu al glicemiei** (**AGP**) arată cum variază de obicei glicemia dumneavoastră în cursul zilei. Alegeți perioada cu butoanele din partea de sus: **Astăzi**, **24h**, **7d**, **30d** sau **90d**.

- **Graficul**: o zi, de la miezul nopții până la miezul nopții. Linia este **Mediana** (jumătate dintre valorile dumneavoastră de la acea oră au fost mai mici, jumătate au fost mai mari). În jurul ei, o bandă conține jumătatea din mijloc a valorilor dumneavoastră (**25–75%**), iar o bandă mai largă conține cea mai mare parte a lor (**10–90%**). O bandă îngustă înseamnă că glicemia dumneavoastră este asemănătoare de la o zi la alta la acea oră. Liniile punctate marchează **Marcajul HIPO**, 140 mg/dl (7,8 mmol/l) și **Marcajul HIPER**.
- **Prezentare generală a glicemiei**: timpul petrecut în intervalul dumneavoastră, în intervalul strâns (70–140 mg/dl sau 3,9–7,8 mmol/l), deasupra intervalului și sub el, apoi glicemia **Medie** și **Mediană**. Intervalul dumneavoastră este format din **Marcajul HIPO** și **Marcajul HIPER** stabilite în [Intervalul pentru vizualizare](#Preferences-range-for-visualization).
- **eA1c** și **GMI**: două estimări ale HbA1c calculate din valorile CGM, afișate în %, cu aceeași valoare în mmol/mol dedesubt. Ca și HbA1c de mai sus, ele pot să nu corespundă analizelor de HbA1c din sânge.
- **SD** (abaterea standard) și **CV** (coeficientul de variație): cât de mult variază glicemia dumneavoastră. O valoare mai mică înseamnă o glicemie mai stabilă.
- **Zile**: câte zile de date CGM au fost folosite.

![Statistici: fila Glicemie cu graficul AGP](../images/Maintenance/statistics_agp.png) ![Statistici: prezentarea generală a glicemiei și indicatorii glicemiei](../images/Maintenance/statistics_agp2.png)

Sub AGP, cardul **Pentagon glicemie (CGP)** desenează sub formă de pentagon cinci indicatori ai glicemiei din ultimele 14 zile. Un pentagon mai mic înseamnă un control mai bun al glicemiei.

![Statistici: pentagonul glicemiei](../images/Maintenance/statistics_cgp.png)

### Fila Ciclu: tiparul ciclului DZT

**Tipar ciclu DZT** suprapune totalurile zilnice de insulină în cicluri de 28 de zile, pentru a vă ajuta să observați tipare care se repetă. Fiecare ciclu este desenat ca o linie (**Cicluri individuale**), împreună cu media lor.

- **DZT brută** / **DZT curățată**: alegeți doza zilnică totală așa cum a fost administrată sau DZT minus insulina pentru carbohidrați.
- **Decalaj de ciclu**: mută începutul ciclului (0 până la 27 de zile).

![Statistici: fila Ciclu cu tiparul ciclului DZT](../images/Maintenance/statistics_cycle.png)

Sunt necesare date pentru cel puțin 56 de zile (2 cicluri). Cu mai puține date, cardul afișează **Date insuficiente (necesită cel puțin 56 de zile pentru 2 cicluri)**. Tiparul este calculat numai când deschideți fila **Ciclu**, deoarece citește date din 168 de zile.

(aaps-screens-treatments)=
## Istoricul tratamentelor

Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal și selectați **Istoricul tratamentelor**. În această vizualizare puteți vedea și modifica istoricul următoarelor tratamente, fiecare pe propria filă (glisați rândul de file pentru a le vedea pe toate):

* Carbohidrați și bolusuri
* [Bolus extins](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
* Bazală temporară
* [Țintă temporară](../DailyLifeWithAaps/TempTargets.md)
* [Schimbare de profil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
* Careportal: notițe și înregistrări din careportal
* Mod de funcționare: istoricul stării buclei
* Înregistrare utilizator: alte notițe care nu sunt trimise la Nightscout

La sfârșitul fiecărui rând, pictograme mici arată de unde provin datele sau unde au fost trimise:
* Pictograma **Nightscout** (sigla Nightscout): datele provin din Nightscout sau au fost înregistrate în Nightscout
* Pictograma **Pompă**: datele provin din istoricul pompei (au fost procesate de pompă)
* Pictograma **Coș de gunoi**: înregistrarea a fost ștearsă (apare numai când afișați înregistrările șterse cu pictograma **ochi** din dreapta sus)

(screens-bolus-carbs)=
### Carbohidrați și bolusuri

![Carbohidrați și bolus](../images/Maintenance/TreatmentsView1.png)

În această filă puteți vedea jurnalul de bolusuri și carbohidrați. Pentru fiecare bolus (linia **1**) este afișat IOB-ul asociat rămas, lângă cantitatea de insulină. Originea bolusului poate fi:
* Masă (introdusă manual prin butoanele Insulină, Asistent Rapid sau Asistent bolusare)
* SMB, când se folosește funcția SMB

Înregistrările de carbohidrați (linia **2**) sunt afișate cu cantitatea lor în grame.

Dacă ați folosit [Asistentul bolusare](#aaps-screens-bolus-wizard) pentru a calcula doza de insulină, puteți apăsa textul „Calculator” de pe linia bolusului pentru a vedea detaliile calculului bolusului.

În funcție de pompa folosită, insulina și carbohidrații pot fi afișați pe un singur rând sau pe mai multe rânduri: unul pentru detaliile calculului, unul pentru carbohidrați și unul pentru bolusul propriu-zis.

Istoricul tratamentelor poate fi folosit pentru a corecta înregistrările greșite de carbohidrați (_de ex._ ați supraestimat sau subestimat carbohidrații). Rețineți că nu este posibil să modificați o înregistrare existentă; trebuie să urmați procedura de mai jos:

1. Verificați și rețineți COB și IOB actuale de pe ecranul principal.
2. În funcție de pompă, carbohidrații pot fi afișați împreună cu insulina pe un singur rând sau ca înregistrare separată (de ex. la Dana RS).
3. Eliminați înregistrarea cu cantitatea greșită de carbohidrați: apăsați pictograma coș de gunoi, selectați rândurile de eliminat, apoi apăsați din nou pictograma coș de gunoi pentru a finaliza.
4. Asigurați-vă că carbohidrații au fost eliminați, verificând din nou COB pe ecranul principal.
5. Faceți la fel pentru IOB dacă există un singur rând care conține carbohidrați și insulină.

   → Dacă carbohidrații nu sunt eliminați așa cum trebuie și adăugați carbohidrați suplimentari, așa cum se explică aici (6.), COB va fi prea mare și acest lucru poate duce la administrarea unei cantități prea mari de insulină.

6. Introduceți din nou cantitatea corectă de carbohidrați (**Tratamente → Carbohidrați** în navigarea de jos sau un buton **Carbohidrați** din [Lansare rapidă](#quicklaunch)) și asigurați-vă că setați ora corectă a evenimentului.
7. Dacă există un singur rând care conține carbohidrați și insulină, trebuie să adăugați și cantitatea de insulină. Asigurați-vă că setați ora corectă a evenimentului și verificați IOB pe ecranul principal după confirmarea noii înregistrări.

### Bazală temporară

![Bazală temporară](../images/Maintenance/TreatmentsView2.png)

**Bazalele temporare** aplicate de buclă sunt afișate aici. Când o înregistrare mai are un impact asupra IOB, informația este afișată lângă rată (linia **1**). Poate fi:
* IOB pozitiv dacă bazala temporară a fost mai mare decât cea setată în profil
* IOB negativ pentru o bazală temporară zero (ca la linia **1**) sau dacă bazala temporară a fost mai mică decât cea setată în profil

Ștergerea înregistrărilor afectează doar rapoartele dumneavoastră din Nightscout și probabil va denatura IOB-ul real - nu este recomandată.

În stânga unui rând, un S roșu înseamnă „Suspendare”: apare când bazala nu este administrată în acel moment. Aceasta este o situație normală, de exemplu, când se schimbă pompa.

### Țintă temporară

![Țintă temporară](../images/Maintenance/TreatmentsView3.png)

Istoricul țintelor temporare poate fi consultat aici.

### Schimbare de profil

![Schimbare de profil](../images/Maintenance/TreatmentsView4.png)

Istoricul schimbărilor de profil poate fi consultat aici. La fiecare schimbare de profil pot apărea mai multe înregistrări: linia **1**, stocată atât în istoricul NS, cât și în istoricul pompei, corespunde schimbării efective. Linia **2**, stocată în Nightscout dar nu în istoricul pompei, corespunde cererii de schimbare de profil făcută de utilizator.

Ștergerea înregistrărilor afectează doar rapoartele dumneavoastră din Nightscout și nu va schimba niciodată profilul curent.

Puteți folosi butonul **Clonați** afișat pe linia **2** pentru a face o copie a unei **schimbări de profil**. Consultați [Profilul dumneavoastră AAPS > Gestionarea profilurilor](#your-aaps-profile-clone-profile-switch) pentru mai multe informații.

### Careportal

![Careportal](../images/Maintenance/TreatmentsView5.png)

Această filă afișează toate notițele și înregistrările din careportal salvate în **AAPS**.

(AapsScreens-running-mode)=

(aaps-screens-running-mode)=
### Mod de funcționare

![Mod de funcționare](../images/Maintenance/TreatmentsView6.png)

Această filă arată istoricul schimbărilor de [stare a buclei](#AapsScreens-loop-status): deschisă, închisă, LGS, suspendată, deconectată.

### Înregistrare utilizator

![Înregistrare utilizator](../images/screens/treatments_user_entry.png)

Această filă listează acțiunile făcute în **AAPS** de utilizator sau de o **Automatizare** (schimbări ale modului buclei, schimbări de profil, tratamente, exporturi de setări...). Aceste înregistrări nu sunt trimise la Nightscout.

------

## Care este diferența dintre Nightscout și Tidepool?

Nightscout îl poate ajuta pe utilizator să stocheze datele **AAPS** și oferă o gamă largă de [instrumente de raportare](https://nightscout.github.io/nightscout/reports/).

În schimb, Tidepool îi permite utilizatorului să [își consulte datele](https://www.tidepool.org/viewing-your-data) și oferă o [partajare simplă cu echipa medicală](https://www.tidepool.org/providers/how-it-works#tidepool-data-platform).