(github-build-apk)=

# Construire în browser – Pasul 4: Construirea APK-ului

```{note}
Acesta este **Pasul 4** din [Construire în browser](BrowserBuild.md). Mai întâi finalizați [Pasul 3 – Autorizarea Google Drive](BrowserBuildGoogleDrive.md).
```

## AAPS-CI GitHub Actions pentru construirea APK-ului AAPS
 - Potrivit pentru utilizatorii obișnuiți.

```{tab-set}

:::{tab-item} Wiki
### Rulați workflow-ul pentru a construi APK-ul semnat

1. În copia dumneavoastră GitHub a AndroidAPS, selectați Actions.
2. Extindeți All Workflows.
3. Selectați AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Derulați în jos și apăsați Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. Lăsați **Use workflow from** (folosiți workflow-ul din) pe ramura master. În **Select AAPS Version** (selectați versiunea AAPS), selectați versiunea **AAPS** pe care doriți să o construiți (în mod normal cea mai nouă). Selectați [varianta](#browserbuild-variant) (fullRelease) și apăsați Run workflow (rulare workflow).



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. Veți vedea mesajul Workflow run was successfully requested. Reîncărcați pagina din browser și veți putea urmări progresul construirii. Când acțiunea se termină, acțiunea AAPS CI va afișa o bifă verde. Ați construit cu succes versiunea actualizată a AAPS.

![Monitor Workflow](../images/update/CI/GitHubActions4.png)

### Instalarea APK-ului AAPS

1. Deschideți Google Drive
2. Navigați în AAPS, selectați dosarul noii versiuni și veți găsi atât versiunea pentru telefon, cât și cea pentru ceas (Wear).

![Google Drive Location](../images/update/CI/GitHubActions5.png)
:::

:::{tab-item} Video
<div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
  <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
    <iframe
      src="https://geo.dailymotion.com/player/x9rdwms.html?video=x9rdwms&loop=true&mute=true"
      loading="lazy"
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      frameborder="0"
      allowfullscreen>
    </iframe>
  </div>
</div>
:::  

```

## Selectarea versiunii de construit

**Cu metoda din browser se construiesc doar versiunile AAPS de la 3.3.2.1 în sus.**

Apăsați **Select AAPS Version** (selectați versiunea AAPS) și alegeți versiunea de construit. Cea mai nouă versiune este în partea de sus a listei.

![Lista Select AAPS Version](../images/Building-the-App/CI/BrowserBuildVariant2.png)

(browserbuild-variant)=

## Selectarea variantei de construire

*Notă: atât aplicația Android, cât și aplicația Android Wear (ceas) vor fi construite automat.*

  - Selectați varianta de care aveți nevoie:
    - fullRelease: pentru utilizarea obișnuită cu pompa, cu funcționalitate completă.
    - [aapsclientRelease, aapsclient2Release, aapsclient3Release](#RemoteControl_aapsclient): pentru însoțitori (necesită [Nightscout](../SettingUpAaps/Nightscout.md)). `aapsclient3Release` construiește **AAPSClient3**, disponibil începând cu versiunea 4.0 a **AAPS** (vedeți [Despre AAPSClient, AAPSClient2 și AAPSClient3](#remotecontrol-aapsclient-versions)).
    - pumpcontrolRelease: pentru a înlocui aplicația sau controlerul pompei dumneavoastră

![](../images/Building-the-App/CI/BrowserBuildVariant3.png)

Variantele care se termină cu „Debug” indică faptul că APK-ul va fi construit în modul de depanare, util dezvoltatorilor pentru depanare.

<!-- If you want to test the items in a pull request has been moved to dev page /AdvancedOptions/DevBranch.md -->

----

După ce construirea reușește, fișierul apk este salvat în Google Drive. Continuați cu [Transferul și instalarea AAPS](TransferringAndInstallingAaps.md).

```{note}
Din septembrie 2026, [verificarea dezvoltatorilor Android](#android-developer-verification) de la Google poate bloca instalarea APK-ului prin apăsarea fișierului, în funcție de țara dumneavoastră. Soluții gratuite sunt explicate pe acea pagină.
```

Dacă construirea eșuează, mai întâi [aflați ce nu a mers în jurnalul de construire](#aaps-ci-read-the-logs), apoi consultați [Construire în browser: depanare](../GettingHelp/BrowserBuildTroubleshooting.md). Pentru a include o anumită modificare în construirea dumneavoastră, vedeți [alegerea unei modificări (cherry-pick)](#github-cherry-pick).
