# עדכון באמצעות Android Studio

## בנייה עצמית במקום הורדה

**AAPS** אינו זמין להורדה עקב תקנות הנוגעות למכשור רפואי. בנייה עצמית של האפליקציה לשימוש אישי הינה חוקית אך אסור לתת את האפליקציה לאחרים! לפרטים, ראו את [דף השאלות הנפוצות](../UsefulLinks/FAQ.md).

```{note}
אם ברצונכם לבנות את **AAPS** במחשב חדש: העתיקו את קובץ הגיבוי של ה-keystore שלכם למחשב החדש. לאחר מכן פעלו לפי [תהליך הבנייה הראשונית של **AAPS**](../SettingUpAaps/BuildingAaps.md) במקום מדריך זה. ההבדל היחיד הוא שבמקום ליצור keystore חדש, ניתן לבחור את ה-keystore שהעתקתם למחשב החדש.
```

## סקירת עדכון לגרסה חדשה של AAPS באמצעות Android Studio

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

אם נתקלים בבעיות, ראו את הדף הנפרד [פתרון תקלות ב-Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

### ייצוא ההגדרות שלכם

ייצאו את ההגדרות שלכם מגרסת **AAPS** הקיימת בטלפון שלכם. ייתכן שלא תזדקקו להן, אך עדיף להיערך מראש.

אם אינכם זוכרים כיצד לעשות זאת, ראו את דף [ייצוא & ייבוא הגדרות](ExportImportSettings.md).

### בדיקת גרסת Android Studio שלכם

הגרסה המינימלית הדרושה מתוארת ב[הוראות הבנייה](#Building-APK-recommended-specification-of-computer-for-building-apk-file). אם הגרסה שלכם ישנה יותר, [עדכנו תחילה את Android Studio](#Building-APK-install-android-studio)!

(Update-to-new-version-update-your-local-copy)=
### עדכון העותק המקומי שלכם

* פתחו את פרויקט AAPS הקיים שלכם ב-Android Studio. ייתכן שתצטרכו לבחור את הפרויקט שלכם. לחצו (לחיצה כפולה) על פרויקט AAPS.

  ![Android Studio - בחירת פרויקט](../images/update/01_ProjectSelection.png)

* בשורת התפריטים של Android Studio, בחרו Git -> Fetch

   ![תפריט Android Studio - Git - Fetch](../images/update/02_GitFetch.png)

* בפינה הימנית התחתונה תופיע הודעה ש-Fetch הצליח.

   ![תפריט Android Studio - Git - Fetch הצליח](../images/update/03_GitFetchSuccessful.png)

* כעת בחרו בשורת התפריטים Git -> Pull

   ![תפריט Android Studio - Git - Pull](../images/update/04_GitPull.png)

* השאירו את כל האפשרויות כפי שהן (origin/master) ובחרו Pull

   ![Android Studio - תיבת הדו-שיח Git - Pull](../images/update/05_GitPullOptions.png)

* המתינו בזמן ההורדה. מידע על התקדמותה יופיע בשורה התחתונה. לאחר סיום הפעולה תופיע הודעת הצלחה.

  ```{note}
  הקבצים שעודכנו עשויים להיות שונים! זה לא מעיד על בעיה.
  ```

   ![Android Studio - Pull הצליח](../images/update/06_GitPullSuccess.png)

* Gradle Sync יפעל כדי להוריד מספר תלויות. המתינו עד לסיום.

  ![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

### בדיקת גרסת JVM

בדיקה זו רלוונטית במיוחד אם כבר בניתם גרסה קודמת של **AAPS** באותו מחשב.

בדקו ב[הוראות הבנייה](#Building-APK-recommended-specification-of-computer-for-building-apk-file) את גרסת JVM הדרושה, התואמת לגרסת **AAPS** שאתם בונים כעת. לאחר מכן פעלו לפי השלבים המתוארים ב-[Gradle JVM לא תואם](#incompatible-gradle-jvm) כדי לוודא שאתם משתמשים כרגע בגרסה הנכונה.

(Update-to-new-version-build-the-signed-apk)=
### בניית APK חתום

קוד המקור שלכם הוא כעת הגרסה הנוכחית שפורסמה, וכל הדרישות המקדימות נבדקו. כעת בנו את ה-apk החתום כמתואר ב[סעיף בניית apk חתום](#Building-APK-generate-signed-apk).

(Update-to-new-version-transfer-and-install)=

### העברה והתקנה של ה-apk
יש להעביר את ה-apk לטלפון שלכם כדי שתוכלו להתקין אותו.

```{note}
אם השלמתם את הבנייה עם אותו keystore קיים ב-Android Studio, אין צורך להסיר את האפליקציה הקיימת בטלפון שלכם. בעת התקנת ה-apk, פעלו לפי ההנחיות להתקנת עדכונים.
במקרים אחרים, כגון יצירת keystore חדש ב-Android Studio עבור ה-apk החתום שלכם, תצטרכו למחוק את האפליקציה הישנה לפני התקנת ה-apk. **ודאו שייצאתם את ההגדרות שלכם!**
```

ראו את ההוראות ל[העברה והתקנה של AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md). במקומות שבהם [אימות מפתחים ב-Android](#android-developer-verification) של Google נאכף (החל מספטמבר 2026, בהתאם למדינה שלכם), יש להתקין באמצעות [ADB](#android-developer-verification-adb) במקום להקיש על קובץ ה-APK.

המשיכו [כאן](#Update-to-new-version-check-aaps-version-on-phone).

(update-computer-build-troubleshooting)=

## פתרון תקלות

אם משהו משתבש, אל תיבהלו.

קחו נשימה!

לאחר מכן בדקו בדף הנפרד [פתרון תקלות ב-Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md) אם הבעיה שלכם כבר מתועדת.

אם אתם זקוקים לעזרה נוספת, פנו למשתמשי **AAPS** אחרים ב-[Facebook](https://www.facebook.com/groups/AndroidAPSUsers) או ב-[Discord](https://discord.gg/4fQUWHZ4Mw).