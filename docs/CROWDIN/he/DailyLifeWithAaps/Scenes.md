(scenes)=
# תרחישים (הגדרות מוכנות למצבים)

**תרחיש** הוא הגדרה מוכנה עם שם, שמבצעת **כמה פעולות בבת אחת**. למשל, הגדרה של *שינה*, *פעילות גופנית* או *יום מחלה* שמחליפה פרופיל, מגדירה יעד זמני, מפעילה או משביתה SMB ומוסיפה הערה בפורטל הטיפולים, בלחיצה אחת, ואם רוצים, למשך זמן מוגדר.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## מהו תרחיש

במקום לשנות כמה דברים ידנית בכל פעם שמצב קבוע חוזר, מגדירים אותם פעם אחת כתרחיש ומפעילים אותו בלחיצה אחת. תרחיש יכול לכלול כל אחת מהפעולות האלה:

- **החלפת פרופיל**: החלפת הפרופיל ו/או שינוי שלו באחוזים (למשל 70 %).
- **יעד זמני**: הגדרת יעד זמני (למשל *פעילות*, *אכילה בקרוב* או ערך מותאם אישית).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **מצב הלולאה**: שינוי מצב ההפעלה (למשל למצב שמרני יותר).
- **הערה בפורטל הטיפולים**: רישום אירוע (למשל *פעילות גופנית*, *מחלה*) כדי שיופיע בגרף וב-Nightscout.

לתרחיש יש גם **משך**: זמן קבוע (דקות/שעות/ימים) או *ללא הגבלת זמן (סיום ידני)*. יש לו גם **פעולת סיום** שמתבצעת כשהוא מסתיים: **הודעה**, או **מעבר** לתרחיש אחר (למשל *יום מחלה ← פעילות גופנית*).

---

## ניהול תרחישים

יש לפתוח את **ניהול ← תרחישים** כדי לראות, ליצור, לערוך, להפעיל/להשבית ולשנות את הסדר של התרחישים.

![מסך ניהול התרחישים](../images/v4/Scenes/scenes_list.png)

כל כרטיס תרחיש מציג:

- **תיבת סימון** להפעלה/השבתה של התרחיש,
- **סמל** ו**שם**,
- סיכום, *"N פעולות, משך"*, ואת **→ התרחיש העוקב** אם התרחיש עובר לתרחיש אחר,
- ושלושה לחצנים: **▶ הפעלה**, **✏️ עריכה**, **🗑️ מחיקה**.

יש ללחוץ על הלחצן **+** כדי ליצור תרחיש חדש.

---

## יצירה או עריכה של תרחיש

### התחלה מתבנית

כדי **ליצור** תרחיש, יש ללחוץ על הלחצן **+** במסך התרחישים. השלב הראשון הוא **התחלה מתבנית**: בחירת תרחיש מוכן למצב נפוץ — *פעילות גופנית*, *יום מחלה*, *יום מחלה — הקאות*, *שינה*, *לילה לאחר פעילות גופנית*, *לפני ארוחה*, *אלכוהול*, *נהיגה*, *רחצה*, *השלב הלוטאלי*, *מזג אוויר חם*, *הליך רפואי* — או התחלה מתרחיש *ריק*. כל תבנית **ממלאת מראש את הפעולות המומלצות**, ואפשר לשנות הכול בשלבים הבאים. לדוגמה, התבנית *שינה* נמשכת 8 שעות ומגדירה יעד זמני: היא בוחרת את ההגדרה המוכנה של היעד הזמני *מותאם אישית* אם יש לכם כזו, ואחרת בוחרים הגדרה מוכנה בשלב *יעד זמני*.

!["התחלה מתבנית": בחירת נקודת התחלה](../images/v4/Scenes/templates_picker.png)

אחרי בחירת תבנית מוצג ההסבר שלה, *מתי* ו*למה* להשתמש בה, לפני שממשיכים:

![ההסבר של תבנית](../images/v4/Scenes/template_explanation.png)

### מעבר על הפעולות שלב אחר שלב

שאר העורך הוא אשף קצר **שלב אחר שלב**. כל שלב הוא סוג פעולה אחד עם מתג *"הכללת … בתרחיש"*. יש להפעיל אותו רק עבור הפעולות שהתרחיש צריך לבצע, ולהשאיר את השאר כבויים.

![עורך התרחיש: השלב החלפת פרופיל](../images/v4/Scenes/scene_editor.png)

