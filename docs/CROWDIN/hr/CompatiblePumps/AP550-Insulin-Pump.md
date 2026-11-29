# Inzulinska pumpa AP550

_Inzulinska pumpa uAP 550S_

_Ove upute služe za postavljanje AAPS-a i pumpe ako koristite uAP 550S. Upravljački program komunicira s pumpom putem Bluetooth LE._

Pumpa radi sa standardnim **baterijama AAA**.

(AP550-Insulin-Pump-pairing-pump)=
## Uparivanje pumpe

* Na glavnom zaslonu AAPS-a dodirnite izbornik s tri crtice u gornjem lijevom kutu i idite na **Konfiguracija**.
* U odjeljku Pumpa odaberite **AP550**. ![AAPS AP550 u Konfiguraciji](../images/AP550/configureBuilder.jpg)
* Otvara se zaslon pregleda AP550. Dodirnite karticu veze na kojoj piše **„Inzulinska pumpa nije uparena“** („Insulin pump not bound“). Možete dodirnuti i donji gumb **„Upari“**

  ![AAPS AP550 pregled, nije upareno](../images/AP550/unbound.jpg)

* Pokreće se čarobnjak za uparivanje. Pumpu možete pronaći na dva načina:

  1. **Skeniranje** — čarobnjak 15 sekundi traži pumpe u blizini i prikazuje ih po nazivu i serijskom broju (serijski broj pumpe nalazi se na naljepnici na stražnjoj strani). Dodirnite svoju pumpu na popisu.
  2. **QR kod** — dodirnite „Skeniraj QR kod“ („QR code scan“) i usmjerite kameru prema QR kodu na **stražnjoj strani pumpe**. QR kod sadrži model i serijski broj. AAPS zatim traži sve dok ne pronađe pumpu s tim serijskim brojem.

  ![AP550 čarobnjak za uparivanje, skeniranje](../images/AP550/pair.jpg)

* AAPS se spaja s pumpom („Bluetooth is connecting...“ – Bluetooth se spaja).
* **Unesite 6-znamenkasti kod za uparivanje koji prikazuje pumpa.** Kod morate potvrditi i na pumpi. To radi kao obično Bluetooth uparivanje, na primjer telefona i audio sustava u automobilu. ![AP550 unos koda za uparivanje](../images/AP550/Enter_pairing_code.jpg)
* Ako je kod pogrešan, možete pokušati još jednom. Nakon drugog pogrešnog koda veza se prekida i počinjete ponovno od koraka skeniranja.
* Kada uparivanje uspije, vidjet ćete „Pump pair successes“ (pumpa je uspješno uparena). Dodirnite U redu za povratak na pregled.

## Rukovanje pumpom

Zadana lozinka za ulaz u izbornik na pumpi je **211**.


### Otključavanje pumpe

1. **Dvaput dodirnite krug na zaslonu** da biste probudili zaslon.
2. Dodirnite **gumb za otključavanje**.
3. **Prijeđite prstom prema gore** da biste otključali. ![AP550 otključavanje pumpe](../images/AP550/unlock_the_pump.jpg)

### Gumbi pumpe

U tablici ispod navedeni su uobičajeni gumbi na pumpi AP550 i što svaki od njih radi. Jedna snimka zaslona može prikazivati više gumba odjednom; tada se slika proteže kroz više redaka, a svaki gumb ima svoj redak s opisom.

