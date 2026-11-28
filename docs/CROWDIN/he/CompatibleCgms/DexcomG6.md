# Dexcom G6 and ONE

## ראשית דבר

-   Follow general CGM hygiene and setting sensor recommendation [here](../CompatibleCgms/GeneralCGMRecommendation.md).

## General hints for looping with G6 and ONE

- Recent transmitters are called Firefly. לא ניתן להפעיל מחדש את החיישנים בלי להסיר את המשדר, ואת המשדר עצמו לא ניתן לאפס. הם גם אינם מפיקים נתונים גולמיים.

- If you are restarting sensors, ensure you are ready to calibrate and keep an eye on variation.

- השרייה מוקדמת (pre-soak) של G6/ONE עם כיול מפעל צפויה לגרום לשונות בתוצאות. אם אתם עושים השרייה מוקדמת, כדי לקבל את התוצאות הטובות ביותר, סביר להניח שתצטרכו לכייל את החיישן.

Read more in the [article](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/) published by Tim Street at [www.diabettech.com](https://www.diabettech.com).

## אם משתמשים ב-G6 או ב-ONE עם xDrip

- אם עדיין לא עשיתם זאת, הורידו את [xDrip](https://github.com/NightscoutFoundation/xDrip) והגדירו אותו לפי [דף ההגדרות של xDrip](../CompatibleCgms/xDrip.md).
- בחרו xDrip ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).
- The Dexcom G6 and ONE transmitters can simultaneously be connected to the Dexcom receiver (or alternatively the t:slim pump) and one app on your phone.
- כאשר משתמשים ב-xDrip כמקלט, יש להסיר קודם את אפליקציית Dexcom. **לא ניתן לחבר את xDrip ואת אפליקציית Dexcom למשדר באותו זמן!**
- אם צריך את Clarity ורוצים ליהנות מההתראות של xDrip, השתמשו ב-[BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (רק G6) עם שידור מקומי (local broadcast) אל xDrip.
- אפשר גם להשתמש ב-xDrip כאפליקציה נלווית (companion app) לאפליקציית Dexcom הרשמית, אבל ייתכנו עיכובים בקבלת ערכי הסוכר. כדי לקרוא את ההתראות של אפליקציית Dexcom בלי xDrip, כמקור נתונים מהימן, השתמשו ב[קורא התראות](#DexcomG6-notification-reader).
- עם המשדרים הנוכחיים xDrip תמיד משתמש ב[אלגוריתם המובנה](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) של המשדר; אין סיבה לכבות אותו. [הפעלות מחדש מונעות](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) (Preemptive restarts) פועלות רק במשדרים ישנים (קושחה 1.6.5.25 או מוקדמת יותר), שבהם הן נחוצות כדי למנוע את עצירת החיישן אחרי 10 ימים; משדרים חדשים (Firefly) מתעלמים מהן. לפני כל ניסיון להפעיל מחדש, קראו את [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) (הפעלה מחדש של חיישן).
- כל המידע על החיישן ועל המשדר עצמם נמצא ב[דף Dexcom של xDrip](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## אם משתמשים ב-G6 עם Build Your Own Dexcom App (BYODA)

```{admonition} Old app version
:class: warning
Dexcom BYODA is now a very old version of the app and cannot be updated.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) תומכת בשידור מקומי אל AAPS ו/או אל xDrip

-   אפליקציה זו מאפשרת להשתמש ב-Dexcom G6 עם כל סמארטפון אנדרואיד.
-   Uninstall the original Dexcom app or patched Dexcom app if you used one of those previously (**do not stop** the currently running sensor)
-   Install the downloaded apk
-   הזינו את קוד החיישן ואת המספר הסידורי של המשדר באפליקציה המתוקנת.
-   In phone settings go to apps > Dexcom G6 > permissions > additional permissions and press 'Access Dexcom app'.
-   לאחר זמן קצר BYODA אמור לקלוט את אות המשדר.

### Settings for AAPS

-   בחרו **BYODA** ב-[**הגדרות תצורה → מקור ערכי הסוכר**](#Config-Builder-bg-source).

-   אם לא מתקבלים ערכים, בחרו מקור נתונים אחר כלשהו, ואז בחרו שוב **BYODA** כדי להפעיל את הבקשה להרשאות, שיוצרות את החיבור בין AAPS לבין השידור של BYODA.

### הגדרות עבור xDrip

-   בהגדרות xDrip בחרו '640G/Eversense' כמקור נתונים.
-   כדי לקבל ערכים, יש לבצע ב-xDrip את הפקודה 'start sensor'. This will not affect your current sensor controlled by Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## אם משתמשים ב-G6 או ב-ONE עם קורא התראות

אפליקציית Dexcom G6 או ONE הרשמית נשארת מחוברת למשדר. **AAPS** קורא את ערך הסוכר ישירות מההתראה של אפליקציית Dexcom, בלי אפליקציה נוספת באמצע.

```{admonition} Trusted data source
:class: note
ערכים מאפליקציות Dexcom G6 ו-ONE הם [מקור מהימן לערכי סוכר](#GettingStarted-TrustedBGSource): אפשר להתיר SMB בכל עת.
```

בהשוואה ל-BYODA או ל-xDrip, לקורא ההתראות יש מגבלות:

- **אין חץ מגמה** ו**אין השלמת נתונים בדיעבד (backfill)**: ערכים שלא התקבלו כשהטלפון היה כבוי או מחוץ לטווח הולכים לאיבוד.
- כל ערך מקבל את הזמן שבו ההתראה הופיעה, ולא את הזמן המדויק של מדידת החיישן.
- נקראים רק ערכים בין 40 ל-405 mg/dL (בין 2.2 ל-22.5 mmol/L). "LOW" ו-"HIGH" אינם נקראים.

### הגדרת אפליקציית Dexcom

-   השאירו את אפליקציית Dexcom מותקנת ומחוברת למשדר.
-   ודאו שאפליקציית Dexcom מציגה את ערך הסוכר הנוכחי בהתראה שלה. ההתראות שלה חייבות להישאר גלויות: אין להשתיק או להסתיר אותן.
-   השתמשו באפליקציית Dexcom באותן יחידות סוכר (mg/dL או mmol/L) כמו ב-**AAPS**. אחרת **AAPS** לא יכול לקרוא את הערך.

### תצורה ב-AAPS

-   בחרו **קורא התראות** ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source) ואשרו את ההחלפה.

    ![מקור ערכי הסוכר: נבחר קורא התראות](../images/NotificationReader_BgSource.png)

-   כשחוזרים למסך הראשי, **AAPS** מציג **נדרשות הרשאות**. ליד **גישה להתראות**, הקישו על **מתן הרשאה**.

    ![נדרשות הרשאות: גישה להתראות](../images/NotificationReader_Permissions.png)

-   Android פותח את רשימת הגישה להתראות שלו (השם שלה תלוי בגרסת Android, למשל *Notification read, reply & control*). בחרו **AAPS**, הפעילו את **Allow notification access** (מתן גישה להתראות) ואשרו עם **Allow**.

    ![Android מבקש לאשר גישה להתראות עבור AAPS](../images/NotificationReader_AllowDialog.png)

    Android מזהיר ש-**AAPS** יוכל לקרוא את כל ההתראות שלכם. **AAPS** קורא רק את ההתראות של אפליקציות CGM נתמכות ומתעלם מכל השאר.

    ![הגישה להתראות אושרה עבור AAPS](../images/NotificationReader_AccessOn.png)

-   אם **Allow notification access** מופיע באפור (*Controlled by Restricted Setting*), Android חוסם אותו כי **AAPS** לא הותקן מחנות Play. פתחו את פרטי האפליקציה של **AAPS** (לחיצה ארוכה על הסמל של **AAPS** > **App info**), הקישו על תפריט שלוש הנקודות בחלק העליון של המסך ובחרו **Allow restricted settings**. לאחר מכן חזרו למסך הגישה להתראות ואשרו את הגישה.
-   ערכים מופיעים ב-**AAPS** כאשר אפליקציית Dexcom מציגה ערך חדש.

```{warning}
אם בהתראה של אפליקציית Dexcom מופיע יותר ממספר סוכר אחד, או אף מספר, **AAPS** מדלג על ההתראה הזו.
```


(DexcomG6-troubleshooting-g6)=
## פתרון תקלות ב-G6 וב-ONE

### פתרון תקלות ייעודי ל-Dexcom G6/ONE

-   Scroll down to **Troubleshooting** [here](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### פיתרון בעיות כלליות

ניתן למצוא מידע כללי על פתרון תקלות ב-CGM [כאן](#general-cgm-troubleshooting).

### משדר חדש עם חיישן שכבר מופעל

If you happen to change transmitter during a running sensor session you might try to remove the transmitter without damaging the sensor mount. A video can be found [here](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). If you opt for [this solution](https://youtu.be/tx-kTsrkNUM) instead, you must be careful to avoid [damaging sensor contacts](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html) with the strip.
