(Troubleshooting-NSClient-troubleshooting-nsclient)=

# פתרון תקלות ב-NSClient

NSClient תלוי בתקשורת יציבה עם Nightscout. חיבור לא יציב מוביל לשגיאות סנכרון ולצריכת נתונים גבוהה.

אם איש אינו עוקב אחריכם ב־Nightscout, ניתן לבחור להשהות את NSClient כדי לחסוך בסוללה, או להגדירו כך שיתחבר רק בחיבור Wi-Fi ו/או במהלך טעינה.

* כיצד לזהות חיבור לא יציב?

יש לפתוח את מסך NSClient (**הגדרות תצורה** > **תקשורת** > **NSClientV3** > **פתיחת תוסף**) ולעקוב אחרי **מצב** ואחרי היומן. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. אם אתם רואים התחברויות חוזרות רבות, קיימת בעיה.

* הפעלה מחדש

כצעד ראשון, יש להפעיל מחדש את Nightscout ואחר כך את הטלפון, כדי לראות אם הבעיה נשארת.

אם Nightscout שלכם מתארח ב־Heroku, ניתן להפעילו מחדש כך: התחברו ל־Heroku, לחצו על שם אפליקציית nightscout שלכם, לחצו על תפריט 'More' ואז על 'Restart all dynos'.

בשרתים מארחים אחרים, פעלו לפי תיעוד ההנחיות של ספק האירוח שלכם.

* בעיות בטלפון

Android עשוי להעביר את הטלפון למצב שינה. בדקו אם הוגדרה החרגה עבור AAPS באפשרויות צריכת החשמל של הטלפון, כדי לאפשר לו לפעול ברקע כל הזמן.

בדקו שוב את NSClient במקום שבו אות הרשת חזק.

נסו טלפון אחר.

* Nightscout

אם האתר שלכם מתארח ב־Azure, משתמשים רבים מצאו שבעיות החיבור השתפרו לאחר המעבר ל־Heroku.

דרך לעקוף בעיות חיבור ב־Azure היא להגדיר ב־Application settings את HTTP protocol ל־2.0 ואת Websockets ל־ON

    {admonition} שליטה מרחוק צריכה websockets
    :class: important
    Websockets הם **חובה** לשליטה מרחוק מ-**AAPSClient**, בשני הטלפונים. The main phone uses one only while **Allow client control** is on. אם חיבור ה-websocket מתנתק שוב ושוב, השליטה מרחוק לא עובדת. סנכרון הנתונים עדיין עובד, אבל לאט יותר. השרת המארח של Nightscout חייב לתמוך ב-websockets.

* אין קריאות סוכר בדם מ־Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* אם עדיין מתקבלת שגיאה...

בדקו את גודל מסד הנתונים ב־MongoDB (או באמצעות תוסף גודל מסד הנתונים ב־nightscout). אם אתם משתמשים במסלול החינמי ב־MongoDB, גודל של 496MB פירושו שמסד הנתונים מלא ויש לנקות אותו. [פעלו לפי הוראות Nightscout אלה לבדיקת גודל מסד הנתונים ולמחיקת נתונים](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

לפני מחיקת נתונים ממסד הנתונים, ואם עדיין לא הגדרתם זאת, כדאי לשקול לתרום את נתוני AAPS שלכם לפרויקט Open Humans (למחקר). ההוראות נמצאות ב[דף הגדרת OpenHumans](../SupportingAaps/OpenHumans.md).