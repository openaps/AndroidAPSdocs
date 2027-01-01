(medtrum-nano-300u)=
# Medtrum Nano 200U / 300U

Aceste instrucțiuni sunt pentru configurarea pompei de insulină Medtrum.

```{contents} Table of contents
:depth: 1
:local: true
```

## Capacități pompă cu AAPS
* Toată funcționalitatea buclei suportată (SMB, RBT șamd)
* Gestionare automată a orei de vară și a fusului orar
* Bolusul extins nu este acceptat de driverul AAPS

## Cerințe hardware și software
* **Baze de pompă Medtrum compatibile și plasturi cu rezervor**
    - Acceptat în prezent:
        - Medtrum TouchCare Nano 200U cu referințele bazei pompei: **MD0201** și **MD8201**.
        - Medtrum TouchCare 300U cu baza pompei ref.: **MD8301**.
        - Dacă aveți un model neacceptat și sunteți dispuși să donați echipamente sau să asistați cu testarea, vă rugăm să ne contactați prin intermediul discord [aici](https://discordapp.com/channels/629952586895851530/1076120802476441641).
* **AAPS construit și instalat** conform instrucțiunilor [Construire AAPS](../SettingUpAaps/BuildingAaps.md).
* **Telefon Android compatibil** cu o conexiune Bluetooth BLE
    - Vedeți [Notele de lansare](../Maintenance/ReleaseNotes.md) AAPS

## Înainte să începeți

**SIGURANȚA MAI ÎNTÂI** Nu încercați acest proces într-un mediu în care nu vă puteți recupera după o eroare (trebuie să aveți la îndemână plasturi suplimentari, insulină și dispozitive de control al pompei).

**Telecomanda de control și aplicația Medtrum nu vor funcționa cu un plasture care este activat de către AAPS.** Anterior, ați folosit probabil telecomanda sau aplicația Medtrum pentru a trimite comenzi către pompa dumneavoastră. Din motive de securitate, puteți folosi plasturele activat dar cu dispozitivul sau aplicația care au fost folosite pentru activare sa.

*Aceasta NU înseamnă că ar trebui să vă aruncați telecomanda. Este recomandat să fie păstrată undeva în siguranță ca rezervă în caz de urgență, de exemplu, dacă telefonul se pierde sau AAPS nu funcționează corect.*

**Pompa nu va opri administrarea insulinei atunci când nu este conectată la AAPS** Ratele bazale implicite sunt programate în pompă așa cum sunt definite în profilul activ în prezent. Atâta timp cât AAPS este operațional, va trimite comenzi pentru rate bazale temporare care rulează pentru un maximum de 120 de minute. Dacă dintr-un motiv sau altul pompa nu primește nicio comandă nouă (spre exemplu deoarece comunicarea a fost pierdută din distanței dintre pompă și telefonul), pompa va reveni la rata bazală implicită programată în pompă odată ce rata bazală temporară se încheie.

**Profilul AAPS nu acceptă o rată bazală cu interval de 30 de minute** Dacă sunteți nou în AAPS și vă configurați profilul de rate bazale pentru prima dată, rețineți că ratele bazale care încep la jumătate de oră nu sunt acceptate, iar profilul dumneavoastră de rate bazale trebuie ajustat astfel încât să înceapă la oră fixă. De exemplu, dacă aveți o rată bazală de 1,1 unități care începe la ora 09:30 și are o durată de 2 ore, cu terminare la ora 11:30, aceasta nu va funcționa. Va trebui să schimbați această rată bazală de 1,1 unități într-un interval de timp ca 9:00-11:00 sau 10:00-12:00. Chiar dacă pompa Medtrum în sine acceptă intervale de 30 de minute în profilul bazal, AAPS nu le poate lua în considerare în prezent în algoritmii săi.

**Ratele bazale de 0U/h din profil NU sunt acceptate în AAPS** Deși pompa Medtrum acceptă o rată bazală zero, AAPS folosește multipli ai ratei bazale din profil pentru a determina tratamentul automat și, prin urmare, nu poate funcționa cu o rată bazală zero. Rata bazală minimă din profil este 0,05 U/h.

O rată bazală temporară zero poate fi obținută prin funcția „Deconectați pompa” sau printr-o combinație de Dezactivare buclă/Rată bazală temporară sau Suspendare buclă/Rată bazală temporară.

## Instalare

```{caution}
Când activați un plasture cu **AAPS**, **TREBUIE** să opriți orice alt dispozitiv care poate comunica cu baza pompei Medtrum, de exemplu un PDM activ sau aplicația Medtrum.
```

### Pasul 1: Selectați pompa Medtrum

#### Opțiunea 1: Instalări noi

Dacă instalați **AAPS** pentru prima dată, **Asistentul de configurare** vă ghidează prin configurare. Selectați **Medtrum** când ajungeți la pasul **Pompă**.

Dacă aveți dubii, puteți selecta și **Pompă virtuală** și puteți selecta **Medtrum** mai târziu, după configurarea **AAPS** (vedeți opțiunea 2).

![Pasul Pompă din Asistentul de configurare](../images/setup-wizard/Wizard-Pump.png)

#### Opțiunea 2: ecranul Configurație

Pe o instalare existentă puteți selecta pompa **Medtrum** în [Configurație > Pompă](#Config-Builder-pump):

Deschideți **meniul** din stânga sus (☰), atingeți **Configurație** > **Pompă** și selectați cardul **Medtrum**. O singură pompă poate fi activă la un moment dat.

![Configurație > Pompă, cu modulul Medtrum](../images/v4/Configuration/configuration_pump_list_4.png)

După selectare, cardul **Medtrum** afișează două butoane, **Setări** și **Deschideți modulul**:

![Modulul Medtrum selectat în Configurație > Pompă](../images/v4/Pumps/medtrum_enabled.png)

**Deschideți modulul** (sau **Gestionați → Pompă**) deschide ecranul pompei Medtrum. Îl folosiți pentru a schimba plasturele și pentru a vedea starea pompei. Înainte ca un plasture să fie activat, arată astfel:

![Ecranul pompei Medtrum înainte de asociere](../images/v4/Pumps/medtrum_pump_screen.png)

(medtrum-step-2)=
### Pasul 2: Modificați setările Medtrum

Atingeți **Setări** pe cardul **Medtrum** din **Configurație** > **Pompă**. Puteți atinge și pictograma roată dințată din colțul din dreapta sus al ecranului pompei Medtrum. Aceasta deschide **Setări pompă Medtrum**:

![Setările driverului Medtrum](../images/v4/Pumps/medtrum_settings.png)

```{note}
Nu mai există o setare **Număr de serie**. **AAPS** găsește baza pompei printr-o scanare Bluetooth prima dată când activați un plasture (vedeți [Pasul 3](#medtrum-activate-patch)) și îi reține numărul de serie. Pentru a folosi o altă bază a pompei, vedeți [Dezasociați](#medtrum-unpair).
```

#### Setări alarmă

***Implicit: semnal sonor.***

Această setare schimbă modul în care pompa vă alertează în caz de avertizare sau eroare.

- **Semnal sonor**: plasturele emite semnale sonore la alarme și avertizări.
- **Silențios**: plasturele nu vă alertează la alarme și avertizări.

Notă: În modul silențios, **AAPS** tot sună alarma, în funcție de setările de volum ale telefonului dumneavoastră. Dacă nu răspundeți la alarmă, plasturele emite în cele din urmă un semnal sonor.

#### Notificare la avertizarea pompei

***Implicit: Activat.***

Această setare schimbă modul în care **AAPS** afișează notificările pentru avertizările necritice ale pompei. Când este activată, se afișează o notificare pe telefon atunci când apare o avertizare a pompei, inclusiv:
- Baterie slabă
- Rezervor aproape gol (20 de unități)
- Plasturele expiră în curând

Recomandăm să o lăsați activată când alarmele pompei sunt setate pe **Silențios**. În ambele cazuri, aceste avertizări sunt afișate și pe ecranul pompei Medtrum, la [Alarme active](#medtrum-active-alarms).

(medtrum-patch-expiration)=
#### Expirare plasture

***Implicit: Activat.***

Această setare schimbă comportamentul plasturelui. Când este activată, plasturele expiră după 3 zile și dă un avertisment sonor dacă aveți sunetul activat. După 3 zile și 8 ore, plasturele nu mai funcționează.

Dacă această setare este dezactivată, plasturele nu vă avertizează înainte de oprire. Cu firmware-ul recent al bazei pompei, un plasture funcționează cel mult 5 zile.

#### Atenționare expirare pompă [ore]

***Implicit: 72 de ore.***

Această setare schimbă momentul avertizării de expirare. Când [Expirare plasture](#medtrum-patch-expiration) este activată, **AAPS** afișează o notificare după acest număr de ore de la activare.

#### Insulină maximă pe oră [unități]

***Implicit: 25U.***

Această setare modifică cantitatea maximă de insulină care poate fi administrată într-o oră. Dacă această limită este depășită, plasturele se suspendă și dă o alarmă. Puteți reseta alarma cu butonul **Resetare alarme** de pe ecranul pompei, vedeți [Resetați alarmele](#nano-reset-alarms).

Stabiliți aceasta la o valoare rezonabilă pentru necesarul dumneavoastră de insulină.

#### Insulină maximă zilnică [unități]

***Implicit: 80U.***

Această setare schimbă cantitatea maximă de insulină care poate fi administrată într-o zi. Dacă această limită este depășită, plasturele se suspendă și dă o alarmă. Puteți reseta alarma cu butonul **Resetare alarme** de pe ecranul pompei, vedeți [Resetați alarmele](#nano-reset-alarms).

Stabiliți aceasta la o valoare rezonabilă pentru necesarul dumneavoastră de insulină.

Ambele valori maxime sunt în unități de insulină (U), și când folosiți o insulină concentrată, cum este U200. **AAPS** le convertește pentru pompă. Cea mai mare valoare pe care o puteți seta depinde de pompă și de concentrație: cu insulină U100, un plasture Nano 200U acceptă până la 40 U pe oră și 180 U pe zi.

Dacă folosiți insulină U200 și ați setat aceste valori în **AAPS** 4.0.1 sau mai vechi: pompa se oprea la dublul valorii pe care ați setat-o. Acum se oprește la valoarea pe care o vedeți. Verificați dacă ambele valori se potrivesc în continuare nevoilor dumneavoastră.

#### Scanare la eroare de conexiune

***Implicit: oprit.***

Se găsește în **Setări avansate**.

Activați aceasta doar dacă aveți probleme de conexiune. Când este activată, driverul caută din nou pompa înainte de a încerca să se reconecteze la ea. Asigurați-vă că permisiunea Localizare pentru **AAPS** este setată pe „Permite tot timpul” (Allow all the time).

### Pasul 2b: Setările de alertă AAPS

Aceste setări nu fac parte din driverul Medtrum. Deschideți-le din pictograma **Setări** (roată dințată) din colțul din dreapta sus al ecranului principal. Vedeți [Setări](../SettingUpAaps/Preferences.md) pentru mai multe informații.

#### BT Watchdog

Deschideți **Setări** > **Pompă**:

![Setări > Pompă](../images/preferences/settings_pump.png)

**BT Watchdog** oprește Bluetooth-ul telefonului timp de o secundă dacă **AAPS** nu se poate conecta la pompă. Aceasta poate ajuta pe unele telefoane la care Bluetooth-ul se blochează.

Activați această setare dacă aveți frecvent probleme de conexiune cu pompa.

#### Alerte locale

Deschideți **Setări** > **Alerte locale**:

![Setări > Alerte locale](../images/preferences/settings_local_alerts.png)

##### Alertă dacă pompa nu este accesibilă

***Implicit: Activat.***

Această setare este forțată pe activat când driverul Medtrum este activat. Vă alertează când pompa nu este accesibilă. Aceasta se poate întâmpla când pompa este în afara razei de acțiune sau când nu răspunde din cauza unui plasture sau a unei baze de pompă defecte, de exemplu când pătrunde apă între baza pompei și plasture.

Din motive de siguranță, această setare nu poate fi dezactivată.

##### Prag pompă indisponibilă

***Implicit: 30 de minute.***

Această setare schimbă cât timp așteaptă **AAPS** înainte de a vă alerta că pompa nu este accesibilă.

Puteți schimba această setare când folosiți pompa Medtrum, dar recomandăm să o păstrați la 30 de minute, din motive de siguranță.

(medtrum-activate-patch)=
### Pasul 3: Activați plasturele

**Înainte să continuați:**
- Pregătiți baza pompei Medtrum și un plasture nou cu rezervor.
- Opriți celelalte dispozitive care pot comunica cu pompa Medtrum (PDM și aplicația Medtrum).
- În mod ideal, asigurați-vă că **AAPS** este configurat și că un [profil este activat](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). Dacă niciun profil nu este activ, activarea începe cu un pas **Profil necesar**, în care alegeți profilul de activat.

#### Începeți activarea

Deschideți [ecranul pompei Medtrum](#nano-overview) (**Gestionați → Pompă**) și atingeți **Schimbați plasturele**. Dacă ați configurat [protecția setărilor](#Preferences-protection), trebuie să introduceți mai întâi parola sau codul PIN.

Dacă un plasture este deja activ, vi se cere să îl dezactivați mai întâi, vedeți [Dezactivați plasturele](#nano-deactivate-patch).

Activarea este un asistent pas cu pas. Urmați instrucțiunile pentru a umple și a activa un nou plasture. Apăsați **Anulați** la orice pas pentru a opri.

```{important}
Așezați plasturele pe corp și introduceți canula doar când asistentul vă spune să o faceți (după ce amorsarea este finalizată).
```

Primii pași pe care îi vedeți depind de configurația dumneavoastră:

1. **Profil necesar**: doar dacă niciun profil nu este activ. Selectați profilul de aplicat, apoi continuați.
2. **Găsiți pompa**: doar prima dată sau după ce ați folosit [Dezasociați](#medtrum-unpair). Conectați baza pompei la un plasture nou pentru a o porni. **AAPS** caută bazele de pompă Medtrum din apropiere (numele lor începe cu `MT`). Apăsați-o pe a dumneavoastră în listă. **AAPS** salvează numărul ei de serie, apoi trece direct la umplerea plasturelui.

   ![Pasul Găsiți pompa, cu scanarea unei baze de pompă Medtrum](../images/medtrum/activation/FindPump.png)

3. **Activați plasturele**: doar când **AAPS** cunoaște deja baza pompei dumneavoastră. Ecranul afișează „Nu există plasture activ. Apăsați **Următor** pentru a începe procesul de activare.” Asigurați-vă că baza pompei **nu** este încă conectată la plasture, apoi atingeți **Următor**.

![Pornire activare](../images/medtrum/activation/StartActivation.png)

#### Conectați și umpleți plasturele

![Umpleți plasturele](../images/medtrum/activation/FillPatch.png)

Conectați baza pompei la plasture, eliminați aerul rămas și umpleți plasturele cu insulină. Pentru activare sunt necesare cel puțin 70 de unități. Ecranul afișează nivelul din rezervor. Nu atașați încă plasturele pe corp.

Când plasturele este detectat și umplut, apare butonul **Următor**. Atingeți-l.

#### Selectați insulina

Acest pas apare doar dacă aveți configurată mai mult de o insulină în **AAPS**. Selectați insulina cu care umpleți pompa, apoi atingeți **Următor**. Dacă ați ales altă insulină decât cea în uz, **AAPS** trece la ea acum, înainte de amorsare. Dacă **AAPS** nu poate face schimbarea, asistentul rămâne la acest pas și un mesaj vă spune de ce.

#### Amorsați plasturele

![Jumătate de apăsare](../images/medtrum/activation/HalfPress.png)

**Nu** scoateți siguranța de blocare. Apăsați pe jumătate butonul acului de pe plasture, apoi atingeți **Următor** pentru a începe amorsarea.

![Progresul amorsării](../images/medtrum/activation/PrimeProgress.png)

Așteptați finalizarea amorsării.

![Amorsare finalizată](../images/medtrum/activation/PrimeComplete.png)

Când amorsarea este finalizată, atingeți **Următor** pentru a continua.

#### Rotație loc

Acest pas apare doar dacă gestionați locurile de infuzare ale pompei cu [Rotație loc](#Aapsscreens-site-rotation) (setarea **Gestionați rotația locului de infuzare al pompei**). Alegeți unde așezați plasturele pe corp sau omiteți acest pas.

#### Atașați plasturele

![Atașați plasturele](../images/medtrum/activation/AttachPatch.png)

Curățați pielea și îndepărtați autocolantele. Scoateți siguranța de blocare, atașați plasturele pe corp și apăsați butonul acului pentru a introduce canula.

Atingeți **Următor** pentru a activa plasturele.

#### Activați plasturele

![Activați plasturele](../images/medtrum/activation/ActivatePatch.png)

**AAPS** activează pompa și setează rata bazală inițială. Vă rugăm să așteptați. Când activarea este finalizată, apare următorul ecran:

![Activare completă](../images/medtrum/activation/ActivationComplete.png)

```{admonition} Older screenshot
:class: note
Cu excepția pasului **Găsiți pompa**, capturile de ecran ale activării de mai sus provin dintr-o versiune mai veche de **AAPS** și pot arăta diferit în **AAPS** 4.
```

Arată câte unități au rămas în plasture. Atingeți **OK** pentru a reveni la ecranul pompei.

Dacă pompa a oprit singură administrarea de insulină în timpul activării, acest ecran arată acest lucru cu roșu, împreună cu motivul, de exemplu *suspendare la maximul zilnic*. Pompa este activă. Căutați cauza, de exemplu o setare de insulină maximă prea mică, apoi atingeți **Resetare alarme** pe ecranul pompei, vedeți [Resetați alarmele](#nano-reset-alarms).

```{tip}
După o activare nouă, [exportați setările](../Maintenance/ExportImportSettings.md). Astfel puteți recupera această sesiune de plasture mai târziu, de exemplu pe un telefon nou.
```

(nano-deactivate-patch)=

### Dezactivați plasturele

Pentru a dezactiva plasturele activ, deschideți [ecranul pompei Medtrum](#nano-overview) (**Gestionați → Pompă**) și atingeți **Schimbați plasturele**.

![Dezactivați plasturele](../images/medtrum/activation/DeactivatePatch.png)

Vi se cere să confirmați că doriți să dezactivați plasturele curent. **Aceasta nu poate fi anulată.** Apăsați **Următor** pentru a dezactiva sau **Anulați** pentru a reveni la ecranul pompei.

![Progresul dezactivării](../images/medtrum/activation/DeactivateProgress.png)

Dacă **AAPS** nu poate dezactiva plasturele (de exemplu pentru că baza pompei a fost deja scoasă din plasture), apăsați **Eliminați** pentru a uita sesiunea curentă a plasturelui. Apoi puteți activa un plasture nou.

![Dezactivare finalizată](../images/medtrum/activation/DeactivateComplete.png)

Când dezactivarea este finalizată, retrageți acul și scoateți plasturele de pe corp. Scoateți baza pompei și aruncați plasturele folosit. Atingeți **OK** pentru a reveni la ecranul pompei sau **Următor** pentru a începe activarea unui plasture nou.

(nano-resume-interrupted-activation)=

### Reluați activarea întreruptă

Dacă activarea unui plasture este întreruptă, de exemplu pentru că bateria telefonului s-a descărcat, o puteți relua. Deschideți [ecranul pompei Medtrum](#nano-overview) (**Gestionați → Pompă**) și atingeți **Schimbați plasturele**.

![Reluați activarea întreruptă](../images/medtrum/activation/ActivationInProgress.png)

Atingeți **Următor** pentru a relua activarea. Apăsați **Eliminați** pentru a reseta starea activării, astfel încât să puteți activa un plasture nou.

![Se citește starea activării](../images/medtrum/activation/ReadingActivationStatus.png)

```{admonition} Older screenshot
:class: note
Capturile de ecran de la **Dezactivați plasturele** și **Reluați activarea întreruptă** provin dintr-o versiune mai veche de **AAPS** și pot arăta diferit în **AAPS** 4.
```

Driverul citește starea activării de la pompă. Dacă aceasta reușește, asistentul continuă de la pasul la care s-a oprit.

(nano-overview)=

## Ecranul pompei

Ecranul pompei Medtrum (**Gestionați → Pompă**) afișează starea curentă a plasturelui Medtrum. Are și butoane pentru schimbarea plasturelui, resetarea alarmelor și actualizarea stării. Un banner în partea de sus afișează stările importante, de exemplu **Plasture neactivat** sau **Pompa este suspendată**.

![Ecranul pompei Medtrum cu un plasture activ](../images/v4/Pumps/medtrum_pump_screen_active.png)

Ecranul poate afișa aceste rânduri. Unele rânduri apar doar când au o valoare.

- **Ultima conexiune**: cu cât timp în urmă s-a conectat ultima dată **AAPS** la pompă.
- **Ultimul bolus**: ultimul bolus care a fost administrat.
- **Baterie**: tensiunea actuală a bateriei plasturelui.
- **Rezervor**: nivelul actual din rezervor.
- **Număr de serie**: numărul de serie al bazei pompei dumneavoastră.
- **Stare pompă**: starea curentă a pompei. De exemplu **Activ** (plasturele este activat și funcționează normal) sau **Oprit** (plasturele nu este activat).
- **Rată bazală normală**: rata bazală din profilul dumneavoastră care rulează acum.
- **Bazală temporară**: rata bazală temporară, dacă una rulează.
- **Bolus activ**: bolusul care este administrat chiar acum.
- **Alarme active**: vedeți [mai jos](#medtrum-active-alarms).
- **Tip pompă**: modelul bazei pompei dumneavoastră.
- **Versiune FW**: versiunea firmware a bazei pompei.
- **Plasture nr.**: numărul de ordine al plasturelui activat. Crește cu unu de fiecare dată când activați un plasture nou.
- **Activare**: data și ora la care a fost activat plasturele și cât timp în urmă a fost.
- **Plasturele expiră**: data și ora la care expiră plasturele. Afișează **Nu este activat** dacă [Expirare plasture](#medtrum-patch-expiration) este dezactivată.

(medtrum-active-alarms)=
### Alarme active

Acest rând afișează alarmele active chiar acum, de exemplu rezervor aproape gol sau plasture care expiră.

### Actualizați

Acest buton actualizează starea plasturelui. Este disponibil doar când un plasture este activ și **AAPS** nu este conectat la pompă în acel moment.

### Schimbați plasturele

Acest buton pornește asistentul pentru schimbarea plasturelui. Vedeți [Activați plasturele](#medtrum-activate-patch) pentru mai multe informații.

(medtrum-unpair)=
### Dezasociați

Acest buton apare doar când **AAPS** cunoaște o bază de pompă. Șterge numărul de serie memorat al bazei pompei și deconectează. Data viitoare când activați un plasture, **AAPS** caută din nou o bază de pompă (pasul **Găsiți pompa**). Folosiți aceasta dacă treceți la o altă bază de pompă. Faceți aceasta doar când niciun plasture nu este activ.

(nano-reset-alarms)=

### Resetați alarmele

Butonul **Resetare alarme** apare pe ecranul pompei doar când plasturele s-a suspendat singur, de exemplu după o alarmă de insulină zilnică maximă. Atingeți-l pentru a reseta alarmele și a relua administrarea insulinei.

![Resetați alarmele](../images/medtrum/ResetAlarms.png)

```{admonition} Older screenshot
:class: note
Captura de ecran de mai sus provine dintr-o versiune mai veche a **AAPS**. În **AAPS** 4, ecranul pompei arată diferit, dar butonul **Resetare alarme** funcționează la fel.
```

## Schimbarea telefonului, setări export/import

Când treceți la un telefon nou, procedați astfel:
* [Exportați setările](../Maintenance/ExportImportSettings.md) pe telefonul vechi.
* Transferați fișierul de setări de pe telefonul vechi pe telefonul nou și importați-l în **AAPS**. Bifați **Înlocuiți și setările pompei** pe ecranul de import, altfel sesiunea plasturelui nu este transferată pe telefonul nou.

Fișierul de setări importat trebuie să provină din sesiunea de plasture pe care o folosiți acum, altfel plasturele nu se va conecta (vedeți [Pompe fără tub](#ExportImportSettings-tubeless-pumps)).

După importul setărilor, driverul sincronizează istoricul cu pompa. Aceasta poate dura un timp, în funcție de vechimea fișierului de setări. Progresul („Se sincronizează înregistrările, ... rămase”) este afișat pe ecranul principal:

![Progresul sincronizării](../images/medtrum/SyncProgress.png)

(medtrum-nano-troubleshooting)=

## Depanare

### Probleme de conexiune

Dacă aveți expirări ale conexiunii sau alte probleme de conexiune:
- În setările aplicației Android pentru **AAPS**, setați permisiunea Localizare pe „Permite tot timpul” (Allow all the time).
- Încercați să activați **Scanare la eroare de conexiune** (setări Medtrum > **Setări avansate**) și **BT Watchdog** (**Setări** > **Pompă**), vedeți [Pasul 2](#medtrum-step-2).

### Probleme Bluetooth
Pentru probleme cunoscute cu conexiunile Bluetooth, întreruperile pompei, activarea și problemele de conexiune [Depanarea Bluetooth](../GettingHelp/BluetoothTroubleshooting.md)

### Activare întreruptă

Dacă activarea este întreruptă, de exemplu din cauza unei baterii descărcate a telefonului sau a unei blocări a telefonului, o puteți relua. Atingeți **Schimbați plasturele** pe ecranul pompei și urmați pașii din [Reluați activarea întreruptă](#nano-resume-interrupted-activation).

### Prevenirea defecțiunilor plasturelui

Plasturele poate produce o varietate de erori. Pentru a preveni erorile frecvente:
- Asigurați-vă că baza pompei este așezată corespunzător în plasture și că nu sunt vizibile goluri.
- La umplerea plasturelui nu aplicați o forță excesivă pistonului. Nu încercați să umpleți plasturele peste limita maximă care se aplică modelului dumneavoastră.

## Unde să obțineți ajutor

Toată munca de dezvoltare pentru driverul Medtrum este realizată de comunitate pe bază **voluntară**; vă cerem să vă amintiți acest lucru și să utilizați următoarele recomandări înainte de a solicita asistență:

-  **Nivelul 0:** Citiți secțiunea relevantă a acestei documentații pentru a vă asigura că înțelegeți cum ar trebui să meargă funcționalitatea cu care aveți dificultăți.
-  **Nivelul 1:** Dacă încă întâmpinați probleme pe care nu le puteți rezolva folosind acest document, apoi vă rugăm să mergeți la canalul *#Medtrum* pe **Discord** folosind [această legătură de invitație](https://discord.gg/4fQUWHZ4Mw).
-  **Nivelul 2:** Căutați problemele existente pentru a vedea dacă problema dumneavoastră a fost deja raportată la [Issues](https://github.com/nightscout/AAPS/issues). Dacă există, vă rugăm să confirmați/comentați/adăugați informații despre problema dumneavoastră. Dacă nu, vă rugăm să creați o nouă problemă [](https://github.com/nightscout/AndroidAPS/issues) și să atașați [fișierele de jurnal](../GettingHelp/AccessingLogFiles.md).
-  **Fiți răbdători - majoritatea membrilor comunității noastre sunt voluntari bine-voitori, și rezolvarea problemelor necesită adesea timp și răbdare atât din partea utilizatorilor cât și din partea dezvoltatorilor.**