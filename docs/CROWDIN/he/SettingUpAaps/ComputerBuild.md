<!-- Android Studio Build, FKA Computer Build. Preserve filenames to avoid breaking URLs. -->

# בנייה ב-Android Studio

זוהי השיטה המסורתית לבניית אפליקציית AAPS.

ניתן לבנות את האפליקציה גם בלי מחשב, בשיטת [בנייה בדפדפן](./BrowserBuild.md).

## בנייה עצמית במקום הורדה

**אפליקציית AAPS (קובץ apk) אינה זמינה להורדה עקב תקנות הנוגעות למכשירים רפואיים. בנייה עצמית של האפליקציה לשימוש אישי הינה חוקית אך אסור לתת את האפליקציה לאחרים!**

לפרטים, ראו את [דף השאלות הנפוצות](../UsefulLinks/FAQ.md).

---

(Building-APK-recommended-specification-of-computer-for-building-apk-file)=
## מפרט מחשב ותוכנה לבניית AAPS

* ייתכן שתידרש גרסה מסוימת של **[Android Studio](https://developer.android.com/studio/)** לבניית ה-apk. ראו את הטבלה שלהלן:

| AAPS Version            | גרסת<br/>Android Studio<br/>מועדפת | גרסת<br/>Android Studio<br/>חלופית | Gradle | JVM |
| ----------------------- | ---------------------------------------------- | ---------------------------------------------- | ------ |:--- |
| 2.6.2                   | 3.6.1                                          |                                                | 5.6.4  | 11  |
| 2.8.2.1                 | 4.1.1                                          |                                                | 6.1.1  | 13  |
| [3.1.0.3](#version3100) | 2020.3.1                                       | נבדק עד Quail 4                                | 7.3.3  | 17  |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                            | נבדק עד Quail 4                                | 8.2    | 17  |
| [3.3.1.3](#version3300) | Ladybug Feature Drop (2024.2.2)                | נבדק עד Quail 4                                | 8.10   | 21  |
| [3.3.2](#version3300)   | Meerkat (2024.3.1)                             | נבדק עד Quail 4                                | 8.11.1 | 21  |
| [3.3.2.1](#version3321) | Narwhal (2025.1.2)                             | נבדק עד Quail 4                                | 8.13   | 21  |
| [3.4.2.6](#version3426) | Panda 2 (2025.3.2)                             | נבדק עד Quail 4                                | 9      | 21  |
| [4.0.0](#version400)    | Rabbit 2 (2026.2.2)                            | Rabbit 2 (2026.2.2)                            | 9.8    | 21  |
| [4.0.1](#version401)    | Rabbit 2 (2026.2.2)                            | העדכנית ביותר                                  | 9.9    | 21  |

ה"גרסה המועדפת" מגיעה עם גרסת JVM המתאימה. הגרסה המועדפת היא גם הגרסה המינימלית שניתן להשתמש בה לבניית **AAPS**. **לא** תוכלו לבנות בגרסה ישנה מהגרסה ה"מועדפת". בשימוש בגרסה אחרת, ייתכן שתיתקלו בבעיות הקשורות לגרסת JVM. ראו את הדף [פתרון תקלות ב-Android Studio](#troubleshooting_androidstudio-uncommitted-changes) לעזרה בפתרון הבעיות האלה. אם גרסת Android Studio הנוכחית שלכם אינה מופיעה בטבלה, יש לעדכן אותה תחילה.

גרסת Gradle קשורה לקוד המקור. תמיד תקבלו את גרסת Gradle הנכונה בעת הורדת קוד המקור או עדכונו. היא מוזכרת כאן לעיון בלבד, ואין צורך לבצע פעולה לגביה.

* [מערכות Windows של 32 סיביות](#troubleshooting_androidstudio-unable-to-start-daemon-process) אינן נתמכות על ידי Android Studio. זכרו ש-**מעבד של 64 סיביות ומערכת הפעלה של 64 סיביות הם תנאי חובה.** אם המערכת שלכם אינה עומדת בתנאי זה, עליכם להחליף את החומרה או התוכנה הרלוונטיות, או את המערכת כולה.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">מערכת הפעלה (64 סיביות בלבד)</th>
    <td class="tg-baqh">Windows 10 ומעלה</td>
    <td class="tg-baqh">macOS 12 ומעלה</td>
    <td class="tg-baqh">כל הפצת Linux שתומכת ב-Gnome, KDE או Unity DE;&nbsp;&nbsp;GNU C Library (glibc) 2.31 ומעלה</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">מעבד (64 סיביות בלבד)</th>
    <td class="tg-baqh">מעבד x86_64 משנת 2017 ואילך (Intel Core i5 דור 8, AMD Ryzen, או חדש יותר) עם <a href="https://developer.android.com/studio/install" target="_blank" rel="noopener noreferrer">תמיכה בווירטואליזציה</a> (Intel VT-x או AMD-V) מופעלת ב-BIOS</td>
    <td class="tg-baqh">Apple Silicon (M1 ומעלה), או Intel Core דור 6 ומעלה (התמיכה במחשבי Mac עם Intel מופסקת בהדרגה)</td>
    <td class="tg-baqh">מעבד x86_64 משנת 2017 ואילך (Intel Core i5 דור 8, AMD Ryzen, או חדש יותר) עם תמיכה בווירטואליזציה (Intel VT-x או AMD-V) מופעלת ב-BIOS</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">RAM</th>
    <td class="tg-baqh" colspan="3"><p align="center">16GB או יותר (8GB הוא המינימום המוחלט עבור Android Studio לבדו, מומלץ 32GB)</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">כונן</th>
    <td class="tg-baqh" colspan="3"><p align="center">לפחות 32GB של מקום פנוי. SSD is recommended.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Resolution</th>
    <td class="tg-baqh" colspan="3"><p align="center">1280 x 800 לפחות (מומלץ 1920 x 1080)<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Broadband</td>
  </tr>
</tbody>
</table>

**מומלץ מאוד (אך לא חובה) להשתמש ב-SSD (כונן מצב מוצק) במקום HDD (כונן קשיח), מכיוון שכך בניית קובץ ה-apk של AAPS תימשך פחות זמן.** עדיין ניתן להשתמש ב-HDD לבניית קובץ ה-apk של **AAPS**. אם תעשו זאת, תהליך הבנייה עשוי להימשך זמן רב, אך לאחר שהתחיל ניתן להשאירו פועל ללא השגחה.

## עזרה ותמיכה במהלך הבנייה

אם נתקלים בקשיים בתהליך בניית אפליקציית **AAPS**, יש סעיף ייעודי של [**פתרון תקלות ב-Android Studio**](../GettingHelp/TroubleshootingAndroidStudio.md). עיינו בו תחילה.

אם לדעתכם משהו בהוראות הבנייה שגוי, חסר או מבלבל, או שאתם עדיין מתקשים, פנו לקבוצת משתמשי **AAPS** ב-[Facebook](https://www.facebook.com/groups/AndroidAPSUsers) או ב-[Discord](https://discord.gg/4fQUWHZ4Mw). אם ברצונכם לשנות משהו בעצמכם (עדכון צילומי מסך _וכדומה_), הגישו [בקשת משיכה (PR)](../SupportingAaps/HowToEditTheDocs.md).

## מדריך שלב אחר שלב לבניית יישום AAPS

```{admonition} WARNING
:class: warning
אם בניתם את AAPS בעבר, אין צורך לבצע שוב את כל השלבים הבאים.
עברו ישירות ל[מדריך העדכון](../Maintenance/UpdateToNewVersion.md)!
```

```{contents} The overall steps for building the **AAPS** apk file
:depth: 1
:local: true
```

במדריך זה תמצאו צילומי מסך _לדוגמה_ של בניית קובץ apk של **AAPS**. מכיוון ש־**Android Studio**, התוכנה שבה אנו משתמשים לבניית ה־apk של **AAPS**, מתעדכנת בקביעות, ייתכן שצילומי המסך האלה אינם זהים להתקנה שלכם, אך עדיין אמור להיות אפשר לעקוב אחריהם.

מכיוון ש-**Android Studio** פועל ב-Windows, ב-Mac OS X וב-Linux, ייתכנו גם הבדלים קטנים בשלבים בין המערכות השונות.

(install-git-if-you-dont-have-it)=
### התקנת Git

```{admonition} Why Git? 
:class: dropdown

Git מוכר כ־“_מערכת בקרת גרסאות_” (VCS).\
Git הוא תוכנה המאפשרת לעקוב אחר שינויים בקוד ולשתף פעולה עם אחרים. תשתמשו ב־Git להעתקת קוד המקור של **AAPS** מאתר GitHub למחשב המקומי שלכם. לאחר מכן תשתמשו ב-Android Studio במחשב כדי לבנות את אפליקציית **AAPS** (apk). 
```

(BuildingAaps-steps-for-installing-git)=
#### שלבי התקנת Git

1.  בדקו ש־**Git** אינו כבר מותקן אצלכם. ניתן לעשות זאת בהקלדת “git” בסרגל החיפוש של Windows. אם אתם רואים **“Git bash”** או צורה אחרת של Git, הוא כבר מותקן ותוכלו לעבור ישירות ל[התקנת Android Studio](#Building-APK-install-android-studio):


![Git_installed](../images/Building-the-App/001_check_git_installed.png)

2. אם Git אינו מותקן אצלכם, הורידו והתקינו את הגרסה העדכנית ביותר למערכת שלכם מסעיף "Download" [**כאן**](https://git-scm.com/downloads). כל גרסת Git עדכנית אמורה לפעול; בחרו את הגרסה המתאימה למערכת שלכם: Mac, Windows או Linux.

**הערה למשתמשי Mac:** דף Git ידריך אתכם גם להתקין תוכנה נוספת בשם "homebrew" שתסייע בהתקנה. אם אתם מתקינים Git באמצעות homebrew, אין צורך לשנות העדפות כלשהן.

(Make_a_note_of_Git_path)=

* במהלך ההתקנה, כאשר תתבקשו לבצע "select destination location", רשמו _היכן_ Git מותקן ("**נתיב ההתקנה**"). תצטרכו לבדוק אותו בשלב הבא. הוא ייראה בערך כך: "C:\Program Files\Git\cmd\git.exe"

*  בשלבים השונים של התקנת Git, פשוט אשרו את כל אפשרויות ברירת המחדל.

*  אם לאחר ההתקנה שכחתם לרשום היכן Git הותקן, תוכלו למצוא זאת כך: הקלידו "git" בסרגל החיפוש במחשב, לחצו לחיצה ימנית על "Git bash", בחרו "open file location" והעבירו את העכבר מעל סמל "Git bash" כדי לחשוף את מיקום ההתקנה.

* הפעילו מחדש את המחשב לפני השלב הבא.

(Building-APK-install-android-studio)=
### התקנת Android Studio

- **עליכם להיות מחוברים לאינטרנט לאורך כל השלבים הבאים, מכיוון ש־Android Studio מוריד כמה עדכונים**

```{admonition} What is Android Studio?
:class: dropdown
Android Studio הוא תוכנה שפועלת במחשב שלכם. הוא מאפשר להוריד קוד מקור מהאינטרנט (באמצעות Git) ולבנות אפליקציות לטלפון חכם (ולשעון חכם). לא ניתן "לקלקל" גרסה נוכחית של **AAPS** שמפעילה לולאה בטלפון חכם באמצעות בניית אפליקציה חדשה או מעודכנת במחשב עם Android Studio. אלה תהליכים נפרדים לחלוטין. 
```

אחד הדברים החשובים ביותר בהתקנת Android Studio הוא **להתאזר בסבלנות!** במהלך ההתקנה וההגדרה, Android Studio מוריד דברים רבים, והדבר ייקח זמן.

```{admonition} Different UI
:class: warning
הערה חשובה: Android Studio שינה את הממשק שלו בגרסאות האחרונות. המדריך הזה מציג את השלבים עם *הממשק החדש*. צילומי המסך צולמו עם "Ladybug", ולכן גרסאות חדשות יותר עשויות להיראות מעט שונה. אם אתם עדיין משתמשים בממשק הישן, ייתכן שתרצו להעביר תחילה את Android Studio לממשק החדש לפי [ההוראות האלה](#computerbuild-NewUI).
```

גרסת Android Studio חשובה מאוד. ראו את [ההוראות לעיל](#Building-APK-recommended-specification-of-computer-for-building-apk-file) לבחירת הגרסה המתאימה של Android Studio.

הורידו את [הגרסה הנוכחית של Android Studio](https://developer.android.com/studio) או גרסה ישנה יותר מה־[**Archives**](https://developer.android.com/studio/archive), ואשרו את הסכמי ההורדה.

![DownloadAndroidStudio](../images/Building-the-App/010_DownloadLadybug.png)

לאחר סיום ההורדה, הפעילו את היישום שהורדתם כדי להתקינו במחשב. ייתכן שתצטרכו לאשר כמה אזהרות של Windows לגבי יישומים שהורדו!

התקינו את Android Studio באמצעות לחיצה על "Next", כפי שמוצג בצילומי המסך הבאים. **אין** צורך לשנות שום הגדרה!

![Welcome_to_Android_Studio_Setup](../images/Building-the-App/011_InstallLadybug.png)

אם רוצים לחסוך מקום בכונן הקשיח, אפשר לבטל את הסימון של Android Virtual Device: הוא לא משמש לבניית **AAPS**.

![Choose_components](../images/Building-the-App/012_InstallLadybug.png)

![Configuration_Settings](../images/Building-the-App/013_InstallLadybug.png)

כעת לחצו על "Install":

![Choose_start_Menu_Folder](../images/Building-the-App/014_InstallLadybug.png)

לאחר הסיום, לחצו על "Next"

![Installation_Complete](../images/Building-the-App/015_InstallLadybug.png)

בשלב האחרון, לחצו על "Finish" כדי להפעיל את Android Studio בפעם הראשונה.

![Completing_Android_Studio_Setup](../images/Building-the-App/016_InstallLadybug.png)

תישאלו אם ברצונכם לעזור לשפר את Android Studio. בחרו באפשרות המועדפת עליכם; היא לא תשפיע על השלבים הבאים.

![Help_improve_Android_Studio](../images/Building-the-App/020_ImproveAS.png)

מסך הפתיחה מקבל את פניכם בהתקנת Android Studio. לחצו על "Next".

![Welcome](../images/Building-the-App/022_WelcomeAndroidStudioInstallation.png)

בחרו "Standard" כסוג ההתקנה.

![Install_Type](../images/Building-the-App/023_DefaultInstallation.png)

אשרו את ההגדרות באמצעות לחיצה נוספת על "Next".

![Verify_Settings](../images/Building-the-App/024_DefaultInstallation.png)

כעת עליכם לאשר את הסכמי הרישיון. בצד שמאל יש שני סעיפים (1 + 3); בחרו בהם בזה אחר זה, ועבור כל אחד בחרו "Accept" (2 + 4) בצד ימין.

לאחר מכן ניתן ללחוץ על הלחצן "Finish" (5).

![License_Agreement](../images/Building-the-App/025_LicenseAgreement.png)

כעת יורדו ויותקנו כמה חבילות Android. המתינו בסבלנות.

לאחר הסיום יופיע המסך הבא, שבו תוכלו לבחור שוב "Finish".

![Downloading_Components](../images/Building-the-App/026_DownloadFinished.png)

כעת תראו את מסך הפתיחה של Android Studio.

![Welcome_to_Android_Studio](../images/Building-the-App/031_WelcomeAndroidStudio.png)


(Building-APK-download-AAPS-code)=
### הורדת קוד AAPS

```{admonition} Why can it take a long time to download the AAPS code?
:class: dropdown

בהורדה הראשונה של **AAPS**, Android Studio יתחבר דרך האינטרנט לאתר Github כדי להוריד את קוד המקור של **AAPS**. הדבר אמור להימשך כ־1 דקה. 

לאחר מכן, Android Studio ישתמש ב־**Gradle** (כלי פיתוח לאפליקציות Android) כדי לזהות רכיבים נוספים שנדרשים לבניית הפריטים האלה במחשב שלכם. 
```

במסך הפתיחה של Android Studio, ודאו ש־"**Projects**" (1) מודגש משמאל.

לאחר מכן לחצו על "**Clone Repository**" (2) מימין:

![Get_from_VCS](../images/Building-the-App/032_GetVCS.png)

כעת נציין ל-Android Studio מהיכן לקבל את הקוד:

![Get from Version Control](../images/Building-the-App/033_CloneGit.png)

* בצד שמאל (1), האפשרות "Repository URL" אמורה להיות מסומנת (כברירת מחדל).
* "Git" אמור להיות מסומן (כברירת מחדל) כמערכת בקרת הגרסאות (2).
* כעת העתיקו כתובת URL זו:
    ```
    https://github.com/nightscout/AndroidAPS.git
    ```
    והדביקו אותה בתיבת הטקסט URL (3).

* בדקו שתיקיית ברירת המחדל לשמירת הקוד המשוכפל אינה כבר קיימת במחשב שלכם (4). ניתן לשנות לתיקייה אחרת, אך זכרו היכן שמרתם אותה!
* כעת לחצו על הלחצן "Clone" (5).

```{admonition} INFORMATION
:class: note
רשמו לעצמכם את התיקייה. שם קוד המקור שלכם נשמר!
```

כעת תראו מסך המציין שהמאגר משוכפל:

![cloning_repository](../images/Building-the-App/034_CloningProgress.png)

בשלב מסוים Android Studio ייסגר ויופעל מחדש. ייתכן שתישאלו אם אתם נותנים אמון בפרויקט. לחצו על "Trust project":

  ![מתן אמון בפרויקט](../images/Building-the-App/035_TrustProject.png)


למשתמשי Windows בלבד: אם חומת האש מבקשת הרשאה, אפשרו גישה:

 ![הרשאת חומת אש ל־java](../images/Building-the-App/AndroidStudio361_18.png)

לאחר שכפול מוצלח של המאגר, Android Studio יפתח את הפרויקט המשוכפל.

(computerbuild-NewUI)=
```{admonition} New UI
:class: note
Android Studio שינה לאחרונה את הממשק שלו. התקנות חדשות של Android Studio משתמשות בממשק החדש כברירת מחדל!

רק אם Android Studio שלכם נראה שונה, ייתכן שתצטרכו לעבור לממשק החדש:
לחצו על תפריט ההמבורגר בחלק השמאלי העליון, ואז בחרו **Settings** (או **Preferences** במחשבי Apple).
ב-**Appearance & Behavior**, עברו ל-**New UI** וסמנו את **Enable new UI**. לאחר מכן הפעילו מחדש את Android Studio כדי להתחיל להשתמש בו.

אם אינכם מוצאים את האפשרות **New UI**, אל דאגה: אתם כבר משתמשים בה!
```


לאחר פתיחת Android Studio, המתינו בסבלנות (הדבר עשוי להימשך כמה דקות), ובפרט **אל** תעדכנו את הפרויקט כפי שמוצע בחלון הקופץ.

Android Studio יתחיל אוטומטית "Gradle project sync", שיימשך כמה דקות. ניתן לראות שהוא עדיין פועל:

![AS_download_dependencies](../images/Building-the-App/036_GradleSyncing.png)

```{admonition} NEVER UPDATE GRADLE!
:class: warning

Android Studio עשוי להמליץ לעדכן את מערכת gradle. **לעולם אל תעדכנו את gradle!** הדבר יגרום לקשיים.
```

רק במחשבי windows: ייתכן שתקבלו הודעה על כך ש־windows defender פועל. לחצו על **Automatically** ואשרו, וכך הבנייה תתבצע מהר יותר!

![Windows Defender](../images/Building-the-App/037_WindowsDefender.png)


ניתן להשאיר את סנכרון gradle פועל ולהמשיך כבר לשלבים הבאים.

(Building-APK-set-git-path-in-preferences)=
### הגדרת נתיב Git בהעדפות Android Studio

כעת נגדיר ל־Android studio היכן למצוא את Git שהתקנתם [קודם](#install-git-if-you-dont-have-it).

* למשתמשי Windows בלבד: ודאו שהפעלתם מחדש את המחשב לאחר [התקנת Git](#install-git-if-you-dont-have-it). אם לא, הפעילו מחדש כעת ופתחו שוב את Android Studio

בפינה השמאלית העליונה של **Android Studio**, פתחו את תפריט ההמבורגר ועברו ל־**File** > **Settings** (ב־Windows), או ל־**Android Studio** > **Preferences** (ב־Mac). כך ייפתח החלון הבא. לחצו כדי להרחיב את הרשימה הנפתחת **Version Control** (1) ובחרו **Git** (2)

![Version_control_Git](../images/Building-the-App/038_SettingsGit.png)

בדקו אם **Android Studio** יכול לאתר אוטומטית את **Path to Git executable** הנכון בלחיצה על הלחצן "Test" (1):

![קובץ ההפעלה של Git](../images/Building-the-App/039_GitTest.png)


אם ההגדרה האוטומטית הצליחה, גרסת **Git** הנוכחית שלכם תוצג לצד הנתיב.

   ![Git_version_displayed](../images/Building-the-App/039_GitTestSuccess.png)


אם **git.exe** לא נמצא אוטומטית, או שלחיצה על "Test" מסתיימת בשגיאה, אפשר לבחור באחת מהדרכים:
* להזין ידנית את הנתיב ששמרתם [קודם](#BuildingAaps-steps-for-installing-git), או
* ללחוץ על סמל התיקייה (1) ולנווט ידנית לתיקייה שבה **git.exe** הותקן [קודם](#BuildingAaps-steps-for-installing-git)
* אמתו את ההגדרות שלכם באמצעות הלחצן **Test**!

  ![Git לא נמצא](../images/Building-the-App/039_GitTestError.png)

(Building-APK-generate-signed-apk)=
### בניית APK "חתום" של AAPS

```{admonition} Why does the AAPS app need to be "signed"?
:class: dropdown

Android דורש שכל אפליקציה תהיה _חתומה_, כדי להבטיח שניתן יהיה לעדכן אותה בהמשך רק מאותו מקור מהימן שהפיץ את האפליקציה המקורית. למידע נוסף בנושא, עברו ל[קישור הזה](https://developer.android.com/studio/publish/app-signing.html#generate-key). 

למטרות שלנו, המשמעות היא פשוט שיוצרים קובץ חתימה, או קובץ "keystore", ומשתמשים בו בעת בניית אפליקציית **AAPS**.
```


**חשוב: ודאו שסנכרון gradle הסתיים בהצלחה לפני שממשיכים!**


לחצו על תפריט ההמבורגר בצד שמאל למעלה כדי לפתוח את שורת התפריטים. בחרו **Build** (1), ואז בחרו **Generate Signed App Bundle / APK** (2)

![בניית apk](../images/Building-the-App/040_GenerateSignedAPK.png)

לחצו על "APK" (1) במקום "Android App Bundle" ולאחר מכן לחצו "Next" (2):

![APK במקום bundle](../images/Building-the-App/041_APK.png)

במסך הבא, ודאו ש-"Module" מוגדר ל-"AndroidAPS.app" (1). החלק שלפני ".app" הוא שם התיקייה שאליה שכפלתם את הקוד.

(Building-APK-wearapk)=
```{admonition} INFORMATION!
:class: note
אם רוצים ליצור את ה-apk לשעון, יש לבחור עכשיו AndroidAPS.wear!
```
![Create_key_store](../images/Building-the-App/042_CreateNewKey.png)

לחצו על "Create new..." (2) כדי להתחיל ליצור את ה-keystore שלכם.

```{admonition} INFORMATION!
:class: note
צריך ליצור את ה-keystore רק פעם אחת.
אם כבר בניתם את AAPS בעבר, אל תיצרו keystore חדש. בחרו את ה-keystore הקיים והזינו את הסיסמאות שלו!
```

**_הערה:_** ה-keystore הוא קובץ שבו נשמר המידע לחתימת האפליקציה. הוא מוצפן, והמידע מוגן בסיסמאות.

![יצירת keystore](../images/Building-the-App/043_Keystore.png)

* לחצו על סמל התיקייה (1) כדי לבחור נתיב במחשב עבור ה-keystore שלכם.

  **אל** תשתמשו בתיקייה שבה שמרתם את קוד המקור, אלא בתיקייה שתעבירו גם למחשב חדש.

```{admonition} WARNING!
:class: warning
ודאו שרשמתם לעצמכם היכן ה־keystore שלכם נשמר. תזדקקו לו כשתבנו את עדכון AAPS הבא!
```

* כעת בחרו סיסמה פשוטה (ורשמו אותה), הזינו אותה בתיבת הסיסמה (2) ואשרו אותה (2).

  הסיסמאות של ה-keystore ושל המפתח אינן חייבות להיות מורכבות. אם תאבדו את הסיסמה בעתיד, ראו [התקנה מחדש של AAPS עם keystore חדש](#reinstall-aaps).

```{warning}
**הימנעו מתווים מיוחדים בסיסמאות.** השתמשו רק באותיות ובספרות בסיסמת ה-keystore ובסיסמת המפתח. בפרט, אל תשתמשו ב-`$`, בגרש הפוך (backtick), ב-`"` או ב-`\`. אם בהמשך תעברו ל[בנייה בדפדפן](#aaps-ci-option2) ותשתמשו שוב ב-keystore הזה, התווים האלה עלולים לגרום לכישלון שלב החתימה. ראו [בנייה בדפדפן: פתרון תקלות](#aaps-ci-password-special-characters).
```

* כינוי ברירת המחדל (3) של המפתח הוא "key0"; השאירו אותו ללא שינוי.

* כעת נדרשת סיסמה למפתח שלכם. כדי לפשט זאת, אם תרצו, תוכלו להשתמש באותה סיסמה שהגדרתם לעיל ל-keystore. הזינו סיסמה (4) ואשרו אותה.

```{admonition} WARNING!
:class: warning
רשמו את הסיסמאות האלה! תזדקקו להן כשתבנו את עדכון AAPS הבא!
```

* התוקף הוא 25 שנים כברירת מחדל; השאירו אותו כפי שהוא.

* הזינו שם פרטי ושם משפחה (5). אין צורך להוסיף מידע אחר, אך תוכלו לעשות זאת (6-7).

* לחצו על "OK" (8) כדי להמשיך:


בדף **Generate signed App Bundle or APK**, הנתיב ל־keystore שלכם יוצג כעת. כעת הזינו שוב את Key Store password (1) ואת Key password (2), וסמנו את התיבה (3) לזכירת הסיסמאות כדי שלא תצטרכו להזין אותן שוב בבנייה הבאה של ה-apk (כלומר בעת עדכון לגרסת AAPS חדשה). Click "Next" (4):

![זכירת סיסמאות](../images/Building-the-App/044_RememberPwd.png)


במסך הבא, בחרו את גרסת הבנייה "fullRelease" (1) ולחצו על "Create" (3). כדאי לזכור את תיקיית היעד שמוצגת ב-(2), כי בהמשך תמצאו שם את קובץ ה-apk שבניתם!

   ![בחירת וריאנט בנייה](../images/Building-the-App/045_BuildPath.png)

Android Studio יבנה כעת את ה־apk של **AAPS**. בצד ימין למטה תופיע ההודעה "Gradle Build running" (2). התהליך נמשך זמן מה, בהתאם למחשב ולחיבור האינטרנט שלכם, לכן **התאזרו בסבלנות!** כדי לצפות בהתקדמות הבנייה, לחצו על הפטיש הקטן "build" (1) בתחתית Android Studio:

![Gradle פועל](../images/Building-the-App/046_BuildRunning.png)

כעת ניתן לצפות בהתקדמות הבנייה:

![Android_Studio_building](../images/Building-the-App/047_BuildDetails.png)

Android Studio יציג את ההודעה "BUILD SUCCESSFUL" לאחר סיום הבנייה. ייתכן שתופיע התראה קופצת שניתן ללחוץ עליה ולבחור "locate". אם פספסתם את זה, לחצו על סמל ההודעות (1) כדי לפתוח את Notifications, ואז על **locate** (2):

![הבנייה הסתיימה](../images/Building-the-App/049_ReopenNotification.png)

**_אם הבנייה לא הצליחה, עיינו בסעיף [פתרון תקלות ב-Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)._**

בתיבת Notifications, לחצו על הקישור הכחול "locate":

![איתור הבנייה](../images/Building-the-App/048_BuildFinished.png) מנהל הקבצים שלכם ייפתח ויציג את קובץ ה־apk שבניתם זה עתה.

   ![מיקום קובץ apk](../images/Building-the-App/050_LocateAPK.png)

מזל טוב! כעת בניתם את קובץ ה־apk של **AAPS**. בסעיף הבא בתיעוד תעבירו קובץ זה לטלפון החכם שלכם.

```{tip}
אם אתם חושבים שתרצו להשתמש בעתיד בשעון חכם עם Android Wear, זהו הזמן הטוב ביותר לבנות את AAPS Wear apk כדי להבטיח שהוא יהיה מסונכרן עם ה־apk של AAPS שלכם.
```

עברו לשלב הבא של [העברה והתקנה של **AAPS**](../SettingUpAaps/TransferringAndInstallingAaps.md).



