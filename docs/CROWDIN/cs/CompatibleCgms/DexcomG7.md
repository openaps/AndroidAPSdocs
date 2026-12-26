# Dexcom G7, ONE+ a Stelo


## Základní informace předem

Je důležité vědět, že systémy G7, ONE+ a Stelo na rozdíl od G6 hodnoty nevyhlazují, a to ani v aplikaci, ani ve čtečce. Více podrobností najdete [zde](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app).

```{admonition} Smoothing method 
Přečtěte si doporučení, jakou [metodu vyhlazování](../CompatibleCgms/SmoothingBloodGlucoseData.md) použít pro Dexcom G7/ONE+/Stelo
```

## 1. xDrip (přímé spojení s G7, ONE+ nebo Stelo)

- xDrip se připojuje přímo k senzoru: odinstalujte aplikaci Dexcom, protože k senzoru se může připojit jen jedna aplikace. Pokud si chcete aplikaci Dexcom ponechat, použijte místo toho [xDrip jako doprovodnou aplikaci](#DexcomG7-xdrip-companion-app).
- Postupujte podle návodu zde: [xDrip G7, ONE+ a Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). Je potřeba novější vydání xDrip – minimální verzi najdete na odkazované stránce.
- Vyberte xDrip v [**Konfigurace → Zdroj glykémie**](#Config-Builder-bg-source).

- Upravte nastavení xDrip podle vysvětlení na stránce [Nastavení xDrip](../CompatibleCgms/xDrip.md).

## 2. Build Your Own Dexcom App (jen G7)

```{admonition} Old app version
:class: warning
Dexcom BYODA je nyní velmi stará verze aplikace a nelze ji aktualizovat. Není k dispozici pro ONE+ ani Stelo.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) podporuje místní vysílání do AAPS

-   Tato aplikace vám umožní používat Dexcom G7 s jakýmkoli chytrým telefonem s Androidem.
-   Odinstalujte originální aplikaci Dexcom
-   Nainstalujte stažený soubor apk
-   Zadejte kód senzoru v upravené aplikaci
-   Po krátké době by BYODA měla zachytit signál senzoru.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip jako doprovodná aplikace (G7, ONE+ a Stelo)

Oficiální aplikace Dexcom zůstává se senzorem spojená. xDrip čte hodnoty glykémie z oznámení aplikace Dexcom a posílá je do **AAPS**.

```{admonition} Not a trusted data source
:class: note
**AAPS** nepovažuje xDrip v režimu doprovodné aplikace (Companion App) za [důvěryhodný zdroj dat glykémie](#GettingStarted-TrustedBGSource): SMB nejsou povoleny po celou dobu.

Chcete-li číst oznámení aplikace Dexcom bez xDrip jako důvěryhodný zdroj dat, použijte [Čtečku oznámení](#DexcomG7-notification-reader).
```

### Čtení oznámení aplikace Dexcom

- Aplikaci Dexcom nechte nainstalovanou a spojenou se senzorem. Její oznámení musí zůstat viditelná: neztlumujte je ani je neskrývejte.
- Stáhněte a nainstalujte [xDrip](https://github.com/NightscoutFoundation/xDrip). V xDrip používejte stejné jednotky glykémie jako v aplikaci Dexcom.
- V xDrip jděte do **Settings** > **Hardware Data Source** a vyberte **Companion App**.

  ![xDrip Hardware Data Source: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip požádá o oprávnění číst oznámení. Klepněte na **OK**, pak v seznamu vyberte **xDrip** a zapněte **Povolit přístup k oznámením**.

  ![Seznam přístupu k oznámením](../images/xDrip_Companion_NotificationAccess1.png)

- Pokud je **Povolit přístup k oznámením** šedé (*Ovládáno omezeným nastavením*), Android to blokuje, protože xDrip nebyl nainstalován z Obchodu Play:

  ![Přístup k oznámením je ovládán omezeným nastavením](../images/xDrip_Companion_Restricted.png)

  Otevřete informace o aplikaci xDrip (dlouze stiskněte ikonu xDrip > **Informace o aplikaci**), klepněte na nabídku se třemi tečkami vpravo nahoře a vyberte **Povolit omezená nastavení**. Pak se vraťte na obrazovku přístupu k oznámením a přístup povolte.

  ![Informace o aplikaci: Povolit omezená nastavení](../images/xDrip_Companion_AllowRestricted.png)

  ![Přístup k oznámením pro xDrip povolen](../images/xDrip_Companion_NotificationAccess2.png)

- Hodnoty se v xDrip objeví, když aplikace Dexcom zobrazí novou hodnotu. Pokud se nic neobjeví, možná musíte v xDrip spustit senzor: na skutečný senzor to nemá žádný vliv. Stelo v tomto režimu posílá hodnotu každých 15 minut.

### Companion Bluetooth (G7)

Když je aplikace Dexcom připojená k senzoru G7, xDrip může také poslouchat hodnoty, které senzor posílá aplikaci Dexcom přes Bluetooth. xDrip se se senzorem nepáruje a nemusíte zadávat kód senzoru: řízení zůstává na aplikaci Dexcom.

S **Companion Bluetooth** dostává xDrip ze senzoru přesný čas a trend každé hodnoty místo času, kdy se objevilo oznámení, a doplní mezery z doby, kdy byl telefon mimo dosah (backfill).

- V xDrip jděte do **Settings** > **Less common settings** > **Bluetooth Settings** a zapněte **Companion Bluetooth**.

  ![xDrip Bluetooth Settings: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- Nefunguje to na všech telefonech a verzích Androidu. Pokud uvidíte problémy, vypněte to.
- Pokud je starý senzor Dexcom stále v seznamu Bluetooth v telefonu, xDrip může poslouchat ten špatný: v Androidu v **Nastavení** > **Připojená zařízení** zapomeňte senzory, které už nepoužíváte.
- Companion Bluetooth je určený pro G7. U ONE+ a Stelo se spolehněte na oznámení.

### Konfigurace v AAPS

- Vyberte xDrip v [**Konfigurace → Zdroj glykémie**](#Config-Builder-bg-source).
- Upravte nastavení xDrip podle vysvětlení na stránce [Nastavení xDrip](../CompatibleCgms/xDrip.md).

## 4. Juggluco (G7 a ONE+)

Vyžaduje verzi 9.0 nebo novější

- Vypněte aplikaci, která byla se senzorem spojená dříve: odinstalujte ji nebo použijte „Vynutit ukončení“. V nastavení aplikace odeberte oprávnění „Zařízení v okolí“. Omezte využití baterie aplikací.

- Zapomeňte senzor v nastavení Bluetooth: v nastavení Androidu najděte senzor mezi spárovanými zařízeními a zvolte „Zapomenout“. Názvy senzorů Dexcom G7 začínají na DXCM.

- Zabraňte rušení jinými senzory: staré senzory Dexcom udržujte mimo dosah Bluetooth.

- Připojte senzor G7 k Juggluco: otevřete Juggluco → levá nabídka → Photo. Naskenujte datový kód (data matrix) na aplikátoru senzoru G7. Počkejte až 5 minut, než Juggluco senzor najde.

- Požadavky na párování: potvrďte spárování senzoru s Juggluco. Během párování nesmí být obrazovka zamčená. Pokud párování selže, počkejte 5 minut a zkuste to znovu.

- Výjimka: hodinky s Wear OS se mohou spárovat bez stisknutí tlačítka pro souhlas.

(DexcomG7-notification-reader)=

## 5. Čtečka oznámení (G7, ONE+ a Stelo)

Oficiální aplikace Dexcom zůstává se senzorem spojená. **AAPS** čte hodnotu glykémie přímo z oznámení aplikace Dexcom, bez jakékoli další aplikace mezi nimi.

```{admonition} Trusted data source
:class: note
Hodnoty z aplikací Dexcom G7, ONE+ a Stelo jsou [důvěryhodný zdroj dat glykémie](#GettingStarted-TrustedBGSource): SMB lze povolit po celou dobu.
```

Ve srovnání s ostatními způsoby na této stránce má Čtečka oznámení tato omezení:

- **Žádná šipka trendu z aplikace**: **AAPS** si trend spočítá sám z vašich hodnot za posledních 4 až 15 minut. Hned po výpadku nemá hodnota šipku trendu.
- **Žádné doplňování chybějících dat**: hodnoty, které chyběly, když byl telefon vypnutý nebo mimo dosah, jsou ztracené.
- Každá hodnota dostane čas, kdy se objevilo oznámení, ne přesný čas měření senzoru.
- Čtou se jen hodnoty od 40 do 405 mg/dl (od 2,2 do 22,5 mmol/l). „LOW“ a „HIGH“ se nečtou.
- Stelo posílá hodnotu každých 15 minut.

### Nastavení aplikace Dexcom

- Aplikaci Dexcom nechte nainstalovanou a spojenou se senzorem.
- Ujistěte se, že aplikace Dexcom zobrazuje v oznámení aktuální hodnotu glykémie. Její oznámení musí zůstat viditelná: neztlumujte je ani je neskrývejte.
- V aplikaci Dexcom používejte stejné jednotky glykémie (mg/dl nebo mmol/l) jako v **AAPS**. Jinak **AAPS** hodnotu nepřečte.

### Konfigurace v AAPS

- Vyberte **Čtečka oznámení** v [**Konfigurace → Zdroj glykémie**](#Config-Builder-bg-source) a potvrďte přepnutí.

  ![Zdroj glykémie: vybraná Čtečka oznámení](../images/NotificationReader_BgSource.png)

- Po návratu na hlavní obrazovku **AAPS** zobrazí **Vyžadovaná oprávnění**. Vedle **Přístup k oznámením** klepněte na **Udělit**.

  ![Vyžadovaná oprávnění: Přístup k oznámením](../images/NotificationReader_Permissions.png)

- Android otevře svůj seznam přístupu k oznámením (jeho název závisí na verzi Androidu, například *Čtení oznámení, odpovídání a ovládání*). Vyberte **AAPS**, zapněte **Povolit přístup k oznámením** a potvrďte tlačítkem **Povolit**.

  ![Android žádá o povolení přístupu k oznámením pro AAPS](../images/NotificationReader_AllowDialog.png)

  Android varuje, že **AAPS** by mohl číst všechna vaše oznámení. **AAPS** čte jen oznámení podporovaných aplikací CGM a všechna ostatní ignoruje.

  ![Přístup k oznámením pro AAPS povolen](../images/NotificationReader_AccessOn.png)

- Pokud je **Povolit přístup k oznámením** šedé (*Ovládáno omezeným nastavením*), Android to blokuje, protože **AAPS** nebyl nainstalován z Obchodu Play. Otevřete informace o aplikaci **AAPS** (dlouze stiskněte ikonu **AAPS** > **Informace o aplikaci**), klepněte na nabídku se třemi tečkami vpravo nahoře a vyberte **Povolit omezená nastavení**. Pak se vraťte na obrazovku přístupu k oznámením a přístup povolte.
- Hodnoty se v **AAPS** objeví, když aplikace Dexcom zobrazí novou hodnotu.

```{warning}
Pokud oznámení aplikace Dexcom ukazuje více než jedno číslo glykémie nebo žádné, **AAPS** toto oznámení přeskočí.
```
