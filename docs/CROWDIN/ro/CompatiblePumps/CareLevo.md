# CareLevo

CareLevo este o pompă de tip plasture, fără tub, produsă de CareMedi. Fiecare plasture conține până la 300 U de insulină și se poartă cel mult 7 zile (168 de ore). Comunică cu **AAPS** prin Bluetooth-ul telefonului dumneavoastră, fără niciun dispozitiv suplimentar.

```{admonition} New driver
:class: warning
Driverul CareLevo este nou în **AAPS**. Citiți această pagină în întregime înainte de a activa primul plasture și păstrați la îndemână instrucțiunile de utilizare ale pompei.
```

Cea mai mică doză pe care o poate administra plasturele este de 0,05 U. Setați ratele bazale din **Profil** la minimum 0,05 U/h, în trepte de 0,05 U/h, altfel insulina așteptată de **Profil** și insulina administrată de plasture vor diferi ușor. **AAPS** folosește ratele bazale acceptate de plasture.

```{contents} Table of contents
:depth: 1
:local: true
```

## Capacități pompă cu AAPS

* Comunică cu **AAPS** prin Bluetooth-ul nativ al telefonului dumneavoastră, fără un dispozitiv de comunicare suplimentar.
* Bolus în trepte de 0,05 U.
* Rate bazale de la 0,05 U/h până la 15 U/h, în trepte de 0,05 U/h, cu segmente bazale de 30 de minute.
* Rate bazale temporare setate ca rată absolută, până la 12 ore.
* Bolus extins de până la 8 ore.
* Schimbările de oră de vară și de fus orar trebuie gestionate manual. Plasturele vă anunță când se schimbă fusul orar.

## Configurare pompă

1. Deschideți **meniul** (☰) din colțul din stânga sus al ecranului principal **AAPS** și selectați **Configurație**.
1. Selectați **Carelevo** în secțiunea Pompă.
1. Apăsați tasta Înapoi pentru a reveni la ecranul principal.

![Modulul Carelevo selectat în Configurație > Pompă](../images/v4/Pumps/carelevo_enabled.png)

## Setări

Deschideți ecranul pompei cu **Gestionați → Pompă** (sau **Configurație → Pompă → Deschideți modulul**).

Deschideți setările CareLevo apăsând pictograma **Setări** (roată dințată) din colțul din dreapta sus. Sunt disponibile trei setări:

![Setările driverului Carelevo](../images/v4/Pumps/carelevo_settings.png)

### Setare notificare nivel scăzut de insulină

Plasturele vă anunță când insulina rămasă în rezervor atinge cantitatea aleasă. Se poate seta de la 20 U la 50 U, în trepte de 5 U. Valoarea implicită este 30 U. Indiferent de această setare, plasturele emite o alarmă critică și oprește administrarea insulinei când mai rămân mai puțin de 10 U.

### Setare notificare utilizare plasture

Plasturele vă anunță când a fost purtat numărul de ore ales, ca să puteți planifica schimbarea. Se poate seta de la 24 la 167 de ore. Valoarea implicită este 116 ore.

### Alarmă informații plasture

Când este activată, plasturele emite un semnal sonor la începutul și la sfârșitul unui bolus, bolus extins sau al unei bazale temporare. Valoarea implicită este dezactivat.

## Ecranul pompei

![Ecranul pompei Carelevo fără plasture activ](../images/v4/Pumps/carelevo_pump_screen.png)

Ecranul pompei afișează **Stare Bluetooth** (Niciun plasture activ, Deconectat sau Conectat), **Nr. serie** al plasturelui, **Ora activării** și **Expirare**, **Rată bazală** și **Rată bazală temporară** curente, **Insulină rămasă** (rămasă / umplută), **Timp rămas plasture** și **Total insulină administrată**.

Butoanele depind de starea plasturelui:

* **Activați plasturele**: pornește activarea unui plasture nou, vedeți mai jos.
* **Ghid insulină**: arată cei doisprezece pași pentru umplerea unui plasture cu insulină.
* **Suspendați infuzia** / **Reluați infuzia**: oprește și repornește administrarea insulinei, vedeți mai jos.
* **Eliminați plasturele**: oprește plasturele curent, astfel încât să se poată activa unul nou.

