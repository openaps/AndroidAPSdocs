# Pregătirea pentru începerea cu AAPS

Bine ați venit. Această documentație își propune să îi ghideze pe utilizatorii care se pregătesc să configureze și să înceapă să folosească sistemul Android Artificial Pancreas (**AAPS**).

## Orientarea în documentație

Un **index** și o explicație a structurii documentației se găsesc [aici](../index.md); puteți ajunge la el și făcând clic pe simbolul **AAPS** din stânga sus al documentației. Acolo veți găsi o prezentare a scopului diferitelor secțiuni ale documentației. Puteți folosi și titlurile din stânga acestei pagini pentru a naviga prin documentație. În sfârșit, există o funcție de căutare practică, chiar sub simbolul **AAPS**.

Ne propunem să fie ușor de aflat atât capacitățile, cât și limitările **AAPS**. Ar fi dezamăgitor să aflați, după ce ați investit timp în citirea documentației, că poate nu aveți o pompă de insulină sau un CGM compatibil, sau că **AAPS** oferă alte funcții decât cele sperate.

Multe detalii legate de experiența de utilizare din documentația **AAPS** devin mai clare atunci când folosiți efectiv **AAPS** în timp real. Așa cum este greu să înveți un sport doar citind regulile, este nevoie de o combinație între învățarea bazelor regulilor pentru folosirea în siguranță a **AAPS** și apoi învățarea modului cel mai bun de a aplica aceste reguli pe măsură ce începeți să folosiți **AAPS**.

(preparing-safety-first)=

## Siguranța pe primul loc
„Cu o mare putere vine o mare responsabilitate…”

### Siguranța tehnică
**AAPS** are un set amplu de funcții de siguranță. Acestea impun restricții care sunt eliminate treptat prin îndeplinirea pe etape a unei serii de [Obiective](../SettingUpAaps/CompletingTheObjectives.md), care implică testarea unor parametri specifici și răspunsul la întrebări cu variante multiple de răspuns. Funcțiile **AAPS** se deblochează pe măsură ce Obiectivele sunt îndeplinite cu succes. Acest proces permite utilizatorului să treacă în siguranță, pe etape, de la bucla deschisă la bucla închisă, învățând în același timp despre diferitele funcții ale **AAPS**.

[Obiectivele](../SettingUpAaps/CompletingTheObjectives.md) au fost concepute pentru a oferi cea mai bună introducere posibilă în **AAPS**, ținând cont de erorile tipice și de tendințele generale observate de dezvoltatorii **AAPS** la utilizatorii noi. Pot apărea greșeli deoarece începătorul nu are experiență și este prea nerăbdător să înceapă cu **AAPS**, sau a trecut cu vederea puncte esențiale. [Obiectivele](../SettingUpAaps/CompletingTheObjectives.md) urmăresc să reducă aceste probleme la minimum.

### Siguranța medicală
```{admonition} Avoid permanent and painful damage to your eyes and nerves
:class: danger
Atenție la îmbunătățirile rapide ale controlului glicemiei și la scăderea HbA1c 
```

Un aspect important de siguranță este că **o reducere rapidă a HbA1c și o îmbunătățire rapidă a controlului glicemiei la persoanele care au avut glicemii crescute o perioadă îndelungată poate cauza leziuni permanente**. Mulți oameni cu diabet nu știu acest lucru, iar nu toți medicii își informează pacienții despre această problemă.

Aceste leziuni pot include **pierderea vederii și neuropatie permanentă (durere)**. Este posibil să evitați aceste leziuni, reducând mai lent nivelurile medii ale glicemiei. Dacă aveți în prezent HbA1c crescută și treceți la **AAPS** (sau la orice alt sistem de buclă închisă), _vă rugăm_ să discutați acest risc potențial cu echipa dumneavoastră clinică înainte de a începe și să stabiliți cu ea un calendar cu ținte de glicemie sigure, scăzute treptat. Inițial puteți seta cu ușurință ținte de glicemie mai mari în **AAPS** (în prezent, cea mai mare țintă pe care o puteți selecta este 11,1 mmol/l, dar puteți menține și intenționat un profil slab, dacă este nevoie) și apoi puteți reduce ținta pe parcursul lunilor.

