# Dexcom G6 și ONE

## Elemente de bază

-   Urmați recomandarea generală privind igiena și setarea senzorului de glicemie [aici](../CompatibleCgms/GeneralCGMRecommendation.md).

## Sugestii generale pentru buclă cu G6 și ONE

- Transmițătorii recenți se numesc Firefly. Senzorii nu pot fi reporniți fără a scoate transmițătorul, acesta nu se poate reseta, și nici nu generează date neprelucrate.

- Dacă reporniți senzorii, asigurați-vă că sunteți pregătit să îi calibrați și să urmăriți cu atenție variațiile.

- Preîmbibarea G6/ONE cu calibrarea din fabrică e probabil să determine variații ale rezultatelor. Dacă faceți preinserare, atunci pentru a obține cele mai bune rezultate, probabil că va trebui să calibrați senzorul.

Citiți mai multe in [articolul](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/) publicat de către Tim Street la [www.diabettech.com](https://www.diabettech.com).

## Dacă utilizați G6 sau ONE cu xDrip

- Dacă nu este deja configurat, descărcați [xDrip](https://github.com/NightscoutFoundation/xDrip) și ajustați setările urmând [pagina de setări xDrip](../CompatibleCgms/xDrip.md).
- Selectați xDrip în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source).
- Transmițătorii G6 și ONE pot fi conectați simultan la receptorul Dexcom (sau alternativ la pompa t:slim) și la o aplicație de pe telefonul dumneavoastră.
- Când folosiți xDrip ca receptor, dezinstalați mai întâi aplicația Dexcom. **You cannot connect xDrip and Dexcom app with the transmitter at the same time!**
- If you need Clarity and want to profit from xDrip alarms use the [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (only G6) with local broadcast to xDrip.
- Puteți folosi xDrip și ca aplicație însoțitoare (companion) a aplicației oficiale Dexcom, dar este posibil să apară întârzieri ale valorilor glicemiei. Pentru a citi notificările aplicației Dexcom fără xDrip, ca sursă de date de încredere, folosiți [Cititor notificări](#DexcomG6-notification-reader).
- xDrip always uses the transmitter's [native algorithm](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) with current transmitters; there is no reason to disable it. [Preemptive restarts](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) only function on old transmitters (firmware 1.6.5.25 or earlier), where they are needed to prevent the sensor stopping after 10 days; recent (Firefly) transmitters ignore them. See [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) before attempting any restart.
- Everything related to the sensor and transmitter themselves is documented on the [xDrip Dexcom page](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Dacă utilizați G6 cu construită cu Build Your Own Dexcom App

```{admonition} Old app version
:class: warning
Dexcom BYODA este acum o versiune foarte veche a aplicației și nu poate fi actualizată.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) permite transmisia locală către AAPS și/sau xDrip

-   Această aplicație vă permite să folosiți senzorul Dexcom G6 cu orice telefon inteligent Android.
-   Dezinstalați aplicația Dexcom originală sau aplicația Dexcom modificată dacă ați folosit anterior una dintre aceste aplicații (**nu opriți** senzorul care rulează în prezent)
-   Instalați apk-ul descărcat
-   Introduceți codul senzorului și numărul de serie al transmițătorului în aplicația modificată.
-   În setările telefonului mergeți la aplicații > Dexcom G6 > permisiuni > permisiuni suplimentare și apăsați pe 'Acces aplicație Dexcom'.
-   După scurt timp, BYODA ar trebui să recepționeze semnalul transmițătorului.

### Setări pentru AAPS

-   Selectați **BYODA** în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source).

-   If you don't receive any values select any other data source, then re-select **BYODA** to trigger the demand for permissions to establish the connection between AAPS and BYODA-broadcast.

### Setări pentru xDrip

-   Selectați '640G/Eversense' ca sursă de date.
-   Command 'start sensor' must be performed in xDrip in order to receive values. Acest lucru nu vă va afecta senzorul actual controlat de Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## Dacă utilizați G6 sau ONE cu Cititor notificări

Aplicația oficială Dexcom G6 sau ONE rămâne conectată la transmițător. **AAPS** citește valoarea glicemiei direct din notificarea aplicației Dexcom, fără nicio altă aplicație intermediară.

```{admonition} Trusted data source
:class: note
Valorile din aplicațiile Dexcom G6 și ONE sunt o [sursă de date de glicemie de încredere](#GettingStarted-TrustedBGSource): SMB-urile pot fi permise tot timpul.
```

Față de BYODA sau xDrip, Cititor notificări are limite:

- **No trend arrow from the app**: **AAPS** works out the trend itself from your readings of the last 4 to 15 minutes. Right after a gap, a reading has no trend arrow.
- **No backfill**: readings missed while the phone was off or out of range are lost.
- Fiecare valoare primește ora la care a apărut notificarea, nu ora exactă a citirii senzorului.
- Sunt citite doar valorile între 40 și 405 mg/dL (2,2 și 22,5 mmol/L). "LOW" și "HIGH" nu sunt citite.

### Configurați aplicația Dexcom

-   Păstrați aplicația Dexcom instalată și conectată la transmițător.
-   Asigurați-vă că aplicația Dexcom afișează valoarea curentă a glicemiei în notificarea sa. Its notifications must stay visible: do not silence or hide them.
-   Folosiți în aplicația Dexcom aceleași unități de glicemie (mg/dL sau mmol/L) ca în **AAPS**. Altfel **AAPS** nu poate citi valoarea.

### Configurarea în AAPS

-   Selectați **Cititor notificări** în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source) și confirmați schimbarea.

    ![Sursă glicemie: Cititor notificări selectat](../images/NotificationReader_BgSource.png)

-   Când reveniți pe ecranul principal,**AAPS** afișează **Permisiuni necesare**. Lângă **Acces la notificări**, apăsați **Acordați**.

    ![Permisiuni necesare: Acces la notificări](../images/NotificationReader_Permissions.png)

-   Android deschide lista sa de acces la notificări (numele ei depinde de versiunea de Android, de exemplu *Notification read, reply & control*). Selectați **AAPS**, activați **Permiteți accesul la notificări** și confirmați cu **Permiteți**.

    ![Android cere să permiteți accesul la notificări pentru AAPS](../images/NotificationReader_AllowDialog.png)

    Android avertizează că **AAPS** ar putea citi toate notificările dumneavoastră. **AAPS** citește doar notificările aplicațiilor CGM acceptate și le ignoră pe toate celelalte.

    ![Acces la notificări permis pentru AAPS](../images/NotificationReader_AccessOn.png)

-   Dacă **Permiteți accesul la notificări** este gri (*Controlat de o setare restricționată*), Android îl blochează deoarece **AAPS** nu a fost instalat din Play Store. Deschideți informațiile aplicației **AAPS** (apăsați lung pe pictograma **AAPS** > **Informații despre aplicație**), apăsați meniul cu trei puncte din dreapta sus și selectați **Permiteți setările restricționate**. Then go back to the notification access screen and allow it.
-   Valorile apar în **AAPS** când aplicația Dexcom afișează o valoare nouă.

```{warning}
Dacă notificarea aplicației Dexcom arată mai mult de un număr de glicemie sau niciunul, **AAPS** ignoră acea notificare.
```


(DexcomG6-troubleshooting-g6)=
## Depanare pentru G6 și ONE

### Depanare specifică Dexcom G6/ONE

-   Derulați în jos până la **Depanare** [aici](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### Depanare generală

Depanarea generală pentru CGM se găsește [aici](#general-cgm-troubleshooting).

### Transmițător nou cu senzor în funcțiune

Dacă se întâmplă să schimbați transmițătorul în timpul unei sesiuni de senzor care funcționează, ați putea încerca să înlăturați transmițătorul fără a deteriora senzorul. Un videoclip poate fi găsit [aici](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). Dacă optați pentru [această soluție](https://youtu.be/tx-kTsrkNUM) în schimb, trebuie să aveți grijă să evitați [deteriorarea contactelor senzorului](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html) cu bandeleta.
