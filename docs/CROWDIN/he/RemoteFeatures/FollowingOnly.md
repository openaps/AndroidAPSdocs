(following-aaps-no-interaction-with-the-aaps-system)=
# Following only (no remote control)

בנוסף למגוון האפשרויות הזמינות לשליטה מרחוק _ולמעקב_ אחר **AAPS**, המתוארות ב-[שליטה מרחוק](../RemoteFeatures/RemoteControl.md), הקהילה פיתחה מספר אפליקציות ומכשירים נוספים למעקב פשוט אחר הנתונים (רמות גלוקוז ומידע נוסף), ללא התערבות ב-**AAPS**.

סקירה טובה של האפשרויות הרבות הזמינות למעקב אחר **AAPS** נמצאת בדף [Nightscout follower](https://nightscout.github.io/nightscout/downloaders/#).

```{contents} Table of contents
:depth: 1
:local: true
```

השיטות הנפוצות ביותר בשילוב עם **AAPS** מוסברות בפירוט להלן.

## אפליקציות לטלפון חכם

```{contents} These are some of the main “follower” apps used by **AAPS** users. All of these apps are “free”: 
:depth: 1
:local: true
```

### Dexcom Follow ([Android](https://play.google.com/store/apps/details?id=com.dexcom.follow.region2.mgdl) ו-[iOS](https://apps.apple.com/fr/app/dexcom-follow-mg-dl-dxcm2/id1032203080))

![תמונה](../images/remote_control_and_following/following_dexcom_follow.png)

* Dexcom Follow תואם למגוון רחב של טלפונים (Android ו-iPhone). ניתן להשתמש ב-Dexcom Follow גם אם אינכם משתמשים באפליקציית Dexcom הרשמית לקבלת נתוני החיישן.

* מטפלים רבים מכירים את Dexcom Follow ומעדיפים את הממשק הברור שלו על פני ממשק מורכב יותר.

* Dexcom Follow מתאים מאוד למורים, לסבים ולסבתות ולאנשים שיודעים מעט מאוד על סוכרת ורמות סוכר. ניתן להתאים אישית את ההתראות (רמת הסוכר, הצליל שיושמע וכו'). ניתן להשבית לחלוטין את ההתראות במידת הצורך. הדבר שימושי מאוד אם החיישן עדיין מתייצב ומפיק קריאות נמוכות שגויות רבות.

#### הגדרת Dexcom Follow: מדריך

אם אתם משתמשים באפליקציית Dexcom הלא רשמית BYODA לקבלת נתוני החיישן, ייתכן שתוכלו לשלוח הזמנות לעוקבים מתוך אפליקציית BYODA.

לא ניתן עוד לשלוח הודעות הזמנה בדוא"ל לעוקבי Dexcom מאפליקציות של צד שלישי. ב-xDrip בקשת ההזמנה תסתיים רק בהודעה “invite not sent”.

יש להתקין את אפליקציית Dexcom הרשמית, לשלוח את ההזמנה ולאחר מכן להסיר את האפליקציה הרשמית.

השלבים לביצוע הם:

1) התקינו את אפליקציית “Dexcom” הרשמית ב-_כל_ טלפון חכם (Android/iPhone). זה יכול להיות הטלפון של העוקב, אם הדבר נוח יותר. 2) היכנסו עם שם המשתמש והסיסמה שלכם ב-Dexcom. אלה אותם פרטי הכניסה שהייתם משתמשים בהם עבור Dexcom Clarity, אם אתם כבר לקוחות Dexcom/Clarity. אם אין לכם חשבון Dexcom, ניתן ליצור חשבון חדש בשלב זה.   
3) עברו בהחלקה בין תפריטי המבוא. 4) הזינו “no code” עבור קוד החיישן. 5) תחת Transmitter SN בחרו “enter manually” והזינו קוד משדר תקין כלשהו (השתמשו בקוד של משדר ישן שפג תוקפו, אם אתם מכירים כזה, כדי שלא יפריע לפעולת המשדר הנוכחי שלכם. הקודים בנויים בתבנית מסוימת של ספרות ואותיות: “NLNNNL”, ומשתמשים רק בצירופים מסוימים, ולכן הכי קל להשתמש בקוד שאתם כבר יודעים שהוא תקין). 6) כאשר האפליקציה מנסה למצוא את המשדר והחיישן, ניתן להזמין עוקבים: בחרו את שלוש הנקודות הקטנות בחלק העליון של האפליקציה והוסיפו עוקב חדש. ניתן להשתמש בכך גם אם אחד העוקבים החליף טלפון וצריך הזמנה חדשה. כאן ניתן למחוק את העוקב מרשימת העוקבים ולשלוח הזמנה חדשה בדוא"ל לשימוש בטלפון החדש. 7) בטלפון של העוקב, התקינו Dexcom Follow באמצעות הורדה מ-App Store (ב-iPhone) או מ-Play (ב-Android). הגדירו את אפליקציית Dexcom Follow. תתבקשו לפתוח את הדוא"ל שלכם כדי למצוא את ההזמנה להיות עוקבים.    
8) כעת ניתן למחוק את אפליקציית Dexcom G6 הרשמית.

