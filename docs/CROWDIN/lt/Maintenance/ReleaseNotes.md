
# Versijų pastabos

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Norėdami atnaujinti į naują versiją, vadovaukitės [atnaujinimo vadovo](UpdateToNewVersion.md) instrukcijomis. Trikčių šalinimo skyriuje atnaujinimo vadovo puslapyje taip pat aptariami dažniausi sunkumai, kylantys atnaujinant **AAPS**.

```{admonition} Upgrading from AAPS v3?
:class: tip
Svarbiausi elgsenos pakeitimai – perkeltos, pervadintos ar pašalintos funkcijos – aprašyti puslapyje [Kas pasikeitė AAPS v4](V4Changes.md).
```

Kai bus pasiekiamas naujas atnaujinimas, gausite tokį pranešimą:

![Informacija apie atnaujinimą](../images/AAPS_LoopDisable90days.png)

Jei neatnaujinsite iki galiojimo pabaigos datos, **AAPS** persijungs į atviro ciklo režimą.

AAPS versijų galiojimo pabaigos datos pateiktos puslapyje [Versijų galiojimo pabaiga](EndOfLife.md).

**Neignoruokite šio pranešimo.** Naujose **AAPS** versijose yra svarbių saugos pataisymų. Todėl kiekvienas **AAPS** naudotojas turi kuo greičiau atnaujinti programą į naujausią versiją. Tai pastanga padidinti kiekvieno **AAPS** naudotojo ir DIY bendruomenės saugumą. Dėkojame už supratingumą.

(maintenance-android-version-aaps-version)=

## Android versija ir AAPS versija

Jei jūsų išmaniajame telefone yra senesnė nei Android 12 versija, negalėsite naudoti AAPS v3.4 ir naujesnių, nes joms reikia bent Android 12.

Kad naudotojai su senesne Android versija galėtų naudoti senesnę AAPS versiją, buvo išleistos naujos versijos, kuriose pakeistas tik versijos tikrinimas. Kitų patobulinimų jose nėra.

Toliau pateiktoje lentelėje raskite savo Android versiją ir naudokite ją atitinkančią **AAPS** versiją. Kodas atsisiunčiamas iš <https://github.com/nightscout/AndroidAPS>, naudojant nurodytą atšaką.

