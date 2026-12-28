# Actualizarea la o versiune sau ramură nouă

## Construiți aplicația, nu o descărcați

**AAPS** nu poate fi descărcată, din cauza reglementărilor privind dispozitivele medicale. Este legal să construiți aplicația pentru uz propriu, dar nu aveți voie să dați o copie altor persoane! Pentru detalii, consultați [FAQ pentru cei care folosesc bucla](../UsefulLinks/FAQ.md).

## Note importante

- Vă rugăm să actualizați la noua versiune a **AAPS** cât mai curând după lansarea ei.
- Când este disponibilă o versiune nouă, veți primi în aplicația **AAPS** un banner de informare despre noua versiune.
- Noua versiune va fi anunțată și pe Facebook în momentul lansării.
- După lansare, citiți cu atenție [Note de lansare](ReleaseNotes.md) și clarificați eventualele nelămuriri cu comunitatea pe Facebook sau Discord, înainte de a face actualizarea.
- Actualizați de la **AAPS** 3.x? Citiți mai întâi [Ce s-a schimbat în AAPS v4](V4Changes.md): acolo sunt listate funcțiile care au fost mutate, redenumite sau eliminate.
- Nu uitați să [exportați setările](ExportImportSettings.md). Dacă trebuie să le importați din nou după actualizare (de exemplu, după o reinstalare cu un keystore nou), alegeți dacă se înlocuiesc și setările pompei.

## Actualizarea AAPS cu construirea în browser

Ați construit deja aplicația AAPS cu un browser? Urmați instrucțiunile pentru metoda pe care ați folosit-o:

- **AAPS Builder**: construiți din pagina **Build AAPS** a depozitului dumneavoastră privat (de obicei numit `my-aaps`) și descărcați aplicația de pe GitHub. Urmați [Actualizarea AAPS cu AAPS Builder](#aaps-builder-updates). Nu există niciun fork de sincronizat.
- **Fork și fișier de pregătire**: rulați fluxul de lucru **AAPS-CI** în propria copie (fork) a AndroidAPS, un depozit numit `AndroidAPS` din contul dumneavoastră GitHub, iar aplicația ajunge în Google Drive. Urmați [Actualizarea cu un browser (fork)](./UpdateBrowserBuild.md).

## Actualizarea AAPS cu Android Studio

Urmați [aceste instrucțiuni](./UpdateComputerBuild.md).

## Actualizarea AAPS din linia de comandă

Folosiți [aceleași instrucțiuni](../SettingUpAaps/CLIBuild.md) ca la construirea anterioară a AAPS, dar descărcați modificările noi cu git.

(Update-to-new-version-check-aaps-version-on-phone)=

## După actualizare

Acești pași sunt aceiași pentru orice metodă de construire. Verificați în [Note de lansare](../Maintenance/ReleaseNotes.md) dacă există instrucțiuni specifice după actualizare.

După ce ați instalat noul APK:

- puteți verifica versiunea **AAPS** pe telefon deschizând **meniul** (☰) din stânga sus și apoi **Despre** (ca în captura de ecran de mai jos). Versiunea actuală a **AAPS** poate fi văzută;
- dacă a trebuit să dezinstalați mai întâi **AAPS**, asigurați-vă că ați importat setările; și
- verificați setările **AAPS** din **Setări** și asigurați-vă că sunt în continuare corecte.

![Dialogul Despre cu versiunea AAPS instalată](../images/update/about_dialog_version.png)