# קורס מזורז ב-JavaScript: מהיסודות לעבודה מקצועית

המדריך מיועד למי שמתחילה ללמוד JavaScript ורוצה להגיע ליכולת לקרוא, לכתוב ולתחזק קוד מודרני. הוא משתמש ב-JavaScript מודרני (ES2022 ומעלה), ועובד בדפדפן וב-Node.js 20 ומעלה.

> **איך ללמוד:** קראו פרק אחד בכל פעם, הקלידו את הדוגמאות בעצמכן, שנו אותן, ואז פתרו את התרגילים בלי להעתיק. קריאה בלבד לא מחליפה כתיבת קוד.

## מסלול הלימוד

1. [להריץ JavaScript](#1-להריץ-javascript)
2. [ערכים, טיפוסים ומשתנים](#2-ערכים-טיפוסים-ומשתנים)
3. [תנאים, לולאות ופונקציות](#3-תנאים-לולאות-ופונקציות)
4. [מערכים ואובייקטים](#4-מערכים-ואובייקטים)
5. [היקף, closures ו-this](#5-היקף-closures-ו-this)
6. [מודולים](#6-מודולים)
7. [קוד אסינכרוני ותקשורת HTTP](#7-קוד-אסינכרוני-ותקשורת-http)
8. [JavaScript בדפדפן וב-Node.js](#8-javascript-בדפדפן-וב-nodejs)
9. [איכות קוד, בדיקות ואבטחה](#9-איכות-קוד-בדיקות-ואבטחה)
10. [תרגול מסכם ותוכנית המשך](#10-תרגול-מסכם-ותוכנית-המשך)

---

## 1. להריץ JavaScript

JavaScript היא השפה; סביבת הריצה נותנת לה יכולות:

- **דפדפן** מספק `document`, אירועי משתמש ו-`fetch`.
- **Node.js** מריץ JavaScript מחוץ לדפדפן ומספק גישה לקבצים, לשרתים ולתהליכים.

כדי לבדוק את Node.js, פתחו טרמינל והריצו:

```shell
node --version
```

שמרו קוד בקובץ `hello.js` והריצו `node hello.js`:

```js
const name = 'עולם';
console.log(`שלום, ${name}!`);
```

אפשר גם לפתוח את כלי המפתחים בדפדפן (בדרך כלל F12), לבחור Console ולהקליד JavaScript ישירות.

## 2. ערכים, טיפוסים ומשתנים

הטיפוסים הבסיסיים כוללים `string`, `number`, `boolean`, `undefined`, `null`, `bigint` ו-`symbol`. מערכים ופונקציות הם גם אובייקטים. אפשר לבדוק טיפוס עם `typeof`, אך שימו לב ש-`typeof null` מחזיר `"object"` — התנהגות היסטורית של השפה.

```js
const title = 'חלב';       // מחרוזת
const price = 7.5;         // מספר
const available = true;    // boolean
let quantity = 2;          // ניתן לשנות את ההפניה לערך
quantity += 1;

console.log(`${title}: ${quantity} יחידות, ${price * quantity} ש"ח`);
console.log(typeof price); // "number"
```

- העדיפו `const`. השתמשו ב-`let` רק כאשר המשתנה צריך לקבל ערך חדש.
- הימנעו מ-`var`: כללי ההיקף שלו עלולים להפתיע.
- `const` מונע הצבה מחדש למשתנה, אבל **לא** מקפיא אובייקט או מערך.
- השתמשו ב-`===` וב-`!==` להשוואה. הם לא מבצעים המרת טיפוסים אוטומטית כמו `==`.
- `NaN` הוא ערך מספרי שמייצג תוצאה לא תקינה; בדקו אותו באמצעות `Number.isNaN(value)`.

### ערכי אמת וערכי ברירת מחדל

ערכים כמו `0`, `''`, `false`, `null`, `undefined` ו-`NaN` הם falsy. כמעט כל השאר truthy, כולל `[]` ו-`{}`.

```js
const label = userInput || 'אורחת';       // גם '' ו-0 יפעילו ברירת מחדל
const count = userCount ?? 0;              // רק null או undefined יפעילו ברירת מחדל
const nickname = user?.profile?.nickname;  // גישה בטוחה אם חלק מהשרשרת חסר
```

כש-`0` או מחרוזת ריקה הם ערכים חוקיים, לרוב `??` מתאים יותר מ-`||`.

## 3. תנאים, לולאות ופונקציות

```js
function priceWithTax(price, taxRate = 0.17) {
  if (price < 0) {
    throw new Error('המחיר לא יכול להיות שלילי');
  }
  return price * (1 + taxRate);
}

const formatPrice = price => `${price.toFixed(2)} ש"ח`;

console.log(formatPrice(priceWithTax(100)));
```

- פונקציה מקבלת קלט, מבצעת אחריות ממוקדת ומחזירה תוצאה עם `return`.
- פונקציית חץ (`=>`) נוחה ל-callbacks ולפונקציות קצרות.
- פונקציות חץ אינן יוצרות `this` משלהן; נרחיב על כך בהמשך.
- ברירת מחדל לפרמטר מופעלת כשמעבירים `undefined`, לא כשמעבירים `null`.

```js
const products = ['לחם', 'חלב', 'תפוחים'];

for (const product of products) {
  console.log(product);
}

for (let i = 0; i < products.length; i += 1) {
  console.log(`${i + 1}. ${products[i]}`);
}

const message = products.length > 0 ? 'יש מוצרים' : 'הרשימה ריקה';
```

העדיפו `for...of` למעבר פשוט על ערכים. בחרו לולאה עם מונה כשצריך אינדקס או שליטה מדויקת בהתקדמות.

## 4. מערכים ואובייקטים

אובייקט מתאר ישות עם מאפיינים; מערך הוא רשימה מסודרת.

```js
const product = {
  id: 1,
  name: 'חלב',
  price: 7.5,
  quantity: 2,
  bought: false
};

console.log(product.name);
console.log(product['price']);

const { name, price } = product; // פירוק (destructuring)
const updated = { ...product, quantity: 3 }; // יצירת עותק שטחי עם שינוי
```

`const updated = product` **אינו** יוצר עותק: שני המשתנים יצביעו לאותו אובייקט. Spread יוצר עותק שטחי; אובייקטים פנימיים עדיין עשויים להיות משותפים.

### שיטות מערך שימושיות

```js
const prices = [7.5, 12, 4];

const withTax = prices.map(price => price * 1.17);
const expensive = prices.filter(price => price >= 10);
const total = prices.reduce((sum, price) => sum + price, 0);
const hasFreeItem = prices.some(price => price === 0);
const firstExpensive = prices.find(price => price >= 10);
```

- `map` מחזיר מערך חדש עם ערך מחושב לכל איבר.
- `filter` מחזיר את האיברים שעברו תנאי.
- `reduce` צובר ערך אחד, למשל סכום.
- `find` מחזיר איבר ראשון מתאים או `undefined`.
- `some` ו-`every` בודקים אם חלק מהאיברים או כולם עומדים בתנאי.

אל תשתמשו ב-`map` רק כדי לבצע פעולה צדדית; אם לא צריך את המערך החדש, לולאה או `forEach` ברורים יותר.

### עבודה עם נתונים של ShopList

```js
const items = [
  { name: 'חלב', price: 7.5, quantity: 2, bought: false },
  { name: 'לחם', price: 10, quantity: 1, bought: true }
];

const total = items.reduce(
  (sum, item) => sum + item.price * item.quantity,
  0
);
const remaining = items.filter(item => !item.bought);

console.log(total);     // 25
console.log(remaining); // רק החלב
```

## 5. היקף, closures ו-this

היקף (scope) קובע היכן משתנה זמין. `let` ו-`const` מוגבלים לבלוק `{ ... }`; משתנה מקומי עדיף על משתנה גלובלי.

Closure מתרחש כשפונקציה שומרת גישה למשתנים מההיקף שבו נוצרה:

```js
function createCounter() {
  let count = 0;
  return function increment() {
    count += 1;
    return count;
  };
}

const next = createCounter();
console.log(next()); // 1
console.log(next()); // 2
```

זה שימושי ליצירת מצב פרטי ול-callbacks. אין צורך ליצור closure לכל משתנה — השתמשו בו כשהוא מפשט את העיצוב.

`this` נקבע בדרך כלל לפי **אופן הקריאה** לפונקציה:

```js
const cart = {
  count: 2,
  describe() {
    return `יש ${this.count} פריטים`;
  }
};

console.log(cart.describe()); // this הוא cart
```

אם שומרים `const describe = cart.describe` וקוראים `describe()`, הקשר ל-`cart` אובד. פונקציית חץ משתמשת ב-`this` מההיקף החיצוני שלה, ולכן אינה תחליף אוטומטי לשיטת אובייקט.

## 6. מודולים

מודולים מחלקים תוכנית לקבצים בעלי אחריות ברורה. בדפדפן טוענים `type="module"`; ב-Node.js משתמשים ב-ES Modules או ב-CommonJS. בקורס הזה נשתמש ב-ES Modules.

`math.js`:

```js
export function sum(values) {
  return values.reduce((total, value) => total + value, 0);
}
```

`main.js`:

```js
import { sum } from './math.js';

console.log(sum([2, 3, 5]));
```

ב-Node.js יש להגדיר בקובץ `package.json`:

```json
{
  "type": "module"
}
```

ייצאו רק את מה שקבצים אחרים צריכים. שמות ברורים ופונקציות קטנות מקלים על בדיקה ושימוש חוזר.

## 7. קוד אסינכרוני ותקשורת HTTP

פעולות רשת, קבצים וטיימרים אינן מסתיימות מיד. Promise מייצג תוצאה עתידית: הצלחה או כישלון. `async`/`await` מאפשרים לכתוב קוד אסינכרוני בצורה קריאה.

```js
async function loadProducts() {
  try {
    const response = await fetch('/api/products');
    if (!response.ok) {
      throw new Error(`השרת החזיר ${response.status}`);
    }

    const products = await response.json();
    return products;
  } catch (error) {
    console.error('טעינת המוצרים נכשלה:', error);
    throw error;
  }
}
```

- פונקציה `async` תמיד מחזירה Promise.
- `await` מחכה ל-Promise בתוך פונקציה `async`; הוא לא עוצר את כל הדפדפן או את כל Node.js.
- `fetch` לא זורק שגיאה רק מפני שהשרת החזיר `404` או `500`; צריך לבדוק `response.ok`.
- טפלו בשגיאות במקום שבו אפשר להחליט מה לעשות. אל תעלימו שגיאה עם `catch` ריק.

### Promise.all ועבודה במקביל

```js
const [productsResponse, categoriesResponse] = await Promise.all([
  fetch('/api/products'),
  fetch('/api/categories')
]);
```

`await` ברמה העליונה בדוגמה הזו עובד במודול ES (בדפדפן עם `type="module"` או בקובץ `.mjs`). `Promise.all` מתאים לפעולות עצמאיות: הוא ממתין לכולן ונכשל אם אחת מהן נכשלת. אם התוצאות תלויות זו בזו, יש לבצע את הפעולות לפי הסדר.

### מה קורה ב-Event Loop?

JavaScript מריצה קוד רגיל על call stack. כשהקוד ממתין לפעולת I/O, סביבת הריצה מטפלת בה; כשהיא מוכנה, callback או המשך של Promise נכנסים לתור. לכן קריאה אסינכרונית לא הופכת את פעולת ה-I/O עצמה לסינכרונית.

```js
console.log('א');
setTimeout(() => console.log('ב'), 0);
Promise.resolve().then(() => console.log('ג'));
console.log('ד');
// סדר: א, ד, ג, ב
```

## 8. JavaScript בדפדפן וב-Node.js

### בדפדפן: DOM ואירועים

```js
const form = document.querySelector('#add-form');

form.addEventListener('submit', event => {
  event.preventDefault();
  const name = document.querySelector('#name').value.trim();
  console.log(`מוסיפים: ${name}`);
});
```

הדפדפן מספק את ה-DOM, שמייצג את מסמך ה-HTML כאובייקטים שאפשר לקרוא ולעדכן. משתמשים ב-`addEventListener` כדי להגיב לפעולות, וב-`textContent` להצגת טקסט.

### Node.js: שרת HTTP קטן

הדוגמה משתמשת ב-API המובנה `node:http`, בלי ספריות חיצוניות:

```js
import { createServer } from 'node:http';

const server = createServer((request, response) => {
  if (request.method === 'GET' && request.url === '/health') {
    response.writeHead(200, { 'Content-Type': 'application/json' });
    response.end(JSON.stringify({ status: 'ok' }));
    return;
  }

  response.writeHead(404, { 'Content-Type': 'application/json' });
  response.end(JSON.stringify({ error: 'not found' }));
});

server.listen(3000, '127.0.0.1', () => {
  console.log('Server listening on http://127.0.0.1:3000');
});
```

שמרו את הקוד בקובץ `server.mjs` והריצו `node server.mjs`. אפשר למצוא דוגמה ממשית ב-[שירות הסטטיסטיקה של ShopList](../app/stats/server.js): הוא מקבל בקשות HTTP, קורא ל-backend בעזרת `fetch` ומחשב נתונים.

## 9. איכות קוד, בדיקות ואבטחה

### עקרונות קוד קריא

- תנו שמות שמתארים כוונה: `calculateTotal` עדיף על `doThing`.
- פונקציה אחת — אחריות אחת. הפרידו חישוב נתונים מתקשורת רשת ומעדכון ממשק.
- בדקו נתונים שמגיעים מבחוץ; אל תניחו שהם תקינים.
- הימנעו משינוי לא צפוי של אובייקטים ומערכים שהועברו לפונקציה.
- כתבו הערות על הסיבה להחלטה, לא על מה שהקוד כבר אומר.

### בדיקה ידנית עם assert ב-Node.js

```js
import assert from 'node:assert/strict';

function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

assert.equal(
  calculateTotal([{ price: 5, quantity: 3 }]),
  15
);
assert.equal(calculateTotal([]), 0);
```

שמרו את הקוד בקובץ `test.mjs` והריצו `node test.mjs`. בפרויקט גדול משתמשים במסגרת בדיקות, מוסיפים בדיקות לתרחישים חשובים, ומריצים אותן אוטומטית.

### אבטחה בסיסית בדפדפן

- תוכן שמגיע ממשתמש הוא **נתון לא מהימן**. אל תכניסו אותו ל-`innerHTML` בלי escaping מתאים; השתמשו ב-`textContent` להצגת טקסט.
- בצד שרת, בדקו ואמתו קלט גם אם הממשק כבר בדק אותו.
- אל תשמרו סודות, מפתחות API או סיסמאות בקוד frontend — המשתמש יכול לראות אותם.
- אל תבצעו `eval` על מחרוזות או קלט של משתמש.

## 10. תרגול מסכם ותוכנית המשך

### תרגילים

1. כתבו פונקציה `formatProduct(product)` שמקבלת אובייקט מוצר ומחזירה מחרוזת כמו `חלב — 2 יחידות`.
2. כתבו `getUnboughtProducts(products)` שמחזירה מערך חדש עם מוצרים שעדיין לא נקנו.
3. כתבו `calculateCartTotal(products)` שמחשבת `price * quantity` לכל מוצר ומחזירה סכום. בדקו מערך ריק ומוצר יחיד.
4. כתבו פונקציה אסינכרונית שמביאה `/api/products`, בודקת `response.ok` ומחזירה JSON.
5. הרחיבו את שרת ה-HTTP כך ש-`GET /health` יפעל וכתובות אחרות יחזירו `404`.

### פרויקטון: סיכום רשימת קניות

קבלו מערך מוצרים והחזירו אובייקט עם:

- מספר המוצרים הכולל ומספר המוצרים שנקנו.
- הסכום הכולל והסכום של מה שעדיין לא נקנה.
- סכום לפי קטגוריה.

חלקו את העבודה לפונקציות קטנות, בדקו מערך ריק, מוצר יחיד ומספר קטגוריות, ואז הציגו את התוצאה בדפדפן או דרך endpoint ב-Node.js. השוו את הרעיון ל-[`getStats` בשירות הסטטיסטיקה](../app/stats/server.js).

### מה ללמוד אחרי המדריך

1. **Git וטרמינל** — שמירת שינויים, קריאת הודעות שגיאה והרצת תוכניות.
2. **HTML ו-CSS** — בניית ממשק מלא בדפדפן.
3. **npm** — התקנת חבילות, scripts וניהול פרויקט.
4. **בדיקות** — בדיקות יחידה, אינטגרציה ובדיקות ממשק.
5. **TypeScript** — הוספת בדיקות טיפוסים סטטיות לפרויקטים גדולים.
6. **HTTP, REST, מסדי נתונים ואבטחה** — בניית יישומים מקצה לקצה.

### מילון קצר

| מושג | פירוש |
|---|---|
| Runtime | סביבה שמריצה JavaScript ומספקת לה יכולות |
| Scope | המקום שבו משתנה או פונקציה נגישים |
| Callback | פונקציה שמועברת לפונקציה אחרת כדי שתרוץ בהמשך |
| Promise | ייצוג של תוצאה אסינכרונית עתידית |
| API | ממשק מוסכם שבאמצעותו חלקים בתוכנה מתקשרים |
| DOM | ייצוג המסמך בדפדפן כאובייקטים שניתן לשנות |
| JSON | פורמט טקסט נפוץ להעברת נתונים |
