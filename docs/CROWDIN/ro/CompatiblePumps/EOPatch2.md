# EOPatch2

Plasturele necesită insulină U-100 cu acțiune rapidă, cum ar fi NovoRapid sau Humalog. Folosiți insulina cu acțiune rapidă prescrisă de medicul dumneavoastră.

Cea mai mică doză pe care o poate administra plasturele este de 0,05 U. Setați fiecare rată bazală din **Profil** la cel puțin 0,05 U/h, în trepte de 0,05 U/h. Altfel, **AAPS** rotunjește fiecare rată la cea mai apropiată valoare de 0,05 U/h (niciodată în jos la 0) și folosește ratele pe care le administrează de fapt plasturele, astfel că totalul de insulină pe zi diferă ușor de cel din **Profil**. În același mod, bolusurile trebuie să fie de cel puțin 0,05 U.

```{contents} Table of contents
:depth: 1
:local: true
```

## Capacități pompă cu AAPS

* Comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
* Schimbările de oră de vară și de fus orar trebuie gestionate manual.

## Configurarea pompei

1. Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal **AAPS** și selectați **Configurație**.
1. În secțiunea **Pompă**, selectați **EOPatch2**.
1. Apăsați tasta Înapoi pentru a reveni la ecranul principal.

![Meniul cu intrarea Configurație](../images/v4/Configuration/configuration_menu.png) ![Configurație > Pompă cu modulul EOPatch2](../images/v4/Configuration/configuration_pump_list_3.png)

După ce este selectat, cardul **EOPatch2** afișează două butoane, **Setări** și **Deschideți modulul**:

![Modulul EOPatch2 selectat în Configurație > Pompă](../images/v4/Pumps/eopatch2_enabled.png)

## Setări

Deschideți setările EOPatch2 în unul din două moduri:

* apăsați **Setări** pe cardul **EOPatch2** din **Configurație**, sau
* deschideți ecranul pompei (**Gestionați** → **Pompă**) și apăsați pictograma roată dințată din colțul din dreapta sus.

Există trei setări:

![Setările EOPatch2](../images/v4/Pumps/eopatch_settings.png)

### Alarme de rezervor aproape gol

Apare un avertisment când insulina rămasă în plasture scade la această cantitate sau sub ea. O puteți seta de la 10 la 50 U, în trepte de 5 U. Valoarea implicită este 10 U.

### Memento de expirare plasture

Vă reamintește cât timp a mai rămas până la expirarea plasturelui curent. O puteți seta de la 1 la 24 de ore, în trepte de 1 oră. Valoarea implicită este 4 ore.

### Memento audio plasture

Când este activată, plasturele emite un semnal sonor la începutul și la sfârșitul unui bolus, bolus extins sau al unei bazale temporare. Nu are niciun efect asupra bazalei dumneavoastră obișnuite. Valoarea implicită este dezactivat.

## Activarea unui plasture nou

### Deschideți asistentul de activare

Deschideți ecranul pompei cu **Gestionați** → **Pompă** (sau apăsați **Deschideți modulul** pe cardul **EOPatch2** din **Configurație**). Când niciun plasture nu este activ, ecranul afișează **Neactivat** și un buton **Activați plasturele** în partea de jos.

Apăsați **Activați plasturele** pentru a porni asistentul.

![Ecranul pompei EOPatch2 cu butonul Activați plasturele](../images/v4/Pumps/eopatch_pump_screen.png)

Asistentul vă ghidează prin fiecare pas. Rândul de puncte din partea de sus arată cât de departe ați ajuns.

```{note}
Dacă nu ați activat niciodată un **Profil** în **AAPS**, asistentul afișează mai întâi o pagină **Profil necesar**. Selectați profilul de folosit și apăsați **Activați profil**.
```

### Umplere insulină

Introduceți acul seringii în orificiul de umplere cu insulină al plasturelui. Împingeți încet pistonul pentru a umple plasturele. Când în plasture sunt peste 80 U, acesta emite un semnal sonor o dată și pornește (se inițializează).

Când auziți semnalul sonor, apăsați **Începeți asocierea**.

![Pasul Umplere insulină cu butonul Începeți asocierea](../images/v4/Pumps/eopatch_activate_filling.png)

```{warning}
- Nu rotiți maneta de acționare a acului până când asistentul nu vă spune să o faceți. Rotirea ei prea devreme poate cauza probleme grave în timpul umplerii sau al verificării de siguranță.
- Plasturele conține între 80 și 200 U. Dacă introduceți mai puțin de 80 U, plasturele nu funcționează.
- Scoateți insulina din frigider cu 15 până la 30 de minute înainte de umplere, ca să ajungă la temperatura camerei. Insulina trebuie să aibă cel puțin 10°C.
```

