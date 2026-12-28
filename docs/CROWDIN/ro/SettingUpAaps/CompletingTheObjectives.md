# Îndeplinirea obiectivelor

**AAPS** are o serie de **Obiective** care trebuie îndeplinite pentru a-l ajuta pe utilizator să treacă de la funcționarea de bază în buclă deschisă la bucla închisă hibridă și la funcționalitatea completă **AAPS**. Îndeplinirea **Obiectivelor** urmărește să vă asigure că:

* ați configurat totul corect în setarea dumneavoastră **AAPS**;
* ați aflat despre funcțiile esențiale ale **AAPS**; și
* înțelegeți de bază ce poate face sistemul dumneavoastră, pentru a căpăta încredere când folosiți **AAPS**.

Când **AAPS** este instalat pentru prima dată, fiecare obiectiv trebuie îndeplinit înainte de a trece la următorul. Funcțiile noi se deblochează treptat, pe măsură ce parcurgeți fiecare **Obiectiv**.

**Obiectivele 1–8** vă ghidează de la configurarea **AAPS** pe telefonul dumneavoastră până la bucla închisă hibridă „de bază”. Este nevoie de aproximativ 6 săptămâni pentru a fi finalizat. Puteți avansa până la **Obiectivul 5** folosind o pompă virtuală (și folosind între timp o altă metodă de administrare a insulinei). **Obiectivele 9 și 10** sunt concepute pentru a testa funcții **AAPS** mai avansate, în scopul unui control mai bun al diabetului, și durează până la 3 luni, posibil mai mult. Detalii suplimentare despre o estimare a duratei pe etape găsiți aici: [Cât timp va dura?](#preparing-how-long-will-it-take)

Pe lângă avansarea prin **Obiective**, dacă este nevoie, puteți și să ștergeți progresul și să [vă întoarceți la un obiectiv anterior](#CompletingTheObjectives-go-back-in-objectives).

## Faceți o copie de rezervă a setărilor

```{admonition} Note
:class: note

Se recomandă exportul setărilor **AAPS** după completarea fiecărui **Obiectiv**!
```

Este recomandat insistent să [exportați setările](../Maintenance/ExportImportSettings.md) după îndeplinirea fiecărui obiectiv, pentru a nu pierde progresul făcut în **AAPS**. Exportul creează un **fișier de setări** (.json), care trebuie salvat ca rezervă în unul sau mai multe locuri sigure (de exemplu Google Drive, hard disk, atașament de e-mail _etc._). Astfel, tot progresul făcut în **AAPS** este păstrat. Dacă pierdeți telefonul sau vă ștergeți din greșeală progresul, fișierul json poate fi reîncărcat în **AAPS** prin importul unui fișier de setări recent. Un **fișier de setări** de rezervă este necesar și dacă aveți nevoie, din orice motiv, de un telefon nou pentru **AAPS** (telefon actualizat/pierdut/defect _etc._).

Fișierul de **setări** păstrează nu doar progresul în **Obiective**, ci și toate setările dumneavoastră **AAPS**, cum ar fi **bolusul maxim** _etc._

**Obiectivele** vor trebui reluate de la început dacă nu aveți o copie de rezervă a setărilor și i se întâmplă ceva telefonului dumneavoastră cu **AAPS**. Parcurgerea **Obiectivelor** durează, iar refacerea lor, de exemplu pentru că v-ați pierdut telefonul, este o situație de evitat.

(objectives-objective1)=
## Obiectivul 1: Configurarea vizualizării și a monitorizării, analizarea bazalelor și a raporturilor

**Obiectivul 1** cere utilizatorului să configureze în **AAPS** setarea tehnică de bază. Nu se poate face niciun progres până când acest pas nu este finalizat.

- Selectați CGM/FGM-ul corect în [Configurație → Sursă glicemie](#Config-Builder-bg-source). Pentru mai multe informații, consultați [Sursă glicemie](../Getting-Started/CompatiblesCgms.md).
- Selectați pompa corectă în [Configurație → Pompă](#Config-Builder-pump), pentru ca pompa dumneavoastră să poată comunica cu **AAPS**. Selectați **pompa virtuală** dacă folosiți un model de pompă fără driver **AAPS** pentru buclă sau dacă vreți să parcurgeți primele **Obiective** folosind alt sistem pentru administrarea insulinei. Pentru mai multe informații, consultați [pompa de insulină](../Getting-Started/CompatiblePumps.md).
- Dacă utilizați Nightscout:
  - Urmați instrucțiunile din pagina [Nightscout](../SettingUpAaps/Nightscout.md) pentru a vă asigura că **Nightscout** poate primi și afișa datele **AAPS**.
  - Rețineți că adresa URL din **NSClientV3** trebuie să fie **_fără_ „/api/v1/”** la sfârșit – vedeți [Setări → NSClientV3](#Preferences-nsclient).
- Dacă utilizați Tidepool:
  - Urmați instrucțiunile din pagina [Tidepool](../SettingUpAaps/Tidepool.md) pentru a vă asigura că **Tidepool** poate primi și afișa datele **AAPS**.

Notă: *Este posibil să trebuiască să așteptați următoarea valoare a glicemiei din senzor înainte ca **AAPS** să o recunoască.*

(objectives-objective2)=
## Obiectivul 2: Învățați cum să controlați AAPS

**Obiectivul 2** cere îndeplinirea mai multor „sarcini”, așa cum se arată în captura de ecran de mai jos. Fiecare sarcină își arată starea (**1**): textul portocaliu „**Încă incomplet**” devine „**Finalizat cu succes. Bravo!**” imediat ce **AAPS** a înregistrat acțiunea. Apăsați **Indiciu** (**2**) sub o sarcină pentru a deschide documentația aferentă, în caz că nu cunoașteți încă acțiunea respectivă.

![Captură de ecran pentru obiectivul 2](../images/objectives/Objective2_V2_5.png)

Sarcinile pentru îndeplinirea **Obiectivului 2** sunt:
- Setați **Profilul** la 90% pentru o durată de 10 minute.
  - _Indiciu_: Apăsați numele profilului pe ecranul principal pentru a deschide ecranul **Profil**, apoi folosiți butonul **Activați** (▶) și setați procentajul și durata. Mai multe informații în [Schimbarea de profil și procentajul profilului](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md).
  - _Notă_: **AAPS** nu acceptă rate bazale sub 0,05 U/h. Dacă **Profilul** dumneavoastră are rate de 0,05 U/h sau mai mici, trebuie să creați un **Profil** temporar cu rate bazale mai mari înainte de a îndeplini această sarcină. După îndeplinirea acestei sarcini, reveniți la **Profilul** dumneavoastră obișnuit.
- Simulați „efectuarea dușului” [deconectând pompa](#AapsScreens-loop-status) în **AAPS** pentru o durată de 1 oră.
  - _Indiciu_: apăsați cercul glicemiei de pe ecranul principal pentru a deschide dialogul Buclă, apoi alegeți o durată sub **Deconectați pompa**.
- Încheiați "efectuarea dușului" prin reconectarea pompei dumneavoastră.
  - _Indiciu_: apăsați pictograma „deconectat” pentru a deschide din nou dialogul buclei și alegeți **Reconectați pompa**.
- Setați o [**țintă temporară**](../DailyLifeWithAaps/TempTargets.md) personalizată cu o durată de 10 minute.
  - _Indiciu_: apăsați intervalul țintă de pe ecranul principal pentru a afișa ecranul țintei temporare.
- Afișați conținutul modulului **Buclă**.
  - _Indiciu_: deschideți **Configurație → Buclă** și apăsați „**Deschideți modulul**”.
- Derulați sau măriți graficul glicemiei pentru a vedea intervale de timp mai mari sau mai mici.


(objectives-objective3)=
## Obiectivul 3: Dovediți-vă cunoștințele

**Obiectivul 3** cere utilizatorului să promoveze un examen cu răspunsuri multiple, conceput pentru a vă testa cunoștințele despre **AAPS**.

Unii utilizatori consideră **Obiectivul 3** cel mai dificil de îndeplinit. Vă rugăm să citiți documentele **AAPS** împreună cu întrebările. Dacă sunteți cu adevărat blocat după ce ați cercetat documentele **AAPS**, căutați „Objective 3” în grupul de [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) sau de [Discord](https://discord.gg/4fQUWHZ4Mw) (este probabil ca întrebarea dumneavoastră să fi fost pusă deja – și să fi primit răspuns de la grup). Aceste grupuri vă pot oferi indicii prietenoase sau vă pot trimite la partea potrivită din documentele **AAPS**.

Între timp:
- Pentru a reduce numărul de notificări / decizii (rate bazale temporare) la care trebuie să răspundeți în buclă deschisă, setați un interval țintă larg în **Profil**, _de exemplu_ 90–150 mg/dl sau 5,0–8,5 mmol/l.
- S-ar putea să doriți să setați o limită superioară mai mare sau chiar să dezactivați bucla deschisă, noaptea.

Pentru a continua cu **Obiectivul 3**, apăsați un rând cu o întrebare pentru a o deschide. Vă rugăm să citiți cu atenție fiecare întrebare și să selectați răspunsul (răspunsurile).

Pentru fiecare întrebare, poate fi mai mult de un răspuns corect! Dacă este selectat un răspuns incorect, întrebarea va fi blocată timp de o oră înainte de a putea reveni și răspunde din nou la întrebare. Fiți conștient de faptul că ordinea răspunsurilor s-a schimbat când veți încerca să răspundeți, acest lucru este necesar pentru a se asigura că le-ați citit cu atenție și că înțelegeți cu adevărat validitatea (sau nu) fiecărui răspuns.

```{admonition} __What happens if new question(s) are added to an Objective when I update to a newer version of AAPS?__
:class: note
Din când în când, în **AAPS** se adaugă funcții noi, care pot cere adăugarea unei întrebări noi la **Obiective**, în special la **Obiectivul 3**. Prin urmare, orice întrebare nouă adăugată la **Obiectivul 3** va fi marcată ca „incompletă”, deoarece **AAPS** vă va cere să o rezolvați. Nu vă îngrijorați: deoarece fiecare **Obiectiv** este independent, **nu pierdeți funcționalitatea existentă a AAPS**, atât timp cât celelalte **Obiective** rămân îndeplinite.
```

## Obiectivul 4: Pornirea cu o buclă deschisă

Scopul **Obiectivului 4** este să recunoașteți cât de des evaluează **AAPS** rata bazală a utilizatorului în raport cu glicemia și recomandă ajustări ale ratei bazale temporare. În cadrul acestui **Obiectiv** veți activa pentru prima dată bucla deschisă, veți accepta 20 de modificări propuse ale ratei bazale temporare și, dacă este nevoie, le veți aplica manual pe pompă. Veți observa și efectul [**țintelor temporare**](../DailyLifeWithAaps/TempTargets.md). Dacă nu sunteți încă familiarizat cu setarea unei modificări a ratei bazale temporare în **AAPS**, consultați acțiunile pompei din foaia **Gestionați** ([Unde a dispărut fila Acțiuni?](#screens-action-tab)).

Timpul minim pentru îndeplinirea acestui obiectiv: **7 zile**. Acesta este un timp de așteptare obligatoriu. Nu se poate trece la următorul **Obiectiv** nici dacă toate modificările ratei bazale au fost deja aplicate.

- Selectați Buclă deschisă apăsând cercul glicemiei de pe ecranul principal (vedeți [Stare buclă](#AapsScreens-loop-status)) și alegând **Buclă deschisă** ca mod de funcționare.
- Implementați manual cel puțin 20 de sugestii de rată bazală temporară pe o perioadă de 7 zile; introduceți-le în pompa dumneavoastră (fizică) și confirmați în AAPS că le-ați acceptat. Asigurați-vă că aceste ajustări ale ratei bazale apar în **AAPS** și în **Nightscout**.
- Folosiți [**țintele temporare**](../DailyLifeWithAaps/TempTargets.md) când este nevoie. După tratarea unei hipoglicemii, utilizați "ținta temporară de hipoglicemie" predefinită pentru a preveni supracorectarea sistemului la saltul înapoi al glicemiei.
- Dacă sunteți încă în [Modul simplu](#preferences-simple-mode), acum este probabil un bun moment să îl dezactivați.

Pentru a reduce numărul de modificări propuse ale ratei bazale în bucla deschisă, puteți folosi în continuare sfaturile descrise în [**Obiectivul 3**](#objectives-objective3). În plus, puteți modifica procentul minim pentru schimbările recomandate ale ratei bazale cu setarea „**Schimbare minimă în modul deschis**” din **Setări → Buclă**. Cu cât valoarea este mai mare, cu atât veți primi mai puține notificări de schimbare.

![Cerere de schimbare minimală în bucla deschisă](../images/objectives/OpenLoop_MinimalRequestChange2.png)

```{admonition} Note
:class: note

Nu trebuie să aplicați fiecare recomandare a sistemului!
```
(objectives-objective5)=
## Obiectivul 5: Înțelegerea buclei deschise, inclusiv a recomandărilor privind bazala temporară

În cadrul **Obiectivului 5** veți începe să înțelegeți cum sunt obținute recomandările de bazală temporară. Aceasta include [determinarea logicii bazale](#aaps-screens-how-predictions-become-a-dosing-decision), analiza efectului prin observarea [liniilor de predicție din **Prezentarea generală AAPS**](#aaps-screens-prediction-lines) (sau din Nightscout) și consultarea calculelor detaliate afișate pe ecranul modulului **OpenAPS SMB** (**Configurație → APS → Deschideți modulul**).

Timpul estimat pentru îndeplinirea acestui obiectiv: **7 zile**.

Acest **Obiectiv** cere să stabiliți și să setați valoarea „Rată bazală maximă” (max-basal), așa cum este descris în [funcțiile OpenAPS](#Open-APS-features-max-u-h-a-temp-basal-can-be-set-to). Această valoare poate fi setată în [Setări → OpenAPS SMB](#Preferences-openaps-smb-settings). În [modul simplu](#preferences-simple-mode), **AAPS** setează automat această valoare și nu este nevoie să o modificați. Dacă folosiți încă o pompă virtuală, asigurați-vă că această setare de siguranță este făcută atât în **AAPS**, cât și în pompa de insulină.

Este bine să setați [ținta de glicemie din **Profil**](#profile-glucose-targets) mai sus decât de obicei, până când vă simțiți confortabil cu calculele și setările **AAPS**. Puteți experimenta ajustarea **țintei de glicemie** din **Profil** la un interval mai strâns (de exemplu, de 1 mmol/l sau mai puțin [20 mg/dl sau mai puțin] lățime) și puteți observa comportamentul rezultat.

![Semn de oprire](../images/sign_stop.png)

```{admonition} If you have been using a virtual pump, change to a real insulin pump now!
:class: note

Dacă folosiți bucla deschisă cu o pompă virtuală, **opriți-vă aici**. Apăsați **Verificați** la sfârșitul acestui **Obiectiv** doar după ce ați trecut la o pompă „reală”, care administrează insulină.

```

![necompletat](../images/blank.png)

(objectives-objective6)=
## Obiectivul 6: Începerea închiderii buclei cu Suspendare la glicemie scăzută

![Semn de avertizare](../images/sign_warning.png)
```{admonition} Closed loop will not correct high **BG** values in **Objective 6** as it is limited to **Low Glucose Suspend** only!
:class: note
Va trebui în continuare să corectați singur glicemiile mari (manual, cu corecții prin pompă sau stilou)!
```

În cadrul **Obiectivului 6** veți închide bucla și veți activa modul **Suspendare la glicemie scăzută** (LGS), cât timp [IOB maxim](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) este setat la zero. Trebuie să rămâneți în modul LGS timp de 5 zile pentru a îndeplini acest **obiectiv**. Folosiți acest timp pentru a verifica dacă setările **Profilului** dumneavoastră sunt corecte și dacă evenimentele LGS nu se declanșează prea des.

Timpul minim pentru îndeplinirea acestui obiectiv: **5 zile**. Acesta este un timp de așteptare obligatoriu. Nu puteți trece la următorul **Obiectiv** înainte de încheierea acestui interval.

Este esențial ca **Profilul** dumneavoastră actual (bazală, ISF, IC) să fi fost bine testat înainte de a închide bucla în modul **LGS**. Setările incorecte ale **Profilului** vă pot duce în situații de hipoglicemie, care trebuie tratate manual. Un **Profil** corect va ajuta la reducerea nevoii de tratare a glicemiei scăzute în perioada de 5 zile.

**Dacă observați în continuare episoade frecvente sau severe de glicemie scăzută, luați în considerare rafinarea [DIA pentru tipul de insulină](#Config-Builder-insulin-dia), a bazalei, a ISF și a raporturilor de carbohidrați.** Consultați grupul de [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) sau de [Discord](https://discord.gg/4fQUWHZ4Mw), unde se discută mult despre acest subiect.


În timpul **Obiectivului 6**, **AAPS** va forța setarea maxIOB la zero. **Această forțare se încheie la trecerea la Obiectivul 7.**

Aceasta înseamnă că, atunci când sunteți la **Obiectivul 6**, dacă glicemia din senzor scade, **AAPS** va reduce în locul dumneavoastră administrarea insulinei bazale. Dar, dacă glicemia din senzor crește, **AAPS** va crește rata bazală peste valoarea din **Profil** numai dacă **IOB bazală** este negativă ca urmare a unui **LGS** anterior. În rest, **AAPS** nu va crește bazala peste valoarea din profilul dumneavoastră actual, chiar dacă glicemia crește. Această precauție urmărește evitarea hipoglicemiilor cât timp învățați să folosiți **AAPS**.

**Prin urmare, trebuie să corectați valorile mari ale glicemiei cu bolusuri manuale de corecție.**

- Dacă IOB este negativă (vedeți captura de ecran de mai jos), în **Obiectivul 6** poate fi declanșată o rată bazală temporară (TBR) > 100%.

![Exemplu de IOB negativ](../images/objectives/Objective6_negIOB.png)

- Stabiliți intervalul țintă puțin mai mare decât de obicei ați intenționa, doar pentru a fi în siguranță și pentru a adăuga un tampon de siguranță.
- Activați modul „Suspendare la glicemie scăzută” apăsând cercul glicemiei de pe ecranul principal și alegând **Suspendare la glicemie scăzută** ca mod de funcționare.
- Urmăriți bazalele active temporare uitându-vă la textul bazal turcoaz pe ecranul VEDERE DE ANSAMBLU sau la randarea turcoaz a bazalei ca parte a graficului VEDERE DE ANSAMBLU.
- Este posibil să aveți parte temporar de valori crescute în urma tratării hipoglicemiilor fără a fi în măsură să creșteți bazalele la revenire.

(objectives-objective7)=
## Obiectivul 7: reglarea buclei închise, creșterea valorii maxIOB peste 0 și scăderea treptată a țintelor de glicemie

Pentru a îndeplini **Obiectivul 7**, trebuie să închideți bucla și să creșteți [maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over). **maxIOB** a fost setat automat la zero în **Obiectivul 6**, din cauza modului Suspendare la glicemie scăzută. Acest lucru nu mai este valabil. **AAPS** va începe să folosească valoarea maxIOB definită de dumneavoastră pentru a corecta glicemiile mari. În [modul simplu](#preferences-simple-mode), **AAPS** setează automat maxIOB și nu este nevoie să îl modificați.

Timpul minim pentru îndeplinirea acestui obiectiv: **1 zi**. Acesta este un timp de așteptare obligatoriu. Nu se poate trece la următorul **Obiectiv** până nu a expirat această perioadă.

- Selectați **Buclă închisă** apăsând cercul glicemiei de pe ecranul principal (vedeți [Stare buclă](#AapsScreens-loop-status)) și alegând **Buclă închisă** ca mod de funcționare. Rămâneți în **Buclă închisă** timp de 1 zi.

- Creșteți încet „IOB maxim pentru SMB” (numit în OpenAPS „max-iob”) peste 0, până când găsiți setările care vi se potrivesc cel mai bine.

Recomandarea implicită pentru această setare este „**bolusul mediu pentru masă + 3x bazala zilnică maximă**”, unde „bazala zilnică maximă” este valoarea orară maximă din orice interval al zilei.

![bazala zilnică maximă](../images/MaxDailyBasal2.png)

Această recomandare ar trebui considerată ca un punct de plecare. Dacă utilizați această regulă, dar vi se întâmplă ca AAPS să livreze prea multă insulină pe măsură ce valorile glicemiei cresc, poate fi nevoie să:
* scădeți valoarea „IOB maxim pentru SMB”;
* revizuiți setările **Profilului**, făcând o singură ajustare o dată.

Alternativ, dacă sunteți foarte rezistent la insulină, creșteți foarte prudent valoarea **maxIOB**.

După ce știți sigur ce valoare **maxIOB** se potrivește modului dumneavoastră de funcționare în buclă, coborâți **țintele de glicemie** la nivelul dorit.

(objectives-objective8)=
## Obiectivul 8: Ajustarea bazalelor și a rapoartelor dacă este necesar și apoi activarea Autosens

În cadrul acestui **obiectiv** veți reveni asupra performanței **Profilului** dumneavoastră și veți folosi funcția [Autosens](#Open-APS-features-autosens) ca indicator al setărilor greșite.

Timpul minim pentru îndeplinirea acestui obiectiv: **7 zile**. Acesta este un timp de așteptare obligatoriu. Nu se poate trece la următorul **Obiectiv** până nu a expirat această perioadă.

Activați [Autosens](../DailyLifeWithAaps/KeyAapsFeatures.md) timp de 7 zile (în [modul simplu](#preferences-simple-mode) este activat implicit) și urmăriți [linia albă din graficul **Prezentării generale**](#AapsScreens-section-g-additional-graphs), care arată cum crește sau scade sensibilitatea la insulină din cauza efortului fizic, a hormonilor etc. Urmăriți ecranul modulului **OpenAPS SMB** (**Configurație → APS → Deschideți modulul**), care arată cum ajustează **AAPS** sensibilitatea, bazalele și țintele în consecință.

Este un moment bun să revizuiți setările pentru [Detectare sensibilitate](#Config-Builder-sensitivity-detection). Puteți vedea sensibilitatea pe ecranul principal, într-un [grafic suplimentar](#AapsScreens-section-g-additional-graphs).

În plus, puteți folosi [Autotune](#autotune-how-autotune-calculates-adjustments) o singură dată, pentru a verifica dacă bazalele rămân corecte, sau puteți face un test bazal clasic.

(objectives-objective9)=
## Obiectivul 9: Facilitarea unor elemente suplimentare de oref1 pentru utilizarea în timpul zilei, cum ar fi super micro bolusul (SMB)

În **Obiectivul 9** veți aborda și veți folosi **„Super Micro Bolus (SMB)”** ca funcționalitate de bază. După ce ați realizat citirile obligatorii, veți înțelege bine ce reprezintă SMB, cum funcționează și de ce bazala este setată temporar la zero după ce au fost date SMB (temporară zero).

Timpul minim pentru îndeplinirea acestui obiectiv: **28 de zile**. Acesta este un timp de așteptare obligatoriu. Nu puteți trece la următorul obiectiv înainte ca acest timp să se încheie.

- [Secțiunea despre SMB din această documentație](#Open-APS-features-super-micro-bolus-smb) și [prezentarea oref1 din documentația openAPS](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html) sunt lecturi obligatorii pentru a înțelege **SMB** și conceptul de **zero-temping** (bazală temporară zero).
- După aceea, puteți [crește maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) pentru ca **SMB-urile** să funcționeze mai eficient. maxIOB include acum toată **IOB**, nu doar bazala acumulată. Acest prag oprește **SMB-urile** până când IOB scade sub această valoare (_de exemplu_, **maxIOB** este setat la 7 U și se administrează un bolus de 8 U pentru o masă: SMB-urile vor fi oprite și nu se vor administra până când **IOB** scade sub 7 U). Un bun început este să setați **maxIOB** = **bolusul mediu pentru masă + 3x bazala zilnică maximă**, unde „bazala zilnică maximă” este valoarea orară maximă din orice interval al zilei. Vedeți [obiectivul 7](#objectives-objective7) ca referință.
- Evaluați rata de absorbție a carbohidraților și luați în considerare modificarea parametrului „min_5m_carbimpact” din [Setări → Setări absorbție → min_5m_carbimpact](#Preferences-min_5m_carbimpact), dacă îl găsiți prea lent sau prea rapid.

(objectives-objective10)=
## Obiectivul 10: Automatizare

**Automatizările** devin disponibile când este început **Obiectivul 10**.

Timpul minim pentru îndeplinirea acestui obiectiv: **28 de zile**. Acesta este un timp de așteptare obligatoriu. Nu puteți trece la următorul obiectiv înainte ca acest timp să se încheie.

Citiți mai întâi pagina de documentație [Automatizări](../DailyLifeWithAaps/Automations.md).

Configurați cea mai simplă regulă de automatizare; de exemplu, declanșați peste câteva minute o notificare Android:
- Deschideți **Gestionați → Automatizare** și apăsați butonul **+** (**Adăugați regulă**).
- Introduceți un **Numele regulii**, de exemplu „Prima mea notificare de automatizare”.
- Sub **Condiție**, apăsați „**EDITAȚI**”.
  - Apăsați „**Adăugați declanșator**” și selectați „**Timp**”. **AAPS** creează o intrare pentru astăzi, la ora curentă.
  - Schimbați ora astfel încât declanșarea să aibă loc peste câteva minute.
  - Apăsați pictograma **Salvați** (sus, în dreapta) pentru a reveni la regulă.
- Sub **Acțiune**, apăsați „**ADD**” și selectați „**Notificare**”.
  - Introduceți un mesaj în cardul acțiunii, de exemplu „Prima mea automatizare”.
- Apăsați pictograma **Salvați** (sus, în dreapta) și asigurați-vă că regula este **Activat**.
- Așteptați până când ora declanșează notificarea (rețineți că, în funcție de telefon, poate dura câteva minute)

Puteți apoi să experimentați configurarea unei **Automatizări** mai utile. Pagina de documentație oferă câteva exemple și puteți căuta capturi de ecran cu „Automation” în grupul de [Facebook](https://www.facebook.com/groups/AndroidAPSUsers). Există și un canal dedicat în comunitatea [Discord](https://discord.gg/4fQUWHZ4Mw).

De exemplu, dacă mâncați același lucru la micul dejun, la aceeași oră în fiecare dimineață, înainte de școală/serviciu, puteți crea o **Automatizare**, de exemplu „țintă-înainte-de-micul-dejun”, care setează o **țintă temporară** puțin mai mică cu 30 de minute înainte de micul dejun. În acest caz, starea dumneavoastră poate include "ora recurentă", care constă în selectarea anumitor zile ale săptămânii (Luni, Marți, Miercuri, Joi, Vineri) și o anumită oră (06:30 dimineața). Acțiunea va consta din „Start țintă temporară” cu o valoare țintă mai mică decât de obicei și o durată de 30 de minute.

## Când toate obiectivele sunt îndeplinite

După ce ați îndeplinit toate **Obiectivele**, lista le arată pe fiecare cu o bifă și cu data îndeplinirii. Elementul **Obiective** dispare din navigarea de jos; puteți deschide în continuare lista cu **Configurație → Constrângeri → Obiective → Deschideți modulul**.

![Toate obiectivele îndeplinite](../images/objectives/objectives_completed.png)

Apăsați „**Mai mult**” sub un obiectiv pentru a vedea din nou sarcinile acestuia:

![Detaliile unui obiectiv îndeplinit](../images/objectives/objective_1_details.png)

(CompletingTheObjectives-go-back-in-objectives)=
## Mergeți înapoi la obiective

Dacă doriți, din orice motiv, să reveniți în **Obiective**, deschideți **Obiectivul** finalizat cu „**Mai mult**” și apăsați „**Resetare stare finalizată**”:

![Mergeți înapoi la obiective](../images/objectives/Objective_ClearFinished.png)

La fel, **Obiectivul** la care lucrați în prezent poate fi reluat cu „**Resetare stare de început**”.
