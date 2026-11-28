# Nightscout设置

(Nightscout-security-considerations)=

## 安全考虑

Nightscout 是 **AAPS** 的报告和监控服务器：**AAPS** 把您的数据上传到 Nightscout，您或您的照护者可以在 Nightscout 网站或关注者应用中查看这些数据。它保存着您的医疗数据、配置文件和治疗记录，所以值得考虑如何保护您的 Nightscout 网站。

在 **AAPS** 4 中，远程控制不经过 Nightscout 网站。当客户端控制开启时（[强化模式](#client-master-control-hardened-mode)），直接在 Nightscout 中输入的治疗或目标**不会被** **AAPS** 采用。远程命令改为来自已配对的 **AAPSClient**，请参见[主机 ↔ 客户端控制](#client-master-control)。

如果使用 Nightscout 作为 AAPS 的血糖数据来源，请务必非常小心。

### Nightscout设置

您可以使用 [认证角色](https://nightscout.github.io/nightscout/security)来拒绝公众访问您的 Nightscout 网站：请确保只用 `readable` 令牌分享您的 URL，切勿使用 `admin` 令牌。

Nightscout的`API_SECRET`是您的站点主密码：请勿公开分享。

(Nightscout-aaps-settings)=

### AAPS设置

接受来自 Nightscout 的数据（配置文件更改、治疗等）是可选的，默认关闭。当客户端控制开启时（强化模式）以及在[简单模式](#preferences-simple-mode)下，下面介绍的开关会被隐藏。

* 打开 NSClientV3 插件的 **同步** 设置，有两种方法： 1) **设置**（主界面上的齿轮图标）-> **NSClientV3** -> **同步**，或 2) **配置**（☰ 菜单）-> **通讯** -> NSClientV3 下的 "**设置**"。
* 启用 "上传数据到 NS"。
* "上传血糖数据到 NS" 在您的血糖来源的设置中（**配置 → 血糖来源 → 设置**）。请启用它，除非您的 AAPS 血糖数据来源是 Nightscout：这种情况下**不要**启用它。
* 除非 Nightscout 是您的血糖数据来源，否则不要启用 "从 NS 接收 CGM 数据"。

#### 不要从Nightscout同步

Keeping all the "Receive … from NS" options disabled makes sure no Nightscout change will be used by AAPS:

![Nightscout仅上传](../images/preferences/settings_nsclient_sync.png)

#### 接受来自Nightscout的更改

启用这些选项后，您可以通过 Nightscout 更改 AAPS 的设置，例如修改和切换配置文件、临时目标以及添加碳水化合物，AAPS 会考虑这些数据。只有当客户端控制和简单模式都关闭时，这些选项才会显示。  
请注意，胰岛素治疗只会像 "不输注大剂量，仅记录" 那样用于计算。

![已启用的 Nightscout 接收选项](../images/NSsafety3.png)

### 其他安全设置

请按照[安全第一](#preparing-safety-first)中的说明保持您的手机更新。

(Nightscout-manual-nightscout-setup)=

## 手动Nightscout设置

这里假设您已经有一个 Nightscout 网站；如果没有，请访问 [Nightscout](http://nightscout.github.io/nightscout/new_user/) 页面，查看完整的设置说明。下面的说明是您还需要添加到 Nightscout 网站的设置。您的 Nightscout 网站至少需要版本 15，所以请检查您使用的是[最新版本](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version)，否则 AAPS 应用中会出现错误信息。

* [编辑您的变量](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* 按如下方式添加或编辑变量：
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * 可以为[泵状态监测](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring)设置各种警报，特别是电池电量警报： 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* 保存更改。现在，您的Nightscout站点应该允许您显示这些胶囊图标。您可以通过在`SHOW_PLUGINS`中添加它们来强制默认显示。
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout 胶囊图标](../images/nightscout1.png)

## Nightscout作为付费SaaS（软件即服务）

使用供应商Web界面设置变量。如有必要，请联系供应商支持服务。