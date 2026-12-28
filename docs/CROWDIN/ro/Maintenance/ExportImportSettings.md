# Crearea și restaurarea copiilor de rezervă

Când instalați AAPS pe telefon, acesta devine un „dispozitiv medical” pe care vă bazați zilnic. Se recomandă insistent să aveți un plan de rezervă de urgență pentru cazul în care telefonul se defectează, este furat sau pierdut. Prin urmare, este esențial să vă pregătiți întrebându-vă: „Ce se întâmplă dacă?”

Pentru a restaura configurația AAPS pe un telefon existent sau nou, este important să păstrați următoarele elemente într-un loc sigur (adică nu pe telefon). Cea mai bună practică este să păstrați cel puțin două copii de rezervă separate: pe un hard disk local, pe un stick USB și (de preferat) în stocare cloud, cum ar fi Google Drive sau Microsoft 365 OneDrive. Dacă stocați copiile de rezervă în cloud, veți avea mereu tot ce trebuie la îndemână de pe telefon pentru a restaura configurația oriunde și oricând.

Luați în considerare achiziționarea unui telefon de rezervă și exersați restaurarea AAPS, pentru a vă asigura că telefonul de rezervă funcționează așa cum vă așteptați. Acest pas vă va da încredere că planul dumneavoastră de urgență este eficient și că puteți continua fără probleme să folosiți AAPS dacă telefonul principal devine indisponibil.

```{admonition} Android backups and phone-transfer tools do not carry your AAPS settings
:class: warning
Începând cu **AAPS** 4.0, setările sunt păstrate într-un spațiu de stocare criptat pe telefon și sunt excluse din copia de rezervă Google și din transferul de la telefon la telefon când treceți la un telefon nou. O exportare a setărilor, așa cum este descrisă pe această pagină, este singura modalitate de a le transfera.
```

Pentru a putea restaura, este important să aveți la îndemână următoarele elemente:

- **Fișierul keystore din Android Studio** și **parola** asociată: sunt necesare pentru (re)construirea fișierului de instalare AAPS .APK.
- O copie recentă a **fișierului de instalare AAPS .APK**
- Un fișier recent de **setări exportate**: pentru restaurarea setărilor importante (inclusiv obiectivele dumneavoastră!).
- **Parola principală AAPS**
- Copii de rezervă ale utilitarelor suplimentare: de exemplu BYODA și/sau xDrip.
- Notițe personale despre configurația dumneavoastră.

Mai jos sunt elementele pentru care se recomandă păstrarea copiilor de rezervă.

## Crearea copiilor de rezervă

