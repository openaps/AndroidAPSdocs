(quickwizards)=
# Asistenți Rapizi (bolusuri cu o singură apăsare)

Un **Asistent Rapid** este un buton salvat, cu o singură apăsare, pentru o masă sau o situație care se repetă. Conține o cantitate fixă de **carbohidrați** (și modul de dozare pentru ei), astfel încât să puteți administra un bolus — sau doar să înregistrați carbohidrații — cu o singură apăsare și o confirmare, în loc să deschideți de fiecare dată calculatorul complet de bolus.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Deschiderea Asistenților Rapizi

Deschideți ecranul **Gestionați** (navigarea de jos) și alegeți **Asistent Rapid** (*„Gestionați presetările asistentului rapid”*).

---

## Gestionarea Asistenților Rapizi

Asistenții Rapizi sunt afișați ca un **carusel de carduri care se derulează prin glisare** (fiecare card arată textul butonului, carbohidrații și intervalul de timp valid). Editorul de mai jos configurează Asistentul Rapid **selectat**; bara de acțiuni de jos are butoanele **➕ adăugare**, **⧉ clonare**, **🗑️ ștergere** și un buton **▶** pentru a rula Asistentul Rapid selectat.

![Editorul Asistentului Rapid — mod, carbohidrați, timpul carbohidraților și intervalul de timp valid](../images/v4/QuickWizard/quickwizard_editor.png)

Câmpurile principale ale editorului sunt:

- **Text buton** — eticheta afișată pe buton.
- **Carbohidrați** și **Timp carbohidrați** — cantitatea de carbohidrați și decalajul ei în timp.
- **Interval de timp valid** — vezi [Valabilitate](#quickwizard_validity).
- **Opțiuni calculator** și **Selectare dispozitiv** — vezi mai jos.

---

## Cele trei moduri

Selectorul din partea de sus a editorului — **Asistent / Insulină / Carbohidrați** — stabilește **ce face butonul** când este apăsat:

- **Asistent** — rulează **calculatorul complet de bolus** pentru carbohidrații configurați, folosind **glicemia, IOB, COB și tendința** curente (conform *Opțiunilor calculator* de mai jos). Administrează bolusul *calculat* și înregistrează carbohidrații. Acesta este asistentul rapid clasic.
- **Insulină** — administrează o **cantitate fixă de insulină, presetată**, setată de dumneavoastră — fără calcul.
- **Carbohidrați** — înregistrează **doar carbohidrații** configurați, **fără bolus**.

---

## Opțiuni calculator (modul Asistent)

Pentru un buton în modul **Asistent**, alegeți ce date folosește calculul:

- **Utilizați glicemia**, **Utilizați COB**, **Utilizați IOB** (cu *Doar IOB pozitiv*), **Utilizați tendința** (*Toate / Doar pozitiv / Doar negativ*), **Utilizați Ținta Temporară**, **Utilizați alarma**.
- **Procentaj bolus** — modifică proporțional bolusul calculat.
- **Adăugați carbohidrați extinși** — programează și carbohidrați extinși.

![Opțiuni calculator, procentaj bolus și selectare dispozitiv](../images/v4/QuickWizard/quickwizard_options.png)

---

## Valabilitate — când apare butonul

(quickwizard_validity)=

**Intervalul de timp valid** (*De la / Până la*) controlează **când** este afișat și poate fi folosit un Asistent Rapid. Un buton setat, de exemplu, la **06:00–10:00** apare doar dimineața — astfel, un Asistent Rapid *Mic dejun* nu aglomerează ecranul (și nu este apăsat din greșeală) la cină. În afara intervalului, butonul este ascuns din foaia **Tratamente** și din [bara Lansare rapidă](QuickLaunch.md). Un buton din bară nu este șters: reapare când intervalul se deschide din nou.

Când intervalul de timp valid este mai scurt de 4 ore, butonul este ascuns și timp de 30 de minute după ce îl folosiți, pentru ca aceeași masă să nu fie introdusă de două ori din greșeală.

---

## Puncte de apelare — unde îl folosiți

Comutatoarele **Selectare dispozitiv** stabilesc unde apare fiecare Asistent Rapid:

- **Afișați pe telefon** — apare în **foaia [Tratamente](../Maintenance/V4Changes.md)** (cu doza calculată afișată chiar pe buton). Un Asistent Rapid afișat pe telefon poate fi și **fixat ca buton cu acțiune rapidă în vederea de ansamblu**: deschideți *Configurați Lansarea Rapidă* (⚙ din bara [Lansare rapidă](QuickLaunch.md)) și adăugați-l din categoria **Asistent Rapid**.
- **Afișați pe ceas** — apare pe **panoul (tile) Asistent Rapid de pe Wear OS** (glisați până la el în caruselul de panouri al ceasului, apoi apăsați un buton pentru a-l rula — la fel ca [panoul Scenariu](#scenes-from-watch)).

```{admonition} Don't see Device Selection?
:class: note
Secțiunea **Selectare dispozitiv** apare în editor doar când modulul **Ceas** este activat și preferința **Control Wear** este pornită. Fără aceasta, fiecare Asistent Rapid se afișează pur și simplu pe telefon.
```

Pe telefon, Asistenții Rapizi apar în partea de sus a foii de jos **Tratamente**:

![Asistenții Rapizi (sus) în foaia de jos Tratamente deschisă](../images/v4/QuickWizard/quickwizard_in_treatments.png)

…și ca buton cu acțiune rapidă în vederea de ansamblu:

![Un buton cu acțiune rapidă Asistent Rapid în vederea de ansamblu](../images/v4/QuickWizard/quickwizard_overview.png)

![Panoul Asistent Rapid pe un ceas Wear OS](../images/v4/QuickWizard/quickwizard_watch_tile.png)

Un **client** asociat (**AAPSClient**) poate declanșa și el un Asistent Rapid — **dispozitivul principal** îl calculează și îl administrează (vezi [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md)).

Oriunde este declanșat, apăsarea unui Asistent Rapid arată întotdeauna o **confirmare** (confirmarea creată de dispozitivul principal, când este declanșat de pe un client sau de pe ceas) înainte de a se administra ceva.

Un Asistent Rapid este refuzat când doza lui depășește bolusul maxim sau când carbohidrații sau carbohidrații extinși depășesc maximul de carbohidrați (de exemplu, după ce ați coborât limita). Când carbohidrații depășesc limita, butonul din foaia **Tratamente** este dezactivat. Editați Asistentul Rapid sau limita.

---

## Adăugare și eliminare

- **➕ Adăugați** — creați un Asistent Rapid nou.
- **⧉ Clonați** — duplicați unul ca punct de plecare.
- **🗑️ Ștergeți** — eliminați unul.

Dacă aveți doi sau mai mulți Asistenți Rapizi, le puteți schimba și ordinea în carusel: apăsați pictograma **Reordonați** (⇅) din bara de sus, mutați cardul din centru cu **butoanele de mutare ◀ / ▶**, apoi confirmați cu **✓**. (Comenzile arată la fel ca la [reordonarea profilurilor](ProfileSwitch-ProfilePercentage.md).)

Asistenții Rapizi fac parte din configurația sincronizată, deci sunt partajați între dispozitivul principal și clienții asociați.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - quickwizard_editor.png   (Manage → QuickWizard: carousel, mode, carbs, carb time, valid time range)
       - quickwizard_options.png  (Calculator Options, Bolus percentage, Device Selection)
       - quickwizard_overview.png (the QuickWizard quick-action button on the overview)
       - quickwizard_watch_tile.png (the Wear OS QuickWizard tile)
     No QuickWizard was actually run (no bolus delivered).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
