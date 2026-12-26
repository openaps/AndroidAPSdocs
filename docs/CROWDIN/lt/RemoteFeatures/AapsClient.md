(aapsclient-app)=
# Programėlė AAPSClient

**AAPSClient** yra papildoma **AAPS** programėlė: susieta programėlė antram telefonui – dažniausiai prižiūrinčio asmens, – kuri **seka** **AAPS** naudojantį asmenį. Nuo **AAPS** 4 versijos prižiūrintis asmuo taip pat gali nuotoliniu būdu **valdyti** ciklą pasirašytomis komandomis. Abu telefonai bendrauja per jūsų **Nightscout** svetainę; tiesioginis ryšys tarp telefonų nereikalingas.

```{admonition} Wording used on this page
:class: note
- **Klientas** = telefonas, kuriame veikia **AAPSClient**.
- **Pagrindinis įrenginys** = pagrindinis **AAPS** telefonas, kuris valdo pompą ir vykdo ciklą.
```

```{admonition} Which devices can run AAPSClient?
:class: note
Nuo **AAPS** 4 versijos **AAPSClient** veikia Android telefonuose ir planšetėse, Wear OS laikrodžiuose ir kompiuteriuose (Windows, Mac ir Linux). iPhone telefonui paruošto failo atsisiųsti nėra: programėlę susikuriate patys. Žr. [atsisiunčiamų failų pagal įrenginį lentelę](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## Kas yra AAPSClient (ir kas ne)

**AAPSClient** atrodo ir veikia kaip **AAPS**, bet **neturi savo ciklo**:

- Joje **nėra APS algoritmo**, nėra **mokymo etapų** ir **nėra pompų tvarkyklių** – ji niekada pati nesuleidžia insulino.
- Įskiepių, kuriuos naudoja tik pagrindinė programėlė (**SMS komandos**, **Tidepool**, **Open Humans**), joje taip pat nėra.
- Kas joje *yra*: **NSClientV3** sinchronizacija, glikemijos šaltinių įskiepiai, duomenų transliavimas į **xDrip+** ir **Wear OS** / **Garmin** jungtys – viskas, ko reikia sekimui ir komandoms perduoti. Prie kliento prijungtas **Garmin** laikrodis gali rodyti duomenis, bet jo siunčiami angliavandeniai neįvedami ir jis negali prijungti ar atjungti pompos: klientas parodo pranešimą, o juos reikia įvesti **AAPS**.

Viską, ką paleidžiate iš **AAPSClient**, patikrina, apriboja, patvirtina ir **įvykdo pagrindinis įrenginys** (telefonas su pompa). Atskirame puslapyje [Pagrindinio įrenginio ↔ kliento valdymas](ClientMasterControl.md) paaiškinta, kaip tai veikia: kaip susieti du telefonus, kaip pagrindinis įrenginys parašo matomą patvirtinimo tekstą, kaip suleidžiamas kliente pradėtas bolusas ir kas nutinka, kai pagrindinis įrenginys neprisijungęs.

## Versijos: AAPSClient, AAPSClient2 ir AAPSClient3

Tame pačiame sekėjo telefone greta galima įdiegti iki trijų klientų programėlių, kurių kiekviena seka **kitą** asmenį: **AAPSClient** (geltonos pelėdos piktograma), **AAPSClient2** (mėlyna pelėda) ir – nauja **AAPS** 4 versijoje – **AAPSClient3** (žalia pelėda). Jų funkcijos vienodos. Skiriasi tik pavadinimas ir spalva (programėlės piktograma, valdiklio fonas ir būsenos skiltis pagrindiniame ekrane), kad jas galėtumėte atskirti. Kiekviena programėlė susieta su savo pagrindiniu įrenginiu. Daugiau informacijos rasite skyriuje [Apie AAPSClient, AAPSClient2 ir AAPSClient3](#remotecontrol-aapsclient-versions).

(aapsclient-platforms)=
## Kaip gauti programėlę

Visi paruošti failai yra naujausios versijos sąraše *Assets* puslapyje [GitHub](https://github.com/nightscout/AndroidAPS/releases/) (versijos apačioje spustelėkite *Assets*, kad sąrašas išsiskleistų). Lentelėje *x.y.z* reiškia versijos numerį. Pasirinkite failą, tinkantį jūsų įrenginiui:

| Įrenginys                       | Atsisiunčiamas failas               | Pastabos                                                                                                                                                                                                            |
| ------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android telefonas arba planšetė | `app-aapsclient-release_x.y.z.apk`  | Įdiekite taip pat kaip pagrindinę programėlę: žr. [AAPSClient atsisiuntimas ir įdiegimas](#RemoteControl_aapsclient) ir [AAPS perkėlimas ir įdiegimas telefone](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Wear OS laikrodis               | `wear-aapsclient-release_x.y.z.apk` | Naudojamas kartu su AAPSClient programėle telefone. Žr. [Wear OS išmanusis laikrodis](../WearOS/WearOsSmartwatch.md).                                                                                               |
| Windows kompiuteris             | `AAPSClient-x.y.z.msi`              | Atidarykite failą, kad įdiegtumėte.                                                                                                                                                                                 |
| Mac                             | `AAPSClient-x.y.z.dmg`              | Žr. pastabą apie macOS po lentele.                                                                                                                                                                                  |
| Linux (Debian, Ubuntu)          | `aapsclient_x.y.z_amd64.deb`        | Įdiekite jį savo paketų tvarkykle.                                                                                                                                                                                  |
| iPhone                          | nėra                                | App Store versijos ir atsisiunčiamo failo nėra. Programėlę susikuriate patys, žr. [AAPSClient iPhone telefone](#aapsclient-iphone).                                                                                 |

**Sekate du žmones?** Kiekvienas aukščiau nurodytas failas yra ir kaip *aapsclient2* / *AAPSClient2*. Tai antra kliento programėlė, kuri įdiegiama šalia pirmosios, todėl vienu įrenginiu galima sekti du žmones (žr. [Apie AAPSClient, AAPSClient2 ir AAPSClient3](#remotecontrol-aapsclient-versions)). **AAPSClient3** versijos failuose nėra: susikurkite ją patys ([kūrimo variantai](#browserbuild-variant)).

**Failai, kurių nereikia:** *pumpcontrol* failai (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) nėra klientas. Jų nesiųskite.

**Mac: pirmas paleidimas.** Programėlė nepatvirtinta (notarized) Apple, todėl macOS ją užblokuoja, kai atidarote pirmą kartą. Spustelėkite *Done*, tada atidarykite *System Settings → Privacy & Security*, slinkite žemyn ir spustelėkite *Open Anyway*.

**Kompiuteris: kaip prisijungti.** Kompiuteris neturi kameros, todėl QR kodo nuskaityti negalima. Kliente nustatykite **Nightscout**, tada pagrindiniame įrenginyje pridėkite klientą su **PIN** kodu ir įveskite 8 skaitmenų PIN kliente (**Susieti su pagrindiniu įrenginiu**). Žr. [Susiejimas su pagrindiniu įrenginiu](#aapsclient-pairing-with-the-master).

**Visur ta pati versija.** Pagrindiniame įrenginyje ir visuose jo klientuose turi veikti ta pati **AAPS** versija. Kai atnaujinate pagrindinį įrenginį, atnaujinkite ir klientus.

(aapsclient-iphone)=
### AAPSClient iPhone telefone

App Store nėra **AAPSClient** ir nėra paruošto failo atsisiųsti, todėl programėlę susikuriate patys:

- Jums reikia Mac kompiuterio su **Xcode** ir Apple kūrėjo paskyros.
- Projektas yra `ios` aplankas [AndroidAPS saugykloje GitHub](https://github.com/nightscout/AndroidAPS/tree/master/ios).
- Programėlė tikram iPhone pasirašoma jūsų Apple kūrėjo komandos (developer team) raktu. Programėlei iPhone simuliatoriui to nereikia.
- Išsamios instrukcijos kol kas nėra. Kai ji atsiras, šis puslapis bus atnaujintas.

iPhone versija susiejama su pagrindiniu įrenginiu taip pat kaip ir kitos. Skirtingai nei kompiuterio versijos, iPhone gali nuskaityti pagrindinio įrenginio QR kodą savo kamera.

## Pirmas paleidimas: trumpesnis sąrankos vedlys

Pirmą kartą paleista **AAPSClient** vykdo tą patį **Sąrankos vedlį**, kurį žinote iš **AAPS**, tik su daug mažiau žingsnių – sekėjo įrenginyje nereikia nustatyti profilio, insulino, pompos, APS ar mokymo etapų:

1. **Sveiki**, **Licencinė sutartis su naudotoju**, **Leidimai** ir **Pagrindinis slaptažodis** – taip pat kaip pagrindinėje programėlėje, žr. [AAPS sąrankos vedlys](../SettingUpAaps/SetupWizard.md).
2. Klientas **neklausia** **vienetų** ar **žemosios / aukštosios ribos**: jis jas paima iš pagrindinio telefono, kai tik prisijungia prie Nightscout. Vėliau juos galite matyti skiltyje **Nustatymai**, kur maža **telefono piktograma** rodo, kad jie [sinchronizuojami su pagrindiniu telefonu](#client-master-config-prefs). Juos redaguoti galima tik tada, kai pagrindinis įrenginys pasiekiamas.
3. **Nustatyti iš pagrindinio įrenginio** — pagrindiniame įrenginyje atverkite **Valdymas → Autorizuoti klientai**, įjunkite **Leisti valdyti iš kliento**, pridėkite šį telefoną naudodami **QR kodą** ir čia bakstelėkite **Nuskaityti QR kodą**. Vienas nuskaitymas nustato Nightscout su paties šio telefono prieigos raktu, o jei kodas skirtas susiejimui, taip pat susieja telefoną. Telefonas taip pat perima pavadinimą, kuriuo buvo pridėtas pagrindiniame įrenginyje, kaip savo egzemplioriaus pavadinimą (raidės su diakritiniais ženklais tampa paprastomis raidėmis, „Miloš“ tampa „Milos“). **Po nuskaitymo sąranka baigta**: vedlys užsidaro, nes tolesni žingsniai tik parodytų, ką padarė kodas. Jei QR kodo neturite, praleiskite šį žingsnį. (Kompiuteryje to padaryti negalima: jis neturi kameros, žr. [Kaip gauti programėlę](#aapsclient-platforms).)

   ![Žingsnis Nustatyti iš pagrindinio įrenginio su mygtuku Nuskaityti QR kodą](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Ryšys** – įskiepių sąraše yra tik tai, ko reikia sekėjui (NSClientV3, xDrip+, Wear, Išorinės susietos programėlės, Garmin). Jei QR kodo nenuskaitėte, įjunkite **NSClientV3** ir įveskite **tą patį Nightscout URL** kaip pagrindiniame telefone bei prieigos raktą — tiksliai taip, kaip aprašyta skyriuje [Sinchronizacija](#RemoteControl_aapsclient). **AAPSClient** visada naudoja websocket, kurio reikia nuotoliniam valdymui.

   ![Žingsnis Ryšys kliento įrenginyje](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Susieti su pagrindiniu įrenginiu** – šis žingsnis yra **tik** kliento įrenginyje. Jis saugiu komandų kanalu su PIN kodu prijungia šį įrenginį prie pagrindinio įrenginio ir, kaip QR kodas, perima pavadinimą, kuriuo telefonas buvo pridėtas pagrindiniame įrenginyje. **Po susiejimo sąranka baigta.** Šį žingsnį taip pat galite praleisti ir susieti bet kada vėliau per **Valdymas → Susieti su pagrindiniu įrenginiu**.

   ![Žingsnis Susieti su pagrindiniu įrenginiu kliento vedlyje](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Kas naudoja šį telefoną?** – tik jei vedlyje nesusiejote: asmens, kuris naudoja šį telefoną, vardas. Pagal jį šis egzempliorius atskiriamas ataskaitose ir sinchronizacijoje.

(aapsclient-pairing-with-the-master)=

## Susiejimas su pagrindiniu įrenginiu

**Pagrindiniame įrenginyje** atverkite **Valdymas → Autorizuoti klientai**, įjunkite **Leisti valdyti iš kliento** (pagal numatytuosius nustatymus išjungta) ir pridėkite klientą. Susieti galima dviem būdais:

- **QR kodu** (greičiausias būdas, jei telefonas turi kamerą): nuskaitykite kodą vedlio žingsnyje „**Nustatyti iš pagrindinio įrenginio**“ arba per **Valdymas → Susieti su pagrindiniu įrenginiu → Nuskaityti QR kodą** ir patvirtinkite mygtuku „**Naudoti**“. Taip taip pat nustatomas Nightscout.
- **PIN kodu**: **kliento įrenginyje** atidarykite aukščiau aprašytą vedlio žingsnį (arba **Valdymas → Susieti su pagrindiniu įrenginiu**), įveskite vienkartinį PIN kodą, rodomą pagrindiniame įrenginyje, ir paspauskite „**Susieti**“. Tada klientas parodo, kuo jis ketina pasitikėti – patvirtinkite mygtuku „**Susieti**“:

![Patvirtinimas kliento įrenginyje prieš baigiant susiejimą](../images/v4/AapsClient/aapsclient_pair_confirm.png)

Jei susiejama vedlyje, sėkmingas susiejimas baigia sąranką ir atidaro pagrindinį ekraną. Pagrindiniame įrenginyje klientas rodomas kaip **Aktyvus** sąraše [Autorizuoti klientai](#client_master_master_setup). Po to **Valdymas → Susieti su pagrindiniu įrenginiu** rodo "*Jau susieta*" ir telefono vaidmenį:

![Valdymas → Susieti su pagrindiniu įrenginiu susietame kliente: Jau susieta, Vaidmuo: Prižiūrintis asmuo](../images/v4/ClientMaster/pair_with_master_client.png) Visa susiejimo procedūra, saugumo informacija ir trikčių šalinimas aprašyti puslapyje [Pagrindinio įrenginio ↔ kliento valdymas](#client_master_client_setup).

Po susiejimo klientas iš pagrindinio įrenginio gauna savo Nightscout prieigos raktą (jei pagrindinis įrenginys turi administratoriaus prieigos raktą) tik su tomis teisėmis, kurių reikia klientui, ir nustoja naudoti prieigos raktą, kurį galbūt buvote įvedę. **AAPSClient** pati niekada nerašo terapijos ar KG į Nightscout: viskas, ką ji daro, siunčiama pagrindiniam įrenginiui, kuris tai ir įrašo. Žr. [Kliento nuosavas Nightscout prieigos raktas](#client-master-control-own-token).

Pagrindinis įrenginys nusprendžia, ką šis telefonas gali daryti, pagal jo **[vaidmenį](#client-master-control-roles)** (Tik peržiūra, Maistas, Prižiūrintis asmuo arba Administratorius). **Valdymas → Susieti su pagrindiniu įrenginiu** rodo telefono vaidmenį.

## Pagrindinis ekranas

Kliento pagrindinis ekranas atspindi sekamą ciklą:

![AAPSClient pagrindinis ekranas](../images/v4/AapsClient/aapsclient_home.png)

- **KG, grafikai, AIO / AAO ir profilis** gaunami iš Nightscout – tokie, kokius įkėlė pagrindinis įrenginys.
- Rodoma **ciklo būsena** yra **pagrindinio įrenginio** (klientas neturi savo ciklo). Until the client has received the master's running mode from Nightscout, the profile pill shows a **question mark** (unknown) in place of the running mode.
- **Būsenos kortelėje** rodomas **sekamos pompos** rezervuaras ir baterija bei įkėlimo įrenginio baterija, paimti iš Nightscout įrenginio būsenos – klientas neturi pompos, todėl programėlėje niekur nėra vietinės pompos būsenos ir pompos valdymo.
- Apatinėje juostoje yra **Terapija**, **Scenarijai** ir **Valdymas**, kai klientas susietas (prieš susiejimą – tik **Valdymas**), – pompos ar mokymo etapų skirtukų nėra.

## Terapija ir veiksmai

Viskas meniu **Valdymas** veikia kaip pagrindinėje programėlėje, su vienu svarbiu skirtumu: kliento įrenginyje veiksmai, kurie keistų gydymą (bolusas, angliavandeniai, laikini tikslai, scenarijai…), yra **paslėpti, kol įrenginys nesusietas**, o susiejus jie **perduodami pagrindiniam įrenginiui** patvirtinti ir įvykdyti – žr. [Nuotolinio valdymo naudojimas](#client-master-control).

Išimtis yra įrašas **Profilis**: jis rodomas net **nesusietame** kliente, bet atsidaro **tik peržiūrai** – klientas rodo profilius, kuriuos gauna per Nightscout (jų reikia jo paties skaičiavimams), be redagavimo ar aktyvavimo mygtukų. Kai klientas **susietas**, profilių sąrašas sinchronizuojamas su pagrindiniu įrenginiu, ir profilius galite redaguoti bei aktyvuoti iš kliento kaip bet kurį kitą nuotolinį veiksmą.

**Nesusietame** kliente meniu **Valdymas** yra tik **Profilis** ir **Susieti su pagrindiniu įrenginiu**:

![Ekranas Valdymas nesusietame kliente: tik Profilis ir Susieti su pagrindiniu įrenginiu](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

Raudona juosta „*Pagrindinis įrenginys nepasiekiamas. Kol ryšys neatkurtas, redaguoti negalima.*“ rodoma ir nesusietame kliente. Taip ir turi būti: dar nėra pagrindinio įrenginio, kurį būtų galima pasiekti. Juosta dingsta, kai klientas susietas, o pagrindinis įrenginys prisijungęs.

Kai klientas susietas, atsiranda gydymo veiksmai:

![Ekranas Valdymas susietame kliente, įskaitant įrašą Susieti su pagrindiniu įrenginiu](../images/v4/AapsClient/aapsclient_manage.png)

**Įrašo Pompa nėra** – klientas neturi pompos.

Jei pagrindinis įrenginys nepasiekiamas, ta pati juosta rodoma ir susietame kliente: gydymo veiksmai yra pilki, o viskas, ką bandote atlikti, užblokuojama prieš išsiunčiant. Klientas pastebi, kad pagrindinis įrenginys neprisijungęs, kai bandote atlikti veiksmą, ir vėl įjungia veiksmus, kai pagrindinis įrenginys vėl prisijungia.

![Ekranas Valdymas susietame kliente, kai pagrindinis įrenginys neprisijungęs: veiksmai po juosta pilki](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Nustatymai, sinchronizuojami su pagrindiniu įrenginiu

Aktyvių įskiepių **konfigūracija** ir daugelis **nustatymų** sinchronizuojami tarp pagrindinio įrenginio ir su juo susietų klientų; sinchronizuojami elementai pažymėti maža **telefono piktograma** ir yra išjungti (su juosta „*Pagrindinis įrenginys nepasiekiamas*“), kol pagrindinis įrenginys nepasiekiamas. Tai aprašyta skyriuje [Konfigūracijos ir nustatymų keitimas](#client-master-config-prefs).

## AAPSClient išmaniajame laikrodyje

Wear OS laikrodį galima susieti su **kliento** telefonu; jo veiksmai per klientą perduodami pagrindiniam įrenginiui. Žr. [Wear OS](../WearOS/WearOsSmartwatch.md) ir [išmaniųjų laikrodžių galimybes skyriuje AAPS nuotolinis valdymas](#RemoteControl_smartwatches).
