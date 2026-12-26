(for-clinicians-a-general-introduction-and-guide-to-aaps)=

# Pentru medici: o introducere și un ghid pentru AAPS

```{note}
Această pagină este o introducere generală pentru medici. A fost revizuită ultima dată în iunie 2026. AAPS se dezvoltă continuu, așa că pentru cele mai exacte și actualizate detalii consultați întotdeauna [documentația principală AAPS](../index.md).
```

Această pagină este destinată medicilor care și-au exprimat interesul pentru tehnologia open source de pancreas artificial, cum ar fi AAPS, sau pacienților care doresc să împărtășească astfel de informații medicilor lor.

Acest ghid conține informații generale despre bucla închisă DIY și, în special, despre modul în care funcționează AAPS. Pentru mai multe detalii despre toate aceste subiecte, consultați [documentația completă AAPS online](../index.md). Dacă aveți întrebări, rugați-vă pacientul să vă ofere mai multe detalii sau adresați-vă oricând comunității cu întrebarea dumneavoastră. (Dacă nu folosiți rețelele sociale (de exemplu [Twitter](https://twitter.com/kozakmilos) sau Facebook), puteți trimite un e-mail la developers@aaps.app). [Aici puteți găsi și unele dintre cele mai recente studii și date despre rezultate](https://openaps.org/outcomes/).

## Pașii pentru construirea unei bucle închise DIY:

Pentru a începe să folosiți AAPS, trebuie parcurși următorii pași:

* Găsiți o [pompă compatibilă](../Getting-Started/CompatiblePumps.md), un [dispozitiv Android compatibil](../Getting-Started/Phones.md) și o [sursă CGM compatibilă](../Getting-Started/CompatiblesCgms.md).
* [Descărcarea codului sursă AAPS și construirea software-ului](../SettingUpAaps/BuildingAaps.md).
* [Configurarea software-ului pentru a comunica cu dispozitivele pentru diabet și stabilirea setărilor și a preferințelor de siguranță](../SettingUpAaps/SetupWizard.md).

## Cum funcționează o buclă închisă DIY

Fără un sistem de buclă închisă, o persoană cu diabet adună date de la pompă și de la CGM, decide ce să facă și acționează.

Cu administrarea automată de insulină, sistemul face același lucru: adună date de la pompă, de la CGM și din ce introduce utilizatorul, folosește aceste informații pentru a face calculele și a decide cu cât mai multă sau mai puțină insulină este necesară (peste sau sub rata bazală de bază) și folosește rate bazale temporare pentru a face ajustările necesare, astfel încât glicemia să rămână sau să ajungă în cele din urmă în intervalul țintă.

Dacă dispozitivul pe care rulează AAPS se strică sau iese din raza de acțiune a pompei, după ce se termină ultima rată bazală temporară, pompa revine la funcționarea ca pompă standard, cu ratele bazale preprogramate.

## Cum se colectează datele:

Cu AAPS, un dispozitiv Android rulează o aplicație specială care face calculele, iar dispozitivul comunică prin Bluetooth cu o pompă compatibilă. AAPS poate comunica cu alte dispozitive și cu cloud-ul prin Wi-Fi sau date mobile pentru a colecta informații suplimentare și pentru a informa pacientul, îngrijitorii și persoanele apropiate despre ce face și de ce.

Dispozitivul Android trebuie:

* să comunice cu pompa și să citească istoricul - câtă insulină a fost administrată
* să comunice cu CGM (direct sau prin cloud) - pentru a vedea ce face sau ce a făcut glicemia

După ce dispozitivul a colectat aceste date, algoritmul rulează și ia decizii pe baza setărilor (ISF, raportul insulină/carbohidrați, DIA, țintă etc.). Dacă este necesar, trimite apoi comenzi către pompă pentru a modifica rata de administrare a insulinei.

De asemenea, va aduna orice informații despre bolusuri, consumul de carbohidrați și ajustările temporare ale țintei de la pompă și din ce introduce utilizatorul (în AAPS sau pe un telefon urmăritor asociat), pentru a le folosi la calculul ratelor de administrare a insulinei.

## Cum știe ce să facă?

Software-ul open source este conceput pentru a face ca dispozitivul să poată face ușor munca pe care oamenii o făceau înainte (în modul manual) pentru a calcula cum ar trebui ajustată administrarea insulinei. Mai întâi colectează datele de la toate dispozitivele auxiliare și din cloud, pregătește datele și face calculele, face predicții despre cum va evolua glicemia în orele următoare în diferite scenarii și calculează ajustările necesare pentru ca glicemia să rămână în intervalul țintă sau să revină în acesta. Apoi trimite pompei ajustările necesare. Apoi citește din nou datele și repetă procesul continuu.

Deoarece cel mai important parametru de intrare este nivelul glicemiei venit de la CGM, este important să existe date CGM de înaltă calitate.

AAPS este conceput să urmărească în mod transparent toate datele de intrare pe care le colectează, recomandarea rezultată și orice acțiune întreprinsă. Astfel, este ușor să răspundeți oricând la întrebarea „de ce face X?” consultând jurnalele.

## Exemple de luare a deciziilor de către algoritmul AAPS:

AAPS folosește același algoritm de bază și același set de funcții ca OpenAPS. Algoritmul face mai multe predicții (pe baza setărilor și a situației), reprezentând diferite scenarii despre ce s-ar putea întâmpla în viitor. În Nightscout, acestea sunt afișate ca „linii violet”. AAPS folosește culori diferite pentru a separa aceste [linii de predicție](#aaps-screens-prediction-lines). În jurnale, algoritmul descrie care dintre aceste predicții și care interval de timp determină acțiunile necesare.

### Iată exemple de linii violet de predicție și cum ar putea acestea să difere:

![Exemple de linii violet de predicție](../images/Prediction_lines.jpg)

(clinicianguide-dosing-scenarios)=

### Aici sunt exemple de intervale de timp diferite care influențează ajustările necesare pentru administrarea insulinei:

### Scenariul 1 – Bazală temporară zero pentru siguranță

În acest exemplu, glicemia crește pe termen scurt, dar este prognozată să scadă pe un interval de timp mai lung. De fapt, se prevede că va coborî sub țintă *și* sub pragul de siguranță. Pentru siguranță, pentru a preveni hipoglicemia, AAPS va emite o bazală temporară zero (zero temp, rată bazală temporară de 0%) până când eventualBG (în orice interval de timp) este peste prag.

![Scenariu de dozare 1](../images/Dosing_scenario_1.jpg)

### Scenariul 2 – Bazală temporară zero pentru siguranță

În acest exemplu, se prevede că glicemia va scădea pe termen scurt, dar va ajunge în cele din urmă peste țintă. Totuși, deoarece hipoglicemia pe termen scurt se află de fapt sub pragul de siguranță, AAPS va emite o bazală temporară zero până când nu mai există niciun punct al liniei de predicție sub prag.

![Scenariu de dozare 2](../images/Dosing_scenario_2.jpg)

### Scenariul 3 - Este necesară mai multă insulină

În acest exemplu, o predicție pe termen scurt arată o scădere sub țintă. Totuși, nu se prevede că va coborî sub pragul de siguranță. Glicemia finală este peste țintă. Prin urmare, AAPS nu va adăuga insulină care ar contribui la o hipoglicemie pe termen scurt (adică insulină care ar face ca predicția să scadă sub prag). Apoi va evalua adăugarea de insulină pentru a aduce cel mai scăzut nivel al glicemiei finale prognozate la țintă, atunci când este sigur să se facă acest lucru. *(În funcție de setări și de cantitatea și momentul insulinei necesare, această insulină poate fi administrată prin bazale temporare sau prin SMB (super micro bolusuri)).*

![Scenariu de dozare 3](../images/Dosing_scenario_3.jpg)

### Scenariul 4 – Bazală temporară redusă pentru siguranță

În acest exemplu, AAPS vede că glicemia crește mult peste țintă. Totuși, din cauza momentului în care acționează insulina, în organism există deja suficientă insulină pentru a aduce în cele din urmă glicemia în interval. De fapt, se prevede că glicemia va ajunge în cele din urmă sub țintă. De aceea, AAPS nu va administra insulină suplimentară, pentru a nu contribui la o hipoglicemie pe un interval de timp mai lung. Deși glicemia este mare sau în creștere, aici este probabilă o rată bazală temporară mică.

![Scenariu de dozare 4](../images/Dosing_scenario_4.jpg)

## Optimizarea setărilor și efectuarea de modificări

Ca medic care poate nu are experiență cu AAPS sau cu buclele închise DIY, vi se poate părea dificil să ajutați pacientul să-și optimizeze setările sau să facă modificări pentru a-și îmbunătăți rezultatele. În comunitate avem mai multe instrumente și [ghiduri](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/optimize-your-settings.html) care îi ajută pe pacienți să facă ajustări mici, testate, pentru a-și îmbunătăți setările.

Cel mai important lucru pe care îl pot face pacienții este să facă o singură modificare o dată și să observe efectul timp de 2-3 zile înainte de a alege să schimbe sau să modifice o altă setare (cu excepția cazului în care este evident o modificare proastă care înrăutățește lucrurile; în acest caz trebuie să revină imediat la setarea anterioară). Tendința umană este de a regla toate butoanele și de a schimba totul deodată; dar dacă o persoană face așa, poate ajunge cu setări și mai puțin optime pe viitor și îi poate fi greu să revină la o stare bună cunoscută.

Unul dintre cele mai eficiente instrumente pentru modificarea setărilor este un instrument de calcul automat pentru ratele bazale, ISF și raportul insulină/carbohidrați. Aceasta se numește „[Autotune](#autotune-how-autotune-calculates-adjustments)”. Este proiectat să permită datelor să vă ghideze pe dumneavoastră sau pe pacientul dumneavoastră în modificări treptate ale setărilor. Cea mai bună practică în comunitate este să se ruleze (sau să se consulte) mai întâi rapoartele Autotune, înainte de a încerca ajustări manuale ale setărilor. Autotune este integrat în AAPS ca modul (**Configurație** → **General** → **Autotune**); consultați [Autotune](../AdvancedOptions/Autotune.md). Poate fi rulat la cerere sau automat. Deoarece acești parametri sunt o condiție prealabilă atât pentru administrarea standard a insulinei cu pompa, cât și pentru administrarea în buclă închisă, discutarea rezultatelor Autotune și ajustarea acestor parametri ar fi legătura naturală cu medicul.

În plus, comportamentul uman (învățat din modul manual al diabetului) influențează adesea rezultatele, chiar și cu o buclă închisă DIY. De exemplu, dacă se prevede că glicemia va scădea și AAPS reduce insulina pe parcursul scăderii, poate fi nevoie doar de o cantitate mică de carbohidrați (de exemplu 3-4 g) pentru a ridica glicemia de la 70 mg/dL (3,9 mmol/L). Totuși, în multe cazuri, o persoană poate alege să trateze cu mult mai mulți carbohidrați (de exemplu, respectând regula 15), ceea ce va provoca o creștere mai rapidă a glicemiei, atât din cauza glucozei în plus, cât și pentru că insulina fusese redusă în intervalul de dinaintea hipoglicemiei.

## OpenAPS

**Acest ghid a fost adaptat după [The clinician's guide to OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Resources/clinician-guide-to-OpenAPS.html).** OpenAPS este un sistem dezvoltat pentru a rula pe un mic computer portabil (numit în general „rig”). AAPS folosește multe dintre tehnicile implementate în OpenAPS și are în comun o mare parte din logică și algoritmi, motiv pentru care acest ghid este foarte asemănător cu ghidul original. O mare parte din informațiile despre OpenAPS pot fi adaptate ușor pentru AAPS, diferența principală fiind platforma hardware pe care rulează fiecare software.

## Rezumat

Aceasta este o prezentare generală a modului în care funcționează AAPS. Pentru mai multe detalii, întrebați-vă pacientul, adresați-vă comunității sau citiți documentația completă AAPS disponibilă online.

Lecturi suplimentare recomandate:

* [Documentația completă AAPS](../index.md)
* [OpenAPS Reference Design](https://OpenAPS.org/reference-design/), care explică modul în care OpenAPS este conceput pentru siguranță: https://openaps.org/reference-design/
* Documentația [completă OpenAPS](https://openaps.readthedocs.io/en/latest/index.html) 
  * Consultați [cum transformă AAPS predicțiile într-o decizie de dozare](#aaps-screens-how-predictions-become-a-dosing-decision) în această documentație sau [documentația determine-basal a OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html#understanding-the-determine-basal-logic) pentru algoritmul de bază, cu toate detaliile tehnice