# Freestyle Libre 1

Jos haluat käyttää Librea CGM:nä, joka saa uuden verensokeriarvon 5 minuutin välein ilman sensorin skannaamista, tarvitset NFC–Bluetooth-sillan (bridge) (kaupallisesti saatavia laitteita, jotka perustuvat vanhentuneeseen [LimiTTer](https://github.com/JoernL/LimiTTer)-projektiin).

```{admonition} Libre 2, Libre 1 US and Libre Pro
:class: warning
Tarkista, että silta (bridge) ja sovellus, jota haluat käyttää, ovat yhteensopivia sensorisi kanssa.  
```

Joitakin siltoja on yhä saatavilla:

-   [MiaoMiao Reader](https://www.miaomiao.cool/) (versio 1, 2 tai 3), saatavilla myös AliExpressistä.
-   Bubble / Mini / Nano eurooppalaisilta myyjiltä ([BubbleShop](https://bubbleshop.eu/)) tai venäläisille käyttäjille [täältä](https://vk.com/saharmonitor/). Saatavilla myös AliExpressistä.
-   Atom venäläisille käyttäjille.

## 1. xDripin käyttö

-   xDrip tukee laitteita Miaomiao, Blucon, Atom ja LibreAlarm.
-   Voit turvallisesti ladata [uusimman APK:n (stable)](https://xdrip-plus-updates.appspot.com/stable/xdrip-plus-latest.apk), ellet tarvitse uusimpia ominaisuuksia; silloin käytä uusinta [Nightly Snapshot](https://github.com/NightscoutFoundation/xDrip/releases) -versiota.
-   Noudata [xDrip-asetukset-sivun](../CompatibleCgms/xDrip.md) asennusohjeita.
-    Tarvitset myös OOP2:n Libre 1 US -sensorille (ja Libre 2 EU -sensorille).
-   Valitse xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).

(libre1-diabox)=
## 2. Diaboxin käyttö

- Diabox on Bubblen valmistajan sovellus.
- Asenna [Diabox](https://t.me/s/DiaboxApp). Ota kohdassa Settings, Integration käyttöön Share data with other apps.

![Diabox](../images/Diabox.png)

- Valitse xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).
