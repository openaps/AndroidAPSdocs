(bluetoothtroubleshooting-bluetooth-related-issues)=

(bluetooth-related-issues)=

# Depanarea Bluetooth

Unii utilizatori au întâmpinat eșecuri de activare a Omnipod DASH, probleme de conectivitate la Medtrum Nano și alte erori ale pompei legate de Bluetooth. Multe dintre aceste probleme pot fi atribuite uneia dintre următoarele cauze.

Unele dintre aceste probleme se aplică probabil și altor pompe de insulină cu Bluetooth; Medtrum Nano are probleme cunoscute cu permisiunea „Dispozitive din apropiere”, la fel ca Omnipod DASH.

---

(bluetoothtroubleshooting-cannot-start-omnipod-with-android-16)=

## Omnipod nu poate fi pornit cu Android 16
- Android 16 are nevoie de cel puțin versiunea 3.3.2.1 a **AAPS** pentru ca Omnipod DASH să funcționeze corect, deoarece această versiune include corecturi adăugate special pentru problemele cunoscute apărute în Android 16 pentru Omnipod.

---

(bluetoothtroubleshooting-bluetooth-battery-optimisation)=

## Optimizarea bateriei pentru Bluetooth

Versiunile mai noi de Android au activat optimizarea bateriei pentru aplicația Bluetooth a sistemului. Se știe că aceasta cauzează probleme pentru pompele și CGM-urile cu Bluetooth.

Dacă ați urmat [Asistentul de configurare](../SettingUpAaps/SetupWizard.md) și setările de configurare din secțiunea [Optimizarea bateriei pentru Bluetooth](#setup-wizard-bluetooth-battery-optimisation), această setare ar trebui să fie corectă; totuși, dacă ați urmat o versiune mai veche a acestui ghid, este posibil să nu fi modificat această setare.

Verificați dacă este configurată corect, dacă aveți deconectări ale pompei și ale CGM-ului.

---

(bluetoothtroubleshooting-apps-using-nearby-device-permission)=

## Aplicațiile care folosesc permisiunea Android „Dispozitive din apropiere” pot cauza întreruperi ale conexiunii și probleme la activarea pompei

Android vă permite să controlați ce poate face sau la ce poate avea acces fiecare aplicație de pe telefon, printr-un model de permisiuni. Pentru fiecare aplicație instalată puteți alege să permiteți sau să refuzați anumite permisiuni, de exemplu accesul la fișierele de pe dispozitiv, accesul la Bluetooth, căutarea dispozitivelor din apropiere etc.

**AAPS** are nevoie de mai multe permisiuni specifice pentru a funcționa; una dintre ele, necesară pentru ca pompele să funcționeze, este permisiunea „Dispozitive din apropiere”. Există multe alte aplicații care necesită și ele această permisiune; comunitatea constată că, atunci când li se acordă această permisiune, unele aplicații pot cauza probleme la activarea pompelor noi pe anumite dispozitive.

(bluetoothtroubleshooting-apps-using-nearby-device-permission-known-apps)=

### Aplicații care folosesc permisiunea „Dispozitive din apropiere” și despre care se știe că au cauzat probleme:

Aplicațiile din această listă au fost menționate în unul sau mai multe locuri din comunitate ca fiind cauza unor probleme pentru dispozitivele Omnipod DASH și, în unele cazuri, și pentru Medtrum Nano.

```{admonition} Updating the list
:class: note
Contactați @XiTatiON pe canalul Discord #omnipod-dash pentru a discuta despre aplicațiile care ar trebui adăugate în această listă.
```

- **myBMW** MyBMW a întrerupt funcționarea Medtrum Nano și Omnipod DASH. Aplicația MyBMW cere o singură dată permisiunea pentru „găsirea dispozitivelor din apropiere”; dacă nu o acordați, aplicația funcționează în continuare absolut normal

- **Amazon Alexa**  Eliminarea permisiunii „Dispozitive din apropiere” pentru aplicația Alexa a rezolvat problema pentru unele persoane, dar după aceea nu mai puteți asocia dispozitive IoT Matter

- **Aplicația MINI**  Pare să fie bazată pe aplicația myBMW și, ca urmare, poate avea același comportament

- **BM2** Aplicație de monitorizare a bateriei solare, folosită în unele rulote și sisteme solare de camping: când aplicația rula, a împiedicat activarea unei pompe noi. O soluție temporară este oprirea forțată a aplicației în timp ce activați o pompă nouă. Rularea aplicației după aceea nu a părut să afecteze funcționarea Dash (pe un Pixel 8 Pro cu Android 16).

(bluetoothtroubleshooting-revoke-nearby-device-permission)=

### Cum retrageți permisiunea „Dispozitive din apropiere” pentru alte aplicații:
Dacă întâmpinați probleme la activarea unei pompe noi și folosiți versiunea corectă și acceptată de **AAPS** pentru versiunea dumneavoastră de Android, poate fi necesar să retrageți permisiunea pentru alte aplicații în timpul activării unei pompe noi.

Urmați această procedură pentru a retrage permisiunea „Dispozitive din apropiere” pentru toate aplicațiile, cu excepția **AAPS**:

```{admonition} Menus and settings
:class: note
Capturile de ecran și instrucțiunile din acest ghid provin de la o instalare Android 16 standard (Vanilla) pe un Google Pixel 8 Pro. Pe alte dispozitive și la alți producători, meniurile și setările probabil nu vor fi exact la fel. Adaptați pașii la dispozitivul dumneavoastră. Dacă nu reușiți, citiți secțiunea [Unde primiți ajutor pentru Dash](#omnipod-dash-where-to-get-help-for-dash) pentru a afla cum cereți ajutor comunității.
```

1. Deschideți setările Android ale telefonului, derulați în jos și apăsați **Security and privacy (1)**.

    ![android_settings_sec_priv](../images/android_16/android_settings_sec_priv.png)

2. Derulați în jos și apăsați **Privacy controls (1)**.

   ![android_sec_priv](../images/android_16/android_sec_priv.png)

3. Apăsați **Permission manager (1)**.

   ![android_priv_control](../images/android_16/android_priv_control.png)

3. Derulați în jos și apăsați **Nearby devices (1)**.

   ![android_perm_man_nearby_dev](../images/android_16/android_perm_man_nearby_dev.png)

4. Parcurgeți lista de aplicații și apăsați aplicația pentru care doriți să retrageți permisiunea **Nearby devices**.

   În acest ghid, aplicația pentru care vom retrage permisiunea este **Android Auto (1)**.

   Pentru a evita deteriorarea definitivă a altor pompe, recomandăm tuturor ca, inițial, să retragă permisiunea pentru toate aplicațiile, cu excepția **AAPS**.

```{admonition} Which app to select?
:class: tip
Dacă nu știți sigur care aplicație vă cauzează problema, dezactivați-le pe toate (nu uitați să verificați și lista aplicațiilor problematice cunoscute și să începeți cu acelea) și, dacă vă permiteți să pierdeți câteva pompe pe parcurs, activați permisiunea pentru o singură aplicație nouă înainte de fiecare activare a unei pompe noi, până când puteți restrânge care aplicație anume cauzează problemele pompei dumneavoastră. Dacă identificați aplicații noi care cauzează probleme, vă rugăm să ne spuneți pe canalul Discord #omnipod-dash.
```

   ![android_nearby_dev](../images/android_16/android_nearby_dev.png)

5. Pentru a retrage permisiunea, apăsați **Don't allow (1)**, apoi apăsați **Don't allow anyway (2)**. Dacă ați făcut corect, ar trebui să vedeți **Don't allow (3)** ca opțiune selectată în comutator. Acum vă puteți întoarce la meniul **Nearby device** apăsând **săgeata Înapoi (4)** și puteți modifica această setare pentru alte aplicații, dacă este nevoie.

   ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dev.png) ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow_anyway.png)  ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow.png)

