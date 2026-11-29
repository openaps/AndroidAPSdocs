(web-installer)=

# AAPS 网页安装器

直接在此浏览器中，通过 USB 数据线，把您构建的 **AAPS** APK 安装到您的 Android 手机上。不需要命令行，不需要下载任何东西。用这种方式（ADB 方式）安装的应用**不受 Google Android 开发者验证的限制**。

```{admonition} This page runs entirely in your browser
:class: tip

您的 APK 文件和手机数据永远不会离开这台电脑：本页面不能把数据发送到任何地方（它的 *Content-Security-Policy* 会阻止所有上传；您可以在浏览器的开发者工具的 Network（网络）标签中检查这一点）。请只在官方地址使用本页面，该地址的链接在 **AAPS** 文档的 [在智能手机上传输和安装AAPS](#android-developer-verification-web) 中。
```

<noscript>

**JavaScript 已被禁用。** 本页面需要 JavaScript 才能与您的手机通讯。

</noscript>

<div id="aapsi-unsupported" class="aapsi-box aapsi-error" hidden>

**此浏览器无法与 USB 设备通讯。** 请在电脑或 Android 设备上，用 **Google Chrome**、**Microsoft Edge** 或 **Opera** 打开本页面。 Firefox、Safari 以及所有 iPhone 浏览器都不支持 WebUSB。

</div>

(web-installer-prepare)=

## 第 1 步 – 开始之前

- 在手机上**启用 USB 调试**（只需设置一次）：
  - 进入 **设置** > **关于手机**，点击 **版本号** 七次，直到手机确认您已处于开发者模式。
  - 回到 **设置** 主界面，打开 **开发者选项**，然后开启 **USB 调试**。
- 用**支持数据传输的 USB 数据线**连接手机（有些充电线不能传输数据：如果一直检测不到手机，请换一根线试试）。
- **关闭 Android Studio** 以及其他使用 ADB 的程序：同一时间只能有一个程序与手机通讯。
- 在这台电脑上准备好您的 **AAPS APK 文件**（如果是浏览器构建，请先从您的 Google Drive 下载）。

没有电脑？本页面也可以在*另一部 Android 手机*的 Chrome 中使用，用 USB-C 转 USB-C 数据线连接。

(web-installer-connect)=

## 第 2 步 – 连接您的手机

点击按钮，然后在浏览器显示的列表中选择您的手机。

<button class="aapsi-btn" type="button" id="aapsi-connect-btn">连接手机</button> <button class="aapsi-btn aapsi-secondary" type="button" id="aapsi-disconnect-btn" hidden>断开连接</button>

<span class="aapsi-status" id="aapsi-connect-status"></span>

<div class="aapsi-box aapsi-warn" id="aapsi-authorize-hint" hidden>

**现在请看您的手机：** 在“允许 USB 调试吗？”消息中点击 **允许**，并勾选 *“始终允许使用这台计算机进行调试”*。没有看到？解锁手机屏幕，或拔下数据线再重新插上。

</div>

<div id="aapsi-connect-help" hidden>

```{admonition} 手机没有显示，或连接失败？
:class: note

- 检查 **USB 调试** 是否已开启（[第 1 步](#web-installer-prepare)），以及数据线是否支持数据传输。
- 关闭 **Android Studio**，如果您装有 ADB，也可以运行 `adb kill-server`，然后拔下手机再重新插上。
- 在 Windows 上，为您的手机安装的厂商（OEM）USB 驱动程序也可能占用连接：拔下其他 Android 工具后再试一次。
```

</div>

(web-installer-file)=

## 第 3 步 – 选择您的 AAPS APK 文件

<input type="file" id="aapsi-apk-input" accept=".apk" disabled />

<span class="aapsi-status" id="aapsi-file-status"></span>

(web-installer-install)=

## 第 4 步 – 安装

要更新已有的 **AAPS**？它的所有设置和历史记录都会保留，与 `adb install -r` 完全一样。

<button class="aapsi-btn" type="button" id="aapsi-install-btn" disabled>安装到手机</button>

<div id="aapsi-progress-wrap" hidden>

