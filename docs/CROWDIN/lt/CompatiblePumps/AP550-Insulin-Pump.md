# AP550 insulino pompa

_Insulino pompa uAP 550S_

_Šios instrukcijos skirtos AAPS ir pompos nustatymui, jei naudojate uAP 550S. Tvarkyklė su pompa jungiasi per Bluetooth LE._

Pompa veikia su įprastomis **AAA baterijomis**.

(AP550-Insulin-Pump-pairing-pump)=
## Pompos susiejimas

* AAPS pagrindiniame ekrane viršutiniame kairiajame kampe paspauskite meniu mygtuką (trys brūkšniai) ir atidarykite **Konfigūratorius**.
* Pompų skiltyje pasirinkite **AP550**. ![AAPS AP550 konfigūratoriuje](../images/AP550/configureBuilder.jpg)
* Atsidaro AP550 apžvalgos ekranas. Palieskite ryšio kortelę su užrašu **„Insulino pompa nesusieta“**. Taip pat galite paspausti apačioje esantį mygtuką **„Susieti“**

  ![AAPS AP550 apžvalga, pompa nesusieta](../images/AP550/unbound.jpg)

* Paleidžiamas susiejimo vediklis. Pompą galite rasti dviem būdais:

  1. **Skenuoti** — vediklis 15 sekundžių ieško netoliese esančių pompų ir rodo jų pavadinimą bei serijos numerį (serijos numeris yra ant pompos galinės etiketės). Sąraše palieskite savo pompą.
  2. **QR kodas** — palieskite „Nuskaityti QR kodą“ ir nukreipkite kamerą į QR kodą **pompos galinėje pusėje**. QR kode yra modelis ir serijos numeris. Tada AAPS ieško tol, kol randa pompą su šiuo serijos numeriu.

  ![AP550 susiejimo vediklis, paieška](../images/AP550/pair.jpg)

* AAPS jungiasi prie pompos („Jungiamasi per Bluetooth...“).
* **Įveskite 6 skaitmenų susiejimo kodą, kurį rodo pompa.** Kodą taip pat turite patvirtinti pompoje. Tai veikia kaip įprastas Bluetooth susiejimas, pavyzdžiui, telefono ir automobilio garso sistemos. ![AP550 susiejimo kodo įvedimas](../images/AP550/Enter_pairing_code.jpg)
* Jei kodas neteisingas, galite bandyti dar kartą. Po antro neteisingo kodo ryšys nutrūksta ir pradedate iš naujo nuo paieškos žingsnio.
* Kai susiejimas pavyksta, matote „Pompa sėkmingai susieta“. Paspauskite OK ir grįžkite į apžvalgą.

## Pompos valdymas

Numatytasis slaptažodis pompos meniu atidaryti yra **211**.


### Pompos atrakinimas

1. **Dukart palieskite apskritimą ekrane**, kad ekranas įsijungtų.
2. Palieskite **atrakinimo mygtuką**.
3. **Braukite aukštyn**, kad atrakintumėte. ![AP550 pompos atrakinimas](../images/AP550/unlock_the_pump.jpg)

### Pompos mygtukai

Žemiau esančioje lentelėje pateikti pagrindiniai AP550 pompos mygtukai ir ką kiekvienas iš jų daro. Vienoje ekrano nuotraukoje gali būti keli mygtukai; tada nuotrauka užima kelias eilutes, o kiekvienas mygtukas turi savo aprašymo eilutę.

