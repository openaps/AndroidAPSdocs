# Profilul dumneavoastră AAPS

**Profilul AAPS** este un set de patru parametri esențiali care definesc modul în care **AAPS** trebuie să administreze insulina ca răspuns la nivelurile glicemiei de la senzor. Acestea sunt principalii parametri pe care este construit **AAPS**. Pe măsură ce parcurgeți **Obiectivele**, veți debloca parametri modificabili suplimentari (cum ar fi setările SMB), dar performanța acestor funcții depinde de corectitudinea **profilului** dumneavoastră de bază. **Profilul** cuprinde:
* [ținte de glicemie](#profile-glucose-targets),
* [rate bazale](#your-aaps-profile-basal-rates) (BR),
* [factori de sensibilitate la insulină](#your-aaps-profile-insulin-sensitivity-factor) (ISF) și
* [rapoarte insulină-carbohidrați](#your-aaps-profile-insulin-to-carbs-ratio) (IC sau ICR).

```{admonition} Where did DIA go?
:class: note
**Durata de acțiune a insulinei (DIA)** nu mai face parte din **profilul** dumneavoastră. Ea se setează acum pentru fiecare insulină în parte — consultați [Gestionați → Setări insulină](#Config-Builder-insulin-dia).
```

Ca parte a gestionării cu **AAPS**, utilizatorii trebuie să evalueze și să verifice continuu corectitudinea setărilor **profilului**. Se recomandă să parcurgeți setările în ordinea în care sunt prezentate aici. Scopul este de a obține o setare corectă înainte de a-o schimba pe alta. Lucrați mai degrabă în pași mici, decât să faceți schimbări mari dintr-o dată. Nu uitați să activați noul profil după fiecare modificare. [Faceți regulat o copie de siguranță a setărilor **profilului**](#YourAapsProfile_Profile-backup) prin exportul setărilor.

Setările **profilului** dumneavoastră interacționează între ele - puteți avea setări „greșite” care funcționează bine împreună în anumite circumstanțe, dar nu și în altele. De exemplu, dacă o bazală prea mare coincide cu un **CR** prea mare. Aceasta înseamnă că trebuie să luați în considerare fiecare setare în parte și să verificați că funcționează armonios împreună într-o varietate de situații.

Puteți folosi [Autotune](https://autotuneweb.azurewebsites.net/) pentru a vă ghida, cu toate că nu trebuie urmărit orbește: este posibil să nu funcționeze bine pentru dumneavoastră sau în toate circumstanțele.

```{admonition} Your diabetes may vary
:class: note
**Profilurile** variază semnificativ de la o persoană la alta.

Pentru ratele bazale (BR), factorii de sensibilitate la insulină (ISF) și rapoartele insulină-carbohidrați (IC sau ICR), valorile absolute și tendințele necesarului de insulină variază semnificativ de la o persoană la alta, în funcție de biologie, sex, vârstă, condiție fizică etc., precum și de factori pe termen mai scurt, cum ar fi boala și efortul fizic recent. Pentru mai multe îndrumări în acest sens, cartea [„Bright Spots and Landmines”](https://diatribe.org/bright-spots-and-landmines/) de Adam Brown este o carte excelentă de citit.

```

Ultimii patru parametri (ținte de glicemie, rate bazale, factori de sensibilitate la insulină și rapoarte insulină-carbohidrați) pot fi setați la valori diferite, modificate din oră în oră dacă este necesar, pe parcursul a 24 de ore.

![Modificarea bazalei din oră în oră](../images/MaxDailyBasal2.png)

Mai jos sunt prezentate capturi de ecran din **AAPS** cu un profil _exemplu_. Rețineți că profilul exemplu de mai jos arată un număr mare de puncte orare. Când începeți să folosiți **AAPS**, profilul dumneavoastră este probabil mult mai simplu.

![Exemplu de profil activ](../images/v4/Profiles/Profile-Example-Active.png)

(profile-glucose-targets)=
## Ținte de glicemie

### Descriere

**Ținta de glicemie** este o valoare esențială și toate calculele **AAPS** se bazează pe ea. Este diferit de intervalul țintă în care de obicei intenționați să vă mențineți valorile glicemiei. Ținta este folosită în calculele **AAPS**: dacă **AAPS** prevede că **glicemia** dumneavoastră va ajunge în afara intervalului țintă, va acționa pentru a vă readuce în interval.

Țintele pot fi definite în limitele respective:

|       | Țintă _joasă_           | Țintă _ridicată_          |
| ----- | ----------------------- | ------------------------- |
| Minim | 4,4 mmol/L sau 80 mg/dL | 5 mmol/L sau 90 mg/dL     |
| Maxim | 10 mmol/L sau 180 mg/dL | 11,1 mmol/L sau 200 mg/dL |

### Impact

Dacă ținta din **profilul** dumneavoastră este foarte largă (de exemplu 3 mmol/L [50 mg/dL] sau mai mult), veți observa adesea puțină acțiune **AAPS**. Aceasta deoarece nivelul **glicemiei** este prevăzut să se afle undeva în acel interval larg și, prin urmare, este puțin probabil ca **AAPS** să aplice rate bazale temporare.

### Cum se setează

**Figura de mai jos** arată un exemplu despre cum poate fi setată ținta într-un profil **AAPS**.

![Țintă](../images/v4/Profiles/Profile_Target.png)

Țintele de **glicemie** se stabilesc în funcție de preferințele și nevoile dumneavoastră personale. De exemplu, dacă vă temeți de hipoglicemii noaptea, puteți seta ținta puțin mai sus, la 117 mg/dL (6,5 mmol/L), de la 21:00 la 7:00. Dacă doriți să vă asigurați că aveți o cantitate suficientă de insulină la bord (IOB) dimineața, înainte de bolusul pentru micul dejun, este posibil să stabiliți o țintă mai mică de 81 mg/dl (4,5 mmol/l) de la 7 la 8 dimineața.

Când sunteți în [buclă deschisă](#KeyAapsFeatures-OpenLoop), mai ales în timp ce parcurgeți [primele obiective](../SettingUpAaps/CompletingTheObjectives.md), o țintă cu interval larg poate fi o opțiune bună cât timp învățați cum se comportă **AAPS** și vă ajustați **profilul**.<br/> Când sunteți în [buclă închisă](#KeyAapsFeatures-ClosedLoop) (începând cu **[Obiectivul 6](#objectives-objective6)**), se recomandă reducerea intervalului până când aveți o singură țintă pentru fiecare moment al zilei (țintă _Joasă_ = țintă _Ridicată_), pentru a vă asigura că **AAPS** reacționează prompt la fluctuațiile **glicemiei**.

(your-aaps-profile-basal-rates)=

## Rate bazale

### Descriere

Rata dumneavoastră bazală de insulină (unități/oră) furnizează insulina de fond, menție nivelurile glicemiei stabile în absența alimentelor sau a exercițiului fizic.

Pompa de insulină eliberează cantități mici de insulină cu acțiune rapidă la fiecare câteva minute, pentru a împiedica ficatul să elibereze prea mult glucoză și pentru a deplasa glucoza în celulele organismului. Insulina bazală constituie, de obicei, între 40-50% din doza dumneavoastră zilnică totală (DZT), în funcție de dietă, și de obicei urmează un ritm circadian, cu un vârf si o vale în ceea ce privește necesarul de insulină pe parcursul a 24 de ore. Pentru mai multe informații, capitolul 6 din [„Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) de Gary Scheiner este foarte util.

Majoritatea educatorilor în diabet de tip 1 (și persoanele cu diabet de tip 1!) sunt de acord că ar trebui să lucrați mai întâi la corectarea ratelor bazale, înainte de a încerca să optimizați ISF și ICR.

### Impact

Ratele bazale exacte vă permit să vă treziți în interval, și să săriți peste mese - sau să mâncați - mai devreme sau mai târziu în cursul zilei, fără să aveți hiperglicemii sau hipoglicemii.

O rată bazală prea mare poate duce la valori mici ale glicemiei. Și invers.

**AAPS** își ia ca „linie de bază” rata bazală implicită. În cazul în care rata bazală este prea mare, un "bazală temporară zero" va fi considerată ca un IOB mai negativ decât ar trebui. Acest lucru va face ca **AAPS** să administreze ulterior mai multe corecții decât ar trebui, pentru a aduce în final IOB la zero.

Astfel, o rată bazală prea mare va crea **glicemii** mici atât cu rata implicită, cât și după câteva ore, când **AAPS** corectează către țintă.

Invers, o rată bazală prea mică poate duce la glicemii mari și la imposibilitatea de a aduce nivelurile la țintă.

### Cum se setează

**Figura de mai jos** arată un exemplu despre cum pot fi setate ratele bazale într-un profil **AAPS**.

![Rate bazale](../images/v4/Profiles/Profile_BasalRates.png)

Setarea corectă a ratelor bazale se face prin încercări și erori și trebuie făcută în consultare cu echipa dumneavoastră de diabet.

Există metode de testare a bazalei, care de obicei presupun observarea ratelor bazale și a necesarului de insulină în timpul unui post <u>intermitent</u> de 24 de ore. Deși trebuie să testați ratele bazale pe toată durata zilei, nu se recomandă să țineți post 24 de ore la rând. Aceasta deoarece organismul declanșează mecanisme, cum ar fi hormonii, pentru a compensa. O metodă recomandată este să țineți post în 3 zile diferite, câte 8 ore.

Metoda recomandată este suspendarea buclei (pentru siguranță puteți seta AAPS pe [**LGS**](#KeyAapsFeatures-LGS) pentru a evita hipoglicemiile, ca la îndeplinirea [obiectivului 6](#objectives-objective6)), ceea ce va reveni la rata bazală de fond implicită. Observați cum se schimbă **glicemia**: dacă scade, rata bazală este prea mare. Și invers.<br/> O metodă alternativă (poate mai dificilă) este să lăsați bucla să funcționeze și să urmăriți cum se schimbă **IOB**. Dacă **IOB** este negativ, rata bazală este prea mare. Și invers. Rețineți că această metodă se bazează pe **ISF** pentru a corecta **glicemia** și depinde astfel de alte valori, care trebuie să fie setate rezonabil de bine pentru ca metoda să reușească.<br/> O altă modalitate de a ajusta ratele bazale este să urmăriți acțiunea buclei în timpul nopții, când toți carbohidrații activi (COB) s-au epuizat. Această metodă este deosebit de utilă pentru copii, când postul este dificil sau necesarul de insulină se schimbă des. [Dr. Saleh Adi de la Tidepool](https://www.youtube.com/watch?v=-fpWnGRhLSo) oferă metode utile pentru analiza liniilor glicemiei de peste noapte, în vederea optimizării ratelor bazale.

Consultați [aici](../GettingHelp/ProfileTuning.md) cum să ajustați profilul bazal, analizând tiparele în bucla închisă.

Când acționați pe baza rezultatului testării bazalei, modificările în **profil** trebuie făcute cu 1-2 ore (în funcție de tipul de insulină) înainte de creștere/scădere. Repetați testul de câte ori este nevoie, până când sunteți mulțumit de setările **ratelor bazale**.

(your-aaps-profile-basal-not-compatible)=
#### Mesaj: „Rata bazală nu este compatibilă cu pompa curentă”

Fiecare pompă are limite: o rată bazală minimă și una maximă pe care le poate administra și, pentru unele pompe (de exemplu Dana, Accu-Chek Combo, Medtronic și Diaconn G8), rate bazale care se pot schimba doar la ora fixă. **AAPS** verifică profilul dumneavoastră față de pompa pe care o folosiți, **după** aplicarea procentajului ales.

Dacă o rată bazală este în afara acestor limite, ecranul **Activați** afișează acest mesaj, iar butonul **Activați** rămâne gri:

![Ecranul Activați cu mesajul "Rata bazală nu este compatibilă cu pompa curentă"](../images/v4/Profiles/profile_activate_pump_incompatible.png)

De exemplu, cu o rată bazală de 0,10 U/h pe timpul nopții și un procentaj de profil de 35 %, **AAPS** ar trebui să administreze 0,035 U/h. Aceasta este mai puțin decât poate administra o pompă Dana (0,04 U/h).

Pentru a rezolva, fie:

* alegeți alt procentaj: unul **mai mare** dacă o rată bazală devine prea mică, unul **mai mic** dacă o rată bazală devine prea mare, fie
* [editați profilul](#your-aaps-profile-create-and-edit-profiles) și schimbați rata bazală.

Editorul de profil permite începerea ratelor bazale doar la ora fixă. O rată bazală care începe de exemplu la 06:30 poate proveni doar dintr-un profil mai vechi, de exemplu după ce treceți la o pompă care nu o acceptă.

(your-aaps-profile-insulin-sensitivity-factor)=

## Factor de sensibilitate la insulină (FSI)

### Descriere

Factorul de sensibilitate la insulină (uneori numit factor de corecție) este un indicator al cantității de glucoză din sânge care va fi redusă cu 1 unitate de insulină.

**În unități mg/dL:** Dacă aveți un **ISF** de 40, fiecare unitate de insulină va reduce glicemia cu aproximativ 40 mg/dL (de exemplu, glicemia va scădea de la 140 mg/dL la 100 mg/dL).

**În unități mmol/L:** Dacă aveți un **ISF** de 1,5, fiecare unitate de insulină va reduce glicemia cu aproximativ 1,5 mmol/L (de exemplu de la 8 mmol/L la 6,5 mmol/L).

Din aceste exemple vedeți că cu cât valoarea **ISF** este _mai mică_, cu atât sunteți mai puțin sensibil la insulină. Deci, dacă reduceți ISF de la 40 la 35 (mg/dL) sau de la 1,5 la 1,3 (mmol/L), aceasta se numește adesea întărirea **ISF**. Invers, creșterea valorii **ISF** de la 40 la 45 (mg/dL) sau de la 1,5 la 1,8 (mmol/L) înseamnă slăbirea **ISF**.

### Impact

Un **ISF mai mic / mai puternic** (de ex. 40 în loc de 50) înseamnă că insulina vă scade **glicemia** mai puțin pe unitate. Aceasta duce la o corecție mai agresivă / mai puternică din partea buclei, cu **mai multă insulină**. Dacă **ISF** este prea puternic (valoare mică), aceasta poate duce la **glicemie** mică.

Un **ISF mai mare / mai slab** (de ex. 45 în loc de 35) înseamnă că insulina vă scade **glicemia** mai mult pe unitate. Aceasta duce la o corecție mai puțin agresivă / mai slabă din partea buclei, cu **mai puțină insulină**. Dacă **ISF** este prea slab (valoare mare), aceasta poate duce la **glicemie** mare.

**Exemplu:**
* **Glicemia** este 190 mg/dL (10,5 mmol/L) și ținta este 100 mg/dL (5,6 mmol/L).
* Deci doriți o corecție de `190 - 100 = 90 mg/dL` sau `10,5 - 5,6 = 4,9 mmol/L`
* Dacă `ISF = 30` -> `90 / 30 = 3` sau `ISF = 1.63` -> `4.9 / 1.63 = 3`: 3 unități de insulină
* Dacă `ISF = 45` -> `90 / 45 = 2` sau `ISF = 2.45` -> `4.9 / 2.45 = 2`: 2 unități de insulină

Un **ISF** prea mic (deci mai agresiv, ceea ce nu este neobișnuit) poate duce la „supracorecții”, deoarece **AAPS** calculează că utilizatorul are nevoie de mai multă insulină pentru a corecta o **glicemie** mare decât este necesar de fapt. Aceasta poate duce la niveluri ale glicemiei în „montagne russe” (mai ales în timpul postului), după cum se vede în imaginea de mai jos. În această situație, valoarea **ISF** trebuie mărită pentru ca **AAPS** să fie mai puțin agresiv. Astfel, **AAPS** va administra doze de corecție mai mici și va evita supracorectarea unei **glicemii** mari, care duce la o **glicemie** mică.

![ISF prea mic](../images/v4/Profiles/isf.jpg)

Invers, un **ISF** setat prea mare poate duce la subcorecții, adică **glicemia** rămâne peste țintă – lucru vizibil mai ales în timpul nopții.

### Cum se setează

Consultați **figura de mai jos** pentru un exemplu despre cum pot fi setate valorile ISF într-un profil **AAPS**.

![ISF în profil](../images/v4/Profiles/Profile_ISF.png)

Un punct de plecare de bază pentru determinarea FSI pe timpul zilei este să-l bazați pe doza dumneavoastră zilnică totală (DZT), prin utilizarea regulii 1700 (94). Mai multe detalii se găsesc în capitolul 7 din [„Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) de Gary Scheiner.

| 1700 (dacă măsurați în mg/dL) sau 94 (mmol/L) / DZT = ISF aproximativ.<br/><br/>Exemplu: DZT = 40 U<br/>ISF aproximativ (mg/dL) = 1700/40 = 43<br/>ISF aproximativ (mmol/L) = 94/40 = 2,4 |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                                                                                                                                                                                                                   |

Presupunând că nivelurile bazale sunt corecte, puteți testa acest lucru suspendând bucla, verificând că **IOB** este zero și luând câteva tablete de glucoză pentru a ajunge la un nivel „ridicat” stabil.

Apoi luați o cantitate estimată de insulină (conform valorii actuale 1/ISF) pentru a ajunge la ținta de glicemie.

Aveți grijă deoarece acest lucru este adesea stabilit prea jos. Prea mic înseamnă că 1 U va scădea glicemia mai repede decât era de așteptat.

(your-aaps-profile-insulin-to-carbs-ratio)=

## Raport insulină carbohidrați (ICR)

### Descriere

**ICR** arată câte grame de carbohidrați sunt acoperite de o unitate de insulină.

Unele persoane folosesc și **I:C** ca abreviere în loc de **ICR** sau vorbesc despre raportul carbohidrați: **CR**.

Spre exemplu, un raport insulină-carbohidrați 1-10 (1:10) înseamnă că faceți 1U insulină la fiecare 10 grame de carbohidrați. O masă de 25 g de carbohidrați ar necesita 2,5 U de insulină.

Dacă **ICR** este mai slab (valoare mai mare), de exemplu 1:20, ar fi nevoie de doar 0,5 U de insulină pentru a acoperi 10 g de carbohidrați. O masă de 25 g de carbohidrați ar necesita 25/20 = 1,25U de insulină.

Este obișnuit să existe **ICR** diferite în momente diferite ale zilei, din cauza nivelurilor hormonale și a activității fizice. Multe persoane constată că au cel mai mic/puternic **ICR** în jurul micului dejun, deoarece tind să fie mai rezistente la insulină. Astfel, de exemplu, **ICR** al unui adult ar putea fi 1:8 la micul dejun, 1:10 la prânz și 1:10 la cină, dar aceste tipare nu sunt universale, iar unele persoane sunt mai rezistente la insulină la cină și au atunci nevoie de un **ICR** mai puternic/mai mic.

> **NOTĂ:**
> 
> În unele țări europene, se utilizează unități de pâine pentru determinarea cantității de insulină necesară pentru alimente. La început, o unitate de pâine era egală cu 12 g de carbohidrați; mai târziu, unele țări au trecut la 10 g de carbohidrați.
> 
> În acest model s-a stabilit cantitatea de carbohidrați și cantitatea de insulină a fost variabilă. ("Cât insulină este necesară pentru a acoperi o felie de pâine?")
> 
> Când folosiți **ICR**, cantitatea de insulină este fixă, iar cantitatea de carbohidrați este variabilă. („Câte grame de carbohidrați pot fi acoperite de o unitate de insulină?”)
> 
> Exemplu:
> 
> Factorul unitate de pâine (BU = 12g carbohidrați): 2,4 U/BU -> Aveți nevoie de 2,4 unități de insulină atunci când mâncați o unitate de pâine.
> 
> **ICR** corespunzător: 12g / 2,4 U = 5,0 g/U -> 5,0g de carbohidrați pot fi acoperiți cu o unitate de insulină.
> 
> Factor BU 2,4 U / 12 g   ===>   IC = 12 g / 2,4 U = 5,0 g/U
> 
> Tabele de conversie sunt disponibile online, de exemplu [aici](https://www.mylife-diabetescare.com/files/media/03_Documents/11_Software/FAS/SOF_FAS_App_KI-Verha%CC%88ltnis_MSTR-DE-AT-CH.pdf).

### Impact

Un **ICR mai mic / mai puternic** înseamnă mai puțină mâncare per unitate, adică primiți mai multă insulină pentru o cantitate fixă de carbohidrați. De asemenea, poate fi numit "mai agresiv". Dacă IC este prea puternic, primiți prea multă insulină, ceea ce poate duce la **glicemii** mici.

Un **ICR mai mare / mai slab** = mai multă mâncare per unitate, adică primiți mai puțină insulină pentru o cantitate fixă de carbohidrați. De asemenea, poate fi numit "mai puțin agresiv". Dacă IC este prea slab, primiți mai puțină insulină decât aveți nevoie, ceea ce poate duce la **glicemii** mari.

### Cum se setează

**Figura de mai jos** arată un exemplu de **ICR** al unui utilizator și cum poate fi setat într-un **profil AAPS**. La introducerea acestor valori, introducem a doua parte a raportului, astfel încât un raport insulină-carbohidrați de 1:3,5 se introduce simplu ca „3,5”.

![ICR în profil](../images/v4/Profiles/Profile_ICR.png)

Dacă, după ce o masă a fost digerată și **IOB** a revenit la zero, **glicemia** rămâne mai mare decât înainte de masă, este probabil ca **ICR** să fie prea slab (_adică_ numărul este prea mare și ar trebui scăzut treptat). Invers, dacă **glicemia** este mai mică decât înainte de masă, **ICR** este prea puternic (_adică_ numărul este prea mic și ar trebui crescut treptat).

Presupunând că ratele bazale sunt corecte, puteți testa verificând că **IOB** este zero și că vă aflați în țintă, mâncând carbohidrați cunoscuți exact și luând o cantitate estimată de insulină pe baza raportului insulină-carbohidrați actual. Cel mai bine este să mâncați alimente pe care le consumați în mod normal la acea oră din zi și să le numărați cu precizie carbohidrații.

## Întrebări frecvente despre profil

```{contents} Common questions related to the Profile
:depth: 1
:local: true
```

### Despre importanța corectitudinii profilului dumneavoastră

**De ce ar trebui să încerc să am setări corecte în profil? Nu poate bucla să se ocupe singură de asta?**

O buclă închisă hibridă _poate_ încerca să ajusteze administrarea insulinei pentru a reduce controlul glicemic slab care rezultă din valori incorecte ale **profilului**. Poate face acest lucru, spre exemplu, prin întreruperea administrării insulinei dacă urmează să faceți hipoglicemie. Totuși, puteți obține un control glicemic mult mai bun dacă setările **profilului** dumneavoastră sunt deja cât mai apropiate de ceea ce are nevoie organismul dumneavoastră. Acesta este unul dintre motivele pentru care **AAPS** folosește obiective în etape, pentru a trece de la pomparea în buclă deschisă către bucla închisă hibridă. În plus, vor fi momente în care va trebui să deschideți bucla (încălzirea senzorului, defectarea senzorului _etc._), uneori în miezul nopții, și veți dori să aveți setările corecte pentru aceste situații.

Dacă începeți cu **AAPS** după ce ați folosit un alt sistem de pompare în buclă deschisă sau închisă, aveți deja o idee rezonabilă despre ce valori să folosiți pentru ratele bazale (**BR**), factorii de sensibilitate la insulină (**ISF**) și rapoartele insulină-carbohidrați (**ICR**).

Dacă treceți de la injecții (MDI) la **AAPS**, este o idee bună să citiți mai întâi despre cum se face trecerea de la MDI la pompă și să planificați și să faceți trecerea cu atenție, împreună cu echipa dumneavoastră de diabet. [„Pumping insulin”](https://amzn.eu/d/iaCsFa2) de John Walsh și Ruth Roberts și [„Think like a Pancreas”](https://amzn.eu/d/iVU0RGe) de Gary Scheiner sunt foarte utile.

### Ce cauzează vârfuri mari de după masă în bucla închisă?
În primul rând, verificați rata bazală și faceți un test pentru rata bazală fără carbohidrați. Dacă este corect și **glicemia** scade sub țintă după ce carbohidrații sunt complet absorbiți, încercați să setați în **AAPS** o țintă temporară „mănânc în curând” cu ceva timp înaintea mesei sau gândiți-vă la un moment potrivit pentru pre-bolus, împreună cu medicul dumneavoastră endocrinolog. <br/> Dacă **glicemia** este prea mare după masă și rămâne prea mare după ce carbohidrații sunt complet absorbiți, luați în considerare scăderea **ICR** împreună cu medicul dumneavoastră endocrinolog. Dacă **glicemia** este prea mare cât timp există **COB** și prea mică după ce carbohidrații sunt complet absorbiți, gândiți-vă la creșterea **ICR** și la un moment potrivit pentru pre-bolus, împreună cu medicul dumneavoastră endocrinolog.

### Sunt blocat la glicemie mare și bucla nu mă coboară
Motivele posibile pentru care **AAPS** nu administrează suficientă insulină sunt:
* **ISF** nu este suficient de puternic
* Este posibil ca rata bazală să nu fie suficient de puternică
* Este posibil să intervină o setare de siguranță, cum ar fi **maxIOB**. Sau **SMB** este dezactivat în acest moment, în funcție de setările dumneavoastră.
* A fost configurată o automatizare care a anulat deciziile **AAPS**.

Consultați și [Ajustarea profilului AAPS](../GettingHelp/ProfileTuning.md).

### Am IOB negativ, este o problemă?
**IOB** negativ înseamnă că cantitatea absolută de insulină (bazală + bolus) din organismul dumneavoastră este mai mică decât bazala. Va face ca **AAPS** să trimită mai multă insulină imediat ce **glicemia** începe să crească, deoarece consideră că lipsește insulină, ceea ce poate duce ulterior la **glicemie** mică.

Iată câteva motive pentru care puteți avea IOB negativ și ce puteți face:
* o bazală prea puternică: ajustați **profilul**
* prea mult bolus la masa anterioară: ajustați **profilul** sau verificați dacă faceți bolusul la momentul potrivit.
* DIA setat prea scurt pentru tipul dumneavoastră de insulină, ceea ce duce la acumularea insulinei: ajustați-l în [Gestionați → Setări insulină](#Config-Builder-insulin-dia)
* activitate fizică: data viitoare, luați în considerare folosirea unui [Procentaj al profilului](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) mai mic în timpul activității, pentru a ține cont de sensibilitatea crescută.

## Gestionarea profilurilor

```{contents} Operations that you can perform on your **Profiles** in **AAPS**
:depth: 1
:local: true
```
(your-aaps-profile-create-and-edit-profiles)=
### Crearea și editarea profilurilor

În **AAPS** v4, profilurile dumneavoastră se găsesc pe ecranul **Gestionați** (navigarea de jos) → **Profil**, afișate ca un carusel de carduri care se derulează prin glisare, cu o bară de acțiuni (**➕ Adăugați**, **✏️ Editați**, **⧉ Clonați**, **🗑️ Ștergeți**, **▶ Activați**). Pentru gestionarea și activarea unui profil, consultați [Gestionarea și activarea profilurilor](#ProfileSwitch-manage-v4). Veniți din **AAPS** v3, unde profilurile aveau propria filă? Consultați [Ce s-a schimbat în AAPS v4](#v4changes-manage).

Apăsarea pe **✏️ Editați** deschide editorul. Setați **numele** și **unitățile** profilului, apoi completați cele patru programe folosind filele:

- **IC** — raport insulină-carbohidrați (g/U)
- **ISF** — factor de sensibilitate la insulină
- **BAS** — rate bazale
- **ȚINTĂ** — interval țintă

![Editorul de profil — filele IC / ISF / BAS / ȚINTĂ](../images/setup-wizard/Wizard-Profile-IC.png)

Fiecare program este o listă de **blocuri de timp**: adăugați un bloc, setați ora de început și valoarea, apoi **Salvați**.

Dacă faceți modificări în **profil**, asigurați-vă că editați **profilul** corect: cardul profilului în uz este marcat **ACTIV**, dar cardul selectat pe ecran poate fi altul.

(your-aaps-profile-profile-from-scratch-for-a-kid)=
### Crearea unui profil de la zero pentru un copil

[Ajutorul de profil](#aaps-screens-profile-helper) (meniul ☰ → **Ajutor de profil**) vă poate ajuta să creați un profil pentru un copil (până la 18 ani).

**Notă importantă:**

**Asistentul de profil este menit să vă ajute să găsiți profilul inițial pentru copilul dumneavoastră. Chiar dacă se bazează pe seturi de date de la două spitale diferite, discutați întotdeauna cu echipa medicală înainte de a folosi un profil nou!**

Asistentul de profil oferă seturi de date de la două spitale diferite pentru copii pentru a găsi profilul inițial pentru copilul dumneavoastră de până la 18 ani. Dacă introduceți o vârstă peste 18 ani, se folosește profilul pentru vârsta de 18 ani, iar greutatea nu este cerută: introduceți TDD.

![Asistent Profil Copii 1](../images/v4/Profiles/ProfileHelperKids1.png)

1. Asigurați-vă că vă aflați în fila **Profilul 1**.
2. În **Tip profil**, asigurați-vă că este selectat „Profil implicit”.
3. Ajustați profilul implicit (bazat pe setul de date al spitalului) prin introducerea vârstei copilului și a dozei totale zilnice de insulină **sau** a greutății.
4. Treceți la fila **Profilul 2**.
5. Apăsați **Tip profil** și selectați „Profil implicit DPV”.
6. Ajustați profilul implicit DPV (bazat pe alt set de date de spital) introducând vârsta copilului, Total DZT și procentul de bazală. Rețineți că setul de date DPV oferă doar **rate bazale**, deci IC și ISF sunt afișate ca zero pentru acest profil.
7. Deschideți fila **Comparație**. Va fi afișată comparația celor două profiluri ajustate (consultați captura de ecran de mai jos).
8. Dacă doriți să începeți să ajustați profilul pe baza uneia dintre aceste sugestii, folosiți butonul **Clonați** din partea de jos a comparației.

![Asistent Profil Copii 2](../images/v4/Profiles/ProfileHelperKids2.png)

### Schimbarea de profil

Consultați [Schimbarea de profil și procentajul profilului](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).

(your-aaps-profile-clone-profile-switch)=
### Clonarea unei schimbări de profil într-un profil nou

![Schimbare de profil](../images/Maintenance/TreatmentsView4.png)

[Istoricul tratamentelor](#aaps-screens-treatments) arată toate **schimbările de profil** anterioare. Când mergeți la fila **Schimbare de profil**, puteți folosi o **schimbare de profil** anterioară ca bază pentru a crea un **profil** nou. În acest caz, decalajul orar și procentajul vor fi aplicate noului profil local. Folosiți butonul **Clonați** afișat pe linia **2**.

Puteți acum merge la [ecranul Profil](#your-aaps-profile-create-and-edit-profiles) (**Gestionați → Profil**) pentru a edita profilul nou creat.

(YourAapsProfile_Profile-backup)=
### Copia de siguranță a profilului

Fiind o setare esențială a sistemului dumneavoastră de buclă, **profilurile** dumneavoastră sunt foarte sensibile și nu doriți în niciun caz să le pierdeți.

* **Profilurile** dumneavoastră sunt stocate în baza de date **AAPS**.
* Când **NSClientV3** este configurat (consultați [Sincronizare](#SetupWizard-synchronization-with-the-reporting-server-and-more)), **profilurile** dumneavoastră sunt încărcate automat și în Nightscout.
* Ele fac parte și din [setările exportate](../Maintenance/ExportImportSettings.md). Așa că asigurați-vă că aveți o copie de siguranță într-un loc sigur.

### Editarea profilurilor din Nightscout

De la **AAPS** 4.0.2, **AAPS** nu preia modificările de **Profil** făcute în editorul de profil Nightscout (vedeți [Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode)). Editați **Profilul** în **AAPS** sau pe un **AAPSClient** asociat.

(your-aaps-profile-compare-profiles)=
### Compararea a două profiluri

Puteți folosi și [Ajutorul de profil](#aaps-screens-profile-helper) (meniul ☰ → **Ajutor de profil**) pentru a compara două profiluri sau schimbări de profil diferite (procentajul unuia dintre profilurile dumneavoastră folosit anterior într-o [schimbare de profil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)).

![Ajutor de profil 1](../images/v4/Profiles/ProfileHelper1.png)

1. Asigurați-vă că vă aflați în fila **Profilul 1**.
2. În **Tip profil**, selectați „Profil disponibil” pentru a alege între toate **profilurile** stocate.
3. Alegeți **profilul** pe care doriți să îl comparați.
4. Treceți la fila **Profilul 2**.
5. În **Tip profil**, selectați „Schimbare de profil” pentru a alege din istoricul tuturor **schimbărilor de profil**.
6. Alegeți **schimbarea de profil** cu care doriți să comparați.
7. Deschideți fila **Comparație**. Va fi afișată comparația celor două profiluri (consultați captura de ecran de mai jos).

![Ajutor de profil 2](../images/v4/Profiles/ProfileHelper2.png)
