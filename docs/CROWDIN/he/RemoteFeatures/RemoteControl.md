# שליטה מרחוק ב-AAPS

```{contents} In this page
:backlinks: entry
:depth: 2
```

קיימים ארבעה כלים יעילים מאוד לניהול **AAPS** מרחוק:

1) [פקודות SMS](#RemoteControl_SMS-Commands) (טלפון העוקב יכול להיות Android או iOS), 2) [AAPSClient](#RemoteControl_aapsclient) (מכשיר העוקב הוא טלפון או טאבלט Android, או מחשב Windows, Mac או Linux; ב-iPhone [בונים את האפליקציה בעצמכם](#aapsclient-iphone)) 3) [Nightscout](#RemoteControl_nightscout) (Android, iOS או מחשב/מכשיר אחר), בעיקר למעקב: ראו את ההערה על [שליטה ממכשיר לקוח](#client-master-control) בסעיף ההוא.  
4) [שעונים חכמים](#RemoteControl_smartwatches) (Android)

שלושת הראשונים מתאימים בעיקר למטפלים ולהורים, אך שעונים חכמים שימושיים מאוד למטפלים ולהורים **וגם** למבוגרים עם סוכרת עצמם.

![תמונה](../images/remote_control_and_following/AAPS_overview_remote_control_01.png)

(RemoteControl_SMS-Commands)=

## 1) פקודות SMS

ראו את הדף הייעודי [פקודות SMS](../RemoteFeatures/SMSCommands.md).

(RemoteControl_aapsclient)=
## 2) AAPSClient

**AAPSClient** נראה דומה מאוד ל-**AAPS** עצמו, ומציע למטפלים את אותם מסכים ולחצנים כדי לשלוח פקודות מרחוק ל-**AAPS**:

![מסך הבית של AAPSClient](../images/v4/AapsClient/aapsclient_home.png)

(remotecontrol-aapsclient-versions)=
### על AAPSClient, AAPSClient2 ו-AAPSClient3

יש 3 גרסאות של אפליקציית הלקוח: **AAPSClient**, **AAPSClient2** ו-**AAPSClient3**. הן פועלות באותו אופן. ההבדל היחיד הוא שניתן להתקין אותן זו לצד זו באותו טלפון עוקב.

מי שעוקב אחרי אדם אחד צריך רק את **AAPSClient**. כדי לעקוב אחרי אדם שני ולשלוט מרחוק במערכת שלו (עם אתר **Nightscout** משלו וטלפון **AAPS** משלו), יש להתקין גם את **AAPSClient2**, ואת **AAPSClient3** עבור אדם שלישי. כל אפליקציה מוגדרת ו[מצומדת](#aapsclient-pairing-with-the-master) בנפרד, עם אתר ה-**Nightscout** וטלפון ה-**AAPS** של האדם שהיא עוקבת אחריו.

כדי להבדיל בין האפליקציות, לחלק מהרכיבים יש צבע שונה: צהוב עבור **AAPSClient**, כחול עבור **AAPSClient2** וירוק עבור **AAPSClient3**. רכיבים אלה הם סמל האפליקציה, הרקע של הווידג'ט ואזור המצב של **AAPS** במסך הבית של האפליקציה. <br/> הערה: את האטימות של רקע הווידג'ט ניתן להגדיר בתצורת הווידג'ט. באטימות נמוכה קשה לראות את הצבע.

![צבעי הווידג'ט ואזור המצב של AAPSClient, AAPSClient2 ו-AAPSClient3](../images/remote_control_and_following/AAPSClient_and_AAPSClient2.png)

### הורדה והתקנה

ניתן להתקין **AAPSClient** בטלפון יחיד או במספר טלפונים של עוקבים (למשל הטלפון העוקב של הורה 1 ושל הורה 2), כדי ששני המטפלים יקבלו גישה ושליטה מרחוק בטלפון **AAPS** של המטופל.

להורדת **AAPSClient**, עברו ל-[מאגר GitHub](https://github.com/nightscout/AndroidAPS/releases/) ולחצו על הקובץ **“app-AAPSClient-release_x.x.x.x”** (ייתכן שזו גרסה חדשה יותר מזו המוצגת בצילום המסך להלן):

![תמונה](../images/remote_control_and_following/AAPSClient_download_02.png)

לאחר מכן עברו ל-_downloads_ במחשב שלכם. ב-Windows, _downloads_ יוצג ברצועה בצד ימין:

![תמונה](../images/remote_control_and_following/AAPSClient_download_folder_03.png)

לאחר ההורדה, לחצו על _show in folder_ כדי לאתר את הקובץ.

כעת ניתן להעביר את ה-apk של **AAPSClient** באחת מהדרכים:

העברה באמצעות כבל USB לטלפון העוקב; או גרירה לתיקיית Google drive ולאחר מכן הוספה לטלפון העוקב בלחיצה על הקובץ "app-AAPSClient-release".

אם אתם זקוקים ל-**AAPS** לעצמכם ול-**AAPSClient** למעקב אחר אדם אחר, תצטרכו לבנות **AAPSClient** בעצמכם במקום להוריד אותו ממאגר GitHub כמתואר לעיל. הסיבה היא שלא ניתן להתקין גם **AAPS** וגם **AAPSClient** באותו טלפון כשהם חתומים במפתחות שונים. <br/> לבניית **AAPSClient** בעצמכם, בצעו את אותו תהליך כמו ב-[בניית AAPS רגילה](../SettingUpAaps/BuildingAaps.md). בדף **Generate signed App Bundle or APK**, בחרו **aapsclientRelease** במקום **fullRelease**.

אותו כלל חל כשמתקינים כמה אפליקציות לקוח (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) בטלפון עוקב אחד: כולן חייבות להיות חתומות ב**אותו מפתח**. אחרת Android מסרב להתקין את השנייה (שגיאה `INSTALL_FAILED_DUPLICATE_PERMISSION`).

### סנכרון: הגדרת AAPSClient ו-AAPS

לאחר שה-apk של __AAPSClient__ מותקן בטלפון העוקב, יש לוודא ש-**NSClientV3** מוגדר באותו אופן בשני הטלפונים עבור Nightscout 15 (ראו את [הערות העדכון](../Maintenance/UpdateToNewVersion.md)). הדוגמה שלהלן מציגה את הגדרת הסנכרון עם NSClientV3 ו-Nightscout 15; ב-__AAPS__ זמינים גם מקורות נתונים אחרים (למשל xDrip).

ב**הגדרות תצורה** > **תקשורת**, הנתונים מסונכרנים עם Nightscout באמצעות __NSClientV3__ (בעזרת ה-API v3), עם אותה הגדרה גם ב-__AAPS__ וגם בטלפון העוקב.

![הגדרות תצורה > תקשורת, כאשר NSClientV3 נבחר](../images/v4/Configuration/configuration_communication.png)

יש לוודא ש__שני__ הטלפונים, AAPS ו-AAPS Client, מסונכרנים ביניהם, על ידי הגדרת NSClientV3 בכל אחד מהם. בטלפון העוקב ניתן במקום זאת לסרוק קוד QR שמוצג ב-**AAPS**, ראו [צימוד AAPSClient עם AAPS](#remotecontrol-pairing) בהמשך:

- יש להזין את **כתובת Nightscout** ב**הגדרות** של NSClientV3

- יש להזין את **אסימון גישה של Nightscout** באותן הגדרות. נא לפעול לפי ההנחיות [כאן](https://nightscout.github.io/nightscout/security/#create-a-token). בטלפון **AAPS** יש להשתמש ב**אסימון מנהל (admin)**: בעזרתו **AAPS** יוצר אסימון נפרד לכל טלפון עוקב.

- יש להפעיל את **שימוש ב־WebSockets** ב**שני** הטלפונים. Websockets הם **חובה** לשליטה מרחוק מ-**AAPSClient**, בשני הטלפונים. בלעדיהם, **AAPSClient** יכול לעקוב אחרי **AAPS** אבל לא יכול לשלוט בו. בשני הטלפונים הם גם מאיצים את הסנכרון, במחיר של צריכת סוללה מעט גבוהה יותר.

  השרת המארח של Nightscout חייב לתמוך ב-websockets. אם חיבור ה-websocket מתנתק שוב ושוב, השליטה מרחוק לא עובדת. ראו [פתרון תקלות ב-NSClient](../GettingHelp/TroubleshootingNsClient.md).

![הגדרות > NSClientV3 עם כתובת Nightscout, אסימון גישה של Nightscout ושימוש ב־WebSockets](../images/preferences/settings_nsclient.png)


יש לוודא שגם __AAPSClient__ וגם __AAPS__ מציגים ‘מחובר’ במסך **NSClientV3** בכל טלפון. בשלב זה **AAPSClient** עוקב אחר **AAPS** (ערכי סוכר, טיפולים, פרופיל), אבל עדיין לא יכול לשלוט בו: יש לצמד את שני הטלפונים כמתואר בהמשך.

(remotecontrol-pairing)=
### צימוד AAPSClient עם AAPS (שליטה מרחוק)

החל מגרסה 4 של **AAPS**, **AAPSClient** שולט ב-**AAPS** דרך חיבור מאובטח ו**מצומד**. סנכרון לבד אינו מספיק: עד שהטלפונים מצומדים, **AAPSClient** מציג רק את **ניהול** עם **פרופיל** לצפייה בלבד ואת **צימוד למכשיר ראשי**.

1. בטלפון **AAPS**, יש לפתוח את **ניהול ← לקוחות מורשים** ולהפעיל את **מתן אפשרות לשליטה ממכשיר לקוח** (כבוי כברירת מחדל, ותמיד מופעל במצב פשוט).
2. יש ללחוץ על **+**, להזין שם לטלפון העוקב, לבחור את אופן ההגדרה שלו ולבחור את ה**תפקיד** שלו:
   - **קוד QR: Nightscout וצימוד** — **AAPS** מציג קוד QR שמגדיר את Nightscout בטלפון העוקב ומצמד אותו, בסריקה אחת. לשם כך נדרש אסימון מנהל (admin) בהגדרות NSClientV3 של טלפון ה-**AAPS**.
   - **PIN** — לטלפון עוקב בלי מצלמה, שכבר מחובר ל-Nightscout: יש לרשום את קוד ה-**PIN** החד-פעמי (תקף כשתי דקות).
3. בטלפון **AAPSClient**, יש לסרוק את הקוד (באשף ההתקנה, או ב-**ניהול ← צימוד למכשיר ראשי ← סריקת קוד QR**), או לפתוח את **ניהול ← צימוד למכשיר ראשי** ולהזין את ה-PIN. אישור.

לאחר מכן הטלפון העוקב מופיע כ**פעיל** ברשימת **לקוחות מורשים**, ו-**AAPSClient** מציג את **טיפולים**, **תרחישים** ו-**ניהול**. הטלפון העוקב מקבל אסימון Nightscout משלו, רק עם ההרשאות שהוא צריך. התהליך המלא, עם צילומי מסך ופתרון תקלות, נמצא ב-[שליטה בין מכשיר ראשי ↔ מכשיר לקוח](#client_master_master_setup).

כדי לבדוק שההגדרה עובדת: יש להזין פחמימות ב-**AAPSClient**, לאשר את הכמות המוצגת ולבדוק שהרשומה מופיעה ב**טיפולים** בשני הטלפונים.

(remotecontrol-nightscout-access-token)=

### פתרון תקלות בהגדרת 'אסימון גישה של Nightscout'

ההגדרה המדויקת של 'אסימון גישה של Nightscout' עשויה להיות שונה, בהתאם לשאלה אם ספק ה-Nightscout שלכם הוא אתר אירוח בתשלום או לא.

אם **AAPS** לא מקבל את 'אסימון גישה של Nightscout' ואתם משתמשים באתר Nightscout באירוח בתשלום, כדאי לפנות קודם לספק ה-Nightscout שלכם כדי לפתור את הבעיות ב'אסימון גישה של Nightscout'. אחרת, פנו לקבוצת **AAPS**, אך לפני כן בדקו שוב שפעלתם נכון לפי ההנחיות [כאן](https://nightscout.github.io/nightscout/security/#create-a-token).

### מה AAPSClient מציע

לאחר הצימוד, **AAPSClient** מציע למטפלים כמעט את אותם מסכים כמו **AAPS** עצמו:

- **טיפולים**: בולוס אינסולין, פחמימות ואשף הבולוס.
- **תרחישים**: הפעלה ועצירה של [תרחישים](../DailyLifeWithAaps/Scenes.md).
- **ניהול**: פרופילים, הגדרות אינסולין, יעדים זמניים, אשף מהיר, אוטומציה, מזון, סבב אתרי עירוי, צימוד והבזאלי הזמני הפעיל.
- **תפריט ראשי**: היסטוריית טיפולים, דפדפן היסטוריה, סטטיסטיקה, תחזוקה, הגדרות תצורה.

ב-**AAPSClient** אין משאבה ואין משימות. ראו [האפליקציה AAPSClient](AapsClient.md) לתיאור מפורט.

**AAPSClient** מאפשר למטפלים לבצע מרחוק את רוב השינויים שמותרים ישירות ב-**AAPS**, **כולל בולוסים של אינסולין**, דרך הרשת הסלולרית או האינטרנט. כל פקודה נחתמת ונשלחת דרך Nightscout לטלפון ה-**AAPS**, שבודק אותה מול הנתונים שלו, מגביל אותה, מציג לכם אישור משלו, ורק אז מבצע אותה. **AAPSClient** _יכול_ להיות מהיר הרבה יותר מ[פקודות SMS](../RemoteFeatures/SMSCommands.md), במיוחד בפקודות שדורשות אימות.

טיפולים שהוזנו ב-Nightscout בדרכים אחרות (למשל באתר Nightscout) לא מוחלים כל עוד השליטה ממכשיר לקוח מופעלת: **AAPS** נמצא אז ב[מצב מוקשח](#client-master-control-hardened-mode) ומקבל שינויים רק ממכשירי לקוח מצומדים. כשהשליטה ממכשיר לקוח כבויה, הם מוחלים רק אם אפשרויות **קבלת … מ־Nightscout** המתאימות מופעלות ב[חלק הסנכרון בהעדפות NSClient](#Preferences-nsclient-synchronization).

שליטה מרחוק דרך **AAPSClient** מומלצת רק אם הסנכרון שלכם עובד היטב (_כלומר_ אינכם רואים שינויים לא רצויים בנתונים, כמו שינוי עצמי של TT, ‏TBR וכו').

### אפשרויות AAPSClient עם שעון חכם

שעון חכם יכול להיות כלי שימושי מאוד לניהול **AAPS** אצל ילדים. אפשריות מספר תצורות שונות. אם **AAPSClient** מותקן בטלפון המטפל, ניתן להוריד ולהתקין את [אפליקציית **AAPSClient WearOS**](https://github.com/nightscout/AndroidAPS/releases/) בשעון חכם תואם המחובר לטלפון ההורה. כך יוצגו ערך הסוכר הנוכחי ומצב הלולאה. לאחר ש-**AAPSClient** מצומד עם **AAPS**, הפעולות מהשעון (כולל בולוסים, פחמימות, יעדים זמניים והחלפות פרופיל) מועברות דרך **AAPSClient** אל **AAPS**, שמאשר ומבצע אותן: ראו [Wear OS במכשיר לקוח](#clientmastercontrol-wear-os-on-a-client). ניתן לקרוא עוד על שעונים חכמים [כאן](#remotecontrol-smartwatches).

(RemoteControl_nightscout)=
## 3) Nightscout

בנוסף לכך ש-Nightscout הוא שרת ב"ענן", קיימת גם אפליקציית **Nightscout** ייעודית שניתן להוריד ישירות מ-App Store ב-iPhone שלכם. אם טלפון העוקב שלכם הוא Android, אין אפליקציית Nightscout ייעודית ועדיף להשתמש ב-[**AAPSClient**](#RemoteControl_aapsclient). אם ברצונכם רק לעקוב ולא לשלוח טיפולים, ניתן להוריד ולהתקין את אפליקציית [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) מ-Playstore.

לאחר התקנת אפליקציית **Nightscout** ב-iPhone שלכם, פתחו אותה ופעלו לפי הנחיות ההגדרה, תוך הזנת כתובת Nightscout שלכם (ראו להלן, משמאל). צורת הכתובת עשויה להשתנות בהתאם לאופן האירוח של Nightscout שלכם. (_למשל_ http://youraddresshere.herokuapp.com). לאחר מכן הזינו את סוד ה-API של Nightscout (ראו להלן, מימין). אם אינכם מתבקשים להזין את סיסמת ה-API, עליכם להזין אותה באמצעות לחיצה על המנעול בחלק העליון של האפליקציה:

![תמונה](../images/remote_control_and_following/remote-control-24.png)

מידע נוסף על ההגדרה זמין ישירות ב-[Nightscout](https://nightscout.github.io/nightscout/discover/)

בכניסה הראשונה תראו תצוגה פשוטה מאוד. התאימו אישית את אפשרויות התצוגה באמצעות בחירת ה"המבורגר" בפינה הימנית העליונה וגלילה למטה:

![תמונה](../images/remote_control_and_following/remote-control-25.png)

גללו למטה עד “Settings”. ייתכן שתרצו לשנות את “scale” ל-“linear”, מכיוון שברירת המחדל של תצוגת הסוכר היא לוגריתמית, ולבחור “default” תחת “render basal” כדי שהבזאלי של המשאבה יוצג.

![תמונה](../images/remote_control_and_following/remote-control-25b.png)

בחרו את האפשרויות הרצויות לכם. בטלו את סימון ההתראות אם אתם משתמשים באפליקציה אחרת להתראות.

![תמונה](../images/remote_control_and_following/remote-control-26.png)

המשיכו לגלול למטה עד “show plugins”.

יש לוודא ש-“careportal” מסומן. ניתן לבחור גם מדדים נוספים (השימושיים ביותר הם: IOB, care portal, pump, cannula age, insulin age, basal profile ו-OpenAPS).

כעת חשוב ללחוץ על “save” בתחתית כדי שהשינויים ייכנסו לתוקף.

![תמונה](../images/remote_control_and_following/remote-control-27.png)

לאחר לחיצה על “save”, האפליקציה תחזור למסך Nightscout הראשי שלכם, שייראה בערך כך:

1. ערך הגלוקוז הנוכחי
2. מידע על מצב מערכת AAPS - לחצו על הלשוניות השונות במסך להצגת פרטים נוספים. הוסיפו או הסירו אפשרויות תצוגה אלה באמצעות תפריט ההמבורגר.
3. גרף הגלוקוז האחרון עם טיפולים (פחמימות ובולוסים)
4. גרף גלוקוז לטווח ארוך יותר
5. תפריט "המבורגר" להגדרת אפשרויות תצוגה, יצירת דוחות, עריכת פרופילים וכלי ניהול Nightscout
6. תפריט "**+**" להזנת טיפולים (ראו [בהמשך](#RemoteControl_nightscout-treatments) מתי **AAPS** מחיל אותם).
7. בחירת פרק זמן אחר לתצוגה
8. פרופיל האינסולין הבזאלי
9. קו ירוק = גלוקוז היסטורי קווים כחולים = גלוקוז חזוי

![תמונה](../images/remote_control_and_following/remote-control-28.png)

מבט מפורט יותר בתפריט השמאלי העליון של אפליקציית Nightscout:

1. עריכה בדיעבד ב-Careportal
2. הפעלת/השבתת התראות
3. המבורגר - להגדרת העדפות
4. Careportal - רישום טיפול (ראו [בהמשך](#RemoteControl_nightscout-treatments) מתי **AAPS** מחיל אותם)

![השורה העליונה של Nightscout](../images/remote_control_and_following/remote-control-29.png)

בלשוניות האפורות במסך זה יש מידע רב מאוד על מצב מערכת **AAPS** (ומידע נוסף נחשף בלחיצה על הלשונית):

1. מגמת גלוקוז של 5 דקות
2. תצוגה מקדימה של אשף הבולוס
3. לחצו על Basal כדי לראות את הפרופיל הנוכחי שלכם ואת מידע הבזאלי
4. הזמן שחלף מאז קריאת ה-CGM האחרונה ב-AAPS
5. **משאבה**: אינסולין, אחוז הסוללה ומועד החיבור האחרון של AAPS אליה
6. מועד הרענון האחרון של AAPS - אם עברו יותר מ-5 דקות, הדבר עשוי להעיד על בעיית חיבור בין טלפון AAPS למשאבה/CGM
7. לחצו על IOB כדי לראות את החלוקה בין אינסולין בזאלי לאינסולין מבולוס
8. גיל האינסולין במכל
9. גיל הצינורית
10. מצב הסוללה של טלפון AAPS
11. גודל מסד הנתונים שלכם. אם הוא מתמלא מדי (Nightscout בהקמה עצמית בלבד - בשירותי אירוח התעלמו מכך), ייתכן שיתחילו בעיות קישוריות. ניתן למחוק נתונים כדי להקטין את המספר בתפריט Admin tools (דרך ההמבורגר).

![תמונה](../images/remote_control_and_following/remote-control-30.png)

![תמונה](../images/remote_control_and_following/remote-control-31.png)

לחצו על "refresh" בתחתית הדף כדי לסגור את החלון הקופץ.

(RemoteControl_nightscout-treatments)=
### שליחת טיפולים דרך אפליקציית Nightscout ל-AAPS

ב-**AAPS** 4, הדרך הנתמכת לשלוט ב-**AAPS** מרחוק היא **AAPSClient מצומד**, ראו [שליטה בין מכשיר ראשי ↔ מכשיר לקוח](#client-master-control): לכל לקוח יש [תפקיד](#client-master-control-roles) שמגביל מה מותר לו לעשות, וכל פקודה נחתמת על ידי מכשיר הלקוח, ואז נבדקת ומאושרת בטלפון ה-**AAPS**. כל עוד השליטה ממכשיר לקוח מופעלת, טלפון ה-**AAPS** נמצא ב[מצב מוקשח](#client-master-control-hardened-mode): טיפולים, יעדים זמניים והחלפות פרופיל שהוזנו באתר Nightscout או באפליקציית Nightscout **לא** מוחלים. אפליקציית Nightscout משמשת אז רק למעקב.

```{admonition} Only when client control is off
:class: warning
אם **מתן אפשרות לשליטה ממכשיר לקוח** כבוי ב-**ניהול ← לקוחות מורשים** (ומצב פשוט כבוי), **AAPS** מחיל רשומות של פורטל הטיפולים (careportal) מ-Nightscout רק עבור סוגי הנתונים שהפעלתם באפשרויות **קבלת … מ־Nightscout** ב[חלק הסנכרון בהגדרות NSClientV3](#Preferences-nsclient-synchronization): פחמימות, יעדים זמניים, החלפות פרופיל ושאר רשומות פורטל הטיפולים. אינסולין לעולם לא ניתן בדרך זו: "Correction bolus" שהוזן ב-Nightscout רק *נרשם*, ו-**AAPS** מחשב אותו כאינסולין פעיל בלי לתת אותו. הגדרה זו אינה מומלצת לשליטה מרחוק; במקום זאת יש להשתמש ב-**AAPSClient** מצומד.
```

קראו עוד על אפשרויות **Nightscout** [כאן](https://nightscout.github.io/)

### טיפים להפקת המרב מאפליקציית Nightscout

1). אם “נתקעתם” בדף וברצונכם לראות שוב את המסך הראשי, לחצו על “refresh” (באמצע למטה). כך תחזרו לדף הבית של **Nightscout** עם גרף הסוכר.

כדי לראות את הפרופיל הנוכחי הפועל בטלפון, לחצו על הסמלים השונים במסך מעל הגרף. ניתן לראות מידע נוסף (יחס הפחמימות הנוכחי, רגישות, אזור זמן וכדומה) בלחיצה על “basal”. “OpenAPS” מספק מידע על הפרופיל, היעד הנוכחי וכדומה. ניתן לעקוב גם אחר אחוז סוללת הטלפון ואחוז סוללת המשאבה. BWP מספק מידע על מה שהאלגוריתם צופה שיקרה בעתיד, בהתחשב ב-IOB וב-COB.

#### סמלים נוספים בתפריט: מה משמעות העיפרון (עריכה)?

ניתן (מבחינה טכנית) להשתמש בעיפרון העריכה כדי להזיז או למחוק טיפולי בולוס או תיקון מ-48 השעות האחרונות.

מידע נוסף על כך [כאן](https://nightscout.github.io/nightscout/discover/#edit-mode-edit)

אף שהדבר עשוי להיות שימושי למחיקת פחמימות שהוזנו (אך לא ניתן עבורן בולוס), בפועל הוא אינו עובד היטב כרגע עם **AAPS**, ומומלץ לבצע שינויים כאלה ישירות באפליקציית **AAPS**.

(RemoteControl_smartwatches)= (remotecontrol-smartwatches)=

## 4) שעונים חכמים

### אפשרות 1) שליטה ב-AAPS משעון Wear OS

![Wear Remote 1](../images/remote_control_and_following/Wear_Remote1.png)

לאחר [הגדרת **AAPS** בשעון שלכם](../WearOS/BuildingAapsWearOS.md), ניתן למצוא פרטים נרחבים על פני השעון החכם ותפקידיהם ב-[הפעלת Wear AAPS בשעון חכם](../WearOS/WearOsSmartwatch.md).

בסקירה קצרה, ניתן להפעיל מהשעון החכם את הפונקציות הבאות:

* הגדרת יעד זמני

* שימוש במחשבון הבולוס (ניתן להגדיר את משתני החישוב בהגדרות בטלפון)

* הזנת פחמימות ממושכות (eCarbs)

* מתן בולוס (אינסולין + פחמימות)

* watch settings

* מצב

* בדיקת מצב המשאבה

* בדיקת מצב הלולאה

* בדיקה ושינוי של פרופיל, CPP (Circadian Percentage Profile = היסט זמן + אחוז)

* הצגת TDD (מינון יומי כולל = בולוס + בזאלי ליום)

* בולוס מרחוק כאשר המטפל והילד עם T1D נמצאים במקומות שונים (הדבר אפשרי לשעון **AAPS** ולטלפון **AAPS**, בתנאי ששני המכשירים מחוברים לרשת)

#### תקשורת מהמטפלים לשעון באמצעות אפליקציות אחרות (כגון WhatsApp)

ניתן להוסיף לשעון אפליקציות נוספות כגון WhatsApp, למשל לשליחת הודעות בין מטפלים לילדים. חשוב שרק חשבון Google אחד יהיה משויך לטלפון, אחרת השעון לא יעביר נתונים אלה. יש להיות בני 13 ומעלה כדי לפתוח חשבון Samsung, ויש להגדיר אותו באותה כתובת דוא"ל שבה משתמשים בטלפון Android.

סרטון המסביר כיצד להגדיר WhatsApp להודעות בשעון Galaxy 4 (לא ניתן לקבל את מלוא הפונקציונליות של WhatsApp) מוצג [כאן](https://gorilla-fitnesswatches.com/how-to-get-whatsapp-on-galaxy-watch-4/)

התאמת ההגדרות גם באפליקציית **Galaxy wearable** בטלפון **AAPS** וגם בשעון מאפשרת להתריע על הודעות WhatsApp ברטט קל, וכן להציג את ההודעה מעל פני השעון הקיימים.

### אפשרות 2) **AAPS** בשעון לשליטה מרחוק ב-**AAPS** בטלפון

בדומה לשימוש בטלפון עוקב עם **AAPSClient** או בפקודות SMS (ראו החלקים הקודמים), ניתן להשתמש בשעון חכם כדי לשלוט מרחוק ב-**AAPS** ולקבל נתוני פרופיל מלאים. הבדל מרכזי לעומת טלפון עוקב הוא שהקישור בין השעון החכם לטלפון ה-**AAPS** הוא דרך Bluetooth, ולא צריך Nightscout או קוד אימות. הערת אגב: אם השעון החכם וטלפון ה-**AAPS** המקושרים ב-Bluetooth נמצאים גם ברשת Wi-Fi או ברשת נתונים סלולרית, השעון יתקשר עם טלפון ה-**AAPS** גם דרכה, וטווח התקשורת יהיה ארוך יותר. זה כולל מתן בולוס מרחוק כשהמטפל עם שעון ה-**AAPS** והילד עם T1D (עם טלפון ה-**AAPS**) נמצאים במקומות שונים. זה שימושי למשל כשהילד עם T1D בבית הספר.

לכן שעון חכם לשליטה מרחוק שימושי לעיתים קרובות בכל מצב שבו:

a) **AAPSClient** או פקודות **SMS** לא יכולים לעבוד; או

b) רוצים להימנע מהקלדת קוד אימות (כנדרש בפקודות SMS).

כדי לשלוט ב-**AAPS**, השעון החכם צריך **Wear OS 3 או חדשה יותר**. יש לבדוק את המפרט הטכני של השעון ולעיין ב[דף השעונים החכמים](../Getting-Started/Watches.md). אם אינכם בטוחים, חפשו או שאלו בקבוצות **AAPS** ב-Facebook/Discord.

להלן מדריכים מפורטים להגדרת **AAPS** בשעון הפופולרי Samsung Galaxy Watch 4 (40mm). גם שעון [Garmin](https://apps.garmin.com/en-US/apps/a2eebcac-d18a-4227-a143-cd333cf89b55?fbclid=IwAR0k3w3oes-OHgFdPO-cGCuTSIpqFJejHG-klBTm_rmyEJo6gdArw8Nl4Zc#0) הוא בחירה פופולרית. אם יש לכם ניסיון בהגדרת שעון חכם אחר שלדעתכם יועיל לאחרים, הוסיפו אותו לדפים אלה באמצעות [עריכת התיעוד](../SupportingAaps/HowToEditTheDocs.md), כדי לשתף את הממצאים שלכם עם קהילת **AAPS** הרחבה.

### אפשרות 3) AAPSClient בשעון לשליטה מרחוק ב-**AAPS** בטלפון

![Wear Remote 2](../images/remote_control_and_following/Wear_Remote2.png)

ניתן להוריד את תוכנת השעון, ה-apk של **AAPSClient** Wear, ישירות מ-[GitHub](https://github.com/nightscout/AndroidAPS/releases/).

להורדת התוכנה, יש ללחוץ על אפליקציית השעון שמתאימה לאפליקציית הלקוח בטלפון: **wear-aapsclient-release_**_version_ מתאימה ל-**AAPSClient**, ו-**wear-aapsclient2-release_**_version_ מתאימה ל-**AAPSClient2** (ראו [על AAPSClient, AAPSClient2 ו-AAPSClient3](#remotecontrol-aapsclient-versions)):

![תמונה](../images/remote_control_and_following/github_release_wear_aapsclient_apk.png)


לאחר מכן בחרו "save as" ושמרו את הקובץ במיקום נוח במחשב שלכם:


![תמונה](../images/remote_control_and_following/save_as_wear_aapsclient_apk.png)






ניתן להעביר את ה-apk של **AAPSClient** wear לטלפון שלכם ולהתקין אותו בשעון בהתקנה צדדית, באותו אופן כמו אפליקציית **AAPS** Wear, כמפורט ב-[העברת אפליקציית Wear לטלפון AAPS שלכם](#remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)  









