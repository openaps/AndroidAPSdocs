# הגדרות Juggluco

אם טרם הגדרתם אותו, הורידו את [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

פעלו לפי [ההוראות](https://www.juggluco.nl/Jugglucohelp/introhelp.html) לחיבור החיישן שלכם.

## הגדרות בסיסיות לכל מערכות CGM

### השבתת ההעלאה ל־Nightscout

אין לאפשר לאף אפליקציה אחרת להעלות נתונים (ערכי סוכר וטיפולים) ל־Nightscout.

השביתו ב־Juggluco כל רכיב פעיל להעלאה ל־Nightscout.

![השבתת ההעלאה ל־Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## מ־Juggluco ל־AAPS

Juggluco יכול לשלוח ערכי סוכר ישירות ל־AAPS, וכך לאפשר SMB בכל עת אם אתם משתמשים ב[חיישן מהימן](#GettingStarted-TrustedBGSource).

בשימוש בחיישן Libre 2/2+/3/3+, קריאות יישלחו ל־AAPS מדי דקה, אך לא יפעילו חישובים ב־AAPS מדי דקה.

הפעילו xDrip broadcast ב־Juggluco (אל תפעילו Patched Libre), אשרו ושמרו את פרטי החבילה של AAPS. בחרו ב־AAPS את xDrip כמקור ערכי הסוכר.

החילו [החלקה](./SmoothingBloodGlucoseData.md) מספקת ב־AAPS.

![מ־Juggluco ל־AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## מ־Juggluco ל־xDrip

Juggluco יכול לשלוח ערכי סוכר ל־xDrip, ו־xDrip ישלח אותם ל־AAPS.

הפעילו Patched Libre ב־Juggluco (אל תפעילו xDrip broadcast), אשרו ושמרו את פרטי החבילה של dexdrip. בחרו ב־AAPS את xDrip כמקור ערכי הסוכר.

במידת הצורך, החילו [החלקה](./SmoothingBloodGlucoseData.md) מספקת ב־AAPS. בשימוש בחיישן Libre 2/2+/3/3+, xDrip ממצע את הקריאות מדי דקה לקריאות של 5 דקות ו[גם מחליק](#libre2-value-smoothing-raw-values) אותן.

![מ־Juggluco ל־xDrip](../images/juggluco/Juggluco-xDrip+.png)
