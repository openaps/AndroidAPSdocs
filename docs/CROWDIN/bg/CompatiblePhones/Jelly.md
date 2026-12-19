# Jelly

## Jelly Star Mini

**Функции**

* Android 13
* 8 GB RAM

**Предимства**

* Той е наистина малък.
* Дори да кажете на хората, те може да не го смятат за нормален смартфон и по-лесно ще го приемат като изключение там, където телефоните обикновено не са разрешени.

**Недостатъци**

* Препоръчва се само за опитни потребители на затворен кръг. Някои настройки трудно се разпознават: трябва от опит с голям телефон с Android и AAPS да знаете как и къде се намира всичко. Някои бутони в AAPS са малки и се натискат трудно: нужно е точно докосване, не става с дебели пръсти.
* Може да се използва само като телефон за затворения кръг (LooperPhone). По-добре е да имате и нормален смартфон в джоба си. 

### Оптимизация на живота на батерията

Jelly има силни функции за оптимизация, които **трябва** да се изключат за AAPS (и за други DIY приложения като BYODA, xDrip, OOP2, Juggluco и др.).

![](../images/Jelly_Settings1.png)

Можете да оставите включена „Интелигентна помощ“ (Intelligent assistance), но тя **трябва да е изключена за DIY приложенията**.

![](../images/Jelly_Settings2.png)

Можете да включите NFC за сензорите Libre.

![](../images/Jelly_Settings3.png)

### Оптимизация на живота на батерията

За да не пречи на **AAPS**, изключете ограничението в „Използване на батерията“ (battery usage) на Jelly Star, като изберете „Неограничено“ (unrestricted) за **AAPS** (и за други **DIY приложения** като BYODA, xDrip, OOP2, Juggluco и др.).

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect & App blocker

Remember to disable both Google’s ‘Play Protect’ (usually located under your profile for Google Play) and ‘app blocker’ located under settings.

These can features can interfere with the performance of both **AAPS** and **CGM** apks.

### Remote Connection (отдалечена връзка) за Wear apk

При някои смарт часовници, например Samsung Galaxy, „Отдалечена връзка“ (Remote connection) в „Разширени функции“ (Advanced features) на приложението Galaxy Wearable трябва да е **включена**, за да използвате Jelly, **Wear.apk** и **AAPS** дистанционно през Wi-Fi.

![Galaxy Wearable, Разширени функции, Отдалечена връзка – включено](../images/wearos/galaxy_wearable_remote_connection.png)