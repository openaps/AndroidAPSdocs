# Dexcom G6 a ONE

## Nejdříve základy

-   Obecná doporučení pro hygienu CGM a zavádění senzoru najdete [zde](../CompatibleCgms/GeneralCGMRecommendation.md).

## Obecné rady pro smyčku s G6 a ONE

- Novější vysílače se nazývají Firefly. Senzory nelze restartovat bez odebrání vysílače, který sám resetovat nelze, a navíc negenerují surová data.

- Pokud senzory restartujete, buďte připraveni kalibrovat a sledujte odchylky.

- Nastřelení senzoru G6/ONE s předstihem (pre-soak) při tovární kalibraci pravděpodobně povede k odchylkám v hodnotách. Jestliže nastřelujete senzor s předstihem, pak jej pravděpodobně v zájmu co nejlepších výsledků bude nutné zkalibrovat.

Více si přečtěte v [článku](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/), který publikoval Tim Street na [www.diabettech.com](https://www.diabettech.com).

## Pokud používáte G6 nebo ONE s xDrip

- Pokud ještě nemáte xDrip nastavený, stáhněte si [xDrip](https://github.com/NightscoutFoundation/xDrip) a upravte jeho nastavení podle stránky [Nastavení xDrip](../CompatibleCgms/xDrip.md).
- Vyberte xDrip v [**Konfigurace → Zdroj glykémie**](#Config-Builder-bg-source).
- Vysílače Dexcom G6 a ONE mohou být současně spojeny s přijímačem Dexcom (nebo místo něj s pumpou t:slim) a s jednou aplikací v telefonu.
- Když používáte xDrip jako přijímač, nejdříve odinstalujte aplikaci Dexcom. **Nemůžete mít s vysílačem spojený xDrip a aplikaci Dexcom současně!**
- Pokud potřebujete Clarity a chcete využít alarmy xDrip, použijte [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (jen G6) s místním vysíláním do xDrip.
- xDrip můžete také používat jako doprovodnou aplikaci k oficiální aplikaci Dexcom, ale hodnoty glykémie mohou přicházet se zpožděním. Chcete-li číst oznámení aplikace Dexcom bez xDrip jako důvěryhodný zdroj dat, použijte [Čtečku oznámení](#DexcomG6-notification-reader).
- xDrip se současnými vysílači vždy používá [nativní algoritmus](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) vysílače; není důvod ho vypínat. [Preventivní restarty](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) fungují jen se starými vysílači (firmware 1.6.5.25 nebo starší), kde jsou potřeba, aby se senzor nezastavil po 10 dnech; novější vysílače (Firefly) je ignorují. Než se o restart pokusíte, přečtěte si [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html).
- Vše, co se týká samotného senzoru a vysílače, je popsáno na [stránce xDrip pro Dexcom](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Pokud chcete použít G6 s vlastní vytvořenou upravenou Dexcom aplikací

```{admonition} Old app version
:class: warning
Dexcom BYODA je nyní velmi stará verze aplikace a nelze ji aktualizovat.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) podporuje místní vysílání do AAPS a/nebo xDrip

-   Tato aplikace vám umožní používat vysílač Dexcom G6 s libovolným telefonem s Androidem.
-   Odinstalujte originální aplikaci Dexcom nebo upravenou aplikaci Dexcom, pokud jste některou z nich dříve používali (aktuálně běžící senzor **nezastavujte**)
-   Nainstalujte stažený soubor apk
-   V upravené aplikaci zadejte kód senzoru a sériové číslo vysílače.
-   V nastavení telefonu jděte do Aplikace > Dexcom G6 > Oprávnění > Další oprávnění a stiskněte „Access Dexcom app“.
-   Po krátké době by BYODA měla zachytit signál vysílače.

### Nastavení pro AAPS

-   Vyberte **BYODA** v [**Konfigurace → Zdroj glykémie**](#Config-Builder-bg-source).

-   Pokud nedostáváte žádné hodnoty, vyberte jakýkoli jiný zdroj dat a pak znovu vyberte **BYODA**, aby se znovu zobrazila žádost o oprávnění, která propojí AAPS a vysílání z BYODA.

### Nastavení xDrip

-   Jako zdroj dat vyberte '640G/Eversense'.
-   Abyste dostávali hodnoty, musíte v xDrip provést příkaz „start sensor“. Toto neovlivní aktuální senzor ovládaný vaší upravenou Dexcom aplikací.

(DexcomG6-notification-reader)=
## Pokud používáte G6 nebo ONE s Čtečkou oznámení

Oficiální aplikace Dexcom G6 nebo ONE zůstává spojená s vysílačem. **AAPS** čte hodnotu glykémie přímo z oznámení aplikace Dexcom, bez jakékoli další aplikace mezi nimi.

```{admonition} Trusted data source
:class: note
Hodnoty z aplikací Dexcom G6 a ONE jsou [důvěryhodný zdroj dat glykémie](#GettingStarted-TrustedBGSource): SMB lze povolit po celou dobu.
```

Ve srovnání s BYODA nebo xDrip má Čtečka oznámení tato omezení:

- **Žádná šipka trendu z aplikace**: **AAPS** si trend spočítá sám z vašich hodnot za posledních 4 až 15 minut. Hned po výpadku nemá hodnota šipku trendu.
- **Žádné doplňování chybějících dat**: hodnoty, které chyběly, když byl telefon vypnutý nebo mimo dosah, jsou ztracené.
- Každá hodnota dostane čas, kdy se objevilo oznámení, ne přesný čas měření senzoru.
- Čtou se jen hodnoty od 40 do 405 mg/dl (od 2,2 do 22,5 mmol/l). „LOW“ a „HIGH“ se nečtou.

### Nastavení aplikace Dexcom

-   Aplikaci Dexcom nechte nainstalovanou a spojenou s vysílačem.
-   Ujistěte se, že aplikace Dexcom zobrazuje v oznámení aktuální hodnotu glykémie. Její oznámení musí zůstat viditelná: neztlumujte je ani je neskrývejte.
-   V aplikaci Dexcom používejte stejné jednotky glykémie (mg/dl nebo mmol/l) jako v **AAPS**. Jinak **AAPS** hodnotu nepřečte.

### Konfigurace v AAPS

-   Vyberte **Čtečka oznámení** v [**Konfigurace → Zdroj glykémie**](#Config-Builder-bg-source) a potvrďte přepnutí.

    ![Zdroj glykémie: vybraná Čtečka oznámení](../images/NotificationReader_BgSource.png)

-   Po návratu na hlavní obrazovku **AAPS** zobrazí **Vyžadovaná oprávnění**. Vedle **Přístup k oznámením** klepněte na **Udělit**.

    ![Vyžadovaná oprávnění: Přístup k oznámením](../images/NotificationReader_Permissions.png)

-   Android otevře svůj seznam přístupu k oznámením (jeho název závisí na verzi Androidu, například *Čtení oznámení, odpovídání a ovládání*). Vyberte **AAPS**, zapněte **Povolit přístup k oznámením** a potvrďte tlačítkem **Povolit**.

    ![Android žádá o povolení přístupu k oznámením pro AAPS](../images/NotificationReader_AllowDialog.png)

    Android varuje, že **AAPS** by mohl číst všechna vaše oznámení. **AAPS** čte jen oznámení podporovaných aplikací CGM a všechna ostatní ignoruje.

    ![Přístup k oznámením pro AAPS povolen](../images/NotificationReader_AccessOn.png)

-   Pokud je **Povolit přístup k oznámením** šedé (*Ovládáno omezeným nastavením*), Android to blokuje, protože **AAPS** nebyl nainstalován z Obchodu Play. Otevřete informace o aplikaci **AAPS** (dlouze stiskněte ikonu **AAPS** > **Informace o aplikaci**), klepněte na nabídku se třemi tečkami vpravo nahoře a vyberte **Povolit omezená nastavení**. Pak se vraťte na obrazovku přístupu k oznámením a přístup povolte.
-   Hodnoty se v **AAPS** objeví, když aplikace Dexcom zobrazí novou hodnotu.

```{warning}
Pokud oznámení aplikace Dexcom ukazuje více než jedno číslo glykémie nebo žádné, **AAPS** toto oznámení přeskočí.
```


(DexcomG6-troubleshooting-g6)=
## Řešení problémů s G6 a ONE

### Řešení problémů specifických pro Dexcom G6/ONE

-   Sjeďte dolů k části **Troubleshooting** [zde](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### Obecné řešení problémů

Obecné řešení problémů s CGM najdete [zde](#general-cgm-troubleshooting).

### Nový vysílač se spuštěným senzorem

Pokud se stane, že budete měnit vysílač na spuštěném senzoru, pokuste se odejmout vysílač, aniž byste poškodili samotný senzor. Video najdete [zde](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). Pokud místo toho zvolíte [toto řešení](https://youtu.be/tx-kTsrkNUM), musíte dávat pozor, abyste proužkem [nepoškodili kontakty senzoru](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html).
