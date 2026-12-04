# Dexcom G7, ONE+ ו-Stelo


## הערות מקדימות

חשוב לדעת: בניגוד ל-G6, המערכות G7, ONE+ ו-Stelo אינן מחליקות את הערכים, לא באפליקציה ולא במקלט. [לפרטים נוספים על כך](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app).

```{admonition} Smoothing method 
קראו את ההצעות ל[שיטת החלקה](../CompatibleCgms/SmoothingBloodGlucoseData.md) לשימוש עם Dexcom G7/ONE+/Stelo
```

## 1. xDrip (חיבור ישיר ל-G7, ONE+ או Stelo)

- xDrip מתחבר לחיישן בעצמו: יש להסיר את אפליקציית Dexcom, כי רק אפליקציה אחת יכולה להתחבר לחיישן. כדי להשאיר את אפליקציית Dexcom, השתמשו במקום זאת ב-[xDrip Companion App](#DexcomG7-xdrip-companion-app).
- פעלו לפי ההוראות כאן: [xDrip G7, ONE+ and Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). נדרשת גרסה עדכנית של xDrip. הגרסה המינימלית מופיעה בדף המקושר.
- בחרו xDrip ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).

- התאימו את הגדרות xDrip לפי ההסברים בדף [הגדרות xDrip](../CompatibleCgms/xDrip.md).

## 2. Build Your Own Dexcom App (רק G7)

