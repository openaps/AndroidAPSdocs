# Eversense

有四种不同的方法可以获取 Eversense 的读数：

- ESEL 伴侣模式
- ESEL 修补模式
- xDrip 伴侣应用（Companion App）
- 通知读取器（内置于 **AAPS**）

## ESEL

请按照[说明](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel)获取并安装[ESEL应用](https://github.com/BernhardRo/Esel/tree/master/apk)。

- 在 ESEL 中，打开右上角的三点菜单（⋮），然后选择 **Settings**（也可以从 ☰ 菜单打开）。在设置中：
  - 启用“发送到 AAPS 和 xDrip”
  - **禁用**“发送到 Nightscout”
  - 由于来自 Eversense 的血糖数据可能存在噪点，建议在 ESEL 中启用“平滑数据”。

![ESEL Broadcast](../images/ESEL.png)

### 伴侣模式

从 Eversense 应用程序通知中读取数据（适用于自 ESEL 3.0.1 版本起提供的标准 Eversense 应用程序）。

1. 使用来自 Google Play 商店的官方 Eversense 应用程序
   - 可选，但回填需要：登录您的 Eversense 帐户
   - 在“同步”中，启用“自动同步”
2. ESEL 的配置：
   - 禁用设置“从修补的 Eversense 应用程序获取数据”
   - 如需数据回填：请启用"从eversensedms.com填充缺失数据"功能
   - 请输入您的Eversense登录邮箱地址和密码
3. 在[**配置 → 血糖来源**](#Config-Builder-bg-source)中，把“美敦力640g”（MM640g）设为血糖来源。

### 已破解的Eversense应用

 需要使用已破解版的Eversense应用（可完全离线运行，包括数据回填功能）。

1. 卸载Eversense应用（警告：您本地的历史数据（超过1周）将会丢失！）

2. 安装[破解版Eversense应用](https://cr4ck3d3v3r53n53.club)并按照供应商说明使用

   - 启动Eversense应用，登录后连接您的发射器，其使用方式与原版应用完全相同。

3. ESEL 的配置：

   - 启用"从破解版Eversense应用获取数据"设置



![ESEL Broadcast](../images/ESELpatch.png)

如果您第一次在新安装的 Eversense 上运行 ESEL，可能需要长达 15 分钟，您的第一批数值才会出现在 xDrip 中！

4. 在[**配置 → 血糖来源**](#Config-Builder-bg-source)中，把“美敦力640g”（MM640g）设为血糖来源。

## xDrip

xDrip 可以像 ESEL 一样读取厂商应用的通知。没有回填功能。

- 下载并安装 xDrip：[xDrip](https://github.com/NightscoutFoundation/xDrip)
- 在 xDrip 中，必须选择“Companion App”作为数据来源。
- 在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 xDrip。
- 请按照 xDrip 设置页面 [xDrip 设置](../CompatibleCgms/xDrip.md) 中的说明调整 xDrip 设置。
- 在AAPS中启用[指数平滑功能](../CompatibleCgms/SmoothingBloodGlucoseData.md)。

## 通知读取器

**AAPS** 可以直接从官方 Eversense 应用发布的通知中读取血糖值，中间不需要任何其他应用。没有回填功能。

这适用于 **Eversense 365** 应用，包括美国版本和其他国家的版本。

- 在[**配置 → 血糖来源**](#Config-Builder-bg-source)中选择**通知读取器**，并在系统询问时允许 **AAPS** 访问通知。
- 请确保 Eversense 应用在其通知中显示当前血糖值。

```{warning}
血糖值读取频率并非始终为5分钟，且可能出现重复数据。
```