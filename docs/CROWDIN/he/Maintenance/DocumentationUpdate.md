- - -
tocdepth: 1
- - -

# Docs updates & changes

## אוקטובר 2026

- [בנייה בדפדפן עם AAPS Builder](#aaps-builder): גרסה 8 של ה-workflow לבנייה, שמתוחזק עכשיו על ידי מפתחי AAPS במאגר [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder). ההגדרה קצרה עכשיו בשלב אחד: [שלב 1](#aaps-builder-step1) ב[דף ההגדרה](#aaps-builder-setup) יוצר את המאגר הפרטי שלכם כעותק של המאגר הזה, וה-workflow לבנייה כבר נמצא בו, כך שאין יותר workflow להוסיף. מעכשיו שלבי הבנייה מתעדכנים בשבילכם: בכל בנייה המאגר שלכם מריץ את הגרסה שמפרסמים מפתחי AAPS, בלי שום שינוי מצדכם (ועדיין אין בנייה אוטומטית). הבנייה עצמה לא משתנה, והמאגר הקיים שלכם ממשיך לעבוד. כדי לקבל את העדכונים האוטומטיים האלה, יש להחליף פעם אחת את `.github/workflows/build.yml` שלכם כפי שמוסבר ב[עדכון AAPS](#aaps-builder-updates). ה-secret `KEYSTORE_SET` שלכם נשאר כמו שהוא. [שלב Google Drive](#aaps-builder-google-drive) האופציונלי עובד עכשיו בדף ההגדרה עצמו, בטלפון או במחשב: אין צורך בקובץ הכנה @psonnera
- [שעונים חכמים ו־AAPS](#watches-external-companion-apps): הסעיף **Samsung Tizen** הופך ל**אפליקציות נלוות חיצוניות**, ומפרט את האפליקציות שקוראות את השידור (broadcast) של **AAPS** (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) מגרסה 0.5 ואילך מתחברת ישירות ל-**AAPS** בלי xDrip+: נוספו שלבי הגדרה, וגם סיכום ב[הגדרות תצורה](#external-companion-apps), ב[Wear OS](../WearOS/WearOsSmartwatch.md) וב[ניטור מרחוק](../RemoteFeatures/RemoteMonitoring.md). שעוני Bluejay: דגם GTS הופסק, הדגם הנוכחי עודכן @psonnera
- [בנייה בדפדפן עם AAPS Builder](#aaps-builder): גרסה 6 של ה-workflow לבנייה. שלבי הבנייה משתמשים עכשיו בגרסאות מדויקות ובדוקות של הכלים של GitHub ושל מכונת הבנייה, והבנייה מסבירה בבירור מתי הודבק טקסט שגוי ב-secret `KEYSTORE_SET`. [דף ההגדרה](#aaps-builder-setup) הוא עכשיו חלק מהתיעוד ומתורגם, בודק את שם המשתמש שלכם ב-GitHub, ויש בו עזרה ברורה יותר עבור ה-secret, עבור "Page not found" (404) ועבור אפליקציית GitHub. אם בקובץ `.github/workflows/build.yml` שלכם כתוב גרסה 5 או מוקדמת יותר, יש להחליף אותו כפי שמוסבר ב[עדכון AAPS](#aaps-builder-updates) @psonnera
- [מתקין האינטרנט של AAPS](#web-installer): עכשיו דף בתיעוד, שמתורגם כמו כל השאר. הכתובת הישנה עדיין עובדת @psonnera
- [בנייה בדפדפן עם AAPS Builder](#aaps-builder): גרסה 3 של ה-workflow לבנייה מוסיפה את הווריאנט `aapsclient3Release` (**AAPSClient3**, AAPS 4.0 ואילך). כדי לבנות אותו, יש להחליף את `.github/workflows/build.yml` שלכם כפי שמוסבר ב[עדכון AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): הוסרה אפליקציית Dexcom G7 המתוקנת (DiaKEM), שכבר לא עובדת בהתקנות חדשות @psonnera
- [בנייה בדפדפן עם AAPS Builder](#aaps-builder): גרסה 2 של ה-workflow לבנייה. הבנייה האוטומטית השבועית הוסרה (אין תזמון, אין משתנים `AUTO_BUILD` / `AUTO_VARIANT`, אין תגיות `built/…`): כל בנייה מופעלת על ידיכם, עם הגרסה והווריאנט שתבחרו, ול-workflow יש רק הרשאת קריאה למאגר שלכם. אם בקובץ `.github/workflows/build.yml` שלכם כתוב גרסה 1, יש להחליף אותו כפי שמוסבר ב[עדכון AAPS](#aaps-builder-updates). נוספו צילומי מסך לכל שלב @psonnera
- [בנייה בדפדפן עם AAPS Builder](#aaps-builder): ה-workflow לבנייה הוא עכשיו חלק מהתיעוד הזה. אין יותר מאגר תבנית: יוצרים מאגר פרטי ריק ומוסיפים את ה-workflow מדף ההגדרה (שלב 2 חדש). ה-workflow כבר לא בודק עדכונים במאגר חיצוני. אם יצרתם את המאגר שלכם מהתבנית הקודמת, יש להחליף את `.github/workflows/build.yml` ב-workflow מדף ההגדרה, כפי שמוסבר ב[עדכון AAPS](#aaps-builder-updates) @psonnera
- דף חדש [בנייה בדפדפן עם AAPS Builder](#aaps-builder): בניית AAPS מטלפון Android בעזרת דף הגדרה שמתארח באתר זה, עם בנייה אוטומטית שבועית וללא קובץ הכנה. הוא מחליף את ההוראות ל-Android של הבנייה בדפדפן (דפי File Manager Plus הוסרו). AAPS Builder נוצר על ידי @dio99, התיעוד על ידי @psonnera

## אוגוסט 2026

- [העברה והתקנה של AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md): הדף *אימות מפתחים ב-Android* אוחד עם מדריך ההתקנה, ונוספו [מתקין האינטרנט](#android-developer-verification-web) (התקנת ה-APK ישירות מהדפדפן, ללא צורך באימות) ו-ADB אלחוטי @psonnera

## יולי 2026

- [מבוא](../Getting-Started/Introduction.md): בדיקת דיוק של החלק על APS. תוקנו הכותרת והקישור של הציטוט מ-Frontiers, והוא מוצג עכשיו כרקע ולא כמדריך לשוק הנוכחי. עודכנו ההצהרות על מערכת דו-הורמונלית ועל לולאה סגורה מלאה, הובהר שהבקר הוא לא תמיד אפליקציה בטלפון, הוסרו שמות מותגים מסחריים ומספרי משתמשים ללא מקור, ו-OS-AID תוקן ל-*Open-Source Automated Insulin Delivery* @psonnera
- [מילון מונחים](../UsefulLinks/Glossary.md): נוספו הערכים **AID**, **FCL**, **HCL** ו-**OS-AID**, עם קישורים מ-**APS** ומ-**Closed Loop** @psonnera
- דף חדש [אימות מפתחים ב-Android](#android-developer-verification): ההשפעה של דרישת האימות העתידית של Google על התקנת אפליקציות שבניתם בעצמכם, עם דרכי התקנה חינמיות (ADB, תהליך מתקדם (advanced flow), חשבון הפצה מוגבלת (limited distribution)) @psonnera

## יוני 2026

- [בנייה בדפדפן](#browser-build): המבנה שונה לתהליך של כמה דפים שמתחיל בהחלטה (Fork → keystore אפשרות 1/אפשרות 2 עם דף נפרד לכל מכשיר → Google Drive → בנייה → פתרון תקלות); הוסרו לשוניות מקוננות, והתקנת File Manager Plus הפכה לשלב בולט @psonnera
- [מבוא](../Getting-Started/Introduction.md): המונחים הוחלפו מ-*DIY* ל-*OS-AID* (Open-Source Automated Insulin Delivery), נוספו Trio ו-Stelo, וטבלת התאימות של משאבות/CGM עודכנה @tmhastings

## March 2026

- [Add CLI Build option](../SettingUpAaps/CLIBuild.md) @je-l
- Rename *Computer Build* to *Android Studio Build*. Preserve file names for URLs.

## January 2025

- השקת [3.4](#version3400) וריכוז עדכוני התיעוד (אשף, גרסאות בנייה במחשב, הגדרות תצורה)
- CGM list update. Dexcom G5, Tomato, Glimp removed.
- [ממשק סבב אתרי עירוי](#Aapsscreens-site-rotation)
- [מצב הפעלה](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## December 2025

- [Profile tuning](../GettingHelp/ProfileTuning.md) from @robrub

## October 2025

- DiaKEM: new installs don't work after servers upgrade @psonnera
- הוסרה אפליקציית Libre 2 המתוקנת (מיושנת): היא לא עובדת עם חיישנים חדשים @psonnera
- עיבוד מחדש של דף Omnipod DASH @XiTatiON

## August 2025

- Updated versions and Android Studio prerequisites
- Added [3.3.2.1](#version3321) release, removed Android 16 references (fixed)
- Added [Browser Build](#browser-build) @Angus

## May 2025

- Added [3.2.0.4 upgrade page](#update-aaps-3204) @psonnera

## January 2025

- Quick wizard [long press feature](#Preferences-quick-wizard) @emilise
- [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) page rewritten @emilise

## December 2024

- Documentation of [3.3 version](#version3300) @emilise

## November 2024

- Update of [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md) @emilise
- ארגון מחדש של התוכן על [שעונים חכמים עם Wear OS](../WearOS/BuildingAapsWearOS.md) @psonnera

## October 2024

- Update of several pages:
  - [כמה זמן זה ייקח](#preparing-how-long-will-it-take), [סקירת רכיבים](../Getting-Started/ComponentOverview.md), [השלמת המשימות](../SettingUpAaps/CompletingTheObjectives.md), [פרופיל AAPS שלכם](../SettingUpAaps/YourAapsProfile.md), [הגדרות תצורה](../SettingUpAaps/ConfigBuilder.md) ו-[העדפות](../SettingUpAaps/Preferences.md), [מסכי AAPS](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [חישוב פחמימות פעילות (COB)](../DailyLifeWithAaps/CobCalculation.md), [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Building instructions for Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- עבודה טכנית (תהליך הפריסה של התיעוד, ארגון הקבצים...) @psonnera ו-@emilise

***

Missing history from March 2022 to September 2024

With 3.2 rework, some obsolete information was removed. You can find it in the previous documentation version:

AAPS 3.1 documentation is available [here](https://androidaps.readthedocs.io/en/3.1/index.html).

***

```{dropdown} Older updates (2019 to 2022)
**פברואר 2022**

- [סימן אזהרה לאיכות ערכי הסוכר](#aaps-screens-bg-warning-sign) @tanja
- [עדכון משאבת Medtronic](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [בדיקות נחוצות לאחר עדכון ל-AAPS 3.0](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- עדכון התיעוד עבור AAPS 3.0 (חלקי) @xJoe
- [Wear OS עבור AAPS 3.0](../WearOS/WearOsSmartwatch.md) @peterleimbach

**ינואר 2022**

- [פתרון תקלות ב-Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md) - עדכון @tanja

**דצמבר 2021**

- [בניית ה-APK](../SettingUpAaps/BuildingAaps.md) - עדכון Android Studio Arctic Fox | 2020.3.1 @tanja
- הוספת מידע על [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) @MilosKozak

**נובמבר 2021**

- שיטות מומלצות לכיול חיישן Libre 2
- [ISF](../UsefulLinks/FAQ.md) ניסוח מחדש של ההשפעה
- עדכון [פתרון תקלות ב-Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- הוסרה אפליקציית [Dexcom](../CompatibleCgms/DexcomG6.md) המתוקנת, כי היא מיושנת

**אוקטובר 2021**

- [הערות גרסה](ReleaseNotes.md) AAPS 3.0 beta

**ספטמבר 2021**

- מפרט מחשב מומלץ כדי [לבנות את אפליקציית AAPS](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**יוני 2021**

- [התקנה צדדית של פני שעון](../WearOS/WearOsSmartwatch.md)

**אפריל 2021**

- רשימת [התקני תקשורת](#CompatiblePumps-additional-communication-device) למשאבות Omnipod ו-Medtronic
- תחזיות AAPS ב-[Nightscout](#Nightscout-manual-nightscout-setup)

**מרץ 2021**

- תקשורת המפתחים עברה מ-gitter ל-[discord](https://discord.gg/4fQUWHZ4Mw)

**פברואר 2021**

- סרגל ניווט חדש ו[החלפת שפה](../NavigateDoc/ChangeLanguageVersion.md)

**ינואר 2021**

- [לשונית פעולות](#screens-action-tab) - פרטים נוספים בדף 'מסכי AAPS'
- Dexcom G6 עם [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- [רמת הסוללה](#screens-sensor-level-battery) של Libre smart reader
- [משימות](#objectives-objective3) - שאלות חדשות
- [פונקציות חדשות אחרות ב-AAPS 2.8.0](#Releasenotes-version-2-8-0)

**דצמבר 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) - האפליקציה המתוקנת לא עובדת עם חיישנים מארה"ב
- [מגבלות קבועות בקוד של OpenAPS](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3: התקנה ידנית של Google Play Service

**אוקטובר 2020**

- Accu-Chek Combo - עדכון [התאמת השעה למעבר לשעון קיץ](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight - אפשרות [להעלות ערכים מוחלטים](#Accu-Chek-Insight-Pump-settings-in-aaps)
- יומנים - פרטים נוספים על [מיקום התיקייה](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros - עדכון מצב
- [פקודות SMS - סנכרון שעה](../RemoteFeatures/SMSCommands.md)

**ספטמבר 2020**

- עדכון נרחב לגרסת AAPS 2.7 החדשה
- לפרטים ראו את [הערות הגרסה](#Releasenotes-version-2-7-0)

**יוני 2020**

- Libre 2 - פרטים נוספים על אפליקציית Libre Link המתוקנת ועל שימוש במשדרי Bluetooth
- [מעבר בין אזורי זמן](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) עם Libre 2

**מאי 2020**

- [בולוס ממושך רק למשאבות Dana + Insight](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight: השבתת רטט](#Accu-Chek-Insight-Pump-vibration) (קושחה 3.x בלבד)
- [שינוי מינימלי לבקשה](#Preferences-minimal-request-change) כדי להפחית את מספר ההתראות במצב לולאה פתוחה
- אפליקציית Libre Link המתוקנת - בדיקה אם התיקון נעשה נכון
- [קווי תחזית](#aaps-screens-prediction-lines) - פרטים נוספים

**אפריל 2020**

- רישום אינסולין בדיעבד (למשל כזה שניתן במזרק)
- התמיכה ב-Android 6 תופסק בגרסת master הבאה

**מרץ 2020**

- [בניית apk באמצעות Android Studio 3.6.1](../SettingUpAaps/BuildingAaps.md)
- [DanaRS עם קושחה v3](../CompatiblePumps/DanaRS-Insulin-Pump.md) **כרגע לא ניתן להשתמש בה עם AAPS!**
- [בולוס ממושך ומעבר ללולאה פתוחה](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [עדכון apk באמצעות Android Studio 3.6.1](../Maintenance/UpdateToNewVersion.md)

**פברואר 2020**

- הסתייגויות לגבי אוטומציות
- [Autosens](#Open-APS-features-autosens) - הסבר קצר
- חלופות לפורטל טיפולים
- התכונה [בולוס ממושך](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) - הלולאה הסגורה תושבת
- [תוסף פרופיל מקומי](../SettingUpAaps/ConfigBuilder.md) חדש
- דוגמת הגדרה - עדכון Dexcom G6
- [גרסה 2.6.0](#Releasenotes-version-2-6-0) - תכונות חדשות מרכזיות
- [רכיבי complications של Wear](../WearOS/WearOsSmartwatch.md)

**ינואר 2020**

- [תיקון פחמימות ידני](#screens-bolus-carbs) לרישומי פחמימות שגויים
- [גודל תמונה](../SupportingAaps/HowToEditTheDocs.md) בעת עריכת התיעוד

**דצמבר 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - הגדרה עם צילומי מסך
- [Accu-Chek Insight ו-Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) - דרך עקיפה לשימוש
- [Glimp](#Config-Builder-bg-source) - נתמכת גרסה 4.15.57 ומעלה
- [פני שעון](../WearOS/WearOsSmartwatch.md) - עדכון נרחב, עם הרבה יותר פרטים
- [רכיבי complications בפני שעון](#Watchfaces-complications) - שימוש בפני השעון המועדפים עליכם עם נתוני AAPS

**נובמבר 2019**

- [אוטומציות - השבתה בעת השבתת הלולאה](../DailyLifeWithAaps/Automations.md)
- [עדכון החלפת משדר Dexcom G6](#xdrip-replace-transmitter)
- [בולוס ממושך - מדוע הוא לא עובד במסגרת לולאה](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [שאלות נפוצות - ספורט](#FAQ-sports)
- [המסך הראשי - קווים בגרף](#aaps-screens-main-graph)
- [Insight - השבתת ערכים מוחלטים ב-NS Client](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [משאבת Medtronic - רשומות כפולות אפשריות](../CompatiblePumps/MedtronicPump.md)
- [מדריך חדש ל-Freestyle Libre 2](../CompatibleCgms/Libre2.md)
- [החלפת פרופיל באחוזים - דוגמה](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [עדכון פקודות SMS](../RemoteFeatures/SMSCommands.md)
- [פתרון תקלות ב-Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- [פתרון תקלות - אוסף קישורים](../GettingHelp/GeneralTroubleshooting.md)
- עדכון - מדריך קצר למשתמשים מנוסים
- תיעוד - עדכון [עריכה](#edit-the-docs-code-syntax) ו[תרגום](#translations-translation-of-the-documentation).

**אוקטובר 2019**

- עדכונים ל-[AAPS גרסה 2.5](#Releasenotes-version-2-5-0) (במיוחד ב[דף העדכון](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight - אפשרויות יומן](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [חישוב COB בדף נפרד](../DailyLifeWithAaps/CobCalculation.md)
- [COB - זיהוי ערך פחמימות פעילות שגוי](#CobCalculation-detection-of-wrong-cob-values)
- [פתרון תקלות ספציפיות של Dexcom G6](#DexcomG6-troubleshooting-g6)
- [עדכון משימות גרסה 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [עדכון העדפות](../SettingUpAaps/Preferences.md)
- [מעכבי SGLT-2 - אין להשתמש בעת שימוש בלולאה](#PreparingForAaps-no-sglt-2-inhibitors)
- [פתרון תקלות בפקודות SMS](#SMSCommands-troubleshooting)
- [xDrip - עדכון החלפת משדר G6](#xdrip-replace-transmitter)

**ספטמבר 2019**

- [אוטומציה](../DailyLifeWithAaps/Automations.md)
- [מחשבון בולוס](#AapsScreens-wrong-cob-detection) - ספיגה איטית של פחמימות
- [אבטחת Nightscout](#Nightscout-security-considerations)
- [הזזת זמן בפרופיל](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (פרטים נוספים)
- [ניטור מרחוק](../RemoteFeatures/RemoteMonitoring.md)
- [מהי מערכת לולאה סגורה?](#Introduction-what-does-hybrid-closed-loop-mean)

**אוגוסט 2019**

- אזור של אפליקציית Dexcom G6 המתוקנת
- [משדר חדש ל-Dexcom G6](#xdrip-connect-g6-transmitter-for-the-first-time) ("firefly" / 8G...)
- מה דרוש לי? - new structure & additional information
- New structure
```
