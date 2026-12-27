(web-installer)=

# Instalatorul web AAPS

Instalați APK-ul **AAPS** pe care l-ați construit pe telefonul dumneavoastră Android, direct din acest browser, printr-un cablu USB. Fără linie de comandă, fără nimic de descărcat. Instalate în acest mod (metoda ADB), aplicațiile sunt **scutite de verificarea dezvoltatorilor Android de către Google**.

```{admonition} This page runs entirely in your browser
:class: tip

Fișierul APK și datele telefonului dumneavoastră nu părăsesc niciodată acest computer: pagina nu poate trimite date nicăieri (politica sa *Content-Security-Policy* blochează orice încărcare; puteți verifica acest lucru în instrumentele pentru dezvoltatori ale browserului, fila Network). Folosiți această pagină numai la adresa ei oficială, indicată în pagina [Transferul și instalarea AAPS pe telefonul dumneavoastră inteligent](#android-developer-verification-web) din documentația **AAPS**.
```

<noscript>

**JavaScript este dezactivat.** Această pagină are nevoie de JavaScript pentru a comunica cu telefonul dumneavoastră.

</noscript>

<div id="aapsi-unsupported" class="aapsi-box aapsi-error" hidden>

**Acest browser nu poate comunica cu dispozitivele USB.** Deschideți această pagină în **Google Chrome**, **Microsoft Edge** sau **Opera**, pe un computer sau pe un dispozitiv Android. Firefox, Safari și toate browserele de pe iPhone nu acceptă WebUSB.

</div>

(web-installer-prepare)=

## Pasul 1 – Înainte de a începe

- **Activați depanarea USB** pe telefon (o singură dată):
  - Mergeți la **Setări** > **Despre telefon** și apăsați de șapte ori pe **Număr build**, până când telefonul confirmă că sunteți dezvoltator.
  - Reveniți în **Setări**, deschideți **Opțiuni dezvoltator** și activați **Depanare USB**.
- Conectați telefonul cu un **cablu USB care poate transfera date** (unele cabluri de încărcare nu pot transfera date: dacă telefonul nu este detectat, încercați alt cablu).
- **Închideți Android Studio** și orice alt program care folosește ADB: un singur program poate comunica cu telefonul la un moment dat.
- Pregătiți **fișierul APK AAPS** pe acest computer (pentru construirea în browser, descărcați-l mai întâi din Google Drive).

Nu aveți computer? Această pagină funcționează și din Chrome pe *un alt telefon Android*, conectat cu un cablu USB-C la USB-C.

(web-installer-connect)=

## Pasul 2 – Conectați telefonul

Apăsați butonul, apoi alegeți telefonul din lista afișată de browser.

<button class="aapsi-btn" type="button" id="aapsi-connect-btn">Conectare telefon</button> <button class="aapsi-btn aapsi-secondary" type="button" id="aapsi-disconnect-btn" hidden>Deconectare</button>

<span class="aapsi-status" id="aapsi-connect-status"></span>

<div class="aapsi-box aapsi-warn" id="aapsi-authorize-hint" hidden>

**Priviți acum telefonul:** apăsați **Permiteți** în mesajul „Permiteți depanarea USB?” și bifați *„Permiteți întotdeauna de pe acest computer”*. Nu apare? Deblocați ecranul telefonului sau deconectați și reconectați cablul.

</div>

<div id="aapsi-connect-help" hidden>

```{admonition} Telefonul nu apare sau conectarea eșuează?
:class: note

- Verificați că **Depanare USB** este activată ([pasul 1](#web-installer-prepare)) și că cablul poate transfera date.
- Închideți **Android Studio** sau rulați `adb kill-server` dacă aveți ADB instalat, apoi deconectați și reconectați telefonul.
- În Windows, un driver USB al producătorului instalat pentru telefonul dumneavoastră poate bloca și el conexiunea: deconectați alte instrumente Android și încercați din nou.
```

</div>

(web-installer-file)=

## Pasul 3 – Alegeți fișierul APK AAPS

<input type="file" id="aapsi-apk-input" accept=".apk" disabled />

<span class="aapsi-status" id="aapsi-file-status"></span>

(web-installer-install)=

## Pasul 4 – Instalare

