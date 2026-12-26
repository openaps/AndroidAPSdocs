# Juggluco 設定

Juggluco 是 BYODA、xDrip 等應用程式的替代選擇，可透過藍牙從感測器讀取**血糖**資料，並將資料傳送至 **AAPS**。

Juggluco 可搭配以下感測器使用：

- FreeStyle Libre：2、2+、3 和 3+
- Dexcom：G7 和 ONE+
- Accu-Chek：SmartGuide
- CareSens：Air
- Sibionics：GS1Sb、GS2 和 GS3
- Linx / Lumiflex / Aidex X

Dexcom G6、第一代 Dexcom ONE 和 Medtronic 感測器不在 Juggluco 的相容清單中。

如果尚未設置，請下載 [Juggluco](https://www.juggluco.nl/Juggluco/download.html)。

請依照[操作說明](https://www.juggluco.nl/Jugglucohelp/introhelp.html)，將感測器連線至 Juggluco。

將 Juggluco 連線至 **AAPS** 有兩種方式

1. Juggluco > **AAPS**－在 Juggluco 中開啟 xDrip 廣播。雖然這項功能的名稱如此，這項設定會將**血糖**資料傳送至 **AAPS**，而非 xDrip+ 應用程式。
2. Juggluco > xDrip > **AAPS** - 開啟「patched libre」（也可用於 G7 等其他感測器）。這項功能的優點是，Libre 感測器的一分鐘讀取值會經過平均與平滑處理，轉換成五分鐘讀取值。

## 所有 CGM 系統的基本設定

### 停用 Nightscout 上傳器

避免其他應用程式將**血糖**資料（血糖和治療）上傳至 Nightscout。

在 Juggluco 中停用任何正在使用的 Nightscout 上傳功能，以避免資料重複。

![停用 Nightscout 上傳](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco 到 AAPS

Juggluco 可直接將 **血糖** 資料傳送至 **AAPS**；若您使用[可信任的感測器](#GettingStarted-TrustedBGSource)並希望閉合循環，即可在 **AAPS** 中始終啟用 **微量注射**。

使用 Libre 2/2+/3/3+ 感測器時，每分鐘的讀取值會傳送至**AAPS**，但不會觸發**AAPS** 每分鐘進行計算。

在 Juggluco 中啟用 xDrip 廣播（不要啟用 Patched Libre），確認並儲存**AAPS** 套件資訊。在**AAPS** 的「組態設定」中，選取 xDrip**血糖**資料來源。

請在 **AAPS** 的 **AAPS**「設定」中套用足夠的 [平滑處理](./SmoothingBloodGlucoseData.md)。

![Juggluco 到 AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco 到 xDrip

Juggluco 可將**血糖**資料傳送至**xDrip**，再由 xDrip 將資料傳送至**AAPS**。

在 Juggluco 中啟用 Patched Libre（不啟用 xDrip 廣播），確認並儲存 dexdrip 套件資訊。在**AAPS** 中選取 xDrip 血糖資料來源。

如有需要，請在**AAPS** 中套用足夠的[平滑處理](./SmoothingBloodGlucoseData.md)。使用 Libre 2/2+/3/3+ 感測器時，xDrip 會將每分鐘的讀取值取平均並平滑處理，轉換成 5 分鐘讀取值[請參閱此處](#libre2-value-smoothing-raw-values)。

![Juggluco 到 xDrip](../images/juggluco/Juggluco-xDrip+.png)
