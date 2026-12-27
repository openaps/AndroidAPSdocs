# Pompos ir kaniulės

## Infuzijos sistemų keitimas: insulino rezervuarai ir kaniulės

Toliau aprašyta procedūra skirta tik pompoms su vamzdeliu. Ji netinka patch pompoms, tokioms kaip Omnipod, Medtrum Nano, Accu-Chek Solo ir kt. Ši procedūra kartais vadinama „infuzijos sistemos keitimu“. Keičiant visą sistemą, keičiamas insulino rezervuaras ir kaniulė, o keičiant tik dalį sistemos – tik kaniulė.

Pompos be vamzdelio (patch) užsipildo ir paruošiamos savo aktyvavimo vedlyje, o jų kaniulė jau yra kūne. **AAPS** joms užpildymo nesiūlo: **Užpildymas** nerodomas nei meniu **Valdymas**, nei QuickLaunch. Išimtis yra [Equil](../CompatiblePumps/Equil5.3.md): jį galima nuimti nuo pagrindo ir užpildyti į orą. Žr. savo pompos puslapį skyriuje [Suderinamos pompos](../Getting-Started/CompatiblePumps.md).

Fiziškai pakeisti kasetės ar rezervuaro per **AAPS** negalima — tai reikia atlikti tiesiogiai pompoje. Baigus keitimą, jį reikia rankiniu būdu užregistruoti **AAPS**.

(pumps-cannulas-changing-reservoir-and-cannula)=
### Kaip pakeisti pompos rezervuarą ir kaniulę

