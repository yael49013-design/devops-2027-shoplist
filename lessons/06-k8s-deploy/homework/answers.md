# שיעור 6 — תשובות

## ד10 — שאלות

### 1. למה נתנו לתמונות שמות משלנו, ומה היה קורה בלי `imagePullPolicy: Never`?

נתנו לתמונות שמות כמו `shoplist-backend:local`, כדי שקובצי Kubernetes יפנו לתמונות שבנינו ולא לשמות ש־Compose נתן להן. בלי `imagePullPolicy: Never`, Kubernetes משתמש בדרך כלל בתמונה המקומית אם היא קיימת; אם אינה קיימת, הוא ינסה להוריד אותה ממאגר תמונות, וההפעלה עלולה להיכשל כי התמונה המקומית אינה שם.

### 2. מה הסיסמה אחרי פענוח ה־Secret, ואיך פענחנו אותה?

הפקודה ב־PowerShell היא:

```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("c2hvcHBhc3M="))
```

היא מחזירה `shoppass`. זה מראה ש־base64 הוא רק קידוד, לא הצפנה: כל מי שיש לו את הערך יכול לפענח אותו. לכן Secret לבדו אינו מסתיר סיסמה בלי הרשאות מתאימות והגנה על נתוני ה־cluster.

### 3. למה המוצרים נשארו אחרי מחיקת ה־Pod של postgres?

הקובץ `kubernetes/postgres-pvc.yml` מגדיר אחסון קבוע, ו־`postgres-deployment.yml` מחבר אותו ל־PostgreSQL. מחיקת ה־Pod אינה מוחקת את האחסון. הפקודה `kubectl delete pvc postgres-pvc -n shoplist` מוחקת את בקשת האחסון ועלולה למחוק גם את הנתונים.

### 4. מה קורה אם backend עולה לפני postgres?

Kubernetes אינו משתמש ב־`depends_on` כדי לקבוע סדר, ולכן ה־backend עשוי להתחיל לפני postgres ובקשות שצריכות את מסד הנתונים עלולות להיכשל לזמן קצר. ה־`readinessProbe` מוציא את ה־backend מכתובות השירות עד שבדיקת `/health` מצליחה. בקוד הנוכחי `/health` בודק רק ששרת ה־backend עונה, ולא שמסד הנתונים מוכן, לכן הוא לא מבטיח לבדו שחיבור למסד יצליח.

### 5. מה קרה כשה־selector של שירות backend היה שגוי?

הדפדפן הציג שגיאת `502`, אבל ה־Pods של ה־backend נשארו פועלים. הפקודה `kubectl get endpoints backend -n shoplist` הציגה `<none>`, כי השירות חיפש Pods עם התווית `app: backnd`, בעוד שעל ה־Pods הייתה התווית `app: backend`. אחרי שהחזרתי את ה־selector לערך הנכון, השירות מצא שוב את שני ה־Pods והבדיקות חזרו להצליח.

### 6. למה שינוי ב־ConfigMap לא תמיד משנה מיד את ערך הסביבה, ומה הפתרון?

משתני סביבה נקבעים כשה־Pod מתחיל, ולכן עדכון ConfigMap אינו משנה משתנה שכבר נטען ב־Pod פעיל. צריך להפעיל מחדש את ה־Deployment כדי ליצור Pods חדשים, למשל:

```powershell
kubectl rollout restart deployment/backend -n shoplist
```

### 7. כמה פעמים מופיע namespace בשם `shoplist`, ומה צריך לשנות לעותק נוסף?

ב־12 מקובצי ה־YAML מופיע השדה `namespace: shoplist`; בקובץ ה־namespace עצמו השם מופיע בשדה `name`. בסך הכול המילה `shoplist` מופיעה 18 פעמים, אבל חלק מההופעות הן בשמות התמונות, בהגדרות ובתגובות ולא בשדה ה־namespace. לעותק בשם `shoplist-test` צריך לשנות את קובץ ה־namespace ואת שדה ה־namespace בכל אחד מ־12 קובצי המשאבים, כלומר 13 קבצים. בהמשך אפשר להשתמש ב־Helm כדי לנהל עותקים כאלה בלי לערוך ידנית כל קובץ.
