(scenes)=
# 情境（情境預設組合）

**情境**是具名的預設組合，可**一次套用一組操作**。例如「*睡眠*」、「*運動*」或「*生病日*」預設組合，可透過點選一次來切換設定檔、設定臨時目標、切換 SMB，並新增照護入口備註；您也可以選擇設定套用時間。

```{contents} Table of contents
:depth: 2
:local: true
```

---

## 什麼是情境

每次遇到重複發生的情況時，不必手動變更好幾項設定；只要先將它們設定成一個場景，之後輕點一下即可啟動。場景可以包含以下任意動作：

- **切換設定檔** — 切換設定檔及／或依百分比調整設定檔（例如 70 %）。
- **臨時目標** — 設定臨時目標（例如 *活動*、*即將用餐*，或自訂數值）。
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **循環模式** — 變更目前的運作模式（例如切換為較保守的模式）。
- **照護入口備註** — 記錄事件（例如 *運動*、*生病*），讓事件顯示在圖表和 Nightscout 中。

場景也有**持續時間** — 可設定固定時間（分鐘／小時／天），或選擇*無限期（手動結束）*；此外還有**結束動作**，會在場景結束時執行：可以是**通知**，也可以**串接**到另一個場景（例如 *生病日 → 運動*）。

---

## 管理場景

開啟**管理 → 場景**，即可查看、建立、編輯、啟用／停用及重新排序場景。

![場景管理畫面](../images/v4/Scenes/scenes_list.png)

每張場景卡片會顯示：

- 用來啟用／停用場景的**核取方塊**，
- **圖示**和**名稱**，
- 摘要 — *「N 個動作，持續時間」*，以及串接到其他場景時顯示的**→ 串接場景**，
- 還有 3 個按鈕：**▶ 啟動**、**✏️ 編輯**、**🗑️ 刪除**。

輕點**+**按鈕即可建立新場景。

---

## 建立或編輯場景

### 從範本開始

若要**建立**場景，請輕點「場景」畫面上的**+**按鈕。第一個步驟是**從範本開始**：選擇適用於常見情況的現成場景 — *運動*、*生病日*、*生病日 — 嘔吐*、*睡眠*、*運動後夜間*、*餐前*、*飲酒*、*開車*、*洗澡*、*黃體期*、*炎熱天氣*、*醫療處置*，或從*空白*場景開始。每個範本都會**預先填入建議的動作**，您可以在接下來的步驟中調整所有設定。例如，*睡眠*範本會持續 8 小時並設定臨時目標：如果您有*自訂*臨時目標預設值，系統會選取該預設值；否則，您可以在*臨時目標*步驟中選擇預設值。

![「從範本開始」— 選擇起始範本](../images/v4/Scenes/templates_picker.png)

選擇範本後，繼續操作前會先說明範本的用途 — *何時*以及*為什麼*使用：

![範本說明](../images/v4/Scenes/template_explanation.png)

### 逐步設定動作

編輯器的其餘部分是一個簡短的**逐步**設定嚮導。每個步驟都會設定一種動作，並提供「*在場景中加入……*」開關 — 只開啟您希望此場景執行的動作，其餘則保持關閉。

![場景編輯器 — 切換設定檔步驟](../images/v4/Scenes/scene_editor.png)

使用**下一步**／**上一步**依序完成設定：*切換設定檔*、*臨時目標*、*SMB*、*循環模式*、*照護入口備註*，接著設定**持續時間**、**結束動作**（發送通知或串接到另一個場景），最後設定場景的**名稱和圖示**。完成後請儲存。（若要**編輯**現有場景，請輕點該場景的**✏️**按鈕 — 系統會直接帶您進入這些設定步驟。）

