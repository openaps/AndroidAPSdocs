(aaps-ci-preparation)=

# 浏览器构建 – 第 2 步：创建您的签名密钥库

```{note}
这是 [AAPS 浏览器构建指南](BrowserBuild.md) 的**第 2 步**。请先完成 [第 1 步 – 创建您的 GitHub 复刻（fork）](BrowserBuildFork.md)。
```

AAPS 必须使用存储在 **Java KeyStore（JKS）**中的私钥进行签名。这是整个过程中最重要的决定，因为它决定了您以后能否在不重新安装的情况下**升级** AAPS。

```{note}
在接下来的步骤中，您将把私密信息（您的密钥库，以及之后的 Google Drive 访问权限）作为 **secret**（密钥）存储在 GitHub 中。 secret 就是一个加密的值，只有您自己的构建才能读取它。其他任何人都看不到它，即使是查看您复刻的人也看不到。这样可以确保您的构建只属于您自己。
```

## 选择您的密钥库方案

请阅读两个选项，然后选择符合您情况的那一个。

### 选项 1 – 生成新的密钥库（新用户）

如果以下**任何一项**符合您的情况，请选择此选项：

- 这是您**第一次**构建 AAPS。
- 您没有以前在 Android Studio（电脑）中构建时使用的密钥库。
- 您忘记了密钥库密码或别名。

```{warning}
使用**选项 1** 构建 AAPS 会创建一个全新的密钥库，因此**无法直接升级您现有的 AAPS**。要换用这个新构建，您必须导出设置，卸载旧的 AAPS，安装新的 AAPS，然后再次导入设置。请按照 [使用新的密钥库重新安装 AAPS](#reinstall-aaps) 中的步骤操作。
```

**→ [继续选项 1 – 生成新的密钥库](BrowserBuildO1.md)**

### 选项 2 – 上传您现有的密钥库（现有 / 以前的用户）

如果您**已经有**以前在电脑上用 Android Studio 构建 AAPS 时使用的 `.jks` 密钥库，**并且**您知道它的密码和别名（通常是 `key0`），请选择此选项。

这样您当前安装的 AAPS 仍然可以升级：以后的更新将使用同一个密钥库。

**→ [继续选项 2 – 上传您现有的密钥库](BrowserBuildO2.md)**

----

```{note}
在下一页，您将选择您的设备（电脑或 iPhone）。然后，每个设备页面都会一步一步引导您：用适合该设备的方法下载并打开准备文件，并创建您的密钥库。构建好的 AAPS 应用将保存在您的 Google Drive 中。
```

**下一步：选择上面的[选项 1](BrowserBuildO1.md) 或[选项 2](BrowserBuildO2.md)，然后按照适合您设备的页面操作。**

----

(ci-keystore-export)=

## 导出您的密钥库（可选）

如果您想导出已存储的密钥库，请使用此方法。

此脚本会将您之前配置的密钥库信息（来自选项 1 或选项 2）导出为一个有密码保护的 ZIP 文件，保存到您 Google Drive 中的 `/AAPS/KeyStore` 目录。

```{warning}
使用此导出方法之前，请确保您已完成密钥库和 Google Drive 的设置。
```

### 步骤：

1. **添加 ZIP 密码 secret：**
   - 进入您仓库的 **Settings** → **Secrets and variables** → **Actions**
   - 点击 **New repository secret**
   - 在 **Name** 字段中输入：`ZIP_PASSWORD`
   - 在 **Secret** 字段中输入您自己设定的 ZIP 加密密码
   - 密码只能使用英文字母和数字（不要使用特殊符号）
   - 点击 **Add secret**

   ![aaps_ci_zip_password.png](../images/Building-the-App/CI/aaps_ci_zip_password.png)

2. **运行导出工作流：**
   - 进入您仓库中的 **Actions** 标签页
   - 选择 **CI Keystore Export**
   - 点击 **Run workflow**
   - 导出的密钥库 ZIP 文件将保存到您的 Google Drive 中

   ![aaps_ci_keystore_export.png](../images/Building-the-App/CI/aaps_ci_keystore_export.png)

   ![aaps_ci_keystore_export_run.png](../images/Building-the-App/CI/aaps_ci_keystore_export_run.png)

```{toctree}
:hidden:

选项 1 – 生成新的密钥库 <BrowserBuildO1.md>
选项 2 – 上传您现有的密钥库 <BrowserBuildO2.md>
```
