# Construire AAPS

## Construiți aplicația, nu o descărcați

**Aplicația AAPS (un fișier apk) nu este disponibilă pentru descărcare, din cauza reglementărilor privind dispozitivele medicale. Este legal să construiți aplicația pentru uz propriu, dar nu aveți voie să dați o copie altor persoane!**

Pentru detalii, consultați [FAQ pentru cei care folosesc bucla](../UsefulLinks/FAQ.md).

---

Pentru construirea aplicației AAPS sunt disponibile trei metode:

### Construire cu un browser (recomandat)

Puteți construi aplicația într-un browser web, folosind GitHub Actions. De pe un telefon Android, pagina de configurare [AAPS Builder](#aaps-builder) vă ghidează pas cu pas, iar dumneavoastră porniți fiecare construire. De pe un computer sau un iPhone puteți construi și cu un fork și puteți salva aplicația în Google Drive.

**[Urmați aceste instrucțiuni.](./BrowserBuild.md)**

----

### Construire cu Android Studio

Puteți construi aplicația cu calculatorul dumneavoastră folosind Android Studio. Aceasta era înainte singura opțiune de construire; în prezent, Android Studio este folosit mai ales de dezvoltatorii care intenționează să facă modificări în cod.

**[Urmați aceste instrucțiuni.](./ComputerBuild.md)**

----

### Construire din linia de comandă

Această opțiune este destinată celor care preferă să construiască AAPS în linia de comandă locală, fără a instala Android Studio.

**[Urmați aceste instrucțiuni.](./CLIBuild.md)**

----

(building-aaps-troubleshooting)=
## Dacă construirea eșuează

Fiecare metodă de construire are propria secțiune de depanare:

* **AAPS Builder**: [Depanare AAPS Builder](#aaps-builder-troubleshooting)
* **Construire în browser** de pe un computer sau un iPhone: [Construirea în browser: depanare](#aaps-ci-troubleshooting)
* **Android Studio**: [Depanare Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)

Ați pierdut keystore-ul sau parola acestuia? Consultați [Reinstalarea AAPS cu un keystore nou](#reinstall-aaps).

Dacă aplicația este construită, dar nu se instalează pe telefon, consultați [Transferul și instalarea AAPS pe telefonul dumneavoastră inteligent](TransferringAndInstallingAaps.md).

Dacă problema dumneavoastră nu este listată, consultați [Unde pot primi ajutor?](../GettingHelp/WhereCanIGetHelp.md).
