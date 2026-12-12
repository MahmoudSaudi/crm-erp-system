# 03 — docker-compose.yml (تشغيل محلي)

## الهدف
يشغّل الـ stack كامل محليًا: web + PHP + DB + أداة إدارة DB.

## الخدمات

| Service | Image | المنفذ | ملاحظات |
|---|---|---|---|
| `nginx` | `nginx:1.27-alpine` | `8090:80` | بيقرأ الكود read-only + `default.conf` bind |
| `app` | build من `Dockerfile` (`crm-erp:dev`) | داخلي `9000` | bind لكود الـ host + volumes للـ vendor/build |
| `db` | `mysql:8.0` | داخلي `3306` | `healthcheck` بـ `mysqladmin ping` |
| `phpmyadmin` | `phpmyadmin:5-apache` | `8081:80` | `PMA_HOST=db` |

## نقاط أساسية
- **الشبكة**: `crm-net` (bridge) → كل الخدمات بتتكلم بالاسم (مثلاً nginx → `app:9000`).
- **app** بيشتغل `user: 1000:1000` (يطابق مالك ملفات الـ host).
- **app volumes**:
  - `./` → `/var/www/html` (الكود live)
  - `app_vendor` → `vendor` (من الصورة، عشان مايتغطاش بالـ bind)
  - `app_build` → `public/build`
  - `./.env.docker` → `.env` (read-only)
- **الاعتماديات**: `app` بيستنى `db` تكون `service_healthy`.
- **volumes**: `app_vendor`, `app_build`, `db_data` (الـ DB persisted).
- **الأسرار**: الباسوردات مكتوبة inline (dev فقط).

## أوامر

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
docker compose exec app php artisan migrate --force
docker compose exec db mysql -u crm_user -pcrm_secret_2026 crm_erp
docker compose down        # يحافظ على الـ volumes
docker compose down -v     # يمسح الـ DB
```

## تنبيه
- `storage/` متعملّهاش volume منفصل، لكنها persisted لأن الكود كله bind من الـ host.
- `docker-compose.yml` و `.env.docker` موجودين في `.gitignore` (لكن الملفات tracked أصلًا).
