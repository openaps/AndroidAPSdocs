(scenes)=
# 情景（情景预设）

**情景**是一个有名称的预设，它可以**一次执行一组动作**。例如一个*睡眠*、*运动*或*生病日*预设：只需点击一次，就能切换配置文件、设置临时目标、开启或关闭 SMB，并添加一条护理记录备注，也可以只在设定的时长内生效。

```{contents} Table of contents
:depth: 2
:local: true
```

---

## 什么是情景

有些情况会反复出现。您不必每次都手动更改多项设置，只需把它们设置一次，保存为一个情景，以后点击一次即可激活。一个情景可以包含以下任意动作：

- **配置文件切换**：切换配置文件和/或按百分比调整（例如 70%）。
- **临时目标**：设置一个临时目标（例如*活动*、*马上吃饭*或自定义值）。
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **闭环模式**：更改运行模式（例如改为更保守的模式）。
- **护理记录备注**：记录一个事件（例如*运动*、*生病*），使它显示在图表和 Nightscout 中。

情景还有一个**持续时间**（固定时长：分钟/小时/天，或*无限时长（手动结束）*）和一个**结束动作**，在情景结束时运行：可以是一条**通知**，也可以**衔接**到另一个情景（例如*生病日 → 运动*）。

---

## 管理情景

打开**管理 → 情景**，可以查看、创建、编辑、启用/禁用情景，并调整它们的顺序。

![情景管理界面](../images/v4/Scenes/scenes_list.png)

每张情景卡片显示：

- 一个**复选框**，用于启用/禁用该情景，
- 一个**图标**和**名称**，
- 一段摘要：*“N 个动作，持续时间”*；如果它衔接到另一个情景，还会显示**→ 后续情景**，
- 以及三个按钮：**▶ 激活**、**✏️ 编辑**、**🗑️ 删除**。

点击 **+** 按钮可创建新情景。

---

## 创建或编辑情景

### 从模板开始

要**创建**情景，请在情景界面上点击 **+** 按钮。第一步是**从模板开始**：为常见情况选择一个现成的情景，包括*运动*、*生病日*、*生病日 — 呕吐*、*睡眠*、*运动后夜晚*、*餐前*、*饮酒*、*驾驶*、*沐浴*、*黄体期*、*高温天气*、*医疗诊疗*，或者从*空白*情景开始。每个模板都会**预先填入推荐的动作**，您可以在后面的步骤中调整所有内容。例如，*睡眠*模板持续 8 小时并设置一个临时目标：如果您有*自定义*临时目标预设，它会选择该预设；否则请在*临时目标*步骤中选择一个预设。

![“从模板开始”：选择一个起点](../images/v4/Scenes/templates_picker.png)

选择模板后，会先说明它的用途：*何时*以及*为什么*使用它，然后您再继续：

![模板的说明](../images/v4/Scenes/template_explanation.png)

### 逐步设置各个动作

编辑器的其余部分是一个简短的**分步**向导。每一步对应一种动作类型，并带有一个*“在情景中包含……”*开关：只为您希望此情景执行的动作打开开关，其余的保持关闭。

![情景编辑器：配置文件切换步骤](../images/v4/Scenes/scene_editor.png)

