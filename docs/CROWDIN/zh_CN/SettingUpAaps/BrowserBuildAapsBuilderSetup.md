(aaps-builder-setup)=

# AAPS Builder 设置页面

在 GitHub 中构建您自己的 **AAPS** 应用。无需安装程序，无需终端。第一次大约需要 10 分钟，之后每次构建都由您自己启动。

每一步在 [使用 AAPS Builder 进行浏览器构建](#aaps-builder) 中都有更详细的说明和截图。请在另一个标签页中保持该页面打开。

下面的按钮会在新的 Chrome 标签页中打开 GitHub。要回到此页面，请点击 Chrome 地址栏旁边的标签页按钮（带数字的方框），然后选择此页面。

(aaps-builder-setup-step1)=

## 第 1 步 – 创建您的私有构建仓库

这会在您的 GitHub 账户中创建您自己的 AAPS Builder 私有副本：一个已经包含构建工作流的仓库。只有您能看到它和它构建的应用。您**不**需要复刻（fork）AndroidAPS：每次构建时，AAPS 源代码都会从官方 AndroidAPS 仓库下载。

<label class="aapsb-label" for="aapsb-user">您的 GitHub 用户名</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

请先在此浏览器中登录 github.com（没有账户？可以免费创建一个）。然后回到这里。请使用您的用户名（显示在您的 GitHub 个人资料中），不要使用电子邮件：此页面会向 GitHub 查询这个用户名是否存在。

<label class="aapsb-label" for="aapsb-repo">您的仓库名称</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

请保留建议的名称。已经用其他名称创建了仓库？请在这里准确输入那个名称。

```{note}
**已经有 AAPS Builder 仓库**（用此页面的较早版本创建）？不要创建新仓库：请在这里准确输入它的名称，跳过下面的按钮，并更新一次它的工作流：请参阅此步骤末尾的 **更新您的副本**。您的 secret 保持不变。

如果您仍然想要一个新仓库，请选择一个您还没有用过的名称，例如 `my-aaps-2`，并在第 2 步中使用同一个密钥库。

不要输入您的 AndroidAPS fork 的名称：fork 是公开的，而且它已经用自己的 **AAPS CI** 工作流进行构建。
```

您的仓库：<code class="aapsb-repoUrl"></code>

使用下面的按钮之前，请检查这个名称：此页面会记住您上次访问时的名称。

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">创建我的私有仓库</a>

在打开的 GitHub 页面上，所有内容都已填好：模板 `nightscout/aaps-builder`、作为所有者的您的账户、您的仓库名称，以及 **Private**（私有）。请不要更改任何内容，并保持 **Include all branches** 为未勾选状态。

1. 点击绿色的 **Create repository** 按钮。
2. GitHub 会显示您的新仓库，其中有一个 `.github` 文件夹和一个 `README.md` 文件：构建工作流就在里面。然后回到此页面进行第 2 步。

```{admonition} Your new repository is empty (no files)?
:class: warning

它不是用模板创建的。请删除它（**Settings** → 页面底部 → **Delete this repository**），然后再次点击 **创建我的私有仓库**。
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

您已经有自己的仓库了：请关闭 GitHub 标签页，继续使用此页面。如果您的密钥已经在仓库中，请继续[第 4 步](#aaps-builder-setup-step4)。请参阅[故障排除](#aaps-builder-ts-repo-exists)。
```

<div class="admonition dropdown">
<p class="admonition-title">更新您的副本（已有的 AAPS Builder 仓库）</p>

构建步骤会为您自动更新：每次构建时，您的仓库都会运行 AAPS 开发者在 nightscout/aaps-builder 中发布的版本，您的仓库中什么都不会改变。只有当[文档更新与变更](../Maintenance/DocumentationUpdate.md)中发布通知时（例如新增构建变体），或者您的仓库是用此页面的较早版本或旧模板创建的（此时只需更新一次），您才需要替换工作流文件。您的 `KEYSTORE_SET` secret 保持不变。

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">打开最新的工作流</a>

   在电脑上，请点击文件右上角的 **复制图标**（“Copy raw file”）。在手机上，请改为打开<a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">纯文本版本</a>，长按文字 → **全选** → **复制**。
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">打开我的工作流文件</a>

   在 <code class="aapsb-repoUrl"></code> 中打开 `.github/workflows/build.yml`。点击文件右上角的 **⋯** 菜单，然后点击 **Edit file… In place**（在电脑上，请点击铅笔图标）。
3. 用复制的工作流替换全部文字（在手机上：长按 → **全选** → **粘贴**），然后点击两次 **Commit changes…**。文件的第一行显示它的版本。

</div>

(aaps-builder-setup-step2)=

## 第 2 步 – 您的签名密钥

应用必须用您自己的密钥签名。请始终使用同一个密钥，否则更新时您必须卸载 AAPS（并丢失它的设置）。请选择两个标签页中的一个。

`````{tab-set}

````{tab-item} 我已有密钥库
例如来自 Android Studio（.jks）。

<label class="aapsb-label" for="aapsb-ksFile">密钥库文件</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">密钥库密码</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">密钥别名</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> 密钥密码与密钥库密码相同</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">密钥密码</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">检查并继续</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} 创建新密钥
第一次构建 AAPS？新密钥会在这里、在您的浏览器中创建。不会发送到任何地方。

<label class="aapsb-label" for="aapsb-newPass">选择一个密码（至少 8 个字符，不要使用带重音符号的字母）</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">再次输入密码</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">创建密钥</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**请保存密钥的备份！**

下载该文件。请把以下三样东西放在一起，保存在手机以外的安全地方（例如您自己的云存储）：

- 文件 `aaps-keystore.jks`
- 您的密码
- 密钥的别名：**`key0`**

如果您以后用其他方式构建 AAPS（例如使用 Android Studio），这三样都需要。

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">下载备份（aaps-keystore.jks）</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## 第 3 步 – 把密钥交给您的仓库
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? 请先检查您是否已在此浏览器中登录 github.com：未登录时，GitHub 对私有仓库显示 404。否则，第 1 步中的用户名或仓库名称与您的仓库不一致：请在 github.com 上核对，并在第 1 步中输入正确的名称。
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. 请先复制并粘贴名称，再复制并粘贴长代码。 4. 点击“Add secret”。完成，您以后不需要再做这一步。
(aaps-builder-setup-step4)=
## 第 4 步 – 构建应用

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">打开构建页面</a>

   打开：<code class="aapsb-repoUrl"></code>

   出现“Page not found”（404）？请先检查您是否已在此浏览器中登录 github.com：未登录时，GitHub 对私有仓库显示 404。否则，第 1 步中的用户名或仓库名称与您的仓库不一致：请在 github.com 上核对，并在第 1 步中输入正确的名称。 打开的是 GitHub 应用？点击“RUN WORKFLOW”，检查版本和变体，然后再次点击“RUN WORKFLOW”。如果应用仍然显示“Nothing to see here”，请向下拉动列表以显示您的构建。
2. 如果有提示，请点击绿色按钮启用工作流。
工作流列表中有两项：请使用“Build AAPS”。请忽略“AAPS Builder”：它保存构建步骤，没有“Run workflow”按钮。
3. 点击“Run workflow”，然后点击绿色的“Run workflow”按钮。 “latest”会构建最新的 AAPS 版本。***提示：****您可以输入其他版本的 [tag](https://github.com/nightscout/AndroidAPS/tags)（标签）名称来代替“latest”，从而构建该版本*
4. 请等待大约 15–30 分钟。出现绿色对勾表示构建完成。
想在构建完成时收到电子邮件？ GitHub 只在构建失败时给您发电子邮件。如果构建成功时也想收到邮件：在 github.com 上，打开您的头像 → Settings → Notifications → System → Actions，然后取消勾选“Only notify for failed workflows”。

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. 请打开您的仓库，检查其中是否有 `.github` 文件夹和 `workflows/build.yml` 文件。如果仓库是空的，说明它不是用模板创建的：请删除它（**Settings** → 页面底部 → **Delete this repository**），然后用按钮重新执行[第 1 步](#aaps-builder-setup-step1)。
2. 文件存在，但 GitHub 显示“This workflow does not exist”：请参阅[故障排除](#aaps-builder-ts-workflow-not-found)。
3. 打开 Actions 标签页。如果显示工作流已被禁用，请点击绿色按钮启用它们。然后点击列表中的“Build AAPS”。
```

(aaps-builder-setup-step5)=

## 第 5 步 – 在手机上安装

```{admonition} Before every update: back up your settings!
:class: warning

1. 在 AAPS 中：维护 → 导出设置。（无论如何都应定期这样做，例如在更改配置文件后或每月一次。）
2. 请把导出的文件复制到手机以外的地方，例如 Google Drive 或 Dropbox。只保存在手机上的备份会和手机一起丢失。
3. 也请把 APK 文件和几个较早的导出文件保存在那里。这样您随时都可以回到以前的版本。

[如何导出设置](#ExportImportSettings-Settings-Export) · [AAPS 常见问题：如何管理备份](#FAQ-organize-backups)
```

1. 请在手机的网页浏览器（Chrome）中打开此页面。如果需要，请登录 github.com。
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">打开我的构建</a>

   打开的是 GitHub 应用？它无法下载构建。在应用中，打开最新的构建并点击“Artifacts ↗”，或者点击分享图标并选择 Chrome（或选择“复制链接”，然后把链接粘贴到 Chrome 的地址栏中）。然后在 Chrome 中继续。

   出现“Page not found”（404）？请先检查您是否已在此浏览器中登录 github.com：未登录时，GitHub 对私有仓库显示 404。否则，第 1 步中的用户名或仓库名称与您的仓库不一致：请在 github.com 上核对，并在第 1 步中输入正确的名称。

   要让 GitHub 链接不再在应用中打开：Android 设置 → 应用 → GitHub → 默认打开 → 关闭“打开支持的链接”。
3. 点击最新的带绿色对勾 ✅ 的构建。
4. 向下滚动到构建摘要，然后点击大的链接“📱 Download AAPS …”（或者继续向下滚动到“Artifacts”，然后点击 aaps-….apk）。请用手指在文字上滚动，不要在构建步骤的图上滚动。
5. 下载完成后，点击该文件并选择“安装”。如果系统询问，请允许安装来自此来源的应用。
6. aaps-wear-….apk 用于智能手表。如果您不使用智能手表，请跳过它。

APK 不会显示在您仓库的“Code”下，只显示在构建页面上。它会保留 14 天。

有新的 AAPS 版本？请先备份您的设置，然后用[第 4 步](#aaps-builder-setup-step4)构建它。您的仓库永远不会自己构建任何东西。

(aaps-builder-setup-step6)=

## 第 6 步 – 可选：在 Google Drive 中获取应用

想让 APK 出现在您的 Google Drive 中（永久保存）？再添加一个 secret：GDRIVE_OAUTH2。此页面会为您从 Google 获取它。这样 AAPS 只能查看和更改它自己在您的 Google Drive 中创建的文件，不能访问其他任何内容。

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">连接 Google Drive</a>

   Google 会在新标签页中打开。请选择您的 Google 账户，并允许 AAPS 查看和更改它自己的文件。如果 Google 提示该应用未经验证，请点击“高级”，然后点击“转至……”。
2. 然后新的标签页会显示错误，例如 **“无法访问此网站”**（This site can't be reached）或 **“127.0.0.1 拒绝了连接请求”**（127.0.0.1 refused to connect）。**这是正常的。**Google 的回复就在该标签页的地址中。

   点击该标签页的地址栏，然后点击地址旁边的复制图标（在电脑上：选中整个地址并复制）。地址以 `http://127.0.0.1:47913/` 开头。请在几分钟内回到此页面：该回复只在很短的时间内有效。
3. <label class="aapsb-label" for="aapsb-googleUrl">在此粘贴复制的地址</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">获取 GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">打开 secret 页面</a>

   打开：<code class="aapsb-repoUrl"></code>

   出现“Page not found”（404）？请先检查您是否已在此浏览器中登录 github.com：未登录时，GitHub 对私有仓库显示 404。否则，第 1 步中的用户名或仓库名称与您的仓库不一致：请在 github.com 上核对，并在第 1 步中输入正确的名称。
5. 点击“复制名称”，然后把它粘贴到小的“Name”字段中：`GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">复制名称</button>
6. 点击“复制 secret”，然后把代码粘贴到大的“Secret”框中：<code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">复制 secret</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. 点击“Add secret”。

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

另一种浏览器构建的 AAPS 准备页面得到的值也可以使用：打开 secret 页面，添加名称 `GDRIVE_OAUTH2` 并粘贴您的值。请参阅[把构建保存到 Google Drive](#aaps-builder-google-drive)。
```

下一次构建时，APK 也会保存到 Google Drive 的 AAPS/&lt;version&gt; 文件夹中。

如果您 6 个月没有构建，或者更改了 Google 密码，Google 会停止访问权限。构建会提示这一点：请重新执行此步骤。

----

此页面上的所有操作都在您的浏览器中运行。您的密钥和密码不会发送到任何地方，除了您自己粘贴它们的地方。只有您的 GitHub 用户名会发送给 GitHub，用于检查它是否存在。在第 6 步中，Google 的回复只会发送给 Google，用于获取 GDRIVE_OAUTH2。构建工作流由 AAPS 开发者在 [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) 中维护，基于 AAPS Builder（AGPL-3.0）。

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">长代码已复制：请把它粘贴到大的“Secret”框中，然后点击“Add secret”。</span>
- <span data-aapsb-msg="copiedName">名称已复制：请把它粘贴到小的“Name”字段中。</span>
- <span data-aapsb-msg="userOk">✓ 已找到 GitHub 用户。</span>
- <span data-aapsb-msg="userBad">✗ 没有这个名称的 GitHub 用户。请使用您的用户名（显示在您的 GitHub 个人资料中），不要使用电子邮件。</span>
- <span data-aapsb-msg="copiedShort">已复制 ✓</span>
- <span data-aapsb-msg="needUser">请先在第 1 步中输入您的 GitHub 用户名。</span>
- <span data-aapsb-msg="errPipe">密码和别名不能包含字符 |</span>
- <span data-aapsb-msg="errNoFile">请选择您的密钥库文件。</span>
- <span data-aapsb-msg="errEmpty">请填写密码和别名。</span>
- <span data-aapsb-msg="errPass">密钥库密码错误。</span>
- <span data-aapsb-msg="errKeyPass">密钥密码错误。</span>
- <span data-aapsb-msg="errAlias">在密钥库中找不到该别名。可用的别名：{aliases}</span>
- <span data-aapsb-msg="errFormat">这看起来不是密钥库文件。</span>
- <span data-aapsb-msg="okHave">密钥库正常！请继续第 3 步。</span>
- <span data-aapsb-msg="okHaveUnchecked">已读取密钥库。密码会在构建时检查。请继续第 3 步。</span>
- <span data-aapsb-msg="errShort">密码至少需要 8 个字符。</span>
- <span data-aapsb-msg="errAscii">只能使用 a–z、A–Z、0–9 和符号，例如 ! ? # 等符号，不能有空格、带重音符号的字母，也不能有 |</span>
- <span data-aapsb-msg="errMatch">两次输入的密码不一致。</span>
- <span data-aapsb-msg="working">正在创建密钥……</span>
- <span data-aapsb-msg="okNew">密钥已创建。请下载下面的备份，然后继续第 3 步。</span>
- <span data-aapsb-msg="gNoUrl">请先粘贴 Google 标签页的完整地址。</span>
- <span data-aapsb-msg="gNoCode">这个地址中没有 Google 的回复。请复制显示错误的那个标签页的完整地址，它以 http://127.0.0.1:47913/ 开头</span>
- <span data-aapsb-msg="gDenied">未允许 Google 访问。请再次点击“连接 Google Drive”并允许访问。</span>
- <span data-aapsb-msg="gOldUrl">这个地址属于较早的一次尝试。请再次点击“连接 Google Drive”并使用新的地址。</span>
- <span data-aapsb-msg="gWorking">正在询问 Google……</span>
- <span data-aapsb-msg="gFailed">Google 没有接受（{error}）。该回复只在几分钟内有效，并且只能使用一次：请再次点击“连接 Google Drive”。</span>
- <span data-aapsb-msg="gNoRefresh">Google 没有发送长期访问权限。请再次点击“连接 Google Drive”。</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 已就绪。请在下面把它添加为 secret。</span>
- <span data-aapsb-msg="gCopied">代码已复制：请把它粘贴到大的“Secret”框中，然后点击“Add secret”。</span>

</div>

<style>
  .rst-content .aapsb-label { display: block; font-weight: 700; margin: 14px 0 4px; }
  .rst-content .aapsb-input { display: block; width: 100%; max-width: 480px; padding: 8px 10px; font: inherit; border: 1px solid #ccc; border-radius: 4px; }
  .rst-content .aapsb-check { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
  .rst-content .aapsb-btn, .rst-content a.aapsb-btn:visited {
    display: inline-block; margin: 4px 0; padding: 8px 16px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700; text-decoration: none;
  }
  .rst-content .aapsb-btn:hover { background: #1f6391; color: #fff; }
  .rst-content .aapsb-btn.aapsb-secondary, .rst-content a.aapsb-btn.aapsb-secondary:visited { background: transparent; color: #2980b9; }
  .rst-content .aapsb-btn.aapsb-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsb-btn:disabled { opacity: .45; cursor: not-allowed; }
  .rst-content .aapsb-msg { display: inline-block; margin-left: 6px; }
  .rst-content .aapsb-msg.ok { color: #1a7f37; } .rst-content .aapsb-msg.err { color: #cf222e; } .rst-content .aapsb-msg.warn { color: #9a6700; }
  .rst-content .aapsb-box { background: #e7f2fa; border-radius: 4px; padding: 12px 14px; margin: 12px 0; }
  .rst-content section.aapsb-done > h2::after { content: " ✓"; color: #1a7f37; }
  .rst-content [hidden] { display: none !important; }
</style>

<script src="../_static/aaps-builder/aaps-builder.forge.min.js"></script>
<script>
// AAPS Builder setup page logic. Walks the user through creating a private copy of the
// github.com/nightscout/aaps-builder template (the build workflow is in it) and creating the
// KEYSTORE_SET secret. The repository then builds AAPS from the official source,
// github.com/nightscout/AndroidAPS, with GitHub Actions.
//
// The keystore and passwords never leave this browser. The only requests are asking GitHub's
// public API whether the typed username exists (only the name is sent) and, in the optional
// Google Drive step, sending Google's one-time answer to Google's token endpoint. The page's
// Content-Security-Policy (set in docs/shared.conf.py) allows only the AAPS documentation site
// itself, https://api.github.com and https://oauth2.googleapis.com/token.
//
// Based on AAPS Builder by the AAPS Builder authors (github.com/dio99/aaps-builder), GNU Affero
// General Public License v3.0 (AGPL-3.0). Modified for the AAPS documentation: texts in the page
// so they can be translated, workflow maintained in github.com/nightscout/aaps-builder.
// Vendor library: _static/aaps-builder/aaps-builder.forge.min.js = node-forge 1.3.1
// (BSD-3-Clause or GPL-2.0), https://github.com/digitalbazaar/forge, the unmodified
// dist/forge.min.js of the npm package node-forge@1.3.1.
(() => {
  const TEMPLATE = { owner: 'nightscout', name: 'aaps-builder' };
  const REPO_NAME = 'my-aaps';
  const WORKFLOW_PATH = '.github/workflows/build.yml';       // where the template puts it

  const $ = id => document.getElementById('aapsb-' + id);
  // The texts are in the page (hidden list above), so they are translated with it.
  const M = {};
  document.querySelectorAll('[data-aapsb-msg]').forEach(el => { M[el.dataset.aapsbMsg] = el.textContent.trim(); });
  const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => k in vars ? vars[k] : all);
  const store = {
    get: k => { try { return localStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { localStorage.setItem(k, v); } catch {} }
  };
  const done = step => { const el = document.getElementById('aaps-builder-setup-step' + step); if (el) el.closest('section').classList.add('aapsb-done'); };

  // ---------- step 1: links ----------
  const userInput = $('user');
  userInput.value = store.get('ghUser') || '';
  const user = () => userInput.value.trim().replace(/^@/, '');
  const repoInput = $('repo');
  repoInput.value = store.get('ghRepo') || REPO_NAME;
  const repo = () => repoInput.value.trim() || REPO_NAME;

  const LINKS = [
    ['openWorkflowFile', '/blob/HEAD/' + WORKFLOW_PATH],
    ['openSecrets', '/settings/secrets/actions/new'],
    ['openSecrets2', '/settings/secrets/actions/new'],
    ['openActions', '/actions/workflows/build.yml'],
    ['openRuns', '/actions/workflows/build.yml']
  ];

  function updateLinks() {
    const u = user();
    store.set('ghUser', u);
    store.set('ghRepo', repo());
    // GitHub's own "Use this template" page, with its documented prefill parameters: the copy is
    // private and contains the build workflow. owner=@me is the signed-in user.
    const p = new URLSearchParams({ template_owner: TEMPLATE.owner, template_name: TEMPLATE.name,
                                    owner: '@me', name: repo(), visibility: 'private' });
    $('createRepo').href = 'https://github.com/new?' + p;
    document.querySelectorAll('.aapsb-repoUrl').forEach(el => { el.textContent = `github.com/${u || '…'}/${repo()}`; });
    const base = `https://github.com/${encodeURIComponent(u)}/${encodeURIComponent(repo())}`;
    for (const [id, path] of LINKS) $(id).href = u ? base + path : '#aaps-builder-setup-step1';
  }
  userInput.addEventListener('input', updateLinks);
  // Check that the username exists (GitHub's public API, sends only the name)
  let userTimer;
  async function checkUser() {
    const u = user();
    if (!u) { $('userMsg').textContent = ''; return; }
    try {
      const r = await fetch(`https://api.github.com/users/${encodeURIComponent(u)}`);
      if (u !== user()) return;
      if (r.status === 200) msg('userMsg', t('userOk'), 'ok');
      else if (r.status === 404) msg('userMsg', t('userBad'), 'err');
      else $('userMsg').textContent = '';
    } catch { $('userMsg').textContent = ''; }
  }
  userInput.addEventListener('input', () => { clearTimeout(userTimer); userTimer = setTimeout(checkUser, 600); });
  repoInput.addEventListener('input', updateLinks);
  for (const [id] of LINKS) {
    $(id).addEventListener('click', e => { if (!user()) { e.preventDefault(); userInput.focus(); alert(t('needUser')); } });
  }
  $('createRepo').addEventListener('click', () => done(1));

  // ---------- helpers ----------
  const utf8 = s => new TextEncoder().encode(s);
  function bytesToB64(bytes) {
    let s = '';
    for (let i = 0; i < bytes.length; i += 0x8000) s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
    return btoa(s);
  }
  const binStrToBytes = s => Uint8Array.from(s, c => c.charCodeAt(0));
  const sha1 = async (...parts) => {
    const all = new Uint8Array(parts.reduce((n, p) => n + p.length, 0));
    let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
    return new Uint8Array(await crypto.subtle.digest('SHA-1', all));
  };
  const eq = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
  // JKS uses the password as UTF-16BE bytes
  const utf16be = s => { const b = new Uint8Array(s.length * 2); for (let i = 0; i < s.length; i++) { b[2*i] = s.charCodeAt(i) >> 8; b[2*i+1] = s.charCodeAt(i) & 255; } return b; };

  async function copyText(text) {
    try { await navigator.clipboard.writeText(text); }
    catch {
      const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta);
      ta.select(); document.execCommand('copy'); ta.remove();
    }
  }
  function msg(id, text, cls) { const el = $(id); el.className = 'aapsb-msg ' + cls; el.textContent = text; }

  // Step 3 stays hidden until the key is ready. It is a plain list, not a <div>: Crowdin breaks a list
  // in a <div> that stands directly after a heading.
  const step3List = $('openSecrets').closest('ol');
  if (step3List) step3List.hidden = true;

  let secretValue = null;
  function setSecret(ksBytes, storePass, alias, keyPass) {
    const raw = [bytesToB64(ksBytes), storePass, alias, keyPass].join('|');
    secretValue = bytesToB64(utf8(raw));
    $('secretPreview').textContent = secretValue.slice(0, 16) + '…';
    done(2);
    $('s3wait').hidden = true;
    if (step3List) step3List.hidden = false;
  }

  // ---------- step 2a: existing keystore ----------
  function parseJks(bytes) {
    const v = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
    if (v.getUint32(0) !== 0xFEEDFEED) return null;
    let o = 12; const n = v.getUint32(8); const entries = [];
    const readUtf = () => { const len = v.getUint16(o); o += 2; const s = new TextDecoder().decode(bytes.subarray(o, o + len)); o += len; return s; };
    const skipCert = () => { if (v.getUint32(4) === 2) readUtf(); const len = v.getUint32(o); o += 4 + len; };
    for (let i = 0; i < n; i++) {
      const tag = v.getUint32(o); o += 4;
      const alias = readUtf(); o += 8;
      if (tag === 1) {
        const len = v.getUint32(o); o += 4;
        const key = bytes.subarray(o, o + len); o += len;
        const chain = v.getUint32(o); o += 4;
        for (let c = 0; c < chain; c++) skipCert();
        entries.push({ alias, key });
      } else { skipCert(); }
    }
    return { entries, body: bytes.subarray(0, o), digest: bytes.subarray(o, o + 20) };
  }

  // Sun JKS KeyProtector: verify key password without fully decrypting
  async function jksKeyPassOk(encKeyInfo, pass) {
    // EncryptedPrivateKeyInfo: SEQ { AlgId, OCTET STRING data }
    const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, encKeyInfo)));
    const data = binStrToBytes(asn.value[1].value);
    const salt = data.subarray(0, 20), enc = data.subarray(20, data.length - 20), check = data.subarray(data.length - 20);
    const pw = utf16be(pass);
    const plain = new Uint8Array(enc.length);
    let d = salt;
    for (let off = 0; off < enc.length; off += 20) {
      d = await sha1(pw, d);
      for (let j = 0; j < 20 && off + j < enc.length; j++) plain[off + j] = enc[off + j] ^ d[j];
    }
    return eq(await sha1(pw, plain), check);
  }

  let haveBytes = null, haveKind = null, haveJks = null;
  $('ksFile').addEventListener('change', async () => {
    const f = $('ksFile').files[0]; $('haveMsg').textContent = '';
    if (!f) return;
    haveBytes = new Uint8Array(await f.arrayBuffer());
    haveJks = null; haveKind = null;
    try { haveJks = parseJks(haveBytes); } catch { haveJks = null; }
    if (haveJks) {
      haveKind = 'jks';
      const sel = $('ksAliasSel');
      sel.innerHTML = '';
      haveJks.entries.forEach(e => sel.add(new Option(e.alias, e.alias)));
      if (haveJks.entries.length > 0) {
        sel.hidden = false; $('ksAlias').hidden = true; $('ksAlias').value = haveJks.entries[0].alias;
        sel.onchange = () => { $('ksAlias').value = sel.value; };
      }
    } else if (haveBytes[0] === 0x30) {
      haveKind = 'p12';
      $('ksAliasSel').hidden = true; $('ksAlias').hidden = false;
    } else {
      msg('haveMsg', t('errFormat'), 'err');
    }
  });
  $('samePass').addEventListener('change', () => { $('keyPassWrap').hidden = $('samePass').checked; });

  $('haveGo').addEventListener('click', async () => {
    const pass = $('ksPass').value, alias = $('ksAlias').value.trim();
    const keyPass = $('samePass').checked ? pass : $('keyPass').value;
    if (!haveBytes) return msg('haveMsg', t('errNoFile'), 'err');
    if (!haveKind) return msg('haveMsg', t('errFormat'), 'err');
    if (!pass || !alias || !keyPass) return msg('haveMsg', t('errEmpty'), 'err');
    if ([pass, alias, keyPass].some(s => s.includes('|'))) return msg('haveMsg', t('errPipe'), 'err');

    try {
      if (haveKind === 'jks') {
        const d = await sha1(utf16be(pass), utf8('Mighty Aphrodite'), haveJks.body);
        if (!eq(d, haveJks.digest)) return msg('haveMsg', t('errPass'), 'err');
        const entry = haveJks.entries.find(e => e.alias.toLowerCase() === alias.toLowerCase());
        if (!entry) return msg('haveMsg', t('errAlias', { aliases: haveJks.entries.map(e => e.alias).join(', ') }), 'err');
        if (!(await jksKeyPassOk(entry.key, keyPass))) return msg('haveMsg', t('errKeyPass'), 'err');
        setSecret(haveBytes, pass, entry.alias, keyPass);
        return msg('haveMsg', t('okHave'), 'ok');
      }
      // PKCS12
      let p12;
      try {
        const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, haveBytes)));
        p12 = forge.pkcs12.pkcs12FromAsn1(asn, pass);
      } catch (e) {
        if (/password|MAC/i.test(String(e && e.message))) return msg('haveMsg', t('errPass'), 'err');
        // Could not parse locally; let the build validate it
        setSecret(haveBytes, pass, alias, keyPass);
        return msg('haveMsg', t('okHaveUnchecked'), 'warn');
      }
      const names = [...new Set(p12.safeContents.flatMap(sc => sc.safeBags.flatMap(b => (b.attributes.friendlyName || []))))];
      if (names.length && !names.some(n => n.toLowerCase() === alias.toLowerCase())) {
        return msg('haveMsg', t('errAlias', { aliases: names.join(', ') }), 'err');
      }
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHave'), 'ok');
    } catch (e) {
      console.error(e);
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHaveUnchecked'), 'warn');
    }
  });

  // ---------- step 2b: new keystore ----------
  // Use the browser's cryptographic RNG for everything forge needs (salts, IVs, serial)
  forge.random.getBytesSync = n => String.fromCharCode.apply(null, crypto.getRandomValues(new Uint8Array(n)));
  forge.random.getBytes = (n, cb) => cb ? cb(null, forge.random.getBytesSync(n)) : forge.random.getBytesSync(n);
  let newKsBytes = null;
  $('newGo').addEventListener('click', async () => {
    const p1 = $('newPass').value, p2 = $('newPass2').value;
    if (p1.length < 8) return msg('newMsg', t('errShort'), 'err');
    if (p1 !== p2) return msg('newMsg', t('errMatch'), 'err');
    if (!/^[\x21-\x7e]+$/.test(p1) || p1.includes('|')) return msg('newMsg', t('errAscii'), 'err');
    $('newGo').disabled = true;
    msg('newMsg', t('working'), '');
    try {
      const kp = await crypto.subtle.generateKey(
        { name: 'RSASSA-PKCS1-v1_5', modulusLength: 2048, publicExponent: new Uint8Array([1, 0, 1]), hash: 'SHA-256' },
        true, ['sign', 'verify']);
      const pkcs8 = new Uint8Array(await crypto.subtle.exportKey('pkcs8', kp.privateKey));
      const key = forge.pki.privateKeyFromAsn1(forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, pkcs8))));
      const cert = forge.pki.createCertificate();
      cert.publicKey = forge.pki.setRsaPublicKey(key.n, key.e);
      cert.serialNumber = '01' + forge.util.bytesToHex(forge.random.getBytesSync(8));
      cert.validity.notBefore = new Date();
      cert.validity.notAfter = new Date(); cert.validity.notAfter.setFullYear(cert.validity.notBefore.getFullYear() + 50);
      const subject = [{ name: 'commonName', value: 'AAPS' }];
      cert.setSubject(subject); cert.setIssuer(subject);
      cert.sign(key, forge.md.sha256.create());
      const asn = forge.pkcs12.toPkcs12Asn1(key, [cert], p1, { algorithm: '3des', friendlyName: 'key0', generateLocalKeyId: true });
      newKsBytes = binStrToBytes(forge.asn1.toDer(asn).getBytes());
      setSecret(newKsBytes, p1, 'key0', p1);
      $('backupBox').hidden = false;
      msg('newMsg', t('okNew'), 'ok');
    } catch (e) {
      console.error(e);
      msg('newMsg', String(e), 'err');
      $('newGo').disabled = false;
    }
  });
  $('downloadKs').addEventListener('click', () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([newKsBytes], { type: 'application/octet-stream' }));
    a.download = 'aaps-keystore.jks';
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });

  // ---------- step 6: Google Drive access (GDRIVE_OAUTH2) ----------
  // The same Google OAuth client, scope and PKCE flow as the AAPS preparation page
  // (github.com/nightscout/aaps-ci-preparation), so the build workflow reads the value the same
  // way: base64(client_id|refresh_token). Google sends the browser to a loopback address where
  // nothing listens: the tab shows an error, but its address holds the answer. The user copies that
  // address here, and this page sends the code to Google's token endpoint, and nowhere else.
  // The PKCE verifier stays in this tab, so the code is useless to anything else that sees it.
  const GOOGLE_CLIENT_ID = '705061051276-5ssikkg2ag39l7hj9t63saq549n3s2n5.apps.googleusercontent.com';
  const GOOGLE_REDIRECT = 'http://127.0.0.1:47913/aaps-builder';
  const session = {
    get: k => { try { return sessionStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { sessionStorage.setItem(k, v); } catch {} }
  };
  const randomHex = n => [...crypto.getRandomValues(new Uint8Array(n))].map(b => b.toString(16).padStart(2, '0')).join('');
  const b64url = bytes => bytesToB64(bytes).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

  // The link is ready before the tap, so the browser opens it as a normal link and does not
  // block it as a pop-up.
  async function setGoogleLink(verifier, state) {
    const challenge = b64url(new Uint8Array(await crypto.subtle.digest('SHA-256', utf8(verifier))));
    const p = new URLSearchParams({
      client_id: GOOGLE_CLIENT_ID, redirect_uri: GOOGLE_REDIRECT, response_type: 'code',
      scope: 'https://www.googleapis.com/auth/drive.file', access_type: 'offline',
      // consent: Google sends a refresh token only when the user is asked, also after an earlier grant
      prompt: 'consent', code_challenge_method: 'S256', code_challenge: challenge, state
    });
    $('googleAuth').href = 'https://accounts.google.com/o/oauth2/v2/auth?' + p;
  }
  // A new attempt: new verifier and state
  function newGoogleAttempt() {
    const verifier = randomHex(32), state = randomHex(16);
    session.set('gVerifier', verifier);
    session.set('gState', state);
    return setGoogleLink(verifier, state);
  }
  // Keep the attempt of this tab if the page is reloaded while the user is in the Google tab
  if (session.get('gVerifier') && session.get('gState')) setGoogleLink(session.get('gVerifier'), session.get('gState'));
  else newGoogleAttempt();

  let gdriveValue = null;
  $('googleGo').addEventListener('click', async () => {
    const text = $('googleUrl').value.trim();
    if (!text) return msg('googleMsg', t('gNoUrl'), 'err');
    let params;
    try { params = new URL(text).searchParams; } catch { return msg('googleMsg', t('gNoCode'), 'err'); }
    if (params.get('error')) return msg('googleMsg', t('gDenied'), 'err');
    const code = params.get('code');
    if (!code) return msg('googleMsg', t('gNoCode'), 'err');
    if (params.get('state') !== session.get('gState')) return msg('googleMsg', t('gOldUrl'), 'err');
    $('googleGo').disabled = true;
    msg('googleMsg', t('gWorking'), '');
    try {
      const r = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams({
          client_id: GOOGLE_CLIENT_ID, code, code_verifier: session.get('gVerifier'),
          grant_type: 'authorization_code', redirect_uri: GOOGLE_REDIRECT
        })
      });
      const data = await r.json().catch(() => ({}));
      if (!r.ok) {
        msg('googleMsg', t('gFailed', { error: data.error || r.status }), 'err');
        await newGoogleAttempt();
        return;
      }
      if (!data.refresh_token) { msg('googleMsg', t('gNoRefresh'), 'err'); await newGoogleAttempt(); return; }
      gdriveValue = bytesToB64(utf8(GOOGLE_CLIENT_ID + '|' + data.refresh_token));
      $('gdrivePreview').textContent = gdriveValue.slice(0, 16) + '…';
      $('gdriveReady').hidden = false;
      $('googleUrl').value = '';
      msg('googleMsg', t('gOk'), 'ok');
      done(6);
      await newGoogleAttempt();      // the code is used up; a new tap starts a new attempt
    } catch (e) {
      console.error(e);
      msg('googleMsg', t('gFailed', { error: String(e) }), 'err');
    } finally {
      $('googleGo').disabled = false;
    }
  });

  // ---------- step 3 / 6: copy secret names and values ----------
  document.querySelectorAll('[data-aapsb-copy]').forEach(b => b.addEventListener('click', async () => {
    const kind = b.dataset.aapsbCopy;
    const values = { name: 'KEYSTORE_SET', gdrive: 'GDRIVE_OAUTH2', secret: secretValue, gdriveValue };
    await copyText(values[kind]);
    if (kind === 'secret') msg('copyMsg', t('copied'), 'ok');
    if (kind === 'name') msg('copyMsg', t('copiedName'), 'ok');
    if (kind === 'gdriveValue') msg('gdriveCopyMsg', t('gCopied'), 'ok');
    const label = b.textContent;
    b.textContent = t('copiedShort');
    setTimeout(() => { b.textContent = label; }, 2000);
  }));

  updateLinks();
  checkUser();
})();
</script>
