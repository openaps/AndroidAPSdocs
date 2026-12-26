# Dexcom G6 a ONE

## Najprv základy

-   Riaďte sa všeobecnými odporúčaniami pre hygienu CGM a zavádzanie senzora [tu](../CompatibleCgms/GeneralCGMRecommendation.md).

## Všeobecné rady pre používanie okruhu s G6 a ONE

- Novšie vysielače sa volajú Firefly. Senzory sa nedajú reštartovať bez vybratia vysielača, ktorý sám nemožno resetovať, a tieto vysielače ani neposkytujú surové (raw) dáta.

- Ak senzory reštartujete, buďte pripravení kalibrovať a sledujte odchýlky.

- Zavedenie G6/ONE s továrenskou kalibráciou vopred (pre-soak) pravdepodobne povedie ku kolísaniu výsledkov. Ak senzor zavádzate vopred (pre-soak), na dosiahnutie najlepších výsledkov ho pravdepodobne budete musieť kalibrovať.

Viac sa dočítate v [článku](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/), ktorý publikoval Tim Street na [www.diabettech.com](https://www.diabettech.com).

## Ak používate G6 alebo ONE s xDrip

- Ak ho ešte nemáte, stiahnite si [xDrip](https://github.com/NightscoutFoundation/xDrip) a upravte jeho nastavenia podľa stránky [Nastavenia xDrip](../CompatibleCgms/xDrip.md).
- Vyberte xDrip v [**Konfigurácia → Zdroj glykémie**](#Config-Builder-bg-source).
- Vysielače Dexcom G6 a ONE môžu byť súčasne pripojené k prijímaču Dexcom (alebo k pumpe t:slim) a k jednej aplikácii v telefóne.
- Keď používate xDrip ako prijímač, najprv odinštalujte aplikáciu Dexcom. **Nemôžete naraz pripojiť xDrip aj aplikáciu Dexcom k vysielaču!**
- Ak potrebujete Clarity a chcete využívať alarmy xDrip, použite [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (iba G6) s lokálnym vysielaním do xDrip.
- xDrip môžete použiť aj ako sprievodnú aplikáciu (companion) k oficiálnej aplikácii Dexcom, ale hodnoty glykémie môžu prichádzať s oneskorením. Ak chcete čítať notifikácie aplikácie Dexcom bez xDrip ako dôveryhodný zdroj údajov, použite [Čítačku notifikácií](#DexcomG6-notification-reader).
- Pri súčasných vysielačoch xDrip vždy používa [natívny algoritmus](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) vysielača; nie je dôvod ho vypínať. [Preventívne reštarty](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) fungujú iba so starými vysielačmi (firmvér 1.6.5.25 alebo starší), kde sú potrebné, aby sa senzor nezastavil po 10 dňoch; novšie vysielače (Firefly) ich ignorujú. Pred akýmkoľvek reštartom si pozrite [Reštart senzora](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html).
- Všetko, čo sa týka samotného senzora a vysielača, je popísané na [stránke xDrip pre Dexcom](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Ak používate G6 s aplikáciou Build Your Own Dexcom App

```{admonition} Old app version
:class: warning
Dexcom BYODA je teraz veľmi stará verzia aplikácie a nedá sa aktualizovať.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) podporuje lokálne vysielanie do AAPS a/alebo xDrip

-   Táto aplikácia vám umožní používať Dexcom G6 s akýmkoľvek smartfónom s Androidom.
-   Odinštalujte pôvodnú aplikáciu Dexcom alebo upravenú aplikáciu Dexcom, ak ste niektorú z nich predtým používali (aktuálne bežiaci senzor **nezastavujte**)
-   Nainštalujte stiahnutý súbor apk
-   V upravenej aplikácii zadajte kód senzora a sériové číslo vysielača.
-   V nastaveniach telefónu choďte do aplikácie > Dexcom G6 > povolenia > ďalšie povolenia a stlačte 'Access Dexcom app'.
-   Po krátkom čase by BYODA mala zachytiť signál vysielača.

### Nastavenia pre AAPS

-   Vyberte **BYODA** v [**Konfigurácia → Zdroj glykémie**](#Config-Builder-bg-source).

-   Ak nedostávate žiadne hodnoty, vyberte akýkoľvek iný zdroj dát a potom znova vyberte **BYODA**, aby sa znova vyžiadali povolenia na vytvorenie spojenia medzi AAPS a vysielaním BYODA.

### Nastavenia pre xDrip

-   Ako zdroj dát vyberte '640G/Eversense'.
-   Aby ste dostávali hodnoty, musíte v xDrip vykonať príkaz 'start sensor'. Nebude to mať vplyv na váš aktuálny senzor, ktorý ovláda Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## Ak používate G6 alebo ONE s Čítačkou notifikácií

Oficiálna aplikácia Dexcom G6 alebo ONE zostáva pripojená k vysielaču. **AAPS** číta hodnotu glykémie priamo z notifikácie aplikácie Dexcom, bez akejkoľvek inej aplikácie medzi nimi.

```{admonition} Trusted data source
:class: note
Hodnoty z aplikácií Dexcom G6 a ONE sú [dôveryhodný zdroj údajov glykémie](#GettingStarted-TrustedBGSource): SMB môžu byť povolené vždy.
```

V porovnaní s BYODA alebo xDrip má Čítačka notifikácií obmedzenia:

- **Žiadna šípka trendu z aplikácie**: **AAPS** si trend vypočíta sám z vašich hodnôt za posledných 4 až 15 minút. Hneď po výpadku nemá hodnota šípku trendu.
- **Žiadne spätné dopĺňanie**: hodnoty, ktoré chýbali, keď bol telefón vypnutý alebo mimo dosahu, sú stratené.
- Každá hodnota dostane čas, keď sa objavila notifikácia, nie presný čas merania senzora.
- Čítajú sa iba hodnoty medzi 40 a 405 mg/dl (2,2 a 22,5 mmol/l). „LOW“ a „HIGH“ sa nečítajú.

### Nastavenie aplikácie Dexcom

-   Aplikáciu Dexcom nechajte nainštalovanú a pripojenú k vysielaču.
-   Uistite sa, že aplikácia Dexcom zobrazuje vo svojej notifikácii aktuálnu hodnotu glykémie. Jej notifikácie musia zostať viditeľné: nestíšte ich ani ich neskrývajte.
-   V aplikácii Dexcom používajte rovnaké jednotky glykémie (mg/dl alebo mmol/l) ako v **AAPS**. Inak **AAPS** nedokáže hodnotu prečítať.

### Konfigurácia v AAPS

-   Vyberte **Čítačka notifikácií** v [**Konfigurácia → Zdroj glykémie**](#Config-Builder-bg-source) a potvrďte prepnutie.

    ![Zdroj glykémie: vybraná Čítačka notifikácií](../images/NotificationReader_BgSource.png)

-   Po návrate na hlavnú obrazovku **AAPS** zobrazí **Požadované povolenia**. Vedľa **Prístup k notifikáciám** ťuknite na **Povoliť**.

    ![Požadované povolenia: Prístup k notifikáciám](../images/NotificationReader_Permissions.png)

-   Android otvorí svoj zoznam prístupu k upozorneniam (jeho názov závisí od verzie Androidu, napríklad *Notification read, reply & control*). Vyberte **AAPS**, zapnite **Povoliť prístup k upozorneniam** (Allow notification access) a potvrďte tlačidlom **Povoliť** (Allow).

    ![Android žiada o povolenie prístupu k upozorneniam pre AAPS](../images/NotificationReader_AllowDialog.png)

    Android upozorní, že **AAPS** by mohol čítať všetky vaše notifikácie. **AAPS** číta iba notifikácie podporovaných aplikácií CGM a všetky ostatné ignoruje.

    ![Prístup k upozorneniam povolený pre AAPS](../images/NotificationReader_AccessOn.png)

-   Ak je **Povoliť prístup k upozorneniam** sivé (*Ovládané obmedzeným nastavením* – Controlled by Restricted Setting), Android ho blokuje, pretože **AAPS** nebol nainštalovaný z Obchodu Play. Otvorte informácie o aplikácii **AAPS** (dlho podržte ikonu **AAPS** > **Informácie o aplikácii**), ťuknite na ponuku s tromi bodkami vpravo hore a vyberte **Povoliť obmedzené nastavenia** (Allow restricted settings). Potom sa vráťte na obrazovku prístupu k upozorneniam a povoľte ho.
-   Hodnoty sa v **AAPS** objavia, keď aplikácia Dexcom zobrazí novú hodnotu.

```{warning}
Ak notifikácia aplikácie Dexcom zobrazuje viac ako jedno číslo glykémie alebo žiadne, **AAPS** túto notifikáciu preskočí.
```


(DexcomG6-troubleshooting-g6)=
## Riešenie problémov s G6 a ONE

### Riešenie problémov špecifických pre Dexcom G6/ONE

-   Posuňte sa nadol na časť **Troubleshooting** [tu](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### Všeobecné riešenie problémov

Všeobecné riešenie problémov s CGM nájdete [tu](#general-cgm-troubleshooting).

### Nový vysielač s bežiacim senzorom

Ak potrebujete vymeniť vysielač počas bežiacej relácie senzora, môžete skúsiť vysielač vybrať bez poškodenia držiaka senzora. Video nájdete [tu](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). Ak sa namiesto toho rozhodnete pre [toto riešenie](https://youtu.be/tx-kTsrkNUM), musíte dávať pozor, aby ste pásikom [nepoškodili kontakty senzora](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html).
