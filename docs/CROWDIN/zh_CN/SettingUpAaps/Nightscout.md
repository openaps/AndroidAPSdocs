# Nightscout设置

(Nightscout-security-considerations)=

## 安全考虑

Nightscout 是 **AAPS** 的报告和监控服务器：**AAPS** 把您的数据上传到 Nightscout，您或您的照护者可以在 Nightscout 网站或关注者应用中查看这些数据。它保存着您的医疗数据、配置文件和治疗记录，所以值得考虑如何保护您的 Nightscout 网站。

在 **AAPS** 4 中，远程控制不经过 Nightscout 网站。 Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). 远程命令改为来自已配对的 **AAPSClient**，请参见[主机 ↔ 客户端控制](#client-master-control)。

如果使用 Nightscout 作为 AAPS 的血糖数据来源，请务必非常小心。

### Nightscout设置

您可以使用 [认证角色](https://nightscout.github.io/nightscout/security)来拒绝公众访问您的 Nightscout 网站：请确保只用 `readable` 令牌分享您的 URL，切勿使用 `admin` 令牌。

Nightscout的`API_SECRET`是您的站点主密码：请勿公开分享。

(Nightscout-aaps-settings)=

### AAPS设置

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### 其他安全设置

请按照[安全第一](#preparing-safety-first)中的说明保持您的手机更新。

(Nightscout-manual-nightscout-setup)=

## 手动Nightscout设置

这里假设您已经有一个 Nightscout 网站；如果没有，请访问 [Nightscout](http://nightscout.github.io/nightscout/new_user/) 页面，查看完整的设置说明。下面的说明是您还需要添加到 Nightscout 网站的设置。 Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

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