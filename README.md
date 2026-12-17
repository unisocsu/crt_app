# CRT Installer – התקנת אישורי VPN למערכת

פרויקט Android להתקנת תעודות CRT (למשל אישורי VPN) ישירות למחיצת המערכת של המכשיר, באמצעות הרשאות root.

## מה יש בפרויקט

- `app/src/main/java/com/example/crt/MainActivity.java` – המסך הראשי (זהה לגרסת מתקין ה-CRT): סייר קבצים פנימי עם תיבות סימון לבחירת כמה תעודות, בחירת סוג התקנה והרצת פקודות root.
- `app/src/main/res/activity_main.xml` – פריסת המסך.
- `.github/workflows/.githubworkflowsandroid.yml` – workflow **Build APK** שמייצר wrapper, מריץ `./gradlew assembleDebug` ומעלה את ה-APK כ-Artifact בשם `app-debug`.

## אפשרויות ההתקנה

| אפשרות | תיאור |
|---|---|
| התקנה זמנית (ל-RAM) | הזרקת התעודות ל-`/system/etc/security/cacerts` בזיכרון עד להפעלה מחדש |
| התקנה קבועה (לדיסק המערכת) | העתקת התעודות למחיצת `/system` |
| טען אוטומטית בכל פתיחה של האפליקציה | הזרקה מחדש בכל עליית האפליקציה |

## דרישות

- מכשיר אנדרואיד עם הרשאות root
- הרשאת אחסון לקריאת קובצי התעודה
