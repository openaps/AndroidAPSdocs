(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient故障排除

NSClient依赖与Nightscout的稳定通讯。不稳定的连接会导致同步错误和高数据使用量。

如果没有人通过Nightscout关注你，可以选择暂停NSClient以节省电量，或设置NSClient仅在Wi-Fi连接和/或充电时连接。

* 如何检测连接不稳定？

打开 NSClient 界面（**配置** > **通讯** > **NSClientV3** > **打开插件**），观察**状态**和日志。启用 websockets 后，状态应一直保持“connected”（已连接），日志中几乎没有重新连接的消息。如果看到多次重连，则存在问题。

* 重新启动

第一步，先重启 Nightscout，然后重启手机，看看问题是否一直存在。

如果Nightscout托管在Heroku上，可通过以下方式重启：登录Heroku，点击你的nightscout应用名称，点击"More"菜单，选择"Restart all dynos"。

其他主机请遵循对应服务商的操作指南。

* 手机问题

Android可能会将手机置于睡眠模式。检查你的手机电源选项中是否有针对AAPS的例外，以允许它始终在后台运行。

在强网络信号区域再次检查NSClient。

尝试更换其他手机。

* Nightscout设置

如果使用Azure托管站点，许多用户发现迁移到Heroku后连接问题有所改善。

针对Azure连接问题的临时解决方案：在应用设置中将HTTP协议设为2.0，并启用Websockets

    {admonition} 远程控制需要 websockets
    :class: important
    在两部手机上，websockets 都是 **AAPSClient** 远程控制的**必要条件**。如果 websocket 连接不断断开，远程控制就无法工作。数据同步仍然可以进行，但会更慢。您的 Nightscout 主机服务必须支持 websockets。

* Nightscout中无血糖读数

如果 **AAPS** 能正确连接到 Nightscout，但血糖显示为 N/A：请在 [NSClientV3 设置](#Preferences-nsclient)中打开**同步**，并打开**从 NS 接收 CGM 数据**。当客户端控制开启时（[强化模式](#client-master-control-hardened-mode)），此选项会被隐藏；这时请检查在**配置** → **血糖来源**中是否选择了 **NSClient 血糖**。

* 如果仍然出现错误...

检查MongoDB数据库大小（或通过Nightscout的数据库大小插件）。如果使用MongoDB免费版，496MB表示数据库已满需要清理。[请按照 Nightscout 的说明检查数据库大小并清理数据](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full)。

清理数据库前，如果尚未配置，建议将AAPS数据捐赠给Open Humans项目（用于研究）。配置说明参见[OpenHumans配置页面](../SupportingAaps/OpenHumans.md)。