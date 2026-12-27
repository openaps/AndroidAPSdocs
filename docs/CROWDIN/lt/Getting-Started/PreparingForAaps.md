# Pasirengimas pradėti naudoti AAPS

Sveiki. Ši dokumentacija skirta padėti žmonėms, kurie ruošiasi įdiegti ir pradėti naudoti „Android Artificial Pancreas System“ (**AAPS**).

## Kaip orientuotis dokumentacijoje

Dokumentacijos **rodyklę** ir jos struktūros paaiškinimą rasite [čia](../index.md). Ją taip pat galite atidaryti paspaudę **AAPS** simbolį dokumentacijos viršuje kairėje. Ten rasite įvairių dokumentacijos skyrių paskirties apžvalgą. Dokumentacijoje taip pat galite naršyti naudodami šio puslapio kairėje esančias antraštes. Galiausiai tiesiai po **AAPS** simboliu yra patogi paieškos funkcija.

Siekiame, kad būtų lengva suprasti tiek **AAPS** galimybes, tiek jos ribas. Skyrę laiko dokumentacijai skaityti galite nusivilti sužinoję, kad neturite suderinamos insulino pompos ar NGJ arba kad **AAPS** funkcijos skiriasi nuo tų, kurių tikėjotės.

Daug su patirtimi susijusių **AAPS** dokumentacijos detalių tampa aiškesnės, kai iš tikrųjų naudojate **AAPS** realiuoju laiku. Kaip sunku išmokti sporto vien skaitant taisykles, taip ir saugiai naudojant **AAPS** reikia ir išmokti pagrindines taisykles, ir pradėjus naudoti **AAPS** suprasti, kaip jas geriausiai taikyti.

(preparing-safety-first)=

## Saugumas – svarbiausia
„Didelė galia reiškia didelę atsakomybę…“

### Techninis saugumas
**AAPS** turi daug saugos funkcijų. Šios funkcijos taiko apribojimus, kurie panaikinami palaipsniui, kai įveikiate [mokymo etapus](../SettingUpAaps/CompletingTheObjectives.md). Juose tikrinami konkretūs parametrai ir atsakoma į klausimus su keliais atsakymų variantais. **AAPS** funkcijos atrakinamos sėkmingai įveikus mokymo etapus. Šis procesas leidžia naudotojui saugiai, etapais pereiti nuo atviro ciklo prie uždaro ir kartu susipažinti su įvairiomis **AAPS** funkcijomis.

[Mokymo etapai](../SettingUpAaps/CompletingTheObjectives.md) sukurti tam, kad kuo geriau supažindintų su **AAPS**. Juos kuriant atsižvelgta į dažnas klaidas ir bendras tendencijas, kurias **AAPS** kūrėjai pastebėjo tarp naujų naudotojų. Klaidų gali pasitaikyti, kai pradedančiajam trūksta patirties, jis pernelyg skuba pradėti naudoti **AAPS** arba praleidžia svarbius dalykus. [Mokymo etapai](../SettingUpAaps/CompletingTheObjectives.md) padeda sumažinti šias problemas.

### Medicininis saugumas
```{admonition} Avoid permanent and painful damage to your eyes and nerves
:class: danger
Sparčiai gerinant gliukozės kiekio kraujyje kontrolę ir mažinant HbA1c, patariama būti atsargiems 
```

Svarbus saugumo aspektas: **staigus HbA1c sumažėjimas ir gliukozės kontrolės pagerėjimas žmonėms, kurių gliukozės kiekis ilgą laiką buvo padidėjęs, gali sukelti negrįžtamą žalą**. Daugelis diabetu sergančių žmonių to nežino, ir ne visi sveikatos priežiūros specialistai apie šią problemą informuoja savo pacientus.

Ši žala gali apimti **regėjimo praradimą ir negrįžtamą neuropatiją (skausmą)**. Šios žalos galima išvengti mažinant vidutinį gliukozės kiekį lėčiau. Jei jūsų HbA1c šiuo metu padidėjęs ir pereinate prie **AAPS** (ar kitos uždaro ciklo sistemos), _prašome_ prieš pradedant aptarti šią galimą riziką su jus prižiūrinčiais medikais ir su jais sutarti, per kiek laiko palaipsniui mažinsite saugias tikslines gliukozės reikšmes. Pradžioje **AAPS** galite lengvai nustatyti aukštesnes tikslines gliukozės reikšmes (šiuo metu didžiausia pasirenkama reikšmė yra 11,1 mmol/l, bet prireikus taip pat galite naudoti sąmoningai silpną profilį), o bėgant mėnesiams tikslinę reikšmę mažinti.

