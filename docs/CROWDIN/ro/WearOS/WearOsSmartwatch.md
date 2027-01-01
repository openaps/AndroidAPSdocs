# Configurarea AAPS pe ceasul dumneavoastră Wear OS

Instrucțiunile de mai jos se aplică apk-ului **AAPS Wear** pe care trebuie să îl construiți. Dacă nu l-ați construit încă, consultați ghidul indicat [aici](../WearOS/BuildingAapsWearOS.md). La construire, asigurați-vă că folosiți același fișier keystore pe care l-ați folosit pentru apk-ul **AAPS** de pe telefon.

Puteți folosi o parte din informații și pentru apk-urile **AAPSClient** și **PumpControl** **Wear**. Fiecare aplicație **Wear** va comunica cu aplicația corespunzătoare de pe telefon. De exemplu: aplicația **AAPSClient Wear** poate fi folosită pentru a afișa datele **AAPSClient** și nu datele **AAPS**. Când mai multe variante de client (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) sunt instalate una lângă alta, plăcile fiecăreia au un mic antet în culoarea de accent a variantei respective, pentru a le putea deosebi în timp ce glisați.

## Versiunile Wear OS și compatibilitatea

(wearos-watchface-changes)=

### Modificările cadranelor Wear OS (impactul asupra cadranelor AAPS)

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

În iunie 2025, Google a [anunțat modificări](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html) care elimină treptat motorul vechi de cadrane (motorul AndroidX / Wearable Support Library, sau „WSL”) în favoarea noului **Watch Face Format**, declarativ. Cadranele personalizate **AAPS** sunt construite pe motorul vechi, deci cu cât versiunea Wear OS este mai nouă, cu atât este mai probabil ca un cadran AAPS să funcționeze defectuos sau să nu mai funcționeze.

