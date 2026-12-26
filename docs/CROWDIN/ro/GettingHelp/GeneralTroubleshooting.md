(generaltroubleshooting)=

# Depanare

**Începeți de aici când ceva nu funcționează.** Informațiile de depanare se găsesc pe multe pagini din documentație. Această pagină le adună: este o colecție unică de linkuri, sortate pe subiecte, care vă ajută să rezolvați cele mai frecvente probleme.

Dacă nu găsiți răspunsul mai jos, verificați și:

* [FAQ](../UsefulLinks/FAQ.md) pentru răspunsuri la întrebările frecvente și
* [Ghidul de ajustare a profilului](ProfileTuning.md) dacă bucla dumneavoastră rulează, dar controlul glicemiei trebuie îmbunătățit.

```{admonition} Still stuck?
:class: tip
Dacă niciunul dintre linkuri nu vă rezolvă problema, consultați [Unde pot primi ajutor](WhereCanIGetHelp.md) pentru a cere ajutorul comunității (Facebook, Discord) sau trimiteți [fișierele de jurnal](AccessingLogFiles.md) dezvoltatorilor.
```

---

(generaltroubleshooting-aaps-app)=

## Aplicația AAPS

### Construire și actualizare

* Dacă construirea eșuează, consultați [Dacă construirea eșuează](#building-aaps-troubleshooting): acolo este listată secțiunea de depanare pentru fiecare metodă de construire:
  * [AAPS Builder](#aaps-builder-troubleshooting)
  * [Construirea în browser](#aaps-ci-troubleshooting)
  * [Android Studio](TroubleshootingAndroidStudio.md)
* Keystore pierdut sau keystore nou: [Reinstalarea AAPS](#reinstall-aaps)
* Actualizarea **AAPS**: [cu AAPS Builder](#aaps-builder-updates), [cu o construire în browser (fork)](#update-browser-build-troubleshooting), [cu Android Studio](#update-computer-build-troubleshooting)

### Instalare

* [Avertismentul Google Play Protect](#transferring-installing-play-protect-warning): aplicația este raportată ca nesigură.
* Instalare **blocată** cu un mesaj despre un dezvoltator neverificat: consultați [Verificarea dezvoltatorilor Android](#android-developer-verification) pentru metodele gratuite de instalare.

### Setări

* [Profil: „Rata bazală nu este compatibilă cu pompa curentă”](#your-aaps-profile-basal-not-compatible)
* [Pompă: „Datele vin de la o pompă diferită”](#config-builder-wrong-pump-data)
* [Client Nightscout](TroubleshootingNsClient.md)
* **„Setările AAPS nu pot fi citite”** la pornire: setările sunt criptate cu o cheie pe care Android o păstrează pentru **AAPS**, iar această cheie nu le mai poate deschide, de exemplu după ce depozitul de chei al telefonului a fost resetat. Cât timp este afișat acest ecran, **AAPS** nu rulează și nu controlează pompa. Apăsați **Reîncercați**: aceasta închide și repornește **AAPS**. Dacă nu ajută, reporniți telefonul. Folosiți **Începeți de la zero** numai când nimic altceva nu ajută: fișierul de setări care nu poate fi citit este pus deoparte (este redenumit și păstrat), iar **AAPS** pornește cu setări goale. Apoi importați ultimul [export al setărilor](../Maintenance/ExportImportSettings.md).

### Utilizare

* [Valori greșite ale carbohidraților (absorbție lentă a carbohidraților)](#CobCalculation-detection-of-wrong-cob-values)
* [Automatizări](#automations-troubleshooting)
* [Buclă închisă complet](#full-closed-loop-troubleshooting)

---

(generaltroubleshooting-bluetooth-related-issues)=


## Probleme legate de Bluetooth

Pentru probleme cunoscute cu conexiunile Bluetooth, întreruperile pompei, activarea și problemele de conexiune [Depanarea Bluetooth](../GettingHelp/BluetoothTroubleshooting.md)

---

(generaltroubleshooting-android-related-issues)=

## Probleme legate de Android

### Optimizarea bateriei

**AAPS** vă poate ajuta să găsiți setările potrivite pentru telefonul dumneavoastră: deschideți **meniul** (☰) > **Despre** și apăsați **Nu-mi opriți aplicația?**. Se deschid instrucțiunile pentru marca telefonului dumneavoastră de pe [Don't kill my app](https://dontkillmyapp.com/). [Asistentul de configurare](#setup-wizard-bluetooth-battery-optimisation) vă cere, de asemenea, să dezactivați optimizarea bateriei pentru **AAPS** și pentru Bluetooth.

Android are setări de economisire a bateriei care sunt activate în mod implicit. Aceste setări suspendă sau opresc automat aplicațiile care nu sunt necesare pentru funcționarea sistemului, pentru a reduce energia consumată de aplicațiile care nu trebuie să ruleze mereu.

Când aceasta este activată, va cauza foarte probabil probleme pentru **AAPS** și pentru alte aplicații de care depinde, cum ar fi **xDrip**.

Este important să vă asigurați că ați dezactivat optimizarea bateriei, astfel încât **AAPS** și celelalte aplicații de care depinde să rămână active tot timpul.

În funcție de modelul și marca telefonului dumneavoastră, este posibil să existe mai multe locuri și setări în care această opțiune trebuie dezactivată.

***NOTĂ:** Urmați pașii de mai jos pentru a dezactiva optimizarea bateriei pentru serviciul Bluetooth, dacă telefonul dumneavoastră are această opțiune. Aceiași pași pot fi folosiți pentru **AAPS** și pentru alte aplicații, dar capturile de ecran arată doar cum se face acest lucru pentru serviciul Bluetooth.*

#### Telefoane Pixel (Android standard)

* Mergeți la setările Android, selectați „Aplicații”.

  ![Setări Android¦Aplicații](../images/troubleshooting/pixel/01_androidsettings.png)

* Selectați „Afișați toate aplicațiile”

  ![Afișați toate aplicațiile](../images/troubleshooting/pixel/02_apps.png)

* În meniul din dreapta, selectați „Afișați aplicațiile de sistem”.

  ![Afișați aplicațiile de sistem](../images/troubleshooting/pixel/03_allapps.png)

* Acum căutați și selectați aplicația „Bluetooth”.

  ![Aplicația Bluetooth](../images/troubleshooting/pixel/03_bluetooth.png)

* Apăsați „Utilizarea bateriei de către aplicație” și selectați „Nerestricționat” (numit „Neoptimizat” în unele versiuni mai vechi de Android).

  ![Optimizarea bateriei pentru Bluetooth](../images/troubleshooting/pixel/04_btunrestricted.png)


#### Telefoane Samsung

* Mergeți la setările Android, selectați „Aplicații”

* La pictograma care presupus schimbă algoritmul de sortare (1), selectați „Afișați aplicațiile de sistem” (2).

  ![Filtru de aplicații](../images/troubleshooting/samsung/Samsung01_Apps.png)

  ![Afișați aplicațiile de sistem](../images/troubleshooting/samsung/Samsung02_ShowSystemApps.png)

* Acum căutați aplicația Bluetooth și selectați-o pentru a-i vedea setările.

  ![Aplicația Bluetooth](../images/troubleshooting/samsung/Samsung03_BtApp.png)

* Selectați „Baterie”.

  ![Baterie](../images/troubleshooting/samsung/Samsung04_Battery.png)

* Setați-o pe „Nerestricționat” (numit „Neoptimizat” în unele versiuni mai vechi de Android).

  ![Nerestricționat](../images/troubleshooting/samsung/Samsung05_NotOptimized.png)

#### Telefoane Huawei

Consultați acest ghid pentru [optimizarea Bluetooth și a bateriei pe Huawei](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-cgm)=

## Senzor de monitorizarea continuă a glicemiei (CGM)

Linkuri utile despre problemele cunoscute și pașii de rezolvare pentru CGM.

* [General](#general-cgm-troubleshooting)
* [Dexcom G6](#DexcomG6-troubleshooting-g6)
* [Libre 2 cu Minimal Looper](#minimallooper-troubleshooting)
* [Libre 3](#libre3-experiences-and-troubleshooting)
* [xDrip - fără date CGM](#xdrip-identify-receiver)
* [xDrip - depanare Dexcom](#xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)

---

(generaltroubleshooting-pumps)=

## Pompe

Linkuri utile despre problemele cunoscute și pașii de rezolvare pentru pompe

* [Accu-Chek Combo](#combov2-tips-for-basic-usage)
* [Accu-Chek Insight](#Accu-Chek-Insight-Pump-insight-specific-errors)
* [CareLevo](#carelevo-alarms-and-notifications)
* [DanaRS](#DanaRS-Insulin-Pump-dana-rs-specific-errors)
* [Diaconn G8](#diaconn-g8-bluetooth-troubleshooting)
* [EOPatch2](#eopatch2-alarms-and-warnings)
* [Medtronic + RileyLink](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)
* [Medtrum Nano](#medtrum-nano-troubleshooting)
* [Omnipod DASH](#omnipod-dash-troubleshooting)
* [Omnipod Eros](#OmnipodEros-troubleshooting)

---

(generaltroubleshooting-phones)=

## Telefoane

Linkuri utile despre problemele cunoscute și pașii de rezolvare pentru telefoane

* [Lista configurațiilor testate de telefoane și dispozitive](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true)
* [Jelly](../CompatiblePhones/Jelly.md)
* [Optimizarea Bluetooth și a bateriei pe Huawei](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-remote-control)=

## Control de la distanță

* [AAPSClient și controlul de la distanță (asociere, comenzi care nu sunt primite)](#client-master-control-troubleshooting)
* [Probleme cu „Cod de acces Nightscout”](#remotecontrol-nightscout-access-token)
* [Comenzi SMS](#SMSCommands-troubleshooting)
* [Android Auto](#android-auto-troubleshooting)

---

(generaltroubleshooting-smartwatches)=

## Ceasuri inteligente

Linkuri utile despre problemele cunoscute și pașii de rezolvare pentru smartwatch-uri

* [Depanarea aplicației Wear](#Watchfaces-troubleshooting-the-wear-app)
* [Ceasul și telefonul nu comunică](#wear-os-watch-phone-communication)
* [Wear OS 5](#wear-os-5-troubleshooting)
* [Construirea aplicației Wear](#building-aaps-wear-os-troubleshooting)
