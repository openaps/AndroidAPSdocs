# Konfigūracija (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
**Konfigūratorius** dabar vadinasi **Konfigūracija** ir yra **meniu** (☰). Žr. [Kas pasikeitė AAPS v4](#v4-changes).
```

**Konfigūracija** – tai vieta, kur pasirenkate, kurie įskiepiai yra aktyvūs (NGJ, pompa, DKS algoritmas, jautrumas, sinchronizacija, …) ir atidarote kiekvieną įskiepį bei jo nustatymus. [Apžvalga žingsnis po žingsnio](#configuration-v4) pateikta žemiau; likusioje puslapio dalyje išsamiai aprašyta kiekviena skiltis.

(configuration-v4)=
## Konfigūracija AAPS v4

**AAPS** v4 pagrindinio ekrano **viršutiniame kairiajame** kampe bakstelėkite **meniu** (☰) ir pasirinkite **Konfigūracija** (_„Nustatykite konfigūraciją (CGM, pompą, …) ir įjunkite funkcijas“_).

![Viršutinis kairysis meniu su punktu Konfigūracija](../images/v4/Configuration/configuration_menu.png)

Įskiepiai sugrupuoti pagal **kategorijas**, pavyzdžiui, _Glodinimas_, _Kalibravimas_, _Jautrumo nustatymas_, _DKS_, _Ryšys_ ir _Bendrieji_. Kiekviena kategorija yra kortelė. Kategorijos pavadinimas yra maža etiketė kortelės viršuje, o kiekvienas **įjungtas** įskiepis po ja turi savo eilutę dideliu tekstu (pvz., _DKS → OpenAPS SMB_). Kai įjungta daugiau nei trys įskiepiai, eilutė **+N** rodo, kiek jų yra daugiau. Kategorijoje be įjungto įskiepio rodoma _Nėra_.

- Bakstelėkite **įskiepio eilutę**, kad iš karto atidarytumėte tą įskiepį: jo ekraną arba, jei ekrano jis neturi, jo nustatymus.
- Bakstelėkite kortelės **keitimo mygtuką**, kad atidarytumėte kategoriją, kurioje įjungiate arba išjungiate įskiepius.

Ekranas **Konfigūracija** ir įskiepiai atidaromi be nustatymų slaptažodžio. Jei jūsų nustatymai [apsaugoti](#Preferences-settings-protection), slaptažodžio prašoma bakstelėjus keitimo mygtuką, nes būtent ten perjungiami įskiepiai.

![Konfigūracijos ekranas su įskiepių kategorijomis](../images/v4/Configuration/configuration_plugins.png)

Kategorijoje matote jai skirtus įskiepius. Kategorijose, kuriose galima pasirinkti tik vieną įskiepį, pasirenkate aktyvųjį; kai kuriose kategorijose galima pasirinkti kelis (_„Pasirinkite visus tinkamus.“_). Kiekvienas įskiepis turi du veiksmus:

- **Atidaryti įskiepį** – atidaro paties įskiepio ekraną.
- **Parametrai** – atidaro įskiepio nustatymus (nustatymai gali būti sugrupuoti į išskleidžiamas skiltis).

![Kategorija su įskiepiais, kurių kiekvienas turi „Atidaryti įskiepį“ ir „Parametrai“](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### Telefono piktograma – „sinchronizuota iš pagrindinio įrenginio“

Maža **telefono piktograma** šalia kategorijos ar nustatymo reiškia, kad šis punktas yra **sinchronizuojamas iš pagrindinio įrenginio** – jo reikšmė ar pasirinkimas į šį įrenginį perduodamas per NSClientV3 (Nightscout) kanalą.

**Kliente** (**AAPSClient**) šie elementai **sinchronizuojami su pagrindiniu įrenginiu**. Piktograma rodoma tik kliente, todėl jos nėra aukščiau esančiame ekrano vaizde, kuris padarytas pagrindinėje **AAPS** programėlėje. Kliente ji paprastai rodoma prie _Glodinimas_, _Kalibravimas_, _Jautrumo nustatymas_ ir _DKS_. Kaip tiksliai pagrindinis įrenginys ir klientai lieka suderinti ir kuriuos nustatymus galite keisti iš kurios pusės, aprašyta skyriuje [Pagrindinio įrenginio ↔ kliento valdymas](#client-master-config-prefs).

Ta pati piktograma rodoma ir **nustatymuose**, šalia atskirų sinchronizuojamų nustatymų. Toliau pateiktame pavyzdyje piktograma yra prie _Įsisavinimo ribinis laikas_; nustatymai be piktogramos nustatomi kiekviename įrenginyje atskirai:

![Įskiepio nustatymai – telefono piktograma žymi sinchronizuojamus nustatymus](../images/v4/ClientMaster/preferences_synced_icon.png)

Punktai **be** piktogramos nustatomi **kiekviename įrenginyje atskirai**. Svarbiausias pavyzdys – pats **NSClientV3 (Ryšys)** ryšys: **Nightscout URL** ir **prieigos raktas** kiekviename telefone nustatomi atskirai, todėl jie telefono piktograma **nežymimi**.

---

(Config-Builder-tab-or-hamburger-menu)=
## Įskiepio ekrano atidarymas

Kiekvieną įskiepio ekraną galima atidaryti vienu iš šių būdų (**AAPS** v3 skirtukų ir akies žymimojo langelio nebėra, žr. [Kas pasikeitė AAPS v4](#v4-changes)):

- **Konfigūracija** → bakstelėkite įskiepio eilutę jo kategorijos kortelėje arba atidarykite kategoriją keitimo mygtuku ir bakstelėkite **Atidaryti įskiepį**,
- apatinės navigacijos meniu **Valdymas** – dažniausiai naudojamiems ekranams (Profilis, Insulino nustatymai, Pompa, Automatizacija, Maistas...),
- [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md) mygtukas, kurį pridedate patys,
- **paieškos juosta** pagrindiniame ekrane.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## Profilis

Šio modulio išjungti negalima, nes jis yra pagrindinė **AAPS** dalis.

Kas sudaro jūsų **profilį**, paaiškinta puslapyje [Jūsų AAPS profilis](../SettingUpAaps/YourAapsProfile.md).

(insulin)=

(Config-Builder-insulin)=
## Insulinas

![Insulino nustatymai](../images/manage/insulin_settings.png)

**AAPS** 4 versijoje insulinas nebėra įskiepis, pasirenkamas **Konfigūracijoje**. Atidarykite **Valdymas → Insulino nustatymai** ir nustatykite naudojamą insuliną.

Insulino redaktoriuje galite:

- suteikite insulinui **Insulino pavadinimas**, kad jį būtų lengva atpažinti,
- nustatykite **Pikas** (laikas iki didžiausio insulino aktyvumo, minutėmis) ir **IVT** (insulino veikimo trukmė, valandomis): įveskite reikšmę arba naudokite mygtukus **–** / **+**,
- bakstelėkite **Įkelti piko reikšmę iš** mygtuką – **Novorapid** (75 min), **Fiasp** (55 min) arba **Lyumjev** (45 min) – ir vienu žingsniu bus įrašytas standartinis to insulino piko laikas.

Leidžiamos ribos yra tos pačios, kad ir kokį insuliną naudotumėte:

- **IVT**: nuo 5 iki 9 valandų (nuo 5 iki 10 valandų, jei naudotojo tipas yra **Nėščioji**). Kaip pasirinkti reikšmę, žr. [Insulino veikimo trukmė (IVT) ir pikas](#Config-Builder-insulin-dia).
- **Pikas**: nuo 35 iki 120 minučių.

Redaktoriaus apačioje rodomos **AIO** (aktyvus insulinas organizme) ir **Insulino aktyvumas** kreivės keičiasi, kai keičiate reikšmes, todėl iš karto matote, kaip jūsų nustatymai keičia insulino veikimą.

Daugiau informacijos apie **AAPS** rodomą insulino profilį rasite [čia](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### Naudojamo insulino keitimas (IVT arba pikas)

Insulinas, pažymėtas **AKTYVUS**, yra tas, kurį naudoja jūsų veikiantis profilis. Jo laukai yra pilki: jo redaguoti ar ištrinti negalima. Taip veikiančiame profilyje rodomas insulino pavadinimas visada atitinka tikrai naudojamus nustatymus.

Kaip pakeisti naudojamą IVT arba piką:

1. Atidarykite **Valdymas → Insulino nustatymai**. Jei ekranas atsidaro tik peržiūrai (viršutinėje juostoje yra **✏️ pieštukas**), bakstelėkite pieštuką ir atrakinkite nustatymus.
2. Bakstelėkite **+** (_Pridėti naują insuliną_). **AAPS** sukuria ekrane rodomo insulino kopiją.
3. Nustatykite naują **Pikas** ir (arba) **IVT**, tada bakstelėkite išsaugojimo piktogramą (viršuje dešinėje).
4. Bakstelėkite **▶** (_Aktyvuoti insuliną_) ir patvirtinkite. Naujas insulinas tampa **AKTYVUS**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** automatiškai prideda piką, IVT ir koncentraciją prie insulino pavadinimo (pavyzdžiui, _Fiasp 55m 8h U100_), todėl savo konfigūracijas atskirsite iš pirmo žvilgsnio.
```

Seną insuliną galite ištrinti, kai jis nebėra aktyvus.

### „Įkelti piko reikšmę iš“ mygtukai

**AAPS** 4 versijoje nebėra insulino tipų sąrašo, iš kurio būtų galima rinktis. Visiems insulinams naudojama ta pati eksponentinė aktyvumo kreivė; skiriasi tik jų **Pikas** ir **IVT**. Insulino redaktoriuje **Įkelti piko reikšmę iš** ruošiniai vienu palietimu įrašo rekomenduojamą dažniausiai naudojamų insulinų piką (maža ⓘ piktograma šalia **Įkelti piko reikšmę iš** parodo jų sąrašą su piko reikšmėmis). Vėliau **Pikas** ir **IVT** vis tiek galite pakoreguoti.

Piką keiskite nuo rekomenduojamos reikšmės tik tada, jei suprantate, kokį poveikį tai turės. Kreives suprasti padeda [insulino kreivės grafikas](#AapsScreens-insulin-profile).

#### Novorapid

![Insulino kreivė su Novorapid piku](../images/Profile/ConfBuild_Insulin_RAO.png)

- rekomenduojama Humalog, Novolog ir Novorapid (**AAPS** v3 vadinosi _Rapid-Acting Oref_)
- Pikas = 75 minutės po injekcijos

#### Fiasp

![Insulino kreivė su Fiasp piku](../images/Profile/ConfBuild_Insulin_URO.png)

- rekomenduojama Fiasp (**AAPS** v3 vadinosi _Ultra-Rapid Oref_)
- Pikas = 55 minutės po injekcijos

(Config-Builder-lyumjev)=
#### Lyumjev

![Insulino kreivė su Lyumjev piku](../images/Profile/ConfBuild_Insulin_L.png)

- rekomenduojama Lyumjev
- Pikas = 45 minutės po injekcijos

#### Pasirinktinis pikas

- **AAPS** 4 versijoje nėra atskiro insulino tipo „Oref be piko“: bet kokį **Pikas** (nuo 35 iki 120 minučių) įveskite tiesiai [insulino redaktoriuje](#Config-Builder-insulin), nenaudodami mygtukų.
- Pasirinktinis pikas naudingas, jei naudojate insuliną, kurio nėra sąraše, arba skirtingų insulinų mišinį.

(Config-Builder-insulin-dia)=
### Insulino veikimo trukmė (IVT) ir pikas

```{warning}
Kai veikia ciklas, sumažinus IVT ar piką, suleidžiamo insulino kiekis visada padidėja. IVT AAPS veikia kitaip nei komercinėse AID sistemose, o neatsargiai pakeitus šiuos nustatymus insulino dozės gali pasikeisti daug labiau arba daug mažiau, nei tikitės.
```

AAPS insulino veikimą laike apskaičiuoja matematine formule, kuri nustatoma **IVT** ir su ja glaudžiai susijusiu **piko** nustatymu. IVT yra teorinė trukmė, per kurią AIO sumažėja iki nulio, o pikas yra laiko momentas, kai insulino poveikis stipriausias. Taip gaunama AIO kreivė ir aktyvumo kreivė, kuri yra tiesiog AIO mažėjimo **greitis**.

Atminkite: kai AAPS veikia cikle, normalu, kad būna laikotarpių su [nuline laikina baze](#Open-APS-features-super-micro-bolus-smb). Šis trūkstamas bazinis insulinas visas atimamas iš AIO, todėl praktikoje AIO nukrenta iki nulio daug valandų anksčiau nei nustatyta IVT. [Boluso AIO ir bazės AIO](#aaps-screens-iob-cob-basal-sens) pagrindiniame ekrane galite peržiūrėti atskirai.

Norėdami nustatyti IVT ir piką, pagrindiniame ekrane bakstelėkite **Valdymas**, tada bakstelėkite **Insulino nustatymai**. AAPS aktyvią insulino konfigūraciją rodo taip:

![Insulino nustatymų pavyzdys](../images/manage/insulin_profile.png)

Šiame pavyzdyje pikas yra 55 minutės, IVT – 8 valandos, o [insulino koncentracija](#Insulin-Concentration) yra standartinė – 100 IU/ml.

Dėl aukščiau paaiškinto nulinės laikinos bazės poveikio ir AAPS naudojamos AIO mažėjimo formulės dauguma naudotojų nustato aiškiai ilgesnę IVT nei komercinėse sistemose. Apskritai daugeliui žmonių gerai tinka 9 val. **IVT**. Kai įgysite daugiau patirties su AAPS ir turėsite gerai suderintą profilį, galite pabandyti rasti individualius IVT ir piko nustatymus, remdamiesi toliau pateikta informacija.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

Kadangi valandinė bazė AAPS netiesiogiai veikia AIO mažėjimą, per didelė valandinė bazė gali paslėpti per ilgą IVT, ir atvirkščiai. Todėl verta pirmiausia kruopščiai sureguliuoti valandinę bazę ir tik tada keisti IVT ir piką. Be to, atminkite, kad IVT ir piko nustatymai veikia vienas kitą: IVT poveikis priklauso nuo piko, ir atvirkščiai.

Šie grafikai rodo tikslų IVT ir piko poveikį AIO kreivėms visame leistinų reikšmių intervale.

IVT keitimas:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

Piko keitimas:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

Galiausiai palyginimas, kai IVT ir pikas keičiami kartu. Abi reikšmės keičiamos tuo pačiu santykiu, todėl `49/35 ~ 7/5`. Arba panašiai `120/93 ~ 9/7`. Intervalai bus vienodi, nepriklausomai nuo pradinio IVT ar piko, jei santykinis pokytis abiem yra vienodas.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

Atkreipkite dėmesį: kai IVT ir pikas keičiami tokiu būdu, kiekvienas kreivės taškas pasislenka tuo pačiu santykiniu dydžiu.

````

#### Daugiau apie IVT ir piko nustatymą

- [Techniniai duomenys ir istorija iš AAPS pirmtako OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) (kodėl dažnai klystame nustatydami IVT ir kodėl tai svarbu) svetainėje Diabettech.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) (eksponentinės insulino kreivės ir Fiasp) svetainėje See My CGM (archyvas).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) (patikslintas Humalog modelis uždarame cikle) ir kiti straipsniai svetainėje Bionic Wookie, kuriuose Lyumjev, Fiasp, NovoRapid, Humalog rekomenduojama 9 val. IVT.

(Config-Builder-bg-source)=
## Glikemijos šaltinis
Pasirinkite naudojamą glikemijos šaltinį. Daugiau informacijos apie sąranką rasite puslapyje [Glikemijos šaltinis](../Getting-Started/CompatiblesCgms.md).

![Konfigūracija > Glikemijos šaltinis](../images/v4/Configuration/configuration_bg_source.png)

Slinkite žemyn, kad pamatytumėte kitus šaltinius:

![Konfigūracija > Glikemijos šaltinis, tęsinys](../images/v4/Configuration/configuration_bg_source_2.png)

![Konfigūracija > Glikemijos šaltinis, sąrašo pabaiga](../images/v4/Configuration/configuration_bg_source_3.png)

- [xDrip+](../CompatibleCgms/xDrip.md) – taip pat suderinamoms programėlėms, pavyzdžiui, [Juggluco](../CompatibleCgms/Juggluco.md)
- [NSClient glikemija](../CompatibleCgms/CgmNightscoutUpload.md) – tik jei tiksliai žinote, ką darote, žr. [Suderinami NGJ](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp – palaikoma tik 4.15.57 ir naujesnė versija
- [BYODA (Build Your Own Dexcom App)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- MicroTech CGM App – Aidex / LinX NGJ
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) – Tomato programėlė MiaoMiao įrenginiui
- [Glunovo](https://infinovo.com/) – Glunovo programėlė Glunovo NGJ sistemai
- Intelligo – Intelligo programėlė
- Syai/Ottai – Syai ir Ottai programėlėms (žr. [Syai Tag](../CompatibleCgms/SyaiTagX1.md) ir [Ottai](../CompatibleCgms/OttaiM8.md))
- SI App – modifikuota SI App arba Sibionics App programėlė Sibionics NGJ
- Sino App – modifikuota programėlė Sinocare NGJ
- Pranešimų skaitytuvas – nuskaito gliukozės reikšmes iš pranešimų, kuriuos rodo oficialios NGJ programėlės (Dexcom, Medtronic, Eversense ir kt.)
- Instara – Instara programėlė
- Atsitiktinė glikemija – generuoja atsitiktinius glikemijos duomenis testavimui. Ją galima įjungti tik inžinerinio režimo (kūrėjo) versijoje su **Virtuali pompa**, todėl įprastoje **AAPS** versijoje jos naudoti negalima.

## Glodinimas

![Konfigūracija > Glodinimas](../images/v4/Configuration/configuration_smoothing.png)

Žr. [Gliukozės duomenų glodinimas](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Kalibravimas

Pasirinkite, kaip **AAPS** apdoroja iš jutiklio gaunamas reikšmes:

- **Be kalibravimo**: jutiklio reikšmės naudojamos tokios, kokios yra. Rinkitės šį nustatymą, jei jutiklis yra gamykliškai sukalibruotas ir rodo tiksliai. Tai numatytasis nustatymas.
- **Tiesinis kalibravimas**: **AAPS** pataiso jutiklio reikšmes pagal nuolydį ir poslinkį, kuriuos apskaičiuoja iš jūsų matavimų iš piršto.

Kaip naudoti **Tiesinis kalibravimas**:

1. Kategorijoje **Kalibravimas** pasirinkite **Tiesinis kalibravimas**.
2. Įvedę naują jutiklį, įrašykite jutiklio pakeitimą: kalibravimo ekrane naudokite **Įrašyti jutiklio pakeitimą** arba skiltyje „Terapija“ įveskite NGJ jutiklio įvedimą. Taip **AAPS** sužino, kada prasidėjo jutiklio sesija. Jei **AAPS** pastebi ilgesnę nei 30 minučių pertrauką tarp reikšmių, jis gali paprašyti pažymėti jutiklio pakeitimą; šis prašymas rodomas tik pagrindiniame įrenginyje, ne kliente.
3. Atidarykite įskiepį ir bakstelėkite **Kalibruoti**. Įveskite matavimo iš piršto reikšmę. **AAPS** susieja ją su jutiklio reikšme iš paskutinių 10 minučių.

Kalibravimas priimamas tik tada, kai:

- užregistruotas jutiklio pakeitimas ir nuo jo praėjo bent **2 valandos** (įšilimas),
- jūsų gliukozė yra stabili. Jei ji keičiasi per greitai, dialogo lange tai parašoma ir parodoma riba,
- yra NGJ rodmuo iš paskutinių 10 minučių,
- jis skirtas dabartiniam momentui. Senesnių matavimų iš piršto įvesti negalima.

Kaip veikia korekcija:

- **AAPS** per dabartinio jutiklio poras nubrėžia tiesę: `corrected value = slope × sensor value + offset` (pakoreguota reikšmė = nuolydis × jutiklio reikšmė + poslinkis).
- Naujesnės poros turi didesnį svorį nei senesnės: 2 dienų senumo poros svoris yra apie 37 %, 4 dienų senumo – apie 14 %. Todėl tiesė seka jūsų jutiklį, kai jo reikšmės pamažu nukrypsta.
- Reikia bent **2 porų**.
- Jei poros yra arti viena kitos (skirtumas mažesnis nei 54 mg/dL / 3 mmol/l), reikšmės tik paslenkamos (poslinkis, be nuolydžio).
- Nuolydis laikomas tarp 0,55 ir 1,6. Nuolydis už šio intervalo ribų apribojamas iki artimiausios reikšmės.
- Saugumo riba: jei korekcija ties 100 mg/dL (5,5 mmol/l) būtų didesnė nei ±30 mg/dL (1,7 mmol/l), korekcija netaikoma. Tai apsaugo jus nuo klaidingo įrašo.

Ką tai keičia:

- Pakoreguota reikšmė naudojama visur: glikemija pagrindiniame ekrane, grafike ir cikle. Pačios jutiklio reikšmės nekeičiamos. Korekcija pritaikoma papildomai, taip pat ir ankstesnėms dabartinio jutiklio reikšmėms.
- Naujas jutiklio pakeitimas pradeda nuo nulio. Ankstesnių jutiklių poros nebeskaičiuojamos.
- Grafike kalibravimas rodomas kaip žymeklis ties matavimo iš piršto reikšme.
- Kalibravimai sinchronizuojami per Nightscout, todėl jūsų klientai rodo tas pačias pakoreguotas reikšmes.

Įrašų tikrinimas ir šalinimas:

- **Atidaryti įskiepį** rodo būseną (pavyzdžiui, _Slope 0.85, mid-range correction -0.4_), jūsų porų diagramą su tiese ir įrašų sąrašą.
- Jei įrašas klaidingas (pavyzdžiui, ant piršto buvo cukraus), bakstelėkite šiukšliadėžės piktogramą šalia jo. Tiesė iš karto apskaičiuojama iš naujo.

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+ turi savo kalibravimą. Kalibruokite tik vienoje vietoje, kad jutiklio reikšmės nebūtų koreguojamos du kartus.
```

```{admonition} Calibrate with care
:class: warning
Klaidinga matavimo iš piršto reikšmė lemia klaidingas gliukozės reikšmes, todėl ir klaidingas insulino dozes. Prieš matuodami nusiplaukite rankas ir nekalibruokite, kai jūsų gliukozė greitai keičiasi.
```

![Konfigūracija > Kalibravimas](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## Pompa
Pasirinkite pompą, kurią naudojate. Daugiau informacijos apie nustatymą rasite puslapyje [Suderinamos pompos](../Getting-Started/CompatiblePumps.md).

![Konfigūracija > Pompa](../images/v4/Configuration/configuration_pump_list_1.png)

Slinkite žemyn, kad pamatytumėte visas pompų tvarkykles:

![Konfigūracija > Pompa, tęsinys](../images/v4/Configuration/configuration_pump_list_2.png)

![Konfigūracija > Pompa, tęsinys](../images/v4/Configuration/configuration_pump_list_3.png)

![Konfigūracija > Pompa, sąrašo pabaiga](../images/v4/Configuration/configuration_pump_list_4.png)

Kai pasirenkate kitą pompą, **AAPS** paprašo patvirtinti pakeitimą:

![Įskiepio keitimo patvirtinimas](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- DanaR Korean (DanaR, skirta Korėjos rinkai)
- DanaRv2 (DanaR su neoficialia atnaujinta programine įranga)
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod – [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash – [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- Virtuali pompa: atviras ciklas – tik **AAPS** pasiūlymai
  - kai žengiate pirmuosius žingsnius su **AAPS**, per pirmuosius [mokymo etapus](../SettingUpAaps/CompletingTheObjectives.md)
  - pompai, kuri dar neturi tvarkyklės

(config-builder-wrong-pump-data)=
### Pranešimas: „Duomenys gaunami iš kitos pompos“

**AAPS** įsimena pompą, prie kurios yra prijungtas (pompos tipą ir serijos numerį). Jei gauna duomenis iš kitos pompos, pavyzdžiui, kai jūsų pompa buvo pakeista nauja to paties modelio pompa, rodo šį pranešimą ir tos pompos duomenų nepaiso:

![Duomenys gaunami iš kitos pompos](../images/Screen_DifferentPump.png)

Norėdami naudoti naują pompą, pakeiskite pompos tvarkyklę: pasirinkite **Virtuali pompa**, patvirtinkite, tada vėl pasirinkite savo pompą. Tada **AAPS** užregistruoja pompą, prie kurios yra prijungtas dabar.

(Config-Builder-sensitivity-detection)=

## Jautrumo nustatymas

![Konfigūracija > Jautrumo nustatymas](../images/v4/Configuration/configuration_sensitivity_detection.png)

Pasirinkite jautrumo nustatymo tipą. Daugiau apie skirtingus variantus [skaitykite čia](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). Jis nuolat analizuoja duomenų istoriją ir atlieka korekcijas, jei atpažįsta, kad į insuliną reaguojate jautriau (arba, atvirkščiai, rezistentiškiau) nei įprastai. Daugiau apie tai, kaip apskaičiuojamas pats jautrumo santykis, rasite skyriuje [Pagrindinės AAPS funkcijos > Autosens](#Open-APS-features-autosens).

Savo jautrumą galite matyti pagrindiniame ekrane [papildomame grafike](#AapsScreens-section-g-additional-graphs): pasirinkite SENS% ir stebėkite baltą liniją. Atminkite: kad jautrumo nustatymas / [Autosens](#Open-APS-features-autosens) galėtų automatiškai koreguoti suleidžiamo insulino kiekį, turite būti pasiekę [8 mokymo etapą](#objectives-objective8). Kol nepasiekėte šio mokymo etapo, Autosens procentas / linija grafike rodomi tik informacijai.

### Angliavandenių įsisavinimo parametrai
Naudojant **Jautrumo nustatymo algoritmas Oref1**, minimalus angliavandenių poveikis yra fiksuotas nustatymas **SMB minimalus 5 min angliavandenių poveikis** (numatytoji reikšmė 8). Naudojant **Jautrumo nustatymo algoritmas AAPS** ir **Jautrumas pagal svertinį vidurkį**, **AAPS** jį apskaičiuoja pagal kiekvieną valgį ir nustatymą **Ilgiausia įsisavinimo trukmė**. Keičiant jautrumo įskiepį arba algoritmą, nieko keisti rankiniu būdu nereikia. Žr. [min_5m_carbimpact](#Preferences-min_5m_carbimpact). Kai [angliavandenių įsisavinimo](../DailyLifeWithAaps/CobCalculation.md) negalima dinamiškai apskaičiuoti pagal jūsų glikemijos pokyčius, angliavandeniams taikomas numatytasis mažėjimo greitis. Iš esmės tai yra atsarginis saugiklis.

(Config-Builder-aps)=
## APS

![Konfigūracija > DKS](../images/v4/Configuration/configuration_aps.png)

Pasirinkite norimą APS algoritmą terapijos koregavimui. Pasirinkto algoritmo veikimo detales galite peržiūrėti per **Atidaryti įskiepį**.
- OpenAPS AMA
  - Advanced Meal Assist (pažangi pagalba valgant): senesnis algoritmas, kurio neberekomenduojama naudoti.
  - Paprastai tariant, jo nauda tokia: susileidus boluso valgiui, sistema gali greičiau nustatyti didesnę laikiną bazę, JEI patikimai įvedate angliavandenius.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus (supermikrobolusas): naujausias algoritmas, rekomenduojamas visiems naudotojams.
  - Skirtingai nei AMA, SMB gliukozei valdyti daugiausia naudoja ne laikinas bazes, o mažus **supermikrobolusus** (SMB).
  - Pastaba: šį algoritmą rekomenduojama naudoti nuo pat pradžių, nors SMB iš tikrųjų nebus leidžiami, kol nepasieksite [9 mokymo etapo](#objectives-objective9).
- [Automatinis JIF](#Open-APS-features-auto-isf)
  - Eksperimentinis algoritmas patyrusiems naudotojams. Jis rodomas sąraše tik baigus mokymo etapus.

Pereinant nuo AMA prie SMB algoritmo, _min_5m_carbimpact_ keisti rankiniu būdu nereikia: SMB nustatymas yra atskiras, su savo numatytąja reikšme **8**. Jį rasite čia: [Nustatymai → Angliavandenių įsisavinimo parametrai](#Preferences-min_5m_carbimpact).

## Ciklas

Šio modulio išjungti negalima, nes jis yra pagrindinė **AAPS** dalis.

![Konfigūracija > Ciklas](../images/v4/Configuration/configuration_loop.png)

## Apribojimai

![Konfigūracija > Apribojimai](../images/v4/Configuration/configuration_constraints.png)

### Mokymo etapai

**AAPS** turi mokymo programą (mokymo etapų seką), kurią turite atlikti žingsnis po žingsnio. Ji turėtų saugiai padėti jums nustatyti uždaro ciklo sistemą.

Daugiau informacijos rasite puslapyje [Mokymo etapų atlikimas](../SettingUpAaps/CompletingTheObjectives.md).

## Ryšys

Šioje kategorijoje (**AAPS** v3 ji vadinosi **Sinchronizacija**) pasirenkate, ar ir kur **AAPS** turi siųsti jūsų duomenis.

![Konfigūracija > Ryšys](../images/v4/Configuration/configuration_communication.png)

Slinkite žemyn, kad pamatytumėte likusį sąrašą:

![Konfigūracija > Ryšys, tęsinys](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

Gali būti naudojamas kaip [ataskaitų serveris](../SettingUpAaps/SettingUpTheReportingServer.md) ir (arba) [nuotoliniam stebėjimui](../RemoteFeatures/RemoteMonitoring.md), [nuotoliniam valdymui](../RemoteFeatures/RemoteControl.md).

Kaip nustatyti NSClientV3 sinchronizaciją, žr. [Sinchronizacija su ataskaitų serveriu](#SetupWizard-synchronization-with-the-reporting-server-and-more).

### Tidepool

Gali būti naudojamas kaip [ataskaitų serveris](../SettingUpAaps/SettingUpTheReportingServer.md).

Žr. [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

Naudojamas duomenims, pavyzdžiui, gliukozės reikšmėms ir terapijos įrašams, **siųsti** į xDrip+ tame pačiame telefone. Jo nustatymuose taip pat yra **Siųsti būseną į xDrip+** – būsenos eilutė su AIO ir AAO, kurią rodo xDrip+ ir kai kurios laikrodžių programėlės.

### Open Humans

Žr. [Open Humans duomenų įkėlimas](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Išmanieji laikrodžiai
Stebėkite ir valdykite **AAPS** iš Wear OS laikrodžio. Kaip nustatyti laikrodį, paaiškinta puslapyje [Wear OS išmanusis laikrodis](../WearOS/WearOsSmartwatch.md). Įjungę įskiepį, jo parinktis pasirinkite skiltyje [Nustatymai > Išmanieji laikrodžiai](#preferences-wear). Kaip naudotis laikrodžiu, paaiškinta puslapyje [AAPS valdymas Wear OS išmaniuoju laikrodžiu](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### Išorinės susietos programėlės

Transliuoja **AAPS** būsenos duomenis telefone, kad kitos jame įdiegtos programėlės galėtų juos rodyti, pavyzdžiui, laikrodžių ar valdiklių programėlės. Transliuojami duomenys: gliukozė ir tendencija, AIO, AAO, valandinė bazė ir laikina bazė, profilio pavadinimas, ciklo būsena, telefono ir pompos baterija, rezervuaro lygis ir boluso eiga. Įjunkite tik tada, jei šių duomenų prašo jūsų naudojama susieta programėlė.

Žinomos programėlės, kurios skaito šiuos duomenis: [WatchDrip+](https://bigdigital.home.blog/) (Xiaomi ir Amazfit laikrodžiai), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (Wear OS komplikacijos ir valdikliai, taip pat Android Auto per GlucoDataAuto) ir G-Watch programėlė. Jų nustatymas aprašytas puslapyje [Išmanieji laikrodžiai ir AAPS](#watches-external-companion-apps). Kai kurios jų taip pat naudoja aukščiau aprašyto **xDrip** įskiepio nustatymą **Siųsti būseną į xDrip+**, kad rodytų būsenos eilutę su AIO ir AAO.

Ankstesnėse versijose šis įskiepis vadinosi **Samsung Tizen**, pagal [G-Watch programėlę Samsung Tizen laikrodžiams](#Watchfaces-tizen), kuriai jis iš pradžių buvo sukurtas.

### Garmin

Susiejimas su Garmin (Fenix, Edge...)
## Terapija
Atidarykite **meniu** (☰) ir pasirinkite [Terapijos istorija](#aaps-screens-treatments), kad pamatytumėte užregistruotą terapiją. Jei norite pakeisti ar ištrinti įrašą (pvz., suvalgėte mažiau angliavandenių, nei tikėjotės), pasirinkite „Pašalinti“ ir įveskite naują reikšmę (jei reikia, pakeiskite laiką) per **Terapija → Angliavandeniai** apatinėje navigacijoje (žr. [Angliavandeniai](#screens-bolus-carbs)).

## Bendra informacija

**AAPS** 4 versijoje **Konfigūracijos** kategorijoje **Bendrieji** yra tik **Autotune**. Kitos toliau aprašytos funkcijos pasiekiamos visada ir jų čia įjungti nebereikia; kiekvienoje pastraipoje nurodyta, kur jas rasti.

![Konfigūracija > Bendrieji](../images/v4/Configuration/configuration_general.png)

### Pagrindinis ekranas

**AAPS** [pagrindinis ekranas](#AapsScreens-the-homescreen) nebėra įskiepis ir **Konfigūracijoje** neturi savo nustatymų. Anksčiau čia buvusios parinktys dabar yra **Nustatymuose** (krumpliaračio piktograma): [Dialoguose rodyti pastabas](#Preferences-show-notes-field-in-treatments-dialogs), [Būklės indikatoriai](#Preferences-status-lights) ir boluso patarėjo naudojamas [Boluso procentas](#Preferences-deliver-this-part-of-bolus-wizard-result). **AAPS** 3.x superboluso parinkties **AAPS** 4 versijoje [nustatymuose nėra](#Preferences-advanced-settings-overview).

(Config-Builder-actions)=
### Veiksmai

**AAPS** 3.x skirtuko Veiksmai nebėra. Jo mygtukai dabar yra meniu **Valdymas** – žr. [Kur dingo skirtukas Veiksmai?](#screens-action-tab).

### Automatizavimas

**Valdymas → Automatizacija** leidžia tvarkyti jūsų [automatizacijas](../DailyLifeWithAaps/Automations.md), pradedant nuo [10 mokymo etapo](#objectives-objective10).

(Config-Builder-sms-communicator)=
### SMS komandos
Leidžia nuotoliniams prižiūrintiems asmenims valdyti kai kurias **AAPS** funkcijas SMS žinutėmis. Daugiau informacijos apie nustatymą rasite puslapyje [SMS komandos](../RemoteFeatures/SMSCommands.md).

### Maistas
**Valdymas → Maistas** rodo maisto ruošinius, aprašytus Nightscout maisto duomenų bazėje. Daugiau informacijos apie nustatymą rasite [Nightscout Readme](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods).

Pastaba: šių įrašų negalima naudoti **AAPS** skaičiuoklėje. (Tik peržiūra)

(Config-Builder-autotune)=
### Autotune

Galite įjungti Autotune, žr. [čia](../AdvancedOptions/Autotune.md).

### Servisas

Atidarykite **meniu** (☰) ir pasirinkite **Servisas**, kad eksportuotumėte / importuotumėte nustatymus ir tvarkytumėte žurnalo failus.

![Serviso ekranas, žurnalo failai](../images/screens/maintenance.png)

![Serviso ekranas, failų tvarkymas](../images/screens/maintenance_2.png)

![Serviso ekranas, duomenų bazės tvarkymas](../images/screens/maintenance_3.png)

### Konfigūracija

Dabar vadinasi **Konfigūracija**: tai šis puslapis.