(github-cherry-pick)=

# 浏览器构建：挑选（cherry-pick）提交

```{note}
这是一项可选的高级操作。它只适用于使用**复刻（fork）**构建的情况（[浏览器构建第 1–4 步](../SettingUpAaps/BrowserBuild.md)）。 **AAPS Builder** 仓库不包含此工作流。
```

只有在开发者请您在某个更改进入正式发布版本之前进行测试时（他们会给您一个或多个提交哈希值），才使用此功能。

## 开始之前

- [同步您的复刻](#Update-to-new-version-update-your-repo)：此工作流构建的是您分支的当前状态，而不是您从列表中选择的版本。
- 必须已授权 Google Drive（[第 3 步](../SettingUpAaps/BrowserBuildGoogleDrive.md)）：构建好的应用会像普通构建一样保存在那里。

## 运行工作流

1. 在您的 AndroidAPS GitHub 复刻中，打开 **Actions**。
2. 展开 **All workflows**，然后选择 **Cherry Pick CI (Pre-release Feature Backport)**。
3. 点击 **Run workflow**，然后填写：

   ![aaps_cherry-pick_ci](../images/Building-the-App/CI/aaps_cherry_pick_ci.png)

   - **Use workflow from**：要添加提交的分支，通常为 `master`。
   - **Upstream repository**：提交的来源。除非开发者另有说明，否则请保留 `nightscout/AndroidAPS`。
   - **Commit hash(es) to cherry-pick**：您得到的提交哈希值，用空格分隔。
   - **Select Build Variant**：请参阅[变体](#browserbuild-variant)（通常为 `fullRelease`）。
4. 点击 **Run workflow**（运行工作流）。完成后，应用会保存在您的 Google Drive 中，与[普通构建](../SettingUpAaps/BrowserBuildAPK.md)之后一样。
