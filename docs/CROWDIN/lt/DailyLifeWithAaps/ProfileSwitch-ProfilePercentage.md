# Profilio keitimas ir profilio procentas

Šiame skyriuje paaiškinama, kas yra **profilio keitimas** ir **profilio procentas**. Kaip sukurti **profilį**, sužinosite puslapyje [Jūsų AAPS profilis](#your-aaps-profile-create-and-edit-profiles).

Pradėdami naudoti **AAPS**, turėsite sukurti **profilį**, suprasti, kaip atlikti **profilio keitimą**, ir sužinoti, kaip **profilio procentas** veikia **AAPS**. **Profilio keitimas** ar **profilio procentas** gali būti ypač naudingi:

- menstruacijų ciklo metu – **Automatizacijoje** galima nustatyti procentinį **profilio** pakeitimą, kad **AAPS** atsižvelgtų į skirtingus hormoninio ciklo etapus ir numatomą atsparumą insulinui.

- fizinio aktyvumo metu – **Automatizacijoje** galima nustatyti procentinį **profilio** pakeitimą, kad būtų sumažintas bazinio insulino tiekimas.

- dirbantiesiems naktį arba pamainomis – **profilyje** galima perstumti laiką, pakeičiant **profilyje** nurodytą valandų skaičių pagal tai, kiek vėliau ar anksčiau naudotojas eina miegoti arba keliasi.

Kodėl verta naudoti **profilio procentą**, o ne laikiną valandinę bazę? Kad pakeitimas būtų veiksmingesnis, **profilio procentas** proporcingai sumažina arba padidina valandinę bazę, JIF ir IA. Tai padeda **AAPS** subalansuotai apskaičiuoti naudotojui skiriamą insuliną. Vien sumažinus valandinę bazę **AAPS** **profilyje** naudos gali būti mažai, jei algoritmas ir toliau taiko tuos pačius JIF ir IA santykius.

(ProfileSwitch-change-percentage)=

## Keisti profilio procentą pagrindiniame ekrane

Turite turėti bent vieną išsaugotą **profilį**. **Profilio procentas** visada taikomas per **profilio keitimą**: dar kartą aktyvuojate **profilį**, šįkart nurodydami procentą.

```{admonition} Pereinate iš AAPS 3? :class: note Ilgai paspaudus profilio pavadinimą, profilio keitimo dialogas nebeatsidaro. **Bakstelėkite** profilio pavadinimą, tada apačioje dešinėje esantį apvalų **▶** mygtuką: atsidarys tie patys nustatymai (procentas, trukmė, laikinas tikslas „Sportas“).

    <br />1. Pagrindiniame ekrane **bakstelėkite profilio pavadinimą** (šalia žvaigždutės piktogramos). Atsidarys [profilio ekranas](#ProfileSwitch-manage-v4) su veikiančio **profilio** kortele, pažymėta **AKTYVUS**.
    
       ![Bakstelėkite profilio pavadinimą pagrindiniame ekrane, kad atidarytumėte profilio ekraną](../images/v4/Profiles/ProfileSwitch2.png)
    
    2. Jei norite palikti tą patį **profilį**, palikite pasirinktą kortelę **AKTYVUS**. Jei tuo pačiu metu norite pakeisti **profilį**, perbraukite iki kitos kortelės.
    3. Apačioje dešinėje bakstelėkite apvalų **▶** mygtuką (**Aktyvuoti**). Atsidarys ekranas **Aktyvuoti**.
    4. Lauke **Procentais** nustatykite reikšmę mygtukais **−** / **+** (po 5 %) arba įrašykite ją (nuo 30 iki 250 %). Lauke iš pradžių visada rodoma **100 %**: jis nerodo dabar taikomo procento. Pavyzdžiui, įrašykite **80**, kad insulino būtų 20 % mažiau, arba **120**, kad jo būtų 20 % daugiau.
    5. Lauke **Trukmė** nustatykite laiką minutėmis:
       * **0** palieka naują procentą galioti, kol dar kartą atliksite **profilio keitimą**;
       * bet kuri kita reikšmė nutraukia pakeitimą po nurodyto laiko, ir **AAPS** grįžta prie anksčiau veikusio **profilio**.
    
       ![Ekrane Aktyvuoti nustatyta 80 % 60 minučių](../images/v4/Profiles/profile_activate_percentage.png)
    
    6. Ekrano apačioje bakstelėkite **▶ Aktyvuoti**. Patikrinkite suvestinę dialoge **Profilio keitimas** ir bakstelėkite **OK**.
    
       ![Patvirtinimo dialogas – profilis, procentas ir trukmė](../images/v4/Profiles/profile_activate_confirm.png)
    
    Grįžus į pagrindinį ekraną, prie profilio pavadinimo rodomas procentas ir likęs laikas, pavyzdžiui, *Normal (80%) (59')*. Kol vyksta ribotos trukmės profilio keitimas, pavadinimas būna geltonas. Žvaigždutė gliukozės grafike žymi šį profilio keitimą. Žr. [pagrindinį ekraną](#aaps-screens-profile--target).
    
    ![Pagrindinis ekranas, kai taikomas 80 % profilio keitimas](../images/v4/Profiles/profile_switch_running.png)
    
    Jei norite **grįžti prie 100 %** anksčiau, pakartokite veiksmus: lauke **Procentais** palikite 100, o lauke **Trukmė** – 0.
    
    ```{admonition} Procentai vienu bakstelėjimu
    :class: tip
    Jei dažnai naudojate tą patį procentą (sportuodami, sirgdami), pridėkite [profilio spartųjį mygtuką](#profile-shortcuts) į QuickLaunch įrankių juostą arba sukurkite [scenarijų](Scenes.md). Abu būdai vienu bakstelėjimu pritaiko profilį su iš anksto nustatytu procentu ir trukme.
    

(ProfileSwitch-manage-v4)=

## Profilių tvarkymas ir aktyvavimas (Valdymas → Profilis)

**AAPS** v4 profiliai tvarkomi ir aktyvuojami ekrane **Valdymas** (apatinėje naršymo juostoje) → **Profilis** (*„Tvarkyti ir aktyvuoti profilius“*).

Profilio ekrane jūsų profiliai rodomi kaip **perbraukiama kortelių karuselė**. Veikiančio profilio kortelė pažymėta **AKTYVUS**; joje rodoma paros valandinės bazės suma (pvz., *∑ 30,15 V*). Po pasirinkta kortele matote to profilio duomenis – **insulino** tipą ir **IA**, **JIF**, **bazės** bei **tikslo** grafikus su diagramomis.

Kai veikia laikinas profilio keitimas, kortelėje **AKTYVUS** virš eigos juostos rodomas jo procentas, laiko perstūmimas ir likęs laikas, pavyzdžiui, *110% +2 h · 2 h 40 min*. Abu atnaujinami kas 30 sekundžių. Tada žemiau esantys duomenys rodomi dviem stulpeliais: profilio reikšmės mėlynai, o naudojamos reikšmės su procentu – raudonai.

![Profilio ekranas – profilių karuselė, duomenys ir veiksmų juosta](../images/v4/Profiles/profile_manage.png)

Apačioje yra **pasirinktam** profiliui skirti mygtukai **➕ Pridėti**, **✏️ Redaguoti**, **⧉ Klonuoti** ir **Ištrinti**, o dešinėje – apvalus mygtukas **▶ Aktyvuoti**. Kaip redaktoriuje užpildyti keturis tvarkaraščius (IA / JIF / BAZ / TIKSLAS), žr. [Profilių kūrimas ir redagavimas](#your-aaps-profile-create-and-edit-profiles).

**⧉ Klonuoti** naudoja dviejų kvadratų piktogramą, dažnai reiškiančią *kopijavimą*, tačiau čia nieko įklijuoti nereikia: kopija sukuriama vienu veiksmu. Patvirtinkite *Klonuoti profilį „Normal“?*, ir naujas profilis pavadinimu *Normal kopija* (arba *Normal kopija 2*, jei toks pavadinimas jau naudojamas) pridedamas karuselės gale ir pasirenkamas – jį galima iš karto **✏️ Redaguoti** (ten galite jį ir pervadinti). Tai nėra tas pats, kas ankstesnio **profilio keitimo** klonavimas iš terapijos istorijos: tada sukuriamas naujas profilis, *kuriam jau pritaikytas procentas ir laiko perstūmimas*. Žr. [Išsaugoti profilio keitimą vėlesniam naudojimui](#ProfileSwitch-keep-for-later).

(ProfileSwitch-read-only-mode)= **Matote tik mygtuką ▶ Aktyvuoti?** Jūsų nustatymai apsaugoti, todėl ekranas atidaromas tik skaitymo režimu. Viršutinėje juostoje bakstelėkite **✏️ pieštuko** piktogramą ir įveskite nustatymų slaptažodį. Žr. [Nustatymų apsauga dabar užrakina ir valdymo ekranus](#v4changes-read-only-management).

### Profilių eilės keitimas

Jei turite daugiau nei vieną profilį, galite pakeisti jų eilę karuselėje: viršutinėje juostoje bakstelėkite **Keisti tvarką** piktogramą (⇅, dvi aukštyn ir žemyn nukreiptos rodyklės). Vietoj puslapio indikatoriaus pasirodo **◀ / ▶ perkėlimo mygtukai** ir *vietos / bendro skaičiaus* rodmuo. Perkelkite centre esančią kortelę į ankstesnę ar vėlesnę vietą, tada patvirtinkite **✓** (arba atmeskite pakeitimą **✕**). Nauja eilė išsaugoma tik ją patvirtinus.

![Eilės keitimo režimas – perkėlimo mygtukai ir vietos rodmuo](../images/v4/Profiles/profile_reorder.png)

### Profilio aktyvavimas

Pasirinkite profilį ir bakstelėkite **▶ Aktyvuoti**. Ekrane **Aktyvuoti** galite pasirinkti, kaip taikyti **profilio keitimą**:

![Ekranas Aktyvuoti – procentas, trukmė, laiko perstūmimas, laikas](../images/v4/Profiles/profile_activate.png)

- **Procentais** (30–250 %, kiekvieną kartą pradedama nuo 100 %) – proporcingai pakeičia visą profilį. 100 % palieka profilį nepakeistą; pavyzdžiui, 70 % sumažina valandinę bazę ir apskaičiuotą insulino dozę (tiek maisto bolusus, tiek korekcijas) 30 %. Tai nekeičia jūsų gliukozės tikslų ar angliavandenių įsisavinimo. Išsamų poveikį žr. [Profilio procentas](#ProfileSwitch-profile-percentage).
- **Trukmė** (0–10080 minučių, t. y. iki 7 dienų) – kiek laiko galioja profilio keitimas. **0 = neribota trukmė** (kol atliksite kitą profilio keitimą); pasibaigus nenulinei trukmei grąžinamas ankstesnis profilis.
- **Laikinas tikslas / Sportas** – rodoma tik tada, kai nurodote reikšmę lauke **Trukmė**, o lauke **Procentais** pasirenkate mažesnę nei 100 % reikšmę. Įjunkite šią parinktį, kad tai pačiai trukmei taip pat būtų pradėtas [laikinas tikslas „Sportas“](#TempTargets-activity-temp-target), kaip prieš mankštą.
- **Laiko perstūmimas** – rodoma *0h*; bakstelėkite **Keisti**, kad perkeltumėte tvarkaraštį pirmyn arba atgal iki 23 valandų (naudinga dirbant pamainomis ar keliaujant). Žr. [Laiko perstūmimas](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile).
- **Pakartotinai naudoti** – rodoma, kai vykdomas profilio keitimas turi kitokį nei 100 % procentą arba laiko perstūmimą, pavyzdžiui, **Pakartotinai naudoti 80% 0h**. Bakstelėkite šį mygtuką, kad būtų įrašytas tas pats procentas ir laiko perstūmimas, pavyzdžiui, norėdami pratęsti netrukus pasibaigsiantį profilio keitimą.
    
    ![Mygtukas Pakartotinai naudoti, kai vykdomas 80 % profilio keitimas](../images/v4/Profiles/profile_activate_reuse.png)

- **Laikas** – numatytoji reikšmė *Dabar*. Galite pasirinkti kitą laiką, ne daugiau kaip 24 valandomis prieš dabartinį laiką arba po jo. Ateičiai nustatytas profilio keitimas prasideda pasirinktu laiku; kartu nustatytas laikinas tikslas „Sportas“ taip pat prasideda tuo laiku.
    
    ![Profilio keitimo laiko pasirinkimas](../images/v4/Profiles/profile_activate_time_picker.png)

- **Pastabos** rodomos tik įjungus [Dialoguose rodyti pastabas](#Preferences-show-notes-field-in-treatments-dialogs).

Jei pasirinktu procentu apskaičiuota valandinė bazė nesuderinama su jūsų pompa, viršuje pasirodo įspėjimas, o **▶ Aktyvuoti** lieka išjungtas: pasirinkite kitą procentą.

Bakstelėkite **▶ Aktyvuoti**, tada patvirtinimo dialoge – **OK**. Veikiančio profilio kortelė tada pažymima žyma **AKTYVUS**.

```{admonition} Pompa gali apvalinti valandinę bazę :class: note Kiekviena pompa valandinę bazę gali tiekti tik savo žingsniais (pavyzdžiui, po 0,05 V/val.), todėl ji apvalina jūsų **profilio** valandinę bazę. Tada **AAPS** naudoja valandinę bazę, kurią pompa iš tikrųjų tiekia, todėl AIO ir BPD lieka teisingi. Jei per parą pompa tiekia šiek tiek daugiau arba mažiau insulino nei nurodyta jūsų **profilyje**, pranešimas *„Bazės profilis pompoje atnaujintas“* parodo skirtumą, pavyzdžiui, *„per parą suleis 10,00 V vietoj 10,12 V“*.

Jei pompa praneša valandinę bazę, kuri labai skiriasi nuo jūsų **profilio**, **AAPS** palieka **profilio** valandinę bazę ir paprašo patikrinti valandinę bazę pompoje.

    <br />```{admonition} Su procentu ir laiko perstūmimu vieno profilio pakanka daugeliui situacijų
    :class: note
    Užuot kūrę daug panašių profilių, turėkite vieną pagrindinį profilį ir pasikartojančioms situacijoms (ligai, sportui, kelionėms) taikykite kitokį **procentą** arba **laiko perstūmimą**. Būtent tai automatizuoja [scenarijai](Scenes.md).
    

Profilį galima pakeisti ne tik šiame ekrane. Tą patį profilio keitimą taip pat galima pradėti **Wear OS laikrodžiu**, susietu **klientu** (žr. [Pagrindinio įrenginio ↔ kliento valdymas](../RemoteFeatures/ClientMasterControl.md)), **[scenarijumi](Scenes.md)** arba **Automatizacijos** taisykle.

Kol veikia [scenarijus](Scenes.md), profilis priklauso scenarijui: profilio keitimas atmetamas, kol scenarijus nesibaigs. Norėdami pakeisti procentą, pakeiskite jį scenarijuje – žr. [Veikiančio scenarijaus keitimas](#scenes-change-running).

(ProfileSwitch-profile-percentage)=

## Profilio procentas

Svarbu suprasti pagrindines **profilio procento** ypatybes. Padidinus arba sumažinus **profilio keitimo** procentą, tuo pačiu procentu padidinamos arba sumažinamos **profilyje** nustatytos reikšmės.

Pavyzdžiui, **profilio keitimas** į 130 % (tai reiškia, kad naudotojas yra 30 % atsparesnis insulinui) nurodys **AAPS**:

- **padidinti** valandinę bazę 30 %; 
- **sumažinti** **JIF**, padalijant jį iš 1,3;
- **sumažinti** **IA**, padalijant jį iš 1,3.

Atminkite: mažesnis **JIF** arba **IA** reiškia stipresnį santykį ir didesnį suleidžiamo insulino kiekį. Nauji **AAPS** naudotojai gali lengvai to nepastebėti.

Pasirinkus **AAPS** perskaičiuoja numatytąją valandinę bazę, o **AAPS** (atviru arba uždaru ciklu) toliau veikia pagal pasirinktą procentinį **profilį**.

**Profilio** procento poveikis apibendrintas toliau pateiktoje lentelėje:

| Profilio keitimo  
procentas |     Poveikis     |     IA  
g/V      | Pavyzdys  
15 g |          JIF  
mmol/l/V  
mg/dL/V          | V sumažinti  
2 mmol/l  
40 mg/dL |
|:----------------------------:|:----------------:|:-----------------:|:---------------:|:------------------------------------------:|:---------------------------------:|
|             90 %             |    Silpnesnis    | 5/0,9  
=**5,55** |      2,7 V      | 2,2/0,9  
=**2,4**  
  
40/0,9  
=**44,4** |               0,8 V               |
|          **100 %**           | **Standartinis** |       **5**       |     **3 V**     |                **2,2  
40**                |             **0,9** V             |
|            130 %             |    Stipresnis    | 5/1,3  
=**3,85** |      3,9 V      | 2,2/1,3  
=**1,7**  
  
40/1,3  
=**30,8** |               1,2 V               |

(ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)=

## Procentinio paros profilio laiko perstūmimas

Naudotojo **profilyje** nustatytas „laiko perstūmimas“ pastumia **profilio** nustatymus paros cikle („cirkadiniame ritme“) per įvestą valandų skaičių. Tai gali būti naudinga:

- **dirbantiesiems naktį arba pamainomis**: dirbant naktinėmis pamainomis, **profilyje** pakeiskite valandų skaičių pagal tai, kiek vėliau ar anksčiau naudotojas eis miegoti arba kelsis; 
- **keliaujant per laiko juostas**; arba
- **1 tipo diabetu sergantiems vaikams**, kurių **profilyje** atsižvelgiama į pastovų miego laiką ir atsparumą insulinui. Jei numatoma, kad vaikas eis miegoti vėliau, jį prižiūrintis asmuo gali perstumti vaiko **profilio** laiką, kad **AAPS** naudotojo nustatytu laiku reaguotų į atsparumą insulinui.

Svarbu nustatyti, kurios valandos **profilio** nustatymai pakeis dabartiniam laikui taikomus nustatymus. Šis laikas turi būti perkeltas x valandomis. Todėl atkreipkite dėmesį į toliau pateiktame pavyzdyje nurodytas kryptis:

- Dabartinis laikas: 12:00
- **Teigiamas** laiko perstūmimas 
    - 2:00 **+10 h** -> 12:00
    - Dėl teigiamo laiko perstūmimo vietoje nustatymų, kurie paprastai taikomi 12:00, bus naudojami 2:00 nustatymai.
- **Neigiamas** laiko perstūmimas 
    - 22:00 **-10 h** -> 12:00
    - Dėl neigiamo laiko perstūmimo vietoje nustatymų, kurie paprastai taikomi 12:00, bus naudojami 22:00 nustatymai.

![Profilio keitimo laiko perstūmimo kryptys](../images/v4/Profiles/ProfileSwitch_PlusMinus2.png)

Toks **profilio** momentinių kopijų darymas leidžia daug tiksliau apskaičiuoti praeitį ir sekti **profilio** pakeitimus.

(ProfileSwitch-keep-for-later)=

## Išsaugoti profilio keitimą vėlesniam naudojimui

Atlikę profilio keitimą su procentu ir (arba) laiko perstūmimu, galite šį laikiną profilį nukopijuoti į naują profilį.

Tam atidarykite meniu (☰) → **Terapija** ir pereikite į skirtuką **Profilio keitimas**; žr. [Klonuoti profilio keitimą į naują profilį](#your-aaps-profile-clone-profile-switch).