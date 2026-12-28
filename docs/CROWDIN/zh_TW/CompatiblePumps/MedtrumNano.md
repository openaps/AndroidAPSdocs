(medtrum-nano-300u)=
# Medtrum Nano 200U / 300U

這些是配置Medtrum胰島素幫浦的指導說明。

```{contents} Table of contents
:depth: 1
:local: true
```

## 幫浦與AAPS的功能
* 支援所有循環功能（SMB、TBR等）
* 自動夏令時間（DST）與時區處理
* AAPS驅動不支援延長注射

## 硬體和軟體需求
* **與Medtrum幫浦基座及儲液瓶相容的修補版**
    - 目前支援：
        - Medtrum TouchCare Nano 200U 搭配幫浦底座，型號：**MD0201** 和 **MD8201**。
        - Medtrum TouchCare 300U與幫浦基座參考：**MD8301**。
        - 如果你擁有不支援的型號，並願意捐贈硬體或協助測試，請透過discord與我們聯繫[這裡](https://discordapp.com/channels/629952586895851530/1076120802476441641)。
* 依照[建置 APK](../SettingUpAaps/BuildingAaps.md)的說明**建置並安裝 AAPS**。
* **相容的 Android 手機** 需具備 BLE 藍牙連線
    - 請參見 AAPS [發行說明](../Maintenance/ReleaseNotes.md)

## 開始之前

**安全第一** 不要在無法修復錯誤的環境中進行此過程（需要備用修補版、胰島素和幫浦控制裝置）。

**PDM與Medtrum App將無法與AAPS啟動的修補版一起運作。** 之前你可能使用PDM或Medtrum App向你的幫浦發送指令。基於安全考量，你只能使用與啟動該修補版的裝置或App。

*這並不意味著你應該丟棄PDM。建議將他放在安全的地方作為備用，以防緊急情況發生，例如手機遺失或AAPS無法正常運作。*

**你的幫浦在未連線至AAPS時不會停止輸送胰島素** 預設的基礎率已經在幫浦上設定，並在目前啟動的設定檔中定義。只要AAPS運作正常，他將發送臨時基礎率指令，最多持續120分鐘。如果由於任何原因幫浦未接收到新指令（例如由於幫浦與手機距離過遠導致通訊中斷），當臨時基礎率結束時，幫浦將回到預設的基礎率。

**AAPS 設定檔不支援 30 分鐘的基礎率時段** 如果您是 AAPS 新手，正在首次設定基礎率設定檔，請注意，AAPS 不支援從半點開始的基礎率；您需要調整基礎率設定檔，讓基礎率從整點開始。例如，如果你的基礎率為 1.1 單位，並於 09:30 開始，持續時間為 2 小時，於 11:30 結束，這將無法正常工作。你需要將此 1.1 單位的基礎率更改為 9:00-11:00 或 10:00-12:00 的時間範圍。儘管Medtrum幫浦硬體本身支援30分鐘基礎率增量，但AAPS目前無法在其算法中考慮這些增量。

**AAPS不支援0U/h的設定檔基礎率** 儘管Medtrum幫浦支援零基礎率，但AAPS使用設定檔基礎率的倍數來確定自動治療，因此無法使用零基礎率。設定檔的最低基礎率為 0.05 U/h。

可以透過“中斷幫浦”功能或停用循環/臨時基礎率或暫停循環/臨時基礎率的組合來實現臨時的 0 單位基礎率。

## 設定

```{caution}
使用 **AAPS** 啟動貼片時，您**必須**關閉所有其他能與 Medtrum 幫浦底座通訊的裝置，例如正在使用的 PDM 或 Medtrum App。
```

### 步驟1：選擇Medtrum幫浦

#### 選項 1：新安裝

如果您是首次安裝**AAPS**，請依照**設定嚮導**的指示完成設定。進入**幫浦**步驟時，請選取**Medtrum**。

如果不確定，也可以先選取**虛擬幫浦**，完成**AAPS**設定後再選取**Medtrum**（請參閱選項 2）。

![設定嚮導中的幫浦步驟](../images/setup-wizard/Wizard-Pump.png)

#### 選項 2：組態畫面

如果已安裝 AAPS，您可以在[組態建置工具 > 幫浦](#Config-Builder-pump)中選取**Medtrum**幫浦：

開啟左上角的**選單**（☰），依序點選**組態設定** > **幫浦**，然後選取**Medtrum**卡片。同一時間只能啟用一台幫浦。

![「組態設定 > 幫浦」中的 Medtrum 外掛](../images/v4/Configuration/configuration_pump_list_4.png)

選取後，**Medtrum**卡片會顯示兩個按鈕：**設定**和**開啟外掛**：

![在「組態設定 > 幫浦」中選取的 Medtrum 外掛](../images/v4/Pumps/medtrum_enabled.png)

點選**開啟外掛**（或**管理 → 幫浦**）即可開啟 Medtrum 幫浦畫面。您可以在此更換貼片並查看幫浦狀態。啟動貼片前，畫面如下：

![配對前的 Medtrum 幫浦畫面](../images/v4/Pumps/medtrum_pump_screen.png)

(medtrum-step-2)=
### 步驟2：變更Medtrum設置

在**組態設定** > **幫浦**中的**Medtrum**卡片上，點選**設定**。您也可以點選 Medtrum 幫浦畫面右上角的齒輪圖示。這會開啟**Medtrum 幫浦設定**：

![Medtrum 驅動程式設定](../images/v4/Pumps/medtrum_settings.png)

```{note}
現在已沒有**序號**設定。首次啟動貼片時，**AAPS**會透過藍牙掃描尋找您的幫浦底座（請參閱[步驟 3](#medtrum-activate-patch)），並記住其序號。如要使用其他幫浦底座，請參閱[解除配對](#medtrum-unpair)。
```

#### 警報設定

***預設：嗶聲。***

此設定會變更幫浦在發生警告或錯誤時提醒您的方式。

- **嗶聲**：貼片在警報和警告時會發出嗶聲。
- **靜音**：貼片在警報和警告時不會發出提示音。

注意：在靜音模式下，**AAPS**仍會依照手機的音量設定發出警報聲。如果您沒有回應警報，貼片最後仍會發出嗶聲。

#### 幫浦警告通知

***預設：已啟用。***

此設定會變更**AAPS**顯示非重大幫浦警告通知的方式。啟用後，幫浦發出警告時，手機會顯示通知，包括：
- 電池電量低
- 藥量不足（20 單位）
- 貼片即將到期

如果幫浦警報設為**靜音**，建議保持此功能啟用。無論是否啟用此功能，這些警告也會顯示在 Medtrum 幫浦螢幕的[啟動中的警報](#medtrum-active-alarms)下。

(medtrum-patch-expiration)=
#### 貼片到期

***預設：已啟用。***

此設置更改修補版的行為。啟用後，貼片會在 3 天後到期；如果已開啟音效，屆時會發出音效警告。 3 天 8 小時後，貼片會停止運作。

如果停用此設定，貼片在停止運作前不會發出警告。使用較新版本的幫浦底座韌體時，貼片最多可運作 5 天。

#### 幫浦到期警告 [小時]

***預設：72小時。***

此設定可變更到期警告的時間。啟用[貼片到期](#medtrum-patch-expiration)後，**AAPS** 會在註冊後經過此處設定的小時數時顯示通知。

#### 每小時最大胰島素 [單位]

***預設：25U。***

此設置更改每小時最多輸送的胰島素量。超過此時間限制後，貼片會暫停運作並發出警報。您可以按下幫浦螢幕上的**重設警報**按鈕重設警報，請參閱[重設警報](#nano-reset-alarms)。

根據你的胰島素需求，設置一個合適的值。

#### 每日最大胰島素 [單位]

***預設：80U。***

此設置更改每日最多輸送的胰島素量。超過此時間限制後，貼片會暫停運作並發出警報。您可以按下幫浦螢幕上的**重設警報**按鈕重設警報，請參閱[重設警報](#nano-reset-alarms)。

根據你的胰島素需求，設置一個合適的值。

Both maximums are in units of insulin (U), also when you use a concentrated insulin such as U200. **AAPS** converts them for the patch. The highest value you can set depends on the patch and on the concentration: with U100 insulin, a Nano 200U patch takes up to 40 U per hour and 180 U per day.

If you use U200 insulin and you set these values in **AAPS** 4.0.1 or older: the patch stopped at twice the value you had set. It now stops at the value you see. Check that both values still fit your needs.

#### 重新掃描以便修正連線錯誤

***預設：關閉。***

位於**進階設定**下。

只有在遇到連線問題時才啟用此功能。啟用後，驅動程式會在嘗試重新連線前，再次搜尋幫浦。請確認**AAPS** 的位置權限設為「一律允許」。

### 步驟 2b：AAPS 警示設定

這些設定不屬於 Medtrum 驅動程式的一部分。請點選主畫面右上角的**設定**（齒輪）圖示來開啟。詳細資訊請參閱[設定](../SettingUpAaps/Preferences.md)。

#### 藍牙監控

開啟**設定** > **幫浦**：

![設定 > 幫浦](../images/preferences/settings_pump.png)

**藍牙監控**：如果**AAPS** 無法連線至幫浦，會將手機的藍牙關閉 1 秒。這可能有助於解決部分手機的藍牙凍結問題。

如果您經常遇到幫浦連線問題，請啟用此設定。

#### 本地警報

開啟**設定** > **本機警示**：

![設定 > 本機提醒](../images/preferences/settings_local_alerts.png)

##### 當幫浦無法使用時發出警報

***預設：已啟用。***

啟用 Medtrum 驅動程式時，此設定會強制開啟。當幫浦無法使用時，此設定會發出警示。例如，幫浦超出訊號範圍，或因貼片或幫浦底座故障而沒有回應時，就可能發生這種情況；例如水滲入幫浦底座與貼片之間。

出於安全考量，此設置無法停用。

##### 幫浦無法連線門檻

***預設：30分鐘。***

此設定可調整**AAPS** 等待多久後，才發出幫浦無法使用的警示。

使用 Medtrum 幫浦時，您可以變更此設定；但基於安全考量，建議維持 30 分鐘。

(medtrum-activate-patch)=
### 步驟3：啟動貼片

**在繼續之前：**
- 請備妥 Medtrum 幫浦底座和新的藥量貼片。
- 請關閉其他可與 Medtrum 幫浦連線的裝置（PDM 和 Medtrum App）。
- 建議先完成**AAPS** 設定，並[啟用設定檔](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)。如果目前沒有啟用中的設定檔，註冊流程會先顯示**需要設定檔**步驟，讓您選擇要啟用的設定檔。

#### 開始註冊

開啟[Medtrum 幫浦畫面](#nano-overview)（**管理 → 幫浦**），然後點選**更換貼片**。如果您已設定[設定保護](#Preferences-protection)，必須先輸入密碼或 PIN 碼。

如果目前已有啟用中的貼片，系統會要求您先將其停用。請參閱[停用貼片](#nano-deactivate-patch)。

註冊流程會以嚮導方式逐步進行。按照提示填充並啟動新的修補版。您可以在任何步驟點選**取消**以停止流程。

```{important}
請等嚮導提示後（完成預充填後），再將貼片貼在身上並插入導管。
```

依據您的設定，您看到的初始步驟會有所不同：

1. **需要設定檔**：只有在沒有啟用中的設定檔時才會顯示。選擇要套用的設定檔，然後繼續。
2. **尋找幫浦**：只會在首次使用時，或使用[解除配對](#medtrum-unpair)後顯示。將幫浦底座連接至全新的貼片以開啟電源。 **AAPS** 會搜尋附近的 Medtrum 幫浦底座（名稱開頭為 `MT`）。在清單中點選您的幫浦底座。 **AAPS** 會儲存其序號，然後直接進入貼片填充步驟。

   ![「尋找幫浦」步驟：正在搜尋 Medtrum 幫浦底座](../images/medtrum/activation/FindPump.png)

3. **啟動貼片**：僅限 **AAPS** 已經識別您的幫浦底座時使用。螢幕上會顯示「沒有啟動中的貼片」。按下 **下一步**，開始啟動流程。確認幫浦底座**尚未**連接貼片，然後點選 **下一步**。

![開始啟動](../images/medtrum/activation/StartActivation.png)

#### 連接並填充貼片

![填充修補版](../images/medtrum/activation/FillPatch.png)

將幫浦底座連接到貼片，排出殘留空氣，並將胰島素注入貼片。啟動至少需要 70 單位的胰島素。螢幕會顯示儲藥槽的容量。請先不要將貼片貼在身上。

偵測到貼片且填充完成後，就會出現 **下一步** 按鈕。點選該按鈕。

#### 選取胰島素

只有在 **AAPS** 中設定了多種胰島素時，才會顯示此步驟。 Select the insulin you are filling the patch with, then tap **Next**. If you chose another insulin than the one in use, **AAPS** switches to it now, before the prime. If **AAPS** cannot make the switch, the wizard stays on this step and a message tells you why.

#### 填充修補版

![半按](../images/medtrum/activation/HalfPress.png)

**請勿**移除安全鎖。半按貼片上的針頭按鈕，然後點選 **下一步**，開始預充。

![填充進度](../images/medtrum/activation/PrimeProgress.png)

請等待預充完成。

![填充完成](../images/medtrum/activation/PrimeComplete.png)

預充完成後，點選 **下一步**繼續。

#### 部位輪替

只有在使用 [部位輪替](#Aapsscreens-site-rotation)管理幫浦部位（設定**管理幫浦部位輪替**）時，才會顯示此步驟。選擇貼片要貼在身體的哪個部位，或略過此步驟。

#### 連線修補版

![連線修補版](../images/medtrum/activation/AttachPatch.png)

清潔皮膚並撕下貼紙。移除安全鎖，將貼片貼在身上，然後按下針頭按鈕插入導管。

點選 **下一步**以啟動貼片。

#### 啟動貼片

![啟動貼片](../images/medtrum/activation/ActivatePatch.png)

**AAPS** 會啟動幫浦並設定初始基礎率。請稍候。啟動完成後，會出現以下螢幕：

![啟動完成](../images/medtrum/activation/ActivationComplete.png)

```{admonition} Older screenshot
:class: note
除了 **尋找幫浦** 之外，以上啟動畫面截圖皆來自較早期的 **AAPS** 版本，在 **AAPS** 4 中可能會有所不同。
```

畫面會顯示貼片中剩餘的胰島素量。點選 **確定**，返回幫浦畫面。

If the patch stopped insulin delivery by itself during the activation, this screen says so in red, with the reason, for example *daily max suspended*. The patch is active. Find the cause, for example a maximum insulin setting that is too low, then tap **Reset alarms** on the pump screen, see [Reset alarms](#nano-reset-alarms).

```{tip}
每次啟動新貼片後，請[匯出您的設定](../Maintenance/ExportImportSettings.md)。這樣日後就能還原這次貼片的使用狀態，例如在新手機上還原。
```

(nano-deactivate-patch)=

### 停用修補版

若要停用目前啟動中的貼片，請開啟[Medtrum 幫浦畫面](#nano-overview)（**管理 → 幫浦**），然後點選 **更換貼片**。

![停用修補版](../images/medtrum/activation/DeactivatePatch.png)

系統會請您確認是否要停用目前的貼片。**此操作無法復原。**點選 **下一步**以停用貼片，或點選 **取消**返回幫浦畫面。

![停用進度](../images/medtrum/activation/DeactivateProgress.png)

如果 **AAPS** 無法停用貼片（例如，幫浦底座已從貼片上取下），請點選 **放棄**，清除目前貼片的使用狀態。接著即可啟動新貼片。

![停用完成](../images/medtrum/activation/DeactivateComplete.png)

停用完成後，請收回針頭並將貼片從身上取下。取下幫浦底座，並丟棄用過的貼片。點選 **確定**返回幫浦畫面，或點選 **下一步**開始啟動新貼片。

(nano-resume-interrupted-activation)=

### 恢復中斷的啟動過程

如果貼片啟動程序中斷，例如手機電池耗盡，您可以接續啟動。開啟[Medtrum 幫浦畫面](#nano-overview)（**管理 → 幫浦**），然後點選**更換貼片**。

![恢復中斷的啟動過程](../images/medtrum/activation/ActivationInProgress.png)

點選 **下一步**以接續啟動程序。點選 **放棄**以重設啟動狀態，這樣就能啟動新貼片。

![讀取啟動狀態](../images/medtrum/activation/ReadingActivationStatus.png)

```{admonition} Older screenshot
:class: note
**停用貼片**和**接續中斷的啟動程序**中的截圖來自較早期的 **AAPS** 版本，在 **AAPS** 4 中可能會有所不同。
```

驅動程式會從幫浦讀取啟動狀態。若讀取成功，嚮導會從中斷的步驟繼續。

(nano-overview)=

## 幫浦畫面

Medtrum 幫浦畫面（**管理 → 幫浦**）會顯示 Medtrum 貼片目前的狀態。畫面也有可用來更換貼片、重設警報及重新整理狀態的按鈕。畫面上方的橫幅會顯示重要狀態，例如**貼片尚未啟動**或**幫浦已暫停**。

![Medtrum 幫浦螢幕（目前有啟動中的貼片）](../images/v4/Pumps/medtrum_pump_screen_active.png)

螢幕上會顯示以下列項目。部分列項目只有在有數值時才會顯示。

- **上次連線**：AAPS 上次連線至幫浦的時間距今多久。
- **上次注射**：最近一次注射的胰島素。
- **電池**：貼片目前的電池電壓。
- **藥量**：目前的藥量。
- **序號**：幫浦底座的序號。
- **幫浦狀態**：幫浦目前的狀態。例如**啟動中**（貼片已註冊且正常運作），或**已停止**（貼片尚未註冊）。
- **基礎率**：目前正在執行的設定檔基礎率。
- **臨時基礎率**：目前正在執行的臨時基礎率（若有）。
- **注射中**：目前正在注射的胰島素。
- **啟動中的警報**：請參閱[下方說明](#medtrum-active-alarms)。
- **幫浦型號**：幫浦底座的型號。
- **韌體版本**：幫浦底座的韌體版本。
- **貼片編號**：已註冊貼片的序號。每次註冊新貼片時，編號都會增加 1。
- **註冊時間**：貼片註冊的日期和時間，以及距今多久。
- **貼片到期時間**：貼片到期的日期和時間。如果已停用[貼片到期](#medtrum-patch-expiration)功能，這裡會顯示**未啟用**。

(medtrum-active-alarms)=
### 啟用中的警報

此列會顯示目前啟動中的警報，例如藥量不足或貼片即將到期。

### 重新整理

按下此按鈕可重新整理貼片狀態。只有在貼片已啟動，且 AAPS 當下未連線至幫浦時，才能使用此功能。

### 更換貼片

按下此按鈕可啟動更換貼片的嚮導。詳情請參見 [啟用藥匣](#medtrum-activate-patch)。

(medtrum-unpair)=
### 解除配對

只有在 AAPS 已記錄幫浦底座資訊時，才會顯示此按鈕。按下後會清除已儲存的幫浦底座序號，並中斷連線。下次註冊貼片時，AAPS 會再次搜尋幫浦底座（**尋找幫浦**步驟）。更換為不同的幫浦底座時，請使用此功能。請務必在沒有啟動中貼片時才執行此操作。

(nano-reset-alarms)=

### 重置警報

只有在貼片已暫停運作時，幫浦螢幕上才會顯示**重設警報**按鈕，例如觸發每日胰島素上限警報後。點選按鈕即可重設警報並恢復胰島素注射。

![重置警報](../images/medtrum/ResetAlarms.png)

```{admonition} Older screenshot
:class: note
上方的螢幕截圖來自較早期的 **AAPS** 版本。在 **AAPS** 4 中，幫浦螢幕的外觀有所不同，但<strong x-id="1">重設警報</strong>按鈕的作用相同。
```

## 切換手機，匯出/匯入設定

更換新手機時，請依照以下步驟操作：
* [在舊手機上匯出設定](../Maintenance/ExportImportSettings.md).
* 將設定檔從舊手機傳輸到新手機，並匯入 **AAPS**。在匯入畫面勾選**同時取代幫浦設定**，否則貼片工作階段不會轉移到新手機。

匯入的設定檔必須來自目前正在使用的貼片工作階段，否則貼片將無法連線（請參閱[無導管幫浦](#ExportImportSettings-tubeless-pumps)）。

匯入設定後，驅動程式會與幫浦同步歷史紀錄。同步所需時間可能較長，視設定檔的建立時間而定。同步進度（「正在同步紀錄，剩餘……」）會顯示在主畫面上：

![同步進度](../images/medtrum/SyncProgress.png)

(medtrum-nano-troubleshooting)=

## 問題排除

### 連線問題

如果連線逾時或遇到其他連線問題：
- 在 Android 的 **AAPS** 應用程式設定中，將位置權限設為「一律允許」。
- 試著啟用**連線錯誤時掃描**（Medtrum 設定 > **進階設定**）和**藍牙監控**（**設定** > **幫浦**），請參閱[步驟 2](#medtrum-step-2)。

### 藍牙問題
若遇到藍牙連線、幫浦 / Pods 中斷，或註冊與連線等已知問題，請參閱 [藍牙疑難排解](../GettingHelp/BluetoothTroubleshooting.md)

### 啟動中斷

如果註冊程序中斷，例如手機電池沒電或手機當機，您可以接續完成註冊。在幫浦螢幕上點選**更換貼片**，並依照[接續中斷的註冊程序](#nano-resume-interrupted-activation)中的步驟操作。

### 防止修補版故障

修補版可能會出現多種錯誤。為防止頻繁的錯誤：
- 確保幫浦基座正確安裝在修補版中，且沒有可見的間隙。
- 填充修補版時，請勿對活塞施加過大的力量。不要嘗試填充超過適用於你的型號的最大容量。

## 如何尋求協助

所有Medtrum驅動的開發工作均由社群**志願者**完成；請記住這一點，並在請求協助之前，遵循以下指導原則：

-  **等級 0：** 閱讀此文件的相關部分，以確保你了解遇到困難的功能應如何工作。
-  **第一層：**如果你仍遇到無法透過此文件解決的問題，請前往**Discord**上的*#Medtrum*頻道，使用[此邀請連結](https://discord.gg/4fQUWHZ4Mw)。
-  **第 2 級：**搜尋現有問題，確認是否有人已在[問題回報](https://github.com/nightscout/AAPS/issues)中回報過您的問題。如果已有相關回報，請確認、留言或補充您的問題資訊。如果沒有，請建立一個[新問題](https://github.com/nightscout/AndroidAPS/issues)並附上[你的日誌文件](../GettingHelp/AccessingLogFiles.md)。
-  **保持耐心——我們社群中的大多數成員都是善良的志願者，解決問題通常需要使用者和開發者雙方的時間和耐心。**