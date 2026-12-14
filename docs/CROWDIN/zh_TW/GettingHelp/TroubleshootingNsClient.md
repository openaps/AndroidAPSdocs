(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient 問題排除

NSClient 依賴於與 Nightscout 的穩定連線。不穩定的連線會導致同步錯誤和高資料使用量。

如果沒有人在 Nightscout 上追蹤你，你可以選擇暫停 NSClient 以節省電池，或設置 NSClient 僅在連線 Wi-Fi 和/或充電時才連線。

* 如何偵測不穩定的連線？

開啟 NSClient 畫面（**組態** > **通訊** > **NSClientV3** > **開啟外掛**），並留意**狀態**和記錄檔。使用 WebSocket 時（**AAPSClient** 一律使用；主要手機在啟用 **允許用戶端控制** 或以 Nightscout 作為血糖來源時也會使用），狀態應保持為「已連線」，且記錄中幾乎不會出現重新連線訊息。沒有使用 WebSocket 時，主要手機會每 5 分鐘檢查一次 Nightscout。如果看到很多重新連線訊息，則表示有問題。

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
    要從 **AAPSClient** 遠端控制，兩支手機都**必須**使用 WebSocket。只有在啟用 **允許用戶端控制** 時，主要手機才會使用 WebSocket。如果 WebSocket 連線持續中斷，遠端控制就無法運作。資料同步仍可運作，但速度會較慢。您的 Nightscout 主機必須支援 WebSocket。

* Nightscout 沒有血糖讀取值

如果 **AAPS** 已正確連線至 Nightscout，但血糖顯示為 N/A，請確認已在 **組態** → **血糖來源** 中選取 **NSClient 血糖**。只有在這種情況下，**AAPS** 才會從 Nightscout 取得血糖。

(troubleshooting-nsclient-full-sync-nothing)=

* 完整同步沒有載入任何資料，或只載入食物資料

**完整同步**只會取得 **AAPS** 主控端寫入 Nightscout 的資料（請參閱 [主控端會從 Nightscout 取得哪些資料](#client-master-control-hardened-mode)）。如果找不到這類資料，NSClient 記錄會顯示「*找不到 AAPS 主控端的記錄，只會取得食物資料*」。如果資料是由其他應用程式寫入，或透過舊版 Nightscout API v1 寫入，就會發生這種情況。若要取得 Nightscout 中的所有資料，請在 AAPS 目錄的 `extra` 子資料夾中建立名為 `full_sync_all` 的空白檔案（不含副檔名）（通常是 `AAPS/extra`），然後再次啟動**完整同步**。 **AAPS** 會在這次完整同步時使用該檔案，之後便會將它刪除。

* 如果仍然出現錯誤…

檢查 MongoDB 中資料庫的大小（或透過 Nightscout 中的資料庫大小外掛）。如果你使用的是 MongoDB 的免費層，496MB 表示已滿，需要清理。[請按照這些 Nightscout 說明檢查資料庫大小並清理資料](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full)。

在清理資料庫中的資料之前，如果你還沒有設置，應該考慮將你的 AAPS 資料捐贈給 Open Humans 項目（用於研究）。指示在[OpenHumans 設定頁面](../SupportingAaps/OpenHumans.md)上。