Acest lucru afectează în special **cadranele**; **complicațiile**, plăcile și funcțiile de control de la distanță ale AAPS nu sunt afectate. Este și motivul pentru care **o actualizare de firmware/sistem pe un ceas Wear OS poate strica cadranele AAPS**, iar ceasul nu poate fi readus ulterior la o versiune Wear OS mai veche. Dacă cadranul dumneavoastră AAPS funcționează în prezent, **dezactivați actualizările automate ale ceasului**.
```

Tabelul de mai jos rezumă cum afectează modificarea Google cadranele AAPS (cu motor vechi), în funcție de versiunea Wear OS:

| Versiunea Wear OS       | Android de bază | Nivel API | Impact asupra cadranelor AAPS (vechi)                                                                                                                                                                                                      |
| ----------------------- | --------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Wear OS 6               | Android 16      | 36        | **Cadranele vechi nu mai sunt disponibile** — AAPS instalează în schimb un [cadran Watch Face Format](#wearos-aaps-v4-watchface): cadranul dumneavoastră personalizat, cadranul cu complicații AAPS V4 sau cadranul cu prezentare generală |
| Wear OS 5               | Android 14      | 34        | **Sever** — modul activ (interactiv) eșuează adesea, complicațiile îngheață, animațiile se opresc                                                                                                                                          |
| Wear OS 4               | Android 13      | 33        | **Moderat** — limitare a vitezei, actualizări ratate, defecțiuni parțiale                                                                                                                                                                  |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11      | 30        | **Redus** — motorul vechi este încă acceptat                                                                                                                                                                                               |

Dacă ceasul dumneavoastră rulează o versiune în care cadranele AAPS nu sunt fiabile, puteți afișa în schimb datele AAPS prin **complicații** pe un cadran compatibil sau puteți folosi [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) cu o complicație, alimentat de modulul [Aplicații tip companion externe](#external-companion-apps) din **AAPS**. Pe **Wear OS 6 și mai nou**, AAPS instalează un cadran de înlocuire construit în noul format — vezi mai jos.

(wearos-aaps-v4-watchface)=

### Wear OS 6 și mai nou — cadranul pe care îl instalează AAPS

Ceasurile cu **Wear OS 6 sau mai nou** nu pot rula cadranele AAPS clasice ca cadrane. Pentru aceste ceasuri, aplicația AAPS pentru ceas aduce trei cadrane construite în noul format **Watch Face Format** de la Google. Wear OS permite unei aplicații să instaleze doar **un singur** cadran, așa că dumneavoastră alegeți care este pe ceas:

- **Cadran personalizat** (implicit): afișează cadranul personalizat pe care l-ați încărcat de pe telefon cu **Încărcați cadranul** (consultați [Trecerea la un cadran AAPS](#WearOS_changing-to-AAPS-watchface)). Ceasul desenează designul dumneavoastră ca imagine, deci toate cadranele personalizate existente funcționează. Pozițiile de complicații pe care le poate defini un cadran personalizat **nu sunt disponibile** în această imagine, deoarece Wear OS livrează date de complicații numai unui cadran real. Apăsați lung pe cadran pentru a ajunge la singura sa setare: dacă afișajul mereu activ arată un ceas simplu sau designul dumneavoastră, estompat.
- **Cadran cu complicații** (cadranul **AAPS V4**): cele **șapte poziții de complicații** vin **preconfigurate cu date AAPS**: valoarea glicemiei, IOB, COB, [complicația Grafic glicemie](#Watchfaces-complications), rata bazală / ținta temporară și pictograma **modului de funcționare** în poziția din stânga sus (apăsați-o pentru a schimba modul buclei de pe ceas). Apăsați ora din partea de sus pentru a deschide aplicația de alarmă a ceasului. Puteți schimba ce afișează fiecare poziție în editorul de cadran.
- **Cadran cu prezentare generală** {bdg-info}`AAPS 4.0.2+`: un cadran simplu, ușor de citit, care arată ca prezentarea generală de pe telefon. Afișează cercul glicemiei, IOB, COB și un rând pentru ce face bucla cu insulina acum. Vedeți [Cadran cu prezentare generală](#wearos-overview-watchface).

Alegeți pe telefon: deschideți modulul **Ceas** și uitați-vă sub **Cadran instalat pe ceas**. Acest card este afișat numai cât timp este conectat un ceas cu Wear OS 6 sau mai nou.

{bdg-info}`AAPS 4.0.2+` Fiecare cadran are un card cu o imagine de previzualizare și o scurtă descriere. Glisați lateral pentru a vedea celelalte carduri. Cardul cadranului care este pe ceas are un chenar și textul **Pe ceas**. Pentru a schimba cadranul, apăsați **Utilizați pe ceas** pe alt card. (**AAPS** 4.0.1 și versiunile mai vechi afișează o listă cu primele două cadrane.)

![Modulul Ceas cu cardurile cadranelor, cadranul cu prezentare generală este pe ceas](../images/wearos/wear_plugin_watchface_cards.png)

**AAPS** vă cere confirmarea, deoarece ceasul își înlocuiește imediat cadranul. Când treceți de la **Cadran cu complicații** sau de la **Cadran cu prezentare generală** la alt cadran, complicațiile pe care le-ați schimbat în editorul de cadran revin la valorile implicite. Confirmarea spune acest lucru. Butoanele pentru un cadran personalizat (**Încărcați cadranul** și celelalte) sunt afișate numai cât timp cardul **Cadran personalizat** este vizibil. Dacă încărcați un cadran personalizat cât timp alt cadran este pe ceas, **AAPS** vă amintește să selectați **Cadran personalizat**.

Un card poate afișa **Actualizați AAPS pe ceas pentru a folosi acest cadran** în locul butonului. Atunci aplicația **AAPS** de pe ceas este mai veche decât cea de pe telefon. Instalați aceeași versiune de **AAPS Wear** pe ceas.

- Cadranul selectat este **instalat și activat automat** prima dată când aplicația AAPS de pe ceas rulează pe un astfel de ceas și este **actualizat automat** împreună cu aplicația de pe ceas.
- Dacă ați șters cadranul, apare o intrare **Instalați cadranul** în partea de jos a **meniului principal** AAPS de pe ceas — apăsați-o pentru a reinstala.

Cât timp este conectat un ceas cu Wear OS 5 sau mai vechi, cardul **Cadran instalat pe ceas** nu este afișat deloc (mecanismul pe care se bazează necesită Wear OS 6); cadranele clasice funcționează acolo ca înainte.

(wearos-complications-watchface-setup)=

### Cadran cu complicații — configurare recomandată

**Cadranul cu complicații** are șapte poziții de complicații. Apăsați lung pe cadran, apăsați **Customize** (Personalizare) și alegeți o sursă de date pentru fiecare poziție. Pozițiile sunt numerotate ca în editorul de cadran: **1** stânga, **2** centru, **3** dreapta, **4** graficul, **5** jos, **6** stânga sus și **7** dreapta sus.

| Configurare implicită                                                                                 | Configurare alternativă                                                                                     |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| ![Cadran cu complicații, configurare implicită](../images/wearos/complications_watchface_default.png) | ![Cadran cu complicații, configurare alternativă](../images/wearos/complications_watchface_alternative.png) |

| Poziție | Poziție     | Implicit                                                                                     | Alternativă                                            |
| ------- | ----------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| 1       | Stânga      | Pictogramă IoB                                                                               | CoB & IoB                                              |
| 2       | Centru      | Glicemie                                                                                     | Glicemie                                               |
| 3       | Dreapta     | Pictogramă CoB                                                                               | RB & Țintă                                             |
| 4       | Grafic      | Grafic glicemie                                                                              | Grafic glicemie                                        |
| 5       | Jos         | RB & Țintă                                                                                   | Baterie Încărcător date/Telefon                        |
| 6       | Stânga sus  | Mod de funcționare                                                                           | Mod de funcționare                                     |
| 7       | Dreapta sus | Baterie Încărcător date/Telefon sau o comandă rapidă către aplicația **Amânați alertă AAPS** | Comandă rapidă către aplicația **Amânați alertă AAPS** |

Comanda rapidă **Amânați alertă AAPS** se alege din complicațiile **App shortcut** (comandă rapidă aplicație) proprii ale ceasului. Apăsarea ei amână alarma care sună pe telefon.

```{tip}
Activați **Afișaj mereu activ** pe ceas (**Setări** > **Afișaj**). Cadranul continuă atunci să afișeze glicemia când mâna este jos, în loc de un ecran gol sau un ceas simplu.
```

```{admonition} No complication data while the watch is locked
:class: note
Dacă este setat un **tip de blocare** în **Setări** > **Securitate și confidențialitate**, ceasul ascunde datele complicațiilor cât timp este blocat, iar cadranul afișează poziții goale până când îl deblocați. Pentru ca datele să rămână vizibile, dezactivați **Ascunderea informațiilor** în același meniu.
```

(wearos-overview-watchface)=

### Cadran cu prezentare generală

{bdg-info}`AAPS 4.0.2+`

**Cadranul cu prezentare generală** este un cadran simplu, ușor de citit. Arată ca prezentarea generală de pe telefon, așa că nu trebuie să învățați două imagini. Pentru a-l pune pe ceas, vedeți [cadranul pe care îl instalează AAPS](#wearos-aaps-v4-watchface).

| Cadran                                                                    | Carbohidrați pentru mai târziu                                                                                          | Afișaj mereu activ                                                                                          |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| ![Cadran cu prezentare generală](../images/wearos/overview_watchface.png) | ![Cadran cu prezentare generală cu carbohidrați pentru mai târziu](../images/wearos/overview_watchface_carbs_later.png) | ![Cadran cu prezentare generală pe afișajul mereu activ](../images/wearos/overview_watchface_always_on.png) |

Ce afișează:

- **Cercul glicemiei** din prezentarea generală: valoarea glicemiei, delta, vechimea citirii și tendința. Săgeata modului de funcționare și semnul SMB sunt pe inel, ca pe telefon. Semnul SMB este un triunghi mic. Este plin când ultima rulare a buclei a permis SMB. Este doar un contur când rularea buclei nu a permis SMB, de exemplu cu o țintă temporară ridicată. Nu există niciun triunghi când SMB este dezactivat. Pentru motive, vedeți [triunghiul SMB](#aaps-screens-smb-triangle) de pe ecranul principal al telefonului.
- **IOB** și **COB** sub cerc. Carbohidrații pe care i-ați introdus pentru o oră ulterioară apar în locul numelui **COB**, de exemplu „32 g mai târziu”.
- **Insulina acum**: un rând pentru ce face bucla cu insulina acum. Afișează bazala temporară în % și ultimul SMB. Cât timp bucla nu funcționează (suspendată, deconectată sau dezactivată), afișează timpul rămas. Pentru un mod fără sfârșit afișează numele modului.
- **Două bare laterale** la marginea ecranului. În mod implicit, bara din stânga arată bateria telefonului **AAPS**, iar bara din dreapta arată insulina rămasă în rezervor. Puteți schimba ce arată fiecare bară, de exemplu ca să apară ținta dumneavoastră, vedeți [Bare laterale](#wearos-overview-watchface-side-bars).

O apăsare deschide ecranul corespunzător al aplicației de pe ceas:

| Apăsați pe                     | Deschide                            |
| ------------------------------ | ----------------------------------- |
| Cercul glicemiei               | _Grafic glicemie_                   |
| Săgeata modului de funcționare | _Selectorul modului de funcționare_ |
| IOB                            | _Bolus_                             |
| COB                            | _Asistent_                          |
| Rândul insulina acum           | _Stare buclă_                       |

Acestea sunt apăsările cu **Acțiune la atingerea complicației** lăsată pe **Implicit**, vedeți [Setări legate de complicații](#WearOsSmartwatch-complication-settings). Cât timp **Control Wear** este dezactivat pe telefon, săgeata modului de funcționare, IOB și COB deschid meniul principal.

(wearos-overview-watchface-side-bars)=

**Bare laterale.** Apăsați lung pe cadran, apăsați **Customize** (Personalizare) și alegeți o sursă de date pentru **Left of the circle** (stânga cercului) și **Right of the circle** (dreapta cercului). Numai cele două bare laterale pot fi schimbate. Celelalte părți ale cadranului sunt fixe.

O bară laterală are o pictogramă deasupra barei și o valoare sub ea. Aceste surse de date se potrivesc pentru o bară laterală:

- **Baterie dispozitiv/telefon** și **Rezervor** din **AAPS**. Acestea sunt cele implicite.
- **Țintă** din **AAPS**: ținta dumneavoastră sau ținta temporară și timpul rămas al acesteia.
- Surse de date ale ceasului și ale altor aplicații, de exemplu bateria ceasului, pașii sau pulsul.

Bara este umplută când sursa de date trimite o valoare cu un interval sau un obiectiv, de exemplu pașii către obiectivul dumneavoastră zilnic. O sursă de date care trimite doar un text își arată pictograma și valoarea, fără bară. O apăsare pe o bară laterală deschide ecranul sursei ei de date. Pentru sursele de date din **AAPS**, vedeți [Complicații](#Watchfaces-complications).

**Ținta într-o bară laterală.** Alegeți **Țintă** ca să vedeți ținta dumneavoastră pe cadran.

| Nicio țintă temporară                                                                                                  | Rulează o țintă temporară                                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| ![Cadran cu prezentare generală cu ținta în bara laterală din dreapta](../images/wearos/overview_watchface_target.png) | ![Cadran cu prezentare generală cu o țintă temporară în bara laterală din dreapta](../images/wearos/overview_watchface_temp_target.png) |

- **Nicio țintă temporară:** pictograma țintei este deasupra barei, iar ținta dumneavoastră este sub ea. Bara este goală.
- **Rulează o țintă temporară:** timpul rămas este deasupra barei, în locul pictogramei. Ținta temporară este sub bară. Bara arată cât timp a mai rămas: este plină la început și goală la sfârșit.
- **O țintă temporară fără sfârșit**, de exemplu dintr-un [scenariu](#scenes) fără durată: bara este plină și nu apare niciun timp.

În a doua imagine triunghiul SMB este doar un contur. Ținta temporară este ridicată, iar **Activați SMB cu ținte temporare ridicate** este dezactivat, așa că bucla nu administrează niciun SMB.

O apăsare pe această bară laterală deschide [selectorul Țintă temporară](#WearOsSmartwatch-temp-target-picker). Cât timp **Control Wear** este dezactivat pe telefon, deschide meniul principal.

**Afișaj mereu activ.** Afișajul mereu activ arată ora și același cerc al glicemiei, mai estompat, cu citirea în alb. Două comutatoare din editorul de cadran arată sau ascund celelalte părți: **Always-on: IOB and COB** (mereu activ: IOB și COB) și **Always-on: insulin now** (mereu activ: insulina acum). Ambele sunt activate în mod implicit. Barele laterale nu sunt afișate pe afișajul mereu activ. Vechimea citirii crește de la sine, și cât timp ceasul este în repaus.

**Date vechi.** O citire mai veche de 12 minute este tăiată cu o linie. Când ceasul nu a primit date de la telefon timp de 12 minute, săgeata modului de funcționare și semnul SMB dispar. Rândul insulina acum este atunci gol, iar IOB și COB afișează „--”.

### Wear OS 3

Instalați apk-ul **AAPS Wear** folosind [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV), Easy Fire Tools (descris mai jos) sau ADB.  
Nicio limitare în funcționarea **AAPS Wear**.

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 și Wear OS 5

Exemplu: Galaxy Watch 4, 5, 6, 7 și Ultra sau Pixel Watch care **nu** au fost încă actualizate la Wear OS 6. Verificați versiunea la **Setări** > **Despre ceas** > **Software**.

Instalați apk-ul **AAPS Wear** folosind [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) (pentru Wear OS 5, urmați [acest videoclip](https://www.youtube.com/watch?v=yef_qGvcCnk)). Toate funcțiile **AAPS Wear** funcționează, dar cadranele **AAPS** clasice sunt limitate, așa cum este descris în tabelul de mai sus: cu viteză limitată pe Wear OS 4, adesea defectuoase pe Wear OS 5.

```{admonition} Wear OS 5
:class: warning
Pe Wear OS 5, cadranul AAPS trebuie ales cu Wear Installer 2 imediat după instalarea aplicației Wear: la finalul instalării, installer-ul oferă cadranul **AAPS (Personalizat)**. Dacă treceți din greșeală la alt cadran, repetați instalarea. Este posibil ca setările cadranului (Întunecat, Separator etc.) să nu poată fi modificate.