<table>
  <tr>
    <th>Mygtukas</th>
    <th>Aprašymas</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="mygtukai"></td>
    <td>1: Stop pump Injection (sustabdyti insulino tiekimą)</td>
  </tr>
  <tr><td>2: bolus (bolusas)</td></tr>
  <tr><td>3: basal (valandinė bazė)</td></tr>
  <tr><td>4: Change the infusion set (keisti infuzijos sistemą)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="mygtukai"></td>
    <td>1: Settings (nustatymai)</td>
  </tr>
  <tr><td>2: History (istorija)</td></tr>
  <tr><td>3: Device Info (informacija apie įrenginį)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="bazės meniu"></td>
    <td>1: Normal Basal Rate (įprasta valandinė bazė)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (laikina bazė)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="mygtukai"></td>
    <td>1: Nustatyti laikiną bazę procentais.</td>
  </tr>
  <tr><td>2: Nustatyti laikiną bazę kaip dydį (V/val)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="mygtukai"></td>
    <td>1: Manual Bolus (rankinis bolusas)</td>
  </tr>
  <tr><td>2: Preset Bolus (iš anksto nustatytas bolusas)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="mygtukai"></td>
    <td>1: Alarm (signalai)</td>
  </tr>
  <tr><td>2: Time (laikas)</td></tr>
  <tr><td>3: Infusion (insulino tiekimas)</td></tr>
  <tr><td>4: Wireless (belaidis ryšys)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="mygtukai"></td>
    <td>1: Bolus Settings (boluso nustatymai)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (senkančio rezervuaro riba)</td></tr>
  <tr><td>3: Max basal (maksimali bazė)</td></tr>
  <tr><td>4: Max bolus (maksimalus bolusas)</td></tr>

</table>

### Rezervuaro ir infuzijos sistemos keitimas

Pagrindinio meniu mygtukas **Change the infusion set** naudojamas visada, kai reikia atidaryti insulino tiekimo liniją. Yra dvi situacijos:

* rezervuare baigėsi insulinas ir rezervuarą reikia pakeisti nauju:

  ![AP550 rezervuaro keitimas, 1–3 žingsniai](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 rezervuaro keitimas, 4–6 žingsniai](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 rezervuaro keitimas, 7–9 žingsniai](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 rezervuaro keitimas, 10–12 žingsniai](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 rezervuaro keitimas, 13 ir 14 žingsniai](../images/AP550/rewind_change_reservoir_5.jpg)

* reikia pakeisti infuzijos sistemą (vamzdelį ir kaniulę):

  ![AP550 tik užpildymas, 1–3 žingsniai](../images/AP550/prime_only_1.jpg)

  ![AP550 tik užpildymas, 4–6 žingsniai](../images/AP550/prime_only_2.jpg)

  ![AP550 tik užpildymas, 7–9 žingsniai](../images/AP550/prime_only_3.jpg)

  ![AP550 tik užpildymas, 10–12 žingsniai](../images/AP550/prime_only_4.jpg)


### Pompos signalai

Kai reikia jūsų dėmesio, pompa rodo signalo ekraną. Žemiau esančiame paveikslėlyje matyti signalai taip, kaip juos rodo pompa, kartu su mygtukais, kuriuos galite paspausti. Kiekvienas signalas paaiškintas lentelėje.


<table>
  <tr>
    <th>Aliarmas</th>
    <th>Reikšmė / ką daryti</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="pompos signalai"></td>
    <td><strong>H1 Pump battery empty</strong> (pompos baterijos tuščios) — AAA baterijos išsikrovė. Nedelsdami jas pakeiskite.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (pompos variklio gedimas) — pompa aptiko variklio gedimą. Nebenaudokite pompos ir kreipkitės į tiekėją.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insulinas baigėsi) — insulinas baigėsi. Suleidimo užbaigti neįmanoma.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (užsikimšimas) — vamzdelis arba kaniulė užsikimšo. Patikrinkite infuzijos sistemą ir, jei reikia, ją pakeiskite.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (nėra rezervuaro) — rezervuaras neaptiktas.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (atsijungė vamzdelis) — vamzdelis atsijungė. Vėl prijunkite arba pakeiskite infuzijos sistemą.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (senka baterija) — baterijos beveik išsikrovusios. Netrukus jas pakeiskite.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (nepakanka insulino) — likęs insulino kiekis yra mažesnis už signalo ribą.</td></tr>
</table>

### Pompos raginimai

Be signalų, pompa taip pat rodo **raginimus**: trumpus ekranus, kuriuose prašoma patvirtinti veiksmą arba pranešama apie pompos būseną. Žemiau esančioje lentelėje parodytas kiekvienas raginimo ekranas ir paaiškinta, ką jis reiškia.


