# הגדרת AAPS בשעון Wear OS

ההוראות הבאות חלות על ה־apk של **AAPS Wear** שעליכם לבנות. אם עדיין לא בניתם אותו, ראו את המדריך המקושר [כאן](../WearOS/BuildingAapsWearOS.md). בעת הבנייה, הקפידו להשתמש באותו קובץ keystore שבו השתמשתם עבור ה־apk של **AAPS** בטלפון.

ניתן להשתמש בחלק מהמידע גם עבור ה־apk של **AAPSClient** ושל **PumpControl** ל־**Wear**. כל אפליקציית **Wear** מתקשרת עם אפליקציית הטלפון התואמת לה. לדוגמה: ניתן להשתמש באפליקציה **AAPSClient Wear** להצגת נתוני **AAPSClient**, ולא נתוני **AAPS**. כאשר כמה גרסאות לקוח (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) מותקנות זו לצד זו, לאריחים של כל גרסה יש כותרת קטנה בצבע ההדגשה שלה, כדי שאפשר יהיה להבחין ביניהן בזמן ההחלקה.

## גרסאות Wear OS ותאימות

(wearos-watchface-changes)=

### שינויים בפני השעון ב-Wear OS (ההשפעה על פני השעון של AAPS)

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

ביוני 2025 Google [הודיעה על שינויים](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html) שמוציאים בהדרגה משימוש את מנוע פני השעון הישן (מנוע AndroidX / Wearable Support Library, או "WSL"), לטובת הפורמט ההצהרתי החדש **Watch Face Format**. פני השעון המותאמים אישית של **AAPS** בנויים על המנוע הישן. לכן, ככל שגרסת Wear OS חדשה יותר, כך גדל הסיכוי שפני שעון של AAPS יעבדו לא תקין או יפסיקו לעבוד.

