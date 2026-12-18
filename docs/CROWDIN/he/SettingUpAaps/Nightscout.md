# Nightscout

(Nightscout-security-considerations)=

## שיקולי אבטחה

Nightscout הוא שרת הדיווח והניטור של **AAPS**: **AAPS** מעלה אליו את הנתונים שלכם, ואתם או המטפלים שלכם צופים בהם באתר Nightscout או באפליקציות מעקב. האתר שומר את הנתונים הרפואיים, הפרופילים והטיפולים שלכם, ולכן כדאי לחשוב על אבטחת אתר ה-Nightscout שלכם.

ב-**AAPS** 4, שליטה מרחוק לא עוברת דרך אתר Nightscout. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). במקום זאת, פקודות מרחוק מגיעות מ-**AAPSClient** מצומד - ראו [שליטה בין מכשיר ראשי ↔ מכשיר לקוח](#client-master-control).

יש לנקוט זהירות מרבית אם Nightscout משמש כמקור ערכי הסוכר של AAPS.

### Nightscout settings

ניתן למנוע גישה ציבורית לאתר Nightscout שלכם באמצעות [תפקידי אימות](https://nightscout.github.io/nightscout/security): ודאו שאתם משתפים את ה־URL רק עם אסימון `readable`, ולעולם לא עם אסימון `admin`.

`API_SECRET` של Nightscout הוא הסיסמה הראשית של האתר שלכם: אל תשתפו אותה בפומבי.

(Nightscout-aaps-settings)=

### AAPS settings

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### הגדרות אבטחה נוספות

שמרו על הטלפון שלכם מעודכן, כפי שמתואר ב[בטיחות מעל הכול](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## הגדרה ידנית של Nightscout

ההנחה היא שכבר יש לכם אתר Nightscout. אם אין, בקרו בדף [Nightscout](http://nightscout.github.io/nightscout/new_user/) לקבלת הוראות התקנה מלאות. ההוראות שלמטה הן הגדרות שתצטרכו להוסיף גם לאתר Nightscout שלכם. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [ערכו את המשתנים שלכם](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* הוסיפו או ערכו את המשתנים באופן הבא:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * ניתן להגדיר אזעקות שונות ל[ניטור המשאבה](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring), מומלץ במיוחד אחוז הסוללה: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* שמרו את השינויים. אתר Nightscout שלכם אמור כעת לאפשר הצגת תגיות המידע. ניתן לכפות הצגה כברירת מחדל באמצעות הוספתן ל־`SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![תגיות מידע ב־Nightscout](../images/nightscout1.png)

## Nightscout כשירות SaaS בתשלום (תוכנה כשירות)

השתמשו בממשק האינטרנט של הספק להגדרת המשתנים. פנו לשירות התמיכה של הספק במידת הצורך.