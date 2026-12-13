# Nightscout

(Nightscout-security-considerations)=

## 安全性考量

Nightscout 是 **AAPS** 的報告與監控伺服器：**AAPS** 會將您的資料上傳至 Nightscout，而您或照護者可以透過 Nightscout 網站或追蹤者應用程式查看資料。 Nightscout 會儲存您的醫療資料、設定檔和治療紀錄，因此建議您留意 Nightscout 網站的安全性。

在 **AAPS** 4 中，遠端控制不會透過 Nightscout 網站進行。 Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). 遠端指令會改由已配對的 **AAPSClient** 傳送；請參閱 [主端 ↔ 客戶端控制](#client-master-control)。

如果使用 Nightscout 作為 AAPS 的血糖資料來源，請務必格外謹慎。

### Nightscout 設置

你可以使用 [身份驗證角色](https://nightscout.github.io/nightscout/security) 來拒絕公眾查看你的 Nightscout 網站：請確保僅與具有`readable` 權限的使用者共享 URL，絕不要與擁有`admin` 權限的使用者共享。

Nightscout 的 `API_SECRET` 是你網站的主要密碼：切勿公開分享他。

(Nightscout-aaps-settings)=

### AAPS 設置

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### 進一步的安全設置

保持你的手機最新，如[安全第一](#preparing-safety-first)所述。

(Nightscout-manual-nightscout-setup)=

## 手動 Nightscout 設置

假設您已經有 Nightscout 網站；如果還沒有，請前往 [Nightscout](http://nightscout.github.io/nightscout/new_user/) 頁面查看完整的設定說明。接著，您也需要將以下設定新增至 Nightscout 網站。您的 Nightscout 網站版本至少須為 15。請確認您使用的是[最新版本](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version)，否則 AAPS 應用程式會顯示錯誤訊息。

* [編輯你的變數](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* 添加或編輯變數如下：
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * 可以設置各種警報來[監控幫浦](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring)，特別建議設置電池百分比的警報： 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* 儲存這些修改。你的 Nightscout 網站現在應允許顯示這些 pills。你可以在`SHOW_PLUGINS`中強制顯示這些 pills。
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout pills](../images/nightscout1.png)

## Nightscout 作為付費 SaaS（軟體即服務）

使用供應商的網站界面設置變數。如有需要，請聯繫供應商的支援服務。