# Document de referință pentru cadranul personalizat

Această pagină este destinată celor care proiectează cadrane noi. Ea listează toate cuvintele-cheie și funcțiile disponibile atunci când doriți să creați sau să animați un cadran nou.

- Funcțiile și cheile noi disponibile în Custom Watchface V2 (Wear apk 3.3.0 sau mai nou) sunt disponibile [aici](#cwf-reference-new-v2-features)

## Formatul cadranului personalizat

Cadranul personalizat este un format deschis, conceput pentru AAPS și asociat noului cadran „AAPS (Custom)” disponibil pe ceas.

Fișierul cadranului este un simplu fișier zip, dar, pentru a fi recunoscut ca fișier de cadran, fișierul zip trebuie să conțină următoarele fișiere:

- Un fișier imagine numit CustomWatchface (poate fi un fișier bitmap `CustomWatchface.jpg`, `CustomWatchface.png` sau o imagine vectorială `CustomWatchface.svg`). Acest fișier este pictograma mică folosită pentru selectarea cadranului când apăsați butonul „Încărcați cadranul”, precum și imaginea vizibilă în pluginul Ceas din AAPS.
- Un fișier numit `CustomWatchface.json` (vedeți [Structura JSON](#cwf-reference-json-structure) mai jos). Acest al doilea fișier este fișierul principal, care conține toate informațiile necesare pentru crearea cadranului. Acest fișier json trebuie să fie valid (probabil este punctul cel mai delicat când editați manual fișierul într-un editor de text, deoarece o virgulă lipsă sau în plus este suficientă pentru a strica formatul json). Acest fișier JSON trebuie să includă și un bloc `"metadata"` cu o cheie `"name"` care are o valoare nevidă. Acesta va fi numele cadranului dumneavoastră personalizat (vedeți [Setările de metadate](#cwf-reference-metadata-settings) mai jos)
- dimensiunea acestui fișier zip trebuie să fie cât mai mică (sub aproximativ 500kb). Dacă acest fișier este prea mare, va fi pur și simplu blocat și nu va fi transmis către ceas.

Fișierul zip poate conține și câteva fișiere de resurse suplimentare:

- Nume de fișiere codate dur pentru imaginile folosite în vizualizările standard incluse în cadran (precum `Background`, `CoverChart`... vedeți [Lista fișierelor de resurse codate dur](#cwf-reference-list-of-hardcoded-resource-files) mai jos). Toate aceste fișiere pot fi în format `jpg`, `png` sau `svg`. dar pentru majoritatea dintre ele va trebui să folosiți `png` sau `svg`, care acceptă transparența (fișierele jpg sunt mai mici decât cele png, dar nu au transparență). Rețineți că cea mai bună calitate, la cea mai mică dimensiune, se obține în general cu fișiere svg (format vectorial).
- Fișiere de resurse suplimentare cu nume libere. Aceste fișiere suplimentare pot fi fișiere imagine sau fișiere de font (pentru fonturi se acceptă formatele `ttf` și `otf`). Rețineți că, pentru aceste fișiere suplimentare, `filename` (fără extensie) va fi folosit ca keyValue în fișierul JSON, pentru a specifica unde sau când trebuie folosite aceste fișiere.
  - fișierele imagine sunt adesea folosite ca fundal pentru vizualizările de text sau pentru animații dinamice (de exemplu nivelul bateriei de la 0% la 100%)
  - fișierele de font vă permit să folosiți fonturi speciale în cadranul dumneavoastră

(cwf-reference-json-structure)=

## Structura JSON

Fișierele JSON pot fi editate în editorul de text Notepad (sau notepad++; preferați notepad++, care recunoaște JSON și folosește formatare cu culori)

- conține chei de tip șir de caractere `"string_key":` și valori ale cheilor, care pot fi șiruri de caractere precum `"key value"`, numere întregi, valori booleene precum `true` sau `false`, sau blocuri de date.
- fiecare valoare este separată de o virgulă `,`
- Un bloc de date începe cu `{`  și se termină cu `}`
- fișierul json este un bloc întreg, deci începe cu `{` și se termină cu `}`, iar în interiorul acestui fișier toate blocurile încorporate sunt asociate unei `"key"` care trebuie să fie unică în bloc
- Pentru a îmbunătăți lizibilitatea fișierului json, acesta este în general indentat (fiecare cheie nouă este pe o linie nouă, fiecare bloc nou este deplasat la dreapta cu 4 spații)

(cwf-reference-metadata-settings)=

### Setările de metadate

Acest bloc este primul bloc inclus în fișierul json și este obligatoriu. Conține toate informațiile asociate acestui cadran, precum numele, autorul, data creării sau actualizării, versiunea autorului sau versiunea pluginului.

Mai jos este un exemplu de bloc de metadate:

```text
"metadata": {
    "name": "Default Watchface",
    "author": "myName",
    "created_at": "07\/10\/2023",
    "author_version": "1.0",
    "cwf_version": "1.0",
    "comment": "Default watchface, you can click on EXPORT WATCHFACE button to generate a template"
},
```

Rețineți că `/`, folosit pentru dată, este un caracter special. Pentru a fi recunoscut corect în fișierul json, trebuie să puneți înaintea lui un caracter de „escape” `\`

În unele fișiere json puteți vedea o cheie suplimentară `"filename"`. Această cheie este creată sau actualizată automat când cadranul personalizat este încărcat în AAPS (este folosită pentru a arăta utilizatorului numele fișierului zip din dosarul exports), deci o puteți șterge din blocul de metadate.

(cwf-reference-general-parameter-settings)=

### Setări generale ale parametrilor

După primul bloc cu metadate, veți seta câțiva parametri generali (vezi [Lista parametrilor generali](#cwf-reference-list-of-general-parameters) de mai jos), aceasta vă permite să setați culori grafice (carbohidrați, bolus, valorile glicemiei șamd), dar și culorile implicite pentru valoarea în interval, hiperglicemie sau hipoglicemie (culori implicite ale valorii glicemiei și săgeți)

Mai jos este un exemplu de parametri generali

```text
"highColor": "#FFFF00",
"midColor": "#00FF00",
"lowColor": "#FF0000",
"lowBatColor": "#E53935",
"carbColor": "#FB8C00",
"basalBackgroundColor": "#0000FF",
"basalCenterColor": "#64B5F6",
"gridColor": "#FFFFFF",
"pointSize": 2,
"enableSecond": true,
```
(cwf-reference-imageview-settings)=

### Setări ImageView

Imaginea personalizată poate fi ajustată folosind numele de fișier corect, asociat fiecărui ImageView inclus în structura cadranului personalizat. Blocul json servește doar la definirea poziției, a dimensiunii, a vizibilității și, opțional, la ajustarea culorii:

Mai jos este un exemplu de bloc Image pentru second_hand (în acest caz, în fișierul zip nu este inclusă nicio imagine, deci se va folosi imaginea implicită a secundarului, dar cu o culoare personalizată).

```text
"second_hand": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "visibility": "visible",
    "color": "#BC906A"
}
```
Pentru ca second_hand să fie colorat cu culoarea implicită a glicemiei (lowRange, midRange sau highRange), trebuie doar să modificați ultima linie cu keyValue `bgColor`

```json
    "color": "bgColor"
```

(cwf-reference-textview-settings)=

### Setări TextView

TextView are mai mulți parametri disponibili decât ImageView: puteți ajusta rotația (număr întreg în grade), textsize (număr întreg în pixeli), gravity (pentru a defini dacă textul va fi centrat (valoare implicită) sau aliniat la stânga sau la dreapta), puteți seta font, fontStyle și fontColor, precum și culoarea de fundal a TextView

```text
"basalRate": {
    "width": 91,
    "height": 32,
    "topmargin": 133,
    "leftmargin": 249,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#BDBDBD"
},
```
Țineți cont că dacă nu doriți să gestionați o singură vizualizare de pe ceas, apoi puneți tasta `"vizibilitate"` pentru `"dus"` dar, de asemenea, setați dimensiunea și poziția în afara zonei vizibile astfel:

```text
"second": {
    "width": 0,
    "height": 0,
    "topmargin": 0,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "gone",
    "textsize": 46,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#BDBDBD"
},
```
Dacă dimensiunea și poziția se află în zona vizibilă, puteți observa un „licăr” al valorii ascunse în timpul reîmprospătării cadranului.

Dacă doriți să personalizați imaginea de fundal a unei vizualizări text, apoi puteți folosi cheia `"fundal":` și să puneți numele imaginii incluse în fișierul zip ca valoare cheie, puteți de asemenea să schimbați culoarea de fundal folosind cheia `"culoare:"`.

```json
"background": "fileName"
```

Aveți și 4 vizualizări de text speciale (numite freetext1 până la freetext4), care au un parametru specific `"textvalue":` ce poate fi folosit, de exemplu, pentru a seta o etichetă

(cwf-reference-chartview-settings)=

### Setări ChartView

Vizualizarea grafic este o vizualizare foarte specială, care poate avea în comun unii parametri cu ImageView sau cu TextView...

Setările standard pentru această vizualizare sunt foarte simple:

```text
"chart": {
    "width": 400,
    "height": 170,
    "topmargin": 230,
    "leftmargin": 0,
    "visibility": "visible"
},
```
Cei 2 parametri suplimentari pe care îi puteți include pentru vizualizarea grafic sunt o culoare de fundal (implicit transparent), cu cheia `"color"`, sau o imagine de fundal, cu cheia `"background"`.

(cwf-reference-how-to-build-watchface)=

## Cum să construiți/proiectați primul dumneavoastră cadran

### Instrumente necesare

- Editor de text: sfatul meu este să folosiți NotePad++ (sau echivalent), care este un editor de text simplu, dar are avantajul că vedeți textul formatat cu coduri de culoare, deci este mai ușor să detectați erorile. orice editor de text simplu va face treaba. Deoarece scopul este ajustarea informațiilor json.
- Editor de imagini (bitmap și/sau vectorial)
  - Dacă folosiți bitmap
    - Editorul de imagini trebuie să poată gestiona transparența (necesară pentru toate imaginile aflate deasupra fundalului) și formatul png (dacă folosiți imagini bitmap)
    - Imaginea de fundal poate fi în format jpg (mai mic decât png)
    - Editorul de imagini trebuie să vă permită să măsurați în pixeli obiectele grafice (poate fi un simplu pătrat) (sus, stânga, lățime, înălțime)
    - Editorul de imagini trebuie să vă poată arăta culorile cu codul RRGGBB în hexazecimal
    - Editorul de imagini trebuie să poată redimensiona imaginea la 400px x 400px (este foarte important să lucrați cu această rezoluție)
  - Dacă folosiți imagini vectoriale
    - Imaginea vectorială trebuie exportată în format svg

### Obțineți un șablon, ca să nu porniți de la zero

Când doriți să proiectați primul cadran, cel mai bine este să porniți de la cadranul implicit (astfel aveți garanția că folosiți ultima versiune, cu toate vizualizările disponibile ordonate corect)

- Puteți obține fișierul zip apăsând butonul „Exportați șablonul” din pluginul Ceas (Wear); fișierul zip se află în dosarul AAPS/exports
- Rețineți că, pentru a vedea butoanele Cadran personalizat, trebuie să aveți un ceas conectat la AAPS (ceasul este oricum necesar pentru a verifica, testa și ajusta cadranul personalizat)

Cadranul implicit este foarte simplu, iar fișierul zip va conține doar 2 fișiere:

- CustomWatchface.png (imaginea cadranului implicit, pentru selectarea cadranului)
- CustomWatchface.json

### Organizați fișierele pe computer

Cel mai simplu este să aveți telefonul conectat la computer și să lucrați cu două dosare anume:

- un explorator deschis într-un dosar anume, care va conține toate fișierele (json, imagini bitmap, imagini vectoriale, fonturi) și fișierul CustomWatchface.zip
- un alt explorator (sau o structură de navigare ajustată) deschis la dosarul Phone/AAPS/exports

În acest fel, lucrul este foarte simplu: de fiecare dată când ajustați fișierul json cu un editor de text sau o imagine cu un editor de imagini (bitmap sau vectorial), trebuie doar să:

1. salvați modificările în fiecare aplicație
2. trageți și plasați toate fișierele în fișierul CustomWatchface.zip
3. trageți și plasați CustomWatchface.zip în dosarul AAPS/exports al telefonului
4. trimiteți CustomWatchface către ceas pentru a verifica rezultatul

### Inițializarea personalizării cadranului

Primul pas este să definiți un nume pentru cadran (necesar pentru a-l selecta ușor la testare) și să începeți să ajustați cheile de metadate de la începutul fișierului json

Apoi va trebui să definiți ce informații doriți să afișați, deci care vizualizări trebuie să fie vizibile sau ascunse.

- veți folosi secundele sau nu?
- doriți să proiectați un ceas analogic sau unul digital (sau ambele...)

Acum puteți începe să modificați fișierul json, setând cheia `"visibility":` a fiecărei vizualizări la `"visible"` sau `"gone"` (după cum doriți să păstrați sau nu vizualizarea)

Puteți începe și să ajustați aproximativ marginile de sus și din stânga, lățimea și înălțimea, pentru a începe organizarea cadranului (aceste valori vor fi ajustate mai târziu cu editorul de imagini)

Notă: totul este proiectat într-un **dreptunghi de 400px x 400px**. Deci toate elementele vor fi poziționate în coordonate absolute în interiorul acestei dimensiuni.

Când proiectați primul cadran, trebuie să știți că totul este organizat pe straturi, de la fundal spre față, deci fiecare vizualizare (ImageView sau TextView) poate ascunde ceva aflat în spatele ei...



![Straturile CustomWatchface](../images/CustomWatchface_1.jpg)



Apoi, în fișierul json, toate vizualizările sunt ordonate de la fundal spre față (acest lucru vă ajută să țineți minte ce se află în spatele a ce...)

Dacă proiectați sau ajustați primul dumneavoastră cadran personalizat, începeți cu lucruri simple: schimbați vizibilitatea unor vizualizări, includeți o imagine de fundal dedicată fără a modifica fișierul json...

### Gestionarea culorilor

În fișierul json veți avea mai multe chei pentru specificarea culorilor: `"color"`, `"fontColor"` pentru vizualizări, dar și `"highColor"`, `"midColor"`, `"lowColor"`, ... (vedeți [Lista parametrilor generali](#cwf-reference-list-of-general-parameters))

Culorile sunt specificate cu un câmp text care începe cu `#`, urmat de valorile RRGGBB (Roșu, Verde, Albastru) în format hexazecimal:

- `"#FFFFFF"` este alb, `"#000000"` este negru, `"#FF0000"` este roșu...

Puteți include și 2 valori suplimentare pentru stratul alfa și puteți specifica un nivel de transparență (AARRGGBB):

- `"#00000000"` este complet transparent, iar `"#FF000000"` este complet opac (deci `"#FF000000"` este echivalent cu `"#000000"`)

Puteți folosi și valoarea specială a cheii `"bgColor"`, pentru a folosi automat `"highColor"`, `"midColor"`, `"lowColor"`, specificate în parametrii generali, în funcție de valoarea glicemiei:

- `"fontColor": "bgColor",` va seta automat culoarea fontului vizualizării în funcție de valoarea glicemiei
- Rețineți că vizualizările `sgv` (pentru valoarea glicemiei) și `direction` (pentru săgeata de tendință) aplică automat culorile glicemiei setate în parametrii generali (pentru aceste 2 vizualizări, dacă doriți culori diferite, va trebui să folosiți funcția avansată [dynData](#cwf-reference-dyndata-feature), cu culoare într-un singur pas...)

Pentru mai multe informații despre ImageViews și cheia `"culoare":`, a se vedea capitolul [Ajustați culoarea imaginii](#cwf-reference-tune-image-color) de mai jos.

### Includerea imaginilor codate dur

cel mai simplu mod de a începe reglarea feței de ceas este de a include în fișierul zip unele imagini cu nume specifice (vezi [Lista fișierelor resurse codate dur](#cwf-reference-list-of-hardcoded-resource-files))

- Imaginea trebuie să fie în format `.jpg`, `.png` sau `.svg`. dar fiți atenți: jpg nu gestionează transparența, deci trebuie folosit doar pentru stratul de fundal. Pentru toate straturile intermediare (cover_chart, cover_plate, ace) folosiți imagini `.png` sau `.svg`

- Dacă aveți un editor de imagini vectoriale (de exemplu Illustrator), preferați acest format, care produce fișiere text mici cu extensia `.svg` și cea mai bună calitate.
- Trebuie să aveți grijă să folosiți numele exact al fișierului (inclusiv majusculele și minusculele)

Acum, dacă doriți o imagine de fundal dedicată, trebuie doar să includeți în fișierul zip un fișier numit `Background.jpg` (fără a schimba nimic altceva). Trimiteți fișierul zip către ceas și verificați rezultatul!

Dacă doriți să personalizați hour_hand, minute_hand sau second_hand pentru un ceas analogic, includeți pur și simplu `HourHand.png` (sau `HourHand.svg`), `MinuteHand.png` și `SecondHand.png`.

- aceste imagini se vor roti automat în jurul centrului imaginii, deci imaginile trebuie setate la 00:00:00 (iar pentru un ceas analogic pe „tot ecranul”, folosiți dimensiunea 400 x 400 px, poziționată la top 0 left 0)

Veți observa și în [Lista fișierelor de resurse codate dur](#cwf-reference-list-of-hardcoded-resource-files) că, pentru fiecare vizualizare imagine, aveți două nume de fișiere codate dur suplimentare, `High` și `Low` (de exemplu, puteți include în fișierul zip alte imagini numite `BackgroundHigh.jpg` și `BackgroundLow.jpg`). apoi imaginea se va schimba automat în funcție de nivelul glicemiei (în interval, Hiper sau Hipo). Vedeți cadranul AIMICO ca exemplu.

(cwf-reference-tune-image-color)=

### Ajustați culoarea imaginii

Cheia `"color"` poate fi folosită pentru a ajusta culoarea implicită a imaginii:

- aplicată vizualizării background, va seta culoarea de fundal (implicit negru)
- aplicată pe cover_plate (cadran simplu) sau pe ace, va schimba imaginea implicită (albă) cu culoarea specificată (inclusiv `"bgColor"`)

Când aplicați cheia `"color"` pe o imagine bitmap (`.jpg` sau `.png`), culoarea va produce un efect interesant asupra saturației culorilor. Astfel veți recunoaște în continuare imaginea bitmap.

În sfârșit, pentru fișierele imagine `.svg`, cheia `"color"` nu are niciun efect; considerați culoarea fișierelor vectoriale ca fiind codată dur în imagine. Dacă doriți să schimbați culorile, va trebui să includeți mai multe fișiere `svg` și să folosiți funcția avansată [dynData](#cwf-reference-dyndata-feature) pentru a le schimba

### Folosirea fonturilor suplimentare pentru TextView

Mai multe fonturi implicite sunt deja disponibile în wear apk (vedeți cheile de font incluse în capitolul [Valorile cheilor](#cwf-reference-key-values)). Dar, dacă doriți să folosiți fonturi suplimentare, care nu sunt disponibile implicit, puteți include fonturi suplimentare în fișierul zip:

- cele 2 formate de font acceptate sunt fișierele `.ttf` și `.otf`
- dacă includeți un font personalizat în fișierul zip, de exemplu un fișier numit `myCustomFont.ttf`, va trebui să folosiți numele fișierului pentru a-l utiliza în fișierul json pentru un TextView:

```
"font": "myCustomFont",
```

Țineți cont că unele fonturi pot fi incluse în fișiere mari (iar dimensiunea fișierului zip este limitată la o valoare maximă). Deci, dacă folosiți doar foarte puține caractere (cifre, `.`, `,`), puteți folosi instrumente gratuite pentru a elimina caracterele nefolosite (de exemplu [aici](https://products.aspose.app/font/generator/ttf-to-ttf)) și astfel puteți reduce dimensiunea fontului.

(cwf-reference-advanced-features)=

## Funcții avansate

(cwf-reference-preference-feature)=

### Funcția Preferințe

CustomWatchface poate ajusta automat unele preferințe ale ceasului, pentru a avea vizualizarea corectă a cadranului (dacă utilizatorul a dat autorizarea în preferințele Ceas).

Dar această funcție trebuie folosită cu grijă. Preferințele sunt comune tuturor celorlalte cadrane. Deci există câteva reguli de respectat pentru această funcție:

- nu setați niciodată preferințe care privesc vizualizări ascunse
- încercați să măriți numărul de vizualizări vizibile
- nu ezitați să măriți lățimea anumitor vizualizări:
  - TBR poate fi afișat ca procent (lățime mică), dar și ca valori absolute (mult mai lat)
  - delta sau avg delta cu informații detaliate pot fi late
  - la fel pentru iob2: această vizualizare poate afișa IOB total, dar dacă este selectat IOB detaliat, textul poate deveni foarte lung

Dacă totuși aveți nevoie de setări foarte specifice pentru o afișare corectă (în exemplul de mai jos, dacă nu este destul spațiu pentru IOB detaliat, puteți „forța” acest parametru la `false` pe ceas), puteți include în blocul de metadate o constrângere de setare, ca în exemplul următor

```text
"metadata": {
    "name": "Default Watchface",
    "author": "myName",
    "created_at": "07\/10\/2023",
    "author_version": "1.0",
    "cwf_version": "1.0",
    "comment": "Default watchface, you can click on EXPORT WATCHFACE button to generate a template",
    "key_show_detailed_iob": false
},
```

Dacă utilizatorul autorizează cadranul personalizat să modifice parametrii ceasului (setare în pluginul Ceas), atunci „Afișați IOB detaliat” va fi dezactivat și blocat în starea dezactivat (parametrul nu mai poate fi modificat până când autorizarea este dezactivată în parametrii pluginului Ceas sau până când este selectat alt cadran)

- Rețineți că, atunci când un utilizator selectează un cadran, poate vedea numărul de „parametri necesari” în timpul selectării cadranului

În exemplul de mai jos, cadranul Gota are un parametru necesar. Dacă autorizarea nu este dată, numărul apare în culoare albă; dacă autorizarea este dată, parametrul este setat și blocat pe ceas (în acest caz numărul apare în culoare portocalie)

![Parametri necesari](../images/CustomWatchface_2.jpg)



(cwf-reference-twinview-feature)=

### Funcția TwinView

Vizualizările gemene oferă o modalitate simplă de a ajusta poziția unei vizualizări în funcție de vizualizările vizibile. Aceasta nu are puterea unei structuri formate în întregime din LinearLayout, dar poate rezolva multe cazuri obișnuite.

În exemplul de mai jos puteți vedea cadranul AAPS (Cockpit) cu toate vizualizările vizibile în setări și același cadran cu „Afișați bateria dispozitivului” dezactivat și „Show avg delta” dezactivat

![Vizualizări gemene](../images/CustomWatchface_3.jpg)

Puteți vedea că, atunci când una dintre vizualizările gemene este ascunsă, cealaltă este mutată pentru a rămâne centrată

în acest exemplu puteți vedea că, în blocul `"uploader_battery"`, este adăugată cheia `"twinView":` pentru a defini vizualizarea `"rig_battery"`, iar în blocul `"rig_battery"` cheia `"twinView":` definește `"uploader_battery"` ca geamăn. Apoi cheia suplimentară `"leftOffsetTwinHidden":` definește numărul de pixeli cu care se mută vizualizarea atunci când vizualizarea geamănă este ascunsă.

Pentru a calcula acest număr, observați că diferența dintre leftMargin ale celor două vizualizări gemene este de 50 de pixeli, deci decalajul necesar pentru a rămâne centrate este jumătate din această valoare, într-o direcție sau în cealaltă.

Dacă vizualizările gemene sunt poziționate vertical, în acest caz trebuie să folosiți cheia `"topOffsetTwinHidden":`

```text
"uploader_battery": {
    "width": 49,
    "height": 30,
    "topmargin": 354,
    "leftmargin": 150,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "roboto_condensed_bold",
    "fontStyle": "bold",
    "fontColor": "#FFFFFF",
    "twinView": "rig_battery",
    "leftOffsetTwinHidden": 25
},
"rig_battery": {
    "width": 49,
    "height": 30,
    "topmargin": 354,
    "leftmargin": 200,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "roboto_condensed_bold",
    "fontStyle": "bold",
    "fontColor": "#FFFFFF",
    "twinView": "uploader_battery",
    "leftOffsetTwinHidden": -25
},
```
(cwf-reference-dyndata-feature)=

### Funcția DynData

DynData este cea mai puternică funcție dacă doriți să includeți animații în cadran, în funcție de unele valori interne (precum valoarea glicemiei, nivelul glicemiei, delta, % de baterie... vedeți lista datelor disponibile [aici](#cwf-reference-dyndata-key-values))

Pentru a ilustra această funcție, voi lua ca exemplu cadranul AAPS (SteamPunk):

![CustomWatchface_4](../images/CustomWatchface_4.png)

În acest cadran va trebui să gestionăm [rotația valorii glicemiei](#cwf-reference-background-management) (de la 30 de grade la 330 de grade) în dreapta, [intervalul dinamic al avg_delta](#cwf-reference-avg-delta-management) (scală până la 5mgdl, 10mgdl sau 20mgdl, în funcție de valoare), [rotația indicatorului](#cwf-reference-dynamic-rotation-management), care trebuie sincronizată cu scala, precum și straturile diferite ale vizualizărilor...

Pentru a putea gestiona acest cadran, vedeți mai jos toate imaginile incluse în fișierul zip:

Notă: pentru a se vedea transparența, toate aceste imagini sunt pe fundal galben și încadrate de un pătrat roșu

![Imagini Steampunk](../images/CustomWatchface_5.jpg)

- Pe primul rând, Background.jpg și CoverPlate.png vor fi asociate automat cu vizualizarea corespunzătoare (nume de fișier implicite ale vizualizărilor), iar steampunk_pointer.png va fi gestionată cu dynData
- Pe al doilea rând vedeți cele 3 scale ale intervalului dinamic pentru avg_delta, care vor fi gestionate tot cu dynData
- Pe al treilea rând, chartBackground.jpg va fi legată manual de vizualizarea grafic, iar HourHand.png și, în sfârșit, MinuteHand.png vor fi asociate automat cu vizualizările corespunzătoare

(cwf-reference-background-management)=

#### Gestionarea fundalului

Mai întâi, pentru imaginea valorii glicemiei nu aveți de ales: poate fi doar în stratul de fundal (altfel va fi în fața vizualizării grafic, iar graficul nu va fi vizibil!). Deci va trebui să asociem valoarea glicemiei cu fundalul, apoi să rotim imaginea de fundal în funcție de valoarea glicemiei.

În blocul `"background"` vom include 2 chei speciale pentru această rotație:

```text
"background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "dynData": "rotateSgv",
    "rotationOffset": true,
    "visibility": "visible"
},
```
Cheia `"dynData":` definește ce bloc trebuie folosit pentru animație (valoare, interval, conversie...); aici acest bloc s-a numit „rotateSgv” (alegeți un nume explicit când folosiți această funcție),

`"rotationOffset": true,` definește că animația așteptată în funcție de valoare trebuie să fie o rotație. (alte chei disponibile sunt `"leftOffset"` și `"topOffset"`, dacă doriți să creați un glisor)

Acum mergem la sfârșitul fișierului, după ultima vizualizare:

```text
"second_hand": {
    "width": 120,
    "height": 120,
    "topmargin": 140,
    "leftmargin": 140,
    "visibility": "gone"
},
"dynData": {
    "rotateSgv": {
        "valueKey": "sgv",
        "minData": 30,
        "maxData": 330
    },
```
Puteți vedea că, după ultima vizualizare (`"second_hand"`), am adăugat un bloc nou `"dynData": { ... }`, care va conține toate animațiile:

Blocul definit în vizualizarea `"background"` s-a numit `"rotateSgv"` și este primul bloc pe care îl veți găsi în `"dynData"`!

Acest bloc este simplu: prima cheie, numită `"valueKey":`, definește ce valoare trebuie folosită. în acest caz `"sgv"` este un „keyValue” care definește valoarea glicemiei (rețineți că, în majoritatea cazurilor, keyValue are același nume ca vizualizarea care afișează această informație).

Referitor la valoarea glicemiei, datele de minim implicite sunt setate la 39mgdl și datele maxime sunt setate la 400mgdl (vedeți

Valorile cheie de referință DynData/0> sub toate valorile cheie disponibile și valorile de date asociate min/max).</p> 

În blocul `"rotateSgv"`, cele două chei suplimentare (`"minData":` și `"maxData":`) servesc la ajustarea datelor minime și maxime la 30 și 330. Cu aceste valori min și max, vom putea folosi direct valoarea datei (fără nicio conversie) pentru a roti fundalul, în grade. În această situație, toate valorile glicemiei peste 330mgdl vor fi limitate la 330, limita superioară a imaginii. 



#### Gestionarea graficului

Fundalul implicit al graficului este transparent. Prin urmare, pentru a ascunde scala glicemiei inclusă în imaginea de fundal, va trebui să includem o imagine de fundal dedicată (această imagine va include umbrele generale ale cadranului Steampunk). Legătura către fișierul chartBackground.jpg se face cu cheia `"background":`

Desigur, dimensionarea și poziționarea vizualizării trebuie făcute la nivel de pixel!



```text
"chart": {
    "width": 216,
    "height": 107,
    "topmargin": 280,
    "leftmargin": 80,
    "visibility": "visible",
    "background": "chartBackground"
},
```


(cwf-reference-avg-delta-management)=



#### Gestionarea avg delta

Pentru a gestiona intervalul dinamic al avg delta, vom folosi cele patru vizualizări freetext. freetext1 va fi folosită pentru a gestiona scala imaginii, iar freetext2 până la freetext4 vor fi folosite pentru a gestiona rotația indicatorului în funcție de scală.

**freetext1**

După cum s-a explicat mai înainte, vizualizările freetext se află în fața graficului și în fața fundalului. De aceea am inclus zone transparente pentru a vedea aceste imagini (partea dreaptă și partea de jos a imaginii)

Rețineți că partea de jos eliminată din aceste imagini a fost folosită ca fundal al graficului, pentru o integrare perfectă.



```text
"freetext1": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDeltaBackground"
},
```


Pentru această vizualizare includem legătura către un alt bloc `"dynData"` numit `avgDeltaBackground`. Acest bloc va gestiona scala avgDelta în funcție de valoarea avgDelta.



```text
"avgDeltaBackground": {
    "valueKey": "avg_delta",
    "minData": -20,
    "maxData": 20,
    "invalidImage": "steampunk_gauge_mgdl_5",
    "image1": "steampunk_gauge_mgdl_20",
    "image2": "steampunk_gauge_mgdl_20",
    "image3": "steampunk_gauge_mgdl_10",
    "image4": "steampunk_gauge_mgdl_5",
    "image5": "steampunk_gauge_mgdl_5",
    "image6": "steampunk_gauge_mgdl_10",
    "image7": "steampunk_gauge_mgdl_20",
    "image8": "steampunk_gauge_mgdl_20"
},
```


- `"valueKey":` face legătura cu valoarea `"avg_delta"`
- min și max Data limitează, de asemenea, intervalul la valoarea maximă disponibilă în acest cadran (de la -20mgdl la 20mgdl). Pentru utilizatorii de mmol, țineți cont că în AAPS toate valorile interne sunt întotdeauna în mgdl.

Vom vedea apoi cum se gestionează imaginea de fundal dinamică în funcție de valoare.

`"invalidImage":` este cheia care gestionează imaginea afișată când datele sunt invalide (sau lipsesc). Aici facem legătura cu imaginile de resurse suplimentare incluse în fișierul zip, cu scala de 5 mgdl

Apoi vom folosi o serie de imagini, începând de la `"image1":` până la `"image8":`. Numărul de imagini furnizate definește numărul de pași dintre `minData` și `maxData`. 

- `image1` definește imaginea afișată când avg_delta este egală sau apropiată de `minData`, iar imaginea cu cel mai mare număr (aici `image8`) este folosită pentru imaginea afișată când avg_delta este egală sau apropiată de `maxData`
- între -20mgdl și 20mgdl, intervalul total este de 40mgdl; împărțit la 8 (numărul de imagini furnizate), vom avea 8 pași de câte 5mgdl
- Acum putem asocia imaginile de fundal cu valoarea avg_delta, începând de la cele mai mici valori: între -20 și -15, precum și între -15 și -10, vom folosi `steampunk_gauge_mgdl_20` pentru scală, apoi între -10 și -5 `steampunk_gauge_mgdl_10`, și așa mai departe până la +15 și +20, unde vom folosi din nou imaginea de fundal `steampunk_gauge_mgdl_20`

(cwf-reference-dynamic-rotation-management)=

**freetext2 până la freetext4**

Pentru aceste vizualizări vom combina imaginile dinamice cu funcția de rotație explicată mai sus:



```text
"freetext2": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta5",
    "rotationOffset": true
},
"freetext3": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta10",
    "rotationOffset": true
},
"freetext4": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta20",
    "rotationOffset": true
},
```


Aici fiecare vizualizare este dedicată unei scale specifice (deci este legată de un bloc dynData dedicat); puteți observa și că cheia `"rotationOffset":` este activată pentru aceste 3 vizualizări. Acum să ne uităm la primul bloc dynData:



```text
"avgDelta5": {
    "valueKey": "avg_delta",
    "minData": -20,
    "maxData": 20,
    "rotationOffset": {
        "minValue": -120,
        "maxValue": 120
    },
    "invalidImage": "null",
    "image1": "null",
    "image2": "null",
    "image3": "null",
    "image4": "steampunk_pointer",
    "image5": "steampunk_pointer",
    "image6": "null",
    "image7": "null",
    "image8": "null"
},
```


Aici, chiar dacă intervalul dinamic va fi folosit doar între -5 și +5 pentru datele avg_delta, este important să păstrăm intervalul total de -20, +20mgdl, pentru a ne asigura că indicatorul rămâne sincronizat cu fundalul la schimbarea scalelor. De aceea păstrăm același interval total ca pentru `avgDeltaBackground` și același număr de pași (8 imagini).

Puteți observa că atât `"invalidImage"`, cât și mai multe chei `"imagexx"` au valoarea `"null"` (ar putea fi orice șir care nu există ca nume de fișier în fișierul zip). Când un nume de fișier nu este găsit, imaginea de fundal a vizualizării este transparentă. Deci această setare asigură că indicatorul va fi vizibil doar pentru pasul 4 și pasul 5 (avg delta între -5mgdl și +5 mgdl) și nu va fi vizibil în afara acestui interval.

Acum vedem un bloc nou, `"rotationOffset":`, care conține două chei: `"minValue":` și `"maxValue":`. Aceste valori sunt folosite pentru conversia între datele interne (în mgdl) și unghiul de rotație pe care vrem să îl obținem.

- Cadranul Steampunk este proiectat pentru o rotație maximă a indicatorului de la -30 de grade la 30 de grade. Deci, în funcție de scală (aici de la -5mgdl la 5mgdl), vrem să avem 30 de grade pentru aceste valori. Deoarece `minData` și `maxData` sunt de 4 ori mai mari, valorile minValue și maxValue corespunzătoare sunt 4 * 30 de grade, adică -120 și +120 de grade. Dar pentru orice rotație peste sau sub +-30 de grade, indicatorul va fi ascuns (nicio imagine vizibilă), iar indicatorul va fi vizibil doar pentru valori între -5 și +5mgdl... Deci este exact ceea ce se așteaptă aici.

Celelalte blocuri dynData sunt definite în același mod pentru a ajusta `"avgDelta10"` și `"avgDelta20"`



#### vizualizarea loop

în cadranul Steampunk, săgețile verzi și roșii ale buclei (pentru stare) sunt dezactivate; acest lucru este gestionat tot cu un bloc dynData dedicat, asociat vizualizării loop.



```text
    "loopArrows": {
        "invalidImage": "greyArrows",
        "image1": "greenArrows",
        "image2": "redArrows"
    }
```


Deoarece acest bloc este apelat doar de vizualizarea loop, iar datele implicite gestionate de această vizualizare sunt informațiile despre buclă, cheia `"valueKey":` este opțională.

Valorile implicite `minData` și `maxData` pentru loop sunt definite la 0min și 28min. Deci, cu două imagini, toate valorile sub 14 min vor fi afișate cu fundalul `image1`, iar toate valorile peste 14 min vor fi afișate cu `image2`. 14 min este exact pragul de trecere de la săgeata verde la săgeata roșie.

În acest exemplu, fișierele `greyArrows`, `greenArrows` și `redArrows` nu sunt incluse în fișierul zip, deci aceste săgeți sunt pur și simplu eliminate (invizibile), dar puteți folosi acest bloc „ca atare” dacă doriți să ajustați săgețile de stare cu imagini de fundal personalizate.



#### vizualizările rig_battery și uploader_battery

Pentru a încheia prezentarea funcției dynData, ne vom uita la gestionarea bateriei. Ideea aici este să personalizăm culoarea textului în funcție de nivelul bateriei (de la 0 la 100%)



```text
"uploader_battery": {
    "width": 60,
    "height": 28,
    "topmargin": 100,
    "leftmargin": 170,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 20,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#00000000",
    "dynData": "batteryIcons",
    "twinView": "rig_battery",
    "topOffsetTwinHidden": -13
},
"rig_battery": {
    "width": 60,
    "height": 28,
    "topmargin": 74,
    "leftmargin": 170,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 20,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#00000000",
    "dynData": "batteryIcons",
    "twinView": "uploader_battery",
    "topOffsetTwinHidden": 13
},
```


Puteți vedea aici că ambele vizualizări folosesc același bloc `dynData` numit `batteryIcons`. Este posibil deoarece, implicit, datele atașate sunt cele ale vizualizării (deci, fără a specifica o cheie `"valueKey":` în blocul `batteryIcons`, acesta se va aplica datelor `uploader_battery` sau `rig_battery`, în funcție de vizualizare).

Rețineți că aceste două vizualizări folosesc și funcția TwinView explicată [aici](#cwf-reference-twinview-feature).

Acum să ne uităm la blocul dynData:



```text
"batteryIcons": {
    "invalidFontColor": "#00000000",
    "fontColor1": "#A00000",
    "fontColor2": "#000000",
    "fontColor3": "#000000",
    "fontColor4": "#000000",
    "fontColor5": "#000000"
},
```


Aici folosim exact aceeași logică ca pentru imaginea de fundal dinamică, dar cu chei dedicate (`"invalidFontColor"` și `"fontColor1"` până la `"fontColor5"`, pentru a specifica 5 pași de câte 20% fiecare).

- `"fontColor1"` (roșu închis) va fi folosită pentru toate valorile sub 20%, iar albul va fi folosit pentru toate valorile peste acest prag.
- Dacă doriți să coborâți pragul la „sub 10%”, trebuie doar să adăugați 5 chei suplimentare, de la `"fontColor6"` la `"fontColor10"`, dar puteți ajusta și fiecare culoare dacă doriți o variație progresivă de la verde la galben, portocaliu și roșu...

(cwf-reference-dynpref-feature)=



### Funcția DynPref

Înainte de a citi acest capitol, trebuie să înțelegeți cum funcționează [dynData](#cwf-reference-dyndata-feature), deoarece DynPref este o utilizare avansată a DynData: veți putea acum să ajustați fiecare bloc DynData în funcție de preferințele setate de utilizator:

Pentru a ilustra funcția DynPref, vom folosi două exemple:

- Cadranul Steampunk (utilizare simplă, pentru a include în același cadran versiunea mgdl și versiunea mmol; cadranul comută automat în funcție de unitatea selectată în AAPS).
- Cadranul AAPS V2 va combina diferite preferințe pentru a gestiona culoarea textului și fundalul în funcție de preferințele dark și match divider.



#### Utilizare simplă a dynPref în cadranul Steampunk

În Steampunk avem două seturi de imagini, în funcție de unități: imaginea `background`, care conține scala glicemiei și se rotește în funcție de valoarea glicemiei. și `freeText1`, care conține scala dinamică în funcție de valoarea avgDelta. Pentru a avea un singur cadran care afișează automat unitățile corecte, trebuie să selectăm imaginea în funcție de unitatea selectată.

Pentru aceasta vom înlocui cheia `dynData` cu o cheie `dynPref` în blocul vizualizării:



```text
 "background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "dynPref": "rotateSgv",
    "rotationOffset": true,
    "visibility": "visible"
},
```


Utilizarea cheilor `dynPref` este foarte apropiată de cea a cheilor `dynData`, explicate în capitolul anterior

Acum ne uităm la sfârșitul fișierului json, după blocul `dynData`:



```text
"dynData": {
    ...
},
"dynPref": {
    "rotateSgv": {
        "prefKey": "key_units",
        "true": {
            "valueKey": "sgv",
            "minData": 30,
            "maxData": 330,
            "invalidImage": "Background_mgdl",
            "image1": "Background_mgdl"
        },
        "false": {
            "valueKey": "sgv",
            "minData": 30,
            "maxData": 330,
            "invalidImage": "Background_mmol",
            "image1": "Background_mmol"
        }
    },
    ...
}
```


Puteți vedea că cheia dynpref definită în blocul vizualizării `background` (`"dynPref": "rotateSgv"`) există în blocul json `dynPref` inclus la sfârșitul fișierului json:

Acest bloc trebuie să conțină o cheie `"prefKey"`, care definește ce preferință trebuie folosită. În acest exemplu, cheia `"key_units"` este legată de unitățile selectate în AAPS pe telefon, iar valoarea este `"true"` dacă unitatea selectată este mgdl și `"false"` dacă unitatea selectată este mmol.

Apoi veți găsi două blocuri json în format „dynData”, care vor fi folosite în funcție de preferința selectată

Rețineți că numele de fișier „codat dur” pentru imaginea Background este acum înlocuit de o imagine dinamică, care va fi aceeași indiferent de valoarea glicemiei (fișierul `Background_mgdl.png` dacă key_units este „true”, `Background_mmol.png` dacă key_units este false). Includem și o cheie `"invalidImage"`, pentru a avea întotdeauna o imagine de fundal, chiar dacă nu s-au primit date de la telefon.



#### Combinarea mai multor preferințe în dynPref cu AAPS V2

De cele mai multe ori, când setați o preferință, nu urmăriți un „comportament dinamic”, ci doar rezultatele în funcție de ce selectați; dar în dynPref aceasta este considerată o funcție dinamică...

- când în `dynData` specificați un bloc complet de parametri (cu imagini, fontColor, Color, ...), cu `dynPref` veți putea combina fiecare parametru în funcție de o preferință specifică.
- Aici vom vedea cum preferința match divider este asociată cu preferința dark pentru a afișa, când este activată (true), text alb pe fundal negru în cadranul închis la culoare (parametrul dark true) sau text negru pe fundal alb în cadranul deschis la culoare (dark false)...

Mai întâi să vedem începutul fișierului json:



```text
"dynPrefColor": "prefColorDark",
"pointSize": 2,
"enableSecond": false,
"background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "visibility": "visible",
    "dynPref": "dark"
},
```


`"dynPrefColor": "prefColorDark"` specifică blocul dynPref al tuturor culorilor implicite din afara vizualizărilor. Aceste culori vor fi ajustate în funcție de parametrul dark din `"prefColorDark"`:

Iar la sfârșit, în blocul `dynPref`, veți avea un bloc dynPref specific pentru culorile implicite:



```text
"prefColorDark": {
    "prefKey": "key_dark",
    "true": {
        "highColor": "#FFFF00",
        "midColor": "#00FF00",
        "lowColor": "#FF0000",
        "lowBatColor": "#E53935",
        "carbColor": "#FB8C00",
        "basalBackgroundColor": "#0000FF",
        "basalCenterColor": "#64B5F6",
        "gridColor": "#FFFFFF"
    },
    "false": {
        "highColor": "#A0A000",
        "midColor": "#00A000",
        "lowColor": "#A00000",
        "lowBatColor": "#E53935",
        "carbColor": "#D07C00",
        "basalBackgroundColor": "#0000A0",
        "basalCenterColor": "#64B5F6",
        "gridColor": "#303030"
    }
}
```


Diferența dintre acest bloc dynPref și celelalte blocuri dynPref standard folosite pentru vizualizări este că aici nu aveți un bloc dynData pentru fiecare valoare a parametrului `"key_dark"`, ci doar lista culorilor principale (`highColor`, `midColor` , ...)

Acum să ne uităm la elementele incluse în „bannerul separator” (în exemplul de mai jos, vizualizarea `"basalRate"` legată de vizualizarea dynPref `"matchDivider"`):



```text
"basalRate": {
    "width": 90,
    "height": 32,
    "topmargin": 127,
    "leftmargin": 242,
    "rotation": 0,
    ...
    "leftOffsetTwinHidden": 33,
    "dynPref": "matchDivider"
},
```


Apoi, în blocul dynPref, puteți vedea că parametrul Match divider (cheia `key_match_divider`) include cele 2 blocuri „true” și „false”, dar aceste două blocuri sunt folosite doar pentru a defini dacă vizualizarea folosește blocul dynBlock „dark” (deci exact aceeași culoare de fundal și de text ca celelalte vizualizări din afara benzii) sau blocul dynBlock „white”, care setează culori opuse pentru fundal și text...



```text
"matchDivider": {
    "prefKey": "key_match_divider",
    "true": {
        "dynPref": "dark"
    },
    "false": {
        "dynPref": "white"
    }
},
"dark": {
    "prefKey": "key_dark",
    "true": {
        "color1": "#000000",
        "fontColor1": "#FFFFFF"
    },
    "false": {
        "color1": "#FFFFFF",
        "fontColor1": "#000000"
    }
},
```


Rețineți că aici vă aflați într-un bloc „dynData”. Deci, pentru a defini o culoare color sau fontColor, veți folosi un dynData (nespecificat aici) și un singur pas (se folosesc `"color1"` și `'fontColor1'`)

- pentru toți parametrii în afară de `image`, „valoarea invalidă” implicită (dacă nu este setată specific cu cheia `"invalidColor"` sau cu cheia `"invalidFontColor"`) va fi `"color1"` și `"fontColor1"`.

Apoi vom vedea un al treilea exemplu, cu vizualizările iob (`iob1` și `iob2`), în care vom folosi text mai mic pentru IOB detaliat și text mai mare pentru IOB total:



```text
"iob1": {
    "width": 125,
    "height": 33,
    "topmargin": 168,
    "leftmargin": 275,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 19,
    ...
    "dynPref": "prefIob1"
},
"iob2": {
    "width": 125,
    "height": 33,
    "topmargin": 196,
    "leftmargin": 275,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 24,
    ...
    "leftOffsetTwinHidden": -10,
    "dynPref": "prefIob2"
},
```


În setările implicite ale vizualizărilor veți vedea dimensiunea textului (19 pentru `iob1` și 24 pentru `iob2`) și cele două blocuri `dynPref` diferite, care ajustează dimensiunea textului (în funcție de parametrul IOB detaliat) și culorile (în funcție de parametrul dark)



```text
"prefIob1": {
    "prefKey": "key_show_detailed_iob",
    "true": {
        "dynPref": "dark",
        "textsize1": 24
    },
    "false": {
        "dynPref": "dark"
    }
},
"prefIob2": {
    "prefKey": "key_show_detailed_iob",
    "true": {
        "dynPref": "dark",
        "textsize1": 19
    },
    "false": {
        "dynPref": "dark"
    }
},
```


Puteți vedea aici că, în funcție de parametrul IOB detaliat (cheia `"key_show_detailed_iob"`), când acesta este „true”, dimensiunea textului este definită la o valoare fixă mai mare decât cea implicită (24 în loc de 19): acest lucru se face cu funcția de „pași” pentru textsize, cu o singură valoare, deci un singur pas... (rețineți că, pentru toți parametrii în afară de imagini, dacă invalidTextSize nu este setat, textsize1 va fi folosit pentru datele invalide)

Apoi blocul dynPref „dark” va fi folosit pentru a seta color și fontColor

În acest exemplu, blocul dynData folosit pentru vizualizarea iob1, dacă IOB detaliat este activat și dark este activat, va fi:



```text
{
    "color1": "#000000",
    "fontColor1": "#FFFFFF",
    "textsize1": 24
},
```


Deci textul va fi alb pe fundal negru, iar dimensiunea 24 va înlocui dimensiunea implicită 19 setată în vizualizare

Blocul dynData folosit pentru aceeași vizualizare iob1, dacă IOB detaliat este dezactivat și dark este dezactivat, va fi:



```text
{
    "color1": "#FFFFFF",
    "fontColor1": "#000000"
},
```


Acum textul va fi negru pe fundal alb, cu dimensiunea 19



#### Sfaturi și trucuri pentru dynPref

- Puteți combina oricâte preferințe doriți, dar fiți atenți: numărul de blocuri de descris poate crește foarte repede (exponențial). Dacă înlănțuiți 3 parametri și vreți să definiți toate situațiile, veți avea 8 blocuri de descris, chiar dacă fiecare parametru are doar 2 valori...
- Fiți atenți să nu construiți „bucle infinite” (de exemplu, dacă blocul dynpref1 trebuie completat de blocul dynpref2, care trebuie completat de blocul dynpref1...). În acest caz, blocurile dynpref vor fi considerate invalide...
- Nu uitați să includeți indexul numeric după cheie (de exemplu, când folosiți cheia `"textsize"`într-o vizualizare, va trebui să folosiți `"textsize1"`în blocul de valori dynPref, deoarece este un format „dynData”, deci legat de valoare, în acest caz cu un singur pas)
- Pentru o vizualizare trebuie setată o singură cheie `"valueKey"`. Deci, dacă blocul `dynData` final este construit din mai multe blocuri `dynPref`, nu includeți mai multe chei `"valueKey"` (și nici `"minData"`, `"maxData"`, ... asociate)

(cwf-reference-new-v2-features)=



### Funcții noi în CustomWatchface V2 (AAPS V3.3.0 sau mai nou)

Rețineți că cadranele care folosesc aceste funcții sau vizualizări noi vor necesita cel mai recent wear apk, construit din versiunea 3.3.0 a AAPS.

Dacă folosiți un zip „v2” cu un ceas care are CustomWatchface V1, vor lipsi informații sau conținutul cadranului va fi greșit.

CustomWatchface V2 include aceste funcții noi:

- [Vizualizarea nouă Status](#cwf-reference-new-status-feature)
- [Vizualizarea nouă TempTarget](#cwf-reference-new-temp-target-feature)
- [Vizualizarea nouă Reservoir Level](#cwf-reference-new-reservoir-level-feature)
- [Funcția nouă de formatare](#cwf-reference-new-formating-feature)
- [Afișarea datelor externe pentru urmăritori](#cwf-reference-show-external-datas) (până la 3 seturi de date într-un singur cadran, pentru AAPS, AAPSCLIENT și AAPSCLIENT2)

(cwf-reference-new-status-feature)=



#### Vizualizarea nouă Status

Cheia acestei vizualizări este `"status"`, iar blocul asociat este inclus automat în șablonul exportat din wear apk „Custom Watchface V2” (construit din AAPS versiunea 3.3.0 sau mai nouă)

Această vizualizare era inclusă în cadranele existente anterior AAPS (NoChart), AAPS (BigChart) și AAPS (Large) și conține o valoare de tip șir (construită în wear apk).

Aceste cadrane anterioare au fost eliminate și înlocuite cu 3 cadrane personalizate noi în AAPS 3.3.0.

- informația minimă este valoarea IOB (întotdeauna vizibilă, indiferent de parametrul IOB de pe ceas)
- apoi urmează valorile IOB detaliate (BolusIOB|BasalIOB), dacă sunt activate în preferințe
- și valoarea BGI (tot dacă este activată în preferințe)

Această vizualizare `"status"` este asociată cu cheia `"key_show_loop_status"` (în dynPref) pentru a gestiona vizibilitatea.

Această vizualizare putea fi gestionată în V1 cu vizualizările existente `"iob1"`, `"iob2"` și `"bgi"`, dar cu nevoia unor setări dynPref complexe pentru gestionarea spațierii fiecărei informații în funcție de diferitele setări selectate pe ceas.

(cwf-reference-new-temp-target-feature)=



#### Vizualizarea nouă TempTarget

Cheia acestei vizualizări este `"tempTarget"`, iar blocul asociat este inclus automat în șablonul exportat din wear apk „Custom Watchface V2” (construit din AAPS versiunea 3.3.0 sau mai nouă).

Afișează în cadran:

- Ținta din profil (valoare unică sau valori țintă min-max) (culoare implicită albă)
- Ținta ajustată de buclă (culoare implicită verde)
- Ținta temporară definită de utilizator (culoare implicită galbenă)

Această vizualizare `"tempTarget"` este asociată cu cheia `"key_show_temp_target"` (în dynPref) pentru a gestiona vizibilitatea.

Cheia DynData (asociată cu informațiile de culoare) este `"tempTarget"` (cheia DynData implicită asociată cu vizualizarea TempTarget)

Valoarea DynData este egală cu:

- 0 (ținta din profil),
- 1 (ținta buclei) sau
- 2 (ținta temporară a utilizatorului)

Rețineți că această vizualizare este disponibilă și pentru datele externe (vedeți [mai jos](#cwf-reference-show-external-datas)) cu cheile `"tempTarget_Ext1"` și `"tempTarget_Ext2"` (View și DynData)

(cwf-reference-new-reservoir-level-feature)=



#### Vizualizarea nouă Reservoir Level

Cheia acestei vizualizări este `"reservoir"`, iar blocul asociat este inclus automat în șablonul exportat din wear apk „Custom Watchface V2” (construit din AAPS versiunea 3.3.0 sau mai nouă).

Această vizualizare afișează nivelul rezervorului (în `U`) cu culoarea implicită albă, galbenă la nivel de avertizare și roșie la nivel urgent

Această vizualizare `"reservoir"` este asociată cu cheia `"key_show_reservoir_level"` (în dynPref) pentru a gestiona vizibilitatea.

Cheile DynData asociate cu nivelul rezervorului sunt:

-  `"reservoir"`  (cheia DynData implicită asociată cu vizualizarea nivelului rezervorului), asociată cu nivelul de insulină în `U` 
    - Valoarea minimă este 0,0 U
  - Valoarea maximă este 500,0 U
-  `"reservoirLevel"` 
    - 0 (nivel standard, culoare albă implicit)
  - 1 (nivel de avertizare, culoare galbenă implicit)
  - 2 (nivel urgent, culoare roșie implicit)

Rețineți că această vizualizare este disponibilă și pentru datele externe (vedeți [mai jos](#cwf-reference-show-external-datas)) cu cheile `"reservoir_Ext1"`, `"reservoir_Ext2"`, `"reservoirLevel_Ext1"` și `"reservoirLevel_Ext2"` (View și DynData).

(cwf-reference-new-formating-feature)=



#### Funcția nouă de formatare pentru DynData sau DynPref

Puteți acum gestiona o formatare personalizată a valorilor brute primite de ceas și incluse în [tabelul valorilor cheilor dyndata](#cwf-reference-dyndata-key-values) de mai jos.

Pentru a ilustra cum funcționează această funcție, să luăm ca exemplu cadranul AAPS (Large) și să urmărim rezultatele în funcție de „valoarea timpului scurs” și de vizibilitatea noii vizualizări „status”:

![AAPS (Large)](../images/CustomWatchface_6.jpg)

- În prima captură de ecran din stânga, vizualizarea status este vizibilă (cu IOB, IOB detaliat și BGI), deci doar 1/3 din linie este disponibilă pentru afișarea timestamp (informație foarte compactă, cu `1'`, iar pentru informația despre bateria telefonului `U: 55%`)
- În a doua captură de ecran, vizualizarea `status` a fost ascunsă în parametrii ceasului, deci aveți mult loc pentru a afișa eticheta completă pentru informația timestamp și pentru bateria telefonului (`1 minute ago` și `Uploader : 55%`)
- În a treia captură de ecran, în dreapta, aveți exact aceeași setare pe ceas, dar acum timestamp s-a schimbat și este mai mare ca „1”. acum cadranul personalizat poate afișa eticheta actualizată cu gestionarea pluralului (`2 minutes ago`)

Nu voi explica mai jos cum sunt gestionate toate vizualizările în fișierul zip (poziționarea fiecărei vizualizări în funcție de setările diferite), ci mă voi concentra doar pe modul în care gestionăm funcția de formatare și valoarea dinamică asociată în cadranul AAPS (Large).

**Această funcție necesită un „bloc dinamic”** (poate fi un bloc `dynData` sau un bloc `dynPref`)

- Pentru cadranul AAPS (Large) am vrut ca formatul să fie ajustat în funcție de parametri (format scurt sau lung, în funcție de vizibilitatea vizualizării `status`), așa că am folosit un bloc `dynPref`.

Mai întâi să începem cu vizualizările:



```text
"uploader_battery": {
    "width": 200,
    "height": 50,
    "topmargin": 175,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 25,
    "gravity": "center",
    "font": "roboto_condensed_light",
    "fontStyle": "normal",
    "dynPref": "uploader",
    "dynValue": false,
    "fontColor": "#BDBDBD"
},

"timestamp": {
    "width": 200,
    "height": 50,
    "topmargin": 175,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 25,
    "gravity": "center",
    "font": "roboto_condensed_light",
    "fontStyle": "normal",
    "dynPref": "timestamp",
    "dynValue": false,
    "fontColor": "#FFFFFF"
},
```


aici cea mai importantă cheie este `"dynValue"`: prezența acestei chei activează gestionarea dinamică a valorii brute. valoarea booleană care urmează (true sau false) definește dacă valoarea trebuie „convertită sau nu”

- `false`: valoarea brută va fi folosită ca atare, fără nicio limitare sau conversie
- `true`: valoarea brută va fi convertită (folosind cheile `minData` și `maxData` din blocul dynData și folosind `minValue` și `maxValue` definite în dynData)

Pentru acest cadran, valorile brute sunt folosite fără nicio conversie, deci pentru ambele vizualizări cheia `"dynValue"` a fost setată la `false`.

Acum ne uităm la blocul `"uploader"` definit în `"dynPref"`:



```text
"uploader": {
    "prefKey": "key_show_loop_status",
    "true": {
        "dynPref": "uploader_true_ago",
        "invalidTextvalue": "U: --",
        "textvalue1": "U: %.0f%%"
    },
    "false": {
        "dynPref": "uploader_false_ago",
        "invalidTextvalue": "Uploader: --",
        "textvalue1": "Uploader: %.0f%%"
    }
},
```


Implicit, vizualizarea `"uploader_battery"` este legată de `"uploader_battery"`, deci nu este nevoie să adăugați o linie explicită cu

`"valueKey": "uploader_battery"` (valoare minimă 0, valoare maximă 100, iar valoarea brută este procentul bateriei telefonului)

Șirul de formatare este inclus în cheia `"textvalue1"` (cheile `"textvalue1"`, `"textvalue2"` etc. sunt legate de cheia `"textvalue"`, care ar putea fi inclusă în blocul `view`)

- Cheia `"textvalue"` poate fi folosită cu informații de formatare în blocul vizualizării (în această situație formatul va fi static, indiferent de valoare sau de setări)
- Dacă doriți să modificați informațiile de formatare în funcție de setări sau valori, puteți aplica toată funcția dynData, iar cheile speciale sunt `"invalidTextValue"` (fără „informații de formatare”, deoarece valoarea nu este validă) și `"textvalue1"`, `"textvalue2"`... (și atâtea valori câte doriți pentru a gestiona pașii dintre minData și maxData)
- cheile suplimentare `"dynPref"` sunt folosite pentru a defini alte blocuri pentru variația poziționării și a culorilor, în funcție de vizualizările vizibile și de setările dark și matchDivider

Referitor la șirul de formatare, sintaxa este următoarea: `%[flags][width][.precision]f`

- `%` este începutul unei formatări, iar `f` este sfârșitul și trebuie folosit pentru conversia valorilor Double. 
    - Rețineți că, dacă doriți să folosiți caracterul `%` în șirul dumneavoastră, va trebui să folosiți `%%` pentru a specifica faptul că nu este un șir de formatare, ci caracterul procent.
- `[flag]` este opțional; poate fi, în principal, `+`, dacă doriți întotdeauna un semn înaintea numărului, sau `(`, dacă doriți valorile negative între paranteze
- `[width]`  este opțional și definește numărul minim de caractere de scris în rezultat
- `[.precision]` este folosit pentru a defini numărul de cifre după separatorul zecimal. 
    - Rețineți că valorile sunt de tip Double, deci este înțelept să setați întotdeauna o precizie (pentru a evita multe caractere după separatorul zecimal din cauza preciziei kotlin)

Deci, în exemplul de mai sus, `%.0f` va afișa valoarea Double ca număr întreg

Să ne uităm acum la blocul dynPref timestamp, pentru gestionarea pluralului:



```text
"timestamp": {
    "prefKey": "key_show_loop_status",
    "true": {
        "dynPref": "timestamp_true_uploader",
        "invalidTextvalue": "U: --",
        "textvalue1": "%.0f'"
    },
    "false": {
        "dynPref": "timestamp_false_uploader",
        "minData": 0,
        "maxData": 3,
        "invalidTextvalue": "-- minute ago",
        "textvalue1": "%.0f minute ago",
        "textvalue2": "%.0f minutes ago"
    }
},
```


- aici, dacă vizualizarea `status` este vizibilă (deci cheia `"key_show_loop_status"` este `true`), se folosește un singur format (`"textvalue1"`), cu `'` ca „unitate”
- dacă vizualizarea `status` este ascunsă, se folosesc 2 formate diferite: unul pentru 0 sau 1, la singular, și altul pentru valori peste 2, la plural
  
    - `"minData"` și `"maxData"` sunt folosite pentru a defini intervalul și pentru a ne asigura că trecerea de la singular la plural se face între valorile 1 și 2
  - Rețineți că `"maxData"` (număr întreg) a fost setat la 3 și nu la 2, deoarece datele Double gestionate de sistem nu sunt numere întregi. Deci o valoare puțin peste sau puțin sub 1 poate avea formatul singular sau plural, chiar dacă, după rotunjire la număr întreg, valoarea este 1.
- Pentru vizualizarea `timestamp`, este important să setați cheia `"dynValue"` la `false`. Altfel, din cauza formatării (singular/plural), toate valorile peste 3 vor fi limitate la `3 minutes ago`, prin conversia cu `maxData`...

**Comentariu suplimentar despre funcția de formatare**

- țineți cont că singurele valori dinamice disponibile sunt cele listate [aici](#cwf-reference-dyndata-key-values)
- Toate valorile `BG` sunt în unitatea mgdl. Dacă doriți să folosiți funcția de formatare pentru a afișa valorile în unități mmol, va trebui să gestionați conversia din mgdl în mmol. Într-un bloc `dynData` sau `dynPref`, cheia care trebuie folosită pentru a denumi blocul ce include `"minValue"` și `"maxValue"` pentru conversia valorii trebuie să se numească `"dynValue": { ...  }`. (vedeți [Chei Dyn Data](#cwf-reference-dyndata-keys))
- Dacă într-o vizualizare doriți să folosiți un șir de formatare static, cu cheia `"textvalue"` pentru a defini formatul și cheia `"dynValue"` pentru a defini folosirea valorii dinamice, va trebui să folosiți și un bloc `"dynData"` sau `"dynPref"` (chiar dacă este gol), pentru a putea folosi funcția de formatare.
- `"textvalue1"`, `"textvalue2"` până la textvalue*n* pot fi folosite fără funcția de formatare pentru a înlocui pasul valorii double cu o etichetă text dedicată (de exemplu, cu valoarea cheii `"day_name"` și șapte pași pentru a defini numele personalizat al zilelor săptămânii, ... )

- Pentru documentația completă, puteți consulta [Class Formatter](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html)

(cwf-reference-show-external-datas)=



#### Afișarea datelor externe pentru urmăritori

Cadranul personalizat poate afișa acum în același cadran până la 3 seturi de date: AAPS, AAPSCLIENT și AAPSCLIENT2

Pentru a folosi această funcție, trebuie să:

- aveți instalate pe telefon cel puțin 2 dintre următoarele 3 aplicații (AAPS, AAPSCLIENT, AAPSCLIENT2)
- activați „Transmiteți date către ceas” în AAPSCLIENT și/sau AAPSCLIENT2, pentru a transmite datele către aplicația principală folosită pentru sincronizarea cu CustomWatchface (AAPS sau AAPSCLIENT)
- Folosiți un CustomWatchface care implementează vizualizări cu chei ce includ `_Ext1` sau `_Ext2` (vedeți [Referință pentru chei și valori de chei](#cwf-reference-key-and-keyvalue-reference) mai jos)

Rețineți că, dacă aplicația principală de pe telefon este AAPSCLIENT, iar aplicația secundară care transmite date este AAPSCLIENT2, va trebui să activați parametrul `Comutați datele externe în cadran` din parametrii dedicați Cadranului personalizat, dacă folosiți un cadran care folosește vizualizări standard și vizualizări suplimentare Ext1 (Ext1 este legat de AAPSCLIENT, iar Ext2 de AAPSCLIENT2)

În plus, au fost adăugate trei vizualizări noi (`"patient_name"` , `"patient_name_Ext1"`  și `"patient_name_Ext2"` *) pentru a include automat pe cadran numele pacientului (setat în preferințele AAPS) (vedeți exemplul de mai jos)

![CustomWatchface_7](../images/CustomWatchface_7.png)

(cwf-reference-key-and-keyvalue-reference)=



## Referință pentru chei și valori de chei

(cwf-reference-list-of-metadata-keys)=



### Lista cheilor de metadate

(cwf-reference-list-of-standard-metadata-keys)=



#### Lista cheilor de metadate cu informații standard

| Cheie              | Comentariu                                                                                                                               |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `"name"`           | Numele cadranului personalizat                                                                                                           |
| `"author"`         | Numele sau pseudonimul autorului (autorilor)                                                                                             |
| `"created_at"`     | Data creării (sau actualizării); fiți atenți: `/` este un caracter special, deci, dacă îl folosiți pentru dată, puneți înaintea lui `\` |
| `"cwf_version"`    | Pluginul de cadran compatibil cu designul cadranului dumneavoastră                                                                       |
| `"author_version"` | Autorul poate specifica aici versiunea cadranului său                                                                                    |
| `"comment"`        | Text liber care poate fi folosit pentru a oferi informații sau a indica limitări ale cadranului curent                                   |


(cwf-reference-preference-keys)=



#### Chei de preferințe

| Cheie                         | Valoare implicită și comentariu                                                                                                                                                                                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"key_show_detailed_iob"`     | true va bloca datele IOB detaliate pe vizualizarea `iob2`, iar `iob1` (dacă este vizibilă și nu este înlocuită de o pictogramă) va afișa IOB total.<br />false va bloca IOB total pe vizualizarea `iob2`. poate fi folosit dacă lățimea `iob2` este prea mică pentru a afișa corect IOB detaliat |
| `"key_show_detailed_delta"`   | false (doar dacă designul nu este compatibil cu lățimea delta detaliate pentru vizualizările `delta` și `avg_delta`)                                                                                                                                                                                   |
| `"key_show_bgi"`              | true dacă designul dumneavoastră necesită informația `bgi`                                                                                                                                                                                                                                             |
| `"key_show_iob"`              | true dacă designul dumneavoastră necesită vizualizările `iob1` sau `iob2`                                                                                                                                                                                                                              |
| `"key_show_cob"`              | true dacă designul dumneavoastră necesită vizualizările `cob1` sau `cob2`                                                                                                                                                                                                                              |
| `"key_show_delta"`            | true dacă designul dumneavoastră necesită informația `delta`                                                                                                                                                                                                                                           |
| `"key_show_avg_delta"`        | true dacă designul dumneavoastră necesită informația `avg_delta`                                                                                                                                                                                                                                       |
| `"key_show_temp_target"`      | true dacă designul dumneavoastră necesită informația `tempTarget`                                                                                                                                                                                                                                      |
| `"key_show_reservoir_level"`  | true dacă designul dumneavoastră necesită informația `reservoir`                                                                                                                                                                                                                                       |
| `"key_show_uploader_battery"` | true dacă designul dumneavoastră necesită informația `uploader_battery` (bateria telefonului)                                                                                                                                                                                                          |
| `"key_show_rig_battery"`      | true dacă designul dumneavoastră necesită informația `rig_battery`                                                                                                                                                                                                                                     |
| `"key_show_temp_basal"`       | true dacă designul dumneavoastră necesită informația `basalRate`                                                                                                                                                                                                                                       |
| `"key_show_direction"`        | true dacă designul dumneavoastră necesită informația `direction` (săgețile de variație a glicemiei)                                                                                                                                                                                                    |
| `"key_show_ago"`              | true dacă designul dumneavoastră necesită informația `timestamp` (minute de la ultima glicemie primită)                                                                                                                                                                                                |
| `"key_show_bg"`               | true dacă designul dumneavoastră necesită informația `sgv` (valoarea glicemiei)                                                                                                                                                                                                                        |
| `"key_show_loop_status"`      | true dacă designul dumneavoastră necesită informația `loop` (starea buclei și cât timp a trecut)                                                                                                                                                                                                       |
| `"key_show_week_number"`      | true dacă designul dumneavoastră necesită informația `week_number`                                                                                                                                                                                                                                     |
| `"key_show_date"`             | true dacă designul dumneavoastră necesită informațiile `Date`, `Month` sau `Day of the week`                                                                                                                                                                                                           |




#### Chei interne

| Cheie                 | Comentariu                                                                                                                                                                                                       |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"filename"`          | Această cheie va fi creată (sau actualizată) automat când cadranul este încărcat și va conține numele local al fișierului zip din dosarul exports                                                                |
| `"cwf_authorization"` | această cheie va fi creată (când cadranul este încărcat) și actualizată de fiecare dată când preferința de autorizare este modificată în setările Ceas; va fi folosită pentru a sincroniza autorizarea cu ceasul |


(cwf-reference-list-of-general-parameters)=



### Lista parametrilor generali

| Cheie                    | Comentariu                                                                                                                                                                                                                                                                                    |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"highColor"`            | `"#FFFF00"`(implicit galben): culoarea valorii glicemiei, a săgeților de tendință și a valorii glicemiei din grafic, dacă glicemia este peste limita superioară (Hiper)                                                                                                                       |
| `"midColor"`             | `"#00FF00"`(implicit verde): culoarea valorii glicemiei, a săgeților de tendință și a valorii glicemiei din grafic, dacă glicemia este în interval                                                                                                                                            |
| `"lowColor"`             | `"#FF0000"`(implicit roșu): culoarea valorii glicemiei, a săgeților de tendință și a valorii glicemiei din grafic, dacă glicemia este sub limita inferioară (Hipo)                                                                                                                            |
| `"lowBatColor"`          | `"#E53935"`(implicit roșu închis): Culoarea `uploader_battery` când valoarea este mică (sub 30%)                                                                                                                                                                                              |
| `"carbColor"`            | `"#FB8C00"`(implicit portocaliu): culoarea punctelor de carbohidrați din grafic                                                                                                                                                                                                               |
| `"basalBackgroundColor"` | `"#0000FF"`(implicit albastru închis): culoarea curbei TBR din grafic                                                                                                                                                                                                                         |
| `"basalCenterColor"`     | `"#64B5F6"`(implicit albastru deschis): culoarea punctelor de bolus sau SMB din grafic                                                                                                                                                                                                        |
| `"gridColor"`            | `"#FFFFFF"`(implicit alb): culoarea liniilor și a scalei de text din grafic                                                                                                                                                                                                                   |
| `"pointSize"`            | 2 (implicit): dimensiunea punctelor din grafic (1 pentru puncte mici, 2 pentru puncte mari)                                                                                                                                                                                                   |
| `"enableSecond"`         | false (implicit): specifică dacă cadranul va gestiona secundele sau nu în vizualizările `time`, `second` sau `second_hand`. este important să existe coerență între vizibilitatea vizualizărilor și această setare generală, care permite actualizarea informației de timp în fiecare secundă |
| `"dayNameFormat"`        | "E" (implicit): de la "E" la "EEEE" specifică formatul numelui zilei (număr, nume scurt, nume complet)                                                                                                                                                                                        |
| `"monthFormat"`          | "MMM" (implicit): de la "M" la "MMMM" specifică formatul lunii (număr, nume scurt, nume complet)                                                                                                                                                                                              |


(cwf-reference-list-of-hardcoded-resource-files)=



### Lista fișierelor de resurse codate dur

Pentru majoritatea imaginilor, sufixele High și Low permit ajustarea imaginii în funcție de nivelul glicemiei (în interval, Hiper sau Hipo)

| Nume de fișiere                                                 | Comentariu                                                                                                                                                                                                                         |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CustomWatchface                                                 | Imaginea afișată la selectarea cadranului și în pluginul Ceas                                                                                                                                                                      |
| Background,<br />BackgroundHigh,<br />BackgroundLow | niciuna (implicit negru): imaginea de fundal. background este întotdeauna vizibil, iar culoarea implicită este negru dacă nu este furnizată nicio imagine. Culoarea poate fi modificată pentru a se potrivi cu designul cadranului |
| CoverChart,<br />CoverChartHigh,<br />CoverChartLow | niciuna (implicit): imagine aflată în fața graficului (trebuie să aibă transparență, pentru a se vedea graficul din spate). Poate fi folosită pentru a limita marginile graficului                                                 |
| CoverPlate,<br />CoverPlateHigh,<br />CoverPlateLow | cadran simplu (implicit): imagine aflată în fața tuturor valorilor text. transparența este obligatorie pentru a se vedea toate valorile din spate                                                                                  |
| HourHand,<br />HourHandHigh,<br />HourHandLow       | hour_hand (implicit): imaginea acului orar. este furnizată o imagine implicită, care poate fi colorată pentru a se potrivi cu designul analogic. Rețineți că axa de rotație va fi centrul imaginii                                 |
| MinuteHand,<br />MinuteHandHigh,<br />MinuteHandLow | minute_hand (implicit): imaginea acului minutar. este furnizată o imagine implicită, care poate fi colorată pentru a se potrivi cu designul analogic. Rețineți că axa de rotație va fi centrul imaginii                            |
| SecondHand,<br />SecondHandHigh,<br />SecondHandLow | second_hand (implicit): imaginea secundarului. este furnizată o imagine implicită, care poate fi colorată pentru a se potrivi cu designul analogic. Rețineți că axa de rotație va fi centrul imaginii                              |
| ArrowNone                                                       | ?? (implicit): imaginea afișată când nu este disponibilă nicio săgeată validă.                                                                                                                                                     |
| ArrowDoubleUp                                                   | ↑↑ (implicit): imaginea săgeții duble în sus                                                                                                                                                                                       |
| ArrowSingleUp                                                   | ↑ (implicit): imaginea săgeții simple în sus                                                                                                                                                                                       |
| Arrow45Up                                                       | ↗ (implicit): imaginea săgeții la patruzeci și cinci de grade în sus                                                                                                                                                               |
| ArrowFlat                                                       | → (implicit): imaginea săgeții orizontale                                                                                                                                                                                          |
| Arrow45Down                                                     | ↘ (implicit): imaginea săgeții la patruzeci și cinci de grade în jos                                                                                                                                                               |
| ArrowSingleDown                                                 | ↓ (implicit): imaginea săgeții simple în jos                                                                                                                                                                                       |
| ArrowDoubleDown                                                 | ↓↓ (implicit): imaginea săgeții duble în jos                                                                                                                                                                                       |


Pentru fiecare dintre numele de fișiere de mai sus, extensia poate fi `.jpg`, `.png` sau `.svg`. Dar fiți atenți: `.jpg` nu gestionează transparența (deci majoritatea fișierelor trebuie să fie .png sau .svg, ca să nu ascundă vizualizările aflate în spate...)

(cwf-reference-list-of-view-keys)=



### Lista cheilor de vizualizări

Această listă este ordonată de la fundal spre prim-plan. Este foarte important să cunoașteți această ordine când vă organizați cadranul, deoarece unele imagini sau texte pot fi ascunse de alte imagini.

Notă: toate cheile care includ `_Ext1` sau `_Ext2` la sfârșit sunt noi și dedicate cadranelor pentru mai mulți utilizatori.

| Cheie                                                                                  | Tipul vizualizării                       | Date atașate                                                                                                                                  | Cheie DynData                                                                                                                                    |
| -------------------------------------------------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"background"`                                                                         | Vizualizare imagine (Image View)         |                                                                                                                                               |                                                                                                                                                  |
| `"chart"`                                                                              | Vizualizare grafic specială (Chart View) | Curbe grafice                                                                                                                                 |                                                                                                                                                  |
| `"cover_chart"`                                                                        | Vizualizare imagine (Image View)         |                                                                                                                                               |                                                                                                                                                  |
| `"freetext1"`                                                                          | Vizualizare text (Text View)             |                                                                                                                                               |                                                                                                                                                  |
| `"freetext2"`                                                                          | Vizualizare text (Text View)             |                                                                                                                                               |                                                                                                                                                  |
| `"freetext3"`                                                                          | Vizualizare text (Text View)             |                                                                                                                                               |                                                                                                                                                  |
| `"freetext4"`                                                                          | Vizualizare text (Text View)             |                                                                                                                                               |                                                                                                                                                  |
| `"patient_name"` *<br/>`"patient_name_Ext1"` *<br/>`"patient_name_Ext2"` * | Vizualizare text (Text View)             | Numele pacientului                                                                                                                            |                                                                                                                                                  |
| `"iob1"`<br/>`"iob1_Ext1"` *<br/>`"iob1_Ext2"` *                           | Vizualizare text (Text View)             | Eticheta IOB sau IOB total                                                                                                                    |                                                                                                                                                  |
| `"iob2"`<br/>`"iob2_Ext1"` *<br/>`"iob2_Ext2"` *                           | Vizualizare text (Text View)             | IOB total sau IOB detaliat                                                                                                                    |                                                                                                                                                  |
| `"cob1"`<br/>`"cob1_Ext1"` *<br/>`"cob1_Ext2"` *                           | Vizualizare text (Text View)             | Eticheta carbohidrați                                                                                                                         |                                                                                                                                                  |
| `"cob2"`<br/>`"cob2_Ext1"` *<br/>`"cob2_Ext2"` *                           | Vizualizare text (Text View)             | Valoarea COB                                                                                                                                  |                                                                                                                                                  |
| `"delta"`<br/>`"delta_Ext1"` *<br/>`"delta_Ext2"` *                        | Vizualizare text (Text View)             | Delta scurtă (5 min)                                                                                                                          | delta<br/>delta_Ext1<br/>delta_Ext2                                                                                                  |
| `"avg_delta"`<br/>`"avg_delta_Ext1"` *<br/>`"avg_delta_Ext2"` *            | Vizualizare text (Text View)             | Delta medie (15 min)                                                                                                                          | avg_delta<br/>avg_delta_Ext1<br/>avg_delta_Ext2                                                                                  |
| `"tempTarget"`*<br/>`"tempTarget_Ext1"` *<br/>`"tempTarget_Ext2"` *        | Vizualizare text (Text View)             | Ținta glicemiei (valoare unică sau ținte min - max)                                                                                           | tempTarget<br/>tempTarget_Ext1<br/>tempTarget_Ext2                                                                                   |
| `"reservoir"`*<br/>`"reservoir_Ext1"` *<br/>`"reservoir_Ext2"` *           | Vizualizare text (Text View)             | Nivel rezervor                                                                                                                                | reservoir<br/>reservoirLevel<br/>reservoir_Ext1<br/>reservoirLevel_Ext1<br/>reservoir_Ext2<br/>reservoirLevel_Ext2 |
| `"uploader_battery"`                                                                   | Vizualizare text (Text View)             | nivelul bateriei telefonului (%)                                                                                                              | uploader_battery                                                                                                                                 |
| `"rig_battery"`<br/>`"rig_battery_Ext1"` *<br/>`"rig_battery_Ext2"` *      | Vizualizare text (Text View)             | nivelul bateriei dispozitivului (%)                                                                                                           | rig_battery<br/>rig_battery_Ext1<br/>rig_battery_Ext2                                                                            |
| `"basalRate"`<br/>`"basalRate_Ext1"` *<br/>`"basalRate_Ext2"` *            | Vizualizare text (Text View)             | % sau valoare absolută                                                                                                                        |                                                                                                                                                  |
| `"bgi"`<br/>`"bgi_Ext1"` *<br/>`"bgi_Ext2"` *                              | Vizualizare text (Text View)             | mgdl/(5 min) sau mmol/(5 min)                                                                                                                 |                                                                                                                                                  |
| `"status"` *<br/>`"status_Ext1"` *<br/>`"status_Ext2"` *                   | Vizualizare text (Text View)             | Sinteza IOB (indiferent de setarea IOB de pe ceas), IOB detaliat (în funcție de setarea de pe ceas) și BGI (în funcție de setarea de pe ceas) |                                                                                                                                                  |
| `"time"`                                                                               | Vizualizare text (Text View)             | HH:MM sau HH:MM:SS                                                                                                                            |                                                                                                                                                  |
| `"hour"`                                                                               | Vizualizare text (Text View)             | HH                                                                                                                                            |                                                                                                                                                  |
| `"minute"`                                                                             | Vizualizare text (Text View)             | MM                                                                                                                                            |                                                                                                                                                  |
| `"second"`                                                                             | Vizualizare text (Text View)             | SS                                                                                                                                            |                                                                                                                                                  |
| `"timePeriod"`                                                                         | Vizualizare text (Text View)             | AM sau PM                                                                                                                                     |                                                                                                                                                  |
| `"day_name"`                                                                           | Vizualizare text (Text View)             | numele zilei (vezi dayNameFormat)                                                                                                             | day_name                                                                                                                                         |
| `"day"`                                                                                | Vizualizare text (Text View)             | data DD                                                                                                                                       | day                                                                                                                                              |
| `"week_number"`                                                                        | Vizualizare text (Text View)             | (WW) numărul săptămânii                                                                                                                       | week_number                                                                                                                                      |
| `"month"`                                                                              | Vizualizare text (Text View)             | numele lunii (vezi monthFormat)                                                                                                               |                                                                                                                                                  |
| `"loop"`<br/>`"loop_Ext1"` *<br/>`"loop_Ext2"` *                           | Vizualizare text (Text View)             | minute de la ultima rulare și stare (săgeți colorate în fundal); culoarea săgeților poate fi ajustată cu DynData                              | loop                                                                                                                                             |
| `"direction"`<br/>`"direction_Ext1"` *<br/>`"direction_Ext2"` *            | Vizualizare imagine (Image View)         | TrendArrows                                                                                                                                   | direction                                                                                                                                        |
| `"timestamp"`<br/>`"timestamp_Ext1"` *<br/>`"timestamp_Ext2"` *            | Vizualizare text (Text View)             | număr întreg (minute de la ultima valoare)                                                                                                    | timestamp                                                                                                                                        |
| `"sgv"`<br/>`"sgv_Ext1"` *<br/>`"sgv_Ext2"` *                              | Vizualizare text (Text View)             | valoare sgv (mgdl sau mmol)                                                                                                                   | sgv<br />sgvLevel<br/>sgv_Ext1<br />sgvLevel_Ext1<br/>sgv_Ext2<br />sgvLevel_Ext2                                  |
| `"cover_plate"`                                                                        | Vizualizare imagine (Image View)         |                                                                                                                                               |                                                                                                                                                  |
| `"hour_hand"`                                                                          | Vizualizare imagine (Image View)         |                                                                                                                                               |                                                                                                                                                  |
| `"minute_hand"`                                                                        | Vizualizare imagine (Image View)         |                                                                                                                                               |                                                                                                                                                  |
| `"second_hand"`                                                                        | Vizualizare imagine (Image View)         |                                                                                                                                               |                                                                                                                                                  |


**Vizualizare adăugată în Custom Watchface V2.0 sau mai nou (disponibilă în wear apk AAPS 3.3.0 sau mai nou)*

(cwf-reference-list-of-json-keys)=



### Lista cheilor Json

(cwf-reference-common-keys)=



#### Chei comune

care pot fi folosite pentru toate tipurile de vizualizări (vizualizare text, vizualizare imagine, vizualizare grafic)

| Cheie                    | tip     | comentariu / valoare                                                                                                                                                                                                        |
| ------------------------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"width"`                | int     | lățimea vizualizării în pixeli                                                                                                                                                                                              |
| `"height"`               | int     | înălțimea vizualizării în pixeli                                                                                                                                                                                            |
| `"topmargin"`            | int     | marginea de sus în pixeli                                                                                                                                                                                                   |
| `"leftmargin"`           | int     | marginea din stânga în pixeli                                                                                                                                                                                               |
| `"rotation"`             | int     | unghiul de rotație în grade                                                                                                                                                                                                 |
| `"visibility"`           | string  | vedeți tabelul valorilor cheii                                                                                                                                                                                              |
| `"dynData"`              | string  | numele blocului-cheie care specifică datele dinamice de asociat și animația corespunzătoare (culori, imagine, deplasare, rotație)<br />`"dynData": "customName",` (vedeți mai jos )                                   |
| `"leftOffset"`           | boolean | includeți această cheie cu valoarea true pentru a activa deplasarea orizontală (valoare pozitivă sau negativă) în funcție de valoarea dynData                                                                               |
| `"topOffset"`            | boolean | includeți această cheie cu valoarea true pentru a activa deplasarea verticală (valoare pozitivă sau negativă) în funcție de valoarea dynData                                                                                |
| `"rotationOffset"`       | boolean | includeți această cheie cu valoarea true pentru a activa rotația (valoare pozitivă sau negativă) în funcție de valoarea dynData                                                                                             |
| `"twinView"`             | string  | cheia celeilalte vizualizări (în general, și cealaltă vizualizare include parametrul twinView cu cheia acestei vizualizări)                                                                                                 |
| `"topOffsetTwinHidden"`  | int     | numărul de pixeli cu care se mută poziția vizualizării pe verticală, dacă vizualizarea geamănă este ascunsă (valoare pozitivă sau negativă)<br />topOffsetTwinHidden = (topOffset twinView - topOffset thisView)/2    |
| `"leftOffsetTwinHidden"` | int     | numărul de pixeli cu care se mută poziția vizualizării pe orizontală, dacă vizualizarea geamănă este ascunsă (valoare pozitivă sau negativă)<br />leftOffsetTwinHidden= (leftOffset twinView - leftOffset thisView)/2 |
| `"dynPref"`              | string  | numele blocului-cheie care specifică preferința dinamică de asociat și animația corespunzătoare (culori, imagine, deplasare, rotație)<br />`"dynPref": "customName",` (vedeți mai jos )                               |


(cwf-reference-textview-keys)=



#### Chei TextView

| Cheie          | tip     | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"textsize"`   | int     | dimensiunea fontului în pixeli (țineți cont că fontul poate include margini sus și jos, deci dimensiunea reală a textului va fi în general mai mică decât numărul de pixeli setat). Rețineți că dimensiunea trebuie să fie mai mică decât înălțimea vizualizării, pentru a nu fi trunchiată                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `"gravity"`    | string  | vedeți tabelul valorilor cheii                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `"font"`       | string  | vedeți tabelul valorilor cheii pentru fonturile disponibile.<br />Poate fi și numele fișierului de font (fără extensie) pentru fonturile incluse în fișierul zip                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `"fontStyle"`  | string  | vedeți tabelul valorilor cheii                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `"fontColor"`  | string  | Gestionează culoarea fontului<br />`"#RRGGBB"`: cod de culoare în format RGB, valori hexazecimale; #FF0000 este roșu<br />`"#AARRGGBB"`: AA include informația alfa (transparență), 00 este transparent, FF este opac<br />`"bgColor"`: keyValue bgColor este o modalitate simplă de a folosi highColor, midColor sau lowColor în funcție de valoarea glicemiei                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `"allCaps"`    | boolean | true dacă doriți textul cu majuscule (în principal numele zilei sau al lunii)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `"background"` | string  | `resource_filename` puteți include o imagine de resursă ca fundal al vizualizării text (fișierul de resursă va fi redimensionat pentru a se potrivi cu înălțimea și lățimea vizualizării text, dar păstrând raportul imaginii). valoarea textului va fi în fața imaginii de fundal.<br />- Rețineți că această cheie poate fi folosită și pentru vizualizarea `chart`, pentru a seta un fundal personalizat al graficului, în fața imaginii de fundal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `"color"`      | string  | Gestionează culoarea fundalului vizualizării sau ajustează culoarea imaginii (doar pentru bitmap)<br />`"#RRGGBB"`: cod de culoare în format RGB, valori hexazecimale; #FF0000 este roșu<br />`"#AARRGGBB"`: AA include informația alfa (transparență), 00 este transparent, FF este opac<br />`"bgColor"`: keyValue bgColor este o modalitate simplă de a folosi highColor, midColor sau lowColor în funcție de valoarea glicemiei<br />- Pentru imaginile încorporate implicite (ac, cadran), culoarea va fi aplicată direct; pentru imaginile bitmap (jpg sau png) se va aplica un filtru cu gradient de saturație pe imagine<br />- Pentru svg, acest parametru nu are niciun efect (culoarea fișierelor svg nu poate fi modificată)<br />- Rețineți că această cheie poate fi folosită și pentru vizualizarea `chart`, pentru a seta un fundal personalizat al graficului, în fața imaginii de fundal |
| `"textvalue"`  | string  | Cheie specifică celor 4 vizualizări de text liber incluse în structură (de la freetext1 la freetext4); vă permite să setați textul care trebuie inclus (poate fi o etichetă sau doar `:`, dacă doriți să adăugați un separator între vizualizarea orei și cea a minutelor...)  
Începând cu pluginul Custom Watchface v2 (AAPS 3.3), textvalue poate fi folosit pentru a include un șir de formatare pentru celelalte vizualizări text (pentru a fi folosit cu cheia `dynValue` și cu `dynData` sau `dynPref`). de exemplu                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `"dynValue"`*  | boolean | true dacă doriți să includeți valoarea brută ca double. Util cu cheia `textvalue`, dacă doriți un format dedicat pentru afișarea valorii                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |


**Cheie adăugată în Custom Watchface V2.0 sau mai nou (disponibilă în wear apk AAPS 3.3.0 sau mai nou)*

(cwf-reference-imageview-keys)=



#### Chei ImageView

| Cheie     | tip    | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"color"` | string | Gestionează culoarea fundalului vizualizării sau ajustează culoarea imaginii (doar pentru bitmap)<br />`"#RRGGBB"`: cod de culoare în format RGB, valori hexazecimale; #FF0000 este roșu<br />`"#AARRGGBB"`: AA include informația alfa (transparență), 00 este transparent, FF este opac<br />`"bgColor"`: keyValue bgColor este o modalitate simplă de a folosi highColor, midColor sau lowColor în funcție de valoarea glicemiei<br />- Pentru imaginile încorporate implicite (ac, cadran), culoarea va fi aplicată direct; pentru imaginile bitmap (jpg sau png) se va aplica un filtru cu gradient de saturație pe imagine<br />- Pentru svg, acest parametru nu are niciun efect (culoarea fișierelor svg nu poate fi modificată)<br />- Rețineți că această cheie poate fi folosită și pentru vizualizarea `chart`, pentru a seta un fundal personalizat al graficului, în fața imaginii de fundal |


(cwf-reference-chartview-keys)=



#### Chei ChartView

| Cheie          | tip    | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"color"`      | string | Gestionează culoarea fundalului vizualizării sau ajustează culoarea imaginii (doar pentru bitmap)<br />`"#RRGGBB"`: cod de culoare în format RGB, valori hexazecimale; #FF0000 este roșu<br />`"#AARRGGBB"`: AA include informația alfa (transparență), 00 este transparent, FF este opac<br />`"bgColor"`: keyValue bgColor este o modalitate simplă de a folosi highColor, midColor sau lowColor în funcție de valoarea glicemiei<br />- Pentru imaginile încorporate implicite (ac, cadran), culoarea va fi aplicată direct; pentru imaginile bitmap (jpg sau png) se va aplica un filtru cu gradient de saturație pe imagine<br />- Pentru svg, acest parametru nu are niciun efect (culoarea fișierelor svg nu poate fi modificată)<br />- Rețineți că această cheie poate fi folosită și pentru vizualizarea `chart`, pentru a seta un fundal personalizat al graficului, în fața imaginii de fundal |
| `"background"` | string | `resource_filename` puteți include o imagine de resursă ca fundal al vizualizării text (fișierul de resursă va fi redimensionat pentru a se potrivi cu înălțimea și lățimea vizualizării text, dar păstrând raportul imaginii). valoarea textului va fi în fața imaginii de fundal.<br />- Rețineți că această cheie poate fi folosită și pentru vizualizarea `chart`, pentru a seta un fundal personalizat al graficului, în fața imaginii de fundal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |


(cwf-reference-key-values)=



### Valorile cheilor

| Valoarea cheii               | cheie      | comentariu                                                                                        |
| ---------------------------- | ---------- | ------------------------------------------------------------------------------------------------- |
| `"gone"`                     | visibility | vizualizare ascunsă                                                                               |
| `"visible"`                  | visibility | vizualizare vizibilă în cadran (dar vizibilitatea poate fi activată sau dezactivată în parametri) |
| `"center"`                   | gravity    | textul este centrat vertical și orizontal în vizualizare                                          |
| `"left"`                     | gravity    | textul este centrat vertical, dar aliniat la stânga în vizualizare                                |
| `"right"`                    | gravity    | textul este centrat vertical, dar aliniat la dreapta în vizualizare                               |
| `"sans_serif"`               | font       |                                                                                                   |
| `"default"`                  | font       |                                                                                                   |
| `"default_bold"`             | font       |                                                                                                   |
| `"monospace"`                | font       |                                                                                                   |
| `"serif"`                    | font       |                                                                                                   |
| `"roboto_condensed_bold"`    | font       |                                                                                                   |
| `"roboto_condensed_light"`   | font       |                                                                                                   |
| `"roboto_condensed_regular"` | font       |                                                                                                   |
| `"roboto_slab_light"`        | font       |                                                                                                   |
| `"normal"`                   | fontStyle  |                                                                                                   |
| `"bold"`                     | fontStyle  |                                                                                                   |
| `"bold_italic"`              | fontStyle  |                                                                                                   |
| `"italic"`                   | fontStyle  |                                                                                                   |


(cwf-reference-dyndata-keys)=



### Chei DynData

| Cheie                     | tip    | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"dynData"`               | bloc   | definește blocul care conține toate blocurile de date dinamice folosite pentru vizualizări. în general după ultima vizualizare.<br />Toate cheile definite în acest bloc vor fi folosite ca valoare de cheie în blocul vizualizării:<br />`"dynData": { dynData blocks }`<br />iar fiecare bloc este definit de un nume personalizat și de mai multe chei în interior:<br />`"customName": { one dynData block }`                                                                                     |
| `"valueKey"`              | string | numele datei dinamice de folosit (în general același cu cheia vizualizării asociate).<br />Dacă nu există, se vor folosi valorile implicite ale vizualizării care folosește acest bloc. <br />de exemplu, puteți defini un bloc pentru personalizarea procentului nivelului bateriei fără a specifica valueKey, apoi puteți folosi același bloc pentru a personaliza uploader_battery și rig_battery                                                                                                            |
| `"minData"`               | int    | specifică valoarea minimă luată în considerare pentru datele AAPS: de exemplu, dacă valoarea este sgv (unitate internă mgdl) și minData este setat la 50, toate valorile glicemiei sub 50mgdl vor fi setate la 50.<br />- Rețineți că minData și maxData vor fi folosite pentru a calcula valorile dinamice (în pixeli sau în grade).                                                                                                                                                                                   |
| `"maxData"`               | int    | specifică valoarea maximă luată în considerare pentru datele AAPS: de exemplu, dacă valoarea este sgv (unitate internă mgdl) și maxData este setat la 330, toate valorile glicemiei peste 330mgdl vor fi setate la 330.                                                                                                                                                                                                                                                                                                       |
| `"leftOffset"`            | bloc   | Specifică deplasarea orizontală a vizualizării, în pixeli, în funcție de valorile minime și maxime.<br />- Include cheia `minValue`, cheia `maxValue` și cheia `invalidValue` (opțional)<br />- Dacă datele sunt mai mici sau egale cu minData, vizualizarea va fi deplasată cu minValue pixeli, iar dacă datele sunt mai mari sau egale cu maxData, vizualizarea va fi deplasată cu maxValue pixeli<br />Rețineți că, pentru a aplica această deplasare, `leftOffset` trebuie setat la true în vizualizare |
| `"topOffset"`             | bloc   | Specifică deplasarea verticală a vizualizării, în pixeli, în funcție de valorile minime și maxime.<br />- Include cheia `minValue`, cheia `maxValue` și cheia `invalidValue` (opțional)<br />- Dacă datele sunt mai mici sau egale cu minData, vizualizarea va fi deplasată cu minValue pixeli, iar dacă datele sunt mai mari sau egale cu maxData, vizualizarea va fi deplasată cu maxValue pixeli<br />Rețineți că, pentru a aplica această deplasare, topOffset trebuie setat la true în vizualizare     |
| `"rotationOffset"`        | bloc   | Specifică unghiul de rotație al vizualizării, în grade, în funcție de valorile minime și maxime.<br />- Include cheia `minValue`, cheia `maxValue` și cheia `invalidValue` (opțional)<br />- Dacă datele sunt mai mici sau egale cu `minData`, vizualizarea se va roti cu `minValue` grade, iar dacă datele sunt mai mari sau egale cu `maxData`, vizualizarea se va roti cu `maxValue` grade<br />Rețineți că, pentru a aplica această rotație, `rotationOffset` trebuie setat la true în vizualizare      |
| `"dynValue"`*             | bloc   | Specifică conversia dynValue din intervalul min și max în valorile min și max.<br />- Include cheia `minValue`, cheia `maxValue` și cheia `invalidValue` (opțional)<br />- Dacă datele sunt mai mici sau egale cu `minData`, dynValue trimis va fi minValue (convertit în double), iar dacă datele sunt mai mari sau egale cu `maxData`, dynValue calculat va fi maxValue (convertit în double)<br />Rețineți că, pentru a aplica această conversie, cheia `dynValue` trebuie setată la true în vizualizare |
| `"minValue"`              | int    | valoarea rezultată de aplicat vizualizării (cheie aplicabilă doar într-un bloc leftOffset, topOffset sau rotationOffset)                                                                                                                                                                                                                                                                                                                                                                                                      |
| `"maxValue"`              | int    | valoarea rezultată de aplicat vizualizării (cheie aplicabilă doar într-un bloc leftOffset, topOffset sau rotationOffset)                                                                                                                                                                                                                                                                                                                                                                                                      |
| `"invalidValue"`          | int    | valoarea rezultată de aplicat vizualizării dacă datele sunt invalide (cheie aplicabilă doar într-un bloc leftOffset, topOffset sau rotationOffset)                                                                                                                                                                                                                                                                                                                                                                            |
| `"invalidImage"`          | string | `resource_filename` de folosit pentru ImageView sau pentru fundalul TextView dacă datele sunt invalide                                                                                                                                                                                                                                                                                                                                                                                                                        |
| image*1_to_n*           | string | `resource_filename` imaginea de folosit pentru fiecare pas între minData (sau aproape de minData) cu `"image1"` și maxData (sau aproape de maxData) cu image*n*<br />Dacă, de exemplu, puneți 5 imagini (de la image1 la image5), intervalul dintre minData și maxData va fi împărțit în 5 pași și, în funcție de valoarea datei, va fi afișată imaginea corespunzătoare                                                                                                                                                |
| `"invalidFontColor"`      | string | Gestionează pașii fontColor dacă datele sunt invalide<br />`"#RRGGBB"` sau `"#AARRGGBB"`: culoarea de folosit dacă se primesc date invalide (poate fi transparentă dacă AA=00)                                                                                                                                                                                                                                                                                                                                          |
| fontColor*1_to_n*       | string | Gestionează pașii fontColor<br />`"#RRGGBB"` sau `"#AARRGGBB"`: culoarea de folosit pentru fiecare pas între minData (sau aproape de minData) cu `"fontColor1"` și maxData (sau aproape de maxData) cu fontColor*n*                                                                                                                                                                                                                                                                                                     |
| `"invalidColor"`          | string | Gestionează pașii culorii de fundal sau ai culorii imaginii dacă datele sunt invalide<br />`"#RRGGBB"` sau `"#AARRGGBB"`: culoarea de folosit dacă se primesc date invalide (poate fi transparentă dacă AA=00)                                                                                                                                                                                                                                                                                                          |
| color*1_to_n*           | string | Gestionează pașii culorii de fundal sau ai culorii imaginii<br />`"#RRGGBB"` sau `"#AARRGGBB"`: culoarea de folosit pentru fiecare pas între minData (sau aproape de minData) cu `"color1"` și maxData (sau aproape de maxData) cu color*n*                                                                                                                                                                                                                                                                             |
| `"invalidTextSize"`       | int    | Gestionează dimensiunile textului dacă datele sunt invalide                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| textsize*1_to_n*        | int    | Gestionează dimensiunea textului de folosit pentru fiecare pas între minData (sau aproape de minData) cu `"textsize1"` și maxData (sau aproape de maxData) cu textsize*n*                                                                                                                                                                                                                                                                                                                                                     |
| `"invalidLeftOffset"`     | int    | Gestionează pașii leftOffset dacă datele sunt invalide                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| leftOffset*1_to_n*      | int    | Gestionează leftOffset-ul de folosit pentru fiecare pas între minData (sau aproape de minData) cu `"leftOffset1"` și maxData (sau aproape de maxData) cu leftOffset*n*<br />Rețineți că poate fi folosit cu dynPref pentru a deplasa o vizualizare când alta este ascunsă...                                                                                                                                                                                                                                            |
| `"invalidTopOffset"`      | int    | Gestionează pașii topOffset dacă datele sunt invalide                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| topOffset*1_to_n*       | int    | Gestionează topOffset-ul de folosit pentru fiecare pas între minData (sau aproape de minData) cu topOffset1 și maxData (sau aproape de maxData) cu topOffset*n*<br />Rețineți că poate fi folosit cu dynPref pentru a deplasa o vizualizare când alta este ascunsă...                                                                                                                                                                                                                                                   |
| `"invalidRotationOffset"` | int    | Gestionează pașii rotationOffset dacă datele sunt invalide                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| rotationOffset*1_to_n*  | int    | Gestionează rotationOffset-ul de folosit pentru fiecare pas între minData (sau aproape de minData) cu rotationOffset1 și maxData (sau aproape de maxData) cu rotationOffset*n*                                                                                                                                                                                                                                                                                                                                                |
| `"invalidTextvalue"`*     | string | Gestionează textvalue dacă datele sunt invalide                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| textvalue*1_to_n* *     | string | Gestionează textvalue de folosit pentru fiecare pas între minData (sau aproape de minData) cu textvalue1 și maxData (sau aproape de maxData) cu textvalue*n*<br />Rețineți că poate include un șir de formatare dacă `"dynValue"` este setat la true în vizualizare                                                                                                                                                                                                                                                     |


**Cheie adăugată în Custom Watchface V2.0 sau mai nou (disponibilă în wear apk AAPS 3.3.0 sau mai nou)*

(cwf-reference-dyndata-key-values)=



### Valorile cheilor DynData

| Valoarea cheii                                                                              | cheie    | comment                                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"sgv"`<br/>`"sgv_Ext1"` *<br>`"sgv_Ext2"` *                                    | valueKey | minData implicit = 39 mgdl<br />maxData implicit = 400 mgdl<br />- Rețineți că maxData real depinde de senzorul dumneavoastră, iar unitățile sunt întotdeauna mgdl pentru valorile interne                                                                                            |
| `"sgvLevel"`<br/>`"sgvLevel_Ext1"` *<br/>`"sgvLevel_Ext2"` *                    | valueKey | minData implicit = -1 (Hipo)<br />maxData implicit = 1 (Hiper)<br />dacă glicemia este în interval = 0                                                                                                                                                                                |
| `"direction"`<br/>`"direction_Ext1"` *<br/>`"direction_Ext2"` *                 | valueKey | minData implicit = 1 (dublă în jos)<br />maxData implicit = 7 (dublă în sus)<br />săgeată orizontală = 4<br />Eroare sau date lipsă = 0                                                                                                                                         |
| `"delta"`<br/>`"delta_Ext1"` *<br/>`"delta_Ext2"` *                             | valueKey | minData implicit = -25 mgdl<br />maxData implicit = 25 mgdl<br />- Rețineți că minData și maxData reale pot fi mai mari, iar unitățile sunt întotdeauna mgdl pentru valorile interne                                                                                                  |
| `"avg_delta"`<br/>`"avg_delta_Ext1"` *<br/>`"avg_delta_Ext2"` *                 | valueKey | minData implicit = -25 mgdl<br />maxData implicit = 25 mgdl<br />- Rețineți că minData și maxData reale pot fi mai mari, iar unitățile sunt întotdeauna mgdl pentru valorile interne                                                                                                  |
| `"tempTarget"`*<br/>`"tempTarget_Ext1"` *<br/>`"tempTarget_Ext2"` *             | valueKey | minData implicit = 0 (ținta din profil)<br />maxData implicit = 2 (țintă temporară)<br />Ținta ajustată de buclă = 1<br/>Informație implicită sau lipsă = 0                                                                                                                     |
| `"reservoir"`*<br/>`"reservoir_Ext1"` *<br/>`"reservoir_Ext2"` *                | valueKey | minData implicit = 0 U<br />maxData implicit = 500 U                                                                                                                                                                                                                                        |
| `"reservoirLevel"`*<br/>`"reservoirLevel_Ext1"` *<br/>`"reservoirLevel_Ext2"` * | valueKey | minData implicit = 0 (culoare standard)<br/>maxData implicit = 2 (culoare urgentă)<br/>Culoarea de avertizare = 1                                                                                                                                                                     |
| `"uploader_battery"`                                                                        | valueKey | minData implicit = 0 %<br />maxData implicit = 100%                                                                                                                                                                                                                                         |
| `"rig_battery"`<br/>`"rig_battery_Ext1"` *<br/>`"rig_battery_Ext2"` *           | valueKey | minData implicit = 0 %<br />maxData implicit = 100%                                                                                                                                                                                                                                         |
| `"timestamp"`<br/>`"timestamp_Ext1"` *<br/>`"timestamp_Ext2"` *                 | valueKey | minData implicit = 0 min<br />maxData implicit = 60 min                                                                                                                                                                                                                                     |
| `"loop"`<br/>`"loop_Ext1"` *<br/>`"loop_Ext2"` *                                | valueKey | minData implicit = 0 min<br />maxData implicit = 28 min<br />- Rețineți că săgețile de stare sunt verzi sub 14 min și roșii peste 14 min. Deci, dacă puneți 2 imagini, puteți înlocui fundalul stării cu imaginile dumneavoastră personalizate, folosind minData și maxData implicite |
| `"day"`                                                                                     | valueKey | minData implicit = 1<br />maxData implicit = 31                                                                                                                                                                                                                                             |
| `"day_name"`                                                                                | valueKey | minData implicit = 1<br />maxData implicit = 7                                                                                                                                                                                                                                              |
| `"month"`                                                                                   | valueKey | minData implicit = 1<br />maxData implicit = 12                                                                                                                                                                                                                                             |
| `"week_number"`                                                                             | valueKey | minData implicit = 1<br />maxData implicit = 53                                                                                                                                                                                                                                             |


**Cheie adăugată în Custom Watchface V2.0 sau mai nou (disponibilă în wear apk AAPS 3.3.0 sau mai nou)*

(cwf-reference-dynpref-keys)=



### Chei DynPref

| Cheie            | tip    | comment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"dynPref"`      | bloc   | definește blocul care conține toate blocurile de preferințe dinamice folosite pentru vizualizări. În general după ultima vizualizare sau după blocul dynData.<br />Toate cheile definite în acest bloc vor fi folosite ca valoare de cheie în blocul vizualizării:<br />`"dynPref": { dynPref blocks }`<br />iar fiecare bloc este definit de un nume personalizat și de mai multe chei în interior:<br />`"customName": { one dynPref block }`                                                                                                                       |
| `"dynPref"`      | string | *Într-un bloc de vizualizare*<br />numele blocului dynPref de folosit (în general același cu cheia vizualizării asociate sau cu preferința asociată).                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `"dynPref"`      | string | *Într-un bloc dynData parțial, inclus într-un bloc dynPref*<br />numele blocului dynPref de folosit pentru a completa blocul dynData. Acest lucru vă permite să ajustați un bloc dynData în funcție de mai multe preferințe                                                                                                                                                                                                                                                                                                                                                             |
| `"dynPrefColor"` | string | această cheie este specifică blocului principal cu toate culorile principale (highColor, midColor, lowColor, culorile graficului...). o veți folosi dacă doriți să ajustați culorile principale în funcție de preferințe                                                                                                                                                                                                                                                                                                                                                                      |
| `"prefKey"`      | string | specifică valoarea cheii de preferință care va fi folosită pentru a obține preferințele utilizatorului (vedeți [Valorile PrefKey](#cwf-reference-prefkey-values) mai jos). Această cheie trebuie folosită într-un bloc `dynPref`.<br />Apoi, în funcție de cheia de preferință, blocul `dynPref` trebuie să conțină tot atâtea chei câte valori are prefKey.<br />Rețineți că, de cele mai multe ori, preferințele sunt „Boolean”, deci în blocul dynPref veți găsi aceste două blocuri dynData: <br />`"true": { dynData Block },`<br />`"false": { dynData Block }` |
| `"true"`         | bloc   | majoritatea preferințelor setează o valoare booleană `"true"` sau `"false"`. Veți specifica blocul dynData de folosit dacă preferința selectată de utilizator este true.<br />Rețineți că, dacă blocul conține și o cheie `"dynPref":`, blocul dynData va fi îmbinat cu celălalt bloc. Acest lucru vă permite să ajustați, de exemplu, culoarea în funcție de o preferință și dimensiunea textului în funcție de altă preferință                                                                                                                                                        |
| `"false"`        | bloc   | majoritatea preferințelor setează o valoare booleană `"true"` sau `"false"`. Veți specifica blocul dynData de folosit dacă preferința selectată de utilizator este false.<br />Rețineți că, dacă blocul conține și o cheie `"dynPref":`, blocul dynData va fi îmbinat cu celălalt bloc. Acest lucru vă permite să ajustați, de exemplu, culoarea în funcție de o preferință și dimensiunea textului în funcție de altă preferință                                                                                                                                                       |


(cwf-reference-prefkey-values)=



### Valorile PrefKey

Toate cheile incluse în capitolul [Chei de preferințe](#cwf-reference-preference-keys) de mai sus pot fi folosite pentru a ajusta parametrii vizualizărilor 

Puteți folosi și aceste chei suplimentare, de mai jos, incluse în parametrii specifici AAPS (Custom):

| Cheie                 | tip     | comment                                                                                                                                                                                                                                                                                                                                                                                            |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"key_units"`         | boolean | *true*: dacă unitățile selectate în AAPS sunt mgdl<br />*false*: dacă unitățile selectate în AAPS sunt mmol                                                                                                                                                                                                                                                                                  |
| `"key_dark"`          | boolean | *true*: pentru a folosi un fundal închis la culoare<br />*false*: pentru a folosi un fundal deschis la culoare<br />Notă: acest parametru este adesea folosit în cadranele AAPS anterioare (AAPS, AAPS V2...)                                                                                                                                                                          |
| `"key_match_divider"` | boolean | *true*: separatorul inclus în AAPS, cadranele AAPS v2 nu vor fi vizibile<br />*false*: separatorul inclus în AAPS, cadranele AAPS v2 vor fi vizibile<br />Notă: această setare este adesea combinată cu preferința dark (folosind cheia `dynPref` în blocul `dynData`) pentru a seta culoarea textului (și a fundalului) la aceeași culoare sau la culoarea opusă parametrului dark... |
