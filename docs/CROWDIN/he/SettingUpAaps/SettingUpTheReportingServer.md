# הגדרת שרת הדיווח

כיום זמינים שני שרתי דיווח לשימוש עם **AAPS**:

- [Nightscout](https://nightscout.github.io/)
- [Tidepool](https://www.tidepool.org/)

![שרתי דיווח](../images/Building-the-App/ReportingServer.png)

אנו ממליצים להשתמש ב-Nightscout.

(SettingUpTheReportingServer-nightscout)=
## Nightscout

Nightscout הוא אפליקציית אינטרנט שיכולה לתעד ולהציג את נתוני ה-CGM ואת נתוני **AAPS** שלכם, ולהפיק דוחות. זוהי פלטפורמה חזקה שמשולבת ב־**AAPS** כבר שנים רבות. היא מאפשרת למשתמשים ולמטפלים לעקוב אחר נתוני הסוכרת של המטופל כמעט בזמן אמת (ייתכן שיחלפו שניות מעטות בלבד בין קבלת הנתונים להצגתם, אם קיים חיבור אינטרנט מספק בין כל הרכיבים המעורבים). Nightscout גם מעביר את הפקודות מרחוק שמטפלים שולחים ל-**AAPS** מ-**AAPSClient** (ראו [שליטה בין מכשיר ראשי ↔ מכשיר לקוח](#client-master-control)).

Nightscout מסופק כתוכנה בקוד פתוח. כל אחד יכול ליצור ולהפעיל שרת Nightscout באמצעות שירותים חינמיים או בתשלום.

מידע נוסף זמין ב[אתר פרויקט Nightscout](http://nightscout.github.io/).

### אפשרות 1 - הקמת שרת Nightscout בעצמכם

יצירת שרת הדיווח Nightscout שלכם עשויה לדרוש יישום רשת אחד או יותר, שידרשו תחזוקה. כדי לשמור על שירות חינמי לחלוטין, ייתכן שתצטרכו להעביר את אתר Nightscout ואת הנתונים שלכם אם וכאשר ספקים יבטלו את המסלול החינמי.

תיאור של הגדרת Nightscout, עם היתרונות והחסרונות של אפשרויות ההפעלה השונות, כולל הערכת עלויות, זמין [כאן](https://nightscout.github.io/nightscout/new_user/#free-diy).

### אפשרות 2 - תשלום עבור שירות אירוח Nightscout

קיימות גם אפשרויות אצל ספקי שירות שונים המארחים עבורכם את Nightscout תמורת תשלום חודשי. העלויות סבירות, והיתרון של שירות אירוח הוא שאין צורך בידע במחשוב או בתשתית תפעולית.


משתמשי Nightscout קיימים יכולים לבחון מחדש מעת לעת היכן וכיצד שרת Nightscout שלהם מתארח, ולעבור לאפשרות אחרת אם היא נעשית מתאימה יותר.

כמה שירותי אירוח של Nightscout מופיעים [כאן](https://nightscout.github.io/nightscout/new_user/#vendors-comparison-table).

### הגדרות נוספות של Nightscout

לאחר שמופע Nightscout שלכם פועל, ראו את [דף הגדרת Nightscout](../SettingUpAaps/Nightscout.md) לשיקולים נוספים.

(SettingUpTheReportingServer-tidepool)=
## Tidepool

Tidepool זמין ב־**AAPS** החל מגרסה 3.2, שיצאה בסוף 2023.

```{admonition} Tidepool with **AAPS** is only for reporting
:class: danger
כאשר משתמשים ב-**AAPS**, יש עיכוב של שלוש שעות בין קבלת הנתונים לבין הצגתם בדוחות. לכן Tidepool אינו מתאים לשיתוף מידע בזמן אמת עם מטפלים.  
מצד שני, Tidepool יכול להיות פתרון מצוין לשיתוף דוחות עם האנדוקרינולוג של המטופל, אם Nightscout אינו פתרון מקובל.  
```

Tidepool הוא פרויקט [קוד פתוח](https://github.com/tidepool-org). הוא מציע ניהול חשבון ללא תשלום בשרתי Tidepool.

מידע נוסף על הגדרת Tidepool עם AAPS זמין [כאן](../SettingUpAaps/Tidepool.md).

```{admonition} **AAPS** has the uploader for Tidepool integrated
:class: note
**אין** צורך להשתמש באפליקציית ההעלאה של Tidepool: **AAPS** יעלה עבורכם את ערכי הסוכר בדם, הטיפולים והבזאלי. נדרש רק חשבון אישי ב־Tidepool. אל תעלו את הנתונים שלכם באמצעות כלי ההעלאה הנפרד של Tidepool, מכיוון שהדבר יגרום לערכים כפולים.  
```

## השלב הבא

לאחר הגדרת שרת הדיווח, ניתן להגדיר את **AAPS** בטלפון בעזרת [אשף ההתקנה](./SetupWizard.md), שגם יקשר את **AAPS** לשרת הדיווח שלכם.