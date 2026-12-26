# Dexcom G7, ONE+ și Stelo


## Elemente fundamentale în avans

Este de remarcat faptul că sistemele G7, ONE+ și Stelo, spre deosebire de G6, nu netezesc valorile, nici în aplicație, nici în cititor. Mai multe detalii despre acest lucru [aici](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app).

```{admonition} Smoothing method 
Citiți [metoda de filtrare](../CompatibleCgms/SmoothingBloodGlucoseData.md) sugestiile pentru Dexcom G7/ONE+/Stelo
```

## 1. xDrip (conexiune directă la G7, ONE+ sau Stelo)

- xDrip se conectează chiar la senzor: dezinstalați aplicația Dexcom, deoarece la senzor se poate conecta o singură aplicație. Pentru a păstra aplicația Dexcom, folosiți în schimb [xDrip Companion App](#DexcomG7-xdrip-companion-app).
- Urmați instrucțiunile de aici: [xDrip G7, ONE+ și Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). Este necesară o versiune recentă de xDrip — vedeți pagina indicată pentru versiunea minimă.
- Selectați xDrip în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source).

- Ajustați setările xDrip conform explicațiilor de pe [pagina de setări xDrip](../CompatibleCgms/xDrip.md).

## 2. Build Your Own Dexcom App (doar G7)