每個步驟一開始都會簡短說明該動作的用途。以下以*運動*範本為例，說明各個步驟：

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![臨時目標步驟](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — 設定場景啟動期間是否啟用 SMB：

![SMB 步驟](../images/v4/Scenes/scene_editor_step4.png)

**運作模式** — 可選擇變更循環模式：

![運作模式步驟](../images/v4/Scenes/scene_editor_step5.png)

**照護入口** — 要記錄的事件類型和備註：

![照護入口步驟](../images/v4/Scenes/scene_editor_step6.png)

**持續時間** — 場景保持啟動的時間；0 代表持續啟動，直到您手動結束：

![持續時間步驟](../images/v4/Scenes/scene_editor_step7.png)

**後續場景** — 可選擇在目前場景結束時啟動的場景：

![後續場景步驟](../images/v4/Scenes/scene_editor_followup.png)

**場景** — 設定名稱和圖示。按下**完成**即可儲存：

![名稱和圖示步驟](../images/v4/Scenes/scene_editor_step9.png)

---

## 啟動場景

從 **場景**清單（**▶** 按鈕）或底部導覽列中的 **場景**項目啟動場景。在底部導覽列的 **場景**面板中，每個場景都會顯示與場景清單相同的摘要。面板頂端的 **鉛筆**圖示會開啟 **管理 → 場景**，讓您建立或編輯場景。

![底部導覽列中的場景面板](../images/v4/Scenes/scenes_sheet.png)

如果已啟用[注射保護](#Preferences-protection)，**AAPS** 會在場景開始或結束前要求輸入驗證資訊。變更場景則需要通過[設定保護](#Preferences-settings-protection)。

套用任何內容之前，系統會先顯示**確認畫面**，清楚列出場景將執行的所有動作，方便您檢查：

![場景啟動確認畫面，列出包含的動作](../images/v4/Scenes/scene_confirmation.png)

如果場景會接續另一個場景，確認畫面最後會顯示 **→** 和接續場景的名稱，呈現方式與場景清單相同。

從底部導覽列中的 **場景**項目啟動場景時，系統會以較簡單的對話方塊顯示相同的動作清單。按下 **確定**即可啟動：

![從底部導覽列啟動場景時顯示的確認畫面](../images/v4/Scenes/scene_confirmation_from_sheet.png)

確認後，系統會套用這些動作，並在總覽頂端顯示**使用中的場景**及 **結束場景**按鈕。如果場景會接續另一個場景，橫幅也會顯示接續場景的名稱：

![總覽中的使用中場景橫幅，以及「結束場景」按鈕](../images/v4/Scenes/scene_active_banner.png)

場景中的動作會持續生效，直到：

- 場景的**持續時間**結束（系統會執行**結束動作**，例如顯示通知或接續下一個場景）；或
- 您點選 **結束場景**，手動結束場景。如果場景會接續另一個場景，您可以選擇 **跳至**接續場景（結束目前場景並立即啟動接續場景），或選擇 **結束場景**（結束目前場景，但不啟動接續場景）。

沒有接續場景的場景只會要求您確認：

![「結束場景」對話方塊](../images/v4/Scenes/scene_end_dialog.png)

結束場景時，系統會**還原**場景所做的變更（例如切換設定檔和啟動臨時目標）。**結束場景**對話方塊會列出即將復原的項目，例如 *取消臨時目標*、*還原設定檔變更*、*重新啟用 SMB*或*取消執行中的模式覆寫*。場景建立的照護入口項目會保留：對話方塊接著會顯示 *照護入口項目不會復原*。確認視窗會詢問*結束場景「...」並還原變更？*，並逐行列出將還原的項目，例如 *取消臨時目標*、*還原設定檔變更*、*重新啟用微量注射*或*取消執行中的模式覆寫*。照護入口的備註會保留：清單最後會顯示*照護入口項目不會還原*。無論您是從主畫面橫幅還是從場景畫面結束場景，都會看到相同的確認視窗。

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![場景啟動期間的場景面板](../images/v4/Scenes/scenes_sheet_active.png)

場景持續時間自然結束時，系統會立即還原變更，並將橫幅更新為 **場景已結束**，同時顯示 **關閉**按鈕。關閉按鈕只會清除畫面上的橫幅；場景本身已經結束，因此自動化規則和接續場景會繼續執行，不必等您關閉橫幅。

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## 從自動化觸發場景

場景不一定要手動啟動，您也可以讓 **自動化**替您執行。在自動化規則中新增動作（**管理 → 自動化**）時，動作選擇器中會有 **場景**類別：

- **執行場景** — 在規則觸發條件成立時啟動場景（例如到了指定時間、抵達某個地點，或血糖超過某個門檻）。
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **啟用場景** / **停用場景** — 開放（或停用）場景，但不啟動場景。

![自動化動作選擇器中的「場景」動作](../images/v4/Scenes/automation_scene_action.png)

自動化也可以**回應**場景：觸發條件清單中包含**場景**觸發條件，因此規則可以只在特定場景啟動期間執行。搭配場景的**結束動作**（還原、通知或接續另一個場景），即可讓場景自動啟動、接續執行並結束。

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## 搭配 Master／Client 和手錶使用場景

所有已配對裝置上的**使用中場景會保持同步** — 在一支手機上啟動場景，其他裝置也會顯示該場景。

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. 運作方式請參閱 [主控端 ↔ 用戶端控制](../RemoteFeatures/ClientMasterControl.md)。

(scenes-from-watch)=
### 使用 Wear OS 手錶

您可以在 **Wear OS 手錶**上使用場景，並透過**場景資訊方塊**操作。在手錶的資訊方塊輪播中滑動至 **場景**資訊方塊，然後點選要啟動的場景（如果輪播中還沒有場景資訊方塊，請先從資訊方塊清單新增）：

![Wear OS 手錶上的場景資訊方塊](../images/v4/Scenes/scene_watch_tile.png)

資訊方塊有四個位置。根據預設，每個位置都會依照場景在手機上的排列順序，**自動**填入下一個已啟用的場景。若要自行選擇，請**長按資訊方塊**並開啟設定：您可以為四個位置分別保留**自動**選項、固定**特定場景**，或選擇**無**以留空。如果固定在某個場景的位置所選的場景已遭刪除或停用，該位置會顯示**無法使用** — 請為該位置選擇其他場景。

接著，手錶會顯示確認畫面 — 點選 **✓**即可啟動，或向後滑動以取消：

![在手錶上確認場景](../images/v4/Scenes/scene_watch_confirm.png)

和用戶端的情況一樣，**主控端會建立確認畫面並執行場景**；手錶只會轉送要求（如果手錶與用戶端配對，則透過用戶端手機轉送）。

場景執行期間，或手機上仍顯示**場景已結束**橫幅時，資訊方塊會顯示**結束**按鈕，按鈕下方則會顯示場景名稱。點選按鈕即可從手腕上結束使用中的場景，或清除尚未關閉的橫幅。

如果目前執行的場景接續另一個場景，磁磚上也會顯示 **略過** 按鈕，下方會列出後續場景的名稱。這和手機上的兩個選項相同：

- **結束** — 結束目前執行的場景。確認訊息會告知您後續場景不會啟動。
- **略過** — 結束目前執行的場景，並立即啟動後續場景。確認訊息會列出這兩個場景的名稱。

手錶的 [循環狀態螢幕](#WearOsSmartwatch-loop-status)也會顯示目前執行的場景、剩餘時間，以及後續場景。

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
