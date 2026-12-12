(Open-APS-features-DynamicISF)=
# 動態 ISF (DynISF)

到目前為止，使用 **AMA** 和 **SMB**，**ISF** 在 **設定檔** 中定義，並且在一天中的每個定義時間段內是靜態的。但實際上，個人的 **ISF** 並非固定不變，而是會隨血糖值而改變：血糖值偏高時，使用者需要比血糖值較低時更多的胰島素，才能讓血糖下降 50 mg/dL / 3 mmol/L。 [Autosens](#Open-APS-features-autosens) 是第一個嘗試解決此問題的演算法，通過在用餐時間以外調整 **ISF**。

**Dynamic ISF**（也稱為 **DynISF**）具有相同的目的，但更為先進，因為它可以在任何時間使用。建議僅供具有良好控管和監控 **AAPS** 的進階使用者使用。在嘗試之前，請閱讀以下 [啟動 Dynamic ISF 時需考慮的事項](#dyn-isf-things-to-consider-when-activating-dynamicisf)。

```{admonition} CAUTION - Automations or Profile Percentage change
:class: warning

**Automations** should always be used with care. This is particularly so with **Dynamic ISF**.

When using **Dynamic ISF**, disable any temporary **Profile** change as an **Automation** rule, because it would cause **Dynamic ISF** to be overly aggressive in correction bolusing and result in hypoglycemia. This is the exact purpose of **Dynamic ISF** and so there is no need for **AAPS** to be told to provide additional insulin by way of Automation in the event of high **BGs**.

```

使用 **Dynamic ISF** 時，**AAPS'** 資料庫需要至少 7 天的使用者 **AAPS** 資料。

## Dynamic ISF 有什麼作用？

**Dynamic ISF** 根據使用者的以下因素動態調整胰島素敏感度因子（**ISF**）：

- 每日胰島素總量（**TDD**）；以及
- 目前和預測的血糖值。

使用 **Dynamic ISF** 時，不再使用 **設定檔**中輸入的 **ISF** 數值；只有在 **AAPS** 資料庫中的 TDD 資料不足時，才會將這些數值作為備用值（*例如*重新安裝 App 後）。

**SMB/AMA** - 使用者的 **設定檔** 示例，其中的靜態 **ISF** 由使用者設置，並由 **SMB** 和 **AMA** 使用。

![靜態 ISF](../images/DynamicISF/profile_viewer_isf.png)

**Dynamic ISF** - 使用者的 **ISF** 的示例，會根據 **Dynamic ISF** 的規定而變化。

![實作使用上述方程計算當前<strong x-id="1">ISF</strong>，並在 oref1 預測中用於<strong x-id="1">體內胰島素</strong>、<strong x-id="1">ZT</strong> 和 <strong x-id="1">UAM</strong>。](../images/DynamicISF/DynISF2.png)

紅色圈起的部分顯示： `設定檔 ISF` -> `根據 DynISF 計算的 ISF`。 <br/> 點選此區塊會顯示包含其他資訊的對話方塊，例如計算機使用的 **ISF** 和碳水化合物吸收情形（請參閱下方的 [ISF 的其他用途](#dynisf-other-usages-of-isf)）。

**DynISF** 數值也可以顯示在圖表中：點選主畫面圖表下方的 **新增圖表**，然後選取 **VSENS**（可變敏感度）。它會以白線顯示（如上方圖片底部所示）。

## Dynamic ISF 如何計算？

**Dynamic ISF** 使用 Chris Wilson 的模型來確定**ISF**，而不是使用者在**設定檔** 中設定的靜態**ISF** 值。詳細解釋可以在此找到： [Chris Wilson 談論 Loop 和 Learn 的胰島素敏感度（修正因子），2022 年 2 月 6 日](https://www.youtube.com/watch?v=oL49FhOts3c)。

實施的**Dynamic ISF**方程式為： `ISF = 1800 / ((TDD * DynISF 調整因子) * Ln (( 當前血糖 / 胰島素除數) + 1 ))`

此方程中使用的變數詳細說明如下。<br/> 注意 : `Ln` 代表自然對數，一種數學函數。

該實施使用上述方程計算當前**ISF**，並在 oref1 [對於**IOB**、**ZT**（無基礎胰島素輸送）以及**UAM**](#aaps-screens-prediction-lines)的預測中使用。它也用於**COB**，以及在注射嚮導中（請參見[ISF的其他用途](#dynisf-other-usages-of-isf)）。

### TDD（每日總胰島素劑量）
TDD 將使用以下數值的組合：
1.  7天平均**TDD**；
2.  前一天的**TDD**; 和
3.  最近八（8）小時的胰島素使用的加權平均值，推算為 24 小時。

上面方程中使用的**TDD**是上述每個值的三分之一加權值。

### 動態胰島素敏感因子調整係數

這項設定位於使用者的 **設定** 中，可用來調整 **Dynamic ISF** 的積極程度。請參見下文的[偏好設定](#dyn-isf-preferences)部分。

### 胰島素除數
胰島素除數取決於所使用胰島素的峰值，且與峰值時間成反比。對於 Lyumjev，該值為 75；對於 Fiasp 為 65；對於普通速效胰島素則為 55。

### 根據預測的血糖進行劑量決策的ISF

動態敏感度是根據**當前血糖** 值計算的，並顯示為你當前在**AAPS**中的**ISF**。但是在進行劑量計算時，oref1 演算法計算並使用 **未來 ISF**。

這樣做是為了防止在 **血糖** 較低或預測會下降時，劑量過多的胰島素。

**未來 ISF** 使用與上面描述的相同公式，不同的是，它可能使用 **最低預測血糖** 來替代 **目前血糖**。**最低預測血糖** 是 [在 oref1 中計算](#aaps-screens-how-predictions-become-a-dosing-decision)的數值，代表整段預測期間中血糖可能降到的最低值。

* 如果目前的 **血糖**高於目標值<br/> **且** **血糖**數值持平，變化在 +/- 3 mg/dL 以內：<br/>公式會使用以下血糖數值：`最低預測血糖與目前血糖的平均值`。
* 如果預計的 **血糖**高於目標值，且血糖值正在上升，<br/> **或**預計的 **血糖**高於目前的 **血糖**：<br/>公式會使用以下血糖數值：`目前血糖`。
* 否則：<br/>血糖在公式中的使用如下：`最低預測血糖`。

想要更簡單的解釋，請參見下面的截圖，該截圖說明了上述情況。橙色點使用 **預測血糖**，紫色點使用 **平均值（預測血糖，目前血糖）**，藍色點使用 **目前血糖**。

![DynISF_BGValue.png](../images/DynamicISF/DynISF_BGValue.png)

(dynisf-other-usages-of-isf)=
## ISF 的其他用途

### ISF 和 COB 吸收

如 [COB 計算](../DailyLifeWithAaps/CobCalculation.md) 頁面所述，通常，COB 的吸收使用以下公式計算：   
`absorbed_carbs = deviation * ic / isf`  
在使用 **動態 ISF** 時，這裡使用的 **ISF** 是過去 24 小時動態 ISF 的平均值。

### 在劑量嚮導中的 ISF

當使用 [劑量嚮導](#aaps-screens-bolus-wizard) 時，如果 **血糖** 高於目標，則會使用 **ISF** 來添加校正。

當使用 **動態 ISF** 時，這裡使用的 **ISF** 是過去 24 小時動態 ISF 的平均值。

(dyn-isf-preferences)=
## 設定

請前往 [設定 > OpenAPS SMB](#Preferences-openaps-smb-settings)，勾選 **使用動態敏感度**以啟用此功能。選擇後會提供新的設定。

![動態 ISF 設定](../images/preferences/settings_dynamic_isf.png)

(dyn-isf-adjustment-factor)=
### DynamicISF 調整係數
**動態 ISF** 基於一條應適用於每個人的單一規則運作，這意味著具有相同 **TDD** 的人將具有相同的敏感性。由於每個用戶都有其個人敏感性，因此 **調整因子** 允許用戶定義他們對胰島素的敏感性是比“標準”人更高還是更低。

**調整因子** 是一個介於 1% 和 300% 之間的值。這作為**TDD**值的乘數。

* 將該值提高到 100% 以上使 **動態 ISF** 更積極：**ISF** 值變得 *更小* (_即_ 需要更多的胰島素來略微降低 **血糖** 水平)
* 將該值降低到 100% 以下使 **動態 ISF** 較不積極：**ISF** 值變得更大 (_即_ 需要更少的胰島素來略微降低 **血糖** 水平)。

當啟用 [**百分比設定檔切換**](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) 時，**調整因子** 也會改變。較低的 **設定檔百分比** 將降低 **調整因子**，反之亦然，較高的 **設定檔百分比** 則會提高 **調整因子**。

例如，如果你的**調整係數**為 80%，並執行了切換至 80% 的**設定檔切換**，最後的**調整係數**會是 `0.8*0.8=0.64`。

這意味著，當使用 **動態 ISF** 時，你可以使用 **設定檔百分比** 來手動暫時微調你的敏感性。這對於體能活動（較低百分比）、感冒（較高百分比）等情況將會很有用。

### LGS 臨界值

**血糖**低於此數值時，胰島素會暫停輸注（低血糖暫停）。預設值使用標準目標模型。使用者可將此數值設在 60 mg/dL（3.3 mmol/L）到 100 mg/dL（5.5 mmol/L）之間。低於 65/3.6 的值會使用預設模型。

### DynamicISF 調整敏感度

With DynamicISF, **ISF** is always calculated dynamically from **TDD** and current BG, whether this setting is on or off.

This setting (*"Adjust sensitivity calculations when using DynamicISF"*) replaces Autosens for basal and target only. It uses the ratio of the last 24h **TDD** to the 7-day average **TDD** to increase or decrease the basal rate, the same way Autosens does. If the options to adjust target with sensitivity are enabled, this ratio also adjusts the target.

The ratio is not applied to **ISF**, because the DynamicISF formula already uses **TDD**. Applying it again would count the same change in sensitivity twice.

When this setting is off, neither basal nor target is adjusted for sensitivity. Autosens stays disabled while DynamicISF is active.

If no insulin was given in the last 24 hours (for example, the pump was off or on a zero temp basal for a whole day), the 24h **TDD** is 0. In that case no adjustment is made and the loop keeps running.

```{admonition} High-carb days
:class: note
A day with more carbs than usual raises the 24h **TDD**. The ratio then reads this as resistance and raises basal, even if your sensitivity hasn't actually changed.
```

(dyn-isf-things-to-consider-when-activating-dynamicisf)=
## 啟用動態 ISF 時需考慮的事項

* **動態 ISF** 只建議給**AAPS** 控制及監控有良好掌握的進階使用者。用戶在轉向 **動態 ISF** 之前，理想情況下應已經達到對 **SMB** 的良好控制。
* 如上所提，請關閉所有會啟動與 **血糖** 相關的 [**自動化**](../DailyLifeWithAaps/Automations.md)，因為這將過於積極，可能會過度輸送胰島素！這已經是 **動態 ISF** 演算法的一部分。
* [設定檔百分比](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) 將考慮在動態 ISF 計算中（請參見上面的 [動態 ISF 調整因子](#dyn-isf-adjustment-factor)）。長期使用 100% 以外的 **設定檔百分比** 不是一個好的做法。如果你發現你的 **設定檔** 已經改變，請建立一個新的 **設定檔**，以反映修訂後的數值來重新建立具有特定百分比的 **設定檔**。
* **動態 ISF** 可能不適用於每個人。具體而言，如果以下情況適用於你，你可能會看到意外的結果：
  * 生活方式變化（飲食或身體活動模式不一致）
  * 每日的 TDD 或敏感性不一致。
* 沒有準確的指導來設定 **調整因子** 的初始值。然而，作為起點：假設你的 **設定檔** 數值正確，當你處於範圍內且 **血糖** 水平穩定時，**動態 ISF** 值應該與你之前在 **設定檔** 中的值大致相同。<br/>如果你發現 **動態 ISF** 太積極，請降低 **調整因子**，反之亦然。
* 儘管 **動態 ISF** 完全不使用 **設定檔 ISF**，如果你注意到你的敏感性與你之前存儲的 **設定檔** 上的數值相差很大，你應該考慮將其保持最新。如果您的 **AAPS** 資料遺失（_例如_更換新手機或使用新版 **AAPS**……），這項功能可能會很有用；接下來 7 天會以您的 **設定檔 ISF** 作為備用值。