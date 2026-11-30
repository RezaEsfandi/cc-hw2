# صف نوبت آزمایشگاه

من تست‌ها را در اوبونتو روی WSL اجرا کردم. از ریشه مخزن زدم:

```bash
cd part2
python -m pip install -r requirements-dev.txt
pytest
```

## اجرای صف با فایل

برای اجرای تک‌نمونه‌ای از داخل همین پوشه این دستورها را زدم. در Postman هم مقدار `baseUrl` را روی `http://localhost:8182` گذاشتم.

```bash
export APP_PORT=8182
docker compose -f compose.single.yaml up -d --build
curl http://localhost:8182/health
docker compose -f compose.single.yaml down
```

برای تست هم‌زمانی سه نمونه را پشت Nginx بالا آوردم. این دو اسکریپت را از یک صف آزمایشی خالی اجرا کردم.

```bash
docker compose up -d --build --scale app=3
python tools/concurrent_join.py --url http://localhost:8182 --drain
python tools/concurrent_next.py --url http://localhost:8182
docker compose down
```

## اجرای صف با Redis

برای بخش امتیازی این دستورها را زدم. صفحه Prometheus در `http://localhost:9192` باز می‌شود.

```bash
APP_PORT=8185 docker compose -p cc-hw2-redis -f compose.yaml -f compose.redis.yaml up -d --build --scale app=3
python tools/check_redis.py --url http://localhost:8185
python tools/concurrent_join.py --url http://localhost:8185 --drain
python tools/concurrent_next.py --url http://localhost:8185
docker compose -p cc-hw2-redis -f compose.yaml -f compose.redis.yaml down
```
