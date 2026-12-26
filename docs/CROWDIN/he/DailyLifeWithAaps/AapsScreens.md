# מסכי AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## המסך הראשי

![המסך הראשי](../images/main/Home_Homescreen.png)

זהו המסך הראשון שתראו כשתפתחו את **AAPS**, והוא מכיל את רוב המידע שתצטרכו ביום-יום.

### חלק A - הסרגל העליון

* **התפריט** (☰) בתחילת הסרגל העליון פותח את מגירת הניווט עם **היסטוריית טיפולים**, **דפדפן היסטוריה**, **סטטיסטיקה**, **עוזר הפרופילים**, **תחזוקה**, **אשף ההתקנה**, **הגדרות תצורה** ועוד.
* **שורת החיפוש** מוצאת הגדרות, חלונות ותיעוד - פשוט מתחילים להקליד (ראו [חיפוש כללי](../DailyLifeWithAaps/GlobalSearch.md)).
* סמל **הגדרות** (גלגל שיניים) בסוף הסרגל העליון פותח את כל [ההגדרות](../SettingUpAaps/Preferences.md).

The top bar shows when **AAPS** starts, then hides to leave more room for your BG and the graphs:

* **משיכה מטה** בראש המסך מציגה אותו שוב, **דחיפה מעלה** מסתירה אותו. הוא נשאר מוצג כל עוד חיפוש פתוח.
* While it is hidden, a small **menu** button (☰) stays on the left of the profile pill, and a small **settings** button (gear) on its right. Tap the menu button to open the menu: the top bar comes back behind the menu, so search is there when you close it.
* התפריט נפתח רק בעזרת לחצן התפריט. החלקה מקצה המסך לא פותחת אותו, כך שאפשר לגרור את הגרף אחורה בזמן בלי לפתוח את התפריט בטעות.

