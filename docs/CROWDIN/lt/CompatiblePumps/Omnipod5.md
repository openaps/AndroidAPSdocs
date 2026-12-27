(omnipod5)=
# Omnipod 5

Šie nurodymai skirti **Omnipod 5** Pod naudoti su **AAPS**.

```{admonition} In development
:class: warning
Omnipod 5 tvarkyklė dar kuriama. Ji dar neįtraukta į išleistą **AAPS** versiją ir veikia tik bandomosiose versijose. Iki išleidimo šiame puslapyje aprašyti ekranai ir žingsniai dar gali pasikeisti.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Kaip AAPS naudoja Omnipod 5

Omnipod 5 tvarkyklė veikia beveik taip pat kaip [Omnipod DASH tvarkyklė](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** prie Pod jungiasi per telefono Bluetooth. RileyLink ar kito tilto įrenginio nereikia.
- **AAPS** prisijungia tik tam, kad išsiųstų komandą (pavyzdžiui, bolusą arba **laikiną bazę**) arba nuskaitytų Pod būklę, ir iškart atsijungia.
- **AAPS** valdo Pod kaip įprastą pompą: nustato valandines bazes, **laikinas bazes**, bolusus ir **SMB**. Paties Pod automatinis režimas niekada nenaudojamas.
- Dozės ir ribos tokios pat kaip DASH: bolusai 0,05 V žingsniais, valandinė bazė 0,05 V/val. žingsniais (mažiausiai 0,05 V/val.), **laikinos bazės** iki 30 V/val. ir iki 12 valandų.
- Ištęsti bolusai nepalaikomi.

Pagrindinis skirtumas nuo DASH yra **asmeninis sertifikatas**. **AAPS** jo reikia, kad galėtų susieti Omnipod 5 Pod. Jį gaunate vieną kartą, prieš aktyvuodami pirmąjį Pod, prisijungę su savo GitHub paskyra (žr. [Gaukite Omnipod 5 sertifikatą](#omnipod5-certificate)).

(omnipod5-requirements)=
## Reikalavimai

- Omnipod 5 Pod.
- Suderinamas Android telefonas su Bluetooth Low Energy (žr. [Telefonai](../Getting-Started/Phones.md)).
- **AAPS** versija, kurioje yra Omnipod 5 tvarkyklė.
- [GitHub paskyra](#omnipod5-github-account) su patvirtintu el. pašto adresu, ne jaunesnė nei 7 dienų.
- Interneto ryšys telefone, kai pirmą kartą aktyvuojate Pod.
- Palaikomas [nuolatinis gliukozės jutiklis (NGJ)](../Getting-Started/CompatiblesCgms.md), kaip įprasta prijungtas prie **AAPS**.

### Saugumas pirmiausia

Nejunkite **AAPS** prie Pod pirmą kartą, jei neturite:

1. Atsarginių Pod (3 ar daugiau).
2. Atsarginio insulino ir priemonių injekcijoms.
3. Veikiančio Omnipod 5 valdiklio ar programėlės, jei **AAPS** sugestų.

### Pod bendrauja tik su AAPS

Pod valdyti gali tik tas įrenginys, kuris jį aktyvavo. Kai **AAPS** aktyvavo Pod, su tuo Pod nebegalite naudoti savo Omnipod 5 valdiklio ar programėlės. Vis tiek pasilikite valdiklį ar programėlę kaip atsarginę priemonę kitam Pod.

### Pod tiekia insuliną ir be AAPS

Aktyvuodama Pod, **AAPS** įrašo į jį jūsų aktyvaus [**profilio**](../SettingUpAaps/YourAapsProfile.md) valandines bazes. **AAPS** nustatytos **laikinos bazės** veikia ribotą laiką. Jei telefonas praranda ryšį su Pod, pasibaigus **laikinai bazei** Pod grįžta prie šių valandinių bazių.

### Profilio apribojimai

Galioja tie patys apribojimai kaip DASH:

- **AAPS** profiliai palaiko tik valandines bazes, kurios prasideda pilną valandą. Valandinę bazę, kuri prasideda 09:30, reikia perkelti į 09:00 arba 10:00.
- 0 V/val. valandinės bazės **profilyje** nepalaikomos. Vietoj to naudokite nulinę **laikiną bazę**, **Atjungti pompą** arba **Sustabdyti ciklą**.

(omnipod5-select)=
## Omnipod 5 pasirinkimas AAPS

1. Atidarykite **meniu** (☰) viršutiniame kairiajame pagrindinio ekrano kampe ir pasirinkite **Konfigūracija**.
2. Bakstelėkite **Pompa** ir pasirinkite **Omnipod 5** (*„Omnipod 5 pompos integracija.“*).
3. Kortelėje **Omnipod 5** dabar rodomi du mygtukai:
   - **Nustatymai** atidaro [Omnipod 5 nustatymus](#omnipod5-settings).
   - **Atidaryti įskiepį** atidaro [Omnipod 5 pompos ekraną](#omnipod5-pump-screen).

![Omnipod 5 įskiepis, pasirinktas skiltyje Konfigūracija > Pompa](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5 pompos ekranas

Atidarykite jį per **Valdymas** > **Pompa** arba mygtuku **Atidaryti įskiepį** kortelėje **Omnipod 5**. Čia aktyvuojate ir išjungiate Pod, atnaujinate Pod būklę ir peržiūrite Pod istoriją.

Kai aktyvaus Pod nėra, lauke **Pod būklė** rodoma **Nėra aktyvaus Pod** ir rodomas mygtukas **Aktyvuoti Pod**:

![Omnipod 5 pompos ekranas be aktyvaus Pod](../images/v4/Pumps/omnipod5_pump_screen.png)

Kai Pod aktyvus, ekrane rodoma Pod informacija ir mygtukas **Išjungti Pod**:

![Omnipod 5 pompos ekranas su aktyviu Pod](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Laukai ir mygtukai tokie patys kaip DASH pompos ekrane: žr. [Laukai](#omnipod-dash-tab) ir po juo esantį mygtukų sąrašą. Keletas pastabų:

- **Insulino tiekimo būklė** rodoma tik inžinerinio režimo versijose.
- **Rezervuaras** rodo *Liko daugiau nei 50,00 V*, kol Pod lieka mažiau nei 50 vienetų. Tada rodomas tikslus kiekis.
- Po Pod gedimo lauke **PDM pranešimai** gedimas rodomas taip, kaip jį būtų parodžiusi Omnipod 5 programėlė, pavyzdžiui, *Aptiktas užsikimšimas*, *Pod baigėsi insulinas*, *Pod naudojimo pabaiga*, *Pod išsijungė* arba *Pod klaida*.
- Mygtuko Pod sustabdyti nėra. Jei norite kuriam laikui sustabdyti insulino tiekimą, nustatykite nulinę **laikiną bazę**.

Piktograma **Nustatymai** (krumpliaratis) viršutiniame dešiniajame kampe atidaro [Omnipod 5 nustatymus](#omnipod5-settings).

(omnipod5-certificate)=
## Gaukite Omnipod 5 sertifikatą

**AAPS** reikia asmeninio sertifikato, kad galėtų susieti Omnipod 5 Pod. Jį gaunate vieną kartą, prisijungę su GitHub. Po to naujus Pod galite aktyvuoti be interneto ryšio.

Šio žingsnio pradėti patiems nereikia: kai paspaudžiate **Aktyvuoti Pod**, o sertifikatas dar neįdiegtas, **AAPS** pirmiausia atidaro ekraną **Importuoti sertifikatą**.

(omnipod5-github-account)=
### Jūsų GitHub paskyra

Naudokite tą GitHub paskyrą, su kuria kuriate **AAPS**. Paskyra turi:

- turėti **patvirtintą el. pašto adresą**: turite būti paspaudę patvirtinimo nuorodą, kurią jums atsiuntė GitHub,
- būti ne jaunesnė nei **7 dienų**.

Jei GitHub paskyros dar neturite, žr. [AAPS kūrimas](../SettingUpAaps/BuildingAaps.md). Susikurkite ją bent savaitę prieš tai, kai planuojate pradėti naudoti Omnipod 5.

### Žingsniai

1. Įsitikinkite, kad telefonas prijungtas prie interneto. Atidarykite Omnipod 5 pompos ekraną ir paspauskite **Aktyvuoti Pod**.

   Jei interneto ryšio nėra, **AAPS** rodo *Nepavyko prisijungti. Omnipod 5 sertifikatui gauti reikia interneto ryšio.* Prijunkite telefoną prie interneto ir paspauskite **Bandyti dar kartą**.

   ![Ekranas „Importuoti sertifikatą“ be interneto ryšio](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. Atsidaro ekranas **Importuoti sertifikatą** ir jame įkeliamas puslapis **Connect O5 to AAPS**. Perskaitykite jį ir paspauskite **Sign in with GitHub** (prisijungti su GitHub).

   Jūsų GitHub prisijungimo duomenys naudojami tik šiam žingsniui. **AAPS** jų nesaugo.

   ![Puslapis „Connect O5 to AAPS“](../images/v4/Pumps/omnipod5_certificate_github.png)

3. Atsidaro GitHub prisijungimo puslapis: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager yra paslauga, kuri išduoda jūsų sertifikatą. Įveskite savo GitHub naudotojo vardą arba el. pašto adresą ir slaptažodį, tada paspauskite **Sign in**.

   ![GitHub prisijungimo puslapis](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Jei GitHub naudojate dviejų veiksnių autentifikavimą, patvirtinkite prisijungimą taip, kaip darote paprastai. Pavyzdžiui, atidarykite programėlę GitHub Mobile ir įveskite skaitmenis, rodomus telefone.

   ![GitHub dviejų veiksnių autentifikavimo puslapis](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Trumpam parodoma *You are being redirected to the authorized application*. Palaukite: nuorodos bakstelėti nereikia.

   ![Nukreipimo puslapis](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** parodo *Omnipod 5 sertifikatas importuotas*, ir aktyvavimo vedlys atsidaro žingsnyje **Užpildykite Pod**. Tęskite nuo skyriaus [Aktyvuoti Pod](#omnipod5-activate-pod) 2 žingsnio.

GitHub atsiunčia jums el. laišką, kad jūsų paskyrai buvo autorizuota trečiosios šalies programa (*OSAID Keymanager*) su *user:email* apimtimi (scope). Taip ir turi būti: paslauga tik nuskaito jūsų el. pašto adresą, kad patikrintų paskyrą.

![GitHub el. laiškas po prisijungimo](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Sertifikatas telefone saugomas užšifruotas. Jis neįtraukiamas į eksportuotus nustatymus. Iš naujo įdiegus **AAPS** arba naujame telefone, **AAPS** paprašys vėl prisijungti su GitHub, kai kitą kartą paspausite **Aktyvuoti Pod**. Įsitikinkite, kad tuo metu telefonas turi interneto ryšį.
```