עוברים בין השלבים עם **הבא**/**חזרה**: *החלפת פרופיל*, *יעד זמני*, *SMB*, *מצב הלולאה*, *הערה בפורטל הטיפולים*, אחר כך **משך** התרחיש, **פעולת הסיום** (הודעה או מעבר לתרחיש אחר), ולבסוף **השם והסמל** של התרחיש. בסיום יש לשמור. (כדי **לערוך** תרחיש קיים, יש ללחוץ על הלחצן **✏️** שלו. כך נכנסים ישירות לשלבים האלה.)

כל שלב מתחיל בהסבר קצר על מה שהפעולה עושה. כך נראים השלבים, כאן עם התבנית *פעילות גופנית*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![השלב יעד זמני](../images/v4/Scenes/scene_editor_step3.png)

**SMB**: הפעלה או השבתה של SMB כל עוד התרחיש פעיל:

![השלב SMB](../images/v4/Scenes/scene_editor_step4.png)

**מצב הפעלה**: אם רוצים, שינוי מצב הלולאה:

![השלב מצב הפעלה](../images/v4/Scenes/scene_editor_step5.png)

**פורטל טיפולים**: סוג האירוע וההערה שיירשמו:

![השלב פורטל טיפולים](../images/v4/Scenes/scene_editor_step6.png)

**משך**: כמה זמן התרחיש נשאר פעיל; 0 פירושו עד שמסיימים אותו ידנית:

![השלב משך](../images/v4/Scenes/scene_editor_step7.png)

**התרחיש העוקב**: אם רוצים, התרחיש שמתחיל כשהתרחיש הזה מסתיים:

![השלב התרחיש העוקב](../images/v4/Scenes/scene_editor_followup.png)

**תרחיש**: השם והסמל. יש ללחוץ על **סיום** כדי לשמור:

![השלב שם וסמל](../images/v4/Scenes/scene_editor_step9.png)

---

## הפעלת תרחיש

אפשר להפעיל תרחיש מרשימת **תרחישים** (הלחצן **▶**) או מהפריט **תרחישים** בסרגל הניווט התחתון. בחלון **תרחישים** של סרגל הניווט התחתון, כל תרחיש מציג את אותו סיכום כמו ברשימת התרחישים. **העיפרון** בראש החלון פותח את **ניהול ← תרחישים** כדי ליצור או לערוך תרחישים.

![חלון התרחישים של סרגל הניווט התחתון](../images/v4/Scenes/scenes_sheet.png)

אם [הגנת בולוס](#Preferences-protection) פעילה, **AAPS** מבקש אותה לפני שתרחיש מתחיל או מסתיים. לשינוי תרחיש נדרשת במקום זאת [ההגנה על הגדרות](#Preferences-settings-protection).

לפני שמשהו מתבצע מוצג **אישור** שמפרט בדיוק מה התרחיש יעשה, כדי שאפשר יהיה לבדוק אותו:

![אישור הפעלת תרחיש, עם רשימת הפעולות שהוא כולל](../images/v4/Scenes/scene_confirmation.png)

אם התרחיש עובר לתרחיש אחר, האישור מסתיים ב-**→** ובשם של התרחיש העוקב, כמו שהוא מוצג ברשימת התרחישים.

כאשר מפעילים את התרחיש מהפריט **תרחישים** בסרגל הניווט התחתון, האישור הוא חלון פשוט יותר עם אותה רשימת פעולות. יש ללחוץ על **אישור** כדי להפעיל:

![אישור תרחיש כשהוא מופעל מסרגל הניווט התחתון](../images/v4/Scenes/scene_confirmation_from_sheet.png)

אחרי האישור הפעולות מתבצעות, ו**התרחיש הפעיל** מוצג בראש מסך הסקירה עם לחצן **סיום תרחיש**. אם התרחיש עובר לתרחיש אחר, הבאנר מציג גם את שם התרחיש העוקב:

![באנר התרחיש הפעיל במסך הסקירה, עם הלחצן סיום תרחיש](../images/v4/Scenes/scene_active_banner.png)

הפעולות של התרחיש נשארות בתוקף עד ש:

- **משך** הזמן שלו מסתיים (**פעולת הסיום** מתבצעת: הודעה, או מעבר לתרחיש הבא), או
- לוחצים על **סיום תרחיש** כדי לסיים אותו ידנית. אם התרחיש עובר לתרחיש אחר, יש שתי אפשרויות: **דילוג אל** התרחיש העוקב (התרחיש הפעיל מסתיים והתרחיש העוקב מתחיל עכשיו), או **סיום תרחיש** (התרחיש הפעיל מסתיים והתרחיש העוקב לא מתחיל).

בתרחיש ללא תרחיש עוקב יש רק לאשר:

![החלון סיום תרחיש](../images/v4/Scenes/scene_end_dialog.png)

סיום של תרחיש **מבטל** את השינויים שהוא עשה (למשל את החלפת הפרופיל ואת היעד הזמני שהוא הפעיל). חלון **סיום תרחיש** מפרט מה יבוטל, למשל *ביטול יעד זמני*, *החזרת שינוי הפרופיל*, *הפעלה מחדש של SMB* או *ביטול עקיפת מצב ההפעלה*. רשומות פורטל הטיפולים שהתרחיש יצר נשארות: החלון מציין אז *רשומות פורטל הטיפולים לא יבוטלו*. חלון האישור שואל *לסיים את התרחיש "..." ולהחזיר את השינויים?* ומפרט מה יבוטל, שורה אחת לכל שינוי: לדוגמה *ביטול יעד זמני*, *החזרת שינוי הפרופיל*, *הפעלה מחדש של SMB* או *ביטול עקיפת מצב ההפעלה*. הערות פורטל הטיפולים נשארות: במקרה כזה הרשימה מסתיימת ב-*רשומות פורטל הטיפולים לא יבוטלו*. אותו אישור מופיע בין אם מסיימים את התרחיש מהבאנר במסך הראשי ובין אם ממסך התרחישים.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![חלון התרחישים כאשר תרחיש פעיל](../images/v4/Scenes/scenes_sheet_active.png)

כאשר משך הזמן מסתיים מעצמו, השינויים מבוטלים מיד והבאנר משתנה ל-**התרחיש הסתיים** עם לחצן **סגירה**. סגירה רק מסירה את הבאנר מהמסך. התרחיש עצמו כבר הסתיים, ולכן כללי אוטומציה ותרחיש עוקב ממשיכים בלי לחכות לה.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## הפעלת תרחישים מאוטומציה

לא חייבים להפעיל תרחיש ידנית: **אוטומציה** יכולה להריץ אותו. כאשר מוסיפים פעולה לכלל אוטומציה (**ניהול ← אוטומציה**), בבחירת הפעולה יש קטגוריה **תרחישים**:

- **הרצת תרחיש**: הפעלת תרחיש כשהטריגרים של הכלל מתקיימים (למשל בשעה מוגדרת, בהגעה למקום מסוים, או כשרמת הסוכר עוברת סף).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **הפעלת תרחיש** / **השבתת תרחיש**: הפיכת תרחיש לזמין (או ללא זמין) בלי להריץ אותו.

![הפעולות "תרחישים" בבחירת הפעולה של האוטומציה](../images/v4/Scenes/automation_scene_action.png)

האוטומציה יכולה גם **להגיב** לתרחיש: ברשימת הטריגרים יש טריגר **תרחיש**, כך שכלל יכול לפעול רק כאשר תרחיש מסוים פעיל. יחד עם **פעולת הסיום** של התרחיש (ביטול השינויים, הודעה או מעבר לתרחיש אחר), כך תרחישים יכולים להתחיל, להמשיך זה מזה ולהסתיים באופן אוטומטי.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## תרחישים עם מכשיר ראשי/מכשיר לקוח ועם שעון

**התרחיש הפעיל מסונכרן** בין כל המכשירים המצומדים: אם מפעילים אותו בטלפון אחד, גם האחרים מציגים אותו.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. ראו [שליטה בין מכשיר ראשי ↔ מכשיר לקוח](../RemoteFeatures/ClientMasterControl.md) כדי להבין איך זה עובד.

(scenes-from-watch)=
### משעון Wear OS

תרחישים זמינים ב**שעון Wear OS** בתור **אריח תרחיש**. יש להחליק אל האריח **תרחיש** בקרוסלת האריחים של השעון (אם הוא עדיין לא שם, יש להוסיף אותו קודם מרשימת האריחים של הקרוסלה) וללחוץ על התרחיש שרוצים להפעיל:

![אריח התרחיש בשעון Wear OS](../images/v4/Scenes/scene_watch_tile.png)

באריח יש ארבע משבצות. כברירת מחדל כל משבצת מתמלאת **אוטומטית** בתרחיש המופעל הבא, לפי הסדר שלהם בטלפון. כדי לבחור בעצמכם, יש **ללחוץ לחיצה ארוכה על האריח** ולפתוח את ההגדרות שלו: לכל אחת מארבע המשבצות אפשר להשאיר **אוטומטי**, להצמיד **תרחיש מסוים**, או לבחור **ללא** כדי להשאיר את המשבצת ריקה. משבצת שהוצמדה לתרחיש שנמחק או הושבת מאז מציגה **לא זמין**. יש לבחור לה תרחיש אחר.

אחר כך השעון מציג אישור: יש ללחוץ על **✓** כדי להפעיל, או להחליק אחורה כדי לבטל:

![אישור תרחיש בשעון](../images/v4/Scenes/scene_watch_confirm.png)

בדיוק כמו במכשיר לקוח, **המכשיר הראשי יוצר את האישור ומריץ את התרחיש**. השעון רק מעביר את הבקשה (דרך טלפון הלקוח, אם השעון מצומד למכשיר לקוח).

כל עוד תרחיש פועל, או שהבאנר **התרחיש הסתיים** עדיין מוצג בטלפון, האריח מציג לחצן **סיום** ומתחתיו את שם התרחיש. לחיצה עליו מסיימת את התרחיש הפעיל, או מסירה את הבאנר שנשאר, ישירות מהשעון.

אם התרחיש שפועל עובר לתרחיש אחר, האריח מציג גם לחצן **דילוג** ומתחתיו את שם התרחיש העוקב. אלה אותן שתי אפשרויות כמו בטלפון:

- **סיום**: התרחיש הפעיל מסתיים. האישור מציין שהתרחיש העוקב לא יתחיל.
- **דילוג**: התרחיש הפעיל מסתיים והתרחיש העוקב מתחיל עכשיו. האישור מציג את שמות שני התרחישים.

[מסך סטטוס הלולאה](#WearOsSmartwatch-loop-status) בשעון מציג גם את התרחיש הפעיל, את הזמן שנשאר לו ואת התרחיש העוקב.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