עבור Dexcom Follow, נתוני החיישן מיוצאים אז מטלפון ה-**AAPS** ישירות מ-BYODA או מ-xDrip, בהתאם לאפליקציה שבה אתם משתמשים.


### [Nightguard](https://apps.apple.com/fr/app/nightguard/id1116430352) (iOS)

![תמונה](../images/remote_control_and_following/following_nightguard.png)

יתרונות (כפי שדווחו על ידי משתמשים):

* זמין ב-[App Store](https://apps.apple.com/us/app/nightguard/id1116430352), עם ממשק פשוט וידידותי למשתמש.

* החליקו את הלחצן או נערו את הטלפון כדי לדחות התראות לפרקי זמן שונים, מ-5 דקות עד 24 שעות

* התאימו אישית התראות (סוכר גבוה, סוכר נמוך וקריאות חסרות כשאין נתונים במשך 15-45 דקות).

* עלייה או ירידה מהירה לאורך 2-5 קריאות רצופות (לבחירתכם). ניתן גם לבחור את הדלתא בין שתי קריאות בודדות

* דחייה חכמה, כך שלא מתקבלת התראה אם הרמות מתקדמות בכיוון הנכון

* קיימת לשונית Care שנראה כי מאפשרת להגדיר יעד זמני חדש למשך זמן מסוים, למחוק את היעד הזמני או להזין פחמימות. **AAPS** does not take these changes from Nightscout, so they do not change what **AAPS** does.

חסרונות (כפי שדווחו על ידי משתמשים)

* זמין ל-iOS בלבד

* היעד הזמני (TT) מוצג כ-5 mmol ללא קשר לערך ה-TT שהוגדר

* לעולם אינו מציג את הקצב הבזאלי הזמני, אף שהוא מציג TB

### [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) (Android)

![תמונה](../images/remote_control_and_following/following_nightwatch.png)


* Nightwatch מציג את עצמו כלקוח Nightscout ומנטר את רמות הגלוקוז של המשתמש מ-Nightscout בטלפון או בטאבלט Android.

* ניתן להוריד את האפליקציה מ-[Google play](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch), והיא מציגה נתוני סוכר בזמן אמת.

* ניתן לקבל התראות קוליות חזקות לסוכר נמוך ולסוכר גבוה, עם הגדרות מותאמות אישית.

* ניתן לצפות בנתוני הסוכר ב-mmol/L או ב-mg/dL.

* נדרש Android 5.0 ומעלה.

* הממשק כהה, עם ערכים ולחצנים גדולים, ומתאים לשימוש בלילה.

### xDrip (Android)

ניתן להשתמש ב-xDrip כאפליקציית מעקב.

#### עם Nightscout

הגדירו את xDrip כ-Nightscout Follower. תקבלו נתוני סוכר וטיפולים, אך לא בזאלי.

![תמונה](../images/remote_control_and_following/xDrip+_Nightscout_Follower.png)

#### ללא Nightscout - xDrip כמקור ערכי הסוכר

אם מקור הנתונים של **AAPS** הוא xDrip (או אם xDrip יכול לקבל ערכי סוכר גם מאפליקציה אחרת כמו BYODA, Juggluco, ...), ניתן להשתמש בו בטלפון הראשי כדי לשתף נתונים עם עוקבי xDrip, ולהציג ערכי סוכר, טיפולים וקצבים בזאליים.

![תמונה](../images/remote_control_and_following/xDrip+_Master_Sync.png)

#### ללא Nightscout - xDrip כאפליקציה נלווית לערכי הסוכר

אם מקור הנתונים של **AAPS** אינו xDrip, אבל ניתן להציג ב-xDrip ערכי סוכר ממקור הנתונים Companion App, ניתן להשתמש בו בטלפון הראשי כדי לשתף נתונים עם עוקבי xDrip, ולהציג ערכי סוכר, טיפולים וקצבים בזאליים.

![תמונה](../images/remote_control_and_following/xDrip+_Companion_Sync.png)

### xDrip4iOS (iOS)

![תמונה](../images/remote_control_and_following/xdrip4ios.jpg)

xDripSwift נוצר מהתאמת אפליקציית xDrip המקורית ל-iOS והתפתח ל-"xDrip for iOS", הנכתב **xDrip4iOS**.

```{admonition} Further detail about how to attempt to obtain the original **xDrip4iOS** app
:class: dropdown
[קבוצת xDrip4iOS ב-Facebook](https://www.facebook.com/groups/853994615056838/announcements) היא קהילת התמיכה הראשית עבור xDrip4iOS ו-Shuggah. **xDrip4iOS** יכול להתחבר למערכות CGM ומשדרים רבים ושונים, להציג ערכי סוכר בדם, גרפים וסטטיסטיקה, וכן לספק התראות. הוא יכול גם להעלות נתונים ל-Nightscout או לפעול כ-[אפליקציית מעקב עבור Nightscout](https://xdrip4ios.readthedocs.io/en/latest/connect/follower/). 

"כיצד ניתן להשיג **xDrip4iOS** ל-iPhone שלי?"
יש שתי אפשרויות:

1. אם יש לכם Mac וחשבון Apple Developer (בעלות 99 EUR/USD לשנה), ניתן לבנות xDrip4iOS משלכם באמצעות [ביצוע ההוראות](https://xdrip4ios.readthedocs.io/en/latest/install/build/).

אם תרצו, לאחר מכן תוכלו להיות "releaser" ו-[לשתף Personal Testflight xDrip4iOS](https://xdrip4ios.readthedocs.io/en/latest/install/personal_testflight/) עם עד 100 אנשים אחרים כדי לעזור להם.

2. הצטרפו ל-[קבוצת xDrip4iOS ב-Facebook](https://www.facebook.com/groups/853994615056838/announcements) וקראו את הפוסטים הנעוצים על השיטות העדכניות להשגת האפליקציה. **אין לבקש הזמנה לאפליקציה** (קראו את כללי הקבוצה).
```



![תמונה](../images/remote_control_and_following/following_xdrip4ios.png)

"מהו **Shuggah**?" קבוצת מפתחים אוקראינים העתיקה את קוד הפרויקט של xDrip4iOS (המשותף לציבור ב-GitHub) ופרסמה אותו ב-App Store תחת חשבון עסקי. גרסת Shuggah אינה מנוהלת בשום אופן על ידי מפתחי xDrip4iOS.

[קבוצת xDrip4iOS ב-Facebook](https://www.facebook.com/groups/853994615056838/announcements) תומכת ב-xDrip4iOS ובאפליקציות Apple Watch התואמות.

### [Sugarmate](https://apps.apple.com/fr/app/sugarmate/id1111093108) (iOS)

![תמונה](../images/remote_control_and_following/following_sugarmate.png)

![תמונה](../images/remote_control_and_following/following_sugarmate_graph.png)


[Sugarmate](https://sugarmate.io/) זמין להורדה ל-iPhone מ-App Store. Sugarmate תואם ל:
* Apple iPhone (דורש גרסת תוכנה 13.0 ומעלה)
* Apple iPad (דורש גרסת תוכנה 13.0 ומעלה)
* Google Android (שמרו את אפליקציית הרשת במסך הבית שלכם)

משתמשי Sugarmate דיווחו שניתן להשתמש בו עם Apple CarPlay בארה"ב כדי להציג קריאות גלוקוז בזמן נהיגה. טרם הוברר אם הדבר אפשרי במדינות מחוץ לארה"ב. אם יש לכם מידע נוסף על כך, הוסיפו כאן פרטים לתיעוד באמצעות [בקשת משיכה (pull request)](../SupportingAaps/HowToEditTheDocs.md), פעולה מהירה וקלה לביצוע.


### [Spike](https://spike-app.com/) (iOS)

![תמונה](../images/remote_control_and_following/following_spike.png)

ניתן להשתמש ב-Spike כמקלט ראשי או כאפליקציית מעקב, המספקת נתוני סוכר, התראות, IOB ועוד.

האתר והאפליקציה אינם מפותחים עוד. ניתן למצוא תמיכה ב-[Facebook](https://www.facebook.com/groups/1973791946274873) וב-[Gitter](https://gitter.im/SpikeiOS/Lobby).

## שעונים חכמים ל-**ניטור AAPS** (נתוני פרופיל מלאים או גלוקוז בלבד), כאשר **AAPS** פועל בטלפון.

ראו [כאן](../Getting-Started/Watches.md).


## מכשירים למעקב אחר AAPS

```{contents} Devices include:
:depth: 1
:local: true
```

### M5Stack

![תמונה](../images/remote_control_and_following/following_m5stack.png)

M5Stack הוא קופסה קטנה שניתן לתכנת ליישומים רבים. הפרויקט של Martin, [M5Stack NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon/wiki), מציג ערכי גלוקוז מהחיישן ומגמות, IOB ו-COB. הוא נמצא בקופסת פלסטיק המצוידת בצג צבעוני, חריץ לכרטיס micro SD, 3 לחצנים, רמקול וסוללה פנימית. זהו צג סוכר מצוין, וקל יחסית להגדיר אותו אם יש לכם חשבון Nightscout. משתמשים מפעילים אותו בדרך כלל ב-Wi-Fi הביתי, אך חלקם מדווחים על שימוש בו כצג ברכיבה על אופנוע, באמצעות נקודת גישה של Wi-Fi בטלפון.

### SugarPixel

SugarPixel הוא מכשיר לתצוגת גלוקוז משנית ולמערכת התראות לניטור גלוקוז רציף, המתחבר לאפליקציית Dexcom או Nightscout בטלפון החכם של המשתמש. המכשיר מציג קריאות סוכר בדם בזמן אמת. לצג החומרה הזה ל-CGM יש התראות קוליות עם צלילים אקראיים (והן חזקות מאוד), התראות רטט לכבדי שמיעה, אפשרויות תצוגה הניתנות להתאמה אישית ומעקב מובנה של כמה משתמשים.

![תמונה](../images/remote_control_and_following/following_sugarpixel.png)

![תמונה](../images/remote_control_and_following/following_sugarpixel_led_display.png)

* ל-SugarPixel יש כמה אפשרויות תצוגה ב-mg/dL וב-mmol/L, לפי צורכי המשתמש, עם ערכי סוכר בצבעים שונים לפי הטווח.
* התצוגה הרגילה מציגה סוכר בדם, חץ מגמה ודלתא. דלתא היא השינוי + או - מהקריאה האחרונה.
* ניתן להתאים את SugarPixel לשימוש בבהירות נמוכה עם תצוגת BG and Time, כדי לראות את ערך הסוכר ואת השעה הנוכחית על השידה שליד המיטה.
* תצוגת הצבע של SugarPixel משתמשת בכל הצג כדי להציג צבע אחד שמייצג את ערך הסוכר. כך המשתמש יכול לראות את קריאות הסוכר מרחוק דרך החלון, בזמן משחק בחצר, במרפסת או בבריכה.
* תצוגת Big BG שימושית למשתמשים שמציבים את המכשיר ליד המיטה ומרכיבים משקפיים או עדשות מגע.

### Nightscout Clock על Ulanzi TC001

**Nightscout Clock** היא תוכנה בקוד פתוח הפועלת במכשיר **Ulanzi TC001**. היא מתחברת לשרתי Dexcom או ל-Nightscout ומציגה קריאות סוכר בדם בזמן אמת.

![מעקב באמצעות Nightscout Clock](../images/remote_control_and_following/FollowingNightscoutClock.png)

* השעון תומך ביחידות mmol/L ו-mg/dL וכולל התראות קוליות.
* יש כמה תצוגות זמינות. לסקירה שלהן, ראו [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file#more-information-for-people-who-needs-it).
* התקנת המכשיר והגדרתו כרוכות בכמה שלבים פשוטים בלבד. לאחר ההגדרה, הוא זקוק רק לחשמל ול-Wi-Fi כדי לפעול.
* מחיר הרכישה של Ulanzi TC001 נמוך משמעותית מזה של SugarPixel.
* ניתן למצוא את התוכנה ואת הוראות ההתקנה ב-[Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file).
* התוכנה מפותחת ומתוחזקת על ידי Artiom Kenibasov, המציע תמיכה ב-[קבוצת משתמשי AAPS ב-Facebook](https://www.facebook.com/groups/cgminthecloud/posts/8776932509094594/).

### מחשב (TeamViewer)
חלק מהמשתמשים מוצאים שכלי גישה מרחוק מלא כגון [TeamViewer](https://www.teamviewer.com/) מועיל לפתרון תקלות מתקדם מרחוק.
