# Jelly

## Jelly Star Mini

**Функции**

* Android 13
* 8 ГБ ОЗУ

**Преимущества**

* Он действительно маленький.
* Даже если вы скажете людям, они могут не считать его обычным смартфоном и легче примут его как исключение там, где телефоны обычно запрещены.

**Недостатки**

* Рекомендуется только для опытных пользователей ИПЖ. Некоторые настройки найти непросто: нужно по опыту работы с AAPS на большом телефоне Android знать, как и где что находится. Некоторые кнопки AAPS маленькие, и на них трудно нажать: нужно точное касание, а не толстые пальцы.
* Может использоваться только как телефон для APS. Лучше иметь обычный смартфон в кармане. 

### Оптимизация срока службы батареи

В Jelly есть сильные функции оптимизации, которые **нужно** отключить для AAPS (и других самостоятельно собранных приложений DIY, таких как BYODA, xDrip, OOP2, Juggluco и т. д.).

![](../images/Jelly_Settings1.png)

Вы можете оставить интеллектуальную поддержку включенной, но она ** должна быть отключена для самостоятельно собранных приложений DIY**.

![](../images/Jelly_Settings2.png)

Для сенсоров Libre можете включить NFC.

![](../images/Jelly_Settings3.png)

### Оптимизация срока службы батареи

Чтобы ничто не мешало работе **AAPS**, в Jelly Star нужно отключить ограничения в разделе «Использование батареи»: выберите «Без ограничений» для **AAPS** (и для других **самостоятельно собранных приложений DIY**, таких как BYODA, xDrip, OOP2, Juggluco и т. д.).

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect & App blocker

Remember to disable both Google’s ‘Play Protect’ (usually located under your profile for Google Play) and ‘app blocker’ located under settings.

These can features can interfere with the performance of both **AAPS** and **CGM** apks.

### Удаленное подключение для Wear apk

Для некоторых смарт-часов, например Samsung Galaxy, в приложении Galaxy Wearable нужно **включить** «Удаленное подключение» (Remote connection) в разделе «Дополнительные функции» (Advanced features), чтобы использовать Jelly, **Wear.apk** и **AAPS** удаленно через Wi-Fi.

![Galaxy Wearable, «Дополнительные функции», «Удаленное подключение» включено](../images/wearos/galaxy_wearable_remote_connection.png)