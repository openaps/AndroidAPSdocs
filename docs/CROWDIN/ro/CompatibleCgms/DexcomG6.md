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
- Când folosiți xDrip ca receptor, dezinstalați mai întâi aplicația Dexcom. **Nu puteți conecta simultan xDrip și aplicația Dexcom la transmițător!**
- Dacă aveți nevoie de Clarity și doriți să beneficiați de alarmele xDrip, folosiți [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (doar G6) cu transmisie locală către xDrip.
- Puteți folosi xDrip și ca aplicație însoțitoare (companion) a aplicației oficiale Dexcom, dar este posibil să apară întârzieri ale valorilor glicemiei. Pentru a citi notificările aplicației Dexcom fără xDrip, ca sursă de date de încredere, folosiți [Cititor notificări](#DexcomG6-notification-reader).
- Cu transmițătoarele actuale, xDrip folosește întotdeauna [algoritmul nativ](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) al transmițătorului; nu există niciun motiv să îl dezactivați. [Repornirile preventive](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) funcționează doar la transmițătoarele vechi (firmware 1.6.5.25 sau mai vechi), unde sunt necesare pentru a preveni oprirea senzorului după 10 zile; transmițătoarele recente (Firefly) le ignoră. Consultați [Repornirea unui senzor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) înainte de a încerca orice repornire.
- Tot ce ține de senzor și de transmițător este documentat pe [pagina xDrip Dexcom](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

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

-   Dacă nu primiți nicio valoare, selectați orice altă sursă de date, apoi selectați din nou **BYODA**, pentru a declanșa cererea de permisiuni necesare stabilirii conexiunii între AAPS și transmisia BYODA.

### Setări pentru xDrip

-   Selectați '640G/Eversense' ca sursă de date.
-   Comanda „start sensor” trebuie executată în xDrip pentru a primi valori. Acest lucru nu vă va afecta senzorul actual controlat de Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## Dacă utilizați G6 sau ONE cu Cititor notificări

Aplicația oficială Dexcom G6 sau ONE rămâne conectată la transmițător. **AAPS** citește valoarea glicemiei direct din notificarea aplicației Dexcom, fără nicio altă aplicație intermediară.

```{admonition} Trusted data source
:class: note
Valorile din aplicațiile Dexcom G6 și ONE sunt o [sursă de date de glicemie de încredere](#GettingStarted-TrustedBGSource): SMB-urile pot fi permise tot timpul.
```

Față de BYODA sau xDrip, Cititor notificări are limite:

- **Fără săgeată de tendință de la aplicație**: **AAPS** calculează singur tendința din citirile dumneavoastră din ultimele 4 până la 15 minute. Imediat după o pauză, o citire nu are săgeată de tendință.
- **Fără completarea datelor lipsă (backfill)**: citirile ratate cât timp telefonul a fost oprit sau în afara razei de acțiune se pierd.
- Fiecare valoare primește ora la care a apărut notificarea, nu ora exactă a citirii senzorului.
- Sunt citite doar valorile între 40 și 405 mg/dL (2,2 și 22,5 mmol/L). "LOW" și "HIGH" nu sunt citite.

### Configurați aplicația Dexcom

-   Păstrați aplicația Dexcom instalată și conectată la transmițător.
-   Asigurați-vă că aplicația Dexcom afișează valoarea curentă a glicemiei în notificarea sa. Notificările ei trebuie să rămână vizibile: nu le opriți și nu le ascundeți.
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

-   Dacă **Permiteți accesul la notificări** este gri (*Controlat de o setare restricționată*), Android îl blochează deoarece **AAPS** nu a fost instalat din Play Store. Deschideți informațiile aplicației **AAPS** (apăsați lung pe pictograma **AAPS** > **Informații despre aplicație**), apăsați meniul cu trei puncte din dreapta sus și selectați **Permiteți setările restricționate**. Apoi reveniți la ecranul accesului la notificări și permiteți-l.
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
