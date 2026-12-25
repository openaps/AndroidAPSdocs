(v4-changes)=
# מה השתנה ב-AAPS v4

דף זה מרכז את **השינויים בהתנהגות** החשובים בין **AAPS** v3 ל-v4 — דברים שעובדים אחרת, שעברו למקום אחר או שהוסרו — כדי שמשתמשים קיימים יידעו למה לצפות כשהם מעדכנים. ראו גם את [הערות הגרסה](ReleaseNotes.md) ואת [מדריך העדכון](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 הוסר

**AAPS** v3 הגיע עם **שני** תוספים לסנכרון עם Nightscout:

- **NSClient** — הלקוח הישן (ה-API הישן של Nightscout מסוג REST / socket.io, שנקרא גם *"v1"*), וגם
- **NSClientV3** — הלקוח עבור **API v3** החדש יותר של Nightscout.

ב-**AAPS** v4 התוסף הישן **NSClient (v1)** **הוסר**. לסנכרון עם Nightscout נשאר רק **NSClientV3**.

```{admonition} What you need to do
:class: important
אם אתם (או העוקב שלכם ב-**AAPSClient**) עדיין מסנכרנים עם התוסף הישן **NSClient (v1)**, יש לעבור ל-**NSClientV3** לפני העדכון או אחריו:

- יש לפתוח את **[הגדרות תצורה](../SettingUpAaps/ConfigBuilder.md) ← תקשורת ← NSClientV3**.
- יש להזין את **כתובת ה-URL של Nightscout** ואת **אסימון הגישה** (NSClientV3 משתמש באסימון גישה, *לא* ב-API secret הישן — ראו [יצירת אסימון](https://nightscout.github.io/nightscout/security/#create-a-token)).
- אתר ה-Nightscout שלכם חייב לתמוך ב-**API v3** (Nightscout 15 ומעלה). From **AAPS** 4.0.2 it must be Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).
- Websockets הם **חובה** לשליטה מרחוק מ-**AAPSClient**, בשני הטלפונים. From **AAPS** 4.0.2 there is no setting for them, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Data that **NSClient (v1)** wrote to Nightscout is not taken by **Full sync**, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
```

השינוי משפיע רק על האופן שבו האפליקציה מתקשרת עם Nightscout; הנתונים שלכם ב-Nightscout לא משתנים.

---

## הסרגל התחתון: טיפולים, תרחישים וניהול

ב-**AAPS** v3 עברו בין חלקי האפליקציה באמצעות שורה של **לשוניות** (סקירה, פעולות, טיפולים, …), וכמה תכונות היו **תוספים** שהופעלו בבונה התצורה (Config Builder) (**פעולות**, **אוטומציה**, **מזון**, …).

ב-**AAPS** v4 הלשוניות הוסרו, וגם תיבת הסימון עם סמל העין בבונה התצורה, שהציגה תוסף כלשונית. המסך הראשי הוא **מסך הסקירה**, ו**סרגל הניווט התחתון** פותח שלושה חלונות. **פעולות, אוטומציה ומזון כבר אינם תוספים** — אין מה להפעיל ב[הגדרות תצורה](../SettingUpAaps/ConfigBuilder.md) (השם החדש של בונה התצורה); הפונקציות שלהם נמצאות עכשיו בחלונות האלה.

(v4changes-treatments)=
### טיפולים — הזנה ומתן

בחלון **טיפולים** רושמים או נותנים טיפול: **אשף בולוס**, **אינסולין** (בולוס ידני), **פחמימות**, **טיפול** (אינסולין ופחמימות יחד), **כיול**, **CGM** (פתיחת אפליקציית ה-CGM, אם הוגדרה) וה**[אשפים המהירים](../DailyLifeWithAaps/QuickWizards.md)** שלכם.

![חלון הטיפולים בסרגל התחתון](../images/v4/BehavioralChanges/treatments_sheet.png)

ב**שעון Wear OS** מזינים את אותם טיפולים מתוך **תפריט AAPS** של השעון (אשף בולוס / מחשבון, פחמימות ממושכות, טיפול, …):

![פעולות הטיפול בתפריט AAPS של השעון](../images/v4/BehavioralChanges/treatments_watch.png)

### תרחישים

ההגדרות המוכנות שלכם למצבים שונים — ראו [תרחישים](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### ניהול — ניהול והפעלה

בחלון **ניהול** מנהלים ומפעילים את כל השאר: **[פרופיל](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **הגדרות אינסולין** (הגדרות האינסולין שלכם), **[יעד זמני](../DailyLifeWithAaps/TempTargets.md)**, הגדרות מוכנות של **[אשף מהיר](../DailyLifeWithAaps/QuickWizards.md)**, **[תרחישים](../DailyLifeWithAaps/Scenes.md)**, **אוטומציה**, **מזון**, **סבב אתרי עירוי**, **משאבה**, **[לקוחות מורשים](../RemoteFeatures/ClientMasterControl.md)** — וגם פעולות המשאבה שהיו בלשונית *Actions* (פעולות): **בולוס ממושך**, **ביטול בזאלי זמני**, **תיחול/מילוי**, **הכנסת חיישן**, **החלפת סוללת משאבה**.

![חלון הניהול בסרגל התחתון](../images/v4/BehavioralChanges/manage_sheet.png)

כל כללי האוטומציה ורשומות המזון הקיימים שלכם נשמרים; השתנתה רק הדרך להגיע לתכונות האלה.

(screens-action-tab)=
#### לאן נעלמה הלשונית Actions?

ב-**AAPS** 3.x הייתה לשונית "Actions" (פעולות). ב-**AAPS** 4 הפונקציות שלה נמצאות במקומות אחרים:

* **החלפת פרופיל** ו**אחוז הפרופיל**: יש להקיש על [שם הפרופיל](#aaps-screens-profile--target) במסך הראשי, או **ניהול ← פרופיל**. ראו [שינוי אחוז הפרופיל](#ProfileSwitch-change-percentage).
* **יעד זמני**: יש ללחוץ על [היעד](#aaps-screens-profile--target) במסך הראשי, או **ניהול ← יעד זמני**.
* **תיחול/מילוי**, **הכנסת חיישן**, **בדיקת רמת סוכר בדם** ושאר רשומות פורטל הטיפולים: ב[לוח המצב](#aaps-screens-careportal) המורחב, בחלון **ניהול**, או כלחצני [הפעלה מהירה](../DailyLifeWithAaps/QuickLaunch.md).
* **דפדפן היסטוריה**, **סטטיסטיקה** (TDD): ב**תפריט** (☰).

```{admonition} Profile switch and profile percentage
:class: note
ב-**AAPS** v3, לחיצה ארוכה על שם הפרופיל פתחה את חלון החלפת הפרופיל (אחוזים, משך, יעד זמני לפעילות). ב-**AAPS** v4 יש **להקיש** על שם הפרופיל (או **ניהול ← פרופיל**), ואז להקיש על הלחצן העגול **▶** בפינה התחתונה של המסך כדי לפתוח את אותן הגדרות. ראו [שינוי אחוז הפרופיל](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## ההגנה על הגדרות נועלת עכשיו גם את מסכי הניהול

ב-**AAPS** v3, [ההגנה על הגדרות](#Preferences-settings-protection) ביקשה סיסמה רק כשפתחו את ההגדרות. עדיין היה אפשר להוסיף או לערוך פרופילים בלשונית **Local Profile** (פרופיל מקומי) בלי סיסמה.

ב-**AAPS** v4, ההגנה על הגדרות חלה גם על עריכה במסכי הניהול: **פרופיל**, **הגדרות אינסולין**, **יעד זמני** ו**אשף מהיר**. אם ההגדרות שלכם נעולות, המסכים האלה נפתחים **לקריאה בלבד**:

- אפשר לעיין ברשומות, ללחוץ על **▶ הפעלה** או להשתמש בהן.
- הלחצנים **הוספה / עריכה / שכפול / מחיקה** **מוסתרים**. רק **✏️ העיפרון** בסרגל העליון מראה שאפשר לבטל את הנעילה ולערוך.

![מסך הפרופיל במצב קריאה בלבד — רק הפעלה בתחתית, והעיפרון בסרגל העליון](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
כדי להוסיף, לערוך, לשכפל או למחוק רשומה, יש להקיש על **✏️ העיפרון** בסרגל העליון ולהזין את סיסמת ההגדרות (או להשתמש בזיהוי ביומטרי). הלחצנים מופיעים.

אם אין צורך להגן על ההגדרות, אפשר לכבות את ההגנה על הגדרות ב-**הגדרות ← הגנה בסיסמאות**.
```

---

(v4changes-active-insulin)=
## אי אפשר לערוך את האינסולין שבשימוש

ב-**AAPS** v3 היה אפשר לשנות בכל עת את ה-DIA של האינסולין שבשימוש.

ב-**AAPS** v4, האינסולין שמסומן **פעיל** ב**ניהול ← הגדרות אינסולין** מוצג באפור: אי אפשר לערוך או למחוק אותו.

בשדרוג, **AAPS** שומר את האינסולין ואת ה-DIA שכבר נשמרו בהחלפות הפרופיל שלכם מ-v3. אם הוא מוצא רשומות ישנות יותר שבהן האינסולין ידוע אבל ה-DIA לא ידוע, הוא משתמש עבורן ב-DIA ברירת מחדל ומציג הודעה פעם אחת, למשל *בנתונים ישנים יותר לא נרשם משך פעולת אינסולין, לכן נרשמו 9.0 שעות עבור ליומג'ב. יש לבדוק את הגדרות האינסולין שלכם — נתונים שכבר הועברו לא מתעדכנים לאחר מכן.* כשההודעה מופיעה, יש לבדוק את הגדרות האינסולין.

When you [import settings](#ExportImportSettings-import-from-aaps-3) exported from **AAPS** 3.x, the insulin of that backup is not imported. After the import, check the insulin marked **ACTIVE** in **Manage → Insulin settings**.

```{admonition} What you need to do
:class: important
כדי לשנות את ה-DIA או את השיא, יש להוסיף אינסולין חדש עם **+**, לשנות אותו, לשמור אותו וללחוץ על **▶ הפעלה**. ראו [שינוי האינסולין שבשימוש](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## שליטה מרחוק מ-AAPSClient דורשת צימוד

ב-**AAPS** v3, **AAPSClient** שלט ב-**AAPS** על ידי כתיבת טיפולים של פורטל הטיפולים ל-Nightscout, ולא יכול היה לתת בולוס.

ב-**AAPS** v4, מכשיר הלקוח והטלפון הראשי **מצומדים** פעם אחת, וכל פקודה חתומה. הטלפון הראשי בודק ומאשר כל פקודה, ומכשיר לקוח יכול עכשיו גם לתת בולוס.

- לכל מכשיר לקוח יש **[תפקיד](#client-master-control-roles)** שמגביל מה מותר לו לעשות.
- Treatments and changes typed directly into Nightscout (the website, other apps) are no longer applied, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- כל מכשיר לקוח מקבל **[אסימון Nightscout משלו](#client-master-control-own-token)**, רק עם ההרשאות שהוא צריך.

```{admonition} What you need to do
:class: important
On the main phone, turn on **Allow client control** (it is off by default). Pair each **AAPSClient** with the main phone: see [Master ↔ Client control](#client-master-control). כאשר בטלפון הראשי יש אסימון מנהל (admin), הטלפון הראשי מציג קוד QR שמגדיר את מכשיר הלקוח ומצמד אותו בסריקה אחת. אם הזנתם בעבר טיפולים באתר של Nightscout, יש להזין אותם מעכשיו במכשיר לקוח מצומד.
```

---

(v4changes-nightscout-upload-only)=
## The main phone only uploads to Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 you could choose in the NSClient settings what **AAPS** uploads to Nightscout and what it takes from it. While client control was on, the main phone was in *hardened mode* and took no changes from Nightscout.

From **AAPS** 4.0.2 this is the only way the main phone works:

- The main phone **uploads** all its data to Nightscout, BG included. The settings "**Upload data to NS**", "**Upload BG data to NS**" (in the BG source), all "**Receive ... from NS**" settings and "**Use websockets**" are removed.
- It takes from Nightscout only BG (when **NSClient BG** is its BG source), the food list, and the data of a **Full sync**. Treatments, temp targets, profile changes, running mode changes and deletes made on the Nightscout website or in other apps are not applied.
- **Allow client control** is **off** by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings under **Remote control**. A main phone that already has paired clients keeps it on.
- The main phone keeps a websocket open only while **Allow client control** is on or Nightscout is its BG source. Otherwise it checks Nightscout every 5 minutes, and Nightscout alarms and announcements are not shown.
- **Full sync** takes only the data that an **AAPS** master wrote to Nightscout. Data from other apps, and data written through the old Nightscout API v1 (for example by **NSClient (v1)** or the Nightscout profile editor), is not taken. To take everything once, put an empty file named `full_sync_all` in `AAPS/extra` before you start **Full sync**. See [What the master takes from Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** takes everything from Nightscout, as before.

After the update, **AAPS** and **AAPSClient** show a notification once that explains the change. A new install does not show it.

```{admonition} What you need to do
:class: important
If you used to enter treatments, temp targets or profile changes on the Nightscout website or in other apps, use a paired **AAPSClient** instead: turn on **Allow client control** on the main phone and pair the client, see [Master ↔ Client control](#client-master-control).
```

---

(v4changes-food-sync)=
## Food is shared through Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 the food list came from Nightscout only with a **Full sync**, and a food change made in **AAPS** did not go to Nightscout.

From **AAPS** 4.0.2:

- A food that is added or changed in Nightscout comes to **AAPS** without a **Full sync**.
- The main phone uploads its food changes to Nightscout. It is the only phone that writes food to Nightscout.
- A paired **AAPSClient** with the role **Caregiver** or higher changes food through the main phone, as it changes the other records. When the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only.
- A food that is deleted in Nightscout (not in **AAPS**) can stay on the main phone. Remove foods in **AAPS**.
- **AAPS** needs Nightscout **15.0.9** or newer. With an older Nightscout, a change from **AAPS** can fail for a food that was made in the Nightscout food editor, and the food editor still shows foods that **AAPS** removed. **AAPS** then shows the notice *"Nightscout … is not supported"*. The synchronization continues.

```{admonition} What you need to do
:class: important
Update your Nightscout site to version 15.0.9 or newer before you update **AAPS**, see [updating your site](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## ערכי סוכר כפולים מעבירים עכשיו את הלולאה למצב השהיה עקב ערך סוכר נמוך

כאשר **AAPS** מקבל את אותו ערך סוכר פעמיים (סימן אזהרה אדום על קיצור הדרך של מקור ערכי הסוכר בסרגל התחתון), הוא לא יכול לחשב את המגמה באופן אמין, ולכן הוא מפסיק לתת אינסולין לתיקון.

ב-**AAPS** v3 זה קרה בשקט ברקע: הלולאה עדיין הוצגה כ**לולאה סגורה**, אף שכבר לא יכלה לתקן.

ב-**AAPS** v4 השינוי גלוי. לולאה סגורה עוברת למצב **השהיה עקב ערך סוכר נמוך**, וחלון הלולאה מסביר את הסיבה: *"במצב LGS עקב ערכים כפולים במקור נתוני הסוכר"*. **AAPS** עדיין יכול להפחית או להשהות את הבזאלי כדי להגן עליכם מפני ערכים נמוכים.

```{admonition} What you need to do
:class: important
יש למצוא ולהסיר את הערכים הכפולים — ראו [סימן אזהרה של ערכי הסוכר](#aaps-screens-bg-warning-sign).

אחרי שהם הוסרו, **AAPS** נשאר במצב **השהיה עקב ערך סוכר נמוך**. הוא לא חוזר ל**לולאה סגורה** מעצמו: יש ללחוץ לחיצה ארוכה על סמל הלולאה ולבחור שוב **לולאה סגורה**.
```

---

(v4changes-tidepool)=
## Tidepool: הנתונים מוצגים עכשיו תחת שם המכשיר AAPS

ב-**AAPS** v3, הנתונים שהועלו ל-[Tidepool](../SettingUpAaps/Tidepool.md) הוצגו ב-Tidepool תחת שם מכשיר אחר.

ב-**AAPS** v4, הנתונים מוצגים תחת שם המכשיר **AAPS**. אחרי העדכון, **AAPS** מתחיל מערך נתונים חדש ב-Tidepool. הנתונים הישנים שלכם נשארים ב-Tidepool תחת שם המכשיר הישן.

```{admonition} What you need to do
:class: important
בדרך כלל אין צורך לעשות דבר: הנתונים החדשים פשוט מופיעים תחת **AAPS**.

**אין** להפעיל "**סנכרון מלא**" כל עוד הנתונים הישנים עדיין נמצאים ב-Tidepool: אחרת אותם נתונים יופיעו שם פעמיים. אם רוצים את כל הנתונים תחת השם החדש, יש ללחוץ קודם על הלחצן "**מחיקת כל הנתונים**" ב[מסך Tidepool](#tidepool-menu) (הוא מוחק גם את הנתונים הישנים ש-**AAPS** העלה), ואחר כך להפעיל "**סנכרון מלא**". אפשר להעלות שוב רק את הנתונים שעדיין שמורים ב-**AAPS** בטלפון שלכם.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
