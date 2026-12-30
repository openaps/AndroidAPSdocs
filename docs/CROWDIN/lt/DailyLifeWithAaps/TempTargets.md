# Laikini tikslai

## Kokie yra laikini tikslai ir kaip juos naudoti bei nustatyti?

**Laikinas tikslas** (trumpiau **LT**) yra **AAPS** funkcija, leidžianti pakeisti [**KG** tikslinį intervalą](#profile-glucose-targets) planuojamai veiklai. Tai pasiekiama **AAPS** keičiant naudotojui tiekiamą insulino kiekį.

Gliukozės tikslas, ypač trumpalaikis (trunkantis mažiau nei 4 valandas), nebūtinai turi būti *tikroji reikšmė*, kurią tikitės ar norite pasiekti. Jis gali padėti nurodyti **AAPS** veikti daugiau ar mažiau agresyviai, kartu išlaikant gliukozės kiekį tiksliniame intervale.

Laikinuosius tikslus galima nustatyti šiame intervale:

|                    | Laikinas tikslas         |
| ------------------ | ------------------------ |
| Mažiausia reikšmė  | 4 mmol/l arba 72 mg/dL   |
| Didžiausia reikšmė | 10 mmol/l arba 180 mg/dL |

**AAPS** turi tris įtaisytuosius **laikino tikslo** ruošinius: sportui (**Sportas**), valgymui (**Netrukus valgysiu**) ir numatomai hipoglikemijai (**Hipo**). Juos rasite ekrane **Laikinas tikslas** (**Valdymas** → **Laikinas tikslas**), kurį taip pat galite atidaryti tiesiog bakstelėję **tikslo ženklelį** pagrindiniame ekrane.

Pasirinkdami **laikiną tikslą** **AAPS**, naudotojai turėtų realistiškai vertinti galimus rezultatus. Ar pavyks pasiekti norimą **KG** tikslą, priklauso nuo daugelio veiksnių: naudotojo **AAPS** nustatymų patikimumo, bendros **KG** kontrolės, **AIO**, jautrumo ir atsparumo insulinui, fizinio krūvio intensyvumo ir kitų veiksnių.

Norimam **KG** tikslui pasiekti naudojant **laikiną tikslą** gali prireikti maždaug 30 minučių ar ilgiau. **AAPS** negali pasiekti **KG** tikslo iš karto. Rinkdamiesi **laikiną tikslą**, naudotojai turėtų tai prisiminti.

Toliau trumpai aprašomos **laikino tikslo „Sportas“**, **laikino tikslo „Netrukus valgysiu“** ir **laikino tikslo „Hipo“** ypatybės. Pateiktos reikšmės yra numatytosios – kiekvieną ruošinį galite [pritaikyti](#TempTargets-change-preset-defaults) savo poreikiams.

### LT – Sportas

![LT sportas](../images/v4/TempTarget/TempTarget2.png)

**KG tikslas (numatytasis ruošinys, keičiamas)**

AAPS 1 val. 30 min. sieks 140 mg/dL arba 7,8 mmol/l tikslo

**Ką dar naudotojai gali norėti įvertinti renkantis**:

Priklausomai nuo **KG** lygio, **AAPS** „sumažins“ insulino tiekimą, kad pasiektų **KG** tikslą. Jei **KG** tikslas nėra intervale (t. y. yra aukščiau už naudotojo **profilyje** pasirinktą **KG** tikslą), **AAPS** gali palikti valandinę bazę įjungtą.

Uždaro ciklo režimu **SMB**:

- *gali būti* išjungti (plačiau aptariama toliau); ir (arba)
- valandinė bazė gali būti įjungta, jei **AAPS** rodo neigiamą **AIO**, arba < 0.

Naudotojai taip pat gali apsvarstyti:

- šį **LT** *pasirinkti* 1–2 valandas prieš planuojamą sportą, kad AIO būtų mažesnis (tinkamas šio LT laikas kiekvienam žmogui skiriasi); ir
- planuojamos veiklos laikui *pasirinkti* laikiną profilį (sumažintą), kad **AIO** būtų mažesnis;
- *užtikrinti*, kad **LT** būtų *išjungtas* netrukus prieš sportą, nes **AIO** jau sumažėjęs, o kai kuriems naudotojams po sporto **KG** greitai pakyla.

### LT – Netrukus valgysiu

![LT Netrukus valgysiu](../images/v4/TempTarget/TempTarget1.png)

**KG tikslas (numatytasis ruošinys, keičiamas)**

AAPS 45 minutes sieks 90 mg/dL arba 5,0 mmol/l tikslo

**Ką dar naudotojai gali norėti įvertinti renkantis**:

Uždaro ciklo režimu **SMB**:

- liks įjungti; ir (arba)
- priklausomai nuo naudotojo **profilio** nustatymų, taip pat gali būti įjungta valandinė bazė.

Priklausomai nuo **KG** lygio, **AAPS** „padidins“ insulino tiekimą neviršydama naudotojo **AAPS** nustatymų ribų, kad pasiektų norimą **KG** tikslą.

### LT – Hipo

![LT Hipo](../images/v4/TempTarget/TempTarget3.png)

**KG tikslas (numatytasis ruošinys, keičiamas)**

AAPS 1 valandą sieks 160 mg/dL arba 8,9 mmol/l tikslo

**Ką dar naudotojai gali norėti įvertinti renkantis**:

Uždaro ciklo režimu **SMB**:

- *gali būti* išjungti (plačiau aptariama toliau); ir (arba)
- valandinė bazė gali būti įjungta, jei **AAPS** rodo neigiamą **AIO**, arba < 0.

(TempTargets-manage-v4)=

## Laikinų tikslų nustatymas ir tvarkymas (Valdymas → Laikinas tikslas)

**AAPS** v4 laikino tikslo **ruošinius** tvarkote ir laikiną tikslą pradedate ekrane **Valdymas** (apatinė navigacija) → **Laikinas tikslas** (*„Tvarkyti ir nustatyti laikinus tikslus“*).

![Laikino tikslo ekranas – ruošinių karuselė, redaktorius ir veiksmų juosta](../images/v4/TempTarget/tt_management.png)

Ekraną sudaro trys dalys:

1. **Ruošinių karuselė** (viršuje) – braukite per laikino tikslo ruošinius. Kiekvienoje kortelėje rodomas ruošinio **pavadinimas**, **tikslas** ir **trukmė**; dabar vykdomas laikinas tikslas paryškintas.
2. **Redaktorius** (viduryje) – **Laikinas tikslas** ir **Trukmė**, kurie bus iš tikrųjų taikomi, taip pat **Aktyvavimas** (data ir laikas).
3. **Veiksmų juosta** (apačioje) – mygtukai **➕ Pridėti**, **Ištrinti** ir **▶ Aktyvuoti**.

Pasirinkus ruošinio kortelę, jos **tikslas** ir **trukmė** įkeliami į redaktorių.

```{note}
**Įtaisytieji ir individualūs ruošiniai**

Įtaisytieji ruošiniai – **Netrukus valgysiu**, **Sportas** ir **Hipo** – visada yra ir jų **negalima ištrinti** (tačiau jų reikšmes galima pakeisti ir išsaugoti). Savo sukurtus **individualius** ruošinius galite laisvai redaguoti arba ištrinti.
```

### Laikino tikslo aktyvavimas

Perbraukite iki norimo ruošinio (jo reikšmės įkeliamos į redaktorių), jei reikia, redaktoriuje pakoreguokite **tikslą** / **trukmę**, tada bakstelėkite **▶ Aktyvuoti**. Prieš pradedant parodomas patvirtinimas su tiksliu tikslu, trukme ir priežastimi:

![Aktyvavimo patvirtinimas](../images/v4/TempTarget/TempTarget8.png)

Patvirtinus laikinas tikslas prasideda iškart (arba lauke **Aktyvavimas** pasirinktu laiku) ir galioja nustatytą **trukmę**.

```{important}
**Skaičių pakeitimas galioja vieną kartą – ruošinio nekeičia**

Redaktoriuje pateiktas **tikslas** ir **trukmė** yra reikšmės, kurias **Aktyvuoti** naudos *dabar*. Juos pakeitus, pakeitimas yra **laikinas**: jis galioja tik šiam aktyvavimui ir **nepakeičia išsaugoto ruošinio**. Taip galite vienam kartui pakoreguoti ir aktyvuoti laikiną tikslą (pavyzdžiui, šiandien aktyvuoti *Sportas* su šiek tiek kitokiu tikslu), visam laikui nepakeisdami ruošinio.
```

### Ruošinio pakeitimų išsaugojimas

Jei *norite* išsaugoti pakeistą reikšmę, bakstelėkite **Išsaugoti**: kai redaktoriaus reikšmės skiriasi nuo pasirinkto ruošinio, viršutinėje įrankių juostoje pasirodo **Išsaugoti** piktograma. Bakstelėjus ją, dabartinės **tikslo** ir **trukmės** reikšmės (o individualių ruošinių atveju – ir pavadinimas) išsaugomos pasirinktame ruošinyje. Įtaisytųjų ruošinių veiksmų juostoje taip pat pasirodo mygtukas **Grąžinti pradines reikšmes** (↺): jis grąžina numatytąsias ruošinio reikšmes.

![Laikino tikslo ekranas su Išsaugoti piktograma ir mygtuku Grąžinti pradines reikšmes](../images/v4/TempTarget/tt_preset_save_revert.png)

Trumpai:

- **Aktyvuoti** → naudoti reikšmes **vieną kartą** (ruošinys nepakinta).
- **Išsaugoti** → nustatyti reikšmes kaip **naująsias numatytąsias** ruošinio reikšmes.

Norėdami grąžinti įtaisytojo ruošinio pradines reikšmes, pasirinkite jį ir bakstelėkite **↺ Grąžinti pradines reikšmes**. Šis mygtukas veiksmų juostoje rodomas tik tada, kai **įtaisytojo** ruošinio reikšmės skiriasi nuo gamyklinių. Jis grąžina pradines ruošinio **tikslo** ir **trukmės** reikšmes.

### Ruošinių pridėjimas ir šalinimas

- **➕ Pridėti** – iš dabartinių redaktoriaus reikšmių sukurkite **naują individualų ruošinį**. Karuselėje pasirodo nauja kortelė.
- **Ištrinti** – pašalinkite pasirinktą **individualų** ruošinį. Įtaisytųjų ruošinių (*Netrukus valgysiu*, *Sportas*, *Hipo*) ištrinti negalima.

Kai turite bent du **individualius** ruošinius, galite pakeisti jų tvarką karuselėje: viršutinėje juostoje bakstelėkite **Keisti tvarką** piktogramą (⇅), perkelkite vidurinę kortelę **◀ / ▶ perkėlimo mygtukais** ir patvirtinkite paspausdami **✓**. Įtaisytieji ruošiniai lieka savo vietose – perkelti galima tik individualius ruošinius. (Valdikliai atrodo taip pat, kaip [keičiant profilių tvarką](ProfileSwitch-ProfilePercentage.md).)

Jūsų ruošiniai yra sinchronizuojamos konfigūracijos dalis, todėl jie bendrinami jūsų pagrindiniame įrenginyje ir su juo susietuose klientuose.

### Kiti būdai nustatyti laikiną tikslą

Laikiną tikslą galima nustatyti ir neatidarius šio ekrano:

- naudojant **LT jungiklius lange Angliavandeniai** – žr. [toliau](#TempTargets-carbs-dialog),
- naudojant **ruošinio mygtuką [QuickLaunch įrankių juostoje](QuickLaunch.md)** – parinkties *Konfigūruoti QuickLaunch* kategorijoje *Laikino tikslo ruošiniai* kiekvienam jūsų ruošiniui yra mygtukas, kuriuo jį paleisite vienu bakstelėjimu,
- iš **Wear OS laikrodžio**: [Pasirinkimų sąraše Laikinas tikslas](#WearOsSmartwatch-temp-target-picker) rodomi visi jūsų ruošiniai, o [plytelėje Laikinas tikslas](#WearOsSmartwatch-wear-os-tiles) yra dažniausiai naudojamų ruošinių mygtukai,
- iš susieto **kliento** – žr. [Pagrindinio įrenginio ↔ kliento valdymas](../RemoteFeatures/ClientMasterControl.md),
- kaip **[scenarijaus](Scenes.md)** dalį (veiksmas *Laikinas tikslas*) arba
- naudojant taisyklę skiltyje **Automatizacija** (veiksmai *Pradėti laikiną tikslą* / *Sustabdyti laikiną tikslą*).

Kol veikia [scenarijus](Scenes.md), laikinas tikslas priklauso scenarijui: naujas laikinas tikslas atmetamas visais šiais būdais, išskyrus laikiną tikslą **Hipo**. Vietoj to pakeiskite tikslą scenarijuje – žr. [Ko negalima keisti, kol veikia scenarijus](#scenes-locks).

* * *

(TempTargets-where-can-i-select-a-temp-target)=

## Kur galiu pasirinkti laikiną tikslą?

Greičiausias būdas – bakstelėti **tikslo ženklelį** pagrindiniame ekrane (jame rodomas dabartinis tikslo intervalas):

![Tikslo ženklelis pagrindiniame ekrane](../images/v4/TempTarget/TempTarget6.png)

Taip atidaromas pirmiau aprašytas ekranas **Laikinas tikslas** – perbraukite iki norimo ruošinio ir bakstelėkite **▶ Aktyvuoti**. Tą patį ekraną taip pat galite atidaryti pasirinkę **Valdymas** → **Laikinas tikslas**.

(TempTargets-carbs-dialog)=

Įvesdami angliavandenius, ekrano **Laikinas tikslas** galite visai neatidaryti: lango **Angliavandeniai** (**Terapija** → **Angliavandeniai**) viršuje yra jungikliai **Pradėti Hipo LT**, **Pradėti Netrukus valgysiu LT** ir **Pradėti Sporto LT**. Įjunkite vieną iš jų – atitinkamas ruošinys bus aktyvuotas kartu su angliavandenių įrašu:

![LT jungikliai lange Angliavandeniai](../images/v4/TempTarget/TempTarget5.png)

```{note}
**Automatinis Hipo LT**

Jei atidarote **langą Angliavandeniai**, kai jūsų gliukozė žemesnė nei 72 mg/dL (4 mmol/l), **AAPS** už jus iš anksto įjungia jungiklį **Pradėti Hipo LT** (nebent jau veikia aukštesnis laikinas tikslas, kurio likęs laikas ilgesnis).
```

(TempTargets-change-preset-defaults)=

## Kur galiu pakeisti numatytąjį laikiną tikslą ir pritaikyti jį savo poreikiams?

Kiekvieno ruošinio **tikslą** ir **trukmę** galima redaguoti tiesiogiai ekrane **Laikinas tikslas** – atskiro nustatymų įrašo tam nebėra:

1. Atidarykite ekraną **Laikinas tikslas** (bakstelėkite tikslo ženklelį arba pasirinkite **Valdymas** → **Laikinas tikslas**).
2. Perbraukite iki ruošinio, kurį norite pakeisti.
3. Redaktoriuje pakeiskite lauko **Laikinas tikslas** ir (arba) lauko **Trukmė** reikšmes.
4. Bakstelėkite viršutinėje įrankių juostoje pasirodžiusią **Išsaugoti** piktogramą.

![Ruošinio redagavimas – piktograma „Išsaugoti“ įrankių juostoje ir mygtukas „Grąžinti pradines reikšmes“ veiksmų juostoje](../images/v4/TempTarget/TempTarget7.png)

Kai redaktoriaus reikšmės skiriasi nuo įtaisytojo ruošinio gamyklinių reikšmių, veiksmų juostoje taip pat rodomas mygtukas **↺ Grąžinti pradines reikšmes**. Bakstelėkite jį, kad atkurtumėte pradinį ruošinio tikslą ir trukmę.

## Kaip atšaukti laikiną tikslą?

Kol laikinas tikslas aktyvus, pagrindinio ekrano tikslo ženklelyje rodomas tikslas ir likęs laikas. Bakstelėkite jį – ekrane **Laikinas tikslas** aktyvus ruošinys pažymėtas **AKTYVUS**, o apačioje esančios įrankių juostos gale, iškart į kairę nuo mygtuko **▶ Aktyvuoti**, rodomas raudonas mygtukas **✗ Atšaukti**. Bakstelėkite jį ir patvirtinkite:

![Aktyvaus laikino tikslo atšaukimas](../images/v4/TempTarget/TempTarget9.png)

Aktyvų laikiną tikslą taip pat galima sustabdyti iš **Wear OS laikrodžio**, susieto **kliento** arba naudojant taisyklę skiltyje **Automatizacija** (*Sustabdyti laikiną tikslą*).

(TempTargets-hypo-temp-target)=

## Laikinas tikslas „Hipo“

**Laikinas tikslas „Hipo“** leidžia **AAPS** mažinti insulino tiekimą, kad naudotojas išvengtų mažo gliukozės kiekio kraujyje. Jei naudotojas numato, kad jo **KG** sumažės, paprastai **AAPS** turėtų tai suvaldyti, tačiau daug kas priklauso nuo naudotojo **AAPS** nustatymų stabilumo. **Laikinas tikslas „Hipo“** leidžia iš anksto sureaguoti į numatomą gliukozės sumažėjimą ir nurodyti **AAPS** tiekti mažiau insulino.

Kartais suvalgius angliavandenių hipoglikemijai gydyti naudotojo **KG** gali greitai padidėti, o **AAPS** į šį greitą **KG** kilimą reaguos skirdama **SMB**.

Kai kurie naudotojai nenori, kad naudojant **laikiną tikslą „Hipo“** būtų skiriami **SMB**. Tai daroma išjungiant *„Naudoti SMB esant aukštesniam laikinam gliukozės tikslui“* skiltyje **Nustatymai** → **OpenAPS SMB** (žr. toliau):

- Pažengusiems, 9 mokymo etapas: naudotojas gali įjungti *„Aukštas laikinas tikslas padidina JIF“* **laikiniems tikslams**, kurie yra 100 mg/dL (5,6 mmol/l) ar aukštesni, naudojant OpenAPS SMB – tada **AAPS** bus jautresnė.

- Pažengusiems, 9 mokymo etapas: naudotojas gali išjungti *„Naudoti SMB esant aukštesniam laikinam gliukozės tikslui“*. Tada, net jei **AAPS** rodo AAO > 0, įjungta „Naudoti SMB esant žemesniam laikinam gliukozės tikslui“ arba „Naudoti SMB visada“ ir aktyvus OpenAPS SMB, **AAPS** neskirs SMB, kol aktyvūs aukšti laikini tikslai.

Pastaba: jei atidarote **langą Angliavandeniai**, kai jūsų gliukozė kraujyje žemesnė nei 72 mg/dL arba 4 mmol/l, **AAPS** automatiškai iš anksto įjungia jungiklį **Pradėti Hipo LT**.

(TempTargets-activity-temp-target)=

## Laikinas tikslas „Sportas“

Prieš fizinį krūvį ir jo metu naudotojui gali reikėti aukštesnio tikslo, kad būtų išvengta hipoglikemijos.

Kad naudoti **laikiną tikslą „Sportas“** būtų paprasčiau, naudotojas gali nustatyti numatytąjį **laikiną tikslą „Sportas“**, kuris mažina insulino tiekimą, kad **KG** padidėtų, sulėtėtų **KG** mažėjimas ir būtų išvengta hipoglikemijos.

Naujiems **AAPS** naudotojams gali tekti eksperimentuoti ir individualiai pritaikyti numatytuosius **laikino tikslo „Sportas“** nustatymus, kad ši funkcija jiems veiktų geriausiai. Fizinio krūvio metu stabilios glikemijos kontrolė kiekvienam žmogui skiriasi. Taip pat žr. [DUK skyrių apie sportą](#FAQ-sports).

Kai kurie naudotojai taip pat mieliau aktyvuoja **profilio keitimą** (sumažintą profilį < 100 %, kad **AAPS** tiektų mažiau insulino) prieš įjungdami **laikiną tikslą „Sportas“** ir kol jis aktyvus. Abu galite pradėti vienu žingsniu: pagrindiniame ekrane bakstelėkite profilio pavadinimą, bakstelėkite apvalų mygtuką **▶**, nustatykite **Procentais** mažiau nei 100 % ir **Trukmę**, tada įjunkite **Laikinas tikslas / Sportas**. Žr. [Profilio procento keitimas](#ProfileSwitch-change-percentage).

Pažengusiems, 9 mokymo etapas: naudotojai gali įjungti *„Aukštas laikinas tikslas padidina JIF“* **laikiniems tikslams**, kurie yra 100 mg/dL (5,6 mmol/l) ar aukštesni, naudojant OpenAPS **SMB**. 99 mg/dL (5,5 mmol/l) tikslas yra įprastas tikslas – nei aukštas, nei žemas. Tada **AAPS** yra jautresnė.

Be to, jei *„Naudoti SMB esant aukštesniam laikinam gliukozės tikslui“* išjungta, **AAPS** neskirs **SMB**, net jei AAO > 0, įjungta *„Naudoti SMB esant žemesniam laikinam gliukozės tikslui“* arba *„Naudoti SMB visada“* ir aktyvus OpenAPS **SMB**.

(TempTargets-eating-soon-temp-target)=

## Laikinas tikslas „Netrukus valgysiu“

**Laikinas tikslas „Netrukus valgysiu“** gali padėti pamažu sumažinti **KG** ir užtikrinti, kad prieš valgį būtų pakankamai **AIO**.

Tai gali būti svarbi priemonė naudotojams, kurie nesileidžia išankstinio boluso, tačiau **laikino tikslo „Netrukus valgysiu“** veiksmingumas priklausys nuo daugelio veiksnių: naudotojo nustatymų, ar jis laikosi mažai angliavandenių turinčios dietos ir ar naudoja greito veikimo insuliną (pvz., Fiasp ar Lyumjev), kad išankstinio boluso nereikėtų. Paprastai, kol naudotojai nėra įgiję patirties su **AAPS**, naudodami **laikiną tikslą „Netrukus valgysiu“** jie turėtų tikėtis, kad reikės suleisti bolusą prieš valgį. Tai ypač svarbu, jei racione daug angliavandenių.

Daugiau apie „Netrukus valgysiu“ režimą galite perskaityti straipsnyje ['How to do “eating soon” mode'](https://diyps.org/2015/03/26/how-to-do-eating-soon-mode-diyps-lessons-learned/) (anglų k.) arba [čia](https://diyps.org/tag/eating-soon-mode/).

Pažengusiems, [9 mokymo etapas](#objectives-objective9): jei naudojate OpenAPS SMB ir įjungtas nustatymas *„Žemas laikinas tikslas sumažina JIF“*, **AAPS** veikia šiek tiek agresyviau. Šiai parinkčiai reikia, kad **laikinas tikslas** būtų 98 mg/dL (5,4 mmol/l) ar žemesnis.

## Kaip išjungti SMB, kai aktyvus laikinas tikslas?

Norėdami tai padaryti, atidarykite **Nustatymai** → **OpenAPS SMB** ir išjunkite *„Naudoti SMB esant aukštesniam laikinam gliukozės tikslui“*.

![Nustatymas „Naudoti SMB esant aukštesniam laikinam gliukozės tikslui“](../images/v4/TempTarget/TempTargetSMB.png)

Taip **AAPS** neskirs **SMB**, net jei AAO > 0, įjungta *„Naudoti SMB esant žemesniam laikinam gliukozės tikslui“* arba *„Naudoti SMB visada“* ir aktyvus OpenAPS SMB.