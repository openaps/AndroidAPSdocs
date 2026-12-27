# Pompe și canule

## Schimbarea seturilor de infuzie: rezervoare de insulină și canule

Procedura descrisă mai jos este numai pentru pompe cu fir și nu se aplică pentru pompe plasture cum ar fi Omnipod, Medtrum Nano, Accu-Chek Solo șamd. Această procedură este uneori numită „schimbare de set”: o schimbare „completă” include rezervorul de insulină și canula, iar o schimbare „parțială” înseamnă doar schimbarea canulei.

Pompele plasture se umplu și se amorsează singure în propriul asistent de activare, iar canula lor se află deja în corp. **AAPS** nu oferă amorsare pentru ele: **Amorsare/Umplere** nu este afișat în foaia **Gestionați** și nici în Lansare rapidă. Excepția este [Equil](../CompatiblePumps/Equil5.3.md), care poate fi scoasă de pe placa de bază și amorsată în aer. Consultați pagina pompei dumneavoastră în [Pompele compatibile](../Getting-Started/CompatiblePumps.md).

Modificările cartușului fizic/rezervorului nu pot fi efectuate prin intermediul **AAPS** și trebuie efectuate direct prin intermediul pompei. Acestea trebuie să fie înregistrate manual în **AAPS**, odată terminate.

(pumps-cannulas-changing-reservoir-and-cannula)=
### Ghid pentru schimbarea atât a rezervorului pompei cât și a canulei