### Asocierea plasturelui

**AAPS** încearcă acum să se asocieze automat cu plasturele. În timpul asocierii apar două cereri de asociere Bluetooth Android. Apăsați **OK** la prima. Apăsați din nou **OK** la a doua, care afișează o cheie de acces.

```{warning}
- Țineți plasturele și telefonul la cel mult 30 cm unul de celălalt în timpul asocierii.
- După ce plasturele a pornit, emite un semnal sonor la fiecare 3 minute până la finalizarea asocierii.
- Trebuie să terminați activarea plasturelui în cel mult 60 de minute de la pornirea lui. Dacă nu reușiți, eliminați plasturele.
```

![Pasul Asocierea plasturelui](../images/EOPatch/eopatch_pairing.png) ![Prima cerere de asociere Bluetooth](../images/EOPatch/eopatch_bluetooth_pairing_request.png) ![A doua cerere de asociere Bluetooth, cu cheia de acces](../images/EOPatch/eopatch_bluetooth_passkey.png)

```{admonition} Older screenshot
:class: note
Cele două capturi de ecran de asociere Bluetooth provin dintr-o versiune mai veche de **AAPS**: ecranul **AAPS** din spatele cererii de asociere Android arată diferit în **AAPS** 4.
```

### Selectați insulina

Selectați insulina cu care ați umplut plasturele și apăsați **Următor**. **AAPS** aplică o schimbare de profil cu această insulină după activare.

### Pregătiți-vă pentru atașarea plasturelui

Îndepărtați banda adezivă de pe plasture, apoi apăsați **Următor**.

Dacă iese un ac, sau dacă plasturele este ud, murdar ori are banda adezivă îndoită, apăsați în schimb **Eliminați** și folosiți un plasture nou.

![Pasul Pregătiți-vă pentru atașarea plasturelui](../images/EOPatch/eopatch_prepare_attaching.png)

### Locul de inserție

Acest pas apare doar dacă **Gestionați rotația locului de infuzare al pompei** este activat în setările de rotație a locurilor. Apăsați locul de pe schema corpului unde veți atașa plasturele și apăsați **Următor**, sau apăsați **Omiteți**.

### Se atașează plasturele

Insulina trebuie să ajungă într-un loc cu țesut gras sub piele, dar cu puțini nervi sau vase de sânge. Abdomenul, brațul sau coapsa sunt alegeri bune. Curățați și uscați locul, apoi lipiți plasturele pe piele.

Verificați locul de infuzare, apoi apăsați **Începeți verificarea de siguranță**.

```{warning}
- Apăsați uniform marginile benzii plasturelui, astfel încât întregul plasture să se lipească ferm de piele.
- Dacă plasturele nu se lipește complet, poate pătrunde aer între plasture și piele. Aceasta slăbește adezivul și rezistența la apă a plasturelui.
```

![Pasul Se atașează plasturele](../images/EOPatch/eopatch_attaching.png)

### Verificare de siguranță

Verificarea de siguranță durează aproximativ 30 de secunde. Când se termină, plasturele emite un semnal sonor o dată. Dacă eșuează, apăsați **Reîncercați**.

```{warning}
Pentru utilizare în siguranță, nu rotiți maneta de acționare a acului până când verificarea de siguranță nu este încheiată.
```

