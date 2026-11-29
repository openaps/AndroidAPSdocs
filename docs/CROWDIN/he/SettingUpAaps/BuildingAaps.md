# בניית AAPS

## בנייה עצמית במקום הורדה

**אפליקציית AAPS (קובץ apk) אינה זמינה להורדה עקב תקנות הנוגעות למכשירים רפואיים. בנייה עצמית של האפליקציה לשימוש אישי הינה חוקית אך אסור לתת את האפליקציה לאחרים!**

לפרטים, ראו את [דף השאלות הנפוצות](../UsefulLinks/FAQ.md).

---

יש שלוש שיטות לבניית אפליקציית AAPS:

### בנייה בדפדפן (מומלץ)

ניתן לבנות את האפליקציה בדפדפן אינטרנט בעזרת GitHub Actions. מטלפון Android, דף ההגדרה של [AAPS Builder](#aaps-builder) מוביל אתכם שלב אחרי שלב, ואתם מתחילים כל בנייה בעצמכם. ממחשב או מ-iPhone אפשר גם לבנות עם fork ולשמור את האפליקציה ב-Google Drive שלכם.

**[פעלו לפי הוראות אלה.](./BrowserBuild.md)**

----

### בנייה ב-Android Studio

ניתן לבנות את האפליקציה במחשב באמצעות Android Studio. בעבר זו הייתה אפשרות הבנייה היחידה. כיום Android Studio משמש בעיקר מפתחים השוקלים לבצע שינויים בקוד.

**[פעלו לפי הוראות אלה.](./ComputerBuild.md)**

----

### בנייה משורת הפקודה

אפשרות זו מיועדת למי שמעדיפים לבנות את AAPS בשורת פקודה מקומית, בלי להתקין Android Studio.

**[פעלו לפי הוראות אלה.](./CLIBuild.md)**

----

(building-aaps-troubleshooting)=
## אם הבנייה נכשלת

לכל שיטת בנייה יש חלק משלה לפתרון תקלות:

* **AAPS Builder**: [פתרון תקלות ב-AAPS Builder](#aaps-builder-troubleshooting)
* **בנייה בדפדפן** ממחשב או מ-iPhone: [בנייה בדפדפן: פתרון תקלות](#aaps-ci-troubleshooting)
* **Android Studio**: [פתרון תקלות ב-Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)

איבדתם את ה-keystore או את הסיסמה שלו? ראו [התקנה מחדש של AAPS עם keystore חדש](#reinstall-aaps).

אם האפליקציה נבנתה אבל לא מותקנת בטלפון, ראו [העברה והתקנה של AAPS](TransferringAndInstallingAaps.md).

אם הבעיה שלכם לא מופיעה כאן, ראו [איפה אפשר לקבל עזרה](../GettingHelp/WhereCanIGetHelp.md).
