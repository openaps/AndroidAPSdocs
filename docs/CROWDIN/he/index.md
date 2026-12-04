# ברוכים הבאים לתיעוד AAPS

![תמונה](./images/basic-outline-of-AAPS.png)

```{admonition} Latest Release
:class: note

30 November 2026: Version 4.0.1 is out. עיינו ב[הערות הגרסה](#latestrelease) כדי לראות מה חדש, ופעלו לפי ההוראות ב[מדריך העדכון](./Maintenance/UpdateToNewVersion.md) כדי לעדכן.

```

Android APS (**AAPS**) היא אפליקציה בקוד פתוח לאנשים החיים עם סוכרת התלויה באינסולין. זוהי מערכת לבלב מלאכותי (APS) הפועלת בטלפונים חכמים עם Android. **AAPS** משתמשת באלגוריתם OpenAPS ומטרתה לבצע את תפקידו של לבלב אמיתי: לשמור על רמות הסוכר בדם בטווח בריא באמצעות מתן אינסולין אוטומטי. כדי להשתמש ב־**AAPS** נדרשים **שלושה** מכשירים תואמים: **(1)** טלפון Android, **(2)** חיישן סוכר רציף (CGM) ו־**(3)** משאבת אינסולין בעלת אישור FDA/CE. אפשר להוסיף גם **(4)** שירותי ענן, כדי לשלוט ב־**AAPS** מרחוק, לשתף את הנתונים ולשמור אותם בשרת דיווח, וגם **(5)** שעון חכם.

תיעוד זה מסביר איך להגדיר את **AAPS** ואיך להשתמש בה. אפשר לנווט בתיעוד של **AAPS** דרך התפריט בצד (ובעזרת פונקציית החיפוש הנוחה **Search docs**), או דרך [תוכן העניינים](#index-aaps-documentation-index) בתחתית הדף.

## סקירה של תיעוד AAPS ("התיעוד")

בפרק **1) תחילת העבודה**, הדף [מבוא ל-APS ול-AAPS](Getting-Started/Introduction.md) מסביר את הרעיון הכללי: מה מערכת לבלב מלאכותי (APS) נועדה לעשות. הוא מציג את הרקע לשימוש בלולאה באופן כללי, מסביר מדוע פותחה **AAPS**, משווה את **AAPS** למערכות אחרות ועוסק בבטיחות. הוא מציע כיצד לדבר עם הצוות המטפל על **AAPS**, מסביר מדוע צריך לבנות את אפליקציית **AAPS** בעצמכם ולא פשוט להוריד אותה, ומציג סקירה של החיבורים הטיפוסיים במערכת **AAPS**. הוא עוסק גם בנגישות ובמי שעשויים להפיק תועלת מ־**AAPS**.

הפרק [מתכוננים להתחיל עם AAPS](./Getting-Started/PreparingForAaps.md) מפרט יותר על שיקולי הבטיחות ועל הטלפונים, חיישני הסוכר הרציפים (CGM) ומשאבות האינסולין התואמים ל־**AAPS**. הוא סוקר את התהליך שתעברו ומציג לוח זמנים משוער להשגת מלוא היכולות של **AAPS**. פרק זה מכין אתכם מבחינה טכנית להרכבת מערכת **AAPS** במהירות וביעילות האפשריות. תת־הפרק [מערכות CGM תואמות](./Getting-Started/CompatiblesCgms.md) מסביר איך לשפר את הגדרת ה־CGM ואילו אפשרויות החלקה הן הטובות ביותר.

כעת, לאחר שהבנתם היטב את התהליך, ניתן להתחיל בהרכבת לולאת **AAPS**.

פרק **2) בניית האפליקציה** מסביר למה צריך לבנות את אפליקציית **AAPS** בעצמכם ולא פשוט להוריד אותה. הוא מוביל אתכם צעד אחר צעד ב[בניית האפליקציה](./SettingUpAaps/BuildingAaps.md) (בדפדפן, ב־Android Studio או משורת הפקודה), ואחר כך בהעברה ובהתקנה שלה בטלפון. הפרק מתחיל בשלב שאינו חובה: יצירת [חשבון Google ייעודי](./UsefulLinks/DedicatedGoogleAccountForAaps.md) לשמירת הבניות והגיבויים. הוא מסביר גם את [אימות המפתחים ב־Android](#android-developer-verification), שינוי ש־Google מכניסה החל מספטמבר 2026, והוא משפיע על אופן ההתקנה של אפליקציות שבניתם בעצמכם.

פרק **3) הגדרת שרת הדיווח** עוסק בבחירה וב[הגדרה של שרת הדיווח](./SettingUpAaps/SettingUpTheReportingServer.md) (Nightscout או Tidepool), כדי שתוכלו לעבור על הנתונים שלכם ולשתף אותם.