#### Cât de repede îmi pot reduce HbA1c fără riscul unor leziuni permanente?

Un [studiu](https://pubmed.ncbi.nlm.nih.gov/1464975/) retrospectiv pe 76 de pacienți a raportat că riscul de progresie a retinopatiei a crescut de 1,6 ori, 2,4 ori și 3,8 ori dacă HbA1c a scăzut cu 1%, 2% sau 3%, respectiv, într-o perioadă de 6 luni. Aceștia au sugerat că **„scăderea valorii HbA1c în orice perioadă de 6 luni trebuie limitată la mai puțin de 2% pentru a preveni progresia retinopatiei....O scădere prea rapidă la începutul controlului glicemic poate cauza o agravare severă sau tranzitorie a progresiei retinopatiei.”**

N.B. Dacă folosiți alte unități pentru HbA1c (mmol/mol în loc de %), faceți clic [aici](https://www.diabetes.co.uk/hba1c-units-converter.html) pentru un calculator de HbA1c.

Într-o altă [evaluare](https://academic.oup.com/brain/article/138/1/43/337923) retrospectivă a 954 de pacienți, cercetătorii au observat că:

**„La o scădere a HbA1c de 2–3 puncte procentuale în 3 luni, a existat un risc absolut de 20% de a dezvolta neuropatie indusă de tratament în diabet; la o scădere a HbA1c de >4 puncte procentuale în 3 luni, riscul absolut de a dezvolta neuropatie indusă de tratament în diabet a depășit 80%.”**

Un [comentariu](https://academic.oup.com/brain/article/138/1/2/340563) despre această lucrare a fost de acord că, pentru a evita complicațiile, **obiectivul ar trebui să fie reducerea HbA1c cu <2% în 3 luni.** Puteți citi alte analize pe această temă [aici](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6587545/pdf/DOM-21-454.pdf) și [aici](https://www.mdpi.com/1999-4923/15/7/1791).

Este în general recunoscut că persoanele cu diabet de tip 1 _nou_ diagnosticate (care au adesea HbA1c foarte mare la diagnostic, înainte de a începe terapia cu insulină) par să își poată reduce rapid HbA1c imediat după diagnostic fără a întâmpina aceste riscuri în aceeași măsură, deoarece nu au avut glicemii crescute o perioadă atât de îndelungată. Totuși, este un aspect pe care ar trebui să îl discutați cu medicul dumneavoastră.

(PreparingForAaps-no-sglt-2-inhibitors)=
### Fără inhibitori SGLT-2

```{admonition} NO SGLT-2 inhibitors
:class: danger
Inhibitorii SGLT-2, numiți și gliflozine, inhibă reabsorbția glucozei în rinichi. Gliflozinele scad foarte mult nivelul glicemiei, de aceea NU trebuie să le luați în timp ce folosiți un sistem de buclă închisă precum AAPS! Ar exista un risc semnificativ de cetoacidoză și/sau hipoglicemie! Combinația acestui medicament cu un sistem care reduce ratele bazale pentru a crește glicemia este deosebit de periculoasă. 

Pe scurt:
- **Exemplul 1: risc de hipoglicemie**
>La prânz, folosiți **AAPS** pentru a face un bolus pentru 45 g de carbohidrați consumați. Problema este că, fără ca AAPS să știe, inhibitorii determină organismul să elimine o parte din carbohidrați. Astfel, organismul rămâne cu prea multă insulină în comparație cu carbohidrații absorbiți, ceea ce duce la hipoglicemie.

- **Exemplul 2: risc de cetoacidoză**
>Inhibitorii elimină o parte din carbohidrați în fundal, ceea ce duce la scăderea glicemiei. **AAPS** va comanda automat pompei să reducă administrarea de insulină, inclusiv bazala. În timp, glicemia poate rămâne sub valoarea țintă, până la punctul în care organismul nu mai are suficientă insulină de fond pentru a absorbi carbohidrații, ceea ce duce la cetoacidoză. În mod obișnuit, cetoacidoza apare la pacienții cu diabet de tip 1 deoarece pompa lor se defectează, ceea ce ar declanșa alerte pe telefon și ar fi vizibilă printr-o glicemie mare. Pericolul gliflozinelor este însă că nu ar exista alerte AAPS, deoarece pompa rămâne funcțională, iar glicemia poate rămâne în interiorul țintei.

Denumirile comerciale uzuale ale inhibitorilor SGLT-2 includ: Invokana, Farxiga, Jardiance, Glyxambi, Synjardy, Steglatro și Xigduo XR, precum și altele.
```


### Principiile de bază ale utilizării buclei cu AAPS

Principiile și conceptele de bază ale buclei trebuie înțelese înainte de a folosi **AAPS**. Acest lucru se realizează investind timp personal în citirea documentației **AAPS** și în îndeplinirea Obiectivelor, care vă oferă o bază solidă pentru o utilizare sigură și eficientă a **AAPS**. Volumul documentației **AAPS** poate părea copleșitor la început, dar fiți răbdători și aveți încredere în proces - cu abordarea potrivită, veți reuși!

Viteza de progres depinde de fiecare persoană, dar țineți cont că îndeplinirea tuturor obiectivelor durează de obicei 6 - 9 săptămâni. Mulți oameni încep să construiască, să instaleze și să configureze **AAPS** cu mult timp înainte de a începe să îl folosească. Pentru a vă ajuta, sistemul are o „pompă virtuală” care poate fi folosită în timpul îndeplinirii primelor obiective, astfel încât să vă puteți familiariza cu **AAPS** fără a-l folosi de fapt pentru a administra insulină. Mai jos este dată o defalcare detaliată a calendarului; țineți cont că la obiectivul 7 din **AAPS** folosiți deja bucla închisă, iar obiectivele următoare adaugă funcții suplimentare precum **SMB** și **automatizările**, utile pentru unii utilizatori, dar nu esențiale pentru funcția de bază a **AAPS**.

Succesul cu **AAPS** necesită o abordare activă, dorința de a analiza datele de glicemie și flexibilitatea de a face ajustările necesare în **AAPS** pentru a vă îmbunătăți rezultatele. Așa cum este aproape imposibil să înveți un sport doar citind regulile, același lucru este valabil și pentru **AAPS**.

#### Planificați întârzieri și mici probleme la configurarea și punerea în funcțiune a tuturor componentelor

În primele etape ale începerii cu **AAPS**, este posibil să întâmpinați dificultăți în a face toate componentele buclei să comunice corect între ele (și cu eventualii urmăritori), precum și la reglarea fină a setărilor. Unele probleme nu pot fi rezolvate până când **AAPS** nu este folosit în viața de zi cu zi, dar pe grupul de Facebook și pe Discord găsiți mult ajutor. Vă rugăm să planificați în consecință și să alegeți momente „bune”, cum ar fi o dimineață liniștită de weekend (adică nu seara târziu sau când sunteți obosiți, nici înainte de o întâlnire importantă sau de o călătorie), pentru a depana și a rezolva problemele.

#### Compatibilitatea tehnologiei

**AAPS** este compatibil doar cu anumite tipuri de pompe de insulină, CGM-uri și telefoane, iar o parte din tehnologie poate să nu fie disponibilă în toate țările. Pentru a evita orice dezamăgire sau frustrare, vă rugăm să citiți secțiunile despre [CGM](../Getting-Started/CompatiblesCgms.md), [pompe](../Getting-Started/CompatiblePumps.md) și [telefoane](../Getting-Started/Phones.md).

#### Timpul de construire a aplicației și trecerea la bucla închisă completă

Timpul necesar pentru a construi aplicația **AAPS** depinde de nivelul dumneavoastră de experiență și de abilitățile tehnice. De obicei, pentru utilizatorii fără experiență, construirea **AAPS** poate dura o jumătate de zi sau o zi întreagă (cu ajutorul comunității). Procesul va fi mult mai rapid pentru versiunile mai noi de **AAPS**, pe măsură ce căpătați experiență.

Mai multe părți ale acestei documentații sunt dedicate ajutorării dumneavoastră în procesul de construire:

- [Construire AAPS](../SettingUpAaps/BuildingAaps.md) vă ghidează pas cu pas prin construirea aplicației și instalarea ei pe telefon;

- [FAQ](../UsefulLinks/FAQ.md) răspunde la întrebări frecvente și explică erorile cel mai probabil să apară; și

- centrul de [depanare](../GettingHelp/GeneralTroubleshooting.md) adună soluții pentru cele mai frecvente probleme, organizate pe teme.

Cât timp durează până la bucla închisă depinde de fiecare persoană; un calendar aproximativ pentru atingerea buclei închise complete cu **AAPS** este dat [mai jos](#preparing-how-long-will-it-take).


#### Keystore și fișierul de export al setărilor de configurare

Un „keystore” (fișier .jks) este un fișier protejat prin parolă, unic pentru propria dumneavoastră copie a **AAPS**. Telefonul dumneavoastră Android îl folosește pentru a se asigura că nimeni altcineva nu poate actualiza copia dumneavoastră fără acest keystore. Pe scurt, ca parte a construirii **AAPS**, trebuie să:

1.  Salvați fișierul keystore (fișierul .jks folosit pentru a semna aplicația) într-un loc sigur;

2.  Păstrați o copie cu privire la parola dumneavoastră pentru fișierul cheie.

Modul în care salvați keystore-ul depinde de metoda de construire:

- **Construirea cu Android Studio (computer)**: keystore-ul este creat în timpul construirii - consultați [Generate signed APK](#Building-APK-generate-signed-apk) pentru instrucțiuni despre unde să îl salvați.
- **AAPS Builder**: păstrați fișierul de rezervă `aaps-keystore.jks` oferit de pagina de configurare când ați creat cheia, împreună cu parola și aliasul acesteia. Dacă ați încărcat propriul keystore, păstrați acel fișier.
- **Construirea în browser cu fork**: folosiți fluxul de lucru dedicat [Export keystore](#ci-keystore-export) pentru a descărca o copie în Google Drive.

Acest lucru vă asigură că puteți folosi exact același fișier keystore de fiecare dată când este creată o versiune actualizată de **AAPS**. În medie, vor fi 2 actualizări **AAPS** necesare în fiecare an.

În plus, **AAPS** oferă posibilitatea de a [exporta toate setările de configurare](../Maintenance/ExportImportSettings.md). Acest lucru vă asigură că puteți recupera în siguranță sistemul în timp ce schimbați telefoanele, actualizați/reinstalați aplicația cu întrerupere minimă. 

#### Depanare

Vă rugăm să nu ezitați să contactați comunitatea AAPS dacă există ceva de care vă simțiți nesigur - nu există nicio întrebare prostească! Toți utilizatorii cu diferite niveluri de experiență sunt încurajați să pună întrebări. Timpul de răspuns la întrebări este de obicei rapid, datorită numărului de utilizatori <0>AAPS</0>.

##### [întrebați pe grupul de Facebook AAPS](https://www.facebook.com/groups/AndroidAPSUsers/)

##### [întrebați pe canalul Discord AAPS](https://discord.gg/4fQUWHZ4Mw)





#### [Unde puteți primi ajutor](../GettingHelp/WhereCanIGetHelp.md)?

Scopul acestei secțiuni este de a oferi noilor utilizatori legături în ceea ce privește resursele pentru a obține ajutor, inclusiv accesul la asistență comunitară, alcătuită atât din utilizatori noi, cât și din utilizatori experimentați, care pot clarifica întrebările, și să rezolvați capcanele obișnuite care vin cu AAPS.

#### [Secțiune pentru medici](../UsefulLinks/ClinicianGuideToAaps.md)

Aceasta este o secțiune [specifică pentru medici](../UsefulLinks/ClinicianGuideToAaps.md) care vor să afle mai multe despre AAPS și tehnologia de pancreas artificial cu sursă deschisă. Există, de asemenea, instrucțiuni despre [cum să vorbiți cu echipa medicală](#introduction-how-can-i-approach-discussing-aaps-with-my-clinical-team) în Introducere.

## Ce urmează să construim și să instalăm?

Această diagramă oferă o imagine de ansamblu a componentelor cheie (atât hardware, cât și software) ale sistemului **AAPS**:

![preparing_overview](../images/preparing_images/AAPS_preparing_overview_01.png)


Pe lângă cele trei componente hardware de bază (telefon, pompă, senzor de glicemie), mai avem nevoie de: 1) Aplicația **AAPS** 2) Un server de raportare și 3) Aplicația senzorului de monitorizare continuă a glicemiei (CGM)

### 1) O aplicație pentru telefonul Android: **AAPS**

**AAPS** este o aplicație care rulează pe telefoane inteligente și dispozitive Android. Veți construi chiar dumneavoastră aplicația **AAPS** (un fișier apk), prin folosirea unui ghid pas cu pas, descărcarea codului sursă **AAPS** din GitHub, instalarea programelor necesare (Android Studio, GitHub desktop) pe calculator și construirea propriei dumneavoastră copii de **AAPS**. Apoi veți transfera aplicația **AAPS** pe telefonul inteligent (prin e-mail, cablu USB _etc._) și o veți instala.

### 2) Un server de raportare: Nightscout (Tidepool*)

Pentru a profita pe deplin de **AAPS**, trebuie să configurați un server Nightscout. Puteți [face acest lucru singuri](https://nightscout.github.io/nightscout/new_user/#free-diy) sau, alternativ, puteți plăti o taxă mică pentru un [serviciu Nightscout gestionat](https://nightscout.github.io/#nightscout-as-a-service), configurat pentru dumneavoastră. Nightscout este folosit pentru a colecta date de la **AAPS** în timp și poate genera rapoarte detaliate care pun în legătură tiparele CGM și ale insulinei. Îngrijitorii pot folosi Nightscout și pentru a comunica la distanță cu aplicația **AAPS**, pentru a supraveghea managementul diabetului copilului lor. Aceste funcții de comunicare la distanță includ monitorizarea în timp real a glicemiei și a insulinei, bolusarea de la distanță (prin mesaje text) și anunțarea meselor. A încerca să analizați evoluția diabetului uitându-vă la datele CGM separat de datele pompei este ca și cum ați conduce o mașină în care șoferul este orb, iar pasagerul descrie peisajul. Tidepool este disponibil și ca alternativă la Nightscout.

### 3) Aplicația pentru senzorul CGM

În funcție de senzorul de glicemie/CGM-ul dumneavoastră, veți avea nevoie de o aplicație compatibilă pentru a primi valorile glicemiei și a le trimite către **AAPS**. Diferitele opțiuni sunt prezentate mai jos, iar mai multe informații găsiți în [secțiunea CGM-uri compatibile](../Getting-Started/CompatiblesCgms.md):

![dexcom_options](../images/preparing_images/AAPS_connectivity_Dex_02.png) ![libre_options](../images/preparing_images/AAPSconnectivity_libre.png) ![eversense_options](../images/preparing_images/AAPS_connectivity_eversense.png)

### Întreținerea sistemului **AAPS**

Atât **Nightscout**, cât și **AAPS** trebuie actualizate aproximativ o dată pe an, pe măsură ce apar versiuni îmbunătățite. În unele cazuri, actualizarea poate fi amânată; în altele este puternic recomandată sau considerată esențială pentru siguranță. Veți fi anunțați despre aceste actualizări pe grupurile de Facebook și pe serverele Discord. Notele de lansare vor arăta clar care este situația. Probabil că, la momentul actualizării, mulți oameni vor pune întrebări asemănătoare cu ale dumneavoastră și veți avea sprijin pentru a face actualizările.

(preparing-how-long-will-it-take)=
## Cât timp va dura configurarea completă?

Așa cum am menționat mai devreme, folosirea **AAPS** este mai degrabă o „călătorie” care necesită investiție de timp personal. Nu este o configurare făcută o singură dată. Estimările actuale pentru construirea **AAPS**, instalarea și configurarea **AAPS** și a software-ului **CGM** și trecerea de la bucla deschisă la bucla închisă hibridă cu **AAPS** sunt de aproximativ 4 până la 6 luni în total. Prin urmare, se sugerează să acordați prioritate construirii aplicației **AAPS** și parcurgerii cât mai curând a primelor obiective, chiar dacă încă folosiți un alt sistem de administrare a insulinei (puteți folosi o pompă virtuală până la obiectivul 5).

Unele obiective necesită trecerea unui anumit număr de zile pentru a vă asigura că ați înțeles noua funcție. Nu este posibil să ocoliți acest timp de așteptare; acești timpi minimi de așteptare au fost stabiliți pentru siguranța dumneavoastră.

Iată un interval de timp aproximativ:

| Sarcini                                                                    |        Timp aproximativ         |
| -------------------------------------------------------------------------- |:-------------------------------:|
| Citirea inițială a documentației                                           |            1-2 zile             |
| Configurarea GitHub pentru a permite construirea în browser                |             1-4 ore             |
| Configurarea unui server de raportare                                      |              1 oră              |
| Instalarea unei aplicații CGM (xDrip, BYODA, …)                            |              1 oră              |
| Configurarea inițială CGM → xDrip → AAPS                                   |              1 oră              |
| Configurarea inițială AAPS → pompă                                         |              1 oră              |
| Configurarea AAPS → Nightscout/Tidepool (doar pentru raportare)            |              1 oră              |
| Opțional: Configurarea Nightscout ↔ **AAPS** și NSFollowers                |              1 oră              |
| Obiectivul 1: Configurarea vizualizării și monitorizării                   |              1 oră              |
| Obiectivul 2: Învățați cum să controlați AAPS                              |              2 ore              |
| Obiectivul 3: Dovediți-vă cunoștințele                                     |         Până la 14 zile         |
| Obiectivul 4: Pornirea cu o buclă deschisă                                 |         Minimum 7 zile          |
| Obiectivul 5: Înțelegerea buclei deschise                                  |             7 zile              |
| Obiectivul 6: Începerea închiderii buclei (Suspendare la glicemie scăzută) | Minimum 5 zile, până la 14 zile |
| Obiectivul 7: Ajustarea buclei închise                                     |  Minimum 1 zi, până la 7 zile   |
| Obiectivul 8: Ajustarea bazalelor și a factorilor, activarea Autosens      | Minimum 7 zile, până la 14 zile |
| Obiectivul 9: Activarea Super Micro Bolus (SMB)                            |       Minimum 28 de zile        |
| Obiectivul 10: Automatizare                                                |       Minimum 28 de zile        |

După ce folosiți **AAPS** pe deplin, va trebui în continuare să vă reglați fin periodic setările pentru a vă îmbunătăți managementul general al diabetului.

## Cerințe

### Considerente medicale

Pe lângă avertismentele medicale din [secțiunea de siguranță](#preparing-safety-first), există și parametri diferiți, în funcție de insulina pe care o folosiți în pompă.

#### Alegerea insulinei

Calculele **AAPS** se bazează pe concentrații de insulină de 100U/ml (la fel ca standardul pompei). Configurați insulina în **Gestionați → Setări insulină**: stabiliți **Vârf** și **DIA** sau folosiți **Încărcați vârful de la** pentru a completa timpul standard al vârfului pentru unul dintre presetări:

- **Novorapid** (și pentru Humalog și NovoLog)
- **Fiasp**
- **Lyumjev**

Utilizatorii avansați pot introduce direct orice timp al vârfului (35 până la 120 de minute), de exemplu pentru un amestec de insuline. Consultați [Setări insulină](#Config-Builder-insulin).


### Aspecte tehnice

Această documentație urmărește să reducă la minimum necesarul de cunoștințe tehnice. Pentru a construi aplicația **AAPS** aveți mai multe opțiuni - consultați [Construire AAPS](../SettingUpAaps/BuildingAaps.md) pentru o prezentare generală:

- **Construirea în browser** (recomandată): construiți aplicația direct de pe telefon folosind GitHub Actions, fără computer și fără Android Studio. Cu [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) aveți nevoie doar de un cont GitHub: descărcați aplicația direct de pe GitHub. Metoda cu fork necesită și un cont Google pentru a stoca aplicația în Google Drive.
- **Construirea cu Android Studio**: construiți aplicația pe computer folosind Android Studio. Aceasta este folosită mai ales de dezvoltatori care intenționează să facă modificări în cod.
- **Construirea din linia de comandă**: pentru utilizatorii care preferă să construiască local, fără a instala Android Studio.

Pe lângă construirea aplicației, trebuie să configurați un server de raportare, să configurați mai multe aplicații Android pe telefon și să dobândiți experiență în managementul diabetului. Acest lucru se poate realiza mergând pas cu pas, cu răbdare și cu ajutorul comunității **AAPS**. Dacă sunteți deja în stare să navigați pe internet și să vă gestionați propriile e-mailuri Gmail, construirea **AAPS** este o sarcină realizabilă. Nu vă grăbiți.

### Telefoane inteligente

#### AAPS și versiunile de Android

Versiunea actuală a **AAPS** (4.0) necesită un telefon inteligent Android cu Google **Android 12.0 sau o versiune ulterioară**. Dacă luați în considerare cumpărarea unui telefon nou (începând din ianuarie 2026), se preferă Android 16.<br/> Utilizatorii sunt încurajați insistent să își țină construirea **AAPS** actualizată, din motive de siguranță. Totuși, pentru utilizatorii care nu pot folosi un dispozitiv cu Android 12.0 sau o versiune mai nouă, versiunile anterioare de **AAPS** compatibile cu versiunile mai vechi de Android rămân disponibile; consultați: [Note de lansare](#maintenance-android-version-aaps-version).

#### Alegerea modelului de telefon
Modelul exact pe care îl cumpărați depinde de funcțiile dorite. Pe [pagina Telefoane](../Getting-Started/Phones.md) găsiți recomandări și opinii ale utilizatorilor despre configurații care funcționează.

Utilizatorii sunt încurajați să țină versiunea Android a telefonului actualizată, inclusiv cu parametrii de securitate. Totuși, dacă sunteți nou în **AAPS** sau nu sunteți expert tehnic, poate doriți să amânați actualizarea telefonului până când alții au făcut-o și au confirmat pe forumurile noastre că este sigur.

```{admonition} Delaying Samsung phone updates
:class: warning
Samsung are din păcate un istoric de forțare a actualizărilor pe telefoanele sale, ceea ce poate cauza probleme de conectivitate Bluetooth. Pentru a dezactiva aceste actualizări forțate, trebuie să treceți telefonul în „modul dezvoltator”:

1. Mergeți la **Settings** > **About phone** > **Software information**, apoi apăsați **Build number** până când telefonul confirmă că ați deblocat modul dezvoltator.
2. Reveniți la meniul principal **Settings**, unde ar trebui să vedeți un nou element de meniu **Developer options**.
3. Deschideți **Developer options**, derulați pentru a găsi **Auto system update** și dezactivați-l.
```

```{admonition} Google Play Protect potential issue
:class: warning
S-au înregistrat mai multe rapoarte conform cărora **AAPS** este oprit arbitrar de Google Play Protect în fiecare dimineață. Dacă se întâmplă acest lucru, va trebui să mergeți la opțiunile Google Play și să dezactivați **Google Play Protect**. Nu toate modelele de telefon sau toate versiunile de Android sunt afectate.
```

```{admonition} Android developer verification
:class: note
Din septembrie 2026, Google introduce treptat [verificarea dezvoltatorilor Android](#android-developer-verification), care schimbă modul în care o aplicație construită de utilizator este instalată pe telefon. Construirea **AAPS** nu este afectată, iar metodele gratuite de instalare rămân disponibile - consultați pagina la care trimite linkul pentru detalii.
```

