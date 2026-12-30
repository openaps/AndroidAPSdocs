# Ținte temporare

## Ce sunt țintele temporare și unde le pot stabili și configura?

O **țintă temporară** (pe scurt **TT**) este o funcție **AAPS** care permite utilizatorului să modifice [intervalul țintă de **glicemie**](#profile-glucose-targets) pentru activități planificate. Acest lucru se realizează prin modificarea de către **AAPS** a administrării de insulină a utilizatorului.

O țintă de glicemie, în special dacă este doar pe termen scurt (sub 4 ore), nu trebuie să fie *valoarea reală* pe care vă așteptați sau pe care doriți să o atingă glicemia; este mai degrabă o modalitate bună de a indica **AAPS** să fie mai mult sau mai puțin agresiv, păstrând în același timp glicemia în interval.

Țintele temporare pot fi definite în aceste limite:

|       | Țintă temporară         |
| ----- | ----------------------- |
| Minim | 4 mmol/L sau 72 mg/dL   |
| Maxim | 10 mmol/L sau 180 mg/dL |

**AAPS** oferă trei presetări integrate de **țintă temporară**, potrivite pentru exercițiu fizic (**Exercițiu fizic**), mese (**Mănânc în curând**) și hipoglicemie estimată (**Hipoglicemie**). Acestea se găsesc pe ecranul **Țintă temporară** (**Gestionați** → **Țintă temporară**), pe care îl puteți deschide și apăsând pur și simplu **indicatorul de țintă** de pe ecranul principal.

Utilizatorii ar trebui să aibă așteptări realiste privind rezultatele care pot fi obținute atunci când aleg o **țintă temporară** în **AAPS**. Succesul atingerii țintei dorite de **glicemie** variază în funcție de mai mulți factori, de exemplu: fiabilitatea setărilor **AAPS** ale utilizatorului, controlul general al **glicemiei**, **IOB**, sensibilitatea la insulină, rezistența la insulină, nivelul efortului depus în timpul exercițiului fizic și așa mai departe.

O **țintă temporară** poate necesita aproximativ 30 de minute sau mai mult pentru a atinge ținta dorită de **glicemie**. **AAPS** nu poate atinge o țintă de **glicemie** cu efect imediat, iar utilizatorii trebuie să țină cont de acest lucru când aleg o **țintă temporară**.

Secțiunile de mai jos rezumă funcțiile **Țintei temporare - Exercițiu fizic**, **Țintei temporare - Mănânc în curând** și **Țintei temporare - Hipoglicemie**. Valorile afișate sunt cele implicite din fabrică — puteți [ajusta fiecare presetare](#TempTargets-change-preset-defaults) după nevoile dumneavoastră.

### TT - Exercițiu fizic

![TT Exercițiu fizic](../images/v4/TempTarget/TempTarget2.png)

**Ținta de glicemie (presetare implicită, ajustabilă)**

AAPS va încerca să atingă 140 mg/dL sau 7,8 mmol/L timp de 1 h 30 min

**Alte aspecte pe care utilizatorii ar putea dori să le ia în calcul la alegere**:

În funcție de nivelul **glicemiei**, **AAPS** va „reduce” insulina administrată pentru a atinge ținta de **glicemie**. Dacă ținta de **glicemie** nu este în interval (adică se află peste ținta de **glicemie** aleasă în **Profilul** utilizatorului), atunci **AAPS** poate menține bazala activă.

În modul buclă închisă, **SMB**:

- *poate fi* dezactivat (detalii mai jos); și/sau
- bazala poate fi activată dacă **AAPS** are **IOB** negativ sau < 0.

Utilizatorii pot dori să ia în considerare și:

- *alegerea* acestei **TT** cu 1-2 ore înainte de exercițiul fizic planificat, pentru a asigura un IOB redus (momentul potrivit pentru această TT diferă de la o persoană la alta); și
- *alegerea* unui profil temporar (redus) pe durata activității planificate, pentru a asigura un **IOB** redus;
- *asigurarea* că **TT** este programată să fie *dezactivată* puțin înainte de exercițiul fizic, deoarece **IOB** este deja redus, iar unii utilizatori au o creștere rapidă a **glicemiei** după exercițiu; și

### TT - Mănânc în curând

![TT Mănânc în curând](../images/v4/TempTarget/TempTarget1.png)

**Ținta de glicemie (presetare implicită, ajustabilă)**

AAPS va încerca să atingă 90 mg/dL sau 5,0 mmol/L timp de 45 de minute

**Alte aspecte pe care utilizatorii ar putea dori să le ia în calcul la alegere**:

În modul buclă închisă, **SMB**:

- va rămâne activat; și/sau
- bazala poate fi activată și în funcție de setările **Profilului** utilizatorului.

În funcție de nivelul **glicemiei**, **AAPS** va „crește” insulina administrată, în limitele parametrilor setărilor **AAPS** ale utilizatorului, pentru a atinge ținta dorită de **glicemie**.

### TT - Hipoglicemie

![TT Hipoglicemie](../images/v4/TempTarget/TempTarget3.png)

**Ținta de glicemie (presetare implicită, ajustabilă)**

AAPS va încerca să atingă 160 mg/dL sau 8,9 mmol/L timp de 1 oră

**Alte aspecte pe care utilizatorii ar putea dori să le ia în calcul la alegere**:

În modul buclă închisă, **SMB**:

- *poate fi* dezactivat (detalii mai jos); și/sau
- bazala poate fi activată dacă **AAPS** are **IOB** negativ sau < 0.

(TempTargets-manage-v4)=

## Stabilirea și gestionarea țintelor temporare (Gestionați → Țintă temporară)

În **AAPS** v4, gestionați **presetările** TT și porniți o țintă temporară din ecranul **Gestionați** (navigarea de jos) → **Țintă temporară** (*„Gestionați și stabiliți ținte temporare”*).

![Ecranul Țintă temporară — caruselul de presetări, editorul și bara de acțiuni](../images/v4/TempTarget/tt_management.png)

Ecranul are trei părți:

1. **Caruselul de presetări** (sus) — glisați printre presetările TT. Fiecare card arată **numele**, **ținta** și **durata** presetării; TT-ul care rulează în prezent este evidențiat.
2. **Editorul** (la mijloc) — **Ținta temporară** și **Durata** care vor fi aplicate efectiv, plus data/ora de **Activare**.
3. **Bara de acțiuni** (jos) — **➕ adăugare**, **ștergere** și butonul **▶ activare**.

Selectarea unui card de presetare încarcă **ținta** și **durata** acesteia în editor.

```{note}
**Presetări integrate și personalizate**

Presetările integrate — **Mănânc în curând**, **Exercițiu fizic** și **Hipoglicemie** — există întotdeauna și **nu pot fi șterse** (le puteți totuși modifica valorile și le puteți salva). Presetările create de dumneavoastră sunt **personalizate** și pot fi editate sau șterse liber.
```

### Activarea unei ținte temporare

Glisați la presetarea dorită (valorile ei se încarcă în editor), ajustați opțional **ținta**/**durata** în editor, apoi apăsați **▶ Activați**. O confirmare arată exact ținta, durata și motivul, înainte de pornirea oricărei acțiuni:

![Activation confirmation](../images/v4/TempTarget/TempTarget8.png)

După ce confirmați, ținta temporară pornește imediat (sau la ora de **Activare** aleasă) și rulează pe **durata** stabilită.

```{important}
**Editarea valorilor este o modificare unică — nu schimbă presetarea**

**Ținta** și **durata** din editor sunt valorile pe care **Activați** le va folosi *chiar acum*. Dacă le modificați, modificarea este **temporară**: se aplică doar acestei activări și **nu modifică presetarea salvată**. Astfel puteți „ajusta și activa” o TT unică (de exemplu, activați *Exercițiu fizic* cu o țintă puțin diferită astăzi) fără a modifica permanent presetarea.
```

### Salvarea modificărilor unei presetări

Dacă *doriți* să păstrați o valoare editată, **Salvați**-o: când editorul diferă de presetarea selectată, în bara de instrumente de sus apare o pictogramă **Salvați**. Apăsarea ei salvează **ținta** și **durata** curente (și numele, pentru presetările personalizate) în presetarea selectată. Pentru presetările integrate apare în bara de acțiuni și un buton **Reveniți la valorile implicite** (↺): acesta restabilește valorile implicite ale presetării.

![Ecranul Țintă temporară cu pictograma Salvați și butonul Reveniți la valorile implicite](../images/v4/TempTarget/tt_preset_save_revert.png)

Deci regula practică este:

- **Activați** → folosiți valorile **o singură dată** (presetarea rămâne neschimbată).
- **Salvați** → valorile devin **noile valori implicite** ale presetării.

Pentru a readuce o presetare integrată la forma din fabrică, selectați-o și apăsați butonul **↺ Reveniți** — apare în bara de acțiuni doar pentru o presetare **integrată** ale cărei valori diferă în prezent de cele din fabrică și restabilește **ținta** și **durata** originale ale presetării.

### Adăugarea și eliminarea presetărilor

- **➕ Adăugare** — creează o **presetare personalizată nouă** din valorile curente ale editorului. Noul card apare în carusel.
- **Ștergere** — elimină presetarea **personalizată** selectată. Presetările integrate (*Mănânc în curând*, *Exercițiu fizic*, *Hipoglicemie*) nu pot fi șterse.

Dacă aveți cel puțin două presetări **personalizate**, le puteți schimba și ordinea în carusel: apăsați pictograma **Reordonați** (⇅) din bara de sus, deplasați cardul din centru cu **butoanele de mutare ◀ / ▶**, apoi confirmați cu **✓**. Presetările integrate își păstrează locul — pot fi mutate doar cele personalizate. (Comenzile arată la fel ca la [reordonarea profilurilor](ProfileSwitch-ProfilePercentage.md).)

Presetările dumneavoastră fac parte din configurația sincronizată, deci sunt partajate între dispozitivul principal și clienții asociați.

### Alte moduri de a stabili o țintă temporară

O țintă temporară poate fi stabilită și fără a deschide acest ecran:

- cu **comutatoarele TT din dialogul Carbohidrați** — vedeți [mai jos](#TempTargets-carbs-dialog),
- cu un **buton de presetare din [bara de instrumente Lansare rapidă](QuickLaunch.md)** — categoria *Ținte Temporare Presetate* din *Configurați Lansarea Rapidă* oferă un buton cu o singură apăsare pentru fiecare dintre presetările dumneavoastră,
- de pe un **ceas Wear OS**: [selectorul Țintă temporară](#WearOsSmartwatch-temp-target-picker) afișează lista tuturor presetărilor dumneavoastră, iar [panoul Țintă temporară](#WearOsSmartwatch-wear-os-tiles) are butoane pentru cele pe care le folosiți cel mai des,
- de pe un **client** asociat — vedeți [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md),
- ca parte a unui **[scenariu](Scenes.md)** (acțiunea *Țintă temporară*), sau
- dintr-o regulă de **Automatizare** (*Porniți o țintă temporară* / *Opriți ținta temporară*).

Cât timp rulează un [scenariu](Scenes.md), ținta temporară aparține scenariului: o țintă temporară nouă este refuzată pe toate aceste căi, cu excepția unei ținte temporare **Hipo**. Schimbați în schimb ținta în scenariu — vedeți [Ce nu puteți schimba cât timp rulează un scenariu](#scenes-locks).

* * *

(TempTargets-where-can-i-select-a-temp-target)=

## Unde pot alege o țintă temporară?

Cea mai rapidă metodă este să apăsați **indicatorul de țintă** de pe ecranul principal (acesta arată intervalul țintă curent):

![Indicatorul de țintă de pe ecranul principal](../images/v4/TempTarget/TempTarget6.png)

Se deschide ecranul **Țintă temporară** descris mai sus — glisați la o presetare și apăsați **▶ Activați**. Același ecran poate fi deschis și prin **Gestionați** → **Țintă temporară**.

(TempTargets-carbs-dialog)=

Când introduceți carbohidrați, nu este nevoie să deschideți deloc ecranul **Țintă temporară**: **dialogul Carbohidrați** (**Tratamente** → **Carbohidrați**) are în partea de sus comutatoarele **Porniți ținta temporară pentru hipoglicemie**, **Porniți ținta temporară pentru mâncare în curând** și **Porniți ținta temporară pentru activitate**. Activați unul și presetarea corespunzătoare este activată odată cu introducerea carbohidraților:

![Comutatoarele TT din dialogul Carbohidrați](../images/v4/TempTarget/TempTarget5.png)

```{note}
**TT Hipoglicemie automată**

Dacă deschideți **dialogul Carbohidrați** în timp ce glicemia este sub 72 mg/dL (4 mmol/L), **AAPS** preselectează pentru dumneavoastră comutatorul **Porniți ținta temporară pentru hipoglicemie** (cu excepția cazului în care rulează deja o țintă temporară mai ridicată, cu o durată rămasă mai lungă).
```

(TempTargets-change-preset-defaults)=

## Unde pot schimba ținta temporară implicită și o pot înlocui cu preferințele mele?

**Ținta** și **durata** fiecărei presetări se editează direct pe ecranul **Țintă temporară** — nu mai există o intrare separată în preferințe pentru aceasta:

1. Deschideți ecranul **Țintă temporară** (apăsați indicatorul de țintă sau **Gestionați** → **Țintă temporară**).
2. Glisați la presetarea pe care doriți să o schimbați.
3. Ajustați **Ținta temporară** și/sau **Durata** în editor.
4. Apăsați pictograma **Salvați** care apare în bara de instrumente de sus.

![Editarea unei presetări — pictograma Salvați în bara de instrumente, Reveniți în bara de acțiuni](../images/v4/TempTarget/TempTarget7.png)

Cât timp editorul diferă de valorile din fabrică ale unei presetări integrate, în bara de acțiuni apare și un buton **↺ Reveniți** — apăsați-l pentru a restabili ținta și durata originale ale presetării.

## Cum anulez o țintă temporară?

Cât timp rulează o țintă temporară, indicatorul de țintă de pe ecranul principal arată ținta și timpul rămas. Apăsați-l — pe ecranul **Țintă temporară**, presetarea care rulează este evidențiată ca **ACTIV**, iar un buton roșu **✗ Renunțați** apare la capătul barei de instrumente de jos, imediat în stânga butonului **▶ Activați**. Apăsați-l și confirmați:

![Anularea unei ținte temporare în curs](../images/v4/TempTarget/TempTarget9.png)

O țintă temporară în curs poate fi oprită și de pe un **ceas Wear OS**, de pe un **client** asociat sau printr-o regulă de **Automatizare** (*Opriți ținta temporară*).

(TempTargets-hypo-temp-target)=

## Țintă temporară - Hipoglicemie

**Ținta temporară - Hipoglicemie** permite **AAPS** să prevină hipoglicemia utilizatorului prin reducerea administrării de insulină. Dacă utilizatorul estimează că **glicemia** sa va scădea prea mult: de obicei, **AAPS** ar trebui să gestioneze situația, dar mult depinde de stabilitatea setărilor **AAPS** ale utilizatorului. O **Țintă temporară - Hipoglicemie** permite utilizatorului să anticipeze scăderea estimată și să indice **AAPS** să reducă insulina.

Uneori, după ce se consumă carbohidrați pentru tratarea hipoglicemiei, **glicemia** utilizatorului poate crește rapid, iar **AAPS** va corecta creșterea rapidă a **glicemiei** prin activarea **SMB**-urilor.

Unii utilizatori doresc să evite administrarea de **SMB**-uri în timpul **Țintei temporare - Hipoglicemie**. Acest lucru se realizează dezactivând *„Activați SMB cu ținte temporare ridicate”* în **Setări** → **OpenAPS SMB** (vedeți mai jos):

- Avansat, obiectivul 9: utilizatorul poate activa *„Ținta temporară ridicată crește sensibilitatea”* pentru **ținte temporare** de 100 mg/dL (5,6 mmol/L) sau mai mari în OpenAPS SMB, iar **AAPS** va fi mai sensibil.

- Avansat, obiectivul 9: utilizatorul poate dezactiva *„Activați SMB cu ținte temporare ridicate”*, astfel încât, chiar dacă **AAPS** are COB > 0, „Activați SMB cu ținte temporare joase” sau „Activați SMB întotdeauna” sunt activate și OpenAPS SMB este activ, **AAPS** nu va administra SMB cât timp sunt active ținte temporare ridicate.

Notă: dacă deschideți **dialogul Carbohidrați** în timp ce glicemia este sub 72 mg/dL sau 4 mmol/L, **AAPS** preselectează automat comutatorul **Porniți ținta temporară pentru hipoglicemie**.

(TempTargets-activity-temp-target)=

## Țintă temporară - Exercițiu fizic

Înainte și în timpul exercițiului fizic, utilizatorul poate avea nevoie de o țintă mai ridicată pentru a preveni hipoglicemia în timpul activității.

Pentru a simplifica **Ținta temporară - Exercițiu fizic**, utilizatorul poate configura o **Țintă temporară - Exercițiu fizic** implicită, care crește nivelurile **glicemiei** prin reducerea insulinei administrate, pentru a încetini scăderea **glicemiei** și a evita hipoglicemia.

Utilizatorii noi **AAPS** pot avea nevoie să experimenteze și să personalizeze setările implicite ale **Țintei temporare - Exercițiu fizic**, pentru a optimiza această funcție în funcție de nevoile lor. Fiecare persoană este diferită când vine vorba de obținerea unui control stabil al glicemiei în timpul exercițiului fizic. Consultați și [secțiunea despre sport din FAQ](#FAQ-sports).

Unii utilizatori preferă să activeze și o **schimbare de profil** (adică un profil sub 100 % pentru a reduce insulina administrată de **AAPS**) înainte și în timpul **Țintei temporare - Exercițiu fizic**. Puteți porni ambele într-un singur pas: apăsați numele profilului de pe ecranul principal, apăsați butonul rotund **▶**, stabiliți un **Procentaj** sub 100 % și o **Durată**, apoi activați **Țintă temporară / Exercițiu fizic**. Vedeți [Schimbarea procentajului profilului](#ProfileSwitch-change-percentage).

Avansat, obiectivul 9: utilizatorii pot activa *„Ținta temporară ridicată crește sensibilitatea”* pentru **ținte temporare** de 100 mg/dL (5,6 mmol/L) sau mai mari în OpenAPS **SMB**. O țintă de 99 mg/dL (5,5 mmol/L) este o țintă normală, nici ridicată, nici scăzută. Atunci **AAPS** este mai sensibil.

În plus, dacă *„Activați SMB cu ținte temporare ridicate”* este dezactivat, **AAPS** nu va administra **SMB**-uri, chiar dacă COB > 0, *„Activați SMB cu ținte temporare joase”* sau *„Activați SMB întotdeauna”* sunt activate și OpenAPS **SMB** este activ.

(TempTargets-eating-soon-temp-target)=

## Țintă temporară - Mănânc în curând

**Ținta temporară - Mănânc în curând** poate ajuta la o scădere ușoară a **glicemiei** și asigură suficient **IOB** înainte de masă.

Acesta poate fi un instrument important pentru utilizatorii care nu fac prebolus; totuși, eficiența **Țintei temporare - Mănânc în curând** depinde de mai mulți factori, printre care: setările utilizatorului, dacă urmează o dietă săracă în carbohidrați și dacă folosesc o insulină cu acțiune rapidă (de exemplu Fiasp sau Lyumjev) pentru a nu mai avea nevoie de prebolus. De regulă, până când capătă experiență cu **AAPS**, utilizatorii ar trebui să se aștepte să facă un prebolus când folosesc **Ținta temporară - Mănânc în curând**, mai ales dacă mănâncă o dietă bogată în carbohidrați.

Puteți citi mai multe despre „modul Mănânc în curând” în articolul ['How to do “eating soon” mode'](https://diyps.org/2015/03/26/how-to-do-eating-soon-mode-diyps-lessons-learned/) (în engleză) sau [aici](https://diyps.org/tag/eating-soon-mode/).

Avansat, [obiectivul 9](#objectives-objective9): dacă folosiți OpenAPS SMB și ați activat *„Ținta temporară scăzută scade sensibilitatea”*, **AAPS** funcționează puțin mai agresiv. Pentru această opțiune, **ținta temporară** trebuie să fie de 98 mg/dL (5,4 mmol/L) sau mai mică.

## Cum dezactivez SMB în timpul țintelor temporare?

Pentru a face acest lucru, deschideți **Setări** → **OpenAPS SMB** și dezactivați *„Activați SMB cu ținte temporare ridicate”*.

![Preferința Activați SMB cu ținte temporare ridicate](../images/v4/TempTarget/TempTargetSMB.png)

Astfel, **AAPS** nu va administra **SMB**-uri, chiar dacă COB > 0, *„Activați SMB cu ținte temporare joase”* sau *„Activați SMB întotdeauna”* sunt activate și OpenAPS SMB este activ.