פרק **4) [הגדרת AAPS](./SettingUpAaps/SetupWizard.md)** עוסק בהגדרת אפליקציית **AAPS** בעזרת אשף ההתקנה, בחיבור שלה לאפליקציית ה־CGM ולמשאבת אינסולין אמיתית או וירטואלית, וגם בחיבור **AAPS** לשרת הדיווח. אחר כך תכירו את כל מה ש־**AAPS** יכולה לעשות, בתהליך בטוח, צעד אחר צעד ובקצב זהיר. כך ניתן לוודא שאתם (או הילד שלכם) מכירים היטב את כל הרמות ואת הגדרות התפריטים ומרגישים בנוח איתם, לפני המעבר לשלב הבא, שנקרא בדרך כלל "המשימה" הבאה. ממשיכים כך עד שצוברים מספיק ניסיון כדי להתחיל להשתמש באפשרויות המתקדמות יותר באפליקציה. משימות אלה תוכננו במיוחד כדי לפתוח בהדרגה אפשרויות נוספות של **AAPS** ולאפשר מעבר מלולאה פתוחה ללולאה סגורה.

פרק **5) [חיי היומיום עם AAPS](./DailyLifeWithAaps/AapsScreens.md)** מציג את התכונות המרכזיות של **AAPS**, כדי לעזור לכם להשתמש ב־**AAPS** ולהתאים אותה לצרכים שלכם. זה כולל הבנה של המסכים, פחמימות פעילות (COB), רגישות, DynamicISF, החלפת פרופיל, יעדים זמניים, פחמימות ממושכות (eCarbs), אוטומציות ו[סקירת הנתונים שלכם](./Maintenance/Reviewing.md) בדפדפן ההיסטוריה ובסטטיסטיקה. הפרק עוסק גם בנושאים נפוצים, כמו איך להתמודד עם סוגים שונים של ארוחות, איך לטפל בהחלפת צינורית ובהחלפת חיישן, עדכוני טלפון, מעבר לשעון קיץ, [נסיעות עם AAPS](DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) וספורט. שאלות ותשובות נפוצות מופיעות בפרק פתרון התקלות.

פרק **6) [תכונות AAPS מרחוק](./RemoteFeatures/RemoteControl.md)** מציג את אחת החוזקות האמיתיות של **AAPS**. יש מגוון רחב של אפשרויות לשליחת פקודות מרחוק אל **AAPS**, או פשוט למעקב אחר הנתונים שלה. אפשרויות אלה מועילות הן למטפלים שרוצים להשתמש ב־**AAPS** עבור קטינים, והן למבוגרים עם סוכרת שרוצים לעקוב אחר הסוכר ומדדים נוספים באופן נוח יותר מאשר בטלפון בלבד, למשל בשעון או ברכב _וכדומה_, או שמעוניינים שגם אנשים קרובים יעקבו אחר הנתונים. פרק זה כולל גם הנחיות לשימוש ב־Android Auto כדי להציג את רמות הסוכר ברכב.

פרק **7) [שעונים חכמים עם Wear OS](./WearOS/BuildingAapsWearOS.md)** נותן מידע והוראות לשימוש בשעון חכם עם Android **Wear OS**, עם פני השעון הייעודיים של **AAPS** או עם פני שעון מותאמים אישית, כשלט רחוק לטלפון או רק כתצוגה.