用**下一步**/**返回**依次完成各步骤：*配置文件切换*、*临时目标*、*SMB*、*闭环模式*、*护理记录备注*，然后是**持续时间**、**结束动作**（通知或衔接到另一个情景），最后是情景的**名称和图标**。完成后请保存。（要**编辑**现有情景，请点击它的 **✏️** 按钮，您会直接进入这些步骤。）

每一步开头都有一段简短说明，介绍该动作的作用。各步骤如下所示，这里以*运动*模板为例：

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![临时目标步骤](../images/v4/Scenes/scene_editor_step3.png)

**SMB**：在情景激活期间启用或禁用 SMB：

![SMB 步骤](../images/v4/Scenes/scene_editor_step4.png)

**运行模式**：可选，更改闭环模式：

![运行模式步骤](../images/v4/Scenes/scene_editor_step5.png)

**护理记录**：要记录的事件类型和备注：

![护理记录步骤](../images/v4/Scenes/scene_editor_step6.png)

**持续时间**：情景保持激活的时长；0 表示直到您自己结束它：

![持续时间步骤](../images/v4/Scenes/scene_editor_step7.png)

**后续情景**：可选，在此情景结束时启动的情景：

![后续情景步骤](../images/v4/Scenes/scene_editor_followup.png)

**情景**：名称和图标。按**完成**保存：

![名称和图标步骤](../images/v4/Scenes/scene_editor_step9.png)

---

## 激活情景

可以在**情景**列表中（**▶** 按钮）激活情景，也可以在底部导航栏的**情景**入口中激活。在底部导航栏的**情景**面板中，每个情景显示的摘要与情景列表中相同。面板顶部的**铅笔**图标会打开**管理 → 情景**，用于创建或编辑情景。

![底部导航栏的情景面板](../images/v4/Scenes/scenes_sheet.png)

如果开启了[大剂量保护](#Preferences-protection)，**AAPS** 会在情景开始或结束前要求验证。更改情景则需要[设置保护](#Preferences-settings-protection)。

在执行任何操作之前，您会看到一个**确认**，其中准确列出了此情景将要做的事情，方便您检查：

![情景激活确认，列出所包含的动作](../images/v4/Scenes/scene_confirmation.png)

如果此情景衔接到另一个情景，确认的最后会显示 **→** 和后续情景的名称，显示方式与情景列表中相同。

如果您从底部导航栏的**情景**入口启动情景，确认是一个更简单的对话框，动作列表相同。按**确定**激活：

![从底部导航栏启动时的情景确认](../images/v4/Scenes/scene_confirmation_from_sheet.png)

确认后，各动作即被执行，**当前激活的情景**显示在主界面顶部，并带有一个**结束情景**按钮。如果此情景衔接到另一个情景，横幅中也会显示后续情景的名称：

![主界面上的激活情景横幅，带有结束情景按钮](../images/v4/Scenes/scene_active_banner.png)

情景的动作会一直生效，直到：

- 它的**持续时间**结束（此时运行**结束动作**：一条通知，或衔接到下一个情景），或
- 您点击**结束情景**手动结束它。如果此情景衔接到另一个情景，您有两个选择：**跳转到**后续情景（当前情景结束，后续情景立即开始），或**结束情景**（当前情景结束，后续情景不会开始）。

没有后续情景的情景只要求您确认：

![结束情景对话框](../images/v4/Scenes/scene_end_dialog.png)

结束情景会**撤销**它所做的更改（例如它启动的配置文件切换和临时目标）。**结束情景**对话框会列出将被撤销的内容，例如*取消临时目标*、*撤销配置文件更改*、*重新启用 SMB*或*取消运行模式强制覆盖*。情景创建的护理记录条目会保留：此时对话框会显示*护理记录不会被还原*。确认会询问*结束情景 "..." 并恢复更改？*，并列出将被撤销的内容，每项更改一行：例如*取消临时目标*、*撤销配置文件更改*、*重新启用 SMB*或*取消运行模式强制覆盖*。护理记录备注会保留：此时列表最后会显示*护理记录不会被还原*。无论您是从主界面上的横幅还是从情景界面结束情景，都会看到相同的确认。

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![情景激活时的情景面板](../images/v4/Scenes/scenes_sheet_active.png)

当持续时间自行结束时，更改会立即撤销，横幅变为**情景已结束**，并带有一个**关闭**按钮。关闭只会把横幅从屏幕上移除。情景本身已经结束，因此自动化规则和衔接的情景会继续运行，不会等待它。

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

## 通过自动化触发情景

情景不一定要手动启动，**自动化**可以为您运行它。当您向自动化规则添加动作时（**管理 → 自动化**），动作选择器中有一个**情景**类别：

- **运行情景**：当规则的触发器触发时激活一个情景（例如在设定的时间、当您到达某个地点时，或当血糖越过某个阈值时）。
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **开启情景** / **禁用情景**：让一个情景可用（或不可用），但不激活它。

![自动化动作选择器中的“情景”动作](../images/v4/Scenes/automation_scene_action.png)

自动化也可以**响应**情景：触发器列表中有一个**情景**触发器，因此规则可以只在某个情景激活时运行。再结合情景的**结束动作**（撤销、通知或衔接到另一个情景），情景就可以自动开始、接续和结束。

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## 主机/客户端和手表上的情景

**当前激活的情景会同步**到您所有已配对的设备：在一部手机上激活它，其他设备也会显示。

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. 具体方法请参阅[主机 ↔ 客户端控制](../RemoteFeatures/ClientMasterControl.md)。

(scenes-from-watch)=
### 在 Wear OS 手表上

在 **Wear OS 手表**上，情景以**情景卡片**的形式提供。在手表的卡片轮播中滑动到**情景**卡片（如果还没有，请先从轮播的卡片列表中添加），然后点击您要启动的情景：

![Wear OS 手表上的情景卡片](../images/v4/Scenes/scene_watch_tile.png)

该卡片有四个位置。默认情况下，每个位置会**自动**填入您已启用的下一个情景，顺序与手机上的顺序相同。如果想自己选择，请**长按该卡片**并打开它的设置：对四个位置中的每一个，您都可以保持**自动**、固定一个**指定情景**，或选择**无**让该位置保持空白。如果某个位置固定的情景后来被删除或禁用，该位置会显示**不可用**，请为它选择另一个情景。

然后手表会显示一个确认：点击 **✓** 激活，或向后滑动取消：

![在手表上确认情景](../images/v4/Scenes/scene_watch_confirm.png)

与客户端一样，**由主机生成确认并运行情景**；手表只是转发请求（如果手表与客户端配对，则经由客户端手机转发）。

当情景正在运行时，或者手机上仍显示它的**情景已结束**横幅时，卡片会显示一个**结束**按钮，按钮下方是情景的名称。点击它可以在手腕上结束当前情景，或清除残留的横幅。

如果正在运行的情景衔接到另一个情景，卡片还会显示一个**跳过**按钮，按钮下方是后续情景的名称。这与手机上的两个选择相同：

- **结束**：当前情景结束。确认中会告诉您后续情景不会开始。
- **跳过**：当前情景结束，后续情景立即开始。确认中会显示两个情景的名称。

手表的[闭环状态界面](#WearOsSmartwatch-loop-status)也会显示当前激活的情景、剩余时间以及它的后续情景。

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
