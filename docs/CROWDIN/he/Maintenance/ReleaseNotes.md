
# הערות גרסה

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

כדי לעדכן לגרסה חדשה, יש לפעול לפי ההוראות ב[מדריך העדכון](UpdateToNewVersion.md). סעיף פתרון התקלות בדף מדריך העדכון מתייחס גם לקשיים הנפוצים ביותר בעת עדכון **AAPS**.

```{admonition} Upgrading from AAPS v3?
:class: tip
ראו [מה השתנה ב-AAPS v4](V4Changes.md) לשינויים העיקריים בהתנהגות — תכונות שעברו מקום, ששמן שונה או שהוסרו.
```

תקבלו הודעה כזו כשעדכון חדש יהיה זמין:

![מידע על העדכון](../images/AAPS_LoopDisable90days.png)

אם לא תעדכנו עד תאריך התפוגה, **AAPS** יעבור ללולאה פתוחה.

ראו [סוף התמיכה](EndOfLife.md) לתאריכי הסיום של גרסאות AAPS.

**אל תתעלמו מההודעה.** גרסאות חדשות של **AAPS** מספקות תיקוני בטיחות חשובים. לכן כל משתמשי **AAPS** חייבים לעדכן לגרסה האחרונה בהקדם האפשרי. זהו מאמץ לשפר את הבטיחות של כל משתמש **AAPS** ושל קהילת ה-DIY. תודה על ההבנה.

(maintenance-android-version-aaps-version)=

## גרסת Android וגרסת AAPS

אם הטלפון החכם שלכם משתמש בגרסת Android ישנה מ-Android 12, לא תוכלו להשתמש ב-AAPS v3.4 ומעלה, מכיוון שנדרשת לפחות Android 12.

כדי לאפשר למשתמשים עם Android ישן להשתמש בגרסה ישנה יותר של AAPS, פורסמו גרסאות חדשות שמשנות רק את בדיקת הגרסה. לא נכללים שיפורים אחרים.

יש למצוא את גרסת ה-Android שלכם בטבלה שלמטה ולהשתמש בגרסת **AAPS** המתאימה. הקוד מורד מ-<https://github.com/nightscout/AndroidAPS> מהענף שמוצג.