פרק **8) [תחזוקת AAPS](./Maintenance/ExportImportSettings.md)** מסביר איך לייצא ולגבות את ההגדרות (חשוב מאוד למקרה שהטלפון אובד או נשבר), מציג את הערות הגרסה האחרונה, מפרט איך לעדכן את **AAPS** ומסביר מה קורה כשגרסה מגיעה לסוף התמיכה. ניתן לצפות לגרסה חדשה אחת ול־2-3 עדכונים נדרשים בשנה. יש לבצע עדכונים אלה, כמו בכל תוכנה, כדי לקבל תיקונים לתקלות קלות ושיפורים ב־**AAPS**. קיים סעיף ייעודי לפתרון תקלות בעדכון, ובו השאלות הנפוצות.

פרק **9) [עזרה ופתרון תקלות](GettingHelp/WhereCanIGetHelp.md)** מכוון אתכם למקומות הטובים ביותר לקבלת עזרה כללית עם **AAPS**. זה המקום היחיד שאליו פונים כשמשהו לא עובד: הדף [פתרון תקלות](GettingHelp/GeneralTroubleshooting.md) מרכז לפי נושאים את הפתרונות לבעיות הנפוצות ביותר, והדף [שאלות נפוצות](UsefulLinks/FAQ.md) עונה על שאלות שחוזרות הרבה. הדבר חשוב כדי שתוכלו ליצור קשר עם אחרים במהירות האפשרית, לברר שאלות ולפתור קשיים נפוצים. אנשים רבים כבר משתמשים ב־**AAPS** בהצלחה, אבל בשלב כלשהו לכל אחד יש שאלה שלא הצליח לפתור בעצמו. בזכות מספר המשתמשים הגדול, בדרך כלל מתקבלות תשובות במהירות, לרוב בתוך שעות ספורות בלבד. אל תהססו לבקש עזרה, אין דבר כזה שאלה טיפשית! אנו מעודדים משתמשים בכל רמות הניסיון לשאול את כל השאלות שהם מרגישים שנחוצות להם כדי להתחיל להשתמש במערכת בבטחה. פרק זה כולל פתרון תקלות כללי עבור **AAPS** ועבור **AAPSClient**, אפליקציה נלווית למעקב. הוא גם מסביר כיצד לשלוח את נתוני **AAPS**, כלומר קובצי היומן, למפתחים לצורך בדיקה אם לדעתכם יש בעיה טכנית ב־**AAPS** שדורשת בירור.

פרק **10)** עוסק ב**[אפשרויות AAPS מתקדמות](./AdvancedOptions/FullClosedLoop.md)**, למשל איך לעבור משימוש ב־**AAPS** כלולאה סגורה היברידית (עם בולוס לארוחות _וכו'_) ללולאה סגורה מלאה (בלי בולוס), איך [לכוונן את הפרופיל](./GettingHelp/ProfileTuning.md) ולהשתמש ב־Autotune, ומפרט את מצב הפיתוח ואת מצב ההנדסה. רוב המשתמשים מסתדרים היטב עם הגרסה הראשית, "Master", של **AAPS** בלי להשתמש באפשרויות אלה. פרק זה מיועד למשתמשים שכבר השיגו איזון טוב ורוצים לשפר עוד את המערכת שלהם.

בפרק **11) [איך לתמוך ב־AAPS](SupportingAaps/HowCanIHelp.md)** אנחנו נותנים מידע שיעזור לכם לתמוך בפרויקט הזה. ניתן לתרום כסף, ציוד או ידע מקצועי. ניתן להציע שינויים בתיעוד או לערוך אותו בעצמכם, לסייע ב[תרגום התיעוד](SupportingAaps/Translations.md) ולשתף את הנתונים שלכם באמצעות פרויקט Open Humans.

פרק **12) מקורות מידע** כולל תיעוד נוסף או מאורכב, ובו תת־פרק עבור [צוותים רפואיים](UsefulLinks/ClinicianGuideToAaps.md) שמתעניינים בטכנולוגיית לבלב מלאכותי בקוד פתוח כמו **AAPS**, או עבור מטופלים שרוצים לשתף מידע כזה עם הצוות הרפואי שלהם. גם המבוא עוסק בנושא הזה. פרק זה כולל גם מקורות מידע והפניות נוספות בנושאי סוכרת ושימוש בלולאה. הוא כולל את [מילון המונחים](./UsefulLinks/Glossary.md), רשימה של ראשי התיבות (או השמות המקוצרים) שמופיעים לאורך **AAPS**. כאן ניתן לברר, למשל, מה משמעות המונחים ISF או TT.


 ### מעוניינים להתחיל להשתמש ב־**AAPS**? קראו עוד על **AAPS** ב[מבוא ל-APS ול-AAPS](Getting-Started/Introduction.md).

