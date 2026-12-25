(food)= (food-your-food-database)=
# Food database

**음식** 데이터베이스는 저장된 음식의 개인 목록입니다. 각 항목에는 음식의 **탄수화물**(그리고 선택적으로 지방, 단백질, 에너지, 분류)이 저장됩니다. 그래서 자주 먹는 음식을 한곳에 모아 두고, 저장된 음식에서 탄수화물이 이미 입력된 상태로 볼러스를 시작할 수 있습니다.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## 음식 데이터베이스 열기

**관리** 화면(하단 내비게이션)을 열고 **음식**(*“음식 데이터베이스 항목 관리”*)을 선택하십시오. **AAPS** v4에서 음식은 **더 이상 플러그인이 아닙니다** — 활성화할 것이 없습니다. [관리 시트](#v4changes-manage)에서 여는 독립된 화면입니다.

---

## 음식 목록

음식은 스크롤할 수 있는 목록으로 표시됩니다. 각 행에는 음식의 **이름**, **1회 분량 / 단위 / 분류**, **탄수화물**이 표시됩니다:

![검색과 추가 버튼이 있는 음식 데이터베이스 목록](../images/v4/Food/food_list.png)

- **🔍 검색**(위쪽) — **이름**으로 목록을 필터링합니다(대소문자 구분 없음).
- **분류 필터** — 칩으로 목록을 한 **분류**로 좁힐 수 있습니다. 분류를 선택하면 그 분류의 **하위 분류** 칩이 나타납니다. (선택한 칩을 다시 누르면 선택이 해제됩니다.)
- **➕**(오른쪽 아래) — 새 음식을 추가합니다(아래 참조).
- 행을 누르면 그 음식을 **편집**합니다.

목록(또는 현재 필터)에 항목이 없으면 화면에 **데이터 없음**이 표시됩니다.

---

## 음식 추가와 편집

추가하려면 **➕**를 누르고, 편집하려면 기존 행을 누르십시오. 편집기가 하단 시트로 열립니다(**음식 추가** / **음식 편집**):

![음식 편집기 — 이름, 분류, 1회 분량, 탄수화물과 다른 영양소](../images/v4/Food/food_editor.png)

항목은 다음과 같습니다:

- **이름** — 필수입니다(이름이 없으면 저장할 수 없습니다).
- **분류**와 **하위 분류** — 선택 사항이며, 음식을 묶거나 필터링하는 데 사용합니다.
- **1회 분량**과 **단위** — 보통 먹는 양입니다. **단위**의 기본값은 **g**입니다.
- **탄수화물 (g)** — 음식의 탄수화물 양입니다.
- **지방 (g)**, **단백질 (g)**, **에너지 (kJ)** — 선택 사항인 영양 값입니다.

저장하려면 **저장**을, 버리려면 **취소**를 누르십시오. 기존 음식을 편집할 때는 편집기에 **삭제** 버튼도 있습니다.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## 볼러스에 음식 사용하기

각 음식 행에는 **계산기** 버튼이 있습니다. 이 버튼을 누르면 그 음식의 **탄수화물**이 이미 입력되고 음식의 **이름**이 처치 노트로 추가된 상태로 **볼러스 마법사**가 열립니다 — 그래서 탄수화물을 다시 입력하지 않고 확인하고 주입할 수 있습니다.

```{admonition} The carbs value is used as-is
:class: note
음식에 저장된 **탄수화물** 숫자는 그대로 마법사에 전달됩니다 — **AAPS**는 이 숫자에 1회 분량이나 실제로 먹은 양을 곱하지 않습니다. 양이 다르면 확인하기 전에 마법사에서 탄수화물을 조정하십시오. (볼러스 마법사나 탄수화물 대화 상자 *안에는* 음식 선택 기능이 없습니다. 여기 음식 행에서 시작합니다.)
```

---

## 음식은 어디에서 오는가 (Nightscout 동기화)

{bdg-info}`AAPS 4.0.2+`

The food list is shared through **Nightscout**, in **both directions**:

- **From Nightscout:** a food that is added or changed in Nightscout comes to **AAPS** by itself. You do not need a **Full sync**.
- **To Nightscout:** the main phone uploads the foods that you add, change or delete in **AAPS**. It is the only phone that writes food to Nightscout.
- **On a paired AAPSClient:** a client with the role **Caregiver** or higher changes food through the main phone. If the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only and the screen shows the reason. You can still search the list and use the calculator button.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
A food that you delete in Nightscout can stay on the main phone. Delete it in **AAPS**, then it is also removed from Nightscout.
```

This needs Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
The food list comes from Nightscout only with a **Full sync**. Foods that you add or change in **AAPS** stay on that phone. To share one list between your phones, edit it in the Nightscout food editor.
```

---

## 워치에서는 사용할 수 없음

음식 데이터베이스는 **휴대폰** 기능입니다 — **Wear OS 워치**에는 음식 브라우저, 타일 또는 메뉴가 없습니다.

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