### Fișierul keystore de pe computerul pe care ați construit APK
Când construiți fișierul de instalare .APK din Android Studio, acesta folosește **fișierul keystore și parola pentru a semna fișierul de instalare .APK**. Pentru a actualiza instalarea AAPS curentă, fișierul de instalare .APK de actualizare trebuie semnat cu același keystore folosit pentru instalarea inițială. La actualizare, toate setările și baza de date AAPS vor fi păstrate. Rețineți că, fără aceasta, trebuie mai întâi să dezinstalați aplicația curentă, apoi să o [reinstalați](#reinstall-aaps) și să reconfigurați AAPS.

Păstrarea keystore-ului și a parolei asociate va reduce mult complexitatea actualizării APK în viitor, mai ales dacă trebuie să construiți aplicația de pe un computer nou. Consultați secțiunea [Actualizarea la o versiune sau ramură nouă](../Maintenance/UpdateToNewVersion.md) pentru detalii despre folosirea keystore la construirea unui APK nou.

**Când să faceți copia de rezervă:** keystore-ul trebuie salvat după prima construire a fișierului de instalare **AAPS** .APK.

**Cum să faceți copia de rezervă:** găsiți calea keystore-ului. Dacă nu vă amintiți calea, o puteți găsi în Android Studio selectând **Build > APK > Next**. Calea va fi afișată în „Key store path”. Cu ajutorul managerului de fișiere, navigați la această cale și faceți o copie a fișierului keystore (cu extensia `.jks`). Salvați-l într-o locație cloud sigură, pentru cazul în care computerul dumneavoastră devine indisponibil. Notați și parola key store, aliasul cheii (key alias) și parola cheii (key password).

### Copii ale celui mai recent APK
Dacă telefonul dumneavoastră principal cu **AAPS** este pierdut sau deteriorat, o copie a APK vă va permite să reluați rapid folosirea **AAPS** cu un telefon nou. Notă: veți avea nevoie și de copia de rezervă a preferințelor, așa cum este descris mai jos.

**Când să faceți copia de rezervă:** păstrați o copie de rezervă a celui mai recent APK instalat pe telefonul dumneavoastră principal cu **AAPS**. Este posibil să doriți să păstrați și o versiune anterioară, în caz că trebuie să reveniți la ea din orice motiv.

**Cum să faceți copia de rezervă:** păstrați o copie pe computerul folosit pentru construirea APK cu Android Studio. În plus, se recomandă să folosiți o platformă cloud pentru a stoca o copie a APK de instalare. Asigurați-vă că știți unde să găsiți ambele copii de rezervă când aveți nevoie de ele. Luați în considerare crearea unor dosare dedicate pentru stocarea acestor copii de rezervă.

### Fișierul de setări AAPS (numit și „Preferințe”)

```{admonition} Where are preferences stored on my phone?
:class: tip
Veți găsi setările în **Dosar AAPS**, pe care l-ați selectat în timpul [configurării AAPS](#SetupWizard-StoragePermission).</br>
Puteți schimba **Dosar AAPS** și pe ecranul **Mentenanță** (**meniu** (☰) > **Mentenanță**), vezi [Setarea dosarului local AAPS](#preferences-maintenance-logdirectory).
```

Cu o copie a fișierului de instalare APK (vezi mai sus) și cu fișierul dumneavoastră de **Setări**, puteți relua rapid utilizarea pe un telefon existent sau nou.

Fișierul de **Setări** este folosit pentru a adapta aplicația AAPS la configurația dumneavoastră specifică. Acestea includ detalii precum setările de **Configurație**, starea obiectivelor, setările de comunicare cu terți (de ex. Nightscout, Tidepool), automatizările și profilurile.

Exportarea setărilor AAPS într-un fișier vă permite să restaurați configurația la un anumit moment în timp. După cum s-a menționat, pe lângă toate setările de configurare, fișierul exportat conține și starea obiectivelor dumneavoastră, pe care trebuie să o restaurați atunci când **(re)instalați** AAPS. Fără aceasta, va trebui să refaceți toate obiectivele de la început pentru a activa bucla închisă. Fișierele de setări vă permit și să restaurați setările „ultima configurație bună cunoscută”, pentru a anula modificările de configurație.

**Când să faceți copia de rezervă a setărilor AAPS:**
* De fiecare dată când finalizați un obiectiv, pentru a nu pierde progresul. _Fără o copie a **Setărilor**, va trebui să finalizați din nou toate obiectivele dacă trebuie să reinstalați AAPS sau să vă înlocuiți telefonul._

* Oricând intenționați să faceți modificări semnificative ale configurației (schimbarea setărilor SMB, a tipurilor de insulină, a pompei sau modificări ale automatizărilor), faceți o copie de rezervă a **Setărilor** înainte și după modificări. Astfel aveți atât cele mai recente setări, cât și o copie a setărilor dinainte de modificări, în caz că trebuie să reveniți la ele.

* Doar pentru utilizatorii de pompe fără tub (de exemplu Omnipod și Medtrum): fișierul de **Setări** conține detaliile de conectare la pompa (pod-ul) dumneavoastră curentă și poate fi folosit pentru a restabili conexiunea cu acea pompă pe un telefon nou. Dacă nu aveți o copie a preferințelor exportată după ce ați pornit pompa (pod-ul) curentă, va trebui să porniți o pompă nouă dacă trebuie să vă înlocuiți telefonul actual.

**Cum să faceți copia de rezervă manual:**

1. Dacă exportați sau importați **Setările** pentru prima dată, trebuie să setați o parolă principală în [Setări > Protecție](#Preferences-master-password). Setați o parolă și notați-o într-un loc sigur. _Fără această parolă nu veți putea accesa copiile de rezervă ale **Setărilor**._

2. Din ecranul principal **AAPS**, deschideți **meniul** (☰) > **Mentenanță**. Alegeți unde se salvează fișierul cu ajutorul elementelor (chip) **Local** și **Cloud** de lângă **Exportați setările** (vezi **Exportarea sau importarea setărilor** mai jos), apoi apăsați **Exportați setările**. **AAPS** arată unde va ajunge fișierul: numele fișierului pentru **Local**, **Google Drive** pentru **Cloud**. Apăsați **OK**.

   ![Exportarea setărilor într-un fișier local](../images/Maintenance/export_settings_confirm_local.png)

   ![Exportarea setărilor în Google Drive](../images/Maintenance/export_settings_confirm_cloud.png)

   Introduceți parola principală setată mai sus și apăsați **OK**.

   ![Parola principală pentru exportare](../images/Maintenance/export_settings_password.png)

   **Setări exportate** (local) sau **Exportare în cloud cu succes** (cloud) confirmă exportarea.

   ![Mesajul Setări exportate](../images/Maintenance/export_settings_done_local.png)

   ![Mesajul Exportare în cloud cu succes](../images/Maintenance/export_settings_done_cloud.png)

3. Folosind managerul de fișiere de pe telefon (numit de obicei „Fișiere” sau „Fișierele mele”), navigați la Stocare internă > AAPS > preferences. Aici veți vedea o copie a tuturor fișierelor de preferințe exportate. Numele fișierului ar trebui să fie `YYYY-MM-DD_Time_appname.json`. Încărcați acest fișier pe platforma cloud la alegerea dumneavoastră. Apoi, de pe platforma cloud, descărcați o copie și pe computerul dumneavoastră local.

(ExportImportSettings-Settings-Export)=

## Exportare setări

```{admonition} Where are preferences stored on my phone?
:class: tip
Veți găsi setările în **Dosar AAPS**, pe care l-ați selectat în timpul [configurării AAPS](#SetupWizard-StoragePermission).</br>
Puteți schimba **Dosar AAPS** și pe ecranul **Mentenanță** (**meniu** (☰) > **Mentenanță**), vezi [Setarea dosarului local AAPS](#preferences-maintenance-logdirectory).
```

Se recomandă să exportați setările în mod regulat, mai ales înainte și după modificările de configurație. Puteți alege să faceți exportările **manual sau (de preferat) prin automatizare**. Asigurați-vă că notați parola principală AAPS și că salvați fișierele de setări copiindu-le de pe telefon, de exemplu într-o locație de stocare cloud.

**Nota**: _Setările exportate vor fi criptate cu parola principală AAPS: fără parola principală utilizată pentru exportul nu veți putea importa fișierul de setări!_

Dacă ați uitat parola principală, o puteți [reseta](#FAQ-reset-master-password), dar fișierele de setări exportate cu parola veche necesită în continuare parola veche.

### Exportarea sau importarea setărilor
Pentru a exporta sau importa setările, deschideți **meniul** (☰) și selectați **Mentenanță**. Sub **Gestionarea fișierelor**, elementele (chip) **Local** și **Cloud** de lângă **Exportați setările** și **Importați setări** aleg unde este salvat fișierul de setări sau de unde este citit: **Local** este dosarul AAPS de pe telefon, iar **Cloud** este disponibil după ce este configurat un [Dosar Cloud](#preferences-maintenance-cloud). Apăsarea unui element (chip) îl activează sau îl dezactivează; cel puțin unul rămâne mereu selectat, iar ambele rânduri au aceeași alegere. Apoi apăsați chiar **Exportați setările** sau **Importați setări** pentru a începe.

![Meniul Mentenanță cu rândurile Exportați setările și Importați setările](../images/Maintenance/maintenance_export_import.png)

(ExportImportSettings-Automating-Settings-Export)=
### Automatizarea exportării setărilor

Pentru a automatiza exporturile setărilor [(**vedeți Automatizare**)](#automating-preference-settings-export), deschideți [**Setări** > **Mentenanță**](#preferences-maintenance-settings), extindeți **Exportare nesupravegheată a setărilor** și activați **Activați exportarea automată a setărilor**.

Acum puteți configura o [automatizare](#automating-preference-settings-export) pentru exportarea setărilor, fie regulat (_de ex._ în fiecare săptămână), fie după o schimbare de pompă (pod).

_**Notă:** la importul setărilor, utilizatorul trebuie să introducă întotdeauna parola principală AAPS!_

![Setări > Mentenanță > Exportare nesupravegheată a setărilor, cu comutatorul Activați exportarea automată a setărilor](../images/Maintenance/settings_unattended_export.png)

(ExportImportSettings-restoring-from-your-backups-on-a-new-phone-or-fresh-installation-of-aaps)=
## Restaurarea din copiile de rezervă pe un telefon nou sau la o instalare nouă a AAPS

```{admonition} Where are preferences stored on my phone?
:class: tip
Veți găsi setările în **Dosar AAPS**, pe care l-ați selectat în timpul [configurării AAPS](#SetupWizard-StoragePermission).</br>
Puteți schimba **Dosar AAPS** și pe ecranul **Mentenanță** (**meniu** (☰) > **Mentenanță**), vezi [Setarea dosarului local AAPS](#preferences-maintenance-logdirectory).</br>
Dacă **AAPS** pierde accesul la acest dosar (se poate întâmpla după o reinstalare sau după ștergerea datelor aplicației), afișează notificarea **Accesul la dosarul AAPS a fost pierdut** și nu mai salvează setările pe telefon până când [selectați din nou dosarul](#preferences-maintenance-logdirectory).
```

Folosiți aceste instrucțiuni dacă aveți o copie de rezervă a APK și a **Setărilor** pe care doriți să le încărcați pe un telefon nou sau dacă a trebuit să ștergeți și să reinstalați APK pe telefonul existent, din orice motiv.

_Dacă actualizați **AAPS** folosind un APK construit cu același keystore, nu ar trebui să fie nevoie să urmați acest proces. Totuși, se recomandă să creați o copie de rezervă înainte de a aplica actualizarea._

Dacă actualizați **AAPS** după ce ați pierdut sau înlocuit keystore-ul original (de exemplu, folosind un computer nou pentru construire, fără a transfera keystore-ul), asigurați-vă că salvați toate setările conform descrierii de mai sus, apoi dezinstalați versiunea existentă de **AAPS** de pe telefon. Consultați [Reinstalarea AAPS cu un keystore nou](#reinstall-aaps) pentru procedura completă.

Dacă este nevoie, [configurați receptorul sursei CGM/glicemie](../Getting-Started/CompatiblesCgms.md) înainte de pașii de mai jos

(ExportImportSettings-tubeless-pumps)=
```{admonition} Tubeless pumps (Omnipod and Medtrum) users
:class: warning
Fișierul **Preferințe** conține sesiunea pompei (pod-ului) sau a plasturelui care era activ(ă) când ați făcut exportarea.
- **Exportați imediat după fiecare activare a unei pompe (pod) sau a unui plasture** și copiați fișierul de pe telefon.
- **Același telefon, pompa încă în funcțiune:** lăsați **Înlocuiți și setările pompei** nebifat. Pompa dumneavoastră curentă este păstrată și se importă doar celelalte setări.
- **Telefon nou care preia pompa:** bifați **Înlocuiți și setările pompei** și folosiți doar un fișier exportat în timpul pompei pe care o purtați acum. Un fișier de la o pompă anterioară înlocuiește sesiunea pompei curente și va trebui să porniți o pompă nouă.
- **O sesiune veche a pompei a fost importată din greșeală:** **AAPS** încearcă mereu să contacteze acea pompă și nu puteți activa una nouă. Dezactivați-o; dacă nu reușește, eliminați-o (vezi, de exemplu, [Eliminarea unui pod](#omnipod-dash-discard-pod) pentru Omnipod DASH).
```

```{admonition} Pump settings are kept unless you say otherwise
:class: note
Implicit, o importare nu modifică setările pompei: pompa selectată în **Configurație**, asocierea ei și toate celelalte setări ale ei rămân așa cum sunt pe acest telefon. Bifați **Înlocuiți și setările pompei** pe ecranul de importare doar când restaurați pe un telefon nou care trebuie să preia aceeași pompă. Setările care nu se află în fișier nu sunt niciodată șterse de o importare.
```

1. Folosind copia de rezervă a APK de mai sus, urmați instrucțiunile pentru o [instalare nouă](../SettingUpAaps/TransferringAndInstallingAaps.md)

2. Porniți **AAPS** și permiteți toate permisiunile solicitate

3. Ieșiți din asistentul de configurare. Vom importa toate setările necesare din copia de rezervă a **Setărilor**

4. Din ecranul principal **AAPS**, apăsați **Acordați** și permiteți toate permisiunile listate în panoul **Permisiuni necesare** din partea de sus

5. Din ecranul principal **AAPS**, setați parola principală în [Setări > Protecție](#Preferences-master-password) la aceeași parolă pe care ați folosit-o pentru copiile de rezervă.

6. Dacă nu ați făcut-o deja, [setați **Dosar AAPS**](#preferences-maintenance-logdirectory): din ecranul principal **AAPS**, deschideți **meniul** (☰) > **Mentenanță** > **Dosar AAPS**.

7. Din ecranul principal **AAPS**, deschideți **meniul** (☰) > **Mentenanță** > **Exportați setările** > introduceți parola principală setată mai sus > **OK**. Aceasta va crea dosarul de preferințe dacă nu există deja pe telefonul dumneavoastră.

8. Descărcați de pe platforma cloud copia de rezervă a fișierului dumneavoastră **Preferințe**.

9. Folosiți managerul de fișiere (numit de obicei „Fișiere” sau „Fișierele mele”) pentru a muta fișierul din descărcări în `/internal storage/AAPS/preferences`, dacă **Dosar AAPS** a fost setat la `/internal storage/AAPS`

10. Din ecranul principal **AAPS**, deschideți **meniul** (☰) > **Mentenanță** și apăsați **Importați setări**. Selectați fișierul de preferințe din care doriți să restaurați (cel mai nou este primul). Asigurați-vă că selectați fișierul de preferințe corect; vor fi afișate toate fișierele .json din dosarul de preferințe (sau din dosarul cloud, cu **Cloud**).

    ![Lista fișierelor de setări de importat](../images/Maintenance/import_settings_files.png)

    **AAPS** afișează detaliile fișierului. Introduceți parola principală setată mai sus și apăsați **Decriptați & Revizuiți**.

11. După ce fișierul este decriptat, decideți ce faceți cu setările pompei. Pe un telefon nou care preia aceeași pompă, bifați **Înlocuiți și setările pompei**, astfel încât asocierea și setările pompei să provină din fișier. Lăsați caseta nebifată pentru a păstra pompa cu care este deja asociat acest telefon. Apoi apăsați **Importați**.

    ![Fișierul de setări decriptat, cu caseta Înlocuiți și setările pompei și butonul Importați](../images/Maintenance/import_settings_review.png)

12. **AAPS** întreabă **Aplicați setările importate?** și vă spune câte setări se vor modifica și, dacă ați lăsat caseta nebifată, câte setări ale pompei sunt păstrate. Nu s-a scris nimic încă, deci **Anulați** lasă telefonul exact așa cum era. Apăsați **OK** pentru a aplica.

    ![Dialogul „Aplicați setările importate?”](../images/Maintenance/import_settings_apply.png)

13. **AAPS** aplică imediat setările importate, fără repornire. Sunt repornite doar modulele ale căror setări s-au schimbat. În timpul acestei operații, **AAPS** afișează **Se aplică setările…**; dacă pompa este ocupată, afișează **Se așteaptă pompa…** și aplică setările când pompa este liberă. Dacă pompa este încă ocupată după un minut, **AAPS** oferă posibilitatea de a încerca din nou. Un mesaj **Setări aplicate** confirmă că setările importate sunt în uz. Orice tratament pe care l-ați pus în coadă în timpul importului este eliminat, iar **AAPS** vă anunță că a fost anulat, astfel încât nimic nu este trimis de două ori către pompă.

    ![Mesajul Setări aplicate](../images/Maintenance/import_settings_applied.png)

Dacă fișierul a selectat o pompă pe care această versiune de **AAPS** nu o are, **AAPS** trece la **Pompă virtuală** și vă anunță. Selectați din nou pompa în **Configurație** și verificați setările ei.

14. Doar pentru utilizatorii de pompe fără tub (Omnipod și Medtrum) - dacă ați bifat **Înlocuiți și setările pompei** și **Preferințele** dumneavoastră nu au fost salvate de la aceeași pompă (pod) pe care o folosiți acum, va trebui să porniți o pompă nouă pentru a începe administrarea insulinei.

**Depanare:** dacă nu puteți seta un profil activ din ecranul principal **AAPS**, deschideți **meniul** (☰) din stânga sus > **Configurație** > **Pompă** > comutați la **Pompă virtuală** > apoi reveniți la tipul dumneavoastră de pompă

(ExportImportSettings-import-from-aaps-3)=

### Importarea unui fișier de setări din AAPS 3.x

Puteți importa un fișier de setări exportat din **AAPS** 3.3 sau 3.4 urmând aceiași pași. Fișierul trebuie să fie un export criptat (protejat cu parola principală).

- În lista de fișiere, **AAPS** avertizează că fișierul provine dintr-o versiune majoră diferită. Este normal: verificați setările după importare.
- Setările care au fost redenumite în **AAPS** v4 sunt convertite când apăsați **OK**. Nimic nu este modificat înainte de aceasta.
- Numărul de setări afișat în **Aplicați setările importate?** poate fi mai mic decât numărul de setări care sunt modificate de fapt.
- Profilurile dumneavoastră, modulele selectate în **Configurație**, obiectivele și modul buclei sunt importate. Dacă foloseați modulul **ISF dinamic**, **AAPS** selectează **SMB** și activează **ISF dinamic**.
- Insulina dumneavoastră nu este importată. După importare, verificați insulina marcată **ACTIV** în **Gestionați → Setări insulină**, vezi [Insulina în uz nu poate fi editată](#v4changes-active-insulin).
- Un fișier din **AAPS** 3.3 conține încă vechile date de conectare la Tidepool. Acestea sunt eliminate și trebuie să [vă conectați la Tidepool](../SettingUpAaps/Tidepool.md) din nou.
- Setările care țin de acest telefon, de exemplu până unde a ajuns sincronizarea cu Nightscout, xDrip+ sau Tidepool, nu sunt importate niciodată. Setările pe care această versiune de **AAPS** nu le cunoaște sunt ignorate.

### Notă pentru utilizatorii Dana RS

- Dacă ați bifat **Înlocuiți și setările pompei**, se importă și setările de conectare a pompei: **AAPS** de pe telefonul nou va „cunoaște” deja pompa și, prin urmare, nu va porni o căutare Bluetooth.
- Vă rugăm să conectați manual noul telefon și pompa.