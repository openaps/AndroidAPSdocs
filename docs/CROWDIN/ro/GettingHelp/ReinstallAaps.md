(reinstall-aaps)=
# Reinstalarea AAPS cu un keystore nou

Fiecare apk **AAPS** este semnat cu un **keystore**. O actualizare se instalează peste **AAPS** existent numai dacă este semnată cu **același keystore**: atunci toate setările și datele dumneavoastră sunt păstrate. De aceea se recomandă să păstrați keystore-ul și parola acestuia într-un loc sigur.

Dacă încercați să instalați un apk semnat cu un alt keystore decât cel anterior, veți primi un mesaj de eroare care explică faptul că instalarea a eșuat!

(reinstall-aaps-when)=
## Când trebuie să reinstalați?

Trebuie să dezinstalați și să reinstalați **AAPS** atunci când noul apk este semnat cu un alt keystore, de exemplu:

- Nu vă găsiți vechiul keystore sau parola acestuia.
- Ați creat un keystore nou, de exemplu cu [Opțiunea 1 a construirii în browser](../SettingUpAaps/BrowserBuildKeystore.md) sau cu **Create a new key** în [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md).
- Construiți pe un computer nou și nu ați copiat keystore-ul pe acesta.

Dacă încă aveți keystore-ul, nu aveți nevoie de această pagină: reutilizați-l și [actualizați **AAPS**](../Maintenance/UpdateToNewVersion.md) direct peste versiunea existentă.

(reinstall-aaps-before)=
## Înainte de a începe

