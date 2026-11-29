# Freestyle Libre 1

Per usare il tuo Libre come un CGM che riceve nuovi valori di glicemia ogni 5 minuti senza dover scansionare il sensore, devi comprare un ponte da NFC a Bluetooth (dispositivi in commercio, basati sul progetto ormai obsoleto [LimiTTer](https://github.com/JoernL/LimiTTer)).

```{admonition} Libre 2, Libre 1 US and Libre Pro
:class: warning
Controlla che il ponte e l'app che vuoi usare siano compatibili con il tuo sensore.  
```

Alcuni ponti sono ancora in commercio:

-   [MiaoMiao Reader](https://www.miaomiao.cool/) (versione 1, 2 o 3), disponibile anche su AliExpress.
-   Bubble / Mini / Nano da rivenditori europei ([BubbleShop](https://bubbleshop.eu/)) o, per gli utenti russi, [qui](https://vk.com/saharmonitor/). Disponibile anche su AliExpress.
-   Atom per gli utenti russi.

## 1. Usare xDrip

-   xDrip supporta Miaomiao, Blucon, Atom e LibreAlarm.
-   Puoi scaricare senza problemi l'[ultimo APK (stabile)](https://xdrip-plus-updates.appspot.com/stable/xdrip-plus-latest.apk), a meno che ti servano funzioni recenti: in quel caso usa l'ultimo [Nightly Snapshot](https://github.com/NightscoutFoundation/xDrip/releases).
-   Segui le istruzioni di configurazione nella [pagina delle impostazioni di xDrip](../CompatibleCgms/xDrip.md).
-    Per Libre 1 US (e Libre 2 EU) ti serve anche OOP2.
-   Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).

(libre1-diabox)=
## 2. Usare Diabox

- Diabox è l'app del fornitore per Bubble.
- Installa [Diabox](https://t.me/s/DiaboxApp). In Settings, Integration, attiva Share data with other apps.

![Diabox](../images/Diabox.png)

- Seleziona xDrip in [**Configurazione → Sorgente Glicemia**](#Config-Builder-bg-source).
