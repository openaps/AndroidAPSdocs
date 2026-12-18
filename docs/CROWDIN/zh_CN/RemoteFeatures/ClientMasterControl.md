(client-master-control)= (master-client-control-signed-remote-control)=
# Master ↔ Client control

从 **AAPS** 第 4 版起，运行 **AAPSClient** 的关注者手机不仅能通过 Nightscout *通告*治疗，还能做更多事情：与主手机**配对**后，它可以发送**已签名的命令**，由主手机（**主机**）检查、确认并执行，包括在主机的泵上输注**胰岛素大剂量**。

本页说明它的工作原理，以及如何设置和使用。

```{contents} Table of contents
:depth: 2
:local: true
```

```{admonition} Wording used on this page
:class: note
- **主机** = 连接泵并运行闭环的主 **AAPS** 手机（`full` 版应用）。
- **客户端** = 没有泵的 **AAPSClient** 手机，它跟踪主机，现在也可以*控制*主机。
- 两部手机必须连接到**同一个 Nightscout** 网站。所有通讯仍然通过 Nightscout 进行，手机之间不需要直接连接。
```

---

## 工作原理

```{admonition} Coming from AAPS v3?
:class: note
在 **AAPS** v3 中，**AAPSClient** 只能向 Nightscout 写入未签名的护理记录治疗，并且不能输注大剂量。现在远程控制需要进行一次[配对](#client_master_master_setup)。另请参阅 [AAPS v4 中的变化](#v4changes-remote-control)。
```

**AAPS** v4 使用专用的**客户端控制**通道。它仍然通过您的 Nightscout 网站传输（在 `settings` 集合中），但每条消息都使用只有两部手机知道的密钥进行**加密签名**。该密钥只在**配对**时交换一次，并在配对后立即换成新的密钥，因此它从不以明文传输。

基本原则是**由主机决定**：

1. 客户端发送一个*意图*（“大剂量 2 U”、“启动运动情景”、“设定这个临时目标”……）。
2. **主机**根据**自己的**实时数据（配置文件、IOB、COB、当前临时目标、泵）重新计算并**限制**该操作，并**编写用户将看到的确切确认内容**。
3. 客户端（或手表）显示**主机的**确认文本，它从不自己生成确认文本。
4. 确认后，主机**只执行一次**，并把结果报告给客户端。

这对您意味着：

