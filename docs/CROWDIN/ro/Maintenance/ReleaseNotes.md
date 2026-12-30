
# Note de lansare

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Urmați instrucțiunile din [manualul de actualizare](UpdateToNewVersion.md) pentru a actualiza la o versiune nouă. Secțiunea de depanare tratează și cele mai frecvente dificultăți întâlnite la actualizarea **AAPS**, din pagina manualului de actualizare.

```{admonition} Upgrading from AAPS v3?
:class: tip
Consultați [Ce s-a schimbat în AAPS v4](V4Changes.md) pentru modificările importante de comportament: funcții care au fost mutate, redenumite sau eliminate.
```

Veți primi o notificare ca aceasta când este disponibilă o actualizare nouă:

![Informații despre actualizare](../images/AAPS_LoopDisable90days.png)

Dacă nu actualizați până la data expirării, **AAPS** va trece în buclă deschisă.

Consultați [Sfârșitul duratei de viață](EndOfLife.md) pentru datele de încheiere a versiunilor AAPS.

**Nu ignorați notificarea.** Versiunile noi de **AAPS** aduc corecturi importante de siguranță. De aceea, fiecare utilizator **AAPS** trebuie să actualizeze cât mai curând la ultima versiune. Acesta este un efort de a îmbunătăți siguranța fiecărui utilizator **AAPS** și a comunității DIY. Vă mulțumim pentru înțelegere.

(maintenance-android-version-aaps-version)=

## Versiunea Android și versiunea AAPS

Dacă telefonul dumneavoastră folosește o versiune Android mai veche decât Android 12, nu veți putea folosi AAPS v3.4 și versiunile ulterioare, deoarece acestea necesită cel puțin Android 12.

Pentru a permite utilizatorilor cu Android mai vechi să folosească o versiune mai veche de AAPS, au fost publicate versiuni noi care schimbă doar verificarea versiunii. Nu sunt incluse alte îmbunătățiri.

Găsiți versiunea dumneavoastră de Android în tabelul de mai jos și folosiți versiunea **AAPS** corespunzătoare. Codul este descărcat de la <https://github.com/nightscout/AndroidAPS> folosind ramura indicată.