1. În **AAPS**, deconectați pompa: apăsați cercul glicemiei de pe ecranul principal pentru a deschide [modul de funcționare](#AapsScreens-loop-status) și selectați **Deconectați pompa** pentru 1 oră. Săgeata din jurul cercului glicemiei devine gri, cu un semn de pauză, iar pastila de profil arată că pompa este deconectată.

2. Schimbați fizic rezervorul de insulină: deconectați fizic pompa de corp și schimbați rezervorul/cartușul și canula conform instrucțiunilor fabricantului.

3. Amorsați/umpleți canula: aceasta se poate face direct prin pompă. Asigurați-vă că eliminați bulele de aer din tub.

4. Atașați noua canulă pe corp. Odată ce canula este introdusă și acul este îndepărtat, canula atașată are acum un mic spațiu de aer care trebuie, de asemenea, să fie amorsat. Pentru a anunța acest lucru în **AAPS** și a amorsa locul: deschideți **Amorsare/Umplere** (în panoul de stare extins de pe ecranul principal, în foaia **Gestionați** sau ca buton [Lansare rapidă](QuickLaunch.md)) și bifați **Înregistrați schimbarea locului pompei** și/sau **Înregistrați schimbarea cartușului de insulină**, după caz, pentru a înregistra schimbarea. Apăsați acum cantitatea implicită de amorsare a canulei de insulină (de obicei în jur de 0,3 U, dar verificați dacă valoarea este corectă pentru canula dumneavoastră) și selectați **OK**. Citiți mesajul rezumat și confirmați executarea amorsării apăsând **OK**.

   ![Amorsare/Umplere în foaia Gestionați, cu o pompă cu tub](../images/v4/Screens/manage_sheet_tube_pump.png)


5. Reconectați pompa în **AAPS**: apăsați pictograma gri cu ștecher și selectați **Reconectați pompa** pentru a continua bucla.

### Informații utile privind modificările de insulină/canulă

* Înregistrarea unei schimbări de loc al pompei resetează Autosens la 100%. De asemenea, resetează indicatoarele luminoase de stare și vârsta canulei și a insulinei de pe ecranul principal **AAPS**.

* Puteți seta sau ajusta cantitățile implicite de amorsare în setările **Amorsare/Umplere** — tastați „amorsare” în bara de căutare de pe ecranul principal pentru a le deschide (vezi [Preferințe](../SettingUpAaps/Preferences.md)). Vedeți instrucțiunile din cutia canulei pentru câte unități (în funcție de lungimea acului și lungimea tubului) ar trebui să fie amorsate pentru canulă.

* Insulina administrată cu funcția de amorsare nu este luată în considerare de **AAPS** la calcularea insulinei active (IOB) și este marcată în [Istoricul tratamentelor](#aaps-screens-treatments) ca „Amorsare”.
* **Amorsare/Umplere** funcționează și când pompa este [deconectată](#pumps-cannulas-disconnecting) în **AAPS**, așa că nu trebuie să reconectați pompa înainte de a amorsa un set nou. Este refuzată doar când pompa însăși raportează că este suspendată.

* Nici insulina administrată prin bolus direct de la pompă în timpul unei deconectări a pompei nu va fi luată în considerare de **AAPS**. Dacă administrați un bolus direct de la pompă în timp ce **AAPS** este deconectat, după reconectarea pompei puteți anunța această insulină (fără a o administra prin bolus) în dialogul **Insulină** (vezi mai jos [Pentru a anunța insulina administrată fără a bolusa propriu-zis](#pumps-cannulas-announce-insulin)).

### Canula, locul de perfuzare, tubulatura şi/sau problemele pompei

Dacă sunteți sigur că nu ați primit insulină o perioadă de timp, deși **AAPS** a înregistrat că ați primit, și știți exact când a început problema (_de ex._ scoateți canula și vedeți că a fost îndoită în timpul introducerii), puteți corecta acest lucru în **AAPS**. Rețineți însă că insulina ar fi putut fi totuși administrată, dar să acționeze lent dintr-un motiv oarecare.

```{admonition} Caution - Risk of Hypoglycemia
:class: danger
Ștergeți administrarea insulinei din **AAPS** numai cu precauție MAXIMĂ, în cazul în care insulina _a_ fost de fapt administrată și monitorizați-vă îndeaproape glicemia pentru următoarele 24 de ore.
```

Pentru a elimina bolusurile și SMB-urile despre care știți că nu au fost administrate, deschideți **meniul** (☰), selectați [Istoricul tratamentelor](#aaps-screens-treatments) și, în fila **Carbohidrați și bolusuri**, ștergeți prudent bolusurile înregistrate, începând din momentul incidentului. Aceasta va corecta valoarea „insulinei active” (IOB), esențială pentru calculele **AAPS**; dacă reveniți acum la ecranul principal, veți vedea că IOB a scăzut. Rețineți că nu puteți șterge insulina bazală pe care **AAPS** a calculat-o ca fiind administrată, deci aceasta va fi în continuare luată în considerare de **AAPS**.

În cazurile mai puțin evidente de probleme de administrare a insulinei, _de ex._ scurgeri, ocluzii sau tunelizare, în care nu sunteți sigur când a început problema sau credeți că o parte din insulină a fost administrată, trebuie să fiți atent. Puteți detecta aceste probleme simțind mirosul insulinei, observând un adeziv ud, constatând valori mari ale glicemiei sau primind o alarmă. Deoarece nu veți ști niciodată câtă insulină a ajuns în piele (și ar putea începe să acționeze după un timp), va fi greu de stabilit cantitatea corectă de insulină care trebuie scăzută din valoarea curentă a „insulinei active” (IOB). O strategie este să întrerupeți bucla timp de 5 ore (sau durata specifică de acțiune a insulinei) după ce ați rezolvat problema de administrare a insulinei, și reluare buclei după aceea. Acest lucru va asigura corectitudinea IOB după repornirea buclei.

(pumps-cannulas-disconnecting)=
## Deconectarea pompei pentru duș sau activitate

Dacă scoateți pompa pentru duș, baie, înot, sporturi de contact sau alte activități, trebuie să anunțați **AAPS** că nu se administrează insulină, pentru ca IOB să rămână corect. Pompa poate fi deconectată din [modul de funcționare](#AapsScreens-loop-status) de pe ecranul principal: apăsați cercul glicemiei și selectați **Deconectați pompa** cu durata de care aveți nevoie. Dacă activitatea durează mai mult decât s-a planificat, deschideți din nou același dialog și alegeți o durată nouă la **Deconectați pompa**: deconectarea este prelungită, iar noua durată începe din acest moment. Nu trebuie să reconectați mai întâi.

Deoarece nu primiți insulină în timp ce pompa este deconectată, trebuie să vă reconectați la fiecare două ore pentru a compensa bazala lipsă. Puteți face acest lucru reconectând pompa și administrând prin bolus cantitățile de bazală lipsă (_de ex._ din ultimele două ore), înainte de a deconecta din nou. Acest lucru ajută la evitarea lipsei severe de insulină care poate duce la cetoacidoză diabetică (CAD). Dacă este incomod să reconectați pompa în timpul activității (locul canulei este acoperit de un costum de neopren _etc._), luați în considerare o injecție cu stiloul. Această injecție manuală poate fi înregistrată în **AAPS** și nu trebuie înregistrată în momentul injectării (notați doar ora injectării), deoarece puteți anunța insulina și puteți seta retroactiv ora la care a fost administrată, atunci când reconectați pompa.

(pumps-cannulas-announce-insulin)=
## Pentru a anunța insulina administrată fără a bolusa propriu-zis

Pentru a anunța insulina administrată din pompă cât timp **AAPS** a fost deconectat, sau din injecții cu stiloul: deschideți [dialogul Insulină](#aaps-screens-buttons-insulin) (**Tratamente** în bara de navigare de jos, sau un buton Lansare rapidă), introduceți cantitatea în unități și activați **Bolusul doar va fi înregistrat (nu va fi administrat de pompă)**. Un rând **Timp** (setat la **Acum**) vă permite apoi să înregistrați ora reală a injecției: îl puteți ignora dacă injecția a fost făcută recent. Dacă bolusul a fost administrat cu ceva timp în urmă, folosiți **-** pentru a muta ora înapoi (_de ex._ -30 min) sau deschideți rândul cu săgeata de extindere pentru a alege data și ora exactă. **AAPS** va ține apoi cont de durata de acțiune a insulinei și va calcula în consecință insulina rămasă în sistem.

Dacă folosiți **AAPS** ca îngrijitor, puteți deconecta (și reconecta) pompa foarte ușor de la distanță prin [comandă SMS](../RemoteFeatures/SMSCommands.md), folosind comenzi precum „pump disconnect 120” și „pump connect 120”. Intervalul de timp pentru deconectarea de la distanță este de 1 - 120 de minute (în acest exemplu este de 120 de minute). Acest lucru este foarte util dacă telefonul cu **AAPS** nu vă este la îndemână, fiind ascuns într-o centură pentru pompă la un copil care aleargă spre complexul de înot, sau fiind păzit îndeaproape (sau folosit) de un adolescent.

## Reconectarea pompei după activitate

După o deconectare lungă (1 - 2 ore), este destul de frecvent ca **AAPS** să calculeze că aveți acum IOB negativ. Când reconectați pompa, în funcție de preferință/nivelul curent al glicemiei/alimentației planificate sau de activitatea ulterioară, puteți fie:

a) Reconectați pur și simplu pompa în **AAPS** (din gri în verde, pentru bucla închisă) și lăsați **AAPS** să înceapă din nou să administreze insulină

_sau_

b) Dacă doriți să fiți mai agresiv (de exemplu, dacă vă îndreptați spre hiperglicemie), puteți deschide [Asistentul bolusare](#aaps-screens-bolus-wizard) și puteți administra un bolus pentru zero carbohidrați, pentru a livra imediat ca bolus insulina lipsă calculată.

Ce strategie preferați este foarte personal, și se determină cel mai bine prin încercări și erori.


(Aapsscreens-site-rotation)=
## Rotație loc

**Gestionați → Rotație loc** deschide dialogul Rotație loc în modul de vizualizare:

- Cu cele două butoane de sus (pictograma canulei și pictograma senzorului) puteți afișa doar locurile canulei, doar locurile senzorului sau pe ambele
- Sunt disponibile toate evenimentele de schimbare a canulei și a senzorului din ultimele 45 de zile.
- Apăsați pe o zonă a corpului sau pe o singură intrare din lista de mai jos pentru a filtra lista cu intrările doar din zona selectată. Zona selectată va fi evidențiată cu o culoare verde deschis.
- Apăsați pictograma **creion** de lângă o intrare pentru a deschide vizualizarea de editare și a actualiza Locul de inserție, Săgeata sau Nota

![Mod de vizualizare](../images/SiteRotation/ViewMode.png)

- Pictograma **roată dințată** (dreapta sus) deschide setările: **Profil utilizator pentru rotația locurilor de pe corp** deschide un dialog în care alegeți **Bărbat**, **Femeie** sau **Copil**, iar comutatoarele **Gestionați rotația locului de infuzare al pompei** și **Gestionați rotația locației senzorului** stabilesc ce locuri gestionați.

![Setări](../images/SiteRotation/Settings.png)

![Dialogul Profil utilizator pentru rotația locurilor de pe corp](../images/SiteRotation/Type.png)

*Notă: această setare stabilește dacă dialogul Rotație loc (modul de editare) se deschide automat atunci când o nouă intrare este creată cu butonul „Amorsare/Umplere” sau cu butonul „Inserare senzor”.*

- Pentru schimbarea locului efectuată direct din pompă, trebuie să deschideți Modul de vizualizare și să editați noua intrare pentru a selecta locul și săgeata

Modul de editare vă permite să selectați Locul, Săgeata și Nota asociate intrării selectate:

- Intrarea editată este afișată sub imaginile corpului, cu pictograma tipului ei (canulă sau senzor)
- Vederile din față și din spate sunt afișate alăturat: apăsați zona în care l-ați plasat
- După ce un loc este selectat (evidențiat cu verde), lista de mai jos arată toate intrările făcute în acest loc în ultimele 45 de zile.

![Mod de editare](../images/SiteRotation/EditMode.png)

- Puteți adăuga o săgeată opțională apăsând pictograma săgeată din dreapta intrării: dialogul **Selectați săgeată** vă permite să specificați o sublocație sau orientarea pompei

![Poziție](../images/SiteRotation/EditModeSub.png)

- Puteți adăuga și o **Notă** despre locul selectat
- Apăsați pictograma **salvare** (dreapta sus) pentru a înregistra locul

Filtrarea se poate face grafic pe imagine sau apăsând un eveniment din listă Pentru a elimina filtrarea, apăsați pe imagine în afara oricărui loc

![Filtrare](../images/SiteRotation/Filtering.png)