On a phone held upright, your BG, the values beside it, the [AAPSClient](../RemoteFeatures/AapsClient.md) status card and the [status lights](#aaps-screens-status-lights) stay at the top of the screen. רק הגרפים נגללים מתחתיהם.

In landscape or in a small window (split screen), the top bar also hides by itself after a while. Pull down at the top of a column to show it again.

(aaps-screens-profile--target)=

### חלק B - אזור המצב

The status block is the top of the main screen:

* The **profile pill** at the top shows the [running mode](#AapsScreens-loop-status) and your [current profile](#aaps-screens-current-profile).
* The **BG circle** shows your latest BG, with the running mode drawn around its left side.
* Beside BG, **IOB** and **COB** are shown as big numbers.
* Under them, smaller chips show what the loop does with [insulin now](#aaps-screens-iob-cob-basal-sens), the [target](#aaps-screens-target) and the [sensitivity](#aaps-screens-iob-cob-basal-sens).

On a narrow screen or with a large system font, IOB, COB and the chips move under the BG circle. The chips always keep their whole text: when they do not fit beside BG, they go to the row under it.

#### ערך הסוכר הנוכחי בדם

ערך הסוכר האחרון מה-CGM מוצג בעיגול הגדול, יחד עם ההפרש מהערך הקודם (דלתא) והזמן שעבר מאז הקריאה. When the reading is too old, the BG value is struck through.

The ring around the value shows the trend: it rises to a point in the direction BG is moving. A fast rise or fall (double or triple arrow) is drawn as two lines.

כשמגיע ערך חדש, טבעת אפורה דקה בתוך טבעת הסוכר גדלה בכיוון השעון מלמעלה בזמן ש-**AAPS** מחשב. כשהיא שלמה, ה-IOB, ה-COB והתחזיות מעודכנים לפי הערך הזה.

צבע ערך הסוכר משקף את מצבו ביחס ל[טווח](#Preferences-range-for-visualization) שהוגדר.

* ירוק = בטווח
* אדום = מתחת לטווח
* צהוב = מעל הטווח

![עיגול הסוכר בטווח, ירוק](../images/main/Home_Delta.png) ![עיגול הסוכר מעל הטווח, צהוב](../images/main/Home_Delta_high.png) ![עיגול הסוכר מתחת לטווח, אדום](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### מצב הלולאה

![מצב הלולאה](../images/main/main_loop_status.png)

The running mode of the loop is shown in two places:

* **Around the BG circle**: an arrow of dashes runs up the left side of the circle, in the color of the mode. When the loop does not run (suspended, disconnected or disabled), a pause mark replaces the head of the arrow. While **AAPS** calculates after a new reading, a light moves along the arrow.
* **At the start of the profile pill**: in [closed loop](#KeyAapsFeatures-ClosedLoop) the pill shows nothing more than your profile, because the BG circle already shows the loop. In any other mode you see the name of the mode, its remaining time if it has one, and a [scene](../DailyLifeWithAaps/Scenes.md) badge if a scene started it. A suspended loop or a disconnected pump is shown on a colored background.

The colors of the running modes:

1. Green = [closed loop](#KeyAapsFeatures-ClosedLoop), loop running
2. Purple = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Blue = [open loop](#KeyAapsFeatures-OpenLoop)
4. Red = loop disabled (not working permanently)
5. Red, with a pause mark = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown in the pill
6. Grey, with a pause mark = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown in the pill

In closed loop, a small triangle at the lower end of the arrow around the BG circle shows the state of [SMB](#Open-APS-features-super-micro-bolus-smb). It is the same triangle as the SMBs in the graph:

* **filled** triangle: SMB is on and can be given now
* **outlined** triangle: SMB is on in your settings, but something does not allow it now (for example an objective not reached yet, or a pump that cannot give SMBs)
* **no** triangle: SMB is off

Tap the **BG circle**, or the running mode at the start of the pill, to open the Loop dialog. תוכן החלון תלוי במצב הנוכחי:

* כאשר הלולאה **פועלת** (סגורה, פתוחה או LGS), אפשר להחליף את מצב ההפעלה (לולאה סגורה, השהיה עקב ערך סוכר נמוך, לולאה פתוחה או השבתת לולאה), **להשהות** את הלולאה או **לנתק** את המשאבה למשך זמן לבחירה.
* כאשר הלולאה **מושבתת**, אפשר להפעיל אותה מחדש על ידי בחירת מצב הפעלה, או לנתק את המשאבה.
* כאשר הלולאה **מושהית**, אפשר **לחדש** אותה, לנתק את המשאבה, או לבחור משך זמן חדש תחת **השהיית הלולאה** כדי להאריך את ההשהיה.
* כאשר המשאבה **מנותקת**, אפשר **לחבר מחדש** את המשאבה, או לבחור משך זמן חדש תחת **ניתוק המשאבה** כדי להאריך את הניתוק.

כאשר מאריכים השהיה או ניתוק, משך הזמן החדש **מתחיל מעכשיו**: הוא מחליף את הזמן שנותר, ולא מתווסף אליו. אין צורך לחדש או לחבר מחדש קודם.

החלון כאשר הלולאה פועלת כלולאה סגורה:

![חלון הלולאה בלולאה סגורה](../images/loop/loop_dialog_closed_loop.png)

החלון כאשר הלולאה מושהית, עם **חידוש** ועם משכי הזמן להארכת ההשהיה:

![חלון הלולאה כאשר הלולאה מושהית](../images/loop/loop_dialog_suspended.png)

החלון כאשר המשאבה מנותקת, עם **חיבור משאבה מחדש** ועם משכי הזמן להארכת הניתוק:

![חלון הלולאה כאשר המשאבה מנותקת](../images/loop/loop_dialog_disconnected.png)

בהשהיה עקב ערך סוכר נמוך, בלולאה פתוחה וכאשר הלולאה מושבתת, החלון שונה רק במצבי ההפעלה שהוא מציע:

![חלון הלולאה בהשהיה עקב ערך סוכר נמוך](../images/loop/loop_dialog_lgs.png)

![חלון הלולאה בלולאה פתוחה](../images/loop/loop_dialog_open_loop.png)

![חלון הלולאה כאשר הלולאה מושבתת](../images/loop/loop_dialog_disabled.png)

כך נראה המסך הראשי בכל מצב. פס הצבע בחלק העליון של הגרף משתנה ברגע ההחלפה.

השהיה עקב ערך סוכר נמוך:

![המסך הראשי בהשהיה עקב ערך סוכר נמוך](../images/main/main_screen_loop_lgs.png)

לולאה פתוחה:

![המסך הראשי בלולאה פתוחה](../images/main/main_screen_loop_open.png)

לולאה מושבתת:

![המסך הראשי כאשר הלולאה מושבתת](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown in the pill:

![המסך הראשי כאשר הלולאה מושהית](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown in the pill. לחצני הטיפול נשארים בסרגל ההפעלה המהירה (QuickLaunch), כך שעדיין אפשר לרשום אינסולין שניתן בעט או פחמימות:

![המסך הראשי כאשר המשאבה מנותקת](../images/main/main_screen_pump_disconnected.png)

נדרש אישור אחרי כל בחירה.

```{admonition} התראה: המשאבה לא קיבלה את הבזאלי הזמני בערך אפס :class: warning כאשר המשאבה מנותקת, **AAPS** שומר במשאבה בזאלי זמני בערך אפס, ומגדיר אותו שוב אם הוא חסר. אם זה עדיין נכשל אחרי 10 דקות, **AAPS** מפעיל התראה דחופה: *"המשאבה לא קיבלה את הבזאלי הזמני בערך אפס. ייתכן שהיא עדיין מספקת אינסולין בזאלי. נא לבדוק את המשאבה."* ההתראה חוזרת כל 15 דקות, עד שהבזאלי הזמני בערך אפס מוגדר או עד שהניתוק מסתיים. אם ההתראה מופיעה, יש לבדוק את המשאבה: ייתכן שהיא מספקת אינסולין בזאלי, למרות ש-**AAPS** מציג אותה כמנותקת.

    <br />הערה: המצבים המוצעים תלויים בהתקדמות ב[משימות](../SettingUpAaps/CompletingTheObjectives.md) - לולאה סגורה ו-LGS הופכים לזמינים רק לאחר השלמת המשימות המתאימות.
    
    (aaps-screens-bg-warning-sign)=
    #### סימן אזהרה של ערכי הסוכר
    
    אם **AAPS** מזהה בעיה בערכי הסוכר שהוא מקבל, מופיע בסרגל התחתון של המסך הראשי קיצור דרך למקור ערכי הסוכר (בשם המקור, למשל **נתוני סוכר מ-xDrip+**), עם תג אזהרה אדום. הקשה עליו פותחת את [מסך מקור ערכי הסוכר](#aaps-screens-bg-source).
    
    ##### ערכי סוכר כפולים
    
    סימן האזהרה האדום מסמן שיש לפעול מיד: מתקבלים **ערכי סוכר כפולים**, ובגללם הלולאה לא יכולה לעבוד כראוי. **AAPS** לא יכול לחשב את מגמת הסוכר באופן אמין מקריאות כפולות, ולכן הוא מפסיק לבצע תיקונים.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the arrow around the BG circle turns purple and the pill shows **LGS**.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Tap the BG circle: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![חלון מצב ההפעלה: LGS עקב ערכים כפולים](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} הלולאה פועלת במצב השהיה עקב ערך סוכר נמוך
    :class: note
    הלולאה ממשיכה לפעול, אבל רק כדי להגן מפני ערכים נמוכים: **AAPS** עדיין יכול להפחית או להשהות את הבזאלי, אבל לא ייתן שום אינסולין לתיקון עד שהבעיה תיפתר!
    

עליכם לברר מדוע יש כפילות:

* האם Dexcom bridge מופעל באתר Nightscout שלכם? השביתו את הגשר: עברו ללוח הניהול של מופע Nightscout שלכם, ערכו את המשתנה "enable" והסירו ממנו את החלק "bridge". (עבור Heroku [אפשר למצוא פרטים כאן](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* האם כמה מקורות מעלים את ערכי הסוכר שלכם ל-Nightscout? **AAPS** תמיד מעלה את ערכי הסוכר שלכם, לכן אין להפעיל את ההעלאה ב-xDrip או באפליקציות אחרות.
* האם יש לכם עוקבים שעשויים לקבל את ערכי הסוכר שלכם אך גם להעלות אותם שוב לאתר Nightscout שלכם?

כדי להסיר את האזהרה מיד ולאפשר ללולאה לתקן שוב, יש למחוק את הרשומות הכפולות ממסך מקור ערכי הסוכר: להקיש על קיצור הדרך בסרגל התחתון. הקריאה הכפולה מסומנת באדום. לחיצה ארוכה על קריאה מתחילה את הבחירה. יש לסמן את הקריאות הכפולות ולהקיש על סמל הפח בחלק העליון של המסך.

![מסך מקור ערכי הסוכר: קריאות כפולות שנבחרו למחיקה](../images/main/bg_source_delete_duplicates.png)

אולם, כשיש הרבה כפילויות, אולי יהיה קל יותר:

* [לגבות את ההגדרות](../Maintenance/ExportImportSettings.md),
* לאפס את מסד הנתונים בתפריט התחזוקה ואז
* [לייבא שוב את ההגדרות](../Maintenance/ExportImportSettings.md)

    {admonition} יש לחזור ללולאה סגורה באופן ידני
    :class: important
    **AAPS** לא חוזר ל**לולאה סגורה** בעצמו אחרי שהקריאות הכפולות נמחקו. Tap the BG circle on the main screen and select **Closed Loop** again.

##### ערכי סוכר שטוחים

עם חלק ממקורות ערכי הסוכר (Libre 1, AiDEX, Glutec, Medtronic ומקורות שלא מדווחים על סוג החיישן), **AAPS** בודק גם קריאות שלא משתנות: אם ערך הסוכר השתנה בפחות מ-2 mg/dL (0.1 mmol/L) במשך 45 דקות, הנתונים נחשבים שגויים. אז קיצור הדרך למקור ערכי הסוכר מציג תג אדום של מגמה שטוחה, והלולאה מפסיקה כל בזאלי זמני גבוה ולא נותנת אינסולין לתיקון, עד שהקריאות משתנות שוב. יש לבדוק את החיישן ואת האפליקציה ששולחת את הקריאות.

##### ערכי סוכר לא סדירים

כאשר קריאות מגיעות במרווחים לא סדירים או שחלק מהן חסרות, **AAPS** מחשב מחדש ערכים כל 5 דקות מהקריאות שיש לו. זה קורה למשל אחרי החלפת חיישן, או עם חיישני Libre, שהתזמון שלהם זז בדקה או שתיים כל כמה שעות. הלולאה ממשיכה לפעול, ואין צורך לעשות דבר. **AAPS** 4 כבר לא מציג סימן אזהרה צהוב במקרה זה.

(aaps-screens-current-profile)=

#### הפרופיל הנוכחי

The current profile is displayed in the pill at the top, next to the star icon.

הקשה על שם הפרופיל פותחת את [מסך הפרופיל](#aaps-screens-profile), שבו אפשר לראות את פרטי הפרופיל ול[החליף בין פרופילים שונים](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's profile percentage (see [Changing the running scene](#scenes-change-running)).

כדי **לשנות את אחוז הפרופיל** (ואת משך הזמן שלו), יש להקיש על שם הפרופיל, ואז להקיש על הלחצן העגול **▶** (הפעלה) בפינה התחתונה של מסך הפרופיל. ב-**AAPS** 3.x המסך הזה נפתח בלחיצה ארוכה על שם הפרופיל; ב-**AAPS** 4 לחיצה ארוכה לא עושה דבר. שלב אחר שלב: [שינוי אחוז הפרופיל](#ProfileSwitch-change-percentage).

![פרופיל עם החלפת פרופיל פעילה](../images/main/main_profile_switch.png)

1. תצוגה רגילה עם הפעלת פרופיל רגילה.
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the star and the profile name turn yellow while a temporary profile switch is running, and a darker shade grows over the pill as its time passes.
3. החלפת פרופיל עם היסט זמן של שעה אחת וזמן שנותר של 9 דקות.

(aaps-screens-target)=

#### יעד

![הזמן שנותר ליעד הזמני](../images/main/main_temp_target.png)

The current target blood glucose level is shown in the target chip, under IOB and COB.

Tap the target chip to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen. While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's target (see [Changing the running scene](#scenes-change-running)).

1. תצוגה רגילה: טווח היעד שהוגדר בפרופיל.
2. אם הוגדר יעד זמני, השבב מציג את הסמל של ההגדרה המוכנה שבשימוש בצבע שלה, ואת הזמן שנותר בדקות בסוגריים.

The chips have no colored background. The temp target chip gets a faint track while a temp target runs, and a darker shade grows over it as time passes, like a progress bar.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### הצגת התאמה דינמית של היעד

בעת שימוש ב[אלגוריתם SMB](#Config-Builder-aps) ובתכונת [Autosens](#Open-APS-features-autosens), **AAPS** יכול להתאים את היעד באופן דינמי לפי הרגישות.

יש להפעיל אחת מהאפשרויות הבאות או את שתיהן ב[הגדרות OpenAPS SMB](#Preferences-openaps-smb-settings):

* "רגישות מעלה את ערך המטרה" ו/או
* "עמידות מורידה את ערך המטרה"

אם **AAPS** מזהה עמידות או רגישות, היעד ישתנה מהערך שהוגדר בפרופיל, וצבע היעד המוצג משתנה כדי להראות את ההתאמה.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, בזאלי ורגישות

![IOB, COB, בזאלי ורגישות](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulin on board - amount of active insulin inside your body, shown as a big number beside BG  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * האינסולין הפעיל עשוי להיות שלילי אם היו לאחרונה תקופות של ירידה בקצב הבזאלי.
    * Tap IOB to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **COB**: [carbs on board](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before, shown as a big number next to IOB 
    * Carbs you entered for a later time are not counted in COB yet. They are shown in the place of the COB name, for example **50 g later**.
    * **slow absorption** under the COB value means that your carbs were absorbed more slowly than **AAPS** expects during more than a quarter of the last hour, so COB may be too high. It is the same rule as the [warning of the bolus calculator](#AapsScreens-wrong-cob-detection).
3. The **insulin now** chip shows what the loop does with insulin now: a small icon, the temporary basal as a percentage of your profile basal (**100%** when the profile basal is running), and the SMB given by the last loop run, for example **0% +0.4 U**. The icon is a small IOB area with an arrow next to it. When the loop adds insulin (more basal, or an SMB), the area rises and the arrow points **up**. When the loop removes insulin (less basal), the area falls and the arrow points **down**. With no change the area is flat and faint, and an equals sign replaces the arrow.
4. The **sensitivity** chip shows the result of [Autosens](#Open-APS-features-autosens) in words: **Resistant +5%** when insulin works weaker than your profile expects (the loop uses more), **Sensitive −10%** when it works stronger (the loop uses less), **Normal** when it is less than 5% away from your profile, and **Off** when Autosens is off or has no result yet. Tap it for the details (second dialog in the picture): the dialog starts with a plain sentence, for example *Insulin works about 5% weaker than your profile expects. The loop uses about 5% more.*, then shows the Autosens value and the profile and effective ISF. With [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) it reminds you that the ISF in use also changes with your BG. אם הלולאה עובדת עם ערך שונה מתוצאת Autosens האחרונה (למשל כי יעד זמני משנה את הרגישות), החלון מציג את הערך הזה גם בתור **ערך Autosens באלגוריתם**.

The IOB dialog, opened by tapping IOB:

![חלון IOB עם IOB מבולוס ו-IOB בזאלי](../images/main/main_chip_iob.png)

Tap the insulin now chip to see the temporary basal rate that is running, when it started and how long it has been running:

![חלון הבזאלי הזמני](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### דרושות פחמימות

![Carbs required shown above the COB value](../images/main/main_screen_carbs_required.png)

בקשות לפחמימות ניתנות כאשר המערכת מזהה שנדרשות פחמימות. The amount, for example **45 g required**, takes the place of the COB name above the COB value. If you also entered carbs for a later time, the required carbs are shown, because they are what to do now.

זה קורה כשאלגוריתם oref סבור שאינו יכול להציל את המצב באמצעות בזאלי זמני אפס, ותצטרכו פחמימות לתיקון.

הבקשות לפחמימות מתוחכמות בהרבה מאלה שמופיעות במחשבון הבולוס. ייתכן שתופיע הצעה לפחמימות גם כאשר מחשבון הבולוס לא מציג פחמימות חסרות.

הודעות של דרישה לפחמימות יכולות להישלח ל-Nightscout אם תרצו, ובמקרה זה תוצג ותשודר הודעה.

(aaps-screens-status-lights)=

### חלק C - שורת המצב

![שורת המצב](../images/main/main_status_row.png)

שורת המצב נותנת אזהרה חזותית עבור

* גיל הצינורית
* גיל האינסולין (מספר הימים שהמכל בשימוש) ורמת המכל (יחידות)
* גיל חיישן
* גיל סוללת המשאבה ורמתה (%)

אם חורגים מסף האזהרה, הערכים יוצגו בצהוב.

אם חורגים מסף האזהרה הקריטי, הערכים יוצגו באדום.

הגיל מוצג תמיד בצורה המקוצרת, בכל גודל מסך: *4h* ביום הראשון, *3d4h* אחר כך.

אפשר לשנות את הספים בעזרת הסמל הקטן **הגדרות** שמופיע כאשר שורת המצב **מורחבת** (החץ בקצה השורה) - ראו [אורות חיווי](#Preferences-status-lights).

ללוח המצב המורחב יש גם לחצן בסוף חלק מהשורות לרישום החלפה, שמאפס את הגיל המתאים: **הוספה** בשורת **חיישן** רושם הכנסת חיישן. אם המשאבה תומכת בכך, **תיחול/מילוי** מופיע בשורות **צינורית** (או **משאבה ללא צינורית**) ו**אינסולין**, ו**הוספה** מופיע בשורת **סוללת המשאבה**.

![לוח המצב המורחב עם תיחול/מילוי בשורות הצינורית והאינסולין, ועם הוספה בשורות החיישן וסוללת המשאבה](../images/main/main_status_row_expanded.png)

בהתאם למשאבה שבה אתם משתמשים, ייתכן שלא יהיו לכם כל הסמלים האלה.

(screens-sensor-level-battery)=

#### רמת טעינת סוללת החיישן

פועל עבור CGM עם משדר נוסף, כגון MiaoMiao 2. (מבחינה טכנית, החיישן צריך לשלוח את מידע רמת הסוללה ל-xDrip.)

אפשר להגדיר את הספים ב[אורות חיווי](#Preferences-status-lights).

(aaps-screens-main-graph)=

### חלק D - הגרף הראשי

![הגרף הראשי](../images/main/main_graph.png)

הגרף מציג את הסוכר בדם (BG) כפי שנקרא ממד הגלוקוז הרציף שלכם (CGM).

אפשר לגלול ולצבוט לזום בגרף כדי לשנות את טווח הזמן המוצג.

The green area shows your [range for visualization](#Preferences-range-for-visualization), between the LOW and the HIGH marks. הרשת מצוירת כנקודות עדינות. A BG value drawn as a ring, not as a filled dot, is an estimate that **AAPS** added to fill a gap between two readings; its color still shows low, in range or high.

גם המידע הבא מוצג בגרף זה:

* Basal: drawn at the bottom of the graph, under the LOW mark (see [Basals](#aaps-screens-basals) below)
* בולוסים ידניים: משולש כחול ממש מעל עקומת הסוכר, שמצביע למטה אל הקריאה של אותו רגע, עם כמות האינסולין
* רשומות פחמימות: משולש כתום ממש מתחת לעקומת הסוכר, שמצביע למעלה אל הקריאה, עם כמות הפחמימות. ארוחה שהוזנה יחד עם הבולוס שלה נראית כמו סימון אחד, שהקריאה מחלקת לשניים.
* למשולשים יש שלושה גדלים (קטן, בינוני, גדול), לפי הכמות ביחס לכמות הגדולה ביותר של היום. אם אין קריאת סוכר באותו זמן (פער בנתוני החיישן), המשולש מצויר בתחתית הגרף.
* The amount of a bolus is written above its triangle, and the amount of carbs below its triangle. When markers are too close together, an amount may be left out: press and hold the graph to see it.
* [SMB](#Open-APS-features-super-micro-bolus-smb): משולשים קטנים בכחול בהיר יותר שעומדים על הקצה התחתון של הגרף ומצביעים כלפי מעלה
* בדיקות סוכר וכיולים: מצוירים בערך שנמדד בהם, עם הערך שלהם וקו מנוקד אל עקומת החיישן, כדי שאפשר יהיה להשוות ביניהם
* יעד כפי שהוגדר בפרופיל או שונה על ידי יעד זמני: רצועה בצבע אפור רך
* החלפות פרופיל: סמלי כוכב בחלק העליון של הגרף

פס דק מעל גרף הסוכר מציג:

* סטטוס הלולאה: צבע בהיר כאשר [מצב ההפעלה](#AapsScreens-loop-status) אינו לולאה סגורה: כחול = לולאה פתוחה, סגול = LGS, אדום = לולאה מושבתת, צהוב = לולאה מושהית, אפור = משאבה מנותקת, כתום = סופר בולוס. ההיסטוריה של השינויים האלה מופיעה ב[מצב הפעלה](#AapsScreens-running-mode)
* אירועים כמו הכרזות, פעילות גופנית או הערות, כסמלים אפורים. סמלים שהיו חופפים זה לזה הופכים לסמל אחד עם מספר האירועים. לחיצה על סמל או על צבע מציגה מה הוא מסמן.

The dots that show where **AAPS** had to guess the carb absorption (COB failover, see [COB calculation](../DailyLifeWithAaps/CobCalculation.md)) are on the COB line of the COB graph.

הקשה על **בדיקת רמת סוכר בדם** בגרף מציגה את הערך שלה, ואת ההערה שלה אם נכתבה.

(aaps-screens-graph-press-and-hold)=

#### הצגת הערכים בזמן מסוים

**לחיצה ארוכה** על גרף הסוכר לרגע מציגה את הערכים של קריאה אחת. נקודה מסמנת את הקריאה הקרובה ביותר, קו מקווקו מצויר באותו זמן בכל הגרפים, וחלון קופץ בחלק העליון של הגרף מציג:

* את השעה ואת ערך הסוכר
* IOB, COB (רק כשהוא מעל 0 גר') ואת הקצב הבזאלי באותו זמן - סמל הבזאלי מראה אם פעל בזאלי זמני, כמו במסך הראשי
* כל בולוס, SMB או פחמימות באותו זמן, עם אותם משולשים כמו בגרפים

יש להשאיר את האצבע על המסך ולהזיז אותה ימינה או שמאלה כדי לעבור מקריאה לקריאה. בכל קריאה מורגש רטט קל, והגרף לא נגלל בזמן הזה. החלון הקופץ נשאר 2 שניות אחרי הרמת האצבע.

זה עובד באותה צורה ב[גרפים הנוספים](#aaps-screens-additional-graphs) שמתחת לגרף הסוכר (IOB, COB...): לחיצה ארוכה על כל אחד מהם.

![לחיצה ארוכה על גרף הסוכר: החלון הקופץ מציג שעה, ערך סוכר, IOB ובזאלי](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### שינויי שעון

כאשר השעון של הטלפון קפץ, במעבר לשעון קיץ או לשעון חורף או באזור זמן חדש, קו אנכי מקווקו מסמן את הרגע הזה בגרף הסוכר, עם סמל שעון קטן בתחתיתו. אותו קו מקווקו עובר גם דרך [הגרפים הנוספים](#aaps-screens-additional-graphs) שמתחת.

![הסימון של שינוי השעון: קו מקווקו עם סמל שעון, ליד הקו של הרגע הנוכחי](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### הפעלת מידע אופציונלי

לחיצה על סמל **העיפרון** בפינה העליונה של הגרף פותחת את הגדרות הגרף:

![הגדרות הגרף הראשי](../images/main/main_graph_settings.png)

* **גובה הגרף** קובע את גובה הגרף.
* **פעילות** (ACT) מוסיף את עקומת פעילות האינסולין: קו מלא בצבע צהוב-ירוק <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (לא לבלבל עם תחזית ה-UAM הצהובה המנוקדת)
* **חיזוי** (PRED) מוסיף את [קווי התחזית](#aaps-screens-prediction-lines) (ראו בהמשך)

(aaps-screens-prediction-lines)=

#### קווי תחזית

כאשר **חיזוי** מופעל, AAPS מצייר את התחזיות שלו כ**קווים מנוקדים** אחרי קו ה"עכשיו" (בזמן העתידי). לכל תחזית יש צבע משלה. ערכת הנושא הכהה משתמשת בגוונים בהירים יותר של אותם צבעים, וקו שנמצא בתוך טווח היעד הירוק יכול להיראות קצת יותר ירוק.

| קו                    | ערכת נושא בהירה                                                                                                                   | ערכת נושא כהה                                                                                                                      | מה הוא חוזה                     |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| **IOB** (כחול)        | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | אינסולין בלבד                   |
| **COB** (כתום)        | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | פחמימות פעילות                  |
| **UAM** (צהוב)        | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | ארוחה לא מוכרזת                 |
| **ZT** (טורקיז)       | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | בזאלי זמני אפס (האינסולין נעצר) |
| **aCOB** (כתום חיוור) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | רק באלגוריתם AMA הישן           |

כאשר שתי תחזיות נותנות אותם ערכים, הנקודות שלהן חופפות ורואים רק אחד מהצבעים (למשל UAM מעל IOB כאשר הסוכר יציב).

* קו **COB** (כתום): [פחמימות פעילות](CobCalculation.md) (הצבע הכתום משמש בכל AAPS עבור COB ופחמימות)
    
    קו תחזית זה מציג לאן יגיע הסוכר בדם שלכם (ולא ה-COB עצמו!) על סמך הגדרות **הפרופיל** הנוכחי, בהנחה שהסטיות עקב ספיגת פחמימות נשארות קבועות. עקום זה מופיע רק אם יש פחמימות פעילות ידועות.

* קו **IOB** (כחול): אינסולין פעיל (הצבע הכחול משמש בכל AAPS עבור IOB ואינסולין)
    
    קו תחזית זה מציג מה יקרה בהשפעת אינסולין בלבד. לדוגמה, אם נתתם אינסולין ואז לא אכלתם פחמימות כלל.

* קו **ZT** (טורקיז): בזאלי זמני אפס (ערך הסוכר החזוי אם יוגדר בזאלי זמני של 0%)
    
    קו תחזית זה מציג כיצד תשתנה עקומת הסוכר אם המשאבה תפסיק לחלוטין את מתן האינסולין (0% TBR). הקו נעצר כשהוא עולה מעל היעד.
    
    *קו זה מופיע רק בעת שימוש באלגוריתם [SMB](#Config-Builder-aps).*

* קו **UAM** (צהוב): [ארוחות לא מוכרזות](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    ארוחות לא מוכרזות מראש - זיהוי של עלייה משמעותית ברמות הסוכר עקב ארוחות, אדרנלין או השפעות אחרות. קו התחזית דומה ל**קו ה-COB הכתום**, אך מניח שהסטיות יפחתו בקצב קבוע (באמצעות המשך קצב הירידה הנוכחי).
    
    *קו זה מופיע רק כאשר משתמשים באלגוריתם [SMB](#Config-Builder-aps), האפשרות **הפעלת UAM** מופעלת בהגדרות OpenAPS SMB, והסוכר עולה יותר ממה שהאינסולין לבדו מסביר.*

* קו **aCOB** (כתום חיוור ושקוף): ספיגת פחמימות מואצת
    
    דומה ל-COB, אבל מניח קצב ספיגת פחמימות קבוע של 10 mg/dL/5m (0.555 mmol/L/5m). מיושן ובעל תועלת מוגבלת.
    
    *קו זה מופיע רק בעת שימוש באלגוריתם [AMA](#Config-Builder-aps) הישן יותר.*

בדרך כלל עקומת הסוכר האמיתית נמצאת באמצע בין העקומים הללו, או קרובה לזו שמניחה הנחות שהכי דומות למצבכם הנוכחי.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### איך AAPS הופך את התחזיות להחלטת מינון

AAPS לא נותן אינסולין לפי ערך הסוכר הנוכחי בלבד - בכל מחזור של הלולאה (בערך כל 5 דקות) הוא בוחן את כל קווי התחזית שלמעלה יחד, ומחשב את דרך הפעולה הבטוחה ביותר.

הכלל הבסיסי הוא **בטיחות קודם כול**: אם *קו תחזית כלשהו*, בכל טווח זמן, יורד מתחת לסף הבטיחות הנמוך, AAPS מגדיר בזאלי זמני אפס (בזאלי זמני של 0%) ולא נותן עוד אינסולין, גם אם ערך הסוכר הנוכחי גבוה. רק כאשר כל קווי התחזית נשארים מעל הסף הזה, AAPS ישקול לתת עוד אינסולין.

כאשר בטוח לתת עוד אינסולין, AAPS בוחן לאן צפוי להגיע הסוכר בסוף (**ערך הסוכר הסופי**, eventual BG) לפי שילוב התחזיות, ומחשב כמה תיקון נדרש כדי להחזיר את הערך הסופי הזה ליעד - התיקון ניתן כבזאלי זמני מוגבר, או (אם אלגוריתם oref1/[SMB](#Open-APS-features-super-micro-bolus-smb) מופעל) כבולוס קטן מיידי. אם הסוכר גבוה עכשיו אבל כבר יורד מספיק בעצמו, AAPS ימתין, ואולי אפילו יפחית את הקצב הבזאלי, במקום להוסיף אינסולין שרק יגרום לערך נמוך מאוחר יותר להיות נמוך עוד יותר.

לדוגמאות מפורטות של לוגיקת ההחלטה הזו עם צילומי מסך אמיתיים, ראו את [תרחישי המינון במדריך לצוות הרפואי](#clinicianguide-dosing-scenarios) - הם נכתבו עבור צוות רפואי, אבל מתאימים לכל משתמש AAPS.

*להסבר הטכני המלא על אופן החישוב של התחזיות ושל החלטת המינון, ראו את [התיעוד של OpenAPS על determine-basal](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### בזאלי

The basal is drawn at the bottom of the BG graph, in a paler blue, so that it stays under the LOW mark: the highest basal in view reaches a little more than half of the LOW mark.

הקו ה**כחול המקווקו** הוא הקצב הבזאלי אם לא היה בזאלי זמני (TBR). השטח שמתחתיו ממולא בצבע עדין.

הקו ה**כחול המקווקו** מציג מה היה המינון הבזאלי אילו לא היו התאמות בזאלי זמניות (TBR).

#### פעילות

העקום ה**צהוב הדק** מציג את פעילות האינסולין.

הוא מבוסס על הירידה הצפויה בסוכר בגלל אינסולין פעיל אם לא קיימים גורמים אחרים (כמו פחמימות).

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### חלק E - גרפים נוספים

אפשר להפעיל גרפים נוספים מתחת לגרף הראשי. ב[מצב פשוט](#preferences-simple-mode), הגרפים הנוספים מוגדרים מראש ואי אפשר לשנות אותם. יש לכבות את **מצב פשוט** כדי להגדיר תצורה משלכם לגרפים הנוספים.

הגרפים הנוספים עוקבים אחרי הגרף הראשי: כאשר גוללים או עושים זום בגרף הסוכר, הם זזים יחד איתו. גרירה הצידה על גרף נוסף גוללת גם את כל הגרפים. אין להם תוויות זמן משלהם - את השעה קוראים בגרף הסוכר.

כדי להגדיר גרף נוסף, יש ללחוץ על סמל **העיפרון** בפינה העליונה שלו:

![הגדרות גרפים נוספים](../images/main/main_additional_graph_settings.png)

יש לבחור את השבבים של הנתונים שרוצים לראות בגרף הזה; הלחצן **הסרה** מוחק את הגרף.

התקנה חדשה של **AAPS** מתחילה בלי גרף מתחת לגרף הסוכר, כי גרף הסוכר כבר מציג בזאלי, בולוסים, SMB ופחמימות. אם השתמשתם ב-**AAPS** קודם, הגרפים שלכם נשמרים: IOB (עם פעילות) ו-COB עדיין מוצגים מתחת לגרף הסוכר אחרי העדכון.

כדי ליצור גרף נוסף, יש ללחוץ על **הוספת גרף** מתחת לגרף האחרון ולבחור את השבבים שלו באותה דרך:

![הוספת גרף](../images/main/graph_add.png)

הגרף החדש נוסף מתחת לאחרים - כאן גרף נוסף שני עם **רגישות%** (SENS%) ו**סטייה** (DEV):

![המסך הראשי עם גרף נוסף שני](../images/main/main_screen_additional_graph.png)

רוב המשתמשים מוצאים שתצורת הגרפים הנוספים הבאה מספקת:

* גרף 1 עם IOB, BAS
* גרף 2 עם COB, שינוי ברגישות
* גרף 3 עם סטיות ו-BGI.

#### אינסולין מוחלט (ABS)

אינסולין פעיל כולל בולוסים **ואינסולין בזאלי**.

(aaps-screens-iob)=

#### אינסולין פעיל (IOB)

מראה את האינסולין הפעיל. הוא כולל אינסולין מבולוס ובזאלי זמני (**אך אינו כולל קצבים בזאליים שנקבעו בפרופיל**).

אם לא היו [SMBs](#Open-APS-features-super-micro-bolus-smb), בולוסים או בזאלי זמני במהלך זמן ה-DIA, ערך זה יהיה אפס.

ה-SMB מוצגים ב[גרף הסוכר](#aaps-screens-main-graph) כמשולשים כחולים קטנים בקצה התחתון שלו, בשלושה גדלים לפי הכמות בהשוואה ל-SMB הגדול ביותר של היום.

אינסולין פעיל יכול להיות שלילי אם אין בולוס או בזאלי זמני אפס/נמוך למשך זמן רב יותר.

הדעיכה תלויה ב[הגדרות DIA וסוג האינסולין](#Config-Builder-insulin-dia).

#### פחמימות פעילות (COB)

מראה את הפחמימות הפעילות (= פחמימות שכבר נאכלו ועדיין לא נספגו בגוף).

הדעיכה תלויה ב[סטיות שהאלגוריתם מזהה](../DailyLifeWithAaps/CobCalculation.md).

אם הוא מזהה ספיגת פחמימות גבוהה מהצפוי, ינתן אינסולין וזה יגדיל את IOB (פחות או יותר, תלוי בהגדרות הבטיחות שלכם).

#### שינוי ברגישות (SENS%)

מציג את הרגישות שזיהה [Autosens](#Open-APS-features-autosens).

חישוב רגישות לאינסולין כתוצאה מפעילות גופנית, תגובות הורמונליות וכו'.

שימו לב שעליכם להיות ב[משימה 8](#objectives-objective8) כדי לאפשר לזיהוי הרגישות/[Autosens](#Open-APS-features-autosens) להתאים אוטומטית את כמות האינסולין הניתנת. לפני הגעה למשימה זו, הקו בגרף מוצג לידיעה בלבד.

### רגישות משתנה (VSENS)

מציג את הרגישות כפי שחושבה על ידי [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). מוצג רק אם אתם משתמשים בתכונה זו.

(screen-heart-rate-steps)=

#### דופק (HR) & צעדים

נתונים אלה עשויים להיות זמינים בעת שימוש ב[שעון חכם Wear](../WearOS/WearOsSmartwatch.md). הפעילו אותם באפליקציית Wear של **AAPS** ותנו הרשאה לנתוני בריאות.

הצעדים מוצגים כעמודות, והדופק כקו מעוגל שנקטע במקומות שבהם השעון לא שלח נתונים.

#### סטיות (DEV)

* עמודות **אפורות** מציגות סטייה עקב פחמימות.
* עמודות **ירוקות** מציגות שהסוכר גבוה מהצפוי לפי האלגוריתם. עמודות ירוקות משמשות להגברת התנגודת ב-[Autosens](#Open-APS-features-autosens).
* עמודות **אדומות** מציגות שהסוכר נמוך מהצפוי לפי האלגוריתם. עמודות אדומות משמשות להגברת הרגישות ב-[Autosens](#Open-APS-features-autosens).
* עמודות **צהובות** מציגות סטייה עקב UAM.
* עמודות **שחורות** מציגות סטיות קטנות שאינן מובאות בחשבון לצורך הרגישות

#### השפעת רמת הסוכר בדם (-BGI)

קו זה מציג עד כמה הסוכר 'אמור' לעלות או לרדת על סמך פעילות האינסולין בלבד.

![סטיות ו-BGI](../images/main/graph_dev_bgi.png)

מומלץ להציג קו זה יחד עם עמודות הסטייה. הם חולקים אותו קנה מידה, אך הוא שונה מזה של הנתונים הנוספים האחרים, ולכן כדאי להציג אותם בגרף נפרד, כפי שמוצג לעיל. השוואת קו BGI ועמודות הסטייה היא דרך נוספת להבין כיצד **הסוכר בדם** משתנה. כאן, בזמן שמסומן **1**, עמודות הסטייה גבוהות בהרבה מקו ה-BGI: הסוכר עולה יותר ממה שפעילות האינסולין לבדה מסבירה (למשל אחרי פחמימות). בזמן שמסומן **2**, עמודות הסטייה מתחת לאפס (אדומות): הסוכר נמוך ממה שהאלגוריתם ציפה.

### חלק F - סרגל ההפעלה המהירה

![סרגל ההפעלה המהירה (QuickLaunch)](../images/main/main_quicklaunch_toolbar.png)

הסרגל הצף בתחתית המסך מכיל את פעולות **[הפעלה מהירה](../DailyLifeWithAaps/QuickLaunch.md)** שלכם. **גלגל השיניים** הקטן פותח את הגדרות ההפעלה המהירה, שבהן בוחרים אילו לחצנים יוצגו (טיפולים, רשומות פורטל טיפולים, פעולות CGM, המסכים של חלון **ניהול**, לחצני [אשף מהיר](../DailyLifeWithAaps/QuickWizards.md), [תרחישים](../DailyLifeWithAaps/Scenes.md) ועוד).

תצורה טיפוסית מוצגת למעלה: **אינסולין**, **פחמימות** ו**אשף בולוס**.

כאשר המשאבה **מנותקת**, לחצני הטיפול נשארים בסרגל, למשל כדי לרשום אינסולין שניתן בעט (ראו [אינסולין](#aaps-screens-buttons-insulin) בהמשך). אותן פעולות זמינות גם ב[חלון הטיפולים](#aaps-screens-treatments-sheet) של סרגל הניווט התחתון.

(aaps-screens-buttons-insulin)=

#### אינסולין

![חלון אינסולין](../images/v4/Screens/insulin_dialog.png)

למתן כמות מסוימת של אינסולין ללא שימוש ב-[מחשבון הבולוס](#aaps-screens-bolus-wizard).

הפעלת **התחלת יעד זמני לאכילה בקרוב** מתחילה באופן אוטומטי את [היעד הזמני לאכילה בקרוב](#TempTargets-eating-soon-temp-target).

כדי לא לתת בולוס דרך המשאבה אלא רק לרשום כמות אינסולין (למשל אינסולין שניתן בעט), יש להפעיל את "**בולוס רשום בלבד (לא מוזרק על ידי המשאבה)**". שורת **זמן** נוספת, שמוגדרת ל**עכשיו**, מאפשרת לרשום הזרקת אינסולין שנעשתה בעבר: אפשר לשנות אותה עם **-** / **+**, או להקיש על החץ כדי להקליד את הדקות או לבחור תאריך ושעה.

![שורת הזמן, מקופלת](../images/v4/Screens/insulin_dialog_record_only_time.png) ![שורת הזמן, פתוחה בעזרת החץ](../images/v4/Screens/insulin_dialog_time_open.png)

אפשר להשתמש בלחצנים **+0.5 / +1.0 / +2.0** כדי להגדיל במהירות את כמות האינסולין. אפשר לשנות את ערכי ההגדלה ב[הגדרות אשף הבולוס](#Preferences-deliver-this-part-of-bolus-wizard-result).

אפשר להשתמש בחלון האינסולין גם כאשר המשאבה מושהית או מנותקת, למשל כדי לרשום אינסולין שהוזרק בעט. במקרה זה, "**בולוס רשום בלבד (לא מוזרק על ידי המשאבה)**" מופעל בכוח (מוצג באדום), ומופיעים שדות נוספים לבחירת סוג האינסולין ולהיסט **זמן** עבור הזרקה שנעשתה בעבר:

![חלון אינסולין כאשר המשאבה מנותקת](../images/main/insulin_dialog_pump_disconnected.png)

#### פחמימות

![חלון פחמימות](../images/v4/Screens/carbs_dialog.png)

נועד לרישום פחמימות ללא בולוס.

אפשר להתחיל חלק מה[יעדים הזמניים המוגדרים מראש](#TempTargets-hypo-temp-target) (היפוגליקמיה, אכילה בקרוב, פעילות) ישירות בעזרת המתגים בחלק העליון.

**זמן הפחמימות**: מתי אוכלים או אכלו את הפחמימות.

**משך**: משמש עבור ["פחמימות ממושכות"](ExtendedCarbs.md). השורה הזו מקופלת, כדי שלא יקלידו בה בטעות את כמות הגרמים: אפשר לשנות אותה עם **-** / **+**, או להקיש על החץ כדי לפתוח אותה ולהקליד ערך.

אפשר להשתמש בלחצנים **+5 / +10 / +20** כדי להגדיל במהירות את כמות הפחמימות.

#### אשף מהיר

הזנה קלה של כמות הפחמימות והגדרת בסיס החישוב בלחיצה על לחצן אחד שהוגדר מראש.

את הפרטים מגדירים ב[אשף מהיר](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### חלק G - סרגל הניווט התחתון

סרגל הניווט התחתון נותן גישה אל:

* **טיפולים** - חלון פעולות מהירות עם פעולות הטיפול שלכם:
    
    ![חלון הטיפולים](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — opens a sheet with the running scene or the [Ongoing scene](#scenes-ongoing) at the top, then your [scenes](../DailyLifeWithAaps/Scenes.md) and the **Automation** rules marked as **User action**. You start them from here; items that cannot start right now are dimmed, with the reason. **העיפרון** בחלק העליון של החלון פותח את **ניהול ← תרחישים**.

* **ניהול** - המרכז לכל מה שמנהלים ב-**AAPS**: פרופיל, הגדרות אינסולין, יעד זמני, אשף מהיר, תרחישים, אוטומציה, מזון, סבב אתרי עירוי, משאבה ולקוחות מורשים. מתחתם נמצאות פעולות של מכשירים ושל בזאלי, כמו הכנסת חיישן ובזאלי זמני. חלק מהפריטים מופיעים רק כאשר הם מתאימים למערכת שלכם - למשל תיחול/מילוי והחלפת סוללה תלויים במשאבה, ובזאלי זמני, בולוס ממושך ורשומות פורטל הטיפולים מוסתרים ב[מצב פשוט](#preferences-simple-mode):
    
    ![חלון הניהול](../images/v4/Screens/manage_sheet.png)

* **משימות** - ההתקדמות שלכם ב[משימות](../SettingUpAaps/CompletingTheObjectives.md); תג מציג כמה משימות הושלמו. הפריט הזה נעלם אחרי שכל המשימות הושלמו, והוא לא קיים ב-**AAPSClient**.

(aaps-screens-notifications)=

#### הודעות התראה

**בועת הודעות** יכולה להופיע מעל הסרגל התחתון, בצד. היא אוספת את ההודעות הפעילות של **AAPS**; המספר הקטן מראה כמה הודעות יש. הצבע שלה נקבע לפי ההודעה החשובה ביותר: אדום להודעה דחופה, ירוק למידע פשוט.

![המסך הראשי עם בועת ההודעות](../images/main/main_screen_notification_bubble.png)

הקשה על הבועה פותחת את לוח ההודעות (**הודעה**). בכל הודעה מוצגת השעה שבה היא הופיעה. לחיצה על **סגירה** מתחת להודעה מסירה אותה; בחלק מההודעות יש במקומו לחצן אחר, שמוביל להגדרה שדורשת טיפול.

![לוח ההודעות עם הודעה אחת ולחצן הסגירה שלה](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## אשף הבולוס

![אשף בולוס](../images/v4/Screens/bolus_wizard.png)

כאשר תרצו לתת בולוס לארוחה, בדרך כלל תעשו זאת מכאן.

### חלק I

הכותרת **תחשיב** מציגה את הבולוס המחושב. אם כמות האינסולין הפעיל עולה על הבולוס המחושב, תוצג רק כמות הפחמימות הנדרשת.

אפשר להשתמש במחשבון הבולוס בכל ערך **סוכר** נוכחי, גם כאשר הוא גבוה מדי או נמוך מדי. אם ערך **הסוכר** מעל היעד, מתווסף תיקון לבולוס הארוחה. אם ערך **הסוכר** מתחת ליעד, הבולוס מופחת, ואם האינסולין הפעיל כבר גדול ממה שנדרש, המחשבון מציג כמה פחמימות עדיין נדרשות במקום להציע אינסולין.

שורת הסמלים מתחת לכותרת מראה אילו נתונים נכנסים לחישוב (סוכר, מגמה, IOB, יעד זמני, COB). לחיצה על סמל מוסיפה או מסירה את הנתון הזה מהחישוב; הסמל **(i)** מציג את המספרים המפורטים של החישוב.

#### שילובים של COB ו-IOB ומשמעותם

* מסיבות בטיחות, אי אפשר לכבות את נתון ה-IOB כאשר COB מופעל, כי אז יש סיכון לקבל יותר מדי אינסולין, מאחר ש-**AAPS** לא מתחשב במה שכבר ניתן.
* אם מפעילים COB ו-IOB, החישוב יתחשב בפחמימות שלא נספגו ושעדיין לא כוסו באינסולין + בכל האינסולין שניתן כבזאלי זמני (TBR) או כ-SMB.
* אם מפעילים IOB בלי COB, **AAPS** מתחשב באינסולין שכבר ניתן, אבל לא מקזז אותו מול פחמימות שעדיין צריכות להיספג. מצב זה מוביל להודעת "פחמימות חסרות".
* אם נותנים בולוס עבור **אוכל נוסף** זמן קצר אחרי בולוס לארוחה (למשל קינוח נוסף), כדאי **לכבות את כל הנתונים**. כך רק הפחמימות החדשות מתווספות מכיוון שהארוחה העיקרית לא בהכרח תיספג ולכן IOB לא יתאים ל-COB במדויק זמן קצר לאחר בולוס הארוחה.
* מסיבות בטיחות, **יעד זמני** נכלל בחישוב רק אם מפעילים את הנתון שלו באופן ידני.

(AapsScreens-section-j)=

### חלק J - שדות הקלט

בשדה **פחמימות** מזינים את ההערכה של כמות הפחמימות, **בגרמים**, שעבורה רוצים לתת בולוס; לחצני ה-**+** שמתחתיו מוסיפים פחמימות במהירות. **AAPS** עובד רק עם גרמים: אם סופרים ביחידות לחם או בתחליפים (*למשל* תחליפי "CHO" של DAFNE), יש להמיר אותם לגרמים לפני ההזנה. ראו את [ההערה על יחידות לחם](#your-aaps-profile-insulin-to-carbs-ratio) בדף הפרופיל.

#### סוג הפחמימות: לחם, עוגה או פיצה

מתחת לשדה **פחמימות**, הלחצנים **לחם**, **עוגה** ו**פיצה** אומרים ל-**AAPS** כמה מהר הארוחה נספגת. עם **עוגה** ו**פיצה**, הבולוס מכסה עכשיו רק חלק מהפחמימות, ושאר הפחמימות מתווספות מאוחר יותר כפחמימות ממושכות. ראו [סוג הפחמימות: לחם, עוגה או פיצה](#AapsScreens-carbs-type) בדף פחמימות ממושכות, לאחוזים ולתזמון.

השורה **תיקון** מיועדת למקרה שרוצים לשנות את המינון הסופי מסיבה כלשהי.

רק השדה **פחמימות** פתוח תמיד. השורות האחרות (**תיקון**, **זמן הפחמימות**, **BG** ו**שימוש באחוזים**) מקופלות: הן מציגות את הערך שלהן עם לחצני **-** / **+**, כך שאפשר לשנות אותו בצעדים קטנים. הקשה על החץ פותחת שורה כדי להקליד ערך, והקשה נוספת סוגרת את השורה. כך נמנעת הקלדה של גרמים בטעות בשדה **תיקון**.

![שורות מקופלות באשף הבולוס](../images/v4/Screens/bolus_wizard_bottom.png)

הקשה במקום כלשהו בשורה **פרופיל** פותחת את רשימת הפרופילים, ואז אפשר להקיש על שם כדי להשתמש בפרופיל הזה בחישוב הזה.

![רשימת הפרופילים באשף הבולוס](../images/v4/Screens/bolus_wizard_profile_list.png)

השדה **זמן הפחמימות** מיועד למתן בולוס מראש: כך אפשר ליידע את המערכת שיהיה עיכוב עד שהפחמימות יגיעו. ניתן לכתוב מספר שלילי בשדה זה כאשר נותנים בולוס עבור פחמימות שנאכלו בעבר.

**הגדרת התראה** (תזכורת לאכילה): כאשר מוזן זמן פחמימות בעתיד, מופיע מתג "**הגדרת התראה**", כדי לקבל תזכורת בזמן שנקבע לאכול את הפחמימות שהוזנו ב-**AAPS**:

![הגדרת התראה לפחמימות עתידיות](../images/v4/Screens/bolus_wizard_set_alarm.png)

התזכורת מתחילה כאשר הבולוס הוזרק. בזמן שהיא פועלת, פס **זמן לאכול** במסך הראשי סופר לאחור, עם **עצירה** ו-**+5 דק׳**. **+5 דק׳** מזיז את סוף ההמתנה בחמש דקות קדימה, והפס מציג את זמן ההמתנה הכולל. כשהזמן מגיע, התזכורת מצלצלת בצליל משלה, טיימר מטבח רך. מלבד **השתקת ההתראה** (המסך נשאר פתוח) ו**השתקה וסגירה**, מסך ההתראה מציע גם **+5 דק׳**, שמתחיל המתנה חדשה של חמש דקות. אחרי הצלצול, בפס כתוב *הזמן הגיע*, עם **+5 דק׳** ו**סגירה**; גם **השתקה וסגירה** מסירה את הפס. בזמן שהתזכורת פועלת, הודעה בטלפון מציינת מתי התזכורת תצלצל, למשל *צלצול בשעה 19:25*, ומציגה בכותרת שלה את הזמן שנותר; השעון לא מציג את ההודעה הזו פעם שנייה. הפס וההתראה מוצגים גם ב-**AAPSClient**, וגם ב[שעון](#WearOsSmartwatch-wizard-carb-time). התזכורת לא יוצרת טיימר באפליקציית השעון של הטלפון. אם Android לא מאפשר ל-**AAPS** להגדיר התראות, האשף מבקש לאפשר *שעונים מעוררים ותזכורות* עבור **AAPS** בהגדרות Android. הפעמון לא מוצע כאשר זמן הפחמימות הוא בעבר.

![פס זמן לאכול במסך הראשי, עם +5 דק׳ ועצירה](../images/main/main_eat_reminder_bar.png)

![מסך ההתראה של זמן לאכול: +5 דק׳, השתקת ההתראה, השתקה וסגירה](../images/main/eat_reminder_alarm.png)

השדה **BG** בדרך כלל כבר מלא בקריאה האחרונה מה-CGM. אם אין לכם חיישן פעיל הוא יהיה ריק. כאשר הקריאה עדכנית, השורה **BG** נשארת מקופלת. השדה מתעדכן לפי ערכים חדשים כל עוד האשף פתוח, עד שמשנים אותו בעצמכם.

לחצן התוצאה בתחתית מציג את הבולוס המוצע; לחיצה עליו מבקשת אישור לפני שניתן אינסולין כלשהו. בזמן שהאישור ממתין, הלולאה לא נותנת SMB, כך שהבולוס שמאשרים עדיין נכון. אם SMB מוזרק באותו רגע, **אישור** ממתין עד שהוא מסתיים.

טוב לדעת:

* אם הבולוס המחושב גבוה מה**[בולוס מרבי](#Preferences-maximum-bolus)**, הוא מופחת לבולוס המרבי, והאישור מציג את האזהרה "הוחלה מגבלת בולוס". [אשף מהיר](../DailyLifeWithAaps/QuickWizards.md) נדחה במקרה כזה.
* כאשר הבולוס רק נרשם (למשל כאשר המשאבה מנותקת), האזהרה "**בולוס רשום בלבד (לא מוזרק על ידי המשאבה)**" נשארת בחלק העליון של החלון, גם בזמן גלילה.
* לבולוס שנותנים באופן ידני יש עדיפות על פני [SMB](#Open-APS-features-super-micro-bolus-smb) שממתין למתן: ה-SMB מבוטל והלולאה מחשבת מחדש. אם SMB ניתן ממש עכשיו, הבולוס נדחה עם ההודעה "SMB מוזרק כעת. נא לנסות שוב לאחר סיום ההזרקה." שום אינסולין לא ניתן, והפחמימות שהוזנו עם הבולוס הזה לא נשמרות: יש לחכות רגע ולהזין אותן שוב.

(AapsScreens-wrong-cob-detection)=

#### זיהוי שגוי של פחמימות פעילות

![ספיגת פחמימות איטית](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

אם האזהרה לעיל מופיעה לאחר השימוש באשף הבולוס, **AAPS** זיהה שערך COB המחושב עשוי להיות שגוי. לכן, אם ברצונכם לתת בולוס נוסף לאחר ארוחה קודמת עם פחמימות פעילות (COB), עליכם להיות מודעים לסיכון למינון יתר!

לפרטים, ראו את ההנחיות בדף [חישוב פחמימות פעילות (COB)](#CobCalculation-detection-of-wrong-cob-values).

מחפשים את הלשונית **Actions** (פעולות) של **AAPS** 3.x? הפונקציות שלה עברו למסך הראשי, לחלון **ניהול** ולסרגל ההפעלה המהירה: ראו [לאן נעלמה הלשונית Actions?](#screens-action-tab).

(aaps-screens-careportal)=

## רשומות פורטל טיפולים

הגילים והרמות שמוצגים ב[שורת המצב](#screens-sensor-level-battery) (חיישן, אינסולין, צינורית, סוללת המשאבה) מבוססים על רשומות פורטל טיפולים: **תיחול/מילוי** (רושם החלפה של אתר המשאבה ושל מחסנית האינסולין), **הכנסת חיישן** ו**החלפת סוללת משאבה**.

אפשר לרשום אותן מלוח המצב המורחב במסך הראשי, מחלון **ניהול**, או בעזרת לחצני [הפעלה מהירה](../DailyLifeWithAaps/QuickLaunch.md).

**תיחול/מילוי** רושם החלפה של אתר המשאבה ו/או החלפה של מחסנית האינסולין, ויכול לתת כמות תיחול:

![חלון תיחול/מילוי](../images/dialogs/prime_fill.png)

**הכנסת חיישן** ו**החלפת סוללת משאבה** מבקשים רק את זמן האירוע:

![חלון הכנסת חיישן](../images/dialogs/sensor_insert.png)

![חלון החלפת סוללת משאבה](../images/dialogs/pump_battery_change.png) רשומות של פעילות גופנית, הכרזה, שאלה והערה מקבילות לפורטל הטיפולים של Nightscout, והן סוגים מיוחדים של הערות.

בחלון **ניהול**, יש לגלול למטה וללחוץ על **פורטל טיפולים** כדי להציג את הרשומות האלה: **בדיקת רמת סוכר בדם**, **הערה**, **פעילות גופנית**, **שאלה** ו**הכרזה**.

![החלק של פורטל הטיפולים בחלון הניהול](../images/v4/Screens/manage_sheet_careportal.png)

**בדיקת רמת סוכר בדם**, **שאלה** ו**הכרזה** מאפשרים להזין ערך סוכר (ממד סוכר, מהחיישן או ממקור אחר), הערה ואת זמן האירוע. ב**שאלה** וב**הכרזה**, שורת ערך הסוכר מקופלת ומציגה את סוג המדידה ליד הערך: אם משנים את הערך, הסוג משתנה מ**חיישן** ל**מד סוכר**.

![שאלה עם שורת ערך הסוכר המקופלת](../images/dialogs/careportal_question.png)

![חלון בדיקת רמת סוכר בדם](../images/dialogs/careportal_bg_check.png)

**הערה** ו**פעילות גופנית** מאפשרים להזין משך זמן (שורה מקופלת: אפשר להשתמש ב-**-** / **+**, או להקיש על החץ כדי להקליד), הערה ואת זמן האירוע:

![חלון פעילות גופנית](../images/dialogs/careportal_exercise.png)

בכל החלונות האלה (**תיחול/מילוי**, **הכנסת חיישן**, **החלפת סוללת משאבה** ורשומות פורטל הטיפולים), זמן האירוע משתמש באותה שורת **זמן** כמו [חלון האינסולין](#aaps-screens-buttons-insulin) ואשף הבולוס: אפשר להשתמש ב-**-** / **+** כדי להזיז את הזמן בצעדים של 5 דקות (עד שבוע אחד אחורה ועד 12 שעות קדימה), או להקיש על החץ כדי לבחור כל תאריך ושעה.

## סבב אתרי עירוי

**ניהול ← סבב אתרי עירוי** רושם על מפת גוף איפה הוכנסו כל צינורית וכל חיישן, כדי שאפשר יהיה להחליף אתרים: ראו [סבב אתרי עירוי](#Aapsscreens-site-rotation) בדף המשאבות והצינוריות.

**TDD** (המינון היומי הכולל) וכלל האצבע של היחס בין בזאלי לבולוס מוסברים ב[לשונית האינסולין בסטטיסטיקה](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## אינסולין

![מסך האינסולין](../images/manage/insulin_profile.png)

**ניהול ← הגדרות אינסולין** מציג ומנהל את תצורות האינסולין שלכם. כל תצורה מוצגת בכרטיס עם **זמן השיא** ו-**[DIA](#Config-Builder-insulin-dia)** שלה; התצורה שבשימוש מסומנת **פעיל**. מתחת לכרטיס מוצגת עקומת הפעילות. אפשר לערוך את הכינוי, השיא וה-DIA של כל תצורה חוץ מהפעילה: כדי לשנות את האינסולין שבשימוש, יש [להוסיף תצורה חדשה ולהפעיל אותה](#Config-Builder-insulin-change-active).

ראו [משך פעולת האינסולין](#Config-Builder-insulin-dia) כדי ללמוד מה זה ואיך להגדיר אותו.

## סטטוס המשאבה

![מסך המצב של המשאבה הווירטואלית](../images/v4/Pumps/virtual_pump_screen.png)

**ניהול ← משאבה** (או **הגדרות תצורה ← משאבה ← פתיחת תוסף**) מציג את מצב המשאבה: חיבור אחרון, קצב בזאלי בסיסי, סוללה, מכל...

* המידע המוצג תלוי בדגם המשאבה.
* לפרטים, ראו את [דף המשאבות](../Getting-Started/CompatiblePumps.md).

## לולאה, AMA / SMB

**הגדרות תצורה ← לולאה ← פתיחת תוסף** (וגם **הגדרות תצורה ← APS ← פתיחת תוסף**) מציגים פרטים על החישובים של האלגוריתם ועל הסיבה ש-**AAPS** פועל כפי שהוא פועל: ההפעלה האחרונה, הבקשה שנוצרה, והמגבלות. המסך **לולאה** מציג רק את המגבלות שבאמת הגבילו את הבזאלי הזמני או את ה-SMB שניתנו (ואת הסיבה שלולאה סגורה אסורה, אם זה המצב); המסך **APS** מציג את כל המגבלות שנכנסו לחישוב.

החישובים מתבצעים בכל פעם שהמערכת מקבלת קריאה חדשה מה-CGM.

לפרטים נוספים ראו את [החלק על APS בדף הגדרות התצורה](#Config-Builder-aps).

(aaps-screens-profile)=

## פרופיל

![פרופיל](../images/screens/Screenshots_Profile.png)

**ניהול ← פרופיל** (או הקשה על שם הפרופיל במסך הראשי) פותח את מסך הפרופיל: הפרופילים שלכם כקרוסלה של כרטיסים שאפשר להחליק ביניהם, עם לחצנים להוספה, עריכה, שכפול, מחיקה ו**הפעלה** של פרופיל.

הפרופיל מכיל מידע על הגדרות הסוכרת האישיות שלכם. למידע נוסף, ראו את דף ה-**[פרופיל](../SettingUpAaps/YourAapsProfile.md)** המפורט.

## אוטומציה

![אוטומציה](../images/v4/Screens/automation_overview.png)

**ניהול ← אוטומציה** מציג את כללי האוטומציה שלכם. ראו את הדף הייעודי [כאן](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**הגדרות תצורה ← תקשורת ← NSClientV3 ← פתיחת תוסף** מציג את מצב החיבור לאתר Nightscout שלכם: כתובת URL, מצב websocket, תור ויומן של פעולות הסנכרון.

אפשר לשנות את ההגדרות ב[הגדרות NSClient](#Preferences-nsclient).

לפתרון תקלות, ראו [דף](../GettingHelp/TroubleshootingNsClient.md) זה.

(aaps-screens-bg-source)=

## מקור ערכי הסוכר - xDrip, BYODA...

![מסך מקור ערכי הסוכר](../images/screens/Screenshots_BGSource.png)

**הגדרות תצורה ← מקור ערכי הסוכר ← פתיחת תוסף** מציג את היסטוריית קריאות ה-CGM ומאפשר להסיר קריאות במקרה של תקלה (למשל compression low - ערך נמוך שגוי בגלל לחץ על החיישן) או קריאות כפולות.

## היסטוריית טיפולים

יש לפתוח את **התפריט** (☰) ולבחור **היסטוריית טיפולים** כדי לראות, לבדוק ולתקן את כל מה ש-**AAPS** רשם: פחמימות ובולוסים, בזאלים זמניים, יעדים זמניים, החלפות פרופיל, רשומות פורטל טיפולים, שינויי מצב הלולאה ופעולות משתמש. ראו [היסטוריית טיפולים](#aaps-screens-treatments) בדף סקירת הנתונים.

## דפדפן היסטוריה

![דפדפן היסטוריה](../images/v4/Screens/history_browser.png)

יש לפתוח את **התפריט** (☰) ולבחור **דפדפן היסטוריה**.

מאפשר לעיין לאחור בהיסטוריה של **AAPS**. ראו את הדף הייעודי [סקירת הנתונים שלכם > דפדפן ההיסטוריה](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## סטטיסטיקה

![סטטיסטיקה](../images/v4/Screens/statistics.png)

יש לפתוח את **התפריט** (☰) ולבחור **סטטיסטיקה**.

מציג סטטיסטיקה על המינון היומי הכולל (TDD), הזמן בטווח, פרופיל הגלוקוז לאורך היום (AGP) ודפוס מחזור האינסולין, בארבע לשוניות. ראו את הדף הייעודי [סקירת הנתונים שלכם > סטטיסטיקה](#reviewing-statistics).

(aaps-screens-profile-helper)=

## עוזר הפרופילים

יש לפתוח את **התפריט** (☰) ולבחור **עוזר הפרופילים**.

![עוזר הפרופילים](../images/screens/profile_helper.png)

עוזר הפרופילים מאפשר להשוות בין פרופילים וליצור פרופילי התחלה לילדים. ראו [פרופיל AAPS שלכם](../SettingUpAaps/YourAapsProfile.md) - החלקים [בניית פרופיל מאפס לילד](#your-aaps-profile-profile-from-scratch-for-a-kid) ו[השוואה בין שני פרופילים](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## ווידג'טים למסך הבית

**AAPS** מציע חמישה ווידג'טים שאפשר להוסיף למסך הבית של הטלפון, כדי לראות את הנתונים בלי לפתוח את האפליקציה. ראו את הדף הייעודי [ווידג'טים למסך הבית](../DailyLifeWithAaps/Widgets.md).

![ווידג'טים של AAPS במסך הבית](../images/widgets/home_widgets_full_circle_small.png)