```{admonition} Old app version
:class: warning
Dexcom BYODA היא כעת גרסה ישנה מאוד של האפליקציה ולא ניתן לעדכן אותה. לא זמין עבור ONE+ או Stelo.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) תומכת בשידור מקומי אל AAPS

-   אפליקציה זו מאפשרת להשתמש ב-Dexcom G7 עם כל טלפון Android חכם.
-   הסירו את אפליקציית Dexcom המקורית
-   התקינו את קובץ ה-apk שהורדתם
-   הזינו את קוד החיישן באפליקציה המתוקנת
-   לאחר זמן קצר, BYODA אמורה לקלוט את אות החיישן.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip Companion App (G7, ONE+ ו-Stelo)

אפליקציית Dexcom הרשמית נשארת מחוברת לחיישן. xDrip קורא את ערכי הסוכר מההתראות של אפליקציית Dexcom ושולח אותם אל **AAPS**.

```{admonition} Not a trusted data source
:class: note
**AAPS** אינו מחשיב את xDrip במצב Companion App כ[מקור מהימן לערכי סוכר](#GettingStarted-TrustedBGSource): לכן SMB לא מותר בכל זמן.

כדי לקרוא את ההתראות של אפליקציית Dexcom בלי xDrip, כמקור נתונים מהימן, השתמשו ב[קורא התראות](#DexcomG7-notification-reader).
```

### קריאת ההתראות של אפליקציית Dexcom

- השאירו את אפליקציית Dexcom מותקנת ומחוברת לחיישן. ההתראות שלה חייבות להישאר גלויות: אין להשתיק או להסתיר אותן.
- הורידו והתקינו את [xDrip](https://github.com/NightscoutFoundation/xDrip). השתמשו ב-xDrip באותן יחידות סוכר כמו באפליקציית Dexcom.
- ב-xDrip, עברו אל **Settings** > **Hardware Data Source** ובחרו **Companion App**.

  ![הגדרת Hardware Data Source ב-xDrip: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip מבקש הרשאה לקרוא התראות. הקישו על **OK**, ואז בחרו **xDrip** ברשימה והפעילו את **Allow notification access** (מתן גישה להתראות).

  ![רשימת הגישה להתראות](../images/xDrip_Companion_NotificationAccess1.png)

- אם **מתן גישה להתראות** מופיע באפור (*נשלט על ידי הגדרה מוגבלת*), Android חוסם אותו כי xDrip לא הותקן מחנות Play:

  ![גישה להתראות שחסומה על ידי הגדרה מוגבלת](../images/xDrip_Companion_Restricted.png)

  פתחו את פרטי האפליקציה של xDrip (לחיצה ארוכה על הסמל של xDrip > **פרטי האפליקציה**), הקישו על תפריט שלוש הנקודות בחלק העליון של המסך ובחרו **התרת הגדרות מוגבלות**. לאחר מכן חזרו למסך הגישה להתראות ואשרו את הגישה.

  ![פרטי האפליקציה: Allow restricted settings](../images/xDrip_Companion_AllowRestricted.png)

  ![הגישה להתראות אושרה עבור xDrip](../images/xDrip_Companion_NotificationAccess2.png)

- ערכים מופיעים ב-xDrip כאשר אפליקציית Dexcom מציגה ערך חדש. אם לא מופיע דבר, ייתכן שיש להפעיל חיישן ב-xDrip: לפעולה זו אין השפעה על החיישן האמיתי. במצב זה Stelo מספק ערך כל 15 דקות.

### Companion Bluetooth (G7)

כאשר אפליקציית Dexcom מחוברת לחיישן G7, xDrip יכול גם להאזין לערכים שהחיישן שולח לאפליקציית Dexcom דרך Bluetooth. xDrip אינו מצומד לחיישן ואין צורך להזין את קוד החיישן: אפליקציית Dexcom נשארת בשליטה.

עם **Companion Bluetooth**, xDrip מקבל מהחיישן את הזמן המדויק ואת המגמה של כל ערך, במקום הזמן שבו ההתראה הופיעה, ומשלים פערים מהזמן שבו הטלפון היה מחוץ לטווח (backfill).

- ב-xDrip, עברו אל **Settings** > **Less common settings** > **Bluetooth Settings** והפעילו את **Companion Bluetooth**.

  ![הגדרות Bluetooth ב-xDrip: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- האפשרות לא פועלת בכל הטלפונים ובכל גרסאות Android. אם מופיעות בעיות, יש לכבות אותה.
- אם חיישן Dexcom ישן עדיין נמצא ברשימת Bluetooth של הטלפון, xDrip עלול להאזין לחיישן הלא נכון: ב-Android, ב-**הגדרות** > **מכשירים מחוברים**, יש לבטל את השיוך (Forget) של חיישנים שכבר אינם בשימוש.
- Companion Bluetooth מיועד ל-G7. עם ONE+ ו-Stelo, יש להסתמך על ההתראות.

### תצורה ב-AAPS

- בחרו xDrip ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).
- התאימו את הגדרות xDrip לפי ההסברים בדף [הגדרות xDrip](../CompatibleCgms/xDrip.md).

## 4. Juggluco (G7 ו-ONE+)

נדרשת גרסה 9.0+

- השביתו את האפליקציה שהייתה מחוברת קודם לחיישן: הסירו אותה או השתמשו ב-"Force Stop". השביתו את ההרשאה "Nearby Devices" בהגדרות האפליקציה. הגבילו את שימוש האפליקציה בסוללה.

- בטלו את שיוך החיישן בהגדרות Bluetooth: בהגדרות Android, מצאו את החיישן במכשירים המשויכים ובחרו "ביטול התאמה". שמות חיישני Dexcom G7 מתחילים ב-DXCM.

- מנעו הפרעות מחיישנים אחרים: הרחיקו חיישני Dexcom ישנים מטווח Bluetooth.

- חברו את חיישן G7 ל-Juggluco: פתחו Juggluco → התפריט השמאלי → Photo. סרקו את קוד ה-data matrix שעל מתקן ההחדרה של חיישן G7. המתינו עד 5 דקות עד ש-Juggluco ימצא את החיישן.

- דרישות צימוד: אשרו את צימוד החיישן ל-Juggluco. ודאו שהמסך אינו נעול בזמן הצימוד. אם הצימוד נכשל, המתינו 5 דקות לפני שתנסו שוב.

- חריג: שעוני Wear OS יכולים לבצע שיוך ללא לחיצה על לחצן אישור.

(DexcomG7-notification-reader)=

## 5. קורא התראות (G7, ONE+ ו-Stelo)

אפליקציית Dexcom הרשמית נשארת מחוברת לחיישן. **AAPS** קורא את ערך הסוכר ישירות מההתראה של אפליקציית Dexcom, בלי אפליקציה נוספת באמצע.

```{admonition} Trusted data source
:class: note
ערכים מאפליקציות Dexcom G7, ONE+ ו-Stelo הם [מקור מהימן לערכי סוכר](#GettingStarted-TrustedBGSource): אפשר להתיר SMB בכל עת.
```

בהשוואה לשיטות האחרות בדף זה, לקורא ההתראות יש מגבלות:

- **No trend arrow from the app**: **AAPS** works out the trend itself from your readings of the last 4 to 15 minutes. Right after a gap, a reading has no trend arrow.
- **No backfill**: readings missed while the phone was off or out of range are lost.
- כל ערך מקבל את הזמן שבו ההתראה הופיעה, ולא את הזמן המדויק של מדידת החיישן.
- נקראים רק ערכים בין 40 ל-405 mg/dL (בין 2.2 ל-22.5 mmol/L). "LOW" ו-"HIGH" אינם נקראים.
- Stelo מספק ערך כל 15 דקות.

### הגדרת אפליקציית Dexcom

- השאירו את אפליקציית Dexcom מותקנת ומחוברת לחיישן.
- ודאו שאפליקציית Dexcom מציגה את ערך הסוכר הנוכחי בהתראה שלה. ההתראות שלה חייבות להישאר גלויות: אין להשתיק או להסתיר אותן.
- השתמשו באפליקציית Dexcom באותן יחידות סוכר (mg/dL או mmol/L) כמו ב-**AAPS**. אחרת **AAPS** לא יכול לקרוא את הערך.

### תצורה ב-AAPS

- בחרו **קורא התראות** ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source) ואשרו את ההחלפה.

  ![מקור ערכי הסוכר: נבחר קורא התראות](../images/NotificationReader_BgSource.png)

- כשחוזרים למסך הראשי, **AAPS** מציג **נדרשות הרשאות**. ליד **גישה להתראות**, הקישו על **מתן הרשאה**.

  ![נדרשות הרשאות: גישה להתראות](../images/NotificationReader_Permissions.png)

- Android פותח את רשימת הגישה להתראות שלו (השם שלה תלוי בגרסת Android, למשל *Notification read, reply & control*). בחרו **AAPS**, הפעילו את **Allow notification access** (מתן גישה להתראות) ואשרו עם **Allow**.

  ![Android מבקש לאשר גישה להתראות עבור AAPS](../images/NotificationReader_AllowDialog.png)

  Android מזהיר ש-**AAPS** יוכל לקרוא את כל ההתראות שלכם. **AAPS** קורא רק את ההתראות של אפליקציות CGM נתמכות ומתעלם מכל השאר.

  ![הגישה להתראות אושרה עבור AAPS](../images/NotificationReader_AccessOn.png)

- אם **מתן גישה להתראות** מופיע באפור (*נשלט על ידי הגדרה מוגבלת*), Android חוסם אותו כי **AAPS** לא הותקן מחנות Play. פתחו את פרטי האפליקציה של **AAPS** (לחיצה ארוכה על הסמל של **AAPS** > **פרטי האפליקציה**), הקישו על תפריט שלוש הנקודות בחלק העליון של המסך ובחרו **התרת הגדרות מוגבלות**. לאחר מכן חזרו למסך הגישה להתראות ואשרו את הגישה.
- ערכים מופיעים ב-**AAPS** כאשר אפליקציית Dexcom מציגה ערך חדש.

```{warning}
אם בהתראה של אפליקציית Dexcom מופיע יותר ממספר סוכר אחד, או אף מספר, **AAPS** מדלג על ההתראה הזו.
```
