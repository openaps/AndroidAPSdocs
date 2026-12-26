# DanaRS, Dana-i și Dana-i2

*Aceste instrucțiuni sunt pentru configurarea aplicației și a pompei dacă aveți o DanaRS din 2017 încoace, o Dana-i sau o Dana-i2. Vizitați [Pompa de insulină DanaR](./DanaR-Insulin-Pump.md) dacă aveți în schimb DanaR original.*

**Dana-i2 poate fi folosită începând cu versiunea AAPS 4.0.** Folosește același driver **Dana-i/RS** ca Dana-i.

* La pompele DanaRS/i/i2, aplicația folosește "BASAL A". Datele existente sunt suprascrise.

    {contents} Cuprins
    :depth: 1
    :local: true

## Capacități pompă cu AAPS

* Comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
* Schimbările de oră de vară și de fus orar trebuie gestionate manual (vedeți [Călătoria prin fusuri orare](#timezone-traveling-danarv2-danars)).

(DanaRS-Insulin-Pump-pairing-pump)=

## Asociere pompă

* Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal **AAPS** și selectați **Configurație**.
* Apăsați **Pompă** și selectați **Dana-i/RS**.
    
    ![Configurație > Pompă cu modulul Dana-i/RS](../images/v4/Configuration/configuration_pump_list_2.png)
    
    După ce este selectat, cardul **Dana-i/RS** afișează două butoane, **Setări** și **Deschideți modulul**:
    
    ![Modulul Dana-i/RS selectat în Configurație > Pompă](../images/v4/Pumps/dana_i_rs_enabled.png)
    
    **Setări** deschide setările driverului Dana-i/RS:
    
    ![Setările driverului Dana-i/RS](../images/v4/Pumps/dana_i_rs_settings.png)
    
    **Deschideți modulul** (sau **Gestionați** > **Pompă**) deschide ecranul pompei Dana-i/RS. Înainte de asocierea pompei, ecranul arată astfel:
    
    ![Ecranul pompei Dana-i/RS înainte de asociere](../images/v4/Pumps/dana_i_rs_pump_screen.png)

* Pe ecranul pompei, apăsați **Asociere**. **AAPS** caută pompe din apropiere.

* Apăsați în listă intrarea pompei dumneavoastră. Dacă telefonul dumneavoastră are încă o asociere Bluetooth veche cu această pompă (de exemplu după ce asocierea a fost anulată pe pompă sau pompa a fost asociată cu alt telefon), **AAPS** o elimină mai întâi și pornește o asociere nouă. Nu trebuie să eliminați pompa din setările Bluetooth ale Android.
    
    ![Ecranul Asociere cu o pompă Dana găsită prin căutare](../images/DanaRS_i_Pairing.png)

* **Trebuie să confirmați asocierea pe pompă!** Funcționează la fel ca alte asocieri Bluetooth pe care le cunoașteți (de exemplu, telefon și sistem audio auto).
    
    ![Confirmare asociere Dana RS](../images/DanaRS_Pairing.png)

* Urmăriți procesul de asociere în funcție de tipul și firmware-ul pompei dumneavoastră:
    
    * Pentru DanaRS v1, **AAPS** cere **Parolă pompă (numai versiunea 1)**. Introduceți parola pompei (vedeți [Parola implicită](#DanaRS-Insulin-Pump-default-password)).
    * Pentru DanaRS v3, **AAPS** vă cere să apăsați OK pe pompă și să tastați cele 2 secvențe de cifre și litere afișate pe pompă. Țineți ecranul pompei aprins apăsând butonul minus până când ați terminat. Apoi apăsați **Finalizat**.
    * Pentru Dana-i și Dana-i2 apare dialogul standard de asociere Android. Introduceți numărul de 6 cifre afișat pe pompă.

* Când este afișat **Asociere reușită!**, apăsați **Finalizat**.
    
    ![Asociere reușită!](../images/v4/Pumps/dana_i_rs_pairing_success.png)
    
    Reveniți la ecranul pompei, care acum afișează starea pompei dumneavoastră.
    
    ![Ecranul pompei Dana-i/RS după asociere](../images/v4/Pumps/dana_i_rs_pump_screen_paired.png)

* În **Setări**, selectați **Viteză bolus** pentru a schimba viteza implicită a bolusului (12 s/U, 30 s/U sau 60 s/U).

* Stabiliți pasul bazalei în pompă la 0,01 U/h prin intermediul meniului de doctor (vedeți manualul de utilizare al pompei).
* Setați pasul bolusului în pompă la 0,05 U folosind meniul de doctor (vedeți manualul de utilizare al pompei). **AAPS** citește pașii bazalei și ai bolusului din pompă și îi folosește pentru fiecare bolus, astfel încât un bolus corespunde întotdeauna pasului setat pe pompă. Ecranul pompei îi afișează în rândul **Basal/Bolus step**.
* Activați bolusurile extinse în pompă

### Opțiuni afișate doar pentru unele modele

* **Blocare automată**: la o Dana-i2, ecranul **Opțiunile utilizatorului** (pe ecranul pompei, **Gestionați** > **Pompă**) are un comutator **Blocare automată** pentru setarea de blocare automată a pompei. Apăsați **Salvați opțiunile în pompă** după ce l-ați schimbat.
* **Modul Easy**: la modelele de pompă care au un mod de meniu simplificat, ecranul pompei afișează un rând **Modul Easy** cu **On** sau **Off**.
* Dacă o Dana-i2 refuză un bolus, **AAPS** afișează motivul, de exemplu *Pompa nu este amorsată*, *Insulină insuficientă în rezervor* sau *Easy sleep mode is on in the pump*.

(DanaRS-Insulin-Pump-default-password)=

### Parola implicită

* Pentru DanaRS cu firmware v1 și v2 parola implicită este 1234.
* Pentru DanaRS cu firmware v3 sau Dana-i, parola implicită este derivată din data fabricației și se calculează ca LLZZ, unde LL este luna și ZZ este ziua în care a fost produsă pompa (de exemplu, "0124" înseamnă luna 01 și ziua 24).
    
    * Din MAIN MENU selectați REVIEW, apoi deschideți SHIPPING INFORMATION din submeniu
    * Numărul 3 este data fabricației. 
    * Pentru v3/i, această parolă este folosită numai pentru blocarea meniului în pompă. Nu este folosită pentru comunicare și nu este necesar să o introduceți în AAPS.

(DanaRS-Insulin-Pump-change-password-on-pump)=

## Schimbă parola pe pompă

* Apăsați butonul OK pe pompă
* În meniul principal selectați "OPȚIUNE" (mută spre dreapta prin apăsarea butonului săgeată de mai multe ori)
    
    ![Meniu principal DanaRS](../images/DanaRSPW_01_MainMenu.png)

* În meniul de opțiuni selectați "USER OPTION"
    
    ![Meniu opțiuni DanaRS](../images/DanaRSPW_02_OptionMenu.png)

* Folosiți butonul săgeată pentru a derula în jos la "11. password"
    
    ![DanaRS 11. Parolă](../images/DanaRSPW_03_11PW.png)

* Apăsați OK pentru a introduce parola veche.

* Introduceți **parola veche** (Parolă implicită vedeți [mai sus](#DanaRS-Insulin-Pump-default-password)) și apăsați OK
    
    ![DanaRS Introduceți parola veche](../images/DanaRSPW_04_11PWenter.png)

* Dacă aici introduceți o parolă greșită, nu va apărea niciun mesaj de eroare!

* Setează **noua parolă** (Schimbă numerele cu + & - butoane / Mută la dreapta cu butonul săgeată).
    
    ![Parola nouă DanaRS](../images/DanaRSPW_05_PWnew.png)

* Confirmați cu butonul OK.

* Apăsați OK pentru a salva setările.
    
    ![Salvați noua parolă DanaRS](../images/DanaRSPW_06_PWnewSave.png)

* Deplasați în jos la "14. EXIT" și apăsați OK pentru a ieși.
    
    ![Ieșire DanaRS](../images/DanaRSPW_07_Exit.png)

(DanaRS-Insulin-Pump-dana-rs-specific-errors)=

## Erori specifice Dana RS

### Eroare în timpul administrării insulinei

În cazul în care conexiunea dintre AAPS și Dana RS este pierdută în timpul administrării insulinei prin bolus (de exemplu, vă îndepărtați de telefon în timp ce Dana RS pompează insulina) vei vedea următorul mesaj și vei auzi un sunet de alarmă.

![Alarmă pentru administrarea insulinei](../images/DanaRS_Error_bolus.png)

* În cele mai multe cazuri, aceasta este doar o problemă de comunicare, iar cantitatea corectă de insulină este administrată.
* Verificați în istoricul pompei că a fost administrat bolusul corect. Puteți face acest lucru pe pompă sau în **AAPS**, pe ecranul pompei (**Gestionați** > **Pompă**) > **Istoric pompă** > **Bolusuri**.
* Ștergeți intrarea de eroare din [tratamente](#screens-bolus-carbs), dacă doriți.
* Cantitatea reală este citită și înregistrată la următoarea conectare. Pentru a forța acest lucru, apăsați **Actualizați** pe ecranul pompei sau așteptați următoarea conectare.

## Notă specială atunci când se schimbă telefonul

Când treceți la un telefon nou, sunt necesari următorii pași:

* [Exportați setările](../Maintenance/ExportImportSettings.md) pe telefonul dumneavoastră vechi
* Transferați setările de pe un telefon vechi pe unul nou

### DanaRS v1

* **Asociați manual** Dana RS cu noul telefon
* Dacă bifați **Înlocuiți și setările pompei** la importare, se importă și setările de conexiune ale pompei, iar AAPS de pe noul telefon va „cunoaște” deja pompa și nu va porni o căutare Bluetooth. Prin urmare, telefonul nou și pompa trebuie asociate manual.
* Instalați AAPS pe noul telefon.
* [Importați setările](../Maintenance/ExportImportSettings.md) pe telefonul dumneavoastră nou

### DanaRS v3, Dana-i, Dana-i2

* Începeți procedura de asociere așa cum este descrisă [mai sus](#DanaRS-Insulin-Pump-pairing-pump).
* Uneori poate fi nevoie să ștergeți mai întâi informațiile de asociere din **AAPS**. Pe ecranul pompei (**Gestionați** > **Pompă**), apăsați **Dezasociați** și confirmați **Resetați informațiile de asociere?**. Apoi apăsați din nou **Asociere**.

## Călătoria prin fusuri orare cu pompele DanaRS, Dana-i și Dana-i2

Pentru informații despre călătoriile de-a lungul fusurilor orare, consultați secțiunea [Călătorii de-a lungul fusurilor orare cu pompe](#timezone-traveling-danarv2-danars).

## Unde să obțineți ajutor

Driverul DanaRS/Dana-i/Dana-i2 este dezvoltat de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).