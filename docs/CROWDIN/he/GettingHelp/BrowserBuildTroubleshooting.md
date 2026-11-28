(aaps-ci-troubleshooting)=

# בנייה בדפדפן: פתרון תקלות

```{note}
דף זה מרכז עצות לפתרון תקלות ב[בנייה בדפדפן](../SettingUpAaps/BrowserBuild.md).
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### שלב 1: המאגר

(aaps-builder-ts-repo-exists)=

#### "my-aaps already exists in this account"

![המאגר כבר קיים](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

המאגר הזה כבר קיים אצלכם, למשל מניסיון קודם. יש לסגור את הכרטיסייה של GitHub, להשאיר את השם הזה בשלב 1 של דף ההגדרה ולהמשיך. אם כבר ביצעתם בשבילו את שלבים 2 ו-3, המפתח שלכם עדיין נמצא בו: יש להמשיך ל[שלב 4](#aaps-builder-step4). אם הוא נוצר עם גרסה קודמת של דף ההגדרה, יש לעדכן את ה-workflow שלו פעם אחת, כמו שמוסבר ב[עדכון AAPS](#aaps-builder-updates). מעדיפים להתחיל מחדש? יש להקליד שם אחר, למשל `my-aaps-2`, ולהשתמש באותו keystore בשלב 2.

(aaps-builder-ts-user-not-found)=

#### "No GitHub user with this name"

![אין משתמש GitHub כזה](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- **"No GitHub user with this name"** בשלב 1: יש להקליד את שם המשתמש שלכם ב-GitHub, כמו שהוא מופיע בפרופיל GitHub שלכם, לא את כתובת הדוא"ל.
- **אין כפתור "Build AAPS" או "Run workflow", או שהמאגר ריק**: המאגר לא נוצר מהתבנית. יש למחוק אותו (**Settings** ← בתחתית הדף ← **Delete this repository**) ולבצע שוב את [שלב 1](#aaps-builder-step1) עם הכפתור **Create my private repository**.

### שלב 3: ה-secret

(aaps-builder-ts-404)=

#### "Page not found" (404)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **"Page not found" (404) כשדף ההגדרה פותח את GitHub**: יש להתחבר ל-github.com באותו דפדפן (GitHub מציג 404 למאגרים פרטיים כשלא מחוברים). אם אתם מחוברים, שם המשתמש או שם המאגר בשלב 1 של דף ההגדרה לא תואמים למאגר שלכם. יש להקליד את השמות המדויקים.

### שלב 4: הבנייה

(aaps-builder-ts-workflow-not-found)=

#### "This workflow does not exist"

![This workflow does not exist](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

מיד אחרי שהמאגר נוצר, ייתכן ש-GitHub עוד לא קרא את קובץ ה-workflow שלו: **Build AAPS** חסר בכרטיסייה **Actions**, ואין כפתור **Run workflow**. כל שינוי קטן בקובץ גורם ל-GitHub לקרוא אותו:

1. במאגר שלכם, יש לפתוח את **Code**, אחר כך את התיקייה `.github`, אחר כך את `workflows`, ואחר כך את הקובץ `build.yml`.
2. יש ללחוץ על התפריט **⋯** בפינה הימנית העליונה של הקובץ, ואז על **Edit file… In place** (במחשב, ללחוץ על העיפרון).

   ![תפריט הקובץ](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. יש ללחוץ ממש בסוף הטקסט ולהוסיף שורה ריקה (Enter). יש ללחוץ על **Commit changes…** למעלה.

   ![העורך](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. יש ללחוץ שוב על **Commit changes**.

   ![Commit changes](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. יש לפתוח שוב את הכרטיסייה **Actions**: **Build AAPS** נמצא עכשיו ברשימת ה-workflows (בטלפון, הרשימה נפתחת עם הסמל שליד **All workflows**). יש ללחוץ עליו, ואז על **Run workflow**.

   ![רשימת ה-workflows](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### הבנייה נכשלה (איקס אדום)

1. בדף ההגדרה, יש ללחוץ על **Open my builds** וללחוץ על הבנייה עם האיקס האדום.

   ![בנייה שנכשלה](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. דף הבנייה מציג **Failure** (כישלון), ואיזה חלק נכשל: **AAPS / Check** (המאגר, ה-secret, הגרסה או הווריאנט: שום דבר לא נבנה) או **AAPS / Build AAPS**.

   ![דף הבנייה: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. יש לגלול למטה אל **Annotations**, עם האצבע על הטקסט, לא על התרשים. השורות האדומות מסבירות את הבעיה: יש ללחוץ על **Show more** כדי לקרוא את כל ההודעה, ואז למצוא אותה בהמשך.

   ![Annotations (הערות)](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **"Secret KEYSTORE_SET is missing"**: יש לבצע את שלב 3 של דף ההגדרה.
- **הבנייה נעצרת עם "This repository is PUBLIC"**: במאגר שלכם יש לפתוח **Settings** ← **General** ← **Danger Zone** ← **Change visibility** ← **Private**, ואז לבנות שוב.
- **"Version … does not exist"**: אפשר לבנות רק גרסאות של **AAPS** שיצאו לשימוש, אלה שמופיעות ב[דף ה-tags](https://github.com/nightscout/AndroidAPS/tags) של nightscout/AndroidAPS, כמו `3.3.2.0`. שם של ענף (branch) כמו `dev` לא עובד. יש להשתמש ב-`latest`, או להקליד tag בדיוק כמו ברשימה.
- **"Variant … is not supported"**: קובץ ה-workflow שלכם הוא גרסה ישנה. יש להחליף אותו כמו שמוסבר ב[עדכון AAPS](#aaps-builder-updates).
- **"The secret is too short"**, **"The secret is not a valid code"** או **"The secret does not contain a keystore"**: הודבק ב-secret טקסט שגוי, לרוב המילה `KEYSTORE_SET` עצמה, או רק חלק מהקוד. במאגר שלכם, יש לפתוח **Settings** ← **Secrets and variables** ← **Actions**, לערוך את `KEYSTORE_SET` ולהדביק שוב את הקוד הארוך מ-**Copy secret** (אם סגרתם את דף ההגדרה, קודם יש לבצע שוב את שלב 2 שלו).
- **"Keystore, password or alias is wrong"**: יש לבדוק את הסיסמה ואת ה-alias של ה-keystore, ואז לבצע שוב את שלבים 2 ו-3 של דף ההגדרה.
- **"Google Drive access has expired or was revoked"**: יש לבצע שוב את [שלב 6](#aaps-builder-google-drive) ולעדכן את ה-secret `GDRIVE_OAUTH2`.
- **"Process completed with exit code 1" and a red line with only a link to `services.gradle.org`**, after less than a minute: the build could not download Gradle, a tool it needs to build the app. The Gradle website was not responding. Your repository and your settings are fine. Wait half an hour, then [run the build again](#aaps-ci-rerun).
- **שגיאה אחרת**: יש [לקרוא את יומן הבנייה](#aaps-ci-read-the-logs), ואז [להריץ שוב את הבנייה](#aaps-ci-rerun). אם היא נכשלת שוב באותה דרך, יש לבקש עזרה ולציין את שם השלב שנכשל ואת שורות השגיאה. אף פעם אין לשתף את התוכן של ה-secrets שלכם.

### שלב 5: האפליקציה

- **אין קישור Download, או שנפתחה אפליקציית GitHub**: אפליקציית GitHub לא יכולה להוריד בניות. יש לפתוח את הבנייה ב-Chrome כמו שמוסבר ב[שלב 5](#aaps-builder-step5). כדי שקישורים של GitHub לא ייפתחו באפליקציה: ב-Android **Settings** (הגדרות) ← **Apps** (אפליקציות) ← **GitHub** ← **Open by default** (פתיחה כברירת מחדל) ← לכבות את **Open supported links** (פתיחת קישורים נתמכים).

## פתרון תקלות ב-AAPS-CI

(aaps-ci-read-the-logs)=
### קודם כול: לברר מה השתבש

כאשר בנייה נכשלת, GitHub שומר יומן של כל שלב. היומן מראה איזה שלב נכשל ולמה. יש לקרוא אותו לפני שמנסים כל דבר אחר: הודעת השגיאה היא מה שמחפשים בדף זה, ומה שהעוזרים יבקשו.

1. בעותק של AndroidAPS שלכם ב-GitHub, יש לפתוח את **Actions**. לבנייה שנכשלה יש איקס אדום. יש ללחוץ על השם שלה.

   ![הרצה שנכשלה ברשימת Actions](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. סיכום ההרצה מציג **Failure** (כישלון), ומתחת לזה את ה-job שנכשל (**Build AAPS**, עם איקס אדום).

   ![סיכום ההרצה](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. יש לגלול למטה אל **Annotations** (הערות) וללחוץ על השורה האדומה **Build AAPS**.

   ![Annotations (הערות)](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. ה-job נפתח. שלבים עם וי אפור הצליחו. השלב עם האיקס האדום הוא השלב שנכשל: GitHub פותח אותו עבורכם. השלבים שאחריו דולגו (עיגול אפור).

   ![שלבי ה-job](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. יש לקרוא את השורות שממש מעל `Error: Process completed with exit code 1.`: הן מסבירות את הבעיה. בדוגמה זו, השלב **Retrieving Google Drive access token** נכשל עם `invalid_grant` ו-`Token has been expired or revoked.`, ראו [פג תוקפו של אסימון הרענון של Google](#aaps-ci-google-token-expired).

   ![שגיאה ביומן](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
מבקשים עזרה? יש לשתף את שם השלב שנכשל ואת שורות השגיאה (צילום מסך כמו זה שלמעלה מספיק). אף פעם אין לשתף את התוכן של ה-secrets שלכם.
```