| Jūsų Android versija   | Naudotina AAPS versija | Atsisiunčiama atšaka                                             |
| ---------------------- | ---------------------- | ---------------------------------------------------------------- |
| Android 12 ir naujesnė | Naujausia versija      | [master](https://github.com/nightscout/AndroidAPS) (numatytoji)  |
| Android 11             | **3.3.2.1**            | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10          | **3.2.0.4**            | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8              | **2.8.2.1**            | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7              | **2.6.2**              | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## WearOS versija

- AAPS reikia WearOS 3.0, 3.2 arba 3.5 (Android 11, API lygis 30) arba naujesnės versijos. WearOS 2 laikrodžiai nepalaikomi.

```{tip}
WearOS 5, API lygis 34 (Android 14), turi [apribojimų](#BuildingAapsWearOs-WearOS5).
```

Versijos su antrašte yra naujausi kiekvienos Android versijos leidimai (žr. lentelę aukščiau). Kiti leidimai pateikiami tarp jų – su jų pastabomis arba nuoroda į jas GitHub.

(latestrelease)=

(version402)=

## Versija 4.0.2

Išleidimo data: 29-12-2026

4.0.2 keičia tai, kaip pagrindinis telefonas naudoja Nightscout. Prieš atnaujindami perskaitykite [Pagrindinis telefonas į Nightscout tik įkelia](#v4changes-nightscout-upload-only).

4.0.2 versijai reikia **Nightscout 15.0.9** arba naujesnės versijos. Pirmiausia atnaujinkite Nightscout, žr. [Maistas bendrinamas per Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
Pagrindinis telefonas nebepriima terapijos įrašų, laikinų tikslų, profilio pakeitimų ar veikimo režimo pakeitimų, įvestų Nightscout svetainėje ar kitose programėlėse. Norėdami atlikti pakeitimus iš kito telefono, naudokite susietą [AAPSClient](../RemoteFeatures/ClientMasterControl.md) ir pagrindiniame telefone įjunkite **Leisti valdyti iš kliento**.
```

**Naujienos**

- Wear OS 6 @olorinmaia @t1dude:
  - [Pagrindinio ekrano ciferblatas](#wearos-overview-watchface): paprastas ciferblatas, atrodantis kaip pagrindinis ekranas telefone
  - Ciferblatai yra kortelės su peržiūra telefono ekrane **Išmanieji laikrodžiai** ([AAPS įdiegiamas ciferblatas](#wearos-aaps-v4-watchface))
  - Naujas ekrano elementas **Rezervuaras** ([Ekrano elementai](#Watchfaces-complications))
  - Ekrano elementas **Tikslas** gali būti Pagrindinio ekrano ciferblato [šoninė juosta](#wearos-overview-watchface-side-bars), rodanti laikino tikslo likusį laiką
- Wear OS: [Pasirinkimų sąrašas Laikinas tikslas](#WearOsSmartwatch-temp-target-picker) su visais telefono ruošiniais, taip pat ir su jūsų pačių sukurtais. Plytelėje Laikinas tikslas gali būti rodomi jūsų pačių ruošiniai @olorinmaia

**Pakeista**

- Nightscout @MilosKozak:
  - Pagrindinis telefonas visada įkelia visus savo duomenis, įskaitant KG. Įkėlimo, duomenų gavimo iš Nightscout ir websockets nustatymai pašalinti ([Nustatymai](#Preferences-nsclient-synchronization))
  - Pagrindinis telefonas iš Nightscout ima tik KG (kai Nightscout yra glikemijos šaltinis), maisto sąrašą ir pilnos sinchronizacijos duomenis. Tai, kas buvo vadinama sustiprintos apsaugos režimu, dabar įjungta visada ([Ką pagrindinis įrenginys ima iš Nightscout](#client-master-control-hardened-mode))
  - **Leisti valdyti iš kliento** pagal numatytuosius nustatymus išjungta, taip pat ir paprastajame režime. Šis nustatymas yra meniu **Valdymas → Autorizuoti klientai** ir NSClient nustatymuose. Pagrindiniame telefone su susietais klientais jis lieka įjungtas
  - Pagrindinis telefonas laiko websocket atvirą tik tol, kol įjungtas kliento valdymas arba Nightscout yra glikemijos šaltinis; kitu atveju jis tikrina Nightscout kas 5 minutes
  - Pilna sinchronizacija paima tik tuos duomenis, kuriuos įrašė pagrindinis AAPS įrenginys. Failas `full_sync_all` kataloge `AAPS/extra` leidžia vienai pilnai sinchronizacijai paimti viską ([NSClient trikčių šalinimas](#troubleshooting-nsclient-full-sync-nothing))
  - Po atnaujinimo pranešimas vieną kartą paaiškina pakeitimą pagrindiniame telefone ir AAPSClient
  - Būtina Nightscout 15.0.9 arba naujesnė versija. Jei Nightscout versija senesnė, AAPS rodo pranešimą ([Maistas bendrinamas per Nightscout](#v4changes-food-sync))
- Maistas @MilosKozak:
  - Maisto produktas, pridėtas arba pakeistas Nightscout, patenka į AAPS be pilnos sinchronizacijos (#5675)
  - Pagrindinis telefonas įkelia savo maisto pakeitimus į Nightscout. Susietas AAPSClient, kurio vaidmuo „Prižiūrintis asmuo“, keičia maistą per pagrindinį telefoną ([Maistas bendrinamas per Nightscout](#v4changes-food-sync))
- [Scenarijai](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - Veikiančiam scenarijui priklauso laikinas tikslas ir profilis: jų negalima keisti už scenarijaus ribų, išskyrus laikiną tikslą „Hipo“ ([Ko negalima keisti, kol veikia scenarijus](#scenes-locks))
  - Veikiantį scenarijų galima keisti, kol jis veikia; jo profilio procentas keičiasi žingsniais po 5 ([Veikiančio scenarijaus keitimas](#scenes-change-running))
  - Kortelė **Vienkartinis** paleidžia scenarijų iš reikšmių, kurias nustatote tam tikram laikui, ir neišsaugo jo jūsų scenarijų sąraše ([Vienkartinis scenarijus](#scenes-ongoing))
  - Scenarijus išlaiko savo tikslo reikšmę. **Įkelti tikslą iš** nukopijuoja laikino tikslo ruošinio tikslą
- [Automatizacija](../DailyLifeWithAaps/Automations.md): naujas veiksmas **Sustabdyti scenarijų** @olorinmaia
- Pagrindinis ekranas @MilosKozak:
  - Naujas būsenos blokas: veikimo režimas piešiamas aplink KG apskritimą, o ženkleliai rodo, ką ciklas dabar daro su insulinu, ir jautrumą žodžiais ([Būsenos blokas](#aaps-screens-profile--target))
  - Viršutinė juosta pasislepia visuose išdėstymuose. Šalia profilio juostelės lieka meniu mygtukas ir nustatymų mygtukas
  - [Valdikliai](../DailyLifeWithAaps/Widgets.md) **AAPS valdiklis** ir **AAPS gliukozės apskritimas** atrodo kaip pagrindinio ekrano būsenos blokas
- [Konfigūracija](#configuration-v4): viena kortelė kiekvienai kategorijai. Bakstelėjus įskiepį, jis atidaromas, o keitimo mygtukas jį pakeičia @MilosKozak
- Nustatymai: juosta praneša, kai paprastasis režimas slepia nustatymus ([Paprastasis režimas](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - Susiejant AAPS tikrina pompos serijos numerį ir programinės įrangos versiją
  - Siūlomi tik 1,5 V/min ir 3 V/min boluso greičiai: esant didesniam greičiui pompa suleidžia tik dalį boluso. Anksčiau pasirinktas didesnis greitis pakeičiamas į 3 V/min (#5869)
  - Keičiant rezervuarą arba bateriją ir paliekant seną infuzijos rinkinį, yra žingsnis orui išleisti prieš dedant pompą atgal ant pagrindo (#5854)
  - Automatizacijos pagal mažą insulino likutį rezervuare nebevykdomos paleidžiant programėlę, kol likutis dar nežinomas (#5768)
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - Valandos ir paros insulino limitai nurodomi insulino vienetais, taip pat ir naudojant koncentruotą insuliną. Su U200 pompa anksčiau sustodavo tik pasiekusi dvigubai didesnę reikšmę
  - Pompos keitimo vedlys perjungia į pasirinktą insuliną insulino žingsnyje, prieš pildymą (prime)
  - Pompa, kuri aktyvavimo metu pati sustabdo insulino tiekimą, yra aktyvuojama, o paskutiniame ekrane rodoma, kodėl ji sustojo
- Nustatymų eksportavimas per [automatizaciją](../DailyLifeWithAaps/Automations.md): veiksmas laukia įkėlimo į debesį ir nepavyksta, kai nepavyksta pasirinkta vieta @MilosKozak
- Profilio pagalbininkas: nurodžius vyresnį nei 18 metų amžių, naudojamas 18 metų profilis (#5689) @MilosKozak

**Prisidėjo**

@MilosKozak @olorinmaia @Philoul @t1dude

Visas pakeitimų sąrašas: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Versija 4.0.1

Išleidimo data: 30-11-2026

4.0.1 daugiausia yra 4.0.0 pataisymų versija. Prašome atnaujinti.

**Naujienos**

- [Pagrindinis ekranas](#the-homescreen): ramesnis dizainas. KG lieka viršuje, valandinė bazė, SMB ir terapijos įrašai piešiami KG grafike, linijos ramesnės, tinklelis taškuotas @MilosKozak
- [Visuotinė paieška](../DailyLifeWithAaps/GlobalSearch.md): paskutinės paieškos, kiekvieną galima ištrinti @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (ne JAV) per Pranešimų skaitytuvą @BernhardRo
- xDrip: Libre 3 šaltinis atpažįstamas kaip Libre 3 @ahaarrestad
- [Statistika](../Maintenance/Reviewing.md): eA1c ir GMI taip pat mmol/mol; PGR naudoja straipsnyje pateiktą formulę @MilosKozak
- Pompos: pompą, kuri nebeatsako, galima pašalinti @MilosKozak
- DanaR: senkančio rezervuaro parinktis @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Užpildymas sugrąžintas @MilosKozak
- [Scenarijai](../DailyLifeWithAaps/Scenes.md): laikinas tikslas šablone Miegas @MilosKozak
- Kalba: pridėta hebrajų kalba @MilosKozak

**Pataisymai**

- Pompos @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: bolusas, laikina bazė ar ištęstas bolusas, kurio atsakymas buvo prarastas, patikrinamas pompoje, o sustabdyto boluso įskaičiuojama tik tai, kas buvo suleista
  - Dana RS/i: susiejimas nebenutrūksta dėl seno susiejimo (bond) ar antro pompos patikros atsakymo
  - Omnipod DASH: 16,15 V bolusas nebeatmetamas
  - Profilio įrašymas: įrašymas, kurio pompa neatliko, nebepranešamas kaip atliktas
  - [Insulino keitimas](../AdvancedOptions/InsulinConcentration.md): aliarmas ir jokių dozių, kol pompa neturi naujos koncentracijos
  - Combo: kiekvienas blokavimas dėl pompos klaidos baigiasi pasibaigus jo laikui
- [Carelevo](../CompatiblePumps/CareLevo.md): insulino pildymo vedlys naudoja 1 ml, kaip ir oficialioje programėlėje @Kisu-Choi
- Ciklas ir skaičiavimai @MilosKozak:
  - [Dinaminis JIF](../DailyLifeWithAaps/DynamicISF.md): BPD, lygi 0, nebestabdo ciklo
  - Dėl klaidos grafiko žingsnyje ar AMA žurnale ciklo vykdymas nebepraleidžiamas
  - AutoISF: SMB tiekimo santykio KG intervalas rodomas profilio vienetais
  - Autotune: pataisymai ištęstiems bolusams, dienoms be gliukozės duomenų ir JIF taškams, kai neveikia insulinas
- Nightscout ir klientai @MilosKozak:
  - Vienas blogas terapijos įrašas nebestabdo sinchronizavimo, o trukmės „be pabaigos“ išlieka
  - Dėl tarpo Nightscout adrese programėlė nebestringa
  - Atnaujinta AAPSClient išsaugo savo įrašų IVT
  - Klientas, kuris nustojo įkelti duomenis, neberodo paskutinio baterijos lygio
  - Rezervuaro kiekis gali būti „nežinomas“, o ne 0, Nightscout, laikrodyje ir automatizacijoje
- Apsauga ir nustatymai @MilosKozak:
  - Viena užklausa visoms užklausoms, pagrindinis slaptažodis veikia visada, piršto atspaudo prašoma dar kartą, kai sistema jį sustabdė
  - Nustatymų saugykla: saugesnis įrašymas ir Keystore tvarkymas
  - Perjungiant įskiepį prašoma nustatymų slaptažodžio, taip pat ir iš paieškos (žr. [Konfigūracija](../SettingUpAaps/ConfigBuilder.md))
  - SMS komandos lieka įjungtos po atnaujinimo iš 3.x
  - Importas: 3.x atsarginės kopijos insulinas pridedamas į insulinų sąrašą
- Pranešimai: garsas nutyla, kai skubus aliarmas be veiksmų nubraukiamas @jbr7rr
- Automatizacija: nauja gliukozės sąlyga prasideda nuo mažiausios reikšmės, o pasirinkimas sąlygų redaktoriuje parodomas iš karto @sashasochka @olorinmaia
- Grafikai: grafikai po KG atitinka KG mastelį ir tada, kai istorijos mažai @olorinmaia; naujausias rodmuo nebedingsta @MilosKozak
- Vietos parinkiklis: vietų pavadinimai išversti @olorinmaia
- Pagrindinis ekranas: būklės lygių spalvos, įvesties mygtukai su slinkimu, Samsung Now bar tekstas @premnirmal
- Tarp ekranų nebėra balto blyksnio @mcnelson
- NS maistas: dėl dešimtainės reikšmės nebeprarandamas visas maisto sąrašas @Philoul
- Kalbos, rašomos iš dešinės į kairę: grafikai lieka iš kairės į dešinę, pokyčio ženklas lieka priekyje @MilosKozak
- KG reikšmės apvalinamos, o ne nukerpamos @MilosKozak
- Daug mažesnių ekranų pataisymų: žemi langai, ilgi pavadinimai, gulsčia padėtis, šviesi tema @MilosKozak
- Vertimai: ačiū visiems Crowdin vertėjams

**Prisidėjo**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Visas pakeitimų sąrašas: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Versija 4.0.0**

Išleidimo data: 31-10-2026

**Naujos funkcijos**

- Nauja naudotojo sąsaja: telefono programėlė perkurta su Jetpack Compose @MilosKozak
- [Visuotinė paieška](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Perėjimas prie Kotlin Multiplatform, klientas Windows, Mac, Linux kompiuteriams ir iOS @MilosKozak
- [Scenarijai](../DailyLifeWithAaps/Scenes.md): išsaugokite veiksmų rinkinį ir paleiskite juos kartu @MilosKozak
- [Pagrindinio įrenginio ↔ kliento valdymas](../RemoteFeatures/ClientMasterControl.md): komandų siuntimas iš kliento telefono į pagrindinį įrenginį @MilosKozak
  - [Klientų vaidmenys](#client-master-control-roles): Tik peržiūra, Maistas, Prižiūrintis asmuo arba Administratorius kiekvienam klientui @MilosKozak
  - [Sustiprintos apsaugos režimas](#client-master-control-hardened-mode): kai kliento valdymas įjungtas, pagrindinis įrenginys priima pakeitimus tik iš susietų klientų @MilosKozak
  - Susiejimas QR kodu, kuris kliente kartu nustato ir Nightscout, arba PIN kodu; susiejimo slaptasis raktas pakeičiamas iškart po susiejimo @MilosKozak
  - [Nuosavas Nightscout prieigos raktas](#client-master-control-own-token) kiekvienam klientui, tik su klientui reikalingomis teisėmis @MilosKozak
- [Insulino koncentracijos](../AdvancedOptions/InsulinConcentration.md) (U200, U500) palaikymas pompose, vedlyje ir profiliuose @Philoul @MilosKozak
- Insulino valdymas: insulinų katalogas, pavadinimai, pasirinkimas profilyje ir vedlyje @Philoul
- Kalibravimo įskiepis @MilosKozak
- [Glodinimas](../CompatibleCgms/SmoothingBloodGlucoseData.md): Unscented Kalman Filter (UKF) @piecycle
- Nauji [automatizacijos veiksmai](#automations-automation-action): **Keisti glodinimą** @olorinmaia ir **Paleisti**, **Įjungti** arba **Išjungti scenarijų** @MilosKozak
- [Vietų rotacija](#Aapsscreens-site-rotation): infuzijos vietų sekimas ir keitimas @Philoul @MilosKozak
- [Autotune](../AdvancedOptions/Autotune.md) perdirbimas @Philoul
- Nauji [valdikliai](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Prieinamumas: telefono programėlė veikia su ekrano skaitytuvu – pavadinti valdymo elementai, įgarsinama būsena, grafikų aprašymai ir antraštės greitam peržvelgimui @MilosKozak
- [Nustatymų importavimas](../Maintenance/ExportImportSettings.md): galima išlaikyti pompos nustatymus @MilosKozak
- Nuolatinis pranešimas naudoja Android tiesioginius atnaujinimus (live updates), palaiko Samsung Now bar ir rodo pokytį @premnirmal
- KG grafikas: [paspauskite ir palaikykite](#aaps-screens-graph-press-and-hold), kad pamatytumėte rodmens reikšmes, kiekviename pagrindinio ekrano grafike @t1dude @olorinmaia
- Našumo patobulinimai @MilosKozak
- Automatiniai i-AV boluso patarėjuje @MilosKozak

**Nauji įrenginiai**

- **CareLevo**: nauja [pompos tvarkyklė](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: palaikymas @MilosKozak
- **Instara**: naujas NGJ šaltinis @leohunt

**Pompų tvarkyklių patobulinimai**

- Perkurti pompų apžvalgos ekranai: Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn ir Equil @MilosKozak
- **Omnipod DASH**: PDM stiliaus Ref kodai ir suprantami gedimų aprašymai, laiko dreifo kompensavimas visada įjungtas, geresnis boluso tipo rodymas @nl-ruud
- **Omnipod**: Pod veikimo pabaigos data Dash ir Eros @mcnelson
- **DanaR, RS**: pompos emuliatorius testavimui @MilosKozak
- **Equil**: pompos emuliatorius testavimui @MilosKozak
- Daug pompų ir ciklo pataisymų @MilosKozak ir kiti

**Wear OS**

- [Laikrodžio programėlė](../WearOS/WearOsSmartwatch.md) perkurta su Compose, naujos plytelės ir ekrano elementai, automatinis ciferblato įdiegimas (Watch Face Push) Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface pasiekiamas WearOS 6.0 (GW7, GW8, GW9...) su specialiu WFF ciferblatu @Philoul @olorinmaia
- CustomWatchface dabar gali turėti 5 ekrano elementų vietas, kurias galite pritaikyti (nauja funkcija, pasiekiama tik senesniems laikrodžiams) @Philoul
- Naujas [WFF ciferblatas, pagrįstas AAPS ekrano elementais](#wearos-complications-watchface-setup) @olorinmaia
- Pataisymai boluso patarėjo ir greitojo vedlio rezultate @olorinmaia
- Pagrindiniame meniu nauji KG grafiko ir veikimo režimo langai @olorinmaia
- Boluso patarėjas: [maisto tipo](#WearOsSmartwatch-wizard-meal-type) puslapis, kuris paskirsto angliavandenius kaip telefono vedlys, ir [angliavandenių laikas](#WearOsSmartwatch-wizard-carb-time) su priminimu *laikas valgyti* laikrodyje @olorinmaia
- [Telefono aliarmai laikrodyje](#WearOsSmartwatch-phone-alarms): laikrodis rodo aliarmą ir siūlo mygtukus Nutildyti ir Nutildyti 5 min. @olorinmaia

**Kūrimas**

- CI darbo eigos (workflows) kūrimui pagal žymą / atšaką, JDK versijų susiejimas @Angus-repo

**Prisidėjo**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Visas pakeitimų sąrašas: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Versija 3.4.2.6

- Equil: padidintas stabilumas @MilosKozak

---

(version3425)=

**Versija 3.4.2.5**

- Equil: lenktynių sąlygos (race condition) pataisymas @MilosKozak

---

(version3424)=

**Versija 3.4.2.4**

- Equil pataisymai @MilosKozak
- NS profilio sinchronizavimo pataisymas @MilosKozak

---

(version3423)=

**Versija 3.4.2.3**

- Dash: laiko dreifo sprendimas @nl-ruud
- NSClientV3: pataisytas duomenų tarpas po pakartotinio prisijungimo @MilosKozak
- Automatizacija: pataisytas deserializavimas @MilosKozak
- Equil: pataisyta baterijos ataskaita @MilosKozak
- Darbo eigos sutvarkymas @vanelsberg
- Equil: patobulintas atsigavimas po klaidų @MilosKozak
- DanaRS: pataisytas ryšys su vietinės rinkos (domestic) pompomis @MilosKozak
- Insight: pataisytas laikinų bazių sinchronizavimas @MilosKozak
- Dash: pataisyta aktyvavimo klaida @nl-ruud

---

(version3422)=

**Versija 3.4.2.2**

- Pataisytos Equil ir Medtronic problemos
- Padidintas Medtrum saugumas

---

(version3421)=

**Versija 3.4.2.1**

- Equil: pataisytas susiejimas ir eigos langas @MilosKozak

---

(version3420)=

**Versija 3.4.2.0**

Išleidimo data: 02-04-2026

- Equil: pataisyta varža skirtingiems modeliams @hhfcvmars
- Tidepool: pataisytas seansas @MilosKozak
- Medtrum: pataisyta aktyvavimo eiga, užkertant kelią dvigubam užpildymui @MilosKozak
- AAO: pataisytas AAO apskaičiavimas (apima pavojingą kraštutinį atvejį) @MilosKozak

---

(version3410)=

**Versija 3.4.1.0**

Išleidimo data: 08-03-2026

**Branduolys**

- Pataisytas vasaros laiko (DST) apdorojimas @MilosKozak
- Patobulintas ir suvienodintas normalaus tikslo atpažinimas (mgdl > 99, mmol > 5.5) @MilosKozak
- SMS: komanda RESTART apsaugota PIN kodu @MilosKozak
- Priežiūra: įspėjimas, jei pasirinktas netinkamas aplankas @MilosKozak

**Pompų tvarkyklių patobulinimai**

- **Omnipod DASH**: BLE tvarkyklės kodas pertvarkytas ir perkeltas į omnipod/common modulį @jwoglom
- **Omnipod DASH**: bandymas ištaisyti ryšio būseną @MilosKozak
- **Omnipod**: profilis patikrinamas prieš Pod aktyvavimą, kad nebūtų veltui sugadinami Pod (#4534) @brianV
- **Medtronic**: pataisytas to paties kodavimo tipo rodymas nustatymų lange @mifi100
- **Medtronic**: paruoštos bendrosios pompų klasės (pasiruošimas Tandem) @andy-rozman
- **RileyLink**: kodavimo pataisymas (#4519) @mifi100
- **Equil**: išplėstas insulino pompų suderinamumas pagal serijos numerio priešdėlį (#4510) @hhfcvmars
- **Equil**: pridėtas žurnalų rašymas @MilosKozak
- **Diaconn G8**: pataisyta žurnalo sinchronizavimo klaida ir pridėtas programinės įrangos 3.58+ palaikymas @miyeongkim
- **Diaconn**: pataisytas laikinos bazės trukmės vienetų konvertavimas @miyeongkim
- **Diaconn**: istorijos sinchronizavimui naudojama commandQueue.loadEvents() @miyeongkim
- Leidžiama tiekti insuliną, kai ciklas sustabdytas, bet pompa pasiekiama @cschuijt

**Debesija / atsarginės kopijos**

- Pridėtas atsarginių kopijų kūrimas Google Drive @Angus-repo
- Naudotojo sąsaja informuojama apie debesies saugyklos klaidos būsenos pasikeitimą @Angus-repo
- Leidžiama vienu metu naudoti ir vietinę, ir debesies saugyklą @Angus-repo

**Tidepool**

- Patobulintas perėjimas prie Tidepool OAuth2 @MilosKozak
- Pataisyta neribotai trunkanti Tidepool BLOCKED būsena, pataisytas tuščių SSID atmetimas @michaeln-synapse

**NSClient**

- NSCv3: patobulintas pakartotinis prisijungimas @MilosKozak

**Wear OS**

- Vedlio rezultate rodomas naujas AIO, jei skaičiuojant naudojamas AIO @olorinmaia
- Pataisytas Wear BolusProgress su bendru kiekiu @Philoul

**Naudotojo sąsaja**

- Patobulinta vietų rotacijos piktograma ic_none @Philoul
- Pataisyta, kad būdavo nenaudojamas vietų rotacijos nustatymas „tvarkyti pompą“ @samfundev

**Prisidėjo**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Versija 3.4.0.0**

Išleidimo data: 31-12-2025

**Prieš atnaujindami:**

* Šiai versijai reikia Google Android 12.0 ar naujesnės. Prieš bandydami atnaujinti, patikrinkite savo telefono versiją.
* Atnaujinkite Android Studio į naujausią versiją arba, dar geriau, naudokite kūrimą naršyklėje.

**Naujos funkcijos**

* Veikimo režimas @MilosKozak
  * [Ciklo būsenos istorija](#AapsScreens-running-mode) rodoma terapijos skirtukuose
  * [Ciklo būsenos rodymas ir keitimas iš AAPSClient](#RemoteControl_aapsclient).<br>Pastaba: reikia nustatymo [NSClient > Sinchronizacija > Gauti veikimo režimo įvykius](#Preferences-nsclient-synchronization)
* [Nauji NGJ](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* [Vietų rotacijos](#Aapsscreens-site-rotation) palaikymas @Philoul
* Naujas [automatizacijos veiksmas](#automations-automation-action): SMB įjungimas arba išjungimas @MilosKozak
* Syai NGJ yra [patikimas šaltinis](#GettingStarted-TrustedBGSource) ir palaiko išplėstinį filtravimą @MilosKozak

**Wear OS patobulinimai**

* gerokai sumažintas baterijos naudojimas @MilosKozak
* naudotojo sąsajos patobulinimai ir pataisymai @olorinmaia
* beveik visiškai perrašytas kodas, kad atitiktų dabartinį bibliotekų lygį (anksčiau WearOS 2) @MilosKozak
* 2 nauji ekrano elementai išplėstiniams duomenims @Philoul
* Pereita prie modernaus ekrano elementų teikėjo su DataStore @MilosKozak

**Atminties nutekėjimo pataisymai**

* Pataisyti atminties nutekėjimai kode @MilosKozak
* Pridėtas LeakCanary atminties nutekėjimo ataskaitų siuntimas į Firebase Crashlytics @MilosKozak

**Pompų tvarkyklių patobulinimai**

* **DanaI**: pataisytos ryšio nutrūkimo problemos @MilosKozak
* **RileyLink**: ryšys pagreitintas sumažinant delsas @mifi100
* **Medtrum**: pridėtas pompos aktyvavimo laiko ir amžiaus rodymas @vanelsberg, slaptažodžio didžiųjų raidžių pataisymas @MilosKozak
* **Combo**: pataisytos testų lenktynių sąlygos (race conditions) @MilosKozak @dv1
* **Equil**: optimizuotas ryšys, sumažintas baterijos naudojimas @MilosKozak

**Nightscout sinchronizacija**

* Patobulintas dublikatų šalinimas, kai NS neveikia @MilosKozak

**Naudotojo sąsajos / patirties patobulinimai**

* įvairūs patobulinimai @MilosKozak @Philoul @olorinmaia

**Automatizavimas**

* Naujas SMB valdymo veiksmas – SMB įjungimas / išjungimas per automatizaciją @MilosKozak

**Testavimas**

* Pridėti išsamūs vienetų testai Equil, Eopatch, Dana ir Medtronic pompoms @MilosKozak
* Pagerintas testų stabilumas ir aprėptis keliuose moduliuose @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (naujo Tidepool autentifikavimo palaikymas) @MilosKozak

---

(version3321)=

## Versija 3.3.2.1

Išleidimo data: 13-08-2025

- Ištaisytas Omnipod Bluetooth ryšys Android 16
- CI procesas (kūrimas naršyklėje)
- Ištaisytas mmol-mgdl konvertavimas
- Ištaisytas neteisingas laiko pasirinkimas languose kai kuriose laiko juostose
- Ištaisytas raktų nuskaitymas paprastajame režime
- Ištaisytos trūkstamos prognozės Wear
- Patobulinta konfigūracija (ConfigBuilder)
- Patobulintas NSCv3 visas sinchronizavimas

---

(version3300)=

**Versija 3.3.2.0**

Išleidimo data: 27-03-2025

**Kaip atnaujinti**

* Šiai versijai sukurti reikia [Android Studio versijos „Meerkat“](#Building-APK-recommended-specification-of-computer-for-building-apk-file) arba naujesnės. Jei jau esate sukūrę 3.3.x versiją, turite dar kartą atnaujinti Android Studio.

(version-enforcement)=

**Nuo šios versijos pranešimai ir versijų privalomas atnaujinimas supaprastinti ir sušvelninti, jie veikia taip:**

*  Galiojimas nesibaigia, kai įrenginys neprisijungęs (nėra interneto ryšio). Tai reiškia, kad 60 ir 90 dienų papildomo laiko nebėra.
*  Pasibaigus galiojimui, privalomai įjungiamas LGS režimas
*  Įspėjimus / pranešimus gausite rečiau:
   - liko 28 ir daugiau dienų: kas 7 dienas
   - liko 27–14 dienų: kas 3 dienas
   - vėliau kartą per dieną
   - Pranešimas sukuriamas po vidurdienio, kad netrukdytų naktį
* Yra tik 2 pranešimų rūšys
   - Yra nauja versija (AAPS veikimui įtakos neturi)
   - Programos galiojimas baigsis tam tikrą dieną ateityje (AAPS veikimui vis dar įtakos neturi) / galiojimas baigėsi (AAPS persijungs į LGS režimą)

**Naujienos**

* SMS komanda RESTART @MilosKozak
* Profilio keitimo parametrai laikrodyje @olorinmaia
* Tamsaus režimo AAPS V2 ciferblatas @olorinmaia
* G7 duomenų mainų patobulinimai @olorinmaia
* Valdiklių konfigūravimas @MilosKozak
* Pasirinkimo mygtukų (radio buttons) sąsajos patobulinimai @olorinmaia
* Automatizacija: vietos pasirinkimas žemėlapyje @MilosKozak
* Versija matoma pagrindiniuose ekranuose @MilosKozak
* Privalomas kompiliavimas naudojant esamą git sistemą (jokių zip atsisiuntimų)
* Versija rodoma pagrindiniame ekrane @MilosKozak
* Tidepool įkėlimo patobulinimai @ConstantinMatheis

**Klaidų pataisymai**

* Dash susiejimo panaikinimo (unbonding) pataisymas @Andreas
* Garmin pataisymai @robertbuessow @suside
* Pataisytas AIO rodymas languose @olorinmaia
* Mokymo etapų rašybos ir patikros patobulinimai @MilosKozak
* Pataisytas emuliuotų laikinų bazių atvaizdavimas @MilosKozak
* Pataisytas saugos apėjimas @tdrkDev

---

**Versija 3.3.1.3**

Išleidimo data: 21-01-2025

**Klaidų pataisymai**

* Dash: susiejimas (bonding) nebūtinas (pagal numatytuosius nustatymus išjungtas) @MilosKozak
* Equil: pataisytas 10+U bolusas, signalų patobulinimai @EquilHack
* Garmin: laikrodžio patobulinimai @swissalpine
* Laikrodžio patobulinimai @olorinmaia
* Ciklo būsenos valdymas iš laikrodžio @tdrkDev
* Stabilumo patobulinimai

*  **Gali reikėti iš naujo atlikti [autentifikatoriaus sąranką](#sms-commands-authenticator-setup).**

---

**Versija 3.3.1.2**

Išleidimo data: 15-01-2025

**Kaip atnaujinti**

* Šiai versijai sukurti reikia [Android Studio versijos „Ladybug Feature Drop“](#Building-APK-recommended-specification-of-computer-for-building-apk-file) arba naujesnės. **Tai nėra tas pats, kas paprasta „Ladybug“.** Jei jau sukūrėte 3.3.x versiją, Android Studio turite atnaujinti dar kartą.

**Klaidų pataisymai**

* Dash: Android 15+ naudojamas susiejimas (bonding)
* Grąžintas Dexcom mygtukas pagrindiniame ekrane
* Equil: leidžiama pašalinti neveikiančią pompą
* Įspėjimas, kai DynISF koregavimo koeficientas lygus nuliui
* NSCv3: išspręstas WebSocket ryšys telefonuose, kurių laikas šiek tiek skiriasi
* SMS komandos: pataisytas vienkartinis slaptažodis (OneTimePassword). **Gali reikėti iš naujo atlikti [autentifikatoriaus sąranką](#sms-commands-authenticator-setup).**
* Pataisyta problema, kai kai kurių nustatymų nebebuvo galima redaguoti.
* Pataisytas pagrindinio slaptažodžio atstatymas su virtualia pompa.
* Pataisytas didelių nustatymų atsarginės kopijos failų importavimas.

---

**Versija 3.3.1.0**

Išleidimo data: 06-01-2025

**Naudotojo sąsajos pakeitimai**

* [Pridėtos spalvos, kad būtų galima atskirti AAPSClient ir AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Patobulintas naudotojo veiksmų išdėstymas ir piktogramos

**Kitos funkcijos**

* Nauja automatizacijos sąlyga: [žingsnių skaičius](#screen-heart-rate-steps) @Roman Rihter
* Leidžiama gauti viską per NSCv3 pilną sinchronizaciją (įskaitant anksčiau nesinchronizuotus duomenis, pvz., laikinas bazes) @MilosKozak
* NSClient v3: veikia pranešimai (_t. y._ iš AAPSClient į AAPS) @MilosKozak

**Techniniai pakeitimai ir klaidų pataisymai**

* Pataisytas Insight strigimas @philoul
* Pataisytas pernelyg daugybės deviceStatus įrašų kūrimas Nightscout @MilosKozak
* Pataisytas angliavandenių absorbavimas @MilosKozak
* Pataisyta pasirinkimo mygtukų (RadioButtons) ir žymimųjų langelių (CheckBoxes) spalva @MilosKozak
* Pataisyta DynISF procento perkėlimo klaida @MilosKozak
* Pašalintas ne vietoje rodomas DynISF pranešimas @MilosKozak
* Pataisyta ciferblatų klaida @philoul

---

**Versija 3.3.0.0**

Išleidimo data: 29-12-2024

**Pagrindinės funkcijos**

* **[Dinaminis JIF](../DailyLifeWithAaps/DynamicISF.md)** nebėra atskiras įskiepis – dabar tai [OpenAPS SMB](#Config-Builder-aps) įskiepio parinktis, be to, šiek tiek pasikeitė jo veikimas:
  * **Profilio keitimas** ir **profilio procentas** dabar atsižvelgiami **dinaminiame JIF** dinaminio jautrumo stiprumo atžvilgiu
  * Apskaičiuojamas paskutinių 24 val. vidutinis **JIF**, ir ši reikšmė naudojama boluso patarėjui bei **AAO** apskaičiavimui. **Profilio JIF** reikšmė visai nenaudojama (išskyrus atsarginį variantą, kai istorijos duomenų nėra)
  * Dinaminio JIF dokumentacijos puslapis perrašytas. Perskaitykite svarbų skyrių [Į ką atsižvelgti įjungiant dinaminį JIF](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [„SMB visada“ ir „SMB po angliavandenių“ įjungimas](#Open-APS-features-enable-smb-always) FreeStyle Libre 2 ir Libre 3 naudotojams
  * Pastaba: reikia naujausios xDrip+ arba Juggluco versijos.
* Naujos **automatizacijos** sąlygos
* Automatinis nustatymų eksportavimas

**Kaip atnaujinti**

* Prieš atnaujindami:
  * **<span style="color:red">Šiai versijai reikia Google Android 11.0 ar naujesnės</span>**. Prieš bandydami atnaujinti, patikrinkite savo telefono versiją.
  * Jei naudojate „seną“ Combo tvarkyklę su ruffy įrenginiu, prieš atnaujindami pereikite prie [integruotos Combo tvarkyklės](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
  * Atnaujinimo metu prarasite savo [papildomus grafikus](#AapsScreens-section-g-additional-graphs) pagrindiniame ekrane: jei reikia, užsirašykite dabartinę konfigūraciją, kad po atnaujinimo galėtumėte juos atkurti.
  * [Bluetooth ryšio problemos, su kuriomis kai kurie susiduria Android 15](../Getting-Started/Phones.md), šiuo leidimu **NEIŠSPRĘSTOS** (tai Android, o ne **AAPS** problema). Pataisymas pateiktas 3.3.1.2 versijoje.
  * Dėl Android apribojimų BYODA mygtukas pagrindiniame ekrane nebepasiekiamas. Tai pataisyta 3.3.1.2 versijoje.
* Atnaujinimo instrukcijos: vadovaukitės [atnaujinimo į naują versiją](../Maintenance/UpdateToNewVersion.md) vadovu.
  * Šiai versijai sukurti reikia [Android Studio versijos „Ladybug“](#Building-APK-recommended-specification-of-computer-for-building-apk-file) arba naujesnės. Jei jau turite įdiegtą senesnę Android Studio versiją, gali reikėti <span style="color:red">nustatyti JVM versiją 21</span>. Žr. [Android Studio trikčių šalinimas > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Patarimas: jei nenorite prarasti savo **AAPS** istorijos, VISADA atlikite ATNAUJINIMĄ, o NE PAŠALINIMĄ / ĮDIEGIMĄ. Atsargumo dėlei sukurkite dabartinių **AAPS** nustatymų ir senojo APK atsarginę kopiją, kad, jei kas nors nepavyktų, galėtumėte grįžti prie senos versijos.
* Po atnaujinimo:
  * Skirtuke „Servisas“ nustatykite naują [nustatymą „AAPS aplankas“](#preferences-maintenance-logdirectory).

**Išsamūs pakeitimai**

**NGJ ir pompos**

* [„SMB visada“ ir „SMB po angliavandenių“ įjungimas](#Open-APS-features-enable-smb-always) FreeStyle Libre 2 ir Libre 3 naudotojams @MilosKozak
* [Medtrum tvarkyklės](../CompatiblePumps/MedtrumNano.md) patobulinimai @jbr77rr
  * Ryšio patobulinimai, įskaitant naują nustatymą problemoms kai kuriuose išmaniuosiuose telefonuose apeiti
  * Aktyvavimo pradžioje rodomas rezervuaro lygis
  * Pataisyta klaida, kai aktyvavimas grįždavo į pradžią ir naudotojas negalėdavo jo užbaigti
  * Grįžtamasis ryšys apie sinchronizavimo būseną ir kiti paaiškinimai
* Nauja palaikoma pompa: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* Nauji palaikomi NGJ: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer ir [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Insight tvarkyklė perrašyta Kotlin kalba @Philoul
* Pašalinta sena nuo ruffy priklausanti Combo tvarkyklė

**Naudotojo sąsajos pakeitimai**

* Naujai įdiegus, pagal numatytuosius nustatymus įjungtas [paprastasis režimas](#preferences-simple-mode) @MilosKozak
* Naujos [greitojo vedlio](#Preferences-quick-wizard) parinktys @radicalb
  * Greitasis vedlys dabar naudoja tą pačią boluso skaičiavimo ir rodymo logiką kaip skaičiuotuvas. Dabar Greitajame vedlyje galite naudoti lauką „Angliavandenių laikas“ išankstiniam bolusui.
* Naujas [grafiko mastelio meniu](#aaps-screens-main-graph); [papildomų grafikų meniu](#AapsScreens-activate-optional-information) sąsajos patobulinimai @Philoul
* [ConfigBuilder išdėstymo patobulinimas](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * Skiltys dabar pagal numatytuosius nustatymus suskleistos. Norėdami išskleisti, naudokite rodyklę.
* Kintamas jautrumas matomas AAPSClient
* Boluso patarėjo sąsajos patobulinimai @kenzo44
* Pataisytas teksto rodymas pompų skirtukuose naudojant šviesią temą @jbr77rr

**Kitos funkcijos**

* [Automatinis nustatymų eksportavimas](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* Nauja [automatizacijos sąlyga](#automations-automation-triggers) @vanelsberg
  * Pod aktyvavimas (tik pompoms be vamzdelio)
* Naujos [automatizacijos sąlygos](#automations-automation-triggers) @jbr77rr
  * Kaniulės amžius, insulino amžius, baterijos amžius, jutiklio amžius, rezervuaro lygis, pompos baterijos lygis
* Leidžiama įvesti neigiamus angliavandenius @MilosKozak
* Naujas parametras [„AAPS aplankas“](#preferences-maintenance-settings) saugojimo aplankui, kitokiam nei numatytasis, pasirinkti.
* Leidžiami [insulino įrašai, kai pompa sustabdyta](#aaps-screens-buttons-insulin) @jbr77rr
* Atnaujintas [2 mokymo etapas](#objectives-objective2) @MilosKozak
  * Patikrinama, ar pagrindinis slaptažodis nustatytas ir žinomas
* Atsitiktiniai angliavandeniai testavimo režime @MilosKozak
* Pataisyta BPD skaičiavimo klaida @MilosKozak
* SMS komandos: leidžiama [**nesiųsti** SMS apie profilio keitimą](#sms-commands-too-many-messages), gautą iš NS @MilosKozak

**Išmanieji laikrodžiai**

* laikrodžio ir ciferblatų patobulinimai @Philoul @MilosKozak @olorinmaia
* Laikrodžio plytelės iš automatizacijos veiksmų @Philoul
* Sujungti AAPS, AAPSClient ir AAPSClient2 ciferblatai, kad būtų galima stebėti daugiau pacientų @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Techniniai pakeitimai**

* [pakeista žurnalų failų vieta](#Accessing-logfiles-accessing-logfiles)
* nauja vidinių modulių struktūra @MilosKozak
* duomenų saugojimo sluoksnis atskirtas nuo pagrindinio kodo @MilosKozak
* kūrimo failai perrašyti į kts @MilosKozak
* algoritmai perrašyti Kotlin kalba, kad veiktų sparčiau @MilosKozak
* daugybė naujų vienetų testų @MilosKozak ir kiti
* daugiau kodo konvertuota į Kotlin @MilosKozak
* naujas nustatymų valdymas, xml \-\> kotlin @MilosKozak
* nauja CI konfigūracija, CI vykdoma nuosavuose serveriuose @MilosKozak
* bibliotekos atnaujintos į naujausias versijas, toml @MilosKozak
* perėjimas prie kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [Versija 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Išleidimo data: 27-02-2024

Tai paskutinė versija, palaikanti Android 10. Jei negalite atnaujinti į Android 11, [atnaujinkite AAPS į 3.2.0.4](#update-aaps-3204).

**Pakeitimai**

- xDrip G7 palaikymas
- Medtrum pataisymai
- Automatizacijos piktogramos pataisymas
- 1 mokymo etapo įvykdymo pataisymas

---

(version3200)=

**Versija 3.2.0.0, skirta @Philoul**

Išleidimo data: 23-10-2023

**Svarbūs patarimai**

- Reikia NS 15
- Naudojant WebSocket NS v3 įskiepyje, terapijos įrašai, įvesti per NS naudotojo sąsają (pliuso mygtuku), ir kitų programėlių, naudojančių v1 API, įrašai į AAPS nesiunčiami. Tai bus pataisyta būsimame NS leidime. Kol NS viduje visiškai nepereis prie v3, AAPS ir AAPSClient visada naudokite tą patį klientą (v1 arba v3). Tas pats galioja ir pačioms AAPS bei AAPSClient.
- WebSocket v3 įskiepyje veikia panašiai kaip v1 įskiepyje. Kai WebSocket neįjungtas, AAPS reguliariai planuoja atsisiuntimus iš NS, todėl energijos sąnaudos turėtų būti mažesnės, nes NS nėra nuolat prijungtas. Kita vertus, tai reiškia vėlavimą keičiantis duomenimis. Prieš naudodami būtinai perskaitykite [čia](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) pateiktas svarbias kūrėjų komandos pastabas!
- Jei kaip NGJ šaltinį naudojate xdrip, po atnaujinimo dėl vidinių pakeitimų turite jį pasirinkti iš naujo
- Pirmajam mokymo etapui įveikti vietoje NS galima naudoti Tidepool
- Jei siunčiate duomenis į xDrip+, turite sukonfigūruoti xDrip sinchronizavimo įskiepį. Kad xDrip gautų KG reikšmes iš AAPS, kaip šaltinis turi būti pasirinktas „xDrip+ Sync Follower“
- Jei norite pereiti prie ComboV2 tvarkyklės, Ruffy turi būti pašalinta, o pompa iš naujo susieta su AAPS
- Norėdami naudoti DynISF įskiepį, turite pradėti 11 mokymo etapą (visi ankstesni turi būti baigti, kad būtų galima pradėti 11-ąjį)

**Pakeitimai**

- EOPatch2 / GlucomenDay pompos tvarkyklė @jungsomyeonggithub @MilosKozak
- ComboV2 pompos tvarkyklė (Ruffy nereikia) @dv1
- Medtrum Nano tvarkyklė @jbr7rr
- Korėjietiškos DanaI palaikymas @MilosKozak
- Glunovo NGJ palaikymas @christinadamianou
- G7 palaikymas @MilosKozak @rICTx-T1D @khskekec
- NSClient v3 įskiepis @MilosKozak
- Tidepool palaikymas @MilosKozak
- Glodinimo įskiepis @MilosKozak, @justmara, eksponentinis glodinimas @nichi (Tsunami), vidutinis glodinimas @jbr7rr
- DynamicISF įskiepis @Chris Wilson, @tim2000s
- Garmin ciferblatas ir pulso (HeartRate) palaikymas @buessow
- Naujas logotipas @thiagomsoares
- Naujas ciferblatas @Philoul
- pataisyta daugybė 3.1 versijos problemų
- leidžiama pridėti pastabas daugiau vietų @Sergey Zorchenko
- naudotojo sąsajos pataisymai @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- naujos SMS komandos LOOP LGS/CLOSED @pzadroga
- laikrodžio vertimai @Andries-Smit
- ryšys su xdrip perkeltas į atskirą modulį @MilosKozak
- vidiniai pakeitimai: atnaujintos bibliotekų versijos, perėjimas prie rx3, nauja modulių struktūra @MilosKozak
- Diaconn tvarkyklės pataisymai @miyeongkim
- daugiau duomenų bazės priežiūros parinkčių @MilosKozak
- AAPSClient rodo, ar pagrindinis telefonas prijungtas prie elektros tinklo @MilosKozak
- Boluso patarėjo pakeitimas. Jei NGJ nepasiekiamas, procentas ignoruojamas (t. y. naudojama 100%)
- perėjimas prie kts kūrimo sistemos @MilosKozak
- patobulinta CI integracija @MilosKozak @buessow
- testų sutvarkymas @ryanhaining @MilosKozak
- daugiau kaip 110 tūkst. naujų kodo eilučių, pakeista 240 tūkst. eilučių, pakeisti 6884 failai

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**Svarbios pastabos apie v3 ir v1 API naudojimą Nightscout su AAPS**

v1 yra senasis protokolas, naudojamas duomenims tarp NS svetainės ir NS serverio keistis. Jis turi daug apribojimų
- v1 siunčia tik 2 dienų duomenis
- v1 kiekvieno prisijungimo iš naujo metu siunčia visus 2 dienų duomenis
- WebSocket naudojimas privalomas = nuolatinis ryšys, didesnės baterijos sąnaudos
- dažnai nutrūkstant ryšiui su NS, ryšys pristabdomas 15 minučių, kad nebūtų sunaudojama daug duomenų

v3 yra naujas protokolas. Saugesnis ir efektyvesnis
- naudojant prieigos raktus (tokens) galima tiksliau apibrėžti prieigos teises
- protokolas efektyvesnis abiem pusėms (AAPS ir NS)
- Jis gali nuskaityti iki 3 mėnesių duomenų iš NS
- kiekviename įrenginyje galite pasirinkti naudoti arba nenaudoti WebSocket (naudojant – greitesni atnaujinimai, nenaudojant – mažesnės energijos sąnaudos, bet lėtesni atnaujinimai, t. y. minutės)
- NSClient nepristabdomas nutrūkus ryšiui

APRIBOJIMAI
- Su AAPS 3.2 turi būti naudojamas NS 15
- v3 nemato pakeitimų, atliktų v1 protokolu (tikriausiai tai bus išspręsta kurioje nors būsimoje NS versijoje)
- priešinga kryptimi, dėl seno neefektyvaus pakeitimų sekimo metodo, v1 mato v3 atliktus pakeitimus
- atminkite, kad NS viduje kol kas vis dar naudoja v1, todėl, jei naudojate v3, duomenų per NS svetainės sąsają įvesti negalima. Jei norite įvesti duomenis nuotoliniu būdu, turite naudoti AAPSClient arba SMS

REKOMENDUOJAMAS NUSTATYMAS
- dėl visų išvardytų priežasčių turėtumėte pasirinkti tik vieną metodą ir naudoti jį visuose įrenginiuose (atminkite, kad šio teksto rašymo metu visi kiti siuntėjai naudoja v1). Jei nusprendžiate pereiti prie v3, pasirinkite v3 AAPS ir visuose AAPSClient
- v3 teikiama pirmenybė dėl efektyvumo
- ar su v3 naudoti WebSocket, priklauso nuo jūsų pageidavimo
- LABAI rekomenduojama, kad visus duomenis rinktų AAPS ir siųstų juos į NS kaip vienintelis siuntėjas. Visi kiti įrenginiai / programėlės turėtų iš NS tik skaityti. Taip išvengsite konfliktų ir sinchronizavimo klaidų. Tai galioja ir KG duomenų perdavimui į NS naudojant Dexcom Share jungtį ir pan.

---

(version3100)=

**Versija 3.1.0**

Išleidimo data: 19-07-2022

[Versijų pastabos](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Versija 3.0.0**

Išleidimo data: 31-01-2022

[Versijų pastabos](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Versija 2.8.2.1

Išleidimo data: 05-10-2021

Tai paskutinė versija, palaikanti Android 8. [Versijos pastabos](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Versija 2.8.2**

Išleidimo data: 23-01-2021

[Versijų pastabos](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**Versija 2.8.1.1**

Išleidimo data: 12-01-2021

[Versijų pastabos](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Versija 2.8.0**

Išleidimo data: 01-01-2021

[Versijų pastabos](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Versija 2.7.0**

Išleidimo data: 24-09-2020

[Versijų pastabos](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Versija 2.6.1.4**

Išleidimo data: 04-05-2020

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Versija 2.6.1.3**

Išleidimo data: 03-05-2020

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Versija 2.6.1.2**

Išleidimo data: 19-04-2020

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Versija 2.6.1.1**

Išleidimo data: 06-04-2020

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Versija 2.6.1**

Išleidimo data: 21-03-2020

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Versija 2.6.0**

Išleidimo data: 29-02-2020

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Versija 2.5.1**

Išleidimo data: 31-10-2019

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Versija 2.5.0**

Išleidimo data: 26-10-2019

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Versija 2.3**

Išleidimo data: 25-04-2019

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Versija 2.2.2**

Išleidimo data: 07-04-2019

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Versija 2.2**

Išleidimo data: 29-03-2019

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Versija 2.1**

Išleidimo data: 03-03-2019

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Versija 2.0**

Išleidimo data: 03-11-2018

[Versijų pastabos](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Versija 1.0**

```{admonition} First version of **AAPS**
:class: note

Pirmoji bandomoji versija pradėta 2015 m., o pirmoji versija išleista 2016 m.

Tikslios šių versijų chronologijos šiuo metu nėra, tačiau kadangi šis klausimas buvo užduotas ne kartą, pateikiame ją čia.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
