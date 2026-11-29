(food)=
# 食物（您的食物数据库）

**食物**数据库是您个人保存的食物列表。每个条目保存一种食物的**碳水化合物**（以及可选的脂肪、蛋白质、能量和类别），这样您可以把经常吃的食物放在一个地方，并从已保存的食物开始输注大剂量，碳水化合物已经填好。

```{contents} Table of contents
:depth: 2
:local: true
```

---

## 打开食物数据库

打开**管理**界面（底部导航栏），然后选择**食物**（*“管理食物数据库条目”*）。在 **AAPS** v4 中，食物**不再是插件**，不需要启用任何东西；它是一个独立的界面，从[管理面板](#v4changes-manage)进入。

---

## 食物列表

您的食物显示为一个可滚动的列表。每一行显示食物的**名称**、**份量 / 单位 / 类别**，以及**碳水化合物**：

![食物数据库列表，带搜索和添加按钮](../images/v4/Food/food_list.png)

- **🔍 搜索**（顶部）：按**名称**筛选列表（不区分大小写）。
- **类别筛选**：用标签可以把列表缩小到一个**类别**；选中一个类别后，会出现它的**子类别**标签。（再次点击已选中的标签可以取消选择。）
- **➕**（右下角）：添加新的食物（见下文）。
- 点击一行可以**编辑**该食物。

如果列表（或当前筛选结果）中没有条目，界面会显示**没有数据**。

---

## 添加和编辑食物

点击 **➕** 添加，或点击已有的一行进行编辑。编辑器以底部面板的形式打开（**添加食物** / **编辑食物**）：

![食物编辑器：名称、类别、份量、碳水化合物和宏量营养素](../images/v4/Food/food_editor.png)

字段有：

- **名称**：必填（没有名称无法保存）。
- **类别**和**子类别**：可选，用于给食物分组和筛选。
- **份量**和**单位**：通常的一份大小；**单位**默认为 **g**。
- **碳水 (g)**：这种食物的碳水化合物量。
- **脂肪（g）**、**蛋白质 (g)**、**能量（kJ）**：可选的营养值。

点击**保存**进行保存，或点击**取消**放弃。编辑已有的食物时，编辑器中还有一个**删除**按钮。

```{admonition} Deleting is undoable
:class: note
删除食物后会显示 **“食物已删除”** 消息和 **撤销** 操作，所以误删很容易恢复。
```

---

## 用食物输注大剂量

每个食物行都有一个**计算器**按钮。点击它会打开**大剂量向导**，该食物的**碳水化合物**已经填好，食物的**名称**被添加为治疗备注，所以您只需确认并输注，不必重新输入碳水化合物。

```{admonition} The carbs value is used as-is
:class: note
食物中保存的 **碳水化合物** 数值会直接传给向导，**AAPS** 不会把它乘以份量或您吃的量。如果您吃的量不同，请在确认之前在向导中调整碳水化合物。（大剂量向导或碳水化合物对话框*内部*没有食物选择器；您需要从这里的食物行开始。）
```

---

## 食物从哪里来（Nightscout 同步）

食物数据库通过 **Nightscout** 共享，但**只有一个方向**：

- **下载：****AAPS** 从您的 Nightscout 网站的**食物数据库****读取**食物，并使本地列表与它保持同步。这是 NSClient 同步的一部分，所以已配对的**客户端/关注者**最终也会有相同的食物。
- **上传：****AAPS** **不会**把食物推送**到** Nightscout，NSClient 不支持上传食物条目。因此，您**在 AAPS 中**创建或编辑的食物会留**在该设备上**，不会传到 Nightscout 或您的其他设备。

```{admonition} Maintain your shared list in Nightscout
:class: important
因为食物 **只能下载**，所以要在您的手机、关注者/[客户端](../RemoteFeatures/ClientMasterControl.md)和其他设备之间共享同一个食物列表，方法是在 **Nightscout** 中维护它（使用它内置的食物编辑器）。 **AAPS** 会把这些条目下载下来。只在 **AAPS** 中添加的食物只存在于该设备上，并且会一直保留：下载时按 Nightscout ID 匹配 Nightscout 条目，所以它会添加和更新这些条目，但绝不会覆盖或删除您在本地创建的食物（只有当一种食物的 Nightscout 副本在 Nightscout 中被删除时，该食物才会被删除）。

请注意，食物数据库也**不**属于主机 ↔ 客户端签名控制通道，它只作为 Nightscout 数据传输。
```

---

## 不在手表上

食物数据库是**手机**功能，**Wear OS 手表**上没有食物浏览器、卡片或菜单。

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts code-verified: download via LoadFoodsWorker.getFoods(); upload disabled
     (DataSyncSelectorV3 processChangedFoods() commented out — "NSCv3 doesn't support food update").
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