(aaps-ci-update-secret)=
#### עדכון secret

תיקונים רבים פירושם החלפת הערך של secret. בעותק של AndroidAPS שלכם ב-GitHub, יש לעבור אל **Settings** ← **Secrets and variables** ← **Actions** וללחוץ על העיפרון ליד ה-secret.

![רשימת ה-secrets](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

יש להזין או להדביק את הערך החדש וללחוץ על **Update secret**. GitHub אף פעם לא מציג את הערך הישן: השדה תמיד ריק.

![Update secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### הרצת הבנייה שוב אחרי תיקון

אחרי שתיקנתם את הסיבה, אין צורך להתחיל מההתחלה: יש לפתוח את ההרצה שנכשלה, ללחוץ על **...** (בחלק העליון של המסך), ואז על **Re-run failed jobs**.

![התפריט Re-run](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

יש ללחוץ על **Re-run jobs**. אפשר גם להתחיל בנייה חדשה מ-**Run workflow** כרגיל.

![חלון Re-run](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### דף האינטרנט aaps-ci-preparation
  - דף ההכנה מוצג על ידי שרת מקומי זמני (למשל Simple Web Server במחשב), שמקבל גם את אסימון הרענון של Google.
  - אם מופיע המסך שבהמשך, השרת המקומי הפסיק לפעול או שאין אליו גישה.
  - יש לסגור את דף ההכנה, לבדוק שהשרת המקומי פועל, ואז לפתוח שוב את aaps-ci-preparation.html באותה דרך כמו בשלב 2 ולהשלים את השלבים שנותרו. זה נדרש במיוחד כאשר יוצרים את החיבור הראשון ל-Google במהלך ההגדרה.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### פג תוקפו של אסימון הרענון (refresh token) של Google
  - תוקפם של אסימוני רענון (refresh tokens) של Google OAuth2 פג אם לא משתמשים בהם במשך 6 חודשים. הם עלולים להפוך ללא תקפים גם במצבים אחרים (למשל, אם שיניתם את הסיסמה של חשבון Google, או ביטלתם את הגישה באופן ידני). לפרטים נוספים, ראו את [התיעוד של Google OAuth2](https://developers.google.com/identity/protocols/oauth2).
  - ב[יומן הבנייה](#aaps-ci-read-the-logs), השלב **Retrieving Google Drive access token** נכשל עם `invalid_grant` ו-`Token has been expired or revoked.`:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - אם הבנייה נכשלת בגלל אסימון רענון של Google שפג תוקפו או שבוטל, יש לבצע שוב את השלבים של [אישור Google Drive](#aaps-ci-google-drive-auth) כדי לקבל אסימון `GDRIVE_OAUTH2` חדש, [לעדכן את ה-secret](#aaps-ci-update-secret) במאגר GitHub שלכם, ואז [להריץ שוב את הבנייה](#aaps-ci-rerun).
  - אם האישור נכשל שוב, או ש-Google כבר לא מבקשת את הסכמתכם, יש קודם להסיר את הגישה הקיימת של AAPS מחשבון Google שלכם, ראו [בהמשך](#aaps-ci-google-remove-access).

(aaps-ci-google-remove-access)=
### הסרת הגישה של AAPS מחשבון Google והתחלת האישור מחדש
  - אם האישור ל-Google Drive ממשיך להיכשל, או שאתם רוצים להתחיל מחדש ממצב נקי, יש קודם להסיר את הגישה שנתתם בעבר ל-AAPS, ואז לבצע שוב את האישור.
  - בטלפון, יש לפתוח את [https://myaccount.google.com](https://myaccount.google.com), ללחוץ על **Security** (אבטחה), לגלול למטה אל **Your connections to third-party apps & services** (החיבורים שלך לאפליקציות ולשירותים של צד שלישי) ולפתוח את רשימת האפליקציות המקושרות. אפשר גם לעבור ישירות אל [https://myaccount.google.com/connections](https://myaccount.google.com/connections).
  - יש ללחוץ על **AAPS** ברשימה.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - הדף מציג את הגישה שנתתם ל-AAPS (קובצי Google Drive שמשמשים את האפליקציה). יש ללחוץ על **Delete all** (מחיקת הכול) כדי להסיר את החיבור, או על **See details** (הצגת פרטים) כדי לבדוק אותו קודם.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - בדף הפרטים, יש ללחוץ על **Remove all access** (הסרת כל הגישה).

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - יש ללחוץ על **Confirm** (אישור).

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Google מאשרת של-AAPS כבר אין גישה. AAPS כבר לא מופיע ברשימת האפליקציות המקושרות.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - עכשיו יש להתחיל את האישור מחדש ממצב נקי: לסגור את **שניהם**, גם את דף ההכנה וגם את אפליקציית מנהל הקבצים, לפתוח שוב את aaps-ci-preparation.html ממנהל הקבצים ולבצע שוב את השלבים של [אישור Google Drive](#aaps-ci-google-drive-auth). Google תבקש שוב לתת גישה, והדף ייתן אסימון `GDRIVE_OAUTH2` חדש.
  - יש [לעדכן את ה-secret `GDRIVE_OAUTH2`](#aaps-ci-update-secret) במאגר GitHub שלכם עם האסימון החדש, ואז [להריץ שוב את הבנייה](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### השבתת תוכנות שעלולות להפריע לאימות OAuth
  - יש להשבית כל VPN או אפליקציית אבטחה (חומת אש, אנטי-וירוס,...) בטלפון לפני שמנסים לקבל את מפתח ה-OAuth.

(aaps-ci-actions-permission)=
### בדיקת הגדרות ההרשאות של GitHub Actions
  - יש לוודא שהמדיניות של GitHub Actions מוגדרת ל-“Allow all actions and reusable workflows” (לאפשר את כל ה-actions וה-workflows לשימוש חוזר) (Settings ← Actions ← General). אם משנים אותה, יש ללחוץ על **Save** (שמירה) מתחת לאפשרויות.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### בדיקת הגדרות ההרשאות של GitHub Workflow
  - אם הבנייה נכשלת מיד עם שגיאת "Invalid workflow file" (קובץ workflow לא תקין) כמו זו שבהמשך, הרשאות ברירת המחדל של ה-workflow במאגר שלכם מגבילות מדי:

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - יש לוודא ש-Workflow permissions מוגדרות ל-“Read and write permissions” (הרשאות קריאה וכתיבה) (Settings ← Actions ← General ← Workflow permissions), ואז לשמור ולהריץ שוב את ה-workflow של הבנייה.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### הבנייה נכשלת בבדיקת הסיסמה של ה-keystore
  - ב[יומן הבנייה](#aaps-ci-read-the-logs), השלב **Validating keystore, alias and password** נכשל עם `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect`, ואחריו `Keystore was tampered with, or password was incorrect`. הבנייה נעצרת שם: ה-keystore והסיסמאות נבדקים לפני ש-AAPS נבנה.

  ![סיסמת keystore שגויה ביומן הבנייה](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - ה-workflow של הבנייה שומר כל תו בסיסמאות שלכם בלי שינוי. יש להזין את `KEYSTORE_PASSWORD` ואת `KEY_PASSWORD` בדיוק כפי שהן, בלי להוסיף לוכסן הפוך (backslash) או כל תו מילוט (escape) אחר. אם הוספתם לוכסנים הפוכים, יש [לעדכן את ה-secrets](#aaps-ci-update-secret) עם הסיסמה בדיוק כפי שהיא. הדוגמה שבהמשך שגויה: הסיסמה היא `Example2026`, והלוכסן ההפוך נוסף.

  ![סיסמה שהוזנה עם לוכסן הפוך מיותר](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - אם הבנייה עדיין נכשלת בחתימת ה-APK למרות שהסיסמה נכונה, והסיסמה מכילה `$`, גרש הפוך (backtick), `"` או `\`, קובץ ה-workflow ב-fork שלכם הוא מלפני ספטמבר 2026 ועדיין מפרש את התווים האלה. יש [לסנכרן את ה-fork שלכם](#Update-to-new-version-update-your-repo) עם ה-dev העדכני, ואז להריץ שוב את ה-workflow של הבנייה.
  - הקו האנכי `|` הוא מקרה מיוחד. דף ההכנה של [אפשרות 1](#aaps-ci-option1) מחבר את ה-keystore, הסיסמאות וה-alias ל-secret אחד בשם `KEYSTORE_SET`, מופרדים בתו `|`, וה-workflow מפצל אותו לפי התו הזה. הסיסמה שדף ההכנה יוצר מכילה רק אותיות וספרות, ולכן זה לא יכול לקרות עם אפשרות 1. זה יכול לקרות רק אם הרכבתם בעצמכם secret בשם `KEYSTORE_SET` מסיסמה שמכילה `|`. במקרה כזה, יש למחוק את `KEYSTORE_SET` ולהזין במקומו את ה-secrets הנפרדים של [אפשרות 2](#aaps-ci-option2).
