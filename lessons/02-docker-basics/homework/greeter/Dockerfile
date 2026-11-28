# משתמשים בגרסת Python מסוימת ולא בתגית latest.
FROM python:3.11-slim

# מגדירים את תיקיית העבודה בתוך ה-container.
WORKDIR /app

# מעתיקים תחילה את רשימת התלויות כדי לאפשר שימוש ב-layer cache.
COPY requirements.txt .

# מתקינים את התלויות הדרושות לאפליקציה.
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt

# מעתיקים את קובץ האפליקציה אחרי התקנת התלויות.
COPY app.py .

# מתעדים שהשרת מאזין בפורט 8000 בתוך ה-container.
EXPOSE 8000

# מפעילים את שרת Flask בצורת exec.
CMD ["python", "app.py"]
