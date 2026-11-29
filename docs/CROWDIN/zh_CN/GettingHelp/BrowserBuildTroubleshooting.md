(aaps-ci-troubleshooting)=

# 浏览器构建：故障排除

```{note}
本页收集了 [AAPS 浏览器构建指南](../SettingUpAaps/BrowserBuild.md) 的故障排除提示。
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### 第 1 步：仓库

(aaps-builder-ts-repo-exists)=

#### “my-aaps already exists in this account”（此账户中已存在 my-aaps）

![仓库已存在](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

您已经有这个仓库了，例如之前尝试时创建的。关闭 GitHub 标签页，在设置页面的第 1 步中保留这个名称，然后继续。如果您已经为它完成了第 2 步和第 3 步，您的密钥仍然在里面：请继续[第 4 步](#aaps-builder-step4)。如果它是用旧版本的设置页面创建的，请按照[更新 AAPS](#aaps-builder-updates) 中的说明更新一次它的工作流。您想重新开始？请输入另一个名称，例如 `my-aaps-2`，并在第 2 步中使用同一个密钥库。

(aaps-builder-ts-user-not-found)=

#### “没有使用此名称的 GitHub 用户”

![没有该 GitHub 用户](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- 第 1 步中出现**“没有使用此名称的 GitHub 用户”**：请输入您的 GitHub 用户名（与您的 GitHub 个人资料中显示的一样），而不是您的电子邮件地址。
- **没有“Build AAPS”或“Run workflow”按钮，或者仓库是空的**：说明该仓库不是从模板创建的。删除它（**Settings** → 页面底部 → **Delete this repository**），然后用**创建我的私有仓库**按钮重新完成[第 1 步](#aaps-builder-step1)。

### 第 3 步：secret

(aaps-builder-ts-404)=

#### “Page not found”（404，找不到页面）

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **设置页面打开 GitHub 时显示“Page not found”（404）**：请在同一个浏览器中登录 github.com（未登录时，GitHub 对私有仓库会显示 404）。如果您已经登录，说明设置页面第 1 步中的用户名或仓库名称与您的仓库不一致。请输入准确的名称。

### 第 4 步：构建

(aaps-builder-ts-workflow-not-found)=

#### “This workflow does not exist”（此工作流不存在）

![This workflow does not exist（此工作流不存在）](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

仓库刚创建后，GitHub 可能还没有读取它的工作流文件：**Actions** 选项卡中没有 **Build AAPS**，也没有 **Run workflow** 按钮。对该文件做任何小的修改都会让 GitHub 读取它：

1. 在您的仓库中打开 **Code**，然后依次打开文件夹 `.github`、`workflows` 和文件 `build.yml`。
2. 点击文件右上角的 **⋯** 菜单，然后点击 **Edit file… In place**（在电脑上，点击铅笔图标）。

   ![文件菜单](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. 点击文本的最末尾，添加一个空行（回车键）。点击顶部的 **Commit changes…**（提交更改）。

   ![编辑器](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. 再次点击 **Commit changes**。

   ![Commit changes（提交更改）](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. 再次打开 **Actions** 选项卡：**Build AAPS** 现在出现在工作流列表中（在手机上，点击 **All workflows** 左侧的图标打开这个列表）。点击它，然后点击 **Run workflow**。

   ![工作流列表](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### 构建失败（红色叉号）

1. 在设置页面上，点击**打开我的构建**，然后点击带有红色叉号的构建。

   ![失败的构建](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. 构建页面会显示 **Failure**（失败），以及失败的部分：**AAPS / Check**（仓库、secret、版本或变体有问题：什么都没有构建）或 **AAPS / Build AAPS**。

   ![构建页面：Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. 向下滚动到 **Annotations**（注释），滚动时手指放在文字上，不要放在图表上。红色的行说明了问题：点击 **Show more**（显示更多）阅读完整的消息，然后在下面找到它。

   ![Annotations（注释）](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **“Secret KEYSTORE_SET is missing”**（缺少 KEYSTORE_SET secret）：请完成设置页面的第 3 步。
- **构建停止并显示“This repository is PUBLIC”**（此仓库是公开的）：在您的仓库中打开 **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private**，然后重新构建。
- **“Version … does not exist”**（版本 … 不存在）：只能构建 **AAPS** 已发布的版本，也就是 nightscout/AndroidAPS 的[标签页面](https://github.com/nightscout/AndroidAPS/tags)上列出的版本，例如 `3.3.2.0`。 `dev` 这样的分支名称不能用。请使用 `latest`，或者完全按照列表输入一个标签。
- **“Variant … is not supported”**（不支持变体 …）：您的工作流文件是旧版本。请按照[更新 AAPS](#aaps-builder-updates) 中的说明替换它。
- **“The secret is too short”**（secret 太短）、**“The secret is not a valid code”**（secret 不是有效的代码）或 **“The secret does not contain a keystore”**（secret 中不包含密钥库）：粘贴到 secret 中的文字不对，通常是粘贴了 `KEYSTORE_SET` 这个词本身，或者只粘贴了代码的一部分。在您的仓库中打开 **Settings** → **Secrets and variables** → **Actions**，编辑 `KEYSTORE_SET`，然后重新粘贴通过**复制 secret** 得到的长代码（如果您已经关闭了设置页面，请先重新完成第 2 步）。
- **“Keystore, password or alias is wrong”**（密钥库、密码或别名错误）：请检查您的密钥库的密码和别名，然后重新完成设置页面的第 2 步和第 3 步。
- **“Google Drive access has expired or was revoked”**（Google Drive 访问权限已过期或已被撤销）：请重新完成[第 6 步](#aaps-builder-google-drive)，并更新 `GDRIVE_OAUTH2` secret。
- 在不到一分钟后出现**“Process completed with exit code 1”，并且有一条只包含 `services.gradle.org` 链接的红色行**：说明构建无法下载 Gradle，这是构建应用所需的一个工具。 Gradle 网站没有响应。您的仓库和设置都没有问题。等待半小时，然后[重新运行构建](#aaps-ci-rerun)。
- **其他错误**：[阅读构建日志](#aaps-ci-read-the-logs)，然后[重新运行构建](#aaps-ci-rerun)。如果再次以同样的方式失败，请带上失败步骤的名称和错误行寻求帮助。切勿分享您的 secret 的内容。

### 第 5 步：应用

- **没有 Download 链接，或者打开了 GitHub 应用**：GitHub 应用无法下载构建版本。请按照[第 5 步](#aaps-builder-step5)中的说明，在 Chrome 中打开构建。要阻止 GitHub 链接在应用中打开：Android **设置** → **应用** → **GitHub** → **默认打开** → 关闭**打开支持的链接**。

## AAPS-CI 故障排除

(aaps-ci-read-the-logs)=
### 第一步：找出问题所在

构建失败时，GitHub 会保存每个步骤的日志。日志会告诉您哪个步骤失败了以及失败的原因。在尝试其他操作之前请先阅读日志：您要在本页查找的就是其中的错误信息，帮助您的人也会向您要这些信息。

1. 在您的 GitHub 中的 AndroidAPS 副本里，打开 **Actions**。失败的构建带有一个红色叉号。点击它的名称。

   ![Actions 列表中失败的运行](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. 运行摘要显示 **Failure**（失败），下方是失败的作业（**Build AAPS**，带有红色叉号）。

   ![运行摘要](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. 向下滚动到 **Annotations**（注释），然后点击红色的 **Build AAPS** 行。

   ![Annotations（注释）](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. 作业会打开。带有灰色对勾的步骤已成功。带有红色叉号的步骤就是失败的步骤：GitHub 会为您自动展开它。它之后的步骤被跳过了（灰色圆圈）。

   ![作业步骤](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. 请阅读 `Error: Process completed with exit code 1.` 正上方的几行：它们说明了问题所在。在这个例子中，步骤 **Retrieving Google Drive access token** 失败，显示 `invalid_grant` 和 `Token has been expired or revoked.`，请参阅 [Google 刷新令牌已过期](#aaps-ci-google-token-expired)。

   ![日志中的错误](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
需要求助？请提供失败步骤的名称和错误行（像上面那样的截图就可以）。切勿分享您的 secret 的内容。
```