## Activarea unui plasture

Înainte de a începe, asigurați-vă că în **AAPS** este activ un **Profil** și că Bluetooth este pornit. Plasturele trebuie activat într-un timp limitat după ce este pornit; dacă timpul se scurge, plasturele emite o alarmă **Timpul de aplicare a plasturelui a expirat** și nu mai poate fi folosit.

Apăsați **Activați plasturele** pe ecranul pompei și urmați pașii. Puteți anula în orice moment înainte de inserarea acului; ceea ce ați introdus se șterge.

### Selectați insulina

Confirmați insulina pe care o folosiți. Plasturele necesită insulină cu acțiune rapidă U-100.

### Umpleți plasturele cu insulină

Umpleți plasturele cu 50 până la 300 U, în funcție de cât timp îl veți purta. Apăsați **Ghid insulină** dacă aveți nevoie de instrucțiunile de umplere. Apoi apăsați **Următor** și setați cantitatea de insulină pe care ați încărcat-o; **AAPS** o folosește pentru a afișa insulina rămasă. **Ghid insulină** folosește aproximativ 1 mL de aer și 1 mL de insulină pentru a pregăti seringa, la fel ca aplicația oficială.

### Conectați plasturele

1. Scoateți plasturele din blister și îndepărtați capacul acului.
1. Apăsați butonul de pornire al plasturelui mai mult de o secundă. După semnalul sonor, apăsați **Căutați plasturele**.
1. Când plasturele găsit este cel corect, apăsați **Confirmați**. Apăsați **Scanați din nou** dacă nu este.

### Verificare de siguranță

După ce plasturele este conectat, apăsați **Verificare de siguranță**. Plasturele se testează singur și se amorsează. Verificați dacă s-a format o picătură de insulină la vârful acului. Dacă nu se vede nicio picătură, apăsați **Reîncercați**. Când verificarea este încheiată, apăsați **Următor**.

### Locul de aplicare și atașarea plasturelui

1. Selectați locul unde veți purta plasturele.
1. Curățați bine locul cu un tampon cu alcool.
1. Îndepărtați folia de protecție și lipiți plasturele pe piele, cu punctul marcat orientat în sus.
1. Apăsați **Următor** după ce plasturele este lipit.

### Inserați acul

1. Rotiți capacul de siguranță în direcția săgeții și scoateți-l.
1. Apăsați butonul aplicatorului complet în jos și țineți-l apăsat 10 secunde. Se aude un semnal sonor când acul este inserat.
1. Îndepărtați aplicatorul și apăsați **Confirmați inserarea**.

Dacă inserarea eșuează, **AAPS** vă spune câte încercări au mai rămas. Când nu mai rămâne nicio încercare, plasturele emite o alarmă **Eroare la inserarea acului** și trebuie înlocuit.

Administrarea insulinei începe imediat ce inserarea este confirmată.

## Mesaje despre bolus

Dacă plasturele refuză un bolus, **AAPS** vă spune de ce. De exemplu *Bolusul nu poate fi administrat. Bolus disponibil: 2,8 U* înseamnă că plasturele poate administra acum doar această cantitate.

Dacă opriți un bolus și plasturele nu confirmă oprirea, **AAPS** așteaptă sfârșitul bolusului și înregistrează cantitatea raportată de plasture. Dacă un bolus nu a fost înregistrat (de exemplu pentru că a fost oprit în timp ce se administra), **AAPS** îl adaugă din totalul plasturelui și vă cere să verificați IOB înainte de a încerca din nou.

## Suspendarea și reluarea administrării insulinei

Apăsați **Suspendați infuzia** pe ecranul pompei și selectați cât timp să se întrerupă administrarea: de la 30 de minute la 4 ore, în trepte de 30 de minute. Administrarea nu se reia singură: când pauza s-a încheiat, plasturele emite o alertă **Porniți insulina**. Apăsați **Reluați infuzia** pe ecranul pompei sau **Porniți insulina** din alertă și confirmați.

## Eliminarea unui plasture

