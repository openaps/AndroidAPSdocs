# Setări xDrip

Dacă nu l-ați configurat deja, descărcați și instalați cea mai recentă versiune xDrip de pe [pagina de versiuni xDrip](https://github.com/NightscoutFoundation/xDrip/releases).

Dezactivați optimizarea bateriei și permiteți activitatea în fundal pentru aplicația xDrip.

## Setări de bază pentru toate sistemele CGM & FGM

### Dezactivați încărcarea datelor în Nightscout

Nu permiteți niciunei alte aplicații să încarce date (glicemie și tratamente) în Nightscout.

→ Meniu hamburger (1) → Settings (2) → Cloud Upload (3) → Nightscout Sync (REST-API) (4) → Comutați pe **OFF** `Enabled` (5)

![Setări de bază xDrip 1](../images/xDrip_Basic1.png)

#### Dezactivați calibrarea automată și tratamentele

Asigurați-vă că `Automatic Calibration` (7) este dezactivată. Dacă caseta `Automatic Calibration` este bifată, activați o dată `Download treatments` (6), apoi debifați `Automatic Calibration` și dezactivați din nou `Download treatments`.

![Setări de bază xDrip 2](../images/xDrip_Basic2.png)

Apăsați `Extra Options`(8)

    {admonition} Avertisment de siguranță
    :class: warning
    Trebuie să dezactivați „Upload treatments” (încărcarea tratamentelor) din xDrip, altfel tratamentele pot fi dublate în Nightscout și în AAPSClient, ceea ce duce acolo la valori false pentru COB și IOB.

Dezactivați `Upload treatments`(9) și asigurați-vă că **NU** veți folosi `Back-fill data` (11).

Opțiunea `Alert on failures` ar trebui, de asemenea, dezactivată (10). Altfel veți primi o alarmă la fiecare 5 minute în caz de probleme cu rețeaua Wi-Fi/mobilă sau dacă serverul nu este disponibil.

![Setări de bază xDrip 3](../images/xDrip_Basic3.png)

### **Inter-app Settings** (transmisie)

Dacă folosiți AAPS, trebuie să activați transmisia (broadcast) în xDrip, în Inter-App settings, pentru ca datele să fie trimise către AAPS.

→ Meniu hamburger (1) → Settings (2) → Inter-app settings (3) → Broadcast locally **ON** (4)

Pentru ca valorile din AAPS să fie identice cu cele din xDrip, activați `Send the displayed glucose value` (5).

Activați Compatible Broadcast (6).

![Setări de bază xDrip 4](../images/xDrip_Basic4.png)

Dacă ați activat și `Accept treatments` în xDrip și `Enable broadcasts to xDrip` în pluginul xDrip din AAPS, xDrip va primi de la AAPS informații despre insulină, carbohidrați și rata bazală.

Dacă activați `Accept Calibrations`, xDrip va folosi calibrările din AAPS. Fiți atenți când folosiți această funcție cu senzori Dexcom: citiți mai întâi [această pagină](https://navid200.github.io/xDrip/docs/Calibrate-G6.html).

Nu uitați să dezactivați Import Sounds, pentru ca xDrip să nu scoată un sunet de fiecare dată când AAPS trimite o schimbare de bazală/profil.

![Setări de bază xDrip 5](../images/xDrip_Basic5.png)

(xdrip-identify-receiver)=

#### Identify receiver (identificarea receptorului)

- Dacă descoperiți probleme cu transmisia locală (AAPS nu primește valori ale glicemiei de la xDrip), mergeți la → Meniu Hamburger (1) Settings (2) → Inter-app settings (3) → Identify receiver (7) și introduceți `info.nightscout.androidaps` pentru versiunea AAPS (dacă folosiți versiunea PumpControl, introduceți în schimb `info.nightscout.aapspumpcontrol`!!).
- Atenție: Auto-corectarea tinde uneori să schimbe litera i în majuscula I. **Trebuie să utilizați doar litere mici** când tastați `info.nightscout.androidaps` (sau `info.nightscout.aapspumpcontrol` pentru PumpControl). Un I mare (majusculă) ar împiedica aplicația să primească valori ale glicemiei de la xDrip.
    
    ![Setări xDrip: Basic Inter-app Settings, Identify receiver (identificarea receptorului)](../images/xDrip_InterApp_NS.png)

## Utilizați AAPS pentru a calibra în xDrip

- Dacă doriți să puteți folosi AAPS pentru calibrare, în xDrip mergeți la Settings → Interapp Compatibility → Accept Calibrations și selectați ON. 
- Puteți verifica și opțiunile din Settings → Less Common Settings → Advanced Calibration Settings.

## Senzorii Dexcom

Tot ce ține de senzorul și transmițătorul Dexcom în sine (pornire, oprire, înlocuire, calibrare, depanare) este documentat și actualizat în [documentația xDrip pentru Dexcom](https://navid200.github.io/xDrip/docs/Dexcom_page.html). Urmați acele instrucțiuni pentru senzor; setările care conectează xDrip la **AAPS** (descrise mai sus pe această pagină) sunt singura parte specifică AAPS.

### Dexcom G6 și ONE

- Configurați xDrip conform [setărilor recomandate](https://navid200.github.io/xDrip/docs/G6-Recommended-Settings.html).
- Transmițătorii G6 și ONE pot fi conectați simultan la receptorul Dexcom (sau alternativ la pompa t:slim) și la o aplicație de pe telefonul dumneavoastră.
- Când folosiți xDrip ca receptor, dezinstalați mai întâi aplicația Dexcom. **Nu puteți conecta în același timp xDrip și aplicația Dexcom la transmițător!**
- Dacă aveți nevoie de Clarity și doriți să beneficiați de funcțiile xDrip, folosiți [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) cu transmisie locală către xDrip, sau folosiți xDrip ca aplicație Companion, care primește notificări de la aplicația oficială Dexcom (cu posibile întârzieri ale citirilor glicemiei).

#### Reporniri ale senzorului

- Cu transmițătoarele actuale, xDrip folosește întotdeauna [algoritmul nativ](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) al transmițătorului; nu există niciun motiv să îl dezactivați.
- [Repornirile preventive](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) funcționează numai pe transmițătoarele vechi (firmware 1.6.5.25 sau mai vechi), unde sunt necesare pentru a împiedica oprirea senzorului după 10 zile. Transmițătoarele recente (Firefly) le ignoră.
- Repornirea unui senzor cu un transmițător Firefly necesită [scoaterea transmițătorului](https://navid200.github.io/xDrip/docs/Remove-transmitter.html), iar citirile pot fi semnificativ eronate după repornire, ceea ce este periculos când folosiți bucla: citiți integral [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) și [calibrați cu atenție](https://navid200.github.io/xDrip/docs/Calibrate-after-G6Restart.html).

(xdrip-connect-g6-transmitter-for-the-first-time)=

#### Pornirea, oprirea și înlocuirea senzorilor

Urmați instrucțiunile:

- [Pornirea unui transmițător G6 sau ONE](https://navid200.github.io/xDrip/docs/Starting-G6.html)
- [Oprirea și pornirea unui senzor G6 sau ONE](https://navid200.github.io/xDrip/docs/Dexcom/StartG6Sensor.html)
- [Scoaterea transmițătorului de pe un senzor](https://navid200.github.io/xDrip/docs/Remove-transmitter.html)
- [Durata de viață a transmițătorului](https://navid200.github.io/xDrip/docs/Transmitter-lifetime.html) poate fi prelungită ([resetare completă](https://navid200.github.io/xDrip/docs/Hard-Reset.html)) numai la transmițătoarele cu baterie înlocuită sau modificate, nu la Firefly.

(xdrip-replace-transmitter)=

#### Înlocuirea unui transmițător

- Opriți receptorul Dexcom original (dacă îl folosiți) și nu îl reporniți înainte ca xDrip să afișeze citiri.
- Uitați dispozitivul în xDrip (System Status → Forget Device) ȘI în setările Bluetooth ale telefonului (afișat ca DexcomXX, unde XX sunt ultimele două cifre ale numărului de serie al transmițătorului).
- Țineți transmițătorul vechi în afara razei Bluetooth, pentru a preveni reconectarea.
- Apoi urmați [Start a G6 or ONE transmitter](https://navid200.github.io/xDrip/docs/Starting-G6.html).

### Dexcom G7, ONE+ și Stelo

- Urmați [instrucțiunile pentru G7, ONE+ și Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html) (este necesară o versiune recentă de xDrip — vedeți pagina din link).
- Vedeți și [pagina Dexcom G7, ONE+ și Stelo](../CompatibleCgms/DexcomG7.md) pentru configurările disponibile cu **AAPS**.

(xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)=

### Depanare Dexcom și xDrip

- [Depanarea conectivității G6/ONE](https://navid200.github.io/xDrip/docs/Connectivity-troubleshoot.html)
- [Depanare G7/ONE+/Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7_Troubleshooting.html)
- [Problemă la pornirea unui senzor nou](https://navid200.github.io/xDrip/docs/Dexcom/SensorFailedStart.html)
- Lista completă: vedeți **Troubleshooting** pe [pagina xDrip Dexcom](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

## Libre 1

- Configurați în xDrip puntea NFC–Bluetooth
    
    → Meniu hamburger (1) → Settings (2) → Less common settings (3) → Bluetooth Settings (4)

- În Bluetooth Settings bifați casetele exact ca în capturile de ecran de mai jos (5)
    
    - Dezactivați mecanismele watchdogs deoarece vor reseta Bluetooth din telefon și vor întrerupe conexiunea cu pompa.
    
    ![Setări xDrip Libre Bluetooth 1](../images/xDrip_Libre_BTSettings1.png)

- Puteți încerca să activați următoarele setări (7)
    
    - Folosește scanarea
    - Trust Auto-Connect
    - Utilizați scanările în fundal

- Dacă pierdeți cu ușurință conexiunea la punte sau întâmpinați dificultăți la recuperarea conexiunii, **DEZACTIVAȚI-LE** (8).
    
    ![Setări xDrip Libre Bluetooth 2](../images/xDrip_Libre_BTSettings2.png)

- Lăsați toate celelalte opțiuni dezactivate, cu excepția cazului în care știți de ce doriți să le activați.
    
    ![Setări xDrip Libre Bluetooth 3](../images/xDrip_Libre_BTSettings3.png)

### Nivelul bateriei cititorului inteligent Libre

- Nivelul bateriei punților precum MiaoMiao poate fi afișat în AAPS (nu și pentru Blucon).
- Detalii pot fi găsite pe pagina [capturi de ecran](#screens-sensor-level-battery).

### Conectați transmițătorul Libre & porniți senzorul

- Dacă senzorul dumneavoastră solicită acest lucru (Libre 2 EU și Libre 1 US) instalați cel mai recent algoritm în afara procesului.

- Senzorul dumneavoastră trebuie să fie deja pornit cu aplicația producătorului sau cu cititorul (xDrip nu poate porni sau opri senzorii Libre).

- Setați sursa de date pe Libre Bluetooth.
    
    → Meniu hamburger (1) → Settings (2) → Selectați Libre Bluetooth în Hardware Data source (3)
    
    ![xDrip Start Libre Transmitter & Sensor 1](../images/xDrip_Libre_Transmitter01.png)

- Scanați Bluetooth și conectați puntea.
    
    → Meniu hamburger (1) → Scan Bluetooth (2) → Scan (3)
    
    - Dacă xDrip nu găsește puntea, asigurați-vă că nu este conectată la aplicația producătorului. Puneți-o la încărcat și resetați-o.
    
    ![xDrip Start Libre Transmitter & Sensor 2](../images/xDrip_Libre_Transmitter02.png)

- Porniți senzorul în xDrip.
    
        {admonition} Avertisment de siguranță
        :class: warning
        Nu utilizați datele senzorului înainte ca încălzirea de o oră să se termine: valorile pot fi extrem de mari și pot cauza decizii greșite în AAPS.
    
    → Hamburger Meniu (1) → Pornire senzor (2) → Pornire senzor (3) → Setează ora exactă la care l-ai pornit cu cititorul sau cu aplicația oficială. Dacă nu l-ați pornit astăzi, răspundeți "Nu astăzi" (4).

![xDrip Start Libre Transmitter & Sensor 3](../images/xDrip_Libre_Transmitter03.png)

(xdrip-libre2-patched-app)=

## Aplicație Libre 2 modificată

- Setați sursa de date la aplicația Libre modificată.
    
    → Meniu hamburger (1) → Settings (2) → Selectați Libre (patched App) în Hardware Data source (3)
    
    ![xDrip Libre Patched app 1](../images/xDrip_Libre_Patched01.png)

- Puteți adăuga `BgReading:d,xdrip libre_receiver:v` sub Less Common Settings->Extra Logging Settings->Extra tags for logging. Aceasta va înregistra mesaje de eroare suplimentare pentru a depana problema.

![Jurnalizarea xDrip LibreLink](../images/Libre2_Tags.png)