(omnipod5-activate-pod)=
## Aktyvuoti Pod

1. Atidarykite Omnipod 5 pompos ekraną (**Valdymas** > **Pompa**) ir paspauskite **Aktyvuoti Pod**.

   Pirmą kartą **AAPS** pirmiausia paprašys [gauti sertifikatą](#omnipod5-certificate).

   Jei **AAPS** dar niekada neaktyvavote **profilio**, vedlys pirmiausia parodo žingsnį **Reikalingas profilis**: pasirinkite profilį, kuris bus pritaikytas aktyvuojant, ir tęskite.

2. Žingsnyje **Užpildykite Pod** užpildykite naują Pod insulinu, kurio pakaktų 3 dienoms, **ne mažiau kaip 80 vienetų**. Klausykite, kada Pod du kartus pypteli: tai reiškia, kad pripildytas mažiausias 80 vienetų kiekis. Visiškai ištuštinkite pildymo švirkštą, net jei jau išgirdote du pyptelėjimus. Kol kas nenuimkite Pod adatos dangtelio.

   ***PASTABA:** Pod užpildymui sunaudojama apie 3–10 vienetų. Turėkite tai omenyje skaičiuodami, kiek insulino reikės 3 dienoms.*

   Laikykite naują Pod arti telefono ir paspauskite **Toliau**.

   ![Žingsnis „Užpildykite Pod“](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Jei **AAPS** naudojate daugiau nei vieną insuliną, rodomas žingsnis **Pasirinkite insuliną**. **Bus aktyvuotas** rodo insuliną, kurį naudos **AAPS**. Jei Pod užpildėte kitu insulinu, paspauskite **Keisti** ir jį pasirinkite. Baigus aktyvavimą, **AAPS** su šiuo insulinu atlieka **profilio keitimą**. Paspauskite **Toliau**.

   ![Žingsnis „Pasirinkite insuliną“](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. Žingsnyje **Inicijuoti Pod** **AAPS** susieja naują Pod ir jį užpildo. Kol Pod užsipildo, išgirsite spragtelėjimą, o po jo – tiksėjimo garsus. Kai tai baigiasi, atsiranda mygtukas **Toliau**. Paspauskite **Toliau**.

   ![Žingsnis „Inicijuoti Pod“ susiejimo metu](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Baigtas žingsnis „Inicijuoti Pod“](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Jei rodoma klaida, pavyzdžiui, *Nuskaityti nepavyko* arba *Aptikta per daug Pod įrenginių*, paspauskite **Bandyti dar kartą**. Jei rodoma *Aptikta per daug Pod įrenginių*, pirmiausia atsitraukite nuo kitų Pod, kurie laukia aktyvavimo.

5. Jei infuzijos vietų rotaciją valdote **AAPS** (nustatymas **Valdyti infuzijos vietų rotaciją** skiltyje [Vietų rotacija](#Aapsscreens-site-rotation)), rodomas žingsnis **Infuzijos vieta**. Kūno schemoje bakstelėkite, kur dėsite Pod, ir paspauskite **Toliau** arba paspauskite **Praleisti**.

   ![Žingsnis „Infuzijos vieta“](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Paruoškite infuzijos vietą: nusiplaukite rankas, nuvalykite odą muilu ir vandeniu arba spiritine servetėle ir leiskite jai visiškai išdžiūti.

   Žingsnyje **Priklijuokite Pod** nuimkite Pod adatos dangtelį. Jei iš Pod kyšo kaniulė ar kas nors kita, **SUSTOKITE**: paspauskite **Atšaukti** ir pradėkite iš naujo su nauju Pod. Jei viskas atrodo įprastai, nuimkite lipnios juostos apsaugą ir priklijuokite Pod pasirinktoje vietoje. Paspauskite **Toliau**.

   ![Žingsnis „Priklijuokite Pod“](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Atsiranda patvirtinimo langas: *Kai paspausite OK, kaniulė bus įvesta.* **Spauskite OK tik tada, kai Pod priklijuotas prie kūno.**

   ![Patvirtinimas prieš įvedant kaniulę](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. Žingsnyje **Įvesti kaniulę** **AAPS** nustato jūsų valandinės bazės grafiką, o Pod įveda kaniulę. Tai gali užtrukti 1–2 minutes. Kai kaniulė įvesta, atsiranda mygtukas **Toliau**. Paspauskite **Toliau**.

   ***PASTABA:** Jei prieš įvedant kaniulę suimsite odą šalia Pod, kaniulė įeis sklandžiau.*

   ![Vykdomas žingsnis „Įvesti kaniulę“](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Baigtas žingsnis „Įvesti kaniulę“](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Rodomas žingsnis **Pod aktyvuotas**. Patikrinkite, ar kaniulė įvesta teisingai. Jei manote, kad ne, pakeiskite Pod. Paspauskite **Baigti**.

   ![Žingsnis „Pod aktyvuotas“](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Pompos ekrane dabar rodomas jūsų aktyvus Pod, o lauke **Pod būklė** rodoma *Vykdoma*. Vietoj **Aktyvuoti Pod** rodomas **Išjungti Pod**: prieš aktyvuodami naują Pod, turite išjungti aktyvų.

    ***PASTABA:** Po kiekvieno Pod aktyvavimo eksportuokite nustatymus ir nukopijuokite failą į saugią vietą ne telefone (žr. [Eksportuoti nustatymus](../Maintenance/ExportImportSettings.md)).*

Jei aktyvavimas nutrūko jau užpildžius Pod, paspaudus **Aktyvuoti Pod** tęsiama nuo žingsnio **Priklijuokite Pod**.

(omnipod5-daily-use)=
## Išjungimas, perspėjimai ir Pod istorija

Tai veikia taip pat kaip su DASH:

- [Išjungti Pod](#omnipod-dash-deactivate-pod) ir [Pod pašalinimas](#omnipod-dash-discard-pod), kai Pod nebeatsako.
- [Insulino tiekimo atnaujinimas](#omnipod-dash-resuming-insulin-delivery), kai po **profilio keitimo** insulino tiekimas liko sustabdytas.
- [Pod perspėjimų nutildymas](#omnipod-dash-silencing-pod-alerts): naudojimo pabaigos ir senkančio rezervuaro perspėjimams.
- [Pod istorijos peržiūra](#omnipod-dash-view-pod-history), įskaitant nedidelius *Bazės korekcija* bolusus, kuriuos tvarkyklė siunčia pati.

Pod naudojimo laikas baigiasi praėjus 72 valandoms po aktyvavimo (**Pod naudojimo pabaiga**). Dar 8 valandas papildomo laiko jis tiekia insuliną ir sustoja ties **Pod veikimo pabaiga**, praėjus 80 valandų po aktyvavimo.

(omnipod5-settings)=
## Omnipod 5 nustatymai

Atidarykite juos piktograma **Nustatymai** (krumpliaratis) Omnipod 5 pompos ekrane arba mygtuku **Nustatymai** kortelėje **Omnipod 5** skiltyje **Konfigūracija** > **Pompa**.

Nustatymai tokie patys kaip DASH nustatymai, suskirstyti į tris skyrius:

- [Patvirtinimo signalai](#omnipod-dash-settings): Pod pyptelėjimai suleidžiant bolusą, valandinę bazę, **SMB** ir **laikiną bazę**.
- **Perspėjimai**: naudojimo pabaigos priminimas, naudojimo pabaigos perspėjimas ir senkančio rezervuaro perspėjimas. Jei juos pakeičiate, kai Pod aktyvus, **AAPS** išsiunčia naujus perspėjimų nustatymus į Pod.
- **Pranešimai**: ar **AAPS** leidžia garsą, kai nėra tikra, ar **laikina bazė**, **SMB** ar bolusas buvo suleisti, ir kai insulino tiekimas sustabdytas.

Skyriaus **Papildomi nustatymai** nėra: Omnipod 5 negali naudoti Bluetooth susiejimo.

(omnipod5-troubleshooting)=
## Trikčių šalinimas

Dauguma problemų tokios pat kaip su DASH: žr. [Trikčių šalinimas](#omnipod-dash-troubleshooting) ir [Bluetooth trikčių šalinimas](../GettingHelp/BluetoothTroubleshooting.md). Toliau aprašytos problemos būdingos tik Omnipod 5.

### Sertifikato problemos

- *Nepavyko prisijungti. Omnipod 5 sertifikatui gauti reikia interneto ryšio.*: prijunkite telefoną prie interneto ir paspauskite **Bandyti dar kartą**.
- GitHub prisijungimas atmetamas: patikrinkite, ar jūsų GitHub paskyros el. pašto adresas patvirtintas ir ar paskyra ne jaunesnė nei 7 dienų.
- *Klaida importuojant sertifikatą* arba *Nepavyko importuoti sertifikato. Bandykite dar kartą.*: grįžkite į pompos ekraną ir vėl paspauskite **Aktyvuoti Pod**.
- *Šio įrenginio WebView nepalaiko sertifikato tilto.*: atnaujinkite **Android System WebView** iš Google Play parduotuvės ir bandykite dar kartą.

### Neaiškios komandos

Jei siunčiant komandą telefonas praranda ryšį su Pod, **AAPS** gali nežinoti, ar komanda buvo įvykdyta. Tada rodomas pranešimas, pavyzdžiui, *Nepavyko patikrinti, ar SMB (0,55 V) suleistas. Atnaujinkite Pod būklę, kad patvirtintumėte arba paneigtumėte šią komandą.*

Kai Pod bus pasiekiamas, Omnipod 5 pompos ekrane paspauskite **Atnaujinti**. Kol neaiški komanda nepatvirtinta ar nepaneigta, **AAPS** nesiunčia naujų bolusų ar **laikinų bazių** (*Ankstesnės dozės nepavyko patvirtinti su Pod, todėl nauja dozė neišsiųsta.*).

### Pod gedimai

Kai Pod sugenda, jis nustoja tiekti insuliną ir pypsi. **AAPS** rodo pranešimą su gedimo kodu. Lauke **PDM pranešimai** pompos ekrane parodoma, kas atsitiko, taip, kaip parodytų Omnipod 5 programėlė, pavyzdžiui, *Aptiktas užsikimšimas. Insulino tiekimas sustabdytas. Pakeiskite Pod. Pasitikrinkite glikemiją.*

Pasitikrinkite gliukozės kiekį kraujyje, tada [išjunkite Pod](#omnipod-dash-deactivate-pod) ir aktyvuokite naują. Sugedusio Pod pakartotinai naudoti negalima.

(omnipod5-help)=
## Kur gauti pagalbos

Omnipod 5 tvarkyklę kuria savanoriai. Pirmiausia perskaitykite šį puslapį ir [Omnipod DASH puslapį](../CompatiblePumps/OmnipodDASH.md). Tada klauskite *#AAPS* kanale **Discord** ([pakvietimo nuoroda](https://discord.gg/4fQUWHZ4Mw)) arba žr. [Kur gauti pagalbos?](../GettingHelp/WhereCanIGetHelp.md) Apie klaidas praneškite [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) ir pridėkite savo [žurnalų failus](../GettingHelp/AccessingLogFiles.md).
