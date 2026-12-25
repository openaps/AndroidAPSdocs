# הגדרות Juggluco

Juggluco היא אפליקציה חלופית ל-BYODA, ל-xDrip ועוד. היא יכולה לקרוא נתוני **BG** מהחיישן שלכם דרך Bluetooth, והנתונים נשלחים ל-**AAPS**.

ניתן להשתמש ב-Juggluco עם החיישנים הבאים:

- FreeStyle Libre: 2, 2+, 3 ו-3+
- Dexcom: G7 ו-ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 ו-GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, ה-Dexcom ONE המקורי וחיישני Medtronic לא נמצאים ברשימת החיישנים התואמים של Juggluco.

אם טרם הגדרתם אותו, הורידו את [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

פעלו לפי [ההוראות](https://www.juggluco.nl/Jugglucohelp/introhelp.html) כדי לחבר את החיישן שלכם ל-Juggluco.

יש 2 דרכים לחבר את Juggluco ל-**AAPS**

1. Juggluco > **AAPS** - הפעילו את xDrip broadcast ב-Juggluco. למרות השם של תכונה זו, ההגדרה מאפשרת להעביר נתוני **BG** ל-**AAPS** ולא לאפליקציה xDrip+
2. Juggluco > xDrip > **AAPS** - הפעילו את 'patched libre' (ניתן להשתמש בהגדרה זו גם עם חיישנים אחרים, כמו G7). היתרון של תכונה זו הוא שבחיישני Libre, קריאות של דקה אחת עוברות מיצוע והחלקה לקריאות של חמש דקות.

## הגדרות בסיסיות לכל מערכות CGM

### השבתת ההעלאה ל־Nightscout

הימנעו מכך שאפליקציה אחרת תעלה נתוני **BG** (ערכי סוכר וטיפולים) ל-Nightscout.

השביתו ב-Juggluco כל רכיב פעיל להעלאה ל-Nightscout, כדי למנוע כפילות.

![השבתת ההעלאה ל־Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## מ־Juggluco ל־AAPS

Juggluco יכול לשלוח נתוני **BG** ישירות ל-**AAPS**. כך ניתן להשתמש תמיד ב-**SMB** ב-**AAPS**, אם אתם משתמשים ב[חיישן מהימן](#GettingStarted-TrustedBGSource) ורוצים לסגור את הלולאה.

בשימוש בחיישן Libre 2/2+/3/3+, קריאות יישלחו ל-**AAPS** מדי דקה, אבל לא יפעילו חישובים ב-**AAPS** מדי דקה.

הפעילו xDrip broadcast ב-Juggluco (אל תפעילו Patched Libre), אשרו ושמרו את פרטי החבילה של **AAPS**. בחרו את xDrip כמקור נתוני **BG** תחת 'הגדרות תצורה' ב-**AAPS**.

החילו [החלקה](./SmoothingBloodGlucoseData.md) מספקת ב-**AAPS**, תחת 'הגדרות תצורה' של **AAPS**.

![מ־Juggluco ל־AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## מ־Juggluco ל־xDrip

Juggluco יכול לשלוח נתוני **BG** ל-**xDrip**, ו-xDrip ישלח אותם ל-**AAPS**.

הפעילו Patched Libre ב־Juggluco (אל תפעילו xDrip broadcast), אשרו ושמרו את פרטי החבילה של dexdrip. בחרו את xDrip כמקור נתוני BG ב-**AAPS**.

במידת הצורך, החילו [החלקה](./SmoothingBloodGlucoseData.md) מספקת ב-**AAPS**. בשימוש בחיישן Libre 2/2+/3/3+, xDrip ממצע את הקריאות שמתקבלות מדי דקה ומחליק את הערכים לקריאות של 5 דקות, [ראו כאן](#libre2-value-smoothing-raw-values).

![מ־Juggluco ל־xDrip](../images/juggluco/Juggluco-xDrip+.png)
