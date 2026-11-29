# AP550 胰岛素泵

_胰岛素泵 uAP 550S_

_如果您使用 uAP 550S，本说明介绍如何配置 AAPS 和您的泵。驱动程序通过低功耗蓝牙（Bluetooth LE）与泵通信。_

泵使用普通的 **AAA 电池**（7 号电池）。

(AP550-Insulin-Pump-pairing-pump)=
## 配对泵

* 在 AAPS 主界面上，点击左上角的汉堡菜单，然后进入 **配置构建器**。
* 在泵部分选择 **AP550**。 ![AAPS AP550 配置构建器](../images/AP550/configureBuilder.jpg)
* AP550 概览界面会打开。点击显示以下文字的连接卡片： **“Insulin pump not bound”**（胰岛素泵未绑定）。您也可以点击底部的 **“Pair”**（配对）按钮。

  ![AAPS AP550 概览界面，未配对](../images/AP550/unbound.jpg)

* 配对向导启动。您可以用两种方式找到泵：

  1. **扫描** — 向导会扫描附近的泵 15 秒，并按名称和序列号列出（泵的序列号在背面的标签上）。在列表中点击您的泵。
  2. **二维码** — 点击“QR code scan”（扫描二维码），并把相机对准 **泵背面** 的二维码。二维码包含型号和序列号。然后 AAPS 会一直扫描，直到找到这个序列号的泵。

  ![AP550 配对向导，扫描](../images/AP550/pair.jpg)

* AAPS 连接到泵（“Bluetooth is connecting...”，蓝牙正在连接）。
* **输入泵上显示的 6 位配对码。** 您还必须在泵上确认这个配对码。这和普通的蓝牙配对一样，例如手机和车载音响的配对。 ![AP550 输入配对码](../images/AP550/Enter_pairing_code.jpg)
* 如果配对码错误，您可以再试一次。第二次输错后，连接会断开，您需要从扫描步骤重新开始。
* 配对成功后，您会看到“Pump pair successes”（泵配对成功）。点击确定返回概览界面。

## 操作泵

进入泵菜单的默认密码是 **211**。


### 解锁泵

1. **双击屏幕上的圆圈**，唤醒屏幕。
2. 点击 **解锁按钮**。
3. **向上滑动** 解锁。 ![AP550 解锁泵](../images/AP550/unlock_the_pump.jpg)

### 泵按钮

下表列出了 AP550 泵上的常用按钮及其作用。一张截图可能同时显示多个按钮；这时图片会跨越多行，每个按钮有自己的说明行。

<table>
  <tr>
    <th>按钮</th>
    <th>描述</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="按钮"></td>
    <td>1：停止泵输注</td>
  </tr>
  <tr><td>2：大剂量</td></tr>
  <tr><td>3：基础率</td></tr>
  <tr><td>4：更换输注管路</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="按钮"></td>
    <td>1：设置</td>
  </tr>
  <tr><td>2：历史</td></tr>
  <tr><td>3：设备信息</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="基础率菜单"></td>
    <td>1：常规基础率</td>
  </tr>
  <tr><td>2：临时基础率</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="按钮"></td>
    <td>1：按百分比设置临时基础率。</td>
  </tr>
  <tr><td>2：按速率设置临时基础率</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="按钮"></td>
    <td>1：手动大剂量</td>
  </tr>
  <tr><td>2：预设大剂量</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="按钮"></td>
    <td>1：警报</td>
  </tr>
  <tr><td>2：时间</td></tr>
  <tr><td>3：输注</td></tr>
  <tr><td>4：无线</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="按钮"></td>
    <td>1：大剂量设置</td>
  </tr>
  <tr><td>2：储药器低量阈值</td></tr>
  <tr><td>3：最大基础率</td></tr>
  <tr><td>4：最大大剂量</td></tr>

</table>

### 更换储药器和输注管路

每当需要打开输注管道时，都要使用主菜单中的 **更换输注管路** 按钮。有两种情况：

* 储药器中的胰岛素已用完，需要更换新的储药器：

  ![AP550 更换储药器，第 1 至 3 步](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 更换储药器，第 4 至 6 步](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 更换储药器，第 7 至 9 步](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 更换储药器，第 10 至 12 步](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 更换储药器，第 13 和 14 步](../images/AP550/rewind_change_reservoir_5.jpg)

