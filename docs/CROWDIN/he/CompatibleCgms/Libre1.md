# Freestyle Libre 1

כדי להשתמש ב־Libre כ־CGM שמקבל ערכי סוכר חדשים כל 5 דקות בלי לסרוק את החיישן, יש לרכוש גשר מ־NFC ל־Bluetooth (מכשירים מסחריים, המבוססים על הפרויקט הישן [LimiTTer](https://github.com/JoernL/LimiTTer)).

```{admonition} Libre 2, Libre 1 US and Libre Pro
:class: warning
ודאו שהגשר והאפליקציה שברצונכם להשתמש בהם תואמים לחיישן שלכם.  
```

כמה גשרים עדיין זמינים בשוק:

-   [MiaoMiao Reader](https://www.miaomiao.cool/) (גרסה 1, 2 או 3) זמין גם ב־AliExpress.
-   Bubble / Mini / Nano מספקים אירופיים ([BubbleShop](https://bubbleshop.eu/)), או למשתמשים ברוסיה [כאן](https://vk.com/saharmonitor/). זמין גם ב־AliExpress.
-   Atom למשתמשים ברוסיה.

## 1. שימוש ב־xDrip

-   xDrip תומך ב־Miaomiao, ב־Blucon, ב־Atom וב־LibreAlarm.
-   ניתן להוריד בבטחה את [ה־APK העדכני ביותר (היציב)](https://xdrip-plus-updates.appspot.com/stable/xdrip-plus-latest.apk), אלא אם יש צורך בתכונות חדשות. במקרה זה יש להשתמש ב־[Nightly Snapshot](https://github.com/NightscoutFoundation/xDrip/releases) העדכני ביותר.
-   פעלו לפי הוראות ההגדרה בדף [הגדרות xDrip](../CompatibleCgms/xDrip.md).
-    נדרש גם OOP2 עבור Libre 1 US (וגם Libre 2 EU).
-   בחרו xDrip ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).

(libre1-diabox)=
## 2. שימוש ב־Diabox

- Diabox היא אפליקציית היצרן של Bubble.
- התקינו את [Diabox](https://t.me/s/DiaboxApp). ב־Settings, Integration, הפעילו Share data with other apps.

![Diabox](../images/Diabox.png)

- בחרו xDrip ב-[**הגדרות תצורה ← מקור ערכי הסוכר**](#Config-Builder-bg-source).
