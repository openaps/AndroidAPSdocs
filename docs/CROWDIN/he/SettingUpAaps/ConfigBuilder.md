# הגדרות תצורה (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
**בונה התצורה** (Config Builder) נקרא עכשיו **הגדרות תצורה** ונמצא ב**תפריט** (☰). ראו [מה השתנה ב-AAPS v4](#v4-changes).
```

ב-**הגדרות תצורה** בוחרים אילו תוספים פעילים (CGM, משאבה, אלגוריתם APS, רגישות, סנכרון, …) ופותחים כל תוסף ואת ההגדרות שלו. [ההסבר שלב אחר שלב](#configuration-v4) נמצא למטה; שאר הדף מתאר כל חלק בפירוט.

(configuration-v4)=
## הגדרות תצורה ב-AAPS v4

ב-**AAPS** v4, יש להקיש על **התפריט** (☰) בפינה **העליונה** של המסך הראשי ולבחור **הגדרות תצורה** (_“הגדירו את התצורה שלכם (חיישן, משאבה וכו') ואפשרו תכונות”_).

![התפריט שבפינה העליונה, עם הפריט הגדרות תצורה](../images/v4/Configuration/configuration_menu.png)

התוספים מקובצים לפי **קטגוריה** — למשל _החלקה_, _כיול_, _זיהוי רגישות_, _APS_, _תקשורת_ ו-_כללי_. Each category is a card. The category name is a small label at the top of the card, and each **enabled** plugin has its own line in large text under it (e.g. _APS → OpenAPS SMB_). When more than three plugins are enabled, a **+N** line shows how many more there are. A category without an enabled plugin shows _None_.

- Tap a **plugin's line** to open that plugin directly: its own screen, or its settings if it has no screen.
- Tap the **swap button** of the card to open the category, where you switch plugins on or off.

The **Configuration** screen and the plugins open without your settings password. If your settings are [protected](#Preferences-settings-protection), the password is asked when you tap the swap button, because that is where plugins are switched.

![מסך הגדרות תצורה עם רשימת קטגוריות התוספים](../images/v4/Configuration/configuration_plugins.png)

בתוך קטגוריה מוצגים התוספים שזמינים עבורה. בקטגוריות של בחירה יחידה בוחרים את התוסף הפעיל; בחלק מהקטגוריות אפשר לבחור כמה תוספים (_“בחרו את כל האפשרויות המתאימות”_). לכל תוסף יש שתי פעולות:

- **פתיחת תוסף** — פותח את המסך של התוסף.
- **הגדרות** — פותח את ההעדפות של התוסף (ההגדרות יכולות להיות מקובצות בחלקים שאפשר להרחיב).

![קטגוריה שמציגה את התוספים שלה, לכל אחד “פתיחת תוסף” ו“הגדרות”](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### סמל הטלפון הנייד — “מסונכרן מהמכשיר הראשי”

סמל קטן של **טלפון נייד** ליד קטגוריה או הגדרה אומר שהפריט הזה **מסונכרן מהמכשיר הראשי** — הערך או הבחירה שלו מועברים למכשיר הזה דרך הערוץ NSClientV3 (Nightscout).

במכשיר **לקוח** (**AAPSClient**) הפריטים האלה **נשמרים מסונכרנים עם המכשיר הראשי**. הסמל מוצג רק במכשיר לקוח, ולכן הוא לא מופיע בצילום המסך שלמעלה, שצולם באפליקציית **AAPS** הראשית. במכשיר לקוח הוא מופיע בדרך כלל ליד _החלקה_, _כיול_, _זיהוי רגישות_ ו-_APS_. איך בדיוק המכשיר הראשי ומכשירי הלקוח נשארים מתואמים — ואילו הגדרות אפשר לשנות מכל צד — מוסבר ב-[שליטה בין מכשיר ראשי ↔ מכשיר לקוח](#client-master-config-prefs).

אותו סמל מופיע גם **בתוך ההגדרות**, ליד כל העדפה שמסונכרנת. בדוגמה שלמטה הסמל מופיע ליד _סף הפסקת חישוב ספיגה_; הגדרות בלי הסמל מוגדרות בכל מכשיר בנפרד:

![ההגדרות של תוסף — סמל הטלפון הנייד מסמן את ההעדפות המסונכרנות](../images/v4/ClientMaster/preferences_synced_icon.png)

פריטים **בלי** הסמל מוגדרים **בכל מכשיר בנפרד**. הדוגמה החשובה ביותר היא החיבור של **NSClientV3 (תקשורת)** עצמו — **כתובת Nightscout** ו**אסימון הגישה** מוגדרים בכל טלפון בנפרד, ולכן סמל הטלפון הנייד **לא** מוצג לידם.

---

(Config-Builder-tab-or-hamburger-menu)=
## פתיחת מסך של תוסף

אפשר לפתוח כל מסך של תוסף באחת מהדרכים האלה (הלשוניות ותיבת הסימון עם העין של **AAPS** v3 כבר לא קיימות, ראו [מה השתנה ב-AAPS v4](#v4-changes)):

- **Configuration** → tap the plugin's line in the card of its category, or open the category with the swap button and tap **Open plugin**,
- חלון **ניהול** בסרגל הניווט התחתון, עבור המסכים שבהם משתמשים הכי הרבה (פרופיל, הגדרות אינסולין, משאבה, אוטומציה, מזון...),
- לחצן [הפעלה מהירה](../DailyLifeWithAaps/QuickLaunch.md) שמוסיפים בעצמכם,
- **שורת החיפוש** במסך הראשי.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## פרופיל

לא ניתן להשבית את המודול הזה, כי הוא חלק מרכזי של **AAPS**.

ראו [פרופיל AAPS שלכם](../SettingUpAaps/YourAapsProfile.md) להבנה בסיסית של מה שנמצא ב**פרופיל** שלכם.

(insulin)=
(Config-Builder-insulin)=
## אינסולין

![הגדרות אינסולין](../images/manage/insulin_settings.png)

ב-**AAPS** 4 האינסולין כבר לא תוסף שבוחרים ב**הגדרות תצורה**. יש לפתוח את **ניהול ← הגדרות אינסולין** כדי להגדיר את האינסולין שבו אתם משתמשים.

עורך האינסולין מאפשר:

- לתת לאינסולין **כינוי לאינסולין**, כדי שיהיה קל לזהות אותו,
- להגדיר את ה**שיא** (הזמן עד לפעילות האינסולין המרבית, בדקות) ואת ה-**DIA** (משך פעולת האינסולין, בשעות), בהקלדת הערך או בעזרת הלחצנים **–** / **+**,
- להקיש על לחצן של הגדרה מוכנה ב**טעינת שיא מתוך** — **נובוראפיד** (75 דקות), **פיאספ** (55 דקות) או **ליומג'ב** (45 דקות) — כדי למלא בצעד אחד את זמן השיא הרגיל של אותו אינסולין.

הטווחים המותרים זהים לכל סוג אינסולין:

- **DIA**: 5 עד 9 שעות (5 עד 10 שעות אם סוג המטופל מוגדר ל**הריון**). ראו [משך פעולת האינסולין (DIA) והשיא](#Config-Builder-insulin-dia) כדי לבחור ערך.
- **שיא**: 35 עד 120 דקות.

העקומות **IOB** (אינסולין פעיל) ו**פעילות אינסולין** שמוצגות בתחתית העורך מתעדכנות בזמן שמשנים את הערכים, כך שאפשר לראות מיד איך ההגדרות שלכם משפיעות על פעולת האינסולין.

מידע נוסף להבנת פרופיל האינסולין כפי שהוא מוצג ב־**AAPS** זמין [כאן](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### שינוי האינסולין שבשימוש (DIA או שיא)

האינסולין שמסומן **פעיל** הוא האינסולין שבו משתמש הפרופיל הפועל שלכם. השדות שלו באפור: אי אפשר לערוך או למחוק אותו. כך שם האינסולין שמוצג בפרופיל הפועל תמיד תואם להגדרות שבאמת נמצאות בשימוש.

כדי לשנות את ה-DIA או את השיא שבשימוש:

1. יש לפתוח את **ניהול ← הגדרות אינסולין**. אם המסך נפתח לקריאה בלבד (**✏️ עיפרון** בסרגל העליון), יש להקיש על העיפרון ולבטל את נעילת ההגדרות.
2. יש להקיש על **+** (_הוספת אינסולין חדש_). **AAPS** יוצר עותק של האינסולין שמוצג במסך.
3. יש להגדיר את ה**שיא** ו/או את ה-**DIA** החדשים, ואז להקיש על סמל השמירה (בחלק העליון של המסך).
4. יש להקיש על **▶** (_הפעלת אינסולין_) ולאשר. האינסולין החדש הופך ל**פעיל**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** מוסיף אוטומטית לשם האינסולין את השיא, את ה-DIA ואת הריכוז (למשל _Fiasp 55m 8h U100_), כך שאפשר להבחין בין ההגדרות שלכם במבט אחד.
```

אפשר למחוק את האינסולין הישן כשהוא כבר לא פעיל.

### ההגדרות המוכנות של "טעינת שיא מתוך"

ב-**AAPS** 4 אין רשימה של סוגי אינסולין לבחירה. כל אינסולין משתמש באותה עקומת פעילות מעריכית; רק הערכים **שיא** ו-**DIA** שלו שונים. ההגדרות המוכנות של **טעינת שיא מתוך** בעורך האינסולין ממלאות בהקשה אחת את השיא המומלץ לסוגי האינסולין הנפוצים ביותר (הסמל הקטן ⓘ ליד **טעינת שיא מתוך** מציג אותם עם ערכי השיא שלהם). אחר כך עדיין אפשר לשנות את הערכים **שיא** ו-**DIA**.

יש לשנות את השיא מהערך המומלץ רק אם מבינים את ההשפעה של השינוי. [גרף עקומת האינסולין](#AapsScreens-insulin-profile) עוזר להבין את העקומות.

#### נובוראפיד

![עקומת אינסולין עם השיא של Novorapid](../images/Profile/ConfBuild_Insulin_RAO.png)

- מומלץ עבור Humalog, Novolog ו-Novorapid (נקרא _Rapid-Acting Oref_ ב-**AAPS** v3)
- שיא = 75 דקות אחרי ההזרקה

#### פיאספ

![עקומת אינסולין עם השיא של Fiasp](../images/Profile/ConfBuild_Insulin_URO.png)

- מומלץ עבור Fiasp (נקרא _Ultra-Rapid Oref_ ב-**AAPS** v3)
- שיא = 55 דקות אחרי ההזרקה

(Config-Builder-lyumjev)=
#### ליומג'ב

![עקומת אינסולין עם השיא של Lyumjev](../images/Profile/ConfBuild_Insulin_L.png)

- מומלץ עבור Lyumjev
- שיא = 45 דקות אחרי ההזרקה

#### שיא מותאם אישית

- ב-**AAPS** 4 אין סוג אינסולין נפרד בשם "Free-Peak Oref": אפשר להזין כל **שיא** (35 עד 120 דקות) ישירות ב[עורך האינסולין](#Config-Builder-insulin), בלי להשתמש בהגדרה מוכנה.
- שיא מותאם אישית שימושי אם משתמשים באינסולין שאינו ברשימה, או בתערובת של סוגי אינסולין שונים.

(Config-Builder-insulin-dia)=
### משך פעולת האינסולין (DIA) והשיא

```{warning}
בלולאה, הקטנה של ה-DIA או של השיא תמיד מגדילה את כמות האינסולין שניתנת. ה-DIA פועל ב-AAPS אחרת מאשר במערכות AID מסחריות, ושינויים לא זהירים בהגדרות האלה יכולים לשנות את מינון האינסולין בצורה גדולה או קטנה הרבה יותר מהצפוי.
```

AAPS מתאר את ציר הזמן של פעולת האינסולין בנוסחה מתמטית, שמוגדרת בעזרת ה-**DIA** והגדרת ה**שיא** שקשורה אליו מאוד. ה-DIA הוא משך הזמן התיאורטי עד שה-IOB מגיע לאפס, והשיא הוא נקודת הזמן שבה השפעת האינסולין היא החזקה ביותר. כך מתקבלות עקומת IOB ועקומת פעילות, שהיא פשוט **קצב** הירידה של ה-IOB.

חשוב לזכור שכאשר AAPS פועל בלולאה, זה נורמלי שיהיו תקופות של [בזאלי זמני אפס](#Open-APS-features-super-micro-bolus-smb). האינסולין הבזאלי החסר הזה מופחת במלואו מה-IOB, וזה מסביר למה בפועל ה-IOB מגיע לאפס שעות רבות לפני ה-DIA שהוגדר. אפשר לראות בנפרד את [IOB הבולוס ו-IOB הבזאלי](#aaps-screens-iob-cob-basal-sens) מהמסך הראשי.

כדי להגדיר את ה-DIA ואת השיא, יש להקיש על **ניהול** במסך הראשי, ואז על **הגדרות אינסולין**. AAPS מציג את הגדרות האינסולין הפעילות כך:

![דוגמה להגדרות אינסולין](../images/manage/insulin_profile.png)

בדוגמה הזו הגדרת השיא היא 55 דקות, ה-DIA הוא 8 שעות ו[ריכוז האינסולין](#Insulin-Concentration) הוא הריכוז הרגיל של 100 IU/mL.

בגלל ההשפעה של בזאלי זמני אפס שהוסברה למעלה, ובגלל הנוסחה שבה AAPS משתמש לירידת ה-IOB, רוב המשתמשים מגדירים DIA גבוה בבירור מאשר במערכות מסחריות. באופן כללי, אנשים רבים מגלים ש-**DIA** של 9 שעות מתאים להם. אחרי שתצברו יותר ניסיון עם AAPS ויהיה לכם פרופיל מכוונן היטב, תוכלו לנסות למצוא הגדרות DIA ושיא אישיות בעזרת המידע שלמטה.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

מכיוון שלקצב הבזאלי יש השפעה עקיפה על ירידת ה-IOB ב-AAPS, קצב בזאלי גבוה מדי יכול להסתיר DIA גבוה מדי, וגם להפך. הגיוני לכוונן קודם בזהירות את הקצבים הבזאליים, ורק אחר כך לשנות את ה-DIA ואת השיא. בנוסף, חשוב לזכור שהגדרות ה-DIA והשיא משפיעות זו על זו: ההשפעה של ה-DIA תלויה בשיא, וגם להפך.

התרשימים האלה מראים את ההשפעה המדויקת של ה-DIA והשיא על עקומות ה-IOB, בכל טווח הערכים המותרים.

שינוי ה-DIA:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

שינוי השיא:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

לבסוף, השוואה שבה ה-DIA והשיא משתנים במקביל. ההיגיון כאן הוא ששני הערכים משתנים באותו יחס, כך ש-`49/35 ~ 7/5`. או באופן דומה, `120/93 ~ 9/7`. המרווחים יהיו עקביים בלי קשר ל-DIA או לשיא ההתחלתיים, כל עוד השינוי היחסי זהה בשניהם.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

שימו לב שכאשר ה-DIA והשיא משתנים בצורה הזו, כל נקודה בעקומה זזה באותו יחס.

````

#### קריאה נוספת על הגדרות DIA ושיא

- [פרטים טכניים ורקע היסטורי מ-OpenAPS, הקודם של AAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) באתר Diabettech.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) באתר See My CGM (ארכיון).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) ומאמרים נוספים באתר Bionic Wookie, שממליצים על DIA של 9 שעות עבור Lyumjev, Fiasp, NovoRapid, Humalog.

(Config-Builder-bg-source)=
## מקור ערכי הסוכר
יש לבחור את מקור ערכי הסוכר שבו אתם משתמשים. ראו את הדף [מקורות ערכי סוכר](../Getting-Started/CompatiblesCgms.md) למידע נוסף על ההגדרה.

![הגדרות תצורה > מקור ערכי הסוכר](../images/v4/Configuration/configuration_bg_source.png)

יש לגלול למטה כדי לראות את שאר המקורות:

![הגדרות תצורה > מקור ערכי הסוכר, המשך](../images/v4/Configuration/configuration_bg_source_2.png)

![הגדרות תצורה > מקור ערכי הסוכר, סוף הרשימה](../images/v4/Configuration/configuration_bg_source_3.png)

- [נתוני סוכר מ-xDrip+](../CompatibleCgms/xDrip.md) - גם עבור אפליקציות תואמות כמו [Juggluco](../CompatibleCgms/Juggluco.md)
- [נתוני סוכר מ-NSClient](../CompatibleCgms/CgmNightscoutUpload.md) - רק אם אתם יודעים מה אתם עושים, ראו [מקורות ערכי סוכר](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp - נתמכות רק גרסה 4.15.57 וגרסאות חדשות יותר
- [BYODA (Build Your Own Dexcom App)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- MicroTech CGM App - עבור ה-CGM של Aidex / LinX
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) - אפליקציית Tomato עבור ההתקן MiaoMiao
- [Glunovo](https://infinovo.com/) - אפליקציית Glunovo עבור מערכת ה-CGM של Glunovo
- Intelligo - אפליקציית Intelligo
- Syai/Ottai - עבור האפליקציות Syai ו-Ottai (ראו [Syai Tag](../CompatibleCgms/SyaiTagX1.md) ו-[Ottai](../CompatibleCgms/OttaiM8.md))
- SI App - אפליקציית SI מתוקנת או אפליקציית Sibionics עבור ה-CGM של Sibionics
- Sino App - אפליקציה מתוקנת עבור ה-CGM של Sinocare
- קורא התראות - קורא ערכי סוכר מההתראות שמציגות אפליקציות ה-CGM הרשמיות (Dexcom, Medtronic, Eversense וכו')
- Instara - אפליקציית Instara
- נתוני סוכר אקראיים (Random BG) - מפיק נתוני סוכר אקראיים לבדיקות. אפשר להפעיל אותו רק בבנייה הנדסית (בנייה למפתחים) עם **משאבה וירטואלית**, ולכן בהתקנה רגילה של **AAPS** אי אפשר להשתמש בו.

## החלקה

![הגדרות תצורה > החלקה](../images/v4/Configuration/configuration_smoothing.png)

ראו [החלקת נתוני הגלוקוז בדם](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## כיול

יש לבחור איך **AAPS** מטפל בערכים שהוא מקבל מהחיישן שלכם:

- **ללא כיול**: ערכי החיישן משמשים כפי שהם. יש להשתמש באפשרות הזו כאשר החיישן כבר מכויל מהמפעל ומדויק. זו ברירת המחדל.
- **כיול ליניארי**: **AAPS** מתקן את ערכי החיישן בעזרת שיפוע והיסט שהוא מחשב ממדידות האצבע שלכם.

איך משתמשים ב**כיול ליניארי**:

1. יש לבחור **כיול ליניארי** בקטגוריה **כיול**.
2. כשמכניסים חיישן חדש, יש לרשום את החלפת החיישן: להשתמש ב**רישום החלפת חיישן** במסך הכיול, או להזין הכנסת חיישן CGM בפורטל הטיפולים. כך **AAPS** יודע מתי התחיל החיישן הנוכחי. אם **AAPS** מזהה פער של יותר מ-30 דקות בערכים, הוא עשוי לבקש לסמן החלפת חיישן; הבקשה הזו מופיעה רק במכשיר הראשי, לא במכשיר לקוח.
3. יש לפתוח את התוסף וללחוץ על **הוספת כיול**. יש להזין את ערך מדידת האצבע. **AAPS** מצמיד אותו לערך החיישן מ-10 הדקות האחרונות.

כיול מתקבל רק כאשר:

- נרשמה החלפת חיישן ועברו מאז לפחות **2 שעות** (זמן חימום),
- רמת הסוכר יציבה. אם היא משתנה מהר מדי, החלון מודיע על כך ומציג את המגבלה,
- יש ערך CGM מ-10 הדקות האחרונות,
- הכיול הוא לרגע הנוכחי. אי אפשר להזין ערכים ישנים של מדידת אצבע.

איך התיקון עובד:

- **AAPS** מעביר קו ישר דרך הזוגות של החיישן הנוכחי: `corrected value = slope × sensor value + offset`.
- לזוגות חדשים יש משקל גבוה יותר מאשר לזוגות ישנים: לזוג בן יומיים יש משקל של כ-37 %, ולזוג בן 4 ימים כ-14 %. כך הקו עוקב אחרי החיישן כאשר הוא סוטה עם הזמן.
- נדרשים לפחות **2 זוגות**.
- אם הזוגות קרובים זה לזה (הפרש של פחות מ-54 mg/dL / 3 mmol/L), רק הערכים מוזזים (היסט, בלי שיפוע).
- השיפוע נשמר בין 0.55 ל-1.6. שיפוע מחוץ לטווח הזה מוגבל לערך הקרוב ביותר.
- מגבלת בטיחות: אם התיקון ב-100 mg/dL (5.5 mmol/L) יהיה גדול מ-±30 mg/dL (1.7 mmol/L), לא מוחל תיקון. כך אתם מוגנים מפני הזנה שגויה.

מה זה משנה:

- הערך המתוקן משמש בכל מקום: ערך הסוכר במסך הראשי, הגרף והלולאה. ערכי החיישן עצמם לא משתנים. התיקון מוחל מעליהם, גם על הערכים הקודמים של החיישן הנוכחי.
- החלפת חיישן חדשה מתחילה מאפס. זוגות מחיישנים קודמים כבר לא נחשבים.
- בגרף, כיול מוצג כסימן בערך של מדידת האצבע.
- הכיולים מסונכרנים דרך Nightscout, כך שמכשירי הלקוח מציגים את אותם ערכים מתוקנים.

בדיקה ומחיקה של רשומות:

- **פתיחת תוסף** מציג את המצב (למשל _שיפוע 0.85, תיקון טווח אמצע -0.4_), גרף של הזוגות עם הקו, ואת רשימת הרשומות.
- אם רשומה שגויה (למשל, היה סוכר על האצבע), יש ללחוץ על סמל הפח שלידה. הקו מחושב מחדש מיד.

```{admonition} Using xDrip+ as BG source?
:class: note
ל-xDrip+ יש כיול משלו. יש לכייל במקום אחד בלבד, כדי שערכי החיישן לא יתוקנו פעמיים.
```

```{admonition} Calibrate with care
:class: warning
ערך שגוי של מדידת אצבע מוביל לערכי סוכר שגויים, ולכן למינון אינסולין שגוי. יש לשטוף ידיים לפני המדידה, ולא לכייל כאשר רמת הסוכר משתנה מהר.
```

![הגדרות תצורה > כיול](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## משאבה
בחרו את המשאבה שבה אתם משתמשים. ראו את דף [משאבות תואמות](../Getting-Started/CompatiblePumps.md) למידע נוסף על ההגדרה.

![הגדרות תצורה > משאבה](../images/v4/Configuration/configuration_pump_list_1.png)

יש לגלול למטה כדי לראות את כל מנהלי ההתקן של המשאבות:

![הגדרות תצורה > משאבה, המשך](../images/v4/Configuration/configuration_pump_list_2.png)

![הגדרות תצורה > משאבה, המשך](../images/v4/Configuration/configuration_pump_list_3.png)

![הגדרות תצורה > משאבה, סוף הרשימה](../images/v4/Configuration/configuration_pump_list_4.png)

כאשר בוחרים משאבה אחרת, **AAPS** מבקש לאשר את השינוי:

![אישור החלפת תוסף](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean (למשאבת DanaR לשוק המקומי)
- Dana Rv2 (משאבת DanaR עם שדרוג קושחה לא רשמי)
- [Dana-i / RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod עבור [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash עבור [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- משאבה וירטואלית: לולאה פתוחה - הצעות **AAPS** בלבד
  - בצעדים הראשונים שלכם עם **AAPS**, במהלך ה[משימות](../SettingUpAaps/CompletingTheObjectives.md) הראשונות
  - למשאבה שעדיין אין עבורה מנהל התקן

(config-builder-wrong-pump-data)=
### הודעה: "הנתונים מגיעים ממשאבה אחרת"

**AAPS** זוכר את המשאבה שאליה הוא מחובר (סוג המשאבה והמספר הסידורי). אם הוא מקבל נתונים ממשאבה אחרת, למשל אחרי שהמשאבה הוחלפה במשאבה חדשה מאותו דגם, הוא מציג את ההודעה הזו ומתעלם מהנתונים של המשאבה הזו:

![הנתונים מגיעים ממשאבה אחרת](../images/Screen_DifferentPump.png)

כדי להשתמש במשאבה החדשה, יש להחליף את מנהל ההתקן של המשאבה: לבחור **משאבה וירטואלית**, לאשר, ואז לבחור שוב את המשאבה שלכם. **AAPS** רושם אז את המשאבה שאליה הוא מחובר עכשיו.

(Config-Builder-sensitivity-detection)=

## זיהוי רגישות

![הגדרות תצורה > זיהוי רגישות](../images/v4/Configuration/configuration_sensitivity_detection.png)

בחרו את סוג זיהוי הרגישות. לפרטים נוספים על השיטות השונות, [המשיכו לקרוא כאן](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). הוא ינתח נתונים היסטוריים תוך כדי פעולה ויבצע התאמות אם יזהה שאתם מגיבים לאינסולין ברגישות גבוהה מהרגיל (או להפך, בתנגודת גבוהה יותר). פרטים נוספים על אופן החישוב של יחס הרגישות עצמו נמצאים ב[תכונות מרכזיות של AAPS > Autosens](#Open-APS-features-autosens).

אפשר לראות את הרגישות שלכם במסך הראשי ב[גרף נוסף](#AapsScreens-section-g-additional-graphs), על ידי בחירת SENS% וצפייה בקו הלבן. שימו לב שעליכם להיות ב[משימה 8](#objectives-objective8) כדי לאפשר לזיהוי הרגישות/[Autosens](#Open-APS-features-autosens) להתאים אוטומטית את כמות האינסולין הניתנת. לפני ההגעה למשימה זו, אחוז Autosens / הקו בגרף שלכם מוצגים למידע בלבד.

### הגדרות ספיגה
**AAPS** has two settings for the minimum carb impact, each with its own default: **SMB min 5m carbs impact** (default 8) is used with **Sensitivity Oref1**, and **AMA min 5m carbs impact** (default 3) with the other sensitivity plugins. You do not need to change anything by hand when you change the sensitivity plugin or the algorithm. See [min_5m_carbimpact](#Preferences-min_5m_carbimpact). הערך משמש רק במהלך פערים בקריאות **CGM**, או כאשר פעילות גופנית "מנצלת" את כל העלייה בסוכר שהייתה גורמת ל־**AAPS** להפחית את ה-COB. כאשר לא ניתן לחשב באופן דינמי את [ספיגת הפחמימות](../DailyLifeWithAaps/CobCalculation.md) לפי תגובות הסוכר בדם, הוא מחיל הפחתת ברירת מחדל בפחמימות שלכם. בעיקרון, זהו מנגנון בטיחות.

(Config-Builder-aps)=
## APS

![הגדרות תצורה > APS](../images/v4/Configuration/configuration_aps.png)

בחרו את אלגוריתם APS הרצוי להתאמות הטיפול. אפשר לראות את הפרטים הפעילים של האלגוריתם שנבחר בעזרת **פתיחת תוסף**.
- OpenAPS AMA
  - Advanced Meal Assist: אלגוריתם ישן שאינו מומלץ עוד.
  - במילים פשוטות, היתרון הוא שלאחר מתן בולוס ארוחה, המערכת יכולה להגדיר בזאלי זמני גבוה מהר יותר, אם אתם מזינים פחמימות באופן מהימן.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus: האלגוריתם העדכני ביותר, המומלץ לכל המשתמשים.
  - בניגוד ל־AMA, SMB אינו משתמש בבזאליים זמניים לשליטה ברמות הגלוקוז, אלא בעיקר ב**בולוסים זעירים מאוד** (Super Micro Boluses).
  - הערה: מומלץ להשתמש באלגוריתם זה מההתחלה, אף שלא יינתנו SMB בפועל עד [משימה 9](#objectives-objective9).
- [רגישות אוטומטית](#Open-APS-features-auto-isf)
  - אלגוריתם ניסיוני למשתמשים מתקדמים. הוא מופיע ברשימה רק אחרי שהמשימות הושלמו.

If switching from AMA to SMB algorithm, you do not need to change _min_5m_carbimpact_ by hand: the SMB setting is a separate one, with its own default of **8**. You find it in [Settings → Absorption settings](#Preferences-min_5m_carbimpact).

## לולאה

לא ניתן להשבית את המודול הזה, כי הוא חלק מרכזי של **AAPS**.

![הגדרות תצורה > לולאה](../images/v4/Configuration/configuration_loop.png)

## מגבלות

![הגדרות תצורה > מגבלות](../images/v4/Configuration/configuration_constraints.png)

### משימות

ל־**AAPS** יש תוכנית לימוד (סדרת משימות) שעליכם להשלים שלב אחר שלב. היא אמורה להנחות אתכם בבטחה בהגדרת מערכת לולאה סגורה.

ראו את דף ה[משימות](../SettingUpAaps/CompletingTheObjectives.md) למידע נוסף.

## תקשורת

בקטגוריה הזו (שנקראה **סנכרון** ב-**AAPS** v3) בוחרים אם ולאן **AAPS** ישלח את הנתונים שלכם.

![הגדרות תצורה > תקשורת](../images/v4/Configuration/configuration_communication.png)

יש לגלול למטה כדי לראות את שאר הרשימה:

![הגדרות תצורה > תקשורת, המשך](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

ניתן להשתמש בו כ[שרת דיווח](../SettingUpAaps/SettingUpTheReportingServer.md) ו/או ל[ניטור מרחוק](../RemoteFeatures/RemoteMonitoring.md) ול[שליטה מרחוק](../RemoteFeatures/RemoteControl.md).

ראו [סנכרון עם שרת הדיווח](#SetupWizard-synchronization-with-the-reporting-server-and-more) כדי להגדיר סנכרון של NSClientV3.

### Tidepool

ניתן להשתמש בו כ[שרת דיווח](../SettingUpAaps/SettingUpTheReportingServer.md).

ראו [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

משמש ל**שליחת** נתונים כמו ערכי סוכר וטיפולים ל-xDrip+ באותו טלפון. ההגדרות שלו כוללות גם את **שליחת מצב ל־xDrip+**, שורת מצב עם IOB ו-COB, ש-xDrip+ וחלק מאפליקציות השעון הנלוות מציגים.

### Open Humans

ראו [Open Humans](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Wear
ניטור ושליטה ב-**AAPS** משעון Wear OS. הגדרת השעון מוסברת בדף [שעון חכם עם Wear OS](../WearOS/WearOsSmartwatch.md). אחרי הפעלת התוסף, יש לבחור את האפשרויות שלו ב[הגדרות > Wear](#preferences-wear). השימוש בשעון מוסבר בדף [תפעול AAPS בעזרת שעון Wear OS](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### אפליקציות נלוות חיצוניות

משדר נתוני מצב של **AAPS** בטלפון, כדי שאפליקציות אחרות שמותקנות בו יוכלו להציג אותם — למשל אפליקציות נלוות לשעון או לווידג'טים. השידור כולל ערך סוכר ומגמה, IOB, COB, בזאלי ובזאלי זמני, שם הפרופיל, מצב הלולאה, סוללת הטלפון והמשאבה, רמת המכל והתקדמות הבולוס. יש להפעיל אותו רק אם אפליקציה נלווית שבה אתם משתמשים מבקשת את הנתונים האלה.

אפליקציות שידוע שהן קוראות את השידור הזה הן [WatchDrip+](https://bigdigital.home.blog/) (שעוני Xiaomi ו-Amazfit), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (רכיבים (complications) ווידג'טים ב-Wear OS, ו-Android Auto דרך GlucoDataAuto) ואפליקציית G-Watch. ההגדרה שלהן מתוארת בדף [שעונים חכמים ו־AAPS](#watches-external-companion-apps). חלק מהן משתמשות גם ב**שליחת מצב ל־xDrip+** מהתוסף **xDrip** שלמעלה, לשורת מצב עם IOB ו-COB.

בגרסאות קודמות התוסף הזה נקרא **Samsung Tizen**, על שם [אפליקציית G-Watch לשעוני Samsung Tizen](#Watchfaces-tizen) שעבורה הוא נוצר בהתחלה.

### Garmin

חיבור למכשיר Garmin (Fenix, Edge...)
## טיפולים
יש לפתוח את **התפריט** (☰) ולבחור [היסטוריית טיפולים](#aaps-screens-treatments) כדי לראות את הטיפולים שנרשמו. אם רוצים לערוך או למחוק רשומה (למשל אכלתם פחות פחמימות ממה שציפיתם), יש לבחור 'הסרה' ולהזין את הערך החדש (ולשנות את השעה אם צריך) דרך **טיפולים ← פחמימות** בסרגל הניווט התחתון (ראו [פחמימות](#screens-bolus-carbs)).

## כללי

ב-**AAPS** 4 הקטגוריה **כללי** ב**הגדרות תצורה** כוללת רק את **כוונון אוטומטי**. התכונות האחרות שמתוארות למטה זמינות תמיד, וכבר לא צריך להפעיל אותן כאן; בכל פסקה כתוב איפה למצוא אותן.

![הגדרות תצורה > כללי](../images/v4/Configuration/configuration_general.png)

### מסך הסקירה

[המסך הראשי](#AapsScreens-the-homescreen) של **AAPS** כבר לא תוסף, ואין לו הגדרות משלו ב**הגדרות תצורה**. האפשרויות שהיו כאן נמצאות עכשיו ב**הגדרות** (סמל גלגל השיניים): [הצגת הערות בתיבות דו־שיח](#Preferences-show-notes-field-in-treatments-dialogs), [אורות חיווי](#Preferences-status-lights) ו[אחוז הבולוס](#Preferences-deliver-this-part-of-bolus-wizard-result) שבו משתמש אשף הבולוס. אפשרות הסופר בולוס של **AAPS** 3.x [לא זמינה כהגדרה](#Preferences-advanced-settings-overview) ב-**AAPS** 4.

(Config-Builder-actions)=
### פעולות

הלשונית Actions (פעולות) של **AAPS** 3.x כבר לא קיימת. הלחצנים שלה נמצאים עכשיו בחלון **ניהול** — ראו [לאן נעלמה הלשונית Actions?](#screens-action-tab).

### אוטומציה

**ניהול ← אוטומציה** מאפשר לנהל את [האוטומציות](../DailyLifeWithAaps/Automations.md) שלכם, החל מ[משימה 10](#objectives-objective10).

(Config-Builder-sms-communicator)=
### תקשורת SMS
מאפשר למטפלים מרחוק לשלוט בחלק מתכונות **AAPS** באמצעות SMS. ראו [פקודות SMS](../RemoteFeatures/SMSCommands.md) למידע נוסף על ההגדרה.

### מזון
**ניהול ← מזון** מציג את הגדרות המזון המוכנות שהוגדרו במסד נתוני המזון של Nightscout, ראו [Nightscout Readme](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods) למידע נוסף על ההגדרה.

הערה: לא ניתן להשתמש ברשומות במחשבון **AAPS**. (תצוגה בלבד)

(Config-Builder-autotune)=
### Autotune

ניתן להפעיל Autotune, ראו [כאן](../AdvancedOptions/Autotune.md).

### תחזוקה

יש לפתוח את **התפריט** (☰) ולבחור **תחזוקה** כדי לייצא / לייבא הגדרות ולנהל את קובצי היומן.

![מסך התחזוקה, קובצי היומן](../images/screens/maintenance.png)

![מסך התחזוקה, ניהול קבצים](../images/screens/maintenance_2.png)

![מסך התחזוקה, ניהול מסד הנתונים](../images/screens/maintenance_3.png)

### הגדרות תצורה

נקרא עכשיו **הגדרות תצורה**: הדף הנוכחי.