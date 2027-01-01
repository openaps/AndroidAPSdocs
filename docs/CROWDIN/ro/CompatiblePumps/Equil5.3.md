# Equil

Aceste instrucțiuni sunt pentru configurarea pompei de insulină Equil.

```{contents} Table of contents
:depth: 1
:local: true
```

## Capacități pompă cu AAPS

* Pompă patch fără tub, care comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
* **AAPS** tratează Equil ca pe o pompă plasture cu un rezervor de 200 U: ecranul principal afișează luminile de stare ale pompei plasture. Umplerea rezervorului, amorsarea și schimbarea bateriei se fac în asistenții pompei, așa că **Schimbare baterie pompă** nu este oferită.
* **Amorsare/Umplere** este oferită în foaia **Gestionați**, în QuickLaunch și în panoul de stare extins de pe ecranul principal. Folosiți-o doar când pompa este **scoasă de pe placa de bază**, astfel încât insulina să iasă în aer: ca orice amorsare, nu este luată în calcul în IOB, așa că o amorsare cu pompa atașată administrează insulină despre care bucla nu știe.
* Cât timp pompa este suspendată sau oprită, **AAPS** înregistrează o bazală temporară de 0 U/h, deci nicio insulină bazală nu este luată în calcul în IOB.
* Schimbările de oră de vară și de fus orar trebuie gestionate manual.

## Cerințe hardware și software
* **Echipament compatibil Equil**

  **AAPS** acceptă pompele din acest tabel. La asocierea pompei, verifică numărul de serie și versiunea de firmware:

  | Numărul de serie începe cu | Firmware         |
  | -------------------------- | ---------------- |
  | A, D, 0, 1 sau 3           | 5.3 sau mai nouă |
  | A                          | 2.x              |
  | 6, 7, 8 sau 9              | 1.0 sau mai nouă |

  Orice altă pompă este refuzată la asociere, cu mesajul „*AAPS nu acceptă această pompă sau versiunea de firmware*”. Dacă o astfel de pompă este deja asociată, ea continuă să funcționeze, dar **AAPS** afișează același mesaj când începeți o schimbare de rezervor și nu pornește umplerea.

* **AAPS** construit și instalat conform instrucțiunilor [Construire AAPS](../SettingUpAaps/BuildingAaps.md)

## Instalare

### Selectați pompa Equil