<table>
  <tr>
    <th>Raginimas</th><th>Reikšmė</th>
    <th>Raginimas</th><th>Reikšmė</th>
    <th>Raginimas</th><th>Reikšmė</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="raginimas 1"></td>
    <td>Įrenginys per ilgai buvo išjungtas. Iš naujo nustatykite laiką.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="raginimas 2"></td>
    <td>Vertė viršija maksimalią. Įveskite iš naujo.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="raginimas 3"></td>
    <td>Prieš ** min. suleista ** V.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="raginimas 4"></td>
    <td>Šiam bolusui galima suleisti daugiausia ** V.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="raginimas 5"></td>
    <td>Pasiekta 4 valandų boluso riba: ** V.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="raginimas 6"></td>
    <td>Pasiekta paros boluso riba: ** V.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="raginimas 7"></td>
    <td>Bolusas nutrauktas. Patikrinkite įrašą.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="raginimas 8"></td>
    <td>Esant dabartiniam signalui, insulino tiekimo atnaujinti negalima.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="raginimas 9"></td>
    <td>Vyksta bolusas. Infuzijos sistemos keisti negalima.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="raginimas 10"></td>
    <td>Vyksta laikina bazė. Infuzijos sistemos keisti negalima.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="raginimas 11"></td>
    <td>Vyksta bolusas. Redaguoti negalima.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="raginimas 12"></td>
    <td>Vyksta laikina bazė. Redaguoti negalima.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="raginimas 13"></td>
    <td>Dozė lygi 0. Nustatyti negalima.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="raginimas 14"></td>
    <td>Insulino tiekimas pristabdytas. Norėdami atnaujinti insulino tiekimą, eikite į pagrindinį ekraną.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="raginimas 15"></td>
    <td>Visas insulino tiekimas pristabdytas. Redaguoti negalima.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="raginimas 16"></td>
    <td>Baterija nėra nauja.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="raginimas 17"></td>
    <td>Pakeiskite bateriją.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="raginimas 18"></td>
    <td>Iš naujo nustatykite laiką.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="raginimas 19"></td>
    <td>Iš naujo nustatykite insulino pompos parametrus.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="raginimas 20"></td>
    <td>Yra nebaigtas veiksmas.</td>
  </tr>
</table>

## Apžvalgos ekranas

AP550 apžvalgos ekranas rodo pompos būseną:

* Ryšio kortelė viršuje: palieskite ją, kad **prisijungtumėte** arba **atsijungtumėte**.
* Informacijos eilutės: serijos numeris, baterija, paskutinis prisijungimas, paros insulinas, rezervuaras, pagrindinis bazės dydis, bazės žingsnis, boluso žingsnis, programinė įranga, maks. bolusas, maks. bazė.
* **Pompos istorija** — bolusai, laikinos bazės, signalai, užpildymai ir kita. Ši istorija gaunama iš pačios pompos ir lieka telefone.
* **Sustabdyti pompos tiekimą / Atnaujinti pompos tiekimą** — sustabdyti arba atnaujinti pompos veikimą. AAPS pirmiausia paprašo patvirtinti.
* **Ryšio būsena** — ankstesnių prisijungimų ir atsijungimų sąrašas.
* **Įjungti / išjungti pompos garsą** — nutildyti pompą arba vėl įjungti jos garsą. AAPS pirmiausia paprašo patvirtinti.

## Parametrai

Pompos nustatymus atidarykite per Konfigūratorių (krumpliaratis šalia AP550):

* **Rodyti bazę procentais** — pompa naudoja laikinas bazes procentais (10 % – 300 %). Kai ši parinktis įjungta, AAPS siunčia ir rodo laikinas bazes procentais, o ne V/val.
* **Hipoglikemijos rizikos įspėjimas** — pompa perspėja, kai artimiausiu metu tikėtina žema glikemija. AAPS riziką tikrina kartą per dieną ir po kiekvieno boluso.
* **Atsieti** — pompa pamirštama.

## Boluso ribos

Pompa ir tvarkyklė riboja, kiek insulino galima suleisti:

* Maksimalus vienkartinis bolusas — nustatomas pompoje.
* **4 valandų bendro boluso riba** — 2 kartus didesnė už pompos maksimalų bolusą.
* **Paros bendro boluso riba** — 4 kartus didesnė už pompos maksimalų bolusą.

AAPS blokuoja bolusą, kuris viršytų bet kurią iš šių ribų.

## Klaidos ir signalai

### Klaidos tiekiant insuliną

Jei boluso metu nutrūksta ryšys (pavyzdžiui, nueinate toliau nuo telefono), AAPS parodo pranešimą, kad nutrūko ryšys su pompa, ir paprašo **pompoje patikrinti, kiek boluso iš tikrųjų suleista**. Tikrasis kiekis nuskaitomas iš pompos kito prisijungimo metu.

### Tiekimo klaidų kodai

Kai tiekimas nepavyksta, pompa praneša kodą. Svarbiausi kodai:

| Kodas | Reikšmė                                                         |
| ----- | --------------------------------------------------------------- |
| 01    | Tiekimas pristabdytas rankiniu būdu                             |
| 03    | Pompos variklio gedimas                                         |
| 04    | Pompos baterija tuščia                                          |
| 05    | Pasiekta paros dozės riba                                       |
| 06    | Užsikimšimas (užsikimšo pompos vamzdelis)                       |
| 07    | Rezervuaras tuščias                                             |
| 08    | Atsijungė vamzdelis                                             |
| 09    | Bolusas viršija pompos maksimumą                                |
| 10    | Senka baterija — arba pompoje jau vyksta bolusas / laikina bazė |
| 12    | Ryšio klaida, vėl prijunkite pompą                              |

### Ryšio problemos

Kol AAPS bando prisijungti prie pompos, jis kas kelias minutes primena:

1. Įsitikinkite, kad pompa yra ryšio zonoje.
2. Įsitikinkite, kad pompos ir telefono Bluetooth įjungtas.

Jei AAPS daugiau nei 10 minučių negauna glikemijos duomenų, jis parodo pranešimą („AAPS glikemijos duomenys prarasti“), kad galėtumėte patikrinti ryšį.

### Bazinio profilio neatitikimas

Jei bazinis profilis pompoje neatitinka profilio AAPS, pompa praneša savo dydį (pavyzdžiui, „pompos valandinė bazė: 0,80 V/val, iš naujo nustatykite profilį“). Iš naujo išsiųskite profilį iš AAPS.

## Atsiejimas ir telefono keitimas

* **Atsieti** — pompos nustatymuose paspauskite „Atsieti“ ir patvirtinkite. Tvarkyklė pamiršta pompos adresą ir serijos numerį. Pompa lieka susieta Android Bluetooth nustatymuose; jei norite, ją galite pašalinti ir ten.
* **Susieti kitą pompą** — tiesiog vėl paleiskite susiejimo vediklį. Susiejus naują pompą, sena registracija pakeičiama, o senos pompos istorija nesujungiama.
* **Telefono keitimas** — senajame telefone atsiekite pompą (arba tiesiog susiekite iš naujo), tada senajame telefone [eksportuokite nustatymus](../Maintenance/ExportImportSettings.md), įdiekite AAPS naujajame telefone ir [importuokite nustatymus](../Maintenance/ExportImportSettings.md). Jei ryšys neatsikuria, vėl susiekite pompą, kaip aprašyta [aukščiau](#AP550-Insulin-Pump-pairing-pump).

## Kelionės per laiko juostas su AP550

AP550 nepalaiko laiko pakeitimų, didesnių nei 24 valandos. Jei keliaujate per laiko juostas, AAPS atnaujina pompos laiką kito prisijungimo metu, kai pasikeičia telefono laikas. Jei skirtumas didesnis nei 24 valandos, AAPS pirmiausia paprašo patikrinti laiką telefone ir pompoje.

Atminkite, kad laiko pakeitimai pompoje gali sukelti neteisingus bazės įrašus pompos istorijoje. Taip pat žr. [Kelionės per laiko juostas su pompomis](#timezone-traveling-with-pumps).