Apăsați **Eliminați plasturele** pe ecranul pompei și confirmați. Administrarea insulinei se oprește și plasturele nu mai poate fi folosit. Scoateți plasturele de pe corp și activați unul nou.

Când o alarmă critică a oprit plasturele, alarma oferă în schimb **Dezactivați plasturele**. Apăsarea lui elimină plasturele în același mod.

Dacă plasturele nu poate fi contactat, îl puteți elimina totuși. **AAPS** îl elimină și nu mai ține cont de bazala lui temporară și de bolusul lui extins, dar plasturelui însuși nu i s-a transmis să se oprească. **AAPS** vă avertizează: *Plasturele nu a putut fi contactat. A fost eliminat din AAPS, dar nu a fost oprit și poate încă administra insulină. Scoateți-l.* Scoateți imediat plasturele de pe corp.

(carelevo-alarms-and-notifications)=

## Alarme și notificări

Plasturele raportează evenimente pe trei niveluri. Toate sunt afișate ca notificări **AAPS**.

### Alarme critice

Administrarea insulinei s-a oprit. Acționați imediat:

* **Nivel scăzut de insulină**: au mai rămas mai puțin de 10 U. Dezactivați plasturele și schimbați-l.
* **Plasture expirat**: plasturele a ajuns la sfârșitul duratei de viață. Dezactivați plasturele și schimbați-l.
* **Baterie aproape descărcată**: eliminați plasturele și schimbați-l.
* **Temperatură ridicată/scăzută**: mergeți într-un loc cu temperatură potrivită, între 40 ℉ și 99 ℉ (4,4 ℃ și 37,2 ℃).
* **Auto-oprire**: plasturele s-a oprit pentru că alerta de auto-oprire a fost ignorată. Apăsați **Porniți insulina** pentru a reporni administrarea bazală.
* **Timpul de aplicare a plasturelui a expirat**, **Autodiagnosticare eșuată**, **Eroare plasture**, **Ocluzie** și **Eroare la inserarea acului**: dezactivați plasturele și schimbați-l.

### Alerte

Administrarea insulinei continuă, dar ceva necesită atenția dumneavoastră:

* **Nivel scăzut de insulină**: rezervorul a atins cantitatea setată în **Setare notificare nivel scăzut de insulină**. Pregătiți-vă să schimbați plasturele.
* **Plasturele va expira în curând** și **Durata de funcționare a plasturelui a expirat**: schimbați plasturele.
* **Baterie aproape descărcată**: pregătiți-vă să schimbați plasturele.
* **Temperatură ridicată/scăzută**: administrarea este oprită temporar până când plasturele revine între 40 ℉ și 99 ℉ (4,4 ℃ și 37,2 ℃).
* **Auto-oprire**: apăsați **OK**. Dacă este ignorată, alerta devine alarmă critică și administrarea se oprește.
* **Activarea plasturelui nu este finalizată**: apăsați **OK** pentru a finaliza activarea.
* **Porniți insulina**: pauza setată de dumneavoastră s-a încheiat. Apăsați **Porniți insulina** pentru a relua administrarea.
* **Porniți Bluetooth** și **BLE neconectat**: telefonul nu poate comunica cu plasturele. Porniți Bluetooth sau verificați conexiunea cu plasturele.

### Anunțuri

Doar cu titlu informativ: **Nivel scăzut de insulină**, **Notificare privind timpul de utilizare a plasturelui** (a trecut timpul setat în **Setare notificare utilizare plasture**), **Notificare de verificare a plasturelui**, **Schimbare de fus orar** și **Verificați glicemia** (la un anumit timp după un bolus).

Plasturele raportează și când pornește sau se termină propria funcție de suspendare la glicemie scăzută (**LGS**). **AAPS** nu folosește această funcție; bucla gestionează singură glicemia scăzută.

## Unde să obțineți ajutor

Raportați problemele driverului CareLevo pe [pagina de probleme GitHub a AAPS](https://github.com/nightscout/AndroidAPS/issues) sau pe canalele comunității AAPS, vedeți [Unde pot obține ajutor](../GettingHelp/WhereCanIGetHelp.md).