השינוי משפיע רק על **פני השעון**. **הרכיבים** (complications) של AAPS, האריחים ופונקציות השליטה מרחוק אינם מושפעים. זו גם הסיבה ש**עדכון קושחה/מערכת בשעון Wear OS עלול לשבש את פני השעון של AAPS**, ואחרי עדכון אי אפשר להחזיר את השעון לגרסת Wear OS ישנה יותר. אם פני השעון של AAPS עובדים אצלכם כרגע, **כבו את העדכונים האוטומטיים של השעון**.
```

הטבלה שלהלן מסכמת איך השינוי של Google משפיע על פני השעון של AAPS (במנוע הישן), לפי גרסת Wear OS:

| גרסת Wear OS            | גרסת Android בבסיס | רמת API | ההשפעה על פני השעון של AAPS (הישנים)                                                                                                                                                                               |
| ----------------------- | ------------------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Wear OS 6               | Android 16         | 36      | **Legacy watchfaces no longer available** — AAPS installs a [Watch Face Format watchface](#wearos-aaps-v4-watchface) instead: your custom watchface, the AAPS V4 complications watchface or the Overview watchface |
| Wear OS 5               | Android 14         | 34      | **חמורה** — מצב פעיל (אינטראקטיבי) נכשל לעיתים קרובות, רכיבים קופאים, אנימציות נעצרות                                                                                                                              |
| Wear OS 4               | Android 13         | 33      | **בינונית** — האטה (throttling), עדכונים שלא מתקבלים, כשלים חלקיים                                                                                                                                                 |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11         | 30      | **נמוכה** — המנוע הישן עדיין נתמך                                                                                                                                                                                  |

אם השעון שלכם פועל בגרסה שבה פני השעון של AAPS אינם אמינים, ניתן במקום זאת להציג את נתוני AAPS באמצעות **רכיבים** (complications) בפני שעון תואמים, או להשתמש ב-[GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) עם רכיב, שמקבל נתונים מהתוסף [אפליקציות נלוות חיצוניות](#external-companion-apps) של **AAPS**. ב-**Wear OS 6 ומעלה**, AAPS מתקין פני שעון חלופיים שבנויים בפורמט החדש - ראו להלן.

(wearos-aaps-v4-watchface)=

### Wear OS 6 ומעלה — פני השעון ש-AAPS מתקין

שעונים עם **Wear OS 6 ומעלה** לא יכולים להפעיל את פני השעון הקלאסיים של AAPS כפני שעון. For these watches the AAPS watch app brings three watchfaces built in Google's new **Watch Face Format**. Wear OS lets an app install only **one** watchface, so you choose which one is on the watch:

- **פני שעון מותאמים אישית** (ברירת מחדל): מציגים את פני השעון המותאמים אישית שטענתם מהטלפון בעזרת **טעינת פני שעון** (ראו [מעבר לפני שעון של AAPS](#WearOS_changing-to-AAPS-watchface)). השעון מצייר את העיצוב שלכם כתמונה, ולכן כל פני השעון המותאמים אישית הקיימים עובדים. משבצות הרכיבים שפני שעון מותאמים אישית יכולים להגדיר **אינן זמינות** בתמונה הזו, כי Wear OS מעבירה נתוני רכיבים רק לפני שעון אמיתיים. לחיצה ארוכה על פני השעון פותחת את ההגדרה היחידה שלהם: האם התצוגה הקבועה (always-on) מציגה שעון פשוט או את העיצוב שלכם, מעומעם.
- **פני שעון עם רכיבים (Complications)** (פני השעון **AAPS V4**): **שבע משבצות הרכיבים** שלהם מגיעות **מוגדרות מראש עם נתוני AAPS**: ערך הסוכר, IOB, COB, [רכיב גרף הסוכר](#Watchfaces-complications), קצב בזאלי / יעד זמני, והסמל **מצב הפעלה** במשבצת השמאלית העליונה (הקשה עליו משנה את מצב הלולאה מהשעון). הקשה על השעה בחלק העליון פותחת את אפליקציית השעון המעורר בשעון. ניתן לשנות את מה שכל משבצת מציגה בעורך פני השעון.
- **Overview watchface** {bdg-info}`AAPS 4.0.2+`: a simple watchface that is easy to read and looks like the overview on the phone. It shows the BG circle, IOB, COB and one line for what the loop does with insulin now. See [Overview watchface](#wearos-overview-watchface).

You choose on the phone: open the **Wear** plugin and look under **Watchface installed on watch**. כרטיס זה מוצג רק כאשר מחובר שעון עם Wear OS 6 ומעלה.

{bdg-info}`AAPS 4.0.2+` Each watchface has a card with a preview picture and a short description. Swipe sideways to see the other cards. The card of the watchface that is on the watch has a frame and the text **On the watch**. To change the watchface, tap **Use on watch** on another card. (**AAPS** 4.0.1 and older show a list with the first two watchfaces.)

![Wear plugin with the watchface cards, the Overview watchface is on the watch](../images/wearos/wear_plugin_watchface_cards.png)

**AAPS** מבקש אישור, כי השעון מחליף את פני השעון מיד. When you change from the **Complications watchface** or the **Overview watchface** to another watchface, the complications you changed in the watch face editor go back to the defaults. The confirmation says so. The buttons for a custom watchface (**Load Watchface** and the others) are shown only while the **Custom watchface** card is in view. If you load a custom watchface while another watchface is on the watch, **AAPS** reminds you to select **Custom watchface**.

A card can show **Update AAPS on the watch to use this watchface** in the place of the button. Then the **AAPS** app on the watch is older than the one on the phone. Install the same version of **AAPS Wear** on the watch.

- פני השעון שנבחרו **מותקנים ומופעלים אוטומטית** בפעם הראשונה שאפליקציית השעון של AAPS פועלת בשעון כזה, והם **מתעדכנים אוטומטית** יחד עם אפליקציית השעון.
- אם הסרתם את פני השעון, בתחתית ה**תפריט הראשי** של AAPS בשעון מופיעה האפשרות **התקנת פני שעון** — הקישו עליה כדי להתקין אותם מחדש.

כאשר מחובר שעון עם Wear OS 5 או ישנה יותר, הכרטיס **פני השעון שמותקנים בשעון** לא מוצג בכלל (המנגנון שהוא משתמש בו דורש Wear OS 6); פני השעון הקלאסיים פועלים שם כמו קודם.

(wearos-complications-watchface-setup)=

### פני שעון עם רכיבים — הגדרה מומלצת

ב**פני שעון עם רכיבים (Complications)** יש שבע משבצות רכיבים. לחצו לחיצה ארוכה על פני השעון, הקישו על **Customize** ובחרו מקור נתונים לכל משבצת. המשבצות ממוספרות כמו בעורך פני השעון: **1** משמאל, **2** במרכז, **3** מימין, **4** הגרף, **5** למטה, **6** למעלה משמאל ו-**7** למעלה מימין.

| הגדרת ברירת מחדל                                                                              | הגדרה חלופית                                                                                  |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| ![פני שעון עם רכיבים, הגדרת ברירת מחדל](../images/wearos/complications_watchface_default.png) | ![פני שעון עם רכיבים, הגדרה חלופית](../images/wearos/complications_watchface_alternative.png) |

| משבצת | מיקום       | ברירת מחדל                                                                     | חלופה                                                   |
| ----- | ----------- | ------------------------------------------------------------------------------ | ------------------------------------------------------- |
| 1     | שמאל        | סמל אינסולין פעיל (IOB)                                                        | CoB & IoB                                               |
| 2     | מרכז        | ערכי סוכר                                                                      | ערכי סוכר                                               |
| 3     | ימין        | סמל CoB                                                                        | BR & יעד                                                |
| 4     | גרף         | גרף סוכר                                                                       | גרף סוכר                                                |
| 5     | למטה        | BR & יעד                                                                       | סוללת המעלה/הטלפון                                      |
| 6     | למעלה משמאל | מצב הפעלה                                                                      | מצב הפעלה                                               |
| 7     | למעלה מימין | סוללת המעלה/הטלפון, או קיצור דרך לאפליקציה אל **השתקת התראה של AAPS (נודניק)** | קיצור דרך לאפליקציה אל **השתקת התראה של AAPS (נודניק)** |

את קיצור הדרך **השתקת התראה של AAPS (נודניק)** בוחרים מתוך רכיבי **App shortcut** של השעון עצמו. הקשה עליו משתיקה (נודניק) את ההתראה שמצלצלת בטלפון.

```{tip}
הפעילו בשעון את **Always-on display** (תצוגה קבועה) (**Settings** > **Display**). כך פני השעון ממשיכים להציג את רמת הסוכר גם כשהיד למטה, במקום מסך ריק או שעון פשוט.
```

```{admonition} No complication data while the watch is locked
:class: note
אם מוגדר **Lock type** (סוג נעילה) תחת **Settings** > **Security and privacy**, השעון מסתיר את נתוני הרכיבים כשהוא נעול, ופני השעון מציגים משבצות ריקות עד שמבטלים את הנעילה. כדי שהנתונים יישארו גלויים, כבו את **Hide information** באותו תפריט.
```

(wearos-overview-watchface)=

### Overview watchface

{bdg-info}`AAPS 4.0.2+`

The **Overview watchface** is a simple watchface that is easy to read. It looks like the overview on the phone, so you do not have to learn two pictures. To put it on the watch, see [the watchface AAPS installs](#wearos-aaps-v4-watchface).

| Watchface                                                      | Carbs for later                                                                                 | Always-on display                                                                                 |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| ![Overview watchface](../images/wearos/overview_watchface.png) | ![Overview watchface with carbs for later](../images/wearos/overview_watchface_carbs_later.png) | ![Overview watchface on the always-on display](../images/wearos/overview_watchface_always_on.png) |

What it shows:

- **The BG circle** of the overview: the glucose value, the delta, the age of the reading and the trend. The running mode arrow and the SMB mark are on the ring, as on the phone.
- **IOB** and **COB** below the circle. Carbs that you entered for a later time show in the place of the name **COB**, for example "32 g later".
- **Insulin now**: one line for what the loop does with insulin now. It shows the temp basal in % and the last SMB. While the loop does not run (suspended, disconnected or disabled), it shows the time left. For a mode without an end it shows the name of the mode.
- **Two side bars** at the edge of the screen. By default the left bar shows the battery of the **AAPS** phone and the right bar shows the insulin left in the reservoir.

A tap opens the related screen of the watch app:

| Tap on                 | Opens                 |
| ---------------------- | --------------------- |
| The BG circle          | _גרף סוכר_            |
| The running mode arrow | _Running mode picker_ |
| IOB                    | _בולוס_               |
| COB                    | _Wizard_              |
| The insulin now line   | _Loop Status_         |

These are the taps with **Complication Tap Action** left at **Default**, see [Complication related settings](#WearOsSmartwatch-complication-settings). While **Wear control** is off on the phone, the running mode arrow, IOB and COB open the main menu.

**Side bars.** Long-press the watchface, tap **Customize** and pick a data source for **Left of the circle** and **Right of the circle**. A side bar shows a complication that has a gauge, such as [Uploader/Phone Battery or Reservoir](#Watchfaces-complications). A gauge of the watch itself, for example the watch battery, also works. Only the two side bars can be changed. The other parts of the watchface are fixed.

**Always-on display.** The always-on display shows the time and the same BG circle, dimmer, with the reading in white. Two switches in the watch face editor show or hide the other parts: **Always-on: IOB and COB** and **Always-on: insulin now**. Both are on by default. The side bars are not shown on the always-on display. The age of the reading counts up by itself, also while the watch sleeps.

**Old data.** A reading that is older than 12 minutes has a line through it. When the watch got no data from the phone for 12 minutes, the running mode arrow and the SMB mark go. The insulin now line is then empty, and IOB and COB show "--".

### Wear OS 3

התקינו את ה-apk של **AAPS Wear** באמצעות [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV),‏ Easy Fire Tools (מתואר להלן) או ADB.  
אין מגבלות על פעולות **AAPS Wear**.

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 ו-Wear OS 5

לדוגמה: Galaxy Watch 4, 5, 6, 7 ו-Ultra, או Pixel Watch, ש**לא** עודכנו עדיין ל-Wear OS 6. בדקו את הגרסה תחת **Settings** > **About watch** > **Software**.

התקינו את ה-apk של **AAPS Wear** באמצעות [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) (ל-Wear OS 5 פעלו לפי [הסרטון הזה](https://www.youtube.com/watch?v=yef_qGvcCnk)). כל הפונקציות של **AAPS Wear** עובדות, אבל פני השעון הקלאסיים של **AAPS** מוגבלים כמתואר בטבלה שלמעלה: מואטים ב-Wear OS 4, ונכשלים לעיתים קרובות ב-Wear OS 5.

```{admonition} Wear OS 5
:class: warning
ב-Wear OS 5 יש לבחור את פני השעון של AAPS בעזרת Wear Installer 2 מיד אחרי התקנת אפליקציית Wear: בסוף ההתקנה, תוכנת ההתקנה מציעה את פני השעון **AAPS (בהתאמה אישית)**. אם עברתם בטעות לפני שעון אחרים, חזרו על ההתקנה. ייתכן שלא ניתן יהיה לשנות את הגדרות פני השעון (כהה, מחיצות מותאמות וכו').

אם פני השעון הקלאסיים עובדים אצלכם כרגע, **כבו את העדכונים האוטומטיים של השעון**: סביר שעדכון הקושחה הבא ישבש אותם. אם בכל זאת תעדכנו ל-Wear OS 6, קראו את הסעיף שלמעלה: **AAPS** יתקין אז פני שעון משלו בפורמט החדש.
```

אם פני השעון לא אמינים מספיק, כדאי לשקול במקומם את [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) עם רכיב. לשם כך התוסף [אפליקציות נלוות חיצוניות](#external-companion-apps) צריך להיות מופעל ב-**AAPS**.

### Wear OS 6 ומעלה

לדוגמה: Galaxy Watch 4 ומעלה עם One UI 8 Watch, או Pixel Watch אחרי העדכון של 2025. רוב שעוני Galaxy ו-Pixel כבר קיבלו את העדכון הזה.

התקינו את ה-apk של **AAPS Wear** באמצעות [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV). פני השעון הקלאסיים לא זמינים; **AAPS** מתקין אוטומטית את פני השעון שנבחרו בטלפון, ראו [פני השעון ש-AAPS מתקין](#wearos-aaps-v4-watchface). אין מגבלות על פעולות **AAPS Wear**.

## איך להגדיר שעון חכם Samsung Galaxy Watch 4 עם **AAPS**

סעיף זה מניח שאין לכם ניסיון קודם בשעונים חכמים, ומספק היכרות בסיסית עם שעון פופולרי, **Galaxy Watch 4**, ולאחריה מדריך שלב אחר שלב להגדרת **AAPS** בשעון.

_המדריך הזה נכתב עבור Galaxy Watch עם Wear OS 3._ ב-Wear OS 4 ואילך השעון מבקש **קוד צימוד** כאשר טלפון או מחשב מתחברים דרך ADB. גם Wear Installer 2 וגם התהליך במסוף [שלהלן](#BuildingAapsWearOs-WearOS5-TShoot) תומכים בכך.

להלן מדריכי הגדרה בסיסיים ל-[Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU) ול-[Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)

## היכרות בסיסית עם שעון חכם

לאחר ההגדרה הבסיסית של השעון לפי הסרטון שלעיל, עברו ל-Play Store בטלפון והורידו את האפליקציות הבאות: "Galaxy Wearable", “Samsung” ואת “Easy Fire tools” או "Wear Installer 2".

יש סרטוני YouTube רבים של צדדים שלישיים שיעזרו לכם להכיר את השעון החכם החדש, למשל:

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

גם האפליקציה “Galaxy Wearable” כוללת סעיף של מדריך הוראות. פתחו galaxy wearable בטלפון, חפשו את השעון ונסו לצמד אותו לטלפון. בהתאם לגרסה, ייתכן שתתבקשו להתקין עוד אפליקציה אחת, “galaxy watch 4 plugin”, מ-Play Store (ההורדה נמשכת זמן מה). התקינו אותה בטלפון, ואז נסו שוב לצמד את השעון והטלפון באפליקציה wearable. עברו בסדרת התפריטים וסמנו את ההעדפות השונות.

## הגדרת חשבון Samsung

ודאו שבחשבון הדוא"ל שמשמש להגדרת חשבון Samsung מוגדר תאריך לידה של משתמש בגיל 13 ומעלה, אחרת קשה מאוד לאשר את ההרשאות של Samsung. אם נתתם לילדכם שמתחת לגיל 13 חשבון Gmail ואתם משתמשים בכתובת דוא"ל זו, לא ניתן פשוט לשנות אותו לחשבון מבוגר. דרך אחת לעקוף את זה היא לשנות את תאריך הלידה כך שהגיל הנוכחי יהיה 12 שנים ו-364 ימים. ביום הבא החשבון יומר לחשבון מבוגר, ותוכלו להתקדם בהגדרת חשבון Samsung.

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## העברת אפליקציית **AAPS** Wear לטלפון **AAPS** שלכם

ניתן להעביר את Wear.apk מ-Android Studio לטלפון באחת הדרכים הבאות:

a) שימוש בכבל USB להעברת קובץ ה-apk של **AAPS** wear לטלפון, ואז התקנה צדדית שלו בשעון. העבירו את Wear.apk לטלפון באמצעות USB, לתיקיית ההורדות; או

b) גזרו והדביקו את Wear.apk מ-Android Studio אל Gdrive שלכם.


להתקנה צדדית של AAPS בשעון ניתן להשתמש באחד מאלה: 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge (ADB) אנו ממליצים כאן על Wear Installer 2, מכיוון שההוראות והתהליך בסרטון ברורים ומוסברים היטב. אם Wear Installer 2 לא עובד אצלכם, נסו את Easy Fire Tools או ADB. שניהם מתוארים בהמשך.

### שימוש ב-Wear Installer 2 להתקנה צדדית של **AAPS** Wear מהטלפון בשעון

 ![סמל האפליקציה Wear Installer 2](../images/wearos/wear_installer2_icon.png)

ניתן להוריד לטלפון מ-Google Play את Wear Installer 2, שפותח על ידי [Malcolm Bryant](https://www.youtube.com/@Freepoc), ולהשתמש בו להתקנה צדדית של אפליקציית AAPS wear בשעון. האפליקציה כוללת [סרטון](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) שימושי שמסביר איך לבצע התקנה צדדית.

```{tip}
לשעוני Wear OS 5, פעלו לפי [סרטון זה](https://www.youtube.com/watch?v=yef_qGvcCnk).
ראו עצות לפתרון תקלות [להלן](#BuildingAapsWearOs-WearOS5-TShoot).
```

הסרטון מספק את כל הפרטים הנדרשים (עדיף לפתוח אותו במכשיר נפרד, כדי לצפות בו בזמן הגדרת הטלפון).

כפי שמצוין בסרטון, לאחר הסיום כבו את ADB debugging בשעון כדי למנוע התרוקנות של סוללת השעון החכם.

לחלופין, אך לא עבור Wear OS 5, תוכלו:

### להשתמש ב-Easy Fire tools להתקנה צדדית של **AAPS** wear בשעון

1) הורידו את _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ מ-Play Store לטלפון

![תמונה](../images/wearos/easyfire01.png)

2) הפעילו מצב מפתח בשעון (לאחר שהוגדר וחובר לטלפון):

עברו אל **הגדרות** > **מערכת** > **מידע כללי** > **גרסאות** (שמות התפריטים שונים בין יצרני השעונים — בחלק מהשעונים זה **אודות השעון** > **מידע על התוכנה** > **גרסת תוכנה**).

![תמונה](../images/wearos/easyfire02.png)

הקישו במהירות כמה פעמים על **מספר Build** (או **גרסת תוכנה**), עד שתופיע הודעה שמצב המפתחים הופעל.

![תמונה](../images/wearos/easyfire03.png)

חזרו אל **הגדרות** > **מערכת**: עכשיו מוצג תפריט חדש, **אפשרויות למפתחים**.

ב-**אפשרויות למפתחים**, הפעילו את **ניפוי באגים ב-ADB** ואת **ניפוי באגים אלחוטי**, ואשרו את ההודעות. מסך Wireless debugging מציג אז את **IP address & Port** של השעון, למשל: **192.168.1.214** : 5555. צריך רק את כתובת ה-IP (כאן **192.168.1.214**), בלי מספר הפורט שאחרי הנקודתיים. שימו לב שכתובת ה-IP יכולה להשתנות, למשל בכל פעם שעוברים לטלפון חדש עבור AAPS.

![תמונה](../images/wearos/easyfire04.png)

שלב 3) הזינו את כתובת ה-IP, _למשל_ **192.168.1.214**, ב-Easy Fire tools בטלפון (פתחו את תפריט ההמבורגר השמאלי, עברו להגדרות והזינו את כתובת ה-IP).

![תמונה](../images/wearos/easyfire05.png)

לאחר מכן לחצו על סמל שקע החשמל בצד ימין למעלה. הוא יהפוך לירוק לאחר החיבור.

![תמונה](../images/wearos/easyfire06.png)


שלב 4) פעלו לפי ההוראות [כאן](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true) להתקנה צדדית (כלומר העברה) של aaps-wear.apk בשעון החכם באמצעות Easy Fire tools


![תמונה](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### שימוש במסוף
חברו את השעון החכם והמחשב לאותה רשת Wi-Fi.

- להתקנת ADB, הורידו אותו מ: https://developer.android.com/tools/releases/platform-tools
- פתחו מסוף.
- ב-Windows, צרו תיקייה חדשה בשם `adb` בכונן `C:`. פתחו את הקובץ `platform-tools-latest-windows.zip` שהורדתם לעיל. העתיקו את כל הקבצים שבתוך `platform-tools` אל `C:\adb` ופתחו תיקייה זו בשורת פקודה (לחיצה ימנית ואז Open in Terminal). הקלידו את הפקודה שלהלן כדי להגדיר את הנתיב לתיקייה שבה נמצא ADB: `setx PATH "%PATH%;C:\adb"`
- ב-Mac, במקום התקנה ידנית, ניתן להשתמש ב-homebrew: `brew install android-platform-tools`

בשעון:
- עברו אל Settings → About watch → **Software Information**
- הקישו על Software version‏ 7 פעמים עד שתראו Developer mode enabled.
- עברו אל הגדרות ← אפשרויות למפתחים. הפעילו **ADB debugging**
- עברו אל הגדרות ← אפשרויות למפתחים ← ניפוי באגים אלחוטי ← **התאמה של מכשיר חדש**

יופיעו קוד צימוד של Wi-Fi, כתובת IP ופורט:

![מסך השעון מציג את קוד הצימוד של Wi-Fi, את כתובת ה-IP ואת הפורט](../images/wearos/watch_wifi_pairing_code.png)

- במסוף: `adb pair ipaddress:port` למשל `adb pair 10.10.1.125:36299`
- תתבקשו להזין את קוד הצימוד. הזינו אותו.
- תראו את התשובה:<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- במסוף, הקלידו: <br>`adb devices`.<br> אתם אמורים לראות משהו כזה:<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- עכשיו עברו במחשב לתיקייה שבה נמצא ה-apk של Wear, והקלידו<br> `adb install wear-full.apk` <br>במקום wear-full.apk יש לכתוב את השם של קובץ ה-apk שלכם.
- תראו:<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### המלצות כלליות לפתרון תקלות ב-Wear OS 5

- אל תשתמשו בשיתוף אינטרנט באמצעות Wi-Fi. זה לא יעבוד.
- אין צורך להפעיל adb debugging בטלפון (רק בשעון). השביתו adb debugging בטלפון.
- ודאו שאתם מתחברים לרשת המקומית שבה הטלפון והשעון יכולים לזהות זה את זה (אל תשתמשו ברשת Wi-Fi לאורחים לצורך החיבור).
- ודאו שהשעון והטלפון נמצאים באותה רשת ומחוברים לאותו התקן Wi-Fi. במיוחד מגבירי Wi-Fi או נקודות גישה עלולים ליצור בעיות.
- הקפידו להיות ליד הנתב הראשי, ואז הפעילו מחדש את הטלפון והשעון.

**צימוד:**

- בשעון: Wireless Debugging: רשמו את כתובת ה-IP.
- Wear Installer: הזינו את כתובת ה-IP באפליקציה Wear Installer.
- בחרו Pair new ורשמו את קוד הצימוד ומספר הפורט המוצגים.
- Wear Installer: הזינו את קוד הצימוד + רווח + מספר הפורט.
- Wear installer אמור לדווח שהצימוד הצליח. אם לא, צאו מ-Wear Installer ונסו שוב.

לאחר הצימוד, אתם אמורים להיות מסוגלים להתקין את ה-apk של AAPS wear:

- צאו מ-Wear Installer או סגרו אותו, ואז הפעילו אותו מחדש.
- ב-Wireless debug, רשמו את כתובת ה-IP ומספר הפורט, והקפידו לבדוק או להזין אותם ב-Wear Installer.
- הערה: מספר הפורט שונה מזה ששימש לצימוד!

## הגדרת החיבור בין השעון לטלפון מתוך **AAPS**

השלב האחרון הוא להגדיר את **AAPS** בטלפון לתקשורת עם **Wear.apk** בשעון. לשם כך יש להפעיל את התוסף Wear:

* עברו לאפליקציית **AAPS** בטלפון

* פתחו את **התפריט** (☰) בפינה העליונה ועברו אל **הגדרות תצורה** > **תקשורת**

* סמנו את התיבה **Wear**

![הגדרות תצורה > תקשורת, עם Wear מופעל](../images/v4/Configuration/configuration_communication_wear.png)

כדי לתת בולוס או לבצע פעולות אחרות מהשעון, הפעילו גם את **שליטה באמצעות Wear** ב-[הגדרות > Wear](#preferences-wear).

כדי לעבור לפני שעון אחרים של **AAPS**, יש ללחוץ לחיצה ארוכה על פני השעון במסך הבית של השעון ולהקיש על **Customize**. לאחר מכן החליקו ימינה עד שתגיעו לכל פני השעון של **AAPS**.

אם **AAPS** Wear.apk הותקן בהצלחה בהתקנה צדדית בשעון החכם, הוא ייראה כך:


![התוסף Wear מציג את שעון ה-Galaxy המחובר, ואת אפליקציית AAPS בשעון](../images/wearos/wear_apk_installed.png)


בחלק מהשעונים החכמים, כמו Samsung Galaxy, יש **להפעיל** את 'Remote Connection' תחת Advanced Features של Samsung Galaxy, כדי להשתמש ב-**Wear.apk** וב-**AAPS** מרחוק דרך Wi-Fi.

![Galaxy Wearable, ‏Advanced features, ‏Remote connection מופעל](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### פתרון תקלות בתקשורת בין שעון **AAPS** לטלפון **AAPS**

1.  אם EasyFire tools אינו מתחבר או שאתם מקבלים ‘authorisation failed’ > בדקו שכתובת ה-IP הוזנה כראוי.
2.  בדקו שהשעון החכם מחובר לאינטרנט (ולא רק לטלפון באמצעות Bluetooth).
3.  בדקו שטלפון **AAPS** והשעון החכם מצומדים או מקושרים באפליקציה של Samsung.
4.  ייתכן שיועיל גם להפעיל מחדש את הטלפון והשעון החכם באמצעות כיבוי והפעלה
5.  אם הצלחתם להוריד את Wear.apk לטלפון אבל לא מתקבלים נתוני סוכר, _בדקו_ שהתקנתם בשעון את ה-apk הנכון של **AAPS** Wear: אפליקציית השעון של בנייה בדפדפן היא הקובץ `aaps-wear-….apk`, ראו [בניית אפליקציית Wear](../WearOS/BuildingAapsWearOS.md). אם הקובץ שהתקנתם הוא אחד מאלה: a) apk של **AAPSClient** Wear (כשבטלפון פועל **AAPS**); b) קובץ `.aab`; או c) קובץ שבשמו מופיעה המילה ‘debug’, לא בחרתם את ה-apk הנכון של Wear OS בזמן הבנייה.
6.  בדקו שהנתב אינו מבודד את ההתקנים זה מזה.

עצות נוספות לפתרון תקלות נמצאות [כאן](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)

(WearOS_changing-to-AAPS-watchface)=

## מעבר לפני שעון של AAPS בשעון WearOS שלכם

בבנייה הרגילה של APK של AAPS Wear OS זמינים כמה פני שעון. לאחר התקנת APK של AAPS Wear בשעון, הם יהיו זמינים. אלה השלבים לבחירתם:

1. בשעון (בהנחה שהוא WearOS), לחצו לחיצה ארוכה על פני השעון הנוכחיים כדי לפתוח את מסך בחירת פני השעון. גללו עד הסוף ימינה עד שתראו את הלחצן "Add Watch Face", ובחרו בו

![מסך בחירת פני השעון עם הלחצן Add watch face](../images/wearos/watchface_add.png)

2. גללו ברשימה עד שתמצאו את "AAPS (בהתאמה אישית)" (בהתאם לשעון, פני השעון של אפליקציות מותקנות מופיעים בקטע "Downloaded" או מקובצים לפי אפליקציה), ולחצו על מרכז התמונה כדי להוסיף אותם לרשימה הקצרה של פני השעון הנוכחיים. אל תדאגו לגבי המראה הנוכחי של פני השעון "AAPS (בהתאמה אישית)"; בשלב הבא נבחר את העיצוב המועדף עליכם.

![רשימת פני השעון של AAPS, עם AAPS (בהתאמה אישית)](../images/wearos/watchface_list_aaps.png)

3. עכשיו פתחו את AAPS בטלפון ופתחו את התוסף Wear: **הגדרות תצורה** > **תקשורת** > **Wear** > **פתיחת תוסף** (אם **Wear** לא מסומן, סמנו אותו קודם).

![התוסף Wear עם הכרטיס פני שעון מותאמים אישית](../images/wearos/wear_plugin_custom_watchface.png)

4. לחצו על הלחצן "טעינת פני שעון" ובחרו את פני השעון שאתם אוהבים

![בחירה מרשימת פני השעון המותאמים אישית](../images/wearos/select_custom_watchface.png)

5. בדקו את השעון: פני השעון "AAPS (בהתאמה אישית)" אמורים עכשיו להציג את העיצוב שבחרתם. המתינו כמה שניות לרענון. המסך **Wear** בטלפון מציג עכשיו את השם של פני השעון שנטענו ותצוגה מקדימה שלהם. **מידע על פני השעון** מציג את הפרטים שלהם ואת השדות שהם כוללים, ו-**עוד פני שעון** פותח את [אתר השיתוף](../ExchangeSiteCustomWatchfaces/index.md), שבו ניתן להוריד פני שעון מותאמים אישית נוספים. עכשיו ניתן להתאים אישית את הרכיבים (complications) ועוד, בלחיצה ארוכה על פני השעון ואז לחיצה על הלחצן "Customize" בתמונת פני השעון.

```{admonition} Complications on a custom watchface
:class: note
פני שעון מותאמים אישית שנוצרו בגרסה 3.0 ומעלה של פורמט פני השעון המותאמים אישית יכולים לכלול עד חמש משבצות רכיבים. פני השעון מגדירים את המיקום והגודל שלהן (**פריסת רכיבים**). בשעון, לחצו לחיצה ארוכה על פני השעון, הקישו על **Customize** והקישו על **רכיב 1** עד **רכיב 5** כדי לבחור את מקור הנתונים שיוצג בכל משבצת. אותן שורות מופיעות באפליקציית AAPS בשעון תחת **הגדרות** > **AAPS (בהתאמה אישית)**; הקשה על אחת מהן שם פותחת את אותו בוחר. **עדיפות סוג הרכיב** קובעת אם משבצת מעדיפה ערך או מד, טקסט או סמל, כאשר מקור הנתונים מציע כמה סוגים. שינוי בעדיפות חל רק בפעם הבאה שבוחרים מקור נתונים לאותה משבצת.

המשבצות האלה פועלות רק בשעונים עם **Wear OS 5 או ישנה יותר**, שבהם פני השעון המותאמים אישית פועלים כפני שעון אמיתיים. ב-**Wear OS 6 ומעלה**, פני השעון המותאמים אישית מוצגים כתמונה בלי משבצות הרכיבים, ואין צורך בשלבים 1 ו-2 שלמעלה: ודאו ש**פני שעון מותאמים אישית** נבחרו תחת **פני השעון שמותקנים בשעון** בתוסף **Wear** בטלפון (ראו [פני השעון ש-AAPS מתקין](#wearos-aaps-v4-watchface)).
```

## פני השעון AAPSv2 - מקרא

![מקרא פני השעון AAPSv2](../images/wearos/Watchface_Legend.png)

A - הזמן מאז הפעלת הלולאה האחרונה

B - קריאת CGM

C - דקות מאז קריאת ה-CGM האחרונה

D - השינוי לעומת קריאת ה-CGM הקודמת (ב-mmol או ב-mg/dL)

E - השינוי הממוצע בקריאת CGM ב-15 הדקות האחרונות

F - סוללת הטלפון

G - קצב בזאלי (מוצג ב-U/h בזמן קצב רגיל וב-% בזמן בזאלי זמני (TBR))

H - BGI (השפעה על הסוכר בדם) -> המידה שבה הסוכר “אמור” לעלות או לרדת על סמך פעילות האינסולין בלבד.

I - פחמימות (פחמימות פעילות | פחמימות ממושכות עתידיות)

J - אינסולין פעיל (מבולוס | מבזאלי)
