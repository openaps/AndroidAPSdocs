(food)= (food-your-food-database)=
# Food database

מסד הנתונים **מזון** הוא הרשימה האישית שלכם של מזונות שמורים. כל רשומה שומרת את ה**פחמימות** של המזון (ואם רוצים, גם שומן, חלבון, אנרגיה וקטגוריה). כך אפשר לשמור במקום אחד את מה שאוכלים לעיתים קרובות, ולהתחיל בולוס ממזון שמור שהפחמימות שלו כבר מולאו.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## פתיחת מסד נתוני המזון

יש לפתוח את מסך **ניהול** (בסרגל הניווט התחתון) ולבחור **מזון** (*"ניהול רשומות מסד נתוני המזון"*). ב-**AAPS** v4, מזון **כבר אינו תוסף**: אין צורך להפעיל שום דבר. זה מסך עצמאי שנפתח מ[חלונית הניהול](#v4changes-manage).

---

## רשימת המזון

המזונות מוצגים ברשימה שאפשר לגלול. כל שורה מציגה את **השם** של המזון, את **המנה / היחידה / הקטגוריה** שלו ואת **הפחמימות** שלו:

![רשימת מסד נתוני המזון, עם חיפוש ולחצן ההוספה](../images/v4/Food/food_list.png)

- **🔍 חיפוש** (למעלה): סינון הרשימה לפי **שם** (ללא הבדל בין אותיות גדולות לקטנות).
- **סינון לפי קטגוריה**: שבבים (chips) מאפשרים לצמצם את הרשימה ל**קטגוריה** אחת. אחרי שבוחרים קטגוריה, מופיעים שבבים של **תת קטגוריה** עבורה. (לחיצה נוספת על שבב שנבחר מבטלת את הבחירה.)
- **➕** (בפינה התחתונה): הוספת מזון חדש (ראו בהמשך).
- לחיצה על שורה פותחת את המזון ל**עריכה**.

אם ברשימה (או בסינון הנוכחי) אין רשומות, המסך מציג **אין נתונים**.

---

## הוספה ועריכה של מזון

יש ללחוץ על **➕** כדי להוסיף, או על שורה קיימת כדי לערוך. עורך נפתח כחלונית תחתונה (**הוספת מזון** / **עריכת מזון**):

![עורך המזון: שם, קטגוריה, מנה, פחמימות ורכיבי תזונה](../images/v4/Food/food_editor.png)

השדות הם:

- **שם**: חובה (אי אפשר לשמור בלעדיו).
- **קטגוריה** ו**תת קטגוריה**: לא חובה, משמשות לקיבוץ ולסינון של מזונות.
- **מנה** ו**יחידה**: גודל המנה הרגיל. ברירת המחדל של **יחידה** היא **g**.
- **פחמימות (גר')**: כמות הפחמימות במזון.
- **שומן (גר')**, **חלבון (גר')**, **אנרגיה (kJ)**: ערכים תזונתיים, לא חובה.

יש ללחוץ על **שמירה** כדי לשמור, או על **ביטול** כדי לבטל את השינויים. בעריכה של מזון קיים יש בעורך גם לחצן **מחיקה**.

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

---

## שימוש במזון לבולוס

בכל שורת מזון יש לחצן **מחשבון**. לחיצה עליו פותחת את **אשף בולוס** כשה**פחמימות** של המזון כבר מולאו, ו**השם** של המזון נוסף כהערה לטיפול. כך אפשר לאשר ולתת את הבולוס בלי להקליד שוב את הפחמימות.

```{admonition} The carbs value is used as-is
:class: note
מספר ה**פחמימות** השמור של המזון מועבר ישירות לאשף. **AAPS** לא מכפיל אותו במנה או בכמות שאכלתם. אם אכלתם כמות אחרת, יש לתקן את הפחמימות באשף לפני האישור. (אין בחירת מזון *בתוך* אשף הבולוס או חלון הפחמימות; מתחילים משורת המזון כאן.)
```

---

## מאיפה מגיעים המזונות (סנכרון עם Nightscout)

{bdg-info}`AAPS 4.0.2+`

The food list is shared through **Nightscout**, in **both directions**:

- **From Nightscout:** a food that is added or changed in Nightscout comes to **AAPS** by itself. You do not need a **Full sync**.
- **To Nightscout:** the main phone uploads the foods that you add, change or delete in **AAPS**. It is the only phone that writes food to Nightscout.
- **On a paired AAPSClient:** a client with the role **Caregiver** or higher changes food through the main phone. If the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only and the screen shows the reason. You can still search the list and use the calculator button.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
A food that you delete in Nightscout can stay on the main phone. Delete it in **AAPS**, then it is also removed from Nightscout.
```

This needs Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
The food list comes from Nightscout only with a **Full sync**. Foods that you add or change in **AAPS** stay on that phone. To share one list between your phones, edit it in the Nightscout food editor.
```

---

## לא בשעון

מסד נתוני המזון הוא תכונה של ה**טלפון**: אין דפדפן מזון, אריח (tile) או תפריט ב**שעון Wear OS**.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts checked in the code of AAPS 4.0.2: LoadFoodsRunner (download), DataSyncSelectorV3 (upload),
     FoodManagementViewModel (when a client can change food, delete with confirmation).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