```{admonition} SAFETY NOTICE
:class: danger
הבטיחות של **AAPS** מסתמכת על מנגנוני הבטיחות של החומרה שלכם: הטלפון, המשאבה והחיישן. השתמשו רק במשאבת אינסולין ובחיישן סוכר רציף תקינים לחלוטין ובעלי אישור FDA/CE. אל תשתמשו במשאבות אינסולין או במקלטי חיישנים פגומים, ששונו או שנבנו באופן עצמאי. השתמשו רק בציוד מתכלה מקורי, כגון התקני החדרה, צינוריות ומכלי אינסולין, שאושר על ידי היצרן לשימוש עם המשאבה והחיישן שלכם. שימוש בציוד שלא נבדק או ששונה עלול לגרום לאי־דיוק ולשגיאות במינון האינסולין, וליצור סיכון משמעותי למשתמש. 

אל תשתמשו ב־**AAPS** אם אתם נוטלים מעכבי SGLT-2, כלומר גליפלוזינים, מכיוון שהם מורידים את רמות הסוכר בדם. קיים סיכון מוגבר לחמצת קטוטית סוכרתית (DKA) עקב מתן אינסולין מופחת, ולהיפוגליקמיה עקב ירידה ברמות הסוכר בדם. 
```

```{admonition} Disclaimer
:class: note

- כל המידע והקוד המתוארים כאן נועדו למטרות מידע ולימוד בלבד. השימוש ב־[Nightscout](https://nightscout.github.io/) וב־**AAPS** הוא באחריותכם, ואין להשתמש במידע או בקוד לצורך קבלת החלטות רפואיות. Nightscout כרגע אינו מנסה לעמוד בדרישות הפרטיות של HIPAA. 
- השימוש בקוד מ־github.com הוא ללא אחריות או תמיכה רשמית מכל סוג. פרטים נוספים בקובץ LICENSE של מאגר זה.
- כל שמות המוצרים והחברות, סימני המסחר, סימני השירות, סימני המסחר הרשומים וסימני השירות הרשומים הם רכושם של בעליהם. השימוש בהם הוא למטרות מידע בלבד, ואינו מרמז על קשר כלשהו איתם או על המלצה מצדם.

ל־**AAPS** אין קשר לחברות הבאות, והן אינן ממליצות עליה: [SOOIL](http://www.sooil.com/eng/), [Dexcom](https://www.dexcom.com/), [Accu-Chek, Roche Diabetes Care](https://www.accu-chek.com/), [Insulet](https://www.insulet.com/), [Medtronic](https://www.medtronic.com/), [Diaconn](https://www.diaconn.com/en/index.html), [EOFlow](http://www.eoflow.com/), [MicroTech Medical (Equil)](https://www.microtechmd.com/), [Medtrum](https://www.medtrum.com/), [Senseonics (Eversense)](https://www.senseonics.com/), [i-SENS (CareSens)](https://i-sens.com/), [POCTech](https://poctechcorp.com/en/), [Ottai](https://ottai.com/) או [Syai](https://www.syai.com/).

```

(index-aaps-documentation-index)=

## תוכן העניינים של תיעוד AAPS

### Using this documentation

```{toctree}
:titlesonly:

./NavigateDoc/ChangeLanguageVersion.md
./NavigateDoc/SearchDoc.md
./Maintenance/DocumentationUpdate.md
```

### 1) Getting started

```{toctree}
./Getting-Started/Introduction.md
./Getting-Started/PreparingForAaps.md
./Getting-Started/ComponentOverview.md
- <./Getting-Started/CompatiblePumps.md>
- <./Getting-Started/CompatiblesCgms.md>
- <./Getting-Started/Phones.md>
- <./Getting-Started/Watches.md>
```

### 2) Build the app

```{toctree}
./UsefulLinks/DedicatedGoogleAccountForAaps.md
./SettingUpAaps/BuildingAaps.md
- <./SettingUpAaps/BrowserBuild.md>
- <./SettingUpAaps/ComputerBuild.md>
- <./SettingUpAaps/CLIBuild.md>
./SettingUpAaps/TransferringAndInstallingAaps.md
```