Deschideți **meniul** (☰) din colțul din stânga sus, alegeți **[Configurație](#Config-Builder-pump)** și, la **Pompă**, selectați **Equil**.

După selectare, cardul **Equil** afișează două butoane, **Setări** și **Deschideți modulul**:

![Modulul Equil selectat în Configurație > Pompă](../images/v4/Pumps/equil_enabled.png)

**Deschideți modulul** (sau **Gestionați** → **Pompă**) deschide ecranul pompei Equil. Înainte de asocierea pompei, ecranul arată astfel:

![Ecranul pompei Equil înainte de asociere](../images/v4/Pumps/equil_pump_screen.png)

### Setări

Deschideți setările Equil cu **Setări** de pe cardul **Equil** sau cu pictograma roată dințată din colțul din dreapta sus al ecranului pompei.

![Setările driverului Equil](../images/v4/Pumps/equil_settings.png)

* **Alarmă baterie descărcată**: vă avertizează când bateria pompei este descărcată.
* **Alarmă nivel scăzut de insulină**: vă avertizează când insulina din rezervor este puțină.
* **Sunet alertă**: modul în care pompa vă alertează: **Amuțiți**, **Doar vibrare**, **Doar sunet** sau **Vibrare și sunet**.
* **Viteză bolus**: cât de repede este administrat un bolus: **1,5 U/min (standard)** sau **3 U/min**. Un bolus mai rapid poate provoca mai multe alarme de ocluzie.

  Începând cu **AAPS** 4.0.2, vitezele 6 U/min și 12 U/min nu mai sunt oferite. Testele pe o pompă reală au arătat că, la aceste viteze, pompa administrează doar o parte din bolus. Dacă ați ales una dintre ele, **AAPS** setează singur viteza la **3 U/min**.

![Opțiunile pentru viteza bolusului în setările Equil](../images/v4/Pumps/equil_bolus_speed.png)

```{admonition} Max basal and max bolus on the patch
:class: note
Patch-ul însuși refuză orice rată bazală mai mare decât un maxim pe care **AAPS** îl programează în el. **AAPS** ia valoarea mai mare dintre [setarea](../SettingUpAaps/Preferences.md) **bazală maximă** și cea mai mare rată bazală orară din **Profilul** dumneavoastră, astfel încât patch-ul acceptă întotdeauna profilul dumneavoastră și bazalele temporare cerute de buclă. **AAPS** trimite în patch și bolusul maxim permis.

Când schimbați **bazala maximă** sau **bolusul maxim**, **AAPS** trimite automat noile valori în patch. Acestea sunt trimise și la fiecare schimbare de profil. Nu trebuie setat nimic pe patch-ul însuși.
```

### Asocierea pompei

Pe ecranul pompei, apăsați **Asociere**. Un asistent vă ghidează prin fiecare pas. Rândul de puncte din partea de sus arată cât de departe ați ajuns.

Dacă Android întreabă dacă **AAPS** poate găsi și se poate conecta la dispozitivele din apropiere, apăsați **Permiteți**. **AAPS** are nevoie de aceasta pentru a găsi pompa.

![Android cere permisiunea de a găsi dispozitivele din apropiere](../images/Equil/activate1.png)

Asistentul are următorii pași. Apăsați **Următor** pentru a continua sau **Anulați** pentru a părăsi asistentul.

1. **Profil necesar**: se afișează doar dacă nu ați activat niciodată un **Profil** în **AAPS**. Selectați profilul de utilizat și apăsați **Activați profil**.
1. **Asamblați pompa**: asamblați pompa, rezervorul umplut și bateria încărcată.

   ![Pasul Asamblați pompa](../images/Equil/activate2.png)

1. **Găsiți pompa**: **AAPS** caută pompele Equil din apropiere. Selectați pompa dumneavoastră din listă.

   ![Pasul Găsiți pompa, cu o pompă Equil în listă](../images/Equil/find_pump.png)
1. **Asociați dispozitivul**: puteți introduce o parolă de asociere la **Setați parolă asociere**. Trebuie să aibă 4 caractere, alese din `ABCDEF0123456789`. Apăsați **Asociere**.

   ![Pasul Asociați dispozitivul, cu parola de asociere](../images/Equil/activate3.png)

1. **Selectați insulina**: se afișează doar dacă aveți configurată mai mult de o insulină. Selectați insulina din rezervor.
1. **Amorsare / Umplere**: pompa **nu** trebuie să fie pe placa de bază. Apăsați **Amorsare/Umplere** și amorsați rezervorul până când apare o picătură de insulină pe vârful acului. Apăsați **Următor**.

   ![Pasul Amorsare / Umplere](../images/Equil/prime_fill.png)
1. **Rotație loc**: se afișează doar dacă **Gestionați rotația locului de infuzare al pompei** este activată în setările de rotație a locului. Apăsați locul unde veți atașa pompa sau apăsați **Omiteți**.
1. **Atașați pompa**: atașați pompa pe placa ei de bază.

   ![Pasul Atașați pompa](../images/Equil/attach_pump.png)
1. **Amorsați canula**: după ce pompa este pe placa de bază, apăsați **Evacuați aer** pentru a elimina aerul din canulă. Apăsați **Următor**.

   ![Pasul Amorsați canula, cu butonul Evacuați aer](../images/Equil/prime_cannula.png)

1. **Confirmați**: așezați pompa pe corp și apăsați **Finalizați**.

   ![Pasul Confirmați, cu butonul Finalizați](../images/Equil/confirm.png)

```{warning}
Dacă setați propria parolă de asociere (recomandat pentru siguranța dumneavoastră), păstrați-o într-un loc sigur. Parola este salvată în pompă. Pompa o cere la fiecare asociere nouă, până când o dezasociați corect în **AAPS**. Până atunci, pompa nu poate fi folosită nici cu controlerul portabil original (PDA).
```

### Ecranul pompei după asociere

După ce pompa este asociată, ecranul pompei afișează aceste butoane:

* **Actualizați**: citește acum starea și istoricul pompei.
* **Suspendați** / **Reluați administrarea**: oprește sau repornește administrarea de insulină.
* **Schimbare rezervor**: vă ghidează prin detașarea pompei, montarea unui rezervor nou (și, dacă este nevoie, a unei baterii noi), amorsare și atașarea ei din nou. Primul pas întreabă *Veți pune și un nou set de infuzie (placă de bază și canulă)?*
  * **Da, set nou de infuzie**: alegeți locul, canula este amorsată, iar **AAPS** înregistrează o schimbare de insulină și o schimbare de canulă.
  * **Nu, doar rezervor sau baterie**: canula nu este amorsată, iar **AAPS** înregistrează doar o schimbare de insulină. Începând cu **AAPS** 4.0.2, asistentul are un pas **Evacuați aer** înainte să puneți pompa înapoi pe placa de bază: acul pompei este gol după schimbare. Pompa **nu** trebuie să fie pe placa ei de bază. Apăsați **Evacuați aer** până când apare o picătură de insulină pe vârful acului, apoi apăsați **Următor**. Dacă există deja o picătură după umplere, apăsați direct **Următor**.

  După o schimbare de rezervor, nivelul bateriei afișează **-** până când **AAPS** îl citește din nou din pompă.

  ![Primul pas din Schimbare rezervor întreabă despre un set de infuzie nou](../images/Equil/change_reservoir_question.png)

* **Istoric**: afișează evenimentele înregistrate de pompă.
* **Dezasociați dispozitiv**: vă ghidează prin detașarea pompei și dezasocierea ei de **AAPS**. Aceasta oprește administrarea de insulină, mută pistonul pompei înapoi la capăt și șterge asocierea.

### Alarme

* Alarma de insulină scăzută sună o dată la fiecare nivel (10 U, 5 U și 2 U) și când rezervorul este gol. Alarma de baterie descărcată sună o dată la 10% și o dată la 5%. Fiecare nivel alarmează o singură dată, până la următoarea schimbare de rezervor.
* Alarmele și opririle pompei sunt înregistrate și ca anunțuri în tratamente, la ora la care le-a înregistrat pompa, astfel încât să puteți vedea mai târziu când și de ce s-a oprit pompa.
* Dacă rezervorul se golește în timpul unui bolus, **AAPS** înregistrează doar insulina administrată până atunci și vă comunică ambele cantități.

## Unde să obțineți ajutor

Dezvoltarea driverului Equil este realizată de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).
