# CareSens

יש דרכים שונות להשתמש בנתוני CareSens עם **AAPS**:

- xDrip
- Juggluco

**הערה:** אין צורך באפליקציית העוקבים Sens365 כדי להתחבר ל-AAPS.

## 1. xDrip

1. התקינו והגדירו את אפליקציית CareSens הרשמית.
2. באפליקציית CareSens, עברו אל settings -> Manage Data and Connections -> הפעילו את המתג xDrip. אם רוצים, אפשר לכבות את חיבורי הנתונים ל-CareLevo, DIA:CONN, CloudLoop וכו' תחת "others".

![חיבורי נתונים באפליקציית CareSens](../images/eversenseapp-dataconnections.png)


2. התקינו את xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip).
3. ב-xDrip, עברו אל settings -> hardware data source, ובחרו `Companion App` כמקור הנתונים.
4. ב-**AAPS**, בחרו xDrip ב-[**הגדרות תצורה → מקור ערכי הסוכר**](#Config-Builder-bg-source).


## 2. Juggluco

1. התקינו את אפליקציית Juggluco.
2. ב-Juggluco, פתחו את התפריט השמאלי ובחרו `Photo`
3. סרקו את קוד ה-QR שעל אריזת החיישן.
4. בתפריט השמאלי -> settings -> exchange data, ודאו ש-xDrip broadcast מופעל.
5. ב-**AAPS**, בחרו xDrip ב-[**הגדרות תצורה → מקור ערכי הסוכר**](#Config-Builder-bg-source).
