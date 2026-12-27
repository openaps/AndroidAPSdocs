(browser-build)=

# Construirea în browser

Construirea AAPS cu GitHub Actions.

**Versiunea minimă AAPS acceptată este 3.3.2.1.**

## Construiți aplicația, nu o descărcați

**Aplicația AAPS (un fișier apk) nu este disponibilă pentru descărcare, din cauza reglementărilor privind dispozitivele medicale. Este legal să construiți aplicația pentru uz propriu, dar nu aveți voie să dați o copie altor persoane!**

Pentru detalii, consultați [FAQ pentru cei care folosesc bucla](../UsefulLinks/FAQ.md).

(Building-APK-without-a-computer)=

## Alegeți cum construiți aplicația

Alegeți metoda potrivită pentru dispozitivul de pe care construiți:

### Pe un telefon Android: AAPS Builder (recomandat)

O pagină de configurare vă ghidează în crearea propriului depozit privat de construire în GitHub. Nu trebuie să instalați nimic, nu aveți nevoie de fișier de pregătire, iar fiecare construire o porniți dumneavoastră. Descărcați aplicația direct de pe GitHub. Google Drive este opțional.

Funcționează și dintr-un browser de pe computer.

**→ [Construirea cu AAPS Builder](BrowserBuildAapsBuilder.md)**

### Pe un computer sau un iPhone / iPad: fork și fișier de pregătire

Faceți o copie (fork) a codului sursă AAPS în GitHub, creați keystore-ul cu un fișier de pregătire, iar aplicația construită este salvată în Google Drive. Urmați cei patru pași de mai jos.

```{note}
**Construiți deja cu un fork?** Continuați să îl actualizați așa cum este descris în [Actualizarea cu un browser](../Maintenance/UpdateBrowserBuild.md) sau treceți la AAPS Builder. Pentru a trece, obțineți mai întâi o copie a keystore-ului din fork-ul dumneavoastră: consultați [Dacă veniți de la construirea anterioară în browser](#aaps-builder-from-fork).
```

Va trebui să folosiți mai multe file în browser și să comutați între ele. Exemplu în Chrome:

![fork_aaps](../images/Building-the-App/CI/BrowserBuildTabs.png)

```{note}
Va trebui să treceți de la o filă la alta: începeți cu toate filele închise, pentru a nu vă pierde când comutați între ele.
```

#### De ce aveți nevoie

- Un **cont Google**, pentru ca aplicația construită să poată fi salvată în Google Drive.
- Un **cont GitHub** (gratuit) – îl creați la Pasul 1.
- Un **browser web** care poate ține deschise mai multe file simultan (mai jos se presupune Chrome).
- Un mic **ajutor pentru rularea fișierului de pregătire**. Ce anume aveți nevoie depinde de dispozitivul de pe care construiți – nu trebuie să instalați nimic acum, Pasul 2 vă ghidează pentru dispozitivul dumneavoastră:
  - **Computer (Windows / Mac / Linux):** Simple Web Server.
  - **iPhone / iPad:** nu este nevoie de aplicații suplimentare – folosiți aplicația Fișiere și browserul încorporate.

#### Pașii

Construirea în browser este o serie de alegeri. Urmați acești pași în ordine:

1. **[Creați fork-ul GitHub](BrowserBuildFork.md)** – faceți-vă propria copie a codului sursă AAPS.
2. **[Creați keystore-ul de semnare](BrowserBuildKeystore.md)** – decizia cheie: generați un keystore nou (Opțiunea 1) sau încărcați unul existent (Opțiunea 2), apoi urmați pagina pentru dispozitivul dumneavoastră.
3. **[Autorizați Google Drive](BrowserBuildGoogleDrive.md)** – permiteți GitHub să salveze aplicația construită în Google Drive.
4. **[Construiți APK-ul](BrowserBuildAPK.md)** – rulați fluxul de lucru GitHub Actions și alegeți versiunea și varianta.

Dacă întâmpinați probleme, consultați **[Construirea în browser: depanare](../GettingHelp/BrowserBuildTroubleshooting.md)**. Pentru operațiuni opționale cu un fork, consultați [exportarea keystore-ului](#ci-keystore-export) sau [alegerea unei modificări (cherry-pick)](#github-cherry-pick).

----

**Începeți cu [Pasul 1 – Crearea fork-ului GitHub](BrowserBuildFork.md) →**

```{toctree}
:hidden:

AAPS Builder <BrowserBuildAapsBuilder.md>
Pasul 1: Crearea fork-ului <BrowserBuildFork.md>
Pasul 2: Crearea keystore-ului <BrowserBuildKeystore.md>
Pasul 3: Autorizarea Google Drive <BrowserBuildGoogleDrive.md>
Pasul 4: Construirea APK-ului <BrowserBuildAPK.md>
```