### 3) Setting up the reporting server

```{toctree}
./SettingUpAaps/SettingUpTheReportingServer.md
- <./SettingUpAaps/Nightscout.md>
- <./SettingUpAaps/Tidepool.md>
```

### 4) Configure AAPS

```{toctree}
./SettingUpAaps/SetupWizard.md
./SettingUpAaps/YourAapsProfile.md
./SettingUpAaps/ChangeAapsConfiguration.md
- <./SettingUpAaps/ConfigBuilder.md>
- <./SettingUpAaps/Preferences.md>
./SettingUpAaps/CompletingTheObjectives.md
```

### 5) Daily Life with AAPS

```{toctree}
./DailyLifeWithAaps/AapsScreens.md
./DailyLifeWithAaps/KeyAapsFeatures.md
./DailyLifeWithAaps/CobCalculation.md
./DailyLifeWithAaps/SensitivityDetectionAndCob.md
./DailyLifeWithAaps/DynamicISF.md
./DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md
./DailyLifeWithAaps/TempTargets.md
./DailyLifeWithAaps/ExtendedCarbs.md
./DailyLifeWithAaps/QuickWizards.md
./DailyLifeWithAaps/Scenes.md
./DailyLifeWithAaps/Automations.md
./DailyLifeWithAaps/QuickLaunch.md
./DailyLifeWithAaps/Widgets.md
./DailyLifeWithAaps/Food.md
./DailyLifeWithAaps/GlobalSearch.md
./Maintenance/Reviewing.md
./DailyLifeWithAaps/AapsForChildren.md
./DailyLifeWithAaps/PumpsAndCannulas.md
./DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md
```

### 6) Remote AAPS features

```{toctree}
./RemoteFeatures/RemoteMonitoring.md
./RemoteFeatures/FollowingOnly.md
./RemoteFeatures/AndroidAuto.md
./RemoteFeatures/RemoteControl.md
./RemoteFeatures/AapsClient.md
./RemoteFeatures/ClientMasterControl.md
./RemoteFeatures/SMSCommands.md
```

### 7) Wear OS Smartwatches

```{toctree}
./WearOS/BuildingAapsWearOS.md
./WearOS/WearOsSmartwatch.md
./RemoteFeatures/RemoteControlWearOS.md
./ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md
./ExchangeSiteCustomWatchfaces/index.md
```

### 8) Maintenance of AAPS

```{toctree}
./Maintenance/ExportImportSettings.md
./Maintenance/ReleaseNotes.md
./Maintenance/V4Changes.md
./Maintenance/UpdateToNewVersion.md
- <./Maintenance/UpdateBrowserBuild.md>
- <./Maintenance/UpdateComputerBuild.md>
./Maintenance/EndOfLife.md
```

### 9) Help & Troubleshooting

```{toctree}
./GettingHelp/WhereCanIGetHelp.md
./GettingHelp/GeneralTroubleshooting.md
- <./GettingHelp/BluetoothTroubleshooting.md>
- <./GettingHelp/TroubleshootingNsClient.md>
- <./GettingHelp/TroubleshootingAndroidStudio.md>
- <./GettingHelp/BrowserBuildTroubleshooting.md>
- <./GettingHelp/ReinstallAaps.md>
- <./GettingHelp/AccessingLogFiles.md>
./UsefulLinks/FAQ.md
```

### 10) Advanced AAPS options

```{toctree}
./AdvancedOptions/FullClosedLoop.md
./GettingHelp/ProfileTuning.md
./AdvancedOptions/Autotune.md
./AdvancedOptions/InsulinConcentration.md
./AdvancedOptions/DevBranch.md
./AdvancedOptions/BrowserBuildCherryPick.md
```

### 11) How to support AAPS

```{toctree}
./SupportingAaps/HowCanIHelp.md
./SupportingAaps/HowToEditTheDocs.md
./SupportingAaps/Translations.md
./SupportingAaps/StateOfTranslations.md
./SupportingAaps/OpenHumans.md
```

### 12) Resources

```{toctree}
./UsefulLinks/Glossary.md
./UsefulLinks/BackgroundReading.md
./UsefulLinks/ClinicianGuideToAaps.md
```
