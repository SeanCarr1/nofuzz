FROM python:3.14-slim
COPY wait-for-it.sh /wait-for-it.sh
RUN chmod +x /wait-for-it.sh

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["/wait-for-it.sh", "db:5432", "--", "sh", "-c", "cd /app && fastapi dev ./app/main.py"]