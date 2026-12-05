# Dexcom G6 ו-ONE

## ראשית דבר

-   פעלו לפי ההמלצות הכלליות להיגיינת CGM ולהתקנת החיישן [כאן](../CompatibleCgms/GeneralCGMRecommendation.md).

## עצות כלליות לשימוש בלולאה עם G6 ו-ONE

- המשדרים החדשים נקראים Firefly. לא ניתן להפעיל מחדש את החיישנים בלי להסיר את המשדר, ואת המשדר עצמו לא ניתן לאפס. הם גם אינם מפיקים נתונים גולמיים.

- אם אתם מפעילים מחדש חיישנים, ודאו שאתם מוכנים לכייל ועקבו אחר שינויים בתוצאות.

- השרייה מוקדמת (pre-soak) של G6/ONE עם כיול מפעל צפויה לגרום לשונות בתוצאות. אם אתם עושים השרייה מוקדמת, כדי לקבל את התוצאות הטובות ביותר, סביר להניח שתצטרכו לכייל את החיישן.

קראו עוד ב[מאמר](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/) שפרסם Tim Street ב-[www.diabettech.com](https://www.diabettech.com).

## אם משתמשים ב-G6 או ב-ONE עם xDrip

- אם עדיין לא עשיתם זאת, הורידו את [xDrip](https://github.com/NightscoutFoundation/xDrip) והגדירו אותו לפי [דף ההגדרות של xDrip](../CompatibleCgms/xDrip.md).
- בחרו xDrip ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).
- משדרי Dexcom G6 ו-ONE יכולים להיות מחוברים בו-זמנית למקלט Dexcom (או לחלופין למשאבת t:slim) ולאפליקציה אחת בטלפון שלכם.
- כאשר משתמשים ב-xDrip כמקלט, יש להסיר קודם את אפליקציית Dexcom. **לא ניתן לחבר את xDrip ואת אפליקציית Dexcom למשדר באותו זמן!**
- אם צריך את Clarity ורוצים ליהנות מההתראות של xDrip, השתמשו ב-[BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) (רק G6) עם שידור מקומי (local broadcast) אל xDrip.
- אפשר גם להשתמש ב-xDrip כאפליקציה נלווית (companion app) לאפליקציית Dexcom הרשמית, אבל ייתכנו עיכובים בקבלת ערכי הסוכר. כדי לקרוא את ההתראות של אפליקציית Dexcom בלי xDrip, כמקור נתונים מהימן, השתמשו ב[קורא התראות](#DexcomG6-notification-reader).
- עם המשדרים הנוכחיים xDrip תמיד משתמש ב[אלגוריתם המובנה](https://navid200.github.io/xDrip/docs/Native-Algorithm.html) של המשדר; אין סיבה לכבות אותו. [הפעלות מחדש מונעות](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) (Preemptive restarts) פועלות רק במשדרים ישנים (קושחה 1.6.5.25 או מוקדמת יותר), שבהם הן נחוצות כדי למנוע את עצירת החיישן אחרי 10 ימים; משדרים חדשים (Firefly) מתעלמים מהן. לפני כל ניסיון להפעיל מחדש, קראו את [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) (הפעלה מחדש של חיישן).
- כל המידע על החיישן ועל המשדר עצמם נמצא ב[דף Dexcom של xDrip](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## אם משתמשים ב-G6 עם Build Your Own Dexcom App (BYODA)

```{admonition} Old app version
:class: warning
Dexcom BYODA היא כעת גרסה ישנה מאוד של האפליקציה ולא ניתן לעדכן אותה.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) תומכת בשידור מקומי אל AAPS ו/או אל xDrip

-   אפליקציה זו מאפשרת להשתמש ב-Dexcom G6 עם כל סמארטפון אנדרואיד.
-   הסירו את אפליקציית Dexcom המקורית או את אפליקציית Dexcom המתוקנת אם השתמשתם באחת מהן בעבר (**אל תעצרו** את החיישן הפעיל כעת)
-   התקינו את קובץ ה-apk שהורדתם
-   הזינו את קוד החיישן ואת המספר הסידורי של המשדר באפליקציה המתוקנת.
-   בהגדרות הטלפון, עברו אל apps > Dexcom G6 > permissions > additional permissions ולחצו על 'Access Dexcom app'.
-   לאחר זמן קצר BYODA אמור לקלוט את אות המשדר.

### הגדרות עבור AAPS

-   בחרו **BYODA** ב-[**הגדרות תצורה → מקור ערכי הסוכר**](#Config-Builder-bg-source).

-   אם לא מתקבלים ערכים, בחרו מקור נתונים אחר כלשהו, ואז בחרו שוב **BYODA** כדי להפעיל את הבקשה להרשאות, שיוצרות את החיבור בין AAPS לבין השידור של BYODA.

### הגדרות עבור xDrip

-   בהגדרות xDrip בחרו '640G/Eversense' כמקור נתונים.
-   כדי לקבל ערכים, יש לבצע ב-xDrip את הפקודה 'start sensor'. הדבר לא ישפיע על החיישן הנוכחי שלכם, הנשלט על ידי Build Your Own Dexcom App.

(DexcomG6-notification-reader)=
## אם משתמשים ב-G6 או ב-ONE עם קורא התראות

אפליקציית Dexcom G6 או ONE הרשמית נשארת מחוברת למשדר. **AAPS** קורא את ערך הסוכר ישירות מההתראה של אפליקציית Dexcom, בלי אפליקציה נוספת באמצע.

```{admonition} Trusted data source
:class: note
ערכים מאפליקציות Dexcom G6 ו-ONE הם [מקור מהימן לערכי סוכר](#GettingStarted-TrustedBGSource): אפשר להתיר SMB בכל עת.
```

בהשוואה ל-BYODA או ל-xDrip, לקורא ההתראות יש מגבלות:

- **No trend arrow from the app**: **AAPS** works out the trend itself from your readings of the last 4 to 15 minutes. Right after a gap, a reading has no trend arrow.
- **No backfill**: readings missed while the phone was off or out of range are lost.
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

-   אם **מתן גישה להתראות** מופיע באפור (*נשלט על ידי הגדרה מוגבלת*), Android חוסם אותו כי **AAPS** לא הותקן מחנות Play. פתחו את פרטי האפליקציה של **AAPS** (לחיצה ארוכה על הסמל של **AAPS** > **פרטי האפליקציה**), הקישו על תפריט שלוש הנקודות בחלק העליון של המסך ובחרו **התרת הגדרות מוגבלות**. לאחר מכן חזרו למסך הגישה להתראות ואשרו את הגישה.
-   ערכים מופיעים ב-**AAPS** כאשר אפליקציית Dexcom מציגה ערך חדש.

```{warning}
אם בהתראה של אפליקציית Dexcom מופיע יותר ממספר סוכר אחד, או אף מספר, **AAPS** מדלג על ההתראה הזו.
```


(DexcomG6-troubleshooting-g6)=
## פתרון תקלות ב-G6 וב-ONE

### פתרון תקלות ייעודי ל-Dexcom G6/ONE

-   גללו מטה אל **Troubleshooting** [כאן](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### פיתרון בעיות כלליות

ניתן למצוא מידע כללי על פתרון תקלות ב-CGM [כאן](#general-cgm-troubleshooting).

### משדר חדש עם חיישן שכבר מופעל

אם אתם מחליפים משדר בזמן שהחיישן פעיל, ניתן לנסות להסיר את המשדר מבלי לפגוע בתושבת החיישן. ניתן למצוא סרטון [כאן](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). אם במקום זאת אתם בוחרים ב[פתרון הזה](https://youtu.be/tx-kTsrkNUM), עליכם להיזהר שלא [לפגוע במגעי החיישן](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html) באמצעות הרצועה.