(bluetoothtroubleshooting-re-enable-nearby-device-permission)=

### Cum activați din nou permisiunea „Dispozitive din apropiere” pentru aplicațiile de sistem și alte aplicații:

1. Dacă este nevoie, citiți secțiunea **„Cum retrageți permisiunea «Dispozitive din apropiere» pentru alte aplicații”** pentru a afla cum ajungeți la setările de confidențialitate ale aplicațiilor. Apoi, în configurarea **Dispozitive din apropiere**, continuați cu pasul 2.

2. Parcurgeți lista de aplicații și apăsați aplicația pentru care doriți să acordați permisiunea **Nearby devices**.

   În acest ghid, aplicația pentru care vom acorda permisiunea este **Android Auto (1)**.

   Veți observa că **Android Auto (1)** lipsește din lista de aplicații după retragerea permisiunii. Aceasta se întâmplă deoarece aplicația **Android Auto** este o **aplicație de sistem**, iar aplicațiile de sistem sunt ascunse în mod implicit.

   ![android_auto_nearby_dev_missing](../images/android_16/android_auto_nearby_dev_missing.png)

3. Pentru a afișa aplicațiile de sistem ascunse, apăsați **meniul cu trei puncte (⋮) (1)** din colțul din dreapta sus, apoi apăsați **„Show system” (2)**. Acum ar trebui să puteți vedea în listă aplicația de sistem ascunsă **Android Auto (3)**.

```{admonition} Find your app
:class: tip
Dacă permisiunea unei aplicații a fost retrasă, va trebui să derulați în jos până vedeți mai jos în listă aplicațiile cu permisiunea retrasă.
```

   ![android_auto_nearby_dev_missing_hamburger](../images/android_16/android_auto_nearby_dev_missing_hamburger.png) ![android_auto_nearby_show_system](../images/android_16/android_auto_nearby_show_system.png) ![android_nearby_dev_system](../images/android_16/android_nearby_dev_system.png)

5. Urmați în ordine inversă instrucțiunile din **„Cum retrageți permisiunea «Dispozitive din apropiere» pentru alte aplicații”** pentru a activa din nou permisiunea pentru fiecare aplicație.

---

(bluetoothtroubleshooting-android-15-bluetooth-connection-problems)=

## Android 15: probleme frecvente de conexiune Bluetooth

După actualizarea Android sau trecerea la un telefon recent, **AAPS** pierde frecvent conexiunea Bluetooth cu pompa. Problema dispare temporar la repornirea telefonului. Dacă folosiți un **Omnipod DASH** și telefonul dumneavoastră are Android 15, activarea setării **Asociere Bluetooth** poate ajuta la îmbunătățirea stabilității conexiunii Bluetooth. Pentru a o activa:

```{admonition} Android 16
:class: warning
Activați **Asociere Bluetooth** doar pe Android 15 și doar dacă aveți probleme de conectivitate. NU activați asocierea pe Android 16.
```

1. Deschideți [setările Dash](#omnipod-dash-settings): deschideți ecranul pompei DASH cu **Gestionați** > **Pompă** și apăsați pictograma **Setări** (roată dințată) din colțul din dreapta sus.

   ![Ecranul pompei DASH](../images/v4/Pumps/dash_pump_screen.png)

2. Deschideți secțiunea **Setări avansate** și activați **Asociere Bluetooth**.

   ![Asociere Bluetooth în secțiunea Setări avansate](../images/v4/Pumps/dash_settings_advanced.png)

3. Dacă telefonul afișează o solicitare de asociere, acceptați-o.

4. Reporniți telefonul.