Dacă cadranul clasic funcționează în prezent pentru dumneavoastră, **dezactivați actualizările automate ale ceasului**: următoarea actualizare de firmware îl va strica probabil. Dacă actualizați totuși la Wear OS 6, citiți secțiunea de mai sus: **AAPS** va instala atunci propriul cadran în noul format.
```

Dacă cadranul este prea nesigur, luați în considerare [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) cu o complicație. Necesită modulul [Aplicații tip companion externe](#external-companion-apps) activat în **AAPS**.

### Wear OS 6 și mai nou

Exemplu: Galaxy Watch 4 și mai noi cu One UI 8 Watch, Pixel Watch după actualizarea din 2025. Majoritatea ceasurilor Galaxy și Pixel au primit această actualizare.

Instalați apk-ul **AAPS Wear** folosind [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV). Cadranele clasice nu sunt disponibile; **AAPS** instalează automat cadranul selectat pe telefon, consultați [cadranul pe care îl instalează AAPS](#wearos-aaps-v4-watchface). Nicio limitare în funcționarea **AAPS Wear**.

## Cum se configurează un ceas inteligent Samsung Galaxy Watch 4 cu **AAPS**

Această secțiune presupune că sunteți complet nou în domeniul ceasurilor inteligente și vă oferă o orientare de bază despre un ceas popular, **Galaxy Watch 4**, urmată de un ghid pas cu pas pentru configurarea **AAPS** pe ceas.

_Acest ghid a fost scris pentru un Galaxy Watch cu Wear OS 3._ Pe Wear OS 4 și mai nou, ceasul cere un **cod de asociere** când un telefon sau un computer se conectează prin ADB. Wear Installer 2 și procedura cu terminalul de [mai jos](#BuildingAapsWearOs-WearOS5-TShoot) o acceptă pe ambele.

Iată ghiduri de configurare de bază pentru [Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU) și [Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)

## Familiarizarea de bază cu ceasul inteligent

După configurarea de bază a ceasului conform videoclipului de mai sus, deschideți Play Store pe telefon și descărcați următoarele aplicații: „Galaxy Wearable”, „Samsung” și fie „Easy Fire tools”, fie „Wear Installer 2”.

Există multe videoclipuri YouTube ale unor terți care vă ajută să vă familiarizați cu noul ceas inteligent, de exemplu:

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

Aplicația „Galaxy Wearable” are și ea o secțiune cu manualul de utilizare. Deschideți Galaxy Wearable pe telefon, căutați ceasul și încercați să asociați ceasul cu telefonul. În funcție de versiune, vi se poate cere să instalați încă o aplicație, „galaxy watch 4 plugin”, din Play Store (descărcarea durează ceva timp). Instalați aceasta pe telefon, apoi încercați din nou să asociați ceasul și telefonul în aplicația Wearable. Parcurgeți o serie de meniuri și bifați diverse preferințe.

## Configurarea unui cont Samsung

Trebuie să vă asigurați că adresa de e-mail pe care o folosiți pentru contul Samsung are o dată de naștere din care reiese că utilizatorul are 13 ani sau mai mult, altfel permisiunile Samsung sunt foarte greu de aprobat. Dacă ați dat copilului dumneavoastră sub 13 ani un cont Gmail și folosiți acea adresă de e-mail, nu o puteți schimba pur și simplu într-un cont de adult. O soluție este să modificați data nașterii curente, astfel încât vârsta curentă să fie de 12 ani și 364 de zile. A doua zi, contul va fi convertit într-un cont de adult și puteți continua configurarea contului Samsung.

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## Transferul aplicației **AAPS** Wear pe telefonul dumneavoastră **AAPS**

Încărcarea fișierului Wear.apk din Android Studio pe telefon se poate face în unul dintre următoarele moduri:

a)  folosind un cablu USB pentru a pune fișierul apk **AAPS** Wear pe telefon, apoi „side-load” (instalare directă) pe ceas. Transferați Wear.apk pe telefon prin USB, în dosarul de descărcări; sau

b)  copiați și lipiți Wear.apk din Android Studio în Google Drive.


Pentru a instala direct (side-load) AAPS pe ceas puteți folosi: 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge (ADB) Aici recomandăm Wear Installer 2, deoarece instrucțiunile și procesul din videoclip sunt foarte clare și bine explicate. Dacă Wear Installer 2 nu funcționează pentru dumneavoastră, încercați Easy Fire Tools sau ADB, ambele descrise mai jos.

### Folosirea Wear Installer 2 pentru a instala direct (side-load) **AAPS** Wear de pe telefon pe ceas

 ![Pictograma aplicației Wear Installer 2](../images/wearos/wear_installer2_icon.png)

Wear Installer 2, dezvoltat de [Malcolm Bryant](https://www.youtube.com/@Freepoc), poate fi descărcat din Google Play pe telefon și poate fi folosit pentru a instala direct (side-load) aplicația AAPS Wear pe ceas. Aplicația include un [videoclip](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) util despre cum se face „side-load”.

```{tip}
Pentru ceasurile cu Wear OS 5, urmați [acest videoclip](https://www.youtube.com/watch?v=yef_qGvcCnk).
Consultați sfaturile de depanare [mai jos](#BuildingAapsWearOs-WearOS5-TShoot).
```

Acesta oferă toate detaliile necesare (cel mai bine este să deschideți videoclipul pe un alt dispozitiv, ca să îl puteți urmări în timp ce configurați telefonul).

Așa cum se menționează în videoclip, după ce ați terminat, dezactivați depanarea ADB pe ceas, pentru a evita descărcarea bateriei ceasului inteligent.

Alternativ, dar nu pentru Wear OS 5, puteți:

### Folosiți Easy Fire tools pentru a instala direct (side-load) **AAPS** Wear pe ceas

1)   Descărcați _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ din Play Store pe telefon

![imagine](../images/wearos/easyfire01.png)

2)  Activați modul dezvoltator pe ceas (după ce a fost configurat și conectat la telefon):

Mergeți la **Setări** > **Sistem** > **Despre** > **Versiuni** (denumirile meniurilor diferă între mărcile de ceasuri — la unele ceasuri este **Despre ceas** > **Informații software** > **Versiune software**).

![imagine](../images/wearos/easyfire02.png)

Apăsați rapid de mai multe ori pe **Număr build** (sau **Versiune software**) până când un mesaj vă spune că sunteți acum dezvoltator.

![imagine](../images/wearos/easyfire03.png)

Reveniți la **Setări** > **Sistem**: este afișat acum un nou meniu **Opțiuni dezvoltator**.

În **Opțiuni dezvoltator**, activați **Depanare ADB** și **Depanare wireless** și confirmați mesajele. Depanarea wireless afișează apoi **adresa IP și portul** ceasului, ceva de genul: **192.168.1.214** : 5555. Aveți nevoie doar de adresa IP (aici **192.168.1.214**), nu și de numărul portului de după două puncte. Rețineți că adresa IP se poate schimba, de exemplu de fiecare dată când treceți la un telefon nou pentru AAPS.

![imagine](../images/wearos/easyfire04.png)

PASUL 3)     Introduceți adresa IP, _de ex._ **192.168.1.214**, în Easy Fire tools pe telefon (intrați în meniul hamburger din stânga, la setări, și introduceți adresa IP).

![imagine](../images/wearos/easyfire05.png)

Apoi apăsați pictograma cu priza din dreapta sus. Va deveni verde când este conectat.

![imagine](../images/wearos/easyfire06.png)


PASUL 4) Urmați instrucțiunile [de aici](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true) pentru a instala direct (side-load), adică a transfera, aaps-wear.apk pe ceasul inteligent folosind Easy Fire tools


![imagine](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### Folosirea terminalului
Conectați ceasul inteligent și computerul la aceeași rețea Wi-Fi.

- Pentru a instala ADB, descărcați-l de la: https://developer.android.com/tools/releases/platform-tools
- Deschideți un terminal.
- Pentru Windows, creați un dosar nou numit `adb` pe discul dumneavoastră `C:`. Deschideți fișierul `platform-tools-latest-windows.zip` pe care l-ați descărcat mai sus. Copiați toate fișierele din `platform-tools` în `C:\adb` și deschideți acest dosar cu un prompt de comandă (clic dreapta și Open in Terminal). Tastați comanda de mai jos pentru a seta calea către dosarul în care se află ADB: `setx PATH "%PATH%;C:\adb"`
- Pe Mac, în loc să instalați manual, puteți folosi homebrew: `brew install android-platform-tools`

Pe ceas:
- Mergeți la Setări → Despre ceas → **Informații software**
- Apăsați de 7 ori pe Versiune software până când vedeți că modul dezvoltator este activat.
- Mergeți la Setări → Opțiuni dezvoltator. Activați **Depanare ADB**
- Mergeți la Setări → Opțiuni dezvoltator → Depanare wireless → **Asociere dispozitiv nou**

Veți vedea apărând un cod de asociere Wi-Fi, o adresă IP și un port:

![Ecranul ceasului cu codul de asociere Wi-Fi, adresa IP și portul](../images/wearos/watch_wifi_pairing_code.png)

- În terminal: `adb pair ipaddress:port` De ex. `adb pair 10.10.1.125:36299`
- Vi se va cere codul de asociere. Introduceți-l.
- Veți vedea un răspuns:<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- În terminal tastați: <br>`adb devices`.<br> Ar trebui să vedeți ceva de genul:<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- Acum mergeți în dosarul de pe computer unde se află apk-ul Wear și tastați<br> `adb install wear-full.apk` <br>înlocuind wear-full.apk cu numele fișierului apk.
- Veți vedea:<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### Recomandări generale de depanare pentru Wear OS 5

- Nu folosiți Wi-Fi Tethering. Aceasta nu va funcționa.
- Nu trebuie să activați depanarea adb pe telefon (doar pe ceas). Dezactivați depanarea adb pe telefon.
- Asigurați-vă că vă conectați la rețeaua locală, în care telefonul și ceasul se pot vedea reciproc (nu folosiți rețeaua Wi-Fi pentru oaspeți).
- Asigurați-vă că atât ceasul, cât și telefonul sunt în aceeași rețea și pe același dispozitiv Wi-Fi. În special repetoarele Wi-Fi sau punctele de acces pot crea probleme.
- Asigurați-vă că vă aflați lângă routerul principal, apoi reporniți atât telefonul, cât și ceasul.

**Asociere:**

- Ceas: Depanare wireless: notați adresa IP.
- Wear Installer: introduceți IP-ul în aplicația Wear Installer.
- Selectați Asociere dispozitiv nou, notați codul de asociere și numărul portului afișate.
- Wear Installer: introduceți codul de asociere + spațiu + numărul portului.
- Wear Installer ar trebui să raporteze că asocierea a reușit. Dacă nu o face, ieșiți din Wear Installer, apoi încercați din nou.

După asociere, ar trebui să puteți instala apk-ul AAPS Wear:

- Ieșiți/închideți, apoi reporniți Wear Installer.
- La depanarea wireless, notați adresa IP și numărul portului și asigurați-vă că verificați/introduceți adresa IP și numărul portului în Wear Installer.
- Notă: numărul portului este diferit de cel folosit pentru asociere!

## Configurarea conexiunii dintre ceas și telefon din **AAPS**

Ultimul pas este configurarea **AAPS** pe telefon pentru a interacționa cu **Wear.apk** de pe ceas. Pentru aceasta, activați modulul Ceas:

* Mergeți în aplicația **AAPS** de pe telefon

* Deschideți **meniul** (☰) din colțul din stânga sus și mergeți la **Configurație** > **Comunicare**

* Bifați caseta **Ceas**

![Configurație > Comunicare cu Ceas activată](../images/v4/Configuration/configuration_communication_wear.png)

Pentru a face bolus sau alte acțiuni de pe ceas, activați și **Control Wear** în [Setări > Ceas](#preferences-wear).

Pentru a trece la alt cadran **AAPS**, apăsați lung pe cadranul de pe ecranul principal al ceasului și apăsați **Customize** (Personalizare). Apoi glisați spre dreapta până ajungeți la toate cadranele **AAPS**.

Dacă Wear.apk **AAPS** a fost instalat direct cu succes pe ceasul inteligent, va arăta astfel:


![Modulul Ceas cu Galaxy Watch conectat și aplicația AAPS de pe ceas](../images/wearos/wear_apk_installed.png)


Pentru anumite ceasuri inteligente, cum ar fi Samsung Galaxy, opțiunea „Remote Connection” (Conexiune la distanță) din Advanced Features (Funcții avansate) ale Samsung Galaxy trebuie să fie **activată** pentru a folosi **Wear.apk** și **AAPS** la distanță prin Wi-Fi.

![Galaxy Wearable, Funcții avansate, Conexiune la distanță activată](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### Depanarea comunicării dintre ceasul **AAPS** și telefonul **AAPS**

1.  Dacă Easy Fire tools nu se conectează sau primiți mesajul „authorisation failed” > verificați dacă adresa IP a fost introdusă corect.
2.  Verificați că ceasul inteligent este conectat la internet (și nu doar conectat la telefon prin Bluetooth).
3.  Verificați că telefonul **AAPS** și ceasul inteligent sunt asociate sau legate în aplicația Samsung.
4.  Ar putea ajuta și o repornire completă a telefonului și a ceasului inteligent (adică oprirea și pornirea telefonului)
5.  Presupunând că ați reușit să descărcați Wear.apk pe telefon, dar nu primiți date de glicemie, _verificați_ că ați instalat direct pe ceas apk-ul **AAPS** Wear corect: aplicația de ceas a unei construiri în browser este fișierul `aaps-wear-….apk`, consultați [Construirea aplicației Wear](../WearOS/BuildingAapsWearOS.md). Dacă fișierul pe care l-ați instalat este oricare dintre următoarele: a) un apk **AAPSClient** Wear (în timp ce telefonul rulează **AAPS**); b) un fișier `.aab`; sau c) un fișier cu cuvântul „debug” în nume, nu ați ales apk-ul Wear OS corect în timpul construirii.
6.  Verificați că routerul dumneavoastră nu izolează dispozitivele unele de altele.

Mai multe sfaturi de depanare găsiți [aici](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)

(WearOS_changing-to-AAPS-watchface)=

## Trecerea la un cadran AAPS pe ceasul dumneavoastră WearOS

În versiunea standard a APK-ului AAPS pentru Wear OS sunt disponibile mai multe cadrane. După ce ați instalat APK-ul AAPS Wear pe ceas, ele vor fi disponibile. Iată pașii pentru a alege unul:

1. Pe ceas (presupunând WearOS), apăsați lung pe cadranul curent pentru a deschide ecranul de selectare a cadranelor, derulați complet spre dreapta până vedeți butonul „Add Watch Face” (Adăugare cadran) și apăsați-l

![Selectorul de cadrane cu butonul Add watch face](../images/wearos/watchface_add.png)

2. Derulați prin listă până găsiți „AAPS (Personalizat)” (în funcție de ceas, cadranele aplicațiilor instalate sunt listate într-o secțiune „Downloaded” sau grupate pe aplicații) și apăsați mijlocul imaginii pentru a-l adăuga în lista scurtă de cadrane curente. Nu vă îngrijorați de aspectul curent al cadranului „AAPS (Personalizat)”; vom alege aspectul preferat la pasul următor.

![Lista cadranelor AAPS, cu AAPS (Personalizat)](../images/wearos/watchface_list_aaps.png)

3. Acum deschideți AAPS pe telefon și deschideți modulul Ceas: **Configurație** > **Comunicare** > **Ceas** > **Deschideți modulul** (bifați mai întâi **Ceas** dacă nu este activat).

![Modulul Ceas cu cardul Cadran personalizat](../images/wearos/wear_plugin_custom_watchface.png)

4. Apăsați butonul „Încărcați cadranul” și alegeți cadranul care vă place

![Lista Selectați un cadran personalizat](../images/wearos/select_custom_watchface.png)

5. Verificați ceasul: cadranul „AAPS (Personalizat)” ar trebui să afișeze acum aspectul pe care l-ați ales. Dați-i câteva secunde să se actualizeze. Ecranul **Ceas** de pe telefon afișează acum numele cadranului încărcat și o previzualizare a acestuia. **Info cadran** listează detaliile sale și câmpurile pe care le conține, iar **Mai multe cadrane de ceas** deschide [site-ul de schimb](../ExchangeSiteCustomWatchfaces/index.md) de unde puteți descărca alte cadrane personalizate. Acum puteți personaliza complicațiile etc. apăsând lung pe cadran și apoi apăsând butonul „Customize” (Personalizare) de pe imaginea cadranului.

```{admonition} Complications on a custom watchface
:class: note
Cadranele personalizate create cu versiunea 3.0 sau mai nouă a formatului de cadran personalizat pot conține până la cinci poziții de complicații, cu poziția și dimensiunea definite de cadran (**Aranjament complicații**). Pe ceas, apăsați lung pe cadran, apăsați **Customize** (Personalizare) și apăsați de la **Complicație 1** până la **Complicație 5** pentru a alege sursa de date afișată în fiecare poziție. Aceleași rânduri sunt listate în aplicația AAPS de pe ceas, la **Setări** > **AAPS (Personalizat)**; apăsarea unuia de acolo deschide același selector. **Prioritate tip complicație** decide dacă o poziție preferă o valoare sau un indicator, un text sau o pictogramă, atunci când sursa de date oferă mai multe. O prioritate modificată se aplică abia data viitoare când alegeți o sursă de date pentru acea poziție.

Aceste poziții funcționează doar pe ceasuri cu **Wear OS 5 sau mai vechi**, unde cadranul personalizat rulează ca un cadran real. Pe **Wear OS 6 și mai nou**, cadranul personalizat este afișat ca imagine, fără pozițiile sale de complicații, iar pașii 1 și 2 de mai sus nu sunt necesari: asigurați-vă că **Cadran personalizat** este selectat la **Cadran instalat pe ceas** în modulul **Ceas** de pe telefon (consultați [cadranul pe care îl instalează AAPS](#wearos-aaps-v4-watchface)).
```

## Fețe de ceas AAPSv2 - Legendă

![Legenda cadranului AAPSv2](../images/wearos/Watchface_Legend.png)

A - timp de la ultima activare a buclei

B - Citire CGM

C - minute de la ultima citire CGM

D - schimbarea față de ultima citire CGM (în mmol sau mg/dL)

E - variația medie a citirilor CGM din ultimele 15 minute

F - bateria telefonului

G - rata bazală (indicată în U/h în timpul ratei standard și în % în timpul RBT)

H - BGI (impactul asupra glicemiei) -> cât de mult „ar trebui” să crească sau să scadă glicemia doar pe baza activității insulinei.

I - carbohidrați (carbohidrați la bord | carbohidrați extinși din viitor)

J - insulină la bord (de la bolus | de la bazală)