| Versiunea dumneavoastră de Android | Versiunea AAPS de folosit | Ramura de descărcat                                              |
| ---------------------------------- | ------------------------- | ---------------------------------------------------------------- |
| Android 12 și mai nou              | Ultima versiune           | [master](https://github.com/nightscout/AndroidAPS) (implicit)    |
| Android 11                         | **3.3.2.1**               | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10                      | **3.2.0.4**               | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8                          | **2.8.2.1**               | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7                          | **2.6.2**                 | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## Versiunea WearOS

- AAPS necesită WearOS 3.0, 3.2 sau 3.5 (Android 11, API level 30) sau mai nou. Ceasurile WearOS 2 nu sunt acceptate.

```{tip}
WearOS 5, API level 34 (Android 14) are [limitări](#BuildingAapsWearOs-WearOS5).
```

Versiunile cu titlu sunt ultima lansare pentru fiecare versiune de Android (vedeți tabelul de mai sus). Celelalte lansări urmează între ele, cu notele lor sau cu un link către acestea pe GitHub.

(latestrelease)=

(version402)=

## Versiunea 4.0.2

Data lansării: XX-12-2026

4.0.2 schimbă modul în care telefonul principal folosește Nightscout. Vă rugăm să citiți [Telefonul principal doar încarcă în Nightscout](#v4changes-nightscout-upload-only) înainte de a actualiza.

Versiunea 4.0.2 are nevoie de **Nightscout 15.0.9** sau mai nou. Actualizați mai întâi Nightscout, vedeți [Alimentele sunt partajate prin Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
Telefonul principal nu mai preia tratamente, ținte temporare, schimbări de profil sau schimbări ale modului de funcționare care au fost introduse pe site-ul Nightscout sau în alte aplicații. Pentru a face modificări de pe alt telefon, folosiți un [AAPSClient](../RemoteFeatures/ClientMasterControl.md) asociat și activați **Permiteți controlul clientului** pe telefonul principal.
```

**Noutăți**

- Wear OS 6 @olorinmaia @t1dude:
  - [Cadran cu prezentare generală](#wearos-overview-watchface): un cadran simplu care arată ca prezentarea generală de pe telefon
  - Cadranele sunt carduri cu o previzualizare pe ecranul **Ceas** de pe telefon ([cadranul pe care îl instalează AAPS](#wearos-aaps-v4-watchface))
  - Complicație nouă **Rezervor** ([Complicații](#Watchfaces-complications))
  - Complicația **Țintă** poate fi o [bară laterală](#wearos-overview-watchface-side-bars) a cadranului cu prezentare generală, cu timpul rămas al unei ținte temporare
- Wear OS: un [selector Țintă temporară](#WearOsSmartwatch-temp-target-picker) cu toate presetările de pe telefon, inclusiv cele create de dumneavoastră. Panoul Țintă temporară poate afișa propriile dumneavoastră presetări @olorinmaia

**Schimbat**

- Nightscout @MilosKozak:
  - Telefonul principal încarcă întotdeauna toate datele sale, inclusiv glicemia. Setările pentru încărcare, pentru primirea datelor din Nightscout și pentru websockets sunt eliminate ([Preferințe](#Preferences-nsclient-synchronization))
  - Telefonul principal preia din Nightscout numai glicemia (când Nightscout este sursa de glicemie), lista de mâncare și datele unei sincronizări complete. Ceea ce se numea mod securizat este acum întotdeauna activ ([Ce preia dispozitivul principal din Nightscout](#client-master-control-hardened-mode))
  - **Permiteți controlul clientului** este dezactivat în mod implicit, și în Modul simplu. Se află în **Gestionați → Clienți autorizați** și în setările NSClient. Un telefon principal cu clienți asociați îl păstrează activat
  - Telefonul principal păstrează un websocket deschis numai cât timp controlul clientului este activat sau Nightscout este sursa de glicemie; altfel verifică Nightscout la fiecare 5 minute
  - Sincronizarea completă preia numai datele pe care le-a scris un dispozitiv principal AAPS. Fișierul `full_sync_all` din `AAPS/extra` face ca o singură sincronizare completă să preia totul ([Depanare NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - O notificare explică schimbarea o singură dată după actualizare, pe telefonul principal și în AAPSClient
  - Este necesar Nightscout 15.0.9 sau mai nou. Cu un Nightscout mai vechi, AAPS afișează un avertisment ([Alimentele sunt partajate prin Nightscout](#v4changes-food-sync))
- Alimente @MilosKozak:
  - Un aliment adăugat sau modificat în Nightscout ajunge în AAPS fără Sincronizare completă (#5675)
  - Telefonul principal încarcă în Nightscout modificările sale de alimente. Un AAPSClient asociat, cu rolul Îngrijitor, modifică alimentele prin telefonul principal ([Alimentele sunt partajate prin Nightscout](#v4changes-food-sync))
- [Scenarii](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - Ținta temporară și profilul aparțin scenariului care rulează: ele nu pot fi schimbate în afara scenariului, cu excepția unei ținte temporare Hipo ([Ce nu puteți schimba cât timp rulează un scenariu](#scenes-locks))
  - Scenariul care rulează poate fi schimbat cât timp rulează; procentajul lui de profil se schimbă în pași de 5 ([Schimbarea scenariului care rulează](#scenes-change-running))
  - Cardul **În desfășurare** pornește un scenariu din valori pe care le setați pentru o vreme, fără să îl salveze în lista dumneavoastră de scenarii ([Scenariul În desfășurare](#scenes-ongoing))
  - Un scenariu își păstrează propria valoare a țintei. **Încărcați ținta de la** copiază ținta unei presetări de țintă temporară
- [Automatizare](../DailyLifeWithAaps/Automations.md): acțiune nouă **Opriți scenariul** @olorinmaia
- Ecranul principal @MilosKozak:
  - Bloc de stare nou: modul de funcționare este desenat în jurul cercului glicemiei, iar etichetele arată ce face bucla cu insulina acum și sensibilitatea în cuvinte ([Blocul de stare](#aaps-screens-profile--target))
  - Bara de sus se ascunde în orice aspect al ecranului. Un buton de meniu și un buton de setări rămân lângă pastila de profil
  - [Widgeturile](../DailyLifeWithAaps/Widgets.md) **Widget AAPS** și **Cerc glicemie AAPS** arată ca blocul de stare al ecranului principal
- [Configurație](#configuration-v4): un card pentru fiecare categorie. O apăsare pe un modul îl deschide, butonul de schimbare îl schimbă @MilosKozak
- Setări: un banner anunță când Modul simplu ascunde setări ([Modul simplu](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - AAPS verifică numărul de serie și firmware-ul pompei la asociere
  - Sunt oferite numai vitezele de bolus 1,5 U/min și 3 U/min: la o viteză mai mare, pompa administrează doar o parte din bolus. O viteză mai mare aleasă înainte este setată la 3 U/min (#5869)
  - O schimbare de rezervor sau de baterie cu setul de infuzie vechi are un pas pentru evacuarea aerului, înainte ca pompa să fie pusă înapoi pe placa de bază (#5854)
  - Automatizările pentru nivelul scăzut al rezervorului nu mai rulează la pornirea aplicației, cât timp nivelul nu este încă cunoscut (#5768)
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - Insulina maximă pe oră și insulina maximă zilnică sunt în unități de insulină, și cu o insulină concentrată. Înainte, cu U200, pompa se oprea la dublul valorii
  - Asistentul de schimbare a pompei trece la insulina aleasă la pasul pentru insulină, înainte de amorsare
  - O pompă care oprește singură administrarea de insulină în timpul activării este activată, iar ultimul ecran spune de ce s-a oprit
- Exportul setărilor prin [Automatizare](../DailyLifeWithAaps/Automations.md): acțiunea așteaptă încărcarea în cloud și eșuează când un loc ales eșuează @MilosKozak
- Ajutor de profil: o vârstă peste 18 ani primește profilul pentru vârsta de 18 ani (#5689) @MilosKozak

**Contribuitori**

@MilosKozak @olorinmaia @Philoul @t1dude

Lista completă a modificărilor: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Versiunea 4.0.1

Data lansării: 30-11-2026

4.0.1 este în principal o versiune de corecții pentru 4.0.0. Vă rugăm să actualizați.

**Noutăți**

- [Ecranul principal](#the-homescreen): un design mai liniștit. Glicemia rămâne sus, bazala, SMB-urile și tratamentele sunt desenate pe graficul glicemiei, linii mai discrete și o grilă punctată @MilosKozak
- [Căutare globală](../DailyLifeWithAaps/GlobalSearch.md): căutări recente, fiecare poate fi ștearsă @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (în afara SUA) prin Cititor notificări @BernhardRo
- xDrip: sursa Libre 3 este recunoscută ca Libre 3 @ahaarrestad
- [Statistici](../Maintenance/Reviewing.md): eA1c și GMI și în mmol/mol; PGR folosește formula din articolul științific @MilosKozak
- Pompe: o pompă care nu mai răspunde poate fi eliminată @MilosKozak
- DanaR: opțiune pentru rezervor aproape gol @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Amorsare/Umplere a revenit @MilosKozak
- [Scenarii](../DailyLifeWithAaps/Scenes.md): țintă temporară în șablonul Somn @MilosKozak
- Limba: a fost adăugată ebraica @MilosKozak

**Corecții**

- Pompe @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: un bolus, o bazală temporară sau un bolus extins al cărui răspuns s-a pierdut este verificat pe pompă, iar un bolus oprit numără doar ce a fost administrat
  - Dana RS/i: asocierea nu mai eșuează din cauza unei asocieri vechi sau a unui al doilea răspuns la verificarea pompei
  - Omnipod DASH: un bolus de 16,15 U nu mai este refuzat
  - Scrierea profilului: o scriere pe care pompa nu a făcut-o nu este raportată ca făcută
  - [Schimbarea insulinei](../AdvancedOptions/InsulinConcentration.md): alarmă și nicio doză până când pompa are noua concentrație
  - Combo: fiecare blocare după o eroare a pompei se termină după expirarea timpului ei
- [Carelevo](../CompatiblePumps/CareLevo.md): ghidul de umplere cu insulină folosește 1 mL, ca în aplicația oficială @Kisu-Choi
- Buclă și calcul @MilosKozak:
  - [ISF dinamic](../DailyLifeWithAaps/DynamicISF.md): un TDD de 0 nu mai oprește bucla
  - O eroare într-un pas al graficului sau în jurnalul AMA nu mai face să fie sărită rularea buclei
  - AutoISF: Raportul de administrare SMB în funcție de intervalul glicemic este afișat în unitatea profilului
  - Autotune: corecții pentru bolusuri extinse, zile fără glicemie și puncte ISF fără insulină activă
- Nightscout și clienți @MilosKozak:
  - Un tratament greșit nu mai oprește sincronizarea, iar duratele „fără sfârșit” se păstrează
  - Un spațiu în adresa Nightscout nu mai blochează aplicația
  - Un AAPSClient actualizat păstrează DIA al înregistrărilor sale
  - Un client care a încetat să încarce date nu mai afișează ultimul său nivel al bateriei
  - Rezervorul poate fi „necunoscut”, în loc de 0, în Nightscout, pe ceas și în automatizare
- Protecție și setări @MilosKozak:
  - O singură solicitare pentru toate cererile, parola principală funcționează întotdeauna, amprenta este cerută din nou când sistemul a oprit-o
  - Stocarea setărilor: scrieri mai sigure și gestionare mai sigură a Keystore
  - Comutarea unui modul cere parola pentru setări, și din căutare (vedeți [Configurație](../SettingUpAaps/ConfigBuilder.md))
  - Comunicator SMS rămâne activat după o actualizare de la 3.x
  - Import: insulina dintr-o copie de rezervă 3.x este adăugată în lista de insuline
- Notificări: sunetul se oprește când o alarmă urgentă fără acțiuni este îndepărtată prin glisare @jbr7rr
- Automatizare: o condiție nouă de glicemie pornește de la cea mai mică valoare, iar o alegere în editorul de declanșatoare este afișată imediat @sashasochka @olorinmaia
- Grafice: graficele de sub glicemie urmează zoomul graficului glicemiei și când istoricul este scurt @olorinmaia; cea mai nouă citire nu mai lipsește @MilosKozak
- Selectorul de loc: numele locurilor sunt traduse @olorinmaia
- Ecranul principal: culorile nivelurilor de stare, butoane de introducere cu derulare, textul din Samsung Now bar @premnirmal
- Fără clipire albă între ecrane @mcnelson
- Mâncare NS: o valoare zecimală nu mai face să se piardă toată lista de mâncare @Philoul
- Limbi scrise de la dreapta la stânga: graficele rămân de la stânga la dreapta, delta își păstrează semnul în față @MilosKozak
- Valorile glicemiei sunt rotunjite, nu trunchiate @MilosKozak
- Multe corecții mai mici pe ecrane: ferestre scunde, nume lungi, mod peisaj, temă luminoasă @MilosKozak
- Traduceri: mulțumiri tuturor traducătorilor de pe Crowdin

**Contribuitori**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Lista completă a modificărilor: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Versiunea 4.0.0**

Data lansării: 31-10-2026

**Funcții noi**

- Interfață nouă: aplicația de pe telefon a fost reconstruită în Jetpack Compose @MilosKozak
- [Căutare globală](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Migrare la Kotlin Multiplatform, client pentru desktop Windows, Mac, Linux și pentru iOS @MilosKozak
- [Scenarii](../DailyLifeWithAaps/Scenes.md): salvați un set de acțiuni și rulați-le împreună @MilosKozak
- [Controlul dispozitiv principal ↔ client](../RemoteFeatures/ClientMasterControl.md): trimiteți comenzi de pe un telefon client către dispozitivul principal @MilosKozak
  - [Roluri pentru clienți](#client-master-control-roles): Doar citire, Mese, Îngrijitor sau Administrator pentru fiecare client @MilosKozak
  - [Mod securizat](#client-master-control-hardened-mode): cu controlul clientului activat, dispozitivul principal acceptă modificări doar de la clienții asociați @MilosKozak
  - Asociere cu un cod QR care configurează și Nightscout pe client, sau cu un PIN; secretul de asociere este înlocuit imediat după asociere @MilosKozak
  - [Cod de acces Nightscout propriu](#client-master-control-own-token) pentru fiecare client, cu doar drepturile de care are nevoie clientul @MilosKozak
- Suport pentru [concentrația insulinei](../AdvancedOptions/InsulinConcentration.md) (U200, U500) în pompe, asistent și profiluri @Philoul @MilosKozak
- Gestionarea insulinei: catalog de insuline, nume personalizate, selecție în profil și în asistent @Philoul
- Modul de calibrare @MilosKozak
- [Netezire](../CompatibleCgms/SmoothingBloodGlucoseData.md): Filtru Kalman Nescentrat (UKF) @piecycle
- [Acțiuni noi de automatizare](#automations-automation-action): **Schimbați netezirea** @olorinmaia, precum și **Rulați**, **Activați** sau **Dezactivați scenariul** @MilosKozak
- [Rotație loc](#Aapsscreens-site-rotation): urmăriți și rotiți locurile de perfuzie @Philoul @MilosKozak
- Rescrierea [Autotune](../AdvancedOptions/Autotune.md) @Philoul
- [Widgeturi](../DailyLifeWithAaps/Widgets.md) noi @MilosKozak @t1dude
- Accesibilitate: aplicația de pe telefon funcționează cu un cititor de ecran - controale cu nume, stare citită cu voce tare, descrieri ale graficelor și titluri pentru parcurgere rapidă @MilosKozak
- [Importul setărilor](../Maintenance/ExportImportSettings.md): poate păstra setările pompei @MilosKozak
- Notificarea persistentă folosește Android live updates, cu suport pentru Samsung Now bar și pentru delta @premnirmal
- Grafic glicemie: [apăsați lung](#aaps-screens-graph-press-and-hold) pentru a vedea valorile la o citire, pe fiecare grafic de pe ecranul principal @t1dude @olorinmaia
- Îmbunătățiri de performanță @MilosKozak
- eCarbs automați în Asistentul bolusare @MilosKozak

**Dispozitive noi**

- **CareLevo**: [driver de pompă](../CompatiblePumps/CareLevo.md) nou @Kisu-Choi @MilosKozak
- **Dana-i2**: suport @MilosKozak
- **Instara**: sursă CGM nouă @leohunt

**Îmbunătățiri ale driverelor de pompă**

- Ecranele de prezentare a pompei au fost reconstruite pentru Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn și Equil @MilosKozak
- **Omnipod DASH**: coduri Ref ca pe PDM și descrieri ușor de citit ale erorilor, compensarea abaterii orei mereu activă, raportare mai bună a tipului de bolus @nl-ruud
- **Omnipod**: dată limită fermă pentru Dash și Eros @mcnelson
- **DanaR, RS**: emulator de pompă pentru testare @MilosKozak
- **Equil**: emulator de pompă pentru testare @MilosKozak
- Multe corecturi pentru pompe și buclă @MilosKozak și alții

**Wear OS**

- [Aplicația pentru ceas](../WearOS/WearOsSmartwatch.md) reconstruită în Compose, tile-uri și complicații noi, instalare automată a cadranului (Watch Face Push) pe Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface este disponibil pentru WearOS 6.0 (GW7, GW8, GW9...) cu un cadran dedicat WFF @Philoul @olorinmaia
- CustomWatchface poate include acum 5 sloturi de complicații pe care le puteți personaliza (funcție nouă disponibilă doar pentru ceasurile mai vechi) @Philoul
- [Cadran WFF nou, bazat pe complicațiile AAPS](#wearos-complications-watchface-setup) @olorinmaia
- Corecturi în rezultatul Asistentului bolusare și al Asistentului Rapid @olorinmaia
- Grafic glicemie nou și activitatea Mod de funcționare în meniul principal @olorinmaia
- Asistent bolusare: pagina [tipul mesei](#WearOsSmartwatch-wizard-meal-type), care împarte carbohidrații ca asistentul de pe telefon, și [ora carbohidraților](#WearOsSmartwatch-wizard-carb-time), cu memento-ul *timp pentru a mânca* pe ceas @olorinmaia
- [Alarmele telefonului pe ceas](#WearOsSmartwatch-phone-alarms): ceasul afișează alarma și oferă Opriți sunetul și Amuțiți 5 minute @olorinmaia

**Construire**

- Fluxuri de lucru CI pentru construiri pe etichete/ramuri (tag/branch), mapare a versiunii JDK @Angus-repo

**Contribuitori**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Lista completă a modificărilor: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Versiunea 3.4.2.6

- Equil: stabilitate îmbunătățită @MilosKozak

---

(version3425)=

**Versiunea 3.4.2.5**

- Equil: corectarea unei condiții de concurență @MilosKozak

---

(version3424)=

**Versiunea 3.4.2.4**

- Corecturi Equil @MilosKozak
- Corectarea sincronizării profilului NS @MilosKozak

---

(version3423)=

**Versiunea 3.4.2.3**

- Dash: rezolvarea abaterii orei (drift) @nl-ruud
- NSClientV3: corectarea golului de date după reconectare @MilosKozak
- Automatizare: corectarea deserializării @MilosKozak
- Equil: corectarea raportării bateriei @MilosKozak
- Curățarea fluxului de lucru @vanelsberg
- Equil: recuperare îmbunătățită după erori @MilosKozak
- DanaRS: corectarea comunicării cu pompele domestice @MilosKozak
- Insight: corectarea sincronizării TBR @MilosKozak
- Dash: corectarea unei erori la activare @nl-ruud

---

(version3422)=

**Versiunea 3.4.2.2**

- Corectarea unor probleme cu Equil și Medtronic
- Siguranță îmbunătățită pentru Medtrum

---

(version3421)=

**Versiunea 3.4.2.1**

- Equil: corectarea asocierii și a dialogului de progres @MilosKozak

---

(version3420)=

**Versiunea 3.4.2.0**

Data lansării: 02-04-2026

- Equil: corectarea rezistenței pentru diferite modele @hhfcvmars
- Tidepool: corectarea sesiunii @MilosKozak
- Medtrum: corectarea procesului de activare, prin prevenirea umplerii duble @MilosKozak
- COB: corectarea calculului COB (acoperă un caz limită periculos) @MilosKozak

---

(version3410)=

**Versiunea 3.4.1.0**

Data lansării: 08-03-2026

**Nucleu**

- Corectarea gestionării orei de vară @MilosKozak
- Îmbunătățirea și unificarea identificării țintei normale (mgdl > 99, mmol > 5.5) @MilosKozak
- SMS: protejarea RESTART prin PIN @MilosKozak
- Mentenanță: avertizare dacă este selectat un dosar greșit @MilosKozak

**Îmbunătățiri ale driverelor de pompă**

- **Omnipod DASH**: mutarea codului driverului BLE în modulul omnipod/common @jwoglom
- **Omnipod DASH**: încercare de corectare a stării conexiunii @MilosKozak
- **Omnipod**: validarea profilului înainte de activarea pompei, pentru a nu irosi pompe (#4534) @brianV
- **Medtronic**: corectarea afișării aceluiași tip de codificare în dialogul de setări @mifi100
- **Medtronic**: pregătirea claselor comune pentru pompe (pregătire pentru Tandem) @andy-rozman
- **RileyLink**: corectarea codificării (#4519) @mifi100
- **Equil**: extinderea compatibilității cu pompele de insulină după prefixul numărului de serie (#4510) @hhfcvmars
- **Equil**: adăugarea jurnalizării @MilosKozak
- **Diaconn G8**: corectarea unei erori de sincronizare a jurnalului și suport pentru firmware 3.58+ @miyeongkim
- **Diaconn**: corectarea conversiei unității pentru durata TBR @miyeongkim
- **Diaconn**: folosirea commandQueue.loadEvents() pentru sincronizarea istoricului @miyeongkim
- Se permite administrarea insulinei când bucla este suspendată, dar pompa este disponibilă @cschuijt

**Cloud / copie de rezervă**

- Adăugarea copiei de rezervă în Google Drive @Angus-repo
- Notificarea interfeței la schimbarea stării de eroare a stocării în cloud @Angus-repo
- Se permite stocarea locală și în cloud în același timp @Angus-repo

**Tidepool**

- Îmbunătățirea migrării Tidepool OAuth2 @MilosKozak
- Corectarea stării Tidepool BLOCKED care nu se mai termina, corectarea respingerii SSID-urilor goale @michaeln-synapse

**NSClient**

- NSCv3: reconectare îmbunătățită @MilosKozak

**Wear OS**

- Afișarea IOB nou în rezultatul asistentului dacă IOB este folosit în calcule @olorinmaia
- Corectarea BolusProgress pe ceas cu cantitatea totală @Philoul

**Interfață**

- Îmbunătățirea pictogramei ic_none pentru Rotație loc @Philoul
- Corectarea setării de gestionare a rotației locului pompei care nu era folosită @samfundev

**Contribuitori**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Versiunea 3.4.0.0**

Data lansării: 31-12-2025

**Înainte de actualizare:**

* Această versiune necesită Google Android 12.0 sau mai nou. Verificați versiunea telefonului înainte de a încerca actualizarea.
* Actualizați la ultima versiune de Android Studio sau, mai bine, folosiți construirea în browser.

**Funcții noi**

* Mod de funcționare @MilosKozak
  * Afișarea [istoricului stării buclei](#AapsScreens-running-mode) în filele de tratamente
  * Afișarea și schimbarea [stării buclei din AAPSClient](#RemoteControl_aapsclient).<br>NB: necesită setarea [NSClient > Sincronizare > Primiți modul de funcționare din NS](#Preferences-nsclient-synchronization)
* [CGM-uri noi](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* Suport pentru [Rotație loc](#Aapsscreens-site-rotation) @Philoul
* [Acțiune nouă de automatizare](#automations-automation-action): activați sau dezactivați SMB @MilosKozak
* CGM Syai este o [sursă de încredere](#GettingStarted-TrustedBGSource) și acceptă filtrare avansată @MilosKozak

**Îmbunătățiri Wear OS**

* consum de baterie redus foarte mult @MilosKozak
* îmbunătățiri și corecturi ale interfeței @olorinmaia
* cod rescris aproape complet, pentru a corespunde nivelului actual al bibliotecilor (înainte WearOS 2) @MilosKozak
* 2 complicații noi pentru date extinse @Philoul
* Migrare la un furnizor modern de complicații cu DataStore @MilosKozak

**Corecturi pentru pierderi de memorie**

* Au fost corectate pierderile de memorie din cod @MilosKozak
* A fost adăugată raportarea pierderilor de memorie LeakCanary în Firebase Crashlytics @MilosKozak

**Îmbunătățiri ale driverelor de pompă**

* **DanaI**: au fost corectate problemele de deconectare @MilosKozak
* **RileyLink**: comunicare mai rapidă prin reducerea întârzierilor @mifi100
* **Medtrum**: a fost adăugată afișarea orei de activare și a vechimii plasturelui @vanelsberg, corectarea parolei cu majuscule @MilosKozak
* **Combo**: au fost corectate condițiile de concurență din teste @MilosKozak @dv1
* **Equil**: conectare optimizată, consum de baterie redus @MilosKozak

**Sincronizare Nightscout**

* Eliminarea dublurilor îmbunătățită la erori NS @MilosKozak

**Îmbunătățiri UI/UX**

* diverse îmbunătățiri @MilosKozak @Philoul @olorinmaia

**Automatizare**

* Acțiune nouă de control SMB - activați/dezactivați SMB prin automatizare @MilosKozak

**Testare**

* Au fost adăugate teste unitare complete pentru pompele Equil, Eopatch, Dana și Medtronic @MilosKozak
* Stabilitate și acoperire îmbunătățite ale testelor în mai multe module @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (suport pentru noua autentificare Tidepool) @MilosKozak

---

(version3321)=

## Versiunea 3.3.2.1

Data lansării: 13-08-2025

- Corectarea conexiunii Bluetooth Omnipod pe Android 16
- Procesul CI (construire în browser)
- Corectarea conversiei mmol-mgdl
- Corectarea selectării greșite a orei în dialoguri, în unele fusuri orare
- Corectarea citirii cheilor în modul simplu
- Corectarea predicțiilor ratate pe ceas
- ConfigBuilder îmbunătățit
- Sincronizare completă NSCv3 îmbunătățită

---

(version3300)=

**Versiunea 3.3.2.0**

Data lansării: 27-03-2025

**Cum actualizați**

* Pentru a construi această versiune este necesară [versiunea Android Studio numită „Meerkat”](#Building-APK-recommended-specification-of-computer-for-building-apk-file) sau una mai nouă. Dacă ați construit deja o versiune 3.3.x, trebuie să actualizați din nou Android Studio.

(version-enforcement)=

**Începând cu această versiune, notificarea și impunerea versiunii au fost simplificate și relaxate și funcționează astfel:**

*  Fără expirare când dispozitivul este offline (dacă nu există conexiune la internet). Aceasta înseamnă că nu mai există perioadele de grație de 60 și 90 de zile.
*  După expirare este impus modul LGS
*  Veți primi avertismente/notificări mai rar:
   - 28+ zile rămase: la fiecare 7 zile
   - 27-14 zile rămase: la fiecare 3 zile
   - apoi o dată pe zi
   - Notificarea va fi generată după-amiaza, ca să nu vă deranjeze noaptea
* Există doar 2 tipuri de notificări
   - Versiune nouă disponibilă (nu are efect asupra AAPS)
   - Aplicația expiră la o dată viitoare (încă fără efect asupra AAPS) / a expirat (AAPS va trece în modul LGS)

**Noutăți**

* Comanda SMS RESTART @MilosKozak
* Parametrii pentru schimbarea de profil de pe ceas @olorinmaia
* Mod întunecat pentru cadranul AAPS V2 @olorinmaia
* Îmbunătățiri ale schimbului de date G7 @olorinmaia
* Configurare widget @MilosKozak
* Îmbunătățiri ale interfeței pentru RadioButtons @olorinmaia
* Automatizare: alegerea poziției de pe hartă @MilosKozak
* Versiunea este vizibilă pe ecranele principale @MilosKozak
* Construirea cu sistemul git existent este obligatorie (fără descărcări zip)
* Afișarea versiunii pe ecranul principal @MilosKozak
* Îmbunătățiri ale încărcării în Tidepool @ConstantinMatheis

**Corecturi de erori**

* Corectarea dezlegării (unbonding) la Dash @Andreas
* Corecturi Garmin @robertbuessow @suside
* Corectarea afișării IOB în dialoguri @olorinmaia
* Îmbunătățiri ale ortografiei și validării pentru obiective @MilosKozak
* A fost corectată afișarea TBR emulate @MilosKozak
* A fost corectată ocolirea securității @tdrkDev

---

**Versiunea 3.3.1.3**

Data lansării: 21-01-2025

**Corecturi de erori**

* Dash: legarea (bonding) este opțională (implicit dezactivată) @MilosKozak
* Equil: corectarea bolusului de 10 U sau mai mult, îmbunătățiri ale alarmelor @EquilHack
* Garmin: îmbunătățiri pentru ceas @swissalpine
* Îmbunătățiri pentru ceas @olorinmaia
* Controlul stării buclei de pe ceas @tdrkDev
* Îmbunătățiri ale stabilității

*  **Poate fi necesară o nouă [configurare a Authenticator](#sms-commands-authenticator-setup).**

---

**Versiunea 3.3.1.2**

Data lansării: 15-01-2025

**Cum actualizați**

* Pentru a construi această versiune este necesară [versiunea Android Studio numită „Ladybug Feature Drop”](#Building-APK-recommended-specification-of-computer-for-building-apk-file) sau una mai nouă. **Aceasta nu este același lucru cu „Ladybug” simplu.** Dacă ați construit deja o versiune 3.3.x, trebuie să actualizați din nou Android Studio.

**Corecturi de erori**

* Dash: se folosește legarea (bonding) pe Android 15+
* A fost readus butonul Dexcom pe ecranul principal (Overview)
* Equil: se permite eliminarea unei pompe care nu funcționează
* Avertizare când Factorul de ajustare DynISF este zero
* NSCv3: rezolvarea comunicării prin websocket pe telefoanele cu ora puțin diferită
* Comenzi SMS: corectarea OneTimePassword. **Poate fi necesară o nouă [configurare a Authenticator](#sms-commands-authenticator-setup).**
* Corectarea problemei în care unele preferințe nu mai puteau fi editate.
* Corectarea resetării parolei principale cu pompa virtuală.
* A fost corectat importul fișierelor mari de copie de rezervă a setărilor.

---

**Versiunea 3.3.1.0**

Data lansării: 06-01-2025

**Modificări ale interfeței**

* [Au fost adăugate culori pentru a deosebi AAPSClient de AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Aspect și pictograme îmbunătățite pentru acțiunile utilizatorului

**Alte funcții**

* Declanșator nou pentru automatizare: [numărul de pași](#screen-heart-rate-steps) @Roman Rihter
* Se poate primi tot la sincronizarea completă NSCv3 (inclusiv date care nu erau sincronizate înainte, cum ar fi TBR) @MilosKozak
* NSClient v3: funcționarea anunțurilor (_de exemplu_, de la AAPSClient la AAPS) @MilosKozak

**Modificări tehnice și corecturi de erori**

* Corectarea unei căderi a aplicației la Insight @philoul
* Corectarea creării unui număr foarte mare de înregistrări deviceStatus în Nightscout @MilosKozak
* Corectarea absorbției carbohidraților @MilosKozak
* A fost corectată culoarea pentru RadioButtons și CheckBoxes @MilosKozak
* A fost corectată o eroare la migrarea procentajului DynISF @MilosKozak
* A fost rezolvată notificarea DynISF afișată greșit @MilosKozak
* A fost corectată o eroare la cadrane @philoul

---

**Versiunea 3.3.0.0**

Data lansării: 29-12-2024

**Funcții principale**

* Funcția **[ISF dinamic](../DailyLifeWithAaps/DynamicISF.md)** nu mai este un modul separat, ci este acum inclusă ca opțiune a modulului [OpenAPS SMB](#Config-Builder-aps), cu unele modificări în comportament:
  * **Schimbare de profil** și **Procentajul profilului** sunt acum luate în considerare pentru **ISF dinamic** în ceea ce privește intensitatea sensibilității dinamice
  * Se calculează **ISF** mediu din ultimele 24 de ore, iar această valoare este folosită pentru asistentul de bolusare și pentru calculul **COB**. Valoarea **ISF din profil** nu mai este folosită deloc (cu excepția situației de rezervă, când datele din istoric nu sunt disponibile)
  * Pagina de documentație DynamicISF a fost rescrisă. Vă rugăm să citiți secțiunea importantă [Ce trebuie avut în vedere la activarea ISF dinamic](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [Activați SMB întotdeauna și Activați SMB după carbohidrați](#Open-APS-features-enable-smb-always) pentru utilizatorii FreeStyle Libre 2 și Libre 3
  * Notă: Necesită ultima versiune de xDrip+ sau Juggluco.
* Declanșatori noi pentru **Automatizare**
* Export automat al setărilor

**Cum actualizați**

* Înainte de actualizare:
  * **<span style="color:red">Această versiune necesită Google Android 11.0 sau mai nou</span>**. Verificați versiunea telefonului înainte de a încerca actualizarea.
  * Dacă folosiți driverul Combo „vechi” cu dispozitivul ruffy, treceți la [driverul Combo nativ](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) înainte de actualizare
  * În timpul actualizării veți pierde [graficele suplimentare](#AapsScreens-section-g-additional-graphs) de pe ecranul principal: dacă este nevoie, notați configurația actuală, ca să le puteți crea din nou după actualizare.
  * [Problemele de conectare Bluetooth pe care le au unii utilizatori cu Android 15](../Getting-Started/Phones.md) **NU** sunt rezolvate de această versiune (este o problemă a Android, nu a **AAPS**). O corectură este disponibilă în 3.3.1.2.
  * Butonul BYODA de pe ecranul principal nu mai este disponibil din cauza limitărilor Android. Acest lucru este corectat în 3.3.1.2.
* Instrucțiuni de actualizare: urmați ghidul [Actualizarea la o versiune nouă](../Maintenance/UpdateToNewVersion.md).
  * Pentru a construi această versiune este necesară [versiunea Android Studio numită „Ladybug”](#Building-APK-recommended-specification-of-computer-for-building-apk-file) sau una mai nouă. Dacă aveți deja instalată o versiune mai veche de Android Studio, poate fi nevoie să <span style="color:red">configurați versiunea JVM la 21</span>. Consultați [Depanare Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Sfat - dacă nu doriți să pierdeți istoricul **AAPS**, faceți ÎNTOTDEAUNA o ACTUALIZARE și NU o DEZINSTALARE/INSTALARE. Ca măsură de precauție, faceți o copie de rezervă a setărilor **AAPS** actuale și a vechiului APK, ca să puteți reveni la o versiune veche dacă ceva nu merge bine.
* După actualizare:
  * Setați noua [setare „Dosar AAPS”](#preferences-maintenance-logdirectory) din fila Mentenanță.

**Modificări detaliate**

**CGM-uri și pompe**

* [Activați SMB întotdeauna și Activați SMB după carbohidrați](#Open-APS-features-enable-smb-always) pentru utilizatorii FreeStyle Libre 2 și Libre 3 @MilosKozak
* Îmbunătățiri ale [driverului Medtrum](../CompatiblePumps/MedtrumNano.md) @jbr77rr
  * Îmbunătățiri ale comunicării, inclusiv o setare nouă pentru a ocoli problemele pe unele telefoane
  * Afișarea nivelului rezervorului la începutul activării
  * Corectarea erorii în care activarea revine la început și utilizatorul nu poate termina activarea
  * Informații despre starea sincronizării și alte clarificări
* Pompă nouă acceptată: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* CGM-uri noi acceptate: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer și [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Driverul Insight a fost rescris în kotlin @Philoul
* A fost eliminat vechiul driver Combo care depindea de ruffy

**Modificări ale interfeței**

* [Mod simplu](#preferences-simple-mode) este activat implicit la o instalare nouă @MilosKozak
* Opțiuni noi pentru [Asistent Rapid](#Preferences-quick-wizard) @radicalb
  * Asistentul Rapid folosește acum aceeași logică pentru calculul și afișarea bolusului ca și calculatorul. Acum puteți folosi câmpul „timp carbohidrați” din Asistent Rapid pentru a face un prebolus.
* [Meniu nou pentru scala graficului](#aaps-screens-main-graph); îmbunătățiri ale interfeței pentru [meniul de grafice suplimentare](#AapsScreens-activate-optional-information) @Philoul
* [Îmbunătățirea aspectului ConfigBuilder](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * Secțiunile sunt acum închise implicit. Folosiți săgeata pentru a le deschide.
* Sensibilitatea variabilă este vizibilă în AAPSClient
* Îmbunătățiri ale interfeței asistentului de bolusare @kenzo44
* Corectarea afișării textului în filele pompelor când se folosește tema luminoasă @jbr77rr

**Alte funcții**

* [Export automat al setărilor](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* [Declanșator nou pentru automatizare](#automations-automation-triggers) @vanelsberg
  * Activarea pompei (doar pentru pompe plasture)
* [Declanșatori noi pentru automatizare](#automations-automation-triggers) @jbr77rr
  * Vechimea canulei, Vechimea insulinei, Vechimea bateriei, Vechimea senzorului, Nivel rezervor, Nivel baterie pompă
* Se pot introduce carbohidrați negativi @MilosKozak
* Parametru nou [„Dosar AAPS”](#preferences-maintenance-settings) pentru a alege un dosar de stocare diferit de cel implicit.
* Se permit [înregistrări de insulină când pompa este suspendată](#aaps-screens-buttons-insulin) @jbr77rr
* [Obiectivul 2](#objectives-objective2) a fost actualizat @MilosKozak
  * Verificarea faptului că parola principală este setată și cunoscută
* Carbohidrați aleatorii în modul de test @MilosKozak
* A fost corectată o eroare în calculul DZT @MilosKozak
* Comenzi SMS: se poate alege să [**nu** se trimită SMS pentru schimbările de profil](#sms-commands-too-many-messages) venite din NS @MilosKozak

**Ceasuri inteligente**

* îmbunătățiri pentru ceas și cadrane @Philoul @MilosKozak @olorinmaia
* Iconițe (tiles) pe ceas din acțiunile de automatizare @Philoul
* Cadrane combinate din AAPS, AAPSClient și AAPSClient2 pentru a monitoriza mai mulți pacienți @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Modificări tehnice**

* [schimbarea locației fișierelor jurnal](#Accessing-logfiles-accessing-logfiles)
* structură nouă a modulelor interne @MilosKozak
* stratul de persistență a fost separat de codul principal @MilosKozak
* fișierele de construire au fost rescrise în kts @MilosKozak
* algoritmii au fost rescriși în kotlin pentru performanță mai bună @MilosKozak
* foarte multe teste unitare noi @MilosKozak și alții
* mai mult cod convertit în kotlin @MilosKozak
* gestionare nouă a preferințelor, xml \-\> kotlin @MilosKozak
* configurație CI nouă, CI rulează pe servere proprii @MilosKozak
* bibliotecile au fost actualizate la ultima versiune, toml @MilosKozak
* migrare la kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [Versiunea 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Data lansării: 27-02-2024

Această versiune este ultima care acceptă Android 10. Dacă nu puteți trece la Android 11, [actualizați AAPS la 3.2.0.4](#update-aaps-3204).

**Modificări**

- Suport pentru xDrip G7
- Corecturi Medtrum
- Corectarea pictogramei Automatizare
- Corectarea trecerii obiectivului 1

---

(version3200)=

**Versiunea 3.2.0.0, dedicată lui @Philoul**

Data lansării: 23-10-2023

**Indicii importante**

- Este necesar NS 15
- Când folosiți websockets în modulul NS v3, tratamentele introduse prin interfața NS (butonul plus) și prin alte aplicații care folosesc API v1 nu sunt trimise la AAPS. Acest lucru va fi corectat într-o versiune viitoare a NS. Folosiți întotdeauna același client (v1 sau v3) în AAPS și în AAPSClient, până când NS trece complet la v3 intern. Același lucru este valabil și pentru AAPS și AAPSClient.
- Websockets în modulul v3 funcționează asemănător cu modulul v1. Fără websockets activate, AAPS programează descărcări regulate din NS, ceea ce ar trebui să ducă la un consum mai mic de energie, deoarece NS nu este conectat permanent. Pe de altă parte, înseamnă întârzieri în schimbul de date. Vă rugăm să citiți [aici](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) observațiile importante ale echipei de dezvoltare înainte de a o folosi!
- Dacă folosiți xdrip ca sursă CGM, trebuie să îl selectați din nou după actualizare, din cauza unor modificări interne
- Tidepool poate fi folosit în locul NS pentru a trece primul obiectiv
- Dacă trimiteți date către xDrip+, trebuie să configurați modulul de sincronizare xDrip. Pentru a primi glicemiile din AAPS în xDrip, trebuie selectată sursa „xDrip+ Sync Follower”
- Dacă doriți să treceți la driverul ComboV2, Ruffy trebuie dezinstalat, iar pompa trebuie asociată din nou cu AAPS
- Pentru a folosi modulul DynISF, trebuie să începeți Obiectivul 11 (toate obiectivele anterioare trebuie să fie terminate pentru a putea începe obiectivul 11)

**Modificări**

- Driver de pompă EOPatch2 / GlucomenDay @jungsomyeonggithub @MilosKozak
- Driver de pompă ComboV2 (nu mai este nevoie de Ruffy) @dv1
- Driver Medtrum Nano @jbr7rr
- Suport pentru DanaI coreeană @MilosKozak
- Suport pentru CGM Glunovo @christinadamianou
- Suport pentru G7 @MilosKozak @rICTx-T1D @khskekec
- Modulul NSClient v3 @MilosKozak
- Suport pentru Tidepool @MilosKozak
- Modulul de netezire @MilosKozak, @justmara, Netezire exponențială @nichi (Tsunami), Netezire medie @jbr7rr
- Modulul DynamicISF @Chris Wilson, @tim2000s
- Suport pentru cadrane Garmin și pentru pulsul cardiac (HeartRate) @buessow
- Siglă nouă @thiagomsoares
- Cadran nou @Philoul
- au fost corectate foarte multe probleme din versiunea 3.1
- se pot adăuga note în mai multe locuri @Sergey Zorchenko
- Corecturi ale interfeței @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- comenzi SMS noi LOOP LGS/CLOSED @pzadroga
- traduceri pentru ceas (Wear) @Andries-Smit
- comunicarea cu xdrip a fost mutată într-un modul separat @MilosKozak
- modificări interne: versiuni actualizate ale bibliotecilor, migrare la rx3, structură nouă a modulelor @MilosKozak
- Corecturi pentru driverul Diaconn @miyeongkim
- mai multe opțiuni de mentenanță a bazei de date @MilosKozak
- AAPSClient arată dacă telefonul principal este conectat la priză @MilosKozak
- Modificare în asistentul de bolusare. Dacă CGM nu este disponibil, procentajul este ignorat (adică se folosește 100%)
- migrare la sistemul de construire kts @MilosKozak
- integrare CI îmbunătățită @MilosKozak @buessow
- curățarea testelor @ryanhaining @MilosKozak
- peste 110k linii de cod noi, 240k linii modificate, 6884 de fișiere modificate

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**Observații importante despre utilizarea API v3 față de v1 pentru Nightscout cu AAPS**

v1 este protocolul vechi folosit pentru schimbul de date între site-ul NS și serverul NS. Are multe limitări
- v1 trimite doar 2 zile de date
- v1 trimite toate datele din cele 2 zile la fiecare reconectare
- folosirea websockets este obligatorie = conexiune permanentă, consum mai mare de baterie
- când conexiunea la NS se întrerupe des, conexiunea este oprită pentru 15 minute, pentru a evita un consum mare de date

v3 este protocolul nou. Mai sigur și mai eficient
- când folosiți tokenuri, puteți defini mai bine drepturile de acces
- protocolul este mai eficient pe ambele părți (AAPS și NS)
- Poate citi până la 3 luni de date din NS
- puteți alege să folosiți sau nu websockets pe fiecare dispozitiv (folosirea înseamnă actualizări mai rapide, nefolosirea înseamnă consum de energie mai mic, dar actualizări mai lente, adică în minute)
- NSClient nu este oprit când conexiunea se întrerupe

LIMITĂRI
- NS 15 trebuie folosit cu AAPS 3.2
- v3 nu vede actualizările făcute prin protocolul v1 (probabil acest lucru va fi rezolvat într-o versiune viitoare a NS)
- în direcția opusă, din cauza vechii metode ineficiente de urmărire a modificărilor, v1 vede modificările făcute de v3
- rețineți că, deocamdată, NS folosește încă intern v1, deci nu puteți introduce date prin interfața web NS dacă folosiți v3. Trebuie să folosiți AAPSClient sau SMS dacă doriți să introduceți date de la distanță

SETAREA RECOMANDATĂ
- din toate motivele de mai sus, ar trebui să alegeți o singură metodă și să o folosiți pe toate dispozitivele (rețineți că, la momentul scrierii, toate celelalte programe de încărcare folosesc v1). Dacă decideți să treceți la v3, selectați v3 în AAPS și în toate aplicațiile AAPSClient
- v3 este preferat datorită eficienței
- folosirea sau nu a websockets cu v3 depinde de preferința dumneavoastră
- este FOARTE recomandat să lăsați AAPS să adune toate datele și apoi să le încarce în NS, ca singur program de încărcare. Toate celelalte dispozitive/aplicații ar trebui doar să citească din NS. Astfel veți evita conflictele și erorile de sincronizare. Acest lucru este valabil și pentru trimiterea datelor de glicemie în NS cu conectorul Dexcom Share etc.

---

(version3100)=

**Versiunea 3.1.0**

Data lansării: 19-07-2022

[Note de lansare](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Versiunea 3.0.0**

Data lansării: 31-01-2022

[Note de lansare](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Versiunea 2.8.2.1

Data lansării: 05-10-2021

Această versiune este ultima care acceptă Android 8. [Note de lansare](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Versiunea 2.8.2**

Data lansării: 23-01-2021

[Note de lansare](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**Versiunea 2.8.1.1**

Data lansării: 12-01-2021

[Note de lansare](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Versiunea 2.8.0**

Data lansării: 01-01-2021

[Note de lansare](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Versiunea 2.7.0**

Data lansării: 24-09-2020

[Note de lansare](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Versiunea 2.6.1.4**

Data lansării: 04-05-2020

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Versiunea 2.6.1.3**

Data lansării: 03-05-2020

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Versiunea 2.6.1.2**

Data lansării: 19-04-2020

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Versiunea 2.6.1.1**

Data lansării: 06-04-2020

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Versiunea 2.6.1**

Data lansării: 21-03-2020

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Versiunea 2.6.0**

Data lansării: 29-02-2020

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Versiunea 2.5.1**

Data lansării: 31-10-2019

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Versiunea 2.5.0**

Data lansării: 26-10-2019

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Versiunea 2.3**

Data lansării: 25-04-2019

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Versiunea 2.2.2**

Data lansării: 07-04-2019

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Versiunea 2.2**

Data lansării: 29-03-2019

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Versiunea 2.1**

Data lansării: 03-03-2019

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Versiunea 2.0**

Data lansării: 03-11-2018

[Note de lansare](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Versiunea 1.0**

```{admonition} First version of **AAPS**
:class: note

Prima versiune de test a început în 2015, iar prima lansare a avut loc în 2016.

Cronologia exactă a acestor lansări nu este disponibilă în prezent, dar, deoarece această întrebare a fost pusă de mai multe ori, o documentăm aici.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
