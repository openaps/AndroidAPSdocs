# Eversense

יש ארבע שיטות שונות לקבל את הערכים מ-Eversense:

- מצב נלווה של ESEL
- מצב מתוקן של ESEL
- xDrip כאפליקציה נלווית (companion app)
- קורא התראות (מובנה ב-**AAPS**)

## ESEL

הורידו והתקינו את [אפליקציית ESEL](https://github.com/BernhardRo/Esel/tree/master/apk) לפי [ההוראות](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel) האלה.

- ב-ESEL, פתחו את תפריט שלוש הנקודות (⋮) בחלק העליון של המסך ובחרו **Settings** (זמין גם מהתפריט ☰). בהגדרות:
  - הפעילו "Send to AAPS and xDrip"
  - **השביתו** "Send to Nightscout"
  - מכיוון שנתוני הסוכר מ-Eversense עשויים להיות רועשים, מומלץ להפעיל "Smooth Data" ב-ESEL.

![שידור ESEL](../images/ESEL.png)

### מצב נלווה

קורא את הנתונים מההתראות של אפליקציית Eversense (פועל עם אפליקציית Eversense הרגילה, זמין החל מגרסת ESEL ‏3.0.1).

1. השתמשו באפליקציית Eversense הרשמית מחנות Google Play
   - אופציונלי, אך נדרש להשלמת נתונים חסרים: התחברו לחשבון Eversense שלכם
   - ב-Sync, הפעילו Auto synchronization
2. הגדרת ESEL:
   - השביתו את ההגדרה "Get data from patched Eversense App"
   - להשלמת נתונים חסרים: הפעילו "Fill missing data from eversensedms.com"
   - הזינו ככתובת הדוא"ל וכסיסמה את פרטי ההתחברות שלכם ל-Eversense
3. בחרו "Minimed 640G" (MM640g) כמקור ערכי הסוכר ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).

### אפליקציית Eversense מתוקנת

 נדרשת גרסה מתוקנת של אפליקציית Eversense (פועלת ללא חיבור לאינטרנט, כולל השלמת נתונים חסרים).

1. הסירו את אפליקציית Eversense (אזהרה: הנתונים ההיסטוריים המקומיים שלכם, שגילם יותר מ-1 שבוע, יאבדו!).

2. התקינו את [אפליקציית Eversense המתוקנת](https://cr4ck3d3v3r53n53.club) והשתמשו בה בהתאם להוראות היצרן

   - הפעילו את אפליקציית Eversense, התחברו לחשבון, התחברו למשדר שלכם והשתמשו בה כמו באפליקציה הרגילה.

3. הגדרת ESEL:

   - הפעילו את ההגדרה "Get data from patched Eversense App"



![שידור ESEL](../images/ESELpatch.png)

אם מפעילים את ESEL בפעם הראשונה עם התקנה חדשה של Eversense, ייתכן שיעברו עד 15 דקות עד שהערכים הראשונים יופיעו ב-xDrip!

4. בחרו "Minimed 640G" (MM640g) כמקור ערכי הסוכר ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).

## xDrip

xDrip יכול לקרוא התראות מאפליקציית היצרן, כמו ש-ESEL עושה. אין אפשרות להשלמת נתונים חסרים.

- הורידו והתקינו את xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip)
- ב-xDrip יש לבחור “Companion App” כמקור הנתונים.
- בחרו xDrip ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).
- התאימו את הגדרות xDrip לפי ההסברים בדף [הגדרות xDrip](../CompatibleCgms/xDrip.md).
- הפעילו [החלקה מעריכית](../CompatibleCgms/SmoothingBloodGlucoseData.md) ב-AAPS.

## קורא התראות

**AAPS** יכול לקרוא את ערכי הסוכר ישירות מההתראות שאפליקציית Eversense הרשמית מציגה, בלי אפליקציה נוספת באמצע. אין אפשרות להשלמת נתונים חסרים.

זה עובד עם אפליקציית **Eversense 365**, גם בגרסה האמריקאית וגם בגרסה לשאר המדינות.

- בחרו **קורא התראות** ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source) ואשרו ל-**AAPS** גישה להתראות כשהבקשה מופיעה.
- ודאו שאפליקציית Eversense מציגה את ערך הסוכר הנוכחי בהתראה שלה.

```{warning}
תדירות קריאת ערכי הסוכר אינה תמיד 5 דקות וייתכנו כפילויות.
```