1. **AAPS** programoje atjunkite pompą: pagrindiniame ekrane bakstelėkite KG apskritimą, kad atidarytumėte [veikimo režimą](#AapsScreens-loop-status), ir pasirinkite **Atjungti pompą** 1 valandai. Rodyklė aplink KG apskritimą tampa pilka su pauzės ženklu, o profilio juostelėje rodoma, kad pompa atjungta.

2. Fiziškai pakeiskite insulino rezervuarą: atjunkite pompą nuo kūno ir pagal gamintojo instrukcijas pakeiskite rezervuarą ar kasetę bei kaniulę.

3. Užpildykite vamzdelį ir kaniulę insulinu: tai galima atlikti tiesiogiai pompoje. Būtinai pašalinkite visus oro burbuliukus iš vamzdelio.

4. Prijunkite naują kaniulę prie kūno. Įvedus kaniulę ir ištraukus adatą, kaniulėje lieka nedidelis oro tarpas, kurį taip pat reikia užpildyti insulinu. Norėdami tai užregistruoti **AAPS** ir užpildyti infuzijos vietą, atidarykite **Užpildymas** (išskleistame būsenos skydelyje pagrindiniame ekrane, meniu **Valdymas** arba [QuickLaunch](QuickLaunch.md) mygtuku) ir, atsižvelgdami į atliktą keitimą, pažymėkite **Įrašas apie infuzijos rinkinio keitimą** ir (arba) **Įrašas apie rezervuaro keitimą**. Dabar paspauskite mygtuką su numatytuoju insulino kiekiu kaniulei užpildyti (paprastai apie 0,3 V, tačiau patikrinkite, ar ši reikšmė tinka jūsų kaniulei) ir pasirinkite **OK**. Perskaitykite santraukos pranešimą ir patvirtinkite užpildymą bakstelėdami **OK**.

   ![Užpildymas meniu Valdymas, kai naudojama pompa su vamzdeliu](../images/v4/Screens/manage_sheet_tube_pump.png)


5. Vėl prijunkite pompą **AAPS**: paspauskite pilko kištuko piktogramą ir pasirinkite **Prijungti pompą**, kad ciklas tęstųsi.

### Naudinga informacija apie insulino ir kaniulės keitimą

* Užregistravus infuzijos vietos keitimą, Autosens reikšmė grąžinama į 100 %. Taip pat iš naujo nustatomi atitinkami kaniulės ir insulino būsenos indikatoriai bei jų naudojimo trukmės pagrindiniame **AAPS** ekrane.

* Numatytuosius užpildymo kiekius galite nustatyti arba pakeisti **Užpildymas** nustatymuose. Kad juos atidarytumėte, pagrindinio ekrano paieškos juostoje įveskite „prime“ (žr. [Nustatymai](../SettingUpAaps/Preferences.md)). Kaniulės dėžutėje esančioje instrukcijoje patikrinkite, kiek vienetų reikia jūsų kaniulei užpildyti (tai priklauso nuo adatos ir vamzdelio ilgio).

* Skaičiuodama aktyvų insuliną organizme (AIO), **AAPS** neatsižvelgia į insuliną, suleistą naudojant užpildymo funkciją. [Terapijos istorijoje](#aaps-screens-treatments) jis pažymimas kaip „Užpildyti sistemą“.
* **Užpildymas** veikia ir tada, kai pompa **AAPS** yra [atjungta](#pumps-cannulas-disconnecting), todėl prieš užpildydami naują infuzijos sistemą pompos iš naujo prijungti nereikia. Jis atmetamas tik tada, kai pati pompa praneša, kad yra sustabdyta.

* **AAPS** taip pat neįtraukia jokio boluso, suleisto tiesiogiai pompa, kol ji atjungta. Jei, **AAPS** esant atjungtai, bolusą suleidžiate tiesiogiai pompa, ją vėl prijungę galite užregistruoti šį insuliną (jo pakartotinai neleisdami) dialoge **Insulinas** (žr. toliau [Kaip užregistruoti jau suleistą insuliną jo neleidžiant pakartotinai](#pumps-cannulas-announce-insulin)).

### Kaniulės, infuzijos vietos, vamzdelio ir (arba) pompos problemos

Jei esate tikri, kad tam tikrą laiką insulino negavote, nors **AAPS** užregistravo jį kaip suleistą, ir tiksliai žinote, kada kilo problema (_pavyzdžiui_, išėmę kaniulę pamatėte, kad ją įvedant ji užsilenkė), galite tai ištaisyti **AAPS**. Tačiau atminkite, kad insulinas iš tiesų galėjo būti suleistas, tik dėl kokios nors priežasties veikti lėčiau.

```{admonition} Caution - Risk of Hypoglycemia
:class: danger
Insulino suleidimo įrašus iš **AAPS** trinkite tik YPAČ ATSARGIAI, nes insulinas iš tiesų _galėjo_ būti suleistas. Kitas 24 h atidžiai stebėkite gliukozės kiekį kraujyje.
```

Norėdami pašalinti bolusus ir SMB, kurie, kaip žinote, nebuvo suleisti, atidarykite **meniu** (☰), pasirinkite [Terapijos istorija](#aaps-screens-treatments) ir skirtuke **AV ir bolusai** atsargiai ištrinkite užregistruotus bolusus nuo to momento, kai įvyko problema. Taip pataisysite „aktyvaus insulino organizme“ (AIO) reikšmę, kuri svarbi **AAPS** skaičiavimams. Grįžę į pagrindinį ekraną matysite, kad AIO sumažėjo. Atminkite: negalite ištrinti bazinio insulino, kurį **AAPS** laiko suleista doze, todėl **AAPS** ir toliau į jį atsižvelgs.

Esant ne tokioms aiškioms insulino tiekimo problemoms, _pavyzdžiui_, nuotėkiui, užsikimšimui ar insulino tekėjimui atgal palei kaniulę, būkite atsargūs, jei nežinote, kada problema prasidėjo, arba manote, kad dalis insulino buvo suleista. Šias problemas galite pastebėti užuodę insuliną, pamatę sudrėkusį pleistrą, matydami aukštas gliukozės reikšmes arba gavę aliarmą. Kadangi niekada tiksliai nežinosite, kiek insulino pateko po oda (jis gali pradėti veikti vėliau), bus sunku nustatyti, kiek insulino reikia atimti iš dabartinės „aktyvaus insulino organizme“ (AIO) reikšmės. Vienas būdas — pašalinus insulino tiekimo problemą sustabdyti ciklą 5 valandoms (arba laikotarpiui, atitinkančiam jūsų insulino veikimo trukmę), o po to jį vėl paleisti. Taip užtikrinsite, kad vėl paleidus ciklą AIO reikšmė būtų teisinga.

(pumps-cannulas-disconnecting)=
## Pompos atjungimas prausiantis duše arba užsiimant kita veikla

Jei nusiimate pompą prausdamiesi duše, maudydamiesi vonioje, plaukiodami, užsiimdami kontaktiniu sportu ar kita veikla, privalote pranešti **AAPS**, kad insulinas netiekiamas. Taip AIO reikšmė išliks teisinga. Pompą galima atjungti per [veikimo režimą](#AapsScreens-loop-status) pagrindiniame ekrane: bakstelėkite KG apskritimą ir pasirinkite **Atjungti pompą** bei reikiamą trukmę. Jei veikla trunka ilgiau nei planuota, vėl atidarykite tą patį dialogą ir parinkite naują **Atjungti pompą** trukmę: atjungimo laikas pratęsiamas, o naujoji trukmė pradedama skaičiuoti nuo dabar. Pirmiau iš naujo prijungti pompos nereikia.

Kol pompa atjungta, negaunate jokio insulino, todėl turėtumėte ją prijungti kas dvi valandas ir kompensuoti trūkstamą bazinį insuliną. Tai galite padaryti prijungę pompą ir prieš vėl ją atjungdami bolusu suleidę trūkstamą bazinio insulino kiekį (_pavyzdžiui_, už pastarąsias dvi valandas). Tai turėtų padėti išvengti didelio insulino trūkumo, dėl kurio gali išsivystyti diabetinė ketoacidozė (DKA). Jei užsiimant veikla nepatogu vėl prijungti pompą (kaniulės vietą dengia hidrokostiumas ar _pan._), apsvarstykite galimybę vietoj to suleisti insuliną švirkštikliu. Šią rankiniu būdu atliktą injekciją galima užregistruoti **AAPS** ir vėliau, ne būtinai injekcijos metu. Tik pasižymėkite jos laiką: vėl prijungę pompą galėsite užregistruoti insuliną ir nurodyti tikrąjį ankstesnį suleidimo laiką.

(pumps-cannulas-announce-insulin)=
## Kaip užregistruoti jau suleistą insuliną jo neleidžiant pakartotinai

Norėdami užregistruoti insuliną, suleistą pompa, kai **AAPS** buvo atjungta, arba švirkštikliu, atidarykite [Insulino dialogą](#aaps-screens-buttons-insulin) (**Terapija** apatinėje naršymo juostoje arba QuickLaunch mygtuku), įveskite kiekį vienetais ir įjunkite **Bolusas bus tik įrašytas (nebus suleistas)**. Eilutėje **Laikas** (iš pradžių nustatyta **Dabar**) galite nurodyti tikrąjį injekcijos laiką; jei injekcija atlikta neseniai, šios eilutės galite nekeisti. Jei bolusas suleistas prieš kurį laiką, paspauskite **-**, kad laiką perkeltumėte atgal (_pavyzdžiui_, -30 min), arba atidarykite eilutę rodykle ir pasirinkite tikslią datą bei laiką. Tada **AAPS** atsižvelgs į insulino veikimo trukmę ir atitinkamai apskaičiuos organizme likusį aktyvų insuliną.

Jei **AAPS** naudojate kaip globėjas, pompą galite lengvai nuotoliniu būdu atjungti (ir vėl prijungti) [SMS komanda](../RemoteFeatures/SMSCommands.md), pavyzdžiui, „pump disconnect 120“ arba „pump connect 120“. Nuotoliniu būdu pompą galima atjungti laikotarpiui nuo 1 iki 120 min (šiame pavyzdyje — 120 minučių). Tai labai naudinga, jei sunku pasiekti telefoną su **AAPS**, pavyzdžiui, jis paslėptas pompos dirže ant vaiko, bėgančio link baseinų komplekso, arba paauglys jį atidžiai saugo ar juo naudojasi.

## Pompos prijungimas po veiklos

Po ilgesnio atjungimo (1 - 2 valandų) **AAPS** gana dažnai apskaičiuoja neigiamą AIO reikšmę. Kai vėl prijungiate pompą, priklausomai nuo jūsų pasirinkimo, dabartinio gliukozės kiekio, planuojamo maisto ar tolesnės veiklos, galite:

a) Tiesiog prijungti pompą **AAPS** (pilka piktograma taps žalia, jei naudojate uždarą ciklą) ir leisti **AAPS** vėl pradėti tiekti insuliną

_arba_

b) Jei norite veikti ryžtingiau (pavyzdžiui, artėja hiperglikemija), galite atidaryti [Boluso patarėją](#aaps-screens-bolus-wizard) ir nurodyti nulį angliavandenių, kad trūkstamas apskaičiuotas insulinas būtų iškart suleistas bolusu.

Kurią strategiją pasirinksite, labai priklauso nuo jūsų. Geriausia tai išsiaiškinti bandymų ir klaidų būdu.


(Aapsscreens-site-rotation)=
## Vietų rotacija

**Valdymas → Vietų rotacija** atidaro vietų rotacijos dialogą peržiūros režimu:

- Dviem viršuje esančiais mygtukais (kaniulės ir jutiklio piktogramomis) galite rodyti tik kaniulių vietas, tik jutiklių vietas arba abi.
- Galima peržiūrėti visus per pastarąsias 45 dienas užregistruotus kaniulės ir jutiklio keitimo įvykius.
- Bakstelėkite kūno sritį arba įrašą apačioje esančiame sąraše, kad sąraše liktų tik pasirinktos srities įrašai. Pasirinkta sritis bus paryškinta šviesiai žalia spalva.
- Bakstelėkite šalia įrašo esančią **pieštuko** piktogramą, kad atidarytumėte redagavimo rodinį ir pakeistumėte infuzijos vietą, rodyklę arba pastabą.

![Peržiūros režimas](../images/SiteRotation/ViewMode.png)

- Viršuje dešinėje esanti **krumpliaračio** piktograma atidaro nustatymus: **Naudotojo profilis infuzijos vietų rotacijai** atidaro dialogą, kuriame pasirenkate **Vyras**, **Moteris** arba **Vaikas**. Jungikliais **Valdyti infuzijos vietų rotaciją** ir **Valdyti CGM vietų rotaciją** pasirenkate, kurias vietas tvarkyti.

![Parametrai](../images/SiteRotation/Settings.png)

![Dialogas „Naudotojo profilis infuzijos vietų rotacijai“](../images/SiteRotation/Type.png)

*Pastaba: šis nustatymas lemia, ar vietų rotacijos dialogas (redagavimo režimu) bus atidaromas automatiškai, kai naujas įrašas sukuriamas mygtuku „Užpildymas“ arba „Jutiklio įvedimas“.*

- Jei infuzijos vietos keitimas užregistruojamas tiesiogiai pompoje, atidarykite peržiūros režimą ir redaguokite naują įrašą, kad parinktumėte vietą ir rodyklę.

Redagavimo režimu galite pasirinkti su pasirinktu įrašu susietą vietą, rodyklę ir pastabą:

- Redaguojamas įrašas rodomas po kūno paveikslėliais su savo tipo piktograma (kaniulė arba jutiklis)
- Priekinis ir nugaros vaizdai rodomi greta: bakstelėkite sritį, kurioje įvedėte kaniulę ar jutiklį
- Pasirinkus vietą (ji paryškinama žaliai), apačioje esančiame sąraše rodomi visi per pastarąsias 45 dienas šioje vietoje atlikti įrašai.

![Redagavimo režimas](../images/SiteRotation/EditMode.png)

- Galite pridėti nebūtiną rodyklę, bakstelėję rodyklės piktogramą įrašo dešinėje: dialoge **Pasirinkti rodyklę** galite nurodyti tikslesnę vietą arba Pod padėtį

![Padėtis](../images/SiteRotation/EditModeSub.png)

- Lauke **Pastaba** taip pat galite įrašyti pastabą apie pasirinktą vietą
- Bakstelėkite **išsaugojimo** piktogramą (viršuje dešinėje), kad įrašytumėte vietą

Filtruoti galima paveikslėlyje arba sąraše bakstelėjus terapijos įvykį Norėdami pašalinti filtrą, tiesiog bakstelėkite paveikslėlį už visų vietų ribų

![Filtravimas](../images/SiteRotation/Filtering.png)