```{admonition} Old app version
:class: warning
Dexcom BYODA este acum o versiune foarte veche a aplicației și nu poate fi actualizată. Indisponibil pentru ONE+ sau Stelo.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) permite transmisia locală către AAPS

-   Această aplicație vă permite să utilizați Dexcom G7 cu orice smartphone Android.
-   Dezinstalați aplicația Dexcom originală
-   Instalați apk-ul descărcat
-   Introduceți codul senzorului în aplicația modificată
-   După scurt timp, BYODA ar trebui să recepționeze semnalul senzorului.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip Companion App (G7, ONE+ și Stelo)

Aplicația oficială Dexcom rămâne conectată la senzor. xDrip citește valorile glicemiei din notificările aplicației Dexcom și le trimite către **AAPS**.

```{admonition} Not a trusted data source
:class: note
**AAPS** nu consideră xDrip în modul Companion App o [sursă de date de glicemie de încredere](#GettingStarted-TrustedBGSource): SMB nu sunt permise tot timpul.

Pentru a citi notificările aplicației Dexcom fără xDrip, ca sursă de date de încredere, folosiți [Cititor notificări](#DexcomG7-notification-reader).
```

### Citirea notificărilor aplicației Dexcom

- Păstrați aplicația Dexcom instalată și conectată la senzor. Notificările ei trebuie să rămână vizibile: nu le opriți și nu le ascundeți.
- Descărcați și instalați [xDrip](https://github.com/NightscoutFoundation/xDrip). Folosiți în xDrip aceleași unități de glicemie ca în aplicația Dexcom.
- În xDrip, mergeți la **Settings** > **Hardware Data Source** și selectați **Companion App**.

  ![Sursa datelor Hardware xDrip: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip cere permisiunea de a citi notificările. Apăsați **OK**, apoi selectați **xDrip** din listă și activați **Allow notification access**.

  ![Lista accesului la notificări](../images/xDrip_Companion_NotificationAccess1.png)

- Dacă **Allow notification access** este estompat (*Controlled by Restricted Setting*), Android îl blochează deoarece xDrip nu a fost instalat din Play Store:

  ![Accesul la notificări controlat de o setare restricționată](../images/xDrip_Companion_Restricted.png)

  Deschideți informațiile aplicației xDrip (apăsați lung pictograma xDrip > **App info**), apăsați meniul cu trei puncte din dreapta sus și selectați **Allow restricted settings**. Apoi reveniți la ecranul accesului la notificări și permiteți-l.

  ![Informații aplicație: Allow restricted settings](../images/xDrip_Companion_AllowRestricted.png)

  ![Accesul la notificări permis pentru xDrip](../images/xDrip_Companion_NotificationAccess2.png)

- Valorile apar în xDrip atunci când aplicația Dexcom afișează o valoare nouă. Dacă nu apare nimic, poate fi nevoie să porniți un senzor în xDrip: aceasta nu are niciun efect asupra senzorului real. În acest mod, Stelo oferă o citire la fiecare 15 minute.

### Companion Bluetooth (G7)

Când aplicația Dexcom este conectată la un senzor G7, xDrip poate asculta și citirile pe care senzorul le trimite aplicației Dexcom prin Bluetooth. xDrip nu se asociază cu senzorul și nu trebuie să introduceți codul senzorului: aplicația Dexcom rămâne cea care controlează.

Cu **Companion Bluetooth**, xDrip primește de la senzor ora exactă și tendința fiecărei citiri, în loc de ora la care a apărut notificarea, și completează golurile din perioadele în care telefonul a fost în afara razei (backfill).

- În xDrip, mergeți la **Settings** > **Less common settings** > **Bluetooth Settings** și activați **Companion Bluetooth**.

  ![xDrip Bluetooth Settings: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- Aceasta nu funcționează pe toate telefoanele și versiunile de Android. Dezactivați-o dacă observați probleme.
- Dacă un senzor Dexcom vechi mai este în lista Bluetooth a telefonului, xDrip ar putea asculta senzorul greșit: în **Settings** > **Connected devices** din Android, ștergeți (forget) senzorii pe care nu îi mai folosiți.
- Companion Bluetooth este conceput pentru G7. Pentru ONE+ și Stelo, bazați-vă pe notificări.

### Configurarea în AAPS

- Selectați xDrip în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source).
- Ajustați setările xDrip conform explicațiilor de pe [pagina de setări xDrip](../CompatibleCgms/xDrip.md).

## 4. Juggluco (G7 și ONE+)

Versiunea 9.0+ necesară

- Dezactivați aplicația conectată anterior la senzor: Dezinstalați aplicația sau utilizați "Oprire forțată". Dezactivați permisiunea "Dispozitive apropiate" în setările aplicației. Restricționați utilizarea bateriei de către aplicație.

- Uitați senzorul în setările Bluetooth: În setările Android, găsiți senzorul în dispozitivele asociate și selectați "Uitați". Numele senzorilor Dexcom G7 încep cu DXCM.

- Evitați interferențele ale altor senzori: Păstrați senzorii Dexcom vechi în afara razei Bluetooth.

- Conectați senzorul G7 la Juggluco: Deschide Juggluco → Meniul Stânga → Foto. Scanați matricea de date de pe aplicatorul G7 al senzorului. Așteptați până la 5 minute pentru ca Juggluco să găsească senzorul.

- Cerințe de asociere: Acceptați împerecherea senzorului cu Juggluco. Asigurați-vă că ecranul nu este blocat în timpul asocierii. Dacă asocierea eșuează, așteptați 5 minute înainte de a încerca din nou.

- Excepție: Ceasurile cu Wear OS se pot asocia fără a apăsa un buton de acceptare.

(DexcomG7-notification-reader)=

## 5. Cititor notificări (G7, ONE+ și Stelo)

Aplicația oficială Dexcom rămâne conectată la senzor. **AAPS** citește valoarea glicemiei direct din notificarea aplicației Dexcom, fără nicio altă aplicație intermediară.

```{admonition} Trusted data source
:class: note
Valorile din aplicațiile Dexcom G7, ONE+ și Stelo sunt o [sursă de date de glicemie de încredere](#GettingStarted-TrustedBGSource): SMB-urile pot fi permise tot timpul.
```

Față de celelalte metode de pe această pagină, Cititor notificări are limite:

- **Fără săgeată de tendință de la aplicație**: **AAPS** calculează singur tendința din citirile dumneavoastră din ultimele 4 până la 15 minute. Imediat după o pauză, o citire nu are săgeată de tendință.
- **Fără completarea datelor lipsă (backfill)**: citirile ratate cât timp telefonul a fost oprit sau în afara razei de acțiune se pierd.
- Fiecare valoare primește ora la care a apărut notificarea, nu ora exactă a citirii senzorului.
- Sunt citite doar valorile între 40 și 405 mg/dL (2,2 și 22,5 mmol/L). "LOW" și "HIGH" nu sunt citite.
- Stelo oferă o valoare la fiecare 15 minute.

### Configurați aplicația Dexcom

- Păstrați aplicația Dexcom instalată și conectată la senzor.
- Asigurați-vă că aplicația Dexcom afișează valoarea curentă a glicemiei în notificarea sa. Notificările ei trebuie să rămână vizibile: nu le opriți și nu le ascundeți.
- Folosiți în aplicația Dexcom aceleași unități de glicemie (mg/dL sau mmol/L) ca în **AAPS**. Altfel **AAPS** nu poate citi valoarea.

### Configurarea în AAPS

- Selectați **Cititor notificări** în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source) și confirmați schimbarea.

  ![Sursă glicemie: Cititor notificări selectat](../images/NotificationReader_BgSource.png)

- Când reveniți pe ecranul principal,**AAPS** afișează **Permisiuni necesare**. Lângă **Acces la notificări**, apăsați **Acordați**.

  ![Permisiuni necesare: Acces la notificări](../images/NotificationReader_Permissions.png)

- Android deschide lista sa de acces la notificări (numele ei depinde de versiunea de Android, de exemplu *Notification read, reply & control*). Selectați **AAPS**, activați **Permiteți accesul la notificări** și confirmați cu **Permiteți**.

  ![Android cere să permiteți accesul la notificări pentru AAPS](../images/NotificationReader_AllowDialog.png)

  Android avertizează că **AAPS** ar putea citi toate notificările dumneavoastră. **AAPS** citește doar notificările aplicațiilor CGM acceptate și le ignoră pe toate celelalte.

  ![Acces la notificări permis pentru AAPS](../images/NotificationReader_AccessOn.png)

- Dacă **Permiteți accesul la notificări** este gri (*Controlat de o setare restricționată*), Android îl blochează deoarece **AAPS** nu a fost instalat din Play Store. Deschideți informațiile aplicației **AAPS** (apăsați lung pe pictograma **AAPS** > **Informații despre aplicație**), apăsați meniul cu trei puncte din dreapta sus și selectați **Permiteți setările restricționate**. Apoi reveniți la ecranul accesului la notificări și permiteți-l.
- Valorile apar în **AAPS** când aplicația Dexcom afișează o valoare nouă.

```{warning}
Dacă notificarea aplicației Dexcom arată mai mult de un număr de glicemie sau niciunul, **AAPS** ignoră acea notificare.
```