* 需要更换输注管路（软管和输注导管）：

  ![AP550 仅充盈，第 1 至 3 步](../images/AP550/prime_only_1.jpg)

  ![AP550 仅充盈，第 4 至 6 步](../images/AP550/prime_only_2.jpg)

  ![AP550 仅充盈，第 7 至 9 步](../images/AP550/prime_only_3.jpg)

  ![AP550 仅充盈，第 10 至 12 步](../images/AP550/prime_only_4.jpg)


### 泵警报

当有事情需要您注意时，泵会显示警报界面。下面的 图片显示了警报在泵上的样子，以及 您可以按的按钮。表中解释了每个警报。


<table>
  <tr>
    <th>报警</th>
    <th>含义 / 该怎么做</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="泵警报"></td>
    <td><strong>H1 泵电池耗尽</strong> — AAA 电池已经没电。请立即更换电池。</td>
  </tr>
  <tr><td><strong>H2 泵电机异常</strong> — 泵检测到电机故障。请停止使用此泵，并联系您的供应商。</td></tr>
  <tr><td><strong>H3 胰岛素耗尽</strong> — 胰岛素已用完。无法完成输注。</td></tr>
  <tr><td><strong>H4 堵塞</strong> — 软管或输注导管堵塞。请检查输注管路，必要时更换。</td></tr>
  <tr><td><strong>L1 储药器为空</strong> — 未检测到储药器。</td></tr>
  <tr><td><strong>L2 管路脱落</strong> — 软管已脱落。请重新连接或更换输注管路。</td></tr>
  <tr><td><strong>L3 电量低</strong> — 电池电量快用完了。请尽快更换电池。</td></tr>
  <tr><td><strong>L4 胰岛素不足</strong> — 剩余胰岛素低于警报阈值。</td></tr>
</table>

### 泵提示

除了警报，泵还会显示 **提示**：这些是简短的界面，要求您 确认某个操作，或告诉您泵的状态。下表 显示了每个提示界面并解释其含义。


<table>
  <tr>
    <th>提示</th><th>含义</th>
    <th>提示</th><th>含义</th>
    <th>提示</th><th>含义</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="提示 1"></td>
    <td>设备关机时间过长。请重新设置时间。</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="提示 2"></td>
    <td>数值超过最大值。请重新输入。</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="提示 3"></td>
    <td>已输注 ** U（** 分钟前）。</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="提示 4"></td>
    <td>本次大剂量最多可输注 ** U。</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="提示 5"></td>
    <td>已达到 4 小时大剂量上限：** U。</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="提示 6"></td>
    <td>已达到每日大剂量上限：** U。</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="提示 7"></td>
    <td>大剂量已中止。请检查记录。</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="提示 8"></td>
    <td>在当前警报状态下无法恢复输注。</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="提示 9"></td>
    <td>大剂量正在输注中。不允许更换输注管路。</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="提示 10"></td>
    <td>临时基础率正在运行中。不允许更换输注管路。</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="提示 11"></td>
    <td>大剂量正在输注中。不允许编辑。</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="提示 12"></td>
    <td>临时基础率正在运行中。不允许编辑。</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="提示 13"></td>
    <td>剂量为 0。无法设置。</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="提示 14"></td>
    <td>输注已暂停。请前往主屏幕恢复输注。</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="提示 15"></td>
    <td>所有输注均已暂停。不允许编辑。</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="提示 16"></td>
    <td>不是新电池。</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="提示 17"></td>
    <td>请更换电池。</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="提示 18"></td>
    <td>请重新设置时间。</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="提示 19"></td>
    <td>请重新设置胰岛素泵参数。</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="提示 20"></td>
    <td>有一个未完成的操作。</td>
  </tr>
</table>

## 概览界面

AP550 概览界面显示泵的状态：

