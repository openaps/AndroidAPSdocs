# Pompele Medtronic

Driverul nu funcționează cu niciun model mai nou, inclusiv cu toate modelele care se termină în G (530G, seria 600 [630G, 640G, 670G], seria 700 [770G, 780G] etc.).

Următoarele modele și combinații de firmware sunt compatibile:

- 512/712 (orice versiune de firmware)
- 515/715 (orice versiune de firmware)
- 522/722 (orice versiune de firmware)
- 523/723 (firmware 2.4A sau mai mic)
- 554/754 lansare UE (firmware 2.6A sau mai mic)
- 554/754 Versiunea de Canada (firmware 2.7A sau mai mic)

Puteți afla cum să verificați firmware-ul de pe pompele de la [documentația OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Gear%20Up/pump.html#how-to-check-pump-firmware-check-for-absence-of-pc-connect) sau [LoopDocs](https://loopkit.github.io/loopdocs/build/step3/#medtronic-pump-firmware).

    {contents} Cuprins
    :depth: 1
    :local: true

## Capacități pompă cu AAPS

* Necesită un dispozitiv compatibil RileyLink pentru a comunica cu **AAPS**.
* Gestionare automată a orei de vară (DST) și a fusului orar.

## Cerințe hardware și software

- **Telefon:** Driverul Medtronic ar trebui să funcționeze cu orice telefon Android care acceptă conexiuni Bluetooth. **IMPORTANT: Implementările Bluetooth ale producătorilor de telefoane pot varia, astfel că modul în care se comportă fiecare model de telefon poate fi diferit. De exemplu, unele telefoane vor gestiona activarea/dezactivarea Bluetooth în mod diferit. Acest lucru poate avea impact asupra experienței utilizatorului când AAPS trebuie să se reconecteze la dispozitivul de tip RileyLink.**
- **Dispozitiv compatibil RileyLink:** Telefoanele Android nu pot comunica cu pompele Medtronic fără un dispozitiv separat pentru a gestiona comunicațiile. Acest dispozitiv se va conecta cu telefonul dumneavoastră prin Bluetooth și cu pompa printr-o conexiune radio compatibilă. Primul astfel de dispozitiv s-a numit RileyLink, dar acum sunt disponibile o serie de alte opțiuni care pot oferi funcționalitate suplimentară.
    
    - RileyLink disponibil la [getrileylink.org](https://getrileylink.org/product/rileylink916)
    - OrangeLink disponibil la [getrileylink.org](https://getrileylink.org/product/orangelink)
    - EmaLink (mai multe opțiuni ale modelului) disponibil pe [github.com](https://github.com/sks01/EmaLink)
    - Gnarl (necesită și unele lucrări suplimentare de tip „faceți-o singur”, DIY): detalii disponibile pe [github.com](https://github.com/ecc1/gnarl)

Un grafic de comparație pentru diferitele dispozitive compatibile RileyLink poate fi găsit la [getrileylink.org](https://getrileylink.org/rileylink-compatible-hardware-comparison-chart)

(MedtronicPump-configuration-of-the-pump)=

## Configurarea pompei

Următoarele setări trebuie să fie configurate în pompă pentru ca AAPS să trimită comenzi de la distanță. Etapele necesare pentru a face fiecare modificare pe un Medtronic 715 sunt indicate în paranteze pentru fiecare setare. Etapele exacte pot varia în funcție de tipul pompei și/sau versiunea firmware.

- **Activează modul de la distanță în pompa** (Pe pompă apasă Act și mergi la utilități -> Opțiuni de distanță, Selectați Activat, și pe ecranul următor să adăugați ID și să adăugați orice ID aleatoriu cum ar fi 111111). Cel puțin un ID trebuie să fie pe lista de ID-uri la distanță pentru ca pompa să se aștepte la comunicarea la distanță.
- **Setați Max Basal** (Pe pompă apăsați Act și mergeți la Basal, apoi selectați Max Basal Rate). De exemplu, setarea acestei valori la de patru ori rata bazală standard maximă ar permite o rată bazală temporară de 400%. Valoarea maximă permisă de pompă este de 34,9 unități pe oră.
- **Setați Max Bolus** (Pe pompă apăsați Act și mergeți la Bolus, apoi selectați Max Bolus). Aceasta este cel mai mare bolus pe care îl va accepta pompa. Valoarea maximă permisă de pompă este 25.
- **Setați profilul la Standard**. (Pe pompă apăsați Act și mergeți la Basal, apoi la Select Patterns) Pompa are nevoie de un singur profil, deoarece AAPS va gestiona profilurile diferite pe telefonul dumneavoastră. Nu sunt necesare alte tipare.
- **Setați tipul de rată bazală temporară** (Pe pompă apăsați Act și mergeți la Basal, apoi la Temp Basal Type). Selectați Absolute (nu Percent).

## Configurare Medtronic a telefonului/AAPS

- **Nu asociați dispozitivul compatibil RileyLink din meniul Bluetooth al telefonului.** Asocierea din meniul Bluetooth al telefonului va împiedica AAPS să vadă dispozitivul compatibil RileyLink atunci când urmați instrucțiunile de mai jos.
- Dezactivați rotirea automată a ecranului pe telefon. Pe anumite dispozitive rotirea automată a ecranului determină repornirea sesiunilor Bluetooth, ceea ce ar cauza probleme pompei Medtronic. 
- Există două modalități de a configura pompa Medtronic în AAPS:

1. Utilizarea asistentului de configurare ca parte a unei noi instalări
2. În **Configurație** > **Pompă**, selectând **Medtronic**
    
    ![Configurație > Pompă, cu modulul Medtronic](../images/v4/Configuration/configuration_pump_list_3.png)
    
    După selectare, cardul **Medtronic** afișează două butoane, **Setări** și **Deschideți modulul**:
    
    ![Modulul Medtronic selectat în Configurație > Pompă](../images/v4/Pumps/medtronic_enabled.png)
    
    **Setări** deschide setările driverului Medtronic:
    
    ![Setările driverului Medtronic](../images/v4/Pumps/medtronic_settings.png)
    
    **Deschideți modulul** (sau **Gestionați** > **Pompă**) deschide ecranul pompei Medtronic. Înainte de asocierea pompei, ecranul arată astfel:
    
    ![Ecranul pompei Medtronic înainte de asociere](../images/v4/Pumps/medtronic_pump_screen.png)

Când configurați pompa Medtronic cu ajutorul asistentului de configurare, este posibil să nu puteți finaliza configurarea din cauza problemelor Bluetooth (spre exemplu nu vă puteți conecta cu succes la pompă). Dacă se întâmplă acest lucru, trebuie să selectați opțiunea pompei virtuale pentru a finaliza configurația și pentru a permite depanarea ulterioară folosind opțiunea 2.

La configurarea AAPS pentru a funcționa cu pompa dumneavoastră Medtronic, trebuie să setați următoarele elemente în **Setări** (vedeți imaginea setărilor de mai sus):

- **Număr de serie pompă**: Afișat pe spatele pompei, începe cu SN. Ar trebui să introduceți doar cele 6 numere afișate fără nici un caracter alfabetic (de exemplu 123456).
- **Tip pompă**: Modelul de pompă pe care îl folosiți (de exemplu 522). 
- **Frecvență pompă**: Există două opțiuni, în funcție de locul în care pompa a fost distribuită inițial. Vă rugăm să verificați [Întrebările frecvente](#MedtronicPump-faq) dacă nu sunteți sigur ce opțiune să selectați: 
    - pentru SUA și Canada, frecvența folosită este 916 MHz
    - pentru restul lumii (Worldwide), frecvența folosită este 868 MHz
- **Bazală maximă în pompă (U/h)**: Aceasta trebuie să corespundă setării din pompă (vedeți Configurarea pompei de mai sus). Din nou, această setare trebuie selectată cu atenție, deoarece va determina cât de mult AAPS poate livra prin rata bazală. Aceasta va stabili efectiv rata bazală temporară maximă. De exemplu, stabilirea acestei valori la de patru ori valoarea maximă a valorii bazalei standard ar permite o rată bazală temporară de 400%. Valoarea maximă permisă de pompă este de 34,9 unități pe oră.
- **Bolusul maxim în pompă (U)** (într-o oră): Aceasta trebuie să corespundă setării din pompă (vedeți Configurarea pompei de mai sus). Această setare trebuie analizată cu atenție, deoarece determină cât de mare poate fi setat bolusul de către AAPS.
- **Întârziere până la pornirea bolusului (s)**: Numărul de secunde dintre emiterea unui bolus și momentul în care comanda este trimisă efectiv la pompă. Această perioadă de timp permite utilizatorului să anuleze bolusul în cazul în care o comandă bolus este trimisă din greșeală. Nu este posibilă anularea unui bolus care a început prin AAPS. Singurul mod de a anula un bolus care a început deja este de a suspenda pompa manual, urmat de reluare.
- **Codificare Medtronic**: Stabilește unde se face codificarea Medtronic (hardware sau software). Selectarea codificării hardware (adică, efectuată de dispozitivul compatibil Rileylink) este preferată, deoarece aceasta duce la trimiterea mai multor date. Selectarea codificării Software (spre exemplu realizată de AAPS) poate ajuta în cazul în care se văd deconectări frecvente. Această setare va fi ignorată dacă aveți versiunea de firmware 0.x pe dispozitivele Rileylink.
- **Tipul bateriei (Power View)**: Pentru a determina corect nivelul rămas al bateriei ar trebui să selectați tipul de baterie AAA în uz. Atunci când o altă valoare decât vizualizarea simplă este selectată AAPS va afișa nivelul procentual al bateriei și voltajul. Sunt disponibile următoarele opțiuni:
    
    - Fără selecție (Afișare simplificată)
    - Alcalină (Afișare extinsă)
    - Litiu (Afișare extinsă)
    - NiZn (Afișare extinsă)
    - NiMH (Afișare extinsă)
- **Folosiți scanarea**: Activează scanarea Bluetooth înainte de conectarea la dispozitivele dumneavoastră compatibile Rileylink. Acest lucru ar trebui să îmbunătățească fiabilitatea conexiunii dumneavoastră la dispozitiv.

- **Afișați nivel baterie raportat de OrangeLink/EmaLink/DiaLink**: Această funcție este acceptată doar de dispozitivele link mai noi, precum EmaLink sau OrangeLink. Valoarea este afișată ca **Baterie RileyLink** pe ecranul pompei Medtronic.
- **Setați bazale temporare neutre**: În mod implicit, pompele Medtronic emit un semnal sonor la oră fixă cât timp o rată bazală temporară este activă. Activarea acestei opțiuni poate ajuta la reducerea numărului de semnale sonore auzite prin întreruperea unei bazale temporare la schimbarea orei pentru a suprima semnalul sonor.

(pairing-your-rileylink-compatible-device)=

### Asocierea dispozitivului compatibil RileyLink

Dispozitivul dumneavoastră compatibil RileyLink se asociază de pe ecranul pompei Medtronic, nu din meniul Bluetooth al telefonului:

- Deschideți ecranul pompei (**Gestionați** > **Pompă** sau **Deschideți modulul** pe cardul Medtronic din **Configurație** > **Pompă**).
- Atingeți **Asociați RileyLink**. **AAPS** caută dispozitivele compatibile RileyLink din apropiere.
- Apăsați dispozitivul dumneavoastră în listă. Când se afișează **RileyLink asociat cu succes**, apăsați **OK**.

## Ecranul pompei Medtronic

Pentru a deschide ecranul pompei Medtronic, mergeți la **Gestionați** > **Pompă**. Ecranul pompei afișează informațiile despre starea curentă a pompei, împreună cu unele acțiuni specifice Medtronic (vedeți imaginea ecranului pompei de mai sus).

- **Stare RileyLink**: Starea curentă a conexiunii dintre telefon și dispozitivul compatibil RileyLink. Ar trebui să apară permanent drept conectat. Orice altă stare poate necesita intervenția utilizatorului. 
- **Baterie RileyLink**: Nivelul actual al bateriei dispozitivului dumneavoastră EmaLink sau OrangeLink. Se afișează doar dacă **Afișați nivel baterie raportat de OrangeLink/EmaLink/DiaLink** este activat în setările Medtronic.
- **Stare pompă**: Starea curentă a conexiunii cu pompa. Deoarece pompa nu va fi conectată în mod constant, aceasta va arăta în general pictograma de somn. Există o serie de posibile alte stări, inclusiv "Trezire" când AAPS încearcă să emită o comandă sau alte posibile comenzi de pompă cum ar fi "Obțineți timpul", "Setați o rată bazală temporară", șamd.
- **Baterie**: Afișează starea bateriei pe baza valorii alese pentru **Tipul bateriei (Afișare avansată)** în setările Medtronic.
- **Ultima conexiune**: Cu cât timp în urmă a avut loc ultima conexiune reușită la pompă.
- **Ultimul Bolus**: În urmă cu cât timp a fost administrat ultimul bolus cu succes.
- **Rata bazală de bază**: Aceasta este rata bazală de bază care rulează în pompă la această oră în profilul activ.
- **Bazală temporară**: Bazala temporară administrată în prezent, care poate fi 0 unități pe oră.
- **Rezervor**: Câtă insulină este în rezervor (actualizată cel puțin o dată pe oră).
- **Erori**: Șirul de eroare în cazul în care există probleme (în principal arată dacă există eroare în configurație).

În partea de jos a ecranului există aceste butoane:

- **Reîmprospătați** este pentru reîmprospătarea stării curente a pompei. Această acțiune trebuie folosită numai dacă conexiunea a fost pierdută pentru o perioadă lungă, deoarece necesită o actualizare completă a datelor (preluare istoric, obținere/setare oră, obținere profil, obținere stare baterie etc.).
- **Asociați RileyLink**: Găsește și asociază dispozitivul dumneavoastră compatibil RileyLink (vedeți [mai sus](#pairing-your-rileylink-compatible-device)).
- **Istoric pompă**: Afișează istoricul pompei (vedeți [mai jos](#MedtronicPump-pump-history)).
- **Statistici RL**: Afișează statisticile RL (vedeți [mai jos](#MedtronicPump-rl-status-rileylink-status)).
- **Porniți și reglați** și **Resetați RileyLink**: Vedeți [Acțiuni](#medtronic-actions) mai jos.
- **Ștergeți blocajul de bolus**: Se afișează doar pentru scurt timp după un bolus, cât timp **AAPS** așteaptă ca pompa să termine administrarea lui. Atingerea lui încheie această așteptare.

(MedtronicPump-pump-history)=

## Istoric pompă

![Ecranul istoricului pompei, cu butoanele sale de filtrare](../images/Medtronic03.png)

Istoricul pompei este preluat la fiecare 5 minute și păstrat local. Se stochează doar istoricul ultimelor 24 de ore. Aceasta oferă o modalitate comodă de a vedea comportamentul pompei, dacă este nevoie. Sunt stocate doar elementele relevante pentru AAPS; nu sunt incluse funcțiile de configurare fără relevanță.

Atingeți **Istoric pompă** pe ecranul pompei pentru a-l deschide. În mod implicit este selectat **All**. Apăsați unul dintre butoanele de filtrare din partea de sus (de exemplu **Boluses**, **Basals** sau **Alarms**) pentru a afișa un singur tip de intrări.

(MedtronicPump-rl-status-rileylink-status)=

## Stare RL (Stare RileyLink)

![Stare RileyLink - Setări](../images/Medtronic04.png) ![Stare RileyLink - istoric](../images/Medtronic05.png)

Dialogul de stare RL are două file:

- **Setări**: Afișează setările dispozitivului compatibil RileyLink: adresa configurată, dispozitivul conectat, starea conexiunii, eroarea de conexiune și versiunile de firmware RileyLink. Tipul dispozitivului este întotdeauna Medtronic Pump, Modelul este modelul dumneavoastră, Numărul de serie este numărul de serie configurat, Frecvența pompei arată frecvența pe care o utilizați, iar Ultima frecvență este ultima frecvență utilizată.
- **Istoric**: Afișează istoricul comunicării; elementele cu RileyLink arată schimbările de stare ale RileyLink, iar elementele cu Medtronic arată ce comenzi au fost trimise la pompă.

(medtronic-actions)=

## Acțiuni

Când este folosit driverul Medtronic, sunt disponibile două acțiuni suplimentare pe ecranul pompei (**Gestionați** > **Pompă**):

- **Treziți și reinițializați** - În cazul în care AAPS nu s-a conectat la pompă pentru o perioadă îndelungată (ar trebui să se conecteze la fiecare 5 minute), puteți forța o reinițializare. Se va încerca contactarea pompei prin căutarea pe toate frecvențele radio posibile folosite de pompă. În cazul în care o conexiune reușită are loc, frecvența care a reușit va fi setată ca implicită. Cât timp rulează reglarea, starea RileyLink de pe ecranul pompei o arată. Dacă o reglare eșuează (de exemplu pentru că pompa era în afara razei de acțiune), **AAPS** încearcă din nou singur, la aproximativ fiecare 10 minute.
- **Resetați RileyLink** - Dacă resetați dispozitivul dumneavoastră compatibil RileyLink, poate fi nevoie să folosiți această acțiune pentru ca dispozitivul să poată fi reconfigurat (frecvență setată, tip de frecvență setat, codificare configurată).

## Note importante

### Este necesară o atenție specială în configurația Nightscout

AAPS utilizează un număr de serie pentru sincronizare și numărul de serie este expus în Nigtscout. Deoarece cunoașterea numărului de serie al unei pompe Medtronic vechi poate fi folosită pentru a controla pompa de la distanță, aveți grijă deosebită să securizați site-ul Nightscout, pentru a preveni scurgerea numărului de serie (SN) al pompei. Vedeți https://nightscout.github.io/nightscout/security/

### OpenAPS users

Utilizatorii OpenAPS ar trebui să ia aminte că AAPS cu Medtronic utilizează o abordare complet diferită față cea de la OpenAPS. Prin folosirea AAPS, principala metodă de a interacționa cu pompa este prin telefonul dumneavoastră. În utilizarea normală, probabil singura dată când este necesar să folosiți meniul pompei este la schimbarea rezervoarelor. Acest lucru este foarte diferit atunci când se utilizează OpenAPS, unde cel puțin o parte din bolus este administrată, de obicei, prin intermediul butoanelor rapide pentru bolus. În cazul în care pompa este folosită pentru a livra manual un bolus, pot apărea probleme dacă AAPS încearcă să livreze unul în același timp. În astfel de cazuri există controale care încearcă să prevină problemele, dar acest lucru trebuie evitat pe cât posibil.

### Jurnalizare

În cazul în care trebuie să depanați funcția pompei Medtronic selectați pictograma de meniu din colțul din stânga sus al ecranului, selectați Setările de Întreținere și Jurnal. Pentru depanarea oricăror probleme Medtronic, elementele Pump, PumpComm, PumpBTComm trebuie bifate.

### CGM Medtronic

CGM Medtronic nu este momentan acceptat.

### Utilizarea manuală a pompei

Trebuie să evitați bolusarea manuală sau configurarea ratelor bazale temporare direct de pe pompă. Toate aceste comenzi ar trebui trimise prin AAPS. În cazul în care se folosesc comenzi manuale, trebuie să existe o întârziere de cel puțin 3 minute între ele pentru a reduce riscul apariției oricăror probleme.

### Schimbările de fus orar, Ora de vară (DST) și Călătoriile cu pompa Medtronic și AAPS

AAPS va detecta automat modificările de fus orar și va actualiza pompa atunci când telefonul se schimbă la noua oră.

Călătoria spre est înseamnă că adăugați ore la ora curentă (de ex. de la GMT+0 la GMT+2), ceea ce nu produce probleme, deoarece nu există suprapunere (adică nu este posibil să aveți aceeași oră de două ori). Călătoria spre vest, în schimb, poate produce probleme, deoarece, practic, vă întoarceți în timp, ceea ce poate duce la date IOB incorecte.

Problemele întâlnite la călătoria spre vest sunt cunoscute dezvoltatorilor și se lucrează la o posibilă soluție. Vedeți https://github.com/andyrozman/RileyLinkAAPS/issues/145 pentru mai multe detalii. Pentru moment, vă rugăm să rețineți că această problemă poate apărea și să monitorizați cu atenție atunci când se schimbă fusele orare.

### Este GNARL este un dispozitiv complet compatibil Rileylink?

Codul GNARL acceptă pe deplin toate funcțiile folosite de driverul Medtronic în AAPS, ceea ce înseamnă că este complet compatibil. Este important să rețineți că acest lucru va necesita muncă suplimentară, deoarece va trebui să obțineți hardware compatibil și apoi să încărcați codul GNARL pe dispozitiv.

**Notă autorului:** Vă rugăm să rețineți că software-ul GNARL este încă experimental și puțin testat, și nu trebuie să fie considerat sigure pentru utilizarea RileyLink.

(MedtronicPump-faq)=

## Întrebări frecvente

(MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)=

### Ce să fac dacă pierd conexiunea la RileyLink și/sau la pompă?

Există o serie de opțiuni pentru încercarea rezolvării problemelor de conectivitate.

- Apăsați **Porniți și reglați** pe ecranul pompei (**Gestionați** > **Pompă**), așa cum este detaliat mai sus.
- Dezactivați Bluetooth de pe telefon, așteptați 10 secunde și apoi activați din nou. Acest lucru va forța dispozitivul RileyLink să se reconecteze la telefon.
- Resetați dispozitivul RileyLink. Apoi trebuie să atingeți **Resetați RileyLink** pe ecranul pompei (**Gestionați** > **Pompă**).
- Alți utilizatori consideră că următorii pași sunt eficienți în restabilirea conectivității atunci când alte metode nu au fost: 
    1. Reporniți telefonul
    2. *În timp ce* telefonul repornește reporniți dispozitivul RileyLink
    3. Deschideți AAPS și permiteți restabilirea conexiunii

### Cum să determinați ce frecvență utilizează pompa dumneavoastră

![Model pompă](../images/Medtronic06.png)

Pe spatele pompei veți găsi o linie care detaliază numărul modelului dumneavoastră, împreună cu un cod special de 3 litere. Primele două litere determină tipul de frecvență și ultimul determină culoarea. Iată valorile posibile pentru frecvență:

- NA - America de Nord (la selecția frecvenței trebuie să selectați "SUA & Canada (916 MHz)")
- CA - Canada (la selecția frecvenței trebuie să selectați "SUA & Canada (916 MHz)")
- WW - Worldwide (la selecția frecvenței trebuie să selectați „Worldwide (868 MHz)”)

(MedtronicPump-pump-unreachable)=

### Cum se remediază eroarea „pompă inaccesibilă” (pump unreachable)

Unele pompe Medtronic raportează eroarea „pompă inaccesibilă” (pump unreachable) după o actualizare **AAPS**. Pentru a o remedia, schimbați tipul de codificare:

1. Mergeți la **Configurație** > **Pompă** și atingeți **Setări** pe cardul **Medtronic**.
2. Setați **Codificare Medtronic** la **Codificare hardware 4b6b**.

## Unde să obțineți ajutor

Dezvoltarea driverului Medtronic este realizată de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).