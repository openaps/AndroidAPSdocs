# Actualizarea cu un browser (fork)

```{tip}
Ați construit AAPS cu **AAPS Builder**? Nu aveți nevoie de această pagină: consultați [Actualizarea AAPS cu AAPS Builder](#aaps-builder-updates).
```

## Construiți aplicația, nu o descărcați

**AAPS** nu poate fi descărcată, din cauza reglementărilor privind dispozitivele medicale. Este legal să construiți aplicația pentru uz propriu, dar nu aveți voie să dați o copie altor persoane! Pentru detalii, consultați [FAQ pentru cei care folosesc bucla](../UsefulLinks/FAQ.md).

```{note}
Dacă doriți să actualizați **AAPS** cu un browser pentru prima dată: copiați fișierul keystore de rezervă în Google Drive. Apoi urmați [procedura Browser Build **AAPS**](../SettingUpAaps/BrowserBuild.md) în locul acestui ghid. În loc să creați un keystore nou, trebuie să selectați keystore-ul pe care l-ați copiat de pe computer.
Această operațiune este obligatorie doar prima dată; pentru actualizările următoare puteți urma acest ghid.
```

```{tip}
**Treceți la AAPS Builder?** [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) este construirea în browser mai simplă: nu trebuie să sincronizați un fork, iar aplicația se descarcă direct de pe GitHub. Nu este obligatoriu să treceți la el: acest ghid continuă să funcționeze. Dacă treceți la el, mai întâi luați o copie a keystore-ului din fork-ul dumneavoastră, așa cum este explicat în [Dacă ați folosit construirea anterioară în browser](#aaps-builder-from-fork). Altfel, noua construire nu poate actualiza AAPS de pe telefonul dumneavoastră.
```

## Prezentare generală a actualizării AAPS la o versiune nouă, folosind un browser

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

Dacă întâmpinați probleme, consultați pagina separată [Construirea în browser: depanare](../GettingHelp/BrowserBuildTroubleshooting.md).

### Exportați setările

Exportați setările din versiunea **AAPS** existentă pe telefonul dumneavoastră. Poate nu veți avea nevoie de ele, dar mai bine prevenim decât să regretăm.

Dacă nu vă amintiți cum se face acest lucru, consultați pagina [Exportarea și importarea setărilor](ExportImportSettings.md).

(Update-to-new-version-update-your-repo)=
### Actualizați depozitul GitHub

[Autentificați-vă în GitHub](https://github.com/login).

1. Selectați Repositories.
2. Derulați în jos și selectați propriul depozit AndroidAPS.

![Selectați depozitul AndroidAPS](../images/update/CI/GitHubUpdate1.png)

3. Verificați că folosiți propria copie a AndroidAPS (Forked from nightscout/AndroidAPS)
4. Apăsați Sync Fork pentru a o actualiza (numărul de commit-uri rămase în urmă poate fi diferit de cel din imagine)



![Sincronizarea depozitului AndroidAPS](../images/update/CI/GitHubUpdate2.png)

5. Apăsați Update Branch

![Actualizarea depozitului AndroidAPS](../images/update/CI/GitHubUpdate3.png)

Notă: dacă ați modificat din greșeală copia dumneavoastră a AndroidAPS, veți vedea acest ecran. Eliminați toate modificările (commit-urile) pentru a reveni la versiunea lansată.

![Eliminarea modificărilor nedorite](../images/update/CI/GitHubUpdate4.png)

Ați sincronizat (actualizat) acum copia dumneavoastră cu cea mai recentă versiune a **AAPS**. Foarte bine.

![Depozit sincronizat](../images/update/CI/GitHubUpdate5.png)

### Rulați fluxul de lucru pentru a construi APK-ul semnat

1. În copia dumneavoastră GitHub a AndroidAPS, selectați Actions.
2. Extindeți All Workflows.
3. Selectați AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Derulați în jos și apăsați Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. Lăsați ramura setată pe master. În **Select AAPS Version**, verificați că este selectată **4.0.1**, cea mai nouă versiune, din partea de sus a listei. Dacă fork-ul dumneavoastră nu este actualizat, versiunea preselectată este una mai veche: dacă rulați fluxul de lucru cu formularul așa cum se deschide, construiți din nou acea versiune veche și aplicația nu este actualizată. Alegeți [varianta](#browserbuild-variant) (fullRelease), apoi apăsați Run workflow.

   ```{note}
   Lista de versiuni face parte din fluxul de lucru din fork-ul dumneavoastră. Dacă **4.0.1** lipsește, fork-ul dumneavoastră nu este încă sincronizat: reveniți la [Actualizați depozitul GitHub](#Update-to-new-version-update-your-repo).
   ```



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. Veți vedea mesajul Workflow run was successfully requested. Reîncărcați pagina din browser și veți putea urmări progresul construirii. Când acțiunea se termină, acțiunea AAPS CI va afișa o bifă verde. Ați construit cu succes versiunea actualizată a **AAPS**. Aceasta înseamnă că APK-urile pentru dispozitivul principal și pentru ceas (Wear) sunt acum salvate direct în Google Drive (ca mai jos). APK-ul AAPSClient poate fi descărcat din Github > nightscout > AndroidAPS [de aici](https://github.com/nightscout/AndroidAPS/releases)


![Urmărirea fluxului de lucru](../images/update/CI/GitHubActions4.png)


### Instalați APK-ul AAPS

1. Deschideți Google Drive
2. Navigați în AAPS, selectați dosarul noii versiuni și veți găsi atât versiunea pentru telefon, cât și cea pentru ceas (Wear).

![Locația în Google Drive](../images/update/CI/GitHubActions5.png)

```{note}
Din septembrie 2026, [verificarea dezvoltatorilor Android](#android-developer-verification) de la Google poate bloca instalarea APK-ului prin apăsarea fișierului, în funcție de țara dumneavoastră. Soluții gratuite sunt explicate pe acea pagină.
```

Continuați [aici](#Update-to-new-version-check-aaps-version-on-phone)

(update-browser-build-troubleshooting)=

## Depanare

Dacă ceva nu merge bine, nu intrați în panică.

Respirați adânc!

Apoi verificați dacă problema dumneavoastră este deja documentată: consultați [Depanare AAPS Builder](#aaps-builder-troubleshooting) dacă construiți cu **AAPS Builder**, sau [Construirea în browser: depanare](#aaps-ci-troubleshooting) în caz contrar.

Dacă aveți nevoie de ajutor suplimentar, apelați la alți utilizatori **AAPS** pe [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) sau [Discord](https://discord.gg/4fQUWHZ4Mw).
