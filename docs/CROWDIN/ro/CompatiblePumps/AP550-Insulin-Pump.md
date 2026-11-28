# Pompa de insulină AP550

_Pompa de insulină uAP 550S_

_Aceste instrucțiuni sunt pentru configurarea AAPS și a pompei dacă folosiți uAP 550S. Driverul comunică cu pompa prin Bluetooth LE._

Pompa funcționează cu **baterii AAA** standard.

(AP550-Insulin-Pump-pairing-pump)=
## Asociere pompă

* Pe ecranul principal AAPS, apăsați meniul (☰) din colțul din stânga sus și mergeți la **Configurație**.
* În secțiunea pompă, selectați **AP550**. ![Configurație AAPS cu AP550](../images/AP550/configureBuilder.jpg)
* Se deschide ecranul de prezentare AP550. Apăsați cardul de conexiune pe care scrie **„Pompa de insulină nu este asociată”**. Puteți apăsa și butonul de jos **„Asociați”**

  ![Ecranul de prezentare AP550 în AAPS, pompa nu este asociată](../images/AP550/unbound.jpg)

* Pornește asistentul de asociere. Puteți găsi pompa în două moduri:

  1. **Scanare** — asistentul caută pompele din apropiere timp de 15 secunde și le afișează după nume și număr de serie (numărul de serie al pompei este pe eticheta din spate). Apăsați pompa dumneavoastră în listă.
  2. **Cod QR** — apăsați „Scanare cod QR” și îndreptați camera spre codul QR de pe **spatele pompei**. Codul QR conține modelul și numărul de serie. Apoi AAPS caută până găsește pompa cu acest număr de serie.

  ![Asistentul de asociere AP550, scanare](../images/AP550/pair.jpg)

* AAPS se conectează la pompă („Bluetooth se conectează...”).
* **Introduceți codul de asociere de 6 cifre afișat pe pompă.** Trebuie să confirmați codul și pe pompă. Funcționează ca o asociere Bluetooth obișnuită, de exemplu între telefon și sistemul audio al mașinii. ![AP550, introducerea codului de asociere](../images/AP550/Enter_pairing_code.jpg)
* Dacă codul este greșit, mai puteți încerca o dată. După al doilea cod greșit, legătura se întrerupe și începeți din nou de la pasul de scanare.
* Când asocierea reușește, vedeți „Pompa a fost asociată cu succes”. Apăsați OK pentru a reveni la ecranul de prezentare.

## Utilizarea pompei

Parola implicită pentru a intra în meniul pompei este **211**.


### Deblocarea pompei

1. **Atingeți de două ori cercul de pe ecran** pentru a aprinde ecranul.
2. Apăsați **butonul de deblocare**.
3. **Glisați în sus** pentru deblocare. ![AP550, deblocarea pompei](../images/AP550/unlock_the_pump.jpg)

### Butoanele pompei

Tabelul de mai jos arată butoanele obișnuite ale pompei AP550 și ce face fiecare. O captură de ecran poate arăta mai multe butoane deodată; în acest caz imaginea ocupă mai multe rânduri și fiecare buton are propriul rând de descriere.

