(troubleshooting_androidstudio-troubleshooting-android-studio)=

# פתרון תקלות ב-Android Studio

```{contents} List of common issues
:depth: 2
:local: true
```

(troubleshooting_androidstudio-lost-keystore)=
## אבד ה-keystore
אם איבדתם את ה-keystore או את הסיסמה שלו, apk שחתום באמצעות keystore חדש לא יכול לעדכן את ה-**AAPS** הנוכחי: צריך להסיר את ההתקנה ולהתקין אותו מחדש. ראו [התקנה מחדש של AAPS עם keystore חדש](#reinstall-aaps).

## Gradle Sync failed
סנכרון Gradle עלול להיכשל מסיבות שונות. כאשר מתקבלת הודעה 'gradle sync failed', פתחו את לשונית "Build" (1) בתחתית Android Studio ובדקו איזו הודעת שגיאה (2) מוצגת.

![Gradle נכשל](../images/studioTroubleshooting/07_GradleSyncFailed2.png)

```{contents} Likely reasons for gradle sync failures are:
:depth: 1
:local: true
```

*חשוב*: לאחר שביצעתם את ההוראות לבעיה המסוימת שלכם, עליכם להפעיל שוב את [סנכרון Gradle](#gradle-resync).

(troubleshooting_androidstudio-uncommitted-changes)=
### שינויים שלא נכללו בקומיט (Uncommitted changes)

אם מתקבלת הודעת כשל כמו זו:

![Gradle: שינויים שלא נכללו בקומיט](../images/studioTroubleshooting/02_GradleUncommitedChanges.png)

```
Build file 'C:\Data\50-Android\AndroidAPS\app\build.gradle.kts' line: 243

There are uncommitted changes.
שכפלו שוב את קוד המקור כפי שמתואר בוויקי, ואל תאפשרו עדכון gradle
```

#### שלב 1 - בדקו את התקנת git
  * פתחו את הלשונית Terminal (1) בתחתית Android Studio, העתיקו את הטקסט הבא והדביקו או הקלידו אותו ב-terminal (2).
    ```
    git --version
    ```

    ![גרסת Git ב־Gradle](../images/studioTroubleshooting/03_GitVersion.png)

    הערה: יש רווח ושני מקפים בין Git ל־version!

  * חייבת להתקבל הודעה המציינת איזו גרסת Git מותקנת, כפי שניתן לראות בצילום המסך לעיל. במקרה זה, עברו ל[שלב 2](#troubleshooting-android-studio-check-for-uncommitted-changes).

  * למקרה שתקבלו את ההודעה
    ```
    Git: command not found
    ```
    התקנת Git שלכם בעייתית.

  * [בדקו את התקנת git](#BuildingAaps-steps-for-installing-git)

  * אם אתם עובדים ב-Windows ו-Git הותקן זה עתה, הפעילו מחדש את המחשב כדי ש-Git יהיה זמין בכל המערכת אחרי ההתקנה

  * אם Git מותקן, הפעלתם מחדש את המחשב (ב-Windows), ועדיין Git לא נמצא:

  * חפשו במחשבכם את הקובץ "git.exe".

    רשמו לעצמכם באיזו תיקייה הוא נשמר.

  * עברו אל Environment variables (משתני הסביבה) ב-Windows, בחרו את המשתנה "PATH" ולחצו על Edit. הוסיפו את התיקייה שבה מצאתם את התקנת Git.

  * שמרו וסגרו.

  * הפעילו מחדש את Android Studio.

(troubleshooting-android-studio-check-for-uncommitted-changes)=
#### שלב 2: בדקו אם יש שינויים שלא נכללו בקומיט (uncommitted changes).

  * ב־Android Studio, פתחו את לשונית 'Commit' (1) בצד שמאל. ![לשונית Commit: שינויים שלא נכללו בקומיט](../images/studioTroubleshooting/04_CommitTabWithChanges.png)
  * יופיע "Changes" (בגרסאות ישנות של Android Studio: "Default changeset") (2) או "Unversioned Files" (3):

    * אם מופיע "Changes", כנראה עדכנתם את 'Gradle' או שיניתם בטעות תוכן של קבצים מסוימים.

    * לחצו לחיצה ימנית על "Changes" ובחרו "Rollback…" (1)

      ![לשונית Commit: ביטול שינויים](../images/studioTroubleshooting/05_CommitTabRollback.png)

    * הקבצים נשלפים שוב משרת ה-Git. אם אין שינויים אחרים בלשונית commit, עברו ל[שלב 3](#gradle-resync).

  * אם מופיע "Unversioned Files", ייתכן ששמרתם בטעות קבצים בתיקיית קוד המקור. ייתכן שאלה קבצים חשובים, כגון קובץ ה־keystore שלכם, שיש להעביר למקום אחר. אם אינכם יודעים מהם הקבצים האלה ולא יצרתם אותם בעצמכם, ניתן למחוק אותם.

    * השתמשו בסייר הקבצים הרגיל במחשב כדי להעביר את הקובץ, או לגזור ולהדביק אותו במקום בטוח.

    * חזרו ל־Android Studio ולחצו על הלחצן Refresh (4) בלשונית Commit כדי לוודא שהקובץ אינו נשמר עוד בתיקיית **AAPS**.

      אם אין שינויים אחרים בלשונית Commit, עברו ל[שלב 3](#gradle-resync).


#### שלב 3: סנכרון מחדש של Gradle (שוב)

פעלו לפי ההוראות ב[סנכרון Gradle מחדש](#gradle-resync).

### Git Pull Failed - Please tell me who you are

אם מופיעה הודעה זו, Git דורש שתזדהו.

![הזדהות ב־Git](../images/studioTroubleshooting/164_Git_Identify.png)

פתחו את ה־terminal והקלידו את שתי הפקודות הבאות בזו אחר זו.

```
git config --global user.name "Your name here"
git config --global user.email your.email@here.com
```

יש לכתוב את שמכם בתוך מירכאות.

![תיקון ההזדהות ב־Git](../images/studioTroubleshooting/164_Git_Identify2.png)

(troubleshooting_androidstudio-android-gradle-plugin-requires-java-11-to-run)=

(incompatible-gradle-jvm)=
### Gradle JVM לא תואם

![Gradle JVM לא תואם](../images/studioTroubleshooting/160_InkompatibelAndroidGradleJVM.png)

```
הבנייה שלכם מוגדרת כרגע לשימוש ב־Java 21.0.3 וב־Gradle 8.2 שאינם תואמים.
לא ניתן לסנכרן את הפרויקט.

אנו ממליצים לשדרג ל־Gradle בגרסה 8.9.

גרסת Gradle התואמת המינימלית היא 8.5.

גרסת Gradle JVM התואמת המרבית היא 19.
```

Or:

```
Cause: error: invalid source release: 21
```

אם מתקבלת הודעת השגיאה לעיל, עליכם להוריד גרסת JVM מתאימה לפני שתוכלו לנסות לבנות שוב:

1.  בדקו ב[טבלת הדרישות](#Building-APK-recommended-specification-of-computer-for-building-apk-file) איזו גרסת JVM דרושה לגרסת **AAPS** שאתם בונים, ורשמו אותה.

2. פתחו את תצוגת Gradle בלחיצה על הפיל (1) בצד ימין של Android Studio, פתחו את ההגדרות (2) ובחרו **Gradle Settings** (3):

![פתיחת Gradle Settings](../images/studioTroubleshooting/161_GradleSettings.png)

3.  בשדה **Gradle JDK**, בדקו אם נבחרה הגרסה המתאימה (1). אם לא, לחצו על השדה ובדקו אם היא כבר זמינה ברשימה. הדוגמה הבאה מראה ש־JVM 21 מסומן כ־“jbr-21”. אם מצאתם אותה, פשוט בחרו בה וסיימתם. אם היא לא זמינה, בחרו **Download JDK** (2).


![בחירת Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)

4. בשדה Version (1), בחרו את ה־JDK הדרוש לגרסת **AAPS** שלכם (זה שרשמתם כאשר בדקתם את טבלת הדרישות). בשדה Vendor (2), בחרו יצרן כלשהו. Location (3): אל תשנו. לחצו על **Download** (4).

![בחירת JDK 17](../images/studioTroubleshooting/163_JDKSelection.png)

5.  סגרו את תיבת הדו־שיח **Settings** באמצעות **OK**.
6. כעת עליכם להפעיל מחדש את סנכרון Gradle. פעלו לפי ההוראות ב[סנכרון Gradle מחדש](#gradle-resync).

(incompatible-version-of-android-gradle-plugin)=
### גרסה לא תואמת של תוסף Android Gradle

  אם מתקבלת הודעת השגיאה הבאה

`הפרויקט משתמש בגרסה לא תואמת (AGP x.x.x) של תוסף Android Gradle. הגרסה הנתמכת האחרונה היא AGP x.x.x`

  ![גרסה לא תואמת של תוסף Android Gradle](../images/studioTroubleshooting/15_InkompatibelAndroidGradlePlugin.png)

  אתם משתמשים בגרסה ישנה של Android Studio. בתפריט, עברו ל־Help > Check for updates והתקינו את כל העדכונים שנמצאו עבור Android Studio והתוספים שלו.

(troubleshooting_androidstudio-could-not-resolve-no-cached-version)=
### Could not resolve/No cached version

  ייתכן שתתקבל הודעת שגיאה זו:

![Could not resolve... No cached version](../images/studioTroubleshooting/08_NoCachedVersion.png)

  * בצד ימין, פתחו את הלשונית Gradle (1).

    ודאו שהלחצן המוצג ב-(2) *לא נבחר*.

    ![מצב לא מקוון של Gradle](../images/studioTroubleshooting/10_GradleOfflineMode.png)

  * כעת עליכם להפעיל [סנכרון Gradle מחדש](#gradle-resync)

(troubleshooting_androidstudio-unable-to-start-daemon-process)=
### לא ניתן להפעיל את תהליך daemon

  אם מופיעה הודעת שגיאה כמו זו שלהלן, כנראה אתם משתמשים במערכת Windows 10 של 32 סיביות. מערכת זו אינה נתמכת ב־Android Studio 3.5.1 ומעלה, ולצערנו מפתחי **AAPS** אינם יכולים לעשות דבר בנוגע לכך!

  באינטרנט יש מידע כיצד לקבוע אם מערכת ההפעלה שלכם היא של 32 סיביות או 64 סיביות, למשל [כאן](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d).

  ![צילום מסך Unable to start daemon process](../images/studioTroubleshooting/AndroidStudioWin10_32bitError.png)

(gradle-resync)=
### Gradle Resync

  אם עדיין מופיעה ההודעה שסנכרון Gradle נכשל, בחרו עכשיו בקישור **Try again** (1). ![מצב כשל בסנכרון Gradle](../images/studioTroubleshooting/01_GradleSyncFailed.png)


  אם ההודעה כבר אינה מופיעה, עדיין ניתן להפעיל זאת ידנית:

  * פתחו את הלשונית Gradle (1) בגבול הימני של Android Studio.

    ![טעינה מחדש של Gradle](../images/studioTroubleshooting/06_GradleResyncManually.png)

  * לחצו לחיצה ימנית על AAPS (2)

  * לחצו על "Reload Gradle Project" (3)

## Generate Signed APK generated successfully with 0 build variants

כשאתם יוצרים את ה-apk החתום, ייתכן שתקבלו הודעה שהיצירה הצליחה אבל נוצרו '0 build variants':

![APK נוצר עם 0 וריאנטים של בנייה](../images/studioTroubleshooting/14_BuildWith0Variants.png)

זוהי אזהרה שגויה. בדקו את התיקייה שבחרתם כ־"Destination folder" ליצירה (שלב [יצירת APK חתום](#Building-APK-generate-signed-apk)), ותמצאו בה את ה־apk שנוצר!


## האפליקציה נוצרה עם אזהרות compiler/kotlin

אם הבנייה הושלמה בהצלחה אך מתקבלות אזהרות מהדר או kotlin (המסומנות בסימן קריאה צהוב או כחול), ניתן פשוט להתעלם מהן.

 ![Gradle הסתיים עם אזהרות](../images/studioTroubleshooting/13_BuildWithWarnings.png)

ה־apk נבנה בהצלחה וניתן להעבירו לטלפון!


## AAPS אינו מקבל נתוני CGM

* אם אתם משתמשים באפליקציית Dexcom G6 מתוקנת: האפליקציה הזו מיושנת. השתמשו באפליקציה [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) במקום זאת.

* אם אתם משתמשים ב-xDrip: הגדירו זיהוי מקלט (identify receiver) כמו שמתואר ב[דף הגדרות xDrip](#xdrip-identify-receiver).


## ה-apk לא הותקן

![בטלפון: האפליקציה לא הותקנה](../images/studioTroubleshooting/Update_AppNotInstalled.png)

* ודאו שהעברתם את הקובץ "app-full-release.apk" לטלפון שלכם.
* השגיאה הזו בדרך כלל אומרת שה-apk החדש חתום באמצעות keystore אחר מזה של ה-**AAPS** המותקן. אם ה-keystore הקודם עדיין אצלכם, בחרו בו ובנו שוב. אחרת, ראו [התקנה מחדש של AAPS עם keystore חדש](#reinstall-aaps).
* אם הטלפון מציג את ההודעה "App not installed" (האפליקציה לא הותקנה), בצעו את השלבים הבאים:

1. [ייצאו הגדרות](../Maintenance/ExportImportSettings.md) (בגרסת AAPS שכבר מותקנת בטלפון)
2. הסירו את **AAPS** מהטלפון.
3. הפעילו מצב טיסה וכבו את ה-Bluetooth.
4. התקינו גרסה חדשה ("app-full-release.apk")
5. [ייבוא הגדרות](../Maintenance/ExportImportSettings.md)
6. הפעילו שוב את ה-Bluetooth וכבו את מצב הטיסה

## ה-apk הותקן, אבל זו גרסה ישנה

אם בניתם את האפליקציה בהצלחה, העברתם אותה לטלפון והתקנתם אותה בהצלחה, אבל מספר הגרסה נשאר אותו דבר, ייתכן ששכחתם [לעדכן את העותק המקומי](#Update-to-new-version-update-your-local-copy)

## אף אחת מהאפשרויות לא עזרה

אם אף אחד מהטיפים לעיל לא עזר, ניתן לשקול לבנות את ה־apk מחדש מההתחלה:

1. [ייצאו הגדרות](../Maintenance/ExportImportSettings.md) (בגרסת AAPS שכבר מותקנת בטלפון)

2. הכינו את סיסמת המפתח ואת סיסמת ה־keystore.

    או פשוט להשתמש ב-keystore חדש.

3. בנו את ה־apk מההתחלה כפי שמתואר [כאן](#Building-APK-download-AAPS-code).

4. לאחר שבניתם את ה־apk בהצלחה, מחקו את ה־apk הקיים בטלפון, העבירו את ה־apk החדש לטלפון והתקינו אותו.
5. [ייבאו שוב הגדרות](../Maintenance/ExportImportSettings.md) לשחזור המשימות וההגדרות שלכם.
6. בדקו את הגדרות אופטימיזציית הסוללה והשביתו אותן שוב.

## במקרה הגרוע ביותר

אם האמור לעיל אינו פותר את בעיית הבנייה, ייתכן שתרצו לנסות להסיר את Android Studio לחלוטין ולבנות מחדש מההתחלה.  חלק מהמשתמשים מצאו שהדבר עשוי לפתור את בעיית הבנייה שלהם.  בעת מחיקת Android Studio, אל תמחקו את הגדרות המשתמש של Android, ו**ודאו שאתם מסירים את כל הקבצים המשויכים ל־Android Studio.** אם לא תסירו את Android Studio לחלוטין עם כל הקבצים המוסתרים, ההסרה עלולה לגרום לבעיות חדשות במקום לפתור את הבעיות הקיימות. ניתן למצוא באינטרנט מדריכים להסרה מלאה, למשל

[https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10](https://stackoverflow.com/questions/39953495/how-to-completely-uninstall-android-studio-from-windowsv10).

התקינו את Android Studio מההתחלה כפי שמתואר [כאן](#Building-APK-install-android-studio).
