(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient 問題排除

NSClient 依賴於與 Nightscout 的穩定連線。不穩定的連線會導致同步錯誤和高資料使用量。

如果沒有人在 Nightscout 上追蹤你，你可以選擇暫停 NSClient 以節省電池，或設置 NSClient 僅在連線 Wi-Fi 和/或充電時才連線。

* 如何偵測不穩定的連線？

開啟 NSClient 畫面（**組態** > **通訊** > **NSClientV3** > **開啟外掛**），並留意**狀態**和記錄檔。 While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. 如果看到很多重新連線訊息，則表示有問題。

* 重新啟動

首先，請重新啟動 Nightscout，接著重新啟動手機，確認問題是否持續發生。

如果你的 Nightscout 是託管在 Heroku 上，可以登入 Heroku，點擊你的 Nightscout 應用名稱，點擊「更多」選單，然後選擇「重新啟動所有 dynos」。

對於其他主機，請參閱你的主機指南文件。

* 手機問題

Android 可能會讓你的手機進入睡眠模式。檢查你的手機電源選項中是否為 AAPS 設定了例外，允許其始終在背景運作。

在網路信號強的地方再次檢查 NSClient。

嘗試使用另一部手機。

* Nightscout

如果你的網站託管在 Azure 上，許多人發現轉移到 Heroku 後，連線問題有所改善。

Azure 連線問題的解決方法是在應用程式設定中將 HTTP 協議設為2.0，並將 Websockets 設為開啟。

    {admonition} 遠端控制需要 WebSocket
    :class: important
    要從 **AAPSClient** 遠端控制，兩支手機都**必須**使用 WebSocket。 The main phone uses one only while **Allow client control** is on. 如果 WebSocket 連線持續中斷，遠端控制就無法運作。資料同步仍可運作，但速度會較慢。您的 Nightscout 主機必須支援 WebSocket。

* Nightscout 沒有血糖讀取值

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* 如果仍然出現錯誤…

檢查 MongoDB 中資料庫的大小（或透過 Nightscout 中的資料庫大小外掛）。如果你使用的是 MongoDB 的免費層，496MB 表示已滿，需要清理。[請按照這些 Nightscout 說明檢查資料庫大小並清理資料](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full)。

在清理資料庫中的資料之前，如果你還沒有設置，應該考慮將你的 AAPS 資料捐贈給 Open Humans 項目（用於研究）。指示在[OpenHumans 設定頁面](../SupportingAaps/OpenHumans.md)上。