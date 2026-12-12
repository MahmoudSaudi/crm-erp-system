# 01 — Dockerfile (بناء الصورة)

## الهدف
يبني صورة production لـ Laravel: assets جاهزة + vendor جاهز + PHP-FPM، من غير أدوات build جوه الصورة النهائية.

## الفكرة: Multi-stage (3 مراحل)

| Stage | الـ Image | بيعمل إيه | الناتج |
|---|---|---|---|
| `frontend` | `node:20-alpine` | `npm ci` ثم `npm run build` | `public/build` |
| `vendor` | `composer:2` | `composer install --no-dev --optimize-autoloader` | `vendor/` |
| `runtime` | `php:8.2-fpm` | يركّب extensions + ينسخ الكود + artifacts | الصورة النهائية |

## تفاصيل مهمة (runtime)

- **extensions**: `pdo_mysql, mbstring, zip, exif, pcntl, bcmath, gd, intl, opcache`.
- **OPcache tuning** (`Dockerfile:91`): `validate_timestamps=0` → يعني تعديل الكود **مش** هيتلاحظ غير بعد restart.
- **PHP-FPM** (`Dockerfile:105`): اللوجز على `stderr/stdout` + `daemonize = no` (مناسب للحاويات).
- **non-root** (`Dockerfile:160`): `USER www-data` والصلاحيات `775 storage bootstrap/cache`.
- **Layer caching**: بينسخ `package*.json` و `composer.*` الأول، ثم `COPY . .` في الآخر → تعديل الكود مش يعيد تثبيت الـ deps.
- **CMD**: `php-fpm`، و **EXPOSE 9000**.

## أوامر مراجعة سريعة

```bash
docker build -t crm-erp:latest .
docker run --rm crm-erp:latest php artisan --version
docker run --rm crm-erp:latest php -m | grep -E 'pdo_mysql|mbstring|zip|gd|intl|opcache'
```

## ملاحظات
- للسيرفر الحقيقي: ضيف `HEALTHCHECK` ومش مستحسن `validate_timestamps=0` مع hot-reload.
- `php artisan package:discover` بيشتغل وقت الـ build (`Dockerfile:155`) مع `|| true`.