<span class="aapsi-status" id="aapsi-install-status"></span>
<progress id="aapsi-install-progress" max="100" value="0"></progress>

</div>

<div class="aapsi-box aapsi-success" id="aapsi-result-success" hidden>

**AAPS 已安装。** 您可以拔下手机了。如果这是您第一次安装，请继续进行[设置向导](SetupWizard.md)。

</div>

<div class="aapsi-box aapsi-error" id="aapsi-result-error" hidden>

<span id="aapsi-error-message"></span>

技术细节：

<pre id="aapsi-error-details"></pre>

</div>

----

**AAPS** 文档的一部分。基于开源的 [Tango (ya-webadb)](https://github.com/yume-chan/ya-webadb) 库构建（MIT 许可证）。页面源代码和构建说明：[openaps/AndroidAPSdocs](https://github.com/openaps/AndroidAPSdocs)。

**AAPS** 是一个 DIY 系统，不是商业产品：由您构建，由您安装，由您负责。本页面由社区提供，不提供任何保证。

<div id="aapsi-msgs" hidden>

- <span data-aapsi-msg="noDetails">（没有更多细节）</span>
- <span data-aapsi-msg="errSignature">此 APK 的签名密钥与手机上已安装的 AAPS 不同。请使用与以前相同的密钥库（keystore），或者先导出您的 AAPS 设置，再卸载旧的 AAPS（卸载会丢失它的所有设置和历史记录：请先导出！）。</span>
- <span data-aapsi-msg="errDowngrade">手机上已经有此应用的较新版本。要回到较旧的版本，请先导出您的设置，再卸载当前的应用。</span>
- <span data-aapsi-msg="errStorage">手机上没有足够的可用存储空间。请释放一些空间，然后再试一次。</span>
- <span data-aapsi-msg="errInvalidApk">手机不能把此文件识别为有效的 APK。请检查您是否选择了正确的文件，以及下载是否已完成。</span>
- <span data-aapsi-msg="errOldSdk">此手机的 Android 版本太旧，无法安装此 APK。</span>
- <span data-aapsi-msg="errCanceled">安装在手机上被拒绝了。请留意手机屏幕，在询问时允许安装。</span>
- <span data-aapsi-msg="errBusy">另一个程序正在使用手机的 ADB 连接。关闭 Android Studio（或运行 "adb kill-server"），拔下数据线再重新插上，然后再试一次。</span>
- <span data-aapsi-msg="errLost">与手机的连接已断开。请检查数据线，然后重新连接。</span>
- <span data-aapsi-msg="errGeneric">安装失败。请查看下方的技术细节，如有需要，请在 AAPS 社区频道中寻求帮助。</span>
- <span data-aapsi-msg="errDisconnectedDuringInstall">安装过程中手机断开了连接。请重新连接，然后再试一次：没有任何东西损坏。</span>
- <span data-aapsi-msg="waitingPick">正在等待您选择设备…</span>
- <span data-aapsi-msg="noDevice">未选择设备。 USB 调试是否已启用？数据线是否支持数据传输？</span>
- <span data-aapsi-msg="connecting">正在连接…</span>
- <span data-aapsi-msg="phoneDisconnected">手机已断开连接。</span>
- <span data-aapsi-msg="androidDevice">Android 设备</span>
- <span data-aapsi-msg="connectedTo">已连接到 {name}。</span>
- <span data-aapsi-msg="couldNotConnect">无法连接。</span>
- <span data-aapsi-msg="disconnected">已断开连接。</span>
- <span data-aapsi-msg="notApk">“{file}”不是 .apk 文件。请选择您构建的 AAPS APK。</span>
- <span data-aapsi-msg="emptyFile">此文件是空的。请检查下载，然后重新选择它。</span>
- <span data-aapsi-msg="notRealApk">“{file}”看起来不像真正的 APK 文件。您选择的文件正确吗？</span>
- <span data-aapsi-msg="selected">已选择：{file} ({size})</span>
- <span data-aapsi-msg="copying">正在复制到手机… {done} / {total}</span>
- <span data-aapsi-msg="installingOnPhone">正在安装到手机…（这可能需要一分钟）</span>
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
