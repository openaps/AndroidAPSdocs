(Open-APS-features-DynamicISF)=
# ISF דינמי (DynISF)

עד כה, עם **AMA** ו-**SMB**, **ISF** הוגדר ב**פרופיל** והיה קבוע בכל פרק זמן מוגדר ביום. אבל במציאות, ה-**ISF** של אדם אינו קבוע כל כך, והוא משתנה בהתאם לרמת ה**סוכר בדם (BG)**: כאשר רמת הסוכר גבוהה, המשתמש צריך יותר אינסולין כדי להוריד את ה**סוכר בדם (BG)** ב-50 mg/dL / 3 mmol/L מאשר כאשר ה**סוכר בדם (BG)** נמוך יותר. [Autosens](#Open-APS-features-autosens) היה האלגוריתם הראשון שניסה להתמודד עם בעיה זו באמצעות התאמת **ISF** מחוץ לזמני הארוחות.

**Dynamic ISF** (המכונה גם **DynISF**) משרת אותה מטרה, אך מתקדם יותר מכיוון שניתן להשתמש בו בכל עת. הוא מומלץ רק למשתמשים מתקדמים השולטים היטב בפקדים ובניטור של **AAPS**. קראו את [השיקולים בעת הפעלת Dynamic ISF](#dyn-isf-things-to-consider-when-activating-dynamicisf) להלן לפני שתנסו אותו.

```{admonition} CAUTION - Automations or Profile Percentage change
:class: warning

**Automations** should always be used with care. This is particularly so with **Dynamic ISF**.

When using **Dynamic ISF**, disable any temporary **Profile** change as an **Automation** rule, because it would cause **Dynamic ISF** to be overly aggressive in correction bolusing and result in hypoglycemia. This is the exact purpose of **Dynamic ISF** and so there is no need for **AAPS** to be told to provide additional insulin by way of Automation in the event of high **BGs**.

```

כדי להשתמש ב-**Dynamic ISF**, מסד הנתונים של **AAPS** חייב להכיל לפחות 7 ימים של נתוני **AAPS** של המשתמש.

## מה עושה Dynamic ISF?

**Dynamic ISF** מתאים באופן דינמי את גורם הרגישות לאינסולין (**ISF**) בהתאם לנתונים הבאים של המשתמש:

- המינון היומי הכולל של האינסולין (**TDD**); וכן
- ערכי הסוכר בדם הנוכחיים והחזויים.

בשימוש ב-**Dynamic ISF**, אין עוד שימוש כלל בערכי **ISF** שהוזנו ב**פרופיל**, למעט כחלופה כאשר אין מספיק נתוני TDD במסד הנתונים של **AAPS** (*למשל*, לאחר התקנה מחדש של האפליקציה).

**SMB/AMA** - דוגמה ל**פרופיל** משתמש עם **ISF** קבוע שהוגדר על ידי המשתמש ומשמש את **SMB** ואת **AMA**.

![ISF קבוע](../images/DynamicISF/profile_viewer_isf.png)

**Dynamic ISF** - דוגמה ל-**ISF** של משתמש שמשתנה בהתאם לקביעת **Dynamic ISF**.

![ISF דינמי](../images/DynamicISF/DynISF2.png)

האזור המוקף באדום מציג: `profile ISF` -> `ISF as calculated by DynISF`. <br/> הקשה על אזור זה מציגה חלון עם מידע נוסף, כמו ה-**ISF** המשמש במחשבון ובספיגת הפחמימות (ראו [שימושים נוספים ב-ISF](#dynisf-other-usages-of-isf) להלן).

ניתן להציג את ערך **DynISF** גם בגרף: יש להקיש על **הוספת גרף** מתחת לגרפים במסך הראשי ולבחור **רג' משתנה** (רגישות משתנה). הוא מוצג כקו לבן (בחלק התחתון של התמונה למעלה).

## כיצד מחושב Dynamic ISF?

**Dynamic ISF** משתמש במודל של Chris Wilson לקביעת **ISF**, במקום ערך ה-**ISF** הקבוע של המשתמש שהוגדר ב**פרופיל**. ניתן למצוא הסבר מפורט כאן: [Chris Wilson על רגישות לאינסולין (יחס תיקון) עם Loop and Learn, 2/6/2022](https://www.youtube.com/watch?v=oL49FhOts3c).

משוואת **Dynamic ISF** המיושמת היא: `ISF = 1800 / ((TDD * DynISF Adjust Factor) * Ln (( current BG / insulin divisor) + 1 ))`

המשתנים במשוואה זו מפורטים להלן.<br/> הערה: `Ln` פירושו לוגריתם טבעי, פונקציה מתמטית.

המימוש משתמש במשוואה לעיל לחישוב ה-**ISF** הנוכחי וב[תחזיות oref1 עבור **IOB**, **ZT** (בזאלי זמני אפס) ו-**UAM**](#aaps-screens-prediction-lines). הוא משמש גם עבור **COB** ובאשף הבולוס (ראו [שימושים נוספים ב-ISF](#dynisf-other-usages-of-isf) להלן).

### TDD (מינון יומי כולל)
TDD ישתמש בשילוב של הערכים הבאים:
1.  ממוצע **TDD** של 7 ימים;
2.  **TDD** של היום הקודם; וכן
3.  ממוצע משוקלל של השימוש באינסולין ב-8 השעות האחרונות, המושלך על 24 שעות.

ה-**TDD** המשמש במשוואה לעיל מחושב במשקל של שליש לכל אחד מהערכים לעיל.

### מקדם ההתאמה של Dynamic ISF

ערך זה מוגדר ב**הגדרות** של המשתמש ומשמש כדי להפוך את **Dynamic ISF** לאגרסיבי יותר או פחות. ראו את הסעיף [העדפות](#dyn-isf-preferences) להלן.

### מחלק האינסולין
מחלק האינסולין תלוי בשיא הפעילות של האינסולין שבו משתמשים ונמצא ביחס הפוך לזמן עד לשיא. עבור Lyumjev ערך זה הוא 75, עבור Fiasp הוא 65 ועבור אינסולין מהיר רגיל הוא 55.

### ISF המבוסס על סוכר חזוי לצורך החלטות מינון

הרגישות הדינמית מחושבת לפי ערך ה**סוכר הנוכחי בדם (BG)** ומוצגת כ-ISF הנוכחי שלכם ב-**AAPS**. אך בעת חישובי המינון, אלגוריתם oref1 מחשב ומשתמש במקום זאת ב-**ISF עתידי**.

הדבר נועד למנוע מתן כמות אינסולין גדולה מדי כאשר ה**סוכר בדם (BG)** נמוך או צפוי לרדת לרמה נמוכה.

**ISF עתידי** משתמש באותה נוסחה שתוארה לעיל, אך עשוי להשתמש ב**ערך הסוכר החזוי המזערי** במקום ב**סוכר הנוכחי בדם (BG)**. **ערך הסוכר החזוי המזערי**, [כפי שהוא מחושב ב-oref1](#aaps-screens-how-predictions-become-a-dosing-decision), הוא הערך הנמוך ביותר שרמת הסוכר צפויה להגיע אליו לאורך כל התחזיות.

* אם ה**סוכר בדם (BG)** הנוכחי מעל היעד<br/> **וגם** רמות ה**סוכר בדם (BG)** יציבות, בטווח +/- 3 mg/dL:<br/>ערך BG משמש בנוסחה כך: `average(minimum predicted BG, current BG)`.
* אם ה**סוכר בדם (BG)** בסוף התחזית מעל היעד ורמות הגלוקוז עולות,<br/> **או** ה**סוכר בדם (BG)** בסוף התחזית גבוה מה**סוכר בדם (BG)** הנוכחי:<br/>ערך BG משמש בנוסחה כך: `current BG`.
* אחרת:<br/>ערך BG משמש בנוסחה כך: `minimum predicted BG`.

להסבר פשוט יותר, ראו את צילום המסך להלן, הממחיש את המצב המתואר לעיל. נקודות כתומות משתמשות ב**סוכר החזוי בדם (BG)**, נקודות סגולות משתמשות ב-**average(predicted BG, current BG)** ונקודות כחולות משתמשות ב**סוכר הנוכחי בדם (BG)**.

![DynISF_BGValue.png](../images/DynamicISF/DynISF_BGValue.png)

(dynisf-other-usages-of-isf)=
## שימושים נוספים ב-ISF

### ISF וספיגת פחמימות פעילות

כמתואר בדף [חישוב פחמימות פעילות (COB)](../DailyLifeWithAaps/CobCalculation.md), בדרך כלל ספיגת הפחמימות הפעילות מחושבת באמצעות הנוסחה הבאה:   
`absorbed_carbs = deviation * ic / isf`  
בשימוש ב-**Dynamic ISF**, ה-**ISF** המשמש כאן הוא הממוצע של ערכי Dynamic ISF ב-24 השעות האחרונות.

### ISF באשף הבולוס

בעת שימוש ב[אשף הבולוס](#aaps-screens-bolus-wizard), **ISF** משמש להוספת תיקון אם ה**סוכר בדם (BG)** מעל היעד.

בשימוש ב-**Dynamic ISF**, ה-**ISF** המשמש כאן הוא הממוצע של ערכי Dynamic ISF ב-24 השעות האחרונות.

(dyn-isf-preferences)=
## הגדרות

כדי להפעיל, יש לסמן את **שימוש ברגישות דינמית** ב[הגדרות > OpenAPS SMB](#Preferences-openaps-smb-settings). לאחר הבחירה, הגדרות חדשות נעשות זמינות.

![הגדרות Dynamic ISF](../images/preferences/settings_dynamic_isf.png)

(dyn-isf-adjustment-factor)=
### מקדם התאמה של DynamicISF
**Dynamic ISF** פועל לפי כלל יחיד שאמור להתאים לכולם, ומכאן שאנשים עם אותו **TDD** אמורים להיות בעלי אותה רגישות. מכיוון שלכל משתמש רגישות אישית משלו, **מקדם ההתאמה** מאפשר למשתמש להגדיר אם הוא רגיש יותר או פחות לאינסולין מהאדם ה"סטנדרטי".

**מקדם ההתאמה** הוא ערך בין 1% ל-300%. הוא משמש כמכפיל של ערך **TDD**.

* העלאת ערך זה מעל 100 % הופכת את **DynISF** לאגרסיבי יותר: ערכי **ISF** נעשים *קטנים יותר* (_כלומר_, נדרש יותר אינסולין להורדה קטנה ברמות ה**סוכר בדם (BG)**)
* הורדת ערך זה מתחת ל-100% הופכת את **DynISF** לאגרסיבי פחות: ערכי **ISF** נעשים גדולים יותר (_כלומר_, נדרש פחות אינסולין להורדה קטנה ברמות ה**סוכר בדם (BG)**).

**מקדם ההתאמה** משתנה גם בעת הפעלת [**החלפת פרופיל** עם אחוז](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). ערך נמוך יותר של **אחוז הפרופיל** יקטין את **מקדם ההתאמה**, ולהפך עבור ערך גבוה יותר של **אחוז הפרופיל**.

למשל, אם **מקדם ההתאמה** שלכם הוא 80%, ומופעלת **החלפת פרופיל** ל-80%, **מקדם ההתאמה** שיתקבל יהיה `0.8*0.8=0.64`.

כלומר, בשימוש ב-**DynISF**, ניתן להשתמש ב**אחוז הפרופיל** כדי לכוונן ידנית את הרגישות שלכם באופן זמני. הדבר עשוי להיות שימושי בפעילות גופנית (אחוז נמוך יותר), במחלה (אחוז גבוה יותר) וכדומה.

### סף השהיה עקב ערך סוכר נמוך

ערך **סוכר בדם (BG)** שמתחתיו מתן האינסולין מושהה (low glucose suspend). ערך ברירת המחדל משתמש במודל היעד הרגיל. ניתן להגדיר ערך זה בין 60 mg/dL (3.3 mmol/L) ל-100 mg/dL (5.5 mmol/L). ערכים מתחת ל-65/3.6 גורמים לשימוש במודל ברירת המחדל.

### התאמת רגישות באמצעות DynamicISF

With DynamicISF, **ISF** is always calculated dynamically from **TDD** and current BG, whether this setting is on or off.

This setting (*"Adjust sensitivity calculations when using DynamicISF"*) replaces Autosens for basal and target only. It uses the ratio of the last 24h **TDD** to the 7-day average **TDD** to increase or decrease the basal rate, the same way Autosens does. If the options to adjust target with sensitivity are enabled, this ratio also adjusts the target.

The ratio is not applied to **ISF**, because the DynamicISF formula already uses **TDD**. Applying it again would count the same change in sensitivity twice.

When this setting is off, neither basal nor target is adjusted for sensitivity. Autosens stays disabled while DynamicISF is active.

If no insulin was given in the last 24 hours (for example, the pump was off or on a zero temp basal for a whole day), the 24h **TDD** is 0. In that case no adjustment is made and the loop keeps running.

```{admonition} High-carb days
:class: note
A day with more carbs than usual raises the 24h **TDD**. The ratio then reads this as resistance and raises basal, even if your sensitivity hasn't actually changed.
```

(dyn-isf-things-to-consider-when-activating-dynamicisf)=
## שיקולים בעת הפעלת Dynamic ISF

* **Dynamic ISF** מומלץ רק למשתמשים מתקדמים השולטים היטב בפקדים ובניטור של **AAPS**. רצוי שהמשתמשים יגיעו לאיזון טוב באמצעות **SMB** לפני המעבר ל-**Dynamic ISF**.
* כפי שצוין לעיל, כבו את כל ה[**אוטומציות**](../DailyLifeWithAaps/Automations.md) המפעילות **אחוז הפרופיל** בהתאם ל**סוכר בדם (BG)**, מכיוון שהפעולה תהיה אגרסיבית מדי ועלולה לגרום למתן עודף אינסולין! הדבר כבר מהווה חלק מאלגוריתם **Dynamic ISF**.
* [אחוז הפרופיל](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) מובא בחשבון בחישוב Dynamic ISF (ראו [מקדם ההתאמה של Dynamic ISF](#dyn-isf-adjustment-factor) לעיל). לא מומלץ להשתמש לאורך זמן בערך של **אחוז הפרופיל** שאינו 100%. אם קבעתם שה**פרופיל** שלכם השתנה, צרו **פרופיל** חדש עם הערכים המעודכנים שלכם, כדי לשחזר את ה**פרופיל** עם אחוז מסוים.
* ייתכן ש-**Dynamic ISF** לא יתאים לכולם. בפרט, ייתכן שתראו תוצאות בלתי צפויות אם אחד מהמצבים הבאים חל עליכם:
  * אורח חיים משתנה (דפוסי אכילה או פעילות גופנית לא עקביים)
  * TDD או רגישות שאינם עקביים מיום ליום.
* אין הנחיה מדויקת לקביעת הערך ההתחלתי של **מקדם ההתאמה**. עם זאת, כנקודת התחלה: בהנחה שערכי ה**פרופיל** שלכם נכונים, כאשר אתם בטווח ורמות ה**סוכר בדם (BG)** יציבות, ערך **DynISF** אמור להיות דומה לערך שהיה קודם ב**פרופיל** שלכם.<br/>אם אתם רואים ש-**Dynamic ISF** אגרסיבי מדי, הורידו את **מקדם ההתאמה**, ולהפך.
* אף ש-**DynISF** אינו משתמש כלל ב-**ISF של הפרופיל**, אם אתם מבחינים שהרגישות שלכם שונה מאוד מהערך שנשמר קודם ב**פרופיל**, כדאי לשקול לעדכן אותו. הדבר עשוי להועיל אם נתוני **AAPS** שלכם אובדים (_למשל_ טלפון חדש, גרסה חדשה של **AAPS**…), כי ה-**ISF של הפרופיל** ישמש כחלופה ב-7 הימים הבאים.