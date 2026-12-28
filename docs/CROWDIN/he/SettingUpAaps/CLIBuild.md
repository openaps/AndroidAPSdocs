(build-instructions-for-the-command-line)=

# בנייה משורת הפקודה

```{admonition} For users familiar with the command-line and git
:class: note

הדרך הפשוטה ביותר לבנות את AAPS היא [בנייה בדפדפן](./BrowserBuild.md).
```

נבדק ב-Fedora וב-Debian Linux; מערכות אחרות אמורות לפעול עם התאמות מינימליות.

## דרישות

בדקו את גרסת Java המינימלית הנדרשת ב[טבלה זו](#Building-APK-recommended-specification-of-computer-for-building-apk-file). התקינו את חבילת OpenJDK המתאימה באמצעות מנהל החבילות של המערכת. למשל ב-Debian, שמות החבילות הם כגון `openjdk-21-jdk`. היא אמורה לכלול את קובצי ההפעלה `javac` ו-`keytool`.

הורידו את חבילת *Android Command line tools* מ[דף Android Studio](https://developer.android.com/studio#command-line-tools-only). אין צורך ב-Android Studio עצמו. מידע נוסף על התקנת חבילה זו מופיע ב[תיעוד sdkmanager](https://developer.android.com/tools/sdkmanager). לאחר התקנת החבילה, עליכם להגדיר ידנית שני [משתני סביבה](https://developer.android.com/tools/variables): `ANDROID_HOME` ו-`PATH`. לבסוף, הריצו `sdkmanager --licenses` כדי לסיים את ההתקנה.

## בניית AAPS באמצעות Gradle wrapper

### 1. יצירת קובץ Java keystore לחתימת AAPS

אם כבר יש לכם קובץ keystore לחתימת AAPS, השתמשו בו שוב.

```sh
keytool -genkeypair -v \
  -keystore aaps-keystore.jks \
  -alias aaps-key \
  -keyalg RSA \
  -keysize 4096 \
  -validity 20000
```

תזדקקו לקובץ ה-keystore ולסיסמה בכל פעם שתעדכנו את AAPS.

### 2. הידור קובץ APK של AAPS

שכפלו את [מאגר git](https://github.com/nightscout/AndroidAPS) אם טרם שוכפל. AAPS משתמש בענף master לגרסה היציבה האחרונה; יש לוודא שאתם על הענף או ה-tag שאתם רוצים לבנות.

הריצו `./gradlew :app:assembleFullRelease` במאגר. הפעולה מורידה אוטומטית את Gradle ואת התלויות, ואז מהדרת את הקוד. כאשר הבנייה מצליחה, אמור להיות לכם APK לא חתום ב-`app/build/outputs/apk/full/release/app-full-release-unsigned.apk`. הפעולה אמורה גם להתקין קובץ הפעלה `apksigner` ב-`$ANDROID_HOME`. עדכנו שוב את `PATH`.

### 3. יצירת קובץ APK חתום מהקובץ הלא חתום

<!-- Suggest building outside the git repo, to minimize risk of accidental APK commits -->

עברו לתיקיית הבית שלכם וצרו קובץ APK חתום:

```sh
apksigner sign \
  --ks path/to/aaps-keystore.jks \
  --ks-key-alias aaps-key \
  --out app-full-release-signed.apk \
  ./AndroidAPS/app/build/outputs/apk/full/release/app-full-release-unsigned.apk
```

כעת הקובץ `app-full-release-signed.apk` מוכן להתקנה או לשדרוג.
