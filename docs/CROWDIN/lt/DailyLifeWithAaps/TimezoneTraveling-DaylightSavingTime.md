# Laiko juostos keitimas ir vasaros laikas

Pasikeitus telefono laiko juostai, **AAPS** maždaug po 10 sekundžių iš naujo perskaičiuoja praeities **AIO**, valandinę bazę ir jautrumą. Kol tai vyksta, grafikai ir reikšmės pagrindiniame ekrane gali atsinaujinti ne iš karto.

(timezone-traveling-with-pumps)=

## Laiko juostos keitimas naudojant Omnipod Dash

* Atnaujinkite pompos būseną: **Valdymas → Pompa**
* Laikinai pasirinkite kitą **profilį**, tada vėl pasirinkite ankstesnį arba norimą **profilį**

## Laiko juostos keitimas naudojant DanaR, korėjietišką DanaR

Laiko juostos keitimas telefone nesukelia problemų, nes pompa nenaudoja istorijos

(timezone-traveling-danarv2-danars)=

## Laiko juostos keitimas naudojant DanaRv2, DanaRS, Dana-i

Naudojant šias pompas reikia būti ypač atsargiems, nes **AAPS** naudoja pompos istoriją, tačiau pompos įrašuose nėra laiko juostos žymos. **Tai reiškia, kad pakeitus telefono laiko juostą, įrašai bus nuskaityti priskiriant kitą laiko juostą ir bus dubliuoti.**

Kad to išvengtumėte, yra du būdai:

### 1 variantas: namų laiko išlaikymas ir profilio laiko perstūmimas

* Telefono nustatymuose išjunkite „Automatic date and time“ (laiko juostos keitimas rankiniu būdu).

* Visą kelionę telefone turi likti įprastas jūsų namų laikas.

