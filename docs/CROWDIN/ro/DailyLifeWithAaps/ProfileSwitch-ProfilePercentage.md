# Schimbarea de profil și procentajul profilului

Această secțiune explică ce sunt o **schimbare de profil** și un **procentaj al profilului**. Aflați cum se creează un **Profil** în [Profilul dumneavoastră AAPS](#your-aaps-profile-create-and-edit-profiles).

Când începeți utilizarea **AAPS**, va trebui să creați un **Profil**, să înțelegeți cum se face o **schimbare de profil** și să aflați ce impact are un **procentaj al profilului** în **AAPS**. Funcțiile unei **schimbări de profil** sau ale unui **procentaj al profilului** pot fi deosebit de utile pentru:

- Ciclul menstrual: în **Automatizări** se poate configura o ajustare procentuală în cadrul unui **Profil**, pentru ca **AAPS** să poată ține seama de diferitele etape ale ciclului hormonal și de rezistența la insulină prevăzută.

- Activitatea fizică: în **Automatizări** se poate configura o ajustare procentuală în cadrul unui **Profil** pentru activitatea fizică, pentru a reduce aportul bazal.

- Lucrătorii în schimburi de noapte sau cu program variabil: pentru ei se poate configura un decalaj orar în **Profil**, modificând numărul de ore din **Profil** în funcție de cât mai târziu sau mai devreme se va culca sau se va trezi utilizatorul.

De ce să folosiți **Procentajul profilului** în loc de o ajustare a bazalei temporare? Pentru a fi mai eficient, **procentajul profilului** aplică o scădere sau o creștere proporțională pentru: bazală, ISF și I:C. Astfel, **AAPS** calculează o abordare echilibrată atunci când administrează insulina utilizatorului. Se poate obține un beneficiu mic în **Profilul** unui utilizator din **AAPS** printr-o reducere a bazalei, dacă algoritmul continuă să aplice aceleași rapoarte pentru ISF și I:C.

(ProfileSwitch-change-percentage)=

## Schimbarea procentajului profilului de pe ecranul principal

Aveți nevoie de cel puțin un **Profil** salvat. Un **procentaj al profilului** se aplică întotdeauna printr-o **schimbare de profil**: activați din nou un **Profil**, de data aceasta cu un procentaj.

```{admonition} Veniți din AAPS 3? :class: note O apăsare lungă pe numele profilului nu mai deschide dialogul de schimbare de profil. **Apăsați** numele profilului, apoi apăsați butonul rotund **▶** din dreapta jos: se deschid aceleași setări (procentaj, durată, țintă temporară Exercițiu fizic).

    <br />1. Pe ecranul principal, **apăsați numele profilului** (lângă pictograma stea). [Ecranul Profil](#ProfileSwitch-manage-v4) se deschide pe cardul **Profilului** curent, marcat **ACTIV**.
    
       ![Apăsați numele profilului de pe ecranul principal pentru a deschide ecranul Profil](../images/v4/Profiles/ProfileSwitch2.png)
    
    2. Pentru a păstra același **Profil**, lăsați selectat cardul **ACTIV**. Pentru a schimba **Profilul** în același timp, glisați spre alt card.
    3. Apăsați butonul rotund **▶** (**Activați**) din dreapta jos. Se deschide ecranul **Activați**.
    4. Setați **Procentajul** cu **−** / **+** (pași de 5 %) sau tastați-l (de la 30 la 250 %). Câmpul pornește întotdeauna de la **100 %**: nu afișează procentajul care rulează în prezent. De exemplu, introduceți **80** pentru cu 20 % mai puțină insulină sau **120** pentru cu 20 % mai multă.
    5. Setați **Durata** în minute:
       * **0** păstrează noul procentaj până când faceți o altă **schimbare de profil**;
       * orice altă valoare încheie schimbarea după acel timp, iar **AAPS** revine la **Profilul** care rula înainte.
    
       ![Ecranul Activați setat la 80 % pentru 60 de minute](../images/v4/Profiles/profile_activate_percentage.png)
    
    6. Apăsați **▶ Activați** în partea de jos a ecranului. Verificați rezumatul din dialogul **Schimbare de profil** și apăsați **OK**.
    
       ![Dialogul de confirmare: profil, procentaj și durată](../images/v4/Profiles/profile_activate_confirm.png)
    
    Înapoi pe ecranul principal, numele profilului afișează procentajul și timpul rămas, de exemplu *Normal (80%) (59')*, și devine galben cât timp rulează o schimbare cu durată. O stea marchează schimbarea pe graficul glicemiei. Vezi [ecranul principal](#aaps-screens-profile--target).
    
    ![Ecranul principal în timp ce rulează o schimbare de profil de 80 %](../images/v4/Profiles/profile_switch_running.png)
    
    Pentru a **reveni la 100 %** înainte de final, repetați pașii și lăsați **Procentaj** la 100 și **Durată** la 0.
    
    ```{admonition} Procentaje cu o singură apăsare
    :class: tip
    Dacă folosiți des același procentaj (sport, boală), adăugați o [comandă rapidă pentru profil](#profile-shortcuts) în bara QuickLaunch sau creați un [scenariu](Scenes.md). Ambele aplică un profil cu procentaj și durată presetate dintr-o singură apăsare.
    

(ProfileSwitch-manage-v4)=

## Gestionarea și activarea profilurilor (Gestionați → Profil)

În **AAPS** v4, profilurile se gestionează și se activează din ecranul **Gestionați** (navigarea de jos) → **Profil** (*„Gestionați și activați profilurile”*).

Ecranul Profil afișează profilurile dumneavoastră ca un **carusel de carduri care se glisează**. Cardul profilului curent este marcat **ACTIV** și afișează bazala zilnică totală (de exemplu *∑ 30,15 U*). Sub cardul selectat vedeți detaliile profilului respectiv: tipul de **insulină** și programele pentru **IC**, **ISF**, **bazală** și **țintă**, cu grafice.

Când rulează o schimbare temporară de profil, cardul **ACTIV** arată procentajul și decalajul orar, cu timpul rămas, de exemplu *110% +2 h · 2 h 40 min*, deasupra unei bare de progres. Ambele sunt reîmprospătate la fiecare 30 de secunde. Detaliile de mai jos au atunci două coloane: valorile profilului în albastru și valorile utilizate, cu procentul, în roșu.

![Ecranul Profil: caruselul de profiluri, detaliile și bara de acțiuni](../images/v4/Profiles/profile_manage.png)

Butoanele din partea de jos acționează asupra profilului **selectat**: **➕ Adăugați**, **✏️ Editați**, **⧉ Clonați** și **Ștergeți**, precum și butonul rotund **▶ Activați** din dreapta. Pentru modul de completare a celor patru programe din editor (IC / ISF / BAS / ȚINTĂ), vezi [Crearea și editarea profilurilor](#your-aaps-profile-create-and-edit-profiles).

**⧉ Clonați** folosește pictograma cu două pătrate, des folosită pentru *copiere*, dar nu există nimic de lipit: duplicatul se face dintr-un singur pas. Confirmați *Clonați profilul "Normal"?* și un profil nou numit *Normal copie* (sau *Normal copie 2* dacă acest nume este deja folosit) este adăugat la sfârșitul caruselului și selectat, gata pentru **✏️ Editați** (unde îl puteți și redenumi). Aceasta nu este același lucru cu clonarea unei **schimbări de profil** din trecut din Istoricul tratamentelor, care creează un profil nou *cu procentajul și decalajul orar aplicate*. Vezi [Păstrați o schimbare de profil pentru utilizare ulterioară](#ProfileSwitch-keep-for-later).

(ProfileSwitch-read-only-mode)= **Doar butonul ▶ Activați?** Setările dumneavoastră sunt protejate, deci ecranul se deschide doar pentru citire. Apăsați **✏️ creionul** din bara de sus și introduceți parola pentru setări. Consultați [Protecția setărilor blochează acum și ecranele de gestionare](#v4changes-read-only-management).

### Reordonarea profilurilor

Dacă aveți mai multe profiluri, puteți alege ordinea lor în carusel: apăsați pictograma **Reordonați** (⇅, două săgeți îndreptate în sus și în jos) din bara de sus. Indicatorul de pagină este înlocuit de **butoane de mutare ◀ / ▶** cu o afișare *poziție / total*: mutați cardul din centru mai devreme sau mai târziu, apoi confirmați cu **✓** (sau renunțați cu **✕**). Noua ordine este salvată o singură dată, când confirmați.

![Modul de reordonare: butoanele de mutare și afișarea poziției](../images/v4/Profiles/profile_reorder.png)

### Activarea unui profil

Selectați un profil și apăsați **▶ Activați**. Ecranul **Activați** vă permite să stabiliți cum se aplică **schimbarea de profil**:

![Ecranul Activați: procentaj, durată, decalaj orar, timp](../images/v4/Profiles/profile_activate.png)

- **Procentaj** (30–250 %, pornește de fiecare dată de la 100 %): scalează întregul profil. 100 % îl folosește ca atare; de exemplu, 70 % reduce cu 30 % bazala și doza de insulină calculată (atât bolusurile de masă, cât și corecțiile). Nu modifică țintele glicemiei și nici absorbția carbohidraților. Vezi [Procentajul profilului](#ProfileSwitch-profile-percentage) pentru efectul complet.
- **Durată** (0–10080 de minute, adică până la 7 zile): cât timp durează schimbarea. **0 = nelimitat** (până când faceți o nouă schimbare); o valoare diferită de zero revine la profilul anterior când se încheie.
- **Țintă temporară / Exercițiu fizic**: apare doar când setați o **Durată** și un **Procentaj** sub 100 %. Activați-o pentru a porni și o [țintă temporară Exercițiu fizic](#TempTargets-activity-temp-target) pe aceeași durată, ca înainte de efort fizic.
- **Decalaj**: afișează *0h*; apăsați **Schimbați** pentru a muta programul înainte sau înapoi cu până la 23 de ore (util pentru munca în schimburi sau pentru călătorii). Vezi [Decalajul orar](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile).
- **Reutilizare**: apare când schimbarea curentă are un procentaj diferit de 100 % sau un decalaj orar, de exemplu **Reutilizare 80% 0h**. Apăsați-o pentru a completa același procentaj și același decalaj orar, de exemplu pentru a prelungi o schimbare care urmează să se încheie.
    
    ![Butonul Reutilizare în timp ce rulează o schimbare de 80 %](../images/v4/Profiles/profile_activate_reuse.png)

- **Timp**: implicit *Acum*. Puteți alege altă oră, până la 24 de ore înainte sau după momentul actual. O schimbare setată în viitor începe la acea oră; o țintă temporară Exercițiu fizic setată odată cu ea începe tot atunci.
    
    ![Alegerea orei unei schimbări de profil](../images/v4/Profiles/profile_activate_time_picker.png)

- **Note**: afișate doar dacă [Afișați notele în dialoguri](#Preferences-show-notes-field-in-treatments-dialogs) este activată.

Dacă ratele bazale la procentajul ales nu sunt compatibile cu pompa dumneavoastră, apare un avertisment în partea de sus, iar **▶ Activați** rămâne dezactivat: alegeți alt procentaj.

Apăsați **▶ Activați**, apoi **OK** în dialogul de confirmare. Profilul curent poartă apoi insigna **ACTIV** pe cardul său.

```{admonition} Pompa dumneavoastră poate rotunji ratele bazale :class: note Fiecare pompă poate administra rate bazale doar în pașii ei proprii (de exemplu 0,05 U/h), deci rotunjește ratele **Profilului** dumneavoastră. **AAPS** folosește apoi bazala pe care o administrează efectiv pompa, deci IOB și TDD rămân corecte. Dacă pompa administrează pe zi puțin mai multă sau mai puțină insulină decât **Profilul** dumneavoastră, notificarea *„Profilul bazal din pompă a fost actualizat”* vă spune cu cât, de exemplu *„administrează 10,00 U pe zi în loc de 10,12 U”*.

Dacă pompa raportează o bazală mult diferită de **Profilul** dumneavoastră, **AAPS** păstrează bazala din **Profil** și vă cere să verificați ratele bazale din pompă.

    <br />```{admonition} Procentajul și decalajul orar fac un singur profil să fie de mare folos
    :class: note
    În loc să creați multe profiluri asemănătoare, păstrați un singur profil de bază și aplicați-l cu alt **procentaj** sau alt **decalaj orar** pentru situațiile recurente (boală, exercițiu fizic, călătorii). Exact asta automatizează [scenariile](Scenes.md).
    

O schimbare de profil nu se limitează la acest ecran. Aceeași schimbare poate fi declanșată și de pe un **ceas Wear OS**, de pe un **client** asociat (vezi [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md)), dintr-un **[scenariu](Scenes.md)** sau printr-o regulă de **Automatizare**.

Cât timp rulează un [scenariu](Scenes.md), profilul aparține scenariului: o schimbare de profil este refuzată până când scenariul se încheie. Pentru a schimba procentajul, schimbați-l în scenariu — vedeți [Schimbarea scenariului care rulează](#scenes-change-running).

(ProfileSwitch-profile-percentage)=

## Profile Percentage

Este important ca utilizatorul să înțeleagă caracteristicile esențiale ale unui **procentaj al profilului**. Prin aplicarea unei creșteri sau scăderi procentuale la o **schimbare de profil**, parametrii setărilor utilizatorului din **Profil** vor fi măriți sau micșorați cu același procent.

De exemplu: o **schimbare de profil** la 130% (adică utilizatorul este cu 30% mai rezistent la insulină) îi va indica lui **AAPS** să

- **mărească** rata bazală cu 30%; 
- **micșoreze** **ISF**: prin împărțire la 1,3;
- **micșoreze** **I:C** prin împărțire la 1,3.

Rețineți că micșorarea valorii **ISF** sau **I:C** înseamnă un raport mai puternic și mai multă insulină administrată. Utilizatorii noi ai **AAPS** pot trece cu ușurință cu vederea acest fapt.

Odată selectat, **AAPS** reajustează rata bazală implicită, iar **AAPS** (în buclă deschisă sau închisă) va continua să funcționeze peste **Profilul** cu procentajul selectat.

Efectul unui procentaj al **Profilului** este rezumat în tabelul de mai jos:

| Schimbare de profil  
Procentaj |    Efect     |     I:C  
g/U     | Exemplu  
15 g |          ISF  
mmol/l/U  
mg/dL/U          | U pentru scădere  
2 mmol/l  
40 mg/dL |
|:-------------------------------:|:------------:|:-----------------:|:--------------:|:------------------------------------------:|:--------------------------------------:|
|               90%               |   Mai slab   | 5/0,9  
=**5,55** |     2,7 U      | 2,2/0,9  
=**2,4**  
  
40/0,9  
=**44,4** |                 0,8 U                  |
|            **100%**             | **Standard** |       **5**       |    **3 U**     |                **2,2  
40**                |               **0,9** U                |
|              130%               | Mai puternic | 5/1,3  
=**3,85** |     3,9 U      | 2,2/1,3  
=**1,7**  
  
40/1,3  
=**30,8** |                 1,2 U                  |

(ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)=

## Decalajul orar al profilului circadian procentual

Funcția de „decalaj orar” din **Profilul** unui utilizator mută setările **Profilului** pe ceasul zilnic („circadian”) cu numărul dorit de ore introdus. Poate fi util pentru:

- **lucrători în schimburi de noapte sau cu program variabil**: gestionează schimburile de noapte prin modificarea numărului de ore (cu cât mai târziu sau mai devreme) față de ora de culcare sau de trezire setată în **Profil**; 
- **utilizatorii care își schimbă fusul orar în timpul călătoriilor**; sau
- **utilizatorii care sunt copii cu diabet de tip 1**, care au o rutină fixă de culcare și o rezistență la insulină luate în calcul în **Profilul** lor. Dacă, dintr-un motiv oarecare, se prevede o oră de culcare mai târzie pentru copil, persoana care îl îngrijește poate aplica un „decalaj orar” **Profilului** copilului, pentru ca **AAPS** să reacționeze la rezistența la insulină în intervalul de timp dorit, setat de utilizator.

Întrebarea este întotdeauna ce setări ale **Profilului** din ce oră trebuie să le înlocuiască pe cele ale orei curente. Această oră trebuie decalată cu x ore. De aceea, fiți atenți la sensuri, așa cum sunt descrise în exemplul următor:

- Ora curentă: 12:00
- **Pozitiv** decalare timp 
    - 2:00 **+10 h** -> 12:00
    - Setările de la ora 2:00 vor fi utilizate în loc de setările utilizate în mod normal la ora 12:00 datorită decalării pozitive de timp.
- **Negativ** decalare timp 
    - 22:00 **-10 h** -> 12:00
    - Vor fi utilizate setările de la ora 22:00 (10 pm) în loc de setările utilizate în mod normal la ora 12:00, datorită decalării negative a timpului.

![Sensul decalării orare a profilului](../images/v4/Profiles/ProfileSwitch_PlusMinus2.png)

Acest mecanism de a face instantanee ale **profilului** permite un calcul mult mai precis al trecutului și posibilitatea de a urmări modificările **profilului**.

(ProfileSwitch-keep-for-later)=

## Păstrați o schimbare de profil pentru utilizare ulterioară

După ce ați făcut o schimbare de profil cu procentaj și/sau decalaj orar, puteți face o copie a acestui profil temporar într-un profil nou.

Pentru aceasta, deschideți meniul (☰) → **Tratamente** și mergeți la fila **Schimbare de profil**; vezi [Clonarea unei schimbări de profil într-un profil nou](#your-aaps-profile-clone-profile-switch).