# עדכון ל-AAPS 3.2.0.4

(update-aaps-3204)=

## בנייה עצמית במקום הורדה

**אפליקציית AAPS (קובץ apk) אינה זמינה להורדה עקב תקנות הנוגעות למכשירים רפואיים. בנייה עצמית של האפליקציה לשימוש אישי הינה חוקית אך אסור לתת את האפליקציה לאחרים!**

לפרטים, ראו את [דף השאלות הנפוצות](../UsefulLinks/FAQ.md).

## מפרט מחשב ותוכנה לבניית AAPS 3.2.0.4

* ייתכן שתידרש גרסה מסוימת של **[Android Studio](https://developer.android.com/studio/)** לבניית ה-apk.

| AAPS Version            | גרסת<br/>Android Studio<br/>מועדפת | גרסת<br/>Android Studio<br/>חלופית | Gradle | JVM |
| ----------------------- | ---------------------------------------------- | ---------------------------------------------- | ------ |:--- |
| [3.2.0.4](#version3204) | Hedgehog (2023.1.1)                            | עד Meerkat                                     | 8.2    | 17  |

ה"גרסה המועדפת" מגיעה עם גרסת JVM המתאימה. הגרסה המועדפת היא גם הגרסה המינימלית שניתן להשתמש בה לבניית **AAPS**. **לא** תוכלו לבנות בגרסה ישנה מהגרסה ה"מועדפת". בשימוש בגרסה אחרת, ייתכן שתיתקלו בבעיות הקשורות לגרסת JVM. ראו את הדף [פתרון תקלות ב-Android Studio](#incompatible-gradle-jvm) לעזרה בפתרון בעיות אלה. אם גרסת Android Studio הנוכחית שלכם אינה מופיעה בטבלה, יש לעדכן אותה תחילה.

גרסת Gradle קשורה לקוד המקור. תמיד תקבלו את גרסת Gradle הנכונה בעת הורדת קוד המקור או עדכונו. היא מוזכרת כאן לעיון בלבד, ואין צורך לבצע פעולה לגביה.

* [מערכות Windows של 32 סיביות](#troubleshooting_androidstudio-unable-to-start-daemon-process) אינן נתמכות על ידי Android Studio. זכרו ש-**מעבד של 64 סיביות ומערכת הפעלה של 64 סיביות הם תנאי חובה.** אם המערכת שלכם אינה עומדת בתנאי זה, עליכם להחליף את החומרה או התוכנה הרלוונטיות, או את המערכת כולה.

<table class="tg">
<tbody>
  <tr>
    <th class="tg-baqh">מערכת הפעלה (64 סיביות בלבד)</th>
    <td class="tg-baqh">Windows 8 ומעלה</td>
    <td class="tg-baqh">Mac OS 10.14 or higher</td>
    <td class="tg-baqh">כל Linux התומך ב-Gnome, KDE או Unity DE;&nbsp;&nbsp;GNU C Library 2.31 ומעלה</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">מעבד (64 סיביות בלבד)</th>
    <td class="tg-baqh">ארכיטקטורת מעבד x86_64;‏ Intel Core מדור 2 ומעלה, או מעבד AMD עם תמיכה ב-<br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-windows" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Windows Hypervisor</span></a></td>
    <td class="tg-baqh">שבבים מבוססי ARM, או Intel Core מדור 2 ומעלה עם תמיכה ב-<br><a href="https://developer.android.com/studio/run/emulator-acceleration#vm-mac" target="_blank" rel="noopener noreferrer"><span style="text-decoration:var(--devsite-link-text-decoration,none)">Hypervisor.Framework</span></a></td>
    <td class="tg-baqh">ארכיטקטורת מעבד x86_64;‏ Intel Core מדור 2 ומעלה, או מעבד AMD עם תמיכה ב-AMD Virtualization (AMD-V) וב-SSSE3</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">RAM</th>
    <td class="tg-baqh" colspan="3"><p align="center">8GB or more</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">כונן</th>
    <td class="tg-baqh" colspan="3"><p align="center">לפחות 30GB שטח פנוי. SSD is recommended.</td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Resolution</th>
    <td class="tg-baqh" colspan="3"><p align="center">1280 x 800 לפחות<br></td>
  </tr>
  <tr>
    <th class="tg-baqh"><p align="center">Internet</th>
    <td class="tg-baqh" colspan="3"><p align="center">Broadband</td>
  </tr>
</tbody>
</table>

**מומלץ מאוד (אך לא חובה) להשתמש ב-SSD (כונן מצב מוצק) במקום HDD (כונן קשיח), מכיוון שכך בניית קובץ ה-apk של AAPS תימשך פחות זמן.** עדיין ניתן להשתמש ב-HDD לבניית קובץ ה-apk של **AAPS**. אם תעשו זאת, תהליך הבנייה עשוי להימשך זמן רב, אך לאחר שהתחיל ניתן להשאירו פועל ללא השגחה.

## עזרה ותמיכה במהלך בניית 3.2.0.4

אם אתם נתקלים בקשיים בבניית אפליקציית **AAPS**, קיים סעיף ייעודי של [**פתרון תקלות ב-Android Studio**](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html). עיינו בו תחילה.

אם לדעתכם משהו בהוראות הבנייה שגוי, חסר או מבלבל, או שאתם עדיין מתקשים, פנו לקבוצת משתמשי **AAPS** ב-[Facebook](https://www.facebook.com/groups/AndroidAPSUsers) או ב-[Discord](https://discord.gg/4fQUWHZ4Mw). אם ברצונכם לשנות משהו בעצמכם (עדכון צילומי מסך _וכדומה_), הגישו [בקשת משיכה (PR)](../SupportingAaps/HowToEditTheDocs.md).

```{note}
דף זה מספק תמונות לדוגמה הן של ממשק המשתמש **New** והן של הממשק הישן (**Classic**) של Android Studio.
```

## סקירת עדכון מ-3.2.0.x ל-3.2.0.4

```{contents} Steps for updating to 3.2.0.4
:depth: 1
:local: true
```

### ייצוא ההגדרות הנוכחיות שלכם

ייצאו את ההגדרות שלכם מגרסת **AAPS** הקיימת בטלפון שלכם. ייתכן שלא תזדקקו להן, אך עדיף להיערך מראש.

אם אינכם זוכרים כיצד לעשות זאת, ראו את דף [ייצוא & ייבוא הגדרות](ExportImportSettings.md).

### עדכון העותק המקומי של AAPS

* פתחו את פרויקט AAPS הקיים שלכם ב-Android Studio. ייתכן שתצטרכו לבחור את הפרויקט שלכם. לחצו (לחיצה כפולה) על פרויקט AAPS.

![Android Studio - בחירת פרויקט](../images/update/01_ProjectSelection.png)

<br>

![Android Studio - בחירת פרויקט](https://androidaps.readthedocs.io/en/3.1/_images/01_ProjectSelection.png)

* בשורת התפריטים של Android Studio, בחרו Git -> Fetch

![תפריט Android Studio - Git - Fetch](../images/update/02_GitFetch.png)

<br>

![תפריט Android Studio - Git - Fetch](https://androidaps.readthedocs.io/en/3.1/_images/02_GitFetch.png)

* בפינה הימנית התחתונה תופיע הודעה ש-Fetch הצליח.

![תפריט Android Studio - Git - Fetch הצליח](../images/update/03_GitFetchSuccessful.png)

<br>

![תפריט Android Studio - Git - Fetch הצליח](https://androidaps.readthedocs.io/en/3.1/_images/03_GitFetchSuccessful.png)

* כעת בחרו בשורת התפריטים Git -> Pull

![תפריט Android Studio - Git - Pull](../images/update/04_GitPull.png)

<br>

![תפריט Android Studio - Git - Pull](https://androidaps.readthedocs.io/en/3.1/_images/04_GitPull.png)

* השאירו את כל האפשרויות כפי שהן (origin/master) ובחרו Pull

![Android Studio - תיבת הדו-שיח Git - Pull](../images/update/05_GitPullOptions.png)

<br>

![Android Studio - תיבת הדו-שיח Git - Pull](https://androidaps.readthedocs.io/en/3.1/_images/05_GitPullOptions.png)

* המתינו בזמן ההורדה. מידע על התקדמותה יופיע בשורה התחתונה. לאחר סיום הפעולה תופיע הודעת הצלחה.

  ```{note}
  הקבצים שעודכנו עשויים להיות שונים! זה לא מעיד על בעיה.
  ```


![Android Studio - Pull הצליח](../images/update/06_GitPullSuccess.png)

<br>

![Android Studio - Pull הצליח](https://androidaps.readthedocs.io/en/3.1/_images/06_GitPullSuccess.png)

* Gradle Sync יפעל כדי להוריד מספר תלויות. המתינו עד לסיום.

![Android Studio - Gradle Sync](../images/studioSetup/40_BackgroundTasks.png)

<br>

![Android Studio - Gradle Sync](https://androidaps.readthedocs.io/en/3.1/_images/40_BackgroundTasks.png)

### בחירת גרסת JVM 17

- פתחו את תצוגת Gradle בלחיצה על הפיל (1) בצד ימין של Android Studio, פתחו את ההגדרות (2) ובחרו **Gradle Settings** (3):

![פתיחת Gradle Settings](../images/studioTroubleshooting/161_GradleSettings.png)

<br>

![פתיחת Gradle Settings](../images/studioTroubleshooting/09_GradleSettings.png)

- בשדה **Gradle JDK** (1), יש לבדוק שהגרסה המתאימה, **jbr-17**, נבחרה. אם לא, יש ללחוץ על השדה ולבדוק אם היא כבר זמינה ברשימה. אם היא לא ברשימה (בצילום המסך למטה מוצג מחשב שבו רק **jbr-21** זמינה), יש לבחור **Download JDK...** (2).

![בחירת Download JDK](../images/studioTroubleshooting/162_DownloadJDK.png)



- ב-Version (1), בחרו **17**. ב-Vendor (2), בחרו JetBrains Runtime או ספק כלשהו. Location (3): אל תשנו.

![בחירת JDK 17](https://androidaps.readthedocs.io/en/3.2/_images/163_JDKSelection.png)

- סגרו את תיבת הדו־שיח **Settings** באמצעות **OK**.

### בחירת ענף AAPS 3.2.0.4

- בפינה השמאלית התחתונה בחרו את סמל Git, לחצו לחיצה ימנית על 3.2.0.4 ובחרו Checkout.

![בחירת Download JDK](../images/studioTroubleshooting/17_Checkout.png)

<br>

![בחירת Download JDK](../images/studioTroubleshooting/17_CheckoutOld.png)

### סנכרון הפרויקט עם Gradle

```{admonition} WARNING!
:class: warning
**לעולם אל תעדכנו את Gradle.** תמיד סנכרנו אותו עם הפרויקט.
```

בממשק החדש, השתמשו בסמל הפיל וב-Sync Project with Gradle Files (או פעלו לפי [הוראות אלה](#gradle-resync)).

![Sync Project with Gradle Files](../images/studioTroubleshooting/06_GradleResyncElephant.png)

או לפי ([הוראות אלה](https://androidaps.readthedocs.io/en/3.2/GettingHelp/TroubleshootingAndroidStudio.html#gradle-resync)) בממשק הקלאסי.

![Sync Project with Gradle Files](../images/studioTroubleshooting/06_GradleResyncElephantOld.png)

### בניית APK חתום של 3.2.0.4

קוד המקור שלכם הוא כעת הגרסה הנוכחית שפורסמה, וכל הדרישות המקדימות נבדקו. כעת בנו את ה-apk החתום כמתואר ב[סעיף בניית apk חתום](#Building-APK-generate-signed-apk).

### העברה והתקנה של APK 3.2.0.4

יש להעביר את ה-apk לטלפון שלכם כדי שתוכלו להתקין אותו.

```{note}
אם השלמתם את הבנייה עם אותו keystore קיים ב-Android Studio, אין צורך להסיר את האפליקציה הקיימת בטלפון שלכם. בעת התקנת ה-apk, פעלו לפי ההנחיות להתקנת עדכונים.
במקרים אחרים, כגון יצירת keystore חדש ב-Android Studio עבור ה-apk החתום שלכם, תצטרכו למחוק את האפליקציה הישנה לפני התקנת ה-apk. **ודאו שייצאתם את ההגדרות שלכם!**
```

ראו את ההוראות ל[העברה והתקנה של AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md)

### בדיקת גרסת AAPS 3.2.0.4 בטלפון

לאחר התקנת ה-apk החדש, ניתן לבדוק את גרסת AAPS בטלפון: יש ללחוץ על תפריט שלוש הנקודות בחלק העליון של המסך ולאחר מכן על "אודות". אתם אמורים לראות את הגרסה הנוכחית.

