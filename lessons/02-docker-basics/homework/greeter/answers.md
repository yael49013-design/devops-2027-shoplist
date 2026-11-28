# תשובות לשיעורי הבית — greeter

1. מהתיקייה הראשית של הריפו: `docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter`
2. `docker run -d --name greeter -p 9000:8000 greeter:v1`
3. מוסיפים לפקודה את `-e GREETING=Shalom` לפני שם ה-image: `docker run -d --name greeter -p 9000:8000 -e GREETING=Shalom greeter:v1`. אם container בשם greeter כבר קיים, צריך להסירו קודם בעזרת `docker rm -f greeter`.
4. התשובה תהיה `{"message":"Shalom, Rivka!"}`.
5. אם שיניתם רק את `app.py`, שכבות `FROM`, `WORKDIR`, העתקת `requirements.txt` והתקנת התלויות יכולות להילקח מה-cache. שלב `COPY app.py .` וכל שכבה שאחריו ייבנו מחדש. בשינוי `requirements.txt`, שכבת ההתקנה וכל מה שאחריה ייבנו מחדש.