#### Kaip greitai galiu sumažinti HbA1c nerizikuodamas patirti negrįžtamos žalos?

Viename retrospektyviajame 76 pacientų [tyrime](https://pubmed.ncbi.nlm.nih.gov/1464975/) nustatyta, kad retinopatijos progresavimo rizika padidėjo 1,6, 2,4 ir 3,8 karto, jei HbA1c per 6 mėnesių laikotarpį sumažėjo atitinkamai 1 %, 2 % arba 3 %. Tyrėjai siūlė, kad **„HbA1c reikšmės sumažėjimas per bet kurį 6 mėnesių laikotarpį turėtų būti mažesnis nei 2 %, kad būtų išvengta retinopatijos progresavimo....Pernelyg greitas sumažėjimas pradėjus kontroliuoti glikemiją gali smarkiai arba laikinai pasunkinti retinopatijos progresavimą.“**

Atkreipkite dėmesį. Jei HbA1c matuojamas kitais vienetais (mmol/mol, o ne %), HbA1c skaičiuoklę rasite paspaudę [čia](https://www.diabetes.co.uk/hba1c-units-converter.html).

Kitame retrospektyviajame 954 pacientų [vertinime](https://academic.oup.com/brain/article/138/1/43/337923) tyrėjai pažymėjo:

**„HbA1c sumažėjus 2–3 procentiniais punktais per 3 mėnesius, absoliuti gydymo sukeltos diabetinės neuropatijos rizika buvo 20 %. HbA1c sumažėjus >4 procentiniais punktais per 3 mėnesius, absoliuti gydymo sukeltos diabetinės neuropatijos rizika viršijo 80 %.“**

Šio darbo [komentare](https://academic.oup.com/brain/article/138/1/2/340563) pritarta, kad, siekiant išvengti komplikacijų, **tikslas turėtų būti sumažinti A1c <2 % per 3 mėnesius.** Kitas šios temos apžvalgas galite skaityti [čia](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6587545/pdf/DOM-21-454.pdf) ir [čia](https://www.mdpi.com/1999-4923/15/7/1791).

Paprastai pripažįstama, kad _naujai_ diagnozuoto 1 tipo diabeto atveju (kai HbA1c diagnozės metu, prieš pradedant gydymą insulinu, dažnai būna labai didelis) HbA1c, atrodo, galima sparčiai sumažinti iškart po diagnozės, nepatiriant šios rizikos tokiu pat mastu, nes gliukozės kiekis kraujyje nebuvo padidėjęs taip ilgai. Vis dėlto tai turėtumėte aptarti su savo gydytoju.

(PreparingForAaps-no-sglt-2-inhibitors)=
### Nevartokite SGLT-2 inhibitorių

```{admonition} NO SGLT-2 inhibitors
:class: danger
SGLT-2 inhibitoriai, dar vadinami gliflozinais, slopina pakartotinį gliukozės įsiurbimą inkstuose. Gliflozinai nenuspėjamai mažina gliukozės kiekį kraujyje, todėl jų PRIVALOTE NEVARTOTI, kai naudojate uždaro ciklo sistemą, tokią kaip AAPS! Kiltų didelė ketoacidozės ir (arba) hipoglikemijos rizika! Ypač pavojinga derinti šiuos vaistus su sistema, kuri mažina valandinę bazę, kad padidintų gliukozės kiekį kraujyje. 

Trumpai:
- **1 pavyzdys: hipoglikemijos rizika**
>Per pietus naudodami **AAPS** suleidžiate bolusą, apskaičiuotą 45 g angliavandenių. Problema ta, kad inhibitoriai priverčia organizmą pašalinti dalį angliavandenių, o AAPS apie tai nežino. Todėl organizme lieka per daug insulino, palyginti su įsisavintais angliavandeniais, ir ištinka hipoglikemija.

- **2 pavyzdys: ketoacidozės rizika**
>Inhibitoriai fone pašalina dalį angliavandenių, todėl jūsų KG sumažėja. **AAPS** automatiškai nurodys pompai sumažinti tiekiamo insulino kiekį, įskaitant valandinę bazę. Laikui bėgant jūsų KG gali išlikti žemiau tikslinės reikšmės tiek, kad organizmui pritrūks foninio insulino angliavandeniams įsisavinti, ir išsivystys ketoacidozė. Paprastai 1 tipo diabetu sergantiems žmonėms ketoacidozė išsivysto sugedus pompai. Tada telefone suveiktų įspėjimai, o aukšta KG būtų pastebima. Tačiau gliflozinų pavojus tas, kad AAPS nerodytų jokių įspėjimų, nes pompa veikia, o KG gali išlikti tikslinėse ribose.

Įprasti SGLT-2 inhibitorių prekiniai pavadinimai: Invokana, Farxiga, Jardiance, Glyxambi, Synjardy, Steglatro, Xigduo XR ir kiti.
```


### Pagrindiniai AAPS ciklo naudojimo principai

Prieš naudojant **AAPS** būtina suprasti pagrindinius ciklo veikimo principus ir sąvokas. Tam skirkite laiko **AAPS** dokumentacijai skaityti ir mokymo etapams įveikti. Jie padeda sukurti tvirtą pagrindą saugiai ir veiksmingai naudoti **AAPS**. Iš pradžių **AAPS** dokumentacijos kiekis gali atrodyti didžiulis, bet būkite kantrūs ir pasitikėkite procesu — tinkamai pasirengę pasieksite tikslą!

Kaip greitai pažengsite, priklauso nuo žmogaus, tačiau žinokite, kad visi mokymo etapai paprastai įveikiami per 6–9 savaites. Daugelis žmonių pradeda kurti, diegti ir konfigūruoti **AAPS** gerokai prieš pradėdami ją naudoti. Tam sistemoje yra „Virtuali pompa“. Ją galima naudoti per pirmuosius mokymo etapus ir susipažinti su **AAPS**, iš tikrųjų netiekiant insulino. Toliau pateiktas išsamus laiko planas. Atkreipkite dėmesį, kad pasiekus 7 **AAPS** mokymo etapą ciklas jau yra uždaras. Vėlesni mokymo etapai prideda papildomų funkcijų, pavyzdžiui, **SMB** ir **automatizacijas**. Kai kuriems naudotojams jos naudingos, bet pagrindiniam **AAPS** veikimui nebūtinos.

Norint sėkmingai naudoti **AAPS**, reikia aktyviai dalyvauti, analizuoti KG duomenis ir būti pasirengus keisti **AAPS** nustatymus, kad pagerintumėte rezultatus. Beveik neįmanoma išmokti sporto vien skaitant jo taisykles. Tas pats galioja ir **AAPS**.

#### Numatykite, kad ruošiant ir paleidžiant sistemą gali kilti nedidelių problemų ir viskas gali užtrukti

Pradėdami naudoti **AAPS**, galite susidurti su sunkumais užtikrinant visų ciklo komponentų (ir galimų sekėjų) tarpusavio ryšį bei tikslinant nustatymus. Kai kuriuos nesklandumus galima išspręsti tik pradėjus naudoti **AAPS** kasdien, tačiau daug pagalbos rasite Facebook grupėje ir Discord. Planuokite atitinkamai ir trikčių paieškai bei šalinimui pasirinkite tinkamą laiką, pavyzdžiui, ramų savaitgalio rytą (t. y. ne vėlai vakare, ne kai esate pavargę ir ne prieš svarbų susitikimą ar kelionę).

#### Technologijų suderinamumas

**AAPS** suderinama tik su tam tikromis insulino pompomis, NGJ ir telefonais, o kai kurios technologijos ne visose šalyse prieinamos. Kad nepatirtumėte nusivylimo ar susierzinimo, perskaitykite skyrius apie [NGJ](../Getting-Started/CompatiblesCgms.md), [pompas](../Getting-Started/CompatiblePumps.md) ir [telefonus](../Getting-Started/Phones.md).

#### Programėlės kūrimo trukmė ir perėjimas prie visiško ciklo naudojimo

**AAPS** programėlės kūrimo trukmė priklauso nuo jūsų žinių ir techninių gebėjimų. Patirties neturintiems naudotojams sukurti **AAPS** paprastai gali užtrukti iki pusdienio ar visos dienos (padedant bendruomenei). Įgiję daugiau patirties, naujesnes **AAPS** versijas sukursite gerokai greičiau.

Kelios šios dokumentacijos dalys padės jums sukurti programėlę:

- [AAPS kūrimo](../SettingUpAaps/BuildingAaps.md) puslapyje žingsnis po žingsnio paaiškinama, kaip sukurti programėlę ir įdiegti ją telefone;

- [DUK](../UsefulLinks/FAQ.md) atsako į dažnus klausimus ir paaiškina klaidas, su kuriomis greičiausiai susidursite; o

- [Bendrojo trikčių šalinimo](../GettingHelp/GeneralTroubleshooting.md) puslapyje pagal temas surinkti dažniausių problemų sprendimai.

Kiek užtruks pasiekti uždarą ciklą, priklauso nuo žmogaus. Apytikris laikas iki visiškai uždaro **AAPS** ciklo nurodytas [toliau](#preparing-how-long-will-it-take).


#### Raktų saugykla (keystore) & konfigūracijos nustatymų eksporto failas

„Keystore“ (.jks failas) yra slaptažodžiu užšifruotas failas, unikalus jūsų **AAPS** kopijai. Jūsų Android telefonas jį naudoja, kad niekas kitas negalėtų atnaujinti jūsų kopijos be raktų saugyklos. Trumpai tariant, kurdami **AAPS** turėtumėte:

1.  Laikykite savo raktų saugyklos failą (.jks failą, naudojamą programėlei pasirašyti) saugioje vietoje;

2.  Užsirašyti raktų saugyklos failo slaptažodį.

Kaip išsaugoti raktų saugyklą, priklauso nuo pasirinkto kūrimo būdo:

- **Kūrimas naudojant „Android Studio“ (kompiuteryje)**: raktų saugykla sukuriama kuriant programėlę. Kur ją išsaugoti, nurodyta skyriuje [Generate signed APK](#Building-APK-generate-signed-apk).
- **AAPS Builder**: išsaugokite atsarginį failą `aaps-keystore.jks`, kurį sąrankos puslapis pasiūlė kuriant raktą, taip pat jo slaptažodį ir aliasą. Jei įkėlėte savo raktų saugyklą, išsaugokite tą failą.
- **Kūrimas naršyklėje naudojant fork**: norėdami atsisiųsti kopiją į savo „Google Drive“, naudokite tam skirtą darbo eigą (workflow) [Export keystore](#ci-keystore-export).

Taip galėsite naudoti tą patį raktų saugyklos failą kiekvieną kartą kurdami atnaujintą **AAPS** versiją. Vidutiniškai **AAPS** reikės atnaujinti 2 kartus per metus.

Be to, **AAPS** leidžia [eksportuoti visus konfigūracijos nustatymus](../Maintenance/ExportImportSettings.md). Taip galėsite saugiai atkurti sistemą su kuo mažiau trikdžių, kai keičiate telefoną, atnaujinate ar iš naujo įdiegiate programėlę. 

#### Trikčių šalinimas

Jei dėl ko nors nesate tikri, drąsiai kreipkitės į AAPS bendruomenę — kvailų klausimų nebūna! Klausimus kviečiami užduoti visi naudotojai, nepriklausomai nuo patirties. Kadangi **AAPS** naudotojų yra daug, atsakymų į klausimus paprastai sulaukiama greitai.

##### [klauskite AAPS Facebook grupėje](https://www.facebook.com/groups/AndroidAPSUsers/)

##### [klauskite AAPS Discord kanale](https://discord.gg/4fQUWHZ4Mw)





#### [Kur gauti pagalbos](../GettingHelp/WhereCanIGetHelp.md)?

Šiame skyriuje naujiems naudotojams pateikiamos nuorodos į pagalbos šaltinius, įskaitant bendruomenę. Ją sudaro ir nauji, ir patyrę naudotojai, kurie gali atsakyti į klausimus ir padėti įveikti įprastus AAPS naudojimo sunkumus.

#### [Skyrius sveikatos priežiūros specialistams](../UsefulLinks/ClinicianGuideToAaps.md)

Tai [skyrius gydymo specialistams](../UsefulLinks/ClinicianGuideToAaps.md), norintiems daugiau sužinoti apie AAPS ir atvirojo kodo dirbtinės kasos technologiją. Įvade taip pat pateikiami patarimai, [kaip pasikalbėti su savo gydymo komanda](#introduction-how-can-i-approach-discussing-aaps-with-my-clinical-team).

## Ką kursime ir įdiegsime?

Šioje schemoje apžvelgiami pagrindiniai **AAPS** sistemos komponentai (ir aparatinė, ir programinė įranga):

![preparing_overview](../images/preparing_images/AAPS_preparing_overview_01.png)


Be trijų pagrindinių aparatinės įrangos komponentų (telefono, pompos, gliukozės jutiklio), dar reikia: 1) **AAPS** programėlės 2) ataskaitų serverio ir 3) nuolatinio gliukozės jutiklio (NGJ) programėlės

### 1) Android telefono programėlė: **AAPS**

**AAPS** yra programėlė, veikianti „Android“ išmaniuosiuose telefonuose & įrenginiuose. Patys sukursite **AAPS** programėlę (apk failą) pagal nuoseklų vadovą: atsisiųsite **AAPS** pirminį kodą iš GitHub, įdiegsite kompiuteryje reikiamas programas (Android Studio, GitHub desktop) ir sukursite savo **AAPS** programėlės kopiją. Tada perkelsite **AAPS** programėlę į savo išmanųjį telefoną (el. paštu, USB kabeliu _ir kt._) ir ją įdiegsite.

### 2) Ataskaitų serveris: Nightscout (Tidepool*)

Kad galėtumėte visapusiškai naudotis **AAPS**, turite sukonfigūruoti Nightscout serverį. Galite [tai padaryti patys](https://nightscout.github.io/nightscout/new_user/#free-diy) arba už nedidelį mokestį užsisakyti [administruojamą Nightscout paslaugą](https://nightscout.github.io/#nightscout-as-a-service), kuri bus paruošta jums. Nightscout laikui bėgant kaupia duomenis iš **AAPS** ir gali rengti išsamias ataskaitas, susiejančias NGJ bei insulino duomenų tendencijas. Vaiką prižiūrintys žmonės taip pat gali per Nightscout nuotoliniu būdu bendrauti su **AAPS** programėle ir prižiūrėti vaiko diabeto valdymą. Šios nuotolinio ryšio funkcijos apima gliukozės ir insulino lygio stebėjimą realiuoju laiku, nuotolinį insulino bolusų suleidimą (tekstinėmis žinutėmis) ir pranešimus apie valgymą. Bandymas vertinti diabeto kontrolę atskirai žiūrint NGJ ir pompos duomenis primena automobilį su aklu vairuotoju, kuriam keleivis apibūdina vaizdą. Vietoj Nightscout taip pat galima naudoti Tidepool.

### 3) NGJ jutiklio programėlė

Priklausomai nuo gliukozės jutiklio / NGJ, reikės suderinamos programėlės, kuri priimtų gliukozės rodmenis ir siųstų juos į **AAPS**. Skirtingi variantai pateikti toliau. Daugiau informacijos rasite skyriuje [Suderinami NGJ](../Getting-Started/CompatiblesCgms.md):

![dexcom_options](../images/preparing_images/AAPS_connectivity_Dex_02.png) ![libre_options](../images/preparing_images/AAPSconnectivity_libre.png) ![eversense_options](../images/preparing_images/AAPS_connectivity_eversense.png)

### **AAPS** sistemos priežiūra

Tiek **Nightscout**, tiek **AAPS** reikia atnaujinti maždaug kartą per metus, kai išleidžiamos patobulintos versijos. Kai kuriais atvejais atnaujinimą galima atidėti, kitais jis primygtinai rekomenduojamas arba laikomas būtinu dėl saugumo. Apie šiuos atnaujinimus bus pranešama Facebook grupėse ir Discord serveriuose. Versijų pastabose bus aiškiai nurodyta, kuris atvejis taikomas. Atnaujinimo metu tikriausiai daug žmonių užduos panašius į jūsų klausimus, tad sulauksite pagalbos atnaujindami.

(preparing-how-long-will-it-take)=
## Kiek užtruks viską parengti?

Kaip minėta anksčiau, **AAPS** naudojimas labiau primena kelionę, kuriai reikia skirti savo laiko. Tai nėra vienkartinis parengimas. Šiuo metu numatoma, kad **AAPS** programėlės kūrimas, **AAPS** ir **NGJ** programinės įrangos diegimas bei konfigūravimas ir perėjimas nuo atviro ciklo prie hibridinio uždaro ciklo su **AAPS** iš viso užtrunka maždaug 4–6 mėnesius. Todėl rekomenduojama kuo greičiau imtis **AAPS** programėlės kūrimo ir pirmųjų mokymo etapų, net jei vis dar naudojate kitą insulino tiekimo sistemą (iki 5 mokymo etapo galite naudoti virtualią pompą).

Kai kuriuose mokymo etapuose reikia palaukti nustatytą dienų skaičių, kad įsitikintumėte, jog suprantate naują funkciją. Šio laukimo laiko apeiti neįmanoma. Šie mažiausi laukimo laikai nustatyti jūsų pačių saugumui.

Apytikslė trukmė:

| Užduotys                                                                     |               Apytikslė trukmė               |
| ---------------------------------------------------------------------------- |:--------------------------------------------:|
| Pradinis dokumentacijos skaitymas                                            |                  1-2 dienos                  |
| GitHub konfigūravimas, kad būtų galima kurti programėlę naršyklėje           |                 1-4 valandos                 |
| Ataskaitų serverio paruošimas                                                |                    1 val.                    |
| NGJ programėlės diegimas (xDrip, BYODA, …)                                   |                    1 val.                    |
| Pradinis NGJ → xDrip → AAPS konfigūravimas                                   |                    1 val.                    |
| Pradinis AAPS → pompa konfigūravimas                                         |                    1 val.                    |
| AAPS → Nightscout/Tidepool konfigūravimas (tik ataskaitoms)                  |                    1 val.                    |
| Pasirinktinai: Nightscout ↔ **AAPS** & NSFollowers konfigūravimas            |                    1 val.                    |
| 1 mokymo etapas: vizualizacijos ir stebėjimo nustatymas                      |                    1 val.                    |
| 2 mokymo etapas: Išmokite valdyti AAPS                                       |                  2 valandos                  |
| 3 mokymo etapas: Pasitikrinkite žinias                                       |                 Iki 14 dienų                 |
| 4 mokymo etapas: Aktyvuojamas atviras ciklas                                 |             Mažiausiai 7 dienos              |
| 5 mokymo etapas: supraskite savo atvirą ciklą                                |                   7 dienos                   |
| 6 mokymo etapas: pradėkite uždaryti ciklą (Stabdymas esant žemai glikemijai) |    Mažiausiai 5, ne daugiau kaip 14 dienų    |
| 7 mokymo etapas: uždaro ciklo derinimas                                      | Mažiausiai 1 diena, ne daugiau kaip 7 dienos |
| 8 mokymo etapas: koreguokite valandinę bazę ir santykius, įjunkite Autosens  |    Mažiausiai 7, ne daugiau kaip 14 dienų    |
| 9 mokymo etapas: supermikroboluso (SMB) įjungimas                            |             Mažiausiai 28 dienos             |
| 10 mokymo etapas: Automatizacija                                             |             Mažiausiai 28 dienos             |

Net kai jau visapusiškai naudojate **AAPS**, vis tiek reikės reguliariai tikslinti nustatymus, kad pagerintumėte bendrą diabeto valdymą.

## Reikalavimai

### Medicininiai aspektai

Be medicininių įspėjimų [saugumo skyriuje](#preparing-safety-first), skiriasi ir parametrai, priklausantys nuo to, kokį insuliną naudojate pompoje.

#### Insulino pasirinkimas

**AAPS** skaičiavimai grindžiami 100 V/ml insulino koncentracija (tokia pati kaip standartinė pompos koncentracija). Insuliną nustatote skiltyje **Valdymas → Insulino nustatymai**: įveskite **Pikas** ir **IVT** reikšmes arba naudokite **Įkelti piko reikšmę iš**, kad būtų įrašytas vieno iš ruošinių standartinis piko laikas:

- **Novorapid** (taip pat Humalog ir NovoLog)
- **Fiasp**
- **Lyumjev**

Patyrę naudotojai gali tiesiogiai įvesti bet kokį piko laiką (nuo 35 iki 120 minučių), pavyzdžiui, kai naudojamas insulinų mišinys. Žr. [Insulino nustatymai](#Config-Builder-insulin).


### Techniniai aspektai

Šia dokumentacija siekiama kuo labiau sumažinti techninių žinių poreikį. **AAPS** programėlę galima sukurti keliais būdais. Jų apžvalgą rasite puslapyje [AAPS kūrimas](../SettingUpAaps/BuildingAaps.md):

- **Kūrimas naršyklėje** (rekomenduojama): sukurkite programėlę tiesiai išmaniajame telefone naudodami „GitHub Actions“. Kompiuterio ar „Android Studio“ nereikia. Naudojant [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) reikia tik GitHub paskyros: programėlę atsisiunčiate tiesiai iš GitHub. Fork metodui taip pat reikia Google paskyros programėlei išsaugoti Google Drive.
- **Kūrimas naudojant „Android Studio“**: sukurkite programėlę kompiuteryje naudodami „Android Studio“. Šį būdą dažniausiai renkasi kūrėjai, ketinantys keisti kodą.
- **Kūrimas komandų eilute**: naudotojams, kurie nori kurti programėlę vietoje, neįdiegdami „Android Studio“.

Be programėlės kūrimo, taip pat turite sukonfigūruoti ataskaitų serverį bei kelias „Android“ telefono programėles ir įgyti diabeto valdymo žinių. Tai pasiekiama žengiant po vieną žingsnį, turint kantrybės ir padedant **AAPS** bendruomenei. Jei jau mokate naršyti internete ir tvarkyti savo „Gmail“ laiškus, sukurti **AAPS** programėlę yra įveikiama užduotis. Neskubėkite.

### Išmanieji telefonai

#### AAPS ir Android versijos

Dabartinei **AAPS** versijai (4.0) reikalingas išmanusis telefonas su Google **Android 12.0 arba naujesne versija**. Jei svarstote pirkti naują telefoną, pirmenybę teikite Android 16 (pagal 2026 m. sausio informaciją).<br/> Saugumo sumetimais naudotojams primygtinai rekomenduojama naudoti naujausią **AAPS** programėlės versiją. Tačiau naudotojams, negalintiems naudoti įrenginio su Android 12.0 ar naujesne versija, vis dar prieinamos ankstesnės **AAPS** versijos, suderinamos su senesnėmis Android versijomis. Žr. [versijų pastabas](#maintenance-android-version-aaps-version).

#### Išmaniojo telefono modelio pasirinkimas
Konkretus perkamas modelis priklauso nuo norimų funkcijų. [Telefonų puslapyje](../Getting-Started/Phones.md) rasite rekomendacijų ir naudotojų atsiliepimų apie veikiančius įrangos derinius.

Naudotojams rekomenduojama nuolat atnaujinti telefono Android versiją, įskaitant saugos naujinimus. Tačiau jei tik pradedate naudoti **AAPS** arba nesate technikos specialistas, galite atidėti telefono atnaujinimą, kol kiti naudotojai tai padarys ir įvairiuose mūsų forumuose patvirtins, kad atnaujinti saugu.

```{admonition} Delaying Samsung phone updates
:class: warning
Deja, Samsung yra žinoma tuo, kad priverstinai atnaujina savo telefonus, o tai gali sukelti Bluetooth ryšio problemų. Norėdami išjungti šiuos priverstinius atnaujinimus, telefone turite įjungti kūrėjo režimą („developer mode“):

1. Eikite į **Nustatymai** > **Apie telefoną** > **Programinės įrangos informacija**, tada kelis kartus palieskite **Versijos numeris** (Build number), kol bus patvirtinta, kad kūrėjo režimas atrakintas.
2. Grįžkite į pagrindinį meniu **Nustatymai** (Settings). Jame turėtų atsirasti naujas meniu punktas **Kūrėjo parinktys** (Developer options).
3. Atidarykite **Kūrėjo parinktys**, suraskite **Automatiniai sistemos naujiniai** (Auto system update) ir šią parinktį išjunkite.
```

```{admonition} Google Play Protect potential issue
:class: warning
Buvo keli pranešimai, kad Google Play Protect kiekvieną rytą be aiškios priežasties išjungia **AAPS**. Jei taip nutinka, eikite į Google Play parinktis ir išjunkite **Google Play Protect**. Tai paliečia ne visus telefonų modelius ir ne visas Android versijas.
```

```{admonition} Android developer verification
:class: note
Nuo 2026 m. rugsėjo Google palaipsniui diegia [Android kūrėjų tapatybės patikrinimą](#android-developer-verification), kuris keičia, kaip savarankiškai sukurta programėlė įdiegiama telefone. Tai neturi įtakos **AAPS** kūrimui, o nemokami įdiegimo būdai lieka prieinami. Daugiau informacijos rasite susietame puslapyje.
```