- Dezinstalarea **AAPS** șterge toate setările, [obiectivele](../SettingUpAaps/CompletingTheObjectives.md) și conexiunea curentă cu pompa. Le recuperați importând **fișierul de setări**, așa că asigurați-vă că aveți unul recent.
- Fișierul de setări nu conține istoricul tratamentelor și al glicemiei. Dacă încărcați date în [Nightscout](../SettingUpAaps/SettingUpTheReportingServer.md), le puteți încărca înapoi după reinstalare (pasul 8).
- Aveți nevoie de [**parola principală**](#Preferences-master-password): fișierul de setări este criptat cu ea. Resetarea unei parole principale uitate nu ajută aici: un fișier de setări poate fi importat doar cu parola cu care a fost exportat (consultați [Cum resetez parola principală?](#FAQ-reset-master-password)).
- **Utilizatori Omnipod și Medtrum:** citiți mai întâi [Pompe fără tub](#ExportImportSettings-tubeless-pumps). Fișierul de setări trebuie să fi fost exportat în timpul pompei (pod) sau al plasturelui pe care îl purtați acum.
- Dacă este nevoie, [configurați receptorul sursei CGM/glicemie](../Getting-Started/CompatiblesCgms.md) înainte de a începe.

(reinstall-aaps-steps)=
## Pași

Imaginile arată trecerea de la **AAPS** 3.4 (pașii 1-3) la **AAPS** 4 (pașii 6-8). Alte versiuni arată ușor diferit.

(reinstall-aaps-export)=
### 1. Exportați setările

Exportați setările cu **AAPS** instalat în prezent pe telefonul dumneavoastră. Pentru detalii, consultați [Exportarea setărilor](#ExportImportSettings-Settings-Export).

În **AAPS** 3.4: deschideți **Mentenanță** și apăsați **Opțiuni de exportare**. Sub **Setări utilizator**, bifați **Stocare locală** și apăsați **OK**.

*Notă: puteți folosi și [stocarea în cloud](#preferences-maintenance-cloud) pentru o copie de siguranță: este o idee bună, dar păstrați și stocarea locală pentru a recupera rapid setările.*

![Opțiuni de exportare cu Setări utilizator pe Stocare locală](../images/ReinstallAaps/reinstall_export_options_local.png)

Butonul afișează acum **Exportați setările (local)**. Atingeți-l.

![Mentenanță cu butonul Exportați setările (local)](../images/ReinstallAaps/reinstall_export_settings_local.png)

**AAPS** afișează numele fișierului pe care îl va crea. Apăsați **OK**, introduceți parola principală și apăsați **OK**.

![Confirmarea exportului setărilor cu numele fișierului](../images/ReinstallAaps/reinstall_export_confirm.png)

În **AAPS** 4: deschideți **Mentenanță**, selectați chip-ul **Local** de lângă **Exportați setările** și apăsați **Exportați setările**.

(reinstall-aaps-copy)=
### 2. Copiați fișierul de setări de pe telefon

Fișierul se află în dosarul **preferences** din [dosarul **AAPS**](#SetupWizard-StoragePermission) și are un nume de forma `2026-10-13_222735_full.json`. Copiați-l sau încărcați-l într-o locație externă (de exemplu computerul dumneavoastră, un serviciu de stocare în cloud...). În mod normal, fișierul rămâne pe telefon după dezinstalare, dar păstrați o copie în altă parte, pentru orice eventualitate.

(reinstall-aaps-nightscout-before)=
### 3. Sincronizați cu Nightscout

Acest pas nu este obligatoriu, dar este recomandat dacă folosiți [DynISF](#Open-APS-features-DynamicISF): vă permite să reluați direct cu setările curente, în loc să așteptați 5 zile pentru a construi datele necesare modulului. NSClient V3 trebuie să fie [activat și configurat](../SettingUpAaps/SettingUpTheReportingServer.md).

Asigurați-vă că Nightscout are toate datele dumneavoastră înainte de dezinstalare.

Deschideți **NSClient**, apăsați butonul **Sincronizare completă** din partea de jos a ecranului, apoi **OK**.

![Ecranul NSClient cu butonul Sincronizare completă](../images/ReinstallAaps/reinstall_ns_fullsync_menu_before.png)

*Notă: timpul necesar depinde de serviciul de găzduire Nightscout.*

![Confirmarea sincronizării complete](../images/ReinstallAaps/reinstall_ns_fullsync_confirm.png)

**AAPS** vă propune apoi să curețe baza de date. **OK** elimină de pe telefon datele mai vechi de 3 luni, ceea ce face sincronizarea mult mai rapidă. **Anulați** sincronizează fără curățare. Baza de date de pe telefon este oricum ștearsă la dezinstalare, deci ambele variante sunt bune.

![Întrebarea despre curățarea bazei de date](../images/ReinstallAaps/reinstall_ns_fullsync_cleanup.png)

Lăsați **AAPS** să ruleze până se termină sincronizarea.

(reinstall-aaps-build)=
### 4. Construiți noul apk

[Construiți](../SettingUpAaps/BuildingAaps.md) un nou apk semnat cu noul dumneavoastră keystore și transferați-l pe telefon.

(reinstall-aaps-uninstall)=
### 5. Dezinstalați AAPS

În **Setări** > **Aplicații** > **AAPS** ale telefonului dumneavoastră, apăsați **Dezinstalați** și confirmați cu **OK**.

![Informații despre aplicația AAPS cu butonul Dezinstalați](../images/ReinstallAaps/reinstall_uninstall_appinfo.png)

(reinstall-aaps-install)=
### 6. Instalați și porniți noul AAPS

[Instalați](../SettingUpAaps/TransferringAndInstallingAaps.md) noul apk și porniți **AAPS**. [Asistentul de configurare](../SettingUpAaps/SetupWizard.md) cere permisiunile de care are nevoie **AAPS**: apăsați **Acordați** pentru fiecare dintre ele. Aceasta dezactivează din nou și [optimizarea bateriei](#setup-wizard-bluetooth-battery-optimisation).

![Lista Permisiuni necesare din asistentul de configurare](../images/ReinstallAaps/reinstall_permissions.png)

Pentru **Dosar AAPS**, selectați același dosar **AAPS** ca înainte (cel care conține dosarul **preferences**), apăsați **Folosiți acest dosar** și **Permiteți**.

![Selectarea dosarului AAPS existent](../images/ReinstallAaps/reinstall_aaps_directory.png)

Când **AAPS** găsește setările exportate, asistentul de configurare afișează ecranul [Setări salvate găsite](#setup-wizard-import-settings), de unde le puteți importa. Puteți și să închideți asistentul și să importați din **Mentenanță**, așa cum este descris mai jos.

(reinstall-aaps-import)=
### 7. Importați setările

Dacă fișierul de setări nu mai este pe telefon, copiați-l înapoi în dosarul **preferences** din dosarul **AAPS**.

Deschideți meniul (☰) > **Mentenanță**, selectați chip-ul **Local** de lângă **Importați setări** și apăsați **Importați setări**.

![Mentenanță cu Importați setări](../images/ReinstallAaps/reinstall_maintenance_import.png)

Lista arată fiecare fișier cu versiunea sa de **AAPS** și cât de vechi este. Alegeți fișierul pe care l-ați exportat la pasul 1.

![Lista fișierelor de setări de importat](../images/ReinstallAaps/reinstall_import_file_list.png)

Nu trebuie să setați mai întâi o parolă principală în noul **AAPS**. Introduceți în **Parolă de decriptare** parola principală folosită la export și apăsați **Decriptați**. **Fișierul a fost criptat cu o parolă diferită** este normal: noul **AAPS** nu cunoaște încă parola dumneavoastră. Importul o restaurează împreună cu celelalte setări.

![Parola de decriptare pentru fișierul de setări](../images/ReinstallAaps/reinstall_import_password.png)

Bifați **Înlocuiți și setările pompei**: fără aceasta, pompa și setările ei nu sunt restaurate. Utilizatori Omnipod și Medtrum: bifați-o numai dacă fișierul a fost exportat în timpul pompei (pod) sau al plasturelui actual (consultați [Pompe fără tub](#ExportImportSettings-tubeless-pumps)).

![Înlocuiți și setările pompei, bifat](../images/ReinstallAaps/reinstall_import_replace_pump.png)

Apăsați **Importați**, apoi **OK** pentru a aplica setările și din nou **OK** la **Setări aplicate**.

![Confirmarea aplicării setărilor importate](../images/ReinstallAaps/reinstall_import_apply.png)

(reinstall-aaps-nightscout-after)=
### 8. Recuperați istoricul din Nightscout

Deschideți meniul (☰) > [**Configurație**](../SettingUpAaps/ChangeAapsConfiguration.md) > **Comunicare** și apăsați **Deschideți modulul** sub **NSClientV3**. Verificați că starea arată **Conectat**. Dacă nu, consultați [Depanare NSClient](TroubleshootingNsClient.md).

![Comunicare cu butonul Deschideți modulul pentru NSClientV3](../images/ReinstallAaps/reinstall_ns_open_plugin.png)

Apăsați butonul **Sincronizare completă** din partea de jos a ecranului și **OK**. Baza de date este nouă, așa că puteți răspunde la întrebarea despre curățare în oricare variantă.

![Ecranul NSClientV3 cu butonul Sincronizare completă](../images/ReinstallAaps/reinstall_ns_fullsync_menu_after.png)

**AAPS** încarcă datele dumneavoastră din Nightscout. Jurnalul arată **Full sync finished** când s-a terminat.

Sincronizarea completă preia numai datele pe care un dispozitiv principal **AAPS** le-a scris în Nightscout. Dacă jurnalul spune „*No records of an AAPS master found, only food is taken*” (nu s-au găsit înregistrări ale unui dispozitiv principal AAPS, se preia doar mâncarea), vedeți [Sincronizarea completă nu încarcă nimic sau încarcă doar mâncarea](#troubleshooting-nsclient-full-sync-nothing).

![Jurnalul NSClientV3 cu Full sync finished](../images/ReinstallAaps/reinstall_ns_fullsync_finished.png)

(reinstall-aaps-check)=
### 9. Verificați și continuați să folosiți bucla

Verificați că pompa este conectată și că valorile CGM ajung, apoi continuați să folosiți bucla.

(reinstall-aaps-afterwards)=
## După aceea

Folosiți întotdeauna noul keystore de acum înainte și păstrați-l împreună cu parola lui într-un loc sigur, în afara telefonului. Consultați [Crearea copiilor de siguranță](../Maintenance/ExportImportSettings.md).