(aaps-ci-update-secret)=
#### 更新 secret

很多修复方法都需要替换某个 secret 的值。在您的 GitHub 中的 AndroidAPS 副本里，打开 **Settings** → **Secrets and variables** → **Actions**，然后点击 secret 旁边的铅笔图标。

![Secret 列表](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

输入或粘贴新的值，然后点击 **Update secret**（更新 secret）。 GitHub 从不显示旧的值：该字段始终是空的。

![Update secret（更新 secret）](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### 修复后重新运行构建

修复原因后，您不需要从头开始：打开失败的运行，点击 **...**（右上角），然后点击 **Re-run failed jobs**（重新运行失败的作业）。

![重新运行菜单](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

点击 **Re-run jobs**（重新运行作业）。您也可以像平常一样，通过 **Run workflow** 开始一次新的构建。

![重新运行对话框](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### aaps-ci-preparation 网页
  - 准备页面由一个临时的本地服务器（例如电脑上的 Simple Web Server）显示，这个服务器也会接收 Google 刷新令牌。
  - 如果您看到下面的界面，说明本地服务器已经停止或无法访问。
  - 关闭准备页面，检查本地服务器是否正在运行，然后按照第 2 步中的相同方法重新打开 aaps-ci-preparation.html，并完成剩下的步骤。在设置过程中首次建立 Google 连接时尤其需要这样做。

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### Google 刷新令牌已过期
  - Google OAuth2 刷新令牌如果 6 个月未使用就会过期，在其他情况下也可能失效（例如，您更改了 Google 账户密码，或手动撤销了访问权限）。更多详情请参阅 [Google OAuth2 文档](https://developers.google.com/identity/protocols/oauth2)。
  - 在[构建日志](#aaps-ci-read-the-logs)中，步骤 **Retrieving Google Drive access token** 失败，显示 `invalid_grant` 和 `Token has been expired or revoked.`：

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - 如果您的构建因为 Google 刷新令牌过期或被撤销而失败，您需要重新完成 [Google Drive 授权](#aaps-ci-google-drive-auth)步骤以获取新的 `GDRIVE_OAUTH2` 令牌，在您的 GitHub 仓库中[更新 secret](#aaps-ci-update-secret)，然后[重新运行构建](#aaps-ci-rerun)。
  - 如果授权再次失败，或者 Google 不再请求您的同意，请先从您的 Google 账户中删除现有的 AAPS 访问权限，请参阅[下文](#aaps-ci-google-remove-access)。

(aaps-ci-google-remove-access)=
### 从您的 Google 账户中删除 AAPS 的访问权限并重新开始授权
  - 如果 Google Drive 授权一直失败，或者您想从干净的状态重新开始，请先删除您之前授予 AAPS 的访问权限，然后重新进行授权。
  - 在手机上打开 [https://myaccount.google.com](https://myaccount.google.com)，点击**安全性**，向下滚动到**您与第三方应用和服务之间的关联**（Your connections to third-party apps & services），然后打开已关联应用的列表。您也可以直接打开 [https://myaccount.google.com/connections](https://myaccount.google.com/connections)。
  - 点击列表中的 **AAPS**。

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - 该页面显示您授予 AAPS 的访问权限（与该应用一起使用的 Google Drive 文件）。点击**全部删除**（Delete all）删除该关联，或者先点击**查看详情**（See details）查看。

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - 在详情页面上，点击**移除所有访问权限**（Remove all access）。

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - 点击**确认**。

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Google 会确认 AAPS 已不再拥有访问权限。 AAPS 不再出现在已关联应用的列表中。

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - 现在干净地重新开始授权：关闭准备页面和文件管理器应用（**两者都要**关闭），从文件管理器重新打开 aaps-ci-preparation.html，然后重新完成 [Google Drive 授权](#aaps-ci-google-drive-auth)步骤。 Google 会再次请求您授予访问权限，页面会提供一个新的 `GDRIVE_OAUTH2` 令牌。
  - 在您的 GitHub 仓库中用新令牌[更新 `GDRIVE_OAUTH2` secret](#aaps-ci-update-secret)，然后[重新运行构建](#aaps-ci-rerun)。

(aaps-ci-disable-software)=
### 禁用可能干扰 OAuth 验证的软件
  - 在尝试获取 OAuth 密钥之前，请先禁用手机上的所有 VPN 或安全应用（防火墙、反恶意软件等）。

(aaps-ci-actions-permission)=
### 检查 GitHub Actions 权限设置
  - 请确保 GitHub Actions 策略设置为“Allow all actions and reusable workflows”（允许所有操作和可重复使用的工作流）（Settings → Actions → General）。如果您更改了它，请点击选项下方的**保存**。

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### 检查 GitHub 工作流权限设置
  - 如果构建立即失败，并出现与下面类似的“Invalid workflow file”（无效的工作流文件）错误，说明您的仓库的默认工作流权限限制太严格：

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - 请确保 Workflow permissions 设置为“Read and write permissions”（读写权限）（Settings → Actions → General → Workflow permissions），然后保存并重新运行构建工作流。

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### 构建在检查密钥库密码时失败
  - 在[构建日志](#aaps-ci-read-the-logs)中，步骤 **Validating keystore, alias and password** 失败，显示 `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect`，之后是 `Keystore was tampered with, or password was incorrect`。构建会在这里停止：在构建 AAPS 之前会先检查密钥库和密码。

  ![构建日志中的密钥库密码错误](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - 构建工作流会完整保留您密码中的每个字符。请完全按原样输入 `KEYSTORE_PASSWORD` 和 `KEY_PASSWORD`，不要添加反斜杠或任何其他转义字符。如果您添加了反斜杠，请用原样的密码[更新这些 secret](#aaps-ci-update-secret)。下面的例子是错误的：密码是 `Example2026`，反斜杠是多加的。

  ![添加了反斜杠的密码](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - 如果您的密码正确，但构建在为 APK 签名时仍然失败，而且密码包含 `$`、反引号、`"` 或 `\`，说明您复刻中的工作流文件早于 2026 年 9 月，仍然会解析这些字符。将[您的复刻同步](#Update-to-new-version-update-your-repo)到最新的 dev，然后重新运行构建工作流。
  - 竖线 `|` 是一个特殊情况。[选项 1](#aaps-ci-option1) 的准备页面会把密钥库、密码和别名合并成一个 `KEYSTORE_SET` secret，用 `|` 分隔，工作流再按这个字符把它拆开。准备页面生成的密码只包含字母和数字，所以使用选项 1 时不会出现这个问题。只有当您自己用包含 `|` 的密码组合出 `KEYSTORE_SET` secret 时，才会出现这个问题。这种情况下，请删除 `KEYSTORE_SET`，改为输入[选项 2](#aaps-ci-option2) 中的各个单独的 secret。
