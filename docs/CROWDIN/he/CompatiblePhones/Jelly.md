# Jelly

## Jelly Star Mini

**תכונות**

* Android 13
* 8 GB RAM

**יתרונות**

* הוא קטן מאוד.
* גם אם מספרים לאנשים, ייתכן שהם לא יראו בו טלפון חכם רגיל, ויקבלו אותו ביתר קלות כחריג במקומות שבהם בדרך כלל אסור להשתמש בטלפונים.

**חסרונות**

* מומלץ רק למשתמשי לולאה מנוסים. חלק מההגדרות קשות לזיהוי: צריך לדעת מניסיון עם טלפון Android גדול שמריץ AAPS איך ואיפה נמצא כל דבר. חלק מהלחצנים של AAPS קטנים וקשה ללחוץ עליהם: צריך מגע מדויק, וזה לא מתאים לאצבעות עבות.
* ניתן להשתמש בו רק כטלפון לולאה. עדיף להחזיק טלפון חכם רגיל בכיס. 

### אופטימיזציה של חיי הסוללה

ל-Jelly יש תכונות אופטימיזציה חזקות ש**חובה** להשבית עבור AAPS (ועבור אפליקציות DIY אחרות כמו BYODA, xDrip, OOP2, Juggluco וכו').

![](../images/Jelly_Settings1.png)

ניתן להשאיר את Intelligent assistance מופעל, אך **חובה להשבית אותו עבור אפליקציות DIY**.

![](../images/Jelly_Settings2.png)

ניתן להפעיל NFC עבור חיישני Libre.

![](../images/Jelly_Settings3.png)

### אופטימיזציה של חיי הסוללה

כדי למנוע הפרעה ל-**AAPS**, יש להשבית את 'battery usage' של Jelly Star על ידי בחירה ב-'unrestricted' עבור **AAPS** (ועבור **אפליקציות DIY** אחרות כמו BYODA, xDrip, OOP2, Juggluco וכו').

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect & App blocker

Remember to disable both Google’s ‘Play Protect’ (usually located under your profile for Google Play) and ‘app blocker’ located under settings.

These can features can interfere with the performance of both **AAPS** and **CGM** apks.

### Remote Connection עבור Wear apk

בחלק מהשעונים החכמים, כמו Samsung Galaxy, יש **להפעיל** את 'Remote connection' תחת Advanced features באפליקציית Galaxy Wearable, כדי להשתמש ב-Jelly, ב-**Wear.apk** & ב-**AAPS** מרחוק דרך Wi-Fi.

![Galaxy Wearable, ‏Advanced features, ‏Remote connection מופעל](../images/wearos/galaxy_wearable_remote_connection.png)