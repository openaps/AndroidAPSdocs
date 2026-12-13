# ניטור מרחוק

![ניטור ילדים](../images/remote_control_and_following/KidsMonitoring.png)

__AAPS__ מציע כמה תכונות לניטור מרחוק של ילדים עם סוכרת סוג 1, וגם מאפשר פקודות מרחוק ששולחות הוראות ל-__AAPS__ מרחוק. באופן דומה, ניתן להשתמש גם ב-__AAPSClient__ לניטור מרחוק של __AAPS__ של בן או בת הזוג או של חבר.

## פונקציות

- המשאבה של הילד נשלטת על ידי הטלפון שלו באמצעות __AAPS__.
- המטפלים יכולים לעקוב מרחוק ולראות את כל הנתונים החשובים, כמו רמות הסוכר, פחמימות פעילות, אינסולין פעיל וכו', באמצעות **AAPSClient apk** בטלפון Android שלהם (גרסת iPhone של **AAPSClient** נמצאת בפיתוח, ראו [AAPSClient](AapsClient.md)). הגדרות שמשנים ב-__AAPS__ יסונכרנו עם __AAPSClient__, וגם להפך.
- המטפלים יכולים לקבל התראות באמצעות **אפליקציית xDrip במצב עוקב** בטלפון Android שלהם, אם מוגדר מצב xDrip כאפליקציה נלווית (companion).
- שליטה מרחוק ב-__AAPS__ באמצעות [פקודות SMS](../RemoteFeatures/SMSCommands.md) מאובטחת באימות דו-שלבי.
- שליטה מרחוק דרך __AAPSClient__ משתמשת בערוץ הפקודות החתומות שנוסף ב-**AAPS** 4: קודם יש **לצמד** את מכשיר הלקוח למכשיר הראשי (באמצעות קוד QR או PIN), וכל פקודה מאושרת ומבוצעת על ידי המכשיר הראשי. כל טלפון של מטפל יכול לקבל [תפקיד](#client-master-control-roles) משלו, מקריאה בלבד ועד שליטה מלאה — ראו [שליטה בין מכשיר ראשי ↔ מכשיר לקוח](#client-master-control).

## כלים ואפליקציות לניטור מרחוק

- [Nightscout](https://nightscout.github.io/) in web browser (data display only).
- [__AAPSClient__](AapsClient.md) היא גרסה מצומצמת של __AAPS__, שיכולה לעקוב אחר ה-__AAPS__ במכשיר הראשי, ואחרי **צימוד** גם לשלוח פקודות מרחוק: פחמימות, __יעדים זמניים__, __החלפות פרופיל__ ואפילו בולוסים (ראו [שליטה בין מכשיר ראשי ↔ מכשיר לקוח](#client-master-control)). יש 3 אפליקציות: [AAPSClient, AAPSClient2 ו-AAPSClient3 להורדה](https://github.com/nightscout/AndroidAPS/releases/), כך שמטפל יכול לעקוב אחר עד שלושה אנשים שונים מאותו טלפון (למשל שני ילדים עם סוכרת סוג 1, לכל אחד חשבון Nightscout משלו ו-__AAPS__ משלו במכשיר ראשי).
- Dexcom Follow, אם משתמשים באפליקציית Dexcom המקורית (ערכי סוכר בלבד).
- [xDrip](../CompatibleCgms/xDrip.md) במצב עוקב (בעיקר ערכי סוכר ו**התראות**).
- [Sugarmate](https://sugarmate.io/) או [Spike](https://spike-app.com/) ב-iOS (בעיקר ערכי סוכר ו**התראות**).
- חלק מהמשתמשים מוצאים שכלי גישה מרחוק מלא כגון [TeamViewer](https://www.teamviewer.com/) מועיל לפתרון תקלות מתקדם מרחוק.

## אפשרויות שעון חכם

שעון חכם יכול להיות כלי שימושי מאוד בניהול __AAPS__ עם ילדים עם סוכרת סוג 1. יש כמה אפשרויות שונות:

- אפשרות 1 - אם __AAPSClient__ מותקן בטלפון המטפל, ניתן להתקין את [אפליקציית AAPSClient WearOS](https://github.com/nightscout/AndroidAPS/releases/) בשעון חכם תואם המחובר לטלפון המטפל. This will show current __BG__, loop status and bolus history. If the client is **paired** with the master, the watch also allows carb entry, __Temp Targets__, __Profile__ changes and a **bolus**: the command is relayed through the client to the master, which confirms and delivers it (see [Master ↔ Client control](#client-master-control)).
- אפשרות 2 - אפשר גם לבנות ולהתקין את [אפליקציית AAPS ל-WearOS](../WearOS/WearOsSmartwatch.md) בשעון חכם תואם, שמחובר לטלפון של הילד אבל המטפל עונד אותו. זה כולל את כל הפונקציות שלמעלה, וגם אפשרות לתת בולוס אינסולין ישירות, בלי לקחת מהילד את הטלפון שלו.
- אפשרות 3 - הצגה בלבד: שעון ש-**AAPS** לא תומך בו ישירות (Xiaomi, Amazfit, או שעון Wear OS שמציג complication) יכול להציג רמת סוכר, IOB, COB ומצב הלולאה דרך אפליקציה נלווית כמו WatchDrip+ או GlucoDataHandler. האפליקציה מקבלת את הנתונים מהתוסף **אפליקציות נלוות חיצוניות** בטלפון **AAPS** או **AAPSClient** שהשעון מחובר אליו. ראו [אפליקציות נלוות חיצוניות](#watches-external-companion-apps).

## דברים שיש לקחת בחשבון

- יש לקחת בחשבון פער זמן בין המכשיר הראשי לעוקב, בגלל הזמן הדרוש להעלאה ולהורדה, וגם בגלל ש-__AAPS__ בטלפון הראשי מעלה נתונים רק אחרי ריצת הלולאה.
- מהי תוכנית החירום שלכם למקרה שהשליטה מרחוק לא עובדת (_למשל_ בעיות רשת או אובדן חיבור Bluetooth)? חשבו תמיד מה יקרה עם **AAPS** אם לפתע לא תוכלו לשלוח פקודה חדשה. **AAPS** מחליף את הבזאלי, ISF ו-ICR במשאבה בערכי הפרופיל הנוכחי. כאשר עוברים לפרופיל אינסולין חזק יותר, השתמשו רק בהחלפות פרופיל זמניות (_כלומר_ עם משך מוגדר), למקרה שהחיבור מרחוק יופרע. אז המשאבה תחזור לפרופיל המקורי בתום הזמן.