<table>
  <tr>
    <th>Buton</th>
    <th>Descriere</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="butoane"></td>
    <td>1: Stop pump Injection (oprirea administrării insulinei)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal (bazală)</td></tr>
  <tr><td>4: Change the infusion set (schimbarea setului de perfuzie)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="butoane"></td>
    <td>1: Settings (setări)</td>
  </tr>
  <tr><td>2: History (istoric)</td></tr>
  <tr><td>3: Device Info (informații despre dispozitiv)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="meniul bazal"></td>
    <td>1: Normal Basal Rate (rata bazală normală)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (rata bazală temporară)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="butoane"></td>
    <td>1: Setați o rată bazală temporară ca procent.</td>
  </tr>
  <tr><td>2: Setați o rată bazală temporară ca rată (U/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="butoane"></td>
    <td>1: Manual Bolus (bolus manual)</td>
  </tr>
  <tr><td>2: Preset Bolus (bolus presetat)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="butoane"></td>
    <td>1: Alarm (alarmă)</td>
  </tr>
  <tr><td>2: Time (oră)</td></tr>
  <tr><td>3: Infusion (administrare)</td></tr>
  <tr><td>4: Wireless (conexiune fără fir)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="butoane"></td>
    <td>1: Bolus Settings (setări bolus)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (pragul pentru rezervor aproape gol)</td></tr>
  <tr><td>3: Max basal (bazală maximă)</td></tr>
  <tr><td>4: Max bolus (bolus maxim)</td></tr>

</table>

### Schimbarea rezervorului și a setului de perfuzie

Butonul **Change the infusion set** din meniul principal se folosește de fiecare dată când trebuie deschisă linia de administrare. Există două situații:

* insulina din rezervor s-a terminat și rezervorul trebuie înlocuit cu unul nou:

  ![AP550, schimbarea rezervorului, pașii 1 - 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, schimbarea rezervorului, pașii 4 - 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, schimbarea rezervorului, pașii 7 - 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, schimbarea rezervorului, pașii 10 - 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, schimbarea rezervorului, pașii 13 și 14](../images/AP550/rewind_change_reservoir_5.jpg)

* setul de perfuzie (tubul și canula) trebuie înlocuit:

  ![AP550, doar amorsare, pașii 1 - 3](../images/AP550/prime_only_1.jpg)

  ![AP550, doar amorsare, pașii 4 - 6](../images/AP550/prime_only_2.jpg)

  ![AP550, doar amorsare, pașii 7 - 9](../images/AP550/prime_only_3.jpg)

  ![AP550, doar amorsare, pașii 10 - 12](../images/AP550/prime_only_4.jpg)


### Alarmele pompei

Pompa afișează un ecran de alarmă când ceva are nevoie de atenția dumneavoastră. Imaginea de mai jos arată alarmele așa cum apar pe pompă, împreună cu butoanele pe care le puteți apăsa. Fiecare alarmă este explicată în tabel.


<table>
  <tr>
    <th>Alarmă</th>
    <th>Semnificație / ce trebuie să faceți</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmele pompei"></td>
    <td><strong>H1 Pump battery empty</strong> — bateriile AAA sunt descărcate. Înlocuiți-le imediat.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> — pompa a detectat o defecțiune a motorului. Nu mai folosiți pompa și contactați furnizorul.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> — insulina s-a terminat. Administrarea nu poate fi finalizată.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> — tubul sau canula este blocată. Verificați setul de perfuzie și înlocuiți-l dacă este necesar.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> — nu a fost detectat niciun rezervor.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> — tubul s-a desprins. Reconectați sau înlocuiți setul de perfuzie.</td></tr>
  <tr><td><strong>L3 Low battery</strong> — bateriile sunt aproape descărcate. Înlocuiți-le în curând.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> — insulina rămasă este sub pragul de alarmă.</td></tr>
</table>

### Mesajele pompei

Pe lângă alarme, pompa afișează și **mesaje**: ecrane scurte care vă cer să confirmați o acțiune sau care vă informează despre starea pompei. Tabelul de mai jos arată fiecare ecran de mesaj și explică ce înseamnă.


<table>
  <tr>
    <th>Mesaj</th><th>Semnificație</th>
    <th>Mesaj</th><th>Semnificație</th>
    <th>Mesaj</th><th>Semnificație</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="mesaj 1"></td>
    <td>Dispozitivul a fost oprit prea mult timp. Vă rugăm să setați din nou ora.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="mesaj 2"></td>
    <td>Valoarea depășește maximul. Vă rugăm să introduceți din nou.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="mesaj 3"></td>
    <td>S-au administrat ** U acum ** minute.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="mesaj 4"></td>
    <td>Pentru acest bolus se pot administra maximum ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="mesaj 5"></td>
    <td>Limita de bolus pe 4 ore a fost atinsă: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="mesaj 6"></td>
    <td>Limita zilnică de bolus a fost atinsă: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="mesaj 7"></td>
    <td>Bolus întrerupt. Vă rugăm să verificați înregistrarea.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="mesaj 8"></td>
    <td>Administrarea nu poate fi reluată cât timp este activă alarma curentă.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="mesaj 9"></td>
    <td>Bolus în desfășurare. Schimbarea setului de perfuzie nu este permisă.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="mesaj 10"></td>
    <td>Rată bazală temporară în desfășurare. Schimbarea setului de perfuzie nu este permisă.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="mesaj 11"></td>
    <td>Bolus în desfășurare. Editarea nu este permisă.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="mesaj 12"></td>
    <td>Rată bazală temporară în desfășurare. Editarea nu este permisă.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="mesaj 13"></td>
    <td>Doza este 0. Nu se poate seta.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="mesaj 14"></td>
    <td>Administrare întreruptă. Vă rugăm să mergeți la ecranul principal pentru a relua administrarea.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="mesaj 15"></td>
    <td>Toate administrările sunt întrerupte. Editarea nu este permisă.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="mesaj 16"></td>
    <td>Nu este o baterie nouă.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="mesaj 17"></td>
    <td>Vă rugăm să înlocuiți bateria.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="mesaj 18"></td>
    <td>Vă rugăm să setați din nou ora.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="mesaj 19"></td>
    <td>Vă rugăm să setați din nou parametrii pompei de insulină.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="mesaj 20"></td>
    <td>Există o operațiune nefinalizată.</td>
  </tr>
</table>

## Ecranul de prezentare

Ecranul de prezentare AP550 arată starea pompei:

* Cardul de conexiune din partea de sus: apăsați pe el pentru **conectare** sau **deconectare**.
* Rânduri de informații: număr de serie, baterie, ultima conexiune, unități zilnic, rezervor, rată bazală normală, pas bazală, pas bolus, firmware, bolus maxim, bazală maximă.
* **Istoric pompă** — bolusuri, bazale temporare, alarme, reumpleri și altele. Acest istoric vine chiar de la pompă și rămâne pe telefon.
* **Opriți administrarea / Reluați administrarea** — suspendați sau reluați pompa. AAPS vă cere mai întâi să confirmați.
* **Stare conexiune** — o listă cu evenimentele anterioare de conectare și deconectare.
* **Porniți/opriți sunetul pompei** — dezactivați sau activați sunetul pompei. AAPS vă cere mai întâi să confirmați.

## Setări

Deschideți setările pompei din Configurație (rotița de lângă AP550):

* **Afișați bazala ca procent** — pompa folosește bazale temporare în procente (10 % – 300 %). Când această opțiune este activă, AAPS trimite și afișează bazalele temporare ca procent în loc de U/h.
* **Alertă de risc de hipoglicemie** — pompa avertizează când o glicemie mică este probabilă în viitorul apropiat. AAPS verifică riscul o dată pe zi și după fiecare bolus.
* **Dezasociați** — pompa este uitată.

## Limitele de bolus

Pompa și driverul limitează cantitatea de insulină care poate fi administrată:

* Bolus unic maxim — setat pe pompă.
* **Limita totală de bolus pe 4 ore** — de 2× bolusul maxim al pompei.
* **Limita totală zilnică de bolus** — de 4× bolusul maxim al pompei.

AAPS blochează un bolus care ar depăși una dintre aceste limite.

## Erori și alarme

### Erori în timpul administrării insulinei

Dacă se pierde conexiunea în timp ce rulează un bolus (de exemplu, vă îndepărtați de telefon), AAPS afișează un mesaj că a pierdut comunicarea cu pompa și vă cere să **verificați pe pompă cât bolus a fost administrat de fapt**. Cantitatea reală este citită din pompă la următoarea conexiune.

### Coduri de eroare la administrare

Când o administrare eșuează, pompa raportează un cod. Cele mai importante:

| Cod | Semnificație                                                                 |
| --- | ---------------------------------------------------------------------------- |
| 01  | Administrare întreruptă manual                                               |
| 03  | Motorul pompei funcționează anormal                                          |
| 04  | Bateria pompei este descărcată                                               |
| 05  | Limita zilnică de doză a fost atinsă                                         |
| 06  | Ocluzie (tubul pompei este blocat)                                           |
| 07  | Rezervor gol                                                                 |
| 08  | Tubul s-a desprins                                                           |
| 09  | Bolus peste maximul pompei                                                   |
| 10  | Baterie descărcată — sau un bolus / o bazală temporară rulează deja pe pompă |
| 12  | Eroare de comunicare, vă rugăm să reconectați pompa                          |

### Probleme de conectare

Cât timp AAPS încearcă să contacteze pompa, vă reamintește la câteva minute:

1. Vă rugăm să verificați că pompa este în raza de căutare.
2. Vă rugăm să verificați că Bluetooth este pornit pe pompă și pe telefon.

Dacă AAPS nu primește date de glicemie mai mult de 10 minute, afișează o notificare („Date de glicemie AAPS pierdute”), ca să puteți verifica conexiunea.

### Profil bazal diferit

Dacă profilul bazal din pompă nu se potrivește cu profilul din AAPS, pompa raportează propria rată (de exemplu „rata bazală a pompei: 0,80 U/h, vă rugăm să setați din nou profilul”). Trimiteți din nou profilul din AAPS.

## Dezasocierea și schimbarea telefonului

* **Dezasociați** — în setările pompei apăsați „Dezasociați” și confirmați. Driverul uită adresa și numărul de serie al pompei. Pompa rămâne asociată în setările Bluetooth din Android; dacă doriți, o puteți elimina și de acolo.
* **Asocierea unei alte pompe** — porniți din nou asistentul de asociere. Asocierea unei pompe noi înlocuiește înregistrarea veche, iar istoricul pompei vechi nu este combinat.
* **Schimbarea telefonului** — dezasociați pe telefonul vechi (sau doar asociați din nou), apoi [exportați setările](../Maintenance/ExportImportSettings.md) pe telefonul vechi, instalați AAPS pe telefonul nou și [importați setările](../Maintenance/ExportImportSettings.md). Dacă conexiunea nu revine, asociați din nou pompa așa cum este descris [mai sus](#AP550-Insulin-Pump-pairing-pump).

## Schimbarea fusului orar cu AP550

AP550 nu acceptă modificări ale orei mai mari de 24 de ore. Dacă traversați fusuri orare, AAPS actualizează ora pompei la următoarea conexiune după ce ora telefonului s-a schimbat. Dacă diferența este mai mare de 24 de ore, AAPS vă cere să verificați mai întâi ora pe telefon și pe pompă.

Rețineți că modificările de oră pe pompă pot duce la înregistrări bazale greșite în istoricul pompei. Vedeți și [Schimbarea fusului orar cu pompele](#timezone-traveling-with-pumps).