![Pasul Se atașează plasturele cu butonul Începeți verificarea de siguranță](../images/EOPatch/eopatch_start_safety_check.png) ![Verificarea de siguranță în curs](../images/EOPatch/eopatch_safety_check_in_progress.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de la **Pregătiți-vă pentru atașarea plasturelui** până la **Verificare de siguranță** provin dintr-o versiune mai veche de **AAPS** și pot arăta diferit în **AAPS** 4.
```

### Introducerea acului

Țineți plasturele ferm. Rotiți maneta de acționare a acului în sus cu mai mult de 100° pentru a introduce acul. Plasturele emite un semnal sonor o dată când acul este introdus corect. Apoi continuați să rotiți maneta până la capăt, pentru a o scoate. Apăsați **Următor**.

```{caution}
Dacă treceți la pasul următor fără să auziți semnalul sonor, apare o **Eroare la inserarea acului**. Verificați dacă ați auzit semnalul sonor și apăsați **Reîncercați**. Dacă eroarea persistă, apăsați **Eliminați** pentru a dezactiva plasturele.
```

### A fost finalizată activarea plasturelui

Ultima pagină confirmă că plasturele este activ și că vă va reaminti când se apropie de ora expirării. Apăsați **Finalizați** pentru a reveni la ecranul pompei.

## Eliminarea plasturelui

Înlocuiți plasturele când are puțină insulină, când expiră sau dacă este defect. Recomandăm să folosiți fiecare plasture cel mult 84 de ore după pornire.

1. Deschideți ecranul pompei (**Gestionați** → **Pompă**). Cât timp un plasture este activ, apăsați **Eliminați plasturele**.
1. Pagina **Eliminați plasturele** arată timpul rămas și insulina rămasă în plasture. Apăsați **Eliminați plasturele**.
1. O fereastră vă cere confirmarea. Apăsați din nou **Eliminați plasturele**.
1. După ce plasturele a fost dezactivat, asistentul afișează **Eliminarea plasturelui s-a finalizat.** Scoateți plasturele de pe corp și apăsați **Confirmați**.

După aceea, asistentul trece direct la activarea unui plasture nou (vedeți mai sus). Apăsați săgeata înapoi dacă doriți să vă opriți aici.

Cât timp niciun plasture nu este activ, **AAPS** afișează pompa ca suspendată și înregistrează o bazală temporară de 0 U/h, astfel că nicio insulină bazală nu este luată în calcul în IOB până la activarea următorului plasture.

![Ecranul pompei EOPatch2 cu butonul DISCARD/CHANGE PATCH](../images/EOPatch/eopatch_pump_screen_discard.png) ![Pagina Eliminați plasturele](../images/EOPatch/eopatch_discard_patch.png) ![Fereastra de confirmare Eliminați plasturele](../images/EOPatch/eopatch_discard_confirm.png) ![Eliminarea plasturelui s-a finalizat](../images/EOPatch/eopatch_discard_completed.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, deschideți ecranul pompei din **Gestionați** → **Pompă**, iar butonul de pe el se numește **Eliminați plasturele**.
```

```{admonition} If the patch does not respond
:class: warning
Dacă **AAPS** nu poate comunica cu plasturele, poate afișa o pagină despre oprirea manuală a alarmei plasturelui: scoateți plasturele de pe corp, desprindeți banda adezivă și folosiți o agrafă pentru a apăsa ferm în orificiul de lângă orificiul de umplere cu insulină.

Pagina **Eliminați plasturele** are și un buton **Resetare forțată**. Acesta șterge plasturele doar din **AAPS**, fără a trimite nicio comandă plasturelui. Plasturele continuă să administreze insulină până când bateria se epuizează sau îl opriți manual. Folosiți-l doar dacă o eliminare obișnuită eșuează și scoateți plasturele de pe corp.
```

## Suspendarea și reluarea administrării insulinei

Suspendarea administrării insulinei anulează și orice bolus extins și orice bazală temporară. La reluare, acestea **nu** se repornesc. Cât timp administrarea insulinei este suspendată, plasturele emite un semnal sonor la fiecare 15 minute.

### Suspendarea administrării insulinei

1. Deschideți ecranul pompei (**Gestionați** → **Pompă**) și apăsați **Suspendați pompa**.
1. O fereastră explică ce va fi suspendat. Apăsați **Confirmați**.
1. În fereastra **Timp de suspendare bazală**, alegeți cât timp să se suspende: 30 minute, 1 oră, 1 oră și 30 minute sau 2 ore. Apăsați **Confirmați**.

Administrarea insulinei este suspendată pentru timpul ales.

![Ecranul pompei EOPatch2 cu butonul SUSPEND](../images/EOPatch/eopatch_pump_screen_suspend.png) ![Fereastra de confirmare a suspendării](../images/EOPatch/eopatch_suspend_confirm.png) ![Fereastra Timp de suspendare bazală](../images/EOPatch/eopatch_suspend_duration.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, deschideți ecranul pompei din **Gestionați** → **Pompă**, iar butonul de pe el se numește **Suspendați pompa**.
```

### Reluarea administrării insulinei

1. Deschideți ecranul pompei (**Gestionați** → **Pompă**) și apăsați **Reluați pompa**.
1. În fereastra **Reluați administrarea insulinei**, apăsați **Confirmați**.

![Ecranul pompei EOPatch2 cu butonul RESUME](../images/EOPatch/eopatch_pump_screen_resume.png) ![Fereastra Reluați administrarea insulinei](../images/EOPatch/eopatch_resume_confirm.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de mai sus provin dintr-o versiune mai veche de **AAPS**. În **AAPS** 4, deschideți ecranul pompei din **Gestionați** → **Pompă**, iar butonul de pe el se numește **Reluați pompa**.
```

```{warning}
Când timpul de suspendare se încheie, **AAPS** afișează o atenționare **Sfârșitul suspendării de insulină**. Administrarea insulinei **nu** repornește până când nu o confirmați. Dacă nu o faceți, puteți dezvolta hiperglicemie.
```

(eopatch2-alarms-and-warnings)=

## Alarme și atenționări

### Alarme

Alarmele sunt pentru situații urgente, cu prioritate maximă, și necesită acțiunea dumneavoastră imediat. **AAPS** emite o alarmă care sună până când o confirmați și afișează mesajul ca notificare pe ecranul **Prezentare generală**. O alarmă înseamnă că există o problemă cu plasturele folosit. În multe cazuri, plasturele trebuie eliminat și înlocuit cu unul nou.

Când apăsați **Confirmați** pe notificare, **AAPS** gestionează alarma. Pentru majoritatea alarmelor, aceasta dezactivează plasturele. Pentru o alarmă **Temperatură nepotrivită**, butonul este **Reîncercați**.

![Alarma EOPatch2](../images/EOPatch/eopatch_alarm.png) ![Alarma EOPatch2 după dezactivarea plasturelui](../images/EOPatch/eopatch_alarm_patch_deactivated.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran ale alarmelor provin dintr-o versiune mai veche de **AAPS** și pot arăta diferit în **AAPS** 4.
```

Diferitele alarme sunt explicate mai jos.

| Alarmă                        | Explicație                                                                                                                                                                      |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rezervor gol                  | Plasturele a rămas fără insulină.                                                                                                                                               |
| Plasture expirat              | Timpul de utilizare al plasturelui s-a încheiat și acesta nu mai poate administra insulină.                                                                                     |
| Ocluzie                       | Calea insulinei din plasture pare blocată.                                                                                                                                      |
| Autotestul la pornire a eșuat | Plasturele a găsit o eroare neașteptată în timpul autotestării după pornire.                                                                                                    |
| Temperatură necorespunzătoare | Plasturele este în afara temperaturii normale de funcționare în timp ce îl activați sau îl folosiți. Mutați plasturele într-un loc cu temperatură potrivită (4,4 până la 37°C). |
| Eroare la inserarea acului    | Acul nu a fost introdus corect în timpul activării. Verificați dacă marginea plasturelui pentru inserarea acului și maneta de acționare a acului sunt în linie dreaptă.         |
| Eroare baterie plasture       | Bateria internă a plasturelui este pe cale să se epuizeze și plasturele se va opri.                                                                                             |
| Eroare de activare plasture   | Plasturele nu a fost activat complet în 60 de minute de la pornire.                                                                                                             |
| Eroare plasture               | Plasturele a găsit o eroare neașteptată în timpul activării sau al utilizării.                                                                                                  |

### Atenționări

Atenționările sunt pentru situații cu prioritate medie sau mică. O atenționare apare ca notificare pe ecranul **Prezentare generală**.

![Atenționare EOPatch2 afișată pe ecranul Prezentare generală](../images/EOPatch/eopatch_warning_overview.png)

```{admonition} Older screenshot
:class: note
Această captură de ecran provine dintr-o versiune mai veche de **AAPS**: în **AAPS** 4 atenționarea apare pe ecranul principal, care arată diferit.
```

Diferitele atenționări sunt explicate mai jos.

| Atenție                                       | Explicație                                                                                                                                |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Sfârșit suspendare insulină                   | Timpul de suspendare ales s-a încheiat. Apăsați **Reluați pompa** pe notificare pentru a reporni administrarea insulinei.                 |
| Rezervor pe terminate                         | Insulina rămasă în patch este sub cantitatea setată în **Alerte rezervor aproape gol**.                                                   |
| Durata de funcționare a plasturelui a expirat | Perioada de utilizare a plasturelui s-a încheiat.                                                                                         |
| Plasturele va expira în curând                | Plasturele trebuie eliminat în 1 oră.                                                                                                     |
| Activare plasture incompletă                  | Activarea plasturelui a fost întreruptă mai mult de 3 minute după asociere. Deschideți ecranul pompei și terminați activarea plasturelui. |
| Baterie plasture pe terminate                 | Bateria plasturelui este slabă.                                                                                                           |

## Unde să obțineți ajutor

Driverul EOPatch2 este dezvoltat de comunitate, pe bază de **voluntariat**. Înainte de a cere ajutor, vă rugăm:

1. **Citiți** secțiunea relevantă din această documentație pentru a confirma cum este destinată să funcționeze funcția.
2. **Întrebați** pe canalul *#AAPS* de pe [Discord](https://discord.gg/4fQUWHZ4Mw) sau pe unul dintre celelalte [canale ale comunității](../GettingHelp/WhereCanIGetHelp.md).
3. **Raportați o eroare** căutând printre [problemele existente](https://github.com/nightscout/AndroidAPS/issues); dacă a dumneavoastră nu este listată, deschideți o [problemă nouă](https://github.com/nightscout/AndroidAPS/issues) și atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).

Când cereți ajutor, includeți marca și modelul telefonului, versiunea de Android, versiunea **AAPS** și o descriere simplă a problemei (ce s-a schimbat, când a funcționat ultima dată).