<table>
  <tr>
    <th>Gumb</th>
    <th>Opis</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="gumbi"></td>
    <td>1: Zaustavi isporuku inzulina</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: bazal</td></tr>
  <tr><td>4: Change the infusion set (zamjena infuzijskog seta)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="gumbi"></td>
    <td>1: Postavke</td>
  </tr>
  <tr><td>2: Povijest</td></tr>
  <tr><td>3: Podaci o uređaju</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="izbornik bazala"></td>
    <td>1: Normalna bazalna stopa</td>
  </tr>
  <tr><td>2: Privremena bazalna stopa</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="gumbi"></td>
    <td>1: Postavi privremenu bazalnu stopu kao postotak.</td>
  </tr>
  <tr><td>2: Postavi privremenu bazalnu stopu kao brzinu (J/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="gumbi"></td>
    <td>1: Ručni bolus</td>
  </tr>
  <tr><td>2: Unaprijed postavljeni bolus</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="gumbi"></td>
    <td>1: Alarm</td>
  </tr>
  <tr><td>2: Vrijeme</td></tr>
  <tr><td>3: Infuzija</td></tr>
  <tr><td>4: Bežična veza</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="gumbi"></td>
    <td>1: Postavke bolusa</td>
  </tr>
  <tr><td>2: Prag niske razine spremnika</td></tr>
  <tr><td>3: Maksimalni bazal</td></tr>
  <tr><td>4: Maksimalni bolus</td></tr>

</table>

### Zamjena spremnika i infuzijskog seta

Gumb **Change the infusion set** (zamjena infuzijskog seta) u glavnom izborniku koristi se uvijek kada se put isporuke inzulina mora otvoriti. Postoje dvije situacije:

* inzulin u spremniku je potrošen i spremnik se mora zamijeniti novim:

  ![AP550 zamjena spremnika, koraci 1 do 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 zamjena spremnika, koraci 4 do 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 zamjena spremnika, koraci 7 do 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 zamjena spremnika, koraci 10 do 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 zamjena spremnika, koraci 13 i 14](../images/AP550/rewind_change_reservoir_5.jpg)

* infuzijski set (cijev i kanila) mora se zamijeniti:

  ![AP550 samo punjenje, koraci 1 do 3](../images/AP550/prime_only_1.jpg)

  ![AP550 samo punjenje, koraci 4 do 6](../images/AP550/prime_only_2.jpg)

  ![AP550 samo punjenje, koraci 7 do 9](../images/AP550/prime_only_3.jpg)

  ![AP550 samo punjenje, koraci 10 do 12](../images/AP550/prime_only_4.jpg)


### Alarmi pumpe

Pumpa prikazuje zaslon alarma kada nešto traži vašu pažnju. Slika ispod prikazuje alarme onako kako se pojavljuju na pumpi, zajedno s gumbima koje možete pritisnuti. Svaki alarm objašnjen je u tablici.


<table>
  <tr>
    <th>Alarm</th>
    <th>Značenje / što učiniti</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmi pumpe"></td>
    <td><strong>H1 Pump battery empty</strong> (baterija pumpe je prazna) — baterije AAA su prazne. Odmah ih zamijenite.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (neispravan motor pumpe) — pumpa je otkrila kvar motora. Prestanite koristiti pumpu i obratite se svom dobavljaču.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (inzulin je potrošen) — inzulin je potrošen. Isporuku nije moguće dovršiti.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (začepljenje) — cijev ili kanila je začepljena. Provjerite infuzijski set i po potrebi ga zamijenite.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (spremnik je prazan) — spremnik nije otkriven.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (odvajanje cijevi) — cijev se odvojila. Ponovno spojite ili zamijenite infuzijski set.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (slaba baterija) — baterije su gotovo prazne. Uskoro ih zamijenite.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (nedovoljno inzulina) — preostali inzulin je ispod praga alarma.</td></tr>
</table>

### Poruke pumpe

Osim alarma, pumpa prikazuje i **poruke**: kratke zaslone koji traže da potvrdite radnju ili vas obavještavaju o stanju pumpe. Tablica ispod prikazuje svaki zaslon s porukom i objašnjava što znači.


<table>
  <tr>
    <th>Poruka</th><th>Značenje</th>
    <th>Poruka</th><th>Značenje</th>
    <th>Poruka</th><th>Značenje</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="poruka 1"></td>
    <td>Uređaj je predugo bio isključen. Ponovno postavite vrijeme.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="poruka 2"></td>
    <td>Vrijednost je veća od maksimalne. Unesite ponovno.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="poruka 3"></td>
    <td>Isporučeno ** J prije ** minuta.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="poruka 4"></td>
    <td>Za ovaj bolus može se isporučiti najviše ** J.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="poruka 5"></td>
    <td>Dosegnuto je 4-satno ograničenje bolusa: ** J.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="poruka 6"></td>
    <td>Dosegnuto je dnevno ograničenje bolusa: ** J.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="poruka 7"></td>
    <td>Bolus je prekinut. Provjerite zapis.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="poruka 8"></td>
    <td>Infuziju nije moguće nastaviti dok traje trenutni alarm.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="poruka 9"></td>
    <td>Bolus je u tijeku. Zamjena infuzijskog seta nije dopuštena.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="poruka 10"></td>
    <td>Privremena bazalna stopa je u tijeku. Zamjena infuzijskog seta nije dopuštena.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="poruka 11"></td>
    <td>Bolus je u tijeku. Uređivanje nije dopušteno.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="poruka 12"></td>
    <td>Privremena bazalna stopa je u tijeku. Uređivanje nije dopušteno.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="poruka 13"></td>
    <td>Doza je 0. Nije moguće postaviti.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="poruka 14"></td>
    <td>Infuzija je pauzirana. Idite na početni zaslon da biste nastavili infuziju.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="poruka 15"></td>
    <td>Sve infuzije su pauzirane. Uređivanje nije dopušteno.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="poruka 16"></td>
    <td>Nije nova baterija.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="poruka 17"></td>
    <td>Zamijenite bateriju.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="poruka 18"></td>
    <td>Ponovno postavite vrijeme.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="poruka 19"></td>
    <td>Ponovno postavite parametre inzulinske pumpe.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="poruka 20"></td>
    <td>Postoji nedovršena radnja.</td>
  </tr>
</table>

## Zaslon pregleda

Zaslon pregleda AP550 prikazuje stanje pumpe:

* Kartica veze na vrhu: dodirnite je da biste se **spojili** ili **odspojili**.
* Retci s podacima: serijski broj, baterija, zadnja uspostava veze, dnevne jedinice, spremnik, osnovna bazalna stopa, korak bazala, korak bolusa, firmware, maksimalni bolus, maksimalni bazal.
* **Povijest pumpe** — bolusi, privremeni bazali, alarmi, ponovna punjenja i drugo. Ova povijest dolazi iz same pumpe i ostaje na telefonu.
* **Stop pump Injection / Resume pump Injection** (zaustavi / nastavi isporuku) — obustavlja ili nastavlja isporuku pumpe. AAPS od vas najprije traži potvrdu.
* **Connect Status** (stanje veze) — popis prošlih događaja spajanja i odspajanja.
* **Turn pump sound on/off** (uključi/isključi zvuk pumpe) — uključuje ili isključuje zvuk pumpe. AAPS od vas najprije traži potvrdu.

## Postavke

Otvorite postavke pumpe putem Konfiguracije (zupčanik pokraj AP550):

* **Visualize basal as percentage** (prikaži bazal kao postotak) — pumpa koristi privremene bazale u postocima (10 % – 300 %). Kada je ovo uključeno, AAPS šalje i prikazuje privremene bazale kao postotak umjesto u J/h.
* **Hypoglycemia risk alert** (upozorenje o riziku od hipoglikemije) — pumpa upozorava kada je niska glukoza vjerojatna u bliskoj budućnosti. AAPS provjerava rizik jednom dnevno i nakon svakog bolusa.
* **Raspari** — upravljački program zaboravlja pumpu.

## Ograničenja bolusa

Pumpa i upravljački program ograničavaju koliko se inzulina može dati:

* Maksimalni pojedinačni bolus — postavlja se na pumpi.
* **Ukupno 4-satno ograničenje bolusa** — 2× maksimalni bolus pumpe.
* **Ukupno dnevno ograničenje bolusa** — 4× maksimalni bolus pumpe.

AAPS blokira bolus koji bi prešao jedno od ovih ograničenja.

## Pogreške i alarmi

### Pogreške tijekom isporuke inzulina

Ako se veza izgubi dok bolus traje (na primjer kada se udaljite od telefona), AAPS prikazuje poruku da je izgubio vezu s pumpom i traži da **na pumpi provjerite koliko je bolusa stvarno isporučeno**. Stvarna količina očitava se s pumpe pri sljedećem spajanju.

### Kodovi pogrešaka isporuke

Kada isporuka ne uspije, pumpa javlja kod. Najvažniji kodovi:

| Kod | Značenje                                                         |
| --- | ---------------------------------------------------------------- |
| 01  | Ručno pauzirana isporuka                                         |
| 03  | Neispravan motor pumpe                                           |
| 04  | Baterija pumpe je prazna                                         |
| 05  | Dosegnuto je ograničenje dnevne doze                             |
| 06  | Začepljenje (začepljena cijev pumpe)                             |
| 07  | Spremnik prazan                                                  |
| 08  | Odvajanje cijevi                                                 |
| 09  | Bolus veći od maksimuma pumpe                                    |
| 10  | Slaba baterija — ili na pumpi već traje bolus / privremeni bazal |
| 12  | Pogreška komunikacije, ponovno spojite pumpu                     |

### Problemi s vezom

Dok AAPS pokušava doći do pumpe, podsjeća vas svakih nekoliko minuta:

1. Provjerite je li pumpa u dometu.
2. Provjerite je li Bluetooth uključen na pumpi i telefonu.

Ako AAPS ne primi podatke o glukozi u krvi dulje od 10 minuta, prikazuje obavijest („AAPS blood glucose data lost“ – izgubljeni podaci o GUK-u) kako biste mogli provjeriti vezu.

### Bazalni profil se ne podudara

Ako se bazalni profil na pumpi ne podudara s profilom u AAPS-u, pumpa javlja svoju stopu (na primjer „pump basal rate: 0.80 U/h, please reset profile“ – bazalna stopa pumpe je 0,80 J/h, ponovno postavite profil). Ponovno pošaljite profil iz AAPS-a.

## Rasparivanje i promjena telefona

* **Raspari** — u postavkama pumpe dodirnite „Raspari“ i potvrdite. Upravljački program zaboravlja adresu i serijski broj pumpe. Pumpa ostaje uparena u Bluetooth postavkama Androida; ako želite, možete je i tamo ukloniti.
* **Uparivanje druge pumpe** — jednostavno ponovno pokrenite čarobnjak za uparivanje. Uparivanje nove pumpe zamjenjuje staru registraciju, a povijest stare pumpe se ne spaja s novom.
* **Promjena telefona** — rasparite pumpu na starom telefonu (ili je samo ponovno uparite), zatim [izvezite postavke](../Maintenance/ExportImportSettings.md) na starom telefonu, instalirajte AAPS na novi telefon i [uvezite postavke](../Maintenance/ExportImportSettings.md). Ako se veza ne vrati, ponovno uparite pumpu kako je opisano [gore](#AP550-Insulin-Pump-pairing-pump).

## Promjena vremenske zone s AP550

AP550 ne podržava promjene vremena veće od 24 sata. Ako putujete kroz vremenske zone, AAPS ažurira vrijeme na pumpi pri sljedećem spajanju nakon što se vrijeme na telefonu promijeni. Ako je razlika veća od 24 sata, AAPS traži da najprije provjerite vrijeme na telefonu i na pumpi.

Imajte na umu da pomaci vremena na pumpi mogu uzrokovati pogrešne zapise bazala u povijesti pumpe. Pogledajte i [Promjena vremenske zone s pumpama](#timezone-traveling-with-pumps).