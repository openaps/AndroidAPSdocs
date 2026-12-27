# Glosar

**AAPS** = AndroidAPS este numele aplicației Android.

**AAPSClient** = aplicația urmăritoare pentru îngrijitori. Pe un telefon urmăritor, urmărește **AAPS** al unui utilizator prin site-ul **Nightscout** al acestuia și, după asocierea cu telefonul **AAPS**, îl controlează de la distanță. A nu se confunda cu **NSClient**. Mai multe informații → [Wiki – „Aplicația AAPSClient”](../RemoteFeatures/AapsClient.md) și [Controlul dispozitiv principal ↔ client](#client-master-control).

**Activitate** (Activity) = activitatea insulinei, care reprezintă viteza de scădere a IOB. Vedeți [Wiki – „DIA”](#Config-Builder-insulin-dia) și **BGI** asociat.

**AID** = administrare automată a insulinei (Automated Insulin Delivery). Termenul folosit în general în practica clinică și în cercetare pentru un sistem care ajustează automat administrarea insulinei folosind datele **CGM**. **APS** și **bucla închisă** înseamnă același lucru → vedeți și **OS-AID**.

**APS** = sistem de pancreas artificial (Artificial Pancreas System) → vedeți și **AID**.

**AMA** = Asistent avansat pentru mese (Advanced Meal Assist). Un algoritm care permite **AAPS** să crească mai agresiv bazala utilizatorului după un bolus de masă. Mai multe informații → [Wiki – „Asistent avansat pentru mese (AMA)”](#Open-APS-features-advanced-meal-assist-ama).

**Factor de ajustare** (Adjustment Factor) = folosit în **DynamicISF**; este o valoare setată de utilizator în **Setări**, între 1% și 300%. Acționează ca un multiplicator pentru valoarea **TDD**. Vedeți [Wiki – Factorul de ajustare DynamicISF](#dyn-isf-adjustment-factor)

**Android Auto** = un sistem folosit pentru a găzdui anumite funcții ale unui smartphone Android, inclusiv **AAPS**, pe ecranul unei mașini. Mai multe informații → [Wiki – „Android Auto”](../RemoteFeatures/AndroidAuto.md).

**APK** = pachet de aplicație Android (Android application Package). Un fișier de instalare a unui software. Mai multe informații → [Wiki – „Construirea AAPS”](../SettingUpAaps/BuildingAaps.md).

**Autosens** = calculul sensibilității la insulină într-o fereastră de 24 de ore și una de 8 ore etc. Mai multe informații → [DIABETTECH – **Autosens**](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/).

**Azure** = platformă de cloud computing pentru găzduirea aplicației web **Nightscout** → vedeți și **Nightscout**.

**BAT** = indicator luminos de stare pentru bateria scăzută a pompei, afișat în rândul de stare al ecranului principal **AAPS** → vedeți și **CAN** / **RES** / **SEN**.

**BG** = glicemie (blood glucose).

**BGI** = impactul asupra glicemiei (blood glucose impact). Măsura în care **BG** „ar trebui” să crească sau să scadă doar pe baza activității insulinei.

**Sursă glicemie** (BG source) = o setare AAPS pentru configurarea sursei datelor de glicemie. Vedeți [Wiki – Sursă glicemie](#Config-Builder-bg-source)

**Punte** (Bridge) = un dispozitiv suplimentar care transformă **FGM** în **CGM**.

**BR** = rată bazală (Basal Rate). Cantitatea de insulină dintr-un interval de timp dat, necesară pentru a menține **BG** la un nivel stabil. → vedeți și **IC** / **ISF**.

**BYODA** = Construiește-ți propria aplicație Dexcom. O modalitate de a genera propria aplicație Dexcom a utilizatorului pentru a citi datele senzorului Dexcom G6.

**CAGE** = vârsta canulei (Cannula AGE). Se afișează pe ecranul principal **AAPS** și în Nightscout, pe baza înregistrărilor din careportal ale utilizatorului pentru **Amorsare/Umplere** → vedeți și **Nightscout**.

**CAN** = indicator luminos de stare pentru schimbarea întârziată a canulei, afișat în rândul de stare al ecranului principal **AAPS** → vedeți și **BAT** / **RES** / **SEN**.

**CGM** = monitorizare continuă a glucozei (Continuous Glucose Monitor) → vedeți și **FGM**.

**Buclă închisă** (Closed Loop) = un sistem cu buclă închisă care ajustează automat administrarea bazalei, pe baza algoritmului **AAPS** și a setărilor din **profilul** utilizatorului, fără să ceară aprobarea utilizatorului. Mai multe informații → [Wiki – „buclă închisă”](#KeyAapsFeatures-ClosedLoop) și vedeți și **HCL** / **FCL**.

**COB** = carbohidrați la bord (Carbs On Board). Aceasta este cantitatea de carbohidrați disponibilă în prezent pentru digestia utilizatorului → vedeți și IOB.

**CSF** = factor de sensibilitate la carbohidrați (Carbs Sensitivity Factor). Adică cu cât crește **BG** al utilizatorului pentru 1 g de carbohidrați absorbiți.

**DIA** = Durata de Acțiune a Insulinei (Duration of Insulin Action). Mai multe informații → [Wiki – „DIA”](#Config-Builder-insulin-dia) și vedeți și → [DIABETTECH – „DIA”](https://www.diabettech.com/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/).

**DST** = ora de vară (Daylight Saving Time). Vedeți [Wiki – Schimbarea fusului orar și ora de vară](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md).

**ISF dinamic (sau DynISF)** (Dynamic ISF) = o funcție din **AAPS** care adaptează dinamic factorul de sensibilitate la insulină (**ISF**) pe baza **TDD** și **BG** ale utilizatorului.

**eCarbs** = carbohidrați extinși (extended Carbs). Carbohidrați împărțiți pe mai multe ore (de exemplu pentru a acoperi grăsimile/proteinele), ceea ce permite **AAPS** să distribuie insulina ca pe un bolus extins. Mai multe informații → [Wiki – „Carbohidrați extinși / eCarbs”](../DailyLifeWithAaps/ExtendedCarbs.md)

**FCL** = buclă închisă complet (Full Closed Loop). O buclă care nu necesită nicio intervenție a utilizatorului la mese: fără numărarea carbohidraților și fără bolus de masă. Mai multe informații → [Wiki – „Buclă închisă complet”](../AdvancedOptions/FullClosedLoop.md) și vedeți și **HCL**.

**FGM** = monitorizare flash a glucozei (Flash Glucose Monitor), de exemplu Abbott Freestyle Libre. Mai multe informații → [Wiki – „Sursă glicemie”](#Config-Builder-bg-source) și vedeți și „CGM”.

**git** = un instrument folosit pentru a stoca și a descărca codul sursă **AAPS**.

**GitHub** = un serviciu web care găzduiește codul sursă **AAPS** și controlul versiunilor sale (urmărirea modificărilor fișierelor și coordonarea lucrului asupra lor, mai ales în echipe) și care poate construi și aplicația. Este necesar și pentru actualizările **APK**. Mai multe informații → [Wiki – „actualizarea APK”](../Maintenance/UpdateToNewVersion.md).

**Glimp** = o aplicație pentru colectarea valorilor de la Freestyle Libre.

**HCL (sau buclă închisă hibridă)** (Hybrid Closed Loop) = o buclă care automatizează administrarea insulinei între mese, dar care cere în continuare utilizatorului să facă bolus pentru mese. Aproape fiecare sistem folosit zilnic, inclusiv **AAPS**, este o buclă închisă hibridă → vedeți și **FCL** / **Buclă închisă**.

**IC (I:C, ICR, CR, raport carbohidrați)** = raport insulină carbohidrați (Insulin to Carb ratio). Rețineți că, în mod convențional, se exprimă în g/U, deși acronimul sugerează inversul.

**IOB** = insulină activă (Insulin On Board). Insulina activă în corpul utilizatorului. Vedeți [Wiki – Insulină activă](#aaps-screens-iob)

**ISF** = factor de sensibilitate la insulină (Insulin Sensitivity Factor). Scăderea așteptată a BG ca urmare a unei unități de insulină. Unitatea este mg/dL/U sau mmol/l/U. Acestea nu sunt echivalente fără o conversie!

**Keystore (sau JKS)** = un Java Key Store, adică un fișier criptat în care sunt stocate certificatele și cheile personale de dezvoltator, necesare pentru construirea (și reconstruirea) **AAPS**.

**LGS** = suspendare la glicemie scăzută (Low Glucose Suspend). Vedeți [Wiki – Suspendare la glicemie scăzută](#KeyAapsFeatures-LGS)

**LineageOS** = sistem de operare gratuit și open-source pentru smartphone-uri etc. Când folosiți Accu-Chek Combo, vedeți [Wiki – pompa Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md).

**Fișiere jurnal** (Log files) = înregistrările **AAPS** despre acțiunile utilizatorului (utile pentru depanare și remedierea erorilor). Mai multe informații → [Wiki – „Accesarea fișierelor de jurnal”](../GettingHelp/AccessingLogFiles.md).

**maxIOB** = IOB total maxim (maximum total IOB). Este o funcție de siguranță și împiedică **AAPS** să administreze insulină peste setările utilizatorului. Mai multe informații → [Wiki – „IOB total maxim pe care OpenAPS nu îl poate depăși”](#Open-APS-features-maximum-total-iob-openaps-cant-go-over).

**min_5m_carbimpact** = funcție de siguranță: un calcul al ritmului implicit de scădere a carbohidraților atunci când absorbția carbohidraților nu poate fi stabilită pe baza reacțiilor glicemiei utilizatorului. Mai multe informații → [Wiki – „min_5m_carbimpact”](#Preferences-min_5m_carbimpact).

**Nightscout** = proiect open source pentru accesarea și raportarea datelor **CGM**. Este centrul de date pentru datele **AAPS** ale utilizatorului și poate genera rapoarte pentru vizualizarea datelor istorice **Nightscout**, precum HbA1c estimat, timpul în interval sau căutarea tiparelor în date printr-un grafic de percentile etc.

**Nightscout** → vedeți și **Nightscout Reporter**. Este deosebit de util pentru părinții care urmăresc gestionarea diabetului copilului lor.

**Nightscout Reporter Tool** = un instrument care generează rapoarte PDF din datele aplicației web Nightscout. Vedeți „Nightscout Reporter”, „NS Reporter” pe Facebook.

**NSClient** (**NSClientV3**) = plugin-ul **AAPS** care sincronizează datele cu **Nightscout** (**Configurație** → **Comunicare**). Nu este același lucru cu **AAPSClient**, aplicația urmăritoare. Mai multe informații → [Wiki – „NSClient”](#Preferences-nsclient).

**OpenAPS** = Open Artificial Pancreas System (sistem deschis de pancreas artificial), proiectul predecesor și baza AAPS.

**Sistem cu buclă deschisă** (Open Loop system) = o funcție **AAPS** care recomandă ajustări, pe care utilizatorul trebuie să le efectueze manual în **AAPS**. Mai multe informații → [Wiki – „Buclă deschisă”](#KeyAapsFeatures-OpenLoop).

**Oref0 / Oref1** = detectarea sensibilității și „implementarea designului de referință, versiunea 0/1” (reference design implementation version 0/1). Este algoritmul principal din spatele OpenAPS. Mai multe informații → [Wiki – „detectarea sensibilității”](../DailyLifeWithAaps/SensitivityDetectionAndCob.md).

**OS-AID** = administrare automată a insulinei open-source (Open-Source Automated Insulin Delivery). Un sistem **AID** construit din software open-source, precum **AAPS**, **OpenAPS**, Loop sau Trio. Aceste sisteme nu sunt aprobate oficial de autoritățile din domeniul sănătății (FDA, NHS etc.) → vedeți și **AID**.

**Timp de vârf** (Peak time) = momentul efectului maxim al insulinei administrate. Mai multe informații → [Wiki – „Durata de acțiune a insulinei (DIA) și vârful”](#Config-Builder-insulin-dia).

**PH** = istoricul pompei (Pump History). Acesta poate fi accesat în istoricul tratamentelor **AAPS**: deschideți **meniul** (☰) din stânga sus a ecranului principal și selectați **Tratamente**.

**Predicții** (Predictions) = predicții ale **BG** în viitor, pe baza unor calcule diferite. Mai multe informații → [Wiki – „liniile de predicție”](#aaps-screens-prediction-lines).

**Profil** (Profile) = setările de bază ale tratamentului utilizatorului (rata bazală, **DIA**, **IC**, **ISF**, ținta **BG**). **AAPS** folosește numai profilurile create în **AAPS** (**Gestionați** → **Profil**). **Profilurile** editate în **Nightscout** nu sunt folosite. Mai multe informații → [Wiki – „Profilul dumneavoastră AAPS”](../SettingUpAaps/YourAapsProfile.md).

**Schimbare de profil** (Profile switch) = schimbarea (temporară) a **profilului** utilizatorului cu un alt **profil** salvat în **AAPS**.

**Procentaj profil** (Profile Percentage) = o creștere sau o scădere procentuală (temporară) aplicată **profilului** utilizatorului pentru o perioadă selectată.

**RES** = indicator luminos de stare pentru schimbarea întârziată a rezervorului, afișat în rândul de stare al ecranului principal **AAPS** → vedeți și **BAT** / **CAN** / **SEN**.

**RileyLink** = dispozitiv hardware open source care face legătura între Bluetooth Low Energy (BLE) și comunicarea wireless la 916 MHz (folosită de pompele Medtronic vechi) sau la 433 MHz (folosită de pompele Omnipod Eros).

**SAGE** = vârsta senzorului (sensor age). Se afișează pe ecranul principal **AAPS** și în **Nightscout**, pe baza înregistrărilor din careportal ale utilizatorului pentru **Inserare senzor** → vedeți și **Nightscout**.

**SEN** = indicator luminos de stare pentru schimbarea întârziată a senzorului, afișat în rândul de stare al ecranului principal **AAPS** → vedeți și **BAT** / **CAN** / **RES**.

**Detectare sensibilitate** (Sensitivity detection) = calculul sensibilității la insulină ca urmare a exercițiilor fizice, a hormonilor etc. Vedeți și → [DIABETTECH – „Autosens”](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/).

**Zgomot al senzorului** (Sensor noise) = termen folosit pentru a descrie citirile instabile ale **CGM**, care duc la valori **BG** „săritoare”. Mai multe informații → [Wiki – „Netezirea datelor de glicemie”](../CompatibleCgms/SmoothingBloodGlucoseData.md).

**SMB** = Super Micro Bolus. O funcție **AAPS** pentru administrarea mai rapidă a insulinei, în scopul ajustării **BG**. Mai multe informații → [Wiki – „**SMB**”](#Open-APS-features-super-micro-bolus-smb) și vedeți și **UAM**.

**Super bolus** = mutarea insulinei bazale în insulină de bolus pentru o ajustare mai rapidă a **BG**.

**TBB** = bazala de bază totală (total base basal; suma ratei bazale într-un interval de 24 de ore) → vedeți și **TBR** / **TDD**.

**TBR** = rată bazală temporară (temporary basal rate) → vedeți și **TBB** / **TDD**.

**TDD** = doza zilnică totală (total daily dose; bolus + bazală pe zi) → vedeți și **TBB** / **TBR**.

**TT** = țintă temporară (temporary target): creșterea sau scăderea temporară a țintei (intervalului) de **glicemie** a utilizatorului, de exemplu pentru masă sau pentru activități sportive. Mai multe informații → [Wiki – „Ținte temporare”](../DailyLifeWithAaps/TempTargets.md).

**UAM** = mese neanunțate (unannounced meals). Detectarea unei creșteri semnificative a nivelurilor **BG** din cauza meselor, a adrenalinei sau a altor influențe și încercarea de a o corecta. Mai multe informații → [Wiki – „UAM”](#enable-uam) și vedeți și **SMB**.

**Pompă virtuală** (Virtual pump) = o funcție **AAPS** care permite utilizatorului să încerce funcțiile **AAPS** sau permite persoanelor cu diabet (PWD) al căror model de pompă nu are driver **AAPS** să folosească **AAPS** ca buclă deschisă → vedeți și **Buclă deschisă**.

**Imagine de fundal** (Wallpaper) = imaginea de fundal **AAPS**, vedeți pagina Telefoane.

**xDrip** = software open source pentru citirea sistemelor **CGM**.

**Bazală temporară zero** (Zero-temp) = rată bazală temporară de 0% (fără administrare de insulină bazală).

→ vedeți și [documentația OpenAPS](https://openaps.readthedocs.io/en/latest/docs/Resources/glossary.html)