* 顶部的连接卡片：点击它可以 **连接** 或 **断开连接**。
* 信息行：序列号、电池、上次连接、每日单位数、 储药器、基本基础率、基础率步长、大剂量步长、固件、最大大剂量、最大基础率。
* **Pump History**（泵历史）— 大剂量、临时基础率、警报、加药等记录。这些历史记录来自泵本身，并保存在手机上。
* **Stop pump Injection / Resume pump Injection**（停止 / 恢复泵输注）— 暂停或恢复 泵。 AAPS 会先请您确认。
* **Connect Status**（连接状态）— 过去连接和断开事件的列表。
* **Turn pump sound on/off**（打开 / 关闭泵声音）— 让泵静音或取消静音。 AAPS 会先请您 确认。

## 设置

通过配置构建器打开泵设置（AP550 旁边的齿轮图标）：

* **Visualize basal as percentage**（以百分比显示基础率）— 泵使用百分比临时基础率 （10 % – 300 %）。开启后，AAPS 以 百分比而不是 U/h 发送和显示临时基础率。
* **Hypoglycemia risk alert**（低血糖风险警报）— 当近期可能出现低血糖时， 泵会发出警告。 AAPS 每天检查一次风险，并在每次大剂量后检查。
* **取消配对** — 让驱动程序忘记这个泵。

## 大剂量上限

泵和驱动程序会限制可输注的胰岛素量：

* 单次最大大剂量 — 在泵上设置。
* **4 小时大剂量总量上限** — 泵最大大剂量的 2 倍。
* **每日大剂量总量上限** — 泵最大大剂量的 4 倍。

如果大剂量会超过其中任何一个上限，AAPS 会阻止它。

## 错误和警报

### 胰岛素输注过程中的错误

如果在输注大剂量时连接中断（例如您离开了 手机），AAPS 会显示一条消息，说明与泵的通信已中断， 并请您 **在泵上检查实际输注了多少大剂量**。下次连接时，会从泵读取实际的输注量。

### 输注错误代码

输注失败时，泵会报告一个代码。最重要的代码：

| 代码 | 含义                           |
| -- | ---------------------------- |
| 01 | 手动暂停输注                       |
| 03 | 泵电机异常                        |
| 04 | 泵电池耗尽                        |
| 05 | 已达到每日剂量上限                    |
| 06 | 堵塞（泵管路堵塞）                    |
| 07 | 储药器为空                        |
| 08 | 管路脱落                         |
| 09 | 大剂量超过泵的最大值                   |
| 10 | 电量低 — 或者泵上已经有大剂量 / 临时基础率正在运行 |
| 12 | 通信错误，请重新连接泵                  |

### 连接问题

当 AAPS 尝试连接泵时，会每隔几分钟提醒您：

1. 请确认泵在可搜索范围内。
2. 请确认泵和手机的蓝牙都已开启。

如果 AAPS 超过 10 分钟没有收到血糖数据，会显示一条 通知（“AAPS blood glucose data lost”，AAPS 血糖数据丢失），以便您检查连接。

### 基础率配置文件不一致

如果泵上的基础率配置文件与 AAPS 中的配置文件不一致，泵 会报告它自己的速率（例如“pump basal rate: 0.80 U/h, please reset profile”，泵基础率：0.80 U/h，请重新设置配置文件）。请从 AAPS 重新发送您的配置文件。

## 取消配对和更换手机

* **取消配对** — 在泵设置中点击“Unpair”（取消配对）并确认。驱动程序会 忘记泵的地址和序列号。泵在 Android 蓝牙设置中仍然 保持配对；如果您愿意，也可以在那里删除它。
* **配对另一个泵** — 只需再次启动配对向导。配对新泵 会替换旧的登记信息，旧泵的历史记录不会 合并。
* **更换手机** — 在旧手机上取消配对（或者直接重新配对），然后 在旧手机上 [导出设置](../Maintenance/ExportImportSettings.md)， 在新手机上安装 AAPS，然后 [导入设置](../Maintenance/ExportImportSettings.md)。如果连接 没有恢复，请按照 [上文](#AP550-Insulin-Pump-pairing-pump) 的说明重新配对泵。

## AP550 跨时区旅行

AP550 不支持超过 24 小时的时间变更。如果您跨越 时区旅行，手机时间改变后，AAPS 会在下次连接时 更新泵的时间。如果时差超过 24 小时，AAPS 会请您先检查 手机和泵上的时间。

请记住，泵上的时间变化可能会导致泵历史中 出现错误的基础率记录。另请参阅 [泵的跨时区旅行](#timezone-traveling-with-pumps)。