| גרסת ה-Android שלכם | גרסת AAPS לשימוש | ענף להורדה                                                       |
| ------------------- | ---------------- | ---------------------------------------------------------------- |
| Android 12 ומעלה    | הגרסה האחרונה    | [master](https://github.com/nightscout/AndroidAPS) (ברירת מחדל)  |
| Android 11          | **3.3.2.1**      | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10       | **3.2.0.4**      | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8           | **2.8.2.1**      | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7           | **2.6.2**        | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## גרסת WearOS

- AAPS דורש WearOS 3.0, 3.2 או 3.5 (Android 11, רמת API 30) או חדשה יותר. שעוני WearOS 2 אינם נתמכים.

```{tip}
ל-WearOS 5, רמת API 34 (Android 14), יש [מגבלות](#BuildingAapsWearOs-WearOS5).
```

גרסאות עם כותרת הן הגרסה האחרונה לכל גרסת Android (ראו בטבלה למעלה). שאר הגרסאות מופיעות ביניהן, עם ההערות שלהן או עם קישור אליהן ב-GitHub.

(latestrelease)=

(version402)=

## גרסה 4.0.2

Release date: 29-12-2026

4.0.2 משנה את האופן שבו הטלפון הראשי משתמש ב-Nightscout. יש לקרוא את [הטלפון הראשי רק מעלה נתונים ל-Nightscout](#v4changes-nightscout-upload-only) לפני העדכון.

גרסה 4.0.2 דורשת **Nightscout 15.0.9** ומעלה. יש לעדכן קודם את Nightscout, ראו [המזון משותף דרך Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
הטלפון הראשי כבר לא מקבל טיפולים, יעדים זמניים, שינויי פרופיל או שינויים במצב ההפעלה שהוזנו באתר Nightscout או באפליקציות אחרות. כדי לבצע שינויים מטלפון אחר, יש להשתמש ב-[AAPSClient](../RemoteFeatures/ClientMasterControl.md) מצומד ולהפעיל את **מתן אפשרות לשליטה ממכשיר לקוח** בטלפון הראשי.
```

**חדש**

- Wear OS 6 @olorinmaia @t1dude:
  - [Overview watchface](#wearos-overview-watchface): a simple watchface that looks like the overview on the phone
  - The watchfaces are cards with a preview on the **Wear** screen of the phone ([the watchface AAPS installs](#wearos-aaps-v4-watchface))
  - New complication **Reservoir** ([Complications](#Watchfaces-complications))
  - The **Target** complication can be a [side bar](#wearos-overview-watchface-side-bars) of the Overview watchface, with the time left of a temporary target
- Wear OS: a [Temp Target picker](#WearOsSmartwatch-temp-target-picker) with all presets of the phone, also the ones you made yourself. The Temp Target tile can show your own presets @olorinmaia

**שינויים**

- Nightscout @MilosKozak:
  - הטלפון הראשי תמיד מעלה את כל הנתונים שלו, כולל ערכי הסוכר. ההגדרות להעלאה, לקבלת נתונים מ-Nightscout ול-websockets הוסרו ([העדפות](#Preferences-nsclient-synchronization))
  - הטלפון הראשי לוקח מ-Nightscout רק ערכי סוכר (כאשר Nightscout הוא מקור ערכי הסוכר), את רשימת המזון ואת הנתונים של סנכרון מלא. מה שנקרא מצב מוקשח פועל עכשיו תמיד ([מה המכשיר הראשי לוקח מ-Nightscout](#client-master-control-hardened-mode))
  - **מתן אפשרות לשליטה ממכשיר לקוח** כבוי כברירת מחדל, גם במצב פשוט. ההגדרה נמצאת ב**ניהול → לקוחות מורשים** ובהגדרות NSClient. בטלפון ראשי שיש לו מכשירי לקוח מצומדים ההגדרה נשארת מופעלת
  - הטלפון הראשי משאיר websocket פתוח רק כאשר השליטה ממכשיר לקוח מופעלת או כאשר Nightscout הוא מקור ערכי הסוכר; אחרת הוא בודק את Nightscout כל 5 דקות
  - סנכרון מלא לוקח רק את הנתונים שמכשיר AAPS ראשי כתב. הקובץ `full_sync_all` בתיקייה `AAPS/extra` גורם לסנכרון מלא אחד לקחת הכול ([פתרון תקלות ב-NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - הודעה מסבירה את השינוי פעם אחת אחרי העדכון, בטלפון הראשי וב-AAPSClient
  - נדרש Nightscout 15.0.9 ומעלה. עם Nightscout ישן יותר, AAPS מציג הודעה ([המזון משותף דרך Nightscout](#v4changes-food-sync))
- מזון @MilosKozak:
  - מזון שנוסף או השתנה ב-Nightscout מגיע ל-AAPS בלי סנכרון מלא (#5675)
  - הטלפון הראשי מעלה את שינויי המזון שלו ל-Nightscout. AAPSClient מצומד עם התפקיד 'טיפול' משנה מזון דרך הטלפון הראשי ([המזון משותף דרך Nightscout](#v4changes-food-sync))
- [תרחישים](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - תרחיש שפועל שולט ביעד הזמני ובפרופיל: לא ניתן לשנות אותם מחוץ לתרחיש, חוץ מיעד זמני להיפוגליקמיה ([מה לא ניתן לשנות כל עוד תרחיש פועל](#scenes-locks))
  - ניתן לשנות את התרחיש שפועל בזמן שהוא פועל; אחוז הפרופיל שלו משתנה בצעדים של 5 ([שינוי התרחיש שפועל](#scenes-change-running))
  - הכרטיס **מתמשך** מפעיל תרחיש מערכים שאתם מגדירים לזמן מוגבל, בלי לשמור אותו ברשימת התרחישים שלכם ([התרחיש המתמשך](#scenes-ongoing))
  - תרחיש שומר ערך יעד משלו. **טעינת יעד מתוך** מעתיק את היעד של הגדרה מוכנה של יעד זמני
- [אוטומציה](../DailyLifeWithAaps/Automations.md): פעולה חדשה **עצירת תרחיש** @olorinmaia
- המסך הראשי @MilosKozak:
  - אזור מצב חדש: מצב ההפעלה מצויר סביב מעגל הסוכר, ושבבים מציגים במילים מה הלולאה עושה עם האינסולין עכשיו ואת הרגישות ([אזור המצב](#aaps-screens-profile--target))
  - הסרגל העליון מוסתר בכל פריסה. לחצן תפריט ולחצן הגדרות נשארים ליד תגית הפרופיל
  - ה[ווידג'טים](../DailyLifeWithAaps/Widgets.md) **ווידג'ט AAPS** ו**מעגל סוכר AAPS** נראים כמו אזור המצב של המסך הראשי
- [הגדרות תצורה](#configuration-v4): כרטיס אחד לכל קטגוריה. הקשה על תוסף פותחת אותו, לחצן ההחלפה מחליף אותו @MilosKozak
- הגדרות: באנר מודיע כאשר המצב הפשוט מסתיר הגדרות ([מצב פשוט](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - AAPS checks the serial number and firmware of the pump at pairing
  - Only the bolus speeds 1.5 U/min and 3 U/min are offered: at a faster speed the pump gives only a part of the bolus. A faster speed that was chosen before is set to 3 U/min (#5869)
  - A reservoir or battery change with the old infusion set has a step to purge the air before the pump goes back on the base plate (#5854)
  - Automations on a low reservoir level no longer run at app start, while the level is not known yet (#5768)
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - The hourly and daily maximum insulin are in units of insulin, also with a concentrated insulin. With U200 the patch stopped at twice the value before
  - The patch change wizard switches to the chosen insulin at the insulin step, before the prime
  - A patch that stops insulin delivery by itself during the activation is activated, and the last screen says why it stopped
- ייצוא הגדרות באמצעות [אוטומציה](../DailyLifeWithAaps/Automations.md): הפעולה ממתינה להעלאה לענן ונכשלת כאשר מקום שנבחר נכשל @MilosKozak
- עוזר הפרופילים: גיל מעל 18 מקבל את הפרופיל של גיל 18 (#5689) @MilosKozak

**תורמים**

@MilosKozak @olorinmaia @Philoul @t1dude

רשימת השינויים המלאה: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## גרסה 4.0.1

תאריך פרסום: 30-11-2026

4.0.1 היא בעיקר גרסת תיקונים ל-4.0.0. מומלץ לעדכן.

**חדש**

- [המסך הראשי](#the-homescreen): עיצוב רגוע יותר. ערך הסוכר נשאר בראש המסך, הבזאלי, ה-SMB והטיפולים מצוירים על גרף הסוכר, קווים שקטים יותר ורשת מנוקדת @MilosKozak
- [חיפוש כללי](../DailyLifeWithAaps/GlobalSearch.md): חיפושים אחרונים, ואפשר למחוק כל אחד מהם @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (מחוץ לארה"ב) דרך קורא התראות @BernhardRo
- xDrip: המקור Libre 3 מזוהה כ-Libre 3 @ahaarrestad
- [סטטיסטיקה](../Maintenance/Reviewing.md): eA1c ו-GMI גם ב-mmol/mol; PGR משתמש בנוסחה מהמאמר @MilosKozak
- משאבות: אפשר להסיר משאבה שכבר לא עונה @MilosKozak
- DanaR: אפשרות למכל נמוך @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): תיחול/מילוי חזר @MilosKozak
- [תרחישים](../DailyLifeWithAaps/Scenes.md): יעד זמני בתבנית שינה @MilosKozak
- שפה: נוספה עברית @MilosKozak

**תיקונים**

- משאבות @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: בולוס, בזאלי זמני או בולוס ממושך שהתשובה עליהם אבדה נבדקים במשאבה, ובולוס שנעצר נספר רק לפי מה שניתן בפועל
  - Dana RS/i: הצימוד כבר לא נכשל בגלל צימוד ישן או בגלל תשובה שנייה לבדיקת המשאבה
  - Omnipod DASH: בולוס של 16.15 U כבר לא נדחה
  - כתיבת פרופיל: כתיבה שהמשאבה לא ביצעה לא מדווחת כבוצעה
  - [החלפת אינסולין](../AdvancedOptions/InsulinConcentration.md): התראה, וללא מתן מנות, עד שהמשאבה מקבלת את הריכוז החדש
  - Combo: כל נעילה בעקבות שגיאת משאבה מסתיימת אחרי פרק הזמן שנקבע לה
- [Carelevo](../CompatiblePumps/CareLevo.md): מדריך מילוי האינסולין משתמש ב-1 mL, כמו באפליקציה הרשמית @Kisu-Choi
- לולאה וחישוב @MilosKozak:
  - [רגישות דינאמית](../DailyLifeWithAaps/DynamicISF.md): TDD של 0 כבר לא עוצר את הלולאה
  - שגיאה בשלב של גרף או ביומן AMA כבר לא גורמת לדילוג על ריצת הלולאה
  - AutoISF: טווח סוכר ליחס מתן SMB מוצג ביחידות של הפרופיל
  - Autotune: תיקונים לבולוסים ממושכים, לימים בלי ערכי סוכר ולנקודות ISF שבהן אין אינסולין פעיל
- Nightscout ומכשירי לקוח @MilosKozak:
  - טיפול שגוי אחד כבר לא עוצר את הסנכרון, ומשכי זמן "ללא סיום" נשמרים
  - רווח בכתובת של Nightscout כבר לא גורם לקריסת האפליקציה
  - AAPSClient ששודרג שומר את ה-DIA של הרשומות שלו
  - מכשיר לקוח שהפסיק להעלות נתונים כבר לא מציג את רמת הסוללה האחרונה שלו
  - המכל יכול להיות "לא ידוע", במקום 0, ב-Nightscout, בשעון ובאוטומציה
- הגנה והגדרות @MilosKozak:
  - בקשת אימות אחת לכל הבקשות, הסיסמה הראשית תמיד עובדת, וטביעת אצבע מתבקשת שוב כשהמערכת עצרה אותה
  - מאגר ההגדרות: כתיבה בטוחה יותר וטיפול בטוח יותר ב-Keystore
  - החלפת מצב של תוסף דורשת את סיסמת ההגדרות, גם מתוך החיפוש (ראו [הגדרות תצורה](../SettingUpAaps/ConfigBuilder.md))
  - תקשורת SMS נשארת מופעלת אחרי שדרוג מ-3.x
  - ייבוא: האינסולין מגיבוי של 3.x נוסף לרשימת סוגי האינסולין
- התראות: הצליל נפסק כשמסירים בהחלקה התראה דחופה שאין לה פעולות @jbr7rr
- אוטומציה: תנאי סוכר חדש מתחיל בערך הנמוך ביותר, ובחירה בעורך הטריגרים מוצגת מיד @sashasochka @olorinmaia
- גרפים: הגרפים שמתחת לגרף הסוכר עוקבים אחרי הזום של גרף הסוכר גם כשיש מעט היסטוריה @olorinmaia; הערך החדש ביותר כבר לא חסר @MilosKozak
- בוחר האתרים: שמות המיקומים מתורגמים @olorinmaia
- המסך הראשי: צבעים של רמות הסטטוס, לחצני קלט עם גלילה, טקסט ב-Now bar של Samsung @premnirmal
- אין הבזק לבן במעבר בין מסכים @mcnelson
- מזון מ-NS: ערך עשרוני כבר לא גורם לאובדן של כל רשימת המזון @Philoul
- שפות מימין לשמאל: הגרפים נשארים משמאל לימין, והדלתא שומרת על הסימן שלה מלפנים @MilosKozak
- ערכי הסוכר מעוגלים, לא קטומים @MilosKozak
- הרבה תיקונים קטנים יותר במסכים: חלונות נמוכים, שמות ארוכים, מצב לרוחב, ערכת נושא בהירה @MilosKozak
- תרגומים: תודה לכל המתרגמים ב-Crowdin

**תורמים**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

רשימת השינויים המלאה: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**גרסה 4.0.0**

תאריך פרסום: 31-10-2026

**תכונות חדשות**

- ממשק משתמש חדש: אפליקציית הטלפון נבנתה מחדש ב-Jetpack Compose @MilosKozak
- [חיפוש כללי](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- מעבר ל-Kotlin Multiplatform, לקוח למחשבי Windows, Mac ו-Linux ול-iOS @MilosKozak
- [תרחישים](../DailyLifeWithAaps/Scenes.md): שמירה של קבוצת פעולות והרצה שלהן יחד @MilosKozak
- [שליטה בין מכשיר ראשי ↔ מכשיר לקוח](../RemoteFeatures/ClientMasterControl.md): שליחת פקודות מטלפון לקוח למכשיר הראשי @MilosKozak
  - [תפקידי לקוח](#client-master-control-roles): קריאה בלבד, ארוחות, טיפול או ניהול לכל לקוח @MilosKozak
  - [מצב מוקשח](#client-master-control-hardened-mode): כששליטת הלקוח מופעלת, המכשיר הראשי מקבל שינויים רק מלקוחות מצומדים @MilosKozak
  - צימוד עם קוד QR שגם מגדיר את Nightscout בלקוח, או עם PIN; סוד הצימוד מוחלף מיד לאחר הצימוד @MilosKozak
  - [אסימון Nightscout נפרד](#client-master-control-own-token) לכל לקוח, רק עם ההרשאות שהלקוח צריך @MilosKozak
- תמיכה ב[ריכוז האינסולין](../AdvancedOptions/InsulinConcentration.md) (U200, U500) במשאבות, באשף ובפרופילים @Philoul @MilosKozak
- ניהול אינסולין: קטלוג אינסולינים, כינויים, בחירה בפרופיל ובאשף @Philoul
- תוסף כיול @MilosKozak
- [החלקה](../CompatibleCgms/SmoothingBloodGlucoseData.md): מסנן קלמן Unscented (UKF) @piecycle
- [פעולות אוטומציה](#automations-automation-action) חדשות: **שינוי החלקה** @olorinmaia, וגם **הרצת**, **הפעלת** או **השבתת תרחיש** @MilosKozak
- [סבב אתרי עירוי](#Aapsscreens-site-rotation): מעקב אחר אתרי העירוי והחלפה ביניהם @Philoul @MilosKozak
- עבודה מחדש על [Autotune](../AdvancedOptions/Autotune.md) @Philoul
- [ווידג'טים](../DailyLifeWithAaps/Widgets.md) חדשים @MilosKozak @t1dude
- נגישות: אפליקציית הטלפון עובדת עם קורא מסך - פקדים עם שמות, מצב שמוקרא בקול, תיאורי גרפים וכותרות למעבר מהיר @MilosKozak
- [ייבוא הגדרות](../Maintenance/ExportImportSettings.md): אפשר לשמור את הגדרות המשאבה @MilosKozak
- ההודעה הקבועה משתמשת ב-live updates של Android, עם תמיכה ב-Now bar של Samsung ועם הדלתא @premnirmal
- גרף BG: [לחיצה ארוכה](#aaps-screens-graph-press-and-hold) כדי לראות את הערכים בנקודת קריאה, בכל גרף במסך הסקירה @t1dude @olorinmaia
- שיפורי ביצועים @MilosKozak
- פחמימות ממושכות אוטומטיות באשף בולוס @MilosKozak

**מכשירים חדשים**

- **CareLevo**: [מנהל התקן למשאבה](../CompatiblePumps/CareLevo.md) חדש @Kisu-Choi @MilosKozak
- **Dana-i2**: תמיכה @MilosKozak
- **Instara**: מקור CGM חדש @leohunt

**שיפורים במנהלי ההתקנים של המשאבות**

- מסכי הסקירה של המשאבות נבנו מחדש עבור Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn ו-Equil @MilosKozak
- **Omnipod DASH**: קודי Ref בסגנון PDM ותיאורי תקלות קריאים, פיצוי סחיפה פועל תמיד, דיווח טוב יותר על סוג הבולוס @nl-ruud
- **Omnipod**: מועד סיום סופי (hard-end) ל-Dash & Eros @mcnelson
- **DanaR, RS**: אמולטור משאבה לבדיקות @MilosKozak
- **Equil**: אמולטור משאבה לבדיקות @MilosKozak
- תיקונים רבים במשאבות ובלולאה @MilosKozak ואחרים

**Wear OS**

- [אפליקציית השעון](../WearOS/WearOsSmartwatch.md) נבנתה מחדש ב-Compose, אריחים ו-complications חדשים, התקנה אוטומטית של פני השעון (Watch Face Push) ב-Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface זמין ל-WearOS 6.0 (GW7, GW8, GW9...) עם פני שעון ייעודיים בפורמט WFF @Philoul @olorinmaia
- CustomWatchface יכול כעת לכלול 5 משבצות Complication שניתן להתאים אישית (תכונה חדשה שזמינה רק לשעונים ישנים יותר) @Philoul
- [פני שעון WFF חדשים המבוססים על complications של AAPS](#wearos-complications-watchface-setup) @olorinmaia
- תיקונים בתוצאה של אשף בולוס ושל אשף מהיר @olorinmaia
- מסך חדש של גרף BG ושל מצב הפעלה בתפריט הראשי @olorinmaia
- אשף בולוס: דף [סוג הארוחה](#WearOsSmartwatch-wizard-meal-type) שמחלק את הפחמימות כמו האשף בטלפון, ו[זמן הפחמימות](#WearOsSmartwatch-wizard-carb-time) עם התזכורת *זמן לאכול* בשעון @olorinmaia
- [התראות הטלפון בשעון](#WearOsSmartwatch-phone-alarms): השעון מציג את ההתראה ומציע השתקה והשתקה ל-5 דקות @olorinmaia

**בנייה**

- תהליכי workflow של CI לבנייה לפי תג/ענף, מיפוי גרסאות JDK @Angus-repo

**תורמים**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

רשימת השינויים המלאה: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## גרסה 3.4.2.6

- Equil: שיפור היציבות @MilosKozak

---

(version3425)=

**גרסה 3.4.2.5**

- Equil: תיקון תנאי מרוץ @MilosKozak

---

(version3424)=

**גרסה 3.4.2.4**

- תיקונים ב-Equil @MilosKozak
- תיקון סנכרון הפרופיל מ-NS @MilosKozak

---

(version3423)=

**גרסה 3.4.2.3**

- Dash: פתרון סחיפה @nl-ruud
- NSClientV3: תיקון פער לאחר חיבור מחדש @MilosKozak
- אוטומציות: תיקון שחזור נתונים מסריאליזציה @MilosKozak
- Equil: תיקון דיווח סוללה @MilosKozak
- ניקוי workflow @vanelsberg
- Equil: שיפור התאוששות משגיאות @MilosKozak
- DanaRS: תיקון תקשורת עם משאבה לשוק המקומי @MilosKozak
- Insight: תיקון סנכרון בזאלי זמני (TBR) @MilosKozak
- Dash: תיקון באג בהפעלה @nl-ruud

---

(version3422)=

**גרסה 3.4.2.2**

- תיקון בעיות ב-Equil וב-Medtronic
- שיפור הבטיחות של Medtrum

---

(version3421)=

**גרסה 3.4.2.1**

- Equil: תיקון הצימוד ותיבת דו-שיח ההתקדמות @MilosKozak

---

(version3420)=

**גרסה 3.4.2.0**

תאריך פרסום: 02-04-2026

- Equil: תיקון תנגודת עבור דגמים שונים @hhfcvmars
- Tidepool: תיקון סשן @MilosKozak
- Medtrum: תיקון תהליך ההפעלה על ידי מניעת מילוי כפול @MilosKozak
- COB: תיקון חישוב פחמימות פעילות (מטפל במקרה קצה מסוכן) @MilosKozak

---

(version3410)=

**גרסה 3.4.1.0**

תאריך פרסום: 08-03-2026

**ליבה**

- תיקון הטיפול בשעון קיץ (DST) @MilosKozak
- שיפור ואיחוד הזיהוי של יעד רגיל (mgdl > 99, mmol > 5.5) @MilosKozak
- SMS: הגנה על RESTART באמצעות PIN @MilosKozak
- תחזוקה: אזהרה אם נבחרה תיקייה שגויה @MilosKozak

**שיפורים במנהלי ההתקנים של המשאבות**

- **Omnipod DASH**: ארגון מחדש של קוד מנהל ההתקן BLE במודול omnipod/common @jwoglom
- **Omnipod DASH**: ניסיון לתקן את מצב החיבור @MilosKozak
- **Omnipod**: בדיקת תקינות הפרופיל לפני הפעלת פוד כדי למנוע בזבוז פודים (#4534) @brianV
- **Medtronic**: תיקון הצגת אותו סוג קידוד בתיבת דו-שיח ההגדרות @mifi100
- **Medtronic**: הכנת מחלקות משותפות למשאבות (הכנה ל-Tandem) @andy-rozman
- **RileyLink**: תיקון קידוד (#4519) @mifi100
- **Equil**: הרחבת תאימות משאבות האינסולין לפי קידומת המספר הסידורי (#4510) @hhfcvmars
- **Equil**: הוספת רישום ביומן @MilosKozak
- **Diaconn G8**: תיקון באג בסנכרון היומן והוספת תמיכה בקושחה 3.58+ @miyeongkim
- **Diaconn**: תיקון המרת יחידות משך הבזאלי הזמני (TBR) @miyeongkim
- **Diaconn**: שימוש ב-commandQueue.loadEvents() לסנכרון ההיסטוריה @miyeongkim
- אפשרות למתן אינסולין כשהלולאה מושהית אך המשאבה זמינה @cschuijt

**ענן / גיבוי**

- הוספת גיבוי ל-Google Drive @Angus-repo
- הודעה לממשק המשתמש על שינוי מצב שגיאת אחסון בענן @Angus-repo
- אפשרות לאחסון מקומי ובענן בו-זמנית @Angus-repo

**Tidepool**

- שיפור ההגירה ל-Tidepool OAuth2 @MilosKozak
- תיקון מצב BLOCKED בלתי מוגבל ב-Tidepool ותיקון דחיית SSIDs ריקים @michaeln-synapse

**NSClient**

- NSCv3: שיפור החיבור מחדש @MilosKozak

**Wear OS**

- הצגת IOB חדש בתוצאת האשף אם IOB משמש בחישובים @olorinmaia
- תיקון BolusProgress ב-Wear עם הכמות הכוללת @Philoul

**ממשק משתמש**

- שיפור הסמל ic_none עבור סבב אתרי עירוי @Philoul
- תיקון: הגדרת ניהול המשאבה בסבב אתרי עירוי לא הייתה בשימוש @samfundev

**תורמים**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**גרסה 3.4.0.0**

תאריך פרסום: 31-12-2025

**לפני השדרוג:**

* גרסה זו דורשת Google Android 12.0 ומעלה. בדקו את גרסת הטלפון לפני שתנסו לעדכן.
* עדכנו לגרסת Android Studio האחרונה, או עדיף, הגדירו בנייה בדפדפן.

**תכונות חדשות**

* מצב הפעלה @MilosKozak
  * הצגת [היסטוריית מצב הלולאה](#AapsScreens-running-mode) בלשוניות הטיפולים
  * הצגת [מצב הלולאה מ-AAPSClient](#RemoteControl_aapsclient) ואפשרות לשנות אותו.<br>שימו לב: נדרשת ההגדרה [NSClient > סינכרון > קבלת מצב פעולה מ־Nightscout](#Preferences-nsclient-synchronization)
* [מדי CGM חדשים](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* תמיכה ב[סבב אתרי עירוי](#Aapsscreens-site-rotation) @Philoul
* [פעולת אוטומציה](#automations-automation-action) חדשה: הפעלה או השבתה של SMBs @MilosKozak
* Syai CGM הוא [מקור מהימן](#GettingStarted-TrustedBGSource) ותומך בסינון מתקדם @MilosKozak

**שיפורים ב-Wear OS**

* הפחתה משמעותית בצריכת הסוללה @MilosKozak
* שיפורים ותיקונים בממשק המשתמש @olorinmaia
* כתיבה מחדש כמעט מלאה של הקוד להתאמה לרמה הנוכחית של הספריות (קודם WearOS 2) @MilosKozak
* 2 רכיבי complications חדשים לנתונים מורחבים @Philoul
* מעבר לספק complications מודרני עם DataStore @MilosKozak

**תיקוני דליפות זיכרון**

* תיקון דליפות זיכרון בקוד @MilosKozak
* הוספת דיווחי דליפות זיכרון של LeakCanary ל-Firebase Crashlytics @MilosKozak

**שיפורים במנהלי ההתקנים של המשאבות**

* **DanaI**: תיקון בעיות ניתוק @MilosKozak
* **RileyLink**: האצת התקשורת באמצעות צמצום השהיות @mifi100
* **Medtrum**: הוספת הצגה של זמן הפעלת הפאץ' ושל גילו @vanelsberg, תיקון אותיות רישיות בסיסמה @MilosKozak
* **Combo**: תיקון תנאי מרוץ בבדיקות @MilosKozak @dv1
* **Equil**: שיפור הקישוריות והפחתת צריכת הסוללה @MilosKozak

**סנכרון Nightscout**

* שיפור הסרת כפילויות בעת כשל ב-NS @MilosKozak

**שיפורים בממשק ובחוויית המשתמש**

* שיפורים שונים @MilosKozak @Philoul @olorinmaia

**אוטומציה**

* פעולת שליטה חדשה ב-SMB - הפעלה או השבתה של SMB באמצעות אוטומציה @MilosKozak

**בדיקות**

* הוספת בדיקות יחידה מקיפות למשאבות Equil, Eopatch, Dana ו-Medtronic @MilosKozak
* שיפור יציבות הבדיקות והכיסוי שלהן במודולים רבים @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (תמיכה באימות החדש של Tidepool) @MilosKozak

---

(version3321)=

## גרסה 3.3.2.1

תאריך פרסום: 13-08-2025

- תיקון חיבור Bluetooth של Omnipod ב-Android 16
- תהליך CI (בנייה בדפדפן)
- תיקון המרת mmol-mgdl
- תיקון בחירת שעה שגויה בתיבות דו-שיח בחלק מאזורי הזמן
- תיקון קריאת מפתחות במצב פשוט
- תיקון תחזיות חסרות ב-Wear
- שיפור הגדרות תצורה (ConfigBuilder)
- שיפור סנכרון מלא ב-NSCv3

---

(version3300)=

**גרסה 3.3.2.0**

תאריך פרסום: 27-03-2025

**כיצד לשדרג**

* לבניית גרסה זו נדרשת [גרסת Android Studio בשם "Meerkat"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) או גרסה חדשה יותר. אם כבר בניתם גרסת 3.3.x, עליכם לשדרג שוב את Android Studio.

(version-enforcement)=

**החל מגרסה זו, ההודעות ואכיפת הגרסה פושטו והוקלו, והן פועלות כך:**

*  אין תפוגה כשההתקן אינו מקוון (ללא חיבור לאינטרנט). משמעות הדבר היא שאין עוד תקופות חסד של 60 ו-90 ימים.
*  לאחר התפוגה נאכף מצב LGS
*  תקבלו אזהרות והודעות בתדירות נמוכה יותר:
   - נותרו 28+ ימים: כל 7 ימים
   - נותרו 27-14 ימים: כל 3 ימים
   - לאחר מכן פעם ביום
   - ההודעה תיווצר לאחר הצהריים כדי לא להפריע לכם בלילה
* יש רק 2 סוגי הודעות
   - גרסה חדשה זמינה (ללא השפעה על AAPS)
   - תוקף האפליקציה יפוג בתאריך עתידי מסוים (עדיין ללא השפעה על AAPS) / פג תוקף האפליקציה (AAPS יעבור למצב LGS)

**חידושים**

* פקודת SMS בשם RESTART @MilosKozak
* פרמטרי החלפת פרופיל בשעון @olorinmaia
* מצב כהה בפני השעון AAPS V2 @olorinmaia
* שיפורים בחילופי נתוני G7 @olorinmaia
* תצורת ווידג'ט @MilosKozak
* שיפורים בממשק לחצני הבחירה @olorinmaia
* אוטומציות: בחירת מיקום ממפה @MilosKozak
* הצגת הגרסה במסכים הראשיים @MilosKozak
* נאכפת קומפילציה עם מערכת git קיימת (ללא הורדות zip)
* הצגת הגרסה במסך הראשי @MilosKozak
* שיפורים בהעלאה ל-Tidepool @ConstantinMatheis

**תיקוני באגים**

* תיקון ביטול צימוד של Dash @Andreas
* תיקונים ב-Garmin @robertbuessow @suside
* תיקון הצגת אינסולין פעיל (IOB) בתיבות דו-שיח @olorinmaia
* שיפורי איות ואימות במשימות @MilosKozak
* תיקון הצגת בזאליים זמניים (TBRs) מדומים @MilosKozak
* תיקון עקיפת אבטחה @tdrkDev

---

**גרסה 3.3.1.3**

תאריך פרסום: 21-01-2025

**תיקוני באגים**

* Dash: צימוד הוא אופציונלי (כבוי כברירת מחדל) @MilosKozak
* Equil: תיקון בולוס של 10U ומעלה, שיפורים בהתראות @EquilHack
* Garmin: שיפורים בשעון @swissalpine
* שיפורים בשעון @olorinmaia
* שליטה במצב הלולאה מהשעון @tdrkDev
* שיפורי יציבות

*  **ייתכן שתידרש [הגדרה חדשה של Authenticator](#sms-commands-authenticator-setup).**

---

**גרסה 3.3.1.2**

תאריך פרסום: 15-01-2025

**כיצד לשדרג**

* לבניית גרסה זו נדרשת [גרסת Android Studio בשם "Ladybug Feature Drop"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) או גרסה חדשה יותר. **זו אינה אותה גרסה כמו "Ladybug" הרגילה.** אם כבר בניתם גרסת 3.3.x, עליכם לשדרג שוב את Android Studio.

**תיקוני באגים**

* Dash: שימוש בצימוד ב-Android 15+
* החזרת לחצן Dexcom במסך הסקירה
* Equil: אפשרות להסרת משאבה שאינה פועלת
* אזהרה כאשר מקדם ההתאמה של DynISF הוא אפס
* NSCv3: פתרון תקשורת websocket בטלפונים עם שעה שונה במקצת
* פקודות SMS: תיקון OneTimePassword. **ייתכן שתידרש [הגדרה חדשה של Authenticator](#sms-commands-authenticator-setup).**
* תיקון בעיה שבה לא ניתן היה עוד לערוך חלק מההעדפות.
* תיקון איפוס הסיסמה הראשית עם משאבה וירטואלית.
* תיקון ייבוא קובצי גיבוי גדולים של הגדרות.

---

**גרסה 3.3.1.0**

תאריך פרסום: 06-01-2025

**שינויים בממשק המשתמש**

* [הוספת צבעים להבחנה בין AAPSClient ל-AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* שיפור הסידור והסמלים של פעולות משתמש

**פונקציות נוספות**

* טריגר אוטומציה חדש: [מספר צעדים](#screen-heart-rate-steps) @Roman Rihter
* אפשרות לקבל הכול בסנכרון מלא של NSCv3 (כולל נתונים שלא סונכרנו קודם, כגון TBR) @MilosKozak
* NSClient v3: הפעלת הכרזה (Announcement) (_כלומר_ מ-AAPSClient ל-AAPS) @MilosKozak

**שינויים טכניים ותיקוני באגים**

* תיקון קריסה ב-Insight @philoul
* תיקון יצירת מספר גדול מדי של רשומות deviceStatus ב-Nightscout @MilosKozak
* תיקון ספיגת פחמימות @MilosKozak
* תיקון צבע לחצני הבחירה ותיבות הסימון @MilosKozak
* תיקון באג בהעברת אחוז DynISF @MilosKozak
* פתרון הודעת DynISF במיקום שגוי @MilosKozak
* תיקון באג בפני השעון @philoul

---

**גרסה 3.3.0.0**

תאריך פרסום: 29-12-2024

**תכונות עיקריות**

* התכונה **[Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md)** אינה עוד תוסף נפרד, אלא כלולה כעת כאפשרות של התוסף [OpenAPS SMB](#Config-Builder-aps), יחד עם כמה שינויים בהתנהגות שלה:
  * **החלפת פרופיל** ו**אחוז הפרופיל** מובאים כעת בחשבון ב-**Dynamic ISF** ביחס לעוצמת הרגישות הדינמית
  * מחושב **ISF** ממוצע של 24 השעות האחרונות, וערך זה משמש באשף הבולוס ובחישוב **COB**. ערך **ISF של הפרופיל** אינו משמש כלל (למעט כחלופה כאשר נתוני ההיסטוריה אינם זמינים)
  * דף התיעוד של DynamicISF נכתב מחדש. קראו את הסעיף החשוב [דברים שיש להביא בחשבון בעת הפעלת Dynamic ISF](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [הפעלת “SMB תמיד” ו-“SMB אחרי פחמימות”](#Open-APS-features-enable-smb-always) למשתמשי FreeStyle Libre 2 ו-Libre 3
  * הערה: נדרשת הגרסה האחרונה של xDrip+ או Juggluco.
* טריגרים חדשים של **אוטומציות**
* ייצוא הגדרות ללא השגחה

**כיצד לשדרג**

* לפני השדרוג:
  * **<span style="color:red">גרסה זו דורשת Google Android 11.0 ומעלה</span>**. בדקו את גרסת הטלפון לפני שתנסו לעדכן.
  * אם אתם משתמשים במנהל ההתקן "הישן" של Combo עם ruffy, עברו ל[מנהל ההתקן המובנה של Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) לפני העדכון
  * במהלך השדרוג תאבדו את [הגרפים הנוספים](#AapsScreens-section-g-additional-graphs) במסך הראשי: אם צריך, רשמו לעצמכם את התצורה הנוכחית, כדי שתוכלו ליצור אותם מחדש לאחר השדרוג.
  * [בעיות חיבור ה-Bluetooth שחלק מהמשתמשים חווים ב-Android 15](../Getting-Started/Phones.md) **אינן** נפתרות בגרסה זו (זו בעיה ב-Android ולא ב-**AAPS**). תיקון זמין ב-3.3.1.2.
  * לחצן BYODA במסך הבית אינו זמין עוד בשל מגבלות Android. זה תוקן ב-3.3.1.2.
* הוראות עדכון: פעלו לפי מדריך [עדכון לגרסה חדשה](../Maintenance/UpdateToNewVersion.md).
  * לבניית גרסה זו נדרשת [גרסת Android Studio בשם "Ladybug"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) או גרסה חדשה יותר. אם כבר מותקנת אצלכם גרסה ישנה יותר של Android Studio, ייתכן שתצטרכו <span style="color:red">להגדיר את גרסת JVM ל-21</span>. ראו [פתרון תקלות ב-Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * טיפ - אם אינכם רוצים לאבד את היסטוריית **AAPS**, בצעו תמיד עדכון ולא הסרה והתקנה מחדש. ליתר ביטחון, גבו את הגדרות **AAPS** הנוכחיות ואת ה-APK הישן כדי לחזור לגרסה ישנה אם משהו ישתבש.
* לאחר השדרוג:
  * הגדירו את [ההגדרה החדשה “תיקיית AAPS”](#preferences-maintenance-logdirectory) בלשונית התחזוקה.

**פירוט השינויים**

**מדי CGM ומשאבות**

* [הפעלת “SMB תמיד” ו-“SMB אחרי פחמימות”](#Open-APS-features-enable-smb-always) למשתמשי FreeStyle Libre 2 ו-Libre 3 @MilosKozak
* שיפורים ב[מנהל ההתקן של Medtrum](../CompatiblePumps/MedtrumNano.md) @jbr77rr
  * שיפורי תקשורת, כולל הגדרה חדשה לפתרון עקיף של בעיות בחלק מהטלפונים החכמים
  * הצגת רמת המכל בתחילת ההפעלה
  * תיקון באג שבו ההפעלה חוזרת להתחלה ולא ניתן לסיים אותה
  * משוב על מצב הסנכרון והבהרות נוספות
* משאבה נתמכת חדשה: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* מדי CGM נתמכים חדשים: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer ו-[Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* כתיבה מחדש של מנהל ההתקן של Insight ב-kotlin @Philoul
* הסרת מנהל ההתקן הישן של Combo התלוי ב-ruffy

**שינויים בממשק המשתמש**

* [מצב פשוט](#preferences-simple-mode) מופעל כברירת מחדל בהתקנה חדשה @MilosKozak
* אפשרויות חדשות ב[אשף מהיר](#Preferences-quick-wizard) @radicalb
  * האשף המהיר משתמש כעת באותה לוגיקה כמו המחשבון לחישוב הבולוס ולהצגתו. כעת ניתן להשתמש בשדה “זמן הפחמימות” באשף המהיר כדי לתת בולוס מקדים.
* [תפריט טווח גרף](#aaps-screens-main-graph) חדש; שיפורים בממשק [תפריט הגרפים הנוספים](#AapsScreens-activate-optional-information) @Philoul
* [שיפור הפריסה של הגדרות תצורה](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * הסעיפים מכווצים כעת כברירת מחדל. השתמשו בחץ כדי להרחיב.
* הצגת רגישות משתנה ב-AAPSClient
* שיפורים בממשק BolusWizard @kenzo44
* תיקון הצגת טקסט בלשוניות המשאבה בעת שימוש בערכת נושא בהירה @jbr77rr

**פונקציות נוספות**

* [ייצוא הגדרות ללא השגחה](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* [טריגר אוטומציה](#automations-automation-triggers) חדש @vanelsberg
  * הפעלת הפוד (משאבת פאץ' בלבד)
* [טריגרים חדשים לאוטומציות](#automations-automation-triggers) @jbr77rr
  * גיל הצינורית, גיל האינסולין, גיל הסוללה, גיל החיישן, רמת המכל, רמת סוללת המשאבה
* אפשרות להזנת כמות פחמימות שלילית @MilosKozak
* פרמטר חדש [“תיקיית AAPS”](#preferences-maintenance-settings) לבחירת תיקיית אחסון שונה מברירת המחדל.
* אפשרות ל[רישום אינסולין כשהמשאבה מושהית](#aaps-screens-buttons-insulin) @jbr77rr
* עדכון [משימה 2](#objectives-objective2) @MilosKozak
  * בדיקה שהסיסמה הראשית מוגדרת וידועה
* פחמימות אקראיות במצב בדיקה @MilosKozak
* תיקון באג בחישוב TDD @MilosKozak
* פקודות SMS: אפשרות [**לא** לשלוח SMS על שינוי פרופיל](#sms-commands-too-many-messages) שמגיע מ-NS @MilosKozak

**שעונים חכמים**

* שיפור Wear ופני שעון @Philoul @MilosKozak @olorinmaia
* אריחי שעון מפעולות אוטומציה @Philoul
* פני שעון משולבים מ-AAPS, AAPSClient ו-AAPSClient2 למעקב אחר מטופלים נוספים @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**שינויים טכניים**

* [שינוי מיקום קובצי היומן](#Accessing-logfiles-accessing-logfiles)
* מבנה חדש של מודולים פנימיים @MilosKozak
* הפרדת שכבת שמירת הנתונים מהקוד הראשי @MilosKozak
* כתיבה מחדש של קובצי הבנייה ב-kts @MilosKozak
* כתיבה מחדש של האלגוריתמים ב-kotlin לביצועים טובים יותר @MilosKozak
* בדיקות יחידה חדשות רבות @MilosKozak ואחרים
* המרת קוד נוסף ל-kotlin @MilosKozak
* ניהול העדפות חדש, xml \-\> kotlin @MilosKozak
* תצורת CI חדשה, הרצת CI בשרתים עצמאיים @MilosKozak
* עדכון ספריות לגרסה האחרונה, toml @MilosKozak
* מעבר ל-kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [גרסה 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

תאריך פרסום: 27-02-2024

זו הגרסה האחרונה שתומכת ב-Android 10. אם אינכם יכולים לשדרג ל-Android 11, [עדכנו את AAPS ל-3.2.0.4](#update-aaps-3204).

**שינויים**

- תמיכה ב-xDrip G7
- תיקונים ב-Medtrum
- תיקון סמל אוטומציה
- תיקון מעבר משימה 1

---

(version3200)=

**גרסה 3.2.0.0 מוקדשת ל-@Philoul**

תאריך פרסום: 23-10-2023

**דגשים חשובים**

- נדרש NS 15
- בעת שימוש ב-websockets בתוסף NS v3, טיפולים שהוזנו דרך ממשק NS (לחצן הפלוס) ויישומים אחרים המשתמשים ב-API v1 אינם נשלחים ל-AAPS. זה יתוקן בגרסה עתידית של NS. השתמשו תמיד באותו לקוח (v1 או v3) ב-AAPS וב-AAPSClient, עד ש-NS יעבור במלואו ל-v3 באופן פנימי. הדבר נכון גם עבור AAPS ו-AAPSClient עצמם.
- websockets בתוסף v3 פועלים באופן דומה לתוסף v1. כאשר websockets אינם מופעלים, AAPS מתזמן הורדות קבועות מ-NS, מה שאמור להפחית את צריכת החשמל מכיוון ש-NS אינו מחובר באופן קבוע. מצד שני, משמעות הדבר היא עיכובים בחילופי הנתונים. קראו [כאן](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) את ההערות החשובות של צוות הפיתוח לפני השימוש!
- אם אתם משתמשים ב-xdrip כמקור CGM, עליכם לבחור בו שוב לאחר העדכון בשל שינויים פנימיים
- ניתן להשתמש ב-Tidepool במקום NS כדי לעבור את המשימה הראשונה
- אם אתם שולחים נתונים ל-xDrip+, עליכם להגדיר את תוסף הסנכרון של xDrip. כדי לקבל ערכי סוכר מ-AAPS ב-xDrip, יש לבחור “xDrip+ Sync Follower” כמקור
- אם ברצונכם לעבור למנהל ההתקן ComboV2, יש להסיר את Ruffy ולצמד שוב את המשאבה ל-AAPS
- כדי להשתמש בתוסף DynISF, עליכם להתחיל את משימה 11 (כל המשימות הקודמות חייבות להיות מושלמות כדי לאפשר התחלה של 11)

**שינויים**

- מנהל התקן למשאבת EOPatch2 / GlucomenDay @jungsomyeonggithub @MilosKozak
- מנהל התקן למשאבת ComboV2 (אין צורך ב-Ruffy) @dv1
- מנהל התקן של Medtrum Nano @jbr7rr
- תמיכה ב-DanaI הקוריאנית @MilosKozak
- תמיכה ב-Glunovo CGM @christinadamianou
- תמיכה ב-G7 @MilosKozak @rICTx-T1D @khskekec
- תוסף NSClient v3 @MilosKozak
- תמיכה ב-Tidepool @MilosKozak
- תוסף החלקה @MilosKozak, @justmara, החלקה מעריכית @nichi (Tsunami), החלקת ממוצע @jbr7rr
- תוסף DynamicISF @Chris Wilson, @tim2000s
- תמיכה בפני שעון Garmin וב-HeartRate @buessow
- לוגו חדש @thiagomsoares
- פני שעון חדשים @Philoul
- תיקון בעיות רבות מגרסה 3.1
- אפשרות להוספת הערות במקומות נוספים @Sergey Zorchenko
- תיקוני ממשק משתמש @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- פקודות SMS חדשות LOOP LGS/CLOSED @pzadroga
- תרגומי Wear @Andries-Smit
- העברת תקשורת xdrip למודול נפרד @MilosKozak
- שינויים פנימיים: עדכון גרסאות ספריות, מעבר ל-rx3, מבנה מודולים חדש @MilosKozak
- תיקונים במנהל ההתקן של Diaconn @miyeongkim
- אפשרויות תחזוקה נוספות למסד הנתונים @MilosKozak
- AAPSClient מספק מידע אם הטלפון הראשי מחובר לחשמל @MilosKozak
- שינוי ב-BolusWizard. אם CGM אינו זמין, מתעלמים מהאחוז (כלומר משתמשים ב-100%)
- מעבר למערכת בנייה kts @MilosKozak
- שיפור שילוב CI @MilosKozak @buessow
- ניקוי בדיקות @ryanhaining @MilosKozak
- 110k+ שורות קוד חדשות, שינוי 240k שורות, 6884 קבצים שהשתנו

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**הערות חשובות על שימוש ב-API v3 לעומת v1 של Nightscout עם AAPS**

v1 הוא הפרוטוקול הישן לחילופי נתונים בין אתר NS לשרת NS. יש לו מגבלות רבות
- v1 שולח נתונים של 2 ימים בלבד
- v1 שולח את כל נתוני היומיים בכל חיבור מחדש
- השימוש ב-websockets הוא חובה = חיבור קבוע, צריכת סוללה גבוהה יותר
- בעת ניתוקים תכופים מ-NS, החיבור מושהה למשך 15 דקות כדי למנוע שימוש רב בנתונים

v3 הוא פרוטוקול חדש. בטוח ויעיל יותר
- באמצעות אסימונים ניתן להגדיר טוב יותר את הרשאות הגישה
- הפרוטוקול יעיל יותר בשני הצדדים (AAPS ו-NS)
- הוא יכול לקרוא עד 3 חודשי נתונים מ-NS
- ניתן לבחור אם להשתמש ב-websockets או לא בכל מכשיר (שימוש פירושו עדכונים מהירים יותר, אי-שימוש פירושו צריכת חשמל נמוכה יותר, אבל עדכונים איטיים יותר, כלומר דקות)
- NSClient אינו מושהה בעת ניתוקים

מגבלות
- יש להשתמש ב-NS 15 עם AAPS 3.2
- v3 אינו רואה עדכונים שנעשו בפרוטוקול v1 (כנראה זה ייפתר בגרסה עתידית של NS)
- בכיוון ההפוך, בגלל השיטה הישנה והלא יעילה למעקב אחר שינויים, v1 רואה שינויים שנעשו ב-v3
- זכרו ש-NS עדיין משתמש פנימית ב-v1, ולכן לא ניתן להזין נתונים דרך ממשק האתר של NS אם אתם משתמשים ב-v3. יש להשתמש ב-AAPSClient או ב-SMS אם רוצים להזין נתונים מרחוק

הגדרה מומלצת
- בשל כל האמור לעיל, עליכם לבחור שיטה אחת בלבד ולהשתמש בה בכל ההתקנים (זכרו שבזמן כתיבת הדברים כל המעלים האחרים משתמשים ב-v1). אם החלטתם לעבור ל-v3, בחרו v3 ב-AAPS ובכל יישומי AAPSClient
- v3 מועדף בשל יעילותו
- השימוש או אי-השימוש ב-websockets עם v3 תלוי בהעדפתכם
- מומלץ מאוד לתת ל-AAPS לאסוף את כל הנתונים ואז להעלות אותם ל-NS כמעלה היחיד. כל ההתקנים והיישומים האחרים צריכים לקרוא מ-NS בלבד. כך תמנעו התנגשויות ושגיאות סנכרון. זה נכון גם לקבלת נתוני סוכר ב-NS באמצעות מחבר Dexcom Share וכדומה

---

(version3100)=

**גרסה 3.1.0**

תאריך פרסום: 19-07-2022

[הערות גרסה](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**גרסה 3.0.0**

תאריך פרסום: 31-01-2022

[הערות גרסה](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## גרסה 2.8.2.1

תאריך פרסום: 05-10-2021

זו הגרסה האחרונה שתומכת ב-Android 8. [הערות גרסה](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**גרסה 2.8.2**

תאריך פרסום: 23-01-2021

[הערות גרסה](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**גרסה 2.8.1.1**

תאריך פרסום: 12-01-2021

[הערות גרסה](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**גרסה 2.8.0**

תאריך פרסום: 01-01-2021

[הערות גרסה](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**גרסה 2.7.0**

תאריך פרסום: 24-09-2020

[הערות גרסה](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**גרסה 2.6.1.4**

תאריך פרסום: 04-05-2020

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**גרסה 2.6.1.3**

תאריך פרסום: 03-05-2020

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**גרסה 2.6.1.2**

תאריך פרסום: 19-04-2020

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**גרסה 2.6.1.1**

תאריך פרסום: 06-04-2020

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**גרסה 2.6.1**

תאריך פרסום: 21-03-2020

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**גרסה 2.6.0**

תאריך פרסום: 29-02-2020

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**גרסה 2.5.1**

תאריך פרסום: 31-10-2019

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**גרסה 2.5.0**

תאריך פרסום: 26-10-2019

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**גרסה 2.3**

תאריך פרסום: 25-04-2019

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**גרסה 2.2.2**

תאריך פרסום: 07-04-2019

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**גרסה 2.2**

תאריך פרסום: 29-03-2019

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**גרסה 2.1**

תאריך פרסום: 03-03-2019

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**גרסה 2.0**

תאריך פרסום: 03-11-2018

[הערות גרסה](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**גרסה 1.0**

```{admonition} First version of **AAPS**
:class: note

גרסת הבדיקה הראשונה החלה ב-2015 והגרסה הראשונה פורסמה ב-2016.

סדר הפרסום המדויק של גרסאות אלה אינו זמין כרגע, אך מכיוון ששאלה זו נשאלה כמה פעמים, אנו מתעדים זאת כאן.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