Actualizați un **AAPS** existent? Toate setările și istoricul său sunt păstrate, exact ca la `adb install -r`.

<button class="aapsi-btn" type="button" id="aapsi-install-btn" disabled>Instalare pe telefon</button>

<div id="aapsi-progress-wrap" hidden>

<span class="aapsi-status" id="aapsi-install-status"></span>
<progress id="aapsi-install-progress" max="100" value="0"></progress>

</div>

<div class="aapsi-box aapsi-success" id="aapsi-result-success" hidden>

**AAPS este instalat.** Puteți deconecta telefonul. Dacă aceasta a fost prima dumneavoastră instalare, continuați cu [Asistent de configurare AAPS](SetupWizard.md).

</div>

<div class="aapsi-box aapsi-error" id="aapsi-result-error" hidden>

<span id="aapsi-error-message"></span>

Detalii tehnice:

<pre id="aapsi-error-details"></pre>

</div>

----

Parte a documentației **AAPS**. Construit pe bibliotecile open-source [Tango (ya-webadb)](https://github.com/yume-chan/ya-webadb) (licență MIT). Sursa paginii și instrucțiunile de construire: [openaps/AndroidAPSdocs](https://github.com/openaps/AndroidAPSdocs).

**AAPS** este un sistem DIY („fă-l singur”), nu un produs comercial: îl construiți, îl instalați și sunteți responsabil pentru el. Această pagină este oferită de comunitate, fără nicio garanție.

<div id="aapsi-msgs" hidden>

- <span data-aapsi-msg="noDetails">(fără alte detalii)</span>
- <span data-aapsi-msg="errSignature">Acest APK a fost construit cu o cheie de semnare diferită de cea a AAPS-ului deja instalat pe telefon. Folosiți același keystore ca înainte sau exportați setările AAPS și dezinstalați mai întâi vechiul AAPS (dezinstalarea pierde toate setările și istoricul său: exportați mai întâi!).</span>
- <span data-aapsi-msg="errDowngrade">Telefonul are deja o versiune mai nouă a acestei aplicații. Pentru a reveni la o versiune mai veche, exportați setările și dezinstalați mai întâi aplicația curentă.</span>
- <span data-aapsi-msg="errStorage">Nu există suficient spațiu de stocare liber pe telefon. Eliberați puțin spațiu și încercați din nou.</span>
- <span data-aapsi-msg="errInvalidApk">Telefonul nu recunoaște acest fișier ca APK valid. Verificați că ați ales fișierul corect și că descărcarea s-a terminat.</span>
- <span data-aapsi-msg="errOldSdk">Versiunea Android a acestui telefon este prea veche pentru acest APK.</span>
- <span data-aapsi-msg="errCanceled">Instalarea a fost refuzată pe telefon. Urmăriți ecranul telefonului și permiteți instalarea când vi se cere.</span>
- <span data-aapsi-msg="errBusy">Un alt program folosește conexiunea ADB a telefonului. Închideți Android Studio (sau rulați „adb kill-server”), deconectați și reconectați cablul, apoi încercați din nou.</span>
- <span data-aapsi-msg="errLost">Conexiunea cu telefonul s-a pierdut. Verificați cablul, apoi conectați-vă din nou.</span>
- <span data-aapsi-msg="errGeneric">Instalarea a eșuat. Consultați detaliile tehnice de mai jos și, dacă este nevoie, cereți ajutor pe canalele comunității AAPS.</span>
- <span data-aapsi-msg="errDisconnectedDuringInstall">Telefonul a fost deconectat în timpul instalării. Reconectați-l și încercați din nou: nimic nu s-a defectat.</span>
- <span data-aapsi-msg="waitingPick">Se așteaptă să alegeți un dispozitiv…</span>
- <span data-aapsi-msg="noDevice">Niciun dispozitiv selectat. Este activată depanarea USB și poate cablul transfera date?</span>
- <span data-aapsi-msg="connecting">Se conectează…</span>
- <span data-aapsi-msg="phoneDisconnected">Telefonul a fost deconectat.</span>
- <span data-aapsi-msg="androidDevice">Dispozitiv Android</span>
- <span data-aapsi-msg="connectedTo">Conectat la {name}.</span>
- <span data-aapsi-msg="couldNotConnect">Conectarea nu a reușit.</span>
- <span data-aapsi-msg="disconnected">Deconectat.</span>
- <span data-aapsi-msg="notApk">„{file}” nu este un fișier .apk. Alegeți APK-ul AAPS pe care l-ați construit.</span>
- <span data-aapsi-msg="emptyFile">Acest fișier este gol. Verificați descărcarea și alegeți din nou fișierul.</span>
- <span data-aapsi-msg="notRealApk">„{file}” nu pare un fișier APK real. Ați ales fișierul corect?</span>
- <span data-aapsi-msg="selected">Selectat: {file} ({size})</span>
- <span data-aapsi-msg="copying">Se copiază pe telefon… {done} din {total}</span>
- <span data-aapsi-msg="installingOnPhone">Se instalează pe telefon… (aceasta poate dura un minut)</span>
- <span data-aapsi-msg="megabytes">{n} MB</span>

</div>

<style>
  .rst-content .aapsi-btn {
    display: inline-block; margin: 4px 0; padding: 8px 18px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700;
  }
  .rst-content .aapsi-btn:hover { background: #1f6391; }
  .rst-content .aapsi-btn.aapsi-secondary { background: transparent; color: #2980b9; }
  .rst-content .aapsi-btn.aapsi-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsi-btn:disabled { opacity: .5; cursor: default; }
  .rst-content input[type="file"] { font: inherit; max-width: 100%; }
  .rst-content progress { width: 100%; height: 1.1rem; }
  .rst-content .aapsi-status { display: block; margin: 0.6rem 0; font-weight: 700; }
  .rst-content .aapsi-box { border-radius: 4px; padding: 0.7rem 1rem; margin: 0.8rem 0; border: 1px solid; }
  .rst-content .aapsi-box.aapsi-warn { background: #fff8e1; border-color: #b8860b; }
  .rst-content .aapsi-box.aapsi-error { background: #fdecea; border-color: #c62828; }
  .rst-content .aapsi-box.aapsi-success { background: #e6f4e6; border-color: #2e7d32; }
  .rst-content .aapsi-box > p:last-child { margin-bottom: 0; }
  .rst-content #aapsi-error-details { white-space: pre-wrap; font-size: 0.85rem; }
  .rst-content section.aapsi-disabled { opacity: 0.55; }
  .rst-content [hidden] { display: none !important; }
</style>

<script type="module">
// AAPS Web Installer: installs an APK onto an Android phone over USB, from the browser, using
// the ADB protocol (WebUSB). ADB installations are exempt from Google's Android developer
// verification. Deliberately kept readable and unminified so anyone can audit it.
//
// All vendor code (Tango / ya-webadb, MIT) is in _static/install-aaps/install-aaps.bundle.js;
// see /installer/README.md in the AndroidAPSdocs repository for the pinned versions and the
// reproducible build procedure.
//
// This script makes no network requests. The page's Content-Security-Policy (set in
// docs/shared.conf.py, connect-src 'none') would block any attempt to do so.
// The texts are in the page (hidden list above), so they are translated with it.

import {
  Adb,
  AdbDaemonTransport,
  AdbDaemonWebUsbDeviceManager,
  AdbWebCredentialStore,
  PackageManager,
} from "../_static/install-aaps/install-aaps.bundle.js";

const $ = (id) => document.getElementById("aapsi-" + id);

const M = {};
document.querySelectorAll("[data-aapsi-msg]").forEach((el) => { M[el.dataset.aapsiMsg] = el.textContent.trim(); });
const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => (k in vars ? vars[k] : all));

// The section of a step, from the label in front of its heading.
const stepSection = (label) => document.getElementById(label).closest("section");

const ui = {
  unsupported: $("unsupported"),
  stepFile: stepSection("web-installer-file"),
  stepInstall: stepSection("web-installer-install"),
  connectBtn: $("connect-btn"),
  disconnectBtn: $("disconnect-btn"),
  connectStatus: $("connect-status"),
  authorizeHint: $("authorize-hint"),
  connectHelp: $("connect-help"),
  apkInput: $("apk-input"),
  fileStatus: $("file-status"),
  installBtn: $("install-btn"),
  progressWrap: $("progress-wrap"),
  installStatus: $("install-status"),
  installProgress: $("install-progress"),
  resultSuccess: $("result-success"),
  resultError: $("result-error"),
  errorMessage: $("error-message"),
  errorDetails: $("error-details"),
};

const state = {
  manager: AdbDaemonWebUsbDeviceManager.BROWSER,
  credentialStore: new AdbWebCredentialStore(),
  device: undefined,
  adb: undefined,
  file: undefined,
  installing: false,
};

// ---------------------------------------------------------------- helpers

function formatMB(bytes) {
  return t("megabytes", { n: (bytes / (1024 * 1024)).toFixed(1) });
}

function setDisabled(section, disabled) {
  section.classList.toggle("aapsi-disabled", disabled);
}

function setConnected(connected) {
  setDisabled(ui.stepFile, !connected);
  ui.apkInput.disabled = !connected;
  ui.disconnectBtn.hidden = !connected;
  ui.connectBtn.hidden = connected;
  if (!connected) {
    setDisabled(ui.stepInstall, true);
    ui.installBtn.disabled = true;
  }
}

function showError(message, details) {
  ui.errorMessage.textContent = message;
  ui.errorDetails.textContent = details || t("noDetails");
  ui.resultError.hidden = false;
}

function clearResults() {
  ui.resultSuccess.hidden = true;
  ui.resultError.hidden = true;
}

// Translate raw ADB / package manager errors into plain language.
function explainError(raw) {
  const text = String(raw);
  if (/INSTALL_FAILED_UPDATE_INCOMPATIBLE|signatures do not match|INSTALL_FAILED_SHARED_USER_INCOMPATIBLE/i.test(text)) {
    return t("errSignature");
  }
  if (/INSTALL_FAILED_VERSION_DOWNGRADE/i.test(text)) {
    return t("errDowngrade");
  }
  if (/INSTALL_FAILED_INSUFFICIENT_STORAGE/i.test(text)) {
    return t("errStorage");
  }
  if (/INSTALL_PARSE_FAILED|INSTALL_FAILED_INVALID_APK/i.test(text)) {
    return t("errInvalidApk");
  }
  if (/INSTALL_FAILED_OLDER_SDK/i.test(text)) {
    return t("errOldSdk");
  }
  if (/INSTALL_CANCELED_BY_USER|USER_RESTRICTED/i.test(text)) {
    return t("errCanceled");
  }
  if (/unable to claim|claim interface|access denied|busy|NetworkError/i.test(text)) {
    return t("errBusy");
  }
  if (/device was disconnected|disconnected|transfer error|The device was opened/i.test(text)) {
    return t("errLost");
  }
  return t("errGeneric");
}

function resetConnection(message) {
  state.adb = undefined;
  state.device = undefined;
  setConnected(false);
  ui.authorizeHint.hidden = true;
  ui.connectStatus.textContent = message || "";
  if (state.installing) {
    state.installing = false;
    ui.progressWrap.hidden = true;
    showError(t("errDisconnectedDuringInstall"), message);
  }
}

// ---------------------------------------------------------------- connect

async function connect() {
  clearResults();
  ui.connectHelp.hidden = true;
  ui.connectBtn.disabled = true;
  ui.connectStatus.textContent = t("waitingPick");
  let hintTimer;
  try {
    const device = await state.manager.requestDevice();
    if (!device) {
      ui.connectStatus.textContent = t("noDevice");
      ui.connectHelp.hidden = false;
      return;
    }
    state.device = device;
    ui.connectStatus.textContent = t("connecting");
    const connection = await device.connect();

    // Show the "look at your phone" hint: the first connection pends until
    // the "Allow USB debugging?" dialog is accepted on the phone.
    hintTimer = setTimeout(() => { ui.authorizeHint.hidden = false; }, 1500);
    const transport = await AdbDaemonTransport.authenticate({
      serial: device.serial,
      connection,
      credentialStore: state.credentialStore,
    });
    clearTimeout(hintTimer);
    ui.authorizeHint.hidden = true;

    state.adb = new Adb(transport);
    transport.disconnected.then(
      () => resetConnection(t("phoneDisconnected")),
      () => resetConnection(t("phoneDisconnected")),
    );

    const banner = state.adb.banner;
    const name = (banner && (banner.model || banner.product)) || device.serial || t("androidDevice");
    ui.connectStatus.textContent = t("connectedTo", { name });
    setConnected(true);
    updateFileState();
  } catch (error) {
    clearTimeout(hintTimer);
    ui.authorizeHint.hidden = true;
    state.adb = undefined;
    ui.connectStatus.textContent = t("couldNotConnect");
    ui.connectHelp.hidden = false;
    showError(explainError(error), String(error && error.stack ? error.stack : error));
  } finally {
    ui.connectBtn.disabled = false;
  }
}

async function disconnect() {
  try {
    if (state.adb) {
      await state.adb.close();
    }
  } catch {
    // ignore — we are disconnecting anyway
  }
  resetConnection(t("disconnected"));
}

// ---------------------------------------------------------------- file

async function updateFileState() {
  const file = ui.apkInput.files && ui.apkInput.files[0];
  state.file = undefined;
  clearResults();
  if (!file) {
    ui.fileStatus.textContent = "";
    setDisabled(ui.stepInstall, true);
    ui.installBtn.disabled = true;
    return;
  }
  if (!/\.apk$/i.test(file.name)) {
    ui.fileStatus.textContent = t("notApk", { file: file.name });
    ui.installBtn.disabled = true;
    return;
  }
  if (file.size === 0) {
    ui.fileStatus.textContent = t("emptyFile");
    ui.installBtn.disabled = true;
    return;
  }
  // APK files are ZIP archives: they start with the bytes "PK\x03\x04".
  try {
    const head = new Uint8Array(await file.slice(0, 4).arrayBuffer());
    if (!(head[0] === 0x50 && head[1] === 0x4b && head[2] === 0x03 && head[3] === 0x04)) {
      ui.fileStatus.textContent = t("notRealApk", { file: file.name });
      ui.installBtn.disabled = true;
      return;
    }
  } catch {
    // If reading the head fails, let the installation attempt surface the error.
  }
  state.file = file;
  ui.fileStatus.textContent = t("selected", { file: file.name, size: formatMB(file.size) });
  if (state.adb) {
    setDisabled(ui.stepInstall, false);
    ui.installBtn.disabled = false;
  }
}

// ---------------------------------------------------------------- install

async function install() {
  if (!state.adb || !state.file || state.installing) {
    return;
  }
  const file = state.file;
  state.installing = true;
  clearResults();
  ui.installBtn.disabled = true;
  ui.apkInput.disabled = true;
  ui.progressWrap.hidden = false;
  ui.installProgress.value = 0;
  ui.installStatus.textContent = t("copying", { done: formatMB(0), total: formatMB(file.size) });

  let transferred = 0;
  const progress = new TransformStream({
    transform(chunk, controller) {
      transferred += chunk.byteLength;
      const percent = Math.min(99, Math.round((transferred / file.size) * 100));
      ui.installProgress.value = percent;
      if (transferred >= file.size) {
        ui.installStatus.textContent = t("installingOnPhone");
        ui.installProgress.removeAttribute("value"); // indeterminate
      } else {
        ui.installStatus.textContent = t("copying", { done: formatMB(transferred), total: formatMB(file.size) });
      }
      controller.enqueue(chunk);
    },
  });

  try {
    const pm = new PackageManager(state.adb);
    // installStream = "adb install -r": streams the APK straight to the phone's
    // package manager. "-r" (keep app data when updating) is Tango's default.
    await pm.installStream(file.size, file.stream().pipeThrough(progress));
    ui.progressWrap.hidden = true;
    ui.resultSuccess.hidden = false;
  } catch (error) {
    ui.progressWrap.hidden = true;
    showError(explainError(error), String(error && error.stack ? error.stack : error));
  } finally {
    state.installing = false;
    ui.apkInput.disabled = !state.adb;
    ui.installBtn.disabled = !(state.adb && state.file);
  }
}

// ---------------------------------------------------------------- startup

function main() {
  setConnected(false);
  if (!window.isSecureContext || !state.manager) {
    ui.unsupported.hidden = false;
    ui.connectBtn.disabled = true;
    return;
  }
  ui.connectBtn.addEventListener("click", connect);
  ui.disconnectBtn.addEventListener("click", disconnect);
  ui.apkInput.addEventListener("change", updateFileState);
  ui.installBtn.addEventListener("click", install);
}

main();
</script>
