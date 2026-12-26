# Accu-Chek Insight

**Aceasta aplicatie face parte dintr-o soluție de pancreas artificial DIY (Do-it-Yourself), realizata personal) care nu este un produs finit, ceea ce inseamna ca va trebui ca TU sa citesti, să studiezi si să înțelegi sistemul, inclusiv cum să îl folosesti. Nu este ceva creat pentru a gestiona in totalitate tratamentul diabetul, dar permite îmbunătățirea calitatii vieții cu diabet, dacă acordati timpul necesar. Nu vă grăbiți, ci acordați-vă timp să învățați. Doar tu esti responsabil de utilizarea acestui sistem.**

```{admonition} Accu-Chek Insight este scoasă treptat din uz :class: note

Roche se retrage de pe piața pompelor de insulină pentru a-și concentra portofoliul de diabet pe CGM-ul Accu-Chek SmartGuide. Compania a anunțat încetarea vânzărilor pompelor Accu-Chek Combo și Accu-Chek Insight; micropompa Accu-Chek Solo, rămasă în ofertă, este și ea retrasă treptat (ultimele livrări în Germania, la sfârșitul anului 2025). Schimbarea se aplică pe regiuni, începând cu Germania; se așteaptă ca și alte piețe europene să urmeze. Suportul pentru Insight este deja listat ca încheiat (vedeți [Pompe care nu se mai vând](./Future-possible-Pump-Drivers.md)). Dacă folosiți această pompă, planificați din timp trecerea la o pompă acceptată.

    <br />```{note}
    Înainte ca **AAPS** să aibă un driver nativ pentru Insight, pompa Insight era controlată prin aplicația separată [SightRemote](https://github.com/TebbeUbben/SightRemote). SightRemote nu mai este necesară și nu mai este întreținută: dacă încă o aveți instalată din acea perioadă, dezinstalați-o și folosiți în schimb o versiune actuală de **AAPS**.
    

```{contents} Cuprins :depth: 1 :local: true

    <br />## Funcțiile pompei cu AAPS
    
    * Comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
    * Gestionare automată a orei de vară și a fusului orar.
    
    ## Cerințe hardware și software
    
    * O pompă Roche Accu-Chek Insight (orice versiune de firmware, toate funcționează)
    
    Notă: AAPS va scrie întotdeauna datele în **primul profil de rată bazală din pompă**.
    
    * Un telefon Android cu Android 12 sau mai nou (vedeți [Telefoane](../Getting-Started/Phones.md))
    * Aplicația AAPS instalată pe telefon
    
    ## Configurare
    
    * Pompa Insight trebuie conectată la un singur dispozitiv în același timp. Dacă ați folosit anterior telecomanda Insight (glucometrul), trebuie să eliminați glucometrul din lista de dispozitive asociate a pompei: **Menu** > **Settings** > **Communication** > **Remove device**.
    
       ![Captură de ecran: eliminarea glucometrului Insight](../images/Insight_RemoveMeter.png)
    
    * În [Configurație > Pompă](#Config-Builder-pump), selectați cardul **Accu-Chek Insight**. O singură pompă poate fi activă la un moment dat.
    
       ![Configurație > Pompă cu modulul Accu-Chek Insight](../images/v4/Configuration/configuration_pump_list_1.png)
    
       După ce este selectat, cardul **Accu-Chek Insight** afișează două butoane, **Setări** și **Deschideți modulul**:
    
       ![Modulul Accu-Chek Insight selectat în Configurație > Pompă](../images/v4/Pumps/accu_chek_insight_enabled.png)
    
       **Setări** deschide setările driverului Accu-Chek Insight (vedeți [Setările din AAPS](#Accu-Chek-Insight-Pump-settings-in-aaps)).
    
       **Deschideți modulul** (sau **Gestionați → Pompă**) deschide ecranul pompei Accu-Chek Insight. Înainte de asocierea pompei, ecranul arată astfel:
    
       ![Ecranul pompei Accu-Chek Insight înainte de asociere](../images/v4/Pumps/accu_chek_insight_pump_screen.png)
    
    (accu-chek-insight-pairing)=
    ### Asociere
    
    * Pe ecranul pompei, apăsați **Asociere Insight**. Asistentul de asociere se deschide și caută dispozitive Bluetooth din apropiere (partea de sus a imaginii de mai jos).
    * Pe pompa Insight, mergeți la **Menu** > **Settings** > **Communication** > **Add Device**. Pompa afișează următorul ecran (partea de jos a imaginii de mai jos) cu numărul de serie al pompei.
    
       ![Captură de ecran: asocierea Insight 1](../images/Insight_Pairing1.png)
    
    * Reveniți pe telefon și apăsați numărul de serie al pompei din lista dispozitivelor Bluetooth. Dacă Android vă cere să confirmați asocierea, apăsați **Asociați**.
    
       ![Captură de ecran: asocierea Insight 2](../images/Insight_Pairing2.png)
    
    * Pompa și telefonul afișează amândouă un cod. Verificați că codurile sunt identice pe ambele dispozitive. Confirmați pe pompă și apăsați **Da** pe telefon. (Apăsați **Nu** dacă codurile nu se potrivesc.)
    
       ![Captură de ecran: asocierea Insight 3](../images/Insight_Pairing3.png)
    
    * Telefonul afișează **Asociere reușită**. Apăsați **Ieșire** pentru a reveni la ecranul pompei.
    
       ![Captură de ecran: asocierea Insight 4](../images/Insight_Pairing4.png)
    
    * Pentru a verifica dacă totul este în ordine, priviți ecranul pompei (**Gestionați → Pompă**). După asocierea pompei, ecranul afișează informații despre pompă, precum **Număr de serie**, **Data fabricării**, **Versiunea de software** și **Adresa Bluetooth**.
    
       ![Captură de ecran: informații despre asocierea Insight](../images/Insight_PairingInformation.png)
    
       ```{admonition} Captură de ecran mai veche
       :class: note
       Cu excepția părții de sus a primei imagini, capturile de ecran de asociere de mai sus provin dintr-o versiune mai veche de **AAPS** și pot arăta diferit în **AAPS** 4.
       ```
    
    * Pentru a elimina asocierea, apăsați **Dezasociați** pe ecranul pompei și confirmați **Resetați informațiile de asociere?**. Butonul **Asociere Insight** apare din nou.
    
    Notă: Între pompă și telefon nu există o conexiune permanentă. **AAPS** se conectează doar când este nevoie (de exemplu, pentru a seta o rată bazală temporară, a administra un bolus sau a citi istoricul pompei). În caz contrar, bateriile telefonului și ale pompei s-ar consuma mult prea repede.
    
    (Accu-Chek-Insight-Pump-settings-in-aaps)=
    ## Setările din AAPS
    
    Deschideți setările cu **Setări** pe cardul **Accu-Chek Insight** din **Configurație** > **Pompă** sau cu pictograma roată dințată din colțul din dreapta sus al ecranului pompei.
    
    ![Setările driverului Accu-Chek Insight](../images/v4/Pumps/accu_chek_insight_settings.png)
    
    În setările Insight din **AAPS** puteți activa următoarele opțiuni:
    
    * **Înregistrați schimbările de rezervor**: înregistrează automat o schimbare a cartușului de insulină când schimbați cartușul în pompă.
    
    * **Înregistrați schimbările de furtun**: adaugă o notă în baza de date **AAPS** atunci când rulați programul de „umplere a furtunului” pe pompă.
    
    * **Înregistrați schimbările locului de inserție**: adaugă o notă în baza de date **AAPS** atunci când rulați programul de „umplere a canulei” pe pompă. **Notă: schimbarea locului de inserție resetează și Autosens.**
    
    * **Înregistrați schimbările de baterie**: înregistrează o schimbare de baterie atunci când puneți o baterie nouă în pompă.
    
    * **Înregistrați schimbările modului de operare**: adaugă o notă în baza de date **AAPS** de fiecare dată când porniți, opriți sau puneți pompa în pauză.
    
    * **Înregistrați alertele**: adaugă o notă în baza de date **AAPS** de fiecare dată când pompa emite o alertă (cu excepția mementourilor, anulării bolusului și anulării TBR, care nu sunt înregistrate).
    
    * **Activați emularea TBR**: pompa Insight poate seta rate bazale temporare (TBR) de cel mult 250%. Pentru a ocoli această limită, emularea TBR cere pompei să administreze un bolus extins pentru insulina în plus, dacă se solicită o TBR de peste 250%.
    
      **Notă: Folosiți un singur bolus extins la un moment dat. Mai multe boluri extinse în același timp pot cauza erori.**
    
    * **Dezactivați vibrațiile la administrarea manuală de bolus**: împiedică pompa Insight să vibreze atunci când administrează un bolus manual (sau un bolus extins). Disponibil doar cu firmware Insight 3.x.
    
    * **Dezactivați vibrațiile la administrarea automată de bolus**: împiedică pompa Insight să vibreze atunci când administrează un bolus automat (SMB sau bazală temporară cu emulare TBR). Disponibil doar cu firmware Insight 3.x.
    
    * **Durata min. de recuperare [s]** și **Durata max. de recuperare [s]**: cât timp așteaptă **AAPS** înainte de a încerca din nou după o încercare de conectare eșuată. Poți alege de la 0 la 20 de secunde. Dacă aveți probleme de conexiune, alegeți un timp de așteptare mai lung.
        <br><br>Exemplu pentru durata min. de restabilire = 5 și timpul max. de recuperare = 20
        <br><br>fără conexiune -> așteptați <b>5</b> sec.
          <br>  reîncercare -> fără conexiune -> așteptați <b>6</b> sec.
          <br>  reîncercare -> fără conexiune -> așteptați <b>7</b> sec.
          <br>  reîncercare -> fără conexiune -> așteptați <b>8</b> sec.
          <br>...
          <br>reîncercare -> fără conexiune -> așteptați <b>20</b> sec.
          <br>reîncercare -> fără conexiune -> așteptați <b>20</b> sec.
          <br>...
    
    * **Întârziere a deconectării [s]**: cât timp (în secunde) așteaptă **AAPS** înainte de a se deconecta de la pompă după terminarea unei operațiuni. Puteți alege între 0 și 15 secunde. Valoarea implicită este de 5 secunde.
    
    Pentru perioadele în care pompa a fost oprită, **AAPS** înregistrează o rată bazală temporară de 0%.
    
    ### Ecranul pompei
    
    Ecranul pompei Accu-Chek Insight (**Gestionați → Pompă**) arată starea curentă a pompei, de exemplu **Stare**, **Ultima conexiune**, **Modul de funcționare**, **Baterie**, **Nivel rezervor**, dozele zilnice totale de azi (**Bolus DZT**, **Bazală DZT**), ratele bazale și ultimul bolus. După asocierea pompei, ecranul are aceste butoane:
    
    * **Actualizați**: actualizează starea pompei.
    * **Enable notification of TBR end (pump setting)** / **Disable notification of TBR end (pump setting)**: o pompă Insight standard emite o alarmă la încheierea unei TBR. Acest buton activează sau dezactivează alarma, fără a fi nevoie de un program de configurare.
    * **Dezasociați**: elimină asocierea cu pompa (vedeți [Asociere](#accu-chek-insight-pairing)).
    
    ![Captură de ecran: starea Insight](../images/Insight_Status2.png)
    
    ```{admonition} Captură de ecran mai veche
    :class: note
    Captura de ecran de mai sus provine dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, ecranul pompei arată diferit și are și un buton **Dezasociați**.
    

## Setările pompei

Configurați alarmele în pompă după cum urmează:

* Menu > Settings > Device settings > Mode settings > Quiet > Signal > Sound
* Menu > Settings > Device settings > Mode settings > Quiet > Volume > 0 (remove all bars)
* Menu > Modes > Signal mode > Quiet

Aceasta va reduce la tăcere toate alarmele din pompă, permițând AAPS să decidă dacă o alarmă este relevantă pentru dumneavoastră. Dacă AAPS nu confirmă o alarmă, volumul acesteia va crește (mai întâi semnal sonor, apoi vibrații).

(Accu-Chek-Insight-Pump-vibration)=

### Vibrare

În funcție de versiunea de firmware a pompei dumneavoastră, Insight va vibra scurt de fiecare dată când un bolus este administrat (de exemplu, când AndroidAPS inițiază un SMB sau emularea prin TBR livrează un bolus extins).

* Firmware 1.x: Fără vibrații din proiectare.
* Firmware 2.x: Vibrațiile nu pot fi dezactivate.
* Firmware 3.x: AAPS livrează silențios bolusul.

Versiunea de firmware poate fi găsită în meniu.

## Înlocuire baterie

Durata de viață a bateriei pentru Insight în buclă este între 10 și 14 zile, cel mult 20 de zile. Utilizatorul care a raportat acest lucru utilizează baterii cu litiu de tip Energizer.

Pompa Insight are o baterie internă mică pentru a păstra funcțiile esențiale precum ceasul care rulează în timp ce se schimbă bateria detașabilă. Dacă schimbarea bateriei durează prea mult, această baterie internă se poate termina, ceasul se va reseta, și după introducerea unei baterii noi vi se va cere să completați din nou ora și data. Dacă se întâmplă acest lucru, toate intrările in AndroidAPS înainte de schimbarea bateriei nu vor mai fi incluse în calcule, deoarece timpul corect nu poate fi identificat corespunzător.

(Accu-Chek-Insight-Pump-insight-specific-errors)=

## Insight - erori specifice

### Bolus extins

Utilizați doar un bolus extins la un moment dat, deoarece mai multe bolusuri extinse în același timp ar putea cauza erori.

### Pauză

Uneori pompa Insight nu răspunde în timp ce **AAPS** stabilește conexiunea. **AAPS** afișează atunci notificarea „Timp expirat în timpul negocierii - resetați Bluetooth”.

![Resetare Bluetooth Insight](../images/Insight_ResetBT.png)

Dacă se întâmplă acest lucru, opriți Bluetooth-ul pe pompă ȘI pe telefon timp de aproximativ 10 secunde, apoi porniți-l din nou.

## Traversarea fusurilor orare cu pompa Insight

Pentru informații despre călătoriile prin diverse fusuri orare, vedeți secțiunea [Călătorii de-a lungul fusurilor orare cu pompe](#timezone-traveling-insight).

## Unde să obțineți ajutor

Driverul Insight este dezvoltat de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).