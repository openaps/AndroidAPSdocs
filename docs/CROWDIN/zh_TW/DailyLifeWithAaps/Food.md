(food)=

(food-your-food-database)=
# 食物資料庫

**食物**資料庫是你個人儲存的食物清單。每筆項目都會記錄食物的**碳水化合物**含量（也可選擇記錄脂肪、蛋白質、熱量及分類），讓你能將常吃的食物集中管理，並直接使用已儲存食物中的碳水化合物含量開始注射。

```{contents} Table of contents
:depth: 2
:local: true
```

---

## 開啟食物資料庫

開啟**管理**畫面（底部導覽列），然後選取**食物**（*「管理食物資料庫項目」*）。在 **AAPS** v4 中，食物功能**已不再是外掛**，因此不需要啟用；這是獨立的畫面，可從[管理面板](#v4changes-manage)開啟。

---

## 食物清單

你的食物會以可捲動的清單顯示。每列會顯示食物的**名稱**、**份量／單位／分類**及**碳水化合物**含量：

![食物資料庫清單，包含搜尋功能和新增按鈕](../images/v4/Food/food_list.png)

- **🔍 搜尋**（上方）— 依**名稱**篩選清單（不區分大小寫）。
- **分類篩選器**— 點選分類標籤即可縮小清單範圍；選取分類後，會顯示該分類的**子分類**標籤。（再次點選已選取的標籤即可清除篩選。）
- **➕**（右下角）— 新增食物（請參閱下方說明）。
- 點選某一列即可**編輯**該食物。

如果清單（或目前的篩選結果）沒有項目，畫面會顯示**沒有資料**。

---

## 新增及編輯食物

點選**➕**即可新增食物，或點選現有項目進行編輯。編輯器會以底部面板開啟（**新增食物**／**編輯食物**）：

![食物編輯器 — 名稱、分類、份量、碳水化合物及營養素](../images/v4/Food/food_editor.png)

欄位如下：

- **名稱**— 必填（未填寫就無法儲存）。
- **分類**和**子分類**— 選填，用來將食物分組或篩選。
- **份量**和**單位**— 一般食用份量；**單位**預設為 **g**。
- **碳水化合物（g）**— 食物所含的碳水化合物量。
- **脂肪（g）**、**蛋白質（g）**、**熱量（kJ）**— 選填的營養資訊。

點選**儲存**以儲存資料，或點選**取消**以放棄變更。編輯現有食物時，編輯器也會顯示**刪除**按鈕。

{bdg-info}`AAPS 4.0.2+` **AAPS** 在刪除食物之前會請你確認。刪除後無法復原。 （**AAPS** 4.0.1 及更早版本會立即刪除食物，並顯示 **復原** 選項。）

---

## 使用食物進行注射

每筆食物項目旁都有**計算機**按鈕。點選後會開啟**注射嚮導**，並預先填入該食物的**碳水化合物**含量，也會將食物**名稱**加入治療備註，讓你確認後即可執行注射，不必重新輸入碳水化合物含量。

```{admonition} The carbs value is used as-is
:class: note
食物中儲存的<strong>碳水化合物</strong>數值會直接傳入嚮導 — <strong>AAPS</strong> 不會依照份量或實際食用量換算。如果實際食用量不同，請在確認前於嚮導中調整碳水化合物含量。（注射嚮導或碳水化合物對話方塊中沒有食物選擇器；你必須從這裡的食物項目開始操作。）
```

---

## 食物的來源（Nightscout 同步）

{bdg-info}`AAPS 4.0.2+`

食物清單透過 **Nightscout** **雙向**共用：

- **從 Nightscout：** 在 Nightscout 新增或變更的食物會自動傳到 **AAPS**。你不需要進行**完整同步**。
- **到 Nightscout：** 主手機會上傳你在 **AAPS** 中新增、變更或刪除的食物。只有這支手機會將食物寫入 Nightscout。
- **在已配對的 AAPSClient 上：** 角色為**照護者**或更高權限的用戶端，會透過主手機變更食物。若用戶端未配對、無法連線至主手機，或角色權限較低，其食物清單便是唯讀，畫面會顯示原因。你仍然可以搜尋清單並使用計算機按鈕。

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
你在 Nightscout 中刪除的食物，可能仍會留在主手機上。請在 **AAPS** 中刪除它，這樣它也會從 Nightscout 移除。
```

這需要 Nightscout **15.0.9** 或更新版本，請參閱[食物透過 Nightscout 共用](#v4changes-food-sync)。

```{admonition} AAPS 4.0.1 and older
:class: note
食物清單只有在進行**完整同步**時才會從 Nightscout 載入。你在 **AAPS** 中新增或變更的食物只會留在該手機上。若要在你的多支手機之間共用同一份清單，請在 Nightscout 食物編輯器中編輯。
```

---

## 手錶上無法使用

食物資料庫是**手機**上的功能；**Wear OS 手錶**上沒有食物瀏覽器、圖塊或選單。

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts checked in the code of AAPS 4.0.2: LoadFoodsRunner (download), DataSyncSelectorV3 (upload),
     FoodManagementViewModel (when a client can change food, delete with confirmation).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
