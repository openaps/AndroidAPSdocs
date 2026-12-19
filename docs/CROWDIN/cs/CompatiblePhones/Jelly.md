# Jelly

## Jelly Star Mini

**Funkce**

* Android 13
* 8 GB RAM

**Výhody**

* Je opravdu malý.
* I když lidem řeknete, co to je, nemusí ho brát jako běžný chytrý telefon a snáze ho přijmou jako výjimku tam, kde telefony obvykle nejsou povolené.

**Nevýhody**

* Doporučeno jen pro zkušené uživatele smyčky. Některá nastavení není snadné najít: musíte ze zkušenosti s velkým telefonem s Androidem a AAPS vědět, jak a kde co je. Některá tlačítka v AAPS jsou malá a špatně se na ně klepe: potřebujete přesný dotyk, ne široké prsty.
* Je možné ho využít pouze jako telefon pro smyčku. Pro běžné telefonování je lepší mít v kapse normální telefon. 

### Optimalizace výdrže baterie

Telefon Jelly má silné funkce optimalizace, které **musí** být pro AAPS vypnuté (i pro další aplikace DIY, jako BYODA, xDrip, OOP2, Juggluco atd.).

![](../images/Jelly_Settings1.png)

Inteligentní asistenci (Intelligent assistance) můžete nechat zapnutou, ale **pro aplikace DIY musí být vypnutá**.

![](../images/Jelly_Settings2.png)

Pro senzory Libre můžete zapnout NFC.

![](../images/Jelly_Settings3.png)

### Optimalizace výdrže baterie

Aby nerušilo **AAPS**, musí se na Jelly Star vypnout omezení „Využití baterie“ (battery usage) volbou „Neomezeno“ (unrestricted) pro **AAPS** (a pro další **aplikace DIY**, jako BYODA, xDrip, OOP2, Juggluco atd.).

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect & App blocker

Remember to disable both Google’s ‘Play Protect’ (usually located under your profile for Google Play) and ‘app blocker’ located under settings.

These can features can interfere with the performance of both **AAPS** and **CGM** apks.

### Vzdálené připojení pro Wear apk

U některých chytrých hodinek, například Samsung Galaxy, musí být v aplikaci Galaxy Wearable v části Pokročilé funkce (Advanced features) **zapnuté** „Vzdálené připojení“ (Remote connection), abyste mohli Jelly, **Wear.apk** a **AAPS** používat na dálku přes Wi-Fi.

![Galaxy Wearable, Pokročilé funkce, Vzdálené připojení zapnuté](../images/wearos/galaxy_wearable_remote_connection.png)