- **已签名的命令**：只有您配对过的客户端才能发送命令（每个客户端有自己的配对密钥和签名）。旧的或重放的命令会被拒绝。
- **每个客户端有一个角色**：您决定每个客户端可以做什么，从*只读*到*管理员*，请参阅[客户端角色](#client-master-control-roles)。
- **来自客户端的胰岛素大剂量**：主机在自己的泵上输注，客户端显示输注进度。
- **由主机决定**：主机根据自己的限制条件限制每个操作，并编写在客户端上显示的确认内容。
- **Only paired clients change therapy**: the master does not take treatments or changes typed directly into Nightscout — see [What the master takes from Nightscout](#client-master-control-hardened-mode).
- **每个客户端都有自己的 Nightscout 令牌**，只有客户端需要的权限，请参阅[客户端自己的 Nightscout 令牌](#client-master-control-own-token)。
- **主机离线**：操作会被阻止，并显示清楚的消息。
- **撤销客户端**只需点击一下（每个客户端单独操作），也可以用主机上的开关停止所有客户端。

可以从客户端触发的操作：**大剂量**、**碳水化合物 / 扩展碳水**、**临时目标**（设定和取消）、**配置文件切换**、**闭环 / 运行模式**更改、**临时基础率**（设定和取消）、**扩展大剂量**（设定和取消）、**胰岛素选择**以及**[情景](../DailyLifeWithAaps/Scenes.md)**。一部分双向**首选项**也会在主机和客户端之间保持同步。

---

## 角色和前提条件

```{admonition} Before you start
:class: important
- **主机**运行普通的 `full` **AAPS** 构建版本，并连接到您的泵。
- **主机**通过 **NSClientV3** 连接您的 Nightscout，并显示*已连接*。请给它一个您的 Nightscout 的**管理员令牌**：有了它，主机可以为每个客户端制作一个自己的令牌，并以二维码的形式显示给客户端。
- **客户端**运行 **[AAPSClient](AapsClient.md)**（或用于更多患者的 **AAPSClient2** / **AAPSClient3**，请参阅[关于 AAPSClient、AAPSClient2 和 AAPSClient3](#remotecontrol-aapsclient-versions)）。它必须使用**同一个** Nightscout。如果您用主机的二维码来设置它，客户端会从主机获得 Nightscout 地址和令牌；否则请先自己在客户端上设置 **NSClientV3**。
- 在两部手机上，websockets 对于通过 **AAPSClient** 进行远程控制都是**必需的**。命令只在几秒钟内有效：没有 websockets 时，命令会失败，而不会延迟到达。 A client always uses a websocket. The master uses one while **Allow client control** is on. 您的 Nightscout 主机服务必须支持 websockets。
```

配对和同步是两件不同的事：

- **同步**（数据：血糖、治疗、配置文件）的设置方法和以前一样，请参阅[同步](#RemoteControl_aapsclient)。主机的二维码可以在客户端上帮您完成同步设置。
- **配对**（控制：本页描述的已签名命令通道）是下面的新步骤。

---

## 设置

(client_master_master_setup)=
### 1. 在主机上：启用控制并添加客户端

在主机上，打开**管理**界面，选择**已授权的客户端**。

Turn on **Allow client control** (it is **off** by default, also in [Simple Mode](#preferences-simple-mode)). 这是主机的总开关：关闭时，任何客户端都不能发送命令，但您已配对的客户端会保留，以后可以再次打开。 The same switch is also in the NSClient settings, under **Remote control**. The **+** button is shown only while the switch is on.

![主机上的“已授权的客户端”界面](../images/v4/ClientMaster/authorized_clients_master.png)

点击 **+** 按钮（右下角）添加客户端。在**新客户端**对话框中：

1. 输入**设备名称**，以便在列表中识别它。
2. 选择**此手机是如何设置的**（请参阅下表）。
3. 选择它的**[角色](#client-master-control-roles)**。系统不会替您预先选择：合适的角色取决于谁使用这部手机。

![主机上的“新客户端”对话框：设备名称、手机的设置方式及其角色](../images/v4/ClientMaster/new_client_master.png)

| 方式                     | 新手机获得的内容                                    | 适用情况                                   |
| ---------------------- | ------------------------------------------- | -------------------------------------- |
| **二维码：Nightscout 和配对** | Nightscout 地址、它自己的 Nightscout 令牌以及配对，一次扫描完成 | 新手机有摄像头：最快的方式，无需输入任何内容                 |
| **二维码：仅Nightscout**    | Nightscout 地址和它自己的 Nightscout 令牌，不配对        | 这部手机只应**显示**数据，永远不发送命令                 |
| **PIN**                | 只有配对；它保留已有的 Nightscout 设置                   | 手机没有摄像头（或主机无法制作令牌）；它必须已经连接到 Nightscout |

两种二维码方式都需要在主机的 **NSClientV3** 设置中有一个**管理员令牌**，因为主机要在 Nightscout 中制作客户端的令牌。没有管理员令牌时，二维码选项会显示但无法选择，对话框会说明原因；**PIN** 方式始终可用。

#### 使用二维码

点击**确定**：主机制作客户端的 Nightscout 令牌，并显示一个**二维码**。同时用于配对的二维码有效期约为**两分钟**；界面会倒计时，客户端配对完成后会自动关闭。按照[在客户端上](#client_master_client_setup)中的说明，在新手机上扫描它。

```{admonition} The QR code is a secret
:class: warning
任何看到该二维码的人都能读取您的 Nightscout，而用于配对的二维码还包含配对信息。只向新手机显示它。二维码显示在屏幕上时，**AAPS** 会禁止截屏。
```

![主机的二维码界面及其倒计时（二维码已模糊处理）](../images/v4/ClientMaster/qr_code_master.png)

#### 使用 PIN 码

点击**确定**：主机显示一个 8 位数的**配对 PIN 码**，分为两组，每组四位（例如 `1234 5678`）。此 PIN 码**只能使用一次**，并且**约两分钟后过期**。与二维码方式一样，主机会拒绝其列表中已有的客户端名称：每个客户端都以自己的名称获得自己的 Nightscout 令牌。

![显示一次性 PIN 码的主机配对界面（此处显示的 PIN 码已过期）](../images/v4/ClientMaster/pairing_pin_master.png)

```{admonition} The pairing PIN is a secret
:class: warning
PIN 码保护通过 Nightscout 交换的配对密钥。只把它告诉您正在配对的设备，不要公开发布，不用时就让它过期。再次点击 **+** 随时可以生成新的 PIN 码。
```

(client_master_client_setup)=
### 2. 在客户端上：与主机配对

#### 扫描二维码

您可以在两个地方扫描主机的二维码：

- 在客户端的**设置向导**中，在“**从主机进行设置**”这一步，它在 Nightscout 步骤之前。扫描一次即可设置 Nightscout；如果是用于配对的二维码，还会同时完成配对，这样设置就完成了：向导关闭，主屏幕打开；
- 以后随时可以通过**管理 → 与主机配对 → 扫描二维码**进行扫描。

第一次扫描时，**AAPSClient** 会请求**摄像头**权限。如果您拒绝，界面会提示需要摄像头，您可以通过**重试**允许使用摄像头，或改用 PIN 码配对。

将摄像头对准二维码。客户端会显示该二维码的作用（Nightscout 地址，如果是用于配对的二维码，还会显示要配对的主机），并询问“**使用此代码吗？**”。 Tap **Use**: the client turns on **NSClientV3**, and replaces its Nightscout address and token with the ones from the code. 用于配对的二维码还会完成手机配对；手机一连接到 Nightscout，就会向主机发送问候消息。

![客户端上的“从主机进行设置”向导步骤](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

```{admonition} Scanning is available on Android
:class: note
没有摄像头的电脑：请在那里使用 PIN 码。
```

#### 输入 PIN 码

在客户端上，打开**管理 → 与主机配对**（或 Nightscout 步骤之后的向导步骤**与主机配对**），**输入主机上显示的 8 位数 PIN 码**，然后点击**配对**。客户端使用该 PIN 码通过 Nightscout 安全地获取配对请求，然后询问“**与此主机配对？**”，并显示主机的标识。点击**配对**进行确认（截图请参阅[与主机配对](#aapsclient-pairing-with-the-master)）。

![配对前客户端上的“与主机配对”界面：在此输入 PIN 码](../images/v4/ClientMaster/pair_with_master_unpaired.png)

#### 配对之后

客户端配对后，会向主机发送 **Hello**（问候）消息，并以**已激活**状态出现在主机的**已授权的客户端**列表中，同时显示*“上次活跃时间”*。客户端通过配对得知自己的[角色](#client-master-control-roles)，因此会立即显示正确的按钮。在设置向导中完成配对后，向导也随之完成。在同一步中，两部手机会把配对密钥换成一个从未传输过的新密钥（请参阅[安全说明](#client-master-control-security)），而用 PIN 码设置的客户端会获得自己的 Nightscout 令牌（请参阅[客户端自己的 Nightscout 令牌](#client-master-control-own-token)）。一个客户端同一时间只能与**一台**主机配对；要与另一台主机配对，请先**取消配对**。

![客户端上的“与主机配对”界面（已配对状态）](../images/v4/ClientMaster/pair_with_master_client.png)

### 3. 管理客户端

在主机的**已授权的客户端**界面中，您可以随时：

- 用客户端名称下方的一排四个按钮**更改客户端的角色**。新角色立即生效，无需重新配对。
- **查看客户端用哪个 Nightscout 令牌写入**：显示“*使用自己的 Nightscout 令牌*”就是正确的状态。红色的“*使用 Nightscout 令牌 …，其权限超出客户端所需*”表示该客户端仍在使用权限更多的令牌，通常是您的管理员令牌，请参阅[客户端自己的 Nightscout 令牌](#client-master-control-own-token)。
- **撤销**单个客户端：点击它旁边的**垃圾桶**图标。在重新配对之前，该客户端不能再发送命令。它自己的 Nightscout 令牌也会被删除，因此它也无法再读取您的 Nightscout。
- **停止所有控制**而不丢失配对：关闭**允许客户端控制**。

用**二维码：仅Nightscout**设置的手机列在客户端下方的“**仅读取 Nightscout**”下。对其中每一部手机，您都可以再次显示二维码（用于重新设置同一部手机），或删除它的令牌，这样它就不能再访问您的 Nightscout。

![“已授权的客户端”界面：一个已配对的客户端（角色按钮、自己的 Nightscout 令牌）和一部在“仅读取 Nightscout”下的手机](../images/v4/ClientMaster/authorized_clients_roles.png)

---

(client-master-control-roles)=
## 客户端角色

每个已配对的客户端都有一个**角色**。主机对每条命令都会检查该角色，客户端只显示其角色允许的内容。新角色立即生效，无需重新配对。角色是逐级叠加的：每个角色都能做前一个角色能做的所有事情。

| 角色      | 客户端可以                                                                                                                                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **只读**  | 只显示数据。它保持配对状态，因此当您给它更高的角色时，它可以马上使用。                                                                                                                                                                                |
| **餐食**  | 输注大剂量，使用大剂量向导和快速向导，输入碳水化合物，以及停止正在进行的大剂量。在这里输入的碳水化合物可能使闭环输注更多胰岛素。                                                                                                                                                   |
| **照护者** | do everything a user does in **AAPS**: temp targets, profile and insulin switches, loop mode, temp basal, extended bolus, scenes, careportal events, calibrations, the food list and removing records. 它不能更改设置或预设。 |
| **管理员** | 执行所有操作，包括设置和预设（快速向导、临时目标预设、情景、配置文件、自动化、胰岛素）。                                                                                                                                                                       |

**已授权的客户端**界面顶部的 **(i)** 显示相同的说明。在客户端上，**管理 → 与主机配对**显示这部手机自己的角色。

---

(client-master-control-hardened-mode)=
## What the master takes from Nightscout

The master takes changes only from paired clients. 它**不**接受直接在 Nightscout 中（例如在 Nightscout 网站或其他应用中）做出的治疗、临时目标、配置文件更改、运行模式更改或删除操作。 Up to **AAPS** 4.0.1 this was called **hardened mode**, and it was on only while **Allow client control** was on. From **AAPS** 4.0.2 it is the only way the master works, so there are no settings for it.

- The master always **uploads** all its data to Nightscout, BG included.
- If the master gets its **BG from Nightscout** (BG source **NSClient**), it takes BG from there, but no calibrations.
- It takes the **food** list from Nightscout and uploads its own food changes. It is the only phone that writes food to Nightscout: a paired client changes food through the master. A food that is deleted directly in Nightscout can stay on the master, so remove foods in **AAPS**. See [Food is shared through Nightscout](#v4changes-food-sync).
- To load the history on a **new** master, use **Full sync** in **NSClientV3**. It takes only the data that an **AAPS** master wrote: BG, treatments and profiles. Nightscout knows which token wrote each record, and the master looks for the tokens that wrote pump data. Data from other apps is not taken, and neither is data saved through the old Nightscout API v1 (for example a profile saved in the Nightscout profile editor).
- If you need everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`), then start **Full sync**. That one Full sync takes everything, and **AAPS** deletes the file. You do not need to restart **AAPS**.
- The master keeps a **websocket** open only while **Allow client control** is on or it gets its BG from Nightscout. Otherwise it checks Nightscout every 5 minutes, and Nightscout alarms and announcements are not shown in **AAPS**.
- [短信指令](SMSCommands.md)不受影响。

A client takes everything from Nightscout, as before. An unpaired client only shows the data. A paired client changes things on the master only with signed commands.

```{admonition} Why
:class: note
已配对的客户端发送的所有内容都经过签名，并由主机检查和确认。在 Nightscout 网站上输入的治疗则不是这样：任何对您的 Nightscout 有写入权限的人都可以添加治疗。 This way only signed commands can change what the master does.
```

---

(client-master-control-own-token)=
## 客户端自己的 Nightscout 令牌

客户端不需要管理员令牌。它只读取您的 Nightscout，并通过它把命令发送给主机；它自己不上传任何内容。因此，主机会给每个客户端一个它自己的 Nightscout 令牌，只有以下权限：

- 读取所有内容，
- 写入 `settings` 集合（通往主机的通道），
- 延后 Nightscout 警报。

该令牌属于名为 **`aaps-client`** 的 Nightscout 角色，主机在第一次需要时会创建这个角色。您可以在 Nightscout 网站的 **Admin tools**（管理工具）中看到该角色和这些令牌（名称为 `aaps-` 加上客户端名称）。如果在那里更改了该角色，主机会在下次制作令牌或您打开**已授权的客户端**时把它改回来。

客户端如何获得它的令牌：

- **用二维码设置**：令牌就在二维码中。
- **用 PIN 码配对**（或在此功能出现之前已配对）：配对后，主机通过已配对的通道把客户端自己的令牌加密发送给它。客户端先检查用该令牌能否登录，然后用它代替原来的令牌。这需要主机上有管理员令牌；如果没有，客户端会保留它原来的令牌，它在主机上的卡片会显示那行红字。

**客户端会一直使用自己的令牌。**主机一旦看到某个客户端用它自己的令牌写入，以后就只接受该客户端用这个令牌发出的命令。用其他令牌写入的命令（例如后来在客户端中输入的管理员令牌，或其他客户端的令牌）会被拒绝，即使该客户端已配对也一样，客户端会显示“*主机拒绝了该请求：此手机写入 Nightscout 时使用的令牌与其自身令牌不一致*”。它在主机上的卡片也会用红字显示这一点。客户端仍显示为在线，因此您可以看出问题所在。要解决这个问题，请在主机上移除该客户端，然后重新添加。

主机从不删除或更改不是它制作的 Nightscout 令牌（具有 `aaps-client` 以外角色的令牌）：那些是您自己的令牌。当您移除客户端时，主机会删除该客户端自己的令牌。

---

## 使用远程控制

### 从客户端触发操作

使用客户端的方式和使用主机手机本身完全一样：打开**碳水化合物**、**胰岛素**、**临时目标**、**配置文件**、**情景**、**管理**面板等，并填入数值。

您确认后，客户端会短暂显示**“正在联系主机…”**，**主机**计算并限制该操作，然后客户端显示**主机自己的确认内容**，即主机在自己屏幕上会显示的完全相同的行、数值和颜色。请检查这些内容，然后点击**确定**继续。

![由主机编写并在客户端上显示的情景确认](../images/v4/ClientMaster/confirmation_master_authored.png)

简单的碳水化合物输入也是如此，确认时显示的数量是主机计算出的数量：

![由主机编写的碳水化合物确认](../images/v4/ClientMaster/carbs_confirmation_client.png)

您确认后，主机执行一次该操作，结果会反映到客户端上。

### 来自客户端的胰岛素大剂量

这是 v4 中主要的新功能。在客户端上启动的大剂量**由主机在它的泵上输注**；主机根据自己的限制条件对其进行限制，输注过程中客户端会显示**实时输注进度**（如果泵报告失败，还会显示警报）。

```{admonition} Boluses are always confirmed and capped on the master
:class: note
客户端从不自己决定输注量。主机重新计算并限制输注量，您确认主机给出的数量，然后才会输注。
```

(clientmastercontrol-when-the-master-is-offline)=
### 当主机离线时

如果无法联系到主机（主机手机已关机或处于休眠状态、未连接到 Nightscout，或 websockets 已断开），客户端上的控制操作会**在发送任何内容之前被阻止**，并显示清楚的消息。不会出现只执行了一半的情况。

![主机离线时客户端显示的消息](../images/v4/ClientMaster/master_offline_error.png)

客户端会自动重新检查能否联系到主机，主机重新上线后会再次启用控制。

(clientmastercontrol-wear-os-on-a-client)=

### 客户端上的 Wear OS（手表）

与**客户端**手机配对的手表会通过客户端把操作转发给主机（手表 → 客户端 → 主机）。手表会显示**主机的**确认内容和实际结果，和手机一样。手表的设置方法没有变化，请参阅 [Wear OS](../WearOS/WearOsSmartwatch.md)。


<!-- 📷 SCREENSHOT NEEDED (optional): watch confirmation screen relayed from the master,
     and/or the "Contacting master" state on the watch. Requires a paired Wear OS device. -->

---

(client-master-config-prefs)=
## 更改配置和首选项

配对不只是转发单次操作，它还会让主机和客户端之间的**配置**和许多**首选项**保持一致。

### 配置（哪些插件处于启用状态）

启用的**插件**（APS 算法、灵敏度、平滑……）在**主机**上选择，并**同步**到每个已配对的客户端。在客户端上，这些选择在[配置](#configuration_sync_icon)界面中用一个小的**手机图标**标记。在主机上更改后，客户端会自动跟随，反之亦然。

在客户端上，手机图标出现在*平滑*、*校准*、*灵敏度检测*和 *APS*（从主机同步）上，但不出现在*通讯*上：

![客户端上的配置列表：手机图标标记与主机同步的类别](../images/v4/ClientMaster/configuration_client.png)

每台设备独有的连接信息，最重要的是 **NSClient 的 Nightscout URL / 访问令牌**，*不会*同步。每部手机都有自己的连接信息；在客户端上，它们来自主机的二维码，或者由您自己设置。

### 配置文件

您的**配置文件列表**也会在主机和已配对的客户端之间保持同步。在已配对的客户端上，**管理 → 配置文件**显示与主机相同的配置文件；您可以**编辑**配置文件或**激活**配置文件，与其他所有命令一样，更改会发送到**主机**，在主机上应用，然后同步回来。

在新安装的客户端上第一次激活配置文件时，客户端可能会显示“*尚未使用任何胰岛素*”，并要求您**选择胰岛素**。请选择主机上正在使用的胰岛素（主机上的**管理 → 胰岛素设置**会显示它）。

在**未配对**的客户端上，配置文件界面仍然可用，但**只能查看**：客户端显示它通过 Nightscout 收到的配置文件（它自己的计算需要这些配置文件），但没有编辑或激活按钮，因为没有主机可以接收更改。

### 首选项

一部分**首选项**是**双向**的：您可以在**主机或已配对的客户端上**更改它们，更改会同步到另一方。当您在客户端上更改这样的首选项时，更改会通过已签名的通道发送给主机，在主机上应用，然后主机把最终的值发送回来，所以您在客户端上看到的始终是主机保存的值。如果同一个首选项几乎同时在两台设备上被更改，**以最后一次修改为准**。对于带滑块的设置，新值会在您松开手指时发送。

在设置中，同样的小**手机图标**标记了单个已同步的首选项。在下面的示例中，*吸收截止时间*是同步的（手机图标），而没有图标的设置只在本设备上有效：

![插件的设置：手机图标标记已同步的首选项](../images/v4/ClientMaster/preferences_synced_icon.png)

```{admonition} The master must be online to change synced settings from a client
:class: note
由于保存的值以主机为准，从客户端编辑由主机控制的配置项或双向首选项时，主机必须**可以联系到**。主机离线时，客户端上的这些控制项会被禁用（请参阅[当主机离线时](#clientmastercontrol-when-the-master-is-offline)）。
```

---

(client-master-control-security)=
## 安全说明

```{admonition} How the channel is protected
:class: tip
- **配对密钥**：主机只把它交给客户端一次（由 PIN 码保护放在 Nightscout 文档中，或放在二维码中），两部手机都以加密方式保存它。
- **配对后立即换用新密钥**：配对后客户端发出的第一条消息会启动密钥交换，从此两部手机使用一个从未传输过的密钥。别人可能看到过的密钥（被拍照的二维码、从 Nightscout 读取的 PIN 码配对请求）在此之后就没有用了。在此功能出现之前已配对的手机，会在更新后执行一次同样的操作。
- **每条命令都经过签名**（HMAC）。主机会拒绝任何签名与已配对客户端不匹配的内容。
- **防止重放**：每个客户端有一个只增不减的计数器，而且每条命令在短暂的有效时间后会**过期**。
- **Nightscout 中的最小权限**：每个客户端都有[自己的 Nightscout 令牌](#client-master-control-own-token)，它只能读取，并且只能写入客户端控制通道。客户端用过该令牌后，主机就只接受用这个令牌发出的命令。移除客户端时会删除该令牌。
- **Only signed changes**: the master ignores therapy changes typed directly into Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)).
- **主机对它共享的内容签名**：主机为客户端放在 Nightscout 中的设置、客户端列表和“主机在线”标志都带有主机的签名。客户端只在签名属于主机时才接受它们，因此其他客户端的令牌无法更改它们。客户端在配对时获得主机的密钥；对于只读取 Nightscout 的手机，则从二维码获得。被拒绝的文档会在 NSClient 日志中显示为“*✕ SETTINGS … refused*”。
- **控制权在您手中**：给每个客户端分配它需要的[角色](#client-master-control-roles)，点击一下即可撤销客户端，或用**允许客户端控制**关闭全部功能。
```

```{admonition} After restoring a backup
:class: warning
如果从备份恢复客户端，导致它的命令计数器回退，主机会把它接下来的命令当作重放而拒绝。只需**取消配对并重新配对**即可恢复。
```

---

(client-master-control-troubleshooting)=

## 故障排除

遇到 Nightscout / 同步问题时，请先参阅 [NSClient 故障排除](../GettingHelp/TroubleshootingNsClient.md)。

### 配对

**在“新客户端”对话框中无法选择二维码选项**

对话框会说明原因：

- *不是管理员令牌*：给主机一个您的 Nightscout 的管理员令牌，或用 **PIN** 方式添加客户端。
- *未连接*：请等待主机在 **NSClientV3** 中显示*已连接*。

**“Nightscout 中已存在同名但权限不同的令牌”**

您自己的某个 Nightscout 令牌名称是 `aaps-` 加上这个名称。请为客户端选择其他名称。

**“列表中已存在同名客户端”**

请选择其他名称，或先移除该客户端。

**客户端显示“此代码来自另一个 AAPS 版本”**

主机和客户端必须运行**相同**版本的 **AAPS**。请更新较旧的那一台。

**客户端显示“此代码已过期”**

用于配对的二维码有效期约为两分钟。请在主机上重新添加客户端，以获得新的二维码。

**客户端显示“此手机已配对”**

请先取消配对（**管理 → 与主机配对 → 取消配对**），然后重新扫描。**仅Nightscout** 二维码也可以在已配对的手机上使用。

**配对被取消，并显示“配对密钥无法存储”**

没有做任何更改。请重新开始配对。如果仍然失败，请重启 **AAPSClient**，然后再试一次。

**客户端显示它未配对**

从**管理 → 与主机配对**重新配对。请检查该客户端在主机的**已授权的客户端**列表中是否为**已激活**状态。

**配对后没有任何反应**

请确认主机上的**允许客户端控制**已开启，并且主机已连接到 Nightscout。

### 指令

**客户端显示主机离线，或命令失败**

请检查：

- 主机手机处于唤醒状态，并且 **AAPS** 正在运行，
- 两部手机都在 **NSClientV3** 中连接到同一个 Nightscout 网站，
- **Allow client control** is on, on the master: only then does the master keep a websocket open.

从 **AAPSClient** 进行远程控制时，websockets 是**必需的**。如果 websocket 连接不断断开，远程控制就无法工作。请参阅 [NSClient 故障排除](../GettingHelp/TroubleshootingNsClient.md)。

**主机拒绝了命令**

主机会根据自己的当前状态再次检查每条命令：例如，所选的配置文件已不存在，或者泵类型不匹配。请在主机上检查。

**在 Nightscout 网站上输入的治疗没有被应用**

This is expected: the master does not take changes from Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). 请改为在已配对的客户端上输入。

### Nightscout 令牌和设置

**客户端显示“主机拒绝了该请求：此手机写入 Nightscout 时使用的令牌与其自身令牌不一致”**

该客户端以前使用自己的 Nightscout 令牌，现在却用另一个令牌写入，例如在它的 Nightscout 设置中输入了一个令牌之后。请在主机上移除该客户端，然后重新添加（请参阅[客户端自己的 Nightscout 令牌](#client-master-control-own-token)）。

**客户端的卡片用红字显示“使用 Nightscout 令牌 …”**

该客户端仍在使用权限超出所需的令牌写入。配对后主机会把客户端自己的令牌发送给它，但前提是主机有管理员令牌。请检查主机的令牌，或用二维码重新设置该客户端。

**客户端的 NSClient 日志显示“✕ SETTINGS … refused”，并且它的设置不再跟随主机**

有其他人写入了主机的设置文档，或者主机有了新密钥（例如在清除其数据之后）。配对的客户端下次连接到 Nightscout 时，会自动获取新密钥。只读取 Nightscout 的手机需要再次扫描主机的二维码（**仅读取 Nightscout → 显示二维码**）。

**客户端无法再读取 Nightscout**

它的令牌已被删除，例如因为该客户端已在主机上被移除。请重新添加它。

---


<!-- =====================================================================
     SCREENSHOTS STILL TO ADD:
       1. (optional) Wear OS confirmation relayed from the master
     Already included:
       - authorized_clients_master.png       (master: Allow client control, client card, + button)
       - authorized_clients_roles.png        (master: client card with roles, Read Nightscout only section)
       - new_client_master.png               (master: New client dialog, three ways and role row)
       - qr_code_master.png                  (master: pairing QR code with countdown, code blurred; console screenshot)
       - aapsclient_wizard_from_master.png   (client: Set up from the master wizard step)
       - pair_with_master_unpaired.png       (client: pairing screen, unpaired PIN entry)
       - pairing_pin_master.png              (master: one-time pairing PIN — expired demo PIN)
       - pair_with_master_client.png         (client: pairing screen, paired state)
       - confirmation_master_authored.png    (client: master-authored scene confirmation)
       - carbs_confirmation_client.png       (client: master-authored carbs confirmation)
       - master_offline_error.png            (client: master-offline message)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
