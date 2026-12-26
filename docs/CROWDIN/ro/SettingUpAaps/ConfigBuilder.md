# Configurație (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
**Config Builder** se numește acum **Configurație** și se află în **meniu** (☰). Vedeți [Ce s-a schimbat în AAPS v4](#v4-changes).
```

În **Configurație** alegeți ce module sunt active (CGM, pompă, algoritm APS, sensibilitate, sincronizare, …) și deschideți fiecare modul și setările lui. [Prezentarea pas cu pas](#configuration-v4) este mai jos; restul acestei pagini descrie fiecare secțiune în detaliu.

(configuration-v4)=
## Configurația în AAPS v4

În **AAPS** v4, apăsați **meniul** (☰) din colțul **din stânga sus** al ecranului principal și alegeți **Configurație** (_„Configurați sistemul (CGM, pompă, …) și activați funcții”_).

![Meniul din stânga sus cu intrarea Configurație](../images/v4/Configuration/configuration_menu.png)

Modulele sunt grupate pe **categorii** — de exemplu _Netezire_, _Calibrare_, _Detectare sensibilitate_, _APS_, _Comunicare_ și _General_. Each category is a card. The category name is a small label at the top of the card, and each **enabled** plugin has its own line in large text under it (e.g. _APS → OpenAPS SMB_). When more than three plugins are enabled, a **+N** line shows how many more there are. A category without an enabled plugin shows _None_.

- Tap a **plugin's line** to open that plugin directly: its own screen, or its settings if it has no screen.
- Tap the **swap button** of the card to open the category, where you switch plugins on or off.

The **Configuration** screen and the plugins open without your settings password. If your settings are [protected](#Preferences-settings-protection), the password is asked when you tap the swap button, because that is where plugins are switched.

![Ecranul Configurație, cu lista categoriilor de module](../images/v4/Configuration/configuration_plugins.png)

În interiorul unei categorii vedeți modulele disponibile pentru ea. La categoriile cu o singură alegere selectați modulul activ; unele categorii permit selecție multiplă (_„Alegeți oricare care se potrivește.”_). Fiecare modul are două acțiuni:

- **Deschideți modulul** — deschide ecranul propriu al modulului.
- **Setări** — deschide preferințele modulului (setările pot fi grupate în secțiuni care se extind).

![O categorie cu modulele ei, fiecare cu „Deschideți modulul” și „Setări”](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### Pictograma telefon — „sincronizat de la dispozitivul principal”

O mică **pictogramă telefon** lângă o categorie sau o setare înseamnă că acel element este **sincronizat de la dispozitivul principal** — valoarea/selecția lui este transmisă pe acest dispozitiv prin canalul NSClientV3 (Nightscout).

Pe un **client** (**AAPSClient**) aceste elemente sunt **menținute sincronizate cu dispozitivul principal**. Pictograma este afișată doar pe un client, de aceea nu apare în captura de ecran de mai sus, care a fost făcută în aplicația principală **AAPS**. Pe un client apare de obicei la _Netezire_, _Calibrare_, _Detectare sensibilitate_ și _APS_. Cum rămân sincronizate exact dispozitivul principal și clienții — și ce setări puteți modifica de pe oricare parte — este descris în [Controlul dispozitiv principal ↔ client](#client-master-config-prefs).

Aceeași pictogramă apare și **în interiorul setărilor**, lângă preferințele individuale care sunt sincronizate. În exemplul de mai jos, _Limită de absorbție_ are pictograma; setările fără pictogramă se configurează pe fiecare dispozitiv:

![Setările unui modul — pictograma telefon marchează preferințele sincronizate](../images/v4/ClientMaster/preferences_synced_icon.png)

Elementele **fără** pictogramă se configurează **pe fiecare dispozitiv**. Cel mai important exemplu este chiar conexiunea **NSClientV3 (Comunicare)** — **Adresa Nightscout** și **codul de acces** se setează pe fiecare telefon separat, deci **nu** afișează pictograma telefon.

---

(Config-Builder-tab-or-hamburger-menu)=
## Deschiderea ecranului unui modul

Ecranul fiecărui modul se deschide în unul dintre aceste moduri (filele și căsuța cu ochi din **AAPS** v3 nu mai există, vedeți [Ce s-a schimbat în AAPS v4](#v4-changes)):

- **Configuration** → tap the plugin's line in the card of its category, or open the category with the swap button and tap **Open plugin**,
- panoul **Gestionați** din bara de navigare de jos, pentru ecranele pe care le folosiți cel mai des (Profil, Setări insulină, Pompă, Automatizare, Mâncare...),
- un buton [Lansare rapidă](../DailyLifeWithAaps/QuickLaunch.md) pe care îl adăugați singur,
- **bara de căutare** de pe ecranul principal.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## Profil

Acest modul nu poate fi dezactivat, deoarece este o parte de bază a **AAPS**.

Vedeți [Profilul dumneavoastră AAPS](../SettingUpAaps/YourAapsProfile.md) pentru a înțelege pe scurt ce conține **Profilul** dumneavoastră.

(insulin)=
(Config-Builder-insulin)=
## Insulină

![Setări insulină](../images/manage/insulin_settings.png)

În **AAPS** 4, insulina nu mai este un modul selectat în **Configurație**. Deschideți **Gestionați → Setări insulină** pentru a configura insulina pe care o folosiți.

Editorul de insulină vă permite:

- dați insulinei un **Pseudonim insulină**, ca să o recunoașteți ușor,
- setați **Vârf** (timpul până la activitatea maximă a insulinei, în minute) și **DIA** (durata de acțiune a insulinei, în ore), fie scriind valoarea, fie folosind butoanele **–** / **+**,
- apăsați un buton presetat **Încărcați vârful de la** — **Novorapid** (75 min), **Fiasp** (55 min) sau **Lyumjev** (45 min) — pentru a completa dintr-un singur pas timpul de vârf standard pentru acea insulină.

Intervalele permise sunt aceleași, indiferent de insulina folosită:

- **DIA**: între 5 și 9 ore (între 5 și 10 ore dacă tipul de pacient este setat la **Sarcină**). Vedeți [Durata de acțiune a insulinei (DIA) și vârful](#Config-Builder-insulin-dia) pentru a alege o valoare.
- **Vârf**: între 35 și 120 de minute.

Curbele **IOB** (insulina activă) și **Activitatea insulinei** afișate în partea de jos a editorului se actualizează când schimbați valorile, astfel încât vedeți imediat cum influențează setările acțiunea insulinei.

Mai multe informații pentru a înțelege profilul insulinei așa cum este afișat în **AAPS** găsiți [aici](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### Schimbarea insulinei folosite (DIA sau vârf)

Insulina marcată **ACTIV** este cea folosită de profilul dumneavoastră curent. Câmpurile ei sunt inactive (gri): nu o puteți edita sau șterge. În acest fel, numele insulinei afișat în profilul activ corespunde întotdeauna setărilor folosite efectiv.

Pentru a schimba DIA sau vârful pe care le folosiți:

1. Deschideți **Gestionați → Setări insulină**. Dacă ecranul se deschide doar pentru citire (un **✏️ creion** în bara de sus), apăsați creionul și deblocați setările.
2. Apăsați **+** (_Adăugați o nouă insulină_). **AAPS** creează o copie a insulinei afișate pe ecran.
3. Setați noile valori pentru **Vârf** și/sau **DIA**, apoi apăsați pictograma de salvare (dreapta sus).
4. Apăsați **▶** (_Activați insulina_) și confirmați. Noua insulină devine **ACTIV**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** adaugă automat vârful, DIA și concentrația la numele insulinei (de exemplu _Fiasp 55m 8h U100_), astfel încât să puteți deosebi dintr-o privire configurațiile.
```

Puteți șterge vechea insulină după ce nu mai este activă.

### Presetările „Încărcați vârful de la”

În **AAPS** 4 nu mai există o listă de tipuri de insulină din care să alegeți. Fiecare insulină folosește aceeași curbă de activitate exponențială; diferă doar **Vârful** și **DIA**. Presetările **Încărcați vârful de la** din editorul de insulină completează dintr-o singură apăsare vârful recomandat pentru cele mai comune insuline (micul ⓘ de lângă **Încărcați vârful de la** le listează cu valorile lor de vârf). Puteți ajusta oricând după aceea **Vârful** și **DIA**.

Schimbați vârful față de valoarea recomandată doar dacă înțelegeți efectul acestei schimbări. [Graficul curbei insulinei](#AapsScreens-insulin-profile) vă ajută să înțelegeți curbele.

#### Novorapid

![Curba insulinei cu vârful Novorapid](../images/Profile/ConfBuild_Insulin_RAO.png)

- recomandat pentru Humalog, Novolog și Novorapid (numit _Rapid-Acting Oref_ în **AAPS** v3)
- Vârf = 75 de minute după injectare

#### Fiasp

![Curba insulinei cu vârful Fiasp](../images/Profile/ConfBuild_Insulin_URO.png)

- recomandat pentru Fiasp (numit _Ultra-Rapid Oref_ în **AAPS** v3)
- Vârf = 55 de minute după injectare

(Config-Builder-lyumjev)=
#### Lyumjev

![Curba insulinei cu vârful Lyumjev](../images/Profile/ConfBuild_Insulin_L.png)

- recomandat pentru Lyumjev
- Vârf = 45 de minute după injectare

#### Vârf personalizat

- În **AAPS** 4 nu există un tip separat de insulină „Free-Peak Oref”: introduceți orice **Vârf** (între 35 și 120 de minute) direct în [editorul de insulină](#Config-Builder-insulin), fără să folosiți o presetare.
- Un vârf personalizat este util dacă folosiți o insulină care nu este în listă sau un amestec de insuline diferite.

(Config-Builder-insulin-dia)=
### Durata de acțiune a insulinei (DIA) și vârful

```{warning}
În buclă, scăderea DIA sau a vârfului va crește întotdeauna cantitatea de insulină administrată. DIA funcționează în AAPS altfel decât în sistemele AID comerciale, iar schimbările făcute fără atenție la aceste setări pot modifica dozele de insulină mult mai mult sau mult mai puțin decât vă așteptați.
```

AAPS modelează desfășurarea în timp a acțiunii insulinei cu o formulă matematică, configurată prin setările **DIA** și **vârf**, care sunt strâns legate între ele. DIA este durata teoretică până când IOB ajunge la zero, iar vârful este momentul în care efectul insulinei este cel mai puternic. Din acestea rezultă o curbă IOB și o curbă de activitate, care este pur și simplu **viteza** cu care scade IOB.

Rețineți că atunci când AAPS rulează bucla este normal să aveți perioade de [bazală temporară zero](#Open-APS-features-super-micro-bolus-smb). Această insulină bazală lipsă este scăzută complet din IOB, ceea ce explică de ce IOB ajunge în practică la zero cu multe ore mai devreme decât DIA configurat. Puteți vedea separat [IOB din bolus și IOB din bazală](#aaps-screens-iob-cob-basal-sens) pe ecranul principal.

Pentru a configura DIA și vârful, apăsați **Gestionați** pe ecranul principal, apoi apăsați **Setări insulină**. AAPS afișează configurația insulinei active astfel:

![Exemplu de configurație a insulinei](../images/manage/insulin_profile.png)

În acest exemplu, vârful este setat la 55 de minute, DIA la 8 ore, iar [concentrația insulinei](#Insulin-Concentration) este cea standard, de 100 UI/mL.

Din cauza influenței bazalei temporare zero, explicată mai sus, și a formulei folosite pentru scăderea IOB în AAPS, majoritatea utilizatorilor setează un DIA clar mai mare decât în sistemele comerciale. În general, multe persoane constată că o **DIA** de 9 ore funcționează bine pentru ele. După ce aveți mai multă experiență cu AAPS și un profil bine ajustat, puteți încerca să găsiți setări personalizate de DIA și vârf, cu ajutorul informațiilor de mai jos.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

Deoarece rata bazală are o influență indirectă asupra scăderii IOB în AAPS, o rată bazală prea mare poate ascunde un DIA prea lung, și invers. De aceea, este bine să reglați mai întâi cu atenție ratele bazale, înainte de a modifica DIA și vârful. În plus, țineți cont că setările DIA și vârf se influențează reciproc: efectul DIA depinde de vârf, și invers.

Aceste grafice arată impactul exact al DIA și al vârfului asupra curbelor IOB, pe tot intervalul de valori permise.

Modificarea DIA:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

Modificarea vârfului:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

În final, o comparație în care DIA și vârful sunt modificate în paralel. Logica este că ambele valori sunt modificate în aceeași proporție, astfel încât `49/35 ~ 7/5`. Sau, în mod similar, `120/93 ~ 9/7`. Intervalele vor fi constante indiferent de DIA sau vârful de pornire, atât timp cât modificarea relativă este aceeași pentru ambele.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

Rețineți că atunci când DIA și vârful sunt modificate în acest fel, fiecare punct al curbei se deplasează cu aceeași proporție.

````

#### Lecturi suplimentare despre configurarea DIA și a vârfului

- [Detalii tehnice și istoric de la predecesorul AAPS, OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [De ce greșim în mod regulat în privința duratei de acțiune a insulinei (DIA) pe care o folosim și de ce contează…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) pe Diabettech.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) pe See My CGM (arhivă).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) și alte articole pe Bionic Wookie, care recomandă un DIA de 9 ore pentru Lyumjev, Fiasp, NovoRapid, Humalog.

(Config-Builder-bg-source)=
## Sursă valoare glicemie
Selectați sursa de monitorizare a glicemiei din sânge pe care o folosiți. Consultați pagina [Sursă glicemie](../Getting-Started/CompatiblesCgms.md) pentru mai multe informații despre configurare.

![Configurație > Sursă glicemie](../images/v4/Configuration/configuration_bg_source.png)

Derulați în jos pentru a vedea celelalte surse:

![Configurație > Sursă glicemie, continuare](../images/v4/Configuration/configuration_bg_source_2.png)

![Configurație > Sursă glicemie, sfârșitul listei](../images/v4/Configuration/configuration_bg_source_3.png)

- [Glicemie xDrip+](../CompatibleCgms/xDrip.md) - și pentru aplicații compatibile, cum ar fi [Juggluco](../CompatibleCgms/Juggluco.md)
- [Glicemie NSClient](../CompatibleCgms/CgmNightscoutUpload.md) - doar dacă știți ce faceți, vedeți [Sursă glicemie](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp - doar versiunea 4.15.57 și versiuni mai noi sunt acceptate
- [BYODA (Build Your Own Dexcom App)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- Aplicația MicroTech CGM - pentru CGM-ul Aidex / LinX
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) - aplicația Tomato pentru dispozitivul MiaoMiao
- [Glunovo](https://infinovo.com/) - aplicația Glunovo pentru sistemul CGM Glunovo
- Intelligo - aplicația Intelligo
- Syai/Ottai - pentru aplicațiile Syai și Ottai (vedeți [Syai Tag](../CompatibleCgms/SyaiTagX1.md) și [Ottai](../CompatibleCgms/OttaiM8.md))
- Aplicația SI - aplicația SI modificată sau aplicația Sibionics pentru CGM-ul Sibionics
- Aplicația Sino - aplicație modificată pentru CGM-ul Sinocare
- Cititor notificări - citește valorile glicemiei din notificările afișate de aplicațiile CGM oficiale (Dexcom, Medtronic, Eversense etc.)
- Instara - aplicația Instara
- Glicemie generată aleatoriu - generează date de glicemie aleatorii pentru testare. Poate fi activată doar într-o versiune de inginerie (pentru dezvoltatori) cu **Pompa virtuală**, deci într-o instalare obișnuită **AAPS** nu poate fi folosită.

## Netezire

![Configurație > Netezire](../images/v4/Configuration/configuration_smoothing.png)

Vedeți [Netezirea datelor de glicemie](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Calibrare

Alegeți cum tratează **AAPS** valorile pe care le primește de la senzor:

- **Fără calibrare**: valorile senzorului sunt folosite așa cum sunt. Folosiți această opțiune când senzorul este deja calibrat din fabrică și precis. Aceasta este setarea implicită.
- **Calibrare liniară**: **AAPS** corectează valorile senzorului cu o pantă și un decalaj pe care le calculează din valorile măsurate de dumneavoastră din deget.

Cum folosiți **Calibrare liniară**:

1. Selectați **Calibrare liniară** în categoria **Calibrare**.
2. Când puneți un senzor nou, înregistrați schimbarea senzorului: folosiți **Înregistrați schimbarea senzorului** pe ecranul de calibrare sau introduceți o inserare de senzor CGM în Careportal. Astfel **AAPS** știe când a început sesiunea senzorului. Dacă **AAPS** observă o pauză de peste 30 de minute între citiri, vă poate cere să marcați o schimbare de senzor; această întrebare apare doar pe dispozitivul principal, nu pe un client.
3. Deschideți modulul și apăsați **Adăugați calibrare**. Introduceți valoarea măsurată din deget. **AAPS** o asociază cu valoarea senzorului din ultimele 10 minute.

O calibrare este acceptată doar dacă:

- este înregistrată o schimbare de senzor și au trecut cel puțin **2 ore** de atunci (încălzire),
- glicemia dumneavoastră este stabilă. Dacă se schimbă prea repede, dialogul vă spune acest lucru și arată limita,
- există o valoare CGM din ultimele 10 minute,
- este pentru momentul actual. Nu puteți introduce valori mai vechi măsurate din deget.

Cum funcționează corecția:

- **AAPS** trasează o linie dreaptă prin perechile senzorului curent: `corrected value = slope × sensor value + offset` (valoare corectată = pantă × valoarea senzorului + decalaj).
- Perechile mai noi contează mai mult decât cele mai vechi: o pereche veche de 2 zile contează cam 37 %, o pereche veche de 4 zile cam 14 %. Astfel, linia urmează senzorul atunci când acesta deviază.
- Sunt necesare cel puțin **2 perechi**.
- Dacă perechile sunt apropiate (diferență mai mică de 54 mg/dL / 3 mmol/L), valorile sunt doar deplasate (decalaj, fără pantă).
- Panta este menținută între 0,55 și 1,6. O pantă din afara acestui interval este limitată la cea mai apropiată valoare.
- Limită de siguranță: dacă la 100 mg/dL (5,5 mmol/L) corecția ar fi mai mare de ±30 mg/dL (1,7 mmol/L), nu se aplică nicio corecție. Aceasta vă protejează de o valoare introdusă greșit.

Ce schimbă:

- Valoarea corectată este folosită peste tot: glicemia de pe ecranul principal, graficul și bucla. Citirile senzorului în sine nu sunt modificate. Corecția este aplicată peste ele, și pentru citirile anterioare ale senzorului actual.
- O nouă schimbare de senzor pornește de la zero. Perechile de la senzorii anteriori nu mai contează.
- Pe grafic, o calibrare este afișată ca un marcaj la valoarea măsurată din deget.
- Calibrările sunt sincronizate prin Nightscout, astfel încât clienții dumneavoastră arată aceleași valori corectate.

Verificarea și eliminarea înregistrărilor:

- **Deschideți modulul** arată starea (de exemplu _Panta 0,85, corecția la mijlocul intervalului -0,4_), un grafic al perechilor cu linia și lista înregistrărilor.
- Dacă o înregistrare este greșită (de exemplu, aveați zahăr pe deget), apăsați pictograma coș de gunoi de lângă ea. Linia este calculată din nou imediat.

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+ are propria calibrare. Calibrați doar într-un singur loc, ca valorile senzorului să nu fie corectate de două ori.
```

```{admonition} Calibrate with care
:class: warning
O valoare greșită măsurată din deget duce la valori greșite ale glicemiei și, prin urmare, la doze greșite de insulină. Spălați-vă pe mâini înainte de măsurare și nu calibrați cât timp glicemia se schimbă rapid.
```

![Configurație > Calibrare](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## Pompă
Alegeți tipul de pompă pe care îl folosiți. Vedeți pagina [Pompele compatibile](../Getting-Started/CompatiblePumps.md) pentru mai multe informații despre configurare.

![Configurație > Pompă](../images/v4/Configuration/configuration_pump_list_1.png)

Derulați în jos pentru a vedea toate driverele de pompă:

![Configurație > Pompă, continuare](../images/v4/Configuration/configuration_pump_list_2.png)

![Configurație > Pompă, continuare](../images/v4/Configuration/configuration_pump_list_3.png)

![Configurație > Pompă, sfârșitul listei](../images/v4/Configuration/configuration_pump_list_4.png)

Când selectați altă pompă, **AAPS** vă cere să confirmați schimbarea:

![Confirmarea schimbării modulului](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean (pentru pompa DanaR vândută în Coreea)
- Dana Rv2 (Pompa DanaR cu actualizare de firmware neoficială)
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod pentru [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash pentru [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- Pompă virtuală: buclă deschisă - doar sugestii de la **AAPS**
  - când faceți primii pași cu **AAPS**, în timpul primelor [obiective](../SettingUpAaps/CompletingTheObjectives.md)
  - pentru pompa care încă nu are driver

(config-builder-wrong-pump-data)=
### Mesaj: „Datele vin de la o pompă diferită”

**AAPS** reține pompa la care este conectat (tipul pompei și numărul de serie). Dacă primește date de la altă pompă, de exemplu după ce pompa dumneavoastră a fost înlocuită cu una nouă de același model, afișează acest mesaj și ignoră datele de la acea pompă:

![Datele vin de la o pompă diferită](../images/Screen_DifferentPump.png)

Pentru a folosi pompa nouă, schimbați driverul de pompă: selectați **Pompă virtuală**, confirmați, apoi selectați din nou pompa dumneavoastră. Apoi **AAPS** înregistrează pompa la care este conectat acum.

(Config-Builder-sensitivity-detection)=

## Detectare Sensibilitate

![Configurație > Detectare sensibilitate](../images/v4/Configuration/configuration_sensitivity_detection.png)

Alegeți tipul de detecție a sensibilității. Pentru mai multe detalii despre diferitele variante, [citiți aici](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). Această funcție analizează în timp real datele istorice și face ajustări dacă consideră că reacționați mai sensibil (sau invers, sunteți mai rezistent) la insulină decât de obicei. Mai multe detalii despre modul în care este calculat raportul de sensibilitate găsiți în [Funcțiile principale ale AAPS > Autosens](#Open-APS-features-autosens).

Puteți vedea sensibilitatea pe ecranul principal într-un [grafic suplimentar](#AapsScreens-section-g-additional-graphs), selectând SENS% și urmărind linia albă. Rețineți că trebuie să fiți la [Obiectivul 8](#objectives-objective8) pentru ca detectarea sensibilității/[Autosens](#Open-APS-features-autosens) să poată ajusta automat cantitatea de insulină administrată. Înainte de a ajunge la acest obiectiv, procentajul Autosens / linia din grafic este afișată doar pentru informare.

### Setări absorbție
**AAPS** has two settings for the minimum carb impact, each with its own default: **SMB min 5m carbs impact** (default 8) is used with **Sensitivity Oref1**, and **AMA min 5m carbs impact** (default 3) with the other sensitivity plugins. You do not need to change anything by hand when you change the sensitivity plugin or the algorithm. See [min_5m_carbimpact](#Preferences-min_5m_carbimpact). Valoarea este folosită doar în timpul golurilor dintre valorile **CGM** sau când activitatea fizică „consumă” toată creșterea glicemiei care altfel ar face ca **AAPS** să scadă COB. Atunci când [absorbția carbohidraților](../DailyLifeWithAaps/CobCalculation.md) nu poate fi calculată dinamic pe baza reacțiilor glicemiei dumneavoastră, se aplică o scădere implicită a carbohidraților. Practic, este un sistem de siguranță.

(Config-Builder-aps)=
## APS

![Configurație > APS](../images/v4/Configuration/configuration_aps.png)

Selectați algoritmul APS dorit pentru ajustări ale terapiei. Puteți vedea detaliile active ale algoritmului ales cu **Deschideți modulul**.
- OpenAPS AMA
  - Asistență Avansată pentru Masă: algoritmul mai vechi nu mai este recomandat.
  - Pe scurt, avantajul este că, după ce îți administrezi un bolus pentru masă, sistemul poate crește mai rapid nivelul temporar al insulinei DACĂ introduci corect valorile pentru carbohidrați.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus: cel mai recent algoritm recomandat pentru toți utilizatorii.
  - Spre deosebire de AMA, SMB nu folosește rate bazale temporare pentru a controla glicemia, ci în principal **Super Micro Bolusuri** mici.
  - Notă: Este recomandat să folosiți acest algoritm de la început, chiar dacă nu veți primi efectiv SMB-uri până la [Obiectivul 9](#objectives-objective9).
- [Auto ISF](#Open-APS-features-auto-isf)
  - Algoritm experimental, pentru utilizatori avansați. Apare în listă doar după ce obiectivele sunt îndeplinite.

If switching from AMA to SMB algorithm, you do not need to change _min_5m_carbimpact_ by hand: the SMB setting is a separate one, with its own default of **8**. You find it in [Settings → Absorption settings](#Preferences-min_5m_carbimpact).

## Buclă

Acest modul nu poate fi dezactivat, deoarece este o parte de bază a **AAPS**.

![Configurație > Buclă](../images/v4/Configuration/configuration_loop.png)

## Constrângeri

![Configurație > Constrângeri](../images/v4/Configuration/configuration_constraints.png)

### Obiective

**AAPS** are un program de învățare (o serie de obiective) pe care trebuie să îl parcurgeți pas cu pas. Acesta ar trebui să vă ghideze să configurați în siguranță un sistem de buclă închisă.

Vedeți pagina [Obiective](../SettingUpAaps/CompletingTheObjectives.md) pentru mai multe informații.

## Comunicare

În această categorie (numită **Sincronizare** în **AAPS** v3) alegeți dacă și unde doriți ca **AAPS** să trimită datele dumneavoastră.

![Configurație > Comunicare](../images/v4/Configuration/configuration_communication.png)

Derulați în jos pentru a vedea restul listei:

![Configurație > Comunicare, continuare](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

Poate fi folosit ca [server de raportare](../SettingUpAaps/SettingUpTheReportingServer.md) și/sau pentru [monitorizare la distanță](../RemoteFeatures/RemoteMonitoring.md), [control de la distanță](../RemoteFeatures/RemoteControl.md).

Vedeți [Sincronizarea cu serverul de raportare](#SetupWizard-synchronization-with-the-reporting-server-and-more) pentru a configura sincronizarea NSClientV3.

### Tidepool

Poate fi folosit ca [server de raportare](../SettingUpAaps/SettingUpTheReportingServer.md).

Vedeți [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

Folosit pentru a **trimite** date, cum ar fi valorile glicemiei și tratamentele, către xDrip+ de pe același telefon. Setările lui conțin și **Trimiteți starea către xDrip+**, un rând de stare cu IOB și COB pe care îl afișează xDrip+ și unele aplicații însoțitoare pentru ceas.

### Open Humans

Vedeți [Open Humans](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Ceas
Monitorizați și controlați **AAPS** de pe un ceas Wear OS. Configurarea ceasului este explicată pe pagina [Ceas inteligent Wear OS](../WearOS/WearOsSmartwatch.md). După ce activați modulul, alegeți opțiunile lui în [Setări > Ceas](#preferences-wear). Folosirea ceasului este explicată pe pagina [Operarea AAPS prin intermediul ceasului inteligent Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### Aplicații tip companion externe

Transmite datele de stare **AAPS** pe telefon, astfel încât alte aplicații instalate pe el să le poată afișa — de exemplu aplicații însoțitoare pentru ceas sau widgeturi. Transmisia include glicemia și tendința, IOB, COB, bazala și bazala temporară, numele profilului, starea buclei, bateria telefonului și a pompei, nivelul rezervorului și progresul bolusului. Activați-o doar dacă o aplicație însoțitoare pe care o folosiți cere aceste date.

Aplicațiile cunoscute care citesc aceste date sunt [WatchDrip+](https://bigdigital.home.blog/) (ceasuri Xiaomi și Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (complicații și widgeturi Wear OS, precum și Android Auto prin GlucoDataAuto) și aplicația G-Watch. Configurarea lor este descrisă pe pagina [Ceasurile inteligente și AAPS](#watches-external-companion-apps). Unele dintre ele folosesc și **Trimiteți starea către xDrip+** din modulul **xDrip** de mai sus, pentru un rând de stare cu IOB și COB.

În versiunile mai vechi, acest modul se numea **Samsung Tizen**, după [aplicația G-Watch pentru ceasurile Samsung Tizen](#Watchfaces-tizen), pentru care a fost creat inițial.

### Garmin

Conexiune la dispozitivul Garmin (Fenix, Edge…)
## Tratamente
Deschideți **meniul** (☰) și selectați [Istoricul tratamentelor](#aaps-screens-treatments) pentru a vedea tratamentele care au fost înregistrate. Dacă doriți să modificați sau să ștergeți o înregistrare (de ex. ați mâncat mai puțini carbohidrați decât vă așteptați), selectați „Eliminați” și introduceți noua valoare (schimbați ora dacă este necesar) prin **Tratamente → Carbohidrați** din bara de navigare de jos (vedeți [Carbohidrați](#screens-bolus-carbs)).

## General

În **AAPS** 4, categoria **General** din **Configurație** conține doar **Autotune**. Celelalte funcții descrise mai jos sunt mereu disponibile și nu mai trebuie activate aici; fiecare paragraf spune unde le găsiți.

![Configurație > General](../images/v4/Configuration/configuration_general.png)

### Privire de ansamblu

[Ecranul principal](#AapsScreens-the-homescreen) al **AAPS** nu mai este un modul și nu are setări proprii în **Configurație**. Opțiunile care erau aici se află acum în **Setări** (pictograma roată dințată): [Afișați notele în dialoguri](#Preferences-show-notes-field-in-treatments-dialogs), [Lumini de stare](#Preferences-status-lights) și [Procentaj bolus](#Preferences-deliver-this-part-of-bolus-wizard-result) folosit de asistentul de bolusare. Opțiunea super bolus din **AAPS** 3.x [nu mai este disponibilă ca setare](#Preferences-advanced-settings-overview) în **AAPS** 4.

(Config-Builder-actions)=
### Acțiuni

Fila Acțiuni din **AAPS** 3.x nu mai există. Butoanele ei se află acum în panoul **Gestionați** — vedeți [Unde a dispărut fila Acțiuni?](#screens-action-tab).

### Automatizare

**Gestionați → Automatizare** vă permite să gestionați [automatizările](../DailyLifeWithAaps/Automations.md), începând cu [Obiectivul 10](#objectives-objective10).

(Config-Builder-sms-communicator)=
### Comunicator SMS
Permite îngrijitorilor să controleze de la distanță anumite funcții ale **AAPS** prin SMS, vedeți [Comenzi prin mesaje SMS](../RemoteFeatures/SMSCommands.md) pentru mai multe informații despre configurare.

### Mâncare
**Gestionați → Mâncare** afișează presetările de alimente definite în baza de date cu alimente din Nightscout; vedeți [Nightscout Readme](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods) pentru mai multe informații despre configurare.

Notă: Înregistrările nu pot fi folosite în calculatorul **AAPS**. (Numai vizualizare)

(Config-Builder-autotune)=
### Autotune

Puteți activa Autotune, vedeți [aici](../AdvancedOptions/Autotune.md).

### Mentenanță

Deschideți **meniul** (☰) și selectați **Mentenanță** pentru a exporta / importa setările și pentru a gestiona fișierele jurnal.

![Ecranul Mentenanță, fișiere jurnal](../images/screens/maintenance.png)

![Ecranul Mentenanță, gestionarea fișierelor](../images/screens/maintenance_2.png)

![Ecranul Mentenanță, gestionarea bazei de date](../images/screens/maintenance_3.png)

### Configurarea Sistemului (Config Builder)

Acum se numește **Configurație**: pagina curentă.