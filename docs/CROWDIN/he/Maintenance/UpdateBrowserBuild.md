# עדכון בדפדפן (fork)

```{tip}
בניתם את AAPS עם **AAPS Builder**? אין צורך בדף הזה: ראו [עדכון AAPS עם AAPS Builder](#aaps-builder-updates).
```

## בנייה עצמית במקום הורדה

**AAPS** אינו זמין להורדה עקב תקנות הנוגעות למכשור רפואי. בנייה עצמית של האפליקציה לשימוש אישי הינה חוקית אך אסור לתת את האפליקציה לאחרים! לפרטים, ראו את [דף השאלות הנפוצות](../UsefulLinks/FAQ.md).

```{note}
אם ברצונכם לשדרג את **AAPS** באמצעות דפדפן בפעם הראשונה: העתיקו את קובץ הגיבוי של ה-keystore שלכם ל-Google Drive. לאחר מכן פעלו לפי [תהליך בניית **AAPS** בדפדפן](../SettingUpAaps/BrowserBuild.md) במקום מדריך זה. במקום ליצור keystore חדש, יש לבחור את ה-keystore שהעתקתם מהמחשב שלכם.
פעולה זו נדרשת רק בפעם הראשונה. בשדרוגים הבאים תוכלו לפעול לפי מדריך זה.
```

```{tip}
**עוברים ל-AAPS Builder?** [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) היא דרך הבנייה הפשוטה יותר בדפדפן: אין fork לסנכרן, ואת האפליקציה מורידים ישירות מ-GitHub. אין חובה לעבור: המדריך הזה ממשיך לעבוד. אם עוברים, יש קודם לקבל עותק של ה-keystore מה-fork שלכם, כפי שמוסבר ב[מעבר מהבנייה הקודמת בדפדפן](#aaps-builder-from-fork). אחרת הבנייה החדשה לא תוכל לעדכן את AAPS שבטלפון שלכם.
```

## סקירת עדכון לגרסה חדשה של AAPS באמצעות דפדפן

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

אם נתקלים בבעיות, ראו את הדף הנפרד [בנייה בדפדפן: פתרון תקלות](../GettingHelp/BrowserBuildTroubleshooting.md).

### ייצוא ההגדרות שלכם

ייצאו את ההגדרות שלכם מגרסת **AAPS** הקיימת בטלפון שלכם. ייתכן שלא תזדקקו להן, אך עדיף להיערך מראש.

אם אינכם זוכרים כיצד לעשות זאת, ראו את דף [ייצוא & ייבוא הגדרות](ExportImportSettings.md).

(Update-to-new-version-update-your-repo)=
### עדכון מאגר GitHub שלכם

[היכנסו ל-GitHub](https://github.com/login).

1. בחרו Repositories.
2. גללו למטה ובחרו את מאגר AndroidAPS שלכם.

![בחירת מאגר AndroidAPS](../images/update/CI/GitHubUpdate1.png)

3. ודאו שאתם משתמשים בעותק שלכם של AndroidAPS (Forked from nightscout/AndroidAPS)
4. לחצו על Sync Fork כדי לעדכן אותו (מספר הקומיטים שבהם הוא מפגר עשוי להיות שונה מהתמונה)



![סנכרון מאגר AndroidAPS](../images/update/CI/GitHubUpdate2.png)

5. לחצו על Update Branch

![עדכון מאגר AndroidAPS](../images/update/CI/GitHubUpdate3.png)

הערה: אם שיניתם בטעות את העותק שלכם של AndroidAPS, תראו מסך זה. השליכו את כל השינויים (הקומיטים) כדי לחזור לגרסה שפורסמה.

![השלכת שינויים לא רצויים](../images/update/CI/GitHubUpdate4.png)

כעת סנכרנתם (עדכנתם) את העותק שלכם עם הגרסה האחרונה שפורסמה של **AAPS**. כל הכבוד.

![המאגר סונכרן](../images/update/CI/GitHubUpdate5.png)

### הרצת ה-workflow לבניית APK חתום

1. בעותק GitHub שלכם של AndroidAPS, בחרו Actions.
2. הרחיבו את All Workflows.
3. בחרו AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. גללו למטה ולחצו על Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. השאירו את הענף מוגדר ל-master. In **Select AAPS Version**, check that **4.0.1**, the newest version at the top of the list, is selected. אם ה-fork שלכם לא מעודכן, הגרסה שנבחרה מראש היא גרסה ישנה יותר: אם מריצים את תהליך העבודה עם הטופס כפי שהוא נפתח, בונים מחדש את הגרסה הישנה, והאפליקציה לא מתעדכנת. בחרו את ה-[וריאנט](#browserbuild-variant) (fullRelease) ולאחר מכן לחצו על Run workflow.

   ```{note}
   רשימת הגרסאות היא חלק מתהליך העבודה ב-fork שלכם. If **4.0.1** is missing, your fork is not synchronized yet: go back to [Update your GitHub repository](#Update-to-new-version-update-your-repo).
   ```



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. תופיע ההודעה Workflow run was successfully requested. רעננו את הדף בדפדפן ותוכלו לעקוב אחר התקדמות הבנייה. כאשר הפעולה תושלם, פעולת AAPS CI תציג סימן אישור ירוק. בניתם בהצלחה את הגרסה המעודכנת של **AAPS**. משמעות הדבר היא שקובצי ה-apk של Master ושל Wear נשמרים כעת ישירות ב-Google Drive שלכם (כמוצג להלן). ניתן להוריד את ה-apk של AAPSClient מ-Github > nightscout > AndroidAPS [כאן](https://github.com/nightscout/AndroidAPS/releases)


![מעקב אחר ה-workflow](../images/update/CI/GitHubActions4.png)


### התקנת APK של AAPS

1. פתחו את Google Drive שלכם
2. היכנסו לתיקיית AAPS ובחרו את תיקיית הגרסה החדשה. תמצאו בה גם את גרסת הטלפון וגם את גרסת Android Wear.

![מיקום ב-Google Drive](../images/update/CI/GitHubActions5.png)

```{note}
מספטמבר 2026, [אימות מפתחים ב-Android](#android-developer-verification) של Google עלול לחסום התקנה של ה-APK בהקשה על הקובץ, תלוי במדינה שלכם. פתרונות עקיפה בחינם מוסברים בדף ההוא.
```

המשיכו [כאן](#Update-to-new-version-check-aaps-version-on-phone)

(update-browser-build-troubleshooting)=

## פתרון תקלות

אם משהו משתבש, אל תיבהלו.

קחו נשימה!

לאחר מכן יש לבדוק אם הבעיה שלכם כבר מתועדת: ראו [פתרון תקלות ב-AAPS Builder](#aaps-builder-troubleshooting) אם אתם בונים עם **AAPS Builder**, או [בנייה בדפדפן: פתרון תקלות](#aaps-ci-troubleshooting) אחרת.

אם אתם זקוקים לעזרה נוספת, פנו למשתמשי **AAPS** אחרים ב-[Facebook](https://www.facebook.com/groups/AndroidAPSUsers) או ב-[Discord](https://discord.gg/4fQUWHZ4Mw).
