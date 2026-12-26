(widgets)=
# 主屏幕小部件

**AAPS** 提供可以添加到手机主屏幕上的小部件。小部件无需打开应用即可显示您的当前数据。点击小部件即可打开 **AAPS**。

```{contents} Table of contents
:depth: 2
:local: true
```

---

## 可用的小部件

共有五个小部件可用。它们列在 Android 小部件选择器中的 **AAPS** 下：

![Android 小部件选择器中的 AAPS 小部件](../images/widgets/widget_picker_aaps.png)

| 小部件                       | 默认大小  | 显示内容                                                                                                                                                                                                                                                            |
| ------------------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AAPS 小部件**              | 5 × 2 | The [status block](#aaps-screens-profile--target) of the main screen: the profile pill, the BG circle with the running mode drawn around it, IOB and COB as big numbers, and the chips under them. Icons, colours and words are the same as on the main screen. |
| **AAPS 血糖圆环**             | 2 × 2 | The BG circle of the main screen: a ring in the BG colour, the trend, the delta, the BG value and the time since the last reading, with the running mode drawn around the circle.                                                                               |
| **AAPS 小**                | 2 × 2 | 配置文件名称、带趋势箭头的血糖、距上次读数的时间、增量、IOB 和 COB。                                                                                                                                                                                                                          |
| **AAPS 血糖 + IOB+COB（紧凑）** | 4 × 1 | 一行显示血糖和趋势箭头、IOB 和 COB。                                                                                                                                                                                                                                          |
| **AAPS 血糖图表**             | 3 × 1 | 血糖值，以及最近读数的小图表。                                                                                                                                                                                                                                                 |

主屏幕上的 **AAPS 小部件**、**血糖圆环** 和 **小** 小部件：

![主屏幕上的 AAPS 小部件、血糖圆环和“小”小部件](../images/widgets/home_widgets_full_circle_small.png)

**紧凑** 小部件和 **血糖图表** 小部件：

![主屏幕上的紧凑小部件和血糖图表小部件](../images/widgets/home_widgets_compact_graph.png)

血糖值使用与 **AAPS** 中相同的颜色：在范围内为绿色，高于范围为黄色，低于范围为红色。

---

## 添加小部件

具体步骤取决于您的手机及其启动器（桌面应用）。在大多数手机上：

1. 长按主屏幕上的空白区域，然后选择 **小部件**（名称因手机而异，例如“微件”或“小组件”）。

   ![小部件选择器](../images/widgets/widget_picker_list.png)

2. 在列表中打开 **AAPS**，然后点击您想要的小部件。
3. 点击 **添加**（或者把小部件拖到您想要的位置）。

   ![所选小部件下方的“添加”按钮](../images/widgets/widget_picker_add_button.png)

小部件会被放到主屏幕上。刚添加后，小部件周围会显示控制点：拖动控制点可以**调整小部件大小**，拖动小部件可以移动它。血糖圆环可以调整为任意大小。

![刚添加的小部件，带有调整大小的控制点和设置按钮](../images/widgets/widget_glucose_circle_added.png)

如果主屏幕页面已满，手机会把小部件放到一个新页面上。

---

## 小部件配置

刚添加小部件后，点击小部件上显示的 **铅笔** 按钮。以后，长按小部件可以再次显示控制点和铅笔按钮。

**小部件配置** 对话框有两项设置：

- **配置透明度** — 小部件背景的不透明程度。数值越低，越能透出壁纸。
- **使用黑色** — 使用黑色背景代替默认背景。

![小部件配置](../images/widgets/widget_configuration.png)

每个小部件都有自己的配置。

---

## 须知

- 小部件只**显示**数据。您不能通过小部件输注大剂量或更改任何内容。
- 小部件由 **AAPS** 刷新。如果 **AAPS** 没有运行，或者 Android 在后台限制了它，小部件可能会显示旧数据。请检查距上次读数的时间，并确保 **AAPS** 已从[电池优化](#SetupWizard-StoragePermission)中排除。
- 使用 **AAPSClient**、**AAPSClient2** 和 **AAPSClient3** 时，小部件背景分别为黄色、蓝色或绿色，以便您区分这些应用。如果颜色不容易看清，请在小部件配置中提高不透明度。请参见[关于 AAPSClient、AAPSClient2 和 AAPSClient3](#remotecontrol-aapsclient-versions)。