* Perstumkite **profilio** laiką pagal namų ir kelionės tikslo laiko skirtumą.
   
   * Bakstelėkite **profilio** pavadinimą pagrindiniame ekrane, kad atidarytumėte [Profilio ekraną](#ProfileSwitch-manage-v4)
   * Pasirinkite savo **profilį** ir bakstelėkite **▶ Aktyvuoti**
   * Nustatykite '**Laiko perstūmimas**' pagal kelionės tikslą ir bakstelėkite **Aktyvuoti**.
   
   ![Profilio keitimas su laiko perstūmimu](../images/v4/Profiles/ProfileSwitchTimeShift2.png)
   
   * pvz., Viena -> Niujorkas: **Profilio keitimas** +6 valandos
   * pvz., Viena -> Sidnėjus: **Profilio keitimas** -8 valandos

### 2 variantas: pompos istorijos ištrynimas

* Telefono nustatymuose išjunkite 'Automatic date and time' (laiko juostos keitimas rankiniu būdu)

Išlipę iš lėktuvo:

* išjunkite pompą
* pakeiskite laiko juostą telefone
* išjunkite telefoną, įjunkite pompą
* ištrinkite pompos istoriją
* pakeiskite pompos laiką
* įjunkite telefoną
* leiskite telefonui prisijungti prie pompos ir suderinti laiką

(timezone-traveling-insight)=

## Laiko juostos keitimas naudojant Insight

Tvarkyklė automatiškai pritaiko pompos laiką prie telefono laiko.

Insight pompa taip pat įrašo į istoriją, kada buvo pakeistas laikas ir iš kokio (seno) laiko į kokį (naują) laiką. Taigi **AAPS** gali nustatyti teisingą laiką, nors jis buvo pakeistas.

Dėl to **BPD** reikšmės gali būti netikslios. Tačiau tai neturėtų sukelti problemų.

Taigi Insight naudotojams nereikia nerimauti dėl laiko juostos ir laiko pakeitimų. Yra viena šios taisyklės išimtis: Insight pompa turi mažą vidinę bateriją, kuri maitina laikrodį ir kt. kol keičiate „tikrąją“ bateriją. Jei baterijos keitimas užtrunka per ilgai, ši vidinė baterija išsikrauna, laikrodis nustatomas iš naujo ir įdėjus naują bateriją jūsų paprašoma įvesti laiką ir datą. Tokiu atveju AAPS skaičiavimuose praleidžiami visi iki baterijos keitimo padaryti įrašai, nes jų teisingo laiko negalima patikimai nustatyti.

## Laiko juostos keitimas naudojant Accu-Chek Combo

[Combo tvarkyklė](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) automatiškai pritaiko pompos laiką prie telefono laiko. Combo negali saugoti laiko juostų, tik vietinį laiką, ir būtent jį tvarkyklė įrašo į pompą. Be to, ji saugo laiko juostą vietiniuose AAPS nustatymuose, kad pompos vietinį laiką galėtų paversti pilna laiko žyma su laiko juostos poslinkiu. Naudotojui nieko daryti nereikia. Jei Combo laikas per daug skiriasi nuo dabartinio telefono laiko, pompos laikas pakoreguojamas automatiškai.

Tačiau tai šiek tiek užtrunka, nes laiką galima pakeisti tik nuotolinio terminalo režimu, kuris paprastai veikia lėtai. Tai Combo apribojimas, kurio įveikti negalima.

## Laiko juostos keitimas naudojant Medtrum

Tvarkyklė automatiškai pritaiko pompos laiką prie telefono laiko.

Pakeitus laiko juostą, istorija lieka nepakitusi. Tai gali paveikti tik BPD. Rankiniu būdu pakeitus telefono laiką, gali kilti problemų su istorija ir **AIO**. Jei laiką keičiate rankiniu būdu, dar kartą patikrinkite **AIO**.

Pakeitus laiko juostą ar laiką, tuo metu veikiančios **laikinos bazės** sustabdomos.

(time-adjustment-daylight-savings-time-dst)=

## VASAROS LAIKAS (DST)

Laiko pakeitimas dėl vasaros laiko.

Priklausomai nuo jūsų pompos ir NGJ sąrankos, laiko šuoliai gali sutrikdyti tinkamą **AAPS** veikimą. Kai kurių pompų atveju laiko juostą geriau pakeisti dieną, kol nemiegate, prieš laiko persukimą, o ne naktį.

### Automatinis vasaros laiko nustatymas daugumoje pompų

* Tačiau **ciklas** bus išjungtas 3 valandoms PO laiko persukimo (paprastai nuo 1 val. nakties), ir **AAPS** naudos įprastą valandinę bazę, nustatytą jūsų **profilyje**. Tai daroma saugumo sumetimais: **AIO** gali būti per didelis, nes prieš laiko persukimą leistas bolusas gali būti įrašytas du kartus.
* Po laiko persukimo atlikite **profilio keitimą** į norimą **profilį**, kad įjungtumėte **ciklą**: bakstelėkite profilio pavadinimą pagrindiniame ekrane, tada apvalų mygtuką **▶** (žr. [Profilio aktyvavimas](#ProfileSwitch-manage-v4)).
* Prieš laiko persukimą **AAPS** pagrindiniame ekrane taip pat gausite pranešimą, kad **ciklas** laikinai išjungtas. Šis pranešimas pasirodys be garso signalo, vibracijos ar panašaus garso.

Jei bolusą leidžiate su **AAPS** skaičiuotuvu, nenaudokite **AAO** ir **AIO** duomenų, nebent esate tikri, kad jie visiškai teisingi. Būkite atsargūs ir nenaudokite šios funkcijos porą valandų po laiko persukimo.

### Vasaros laikas naudojant Accu-Chek Insight

* Laikas persukamas (DST) automatiškai. Nieko daryti nereikia.

### Vasaros laikas naudojant Accu-Chek Combo

* Laikas persukamas (DST) automatiškai. Nieko daryti nereikia.

### Vasaros laikas naudojant Medtrum

* Laikas persukamas (DST) automatiškai. Nieko daryti nereikia.

### Vasaros laikas naudojant Omnipod Dash

* Galite leisti **AAPS** po laiko persukimo laikinai naudoti įprastą profilio valandinę bazę, kaip paaiškinta anksčiau.
* Jei nenorite, kad **AAPS** naktį laikinai naudotų įprastą profilio valandinę bazę, laiko juostą galite pakeisti dieną prieš laiko persukimą. Taip išvengsite sutrikimų naktį. ATKREIPKITE DĖMESĮ: DĖL ŠIOS PARINKTIES JŪSŲ POD GALI NUSTOTI VEIKTI PER ANKSTI. PASIRINKĘ TOLIAU APRAŠYTĄ FUNKCIJĄ, TURĖKITE PRIEMONIŲ SU SAVIMI.

#### Veiksmai prieš laiko pakeitimą

1. IŠJUNKITE visus telefono nustatymus, kurie automatiškai nustato telefono laiko juostą, kad galėtumėte pasirinkti norimą laiko juostą, kurioje nenaudojamas vasaros laikas. Kaip tai padaryti, priklauso nuo jūsų išmaniojo telefono ir Android versijos.
   
   * Kai kuriuose telefonuose yra du nustatymai: vienas automatiškai nustato laiką (geriausia jį palikti įjungtą), kitas automatiškai nustato laiko juostą (jį turite IŠJUNGTI: **Set automatically** skiltyje **Time zone** toliau pateiktoje ekrano kopijoje).
   * Deja, kai kuriose Android versijose vienas jungiklis įjungia automatinį ir laiko, ir laiko juostos nustatymą. Kol kas šį nustatymą turėsite išjungti.

![Screenshot_20260329-110315 (1)](../images/android_date_time_automatic.png)

2. Raskite laiko juostą, kurioje laikas sutampa su jūsų dabartinės vietovės laiku, tačiau vasaros laikas nenaudojamas.
   
   * Šių šalių sąrašą rasite [https://greenwichmeantime.com/countries](https://greenwichmeantime.com/countries/)
   * Centrinės Europos laikui (CET) tai galėtų būti "Brazzaville" (Kongas). Pakeiskite telefono laiko juostą į Kongo laiko juostą.

![Screenshot_20260329-111830](../images/android_date_time_manual.png)

3. **AAPS** programėlėje atnaujinkite pompos būseną ir perjunkite į norimą **profilį**.

4. Patikrinkite **AAPS** **AIO** ir **AAO**. Jei jie netikslūs, išjunkite **ciklą** bent vienai IVT arba maksimaliam angliavandenių įsisavinimo laikui (**Ilgiausia įsisavinimo trukmė**), pagal tai, kuris ilgesnis.

5. Veiksmai po laiko pakeitimo. Tinkamas metas grįžti prie vietinės laiko juostos – kai **AIO** mažas. Pavyzdžiui, likus valandai iki valgymo, tarkime, pusryčių. Geriausia, kad tiek **AAO**, tiek **AIO** būtų artimi nuliui.