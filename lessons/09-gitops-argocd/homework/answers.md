# שיעור 9 — תשובות ד6

## א. שאלות

### 1. למה ה-pipeline ב-GitHub לא יכול להריץ `helm upgrade` על ה-cluster שלי?

ה-runner של GitHub רץ בענן, וה-cluster שלי פועל מקומית ב-Docker Desktop, כך שאין לו גישה ישירה אליו. במקום לפתוח את ה-cluster לאינטרנט ולתת ל-pipeline הרשאות אליו, ה-pipeline מעדכן את Git ו-Argo CD שבתוך ה-cluster קורא את השינויים ומסנכרן אותם.

### 2. מה ההבדל בין Sync status ל-Health status? תני דוגמה למצב שהוא Synced וגם Degraded.

Sync status אומר אם מה שרץ ב-cluster תואם למה שמוגדר ב-Git; Health status אומר אם המשאבים עצמם פועלים כמו שצריך. למשל, Deployment יכול להיות Synced לפי ההגדרה ב-Git, אבל להיות Degraded אם ה-Pod שלו נכנס ל-`ImagePullBackOff`.

### 3. למה `helm list -n shop` ריק, למרות ש-ShopList רץ?

Argo CD משתמש ב-Helm כדי ליצור את קובצי ה-YAML של המשאבים, ואז מנהל ומחיל אותם בעצמו. הוא לא מתקין אותם כ-Helm release, ולכן `helm list` לא מציג אותם.

### 4. בד4 הרצת `kubectl scale`, וזה חזר. מה היה קורה בלי `selfHeal`?

בלי `selfHeal`, השינוי הידני היה נשאר ב-cluster גם אם הוא שונה מהערך שב-Git, והאפליקציה הייתה מסומנת OutOfSync. מישהי הייתה צריכה לתקן את הפער ידנית או לסנכרן בעצמה.

### 5. למה חוזרים אחורה עם `git revert`, ולא עם `helm rollback` או הכפתור ב-Argo CD?

ב-GitOps, Git הוא המקור שקובע מה אמור לרוץ, ולכן `git revert` מתעד את החזרה בהיסטוריה ומעדכן את המצב הרצוי. `helm rollback` או שינוי דרך הממשק משנים את ה-cluster בלי לשנות את Git, ו-Argo CD עלול להחזיר את השינוי למצב שעדיין מוגדר שם.

### 6. ה-job של deploy עושה push לריפו. למה זה לא מפעיל את ה-pipeline שוב, בלולאה?

ה-push נעשה באמצעות `GITHUB_TOKEN`, ו-GitHub לא מפעיל workflow חדש בעקבות push רגיל שבוצע עם הטוקן הזה. כך ה-commit של deploy לא יוצר ריצה נוספת וחוזרת של אותו pipeline.

### 7. למה ה-job של deploy צריך `needs: build`? מה היה קורה בלעדיו?

`needs: build` גורם ל-deploy לחכות עד שכל שלושת jobs של build יצליחו ויעלו את התמונות. בלי התלות, deploy עלול לעדכן את התגיות ב-Git לפני שהתמונות נבנו, ואז ה-cluster ינסה למשוך תגית שעדיין לא קיימת.

### 8. מישהי בצוות שואלת: "מה רץ עכשיו ב-cluster?". איך תעני, בלי `kubectl`?

אני פותחת את האפליקציה ב-Argo CD ובודקת את עץ המשאבים ואת הסטטוסים של ה-Pods וה-Deployments. שם אפשר לראות את המשאבים החיים ב-cluster, את מצב הבריאות שלהם ואת התמונות שהם מריצים.
